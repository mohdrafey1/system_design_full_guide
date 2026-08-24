# Chapter 57: CQRS

## 57.1 Problem Statement

The tracking platform's shipment table is serving two jobs badly.

**The write side needs normalisation.** A shipment references a customer, a depot, a carrier, and a service level, each by foreign key, with constraints enforcing every business rule. That model is correct and it is what makes booking safe.

**The read side needs the opposite.** The customer's tracking page shows the shipment, the customer's name, the depot address, the carrier's logo, the service level's description, the last five events, and an estimated delivery window computed from three of those. Rendering it is a six-table join, run 90,000 times per second.

The two requirements pull in opposite directions, and the compromises are visible.

**Denormalised columns were added to the write model** to make reads faster: `customer_name`, `carrier_name`, `depot_city`. They are now stale whenever a customer renames themselves, and Chapter 34's invalidation problem lives inside the schema.

**Twelve indexes exist purely for read patterns,** and they cost 60 percent of write throughput (Chapter 39).

**The read query cannot be optimised further** without denormalising more, and each denormalisation adds another consistency obligation to the write path.

**A reporting requirement arrives** needing shipments grouped by carrier and month with percentile delivery times. On the transactional schema it is a 40-second query that competes with user traffic.

**And search is impossible.** "Find shipments where the recipient name is approximately this" needs an inverted index, and bolting full-text search onto the transactional table degrades write performance further.

**One model cannot be optimal for both.** That is the observation CQRS starts from, and it is correct. What follows is a chapter about how often the cure is worse than the disease.

## 57.2 Why This Problem Exists

**Writes and reads want different shapes.** A write wants normalisation, constraints, and the smallest possible footprint. A read wants exactly the fields the screen needs, pre-joined, pre-aggregated, and indexed for its access pattern.

**They also want different scaling.** Most systems read far more than they write, often by two or three orders of magnitude, so scaling them together wastes capacity on whichever side is not the bottleneck.

**A single model forces a compromise on both,** and the compromise degrades as either side's requirements grow.

**Denormalising into the write model imports the read side's needs into the write side's schema,** which is why the staleness in Section 57.1 appeared.

**And some read requirements cannot be met by a relational model at all,** such as full-text search, graph traversal, or time-series aggregation, so a second store becomes necessary regardless.

## 57.3 Real World Analogy

A library's card catalogue, versus the shelves.

**The shelves are the write model.** Each book has exactly one place, determined by a classification that makes shelving unambiguous and prevents duplication. Adding a book means putting it in its one correct location.

**The catalogue is the read model, and there are several.** One by author, one by subject, one by title, one of new acquisitions. Each is a different arrangement of the same information, built for a different question.

**The catalogues are derived, not authoritative.** If a catalogue card is wrong, you fix it from the shelf, never the other way round. If every catalogue burned, you could rebuild them by walking the shelves; if the shelves burned, the catalogues are worthless.

**Updating a catalogue takes time.** A book shelved this morning may not appear in the subject catalogue until this afternoon, and the librarians accept that because the alternative, updating four catalogues before the book can be shelved, would make shelving unbearably slow.

**And a new question means a new catalogue,** built by walking the shelves once, without disturbing the shelves or the existing catalogues.

**The critical detail: nobody suggests the shelves should also be organised by subject, by author, and by acquisition date simultaneously.** That is obviously impossible. The equivalent suggestion about a database schema gets made constantly.

## 57.4 Simple Explanation

**CQRS means Command Query Responsibility Segregation: use a different model for writing than for reading.**

```
SINGLE MODEL                        CQRS
                                    commands -> WRITE MODEL
   +--------+                                    (normalised,
   | one    | <- writes                           constrained)
   | schema |                                        |
   |        | <- reads                          projection
   +--------+                                        |
                                    queries  <- READ MODEL(S)
Compromised for both.                            (denormalised,
Indexes for reads slow writes.                    per-query shape)
Denormalising for reads adds
consistency obligations.            Each optimal for its job.
                                    Read models are DERIVED and
                                    DISPOSABLE: rebuild from the source.
```

**The levels, which matter enormously because people conflate them:**

| Level | What it means | Cost |
|---|---|---|
| **1. Separate models in code** | Different classes for commands and queries, same database | Almost none. Do this always |
| **2. Separate read schema** | Denormalised tables or views in the same database | Low. Often the right stopping point |
| **3. Separate read store** | A different database, updated asynchronously | Real: eventual consistency, projections, sync |
| **4. CQRS + event sourcing** | Chapter 58's event log as the write model | High. A different system |

**Almost every article about CQRS describes level 3 or 4. Almost every system needs level 1 or 2.**

```
The single most useful sentence about CQRS:

  CQRS does NOT require separate databases, does NOT require
  event sourcing, does NOT require eventual consistency, and
  does NOT require messaging.

  It requires that reads and writes use different models.
  Everything else is an optional escalation.
```

**And the escalation to level 3 buys one thing at one specific price:**

```
BUYS:  read models in whatever shape and store the query needs
       independent scaling of reads and writes
       new read models without touching the write side

PAYS:  eventual consistency, visible to users
       projection code to write, deploy, monitor, and rebuild
       a second store to operate
```

## 57.5 Technical Deep Dive

### 57.5.1 Level 1: separation in code, which everyone should do

No infrastructure change, and it removes most of the pain of a shared model.

```java
// The WRITE model. It exists to enforce invariants, and nothing else.
// It has no getters shaped for a screen.
@Entity
public class Shipment {
    @Id private String id;
    private long customerId;              // an ID, not an embedded object
    private ShipmentStatus status;
    private Instant createdAt;

    // Behaviour, not data access. The model protects its own rules.
    public void markDelivered(Instant at, String signedBy) {
        if (status != OUT_FOR_DELIVERY) {
            throw new IllegalStateTransition(status, DELIVERED);
        }
        this.status = DELIVERED;
        this.deliveredAt = at;
    }
}
```

```java
// The READ model. A flat, screen-shaped DTO with no behaviour and no
// relationship to the entity. Fetched by a query written for this shape.
public record TrackingPageView(
    String  trackingCode,
    String  statusLabel,
    String  customerName,
    String  currentLocation,
    Instant estimatedDelivery,
    List<EventLine> recentEvents) {}
```

```java
// The query bypasses the ORM entirely. One statement, exactly the
// columns needed, no entity graph, no lazy loading, no N+1.
@Repository
public class TrackingQueryRepository {

    public TrackingPageView findByCode(String code) {
        return jdbc.queryForObject("""
            SELECT s.tracking_code, s.status, c.name, d.city, s.eta
            FROM   shipments s
            JOIN   customers c ON c.id = s.customer_id
            JOIN   depots    d ON d.id = s.current_depot_id
            WHERE  s.tracking_code = ?
            """, trackingPageMapper, code);
    }
}
```

**What this alone fixes:** no N+1 from lazy loading, no entities loaded to render a page, no read requirements distorting the entity model, and query optimisation without touching the write side. **It is free and most codebases should do it.**

### 57.5.2 Level 2: a read schema in the same database

Still one database, still one transaction, still no eventual consistency.

```sql
-- A materialised view, refreshed on a schedule. The read shape is
-- explicit and the write schema stays clean.
CREATE MATERIALIZED VIEW tracking_page AS
SELECT s.tracking_code, s.status, s.eta,
       c.name AS customer_name, d.city AS current_city,
       cr.name AS carrier_name
FROM shipments s
JOIN customers c  ON c.id = s.customer_id
JOIN depots d     ON d.id = s.current_depot_id
JOIN carriers cr  ON cr.id = s.carrier_id;

CREATE UNIQUE INDEX ON tracking_page (tracking_code);
REFRESH MATERIALIZED VIEW CONCURRENTLY tracking_page;
```

**Or a denormalised table updated in the same transaction**, which gives strong consistency:

```java
// The read model is updated transactionally with the write.
// Level 2 with NO eventual consistency: the read model is never stale.
@Transactional
public void markDelivered(String id, Instant at, String signedBy) {
    Shipment s = repository.findById(id).orElseThrow();
    s.markDelivered(at, signedBy);

    // Same transaction. Slightly slower writes, zero staleness,
    // and no projection infrastructure at all.
    trackingViewRepository.updateStatus(s.trackingCode(), s.status(), at);
}
```

**This is the level most systems should stop at.** It gives read models shaped for their queries, keeps the write schema clean, and preserves strong consistency and a single transaction. Section 57.1's first four problems are all solved here.

### 57.5.3 Level 3: separate read stores

Necessary when the read requirement cannot be met by the write database at all.

```
Search           -> Elasticsearch (inverted index)
Analytics        -> ClickHouse or a warehouse (columnar)
Graph queries    -> Neo4j
Very high volume -> a read-optimised store scaled independently
Global reads     -> replicas near users (Chapter 47 first)
```

**Section 57.1's search and reporting requirements genuinely need this.** The tracking page does not.

```java
// The projection: consumes events, updates the read store.
// This is the code you now own, deploy, monitor, and must be able to rebuild.
@Component
public class TrackingProjection {

    @KafkaListener(topics = "shipment-events", groupId = "tracking-projection")
    public void on(EventEnvelope e) {
        switch (e.type()) {
            case "shipment.booked"    -> insertView(e);
            case "shipment.scanned"   -> updateLocation(e);
            case "shipment.delivered" -> updateStatus(e);
            case "customer.renamed"   -> updateCustomerNameEverywhere(e);
            default -> { /* not our concern */ }
        }
    }

    private void updateStatus(EventEnvelope e) {
        // Version-guarded (Chapter 55): handles duplicates AND reordering.
        int n = jdbc.update("""
            UPDATE tracking_view SET status = ?, version = ?
            WHERE shipment_id = ? AND version < ?
            """, e.status(), e.version(), e.shipmentId(), e.version());
        if (n == 0) metrics.counter("projection.stale_ignored").increment();
    }
}
```

**That `customer.renamed` case is worth noticing.** A denormalised read model containing a customer's name must be updated when the customer changes their name, which means the projection subscribes to events from a service it does not otherwise care about. **Denormalisation in the read model creates cross-aggregate update obligations**, and forgetting one is how a read model develops permanently wrong data.

**Every projection must be rebuildable:**

```java
// If you cannot rebuild a projection from scratch, you cannot fix
// a projection bug, and you cannot add a field to the read model.
// This capability is not optional.
public void rebuild(String projectionName) {
    readStore.truncate(projectionName);
    eventStore.replayAll(e -> {
        try { projection.apply(e); }
        catch (Exception ex) { deadLetter.record(e, ex); }
    });
    checkpointStore.reset(projectionName);
}
```

**The rebuild capability is the real test of whether you have understood level 3.** A read model that cannot be rebuilt is not derived data, it is a second source of truth that will diverge.

### 57.5.4 The consistency problem, and how to make it liveable

The cost of level 3, and the thing users actually experience.

```
User books a shipment.
Write model committed at t=0.
Projection consumes and updates the read model at t=0.4s.
User's browser requests the tracking page at t=0.2s.
-> 404. The shipment does not exist.

This is Chapter 56's problem and it has the same fixes.
```

**Five techniques, in order of preference:**

**1. Return the result from the command.** The write side already has the data; send it back rather than making the client re-query.

```java
// The command returns a view. The client renders it immediately
// and never queries the read model for data it was just given.
public TrackingPageView book(BookingCommand cmd) {
    Shipment s = handle(cmd);
    return TrackingPageView.from(s);      // no read-model round trip
}
```

**2. Update the critical read model synchronously.** Section 57.5.2's level-2 approach applied selectively: the one view the user will see immediately is transactional; the rest are projections.

**3. Read your own writes via version.** The command returns a version; the client passes it to the query, which waits or falls back.

```java
public View get(String id, long minVersion) {
    View v = readStore.find(id);
    if (v == null || v.version() < minVersion) {
        return writeStore.findAsView(id);      // fall back to the source
    }
    return v;
}
```

**4. Client-side optimism.** Render what the user just submitted, reconcile when the projection catches up.

**5. Be honest in the UI.** "Processing" is better than a 404.

**Technique 1 is the most underused,** and it removes the problem for the most common case at no cost.

### 57.5.5 Monitoring projections

A projection is a piece of infrastructure with its own failure modes, and none of them show up as an error.

| Failure | Symptom | Detection |
|---|---|---|
| **Lag** | Stale reads | Time since the last processed event |
| **Stalled** | Reads permanently stale | Lag exceeding a threshold; alert |
| **Crashed** | Frozen read model | Consumer group liveness |
| **Silent skip** | Some records wrong forever | Divergence check against the source |
| **Poison event** | Blocked from that point | Dead letter depth |
| **Bug** | Wrong data, no error | **Reconciliation** |

```java
// The check that catches silent divergence. Nothing else does.
@Scheduled(cron = "0 */15 * * * *")
public void reconcile() {
    List<String> sample = writeStore.randomIds(1000);
    long mismatches = sample.stream()
        .filter(id -> !Objects.equals(
            View.from(writeStore.find(id)), readStore.find(id)))
        .count();

    metrics.gauge("projection.divergence_rate").set(mismatches / 1000.0);
    if (mismatches > 5) {
        alerts.raise("Projection diverging: " + mismatches + "/1000");
    }
}
```

**Sampled reconciliation is the only mechanism that catches a projection bug,** because a bug produces wrong data rather than an error, and lag metrics look perfectly healthy while the read model is quietly incorrect.

### 57.5.6 When CQRS is wrong

More important than when it is right, because the pattern is over-applied.

| Situation | Verdict |
|---|---|
| CRUD with reads and writes of the same shape | **No.** A shared model is correct |
| Read and write volumes are similar | **No.** The scaling argument does not apply |
| Strong consistency required for reads | Level 1 or 2 only |
| One team, small system | Level 1 |
| **Complex queries slow, from a clean write model** | **Level 2** |
| **Reads need a different store: search, analytics** | **Level 3, for those reads only** |
| Read volume orders of magnitude above writes | Level 3 |
| Read models must be built after the fact | Level 3 with event sourcing |

**The most common mistake is applying level 3 uniformly.** CQRS is per use case, not per system.

```
The tracking platform, done correctly:

  tracking page       -> level 2: denormalised table, same transaction
                         (user-visible, must be immediate)
  booking             -> level 1: separate command and query models
  search              -> level 3: Elasticsearch projection
                         (genuinely needs a different store)
  reporting           -> level 3: warehouse via CDC
                         (genuinely needs columnar)
  admin screens       -> level 1: direct queries, nobody cares

Four different answers in one system, each matched to its need.
```

**And CQRS does not require event sourcing.** They are frequently taught together, which has done real damage, because a team that wants a search index concludes it must rewrite its persistence model as an event log. Chapter 58 is a separate and much larger decision.

## 57.6 Architecture Diagram

```mermaid
graph TB
    C[Commands] --> WM[Write model<br/>normalised, constrained<br/>SOURCE OF TRUTH]
    WM --> DB[(Write database)]

    DB -->|"same transaction"| V1[(tracking_view<br/>LEVEL 2: strongly consistent,<br/>user sees it immediately)]

    DB -->|"CDC / outbox"| S[(Event stream)]
    S --> PR1[Projection] --> ES[(Elasticsearch<br/>LEVEL 3: search)]
    S --> PR2[Projection] --> WH[(Warehouse<br/>LEVEL 3: reporting)]

    Q1[Tracking page query] --> V1
    Q2[Search query] --> ES
    Q3[Report query] --> WH

    RB[Rebuild: truncate + replay<br/>NOT OPTIONAL. It is what<br/>makes read models DERIVED] -.-> PR1
    RC[Sampled reconciliation<br/>the ONLY thing that catches<br/>a projection BUG] -.-> ES
```

```
   commands
      |
  WRITE MODEL  (normalised, constrained) = SOURCE OF TRUTH
      |
      +--- same transaction ---> tracking_view    LEVEL 2
      |                          strongly consistent, no staleness,
      |                          no projection code. The user sees
      |                          this immediately after booking.
      |
      +--- CDC / outbox ---> event stream
                                 |
                          +------+------+
                          |             |
                     projection    projection
                          |             |
                    Elasticsearch   warehouse        LEVEL 3
                    (search needs   (reporting needs
                     an inverted     columnar)
                     index)
                    eventually consistent, and NOBODY IS WATCHING

  Read models are DERIVED and DISPOSABLE:
    truncate + replay must work, or they are a second source of truth
  Sampled reconciliation catches BUGS, which lag metrics never do
```

## 57.7 Request Flow

```mermaid
sequenceDiagram
    participant U as User
    participant C as Command handler
    participant W as Write DB
    participant P as Projection
    participant E as Elasticsearch

    U->>C: book shipment
    C->>W: INSERT shipment + INSERT tracking_view + outbox (ONE tx)
    W-->>C: committed
    C-->>U: 201 with the view (returned from the COMMAND)
    Note over C,U: technique 1: the client renders immediately<br/>and never queries a read model for this

    U->>W: GET /track/TRK9F31
    W-->>U: from tracking_view: STRONGLY CONSISTENT
    Note over U,W: level 2: no staleness, because the user<br/>is looking at this right now

    W->>P: outbox relay -> event
    P->>E: index the document (400 ms later)
    Note over P,E: level 3: eventual, and search results<br/>being 400 ms stale is invisible

    U->>E: search "reyes"
    E-->>U: results
```

1. **The command returns the view,** so the client needs no read-model query for what it just created.
2. **The user-visible read model is written in the same transaction,** so it is never stale.
3. **The stores that genuinely need a different shape are updated asynchronously,** where staleness is invisible.
4. **Different read models sit at different consistency levels,** matched to whether anyone is watching.

## 57.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Write model | Enforces invariants; source of truth | Distorted by read requirements | Keep it normalised; project for reads |
| Read model | Shaped for one query | Treated as a source of truth | Derived and disposable; always rebuildable |
| Level choice | How far to separate | Level 3 applied uniformly | Choose per use case |
| Synchronous view update | Strong consistency where it matters | Everything projected, so users see 404s | Transactional for user-visible views |
| Projection | Builds the read model | Silent bugs, no error | Sampled reconciliation |
| Projection lag | Staleness | Unmonitored | Alert on time since last event |
| Checkpoint | Resume position | Lost, so events are reprocessed or skipped | Durable, updated with the write |
| Rebuild capability | Makes read models derived | Absent, so bugs are unfixable | Truncate and replay, tested |
| Version guard | Duplicates and reordering | Absent, so stale events overwrite | `WHERE version < ?` |
| Cross-aggregate updates | Denormalised fields elsewhere | Missed, so data is permanently wrong | Subscribe to every source of every field |
| Command return value | Removes read-your-writes issues | Client re-queries instead | Return the view from the command |

## 57.9 Production Example

**Nearly every system with a search feature is doing level 3 CQRS** without calling it that: a transactional database as the source of truth and Elasticsearch as a projection updated asynchronously. Recognising the tracking page and the search index as two read models of one write model is more useful than treating search as a special case.

**Amazon's product pages** are the classic large-scale example: the page a customer sees is assembled from denormalised, pre-computed read models rather than joined at request time from the transactional systems that own price, inventory, and reviews.

**Greg Young**, who named CQRS, has spent years correcting the misconception that it implies event sourcing and separate databases. His consistent message is that CQRS is a small pattern about using different models, and that everything else is an independent decision. It is worth taking seriously, because the conflation causes teams to adopt far more than they need.

**Materialised views in every large relational deployment** are level 2 CQRS, and they are how most teams first meet the pattern without the vocabulary.

**And the honest counter-example:** many teams have adopted full CQRS with event sourcing and separate stores for CRUD applications, and the published retrospectives converge on the same conclusion, that the complexity was not repaid and level 2 would have been sufficient.

## 57.10 Advantages

- **Each model is optimal for its job,** with no compromise between normalisation and query shape.
- **Reads and writes scale independently,** which matters when the ratio is extreme.
- **Read models can live in the right store:** search, columnar, graph.
- **New read models cost nothing to the write side,** and can be added later by replaying.
- **Simpler code on both sides,** since neither carries the other's concerns.
- **Read models are disposable,** so a bug is fixed by rebuilding rather than by migrating.
- **Query optimisation stops affecting write performance.**

## 57.11 Limitations

- **Level 3 introduces eventual consistency,** which is user-visible.
- **Projections are infrastructure** to write, deploy, monitor, and rebuild.
- **Projection bugs are silent,** producing wrong data with no error.
- **Denormalised read models create cross-aggregate update obligations.**
- **More moving parts:** a second store, a stream, checkpoints, replay tooling.
- **Debugging spans two models,** so "why is this wrong" has two possible answers.
- **Rebuild time grows with history** and must be planned for.
- **It is heavily over-applied,** and the cost lands on systems that needed level 1.

## 57.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Level 1 (code separation) | No N+1; read needs stop distorting entities | Almost none | Entities loaded to render pages |
| Level 2 (read schema, same DB) | Read-shaped queries, strong consistency | Slightly slower writes; storage | Complex joins on every read |
| Level 3 (separate store) | The right store per query; independent scaling | Eventual consistency; projections | Read requirements the write DB cannot meet |
| Synchronous view update | No staleness where users look | Write latency; the view is coupled | Users seeing missing data |
| Async projection | Writes unaffected; independent scaling | Staleness; projection infrastructure | Write throughput reduced by read work |
| Rebuildable projections | Bugs fixed by replay; new fields easy | Requires retained events | Read models that are a second truth |
| Sampled reconciliation | Silent divergence is detected | Ongoing cost | Wrong read data, indefinitely |
| Command returns a view | Read-your-writes solved for free | The command knows the view shape | Clients querying a possibly-stale model |

The trade at the centre: **each level buys optimisation and pays in consistency and machinery.** The mistake is treating it as one decision for the whole system, when it is a decision per use case with four available answers.

## 57.13 Common Mistakes

- **Jumping to level 3 for everything** when level 2 would serve.
- **Believing CQRS requires event sourcing.** It does not.
- **Believing CQRS requires separate databases.** It does not.
- **Making user-visible read models eventually consistent** when they need not be.
- **Projections that cannot be rebuilt,** which makes bugs unfixable.
- **No reconciliation,** so projection bugs are found by customers.
- **Missing cross-aggregate updates,** leaving permanently wrong denormalised fields.
- **Writing to a read model directly,** creating a second source of truth.
- **No version guard,** so duplicate or reordered events corrupt the view.
- **Not returning the result from the command,** forcing an immediate query against a stale model.
- **Applying it to CRUD,** where a shared model is genuinely correct.
- **Monitoring lag but not correctness,** which misses the failures that matter most.

## 57.14 Interview Questions

1. What is CQRS, and what does it not require?
2. Describe the levels of separation and where most systems should stop.
3. When is a separate read store genuinely necessary?
4. How do you handle a user reading immediately after writing?
5. Why must projections be rebuildable?
6. How do you detect a projection bug, and why is lag monitoring insufficient?
7. What obligation does a denormalised field in a read model create?
8. Why is CQRS a per-use-case decision rather than a system-wide one?
9. When is CQRS wrong?
10. How do you handle duplicate and out-of-order events in a projection?
11. What is the relationship between CQRS and event sourcing?

## 57.15 Production Best Practices

- **Do level 1 everywhere:** separate command models from query DTOs, and query with SQL rather than entities.
- **Prefer level 2** for read-shaping. It solves most problems with no eventual consistency.
- **Escalate to level 3 only where the read genuinely needs a different store,** and only for those reads.
- **Update user-visible read models synchronously** in the same transaction.
- **Return the resulting view from the command,** removing the read-your-writes case entirely.
- **Make every projection rebuildable,** and test the rebuild on a schedule.
- **Version-guard every projection update.**
- **Run sampled reconciliation** and alert on divergence.
- **Alert on projection lag in time,** not only on consumer lag in records.
- **Subscribe to every source of every denormalised field,** and document the mapping.
- **Never write to a read model outside its projection.**
- **Measure rebuild duration** and keep it within your recovery expectations.

## 57.16 Summary

CQRS starts from a correct observation: a single model cannot be optimal for both writing and reading. Writes want normalisation and constraints; reads want exactly the fields a screen needs, pre-joined and indexed for one access pattern. Section 57.1 is what the compromise looks like, with denormalised columns bringing staleness into the write schema and twelve read-oriented indexes costing most of the write throughput.

**What CQRS actually requires is that reads and writes use different models. Nothing else.** It does not require event sourcing, separate databases, message brokers, or eventual consistency, and the persistent conflation of CQRS with all four has caused teams to adopt an enormous amount of machinery to solve a problem that a well-shaped query would have solved.

The useful framing is four levels. **Level 1 is separating the models in code**: an entity that enforces invariants, a flat DTO shaped for the screen, and a query written directly rather than assembled from an object graph. It costs nothing, removes N+1 problems, and stops read requirements distorting the write model. Every codebase should do it. **Level 2 adds a read-shaped schema in the same database**, as a materialised view or a denormalised table updated in the same transaction, which gives read-optimised queries with strong consistency and no projection infrastructure at all. **Most systems should stop here**, and Section 57.1's first four problems are entirely solved at this level.

**Level 3, a separate read store updated asynchronously, is justified when the read genuinely cannot be served by the write database**: full-text search needs an inverted index, analytics needs columnar storage, and neither can be bolted onto a transactional schema without harming it. That is a real requirement and level 3 is the right answer for it. It is the wrong answer for a tracking page, and the decision is per use case rather than per system, which is why one platform can correctly run all four levels simultaneously.

Two operational points determine whether level 3 stays healthy. **Projections must be rebuildable**, because a read model you cannot truncate and replay is not derived data, it is a second source of truth that will drift and cannot be fixed. And **sampled reconciliation against the write model is the only thing that catches a projection bug**, since a bug produces wrong data rather than an error and every lag metric looks perfectly healthy while the read model is quietly incorrect.

Finally, the technique that removes the most user-visible pain for the least effort: **return the view from the command.** The write side already has the data, so sending it back means the client renders immediately and never queries a possibly-stale read model for something it just created. Combined with keeping user-visible views transactional, it eliminates almost the entire read-your-writes problem that makes eventual consistency feel broken.

## 57.17 Quick Revision Notes

- **CQRS = different models for reads and writes. That is all it requires.**
- **It does NOT require event sourcing, separate databases, messaging, or eventual consistency.**
- **Four levels:** (1) code separation, (2) read schema in the same DB, (3) separate read store, (4) plus event sourcing.
- **Level 1: do it everywhere.** Entity for writes, flat DTO plus direct SQL for reads. Kills N+1.
- **Level 2: where most systems should stop.** Materialised view or a table updated in the same transaction. **Strongly consistent.**
- **Level 3: only when the read needs a DIFFERENT STORE** (search, columnar, graph).
- **Decide per use case, not per system.** One platform can run all four levels.
- **Read models are DERIVED and DISPOSABLE.** If you cannot truncate and replay, it is a second source of truth.
- **Return the view from the command** to remove read-your-writes for free.
- **Keep user-visible views transactional.** Project only what nobody is watching.
- **Version-guard projection updates** (`WHERE version < ?`) for duplicates and reordering.
- **Sampled reconciliation is the ONLY thing that catches projection bugs.** Lag looks healthy while data is wrong.
- **A denormalised field means subscribing to every source of that field.**

## 57.18 Mini Quiz

1. What does CQRS actually require, and what is commonly and wrongly attached to it?
2. Which level should most systems stop at, and why?
3. When is a separate read store genuinely necessary?
4. Why must a projection be rebuildable?
5. Why does monitoring projection lag not catch projection bugs?
6. How do you remove the read-your-writes problem almost entirely?
7. What obligation does a customer name in a shipment read model create?

**Answers**

1. It requires only that the model used for writing differs from the model used for reading, so that each can be shaped for its own purpose rather than compromising between normalisation and query convenience. Commonly and wrongly attached to it are event sourcing, separate databases, message brokers, and eventual consistency, none of which are implied. You can practise CQRS with a single database, a single transaction, and strong consistency by simply querying with statements shaped for the screen rather than loading entities. The conflation matters because teams that need a faster query conclude they must rewrite their persistence as an event log, which is a vastly larger and usually unnecessary commitment.

2. Level 2, a read-shaped schema inside the same database, either as a materialised view or as a denormalised table updated within the same transaction as the write. It gives the main benefit, queries that read exactly what a screen needs without joining six tables, while keeping the write schema clean and normalised. Crucially it preserves strong consistency and a single transaction, so there is no staleness, no projection code, no second store, and no eventual-consistency surface for users to encounter. The cost is a slightly slower write and some duplicated storage, which is almost always a better trade than the operational weight of asynchronous projections.

3. When the query cannot be served efficiently by a relational store regardless of how the schema is shaped. Full-text search with relevance ranking and fuzzy matching needs an inverted index, which is a fundamentally different data structure. Analytical aggregation over hundreds of millions of rows needs columnar storage and vectorised execution. Traversals many hops deep need a graph engine. In each case the requirement is a different storage engine rather than a different table layout, so the read model must live elsewhere and be kept up to date asynchronously. Volume can also justify it, when reads exceed writes by orders of magnitude and need to scale independently, though read replicas should be tried first.

4. Because that capability is what makes it derived data rather than a second source of truth. Projections contain bugs, and a bug means some records in the read model are wrong; the only clean fix is to correct the code, discard the read model, and rebuild it from the events or the write model. The same capability is what allows a new field to be added to a read model, since existing records need populating from history. If a projection cannot be rebuilt, then every bug becomes a bespoke data migration, every schema addition becomes a backfill script, and the read model gradually accumulates corrections that exist nowhere else, at which point it has quietly become authoritative.

5. Because a bug does not produce an error, a delay, or any signal that a lag metric measures. The projection consumes every event promptly, commits its checkpoint, and reports zero lag while writing incorrect values, skipping a branch it should have handled, or failing to apply an update it did not recognise. From the outside everything is healthy. The only way to detect it is to compare the read model against the write model directly, sampling a set of records periodically and computing what the projection should have produced, then alerting when the mismatch rate exceeds a small threshold. That check catches bugs, missed event types, and forgotten cross-aggregate updates, none of which any other instrumentation surfaces.

6. By returning the resulting view directly from the command rather than having the client issue a follow-up query. The write side has just produced the data, so it can construct exactly the representation the client needs and include it in the response, and the client renders immediately without ever consulting a read model that may not have caught up. This covers the overwhelmingly common case, which is a user looking at the thing they just created. For the remaining cases, keeping the specific read model the user will land on updated inside the same transaction removes the staleness entirely, leaving asynchronous projection only for models nobody is watching in real time.

7. It obliges the projection to subscribe to every event that can change a customer's name, not only to shipment events. The read model holds a copy of a value owned by a different aggregate, so when a customer is renamed, every shipment view containing the old name becomes wrong and stays wrong until something updates it. That means consuming `customer.renamed` and issuing a potentially large update across many rows, which is work the projection must be designed for. Each denormalised field imported from elsewhere adds one of these obligations, and forgetting one produces data that is permanently incorrect with no error, which is precisely what sampled reconciliation exists to catch.

## 57.19 Hands-on Exercise

**Part 1: measure level 1.** Take an endpoint that loads entities to render a page. Record its query count and latency. Rewrite it as a flat DTO with one direct query and compare.

**Part 2: try level 2.** Build a denormalised read table updated in the same transaction as the write. Measure read latency against the six-table join and write latency against the original.

**Part 3: feel the staleness.** Convert that table to an asynchronous projection. Write and immediately read in a loop, counting misses. Then return the view from the command and confirm the count is zero.

**Part 4: build a projection bug.** Deliberately mishandle one event type. Confirm lag remains zero and no error is raised. Add sampled reconciliation and confirm it is detected.

**Part 5: rebuild.** Truncate a projection and replay the full history. Time it. Then add a field to the read model and rebuild to populate it.

**Part 6: miss a cross-aggregate update.** Denormalise a customer name and rename a customer without handling the event. Find the stale rows. Add the subscription and rebuild.

**Part 7: reorder and duplicate.** Deliver projection events out of order and twice. Observe corruption with a naive update. Add a version guard and confirm correctness.

**Part 8: choose per use case.** For one real system, classify every read into the four levels and justify each. Count how many genuinely need level 3.

## 57.20 Further Reading

- Greg Young's writing and talks on CQRS, particularly his corrections about what it does not require.
- Martin Fowler's *CQRS* article, which is short and explicitly cautions against over-application.
- *Implementing Domain-Driven Design*, Vaughn Vernon, on read models and projections.
- Microsoft's CQRS pattern documentation, for the levels laid out explicitly.
- Debezium and Kafka Connect documentation, for building projections from change data capture.
- Chapter 47 of this book for read replicas, which solve the scaling case without CQRS, Chapter 55 for the event mechanics projections rely on, Chapter 56 for the architectural context, and Chapter 58 for event sourcing, which is a separate decision.

---

**Next chapter: Chapter 58, Event Sourcing.** The largest commitment in this group: storing the sequence of changes rather than the current state, what that genuinely buys, and why it is the pattern most often adopted for reasons that do not survive contact with production.
