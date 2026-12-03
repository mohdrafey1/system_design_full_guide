# Chapter 130: Data Layer Comparisons

This chapter consolidates the four data-layer decisions that come up in almost every design: SQL or NoSQL, Redis or Memcached, strong or eventual consistency, and leader-follower or leaderless replication. Each comparison already appears inside its own chapter's Trade-offs section, next to the mechanism that explains it. What this chapter adds is the side-by-side view, the decision procedure, and the interactions between the four, because in a real design they are not independent: choosing Cassandra has already chosen leaderless replication and tunable consistency for you. **Use it in two ways.** Before an interview or a design review, read Section 130.1 and the decision guidance in each section, then the quick reference in Section 130.8. When you are actually deciding, go to the relevant section, find the row in the table that your workload is extreme on, and follow the chapter reference back to the mechanism before committing.

## 130.1 How to Read a Comparison

Every comparison in this part of the book follows the same method, and the method matters more than any single table.

**Most rows in a comparison table do not decide anything.** Two options will differ on a dozen properties, and for any given workload ten of those differences are irrelevant. The skill is finding the one or two rows where your workload is extreme, because that is where the choice is made.

```
THE FOUR QUESTIONS, ASKED OF EVERY DATA-LAYER CHOICE

1. What is the access pattern?      known and stable, or still changing?
2. What must never be wrong?         money, inventory, uniqueness, ordering
3. What breaks first at 10x?         writes, reads, memory, connections
4. What happens when a node dies?    who notices, what is lost, how long
```

**Apply Chapter 9's removal test to each option.** Do not ask "what does this give me", ask "if I remove it, what do I lose and what do I gain". The answer usually shows that one option's advantage is something your workload never needed, and the other option's cost is something you cannot avoid paying.

**And distrust any comparison that has a winner.** Every option in this chapter is the default for some workload and a mistake for another. A table where one column wins every row is describing the author's preference, not the trade.

| Comparison | The row that usually decides it | Chapter |
|---|---|---|
| SQL vs NoSQL | Are the access patterns known up front and stable? | 37, 38 |
| Redis vs Memcached | Do you need anything beyond get and set of opaque values? | 35, 36 |
| Strong vs Eventual | What does a stale read cost, in money or trust? | 18, 19 |
| Leader-Follower vs Leaderless | Do you need a single total order of writes? | 44, 46 |

## 130.2 SQL vs NoSQL

### 130.2.1 The one-line answer

**A relational database does expensive work on your behalf to make a class of bugs impossible. NoSQL is faster at scale precisely because it declines to do some of that work, and you must decide whether you can afford to do it yourself.**

Chapter 38's summary is the shortest correct version: **NoSQL trades the ability to ask new questions for the ability to answer known questions at scale.**

### 130.2.2 The comparison

| Property | SQL (PostgreSQL, MySQL) | NoSQL (Cassandra, DynamoDB, MongoDB) |
|---|---|---|
| Data model | Tables, rows, relations | Key-value, document, wide-column, or graph |
| Schema | Enforced by the database | Enforced by your application, or not at all |
| Query flexibility | **Any question, via the planner** | Only the questions the model was built for |
| Joins | Native | None; denormalise instead |
| Transactions | Multi-row, multi-table ACID (Ch 16) | Single item or partition; multi-item is limited or costly |
| Constraints | Unique, foreign key, check | Per key at most; no foreign keys |
| Write scaling | Vertical, then sharding (Ch 42) with effort | **Horizontal by design** |
| Read scaling | Replicas (Ch 47), caching (Ch 33) | Partitioning plus replicas, built in |
| Consistency default | Strong on the primary | Often eventual, tunable (Ch 18, 46) |
| Schema change | Migration (Ch 37.5.7) | Write new shapes; old shapes persist |
| Storage engine | Usually B-tree: balanced reads and writes | Often LSM: very fast writes, read amplification |
| Operational maturity | Decades of tooling | Varies widely by product |
| Failure that hurts most | Write ceiling on one primary | A query nobody anticipated |

### 130.2.3 "NoSQL" is four different things

**NoSQL is a negation, not a category.** Advice that applies to a document store is often wrong for a wide-column store. Chapter 38.5.5's table is the one to keep:

| | Relational | Key-value | Document | Wide-column | Graph |
|---|---|---|---|---|---|
| Query flexibility | **Highest** | Lowest | Medium | Low | High for traversals |
| Ad hoc queries | Yes | No | Limited | **No** | Yes |
| Horizontal writes | Hard | **Trivial** | Good | **Trivial** | Hard |
| Joins | Yes | No | No, embed instead | No | Native |
| Multi-record transactions | Yes | Limited | Yes, costlier | Limited | Yes |
| Unique constraints | Yes | Per key only | Per collection | **No** | Yes |
| Access patterns known upfront | No | **Yes** | Mostly | **Absolutely** | No |
| Typical product | PostgreSQL | DynamoDB, Redis | MongoDB | Cassandra, Bigtable | Neo4j |
| Natural workload | Business records | Lookups by id | Variable-shape aggregates | Time-series, append-heavy | Relationships as data |

### 130.2.4 Decision guidance

**The rule that decides most real cases:** if you cannot list your access patterns today and be confident they will not change much, choose relational. The flexibility of a query planner is worth more than the scaling you probably do not need yet.

```mermaid
graph TD
    A[New data store needed] --> B{Invariants across records?<br/>money, uniqueness, inventory}
    B -->|yes| SQL[Relational]
    B -->|no| C{Access patterns known<br/>and stable?}
    C -->|no| SQL
    C -->|yes| D{Write volume beyond<br/>one large primary?}
    D -->|no| E{Shape varies per record?}
    E -->|no| SQL
    E -->|yes| DOC[Document store<br/>or JSONB in PostgreSQL]
    D -->|yes| F{Access by key<br/>plus a range?}
    F -->|yes| WC[Wide-column<br/>Cassandra, Bigtable]
    F -->|exact key only| KV[Key-value<br/>DynamoDB]
    C -->|relationships are the query| G[Graph]
```

```
                      new data store needed
                               |
          invariants across records? (money, uniqueness, stock)
                 yes /                     \ no
               RELATIONAL           access patterns known and stable?
                                      no /           \ yes
                                 RELATIONAL    writes beyond one large primary?
                                                 no /               \ yes
                                      shape varies per record?    access by key + range?
                                       no /        \ yes            yes /       \ key only
                                 RELATIONAL   DOCUMENT or       WIDE-COLUMN    KEY-VALUE
                                              PostgreSQL JSONB  (Cassandra)    (DynamoDB)

  relationships ARE the query (fraud rings, recommendations) -> GRAPH
```

**Three refinements that change the answer:**

- **PostgreSQL's `JSONB` covers most "flexible schema" needs** without giving up transactions. Team A's carrier payloads in Chapter 38 were a genuine document workload, but a `JSONB` column on a relational row would also have worked, and the choice between them was close.
- **"We need scale" is usually wrong about which scale.** Chapter 22's guidance applies: a single well-indexed PostgreSQL primary on a large instance handles tens of thousands of writes per second. Check Chapter 77's sizing arithmetic before migrating for throughput.
- **Polyglot persistence is normal.** The question is rarely "which database for the system" and almost always "which database for this dataset".

### 130.2.5 The tracking platform, dataset by dataset

| Dataset | Store | Why | The row that decided |
|---|---|---|---|
| Bookings, billing, invoices | **PostgreSQL** | Money; one invoice per shipment must be a unique constraint | Invariants across records |
| Shipments (current state) | **PostgreSQL** | Joined to customers, bookings, warehouses; ad hoc ops queries | Patterns still changing |
| Scan events (14 billion) | **Cassandra** | Append-heavy, always read by shipment, write volume beyond one leader | Writes beyond one primary, key plus range |
| Carrier raw payloads | **Document store** or `JSONB` | Every carrier sends a different shape | Shape varies per record |
| Tracking code lookup cache | **Redis** | Exact key lookup, rebuilt from PostgreSQL | Key only, re-derivable |
| Route network between depots | Relational, or graph if traversals grow | Shortest-path queries across depots | Relationships are the query |

The scan event table shows what "the query is the table" means in a wide-column store:

```sql
-- Cassandra CQL. Partition by shipment, cluster by time, so the one
-- query the system runs ("all events for this shipment, newest first")
-- is a single-partition sequential read.
CREATE TABLE scan_events_by_shipment (
    shipment_id   uuid,
    scanned_at    timestamp,
    event_id      timeuuid,
    depot_code    text,
    status        text,
    PRIMARY KEY ((shipment_id), scanned_at, event_id)
) WITH CLUSTERING ORDER BY (scanned_at DESC, event_id DESC);

-- A new question ("all events at depot LHR-04 today") needs a NEW
-- table keyed by depot and day, written alongside this one.
-- That is the cost Section 130.2.1 named.
```

And the billing table shows what the relational side is buying:

```sql
-- PostgreSQL. The invariant Team B lost in Chapter 38 is one line here,
-- and it holds under every concurrent writer, forever.
CREATE TABLE invoices (
    id            bigserial PRIMARY KEY,
    shipment_id   bigint NOT NULL REFERENCES shipments(id),
    customer_id   bigint NOT NULL REFERENCES customers(id),
    amount_minor  bigint NOT NULL CHECK (amount_minor >= 0),
    currency      char(3) NOT NULL,
    created_at    timestamptz NOT NULL DEFAULT now(),
    CONSTRAINT one_invoice_per_shipment UNIQUE (shipment_id)
);
```

### 130.2.6 Wrong reasons, both directions

| Wrong reason for NoSQL | Why it is wrong |
|---|---|
| "It scales" | So does PostgreSQL, far further than most systems need (Ch 22) |
| "Schemaless is faster to change" | The schema moved into code, unversioned (Ch 38.1, Team B) |
| "Joins are slow" | Missing indexes are slow; joins on indexed keys are cheap (Ch 39, 40) |
| "Everyone at big companies uses it" | They also run large relational fleets for anything with money in it |

| Wrong reason for SQL | Why it is wrong |
|---|---|
| "We might need ad hoc queries" on a pure append log | Ship the log to a warehouse for analytics; keep the hot path simple |
| "Transactions" for single-item writes | Single-item writes are atomic in nearly every store |
| "We know PostgreSQL" at 500,000 writes per second | Sharding PostgreSQL yourself is a larger project than adopting a store built for it |

**The removal test, stated once:** remove the relational database and you lose constraints, transactions, and the ability to answer a question you did not plan for. Remove the NoSQL store and you lose horizontal write scaling and predictable latency at volume. **Ask which loss your workload would notice first.**

## 130.3 Redis vs Memcached

### 130.3.1 The one-line answer

**Memcached is faster and simpler because it does less, and every "less" is something you must either not need or build yourself. Redis is a data structure server that happens to make an excellent cache.**

The clearest illustration from Chapter 36: Memcached moves the work to the client, Redis keeps it on the server.

### 130.3.2 The comparison

| Property | Redis | Memcached |
|---|---|---|
| Values | **Strings, hashes, lists, sets, sorted sets, streams, bitmaps, HyperLogLog** | Opaque blobs only |
| Threading | Single-threaded command execution (I/O threads optional) | **Multi-threaded** |
| Atomic operations | `INCR`, `HINCRBY`, `ZADD`, Lua scripts, `MULTI` | `incr`, `decr`, `cas` |
| Persistence | RDB snapshots, AOF (Ch 35.5.4) | **None, by design** |
| Replication | Asynchronous replicas, Sentinel failover | None |
| Clustering | Redis Cluster, 16,384 hash slots | Client-side consistent hashing (Ch 50) |
| Memory management | Allocator (jemalloc), fragmentation possible | **Slab allocator, predictable, 10 to 15 percent internal waste** |
| Eviction policies | Eight, including LRU, LFU, TTL-based, `noeviction` | LRU per slab class |
| Pub/sub | Yes | No |
| Max value size | 512 MB | 1 MB by default |
| Key enumeration | `SCAN` | None |
| Multi-core use per process | Limited; run several instances or Cluster | **Native** |
| Failure on restart | Warm if persistence enabled | **Cold cache, always** |
| Typical role | Cache, rate limiter, lock, queue, leaderboard, session store | Pure look-aside cache |

### 130.3.3 The decisive row

**Do you need anything beyond get and set of an opaque value?** If yes, Redis. That covers counters without races, sorted leaderboards, rate limiters (Chapter 62's Lua scripts), distributed locks (Chapter 51), session stores that must survive a restart, and invalidation broadcast (Chapter 34).

The same counter in both, which is the whole comparison in miniature:

```
# Redis: one round trip, atomic on the server, no retry loop.
INCR depot:LHR-04:scans_today
(integer) 18442

# Memcached: optimistic concurrency, a retry per conflict.
gets depot:LHR-04:scans_today      -> VALUE ... 18441, cas token 5721
cas  depot:LHR-04:scans_today 0 0 5 5721
18442                              -> EXISTS   (someone else won; retry)
gets depot:LHR-04:scans_today      -> 18442, cas token 5722
cas  ...5722 ... 18443             -> STORED
```

(Memcached does have a native `incr` for plain integers, so this exact case is fine in both. The `cas` loop is what every non-trivial modification looks like, such as appending to a list or updating one field of a cached object.)

### 130.3.4 Where Memcached still wins

**Memcached is the better choice when all four hold:**

```
1. The data is a pure cache: every value can be re-derived from a database.
2. Values are opaque blobs: rendered fragments, serialised objects.
3. You need many cores per node for very high request rates on large nodes.
4. You want nothing to operate: no persistence, no replication, no failover.
```

**Meta's published Memcache work** ("Scaling Memcache at Facebook", NSDI 2013) is the canonical example: an enormous look-aside cache tier where each node is simple and independent, and the hard problems (invalidation, regional consistency, thundering herds via leases) are solved in the client and routing layer rather than in the server. That design choice is only possible because Memcached does so little.

### 130.3.5 Decision guidance

```mermaid
graph TD
    A[Need an in-memory store] --> B{Is every value re-derivable<br/>from a source of truth?}
    B -->|no: sessions, locks,<br/>rate limits, queues| R[Redis]
    B -->|yes| C{Need structures, atomic ops,<br/>or pub/sub?}
    C -->|yes| R
    C -->|no| D{Very high QPS per node<br/>on many cores, and want<br/>zero operational surface?}
    D -->|yes| M[Memcached]
    D -->|no| R2[Redis, for one tool<br/>across the team]
```

```
  need an in-memory store
          |
  every value re-derivable from a source of truth?
     no  -> REDIS  (sessions, locks, rate limits, queues need it)
     yes -> need data structures, atomic ops, or pub/sub?
              yes -> REDIS
              no  -> very high QPS on many cores AND want nothing to operate?
                       yes -> MEMCACHED
                       no  -> REDIS (one tool the team already runs)
```

**The common case:** most teams choose Redis even for pure caching, because they need it anyway for something else and one tool is cheaper to operate than two. That is a legitimate reason. The mistake is the opposite drift, described in Chapter 35: **Redis starts as a cache, accumulates sessions, locks, and queues, and becomes an unreplicated system of record without anyone deciding it should be one.**

### 130.3.6 The trap in each

| Trap | Redis | Memcached |
|---|---|---|
| Hidden dependency | Becomes a database by accretion | Rarely; it cannot hold anything clever |
| Latency cliff | One slow command (`KEYS`, large `DEL`, long Lua) blocks everything | Slab calcification: memory stuck in the wrong size class |
| Data loss | `appendfsync everysec` loses up to 1 s; async replica loses lag on failover | Every restart is total loss, which is the contract |
| Memory surprise | Fork for RDB/AOF rewrite can double memory | None |
| Scaling surprise | One core per shard; hot keys pin one core | Clients disagreeing about the ring |

## 130.4 Strong vs Eventual Consistency

### 130.4.1 The one-line answer

**Strong consistency means every read sees the latest acknowledged write, as if there were one copy. Eventual consistency means replicas converge if writes stop, with no promise about what a read sees in the meantime.** Between them sits a spectrum of models, and the useful ones for applications are in the middle.

### 130.4.2 The spectrum

| Model | Guarantee | Cost | Chapter |
|---|---|---|---|
| **Linearizable** | One copy, real-time order; a read after a write's acknowledgement sees it | Consensus or single leader; a round trip on reads | 19 |
| Sequential | One total order all clients agree on, not tied to real time | Total order broadcast | 19 |
| **Causal** | Effects never seen before their causes | Dependency tracking (vector clocks, causal partitioning) | 18 |
| **Read-your-writes** | You see your own writes | Version token or sticky routing | 18 |
| **Monotonic reads** | You never see time go backwards | Same replica, or a version floor | 18 |
| Bounded staleness | At most T seconds or K versions behind | Lag measurement plus fallback | 18 |
| **Eventual** | Converges when writes stop | Cheapest; anomalies visible | 18 |

**The session guarantees are the cheapest items in Chapter 18 and the ones whose absence generates the most support tickets.** Read-your-writes plus monotonic reads remove most of what users perceive as "the system is broken", at a fraction of the cost of linearizability.

### 130.4.3 The comparison

| Property | Strong (linearizable) | Eventual |
|---|---|---|
| Read sees latest write | **Always** | Not guaranteed |
| Latency | Quorum or leader round trip on every operation | **Local replica** |
| Availability under partition | Minority side unavailable (CAP: CP, Ch 14) | **Every side keeps serving** (AP) |
| Latency without partition | Higher (PACELC: EC, Ch 15) | **Lower** (EL) |
| Cross-region writes | One region's round trip per write | Local writes everywhere |
| Conflicts | Impossible by construction | Must be detected and resolved (LWW, siblings, CRDTs) |
| Application complexity | **Low** | High: staleness handling, idempotency, merge logic |
| Correct for | Money, inventory, uniqueness, locks, leader election | Feeds, counters, analytics, caches, presence, search |
| Typical system | etcd, ZooKeeper, Spanner, PostgreSQL primary | Cassandra at `ONE`, DNS, CDN, read replicas |

### 130.4.4 Decision guidance: per operation, not per system

**The most important point in this section: consistency is chosen per operation, not per database.** One application needs both, and choosing one level for everything means either paying for strong consistency where nobody needs it or accepting anomalies where they cost money.

```
ASK OF EACH OPERATION:  what does a stale read cost?

  money moves, stock decrements,     -> STRONG
  a unique thing is claimed,            (primary, quorum, or consensus)
  a lock or lease is taken

  the user just wrote it             -> READ-YOUR-WRITES
  and will look for it immediately      (version token, read from primary briefly)

  it must not go backwards           -> MONOTONIC READS
  (a status, a progress bar)            (pin to a replica, or a version floor)

  stale for seconds is invisible     -> EVENTUAL
  (counts, feeds, search, analytics)    (any replica, any cache)
```

```mermaid
graph TD
    A[An operation] --> B{Does a stale or lost<br/>write cost money or<br/>break an invariant?}
    B -->|yes| S[Strong:<br/>primary, quorum, consensus]
    B -->|no| C{Did this user<br/>just write it?}
    C -->|yes| RYW[Read-your-writes:<br/>version token]
    C -->|no| D{Would going backwards<br/>be visible?}
    D -->|yes| MR[Monotonic reads:<br/>sticky replica or version floor]
    D -->|no| E[Eventual:<br/>any replica or cache]
```

### 130.4.5 The tracking platform, operation by operation

| Operation | Model | Mechanism | Cost of getting it wrong |
|---|---|---|---|
| Charge a booking | **Strong** | PostgreSQL primary, idempotency key (Ch 20) | Double charge |
| Reserve the last warehouse slot | **Strong** | Row lock or conditional update on the primary | Overbooking |
| Allocate a tracking code | **Strong** | Unique constraint, or range allocation (Ch 19.12) | Two parcels, one code |
| Customer views a booking just made | **Read-your-writes** | Version token, fall back to primary | "My booking vanished" tickets |
| Shipment status on the public API | **Monotonic** | Version floor in the client token | Status goes "delivered" then "in transit" |
| Scan events for a shipment | Eventual, causal per shipment | Partition by shipment id (Ch 18) | Events out of order |
| Depot dashboard counts | **Eventual** | Any replica, cached | Nobody notices 5 s of lag |
| Search over shipments | Eventual | Search index fed by CDC | A new shipment appears a second later |

A minimal read-your-writes implementation, the cheapest guarantee with the highest return:

```java
// After a write, the client receives the commit LSN. Reads carrying a
// token are served by a replica only if it has replayed past that LSN;
// otherwise they go to the primary. Chapter 18's "my scan vanished" fix.
@Service
public class ConsistentReadRouter {

    private final JdbcTemplate primary;
    private final List<ReplicaClient> replicas;

    public Shipment read(long shipmentId, Optional<Long> minLsn) {
        if (minLsn.isPresent()) {
            for (ReplicaClient r : replicas) {
                if (r.replayedLsn() >= minLsn.get()) {
                    return r.findShipment(shipmentId);
                }
            }
            return findOnPrimary(shipmentId);   // no replica caught up yet
        }
        return replicas.get(ThreadLocalRandom.current().nextInt(replicas.size()))
                       .findShipment(shipmentId);
    }

    private Shipment findOnPrimary(long id) {
        return primary.queryForObject(
            "SELECT id, tracking_code, status, version FROM shipments WHERE id = ?",
            SHIPMENT_ROW_MAPPER, id);
    }
}
```

### 130.4.6 The removal test

**Remove strong consistency from a money path.** You gain latency and availability. You lose the guarantee that two concurrent requests cannot both succeed, and you discover it as a reconciliation report.

**Remove eventual consistency from a read-heavy path and make everything linearizable.** You gain simplicity of reasoning. You lose read scaling, cross-region latency, and availability during a partition, for operations where nobody would have noticed staleness.

**Remove session guarantees and keep only "eventual".** You gain nothing measurable. You lose the guarantee users actually expect, which is that their own actions are visible to them.

## 130.5 Leader-Follower vs Leaderless Replication

### 130.5.1 The one-line answer

**Leader-follower accepts a write bottleneck and a failover window in exchange for never having to resolve a conflict. Leaderless gives up a single authoritative order in exchange for availability that does not depend on any one node.**

Multi-leader (Chapter 45) sits between them and belongs in the table, because it is what people reach for when they want leaderless properties without leaving a relational database.

### 130.5.2 The comparison

| Property | Leader-Follower (Ch 44) | Multi-Leader (Ch 45) | Leaderless (Ch 46) |
|---|---|---|---|
| Who accepts writes | **One leader** | One leader per region or site | **Any replica** |
| Write order | **One total order** | Per leader; merged later | None; per-key versions |
| Conflicts | **Impossible** | Yes, between leaders | Yes, between replicas |
| Conflict resolution | Not needed | LWW, custom merge, CRDTs | LWW, siblings, CRDTs |
| Global constraints (unique, FK) | **Work** | Only within one leader | Do not work (except LWT) |
| Write scaling | One machine (then shard) | One per leader | **Linear with nodes** |
| Node failure | Failover: detection, election, redirection | Region keeps writing | **Nothing happens; one fewer replica** |
| Partition behaviour | Minority side cannot write | Each side writes, conflicts later | **Each side writes** with sloppy quorum |
| Read consistency | Strong on leader, stale on followers | Stale across leaders | Tunable per query, `R + W > N` |
| Data loss risk | Async lag lost on failover | Conflicts resolved by discarding | LWW discards concurrent writes |
| Repair | Rebuild followers from WAL | Replication of the merge | Read repair, hinted handoff, anti-entropy |
| Typical systems | PostgreSQL, MySQL, MongoDB, Redis | Multi-region MySQL, CouchDB | Cassandra, DynamoDB-style, Riak |
| Failure that hurts most | Split brain without fencing | Silent conflict loss | A node down unnoticed; zombie deletes |

### 130.5.3 The decisive row

**Do you need a single total order of writes?** Unique constraints, foreign keys, "the balance never goes negative", "this seat is sold once": all of these require that two concurrent writes are ordered by one authority. If any dataset needs that, it needs a leader (or consensus, Chapter 19), and leaderless is the wrong choice for it regardless of scale.

**If no invariant spans records and writes are mostly appends or independent overwrites,** leaderless removes the failover problem entirely, and Chapter 44's whole second half (detection, election, fencing, redirection) disappears.

```
LEADER-FOLLOWER                          LEADERLESS
                                         client writes to all N, waits for W
   writes                                     |
     v                                  +-----+-----+
 [LEADER] -- WAL --> [F1] [F2]          v     v     v
     |                                 R1    R2    R3
  one order, no conflicts            reads ask R replicas, newest wins
  leader dies -> FAILOVER            any node dies -> nothing happens
  (seconds of write unavailability,  (R + W > N still holds with N-1
   async lag lost)                    if W and R allow it)
```

### 130.5.4 Decision guidance

```mermaid
graph TD
    A[Choose a replication model] --> B{Any invariant across records?<br/>unique, FK, balance, seat}
    B -->|yes| C{Writes fit one<br/>large primary?}
    C -->|yes| LF[Leader-follower]
    C -->|no| SH[Leader-follower per shard<br/>Ch 42, or consensus per range<br/>Spanner, CockroachDB]
    B -->|no| D{Must every region<br/>write locally with<br/>no failover?}
    D -->|yes| E{Data is append-only<br/>or mergeable?}
    E -->|yes| LL[Leaderless,<br/>LOCAL_QUORUM]
    E -->|no| ML[Multi-leader with an<br/>explicit merge per type]
    D -->|no| F{Write volume beyond<br/>one leader?}
    F -->|yes| LL
    F -->|no| LF
```

```
  invariant across records (unique, FK, balance, seat)?
    yes -> fits one large primary?     yes -> LEADER-FOLLOWER
                                       no  -> leader per shard, or consensus per range
    no  -> every region must write locally, no failover?
             yes -> append-only or mergeable?  yes -> LEADERLESS (LOCAL_QUORUM)
                                                no  -> MULTI-LEADER with explicit merges
             no  -> write volume beyond one leader?  yes -> LEADERLESS
                                                     no  -> LEADER-FOLLOWER
```

### 130.5.5 Configuring leaderless correctly

The incidents in Chapter 46.1 were all defaults left unchanged. The settings that matter, for the scan event table:

```
N = 3 per datacentre, NetworkTopologyStrategy
Writes: LOCAL_QUORUM  (2 of 3 in the local DC)
Reads:  LOCAL_QUORUM  for the public tracking API (R + W > N locally)
        LOCAL_ONE     for analytics backfills (staleness acceptable)
Repair: scheduled full repair within gc_grace_seconds (default 10 days),
        or tombstones resurrect deleted data
Alert:  on ANY node down, not on error rate, because quorum hides it
Counts: never read-modify-write under LWW; use counter columns or
        append events and aggregate
```

**The alert line is the one teams miss.** A leaderless cluster with one node down looks identical to a healthy one at `QUORUM`, which is the point of the design and also exactly why Chapter 46.1's cluster ran for four hours one failure away from data loss.

### 130.5.6 The tracking platform's choice

PostgreSQL with leader-follower replication for bookings, billing, and shipments, because every one of them carries a cross-record invariant. Cassandra, leaderless, for scan events, because they are append-only, keyed by shipment, outgrew a single leader, and carry no invariant beyond "belongs to this shipment". **The same platform makes both choices, for different datasets, for the same reason: the presence or absence of an invariant that needs one order.**

## 130.6 How the Four Decisions Interact

**These are not four independent choices.** Picking a product picks a column in several tables at once, and a design review should check that the combination is coherent.

| Product profile | Data model | Replication | Default consistency | Cache pairing |
|---|---|---|---|---|
| PostgreSQL / MySQL | Relational | Leader-follower | Strong on primary, stale on replicas | Redis or Memcached, cache-aside |
| Spanner / CockroachDB | Relational | Consensus per range | **Linearizable / serializable** | Often none on the hot path |
| Cassandra / ScyllaDB | Wide-column | Leaderless | Tunable, eventual at `ONE` | Rarely needed; reads are partition-local |
| DynamoDB | Key-value / document | Managed, leader per partition internally | Eventual by default, strong reads optional | DAX, or none |
| MongoDB | Document | Leader-follower (replica set) | Tunable via read and write concern | Redis |
| Redis | Data structures | Leader-follower, async | Eventual on replicas; failover loses lag | It is the cache |
| etcd / ZooKeeper | Key-value | Consensus (Raft / ZAB) | **Linearizable** | Never; small, critical data only |

**Three incoherent combinations seen in real designs:**

1. **"Strongly consistent" reads from an async read replica.** The replica is behind by definition. Either read from the primary or add Section 130.4.5's LSN check.
2. **A unique constraint expected from a leaderless store.** There is no single authority to enforce it. Use a lightweight transaction (an order of magnitude slower), or keep that dataset relational.
3. **A cache in front of a strongly consistent store, with strong consistency promised to clients.** The cache is an eventually consistent replica with a TTL (Chapter 34). The guarantee is now the cache's, not the database's.

```mermaid
graph LR
    DM[Data model<br/>SQL or NoSQL] --> RP[Replication model]
    RP --> CM[Consistency available]
    CM --> CA[What a cache<br/>can safely add]
    INV[Invariants in the data] --> DM
    INV --> RP
    INV --> CM
```

```
   invariants in the data
      |        |          |
      v        v          v
  DATA MODEL -> REPLICATION -> CONSISTENCY AVAILABLE -> WHAT A CACHE CAN ADD
  (SQL/NoSQL)   (leader /       (strong only where       (a cache is always
                 leaderless)     one order exists)        an eventual replica)

  Invariants drive all three. Decide them first, per dataset.
```

## 130.7 Saying It in an Interview

**State the decision, the row that decided it, and what you gave up, in that order.** Interviewers are listening for the third part, because it shows you know the alternative existed.

| Decision | A good one-sentence answer |
|---|---|
| SQL for bookings | "PostgreSQL, because a booking and its payment must commit together and one invoice per shipment is a constraint; I give up horizontal write scaling, which at 3,000 writes per second we do not need." |
| NoSQL for events | "Cassandra partitioned by shipment id, because the only query is events by shipment in time order and the write rate exceeds one primary; I give up ad hoc queries, so analytics goes to the warehouse via CDC." |
| Redis over Memcached | "Redis, because I also need the rate limiter and a sorted leaderboard; I accept single-threaded execution and will shard with Redis Cluster." |
| Memcached over Redis | "Memcached, because it is a pure look-aside cache of rendered fragments at very high QPS and I want nothing to fail over; a restart is a cold cache, which the database can absorb with request coalescing." |
| Mixed consistency | "Strong for payment and slot reservation on the primary, read-your-writes for the booking page via an LSN token, eventual for dashboards and search." |
| Leaderless | "Leaderless with `LOCAL_QUORUM` both ways so `R + W > N` in each region; no failover to manage, and I alert on any node down because quorum hides it." |

**Phrases that cost points:** "NoSQL because it scales", "eventual consistency is fine" without saying for which operation, "Redis is faster than Memcached" (at plain get and set they are comparable; the difference is capability), and "we will use strong consistency everywhere" without acknowledging the latency and availability cost across regions.

## 130.8 Quick Reference

```
SQL vs NoSQL
  Decides:  are access patterns known and stable? any cross-record invariant?
  SQL:      invariants, joins, ad hoc queries, money. Scale vertically first.
  NoSQL:    known patterns at volume. Pick the MODEL (KV, doc, wide-col, graph).
  Trap:     "schemaless" = the schema moved into code, unversioned.

REDIS vs MEMCACHED
  Decides:  anything beyond get/set of an opaque, re-derivable value?
  Redis:    structures, atomic ops, Lua, persistence, replication, pub/sub.
  Memcached: pure cache, multi-threaded, slab allocator, nothing to operate.
  Trap:     Redis becoming an unreplicated system of record by accretion.

STRONG vs EVENTUAL
  Decides:  what does a stale read cost, per OPERATION?
  Strong:   money, stock, uniqueness, locks. Costs latency and partition availability.
  Eventual: feeds, counts, search, caches. Costs visible anomalies.
  Middle:   read-your-writes + monotonic reads: cheap, remove most complaints.

LEADER-FOLLOWER vs LEADERLESS
  Decides:  do you need one total order of writes?
  Leader:   no conflicts, constraints work; write ceiling + failover window.
  Leaderless: no failover, linear writes; R + W > N, repair, LWW loses writes.
  Trap:     quorum hides a dead node; alert on node down, run repair.
```

| If the requirement says | Lean towards |
|---|---|
| "must never double charge / oversell" | SQL, leader-follower, strong on that path |
| "billions of events, read by entity" | Wide-column, leaderless, causal per partition key |
| "every region writes locally, survives region loss" | Leaderless or multi-leader with mergeable data |
| "sub-millisecond lookups, re-derivable" | Redis or Memcached, cache-aside |
| "counter, leaderboard, rate limit, lock" | Redis |
| "user must see their own change" | Read-your-writes, not full linearizability |
| "query shapes will change monthly" | Relational |

## 130.9 Further Reading

- Martin Kleppmann, *Designing Data-Intensive Applications*, chapters 2 (data models), 5 (replication), and 9 (consistency and consensus): the most complete treatment of every comparison in this chapter.
- "Dynamo: Amazon's Highly Available Key-value Store" (SOSP 2007), for the origin of leaderless quorums, hinted handoff, and vector clocks.
- "Scaling Memcache at Facebook" (NSDI 2013), for the canonical look-aside cache at scale.
- "Spanner: Google's Globally-Distributed Database" (OSDI 2012), for strong consistency without giving up horizontal scale.
- Jepsen analyses (jepsen.io), for what databases actually guarantee under partition rather than what their documentation claims.
- The PostgreSQL, Cassandra, and Redis documentation on replication and consistency levels.
- In this book: Chapters 14 and 15 for CAP and PACELC, 16 and 17 for ACID and BASE, 18 and 19 for the consistency models, 33 to 36 for caching, 37 and 38 for the data models, 41 to 48 for replication, sharding, and failover, and Chapter 142 for the technology selection guide that builds on these tables.

---

**Next chapter: Chapter 131, Communication Comparisons.** The same treatment for how services and clients talk: REST against GraphQL and gRPC, HTTP polling against WebSockets and Server Sent Events, and Kafka against RabbitMQ, with the decision procedure for each.
