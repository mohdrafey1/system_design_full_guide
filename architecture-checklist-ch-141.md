# Chapter 141: Architecture Checklist

A checklist does not design anything. What it does is make omissions visible, and most production incidents in this book began as an omission rather than a wrong decision: a timeout nobody set, a retry with no idempotency key, a backup nobody restored, a cache key that included a cookie. This chapter turns the whole book into review questions, grouped the way a design review walks through a system: requirements, capacity, APIs, data, correctness, asynchronous flows, scaling, reliability, recovery, security, observability, operations, and cost. Every item names the chapter that explains why it matters. **Use it in three places:** at design review before code is written, at the production readiness review before launch, and after every significant incident, when the question is which item would have caught it. Section 141.15 lists the findings that should block approval outright, Section 141.16 walks one real review end to end, and Section 141.17 compresses everything to thirty questions for when time is short.

## 141.1 How to Use This Checklist

**Each section has two lists.** "Must" items are the ones whose absence has caused outages or data loss often enough that a review should not pass without an answer. "Should" items are strong defaults that need a stated reason to skip. A "no" is not automatically a failure; an **unconsidered** "no" is. The output of a review is a list of decisions, each one either satisfied, deliberately waived with a reason and an owner, or turned into a follow-up with a date.

**The review flow:**

```mermaid
flowchart TD
    A["Design doc written<br/>(Ch 2: requirements, APIs,<br/>data, diagram, failure modes)"] --> B["Author self-review<br/>against this checklist"]
    B --> C["Design review<br/>Sections 141.2 to 141.9"]
    C --> D{"Blockers?<br/>(Section 141.15)"}
    D -- yes --> A
    D -- no --> E["Build"]
    E --> F["Production readiness review<br/>Sections 141.9 to 141.14"]
    F --> G{"Load tested, failover<br/>rehearsed, alerts live?"}
    G -- no --> E
    G -- yes --> H["Launch behind a flag,<br/>canary, ramp"]
    H --> I["Post-incident: which item<br/>would have caught it?"]
    I --> B
```

```
 Design doc (requirements, APIs, data, diagram, failure modes)
      |
      v
 Author self-review against this checklist
      |
      v
 Design review (141.2 to 141.9) ----> blockers? (141.15) --yes--> back to the doc
      | no
      v
 Build
      |
      v
 Production readiness review (141.9 to 141.14)
      |        load tested? failover rehearsed? alerts live?   --no--> back to build
      v yes
 Launch behind a flag, canary, ramp
      |
      v
 Incident review: which checklist item would have caught it? --> update the checklist
```

**Three rules for running the review:**

- **Ask for evidence, not assurance.** "We have backups" is assurance; "we restored last Tuesday's backup in 47 minutes" is evidence (Chapter 12).
- **Review the failure paths, not the happy path.** The happy path is the part that already works.
- **Write the answers down.** A checklist answered verbally is forgotten by the next on-call rotation.

## 141.2 Requirements and Scope

**Must:**

- [ ] **The functional requirements are written as observable behaviour attached to an actor,** not as solutions ("use Kafka") or adjectives ("fast"). (Ch 5)
- [ ] **Non-goals are written down.** One line each; they prevent scope creep and settle arguments later. (Ch 5)
- [ ] **Every non-functional requirement has a number, a percentile, a load condition, and a measurement point.** "p99 under 300 ms at 7,000 QPS measured at the load balancer", not "low latency". (Ch 6)
- [ ] **The availability target is stated per user-facing capability,** and the dependencies' availability supports it (series multiplication). (Ch 10)
- [ ] **The consistency requirement is stated per operation:** what must never be wrong, what may be stale and for how long. (Ch 14, 18)
- [ ] **NFRs are ranked:** the review knows what is sacrificed first under partial failure. (Ch 6)

**Should:**

- [ ] Flag words were checked: cancel, edit, undo, delete, schedule, search, history, export, real time, offline. Each one present has a corresponding design element. (Ch 5)
- [ ] State machines exist for every entity with a lifecycle, with every transition and its trigger. (Ch 5)
- [ ] A permission matrix exists: which actor may perform which action on which object. (Ch 5, 66)
- [ ] Requirements that cannot be retrofitted (audit history, currency on amounts, tenant id on every row, soft deletes) have been considered now. (Ch 5)
- [ ] Compliance and data residency constraints (GDPR, PCI DSS, HIPAA, local laws) are identified. (Ch 68)
- [ ] A glossary fixes the meaning of domain terms, and the schema and API use those words. (Ch 5)

## 141.3 Capacity and Estimates

**Must:**

- [ ] **Average and peak QPS are estimated,** with the peak factor justified (diurnal curve, sale events, batch jobs). (Ch 75, 76)
- [ ] **The read:write ratio is known,** and the architecture matches it (cache and replicas for read-heavy, partitioned writes for write-heavy). (Ch 76)
- [ ] **Storage growth is estimated** over the planning horizon, including indexes, replication, and media stored separately. (Ch 77)
- [ ] **Fan-out is counted:** internal requests per external request, and writes per user action. (Ch 76, 105)
- [ ] **The bottleneck resource is identified** for the hot path: CPU, memory, disk IOPS, network, connections, or a single serialisation point. (Ch 1, 8)
- [ ] **Capacity is planned at about 70 percent of measured peak,** not at 100 percent. (Ch 7, 8)

**Should:**

- [ ] Assumptions are written next to every estimate, so they can be checked against production later. (Ch 75)
- [ ] Growth is projected 12 to 24 months out, with the date each component hits its limit. (Ch 9, 22)
- [ ] The design has been asked "what breaks at 10x?" and "what breaks at 100x?", and the "nothing" answers are recorded too. (Ch 9)
- [ ] Bandwidth (ingress and egress) is estimated, and egress cost is known. (Ch 79)
- [ ] Cache size is derived from the working set, not total data. (Ch 78)
- [ ] Connection counts are computed: instances x pool size against the database's limit. (Ch 21, 37)
- [ ] The largest single entity (biggest tenant, most-followed user, hottest event) is identified and sized. (Ch 9)

## 141.4 APIs and Contracts

**Must:**

- [ ] **Every mutating endpoint is idempotent** by specification (PUT, DELETE) or by an `Idempotency-Key` that the server enforces with a unique constraint and a stored response. (Ch 20, 69)
- [ ] **Lists are paginated with cursors,** not offsets, and have a maximum page size. (Ch 39, 69)
- [ ] **Errors are classified for the caller:** retryable (503 with `Retry-After`, 429) vs permanent (400, 404, 409, 422). (Ch 61, 69)
- [ ] **Asynchronous operations return 202** with a way to observe completion (status resource, webhook, event). (Ch 2, 56)
- [ ] **Versioning and evolution rules are defined:** additive changes only within a version; expand, migrate, contract for breaking changes. (Ch 26, 69)
- [ ] **Inputs are validated with size limits** on bodies, arrays, strings, and query complexity. (Ch 29, 71)

**Should:**

- [ ] Optimistic concurrency on updates (ETags with `If-Match`, or a version field) where concurrent edits are possible. (Ch 11, 69)
- [ ] Rate limits and quotas are documented, with limit headers on every response. (Ch 62)
- [ ] Event schemas are designed contracts with an envelope (`eventId`, `eventType`, `eventVersion`, `occurredAt`, `correlationId`), registered with compatibility checks. (Ch 55)
- [ ] Consumer-driven contract tests run in each producer's build. (Ch 26)
- [ ] Protocol choice is justified: REST for public resources, gRPC for internal high-volume calls, GraphQL for varied clients, WebSockets or SSE for push. (Ch 69 to 74)
- [ ] gRPC and internal calls carry deadlines that propagate. (Ch 70)
- [ ] Webhooks are signed, retried with backoff, and documented as at-least-once. (Ch 121, 122)

## 141.5 Data: Model, Storage, and Lifecycle

**Must:**

- [ ] **The data model was derived from access patterns,** and the hot queries are listed with the index that serves each. (Ch 2, 39)
- [ ] **Every piece of data has exactly one owning service.** No two services write the same table. (Ch 2, 26)
- [ ] **The store choice is justified** against the alternatives (relational by default; key-value, wide-column, document, search, or object storage for stated reasons). (Ch 37, 38)
- [ ] **Constraints live in the database** where possible: unique, foreign key, check, not null. They cover every writer, including the ones not yet written. (Ch 16, 37)
- [ ] **Money uses `numeric`/decimal with a currency; timestamps use `timestamptz` in UTC.** (Ch 37)
- [ ] **Retention is defined per dataset,** with the mechanism (partition drop, TTL, lifecycle rule), and deletion obligations (right to erasure) are designed. (Ch 43, 58)
- [ ] **If sharded, the shard key** has high cardinality, is uniform on real data, appears in every hot query, and aligns with transactions. (Ch 42)

**Should:**

- [ ] Large tables are partitioned by time or tenant before they need it. (Ch 43)
- [ ] Ids are globally unique and time-sortable (UUIDv7, Snowflake), never per-shard auto-increment. (Ch 42)
- [ ] A partition key exists on the data even if unsharded today, so sharding stays possible. (Ch 22)
- [ ] Schema migrations are online: `lock_timeout`, `CREATE INDEX CONCURRENTLY`, `NOT VALID` then `VALIDATE`, expand and contract. (Ch 37, 39)
- [ ] Unbounded growth is checked: wide-column partitions bucketed by time, outbox and idempotency tables pruned, logs rotated. (Ch 11, 38)
- [ ] Hot partitions and hot keys are anticipated and mitigated. (Ch 9, 38)
- [ ] Derived data (caches, search indexes, read models) can be rebuilt from the source of truth, and the rebuild time is known. (Ch 12, 57)
- [ ] Blobs live in object storage with pre-signed URLs, not in the database. (Ch 110)
- [ ] Analytics and reporting run against a replica or warehouse fed by CDC, never against the primary. (Ch 42, 47)

## 141.6 Consistency and Correctness

**Must:**

- [ ] **Concurrent writes to the same row are safe:** conditional updates, version columns, or `SELECT FOR UPDATE`. Lost updates under Read Committed have been considered. (Ch 16)
- [ ] **Multi-row invariants are protected** against write skew (materialised conflict row, constraint, or `SERIALIZABLE` with retry). (Ch 16)
- [ ] **Scarce resources cannot be over-allocated:** the claim is an atomic conditional update or a unique constraint, and zero rows affected is handled. (Ch 16, 124)
- [ ] **There are no dual writes.** A database write plus a message publish uses the transactional outbox or CDC. (Ch 11, 52)
- [ ] **Every consumer is idempotent,** with dedupe on a stable event id recorded in the same transaction as the effect. (Ch 11, 20)
- [ ] **Reads routed to replicas or caches are safe to be stale,** and reads that feed writes go to the leader. (Ch 47)
- [ ] **Cross-service workflows use sagas** with compensations, persisted state, deadlines, and a sweeper; no 2PC across services. (Ch 52, 59)

**Should:**

- [ ] Read-your-writes is provided where users expect it (return the result from the write, version token, or leader-read window). (Ch 18, 47)
- [ ] Event ordering is guaranteed where it matters (partition by the entity) and guarded where it might break (`WHERE version < :new`). (Ch 11, 53)
- [ ] Distributed locks used for correctness have fencing tokens checked by the resource; otherwise a unique constraint or idempotency replaces the lock. (Ch 51)
- [ ] Nothing orders events across machines by wall-clock time. (Ch 11, 18)
- [ ] Conflict resolution in multi-leader or leaderless stores is deliberate (not default last-write-wins on data that matters), and conflicts are logged. (Ch 45, 46)
- [ ] Reconciliation jobs check conservation laws (money in equals money out, events in equals rows written) and alert on drift. (Ch 11, 121)
- [ ] Spring transaction boundaries are correct: `rollbackFor` on checked exceptions, no self-invocation, no network calls inside transactions. (Ch 16)

## 141.7 Asynchronous Processing and Messaging

**Must:**

- [ ] **The sync/async boundary is explicit:** synchronous only for what the user must see immediately. (Ch 2, 56)
- [ ] **Delivery is at-least-once with offsets or acks after processing,** never before. (Ch 53, 54)
- [ ] **Poison messages go to a dead-letter queue** after bounded retries, with alerting on DLQ depth and a replay procedure. (Ch 54)
- [ ] **Consumer lag is monitored in time,** with alerts on growth. (Ch 53)
- [ ] **Partition count supports the required parallelism with headroom,** because it is effectively permanent. (Ch 24, 53)
- [ ] **Queues are bounded,** with a defined overflow behaviour; producers handle backpressure. (Ch 8, 54)

**Should:**

- [ ] The choice between a log (Kafka) and a broker (RabbitMQ, SQS) matches the need: facts and replay vs tasks and per-message acks. (Ch 53, 54)
- [ ] Kafka producers use `acks=all`, idempotence, `min.insync.replicas=2`, RF 3, and unclean leader election off. (Ch 53)
- [ ] Trace context propagates through message headers. (Ch 56, 65)
- [ ] Intermediate states in async flows are explicit, each with a timeout and an owner; a "flows started but not completed" metric exists. (Ch 56)
- [ ] Replays are throttled and marked, and external side effects are suppressed during them. (Ch 55, 56)
- [ ] Schema compatibility is enforced by a registry (forward and backward). (Ch 55)
- [ ] Rebalancing is cooperative with static membership, and `max.poll.interval.ms` exceeds the worst-case batch. (Ch 53)

## 141.8 Scaling and Performance

**Must:**

- [ ] **Application services are stateless:** no in-memory sessions, local disk state, in-process rate limiters, or unfenced scheduled jobs. Verified by running two instances without stickiness. (Ch 23)
- [ ] **Stateful components tie state to partitions,** not instances, and their rebuild time is known. (Ch 24)
- [ ] **Every database query on the hot path uses an index,** verified with `EXPLAIN ANALYZE` on production-like data. (Ch 39, 40)
- [ ] **Connection pools are sized with Little's Law,** and total connections (instances x pool) fit the database, through a pooler if needed. (Ch 21, 37)
- [ ] **A latency budget exists per endpoint,** allocated across hops, including the cache-miss path. (Ch 6)
- [ ] **Caches have a TTL, an invalidation rule, jitter, single-flight, and negative caching,** and the system survives the cache being empty. (Ch 33, 34)

**Should:**

- [ ] The scaling order was followed: optimise, scale up, add replicas, then shard. Each step taken has a measured trigger. (Ch 22)
- [ ] Autoscaling uses a leading signal (requests per instance, queue depth), scales out fast and in slowly, and has minimum and maximum bounds. (Ch 21)
- [ ] New instances warm up behind readiness gates and slow start. (Ch 21, 30)
- [ ] Load balancing uses least request or power of two choices; L7 or client-side balancing for HTTP/2, gRPC, and WebSockets. (Ch 30, 70)
- [ ] Hot keys have a plan: L1 caching, replication, salting, or splitting. (Ch 9, 123)
- [ ] Static and cacheable content is served from a CDN with a deliberate cache key (no `Vary: Cookie` on shared content). (Ch 32)
- [ ] Batching is used for high-volume writes and produces. (Ch 8, 53)
- [ ] Load tests are open-loop, use skewed key distributions, and run to 150 percent of expected peak to observe overload behaviour. (Ch 7, 8, 9)
- [ ] Expensive and cheap work run in separate pools so variability does not wreck the fast path. (Ch 7)
- [ ] Cross-region and chatty calls are minimised; round trips are counted. (Ch 1, 7)

## 141.9 Reliability and Failure Handling

**Must:**

- [ ] **Every remote call has a timeout,** derived from the callee's p99 plus margin, nested correctly (client > proxy > service > database). (Ch 7, 29)
- [ ] **Retries are limited to transient errors,** with exponential backoff, full jitter, a cap, a retry budget, at one layer only, and an idempotency key on writes. (Ch 61)
- [ ] **A timeout is treated as an unknown outcome:** writes are queried or retried idempotently, never blindly repeated. (Ch 52)
- [ ] **Each dependency is classified hard or soft,** and every soft dependency has a tested fallback. (Ch 10)
- [ ] **No single point of failure** without a documented, accepted reason: instances span at least two (ideally three) zones, databases have replicas and automated failover. (Ch 10, 48)
- [ ] **Health checks are correct:** liveness tests only the process; readiness gates traffic; load balancers fail open below a panic threshold. (Ch 10, 30)
- [ ] **Overload is handled:** bounded queues, admission control, rate limits per client, priority shedding. (Ch 8, 62)
- [ ] **Graceful shutdown drains in-flight work** within a grace period longer than the deregistration delay. (Ch 23)

**Should:**

- [ ] Circuit breakers on calls to dependencies that can be slow, counting slow calls as failures, with jittered open-state waits. (Ch 60)
- [ ] Bulkheads bound concurrency per dependency and reject rather than queue. (Ch 13, 60)
- [ ] The degradation ladder is decided in advance: which features are dropped first. (Ch 100)
- [ ] Blast radius is limited with cells or shuffle sharding where tenants are many. (Ch 10)
- [ ] Gray failure is detected by peer comparison (outlier ejection), not only by self-reported health. (Ch 13, 30)
- [ ] The design is statically stable: it survives a zone loss without needing to scale or reconfigure during the incident. (Ch 10)
- [ ] Recovery has been planned as its own workload: cold caches, reconnect storms, backlog replay, with ramp-up steps. (Ch 13, 48)
- [ ] Chaos or fault-injection tests have exercised the main failure modes, starting with latency injection. (Ch 13)
- [ ] Control-plane dependencies (config, discovery, auth keys) fail static with last-known-good values. (Ch 13, 63)
- [ ] Rate limiters and other protective components have an explicit failure policy (usually fail open to a conservative local limit). (Ch 62)

## 141.10 Durability, Backup, and Disaster Recovery

**Must:**

- [ ] **RPO and RTO are stated per dataset,** and the replication configuration actually delivers the RPO (async replication means RPO equals lag). (Ch 12, 48)
- [ ] **Backups exist, are immutable, live in a separate account, and have been restored** recently, with the restore time measured. (Ch 12)
- [ ] **Point-in-time recovery retention exceeds the time to detect** a bad migration or buggy delete. (Ch 12)
- [ ] **Failover has been rehearsed under load,** and the measured RTO includes detection, reconnection, and warm-up. (Ch 48)
- [ ] **Split brain is impossible:** quorum-based election, fencing before promotion, no two-node automatic failover. (Ch 41, 44)

**Should:**

- [ ] Durability settings are known and deliberate (`synchronous_commit`, `acks`, `appendfsync`). (Ch 12, 35, 53)
- [ ] A delayed replica or equivalent protects against destructive changes propagating instantly. (Ch 12)
- [ ] The regional disaster plan is explicit: backup and restore, pilot light, warm standby, or active-active, with the trade-off stated. (Ch 10, 45)
- [ ] Derived stores are rebuildable, so only sources of truth need the expensive guarantees. (Ch 12)
- [ ] Replication slots, WAL archiving, and backup jobs are monitored for failure and lag. (Ch 41)
- [ ] Domain names, certificates, and DNS have expiry monitoring, auto-renew, and registry lock. (Ch 31, 68)

## 141.11 Security and Privacy

**Must:**

- [ ] **All traffic is encrypted in transit** (TLS 1.2+, preferably 1.3; HSTS on public endpoints), including internal service-to-service traffic, ideally with mTLS. (Ch 68)
- [ ] **Authentication happens at the edge,** and services receive a verified identity, not the raw client credential. (Ch 28, 66)
- [ ] **Authorisation is checked on every object access,** deny by default, not just at the route level (no insecure direct object references). (Ch 66)
- [ ] **Tokens are validated fully:** signature with a pinned algorithm, `exp`, `iss`, `aud`; access tokens are short-lived. (Ch 67)
- [ ] **Secrets are in a secrets manager,** never in code, images, or logs, and can be rotated without a deploy. (Ch 68)
- [ ] **Sensitive data is encrypted at rest** with envelope encryption and KMS-managed keys, and personal data is classified. (Ch 68)
- [ ] **Inputs are validated and queries parameterised;** request size limits and smuggling protections exist at the edge. (Ch 29)
- [ ] **Public endpoints are rate limited per client,** with the limit applied before expensive authentication work. (Ch 28, 62)

**Should:**

- [ ] Least privilege for service identities and database users; no shared admin credentials. (Ch 66)
- [ ] API keys are hashed at rest, scoped, and rotatable. (Ch 66)
- [ ] Browser tokens are in `HttpOnly`, `Secure`, `SameSite` cookies; OAuth2 uses Authorization Code with PKCE. (Ch 67)
- [ ] Audit logs record who did what to which object, and are tamper-evident and retained per policy. (Ch 11, 66)
- [ ] Logs and traces are scrubbed of personal data, tokens, and card numbers. (Ch 64)
- [ ] PCI scope is minimised by tokenising card data at the client. (Ch 121)
- [ ] Data deletion requests can be honoured, including in backups, event logs (crypto-shredding), and derived stores. (Ch 58)
- [ ] Dependencies and images are scanned, and there is a process to patch critical vulnerabilities quickly.
- [ ] Abuse cases are considered: enumeration, scraping, credential stuffing, webhook SSRF, upload of malicious files.

## 141.12 Observability

**Must:**

- [ ] **SLIs and SLOs are defined for the user-visible paths,** measured at the edge, with an error budget policy. (Ch 6, 64)
- [ ] **Alerts fire on symptoms** (SLO burn rate, error rate, latency), not on CPU alone, and every alert is actionable with a runbook link. (Ch 10, 64)
- [ ] **RED metrics per endpoint** (rate, errors, duration as histograms, reported as percentiles) and USE metrics per resource. (Ch 64)
- [ ] **Distributed tracing propagates** across HTTP, gRPC, thread pools, and message headers. (Ch 65)
- [ ] **Structured logs carry trace and correlation ids,** and errors are never sampled away. (Ch 64)

**Should:**

- [ ] Metric label cardinality is bounded: no user ids, request ids, or raw URLs in labels. (Ch 64)
- [ ] Tail sampling keeps slow and failed traces. (Ch 65)
- [ ] Per-instance and per-shard metrics exist, so imbalance and gray failure are visible. (Ch 30, 42)
- [ ] Business and flow metrics exist: orders completed, shipments stuck in a state, flows started but not completed. (Ch 56, 59)
- [ ] Dependency metrics: per-dependency latency, error rate, breaker state, retry rate, pool saturation. (Ch 60, 61)
- [ ] Saturation signals have alerts ahead of exhaustion: disk, connections, queue depth, consumer lag, partition headroom, certificate expiry. (Ch 43, 53)
- [ ] Synthetic probes test critical journeys from outside, including correctness checks, not just status codes. (Ch 11)
- [ ] Dashboards show availability per customer or cell, not only global averages. (Ch 10)

## 141.13 Operations, Deployment, and Change

**Must:**

- [ ] **Deploys are automated, progressive (canary, then waves by failure domain), and roll back with one command.** (Ch 10)
- [ ] **Configuration changes are treated as code:** reviewed, validated, canaried, and reversible. Gateway and mesh config pushes especially. (Ch 27, 28)
- [ ] **Schema changes are backward compatible** across adjacent versions running simultaneously (expand, migrate, contract). (Ch 26, 37)
- [ ] **Every service has an owner and an on-call rotation,** and runbooks exist for its alerts. (Ch 10)
- [ ] **New features ship behind flags** that can be turned off without a deploy. (Ch 10)

**Should:**

- [ ] Infrastructure is defined as code and reproducible.
- [ ] Rollouts bake between stages with automated abort on SLO regression. (Ch 10)
- [ ] Game days or failover drills run on a schedule, in business hours. (Ch 13, 48)
- [ ] Capacity reviews happen regularly against the growth projection. (Ch 75)
- [ ] Dead routes, unused topics, and orphaned resources are tracked and removed. (Ch 28)
- [ ] Incident reviews are blameless and feed back into this checklist. (Ch 10)
- [ ] Dependencies on third parties (carriers, payment providers, email gateways) have documented limits, status monitoring, and contacts. (Ch 122)
- [ ] Batch and scheduled jobs have locking or a single runner, idempotent steps, and alerts on missed runs. (Ch 21, 51)

## 141.14 Cost

**Must:**

- [ ] **The monthly cost is estimated** for compute, storage, egress, and managed services at launch scale and at the 12-month projection. (Ch 75, 140)
- [ ] **The dominant cost driver is known,** and the design addresses it (storage tiers, CDN offload, compression, right-sizing). (Ch 9)
- [ ] **Data has lifecycle rules:** hot, warm, cold tiers, archive, and deletion. (Ch 43)

**Should:**

- [ ] Cost per request (or per tenant, per shipment) is tracked; a rising trend is investigated. (Ch 9)
- [ ] Autoscaling has a maximum that protects both downstreams and the budget. (Ch 21)
- [ ] Observability cost is controlled: log levels, sampling, metric cardinality, retention. (Ch 64)
- [ ] Reserved or committed capacity covers the steady baseline; on-demand or spot covers bursts and batch.
- [ ] Cross-zone and cross-region transfer charges are understood, since chatty cross-zone traffic is billed. (Ch 79)
- [ ] Expensive features (real-time everything, multi-region active-active, five nines) are justified by a requirement, not adopted by default. (Ch 6)

## 141.15 The Red Flags: Findings That Block Approval

These findings should send a design back regardless of how good the rest is, because each one has a well-known production failure attached.

| Red flag | Why it blocks | Ch |
|---|---|---|
| No numbers in the requirements | Nothing can be evaluated or tested | 6 |
| A remote call without a timeout | One slow dependency exhausts every thread | 7, 60 |
| Retries without backoff, jitter, or a budget | Turns a blip into a metastable outage | 13, 61 |
| Retried writes without idempotency keys | Duplicate charges, bookings, shipments | 20 |
| Database write plus message publish as two steps | Lost or phantom events on every crash | 52 |
| Consumers that are not idempotent | At-least-once delivery guarantees duplicates | 11 |
| Check-then-act on a scarce resource | Overselling under concurrency | 16, 124 |
| Two services writing the same table | Nobody owns correctness; schema changes break both | 2, 26 |
| In-memory state in a horizontally scaled service | Works with one instance, breaks with two | 23 |
| Sharding by `hash % N` or by time alone | Total remap on growth, or one hot shard | 42, 50 |
| Cross-service 2PC or distributed locks without fencing | Blocking or silent corruption | 51, 52 |
| Liveness checks that test dependencies | Fleet-wide restart loops during a dependency outage | 10 |
| Two-node automatic failover | Split brain | 41 |
| Backups never restored | They do not exist until proven | 12 |
| Async replication with an RPO of zero claimed | The claim is false | 12, 48 |
| Authorisation only at the route level | Any user can read any object by id | 66 |
| Secrets in code or config files | Leaked with the repository | 68 |
| No alerts on user-visible symptoms | Customers detect outages first | 64 |
| Config changes pushed to the whole fleet at once | The most common cause of total outages | 28 |

## 141.16 A Worked Review: The Tracking Platform's Webhook Service

The tracking platform plans a new service: when a shipment's status changes, it calls each subscribed customer's webhook URL. The design doc proposes: the shipment service publishes status changes to Kafka; a webhook service consumes them, looks up subscriptions in Postgres, and POSTs to each customer URL, retrying three times on failure.

**Running the checklist found nine issues.** In review order:

1. **Requirements (141.2).** No delivery target was stated. Agreed: 99 percent of webhooks delivered within 60 seconds of the status change, at-least-once, ordered per shipment, retried for 24 hours.
2. **Capacity (141.3).** 50 million status changes a day at a 5x peak is about 2,900 per second, and the average subscription fan-out of 1.5 makes it about 4,300 outbound calls per second. Customer endpoints average 300 ms but some take 10 s: by Little's Law, `4,300 x 0.3 = 1,300` concurrent calls normally, and far more when slow endpoints are included. A thread per call was sized for neither.
3. **Correctness (141.6).** The shipment service wrote to Postgres and then published to Kafka in two steps: a dual write. **Blocker.** Fixed with a transactional outbox.
4. **Async (141.7).** The consumer committed offsets before calling webhooks, so a crash lost events. Fixed: commit after delivery attempts are durably recorded.
5. **Reliability (141.9).** Retrying three times inline meant one customer's dead endpoint blocked the partition for every customer behind it. **Head-of-line blocking across tenants.** Fixed: record each delivery in a `webhook_delivery` table, attempt once inline, then hand failures to a retry scheduler with exponential backoff and full jitter over 24 hours, then a DLQ visible to the customer.
6. **Reliability (141.9).** No per-endpoint isolation: a slow customer would consume all outbound concurrency. Fixed: per-endpoint concurrency limits (bulkhead), a 5 s timeout, and a circuit breaker per endpoint that pauses delivery and resumes with probes.
7. **API (141.4).** Webhooks lacked a delivery id and signature. Fixed: each POST carries `Webhook-Id` (stable across retries, so customers can dedupe), a timestamp, and an HMAC signature; documentation states at-least-once and per-shipment ordering with a sequence number.
8. **Security (141.11).** Customer-supplied URLs could point at internal addresses: **server-side request forgery.** Fixed: resolve and block private and link-local ranges, egress through a dedicated proxy with no internal network access.
9. **Observability (141.12).** No per-customer delivery metrics. Fixed: delivery latency and success rate per endpoint, an alert on the platform-wide "status changes not delivered within 60 s" flow metric, and a customer-facing delivery log.

**The resulting design:**

```mermaid
flowchart LR
    SS["Shipment service"] --> OB[("Outbox table")]
    OB --> CDC["Outbox relay / CDC"]
    CDC --> K["Kafka: shipment-status<br/>keyed by shipment id"]
    K --> WS["Webhook dispatcher"]
    WS --> DT[("webhook_delivery")]
    WS --> EP["Egress proxy<br/>SSRF filter"]
    EP --> C["Customer endpoints"]
    DT --> RS["Retry scheduler<br/>backoff + jitter, 24 h"]
    RS --> EP
    RS --> DLQ["DLQ + customer delivery log"]
```

```
Shipment svc --tx--> [outbox] --relay--> Kafka (key = shipment id)
                                              |
                                      Webhook dispatcher
                                       |             |
                              [webhook_delivery]   per-endpoint bulkhead,
                                       |           5 s timeout, breaker
                                Retry scheduler          |
                             (backoff, jitter, 24 h)  Egress proxy (SSRF filter)
                                       |                 |
                               DLQ + delivery log   Customer endpoints
```

**What the review did not change:** Kafka keyed by shipment id was already right for per-shipment ordering, and Postgres for subscriptions was already right for the volume. **Most of the findings were omissions, not wrong choices,** which is the usual result and the reason the checklist exists.

## 141.17 The Thirty-Question Version

When there is only time for one pass, ask these.

```
REQUIREMENTS
 1. What are the numbers: QPS (avg, peak), p99 target, availability, data size?
 2. What must never be wrong, and what may be stale for how long?
 3. What is explicitly out of scope?
CAPACITY
 4. What is the bottleneck resource at peak, and at 10x?
 5. What is the biggest single entity (tenant, user, event), and is it handled?
APIS AND DATA
 6. Is every mutating call idempotent?
 7. Which index serves each hot query?
 8. Who owns each table, and is there exactly one writer?
 9. What is the shard or partition key, and is it in every hot query?
10. What is the retention and deletion mechanism for each dataset?
CORRECTNESS
11. What happens when two requests claim the same scarce thing at once?
12. Is there any dual write?
13. Are all consumers idempotent?
14. Which reads may go to replicas or caches, and which must not?
ASYNC
15. Where are offsets or acks committed, and what happens to poison messages?
16. Is consumer lag alerted on, in time?
RELIABILITY
17. Does every remote call have a timeout, and what is it based on?
18. Where are retries, and do they have backoff, jitter, a budget, one layer?
19. Which dependencies are soft, and what is each fallback?
20. What happens when the cache is empty, the primary dies, a zone is lost?
21. What is shed first under overload?
RECOVERY
22. What are RPO and RTO, and when was failover last rehearsed?
23. When was a backup last restored, and how long did it take?
SECURITY
24. Where is authorisation checked for each object access?
25. Where are secrets stored, and can they be rotated without a deploy?
26. Is all traffic encrypted, and is the public API rate limited per client?
OBSERVABILITY
27. What are the SLOs, and which alert pages someone when they burn?
28. Can one request be traced across every service and queue it touches?
OPERATIONS AND COST
29. How is a bad deploy or config change rolled back, and how fast?
30. What does it cost per month, what dominates, and what is cost per request?
```

---

**Next chapter: Chapter 142, Technology Selection Guide.** How to choose between the concrete technologies this book has discussed, from PostgreSQL against DynamoDB to Kafka against RabbitMQ and Redis against Memcached, with the questions that decide each choice and the signals that it is time to switch.
