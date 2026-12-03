# Chapter 139: Interview Cheat Sheets

Chapter 138 compressed the book chapter by chapter. This chapter reorganises the same material the way an interview actually uses it: by phase and by problem type. Each section is a self-contained sheet meant to fit on one or two printed pages. **Sheet 1 is the spine;** everything else plugs into a step of it. Use the sheets in three ways: read all of them once to see the shape, rehearse Sheets 1, 3 and 7 aloud before every mock interview, and keep Sheet 4 (the numbers) until you can reproduce it from memory. None of this replaces the case-study chapters (102 to 129). A cheat sheet tells you which pattern to reach for; only practice tells you how it behaves when the interviewer pushes on it.

## 139.1 Sheet 1: The Forty-Five Minute Framework

**The shape of the interview,** from Chapter 97, with the time budget from Chapter 4:

```mermaid
flowchart LR
    A["1. Clarify<br/>5 min"] --> B["2. Estimate<br/>3 to 5 min"]
    B --> C["3. API<br/>5 min"]
    C --> D["4. Data model<br/>5 min"]
    D --> E["5. High level design<br/>10 min"]
    E --> F["6. Deep dives<br/>10 to 12 min"]
    F --> G["7. Trade-offs and wrap-up<br/>3 to 5 min"]
```

```
 0:00  CLARIFY        scope, users, scale, NFRs, non-goals           (Ch 97)
 0:05  ESTIMATE       QPS (avg, peak), read:write, storage, bandwidth (Ch 75-79)
 0:10  API            3 to 6 endpoints, pagination, idempotency      (Ch 98)
 0:15  DATA MODEL     entities, keys, access patterns, store choice  (Ch 98)
 0:20  HLD            boxes, arrows, one read and one write traced   (Ch 99)
 0:30  DEEP DIVES     the 2 or 3 hard parts, failure handling        (Ch 99, 100)
 0:42  WRAP-UP        trade-offs, bottlenecks at 10x, improvements   (Ch 101)
```

**What to say at each step:**

| Step | Say this | Avoid this |
|---|---|---|
| Clarify | "Let me confirm the core use cases and the scale before designing." | Designing before scope is agreed |
| Estimate | "Roughly 100 million DAU, 10 actions a day, so about 10,000 QPS average, 50,000 at peak." | Precise arithmetic that eats ten minutes |
| API | "`POST /v1/shipments` with an `Idempotency-Key` header, returns 201." | Skipping straight to boxes |
| Data | "The hot query is by user, newest first, so partition by `user_id`, sort by time." | Naming a database before the access pattern |
| HLD | "Let me walk a write through this, then a read." | A diagram with no request traced through it |
| Deep dive | "The hard part here is the celebrity fan-out. Two options..." | Waiting to be asked where it breaks |
| Wrap-up | "I chose X, which gives A at the cost of B, because of requirement C." | "It depends" with nothing after it |

**Three habits that separate strong candidates:**

- **Drive.** Announce each phase and check in: "I have the core design; shall I go deeper on the feed or on storage?"
- **Number everything.** Put QPS, storage and latency targets on the diagram (Chapter 2).
- **Name the hard part before the interviewer does.** Every problem has one or two (Sheet 7 lists them).

## 139.2 Sheet 2: Clarifying Questions

**Ask the questions whose answers change the design.** Every question below moves an architectural decision; if an answer would not change anything, do not ask it.

**Functional scope (Chapter 5):**

```
WHO      which actors? (end user, admin, partner API, internal service)
WHAT     the 3 to 5 core actions. Confirm explicitly what is OUT of scope
EDIT?    can things be edited, cancelled, deleted, undone? (state machines)
SEARCH?  by what? exact key, prefix, full text, geo, time range?
HISTORY? do we keep versions, audit trails, analytics?
REAL-TIME? must others see changes within seconds? push or poll?
```

**Scale and non-functional (Chapter 6):**

```
USERS        total, DAU, concurrent at peak
TRAFFIC      reads vs writes per user per day; peak factor; events (sales, launches)
DATA         object sizes; retention; growth rate
LATENCY      p99 target on the hot path; what counts as "fast"
AVAILABILITY target nines; which features may degrade first
CONSISTENCY  what must never be wrong (money, inventory, uniqueness)?
             what may be stale, and for how long?
GEOGRAPHY    single region or global? data residency rules?
CLIENTS      mobile (flaky networks, offline), web, third-party API
```

**The five questions that change the most:**

1. **What is the read:write ratio?** Decides cache and replicas vs partitioned writes.
2. **What must be strongly consistent?** Decides where you pay for coordination.
3. **What latency, at which percentile?** Decides synchronous vs async and caching depth.
4. **Is it global?** Decides multi-region replication and conflict handling.
5. **What is the largest single entity?** (biggest group, most-followed user, hottest event). Decides hot-key handling.

## 139.3 Sheet 3: Estimation in Five Minutes

**The constants (Chapters 75 to 79):**

```
1 day      = 86,400 s       ~ 10^5 s      (use 100,000, adjust at the end)
1 month    ~ 2.5 x 10^6 s
1 year     ~ 3 x 10^7 s
1 million requests/day  ~ 12 QPS
1 billion requests/day  ~ 12,000 QPS
```

**Powers of two and ten:**

| Power | Exact | Approx | Name |
|---|---|---|---|
| 2^10 | 1,024 | 10^3 | KB, thousand |
| 2^20 | 1,048,576 | 10^6 | MB, million |
| 2^30 | | 10^9 | GB, billion |
| 2^40 | | 10^12 | TB, trillion |
| 2^50 | | 10^15 | PB |

**The five calculations, in order:**

```
1. QPS        = DAU x actions per user per day / 10^5
   peak QPS   = QPS x peak factor (2 to 3 typical, 10 for spiky events)
2. read:write = split QPS into reads and writes
3. storage    = writes per day x bytes per write x retention days x replicas
4. bandwidth  = QPS x bytes per response (ingress and egress separately)
5. cache      = 20 percent of daily read working set x value size (80/20)
```

**Worked example, the tracking platform's public tracking API:**

```
DAU               20 million people tracking parcels
reads             5 tracking lookups/day each  = 10^8/day  = ~1,000 QPS avg
peak              x 5 (evening and sale days)  = ~5,000 QPS
writes            50 million scan events/day   = ~500 QPS avg, ~2,500 peak
event size        500 bytes
storage/day       5 x 10^7 x 500 B = 25 GB/day; x 365 x RF 3 = ~27 TB/year
egress            5,000 QPS x 2 KB = 10 MB/s = 80 Mbps at peak
cache             hot shipments: 10 million active x 2 KB = 20 GB, fits in Redis
```

**Conclusions to state out loud:** one Postgres primary handles 2,500 writes per second with headroom if writes are batched; reads at 5,000 QPS are a cache problem, not a database problem; 27 TB per year means partition by time and archive old data (Chapter 43).

## 139.4 Sheet 4: Numbers Every Engineer Should Know

**Latency, rounded (after the well-known table popularised by Jeff Dean and Peter Norvig, updated for current hardware):**

| Operation | Time | Relative |
|---|---|---|
| L1 cache reference | ~1 ns | |
| Branch mispredict | ~3 ns | |
| L2 cache reference | ~4 ns | |
| Mutex lock/unlock | ~20 ns | |
| Main memory reference | ~100 ns | 100x L1 |
| Compress 1 KB (fast codec) | ~2 us | |
| Read 1 MB sequentially from memory | ~10 to 50 us | |
| NVMe SSD random read (4 KB) | ~20 to 100 us | |
| Round trip in the same datacentre | ~0.5 ms | 5,000x memory |
| Read 1 MB sequentially from SSD | ~0.2 to 1 ms | |
| Redis GET over the network | ~0.2 to 1 ms | |
| Cross-zone round trip | ~1 to 2 ms | |
| HDD seek | ~5 to 10 ms | |
| Indexed Postgres point query (warm) | ~1 to 5 ms | |
| Read 1 MB sequentially from HDD | ~5 to 10 ms | |
| US East to US West round trip | ~60 to 70 ms | |
| Europe to US East round trip | ~80 to 90 ms | |
| Mumbai to US East round trip | ~180 to 220 ms | |

**Rules of thumb these imply:**

- **Light in fibre: about 1 ms of round trip per 100 km.** No engineering beats it (Chapter 7).
- **One network hop costs about as much as several thousand memory reads.** Batch calls, avoid chatty interfaces.
- **A cold intercontinental HTTPS request can spend 600 ms on handshakes** before your code runs (Chapters 7, 68).

**Throughput per component, single node, order of magnitude:**

| Component | Rough ceiling | Chapter |
|---|---|---|
| Stateless Spring Boot service | 1k to 10k req/s per instance, CPU-dependent | 21 |
| Postgres simple reads (cached) | 10k to 50k/s | 37 |
| Postgres simple writes | 5k to 20k/s (batched: more) | 37 |
| Redis | ~100k ops/s per core-bound instance, more with pipelining | 35 |
| Memcached | hundreds of thousands ops/s, multi-threaded | 36 |
| Kafka partition | ~10 MB/s write as a planning number | 53 |
| Kafka broker | hundreds of MB/s | 53 |
| Cassandra node | ~10k writes/s per core class of hardware | 46 |
| Load balancer (managed L7) | scales out; watch connection and rule limits | 30 |
| WebSocket gateway node | 100k to 1M idle connections, memory-bound | 73 |

**Sizes:**

```
UUID                     16 bytes binary, 36 as text
Snowflake id             8 bytes
Timestamp                8 bytes
Typical row              100 bytes to 1 KB
Tweet-sized post         ~300 bytes of text plus metadata ~1 KB
Image (compressed photo) 200 KB to 2 MB
1 minute of 1080p video  ~50 to 100 MB at source, ~20 to 40 MB streamed
Redis per-key overhead   ~50 to 100 bytes beyond key and value
```

**Availability:**

| Nines | Per year | Per 30 days | Per week |
|---|---|---|---|
| 99% | 3.65 days | 7h 12m | 1h 41m |
| 99.9% | 8h 46m | 43m 12s | 10m 5s |
| 99.95% | 4h 23m | 21m 36s | 5m 2s |
| 99.99% | 52m 34s | 4m 19s | 1m 0s |
| 99.999% | 5m 15s | 26s | 6s |

## 139.5 Sheet 5: The Standard Components and When to Reach for Them

**The default architecture** that almost every answer starts from and then bends to fit the problem:

```mermaid
flowchart TB
    U["Clients"] --> CDN["CDN<br/>static and cacheable"]
    U --> DNS["DNS"]
    DNS --> LB["Load balancer"]
    LB --> GW["API gateway<br/>auth, rate limits"]
    GW --> S1["Stateless service"]
    GW --> S2["Stateless service"]
    S1 --> C[("Cache<br/>Redis")]
    S1 --> DB[("Primary DB")]
    DB --> R[("Read replicas")]
    S1 --> Q["Queue or log<br/>Kafka"]
    Q --> W["Workers"]
    W --> OS[("Object storage")]
    W --> SE[("Search index")]
    CDN --> OS
```

```
                 Clients
            /      |       \
         CDN      DNS       (static assets, media from object storage)
                   |
            Load balancer
                   |
             API gateway  (TLS, authN, rate limits)
             /          \
    Stateless svc    Stateless svc
       |    |    \
    Cache  Primary DB --> Read replicas
            |
       Queue / log (Kafka)
            |
         Workers ------> Object storage, search index, notifications
```

**When to reach for each:**

| Component | Reach for it when | Do not when | Key fact | Ch |
|---|---|---|---|---|
| CDN | Static assets, media, cacheable public responses, global users | Per-user uncacheable data with no latency gain | Hit ratio is a cache-key problem | 32 |
| Load balancer | More than one instance | Never skip it for a fleet | L7 for HTTP/2, gRPC, WebSockets | 30 |
| API gateway | Public API: auth, quotas, routing | As a home for business logic | Rate limit before auth | 28 |
| Cache (Redis) | Read-heavy, tolerable staleness, hot keys | Zero staleness budget | TTL plus delete on write | 33 to 35 |
| Relational DB | Transactions, constraints, joins, most systems | Massive write scale with simple access | Scale up and replicate before sharding | 37 |
| Key-value or wide-column | Huge write volume, known access patterns, simple keys | Ad hoc queries, multi-row transactions | Model queries first | 38, 46 |
| Document DB | Variable shape aggregates read together | Many-to-many relationships | Embed when bounded | 38 |
| Search engine | Full text, faceting, relevance, geo | Source of truth | Fed by CDC, eventually consistent | 120 |
| Object storage | Blobs: images, video, files, backups | Small mutable records | Pre-signed URLs, lifecycle tiers | 110 |
| Kafka (log) | Event streams, fan-out to many consumers, replay, ordering per key | Per-message delay, priority, task queues | Ordering per partition only | 53 |
| RabbitMQ / SQS (queue) | Task distribution, retries, DLQ, per-message ack | Replay, many independent consumers of history | Work to a broker, facts to a log | 54 |
| Workers | Anything the user is not waiting for | Work on the critical response path | Idempotent, at-least-once | 56 |
| WebSocket gateway | Bidirectional real-time (chat, games, collaboration) | One-way server push | Needs a routing backplane | 73 |
| SSE | Server push, notifications, token streaming | Client-to-server streams | Auto reconnect with `Last-Event-ID` | 74 |
| Coordination (etcd, ZooKeeper) | Leader election, config, locks with fencing | General data storage | Small, strongly consistent | 19, 51 |
| Bloom filter | Fast "definitely not present" checks | Exact membership | ~10 bits per item at 1 percent | 49 |
| Consistent hashing | Distributing keys across a changing set of nodes | Fixed node counts with a directory | Moves 1/N keys on change | 50 |
| Rate limiter | Public APIs, abuse, fairness | Never skip on public APIs | Per client, token bucket | 62 |
| Circuit breaker | Calls to dependencies that can be slow | In place of timeouts | Slow calls count as failures | 60 |
| Service mesh | Many services, many languages, mTLS everywhere | Fewer than ~10 services | Retry in one layer | 27 |

**Data store selection in one tree:**

```mermaid
flowchart TD
    A["What is the data?"] --> B{"Blob over ~1 MB?"}
    B -- yes --> OS["Object storage + CDN"]
    B -- no --> C{"Needs transactions,<br/>constraints, joins?"}
    C -- yes --> SQL["Relational (Postgres)"]
    C -- no --> D{"Write volume beyond<br/>one primary?"}
    D -- yes --> E{"Access by key<br/>and range only?"}
    E -- yes --> WC["Wide-column or KV<br/>(Cassandra, DynamoDB)"]
    E -- no --> SQLS["Sharded relational"]
    D -- no --> F{"Full text or relevance?"}
    F -- yes --> SE["Search engine (derived)"]
    F -- no --> G{"Graph traversals<br/>of variable depth?"}
    G -- yes --> GR["Graph DB"]
    G -- no --> SQL
```

```
Blob > 1 MB?                          -> object storage + CDN
Transactions, constraints, joins?     -> relational
Writes beyond one primary?
    key and range access only         -> wide-column / key-value
    otherwise                         -> sharded relational
Full text, relevance, facets?         -> search engine (derived from the source of truth)
Variable-depth traversals?            -> graph database
Otherwise                             -> relational. It is the default.
```

## 139.6 Sheet 6: Patterns per Problem Type

Every common interview problem is a combination of a small number of recurring sub-problems. Recognise the sub-problem and the pattern follows.

| Problem type | Examples | Core pattern | The hard part | Ch |
|---|---|---|---|---|
| **Read-heavy lookup** | URL shortener, product page, tracking status | Cache-aside plus replicas, CDN for public data | Cache invalidation, hot keys | 33, 102 |
| **Write-heavy ingestion** | Metrics, location updates, scan events, logs | Append to a log (Kafka), batch into an LSM or time-partitioned store | Partition key skew, backpressure | 53, 43 |
| **Feed / timeline** | Twitter, Instagram, Facebook | Fan-out on write plus pull for celebrities | Celebrity fan-out, ranking | 105 |
| **Real-time messaging** | WhatsApp, Slack | Connection gateways plus session registry plus per-user inbox | Offline delivery, ordering, receipts | 103, 112 |
| **Collaborative editing** | Google Docs, Figma | OT with a per-document sequencer or CRDTs | Concurrent edits, offline | 126 |
| **Media upload and streaming** | YouTube, Netflix, Spotify | Pre-signed upload, async transcode, segments, ABR, CDN | Transcoding pipeline, CDN cost | 106 to 108 |
| **File sync** | Dropbox, Drive | Content-addressed chunks plus a consistent metadata service | Conflicts, delta sync | 109 |
| **Proximity / geo** | Uber, Tinder, Yelp | Geohash, quadtree, or H3 index in memory; partition by region | Moving objects, hot cities | 117, 118 |
| **Inventory / booking** | Tickets, hotels, flash sales | Hold with TTL, atomic conditional decrement, then confirm | Contention, never oversell | 124, 89 |
| **Payments / money** | Stripe, wallets | Idempotency keys, double-entry ledger, saga, reconciliation | Unknown outcomes on timeout | 121 |
| **Counters / leaderboards** | Likes, views, game ranks | Sharded counters, Redis sorted sets, async aggregation | Hot counters, exactness | 35 |
| **Search / autocomplete** | Search engine, typeahead | Inverted index, staged ranking, prefix tries from logs | Freshness vs cost | 120 |
| **Notifications** | Push, email, SMS | Accept fast, per-channel queues, preferences, dedupe | Provider limits, priority | 122 |
| **Rate limiting** | API protection | Token bucket or sliding window counter in Redis, local plus sync | Distributed accuracy | 62 |
| **Unique ID generation** | Any distributed insert | Snowflake (time + node + sequence), UUIDv7, or counter ranges | Clock skew, ordering | 42, 102 |
| **Job scheduling** | Cron at scale, delayed tasks | Durable job table with `SKIP LOCKED`, or time-bucketed queues | Exactly-once execution | 37, 51 |
| **Distributed cache** | Memcached, Redis cluster | Consistent hashing, replication, eviction | Hot keys, node loss | 123 |
| **Web crawler** | Search crawler | URL frontier with per-host politeness, dedupe by fingerprint | Politeness, traps | 120 |
| **Analytics pipeline** | Clickstream, dashboards | Events to Kafka, stream aggregation, columnar warehouse | Late data, exactly-once counts | 53, 56 |
| **Video calls** | Zoom | SFU with simulcast, UDP media, TURN fallback | Bandwidth adaptation | 127 |
| **LLM serving** | ChatGPT | GPU pools, continuous batching, SSE streaming, token rate limits | GPU capacity, tail latency | 129 |

**The sub-problem patterns in more detail:**

```
HOT KEY            replicate reads (local L1, read replicas of the key),
                   split writes (key#0..key#N, sum on read), single-flight misses
CELEBRITY          push for normal accounts, pull and merge for accounts above
                   a follower threshold
NEVER OVERSELL     UPDATE ... SET remaining = remaining - 1
                   WHERE id = ? AND remaining > 0   (zero rows = sold out)
EXACTLY ONCE       client idempotency key + unique constraint + stored response
ORDER MATTERS      partition by the entity whose order matters; sequence numbers
OFFLINE CLIENTS    per-user inbox, sync from a cursor, client-generated ids
UNKNOWN OUTCOME    query the downstream by idempotency key before retrying
LONG WORKFLOWS     durable state machine (saga) with deadlines and a sweeper
BIG FILES          chunk, hash, resumable upload, pre-signed URLs, CDN
GEO QUERIES        cell index (geohash or H3), search the cell and neighbours
TIME-SERIES DATA   partition by time, downsample old data, drop partitions
SPIKY TRAFFIC      queue to absorb, waiting room, autoscale plus headroom, shed
```

## 139.7 Sheet 7: Deep Dives, What Interviewers Push On

The second half of an interview is the interviewer finding where your design breaks. These are the pushes that come up most often, with the shape of a strong answer.

| Push | Strong answer, in short | Ch |
|---|---|---|
| "What if this key gets 100x the traffic?" | Hot key: L1 cache in each instance with short TTL, single-flight on miss, replicate the key or split writes into N sub-keys summed on read | 9, 33 |
| "The cache goes down." | Degrade to slower, not broken: admission control in front of the DB, serve stale where allowed, warm gradually on recovery | 33, 13 |
| "Two users book the last seat at once." | Atomic conditional update or unique constraint is the serialisation point; the loser gets a clean "sold out" | 16, 124 |
| "The payment provider times out." | The outcome is unknown: query by idempotency key, never blind retry; saga holds the order in PENDING with a deadline and a sweeper | 52, 59, 121 |
| "The consumer crashes mid-batch." | At-least-once: offsets committed after processing, processing idempotent via event id in the same transaction | 20, 53 |
| "How do you keep the DB and Kafka in sync?" | Transactional outbox or CDC; never two separate writes | 52, 56 |
| "The primary database dies." | Semi-sync replica with RPO near zero, automated failover with fencing, pooler absorbs reconnects, idempotent client retries | 44, 48 |
| "A region goes down." | Active-passive with async replication (state the RPO) or active-active with home-region routing to avoid conflicts; DNS or anycast to shift traffic | 45, 31 |
| "Traffic spikes 10x for a sale." | Queue and waiting room to absorb, pre-scale, cache read paths, shed low-priority work, rate limit per client | 62, 124 |
| "How do users see their own write immediately?" | Return the result from the write, or read-your-writes via a version token or leader read for a short window | 18, 47 |
| "How do you order messages?" | Per-conversation sequence numbers assigned by a single owner; partition by conversation id | 53, 103 |
| "How do you paginate?" | Cursor (keyset) pagination on an indexed sort key; never offset at depth | 39, 69 |
| "How do you generate ids?" | Snowflake or UUIDv7 (time-sortable); counter ranges per node for short codes | 42, 102 |
| "The feed is slow for users following 5,000 accounts." | Precomputed timelines (fan-out on write), hydrate from cache, celebrities merged at read | 105 |
| "How do you know it is working?" | SLOs on the user-visible path, RED metrics, tracing, alerts on burn rate, flow-completion metric for async paths | 64, 65, 56 |
| "What about abuse?" | Per-client rate limits, auth on every object access, input validation, bot detection at the edge | 62, 66 |
| "How do you deploy without downtime?" | Rolling or blue-green, readiness gates, graceful drain, expand-migrate-contract schema changes | 23, 37 |
| "Data grows 100x." | Partition by time, archive cold data to object storage, shard by tenant or user when one primary is not enough | 42, 43 |

## 139.8 Sheet 8: Failure Handling on One Page

**For every arrow on the diagram, answer three questions: what if it is slow, what if it is down, what if it returns something wrong?** (Chapter 100.)

```
EVERY REMOTE CALL
  timeout          from the callee's p99 plus margin; budgeted down the chain
  retry            only transient errors, full jitter, cap, budget ~10 percent,
                   ONE layer, only with an idempotency key on writes
  circuit breaker  slow calls count as failures; fast fallback behind it
  bulkhead         bounded concurrency per dependency; reject, do not queue
  fallback         cached, default, degraded, deferred, or a clear 503

EVERY ASYNC HOP
  outbox or CDC for publish; at-least-once; idempotent consumers
  DLQ with alerting; retries with backoff; replay is throttled
  ordering by partition key; version guards for reordering

EVERY STORE
  replication with a stated RPO; automated failover with fencing
  backups restored on a schedule; PITR retention > time to detect
  capacity alarms ahead of exhaustion (disk, connections, partitions)

EVERY SERVICE
  stateless, N+2 instances across zones, graceful shutdown
  health: liveness local only; readiness gates traffic
  load shedding by priority under overload
```

**Degradation ladder** (what to give up first, decided in advance):

```
1. Recommendations, analytics, prefetching      drop first
2. Freshness (serve stale cache, banner "may be delayed")
3. Non-critical writes (queue them, process later)
4. Search, history, secondary views
5. Core read path                                protect
6. Payments, bookings, safety-critical writes    protect at all costs
```

**Recovery numbers to state:** RPO (data you can lose), RTO (time to recover), MTTR components (detect, diagnose, mitigate, verify). Mitigation (roll back, fail over, shed) comes before diagnosis (Chapter 10).

## 139.9 Sheet 9: Consistency Decisions

**Choose per operation, not per system** (Chapters 14, 15, 18, 19).

| Operation | Model | Mechanism |
|---|---|---|
| Debit an account, reserve a seat, claim a username | Strong (linearizable on that key) | Single leader, conditional update, unique constraint |
| Show the user what they just wrote | Read your writes | Return from write, version token, leader read window |
| Scroll a feed without items jumping back | Monotonic reads | Sticky replica per session or version token |
| Show a like count | Eventual | Async counters, cache with TTL |
| Show a parcel's latest scan | Eventual with bounded staleness | Replica or cache with lag monitoring and an age label |
| Collaborative edits | Convergent (strong eventual) | OT sequencer or CRDT |
| Cross-service workflow | Eventual with compensations | Saga plus outbox |

**The quorum facts:**

```
R + W > N        read and write sets overlap: read-after-write on one key
W = N, R = 1     read-heavy: pay on writes
W = 1, R = N     write-heavy: pay on reads (rare)
majority         floor(N/2) + 1; 2f + 1 nodes tolerate f failures
LOCAL_QUORUM     strong in-region, async across regions
```

**Isolation facts** (Chapter 16): Postgres default Read Committed permits lost updates; snapshot isolation permits write skew; `SERIALIZABLE` needs retry on `40001`.

## 139.10 Sheet 10: The Trade-off Vocabulary

**The sentence template:** "I chose **X**, which gives **A** at the cost of **B**, because the requirement is **C**. If **C** changed to **D**, I would switch to **Y**."

| Trade-off | One side | Other side | Decide by |
|---|---|---|---|
| Consistency vs availability | CP: refuse during partition | AP: serve and reconcile | Cost of a wrong answer vs no answer |
| Consistency vs latency | Synchronous quorum | Async, local reads | Who must see it, how soon (PACELC) |
| Push vs pull | Fan-out on write: fast reads | Fan-out on read: cheap writes | Read:write ratio, follower skew |
| Sync vs async | Simple, immediate result | Decoupled, resilient, eventual | Is the user waiting for it? |
| SQL vs NoSQL | Transactions, joins, flexibility | Scale on known access patterns | Access patterns and invariants |
| Normalise vs denormalise | One source, cheap writes | Fast reads, update fan-out | Read:write ratio |
| Cache vs no cache | Lower latency and load | Staleness, invalidation complexity | Staleness budget |
| Monolith vs microservices | Simplicity, transactions | Team independence | Team count and coordination cost |
| Strong vs eventual delivery | Exactly what was sent, slower | At-least-once with idempotency | Almost always the second |
| Batch vs stream | Simple, efficient, late | Fresh, complex | Freshness requirement |
| Precompute vs compute on read | Fast reads, storage, staleness | Fresh, slow reads | Query cost times frequency |
| Replication vs erasure coding | Fast reads and repair, 3x cost | ~1.4x cost, slower repair | Hot vs cold data |
| Fail open vs fail closed | Availability | Safety | What happens if the check is skipped |

**Phrases that signal judgement:**

- "This is the simplest thing that meets the requirement; I would add X only when we measure Y."
- "This component is a soft dependency: if it is down, we degrade to Z."
- "The bottleneck at 10x is the primary's write rate; the next step is partitioning by tenant."
- "That number is an assumption; I would validate it with a load test before committing."

## 139.11 Sheet 11: The Low Level Design Interview

**The LLD sequence** (Chapters 3, 80 to 86, and the case studies 87 to 96):

```
1. CLARIFY     use cases as sentences; actors; constraints; what is out of scope
2. ENTITIES    nouns become candidate classes; filter to those with state or behaviour
3. RELATIONS   class diagram: composition, aggregation, inheritance, interfaces
4. BEHAVIOUR   key methods and their contracts; state machines for lifecycles
5. PATTERNS    only where something varies (see the map below)
6. CONCURRENCY what is shared? atomic claims, locks, immutable values
7. CODE        the core classes and the trickiest method, compilable
8. EXTEND      show a new requirement lands as a new class, not new if-branches
```

**Pattern map: reach for it when you see this:**

| You see | Reach for | Ch |
|---|---|---|
| A `switch` on type or algorithm choice | Strategy | 83 |
| Behaviour depends on the current lifecycle stage | State pattern | 88, 95 |
| Others must react when something changes | Observer | 83 |
| Object creation depends on input type | Factory | 82 |
| Many optional parameters, immutable result | Builder | 82 |
| Add behaviour without changing a class (caching, logging) | Decorator | 84 |
| Wrap a third-party API in your own interface | Adapter | 84 |
| Simplify a complex subsystem | Facade | 84 |
| Control access, lazy loading, remote calls | Proxy | 84 |
| Undo, history, queued operations | Command | 92 |
| A request passes through handlers until one takes it | Chain of responsibility | 88 |
| Persistence hidden from domain logic | Repository | 85 |

**Concurrency checklist for LLD:** identify shared mutable state; make claims atomic (`compareAndSet`, `ConcurrentHashMap.compute`, DB conditional update); keep lock scope small and ordered; prefer immutable records; state which operations are thread-safe.

## 139.12 Sheet 12: Green Flags and Red Flags

**Green flags interviewers look for:**

- Requirements and numbers agreed **before** drawing.
- APIs and data model derived from access patterns.
- A design that works simply first, then scales with reasons.
- The hard part named and addressed unprompted.
- Every decision stated as a trade-off with the alternative named.
- Failure handling for each dependency: timeouts, retries with idempotency, fallbacks.
- Numbers on the diagram, and conclusions drawn from them.
- Listening: changing course when the interviewer adds a constraint.

**Red flags that sink otherwise good answers** (Chapter 143 covers these in depth):

- Drawing boxes in the first two minutes.
- Naming technologies ("Kafka, Cassandra, Kubernetes") without saying why.
- Microservices, sharding and multi-region for a system with 1,000 users.
- No numbers anywhere, or ten minutes of arithmetic with no conclusion.
- Ignoring the hot key, the celebrity, or the concurrent booking.
- "Exactly-once delivery", "the cache is always consistent", "we use 2PC across services".
- Retries without backoff, jitter, or idempotency.
- Silence. The interviewer grades reasoning they can hear.

## 139.13 Sheet 13: The Scaling Ladder

When an interviewer asks "how does this evolve as it grows?", walk up this ladder and **stop at the rung the numbers require.** Each rung exists because the previous one hit a specific limit (Chapters 9, 21, 22, 42).

```mermaid
flowchart TB
    R1["1. One server, one DB"] --> R2["2. Separate DB, scale up"]
    R2 --> R3["3. LB + stateless instances"]
    R3 --> R4["4. Cache + CDN"]
    R4 --> R5["5. Read replicas"]
    R5 --> R6["6. Async: queues and workers"]
    R6 --> R7["7. Partition by function (services)"]
    R7 --> R8["8. Shard the data"]
    R8 --> R9["9. Multi-region"]
```

```
RUNG  CHANGE                          TRIGGER (the limit just hit)
 1    one server, app + DB            prototype
 2    DB on its own machine, scale up CPU or memory contention between app and DB
 3    LB + N stateless instances      one app server's CPU; need for zero-downtime deploys
 4    cache + CDN                     read load on DB; latency for distant users
 5    read replicas                   read QPS beyond what cache absorbs
 6    queues + workers                slow work on the request path; spiky writes
 7    split by function               team coordination; workloads needing isolation
 8    shard by tenant or user         write QPS or storage beyond one primary
 9    multi-region                    regional availability target; latency; residency
```

**Rough traffic where each rung tends to appear** (highly workload-dependent, so state the assumption): rungs 1 to 3 cover thousands of users; caching and replicas carry most systems into millions; sharding is usually needed only past tens of thousands of writes per second or several terabytes of hot data; multi-region is driven by availability and latency requirements more than by load.

**The point to make out loud:** each rung adds operational cost and failure modes. Climbing one rung too early is a design mistake of the same size as climbing one too late, and the answer that names the trigger for each rung is the one that shows judgement.

---

**Next chapter: Chapter 140, Important Formulas.** Every formula the book relies on, from Little's Law and availability in series and parallel to Bloom filter false positive rates, quorum conditions and retry amplification, each with a worked example.
