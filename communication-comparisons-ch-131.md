# Chapter 131: Communication Comparisons

This chapter consolidates the five communication decisions that every distributed system makes, usually more than once: REST or GraphQL, REST or gRPC, plain HTTP or WebSockets, WebSockets or Server Sent Events, and Kafka or RabbitMQ. Each one is treated properly in its own chapter (69 to 74 for the protocols, 53 and 54 for the messaging systems), and the mechanism behind every row in these tables lives there. **What this chapter adds is the comparison in one place and the procedure for choosing.** Read Section 131.1 first, because it places all five decisions on one map and explains why most systems use several of these at once. Then go to the section for the decision in front of you, find the row your workload is extreme on, and check the decision tree. Section 131.8 shows the tracking platform's choices interaction by interaction, which is the most useful single page if you are preparing for an interview.

## 131.1 The Communication Map

**Every interaction between two components answers three questions,** and the five comparisons in this chapter are different answers to them.

```
1. Does the caller wait for the answer?        synchronous  vs  asynchronous
2. Who starts each message?                    client pulls vs  server pushes
3. Is the message for one receiver or many?    one handler  vs  many subscribers
```

| Style | Waits? | Who starts | Receivers | Options compared here |
|---|---|---|---|---|
| Request/response | Yes | Client | One | **REST, GraphQL, gRPC** (Ch 69, 70, 71) |
| Server push over a held connection | No | Server | One client per connection | **WebSockets, SSE** (Ch 73, 74), long polling |
| Asynchronous messaging | No | Producer | One worker (queue) or many groups (log) | **Kafka, RabbitMQ** (Ch 53, 54) |

```mermaid
graph TD
    Q1{Does the caller need<br/>the answer to continue?}
    Q1 -->|yes| RR[Request/response]
    RR --> RQ{Who is the client?}
    RQ -->|public or third party| REST[REST]
    RQ -->|many UI screens with<br/>different data needs| GQL[GraphQL]
    RQ -->|internal service,<br/>latency sensitive| GRPC[gRPC]
    Q1 -->|no| Q2{Is the receiver<br/>a user's screen?}
    Q2 -->|yes| PUSH[Server push]
    PUSH --> PQ{Client also sends<br/>frequent messages?}
    PQ -->|yes| WS[WebSockets]
    PQ -->|no| SSE[SSE]
    Q2 -->|no| MSG[Messaging]
    MSG --> MQ{Distributing work<br/>or distributing facts?}
    MQ -->|work: tasks, retries| RMQ[RabbitMQ]
    MQ -->|facts: events, replay| KAFKA[Kafka]
```

```
  caller needs the answer to continue?
     YES -> REQUEST/RESPONSE
              public / third-party client          -> REST
              many screens, varied data needs      -> GraphQL (often behind a BFF)
              internal, latency-sensitive, typed   -> gRPC
     NO  -> receiver is a user's screen?
              YES -> SERVER PUSH
                       client also sends often     -> WebSockets
                       server-to-client only       -> SSE
              NO  -> MESSAGING
                       distributing WORK (tasks)   -> RabbitMQ
                       distributing FACTS (events) -> Kafka
```

**Most systems use four or five of these simultaneously.** The tracking platform uses REST for its public API, gRPC between internal services, SSE for live tracking pages, WebSockets for the depot scanner app, Kafka for scan events, and RabbitMQ for label rendering jobs. The mistake is never "using two of them"; it is using one of them for a job that belongs to another.

## 131.2 REST vs GraphQL

### 131.2.1 The one-line answer

**REST exposes resources at URLs and lets HTTP do the caching, status codes, and semantics. GraphQL exposes one endpoint and a typed schema, and lets the client ask for exactly the shape it needs.** REST optimises for the server and the network; GraphQL optimises for the client developer.

### 131.2.2 The comparison

| Property | REST (Ch 69) | GraphQL (Ch 71) |
|---|---|---|
| Shape of the API | Many resource URLs | **One endpoint, one schema** |
| Who decides the response shape | Server | **Client** |
| Over-fetching | Common (fixed representations) | **None by design** |
| Under-fetching (N round trips) | Common for composite screens | **One query for the whole screen** |
| HTTP caching (CDN, browser, `ETag`) | **Native**, per URL | Hard: POST to one URL; needs persisted queries |
| Status codes | **Meaningful** (404, 409, 429) | Usually 200 with an `errors` array |
| Versioning | URL or header versions | Additive schema evolution, field deprecation |
| Type system | Optional (OpenAPI) | **Mandatory, introspectable** |
| Rate limiting | Per request, simple | **Per query cost** (Ch 62.5.4) |
| Server-side risk | Predictable per endpoint | Arbitrary query depth, N+1 resolvers |
| Tooling for third parties | **Universal**: curl, any language | Needs a GraphQL client to be pleasant |
| File upload, streaming | Native HTTP | Awkward; subscriptions need WebSockets |
| Best fit | Public APIs, CRUD, cacheable reads | Product UIs with many screens and clients |

### 131.2.3 The decisive row

**Who is the client, and how many different shapes do they need?** A public API consumed by hundreds of integrators in a dozen languages wants REST: every tool understands it, every CDN caches it, and every status code means something. A mobile app and a web app with forty screens, each needing a slightly different slice of shipments, customers, and events, wants GraphQL: the alternative is either forty bespoke REST endpoints or forty screens making six requests each.

The same screen both ways, from the tracking platform's customer portal:

```http
# REST: three round trips, and each returns fields the screen ignores.
GET /v1/shipments/SHP-88412
GET /v1/shipments/SHP-88412/events?limit=5
GET /v1/customers/C-1021
```

```graphql
# GraphQL schema (SDL), a fragment of it.
type Shipment {
  id: ID!
  trackingCode: String!
  status: ShipmentStatus!
  customer: Customer!
  events(last: Int = 10): [ScanEvent!]!
}

type Query {
  shipment(trackingCode: String!): Shipment
}

# The screen asks for exactly what it renders, in one round trip.
query ShipmentCard {
  shipment(trackingCode: "SHP-88412") {
    status
    customer { name }
    events(last: 5) { scannedAt depotCode status }
  }
}
```

**The cost hides on the server.** That one query fans out to three resolvers, and a list of fifty shipments with `customer { name }` becomes fifty customer lookups unless a DataLoader batches them (Chapter 71). REST's cost is visible in the client's network tab; GraphQL's cost is visible only in the server's traces.

### 131.2.4 Decision guidance

```
CHOOSE REST WHEN                          CHOOSE GRAPHQL WHEN
  external or third-party consumers         your own UIs are the consumers
  responses are cacheable at the edge       screens need varied, nested slices
  the resource model is stable and CRUD     many client types (web, iOS, Android)
  you want status codes and HTTP semantics  frontend teams iterate faster than backend
  operational simplicity matters most       you can invest in cost limits and DataLoader
```

**The common production shape is both.** REST (or gRPC) between services, GraphQL as a backend-for-frontend aggregation layer at the edge for product UIs. **GitHub** publishes both a REST and a GraphQL API for exactly this reason; **Shopify** moved its primary storefront and admin APIs to GraphQL and charges queries by calculated cost, which is the GraphQL rate-limiting pattern from Chapter 62.

**The removal test.** Remove GraphQL from a multi-screen product and you gain HTTP caching and simpler servers; you lose client velocity and pay in round trips on mobile networks. Remove REST from a public API and you gain flexible queries for integrators; you lose CDN caching, meaningful status codes, and the ability for anyone with curl to use you.

## 131.3 REST vs gRPC

### 131.3.1 The one-line answer

**REST is text over HTTP with conventions; gRPC is a typed contract compiled into client and server stubs, carried as binary Protocol Buffers over HTTP/2.** REST wins at the edge, where clients are diverse and browsers are involved. gRPC wins inside the data centre, where both ends are yours.

### 131.3.2 The comparison

| Property | REST / JSON (Ch 69) | gRPC (Ch 70) |
|---|---|---|
| Contract | OpenAPI, optional | **`.proto` file, mandatory, code-generated** |
| Payload | JSON text | **Protobuf binary**, typically several times smaller |
| Transport | HTTP/1.1 or HTTP/2 | **HTTP/2 required** (Ch 72) |
| Connection use | Often a connection per concurrent request (HTTP/1.1) | **Multiplexed streams on one connection** |
| Streaming | Not native (use SSE or WebSockets) | **Unary, server, client, and bidirectional** |
| Browser support | **Native** | Needs gRPC-Web and a proxy |
| Human readability | **curl and a text editor** | Needs `grpcurl` and the schema |
| Schema evolution | Convention-based | **Field numbers: add fields freely, never reuse a number** |
| Deadlines | Ad hoc timeouts | **Deadline propagated across calls** |
| Load balancing | Any L4 or L7 balancer per request | Long-lived connections need L7 or client-side balancing |
| Caching at the edge | **Native** | None |
| Best fit | Public APIs, browsers, webhooks | Internal service-to-service, mobile with generated clients, streaming |

### 131.3.3 The decisive row

**Is the client yours, and is it a browser?** If both ends are services you deploy, gRPC's generated contract, binary payload, multiplexing, and deadline propagation are all strictly better. If the client is a third party or a browser, REST's universality outweighs every efficiency gain.

The internal shipment lookup, as a gRPC contract:

```protobuf
syntax = "proto3";

package tracking.v1;

option java_multiple_files = true;
option java_package = "com.tracking.grpc.v1";

service ShipmentService {
  // Unary: the internal equivalent of GET /shipments/{code}.
  rpc GetShipment(GetShipmentRequest) returns (Shipment);

  // Server streaming: push scan events as they happen to an internal consumer.
  rpc WatchShipment(WatchShipmentRequest) returns (stream ScanEvent);
}

message GetShipmentRequest {
  string tracking_code = 1;
}

message WatchShipmentRequest {
  string tracking_code = 1;
}

message Shipment {
  string id = 1;
  string tracking_code = 2;
  ShipmentStatus status = 3;
  int64 updated_at_epoch_ms = 4;
  // Field 5 was removed. Never reuse it.
  reserved 5;
}

message ScanEvent {
  string depot_code = 1;
  ShipmentStatus status = 2;
  int64 scanned_at_epoch_ms = 3;
}

enum ShipmentStatus {
  SHIPMENT_STATUS_UNSPECIFIED = 0;
  BOOKED = 1;
  IN_TRANSIT = 2;
  OUT_FOR_DELIVERY = 3;
  DELIVERED = 4;
}
```

```java
// Client side: the deadline travels with the call, so a downstream
// service knows how long the original caller is still waiting.
Shipment s = shipmentStub
        .withDeadlineAfter(300, TimeUnit.MILLISECONDS)
        .getShipment(GetShipmentRequest.newBuilder()
                .setTrackingCode("SHP-88412")
                .build());
```

### 131.3.4 The trap in each

| Trap | REST | gRPC |
|---|---|---|
| Contract drift | No enforced schema; consumers break silently | Reusing a field number corrupts old clients |
| Load balancing | Rarely an issue | **One HTTP/2 connection pins all calls to one backend** behind an L4 balancer; needs L7 (Envoy, mesh) or client-side balancing (Ch 30, 27) |
| Debugging | Easy | Binary on the wire; needs reflection or the `.proto` |
| Error semantics | Inconsistent status code usage | Rich status codes, but proxies may map them badly |
| Browser | None | Requires gRPC-Web translation |

**The load balancing row is the one that causes production incidents.** A team switches an internal call from REST to gRPC behind the same L4 load balancer, and one backend instance receives all traffic from each client because HTTP/2 multiplexes everything onto one long-lived connection. Chapter 30 covers the fix: L7 balancing per request, or client-side balancing with service discovery (Chapter 63).

### 131.3.5 Decision guidance

```
  both ends are services you deploy?
     no  -> browser or third party?  -> REST (or gRPC-Web behind a proxy, rarely worth it)
     yes -> need streaming, tight latency, or many languages sharing one contract?
              yes -> gRPC
              no  -> either works. Choose gRPC for the contract and deadlines,
                     REST if the team's tooling and debugging habits are HTTP/JSON.
```

**Google built gRPC from its internal Stubby system** and uses it pervasively between services; **Netflix, Square, and many others** have published accounts of adopting gRPC for internal traffic while keeping REST or GraphQL at the public edge. That split (gRPC inside, REST or GraphQL outside) is the standard production shape.

## 131.4 HTTP Request/Response vs WebSockets

### 131.4.1 The one-line answer

**HTTP is a conversation the client starts every time. A WebSocket is an upgraded HTTP connection that stays open, over which either side can send a frame at any moment.** Use HTTP until the server needs to tell the client something the client did not ask for, quickly and often.

### 131.4.2 The options in between

The comparison is really four options, because polling and long polling are how push was done before WebSockets, and they are still correct in some cases.

| Property | Short polling | Long polling | WebSockets (Ch 73) |
|---|---|---|---|
| Mechanism | Client asks every N seconds | Client asks; server holds until data or timeout | One upgraded TCP connection, full duplex |
| Latency to deliver | Up to N seconds | **Near immediate** | **Immediate** |
| Wasted requests | **Most of them**, when nothing changed | One per message or timeout | None |
| Server state | None | One held request per client | **One open connection per client** |
| Client to server messages | New request each | New request each | **Frames on the same connection** |
| Works through every proxy | **Yes** | Mostly; idle timeouts | Usually; some proxies need configuration |
| Load balancing | Any | Any | Sticky by nature; long-lived, uneven |
| Scaling cost | Request rate | Held connections | **Connections plus a fan-out layer** |
| Best fit | Rare updates, simple clients | Moderate updates, constrained environments | Chat, collaboration, games, live control |

### 131.4.3 The arithmetic that decides it

```
100,000 clients watching a shipment, status changes about once per 10 minutes.

SHORT POLLING every 5 s:
  100,000 / 5 = 20,000 requests per second
  useful responses: 100,000 / 600 = ~167 per second
  => 99 percent of the load returns "no change"

WEBSOCKETS or SSE:
  100,000 open connections (memory, file descriptors, heartbeats)
  ~167 messages per second actually sent
  => near-zero request load; the cost moved to connection count
```

**The trade is request rate against connection count.** Polling is stateless and scales with Chapter 21's ordinary tools. Persistent connections cut request volume by orders of magnitude but make every instance stateful in the Chapter 24 sense: you must track which instance holds which client, drain connections on deploy, and fan messages out to the right instance.

### 131.4.4 What WebSockets cost that HTTP does not

```
  1. FAN-OUT LAYER     a message for user U must reach the instance holding
                       U's socket: Redis pub/sub, Kafka, or a routing table
  2. DEPLOYS           every deploy drops every connection; clients reconnect
                       in a thundering herd unless jittered (Ch 61)
  3. HEARTBEATS        idle connections are killed by proxies; ping/pong needed
  4. AUTH              token checked at upgrade, but tokens expire mid-connection
  5. BACKPRESSURE      a slow client's send buffer grows unbounded unless capped
  6. LOAD BALANCING    connection count, not request rate, is the balancing metric
```

**None of these exist for request/response HTTP,** which is why the default should be HTTP, and WebSockets a deliberate choice for interactions that need them.

### 131.4.5 Decision guidance

```mermaid
graph TD
    A[Client needs updates<br/>from the server] --> B{How often, and<br/>how fast must they arrive?}
    B -->|rarely, seconds of delay fine| P[Short polling<br/>with ETag and backoff]
    B -->|promptly| C{Does the client also<br/>send frequent messages<br/>on the same channel?}
    C -->|yes: chat, editing, games| WS[WebSockets]
    C -->|no: feeds, status, notifications| SSE[SSE, Section 131.5]
    B -->|promptly, but WebSockets<br/>and SSE are blocked| LP[Long polling]
```

```
  updates rare, seconds of delay acceptable  -> SHORT POLLING (+ ETag, 304, backoff)
  updates prompt, server-to-client only      -> SSE (next section)
  updates prompt, both directions, frequent  -> WEBSOCKETS
  updates prompt, but push is blocked        -> LONG POLLING
```

## 131.5 WebSockets vs Server Sent Events

### 131.5.1 The one-line answer

**SSE is a one-way stream of text events from server to client over ordinary HTTP, with reconnection and resume built into the browser. WebSockets are a two-way binary-capable channel that you must manage yourself.** If the client only listens, SSE does the job with fewer moving parts.

### 131.5.2 The comparison

| Property | WebSockets (Ch 73) | Server Sent Events (Ch 74) |
|---|---|---|
| Direction | **Bidirectional** | Server to client only |
| Protocol | Upgrade to a separate framing protocol | **Plain HTTP response**, `text/event-stream` |
| Data | Text or binary frames | UTF-8 text only |
| Reconnection | You implement it | **Built into `EventSource`** |
| Resume after disconnect | You implement it | **`Last-Event-ID` header, automatic** |
| Proxies, CDNs, corporate networks | Sometimes need configuration | **Pass as ordinary HTTP** (disable buffering) |
| HTTP/2 multiplexing | Separate connection (RFC 8441 aside) | **Shares the HTTP/2 connection** |
| Browser connection limit | Not limited by the per-origin HTTP/1.1 limit | 6 per origin on HTTP/1.1; not an issue on HTTP/2 |
| Auth | Token at upgrade | Cookies or headers like any request (`EventSource` cannot set custom headers; use a cookie or a fetch-based client) |
| Client to server | Same connection | Ordinary HTTP requests |
| Best fit | Chat, collaborative editing, multiplayer, remote control | Live tracking, feeds, notifications, dashboards, LLM token streaming |

### 131.5.3 The decisive row

**Does the client send frequent messages on the same channel?** A live tracking page receives status updates and sends nothing; SSE is correct, and the rare client action (subscribe to SMS updates) is an ordinary POST. A depot scanner app sends a scan every two seconds and receives instructions back; WebSockets are correct, because opening an HTTP request per scan wastes the connection you already hold.

SSE in Spring Boot, for the tracking page:

```java
// The live tracking page. One SseEmitter per open page; events carry an
// id so a reconnecting browser resumes from Last-Event-ID automatically.
@RestController
@RequestMapping("/v1/shipments")
public class TrackingStreamController {

    private final ShipmentEventHub hub;

    public TrackingStreamController(ShipmentEventHub hub) {
        this.hub = hub;
    }

    @GetMapping(path = "/{code}/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public SseEmitter stream(@PathVariable String code,
                             @RequestHeader(value = "Last-Event-ID", required = false)
                             String lastEventId) {
        SseEmitter emitter = new SseEmitter(Duration.ofMinutes(30).toMillis());

        // Replay anything missed while disconnected, then go live.
        hub.eventsAfter(code, lastEventId).forEach(e -> send(emitter, e));
        Subscription sub = hub.subscribe(code, e -> send(emitter, e));

        emitter.onCompletion(sub::cancel);
        emitter.onTimeout(sub::cancel);
        emitter.onError(t -> sub.cancel());
        return emitter;
    }

    private void send(SseEmitter emitter, ScanEvent e) {
        try {
            emitter.send(SseEmitter.event()
                    .id(e.eventId())
                    .name("scan")
                    .data(e));
        } catch (IOException ex) {
            emitter.completeWithError(ex);
        }
    }
}
```

And the WebSocket endpoint for the depot scanner, where both directions carry traffic:

```java
@Configuration
@EnableWebSocket
public class ScannerSocketConfig implements WebSocketConfigurer {

    private final ScannerHandler handler;

    public ScannerSocketConfig(ScannerHandler handler) {
        this.handler = handler;
    }

    @Override
    public void registerWebSocketHandlers(WebSocketHandlerRegistry registry) {
        registry.addHandler(handler, "/ws/scanner")
                .setAllowedOrigins("https://depot.tracking.example");
    }
}

@Component
public class ScannerHandler extends TextWebSocketHandler {

    private final ScanIngestService ingest;

    public ScannerHandler(ScanIngestService ingest) {
        this.ingest = ingest;
    }

    @Override
    protected void handleTextMessage(WebSocketSession session, TextMessage msg)
            throws IOException {
        ScanResult result = ingest.accept(session.getPrincipal(), msg.getPayload());
        // The reply travels on the same connection: next pallet, or a reject.
        session.sendMessage(new TextMessage(result.toJson()));
    }
}
```

### 131.5.4 Decision guidance

```
  client only LISTENS (feeds, status, notifications, token streams)  -> SSE
  client SENDS frequently on the same channel (chat, games, editing) -> WebSockets
  binary payloads (audio, game state, CRDT updates)                  -> WebSockets
  must traverse restrictive proxies and CDNs with no special config   -> SSE
  thousands of updates per second per client                         -> WebSockets
```

**Both share the stateful-connection costs in Section 131.4.4.** SSE removes the reconnection and resume work, not the fan-out layer, the deploy drain, or the connection-count balancing. Streaming LLM responses, as covered in Chapter 129, is a prominent modern use of SSE, chosen because the interaction is one prompt in and a stream of tokens out.

## 131.6 Kafka vs RabbitMQ

### 131.6.1 The one-line answer

**Kafka is a replicated, partitioned, append-only log: reading does not consume, every consumer group gets everything, and records are retained for replay. RabbitMQ is a broker that tracks each message individually, routes it to queues, and removes it once a consumer acknowledges it.** Chapter 54's framing decides most cases: **are you distributing work, or distributing facts?**

### 131.6.2 The comparison

| Property | Kafka (Ch 53) | RabbitMQ (Ch 54) |
|---|---|---|
| Core abstraction | **Partitioned log** | **Queues fed by exchanges** |
| Reading | Advances an offset; data stays | Ack removes the message |
| Replay | **Yes, for the retention period** | No (Streams plugin aside) |
| Multiple independent consumers | **Consumer groups, each gets everything** | One queue per consumer type, bound to an exchange |
| Ordering | Per partition | Per queue, until requeue or multiple consumers |
| Parallelism | **Active consumers per group: at most the partition count** | **Any number of consumers per queue** |
| Per-message ack | No; offset commit covers a batch | **Yes: ack, nack, requeue** |
| Per-message retry with delay | Build it (retry topics) | **Dead letter exchange with TTL**, delay plugin |
| Priority | No | **Priority queues** |
| Routing | By topic and key | **Direct, topic patterns, fanout, headers** |
| Throughput | **Very high**, sequential disk I/O, batching | High, lower at peak; per-message bookkeeping |
| Slow message impact | **Blocks its partition** (head of line) | Other messages proceed |
| Durability | `acks=all`, `min.insync.replicas` | Quorum queues, persistent messages, publisher confirms |
| Retention | Time or size, independent of consumption | Until acked (bounded queues recommended) |
| Best fit | Event streams, CDC, audit logs, analytics, event sourcing | Task queues, job distribution, RPC-style work, per-message retries |

### 131.6.3 The decisive row

**Do multiple independent consumers need the same records, possibly later, or does each message represent a unit of work that one worker should do once?**

```
DISTRIBUTING FACTS -> KAFKA                 DISTRIBUTING WORK -> RABBITMQ
  "shipment SHP-88412 was scanned at LHR-04"  "render label for booking B-7731"
  consumed by: tracking API, notifications,   consumed by: one of 60 render workers
  analytics, billing, search indexer          if it fails: retry in 30 s, then DLQ
  each at its own pace, replayable            express labels before economy
  a new consumer next year reads history      once done, nobody needs it again
```

**The same consumer in each, to show the different contracts:**

```java
// Kafka: the consumer owns its position. A poison record blocks the
// partition until handled, so the error handler must route it aside.
@KafkaListener(topics = "scan-events", groupId = "notification-service")
public void onScan(ConsumerRecord<String, ScanEvent> rec) {
    notifications.maybeNotify(rec.value());   // idempotent: may see it again
}
```

```java
// RabbitMQ: the broker owns each message. A failure nacks THIS message
// to a dead letter exchange with a delay; the rest of the queue proceeds.
@RabbitListener(queues = "label.render.express", ackMode = "MANUAL")
public void onRenderJob(LabelJob job, Channel channel,
                        @Header(AmqpHeaders.DELIVERY_TAG) long tag) throws IOException {
    try {
        renderer.render(job);
        channel.basicAck(tag, false);
    } catch (CarrierTemporarilyUnavailableException e) {
        channel.basicNack(tag, false, false);   // to DLX -> retry queue with TTL
    }
}
```

### 131.6.4 Decision guidance

```mermaid
graph TD
    A[Asynchronous messages] --> B{Will more than one<br/>independent consumer need<br/>the same records?}
    B -->|yes| K[Kafka]
    B -->|no| C{Need replay, or a new<br/>consumer reading history?}
    C -->|yes| K
    C -->|no| D{Need per-message retry,<br/>delay, priority, or routing<br/>rules?}
    D -->|yes| R[RabbitMQ]
    D -->|no| E{Throughput beyond<br/>tens of thousands per<br/>second sustained?}
    E -->|yes| K
    E -->|no| R2[Either. RabbitMQ is<br/>simpler for a task queue]
```

```
  more than one independent consumer of the same records?   yes -> KAFKA
  replay, or new consumers reading history?                 yes -> KAFKA
  per-message retry, delay, priority, or routing rules?     yes -> RABBITMQ
  sustained throughput beyond tens of thousands per second? yes -> KAFKA
  otherwise                                                 -> either; RabbitMQ is
                                                               simpler for a task queue
```

**Using both is common and correct.** The tracking platform publishes every scan to Kafka (facts, many consumers, replay), and the label service consumes the "booking confirmed" event from Kafka and enqueues a render job on RabbitMQ (work, retries, priority). **The most common mistake in this area, per Chapter 53, is choosing one and forcing the other's workload into it:** building per-message retries and priorities on Kafka with a growing collection of retry topics, or building an event log with replay on RabbitMQ by never acknowledging anything.

### 131.6.5 Where the managed alternatives fit

| Need | Kafka-like | RabbitMQ-like |
|---|---|---|
| AWS managed | Kinesis Data Streams, MSK | SQS (no routing), Amazon MQ |
| GCP managed | Pub/Sub (with ordering keys and seek) | Cloud Tasks, Pub/Sub |
| Lightweight inside Redis | Redis Streams (consumer groups, limited retention) | Redis lists (no ack; avoid for work you cannot lose) |

## 131.7 How the Five Decisions Combine

**A real request crosses several of these boundaries,** and the choices have to fit together. The tracking platform's "parcel scanned" path uses four of them in under a second:

```mermaid
sequenceDiagram
    participant S as Depot scanner
    participant I as Ingest service
    participant K as Kafka scan-events
    participant T as Tracking service
    participant N as Notification service
    participant R as RabbitMQ
    participant B as Customer browser

    S->>I: WebSocket frame: scan SHP-88412 at LHR-04
    I->>K: produce, key = shipment id
    I-->>S: WebSocket frame: accepted, next pallet
    K->>T: consume (group tracking)
    T->>B: SSE event: status IN_TRANSIT
    K->>N: consume (group notifications)
    N->>R: enqueue sms.send job, priority normal
    R->>N: deliver to an SMS worker, ack on success
    Note over T,N: internal lookups between services use gRPC<br/>the public API and partner webhooks use REST
```

```
  scanner --WebSocket--> ingest --produce--> KAFKA scan-events
     ^                      |                    |        |
     +--- "accepted" -------+          group tracking   group notifications
                                             |                |
                                     SSE --> browser    RabbitMQ sms.send --> SMS workers
                                                         (retry, DLQ, priority)

  between services: gRPC        public API and partner webhooks: REST
```

| Boundary | Choice | Decisive reason |
|---|---|---|
| Partner integrations to public API | **REST** | Third parties, any language, cacheable lookups, meaningful status codes |
| Customer portal UI to backend | **GraphQL** (BFF) | Many screens, web and mobile, varied nested data |
| Service to service | **gRPC** | Both ends ours; contract, deadlines, multiplexing |
| Depot scanner app | **WebSockets** | Frequent messages both ways |
| Live tracking page | **SSE** | Server to client only; auto resume via `Last-Event-ID` |
| Scan events between services | **Kafka** | Facts, many consumers, replay, per-shipment ordering |
| Label rendering, SMS sending | **RabbitMQ** | Work units, per-message retry with delay, priority |
| Outbound to partners | **Webhooks** (REST POST) with retries and signatures | The partner's API, not ours, defines the contract |

## 131.8 Saying It in an Interview

| Decision | A good one-sentence answer |
|---|---|
| REST public API | "REST for the public tracking API, because integrators use every language, lookups are cacheable at the CDN, and 404 and 429 mean something to their retry logic." |
| GraphQL | "A GraphQL BFF for our own apps, because forty screens need different slices; I'll bound query cost and batch resolvers with DataLoader." |
| gRPC internally | "gRPC between services for the typed contract, deadline propagation, and multiplexing; I'll use L7 or client-side load balancing so HTTP/2 connections don't pin to one backend." |
| SSE | "SSE for live tracking, since the page only listens; the browser reconnects and resumes from `Last-Event-ID` for free." |
| WebSockets | "WebSockets for chat, with a Redis pub/sub or Kafka fan-out layer so a message reaches whichever instance holds the recipient's socket." |
| Kafka vs RabbitMQ | "Kafka for scan events because four services consume them independently and we replay after bugs; RabbitMQ for label jobs because each needs its own retry and express jobs go first." |

**Phrases that cost points:** "gRPC because it's faster" (say what the speed buys and what it costs at the load balancer), "WebSockets for notifications" (SSE or push notifications usually suffice), "Kafka as a queue" without addressing per-message retry and head-of-line blocking, and "GraphQL replaces REST" for a public API.

## 131.9 Quick Reference

```
REST vs GRAPHQL
  Decides:  who is the client, how many shapes do they need?
  REST:     public, cacheable, status codes, universal tooling.
  GraphQL:  own UIs, many screens, one round trip; cost limits + DataLoader.

REST vs gRPC
  Decides:  are both ends yours, and is a browser involved?
  REST:     edge, browsers, third parties, debuggability.
  gRPC:     internal, typed contract, HTTP/2, streaming, deadlines.
  Trap:     HTTP/2 behind an L4 balancer pins traffic to one backend.

HTTP vs WEBSOCKETS
  Decides:  must the server push promptly and often?
  Trade:    request rate (polling) vs connection count (push).
  Push costs: fan-out layer, deploy drains, heartbeats, auth expiry, backpressure.

WEBSOCKETS vs SSE
  Decides:  does the client SEND on the same channel?
  SSE:      one way, plain HTTP, auto reconnect and resume.
  WS:       two way, binary, you manage reconnection.

KAFKA vs RABBITMQ
  Decides:  distributing FACTS or distributing WORK?
  Kafka:    log, consumer groups, replay, ordering per partition, high throughput.
  RabbitMQ: per-message ack, retry with delay, priority, routing, any consumer count.
```

## 131.10 Further Reading

- Roy Fielding's dissertation, chapter 5, for what REST actually specifies (and how little of it most "REST APIs" use).
- The GraphQL specification and the GraphQL Foundation's best practices, including persisted queries and pagination.
- GitHub's and Shopify's GraphQL API documentation, for cost-based limits in production.
- The gRPC documentation on load balancing, deadlines, and status codes, and the Protocol Buffers language guide on schema evolution.
- RFC 6455 (The WebSocket Protocol) and the WHATWG HTML specification's section on Server-Sent Events.
- Jay Kreps, "The Log: What every software engineer should know about real-time data's unifying abstraction", for why Kafka is a log rather than a queue.
- The RabbitMQ documentation on reliability, quorum queues, and dead lettering.
- In this book: Chapters 53 and 54 for Kafka and RabbitMQ, 55 for pub/sub, 56 for event-driven architecture, 69 to 74 for the protocols, 72 for HTTP/2 and HTTP/3 underneath gRPC and SSE, 30 for load balancing long-lived connections, and Chapter 142 for the technology selection guide.

---

**Next chapter: Chapter 132, Architecture Comparisons.** The two decisions that shape everything above the data and protocol layers: monolith or microservices, and scaling up or scaling out, with the decision trees for choosing between them and the order in which a growing system usually meets them.
