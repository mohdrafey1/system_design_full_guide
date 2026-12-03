# Chapter 83: Behavioural Patterns: Observer, Strategy

## 83.1 Problem Statement

When a carrier reports a delivery, the tracking platform calls `ShipmentService.markDelivered()`. Over two years it has grown into this:

```java
@Transactional
public void markDelivered(TrackingCode code, Instant at, String signer) {
    Shipment s = repo.findByTrackingCode(code).orElseThrow();
    s.markDelivered(at, signer);

    emailService.sendDeliveredEmail(s);          // added year one
    smsService.sendDeliveredSms(s);              // added year one
    webhookClient.post(s.customerWebhookUrl(),   // added for enterprise customers
                       DeliveredPayload.of(s));
    billing.createInvoice(s);                    // finance
    analytics.track("shipment_delivered", s);    // product
    loyalty.awardPoints(s);                      // marketing
    warehouse.releaseSlot(s);                    // operations
}
```

Seven reactions to one event, all on the same thread, all inside one database transaction.

**One enterprise customer's webhook endpoint starts hanging until the 30 second timeout.** That customer accounts for about 12 percent of deliveries. At the evening peak of 4,000 delivery scans a minute, roughly 480 a minute now hold a database connection for 30 seconds each, because the transaction stays open while the webhook call waits. That needs around 240 connections; the pool has 40. **Within seconds the pool is exhausted and every scan for every customer stops processing.** Kafka consumer lag reaches **2.4 million scans** and takes **3 hours 40 minutes** to drain. All 400 customers see stale tracking pages because one customer's server was slow.

Two weeks later, the analytics SDK starts throwing after a schema change on the vendor's side. The exception propagates out of `markDelivered`, and **the transaction rolls back. 18,000 deliveries are not recorded** over a morning, but the email and SMS calls ran before the analytics call, so **18,000 customers are told their parcel was delivered by a system that still says it is out for delivery.**

The same month, a second problem surfaces in a different shape. The estimated delivery time is computed by a `switch` on freight mode and service level, and that `switch` exists in **four places**: the tracking page, the notification text, the SLA breach monitor, and the public customer API. Operations changes the rule for express road freight. The change lands in three of the four. **For a week, the customer API promises next-day delivery while the tracking page says two days, and support receives 1,400 tickets** asking which one is true.

**Both failures come from the same kind of knowledge sitting in the wrong class.** The code that knows a delivery happened also knows everyone who cares about it, so one slow or broken listener takes down the event itself. And every piece of code that needs an ETA knows every way of computing one, so a rule change has to be made in four places. Observer removes the first kind of knowledge. Strategy removes the second.

## 83.2 Why This Problem Exists

**The easiest place to add a reaction is next to the event.** When marketing wanted loyalty points on delivery, the obvious edit was one line in `markDelivered`. Each line was cheap and reasonable. Seven lines later the method was coupled to seven teams, seven external systems, and seven failure modes.

**A transaction makes everything inside it atomic, including things that should not be.** Recording a delivery should succeed or fail on its own. Putting an analytics call inside the same transaction made the delivery's success depend on a third-party SDK that has nothing to do with it.

**Synchronous calls inherit each other's latency.** The method's latency is the sum of its callees' latencies, and its availability is the product of their availabilities. Chapter 10's arithmetic applies inside one method exactly as it does across services.

**Conditionals copy easily and drift silently.** The ETA `switch` was correct when it was copied. Each copy then evolved under a different team's care, and nothing in the code connected them.

**And both problems are invisible at small scale.** With 50 deliveries a minute and healthy vendors, the seven-line method is fast and the four ETA switches agree. The coupling exists from the first line; the failure waits for load or for change.

## 83.3 Real World Analogy

**Observer is a newspaper.** The newsroom writes the story and the press prints it. The newsroom does not phone each reader, does not know who they are, and does not wait for anyone to finish reading before printing tomorrow's edition. A subscriber who is on holiday does not stop the presses. New subscribers sign up without the editor being told. **The publisher's job ends when the paper is printed; delivery is someone else's system.** Section 83.1's `markDelivered` is an editor who personally reads the story aloud to seven people, in order, and cannot start the next story until the slowest one has finished listening.

And there is a subtlety the analogy captures well: **the paper is printed before it is delivered.** You never deliver news about something that was then retracted before going to print. Section 83.1's emails went out for deliveries that the database then rolled back, which is delivering a paper whose story was pulled.

**Strategy is a satnav's route preference.** "Fastest", "shortest", and "avoid tolls" are three algorithms for the same job: given a start and a destination, produce a route. Everything else the satnav does, following the route, announcing turns, recalculating when you miss one, is identical whichever algorithm you picked. **The algorithm is swappable; the machinery around it is not.** And the preference is chosen in one settings screen, not re-implemented in the turn announcer, the arrival time display, and the traffic alert module separately.

## 83.4 Simple Explanation

**Strategy:** define a family of interchangeable algorithms behind one interface, and let the caller use whichever one is selected without knowing which it is.

**Observer:** let an object announce that something happened, and let any number of other objects react, without the announcer knowing who they are.

| | Strategy | Observer |
|---|---|---|
| Removes from the caller | Knowledge of **how** something is computed | Knowledge of **who else** cares |
| Structure | One interface, many implementations, a selector | A subject, an event, a list of subscribers |
| How many run per call | **Exactly one** is chosen | **All** subscribers react |
| Return value | The caller needs the answer | The publisher needs nothing back |
| Spring form | Inject `List<Strategy>` or `Map<String, Strategy>` | `ApplicationEventPublisher` and `@EventListener` |
| JDK example | `Comparator` | `java.util.concurrent.Flow` (and the deprecated `Observable`) |
| Main danger | Selection logic scattered again | Slow or failing listeners hurting the publisher |

**The question that tells you which one you need:**

```
Do I need exactly ONE answer, computed one of several ways?
    -> Strategy.

Did something HAPPEN, and several independent parties want to react?
    -> Observer.
```

## 83.5 Technical Deep Dive

### 83.5.1 Strategy: one interface, one selector

The ETA problem. Four call sites each contained this:

```java
Instant eta;
switch (shipment.mode()) {
    case ROAD -> eta = shipment.serviceLevel() == EXPRESS
            ? shipment.pickedUpAt().plus(Duration.ofDays(1))
            : addBusinessDays(shipment.pickedUpAt(), 3);
    case AIR   -> eta = shipment.pickedUpAt().plus(Duration.ofDays(2));
    case OCEAN -> eta = vesselSchedule.arrivalFor(shipment.voyage()).plus(Duration.ofDays(4));
}
```

The Strategy version separates **the algorithms** from **the choice of algorithm**, and gives each exactly one home.

```java
public interface EtaStrategy {
    boolean supports(FreightMode mode, ServiceLevel level);
    Eta estimate(Shipment shipment);
}

@Component
class RoadStandardEta implements EtaStrategy {
    private final BusinessCalendar calendar;

    RoadStandardEta(BusinessCalendar calendar) { this.calendar = calendar; }

    public boolean supports(FreightMode m, ServiceLevel l) {
        return m == FreightMode.ROAD && l == ServiceLevel.STANDARD;
    }

    public Eta estimate(Shipment s) {
        return Eta.at(calendar.addBusinessDays(s.pickedUpAt(), 3), Confidence.HIGH);
    }
}

@Component
class OceanEta implements EtaStrategy {
    private final VesselSchedule vessels;

    OceanEta(VesselSchedule vessels) { this.vessels = vessels; }

    public boolean supports(FreightMode m, ServiceLevel l) { return m == FreightMode.OCEAN; }

    public Eta estimate(Shipment s) {
        Instant arrival = vessels.arrivalFor(s.voyage());
        return Eta.at(arrival.plus(Duration.ofDays(4)), Confidence.MEDIUM);  // customs + last mile
    }
}

// The ONE place that chooses. Every consumer asks this, never a switch.
@Component
public class EtaCalculator {
    private final List<EtaStrategy> strategies;

    public EtaCalculator(List<EtaStrategy> strategies) { this.strategies = strategies; }

    public Eta estimate(Shipment s) {
        return strategies.stream()
            .filter(st -> st.supports(s.mode(), s.serviceLevel()))
            .findFirst()
            .orElseThrow(() -> new IllegalStateException(
                "no ETA strategy for " + s.mode() + "/" + s.serviceLevel()))
            .estimate(s);
    }
}
```

**Now the tracking page, the notification text, the SLA monitor, and the customer API all call `etaCalculator.estimate(shipment)`.** Operations' rule change for express road freight is an edit to one class, and the four consumers cannot disagree because they no longer contain the rule.

**Two details that matter in production:**

- **Ambiguous `supports` is a bug waiting to happen.** If two strategies both claim the same combination, `findFirst` picks whichever Spring injected first. Validate at startup that every combination has exactly one strategy:

```java
@PostConstruct
void verifyCoverage() {
    for (FreightMode m : FreightMode.values()) {
        for (ServiceLevel l : ServiceLevel.values()) {
            long n = strategies.stream().filter(s -> s.supports(m, l)).count();
            if (n != 1) throw new IllegalStateException(m + "/" + l + " has " + n + " ETA strategies");
        }
    }
}
```

- **Strategies should be stateless.** They are Spring singletons shared by every thread (Chapter 3), so per-call data travels as method arguments, never as fields.

### 83.5.2 Strategy design choices

**Selection by key versus selection by predicate.** `supports(...)` is flexible and allows rules like "any ocean shipment". When the key is a single enum value, a `Map` is simpler and makes duplicates impossible:

```java
public CarrierRouting(List<RoutingStrategy> strategies) {
    this.byMode = strategies.stream()
        .collect(Collectors.toMap(RoutingStrategy::mode, s -> s,
            (a, b) -> { throw new IllegalStateException("duplicate for " + a.mode()); },
            () -> new EnumMap<>(FreightMode.class)));
}
```

**Selection from configuration or data.** The strategy used for a customer can be a column in the database or a feature flag rather than a code path. That is how an ETA model gets rolled out to 5 percent of shipments, compared against the rule-based estimate, and promoted without a deployment:

```java
public Eta estimate(Shipment s) {
    EtaStrategy chosen = flags.isEnabled("eta-ml-model", s.customerId())
        ? mlEta
        : ruleBasedFor(s);
    return chosen.estimate(s);
}
```

**Lambdas are strategies.** When a strategy is a single method with no dependencies, a functional interface is enough, and the JDK is full of them. `Comparator` is the canonical Strategy: `list.sort(byEta)` delegates the comparison algorithm to whatever comparator you pass.

```java
Comparator<Shipment> byEta      = Comparator.comparing(etaCalculator::estimate);
Comparator<Shipment> byPriority = Comparator.comparing(Shipment::serviceLevel).reversed();
dispatchQueue.sort(byPriority.thenComparing(byEta));
```

**Strategies compose.** A strategy that wraps another adds behaviour without either knowing. When the ML model is unavailable, fall back to the rule:

```java
class FallbackEta implements EtaStrategy {
    private final EtaStrategy primary, fallback;
    // ...
    public Eta estimate(Shipment s) {
        try { return primary.estimate(s); }
        catch (ModelUnavailableException e) { return fallback.estimate(s).withConfidence(Confidence.LOW); }
    }
}
```

That wrapper is the Decorator pattern, covered in Chapter 84, and the circuit breaker in Chapter 60 is the production-grade version of the same idea.

**When not to use Strategy.** Two branches that have not changed in three years are an `if`, and wrapping them in an interface, two classes, and a selector makes the code harder to read. **Strategy earns its place when the set of algorithms grows, or when the same choice is made in more than one place.** Section 83.1 had both: new modes and levels kept arriving, and the switch had four copies.

### 83.5.3 Strategy and its neighbours

Several patterns have the same shape, one interface and several implementations, and differ in who chooses and why.

| Pattern | Who chooses the implementation | When it changes | Example |
|---|---|---|---|
| **Strategy** | The client or a selector, per call or per configuration | Whenever the caller wants a different algorithm | ETA per mode and level |
| **State** | The object itself, as its internal state changes | On each state transition | A `Shipment` whose behaviour differs when `IN_TRANSIT` versus `DELIVERED` |
| **Template Method** | Fixed at compile time by subclassing | Never at runtime | A manifest report with an abstract `createExporter()` (Chapter 82) |
| **Sealed type plus switch** | The data's own type | Never; closed set | `ScanOutcome` interpreted by many callers (Chapter 80) |
| **Plain conditional** | Inline | When someone edits it | Two stable branches |

**Template Method versus Strategy is the most common confusion.** Both let a fixed procedure vary one step. Template Method does it with inheritance (the subclass overrides a hook), so the choice is fixed when you pick the class. Strategy does it with composition (the procedure holds a reference to an interface), so the choice can change per call and the step can be tested in isolation. **Prefer Strategy** for the reasons in Chapter 80's fragile base class discussion; Template Method remains common in frameworks, such as Spring's `AbstractRoutingDataSource`, where the framework owns the sequence.

### 83.5.4 Observer: announce, do not orchestrate

The classic structure: a subject keeps a list of observers and calls each one when something happens.

```java
// The textbook shape. Shown to explain it, not to copy it into a Spring app.
public interface DeliveryObserver {
    void onDelivered(ShipmentDelivered event);
}

public class DeliverySubject {
    private final List<DeliveryObserver> observers = new CopyOnWriteArrayList<>();

    public void subscribe(DeliveryObserver o)   { observers.add(o); }
    public void unsubscribe(DeliveryObserver o) { observers.remove(o); }

    protected void publish(ShipmentDelivered e) {
        for (DeliveryObserver o : observers) o.onDelivered(e);
    }
}
```

**Java shipped this as `java.util.Observable` in 1996 and deprecated it in Java 9.** The deprecation note gives the reasons: the event model is too limited (an `Object` argument and a "changed" flag), the order in which observers are notified is unspecified, and state changes do not correspond one to one with notifications. It was also a class rather than an interface, so a subject had to extend it and could extend nothing else. The note points to `java.beans` for a richer event model, the `java.util.concurrent` data structures for reliable messaging between threads, and `java.util.concurrent.Flow` for reactive streams.

**In a Spring Boot service, use the container's event mechanism.** The event is an immutable record named in the past tense, because it describes a fact:

```java
public record ShipmentDelivered(
        UUID shipmentId,
        TrackingCode trackingCode,
        long customerId,
        Instant deliveredAt,
        String signedBy) { }
```

```java
@Service
public class DeliveryService {
    private final ShipmentRepository repo;
    private final ApplicationEventPublisher events;

    public DeliveryService(ShipmentRepository repo, ApplicationEventPublisher events) {
        this.repo = repo;
        this.events = events;
    }

    @Transactional
    public void markDelivered(TrackingCode code, Instant at, String signer) {
        Shipment s = repo.findByTrackingCode(code).orElseThrow();
        s.markDelivered(at, signer);
        events.publishEvent(new ShipmentDelivered(
            s.id(), s.trackingCode(), s.customerId(), at, signer));
        // That is the whole method. It does not know email, SMS, billing,
        // webhooks, analytics, loyalty, or warehouses exist.
    }
}

@Component
class DeliveredEmailListener {
    @EventListener
    void on(ShipmentDelivered e) { email.sendDelivered(e.trackingCode(), e.customerId()); }
}
```

**The coupling is gone; the failure modes are not, yet.** This version still has every production problem in Section 83.1, because of how `@EventListener` behaves by default. That is the next section, and it is the most important part of this chapter.

### 83.5.5 The five ways an observer hurts its publisher

**1. Listeners run synchronously, on the publisher's thread.** A plain `@EventListener` is called inside `publishEvent`, before it returns, on the same thread and inside the same transaction. A 30-second webhook listener makes `markDelivered` take 30 seconds and hold its database connection for all of them. **Decoupling the code did not decouple the latency.** That is Section 83.1's pool exhaustion, reproduced exactly.

**2. Listener exceptions propagate to the publisher.** With Spring's default multicaster, an exception thrown by a listener is rethrown from `publishEvent`. Inside a `@Transactional` method, that rolls back the transaction. **A broken analytics listener un-delivers the shipment.** That is Section 83.1's 18,000 lost deliveries.

**3. Listeners can run before the commit, for a transaction that then fails.** The email listener runs inside the transaction, sends the email, and then a later listener throws, or the commit itself fails on a constraint. **The customer was told about something that never happened.**

**4. After-commit listeners are lost if the process dies.** Moving the listener to run after commit fixes failure 3, but the event now lives only in memory between the commit and the listener. A deployment, an out-of-memory kill, or a crash in that window loses it, and nothing will ever retry. Fine for a nice-to-have notification; not fine for an invoice.

**5. Ordering, cascades, and leaks.** Listener order is unspecified unless you add `@Order`, and code that silently depends on billing running before loyalty breaks when someone adds a listener. A listener that publishes another event can trigger cascades that are hard to trace. And in hand-written subject classes like the one in Section 83.5.4, a subscriber that never unsubscribes is held forever by the subject's list: the lapsed listener problem, a classic memory leak in long-lived processes.

**The fixes, each matched to its failure:**

```java
// Failures 1 and 3: run AFTER the commit, on a different thread.
@Component
class DeliveredNotificationListener {

    @Async("notificationExecutor")              // bounded pool, see below
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    void on(ShipmentDelivered e) {
        notifications.sendDelivered(e);         // only for deliveries that committed
    }
}

@Configuration
@EnableAsync
class AsyncConfig {
    @Bean
    Executor notificationExecutor() {
        ThreadPoolTaskExecutor ex = new ThreadPoolTaskExecutor();
        ex.setCorePoolSize(8);
        ex.setMaxPoolSize(16);
        ex.setQueueCapacity(5_000);             // BOUNDED: an unbounded queue just
        ex.setThreadNamePrefix("notify-");      // moves the outage into the heap
        ex.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy());
        ex.initialize();
        return ex;
    }
}
```

**Three `@TransactionalEventListener` details that cause real bugs:**

```
1. If publishEvent is called with NO active transaction, the listener is
   NOT invoked at all, silently, unless fallbackExecution = true.

2. In AFTER_COMMIT, the original transaction has committed but its resources
   may still be bound. A listener that writes to the database must use
   @Transactional(propagation = REQUIRES_NEW), or its writes may not commit.

3. An exception in an AFTER_COMMIT listener cannot roll back the publisher,
   which is the point, but it also will not be retried by anything. Log it,
   meter it, and decide whether that listener needs failure 4's fix.
```

**Failure 4 needs durability, which an in-process observer cannot provide.** For reactions that must not be lost, such as billing, customer webhooks, and anything another service consumes, write the event into an outbox table **in the same transaction** as the state change, and let a relay publish it to Kafka. The event then exists if and only if the delivery committed. This is the transactional outbox from Chapter 11 (Section 11.5.4) and Chapter 52 (Section 52.5.3).

```java
@Transactional
public void markDelivered(TrackingCode code, Instant at, String signer) {
    Shipment s = repo.findByTrackingCode(code).orElseThrow();
    s.markDelivered(at, signer);

    ShipmentDelivered event = new ShipmentDelivered(s.id(), s.trackingCode(),
                                                    s.customerId(), at, signer);
    outbox.append("shipment-events", s.id().toString(), event);   // same transaction
    events.publishEvent(event);                                    // in-process, best effort
}
```

| Failure | Cause | Fix |
|---|---|---|
| 1. Slow listener blocks publisher | Synchronous dispatch | `@Async` with a **bounded** executor, or move off-process |
| 2. Listener exception rolls back publisher | Exception propagates through `publishEvent` | `AFTER_COMMIT` phase; never call fallible I/O inside the transaction |
| 3. Reaction to an uncommitted change | Listener runs inside the transaction | `@TransactionalEventListener(phase = AFTER_COMMIT)` |
| 4. Event lost on crash | After-commit event exists only in memory | Transactional outbox plus relay to Kafka |
| 5. Ordering, cascades, leaks | Unspecified order; re-publishing; strong references | `@Order` only where truly needed; avoid chains; unsubscribe or let the container manage lifecycle |

### 83.5.6 Where each reaction belongs

**Not every reaction should be an observer.** The useful question is what the reaction must guarantee relative to the state change.

| Reaction | Must it be atomic with the delivery? | Can it be lost? | Where it belongs |
|---|---|---|---|
| Append tracking history, audit row | **Yes** | No | **Inside the transaction**, as plain code. Not an observer at all |
| Release warehouse slot (same database) | Yes, or the slot leaks | No | Inside the transaction, or the outbox |
| Email and SMS to the recipient | No | Rarely acceptable | `AFTER_COMMIT` + `@Async`, or the outbox if delivery is contractual |
| Billing | No, but it must happen exactly once | **No** | **Outbox to Kafka,** idempotent consumer (Chapter 20) |
| Customer webhook | No | No | **Outbox to Kafka,** then a webhook delivery service with retries and per-customer isolation |
| Analytics | No | Yes, within reason | Outbox or `AFTER_COMMIT` + `@Async`; never inside the transaction |
| Loyalty points | No | No | Outbox to Kafka, owned by the loyalty service |

**Customer webhooks deserve their own service.** Section 83.1's root cause was one customer's slow endpoint consuming a resource shared by everyone. A webhook delivery service consumes from Kafka, keeps a separate queue and concurrency limit per customer, applies timeouts and retries with backoff (Chapter 61), and opens a circuit per endpoint (Chapter 60). A slow customer then delays only their own webhooks. That is a bulkhead, and it is the same isolation argument as Chapter 62's per-client rate limits.

**The line between in-process Observer and distributed publish/subscribe** is exactly the line between failures 1 to 3 and failure 4. Inside one process, Observer decouples code. Across processes, Kafka and the patterns in Chapters 53, 55, and 56 decouple failure and time as well. **The design is the same idea at two scales: the publisher states a fact and does not know who reacts.**

### 83.5.7 The other behavioural patterns, briefly

The Gang of Four catalogue lists eleven behavioural patterns. Observer and Strategy are the two you will use weekly; these are the ones you will recognise in frameworks.

| Pattern | Intent | Where you have already met it |
|---|---|---|
| **Command** | Represent a request as an object, so it can be queued, logged, retried, or undone | A Kafka message carrying `BookShipment`; `Runnable` submitted to an executor |
| **State** | An object changes behaviour when its internal state changes | Chapter 80's shipment lifecycle, if each status were a class |
| **Template Method** | A fixed algorithm with overridable steps | Spring's `AbstractRoutingDataSource`; Chapter 82's `ManifestReport` |
| **Chain of Responsibility** | Pass a request along handlers until one handles it, or each adds behaviour | Servlet filters; Spring Security's filter chain; Spring MVC interceptors |
| **Iterator** | Traverse a collection without exposing its structure | `Iterator`, `Stream`, and every enhanced `for` loop |
| **Mediator** | Objects communicate through a central coordinator rather than directly | Chapter 3's `Dispatcher`; a saga orchestrator (Chapter 59) |
| **Visitor** | Add operations over a fixed type hierarchy without changing the types | Largely replaced in modern Java by sealed types and pattern matching (Chapter 80) |

## 83.6 Architecture Diagram

The delivery path after the redesign.

```mermaid
graph TB
    SC[Scan consumer] --> DS[DeliveryService.markDelivered]

    subgraph TX[One database transaction]
        DS --> SH[Shipment.markDelivered<br/>history + audit appended]
        DS --> OB[(outbox row:<br/>ShipmentDelivered)]
    end

    DS -.publishEvent.-> AC{AFTER_COMMIT}
    AC -->|@Async, bounded pool| NL[Email / SMS listener]

    OB --> RL[Outbox relay]
    RL --> K[(Kafka: shipment-events)]
    K --> BL[Billing<br/>idempotent consumer]
    K --> WH[Webhook delivery service<br/>per-customer queue,<br/>timeout, retry, circuit]
    K --> AN[Analytics]
    K --> LY[Loyalty]

    subgraph ST[Strategy: one home for ETA]
        EC[EtaCalculator] --> E1[RoadStandardEta]
        EC --> E2[RoadExpressEta]
        EC --> E3[AirEta]
        EC --> E4[OceanEta]
    end

    TP[Tracking page] --> EC
    NL --> EC
    SLA[SLA monitor] --> EC
    API[Customer API] --> EC
```

```
  delivery scan
       |
       v
  DeliveryService.markDelivered          <- knows NOTHING about reactions
       |
   +---+--------------- ONE TRANSACTION ---------------+
   |   shipment.markDelivered()   (history, audit)     |
   |   outbox.append(ShipmentDelivered)                |
   +---------------------------------------------------+
       |  commit
       |
       +--> AFTER_COMMIT, @Async, bounded pool
       |       email / SMS       (only for committed deliveries)
       |
       +--> outbox relay --> Kafka "shipment-events"
                                 |
               +-----------+-----+------+-----------+
               |           |            |           |
            billing     webhooks     analytics   loyalty
           (exactly   (own service:  (can lag,   (own
            once via   per-customer   never      service)
            dedupe)    queues, so     blocks
                       one slow       delivery)
                       customer hurts
                       only itself)

  STRATEGY: tracking page, notifications, SLA monitor, customer API
            ALL call EtaCalculator -> exactly one strategy per mode/level.
            A rule change is one class. Four consumers cannot disagree.
```

## 83.7 Request Flow

A delivery for the customer whose webhook endpoint is hanging, after the redesign.

```mermaid
sequenceDiagram
    participant K1 as Kafka (carrier-scans)
    participant DS as DeliveryService
    participant DB as PostgreSQL
    participant L as Email/SMS listener (async)
    participant R as Outbox relay
    participant K2 as Kafka (shipment-events)
    participant W as Webhook service
    participant C as Customer endpoint (hanging)
    participant B as Billing

    K1->>DS: delivery scan TP4K2M9X0Q7A
    DS->>DB: BEGIN; UPDATE shipment; INSERT history; INSERT outbox
    DS->>DB: COMMIT
    Note over DS,DB: connection released in about 8 ms
    DS-->>K1: ack, next scan
    DS-)L: ShipmentDelivered (after commit)
    L->>L: render and send email + SMS
    R->>DB: poll outbox
    R->>K2: publish ShipmentDelivered
    K2->>B: consume
    B->>B: dedupe on event id, create invoice once
    K2->>W: consume
    W->>C: POST webhook (timeout 5 s)
    C--xW: timeout
    W->>W: retry later with backoff;<br/>this customer's queue only
    Note over W,C: other customers' webhooks flow normally;<br/>scan processing never waited
```

1. **The transaction contains only what must be atomic:** the state change, its history, and the outbox row. It commits in milliseconds and releases its connection.
2. **The scan consumer moves on immediately,** so scan ingestion is independent of every downstream reaction.
3. **Email and SMS run after commit on a bounded pool,** so customers are only told about deliveries that are recorded.
4. **The outbox guarantees the event exists if and only if the delivery committed,** and the relay will publish it even if the service crashes straight after the commit.
5. **Billing deduplicates on the event id,** because the relay delivers at least once.
6. **The hanging customer endpoint affects only that customer's webhook queue.** The pool exhaustion and 2.4 million scan backlog in Section 83.1 cannot recur, because nothing on the scan path waits for a customer's server.

## 83.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| `EtaStrategy` | One ETA algorithm | Strategies holding per-call state in fields | Stateless; data passed as arguments |
| `EtaCalculator` | The single selector | Selection logic copied to callers again | Every consumer calls the calculator; no switches elsewhere |
| Coverage check | Exactly one strategy per combination | Gaps or ambiguous `supports` | Startup validation that fails fast |
| Domain event | Immutable fact, past tense | Mutable events changed by a listener | Records; ids and values, not entities |
| `ApplicationEventPublisher` | In-process announcement | Assumed to be asynchronous; it is not | Know the defaults; choose the phase deliberately |
| `@TransactionalEventListener` | React after commit | Silently skipped without a transaction; writes not committed | `fallbackExecution` where needed; `REQUIRES_NEW` for writes |
| `@Async` executor | Isolate listener latency | Unbounded queue turning an outage into heap exhaustion | Bounded queue and an explicit rejection policy |
| Transactional outbox | Durable, atomic event record | Dual write; events lost on crash | Same transaction as the state change; relay publishes |
| Idempotent consumer | Exactly-once effect | Duplicate invoices from redelivery | Dedupe on event id (Chapter 20) |
| Webhook delivery service | Isolated delivery to customers | One slow customer exhausting shared resources | Per-customer queues, timeouts, retries, circuit breakers |

## 83.9 Production Example

**Spring's application event mechanism** is the in-process Observer most Java teams already have. The Spring Framework reference documentation is explicit that listeners are invoked synchronously by default, that the publisher blocks until all listeners finish, and that a listener taking part in the publisher's transaction is the default behaviour; `@TransactionalEventListener` with `TransactionPhase.AFTER_COMMIT` exists precisely to bind reactions to a successful commit. Spring Modulith builds on the same mechanism with an event publication registry that persists events alongside the transaction and republishes incomplete ones, which is the outbox idea packaged for in-process listeners.

**`java.util.Observable` and its deprecation in Java 9** are the JDK's own record of the textbook Observer's weaknesses. The same release introduced `java.util.concurrent.Flow`, the Reactive Streams interfaces (`Publisher`, `Subscriber`, `Subscription`), which add what the textbook pattern lacks: an explicit protocol for errors and completion, and backpressure, where the subscriber requests how many items it can handle. A subscriber that cannot keep up therefore slows the publisher in a controlled way instead of being overwhelmed or blocking it unpredictably.

**RxJava was created at Netflix** to compose asynchronous, event-based programs using observable sequences, extending Observer with operators for filtering, combining, timeouts, and error handling. Netflix's engineering blog described using it to make the API layer's many concurrent backend calls composable, and the Reactive Streams specification that `Flow` adopted came out of the same community.

**Stripe's webhook documentation** describes the receiving side of Section 83.5.6. Stripe asks endpoints to return a 2xx response quickly and do any slow work asynchronously, retries failed deliveries with exponential backoff for up to three days in live mode, and warns that events can be delivered more than once and out of order, so handlers must be idempotent. It is the contract a well-behaved webhook sender offers, and the tracking platform's webhook delivery service should offer its own customers the same one.

**`Comparator` is the JDK's canonical Strategy,** and Spring Security's `AuthenticationManager` is a production-grade one: the default `ProviderManager` holds a list of `AuthenticationProvider` strategies, asks each whether it `supports` the presented authentication type, and delegates to the first that does. Adding a new authentication mechanism is a new provider, which is Section 83.5.1's `EtaCalculator` in a framework that most Spring services already run.

## 83.10 Advantages

- **The publisher of an event is independent of its reactions.** New reactions are new listeners or consumers; the delivery code is never reopened.
- **Each reaction fails independently** once it is after commit or out of process.
- **Reactions can be scaled, deployed, and owned separately** by the teams that care about them.
- **Algorithms live in one place.** Every consumer of an ETA gets the same answer.
- **Algorithms are swappable at runtime,** by configuration, data, or feature flag, without deployment.
- **Each strategy and each listener is small and testable in isolation.**
- **Durable events give an audit trail** of what happened and what was triggered.

## 83.11 Limitations

- **Control flow becomes implicit.** "What happens when a shipment is delivered" is no longer readable in one method; you must find every listener and consumer.
- **Asynchronous reactions are eventually consistent.** The invoice exists a moment after the delivery, not at the same instant (Chapter 18).
- **Defaults are dangerous.** In-process listeners are synchronous and transactional unless you change them, which surprises almost everyone once.
- **Durability costs infrastructure:** an outbox table, a relay, a broker, and idempotent consumers.
- **Debugging spans threads and services,** which needs correlation ids and tracing (Chapter 65).
- **Strategy selection can scatter again** if callers start choosing strategies themselves.
- **Both patterns add indirection** that is not worth it for two stable branches or one reaction.

## 83.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Strategy with one selector | One home per algorithm; runtime swapping | Interface, classes, and a selector | Copied switches that drift (1,400 tickets) |
| Plain conditional | Obvious, local | Copies drift; every new case edits it | Fine for two stable branches |
| Synchronous `@EventListener` | Simple; same transaction | Publisher inherits latency and failures | Direct calls with the same problems |
| `AFTER_COMMIT` + `@Async` | Reactions only for committed changes; latency isolated | Lost on crash; eventually consistent | Emails for rolled-back deliveries |
| Transactional outbox + Kafka | Durable, atomic with the change, cross-service | Relay, broker, duplicates to handle | Events lost between commit and publish |
| Per-customer webhook isolation | One customer cannot hurt others | Per-tenant queues and limits to operate | Shared pool exhaustion |
| Bounded async queue | Overload is visible and bounded | Rejections to handle | Outage moves into the heap |
| Strict listener ordering | Predictable sequence | Hidden coupling between listeners | Order-dependent bugs when listeners are added |

The trade at the centre: **Observer trades readable, synchronous control flow for independence between the event and its reactions.** The independence is only real once latency, failure, and durability are decoupled too; decoupling the code alone gives you the indirection without the protection.

## 83.13 Common Mistakes

- **Calling external systems inside the transaction** that records the state change.
- **Assuming `@EventListener` is asynchronous.** It runs on the publisher's thread, inside its transaction.
- **Letting a listener exception roll back the publisher's business operation.**
- **Sending notifications before commit,** telling customers about changes that roll back.
- **Using `AFTER_COMMIT` for reactions that must not be lost,** with no outbox.
- **Forgetting that `@TransactionalEventListener` does nothing without a transaction** unless `fallbackExecution` is set.
- **Writing to the database from an `AFTER_COMMIT` listener without `REQUIRES_NEW`.**
- **Unbounded `@Async` queues,** converting a slow dependency into an out-of-memory crash.
- **One shared pool for all customers' webhooks.**
- **Putting entities in events** instead of immutable ids and values.
- **Listeners that depend on each other's order** without saying so.
- **Strategies with mutable fields** on shared singleton beans.
- **Callers choosing strategies with their own switch,** recreating the duplication.
- **Strategy for two stable branches,** adding indirection and nothing else.

## 83.14 Interview Questions

1. Explain Strategy and Observer. How do you decide which one a problem needs?
2. How do Strategy, State, and Template Method differ?
3. Is a Spring `@EventListener` synchronous or asynchronous? What are the consequences?
4. A listener's exception rolls back the business transaction. How do you prevent it?
5. Why might a customer receive a "delivered" email for a delivery the system never recorded? How do you fix it?
6. What does `@TransactionalEventListener(phase = AFTER_COMMIT)` guarantee, and what does it not guarantee?
7. When do you need a transactional outbox instead of an in-process listener?
8. One customer's slow webhook endpoint takes down your scan processing. Walk through the cause and the redesign.
9. Why was `java.util.Observable` deprecated, and what replaced it?
10. How do you make sure every combination of inputs has exactly one strategy?
11. When is Strategy over-engineering?

## 83.15 Production Best Practices

- **Keep transactions to what must be atomic.** No network calls inside them.
- **Name events in the past tense and make them immutable records** carrying ids and values.
- **Choose each listener's phase deliberately;** default to `AFTER_COMMIT` for reactions with side effects.
- **Run slow listeners on a bounded executor** with an explicit rejection policy.
- **Use a transactional outbox for every reaction that must not be lost** or that another service consumes.
- **Make every consumer idempotent,** deduplicating on a stable event id.
- **Isolate per-tenant external calls** such as webhooks, with per-customer queues, timeouts, retries, and circuit breakers.
- **Meter every listener:** invocations, failures, latency, and queue depth.
- **Propagate correlation ids** through events so a reaction can be traced to its cause.
- **Give each algorithm family one selector,** and forbid switches on the same key elsewhere in review.
- **Validate strategy coverage at startup** and fail fast on gaps or duplicates.
- **Keep strategies stateless.**
- **Use feature flags to select strategies** when rolling out a new algorithm.
- **Reach for these patterns when variation or reactions multiply,** not before.

## 83.16 Summary

Strategy and Observer each remove one kind of knowledge from a class, and Section 83.1 shows the price of leaving it in. `markDelivered` knew every party that cared about a delivery, so one customer's slow webhook held database connections until the pool was exhausted and 2.4 million scans backed up, and a broken analytics SDK rolled back 18,000 deliveries after their emails had gone out. Meanwhile four copies of an ETA switch drifted apart and generated 1,400 support tickets. **Observer removes knowledge of who else cares. Strategy removes knowledge of how an answer is computed.**

**Strategy puts a family of interchangeable algorithms behind one interface and gives the choice of algorithm exactly one home.** The ETA strategies are stateless Spring beans, a single `EtaCalculator` selects among them, and every consumer asks the calculator, so a rule change is one class and the consumers cannot disagree. Selection can come from keys, predicates, configuration, data, or feature flags; a startup check guarantees exactly one strategy per combination; and strategies compose, which leads to Decorator in Chapter 84. Strategy differs from State in who chooses, and from Template Method in using composition rather than inheritance. For two stable branches, an `if` is better.

**Observer lets a subject announce a fact without knowing who reacts,** and in Spring that means an immutable past-tense event, `ApplicationEventPublisher`, and listeners. **The defaults are the trap:** listeners run synchronously on the publisher's thread, inside its transaction, and their exceptions propagate back. Decoupling the code without decoupling latency, failure, and timing reproduces every incident in Section 83.1. `AFTER_COMMIT` binds reactions to a successful commit, `@Async` with a bounded executor isolates their latency, and a transactional outbox makes the events that must not be lost durable and atomic with the state change, relayed to Kafka for idempotent consumers.

Finally, **not every reaction is an observer.** History and audit belong inside the transaction as plain code. Notifications can run after commit. Billing, webhooks, and anything another service consumes belong behind an outbox, and customer webhooks need their own service with per-customer isolation so that one slow endpoint can only hurt its own deliveries. In-process Observer and distributed publish/subscribe are the same idea at two scales, and the line between them is whether the reaction can afford to be lost.

## 83.17 Quick Revision Notes

- **Strategy removes HOW; Observer removes WHO ELSE.**
- **Strategy:** one interface, many stateless implementations, ONE selector. Exactly one runs per call.
- **Validate strategy coverage at startup:** exactly one per combination.
- **`Comparator` = Strategy. Spring Security's `ProviderManager` = Strategy with `supports`.**
- **Strategy vs State vs Template Method:** caller chooses / object's state chooses / subclass fixed at compile time.
- **Observer:** subject publishes a past-tense immutable event; all subscribers react.
- **`java.util.Observable` deprecated in Java 9.** `Flow` adds errors, completion, backpressure.
- **Spring `@EventListener` is SYNCHRONOUS, same thread, same transaction, exceptions propagate.**
- **Five failures:** latency inherited, exceptions roll back publisher, reaction before commit, loss on crash, ordering/cascades/leaks.
- **`@TransactionalEventListener(AFTER_COMMIT)`** for side effects; needs a transaction (or `fallbackExecution`); writes need `REQUIRES_NEW`.
- **`@Async` with a BOUNDED executor.**
- **Must not be lost -> transactional outbox -> Kafka -> idempotent consumers.**
- **No network calls inside the transaction.**
- **Customer webhooks: own service, per-customer queues, timeouts, retries, circuit breakers.**

## 83.18 Mini Quiz

1. After refactoring `markDelivered` to publish an event with seven `@EventListener` classes, the webhook outage from Section 83.1 still happens. Why?
2. Why did the analytics exception un-deliver 18,000 shipments, and what are the two changes that prevent it?
3. A team moves the email listener to `@TransactionalEventListener(phase = AFTER_COMMIT)` and later finds that some delivery emails are never sent. Give two possible causes.
4. Billing must create exactly one invoice per delivery. Which mechanism do you use, and why is an `AFTER_COMMIT` listener not enough?
5. Operations changes an ETA rule and the four consumers disagree. What does Strategy change, and what single additional discipline makes it hold?
6. When is State the right pattern rather than Strategy?
7. Why should a webhook delivery service use per-customer queues instead of one shared worker pool?

**Answers**

1. Because Spring's `@EventListener` is synchronous by default. `publishEvent` calls each listener on the publisher's own thread, inside the publisher's transaction, and does not return until every listener has finished. The webhook listener still blocks for 30 seconds while holding the transaction's database connection, so the pool still exhausts and scan processing still stops. The refactor removed the compile-time coupling between `DeliveryService` and the webhook client, which is valuable, but it left the runtime coupling of latency and failure untouched. Fixing it requires running the reaction after commit, on a separate bounded executor, or moving it out of process entirely through an outbox and a dedicated webhook service.

2. Because the analytics call ran inside the `@Transactional` method, so its exception propagated out of the method and triggered a rollback of everything the transaction had done, including the status change to `DELIVERED`. Meanwhile the email and SMS calls had already executed real side effects that a database rollback cannot undo. The first change is to stop doing fallible external I/O inside the transaction: analytics becomes an `AFTER_COMMIT` listener or, better, a consumer of the outbox stream, so its failure cannot affect the delivery. The second is to move every non-transactional side effect, such as email and SMS, to after the commit, so customers are only ever told about deliveries the database has recorded.

3. First, the event may have been published with no transaction active, for example from a code path that is not `@Transactional`; in that case a `@TransactionalEventListener` is not invoked at all unless `fallbackExecution = true`, and there is no error to tell you. Second, the process may have died between the commit and the listener running, during a deployment or an out-of-memory kill, and because the after-commit event exists only in memory, nothing will ever retry it. A third possibility is that the listener ran and threw, and since after-commit exceptions cannot roll back the publisher and nothing retries them, the failure was only logged. Metrics on listener invocations and failures make all three visible; an outbox fixes the second and third.

4. A transactional outbox with a relay to Kafka, and an idempotent billing consumer. Writing the event to the outbox table in the same transaction as the status change means the event exists if and only if the delivery committed, so it cannot be lost by a crash after commit and cannot be produced for a delivery that rolled back. The relay publishes at least once, so a crash during relaying can produce a duplicate; the billing consumer deduplicates on the event id, recording processed ids in the same transaction as the invoice, which turns at-least-once delivery into exactly-once effect. An `AFTER_COMMIT` listener lives only in memory, so a crash in the gap loses the invoice permanently, which is not acceptable for money.

5. Strategy moves each ETA algorithm into one class and the choice of algorithm into one selector, `EtaCalculator`, so a rule change is a single edit and every consumer that asks the calculator gets the same answer. The discipline that makes it hold is that no consumer is allowed to compute an ETA or choose a strategy itself: every call site goes through the calculator, and a switch on freight mode and service level outside it is rejected in review or by an architecture test. Without that rule, the next team under deadline pressure writes a local switch for an edge case, and the four-way drift starts again.

6. When the behaviour should change because of the object's own internal state, and the object itself performs the change as part of its transitions. A shipment that accepts scans while in transit but rejects them once delivered, or a webhook endpoint that behaves differently when healthy, degraded, or suspended, are State: the caller does not choose the behaviour, the object's lifecycle does. Strategy is right when the caller or configuration selects the algorithm from outside, independently of the object's state, such as choosing an ETA algorithm by freight mode. In practice, a small, stable lifecycle is often clearest as an enum of allowed transitions, as in Chapter 80, and full State classes earn their place when each state carries substantial distinct behaviour.

7. Because the failure in Section 83.1 was one customer's slow endpoint consuming a resource shared by every customer. With one shared pool, a customer whose endpoint hangs for 30 seconds occupies workers for 30 seconds per webhook, and with enough of their traffic every worker is waiting on them while everyone else's webhooks queue behind. Per-customer queues with per-customer concurrency limits form a bulkhead: the slow customer fills only their own queue and uses only their own share of workers, and retries with backoff and a per-endpoint circuit breaker stop hammering an endpoint that is down. Other customers' webhooks are delivered on time, and the slow customer's are delivered once their endpoint recovers.

## 83.19 Hands-on Exercise

**Part 1: reproduce the outage.** Build Section 83.1's `markDelivered` with seven direct calls inside one transaction and a Hikari pool of 10 connections. Make the webhook call sleep for 30 seconds for 15 percent of deliveries and drive 200 deliveries a minute. Measure the pool and the consumer lag.

**Part 2: decouple the code only.** Replace the direct calls with `ApplicationEventPublisher` and `@EventListener`. Re-run Part 1 and confirm nothing improved. Write down why.

**Part 3: decouple latency and failure.** Switch listeners to `@TransactionalEventListener(phase = AFTER_COMMIT)` with `@Async` on a bounded executor. Make the analytics listener throw and confirm deliveries still commit. Publish an event outside a transaction and observe the listener silently not run.

**Part 4: decouple durability.** Add an outbox table written in the same transaction, a relay that polls it and publishes to Kafka, and a billing consumer that deduplicates on event id. Kill the service immediately after commit and confirm the invoice is still created exactly once.

**Part 5: isolate a tenant.** Build a webhook delivery consumer with per-customer queues and concurrency limits, a 5 second timeout, retries with backoff, and a per-endpoint circuit breaker. Make one customer's endpoint hang and confirm other customers' webhook latency is unchanged.

**Part 6: Strategy.** Copy an ETA switch into four classes, change the rule in three, and write a test that catches the disagreement. Replace all four with `EtaCalculator` and stateless strategies, add the startup coverage check, and then add a new freight mode, counting how many existing files change.

**Part 7: roll out by flag.** Add an alternative ETA strategy selected by a feature flag for 10 percent of customers, record both estimates for the same shipments, and compare their accuracy against actual delivery times.

## 83.20 Further Reading

- *Design Patterns: Elements of Reusable Object-Oriented Software*, Gamma, Helm, Johnson, and Vlissides, for Observer, Strategy, State, Template Method, Command, Chain of Responsibility, Mediator, and Visitor.
- *Head First Design Patterns*, Freeman and Robson, second edition, for an accessible treatment of Strategy and Observer with worked examples.
- The Spring Framework reference documentation on application events, `@EventListener`, `@TransactionalEventListener`, and `@Async`.
- The Spring Modulith documentation on the event publication registry.
- The Java 9 deprecation note for `java.util.Observable`, and the Javadoc for `java.util.concurrent.Flow`.
- The Reactive Streams specification, and the RxJava project's documentation and Netflix's engineering posts introducing it.
- Stripe's webhook documentation, for delivery, retries, ordering, and idempotency from the receiver's side.
- Chris Richardson's microservices.io pages on the transactional outbox and domain events.
- Chapter 11 (Section 11.5.4) and Chapter 52 (Section 52.5.3) of this book for the transactional outbox, Chapter 20 for idempotent consumers, Chapters 53, 55, and 56 for Kafka, publish/subscribe, and event-driven architecture, Chapters 60 and 61 for circuit breakers and retries, Chapter 80 for sealed types and lifecycle state, and Chapter 84 for Decorator.

---

**Next chapter: Chapter 84, Structural Patterns: Decorator, Adapter, Facade, Proxy.** How objects are wrapped and combined: adding retries and metrics to a client without touching it, translating a vendor's API into your own vocabulary, giving a sprawling subsystem a simple front door, and why Spring's `@Transactional` silently does nothing when you call the method from inside the same class.
