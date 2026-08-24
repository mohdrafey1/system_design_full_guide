# Chapter 56: Event Driven Architecture

## 56.1 Problem Statement

The tracking platform commits to event-driven architecture. Not just messaging between two services, but events as the primary way services integrate. Eighteen months later, here is the honest assessment.

**Some things got dramatically better.** Adding a new capability, carbon-footprint reporting, took two weeks and required zero changes to any existing service. It subscribed to streams that already existed. Under the previous architecture that would have been a quarter of work touching six services.

**And some things got dramatically worse.**

**A customer books a shipment and the confirmation page shows nothing,** because the read model has not been updated yet. Support gets 200 tickets a week that are all "I booked it but it is not there", and the answer is always "wait four seconds".

**Nobody can answer "is the system working".** Every service is up, every queue is draining, and whether a shipment booked eight minutes ago has completed its full lifecycle is not visible anywhere.

**A change to how a shipment's status is calculated** requires coordinating a deployment across five teams, because the logic is spread across five consumers. The decoupling was in the code and not in the domain.

**Debugging a single customer's issue takes a day,** because the flow spans eleven services and the state that explains it is distributed across eleven databases.

**And a partial failure leaves the system in a state no one designed.** The shipment exists, the payment succeeded, the inventory reservation failed, and the customer sees a booking that will never complete. There is no transaction to roll back and nothing noticed.

The architecture was adopted for decoupling and delivered it. **The cost was that "the system" stopped being a thing anyone could see.**

## 56.2 Why This Problem Exists

**Events make the system's behaviour emergent rather than described.** No component contains the flow, so the flow exists only as the sum of independent reactions, and nothing can be read to understand it.

**Asynchrony makes eventual consistency the default,** and eventual consistency is a user experience problem before it is a technical one.

**Health becomes a property of flows, not of services,** and every monitoring tool is built to observe services.

**Decoupling code is not the same as decoupling concerns.** Splitting one calculation across five consumers means five deployments for one logical change, which is tighter coupling than a single service with five methods.

**And without transactions, partial failure produces states nobody enumerated,** because the set of possible intermediate states is the product of every step's outcomes.

## 56.3 Real World Analogy

A postal system, compared with a courier who waits.

**The courier model.** You hand over a document, they take it, wait while the recipient reads and responds, and bring the response back. You know exactly when it is done and what the answer was. It is slow, it does not scale, and if the recipient is out, you are stuck standing there.

**The postal model.** You post it and move on. Enormously more efficient, and everything else changes with it.

**You do not know when it arrives.** "Has it been processed?" is not a question you can answer, only estimate.

**Confirmation is a separate letter arriving later,** so the recipient's system must be designed around the fact that the sender has already gone.

**A letter that cannot be delivered goes somewhere.** A returns office, if one exists. If not, it disappears, and the sender never learns.

**Tracing a specific letter across five forwarding steps** requires every office to have recorded a reference number. Without that, "where did this go" is unanswerable.

**And the post office cannot tell you whether the country's mail is working.** Every sorting office is operating, every van is running, and whether letters posted this morning have arrived is a different question requiring different instrumentation.

## 56.4 Simple Explanation

**Event-driven architecture means services communicate primarily by publishing and reacting to events describing things that have happened, rather than by calling each other.**

```
REQUEST-DRIVEN                      EVENT-DRIVEN
booking service                     booking service
  -> calls payment    (waits)         -> publishes ShipmentBooked
  -> calls inventory  (waits)              |
  -> calls notify     (waits)         payment reacts
  -> returns                          inventory reacts
                                      notification reacts
Availability = product of all four.
Latency = sum of all four.           Booking returns immediately.
The flow is IN THE CODE.             The flow is EMERGENT.
```

**The three levels, which are frequently conflated:**

| Level | What it is | Coupling |
|---|---|---|
| **Event notification** | "Something happened, ask me if you care" | Loose, but callbacks reintroduce coupling |
| **Event-carried state transfer** | The event contains the data consumers need | Looser; consumers keep local copies |
| **Event sourcing** | Events are the source of truth (Chapter 58) | Different thing entirely |

**Most systems want the middle one.** It removes the callbacks that undermine level one, without the commitment of level three.

**What it genuinely buys:**

| Benefit | Mechanism |
|---|---|
| **Independent evolution** | Adding a consumer requires no producer change |
| **Availability decoupling** | The booking succeeds even if notification is down |
| **Latency decoupling** | The user waits for one write, not five services |
| **Load levelling** | A traffic spike becomes a queue, not a cascade |
| **Extensibility** | New capabilities built on existing streams |

**And what it costs, stated as plainly:**

```
Eventual consistency, everywhere, visible to users
Emergent behaviour that no code describes
Debugging that requires infrastructure you must build
Partial failures with no transaction to undo them
Operational complexity: brokers, DLQs, lag, replay
```

**The decision is not architectural taste. It is whether these specific benefits are worth these specific costs for this specific system,** and the answer differs across parts of one system.

## 56.5 Technical Deep Dive

### 56.5.1 Where events belong, and where they do not

The most useful thing in this chapter. **Event-driven is not a system-wide choice.**

```
USE EVENTS when:
  the reaction is genuinely optional to the originating operation
    -> "send a notification" does not need to block a booking
  many consumers care about one occurrence
  the consumer's availability should not affect the producer's
  the reaction is naturally asynchronous anyway
    -> emails, analytics, indexing, caching, audit

USE SYNCHRONOUS CALLS when:
  the caller needs the result to proceed
    -> "is this card valid" cannot be an event
  the operation must be atomic with the caller's work
  a user is waiting and consistency is visible
    -> "does this tracking code exist"
  the consequence of the reaction failing is the operation failing
```

**Section 56.1's confirmation page problem is a boundary drawn wrongly.** The read model the customer sees immediately after booking should be updated synchronously, in the same transaction as the booking. The eleven other reactions can be events.

```java
// The boundary that matters: what the user sees NOW is synchronous
// and transactional. Everything else is an event.
@Transactional
public BookingResult book(BookingRequest req) {
    Shipment s = shipmentRepository.save(Shipment.from(req));

    // Synchronous, same transaction: the user is about to look at this.
    bookingViewRepository.save(BookingView.from(s));

    // Asynchronous: outbox (Chapter 52), published after commit.
    // Notification, analytics, fraud, carbon reporting, eight others.
    outbox.publish(new ShipmentBooked(s));

    return BookingResult.of(s);       // the page renders correctly, immediately
}
```

**That one change removes 200 support tickets a week** and gives up nothing, because the read model was never a good candidate for eventual consistency in the first place.

**A useful heuristic:** if a user will observe the inconsistency within seconds of causing it, do it synchronously. If nobody will notice for minutes, an event is fine.

### 56.5.2 The consistency boundary

Chapter 52 established that atomicity across services requires either blocking or compensation. In an event-driven system this becomes a design question about where the boundaries fall.

```
One service, one database, one transaction:
  full ACID, no coordination, no partial states
  -> put things that MUST be consistent together in ONE service

Across services:
  eventual consistency, sagas, compensations, reconciliation
  -> only for things that can tolerate it
```

**Section 56.1's fifth failure is a boundary error.** Shipment, payment, and inventory were split into three services, and the business requires them to be consistent. Either they belong in one service, or the incomplete state must be a modelled, visible, recoverable condition rather than an accident.

```sql
-- If they must be separate, the incomplete state is part of the domain.
-- It gets a name, a timeout, an alert, and an owner.
CREATE TYPE booking_state AS ENUM (
    'BOOKED',                -- shipment exists, nothing else yet
    'PAYMENT_PENDING',
    'INVENTORY_PENDING',
    'COMPLETE',
    'STALLED',               -- exceeded its expected duration: ALERT
    'FAILED_COMPENSATED',
    'NEEDS_RECONCILIATION'   -- a human must resolve this
);
```

**A state machine over a distributed flow is what turns "a state nobody designed" into a state with an owner.** Every intermediate state needs a maximum expected duration, and anything exceeding it is an alert rather than a mystery.

### 56.5.3 Observing flows, not services

Section 56.1's second failure. Every service is green and nobody knows whether the system works.

**The instrumentation that answers it:**

```java
// Business-level flow tracking. This is a different concern from
// service health, and no service-level metric substitutes for it.
@Component
public class FlowTracker {

    // Started when the flow begins, completed when it genuinely ends.
    public void started(String flowType, String correlationId) {
        flowRepository.record(flowType, correlationId, Instant.now());
        metrics.counter("flow.started", "type", flowType).increment();
    }

    public void completed(String flowType, String correlationId) {
        Duration d = flowRepository.complete(flowType, correlationId);
        metrics.timer("flow.duration", "type", flowType).record(d);
        metrics.counter("flow.completed", "type", flowType).increment();
    }

    // The metric that actually answers "is the system working".
    @Scheduled(fixedDelay = 30_000)
    public void reportStalled() {
        for (FlowType t : FlowType.values()) {
            long stalled = flowRepository.countIncompleteOlderThan(t, t.expectedMax());
            metrics.gauge("flow.stalled", "type", t.name()).set(stalled);
        }
    }
}
```

**Three metric families, and most teams have only the first:**

| Family | Examples | Answers |
|---|---|---|
| **Service health** | CPU, memory, error rate, latency | "Is this service running?" |
| **Pipeline health** | Consumer lag, DLQ depth, retry rate | "Is the plumbing working?" |
| **Flow health** | Started vs completed, stalled count, end-to-end duration | **"Is the system doing its job?"** |

**The single most valuable alert in an event-driven system is "flows started but not completed within N minutes."** It catches every failure mode: a dead consumer, a poison message, a missing subscription, a logic bug that silently drops events. Nothing else catches all of those.

**Distributed tracing (Chapter 65) must span the asynchronous hops:**

```java
// Trace context propagated through the message, not just HTTP headers.
// Without this, the trace ends at the publish and a new one starts
// at the consume, and the connection is lost.
ProducerRecord<String, byte[]> record = new ProducerRecord<>(topic, key, payload);
W3CTraceContextPropagator.getInstance().inject(
    Context.current(), record.headers(),
    (headers, k, v) -> headers.add(k, v.getBytes(UTF_8)));
```

### 56.5.4 The failure modes that only appear at scale

**Event storms.** One event triggers reactions that publish more events, and the fan-out compounds.

```
1 ShipmentBooked
  -> 11 consumers
  -> 4 of them publish events
  -> each with 5 consumers
  -> 20 more events
  -> some of those publish...

One user action can generate hundreds of messages. At 5,000
bookings per second that is a load nobody modelled.
```

**Measure the amplification factor per flow.** Events published per user action is a number that should be known and bounded.

**Poison messages and their blast radius.** Chapters 53 and 54 covered per-consumer handling. At architecture scale the issue is that a single malformed event can stall a partition consumed by a service that eight downstream flows depend on.

**Replay hazards.** Reprocessing a stream to fix a bug re-triggers every downstream effect, including ones that are not idempotent, such as emails.

```java
// Replay-aware consumers. Without a flag like this, fixing an
// analytics bug by replaying sends every customer their delivery
// notification again.
if (envelope.isReplay()) {
    // Rebuild internal state; suppress external side effects.
    projectionUpdater.apply(envelope);
    return;
}
handleFully(envelope);
```

**Schema drift across many consumers,** which Chapter 55 covered and which compounds with the number of subscribers.

**And ordering assumptions across services.** Service A's events and service B's events have no defined order relative to each other, so a consumer of both cannot assume anything about their sequence.

### 56.5.5 Keeping it comprehensible

The practices that make the difference between a system that stays workable and Section 56.1.

**Bounded contexts define event ownership.** Each event has exactly one publishing service, and that service owns its schema. Events published by multiple services are a design smell that makes the contract unownable.

**Document flows, not just events.** Chapter 55's event catalogue lists events; a flow catalogue lists journeys.

```yaml
# flows/shipment-booking.yaml, kept with the code and reviewed.
flow: shipment-booking
trigger: POST /shipments
expected_duration_p99: 8s
alert_if_incomplete_after: 60s
steps:
  - service: booking       action: create shipment       sync: true
  - service: booking       action: update booking view   sync: true
  - event: shipment.booked
  - service: payment       reacts_with: payment.captured
  - service: inventory     reacts_with: inventory.reserved
  - service: notification  reacts_with: notification.sent  terminal: true
compensations:
  - if: payment.failed     run: cancel booking
  - if: inventory.failed   run: refund payment, cancel booking
```

**That file is executable documentation:** it drives the stalled-flow alert thresholds, it is reviewed when the flow changes, and it answers the question that took three engineers half a day.

**Prefer orchestration for complex flows** (Chapter 52). Choreography spreads the flow across every participant, which is exactly what makes Section 56.1's status-calculation change require five deployments.

```
CHOREOGRAPHY: each service reacts to events and publishes more.
  The flow exists nowhere. Changing it means changing several services.

ORCHESTRATION: one component drives the sequence.
  The flow is readable in one file. Changing it is one deployment.

For a two-step reaction, choreography. For a business process
with branches, compensations, and timeouts, orchestration.
```

**Make eventual consistency visible in the UI rather than hiding it.**

```
BAD:   a spinner that implies the operation is still in progress,
       then a page that says the booking does not exist.

GOOD:  "Booking confirmed. Payment processing." with the actual
       state shown, updated when it changes.
```

Users tolerate a system that tells them the truth about its state far better than one that appears to lie.

### 56.5.6 Choosing not to

The most under-discussed option. **Event-driven architecture has a substantial fixed cost**, and below a certain scale it is not repaid.

| Situation | Recommendation |
|---|---|
| One team, one service, one database | **Do not.** A transaction is better than a saga |
| A few services, mostly synchronous flows | Events only for genuinely asynchronous work |
| Many teams, many services, high fan-out | Events as the integration default |
| Extreme write volume, load levelling needed | Events for the write path |
| Strong consistency required across the domain | **Keep it in one service** |

**A modular monolith with in-process events is frequently the right answer,** and it is a genuine architecture rather than a compromise: the same event-oriented design, with a single transaction, a single deployment, and no broker.

```java
// Spring's in-process events, published after commit. All the
// decoupling of an event-driven design, none of the distributed cost.
// And extracting to a real broker later is a small change.
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
public void onShipmentBooked(ShipmentBooked event) {
    notificationService.send(event);
}
```

## 56.6 Architecture Diagram

```mermaid
graph TB
    U[User] -->|POST /shipments| B[Booking service]

    B -->|"SYNCHRONOUS, same transaction:<br/>what the user sees NOW"| DB[(Shipment + booking view)]
    B -->|outbox| T[(Event stream)]
    B -->|"returns immediately"| U

    T --> P[Payment]
    T --> I[Inventory]
    T --> N[Notification]
    T --> A[Analytics]
    T --> C[Carbon reporting<br/>added in 2 weeks,<br/>zero changes elsewhere]

    P -->|payment.captured| T
    I -->|inventory.reserved| T

    O[Orchestrator<br/>owns the FLOW:<br/>sequence, timeouts,<br/>compensations] -.-> T
    F[Flow tracker<br/>started vs completed<br/>STALLED COUNT = the<br/>alert that catches everything] -.-> O
```

```
  user -> booking service
              |
    +---------+--------------------------+
    | SYNCHRONOUS, one transaction:      |
    |   shipment row                     |  <- the user is about to
    |   booking VIEW row                 |     look at this. Never
    |   outbox row                       |     make it eventual.
    +---------+--------------------------+
              | returns immediately
              v
         EVENT STREAM
              |
   +----+-----+-----+-----+-----+
   |    |     |     |     |     |
 pay  inv  notify analytics carbon ...   <- optional reactions.
   |    |                                   Adding one costs nothing.
   +----+---> publish further events

  ORCHESTRATOR owns the flow: sequence, timeouts, compensations
      -> the flow is readable in ONE place, changeable in ONE deploy

  FLOW TRACKER: started vs completed, stalled count
      -> "is the system working" becomes answerable
      -> catches dead consumers, poison messages, missing
         subscriptions, and silent logic bugs, which no
         service-level metric does
```

## 56.7 Request Flow

```mermaid
sequenceDiagram
    participant U as User
    participant B as Booking
    participant DB as Database
    participant T as Stream
    participant O as Orchestrator
    participant P as Payment
    participant N as Notification

    U->>B: POST /shipments
    B->>DB: shipment + booking view + outbox (ONE transaction)
    DB-->>B: committed
    B-->>U: 201 with the booking (page renders correctly NOW)

    DB->>T: outbox relay publishes ShipmentBooked (corr=C1)
    T->>O: flow started, expected complete in 8 s
    O->>P: capture payment (corr=C1)
    P-->>O: payment.captured
    O->>N: send confirmation (corr=C1)
    N-->>O: notification.sent
    O->>O: flow COMPLETE (4.2 s)

    Note over O: If inventory had failed:
    Note over O: state = COMPENSATING -> refund -> cancel<br/>-> FAILED, and the user is told

    Note over O: If nothing responds within 60 s:
    Note over O: flow.stalled gauge increments -> ALERT<br/>This is the metric that catches everything.
```

1. **What the user will immediately see is written synchronously,** in the same transaction, which removes the entire class of "I booked it and it is not there".
2. **The event is published via the outbox,** so it cannot be lost or emitted for a rolled-back booking (Chapter 52).
3. **The orchestrator owns the sequence,** so the flow is readable and changeable in one place.
4. **Correlation flows through every hop,** making the journey traceable.
5. **A flow that does not complete within its expected duration raises an alert,** which is the observability that service-level metrics cannot provide.

## 56.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Sync/async boundary | What blocks the user | Everything async, so users see missing data | Sync for what the user observes immediately |
| Consistency boundary | Where ACID applies | Split across services that must agree | Keep must-be-consistent data in one service |
| Outbox | Atomic write plus publish | Publishing outside the transaction | Same transaction, always (Chapter 52) |
| Orchestrator | Owns complex flows | Choreography, so the flow exists nowhere | Orchestrate anything with branches or compensation |
| Flow state machine | Names intermediate states | Undesigned states from partial failure | Explicit enum, with timeouts per state |
| Flow tracker | Started vs completed | Only service metrics, so flow health is invisible | Alert on stalled flows |
| Correlation propagation | Makes journeys traceable | Lost at async boundaries | Inject into message headers |
| Event catalogue and flow catalogue | Documentation | Absent, so behaviour is archaeology | Generated, reviewed, kept with the code |
| Replay flag | Distinguishes reprocessing | Absent, so replay re-sends emails | Suppress external effects on replay |
| Amplification factor | Events per user action | Unmeasured, so storms surprise you | Measure and bound it |
| Dead letter handling | Unprocessable events | Absent per consumer, so flows stall silently | DLQ plus alerting for every consumer |

## 56.9 Production Example

**Netflix** is the most-cited event-driven architecture and their published material is unusually balanced: the extensibility benefit is real and substantial, and the investment required in tooling, tracing, and flow-level observability is proportionally large. Their point that operational maturity must precede architectural distribution is the lesson most adopters skip.

**Uber's move toward domain-oriented services** included a public reassessment of how finely to split, and they consolidated services that had been separated too aggressively. **Consolidation is a legitimate and underused response** to Section 56.1's coupling-through-events.

**Shopify's modular monolith** is the strongest published argument for Section 56.5.6. They deliberately kept a single deployable with strict internal module boundaries and in-process events, getting the design benefits with a transaction instead of a saga, at a scale where the industry expects distribution.

**LinkedIn and Confluent's material on event-driven systems** consistently identifies schema governance and flow observability as the differentiators between systems that stay maintainable and those that do not, which matches Section 56.1 exactly.

**And the pattern in every honest retrospective** is the same: the extensibility benefit is real and is usually understated, and the observability cost is real and is almost always understated.

## 56.10 Advantages

- **Independent evolution and deployment,** with new consumers costing nothing to existing services.
- **Availability decoupling:** the core operation succeeds even when reactions are down.
- **Latency decoupling:** the user waits for one write, not a chain of calls.
- **Load levelling,** turning a traffic spike into a queue rather than a cascade.
- **Extensibility,** where new capabilities are built on streams that already exist.
- **Natural audit trail,** since the event stream records what happened.
- **Team autonomy,** with teams shipping without cross-team release coordination.
- **Replay** enables recovery and rebuilding derived state.

## 56.11 Limitations

- **Eventual consistency is user-visible** and must be designed for in the product, not hidden.
- **Behaviour is emergent,** so no code describes what happens.
- **Debugging requires infrastructure** that synchronous systems get for free.
- **Partial failures produce undesigned states** without deliberate modelling.
- **Flow health is invisible to service-level monitoring.**
- **Event storms** can amplify one action into hundreds of messages.
- **Schema governance becomes essential** and is organisational work.
- **Substantial fixed operational cost,** which small systems never repay.
- **Choreography can couple teams more tightly than a shared service would.**

## 56.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Events as the default | Independent evolution, extensibility | Eventual consistency, emergent behaviour | Coupled availability and latency |
| Sync for user-visible state | Correct pages, no confusing states | The user waits for that write | Section 56.1's 200 tickets a week |
| Orchestration | The flow is readable and changeable in one place | A component that knows the participants | Flows spread across every service |
| Choreography | Maximum service autonomy | Untraceable flows; multi-team changes | A central coordinator |
| Rich events | No callbacks; consumers act alone | Larger payloads; possible stale data | Callback amplification |
| Flow observability | "Is the system working" is answerable | Instrumentation to build and maintain | Green services and unknown outcomes |
| Modular monolith | Design benefits with real transactions | One deployment; shared scaling | Distributed complexity for its own sake |
| More services | Team autonomy | More boundaries needing eventual consistency | Larger services, fewer coordination points |

The trade at the centre: **you buy independence with visibility, and visibility must be bought back with deliberate investment.** Systems that do the second part stay workable; systems that do only the first become Section 56.1.

## 56.13 Common Mistakes

- **Making user-visible state eventually consistent** when it did not need to be.
- **Splitting a consistency boundary across services,** creating sagas where a transaction would do.
- **Choreography for complex flows,** so one logical change needs five deployments.
- **Monitoring services rather than flows,** so nobody can tell whether the system works.
- **No stalled-flow alert,** which is the single metric that catches everything.
- **Not propagating trace context across async hops,** breaking every trace at the publish.
- **Undesigned intermediate states,** so partial failures produce unowned conditions.
- **Replaying without suppressing external effects,** re-sending emails during a fix.
- **Unmeasured amplification,** so one action generating hundreds of events is a surprise.
- **Adopting it too early,** paying a large fixed cost for benefits that need scale.
- **Hiding eventual consistency in the UI** instead of showing honest state.
- **Publishing internal entities as events,** creating distributed coupling with no compiler.

## 56.14 Interview Questions

1. What does event-driven architecture buy, and what does it cost?
2. How do you decide which interactions should be events and which synchronous?
3. A user books something and the confirmation page is empty. Diagnose and fix it.
4. Why does "every service is green" not mean the system is working?
5. What single metric best indicates the health of an event-driven system?
6. Compare orchestration and choreography at architecture scale.
7. What is an event storm and how would you detect one?
8. Why is replaying events dangerous, and how do you make it safe?
9. When would you recommend against event-driven architecture?
10. What is a modular monolith and when is it the better answer?
11. How do you handle a partial failure with no transaction to roll back?

## 56.15 Production Best Practices

- **Make user-visible state synchronous and transactional.** Everything else can be an event.
- **Keep data that must be consistent inside one service** with one transaction.
- **Use the outbox pattern** for every write-plus-publish.
- **Orchestrate flows with branches, timeouts, or compensations.** Choreograph only trivial reactions.
- **Model every intermediate state explicitly,** with a maximum duration and an owner.
- **Instrument flows, not just services,** and alert on flows started but not completed.
- **Propagate correlation and trace context through message headers** at every async hop.
- **Maintain a flow catalogue** alongside the event catalogue, and drive alert thresholds from it.
- **Measure the amplification factor** per user action and bound it.
- **Mark replays and suppress external side effects** during them.
- **Give every consumer a dead letter path with alerting.**
- **Show honest state in the UI** rather than implying synchronous completion.
- **Start with a modular monolith and in-process events,** extracting only when a boundary earns it.

## 56.16 Summary

Event-driven architecture means services integrate primarily by publishing and reacting to things that have happened, rather than by calling each other. The benefits are real and are frequently understated: adding a capability can cost nothing to existing services, a core operation succeeds even when its downstream reactions are unavailable, a traffic spike becomes a queue rather than a cascade, and teams ship without coordinating releases. Section 56.1's carbon-reporting feature taking two weeks with zero changes elsewhere is exactly what the architecture is for.

**The cost is that the system stops being a thing anyone can see.** No component contains the flow, so behaviour is emergent rather than described. Causality leaves no trace unless something explicitly propagates it. Partial failure produces states nobody enumerated, because the set of possible intermediate states is the product of every step's outcomes. And every monitoring tool you own observes services, while health in this architecture is a property of flows.

Two corrections do most of the work. The first is the **synchronous boundary**: whatever a user will observe within seconds of causing it should be written synchronously, in the same transaction, and only then should the eleven optional reactions become events. Section 56.1's 200 support tickets a week were the result of making a read model eventually consistent when nothing required it to be, and moving that one write into the transaction removes the entire category at no cost.

The second is **flow-level observability**. The single most valuable alert in an event-driven system is "flows started but not completed within N minutes", because it is the only signal that catches a dead consumer, a poison message, a missing subscription, and a logic bug that silently drops events. Service-level metrics catch none of them, which is why every service can be green while the system is not working.

Beyond those, the practices are about keeping the emergent behaviour describable: orchestrate anything with branches or compensations so the flow lives in one readable place, model intermediate states explicitly so a partial failure has a name and an owner, maintain a flow catalogue that drives your alert thresholds, and propagate correlation through every asynchronous hop so an investigation is a query.

And finally, the option that gets skipped. **Event-driven architecture has a large fixed cost, and a great deal of its benefit is available without distribution.** A modular monolith with strict internal boundaries and in-process events published after commit gives you the same design discipline with a real transaction, one deployment, and no broker, and extracting a module later is a small change. Shopify runs that architecture at a scale where the industry assumes distribution is mandatory. Choosing it is not a compromise, and choosing distribution before the organisation needs it buys Section 56.1's costs without its benefits.

## 56.17 Quick Revision Notes

- **Events = services react to what happened, rather than calling each other.**
- **Three levels:** notification (thin), **event-carried state transfer** (usually right), event sourcing (Chapter 58, different thing).
- **Buys:** independent evolution, availability and latency decoupling, load levelling, extensibility.
- **Costs:** eventual consistency (user-visible), emergent behaviour, hard debugging, undesigned partial states.
- **THE key boundary: synchronous for what the user sees immediately, events for everything else.**
- **Keep must-be-consistent data in ONE service with ONE transaction.**
- **Outbox pattern** for every write-plus-publish.
- **Orchestrate complex flows; choreograph only trivial reactions.** Choreography spreads one change across five deploys.
- **Model intermediate states explicitly,** each with a timeout and an owner.
- **THE metric: flows started but not completed within N minutes.** Catches everything service metrics miss.
- **Three metric families:** service health, pipeline health (lag, DLQ), **flow health**. Most teams have only the first.
- **Propagate trace context through message headers,** or every trace breaks at the publish.
- **Mark replays; suppress external side effects** during them.
- **Measure amplification:** events per user action.
- **A modular monolith with in-process events is often the right answer.**

## 56.18 Mini Quiz

1. How do you decide whether an interaction should be an event or a synchronous call?
2. Why is the confirmation page empty, and what is the fix?
3. Why does every service being healthy not mean the system is working?
4. What is the single most valuable alert, and why does it catch so much?
5. Why does choreography make some changes require five deployments?
6. Why is replaying a stream dangerous?
7. When should you not adopt event-driven architecture?

**Answers**

1. Ask whether the caller needs the result in order to proceed, and whether a user will observe the difference within seconds. If the operation cannot complete correctly without the other party's answer, such as validating a payment card, it must be synchronous, because an event provides no result. If a user will look at the outcome immediately, such as a booking they just made appearing in their list, the state they will observe must be written synchronously and transactionally even if everything else is asynchronous. Events are right when the reaction is genuinely optional to the originating operation, when several parties care about the same occurrence, and when the reaction is naturally asynchronous anyway, which covers notifications, analytics, indexing, and audit.

2. Because the read model backing the page is updated by a consumer reacting to an event, so there is a window between the booking committing and the view being written, and the user's redirect lands inside that window. The fix is to move the view update into the same transaction as the booking itself, since it is the one piece of derived state the user is guaranteed to look at immediately. That costs one extra insert in a transaction that was already open and removes the entire class of complaint, while leaving the eleven genuinely optional reactions as events. The general principle is that eventual consistency is fine wherever nobody is watching, and the confirmation page is the one place someone definitely is.

3. Because service health measures whether each component is running, and the system's job is completing end-to-end flows that span many components. A shipment booking that reaches the payment step and stops because a subscription was never created, or because a message is stuck in a dead letter queue, involves no unhealthy service: every process is up, every endpoint responds, and every queue that is being consumed is draining. The failure is that a flow started and never finished, which is a property of the journey rather than of any participant. Detecting it requires recording when flows start and complete and alerting on the gap, which is instrumentation that has to be built deliberately because no infrastructure provides it.

4. Flows started but not completed within their expected duration. It is valuable because it is defined in terms of the outcome the business cares about rather than any mechanism, so it fires regardless of the cause. A consumer that crashed, a subscription that was never created after a deployment, a poison message blocking a partition, a schema change that made consumers silently skip records, a logic bug that drops events on an unexpected branch, and a downstream dependency timing out all produce the same observable symptom: work that began and did not finish. Every other metric is specific to one mechanism, so a system can be comprehensively instrumented and still miss whichever failure mode nobody anticipated.

5. Because in choreography the flow is not written down anywhere; it exists only as the sum of independent reactions distributed across the participating services. Changing how a shipment's status is calculated means changing whichever services contribute to that calculation, and if the logic was spread across five consumers then five teams must coordinate a release. The decoupling achieved was at the level of code dependencies rather than at the level of concerns, which is the worse of the two to decouple. Orchestration puts the sequence, the branching, and the compensations in one component, so the same logical change is one file and one deployment, at the cost of that component knowing who the participants are.

6. Because replaying re-triggers every downstream effect of the original events, and not all of those effects are idempotent or reversible. Reprocessing a day of events to fix an analytics projection will also re-run the notification consumer, sending every customer their delivery confirmation a second time, and will re-run anything else that reacts to those events. It also delivers a day's worth of traffic to every downstream system at maximum speed, which can overwhelm systems sized for real-time load and turn a recovery into a second outage. The mitigations are to mark replayed events explicitly so consumers can rebuild internal state while suppressing external side effects, and to rate-limit consumption during replay.

7. When the fixed cost exceeds the benefit, which is most commonly with one team, a small number of services, and a domain requiring strong consistency. The infrastructure alone is substantial: brokers, schema governance, dead letter handling, flow observability, tracing across asynchronous hops, and replay tooling. Against that, a single service with a single database gives full ACID transactions, a call stack that shows causality, a compiler that enforces contracts, and debugging that works with a stack trace. A modular monolith with strict internal boundaries and in-process events published after commit captures most of the design benefit at almost none of the operational cost, and it leaves extraction as a straightforward later change once a specific boundary has demonstrably earned it.

## 56.19 Hands-on Exercise

**Part 1: reproduce the empty page.** Build a booking flow where the read model is updated by an event consumer. Measure how often a redirect lands before the update. Move the view write into the transaction and confirm it drops to zero.

**Part 2: hide a failure.** Build a five-step flow and disable one consumer. Confirm every service health check passes and no alert fires. Add flow tracking with a stalled gauge and confirm the failure is detected within a minute.

**Part 3: break a trace.** Trace a request through two synchronous hops and one asynchronous hop with no context propagation. Observe the trace ending at the publish. Inject context into message headers and confirm the trace spans the whole flow.

**Part 4: measure amplification.** Instrument every publish with the originating correlation identifier and count events per user action for your most complex flow. Compare with what you expected.

**Part 5: replay badly.** Reprocess a day of events with a notification consumer active. Count the duplicate emails. Add a replay flag that suppresses external effects and repeat.

**Part 6: create an undesigned state.** Fail step three of a four-step flow with no compensation. Find the resulting record and try to determine, from the data alone, what happened. Add an explicit state machine with timeouts and repeat.

**Part 7: change a flow both ways.** Implement one flow with choreography and one with orchestration. Then change the sequence in each and count the files, services, and deployments involved.

**Part 8: try the monolith.** Reimplement one bounded context as a module with in-process transactional events. Compare code volume, debugging difficulty, and consistency guarantees with the distributed version.

## 56.20 Further Reading

- Martin Fowler's *What do you mean by "Event-Driven"?* and his *Event-Driven Architecture* material, for the three levels in Section 56.4.
- *Building Event-Driven Microservices*, Adam Bellemare, particularly on data contracts and event-carried state transfer.
- *Designing Data-Intensive Applications*, Martin Kleppmann, chapters 11 and 12.
- Shopify's engineering posts on the modular monolith, for Section 56.5.6's argument in practice.
- Uber's writing on domain-oriented microservice architecture, including where they consolidated.
- *Team Topologies*, Skelton and Pais, on why service boundaries are organisational as much as technical.
- Chapter 52 of this book for sagas and the outbox, Chapter 55 for pub/sub mechanics and governance, Chapter 57 for CQRS, Chapter 58 for event sourcing, and Chapter 65 for tracing across asynchronous hops.

---

**Next chapter: Chapter 57, CQRS.** Separating the model you write through from the models you read from: why one schema serving both is a compromise, what the split actually costs, and why CQRS is far more often misapplied than it is needed.
