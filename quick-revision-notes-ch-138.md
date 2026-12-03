# Chapter 138: Quick Revision Notes

This chapter is the whole book compressed onto as few pages as it will go. Every chapter from 1 to 129 gets a short block of dense bullets, grouped by part and then by theme, with the chapter number in the heading so you can jump back to the full treatment the moment a bullet stops making sense. **These notes are for revision, not for learning.** A bullet such as "`R + W > N` gives read-after-write" is only useful if you already know why, and if you do not, the chapter number tells you where to find out. Read Section 138.1 first, because it lists the dozen ideas that recur in almost every chapter; most of the bullets that follow are those ideas applied to one component. The night before an interview, read Section 138.1 and Section 138.18 and nothing else.

## 138.1 How to Use These Notes, and the Twelve Ideas the Whole Book Repeats

**Three ways to use this chapter:**

```
BEFORE A STUDY SESSION   read the block for the chapter you are about to
                         study, so you know what to look for

AFTER A STUDY SESSION    cover the bullets, write your own, then compare.
                         A bullet you could not produce is a gap

BEFORE AN INTERVIEW      Section 138.1, Section 138.16 (the framework),
                         Section 138.18 (the last-night list)
```

**How the parts build on each other.** The notes follow this order, and a gap early in the chain shows up as confusion later.

```mermaid
flowchart LR
    A["Ch 1 to 6<br/>Requirements"] --> B["Ch 7 to 20<br/>Properties and consistency"]
    B --> C["Ch 21 to 62<br/>Building blocks"]
    C --> D["Ch 63 to 74<br/>Ops, security, protocols"]
    A --> E["Ch 75 to 79<br/>Estimation"]
    F["Ch 80 to 96<br/>LLD"] --> G["Ch 97 to 101<br/>Interview framework"]
    D --> G
    E --> G
    G --> H["Ch 102 to 129<br/>Case studies"]
```

```
Requirements (1-6) --> Properties and consistency (7-20) --> Building blocks (21-62)
       |                                                            |
       v                                                            v
Estimation (75-79) ------------------------------------> Ops, security, protocols (63-74)
       |                                                            |
       +-------------------> Interview framework (97-101) <---------+
                                     ^              |
                     LLD (80-96) ----+              v
                                          Case studies (102-129)
```

**The twelve ideas.** Nearly every bullet in this chapter is one of these, seen through a particular component.

1. **Requirements decide the architecture.** The same feature under different numbers (QPS, latency percentile, availability target, consistency need) is a different system (Chapters 5, 6, 97).
2. **Find the bottleneck, then move it.** Throughput is the capacity of the slowest resource on the path; fixing it moves it (Chapters 1, 8).
3. **Queues explain latency.** Response time is roughly `S / (1 - utilisation)`, so the knee sits near 70 to 80 percent and spare capacity is a latency mechanism (Chapter 7).
4. **Little's Law sizes everything.** Concurrency = throughput x latency. Pools, threads, connections, partitions (Chapters 7, 8, 140).
5. **Availability multiplies in series and compounds in parallel,** and redundancy only helps against independent failures (Chapter 10).
6. **Slow is worse than down.** Every remote call needs a timeout, every timeout means "unknown", and slow calls must count as failures (Chapters 13, 52, 60).
7. **Exactly-once delivery does not exist.** At-least-once delivery plus idempotent processing gives an exactly-once effect (Chapters 11, 20, 53).
8. **Never dual write.** Database plus broker in one transaction via the outbox, or CDC (Chapters 11, 52, 56).
9. **Consistency is chosen per operation,** not per system: what must the reader see, how soon, and what breaks if they do not (Chapters 14, 15, 18).
10. **Retries amplify.** Backoff, full jitter, a cap, a budget, one layer only, and an idempotent target (Chapter 61).
11. **State is the hard part.** Stateless services scale by cloning; state must be tied to partitions, replicated, and made rebuildable (Chapters 23, 24, 42).
12. **Start simple and add complexity only when a measurement demands it.** Optimise, scale up, add replicas, then shard (Chapters 1, 22, 42).

## 138.2 Part 1, Foundations and Requirements (Chapters 1 to 6)

### 138.2.1 What Is System Design? (Ch 1)

- System design = components + data placement + communication + failure handling, **chosen against stated requirements**.
- Four resources: CPU, memory, disk, network. **The slowest one for a request is the bottleneck;** optimising anything else changes nothing.
- Memory ~100 ns, same-datacentre round trip ~0.5 ms, intercontinental ~150 to 200 ms. **Count round trips, not bytes.**
- Stateless services scale horizontally. A single machine is always a SPOF, however big.
- Measure p95 and p99, never averages. Move work off the request path whenever the user is not waiting for it.

### 138.2.2 High Level Design (Ch 2)

- HLD = components, responsibilities, communication, data placement, scaling, failure handling. **Not** classes or method signatures.
- Six steps: requirements, scale estimate, **APIs before the diagram**, data model, component diagram, non-functional pass.
- Data model order: access patterns, then schema, then technology.
- Synchronous when the caller needs the result; asynchronous for everything else. Return `202 Accepted` for async work.
- **Every piece of data has exactly one owning component.** Never two writers on one table.

### 138.2.3 Low Level Design (Ch 3)

- LLD = classes, interfaces, data ownership, contracts, data structures, errors, thread safety, inside one component.
- **First question: what varies, and along which axis?** Seams go on axes with evidence.
- One class modifies a given piece of state. Replace type conditionals with a map or polymorphism.
- Expected failures as typed results; never catch, log, and continue.
- Spring beans are shared singletons: no mutable fields. Hard to test means change the design.

### 138.2.4 HLD vs LLD (Ch 4)

- HLD is **between** components, LLD is **inside** one. HLD changes cost weeks to quarters, LLD hours to days.
- Test: does changing it force another team to change code? Then it is HLD.
- **The observable guarantee is HLD; the mechanism is LLD.** API contract, event schema, partition key, idempotency promise are HLD.
- Downward constraints are mandatory and unwritten: at-least-once needs idempotent consumers; many instances need no in-process state.
- Interview budget: 5 clarify, 5 estimate, 5 API, 5 data, 10 diagram, 10 deep dive, 5 trade-offs.

### 138.2.5 Functional Requirements (Ch 5)

- Observable behaviour attached to an actor. **What, not how.** Requirements are gathered, not received.
- Not requirements: solutions ("use Kafka"), adjectives ("user-friendly"), anything containing "properly".
- Per-entity checklist: create, read, edit, cancel, delete, list, search, states, limits, audit, owner deleted.
- Flag words that change architecture: **cancel, edit, undo, delete, schedule, search, history, real time, offline.**
- Write non-goals. Some requirements (audit history, currency) cannot be retrofitted.

### 138.2.6 Non-Functional Requirements (Ch 6)

- Usable NFR: metric, target with percentile, load condition, measurement point, window, consequence.
- **Fan-out:** p99 of 1 s with 20 calls per page means `1 - 0.99^20` = about 18 percent of pages are slow.
- SLI = measurement, SLO = internal target, SLA = contract (looser than the SLO). **Error budget is spent on shipping.**
- Per 30 days: 99% = 7h12m, 99.9% = 43m, 99.99% = 4m19s, 99.999% = 26s. Each nine costs about 10x.
- NFRs conflict, so rank them: what is sacrificed first during a partial failure?

## 138.3 Part 1, Performance and Reliability Properties (Chapters 7 to 13)

### 138.3.1 Latency (Ch 7)

- Latency = service time + **wait time.** Wait time causes most production surprises.
- `R = S / (1 - p)`: 2S at 50 percent, 5S at 80, 10S at 90. **Run latency-sensitive services at 60 to 75 percent.**
- RTT about 1 ms per 100 km of fibre. TLS 1.3 costs 1 RTT, TLS 1.2 costs 2, plus TCP's 1.
- Fan-out latency is the **max** of N calls. Hedged requests cut the tail but need idempotency and a cap.
- **Percentiles cannot be averaged;** merge histograms. Use open-loop load tools to avoid coordinated omission.

### 138.3.2 Throughput (Ch 8)

- Throughput = capacity of the current bottleneck. Offered load, throughput, and **goodput** are different numbers.
- Amdahl: `1 / ((1 - p) + p/N)`; 5 percent serial caps speedup at 20x. **USL** adds coordination cost, so throughput peaks then falls.
- Batching: per-item cost = fixed/batch + variable. Most of the gain by batch 50 to 100.
- **Congestion collapse:** queues grow, timeouts fire, retries pile on, goodput goes to zero at full utilisation.
- Defences: bounded queues, admission control, deadline propagation, retry budgets. Plan at ~70 percent of measured peak.

### 138.3.3 Scalability (Ch 9)

- Scalable = more load handled by adding resources, cost growing no faster than load, **without redesign.**
- Scale cube: **X** clone, **Y** split by function, **Z** partition by data. Apply in that order.
- Four dimensions: load, data, geography, organisation.
- Skew: if one key carries fraction `k` of load, max useful parallelism is `1/k`. Fix hot keys by caching, coalescing, salting.
- Design for 10x, expect redesign at 100x. **Test with skewed data;** uniform keys never occur.

### 138.3.4 Availability (Ch 10)

- **Series:** product of hard dependencies; ten at 99.9 gives 99.0. **Parallel:** `1 - product(1 - Ai)`.
- `A = MTBF / (MTBF + MTTR)`. **Cutting recovery time is usually cheaper than cutting failure rate.**
- MTTR = detect + diagnose + mitigate + verify. Mitigate (roll back, fail over) **before** diagnosing.
- Most outages are triggered by change. Canary, stage by failure domain, one-command rollback.
- Liveness probes never test dependencies. **Converting hard dependencies to soft** (timeout plus fallback) is the cheapest gain. Cells and shuffle sharding cap blast radius.

### 138.3.5 Reliability (Ch 11)

- Availability = did it respond. **Reliability = was the response correct.** Fast, available, and wrong is the dangerous quadrant.
- Five hazards: duplicates, lost updates, partial failure, reordering, clock skew.
- Dedupe with a stable event id in the same transaction as the effect. Ordering guard: `WHERE last_seq < :seq`.
- Lost updates: version column, `WHERE version = :expected`, zero rows updated is the signal.
- **Reconciliation bounds detection time,** which is what determines cost. Fail closed on uncertainty for money.

### 138.3.6 Durability (Ch 12)

- An acknowledged write survives: **survives what, and acknowledged when?** Only `fsync` crosses into durable media.
- Ladder: memory, page cache, local fsync, sync replica, cross-zone quorum, cross-region, immutable backup.
- With async replication, **RPO = replication lag**, unbounded under load.
- **Replication is not backup.** It propagates `DROP TABLE` instantly. 3-2-1 plus immutability; PITR retention exceeds time-to-detect.
- A backup is a hypothesis until restored. RS(10,4) erasure coding: 40 percent overhead, tolerates 4 losses; 3x replication: 200 percent, tolerates 2.

### 138.3.7 Fault Tolerance (Ch 13)

- Fault causes error causes failure. Three jobs: **detect, contain, recover.** Containment is most neglected.
- You cannot tell slow from dead; every detector is a timeout. Make false positives safe with **fencing tokens.**
- **Gray failure:** healthy from inside, broken from the client. Detect by peer comparison (outlier ejection).
- Retry amplification is multiplicative: 3 retries at two layers is 16x. **Metastable failure** is sustained by recovery load; shed, do not add capacity.
- Bulkheads reject rather than queue. Fail static on control-plane loss. Chaos: inject latency first.

## 138.4 Part 1, Consistency, Transactions, and Idempotency (Chapters 14 to 20)

### 138.4.1 CAP Theorem (Ch 14)

- During a network partition, choose linearizable consistency **or** availability. Outside one, you get both.
- **P is the environment, not a choice.** "Pick two of three" is wrong; CA means undefined partition behaviour.
- CAP's C is linearizability, unrelated to ACID's C. CAP's A has no latency bound.
- Choose **per operation:** reserve the last seat CP; record a scan AP with union merge; read status AP with a staleness banner.
- **Last-write-wins is silent data loss.** Model facts as append-only events so concurrent writes union.

### 138.4.2 PACELC (Ch 15)

- If Partition: Availability or Consistency. **Else: Latency or Consistency.** The else branch covers every request.
- Consistency costs round trips x RTT to the replica completing the quorum. **Placement is the real lever.**
- `R + W > N` gives read-after-write. N=3, W=2, R=2 is the balanced default.
- `QUORUM` crosses regions, `LOCAL_QUORUM` stays local: one word, about 40x the latency.
- Session guarantees (read your writes, monotonic reads) are the cheap middle; implement with a version token.

### 138.4.3 ACID (Ch 16)

- A, C, I, D. **C is your job** via constraints; **I is a dial.** Postgres defaults to Read Committed, MySQL to Repeatable Read.
- **Read Committed permits lost updates,** the most common concurrency bug in application code.
- Snapshot isolation allows **write skew** (two transactions read a condition, write different rows). Postgres `SERIALIZABLE` (SSI) prevents it.
- Toolkit, cheapest first: unique constraint, atomic conditional update, version column, `SELECT FOR UPDATE`, materialised conflict, `SERIALIZABLE`.
- No network calls inside a transaction. Spring: checked exceptions do not roll back; self-invocation bypasses the proxy.

### 138.4.4 BASE (Ch 17)

- Basically Available, Soft state, Eventually consistent. **BASE relocates correctness work to your application.**
- Convergence: hinted handoff, read repair, **anti-entropy repair (the real guarantee)**, gossip.
- Tombstones must be repaired within the grace period or deletes resurrect.
- Conflict preference: impossible by design, then CRDTs, then version vectors, then LWW as a last resort.
- **ACID for allocating scarce things, BASE for describing the world.** Small ACID core, large rebuildable BASE edge.

### 138.4.5 Eventual Consistency (Ch 18)

- Replicas converge **if writes stop.** Liveness only, no safety, no time bound.
- Ladder: eventual, consistent prefix, monotonic reads, read your writes, writes follow reads, causal, sequential, linearizable.
- **One client-carried version token** gives read your writes, monotonic reads, and writes follow reads.
- **Causal consistency is the strongest model achievable while always available.**
- Vector clocks detect concurrency; timestamps silently discard writes. Name the anomaly, pick the weakest model that forbids it.

### 138.4.6 Strong Consistency (Ch 19)

- Linearizability: atomic at one instant, consistent with real time. Serializability is transactions in some order; both is strict serializability.
- **Reads need coordination too:** read index, leader lease, or through the log.
- Consensus: one leader per term, majority commits, odd cluster sizes.
- **Locks give ordered grants, not mutual exclusion.** Fencing tokens are mandatory.
- Needed for: unique ids, scarce reservations, leader election, locks, compare-and-swap. Scale by partitioning leadership.

### 138.4.7 Idempotency (Ch 20)

- Repeating has the same effect as doing once. **Duplicates are guaranteed,** so idempotency is the contract.
- Key: client-generated **before the first attempt,** stable across retries, unique per operation.
- Claim with a unique constraint. States: IN_PROGRESS with lease, COMPLETED, FAILED. In-flight duplicate gets `409` plus `Retry-After`.
- Store and replay the response. Fingerprint the request; same key, different body is `422`.
- Retention exceeds the replay horizon (7 to 30 days for money). Pass a derived key downstream.

## 138.5 Part 1, Scaling and Service Architecture (Chapters 21 to 30)

### 138.5.1 Horizontal Scaling (Ch 21)

- Requires: any instance serves any request, no contention, downstream headroom.
- **Connections = instances x pool size.** Adding an instance adds pressure to every tier below.
- Autoscale on a leading signal (requests per instance, queue depth), **never latency alone.** Fast out, slow in.
- Autoscaling takes minutes: it handles trends, not bursts. Bursts need headroom and shedding.
- Scheduled jobs need fenced leader election or they run N times. Partition count caps consumer parallelism.

### 138.5.2 Vertical Scaling (Ch 22)

- Bigger machine, no application change. Keeps transactions, joins, constraints, one backup.
- Ceilings: largest instance, single-thread speed, NUMA, storage IOPS, GC pauses, superlinear cost.
- **Sharding is a permanent tax** on every future feature.
- One machine cannot deliver high availability regardless of size.
- **Order: optimise, scale up, add read replicas, then shard.** The first two often buy 100x.

### 138.5.3 Stateless Services (Ch 23)

- Any instance can serve any request; losing one loses nothing that mattered.
- Hidden state: bean fields, static maps, **local disk**, sessions, in-memory rate limiters, scheduled tasks, local caches.
- Sticky sessions only as an optimisation, never to hold state.
- Graceful shutdown: fail readiness, finish work, drain; grace period exceeds the LB deregistration delay.
- Acknowledge queue messages **after** commit. Verify with two instances and no stickiness.

### 138.5.4 Stateful Services (Ch 24)

- Local data expensive to rebuild: databases, stream processors, connection gateways, leader-elected singletons.
- **Tie state to partitions, not instances.** Route dynamically by content, not by stickiness.
- Local state as a cache of a compacted log; snapshots bound replay; warm standbys give seconds of recovery.
- Cooperative rebalancing plus static membership avoid stop-the-world on deploy.
- Readiness = state restored and lag within bound. Partition count is effectively permanent.

### 138.5.5 Monolith (Ch 25)

- One deployable unit; says nothing about structure. **Modular monolith vs big ball of mud** is the real distinction.
- Package by domain, one public interface per module, **architecture tests** to enforce boundaries.
- Gives: transactions, joins, safe refactoring, one deploy, no network, one stack trace.
- Valid reasons to split are mostly organisational.
- Extraction order: boundary, interface-only calls, **data separation**, then the network hop.

### 138.5.6 Microservices (Ch 26)

- Independently deployable, **owns its data exclusively**, bounded by a business capability. Break one and you have a distributed monolith.
- Costs are unconditional; benefits conditional. `0.999^7` = 99.3 percent.
- Bad boundaries: by layer, by entity, by table. Good: business capability, what changes together.
- No cross-service transactions; sagas. Contracts change by expand, migrate, contract.
- Platform first: tracing, correlated logs, discovery, resilience, contract tests, per-service pipelines.

### 138.5.7 Service Mesh (Ch 27)

- Network concerns moved into proxies. **Data plane** carries traffic; **control plane** distributes config, off the request path.
- Sidecar costs ~0.5 to 3 ms per call plus CPU and memory per instance.
- Gives mTLS, timeouts, retry budgets, outlier ejection, traffic splitting, per-edge metrics.
- **Retry in exactly one layer.** Config pushes are fleet-wide changes: canary them.
- Not worth it below ~10 services or without a platform team.

### 138.5.8 API Gateway (Ch 28)

- North-south entry point. TLS, authentication, rate limits, quotas, routing, validation, coarse authz.
- **No business rules.** If a service change requires a gateway change, logic has leaked.
- Order: TLS, size limits, **pre-auth rate limit**, authenticate, quota, authz, validate, route.
- Config changes hit every instance at once: the top cause of total gateway outages.
- Prefer a **BFF per client type** over aggregation in the shared gateway.

### 138.5.9 Reverse Proxy (Ch 29)

- Decouples many slow untrusted client connections from few fast pooled backend connections.
- **Response buffering** frees backends; disable per route only for streaming and SSE.
- Timeouts nest: client > proxy > backend > database. Upstream keep-alive is essential.
- Overwrite `X-Forwarded-For` at the trust boundary. Reject `Content-Length`/`Transfer-Encoding` ambiguity (smuggling).
- Bound request body size. Proxy retries only on connection failures and safe methods.

### 138.5.10 Load Balancer (Ch 30)

- L4 distributes connections, L7 distributes requests. **HTTP/2, gRPC, WebSockets need L7 or client-side balancing.**
- Prefer least request or **power of two choices** over round robin.
- Health checks are instance-local; **fail open** below a panic threshold.
- Outlier ejection for gray failure, capped. Slow start for cold instances.
- Per-backend metrics are the only way to see imbalance.

## 138.6 Part 1, Edge and Caching (Chapters 31 to 36)

### 138.6.1 DNS (Ch 31)

- TTL is advisory; **the JVM may cache forever:** set `networkaddress.cache.ttl`. Established connections never re-resolve.
- Lower TTL one old-TTL period before a change. Negative caching uses the SOA minimum.
- DNS failover has an unbounded tail; use anycast or a stable LB address.
- Long TTLs ride out DNS outages. Two providers, registry lock, auto-renew.
- Geo routing sees the resolver, not the user.

### 138.6.2 CDN (Ch 32)

- Solves **distance** and **origin load.** Even uncacheable content gains from edge TLS and warm origin connections.
- Hit ratio is a **cache key** problem. `Vary: Cookie` on shared content is the top killer; allow-list query params.
- Hashed asset names plus `max-age=31536000, immutable` remove invalidation.
- `stale-while-revalidate` hides refresh; `stale-if-error` survives origin outages. Origin shield collapses misses.
- Purge by surrogate key, never globally.

### 138.6.3 Caching (Ch 33)

- Origin load = `(1 - H) x requests`. **95 to 99 percent hit ratio divides origin load by five.**
- Cache-aside is the default; write-behind risks data loss.
- **Always:** jittered TTLs, single-flight per key, brief negative caching, serve stale while refreshing.
- Size from the working set, not total data. LRU is scan-vulnerable; frequency-aware admission resists.
- Cache failure must degrade to slower, paired with admission control.

### 138.6.4 Cache Invalidation (Ch 34)

- Expiration (always works), invalidation (fast, can fail), versioning (no races).
- **TTL is the guarantee, invalidation is the optimisation.** Use both.
- **Delete on write, never set.**
- Staleness budget per field drives everything. Zero budget means do not cache.
- CDC or outbox for invalidation that cannot be skipped. Creates must clear negative entries.

### 138.6.5 Redis (Ch 35)

- Single-threaded execution: atomic for free, head-of-line blocking as the cost. **Never `KEYS`;** use `SCAN`.
- Set `maxmemory` and `allkeys-lru`/`allkeys-lfu` for caches (default `noeviction` refuses writes).
- `appendfsync everysec` loses up to 1 s. **Replication is async:** failover loses the lag.
- Sorted sets for leaderboards and rate limits; HyperLogLog 12 KB at 0.81 percent error; **Streams, not lists,** for queues.
- Cluster has 16,384 slots; `{hash tags}` for multi-key ops. Separate instances per role.

### 138.6.6 Memcached (Ch 36)

- Multi-threaded blob cache. No persistence, no replication, no structures.
- Slab allocator; enable automove against calcification. Segmented LRU.
- **Servers do not know each other:** the cluster is a client-side fiction, so consistent hashing is mandatory.
- `cas` is the only concurrency primitive. 1 MB default item limit.
- Choose for large uniform blobs at extreme rates; **Redis for anything else.**

## 138.7 Part 1, The Database Layer (Chapters 37 to 40)

### 138.7.1 SQL (Ch 37)

- Query path: parse, rewrite, **plan**, execute. The planner decides performance.
- `EXPLAIN ANALYZE`: **compare estimated rows against actual rows first.** A big gap means bad statistics.
- Joins: nested loop (small outer, indexed inner), hash (equality, both sizeable), merge (sorted).
- `FOR UPDATE SKIP LOCKED` builds a work queue in SQL. MVCC dead tuples need vacuum; a long-open transaction blocks it.
- Connections are processes: useful pool near `cores x 2`, use a pooler. Migrations with `lock_timeout`, `CONCURRENTLY`, `NOT VALID`. Keyset pagination, `numeric` for money.

### 138.7.2 NoSQL (Ch 38)

- Four families: key-value, document, wide-column, graph. **Model queries first, then store for them.**
- DynamoDB: partition plus sort key is the whole query surface; GSIs are async.
- Document: embed when bounded and read together. Wide-column: one table per query, bucket partitions by time.
- Hot partitions come from skewed keys; **unbounded partitions** are the top wide-column error.
- "Schemaless" moves the schema into your app. Evaluate Postgres `jsonb` first.

### 138.7.3 Database Indexing (Ch 39)

- An index is a **sorted copy plus a pointer.** B+tree fanout ~400, 3 to 4 levels for billions of rows.
- Column order: **equality, range, `ORDER BY`, `INCLUDE`.** Leading columns cannot be skipped.
- Low selectivity (over ~5 to 10 percent of rows) means a scan wins. Functions on the column defeat the index.
- Partial indexes are often 100x smaller; BRIN for append-only ordered tables; GIN for `jsonb` and full text.
- B-tree = in-place random writes; **LSM = sequential appends plus compaction.** Always `CREATE INDEX CONCURRENTLY`.

### 138.7.4 Query Optimization (Ch 40)

- Read `EXPLAIN (ANALYZE, BUFFERS)`: estimate gap, largest time, rows removed by filter, buffers.
- **A 10x estimate gap is the root cause.** Correlated columns need `CREATE STATISTICS`.
- Nested loop with huge `loops=` is the classic catastrophe.
- `work_mem` is per operation per connection. `NOT IN` with a NULL returns nothing; use `NOT EXISTS`.
- `pg_stat_statements` by total time: the fast frequent query usually wins. Know when to stop and cache instead.

## 138.8 Part 1, Replication and Partitioning (Chapters 41 to 48)

### 138.8.1 Replication (Ch 41)

- Four reasons: durability, availability, read scaling, locality. **A log is shipped and replayed.**
- Sync: no loss, pays a round trip. Async: fast, loses in-flight writes. **Semi-sync `ANY 1`** is the practical default.
- Lag breaks read-your-writes, monotonic reads, and causality. Alert on time lag.
- Split brain is prevented by quorum, fencing, and minority write refusal. **Two nodes cannot fail over safely.**
- Abandoned replication slots fill the primary's disk. Replication does not scale writes.

### 138.8.2 Sharding (Ch 42)

- Replication scales reads; **sharding scales writes and storage.**
- Shard key: high cardinality, uniform on real data, in hot queries, aligned with transactions. **Usually user or tenant.**
- Never shard by time alone; never `% shard_count`. Use ~4,096 virtual shards or consistent hashing.
- Lost: joins, transactions, global uniqueness, aggregates. Global ids via UUIDv7 or Snowflake.
- Hot shard caps capacity. Reshard by dual write, backfill, verify, shadow read, cut over. **Shard last.**

### 138.8.3 Partitioning (Ch 43)

- One database, transparent to the app (sharding is many machines).
- Range (time, dominant), list, hash. **`DROP PARTITION` is milliseconds;** `DELETE` is hours.
- Pruning needs the partition key in the predicate. Unique constraints must include it.
- Hundreds of partitions, not tens of thousands. Automate creation ahead and retention behind.
- Does not help write throughput.

### 138.8.4 Leader-Follower Replication (Ch 44)

- One leader orders writes; followers replay. No conflicts, enforceable constraints, a write bottleneck.
- **Replay is serial, leader writes parallel:** a follower can be structurally unable to keep up.
- Failover = detect, agree, **fence**, select, replay backlog, promote, repoint.
- Raft: terms reject stale leaders, majority prevents two leaders, log completeness keeps commits. **3 or 5 nodes, never 2.**
- `pg_rewind` makes the old leader reusable. Writes must be idempotent for failover retries.

### 138.8.5 Multi-Leader Replication (Ch 45)

- Several write nodes: local write latency, partition-tolerant writes. **Conflicts are inevitable.**
- A conflict is concurrency (neither saw the other), not simultaneity. Window = replication lag.
- LWW is lossy; version vectors detect concurrency; CRDTs merge only commutative operations.
- Uniqueness and global invariants are unenforceable.
- **Home-region routing makes conflicts impossible.** Log every conflict.

### 138.8.6 Leaderless Databases (Ch 46)

- Any node coordinates. `R + W > N`: read and write sets overlap. **Freshness on one object, not serialisability.**
- Sloppy quorums void the guarantee. A failed write is not rolled back.
- Hinted handoff, read repair, and **scheduled repair (the only complete one)** within `gc_grace_seconds`.
- Read-modify-write is unsafe; use counters or lightweight transactions (Paxos, ~10x slower).
- `LOCAL_QUORUM` is the multi-region default.

### 138.8.7 Read Replicas (Ch 47)

- Per query: **does staleness break anything?** Default to the leader; a routing mistake should be slow, never wrong.
- Leader always: writes, reads in write transactions, **reads that feed writes**, uniqueness checks.
- Read-your-writes via sticky window, LSN gating, or `remote_apply`.
- Health checks must be **lag-aware.** `hot_standby_feedback` bloats the leader.
- Realistic offload ~60 percent.

### 138.8.8 Database Failover (Ch 48)

- **RPO is set by replication config;** RTO = detection + promotion + reconnection + warm-up + downstream.
- A hung node passes `SELECT 1`; health checks must write with a hard timeout.
- Client reconnection is often the biggest term: set socket and connect timeouts; **a pooler absorbs it.**
- New leader is cold: prewarm, ramp admission. In-flight writes are unknown; idempotency keys mandatory.
- Record lag before promoting. Rehearse monthly under load.

## 138.9 Part 1, Distributed Primitives (Chapters 49 to 52)

### 138.9.1 Bloom Filters (Ch 49)

- Bit array plus `k` hashes. **"No" is certain; "maybe" is not.** No false negatives.
- `m = -n ln(p) / (ln 2)^2`, `k = (m/n) ln 2`: **~9.6 bits per item at 1 percent.** Each 10x lower error adds 4.8 bits.
- No deletion (counting or cuckoo filters if needed). Monitor fill ratio.
- Two hashes suffice (Kirsch-Mitzenmacher). Every LSM SSTable has one.
- Stale local filters in distributed systems create false negatives.

### 138.9.2 Consistent Hashing (Ch 50)

- Modulo remaps almost all keys; the ring moves **1/N** on membership change.
- **Virtual nodes are mandatory** (100 to 500): smoother arcs, failed load spread across all peers.
- Imbalance ~`1/sqrt(V)`. Lookup is a binary search, `O(log(N x V))`.
- Balances keys, not traffic: hot keys need replication or bounded loads.
- Alternatives: rendezvous hashing (perfect balance, `O(N)`), jump hash.

### 138.9.3 Distributed Locks (Ch 51)

- **Advisory, and always a lease.** A paused holder cannot know its lease expired.
- **Fencing tokens checked by the resource** are the only fix. No check, no correctness lock.
- Efficiency lock: Redis lease is fine. Correctness lock: fencing required.
- Redis loses locks on failover; Redlock still needs fencing. ZooKeeper and etcd give tokens free.
- **A unique constraint is real mutual exclusion.** Prefer it.

### 138.9.4 Distributed Transactions (Ch 52)

- A network call has three outcomes: success, failure, **unknown.**
- 2PC blocks if the coordinator dies after prepare. Fine inside one datacentre, not across services.
- Saga = local transactions + compensations; **irreversible steps last.**
- **Outbox** fixes dual write; CDC is the outbox without relay code.
- On timeout, **query the outcome.** Needing a distributed transaction often means wrong boundaries.

## 138.10 Part 1, Messaging and Event Architecture (Chapters 53 to 59)

### 138.10.1 Kafka (Ch 53)

- **A log, not a queue.** Reading does not consume; groups track their own offsets.
- **Ordering per partition only;** key by the entity whose order matters. Partition count caps parallelism and is effectively permanent.
- Durability: `acks=all` + `min.insync.replicas=2` + RF 3, unclean election off, idempotent producer.
- Commit offsets after processing = at-least-once. Kafka EOS is Kafka-to-Kafka only.
- `linger.ms` plus compression for throughput; cooperative sticky assignor; **alert on consumer lag** in time.

### 138.10.2 RabbitMQ (Ch 54)

- Per-message ack; publish to **exchanges** (direct, topic, fanout, headers).
- Retry via nack to a TTL queue that dead-letters back; cap with `x-death`, terminal DLQ.
- Durability: durable queue, persistent message, publisher confirms, manual ack. **Quorum queues** for anything important.
- Prefetch low for slow work, high for fast. Bound every queue.
- **No replay.** Work goes to a broker, facts go to a log.

### 138.10.3 Pub/Sub (Ch 55)

- Decouples publisher from subscriber: the benefit and the hazard.
- **Publish events (past tense), not commands;** designed contracts, not entities.
- Envelope: `eventId`, `eventType`, `eventVersion`, `occurredAt`, `correlationId`, `causationId`.
- Schema registry with `FULL_TRANSITIVE`. **Meaning changes** are the undetectable breaking change.
- Dedupe on `eventId`; version-guarded updates handle duplicates and reordering. Redis pub/sub has no delivery guarantee.

### 138.10.4 Event Driven Architecture (Ch 56)

- Notification, **event-carried state transfer** (usually right), event sourcing (different thing).
- **Synchronous for what the user sees immediately; events for everything else.**
- Outbox for every write-plus-publish. Orchestrate complex flows, choreograph trivial ones.
- Model intermediate states with timeouts and owners. **Key metric: flows started but not completed in N minutes.**
- Propagate trace context through headers. A modular monolith with in-process events is often enough.

### 138.10.5 CQRS (Ch 57)

- Different models for reads and writes. **Does not require** event sourcing, separate databases, or messaging.
- Levels: code separation (everywhere), read schema in the same DB (**where most should stop**), separate store, plus event sourcing.
- Read models are derived and disposable: truncate and replay.
- Return the view from the command for free read-your-writes.
- Sampled reconciliation is the only thing that catches projection bugs.

### 138.10.6 Event Sourcing (Ch 58)

- **Store changes, derive state.** History, temporal queries, new projections over old data.
- Costs: permanent event schemas, no ad hoc queries, eventual consistency, hostile deletion.
- `apply` never validates; commands do. Concurrency via `UNIQUE (aggregate_id, sequence)`.
- Upcasters for schema evolution; crypto-shredding for deletion; snapshots are disposable.
- **Adopt only where the history is the product.**

### 138.10.7 Saga Pattern (Ch 59)

- **A durable state machine,** persisted every step, not a sequence of calls.
- Idempotency keys derived from saga plus step. Compensate only succeeded steps, in reverse, idempotently, forever.
- Deadline on every step plus a **sweeper.** Timeout means unknown: query.
- Orchestrate anything with branches, compensations, or waits.
- Use Temporal or equivalent; metrics on per-state counts and stalled sagas.

## 138.11 Part 1, Resilience (Chapters 60 to 62)

### 138.11.1 Circuit Breaker (Ch 60)

- **Slow is worse than down.** CLOSED, OPEN, HALF-OPEN.
- **A breaker without a timeout is useless;** slow calls must count as failures.
- `minimumNumberOfCalls` >= 20, time-based window 30 to 60 s, jittered open wait.
- Per dependency and operation, per instance. Bulkhead in front, fast independent fallback behind.
- Early warning: slow-call rate rising while failure rate is flat.

### 138.11.2 Retry Patterns (Ch 61)

- Classify errors; **default to not retrying.** 4xx are permanent.
- **Full jitter:** `random(0, min(cap, base x 2^attempt))`.
- **Retry budget:** retries at most ~10 percent of primary requests. Retry at one layer (3 layers of 3 = 27).
- Read timeout = unknown; writes need an idempotency key made once.
- Order: retry, breaker, bulkhead, timeout. Honour `Retry-After`. Alert on retry and exhaustion rates.

### 138.11.3 Rate Limiting (Ch 62)

- Fixed window (2x at boundaries), sliding log, **sliding window counter** (default), **token bucket** (API default), leaky bucket.
- **Per client, not global;** global as backstop. Per-instance limits multiply by instance count.
- Local buckets plus periodic sync. **Fail open to a conservative local limit.**
- `Retry-After` on every 429, limit headers on every response, cheap rejection.
- Cost-based limits; **concurrency limits** often matter more; shed by priority under global overload.

## 138.12 Part 1, Operations, Security, and Protocols (Chapters 63 to 74)

### 138.12.1 Service Discovery (Ch 63)

- Instances appear and vanish continuously, so addresses must be looked up, not configured.
- **Client-side** (registry plus client balancing: Eureka, Consul) vs **server-side** (LB or DNS in front: Kubernetes Services).
- Registry entries are **leases with heartbeats;** deregistration lags death, so callers still need timeouts and retries.
- **Clients must cache the last known registry and fail static** if the registry is unavailable. The registry is off the request path.
- Kubernetes: DNS for the Service, endpoints from readiness. Readiness gates traffic; liveness only restarts.

### 138.12.2 Observability (Ch 64)

- Monitoring answers known questions; **observability lets you ask new ones** from logs, metrics, traces.
- Metrics: RED for services (rate, errors, duration), USE for resources (utilisation, saturation, errors). Golden signals add saturation.
- **Cardinality is the cost driver:** never put user ids or request ids in metric labels.
- Structured JSON logs with trace id and correlation id. Sample debug, never errors.
- **Alert on symptoms (SLO burn rate), not causes.** Multi-window burn-rate alerts; every alert actionable with a runbook.

### 138.12.3 Distributed Tracing (Ch 65)

- A trace is a tree of **spans**; context (trace id, span id, flags) propagates in headers (W3C `traceparent`).
- **Propagation breaks** at thread pools, async boundaries, and message queues unless carried explicitly.
- **Head sampling** is cheap but blind to errors; **tail sampling** keeps slow and failed traces at the cost of buffering.
- Span design: one per remote call and significant unit of work, with low-cardinality names and high-cardinality attributes.
- OpenTelemetry is the standard. Exemplars link a metric spike to a trace.

### 138.12.4 Authentication and Authorization (Ch 66)

- **AuthN = who you are; AuthZ = what you may do.** One decision on every request path.
- Sessions (server state, instant revocation) vs tokens (stateless, revocation is hard). API keys identify an application: hash them at rest, scope them, rotate them.
- RBAC for coarse roles, ABAC for attributes, **ReBAC (Zanzibar-style)** for sharing graphs.
- **Check authorisation on every object access** (IDOR is the classic hole). Deny by default.
- Passwords with bcrypt, scrypt, or Argon2; MFA; rate limit login.

### 138.12.5 OAuth2 and JWT (Ch 67)

- OAuth2 is **delegated authorisation;** OIDC adds identity (ID token). **Authorization Code + PKCE** for browsers and mobile; client credentials for services.
- JWT = header.payload.signature, base64url, **signed not encrypted.** Verify signature, `exp`, `iss`, `aud`; pin the algorithm (reject `none`).
- Short-lived access tokens (5 to 15 min) plus rotating refresh tokens; revocation via short TTL or a denylist.
- Asymmetric keys (RS256, ES256) with a JWKS endpoint and `kid` for rotation; cache keys and fail static.
- Store browser tokens in `HttpOnly`, `Secure`, `SameSite` cookies, not localStorage.

### 138.12.6 Transport Security and Encryption (Ch 68)

- Symmetric (AES-GCM) for bulk, asymmetric for key exchange and signatures, hashes for integrity.
- TLS 1.3: 1-RTT handshake, forward secrecy via ephemeral ECDHE, 0-RTT resumption is **replayable** (idempotent requests only).
- **mTLS** for service-to-service identity; automate certificate rotation; alert on expiry well ahead.
- Encryption at rest via **envelope encryption:** data keys encrypted by a KMS master key.
- HSTS, no TLS 1.0/1.1. Never roll your own crypto.

### 138.12.7 REST (Ch 69)

- Resources as nouns, HTTP methods as verbs; **GET safe, PUT and DELETE idempotent, POST not.**
- Status codes carry meaning: 201 with `Location`, 202 for async, 409 conflict, 422 validation, 429 with `Retry-After`.
- **Cursor pagination,** not offset. Idempotency keys on POST. ETags with `If-Match` for optimistic concurrency.
- Version in the URL or a header; add fields freely, never remove or repurpose them.
- Consistent error body (RFC 9457 problem details).

### 138.12.8 gRPC (Ch 70)

- Protobuf over HTTP/2: compact binary, generated clients, **four modes** (unary, server, client, bidirectional streaming).
- **Field numbers are the contract:** never reuse or renumber; add optional fields; `reserved` for removed ones.
- **Deadlines propagate** across calls; always set one.
- Long-lived HTTP/2 connections defeat L4 balancing: **use L7 or client-side balancing.**
- Ideal for internal service-to-service; browsers need gRPC-Web or a gateway.

### 138.12.9 GraphQL (Ch 71)

- One endpoint, client-specified shape: **no over- or under-fetching,** great for varied clients.
- **N+1 is the default:** use DataLoader batching per request.
- Protect with **query depth and complexity limits,** persisted queries, cost-based rate limits.
- HTTP caching is hard (POST, one URL): use persisted queries over GET or client normalised caches.
- Federation composes subgraphs; schema evolves by deprecation, not versions.

### 138.12.10 The HTTP Protocol Family (Ch 72)

- **HTTP/1.1:** one request at a time per connection, head-of-line blocking at the application layer; browsers open ~6 connections.
- **HTTP/2:** binary framing, multiplexed streams, HPACK header compression; **TCP head-of-line blocking remains** on loss.
- **HTTP/3:** QUIC over UDP, per-stream loss recovery, 1-RTT (0-RTT resumption) handshake, connection migration across networks.
- Head-of-line blocking solved twice, at two layers. HTTP/3 wins most on lossy mobile networks.
- Keep-alive and connection reuse matter more than protocol version for server-to-server calls.

### 138.12.11 WebSockets (Ch 73)

- Full-duplex over one TCP connection after an HTTP `Upgrade` handshake.
- **Stateful connections:** a connection gateway tier plus a pub/sub backplane (Redis, Kafka) to route messages to the right node.
- Heartbeats (ping/pong) detect dead peers; idle proxies and NATs drop silent connections.
- **Reconnect with jittered backoff** and resume from a last-seen sequence number; deploys must drain gradually.
- Capacity is concurrent connections (memory, file descriptors), not QPS.

### 138.12.12 Server Sent Events (Ch 74)

- **One-way** server-to-client stream over plain HTTP (`text/event-stream`).
- Built-in reconnect with `Last-Event-ID` resume; works through most proxies (disable buffering).
- Simpler than WebSockets when the client only listens: notifications, live scores, LLM token streaming.
- HTTP/1.1 limits ~6 connections per domain; HTTP/2 multiplexes them away.
- Choose WebSockets for bidirectional, low-latency client sends; SSE for server push; long polling as the fallback.

## 138.13 Part 2, Back of the Envelope Calculations (Chapters 75 to 79)

### 138.13.1 Capacity Planning and Traffic Estimation (Ch 75)

- Estimation exists to **pick an architecture class,** not to be precise. One significant figure, round aggressively.
- Chain: users, DAU, actions per user per day, requests per action, then per second. **A day is ~10^5 seconds** (86,400).
- **Peak = average x 2 to 10,** depending on diurnal shape and events. Design for peak, not average.
- Growth: compound monthly rate over the planning horizon (12 to 24 months); provision at ~70 percent of capacity.
- State assumptions out loud and write them down; the assumption is graded, not the arithmetic.

### 138.13.2 QPS and the Read Write Ratio (Ch 76)

- `QPS = DAU x actions per day / 86,400`. Then x peak factor.
- **The read:write ratio picks the architecture:** 100:1 says cache and replicas; 1:1 says partitioned writes and LSM stores.
- Count fan-out: one feed read may be 50 backend reads; one post may fan out to 1,000 inbox writes.
- Rough single-node ceilings: Postgres ~5k to 20k simple writes/s, Redis ~100k ops/s per core, one Kafka partition ~10 MB/s.
- QPS per instance from load tests, not guesses; instances = peak QPS / (per-instance QPS x 0.7).

### 138.13.3 Storage and Database Sizing (Ch 77)

- `Storage = items per day x size per item x retention x replication factor`, plus indexes (~1.2 to 2x).
- Media dominates text by orders of magnitude: estimate it separately and put it in object storage.
- **Know your units:** 1 KB row x 10^8 rows/day = 100 GB/day = ~36 TB/year raw.
- Working set (hot data) drives memory; total data drives disk and shard count.
- Shard count = max(storage / per-node capacity, write QPS / per-node write capacity), with headroom.

### 138.13.4 Memory, Cache Sizing, and CPU (Ch 78)

- **Cache size = working set,** often 20 percent of daily read keys x value size (the 80/20 heuristic). Add overhead (~1.5x for Redis per-key overhead).
- Hit ratio drives origin load: `(1 - H) x QPS` reaches the database.
- CPU: `cores = QPS x CPU time per request / target utilisation`. 10 ms CPU per request means ~100 req/s per core at 100 percent.
- JVM heap: live set x 2 to 3 for headroom; bigger heaps lengthen pauses.
- Connections and threads: Little's Law, `concurrency = QPS x latency`.

### 138.13.5 Bandwidth (Ch 79)

- `Bandwidth = QPS x payload size`, separately for ingress and egress, at peak. **Bytes x 8 = bits.**
- Video: bitrate x concurrent viewers; 1 million viewers at 5 Mbps = 5 Tbps, which only a CDN can serve.
- Egress is usually the expensive direction and the reason for CDNs and compression.
- Single NIC 10 to 25 Gbps; one server rarely pushes more than a few Gbps of real application traffic.
- Transfer time = size / bandwidth + RTTs; large payloads are bandwidth-bound, small ones RTT-bound.

## 138.14 Part 3, Low Level Design Foundations (Chapters 80 to 86)

### 138.14.1 Object-Oriented Programming (Ch 80)

- Four pillars: **encapsulation** (protect invariants), abstraction, inheritance, polymorphism.
- Encapsulation is the important one: objects own state and expose behaviour, not setters.
- **Prefer composition over inheritance;** inheritance couples to implementation and breaks under change.
- Polymorphism replaces type conditionals. Interfaces define seams.
- Immutable value objects (Java records) remove whole classes of concurrency and aliasing bugs.

### 138.14.2 SOLID Principles (Ch 81)

- **S**ingle responsibility: one reason to change. **O**pen/closed: extend without modifying.
- **L**iskov: subtypes must honour the base contract (Square is not a Rectangle with mutable sides).
- **I**nterface segregation: small role interfaces. **D**ependency inversion: depend on abstractions, inject them.
- They are heuristics against change cost, not laws. Apply where change actually occurs.
- Violations show up as large change radius and hard-to-test classes.

### 138.14.3 Creational Patterns: Singleton, Factory, Builder (Ch 82)

- **Singleton:** one instance; in Spring every bean already is one. Hand-rolled singletons hide global state and hurt testing; enum or holder idiom if you must.
- **Factory:** centralise which concrete class to create, keyed by type, often a map of strategies.
- **Builder:** many optional parameters, immutable result, validation in `build()`.
- Choose by the problem: hiding construction (factory), complex construction (builder), shared instance (DI container).
- Avoid the double-checked locking bug: needs `volatile`.

### 138.14.4 Behavioural Patterns: Observer, Strategy (Ch 83)

- **Strategy:** swap an algorithm behind an interface (pricing, routing, rate-limit algorithm). Replaces `switch` on type.
- **Observer:** subjects notify subscribers of changes; in-process pub/sub (Spring `ApplicationEventPublisher`).
- Observer pitfalls: ordering, exceptions in one listener, synchronous slowness, leaking listeners.
- Transactional events: `@TransactionalEventListener(phase = AFTER_COMMIT)` so listeners never see rolled-back changes.
- Observer in process becomes pub/sub across processes (Chapter 55).

### 138.14.5 Structural Patterns: Decorator, Adapter, Facade, Proxy (Ch 84)

- **Decorator:** same interface, added behaviour (caching, retries, metrics) by wrapping.
- **Adapter:** convert one interface to another; isolates third-party APIs (anti-corruption layer).
- **Facade:** simple interface over a complex subsystem.
- **Proxy:** same interface, controls access (lazy load, remote, security). Spring AOP and `@Transactional` are proxies; **self-invocation bypasses them.**
- Distinguish by intent: decorator adds, adapter converts, facade simplifies, proxy controls.

### 138.14.6 Repository and Dependency Injection (Ch 85)

- **Repository:** collection-like interface for aggregates; hides persistence from domain logic.
- Keep queries intention-revealing; avoid leaking ORM entities across boundaries; watch N+1 in lazy loading.
- **DI:** objects receive dependencies rather than constructing them; **constructor injection with final fields.**
- Enables testing with fakes, swapping implementations, and lifecycle management.
- Field injection hides dependencies and blocks immutability; avoid it.

### 138.14.7 UML for Engineers: Class, Sequence, and ER Diagrams (Ch 86)

- **Class diagram:** classes, attributes, methods, and relationships: association, aggregation (hollow diamond), composition (filled diamond), inheritance, realisation.
- **Sequence diagram:** participants over time; the best tool for request flows, retries, and async callbacks.
- **ER diagram:** entities, keys, cardinality (one-to-many, many-to-many via join table).
- Draw only what communicates a decision; Mermaid keeps diagrams in version control.
- In interviews: class diagram for LLD, sequence for flows, ER for data model.

## 138.15 Part 3, Low Level Design Case Studies (Chapters 87 to 96)

### 138.15.1 Parking Lot (Ch 87)

- Entities: `ParkingLot`, `Level`, `Spot` (by size), `Vehicle`, `Ticket`, `Payment`, `EntryGate`, `ExitGate`.
- **Strategy** for spot allocation and pricing; **factory** for vehicles or spots; singleton lot via DI.
- Concurrency: two gates claiming one spot; atomic claim (`compareAndSet` or a DB conditional update).
- Ticket lifecycle as a state machine: ACTIVE, PAID, EXITED, LOST.
- Extensions: reservations, EV charging, dynamic pricing via a new strategy, not new conditionals.

### 138.15.2 ATM (Ch 88)

- **State pattern:** Idle, CardInserted, PinVerified, TransactionSelected, Dispensing, Ejecting.
- Cash dispenser uses **chain of responsibility** over denominations.
- Debit the account before dispensing, with a compensating reversal if dispensing fails; idempotent transaction ids.
- Bank communication through an adapter; the ATM holds no authoritative balance.
- PIN attempts limited; card retained after N failures.

### 138.15.3 Hotel Booking (Ch 89)

- Entities: `Hotel`, `Room`, `RoomType`, `Reservation`, `Guest`, `Payment`, `Invoice`.
- Availability as **room-type inventory per night;** double booking prevented by an atomic conditional decrement or a unique (room, date) constraint.
- Hold with expiry, then confirm on payment: reserve, then commit.
- Pricing strategy per season and occupancy; cancellation policy as a strategy.
- State machine: HELD, CONFIRMED, CHECKED_IN, CHECKED_OUT, CANCELLED, NO_SHOW.

### 138.15.4 Library Management (Ch 90)

- `Book` (title, metadata) vs `BookItem` (physical copy, barcode): **type vs instance** is the key modelling insight.
- `Member`, `Loan`, `Reservation`, `Fine`; limits per member type.
- Observer notifies the next reservation holder when a copy returns.
- Fine calculation as a strategy; search via indexes by title, author, subject.
- Concurrency: two members borrowing the last copy; atomic status transition.

### 138.15.5 BookMyShow (Ch 91)

- Entities: `Movie`, `Theatre`, `Screen`, `Show`, `Seat`, `ShowSeat`, `Booking`, `Payment`.
- **Seat locking:** temporary hold with TTL (Redis `SET NX PX` or a `ShowSeat` status update with a version), confirm on payment, release on expiry.
- Never lock seats across the payment call without a timeout; holds expire automatically.
- Pricing per seat category and show via strategy.
- Idempotent booking confirmation; payment callbacks correlate by booking id.

### 138.15.6 Chess (Ch 92)

- `Board`, `Cell`, `Piece` hierarchy (King, Queen, ...), `Move`, `Player`, `Game`.
- **Polymorphism:** each piece implements `canMove`; no `switch` on piece type.
- Game state machine: ACTIVE, CHECK, CHECKMATE, STALEMATE, RESIGNED, DRAW.
- Move validation includes "does this leave my king in check?" via simulation on a copy.
- Command pattern for moves gives undo and move history.

### 138.15.7 Snake Game (Ch 93)

- `Board`, `Snake` (a **deque** of cells), `Food`, `Game`, `Direction`.
- Move: add new head; remove tail unless food was eaten. **A hash set of occupied cells** makes collision `O(1)`.
- Game loop at fixed tick; input queued and applied once per tick, rejecting reversal into itself.
- Food placement avoids occupied cells.
- Data structure choice is the design: deque plus set.

### 138.15.8 Elevator (Ch 94)

- `ElevatorController`, `Elevator`, `Request` (internal and external), `Direction`, `Door`.
- **Scheduling strategy:** SCAN/LOOK (keep direction until no requests ahead), nearest car for dispatch.
- Each elevator a state machine: IDLE, MOVING_UP, MOVING_DOWN, DOORS_OPEN, MAINTENANCE.
- Two sorted sets of pending floors (up and down) per car.
- Thread safety: dispatcher and car threads share request queues; use concurrent structures.

### 138.15.9 Vending Machine (Ch 95)

- **State pattern:** Idle, HasMoney, Dispensing, OutOfStock.
- `Inventory`, `Product`, `Coin`/`Note`, change-making (greedy for canonical denominations, with a check that change is possible **before** accepting).
- Refund on cancel or dispense failure.
- Admin operations for restocking; inventory updates atomic.
- Each state handles every event explicitly, rejecting invalid ones.

### 138.15.10 Food Delivery (Ch 96)

- `Customer`, `Restaurant`, `Menu`, `Order`, `OrderItem`, `DeliveryAgent`, `Payment`.
- Order state machine: PLACED, ACCEPTED, PREPARING, PICKED_UP, DELIVERED, CANCELLED.
- **Agent assignment as a strategy** (nearest, least loaded); observer notifies customer of state changes.
- Atomic assignment so two orders never claim one agent.
- Pricing (delivery fee, surge, coupons) via strategy or decorator chain.

## 138.16 Part 4, The System Design Interview Framework (Chapters 97 to 101)

### 138.16.1 The Framework and Clarifying Requirements (Ch 97)

- **Steps:** clarify, estimate, API, data model, high level design, deep dives, trade-offs and improvements.
- Clarify **functional scope** (3 to 5 core features, explicit non-goals) and **non-functional** numbers (DAU, latency, availability, consistency, geography).
- Ask the questions whose answers change the design; skip the rest.
- Estimate only what drives decisions: QPS, read:write, storage, bandwidth, cache size.
- Drive the conversation; check in at each phase boundary.

### 138.16.2 API and Database Design in an Interview (Ch 98)

- Write 3 to 6 endpoints with method, path, key fields, response, and **pagination and idempotency** where relevant.
- Data model from access patterns: entities, keys, indexes, and **the partition key.**
- Choose the store by access pattern and consistency need, and say why the others lose.
- Mention ids (UUIDv7 or Snowflake), timestamps in UTC, soft deletes where needed.
- Show the hot query and the index that serves it.

### 138.16.3 High Level Design, Caching, and Scaling (Ch 99)

- Start with a working simple design, then scale it: client, LB, stateless services, cache, database, queue, workers, object store, CDN.
- Walk one read and one write through the diagram.
- Add caching with a stated hit ratio and invalidation rule; add replicas and sharding with a stated key.
- **Every box answers "what breaks if I remove it?"**
- Name hot spots (celebrity, hot key) before the interviewer does.

### 138.16.4 Reliability, Failure Handling, and Security (Ch 100)

- For each component: what happens when it is slow, down, or wrong?
- Timeouts, retries with backoff and jitter, idempotency, circuit breakers, DLQs, graceful degradation.
- Replication and failover with stated RPO and RTO; multi-AZ by default, multi-region when asked.
- Security: TLS, authN at the gateway, authZ per object, rate limits, encryption at rest, secrets management.
- Observability: SLOs, golden signals, tracing, alerting on symptoms.

### 138.16.5 Trade-offs and Future Improvements (Ch 101)

- **State every decision as a trade:** "I chose X, which gives A at the cost of B, because requirement C."
- Name the alternative you rejected and when it would win.
- Bottlenecks at 10x and how you would address them.
- Improvements: analytics, multi-region, cost, ML ranking, but only after the core is solid.
- Close with a 30-second summary of the design and its key choices.

## 138.17 Part 5, Real World Case Studies (Chapters 102 to 129)

### 138.17.1 URL Shortener (Ch 102)

- Read-heavy (100:1 or more): **redirect path is cache plus key-value lookup;** 301 (cacheable, loses analytics) vs 302 (every click hits you).
- Short code: base62; 7 characters = 62^7 = ~3.5 trillion codes. Generate by **counter ranges per node** (no collisions) or hash plus collision check.
- Key-value store keyed by code; custom aliases need a uniqueness check (conditional insert).
- Analytics asynchronously via a click event stream, never on the redirect path.
- Abuse: rate limit creation, scan destination URLs, expiry.

### 138.17.2 WhatsApp (Ch 103)

- **Persistent connections** (WebSocket or custom over TCP) on a gateway tier; a session registry maps user to gateway.
- Message path: sender, gateway, chat service, store in recipient's inbox, push to online recipient or **queue for offline**, delete after delivery acknowledgement.
- Per-conversation ordering via sequence numbers; client-generated message ids for dedupe; sent, delivered, read receipts.
- Groups: fan-out on write for small groups (capped size); media via object store plus CDN, message carries the link.
- **End-to-end encryption (Signal protocol):** server routes ciphertext and cannot read it.

### 138.17.3 Instagram (Ch 104)

- Upload: client to object storage via pre-signed URL, async processing into multiple resolutions, CDN delivery.
- Metadata in a sharded relational or wide-column store keyed by user; follows graph separately.
- Feed: precomputed per user (fan-out on write) with a hybrid for celebrities (Chapter 105).
- Likes and counts: sharded counters or approximate counts, eventual consistency acceptable.
- Ids that sort by time (Snowflake-style) so feeds page by id.

### 138.17.4 News Feed: Facebook and Twitter Timeline (Ch 105)

- **Fan-out on write** (push to followers' timelines): fast reads, expensive for celebrities.
- **Fan-out on read** (pull at read time): cheap writes, slow reads.
- **Hybrid:** push for normal users, pull and merge for celebrities at read time. The standard answer.
- Timelines as capped lists of post ids in Redis; hydrate posts from cache; rank as a separate stage.
- Inactive users skip fan-out; rebuild on login.

### 138.17.5 YouTube (Ch 106)

- Upload: resumable chunked upload to object storage, then a **transcoding pipeline** (DAG of jobs) into many resolutions and codecs.
- **Adaptive bitrate streaming** (HLS/DASH): video split into segments, manifest lists renditions, client switches by bandwidth.
- Delivery from CDN; popular content cached at the edge, long tail from origin.
- Metadata in sharded SQL, views counted asynchronously, search and recommendations as separate systems.
- Storage dominated by video renditions; dedupe and cold-tier old content.

### 138.17.6 Netflix (Ch 107)

- **Control plane in the cloud** (catalogue, accounts, recommendations, playback authorisation) vs **data plane on its own CDN** (Open Connect appliances inside ISPs).
- Content pre-positioned on appliances during off-peak hours based on predicted popularity.
- Microservices with resilience as a design principle: timeouts, fallbacks, bulkheads, chaos engineering (Chaos Monkey).
- Personalisation everywhere, including artwork; heavy A/B testing.
- Multi-region active-active with traffic evacuation drills.

### 138.17.7 Video Streaming Infrastructure (Ch 108)

- Pipeline: ingest, transcode (per-title encoding ladders), package into segments (HLS/DASH, CMAF), DRM, CDN.
- **Segment length trades latency vs efficiency:** 2 to 6 s typical; low-latency HLS uses partial segments.
- Live: ingest via RTMP or SRT, real-time transcode, short segments, glass-to-glass latency budget.
- CDN tiering (edge, mid-tier, origin shield) protects origin; request collapsing on popular segments.
- QoE metrics: start time, rebuffer ratio, bitrate, failures.

### 138.17.8 Google Drive and Dropbox (Ch 109)

- Files split into **content-addressed chunks** (e.g. 4 MB, hashed): dedupe, delta sync, resumable upload.
- **Metadata service** (file tree, versions, chunk lists) is the strongly consistent core; blocks in object storage.
- Sync: client watches local changes, uploads missing chunks, commits a new version; other clients notified via long poll or push and pull deltas.
- Conflicts: detect via version on commit; create a "conflicted copy" rather than silently merging.
- Sharing and permissions as an ACL graph; quotas per user.

### 138.17.9 Distributed File Storage (Ch 110)

- GFS/HDFS shape: **metadata master** (namespace, chunk locations) plus **chunk servers** storing large chunks (64 to 128 MB) replicated 3x.
- Clients get locations from the master, then stream data directly to chunk servers: master off the data path.
- Replication pipeline across racks; re-replication on node loss; checksums per block.
- Master is the bottleneck and SPOF: HA with standby and shared edit log; federation for scale.
- Object stores (S3) trade POSIX semantics for flat keys, erasure coding, and massive scale.

### 138.17.10 Gmail (Ch 111)

- Inbound via SMTP gateways, spam and malware filtering, then delivery to the user's mailbox shard.
- Mailbox data partitioned by user; message bodies and attachments in blob storage; labels as metadata.
- **Search index per user** (inverted index) updated asynchronously.
- Outbound queues with retries and backoff; SPF, DKIM, DMARC for authentication.
- Push to clients via sync protocols; threads computed from headers.

### 138.17.11 Slack (Ch 112)

- Channels as the unit: messages stored per channel, ordered, paginated by timestamp or id.
- **Real-time via WebSocket gateways;** a channel membership service routes messages to connected members' gateways.
- Workspaces as tenants: shard data by workspace (with large-enterprise splits).
- Unread counts and mentions via per-user read cursors.
- Search, file uploads, integrations (webhooks, bots) as separate services; messages flow through a job queue for async work.

### 138.17.12 Reddit (Ch 113)

- Posts and comments as trees; comment trees loaded with depth and count limits.
- **Ranking:** hot (votes decayed by age), top, new, controversial; precomputed listings cached per subreddit and sort.
- Votes: high write rate, aggregated asynchronously; vote counts eventually consistent and fuzzed against manipulation.
- Heavy caching of listings and post pages; queue-based async processing for votes and comments.
- Moderation, spam filtering, and rate limits per user and community.

### 138.17.13 Bluesky and Federated Social (Ch 114)

- **Federation:** identity and data are not owned by one server. ActivityPub (Mastodon) federates server-to-server via inbox delivery.
- AT Protocol (Bluesky): **personal data servers** host signed repositories; **relays** aggregate a firehose; **app views** build feeds and indexes.
- Portable identity via DIDs, so users can move hosts without losing followers.
- Custom feed generators consume the firehose and return ranked post lists.
- Trade-offs: moderation across operators, eventual consistency across nodes, duplicated indexing cost.

### 138.17.14 Spotify (Ch 115)

- Audio files encoded at several bitrates, stored in object storage, delivered via CDN with client caching and prefetch of the next track.
- Catalogue and metadata services; playlists as ordered collections with collaborative edits.
- **Recommendations** (Discover Weekly) from batch pipelines over listening history; collaborative filtering plus audio and text models.
- Play events streamed for royalties, analytics, and recommendations; royalties need exactly-once-effect accounting.
- Offline mode with encrypted downloads and licence checks.

### 138.17.15 Airbnb (Ch 116)

- Search: **geo and date availability** with filters; listings indexed in a search engine with geospatial queries.
- Availability calendar per listing per night; booking prevents double booking with a conditional update or unique constraint.
- Booking flow as a **saga:** hold dates, authorise payment, confirm with host, capture payment later.
- Payments with idempotency keys; payouts to hosts after check-in.
- Pricing suggestions, reviews, messaging as separate services.

### 138.17.16 Uber and Ride Sharing (Ch 117)

- Drivers send **location every few seconds:** high write rate into an in-memory geospatial index (geohash, quadtree, or H3 cells).
- Matching: find nearby available drivers by cell and neighbours, rank by ETA, offer to one driver with a timeout.
- Trip state machine with a single owner; **driver assignment must be atomic** (no double dispatch).
- Surge pricing from supply and demand per cell.
- Partition by city or region; location writes go to memory and a stream, not straight to a relational database.

### 138.17.17 Tinder (Ch 118)

- Recommendation deck: candidates filtered by location (geosharded), preferences, and already-swiped history; precomputed in batches.
- **Swipes are high-volume writes;** a match occurs when both have liked: check the reverse like on write.
- Swipe history in a key-value store; Bloom-filter-like structures to exclude seen profiles cheaply.
- Matches trigger notifications and open a chat channel (WebSocket).
- Ranking by desirability and activity; images via CDN.

### 138.17.18 Amazon E-commerce (Ch 119)

- Services: catalogue, search, cart, inventory, pricing, order, payment, fulfilment, recommendations.
- **Cart is highly available** (Dynamo heritage: merge conflicting carts rather than lose adds).
- **Inventory reservation** at checkout with a conditional decrement; oversell policy per product.
- Order placement as a saga: reserve, authorise, confirm, then async fulfilment.
- Product pages assembled from many services with timeouts and fallbacks; heavy caching and CDN.

### 138.17.19 Search Engine (Ch 120)

- Crawl (frontier with politeness per host, dedupe via fingerprints), parse, index, rank, serve.
- **Inverted index:** term to posting list of document ids, sharded by document with scatter-gather queries.
- Ranking in stages: cheap retrieval (BM25), then expensive re-ranking on the top few hundred.
- Freshness tiers: a small real-time index merged with a large batch index.
- Autocomplete from a prefix structure (trie or sorted prefixes) built from query logs; results cached heavily.

### 138.17.20 Payment Gateway and the Stripe Flow (Ch 121)

- Flow: client tokenises card (PCI scope reduction), merchant creates PaymentIntent, gateway authorises with the network, later **captures**, settles, pays out.
- **Idempotency keys on every mutating API;** a timeout to the card network means unknown: query, never blind retry.
- **Double-entry ledger** as the source of truth: immutable entries, balanced debits and credits.
- Webhooks for async status, signed, retried with backoff, consumers idempotent.
- Daily reconciliation against processor and bank files catches what code misses.

### 138.17.21 Notification Service (Ch 122)

- Channels: push (APNs, FCM), SMS, email, in-app. **Accept fast, deliver async** via per-channel queues and workers.
- User preferences, quiet hours, and frequency caps checked before sending; templates rendered per locale.
- Dedupe by notification id; retries with backoff per provider; DLQ for permanent failures.
- Rate limit per user and per provider; priority lanes so OTPs are not stuck behind marketing.
- Track delivery and engagement; handle provider token invalidation.

### 138.17.22 Distributed Cache (Ch 123)

- Partition keys with **consistent hashing** and virtual nodes; replicate for availability.
- Each node: hash map plus eviction (LRU or LFU), TTLs, memory limit.
- Client library or proxy routes keys; membership via gossip or a coordinator.
- Hot keys: replicate to multiple nodes or use client-side L1 caching.
- Failure: a lost node is a partial cold cache; protect the database with single-flight and admission control.

### 138.17.23 Ticket Booking (Ch 124)

- **Flash-sale contention** on a few thousand seats: a virtual waiting room meters users into the booking path.
- Seat hold with TTL via atomic conditional update or Redis; confirm on payment; expire holds automatically.
- **Never oversell:** the seat row (or counter) is the serialisation point, with a unique or conditional constraint.
- Payment as a saga with release on failure; idempotent confirmation.
- Read paths (event pages, seat maps) cached and served stale-tolerant; only the claim is strongly consistent.

### 138.17.24 Online Multiplayer Game (Ch 125)

- **Authoritative server** simulates the game at a fixed tick rate; clients send inputs, receive state snapshots.
- UDP-based protocols for latency; client-side prediction and server reconciliation; entity interpolation; lag compensation.
- Matchmaking by skill and region; game servers allocated per match and placed close to players.
- State delta compression to fit bandwidth; anti-cheat via server authority.
- Persistent data (inventory, ranks) in databases, outside the tick loop.

### 138.17.25 Google Docs: Real-time Collaboration (Ch 126)

- Concurrent edits merged with **Operational Transformation** (central server orders ops) or **CRDTs** (merge anywhere, offline friendly).
- Each document has a single **session owner** that sequences operations; clients send ops with the revision they are based on.
- Clients apply locally first (optimistic), transform incoming ops against pending ones.
- Persist the op log plus periodic snapshots; presence and cursors are ephemeral.
- Route all collaborators of a document to one server by document id.

### 138.17.26 Zoom (Ch 127)

- Media over UDP (RTP/SRTP), signalling over WebSocket or HTTPS; NAT traversal with STUN, TURN fallback.
- **SFU (selective forwarding unit)** routes streams without decoding: scales better than mesh and cheaper than an MCU that mixes.
- **Simulcast:** senders publish several qualities; the SFU forwards the right layer per receiver bandwidth.
- Meetings placed in the region nearest participants; cascading SFUs for global meetings.
- Jitter buffers, FEC, and packet loss concealment trade latency for smoothness.

### 138.17.27 Apple AirTags (Ch 128)

- **Crowdsourced finding:** nearby Apple devices hear a tag's Bluetooth beacon and upload an encrypted location report.
- **Privacy by design:** the tag broadcasts rotating public keys; finders encrypt the location with them; only the owner holds the private key to decrypt.
- Server stores encrypted reports indexed by a hash of the public key; it cannot see locations or link reports to owners.
- Owner devices derive the sequence of keys and query for reports by key hash.
- Anti-stalking: unknown-tracker alerts and rotation schedules.

### 138.17.28 ChatGPT Architecture, Meta Serverless, Cloudflare PostgreSQL Scaling (Ch 129)

- **LLM serving:** GPU-bound inference; continuous batching, KV-cache memory management, token streaming over SSE; rate limits in tokens, not requests; capacity is GPU memory and throughput.
- Conversation state in a database, prompt assembly with retrieval, safety filters before and after generation.
- **Meta serverless (XFaaS-style):** a shared function platform that runs functions across regions, defers and time-shifts delay-tolerant work to smooth peaks, and protects downstreams with back-pressure.
- **Cloudflare PostgreSQL:** connection pooling (PgBouncer) at scale, careful handling of noisy tenants, replication and failover automation, and the limits of one primary.
- Common thread: scarce resources (GPUs, connections, peak capacity) drive the architecture.

## 138.18 The Last-Night List

If you read only one section the night before, read this one.

```
ESTIMATION        86,400 s/day ~ 10^5. Peak = 2 to 10x average.
                  QPS = DAU x actions / 10^5. Storage = items x size x retention x RF.
LATENCY           R = S / (1 - utilisation). Run at 60 to 75 percent.
                  Fan-out slow fraction = 1 - (1 - p)^N.
LITTLE'S LAW      in-flight = rate x latency. Sizes pools and threads.
AVAILABILITY      series multiply; parallel 1 - product(1 - A).
                  99.9 = 43 min/month. 99.99 = 4.3 min/month.
QUORUM            R + W > N. Majority = floor(N/2) + 1. 2f+1 tolerates f.
CONSISTENCY       choose per operation. Strong where scarce or money.
DUPLICATES        at-least-once + idempotency key = exactly-once effect.
DUAL WRITE        never. Outbox or CDC.
RETRIES           full jitter, cap, budget ~10 percent, one layer, idempotent target.
TIMEOUT           = unknown. Query the outcome.
CACHE             cache-aside, TTL + delete on write, jitter, single-flight.
SHARD KEY         user or tenant. Never time alone. Never % N.
ORDERING          per partition only. Key by the entity.
HOT KEY           cache, replicate, salt, or split.
FAN-OUT           hybrid push/pull for celebrities.
LOCKS             leases + fencing tokens, or a unique constraint.
RATE LIMIT        per client, token bucket, Retry-After, fail open to local limit.
TRADE-OFF         "X gives A at the cost of B, because requirement C."
```

---

**Next chapter: Chapter 139, Interview Cheat Sheets.** The same material reorganised for the interview room: the framework on one page, the standard components and when to reach for them, the numbers every engineer should know, and the patterns that answer each common problem type.
