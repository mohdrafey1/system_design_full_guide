# Chapter 132: Architecture Comparisons

This chapter consolidates the two architecture decisions that shape a system's whole life: monolith or microservices, and vertical or horizontal scaling. Both are covered properly in their own chapters (25 and 26, 21 and 22), and both are decided badly far more often than the data-layer and protocol choices in Chapters 130 and 131, because they are usually decided by fashion or fear rather than by evidence. **This chapter gives you the side-by-side tables, the decision trees, and the order in which a growing system meets these decisions.** Section 132.1 explains the single idea underneath both comparisons. Sections 132.2 to 132.4 cover monolith against microservices, including how to move between them. Sections 132.5 and 132.6 cover scaling. Section 132.7 shows how the two interact, Section 132.8 collects the neighbouring decision trees (stateless or stateful, synchronous or event-driven, orchestration or choreography, mesh or library), and Section 132.9 walks the tracking platform through all of them in the order it actually met them.

## 132.1 One Question Underneath Both

**Both comparisons are about where complexity lives, and when you start paying for it.**

```
MONOLITH          complexity lives in the CODE: one large codebase,
                  coordinated releases, shared ownership
MICROSERVICES     complexity lives in the NETWORK: timeouts, partial
                  failure, distributed data, contract versioning

VERTICAL          complexity is DEFERRED: buy a bigger machine,
                  change nothing, hit a ceiling eventually
HORIZONTAL        complexity is PAID NOW: statelessness, distribution,
                  coordination, rebalancing, forever
```

**In both cases the distributed option removes a ceiling and adds a permanent tax.** The ceiling it removes is real, and when you hit it, nothing else will do. The tax is also real, and it is charged on every feature, every incident, and every new engineer for the life of the system.

**So the defaults are the same shape:**

> **Start with a modular monolith and scale it vertically where it holds state, horizontally where it does not. Move to the distributed option for a specific component when you have a specific reason that the simpler option cannot satisfy, and not before.**

That sentence is the whole chapter. The rest is how to recognise the specific reason.

| Comparison | The row that usually decides it | Chapters |
|---|---|---|
| Monolith vs Microservices | Does coordination between independent teams cost more than the distribution tax? | 25, 26 |
| Vertical vs Horizontal | Is the component stateless, and if not, have you actually hit the ceiling of one machine? | 21, 22, 23, 24 |

## 132.2 Monolith vs Microservices

### 132.2.1 The one-line answer

**A monolith is an application deployed as a single unit. Microservices are independently deployable services, each owning its own data.** Chapter 26's observation decides most real cases: **most of what microservices give you is organisational, and most of what they cost you is technical.**

### 132.2.2 Four architectures, not two

The comparison is usually framed as two options. There are four, and two of them are failures.

| | Big ball of mud | **Modular monolith** | **Microservices** | Distributed monolith |
|---|---|---|---|---|
| Deployable units | One | One | Many | Many |
| Internal boundaries | None | **Enforced modules** | **Network boundaries** | Nominal |
| Data ownership | Shared freely | One module per table | **One service per store** | Shared database |
| Releases | One, risky | One, contained change | **Independent** | Coordinated across services |
| Network calls inside a request | None | None | Some | Many, synchronous, chatty |
| Can be split later | Only after archaeology | **Yes, along existing seams** | Already split | Must be merged or redrawn |
| Verdict | Failure of discipline | **The right default** | Right for many teams | **The worst of both** |

**The distributed monolith is where most failed migrations land:** services that share a database, call each other synchronously in long chains, and must be released together. It has all the costs of microservices (network failure, latency, distributed debugging) and none of the benefits (independent deployment, independent scaling, team autonomy).

```
BIG BALL OF MUD        MODULAR MONOLITH        MICROSERVICES          DISTRIBUTED MONOLITH
+--------------+       +--------------+        [svc A]-->(db A)       [svc A]--+
| everything   |       | [booking]    |           |                   [svc B]--+--> ONE SHARED DB
| calls        |       | [tracking]   |        events/API             [svc C]--+
| everything   |       | [billing]    |           |                   A->B->C->D synchronous
+------+-------+       +------+-------+        [svc B]-->(db B)       released together
       |                      |
   one shared DB       one DB, schema per module
```

### 132.2.3 The comparison

| Property | Modular monolith (Ch 25) | Microservices (Ch 26) |
|---|---|---|
| Deployment | One artefact, one rollback | **Independent per service** |
| Transactions | **ACID across the whole domain** (Ch 16) | Sagas and compensations (Ch 59) |
| Joins and referential integrity | **Native** | Across services: none; duplicate or call |
| Calls between components | **In-process: nanoseconds, never partially fail** | Network: milliseconds, timeouts, retries (Ch 60, 61) |
| Availability arithmetic | **One term** | Product of every hard dependency |
| Scaling | Whole application, or role-based deployments | **Per service** |
| Fault isolation | A memory leak takes the process down | **Contained per service**, if dependencies are soft |
| Technology choice | One stack | Per service |
| Refactoring across boundaries | **IDE rename, compiler checks** | Contract versioning, coordinated migrations |
| Debugging | **One stack trace** | Distributed tracing mandatory (Ch 65) |
| Team scaling | Merge conflicts and release queues past roughly a few teams | **Team per service, autonomous** |
| Operational surface | **One thing to run** | N pipelines, dashboards, on-call rotations |
| Data consistency | **Strong by default** | Eventual between services (Ch 18) |
| Infrastructure needed | Load balancer, database | Plus service discovery (63), gateway (28), mesh or libraries (27), tracing (65), contract tests |

### 132.2.4 The arithmetic that is easy to forget

**Availability multiplies across hard dependencies:**

```
A request that synchronously needs 7 services, each at 99.9 percent:

  0.999 ^ 7 = 0.9930   ->  99.3 percent
  downtime: 0.7 percent of 30 days = about 5 hours per month

The same logic inside a monolith: one process, one term, 99.9 percent.
The fix is not "make each service more available". It is to make
most dependencies SOFT: cached, defaulted, or asynchronous (Ch 26, 60).
```

**Latency adds across sequential calls:**

```
Each network hop: ~1 ms in-zone at p50, but p99 is what users feel.
A chain of 5 sequential calls, each p99 = 20 ms:
  the request's p99 is not 20 ms; tail latencies compound,
  and the chance at least one call hits its tail grows with the chain.
  1 - 0.99^5 = 4.9 percent of requests see at least one p99 call.
(Chapter 7 covers tail amplification.)
```

**Coordination cost grows with teams, not with code size:**

```
Communication paths between n teams sharing one deployable: n(n-1)/2
   3 teams  ->  3 paths       (a monolith is fine)
   8 teams  -> 28 paths       (release queues, merge freezes)
  20 teams  -> 190 paths      (the monolith is now the bottleneck)
```

**That last number is the real argument for microservices.** Conway's law says the architecture will mirror the communication structure of the organisation, so the honest question is not "is the codebase large" but **"do we have enough independent teams that coordinating them costs more than the distribution tax?"**

### 132.2.5 Signals that justify extracting a service

| Signal | Why it justifies a split | Cheaper fix to try first |
|---|---|---|
| A team is blocked weekly by another team's release | Independent deployment is the core benefit | Better module boundaries, trunk-based development |
| One component needs 20x the resources of the rest | Independent scaling | Role-based deployments of the same monolith (Ch 25.12) |
| One component's failures take down unrelated features | Fault isolation | Bulkheads and separate thread pools (Ch 60) |
| A component has a different reliability or compliance boundary (payments, PCI) | Blast radius and audit scope | Rarely avoidable; this is a strong signal |
| A component needs a genuinely different runtime (ML inference, video encoding) | Technology fit | None; extract it |
| The build and test cycle exceeds the team's tolerance | Feedback speed | Tiered tests, build caching, modular builds |

### 132.2.6 Signals that do not

- **"Microservices are modern."** Shopify, Basecamp, and Stack Overflow have all publicly described running very large businesses on monolithic or modular-monolith codebases.
- **"The code is messy."** A messy monolith split into services becomes messy services plus a network. Fix the boundaries first; that is the work an extraction needs anyway.
- **"We need to scale."** Stateless monoliths scale horizontally exactly as well as stateless services do. Scaling one component independently is a reason; scaling in general is not.
- **"Each team should pick its own language."** A real benefit, rarely worth the cost of N toolchains, N security patch streams, and nobody able to move between teams.
- **"We will be big one day."** Extraction along a clean module boundary is a well-understood project when the day comes. Premature distribution is paid every day until then.

**Amazon Prime Video's video quality monitoring team** published a widely discussed 2023 post describing how they consolidated a distributed, serverless pipeline for one workload into a single process and reduced infrastructure cost substantially. The lesson is not that microservices are wrong; it is that the right granularity depends on the workload, and moving back is legitimate when the distribution bought nothing.

## 132.3 Decision Tree: Monolith or Microservices

```mermaid
graph TD
    A[New system or<br/>growing system] --> B{More than a few teams<br/>blocked on each other's<br/>releases?}
    B -->|no| C{Any component with a<br/>specific reason to separate?<br/>scale, isolation, compliance,<br/>runtime}
    C -->|no| MM[Modular monolith.<br/>Enforce module boundaries<br/>and schema per module]
    C -->|yes| D[Modular monolith plus<br/>that ONE component extracted]
    B -->|yes| E{Do module boundaries<br/>already exist and hold?}
    E -->|no| F[Fix boundaries inside<br/>the monolith FIRST]
    F --> E
    E -->|yes| G{Can you run the platform:<br/>discovery, tracing, CI per<br/>service, on-call per team?}
    G -->|no| H[Build the platform<br/>before splitting further]
    H --> G
    G -->|yes| MS[Microservices, extracted<br/>one boundary at a time,<br/>each owning its data]
```

```
  more than a few teams blocked on each other's releases?
     NO  -> any component with a SPECIFIC reason to separate
            (scale profile, fault isolation, compliance, different runtime)?
              no  -> MODULAR MONOLITH (enforced modules, schema per module)
              yes -> modular monolith + that ONE component extracted
     YES -> do module boundaries already exist and hold?
              no  -> fix boundaries INSIDE the monolith first, then re-ask
              yes -> can you run the platform (discovery, tracing, per-service CI,
                     per-team on-call, contract tests)?
                       no  -> build the platform first
                       yes -> MICROSERVICES, extracted one boundary at a time,
                              each service owning its data
```

**And the per-module question, asked before each extraction:**

```
  For module M:
   1. Does M own its tables, with no other module reading them directly?   must be YES
   2. Can M's callers tolerate M being slow or down (soft dependency)?      should be YES
   3. Is there a reason in Section 132.2.5 that applies to M specifically?  must be YES
   4. Does M need a transaction with another module's data?                must be NO
      (if yes, the boundary is probably wrong, or a saga is needed: Ch 59)
```

## 132.4 Moving Between Them

### 132.4.1 Enforce boundaries before extracting

**A boundary that is not enforced does not exist.** Inside a monolith, enforcement is a build-time test, which is far cheaper than discovering violations during an extraction.

```java
// ArchUnit test: fails the build if billing reaches into tracking's
// internals or tables. This is what keeps the monolith MODULAR.
@AnalyzeClasses(packages = "com.tracking")
class ModuleBoundaryTest {

    @ArchTest
    static final ArchRule billing_uses_only_tracking_api =
        noClasses().that().resideInAPackage("..billing..")
            .should().dependOnClassesThat()
            .resideInAnyPackage("..tracking.internal..", "..tracking.persistence..");

    @ArchTest
    static final ArchRule modules_are_free_of_cycles =
        slices().matching("com.tracking.(*)..").should().beFreeOfCycles();
}
```

Spring Modulith offers the same verification specifically for Spring Boot applications, treating each top-level package as a module and checking that only its public API is referenced from outside.

### 132.4.2 The strangler fig

**Extract incrementally, behind a routing layer, so every step is reversible.** Martin Fowler named the pattern after a vine that grows around a tree until the tree is no longer needed.

```mermaid
graph LR
    C[Clients] --> G[Gateway / router]
    G -->|"/v1/labels/*"| L[Label service<br/>NEW, owns label DB]
    G -->|everything else| M[Monolith]
    M -->|events: booking confirmed| K[(Kafka)]
    K --> L
    M --> DB[(Monolith DB)]
    L --> LDB[(Label DB)]
```

```
  clients -> gateway --/v1/labels/*-------> LABEL SERVICE (new) -> label DB
                     \                            ^
                      \--everything else--> MONOLITH -> monolith DB
                                               |
                                    "booking confirmed" event -> Kafka

  Step 1  route a read path; compare results in shadow mode
  Step 2  move writes; the monolith publishes events instead of writing label tables
  Step 3  backfill and switch ownership of the data
  Step 4  delete the old module from the monolith
  Each step reversible by changing one route.
```

**The data is the hard part, not the code.** Moving code takes days; separating tables that six modules join against takes months. That is why Chapter 25 insists on a schema per module from the start: it is the cheapest decision in this chapter and the one that most determines whether an extraction is possible.

## 132.5 Horizontal vs Vertical Scaling

### 132.5.1 The one-line answer

**Vertical scaling makes one machine bigger. Horizontal scaling adds more machines.** Chapter 22's guidance: **scale vertically until you hit a genuine ceiling, because doing so costs a purchase order, and the alternative costs a permanent increase in system complexity.** The exception is stateless tiers, where horizontal scaling is nearly free and should be the default from day one.

### 132.5.2 The comparison

| Property | Vertical (Ch 22) | Horizontal (Ch 21) |
|---|---|---|
| How | Bigger instance | More instances |
| Application changes | **None** | Statelessness (Ch 23), distribution, coordination |
| Ceiling | Hard: the largest machine available | **Effectively none for stateless tiers** |
| Transactions and joins | **Preserved** | Preserved for stateless tiers; lost across shards for data |
| Failure impact | One large unit; a failure is total unless replicated | **Many small units; a failure loses 1/N** |
| Downtime to apply | Usually a restart or failover | **None**; add instances live |
| Elasticity | Coarse, slow | **Fine-grained, autoscaling** |
| Cost curve | Rises steeply at the top end | **Roughly linear** |
| Operational complexity | **Much lower** | Higher, permanently |
| Connection pressure on the database | **Fewer, larger clients** | Grows with fleet size (Ch 21.1) |
| Cache locality | **Better** | Each instance has a colder local cache |
| GC pauses (JVM) | Longer with very large heaps | Shorter per instance |
| Natural fit | Relational primaries, Redis shards, single-leader systems | Stateless services, leaderless stores, Kafka brokers |

### 132.5.3 It depends on the tier

**The question is not "vertical or horizontal for the system" but "which, for each tier".** Stateless tiers and stateful tiers have opposite defaults.

| Tier | Default | Why | When the default changes |
|---|---|---|---|
| Stateless API services | **Horizontal from day one** | No shared state; a load balancer is all it takes (Ch 23, 30) | Never, except to right-size instances |
| Relational primary | **Vertical** | Keeps transactions, joins, constraints across all data | Write volume or data size beyond the largest instance: shard (Ch 42) |
| Relational reads | Horizontal via replicas (Ch 47) | Reads scale out without touching writes | Replica lag becomes unacceptable for the workload |
| Redis | Vertical per shard, then Redis Cluster | Single-threaded execution: one core per shard | Memory or one core saturated |
| Leaderless stores (Cassandra) | **Horizontal** | Designed for it; add nodes, rebalance by token range | Never, except to fix hot partitions |
| Kafka | Horizontal brokers and partitions | Partitions spread over brokers | Partition count is fixed per topic; plan it |
| WebSocket and SSE gateways | Horizontal, but stateful | Connection count per instance is the limit | Need a fan-out layer before scaling out (Ch 131.4.4) |
| Batch and analytics | Horizontal (Spark, warehouse) | Embarrassingly parallel | Small datasets: one big machine is faster |

### 132.5.4 How far vertical actually goes

```
Modern cloud instances offer HUNDREDS of vCPUs and TERABYTES of memory,
with local NVMe and tens of gigabits of network bandwidth.

A well-indexed PostgreSQL primary on a large instance:
  - holds a working set of hundreds of gigabytes in memory
  - sustains tens of thousands of writes per second for typical OLTP rows
  - serves far more reads, especially with replicas behind it

Most systems never reach that ceiling.
Stack Overflow has published descriptions of serving a very large site
from a small number of powerful SQL Server machines for many years.
```

**The cost argument cuts both ways.** At the top end, the largest instances cost more per unit of capacity than mid-size ones. But sharding costs engineering time, permanently, and engineering time is usually the more expensive resource. Chapter 22's removal test: **remove the option of scaling up and shard immediately, and you gain no ceiling and lose transactions, joins, and constraints across your data, plus a rebalancing problem, for growth you may never see.**

**One cheap hedge:** keep a natural partition key (customer id, region) on your large tables even while running one database. It costs nothing measurable and keeps sharding a project rather than a migration with no natural key.

## 132.6 Decision Tree: Scaling

```mermaid
graph TD
    A[A component is<br/>running out of capacity] --> B{Is it stateless?}
    B -->|yes| H[Scale horizontally.<br/>Autoscale on the real<br/>bottleneck metric]
    B -->|no| C{Have you fixed the<br/>cheap causes? indexes,<br/>queries, pool sizes, caching}
    C -->|no| FIX[Fix them first:<br/>Ch 39, 40, 33]
    FIX --> C
    C -->|yes| D{Is a bigger machine<br/>available and affordable?}
    D -->|yes| V[Scale vertically]
    D -->|no| E{Is the pressure<br/>reads or writes?}
    E -->|reads| RR[Read replicas and<br/>caching: Ch 47, 33]
    E -->|writes| F{Data splits by a key with<br/>few cross-key transactions?}
    F -->|yes| SH[Shard or partition:<br/>Ch 42, 43]
    F -->|no| G[Rethink the model:<br/>CQRS, async writes, or a<br/>distributed SQL store]
```

```
  component running out of capacity
     |
  stateless?  YES -> SCALE HORIZONTALLY (autoscale on the real bottleneck metric)
     | NO
  cheap causes fixed? (missing indexes, bad queries, pool sizing, no cache)
     | NO  -> fix them first (Ch 39, 40, 33), then re-ask
     | YES
  bigger machine available and affordable?
     | YES -> SCALE VERTICALLY
     | NO
  pressure is READS or WRITES?
     READS  -> read replicas + caching (Ch 47, 33)
     WRITES -> data splits by a key with few cross-key transactions?
                 yes -> SHARD / PARTITION (Ch 42, 43)
                 no  -> rethink: CQRS (57), async writes via a queue,
                        or a distributed SQL store (consensus per range)
```

**The database scaling ladder, in the order to climb it:**

```
  1. Indexes and query fixes              (Ch 39, 40)     hours, free
  2. Connection pooling (PgBouncer)       (Ch 37.5.6)     a day, nearly free
  3. Vertical: bigger instance            (Ch 22)         a purchase order
  4. Caching of hot reads                 (Ch 33, 34)     days; adds invalidation
  5. Read replicas                        (Ch 47)         days; adds replica lag
  6. Partitioning within one database     (Ch 43)         weeks; helps maintenance
  7. Functional split by domain           (Ch 26)         months; separate databases
  8. Sharding                             (Ch 42)         a long project; permanent tax

  Each rung adds a permanent cost. Climb only as far as the evidence requires.
```

## 132.7 How the Two Decisions Interact

**The two choices are often confused.** "We need microservices to scale" mixes them: a stateless monolith scales horizontally as well as any service does. What microservices add is **independent** scaling, which matters only when components have very different resource profiles.

| | Vertical scaling | Horizontal scaling |
|---|---|---|
| **Monolith** | Early stage. One big app server, one big database. Fine for a surprisingly long time. | **The common, healthy middle.** Stateless monolith behind a load balancer, autoscaled; one vertically scaled primary. |
| **Microservices** | Rare and suspicious. Many services on few large hosts usually signals premature splitting. | Large organisations. Each service scales on its own metric; stateful stores per service, each on its own ladder. |

```
                     VERTICAL                       HORIZONTAL
              +---------------------------+---------------------------------+
   MONOLITH   | early stage: one app box, | HEALTHY DEFAULT: stateless      |
              | one DB box                | monolith x N behind an LB,      |
              |                           | one big primary + replicas      |
              +---------------------------+---------------------------------+
   MICRO-     | suspicious: many services | large orgs: each service scales |
   SERVICES   | crammed on a few hosts    | on its own metric, own store    |
              +---------------------------+---------------------------------+
```

**Kubernetes blurs the picture usefully:** a modular monolith deployed as several role-based deployments (API pods, worker pods, scheduler pod) from one artefact gets independent scaling per role without network boundaries between domain modules. Chapter 25.12 calls this role-based deployment, and it removes two of the most common reasons teams give for splitting.

## 132.8 Neighbouring Decision Trees

The two decisions above trigger several more. Each has its own chapter; the trees are collected here.

### 132.8.1 Stateless or stateful service

```
  Does the service hold data that must survive a request?
     no  -> STATELESS (Ch 23). Scale horizontally, any instance serves any request.
     yes -> can that state move to a shared store (Redis, database) at acceptable latency?
              yes -> move it; the service becomes stateless
              no  -> STATEFUL (Ch 24): connections, game rooms, in-memory aggregates.
                     Needs: routing by key (consistent hashing, Ch 50),
                     membership, rebalancing, and a drain procedure on deploy.
```

### 132.8.2 Synchronous call or event

```mermaid
graph TD
    A[Service A needs<br/>service B to act] --> B{Does A need B's<br/>answer to respond<br/>to its own caller?}
    B -->|yes| S[Synchronous call:<br/>gRPC or REST, with timeout,<br/>circuit breaker, fallback]
    B -->|no| C{Should A know<br/>that B exists?}
    C -->|yes, A commands B| CMD[Command via a queue:<br/>RabbitMQ, Ch 54]
    C -->|no, A announces a fact| EV[Event via a log:<br/>Kafka, Ch 53, 56]
```

```
  A needs B's answer to respond to its own caller?
     yes -> SYNCHRONOUS (gRPC/REST) + timeout + circuit breaker + fallback (Ch 60)
     no  -> should A know B exists?
              yes (A commands B to do work) -> COMMAND on a queue (RabbitMQ)
              no  (A announces what happened) -> EVENT on a log (Kafka, Ch 56)
```

### 132.8.3 Orchestrated or choreographed saga

| Signal | Orchestration | Choreography |
|---|---|---|
| Steps | More than three or four | Two or three |
| Visibility of the flow | **One place shows the whole process** | Spread across services' handlers |
| Coupling | Orchestrator knows every participant | **Participants know only events** |
| Compensation logic | **Centralised, testable** | Distributed, easy to miss a path |
| Default (Ch 59) | **Multi-step business processes** like booking with payment and slot reservation | Simple reactions like "shipment delivered, send survey" |

### 132.8.4 Service mesh or library

```
  How many languages, and how many services?
     one language, a handful of services   -> LIBRARIES (Resilience4j, client-side LB)
     several languages or dozens of services,
     need uniform mTLS, retries, telemetry -> SERVICE MESH (Ch 27), accepting a
                                              sidecar or node proxy per pod and
                                              a control plane to operate
```

### 132.8.5 API gateway placement

```
  External clients?                         -> one API GATEWAY at the edge (Ch 28):
                                               auth, rate limits (Ch 62), routing
  Several client types with different needs -> plus a BFF per client type
  Service to service                        -> NOT through the edge gateway;
                                               direct with discovery, or via the mesh
```

## 132.9 The Tracking Platform's Evolution

**The order in which a system meets these decisions is fairly predictable,** and the tracking platform is a typical example. Each stage was triggered by evidence, not by anticipation.

| Stage | Shape | Trigger to move on |
|---|---|---|
| 1. Launch | Modular monolith (booking, tracking, billing, labels as modules), 2 instances, one PostgreSQL | Traffic growth on the public tracking API |
| 2. Scale out the stateless tier | Monolith x 12 behind a load balancer, autoscaled; PgBouncer; Redis cache for tracking lookups | Primary CPU at 70 percent during peaks |
| 3. Scale up the database | Primary moved to a much larger instance; two read replicas for ops dashboards | Scan event writes approaching the primary's write ceiling |
| 4. Extract by need | Scan ingestion and events to Cassandra plus Kafka; label rendering extracted (different runtime, RabbitMQ workers); monolith keeps booking and billing | Six teams; booking and tracking teams blocking each other's releases |
| 5. Selective microservices | Tracking, booking, billing, labels, notifications as services; billing stays on PostgreSQL with strong consistency; gRPC inside, REST outside | (Steady state; further splits only with a Section 132.2.5 signal) |

```mermaid
graph LR
    S1[1. Modular monolith<br/>2 instances, 1 DB] --> S2[2. Monolith x 12<br/>LB, PgBouncer, Redis]
    S2 --> S3[3. Bigger primary<br/>plus read replicas]
    S3 --> S4[4. Extract scan events<br/>Kafka, Cassandra<br/>and label rendering]
    S4 --> S5[5. Services per team<br/>where teams block<br/>each other]
```

```
  1. MODULAR MONOLITH        2 instances, one PostgreSQL
        | public API traffic grows
  2. HORIZONTAL APP TIER     monolith x 12, LB, PgBouncer, Redis cache
        | primary CPU 70 percent at peak
  3. VERTICAL DATABASE       bigger primary + 2 read replicas
        | scan event writes near the write ceiling
  4. EXTRACT BY NEED         scan events -> Kafka + Cassandra; labels -> own service
        | six teams blocking each other's releases
  5. SERVICES PER TEAM       tracking, booking, billing, labels, notifications

  Never: "rewrite as microservices" as a project. Always: one extraction, one reason.
```

**What the platform never did** is the instructive part: it never sharded PostgreSQL, because the high-volume dataset (scan events) moved to a store built for it, and everything left on PostgreSQL fit comfortably on one large primary.

## 132.10 Saying It in an Interview

| Decision | A good answer |
|---|---|
| Starting architecture | "I'd start with a modular monolith with a schema per module, because the team is small and the domain boundaries aren't proven yet. I'll keep module boundaries enforced so extraction stays cheap." |
| Extracting one service | "I'd extract scan ingestion first, because its write volume and scaling profile are completely different from booking, and it only needs to publish events." |
| Microservices at scale | "With twenty teams, coordination dominates, so services per capability, each owning its data, async events between them, sagas where a process spans services." |
| Scaling the API | "The API is stateless, so horizontal behind a load balancer with autoscaling on CPU and p99 latency; PgBouncer so fleet size doesn't multiply database connections." |
| Scaling the database | "Indexes and pooling first, then a larger instance, then replicas for reads. I'd only shard if writes exceed one primary, and I'd keep customer id on every table so that's possible." |

**Phrases that cost points:** "microservices for scalability" (a stateless monolith scales horizontally too), "we'll shard from day one" (without the write numbers that require it), "vertical scaling doesn't scale" (it scales a long way and preserves transactions), and any microservices design where two services read the same database.

## 132.11 Quick Reference

```
MONOLITH vs MICROSERVICES
  Decides:   does team coordination cost more than the distribution tax?
  Default:   MODULAR monolith: enforced modules, schema per module.
  Split for: independent release, very different scale profile, fault or
             compliance isolation, different runtime. One service, one reason.
  Never:     shared database between services (= distributed monolith).
  Arithmetic: 0.999^7 = 99.3 percent; tail latency compounds along chains.

VERTICAL vs HORIZONTAL
  Decides:   stateless? if not, have you hit one machine's ceiling?
  Stateless: horizontal from day one.
  Stateful:  fix queries -> pool -> bigger box -> cache -> replicas ->
             partition -> functional split -> shard.
  Hedge:     keep a partition key on big tables even with one database.

BOTH
  The distributed option removes a ceiling and adds a permanent tax.
  Pay the tax for a specific component with a specific reason.
```

| If the requirement says | Lean towards |
|---|---|
| "small team, new product, uncertain domain" | Modular monolith, horizontal stateless tier, one primary |
| "20 teams shipping independently" | Microservices with data ownership and async events |
| "one component is 50x the load of the rest" | Extract that component, or a role-based deployment |
| "must keep transactions across all orders" | Vertical database as long as possible |
| "writes beyond one primary, data keyed by tenant" | Shard by tenant (Ch 42) |
| "bursty traffic, 10x at peak" | Horizontal stateless tier with autoscaling and headroom (Ch 21) |

## 132.12 Further Reading

- Sam Newman, *Building Microservices* (2nd edition) and *Monolith to Microservices*, for extraction patterns including the strangler fig.
- Martin Fowler, "MonolithFirst" and "StranglerFigApplication", and the "Microservice Prerequisites" article.
- Shopify Engineering's posts on its modular monolith and on enforcing component boundaries in a large Rails codebase.
- The Amazon Prime Video technology blog post on consolidating its video quality monitoring service (2023), for a well-documented move in the other direction.
- Melvin Conway, "How Do Committees Invent?" (1968), the origin of Conway's law.
- The AWS Well-Architected Framework, reliability and performance efficiency pillars, for scaling guidance per tier.
- Spring Modulith and ArchUnit documentation, for boundary enforcement inside a Spring Boot monolith.
- In this book: Chapters 9 and 21 to 26 for scalability, scaling, statelessness, and the two architectures; 27, 28, and 63 for the infrastructure microservices need; 42 and 43 for sharding and partitioning; 56, 57, and 59 for event-driven design, CQRS, and sagas; and Chapters 99 and 141 for applying these trees in an interview and as an architecture checklist.

---

**Next chapter: Chapter 133, Diagram Catalogue.** Every major diagram in the book in one place, grouped by type (architecture, component, sequence, data flow, network, and request lifecycle) with the Mermaid source, a one-line caption, the chapter it comes from, and ASCII versions of the ones that matter most.
