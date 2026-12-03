# Chapter 135: One Hundred Intermediate Questions

Chapter 134 asked what things are. This chapter asks how they behave under pressure: **which of two reasonable designs you would choose and why, where the race condition hides, what the arithmetic says, and what breaks first.** These are the questions that separate someone who has read about a concept from someone who could apply it on a real system.

Work through them the same way as Chapter 134, but expect to write more. Many of these questions have no single correct answer, only better and worse reasoning, so judge your answer by whether it names the trade-off, quantifies it where possible, and states the condition under which the opposite choice would be right. Where a question involves a calculation, do the calculation before reading the answer; the habit of putting numbers on a claim is most of what this level tests. Every question cites the chapter that covers it, and none repeats a question from Chapter 134.

The questions are numbered 1 to 100 across eleven themed sections in the order of the book. The running tracking platform (shipments, tracking codes, bookings, warehouses, a public tracking API, Spring Boot services, PostgreSQL, Redis, Kafka) is the default setting unless a question names a case study.

## 135.1 Requirements and System Properties (Chapters 5 to 13)

**Q1. How do you turn "the tracking API must be fast and reliable" into requirements you can test, and what are SLIs, SLOs, and SLAs?** *(Chapters 6 and 10)*

Start by choosing what to measure from the user's point of view. A service level indicator (SLI) is that measurement: the proportion of tracking lookups that return a successful response within 300 ms, measured at the load balancer. A service level objective (SLO) is the internal target for the SLI over a window: 99.9% of lookups succeed within 300 ms over a rolling 30 days. A service level agreement (SLA) is the external contract, usually looser than the SLO, with consequences such as service credits if breached: 99.5% monthly. **The SLO is deliberately tighter than the SLA so that you notice and react before you owe anyone money.** Good SLIs measure what users experience (success and latency at the edge), not internal proxies like CPU. Each one names the metric, the threshold, the measurement point, and the window, so a load test or a dashboard can say yes or no.

**Q2. A service handles 2,000 requests per second with an average latency of 150 ms. How many requests are in flight, and what happens if a dependency slows the latency to 2 seconds?** *(Chapter 8)*

Little's Law says the average number in the system equals arrival rate times time in the system: L = λW. So 2,000 × 0.15 = 300 requests in flight. Across 10 instances that is 30 per instance, comfortably inside a 200-thread Tomcat pool. If a dependency slows and latency rises to 2 seconds while arrivals stay at 2,000 per second, in-flight requests rise to 2,000 × 2 = 4,000, or 400 per instance. **The pool of 200 is exhausted, new requests queue, queueing adds latency, and latency adds more in-flight requests,** so the service collapses without any change in traffic. This is why timeouts, circuit breakers, and concurrency limits matter: they cap W, which caps L. It also shows how to size pools: from the latency you must tolerate, not from the request rate alone.

**Q3. A page fans out to 100 backend calls in parallel, and each backend is slow (over one second) for 1% of requests. What fraction of page loads are slow?** *(Chapter 7)*

The page is fast only if all 100 calls are fast. The probability that one call is fast is 0.99, so all 100 are fast with probability 0.99^100 ≈ 0.366. **About 63% of page loads hit at least one slow call and are therefore slow,** even though each backend is "99% fast". The backend's p99 becomes the page's typical latency. This is tail latency amplification, described in Dean and Barroso's "The Tail at Scale". Remedies attack either the fan-out or the tail: reduce the number of calls per request (batch them, cache aggregated results), tighten backend tail latency (avoid garbage collection pauses, isolate noisy neighbours), and use hedged requests, which send a duplicate request to another replica if the first has not answered within, say, the p95, and use whichever answers first, at a small cost in extra load.

**Q4. Why does throughput often fall, rather than level off, when a system is pushed past saturation?** *(Chapters 8 and 9)*

Intuition says a saturated server should keep serving at its maximum rate while excess requests wait. In practice useful throughput drops. Queues grow, so requests wait longer than the client's timeout; the server finishes work for clients that have already given up, which is wasted capacity. Clients retry, adding load. Long queues hold memory and connections, increasing garbage collection and context switching. Lock contention and cache thrashing rise with concurrency. **The system ends up busy doing work whose results nobody receives, so goodput (useful completed requests) falls toward zero while utilisation stays at 100%.** The fix is to keep the system out of that regime: bound queues and concurrency, reject excess load early and cheaply (load shedding with 503 or 429), drop requests whose deadline has already passed, and make clients back off. A system that rejects 20% quickly serves the other 80% well.

**Q5. Two instances each have 99% availability. What is the availability of the pair, and why is the real figure usually lower?** *(Chapters 10 and 13)*

If the service works when at least one instance works, it fails only when both fail. Assuming independence, that probability is 0.01 × 0.01 = 0.0001, so the pair is 99.99% available. In general, n redundant copies give 1 - (1 - a)^n. **The catch is the independence assumption.** Two instances in the same availability zone share power, network, and the zone's failure; two instances running the same build share the same bug; both depend on the same database, DNS, and configuration push; and a failure of one doubles the load on the other, which may then fail too. Real redundancy therefore means separate failure domains (zones, regions), staggered deploys, enough capacity for each survivor to carry the full load (N+1 planning), and removing shared dependencies or making them redundant as well.

**Q6. What is an error budget, and how does it change release decisions?** *(Chapters 10 and 11)*

An error budget is the amount of unreliability an SLO permits: with a 99.9% success SLO over 30 days, 0.1% of requests may fail, or about 43 minutes of full downtime equivalent. **It reframes reliability as a resource to spend rather than a quantity to maximise.** While budget remains, teams ship features at full speed and accept the risk that comes with change. When the budget is exhausted, the policy (agreed in advance) shifts effort to reliability: freeze risky launches, fix the causes of recent incidents, improve rollout safety. This resolves the standing conflict between product teams wanting speed and operations teams wanting stability with an objective number both agreed to. It also prevents over-investment: if users are satisfied at 99.9%, spending engineering time to reach 99.99% may buy nothing they value. Google's SRE books describe the practice in detail.

**Q7. Availability can be written as MTBF / (MTBF + MTTR). Why does reducing MTTR often pay off more than increasing MTBF?** *(Chapters 10 and 11)*

MTBF is the mean time between failures, MTTR the mean time to recover. Suppose the tracking service fails once a month (MTBF about 720 hours) and takes 1 hour to recover: availability is 720 / 721 ≈ 99.86%. Doubling MTBF to two months gives 1,440 / 1,441 ≈ 99.93%. Halving MTTR to 30 minutes gives 720 / 720.5 ≈ 99.93%, the same improvement. **But halving MTTR is usually far more achievable:** better alerting cuts detection time, automated failover cuts minutes to seconds, one-click rollback cuts recovery from a bad deploy, and runbooks shorten diagnosis. Making failures rarer means preventing every possible cause, many of which you cannot anticipate. At scale failures are constant, so the systems with the best availability are those that recover in seconds, not those that never fail.

**Q8. What do RPO and RTO mean, and how do replication choices determine them?** *(Chapters 12 and 48)*

The recovery point objective (RPO) is how much recently written data you can afford to lose, measured as time: an RPO of zero means no acknowledged write may be lost. The recovery time objective (RTO) is how long recovery may take. **Replication mode sets the RPO.** With asynchronous replication to a standby, writes acknowledged by the primary but not yet shipped are lost if the primary dies, so RPO equals the replication lag at that moment, usually under a second but unbounded under load. Synchronous replication to at least one other machine gives an RPO of zero for single-machine failures, at the cost of write latency. Backups alone give an RPO equal to the time since the last backup plus any log archiving gap. RTO is set by detection time plus failover or restore time: a hot standby with automated promotion achieves tens of seconds; restoring a multi-terabyte backup can take hours.

**Q9. Give an example of graceful degradation on the tracking platform, and explain what makes it possible.** *(Chapter 13)*

The shipment detail page shows status history (core), an estimated delivery time from a prediction service (useful), and recommended add-on services (optional). If the prediction service is slow or down, the page should still render the history with "estimate unavailable" rather than fail entirely, and the recommendations should simply be omitted. **Graceful degradation means deciding in advance which features are core and which can be dropped, then engineering each optional dependency so its failure is contained.** That requires a timeout on each call, a circuit breaker so a dead dependency is not retried on every request, a fallback value (a cached estimate, or none), and bulkheads (separate thread pools or semaphores) so a slow optional dependency cannot consume the threads the core path needs. Under heavy load the same idea extends to deliberately turning off expensive optional features to protect the core.

## 135.2 Consistency, Transactions and Idempotency (Chapters 14 to 20)

**Q10. A booking store has two replicas in different zones, and the network between them fails. Walk through what a CP system and an AP system each do.** *(Chapter 14)*

Clients in zone A reach replica A, and clients in zone B reach replica B, but A and B cannot talk. A CP system requires a majority (or the designated leader) to accept a write. With only two replicas neither side has a majority unless one is designated leader, so at least one side refuses writes and possibly reads, returning errors; clients there experience an outage, but no slot can ever be booked twice. **This is why consensus systems use three or five replicas: a partition then leaves a majority on one side that can continue.** An AP system lets both replicas keep accepting writes. Customers in both zones can book, but both might book the last slot at 14:00. When the partition heals, the replicas exchange writes and must resolve the conflict, perhaps by last write wins (silently dropping one booking) or by flagging both for a human. For bookings, the CP behaviour is usually right; for status lookups, AP is.

**Q11. What is the difference between linearizability and serializability?** *(Chapters 16 and 19)*

Linearizability is a recency guarantee about single objects: every operation appears to take effect atomically at some instant between its start and end, so once a write completes, every later read, from anyone, sees it. It concerns real time and one register at a time. Serializability is an isolation guarantee about transactions over many objects: the outcome of concurrent transactions equals some serial order of them, but that order need not match real time; a transaction may be ordered as if it ran before another that actually committed earlier. **Linearizability is about "latest value", serializability about "no interleaving anomalies".** A system can provide one without the other. Strict serializability provides both, which is what Google Spanner offers using synchronised clocks with bounded uncertainty (TrueTime). The distinction matters when a design assumes "serializable" means a read sees the most recent commit; it does not have to.

**Q12. Name the read anomalies that weaker isolation levels permit, and which level prevents each.** *(Chapter 16)*

A dirty read sees another transaction's uncommitted change; read committed prevents it, and it is the minimum level in PostgreSQL. A non-repeatable read reads the same row twice in one transaction and gets different values because another transaction committed in between; repeatable read prevents it. A phantom re-runs a query with a condition and finds new rows matching it; the ANSI standard requires serializable to prevent phantoms, though PostgreSQL's repeatable read (snapshot isolation) prevents them for reads. A lost update happens when two transactions read a value, both modify it, and one overwrites the other; read committed allows it, PostgreSQL's repeatable read detects it and aborts one transaction, and explicit locking prevents it at any level. Write skew, where two transactions read overlapping data and write different rows that together break a rule, survives snapshot isolation and needs serializable. **Defaults matter:** PostgreSQL defaults to read committed and MySQL InnoDB to repeatable read, so many applications run with anomalies their developers believe impossible.

**Q13. Two dispatchers update the same shipment at once and one change is silently lost. Show two ways to fix it.** *(Chapters 16 and 19)*

The bug: both read the shipment, each changes a different field in memory, and both write the whole row; the second write erases the first. Pessimistic locking takes a row lock when reading, so the second dispatcher waits: `SELECT * FROM shipment WHERE id = ? FOR UPDATE` inside the transaction. It is simple and correct, but holds locks for the whole read-modify-write, which hurts under contention or if a user is involved. Optimistic locking adds a version column and makes the write conditional:

```sql
UPDATE shipment
SET status = 'ON_HOLD', assigned_driver = ?, version = version + 1
WHERE id = ? AND version = ?;
-- 0 rows updated means someone else changed it first: reload and retry, or report a conflict
```

In JPA, a field annotated `@Version` makes Hibernate generate exactly this and throw `OptimisticLockException` on a stale write. **Optimistic locking suits low-contention cases with long think times, such as a user editing a form; pessimistic locking suits short, high-contention updates.** A third option, where possible, is an atomic update that needs no read: `UPDATE ... SET count = count + 1`.

**Q14. What is write skew? Give a tracking platform example and a fix.** *(Chapter 16)*

Write skew occurs when two concurrent transactions each read the same set of data, each decide based on it, and each write a different row, so neither overwrites the other but together they violate an invariant. Rule: a driver may have at most two active routes. The driver has one. Two dispatchers, in concurrent transactions, each run `SELECT count(*) FROM route WHERE driver_id = 7 AND active`, each see 1, and each insert a new route. Both commit, and the driver has three. **Snapshot isolation does not catch this, because the two transactions wrote different rows and never conflicted on any single one.** Fixes: run the transaction at `SERIALIZABLE` in PostgreSQL, whose serializable snapshot isolation detects the dependency and aborts one (the application must then retry); lock a shared row both transactions must touch, such as `SELECT ... FROM driver WHERE id = 7 FOR UPDATE`, which serialises them; or keep a counter column on the driver row with a `CHECK (active_routes <= 2)` constraint, turning the rule into a single-row conflict.

**Q15. A customer refreshes the tracking page and sees "Delivered", then refreshes again and sees "Out for delivery". What guarantee is missing, and how do you provide it?** *(Chapter 18)*

Monotonic reads: once a user has seen a value, later reads should not return an older one. The cause is that consecutive requests went to different read replicas with different lag; the first had applied the delivery event and the second had not. **Each read is individually "eventually consistent", yet the sequence looks like time going backwards, which users read as a bug.** Fixes: route each user (or each tracking code) consistently to the same replica, for example by hashing, so their view only moves forward unless that replica fails; or have the client remember the highest version or replication log position it has seen (returned in a response header or cookie) and have the server only answer from a replica that has reached at least that position, otherwise falling back to the primary; or include a version number on the shipment and have the client ignore responses older than what it already displays.

**Q16. In an eventually consistent store, two replicas accept conflicting updates to the same key. What are the ways to converge?** *(Chapters 18 and 45)*

Last write wins (LWW) attaches a timestamp to each write and keeps the highest. It is simple and always converges, but it silently discards one write, and clock skew can make it discard the genuinely later one; Cassandra uses it per column. Version vectors (vector clocks) track causality per replica, so the store can tell whether one write supersedes the other or whether they were truly concurrent; concurrent versions are kept as siblings and returned to the application to merge, as Amazon's original Dynamo did for the shopping cart. Conflict-free replicated data types (CRDTs) are data structures designed so that concurrent operations merge deterministically without coordination: counters that sum per-replica increments, sets with add and remove semantics, sequences for text. **The choice depends on whether losing an update is acceptable;** if not, either merge with application knowledge, use a CRDT, or avoid the conflict entirely by routing all writes for a key to one leader.

**Q17. Kafka delivers at least once. Write an idempotent consumer that records each tracking event exactly once in PostgreSQL.** *(Chapters 20 and 53)*

The consumer may receive an event twice: after a rebalance, or when it processes a batch and crashes before committing offsets. Make the effect idempotent by recording the event's unique ID in the same database transaction as the side effect:

```java
@KafkaListener(topics = "tracking-events", groupId = "event-recorder")
@Transactional
public void onEvent(TrackingEvent event) {
    int inserted = jdbc.update(
        "INSERT INTO processed_event (event_id, processed_at) VALUES (?, now()) " +
        "ON CONFLICT (event_id) DO NOTHING", event.eventId());
    if (inserted == 0) {
        return; // duplicate: already applied, skip
    }
    jdbc.update(
        "INSERT INTO tracking_event (shipment_id, status, occurred_at, location) VALUES (?, ?, ?, ?)",
        event.shipmentId(), event.status(), event.occurredAt(), event.location());
}
```

**Because the dedup row and the event row commit or roll back together, a crash at any point either leaves both (and the redelivery is skipped) or neither (and the redelivery applies it).** Offsets are committed after the transaction. The producer must assign the event ID once, at the source, so redelivered copies carry the same ID. The `processed_event` table can be pruned after a period longer than any plausible redelivery delay. A natural unique key on the business table (shipment ID plus scan ID) achieves the same thing without a separate table.

**Q18. Design the server-side storage for idempotency keys on `POST /bookings`. What edge cases must it handle?** *(Chapter 20)*

Store per key: the key itself scoped by client (two customers may choose the same UUID), a hash of the request body, a status (`IN_PROGRESS` or `COMPLETED`), the stored response code and body, and timestamps. Flow: on arrival, insert the key with `IN_PROGRESS` using a unique constraint; if the insert wins, process the booking and, in the same transaction as the booking where possible, store the response and mark it `COMPLETED`. **Three edge cases matter.** A duplicate arrives while the first is still processing: return 409 or ask the client to retry shortly, never process it concurrently. The same key arrives with a different body: reject with 422, because the client has a bug and silently returning the old result would hide it. Processing fails with a retryable error: either delete the key so a retry can proceed, or store the failure only for non-retryable errors. Keys expire after a window, commonly 24 hours as in Stripe's API, which bounds storage.

**Q19. Where do Cassandra and a Spanner-like database fall in PACELC, and what does that mean for a designer?** *(Chapter 15)*

Cassandra is usually classed PA/EL: during a partition it stays available, and in normal operation its default consistency levels favour low latency over strong consistency. It lets you move along the scale per query with tunable consistency (`ONE`, `QUORUM`, `ALL`), so a write and read both at `QUORUM` with replication factor 3 overlap and see each other, at the cost of waiting for two replicas. A Spanner-style database is PC/EC: during a partition the minority side cannot commit, and in normal operation every write waits for a Paxos majority, often across zones or regions, so it pays latency for consistency all the time. **For the designer, PACELC turns an abstract property into a latency budget:** a strongly consistent cross-region write costs tens to hundreds of milliseconds every time, so you use it where correctness requires it (inventory, balances) and pick the latency side for everything else.

## 135.3 Scaling, Services and the Edge (Chapters 21 to 32)

**Q20. What do sticky sessions solve, and what problems do they create?** *(Chapters 23 and 30)*

Sticky sessions (session affinity) make the load balancer send all requests from a client to the same instance, usually via a cookie it sets. They let an application keep session state in local memory without a shared store, and they can improve cache locality. **The problems all come from breaking the interchangeability of instances.** Load becomes uneven, because a few heavy users pin to one instance and new instances added by autoscaling receive only new sessions. When an instance dies or is removed in a deploy, its users lose their sessions and are logged out or lose a cart. Rolling deploys must drain sessions slowly. And the application cannot be truly stateless, so every resilience technique that assumes it gets harder. The usual fix is to move session state to Redis or a signed token and turn affinity off; affinity is reasonable as a cache-locality optimisation only when losing it is harmless.

**Q21. The tracking service scales to 60 instances, each with a connection pool of 20, against one PostgreSQL primary. What goes wrong?** *(Chapters 21 and 37)*

60 × 20 = 1,200 potential connections. PostgreSQL's default `max_connections` is 100, and each connection is a separate backend process consuming memory, so even a raised limit of several hundred becomes a problem: performance degrades with many active connections because of contention and context switching, and a burst of autoscaling can make new instances fail at startup because connections are refused. **Horizontal scaling of the stateless tier moves the bottleneck to the stateful one, and connection count is often the first limit hit.** Fixes: a connection pooler such as PgBouncer in transaction mode between the services and PostgreSQL, multiplexing thousands of client connections onto a few dozen server connections; smaller per-instance pools sized by Little's Law (in-flight queries per instance, usually far fewer than 20); read replicas for read traffic; and caching to cut queries. A fast database with 50 busy connections beats a struggling one with 1,000 mostly idle ones.

**Q22. What is a modular monolith, and how does the strangler fig pattern move a system to services safely?** *(Chapters 25 and 26)*

A modular monolith is one deployable application whose code is divided into modules with explicit boundaries: each module owns its tables, exposes a public interface, and other modules may not reach into its internals or its data. It delivers most of the maintainability benefits of microservices without network calls, and its boundaries are the seams along which services could later be extracted. The strangler fig pattern migrates incrementally: put a routing layer (gateway or proxy) in front of the monolith, build one capability as a new service, route that capability's traffic to it, and repeat until the monolith has nothing left or only a stable core. **Each step is small, reversible by changing a route, and delivers value on its own,** unlike a big-bang rewrite, which must reproduce years of behaviour before delivering anything. The hardest part is usually the data: the new service needs its own store, kept in sync during the transition, often with change data capture.

**Q23. Why is a shared database between microservices considered an anti-pattern, and how do you answer queries that need data from several services?** *(Chapter 26)*

If the booking and billing services share tables, then a schema change by one team can break the other, neither can be deployed or scaled independently, and the database becomes a hidden coupling point through which one service's heavy queries slow the other. **You get the operational cost of microservices with the coupling of a monolith.** Each service should own its data and expose it only through its API or events. Cross-service queries then use one of three approaches. API composition: a component calls each service and joins the results in memory, simple but limited to small result sets and bound by the availability of all callees. A replicated read model: a service subscribes to other services' events and maintains its own local, query-shaped copy of the data it needs (CQRS), fast and independent but eventually consistent. A shared analytics store fed by change data capture, for reporting rather than request paths.

**Q24. A request passes synchronously through gateway, order, inventory, pricing, and payment services. What are the consequences, and how do you shorten the chain?** *(Chapters 26 and 10)*

Latency adds up along the chain, and the request is only as fast as the sum plus the slowest tail. Availability multiplies: five services at 99.9% give about 99.5%, roughly 44 hours of failure a year. Every hop needs its own timeout, and timeouts must shrink along the chain or a deep call times out after the caller has already given up. **A long synchronous chain also spreads failures: one slow service holds threads in all four upstream ones.** Ways to shorten it: make steps that do not need to finish before the user gets an answer asynchronous through events (payment capture, notifications); cache data that changes rarely so it need not be fetched per request (pricing tables); call independent services in parallel rather than in sequence; replicate the data a service needs locally rather than calling for it; and question service boundaries that force every request through many services, which may be drawn too finely.

**Q25. The service mesh retries failed calls three times, and the application also retries three times. What happens, and how should retries be configured with a mesh?** *(Chapters 27 and 61)*

The retries multiply: each application attempt goes through the sidecar, which makes up to three attempts, so one logical call becomes up to nine at the next hop, and more if the callee also calls through the mesh with retries. During a partial outage, that multiplies load on the struggling service exactly when it needs relief. **Retries must live at exactly one layer per hop, with a total budget.** With a mesh, the usual choice is to let the mesh own transport-level retries (connection failures, 503 from an overloaded instance, retrying on a different instance), configured with a small attempt count and retry budget, and remove application-level retries for the same errors; the application keeps responsibility for business-level decisions, such as whether an operation is idempotent enough to retry at all. Timeouts must also be consistent: the mesh's per-try timeout times the attempts must fit within the caller's overall deadline.

**Q26. How do the responsibilities of a load balancer, a reverse proxy, an API gateway, and a backend for frontend differ?** *(Chapters 28, 29 and 30)*

They overlap because they are all proxies, so separate them by purpose. A load balancer spreads traffic across instances of one service and removes unhealthy ones; its concern is distribution and health. A reverse proxy fronts servers generally: TLS termination, compression, static content, buffering, and hiding topology. An API gateway is a reverse proxy specialised for APIs: routing to many services, authenticating clients, rate limiting per client, versioning, and turning internal APIs into a coherent external product. A backend for frontend (BFF) is a thin service per client type (mobile app, web app, partner API) that aggregates and shapes calls to downstream services for that client's needs. **The gateway handles cross-cutting concerns identical for every client; the BFF handles client-specific composition.** Merging the two puts per-client business logic into shared infrastructure, which is the usual way gateways become bottlenecks owned by no team.

**Q27. When does least-connections outperform round robin, and what is "power of two choices"?** *(Chapter 30)*

Round robin assumes requests cost roughly the same and instances are equally fast. When request costs vary (a tracking lookup takes 5 ms, a bulk export 5 seconds) or one instance is degraded, round robin keeps sending it its full share, and requests pile up there. Least connections routes to the instance with the fewest in-flight requests, which naturally sends less work to slow or busy instances. **Its weakness at scale is that every balancer needs a current view of every backend's load, and many balancers acting on the same stale view all pick the same "least loaded" instance and overload it.** Power of two choices fixes that: pick two backends at random and send to the less loaded of them. Randomness prevents herding, and comparing two is enough to dramatically reduce maximum load compared with pure random, as Mitzenmacher's analysis shows. Envoy's least request balancer uses this approach by default.

**Q28. What is the difference between liveness and readiness checks, and why can a "deep" health check cause an outage?** *(Chapters 23 and 30)*

A liveness check answers "is this process broken beyond repair?"; failing it makes Kubernetes restart the container. A readiness check answers "should this instance receive traffic now?"; failing it removes the instance from the load balancer without restarting it, which is right during startup warm-up, during shutdown, or when it is temporarily overloaded. **If the liveness check queries the database, a slow database makes every instance fail liveness at once, Kubernetes restarts all of them, and the restart storm (cold caches, connection floods) turns a slow database into a full outage.** Liveness should check only the process itself. Readiness may consider critical dependencies, but carefully, since all instances failing readiness together also removes all capacity. For deploys, graceful shutdown completes the picture: on termination, fail readiness, wait for the load balancer to stop sending traffic, finish in-flight requests, then exit; Spring Boot supports this with `server.shutdown=graceful`.

**Q29. Why is DNS-based failover slow in practice, and how does anycast avoid the problem?** *(Chapter 31)*

DNS failover changes a record to point at a healthy region, but clients only see the change when their cached answer expires. Recursive resolvers sometimes cache beyond the TTL, browsers and operating systems have their own caches, and application runtimes may cache too: the JVM caches successful lookups for a period controlled by `networkaddress.cache.ttl`, and long-lived connections and connection pools keep using the old address regardless of DNS. **So recovery takes minutes to hours for a long tail of clients, not the TTL.** Anycast announces the same IP address from many locations using BGP; the internet's routing delivers each packet to the nearest announcing location. If a location fails, it withdraws its route and traffic flows to the next nearest within the time routing takes to converge, with no client-side caching involved because the address never changed. Large CDNs and DNS providers, Cloudflare among them, use anycast for exactly this reason.

**Q30. How should you design the CDN cache key and freshness rules for a public tracking endpoint?** *(Chapter 32)*

The cache key should include exactly what changes the response and nothing else. For `GET /v1/public/track/{code}`, that is the path; including query parameters such as tracking pixels or session IDs fragments the cache into near-unique entries, and a `Vary` header on something like `User-Agent` does the same. Normalise or strip irrelevant query parameters, and never cache responses that depend on authentication unless the key includes the identity. **Freshness should reflect the business tolerance:** `Cache-Control: public, max-age=30, stale-while-revalidate=60` lets the edge serve a response up to 30 seconds old and, for a further minute, serve the stale copy instantly while fetching a fresh one in the background, so users rarely wait for the origin. For explicit invalidation when a status changes, tag responses (surrogate keys or cache tags, supported by several CDNs) so one purge call removes every cached variant of that shipment.

## 135.4 Caching (Chapters 33 to 36)

**Q31. A hot cache key expires and 5,000 requests per second all miss at once. What happens, and what are three mitigations?** *(Chapter 34)*

Every request that misses in the same instant goes to the database to rebuild the same value, so a query the database serves once a minute suddenly arrives thousands of times in parallel. If the rebuild is expensive, the database slows, rebuilds take longer, more requests pile in, and the stampede can take it down. **Three mitigations, often combined.** Request coalescing: only one request per key rebuilds while the others wait for its result, using a short Redis lock (`SET key:lock token NX PX 5000`) across instances or a per-instance in-flight map. Probabilistic early refresh: each read near expiry has a small, rising chance of refreshing the value before it expires, so one request refreshes early instead of thousands at once. Serving stale while revalidating: keep the expired value and return it while a single background task fetches the new one. Adding jitter to TTLs prevents many keys from expiring together after a bulk load.

**Q32. In cache-aside, how can the cache end up holding stale data permanently, and how do you prevent it?** *(Chapter 34)*

A race between a reader and a writer. Reader A misses the cache and reads shipment status `IN_TRANSIT` from the database. Writer B updates the database to `DELIVERED` and deletes the cache key. Reader A, delayed by a pause, now writes `IN_TRANSIT` into the cache. **The cache holds a stale value with no further write coming to invalidate it, so it stays wrong until the TTL expires.** Updating the cache on write instead of deleting makes it worse, since two concurrent writers can land in either order. Mitigations: always delete rather than update on writes; keep a TTL as the backstop that bounds how long any stale value can live; delete again after a short delay (delayed double delete) to catch most such races; or attach a version to cached values and write with a conditional check so an older version cannot overwrite a newer one. For data that must never be stale, read it from the database, not a cache.

**Q33. Compare write-through, write-behind, and write-around caching.** *(Chapter 33)*

Write-through writes to the cache and the database synchronously as part of the same operation, so the cache always has recent writes and reads after a write hit. Writes are slower (two stores) and the cache fills with data that may never be read. Write-behind (write-back) writes to the cache and acknowledges immediately, flushing to the database asynchronously, often in batches. Writes are very fast and the database sees smoothed load, **but anything in the cache not yet flushed is lost if the cache fails, so it suits counters and metrics, not bookings.** Write-around writes only to the database and lets the cache be populated on the next read miss, which is what cache-aside does; it avoids filling the cache with write-once data like scan events nobody reads again, at the cost of a miss on the first read. The choice follows from whether recent writes are read soon and how much loss is tolerable.

**Q34. Attackers query random tracking codes that do not exist. Why does the cache not help, and what does?** *(Chapters 33 and 49)*

A cache stores found values; a code that does not exist returns nothing from the database, so nothing is cached and every request misses through to the database. This is cache penetration, and a flood of random codes turns the cache into a pass-through. **Two defences.** Negative caching stores a "not found" marker for the code with a short TTL (say 60 seconds), so repeats are absorbed; it fails against attackers who never repeat a code and fills memory with junk. A Bloom filter of all issued tracking codes, checked before the cache, answers "definitely does not exist" for almost all random codes with no database access; with roughly 10 bits per code, a filter of a billion codes needs about 1.2 GB for a 1% false positive rate, and new codes are added as they are issued. Rate limiting per client and validating the code format (length, checksum digit) cheaply reject most garbage before either.

**Q35. One Redis key receives 200,000 reads per second and the shard holding it is saturated while others are idle. How do you diagnose and fix it?** *(Chapter 35)*

Diagnose with per-shard metrics (one shard's CPU and network far above others), then find the key: `redis-cli --hotkeys` (with an LFU eviction policy), sampling with `MONITOR` briefly on a replica, or client-side metrics on key access. **Sharding spreads keys, not load on one key, so adding shards does not help.** Fixes: cache the value in each application instance's memory for a few seconds (a local Caffeine cache in front of Redis), which absorbs almost all of the reads and accepts a few seconds of staleness; replicate the key into N copies with suffixes (`config:carriers:0` to `config:carriers:9`) and have readers pick one at random, spreading it across shards, at the cost of updating all copies on write; or serve reads from Redis replicas. For hot writes, such as a counter, split it into per-shard sub-counters and sum on read.

**Q36. Compare Redis RDB and AOF persistence. Should Redis be your system of record?** *(Chapter 35)*

RDB writes point-in-time snapshots of the whole dataset by forking the process and dumping memory to a file, at intervals you configure. It is compact and quick to restart from, but everything written since the last snapshot is lost on a crash, and forking a large instance causes latency spikes and needs spare memory for copy-on-write pages. AOF appends every write command to a log; with `appendfsync everysec`, at most about one second of writes is lost, with `always` almost nothing but at a large throughput cost. AOF files are rewritten periodically to stay compact, and both can be combined. **Even with AOF, Redis replication is asynchronous, so a failover can lose acknowledged writes,** and memory bounds the dataset size. So Redis is excellent for caches, rate limits, sessions, and derived data that can be rebuilt; for data you cannot afford to lose, such as bookings or payments, keep the system of record in a database designed for durability.

**Q37. Why is `INCR` followed by `EXPIRE` a bug in a Redis rate limiter, and how do you fix it?** *(Chapters 35 and 62)*

The pattern is: `INCR ratelimit:client42:minute`, and if the result is 1, `EXPIRE` the key to 60 seconds. They are two separate commands. If the application crashes, times out, or loses its connection between them, the key exists with no expiry, and the counter never resets: the client is permanently rate-limited. **Each Redis command is atomic, but a sequence of commands is not, and the gaps between them are where bugs live.** Fixes: use a Lua script so the increment and expiry run as one atomic unit on the server (Redis runs each script to completion without interleaving other commands, because command execution is single-threaded); use `SET key 0 EX 60 NX` to create the key with its expiry atomically, followed by `INCR`; or pipeline both inside `MULTI`/`EXEC`. Lua scripts must be short, since a slow script blocks every other client of that Redis instance.

**Q38. How does Memcached's slab allocator work, and what problem can it cause?** *(Chapter 36)*

Memcached avoids memory fragmentation by dividing memory into 1 MB pages assigned to slab classes, each class storing items within a size range in fixed-size chunks (for example 96 bytes, 120 bytes, and so on, growing by a factor). An item goes into the smallest chunk that fits, wasting the remainder. Each slab class has its own LRU. **The problem is slab calcification: pages assigned to one class stay with it, so if the item size distribution shifts, the cache can evict hot items in a starved class while another class sits on memory full of cold items.** Modern Memcached versions include a slab rebalancer and automove settings that reassign pages, and an LRU crawler that reclaims expired items. Memcached itself has no clustering; clients distribute keys with consistent hashing, and routers such as Meta's mcrouter add pooling, replication, and failover in front of large fleets.

## 135.5 Databases, Replication and Partitioning (Chapters 37 to 48)

**Q39. The hottest query is "a customer's shipments with a given status, newest first". Design the index, and explain column order.** *(Chapter 39)*

```sql
SELECT tracking_code, status, created_at
FROM shipment
WHERE customer_id = ? AND status = ?
ORDER BY created_at DESC
LIMIT 50;

CREATE INDEX idx_shipment_cust_status_created
    ON shipment (customer_id, status, created_at DESC)
    INCLUDE (tracking_code);
```

A B-tree composite index is sorted by its first column, then the second within it, and so on. **Put equality-filtered columns first and the range or sort column last:** with `customer_id` and `status` fixed, the matching entries are one contiguous run already ordered by `created_at`, so the database reads the first 50 entries and stops, with no sort. Reversing the order (putting `created_at` first) forces scanning by date and filtering. The index also serves queries on `customer_id` alone (the leftmost prefix) but not on `status` alone. The `INCLUDE` clause (PostgreSQL 11 and later) adds `tracking_code` to the leaf entries, making it a covering index, so the query can be answered by an index-only scan without visiting the table, provided the visibility map is current.

**Q40. An index exists on `shipment.created_at`, yet the query `WHERE date(created_at) = '2026-11-30'` does a sequential scan. Why, and what other things commonly defeat an index?** *(Chapter 40)*

The index stores `created_at` values, not `date(created_at)` values, so the planner cannot use it for a condition on the function's output. Rewrite as a range: `WHERE created_at >= '2026-11-30' AND created_at < '2026-12-01'`, or create an expression index on `date(created_at)` if that form is unavoidable. **The general rule is that the indexed expression must match the query's expression.** Other common causes: implicit type casts (comparing a text column to a number, or parameters bound with the wrong type); a leading wildcard such as `LIKE '%123'`, which a B-tree cannot use; low selectivity, where `status = 'DELIVERED'` matches 90% of rows and a sequential scan is genuinely cheaper; `OR` across different columns; stale statistics making the planner misestimate (run `ANALYZE`); and a composite index whose leading column is not constrained. `EXPLAIN ANALYZE` confirms which one applies.

**Q41. Why does `OFFSET` pagination get slower on later pages, and what replaces it?** *(Chapter 40)*

`ORDER BY occurred_at DESC LIMIT 50 OFFSET 100000` makes the database find and walk past 100,000 rows before returning 50, so page 2,000 costs about 2,000 times what page 1 does. It is also unstable: if new events arrive between page requests, rows shift and the client sees duplicates or skips. **Keyset (cursor) pagination asks for rows after the last one seen, which an index can jump to directly:**

```sql
SELECT id, status, occurred_at
FROM tracking_event
WHERE shipment_id = ?
  AND (occurred_at, id) < (?, ?)   -- values from the last row of the previous page
ORDER BY occurred_at DESC, id DESC
LIMIT 50;
```

With an index on `(shipment_id, occurred_at DESC, id DESC)`, every page costs the same. The `id` tiebreaker makes the order total, so rows with equal timestamps are neither skipped nor repeated. The API returns an opaque cursor encoding the last `(occurred_at, id)`. The trade-off is that clients cannot jump to an arbitrary page number, which is rarely needed for feeds and histories.

**Q42. A Spring Data JPA endpoint returns 50 shipments with their events and issues 51 queries. Why, and what are the fixes?** *(Chapter 40)*

This is the N+1 problem. The repository loads 50 shipments in one query; the `events` collection is lazily loaded, so when the serialiser touches `shipment.getEvents()` for each, Hibernate issues one query per shipment. The code looks innocent and the cost only shows in query counts. **Fixes, in order of preference for this case:** a fetch join, `@Query("select s from Shipment s left join fetch s.events where s.customerId = :id")`, or `@EntityGraph(attributePaths = "events")` on the repository method, loading everything in one query; batch fetching with `hibernate.default_batch_fetch_size` (for example 50), which turns N queries into a few `IN` queries; or a DTO projection that selects only the needed columns. One caution: fetch-joining a collection combined with pagination makes Hibernate paginate in memory (it logs a warning), so for paged results, page the parent IDs first and then fetch their children in a second query. Enabling SQL logging or query counting in tests catches N+1 before production does.

**Q43. Should tracking events go in PostgreSQL or a wide-column store such as Cassandra? Reason from access patterns.** *(Chapters 37, 38 and 46)*

Start from the workload: writes are high volume (thousands per second at peak), append-only, and never updated; reads are almost always "events for one tracking code, newest first"; data grows by tens of terabytes per year; old events are rarely read. That pattern fits a wide-column store very well: partition by tracking code, cluster by time, horizontal write scaling by adding nodes, and TTLs to expire old data. **But PostgreSQL also fits for a long time,** with time-based partitioning, the right index, and archival of old partitions, and it keeps transactions with shipment updates, ad hoc queries, joins for support tools, and a team that already knows it. The deciding questions are whether the write volume and data size exceed what a well-run PostgreSQL (possibly with read replicas and partitioning) can handle, and whether you need queries the wide-column model cannot answer without extra tables. Choose the simpler store until the numbers rule it out, and state the threshold.

**Q44. Model "events for a tracking code, newest first" in Cassandra. What are the risks of the model?** *(Chapters 38 and 46)*

```sql
CREATE TABLE events_by_tracking_code (
    tracking_code text,
    occurred_at   timestamp,
    event_id      timeuuid,
    status        text,
    location      text,
    PRIMARY KEY ((tracking_code), occurred_at, event_id)
) WITH CLUSTERING ORDER BY (occurred_at DESC, event_id ASC);
```

The partition key `tracking_code` decides which nodes store the rows; the clustering columns sort rows within the partition, so "latest 20 events" is a single-partition, sequential read. `event_id` keeps rows unique when timestamps collide. **In Cassandra you design one table per query, because there are no joins and filtering on non-key columns is discouraged,** so "events at warehouse W today" needs a separate table keyed by warehouse and day, written alongside. Risks: unbounded partitions if a key accumulates events forever (bucket by month for long-lived keys, such as a warehouse); hot partitions if one key receives a disproportionate share of writes; and keeping denormalised tables in step, since a write to two tables is not atomic unless you use a logged batch, which has its own cost.

**Q45. Compare synchronous, asynchronous, and semi-synchronous replication.** *(Chapters 41 and 44)*

With synchronous replication the leader acknowledges a write only after a follower has durably received it. No acknowledged write is lost if the leader dies, but every write pays a network round trip, and if the synchronous follower is slow or down, writes stall. With asynchronous replication the leader acknowledges immediately and ships changes in the background: fast and unaffected by follower health, **but a leader failure loses whatever had not been shipped, and failover to a lagging follower silently discards acknowledged writes.** Semi-synchronous is the middle path: wait for at least one of several followers (PostgreSQL's `synchronous_standby_names = 'ANY 1 (s1, s2)'`, or MySQL's semi-sync plugin, which waits for a replica to receive the change), so one slow follower does not stall writes and one copy beyond the leader always exists. Choose per dataset: bookings and payments justify synchronous or semi-synchronous; analytics replicas can be asynchronous.

**Q46. A user creates a booking and the confirmation page, reading from a replica, says it does not exist. Give three fixes and their costs.** *(Chapter 47)*

This is replication lag breaking read-your-writes. First fix: route a user's reads to the primary for a short window after they write (say 10 seconds), tracked in their session; simple, but it adds primary load and the window is a guess. Second: after the write, capture the primary's log position (in PostgreSQL, `pg_current_wal_lsn()`), return it to the client, and on later reads use a replica only if its replayed position (`pg_last_wal_replay_lsn()`) has reached it, otherwise go to the primary; **precise and minimal in primary load, but more plumbing through the stack.** Third: avoid the read entirely by returning the created booking in the `POST` response and rendering the confirmation from that. Spring's `AbstractRoutingDataSource` with read-only transactions routed to replicas is the usual mechanism, and the classic bug is marking a method `@Transactional(readOnly = true)` that must see a just-made write.

**Q47. Why is resharding with `hash(key) mod N` so painful, and what designs avoid it?** *(Chapters 42 and 50)*

Going from N shards to N + 1 changes the target of about N/(N+1) of all keys, so nearly every row must move, which means copying most of the dataset while serving traffic, double-writing during the move, and a cutover that touches everything. **Three designs avoid it.** Consistent hashing moves only about 1/(N+1) of keys when a node is added. Fixed logical shards: hash into a large fixed number of logical shards (for example 1,024) from day one and map logical shards to physical servers in a table; adding a server moves whole logical shards, and the key-to-logical-shard mapping never changes. A directory (lookup service) maps each key or key range to a shard explicitly, allowing arbitrary placement at the cost of a lookup and a critical metadata service. Many production systems use the logical shard approach because it is easy to reason about; Vitess and Citus provide related mechanisms for MySQL and PostgreSQL.

**Q48. One large customer generates 30% of all bookings and its shard is overloaded. What are the options?** *(Chapters 42 and 43)*

Sharding by `customer_id` was chosen so each customer's queries hit one shard, but skewed data makes one shard hot. **Options trade query locality for balance.** Give the large customer its own dedicated shard (or several), routed by a directory override; this preserves locality for everyone and isolates the noisy tenant, and is common in multi-tenant SaaS. Split the hot key by adding a suffix (salting): shard on `(customer_id, booking_id mod 8)` for that customer, spreading its data over eight shards; writes balance, but its queries now fan out to eight shards and merge. Move to a finer key such as `booking_id` for everyone, which balances perfectly but turns every "all bookings for customer X" query into a scatter-gather, which then needs a secondary index or a separate read model keyed by customer. The right choice depends on whether the dominant query is per customer or per booking.

**Q49. How does time-based partitioning in PostgreSQL help a tracking events table, and what is partition pruning?** *(Chapter 43)*

```sql
CREATE TABLE tracking_event (
    id          bigint GENERATED ALWAYS AS IDENTITY,
    shipment_id bigint NOT NULL,
    status      text   NOT NULL,
    occurred_at timestamptz NOT NULL,
    PRIMARY KEY (id, occurred_at)
) PARTITION BY RANGE (occurred_at);

CREATE TABLE tracking_event_2026_12 PARTITION OF tracking_event
    FOR VALUES FROM ('2026-12-01') TO ('2027-01-01');
```

Each month is a separate physical table with its own smaller indexes. **Partition pruning means the planner skips partitions that cannot match the query's condition,** so `WHERE occurred_at >= now() - interval '7 days'` touches one or two partitions instead of years of data, and their indexes stay small enough to remain in memory. Retention becomes cheap: `DETACH PARTITION` and then drop or archive a month, instead of a `DELETE` of hundreds of millions of rows that bloats the table and generates huge write-ahead log volume. The costs: unique constraints and primary keys must include the partition key; queries that do not filter on `occurred_at` scan every partition; and partitions must be created ahead of time, by a scheduled job or an extension such as pg_partman.

**Q50. With N = 3 replicas, why does W = 2, R = 2 let reads see the latest write, and where does that guarantee break?** *(Chapter 46)*

In a leaderless store, a write succeeds once W replicas acknowledge, and a read queries R replicas and takes the newest version. If W + R > N, every read set overlaps every successful write set in at least one replica, so at least one replica in the read has the latest acknowledged write: 2 + 2 > 3. **The overlap argument assumes things that are not always true.** Sloppy quorums with hinted handoff can accept a write on nodes outside the key's normal replicas during a failure, so the overlap does not hold. Concurrent writes may be ordered by timestamps from skewed clocks. A write that failed overall (reached only one replica) is not rolled back and may later be read. A replica holding the new value can fail and be restored from an older one. So quorums give "usually recent" reads, not linearizability; read repair and anti-entropy fix divergence over time.

**Q51. During a failover the old primary was only partitioned, not dead, and both nodes accepted writes. How do you prevent this split brain?** *(Chapter 48)*

Split brain happens when the failure detector cannot distinguish "dead" from "unreachable", and the old leader keeps acting on its belief that it is still leader. **The fix is to make leadership depend on something only one node can hold, and to make the old leader unable to act.** Use a consensus-backed lease: tools such as Patroni hold the leader key in etcd, Consul, or ZooKeeper with a TTL, and a primary that cannot renew its lease demotes itself to read-only before the lease expires, while a new leader is only promoted after it does. Use epochs or terms: every leadership change increments a number, and replicas and storage reject writes carrying an old one. Fence the old node: revoke its access to shared storage, or power it off (STONITH, "shoot the other node in the head"), before promoting. Finally, route clients through something that follows the lease (a proxy or service discovery), not a static address.

## 135.6 Distributed Primitives and Messaging (Chapters 49 to 58)

**Q52. Why do consistent hashing rings use virtual nodes?** *(Chapter 50)*

With one position per physical node, the arcs between positions are random lengths, so some nodes own far more of the keyspace than others; with 10 nodes the largest arc can easily be several times the smallest. When a node fails, its whole arc falls onto its single clockwise neighbour, which may double that neighbour's load and cascade. **Virtual nodes give each physical node many positions (tokens) on the ring,** so each owns many small arcs scattered around it. Load evens out statistically, a failed node's arcs are spread across many survivors, and a bigger machine can be given proportionally more tokens. The costs are a larger routing table and more, smaller pieces to stream when rebalancing. Cassandra's `num_tokens` setting is this; its default was lowered from 256 to 16 in Cassandra 4.0, together with a smarter token allocation algorithm, because very high counts hurt repair and availability calculations.

**Q53. Implement a Redis lock correctly, and explain why even a correct one needs fencing tokens.** *(Chapter 51)*

Acquire with one atomic command that sets a unique token only if the key is absent, with an expiry: `SET lock:invoice-job 3f9c... NX PX 30000`. Release only if you still hold it, atomically, with a Lua script, otherwise you may delete a lock someone else acquired after yours expired:

```lua
if redis.call('GET', KEYS[1]) == ARGV[1] then
    return redis.call('DEL', KEYS[1])
else
    return 0
end
```

**The remaining problem is that expiry is based on time, and a holder cannot know it has been paused.** A garbage collection pause of 40 seconds lets the lease expire, another worker acquires it, and the first wakes and writes. Fencing tokens fix this: each acquisition returns a monotonically increasing number (from a consensus store such as ZooKeeper or etcd, or a counter incremented in the same atomic step), the holder passes it with every write, and the protected resource rejects any write with a token lower than the highest it has seen. Martin Kleppmann's critique of Redlock lays out this argument; for correctness-critical locking, use a consensus system and fencing, and keep Redis locks for efficiency, where an occasional double execution is harmless.

**Q54. How does two-phase commit work, and why is it called a blocking protocol?** *(Chapter 52)*

A coordinator asks every participant to prepare. Each participant makes the transaction durable enough that it can commit later, keeps its locks, and votes yes, or votes no. If all vote yes, the coordinator records the decision and tells everyone to commit; if any votes no, it tells everyone to abort. **Once a participant has voted yes it has given up the right to decide alone: it must wait for the coordinator's decision, holding its locks.** If the coordinator crashes after collecting votes and before announcing the decision, prepared participants are stuck, unable to commit (another participant might have voted no) or abort (the coordinator might have decided commit), until it recovers. Meanwhile their locks block other transactions. That is why 2PC is avoided across services. Systems such as Google Spanner still use two-phase commit, but make the coordinator and each participant a replicated Paxos group, so a single machine failure does not block it.

**Q55. What is the transactional outbox pattern, and what problem does it solve?** *(Chapters 52 and 56)*

The booking service must save a booking and publish `BookingCreated` to Kafka. Doing both directly is a dual write: if the database commits and the publish fails (or the process crashes between them), the event is lost and downstream services never learn of the booking; publishing first risks an event for a booking that rolled back. **The outbox makes the event part of the local transaction:** insert the booking and an `outbox` row describing the event in the same database transaction, and let a separate relay publish outbox rows to Kafka and mark them sent.

```mermaid
flowchart LR
    A[Booking Service] -->|one local transaction| DB[(PostgreSQL: booking + outbox)]
    DB -->|poll or CDC| R[Outbox Relay / Debezium]
    R -->|publish| K[Kafka: booking-events]
    K --> C1[Billing Consumer]
    K --> C2[Notification Consumer]
```

```
Booking Service --(1 local txn: INSERT booking, INSERT outbox)--> PostgreSQL
PostgreSQL --(poll outbox or read WAL via CDC)--> Relay --(publish)--> Kafka
Kafka --> Billing consumer (idempotent)
      --> Notification consumer (idempotent)
```

The relay either polls the table or tails the write-ahead log with change data capture (Debezium has a dedicated outbox router). It delivers at least once, since it can crash after publishing and before marking the row, so consumers must be idempotent (Question 17). Publishing rows per aggregate in order preserves per-booking event ordering.

**Q56. How do you keep all events for one shipment in order through Kafka, and what can break that order?** *(Chapter 53)*

Use the shipment ID (or tracking code) as the record key. The default partitioner hashes the key, so all events for that shipment go to the same partition, and Kafka preserves order within a partition; one consumer in the group processes that partition sequentially. **Several things can still break the order.** Producer retries: with several in-flight requests per connection and idempotence disabled, a failed batch retried after a later batch succeeded lands out of order; enabling the idempotent producer (`enable.idempotence=true`, the default since Kafka 3.0) preserves order with up to five in-flight requests. Adding partitions changes which partition a key hashes to, so new events for a shipment may go to a different partition than older, still-unconsumed ones. Producing from several services or instances for the same key gives no global order between them. And a consumer that processes records from one partition in parallel threads reorders them unless it parallelises by key.

**Q57. How do at-most-once, at-least-once, and exactly-once delivery arise from where a Kafka consumer commits offsets?** *(Chapter 53)*

If the consumer commits the offset before processing, a crash after the commit and before processing means the record is skipped forever: at most once. If it processes and then commits, a crash after processing and before the commit means the record is processed again after restart: at least once. **At-least-once with idempotent processing is the standard choice,** because duplicates can be made harmless and losses cannot be undone. Exactly-once within Kafka is available for read-process-write pipelines: an idempotent, transactional producer writes output records and the consumer's offsets in one Kafka transaction, and downstream consumers read with `isolation.level=read_committed`. **That guarantee ends at Kafka's boundary:** if processing sends an email or writes to PostgreSQL, the side effect is outside the transaction, so you are back to at-least-once plus idempotency, or storing offsets in the same database transaction as the side effect.

**Q58. Consumer lag on `tracking-events` keeps growing. The topic has 12 partitions and the team adds 20 more consumers to the group. Why does this not help, and what does?** *(Chapter 53)*

Within one consumer group, each partition is consumed by exactly one consumer, so maximum parallelism equals the partition count. With 12 partitions, consumers beyond 12 sit idle as standbys. **Lag is the gap between the log end offset and the group's committed offset; it grows when consumption is slower than production,** so the fix must increase per-partition throughput or partitions. Options: make each record cheaper to process (batch database writes, avoid a synchronous remote call per record, cache lookups); process records within a partition concurrently while keeping per-key order, for example with Confluent's parallel consumer library, which parallelises by key; or increase the partition count, planned ahead of time because, as Question 56 explains, it changes key placement. Also check for a single slow partition caused by a hot key, which more partitions will not fix.

**Q59. In RabbitMQ, what do prefetch, acknowledgements, and dead-letter exchanges do, and when would you choose RabbitMQ over Kafka?** *(Chapter 54)*

With manual acknowledgement, the broker keeps a delivered message until the consumer acks it; if the consumer dies first, the message is redelivered. Prefetch (`basic.qos`) caps how many unacknowledged messages a consumer may hold; without it, the broker pushes the entire queue to the first consumer, and a slow consumer hoards work others could do. **A message that always fails, rejected with requeue, loops forever and starves the queue (a poison message).** A dead-letter exchange receives messages that are rejected without requeue, expire, or exceed a delivery limit (quorum queues support `x-delivery-limit`), so they can be inspected and replayed later. Choose RabbitMQ for task distribution with per-message acknowledgement, flexible routing by exchange and binding key, priorities, and per-message TTL. Choose Kafka when you need retention and replay, very high throughput, multiple independent consumer groups reading the same stream, and ordering per key.

**Q60. How do you change an event's schema when dozens of consumers you do not control read it?** *(Chapter 56)*

Treat the schema as a public API. Use a schema format with explicit evolution rules (Avro or Protobuf) and a schema registry that checks each new version against a compatibility mode before producers may use it. Safe changes are additive: add optional fields with defaults, never remove or rename a field consumers may read, never change a field's type or meaning, and in Protobuf never reuse a field number. **Compatibility mode decides deployment order:** backward compatible means new readers can read old data, so upgrade consumers first; forward compatible means old readers can read new data, so producers can go first; full compatibility allows either. For a genuinely breaking change, publish a new event type or topic version (`shipment-events-v2`) alongside the old one, migrate consumers over time, and retire the old one only when its consumer lag and traffic show nobody still reads it.

**Q61. After moving the bookings list to a CQRS read model, users complain that new bookings take a few seconds to appear. What are the options?** *(Chapter 57)*

The read model is updated asynchronously from events, so it lags the write model by the event pipeline's latency. Options, from cheapest: have the write endpoint return the created booking and have the client add it to its displayed list immediately (optimistic UI), so the user sees it while the projection catches up. Return the event's version or position with the write response, and on the next read, wait briefly until the projection has processed at least that version, or read that specific item from the write model. **Keep the window small and measured:** monitor projection lag as a metric with an alert, because a lag of two seconds is a UX detail while a lag of twenty minutes after a consumer stall is an incident. If the requirement truly is "always immediately consistent everywhere", CQRS with asynchronous projection is the wrong tool for that screen; update the read model synchronously in the same transaction, or query the write model.

**Q62. An event-sourced shipment aggregate has 50,000 events and loading it is slow. What are snapshots, and what else must event sourcing handle over time?** *(Chapter 58)*

A snapshot is the aggregate's state serialised at a given event version, stored alongside the stream. Loading reads the latest snapshot and replays only events after it, so with a snapshot every 500 events, loading costs at most 500 replays. **The events remain the source of truth; the snapshot is a cache that can be deleted and rebuilt,** which also means a bug in snapshot code is recoverable. Event sourcing must also handle schema evolution: old events are immutable, so code must read every historical version, usually by upcasting old versions to the current shape as they are loaded. It must handle personal data deletion under laws such as GDPR, since events cannot be edited; a common technique is crypto-shredding, where personal data in events is encrypted with a per-subject key and deleting the key makes it unreadable. And projections must be rebuildable from history, which requires replay to be fast enough to finish in acceptable time.

## 135.7 Resilience (Chapters 59 to 62)

**Q63. Compare orchestration and choreography for a booking saga. When would you choose each?** *(Chapter 59)*

In choreography, each service listens for events and reacts: the booking service emits `SlotReserved`, the payment service hears it and emits `PaymentAuthorised`, the dispatch service hears that and emits `DriverAssigned`, and failures emit events that trigger compensations upstream. There is no central component, coupling is low, and adding a reaction is easy. **But the saga's logic exists only as the sum of many services' listeners,** so nobody can see the whole flow, cyclic dependencies creep in, and answering "where is booking 8812 stuck?" requires tracing events across services. In orchestration, a saga orchestrator (a service or a workflow engine such as Temporal or AWS Step Functions) holds the state machine explicitly and sends commands to each service, handling replies, timeouts, and compensations in one place. Choose choreography for short flows of two or three steps with few failure paths; choose orchestration when there are many steps, branching, timeouts, or when operations staff need to see and repair individual sagas.

**Q64. Why is a compensation not the same as a rollback? Give examples, and explain how sagas cope with the lack of isolation.** *(Chapter 59)*

A rollback makes it as if the change never happened. A compensation is a new, forward action that semantically undoes the effect, and the original effect may already have been observed. Refunding a captured payment is a new transaction; fees may not be returned and the customer sees both lines on a statement. Cancelling a confirmed delivery slot may notify a warehouse that already planned staff. An email cannot be unsent; the compensation is a second email. **So design steps in an order that puts hard-to-compensate actions last,** and identify the pivot step after which the saga commits to completing forward rather than compensating. Because other transactions can see intermediate state, sagas use countermeasures: semantic locks (a `PENDING` status other operations respect), commutative updates that can be applied in any order, rereading a value before overwriting it, and designing reads to show intermediate states honestly ("booking pending payment").

**Q65. Configure a Resilience4j circuit breaker for a carrier API and justify each setting.** *(Chapter 60)*

```yaml
resilience4j:
  circuitbreaker:
    instances:
      carrierApi:
        slidingWindowType: COUNT_BASED
        slidingWindowSize: 50
        minimumNumberOfCalls: 20
        failureRateThreshold: 50
        slowCallDurationThreshold: 2s
        slowCallRateThreshold: 60
        waitDurationInOpenState: 30s
        permittedNumberOfCallsInHalfOpenState: 5
        automaticTransitionFromOpenToHalfOpenEnabled: true
  timelimiter:
    instances:
      carrierApi:
        timeoutDuration: 2500ms
```

The breaker judges the last 50 calls, but only once at least 20 have been made, so three failures at startup do not open it. It opens when half of recent calls fail, or when 60% exceed 2 seconds: **slow calls are often more dangerous than errors because they hold threads,** so slowness must count. Open for 30 seconds gives the carrier time to recover without serving errors for too long; five trial calls in half-open is enough to judge recovery without flooding it. The time limiter makes every call give up at 2.5 seconds, slightly above the carrier's normal p99.9. Only infrastructure errors should count as failures: a 404 for an unknown parcel is a correct answer, not a sign of carrier ill health, so configure `ignoreExceptions` or `recordExceptions` accordingly.

**Q66. How do bulkheads differ from circuit breakers, and how should timeouts be chosen?** *(Chapters 13 and 60)*

A circuit breaker decides whether to call a dependency at all, based on its recent failures. A bulkhead limits how much of your own capacity any one dependency can consume, regardless of its health: a separate thread pool or a semaphore of, say, 20 concurrent calls for the carrier API, so even if every carrier call hangs, at most 20 threads are stuck and the other 180 keep serving everything else. **The breaker reacts after failures are detected; the bulkhead contains damage before detection,** and you need both. Timeouts should come from data: measure the dependency's latency distribution and set the timeout a little above its p99.9 under normal load, so healthy calls almost never time out and unhealthy ones are cut off quickly. They must also fit the overall request deadline: if the user-facing request has a 1-second budget, a downstream call cannot have a 3-second timeout. Propagating the remaining deadline downstream, as gRPC does, enforces this automatically.

**Q67. Which errors should a client retry, and what is a retry budget?** *(Chapter 61)*

Retry errors that are transient and where a repeat could succeed: connection refused or reset, timeouts, 502, 503, and 504, and 429 after waiting for `Retry-After`. Do not retry errors that will fail identically: 400, 401, 403, 404, 409, and 422, or validation and business rule failures. **Retrying a timeout on a non-idempotent operation is a correctness question, not a resilience question:** the first attempt may have succeeded, so only retry it with an idempotency key. A retry budget limits retries as a proportion of normal traffic, for example retries may not exceed 10% of requests over the last ten seconds. When a dependency is healthy, occasional failures are retried freely; when it is broadly failing, the budget is exhausted and further failures are returned immediately, so retries cannot multiply load during an outage. gRPC's retry throttling and Finagle's retry budgets implement this idea, and it bounds the worst case in a way a fixed per-request attempt count cannot.

**Q68. Implement a token bucket rate limiter shared across instances using Redis.** *(Chapters 35 and 62)*

Store each client's bucket as a hash of the token count and last refill time, and do the refill, check, and decrement atomically in a Lua script, using the Redis server's clock so instances with skewed clocks agree:

```lua
-- KEYS[1] = bucket key; ARGV[1] = capacity; ARGV[2] = refill tokens per second; ARGV[3] = cost
local capacity = tonumber(ARGV[1])
local rate     = tonumber(ARGV[2])
local cost     = tonumber(ARGV[3])
local t        = redis.call('TIME')
local now      = tonumber(t[1]) * 1000 + math.floor(tonumber(t[2]) / 1000)
local state    = redis.call('HMGET', KEYS[1], 'tokens', 'ts')
local tokens   = tonumber(state[1]) or capacity
local ts       = tonumber(state[2]) or now
tokens = math.min(capacity, tokens + (now - ts) * rate / 1000)
local allowed = 0
if tokens >= cost then
    tokens = tokens - cost
    allowed = 1
end
redis.call('HSET', KEYS[1], 'tokens', tokens, 'ts', now)
redis.call('PEXPIRE', KEYS[1], math.ceil(capacity / rate * 1000) + 1000)
return allowed
```

```java
Long allowed = redis.execute(tokenBucketScript,
        List.of("rl:" + apiKey), "200", "100", "1");
if (allowed == null || allowed == 0L) {
    return ResponseEntity.status(429).header("Retry-After", "1").build();
}
```

Capacity 200 with refill 100 per second allows bursts of 200 and a sustained 100 per second. **The expiry lets idle buckets disappear, and because the whole script is atomic, two instances cannot both spend the last token.** Every request now costs a Redis round trip, so if Redis is unavailable the limiter should fail open to a conservative local limit, as Chapter 62 discusses, rather than failing every request.

**Q69. What should a rate limit be keyed on, and why is the client IP address a poor key?** *(Chapter 62)*

Key on the identity that represents the party whose consumption you are bounding: the API key or customer account for the public API, the user ID for logged-in traffic, and the calling service's identity for internal limits. **IP addresses are a poor proxy for identity.** Thousands of mobile users can share one IP behind carrier-grade NAT, and a whole company behind one corporate egress address, so an IP limit throttles innocent users together. Meanwhile an attacker with a botnet or cloud functions has thousands of IPs and evades it, and with IPv6 a single host can use a huge range of addresses unless you limit by prefix (such as a /64). IP limits still have a place for unauthenticated endpoints, where nothing better exists: login and signup are typically limited by IP and by target account together, to slow credential stuffing without locking out a shared office. Many systems apply several keys at once, each with its own limit.

## 135.8 Operations, Security and Protocols (Chapters 63 to 74)

**Q70. Compare client-side and server-side service discovery. Should the registry favour consistency or availability?** *(Chapter 63)*

In client-side discovery, the caller queries the registry (or a cached copy), chooses an instance itself, and connects directly: Spring Cloud LoadBalancer with Eureka or Consul. It avoids an extra hop and lets clients use smart balancing, but every client language needs the library. In server-side discovery, the caller sends to a stable address (a load balancer, or a Kubernetes Service through kube-proxy) that knows the instances. It is language-neutral but adds a component and a hop. **For the registry, availability usually matters more than strict consistency:** a slightly stale instance list (one dead instance that clients will fail over from) is far better than no list during a registry partition, which would stop all communication. Eureka is deliberately AP, with a self-preservation mode that stops expiring instances when it suspects a network problem. Consul and ZooKeeper store the catalog with consensus (CP), so clients and agents cache results to keep working when the registry is unavailable.

**Q71. Someone adds `tracking_code` as a label on a Prometheus request counter and the monitoring system falls over. Why?** *(Chapter 64)*

In Prometheus, every unique combination of label values is a separate time series with its own memory and storage. A counter labelled by endpoint (20 values), status class (5), and instance (60) has at most 6,000 series. Adding `tracking_code`, with millions of distinct values, multiplies that into hundreds of millions of series: memory explodes, ingestion and queries slow, and the monitoring system fails, often during the incident you needed it for. **Metric labels must have bounded, low cardinality: route templates (`/shipments/{code}`, not the raw path), status classes, regions, and service names.** High-cardinality detail belongs in logs and traces, which are designed to store per-request data, and can be connected to metrics through exemplars that attach a sample trace ID to a histogram bucket. A cardinality limit in the metrics pipeline, plus review of new labels, prevents a repeat.

**Q72. What are the RED and USE methods, and why should alerts fire on symptoms rather than causes?** *(Chapter 64)*

RED, for request-serving services, tracks Rate (requests per second), Errors (failed requests per second), and Duration (latency distribution). USE, for resources such as CPUs, disks, connection pools, and queues, tracks Utilisation (how busy), Saturation (how much work is waiting), and Errors. **Together they give a dashboard that answers "are users affected?" (RED) and "which resource is the bottleneck?" (USE).** Alerts that page a human should fire on symptoms users experience, such as error rate or latency breaching the SLO, ideally as burn-rate alerts that measure how fast the error budget is being consumed over a short and a long window. Cause-based alerts like "CPU above 80%" fire when users are fine (a batch job running) and stay silent when they are not (a deadlock at 5% CPU). Causes belong on dashboards for diagnosis; symptoms belong on the pager.

**Q73. How does trace context cross a Kafka hop, and what is the difference between head and tail sampling?** *(Chapter 65)*

HTTP calls carry trace context in the `traceparent` header. For Kafka, the producer injects the same context into the record's headers, and the consumer extracts it and starts a span linked to the producer's span, so the trace continues across the asynchronous hop; OpenTelemetry's instrumentation for Kafka clients does this automatically. For batch consumption, where one processing span covers records from many traces, span links connect it to each originating trace. **Sampling decides which traces to keep, because keeping all of them is too expensive at scale.** Head sampling decides at the start of the trace (keep 5%) and propagates the decision; it is cheap and consistent, but it keeps 5% of errors too, so rare failures are usually missed. Tail sampling buffers all spans of a trace in a collector and decides after it completes, keeping every trace with an error or high latency plus a small share of normal ones. It keeps the interesting traces at the cost of collector memory and complexity.

**Q74. Compare server-side sessions and JWT access tokens. How do you revoke access with JWTs?** *(Chapters 66 and 67)*

A server-side session stores the session data in a store such as Redis and gives the client an opaque ID; every request looks it up. Revocation is immediate (delete the session), and the token reveals nothing, at the cost of a lookup per request and a shared store that must be available. A JWT carries signed claims, so any service verifies it locally with the issuer's key, with no lookup and no shared state, which suits many services and third-party APIs. **The cost is that a JWT cannot be revoked before it expires without reintroducing a lookup.** The standard compromise: short-lived access tokens (5 to 15 minutes), so stolen or revoked access expires quickly, plus refresh tokens held by the client and checked against the authorisation server, with rotation so each refresh token is used once and reuse signals theft. For emergencies, a denylist of token IDs (`jti`) or a per-user "tokens issued before" timestamp, checked from a fast cache, cuts off access immediately.

**Q75. Walk through the OAuth2 authorization code flow with PKCE. What does PKCE protect against?** *(Chapter 67)*

The client (a mobile or single-page app) generates a random `code_verifier` and computes `code_challenge = BASE64URL(SHA256(code_verifier))`. It redirects the user to the authorization server with its client ID, redirect URI, requested scopes, a `state` value, and the challenge with method `S256`. The user authenticates and consents; the server redirects back to the redirect URI with a short-lived authorization code. The client exchanges the code, plus the original `code_verifier`, at the token endpoint; the server hashes the verifier, checks it matches the challenge, and returns an access token and usually a refresh token. **PKCE protects against an attacker who intercepts the authorization code,** for example a malicious app registered for the same custom URL scheme on a phone: without the verifier, which never left the legitimate client, the stolen code is useless. The `state` value separately protects against cross-site request forgery. PKCE is now recommended for all clients, including confidential server-side ones.

**Q76. Where should TLS terminate, and what does mutual TLS add inside the platform?** *(Chapter 68)*

Terminating TLS at the load balancer or gateway centralises certificates, offloads cryptographic work, and lets the proxy inspect HTTP for routing, rate limiting, and web application firewall rules. **The traffic behind it is then plaintext unless you re-encrypt,** which was once accepted as "inside the trusted network" and is no longer, because an attacker who gains a foothold inside can read and tamper with everything. The common pattern is to terminate at the edge and re-encrypt to backends, or pass TLS through to services that need end-to-end encryption. Mutual TLS adds client authentication: both sides present certificates, so the payment service knows the caller really is the booking service, which supports zero-trust policies ("only booking may call payment") without network-location assumptions. The difficulty is certificate issuance and rotation for thousands of short-lived instances, which is why mTLS inside a platform usually comes from a service mesh or a workload identity system such as SPIFFE that automates it.

**Q77. How should the public tracking API handle versioning, and when do you use PUT versus PATCH?** *(Chapter 69)*

Make additive changes without a new version: new optional fields, new endpoints, and new enum values (if clients were told to ignore unknown values) do not break well-written clients. Reserve a new major version for breaking changes: removing or renaming fields, changing types or meanings, changing error formats. **Version in the URL (`/v1/`, `/v2/`) for public APIs, because it is visible, easy to route at the gateway, and easy to reason about in logs;** header- or date-based versioning (Stripe pins each account to a dated API version and transforms responses) is more flexible but more machinery. Publish a deprecation timeline and measure usage of old versions before retiring them. `PUT` replaces the whole resource with the representation sent and is idempotent. `PATCH` applies a partial modification: with JSON Merge Patch (RFC 7396) the body lists fields to change, which is idempotent in practice; with JSON Patch (RFC 6902) operations like `add` to an array are not. Use `PATCH` for partial updates so clients do not overwrite fields they did not intend to touch.

**Q78. Why does gRPC load balancing often fail behind a layer 4 load balancer, and how is it fixed?** *(Chapter 70)*

gRPC runs over HTTP/2, which multiplexes all requests from a client over one long-lived connection. A layer 4 load balancer balances connections, not requests, so it picks a backend once when the connection opens and every subsequent request from that client goes to the same backend. **With a few clients holding a few connections each, most backends sit idle while a few are overloaded, and newly added instances get no traffic until clients reconnect.** Fixes: use a layer 7 proxy that understands HTTP/2 and balances individual requests across backends (Envoy, or a service mesh sidecar); or use client-side load balancing, where the gRPC client resolves all backend addresses (through DNS or an xDS control plane) and spreads requests itself; and set a maximum connection age on servers so clients periodically reconnect and rebalance. gRPC remains a strong choice for internal service-to-service calls because of protobuf contracts, streaming, and deadline propagation, but its connection model must be accounted for.

**Q79. A GraphQL query for 50 shipments and their carriers issues 51 database queries. Why, and how do DataLoader and query limits help?** *(Chapter 71)*

GraphQL resolves each field independently: the `shipments` resolver runs once and returns 50 shipments, then the `carrier` resolver runs once per shipment, each issuing its own query. That is the N+1 problem built into the execution model. **DataLoader fixes it by batching and caching within a request:** each `carrier` resolver asks the loader for a carrier ID instead of querying, the loader collects all IDs requested in the same tick of execution, issues one `WHERE id IN (...)` query, and distributes the results; repeated IDs are fetched once. Spring for GraphQL supports this with `@BatchMapping`. Separately, because clients compose queries freely, a single request can ask for shipments, their events, each event's warehouse, each warehouse's shipments, and so on. Defences are a maximum query depth, a complexity or cost score per field with a limit per request (GitHub's GraphQL API uses a point-based cost limit), pagination required on lists, and for first-party clients, persisted queries that only allow known query shapes.

**Q80. The tracking platform pushes live updates over WebSockets from 40 gateway instances. How does an update reach the right connection?** *(Chapters 73 and 24)*

A WebSocket is pinned to the gateway instance that accepted it, but the event that a shipment moved is produced by the tracking service, which knows nothing about connections. **Something must route each update to the instance holding each interested connection.** One approach is a pub/sub backplane: each gateway subscribes to channels for the shipments its connected clients watch (Redis pub/sub, or a Kafka topic consumed by every gateway with filtering), and the tracking service publishes updates by shipment. Another is a connection registry: gateways record "user or shipment X is connected to gateway 17" in Redis, and a dispatcher looks it up and sends the update directly to that gateway. Either way, plan for reconnections: a deploy or crash drops thousands of connections at once, so clients must reconnect with jittered backoff, resubscribe, and fetch what they missed (for example by sending the last event ID they saw), and gateways should drain connections gradually during deploys.

## 135.9 Back of the Envelope Estimation (Chapters 75 to 79)

**Q81. The platform handles 8 million shipments a day, each with 25 scan events and 40 status reads. Estimate peak read and write QPS, and say what the ratio tells you.** *(Chapters 75 and 76)*

Writes: 8,000,000 × 25 = 200 million scan events a day; divided by about 86,400 seconds that is about 2,300 per second on average. Scans concentrate in warehouse shifts, so use a peak factor of about 4: roughly 9,300 writes per second at peak. Reads: 8,000,000 × 40 = 320 million a day, about 3,700 per second on average; with a consumer peak factor of 3, about 11,000 per second. **The read-to-write ratio is under 2 to 1, which is unusual: this is not a read-heavy system where a cache solves everything.** The write path needs as much attention as the read path: batching scan inserts, partitioned event storage, and asynchronous fan-out of each event to webhooks (200 million outbound calls a day, about 2,300 per second on average) and notifications. The estimate redirects the design effort before any component is drawn, which is its purpose.

**Q82. Continuing Q81, each event is about 400 bytes and must be kept for five years. Estimate storage and propose a tiering plan.** *(Chapter 77)*

Raw: 200 million × 400 bytes = 80 GB per day, or about 29 TB per year. With indexes adding about 40%, about 41 TB a year; with a primary and two replicas, about 123 TB a year in the operational database. Five years would be over 600 TB, far beyond what a sensible PostgreSQL cluster should hold. **But access is skewed by age: almost all reads concern shipments from the last few weeks.** So tier it: keep 90 days hot in PostgreSQL, partitioned by month (about 7.2 TB raw, roughly 10 TB with indexes, 30 TB with replicas, which is manageable), and move older partitions to object storage in a compressed columnar format such as Parquet, where compression often achieves several times reduction and storage cost per terabyte is a small fraction of database storage. Old data remains queryable through an analytics engine, and the rare customer request for a two-year-old shipment can tolerate a slower path.

**Q83. Estimate the Redis memory needed to cache every active shipment, and how many nodes.** *(Chapter 78)*

Active shipments: 8 million created per day, in transit about 4 days, so about 32 million at any time. Since reads concentrate on active shipments, cache all of them rather than a 20% slice. A shipment summary (status, last five events, ETA) is about 1 KB serialised; with Redis per-key overhead and fragmentation, budget about 1.3 KB per key: 32 million × 1.3 KB ≈ 42 GB. **Then plan nodes for headroom, not just capacity:** keep each Redis instance's data well below its machine memory to leave room for fragmentation, replication buffers, and fork copy-on-write during persistence, say 25 GB of data per node. That requires at least 2 primaries; choose 3 primaries for growth and to spread load, each with a replica in another zone, so 6 nodes. Then check throughput: 11,000 reads per second at peak is easily within the capacity of 3 Redis primaries, so memory, not QPS, sets the size.

**Q84. Each read takes 2 ms of CPU and each write 5 ms. How many 4-vCPU instances does peak traffic need, including zone failure?** *(Chapter 78)*

CPU demand at peak is requests per second multiplied by CPU seconds per request. Reads: 11,000 × 0.002 = 22 cores. Writes: 9,300 × 0.005 = 46.5 cores. Total about 69 cores fully busy. Running cores at 100% means queueing and latency spikes, so target about 60% utilisation: 69 / 0.6 ≈ 115 cores, or 29 instances of 4 vCPUs. **Now survive the loss of one of three availability zones:** the remaining two zones must carry the full 115 cores, so each zone needs about 58 cores, and three zones need about 173 cores in total, roughly 44 instances. Measure the CPU per request from profiling or load tests rather than guessing, because it dominates the result, and remember that this sizes the stateless tier only; the database, Redis, and Kafka are sized separately, and the database usually becomes the constraint first.

**Q85. Estimate ingress and egress bandwidth for proof-of-delivery photos and tracking responses.** *(Chapter 79)*

Photos in: 8 million deliveries a day × 250 KB = 2 TB a day; divided by 86,400 seconds, about 23 MB/s, or about 185 Mbps on average, and around 560 Mbps at a peak factor of 3. Tracking responses out: 11,000 reads per second at peak × 3 KB = 33 MB/s, about 264 Mbps. Photos out: if 30% of recipients view their photo once, 2.4 million × 250 KB = 600 GB a day, about 55 Mbps on average with higher peaks. **None of this saturates a datacenter, but it shapes the design and the bill:** photos should be uploaded directly to object storage with presigned URLs rather than through application instances, and served through a CDN; cloud egress to the internet and traffic between availability zones are billed, so replication of 80 GB of events a day to two replicas in other zones, plus Kafka replication, adds a cost line that estimates should include.

## 135.10 Low Level Design (Chapters 80 to 96)

**Q86. Why prefer composition over inheritance? Show the problem inheritance creates for shipment types.** *(Chapter 80)*

Inheritance models variation as a hierarchy: `ExpressShipment extends Shipment`, `InternationalShipment extends Shipment`. Then the business needs international express, fragile international express, and insured fragile domestic, and the hierarchy explodes into a class for every combination, or forces multiple inheritance Java does not have. Subclasses also depend on the parent's internals, so a change to `Shipment` can break every subclass (the fragile base class problem). **Composition models each varying concern as a separate object the shipment holds:** a `ServiceLevel` (standard or express), a list of `Handling` requirements (fragile, refrigerated), a `CustomsProfile` if international, and pricing that combines the `PricingRule`s those parts contribute. New combinations need no new classes, each concern is testable alone, and behaviour can change at runtime. Inheritance remains right for genuine "is-a" relationships with a stable contract, typically implementing an interface rather than extending a concrete class.

**Q87. Give an example of a Liskov Substitution violation and explain why it causes bugs.** *(Chapter 81)*

A `Warehouse` class has `void receive(Parcel p)`, which records the parcel in stock. A developer adds `ClosedWarehouse extends Warehouse` whose `receive` throws `UnsupportedOperationException`. Code that routes parcels accepts any `Warehouse` and calls `receive`; the type system says it is fine, and it fails at runtime in production when a closed site is chosen. **The subclass broke the parent's contract by strengthening a precondition (the warehouse must be open), so substituting it changed correct behaviour.** Java's own `Collections.unmodifiableList` has the same shape: it is a `List` whose `add` throws. The fix is to model the distinction in the types or the state rather than through an overriding method that refuses: give `Warehouse` an `isAcceptingParcels()` check that routing respects, or separate a `ReceivingSite` interface that only open warehouses implement. LSP violations are dangerous because they pass compilation and code review and appear only for the rare subtype.

**Q88. Show dependency inversion with Spring constructor injection, and explain why constructor injection is preferred.** *(Chapters 81 and 85)*

```java
public interface PaymentGateway {
    PaymentResult authorise(Money amount, String idempotencyKey);
}

@Service
public class BookingService {
    private final PaymentGateway payments;
    private final BookingRepository bookings;

    public BookingService(PaymentGateway payments, BookingRepository bookings) {
        this.payments = payments;
        this.bookings = bookings;
    }
}

@Component
class StripePaymentGateway implements PaymentGateway { /* provider SDK calls here */ }
```

The high-level `BookingService` depends on the `PaymentGateway` abstraction it defines the needs of, and the low-level provider adapter implements it, so changing providers or testing with a fake touches no booking logic. **Constructor injection makes dependencies explicit, required, and immutable:** the object cannot be constructed without them, fields can be `final`, a unit test can instantiate it with `new BookingService(fakeGateway, inMemoryRepo)` without Spring, and a constructor with eight parameters is a visible warning that the class does too much. Field injection with `@Autowired` hides dependencies, allows half-built objects, and requires reflection or a container to test. With a single constructor, Spring needs no annotation; with several implementations of an interface, `@Qualifier` or `@Primary` chooses.

**Q89. Decorator, Proxy, Adapter, and Facade all wrap objects. How do they differ?** *(Chapter 84)*

They differ in intent. A Decorator implements the same interface as the object it wraps and adds behaviour: a `CachingCarrierClient` that checks a cache before delegating to the real `CarrierClient`, or `BufferedInputStream` around a `FileInputStream`; decorators stack. A Proxy also implements the same interface but controls access to the real object rather than adding features: lazy loading (Hibernate's entity proxies), security checks, remote access, or Spring's AOP proxies that open a transaction around a `@Transactional` method. An Adapter converts one interface into another that clients expect: wrapping a carrier's SOAP client so it implements the platform's `CarrierClient`. A Facade offers a simpler interface over a whole subsystem: a `ShipmentLabelService` that hides rate lookup, label rendering, and storage behind `createLabel`. **Same interface plus behaviour is a decorator; same interface plus access control is a proxy; different interface is an adapter; simpler interface over many classes is a facade.** A practical consequence of the proxy: in Spring, calling a `@Transactional` method from another method of the same class bypasses the proxy, so no transaction is opened.

**Q90. What belongs in a repository, and what are the common ways repositories leak?** *(Chapter 85)*

A repository presents persistence as a collection of domain objects (aggregates) with operations named in domain terms: `findByTrackingCode`, `save(shipment)`, `findOverdueForCustomer(customerId, asOf)`. Its job is to hide how and where data is stored, so domain and service code can be tested against an in-memory implementation and the storage can change. **It leaks when persistence concerns escape into callers:** returning JPA entities with lazy collections to controllers, so serialisation triggers queries outside the transaction (the classic `LazyInitializationException`, or N+1 hidden in JSON rendering); exposing query builders, `Specification` objects, or SQL fragments so business rules are written in persistence terms all over the code; generic repositories with methods such as `findAll()` on tables with millions of rows; and repository methods per screen that turn the repository into a reporting layer. Keep repositories per aggregate, map to DTOs at the edge, and put reporting queries in a separate read-side component.

**Q91. Model a vending machine with the State pattern. What does it buy you over a status field and a switch?** *(Chapter 95)*

```java
interface MachineState {
    MachineState insertCoin(VendingMachine m, int cents);
    MachineState selectItem(VendingMachine m, String slot);
    MachineState refund(VendingMachine m);
}

final class Idle implements MachineState {
    public MachineState insertCoin(VendingMachine m, int cents) { m.addCredit(cents); return new HasCredit(); }
    public MachineState selectItem(VendingMachine m, String slot) { m.display("Insert coins first"); return this; }
    public MachineState refund(VendingMachine m) { return this; }
}

final class HasCredit implements MachineState {
    public MachineState insertCoin(VendingMachine m, int cents) { m.addCredit(cents); return this; }
    public MachineState selectItem(VendingMachine m, String slot) {
        if (!m.inStock(slot)) { m.display("Sold out"); return this; }
        if (m.credit() < m.price(slot)) { m.display("Insufficient credit"); return this; }
        m.dispense(slot);
        m.returnChange();
        return m.anyStock() ? new Idle() : new OutOfStock();
    }
    public MachineState refund(VendingMachine m) { m.returnCredit(); return new Idle(); }
}
```

The machine holds one `MachineState` and delegates every input to it, replacing its state with the returned one. **Each state's rules live in one class, so "what can happen while the machine has credit?" is answered by reading one file,** and illegal transitions are impossible because the state that does not support an action simply declines it. With a status field, every method contains a switch over every status, rules for one state are scattered across all methods, and adding a state (maintenance mode) means editing every switch. The machine itself must still make `insertCoin` and `selectItem` thread-safe, for example by synchronising on it, since two inputs must not interleave.

**Q92. In a BookMyShow-style system, two users select the same seat at the same moment. How do you guarantee only one gets it?** *(Chapter 91)*

Make seat holding a single atomic, conditional database operation, all or nothing for the requested seats, with an expiry so abandoned holds release:

```sql
BEGIN;
UPDATE show_seat
SET status = 'HELD', hold_id = :holdId, held_until = now() + interval '10 minutes'
WHERE show_id = :showId
  AND seat_id = ANY(:seatIds)
  AND (status = 'AVAILABLE' OR (status = 'HELD' AND held_until < now()));
-- if rows updated != number of seats requested: ROLLBACK (some seat was taken)
COMMIT;
```

Both transactions try to update the same rows; row locks serialise them, and the second re-evaluates the `WHERE` clause after the first commits, finds the seat `HELD`, and updates fewer rows than requested, so it rolls back and the user is told to choose again. **Correctness comes from the database's conditional update, not from checking availability first and writing afterwards,** which is the classic check-then-act race. Payment confirmation then changes `HELD` to `BOOKED` only if the hold ID matches and has not expired. A Redis lock per seat can add a fast first filter for very popular shows, but the database condition remains the source of truth.

## 135.11 Interviews and Case Studies (Chapters 97 to 129)

**Q93. How should you budget 45 minutes in a design interview, and what is actually being assessed?** *(Chapters 97 to 101)*

A workable budget: about 5 minutes on requirements and scope, 5 on estimates, 5 on the API and data model, 10 on a simple end-to-end high level design, 15 on deep dives into the two or three hardest parts, and 5 on failure modes, trade-offs, and improvements. Adjust to the interviewer, who may steer you toward a deep dive early. **What is assessed is judgement: whether you find the hard parts yourself, quantify them, choose between real alternatives with stated reasons, and notice the failure modes of your own design.** Breadth of component names is worth little; a candidate who explains why a booking needs a conditional update and a feed needs a hybrid fan-out, with numbers, outscores one who draws twenty boxes. Communication is part of the grade: think aloud, check in at transitions, and when you make an assumption, say it and say what would change if it were wrong.

**Q94. How does a URL shortener generate unique IDs across many servers without collisions?** *(Chapter 102)*

Options, with trade-offs. A single database sequence is simple and unique but is a bottleneck and single point of failure at high write rates. Range allocation (the ticket server approach Flickr described) gives each application server a block of, say, 10,000 IDs from a central counter, so the counter is touched once per block; gaps appear when a server dies, which is harmless. Snowflake-style IDs, published by Twitter, compose a 64-bit number from a 41-bit millisecond timestamp, a 10-bit machine ID, and a 12-bit per-millisecond sequence, generated locally with no coordination and roughly time-ordered; they need unique machine IDs and care with clock skew. Random codes (7 base-62 characters) with an insert guarded by a unique constraint need no coordination at all and resist enumeration; collisions are rare while the space is sparse and are retried. **Counter-based IDs leak order and volume, so if codes must be unguessable, either use random codes or apply a reversible permutation to the counter before base-62 encoding.**

**Q95. Design the photo upload path for an Instagram-like service so application servers do not carry the bytes.** *(Chapter 104)*

The client asks the upload service for permission to upload; the service authenticates the user, creates a pending media record, and returns a presigned URL for object storage, valid for a few minutes and limited to one key and a maximum size. The client uploads the file directly to object storage, using multipart upload for large files so it can resume after a dropped connection. **The application tier handles only small control requests, so it scales with requests, not bytes.** Object storage emits an event on completion, which triggers processing workers that validate the file, strip metadata such as GPS location, generate several resized versions, and write them back to storage; the media record then becomes `READY` and the post becomes visible. Images are served through a CDN using immutable, content-addressed keys so they can be cached indefinitely. Failure handling: uploads that never complete expire with the presigned URL, and a cleanup job removes orphaned pending records and objects.

**Q96. A ride-sharing service receives location updates from a million active drivers every few seconds. How do you find nearby drivers quickly?** *(Chapter 117)*

At one update per driver every 4 seconds, a million drivers produce about 250,000 writes per second, of which only the latest position per driver matters. **That rules out writing each update durably to a disk-based database on the request path;** current positions belong in memory, with the update stream also sent to Kafka for history and analytics. To find nearby drivers, index positions by a spatial cell: geohash (rectangular cells encoded as string prefixes) or Uber's open-source H3 (hexagonal cells, whose neighbours are all equidistant, which makes ring searches uniform). Each driver is stored under its current cell; a rider's query computes the rider's cell and the surrounding ring of cells, collects drivers in them, and ranks by estimated travel time rather than straight-line distance. Partition the in-memory index by region or cell so each partition handles one city's load, and expire drivers whose updates stop so stale positions are not matched.

**Q97. A payment service calls the card processor and the call times out. Did the payment happen, and what should the system do?** *(Chapter 121)*

Unknown: the request may have failed before reaching the processor, or succeeded while the response was lost. **Treating a timeout as failure risks telling the customer the payment failed when they were charged; retrying blindly risks charging twice.** Correct handling: every attempt to the processor carries an idempotency key tied to the payment, so a retry with the same key returns the original result instead of creating a second charge. The payment record moves to an `UNKNOWN` (or `PENDING_CONFIRMATION`) state rather than `FAILED`. The system then resolves it by retrying with the same key, querying the processor for the payment's status, or waiting for the processor's webhook, which must be authenticated by its signature and processed idempotently since webhooks are delivered at least once. The customer sees "processing" until it resolves. Finally, a daily reconciliation compares the internal ledger with the processor's settlement reports and flags any mismatch, catching whatever the online path missed.

**Q98. How do operational transformation and CRDTs differ for real-time collaborative editing?** *(Chapter 126)*

Both let several users edit the same document concurrently and converge on the same result. Operational transformation (OT), the approach Google Docs is built on, sends operations such as "insert 'x' at position 5"; when operations are concurrent, a central server orders them and transforms each against those it was concurrent with, so an insert at position 5 becomes position 6 if another user inserted one character earlier. **OT is efficient and mature, but its transformation functions are notoriously hard to get right, and in practice it relies on a central server to order operations.** CRDTs give each character a unique, ordered identifier, so concurrent inserts and deletes commute and every replica that receives the same set of operations converges without central ordering. That suits offline editing and peer-to-peer sync, at the cost of per-character metadata and tombstones for deleted content, which modern CRDT libraries such as Yjs and Automerge compress heavily. With a central server and always-online clients, OT is a proven choice; for offline-first or decentralised designs, CRDTs fit better.

**Q99. How does a file sync service like Dropbox avoid re-uploading a whole 2 GB file when a few bytes change?** *(Chapter 109)*

Split files into blocks and identify each block by a hash of its contents. Dropbox has described splitting files into blocks of up to 4 MB, each identified by its SHA-256 hash. The file's metadata is the ordered list of block hashes. When a file changes, the client recomputes hashes, asks the server which blocks it lacks, and uploads only those; the server stores the new block list as a new version. **Content-addressed blocks also deduplicate: identical blocks across versions, files, or users are stored once.** Fixed-size blocks have a weakness: inserting a byte near the start shifts every later boundary, changing every block's hash. Content-defined chunking avoids that by placing boundaries where a rolling hash of the content matches a pattern, so boundaries move with the content and only the blocks near the edit change. Sync to other devices works the same way in reverse: they receive a notification of the new version, compare block lists, and download only missing blocks.

**Q100. For group video calls, compare peer-to-peer mesh, an MCU, and an SFU.** *(Chapter 127)*

In a peer-to-peer mesh, each participant sends its stream directly to every other participant: no media server cost, but each client uploads n - 1 copies, which collapses beyond about four or five participants on ordinary connections. A multipoint control unit (MCU) receives every stream, decodes them, mixes them into one composite video, re-encodes it, and sends each participant a single stream: easy for weak clients, but decoding and encoding every stream is very expensive on the server, adds latency, and fixes the layout. **A selective forwarding unit (SFU) receives each participant's stream and forwards it to the others without decoding,** so server CPU cost is low and each client uploads once. Combined with simulcast, where each sender uploads the same video at several resolutions, the SFU forwards a high-resolution stream for the active speaker and thumbnails for everyone else, adapting to each receiver's bandwidth. That is why the SFU model, with simulcast or scalable video coding, underlies most large-scale conferencing systems today.

---

**Next chapter: Chapter 136, One Hundred Advanced Questions.** The questions that sit at the edge of production experience: multi-region consistency, failure modes that only appear at scale, and designs where every option is expensive and the answer is in choosing which cost to pay.
