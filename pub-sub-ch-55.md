# Chapter 55: Pub/Sub

## 55.1 Problem Statement

The tracking platform adopts publish-subscribe properly. The shipment service publishes `ShipmentDelivered` and stops knowing who consumes it. Six services subscribe. Everyone agrees this is better than the HTTP calls it replaced.

Nine months later, nobody can answer basic questions about it.

**"What happens when a shipment is delivered?"** takes three engineers half a day to reconstruct, by searching for subscribers across fourteen repositories. There are eleven consumers now, not six, and two of them publish further events that trigger four more.

**A field is removed from the event payload** because the publishing team believed nobody used it. Two consumers break in production. There was no way to know, because the publisher genuinely has no list of subscribers.

**A customer reports not receiving a delivery notification,** and answering why requires tracing a chain across five services with no shared correlation identifier. It takes two days.

**A loop is discovered:** service A publishes an event that service B consumes and republishes in a modified form, which A also consumes. It had been running for four months, generating a slow trickle of duplicate work that looked like normal load.

**And a "small" schema change** adds a required field. Old consumers cannot deserialise the new messages and start failing. The rollout has to be reversed, which is difficult because events are already in flight.

Nothing here is a broker problem. **Pub/sub removed the coupling and removed the visibility with it,** and the visibility was doing useful work.

## 55.2 Why This Problem Exists

**The publisher not knowing its subscribers is the point and the problem.** It is what allows a consumer to be added without touching the producer, and it is what makes "who depends on this" unanswerable from the code.

**There is no compiler for event flows.** A removed field in a shared library breaks the build; a removed field in an event payload breaks production.

**Causality is invisible.** A synchronous call stack shows what led to what. An event chain shows nothing unless something explicitly propagates context.

**Every subscriber is a potential publisher,** so the graph can contain cycles that no single team can see.

**And the message format is a contract without a contract mechanism** unless one is deliberately added.

## 55.3 Real World Analogy

A noticeboard in a large building, versus sending memos.

**Memos are direct.** You write to specific people, you know who received it, and adding a recipient means changing the memo. That is the HTTP call this replaced.

**The noticeboard is decoupled.** You pin a notice describing what happened; anyone interested reads it. Adding a reader requires nothing from you, which is exactly the benefit.

**And you no longer know who reads it.** Change the format, drop a section, and you have no idea who is affected until someone complains.

**Nobody can describe what happens after a notice goes up.** Several departments act on it, and two of them pin further notices in response, which other departments act on. The full consequence of one notice is spread across the building and written down nowhere.

**Tracing a specific outcome backwards is hard.** A customer received the wrong letter; which notice caused it? You would need every reader to have recorded which notice they were acting on, and none of them do unless someone insisted.

**And two departments can end up in a loop,** each pinning a notice in response to the other's, quietly generating work forever.

**The fix is not to abandon the noticeboard.** It is a register of who reads what, a fixed format for notices, and a reference number carried through every resulting action.

## 55.4 Simple Explanation

**Publish-subscribe is a pattern where senders emit messages without knowing the receivers, and receivers register interest without knowing the senders.**

```
POINT TO POINT                      PUBLISH / SUBSCRIBE
service A -> service B              service A -> TOPIC -> B
service A -> service C                             |---> C
service A -> service D                             |---> D

A knows B, C, D.                    A knows the topic.
Adding E means changing A.          Adding E means E subscribing.
```

**The two delivery models, which people conflate:**

| Model | Each message goes to | Implemented by |
|---|---|---|
| **Fan-out (pub/sub)** | Every subscriber | Kafka consumer groups, RabbitMQ fanout exchange, SNS |
| **Competing consumers (work queue)** | Exactly one worker | Kafka partitions within a group, RabbitMQ queue, SQS |

**Both are usually needed together:**

```
topic: shipment.delivered
   |
   +--> notification service   (a group of 5 workers: competing among themselves)
   +--> analytics service      (a group of 3 workers: competing among themselves)
   +--> fraud service          (a group of 2 workers)

Fan-out ACROSS services. Competing consumers WITHIN each service.
Chapter 53's consumer groups do exactly this.
```

**The three message kinds, and the distinction that matters most:**

| Kind | Says | Coupling |
|---|---|---|
| **Event** | "This happened" | Loosest. The publisher does not care what follows |
| **Command** | "Do this" | Tight. The sender expects a specific action |
| **Document** | "Here is some data" | Middle |

**Publishing a command through a pub/sub topic is a common mistake.** `SendNotificationCommand` on a topic couples the publisher to the existence of a notification service while pretending not to. **`ShipmentDelivered` is an event; what follows is the subscriber's business.** The test: if you renamed the subscriber's service, would the message name still make sense?

## 55.5 Technical Deep Dive

### 55.5.1 Event design: the contract nobody writes

Section 55.1's broken consumers are a schema problem. The message is an API and should be treated as one.

```json
{
  "eventId":     "01J2K8...",           // unique; consumers dedupe on this
  "eventType":   "shipment.delivered",
  "eventVersion": 2,                     // explicit, always
  "occurredAt":  "2026-08-12T09:14:02Z", // when it HAPPENED, not when published
  "correlationId": "01J2K7...",          // the originating request
  "causationId":   "01J2K8...",          // the event that caused THIS one
  "producer":    "shipment-service@3.4.1",
  "data": {
    "shipmentId":  "9f31",
    "trackingCode":"TRK9F31",
    "customerId":  88,
    "deliveredAt": "2026-08-12T09:13:58Z",
    "signedBy":    "A. REYES"
  }
}
```

**Five of those fields exist for the problems in Section 55.1:**

`eventId` lets consumers deduplicate, since delivery is at-least-once (Chapters 53 and 54).

`correlationId` and `causationId` make Section 55.1's two-day trace a query. Correlation is the original request; causation is the immediate parent. Together they reconstruct the whole tree.

`eventVersion` makes compatibility explicit rather than implicit.

`occurredAt` distinct from publication time matters because they differ under retry and backlog, and consumers almost always want the former.

**The two rules of event content:**

**Include what a consumer needs to act without calling you back.** An event carrying only `{"shipmentId": "9f31"}` forces every subscriber to make a synchronous call to the publisher, which reintroduces the coupling you were removing and creates a load amplification: one event, eleven callbacks.

**Do not include what changes independently.** Embedding a customer's full address means the event carries a value that may already be stale, and consumers may treat it as current. Include it only if the point is the value at that moment (Chapter 37's point-in-time snapshot).

### 55.5.2 Schema evolution

Section 55.1's rollback. **Producers and consumers deploy independently, so both old and new versions exist simultaneously, in both directions.**

```
BACKWARD COMPATIBLE   new consumer can read old messages
FORWARD COMPATIBLE    old consumer can read new messages     <- the one people miss
FULL                  both

You need FULL, because during a rollout:
  new producers emit new messages -> old consumers must cope  (forward)
  old producers emit old messages -> new consumers must cope  (backward)
```

**The rules that give full compatibility:**

| Safe | Unsafe |
|---|---|
| Add an optional field with a default | Add a required field |
| Remove an optional field | Remove a required field |
| Add a new event type | Change a field's type |
| Widen a value range | Rename a field |
| | Change a field's meaning |

**Changing meaning while keeping the name and type is the worst of these,** because nothing detects it. `weight` in grams becoming `weight` in kilograms passes every schema check and corrupts every consumer.

**A schema registry enforces this mechanically:**

```java
// Avro with a registry. Compatibility is checked at REGISTRATION,
// so an incompatible change fails the build rather than production.
@AvroGenerated
public class ShipmentDelivered {
    private String shipmentId;
    private long   customerId;
    private Instant deliveredAt;

    @Nullable @AvroDefault("null")
    private String signedBy;      // added in v2: optional with a default
}
```

```
# Registry configuration: reject incompatible schemas at registration.
compatibility.level = FULL_TRANSITIVE
```

**Breaking changes require a new event type, not a new version of the old one:**

```
shipment.delivered.v1     <- keep publishing while consumers migrate
shipment.delivered.v2     <- new shape

1. Publish both.
2. Migrate consumers one at a time.
3. Verify v1 has no consumers (see 55.5.3).
4. Stop publishing v1.
```

### 55.5.3 Making the invisible visible

Section 55.1's central problem, and the fixes are all deliberate additions.

**A consumer registry.** Since the broker cannot tell you who cares, maintain a declaration:

```yaml
# events/shipment.delivered.yaml, in the publishing repo, reviewed on change.
event: shipment.delivered
owner: shipment-team
schema: schemas/shipment-delivered-v2.avsc
consumers:
  - service: notification-service
    team: comms
    purpose: send the delivery confirmation email
    fields_used: [shipmentId, customerId, deliveredAt]
  - service: analytics-ingest
    team: data
    purpose: warehouse fact table
    fields_used: [shipmentId, deliveredAt, signedBy]
  - service: fraud-detection
    team: risk
    fields_used: [shipmentId, customerId, deliveredAt]
```

**`fields_used` is the part that pays for itself.** Section 55.1's removed field would have been caught in review.

**Derive it from reality where possible,** because a hand-maintained list drifts:

```bash
# Kafka: who is actually consuming this topic right now?
kafka-consumer-groups.sh --bootstrap-server broker:9092 --list
kafka-consumer-groups.sh --bootstrap-server broker:9092 \
  --describe --group notification-service
```

**Correlation propagation** turns Section 55.1's two-day trace into a query:

```java
// Every consumer that publishes must carry correlation forward and
// set causation to the event it is reacting to. Without this, the
// event graph is unreconstructable.
@KafkaListener(topics = "shipment.delivered")
public void onDelivered(EventEnvelope<ShipmentDelivered> in) {
    MDC.put("correlationId", in.correlationId());   // logs are now joinable

    NotificationSent out = buildNotification(in.data());
    publisher.publish(EventEnvelope.builder()
        .eventId(Ulid.next())
        .correlationId(in.correlationId())     // SAME as the origin
        .causationId(in.eventId())             // THIS event caused it
        .data(out).build());
}
```

**Cycle detection.** Section 55.1's loop ran for four months. The causation chain makes it detectable:

```java
// A depth limit is crude and it works. An event whose causation chain
// exceeds a sane depth is almost certainly in a loop.
if (envelope.causationDepth() > 20) {
    metrics.counter("event.cycle.suspected", "type", envelope.eventType()).increment();
    deadLetter.send(envelope);
    return;
}
```

**And an event catalogue,** generated from schemas and the registry, published as documentation. The question "what happens when a shipment is delivered" should be answerable from a page, not from a repository search.

### 55.5.4 Delivery semantics and ordering

Both inherited from Chapters 53 and 54, and worth restating because pub/sub multiplies their consequences.

```
At-least-once is the practical default.
  -> every consumer must be idempotent
  -> with 11 consumers, ANY of them may see a duplicate

Ordering:
  Kafka: guaranteed within a partition, so key by entity
  RabbitMQ: not guaranteed with multiple consumers on a queue
  SNS/SQS standard: NOT ordered. FIFO queues are, at lower throughput
```

**Out-of-order events are the failure people underestimate.** A consumer receiving `ShipmentDelivered` before `ShipmentDispatched` must not corrupt its state.

```java
// Version-guarded state updates. The event carries the aggregate's
// version, and an older version is ignored rather than applied.
// This makes consumers robust to reordering without needing ordering.
int updated = jdbc.update("""
    UPDATE shipment_view
    SET status = ?, version = ?
    WHERE shipment_id = ? AND version < ?
    """, e.status(), e.version(), e.shipmentId(), e.version());

if (updated == 0) {
    // An older or duplicate event. Not an error.
    metrics.counter("event.stale_ignored").increment();
}
```

**That pattern, a monotonic version on the aggregate checked in the update, handles duplicates and reordering with one mechanism** and is worth applying by default in event consumers.

### 55.5.5 The failure modes of the pattern itself

**Fan-out amplification.** One event, eleven consumers, each making three database queries is 33 queries per event. At 400,000 events per second that is a load nobody designed for.

**Retry storms.** A shared downstream dependency fails, so all eleven consumers retry simultaneously against it (Chapter 61).

**The thundering herd on replay.** Resetting offsets to reprocess a day of events sends a day of traffic to every downstream system at maximum speed.

```java
// Rate-limit consumers during replay. Reprocessing at full speed
// is how a recovery becomes a second outage.
if (replayMode.isActive()) {
    rateLimiter.acquire();     // Chapter 62
}
```

**Poison messages** blocking a partition (Chapter 53) or looping (Chapter 54).

**And the coupling that comes back through the payload.** If consumers depend on internal fields of the publisher's domain model, changing that model breaks them, so you have distributed coupling with none of the compiler's help. **Publish a deliberately designed event contract, not a serialised entity.**

```java
// WRONG: the internal entity leaks its every field into the contract.
publisher.publish("shipment.delivered", shipmentEntity);

// RIGHT: an explicitly designed contract, changed deliberately.
publisher.publish("shipment.delivered", ShipmentDeliveredEvent.from(shipmentEntity));
```

### 55.5.6 Choosing the transport

| | Kafka | RabbitMQ | SNS + SQS | Redis Pub/Sub |
|---|---|---|---|---|
| Fan-out | Consumer groups | Fanout exchange | Native | Native |
| Retained / replayable | **Yes** | No | SQS retains until consumed | **No: fire and forget** |
| Ordering | Per partition | Weak | FIFO queues only | None |
| Throughput | **Very high** | Moderate | High | Very high |
| Per-message retry | No | **Yes** | Yes, with a DLQ | No |
| Operational cost | High | Moderate | **Managed** | Trivial |

**Redis pub/sub deserves a specific warning.** It has no persistence and no delivery guarantee: a subscriber that is disconnected when a message is published never receives it, and there is no record it existed. **It is suitable for cache invalidation broadcasts (Chapter 34) and live updates where loss is acceptable, and for nothing else.** Redis Streams is the durable option within Redis.

## 55.6 Architecture Diagram

```mermaid
graph TB
    P[Shipment service] -->|"publish<br/>shipment.delivered<br/>+ correlationId<br/>+ causationId"| T[(Topic)]

    T --> G1[Notification service<br/>group: 5 workers]
    T --> G2[Analytics ingest<br/>group: 3 workers]
    T --> G3[Fraud detection<br/>group: 2 workers]
    T --> G4[... 8 more ...]

    G1 -->|publishes| T2[(notification.sent)]
    T2 -.->|"and something consumes THAT"| G5[Audit]

    SR[Schema registry<br/>FULL_TRANSITIVE<br/>-> incompatible changes<br/>fail at BUILD time] -.-> P
    CR[Consumer registry<br/>who consumes, which fields<br/>-> answers 'who breaks<br/>if I change this'] -.-> T
    CD[Causation chain<br/>-> reconstructs the graph<br/>-> detects cycles] -.-> T2
```

```
  publisher (knows NOTHING about consumers)
      |
   TOPIC: shipment.delivered
      |
   +--+-----+--------+--------+----- ... 11 consumers
   |        |        |        |
 notif   analytics fraud    audit      <- FAN-OUT across services
 (5      (3        (2                     COMPETING within each group
 workers) workers)  workers)
   |
   +-> publishes notification.sent -> more consumers -> ...

  The decoupling is the BENEFIT and the HAZARD.
  What restores visibility, deliberately added:
    schema registry       -> breaking changes fail at build time
    consumer registry     -> "who uses this field?" is answerable
    correlationId         -> join logs across the whole chain
    causationId           -> reconstruct the tree; detect cycles
    event catalogue       -> "what happens when X?" is a page
```

## 55.7 Request Flow

```mermaid
sequenceDiagram
    participant S as Shipment svc
    participant T as Topic
    participant N as Notification svc
    participant A as Analytics
    participant T2 as notification.sent

    S->>S: shipment delivered (request corr=C1)
    S->>T: publish evt=E1, corr=C1, causation=null
    Note over S,T: publisher does not know who subscribes

    T->>N: deliver E1
    T->>A: deliver E1
    Note over N,A: fan-out: BOTH receive it

    N->>N: dedupe on eventId E1
    N->>N: UPDATE ... WHERE version < E1.version
    Note over N: version guard handles duplicates<br/>AND out-of-order delivery
    N->>N: send email
    N->>T2: publish evt=E2, corr=C1, causation=E1
    Note over T2: correlation CARRIES FORWARD, causation<br/>points to the parent -> the tree is reconstructable

    A->>A: dedupe, then write the fact row

    Note over T,N: If E1 is redelivered
    T->>N: deliver E1 again
    N->>N: eventId seen -> skip. No second email.
```

1. **The publisher emits and forgets,** which is the decoupling.
2. **Every consumer receives a copy,** and within each service the group competes.
3. **Deduplication is by `eventId`,** because delivery is at-least-once.
4. **The version guard makes the update safe** against both duplicates and reordering.
5. **Correlation carries through unchanged; causation points to the immediate parent,** which is what makes the graph reconstructable and cycles detectable.

## 55.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Topic | Named channel | Too coarse or too fine | One topic per event type or aggregate |
| Event contract | The published shape | A serialised internal entity | An explicitly designed DTO |
| Schema registry | Enforces compatibility | Absent, so breaking changes reach production | `FULL_TRANSITIVE` compatibility |
| `eventId` | Enables deduplication | Absent, so duplicates cause duplicate effects | Unique per event; consumers dedupe |
| `correlationId` | Joins a whole flow | Not propagated, so tracing is impossible | Carry unchanged through every hop |
| `causationId` | Parent link | Absent, so the graph is unreconstructable | Set to the triggering event's id |
| Consumer registry | Who depends on what | Not maintained, so changes break unknown consumers | Declared, reviewed, with `fields_used` |
| Version guard | Handles reorder and duplicates | Absent, so stale events overwrite newer state | `WHERE version < ?` on every update |
| Dead letter path | Unprocessable messages | Absent, so a poison message blocks or loops | Per-consumer DLQ with alerting |
| Cycle detection | Stops feedback loops | Absent, so a loop runs for months | Causation depth limit |
| Replay throttle | Protects downstream on reprocess | Absent, so replay is a second outage | Rate limit during replay |

## 55.9 Production Example

**LinkedIn and Uber both publish material on event catalogues and schema governance,** and the recurring conclusion is Section 55.1's: the technical part of pub/sub is straightforward and the governance is what determines whether the system remains comprehensible after a year. Uber's schema service rejects incompatible changes at registration, so a breaking change fails in CI rather than in production.

**Confluent's Schema Registry** is the standard implementation of Section 55.5.2, and its most valuable feature is that compatibility is checked when a schema is registered, which puts the failure at build time where it is cheap.

**AWS EventBridge** made the consumer-registry problem a product feature: rules are declared centrally, so the set of consumers for an event is queryable infrastructure rather than tribal knowledge. That is Section 55.5.3 solved by construction.

**Segment's published work on their event pipeline** is candid about fan-out amplification and about how quickly an event-driven system becomes untraceable without correlation identifiers designed in from the start.

**And the negative example is common enough to name.** Many organisations adopt pub/sub for decoupling, achieve it, and then find they have built a system where no individual can describe an end-to-end flow. The decoupling was real; so was the loss.

## 55.10 Advantages

- **Publishers and subscribers evolve independently,** which is the core benefit.
- **Adding a consumer requires no change to the producer.**
- **Temporal decoupling:** a consumer can be down and catch up later (with a retained transport).
- **Natural fan-out** to many interested parties with one publish.
- **Load isolation:** a slow consumer affects only itself, given the right transport.
- **New capabilities can be built on existing streams** without touching the source system.
- **The event stream is a record** of what happened, if retained (Chapter 58).

## 55.11 Limitations

- **The publisher cannot know its consumers,** so change impact is unknowable without deliberate registries.
- **Causality is invisible** unless correlation and causation are propagated.
- **Schema changes break consumers at runtime,** not at build time, without a registry.
- **Cycles are possible and hard to see.**
- **Fan-out amplifies load** on shared downstream dependencies.
- **Ordering is weak or absent,** depending on transport.
- **At-least-once delivery** means every consumer needs idempotency.
- **Debugging requires infrastructure** that a synchronous call stack provides for free.
- **Eventual consistency becomes pervasive** and must be handled in the UI and the domain.

## 55.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Pub/sub over direct calls | Independent evolution; easy fan-out | Lost visibility; eventual consistency | Coupling, and producer changes per consumer |
| Rich event payloads | Consumers act without callbacks | Larger messages; possible stale embedded data | Callback amplification and reintroduced coupling |
| Thin events (id only) | Small, always current when fetched | N callbacks per event; coupling returns | Larger payloads and embedded staleness |
| Schema registry | Breaking changes fail at build time | Tooling and process | Runtime breakage discovered by consumers |
| Consumer registry | Change impact is knowable | Manual maintenance and drift | Section 55.1's broken consumers |
| Correlation and causation | Tracing and cycle detection | Every hop must propagate them | Two-day investigations |
| Retained transport | Replay and catch-up | Storage; higher operational cost | No recovery from consumer bugs |
| Ordering guarantees | Simpler consumer logic | Partitioning constraints; less parallelism | Version guards in every consumer |

The trade at the centre: **you exchange visibility for independence.** The exchange is usually worth it, and the visibility has to be deliberately rebuilt, because nothing in the pattern provides it and its absence is not obvious until the system is large.

## 55.13 Common Mistakes

- **Publishing internal entities** rather than designed event contracts.
- **Publishing commands as events,** which couples while pretending not to.
- **No schema registry,** so breaking changes are found by consumers in production.
- **Only checking backward compatibility,** forgetting old consumers must read new messages.
- **Changing a field's meaning** while keeping its name and type, which nothing detects.
- **Thin events that force callbacks,** reintroducing coupling and amplifying load.
- **No consumer registry,** so "who breaks if I change this" is unanswerable.
- **Not propagating correlation and causation,** making tracing impossible.
- **Assuming ordering** that the transport does not provide.
- **Consumers that are not idempotent,** despite at-least-once delivery.
- **No cycle detection,** so a feedback loop can run for months.
- **Replaying at full speed,** turning a recovery into an outage.
- **Redis pub/sub for anything that matters,** since it has no delivery guarantee at all.

## 55.14 Interview Questions

1. What does pub/sub decouple, and what does that cost?
2. Distinguish fan-out from competing consumers. Where is each used?
3. What is the difference between an event and a command, and why does publishing commands cause problems?
4. Explain backward and forward compatibility. Why do you need both?
5. Which schema changes are safe and which are not?
6. How would you answer "who breaks if I remove this field"?
7. What are correlation and causation identifiers, and what does each enable?
8. How do you make a consumer robust to duplicate and out-of-order events?
9. How could a feedback loop arise, and how would you detect one?
10. What is fan-out amplification and how do you manage it?
11. When is Redis pub/sub acceptable?

## 55.15 Production Best Practices

- **Publish designed event contracts,** never serialised internal entities.
- **Use a schema registry with `FULL_TRANSITIVE` compatibility,** so breaking changes fail in CI.
- **Include `eventId`, `correlationId`, `causationId`, `eventVersion`, and `occurredAt`** on every event.
- **Propagate correlation unchanged and set causation to the triggering event** in every consumer that publishes.
- **Maintain a consumer registry including which fields each consumer uses,** and review changes against it.
- **Publish an event catalogue** so end-to-end flows are documented rather than reconstructed.
- **Make every consumer idempotent,** deduplicating on `eventId`.
- **Use version-guarded updates** so duplicates and reordering are handled by one mechanism.
- **Give every consumer a dead letter path** with alerting.
- **Detect cycles** with a causation depth limit.
- **Throttle consumers during replay.**
- **Name events in the past tense after what happened,** not after what should follow.
- **Version by adding new event types** for breaking changes, and migrate consumers before retiring the old one.

## 55.16 Summary

Publish-subscribe lets a sender emit a message without knowing who receives it, and lets receivers register interest without knowing who sends. That decoupling is genuinely valuable: consumers can be added, removed, and changed without touching the producer, a consumer can be down and catch up later, and entirely new capabilities can be built on an existing stream without the source system being involved.

**The cost is visibility, and it is a larger cost than it first appears.** A synchronous call graph is discoverable: the compiler enforces the contract, the call stack shows causality, and "who calls this" is a search away. Pub/sub removes all three at once. A publisher genuinely cannot enumerate its consumers, an event chain leaves no trace of what caused what, and the message format is a contract that nothing checks until a consumer fails to deserialise in production.

Section 55.1's five failures are each an instance of that. The broken consumers came from having no schema registry and no record of which fields anyone used. The two-day trace came from no correlation identifier. The four-month feedback loop came from no causation chain and no cycle detection. And "what happens when a shipment is delivered" being unanswerable came from the absence of any catalogue, because the information simply does not exist anywhere in the code.

**Every one of those is fixed by something you have to add deliberately.** A schema registry with full compatibility checking moves breaking changes from production to CI. A consumer registry recording which fields each subscriber reads makes change impact knowable. Correlation and causation identifiers, propagated by every consumer that publishes, turn an investigation into a query and make cycles detectable with a depth limit. And an event catalogue makes the flow a document rather than an archaeology exercise.

Two design habits matter beyond the tooling. **Publish designed contracts, not serialised entities**, because a serialised entity leaks every internal field into a contract you did not intend to make and cannot change. And **publish events, not commands**: `ShipmentDelivered` says what happened and leaves the response to subscribers, whereas `SendNotificationCommand` on a topic couples the publisher to the existence of a notification service while wearing the costume of decoupling.

Finally, because delivery is at-least-once and ordering is weak or absent depending on transport, **every consumer needs to be idempotent and tolerant of reordering.** One mechanism handles both: deduplicate on the event identifier, and guard state updates with a monotonic version so a stale event affects zero rows rather than overwriting newer state. Applying that by default costs almost nothing and removes an entire category of subtle, intermittent bugs.

## 55.17 Quick Revision Notes

- **Pub/sub decouples publisher from subscriber.** The benefit and the hazard are the same thing.
- **Fan-out across services; competing consumers within a service.** Both are needed.
- **Publish EVENTS (past tense, what happened), not COMMANDS.**
- **Publish designed contracts, never serialised internal entities.**
- **Every event carries:** `eventId`, `eventType`, `eventVersion`, `occurredAt`, `correlationId`, `causationId`.
- **`correlationId` propagates unchanged; `causationId` points to the parent.** Together they reconstruct the graph.
- **Schema registry with `FULL_TRANSITIVE`.** You need forward compatibility too: old consumers must read new messages.
- **Safe:** add or remove optional fields, add event types. **Unsafe:** required fields, type changes, renames, and **meaning changes** (the worst, since nothing detects it).
- **Consumer registry with `fields_used`** answers "who breaks if I change this".
- **At-least-once: dedupe on `eventId`.**
- **Version-guarded updates (`WHERE version < ?`)** handle duplicates AND reordering with one mechanism.
- **Cycle detection via causation depth.**
- **Throttle during replay,** or recovery becomes a second outage.
- **Redis pub/sub has NO delivery guarantee.** Use Streams if it matters.

## 55.18 Mini Quiz

1. What does pub/sub give up, and why is that not obvious at first?
2. Why is publishing a command through a topic a mistake?
3. Why is forward compatibility the one people forget, and why does it matter?
4. Which schema change is most dangerous, and why?
5. What do correlation and causation identifiers each enable?
6. How do you make a consumer safe against both duplicates and reordering?
7. When is Redis pub/sub acceptable?

**Answers**

1. It gives up the ability to know who depends on what. In a synchronous system the dependency is written down in code: the caller names the callee, the compiler enforces the contract, a call stack shows what caused what, and finding every caller is a search. Pub/sub removes all of that simultaneously, and the loss is not obvious because for the first several months the number of consumers is small enough that people remember them. The problem emerges when the count grows and the original engineers have moved on, at which point the publisher has no list, the schema has no enforcement, and reconstructing an end-to-end flow means searching every repository. The remedies are all deliberate additions rather than properties of the pattern.

2. Because a command names an action the sender wants performed, which means the sender is depending on a specific consumer existing and behaving in a specific way, while the topic makes that dependency invisible and unenforced. You end up with the coupling of a direct call and none of its guarantees: no response, no error, no compiler check, and no record of the dependency. An event names something that has already happened and leaves the response entirely to whoever cares, so the publisher genuinely has no expectation to be violated. A useful test is whether renaming or deleting the subscribing service would make the message name wrong; if it would, you have published a command.

3. Because the intuitive direction is a new consumer reading old data, which is backward compatibility, and people check that one naturally. Forward compatibility is old consumers reading new messages, and it matters because producers and consumers deploy independently, so during any rollout there is a period where a new producer is emitting the new format while consumers running the old code are still reading. If the new format adds a required field or changes a type, those old consumers fail immediately and in production. Since rollouts also get rolled back, you can have new messages already in flight when the producer reverts, so full compatibility in both directions is the only safe requirement.

4. Changing the meaning of a field while keeping its name and type. Every automated check passes: the schema is unchanged, serialisation succeeds, and no consumer errors. But every consumer now interprets the value incorrectly, so a weight expressed in grams that becomes kilograms silently makes all downstream calculations wrong by a factor of a thousand, and the corruption spreads into derived data, reports, and decisions before anyone notices. Adding a required field breaks loudly and is therefore found quickly; a meaning change breaks quietly and may not be discovered for months. The rule is to introduce a new field with a new name rather than repurposing an existing one, even when the type is identical.

5. Correlation identifies the originating request and is propagated unchanged through every event and every service in the resulting chain, so putting it in a logging context makes all logs from one user action joinable across every service that participated. Causation identifies the immediate parent event that triggered this one, so following causation links reconstructs the tree of what caused what, which is what turns "why did this customer get this email" from a multi-day investigation into a query. Causation also makes cycles detectable, because an event whose causation chain has grown unreasonably deep is almost certainly part of a feedback loop, and a simple depth limit catches loops that would otherwise run undetected for months.

6. With two mechanisms that combine into one habit. Deduplicate on the event identifier by recording processed identifiers and skipping any that have already been seen, which handles at-least-once redelivery. Then guard every state update with a monotonic version carried on the event, writing with a condition that the stored version is lower than the incoming one, so an event that arrives out of order affects zero rows rather than overwriting newer state with older values. The second mechanism actually subsumes much of the first for state updates, since a duplicate carries the same version and therefore fails the strict inequality. Treating zero affected rows as a normal, counted outcome rather than an error is the piece people miss.

7. When losing messages is genuinely acceptable and there is another mechanism providing the real guarantee. Redis pub/sub is fire and forget: it delivers only to subscribers connected at the moment of publication, retains nothing, and offers no acknowledgement, so a subscriber that is restarting, briefly disconnected, or paused simply never receives the message and there is no record it existed. That is fine for broadcasting cache invalidations, where a short time-to-live is the actual guarantee and the broadcast is only an optimisation, and for live UI updates where the client refetches state on reconnect. It is not acceptable for anything where a missed message causes incorrect state, and Redis Streams is the durable alternative within the same system.

## 55.19 Hands-on Exercise

**Part 1: break a consumer.** Publish an event consumed by three services, then remove a field one of them uses. Observe the production failure. Add a schema registry with full compatibility and confirm the change now fails at registration.

**Part 2: trace a flow.** Build a chain of five services reacting to one another's events, with no correlation identifier. Time how long it takes a colleague to explain what happens after the first event. Add correlation and causation, then repeat the exercise.

**Part 3: build a loop.** Have service A publish an event that B transforms and republishes, which A consumes. Observe the runaway. Add causation depth detection and confirm it is caught.

**Part 4: reorder events.** Deliver `Delivered` before `Dispatched` to a consumer with a naive update. Observe the corrupted state. Add a version guard and confirm the stale event is ignored.

**Part 5: duplicate events.** Redeliver the same event and count duplicate side effects, such as emails sent. Add deduplication on event identifier and confirm the count is one.

**Part 6: amplify load.** Publish thin events carrying only an identifier, with eleven consumers each calling back to the publisher. Measure the publisher's load per event. Enrich the events and compare.

**Part 7: replay badly.** Reset offsets and reprocess a day of events at full speed while measuring downstream latency. Add rate limiting during replay and repeat.

**Part 8: lose messages with Redis.** Publish through Redis pub/sub while restarting a subscriber. Count how many it never receives. Switch to Redis Streams with consumer groups and confirm none are lost.

## 55.20 Further Reading

- *Enterprise Integration Patterns*, Hohpe and Woolf. The vocabulary for this entire chapter.
- *Designing Data-Intensive Applications*, Martin Kleppmann, chapter 11 on stream processing.
- Confluent's Schema Registry documentation, particularly the compatibility types.
- Martin Fowler's *What do you mean by "Event-Driven"?*, on the distinction between event notification, state transfer, and sourcing.
- AWS EventBridge's documentation, as an example of consumer rules as queryable infrastructure.
- Chapter 53 of this book for Kafka, Chapter 54 for RabbitMQ, Chapter 56 for event-driven architecture as a whole, Chapter 58 for event sourcing, Chapter 65 for distributed tracing, and Chapter 20 for idempotency.

---

**Next chapter: Chapter 56, Event Driven Architecture.** Taking the pattern from a messaging choice to an architectural one: what changes when events become the primary integration mechanism, which parts of a system genuinely benefit, and the failure modes that only appear when the whole organisation is built this way.
