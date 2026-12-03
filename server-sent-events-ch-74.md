# Chapter 74: Server Sent Events

## 74.1 Problem Statement

The public tracking page shows a recipient where their parcel is. It used to poll `GET /track/{code}` every five seconds. At the evening peak, 180,000 pages are open, which is **36,000 requests per second, 97 percent of them returning "nothing has changed"**, each paying for TLS, authentication of the tracking token, and a PostgreSQL read. Polling is the single largest load on the public API, and an update still takes up to five seconds to appear.

The team replaces polling with Server Sent Events. One endpoint, plain HTTP, and the browser's `EventSource` handles reconnection. It works perfectly on a laptop. In production it fails four ways.

**Events arrive in clumps, minutes late.** nginx buffers proxied responses by default, and the gateway's compression filter waits for enough bytes to compress efficiently. A tracking stream produces a few hundred bytes an hour, so events sit in buffers until a heartbeat-free stream finally fills or closes. Recipients see "Out for delivery" after the driver has already knocked.

**Two hundred viewers is the ceiling.** The first implementation is a controller method that loops, sleeps for a second, and checks for changes. Each open page holds a Tomcat request thread for as long as it is open, and Tomcat's default pool is 200 threads. At 200 open pages per instance, every other request, including health checks, queues. The load balancer marks the instances unhealthy one by one, and the remaining instances inherit their viewers and fail faster.

**The seventh tab freezes.** Operations staff at a large retail customer track dozens of shipments, one browser tab each. Their corporate proxy speaks only HTTP/1.1, where a browser allows six connections per origin. Six `EventSource` streams occupy all six, so the seventh tab, and every ordinary API call from any tab, waits forever for a connection that will never free up.

**And every reconnect loses events.** The load balancer's 60-second idle timeout closes quiet streams. `EventSource` reconnects within a few seconds, exactly as designed, but the server never sent an `id:` field, so the browser has no `Last-Event-ID` to send back and anything published in the gap is gone. After each deploy, 180,000 browsers reconnect within the same three seconds.

**SSE is the simplest real-time transport on the web, and it is simple because it is nothing more than a slow HTTP response. Every component that assumes responses are short, complete, buffered, and cheap to hold open has to be told otherwise, and the resume mechanism only works if the server numbers its events.**

## 74.2 Why This Problem Exists

**Most real-time features are one-way.** A tracking page, a dashboard, a build log, a price ticker, a notification badge, a language model writing its answer: the server talks and the client listens. Chapter 73's two-way channel and everything it requires are more than these need.

**HTTP responses can already be streamed.** Nothing in HTTP requires a response to finish quickly. A response that writes a line, waits, and writes another is valid HTTP, and SSE standardises the format of those lines and the browser behaviour around them.

**But the whole HTTP ecosystem is optimised for short responses.** Proxies buffer to protect backends from slow clients (Chapter 29). Compression waits for enough data. Thread-per-request servers assume a request finishes in milliseconds. Load balancers close connections that look idle. Each of those is correct for ordinary traffic and wrong for a stream.

**Browsers ration connections under HTTP/1.1.** Six per origin, shared across every tab, was a sensible limit for page loads and is a hard ceiling for long-lived streams.

**And automatic reconnection is not automatic resume.** The browser reconnects by itself. Whether it resumes where it left off depends entirely on the server labelling events and being able to replay from a label.

## 74.3 Real World Analogy

Live radio commentary of a match, with a numbered transcript.

**You tune in and listen.** You never speak back to the commentator; if you want something, you use a different channel, like phoning the station. That is the one-way shape of SSE, with ordinary HTTP requests as the phone line.

**Each item the commentator reads has a number.** "Item 482: goal." If your signal drops and comes back, your radio automatically tells the station "the last item I heard was 482", and the station reads you 483 onward before continuing live. **That is `id:` and `Last-Event-ID`, and it only works because the commentator numbered the items.** A commentator who never numbers them cannot help you catch up.

**Now the problems.** A relay transmitter that records ten minutes and then plays them all at once is proxy buffering. A household with only six radios, where every radio tuned to the match is one fewer for anything else, is the HTTP/1.1 connection limit. A station that keeps one commentator per listener, rather than one commentator broadcasting to everyone, is a thread per stream. And a long silence during a dull match, after which the relay assumes the station has closed and switches off, is the idle timeout that the commentator avoids by saying "still here" every twenty seconds.

## 74.4 Simple Explanation

**The client makes one `GET` request. The server responds with `Content-Type: text/event-stream` and never finishes the response.** Whenever something happens, it writes an event as a few lines of text.

```http
GET /api/v1/track/TRK-48213/stream HTTP/1.1
Accept: text/event-stream
Last-Event-ID: 90418

HTTP/1.1 200 OK
Content-Type: text/event-stream
Cache-Control: no-cache
X-Accel-Buffering: no

retry: 4200

id: 90422
event: status
data: {"status":"OUT_FOR_DELIVERY","at":"2026-12-03T17:42:10Z"}

: heartbeat

id: 90431
event: eta
data: {"window":"18:10-18:30"}

```

**The browser does the rest:**

```javascript
const source = new EventSource('/api/v1/track/TRK-48213/stream');

source.addEventListener('status', e => renderStatus(JSON.parse(e.data)));
source.addEventListener('eta',    e => renderEta(JSON.parse(e.data)));

// Reconnection is automatic. On reconnect the browser sends the last
// id it saw as Last-Event-ID, and the server replays from there.
source.onerror = () => showReconnectingBadge();
```

**SSE against WebSockets:**

| | Server Sent Events | WebSockets (Chapter 73) |
|---|---|---|
| Direction | **Server to client** | Both ways |
| Protocol | **Plain HTTP** | Upgrade to a separate protocol |
| Data | UTF-8 text | Text or binary |
| Reconnect | **Built into the browser** | You build it |
| Resume | **Built in, via `id` and `Last-Event-ID`** | You build it |
| Works with HTTP/2 multiplexing | **Yes, naturally** | Only with RFC 8441 support |
| Proxies, auth, CORS, caching rules | **Ordinary HTTP rules** | Special handling |
| Browser connection limit under HTTP/1.1 | **Counts against six per origin** | Separate, larger limit |

**The rule:** if the client only needs to receive, use SSE and send the occasional client action as an ordinary HTTP request. Use a WebSocket only when the client sends frequently on the same channel.

## 74.5 Technical Deep Dive

### 74.5.1 The wire format

The format is defined in the WHATWG HTML Living Standard. A stream is UTF-8 text, read line by line. **A blank line dispatches the event built from the lines before it.**

| Line | Meaning |
|---|---|
| `data: <text>` | Event payload. Several `data:` lines are joined with newlines into one payload |
| `event: <name>` | Event type; the browser dispatches it to listeners for that name. Default is `message` |
| `id: <text>` | Sets the stream's last event ID, which the browser sends back as `Last-Event-ID` on reconnect |
| `retry: <ms>` | Sets the browser's reconnection delay for this stream |
| `: <anything>` | A comment. Ignored by the browser, **perfect as a heartbeat** |

```
id: 90422            <- remembered by the browser
event: status        <- dispatched to addEventListener('status', ...)
data: {"a":1,        <- payload line 1
data:  "b":2}        <- payload line 2, joined with "\n"
                     <- blank line: dispatch now
```

**Four rules that matter in production:**

1. **No blank line, no event.** A payload containing a raw newline breaks the framing. Serialise JSON on one line, or split it across `data:` lines.
2. **`id` persists until changed.** An event without an `id` leaves the previous one in place, so number every event you might need to resume after.
3. **Text only.** Binary must be encoded, typically base64, at a one third size penalty. If you stream binary, SSE is the wrong tool.
4. **Comments are free heartbeats.** A line beginning with a colon keeps every middlebox from treating the stream as idle and costs a few bytes.

### 74.5.2 The browser side, and its limits

`EventSource` is a small state machine: `CONNECTING`, `OPEN`, `CLOSED`.

**It reconnects by itself** after a network error or a cleanly closed response, waiting the `retry` interval, and sends `Last-Event-ID` with the last `id` it saw. The specification allows browsers to add backoff after repeated failures but requires no jitter, so **if the server wants reconnections spread out, the server should send a randomised `retry:` value per connection.** That one line is the cheapest fix for Section 74.1's post-deploy stampede.

**It stops for good** if the server responds with a status other than 200 or a content type other than `text/event-stream`. The conventional way for a server to say "stop, there is nothing more for you" is `204 No Content`, for example when the shipment is delivered and the page needs no further updates.

**Its constraints are the price of its simplicity:**

| Constraint | Consequence | Workaround |
|---|---|---|
| `GET` only | No request body | Put parameters in the URL; act through separate `POST`s |
| No custom headers | No `Authorization: Bearer` | Same-site cookie, or a short-lived single-use token in the URL (Chapter 73's ticket) |
| Fixed reconnect logic | No jitter, no custom backoff | Server-sent randomised `retry:` |
| Text only | Binary costs base64 overhead | Use WebSockets or plain HTTP downloads |

**When those constraints bite,** clients use `fetch` with a streaming response body and parse the event format themselves; small libraries do this and add custom headers, `POST` bodies, and controllable retry. That is how language model APIs are consumed, covered in Section 74.5.6. You keep the wire format and lose the built-in reconnect and resume, so you must implement them if you need them.

**The tracking page needs no custom headers.** The tracking code in the URL is the capability: anyone holding the SMS link may see the status, which is also how the non-streaming page works. Pages for authenticated customers use the same-site session cookie.

### 74.5.3 The server side in Spring

Section 74.1's 200-viewer ceiling came from holding a thread per stream. **A stream must not hold a thread while it waits.** Spring MVC's `SseEmitter` uses Servlet asynchronous processing: the controller returns immediately, the request thread goes back to the pool, and the open response is held as an object that any thread can write to later.

**The design:** a durable, numbered event history already exists in PostgreSQL, because the tracking page always showed history. Its primary key is a monotonic `bigserial`, which serves directly as the SSE `id`. Live events arrive on a Redis channel (Section 74.5.5). On connect, the server registers for live events first, replays everything after `Last-Event-ID` from PostgreSQL, then releases the live events that arrived during the replay, sending each event exactly once and in order.

```java
@RestController
@RequestMapping("/api/v1/track")
public class TrackingStreamController {

    private static final long MAX_STREAM_LIFETIME_MS = Duration.ofMinutes(30).toMillis();

    private final TrackingEventRepository events;   // PostgreSQL shipment_events
    private final StreamRegistry registry;          // tracking code -> open streams

    @GetMapping(path = "/{code}/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public ResponseEntity<SseEmitter> stream(
            @PathVariable String code,
            @RequestHeader(value = "Last-Event-ID", required = false) Long lastEventId) {

        if (events.isDelivered(code)) {
            return ResponseEntity.noContent().build();   // 204: the browser stops reconnecting
        }

        // Explicit lifetime. Without it Tomcat's 30 s async default applies,
        // and a deliberate finite lifetime also rebalances streams across
        // instances as they reconnect.
        SseEmitter emitter = new SseEmitter(MAX_STREAM_LIFETIME_MS);
        ResumableStream stream = new ResumableStream(emitter, jitteredRetryMs());

        registry.add(code, stream);                      // 1. live events now BUFFER
        emitter.onCompletion(() -> registry.remove(code, stream));
        emitter.onTimeout(emitter::complete);
        emitter.onError(e -> registry.remove(code, stream));

        long after = lastEventId == null ? 0 : lastEventId;
        events.findAfter(code, after, 500)               // 2. replay the gap, in order
              .forEach(stream::sendReplay);
        stream.goLive();                                 // 3. flush buffered live events

        return ResponseEntity.ok()
                .header(HttpHeaders.CACHE_CONTROL, "no-cache, no-transform")
                .header("X-Accel-Buffering", "no")       // tell nginx not to buffer this response
                .body(emitter);
    }

    private static long jitteredRetryMs() {
        return ThreadLocalRandom.current().nextLong(2_000, 15_000);
    }
}
```

```java
// One per open stream. Replay and live delivery overlap briefly; this
// class guarantees each event is sent once and never out of order.
final class ResumableStream {

    private final SseEmitter emitter;
    private final List<TrackingEvent> pending = new ArrayList<>();
    private boolean live = false;
    private long lastSentId = 0;

    ResumableStream(SseEmitter emitter, long retryMs) {
        this.emitter = emitter;
        send(SseEmitter.event().reconnectTime(retryMs).comment("connected"));
    }

    synchronized void onLiveEvent(TrackingEvent e) {
        if (!live) { pending.add(e); return; }           // replay still running
        sendIfNew(e);
    }

    synchronized void sendReplay(TrackingEvent e) { sendIfNew(e); }

    synchronized void goLive() {
        pending.forEach(this::sendIfNew);                // ids already replayed are skipped
        pending.clear();
        live = true;
    }

    synchronized void heartbeat() { send(SseEmitter.event().comment("hb")); }

    private void sendIfNew(TrackingEvent e) {
        if (e.id() <= lastSentId) return;
        send(SseEmitter.event()
                .id(String.valueOf(e.id()))
                .name(e.type())                          // "status", "eta", ...
                .data(e.payloadJson(), MediaType.APPLICATION_JSON));
        lastSentId = e.id();
    }

    private void send(SseEmitter.SseEventBuilder event) {
        try {
            emitter.send(event);
        } catch (IOException | IllegalStateException clientGone) {
            emitter.completeWithError(clientGone);       // registry cleanup via onError
        }
    }
}
```

```sql
-- The replay query. The index makes it a short range scan per reconnect.
-- CREATE INDEX ON shipment_events (tracking_code, id);
SELECT id, event_type, payload
FROM   shipment_events
WHERE  tracking_code = :code
  AND  id > :lastEventId
ORDER  BY id
LIMIT  500;
```

**A scheduler sends a comment heartbeat** to every registered stream every 20 seconds, which keeps load balancers and NATs from expiring the connection and reveals dead clients, because a write to a closed connection throws and the stream is removed. Without heartbeats, a server learns that a viewer left only when it next has an event for them, which for a quiet shipment may be hours.

**`SseEmitter.send` writes to the response, and a write can block** when a client stops reading and its socket buffer fills. The fan-out path should therefore hand sends to a bounded executor, or use Spring WebFlux, whose `Flux<ServerSentEvent<T>>` return type is non-blocking end to end and applies backpressure per subscriber:

```java
@GetMapping(path = "/{code}/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public Flux<ServerSentEvent<String>> stream(@PathVariable String code) {
    Flux<ServerSentEvent<String>> heartbeats = Flux.interval(Duration.ofSeconds(20))
            .map(i -> ServerSentEvent.<String>builder().comment("hb").build());
    return Flux.merge(liveUpdates.forCode(code), heartbeats)
               .onBackpressureLatest();   // a slow client gets the newest state, not a backlog
}
```

**The resume logic is the same in both stacks.** The framework changes how threads are used, not the need to number, replay and deduplicate.

### 74.5.4 The intermediaries

Section 74.1's clumped events were not a bug in the application. **Every hop that buffers, compresses, caches or times out must be configured for streaming, and each one defaults to the opposite.**

| Hop | Default behaviour | Fix |
|---|---|---|
| nginx | `proxy_buffering on`: collects the response before sending | `proxy_buffering off` on the route, or the `X-Accel-Buffering: no` response header |
| Compression (gateway, nginx `gzip`, Spring) | Waits for enough data to compress | Exclude `text/event-stream`, or flush per event |
| Caches and CDNs | May cache or buffer the response | `Cache-Control: no-cache, no-transform`; configure the CDN to pass streams through |
| Load balancers | Close connections idle for 60 seconds or so | Heartbeat comment every 15 to 30 seconds |
| Proxy read timeouts | nginx `proxy_read_timeout` 60 seconds | Raise it on stream routes; the heartbeat also resets it |
| Browser under HTTP/1.1 | Six connections per origin, across all tabs | **Serve over HTTP/2**, or share one stream across tabs |

```nginx
location ~ ^/api/v1/track/[^/]+/stream$ {
    proxy_pass          http://tracking_api;
    proxy_http_version  1.1;
    proxy_set_header    Connection "";
    proxy_buffering     off;      # send each event as soon as it is written
    proxy_cache         off;
    gzip                off;
    proxy_read_timeout  1h;       # heartbeats every 20 s keep it alive anyway
}
```

**The six-connection limit disappears under HTTP/2,** because every `EventSource` becomes one stream on a shared connection, and servers typically allow a hundred or more concurrent streams (Chapter 72). That is the real fix for Section 74.1's frozen seventh tab, and it is one of the strongest reasons to serve SSE over HTTP/2. **When a client may be stuck on HTTP/1.1,** for instance behind a corporate proxy, the page can elect one tab to hold a single stream for all the shipments that user is watching and share events with the others through a `BroadcastChannel` or a `SharedWorker`. Either way, a page should never open more than one stream per origin per tab.

**Test streaming through the real path,** not against `localhost`. `curl -N` disables curl's own buffering and shows events as they arrive, so running it against the public URL immediately shows whether anything in between is holding them.

### 74.5.5 Fan-out and scale

**SSE fan-out is Chapter 73's problem with an easier answer.** An event for shipment TRK-48213 is produced by the shipment service; the viewer's stream is held by one API instance among twelve. The same relay pattern applies: one consumer reads the Kafka topic once and publishes to Redis. Each instance subscribes for the tracking codes it is currently streaming.

**What is easier than Chapter 73:**

- **No affinity is needed.** Any instance can serve any reconnecting client, because resume state is the `Last-Event-ID` the browser carries plus the durable history in PostgreSQL.
- **Nothing flows upward,** so there is no command routing and no registry for one-to-one messages.
- **Losing a pub/sub message is harmless** as long as the stream reconnects eventually, because resume reads from the durable log rather than from the live channel.

**Channel granularity is the main design choice.** One Redis channel per tracking code means 180,000 subscriptions across the fleet at peak, which Redis handles, at the cost of subscription churn as pages open and close. The alternative is a fixed number of bucket channels, say 1,024, chosen by hashing the tracking code, with each instance subscribing to the buckets it needs and filtering locally. Buckets bound the subscription count at the cost of receiving some events no local viewer wants.

**The numbers, compared with polling:**

```
POLLING (before)
  180,000 pages / 5 s                 = 36,000 requests/s
  each: TLS, token check, DB read     -> the largest load on the API

SSE (after)
  180,000 open streams / 12 instances = 15,000 streams per instance
  heartbeats: 180,000 / 20 s          = 9,000 comment writes/s, a few bytes each,
                                        no DB, no auth
  real events: ~1 per shipment per hour while viewed
                                      = ~50 events/s fleet-wide
  reconnects (30 min lifetime, jittered)
                                      = ~100/s, each a short indexed range scan
```

**The cost moved from requests per second to concurrent connections,** which is the trade every push transport makes. Fifteen thousand idle streams per instance cost memory and file descriptors, not CPU, as Section 73.5.8 showed. Scale the stream tier on connection count, and give it the same draining discipline as Chapter 24: on shutdown, stop accepting streams, send each a randomised `retry:` of up to a minute, and complete them gradually, so reconnections arrive spread out at other instances.

### 74.5.6 Streaming responses: the language model case

**Server Sent Events has become the standard way to stream generated text** from large language model APIs. Anthropic's Messages API and OpenAI's APIs both stream responses as `text/event-stream`. Anthropic's stream uses named events such as `message_start`, `content_block_delta` and `message_stop`, plus periodic `ping` events; OpenAI's chat completions stream sends `data:` lines and ends with `data: [DONE]`.

This use differs from the tracking page in three ways that teach something about the protocol:

| | Tracking page | Model output stream |
|---|---|---|
| Request | `GET`, via `EventSource` | **`POST`** with a JSON body, via `fetch` streaming |
| Lifetime | Open-ended | One response, ends when generation ends |
| Resume | Essential, via `Last-Event-ID` | Usually none: a dropped stream means retrying the request |

**The format survives without the browser API.** Because these requests are `POST`s with authorisation headers, clients cannot use `EventSource`, so they read the response body as a stream and parse the event format themselves. The value of SSE here is not reconnection; it is a simple, line-oriented framing that every HTTP stack, proxy and language can produce and consume.

**The proxy lessons apply with extra force.** A buffering proxy in front of a streaming model endpoint turns a token-by-token answer into a long wait followed by a wall of text, which is the whole user experience lost. The same `proxy_buffering off`, compression exclusions and heartbeat events apply, and the providers' own `ping` events exist for the same idle-timeout reason as Section 74.5.3's comments.

### 74.5.7 Choosing a transport

| Need | Best fit | Why |
|---|---|---|
| Updates every few minutes, tolerant of delay | **Polling** with `ETag` and a sensible interval | Simplest; cacheable; no connection state |
| Server to client, live, browser | **SSE** | Plain HTTP, built-in reconnect and resume |
| Frequent messages both ways | **WebSocket** (Chapter 73) | Two-way channel, binary support |
| Streaming one generated response | **SSE format over `fetch`** | Simple framing for a single long response |
| Service to service streaming | **gRPC streaming** (Chapter 70) | Typed, multiplexed, flow-controlled |
| Mobile app in the background | **Push notifications** (APNs, FCM) | No transport keeps a socket alive for a backgrounded app; Chapter 122 |
| Legacy environments where streaming breaks | **Long polling** | Ordinary requests that intermediaries understand |

**Do not overlook polling.** For a page whose data changes every few minutes and whose users tolerate a short delay, polling with conditional requests (`If-None-Match`, `304 Not Modified`) and a CDN in front can be cheaper than holding a connection per viewer. Section 74.1's polling was wasteful because it was every five seconds, uncached, and authenticated per request, not because polling is wrong.

## 74.6 Architecture Diagram

```mermaid
graph TB
    B[Browser: EventSource<br/>sends Last-Event-ID on reconnect] -->|HTTP/2, one stream per tab| E[Edge / nginx<br/>proxy_buffering off, gzip off<br/>read timeout above heartbeat]
    E --> LB[Load balancer<br/>no affinity needed]
    LB --> A1[API instance 1<br/>SseEmitter, async, no thread held]
    LB --> A2[API instance 12]

    SS[Shipment service] --> K[(Kafka: shipment events)]
    SS --> PG[(PostgreSQL shipment_events<br/>bigserial id = SSE id)]
    K --> R[Relay: one consumer group]
    R -->|PUBLISH track:code| RD[(Redis pub/sub)]
    RD -->|codes with local viewers| A1
    RD --> A2
    PG -.->|replay id > Last-Event-ID| A1
    PG -.-> A2
```

```
 browser tabs  (EventSource, HTTP/2: no six-connection ceiling)
     |   reconnect sends Last-Event-ID; server-sent retry is jittered
     v
 EDGE (nginx)   proxy_buffering off | gzip off | no-transform | read timeout 1h
     |
 LOAD BALANCER  any instance can serve any reconnect: NO affinity
     |
  +--+---------------------------+
  v                              v
 API 1 ... API 12     SseEmitter (async: no thread per viewer)
  ^      ^            heartbeat comment every 20 s
  |      |            30 min max lifetime, drained with jittered retry
  |      |
  |      +---- replay: SELECT ... WHERE id > Last-Event-ID  <--- POSTGRESQL
  |                                                             (durable, numbered)
  +---- live: SUBSCRIBE track:<code>  <--- REDIS PUB/SUB <--- RELAY <--- KAFKA
        (loss here is harmless: resume reads the durable log)
```

**The property that makes SSE cheaper to operate than WebSockets is visible in the diagram: resume state lives in the browser (`Last-Event-ID`) and in the database, so the stream tier holds nothing that cannot be rebuilt by reconnecting anywhere.**

## 74.7 Request Flow

A recipient's stream surviving an idle timeout and a deploy:

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as API instance 3
    participant A2 as API instance 9
    participant R as Redis pub/sub
    participant P as PostgreSQL

    B->>A: GET /track/TRK-48213/stream
    A->>R: SUBSCRIBE track:TRK-48213 (buffer live)
    A->>P: events id > 0
    P-->>A: 90401, 90418
    A-->>B: retry: 8300, id 90401, id 90418
    Note over A: goLive(): flush buffered live events, skip ids already sent
    loop every 20 s
        A-->>B: ": hb"
    end
    R-->>A: event 90422 OUT_FOR_DELIVERY
    A-->>B: id: 90422, event: status
    Note over A: deploy: instance 3 drains, completes the stream
    Note over B: waits its jittered 8.3 s, then reconnects
    R-->>A2: event 90431 published during the gap (no viewer yet)
    B->>A2: GET .../stream, Last-Event-ID: 90422
    A2->>R: SUBSCRIBE track:TRK-48213
    A2->>P: events id > 90422
    P-->>A2: 90431
    A2-->>B: id: 90431, event: eta
    Note over B,A2: nothing missed, nothing duplicated, different instance
```

1. **Live events are buffered before the replay starts,** so nothing published during the replay is lost.
2. **The replay comes from the durable table,** not from the live channel, so events published while no instance was listening are still recovered.
3. **Heartbeat comments keep the connection alive** through every idle timeout and detect departed viewers.
4. **The jittered `retry:` spreads reconnections** after a deploy across seconds instead of a single instant.
5. **The reconnect lands on a different instance** and resumes correctly, because the resume state travelled with the browser.

## 74.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Event `id` | Resume point | Absent, so reconnects lose events | Monotonic id on every event, from the durable store |
| Replay source | Fills the gap after reconnect | Replaying from the live channel, which forgets | Durable, indexed, numbered history |
| Replay and live merge | Correct ordering at connect | Duplicates or out-of-order events | Buffer live, replay, flush skipping sent ids |
| Async response | Holds the stream without a thread | Thread per viewer, 200-viewer ceiling | `SseEmitter` or WebFlux |
| Stream lifetime | Bounds and rebalances connections | Tomcat's 30 s async default, or infinite | Explicit lifetime, around 30 minutes |
| Heartbeat comment | Defeats idle timeouts, finds dead clients | Silent drops; leaked emitters | Comment every 15 to 30 s |
| `retry:` field | Controls reconnect delay | Synchronised reconnection storms | Randomised per connection |
| Proxy buffering | Normally protects backends | Events delayed by minutes | `proxy_buffering off`, `X-Accel-Buffering: no` |
| Compression | Saves bandwidth | Holds events until enough data | Exclude `text/event-stream` |
| Browser connection pool | Limits concurrent connections | Six per origin under HTTP/1.1 | HTTP/2; one shared stream across tabs |
| Fan-out channel | Delivers live events to instances | Missed messages during blips | Harmless with durable resume |
| `204` response | Ends the stream deliberately | Endless reconnects for finished data | Return 204 when nothing more will come |

## 74.9 Production Example

**Shopify rebuilt the live map for its Black Friday Cyber Monday event on Server Sent Events,** and wrote about it in a 2022 engineering post. The map streams sales activity to a public page with a large audience at a predictable peak. The earlier version had used WebSockets; for data flowing only from server to browser, they found SSE simpler to build and operate, with ordinary HTTP load balancing and built-in reconnection, while still meeting their latency goals. It is the clearest published account of Section 74.4's rule applied at scale.

**Wikimedia's EventStreams** service exposes the live stream of edits across Wikipedia and its sister projects as a public SSE endpoint, backed by Kafka. It supports resuming through `Last-Event-ID`, where the ID encodes the position in the underlying Kafka topics, which is Section 74.5.3's design with Kafka playing the role of the durable, numbered history.

**Language model APIs** from Anthropic, OpenAI and others stream responses as `text/event-stream`, as Section 74.5.6 describes, and their documentation is a good reference for named event types, heartbeat `ping` events, and error events delivered mid-stream after a `200` status has already been sent. That last detail is worth noticing: once streaming has begun the status code cannot change, so errors must become events in the stream.

**The Mercure protocol,** used widely in the PHP and Symfony ecosystem, is built on SSE and standardises a hub that fans events out to subscribers, with authorisation and history for reconnection, which is Section 74.5.5's relay packaged as a product.

## 74.10 Advantages

- **Plain HTTP:** works with existing proxies, load balancers, CORS, cookies and HTTP/2 once buffering is off.
- **Reconnection is built into the browser,** with a server-controlled delay.
- **Resume is built in** through `id` and `Last-Event-ID`.
- **No affinity needed,** since resume state travels with the client.
- **Simple wire format,** easy to produce from any language and to debug with `curl -N`.
- **Multiplexes naturally over HTTP/2,** removing the connection limit.
- **Far cheaper than frequent polling** for data that changes unpredictably.

## 74.11 Limitations

- **One direction only;** client actions need separate requests.
- **UTF-8 text only;** binary costs base64 overhead.
- **`EventSource` cannot send custom headers or use `POST`.**
- **Six connections per origin under HTTP/1.1,** shared across tabs.
- **Buffering intermediaries break it silently,** and every one must be configured.
- **No jitter in browser reconnects** unless the server randomises `retry:`.
- **Errors after the response starts** cannot change the status code.
- **No delivery acknowledgement:** the server cannot know the client processed an event.

## 74.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| SSE over polling | Instant updates, no empty requests | Connection per viewer | Latency up to the poll interval and wasted load |
| SSE over WebSockets | Plain HTTP, built-in reconnect and resume | One-way, text only | Two-way channel, with everything Chapter 73 builds |
| Durable replay log | Lossless resume after any gap | A numbered, indexed history | Events lost at every reconnect |
| Short heartbeat | Survives idle timeouts; finds dead clients | Constant small writes | Silent drops and leaked streams |
| Finite stream lifetime | Rebalances and recycles connections | Periodic reconnects | Skewed instances after deploys |
| Randomised `retry:` | Spread-out reconnections | Slightly slower recovery for some clients | Synchronised storms |
| Channel per key | Instances receive only relevant events | Subscription churn | Bucket channels with local filtering |
| HTTP/2 | No six-connection ceiling | Requires HTTP/2 end to end at the client edge | Tabs blocking each other |
| WebFlux | Non-blocking, backpressure per client | Reactive programming model | Blocking sends needing an executor |

The trade at the centre: **SSE gives up the client's ability to talk back on the same channel, and in exchange inherits all of HTTP: its infrastructure, its security model, and a reconnect-and-resume mechanism already built into every browser.** For the majority of real-time features, that is the right trade.

## 74.13 Common Mistakes

- **No `id:` on events,** so `Last-Event-ID` never arrives and every reconnect loses data.
- **Replaying from the live channel** instead of a durable history.
- **Holding a thread per stream** with a sleep loop in a controller.
- **Leaving the async timeout at the server default,** so streams end every 30 seconds.
- **Proxy buffering and compression left on** for stream routes.
- **No heartbeat,** so idle timeouts close quiet streams and dead clients are never noticed.
- **One `EventSource` per widget or per shipment** on an HTTP/1.1 origin.
- **Using SSE for two-way traffic,** with a `POST` per message at high frequency.
- **Constant `retry:` for every client,** synchronising reconnections after a deploy.
- **Never sending `204`** for streams that have nothing more to say.
- **Testing only against `localhost`,** where no intermediary buffers anything.
- **Sending a long-lived bearer token in the stream URL.**

## 74.14 Interview Questions

1. When would you choose SSE over WebSockets, and when not?
2. How does an SSE client resume after a disconnect, and what must the server do for it to work?
3. Events reach the browser in bursts minutes late, though the server sends them immediately. What do you check?
4. Why does a user with seven tabs open see the seventh tab hang, and how do you fix it?
5. How do you serve 15,000 concurrent SSE streams from one instance?
6. How do you prevent a reconnection storm after deploying the SSE tier?
7. Why do language model APIs use SSE, and why can their clients not use `EventSource`?
8. How do you fan out events to SSE streams held across twelve instances?
9. When is plain polling better than SSE?
10. What happens if an error occurs after the stream has started?

## 74.15 Production Best Practices

- **Number every event** with a monotonic id from a durable store, and support replay from `Last-Event-ID`.
- **Buffer live events while replaying,** then flush, skipping ids already sent.
- **Never hold a thread per stream:** `SseEmitter` with async processing, or WebFlux.
- **Set an explicit stream lifetime,** around 30 minutes, and let clients reconnect.
- **Send a comment heartbeat every 15 to 30 seconds.**
- **Disable buffering, compression and caching** on stream routes at every hop; send `X-Accel-Buffering: no` and `Cache-Control: no-cache, no-transform`.
- **Serve SSE over HTTP/2,** and open at most one stream per origin per tab.
- **Randomise `retry:` per connection,** and drain gradually on shutdown.
- **Return `204`** when a stream has nothing more to deliver.
- **Fan out through a relay** that reads the source once; treat pub/sub as best effort.
- **Use cookies or single-use tokens** for authentication, never long-lived tokens in URLs.
- **Test through the production path** with `curl -N`.
- **Monitor open streams per instance, reconnect rate, replay sizes and time from event to delivery.**

## 74.16 Summary

Server Sent Events streams events from server to client over an ordinary HTTP response that simply never finishes. The client sends one `GET`, the server answers with `text/event-stream`, and each event is a few lines of text ended by a blank line. The browser's `EventSource` parses the stream, reconnects automatically, and on reconnection sends back the last event id it saw, so the server can resume from exactly that point. Because it is plain HTTP, it works with existing proxies, load balancers, cookies and HTTP/2, which is why it is usually the right choice whenever data flows only one way.

**Its simplicity is also its trap.** Section 74.1's failures all came from infrastructure built for short responses. Proxies and compression filters buffered events until they were minutes old. A controller that held a thread per viewer capped each instance at two hundred streams and took down health checks with it. HTTP/1.1's six connections per origin, shared across tabs, froze the seventh tab. And because the server never sent event ids, the browser's built-in reconnection resumed nothing, so every idle timeout and every deploy lost updates.

**The fixes are each small and each necessary.** Number every event with an id from a durable, indexed history and replay from `Last-Event-ID`, buffering live events during the replay so nothing is lost or duplicated. Hold streams asynchronously with `SseEmitter` or WebFlux, with an explicit lifetime. Send a comment heartbeat every twenty seconds or so. Turn off buffering, compression and caching on stream routes at every hop. Serve over HTTP/2 so streams multiplex instead of consuming connections. And send a randomised `retry:` per connection, so a deploy spreads reconnections out.

**Compared with WebSockets, SSE needs no affinity, no registry and no custom resume protocol,** because resume state travels in the browser and lives in the database, so any instance can serve any reconnect. Compared with polling, it removes the empty requests and the delay. Its limits are real: one direction, text only, no custom headers in `EventSource`, and no acknowledgements. When the client must talk back frequently, Chapter 73's WebSocket is the tool. When the client only listens, which describes most live features from tracking pages to streaming model output, SSE is the simplest transport that works.

## 74.17 Quick Revision Notes

- **SSE = one `GET`, response `text/event-stream` that never ends.** Server to client only, UTF-8 text.
- **Fields:** `data:` (joined by newlines), `event:` (listener name), **`id:` (resume point)**, `retry:` (reconnect ms), `:` comment (**heartbeat**). Blank line dispatches.
- **Browser reconnects automatically** and sends **`Last-Event-ID`**. No `id`, no resume.
- **Replay from a durable, numbered store,** not the live channel. Buffer live during replay; skip ids already sent.
- **`EventSource`:** `GET` only, no custom headers. Use cookies or single-use tokens. `fetch` streaming for `POST` and headers.
- **`204` stops reconnection** for good.
- **Never a thread per stream:** `SseEmitter` (async) or WebFlux. **Set the timeout;** Tomcat's async default is 30 s.
- **Heartbeat comment every 15 to 30 s.**
- **Turn off buffering, gzip and caching** on stream routes: `proxy_buffering off`, `X-Accel-Buffering: no`, `no-cache, no-transform`.
- **HTTP/1.1: six connections per origin across tabs. Serve over HTTP/2.**
- **Randomise `retry:`** to spread reconnects; drain slowly.
- **No affinity needed:** resume state is in the browser and the database.
- **Language model APIs stream with SSE** over `POST`.
- **Two-way and frequent? WebSocket. Slow-changing? Polling with ETags.**

## 74.18 Mini Quiz

1. Why did every reconnect in Section 74.1 lose events, even though `EventSource` reconnected correctly?
2. Events are sent immediately by the server but arrive at the browser in bursts. Name three likely causes.
3. Why did the first implementation stop at 200 viewers per instance?
4. Why does the seventh tab hang, and what are the fixes?
5. Why must the server buffer live events while replaying, rather than simply sending both?
6. Why does an SSE tier not need sticky sessions when a WebSocket tier often does?
7. When is polling a better choice than SSE?

**Answers**

1. Because resume depends on the server labelling events. `EventSource` remembers the most recent `id:` field it has received and sends it as `Last-Event-ID` when it reconnects; if the server never sends `id:`, there is nothing to remember and nothing to send. The server then has no idea where the client left off, so it can only start from the present, and anything published between the disconnect and the reconnection is lost. The fix is to give every event a monotonic id taken from a durable store, the `bigserial` key of the events table in this case, and to replay everything after `Last-Event-ID` from that store on reconnection.

2. Proxy buffering, such as nginx's default `proxy_buffering on`, which collects response bytes before forwarding them. Compression, at nginx, the gateway or the application, which waits for enough data to compress efficiently. And a CDN or cache configured to buffer or store responses rather than pass them through. All three are correct behaviour for ordinary responses and invisible on `localhost`, which is why the problem appears only in production. The fixes are `proxy_buffering off` or the `X-Accel-Buffering: no` header, excluding `text/event-stream` from compression, `Cache-Control: no-cache, no-transform` and stream-aware CDN configuration, and then verifying with `curl -N` through the real public path.

3. Because the controller held a Tomcat request thread for the entire life of each stream, looping and sleeping while waiting for changes, and Tomcat's default thread pool has 200 threads. Once 200 pages were open on an instance, no thread remained for any other request, including the load balancer's health checks, so the instance was marked unhealthy and its viewers moved to the remaining instances, which then failed faster. An open stream that is waiting should hold no thread at all. `SseEmitter` uses asynchronous Servlet processing, so the controller returns immediately and any thread can write to the stream later, and WebFlux is non-blocking throughout.

4. Because under HTTP/1.1 a browser allows only six concurrent connections per origin, shared across all tabs, and each `EventSource` holds one permanently. Six tabs with streams consume every connection, so the seventh tab's stream, and every ordinary request from any tab to that origin, queues behind connections that will never be released. The main fix is HTTP/2, where every stream is multiplexed on one connection and the limit becomes the server's concurrent stream setting, usually a hundred or more. Where clients may be forced onto HTTP/1.1, use one shared stream per user across tabs, coordinated through a `BroadcastChannel` or `SharedWorker`, and never open more than one stream per tab.

5. Because the replay and the live subscription overlap in time, and either ordering on its own fails. If the server replays first and subscribes afterwards, events published between the end of the replay and the subscription are lost. If it subscribes first and sends live events immediately, a live event with id 125 can reach the client before replayed events 122 to 124, which then arrive out of order, and a client that ignores older ids would discard them. Buffering live events from the moment of subscription, replaying the gap from the durable store, and then flushing the buffer while skipping ids already sent, delivers every event exactly once and in order.

6. Because an SSE tier keeps no state that the next instance cannot reconstruct. The resume point travels with the client as `Last-Event-ID`, the history lives in a durable store every instance can read, and there is no upward traffic that must be routed back to a specific connection. A reconnecting browser can therefore land on any instance and continue correctly. A WebSocket tier usually holds per-connection session context, routes one-to-one messages and commands to the instance holding a connection, and implements resume in its own protocol, so it needs a registry or affinity to function. SSE's stateless resume is one of its biggest operational advantages.

7. When the data changes slowly and users tolerate some delay, such as a status that changes a few times a day viewed by a page that is often left open. Polling with conditional requests, where unchanged data returns `304 Not Modified` against an `ETag`, combined with a CDN that can serve those revalidations, can be cheaper than holding a connection per viewer, and it needs no special proxy configuration, no heartbeat and no stream tier. Polling also works in environments where long-lived responses are broken by intermediaries. The polling in Section 74.1 was wasteful because it ran every five seconds, uncached and authenticated per request, not because polling is inherently wrong.

## 74.19 Hands-on Exercise

**Part 1: build the stream.** Implement the `SseEmitter` endpoint from Section 74.5.3 and a page that uses `EventSource`. Publish events and watch them arrive in the browser's network panel, which shows each event in the EventStream view.

**Part 2: break it with buffering.** Put nginx in front with default settings and gzip enabled. Measure the delay between publish and arrival using `curl -N` through nginx. Apply the configuration from Section 74.5.4 and measure again.

**Part 3: find the thread ceiling.** Write the naive version that loops and sleeps in the controller. Open 250 streams with a load tool and observe what happens to a health check endpoint. Switch to `SseEmitter` and open 20,000.

**Part 4: lose and recover events.** Remove the `id:` field, kill the connection with a firewall rule for ten seconds while publishing, and count lost events. Add ids and replay from PostgreSQL, and confirm none are lost. Then remove the live buffering in `ResumableStream` and construct the interleaving that delivers events out of order.

**Part 5: hit the six-connection limit.** Serve the page over HTTP/1.1 and open seven tabs. Observe the seventh. Enable HTTP/2 and repeat. Then implement one shared stream across tabs with `BroadcastChannel`.

**Part 6: survive a deploy.** Run three instances with 10,000 simulated clients. Restart one instance abruptly with a constant `retry:` and graph reconnections per second. Then drain gradually with randomised `retry:` values and compare.

**Part 7: stream a long response.** Build a `POST` endpoint that streams a generated response as SSE events, and a client that reads it with `fetch` and parses the format manually. Put a buffering proxy in front and observe how it destroys the experience.

## 74.20 Further Reading

- The WHATWG HTML Living Standard, section on Server-sent events, for the format, `EventSource`, reconnection and `Last-Event-ID`.
- MDN Web Docs, *Using server-sent events*, for practical browser behaviour and the connection limit.
- Shopify Engineering, *Using Server Sent Events to Simplify Real-time Streaming at Scale* (2022).
- Wikimedia EventStreams documentation, for a public SSE service backed by Kafka with resumable ids.
- Anthropic and OpenAI API documentation on streaming, for SSE as the transport for model output.
- The Spring Framework reference on `SseEmitter` and asynchronous requests, and the Spring WebFlux reference on `ServerSentEvent`.
- nginx documentation for `proxy_buffering` and `X-Accel-Buffering`.
- Ilya Grigorik, *High Performance Browser Networking*, chapter on Server-Sent Events.
- Chapter 29 of this book for proxy buffering, Chapter 72 for HTTP/2 multiplexing, Chapter 73 for WebSockets, Chapter 24 for draining connection tiers, and Chapter 122 for push notifications when the app is not open.

---

**Next chapter: Chapter 75, Capacity Planning and Traffic Estimation.** This closes Part 1, which built the mechanisms of system design from requirements through protocols. Part 2 turns to the numbers that decide which of those mechanisms you need: how to estimate traffic from a product description, how to plan for peaks and growth rather than averages, and how a few minutes of arithmetic, worked end to end, prevents the designs that are wrong by an order of magnitude.
