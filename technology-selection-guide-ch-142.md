# Chapter 142: Technology Selection Guide

This chapter is the lookup table you reach for when a design needs a concrete product name. Every earlier chapter taught a mechanism: replication, partitioning, log-structured messaging, cache eviction, L7 routing. This one maps those mechanisms onto the technologies that implement them, so that when a requirement says "ordered, replayable events at 400,000 per second" you can say Kafka and also say why not RabbitMQ. Use it in three ways. **Before an interview,** read Section 142.1 and the decision trees, because the method transfers to products you have never used. **During a design,** jump to the category you need and read the table row by row against your requirements. **When reviewing someone else's design,** use Section 142.13's anti-patterns as a checklist. Every recommendation points back to the chapter that explains the mechanism, because a product name without the mechanism behind it is exactly what interviewers probe.

## 142.1 How to Choose: the Method Before the Products

The tracking platform's first architecture review rejected a proposal to move shipment storage from PostgreSQL to a wide-column store. The proposal said the new store "scales better". The review asked three questions: what is the write rate (2,000 per second at peak, well inside a single PostgreSQL primary), what are the query patterns (eleven distinct ones, four of them joins across shipments, bookings, and warehouses), and who will operate it (a team of six, none of whom had run the proposed store). **The proposal had chosen a product before stating a requirement, and every answer pointed the other way.**

**Technology selection is requirements analysis with product names attached.** The product is the last decision, not the first.

### 142.1.1 The six questions, in order

```
1. ACCESS PATTERN   What are the reads and writes, exactly?
                    Point lookup, range scan, join, aggregate,
                    full-text, graph traversal, append-only?

2. CONSISTENCY      What happens if a reader sees stale data?
                    Money and inventory: unacceptable.
                    Like counts and feeds: fine. (Chapters 14, 18, 19)

3. SCALE            Numbers, not adjectives. QPS, read/write ratio,
                    data size in one and three years. (Chapters 75 to 79)

4. LATENCY          p99 target on the request path. Is this
                    synchronous or can it be asynchronous? (Chapter 7)

5. DURABILITY       Can this data be rebuilt from somewhere else?
                    If yes, it may live in a cache. If no, it needs
                    replication and backups. (Chapter 12)

6. OPERATIONS       Who runs it at 3 a.m.? Managed or self-hosted?
                    Does the team already know it?
```

**Question six eliminates more candidates than the other five combined,** and it is the one engineers skip. A technology your team cannot operate is a technology that will fail in a way nobody can diagnose.

### 142.1.2 The default stack and the burden of proof

**Start from a boring default and make every departure justify itself.** For most backend systems the default is:

| Need | Default | Departure needs a reason like |
|---|---|---|
| System of record | **PostgreSQL** | Write rate beyond one primary, or a key-value access pattern at massive scale |
| Cache | **Redis** | Pure ephemeral string cache at extreme scale (Memcached), or a per-instance hot set (in-process) |
| Async work | **A managed queue or RabbitMQ** | Replay, ordering per key, many consumers of the same events (Kafka) |
| Event stream | **Kafka** | Simple task distribution with per-message acks and routing (RabbitMQ) |
| Public API | **REST over HTTPS** | Internal high-volume RPC (gRPC), client-shaped aggregation (GraphQL) |
| Blob storage | **Object storage (S3 or equivalent)** | Low-latency random writes to a shared file (block or file storage) |
| Search | **PostgreSQL full-text** until it hurts, then **Elasticsearch or OpenSearch** | Relevance tuning, facets, or index size beyond one database |
| Observability | **OpenTelemetry into Prometheus, a log store, and a trace store** | Budget or team constraints favouring a single vendor |

**The default is not the best technology. It is the technology with the fewest surprises,** and surprises are what cause outages. Dan McKinley's "Choose Boring Technology" frames this as a budget: each team has a small number of innovation tokens, and spending one on a novel database means not spending it on the product.

### 142.1.3 How the decision feels in practice

```mermaid
flowchart TD
    R["Requirement stated in numbers"] --> M["Identify the mechanism needed<br/>e.g. ordered replayable log"]
    M --> C["List products implementing it"]
    C --> F{"Can the team operate it,<br/>or is it managed?"}
    F -->|No| C
    F -->|Yes| D{"Does the default already do this?"}
    D -->|Yes| U["Use the default"]
    D -->|No| N["Adopt the new product<br/>and write down why"]
```

```
  requirement, in NUMBERS
        |
  which MECHANISM satisfies it?     (ordered log, LSM tree, L7 routing...)
        |
  which PRODUCTS implement that mechanism?
        |
  can we OPERATE it (or buy it managed)?  -- no --> next product
        |
  does our DEFAULT already do it?  -- yes --> use the default
        |
       no
        |
  adopt it, and WRITE DOWN WHY (an architecture decision record)
```

**Writing down why matters because the reason expires.** A choice made for a write rate of 50,000 per second should be revisited when the product pivots and the rate falls to 500. An architecture decision record makes the assumption visible so someone can notice it is no longer true.

## 142.2 Databases

### 142.2.1 The families and what each is shaped for

**A database is a data structure on disk with a network protocol in front of it.** The data structure decides which queries are cheap. B-trees make point lookups and range scans cheap and writes moderately expensive. LSM trees make writes cheap and reads slightly more expensive. Columnar layouts make aggregates over a few columns cheap and single-row reads expensive. (Chapters 37 to 40.)

| Family | Shape | Strong at | Weak at | Examples | Chapter |
|---|---|---|---|---|---|
| **Relational** | Tables, rows, B-tree indexes | Joins, transactions, ad hoc queries, constraints | Horizontal write scaling without sharding | PostgreSQL, MySQL, SQL Server, Oracle | 37 |
| **Distributed SQL (NewSQL)** | Relational on a consensus-replicated, range-partitioned store | Horizontal scale with SQL and serializable transactions | Latency (consensus per write), cost, operational novelty | Spanner, CockroachDB, YugabyteDB, TiDB | 19, 52 |
| **Key-value** | Hash or range partitioned keys | Predictable single-digit-millisecond lookups at any scale | Anything other than access by key | DynamoDB, Redis (as a store), Riak | 38 |
| **Wide-column** | Partition key plus clustering key, LSM storage | Very high write rates, time-ordered data per key | Ad hoc queries; you design a table per query | Cassandra, ScyllaDB, HBase, Bigtable | 38, 46 |
| **Document** | JSON-like documents, secondary indexes | Flexible schemas, aggregates read as a whole | Cross-document joins and transactions (improving) | MongoDB, Couchbase, Firestore | 38 |
| **Graph** | Nodes and edges, index-free adjacency | Multi-hop traversals | Aggregates over the whole dataset, sharding | Neo4j, Amazon Neptune, JanusGraph | 38 |
| **Time-series** | Time-partitioned, compressed columns | Append-heavy metrics, downsampling, retention | Updates, arbitrary joins | TimescaleDB, InfluxDB, Prometheus TSDB | 64 |
| **Columnar OLAP** | Column-oriented, vectorised execution | Aggregates over billions of rows | Point lookups, frequent updates | ClickHouse, Druid, Pinot, BigQuery, Redshift, Snowflake | 40 |
| **Search engine** | Inverted index | Full-text relevance, facets | Being a system of record | Elasticsearch, OpenSearch, Solr | 120 |
| **Vector** | Approximate nearest neighbour indexes | Similarity search over embeddings | Exact queries, transactions | pgvector, Pinecone, Milvus, Weaviate | 129 |

### 142.2.2 The decision tree

```mermaid
flowchart TD
    S["New data store needed"] --> Q1{"Is this the system of record<br/>and can it fit on one primary<br/>for the next 2 to 3 years?"}
    Q1 -->|Yes| PG["Relational: PostgreSQL or MySQL"]
    Q1 -->|No| Q2{"Do you need multi-row<br/>ACID transactions and SQL?"}
    Q2 -->|Yes| Q3{"Willing to shard yourself?"}
    Q3 -->|Yes| SH["Sharded PostgreSQL or MySQL<br/>Vitess, Citus"]
    Q3 -->|No| NS["Distributed SQL<br/>Spanner, CockroachDB, YugabyteDB"]
    Q2 -->|No| Q4{"Access is always by a known key?"}
    Q4 -->|Yes, modest volume| KV["Key-value: DynamoDB"]
    Q4 -->|Yes, huge write rate,<br/>time-ordered per key| WC["Wide-column: Cassandra, ScyllaDB"]
    Q4 -->|No| Q5{"What dominates the queries?"}
    Q5 -->|Multi-hop relationships| GR["Graph: Neo4j, Neptune"]
    Q5 -->|Aggregates over huge history| OL["Columnar: ClickHouse, BigQuery"]
    Q5 -->|Full-text relevance| SE["Search: Elasticsearch, OpenSearch"]
    Q5 -->|Flexible nested documents| DO["Document: MongoDB"]
    Q5 -->|Metrics over time| TS["Time-series: TimescaleDB, Prometheus"]
```

```
  NEW DATA STORE
     |
  system of record AND fits one primary for 2 to 3 years?
     |-- yes --> RELATIONAL (PostgreSQL, MySQL)          <- most systems stop here
     |
     no
     |
  need multi-row ACID + SQL?
     |-- yes --> shard it yourself?  yes --> Vitess, Citus
     |                               no  --> DISTRIBUTED SQL (Spanner, CockroachDB)
     |
     no
     |
  always accessed by a known key?
     |-- yes, modest volume             --> KEY-VALUE (DynamoDB)
     |-- yes, huge time-ordered writes  --> WIDE-COLUMN (Cassandra, ScyllaDB)
     |
     no: what dominates?
        multi-hop relationships  --> GRAPH (Neo4j, Neptune)
        aggregates over history  --> COLUMNAR (ClickHouse, BigQuery)
        full-text relevance      --> SEARCH (Elasticsearch, OpenSearch)
        nested flexible docs     --> DOCUMENT (MongoDB)
        metrics over time        --> TIME-SERIES (TimescaleDB, Prometheus)
```

**"Fits one primary" covers more systems than intuition suggests.** A well-tuned PostgreSQL primary on modern hardware sustains tens of thousands of simple writes per second and holds several terabytes comfortably, and read replicas (Chapter 47) multiply read capacity. Most products never outgrow it. Chapter 77's sizing method tells you whether yours will.

### 142.2.3 Product by product

| Product | Choose it when | Avoid it when | Watch out for |
|---|---|---|---|
| **PostgreSQL** | You need transactions, joins, constraints, JSONB, extensions (PostGIS, pgvector, TimescaleDB) | One primary cannot absorb the write rate even after tuning | Vacuum and bloat, connection limits (use PgBouncer), replication lag on replicas |
| **MySQL / InnoDB** | Same as PostgreSQL; team familiarity; Vitess for sharding | You need rich SQL features or extensions | Replication modes, online schema changes need tooling (gh-ost, pt-osc) |
| **Amazon Aurora** | Managed MySQL or PostgreSQL with storage replicated across zones and fast failover | You need multi-region writes on a budget | Cost at high I/O, vendor coupling |
| **Spanner** | Global, horizontally scaled SQL with external consistency | Single-region workloads that fit PostgreSQL | Commit latency includes TrueTime wait and Paxos round trips; cost |
| **CockroachDB / YugabyteDB** | Spanner-like semantics, self-hostable, PostgreSQL wire compatibility | Latency-critical single-row writes | Hot ranges from sequential keys; transaction retries under contention |
| **DynamoDB** | Key-value or key-plus-sort-key access at any scale, fully managed, predictable latency | Ad hoc queries, analytics, many access patterns not known up front | Hot partitions, 400 KB item limit, GSI eventual consistency, scan costs |
| **Cassandra / ScyllaDB** | Very high write throughput, multi-datacenter, time-ordered per key, tunable consistency | Joins, transactions, read-modify-write | Tombstones, partition size, repair, query-first modelling |
| **MongoDB** | Documents read and written as a whole, evolving schema | Heavy relational joins | Unbounded array growth, choosing the shard key |
| **Neo4j / Neptune** | Queries traverse relationships several hops deep | Mostly single-entity lookups | Sharding graphs is hard; supernodes |
| **ClickHouse** | Real-time analytics over billions of events | Transactional workloads, frequent single-row updates | Merge behaviour, careful sort key design |
| **BigQuery / Snowflake / Redshift** | Warehouse analytics, separation of storage and compute | Serving user-facing low-latency queries | Cost per scan; partition and cluster tables |

### 142.2.4 Tracking platform example

```
shipments, bookings, warehouses   PostgreSQL primary + 2 read replicas
                                  (joins, transactions, 2,000 writes/s)
scan events (400,000/s at peak)   Kafka as the log, then Cassandra keyed by
                                  tracking code, clustered by scan time
public tracking lookups           Redis cache in front of the read path
analytics                         ClickHouse fed from Kafka
address search                    PostgreSQL trigram index, later OpenSearch
```

**One system, five stores, each chosen by access pattern.** That is polyglot persistence, and it is correct here because each store's workload is genuinely different. It becomes a mistake when the stores multiply faster than the team's ability to operate them (Section 142.13).

## 142.3 Caches

### 142.3.1 Where the cache sits matters more than which product

```
CLIENT / BROWSER   HTTP caching headers         zero network cost     Chapter 33
CDN / EDGE         static assets, public GETs   no origin load        Chapter 32
REVERSE PROXY      response caching             no app load           Chapter 29
IN-PROCESS         Caffeine, Guava              nanoseconds, per-instance, empties on deploy
DISTRIBUTED        Redis, Memcached             sub-millisecond, shared across instances
DATABASE           buffer pool, query cache     automatic, limited by RAM
```

**Each layer outward removes more load and makes invalidation harder.** A CDN entry can be purged, but not instantly; an in-process entry on sixty instances can only be invalidated by broadcasting to all sixty (Chapter 34).

### 142.3.2 Product comparison

| Product | Model | Choose it when | Avoid it when | Chapter |
|---|---|---|---|---|
| **Caffeine (in-process)** | Per-JVM, W-TinyLFU eviction | Tiny hot set read on every request (config, feature flags, reference data) | Data must be consistent across instances | 33 |
| **Redis** | Single-threaded command execution, rich data structures, optional persistence and replication | You need more than get/set: sorted sets for leaderboards, atomic counters, Lua scripts for rate limiting, streams, pub/sub | You need multi-threaded scaling on one node for plain strings at extreme volume | 35 |
| **Valkey** | Open-source fork of Redis created in 2024 after the Redis licence change | Same use cases as Redis with a permissive licence; offered by several cloud providers | Features introduced in Redis after the fork | 35 |
| **Memcached** | Multi-threaded, slab allocator, strings only, no persistence | Simple, very large, ephemeral key-value caching where multi-core throughput per node matters | You need data structures, persistence, or replication | 36 |
| **CDN (Cloudflare, CloudFront, Fastly, Akamai)** | Geographically distributed edge caches | Static assets, media, cacheable public API responses | Personalised or rapidly changing responses | 32 |
| **Database read replica** | A copy of the database | You need SQL queries, not key lookups, at higher read volume | Read-your-writes is required without routing logic | 47 |

### 142.3.3 Redis or Memcached: the short version

```mermaid
flowchart TD
    A{"Need data structures,<br/>atomic ops, persistence,<br/>or replication?"} -->|Yes| R["Redis or Valkey"]
    A -->|No| B{"Plain strings, huge volume,<br/>multi-core per node matters?"}
    B -->|Yes| M["Memcached"]
    B -->|No| R
```

```
  need sorted sets, counters, Lua, streams, persistence, or replicas?
     yes --> REDIS / VALKEY
     no  --> plain strings at huge volume, multi-core per node matters?
               yes --> MEMCACHED
               no  --> REDIS anyway (one fewer technology to learn)
```

**When in doubt, Redis,** because the team will eventually want a counter, a lock, a leaderboard, or a rate limiter, and Redis already does all four. Meta's published work on scaling Memcached shows that Memcached remains an excellent choice at enormous scale when the workload is pure look-aside caching. Chapter 130 has the full comparison.

### 142.3.4 Caching patterns by need

| Need | Pattern | Chapter |
|---|---|---|
| Read-heavy, tolerate brief staleness | **Cache-aside with TTL** | 33 |
| Read-after-write must be fresh | **Write-through, or delete on write** | 34 |
| Absorb write bursts | Write-behind (accept loss risk) | 33 |
| Hot key with expensive recomputation | **Request coalescing, early probabilistic refresh** | 33, 34 |
| Thundering herd after deploy | Shared distributed cache, warm-up, jittered TTLs | 33 |
| Negative lookups (missing keys) | Cache the miss briefly, or a Bloom filter | 49 |

## 142.4 Queues and Streams

### 142.4.1 Two models that look alike

**A queue distributes work; a log distributes events.** This single distinction answers most selection questions (Chapters 53 to 55).

```
QUEUE (RabbitMQ, SQS)                LOG (Kafka, Kinesis, Pulsar)
message delivered, acked, DELETED    record appended, RETAINED for days or forever
consumers compete for messages       each consumer group reads independently
per-message ack and redelivery       consumer tracks an OFFSET
routing by exchange, priority, TTL   ordering per PARTITION
replay: no                           replay: yes, rewind the offset
best for: tasks, jobs, commands      best for: event streams, many readers, rebuilds
```

### 142.4.2 Product comparison

| Product | Model | Choose it when | Avoid it when | Chapter |
|---|---|---|---|---|
| **Apache Kafka** | Partitioned, replicated, retained log | High-throughput event streams, many independent consumers, replay, ordering per key, stream processing, change data capture | Per-message routing, priorities, delayed delivery, tiny workloads where the cluster is overkill | 53 |
| **RabbitMQ** | AMQP broker with exchanges and queues; also quorum queues and streams | Task queues, complex routing (topic, headers), per-message acks, priorities, request-reply | Long retention and replay at high volume (its streams feature narrows this gap) | 54 |
| **Amazon SQS** | Managed queue; standard (at-least-once, best-effort order) and FIFO (ordered per group, deduplication) | You want zero operations for background jobs on AWS | You need replay or many consumers of one message (pair with SNS for fan-out) | 54, 55 |
| **Amazon SNS / Google Pub/Sub** | Managed publish-subscribe with push or pull subscriptions | Fan-out to many subscribers, serverless triggers | Strict ordering everywhere or long replay | 55 |
| **Amazon Kinesis Data Streams** | Managed sharded log | Kafka-like streaming without running Kafka, on AWS | Very high partition counts or the Kafka ecosystem (Connect, Streams) | 53 |
| **Apache Pulsar** | Log with compute separated from storage (BookKeeper), multi-tenancy, geo-replication | Many tenants, tiered storage, both queue and stream semantics | The team has no Pulsar experience and Kafka would do | 53 |
| **Redis Streams** | Append-only stream inside Redis with consumer groups | Modest volumes where Redis is already present | Durability guarantees comparable to a replicated log | 35 |
| **NATS / JetStream** | Lightweight messaging; JetStream adds persistence | Low-latency service messaging, edge and IoT | Large-scale retained event history | 55 |

### 142.4.3 The decision tree

```mermaid
flowchart TD
    S["Need asynchronous messaging"] --> Q1{"Must consumers replay history,<br/>or will several independent<br/>systems read the same events?"}
    Q1 -->|Yes| Q2{"Willing to operate a cluster?"}
    Q2 -->|Yes| K["Kafka, or Pulsar for multi-tenancy"]
    Q2 -->|No| MK["Managed Kafka, Kinesis,<br/>or Confluent Cloud"]
    Q1 -->|No| Q3{"Need routing rules, priorities,<br/>or per-message retry and DLQ?"}
    Q3 -->|Yes| RB["RabbitMQ, or SQS with DLQ"]
    Q3 -->|No| Q4{"Fan-out of one message<br/>to many subscribers?"}
    Q4 -->|Yes| PS["SNS plus SQS, or Google Pub/Sub"]
    Q4 -->|No| SQ["SQS or RabbitMQ work queue"]
```

```
  ASYNC MESSAGING NEEDED
     |
  replay history, OR many independent readers of the same events?
     |-- yes --> operate a cluster?  yes --> KAFKA (Pulsar if multi-tenant)
     |                               no  --> MANAGED KAFKA / KINESIS
     no
     |
  routing rules, priorities, per-message retry + dead letter queue?
     |-- yes --> RABBITMQ (or SQS + DLQ)
     no
     |
  one message fanned out to many subscribers?
     |-- yes --> SNS + SQS, Google Pub/Sub
     no  --> SQS or a RabbitMQ work queue
```

### 142.4.4 Requirements that change the answer

| Requirement | Implication |
|---|---|
| **Order per entity** (all events for one shipment in order) | Kafka with the entity id as the partition key; SQS FIFO with the entity id as the message group id |
| **Global total order** | One partition, which caps throughput at one consumer; question whether you really need it |
| **Exactly-once effects** | Not provided end to end by any broker. **Idempotent consumers** (Chapter 20) plus Kafka transactions for read-process-write within Kafka |
| **Delayed delivery** | RabbitMQ delayed exchange plugin, SQS delay queues, or a scheduler; Kafka has no native delay |
| **Very large messages** | Store the payload in object storage and send a pointer (the claim-check pattern) |
| **Atomic DB write plus publish** | The **transactional outbox** pattern (Chapters 52, 56), not dual writes |

## 142.5 Communication Protocols

### 142.5.1 Comparison

| Protocol | Transport and format | Choose it when | Avoid it when | Chapter |
|---|---|---|---|---|
| **REST** | HTTP, usually JSON | Public APIs, resource-oriented CRUD, maximum client compatibility, HTTP caching | High-volume internal calls where JSON parsing dominates; deeply nested client-specific shapes | 69 |
| **gRPC** | HTTP/2, Protocol Buffers | Internal service-to-service RPC, strict contracts, streaming, polyglot code generation | Browser clients without a proxy (gRPC-Web), public APIs for unknown consumers | 70 |
| **GraphQL** | Usually HTTP POST, JSON | Many client types needing different shapes of the same graph; reducing round trips from mobile | Simple CRUD; when you cannot afford query cost analysis and caching complexity | 71 |
| **WebSockets** | Full-duplex over a single upgraded TCP connection | Bidirectional, low-latency: chat, multiplayer games, collaborative editing | One-way server updates (use SSE); environments hostile to long-lived connections | 73 |
| **Server-Sent Events** | One-way server-to-client stream over HTTP | Live feeds, notifications, progress updates, token streaming from an LLM | Client-to-server messaging at high frequency | 74 |
| **Long polling** | Repeated HTTP requests held open | A fallback where nothing else works | Anything at scale | 73 |
| **Webhooks** | HTTP callbacks from server to a registered URL | Notifying third-party systems of events | Consumers that cannot expose an endpoint | 122 |
| **Message broker** | Asynchronous via Kafka, RabbitMQ | The caller does not need the answer now | The user is waiting for the result | 53, 54 |

### 142.5.2 The decision tree

```mermaid
flowchart TD
    S["Two parties need to communicate"] --> Q1{"Does the caller need<br/>the result right now?"}
    Q1 -->|No| AS["Asynchronous: queue or log"]
    Q1 -->|Yes| Q2{"Who is the client?"}
    Q2 -->|External developers, browsers| Q3{"Many client shapes<br/>over one data graph?"}
    Q3 -->|Yes| GQ["GraphQL"]
    Q3 -->|No| RE["REST"]
    Q2 -->|Internal services| GR["gRPC"]
    S --> Q4{"Does the server push<br/>updates over time?"}
    Q4 -->|One way| SSE["Server-Sent Events"]
    Q4 -->|Both ways, low latency| WS["WebSockets"]
    Q4 -->|To a third party's server| WH["Webhooks"]
```

```
  does the caller need the answer NOW?
     no  --> ASYNC (queue or log)
     yes --> who is calling?
               external developers, browsers --> many client shapes over one graph?
                                                   yes --> GRAPHQL
                                                   no  --> REST
               internal services            --> GRPC

  does the server PUSH updates over time?
     one way (server to client)    --> SSE
     both ways, low latency        --> WEBSOCKETS
     to a third party's server     --> WEBHOOKS
```

### 142.5.3 HTTP versions

| Version | Transport | Key property | Choose it when | Chapter |
|---|---|---|---|---|
| HTTP/1.1 | TCP | One request at a time per connection | Legacy compatibility | 72 |
| **HTTP/2** | TCP plus TLS | Multiplexed streams, header compression; TCP head-of-line blocking remains | Default for APIs and gRPC | 72 |
| **HTTP/3** | QUIC over UDP | Per-stream loss recovery, faster handshakes, connection migration | Mobile and lossy networks, CDNs | 72 |

**Most of the HTTP version choice is made for you by the CDN and load balancer.** The design decision is usually whether to terminate at the edge and speak HTTP/2 or HTTP/1.1 to the origin.

### 142.5.4 Serialisation formats

| Format | Size | Speed | Schema | Use |
|---|---|---|---|---|
| JSON | Large | Slow | Optional (JSON Schema) | Public APIs, debugging |
| **Protocol Buffers** | Small | Fast | Required, versioned by field number | gRPC, internal events |
| **Avro** | Small | Fast | Required, with a schema registry | Kafka events, data pipelines |
| MessagePack | Small | Fast | None | Compact JSON replacement |

**For Kafka events, a schema registry with Avro or Protobuf** turns compatibility from a hope into a check enforced at publish time.

## 142.6 Load Balancers, Proxies, and Gateways

### 142.6.1 Layer 4 or Layer 7

**A Layer 4 balancer routes connections; a Layer 7 balancer routes requests.** L4 sees IP addresses and ports and forwards bytes, so it is fast, protocol-agnostic, and blind. L7 terminates the connection, parses HTTP, and can route on path, header, or cookie, retry, rewrite, and terminate TLS (Chapter 30).

| Need | Layer | Why |
|---|---|---|
| Raw TCP or UDP (databases, game servers, MQTT) | **L4** | No HTTP to parse |
| Millions of connections, minimal latency | **L4** | No per-request work |
| Preserve client TLS end to end | **L4** (TLS passthrough) | L7 would have to decrypt |
| Route `/api` and `/static` differently | **L7** | Needs the path |
| Canary by header or cookie | **L7** | Needs request attributes |
| Per-request retries, timeouts, circuit breaking | **L7** | Requests are visible |
| gRPC load balancing | **L7** | One HTTP/2 connection carries many requests; L4 pins them all to one backend |

**The gRPC row catches people.** An L4 balancer distributes connections, and gRPC multiplexes every call over one long-lived connection, so all traffic from one client lands on one server. Use an L7 proxy (Envoy) or client-side balancing.

### 142.6.2 Products

| Product | Layer | Choose it when | Chapter |
|---|---|---|---|
| **AWS NLB / GCP Network LB** | L4 | Managed TCP/UDP at very high connection counts, static IPs | 30 |
| **AWS ALB / GCP HTTP(S) LB** | L7 | Managed HTTP routing in front of services | 30 |
| **NGINX** | L7 (also L4 stream) | Reverse proxy, static files, TLS termination, simple routing | 29 |
| **HAProxy** | L4 and L7 | High-performance balancing with fine-grained health checks | 30 |
| **Envoy** | L7 (and L4) | Dynamic configuration via xDS, gRPC, rich observability, service mesh data plane | 27, 30 |
| **Kubernetes Service / Ingress / Gateway API** | L4 and L7 | Container platforms; the controller is usually NGINX, Envoy, or a cloud LB | 63 |
| **DNS-based / GSLB (Route 53, Cloudflare)** | DNS | Routing users to regions by latency, geography, or health | 31 |
| **Anycast** | Network | One IP announced from many locations; used by CDNs and DNS providers | 31, 32 |

### 142.6.3 Algorithms

| Algorithm | Use when | Chapter |
|---|---|---|
| Round robin | Identical instances, uniform requests | 30 |
| Weighted round robin | Instances of different sizes, canary percentages | 30 |
| **Least connections / least outstanding requests** | Requests vary in duration | 30 |
| **Power of two random choices** | Large fleets; avoids herding onto the one least-loaded node | 30 |
| Consistent hashing | Cache affinity or stateful routing by key | 50 |
| IP hash / sticky sessions | Legacy stateful apps (prefer making them stateless, Chapter 23) | 23, 30 |

### 142.6.4 Gateway, mesh, or plain load balancer

```
LOAD BALANCER   spreads traffic across instances                  Chapter 30
API GATEWAY     the edge for EXTERNAL clients: auth, rate limits,
                API keys, request shaping, versioning            Chapter 28
SERVICE MESH    INTERNAL service-to-service: mTLS, retries,
                traffic shifting, telemetry, via sidecars         Chapter 27
```

| Situation | Choose |
|---|---|
| A handful of services, one team | Load balancer plus a library for retries and breakers (Resilience4j) |
| Public API with keys, quotas, and multiple backends | **API gateway** (Kong, AWS API Gateway, Apigee, Spring Cloud Gateway) |
| Dozens of services in several languages needing uniform mTLS and telemetry | **Service mesh** (Istio, Linkerd, Consul) |

**A service mesh is an operational cost before it is a benefit.** Adopt it when the inconsistency of per-language libraries is costing more than running the mesh would.

## 142.7 Storage: Block, File, and Object

### 142.7.1 The three models

| Model | Interface | Latency | Scale | Sharing | Use for | Examples |
|---|---|---|---|---|---|---|
| **Block** | Raw disk volume, mounted by one host | Sub-millisecond | One volume's size | One writer | Database data files, boot disks | EBS, Persistent Disk, local NVMe |
| **File** | POSIX file system over the network | Low milliseconds | Large | Many hosts | Shared content, legacy apps, ML training data | EFS, Filestore, NFS, CephFS |
| **Object** | HTTP PUT/GET of whole objects by key | Tens of milliseconds to first byte | Effectively unlimited | Any client | Media, backups, logs, data lakes, static sites | S3, GCS, Azure Blob, MinIO |

**Object storage is the default for anything large and immutable.** It is cheap, replicated across zones, and durable to the degree published by providers (S3 is designed for eleven nines of durability). It is not a file system: there is no append, no rename that is atomic across a prefix, and no partial overwrite. **Since December 2020, S3 provides strong read-after-write consistency** for all PUTs and DELETEs, which removed a class of bugs older designs worked around (Chapter 110).

### 142.7.2 The decision tree

```mermaid
flowchart TD
    S["Need to store bytes"] --> Q1{"Is it a database's data files<br/>or a boot disk?"}
    Q1 -->|Yes| B["Block storage"]
    Q1 -->|No| Q2{"Do several hosts need<br/>POSIX semantics:<br/>append, rename, lock?"}
    Q2 -->|Yes| F["Network file storage"]
    Q2 -->|No| O["Object storage"]
    O --> Q3{"How often is it read?"}
    Q3 -->|Often| ST["Standard tier plus a CDN"]
    Q3 -->|Rarely| IA["Infrequent access tier"]
    Q3 -->|Almost never, compliance| AR["Archive tier, hours to restore"]
```

```
  STORE BYTES
     |
  database files or a boot disk?        --> BLOCK (EBS, NVMe)
  many hosts need POSIX semantics?      --> FILE (EFS, NFS)
  otherwise                             --> OBJECT (S3, GCS)
                                              read often  -> standard + CDN
                                              read rarely -> infrequent access
                                              compliance  -> archive (hours to restore)
```

### 142.7.3 Patterns

- **Upload directly to object storage with pre-signed URLs,** so large files never pass through your application servers (Chapters 104, 109).
- **Store metadata in a database and bytes in object storage,** never the reverse (Chapter 110).
- **Lifecycle rules move objects between tiers automatically,** which is where most storage savings come from (Chapter 77).
- **Content-addressed storage (key = hash of content)** gives deduplication for free (Chapter 109).
- **HDFS** remains in on-premises Hadoop estates; new data lakes are built on object storage with table formats such as Apache Iceberg, Delta Lake, or Hudi.

## 142.8 Search

### 142.8.1 Options in order of escalation

| Option | Choose it when | Outgrow it when | Chapter |
|---|---|---|---|
| **SQL `LIKE 'abc%'` with a B-tree index** | Prefix matching on one column | You need substring or relevance | 39 |
| **PostgreSQL full-text (`tsvector`, GIN) and `pg_trgm`** | Search over data already in PostgreSQL, modest scale, transactional freshness | You need relevance tuning, faceting at scale, or the index load hurts the primary | 37, 39 |
| **Elasticsearch / OpenSearch** | Full-text relevance, facets, aggregations, log search, large indexes | Never as the system of record | 120 |
| **Apache Solr** | Same domain as Elasticsearch, existing Solr expertise | | 120 |
| **Meilisearch / Typesense** | Typo-tolerant instant search for a product catalogue, simple operations | Very large indexes or complex aggregations | 120 |
| **Vector search (pgvector, OpenSearch k-NN, Pinecone, Milvus)** | Semantic similarity over embeddings, retrieval for LLM applications | | 129 |
| **Managed search (Algolia, Elastic Cloud, OpenSearch Service)** | You want search without operating a cluster | Cost at high query volume | 120 |

**OpenSearch is the fork of Elasticsearch that AWS created after Elastic changed its licence in 2021.** The two have diverged since, but the architecture and most concepts are shared.

### 142.8.2 The architecture that does not change

```mermaid
flowchart LR
    DB[("Database:<br/>system of record")] -->|"CDC or outbox"| K["Kafka"]
    K --> IX["Indexer"]
    IX --> ES[("Search index")]
    U["User query"] --> API["Search API"]
    API --> ES
    API -->|"hydrate ids"| DB
```

```
  database (truth) --CDC/outbox--> Kafka --> indexer --> search index
                                                              ^
  user query --> search API -----------------------------------
                     |
                     +--> fetch full records by id from the database (optional)
```

**The search index is a derived view, rebuilt from the system of record.** It is eventually consistent by design (Chapter 18), so a write is not searchable for a second or two. If a user must find what they just created, read it from the database on the confirmation page rather than from search.

## 142.9 Observability Tools

### 142.9.1 Signals and the tools for each

**Metrics tell you that something is wrong, traces tell you where, and logs tell you why** (Chapters 64 and 65).

| Signal | Open-source standard | Long-term or scaled | Managed alternatives | Chapter |
|---|---|---|---|---|
| **Instrumentation** | **OpenTelemetry SDKs and Collector** | | Vendor agents | 64 |
| **Metrics** | **Prometheus** (pull-based, PromQL) | Thanos, Cortex, Grafana Mimir, VictoriaMetrics | Datadog, CloudWatch, Grafana Cloud | 64 |
| **Logs** | **Loki** (indexes labels only) or **Elasticsearch/OpenSearch** (indexes content) | Object storage backends | Datadog, Splunk, CloudWatch Logs | 64 |
| **Traces** | **Jaeger**, **Grafana Tempo** | Tempo on object storage | Honeycomb, Datadog APM, AWS X-Ray | 65 |
| **Dashboards** | **Grafana** | | Vendor UIs | 64 |
| **Alerting** | Prometheus Alertmanager | | PagerDuty, Opsgenie for routing | 64 |
| **Profiling** | Pyroscope, async-profiler | | Vendor continuous profilers | 64 |

### 142.9.2 Choosing

```
SMALL TEAM, WANTS ZERO OPERATIONS       one vendor (Datadog, Grafana Cloud, New Relic),
                                        instrumented with OpenTelemetry to avoid lock-in

COST-SENSITIVE AT SCALE                 OpenTelemetry -> Prometheus + Mimir/Thanos,
                                        Loki for logs, Tempo for traces, Grafana

HIGH-CARDINALITY DEBUGGING              an event-based tool (Honeycomb style)
(per-user, per-request questions)       because metrics cannot hold that cardinality
```

**Instrument with OpenTelemetry regardless of backend.** It is the CNCF standard for traces, metrics, and logs, supported by every major vendor, so switching backends becomes a Collector configuration change rather than a code change.

**Cardinality is the cost driver.** A metric labelled by tracking code creates one time series per parcel, which will break Prometheus. Labels belong to bounded sets (status code, endpoint, region); unbounded identifiers belong in traces and logs (Chapter 64).

## 142.10 Coordination, Discovery, Compute, and the Rest

### 142.10.1 Coordination and service discovery

| Need | Choose | Chapter |
|---|---|---|
| Leader election, configuration, distributed locks with fencing | **etcd** or **ZooKeeper** (consensus-backed) | 51, 63 |
| Service discovery in Kubernetes | **Kubernetes Services and DNS** (backed by etcd) | 63 |
| Service discovery across VMs and data centres | **Consul** | 63 |
| Simple lock with a lease, efficiency rather than correctness | **Redis** `SET NX PX` | 51 |
| A lock whose violation corrupts data | **Consensus store plus fencing tokens**, or a database row lock | 51 |

**Kafka no longer needs ZooKeeper:** KRaft mode moved Kafka's metadata into Kafka itself, and Kafka 4.0 removed ZooKeeper support. New clusters should use KRaft.

### 142.10.2 Compute

| Model | Choose it when | Avoid it when |
|---|---|---|
| **Virtual machines** | Stateful or specialised workloads, licensing constraints | You want fast, dense, automated deployment |
| **Containers on Kubernetes** | Many services, need for portability and automation, a platform team exists | One small service and no platform team |
| **Managed containers (ECS, Cloud Run, Fargate)** | Containers without running Kubernetes | You need deep scheduling control |
| **Serverless functions (Lambda, Cloud Functions)** | Spiky, event-driven, short tasks; glue code | Long-running, latency-critical with cold starts, or sustained high load where per-invocation cost exceeds a server |

Chapter 129 studies Meta's serverless platform, which shows the model at extreme scale.

### 142.10.3 Identity and security

| Need | Choose | Chapter |
|---|---|---|
| User login, social login, MFA | **An identity provider** (Auth0, Okta, Cognito, Keycloak) speaking OIDC | 66, 67 |
| Service-to-service authentication | **mTLS** (often via the mesh) or OAuth2 client credentials | 67, 68 |
| Third-party API access | API keys for identification plus OAuth2 for delegated access | 66, 67 |
| Secrets | **A secrets manager** (Vault, AWS Secrets Manager), never environment files in git | 68 |
| Encryption keys | **KMS** with envelope encryption | 68 |

**Never build your own identity provider or cryptography.** These are the two areas where a bespoke solution is almost always worse than the standard one, and the failures are silent until they are breaches.

### 142.10.4 Real-time and media

| Need | Choose | Chapter |
|---|---|---|
| Video on demand delivery | **HLS or DASH** segments on object storage behind a CDN | 108 |
| Live low-latency video calls | **WebRTC** with an SFU (Selective Forwarding Unit) | 127 |
| Collaborative editing | **OT or CRDTs** over WebSockets | 126 |
| Location queries ("drivers near me") | **Geohash or S2 cells** in Redis or a geospatial index (PostGIS) | 117 |
| Leaderboards | **Redis sorted sets** | 35, 125 |

### 142.10.5 Workflows and batch

| Need | Choose | Chapter |
|---|---|---|
| Long-running business workflows with compensation | **A workflow engine** (Temporal, AWS Step Functions, Camunda) | 59 |
| Stream processing with state and windows | **Apache Flink**, Kafka Streams | 53, 56 |
| Large batch transformations | **Apache Spark** on object storage | 77 |
| Scheduled jobs | Kubernetes CronJobs, or a scheduler with leader election so only one instance runs | 51 |

## 142.11 The Tracking Platform's Stack, Justified

Each row states the requirement first, then the choice, then the alternative it beat.

| Component | Requirement | Choice | Rejected | Why |
|---|---|---|---|---|
| Shipments, bookings, warehouses | Transactions, joins, 2,000 writes/s | **PostgreSQL** + read replicas | DynamoDB | Eleven query patterns including joins; volume fits one primary |
| Scan events | 400,000/s, six consumers, replay | **Kafka**, keyed by tracking code | RabbitMQ | Many independent consumers and reprocessing after bugs (Chapter 53) |
| Scan history per parcel | Time-ordered reads by tracking code, huge volume | **Cassandra** | PostgreSQL partitioned tables | Write rate and retention beyond one primary |
| Public tracking cache | 95 percent reads, sub-10 ms p99 | **Redis** cache-aside | Memcached | Also needed for rate limiting and idempotency keys |
| Rate limiting | Fleet-wide counters, atomic | **Redis** Lua scripts | Per-instance limits | Chapter 62 |
| Background jobs (label PDFs, emails) | Per-message retry, DLQ | **SQS** (or RabbitMQ) | Kafka | Task semantics, not event history |
| Label PDFs and proof-of-delivery photos | Large immutable blobs | **S3** + CloudFront | Database BLOBs | Cost, durability, CDN delivery |
| Address and customer search | Fuzzy matching | **PostgreSQL `pg_trgm`**, later OpenSearch | Elasticsearch on day one | Not yet worth a cluster |
| Analytics | Aggregates over billions of scans | **ClickHouse** fed by Kafka | Querying replicas | OLAP workload would crush OLTP replicas |
| Internal calls | Typed, high volume | **gRPC** | REST | Contracts and efficiency inside the fleet |
| Public API | Partners in many languages | **REST** + webhooks | GraphQL | Simple resources; partners expect REST |
| Live tracking page | Server pushes position updates | **SSE** | WebSockets | One-way updates; works through proxies |
| Observability | Three signals, one team | **OpenTelemetry**, Prometheus, Loki, Tempo, Grafana | Single vendor | Cost at scan-event scale |

```mermaid
flowchart LR
    P["Partners and browsers"] --> CDN["CloudFront"]
    CDN --> GW["API gateway<br/>REST, rate limits"]
    GW --> SVC["Spring Boot services<br/>gRPC between them"]
    SVC --> PG[("PostgreSQL<br/>+ replicas")]
    SVC --> RD[("Redis")]
    SVC --> K["Kafka"]
    K --> CS[("Cassandra<br/>scan history")]
    K --> CH[("ClickHouse")]
    K --> NT["Notifications"]
    SVC --> S3[("S3")]
    SVC --> Q["SQS jobs"]
```

```
  partners, browsers
        |
     CloudFront (CDN)  ----------------------------> S3 (labels, photos)
        |
     API gateway (REST, rate limits backed by Redis)
        |
     Spring Boot services  <-- gRPC between services -->
        |         |          |          |
   PostgreSQL   Redis      Kafka       SQS (background jobs)
   (+replicas)  (cache,      |
                limits)      +--> Cassandra (scan history by tracking code)
                             +--> ClickHouse (analytics)
                             +--> notifications, fraud, reconciliation
```

## 142.12 Naming Technologies in an Interview

**Say the property first, then the product.** "I need an ordered, replayable log partitioned by shipment id, so Kafka" scores better than "Kafka", because it shows the reasoning the interviewer is grading and survives the follow-up "why not RabbitMQ?" (Chapter 99).

| Weak | Strong |
|---|---|
| "We'll use MongoDB because it scales." | "Access is always by user id and the document is read whole, so a key-value or document store partitioned by user id fits. DynamoDB, with the user id as the partition key." |
| "Add Redis." | "Reads outnumber writes 50 to 1 and can tolerate 30 seconds of staleness, so cache-aside in Redis with a 30-second TTL." |
| "Use Kafka for everything." | "Scan events have six consumers and we need replay, so Kafka. The label-generation jobs are tasks with retries, so a queue." |
| "Microservices with a service mesh." | "Three services to start. A mesh would cost more than it saves at this size." |
| "Cassandra for consistency." | "Cassandra gives tunable consistency; with QUORUM reads and writes at RF 3 we get read-your-writes per key, but no multi-key transactions." |

**Knowing a product's failure mode is worth more than knowing its features.** Interviewers ask "what happens when the Redis node fails?" and "what is your hot partition story in DynamoDB?" far more often than they ask which features exist.

## 142.13 Anti-patterns in Technology Selection

| Anti-pattern | What it looks like | Instead |
|---|---|---|
| **Resume-driven development** | Choosing a technology because the team wants to learn it | Spend innovation tokens deliberately; prototype off the critical path |
| **Scale cosplay** | Designing for a billion users with a thousand | Design for 10x current load, plan for 100x (Chapter 75) |
| **Polyglot sprawl** | Six databases for six services, each run by nobody | A small paved road of supported technologies |
| **Cache as database** | Redis holding data that exists nowhere else, without persistence planning | Caches hold derived data; the system of record is durable (Chapter 12) |
| **Queue as database** | Querying Kafka topics for business lookups | Materialise a view into a store designed for queries (Chapter 57) |
| **Search as database** | Elasticsearch as the only copy | Index is derived and rebuildable |
| **Distributed by default** | Microservices, Kafka, and a mesh for a two-person team | Modular monolith first (Chapter 25) |
| **Benchmark worship** | Choosing on a vendor benchmark | Benchmark your access pattern with your data |
| **Ignoring the licence** | Building on a product whose licence later prohibits your use | Check licence and governance; note forks (Valkey, OpenSearch) |
| **No exit plan** | Deep coupling to proprietary features without noticing | Know which features lock you in and decide consciously |

## 142.14 Quick Revision Notes

- **Requirements first, product last.** Access pattern, consistency, scale in numbers, latency, durability, operations.
- **Operations eliminates the most candidates.** Who runs it at 3 a.m.?
- **Default stack:** PostgreSQL, Redis, a queue, Kafka when events need replay, REST outside, gRPC inside, object storage, OpenTelemetry.
- **"Fits one primary" covers most systems.** Read replicas multiply reads.
- **Queue distributes work; log distributes events.** Replay or many readers means a log.
- **Order per entity:** partition key in Kafka, message group id in SQS FIFO.
- **Exactly-once effects come from idempotent consumers,** not the broker.
- **Redis unless you have a reason for Memcached.** Valkey is the open-source Redis fork.
- **L4 routes connections, L7 routes requests.** gRPC needs L7 or client-side balancing.
- **Object storage for large immutable bytes,** metadata in a database, pre-signed URLs for uploads.
- **Search index is derived,** fed by CDC or an outbox, never the system of record.
- **Instrument with OpenTelemetry;** keep metric labels bounded.
- **Locks whose violation corrupts data need consensus plus fencing,** not a Redis lock.
- **In interviews: property, then product, then failure mode.**

## 142.15 Further Reading

- *Designing Data-Intensive Applications*, Martin Kleppmann, chapters 2 and 3 on data models and storage engines, the best single source for why each database family exists.
- Dan McKinley, "Choose Boring Technology", for the innovation token framing.
- AWS, Google Cloud, and Azure architecture centres and well-architected frameworks, for managed-service selection guidance.
- The Kafka, RabbitMQ, PostgreSQL, Redis, and Envoy documentation sections on architecture and guarantees.
- "Scaling Memcache at Facebook", NSDI 2013, for look-aside caching at extreme scale.
- "Spanner: Google's Globally-Distributed Database", OSDI 2012, and the DynamoDB paper from USENIX ATC 2022.
- The OpenTelemetry specification and the CNCF landscape for the observability ecosystem.
- Chapters 130, 131, and 132 of this book for the side-by-side comparisons, Chapter 99 for using these choices inside an interview, and the individual chapters cited in every table above.

---

**Next chapter: Chapter 143, Common Interview Mistakes.** Knowing the right technology is half of an interview; the other half is not losing points on the way to it. The next chapter walks through the mistakes candidates make in each phase of a design interview, why each one costs you, and what to do instead.
