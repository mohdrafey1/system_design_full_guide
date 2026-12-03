# Chapter 65: Distributed Tracing

## 65.1 Problem Statement

Booking a shipment on the tracking platform touches seven services. The API gateway calls the booking service, which calls pricing (which fans out to three carrier rate APIs), shipment, and customer services, then publishes a `ShipmentBooked` event to Kafka. The label service consumes it and calls a carrier adapter, written in Go by another team, to generate the shipping label.

Following Chapter 26's advice, tracing was set up before the migration finished. Every service exports spans. Sampling is 1 percent, decided at the gateway. **Then a bad week arrives: booking p99 rises to 2.8 seconds, and some customers report that labels arrive 40 minutes after booking.** The traces turn out to be nearly useless, in five distinct ways.

**The slow requests were not sampled.** Of 1,100 bookings that took over 2 seconds during the worst hour, 11 were sampled. The decision was made at the gateway before anyone knew which requests would be slow, so the interesting ones were discarded at the same rate as the boring ones.

**Seven of those eleven traces stop at Kafka.** The booking service publishes the event, and the trace ends. The label service's work appears as thousands of separate, parentless traces, because nothing carried the trace context in the message headers. The 40 minute label delay is invisible.

**Inside pricing, one span lasts 2.4 seconds and has no children.** Pricing calls the three carrier APIs in parallel on a thread pool, and the context lives in a thread-local that the pool's threads never received. The three carrier calls appear as unrelated root traces. Which carrier is slow cannot be read from any trace.

**The carrier adapter speaks a different dialect.** It reads and writes Zipkin's B3 headers; the Java services use W3C `traceparent`. Every trace splits in two at that boundary.

**So the team turns sampling up to 100 percent.** Trace volume rises a hundredfold to about 45,000 spans per second and roughly 2 TB a day. The collectors cannot keep up, drop about 30 percent of spans under back-pressure, and drop them at random, so most traces are now incomplete as well as expensive.

**A trace is only as good as its weakest hop. Distributed tracing is a contract every process in the request path must honour (propagate the context, across threads, queues, and languages), plus a sampling decision that has to keep the requests you will want to look at, at a cost you can afford.**

## 65.2 Why This Problem Exists

**A request's story is scattered across processes that do not share memory.** Each service sees only its own part. Reconstructing the whole requires an identifier that travels with the request, and travelling is not automatic: every network call, message, and thread hand-off must carry it explicitly.

**Context lives in thread-local storage, and modern code does not stay on one thread.** Thread pools, `CompletableFuture`, reactive pipelines, and coroutines all move work between threads, and each move is a place where context is silently dropped unless something copies it.

**Asynchronous hops have no response to piggyback on.** An HTTP call has request headers that frameworks instrument automatically. A message on Kafka has headers too, but the producer must write the context into them and the consumer must read it out, and the consumer may process the message minutes later, in a batch, with messages from many different traces.

**The ecosystem had several incompatible header formats** (Zipkin's B3, Jaeger's `uber-trace-id`, vendor formats) before the W3C Trace Context standard, and estates built in that era still mix them.

**Tracing everything costs more than the systems being traced can justify.** A request produces tens of spans. At platform scale, storing all of them costs a meaningful fraction of the infrastructure bill, so most traces must be thrown away, and the decision about which to keep is the part that makes tracing useful or useless.

## 65.3 Real World Analogy

A parcel moving through a courier network, which is apt for this platform.

**The tracking code is the trace id.** It is printed on the label at the first depot and every depot scans it, so the parcel's whole journey can be reconstructed from scans made by different people, on different systems, in different cities.

**Each scan with an arrival and departure time is a span.** "Arrived at the Leeds hub 09:12, departed 11:40" tells you the parcel spent two and a half hours there, even though nobody in Leeds knows where it is going next.

**Re-labelling is context propagation.** When a parcel is moved into a larger container for a lorry journey, the container's manifest must list the tracking code. If the depot forgets, the parcel's scans stop at the loading bay and start again, unconnected, somewhere else. **That is the Kafka hop in Section 65.1.**

**A depot that uses a different label format,** one the next depot's scanners cannot read, splits the journey into two unrelated stories. That is the B3 boundary.

**Sampling is deciding which parcels to photograph at every step.** Photographing every parcel is too expensive. Photographing one in a hundred, chosen at the first depot, means the parcel that went missing almost certainly was not photographed. **Deciding at the end of the journey, and keeping the photos only for parcels that were late or lost, is tail sampling,** and it requires holding every parcel's photos until its journey ends.

## 65.4 Simple Explanation

**A trace records one request's path through a distributed system as a tree of timed operations called spans.**

```
trace 4bf92f35...   POST /v1/bookings                         2,810 ms
|
+-- booking-svc     POST /v1/bookings                         2,790 ms
    +-- pricing-svc POST /v1/quotes                           2,410 ms
    |   +-- carrier-a  GET /rates                               190 ms
    |   +-- carrier-b  GET /rates                             2,350 ms   <- the cause
    |   +-- carrier-c  GET /rates                               240 ms
    +-- shipment-svc  INSERT shipments                           45 ms
    +-- customer-svc  GET /customers/{id}                        30 ms
    +-- kafka         shipment-events publish                     4 ms
        +-- label-svc   shipment-events process   (40 min later)
            +-- carrier-adapter  POST /labels                   900 ms
```

**Three mechanisms make it work:**

```
1. INSTRUMENTATION   each service records spans for the operations it performs
                     (mostly automatic for HTTP, gRPC, JDBC, Kafka clients)

2. PROPAGATION       the trace id and the current span id travel with every
                     outgoing call, message, and thread hand-off, so the next
                     span knows its parent

3. SAMPLING          a decision about which traces to keep, because keeping
                     all of them is too expensive
```

**The standard header** that carries the context between processes over HTTP, defined by the W3C:

```
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
             |  |                                |                |
             |  trace id (16 bytes, 32 hex)      parent span id   flags
             version                             (8 bytes)        01 = sampled
```

**Tracing answers questions the other signals cannot:** which of seven services made this request slow, whether calls happened in parallel or in sequence, where time went between services rather than inside them, and what a request's actual dependency graph was. Chapter 64 covered metrics and logs; this is the signal that connects them across process boundaries.

## 65.5 Technical Deep Dive

### 65.5.1 The data model

**A span is one timed operation.** Its fields:

```json
{
  "traceId": "4bf92f3577b34da6a3ce929d0e0e4736",
  "spanId": "b7ad6b7169203331",
  "parentSpanId": "00f067aa0ba902b7",
  "name": "POST /v1/quotes",
  "kind": "SERVER",
  "startTimeUnixNano": "1764269212481000000",
  "endTimeUnixNano": "1764269214891000000",
  "attributes": {
    "service.name": "pricing-svc",
    "http.request.method": "POST",
    "http.route": "/v1/quotes",
    "http.response.status_code": 200,
    "customer.tier": "enterprise"
  },
  "events": [
    { "name": "carrier quote timeout", "timeUnixNano": "1764269214700000000",
      "attributes": { "carrier": "carrier-b" } }
  ],
  "status": { "code": "UNSET" }
}
```

| Field | Purpose |
|---|---|
| `traceId` | Shared by every span in the request; the join key |
| `spanId`, `parentSpanId` | Build the tree; a span with no parent is the root |
| `name` | **Low-cardinality** operation name: the route template, not the URL |
| `kind` | SERVER, CLIENT, PRODUCER, CONSUMER, INTERNAL: lets tools pair the two sides of a call |
| `attributes` | Key-value detail; high cardinality is fine here, unlike metric labels |
| `events` | Timestamped points inside the span: exceptions, retries, cache misses |
| `status` | ERROR marks a failed operation; tail samplers and dashboards key on it |
| `links` | References to spans in **other** traces (Section 65.5.4) |

**Every network call produces two spans,** a CLIENT span in the caller and a SERVER span in the callee. The gap between them is network time plus queueing at the callee before the handler ran, which is often where the missing milliseconds are.

**Attribute names follow the OpenTelemetry semantic conventions** (`http.request.method`, `http.route`, `db.system`, `messaging.destination.name`), so every tool understands them without per-service mapping. Spans are where high-cardinality detail belongs: the tracking code, the customer id, the shipment id. Chapter 64's cardinality rule applies to metric labels, not to span attributes, because traces are priced by volume.

### 65.5.2 Propagation across processes

**The W3C Trace Context standard** defines two HTTP headers:

```
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
tracestate:  vendorname1=opaqueValue1,vendorname2=opaqueValue2
```

`traceparent` carries the version, the trace id, the id of the span that made the call (which becomes the parent of the callee's span), and flags, of which the only one defined so far is "sampled". `tracestate` carries vendor-specific data alongside it, so systems from different vendors can share a trace without losing each other's information.

**W3C Baggage** is a separate header for application key-value pairs that should travel with the request:

```
baggage: customer.tier=enterprise,tenant.id=acme-retail
```

**Baggage is propagated to every downstream call, including to third parties if you are careless.** It adds bytes to every request, and anything put in it should be assumed visible to every service and vendor in the path. Use it for a few small, non-sensitive values that downstream services genuinely need (a tenant id for routing, a tier for sampling decisions), and never for personal data or credentials.

**Mixed formats are handled by configuring propagators,** not by rewriting services. During a migration, accept both formats and emit the standard one:

```yaml
# Spring Boot 3 with Micrometer Tracing and the OpenTelemetry bridge.
management:
  tracing:
    sampling:
      probability: 1.0          # record everything; the collector decides (65.5.6)
    propagation:
      consume: w3c, b3          # read either format on incoming requests
      produce: w3c, b3          # write both until the Go adapter is migrated
  otlp:
    tracing:
      endpoint: http://otel-agent:4318/v1/traces
```

**Writing both headers is the bridge;** once every service reads W3C, stop producing B3. This alone would have repaired Section 65.1's fourth failure without a code change in either team's service.

**At the system edge, do not trust inbound context blindly.** An external client can send a `traceparent` with the sampled flag set on every request, forcing you to record and store all of them, or reuse one trace id across millions of requests. The gateway should start a new trace for untrusted callers (optionally recording the client's context as a span link), and make its own sampling decision.

### 65.5.3 Propagation inside a process

**Inside a JVM, the current span lives in a thread-local context.** Framework instrumentation sets it when a request arrives, and HTTP and database clients read it when making calls. That works until the work moves to another thread.

```java
// Section 65.1's pricing fan-out. The executor's threads have no
// context, so each carrier call starts a NEW root trace.
public Quote quote(QuoteRequest req) {
    List<CompletableFuture<CarrierRate>> calls = carriers.stream()
            .map(c -> CompletableFuture.supplyAsync(() -> c.rate(req), carrierExecutor))
            .toList();
    return Quote.cheapest(calls.stream().map(CompletableFuture::join).toList());
}
```

**The fix is to wrap the executor,** so the caller's context is captured at submission and restored in the worker thread for the duration of the task:

```java
@Configuration
public class ExecutorConfig {

    // Option 1: Spring's task decorator, which propagates Micrometer's
    // context (tracing, MDC) across the thread hand-off.
    @Bean
    public ThreadPoolTaskExecutor carrierExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(32);
        executor.setMaxPoolSize(32);
        executor.setQueueCapacity(500);
        executor.setThreadNamePrefix("carrier-rate-");
        executor.setTaskDecorator(new ContextPropagatingTaskDecorator());
        executor.initialize();
        return executor;
    }

    // Option 2: the OpenTelemetry API directly, for a plain ExecutorService.
    @Bean
    public ExecutorService labelRenderExecutor() {
        return Context.taskWrapping(Executors.newFixedThreadPool(8));
    }
}
```

**Every place work changes threads is a propagation boundary:** executors, `@Async` methods, scheduled tasks that continue a request, reactive operators, and virtual thread hand-offs in some frameworks. The OpenTelemetry Java agent instruments the common executors automatically, which is one of the strongest arguments for using it. **The test is simple: a trace with a long span and no children, where you know the code makes calls, has a broken boundary inside it.**

### 65.5.4 Propagation across asynchronous hops

**A message carries context in its headers, written by the producer and read by the consumer.** Kafka, RabbitMQ, SQS, and Pub/Sub all support message headers or attributes for this.

```java
@Component
public class ShipmentEventPublisher {

    private static final TextMapSetter<Headers> HEADER_SETTER =
            (headers, key, value) ->
                    headers.remove(key).add(key, value.getBytes(StandardCharsets.UTF_8));

    private final KafkaTemplate<String, String> kafka;
    private final Tracer tracer;
    private final TextMapPropagator propagator;

    public ShipmentEventPublisher(KafkaTemplate<String, String> kafka, OpenTelemetry otel) {
        this.kafka = kafka;
        this.tracer = otel.getTracer("tracking.booking");
        this.propagator = otel.getPropagators().getTextMapPropagator();
    }

    public void publishBooked(String shipmentId, String payload) {
        Span span = tracer.spanBuilder("shipment-events publish")
                .setSpanKind(SpanKind.PRODUCER)
                .setAttribute("messaging.system", "kafka")
                .setAttribute("messaging.destination.name", "shipment-events")
                .startSpan();
        try (Scope ignored = span.makeCurrent()) {
            ProducerRecord<String, String> record =
                    new ProducerRecord<>("shipment-events", shipmentId, payload);
            // Writes traceparent, tracestate and baggage into the record headers,
            // with this PRODUCER span as the parent of whatever consumes it.
            propagator.inject(Context.current(), record.headers(), HEADER_SETTER);
            kafka.send(record);
        } catch (RuntimeException e) {
            span.recordException(e);
            span.setStatus(StatusCode.ERROR);
            throw e;
        } finally {
            span.end();
        }
    }
}
```

```java
@Component
public class LabelRequestListener {

    private static final TextMapGetter<Headers> HEADER_GETTER = new TextMapGetter<>() {
        @Override
        public Iterable<String> keys(Headers headers) {
            List<String> keys = new ArrayList<>();
            headers.forEach(h -> keys.add(h.key()));
            return keys;
        }

        @Override
        public String get(Headers headers, String key) {
            if (headers == null) return null;
            Header h = headers.lastHeader(key);
            return h == null ? null : new String(h.value(), StandardCharsets.UTF_8);
        }
    };

    private final Tracer tracer;
    private final TextMapPropagator propagator;
    private final LabelService labels;

    public LabelRequestListener(OpenTelemetry otel, LabelService labels) {
        this.tracer = otel.getTracer("tracking.label");
        this.propagator = otel.getPropagators().getTextMapPropagator();
        this.labels = labels;
    }

    @KafkaListener(topics = "shipment-events", groupId = "label-svc")
    public void onEvent(ConsumerRecord<String, String> record) {
        Context parent = propagator.extract(Context.current(), record.headers(), HEADER_GETTER);

        Span span = tracer.spanBuilder("shipment-events process")
                .setParent(parent)
                .setSpanKind(SpanKind.CONSUMER)
                .setAttribute("messaging.system", "kafka")
                .setAttribute("messaging.destination.name", "shipment-events")
                // How long the message waited: this is where 40 minutes hides.
                .setAttribute("app.queue.lag_ms",
                        System.currentTimeMillis() - record.timestamp())
                .startSpan();
        try (Scope ignored = span.makeCurrent()) {
            labels.generate(record.key(), record.value());
        } catch (RuntimeException e) {
            span.recordException(e);
            span.setStatus(StatusCode.ERROR);
            throw e;
        } finally {
            span.end();
        }
    }
}
```

**In practice, let the framework do it.** Spring Kafka propagates context through headers when observation is enabled (`spring.kafka.template.observation-enabled=true` and `spring.kafka.listener.observation-enabled=true`), and the OpenTelemetry Java agent instruments the Kafka clients directly. The manual version above is shown so the mechanism is visible, and because one hand-written producer that bypasses the instrumented client is exactly how Section 65.1's traces broke.

**Parent or link?** When one message is consumed by one handler, making the consumer span a child of the producer span gives one trace from booking to label. When a consumer processes a batch of 500 messages from 500 different traces, the batch span cannot have 500 parents. **The batch span gets its own trace, with a span link to each message's context**, and the per-message processing spans can still be children of their individual producers. Links also suit work triggered long after the original request, such as a nightly reconciliation that references the bookings it covers, where joining one trace that lasts 14 hours would distort every latency view.

**The time between the producer span and the consumer span is the queue time,** and for event-driven flows it is often the largest number in the trace. Section 65.1's 40 minute label delay was consumer lag, which a connected trace shows directly as a 40 minute gap between two spans.

### 65.5.5 Instrumentation

| Approach | What you get | Cost |
|---|---|---|
| **Auto-instrumentation** (OTel Java agent, framework integrations) | HTTP server and client, gRPC, JDBC, Redis, Kafka, executors; no code | Generic span names; a startup-time agent |
| **Framework observation** (Spring Boot plus Micrometer Tracing) | The same for Spring components, configured in properties | Covers what Spring instruments |
| **Manual spans** | Business operations, internal stages, key attributes | Code to write and maintain |

**Start with automatic instrumentation everywhere, then add manual spans where the automatic tree has holes.** A span is worth adding when an operation is significant in latency, can fail independently, or represents a business step someone will ask about.

```java
// A manual span around a business operation that auto-instrumentation
// sees only as "some CPU time between two JDBC calls".
public Label generate(String shipmentId, ShipmentEvent event) {
    Span span = tracer.spanBuilder("label.render")
            .setAttribute("shipment.id", shipmentId)          // fine on a span
            .setAttribute("carrier", event.carrier())
            .setAttribute("label.format", event.labelFormat())
            .startSpan();
    try (Scope ignored = span.makeCurrent()) {
        byte[] pdf = renderer.render(event);
        span.setAttribute("label.bytes", pdf.length);
        return labelRepository.save(shipmentId, pdf);
    } finally {
        span.end();
    }
}
```

**Span naming rules:**

| Good name | Bad name | Why |
|---|---|---|
| `GET /v1/track/{code}` | `GET /v1/track/TRK8812734` | Names are grouped and aggregated; ids create millions of groups |
| `SELECT shipments` | the full SQL text | Put the statement in an attribute, sanitised |
| `label.render` | `doWork` | Someone must recognise it at 03:00 |

**Record errors on the span where they happen,** with `recordException` and an ERROR status. Tail sampling, error dashboards, and trace search all key on status, and an exception that is only logged is invisible to them.

### 65.5.6 Sampling

**Sampling decides which traces are kept.** Two places to decide, with very different consequences:

```
HEAD-BASED: decided when the trace starts, at the root
  + cheap: unsampled requests record nothing anywhere
  + simple: the decision travels in the traceparent flag
  - blind: it cannot know which requests will be slow or fail
  Section 65.1: 1% of 1,100 slow bookings = 11 traces

TAIL-BASED: decided after the trace completes, in the collector
  + keeps what matters: every error, every slow request,
    plus a small baseline of normal ones
  - every service must export every span to the collector
  - the collector must buffer whole traces until they finish
  - all spans of one trace must reach the same collector instance
```

**Head sampling must be consistent across the trace,** or every trace is incomplete. The root decides, the decision travels in the `sampled` flag, and every downstream service follows it. In OpenTelemetry this is the `ParentBased` sampler wrapping a ratio sampler at the root, which is what Spring Boot configures from `management.tracing.sampling.probability`. **A service that samples independently at 1 percent turns a 1 percent sampled trace of seven services into a complete trace one time in 10^14.**

**Tail sampling is where the value is.** In the OpenTelemetry Collector:

```yaml
processors:
  tail_sampling:
    decision_wait: 15s              # wait this long after the first span before deciding
    num_traces: 500000              # traces held in memory awaiting a decision
    expected_new_traces_per_sec: 4000
    decision_cache:
      sampled_cache_size: 1000000   # remember kept trace ids, so late spans follow the decision
    policies:
      - name: keep-errors
        type: status_code
        status_code:
          status_codes: [ERROR]
      - name: keep-slow
        type: latency
        latency:
          threshold_ms: 1000
      - name: keep-enterprise-slowish
        type: and
        and:
          and_sub_policy:
            - name: tier
              type: string_attribute
              string_attribute: { key: customer.tier, values: [enterprise] }
            - name: over-300ms
              type: latency
              latency: { threshold_ms: 300 }
      - name: baseline
        type: probabilistic
        probabilistic:
          sampling_percentage: 2
```

**Every span of a trace must reach the same tail-sampling instance,** or each instance sees fragments and decides on partial evidence. The standard shape is two tiers: agents that route by trace id, and a tail-sampling tier behind them. The routing tier discovers the sampling tier through a headless Service, which is Chapter 63's discovery doing exactly the job it was built for:

```yaml
# Tier 1: agent collectors. Route every span by trace id, so all spans
# of a trace land on the same tail-sampling instance.
exporters:
  loadbalancing:
    routing_key: traceID
    protocol:
      otlp:
        tls:
          insecure: true
    resolver:
      dns:
        hostname: otel-tail-sampler-headless.observability.svc.cluster.local
        port: 4317
```

**When the sampling tier scales, routing changes and some in-flight traces split** between the old and new owner. The load balancing exporter uses consistent hashing (Chapter 50) so only a fraction of traces move, and the damage is a brief burst of incomplete traces rather than a total loss.

**The arithmetic that makes tail sampling worth it:**

```
Platform: ~45,000 spans/s at 100%  (~2 TB/day stored)

Head 1%:     ~450 spans/s stored.   Cheap. Keeps 1% of failures.
Tail policy: errors (0.3%) + slow (2.5%) + 2% baseline of the rest
             ~ 4.8% of traces stored, ~ 2,200 spans/s, ~ 95 GB/day
             Keeps 100% of failures and 100% of slow requests.

The cost moves rather than vanishes: every span crosses the network to
the collectors, and the sampling tier holds ~15 s of traffic in memory
(~ 675,000 spans).
```

**A common hybrid** is head sampling at a moderate rate for very high-volume, low-value traffic (health checks at 0, tracking lookups at 10 percent) combined with tail sampling for the rest. Whatever is chosen, **record the sampling rate on each kept trace**, so that counts derived from traces can be scaled back to real volumes. And keep metrics unsampled: Chapter 64's RED metrics count every request, so rates and error ratios never depend on which traces were kept.

### 65.5.7 Reading a trace

**The critical path is the chain of spans that determined the end-to-end latency.** In a parallel fan-out, only the slowest branch is on it. In Section 65.4's trace, carrier B's 2,350 milliseconds is on the critical path; carrier A's 190 milliseconds is not, and making it ten times faster changes nothing the user sees. Optimising spans off the critical path is the most common way to waste a performance project. Uber's published work on critical path analysis across many traces (CRISP) applies the same idea to whole populations of requests rather than one trace at a time.

**Gaps are information.** Time inside a parent span not covered by any child is local work, queueing, garbage collection, lock contention, or a call nobody instrumented. A 2.4 second span with a 50 millisecond child has 2.35 seconds of something to explain, and Section 65.1's pricing span was exactly that.

**Clock skew distorts cross-host timing.** Each span's timestamps come from its own host's clock. Durations within one span are reliable, measured on one machine. Comparisons across hosts can be off by milliseconds or more, which produces children that appear to start before their parents. Trace viewers such as Jaeger adjust for obvious skew using the CLIENT and SERVER span pair, and the honest reading is: **trust durations, be cautious with cross-host offsets smaller than the skew.**

**One trace is an anecdote.** The most valuable trace analysis is aggregate: latency by service and operation derived from spans, the service dependency graph built from CLIENT and SERVER pairs, and comparison of the critical paths of slow traces against normal ones. Modern trace stores support querying spans by attribute ("all spans where `carrier = carrier-b` and duration over 1 second, grouped by hour"), which turns traces into an exploratory dataset in the sense Chapter 64 described.

**Connect it to the other signals:** trace ids in every log line (Micrometer Tracing puts them in the MDC automatically), and exemplars on latency histograms that link to kept traces. With tail sampling, exemplars should point at traces that were actually retained, which is a reason to prefer slow and error traces in the policy: those are the ones a person clicks.

## 65.6 Architecture Diagram

```mermaid
graph TB
    GW[API gateway<br/>starts trace for untrusted callers<br/>own sampling decision] -->|traceparent| B[booking-svc]
    B -->|traceparent| P[pricing-svc]
    P -->|wrapped executor<br/>context restored per task| CA[carrier A / B / C calls]
    B -->|traceparent in Kafka headers| K[(Kafka<br/>shipment-events)]
    K --> L[label-svc<br/>CONSUMER span, child of PRODUCER<br/>queue lag as attribute]
    L -->|traceparent AND b3<br/>during migration| GO[carrier-adapter Go]

    B -.OTLP all spans.-> AG[Agent collectors<br/>route by trace id]
    P -.-> AG
    L -.-> AG
    GO -.-> AG
    AG -->|loadbalancing exporter<br/>consistent hash on traceID| TS[Tail-sampling collectors<br/>keep errors, slow,<br/>enterprise over 300 ms, 2% baseline]
    TS --> ST[(Trace store)]
    ST -.trace_id.-> LG[(Logs)]
    MX[(Metrics: unsampled RED<br/>exemplars -> kept traces)] -.-> ST
```

```
  external client
      |
  GATEWAY        new trace for untrusted callers; never let clients force sampling
      | traceparent
  booking-svc ---------------------------> pricing-svc
      |                                       | executor WRAPPED: context restored
      |                                       +--> carrier A, B, C   (children, in parallel)
      | traceparent in KAFKA HEADERS
      v
  [ shipment-events ]   <- queue time shows as the gap PRODUCER -> CONSUMER
      |
  label-svc  (CONSUMER span; batch consumers use LINKS)
      | traceparent + b3 during migration
  carrier-adapter (Go)

  every service exports ALL spans (OTLP)
      |
  AGENT COLLECTORS ---- route by trace id (consistent hash) ---->
      |
  TAIL-SAMPLING COLLECTORS   hold ~15 s, decide per complete trace:
      keep ERRORS, keep SLOW, keep enterprise > 300 ms, 2% baseline
      |
  TRACE STORE  <-- exemplars from unsampled metrics
      |
      +-- trace_id --> log lines
```

## 65.7 Request Flow

```mermaid
sequenceDiagram
    participant GW as Gateway
    participant B as booking-svc
    participant P as pricing-svc
    participant K as Kafka
    participant L as label-svc
    participant AG as Agent collector
    participant TS as Tail sampler

    GW->>GW: new trace 4bf9..., root span
    GW->>B: POST /v1/bookings, traceparent 00-4bf9...-a1-01
    B->>P: POST /v1/quotes, traceparent 00-4bf9...-b2-01
    P->>P: fan-out on wrapped executor (3 child spans)
    P-->>B: quote after 2,410 ms (carrier B slow)
    B->>K: publish, traceparent in record headers
    B-->>GW: 201 Created after 2,790 ms
    GW->>AG: spans (root)
    B->>AG: spans
    P->>AG: spans
    AG->>TS: all spans of 4bf9... to the SAME sampler
    Note over K,L: consumer lag: 40 minutes
    L->>K: poll
    K-->>L: record with traceparent
    L->>L: CONSUMER span, parent = PRODUCER span
    L->>AG: spans
    AG->>TS: same trace id, same sampler
    TS->>TS: decision: duration > 1 s -> KEEP
    Note over TS: the decision cache remembers kept trace ids,<br/>so the consumer span arriving 40 minutes<br/>later joins the kept trace
```

1. **The gateway starts the trace** and makes the sampling decision for untrusted callers.
2. **Every outgoing call carries `traceparent`,** with the current span as the parent of the next.
3. **Thread hand-offs restore the context,** so parallel calls appear as children.
4. **Messages carry the context in headers,** and the consumer span continues the same trace, with the queue time visible as the gap.
5. **All spans of one trace are routed to one tail sampler,** which decides on the complete trace.
6. **Spans that arrive after the decision** follow the decision already made for their trace, provided the sampler keeps a cache of decided trace ids; without one, a consumer span arriving 40 minutes later is judged alone as a fragment.

## 65.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Instrumentation | Records spans | Gaps: uninstrumented calls and stages | Auto-instrumentation plus manual spans for business steps |
| HTTP propagation | Carries context between services | Mixed formats split traces | W3C everywhere; consume both during migration |
| In-process propagation | Carries context across threads | Executors drop it; orphaned root traces | Wrapped executors, task decorators, the Java agent |
| Message propagation | Carries context through queues | Hand-written producers skip headers | Instrumented clients; inject and extract explicitly |
| Links | Relate spans across traces | Batch work forced into one parent | Span links for batches and delayed work |
| Edge handling | Decides on inbound context | Clients force sampling or reuse ids | New trace for untrusted callers |
| Head sampler | Early, cheap decision | Discards the slow and failed requests | ParentBased; low rate only for low-value traffic |
| Tail sampler | Decides on complete traces | Fragments across instances | Route by trace id with consistent hashing |
| Collector tier | Buffers and exports | Drops spans randomly under load | Capacity for peak; drop whole traces, not random spans |
| Span naming | Grouping and search | Ids in names create millions of groups | Route templates and stable operation names |
| Error status | Marks failures | Exceptions only logged | `recordException` and ERROR status on the span |
| Correlation | Links traces to logs and metrics | No trace id in logs | Trace and span ids in MDC; exemplars |

## 65.9 Production Example

**Google's Dapper paper** (2010) is the foundation of the field, and its design principles still define good tracing. Dapper aimed for ubiquitous deployment with low overhead and application-level transparency: rather than asking every team to instrument their code, Google instrumented a small set of common libraries (the RPC system, threading and control-flow libraries) so that nearly every service produced traces without changes. The paper describes aggressive sampling, as low as one trace in 1,024 for high-throughput services, and argues that at Google's request volumes even that rate retained enough data to be useful. The context that travels with each RPC, and the tree of spans it produces, is the model every system since has adopted.

**Zipkin**, open-sourced by Twitter in 2012, brought the Dapper model to the wider industry, and its B3 headers became a de facto standard for years, which is why so many estates still contain them. **Jaeger**, built at Uber and later a graduated CNCF project, did the same for the next generation, with adaptive sampling and a storage model designed for large volumes. Uber has also published work on analysing critical paths across large numbers of traces to find which services actually determine end-to-end latency.

**Meta's Canopy** (SOSP 2017) describes tracing across browsers, mobile clients, and backend services in one system, and its central lesson is the one in Section 65.5.7: individual traces are rarely the end product. Canopy processes traces into derived datasets and features that engineers query in aggregate, because the questions that matter are about populations of requests.

**The W3C Trace Context Recommendation** standardised the `traceparent` and `tracestate` headers so that services, proxies, and vendors can share one trace, ending the era of incompatible header formats that produced Section 65.1's split traces. **OpenTelemetry**, formed from the merger of OpenTracing and OpenCensus, uses it as the default propagator and provides the SDKs, auto-instrumentation agents, and the Collector (including the tail-sampling and load-balancing components in Section 65.5.6) that most new tracing deployments are built on.

## 65.10 Advantages

- **Shows where time goes across services,** which no per-service metric can.
- **Reveals the real dependency graph** and whether calls run in parallel or in sequence.
- **Makes queue time visible** across asynchronous hops.
- **Finds the critical path,** so optimisation effort goes where it changes latency.
- **Links the other signals:** trace ids connect logs and exemplars connect metrics.
- **Mostly automatic** for standard protocols and clients once instrumentation is in place.
- **Standardised** through W3C Trace Context and OpenTelemetry, across languages and vendors.

## 65.11 Limitations

- **Every hop must cooperate;** one service, thread pool, or queue that drops context breaks the trace.
- **Sampling discards data,** and head sampling discards it blindly.
- **Tail sampling costs network, memory, and collector capacity,** and needs trace-aware routing.
- **Clock skew limits precision** for cross-host timing.
- **Asynchronous and batch work** fits the tree model awkwardly and needs links.
- **Overhead** is small per span and real at high span counts.
- **Third-party services** usually do not propagate or report spans, leaving opaque segments.

## 65.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Distributed tracing | Cross-service latency and causality | Instrumentation, propagation, storage | Correlating logs by timestamp across services |
| Auto-instrumentation | Broad coverage with no code | Generic names; agent at startup | Every team instruments by hand, inconsistently |
| Manual spans | Business-level visibility | Code to maintain | Holes in the tree where the time goes |
| Head sampling | Cheapest; simple | Misses most interesting requests | Record everything, or decide later |
| Tail sampling | Keeps every error and slow trace | Collector tier, memory, trace-aware routing | Rare failures almost never captured |
| 100% sampling | Every trace available | Storage and collector cost at full volume | Statistical gaps |
| Parent-child across queues | One trace end to end | Traces lasting minutes or hours | Disconnected traces per hop |
| Span links | Correct model for batches | Tools render links less well than trees | Fake parents or lost relationships |
| W3C standard propagation | Interoperability across teams and vendors | Migration from older formats | Traces split at format boundaries |

The trade at the centre: **you pay for instrumentation discipline in every service and for keeping a fraction of traces, in exchange for answering "where did this request's time go?" across process boundaries.** The discipline is the expensive part, because it is only worth anything when every hop honours it.

## 65.13 Common Mistakes

- **Head sampling at a low rate as the only strategy,** discarding nearly every failure.
- **Independent sampling decisions per service,** producing fragments instead of traces.
- **Executors and `@Async` without context propagation,** creating orphaned root traces.
- **Hand-written message producers** that do not write trace headers.
- **Mixed propagation formats** with no bridge between them.
- **Batch consumers forced into one parent** instead of using links.
- **Tail sampling without trace-id routing,** so every sampler sees fragments.
- **Raising sampling to 100 percent during an incident** without collector capacity.
- **Ids and raw URLs in span names.**
- **Errors logged but not recorded on the span.**
- **No trace id in logs,** so traces and logs cannot be joined.
- **Trusting inbound `traceparent` from the internet,** letting clients force sampling.
- **Personal data in baggage,** propagated to every downstream service and vendor.
- **Reading cross-host offsets more precisely than clock skew allows.**

## 65.14 Interview Questions

1. What is a trace and what is a span? What fields does a span have?
2. How does trace context move between services? Describe the `traceparent` header.
3. How is context lost inside a single service, and how do you prevent it?
4. How do you trace across Kafka? When would you use a span link instead of a parent?
5. Compare head-based and tail-based sampling. What does tail sampling require operationally?
6. Why must head sampling decisions be consistent across services?
7. A span lasts 2.4 seconds and its children total 50 milliseconds. What could explain the gap?
8. What is the critical path, and why does it matter for optimisation?
9. How do you migrate an estate from B3 to W3C headers without breaking traces?
10. How should a gateway treat trace headers from external clients?
11. How do traces connect to logs and metrics?

## 65.15 Production Best Practices

- **Standardise on W3C Trace Context** and OpenTelemetry; bridge older formats during migration.
- **Start from automatic instrumentation,** then add manual spans for business steps and holes.
- **Wrap every executor** and use framework support for `@Async`, reactive code, and scheduled work.
- **Propagate through every message** with instrumented clients, and record queue lag on consumer spans.
- **Use span links for batch consumers** and long-delayed work.
- **Use tail sampling** to keep all errors and slow traces plus a small baseline.
- **Route spans by trace id** to the tail-sampling tier, using consistent hashing.
- **Size the collector tier for peak,** and drop whole traces rather than random spans under pressure.
- **Keep span names low-cardinality** and put ids in attributes.
- **Record exceptions and ERROR status** on the span where the failure happens.
- **Put trace and span ids in every log line,** and enable exemplars on latency histograms.
- **Start new traces for untrusted inbound requests;** never let external clients force sampling.
- **Keep baggage small and free of personal data.**
- **Test propagation in CI:** a request through the full path must produce one connected trace.

## 65.16 Summary

Distributed tracing records one request's path through a system as a tree of timed spans, sharing a trace id and linked by parent span ids, and it answers the question no per-service signal can: where did this request's time go across all the services it touched. Section 65.1 shows that having tracing deployed is not the same as having traces: the slow requests were not sampled, the traces stopped at Kafka, the parallel carrier calls were orphaned, the Go adapter split every trace in two, and turning sampling up to 100 percent made the traces expensive and incomplete at the same time.

**Propagation is a contract every hop must honour, and it fails silently.** Between services, the W3C `traceparent` header carries the trace id, the parent span id, and the sampled flag, and mixed formats such as B3 are bridged by configuring propagators to accept both and emit both until the migration is done. Inside a service, the context lives in thread-local storage and is dropped whenever work moves to another thread, so every executor, `@Async` method, and reactive pipeline needs context propagation, which wrapped executors and the OpenTelemetry agent provide. Across queues, the producer writes the context into message headers and the consumer extracts it, making its span a child of the producer's, so queue time appears directly as the gap between them; batch consumers that process messages from many traces use span links rather than pretending to have one parent. A long span with no children, where you know the code makes calls, is the signature of a broken boundary.

**Sampling decides whether tracing is useful.** Head sampling decides at the root before anything is known, so it keeps failures at the same low rate as successes, and it must be consistent across services or every trace is fragmented. Tail sampling decides after the trace completes, so it can keep every error and every slow request plus a small baseline, which in Section 65.1's terms means keeping all 1,100 slow bookings instead of 11, at around a twentieth of the cost of storing everything. Its price is operational: every span must reach the collectors, the sampling tier holds seconds of traffic in memory, and all spans of one trace must reach the same instance, which is done by routing on trace id with consistent hashing to a tier found through service discovery.

Finally, traces are read for the critical path, not for every span. In a parallel fan-out only the slowest branch determines latency, and optimising anything off that path changes nothing the user sees. Gaps inside a span point to queueing, garbage collection, contention, or missing instrumentation. Cross-host timing is limited by clock skew, so durations are trustworthy and small cross-host offsets are not. And traces deliver most when joined to the other signals: trace ids in every log line and exemplars on latency histograms let an engineer move from an alert, to the slow request, to the exact log lines that explain it, which is the incident path Chapter 64 described.

## 65.17 Quick Revision Notes

- **Trace** = one request; **span** = one timed operation; tree via parent span ids.
- **Span kinds:** SERVER, CLIENT, PRODUCER, CONSUMER, INTERNAL. CLIENT to SERVER gap = network plus queueing.
- **`traceparent: 00-<trace id 32 hex>-<parent span id 16 hex>-<flags, 01 = sampled>`.**
- **`tracestate`** = vendor data. **`baggage`** = app key-values, propagated everywhere: small, no PII.
- **Mixed formats:** consume W3C and B3, produce both, then retire B3.
- **Threads drop context.** Wrap executors (`ContextPropagatingTaskDecorator`, `Context.taskWrapping`).
- **Queues: inject into headers, extract in the consumer.** Gap = queue time.
- **Batches and delayed work: span LINKS,** not a fake parent.
- **Span names low-cardinality;** ids go in attributes (fine on spans, not on metrics).
- **Record exceptions and ERROR status on the span.**
- **Head sampling:** cheap, blind, must be parent-based and consistent.
- **Tail sampling:** keep errors + slow + baseline; route by trace id to one sampler; buffer seconds of traffic.
- **Metrics stay unsampled;** traces are for explanation, metrics for counting.
- **Critical path** decides latency; gaps mean queueing, GC, or missing instrumentation.
- **Clock skew:** trust durations, not small cross-host offsets.
- **Edge:** new trace for untrusted callers; clients must not force sampling.

## 65.18 Mini Quiz

1. Why did 1 percent head sampling yield only 11 traces of 1,100 slow bookings, and what would have kept all of them?
2. Seven services each sample independently at 1 percent. How often is a trace complete?
3. A trace ends at the booking service's Kafka publish. What is missing, and where?
4. Pricing's span lasts 2.4 seconds with no children, although it calls three carriers. What happened?
5. Why must every span of a trace reach the same tail-sampling instance?
6. When should a consumer span use a link instead of a parent?
7. Why did raising sampling to 100 percent make the traces worse?

**Answers**

1. Because a head-based decision is made at the root, before the request has done anything, so it cannot know which requests will turn out slow or fail; it keeps every kind of request at the same rate, and 1 percent of 1,100 is 11. The slow requests are a small fraction of all traffic and the ones that matter most, so a blind uniform rate is the worst fit for them. Tail-based sampling waits until the trace is complete and then applies policies such as "keep everything over one second, keep every error, keep 2 percent of the rest", which would have kept all 1,100 slow bookings while storing only around a twentieth of total trace volume.

2. Essentially never. If each service decides independently with probability 0.01, all seven keep their spans for the same request with probability 0.01 to the seventh power, which is one in 10^14. Almost every trace in the store is a fragment from one or two services. The fix is consistent sampling: the root makes the decision once, it travels in the sampled flag of `traceparent`, and every downstream service follows its parent's decision, which is what the `ParentBased` sampler does. Each request is then either fully traced or not traced at all.

3. The trace context was not written into the Kafka message headers, so the label service's consumer had nothing to extract and started a fresh root trace for each message. The break is at the producer, where a hand-written publish bypassed the instrumented client, though it could equally be a consumer that does not extract. The fix is to inject the current context into the record headers when producing, extract it when consuming, and start the consumer span with the extracted context as its parent, or to rely on Spring Kafka observation or the OpenTelemetry agent to do this. Once connected, the 40 minute label delay appears directly in the trace as the gap between the producer and consumer spans.

4. The carrier calls were made on a thread pool whose threads did not have the request's trace context. The context is stored in a thread-local, and submitting work to an executor runs it on a different thread, so each carrier call found no current span and started a new root trace of its own. Pricing's span therefore shows 2.4 seconds of apparently unexplained time, while three orphaned traces elsewhere hold the answer. Wrapping the executor, with Spring's `ContextPropagatingTaskDecorator` or OpenTelemetry's `Context.taskWrapping`, captures the context at submission and restores it in the worker, making the three calls children of the pricing span, where carrier B's 2.35 seconds is immediately visible.

5. Because the sampling decision depends on properties of the whole trace, such as its total duration or whether any span has an error, and an instance that sees only some of the spans cannot evaluate them. If spans are spread across instances, one instance might see the error span and keep its fragment while another sees only healthy spans and drops its fragment, producing incomplete traces even for the requests the policy was meant to keep. The standard solution is a routing tier that hashes on the trace id and forwards every span of a trace to the same sampling instance, using consistent hashing so that scaling the sampling tier moves only a fraction of traces.

6. When the consumer's work does not have a single natural parent. A batch consumer that processes 500 messages from 500 different requests in one operation cannot be a child of all of them, so its span belongs to its own trace with a link to each message's context, preserving the relationships without inventing a false hierarchy. Links also suit work that happens long after the triggering request, such as nightly reconciliation, where making it a child would produce traces lasting many hours and distort latency analysis. When one message drives one handler shortly after it was produced, a parent-child relationship is better, because it gives one connected trace from the original request through the queue.

7. Because the collectors were sized for 1 percent of the volume and the increase was a hundredfold. Under back-pressure they dropped spans, and they dropped individual spans at random rather than whole traces, so most traces lost some of their spans and became incomplete, which is worse than having fewer complete traces. The storage cost rose by the same factor at the same time. The better response is tail sampling, which keeps every slow and failed trace while storing a small fraction of the total, with a collector tier sized for peak span rates and, where dropping is unavoidable, a policy that drops whole traces so the ones kept remain complete.

## 65.19 Hands-on Exercise

**Part 1: trace a request.** Build three Spring Boot services calling each other over HTTP with Micrometer Tracing and the OpenTelemetry bridge, exporting to Jaeger. Confirm one request produces one connected trace and that log lines carry its trace id.

**Part 2: break it with a thread pool.** Make the middle service fan out to two downstream calls on a plain `ExecutorService`. Observe the orphaned traces. Wrap the executor and confirm the calls become children.

**Part 3: cross a queue.** Publish to Kafka from one service and consume in another, first with a raw producer and no headers, then with context injected and extracted. Add a 30 second consumer delay and find it in the trace.

**Part 4: mix formats.** Run one service that speaks only B3. Observe the split traces. Configure the others to consume and produce both formats and confirm the trace reconnects.

**Part 5: head versus tail.** Generate traffic where 2 percent of requests are slow and 0.5 percent fail. Sample at 1 percent head-based and count how many slow and failed traces are kept. Then run two Collector tiers with the load balancing exporter and the tail sampling processor, and count again.

**Part 6: break tail sampling.** Remove the trace-id routing and run two tail-sampling collectors behind a round-robin balancer. Count incomplete kept traces.

**Part 7: find the critical path.** Build a fan-out with three parallel calls of different latency. Speed up the fastest one by ten times and measure end-to-end latency. Then speed up the slowest one and compare.

## 65.20 Further Reading

- Sigelman et al., "Dapper, a Large-Scale Distributed Systems Tracing Infrastructure", Google Technical Report, 2010.
- W3C Trace Context Recommendation and the W3C Baggage specification.
- OpenTelemetry documentation on context propagation, sampling, semantic conventions, and the Collector's tail sampling processor and load balancing exporter.
- Kaldor et al., "Canopy: An End-to-End Performance Tracing and Analysis System", SOSP 2017.
- Zhang et al., "CRISP: Critical Path Analysis of Large-Scale Microservice Architectures", USENIX ATC 2022.
- Jaeger and Zipkin documentation, for trace storage, clock skew adjustment, and B3 propagation.
- Spring Boot and Micrometer Tracing documentation on propagation types, sampling, and context propagation across executors.
- Chapter 64 of this book for metrics, logs, exemplars, and SLOs, Chapter 56 for event-driven flows and asynchronous hops, Chapter 53 for Kafka headers and consumer lag, Chapter 26 for why tracing is a prerequisite for microservices, Chapter 27 for what a service mesh can and cannot propagate, Chapter 50 for consistent hashing, and Chapter 7 for tail latency.

---

**Next chapter: Chapter 66, Authentication and Authorization.** Who is making this request and what are they allowed to do: sessions, API keys, and tokens as credential types, where in the request path each check belongs, and why authorization decisions fail far more often than authentication does.
