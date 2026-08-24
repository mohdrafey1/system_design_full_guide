# Chapter 52: Distributed Transactions

## 52.1 Problem Statement

The tracking platform splits into services. Shipments live in one database, billing in another, and inventory in a third. A single business operation, "book a shipment", now touches all three.

The code looks reasonable:

```java
public void bookShipment(BookingRequest req) {
    shipmentService.create(req);        // database A
    billingService.charge(req);         // database B, via HTTP
    inventoryService.reserve(req);      // database C, via HTTP
}
```

**Within a month there are four distinct kinds of broken data.**

**Shipments with no charge.** `create` succeeded, `charge` threw, and nothing undid the shipment. Free deliveries, roughly 200 per week.

**Charges with no shipment.** The reverse: `charge` succeeded, then `create` failed on a retry path. Customers billed for nothing.

**Charges that happened twice.** `charge` timed out, the caller retried, and the first call had actually succeeded. The customer sees two identical charges 40 milliseconds apart.

**Inventory reserved for shipments that do not exist,** slowly consuming capacity until a manual cleanup script runs.

Someone proposes wrapping all three in `@Transactional`. It does not help, because a Spring transaction covers one datasource, and two of the three calls are HTTP.

Someone proposes two-phase commit via XA. It is tried in staging, and during a test where the coordinator was killed between prepare and commit, **all three databases held locks on the affected rows and would not release them.** The system was unavailable for the rows involved until an operator manually resolved the in-doubt transactions.

**There is no way to make three independent systems commit atomically without something blocking.** That is not an implementation gap, it is a result.

## 52.2 Why This Problem Exists

**ACID from Chapter 16 is a single-database guarantee.** Atomicity is implemented by a write-ahead log and a lock manager belonging to one system, and neither extends across a network to a system that has its own.

**A network call has three outcomes, not two.** Success, failure, and unknown. The third is the problem: a timeout tells you nothing about whether the work happened, and no amount of waiting resolves it.

**Any protocol that guarantees atomicity must have a moment where a participant has promised to commit and cannot proceed alone.** That participant must wait for the coordinator. If the coordinator dies at that moment, the participant is stuck holding locks.

**This is provable, not accidental.** Consensus is impossible in an asynchronous network where a participant can fail, so any atomic commit protocol either blocks or can violate atomicity.

**And services were split apart specifically for independence,** so reintroducing a protocol that couples their availability undoes the reason for splitting them.

## 52.3 Real World Analogy

Three people signing a contract, in three cities, with no way to be certain a message arrived.

**Everyone wants the same outcome:** all three sign, or none do. Two signatures and one refusal is the worst case, because two people are now bound to something that does not exist.

**The standard procedure.** A coordinator asks each person: "are you prepared to sign?" Each replies yes or no, and a yes is binding: **having said yes, you may not change your mind, and you must keep the pen ready.** Once all three say yes, the coordinator tells everyone to sign.

**The window that cannot be closed.** You have said yes. You are holding the pen. The coordinator goes silent. You cannot sign, because maybe someone else said no. You cannot walk away, because maybe everyone said yes and the coordinator's instruction is delayed. **You must wait, and while you wait you cannot do anything else with that pen.** That is a held lock, and it is unavoidable.

**The alternative most businesses actually use.** Everyone signs their own part immediately, and if a later part fails, a correction is issued: a credit note, a cancellation, a refund. There is a period where the books are inconsistent, and it is visible, and everything keeps moving.

**The choice is not between consistency and inconsistency.** It is between a brief blocking window with atomicity, and a brief visible inconsistency with availability.

## 52.4 Simple Explanation

**A distributed transaction is one logical operation spanning systems that do not share a transaction manager, and there is no way to make it atomic without giving something up.**

```
SINGLE DATABASE                      ACROSS SERVICES
BEGIN                                 create shipment   (system A)
  INSERT shipment                     charge card       (system B)
  INSERT charge                       reserve stock     (system C)
  UPDATE inventory
COMMIT                                No shared log.
                                      No shared lock manager.
One log, one lock manager,            No way to roll back A after
one atomic decision.                  C fails, except by doing
                                      something that undoes it.
```

**The three families of answer:**

| Approach | Guarantee | Cost |
|---|---|---|
| **Two-phase commit (2PC)** | True atomicity | Blocks if the coordinator dies; locks held across the network |
| **Saga** | Eventual consistency | Intermediate states are visible; compensations must be written |
| **Avoid it** | Full ACID, locally | Requires designing so the operation fits one boundary |

**And the fourth option, which is the one to reach for first:**

```
Ask: does this REALLY need to be atomic?

"Shipment and charge must both exist"
   -> a shipment that exists briefly without a charge is fine,
      if the charge follows within seconds and failure is
      detectable and correctable.

Most "we need a distributed transaction" requirements are
"we need the end state to be correct", which is a much
weaker and much cheaper requirement.
```

**The one concept that removes most of the pain:**

```
EXACTLY ONCE DELIVERY does not exist. It cannot.

What exists:
  at-least-once delivery + idempotent processing
  = effectively-once processing

Chapter 20's idempotency key is the mechanism, and it turns
Section 52.1's duplicate charge into a non-problem.
```

## 52.5 Technical Deep Dive

### 52.5.1 Two-phase commit, and exactly where it blocks

```
PHASE 1: PREPARE
  coordinator -> all participants: "can you commit?"
  each participant:
      does the work, writes it durably, ACQUIRES LOCKS,
      writes a prepare record to its own log,
      replies YES (binding) or NO
      -> after replying YES it CANNOT decide alone, ever

PHASE 2: COMMIT or ABORT
  if all YES -> coordinator writes COMMIT to its log, tells everyone
  if any NO  -> coordinator tells everyone to abort
  participants act and release locks
```

**The failure that matters:**

```
Participant has replied YES. Coordinator dies.

Participant's options:
  commit  -> unsafe; another participant may have said NO
  abort   -> unsafe; the coordinator may have decided COMMIT
  wait    -> the only safe option

It waits, HOLDING LOCKS on the affected rows, until the
coordinator returns and reads its log. If the coordinator's
log is lost, a human must resolve it.

This is Section 52.1's staging test, and it is not a bug.
```

**Three-phase commit** adds a pre-commit phase to make it non-blocking, and it is not used in practice because it assumes bounded network delay and produces incorrect results under partition. **The blocking is fundamental**, which is the FLP impossibility result applied to atomic commit.

```java
// XA in Java. Note what is NOT visible here: the duration of the
// lock hold, which spans every participant's network latency.
UserTransaction tx = context.getUserTransaction();
tx.begin();
try {
    shipmentDataSource.getConnection()...;    // XA resource 1
    billingDataSource.getConnection()...;     // XA resource 2
    tx.commit();                              // 2PC across both
} catch (Exception e) {
    tx.rollback();
}
```

**When 2PC is actually appropriate:**

| Suitable | Unsuitable |
|---|---|
| Two databases in one datacentre | Across services owned by different teams |
| Low latency between participants | Anything involving an external API |
| Short-lived transactions | Long-running business processes |
| Failure is rare and operators are available | High availability requirements |
| Kafka's transactional producer, within its cluster | Microservices in general |

**The practical objection is not correctness, it is coupling.** 2PC makes the availability of the operation the product of every participant's availability, and the whole point of splitting services was to avoid exactly that.

### 52.5.2 The saga: local transactions plus compensation

The dominant pattern, and Chapter 59 covers it fully. The essentials here.

```
Instead of one atomic transaction, a SEQUENCE of local ones,
each with a COMPENSATING action that semantically undoes it.

  T1 create shipment      C1 cancel shipment
  T2 charge card          C2 refund charge
  T3 reserve inventory    C3 release inventory

If T3 fails: run C2, then C1, in reverse order.
```

**Compensation is not rollback,** and the distinction matters:

```
ROLLBACK:     the change never happened. No trace.
COMPENSATION: the change happened, was visible, and a second
              change corrects it.

A refund is not an un-charge. The customer saw the charge,
their statement records both, and their bank may have sent
an alert. The world moved on and you corrected it.
```

**Two orchestration styles:**

| | Orchestration | Choreography |
|---|---|---|
| Control | A central coordinator drives each step | Each service reacts to events |
| Visibility | The flow is in one place, readable | The flow is emergent, hard to trace |
| Coupling | Coordinator knows every service | Services know only events |
| Debugging | **Straightforward** | Hard: no single place shows the flow |
| Use when | The flow is complex or changes often | The flow is simple and stable |

**Choose orchestration by default.** Choreography looks more decoupled and produces flows that no single person can describe, which is a serious operational cost.

**The properties compensations must have:**

- **Idempotent**, because a compensation may be retried.
- **Commutative where possible**, since ordering may vary under failure.
- **Always succeed eventually**, because a failed compensation leaves the system inconsistent with no further recourse. Retry indefinitely and alert, rather than giving up.

**And some things cannot be compensated.** A sent email, a dispatched parcel, a triggered physical process. **Order the saga so irreversible steps come last**, after everything reversible has succeeded.

### 52.5.3 The outbox pattern: the dual-write problem

The most common distributed transaction in practice is not across three services. It is **"write to the database and publish an event"**, and it is broken in the same way.

```java
// Broken. Two systems, no shared transaction.
@Transactional
public void createShipment(Shipment s) {
    repository.save(s);                     // database
    kafka.send("shipment.created", s);      // Kafka
}

// Process dies between them   -> shipment exists, no event
// Kafka succeeds, tx rolls back -> event exists, no shipment
// Kafka is slow                 -> the transaction holds locks waiting
```

**The outbox pattern fixes it by making both writes go to the same database:**

```sql
-- The event is written IN THE SAME TRANSACTION as the data.
-- Atomicity is the database's, which is the only place it is free.
CREATE TABLE outbox (
    id             uuid PRIMARY KEY,
    aggregate_type text        NOT NULL,
    aggregate_id   text        NOT NULL,
    event_type     text        NOT NULL,
    payload        jsonb       NOT NULL,
    created_at     timestamptz NOT NULL DEFAULT now(),
    published_at   timestamptz
);
```

```java
@Transactional
public void createShipment(Shipment s) {
    repository.save(s);
    outbox.save(new OutboxEvent("shipment", s.id(), "created", toJson(s)));
    // ONE transaction, ONE database. Either both rows exist or neither does.
}
```

```java
// A relay publishes the outbox rows. Runs separately from the request.
// If it crashes, unpublished rows remain and are picked up next time.
@Scheduled(fixedDelay = 200)
public void relay() {
    for (OutboxEvent e : outbox.findUnpublished(100)) {
        kafka.send(e.topic(), e.key(), e.payload());   // may duplicate
        outbox.markPublished(e.id());
    }
}
```

**This gives at-least-once publication.** A crash after sending but before marking republishes the event, so **consumers must be idempotent**. That is the trade, and it is a good one: you exchange exactly-once, which is impossible, for at-least-once plus idempotency, which is achievable.

**Change data capture is the same pattern without the relay code.** Debezium reads the database's commit log and publishes, which is Chapter 34's invalidation pipeline and Chapter 41's logical replication doing double duty.

### 52.5.4 Idempotency: what actually makes this work

Chapter 20 covers the mechanism. Its role here is decisive: **idempotency is what converts unreliable delivery into reliable outcomes.**

```java
// Section 52.1's duplicate charge, prevented at the resource.
@Transactional
public ChargeResult charge(String idempotencyKey, Money amount, String customerId) {
    // The unique constraint IS the mutual exclusion (Chapter 51).
    // A concurrent duplicate loses the insert and reads the winner's result.
    int inserted = jdbc.update("""
        INSERT INTO charge_attempts (idempotency_key, customer_id, amount, status)
        VALUES (?, ?, ?, 'IN_PROGRESS')
        ON CONFLICT (idempotency_key) DO NOTHING
        """, idempotencyKey, customerId, amount.value());

    if (inserted == 0) {
        // Already attempted. Return the recorded outcome rather than
        // charging again. This is the whole mechanism.
        return readExistingResult(idempotencyKey);
    }

    ChargeResult result = paymentGateway.charge(amount, customerId);
    recordResult(idempotencyKey, result);
    return result;
}
```

**The key must be generated by the caller and stable across retries.** A key generated inside the retry loop is a new key each time and defeats the purpose entirely, which is a mistake worth checking for specifically.

**And the unknown-outcome case still needs handling:**

```
The gateway call times out. Did the charge happen?

  1. Record the attempt as IN_PROGRESS before calling. Always.
  2. On timeout, do NOT retry blindly. Query the gateway for the
     status of THIS idempotency key.
  3. If the gateway does not support that, mark it NEEDS_RECONCILIATION
     and resolve it against their settlement file.

An unresolvable unknown is a real category and needs an owner,
not a retry.
```

### 52.5.5 Choosing between them

```
Does the operation genuinely need to be atomic, or just
eventually correct?
    |
  eventually correct ------> SAGA or OUTBOX. This is most cases.
    |
  genuinely atomic
    |
 Can the data be moved into ONE transactional boundary?
    |
  yes ---------------------> DO THAT. Full ACID, no protocol.
    |                        Often means merging two services
    |                        that were split too finely.
  no
    |
 Are participants co-located, low latency, and is blocking
 acceptable during coordinator failure?
    |
  yes ---------------------> 2PC
  no  ---------------------> SAGA, and design for visible
                             intermediate states
```

**The most underused answer is the middle one.** Section 52.1's three services were split by technical layer rather than by business boundary, and shipment-plus-charge is arguably one transactional consistency boundary that should not have been separated. **A distributed transaction is often evidence of a service boundary drawn in the wrong place.**

### 52.5.6 Making intermediate states safe

If you accept a saga, the intermediate states become part of your domain model rather than an embarrassment to hide.

```sql
-- The status column IS the saga state. Model it explicitly,
-- because these states are visible to users and to support staff.
CREATE TYPE booking_status AS ENUM (
    'PENDING',              -- shipment created, nothing else yet
    'CHARGING',             -- payment in flight, outcome unknown
    'CONFIRMED',            -- all steps succeeded
    'COMPENSATING',         -- a step failed; undoing
    'FAILED',               -- compensated cleanly
    'NEEDS_RECONCILIATION'  -- compensation failed; a human must look
);
```

**Three things follow from modelling it:**

**The UI can show honest states.** "Payment processing" rather than a spinner that lies about atomicity.

**Stuck sagas become findable.** Anything in `CHARGING` for more than five minutes is an alert, not a mystery.

**Reconciliation has a queue.** `NEEDS_RECONCILIATION` is a work list with an owner, rather than data that is silently wrong.

```java
// The sweeper. Every saga system needs one, and its absence is
// why "we have compensations" is not the same as "we are consistent".
@Scheduled(fixedDelay = 60_000)
public void resumeStuckSagas() {
    for (Saga s : repository.findStuckLongerThan(Duration.ofMinutes(5))) {
        try {
            orchestrator.resume(s);       // idempotent: safe to re-drive
        } catch (Exception e) {
            s.markNeedsReconciliation(e.getMessage());
            alerting.raise("Saga stuck: " + s.id());
        }
    }
}
```

## 52.6 Architecture Diagram

```mermaid
graph TB
    subgraph "2PC: atomic, and it BLOCKS"
        C[Coordinator] -->|prepare| P1[DB A: locks held]
        C -->|prepare| P2[DB B: locks held]
        C -->|prepare| P3[DB C: locks held]
        P1 -.->|YES: now bound| C
        X[Coordinator dies here] -.->|all participants<br/>WAIT, holding locks| P1
    end

    subgraph "Saga: available, eventually consistent"
        O[Orchestrator] --> T1[T1 create shipment]
        T1 --> T2[T2 charge]
        T2 --> T3[T3 reserve stock]
        T3 -.->|fails| C2[C2 refund]
        C2 --> C1[C1 cancel shipment]
    end

    subgraph "Outbox: the dual-write fix"
        W[Write] --> TX[(ONE transaction:<br/>data row + outbox row)]
        TX --> RL[Relay / CDC]
        RL --> K[Kafka]
        K --> IC[Idempotent consumers]
    end
```

```
 2PC                          SAGA                        OUTBOX
 ---                          ----                        ------
 prepare -> all lock          T1 commit locally           one transaction:
 all say YES (binding)        T2 commit locally             data row
 coordinator DIES             T3 FAILS                      outbox row
     |                            |                             |
 everyone WAITS,              run C2, then C1               relay reads,
 HOLDING LOCKS,               (compensations, not             publishes
 until it returns              rollbacks)                       |
     |                            |                        at-least-once
 atomic, unavailable          available, intermediate      + idempotent
                              states visible               consumers
                                                           = effectively once
```

## 52.7 Request Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant O as Orchestrator
    participant S as Shipment svc
    participant B as Billing svc
    participant I as Inventory svc

    C->>O: book shipment (idempotency key K)
    O->>O: record saga PENDING, key K
    O->>S: create (key K-1)
    S-->>O: shipment 9f31
    O->>O: state = CHARGING

    O->>B: charge (key K-2)
    Note over O,B: TIMEOUT. Outcome unknown.
    O->>B: query status of key K-2
    B-->>O: SUCCEEDED (the first call worked)
    Note over O,B: query, do not blindly retry
    O->>O: state = RESERVING

    O->>I: reserve (key K-3)
    I-->>O: FAILED: out of stock

    O->>O: state = COMPENSATING
    O->>B: refund (key K-2-comp)
    B-->>O: refunded
    O->>S: cancel shipment (key K-1-comp)
    S-->>O: cancelled
    O->>O: state = FAILED
    O-->>C: booking failed, nothing charged
```

1. **Each step is a local transaction** that commits independently.
2. **Every call carries an idempotency key,** so retries are safe.
3. **A timeout is resolved by querying, not retrying,** because the outcome is unknown rather than failed.
4. **Compensations run in reverse order,** and are themselves idempotent.
5. **The saga state is persisted at each step,** so a crashed orchestrator can resume.

## 52.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Coordinator (2PC) | Decides commit or abort | Dies post-prepare; participants block | Replicated log, or do not use 2PC |
| Prepare record | Makes a YES binding | Not durable, so a restart loses the decision | Written to the participant's own log |
| Saga orchestrator | Drives steps and compensations | Crashes mid-saga | Persist state per step; a resume sweeper |
| Compensating action | Semantically undoes a step | Not idempotent, or can fail permanently | Idempotent, retried indefinitely, alerted |
| Step ordering | Determines what is reversible | Irreversible step early, so compensation is impossible | Irreversible steps last |
| Idempotency key | Makes retries safe | Generated inside the retry loop | Generated by the caller, stable |
| Attempt record | Resolves unknown outcomes | Written after the call, so a crash loses it | Write `IN_PROGRESS` before calling |
| Outbox table | Atomic data plus event | Event published outside the transaction | Same transaction, always |
| Relay / CDC | Publishes outbox rows | Duplicates on crash | At-least-once plus idempotent consumers |
| Saga state model | Makes intermediates explicit | Hidden, so stuck sagas are invisible | Explicit statuses, with timeouts and alerts |
| Reconciliation queue | Handles unresolvable cases | Absent, so bad data is silent | A `NEEDS_RECONCILIATION` state with an owner |

## 52.9 Production Example

**Stripe's idempotency keys** are the reference implementation of Section 52.5.4 and are worth studying because the API design makes the pattern unavoidable rather than optional. The client generates a key, the server records the attempt before doing work, and a repeat of the same key returns the original result rather than performing a second charge. Chapter 121 covers the full payment flow.

**Uber's Cadence and its successor Temporal** are saga orchestration turned into infrastructure: the workflow's state is durably persisted at every step, so a crashed worker resumes exactly where it stopped, and compensations are ordinary code rather than a framework concept. It is the most practical answer available for long-running business processes.

**Debezium and the outbox pattern** are now the standard approach to Section 52.5.3 across the industry, and the reason is that it needs no new infrastructure guarantees: it relies only on the database's existing atomicity for a single transaction, which is the one place atomicity is free.

**Kafka's transactional producer** provides atomicity across partitions and topics **within one Kafka cluster**, using a two-phase protocol with the broker as coordinator. That "within one cluster" is the important qualifier: it does not extend to your database, so the outbox pattern is still required for the database-to-Kafka boundary.

**And the most instructive example is negative.** Very few large systems use XA across services. The pattern that won is local transactions plus events plus idempotency, and the reason is availability coupling rather than any doubt about 2PC's correctness.

## 52.10 Advantages

- **2PC gives real atomicity** across participants, which nothing else does.
- **Sagas preserve availability,** since each service commits independently and no participant waits on another.
- **The outbox pattern solves the dual-write problem** using only a single database's existing guarantees.
- **Idempotency converts unreliable delivery into reliable outcomes,** which is the practical form of exactly-once.
- **Explicit saga states make failures visible and actionable** rather than silent.
- **Orchestration frameworks remove most of the boilerplate,** including durable state and resumption.
- **The exercise often reveals a wrong service boundary,** which is worth more than the transaction.

## 52.11 Limitations

- **2PC blocks when the coordinator fails,** with locks held, and this is provably unavoidable.
- **2PC couples availability multiplicatively** across every participant.
- **Sagas expose intermediate states** that users and support staff will see.
- **Compensations are not rollbacks,** and some actions cannot be compensated at all.
- **Compensation can itself fail,** leaving inconsistency with no automatic recourse.
- **Exactly-once delivery does not exist,** so every consumer must be idempotent.
- **Unknown outcomes are a permanent category** requiring reconciliation rather than retries.
- **Complexity moves into application code,** where it must be written, tested, and maintained.

## 52.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| 2PC | True atomicity | Blocking; coupled availability; held locks | Intermediate states are visible |
| Saga | Availability; no distributed locks | Eventual consistency; compensations to write | Coupled availability, or no coordination |
| Outbox | Atomic data plus event, one database | At-least-once, so consumers must be idempotent | The dual-write problem, unfixed |
| CDC instead of a relay | No relay code; cannot be skipped | Real infrastructure to run | Application code that can forget to publish |
| Orchestration | Flow visible in one place | The coordinator knows every service | Emergent flows nobody can trace |
| Choreography | Loose coupling | Undebuggable flows | A central component with broad knowledge |
| Idempotency keys | Retries become safe | Storage and a key on every call | Duplicates on every timeout |
| Merging services | Full ACID, no protocol at all | Larger service; less independent deployment | A distributed transaction forever |

The trade at the centre: **atomicity across systems costs availability, and availability across systems costs atomicity.** There is no configuration that avoids the choice, which is why the strongest move is to design so the choice does not arise.

## 52.13 Common Mistakes

- **Assuming `@Transactional` covers HTTP calls.** It covers one datasource.
- **Using 2PC across services,** coupling availability and reintroducing blocking.
- **No idempotency keys,** so every timeout risks a duplicate.
- **Generating the idempotency key inside the retry loop,** producing a new key each attempt.
- **Retrying blindly on timeout** instead of querying the outcome.
- **Publishing events outside the database transaction,** which is the dual-write bug.
- **Non-idempotent compensations,** which corrupt on retry.
- **Irreversible steps early in the saga,** leaving nothing to compensate with.
- **Ignoring compensation failure,** which leaves permanent inconsistency with no owner.
- **Hiding intermediate states,** so stuck sagas are invisible until a customer complains.
- **No sweeper for stuck sagas,** so a crashed orchestrator's work never resumes.
- **Choreography for a complex flow,** producing behaviour nobody can describe.

## 52.14 Interview Questions

1. Why can `@Transactional` not span two services?
2. Explain two-phase commit. Exactly where does it block, and why is that unavoidable?
3. Why is three-phase commit not used in practice?
4. What is a saga, and how does compensation differ from rollback?
5. What kinds of action cannot be compensated, and how do you design around them?
6. Explain the dual-write problem and how the outbox pattern solves it.
7. Why does exactly-once delivery not exist, and what do you build instead?
8. A payment call times out. What do you do, and what must have happened before the call?
9. Compare orchestration and choreography. Which would you default to?
10. When is 2PC actually the right choice?
11. What does needing a distributed transaction often tell you about your architecture?

## 52.15 Production Best Practices

- **First ask whether the operation must be atomic or merely eventually correct.** Usually the latter.
- **Consider merging the services.** A distributed transaction is often a misplaced boundary.
- **Prefer sagas over 2PC across services.**
- **Use the outbox pattern for every database-plus-event write.** No exceptions.
- **Prefer CDC over a hand-written relay,** so publishing cannot be skipped.
- **Idempotency keys on every mutating call,** generated by the caller and stable across retries.
- **Write an `IN_PROGRESS` attempt record before making any external call.**
- **On timeout, query the outcome; never retry blindly.**
- **Order sagas so irreversible steps come last.**
- **Make compensations idempotent, retry them indefinitely, and alert on failure.**
- **Model saga states explicitly,** including a reconciliation state with an owner.
- **Run a sweeper** for sagas stuck beyond a timeout, and alert on the queue depth.
- **Use an orchestration framework** such as Temporal rather than hand-rolling durable state.

## 52.16 Summary

A distributed transaction is one logical operation spanning systems that do not share a transaction manager, and the central fact is that **you cannot have atomicity and availability across those systems at the same time.** That is a result rather than an engineering gap, so every approach in this chapter is a choice about which one to give up.

Two-phase commit gives you real atomicity and pays with a blocking window. Once a participant has answered "yes, I can commit", it is bound: it cannot commit alone, because another participant may have refused, and it cannot abort alone, because the coordinator may have decided to commit. It can only wait, holding locks, until the coordinator returns. Section 52.1's staging test was not a misconfiguration, it was the protocol behaving exactly as specified. And beyond the blocking, 2PC couples availability multiplicatively across every participant, which undoes the reason the services were separated in the first place.

Sagas give you availability and pay with visible intermediate states. Each step commits locally, and a failure later runs compensating actions that semantically undo earlier ones. **A compensation is not a rollback**: the charge happened, the customer saw it, and a refund corrects it rather than erasing it. Some actions cannot be compensated at all, which is why irreversible steps belong last in the sequence, after everything reversible has already succeeded.

The most common distributed transaction is not across three services at all, it is "write to the database and publish an event", and the **outbox pattern** solves it cleanly by writing the event into the same database transaction as the data and having a relay or change data capture publish it afterward. That works because it relies only on one database's existing atomicity, which is the single place atomicity is free.

Underneath all of it sits the fact that makes the whole thing tractable: **exactly-once delivery does not exist, and at-least-once delivery plus idempotent processing is equivalent for every purpose that matters.** An idempotency key generated by the caller, recorded before the work is attempted, and checked on every retry turns Section 52.1's duplicate charge from a recurring incident into a non-event. And when the outcome is genuinely unknown, which happens on every timeout, the correct response is to query the other system for the status of that key rather than to retry and hope.

Finally, the observation worth taking away from the whole chapter. Section 52.1's three services were split by technical layer, and "create a shipment and charge for it" is arguably one consistency boundary that should never have been divided. **Needing a distributed transaction is frequently evidence that a service boundary is in the wrong place**, and moving the boundary gives you full ACID for free where no protocol ever could.

## 52.17 Quick Revision Notes

- **ACID is per database.** No shared log or lock manager across services.
- **A network call has three outcomes:** success, failure, **unknown**. The third is the whole problem.
- **2PC blocks** when the coordinator dies after prepare, with locks held. **Provably unavoidable.**
- **3PC is not used:** it assumes bounded delay and is wrong under partition.
- **2PC couples availability multiplicatively.** Suitable within one datacentre, not across services.
- **Saga = local transactions + compensations.** Compensation is not rollback: the change was visible.
- **Order irreversible steps LAST.**
- **Compensations must be idempotent, retried forever, and alerted on failure.**
- **Orchestration over choreography** by default; choreography produces untraceable flows.
- **Outbox pattern:** write data and event in ONE transaction, relay publishes. Fixes dual-write.
- **CDC (Debezium) is the outbox without the relay code.**
- **Exactly-once does not exist.** At-least-once + idempotency = effectively-once.
- **Idempotency key: caller-generated, stable across retries, recorded BEFORE the call.**
- **On timeout, QUERY the outcome, do not retry blindly.**
- **Needing a distributed transaction often means the service boundary is wrong.**

## 52.18 Mini Quiz

1. Exactly where does 2PC block, and why can no protocol avoid it?
2. Why is a refund not a rollback?
3. What is the dual-write problem and how does the outbox pattern fix it?
4. Why does exactly-once delivery not exist?
5. A payment times out. Why is retrying wrong, and what must you have done first?
6. Why should irreversible steps come last in a saga?
7. What does a distributed transaction requirement often reveal about the architecture?

**Answers**

1. It blocks at a participant that has replied "yes" to the prepare phase and then loses contact with the coordinator. Having said yes, that participant is bound: it cannot commit unilaterally, because another participant may have voted no and the correct global outcome may be abort, and it cannot abort unilaterally, because all participants may have voted yes and the coordinator may already have decided to commit. Its only safe action is to wait, and while waiting it must hold the locks it acquired during prepare so that the eventual decision remains applicable. No protocol avoids this, because it follows from the impossibility of distinguishing a failed coordinator from a slow one in an asynchronous network, which is why three-phase commit's non-blocking property depends on timing assumptions that do not hold under real partitions.

2. Because the original charge genuinely happened and was visible to the outside world. The customer's card was debited, their bank may have sent a notification, the amount appeared on their statement, and their available balance changed. A refund is a second, separate transaction that restores the balance, so the final state is correct while the history shows both events. A rollback, by contrast, means the change never became visible to anyone: no other transaction observed it, and after the rollback there is no trace it was attempted. Sagas can only offer compensation, which is why they are described as eventually consistent rather than atomic, and why any step whose effects escape into the world must be treated as irreversible.

3. It is writing to two systems that do not share a transaction, most commonly saving a row to a database and publishing an event to a message broker. Whichever order you choose, a failure between the two leaves the systems disagreeing: either the row exists with no event, so downstream consumers never learn about it, or the event exists with no row, so consumers act on something that does not exist. The outbox pattern removes the second system from the critical path by writing the event as a row in the same database, inside the same transaction as the data, so the database's own atomicity guarantees both or neither. A separate relay process, or change data capture reading the commit log, then publishes those rows afterward, which may duplicate on crash but can never lose or invent an event.

4. Because the sender cannot distinguish "the message was not delivered" from "the message was delivered and the acknowledgement was lost", and no amount of additional messaging resolves that, since each additional acknowledgement has the same problem. The sender must therefore choose: give up after one attempt, which risks losing messages, or retry, which risks delivering twice. Systems that advertise exactly-once are providing at-least-once delivery combined with deduplication at the consumer, which is a real and useful guarantee but is achieved by making duplicates harmless rather than by preventing them. Building on that understanding, at-least-once delivery plus idempotent processing gives effectively-once outcomes, which is what applications actually need.

5. Because a timeout means the outcome is unknown, not that it failed. The request may have reached the payment gateway, been processed successfully, and had its response lost on the way back, in which case a retry charges the customer a second time. The correct response is to query the gateway for the status of this specific idempotency key and act on the answer. For that to be possible you must have recorded the attempt, including the key, as in-progress in your own database **before** making the call, so that a crash between recording and calling still leaves you knowing an attempt may exist. Without that record you have no key to query with and no evidence an attempt was made, which is how charges become unreconcilable.

6. Because a saga's only recovery mechanism is to compensate the steps that already succeeded, and an irreversible step cannot be compensated. If a parcel has been physically dispatched, an email sent, or a third-party API called without an undo operation, then a failure at a later step leaves the system permanently inconsistent, since there is nothing to run in reverse. Placing all reversible steps first means that by the time an irreversible step executes, every other step has already succeeded, so the probability of needing to undo it is minimised and the only remaining failure is the irreversible step itself, which fails cleanly with everything before it still compensatable. Where an irreversible step genuinely must occur early, the usual mitigation is to defer its externally visible effect, for example by queueing the dispatch rather than performing it.

7. That a consistency boundary has been split across two services that probably belong together. Service boundaries should follow the shape of the data's transactional requirements, so if two pieces of state must change atomically for the business to be correct, they are strong evidence of a single boundary. Splitting them, typically by technical layer or by organisational convenience rather than by domain, converts a problem the database solves for free into a distributed coordination problem that no protocol solves well. Merging the services restores full ACID with no saga, no compensation logic, and no reconciliation queue, at the cost of a larger deployable unit, and that trade is frequently better than the alternative. It is worth asking the question explicitly before writing the first compensating action.

## 52.19 Hands-on Exercise

**Part 1: reproduce the inconsistency.** Build Section 52.1's three-call operation without coordination. Inject failures at each step and count shipments without charges, charges without shipments, and orphaned reservations.

**Part 2: block with 2PC.** Set up XA across two databases. Kill the coordinator between prepare and commit. Observe the held locks, confirm the rows are inaccessible, and resolve the in-doubt transaction manually.

**Part 3: build a saga.** Reimplement the operation with local transactions and compensations, persisting state at each step. Inject a failure at step three and verify both compensations run.

**Part 4: crash the orchestrator.** Kill it mid-saga. Confirm the saga is stuck. Add a sweeper that resumes stuck sagas and confirm it completes.

**Part 5: duplicate a charge.** Without idempotency keys, force a timeout on a call that actually succeeded and retry. Confirm the duplicate. Add keys with a pre-call attempt record and confirm it cannot recur.

**Part 6: break the dual write.** Save to the database and publish to Kafka in the same method. Kill the process between them, both ways, and confirm both inconsistencies. Implement the outbox pattern and repeat.

**Part 7: make the relay duplicate.** Kill the relay after sending but before marking published. Confirm the duplicate event. Make the consumer idempotent and confirm the effect is once.

**Part 8: try the real answer.** Take one pair of services that requires a distributed transaction and merge them into one service with one database. Compare the resulting code with Part 3.

## 52.20 Further Reading

- *Designing Data-Intensive Applications*, Martin Kleppmann, chapter 9, on atomic commit and its impossibility results.
- *Life beyond Distributed Transactions: an Apostate's Opinion*, Pat Helland, 2007. The clearest argument for why large systems avoid 2PC.
- *Sagas*, Garcia-Molina and Salem, 1987. The original paper, and short.
- Chris Richardson's microservices.io pages on saga and transactional outbox.
- Debezium's outbox pattern documentation, with a working implementation.
- Stripe's API documentation on idempotent requests.
- Temporal's documentation, for durable workflow execution as a saga platform.
- Chapter 16 of this book for ACID, Chapter 20 for idempotency, Chapter 51 for locks people use to substitute for transactions, Chapter 59 for the saga pattern in full, and Chapter 121 for payment flows where all of this becomes concrete.

---

**Next chapter: Chapter 53, Kafka.** The log that most of this chapter's patterns are built on: why an append-only, partitioned, retained log turns out to be the right primitive for so many problems, what its ordering and delivery guarantees actually are, and the operational realities behind them.
