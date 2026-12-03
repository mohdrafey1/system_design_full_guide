# Chapter 134: One Hundred Beginner Questions

This chapter is a self-test for the whole book at the first level of understanding: can you say what a concept is, why it exists, and what it costs, in plain words and with one concrete example? **That is the bar. Not memorised definitions, but definitions you could defend to a sceptical colleague.**

Use it the way you would use flashcards. Cover the answer, say your answer aloud or write three or four sentences, then read the worked answer and compare. The worked answers deliberately show the reasoning, not just the conclusion, because the reasoning is what an interviewer or a design review will probe. Every question cites the chapter where the topic is taught. **If you miss more than two questions in a section, reread those chapters before moving on,** because later sections assume the earlier vocabulary.

The questions are numbered 1 to 100 across thirteen themed sections that follow the order of the book. Most use the running tracking platform from Chapter 1 (shipments, tracking codes, bookings, warehouses, a public tracking API, Spring Boot services, PostgreSQL, Redis, Kafka). Chapter 135 continues at the intermediate level, and no question is repeated between the two chapters.

## 134.1 Foundations and Requirements (Chapters 1 to 6)

**Q1. What is system design, and how is it different from writing correct code?** *(Chapter 1)*

Writing code answers "does this function compute the right result?" System design answers "does the whole thing keep working when the load, the data size, the number of users, and the number of failing machines are what reality will actually deliver?" Chapter 1's warehouse tool had no bug: its business logic was correct, yet it collapsed when traffic went from 30 to 12,000 requests per second, because it was designed for one machine, one region, and a load nobody wrote down. **System design is the practice of making those hidden assumptions explicit and choosing structures that survive them:** where state lives, how requests flow, what happens when a component is slow or gone, and how the system grows. The output is a set of decisions with stated trade-offs, not a program.

**Q2. What does "stateless" mean, and why does the book treat the location of state as the central question?** *(Chapters 1 and 23)*

A service instance is stateless when it keeps nothing between requests that another instance would need to serve the next request from the same client. Any instance can handle any request, so you can add instances, remove them, or lose one without losing anything. State is the data that must be remembered: sessions, carts, shipment records, counters. **It has to live somewhere, and wherever it lives becomes the hard part:** it must be replicated to survive failure, partitioned to scale, and kept consistent across copies. Moving state out of application instances and into purpose-built stores (PostgreSQL, Redis, Kafka) is what makes the instances cheap and disposable, and it concentrates the difficult problems in a few places where they can be solved properly once.

**Q3. What is a single point of failure, and how do you find one in a diagram?** *(Chapter 1)*

A single point of failure (SPOF) is any component whose failure alone takes down a function the users depend on. To find one, trace every request path in the diagram and, for each box and each arrow, ask: "if exactly this one thing disappears, does the request still succeed?" Typical answers that reveal a SPOF are a single database primary with no failover, a single load balancer, one NAT gateway, one DNS provider, a shared configuration server every service reads at startup, or one engineer who holds the only deploy credentials. **Redundancy alone does not remove a SPOF if failover is manual or untested,** so the honest question is not "is there a second one?" but "does traffic actually move to the second one, automatically, in a time the users can tolerate?"

**Q4. What is the difference between High Level Design and Low Level Design?** *(Chapters 2, 3 and 4)*

High Level Design decides the components of the system and how they interact: which services exist, which data stores they use, where caches and queues sit, how requests flow, and how the system scales and fails. Its unit is the box and the arrow. Low Level Design works inside one component: the classes, interfaces, method signatures, database tables, and the patterns that keep the code changeable and correct under concurrency. Its unit is the class and the method. **HLD asks "what are the pieces and how do they talk?"; LLD asks "how is this one piece built?"** They constrain each other: an HLD that makes the booking service idempotent forces an LLD with an idempotency key table, and an LLD that needs a strongly consistent counter forces an HLD decision about where that counter lives.

**Q5. What should a high level design diagram show, and what should it leave out?** *(Chapter 2)*

It should show every component a request touches (clients, DNS, CDN, load balancer, gateway, services, caches, databases, queues, external dependencies), the direction of each call, whether each call is synchronous or asynchronous, and where state lives. It should make the main request paths traceable and the failure boundaries visible. **It should leave out anything that does not change a decision:** class names, framework details, every internal endpoint, and decorative boxes. A good test is that someone can point at any arrow and ask "what happens when this is slow or broken?" and the diagram helps answer it. If the diagram cannot show where the data for a shipment lookup comes from, or what happens when Kafka is down, it is not finished.

**Q6. What is a functional requirement? Give three for the tracking platform.** *(Chapter 5)*

A functional requirement states what the system must do, as a behaviour a user or another system can observe. For the tracking platform: a customer can look up a shipment by its tracking code and see its status history; a warehouse scanner can record a scan event against a shipment; a business customer can register a webhook URL and receive a call whenever one of its shipments changes status. **Good functional requirements are scoped and testable,** so "users can track shipments" is too vague, while "an anonymous user can retrieve the status history of a shipment given its twelve-character tracking code" can be built and verified. In an interview, functional requirements also define what you will not build, which is just as important for fitting the design into the time you have.

**Q7. What is a non-functional requirement, and why must it carry a number?** *(Chapter 6)*

A non-functional requirement states how well the system must do something: latency, throughput, availability, durability, consistency, security, cost. Without a number it cannot drive a decision. "The tracking API should be fast" permits any design; "the tracking lookup must return within 200 ms at p99 at 8,000 requests per second, with 99.95% monthly availability" rules out a design that queries PostgreSQL across three joins on every request and probably forces a cache. **Numbers turn adjectives into constraints, and constraints are what choose between architectures.** They also make the system testable: you can load test against 8,000 requests per second, and you cannot load test against "fast". The book's rule is that every non-functional requirement names a metric, a threshold, and the conditions under which it holds.

**Q8. Why do you clarify requirements before drawing anything?** *(Chapters 5 and 97)*

Because the same name describes very different systems. "Design a tracking service" could mean a hundred internal users or fifty million public lookups a day, live GPS positions or a handful of scan events per shipment, a history kept for thirty days or seven years. Each answer changes the data store, the caching strategy, and the scaling approach. **Designing before clarifying means solving a problem nobody asked about,** and in an interview it is the most common reason a technically strong candidate fails. Clarifying also exposes priorities: if the interviewer says stale status for thirty seconds is fine but losing a scan event is unacceptable, you now know to favour durability over freshness, which is a decision you could not have made from the title alone.

## 134.2 Core Properties (Chapters 7 to 13)

**Q9. What is latency, and why do engineers talk about p99 rather than the average?** *(Chapter 7)*

Latency is the time between a request being sent and its response arriving. Averages hide the experience of the users who suffer most. If 98 requests take 20 ms and 2 take 3 seconds, the average is about 80 ms, which sounds fine, while one user in fifty waits three seconds. **The p99 is the latency that 99% of requests beat, so it describes the slow tail that real users actually hit.** The tail also matters more than it looks, because a page or API call that makes many backend requests is only as fast as its slowest one, so the backend's p99 becomes the frontend's typical experience. Percentiles must be computed from raw data or histograms; averaging the p99 of ten instances does not give the fleet p99.

**Q10. Roughly how long do common operations take: a memory read, an SSD read, a datacenter round trip, a cross-continent round trip?** *(Chapter 7)*

To an order of magnitude: a main memory reference is about 100 nanoseconds; a random read from an SSD is tens to around a hundred microseconds; a network round trip within one datacenter is about half a millisecond; a spinning disk seek is about 10 milliseconds; a round trip from California to Europe is about 150 milliseconds. **The useful lesson is the ratios, not the exact values:** memory is roughly a thousand times faster than SSD, and a cross-continent call costs as much time as hundreds of thousands of memory reads. These numbers explain why caches live in memory, why a design that makes ten sequential calls to another region cannot meet a 200 ms budget, and why reading from a local replica beats reading from the primary on another continent.

**Q11. What is throughput, and how is it different from latency?** *(Chapter 8)*

Throughput is how much work a system completes per unit time: requests per second, messages per second, bytes per second. Latency is how long one piece of work takes. They are related but independent: a highway's speed limit is latency, its number of lanes is throughput. **You can increase throughput without changing latency by adding parallel capacity, and you can reduce latency without changing throughput by making each request faster.** They interact near saturation: as a system approaches its maximum throughput, requests queue, and latency rises sharply even though nothing got slower in the code. That is why capacity is planned to keep utilisation well below 100%, typically 50% to 70% for request-serving systems, so that bursts are absorbed by headroom instead of queues.

**Q12. Why does every network call need a timeout?** *(Chapters 7 and 13)*

Because without one, a slow or dead dependency holds your thread, connection, and memory forever, and you have no upper bound on your own latency. In a Spring Boot service with a 200-thread pool, a carrier API that stops responding (rather than failing fast) will absorb all 200 threads within seconds at moderate traffic, and then every endpoint fails, including those that never call the carrier. **A missing timeout converts a dependency's slowness into your outage.** Many HTTP clients and JDBC drivers default to waiting indefinitely or for very long periods, so the timeout must be set explicitly, both connect and read, at a value derived from the dependency's normal latency (for example a little above its p99.9), not a round number someone guessed.

**Q13. What is scalability? Is a fast system automatically scalable?** *(Chapter 9)*

Scalability is the ability to handle more load by adding resources, ideally with cost growing roughly in proportion to load and latency staying flat. A fast system is not automatically scalable. A service that answers in 5 ms on one machine but holds all sessions in local memory, or funnels every write through one table row, will be fast at 100 requests per second and unable to use a second machine at 10,000. **Speed is a property of one request; scalability is a property of the design under growth.** The usual obstacles are shared state that cannot be split, coordination that every request must wait on, and a single component (often the database) that every request touches. Scalability also includes data growth: a query that is fast on a million rows may be unusable on a billion.

**Q14. What does 99.9% availability mean in minutes of downtime?** *(Chapter 10)*

It means the system may be unavailable for 0.1% of the time. Over a year of 525,600 minutes that is about 526 minutes, or 8.76 hours. Over a 30-day month it is 43.2 minutes. Each additional nine divides the budget by ten: 99.99% allows about 52.6 minutes a year or 4.3 minutes a month, and 99.999% about 5.3 minutes a year. **The point of converting to minutes is to see what the target demands operationally.** At 99.99% a single incident that takes 15 minutes to detect and 15 minutes to fix spends more than six months of budget, so four nines requires automated detection and automated failover; humans paging in at 3 a.m. are too slow.

**Q15. A request needs three services, each 99.9% available. What is the availability of the request?** *(Chapter 10)*

When every component must work for the request to succeed, availabilities multiply: 0.999 × 0.999 × 0.999 = 0.997, or 99.7%. That is roughly 26 hours of failure a year instead of 8.76, three times worse than any single service. **Serial dependencies make a system less available than its weakest part.** This is why long synchronous call chains between microservices are dangerous, and why the fixes all involve breaking the multiplication: make some calls asynchronous through a queue, cache the result of a dependency so it is not needed on every request, or degrade gracefully when an optional dependency fails (show a shipment's status even if the estimated-delivery service is down).

**Q16. What is the difference between availability and reliability?** *(Chapters 10 and 11)*

Availability is the fraction of time the system responds successfully. Reliability is whether it does the correct thing, consistently, over time, including not losing or corrupting data and not returning wrong answers. A system can be highly available and unreliable: it always answers, but sometimes answers with a stale or wrong shipment status, or silently drops one scan event in ten thousand. **Availability asks "did it answer?"; reliability asks "was the answer right, and will it keep being right?"** Users usually forgive a clear error page more readily than a confident wrong answer, which is why reliability work focuses on correctness under failure: retries that do not duplicate, failovers that do not lose acknowledged writes, and monitoring that detects wrong results, not just missing ones.

**Q17. What is durability, and when is a write actually durable?** *(Chapter 12)*

Durability means that once the system tells you a write succeeded, the data will survive crashes, restarts, and the failure of individual machines. A write is only as durable as the moment it was acknowledged. If PostgreSQL returns success after the change reaches the write-ahead log and that log is flushed to disk with `fsync`, the write survives a process crash or power loss on that machine. It does not survive losing the disk, so durability against hardware loss requires the write to reach another machine (synchronous replication) or another location before acknowledgement. **The question to ask of any store is: "at the moment it said OK, how many independent copies existed, and where?"** Backups extend durability over time but are not a substitute, because everything written since the last backup is exposed.

**Q18. What is fault tolerance, and what is the difference between a fault and a failure?** *(Chapters 11 and 13)*

A fault is something going wrong inside the system: a crashed instance, a full disk, a slow network link, a bug triggered by one bad input. A failure is the system as a whole not delivering its service to users. **Fault tolerance is designing so that faults do not become failures.** The main tool is redundancy (several instances behind a load balancer, replicated data, multiple availability zones), combined with detection (health checks) and isolation (timeouts, circuit breakers, bulkheads) so one fault does not spread. Since faults are inevitable at scale, the goal is not to prevent them but to contain them. Some organisations deliberately inject faults, as Netflix does with Chaos Monkey terminating instances in production, to prove the tolerance works before a real fault tests it.

## 134.3 Consistency, Transactions and Idempotency (Chapters 14 to 20)

**Q19. What does the CAP theorem say, in plain words?** *(Chapter 14)*

When a network partition separates the replicas of a distributed data store, each side must either refuse some requests (to avoid returning or accepting data that disagrees with the other side) or keep answering and accept that the two sides may diverge. The first choice preserves consistency (C) at the cost of availability (A); the second preserves availability at the cost of consistency. **CAP is a statement about behaviour during a partition, not about normal operation.** For the tracking platform, a booking service that must never sell the same delivery slot twice should choose consistency and return errors on the minority side of a partition; a public tracking page can choose availability and show a status that may be a few seconds old.

**Q20. Why is "pick two out of three" a misleading summary of CAP?** *(Chapter 14)*

Because partitions are not optional. In any system spread across machines, the network can and will fail, so you cannot "choose" to give up partition tolerance; you can only choose what to do when a partition happens. The real choice is between C and A, and only during the partition. **The slogan also implies the choice is made once for the whole system, when it is actually made per operation:** the same platform can treat bookings as CP and tracking lookups as AP. And it hides the fact that "consistency" in CAP means linearizability specifically, while "availability" means every non-failed node answers, which are stricter definitions than the everyday words. Most real systems sit somewhere more nuanced, which is what PACELC tries to capture.

**Q21. What does PACELC add to CAP?** *(Chapter 15)*

PACELC says: if there is a Partition, choose between Availability and Consistency; Else, in normal operation, choose between Latency and Consistency. **The addition is the second half, which applies almost all of the time.** Even with a healthy network, keeping replicas strongly consistent means waiting for other replicas to confirm a write or agree on a read, and that waiting is latency. A system that answers from the nearest replica without coordination is faster and may return stale data. So the everyday trade-off is not CAP's rare partition scenario but the constant tension between "answer now" and "answer correctly across all copies". Systems such as Cassandra lean towards latency in both cases (PA/EL), while systems built on consensus lean towards consistency in both (PC/EC).

**Q22. What do the four letters of ACID stand for?** *(Chapter 16)*

Atomicity: all the changes in a transaction happen, or none do; if a booking inserts a row and decrements available capacity, a crash between the two cannot leave one without the other. Consistency: the transaction moves the database from one valid state to another, respecting constraints such as foreign keys and `CHECK` rules (largely the application's responsibility, enforced with the database's help). Isolation: concurrent transactions do not see each other's partial work, to a degree set by the isolation level. Durability: once committed, the change survives crashes. **Atomicity and isolation are the two that most often surprise engineers,** because atomicity says nothing about concurrency, and the default isolation level in most databases (read committed in PostgreSQL) permits anomalies such as lost updates that many developers assume are impossible.

**Q23. What is BASE, and how does it differ from ACID?** *(Chapter 17)*

BASE stands for Basically Available, Soft state, Eventually consistent. It describes systems that prioritise staying available and accepting writes over keeping every copy in agreement at every moment. Replicas may temporarily disagree (soft state) and converge later (eventual consistency). **ACID makes the database responsible for correctness under concurrency; BASE moves some of that responsibility to the application,** which must tolerate stale reads, handle conflicting writes, and design operations that are safe to apply out of order or more than once. Neither is better. A payment ledger wants ACID because a wrong balance is unacceptable; a social like counter can be BASE because being off by a few for a second harms nobody, and the availability and scale gains are large.

**Q24. What is eventual consistency? Give an example where it is acceptable and one where it is not.** *(Chapter 18)*

Eventual consistency guarantees that if writes stop, all replicas will eventually return the same value. It does not say how long "eventually" is, and it allows reads in the meantime to return older values. It is acceptable for the public tracking page: if a scan is recorded at 10:00:00 and a customer sees it at 10:00:02 rather than instantly, nothing is harmed. **It is not acceptable where a decision depends on the latest value,** such as checking whether a delivery slot is still free before confirming a booking, or checking an account balance before authorising a payment. There, a stale read leads to a double booking or an overdraft. The design skill is deciding operation by operation which reads can be stale, and by how much.

**Q25. What is strong consistency, and what does it cost?** *(Chapter 19)*

Strong consistency (in its strictest form, linearizability) means the system behaves as if there is a single copy of the data: once a write completes, every subsequent read anywhere returns that value or a newer one. It is the model most programmers intuitively assume. **The costs are latency and availability.** Every write must be confirmed by enough replicas (typically a majority through a consensus protocol such as Raft or Paxos) before it is acknowledged, and reads must either go to the leader or confirm they are current. Across regions that adds tens to hundreds of milliseconds per operation. During a partition, the minority side must stop serving, so some clients see errors. That is why strong consistency is reserved for the data that genuinely needs it.

**Q26. What is read-your-writes consistency, and why do users notice when it is missing?** *(Chapter 18)*

Read-your-writes guarantees that after a user makes a change, that same user's subsequent reads reflect it, even if other users might still see the old value. Without it, a business customer updates their webhook URL, the page reloads from a replica that has not received the change yet, and the old URL appears. **The customer concludes the save failed and does it again, or files a support ticket, even though the system worked.** Users tolerate other people's changes arriving slightly late, but not their own. Common fixes are routing a user's reads to the primary for a short period after they write, tracking the write's position in the replication log and only reading from replicas that have caught up to it, or simply returning the updated object in the write response and rendering that.

**Q27. What is idempotency, and which HTTP methods are idempotent by definition?** *(Chapters 20 and 69)*

An operation is idempotent if performing it several times has the same effect as performing it once. Setting a shipment's status to `DELIVERED` is idempotent; appending a "delivered" event to a history list is not, because each repetition adds another row. In HTTP, `GET`, `HEAD`, `OPTIONS`, `PUT` and `DELETE` are defined as idempotent: repeating a `PUT` that replaces a resource leaves the same state, and deleting an already deleted resource leaves it deleted (even if the second call returns 404). `POST` is not idempotent, and `PATCH` is not guaranteed to be. **Idempotency matters because networks force retries:** if a response is lost, the client cannot tell whether the operation happened, and only an idempotent operation can be safely repeated.

**Q28. How does an idempotency key prevent a customer being charged twice?** *(Chapter 20)*

The client generates a unique key (a UUID) for one logical operation, such as "pay for booking 8812", and sends it with the request. The server records the key with the result of the first successful processing. If the same key arrives again, because the client timed out and retried, the server does not process it a second time; it returns the stored result. **The key turns a non-idempotent `POST` into an idempotent one by giving the server a way to recognise a repeat.** Two details make it work: the key must be generated once per logical operation and reused on every retry (generating a new key on retry defeats it), and recording the key must be atomic with the side effect, typically in the same database transaction, or a crash between the two reopens the gap. Stripe's API is the best-known public example of this design.

## 134.4 Scaling and the Shape of Services (Chapters 21 to 27)

**Q29. What is the difference between horizontal and vertical scaling?** *(Chapters 21 and 22)*

Vertical scaling means making one machine bigger: more CPU cores, more memory, faster disks. Horizontal scaling means adding more machines and spreading the load across them. Vertical scaling requires no change to the software and keeps everything on one box, so there is no distributed coordination, but it has a ceiling (the largest machine you can buy), it gets disproportionately expensive near that ceiling, and one machine is still one failure. **Horizontal scaling has no practical ceiling and gives redundancy for free, but it requires the software to be designed for it,** with state kept out of instances, a load balancer in front, and data partitioned if the database itself must scale out.

**Q30. When does vertical scaling make more sense than horizontal?** *(Chapter 22)*

When the workload is hard to split and still fits comfortably on one large machine. A relational database is the classic case: scaling PostgreSQL vertically from 16 to 64 cores is a configuration change, while sharding it is months of engineering and permanent complexity in every query. Modern cloud machines with hundreds of cores and terabytes of memory make "just buy a bigger one" a legitimate answer for a long time. **Vertical scaling also wins early, when traffic is small and the team's time is the scarcest resource.** It stops being right when you approach the largest available instance, when the cost curve turns steep, when one machine's failure is no longer an acceptable outage, or when maintenance windows (a resize usually means a restart) are no longer tolerable.

**Q31. Why does horizontal scaling require stateless services?** *(Chapters 21 and 23)*

Because the load balancer must be free to send any request to any instance. If the instance remembers something about the client (a login session in local memory, a half-built upload, a cart), then the next request from that client only works on that same instance. You are then forced into sticky sessions, which unbalance load, and every instance that dies or is removed during a deploy takes its users' state with it. **Statelessness is what makes instances interchangeable, and interchangeable instances are what you can add, remove, and replace freely.** Autoscaling, rolling deploys, and surviving a crashed instance all depend on it. The state does not disappear; it moves to a shared store that is designed to hold it.

**Q32. If session state does not live in the application instance, where does it live?** *(Chapters 23 and 24)*

Three common answers. First, in a shared fast store such as Redis, keyed by a session ID in a cookie; Spring Session does this with one dependency and a few lines of configuration, and any instance can read any session. Second, in the client itself, as a signed token (often a JWT) that carries the user's identity and claims so the server needs no lookup at all, at the cost of harder revocation. Third, in the database, for state that must be durable, such as a shopping cart that should survive a week. **The choice depends on how fast the lookup must be, how long the state must live, and whether you must be able to revoke it instantly.** What matters is that it is no longer tied to a particular instance.

**Q33. What is a stateful service, and when is keeping state in the instance the right choice?** *(Chapter 24)*

A stateful service keeps data in its own memory or local disk that it needs to serve future requests, so requests for that data must reach that specific instance. Databases, Kafka brokers, and Redis are stateful by nature. Application services are sometimes deliberately stateful too: a WebSocket gateway holds open connections to particular users; a game server holds the live state of a match; a stream processor holds windowed aggregates. **It is the right choice when moving the state out would be too slow or too costly,** such as a game tick that cannot afford a network round trip per update. The price is that you must route requests to the owner (consistent hashing or a directory), replicate or checkpoint state to survive failure, and handle rebalancing when instances join or leave.

**Q34. What is a monolith, and why is it a reasonable place to start?** *(Chapter 25)*

A monolith is an application built and deployed as a single unit: one codebase, one build, one process (possibly running as many identical instances), usually one database. It is a reasonable start because calls between modules are in-process function calls (fast, reliable, no network failure modes), transactions span the whole domain with plain database transactions, refactoring is an IDE operation, and there is one thing to deploy and monitor. **Most of the pain attributed to monoliths comes from poor internal structure, not from being deployed as one unit.** A well-modularised monolith scales horizontally like any stateless service. Shopify is a well-known example of a very large business running on a modular monolith, which shows the approach can go much further than commonly assumed.

**Q35. What are microservices, and what do they cost?** *(Chapter 26)*

Microservices split a system into independently deployable services, each owning its own data and a bounded piece of the business, communicating over the network. The benefits are organisational and operational: teams deploy independently, services scale and fail independently, and technology choices can differ. **The costs are that every in-process call becomes a network call that can fail or be slow, and every cross-service transaction becomes a distributed systems problem.** You need service discovery, distributed tracing, retries with idempotency, circuit breakers, sagas instead of database transactions, contract versioning, and a platform team to run it all. Microservices make sense when the organisation is large enough that independent deployment is worth that tax; adopted too early, they slow a small team down.

**Q36. What is a service mesh, and what is a sidecar?** *(Chapter 27)*

A service mesh is infrastructure that handles service-to-service communication concerns outside application code: mutual TLS, retries, timeouts, load balancing, traffic splitting for canaries, and uniform metrics and traces. It is usually implemented with a sidecar, a small proxy (Envoy in Istio, for example) deployed alongside every service instance, through which all its inbound and outbound traffic passes. A control plane configures all the sidecars centrally. **The appeal is consistency: every service, in any language, gets the same resilience and security behaviour without each team reimplementing it.** The costs are an extra network hop per call (small but real latency), significant operational complexity, more resource usage, and a new layer that can itself misbehave and must be understood when debugging.

## 134.5 The Network Edge (Chapters 28 to 32)

**Q37. What does an API gateway do?** *(Chapter 28)*

An API gateway is the single entry point for external clients into a set of backend services. It routes each request to the right service based on path, host, or header, and it applies cross-cutting concerns once instead of in every service: authentication (validating API keys or tokens), rate limiting per client, request and response transformation, TLS termination, and logging and metrics. For the tracking platform, the public API gateway checks the business customer's API key, applies their rate limit, and forwards `/v1/shipments/{code}` to the tracking service and `/v1/bookings` to the booking service. **The gateway lets clients see one coherent API while the backend is many services.** Its risk is becoming a bottleneck or a dumping ground for business logic, so it should stay thin and be scaled and made highly available like any other critical component.

**Q38. What is a reverse proxy, and how does it differ from a forward proxy?** *(Chapter 29)*

A forward proxy sits in front of clients and makes requests to the internet on their behalf; the destination servers see the proxy, not the clients. Corporate web filters are forward proxies. A reverse proxy sits in front of servers and receives requests on their behalf; the clients see the proxy, not the servers. Nginx or HAProxy in front of a Spring Boot fleet is a reverse proxy. **The difference is whose side it is on: a forward proxy represents the clients, a reverse proxy represents the servers.** A reverse proxy typically terminates TLS, compresses responses, serves or caches static content, buffers slow clients so application threads are not held waiting on a slow mobile upload, and hides the internal topology. Load balancers and API gateways are specialised reverse proxies.

**Q39. What does a load balancer do, and what are three common balancing algorithms?** *(Chapter 30)*

A load balancer distributes incoming requests across a pool of instances, removes unhealthy instances from the pool, and gives clients a single stable address so instances can come and go behind it. Round robin sends each request to the next instance in turn; it is simple and works well when requests cost about the same. Least connections sends each request to the instance with the fewest in-flight requests, which adapts when some requests are much slower than others. Hashing (for example on client IP or a key) sends the same client or key to the same instance, which is useful for cache locality or sticky behaviour. **The right algorithm depends on how uniform the requests are.** Weighted variants let bigger instances take proportionally more traffic.

**Q40. What is the difference between layer 4 and layer 7 load balancing?** *(Chapter 30)*

A layer 4 load balancer works at the transport level: it sees IP addresses and TCP or UDP ports and forwards connections without reading their contents. It is very fast and protocol agnostic, but every request on a connection goes to the same backend and it cannot route on URL or headers. A layer 7 load balancer understands the application protocol, usually HTTP: it terminates the connection, reads the request, and can route `/api/tracking` to one pool and `/api/bookings` to another, add headers, retry a failed request on another instance, and balance individual requests within one long-lived connection. **Layer 4 is cheaper and faster; layer 7 is smarter.** A common arrangement uses both: a layer 4 balancer at the edge spreading connections across a fleet of layer 7 proxies.

**Q41. What happens during a DNS lookup when a browser opens `track.example.com`?** *(Chapter 31)*

The browser checks its own cache, then asks the operating system, which checks its cache and then asks a configured recursive resolver (often run by the ISP or a public service). If the resolver has no cached answer, it asks a root name server, which refers it to the name servers for `.com`; those refer it to the authoritative name servers for `example.com`; the authoritative server returns the address record for `track.example.com`. The resolver caches the answer for its TTL and returns it to the client, which then opens a TCP connection to that IP. **Almost every lookup is answered from a cache somewhere along this chain,** which is what makes DNS fast and scalable, and also why changes to DNS records take time to reach everyone.

**Q42. What is a DNS TTL, and why does it matter during a failover?** *(Chapter 31)*

The TTL (time to live) on a DNS record tells resolvers and clients how many seconds they may cache the answer before asking again. A long TTL (hours) reduces DNS traffic and makes lookups fast, but if you change the record to point at a standby region, clients keep using the old, dead address until their cached copy expires. A short TTL (30 to 60 seconds) makes changes propagate quickly at the cost of more lookups. **If your failover plan is "change DNS", your recovery time can be no faster than your TTL,** and in practice it is slower, because some resolvers and client runtimes cache longer than the TTL says. Teams that rely on DNS failover lower TTLs ahead of time, not during the incident, because lowering it then does nothing for answers already cached.

**Q43. What is a CDN, and what content belongs on one?** *(Chapter 32)*

A content delivery network is a set of servers distributed across many locations (points of presence) close to users. Clients are directed to a nearby one, which serves cached copies of content and fetches from your origin only on a miss. This cuts latency (a round trip to a city nearby instead of another continent), offloads traffic from the origin, and absorbs traffic spikes and some attacks. **Content belongs on a CDN when many users request the same bytes and those bytes do not change on every request:** JavaScript, CSS, images, fonts, video segments, downloadable files, and public API responses that can tolerate short staleness, such as a carrier's list of service areas. Personalised or rapidly changing responses, like one user's shipment list, generally do not cache well at the edge, though a CDN can still accelerate them through optimised connections back to the origin.

## 134.6 Caching (Chapters 33 to 36)

**Q44. What is a cache, and why does it make reads faster?** *(Chapter 33)*

A cache is a smaller, faster store that holds copies of data whose authoritative home is somewhere slower. Reads check the cache first and only go to the slower store on a miss. It works because access is uneven: a small fraction of the data (shipments currently in transit, today's popular product pages) receives most of the reads. Serving those from memory in Redis takes well under a millisecond, versus several milliseconds or more for a PostgreSQL query with joins, and each hit is load the database never sees. **A cache trades freshness and complexity for speed and capacity.** Every cached value is a copy that may become stale, so every cache comes with the question of how and when copies are updated or discarded, which is the subject of Chapter 34.

**Q45. Describe the cache-aside pattern.** *(Chapter 33)*

In cache-aside (also called lazy loading), the application owns the logic. On a read, it asks the cache for the key; on a hit it returns the value; on a miss it reads from the database, writes the result into the cache with a TTL, and returns it. On a write, it updates the database and then deletes the cache key, so the next read reloads fresh data. **The cache only ever holds data that was actually requested, and a cache failure degrades to slower reads rather than errors.**

```mermaid
sequenceDiagram
    participant S as Tracking Service
    participant R as Redis
    participant P as PostgreSQL
    S->>R: GET shipment:TRK12345
    alt hit
        R-->>S: cached JSON
    else miss
        R-->>S: nil
        S->>P: SELECT shipment and events
        P-->>S: rows
        S->>R: SET shipment:TRK12345 json EX 60
    end
```

```
Read:   Service --GET--> Redis --hit--> return
                           |
                          miss
                           v
                      PostgreSQL --rows--> Service --SET with TTL--> Redis
Write:  Service --UPDATE--> PostgreSQL, then Service --DEL key--> Redis
```

In Spring this is what `@Cacheable` on a read method and `@CacheEvict` on the write method implement. The weaknesses are that the first read after a miss or eviction is slow, and many simultaneous misses on a hot key can stampede the database, which Chapter 34 addresses.

**Q46. What is a cache hit ratio, and why does a small change in it matter so much?** *(Chapter 33)*

The hit ratio is the fraction of reads served from the cache. What reaches the database is the miss ratio, so changes are multiplicative on the database side. At 10,000 reads per second, a 99% hit ratio sends 100 per second to PostgreSQL; a 95% hit ratio sends 500, five times as many, even though the hit ratio barely seemed to move. **A drop from 99% to 95% looks like a 4% change and is actually a fivefold increase in database load.** This is why a cache restart, a deploy that changes key formats, or a TTL shortened "to be safe" can take down a database that was comfortably sized: it was sized for the misses, not the reads. It is also why monitoring should track the miss rate in absolute requests per second, not just the hit percentage.

**Q47. What is a TTL on a cache entry, and what trade-off do you make when choosing it?** *(Chapter 34)*

The TTL is how long an entry may live before the cache discards it, forcing the next read to fetch fresh data. A long TTL gives a higher hit ratio and less database load, but data can be stale for longer if invalidation misses an update. A short TTL bounds staleness tightly but causes more misses, more database load, and more frequent reload latency. **The TTL is your answer to "how stale may this data be if every other invalidation mechanism fails?"** It should come from the business requirement, not a default: a carrier's service area list might take a TTL of hours, a shipment's status perhaps 30 to 60 seconds combined with explicit invalidation on update. Adding a little random jitter to TTLs prevents many keys written at the same moment from expiring together.

**Q48. What does LRU eviction mean?** *(Chapters 33 and 35)*

When a cache is full and must make room for a new entry, an eviction policy decides which existing entry to remove. LRU (least recently used) removes the entry that has gone longest without being read, on the theory that data used recently is likely to be used again soon. It suits workloads with temporal locality, like tracking lookups clustering around shipments currently in transit. **The weakness is that a one-off scan of many keys (a nightly report reading every shipment) can push out the genuinely hot entries.** LFU (least frequently used) resists that by favouring entries read often. Redis approximates both by sampling a few keys rather than tracking exact order, configured through `maxmemory-policy` (for example `allkeys-lru` or `allkeys-lfu`), which keeps eviction cheap.

**Q49. What is Redis, and what data structures does it offer beyond simple strings?** *(Chapter 35)*

Redis is an in-memory data store that executes commands on its data structures with sub-millisecond latency, optionally persisting to disk. Beyond strings (including atomic counters with `INCR`), it offers hashes (field-value maps, good for an object like a shipment summary), lists (queues and recent-item lists), sets (membership, such as which warehouses a carrier serves), sorted sets (members ordered by a score, used for leaderboards, time-ordered feeds, and sliding window rate limiters), streams (an append-only log with consumer groups), plus bitmaps, HyperLogLog for approximate distinct counts, and geospatial indexes. **The value of the structures is that operations on them are atomic on the server,** so "add this event and trim the list to the last 50" is one round trip with no race, instead of a read-modify-write in the application.

**Q50. When would you choose Memcached over Redis, at a basic level?** *(Chapters 35 and 36)*

Memcached is a simpler, multi-threaded, in-memory key-value cache: strings in, strings out, with LRU eviction and no persistence or replication. Redis offers rich data structures, persistence, replication, scripting, and pub/sub. **Choose Memcached when all you need is a large, plain, look-aside cache of serialised objects and you value its simplicity and its ability to use many cores in one process;** Meta's very large Memcached deployments show how far that model scales. Choose Redis when you need anything beyond get and set: counters, rate limiters, sorted sets, distributed locks, queues, or data that should survive a restart. In practice most new systems pick Redis because the extra structures are frequently needed, but Memcached remains a sound choice for pure caching.

## 134.7 Databases and Replication (Chapters 37 to 48)

**Q51. What are a primary key and a foreign key in a relational database?** *(Chapter 37)*

A relational database stores data in tables of rows and columns, with relationships expressed by values rather than pointers. A primary key is a column, or set of columns, that uniquely identifies each row: `shipment.id`, or `tracking_code` if it is guaranteed unique and immutable. The database enforces uniqueness and indexes it automatically. A foreign key is a column in one table that refers to the primary key of another, such as `tracking_event.shipment_id` referencing `shipment.id`. **The database enforces that a foreign key value must match an existing row,** so you cannot record a scan event for a shipment that does not exist, and you choose what happens when the referenced row is deleted (reject, cascade, or set null). These constraints move correctness rules out of application code and into the store, where every writer must obey them.

**Q52. What is NoSQL, and what are its main families?** *(Chapter 38)*

NoSQL is an umbrella term for databases that do not use the relational table model, usually designed to scale horizontally and to fit particular access patterns. Key-value stores (Redis, DynamoDB in its simplest use) look up a value by key and nothing else. Document stores (MongoDB) hold JSON-like documents that can be queried by fields inside them. Wide-column stores (Cassandra, HBase) organise data by a partition key and sorted clustering columns, excellent for large write-heavy datasets read by key and range. Graph databases (Neo4j) store nodes and edges for traversal queries such as "who is connected to whom". **The common thread is that you design the data model around your queries, rather than normalising first and querying anything later.** Many also relax transactions or consistency in exchange for scale.

**Q53. What is a database index, and why does it speed up reads but slow down writes?** *(Chapter 39)*

An index is a separate data structure, most often a B-tree, that keeps a column's values sorted with pointers to the rows that contain them. Without an index on `tracking_code`, finding one shipment means scanning every row of a table with hundreds of millions of rows; with one, it is a handful of page reads down a tree, effectively logarithmic. **The cost is that every insert, update, or delete of an indexed column must also update every index on the table,** which means more disk writes, more write-ahead log, more storage, and more memory to keep hot index pages cached. Five indexes on the tracking events table make every scan event noticeably more expensive to record. So you index the columns your important queries filter, join, or sort on, and nothing else.

**Q54. What does `EXPLAIN` tell you about a query?** *(Chapter 40)*

`EXPLAIN` shows the plan the database's optimiser chose for a query: which tables it reads, whether it uses an index or a full sequential scan, the join order and join algorithm (nested loop, hash, merge), and estimated row counts and costs. `EXPLAIN ANALYZE` in PostgreSQL actually runs the query and adds real timings and real row counts for each step. **The most useful thing to look for is a large gap between estimated and actual rows,** because it means the optimiser misjudged the data and probably chose a poor plan, often due to stale statistics. Other common signals are a sequential scan on a large table where you expected an index, a sort that spills to disk, and a nested loop executing an inner step millions of times.

**Q55. What is replication, and why do we replicate data?** *(Chapter 41)*

Replication keeps copies of the same data on multiple machines. There are three main reasons. Availability: if the machine holding the data fails, another copy can serve it. Durability: data survives the loss of a disk or a whole machine, or with copies in another zone or region, a whole site. Read scalability and latency: reads can be spread across copies and served from a copy near the user. **Replication is easy when data never changes and hard when it does,** because every write must reach every copy, and the design questions are all about that: does a write wait for the copies before acknowledging (synchronous) or not (asynchronous), which copy accepts writes (one leader, several, or any), and what happens when copies disagree.

**Q56. What is the difference between sharding and partitioning?** *(Chapters 42 and 43)*

Both split a dataset into pieces. Partitioning is the general term for dividing data by some rule, and it can happen inside a single database: PostgreSQL can partition a tracking events table by month, with all partitions on the same server, so queries for recent events touch only recent partitions and old months can be dropped cheaply. **Sharding is partitioning across separate database servers,** so each shard holds a subset of the data and handles a subset of the load. Sharding is how you scale writes and storage beyond one machine, and it brings the costs of distribution: routing each query to the right shard, queries that span shards, transactions that span shards, and rebalancing when you add servers. In everyday usage the terms are often mixed, so ask which is meant.

**Q57. What is a shard key, and what makes a good one?** *(Chapter 42)*

The shard key is the attribute used to decide which shard a row lives on, for example `customer_id` or `tracking_code`. A good shard key has three properties. High cardinality and even distribution, so data and load spread evenly rather than piling onto a few shards. Alignment with the main queries, so most requests can be routed to a single shard: if almost every query is "events for this tracking code", sharding by tracking code means each lookup touches one shard. Stability, since changing a row's key means moving it between shards. **A bad shard key creates hot shards,** like sharding by `country` when 60% of shipments are domestic, or sharding by creation date so all of today's writes hit one shard. The key is very hard to change later, so it deserves time up front.

**Q58. In leader-follower replication, how do writes and reads flow?** *(Chapter 44)*

One replica is the leader (also called primary). All writes go to it; it applies them and records them in its replication log (the write-ahead log in PostgreSQL, the binlog in MySQL). Followers (replicas or standbys) stream that log and apply the same changes in the same order, so they converge on the leader's state. Reads can go to the leader, which always has the latest data, or to followers, which may be slightly behind. **Because only one node accepts writes, there are no write conflicts to resolve,** which is why this is the most common replication setup. Its limits are that write capacity is bounded by one machine, followers lag by some amount, and if the leader fails one follower must be promoted, which is the failover problem.

**Q59. What is a read replica, and what is replication lag?** *(Chapter 47)*

A read replica is a follower used to serve read queries, taking load off the leader. The tracking platform can send its dashboard and public lookup queries to two replicas, leaving the primary to handle scan writes. Replication lag is how far a replica is behind the leader, measured in time or log position. Usually it is milliseconds, but it grows during write bursts, long-running queries on the replica, or network trouble, and can reach seconds or minutes. **Any read from a replica may therefore return data older than a write that has already been acknowledged,** which causes visible bugs: a user creates a booking and the confirmation page, reading from a replica, says it does not exist. Replication lag must be monitored and alerted on, and reads that need the latest data must go to the leader.

**Q60. What is database failover, and what can go wrong?** *(Chapter 48)*

Failover is the process of promoting a follower to leader when the current leader fails, then redirecting writes to it. It involves detecting the failure (usually missed heartbeats over a timeout), choosing the most up-to-date follower, promoting it, and repointing clients through DNS, a virtual IP, or a proxy. **Each step has a failure mode.** Too short a timeout causes unnecessary failovers on a brief pause; too long extends the outage. With asynchronous replication, writes the old leader acknowledged but had not yet shipped are lost. If the old leader was only unreachable rather than dead, it may keep accepting writes, giving two leaders (split brain). Managed services and tools such as Patroni automate this, but it should still be rehearsed regularly so the first real failover is not the first test.

## 134.8 Distributed Building Blocks and Messaging (Chapters 49 to 58)

**Q61. What is a Bloom filter, and what can it tell you for certain?** *(Chapter 49)*

A Bloom filter is a compact bit array plus several hash functions that answers "have I seen this item?" To add an item, hash it with each function and set those bits. To check, hash it and look at those bits: if any is zero, the item was definitely never added; if all are one, it was probably added. **It can say "definitely not" with certainty and "probably yes" with a tunable false positive rate, and it never gives false negatives.** That makes it ideal as a cheap pre-check in front of an expensive lookup. Databases such as Cassandra keep one per data file to skip files that cannot contain a key, and a tracking API can use one to reject lookups for tracking codes that were never issued, protecting the cache and database from floods of random codes.

**Q62. What problem does consistent hashing solve?** *(Chapter 50)*

With simple modulo hashing, a key goes to server `hash(key) mod N`. When N changes from 10 to 11, almost every key maps to a different server, so a cache cluster loses nearly all its hits at once and the database is flooded. Consistent hashing places both servers and keys on a ring of hash values; each key belongs to the next server clockwise. **Adding or removing a server only moves the keys in the segment of the ring next to it, roughly 1/N of the keys, instead of nearly all of them.** Using many virtual nodes per server spreads each server's share around the ring for even balance. It is used wherever keys must map stably to a changing set of nodes: cache clusters, Cassandra and DynamoDB style partitioning, and load balancers that need key affinity.

**Q63. What is a distributed lock, and why is it harder than a lock inside one process?** *(Chapter 51)*

A distributed lock ensures only one process across many machines does something at a time, such as running the nightly invoice job or processing a particular booking. Inside one process, a lock is reliable because the process either holds it or has crashed and taken everything with it. Across machines, the holder can pause (a long garbage collection pause), be partitioned, or crash, and the others cannot tell which. So distributed locks use leases that expire, and **a holder that pauses past its lease may wake up still believing it holds the lock while another process has acquired it.** Both then act. The robust fix is a fencing token: a number that increases with each acquisition, which the protected resource checks so it rejects writes from a stale holder.

**Q64. Why can you not just use a normal database transaction across two microservices?** *(Chapter 52)*

A database transaction is a promise made by one database about its own data. When the booking service writes to its PostgreSQL and the payment service writes to its own, neither database knows about the other, so there is nothing that can commit both atomically or roll both back. Two-phase commit can coordinate them, but it requires every participant to support it, holds locks across the network while waiting, and blocks if the coordinator fails at the wrong moment; most modern stores and message brokers in a microservice architecture do not participate in it. **So cross-service operations are usually designed as a sequence of local transactions with compensations (a saga), plus reliable messaging between steps,** accepting that the system is briefly in an intermediate state that the business must tolerate and the design must make visible.

**Q65. What is a message queue, and why put one between two services?** *(Chapters 53 and 54)*

A message queue is a broker that accepts messages from producers, stores them, and delivers them to consumers, usually at least once and with acknowledgement. Putting one between the scan ingestion service and the notification service decouples them in three ways. In time: the notifier can be down for ten minutes and catch up afterwards without any scans being lost. In rate: a burst of 50,000 scans at shift change is absorbed by the queue and processed at the rate the notifier can sustain. In knowledge: the scanner does not need to know who consumes its events. **The queue converts a synchronous dependency, where one service's failure is the other's failure, into an asynchronous one, where it becomes a backlog.** The cost is that the result is no longer immediate, and consumers must handle duplicates and ordering.

**Q66. In Kafka, what are a topic, a partition, an offset, and a consumer group?** *(Chapter 53)*

A topic is a named stream of records, such as `tracking-events`. It is split into partitions, each an ordered, append-only log stored on brokers and replicated; partitions are the unit of parallelism and of ordering. Each record in a partition has an offset, its position in the log. Records are retained for a configured period whether or not anyone has read them. A consumer group is a set of consumers sharing the work of reading a topic: each partition is assigned to exactly one consumer in the group, and the group commits the offsets it has processed. **Ordering is guaranteed only within a partition,** so records that must stay in order, such as all events for one shipment, are given the same key, which sends them to the same partition.

**Q67. What is the difference between a point-to-point queue and publish-subscribe?** *(Chapter 55)*

In a point-to-point queue, each message is delivered to one consumer out of possibly many competing consumers; it is a way to distribute work, like a pile of tasks handed out to whichever worker is free. In publish-subscribe, each message is delivered to every subscriber; it is a way to broadcast that something happened, so the notification service, the analytics pipeline, and the billing service each receive their own copy of a "shipment delivered" event. **Point-to-point answers "who will do this job?"; pub/sub answers "who needs to know this happened?"** Kafka provides both with one mechanism: consumers in the same group compete for partitions (point-to-point), while different consumer groups each receive the whole stream (pub/sub). In RabbitMQ, a fanout exchange bound to several queues gives pub/sub.

**Q68. What is event-driven architecture?** *(Chapter 56)*

Event-driven architecture is a style in which services communicate mainly by publishing events (facts about something that happened, such as `ShipmentDelivered`) rather than calling each other to request actions. The producer announces the fact and does not know or care who reacts; consumers subscribe and act independently. **The benefit is loose coupling:** adding a new reaction, such as sending a customer survey after delivery, means adding a new consumer with no change to the tracking service. The costs are that the overall flow is no longer visible in any one place's code, data is eventually consistent across services, debugging needs distributed tracing and good event logs, and event schemas become public contracts that must evolve compatibly, because many consumers you may not know about depend on them.

**Q69. What is CQRS?** *(Chapter 57)*

Command Query Responsibility Segregation separates the model used to change data (commands) from the model used to read it (queries). Writes go to a model optimised for enforcing business rules, often normalised tables; changes are then projected, usually asynchronously through events, into one or more read models shaped exactly for each screen or API, such as a denormalised "customer shipment dashboard" table or a search index. **It lets reads and writes be optimised and scaled independently,** which pays off when they have very different shapes or volumes, like a tracking platform with a hundred reads per write. The costs are a second model to maintain and, with asynchronous projection, read models that lag behind writes, so a user may not immediately see their own change. It is a tool for specific areas of a system, not a default for every service.

**Q70. What is event sourcing?** *(Chapter 58)*

In event sourcing, the system of record is the sequence of events that happened to an entity, not its current state. Instead of updating a `shipment` row's status column, you append `ShipmentCreated`, `PickedUp`, `ArrivedAtHub`, `OutForDelivery`, `Delivered`; the current state is derived by replaying them. **You get a complete, immutable audit history for free, and you can rebuild any past state or build new read models from the full history.** That suits domains where history matters, such as ledgers and logistics. The costs are real: events are permanent, so their schema must evolve carefully; replaying long histories needs snapshots; querying current state needs projections; and the mental model is unfamiliar to most teams. Event sourcing is often paired with CQRS for exactly that reason.

## 134.9 Resilience (Chapters 59 to 62)

**Q71. What is a saga?** *(Chapter 59)*

A saga carries out a business operation that spans several services as a sequence of local transactions, each in one service's own database, with a compensating action defined for each step. Booking a delivery might be: reserve a pickup slot, authorise payment, assign a driver. If assigning a driver fails, the saga runs the compensations for the steps that already succeeded in reverse: void the payment authorisation, release the slot. **A saga gives you "all or nothing" at the business level without a distributed transaction,** but not isolation: while it runs, other requests can see the intermediate state, such as a slot that is reserved but not yet paid for. Steps are coordinated either by a central orchestrator telling each service what to do, or by choreography, where each service reacts to the previous service's events.

**Q72. What is a circuit breaker, and what are its three states?** *(Chapter 60)*

A circuit breaker wraps calls to a dependency and stops calling it when it is clearly failing, so your service fails fast instead of tying up threads waiting on timeouts. In the closed state, calls pass through and the breaker counts failures and slow calls. When the failure rate in a recent window crosses a threshold, it moves to open: calls are rejected immediately (or answered with a fallback, such as a cached estimate) without touching the dependency. After a waiting period it moves to half-open and lets a few trial calls through; if they succeed it closes again, and if they fail it opens again. **The breaker protects your own service's resources and gives the failing dependency room to recover** instead of being hammered by traffic it cannot serve. Resilience4j is the usual implementation in Spring Boot.

**Q73. What is exponential backoff with jitter, and why is the jitter necessary?** *(Chapter 61)*

Exponential backoff means waiting longer after each failed attempt before retrying: for example 100 ms, 200 ms, 400 ms, 800 ms, up to a cap. It gives a struggling dependency progressively more breathing room instead of a constant stream of retries. Jitter adds randomness to each wait. **Without jitter, every client that failed at the same moment retries at the same moment,** so the retries arrive as synchronised waves that hit the recovering service just as hard as the original spike, again and again. With "full jitter", each wait is a random value between zero and the exponential delay, which spreads the retries out evenly in time. The AWS Architecture Blog's analysis of backoff and jitter is the standard reference, and it showed that adding jitter substantially reduces both total work and completion time.

**Q74. How can retries make an outage worse?** *(Chapter 61)*

Retries multiply load exactly when the system can least afford it. If a dependency is failing because it is overloaded, every retry is another request on an overloaded service. Worse, retries stack across layers: if the gateway retries 3 times, the tracking service retries 3 times, and its database client retries 3 times, one user request can become 27 attempts at the bottom of the stack. **That is a retry storm, and it can keep a service down long after the original cause has gone.** The defences are to retry at one layer only, use backoff with jitter, cap attempts, apply a retry budget (for example, retries may not exceed 10% of normal traffic), never retry errors that will not succeed on repetition (such as a 400 or a validation failure), and only retry operations that are idempotent.

**Q75. What is rate limiting, and what should a rate-limited client receive?** *(Chapter 62)*

Rate limiting caps how many requests a client may make in a period, so that one client's bug or abuse cannot consume capacity everyone else needs. The tracking API might allow each business customer 100 requests per second with a short burst allowance, enforced at the gateway using an algorithm such as token bucket, with counts held in Redis so the limit is shared across instances. **A rejected request should receive HTTP 429 Too Many Requests with a `Retry-After` header saying when to try again.** Without `Retry-After`, most clients retry immediately and the rejections themselves become a load problem. Good APIs also return the remaining allowance on successful responses, so well-behaved clients can pace themselves and never hit the limit. Limits are keyed by API key or user, not just IP address.

## 134.10 Operations, Security and Protocols (Chapters 63 to 74)

**Q76. What is service discovery, and why is a hard-coded list of addresses not enough?** *(Chapter 63)*

Service discovery is how a service finds the current network addresses of the instances of another service. In a modern deployment, instances are created and destroyed constantly by autoscaling, deploys, and failures, and each gets a new address. A hard-coded list is wrong within minutes and sends traffic to dead instances. **Discovery uses a registry that instances register with on startup and are removed from when they stop or fail health checks,** and callers look up healthy instances from it. In Kubernetes this is built in: a Service has a stable DNS name and the platform keeps its endpoints current. Outside Kubernetes, tools such as Consul or Netflix's Eureka provide the registry, with either the client choosing an instance (client-side discovery) or a load balancer doing it (server-side discovery).

**Q77. What are the three main observability signals?** *(Chapter 64)*

Metrics are numeric measurements aggregated over time: request rate, error rate, latency percentiles, CPU, queue depth. They are cheap to store, ideal for dashboards and alerts, and answer "is something wrong, and since when?" Logs are timestamped records of individual events, ideally structured JSON with fields such as request ID and tracking code; they answer "what exactly happened to this request?" Traces record the path of one request through every service it touched, with timing for each step; they answer "where did the time go, and which service failed?" **Each signal answers a different question, and real investigations move between them:** an alert fires on a metric, a trace shows the slow service, and that service's logs show the cause. Observability is the ability to answer new questions about the system without shipping new code.

**Q78. In distributed tracing, what are a trace ID and a span?** *(Chapter 65)*

A trace represents one request's whole journey across services, identified by a trace ID generated at the edge. A span represents one unit of work within it, such as the gateway handling the request, the tracking service's method, or one database query, and records a start time, duration, the service name, attributes, and its parent span. **Spans with the same trace ID, linked by parent relationships, form a tree that shows exactly where time was spent.** To make this work, each service must propagate the trace context on every outgoing call, usually in the W3C `traceparent` HTTP header (or in Kafka message headers for asynchronous hops). OpenTelemetry provides the standard APIs and agents, and in Spring Boot most of the propagation is automatic once it is configured.

**Q79. What is the difference between authentication and authorization?** *(Chapter 66)*

Authentication establishes who is making the request: a user who logged in with a password and second factor, a business customer presenting an API key, or a service presenting a certificate. Authorization decides what that identity is allowed to do: may this customer view shipment `TRK12345`, may this warehouse operator cancel a booking? **Authentication answers "who are you?"; authorization answers "are you allowed to do this, to this resource?"** Mixing them up causes real vulnerabilities. The most common is checking that a request is authenticated but not that the user owns the object requested, so changing the ID in the URL reveals another customer's shipments (an insecure direct object reference). Authentication typically happens once at the edge; authorization must be checked for every action against every specific resource.

**Q80. What is a JWT, and is its content secret?** *(Chapter 67)*

A JSON Web Token is a compact token with three base64url-encoded parts separated by dots: a header (the signing algorithm), a payload of claims (such as subject `sub`, expiry `exp`, issuer `iss`, roles or scopes), and a signature. A service holding the issuer's public key or shared secret can verify the signature and trust the claims without calling the issuer, which is why JWTs suit stateless services. **The payload is encoded, not encrypted, so anyone holding the token can read it;** never put secrets or sensitive personal data in a standard signed JWT. Its weakness is revocation: a valid token remains valid until it expires, so access tokens are kept short-lived (minutes) and paired with refresh tokens that can be revoked centrally.

**Q81. What does HTTPS protect against, and what does it not?** *(Chapter 68)*

HTTPS is HTTP over TLS. It provides confidentiality (an observer on the network cannot read the request or response), integrity (they cannot modify it undetected), and server authentication (the certificate, signed by a trusted certificate authority, proves you are talking to the real `api.example.com` and not an impostor). **It protects data in transit between two endpoints, nothing more.** It does not protect data once it arrives: a vulnerable server, a compromised database, or a malicious insider still sees plaintext. It does not authenticate the client unless you use mutual TLS. And if TLS is terminated at the load balancer, traffic from there to the backends is unencrypted unless you re-encrypt it. Encryption at rest, access control, and secrets management address the rest.

**Q82. What makes an API RESTful, and which status codes should every engineer know?** *(Chapter 69)*

REST models the API as resources identified by URLs (`/shipments/TRK12345`, `/shipments/TRK12345/events`), manipulated with standard HTTP methods whose semantics are fixed (`GET` reads, `POST` creates, `PUT` replaces, `PATCH` modifies, `DELETE` removes), statelessly, with responses that declare their cacheability. **The point is that intermediaries and clients can understand requests without knowing your API,** so caches, proxies, and retry logic work correctly. The essential status codes: 200 OK, 201 Created, 204 No Content, 301 and 302 redirects, 304 Not Modified, 400 Bad Request, 401 Unauthorized (not authenticated), 403 Forbidden (authenticated but not allowed), 404 Not Found, 409 Conflict, 422 Unprocessable Content, 429 Too Many Requests, 500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable, and 504 Gateway Timeout. Returning 200 with an error message in the body breaks every client and monitor that relies on them.

**Q83. What is GraphQL, and what problem does it solve?** *(Chapter 71)*

GraphQL is a query language for APIs in which the client sends a query describing exactly the fields it wants, across related objects, and receives a response of exactly that shape from a single endpoint. A mobile tracking screen can ask for a shipment's status, the last three events, and the carrier's name in one request, while a web dashboard asks for a different set. **It solves over-fetching (REST endpoints returning far more than a screen needs) and under-fetching (needing several round trips to assemble one screen),** which matters most on slow mobile networks and when many different clients consume the same backend. The costs are server complexity: every query is different, so HTTP caching is harder, a naive implementation triggers N+1 database queries, and clients can write expensive queries that need depth and cost limits.

**Q84. What did HTTP/2 change compared with HTTP/1.1?** *(Chapter 72)*

HTTP/1.1 handles one request at a time per connection: a second request must wait for the first response (head-of-line blocking), so browsers open around six connections per host and developers resorted to bundling and domain sharding. HTTP/2 introduced a binary framing layer that multiplexes many concurrent requests and responses as interleaved streams over a single TCP connection, plus header compression (HPACK) that removes the cost of repeating large headers such as cookies on every request. **The result is many parallel requests over one connection with far less overhead.** One problem remained: all streams share one TCP connection, so a single lost packet stalls every stream until it is retransmitted. HTTP/3 fixes that by running over QUIC on UDP, where each stream is recovered independently.

**Q85. How do polling, WebSockets, and Server-Sent Events differ for pushing live updates?** *(Chapters 73 and 74)*

Short polling has the client ask "anything new?" every few seconds; it is simple but wasteful and adds up to the polling interval of delay. Server-Sent Events keep one HTTP response open and let the server stream text events down it as they happen; it is one-directional (server to client), works over ordinary HTTP, and the browser reconnects automatically and resumes using `Last-Event-ID`. WebSockets upgrade an HTTP connection (status 101) into a persistent, full-duplex channel where both sides can send messages at any time. **For a tracking page that only receives status updates, SSE is usually the simplest correct choice; for chat or collaborative editing, where the client also sends frequently, WebSockets fit.** Both need infrastructure that tolerates many long-lived connections, which changes how you load balance and deploy.

## 134.11 Back of the Envelope Estimation (Chapters 75 to 79)

**Q86. The tracking platform has 10 million daily users, each making 20 requests a day. What is the average and peak QPS?** *(Chapters 75 and 76)*

Total requests per day: 10 million × 20 = 200 million. A day has 86,400 seconds, which rounds to 100,000 (10^5) for mental arithmetic. Average QPS ≈ 200,000,000 / 100,000 = 2,000 requests per second (the exact figure is about 2,315). Traffic is not flat: it concentrates in business hours and spikes around delivery windows, so apply a peak factor, typically 2 to 3 for consumer traffic and sometimes much more for event-driven spikes. **Peak ≈ 2,300 × 3 ≈ 7,000 requests per second, and you size for peak, not average.** The rounding is deliberate: estimation is about getting the order of magnitude right quickly enough to make a decision, such as "one database can handle the writes, but reads need a cache", not about precision.

**Q87. Each shipment produces 15 tracking events of about 500 bytes, and 5 million shipments are created per day. How much storage does a year need?** *(Chapter 77)*

Per day: 5,000,000 × 15 = 75 million events; 75,000,000 × 500 bytes = 37.5 GB of raw data. Per year: 37.5 GB × 365 ≈ 13.7 TB. **Raw data is only the start.** Indexes on the events table typically add a substantial fraction on top, say 30% to 50%, giving about 18 to 20 TB. Replication multiplies it: a primary plus two replicas holds three copies, about 55 to 60 TB in total across machines. Add backups and some headroom for growth. The conclusion this supports is architectural: a single PostgreSQL server can hold one year but not five comfortably, so plan time-based partitioning, archiving old events to cheaper object storage, or a store designed for this volume.

**Q88. At peak the tracking API serves 7,000 requests per second with an average response of 2 KB. What bandwidth does that need?** *(Chapter 79)*

Bandwidth = requests per second × bytes per response. 7,000 × 2 KB = 14,000 KB/s, about 14 MB/s. Networks are quoted in bits, so multiply by 8: about 112 Mbps of egress. **That is modest for a datacenter, which tells you bandwidth is not this system's bottleneck.** The same method applied to delivery proof photos gives a very different answer: if 5 million deliveries a day each upload a 300 KB photo, that is 1.5 TB per day, about 17 MB/s on average or roughly 140 Mbps, with peaks several times higher, and serving those photos back to customers is the kind of egress that belongs on a CDN. Bandwidth estimates matter most for media, and they also drive cloud cost, since egress is billed.

**Q89. How do you estimate how much memory a cache needs?** *(Chapter 78)*

Start from the working set: the data that is read often enough to be worth caching. For tracking, that is shipments currently in transit. With 5 million new shipments a day and about 4 days in transit, around 20 million shipments are active. Not all are hot; applying a rough 80/20 rule, caching the most-read 20% (4 million) captures most reads. At about 1 KB per cached shipment summary, that is 4 GB. **Then add overhead:** Redis keys, pointers, and allocator fragmentation can add roughly 30% to 100% over raw value size depending on the data, and replicas double the total. So plan for roughly 8 to 16 GB across primaries and replicas, then validate by measuring the real hit ratio after launch and resizing.

## 134.12 Low Level Design (Chapters 80 to 96)

**Q90. What are the four pillars of object-oriented programming?** *(Chapter 80)*

Encapsulation: an object hides its internal state and exposes behaviour, so a `Shipment` offers `markDelivered()` rather than letting callers set its `status` field to anything, which lets it enforce rules such as "cannot deliver a cancelled shipment". Abstraction: callers depend on what something does, not how; a `CarrierClient` interface hides whether the carrier is called over REST or SOAP. Inheritance: a class can extend another to reuse and specialise behaviour. Polymorphism: code written against a type works with any implementation of it, so a `PricingStrategy` can be standard or express without the caller changing. **In practice, encapsulation and polymorphism through interfaces do most of the useful work,** and inheritance is used sparingly because deep hierarchies couple classes tightly and are hard to change.

**Q91. State the five SOLID principles in one sentence each.** *(Chapter 81)*

Single Responsibility: a class should have one reason to change, so pricing rules and email formatting do not live in the same class. Open/Closed: you should be able to add behaviour by adding code (a new `PricingStrategy` implementation) rather than editing existing, tested code. Liskov Substitution: any subtype must be usable wherever its parent type is expected without breaking the caller's assumptions. Interface Segregation: clients should not be forced to depend on methods they do not use, so prefer several small interfaces to one large one. Dependency Inversion: high-level policy should depend on abstractions, not on concrete low-level details, so the booking logic depends on a `PaymentGateway` interface rather than on a particular provider's SDK. **Together they aim at code where change is local and safe.**

**Q92. When would you use a Singleton, a Factory, and a Builder?** *(Chapter 82)*

A Singleton ensures one instance of a class, for shared resources such as a connection pool or a configuration registry; in Spring, beans are singletons by default and the container manages that, so hand-written singletons with static state are rarely needed and make testing harder. A Factory centralises the decision of which concrete class to create, for example returning the right `CarrierClient` implementation for a carrier code, so callers do not contain `if` chains over every carrier. A Builder constructs complex objects step by step with readable named settings, ideal for an object with many optional fields such as a `ShipmentRequest` with dimensions, insurance, and delivery instructions. **Each pattern exists to keep object creation from leaking complexity into the code that uses the objects.**

**Q93. What is the Strategy pattern? Give a tracking platform example.** *(Chapter 83)*

The Strategy pattern defines a family of interchangeable algorithms behind one interface and lets the caller choose one at runtime without knowing its details. For delivery pricing, a `PricingStrategy` interface with a method `Money price(Shipment s)` can have `StandardPricing`, `ExpressPricing`, and `ContractPricing` implementations. The booking service receives the right strategy (from a factory, or as a map of Spring beans keyed by service level) and calls `price`. **Adding a new pricing scheme means adding a class, not editing a growing `switch` statement in the booking service,** which is the Open/Closed principle in action. Each strategy is also small and testable in isolation. The pattern appears throughout the book's LLD case studies: parking fee calculation, elevator scheduling, and payment methods.

**Q94. In a parking lot design, what are the main classes and their responsibilities?** *(Chapter 87)*

`ParkingLot` is the top-level object holding the floors and the entry and exit gates. `ParkingFloor` holds a collection of `ParkingSpot`s. `ParkingSpot` has a type (compact, large, motorcycle, electric) and knows whether it is free. `Vehicle` has a type and a licence plate, and a rule maps vehicle types to the spot types they fit. `Ticket` records the vehicle, the spot, and the entry time. `EntryGate` finds and assigns a suitable spot and issues a ticket; `ExitGate` computes the fee and takes payment. Fee calculation is a strategy (hourly, flat, weekend) and payment is behind an interface. **The hard part is not the classes but concurrency:** two entry gates must never assign the same spot, so spot assignment must be atomic, whether by locking or a conditional update of the spot's status.

## 134.13 Interviews and Case Studies (Chapters 97 to 129)

**Q95. What are the steps of a system design interview?** *(Chapters 97 to 101)*

First, clarify functional and non-functional requirements and agree what is out of scope. Second, estimate scale (users, QPS, storage, bandwidth) roughly, to find what will be hard. Third, define the API and the data model. Fourth, draw a high level design that satisfies the requirements end to end, simply. Fifth, deep dive into the two or three hardest parts, which your estimates and requirements will have revealed (for a URL shortener, ID generation and the read path; for chat, delivery and presence). Sixth, address reliability, failure handling, and security. Finally, summarise the trade-offs you made and what you would improve with more time. **The interviewer is assessing your reasoning and prioritisation, not whether you reproduce a known design,** so say why at every step.

**Q96. How does a URL shortener turn an ID into a short code, and how long must the code be?** *(Chapter 102)*

A common approach assigns each new URL a unique integer and encodes it in base 62, using the characters `a` to `z`, `A` to `Z`, and `0` to `9`. Each character carries 62 possibilities, so a code of length n can represent 62^n URLs: 6 characters give about 56.8 billion, 7 characters about 3.5 trillion. **If the service creates 100 million URLs a month, that is 1.2 billion a year, so 7 characters last for thousands of years and even 6 last for decades.** The alternative is generating random codes and checking for collisions, which avoids sequential codes that let anyone enumerate every link. Sequential IDs can be scrambled before encoding to hide the order. Either way, the code must be unique, which the database enforces with a unique constraint.

**Q97. Should a URL shortener redirect with 301 or 302?** *(Chapter 102)*

A 301 Moved Permanently tells browsers and intermediaries the mapping will never change, so they may cache it and go straight to the destination on later clicks without contacting the shortener. That reduces load and latency. A 302 Found (or 307) is a temporary redirect, so the browser asks the shortener every time. **The choice is a trade-off between load and visibility:** with 301 the service loses sight of repeat clicks, which breaks click analytics, and it cannot change or disable a link for users who have cached it. Services that sell analytics, or need to block a link that turns out to be malicious, usually prefer 302 for its control; a service that only cares about minimising load can use 301. Whichever you choose, say why.

**Q98. How does a chat system like WhatsApp deliver a message to a user who is offline?** *(Chapter 103)*

The sender's device sends the message over its persistent connection to a chat server, which acknowledges receipt (the single tick). The server looks up the recipient's connection; if the recipient is offline, the message is stored durably in a per-recipient queue on the server, and a push notification is sent through Apple's or Google's push service to wake the device. When the recipient reconnects, the server delivers all queued messages in order, the device acknowledges them (the double tick, relayed back to the sender), and the server can delete its copy. **The server acts as a store-and-forward relay: it holds messages only until delivery is confirmed.** Delivery must be at least once with client-side deduplication by message ID, because acknowledgements can be lost and messages resent.

**Q99. What is the difference between fan-out on write and fan-out on read for a news feed?** *(Chapter 105)*

Fan-out on write (push) means that when a user posts, the system immediately inserts the post into the precomputed feed of every follower, typically a list in a cache. Reading a feed is then one fast lookup. Fan-out on read (pull) means posts are stored only once, with the author, and a reader's feed is assembled at read time by fetching recent posts from everyone they follow and merging them. **Push makes reads cheap and writes expensive; pull makes writes cheap and reads expensive.** Push breaks down for accounts with millions of followers, where one post triggers millions of writes, and pull breaks down for users who follow thousands of accounts. Large systems use a hybrid: push for ordinary accounts, pull for celebrity accounts, merged at read time, which is how Twitter has publicly described its timeline design.

**Q100. Why does a video platform transcode each upload into many versions?** *(Chapters 106 and 108)*

Viewers have very different devices and networks: a phone on a weak mobile connection cannot play a 4K stream, and a television on fibre should not get 360p. So each upload is transcoded into a ladder of renditions (for example 240p up to 4K, at several bitrates, sometimes in several codecs) and each rendition is cut into short segments of a few seconds, described by a manifest (HLS or MPEG-DASH). **The player then uses adaptive bitrate streaming: it measures throughput and buffer level and picks the rendition for each next segment,** switching quality smoothly instead of stalling. Transcoding is expensive and parallelised across many machines by splitting the video into chunks, and the segments are served from CDN caches near viewers, which is where almost all the bandwidth is delivered.

---

**Next chapter: Chapter 135, One Hundred Intermediate Questions.** The same book, one level deeper: questions that ask you to compare designs, work through a calculation, find the race condition, or choose between two reasonable options and defend the choice.
