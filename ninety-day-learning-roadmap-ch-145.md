# Chapter 145: Ninety-Day Learning Roadmap

This chapter turns the book into a schedule. It assigns every chapter to a specific day across thirteen weeks, says what to produce each day, and sets a milestone at the end of each week that tells you whether you are ready to move on. It assumes the reader described in the README: one to three years of engineering experience, comfortable with Java and SQL, never having studied distributed systems properly. It assumes about ninety minutes on weekdays and three to four hours on weekend days, roughly twelve to fourteen hours a week and about 170 hours in total. **Follow it in order the first time.** Chapters 1 to 20 establish vocabulary everything else uses, and the case studies in weeks 10 to 12 only make sense once the mechanisms are familiar. If you are preparing for an interview on a shorter timeline, Section 145.17 gives a compressed thirty-day version; if you are already experienced, it shows which weeks to skim. Throughout, you will build one design document for the book's running system, the logistics tracking platform, so that by day 90 you have not only read about design but produced one, decision by decision.

## 145.1 How the Roadmap Works

### 145.1.1 The daily loop

**Reading a chapter is the least valuable part of studying it.** Every chapter in this book ends with the same four sections because they are the parts that build skill: Quick Revision Notes (17), Mini Quiz (18), and Hands-on Exercise (19), with Summary (16) as the bridge. The daily loop uses them in a fixed order.

```mermaid
flowchart LR
    R["1. READ<br/>sections 1 to 16"] --> C["2. RECALL<br/>close the book, write the<br/>revision notes from memory"]
    C --> Q["3. QUIZ<br/>answer section 18<br/>before reading the answers"]
    Q --> D["4. DO<br/>one part of section 19"]
    D --> V["5. REVIEW<br/>yesterday's and last<br/>week's notes, 10 minutes"]
    V --> R
```

```
  1. READ     sections 1 to 16                      ~40 to 50 min
  2. RECALL   close the book; write the 17 notes    ~10 min
              from memory; compare; mark the gaps
  3. QUIZ     answer section 18 aloud or on paper   ~10 min
              BEFORE reading the answers
  4. DO       one part of section 19                ~20 to 30 min
  5. REVIEW   re-read yesterday's and last week's   ~10 min
              recall sheets, gaps first
```

**Step 2 is the one people skip and the one that matters most.** Writing the revision notes from memory, then comparing them against section 17, shows you exactly what you did not absorb. The act of retrieval is what fixes material in memory; re-reading produces familiarity, which feels like learning and is not.

### 145.1.2 Four kinds of day

| Day type | When | What you do |
|---|---|---|
| **Learn** | Most weekdays | The daily loop on one or two chapters |
| **Build** | Most Saturdays | The weekend's hands-on work and the next section of the tracking platform design document |
| **Review** | Most Sundays | Spaced review of the week, practice questions, the weekly milestone check |
| **Mock** | From week 10 | A timed forty-five minute design, alone or with a partner, graded with Chapter 143's scorecard |

### 145.1.3 Spaced review

Each chapter is reviewed three times after you first study it: **the next day** (in the daily loop's review step), **at the end of the week** (on Review day), and **about a month later** (in the scheduled review blocks of weeks 5, 9, and 13). Each review is short: re-read your recall sheet, re-answer the mini quiz questions you got wrong, and redraw one diagram from memory.

### 145.1.4 The capstone: the tracking platform design document

Keep one document, started on day 6 and extended every Saturday. By day 90 it is a complete design for the tracking platform: requirements, estimates, APIs, data model, architecture, data flows, consistency decisions, caching, messaging, failure handling, security, observability, and trade-offs. **It is the evidence that you can design, not merely recall,** and it is the single most useful thing to bring to mind in an interview when asked "tell me about a system you designed".

### 145.1.5 What to have ready

- A notebook or folder of **recall sheets**, one per chapter.
- A drawing tool you will also use in interviews (a whiteboard, Excalidraw, or whatever your target company uses).
- Java 21, Spring Boot, Docker, and Docker Compose for the hands-on exercises, with PostgreSQL, Redis, and Kafka images.
- From week 9, a practice partner for mock interviews, ideally someone also preparing so you can swap roles.

## 145.2 The Thirteen Weeks at a Glance

```mermaid
flowchart LR
    P1["PHASE 1<br/>Foundations<br/>Weeks 1 to 3<br/>Ch 1 to 32"] --> P2["PHASE 2<br/>Data and<br/>distributed systems<br/>Weeks 4 to 6<br/>Ch 33 to 62"]
    P2 --> P3["PHASE 3<br/>Platform, protocols,<br/>estimation, LLD<br/>Weeks 7 to 9<br/>Ch 63 to 96"]
    P3 --> P4["PHASE 4<br/>Interview method and<br/>case studies<br/>Weeks 10 to 12<br/>Ch 97 to 129"]
    P4 --> P5["PHASE 5<br/>Consolidation<br/>Week 13<br/>Ch 130 to 145"]
```

| Week | Days | Phase | Chapters | Milestone at the end of the week |
|---|---|---|---|---|
| 1 | 1 to 7 | Foundations | 1 to 8 | Explain HLD vs LLD; write functional and non-functional requirements with numbers |
| 2 | 8 to 14 | Foundations | 9 to 20 | Explain CAP, PACELC, ACID, BASE; make any operation idempotent |
| 3 | 15 to 21 | Foundations | 21 to 32 | Draw a request from browser to service through DNS, CDN, LB, gateway |
| 4 | 22 to 28 | Data | 33 to 43 | Design a cache with invalidation; index a schema; choose a shard key |
| 5 | 29 to 35 | Data | 44 to 52 | Explain every replication model; design failover without split brain |
| 6 | 36 to 42 | Messaging and resilience | 53 to 62 | Choose Kafka or RabbitMQ with reasons; design a saga; set retries and limits |
| 7 | 43 to 49 | Platform and protocols | 63 to 74 | Instrument a service; secure it with OAuth2; choose REST, gRPC, or GraphQL |
| 8 | 50 to 56 | Estimation and LLD foundations | 75 to 86 | Estimate any system in five minutes; apply SOLID and patterns |
| 9 | 57 to 63 | LLD case studies | 87 to 96 | Produce a class design with working core code in forty-five minutes |
| 10 | 64 to 70 | Interview method | 97 to 104 | Run the full five-phase method in forty-five minutes |
| 11 | 71 to 77 | Case studies | 105 to 115 | Design a feed, a video platform, and a file sync service unaided |
| 12 | 78 to 84 | Case studies | 116 to 129 | Design a booking, payment, or real-time system unaided |
| 13 | 85 to 90 | Consolidation | 130 to 145 | Score 30 or more on Chapter 143's scorecard in two consecutive mocks |

```
 WEEK  1   2   3 | 4   5   6 | 7   8   9 | 10  11  12 | 13
       FOUNDATIONS | DATA AND  | PLATFORM, | INTERVIEW  | CONSOLIDATE
       Ch 1 to 32  | DISTRIB.  | PROTOCOLS,| METHOD AND | Ch 130 to 145
                   | Ch 33 to  | ESTIMATION| CASE       | + mocks
                   | 62        | LLD       | STUDIES    |
                   |           | Ch 63-96  | Ch 97-129  |
 mocks:                                    ^ from day 66, two or three a week
 spaced review blocks:           wk 5      wk 9          wk 13
 capstone document:  started day 6, extended every Saturday, finished day 89
```

**Practice questions run alongside.** From week 2, spend twenty minutes of each Review day on the questions in Chapters 134 to 137 that cover the week's topics: Chapter 134 (beginner) in weeks 2 to 6, Chapter 135 (intermediate) in weeks 7 to 10, Chapter 136 (advanced) in weeks 11 and 12, and Chapter 137 (FAANG style) in week 13. Answer each in writing before reading the worked answer.

## 145.3 Week 1: What System Design Is, and Requirements (Days 1 to 7)

**Goal.** Build the vocabulary the rest of the book uses, and learn to turn a vague request into requirements with numbers. Everything in later weeks is justified by requirements, so this week's skill is used every day afterwards.

| Day | Chapters | Focus | Output |
|---|---|---|---|
| 1 | 1 What Is System Design? | The fixed vocabulary: client, instance, service, request path, state, SPOF, fan-out | Recall sheet; list every SPOF in a system you have worked on |
| 2 | 2 High Level Design | Components, data flow, why diagrams need arrows | Draw the HLD of a system you know, with numbered flows |
| 3 | 3 Low Level Design; 4 HLD vs LLD | Where one ends and the other begins | Write one paragraph on which decisions in your current codebase are HLD and which LLD |
| 4 | 5 Functional Requirements | Turning a vague prompt into prioritised use cases | Functional requirements for the tracking platform: three core, the rest out of scope |
| 5 | 6 Non-Functional Requirements | Numbers for scale, latency, availability, durability, consistency | NFRs for the tracking platform, each with a number |
| 6 | 7 Latency | Percentiles, tail latency, the latency table | **Build:** start the capstone document: problem, users, FRs, NFRs |
| 7 | 8 Throughput | Little's law, queueing, admission control | **Review:** recall sheets 1 to 8; redraw Chapter 2's diagram from memory |

**Exercises.** Day 6: run Chapter 7's section 19 Part 1 (measure p50 versus p99 for a real endpoint) and record the gap. Day 7: Chapter 8's Little's law exercise with your own service's numbers.

**Milestone check.** You can, without notes: define the eight Chapter 1 terms; say why averages hide latency problems; take "design a parcel tracking system" and produce three functional and five non-functional requirements with numbers in under five minutes.

## 145.4 Week 2: The Non-Functional Properties and Consistency (Days 8 to 14)

**Goal.** Understand the properties that make a system distributed: scaling, availability, reliability, durability, fault tolerance, and the consistency models that trade against them. This is the most concept-dense week in the plan.

| Day | Chapters | Focus | Output |
|---|---|---|---|
| 8 | 9 Scalability | Scaling dimensions, bottlenecks, Amdahl's law | Identify the first bottleneck in your capstone design |
| 9 | 10 Availability; 11 Reliability | Nines, SLOs, error budgets; correctness over time | Availability budget for the tracking API: allowed downtime per month |
| 10 | 12 Durability; 13 Fault Tolerance | WAL, replication, backups; redundancy and graceful degradation | List each tracking platform datum and whether it can be rebuilt |
| 11 | 14 CAP Theorem; 15 PACELC | What partitions force; latency versus consistency without them | Classify each tracking platform operation as CP or AP, with reasons |
| 12 | 16 ACID; 17 BASE | Isolation levels and anomalies; the BASE alternative | Reproduce a lost update and a write skew in PostgreSQL (Chapter 16, section 19) |
| 13 | 18 Eventual Consistency; 19 Strong Consistency | Session guarantees; linearizability and its cost | **Build:** capstone: consistency decision per operation |
| 14 | 20 Idempotency | Idempotency keys, deduplication, safe retries | **Review:** recall sheets 9 to 20; 20 questions from Chapter 134 |

**Exercises.** Day 12 is the most important hands-on day of the first month: seeing an isolation anomaly happen in a real database makes the theory permanent. Day 14: implement an idempotency key filter in Spring Boot (Chapter 20, section 19).

**Milestone check.** You can explain, with an example from the tracking platform: why CAP is a choice only during a partition; which isolation level prevents which anomaly; how an idempotency key makes a payment retry safe; and why "eventually consistent" says nothing about how long.

## 145.5 Week 3: Scaling, Architecture, and the Network Edge (Days 15 to 21)

**Goal.** Learn how systems grow from one server to a fleet, how services are divided, and every component between a user's browser and your code.

| Day | Chapters | Focus | Output |
|---|---|---|---|
| 15 | 21 Horizontal Scaling; 22 Vertical Scaling | Scale out versus up, and when each is right | Decide which tracking services scale out and which up |
| 16 | 23 Stateless Services; 24 Stateful Services | Externalising state; when state must live in the service | Find every piece of in-memory state in a service you own |
| 17 | 25 Monolith; 26 Microservices | Modular monoliths, service boundaries, Conway's law | Draw the tracking platform as a modular monolith and as services; list the costs |
| 18 | 27 Service Mesh; 28 API Gateway | Sidecars and mTLS; the edge for external clients | Decide whether the tracking platform needs either, with reasons |
| 19 | 29 Reverse Proxy; 30 Load Balancer | L4 versus L7, algorithms, health checks | Configure NGINX in front of two Spring Boot instances (Chapter 30, section 19) |
| 20 | 31 DNS; 32 CDN | Resolution, TTLs, GeoDNS; edge caching and purging | **Build:** capstone: the request path from browser to service, Mermaid and ASCII |
| 21 | Review | Spaced review of weeks 1 to 3 | Recall sheets 21 to 32; redraw the full request path from memory; 20 Chapter 134 questions |

**Milestone check.** Without notes, draw and narrate a request for the public tracking page from DNS lookup to database and back, naming what each component does and what happens when it fails. Explain why sticky sessions are a workaround rather than a design.

## 145.6 Week 4: Caching and the Data Layer (Days 22 to 28)

**Goal.** Master the two places most designs succeed or fail: the cache and the database. This week covers caching, the relational and non-relational models, indexing, and how data is split.

| Day | Chapters | Focus | Output |
|---|---|---|---|
| 22 | 33 Caching | Hit ratio as a design input, patterns, stampedes | Estimate the tracking page's hit ratio and the database load it implies |
| 23 | 34 Cache Invalidation | TTLs, delete-on-write, versioning, the race conditions | Write the invalidation rule for each cached tracking entity |
| 24 | 35 Redis; 36 Memcached | Data structures, persistence, clustering; when Memcached wins | Implement cache-aside with Redis and request coalescing in Spring Boot |
| 25 | 37 SQL; 38 NoSQL | Relational modelling; key-value, document, wide-column, graph | Model shipments relationally and as a wide-column table; compare queries |
| 26 | 39 Database Indexing; 40 Query Optimization | B-trees, composite and covering indexes; EXPLAIN | Run EXPLAIN ANALYZE before and after adding the right composite index |
| 27 | 41 Replication; 42 Sharding; 43 Partitioning | Why copies, why splits, choosing keys | **Build:** capstone: data model, indexes, cache design, partitioning plan |
| 28 | Review | Spaced review of week 4 | Recall sheets 33 to 43; 20 Chapter 134 questions |

**Milestone check.** You can design the tracking platform's caching layer end to end (pattern, keys, TTLs, invalidation, stampede protection, expected hit ratio), justify every index in its schema with the query it serves, and explain why a timestamp is a bad shard key.

## 145.7 Week 5: Replication, Failover, and Coordination (Days 29 to 35)

**Goal.** Understand how copies of data are kept in step, what happens when the leader dies, and the primitives distributed systems use to coordinate. This is where systems get subtle, so the pace is a little slower.

| Day | Chapters | Focus | Output |
|---|---|---|---|
| 29 | 44 Leader-Follower Replication | Synchronous, asynchronous, semi-synchronous; lag | Set up PostgreSQL streaming replication in Docker Compose and measure lag |
| 30 | 45 Multi-Leader Replication | Conflicts, LWW, CRDTs, logical clocks | Write down which tracking data could safely be multi-leader |
| 31 | 46 Leaderless Databases | Quorums, read repair, hinted handoff, tombstones | Work through W + R > N for N = 3 and 5 with failures |
| 32 | 47 Read Replicas; 48 Database Failover | Read-your-writes routing; detection, promotion, split brain | Kill the primary from Day 29's setup and promote a replica; note what was lost |
| 33 | 49 Bloom Filters; 50 Consistent Hashing | Probabilistic membership; minimal remapping | Implement consistent hashing with virtual nodes and measure key movement |
| 34 | 51 Distributed Locks; 52 Distributed Transactions | Leases and fencing; 2PC and why it blocks | **Build:** capstone: replication topology, failover plan, RPO and RTO |
| 35 | Review block 1 | Spaced review of weeks 1 to 4 (the one-month review) | Re-answer every mini quiz question you got wrong in weeks 1 to 4 |

**Milestone check.** You can explain how a failover can lose acknowledged writes and how to prevent it; why a Redis lock without a fencing token is unsafe for correctness; and why consistent hashing moves only about 1/N of keys.

## 145.8 Week 6: Messaging, Events, and Resilience (Days 36 to 42)

**Goal.** Learn how services communicate asynchronously and how systems survive failing dependencies. By the end of this week you have covered all of Part 1's core.

| Day | Chapters | Focus | Output |
|---|---|---|---|
| 36 | 53 Kafka | The log, partitions, consumer groups, ordering, replay | Run Kafka locally; produce scan events keyed by tracking code; consume with two groups |
| 37 | 54 RabbitMQ; 55 Pub/Sub | Exchanges and routing; fan-out models | Decide for each tracking platform flow: queue or log, with reasons |
| 38 | 56 Event Driven Architecture | Events vs commands, the outbox, CDC | Implement the transactional outbox for `ShipmentCreated` |
| 39 | 57 CQRS; 58 Event Sourcing | Separate read models; events as the source of truth | Build a tracking history projection from scan events |
| 40 | 59 Saga Pattern | Orchestration vs choreography; compensation | Design the booking saga: reserve capacity, charge, assign warehouse, with compensations |
| 41 | 60 Circuit Breaker; 61 Retry Patterns; 62 Rate Limiting | Fail fast; backoff with jitter; per-client limits | **Build:** capstone: event flows, saga, timeouts, retries, breakers, rate limits |
| 42 | Review | Spaced review of weeks 5 and 6 | Recall sheets 44 to 62; 20 Chapter 134 questions; redraw the event flow from memory |

**Milestone check.** You can say when to use Kafka and when RabbitMQ in one sentence each; design a saga with compensations for every step; explain how retries without jitter cause retry storms; and implement a token bucket in Redis.

**Halfway check.** At the end of week 6 you have covered the mechanisms most interviews probe. If you cannot yet explain the Quick Revision Notes of Chapters 14, 20, 33, 42, 53, and 59 from memory, spend an extra two or three days here before continuing. The later weeks build on them directly.

## 145.9 Week 7: Discovery, Observability, Security, and Protocols (Days 43 to 49)

**Goal.** Complete the fundamentals: how services find each other, how you see inside a running system, how it is secured, and the protocols that carry its traffic.

| Day | Chapters | Focus | Output |
|---|---|---|---|
| 43 | 63 Service Discovery; 64 Observability | Registries and health; metrics, logs, cardinality | Add Micrometer metrics to a Spring Boot service and scrape them with Prometheus |
| 44 | 65 Distributed Tracing | Spans, propagation, sampling | Trace a request across two services with OpenTelemetry and view it in Jaeger |
| 45 | 66 Authentication and Authorization; 67 OAuth2 and JWT | Who you are versus what you may do; tokens and flows | Secure an endpoint with Spring Security as an OAuth2 resource server validating JWTs |
| 46 | 68 Transport Security and Encryption | TLS, mTLS, encryption at rest, envelope encryption | Write the tracking platform's security section: authn, authz, TLS, secrets, keys |
| 47 | 69 REST; 70 gRPC; 71 GraphQL | Resource design; RPC contracts; client-shaped queries | Design the public tracking API in REST and the internal one in gRPC (`.proto`) |
| 48 | 72 HTTP Protocol Family; 73 WebSockets; 74 Server Sent Events | Head-of-line blocking twice; real-time push | **Build:** capstone: APIs, live tracking updates via SSE, observability plan |
| 49 | Review | Spaced review of weeks 6 and 7 | Recall sheets 63 to 74; 20 Chapter 135 questions |

**Milestone check.** You can explain the difference between authentication and authorisation with a tracking platform example; draw the OAuth2 authorisation code flow with PKCE; choose between REST, gRPC, GraphQL, WebSockets, and SSE for five given scenarios; and say why a metric labelled by tracking code is a mistake.

**End of Part 1.** You have now covered all 74 fundamentals chapters. The capstone document should contain every section except estimates, LLD, and trade-offs.

## 145.10 Week 8: Estimation and Low Level Design Foundations (Days 50 to 56)

**Goal.** Learn to size a system with arithmetic you can do on a whiteboard, then switch scale entirely to object-oriented design.

| Day | Chapters | Focus | Output |
|---|---|---|---|
| 50 | 75 Capacity Planning and Traffic Estimation; 76 QPS and the Read Write Ratio | From DAU to QPS, peak factors, growth | Estimate tracking platform QPS, average and peak, read and write |
| 51 | 77 Storage and Database Sizing; 78 Memory, Cache Sizing, and CPU; 79 Bandwidth | Bytes per record, replication overhead, working sets, egress | **Five-minute drill:** estimate storage, cache size, and bandwidth for the tracking platform, timed |
| 52 | 80 Object-Oriented Programming; 81 SOLID Principles | Encapsulation and polymorphism; the five principles | Refactor a class from your own codebase that violates SRP |
| 53 | 82 Creational Patterns; 83 Behavioural Patterns | Singleton, Factory, Builder; Observer, Strategy | Implement carrier pricing as a Strategy with a Factory selecting it |
| 54 | 84 Structural Patterns; 85 Repository and Dependency Injection | Decorator, Adapter, Facade, Proxy; persistence and wiring | Wrap a carrier API with an Adapter and add caching with a Decorator |
| 55 | 86 UML for Engineers | Class, sequence, and ER diagrams | **Build:** capstone: estimates section, and a class diagram of the booking service |
| 56 | Review | Spaced review of weeks 7 and 8 | Two more timed estimation drills on unfamiliar systems (a photo app, a ride app); 20 Chapter 135 questions |

**Milestone check.** In five minutes, without a calculator, you can estimate QPS, storage per year, cache size, and egress bandwidth for an unfamiliar system, and say which number drives which decision. You can name the SOLID principle each of your Day 52 changes applied.

## 145.11 Week 9: Low Level Design Case Studies (Days 57 to 63)

**Goal.** Practise producing a complete object model with working core code under time pressure. Ten case studies in seven days, so each day pairs a **deep** study (do the section 19 exercise fully) with a **timed** one (attempt the design yourself in forty-five minutes before reading the chapter).

| Day | Deep | Timed attempt first, then read | Output |
|---|---|---|---|
| 57 | 87 Parking Lot | | Full class design and `park`/`unpark` with thread safety |
| 58 | 88 ATM | 90 Library Management | ATM state handling; your library design compared with the chapter's |
| 59 | 89 Hotel Booking | 91 BookMyShow | Concurrency on room and seat allocation, side by side |
| 60 | 94 Elevator | 95 Vending Machine | Scheduling strategy; State pattern for the vending machine |
| 61 | 96 Food Delivery | 93 Snake Game | Order state machine; game loop design |
| 62 | 92 Chess | | Move validation with polymorphism; **Build:** capstone LLD section for the booking service |
| 63 | Review block 2 | | The one-month review of weeks 5 to 8; one timed LLD attempt on a new problem (a rate limiter library or a cache with LRU eviction) |

**Milestone check.** In forty-five minutes you can take an LLD prompt you have not seen, clarify requirements, produce a class diagram, apply patterns only where their problem exists, handle concurrency on shared state, and write working core methods. Grade yourself on Chapter 143's Section 143.12.

## 145.12 Week 10: The Interview Method and First Case Studies (Days 64 to 70)

**Goal.** Learn the five-phase interview framework and apply it immediately. **Mock interviews start this week** and continue to the end.

| Day | Chapters | Focus | Output |
|---|---|---|---|
| 64 | 97 The Framework and Clarifying Requirements | The forty-five minute shape; questions that change the architecture | Write your own clarification checklist, ten questions maximum |
| 65 | 98 API and Database Design in an Interview; 99 High Level Design, Caching, and Scaling | Concrete endpoints; access patterns first; flows not boxes | Apply phases 1 to 3 to the tracking platform in twenty-five minutes, timed |
| 66 | 100 Reliability, Failure Handling, and Security; 101 Trade-offs and Future Improvements | Per-dependency failure behaviour; naming costs; the summary | **Mock 1:** a full forty-five minute design of the tracking platform, recorded |
| 67 | 102 URL Shortener | Key generation, redirects, caching, analytics | Timed attempt first, then read; compare decisions |
| 68 | 103 WhatsApp | Connections, delivery, ordering, offline storage, end-to-end encryption | Draw the message delivery flow for an offline recipient from memory |
| 69 | 104 Instagram | Media upload, feed generation, storage tiers | **Build:** capstone: trade-offs and future improvements section |
| 70 | Review and mock | Watch Mock 1's recording; score it with Chapter 143's scorecard | **Mock 2:** URL shortener with a twist chosen by your partner |

**Milestone check.** You can run all five phases in forty-five minutes with a summary delivered before time runs out. Your scorecard total for Mock 2 is higher than for Mock 1, and you know which rows dragged it down.

## 145.13 Week 11: Case Studies, Content and Collaboration (Days 71 to 77)

**Goal.** Build a library of designs whose decisions you understand, not whose diagrams you remember. For each case study, write a **decision sheet**: the three requirements that drove the design, the two or three hard problems, how each was solved, and what would change if one requirement were different.

| Day | Chapters | Focus | Output |
|---|---|---|---|
| 71 | 105 News Feed: Facebook and Twitter Timeline | Fan-out on write versus read; the celebrity problem | Decision sheet; timed attempt first |
| 72 | 106 YouTube; 107 Netflix | Upload and transcoding pipeline; recommendation and delivery | Decision sheets for both |
| 73 | 108 Video Streaming Infrastructure | Adaptive bitrate, CDNs, edge appliances | **Mock 3:** a video platform, partner chooses the twist |
| 74 | 109 Google Drive and Dropbox; 110 Distributed File Storage | Chunking, deduplication, sync conflicts; metadata versus data | Decision sheets; draw the sync flow for a conflicting edit |
| 75 | 111 Gmail; 112 Slack | Storage and search per mailbox; channels, presence, fan-out | Decision sheets for both |
| 76 | 113 Reddit; 114 Bluesky and Federated Social; 115 Spotify | Voting and ranking; federation; catalogue and playback | **Build:** add a "how the case studies changed my capstone" section |
| 77 | Review and mock | Spaced review of weeks 10 and 11; 20 Chapter 136 questions | **Mock 4:** file sync or chat, timed |

**Milestone check.** Given any of this week's systems with a twist ("Slack, but messages must be retained for seven years for compliance"), you can say within two minutes which parts of the standard design change and why.

## 145.14 Week 12: Case Studies, Transactions, Geography, and Real Time (Days 78 to 84)

**Goal.** Cover the systems where correctness under concurrency, location, and real-time interaction dominate. These are the case studies interviewers use to test depth, because their hard parts are not solved by adding a cache.

| Day | Chapters | Focus | Output |
|---|---|---|---|
| 78 | 116 Airbnb; 117 Uber and Ride Sharing | Search with geography and availability; location updates, dispatch | Decision sheets; implement a geohash proximity query |
| 79 | 118 Tinder; 119 Amazon E-commerce | Recommendation queues, matching; cart, inventory, orders | Decision sheets for both |
| 80 | 120 Search Engine | Crawling, inverted index, ranking, autocomplete | **Mock 5:** search or autocomplete, timed |
| 81 | 121 Payment Gateway and the Stripe Flow; 122 Notification Service | Idempotency, ledgers, reconciliation; multi-channel delivery | Decision sheets; write the double-entry records for a payment and refund |
| 82 | 123 Distributed Cache; 124 Ticket Booking | Consistent hashing, replication, hot keys; contention and seat holds | Decision sheets; implement a seat hold with a conditional update and expiry |
| 83 | 125 Online Multiplayer Game; 126 Google Docs; 127 Zoom | Tick rates and prediction; OT and CRDTs; SFUs and media | **Build:** capstone final draft; **Mock 6:** ticket booking |
| 84 | 128 Apple AirTags; 129 ChatGPT Architecture, Meta Serverless, Cloudflare PostgreSQL Scaling | Crowd-sourced location with privacy; modern large-scale architectures | Decision sheets; 20 Chapter 136 questions |

**Milestone check.** You can design ticket booking and a payment flow with no double-booking and no double-charging, explaining exactly which mechanism prevents each, and you can explain why fan-out, contention, and real-time systems need fundamentally different designs.

## 145.15 Week 13: Consolidation and Final Mocks (Days 85 to 90)

**Goal.** Turn eleven weeks of material into fast recall, close the remaining gaps, and finish with two strong mock interviews.

| Day | Chapters | Focus | Output |
|---|---|---|---|
| 85 | 130 Data Layer Comparisons; 131 Communication Comparisons; 132 Architecture Comparisons | The side-by-side tables and decision trees | Fill in each comparison table from memory, then check |
| 86 | 133 Diagram Catalogue; 142 Technology Selection Guide | Redrawing the major diagrams; naming technologies by property first | Redraw ten diagrams from memory; **Mock 7** |
| 87 | 138 Quick Revision Notes; 140 Important Formulas | One-pass revision of every chapter; the numbers and formulas | Review block 3: the one-month review of weeks 9 to 12; 20 Chapter 137 questions |
| 88 | 139 Interview Cheat Sheets; 141 Architecture Checklist | Compressed interview aids; a checklist for any design | Run the checklist against your capstone; fix what it finds |
| 89 | 143 Common Interview Mistakes; 144 Glossary | The mistakes by phase; vocabulary self-test | **Mock 8**, graded on the scorecard; finish the capstone document |
| 90 | 145 this chapter; 134 to 137 remaining questions | Retrospective and next steps | **Mock 9**, an unseen prompt from your partner; write your retrospective |

**Day 90 retrospective.** Answer in writing: which three chapters do I understand least well, which scorecard rows are still below 3, and which two case studies would I least like to be asked? Those become the next two weeks of study.

**Final milestone.** Two consecutive mocks scoring 30 or more out of 40 on Chapter 143's scorecard, and a capstone document you could hand to a senior engineer for review.

## 145.16 The Mock Interview Schedule

Nine mocks across the last four weeks. **Record every one,** score it with Chapter 143's scorecard (Section 143.15), and write down the lowest two rows. The next mock's preparation is those two rows, nothing else.

| Mock | Day | Prompt | What it tests most |
|---|---|---|---|
| 1 | 66 | The tracking platform (your own capstone) | The framework itself, on a system you know |
| 2 | 70 | URL shortener, with a twist from your partner | Adapting a known design to a new requirement |
| 3 | 73 | A video platform | Pipelines, storage tiers, CDN delivery |
| 4 | 77 | File sync or a chat application | Ordering, offline clients, conflict handling |
| 5 | 80 | Search or autocomplete | Indexing, ranking, read path latency |
| 6 | 83 | Ticket booking for a major concert | Contention, correctness, traffic spikes |
| 7 | 86 | A distributed rate limiter or distributed cache | Deep mechanism knowledge in a small system |
| 8 | 89 | Partner's choice from Chapters 116 to 129 | Breadth under pressure |
| 9 | 90 | An unseen prompt, not from this book | Reasoning from first principles |

```
 day: 66   70   73   77   80   83   86   89   90
      M1   M2   M3   M4   M5   M6   M7   M8   M9
      |____ week 10 ____|___ week 11 ___|___ week 12 ___|__ week 13 __|
 scorecard target:  20+ by M3,   25+ by M6,   30+ in M8 AND M9
```

**Swap roles whenever possible.** Interviewing your partner on the same prompt the next day shows you, from the other side of the table, exactly how vague answers and missing numbers sound. Most people improve faster from interviewing than from being interviewed.

**How to run a mock as the interviewer.** Give the prompt in one sentence and nothing more. Answer clarifying questions with realistic numbers. At about minute twenty, ask "what happens if" about the most important component. At minute thirty-five, push on one decision with "why not the alternative?" Stop at forty-five minutes exactly, even mid-sentence, then spend ten minutes going through the scorecard together.

## 145.17 Adapting the Plan

### 145.17.1 If you fall behind

**Do not skip the Recall and Quiz steps to catch up.** They are where the learning happens. Instead, in order of preference:

1. Use the Review day of the week as a catch-up day and move that week's review into the next one.
2. Do only Part 1 of each section 19 exercise for the rest of the week.
3. If more than a week behind by week 10, reduce the case studies to the **core seven**: 102 URL Shortener, 103 WhatsApp, 105 News Feed, 109 Google Drive and Dropbox, 117 Uber, 121 Payment Gateway, 124 Ticket Booking. Between them they cover key generation, real-time delivery, fan-out, sync and storage, geography, money, and contention, which are the hard problems most interview prompts reduce to.
4. Extend the plan by up to two weeks. A finished plan at day 104 is far better than an abandoned one at day 60.

### 145.17.2 The thirty-day compressed version

For an interview in a month, with about two hours on weekdays and four on weekends. It reads the fundamentals at the level of Summary and Quick Revision Notes for most chapters and full depth for the ones interviews probe hardest.

| Day | Chapters | Day | Chapters |
|---|---|---|---|
| 1 | 1, 2, 5, 6 | 16 | 102 URL Shortener (timed attempt first) |
| 2 | 7, 8, 9, 10 | 17 | 103 WhatsApp |
| 3 | 14, 15, 16, 18, 19 | 18 | 105 News Feed |
| 4 | 20, 21, 23, 25, 26 | 19 | 106 YouTube, 108 Video Streaming |
| 5 | 28, 29, 30, 31, 32 | 20 | 109 Google Drive and Dropbox; **mock** |
| 6 | 33, 34, 35 | 21 | 117 Uber |
| 7 | 37, 38, 39, 40 | 22 | 119 Amazon E-commerce |
| 8 | 41, 42, 43, 44, 47, 48 | 23 | 121 Payment Gateway; **mock** |
| 9 | 46, 49, 50, 51, 52 | 24 | 124 Ticket Booking |
| 10 | 53, 54, 55, 56 | 25 | 122 Notification Service, 123 Distributed Cache |
| 11 | 57, 58, 59, 60, 61, 62 | 26 | 130, 131, 132, 142; **mock** |
| 12 | 63, 64, 65, 66, 67, 68 | 27 | 138, 140 |
| 13 | 69, 70, 71, 72, 73, 74 | 28 | 139, 141, 143; **mock** |
| 14 | 75, 76, 77, 78, 79 | 29 | Chapter 137 questions; **mock** |
| 15 | 97, 98, 99, 100, 101; **mock** | 30 | Light review of recall sheets only; rest |

**What the compressed plan skips,** and when to come back to it: the low level design part (Chapters 80 to 96) unless your interview includes LLD, the remaining case studies, and most hands-on exercises. Return to the full plan after the interview, whatever its outcome; the compressed version produces interview readiness, not depth.

### 145.17.3 If you are already experienced

Use the mini quiz as a placement test. For each chapter in weeks 1 to 7, read only sections 16 and 17, then answer section 18 without looking. **If you answer every question fully and correctly, mark the chapter done and move on; if not, study it in full.** Experienced engineers typically finish weeks 1 to 4 in about ten days this way and slow down around Chapters 44 to 52, where the subtleties of replication and coordination catch out people who have used these systems without studying them. Spend the time saved on additional mocks and case studies.

### 145.17.4 If your interview is low level design only

Follow weeks 1 and 8 in full, then week 9, then repeat week 9 with different timed problems: design a rate limiter library, an LRU cache, a logging framework, a splitwise-style expense sharer, a meeting room scheduler. Read Chapters 143 (Section 143.12 especially) and 144 in the final days. Practise writing code by hand or in a plain editor without autocompletion, as many LLD interviews require.

### 145.17.5 If you have more time

Stretch to six months by doubling each week and adding, per week, one paper or engineering post from the chapter's Further Reading section, and one deeper hands-on build: a working URL shortener, a Kafka-backed notification pipeline, a sharded key-value store with consistent hashing, a rate limiter service. **Building one real distributed system end to end teaches what no amount of reading can,** specifically the failure modes that only appear when processes actually crash and networks actually drop packets.

## 145.18 The Capstone Document, Section by Section

By day 89, the tracking platform design document should contain the following, each section built in the week shown.

| Section | Built in week | Draws on chapters |
|---|---|---|
| 1. Problem, users, functional requirements | 1 | 1, 5 |
| 2. Non-functional requirements with numbers | 1 | 6, 7, 8 |
| 3. Consistency decision per operation | 2 | 14 to 20 |
| 4. Request path and high level architecture | 3 | 21 to 32 |
| 5. Data model, indexes, caching, partitioning | 4 | 33 to 43 |
| 6. Replication, failover, RPO and RTO | 5 | 44 to 52 |
| 7. Event flows, saga, resilience, rate limits | 6 | 53 to 62 |
| 8. APIs, real-time updates, security, observability | 7 | 63 to 74 |
| 9. Capacity estimates | 8 | 75 to 79 |
| 10. Low level design of the booking service | 8, 9 | 80 to 96 |
| 11. Trade-offs and future improvements | 10 | 97 to 101 |
| 12. Lessons from the case studies | 11, 12 | 102 to 129 |
| 13. Checklist review and final revisions | 13 | 141, 142 |

```mermaid
flowchart TD
    W1["Weeks 1 to 2<br/>requirements and consistency"] --> W3["Week 3<br/>architecture"]
    W3 --> W4["Weeks 4 to 5<br/>data, cache, replication"]
    W4 --> W6["Week 6<br/>events and resilience"]
    W6 --> W7["Week 7<br/>APIs, security, observability"]
    W7 --> W8["Weeks 8 to 9<br/>estimates and LLD"]
    W8 --> W10["Weeks 10 to 12<br/>trade-offs and case study lessons"]
    W10 --> W13["Week 13<br/>checklist review: DONE"]
```

```
  wk 1-2   requirements, NFRs, consistency per operation
  wk 3     request path + HLD diagram
  wk 4-5   data model, indexes, cache, partitioning, replication, failover
  wk 6     events, outbox, saga, timeouts, retries, breakers, rate limits
  wk 7     APIs, SSE for live tracking, authn/authz, TLS, observability
  wk 8-9   capacity estimates; class design of the booking service
  wk 10-12 trade-offs, future improvements, lessons from case studies
  wk 13    run Chapter 141's checklist against it; fix; DONE
```

**Expect to rewrite earlier sections.** Week 4's data model will change once week 6 introduces events, and week 3's architecture will change once week 8's estimates show what the load actually is. Each rewrite is evidence of learning, so keep the old versions and note why each changed.

## 145.19 Progress Tracker

Copy this table and tick each item as you complete it. A week is complete only when its milestone is met, not when its chapters are read.

| Week | Chapters read | Recall sheets | Hands-on done | Capstone section | Milestone met |
|---|---|---|---|---|---|
| 1 | [ ] 1 to 8 | [ ] | [ ] | [ ] 1, 2 | [ ] |
| 2 | [ ] 9 to 20 | [ ] | [ ] | [ ] 3 | [ ] |
| 3 | [ ] 21 to 32 | [ ] | [ ] | [ ] 4 | [ ] |
| 4 | [ ] 33 to 43 | [ ] | [ ] | [ ] 5 | [ ] |
| 5 | [ ] 44 to 52 | [ ] | [ ] | [ ] 6 | [ ] |
| 6 | [ ] 53 to 62 | [ ] | [ ] | [ ] 7 | [ ] |
| 7 | [ ] 63 to 74 | [ ] | [ ] | [ ] 8 | [ ] |
| 8 | [ ] 75 to 86 | [ ] | [ ] | [ ] 9, 10 | [ ] |
| 9 | [ ] 87 to 96 | [ ] | [ ] | [ ] 10 | [ ] |
| 10 | [ ] 97 to 104 | [ ] decision sheets | [ ] Mocks 1, 2 | [ ] 11 | [ ] |
| 11 | [ ] 105 to 115 | [ ] decision sheets | [ ] Mocks 3, 4 | [ ] 12 | [ ] |
| 12 | [ ] 116 to 129 | [ ] decision sheets | [ ] Mocks 5, 6 | [ ] 12 | [ ] |
| 13 | [ ] 130 to 145 | [ ] | [ ] Mocks 7, 8, 9 | [ ] 13 | [ ] |

**Weekly self-check questions,** asked every Review day:

- Which chapter this week could I not explain to a colleague without notes?
- Which mini quiz answer did I get wrong, and do I now understand why?
- What did the hands-on exercise show me that the text alone did not?
- What changed in the capstone document, and why?

## 145.20 Further Reading

- Peter C. Brown, Henry L. Roediger III, and Mark A. McDaniel, *Make It Stick: The Science of Successful Learning*, for the evidence behind retrieval practice and spaced repetition used in the daily loop.
- Martin Kleppmann, *Designing Data-Intensive Applications*, as the companion text for weeks 4 to 6; read the matching chapter after this book's.
- Alex Xu, *System Design Interview*, volumes 1 and 2, for additional case studies to use as mock prompts in weeks 10 to 13.
- *Site Reliability Engineering*, Google, for weeks 2 and 7, on availability, SLOs, and monitoring.
- The engineering blogs of Netflix, Uber, Meta, Stripe, Cloudflare, Discord, and Shopify, one post per week from week 7 onward, reading each for the decisions and the requirements behind them.
- Chapters 97 to 101 for the interview method, Chapter 138 for revision, Chapter 141 for the checklist, Chapter 143 for the scorecard, and Chapter 144 for the vocabulary, all of which this roadmap schedules.

---

**A closing note.**

Ninety days ago, Chapter 1 opened with a system that worked until it did not, and asked why. Every chapter since has followed the same pattern: a failure with numbers attached, the structural reason it happened, the mechanism that prevents it, and what that mechanism costs. If you have followed this roadmap, that pattern is now how you think, and that matters more than any single fact in the book. Technologies will change, and some of the products named in these chapters will be replaced within a few years. The questions will not: what happens when this fails, what does this cost, what are we giving up, and how do we know.

The engineers who are best at system design are not the ones who have memorised the most architectures. They are the ones who ask for the numbers before drawing a box, who name the trade-off before being asked, who assume every dependency will fail and plan for it, and who change their minds when the evidence says they should. None of those are talents. They are habits, and ninety days of deliberate practice is enough to build them.

So keep the habits going. When you next review a design at work, ask what the read/write ratio is. When you next see an outage report, find the structural cause rather than the trigger. When you next build a service, write down the decision and the assumption it rests on, so that someone can notice when the assumption stops being true. And when you next sit in front of a whiteboard with a vague one-line prompt and forty-five minutes, start the way this book has started every chapter: with a question.

Thank you for reading. Now go and design something.
