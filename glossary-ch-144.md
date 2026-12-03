# Chapter 144: Glossary

This glossary collects the terms the book defines, in alphabetical order, each with a one to three sentence definition and the chapter where it is explained properly. Use it in two ways. **While reading,** when a chapter uses a term without redefining it (the book fixes terminology on first use and does not repeat definitions), look it up here and follow the chapter reference if the short definition is not enough. **While revising,** read a letter at a time and test yourself: cover the definition, say it aloud, then check. A definition here is a reminder, not a substitute: the chapter reference is where the mechanism, the trade-offs, and the failure modes live. Acronyms are listed under their expanded form, with the acronym in brackets, and Section 144.26 maps every acronym back to its entry. Where a term belongs to a specific case study, the reference points to that case study rather than to a fundamentals chapter.

## 144.1 A

**Access pattern.** The specific reads and writes a system performs, such as "get shipment by tracking code" or "list bookings by user, newest first". Access patterns decide the data model, the indexes, and the partition key, and should be listed before choosing a database. (Chapters 38, 98)

**Access token.** A short-lived credential presented with each API request to prove the caller has been granted access. In OAuth2 it is usually a JWT or an opaque string, and it is paired with a longer-lived refresh token. (Chapter 67)

**ACID.** The four guarantees of a database transaction: atomicity (all or nothing), consistency (constraints hold), isolation (concurrent transactions do not see each other's partial work), and durability (committed data survives crashes). (Chapter 16)

**Acknowledgement (ack).** A signal from a consumer to a broker that a message has been processed, allowing the broker to delete it or advance the consumer's position. Acknowledging before processing risks loss; acknowledging after risks duplicates. (Chapters 53, 54)

**Active-active.** A deployment in which two or more sites or regions serve traffic and accept writes at the same time. It improves availability and latency but requires conflict handling for concurrent writes. (Chapters 10, 45)

**Active-passive.** A deployment in which one site serves traffic while a standby waits to take over on failure. Simpler than active-active, at the cost of idle capacity and a failover delay. (Chapters 10, 48)

**ActivityPub.** A W3C standard protocol for federated social networking in which servers exchange activities such as posts and follows, used by Mastodon. (Chapter 114)

**Adapter pattern.** A structural pattern that wraps a class with an incompatible interface so it can be used where a different interface is expected, such as wrapping a third-party carrier API behind the platform's own `CarrierClient` interface. (Chapter 84)

**Adaptive bitrate streaming.** Delivering video as many short segments encoded at several qualities, with the player choosing the quality of each segment based on measured bandwidth. HLS and DASH are the common formats. (Chapter 108)

**Admission control.** Deciding at the entrance whether to accept a request at all, based on current load, so that accepted work completes instead of everything degrading. Under overload it sheds low-priority work first. (Chapters 8, 62)

**Aggregate.** In domain-driven design, a cluster of objects treated as one unit for consistency, with a single root through which all changes pass. A transaction should not span more than one aggregate. (Chapters 26, 58)

**Alert fatigue.** The state in which so many alerts fire, many of them unactionable, that responders start ignoring them. Alert on user-facing symptoms and keep every alert actionable. (Chapter 64)

**Amdahl's law.** The observation that the speedup from parallelism is limited by the fraction of work that must run serially. If 10 percent of a job is serial, no number of machines makes it more than ten times faster. (Chapter 9)

**Anti-entropy.** A background process in which replicas compare their data, usually with Merkle trees, and repair differences. It catches divergence that read repair misses because the data is never read. (Chapter 46)

**Anycast.** Announcing the same IP address from many locations so the network routes each client to the nearest one. CDNs and DNS providers use it to spread load and absorb attacks. (Chapters 31, 32)

**AOF and RDB.** Redis's two persistence modes: RDB writes periodic point-in-time snapshots, and AOF (append-only file) logs every write for finer-grained recovery. (Chapter 35)

**API (Application Programming Interface).** The contract through which one piece of software calls another: the operations, their inputs and outputs, and their error behaviour. In system design it usually means a network API over HTTP or RPC. (Chapters 69, 98)

**API composition.** Assembling a response by calling several services and combining their results, often in a gateway or a backend for frontend. It avoids cross-service joins at the cost of extra calls and partial-failure handling. (Chapter 28)

**API gateway.** The single entry point for external clients, handling routing, authentication, rate limiting, request transformation, and API versioning before requests reach internal services. (Chapter 28)

**API key.** A long random string identifying a calling application, sent with each request. It identifies and meters the caller but is not a user credential and does not by itself delegate access. (Chapter 66)

**Append-only log.** A data structure where records are only ever added at the end and never modified in place. It is the basis of Kafka, write-ahead logs, and event sourcing. (Chapters 53, 58)

**Architecture decision record (ADR).** A short document recording a design decision, its context, the alternatives considered, and its consequences, so the reasoning survives after the people who made it move on. (Chapter 142)

**Asynchronous communication.** A caller sends a message and continues without waiting for the result, usually via a queue or log. It decouples availability and absorbs bursts, at the cost of eventual results and harder debugging. (Chapter 56)

**Asynchronous replication.** The primary acknowledges a write before followers have applied it. Writes are fast, but a primary failure can lose the most recent committed writes. (Chapter 41)

**At-least-once delivery.** A guarantee that every message is delivered, possibly more than once. It is the practical default for messaging and requires idempotent consumers. (Chapters 20, 53)

**At-most-once delivery.** A guarantee that a message is delivered once or not at all, never duplicated. It is achieved by acknowledging before processing and accepts loss. (Chapter 53)

**AT Protocol.** The federated protocol behind Bluesky, in which user data lives in personal data servers, relays aggregate the network into a firehose, and app views build feeds from it. (Chapter 114)

**Attribute-based access control (ABAC).** Authorisation decided by evaluating attributes of the user, the resource, and the context, such as "a warehouse manager may edit shipments in their own warehouse during working hours". More expressive than roles, and harder to audit. (Chapter 66)

**Audit log.** An immutable record of who did what and when, kept for security, compliance, and debugging. Event sourcing provides one as a side effect. (Chapters 58, 66)

**Authentication.** Establishing who the caller is, by password, token, certificate, or another credential. It answers "who are you?" and precedes authorisation. (Chapter 66)

**Authoritative name server.** The DNS server holding the actual records for a domain, as opposed to a resolver that looks them up and caches them. (Chapter 31)

**Authorization.** Deciding whether an authenticated caller may perform a specific action on a specific resource. It answers "what may you do?" (Chapter 66)

**Authorization code flow.** The OAuth2 flow for applications with a user present: the user approves access at the authorisation server, the app receives a code, and exchanges it server-side for tokens. Combined with PKCE it is the recommended flow for web and mobile apps. (Chapter 67)

**Autocomplete.** Suggesting completions as a user types, usually served from a precomputed trie or prefix index of popular queries. Also called typeahead. (Chapter 120)

**Autoscaling.** Automatically adding or removing instances based on a metric such as CPU or request rate. It only works for stateless services and lags behind sudden spikes. (Chapter 21)

**Availability.** The fraction of time a system responds successfully to requests, usually expressed in nines (99.9 percent allows about 8.8 hours of downtime a year). (Chapter 10)

**Availability zone.** An isolated data centre, or group of them, within a cloud region, with independent power and networking. Spreading replicas across zones survives the loss of one. (Chapter 10)

**Avro.** A compact binary serialisation format with a schema, commonly used for Kafka events with a schema registry enforcing compatibility. (Chapter 53)

## 144.2 B

**Backend for frontend (BFF).** A server-side layer dedicated to one client type, such as the mobile app, that aggregates and shapes data for that client. (Chapter 28)

**Backoff.** Waiting between retries, usually with exponentially growing delays, so that retries do not overwhelm a struggling dependency. (Chapter 61)

**Back of the envelope estimation.** Rough, fast calculation of traffic, storage, memory, and bandwidth to decide whether a design is feasible and where it will strain. Precision matters less than getting the order of magnitude right. (Chapters 75 to 79)

**Backpressure.** A mechanism by which a slow consumer signals upstream to slow down, rather than letting queues grow without bound. Bounded queues, rejected requests, and pull-based consumption all provide it. (Chapters 8, 56)

**Backup.** A copy of data kept separately from the live system so it can be restored after corruption, deletion, or disaster. Replication is not a backup, because it replicates mistakes too. (Chapter 12)

**Bandwidth.** The volume of data that can be transferred per unit time, and the estimate of how much a system needs for ingress and egress. Media systems are often bandwidth-bound rather than CPU-bound. (Chapter 79)

**BASE.** Basically available, soft state, eventually consistent: the design philosophy of systems that favour availability over immediate consistency. (Chapter 17)

**Base62 encoding.** Representing a number using the 62 characters a to z, A to Z, and 0 to 9, which makes short, URL-safe identifiers. Seven characters give about 3.5 trillion combinations. (Chapter 102)

**Batching.** Grouping many small operations into one larger one to amortise fixed per-operation costs such as network round trips and disk syncs. It raises throughput at some cost to latency. (Chapter 8)

**Bearer token.** A token that grants access to whoever presents it, with no further proof of identity. It must be protected in transit with TLS and kept short-lived. (Chapter 67)

**Behavioural patterns.** Design patterns concerned with how objects interact and distribute responsibility, such as Observer and Strategy. (Chapter 83)

**Big ball of mud.** A system with no discernible structure, where everything depends on everything. The usual end state of a monolith without module boundaries. (Chapter 25)

**Binary log (binlog).** MySQL's log of changes, used for replication and change data capture. (Chapter 41)

**Binding.** In RabbitMQ, a rule linking an exchange to a queue, optionally with a pattern the routing key must match. (Chapter 54)

**Blob.** A binary large object such as an image, video, or PDF. Blobs belong in object storage, with metadata in a database. (Chapters 110, 142)

**Block storage.** Storage presented as a raw disk volume attached to one machine, such as a cloud SSD volume. Used for database data files and boot disks. (Chapter 110)

**Bloom filter.** A compact probabilistic structure that answers "definitely not present" or "possibly present". It is used to avoid expensive lookups for keys that do not exist, at the cost of a tunable false-positive rate. (Chapter 49)

**Blue-green deployment.** Running two production environments, switching traffic from the old (blue) to the new (green) at once, and switching back if problems appear. (Chapter 100)

**Bottleneck.** The component whose capacity limits the throughput of the whole system. Scaling anything else does not help until it is relieved. (Chapters 8, 9)

**Bounded context.** A part of a domain within which a model and its terms have one consistent meaning. Service boundaries usually follow bounded contexts. (Chapter 26)

**Bounded staleness.** A consistency guarantee that reads lag writes by at most a stated time or number of versions. (Chapter 18)

**Broker.** The server in a messaging system that receives, stores, and delivers messages, such as a Kafka or RabbitMQ node. (Chapters 53, 54)

**B-tree.** The balanced tree structure behind most relational database indexes, keeping keys sorted so that point lookups and range scans take a logarithmic number of page reads. (Chapter 39)

**Buffer pool.** The database's in-memory cache of data pages. A query that finds its pages there avoids disk I/O, which is why working set versus RAM matters so much. (Chapters 40, 78)

**Builder pattern.** A creational pattern that constructs a complex object step by step, avoiding constructors with many parameters. (Chapter 82)

**Bulkhead.** Isolating resources, such as separate thread pools or connection pools per dependency, so that one failing dependency cannot exhaust resources needed by others. (Chapter 60)

**Burn rate.** How fast a service is consuming its error budget relative to the rate that would exactly exhaust it by the end of the period. Alerting on burn rate catches both fast and slow budget loss. (Chapters 10, 64)

**Burst capacity.** In a token bucket, the maximum number of tokens the bucket can hold, which is the largest burst a client may send after being idle. (Chapter 62)

**Byzantine fault.** A failure in which a component behaves arbitrarily or maliciously, sending wrong or conflicting information. Most data-centre systems assume crash faults, not Byzantine ones. (Chapter 13)

## 144.3 C

**Cache.** A faster, smaller store holding copies of data from a slower one so repeated reads avoid the slow path. Its benefit is set by the hit ratio. (Chapter 33)

**Cache-aside.** The application checks the cache, and on a miss reads the database and populates the cache. The most common caching pattern, also called lazy loading. (Chapter 33)

**Cache hit ratio.** The fraction of reads served from the cache. Because misses go to the database, going from 90 to 95 percent halves database read load. (Chapter 33)

**Cache invalidation.** Removing or updating cached data when the source changes, so readers do not see stale values. Famously one of the hard problems in computing. (Chapter 34)

**Cache key.** The identifier under which a value is cached. A badly chosen key causes low hit ratios or, worse, one user's data served to another. (Chapters 32, 33)

**Cache stampede.** Many concurrent requests missing the same expired key and all recomputing it at once, overwhelming the database. Also called a thundering herd or dog-piling. (Chapters 33, 34)

**Cache warming.** Pre-loading a cache before it receives traffic, so that a deploy or new node does not send a burst of misses to the database. (Chapter 33)

**Canary release.** Sending a small percentage of traffic to a new version, watching its metrics, and widening the rollout only if it is healthy. (Chapters 27, 100)

**Capacity planning.** Estimating future resource needs from expected traffic and growth, and provisioning ahead of them with headroom. (Chapter 75)

**CAP theorem.** During a network partition, a distributed system must choose between consistency (every read sees the latest write) and availability (every request gets a non-error response). (Chapter 14)

**Cardinality.** The number of distinct values. For metrics, high-cardinality labels such as user id create one time series per value and can overwhelm a metrics store; for indexes, high cardinality columns make selective indexes. (Chapters 39, 64)

**Cascading failure.** A failure that spreads because the reaction to it, such as retries, failover load, or exhausted threads, overloads the next component. (Chapters 13, 60)

**Cassandra.** An open-source wide-column database with leaderless replication, LSM-tree storage, and tunable consistency, designed for high write throughput across data centres. (Chapters 38, 46)

**Causal consistency.** A guarantee that operations which are causally related are seen in the same order by everyone, while unrelated operations may be seen in different orders. A reply is never seen before the message it replies to. (Chapter 18)

**Certificate authority (CA).** A trusted entity that signs certificates binding a public key to a domain or identity, letting clients verify they are talking to the real server. (Chapter 68)

**Change data capture (CDC).** Streaming row-level changes from a database's log to other systems, such as search indexes or caches, without dual writes from the application. Debezium is a common implementation. (Chapters 56, 57)

**Chaos engineering.** Deliberately injecting failures in production or production-like environments to verify that the system tolerates them as designed. (Chapter 13)

**Choreography.** A saga style in which services react to each other's events without a central coordinator. Loosely coupled, but the overall flow is hard to see. (Chapter 59)

**Chunked upload.** Splitting a large file into parts uploaded separately, so a failure only retries one part and parts can upload in parallel. Resumable uploads build on it. (Chapters 106, 109)

**Circuit breaker.** A wrapper around calls to a dependency that stops calling it after repeated failures, failing fast instead, and periodically lets a trial request through to test recovery. (Chapter 60)

**Claim check pattern.** Storing a large payload in object storage and sending only a reference to it through a message broker. (Chapter 53)

**Clarifying requirements.** The first phase of a design interview, in which the candidate establishes scope, scale, and the non-functional targets before designing. (Chapter 97)

**Class diagram.** A UML diagram showing classes, their attributes and methods, and relationships such as inheritance, composition, and association. (Chapter 86)

**Client.** Anything that sends a request to a system: a browser, a mobile app, another service, or a partner's integration. (Chapter 1)

**Client credentials flow.** The OAuth2 flow for service-to-service calls with no user present: the service authenticates with its own credentials and receives an access token. (Chapter 67)

**Client-side discovery.** The calling service queries a service registry itself and chooses an instance, rather than going through a load balancer. (Chapter 63)

**Client-side prediction.** In multiplayer games, the client applies the player's input immediately and later reconciles with the authoritative server state, hiding network latency. (Chapter 125)

**Clock skew.** Differences between the clocks of different machines. It makes wall-clock timestamps unreliable for ordering events across machines. (Chapters 19, 45)

**Clustered index.** An index whose leaf pages contain the table rows themselves, so the table is physically ordered by the index key. InnoDB tables are clustered on the primary key. (Chapter 39)

**CockroachDB.** A distributed SQL database that partitions data into ranges replicated with Raft and offers serializable transactions with a PostgreSQL-compatible interface. (Chapters 19, 142)

**Cold start.** The delay when a serverless function or new instance handles its first request and must initialise its runtime and code. (Chapter 129)

**Collaborative filtering.** Recommending items based on the behaviour of similar users, such as "listeners who played this also played". (Chapter 115)

**Columnar storage.** Storing each column's values together rather than each row's, which makes scanning and aggregating a few columns over many rows fast. Used by analytical databases. (Chapters 38, 142)

**Command (CQRS).** A request to change state, handled by the write model, as distinct from a query, which reads state from the read model. (Chapter 57)

**Compaction.** In LSM-tree stores, merging sorted files to discard overwritten and deleted data. In Kafka, log compaction retains only the latest record per key. (Chapters 38, 53)

**Compensating transaction.** An action that semantically undoes an earlier committed step of a saga, such as refunding a payment, when a later step fails. (Chapter 59)

**Composite index.** An index on several columns. Column order matters: an index on (user_id, created_at) serves "by user, newest first" but not "by date across all users". (Chapter 39)

**Concurrency limit.** A cap on the number of requests in flight at once, which protects threads and connections more directly than a rate limit does. (Chapter 62)

**Conflict-free replicated data type (CRDT).** A data structure designed so that concurrent updates on different replicas always merge to the same result, without coordination. Used in collaborative editing and multi-leader systems. (Chapters 45, 126)

**Conflict resolution.** Deciding the final value when two replicas accept different writes to the same data concurrently, by last-write-wins, merge functions, CRDTs, or asking the application. (Chapter 45)

**Connection draining.** Letting in-flight requests finish on an instance being removed from a load balancer, while sending no new ones to it. (Chapter 30)

**Connection pool.** A set of reusable open connections to a database or service, avoiding the cost of opening one per request and bounding concurrency against the database. (Chapters 8, 40)

**Consensus.** Getting a group of nodes to agree on a value, such as who the leader is, despite failures. Raft and Paxos are the standard algorithms. (Chapters 19, 48)

**Consistency (in ACID).** The guarantee that a transaction moves the database from one valid state to another, respecting constraints. Different from consistency in CAP, which is about reads seeing the latest write. (Chapter 16)

**Consistent hashing.** Placing keys and nodes on a hash ring so that adding or removing a node moves only about 1/N of the keys, instead of nearly all of them as with modulo hashing. (Chapter 50)

**Consul.** A service discovery and configuration tool with health checking and a consensus-backed key-value store, also usable as a service mesh control plane. (Chapter 63)

**Consumer group.** In Kafka, a set of consumers sharing the work of reading a topic, with each partition assigned to exactly one member. Different groups read the same topic independently. (Chapter 53)

**Consumer lag.** How far a consumer is behind the end of the log, in messages or time. The key health metric for any stream consumer. (Chapter 53)

**Content-addressed storage.** Storing data under a key derived from a hash of its content, so identical content is stored once and integrity is self-verifying. (Chapter 109)

**Content delivery network (CDN).** A geographically distributed set of edge servers that cache content close to users, cutting latency and origin load. (Chapter 32)

**Contention.** Many operations competing for the same resource, such as the same row or lock, so they serialise and throughput collapses. The core problem of ticket booking for popular events. (Chapters 16, 124)

**Continuous batching.** In LLM inference, adding new requests to a running batch as others finish, rather than waiting for a whole batch to complete, which keeps GPUs busy. (Chapter 129)

**Control plane.** The part of a system that manages configuration and decisions, such as a service mesh's controller, as opposed to the data plane that carries requests. (Chapter 27)

**Conway's law.** Organisations design systems that mirror their communication structure. Service boundaries tend to follow team boundaries, intended or not. (Chapter 26)

**Coordinator.** The node that drives a distributed transaction, asking participants to prepare and then telling them to commit or abort. (Chapter 52)

**Correlation ID.** An identifier attached to a request at the edge and propagated through every service and log line, so that everything belonging to one request can be found together. (Chapter 65)

**Covering index.** An index that contains every column a query needs, letting the database answer from the index alone without reading the table. (Chapter 39)

**CQRS (Command Query Responsibility Segregation).** Separating the model that handles writes from one or more models optimised for reads, kept in sync by events. (Chapter 57)

**Crawler.** A program that fetches web pages, extracts links, and schedules further fetches, feeding a search engine's index. Politeness, deduplication, and prioritisation are its hard problems. (Chapter 120)

**Creational patterns.** Design patterns concerned with object creation, such as Singleton, Factory, and Builder. (Chapter 82)

**Cursor pagination.** Paging through results by passing a pointer to the last item seen, rather than an offset. Stable under concurrent inserts and constant cost per page. (Chapters 40, 69)

## 144.4 D

**Daily active users (DAU).** The number of distinct users active in a day, the usual starting point for traffic estimates. (Chapter 75)

**DASH (Dynamic Adaptive Streaming over HTTP).** An open standard for adaptive bitrate streaming, in which video is served as segments described by a manifest. (Chapter 108)

**Database per service.** The microservices rule that each service owns its data and others access it only through the service's API, never by sharing tables. (Chapter 26)

**Data lake.** A store of raw data in many formats, usually on object storage, queried later by analytics engines. (Chapter 77)

**DataLoader.** A batching and caching utility for GraphQL resolvers that collects many individual lookups in one tick and issues them as one batched query, solving the N+1 problem. (Chapter 71)

**Data plane.** The part of a system that handles actual requests and data, such as the sidecar proxies in a service mesh. (Chapter 27)

**Data warehouse.** A database optimised for analytical queries over integrated historical data, usually columnar. (Chapters 37, 142)

**Dead letter queue (DLQ).** A queue where messages go after repeated processing failures, so they stop blocking the main queue and can be inspected. (Chapter 54)

**Deadline propagation.** Passing the remaining time budget of a request to downstream calls, so that work is abandoned once the original caller has given up. Built into gRPC. (Chapter 70)

**Deadlock.** Two or more transactions each waiting for a lock the other holds, so none can proceed. Databases detect them and abort one. (Chapter 16)

**Decorator pattern.** A structural pattern that wraps an object to add behaviour, such as caching or logging, without changing its class. (Chapter 84)

**Deduplication.** Detecting and discarding repeated copies of the same message or request, usually by a unique id. (Chapters 20, 53)

**Deep dive.** The interview phase in which the candidate explores the hardest parts of a design in detail, showing understanding of mechanisms and failure modes. (Chapter 99)

**Delivery receipt.** An acknowledgement in a messaging system that a message has reached the recipient's device, and separately that it has been read. (Chapter 103)

**Delta sync.** Transferring only the changed parts of a file, such as changed blocks, rather than the whole file. Essential for file synchronisation services. (Chapter 109)

**Denormalisation.** Deliberately storing redundant copies of data to avoid joins on the read path, at the cost of keeping copies consistent. (Chapters 37, 40)

**Dependency injection.** Supplying an object's dependencies from outside, typically by a container such as Spring, rather than the object constructing them. It enables testing and swapping implementations. (Chapter 85)

**Dependency inversion principle.** High-level modules should depend on abstractions, not on low-level details; the D in SOLID. (Chapter 81)

**Directory-based sharding.** Using a lookup table that maps each key or key range to its shard, giving flexibility at the cost of a lookup service that must itself be available. (Chapter 42)

**Dirty read.** Reading data written by a transaction that has not yet committed, and may roll back. Prevented by the read committed isolation level and above. (Chapter 16)

**Disaster recovery.** The plans and mechanisms for restoring service after the loss of a whole site or region, measured by RPO and RTO. (Chapters 12, 48)

**Dispatch.** Matching ride requests to nearby available drivers, balancing pickup time, fairness, and global efficiency. (Chapter 117)

**Distributed lock.** A lock held across machines, used to ensure only one process performs some action at a time. Safe use requires leases and fencing tokens. (Chapter 51)

**Distributed monolith.** Services that are deployed separately but so tightly coupled they must change and deploy together, combining the costs of both architectures. (Chapter 26)

**Distributed tracing.** Recording the path of a request through every service it touches as a tree of timed spans, so latency and errors can be attributed to the right component. (Chapter 65)

**Distributed transaction.** A transaction spanning several databases or services, requiring a protocol such as two-phase commit or a saga to keep them consistent. (Chapter 52)

**DNS (Domain Name System).** The hierarchical, cached system that translates names such as api.example.com into IP addresses. Also used for coarse load balancing and failover. (Chapter 31)

**DNS record types.** A records map a name to an IPv4 address, AAAA to IPv6, CNAME to another name, MX to mail servers, and SRV to a service's host and port. (Chapters 31, 63)

**Document store.** A database storing self-contained documents, usually JSON-like, retrieved by key and secondary indexes. Suits aggregates read and written as a whole. (Chapter 38)

**Domain-driven design (DDD).** An approach to software design that models the business domain explicitly, using bounded contexts, aggregates, and a shared language with domain experts. (Chapter 26)

**Domain event.** A record of something meaningful that happened in the business domain, named in the past tense, such as `ShipmentDelivered`. (Chapter 56)

**Double-entry ledger.** An accounting model in which every movement of money is recorded as equal debit and credit entries, so the books always balance and errors are detectable. The foundation of payment systems. (Chapter 121)

**Downsampling.** Reducing the resolution of old time-series data, such as keeping one-minute averages after a week, to control storage cost. (Chapter 64)

**Dual write problem.** Writing to a database and publishing to a broker as two separate operations, so that a crash between them leaves the two inconsistent. Solved by the outbox pattern or CDC. (Chapters 52, 56)

**Durability.** The guarantee that once data is acknowledged as written, it survives crashes and hardware failures. (Chapter 12)

**DynamoDB.** Amazon's fully managed key-value and document database, partitioned by key with predictable single-digit millisecond latency. (Chapters 38, 142)

## 144.5 E

**Edge location.** A CDN or cloud point of presence close to users, where content is cached and connections are terminated. Also called a point of presence (PoP). (Chapter 32)

**Egress.** Data leaving a system or cloud provider, which is usually billed and is often the dominant bandwidth cost for media systems. (Chapter 79)

**Elasticity.** The ability to add and remove capacity quickly in response to demand, so that cost follows load. (Chapter 21)

**Elasticsearch.** A distributed search and analytics engine built on Apache Lucene's inverted indexes. OpenSearch is its open-source fork. (Chapters 120, 142)

**Embedding.** A vector of numbers representing the meaning of a piece of text, an image, or another item, such that similar items have nearby vectors. The basis of semantic search and retrieval for LLM applications. (Chapter 129)

**Encapsulation.** Hiding an object's internal state behind methods, so that its invariants can only be changed in controlled ways. (Chapter 80)

**Encryption at rest.** Encrypting stored data, on disks, in databases, and in backups, so that stolen media is unreadable. (Chapter 68)

**Encryption in transit.** Encrypting data as it travels over the network, normally with TLS. (Chapter 68)

**End-to-end encryption.** Encryption in which only the communicating users hold the keys, so the service operator cannot read the content. WhatsApp uses the Signal protocol for this. (Chapter 103)

**Envelope encryption.** Encrypting data with a data key and then encrypting the data key with a master key held in a key management service, so the master key never leaves the KMS. (Chapter 68)

**Envoy.** A high-performance L7 proxy with dynamic configuration, used as an edge proxy and as the sidecar in many service meshes. (Chapters 27, 30)

**Epoch.** A monotonically increasing number identifying a leadership term, used so that nodes can reject instructions from a deposed leader. Also called a term or generation. (Chapters 48, 51)

**Erasure coding.** Splitting data into fragments with added parity fragments so that the original can be rebuilt from any sufficient subset. It achieves durability with less storage overhead than full replication. (Chapter 110)

**Error budget.** The amount of unreliability an SLO permits, such as 0.1 percent of requests in a month for 99.9 percent. When it is spent, reliability work takes priority over features. (Chapters 10, 11)

**ETag.** An HTTP response header identifying a version of a resource. Clients send it back with `If-None-Match` to get a cheap 304 Not Modified, or with `If-Match` for optimistic concurrency. (Chapters 34, 69)

**etcd.** A consistent, Raft-based key-value store used for configuration, service discovery, and leader election, and as the backing store of Kubernetes. (Chapters 51, 63)

**Event.** A record that something happened, published so that other parts of the system can react. Events are facts about the past and are not rejected by their consumers. (Chapter 56)

**Event-carried state transfer.** Events that include the data consumers need, so consumers do not have to call back to the producer. Contrasted with event notification, which carries only an identifier. (Chapter 56)

**Event-driven architecture.** A style in which components communicate by producing and consuming events rather than by direct calls, decoupling producers from consumers. (Chapter 56)

**Event sourcing.** Storing every change to an entity as an immutable event and deriving current state by replaying them, rather than storing only the latest state. (Chapter 58)

**Event store.** The append-only database of events in an event-sourced system, read by entity to rebuild state and by subscribers to build projections. (Chapter 58)

**Eventual consistency.** A guarantee that if writes stop, all replicas eventually converge to the same value. It says nothing about how long that takes or what readers see meanwhile. (Chapter 18)

**Event versioning.** Handling changes to an event's schema over time, by upcasting old events when read or by keeping consumers tolerant of several versions. (Chapter 58)

**Eviction policy.** The rule a cache uses to decide what to remove when full, such as least recently used (LRU) or least frequently used (LFU). (Chapter 33)

**Exactly-once semantics.** The effect of each message being applied exactly once. In practice it comes from at-least-once delivery plus idempotent processing, or from transactional read-process-write within one system such as Kafka. (Chapters 20, 53)

**Exchange.** In RabbitMQ, the component that receives messages from producers and routes them to queues according to bindings. Types include direct, topic, fanout, and headers. (Chapter 54)

**EXPLAIN.** The SQL command that shows the plan the database will use for a query, including which indexes it uses and its estimated cost. `EXPLAIN ANALYZE` also runs the query and shows actual timings. (Chapter 40)

**Exponential backoff.** Doubling (or otherwise multiplying) the wait between successive retries, usually capped and combined with jitter. (Chapter 61)

**External consistency.** Spanner's guarantee that if one transaction commits before another starts, the first has an earlier timestamp, everywhere. Equivalent to strict serializability. (Chapter 19)

## 144.6 F

**Facade pattern.** A structural pattern providing one simple interface over a complex subsystem, such as a `BookingFacade` coordinating availability, pricing, and payment. (Chapter 84)

**Factory pattern.** A creational pattern that centralises object creation behind a method or class, so callers do not depend on concrete classes. (Chapter 82)

**Fail closed.** Rejecting requests when a protective component, such as a rate limiter or authorisation service, is unavailable. Safe for security, risky for availability. (Chapter 62)

**Fail open.** Allowing requests when a protective component is unavailable, so its outage does not become a total outage. Usually right for rate limiters, wrong for authorisation. (Chapter 62)

**Failover.** Switching traffic or leadership from a failed component to a standby. Detecting failure correctly and avoiding two leaders are the hard parts. (Chapter 48)

**Failure detector.** The mechanism, usually heartbeats with timeouts, by which a system decides a node has failed. It cannot distinguish a dead node from a slow one. (Chapter 48)

**Fallback.** An alternative response used when a dependency fails, such as cached data, a default value, or a degraded feature. (Chapter 60)

**False positive (Bloom filter).** A Bloom filter reporting that an absent key might be present. The rate is tunable by size and number of hash functions; false negatives cannot occur. (Chapter 49)

**Fan-out.** One request or event causing many downstream requests or deliveries, such as one post delivered to a million followers' timelines. (Chapters 1, 105)

**Fan-out on read.** Building a user's feed at read time by fetching recent posts from everyone they follow. Cheap writes, expensive reads. Also called pull. (Chapter 105)

**Fan-out on write.** Pushing each new post into every follower's precomputed timeline at write time. Cheap reads, expensive writes for accounts with many followers. Also called push. (Chapter 105)

**Fault.** One component deviating from its specification, such as a disk failing or a process crashing. A fault becomes a failure when the system as a whole stops providing its service. (Chapter 13)

**Fault tolerance.** The ability of a system to keep providing its service despite faults in components, through redundancy, isolation, and recovery. (Chapter 13)

**Feature flag.** A runtime switch that turns code paths on or off without deploying, used to separate deployment from release. (Chapter 100)

**Federation.** Several independently operated servers that interoperate through a shared protocol, as in email, ActivityPub, and the AT Protocol. In GraphQL, federation composes one schema from several services' subgraphs. (Chapters 71, 114)

**Fencing token.** A number that increases with each lock grant, checked by the protected resource so that a client whose lock has expired cannot overwrite the work of the new holder. (Chapter 51)

**Find My network.** Apple's crowd-sourced location network in which nearby Apple devices detect a lost item's Bluetooth beacon and upload its encrypted location, readable only by the owner. (Chapter 128)

**Firehose.** A stream of every event in a network, such as every post on Bluesky, which downstream services consume to build their views. (Chapter 114)

**Fixed window.** A rate limiting algorithm counting requests per fixed time interval. Simple, but it allows twice the limit across a window boundary. (Chapter 62)

**Follower.** A replica that receives changes from a leader and applies them, typically serving reads. Also called a secondary or replica. (Chapter 44)

**Foreign key.** A column referencing the primary key of another table, enforced by the database to keep relationships valid. (Chapter 37)

**Forward proxy.** A proxy acting on behalf of clients, forwarding their requests to the internet, as opposed to a reverse proxy acting on behalf of servers. (Chapter 29)

**Four golden signals.** Google SRE's core service metrics: latency, traffic, errors, and saturation. (Chapter 64)

**Full table scan.** Reading every row of a table to answer a query, usually because no suitable index exists. Fine for small tables, disastrous for large ones. (Chapters 39, 40)

**Full-text search.** Searching natural-language text by words and relevance, using an inverted index with tokenisation and stemming, rather than exact matching. (Chapter 120)

**Functional requirement.** A statement of what the system must do, such as "a customer can look up a shipment by tracking code". (Chapter 5)

## 144.7 G

**Garbage collection pause.** A period during which a managed runtime such as the JVM stops or slows application threads to reclaim memory, adding latency spikes. (Chapter 78)

**GeoDNS.** DNS that returns different answers depending on the client's location, routing users to a nearby region. (Chapter 31)

**Geohash.** An encoding of latitude and longitude into a string in which shared prefixes mean nearby locations, enabling proximity search with ordinary indexes. (Chapter 117)

**Geo-replication.** Replicating data across geographic regions for latency and disaster recovery. (Chapters 41, 45)

**Global secondary index.** An index partitioned independently of the base table, so queries on it hit one partition, but updating it is asynchronous and eventually consistent. Contrasted with a local secondary index, partitioned with the base data. (Chapters 38, 43)

**Global server load balancing (GSLB).** Distributing traffic across data centres or regions, usually by DNS with health checks. (Chapter 31)

**Gossip protocol.** Nodes periodically exchange state with random peers, so information spreads through the cluster without a central coordinator. Used for membership and failure detection. (Chapter 46)

**Graceful degradation.** Continuing to provide reduced service when parts of the system fail, such as showing a page without recommendations, rather than failing entirely. (Chapter 13)

**Graph database.** A database storing nodes and edges with direct references between them, making multi-hop traversals efficient. (Chapter 38)

**GraphQL.** A query language and runtime for APIs in which the client specifies exactly the fields it wants from a typed schema, and one request can fetch related data. (Chapter 71)

**gRPC.** A remote procedure call framework using HTTP/2 and Protocol Buffers, with generated client and server code, streaming, and deadlines. (Chapter 70)

## 144.8 H

**Half-open state.** The circuit breaker state in which a limited number of trial requests are allowed through to test whether a dependency has recovered. (Chapter 60)

**Handshake (TLS).** The exchange at the start of a TLS connection in which the client and server agree on parameters, the server proves its identity with a certificate, and both derive session keys. TLS 1.3 completes it in one round trip. (Chapter 68)

**Hash index.** An index using a hash table, supporting fast equality lookups but not range queries or sorting. (Chapter 39)

**Hash partitioning.** Assigning records to partitions by a hash of the key, which spreads load evenly but destroys key ordering, so range queries must touch every partition. (Chapter 43)

**Hash ring.** The circular hash space of consistent hashing, on which keys are assigned to the next node clockwise. (Chapter 50)

**Hash slot.** One of the 16,384 slots into which Redis Cluster divides the key space; each key maps to a slot and each slot to a node. (Chapter 35)

**HATEOAS.** Hypermedia as the engine of application state: REST responses include links to the actions available next, so clients navigate rather than construct URLs. (Chapter 69)

**Head-of-line blocking.** One slow or lost item at the front of a queue holding up everything behind it. HTTP/2 removed it at the HTTP layer; HTTP/3 removed it at the transport layer. (Chapter 72)

**Headroom.** Spare capacity kept above expected peak load, to absorb spikes, failures, and estimation error. (Chapter 75)

**Health check.** A periodic probe a load balancer or orchestrator uses to decide whether an instance should receive traffic. Liveness checks ask "is it running?"; readiness checks ask "can it serve?" (Chapters 30, 63)

**Heartbeat.** A periodic message a node sends to show it is alive. Missing several heartbeats triggers failure handling. (Chapters 48, 63)

**Hedged request.** Sending a duplicate request to a second replica if the first has not responded within a short delay, and using whichever answers first, to cut tail latency. (Chapter 7)

**High level design (HLD).** The architecture of a system: its major components, how they communicate, where data lives, and how it scales and fails. (Chapter 2)

**Hinted handoff.** In leaderless databases, a node temporarily stores writes intended for an unavailable replica and forwards them when it returns. (Chapter 46)

**Histogram.** A metric type recording the distribution of values, such as request latency, in buckets, from which percentiles can be estimated. (Chapter 64)

**HLS (HTTP Live Streaming).** Apple's adaptive bitrate streaming protocol, serving video as segments listed in playlist files. (Chapter 108)

**Horizontal partitioning.** Splitting a table's rows across partitions, by range, hash, or list. Sharding is horizontal partitioning across machines. (Chapter 43)

**Horizontal scaling.** Adding more machines to share the load, also called scaling out. It requires stateless services or partitioned state. (Chapter 21)

**Hot key.** A single key receiving a disproportionate share of traffic, which overloads the one partition or cache node that owns it. (Chapters 33, 42)

**Hot partition.** A partition receiving far more load than others, usually because of a hot key or a poor partition key such as a timestamp. (Chapters 42, 43)

**Hot ranking.** Ordering posts by a score that combines votes with age, so new popular content rises and old content decays. (Chapter 113)

**Hot standby.** A replica kept fully up to date and ready to take over immediately, often serving reads meanwhile. (Chapter 48)

**HPACK and QPACK.** Header compression schemes for HTTP/2 and HTTP/3 respectively, which avoid resending repeated headers. (Chapter 72)

**HTTP/2.** The version of HTTP that multiplexes many concurrent streams over one TCP connection with binary framing and header compression. (Chapter 72)

**HTTP/3.** The version of HTTP running over QUIC on UDP, which removes TCP-level head-of-line blocking and speeds up connection setup. (Chapter 72)

**HTTP (Hypertext Transfer Protocol).** The request-response protocol of the web, carrying a method, path, headers, and body. (Chapter 72)

**HTTPS.** HTTP carried over TLS, giving confidentiality, integrity, and server authentication. (Chapter 68)

**HTTP Strict Transport Security (HSTS).** A response header instructing browsers to use only HTTPS for a domain, preventing downgrade attacks. (Chapter 68)

**HyperLogLog.** A probabilistic structure estimating the number of distinct items using a small fixed amount of memory, with a small error. Redis provides it natively. (Chapter 35)

## 144.9 I

**Idempotency.** The property that performing an operation several times has the same effect as performing it once. It makes retries safe. (Chapter 20)

**Idempotency key.** A unique value the client sends with a request so the server can recognise a retry and return the original result instead of repeating the side effect. (Chapter 20)

**Idempotent producer.** A Kafka producer setting that attaches sequence numbers so the broker discards duplicate sends caused by retries. (Chapter 53)

**Index.** A data structure that lets a database find rows matching a condition without scanning the whole table, at the cost of extra storage and slower writes. (Chapter 39)

**Index-only scan.** A query answered entirely from an index without visiting the table. See covering index. (Chapter 39)

**Inheritance.** A class acquiring the fields and methods of a parent class. Useful for true "is a" relationships, and often overused where composition would be better. (Chapter 80)

**In-memory database.** A database keeping its working data in RAM for very low latency, such as Redis, with optional persistence to disk. (Chapter 35)

**Instance.** One running copy of a service, such as one container or one virtual machine. (Chapter 1)

**In-sync replicas (ISR).** In Kafka, the set of replicas fully caught up with the partition leader. With `acks=all`, a write is acknowledged only when all in-sync replicas have it. (Chapter 53)

**Interface.** A contract listing operations without implementing them, so callers depend on behaviour rather than on a concrete class. (Chapter 80)

**Interface segregation principle.** Clients should not be forced to depend on methods they do not use, so large interfaces should be split; the I in SOLID. (Chapter 81)

**Inverted index.** A map from each term to the list of documents containing it, the core structure of full-text search. (Chapter 120)

**IOPS.** Input/output operations per second, the measure of how many random reads and writes a storage device can perform. (Chapter 77)

**Isolation level.** How much concurrent transactions can see of each other, from read uncommitted through read committed and repeatable read to serializable. Higher levels prevent more anomalies and cost more. (Chapter 16)

## 144.10 J

**Jitter.** Randomness added to retry delays, TTLs, or scheduled jobs so that many clients do not act at exactly the same moment. In video calls, jitter also means variation in packet arrival times, smoothed by a jitter buffer. (Chapters 61, 127)

**Join.** Combining rows from two tables on a related column. Cheap within one database, expensive or impossible across shards and services. (Chapter 37)

**JSON (JavaScript Object Notation).** A human-readable text format for structured data, the default payload format for REST APIs. (Chapter 69)

**JSON Web Key Set (JWKS).** A published set of public keys that services use to verify JWT signatures, allowing key rotation without redeploying verifiers. (Chapter 67)

**JWT (JSON Web Token).** A compact, signed token carrying claims such as user id, scopes, and expiry, which a service can verify without calling the issuer. Signed, not encrypted, by default. (Chapter 67)

## 144.11 K

**Kafka.** A distributed, partitioned, replicated append-only log used for high-throughput event streaming, where consumers read at their own offsets and messages are retained for replay. (Chapter 53)

**Keepalive.** Reusing a TCP or HTTP connection for many requests instead of opening a new one each time, avoiding repeated handshakes. (Chapter 72)

**Key generation service.** A service that pre-generates unique short keys and hands them out in batches, avoiding collisions and coordination on the write path of a URL shortener. (Chapter 102)

**Key management service (KMS).** A managed service that stores master keys, performs cryptographic operations with them, and controls and audits their use. (Chapter 68)

**Key-value store.** A database storing values under unique keys, supporting get, put, and delete by key with predictable performance at scale. (Chapter 38)

**KRaft.** Kafka's built-in Raft-based metadata quorum, which replaced ZooKeeper for cluster coordination. (Chapter 53)

**Kubernetes.** A container orchestration platform that schedules containers onto machines, restarts them on failure, scales them, and provides service discovery and load balancing. (Chapter 63)

**KV cache.** In large language model inference, the cached attention keys and values for tokens already processed, which avoids recomputing them for each new token and dominates GPU memory use. (Chapter 129)

## 144.12 L

**Lamport timestamp.** A logical clock: a counter each node increments on every event and advances past any larger value it receives, giving an ordering consistent with causality without synchronised clocks. (Chapter 45)

**Last-Event-ID.** The header an SSE client sends when reconnecting, telling the server the last event it received so it can resume without gaps. (Chapter 74)

**Last-write-wins (LWW).** Resolving conflicting concurrent writes by keeping the one with the latest timestamp and silently discarding the others. Simple, and it loses data. (Chapters 45, 46)

**Latency.** The time taken to complete one operation, from request to response, best described by percentiles rather than averages. (Chapter 7)

**Layer 4 load balancing.** Balancing at the transport layer, routing TCP or UDP connections by address and port without inspecting their content. Fast and protocol-agnostic. (Chapter 30)

**Layer 7 load balancing.** Balancing at the application layer, parsing HTTP so requests can be routed by path, header, or cookie, and retried or rewritten. (Chapter 30)

**Leader.** The single replica that accepts writes for a dataset or partition and replicates them to followers. Also called the primary. (Chapter 44)

**Leader election.** Choosing one node to act as leader, and choosing a new one when it fails, usually via a consensus system. (Chapters 48, 51)

**Leader-follower replication.** Replication in which one leader accepts all writes and streams them to followers that serve reads. Also called primary-replica or master-slave replication. (Chapter 44)

**Leader lease.** A time-bounded grant of leadership that the leader must renew, allowing it to serve reads locally while the lease is valid without risking two leaders. (Chapter 48)

**Leaderless replication.** Replication in which any replica can accept writes and clients read and write to several replicas, using quorums to decide success. Used by Dynamo-style databases such as Cassandra. (Chapter 46)

**Leaky bucket.** A rate limiting algorithm in which requests enter a queue that drains at a fixed rate, producing perfectly smooth output at the cost of queueing delay. (Chapter 62)

**Lease.** A lock or right granted for a limited time that expires unless renewed, so a crashed holder cannot block others forever. Memcached at Facebook used leases to prevent stale sets and stampedes. (Chapters 36, 51)

**Least connections.** A load balancing algorithm sending each new request to the instance with the fewest active connections, which handles requests of varying duration well. (Chapter 30)

**Least frequently used (LFU).** An eviction policy removing the items accessed least often. Good for stable popularity, slow to adapt to change. (Chapter 33)

**Least recently used (LRU).** An eviction policy removing the items not accessed for the longest time. The most common default. (Chapter 33)

**Linearizability.** The strongest single-object consistency model: every operation appears to take effect at one instant between its start and end, so all clients see one up-to-date copy. (Chapter 19)

**Liskov substitution principle.** Objects of a subclass must be usable wherever the parent class is expected without breaking correctness; the L in SOLID. (Chapter 81)

**Little's law.** In a stable system, the average number of items in flight equals the arrival rate multiplied by the average time each spends inside (L = λW). It links throughput, latency, and concurrency. (Chapter 8)

**Load balancer.** A component distributing incoming requests or connections across a pool of instances, removing unhealthy ones. (Chapter 30)

**Load shedding.** Deliberately rejecting some requests under overload so that the rest succeed, ideally dropping the least valuable first. (Chapters 8, 62)

**Logging.** Recording discrete events with context, such as errors and request details, for debugging and audit. Structured logs, as JSON with consistent fields, are searchable. (Chapter 64)

**Logical clock.** A counter-based way of ordering events without relying on physical clocks, such as Lamport timestamps and vector clocks. (Chapter 45)

**Long polling.** A client sends a request that the server holds open until data is available or a timeout passes, then the client immediately sends another. A fallback for real-time updates. (Chapter 73)

**Lost update.** Two transactions read the same value, both modify it, and the second write overwrites the first, losing it. Prevented by atomic updates, locking, or optimistic concurrency. (Chapter 16)

**Low level design (LLD).** The internal design of a component: its classes, interfaces, relationships, patterns, and the code structure that implements them. (Chapter 3)

**LSM tree (Log-Structured Merge tree).** A storage structure that buffers writes in memory, flushes them as sorted immutable files, and merges files in the background. It favours write throughput and is used by Cassandra, RocksDB, and many others. (Chapters 38, 46)

**Lua scripting (Redis).** Running a Lua script inside Redis atomically, so a multi-step operation such as a token bucket check-and-update cannot interleave with other commands. (Chapters 35, 62)

## 144.13 M

**Manifest.** In adaptive streaming, the file listing the available renditions and segment locations of a video, which the player reads to decide what to fetch. (Chapter 108)

**Matchmaking.** Grouping players into game sessions by skill, region, and latency, balancing match quality against waiting time. (Chapter 125)

**Materialised view.** A precomputed, stored result of a query, kept up to date as source data changes, so reads do not repeat expensive computation. (Chapter 57)

**Mean time between failures (MTBF).** The average operating time between failures of a component, a measure of reliability. (Chapter 11)

**Mean time to recovery (MTTR).** The average time to restore service after a failure. Reducing it is often cheaper than increasing MTBF. (Chapter 11)

**Memcached.** A simple, multi-threaded, in-memory key-value cache for strings, with no persistence or replication, designed for look-aside caching at scale. (Chapter 36)

**Merkle tree.** A tree of hashes in which each parent hashes its children, letting two replicas find exactly which ranges differ by comparing a few hashes. (Chapter 46)

**Message broker.** Middleware that receives messages from producers and delivers them to consumers, decoupling them in time and availability. (Chapters 53, 54)

**Message queue.** A buffer of messages that consumers take and acknowledge, with each message processed by one consumer. Suited to distributing tasks. (Chapter 54)

**Metrics.** Numeric measurements aggregated over time, such as request rate, error rate, and latency percentiles, cheap to store and ideal for dashboards and alerts. (Chapter 64)

**Microservices.** An architecture of small, independently deployable services, each owning its data and a bounded business capability. (Chapter 26)

**Modular monolith.** A single deployable application divided internally into well-separated modules with explicit interfaces, keeping the option to extract services later. (Chapter 25)

**Monolith.** An application built and deployed as a single unit. Simple to develop, test, and operate at small scale. (Chapter 25)

**Monotonic reads.** A guarantee that a user never sees data go backwards in time, as can happen when successive reads hit replicas with different lag. (Chapters 18, 47)

**Monthly active users (MAU).** The number of distinct users active in a month. The ratio DAU/MAU indicates how habitual a product is. (Chapter 75)

**mTLS (mutual TLS).** TLS in which both client and server present certificates, so each authenticates the other. The standard for service-to-service authentication in a mesh. (Chapters 27, 68)

**Multi-factor authentication (MFA).** Requiring two or more independent proofs of identity, such as a password and a one-time code. (Chapter 66)

**Multi-leader replication.** Replication in which several nodes, often one per region, accept writes and replicate to each other, requiring conflict resolution. (Chapter 45)

**Multiplexing.** Carrying several independent streams over one connection, as HTTP/2 and QUIC do. (Chapter 72)

**MVCC (Multi-Version Concurrency Control).** Keeping several versions of each row so that readers see a consistent snapshot without blocking writers. Used by PostgreSQL, MySQL InnoDB, and others. (Chapter 16)

## 144.14 N

**N+1 query problem.** Fetching a list with one query and then each item's related data with one query per item, so N items cost N+1 round trips. Fixed with joins, batch loading, or DataLoader. (Chapters 40, 71)

**Near cache.** A small in-process cache in front of a distributed cache, absorbing the hottest keys with no network hop. Also called a two-level or L1/L2 cache. (Chapter 33)

**Negative caching.** Caching the fact that something does not exist, so repeated lookups for missing keys do not reach the database. (Chapter 33)

**Network partition.** A network failure that splits nodes into groups that cannot communicate with each other, though each group may still be running. (Chapter 14)

**NGINX.** A widely used web server and reverse proxy, handling TLS termination, static content, caching, and load balancing. (Chapter 29)

**Nines.** Shorthand for availability levels: three nines is 99.9 percent, four nines is 99.99 percent. Each extra nine cuts allowed downtime by ten times. (Chapter 10)

**Noisy neighbour.** A tenant or workload consuming shared resources so heavily that others on the same infrastructure suffer. Per-tenant limits and isolation address it. (Chapter 62)

**Non-functional requirement.** A statement of how well the system must perform, such as latency, availability, durability, consistency, or security targets. (Chapter 6)

**Normalisation.** Organising tables so each fact is stored once, removing redundancy and update anomalies. (Chapter 37)

**NoSQL.** A broad label for non-relational databases: key-value, document, wide-column, and graph. Each trades relational features for scale or flexibility along a specific axis. (Chapter 38)

## 144.15 O

**OAuth2.** An authorisation framework that lets a user grant an application limited access to their resources on another service without sharing their password, via access tokens issued by an authorisation server. (Chapter 67)

**Object-oriented programming (OOP).** Organising code as objects that combine state and behaviour, built on encapsulation, abstraction, inheritance, and polymorphism. (Chapter 80)

**Object storage.** Storage of whole objects by key over HTTP, with effectively unlimited capacity and high durability, such as Amazon S3. Used for media, backups, and data lakes. (Chapter 110)

**Observability.** The ability to understand a system's internal state from its outputs: metrics, logs, and traces. (Chapter 64)

**Observer pattern.** A behavioural pattern in which subjects notify registered observers of changes, decoupling the source of an event from its handlers. (Chapter 83)

**Offset.** A consumer's position in a Kafka partition. Consumers commit offsets to record progress and can rewind them to replay. (Chapter 53)

**Offset pagination.** Paging by skipping a number of rows (`LIMIT 20 OFFSET 1000`). Simple, but cost grows with the offset and results shift when rows are inserted. (Chapters 40, 69)

**OLAP (Online Analytical Processing).** Workloads of large aggregate queries over historical data, served by columnar warehouses. (Chapters 37, 142)

**OLTP (Online Transaction Processing).** Workloads of many small reads and writes on current data, served by transactional databases. (Chapter 37)

**OpenAPI.** A standard machine-readable description format for REST APIs, used to generate documentation, clients, and validators. (Chapter 69)

**Open/closed principle.** Software entities should be open for extension but closed for modification; the O in SOLID. (Chapter 81)

**Open Connect.** Netflix's own content delivery network, with caching appliances placed inside internet service providers' networks and filled with content during off-peak hours. (Chapter 107)

**OpenID Connect (OIDC).** An identity layer on top of OAuth2 that adds an ID token describing the authenticated user, used for single sign-on. (Chapter 67)

**OpenTelemetry.** The vendor-neutral CNCF standard and SDKs for producing traces, metrics, and logs, exported to any compatible backend. (Chapters 64, 65)

**Operational transformation (OT).** A technique for collaborative editing that transforms concurrent operations against each other so all clients converge, used by Google Docs. (Chapter 126)

**Optimistic locking.** Allowing concurrent edits and detecting conflicts at write time, usually with a version column checked in the update, retrying on conflict. Suits low-contention data. (Chapter 16)

**Orchestration.** A saga style in which a central orchestrator tells each service what to do and handles failures, making the flow explicit. (Chapter 59)

**Origin.** The server that holds the authoritative copy of content behind a CDN. (Chapter 32)

**Origin shield.** An intermediate CDN cache layer in front of the origin, so that misses from many edge locations collapse into one origin request. (Chapter 32)

**Outbox pattern.** Writing an event to an outbox table in the same database transaction as the state change, then publishing it from there, so state and events never disagree. (Chapters 52, 56)

## 144.16 P

**PACELC.** An extension of CAP: if there is a partition (P), choose availability (A) or consistency (C); else (E), choose latency (L) or consistency (C). (Chapter 15)

**PageRank.** Google's original link analysis algorithm, ranking pages by the number and importance of pages linking to them. (Chapter 120)

**Pagination.** Returning large result sets in pages. See cursor pagination and offset pagination. (Chapter 69)

**Partitioning.** Splitting data into parts by some key, within one database or across machines, to improve manageability and scale. (Chapter 43)

**Partition (Kafka).** An ordered, append-only sub-log of a topic. Ordering is guaranteed within a partition, and partitions are the unit of parallelism. (Chapter 53)

**Partition key.** The attribute used to decide which partition or shard a record lives on. The most consequential choice in a partitioned data model. (Chapters 42, 43)

**Partition tolerance.** A system's ability to keep operating despite network partitions. In practice partitions happen, so the real choice in CAP is between consistency and availability. (Chapter 14)

**PCI DSS.** The Payment Card Industry Data Security Standard, governing systems that store, process, or transmit card data. Tokenisation shrinks the systems in scope. (Chapter 121)

**Peak-to-average ratio.** How much higher peak traffic is than the average, used to size capacity from daily totals. (Chapter 76)

**Percentile.** The value below which a given percentage of measurements fall. p99 latency is the latency that 99 percent of requests beat. (Chapter 7)

**Perfect forward secrecy.** A property of key exchange in which session keys cannot be recovered later even if the server's long-term private key is stolen. Mandatory in TLS 1.3. (Chapter 68)

**Persisted query.** A GraphQL query registered on the server in advance and invoked by an identifier, which allows caching and blocks arbitrary expensive queries. (Chapter 71)

**Personal data server (PDS).** In the AT Protocol, the server that hosts a user's repository of posts and identity, which the user can move to another provider. (Chapter 114)

**Pessimistic locking.** Locking data before modifying it, so others wait. Suits high-contention data where conflicts are likely. (Chapter 16)

**PgBouncer.** A lightweight connection pooler for PostgreSQL that lets many client connections share a small number of database connections. (Chapters 40, 129)

**Phantom read.** A transaction re-running a query and finding new rows that another transaction inserted in between. Prevented by serializable isolation. (Chapter 16)

**PKCE (Proof Key for Code Exchange).** An extension to the OAuth2 authorisation code flow in which the client proves it is the same one that started the flow, protecting public clients such as mobile apps from code interception. (Chapter 67)

**Point-in-time recovery.** Restoring a database to its state at any chosen moment by combining a base backup with replayed write-ahead logs. (Chapter 12)

**Polyglot persistence.** Using different databases for different parts of a system, each chosen for its access pattern. (Chapter 142)

**Polymorphism.** Calling the same method on objects of different classes and getting behaviour specific to each class. (Chapter 80)

**PostgreSQL.** An open-source relational database known for correctness, rich SQL, MVCC, and extensions such as PostGIS and pgvector. The book's default system of record. (Chapter 37)

**Postmortem.** A written analysis after an incident covering the timeline, causes, and actions, conducted blamelessly so people report problems honestly. (Chapter 11)

**Power of two choices.** A load balancing method that picks two instances at random and sends the request to the less loaded one, which avoids herding and performs nearly as well as checking every instance. (Chapter 30)

**Prefetch count.** In RabbitMQ, the maximum number of unacknowledged messages delivered to a consumer at once, which bounds its in-flight work. (Chapter 54)

**Presence.** Tracking whether users are online and when they were last seen, typically via heartbeats over persistent connections. (Chapters 103, 112)

**Pre-signed URL.** A time-limited URL granting permission to upload or download one object in object storage directly, so large files bypass application servers. (Chapters 104, 109)

**Primary key.** A column or set of columns uniquely identifying each row in a table. (Chapter 37)

**Principle of least privilege.** Granting each user, service, and credential only the permissions it needs, so a compromise does limited damage. (Chapter 66)

**Projection.** A read model built by processing a stream of events, such as a per-customer shipment summary built from shipment events. (Chapters 57, 58)

**Prometheus.** An open-source pull-based metrics system with a time-series database and the PromQL query language. (Chapter 64)

**Promotion.** Turning a follower into the new leader during failover. (Chapter 48)

**Protocol Buffers (Protobuf).** Google's compact binary serialisation format with a schema language, used by gRPC and for events. Fields are identified by number, which makes evolution safe. (Chapter 70)

**Proxy pattern.** A structural pattern providing a stand-in object that controls access to another, for lazy loading, access control, or remote calls. (Chapter 84)

**Publish-subscribe (pub/sub).** A messaging pattern in which publishers send messages to a topic and every subscriber receives a copy, without publishers knowing who the subscribers are. (Chapter 55)

**Push notification.** A message delivered to a mobile device through the platform's push service (APNs for Apple, FCM for Android) even when the app is not running. (Chapter 122)

## 144.17 Q

**Quadtree.** A tree that recursively divides a two-dimensional area into four quadrants, subdividing dense regions further, used for spatial indexing such as finding nearby drivers or listings. (Chapters 116, 117)

**Queries per second (QPS).** The number of requests a system or component handles per second, the basic unit of load. (Chapter 76)

**Query cost analysis.** Computing the expected cost of a GraphQL query before executing it and rejecting or charging it against a budget, so that one deeply nested query cannot overload the system. (Chapters 62, 71)

**Query (CQRS).** A request that reads state from a read model without changing it. (Chapter 57)

**Query optimisation.** Making queries cheaper through indexes, rewritten queries, better plans, and schema changes, guided by EXPLAIN. (Chapter 40)

**Query planner.** The database component that chooses how to execute a query, deciding join order and index use from table statistics. (Chapter 40)

**Queue.** See message queue. (Chapter 54)

**QUIC.** A transport protocol over UDP with built-in encryption, multiplexed streams with independent loss recovery, and fast connection setup. The transport under HTTP/3. (Chapter 72)

**Quorum.** The minimum number of replicas that must acknowledge a read or write. With N replicas, write quorum W and read quorum R, choosing W + R > N ensures reads overlap the latest write. (Chapter 46)

**Quorum queue.** A RabbitMQ queue type replicated with Raft, giving durability and consistency for messages that must not be lost. (Chapter 54)

## 144.18 R

**RabbitMQ.** A message broker implementing AMQP, with exchanges and bindings for flexible routing, per-message acknowledgement, and redelivery. (Chapter 54)

**Raft.** A consensus algorithm designed to be understandable, electing a leader that replicates a log to a majority of followers. Used by etcd, CockroachDB, and Kafka's KRaft. (Chapter 48)

**Range partitioning.** Assigning records to partitions by contiguous key ranges, which keeps range queries efficient but risks hot spots for sequential keys. (Chapter 43)

**Rate limiting.** Capping how many requests a client may make in a period, rejecting or delaying the excess, to protect capacity and ensure fairness. (Chapter 62)

**Read amplification.** One logical read requiring many physical reads, as when an LSM tree checks several files for a key. Bloom filters reduce it. (Chapters 38, 49)

**Read committed.** An isolation level in which a transaction sees only committed data, but may see different values if it reads the same row twice. The default in PostgreSQL. (Chapter 16)

**Read repair.** In leaderless databases, fixing a stale replica detected during a read by writing it the newer value. (Chapter 46)

**Read replica.** A follower database serving read queries to offload the primary. Reads may be stale by the replication lag. (Chapter 47)

**Read-through cache.** A cache that loads missing data from the database itself on a miss, so the application only talks to the cache. (Chapter 33)

**Read/write ratio.** How many reads a system serves per write. It decides whether to optimise the read path (caching, replicas) or the write path (partitioning, batching). (Chapter 76)

**Read-your-writes consistency.** A guarantee that a user always sees their own writes, even if other users may briefly see older data. (Chapters 18, 47)

**Rebalancing.** Moving data or partition assignments between nodes when nodes are added or removed. In Kafka, reassigning partitions among consumers in a group. (Chapters 42, 53)

**Reconciliation.** Comparing records from two systems, such as internal ledger entries and a bank's settlement file, to detect and fix discrepancies. (Chapter 121)

**Recovery point objective (RPO).** The maximum acceptable amount of data loss after a failure, measured in time. Synchronous replication gives an RPO near zero. (Chapters 12, 48)

**Recovery time objective (RTO).** The maximum acceptable time to restore service after a failure. (Chapter 48)

**Recursive resolver.** The DNS server, usually run by an ISP or a public provider, that answers client queries by walking the hierarchy from the root and caching results. (Chapter 31)

**Redis.** An in-memory data structure server offering strings, hashes, lists, sets, sorted sets, streams, and more, with optional persistence and replication. Widely used as a cache, rate limiter, and lock service. (Chapter 35)

**Redis Sentinel.** A Redis component that monitors a primary and its replicas and performs automatic failover. (Chapter 35)

**Redlock.** A proposed algorithm for distributed locks across several independent Redis nodes. Its safety depends on timing assumptions that have been publicly disputed, so it should not be relied on for correctness. (Chapter 51)

**RED method.** A service monitoring checklist: Rate, Errors, Duration. (Chapter 64)

**Redundancy.** Having more than one of a component so that the loss of one does not stop the system. (Chapter 13)

**Refresh token.** A long-lived credential used to obtain new access tokens without the user logging in again. It must be stored securely and can be revoked. (Chapter 67)

**Region.** A geographic area containing several availability zones in a cloud provider. (Chapter 10)

**Reliability.** The probability that a system performs correctly over a period of time, including producing correct results, not just responding. (Chapter 11)

**Rendezvous hashing.** An alternative to consistent hashing in which each key is assigned to the node with the highest hash of key and node combined. Also called highest random weight hashing. (Chapter 50)

**Repeatable read.** An isolation level in which a transaction sees a consistent snapshot, so re-reading a row gives the same value. (Chapter 16)

**Replication.** Keeping copies of the same data on several machines for availability, durability, and read scaling. (Chapter 41)

**Replication factor.** The number of copies of each piece of data kept. Three is a common default. (Chapters 41, 53)

**Replication lag.** The delay between a write on the leader and its appearance on a follower. (Chapters 41, 47)

**Repository pattern.** An abstraction that presents a collection-like interface for loading and saving domain objects, hiding the persistence technology. (Chapter 85)

**Request coalescing.** Merging concurrent identical requests for the same missing cache key into one backend fetch whose result is shared. Also called single flight. (Chapter 33)

**Request path.** The sequence of components a request passes through from client to data and back. Everything on it adds latency and can fail. (Chapter 1)

**Resharding.** Changing the number of shards or the shard assignment of data, moving data while the system stays online. (Chapter 42)

**Resolver (GraphQL).** The function that produces the value of one field in a GraphQL schema, typically fetching from a database or service. (Chapter 71)

**REST (Representational State Transfer).** An architectural style for APIs built around resources identified by URLs and manipulated with standard HTTP methods, stateless between requests. (Chapter 69)

**Retention.** How long data is kept before deletion. In Kafka, retention is by time or size per topic. (Chapters 53, 77)

**Retry.** Repeating a failed operation, in the hope the failure was transient. Safe only when the operation is idempotent. (Chapter 61)

**Retry-After.** An HTTP response header telling the client how long to wait before retrying, sent with 429 and 503 responses. (Chapter 62)

**Retry budget.** A cap on retries as a fraction of total requests, so retries cannot multiply load during an outage. (Chapter 61)

**Retry storm.** A surge of load caused by many clients retrying failed requests, often at several layers at once, which prevents the failing system from recovering. (Chapter 61)

**Reverse proxy.** A server in front of application servers that receives client requests on their behalf, handling TLS termination, caching, compression, and routing. (Chapter 29)

**Role-based access control (RBAC).** Authorisation by assigning permissions to roles and roles to users. (Chapter 66)

**Rolling deployment.** Replacing instances with a new version a few at a time, so capacity is maintained throughout. (Chapter 100)

**Round robin.** A load balancing algorithm sending requests to instances in turn. (Chapter 30)

**Routing key.** A message attribute that a RabbitMQ exchange matches against bindings to decide which queues receive the message. (Chapter 54)

**Row-level locking.** Locking individual rows rather than whole tables, so unrelated transactions proceed concurrently. `SELECT ... FOR UPDATE` takes such locks. (Chapter 16)

**Runbook.** A documented procedure for diagnosing and handling a specific alert or operational task. (Chapter 64)

## 144.19 S

**S3 (Amazon Simple Storage Service).** Amazon's object storage service, which stores objects in buckets by key and has provided strong read-after-write consistency since December 2020. (Chapters 110, 142)

**Saga.** A sequence of local transactions across services, each publishing an event or command that triggers the next, with compensating transactions to undo completed steps if a later one fails. (Chapter 59)

**Sampling (tracing).** Recording only a fraction of traces to control cost. Head-based sampling decides at the start of a request; tail-based sampling decides after it completes, so errors and slow requests can be kept. (Chapter 65)

**Saturation.** How full a resource is, such as CPU, memory, a thread pool, or a queue. Latency rises sharply as utilisation approaches saturation. (Chapters 8, 64)

**Scalability.** The ability to handle growing load by adding resources, with cost and complexity growing in proportion rather than faster. (Chapter 9)

**Scatter-gather.** Sending a query to every shard and merging the results, needed when a query does not include the partition key. Its latency is set by the slowest shard. (Chapter 42)

**Schema.** The structure of data: tables, columns, types, and constraints in a relational database, or the field definitions of a serialisation format. (Chapter 37)

**Schema registry.** A service storing versioned schemas for messages, used by producers and consumers to serialise events and to reject incompatible schema changes. (Chapter 53)

**Scope (OAuth).** A named permission requested by an application and granted in an access token, such as `shipments:read`. (Chapter 67)

**Seat hold.** A temporary reservation of inventory, such as concert seats, that expires if not confirmed by payment within a set time. (Chapter 124)

**Secondary index.** An index on a column other than the primary key, enabling lookups by that column. (Chapter 39)

**Selective Forwarding Unit (SFU).** A media server in video conferencing that receives each participant's streams and forwards them to others without decoding and mixing them. (Chapter 127)

**Selectivity.** The fraction of rows a condition matches. Indexes help most for highly selective conditions. (Chapter 39)

**Semi-synchronous replication.** The leader waits for at least one follower to confirm receipt before acknowledging a write, bounding data loss without waiting for all followers. (Chapter 41)

**Sequence diagram.** A UML diagram showing the messages exchanged between participants over time for one scenario. (Chapter 86)

**Sequential consistency.** A guarantee that all nodes see operations in the same order, consistent with each client's program order, though not necessarily in real-time order. (Chapter 19)

**Serializability.** The strongest transaction isolation: the outcome is as if transactions ran one after another in some order. (Chapters 16, 19)

**Serverless.** A compute model in which the provider runs code in response to events, scaling automatically and billing per invocation, with no servers for the user to manage. (Chapter 129)

**Server-Sent Events (SSE).** A standard for a server to stream text events to a browser over a long-lived HTTP response, with automatic reconnection and resumption via `Last-Event-ID`. (Chapter 74)

**Server-side discovery.** Clients send requests to a load balancer or router that queries the service registry and forwards to a healthy instance. (Chapter 63)

**Service.** A process, or group of identical processes, that provides one capability over a network interface. (Chapter 1)

**Service discovery.** The mechanism by which services find the network locations of healthy instances of other services as they change. (Chapter 63)

**Service level agreement (SLA).** A contractual commitment to a level of service, with consequences such as credits if it is missed. (Chapter 10)

**Service level indicator (SLI).** A measured quantity describing service quality, such as the fraction of requests completing successfully within 300 milliseconds. (Chapters 10, 11)

**Service level objective (SLO).** A target value for an SLI over a period, such as 99.9 percent of requests successful over 30 days. (Chapters 10, 11)

**Service mesh.** An infrastructure layer of sidecar proxies, managed by a control plane, that handles service-to-service traffic: mTLS, retries, timeouts, load balancing, and telemetry. (Chapter 27)

**Service registry.** A database of available service instances and their locations, updated as instances start, stop, and fail health checks. (Chapter 63)

**Session.** State associated with one user across several requests, such as login status. Stateless services keep it in a token or an external store rather than in instance memory. (Chapter 23)

**Settlement.** The actual movement of funds between banks after a payment is authorised and captured, usually in daily batches. (Chapter 121)

**Shard.** One partition of a dataset placed on its own database server, holding a subset of the rows. (Chapter 42)

**Shard key.** The attribute that decides which shard a row belongs to. See partition key. (Chapter 42)

**Shared-nothing architecture.** Each node has its own CPU, memory, and disk and shares nothing with other nodes, so the system scales by adding nodes. (Chapter 21)

**Sidecar.** A helper process deployed alongside each service instance, such as an Envoy proxy in a service mesh, adding capabilities without changing the service's code. (Chapter 27)

**Signal protocol.** An end-to-end encryption protocol combining a key agreement handshake with a double ratchet that gives forward secrecy for every message. Used by WhatsApp and Signal. (Chapter 103)

**Simulcast.** In video conferencing, a sender uploads the same video at several qualities so the SFU can forward the appropriate one to each receiver. (Chapter 127)

**Single point of failure (SPOF).** A component whose failure alone stops the whole system. (Chapter 1)

**Single responsibility principle.** A class should have one reason to change; the S in SOLID. (Chapter 81)

**Single sign-on (SSO).** Logging in once with an identity provider to access many applications, usually via OIDC or SAML. (Chapter 67)

**Singleton.** A creational pattern ensuring a class has exactly one instance. In Spring, beans are singletons by default, which is usually the right way to get one. (Chapter 82)

**Slab allocator.** Memcached's memory manager, which divides memory into classes of fixed-size chunks to avoid fragmentation, at the cost of some wasted space per item. (Chapter 36)

**Sliding window.** Rate limiting algorithms that count requests over a rolling period. The log variant stores each timestamp; the counter variant weights the previous window. (Chapter 62)

**Sloppy quorum.** In leaderless databases, accepting writes on nodes outside the key's usual replica set when the usual ones are unreachable, improving availability while weakening the quorum guarantee. (Chapter 46)

**Snapshot (event sourcing).** A saved state of an entity at a given event, so rebuilding it requires replaying only later events. (Chapter 58)

**Snapshot isolation.** Each transaction reads from a consistent snapshot taken at its start. It prevents most anomalies but permits write skew. (Chapter 16)

**Snowflake ID.** A 64-bit unique identifier made of a timestamp, a machine id, and a sequence number, generated without coordination and roughly time-ordered. Designed at Twitter. (Chapter 102)

**Soft state.** State that may change without new input as the system converges, and that can be rebuilt if lost. Part of BASE. (Chapter 17)

**SOLID.** Five object-oriented design principles: single responsibility, open/closed, Liskov substitution, interface segregation, dependency inversion. (Chapter 81)

**Sorted set.** A Redis data type storing unique members ordered by a score, supporting rank and range queries in logarithmic time. The standard structure for leaderboards. (Chapters 35, 125)

**Span.** One timed operation in a distributed trace, such as an HTTP call or database query, with a parent span linking it into the request tree. (Chapter 65)

**Spanner.** Google's globally distributed relational database, which uses Paxos replication and TrueTime to provide external consistency across regions. (Chapters 19, 142)

**Split brain.** Two nodes both believing they are the leader and accepting writes, usually after a network partition, causing divergent data. Prevented with quorums and fencing. (Chapter 48)

**SQL (Structured Query Language).** The declarative language for querying and modifying relational databases. Also used as shorthand for relational databases themselves. (Chapter 37)

**SSTable (Sorted String Table).** An immutable file of key-value pairs sorted by key, the on-disk unit of an LSM tree. (Chapter 38)

**State.** Data a component remembers between requests. Where state lives decides how a system scales and fails. (Chapter 1)

**Stateful service.** A service whose instances hold data that matters beyond one request, such as in-memory sessions or local partitions, so instances are not interchangeable. (Chapter 24)

**Stateless service.** A service whose instances keep no data between requests, so any instance can serve any request and instances can be added or removed freely. (Chapter 23)

**State pattern.** A behavioural pattern in which an object delegates behaviour to a current state object and changes behaviour by switching states, used for machines with clear modes such as vending machines and elevators. (Chapters 94, 95)

**Status code.** The three-digit number in an HTTP response indicating the outcome: 2xx success, 3xx redirection, 4xx client error, 5xx server error. (Chapter 69)

**Sticky session.** A load balancer routing all requests from one client to the same instance. A workaround for state held in instance memory. (Chapters 23, 30)

**Store and forward.** Holding a message on the server until the recipient comes online and then delivering it, as chat systems do for offline users. (Chapter 103)

**Strangler fig pattern.** Replacing a legacy system gradually by routing features one at a time to new components until the old system can be removed. (Chapters 25, 26)

**Strategy pattern.** A behavioural pattern that encapsulates interchangeable algorithms behind one interface, such as pricing or routing strategies, selectable at runtime. (Chapter 83)

**Streaming RPC.** A gRPC call in which the client, the server, or both send a sequence of messages over one call rather than a single request and response. (Chapter 70)

**Stream processing.** Continuously computing over unbounded event streams, with state, windows, and time, as Kafka Streams and Apache Flink do. (Chapters 53, 56)

**Strong consistency.** A guarantee that every read returns the result of the most recent completed write, as if there were a single copy. (Chapter 19)

**Structural patterns.** Design patterns concerned with composing classes and objects, such as Decorator, Adapter, Facade, and Proxy. (Chapter 84)

**Structured logging.** Writing logs as machine-parseable records, typically JSON, with consistent fields such as trace id and tracking code. (Chapter 64)

**Subscription (GraphQL).** A GraphQL operation in which the client receives updates pushed by the server, typically over WebSockets. (Chapter 71)

**Surge pricing.** Raising prices dynamically in an area when demand exceeds supply, to attract supply and ration demand. (Chapter 117)

**Synchronous replication.** The leader waits for followers to confirm a write before acknowledging it, so no acknowledged write is lost on failover, at the cost of latency and availability. (Chapter 41)

## 144.20 T

**Tail latency.** The latency of the slowest requests, such as p99 or p99.9. In fan-out systems, one slow dependency makes the whole request slow. (Chapter 7)

**TCP (Transmission Control Protocol).** The reliable, ordered, connection-oriented transport under HTTP/1.1 and HTTP/2. (Chapter 72)

**Three-phase commit (3PC).** A variant of two-phase commit adding a pre-commit phase to avoid blocking on coordinator failure, which assumes bounded network delays and is rarely used in practice. (Chapter 52)

**Throttling.** Slowing or rejecting a client's requests when it exceeds an allowed rate. Often used interchangeably with rate limiting. (Chapter 62)

**Throughput.** The amount of work completed per unit time, such as requests per second. Distinct from latency. (Chapter 8)

**Thundering herd.** Many clients or processes waking and acting at once, such as all retrying together or all missing an expired cache key. (Chapters 33, 61)

**Tick rate.** How many times per second a game server updates the simulation and sends state to clients. Higher tick rates feel more responsive and cost more CPU and bandwidth. (Chapter 125)

**Timeline.** A user's feed of posts from accounts they follow, built by fan-out on write, fan-out on read, or a hybrid. (Chapter 105)

**Timeout.** The maximum time a caller waits for a response before giving up. Every network call needs one, set from the dependency's latency distribution. (Chapters 60, 61)

**Time-series database.** A database optimised for timestamped measurements, with compression, downsampling, and retention policies. (Chapter 64)

**Time to first byte (TTFB).** The time from sending a request until the first byte of the response arrives, covering network round trips and server processing. (Chapter 7)

**TLS termination.** Decrypting TLS at a load balancer or reverse proxy, which then forwards plain or re-encrypted traffic to backends. (Chapters 29, 68)

**TLS (Transport Layer Security).** The protocol that encrypts and authenticates network connections, the S in HTTPS. (Chapter 68)

**Token bucket.** A rate limiting algorithm in which tokens refill at a steady rate up to a capacity and each request consumes one, allowing bursts up to the capacity. (Chapter 62)

**Tokenisation (payments).** Replacing a card number with a meaningless token stored by a secure vault, so systems handling the token are outside the strictest compliance scope. (Chapter 121)

**Tombstone.** A marker recording that a key was deleted, needed in replicated and LSM-based stores so the deletion propagates and older values are not resurrected. Too many tombstones slow reads. (Chapter 46)

**Topic.** A named channel to which messages are published. In Kafka, a topic is split into partitions. (Chapters 53, 55)

**Trace.** The complete record of one request's journey through a distributed system, as a tree of spans sharing a trace id. (Chapter 65)

**Trace context propagation.** Passing the trace id and parent span id between services in request headers, standardised by W3C Trace Context's `traceparent` header. (Chapter 65)

**Transaction.** A group of database operations executed as one unit with ACID guarantees. (Chapter 16)

**Transactional outbox.** See outbox pattern. (Chapter 56)

**Transcoding.** Converting uploaded video into several formats, resolutions, and bitrates for adaptive streaming, typically as a parallel pipeline of chunk jobs. (Chapter 106)

**Trie.** A tree keyed by characters, where each path from the root spells a prefix. Used for autocomplete. (Chapter 120)

**TrueTime.** Google's clock API that returns a time interval guaranteed to contain the true time, using GPS and atomic clocks. Spanner waits out the uncertainty to provide external consistency. (Chapter 19)

**TTL (time to live).** How long a cached entry, DNS record, or message remains valid before expiry. (Chapters 31, 33)

**Tunable consistency.** Letting each request choose its consistency level, such as Cassandra's ONE, QUORUM, or ALL, trading latency for freshness. (Chapter 46)

**Two-phase commit (2PC).** A distributed transaction protocol in which a coordinator asks all participants to prepare, then tells them all to commit or all to abort. It blocks if the coordinator fails after prepare. (Chapter 52)

**Two-phase locking (2PL).** A concurrency control method in which a transaction acquires locks as it goes and releases none until it commits, giving serializability at the cost of blocking. (Chapter 16)

## 144.21 U

**UDP (User Datagram Protocol).** A connectionless transport with no delivery or ordering guarantees, used where timeliness beats reliability (games, video calls) and as the base of QUIC. (Chapters 72, 125, 127)

**Ultra Wideband (UWB).** A short-range radio technology that measures distance and direction precisely, used for close-range finding of tagged items. (Chapter 128)

**UML (Unified Modeling Language).** A standard notation for software diagrams, including class, sequence, and state diagrams. (Chapter 86)

**Unique constraint.** A database rule that no two rows may share a value in a column or set of columns. A reliable way to prevent duplicates under concurrency. (Chapters 20, 37)

**Upsert.** An insert that updates the existing row if one with the same key already exists, written in PostgreSQL as `INSERT ... ON CONFLICT DO UPDATE`. Useful for idempotent writes. (Chapter 20)

**USE method.** A resource monitoring checklist: Utilisation, Saturation, Errors, for every resource. (Chapter 64)

**Utilisation.** The fraction of time a resource is busy. Queueing delay rises steeply as utilisation approaches 100 percent, which is why systems run with headroom. (Chapter 8)

**UUID (Universally Unique Identifier).** A 128-bit identifier generated without coordination. Random UUIDs (version 4) fragment B-tree indexes; time-ordered ones (version 7) do not. (Chapters 39, 102)

## 144.22 V

**Vacuum.** PostgreSQL's process for reclaiming space from dead row versions left by MVCC, and for preventing transaction id wraparound. (Chapter 40)

**Vector clock.** A per-node counter vector attached to each value, letting replicas tell whether two versions are causally ordered or concurrent. (Chapters 45, 46)

**Vector database.** A store optimised for nearest-neighbour search over embeddings, using approximate indexes such as HNSW. (Chapter 129)

**Versioning (API).** Managing changes to an API so existing clients keep working, by path, header, or additive evolution. (Chapter 69)

**Vertical partitioning.** Splitting a table's columns into separate tables, such as moving rarely used large columns out of a hot table. (Chapter 43)

**Vertical scaling.** Making one machine bigger: more CPU, memory, or faster disks. Also called scaling up. Simple, with a hard ceiling. (Chapter 22)

**Virtual node.** One of many positions each physical node takes on a consistent hashing ring, which evens out load and spreads a failed node's keys across many others. (Chapter 50)

**Virtual waiting room.** A queue in front of a high-demand sale that admits users at a controlled rate, protecting the booking system from a sudden spike. (Chapter 124)

## 144.23 W

**Warm standby.** A standby system kept running and partly synchronised, able to take over faster than a cold standby but slower than a hot one. (Chapter 48)

**Webhook.** An HTTP callback: a system sends a POST to a URL registered by a third party when an event occurs. Needs signing, retries, and idempotent receivers. (Chapter 122)

**WebRTC.** A browser standard for real-time audio, video, and data between peers, with NAT traversal and encrypted media over UDP. (Chapter 127)

**WebSocket.** A protocol upgrading an HTTP connection to a persistent full-duplex channel, letting client and server send messages at any time. (Chapter 73)

**Weighted round robin.** Round robin in which instances receive traffic in proportion to assigned weights, used for unequal instance sizes and canary percentages. (Chapter 30)

**Wide-column store.** A database in which each row is identified by a partition key and holds many columns sorted by a clustering key, such as Cassandra. Designed for high write rates and query-first modelling. (Chapter 38)

**Working set.** The portion of data accessed frequently enough that it should be in memory. When it exceeds RAM, performance falls sharply. (Chapters 33, 78)

**Write-ahead log (WAL).** A log to which changes are written and flushed before they are applied to data files, so that a crash can be recovered by replaying the log. It is also the source of replication streams. (Chapters 12, 41)

**Write amplification.** One logical write causing many physical writes, from indexes, replication, or LSM compaction. (Chapter 38)

**Write-around.** Writing directly to the database and not to the cache, so only data that is subsequently read gets cached. (Chapter 33)

**Write-behind.** Writing to the cache and acknowledging immediately, with the cache flushing to the database later. Fast, with a risk of loss. Also called write-back. (Chapter 33)

**Write skew.** An anomaly in which two transactions read overlapping data, make disjoint writes based on it, and together violate an invariant neither violated alone, such as two doctors both going off call. Prevented only by serializable isolation or explicit locks. (Chapter 16)

**Write-through.** Writing to the cache and the database together, so the cache is always current for written keys. (Chapter 33)

## 144.24 X, Y, Z

**X.509 certificate.** The standard certificate format binding a public key to an identity, signed by a certificate authority, used in TLS. (Chapter 68)

**XA transactions.** The X/Open standard interface for two-phase commit across heterogeneous resources such as databases and message brokers. (Chapter 52)

**Zero-copy.** Transferring data from disk to network without copying it through application memory, for example with the `sendfile` system call. A reason Kafka can serve consumers efficiently. (Chapter 53)

**Zero-downtime deployment.** Releasing a new version without interrupting service, using rolling, blue-green, or canary deployments plus backwards-compatible schema changes. (Chapter 100)

**Zero round trip resumption (0-RTT).** A TLS 1.3 and QUIC feature letting a returning client send data in its very first packet, removing a round trip at the cost of possible replay of that first data. (Chapters 68, 72)

**Zipf distribution.** A skewed distribution in which a few items receive most of the accesses, typical of content popularity. It is why caches with modest hit ratios can absorb most load. (Chapter 33)

**Zombie process.** A process that has lost its lease or leadership without knowing it, such as one paused by garbage collection, and continues acting as if it still holds it. Fencing tokens stop it doing damage. (Chapter 51)

**ZooKeeper.** A coordination service providing a consistent hierarchical key-value store with watches and ephemeral nodes, used for leader election, configuration, and locks. (Chapters 51, 63)

## 144.25 Words That Mean Different Things in Different Places

Several terms are overloaded, and interviewers notice when a candidate mixes the meanings. When you use one of these words, say which meaning you intend.

| Term | Meaning 1 | Meaning 2 | Meaning 3 |
|---|---|---|---|
| **Consistency** | ACID: transactions preserve constraints (Chapter 16) | CAP: every read sees the latest write (Chapter 14) | Consistency models: linearizable, causal, eventual (Chapters 18, 19) |
| **Partition** | Network partition: nodes cannot communicate (Chapter 14) | Data partition: a subset of rows on one node (Chapter 43) | Kafka partition: an ordered sub-log of a topic (Chapter 53) |
| **Primary / leader / master** | The replica that accepts writes (Chapter 44) | Primary key: the unique row identifier (Chapter 37) | |
| **Replica** | Any copy of the data (Chapter 41) | Specifically a follower serving reads (Chapter 47) | |
| **Cardinality** | Number of distinct values in a column (Chapter 39) | Number of time series a metric produces (Chapter 64) | |
| **Snapshot** | Isolation level reading a consistent point in time (Chapter 16) | Saved entity state in event sourcing (Chapter 58) | Redis RDB point-in-time dump (Chapter 35) |
| **Lease** | Time-bounded lock (Chapter 51) | Memcached token preventing stale sets (Chapter 36) | Leader lease for local reads (Chapter 48) |
| **Federation** | Independent servers interoperating (Chapter 114) | GraphQL schema composed from subgraphs (Chapter 71) | Identity federation via SSO (Chapter 67) |
| **Proxy** | Forward proxy for clients (Chapter 29) | Reverse proxy for servers (Chapter 29) | Proxy design pattern (Chapter 84) |
| **Session** | User state across requests (Chapter 23) | TLS session for resumption (Chapter 68) | Database session or connection (Chapter 40) |
| **Topic** | Kafka topic of partitions (Chapter 53) | Pub/sub channel (Chapter 55) | RabbitMQ topic exchange pattern (Chapter 54) |
| **Jitter** | Randomised delay for retries (Chapter 61) | Variation in packet arrival in media (Chapter 127) | |
| **Throttling** | Rate limiting a client (Chapter 62) | CPU throttling by a container limit (Chapter 78) | |

## 144.26 Acronyms at a Glance

| Acronym | Expansion | Ch | Acronym | Expansion | Ch |
|---|---|---|---|---|---|
| 0-RTT | Zero round trip resumption | 72 | MAU | Monthly active users | 75 |
| 2PC | Two-phase commit | 52 | MFA | Multi-factor authentication | 66 |
| 2PL | Two-phase locking | 16 | mTLS | Mutual TLS | 68 |
| 3PC | Three-phase commit | 52 | MTBF | Mean time between failures | 11 |
| ABAC | Attribute-based access control | 66 | MTTR | Mean time to recovery | 11 |
| ACID | Atomicity, consistency, isolation, durability | 16 | MVCC | Multi-version concurrency control | 16 |
| ADR | Architecture decision record | 142 | OIDC | OpenID Connect | 67 |
| API | Application programming interface | 69 | OLAP | Online analytical processing | 37 |
| AOF | Append-only file (Redis) | 35 | OLTP | Online transaction processing | 37 |
| BASE | Basically available, soft state, eventually consistent | 17 | OOP | Object-oriented programming | 80 |
| BFF | Backend for frontend | 28 | OT | Operational transformation | 126 |
| CA | Certificate authority | 68 | PACELC | Partition: availability or consistency; else latency or consistency | 15 |
| CAP | Consistency, availability, partition tolerance | 14 | PDS | Personal data server | 114 |
| CDC | Change data capture | 56 | PKCE | Proof Key for Code Exchange | 67 |
| CDN | Content delivery network | 32 | PoP | Point of presence | 32 |
| CQRS | Command Query Responsibility Segregation | 57 | QPS | Queries per second | 76 |
| CRDT | Conflict-free replicated data type | 126 | QUIC | (a name, not an acronym) UDP-based transport | 72 |
| DASH | Dynamic Adaptive Streaming over HTTP | 108 | RBAC | Role-based access control | 66 |
| DAU | Daily active users | 75 | RDB | Redis database snapshot file | 35 |
| DDD | Domain-driven design | 26 | REST | Representational State Transfer | 69 |
| DLQ | Dead letter queue | 54 | RPO | Recovery point objective | 48 |
| DNS | Domain Name System | 31 | RTO | Recovery time objective | 48 |
| ETag | Entity tag | 69 | SFU | Selective Forwarding Unit | 127 |
| GSLB | Global server load balancing | 31 | SLA | Service level agreement | 10 |
| HATEOAS | Hypermedia as the engine of application state | 69 | SLI | Service level indicator | 10 |
| HLD | High level design | 2 | SLO | Service level objective | 10 |
| HLS | HTTP Live Streaming | 108 | SOLID | Five OOP design principles | 81 |
| HSTS | HTTP Strict Transport Security | 68 | SPOF | Single point of failure | 1 |
| HTTP | Hypertext Transfer Protocol | 72 | SQL | Structured Query Language | 37 |
| IOPS | Input/output operations per second | 77 | SSE | Server-Sent Events | 74 |
| ISR | In-sync replicas | 53 | SSO | Single sign-on | 67 |
| JWKS | JSON Web Key Set | 67 | SSTable | Sorted String Table | 38 |
| JSON | JavaScript Object Notation | 69 | TCP | Transmission Control Protocol | 72 |
| JWT | JSON Web Token | 67 | TLS | Transport Layer Security | 68 |
| KMS | Key management service | 68 | TTFB | Time to first byte | 7 |
| L4 / L7 | Layer 4 / Layer 7 load balancing | 30 | TTL | Time to live | 33 |
| LFU | Least frequently used | 33 | UDP | User Datagram Protocol | 72 |
| LLD | Low level design | 3 | UML | Unified Modeling Language | 86 |
| LRU | Least recently used | 33 | UUID | Universally unique identifier | 102 |
| LSM | Log-structured merge tree | 38 | UWB | Ultra Wideband | 128 |
| LWW | Last-write-wins | 45 | WAL | Write-ahead log | 12 |

## 144.27 Further Reading

- Martin Kleppmann, *Designing Data-Intensive Applications*, whose index and chapter summaries are the closest thing to a standard vocabulary for distributed data systems.
- *Site Reliability Engineering* and *The Site Reliability Workbook*, Google, for the reliability vocabulary: SLIs, SLOs, error budgets, burn rates.
- The Jepsen consistency models map (jepsen.io/consistency), for precise definitions of every consistency model and how they relate.
- Erich Gamma, Richard Helm, Ralph Johnson, and John Vlissides, *Design Patterns*, for the original definitions of the object-oriented patterns.
- The IETF RFCs for HTTP semantics (RFC 9110), HTTP/2 (RFC 9113), HTTP/3 (RFC 9114), TLS 1.3 (RFC 8446), and OAuth 2.0 (RFC 6749), for the authoritative protocol terms.
- Chapter 138 of this book for the quick revision notes that use these terms in context, Chapter 140 for the formulas behind the estimation terms, and the chapter cited in each entry above for the full explanation.

---

**Next chapter: Chapter 145, Ninety-Day Learning Roadmap.** The final chapter turns the book into a schedule: thirteen weeks, day by day, from the first definition of system design to a full mock interview, with the exercises, review sessions, and milestones that turn reading into the ability to design.
