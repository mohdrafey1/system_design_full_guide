# Chapter 70: gRPC

## 70.1 Problem Statement

Behind the tracking platform's public REST API (Chapter 69) sit nine internal Spring Boot services. Creating a booking touches six of them: booking, shipment, pricing, ETA, warehouse capacity, and notification. They talk to each other the same way they talk to customers, with JSON over HTTP/1.1.

**A single booking makes fourteen internal calls, and its p99 is 1.8 seconds.** Profiling the ETA service shows 31 percent of its CPU spent parsing and producing JSON, for messages whose every field is known in advance by both sides.

**Connection pools are the bottleneck.** HTTP/1.1 sends one request at a time per connection, so the booking service holds pools of 200 connections to each dependency and still queues at peak.

**And a rename broke production silently.** The ETA team renamed `etaMinutes` to `eta_minutes`. The booking service's JSON mapper ignored the unknown field and defaulted the missing one to zero, so for forty minutes every booking promised same-hour delivery. Nothing failed; everything was wrong.

The platform moves internal traffic to gRPC: a schema shared by both sides, compiled into code, a binary encoding, and HTTP/2. CPU on the ETA service drops by a quarter. Then three new incidents arrive in the first month.

**One pod took all the traffic.** After a deploy, one of twelve ETA pods ran at 100 percent CPU while eleven sat idle. Scaling to twenty-four pods changed nothing. The Kubernetes Service balanced connections, and each booking pod had opened exactly one long-lived HTTP/2 connection, to whichever ETA pod it happened to reach first.

**A slow database hung four thousand calls.** The pricing service's database stalled. No call had a deadline, and gRPC calls in Java wait forever by default, so 4,000 in-flight calls held threads, memory, and HTTP/2 streams for eleven minutes after the database recovered, because their callers had long since given up and nobody told pricing.

**And a reused field number corrupted data.** Field 7 of `Shipment`, `declared_value_cents`, was deleted. A month later a developer added `priority = 7`. Services still running the old generated code decoded priority `2` as a declared value of two cents, and 1,900 shipments were insured for almost nothing.

**gRPC fixes the problems of using a public-API protocol for internal calls, and it arrives with its own rules: connections are long-lived, deadlines are your job, and field numbers are forever.**

## 70.2 Why This Problem Exists

**Internal calls are a different problem from public APIs.** A public API serves strangers, so it needs universal accessibility, human readability, and HTTP caching. An internal call is between two services you own, deployed by your CI, on a network you control, often thousands of times per user request. What matters there is latency, CPU per call, and catching contract mismatches before deploy rather than in production.

**JSON's flexibility is a cost when both sides already agree.** Field names are repeated in every message, numbers are parsed from text, and nothing checks that a producer and consumer agree on the shape until a field is missing at runtime.

**HTTP/1.1 serialises requests on a connection.** Concurrency requires more connections, and each costs a TCP handshake, a TLS handshake, memory, and a slot in a pool that will eventually be exhausted (Chapter 72).

**Fan-out multiplies latency.** One user request becoming fourteen internal calls means per-call overhead is paid fourteen times, and the slowest call sets the pace (Chapter 7).

**And long-lived multiplexed connections break assumptions built for short ones.** Load balancers designed to spread connections stop spreading requests once a single connection carries everything, and timeouts that used to be implicit in short connections must now be stated explicitly on every call.

## 70.3 Real World Analogy

A customs office that uses printed forms with numbered boxes.

**Both offices hold the same printed form.** Box 1 is the consignment number, box 2 the destination, box 7 the declared value. When you send a declaration you do not write "declared value: 4,500"; you write "7: 4500". The form is the schema, and because both sides hold it, the label never needs to travel. That is protobuf, and it is why its messages are small.

**A clerk with an older edition simply ignores boxes it does not have.** Add box 12 for "hazardous goods" and the old clerks process the form as before, skipping box 12. That is why adding fields is safe.

**Reprint box 7 with a new meaning and disaster is silent.** The old clerks still read box 7 as declared value, and nothing on the form tells them otherwise. That is Section 70.1's corrupted insurance. Retired box numbers must be printed as "reserved, do not use", forever.

**The two offices share a single telephone line on which many conversations interleave,** each tagged with its own reference number, instead of needing a new line per conversation. That is HTTP/2 multiplexing. And if the switchboard assigns each office one permanent line to one particular clerk, that clerk gets every call. That is the load-balancing incident.

**And every request carries a stamp: "worthless after 15:00".** When a clerk forwards part of the work to another department, the stamp goes with it, so nobody keeps working on something the original sender has already abandoned. That is a propagated deadline.

## 70.4 Simple Explanation

**gRPC is a remote procedure call framework: you define services and messages in a `.proto` file, a compiler generates client and server code in each language, messages travel as Protocol Buffers, and calls run over HTTP/2.**

```
  shipment.proto  (the contract, in the repo)
        |
     protoc + gRPC plugin
        |
   +----+-----------------+
   |                      |
 Java server stub      Java / Go / Python client stub
 (you implement it)    (you call it like a method)
        \                  /
         HTTP/2, one connection, many concurrent streams
         protobuf binary payloads
```

**Four kinds of call, which is the main thing REST does not give you:**

```
UNARY             one request, one response          GetShipment
SERVER STREAMING  one request, a stream of responses  WatchShipment (live events)
CLIENT STREAMING  a stream of requests, one response  UploadScans (scanner batch)
BIDIRECTIONAL     both sides stream independently     DriverSession (GPS in, jobs out)
```

**What you gain and what you take on:**

| Gain | Take on |
|---|---|
| Compact binary messages, fast to encode and decode | Not human-readable; needs tooling to inspect |
| A compiled contract: mismatches fail at build time | Field-number discipline, forever |
| HTTP/2 multiplexing: one connection, many calls | L4 load balancers stop balancing |
| Streaming in both directions | Flow control and stream lifetime to manage |
| Deadlines and cancellation built in | You must set and propagate them |
| Generated clients in a dozen languages | Browsers cannot call it directly |

**The one-line placement rule:** gRPC between your own services, REST (or GraphQL, Chapter 71) at the public edge, with a translation layer at the gateway. Chapter 131 puts the comparison side by side.

## 70.5 Technical Deep Dive

### 70.5.1 Protocol Buffers: the contract and the encoding

The tracking platform's contract:

```protobuf
syntax = "proto3";

package tracking.v1;

option java_multiple_files = true;
option java_package = "com.tracking.grpc.v1";

import "google/protobuf/timestamp.proto";

service ShipmentService {
  rpc GetShipment(GetShipmentRequest) returns (Shipment);
  rpc WatchShipment(WatchShipmentRequest) returns (stream TrackingEvent);
  rpc UploadScans(stream ScanEvent) returns (UploadSummary);
}

message GetShipmentRequest {
  string tracking_code = 1;
}

message Shipment {
  int64 id = 1;
  string tracking_code = 2;
  ShipmentStatus status = 3;
  Address destination = 4;
  google.protobuf.Timestamp created_at = 5;
  optional int32 eta_minutes = 6;   // optional: "unknown" differs from 0
  reserved 7;                       // was declared_value_cents. NEVER reuse.
  reserved "declared_value_cents";
  int32 priority = 8;
}

enum ShipmentStatus {
  SHIPMENT_STATUS_UNSPECIFIED = 0;  // proto3 default: must mean "not set"
  SHIPMENT_STATUS_CREATED = 1;
  SHIPMENT_STATUS_IN_TRANSIT = 2;
  SHIPMENT_STATUS_DELIVERED = 3;
}

message Address {
  string city = 1;
  string postcode = 2;
}

message WatchShipmentRequest { string tracking_code = 1; }

message TrackingEvent {
  string tracking_code = 1;
  ShipmentStatus status = 2;
  string location = 3;
  google.protobuf.Timestamp at = 4;
}

message ScanEvent { string tracking_code = 1; string scanner_id = 2; }
message UploadSummary { int32 accepted = 1; int32 rejected = 2; }
```

**On the wire, only the field number and the value travel.** Each field is encoded as a tag, `(field_number << 3) | wire_type`, followed by the value:

```
Shipment { id: 150, tracking_code: "TRK9F31" }

  08           tag: field 1, wire type 0 (varint)
  96 01        150 as a varint (7 bits per byte, low bits first)
  12           tag: field 2, wire type 2 (length-delimited)
  07           length 7
  54 52 4B 39 46 33 31   "TRK9F31"

  12 bytes.  The same data as JSON:
  {"id":150,"trackingCode":"TRK9F31"}   35 bytes, and parsed from text
```

**Three consequences follow from that encoding:**

```
1. Field NAMES never travel.  Renaming eta_minutes is free and safe
   on the wire, which is Section 70.1's JSON rename made harmless.

2. Field NUMBERS are the identity.  Changing or reusing one is the
   only truly dangerous thing you can do, and the decoder cannot
   detect it: bytes for field 7 are decoded as whatever field 7 is
   in the reader's copy of the schema.

3. Unknown fields are skipped (and preserved on re-serialisation),
   so old readers tolerate new fields automatically.
```

**proto3 has no "null" for scalars.** An unset `int32` reads as `0`, an unset `string` as `""`, an unset enum as its zero value. That is why every enum needs an `UNSPECIFIED = 0` meaning "not set", and why `eta_minutes` is marked `optional`: the generated `hasEtaMinutes()` distinguishes "not yet estimated" from "zero minutes away". Section 70.1's same-hour promises were exactly that confusion in JSON.

### 70.5.2 Schema evolution rules

```
SAFE                                     BREAKING
add a field with a new number            change a field's number
add an enum value (readers must          reuse a deleted field's number
  handle unknown values)                 change a field's type*
add a new RPC method                     rename or move a package or service
delete a field AND reserve its number    (changes the HTTP/2 path)
  and name                               rename an RPC method
rename a field (wire-safe; breaks         change unary to streaming
  JSON mapping and source code)          make a field required by validation

* a few changes are wire-compatible (int32 <-> int64 for small values),
  and relying on them is a trap. Add a new field instead.
```

**Rules are only as good as their enforcement.** The tracking platform keeps all `.proto` files in one repository and runs a breaking-change detector in CI on every pull request:

```yaml
# buf.yaml: lint plus breaking-change detection against main
version: v2
modules:
  - path: proto
lint:
  use:
    - STANDARD
breaking:
  use:
    - WIRE_JSON      # fail on anything that breaks wire or JSON compatibility
```

```bash
# In CI: compare the PR's schema with the main branch.
buf breaking --against '.git#branch=main'
# proto/tracking/v1/shipment.proto:24:3: Field "7" with name "priority" on message
#   "Shipment" changed type from "int64" to "int32" and name from
#   "declared_value_cents" to "priority".
```

**Section 70.1's insurance incident becomes a failed build.** And `reserved 7` in the schema means `protoc` itself refuses to compile a new field 7, so the rule is enforced even without CI.

**Version packages for genuinely breaking changes,** `tracking.v1` to `tracking.v2`, and run both side by side until callers migrate. Because the package is part of every method's HTTP/2 path, the two versions are different endpoints and cannot be confused.

### 70.5.3 The transport: gRPC over HTTP/2

**A gRPC call is an HTTP/2 request with a particular shape:**

```
HEADERS frame (request)
  :method        POST
  :path          /tracking.v1.ShipmentService/GetShipment
  :scheme        https
  content-type   application/grpc+proto
  te             trailers
  grpc-timeout   150m                  <- the deadline, 150 milliseconds
  authorization  Bearer eyJ...         <- metadata, like any header

DATA frame(s)
  [0x00][0x00 0x00 0x00 0x09][9 bytes of protobuf]
   |     |
   |     4-byte big-endian message length
   compressed flag

HEADERS frame (response)  :status 200, content-type application/grpc+proto
DATA frame(s)             length-prefixed response message(s)
HEADERS frame (TRAILERS)  grpc-status 0   grpc-message ...
```

**The status lives in the trailers, not in the HTTP status code.** HTTP says `200` almost always; the real outcome is `grpc-status`, sent after the body. That is what allows streaming: the server can send a hundred messages and only then report whether the stream ended in success or failure. It is also why some proxies that drop trailers break gRPC entirely.

**Multiplexing is the performance story.** Every call is a stream on one TCP connection, interleaved in frames, so a booking pod making fourteen concurrent calls needs one connection per backend rather than a pool of two hundred. HPACK compresses repeated headers, so metadata such as the auth token costs a few bytes after the first call. Chapter 72 covers HTTP/2 in depth, including the TCP head-of-line blocking that remains.

### 70.5.4 Implementing the four call types

**Server side, in grpc-java.** The generated base class has one method per RPC; responses go through a `StreamObserver`:

```java
@Component
public class ShipmentGrpcService extends ShipmentServiceGrpc.ShipmentServiceImplBase {

    private static final Logger log = LoggerFactory.getLogger(ShipmentGrpcService.class);

    private final ShipmentRepository repository;
    private final TrackingEventBus eventBus;
    private final MeterRegistry metrics;

    public ShipmentGrpcService(ShipmentRepository repository, TrackingEventBus eventBus,
                               MeterRegistry metrics) {
        this.repository = repository;
        this.eventBus = eventBus;
        this.metrics = metrics;
    }

    // UNARY
    @Override
    public void getShipment(GetShipmentRequest req, StreamObserver<Shipment> out) {
        repository.findByTrackingCode(req.getTrackingCode())
            .map(ShipmentMapper::toProto)
            .ifPresentOrElse(
                s -> { out.onNext(s); out.onCompleted(); },
                () -> out.onError(Status.NOT_FOUND
                        .withDescription("No shipment " + req.getTrackingCode())
                        .asRuntimeException()));
    }

    // SERVER STREAMING: push events until the client cancels.
    @Override
    public void watchShipment(WatchShipmentRequest req, StreamObserver<TrackingEvent> out) {
        ServerCallStreamObserver<TrackingEvent> stream =
                (ServerCallStreamObserver<TrackingEvent>) out;

        Subscription sub = eventBus.subscribe(req.getTrackingCode(), event -> {
            // Respect flow control: if the client is slow, do not buffer unboundedly.
            if (stream.isReady()) {
                stream.onNext(event);
            } else {
                metrics.counter("watch.dropped_slow_consumer").increment();
            }
        });
        // The client went away or its deadline passed: release the subscription.
        stream.setOnCancelHandler(sub::close);
    }

    // CLIENT STREAMING: a scanner uploads a batch; one summary at the end.
    @Override
    public StreamObserver<ScanEvent> uploadScans(StreamObserver<UploadSummary> out) {
        return new StreamObserver<>() {
            int accepted, rejected;

            @Override public void onNext(ScanEvent scan) {
                if (repository.recordScan(scan)) accepted++; else rejected++;
            }
            @Override public void onError(Throwable t) {
                log.warn("scan upload aborted", t);
            }
            @Override public void onCompleted() {
                out.onNext(UploadSummary.newBuilder()
                        .setAccepted(accepted).setRejected(rejected).build());
                out.onCompleted();
            }
        };
    }
}
```

**Starting the server inside Spring Boot** (the Spring gRPC project or a community starter can do this for you; the underlying calls are the same):

```java
@Configuration
public class GrpcServerConfig {

    @Bean(initMethod = "start", destroyMethod = "shutdown")
    public Server grpcServer(ShipmentGrpcService shipments, HealthStatusManager health) {
        return NettyServerBuilder.forPort(9090)
                .addService(ServerInterceptors.intercept(shipments,
                        new AuthInterceptor(), new MetricsInterceptor()))
                .addService(health.getHealthService())     // grpc.health.v1
                .addService(ProtoReflectionService.newInstance())  // for grpcurl
                // Force clients to reconnect periodically, so they re-resolve
                // and spread over new pods (Section 70.5.6).
                .maxConnectionAge(5, TimeUnit.MINUTES)
                .maxConnectionAgeGrace(30, TimeUnit.SECONDS)
                .build();
    }

    @Bean
    public HealthStatusManager healthStatusManager() {
        return new HealthStatusManager();
    }
}
```

**Streaming is where gRPC earns its place beyond speed.** `WatchShipment` replaces a client polling `GET /shipments/{id}` every five seconds with one long-lived stream that delivers events as they happen. `UploadScans` lets a warehouse scanner send thousands of scans over one call without a request per scan. HTTP/2 flow control applies per stream, so a slow consumer exerts backpressure rather than being flooded, provided the server checks `isReady()` as above.

**The cost of streams is lifetime management.** A stream that lives for an hour pins its connection to one server, survives no deploy, and must be resumable. Clients should reconnect with the last event they saw, which means events need ordered identifiers, the same problem Chapter 74 solves for Server-Sent Events with `Last-Event-ID`.

### 70.5.5 Deadlines, cancellation, and status codes

Section 70.1's 4,000 hung calls had one cause: **no deadline**. grpc-java, like most gRPC implementations, applies none by default, so a call waits until the server answers, however long that is.

**A deadline is an absolute point in time, not a per-hop timeout,** and gRPC propagates it:

```
Booking API receives a request with a 500 ms budget.
  t=0      booking -> pricing     deadline: t+500
  t=40     pricing -> database    ...
  t=120    pricing -> fx-rates    deadline still t+500, sent as grpc-timeout: 380m
  t=500    deadline passes:
           - booking's call fails with DEADLINE_EXCEEDED
           - pricing's server context is CANCELLED
           - pricing's outgoing call to fx-rates is cancelled too
           -> nobody keeps working on an answer nobody will read
```

**Client side:**

```java
@Service
public class EtaClient {

    private final EtaServiceGrpc.EtaServiceBlockingStub stub;

    public EtaClient(ManagedChannel etaChannel) {
        this.stub = EtaServiceGrpc.newBlockingStub(etaChannel);
    }

    public Optional<Integer> estimateMinutes(String trackingCode) {
        try {
            EtaResponse r = stub
                    .withDeadlineAfter(150, TimeUnit.MILLISECONDS)   // EVERY call
                    .estimate(EtaRequest.newBuilder()
                            .setTrackingCode(trackingCode).build());
            return r.hasMinutes() ? Optional.of(r.getMinutes()) : Optional.empty();
        } catch (StatusRuntimeException e) {
            return switch (e.getStatus().getCode()) {
                // ETA is not critical to a booking: degrade, do not fail (Chapter 60).
                case DEADLINE_EXCEEDED, UNAVAILABLE, RESOURCE_EXHAUSTED -> Optional.empty();
                default -> throw e;
            };
        }
    }
}
```

**Propagation is automatic in grpc-java** when the outgoing call is made on the thread handling the incoming one, because the deadline lives in the gRPC `Context`, and the effective deadline of an outgoing call is the earlier of its own and the context's. **It is lost when work hops to another thread** through an executor or a `CompletableFuture`, unless the task is wrapped with `Context.current().wrap(...)`. That is the most common reason "propagation does not work" in practice.

**Status codes are gRPC's equivalent of HTTP status codes,** and choosing them correctly decides whether callers retry:

| Code | Meaning | Retry? |
|---|---|---|
| `OK` | Success | n/a |
| `INVALID_ARGUMENT` | The request is malformed, regardless of state | **No** |
| `NOT_FOUND` | Entity does not exist | No |
| `ALREADY_EXISTS` | Create conflicted with an existing entity | No |
| `FAILED_PRECONDITION` | System is not in a state for this (cancel a delivered shipment) | No, fix state first |
| `ABORTED` | Concurrency conflict (optimistic lock lost) | Yes, at a higher level: re-read and redo |
| `PERMISSION_DENIED` / `UNAUTHENTICATED` | Not allowed / no valid credentials | No |
| `RESOURCE_EXHAUSTED` | Quota or rate limit hit (Chapter 62) | After backoff |
| `DEADLINE_EXCEEDED` | Deadline passed; the operation may have happened | Only if idempotent |
| `UNAVAILABLE` | Transient: server down, connection refused, draining | **Yes, with backoff** |
| `INTERNAL` / `UNKNOWN` | A bug | Usually no |
| `UNIMPLEMENTED` | Method not supported by this server | No |

**Retries can be declared in the channel's service config** rather than hand-written, with a retry budget so that retries cannot amplify an outage (Chapter 61):

```json
{
  "methodConfig": [{
    "name": [{ "service": "tracking.v1.EtaService" }],
    "timeout": "0.15s",
    "retryPolicy": {
      "maxAttempts": 3,
      "initialBackoff": "0.02s",
      "maxBackoff": "0.2s",
      "backoffMultiplier": 2,
      "retryableStatusCodes": ["UNAVAILABLE"]
    }
  }],
  "retryThrottling": { "maxTokens": 10, "tokenRatio": 0.1 }
}
```

**Retry only `UNAVAILABLE` by default.** It means the request did not reach application code, so it is safe for any method. `DEADLINE_EXCEEDED` means the work may have happened, so retrying it is only safe for idempotent methods, Chapter 20's rule unchanged by the protocol. gRPC also supports hedging (sending a second attempt after a delay without waiting for the first to fail), which cuts tail latency for idempotent reads at the cost of extra load, the technique from Chapter 7.

### 70.5.6 Load balancing long-lived connections

Section 70.1's hot pod is the single most common gRPC production incident, and it follows from multiplexing.

```
HTTP/1.1 + a pool of 200 connections:
  an L4 balancer spreads 200 connections over 12 pods
  -> requests spread roughly evenly. Balancing by accident.

gRPC: ONE HTTP/2 connection per client, held for days
  an L4 balancer (kube-proxy, a cloud network LB) picks a pod
  ONCE, when the connection opens
  -> every request from that client goes to that pod forever
  -> new pods added by autoscaling receive nothing
```

**L4 balancers balance connections; gRPC needs requests balanced.** There are three fixes.

```mermaid
graph LR
    subgraph A[1. L7 proxy or mesh]
        C1[booking pod] --> P[Envoy / sidecar<br/>balances per REQUEST]
        P --> E1[eta-1]
        P --> E2[eta-2]
        P --> E3[eta-3]
    end
    subgraph B[2. Client-side balancing]
        C2[booking pod<br/>round_robin over<br/>all resolved addresses] --> F1[eta-1]
        C2 --> F2[eta-2]
        C2 --> F3[eta-3]
    end
    subgraph X[3. Look-aside / xDS]
        CP[Control plane] -.->|endpoints, weights| C3[booking pod<br/>proxyless xDS client]
        C3 --> G1[eta-1]
        C3 --> G2[eta-2]
    end
```

```
1. L7 PROXY / SERVICE MESH (Chapter 27)
   client -> local Envoy -> per-request choice among all pods
   + no client changes, mTLS and retries come along
   - an extra hop and a proxy to operate

2. CLIENT-SIDE BALANCING
   headless Service -> DNS returns ALL pod IPs
   client opens a subchannel to each, round_robin per call
   + no extra hop
   - client learns about new pods only when it re-resolves DNS,
     so servers set maxConnectionAge to force periodic reconnects

3. LOOK-ASIDE (xDS)
   a control plane streams endpoints and weights to the client
   + per-request balancing, no proxy, central policy
   - a control plane to run; client library support required
```

**Client-side balancing in grpc-java:**

```java
@Bean(destroyMethod = "shutdown")
public ManagedChannel etaChannel() {
    return ManagedChannelBuilder
            // Headless Service: DNS returns every pod's IP, not one virtual IP.
            .forTarget("dns:///eta-service-headless.tracking.svc.cluster.local:9090")
            .defaultLoadBalancingPolicy("round_robin")
            .keepAliveTime(30, TimeUnit.SECONDS)        // detect dead connections
            .useTransportSecurity()
            .build();
}
```

**`maxConnectionAge` on the server (Section 70.5.4) is the other half.** It sends HTTP/2 `GOAWAY` after five minutes, the client reconnects and re-resolves DNS, and newly added pods enter the rotation within minutes. Without it, client-side balancing quietly degrades as the fleet changes. Chapter 63 covers how the addresses are discovered in the first place.

### 70.5.7 The edges: browsers, the public API, and tooling

**Browsers cannot speak native gRPC,** because browser APIs do not expose HTTP/2 framing or trailers. Two common answers:

```
gRPC-Web       a variant protocol the browser can speak; a proxy
               (Envoy) translates to gRPC. Unary and server streaming only.

TRANSCODING    the gateway exposes REST/JSON and translates to gRPC,
               driven by annotations in the .proto itself.
```

```protobuf
import "google/api/annotations.proto";

service ShipmentService {
  rpc GetShipment(GetShipmentRequest) returns (Shipment) {
    option (google.api.http) = {
      get: "/v1/shipments/{tracking_code}"
    };
  }
}
```

**One contract, two protocols.** Envoy's gRPC-JSON transcoder or grpc-gateway reads that annotation and serves `GET /v1/shipments/TRK9F31` as JSON to the public, while every internal hop stays gRPC. This is how Google serves its Cloud APIs over both REST and gRPC, and it removes the risk of a hand-written REST layer drifting from the internal contract.

**Interceptors are gRPC's filters.** Authentication (reading a JWT from metadata, Chapter 67), metrics, tracing context propagation (Chapter 65), and logging are written once as `ServerInterceptor` and `ClientInterceptor` and applied to every method.

**Rich errors travel in trailers too.** Beyond a code and a message, the `google.rpc.Status` model carries typed details such as `BadRequest` with per-field violations or `RetryInfo` with a retry delay, the gRPC counterpart of Chapter 69's problem details.

**Tooling replaces `curl`.** Because payloads are binary, debugging needs `grpcurl` (which uses server reflection) or a GUI client, and logs need decoding. This is a real operational cost for teams used to reading JSON in a terminal.

## 70.6 Architecture Diagram

```mermaid
graph TB
    U[Customers, browsers, partners] -->|REST / JSON| GW[API gateway<br/>gRPC-JSON transcoding<br/>from proto annotations]
    GW -->|gRPC, deadline 800 ms| BK[Booking service]
    BK -->|gRPC, deadline 150 ms| ETA[ETA service x12]
    BK -->|gRPC, remaining budget| PR[Pricing service]
    BK -->|gRPC| SH[Shipment service]
    PR -->|gRPC, propagated deadline| FX[FX rates]
    SH -->|server stream: WatchShipment| GW
    REG[(proto repo<br/>buf breaking in CI<br/>reserved field numbers)] -.->|generated stubs| BK
    REG -.-> ETA
    REG -.-> PR
    LB[Client-side round_robin over headless DNS<br/>servers set maxConnectionAge<br/>OR L7 mesh sidecars] -.-> BK
```

```
  customers / browsers / partners
        |  REST + JSON (Chapter 69)
   API GATEWAY      transcodes REST <-> gRPC using google.api.http annotations
        |           sets the request's overall deadline (e.g. 800 ms)
        |  gRPC over HTTP/2, protobuf, mTLS
   BOOKING SERVICE
        |-- ETA (12 pods)      deadline 150 ms, optional: degrade on failure
        |-- PRICING            remaining budget, propagated automatically
        |      `-- FX RATES    same absolute deadline, cancelled together
        |-- SHIPMENT           unary calls, plus WatchShipment server stream
        |
   BALANCING: per REQUEST, not per connection
        client-side round_robin over a headless Service
        + servers send GOAWAY every 5 min (maxConnectionAge)
        or an L7 mesh sidecar (Chapter 27)

   CONTRACT: one proto repo, generated stubs, buf breaking-change check in CI,
             deleted fields reserved forever
```

## 70.7 Request Flow

```mermaid
sequenceDiagram
    participant G as Gateway
    participant B as Booking
    participant P as Pricing
    participant F as FX rates
    participant E as ETA

    G->>B: CreateBooking, grpc-timeout 800m
    par concurrent streams on one connection each
        B->>E: Estimate, deadline 150 ms
        E-->>B: OK, minutes=42
    and
        B->>P: Quote, inherits deadline (t+800)
        P->>F: GetRate, grpc-timeout 690m (same absolute deadline)
        Note over F: database stalls
    end
    Note over B,F: t = 800 ms, deadline passes
    B-->>G: DEADLINE_EXCEEDED
    B--xP: stream cancelled (RST_STREAM)
    P--xF: context cancelled, outgoing call cancelled
    Note over P,F: no orphaned work: every hop stops<br/>instead of hanging for eleven minutes
```

1. **The gateway sets one absolute deadline** for the whole request, carried as `grpc-timeout` on each hop.
2. **Calls run concurrently as streams** over existing HTTP/2 connections, with no pool exhaustion.
3. **Optional dependencies get their own shorter deadline** and degrade on failure, so a slow ETA does not fail a booking.
4. **When the deadline passes, cancellation propagates downstream,** so pricing and FX stop work immediately.
5. **The caller receives `DEADLINE_EXCEEDED`,** which is retried only if the operation is idempotent.

## 70.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| `.proto` contract | Single source of truth for messages and methods | Drift between copies; field numbers reused | One repo, `reserved`, breaking-change CI |
| Generated stubs | Typed client and server code | Stale generated code in a long-lived service | Regenerate in the build; pin versions |
| Protobuf encoding | Compact binary messages | proto3 defaults confused with "unset" | `optional` for presence; `UNSPECIFIED = 0` enums |
| HTTP/2 connection | Multiplexes all calls | Pins a client to one backend | Per-request balancing, `maxConnectionAge` |
| Load balancing policy | Spreads calls across backends | `pick_first` default concentrates load | `round_robin`, mesh, or xDS |
| Deadlines | Bound how long work may run | None set, so calls hang forever | Deadline on every call; propagate via `Context` |
| Cancellation | Stops abandoned work | Lost across thread hops | `Context.current().wrap(...)` |
| Status codes | Machine-readable outcomes | Everything mapped to `UNKNOWN` or `INTERNAL` | Map domain errors to precise codes |
| Retry policy | Recovers transient failures | Retrying non-idempotent calls; retry storms | `UNAVAILABLE` only by default; retry throttling |
| Flow control | Backpressure on streams | Unbounded buffering for slow consumers | Check `isReady()`; bound queues |
| Interceptors | Auth, metrics, tracing | Logic duplicated per method | One interceptor chain for all services |
| Health service | Readiness for balancers | Process up but not serving | `grpc.health.v1` with per-service status |
| Gateway transcoding | REST for the outside world | Hand-written REST layer drifts | `google.api.http` annotations |

## 70.9 Production Example

**Google** built gRPC as the open-source successor to Stubby, the internal RPC framework its services have used for well over a decade, and published it in 2015. The design choices in this chapter, deadlines that propagate, cancellation that cascades, a single schema language, and status codes chosen for retry decisions, come from operating RPC at that scale. Google's Cloud APIs are defined in protobuf and served over both gRPC and REST through the same `google.api.http` transcoding annotations shown in Section 70.5.7.

**Dropbox** published the story of its migration to gRPC, building an internal framework called Courier on top of it. The post emphasises exactly the operational concerns of this chapter: deadlines made mandatory and propagated, mutual TLS between services, consistent observability through interceptors, and the work of moving a large fleet from a legacy RPC system service by service.

**Netflix** uses gRPC for backend-to-backend communication and has published on API design with protobuf, notably on using `FieldMask` so that a caller requests only the fields it needs and the server skips expensive work for the rest. It is a reminder that protobuf contracts still face the over-fetching problem of Chapter 69, and that the schema language has tools for it.

**Kubernetes and etcd** are built on gRPC: etcd's v3 API is a gRPC API, and the kubelet talks to container runtimes through the gRPC-based Container Runtime Interface. Infrastructure that must be fast, typed, and implemented by many independent vendors is where a compiled contract pays most.

**The load-balancing problem is documented publicly** in the Kubernetes blog post "gRPC Load Balancing on Kubernetes without Tears", which describes Section 70.1's hot pod and the proxy and client-side fixes in Section 70.5.6. Envoy's documentation covers its gRPC support, per-request balancing, and the gRPC-JSON transcoder.

## 70.10 Advantages

- **Compact, fast encoding,** with lower CPU and bandwidth than JSON for the same data.
- **A compiled contract:** mismatches surface at build time, and breaking changes can be detected in CI.
- **Multiplexed HTTP/2:** many concurrent calls over one connection, no pool exhaustion.
- **Streaming in four shapes,** including bidirectional, with flow control.
- **Deadlines and cancellation built into the protocol** and propagated across hops.
- **Generated clients in many languages** from one schema.
- **Precise status codes** designed around retry decisions.
- **Interceptors** give one place for auth, metrics, and tracing.

## 70.11 Limitations

- **No native browser support;** needs gRPC-Web or transcoding at the edge.
- **Binary payloads are opaque** to humans, `curl`, and most log pipelines.
- **L4 load balancers do not balance it,** and the default is a hot backend.
- **No HTTP caching:** every call is a `POST`, so CDNs and caches do not help.
- **Long-lived streams complicate deploys** and pin connections.
- **Field-number discipline is unforgiving,** and violations are silent at runtime.
- **Code generation adds build steps** and a shared schema repository to govern.
- **Proxies and gateways must support HTTP/2 end to end, including trailers.**

## 70.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| gRPC internally | Speed, contracts, streaming, deadlines | Tooling, balancing, browser gap | JSON overhead and runtime contract failures |
| Protobuf encoding | Small, fast, evolvable messages | Not human-readable | Field names on every message, text parsing |
| Shared proto repo with CI checks | Breaking changes caught before deploy | Governance and a review process | Reused numbers corrupt data silently |
| `optional` fields | Distinguishes unset from zero | Slightly more code | "Unknown" read as `0` |
| HTTP/2 multiplexing | One connection, many calls | Connection-level balancing breaks | Pools of hundreds of connections |
| Client-side balancing | No extra hop | DNS staleness; client complexity | A proxy hop per call |
| L7 mesh | Balancing, mTLS, retries for free | Sidecar latency and operations | Each client library must do it |
| Mandatory deadlines | Bounded work, no orphaned calls | A budget to choose for every call | Calls that hang forever |
| Declarative retries | Consistent, throttled recovery | Policy to maintain | Ad hoc retry loops and storms |
| Transcoding at the gateway | One contract, REST outside | Gateway configuration | A hand-written REST layer that drifts |

The trade at the centre: **you give up human readability and HTTP's caching and ubiquity in exchange for speed, compiled contracts, and streaming between services you control.** That is a good trade inside the boundary and usually a bad one across it.

## 70.13 Common Mistakes

- **No deadline on calls,** so a stalled dependency hangs callers indefinitely.
- **Deadlines lost across thread hops,** so cancellation never reaches downstream work.
- **Reusing or renumbering fields,** or deleting one without `reserved`.
- **Treating proto3 zero values as "not set"** without `optional`.
- **Enums without an `UNSPECIFIED = 0` value.**
- **Relying on an L4 load balancer** and getting one hot pod.
- **Client-side balancing without `maxConnectionAge`,** so new pods never get traffic.
- **Retrying `DEADLINE_EXCEEDED` on non-idempotent methods.**
- **Mapping every error to `UNKNOWN` or `INTERNAL`,** so callers cannot decide whether to retry.
- **Unbounded buffering on streams** for slow consumers.
- **Exposing gRPC directly to browsers or partners** instead of transcoding.
- **Copying `.proto` files between repositories** instead of one source of truth.
- **Choosing gRPC for a public API** whose consumers want `curl` and JSON.

## 70.14 Interview Questions

1. Why would you use gRPC internally and REST externally?
2. How does protobuf encode a message, and why does that make field numbers sacred?
3. Which schema changes are safe, and how do you enforce the rules?
4. Why does gRPC concentrate load on one pod behind a Kubernetes Service, and how do you fix it?
5. What is a deadline, and how does it differ from a timeout? How is it propagated?
6. Which gRPC status codes are safe to retry automatically?
7. Describe the four call types and give a use for each.
8. How does a browser call a gRPC service?
9. What are the costs of long-lived streams?
10. How would you migrate a REST-based internal call graph to gRPC incrementally?
11. How does proto3 represent "field not set", and why does it matter?

## 70.15 Production Best Practices

- **Use gRPC between services you own;** transcode to REST at the public edge.
- **Keep every `.proto` in one repository** and generate stubs in the build.
- **Run a breaking-change check in CI** on every schema change.
- **Reserve deleted field numbers and names,** always.
- **Give every enum an `UNSPECIFIED = 0`** and use `optional` where presence matters.
- **Set a deadline on every call,** derived from the caller's remaining budget.
- **Propagate context across threads** with `Context.current().wrap(...)`.
- **Balance per request:** client-side `round_robin` with `maxConnectionAge`, a mesh, or xDS.
- **Map domain errors to precise status codes** and attach `google.rpc` error details.
- **Retry only `UNAVAILABLE` by default,** with backoff and retry throttling.
- **Implement `grpc.health.v1`** and wire it to readiness checks.
- **Respect flow control on streams,** and design them to resume after reconnect.
- **Put auth, metrics, and tracing in interceptors,** never per method.
- **Enable server reflection in non-production** so engineers can use `grpcurl`.

## 70.16 Summary

gRPC is a remote procedure call framework built from three pieces: a schema language whose files compile into client and server code in many languages, Protocol Buffers as a compact binary encoding, and HTTP/2 as the transport. It addresses the specific costs of using a public-API protocol for internal traffic. In Section 70.1 the tracking platform spent nearly a third of a service's CPU on JSON, exhausted HTTP/1.1 connection pools, and shipped a silent field rename that promised same-hour delivery for forty minutes. All three are problems of an uncompiled, text-based contract carried over a protocol that serialises requests.

**Protobuf's encoding explains its rules.** Only a field's number and value travel, never its name, so messages are a fraction of the size of JSON, renames are harmless on the wire, and old readers skip fields they do not know. The corollary is that the number is the field's identity: reusing or changing one cannot be detected by the decoder, which simply reads the bytes as whatever that number means in its own copy of the schema. Section 70.1's 1,900 under-insured shipments came from exactly that. Reserving deleted numbers and running a breaking-change check in CI turn that runtime corruption into a failed build, and proto3's lack of null means presence must be declared with `optional` and every enum needs an `UNSPECIFIED` zero.

**HTTP/2 gives multiplexing and takes away accidental load balancing.** One connection carries every concurrent call as a separate stream, which ends pool exhaustion, but an L4 balancer chooses a backend once per connection, so a client holding one connection for days sends everything to one pod and autoscaling adds pods that receive nothing. The fix is to balance per request: an L7 proxy or service mesh, client-side `round_robin` over a headless Service with servers forcing periodic reconnection through `maxConnectionAge`, or a look-aside control plane through xDS.

**Deadlines are the feature that most changes how systems fail,** and they only work if you use them. A deadline is an absolute time carried to every hop, and when it passes the caller gets `DEADLINE_EXCEEDED` while cancellation cascades downstream, so no service keeps working on an answer nobody will read. Without one, Section 70.1's stalled database held four thousand calls for eleven minutes after it recovered. Status codes are designed for retry decisions: `UNAVAILABLE` is safe to retry for any method, `DEADLINE_EXCEEDED` only for idempotent ones, and the client libraries can apply throttled retries and hedging declaratively.

The costs are real and mostly sit at the edges: browsers need gRPC-Web or transcoding, binary payloads need tooling to read, HTTP caching disappears, and long-lived streams complicate deploys. That is why the common shape is gRPC inside, REST or GraphQL outside, with the gateway transcoding from annotations in the same `.proto` file, so there is one contract and two protocols.

## 70.17 Quick Revision Notes

- **gRPC = `.proto` contract + generated stubs + protobuf + HTTP/2.**
- **Four call types:** unary, server streaming, client streaming, bidirectional.
- **Wire format: `(field_number << 3) | wire_type` + value. Names never travel.**
- **Field numbers are forever.** Delete -> `reserved`. Never reuse, never renumber.
- **proto3 has no null:** `optional` for presence, `UNSPECIFIED = 0` in every enum.
- **Breaking-change check (buf) in CI** on every schema change.
- **Status lives in trailers** (`grpc-status`), not the HTTP status.
- **One HTTP/2 connection, many streams.** No pools of hundreds.
- **L4 balancers balance CONNECTIONS -> one hot pod.** Balance per request: mesh, client `round_robin` + `maxConnectionAge`, or xDS.
- **Deadline on EVERY call.** Absolute, propagated via `Context`; lost across thread hops unless wrapped.
- **Retry `UNAVAILABLE` freely; `DEADLINE_EXCEEDED` only if idempotent.** Use retry throttling.
- **Browsers: gRPC-Web or REST transcoding** via `google.api.http`.
- **gRPC inside, REST/GraphQL outside.**

## 70.18 Mini Quiz

1. Why was the JSON field rename in Section 70.1 dangerous, and why is the same rename harmless in protobuf?
2. Why did reusing field number 7 corrupt data rather than cause an error?
3. Twelve ETA pods, one at 100 percent CPU, eleven idle. Scaling to twenty-four changes nothing. Explain, and give two fixes.
4. What is the difference between a timeout and a propagated deadline?
5. A deadline is set on the incoming call, but downstream calls are never cancelled when it passes. What is the likely cause?
6. Which of `UNAVAILABLE` and `DEADLINE_EXCEEDED` is safe to retry on a `CreateBooking` call, and why?
7. How would you expose a gRPC service to browser clients and partners without writing a second API by hand?

**Answers**

1. Because JSON identifies fields by name, and the consuming service's mapper was configured to ignore unknown fields and default missing ones. After the rename, `eta_minutes` was unknown and ignored, `etaMinutes` was missing and defaulted to zero, and every booking received a zero-minute estimate without any error, which is the worst kind of failure because nothing alerts. Protobuf never transmits field names: the wire carries field number 6 and its value, and both sides map number 6 to whatever name their source code uses. Renaming the field in the `.proto` changes generated method names, which the compiler flags in any code that uses them, but the bytes on the wire are identical, so services running old and new code interoperate.

2. Because the decoder has no way to know the meaning changed. It reads a tag saying field 7 with a varint wire type, looks up field 7 in its own compiled schema, finds `declared_value_cents` of type `int64`, and stores the value there. The new writers meant `priority`, also a varint, so the bytes are perfectly valid for the old meaning and decode without error. Services still running the old generated code therefore stored priority `2` as a declared value of two cents. The prevention is `reserved 7;` and `reserved "declared_value_cents";` when the field is deleted, which makes `protoc` refuse to compile any future field 7, backed by a breaking-change check in CI.

3. The Kubernetes Service is an L4 balancer, so it chooses a backend once per TCP connection, and gRPC clients open a single long-lived HTTP/2 connection and multiplex every call over it. Each booking pod therefore sends all its traffic to whichever ETA pod it connected to first, and with few clients or an unlucky distribution one pod receives most of the load. New pods are reachable only by new connections, which existing clients never open, so scaling adds idle capacity. The fixes balance per request: run an L7 proxy or service mesh sidecar that chooses a backend for each call, or use client-side `round_robin` against a headless Service so the client connects to every pod, and set `maxConnectionAge` on the servers so clients periodically reconnect, re-resolve DNS, and discover new pods.

4. A timeout is a duration applied independently at each hop, so a chain of five services each with a two-second timeout can run for ten seconds in total, and downstream services keep working long after the original caller has given up. A deadline is an absolute point in time set once, at the edge, and carried to every hop: each call's effective deadline is the original one, transmitted as the remaining time in `grpc-timeout`. When it passes, every participant knows simultaneously, the caller gets `DEADLINE_EXCEEDED`, and cancellation propagates so that in-flight downstream work stops. The whole chain shares one budget rather than each hop having its own.

5. The outgoing calls are being made on a different thread from the one handling the incoming call, without carrying the gRPC `Context`. In grpc-java the deadline and cancellation signal live in `Context`, which is thread-local, and an outgoing call inherits them only if it is made while that context is current. Submitting work to an executor or a `CompletableFuture` loses it, so the downstream call has no deadline and is never cancelled. Wrapping the task with `Context.current().wrap(...)`, or using a context-propagating executor, restores both. It is the most common reason deadline propagation appears not to work.

6. `UNAVAILABLE` is safe and `DEADLINE_EXCEEDED` is not, unless the method is made idempotent. `UNAVAILABLE` means the request did not reach application code, for example because the connection was refused or the server was draining, so retrying cannot cause the booking to happen twice. `DEADLINE_EXCEEDED` means the client stopped waiting, not that the server stopped working: the booking may have been created just after the deadline passed, and a blind retry could create a second one. To retry it safely, `CreateBooking` needs an idempotency key in the request, exactly as in Chapter 20, so the server returns the original booking on a duplicate.

7. Annotate the RPC methods in the `.proto` with `google.api.http` options that map each method to a REST path and verb, and run a transcoding layer at the gateway, such as Envoy's gRPC-JSON transcoder or grpc-gateway. External clients call ordinary REST endpoints with JSON, the gateway converts each request to a gRPC call and the protobuf response back to JSON, and every internal hop stays gRPC. There is one contract, so the REST surface cannot drift from the internal API. For browser applications that want streaming or a generated typed client, gRPC-Web through a proxy is the alternative, limited to unary and server-streaming calls.

## 70.19 Hands-on Exercise

**Part 1: measure the encoding.** Define the `Shipment` message from Section 70.5.1. Serialise 100,000 instances as JSON with Jackson and as protobuf. Compare total bytes and encode plus decode time, then explain the difference from the wire format.

**Part 2: break a field number.** Generate two versions of the schema, one where field 7 is `declared_value_cents` and one where it is `priority`. Write with the new, read with the old, and observe the silent corruption. Add `reserved 7` and confirm `protoc` refuses the reuse. Add `buf breaking` to a CI script and confirm it fails the build.

**Part 3: implement all four call types.** Build `GetShipment`, `WatchShipment`, `UploadScans`, and a bidirectional `DriverSession`. Call each with `grpcurl` using server reflection.

**Part 4: reproduce the hot pod.** Deploy three server replicas behind a regular Kubernetes Service and one client sending continuous calls. Record requests per pod. Switch to a headless Service with `round_robin`, then scale to six replicas and observe that the new pods get nothing until you add `maxConnectionAge`.

**Part 5: deadlines.** Build a chain of three services where the last one sleeps for ten seconds. Call it without a deadline and count stuck calls and threads. Add an 800 millisecond deadline at the entry point and verify that every hop is cancelled. Then move the middle hop's outgoing call onto an executor and watch propagation break; fix it with `Context.current().wrap(...)`.

**Part 6: retries done right.** Configure a service config retry policy for `UNAVAILABLE` with retry throttling. Kill a server mid-test and confirm transparent recovery. Then make `DEADLINE_EXCEEDED` retryable on a non-idempotent create and demonstrate duplicate creation.

**Part 7: transcoding.** Add `google.api.http` annotations and put Envoy's gRPC-JSON transcoder in front. Call `GET /v1/shipments/TRK9F31` with `curl` and trace the call through to the gRPC server.

## 70.20 Further Reading

- The gRPC documentation at grpc.io, especially the guides on deadlines, status codes, retry, flow control, health checking, and the core concepts page.
- The Protocol Buffers documentation, particularly the encoding guide and the "Updating a message type" rules.
- The gRPC over HTTP/2 protocol specification (PROTOCOL-HTTP2.md in the grpc repository).
- "gRPC Load Balancing on Kubernetes without Tears", Kubernetes blog, for Section 70.5.6.
- Dropbox's engineering post on migrating to gRPC with Courier.
- Netflix's technology blog posts on practical API design with protobuf and `FieldMask`.
- Google's API Improvement Proposals (aip.dev) and the `google.api.http` annotation documentation for transcoding.
- Buf's documentation on breaking-change detection and linting.
- Envoy's documentation on gRPC, HTTP/2 load balancing, and the gRPC-JSON transcoder.
- Chapter 7 of this book for fan-out latency and hedging, Chapter 20 for idempotency, Chapter 27 for service meshes, Chapter 60 for circuit breakers and fallbacks, Chapter 61 for retry budgets, Chapter 63 for service discovery, Chapter 65 for tracing context propagation, Chapter 69 for REST, Chapter 72 for HTTP/2 itself, and Chapter 131 for the REST versus gRPC comparison.

---

**Next chapter: Chapter 71, GraphQL.** The answer to REST's over-fetching and under-fetching from the client's side: a typed schema the client queries for exactly the fields it needs, and the price paid in N+1 queries, unbounded query cost, and HTTP caching that no longer works.
