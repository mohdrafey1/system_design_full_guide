# System Design: The Complete Guide

A full-length System Design book, written from first principles for engineers who know how to build a service but have never been taught how to design one.

Not a summary. Not an interview cheat sheet. Every chapter opens with a real production failure, explains why the failure was structural rather than accidental, and builds the concept from there.

**Current state: complete. All 145 chapters are written.** See [Chapters written](#chapters-written) below.

## Who this is for

You will get the most from this if you:

- write Java and Spring Boot, or can read them
- know enough SQL to write a join and read an `EXPLAIN`
- have one to three years of engineering experience
- have never sat down and studied distributed systems properly

Nothing is assumed beyond that. Terminology is defined on first use in Chapter 1 and reused without redefinition afterward.

## How the book is organised

| Part | Chapters | What it covers |
|---|---|---|
| 1. Fundamentals | 1 to 74 | Requirements, the non-functional properties, consistency models, scaling, the network layer, data, messaging, resilience, observability, security, protocols |
| 2. Back of the Envelope | 75 to 79 | Capacity planning, QPS, storage, memory, bandwidth, worked end to end |
| 3. Low Level Design | 80 to 96 | OOP, SOLID, design patterns, UML, then ten case studies from Parking Lot to Food Delivery |
| 4. Interview Framework | 97 to 101 | A reusable method for a forty-five minute design interview |
| 5. Case Studies | 102 to 129 | URL Shortener, WhatsApp, Instagram, News Feed, YouTube, Netflix, Drive, Uber, Stripe, Google Docs, ChatGPT and more |
| 6. Comparison Cheat Sheets | 130 to 132 | The consolidated decision tables |
| 7. Visual Learning | 133 | Every diagram in the book, with Mermaid source |
| 8. Practice | 134 to 137 | 400 questions with worked explanations |
| 9. Revision | 138 to 145 | Cheat sheets, formulas, checklists, glossary, ninety-day roadmap |

The authoritative chapter map, including which original chapters were merged and why, is in [contents-and-numbering.md](contents-and-numbering.md).

## Every chapter has the same twenty sections

Consistent structure means you can read a chapter end to end, or jump straight to section 12 when you only need the trade-offs.

| # | Section | # | Section |
|---|---|---|---|
| 1 | Problem Statement | 11 | Limitations |
| 2 | Why This Problem Exists | 12 | Trade-offs |
| 3 | Real World Analogy | 13 | Common Mistakes |
| 4 | Simple Explanation | 14 | Interview Questions |
| 5 | Technical Deep Dive | 15 | Production Best Practices |
| 6 | Architecture Diagram | 16 | Summary |
| 7 | Request Flow | 17 | Quick Revision Notes |
| 8 | Internal Components | 18 | Mini Quiz |
| 9 | Production Example | 19 | Hands-on Exercise |
| 10 | Advantages | 20 | Further Reading |

Section 1 is always a specific failure with numbers attached, usually from the same running system, so the concepts accumulate rather than arriving as a list.

## How to read it

**Studying from scratch.** Chapters 1 to 20 in order, no skipping. They establish the vocabulary everything else uses. After that you can move around freely.

**Preparing for an interview in a hurry.** Part 4 first (the framework), then two or three case studies from Part 5, then Chapter 138 Quick Revision Notes. Do the section 19 exercises in the case studies. Reading a design and being able to produce one are different skills, and only the second one gets tested.

**Looking something up.** Every chapter is self-contained enough to read alone. Cross-references point to where a dependency is explained properly rather than repeating it.

**Reading on paper or in Google Docs.** Headings map to Heading 1, 2 and 3 on paste. Mermaid diagrams do not render in Google Docs, so every diagram that carries real weight has an ASCII version beside it.

## Conventions

- Chapter files are named `topic-name-ch-N.md`, one chapter per file, so the topic is visible in the filename.
- Mermaid for diagrams, with ASCII alongside where the diagram matters.
- Java and Spring Boot for code, except where the topic demands SQL, Redis commands, JSON, or YAML.
- No em dashes or en dashes anywhere, so the text pastes cleanly into any editor.
- Production examples are drawn from published engineering work by Netflix, Google, Amazon, Uber, Meta, Stripe, Cloudflare, Discord, Shopify and others, cited in section 20.

## Chapters written

**All 145 chapters across all nine parts are written.** The book is complete.

### Part 1: Fundamentals

| # | Chapter |
|---|---|
| 1 | [What Is System Design?](what-is-system-design-ch-1.md) |
| 2 | [High Level Design (HLD)](high-level-design-ch-2.md) |
| 3 | [Low Level Design (LLD)](low-level-design-ch-3.md) |
| 4 | [HLD vs LLD](hld-vs-lld-ch-4.md) |
| 5 | [Functional Requirements](functional-requirements-ch-5.md) |
| 6 | [Non-Functional Requirements](non-functional-requirements-ch-6.md) |
| 7 | [Latency](latency-ch-7.md) |
| 8 | [Throughput](throughput-ch-8.md) |
| 9 | [Scalability](scalability-ch-9.md) |
| 10 | [Availability](availability-ch-10.md) |
| 11 | [Reliability](reliability-ch-11.md) |
| 12 | [Durability](durability-ch-12.md) |
| 13 | [Fault Tolerance](fault-tolerance-ch-13.md) |
| 14 | [CAP Theorem](cap-theorem-ch-14.md) |
| 15 | [PACELC](pacelc-ch-15.md) |
| 16 | [ACID](acid-ch-16.md) |
| 17 | [BASE](base-ch-17.md) |
| 18 | [Eventual Consistency](eventual-consistency-ch-18.md) |
| 19 | [Strong Consistency](strong-consistency-ch-19.md) |
| 20 | [Idempotency](idempotency-ch-20.md) |
| 21 | [Horizontal Scaling](horizontal-scaling-ch-21.md) |
| 22 | [Vertical Scaling](vertical-scaling-ch-22.md) |
| 23 | [Stateless Services](stateless-services-ch-23.md) |
| 24 | [Stateful Services](stateful-services-ch-24.md) |
| 25 | [Monolith](monolith-ch-25.md) |
| 26 | [Microservices](microservices-ch-26.md) |
| 27 | [Service Mesh](service-mesh-ch-27.md) |
| 28 | [API Gateway](api-gateway-ch-28.md) |
| 29 | [Reverse Proxy](reverse-proxy-ch-29.md) |
| 30 | [Load Balancer](load-balancer-ch-30.md) |
| 31 | [DNS](dns-ch-31.md) |
| 32 | [CDN](cdn-ch-32.md) |
| 33 | [Caching](caching-ch-33.md) |
| 34 | [Cache Invalidation](cache-invalidation-ch-34.md) |
| 35 | [Redis](redis-ch-35.md) |
| 36 | [Memcached](memcached-ch-36.md) |
| 37 | [SQL](sql-ch-37.md) |
| 38 | [NoSQL](nosql-ch-38.md) |
| 39 | [Database Indexing](database-indexing-ch-39.md) |
| 40 | [Query Optimization](query-optimization-ch-40.md) |
| 41 | [Replication](replication-ch-41.md) |
| 42 | [Sharding](sharding-ch-42.md) |
| 43 | [Partitioning](partitioning-ch-43.md) |
| 44 | [Leader-Follower Replication](leader-follower-replication-ch-44.md) |
| 45 | [Multi-Leader Replication](multi-leader-replication-ch-45.md) |
| 46 | [Leaderless Databases](leaderless-databases-ch-46.md) |
| 47 | [Read Replicas](read-replicas-ch-47.md) |
| 48 | [Database Failover](database-failover-ch-48.md) |
| 49 | [Bloom Filters](bloom-filters-ch-49.md) |
| 50 | [Consistent Hashing](consistent-hashing-ch-50.md) |
| 51 | [Distributed Locks](distributed-locks-ch-51.md) |
| 52 | [Distributed Transactions](distributed-transactions-ch-52.md) |
| 53 | [Kafka](kafka-ch-53.md) |
| 54 | [RabbitMQ](rabbitmq-ch-54.md) |
| 55 | [Pub/Sub](pub-sub-ch-55.md) |
| 56 | [Event Driven Architecture](event-driven-architecture-ch-56.md) |
| 57 | [CQRS](cqrs-ch-57.md) |
| 58 | [Event Sourcing](event-sourcing-ch-58.md) |
| 59 | [Saga Pattern](saga-pattern-ch-59.md) |
| 60 | [Circuit Breaker](circuit-breaker-ch-60.md) |
| 61 | [Retry Patterns](retry-patterns-ch-61.md) |
| 62 | [Rate Limiting](rate-limiting-ch-62.md) |
| 63 | [Service Discovery](service-discovery-ch-63.md) |
| 64 | [Observability](observability-ch-64.md) |
| 65 | [Distributed Tracing](distributed-tracing-ch-65.md) |
| 66 | [Authentication and Authorization](authentication-and-authorization-ch-66.md) |
| 67 | [OAuth2 and JWT](oauth2-and-jwt-ch-67.md) |
| 68 | [Transport Security and Encryption](transport-security-and-encryption-ch-68.md) |
| 69 | [REST](rest-ch-69.md) |
| 70 | [gRPC](grpc-ch-70.md) |
| 71 | [GraphQL](graphql-ch-71.md) |
| 72 | [The HTTP Protocol Family](http-protocol-family-ch-72.md) |
| 73 | [WebSockets](websockets-ch-73.md) |
| 74 | [Server Sent Events](server-sent-events-ch-74.md) |

### Part 2: Back of the Envelope Calculations

| # | Chapter |
|---|---|
| 75 | [Capacity Planning and Traffic Estimation](capacity-planning-and-traffic-estimation-ch-75.md) |
| 76 | [QPS and the Read Write Ratio](qps-and-read-write-ratio-ch-76.md) |
| 77 | [Storage and Database Sizing](storage-and-database-sizing-ch-77.md) |
| 78 | [Memory, Cache Sizing, and CPU](memory-cache-sizing-and-cpu-ch-78.md) |
| 79 | [Bandwidth](bandwidth-ch-79.md) |

### Part 3: Low Level Design

| # | Chapter |
|---|---|
| 80 | [Object-Oriented Programming](object-oriented-programming-ch-80.md) |
| 81 | [SOLID Principles](solid-principles-ch-81.md) |
| 82 | [Creational Patterns: Singleton, Factory, Builder](creational-patterns-ch-82.md) |
| 83 | [Behavioural Patterns: Observer, Strategy](behavioural-patterns-ch-83.md) |
| 84 | [Structural Patterns: Decorator, Adapter, Facade, Proxy](structural-patterns-ch-84.md) |
| 85 | [Repository and Dependency Injection](repository-and-dependency-injection-ch-85.md) |
| 86 | [UML for Engineers: Class, Sequence, and ER Diagrams](uml-for-engineers-ch-86.md) |
| 87 | [Parking Lot](parking-lot-ch-87.md) |
| 88 | [ATM](atm-ch-88.md) |
| 89 | [Hotel Booking](hotel-booking-ch-89.md) |
| 90 | [Library Management](library-management-ch-90.md) |
| 91 | [BookMyShow](bookmyshow-ch-91.md) |
| 92 | [Chess](chess-ch-92.md) |
| 93 | [Snake Game](snake-game-ch-93.md) |
| 94 | [Elevator](elevator-ch-94.md) |
| 95 | [Vending Machine](vending-machine-ch-95.md) |
| 96 | [Food Delivery](food-delivery-ch-96.md) |

### Part 4: System Design Interview Framework

| # | Chapter |
|---|---|
| 97 | [The Framework and Clarifying Requirements](interview-framework-and-clarifying-requirements-ch-97.md) |
| 98 | [API and Database Design in an Interview](api-and-database-design-in-an-interview-ch-98.md) |
| 99 | [High Level Design, Caching, and Scaling](high-level-design-caching-and-scaling-ch-99.md) |
| 100 | [Reliability, Failure Handling, and Security](reliability-failure-handling-and-security-ch-100.md) |
| 101 | [Trade-offs and Future Improvements](trade-offs-and-future-improvements-ch-101.md) |

### Part 5: Real World Case Studies

| # | Chapter |
|---|---|
| 102 | [URL Shortener](url-shortener-ch-102.md) |
| 103 | [WhatsApp](whatsapp-ch-103.md) |
| 104 | [Instagram](instagram-ch-104.md) |
| 105 | [News Feed: Facebook and Twitter Timeline](news-feed-ch-105.md) |
| 106 | [YouTube](youtube-ch-106.md) |
| 107 | [Netflix](netflix-ch-107.md) |
| 108 | [Video Streaming Infrastructure](video-streaming-infrastructure-ch-108.md) |
| 109 | [Google Drive and Dropbox](google-drive-and-dropbox-ch-109.md) |
| 110 | [Distributed File Storage](distributed-file-storage-ch-110.md) |
| 111 | [Gmail](gmail-ch-111.md) |
| 112 | [Slack](slack-ch-112.md) |
| 113 | [Reddit](reddit-ch-113.md) |
| 114 | [Bluesky and Federated Social](bluesky-and-federated-social-ch-114.md) |
| 115 | [Spotify](spotify-ch-115.md) |
| 116 | [Airbnb](airbnb-ch-116.md) |
| 117 | [Uber and Ride Sharing](uber-and-ride-sharing-ch-117.md) |
| 118 | [Tinder](tinder-ch-118.md) |
| 119 | [Amazon E-commerce](amazon-ecommerce-ch-119.md) |
| 120 | [Search Engine](search-engine-ch-120.md) |
| 121 | [Payment Gateway and the Stripe Flow](payment-gateway-ch-121.md) |
| 122 | [Notification Service](notification-service-ch-122.md) |
| 123 | [Distributed Cache](distributed-cache-ch-123.md) |
| 124 | [Ticket Booking](ticket-booking-ch-124.md) |
| 125 | [Online Multiplayer Game](online-multiplayer-game-ch-125.md) |
| 126 | [Google Docs: Real-time Collaboration](google-docs-ch-126.md) |
| 127 | [Zoom](zoom-ch-127.md) |
| 128 | [Apple AirTags](apple-airtags-ch-128.md) |
| 129 | [ChatGPT Architecture, Meta Serverless, Cloudflare PostgreSQL Scaling](modern-architectures-ch-129.md) |

### Part 6: Comparison Cheat Sheets

| # | Chapter |
|---|---|
| 130 | [Data Layer Comparisons](data-layer-comparisons-ch-130.md) |
| 131 | [Communication Comparisons](communication-comparisons-ch-131.md) |
| 132 | [Architecture Comparisons](architecture-comparisons-ch-132.md) |

### Part 7: Visual Learning

| # | Chapter |
|---|---|
| 133 | [Diagram Catalogue](diagram-catalogue-ch-133.md) |

### Part 8: Practice

| # | Chapter |
|---|---|
| 134 | [One Hundred Beginner Questions](beginner-questions-ch-134.md) |
| 135 | [One Hundred Intermediate Questions](intermediate-questions-ch-135.md) |
| 136 | [One Hundred Advanced Questions](advanced-questions-ch-136.md) |
| 137 | [One Hundred FAANG-style Interview Questions](faang-interview-questions-ch-137.md) |

### Part 9: Revision

| # | Chapter |
|---|---|
| 138 | [Quick Revision Notes](quick-revision-notes-ch-138.md) |
| 139 | [Interview Cheat Sheets](interview-cheat-sheets-ch-139.md) |
| 140 | [Important Formulas](important-formulas-ch-140.md) |
| 141 | [Architecture Checklist](architecture-checklist-ch-141.md) |
| 142 | [Technology Selection Guide](technology-selection-guide-ch-142.md) |
| 143 | [Common Interview Mistakes](common-interview-mistakes-ch-143.md) |
| 144 | [Glossary](glossary-ch-144.md) |
| 145 | [Ninety-Day Learning Roadmap](ninety-day-learning-roadmap-ch-145.md) |

### Why 145 chapters and not 194

The original outline had 194. Many of those entries were sub-topics rather than chapters: Token Bucket, Leaky Bucket and Sliding Window are three algorithms compared inside one rate-limiting chapter, and separating them makes the comparison impossible. TinyURL and Bitly are the same design as URL Shortener under different constraints. Monitoring, Logging and Metrics are three signals of one discipline, and split apart each chapter repeats the same instrumentation material.

Merging them produces chapters where section 12, Trade-offs, has something real to say, because the alternatives are on the same page. The full merge table and the cross-reference errata are in the contents file.

## A note on the writing

The book is written the way a senior engineer explains something to a teammate at a whiteboard: the problem first, then why the obvious fix does not work, then the mechanism, then what it costs you. Intuition before terminology, and why before how.

If a paragraph is not teaching something, it should not be there.
