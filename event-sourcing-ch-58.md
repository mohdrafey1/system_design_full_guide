# Chapter 58: Event Sourcing

## 58.1 Problem Statement

The tracking platform's dispute team has a recurring problem that the database cannot answer.

**A customer claims their parcel was marked delivered without a signature.** The `shipments` row says `status = DELIVERED, signed_by = 'A. REYES'`. It does not say when that was set, by which scan, from which device, or what the status was before. The row is the current state and the history was overwritten.

**An audit table exists** and it was added two years after launch, it is populated by triggers on three of the seven tables, and it records the row after each change without recording what caused the change. Nobody trusts it.

**A pricing bug is discovered:** for eleven weeks, express surcharges were calculated with the wrong multiplier. Fixing forward is easy. Determining who was affected and by how much requires knowing what each shipment's price was at the moment of booking, and the table holds only the current price, which has since been recalculated twice.

**A regulator asks for the complete lifecycle** of 400 specific shipments, including every intermediate state and its timestamp. This information was never stored.

**And a new analytics question arrives:** "how many shipments changed depot more than three times before delivery?" The data to answer it existed at some point and no longer does.

Every one of these is the same fact: **the database stores where things are, not how they got there,** and every `UPDATE` destroys information that later turns out to have been valuable.

Event sourcing stores the changes instead of the state, which answers all five. It also introduces a set of problems that make it the wrong choice for most systems, and the honest version of this chapter is mostly about those.

## 58.2 Why This Problem Exists

**`UPDATE` is lossy by construction.** The previous value is gone, along with the fact that a change occurred, when, and why.

**Current state is a derived value that we happen to store directly.** A balance is the sum of transactions; a shipment's status is the result of its scans. Storing the derived value and discarding the inputs is a choice that seems obviously efficient until you need the inputs.

**Audit logs added later are incomplete by construction,** because they only cover changes made after they were added, through paths that were instrumented.

**And the questions that need history are unpredictable.** Nobody knew the regulator would ask, or that the pricing bug would happen, which means the decision to retain history must be made before the reason is known.

## 58.3 Real World Analogy

An accounting ledger, versus a whiteboard with the balance on it.

**The whiteboard holds the current balance.** Fast to read, and every update rubs out the previous number. Ask "what was the balance in March" or "why did it drop by 400" and the whiteboard cannot answer.

**The ledger records every transaction, in order, and is never altered.** The balance is not stored; it is the sum of the entries.

**A mistake is corrected by a new entry, not by erasing.** A reversing entry, then a correct one. **The error remains visible**, which is the point: an accounting system that permitted erasure would be worthless as a record.

**Any question about the past is answerable** by reading up to a date. What was the balance in March, what happened between two dates, what caused a change.

**And the cost is real.** Reading the balance means summing the ledger, so in practice you keep a running total, updated as entries are added, and reconcile it against the ledger periodically. That running total is a projection, and keeping it correct is ongoing work.

**Crucially, most things do not need a ledger.** A shop keeps ledgers for money and does not keep a ledger of how the window display changed. The discipline is expensive and is applied where the history has value.

## 58.4 Simple Explanation

**Event sourcing means storing the sequence of changes as the source of truth, and deriving current state by replaying them.**

```
STATE-ORIENTED                      EVENT-SOURCED
shipments table:                    events table (append only):
  id     | status   | depot           ShipmentBooked   {id, customer, ...}
  9f31   | DELIVERED| LHR             ShipmentScanned  {id, depot: MAN}
                                      ShipmentScanned  {id, depot: LHR}
UPDATE overwrites.                    ShipmentDelivered{id, signedBy: ...}
History is gone.
                                     Current state = replay the events.
                                     Nothing is ever overwritten.
```

**What it buys, and these are genuine:**

| Benefit | Why |
|---|---|
| **Complete history** | Every change, with cause and time, by construction |
| **Temporal queries** | State at any past moment is a replay up to that point |
| **Audit that cannot be incomplete** | The events *are* the record, not a parallel log |
| **New projections from old data** | A question invented today can be answered from history |
| **Debugging by replay** | Reproduce a bug by replaying the exact event sequence |
| **The write model is append-only** | No update contention, no lost updates |

**What it costs, stated with equal weight:**

```
Every query needs a projection. There is no ad hoc SQL.
Event schemas are immutable and forever. You cannot migrate the past.
Eventual consistency between the event store and every read model.
Deletion is structurally hostile (GDPR).
The whole team must understand it, permanently.
Tooling is thin compared with a relational database.
```

**The distinction that decides most cases:**

```
Do you need to know HOW the current state came about,
or only WHAT it is?

  Only what it is  -> a normal database. This is most things.
  How it came about -> the history has value, and the question is
                       whether an audit log would suffice.

Event sourcing is justified when the HISTORY IS THE PRODUCT,
not when history would occasionally be useful.
```

## 58.5 Technical Deep Dive

### 58.5.1 The event store

```
Events are grouped by AGGREGATE (a consistency boundary,
usually one entity) and ordered within it.

stream: shipment-9f31
  seq 1  ShipmentBooked      {customerId: 88, service: EXPRESS}
  seq 2  ShipmentScanned     {depot: MAN, at: ...}
  seq 3  ShipmentScanned     {depot: LHR, at: ...}
  seq 4  ShipmentDelivered   {signedBy: "A. REYES", at: ...}

Current state = fold(events, initialState)
```

```sql
-- A minimal event store. The unique constraint on (aggregate_id, sequence)
-- is what provides optimistic concurrency: two concurrent writers cannot
-- both append at the same position.
CREATE TABLE events (
    global_position bigserial PRIMARY KEY,     -- total order, for projections
    aggregate_id    text        NOT NULL,
    aggregate_type  text        NOT NULL,
    sequence        int         NOT NULL,      -- position within the stream
    event_type      text        NOT NULL,
    event_version   int         NOT NULL,
    payload         jsonb       NOT NULL,
    metadata        jsonb       NOT NULL,      -- correlation, causation, actor
    occurred_at     timestamptz NOT NULL DEFAULT now(),

    UNIQUE (aggregate_id, sequence)            -- THE concurrency control
);

CREATE INDEX ON events (aggregate_id, sequence);
CREATE INDEX ON events (global_position);
```

```java
// The aggregate: rebuilt by folding events, and it produces new events
// rather than mutating rows.
public class Shipment {
    private String id;
    private ShipmentStatus status;
    private int version;

    public static Shipment replay(List<Event> events) {
        Shipment s = new Shipment();
        events.forEach(s::apply);
        return s;
    }

    // apply() NEVER validates. It is replaying facts that already
    // happened, and rejecting one would make history unreadable.
    private void apply(Event e) {
        switch (e) {
            case ShipmentBooked b    -> { this.id = b.id(); this.status = BOOKED; }
            case ShipmentScanned s   -> this.currentDepot = s.depot();
            case ShipmentDelivered d -> this.status = DELIVERED;
        }
        this.version = e.sequence();
    }

    // Command handlers DO validate, then emit an event.
    public List<Event> markDelivered(Instant at, String signedBy) {
        if (status != OUT_FOR_DELIVERY) {
            throw new IllegalStateTransition(status, DELIVERED);
        }
        return List.of(new ShipmentDelivered(id, version + 1, at, signedBy));
    }
}
```

**The separation between `apply` and the command handler is the central discipline.** `apply` replays what happened and must accept everything, including events emitted by a version of the code that no longer exists. The command handler decides what may happen next and is free to change its rules.

**Optimistic concurrency comes from the unique constraint:**

```java
// Two concurrent commands both read version 3 and both try to append
// sequence 4. One succeeds; the other violates the constraint, and
// the correct response is to reload and retry.
try {
    eventStore.append(aggregateId, expectedVersion, newEvents);
} catch (DuplicateKeyException e) {
    throw new ConcurrencyConflict(aggregateId, expectedVersion);
}
```

### 58.5.2 Snapshots

Replaying 400,000 events to load one aggregate is not viable.

```java
// A snapshot is a cached fold. It is DERIVED and DISPOSABLE:
// delete every snapshot and the system still works, more slowly.
public Shipment load(String id) {
    Snapshot snap = snapshotStore.latest(id);
    List<Event> since = eventStore.readFrom(id, snap == null ? 0 : snap.version());
    Shipment s = snap == null ? new Shipment() : Shipment.from(snap);
    since.forEach(s::apply);
    return s;
}

// Written every N events, asynchronously. Never in the write path.
if (newVersion % 100 == 0) {
    snapshotWriter.submit(() -> snapshotStore.save(id, s.toSnapshot(), newVersion));
}
```

**Two rules.** Snapshots are never authoritative, so a snapshot format change means discarding them rather than migrating. And **snapshot writing must not be in the command path**, or a snapshot failure becomes a write failure.

**A long-lived aggregate is a design smell.** An aggregate with hundreds of thousands of events usually means the boundary is wrong: a shipment has a bounded lifecycle, whereas "all events for a depot" grows forever and should be a projection rather than an aggregate.

### 58.5.3 Schema evolution: the hardest part

**Events are immutable and permanent, so you cannot migrate them.** An event written three years ago will be replayed by code written today, forever.

```
Options, in order of preference:

1. ADDITIVE CHANGES ONLY
   New optional fields with defaults. Old events replay unchanged.
   Covers most cases.

2. UPCASTING
   Transform old versions to the current shape on read.
   The transformation code is permanent.

3. A NEW EVENT TYPE
   ShipmentDeliveredV2 alongside V1. Both handled forever.

4. COPY-TRANSFORM the whole store
   Rewrite every event into a new store. Enormous, risky,
   and it destroys the audit property. A last resort.
```

```java
// Upcasting: old events transformed on read. This code can NEVER
// be deleted, because events of that version exist forever.
public class ShipmentDeliveredUpcaster implements Upcaster {
    @Override public Event upcast(RawEvent raw) {
        if (raw.version() == 1) {
            // v1 had no signedBy field; v2 requires one.
            return new ShipmentDelivered(
                raw.get("id"), raw.get("at"),
                raw.getOrDefault("signedBy", "UNKNOWN_PRE_V2"));
        }
        return deserialize(raw);
    }
}
```

**The permanence is the thing to internalise before adopting event sourcing.** Every event type you define is a public API you can never break, and after three years the upcaster chain is a meaningful part of the codebase.

**Which is why event design matters more here than anywhere else:**

```
BAD:   ShipmentUpdated {shipmentId, changedFields: {...}}
       A CRUD update wearing an event's clothes. Says nothing about
       intent, and every consumer must interpret the field bag.

GOOD:  ShipmentReroutedToDepot {shipmentId, fromDepot, toDepot, reason}
       Captures the business intent, so it can be interpreted years
       later by code that did not exist when it was written.
```

**Events describe what happened in business terms.** An event log of `EntityUpdated` records gives you all the cost of event sourcing and none of the benefit.

### 58.5.4 Deletion, and why GDPR is genuinely hard

**An append-only store is structurally hostile to deletion,** and "delete this customer's data" is a legal requirement in many jurisdictions.

| Approach | How | Problem |
|---|---|---|
| **Crypto-shredding** | Encrypt personal data per subject; delete the key | The standard answer. Events remain but are unreadable |
| **Rewrite the stream** | Copy events, omitting or redacting | Breaks immutability; invalidates snapshots and projections |
| **Keep personal data outside** | Events hold references; personal data in a normal table | Clean, and the events lose self-containment |
| **Tombstone events** | Mark as deleted | **Does not satisfy erasure**. The data is still there |

```java
// Crypto-shredding: the payload is encrypted with a per-subject key.
// Deleting the key makes every event containing that subject's data
// permanently unreadable, while the event structure remains.
public byte[] encryptPayload(String subjectId, byte[] plaintext) {
    SecretKey key = keyStore.getOrCreate(subjectId);
    return aesGcm.encrypt(key, plaintext);
}

public void forget(String subjectId) {
    keyStore.delete(subjectId);      // events become undecryptable
    projectionRebuilder.rebuildAffected(subjectId);
}
```

**Crypto-shredding is the workable answer and it has consequences:** those events can never be replayed to rebuild a projection, so any projection rebuild after a deletion produces different results than before. That must be acceptable, and it must be understood before adoption rather than discovered during a legal request.

### 58.5.5 Projections, and everything from Chapter 57

**Event sourcing forces CQRS.** You cannot query an event store usefully, so every read is a projection.

```java
@Component
public class ShipmentSummaryProjection {

    // Checkpoint: which global position have we processed?
    // Updated in the SAME transaction as the projection write, or
    // a crash between them causes gaps or duplicates.
    @Transactional
    public void process(Event e) {
        switch (e) {
            case ShipmentBooked b -> jdbc.update(
                "INSERT INTO shipment_summary (id, status, booked_at) VALUES (?,?,?)",
                b.id(), "BOOKED", b.at());
            case ShipmentDelivered d -> jdbc.update(
                "UPDATE shipment_summary SET status='DELIVERED', delivered_at=? WHERE id=?",
                d.at(), d.id());
            default -> { }
        }
        jdbc.update("UPDATE projection_checkpoint SET position = ? WHERE name = ?",
            e.globalPosition(), "shipment_summary");
    }
}
```

**Everything in Chapter 57.5.5 applies:** projections must be rebuildable, lag must be monitored, and sampled reconciliation is the only thing that catches a bug. The difference is that here **rebuild is not merely good practice, it is the primary operational tool**, used whenever a projection bug is fixed or a new read model is added.

**Which makes replay performance an architectural concern:**

```
100 million events, projection processes 20,000/s
  -> a full rebuild takes 83 minutes

Acceptable? It determines:
  how quickly a projection bug can be fixed
  how quickly a new read model can go live
  your recovery time if a read store is lost

Mitigations: parallel replay partitioned by aggregate, replaying
only from a snapshot point, or accepting a longer rebuild.
```

### 58.5.6 When it is right, and when it is not

| Strongly indicated | Contraindicated |
|---|---|
| **History is the product**: ledgers, audit systems | CRUD where only current state matters |
| Regulatory requirement for complete lifecycle | Simple reference data |
| Temporal queries are a real requirement | Ad hoc querying is important |
| Debugging by replaying real sequences has high value | The team is unfamiliar and the domain is simple |
| The domain is naturally event-shaped | Frequent, unpredictable schema change |
| Multiple read models over the same facts | High-volume data with a legal deletion requirement |

**Financial ledgers are the canonical fit,** because the history genuinely is the product and immutability is a requirement rather than a cost.

**And the intermediate option that is usually correct:**

```
You want history. You do not want event sourcing.

  1. A proper append-only audit log written in the same transaction
     as the change, recording before, after, actor, and reason.
  2. Temporal tables (SQL Server, MariaDB) or manual valid-from
     and valid-to columns.
  3. Change data capture (Chapter 41) streamed to a warehouse,
     giving a complete change history with no application change.
  4. Domain events published alongside a normal state model:
     the events exist for integration, the state model is
     authoritative, and the log is retained.

Option 4 gives most of the benefit at a fraction of the cost,
and it is what most teams actually need.
```

**Section 58.1's five problems are all solved by options 1 and 3.** The regulator's request, the pricing bug, the dispute, and the analytics question all need a complete change history, and none of them need the event log to be the source of truth.

## 58.6 Architecture Diagram

```mermaid
graph TB
    C[Command] --> A[Aggregate<br/>replay events -> validate -> emit]
    A --> ES[(Event store<br/>APPEND ONLY<br/>UNIQUE aggregate_id, sequence<br/>= optimistic concurrency)]

    ES --> SN[(Snapshots<br/>derived, disposable<br/>written async, every N events)]
    SN -.->|load from here| A

    ES -->|global position order| P1[Projection: summary]
    ES --> P2[Projection: search]
    ES --> P3[Projection: analytics]

    P1 --> R1[(Read model)]
    P2 --> R2[(Elasticsearch)]
    P3 --> R3[(Warehouse)]

    RB[REBUILD: truncate + replay.<br/>The PRIMARY operational tool,<br/>not a fallback] -.-> P1
    UP[Upcasters: transform old event<br/>versions on read.<br/>PERMANENT code.] -.-> A
    CS[Crypto-shredding:<br/>per-subject keys.<br/>Deleting a key makes events<br/>unreadable. GDPR answer.] -.-> ES
```

```
  command
     |
  AGGREGATE: load events -> fold to current state -> VALIDATE -> emit event
     |          ^                                        (apply() never validates:
     v          |                                         it replays facts)
  EVENT STORE (append only, immutable, forever)
     |          |
     |     snapshots (derived, disposable, async, every N events)
     |
     +--> projection -> read model      \
     +--> projection -> Elasticsearch    |  every query needs one.
     +--> projection -> warehouse       /   No ad hoc SQL. CQRS is forced.

  REBUILD (truncate + replay) is the PRIMARY tool: fix a bug, add a
  read model, recover a store. Replay duration is an architectural number.

  UPCASTERS translate old event versions forever. You cannot migrate
  the past. Every event type is a permanent public API.

  DELETION: crypto-shred per subject. Those events can then never be
  replayed, so rebuilds after a deletion differ from before.
```

## 58.7 Request Flow

```mermaid
sequenceDiagram
    participant U as User
    participant CH as Command handler
    participant SS as Snapshot store
    participant ES as Event store
    participant P as Projection
    participant RM as Read model

    U->>CH: mark shipment delivered
    CH->>SS: latest snapshot for 9f31
    SS-->>CH: snapshot at version 100
    CH->>ES: events from 101
    ES-->>CH: 4 events
    CH->>CH: fold -> current state, version 104

    CH->>CH: validate: status is OUT_FOR_DELIVERY? yes
    CH->>ES: append ShipmentDelivered at sequence 105<br/>(expected version 104)
    Note over ES: UNIQUE (aggregate_id, sequence)<br/>A concurrent writer at 105 fails here.
    ES-->>CH: appended
    CH-->>U: accepted

    ES->>P: event at global position 8,441,203
    P->>RM: UPDATE summary SET status='DELIVERED'
    P->>RM: UPDATE checkpoint SET position = 8441203
    Note over P,RM: SAME transaction, or a crash<br/>causes gaps or double-application

    U->>RM: GET tracking page
    RM-->>U: DELIVERED (eventually consistent, ~200 ms)
```

1. **A snapshot plus recent events reconstructs the aggregate,** avoiding a full replay.
2. **Validation happens in the command handler, never in `apply`.**
3. **The unique constraint on sequence provides optimistic concurrency,** with a conflict meaning reload and retry.
4. **Projections consume in global position order,** committing the checkpoint in the same transaction.
5. **Reads are eventually consistent,** which is inherent because there is no queryable current state.

## 58.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Event store | Immutable source of truth | Treated as mutable; events edited | Append only, enforced by permissions |
| Aggregate | Consistency boundary | Too large, so replay is slow and contention is high | Bounded lifecycle per aggregate |
| Sequence constraint | Optimistic concurrency | Absent, so concurrent writes both succeed | Unique on (aggregate, sequence) |
| `apply` method | Replays history | Contains validation, so old events fail | Never validate in apply |
| Snapshot | Speeds loading | Treated as authoritative | Derived and disposable; async writes |
| Upcaster | Reads old event versions | Deleted, so old events cannot be read | Permanent; version every event |
| Event design | The permanent contract | `EntityUpdated` field bags | Business intent, past tense |
| Projection | All reads | Not rebuildable | Rebuild is the primary tool; test it |
| Checkpoint | Projection position | Committed separately, causing gaps | Same transaction as the write |
| Replay duration | Recovery and iteration speed | Unmeasured, discovered during an incident | Measure; parallelise if needed |
| Deletion mechanism | Legal erasure | Tombstones, which do not erase | Crypto-shredding per subject |

## 58.9 Production Example

**Financial ledger systems are the archetype,** and the fit is exact: an entry is never modified, a correction is a reversing entry, and the balance is derived. Double-entry bookkeeping is event sourcing that predates computing by five centuries, and its persistence is evidence that the pattern is right when the history is the product.

**Event Store DB and Axon** are purpose-built implementations, and the existence of dedicated products is itself informative: doing this well requires stream storage, snapshots, subscriptions, and projection management that a general database does not provide.

**Version control systems** are event-sourced: a repository stores commits, and the working tree is a projection. `git checkout` of an old commit is a temporal query, and the pattern's familiarity there is a good intuition pump.

**Chapter 121's payment systems** commonly event-source the ledger while keeping everything else in a conventional model, which is the correct pattern: **event source the aggregate whose history is the product, and nothing else.**

**And the most useful published material is the retrospectives.** A recurring account is a team adopting event sourcing across a whole system, finding schema evolution and the absence of ad hoc querying more painful than expected, and reverting to a conventional model with a good audit log. Those accounts are worth more than the advocacy.

## 58.10 Advantages

- **Complete, trustworthy history by construction,** not as a parallel log that can be incomplete.
- **Temporal queries:** the state at any past moment is a replay.
- **New read models over old data,** answering questions invented after the fact.
- **Debugging by replaying the exact real sequence** that produced a bug.
- **Append-only writes:** no update contention and no lost updates.
- **Business intent is captured,** so the log records why rather than only what.
- **Natural integration,** since events already exist for other services to consume.
- **Corrections are additive,** preserving the record of the error.

## 58.11 Limitations

- **Every query needs a projection.** No ad hoc SQL over current state.
- **Event schemas are permanent** and cannot be migrated, so upcasters accumulate forever.
- **Eventual consistency is inherent,** not a configuration choice.
- **Deletion is structurally hostile,** and GDPR needs crypto-shredding with real consequences.
- **The whole team must understand it,** permanently, including new joiners.
- **Thin tooling** compared with relational databases.
- **Replay time grows with history** and constrains iteration and recovery.
- **Aggregate boundaries become critical,** and getting them wrong is expensive to fix.
- **It is frequently adopted for reasons an audit log would satisfy.**

## 58.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Event sourcing | Complete history, temporal queries, replay | No ad hoc queries; permanent schemas; eventual consistency | A state model plus an audit log |
| Snapshots | Fast aggregate loading | Storage; another thing to invalidate | Full replay per command |
| Larger aggregates | Stronger consistency boundary | Slow replay, more contention | More cross-aggregate coordination |
| Upcasting | Old events readable | Permanent transformation code | Multiple event types handled forever |
| Crypto-shredding | Legal erasure is possible | Shredded events cannot be replayed | No compliant deletion mechanism |
| More projections | Every query optimally served | Each must be built, monitored, rebuilt | Fewer read shapes |
| Parallel replay | Faster rebuilds | Ordering complexity across partitions | Long rebuilds constraining iteration |
| Audit log instead | Most of the history benefit, cheap | Not a source of truth; can have gaps | Full event sourcing cost |

The trade at the centre: **you give up the ability to query and change your data model freely, in exchange for never losing information.** For a ledger that is obviously correct. For a shipment tracking system it is a much closer call, and for most CRUD it is clearly wrong.

## 58.13 Common Mistakes

- **Adopting it for history when an audit log would do.** The most common and most expensive mistake.
- **Applying it system-wide** rather than to the one aggregate whose history is the product.
- **`EntityUpdated` events with field bags,** which give the cost and none of the benefit.
- **Validation inside `apply`,** so old events fail to replay after a rule change.
- **Treating snapshots as authoritative** rather than as a disposable cache.
- **Aggregates with unbounded event counts,** making replay unworkable.
- **No versioning on events from day one,** making evolution impossible later.
- **Deleting upcasters,** so old events become unreadable.
- **Checkpoints committed separately from projection writes,** causing gaps or duplicates.
- **Not measuring replay duration** until a rebuild is needed urgently.
- **No deletion strategy,** discovered when a legal request arrives.
- **Editing events to fix a bug,** which destroys the one property that justified the pattern.
- **Assuming CQRS means event sourcing.** Chapter 57 is a much smaller commitment.

## 58.14 Interview Questions

1. What is event sourcing and what does it fundamentally change?
2. What does it buy that an audit log does not?
3. Why can `apply` never validate?
4. How is concurrency handled without locks?
5. What are snapshots, and why must they not be authoritative?
6. Why is schema evolution the hardest part, and what are the options?
7. How do you satisfy a right-to-erasure request?
8. Why does event sourcing force CQRS?
9. Why does replay duration matter architecturally?
10. When is it the right choice, and when is it clearly wrong?
11. What is the cheaper alternative that satisfies most requirements?

## 58.15 Production Best Practices

- **Ask first whether an audit log, temporal tables, or CDC would satisfy the requirement.** Usually one will.
- **Apply it to the specific aggregate whose history is the product,** never system-wide.
- **Design events as business intents in the past tense,** never as field-bag updates.
- **Version every event from the first one.**
- **Never validate in `apply`.** Validate in command handlers.
- **Use a unique constraint on (aggregate, sequence)** for optimistic concurrency.
- **Keep aggregates bounded** so replay stays fast.
- **Write snapshots asynchronously and treat them as disposable.**
- **Commit projection checkpoints in the same transaction as the projection write.**
- **Make every projection rebuildable, and test rebuilds on a schedule.**
- **Measure replay duration and treat it as an architectural constraint.**
- **Decide the deletion strategy before adoption,** and implement crypto-shredding if personal data is involved.
- **Run sampled reconciliation** between projections and replayed state.
- **Make the event store append-only at the permission level,** so nothing can update or delete.

## 58.16 Summary

Event sourcing stores the sequence of changes as the source of truth and derives current state by replaying them. Nothing is overwritten, so the complete history exists by construction rather than as a parallel log that can have gaps, and every question in Section 58.1 becomes answerable: what the price was at booking, what the status was before it changed, what happened to these 400 shipments, and a question invented today about data captured years ago.

Those benefits are real and they are not free. **Every query needs a projection**, because an event store cannot answer ad hoc questions about current state, so CQRS is not an option but a consequence. **Event schemas are permanent**, because an event written three years ago will be replayed by today's code forever, which means every event type is a public API you can never break and the upcaster chain only grows. **Eventual consistency is inherent** rather than configurable. And **deletion is structurally hostile**, so a legal erasure request requires crypto-shredding, after which those events can never be replayed and any subsequent projection rebuild produces different results than it would have before.

Two disciplines separate implementations that work from ones that do not. **`apply` must never validate**, because it is replaying facts that already happened and rejecting one makes history unreadable; validation belongs in command handlers, which decide what may happen next and are free to change their rules. And **events must capture business intent**, because `ShipmentReroutedToDepot` can be interpreted years later by code that did not exist when it was written, while `ShipmentUpdated` with a bag of changed fields gives you every cost of event sourcing and none of its benefit.

The most important point in the chapter is about when to adopt it at all. **Event sourcing is justified when the history is the product**, as it is for a financial ledger where immutability is a requirement rather than a cost and a correction is legitimately a reversing entry. It is not justified merely because history would occasionally be useful, which describes almost every system.

Section 58.1's five problems are a good test. The dispute, the pricing bug, the regulator's request, and the analytics question all need a complete, trustworthy change history, and **none of them need the event log to be the source of truth.** An append-only audit log written in the same transaction as each change, or change data capture streaming every modification to a warehouse, gives a complete history with no change to the application model, no permanent schemas, no forced CQRS, no replay duration to manage, and no deletion problem. That is what most teams asking about event sourcing actually need, and recognising it is worth more than any implementation detail in this chapter.

## 58.17 Quick Revision Notes

- **Store the changes, derive the state.** Nothing is ever overwritten.
- **Buys:** complete history by construction, temporal queries, new projections over old data, replay debugging, append-only writes.
- **Costs:** no ad hoc queries, **permanent event schemas**, inherent eventual consistency, hostile deletion, thin tooling, team-wide learning curve.
- **`apply` NEVER validates.** It replays facts. Command handlers validate.
- **Concurrency: `UNIQUE (aggregate_id, sequence)`.** A conflict means reload and retry.
- **Snapshots are derived and disposable,** written asynchronously, never authoritative.
- **Schema evolution is the hardest part.** Additive changes, then upcasters (permanent code), then new event types. You cannot migrate the past.
- **Design events as business intents in the past tense.** `EntityUpdated` field bags defeat the purpose.
- **Event sourcing FORCES CQRS.** Every read is a projection.
- **Checkpoint in the same transaction as the projection write.**
- **Rebuild is the PRIMARY operational tool.** Measure replay duration; it constrains everything.
- **Deletion: crypto-shred per subject.** Those events can never be replayed afterward.
- **Adopt only where the HISTORY IS THE PRODUCT.** Otherwise: audit log, temporal tables, or CDC.

## 58.18 Mini Quiz

1. Why can the `apply` method never contain validation?
2. How is concurrent modification prevented without locks?
3. Why is schema evolution harder here than in a relational database?
4. Why must snapshots be disposable?
5. How do you satisfy a right-to-erasure request, and what does it cost?
6. Why does event sourcing force CQRS?
7. What cheaper option satisfies most requirements people adopt event sourcing for?

**Answers**

1. Because `apply` is replaying events that have already happened and are, by definition, facts about the past. If it rejected an event, the aggregate could not be reconstructed at all, and the system would be unable to load its own data. This matters concretely because business rules change: an event emitted two years ago under rules that permitted it may violate today's rules, and if `apply` enforced current rules that aggregate would become permanently unloadable. Validation belongs in the command handler, which decides whether a proposed change is allowed given the current state and today's rules, and which is free to change without invalidating history.

2. Through a unique constraint on the combination of aggregate identifier and sequence number. A command handler loads the aggregate, notes its current version, and attempts to append the next event at version plus one. If two commands run concurrently, both read the same version and both try to append at the same sequence number, so the database rejects the second with a constraint violation. That is optimistic concurrency control: no locks are held during the potentially slow work of loading and validating, and the conflict is detected only at the moment of writing. The correct response to the conflict is to reload the aggregate, which now includes the winning event, re-evaluate the command against the new state, and retry.

3. Because events are immutable and permanent, so you cannot run a migration over them the way you would alter a table. A relational schema change transforms all existing rows into the new shape once, after which only the new shape exists. An event store must keep every event exactly as written, so code today must be able to read events written under every version that has ever existed, forever. The options are to make only additive changes, which covers most cases, to write upcasters that transform old versions on read and can never be deleted, or to introduce new event types handled alongside the old ones. Rewriting the store is possible but destroys the immutability that justified the pattern.

4. Because a snapshot is a cached fold of events, and the events are the only source of truth. Treating it as authoritative means that a bug in snapshot creation, or a change to the aggregate's internal representation, becomes a data corruption problem rather than a cache problem. Keeping them disposable means a snapshot format change is handled by deleting every snapshot and letting them be regenerated, which is trivial, rather than by migrating them, which is not. It also means a failure to write a snapshot must never fail a command, which is why snapshot writing belongs outside the write path, and why the system must remain correct, if slower, with no snapshots at all.

5. By encrypting personal data in the payload with a key held per data subject, then deleting that key when erasure is requested. The events remain in the store with their structure intact, so sequence numbers, projections, and aggregate reconstruction are not disturbed, but the personal fields become permanently undecryptable, which satisfies erasure. The cost is significant and must be understood before adoption: those events can never be fully replayed again, so rebuilding a projection after a deletion produces different results than it would have before, and any projection whose correctness depended on the deleted fields cannot be regenerated. Alternatives such as tombstone events do not satisfy erasure at all, since the data is still present.

6. Because an event store cannot answer questions about current state. It holds a sequence of changes per aggregate, indexed for appending and for reading one stream in order, and there is no table of current values to query and no way to express "all shipments in this depot with this status" without reading everything. Every read therefore requires a projection: a separate, purpose-built read model consuming the event stream and maintaining the shape a query needs. That is exactly Chapter 57's level three, arrived at not as a design choice but as a consequence, which is why the two patterns are so often taught together despite CQRS being independently useful and far cheaper.

7. An append-only audit log written inside the same transaction as each change, recording the before value, the after value, the actor, and the reason, or equivalently change data capture streaming every modification from the database's commit log to a warehouse. Either gives a complete and trustworthy change history covering exactly the questions that motivate most adoptions: what did this look like before, who changed it, when, and what were the values at some past moment. Neither requires the application to change its persistence model, so ad hoc querying still works, schemas can still be migrated, consistency remains strong, there is no replay duration to manage, and deletion is ordinary. The history is not the source of truth, which matters only if immutability itself is the requirement, as it is for a ledger and is not for most systems.

## 58.19 Hands-on Exercise

**Part 1: build a small one.** Implement a shipment aggregate with four event types, a store with the sequence constraint, and command handlers. Confirm current state is derived rather than stored.

**Part 2: prove the concurrency control.** Fire two concurrent commands against one aggregate. Confirm one fails with a constraint violation. Implement reload-and-retry.

**Part 3: break `apply`.** Put validation inside `apply`, then change a business rule. Confirm that older aggregates can no longer be loaded. Move validation to the command handler and confirm it recovers.

**Part 4: evolve a schema.** Add a required field to an event type. Confirm old events fail to deserialise. Write an upcaster and confirm both versions replay.

**Part 5: measure replay.** Generate a million events and time a full projection rebuild. Compute your effective iteration speed for a projection bug fix.

**Part 6: snapshot.** Load an aggregate with 100,000 events and time it. Add snapshots every 100 events and compare. Then delete every snapshot and confirm correctness is unaffected.

**Part 7: shred a subject.** Implement per-subject encryption. Delete a key and confirm the events are unreadable. Rebuild a projection and note precisely how the result differs.

**Part 8: compare the alternative.** Implement the same history requirements with a normal state model plus a transactional audit log. Compare code volume, query flexibility, and which of Section 58.1's five problems each solves.

## 58.20 Further Reading

- Greg Young's talks and writing on event sourcing, including his cautions about scope.
- Martin Fowler's *Event Sourcing* article, and his *Retroactive Event* material on corrections.
- *Implementing Domain-Driven Design*, Vaughn Vernon, on aggregates as consistency and event boundaries.
- *Versioning in an Event Sourced System*, Greg Young. The best treatment of Section 58.5.3.
- Event Store DB's documentation on streams, projections, and subscriptions.
- Published retrospectives from teams who adopted and then reverted, which are more useful than advocacy.
- Chapter 57 of this book for CQRS, which is a much smaller commitment, Chapter 41 for CDC as the cheaper history mechanism, Chapter 55 for event design and versioning, and Chapter 121 for ledgers where this pattern genuinely fits.

---

**Next chapter: Chapter 59, Saga Pattern.** Returning to Chapter 52's distributed transaction problem with the full treatment: how to structure a long-running business process across services, what compensations must guarantee, and how to keep a saga debuggable when it spans a week and eleven systems.
