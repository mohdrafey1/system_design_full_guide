# Chapter 133: Diagram Catalogue

This chapter collects the diagrams that carry the book, one per major topic, so that you can find, redraw, and adapt them without hunting through 132 chapters. Every entry has a one-line caption, the chapter that explains it, and the Mermaid source. The diagrams that matter most (the ones worth being able to draw from memory on a whiteboard) also have an ASCII version, because Mermaid does not render in Google Docs or on paper and because an interview whiteboard is closer to ASCII than to anything else. **Use it three ways.** As revision: read the captions in order, and for each one try to sketch the diagram before looking. As a toolkit: copy the Mermaid source into your own design documents and change the labels. As an index: Section 133.10 maps every chapter to its diagrams. The catalogue is organised by diagram type rather than by chapter, because choosing the right kind of diagram is itself a skill, and seeing every sequence diagram together shows what sequence diagrams are for.

## 133.1 How to Use This Catalogue

### 133.1.1 Six kinds of diagram, and the question each answers

**Each diagram type answers exactly one question.** A diagram that tries to answer two becomes unreadable, which is the most common failure of diagrams in design documents and interviews.

| Type | Question it answers | Mermaid form | Use it when |
|---|---|---|---|
| **Architecture** | What are the major parts and how are they connected? | `graph` / `flowchart` | Opening a design, showing the whole system |
| **Component** | What is inside one part, and how does it work? | `graph`, `stateDiagram-v2`, `classDiagram` | Deep dive on one box from the architecture diagram |
| **Sequence** | In what order do things happen across parts? | `sequenceDiagram` | Protocols, failure handling, anything with timing |
| **Data flow** | Where does data go, and how is it transformed? | `graph LR` | Pipelines, replication, CDC, analytics |
| **Network** | How do packets get from the user to the server? | `graph` with subgraphs | DNS, regions, VPCs, TLS, protocol stacks |
| **Request lifecycle** | What happens to one request, end to end, and what does each hop cost? | `sequenceDiagram` or `graph` | Latency budgets, debugging, interviews |

**In an interview, draw them in this order:** architecture first (two minutes, boxes and arrows), then one request lifecycle through it (proves the boxes connect correctly), then sequence diagrams only for the two or three hard parts the interviewer picks. Component diagrams come out when you are asked "how does that box actually work".

### 133.1.2 Conventions used in every diagram

```
SHAPES (Mermaid)                         SHAPES (ASCII)
  [Service]        a process              [ service ]     a process
  [(Database)]     persistent store       (( store ))     persistent store
  {Decision}       a branch               < decision >    a branch
  -->              synchronous call        --->            synchronous call
  -.->             async or background     - - ->          async or background
  ==>              the hot path            ===>            the hot path

LABELS
  Name the PROTOCOL on edges where it matters: gRPC, REST, Kafka, SQL.
  Name the KEY on partitioned stores: "partitioned by shipment_id".
  Put numbers where they decide something: QPS, p99, replication factor.
```

### 133.1.3 Mermaid gotchas worth knowing

| Gotcha | Fix |
|---|---|
| Parentheses inside `[ ]` break the parser in many versions | Quote the label: `A["Gateway (L7)"]` |
| A node labelled exactly `end` breaks flowcharts | Capitalise it or rephrase |
| Line breaks inside labels | `<br/>` |
| A label starting with `/` becomes a parallelogram | Quote it: `A["/v1/shipments"]` |
| Semicolons in sequence messages end the statement | Use commas |
| Large diagrams become unreadable | Split by question (Section 133.1.1), not by size |

## 133.2 Architecture Diagrams

### 133.2.1 The baseline web system

*The minimum shape of almost every system in the book: DNS, a load balancer, stateless instances, a cache, and a database. Chapter 1.*

```mermaid
graph TD
    U[Users] --> DNS[DNS]
    U --> LB[Load balancer]
    LB --> A1[App instance 1]
    LB --> A2[App instance 2]
    LB --> A3[App instance N]
    A1 --> C[(Cache)]
    A2 --> C
    A3 --> C
    A1 --> DB[(Primary DB)]
    A2 --> DB
    A3 --> DB
    DB -.->|replication| R[(Replica)]
```

```
        users
          |  (DNS resolves the name to the load balancer)
          v
   [ load balancer ]
      /     |     \
  [app 1] [app 2] [app N]      stateless: any instance serves any request
      \     |     /
       \    |    /
   (( cache ))  (( primary DB )) - - -> (( replica ))
```

### 133.2.2 The tracking platform, high level

*The running system of the book: public API, internal services, PostgreSQL, Redis, Kafka, Cassandra for scan events. Chapter 2, with the data choices from Chapter 130.*

```mermaid
graph TD
    P[Partners and customers] --> CDN[CDN]
    CDN --> GW[API gateway<br/>auth, rate limits]
    S[Depot scanners] -->|WebSocket| ING[Scan ingest service]
    GW --> TR[Tracking service]
    GW --> BK[Booking service]
    BK --> PG[(PostgreSQL<br/>bookings, billing,<br/>shipments)]
    TR --> RD[(Redis<br/>tracking lookups)]
    TR --> CS[(Cassandra<br/>scan events by shipment)]
    ING --> K[(Kafka<br/>scan-events)]
    K --> TR
    K --> NT[Notification service]
    K --> AN[Analytics]
    BK -.->|booking confirmed| K
    K --> LB2[Label service]
    LB2 --> RMQ[(RabbitMQ<br/>render jobs)]
```

```
   partners, customers                       depot scanners
          |                                        | WebSocket
        [CDN]                               [ scan ingest ]
          |                                        |
   [ API gateway: auth, rate limits ]              v
       |                 |                 (( KAFKA scan-events ))
 [ tracking svc ]   [ booking svc ]          |      |       |      |
   |        |            |                tracking notify analytics labels
 ((Redis)) ((Cassandra)) ((PostgreSQL))                            |
  lookups   scan events   bookings,                         ((RabbitMQ))
            by shipment   billing                            render jobs
                             |
                  "booking confirmed" - - -> Kafka
```

### 133.2.3 Modular monolith and microservices

*The same three domains deployed as one unit with enforced modules, and as services each owning its data. Chapters 25, 26, and 132.*

```mermaid
graph LR
    subgraph MM [Modular monolith]
        B1[booking module] --> API1[tracking public API]
        BL1[billing module] --> API1
        API1 --> T1[tracking module]
    end
    MM --> DB1[(One DB<br/>schema per module)]

    subgraph MS [Microservices]
        B2[Booking svc] --> DB2[(booking DB)]
        T2[Tracking svc] --> DB3[(tracking DB)]
        BL2[Billing svc] --> DB4[(billing DB)]
        B2 -.->|events| K2[(Kafka)]
        K2 -.-> T2
        K2 -.-> BL2
    end
```

### 133.2.4 Service mesh

*Sidecar proxies carry every call between services, enforcing mTLS, retries, and telemetry, configured by a control plane. Chapter 27.*

```mermaid
graph LR
    CP[Control plane<br/>config, certificates] -.-> PA
    CP -.-> PB
    subgraph PodA [Pod: booking]
        A[booking app] --> PA[sidecar proxy]
    end
    subgraph PodB [Pod: tracking]
        PB[sidecar proxy] --> B[tracking app]
    end
    PA -->|mTLS, retries, timeouts| PB
    PA -.->|metrics, traces| O[Observability]
    PB -.-> O
```

### 133.2.5 API gateway and backends for frontends

*One gateway at the edge handles auth, rate limits, and routing; a BFF per client type shapes responses. Chapter 28.*

```mermaid
graph TD
    W[Web app] --> GW[API gateway<br/>TLS, auth, rate limit, routing]
    M[Mobile app] --> GW
    PR[Partner integrations] --> GW
    GW --> BFFW[Web BFF<br/>GraphQL]
    GW --> BFFM[Mobile BFF]
    GW --> PUB[Public REST API]
    BFFW --> SV[Internal services<br/>gRPC]
    BFFM --> SV
    PUB --> SV
```

### 133.2.6 Multi-region active-passive

*One region serves traffic while a second holds replicated data and warm capacity, ready for failover. Chapters 10 and 13.*

```mermaid
graph TD
    U[Users] --> DNS[DNS with health checks]
    DNS ==>|active| R1LB[Region A load balancer]
    DNS -.->|on failover| R2LB[Region B load balancer]
    R1LB --> R1A[Region A app fleet]
    R2LB --> R2A[Region B app fleet<br/>scaled down, warm]
    R1A --> R1DB[(Region A primary)]
    R2A --> R2DB[(Region B replica)]
    R1DB -.->|async replication| R2DB
```

```
                         users
                           |
                 [ DNS with health checks ]
                  active /          \ on failover
           REGION A                   REGION B
     [ load balancer ]           [ load balancer ]
     [ app fleet, full ]         [ app fleet, warm, scaled down ]
     (( primary DB )) - - async - -> (( replica DB ))

  RPO = replication lag at the moment of failure
  RTO = detection + DNS TTL + promotion + scale-up
```

### 133.2.7 Event-driven architecture

*Services announce facts to a log; consumers react independently, so the producer never knows who listens. Chapter 56.*

```mermaid
graph LR
    BK[Booking service] -->|BookingConfirmed| K[(Kafka)]
    ING[Scan ingest] -->|ParcelScanned| K
    K --> TR[Tracking<br/>updates status]
    K --> NT[Notifications<br/>sends SMS]
    K --> BI[Billing<br/>raises invoice]
    K --> SE[Search indexer]
    K --> WH[Warehouse<br/>analytics]
```

### 133.2.8 CQRS

*Writes go to a normalised model that enforces invariants; reads come from projections built for each query. Chapter 57.*

```mermaid
graph LR
    C[Client] -->|commands| CMD[Command handler]
    CMD --> WDB[(Write model<br/>PostgreSQL, normalised)]
    WDB -.->|outbox or CDC| K[(Event stream)]
    K -.-> P1[Projector]
    P1 --> RDB1[(Read model<br/>shipment summary)]
    K -.-> P2[Projector]
    P2 --> RDB2[(Search index)]
    C -->|queries| Q[Query handler]
    Q --> RDB1
    Q --> RDB2
```

```
   client
    |   \
 commands  queries
    |        \
 [ command    [ query handler ] ----> (( read model: summaries ))
   handler ]                    \---> (( search index ))
    |                                       ^       ^
 (( write model ))                          |       |
    | outbox / CDC                    [projector] [projector]
    +- - - - -> (( event stream )) - - - -+- - - - - -+

  Reads are eventually consistent with writes. The lag is the price.
```

### 133.2.9 Event sourcing

*State is never stored directly; it is derived by replaying an append-only sequence of events, with snapshots for speed. Chapter 58.*

```mermaid
graph LR
    CMD[Command: record scan] --> AGG[Shipment aggregate]
    AGG -->|load events| ES[(Event store<br/>append only)]
    AGG -->|append new event| ES
    ES --> SNAP[(Snapshots every<br/>N events)]
    ES -.-> PROJ[Projections]
    PROJ --> V1[(Current status view)]
    PROJ --> V2[(Audit timeline)]
```

### 133.2.10 CDN in front of an origin

*Edge locations serve cached content close to users and shield the origin, with an optional mid-tier shield. Chapter 32.*

```mermaid
graph TD
    U1[User, Europe] --> E1[Edge PoP Frankfurt]
    U2[User, Asia] --> E2[Edge PoP Singapore]
    E1 -->|miss| SH[Origin shield]
    E2 -->|miss| SH
    SH -->|miss| O[Origin<br/>load balancer and app]
    E1 -.->|hit: served at the edge| U1
```

## 133.3 Component Diagrams

### 133.3.1 Layer 4 and layer 7 load balancing

*L4 balances connections without reading them; L7 terminates TLS and routes each request by path, header, or load. Chapter 30.*

```mermaid
graph TD
    subgraph L4 [Layer 4]
        C1[Client] -->|TCP connection| LB4[L4 balancer<br/>hash of IP and port]
        LB4 --> B1[Backend 1]
        LB4 --> B2[Backend 2]
    end
    subgraph L7 [Layer 7]
        C2[Client] -->|HTTPS| LB7[L7 balancer<br/>terminates TLS,<br/>least requests]
        LB7 -->|"/v1/shipments"| T[Tracking pool]
        LB7 -->|"/v1/bookings"| BK[Booking pool]
    end
```

### 133.3.2 Reverse proxy

*A reverse proxy sits in front of servers to terminate TLS, compress, cache, and buffer slow clients. Chapter 29.*

```mermaid
graph LR
    C[Clients] --> RP[Reverse proxy<br/>TLS termination<br/>compression<br/>response cache<br/>request buffering]
    RP --> A1[App 1]
    RP --> A2[App 2]
    RP -.-> CACHE[(Proxy cache)]
```

### 133.3.3 Redis Cluster

*Keys hash to 16,384 slots spread over primaries, each with an asynchronous replica; clients are redirected with MOVED. Chapter 35.*

```mermaid
graph TD
    CL[Cluster-aware client<br/>CRC16 key mod 16384] --> P1[Primary 1<br/>slots 0 to 5460]
    CL --> P2[Primary 2<br/>slots 5461 to 10922]
    CL --> P3[Primary 3<br/>slots 10923 to 16383]
    P1 -.->|async| R1[Replica 1]
    P2 -.->|async| R2[Replica 2]
    P3 -.->|async| R3[Replica 3]
```

### 133.3.4 Memcached with client-side sharding

*Servers know nothing about each other; every client maps keys to servers with the same consistent hash ring. Chapter 36.*

```mermaid
graph LR
    A1[App instance<br/>client ring] --> M1[memcached 1]
    A1 --> M2[memcached 2]
    A1 --> M3[memcached 3]
    A2[App instance<br/>same ring] --> M1
    A2 --> M2
    A2 --> M3
    A1 -->|miss| DB[(Database)]
```

### 133.3.5 Kafka: topics, partitions, replicas, consumer groups

*A topic is split into partitions, each led by one broker and replicated to followers; each consumer group reads every partition independently. Chapter 53.*

```mermaid
graph TD
    PR[Producer<br/>key = shipment_id] --> P0L[Partition 0 leader<br/>broker 1]
    PR --> P1L[Partition 1 leader<br/>broker 2]
    PR --> P2L[Partition 2 leader<br/>broker 3]
    P0L -.->|replicate| P0F[P0 followers<br/>brokers 2, 3]
    P1L -.->|replicate| P1F[P1 followers<br/>brokers 3, 1]
    P2L -.->|replicate| P2F[P2 followers<br/>brokers 1, 2]
    subgraph G1 [Group: tracking]
        C1[consumer A]
        C2[consumer B]
    end
    subgraph G2 [Group: notifications]
        C3[consumer C]
    end
    P0L --> C1
    P1L --> C1
    P2L --> C2
    P0L --> C3
    P1L --> C3
    P2L --> C3
```

```
  producer (key = shipment_id -> same partition -> per-shipment order)
      |              |              |
  [ P0 leader ]  [ P1 leader ]  [ P2 leader ]      topic: scan-events
   broker 1       broker 2       broker 3
      | ISR          | ISR          | ISR            acks=all, min.insync.replicas=2
   b2, b3          b3, b1         b1, b2

  GROUP tracking:       A <- P0, P1     B <- P2     (consumers <= partitions)
  GROUP notifications:  C <- P0, P1, P2             (independent offsets)

  Reading does not remove anything. Each group has its own position.
```

### 133.3.6 RabbitMQ: exchanges, queues, dead lettering

*Producers publish to an exchange; bindings route to queues; failed messages go to a dead letter exchange and return after a delay. Chapter 54.*

```mermaid
graph LR
    PR[Producer<br/>routing key label.render.dhl] --> EX{{Topic exchange}}
    EX -->|label.render.dhl| Q1[queue: render.dhl]
    EX -->|label.render.ups| Q2[queue: render.ups]
    EX -->|all label events| Q3[queue: audit]
    Q1 --> W1[Workers]
    W1 -.->|nack| DLX{{Dead letter exchange}}
    DLX --> RQ[retry queue<br/>TTL 30 s]
    RQ -.->|expires, re-routed| EX
    DLX --> PQ[parking queue<br/>after max attempts]
```

### 133.3.7 Consistent hashing ring

*Keys and nodes hash onto one ring; a key belongs to the next node clockwise, and virtual nodes even out the load. Chapter 50.*

```mermaid
graph LR
    K1((key A)) --> NA1[node A, vnode 1]
    K2((key B)) --> NB1[node B, vnode 1]
    K3((key C)) --> NC1[node C, vnode 1]
    K4((key D)) --> NA2[node A, vnode 2]
    NA1 -.-> NB1
    NB1 -.-> NC1
    NC1 -.-> NA2
    NA2 -.-> NB2[node B, vnode 2]
    NB2 -.-> NA1
```

```
                 0 / 2^32
           A1 .-------------. B1
            /    key A ->     \           key -> next vnode clockwise
       B2  |                   |  C1
            \     <- key D    /           add node D: only keys between
           A2 '-------------' C2          D's predecessor and D move

  Without vnodes: 3 nodes, uneven arcs, one node may own 50 percent.
  With 100+ vnodes per node: arcs average out, removal spreads load evenly.
```

### 133.3.8 Bloom filter in front of a store

*A compact bit array answers "definitely not present" without touching disk; "maybe present" falls through to the store. Chapter 49.*

```mermaid
graph LR
    Q[Lookup tracking code] --> BF{Bloom filter<br/>k hash functions}
    BF -->|any bit 0:<br/>definitely absent| NO[Return 404<br/>no disk read]
    BF -->|all bits 1:<br/>maybe present| ST[(Store lookup)]
    ST -->|found| YES[Return shipment]
    ST -->|not found| FP[False positive<br/>rate set by m, n, k]
```

### 133.3.9 Circuit breaker state machine

*Closed passes calls and counts failures; Open fails fast; Half-open lets a few probes through to test recovery. Chapter 60.*

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: failure rate over threshold in the window
    Open --> HalfOpen: wait duration elapsed
    HalfOpen --> Closed: probe calls succeed
    HalfOpen --> Open: any probe fails
    Closed --> Closed: success, or failures under threshold
```

```
            failure rate > threshold
   +--------+  ------------------------>  +------+
   | CLOSED |                             | OPEN |  fail fast, run fallback
   +--------+  <---+                      +------+
       ^           |                          |
       |      probes succeed            wait duration elapses
       |           |                          v
       |       +-----------+  probe fails  +-----------+
       +-------| HALF-OPEN |  -----------> |   OPEN    |
               +-----------+               +-----------+
            a few trial calls only
```

### 133.3.10 Rate limiting layers

*Limits are enforced at several layers with different purposes, rejecting as early and cheaply as possible. Chapter 62 (full diagram in Section 62.6).*

```mermaid
graph TD
    C[Clients] --> E[Edge: per-IP flood limit]
    E --> G[Gateway: per-API-key token bucket]
    G --> S[Service: per-endpoint cost limit]
    S --> AC{Admission control:<br/>shed by priority}
    AC --> DB[(Database pool:<br/>concurrency limit)]
    G -.-> R[(Redis buckets,<br/>local plus sync)]
```

### 133.3.11 Observability pipeline

*Applications emit logs, metrics, and traces through a collector into separate backends, joined by trace id. Chapter 64.*

```mermaid
graph LR
    APP[Spring Boot services<br/>OpenTelemetry SDK] --> COL[OTel collector<br/>batch, sample, enrich]
    COL --> M[(Metrics store<br/>Prometheus)]
    COL --> L[(Log store)]
    COL --> T[(Trace store)]
    M --> AL[Alerting on SLOs]
    M --> DASH[Dashboards]
    L --> DASH
    T --> DASH
```

### 133.3.12 Service discovery

*Instances register with a registry and renew a lease; clients or load balancers query it to find healthy instances. Chapter 63.*

```mermaid
graph LR
    I1[tracking instance 1] -->|register, heartbeat| REG[(Service registry)]
    I2[tracking instance 2] -->|register, heartbeat| REG
    CL[booking service] -->|lookup tracking| REG
    REG -->|healthy instances| CL
    CL -->|direct call| I1
    CL -->|direct call| I2
```

## 133.4 Sequence Diagrams

### 133.4.1 Cache-aside read, and invalidation on write

*Reads check the cache, fall back to the database, and populate; writes update the database and then delete the cache key. Chapters 33 and 34.*

```mermaid
sequenceDiagram
    participant A as App
    participant C as Redis
    participant D as PostgreSQL

    A->>C: GET shipment:SHP-88412
    C-->>A: miss
    A->>D: SELECT shipment
    D-->>A: row
    A->>C: SET shipment:SHP-88412 EX 300
    Note over A,D: write path
    A->>D: UPDATE shipment SET status
    D-->>A: committed
    A->>C: DEL shipment:SHP-88412
    Note over A,C: delete after commit, never before.<br/>A TTL bounds any race that slips through.
```

```
  READ                                   WRITE
  app -> cache: GET key                  app -> DB: UPDATE ... (commit)
     hit  -> return                      app -> cache: DEL key   (AFTER commit)
     miss -> DB: SELECT                  next read repopulates from the DB
          -> cache: SET key EX ttl
          -> return                      Delete, do not update: two concurrent
                                         updates can SET in the wrong order.
```

### 133.4.2 Idempotent POST with an idempotency key

*The first request does the work and stores the response under the key; a retry with the same key returns the stored response. Chapter 20.*

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Booking service
    participant D as PostgreSQL

    C->>S: POST /bookings, Idempotency-Key K1
    S->>D: INSERT idempotency K1 status in_progress
    S->>D: create booking and charge, same transaction
    S->>D: UPDATE K1 with response 201
    S--xC: response lost on the network
    C->>S: retry POST /bookings, Idempotency-Key K1
    S->>D: SELECT K1
    D-->>S: completed, stored response
    S-->>C: 201, same booking id, no second charge
```

### 133.4.3 Retry with exponential backoff and jitter

*Transient failures are retried with growing, randomised delays within a total deadline, and only for idempotent operations. Chapter 61.*

```mermaid
sequenceDiagram
    participant C as Caller
    participant S as Dependency

    C->>S: attempt 1
    S-->>C: 503
    Note over C: sleep random 0 to 100 ms
    C->>S: attempt 2
    S-->>C: timeout
    Note over C: sleep random 0 to 200 ms
    C->>S: attempt 3
    S-->>C: 200
    Note over C,S: cap attempts, respect the overall deadline,<br/>retry only idempotent calls, honour Retry-After
```

### 133.4.4 Leader failover

*Followers detect a silent leader, elect the most up-to-date candidate, fence the old leader, and clients are redirected. Chapters 44 and 48.*

```mermaid
sequenceDiagram
    participant L as Old leader
    participant F1 as Follower 1
    participant F2 as Follower 2
    participant DCS as Consensus store
    participant P as Proxy

    L--xDCS: leader lease not renewed
    F1->>DCS: lease expired, attempt to acquire
    F1->>F2: compare replay positions
    F2-->>F1: behind F1
    DCS-->>F1: lease granted, F1 is leader
    F1->>F1: promote, new timeline
    F2->>F1: follow new leader
    DCS-->>P: leader changed to F1
    P->>F1: route writes here
    Note over L: on return, old leader sees it lost the lease,<br/>demotes itself and rejoins as a follower
```

```
  t0  leader stops renewing its lease in the consensus store (etcd / ZooKeeper)
  t1  lease expires (detection time = lease TTL)
  t2  most up-to-date follower acquires the lease      <- only ONE can
  t3  it promotes itself; other followers re-point to it
  t4  proxy / service discovery sees the change; writes go to the new leader
  t5  old leader returns, sees it lost the lease, demotes: FENCED

  Write unavailability  = t1 + t2..t4   (seconds, typically)
  Data loss             = async replication lag at t0 (bounded by
                          maximum_lag_on_failover, or zero with a sync follower)
```

### 133.4.5 Quorum write and read with read repair

*With N=3, W=2, R=2, every read set overlaps every write set; a stale replica found during a read is repaired. Chapter 46.*

```mermaid
sequenceDiagram
    participant C as Coordinator
    participant R1 as Replica 1
    participant R2 as Replica 2
    participant R3 as Replica 3

    C->>R1: write v2
    C->>R2: write v2
    C->>R3: write v2
    R1-->>C: ack
    R2-->>C: ack
    Note over C: W=2 reached, success. R3 missed the write.
    C->>R2: read
    C->>R3: read
    R2-->>C: v2
    R3-->>C: v1
    Note over C: R=2, newest wins, return v2
    C->>R3: read repair, write v2
```

### 133.4.6 Distributed lock with a fencing token

*The lock service issues an increasing token with each grant; the storage rejects writes carrying an older token, so a paused client cannot corrupt data. Chapter 51.*

```mermaid
sequenceDiagram
    participant A as Client A
    participant B as Client B
    participant L as Lock service
    participant S as Storage

    A->>L: acquire lock
    L-->>A: granted, token 33
    Note over A: long GC pause, lease expires
    B->>L: acquire lock
    L-->>B: granted, token 34
    B->>S: write, token 34
    S-->>B: ok, highest token now 34
    A->>S: write, token 33
    S-->>A: rejected, token 33 is older than 34
```

### 133.4.7 Two-phase commit

*A coordinator asks every participant to prepare, then commits only if all voted yes; a coordinator failure after prepare blocks participants. Chapter 52.*

```mermaid
sequenceDiagram
    participant TC as Coordinator
    participant P1 as Participant 1
    participant P2 as Participant 2

    TC->>P1: PREPARE
    TC->>P2: PREPARE
    P1-->>TC: YES, locks held
    P2-->>TC: YES, locks held
    TC->>TC: write COMMIT decision to log
    TC->>P1: COMMIT
    TC->>P2: COMMIT
    P1-->>TC: done
    P2-->>TC: done
    Note over TC,P2: if the coordinator dies after PREPARE,<br/>participants hold locks and cannot decide alone
```

### 133.4.8 Orchestrated saga with compensation

*An orchestrator runs local transactions in order; when a step fails, it runs compensations for completed steps in reverse. Chapter 59.*

```mermaid
sequenceDiagram
    participant O as Booking orchestrator
    participant W as Warehouse service
    participant P as Payment service
    participant L as Label service

    O->>W: reserve slot
    W-->>O: reserved R-19
    O->>P: charge customer
    P-->>O: charged CH-551
    O->>L: create label
    L-->>O: failed, carrier rejected address
    Note over O: compensate in reverse order
    O->>P: refund CH-551
    P-->>O: refunded
    O->>W: release slot R-19
    W-->>O: released
    Note over O: booking state FAILED, customer notified.<br/>Every step and compensation is idempotent.
```

```
  ORCHESTRATOR             forward steps            compensations (reverse)
     |--> warehouse: reserve slot      OK  ......... release slot   <--+
     |--> payment:   charge            OK  ......... refund         <--+
     |--> label:     create label      FAIL ------------------------>--+
     |
  booking -> FAILED, customer notified

  Rules: each step is a LOCAL transaction; each step and each compensation
  is IDEMPOTENT (retries happen); the orchestrator's state is persisted
  so a crash mid-saga resumes rather than forgets. Intermediate states
  are VISIBLE: the slot was reserved for a few seconds.
```

### 133.4.9 Linearizable write through consensus

*A write is committed once a majority of the Raft group has persisted it; reads confirm leadership before answering. Chapter 19.*

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Leader
    participant F1 as Follower 1
    participant F2 as Follower 2

    C->>L: put tracking-code-range 900000
    L->>F1: AppendEntries term 7 index 412
    L->>F2: AppendEntries term 7 index 412
    F1-->>L: persisted
    Note over L: majority 2 of 3, commit index 412
    L-->>C: ok
    F2-->>L: persisted
    C->>L: linearizable read
    L->>F1: heartbeat, confirm still leader
    F1-->>L: ack
    L-->>C: value at or after index 412
```

### 133.4.10 OAuth2 authorization code with PKCE

*The client proves possession of a secret verifier when exchanging the code, so an intercepted code is useless. Chapter 67.*

```mermaid
sequenceDiagram
    participant U as User browser
    participant APP as Client app
    participant AS as Authorization server
    participant API as Resource API

    APP->>APP: create code_verifier, code_challenge = SHA256 of it
    APP->>U: redirect to AS with code_challenge
    U->>AS: login and consent
    AS-->>U: redirect back with authorization code
    U->>APP: code
    APP->>AS: exchange code plus code_verifier
    AS->>AS: hash verifier, compare with challenge
    AS-->>APP: access token JWT, refresh token
    APP->>API: request with Bearer access token
    API->>API: verify JWT signature, expiry, audience, scopes
    API-->>APP: 200
```

```
  client app                 browser                auth server            API
     | verifier V, challenge C = SHA256(V)
     |---- redirect (C) ------>|---- login, consent ---->|
     |                         |<--- redirect + CODE ----|
     |<--------- CODE ---------|
     |---------------- CODE + V ------------------------>|  SHA256(V) == C ?
     |<--------------- access JWT + refresh token -------|
     |---------------------------- Bearer JWT --------------------------->|
     |                          verify signature, exp, aud, scope locally |
     |<------------------------------- 200 -------------------------------|

  An attacker who steals CODE lacks V, so the exchange fails.
```

### 133.4.11 TLS 1.3 handshake

*Key exchange happens in the first round trip, so application data can flow after one RTT, or zero on resumption. Chapter 68.*

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server

    C->>S: ClientHello, key share, supported ciphers
    S-->>C: ServerHello, key share
    S-->>C: encrypted: certificate, CertificateVerify, Finished
    Note over C: verify certificate chain and signature
    C->>S: encrypted: Finished
    C->>S: application data, HTTP request
    S-->>C: application data, HTTP response
    Note over C,S: 1 RTT before data. 0-RTT resumption is possible<br/>but replayable, so only for idempotent requests.
```

### 133.4.12 Distributed trace propagation

*Each hop creates a child span and forwards the trace context header, so one trace id ties the whole request together. Chapter 65.*

```mermaid
sequenceDiagram
    participant GW as Gateway
    participant TR as Tracking service
    participant RD as Redis
    participant CS as Cassandra

    Note over GW: root span, trace id 4bf9
    GW->>TR: traceparent 00-4bf9-span01-01
    Note over TR: child span 02, parent 01
    TR->>RD: GET, span 03
    RD-->>TR: miss
    TR->>CS: SELECT events, span 04
    CS-->>TR: rows
    TR-->>GW: 200
    Note over GW,CS: all spans exported with trace id 4bf9,<br/>sampled by the decision made at the root
```

### 133.4.13 WebSocket upgrade, and SSE resume

*A WebSocket starts as an HTTP request and switches protocols; SSE stays HTTP and resumes from the last event id after a drop. Chapters 73 and 74.*

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Server

    B->>S: GET /ws/scanner, Upgrade websocket, Sec-WebSocket-Key
    S-->>B: 101 Switching Protocols, Sec-WebSocket-Accept
    B->>S: frame: scan
    S-->>B: frame: accepted
    Note over B,S: SSE, on another page
    B->>S: GET /v1/shipments/SHP-88412/stream, Accept text/event-stream
    S-->>B: id 41, event scan, data
    S--xB: connection drops
    B->>S: reconnect, Last-Event-ID 41
    S-->>B: id 42, events since 41, then live
```

### 133.4.14 gRPC deadline propagation

*The remaining deadline travels with each call, so downstream services stop work the caller has already abandoned. Chapter 70.*

```mermaid
sequenceDiagram
    participant G as Gateway
    participant B as Booking
    participant P as Pricing
    participant W as Warehouse

    G->>B: CreateBooking, deadline 800 ms
    B->>P: Quote, deadline about 750 ms remaining
    P-->>B: quote after 120 ms
    B->>W: Reserve, deadline about 620 ms remaining
    Note over W: slow, exceeds remaining deadline
    W-->>B: DEADLINE_EXCEEDED
    B-->>G: DEADLINE_EXCEEDED, no work done after the caller gave up
```

## 133.5 Data Flow Diagrams

### 133.5.1 Synchronous and asynchronous replication

*Synchronous replication waits for a follower before acknowledging; asynchronous acknowledges first and loses the lag on failover. Chapter 41.*

```mermaid
graph LR
    C[Client write] --> L[(Leader)]
    L ==>|sync: wait for ack| F1[(Sync follower)]
    L -.->|async: do not wait| F2[(Async follower)]
    L -.->|async| F3[(Async follower)]
    F1 -->|ack| L
    L -->|ack after sync follower| C
```

### 133.5.2 Read replicas with consistency-aware routing

*Reads go to replicas unless the caller needs to see its own recent write, in which case they go to a caught-up replica or the primary. Chapter 47.*

```mermaid
graph TD
    A[App] -->|writes| P[(Primary)]
    P -.->|WAL stream| R1[(Replica 1)]
    P -.->|WAL stream| R2[(Replica 2)]
    A --> RT{Read router}
    RT -->|no freshness token| R1
    RT -->|no freshness token| R2
    RT -->|token LSN not yet replayed| P
```

### 133.5.3 Sharding with a routing layer

*A shard key maps each record to one shard through a lookup or hash; queries without the key must fan out to every shard. Chapter 42.*

```mermaid
graph TD
    A[App] --> RT[Shard router<br/>hash of customer_id]
    RT -->|customers 0 to 24 percent| S1[(Shard 1)]
    RT -->|25 to 49| S2[(Shard 2)]
    RT -->|50 to 74| S3[(Shard 3)]
    RT -->|75 to 99| S4[(Shard 4)]
    A -.->|query without shard key:<br/>scatter-gather| S1
    A -.-> S2
    A -.-> S3
    A -.-> S4
```

```
                    app
                     |
         [ shard router: hash(customer_id) ]
          /         |          |         \
   (( shard 1 )) (( shard 2 )) (( shard 3 )) (( shard 4 ))
   each a leader-follower group of its own

  query WITH the shard key    -> one shard          (cheap)
  query WITHOUT the shard key -> all shards, merge  (scatter-gather, slow)
  cross-shard transaction     -> saga or 2PC        (avoid by choosing the key)
```

### 133.5.4 Range and hash partitioning

*Range partitioning keeps adjacent keys together for scans but creates hot spots; hash partitioning spreads load but loses range queries. Chapter 43.*

```mermaid
graph LR
    subgraph Range [Range partitioning by date]
        RK[scanned_at] --> RP1[2026-10]
        RK --> RP2[2026-11]
        RK --> RP3[2026-12, all new writes: HOT]
    end
    subgraph Hash [Hash partitioning by shipment_id]
        HK[hash of shipment_id] --> HP1[partition 0]
        HK --> HP2[partition 1]
        HK --> HP3[partition 2, writes spread evenly]
    end
```

### 133.5.5 Transactional outbox and change data capture

*The service writes business data and an outbox row in one transaction; a relay or CDC connector publishes the outbox to Kafka. Chapters 52 and 56.*

```mermaid
graph LR
    S[Booking service] -->|one transaction| DB[(PostgreSQL<br/>bookings + outbox)]
    DB -.->|WAL| CDC[CDC connector<br/>Debezium]
    CDC --> K[(Kafka<br/>booking-events)]
    K --> C1[Billing]
    K --> C2[Labels]
    K --> C3[Search index]
```

```
  booking service
      | BEGIN
      |   INSERT INTO bookings ...
      |   INSERT INTO outbox (aggregate_id, type, payload) ...
      | COMMIT                       <- both or neither: no dual write
      v
  (( PostgreSQL )) -- WAL --> [ CDC connector ] --> (( Kafka )) --> consumers

  Delivery is AT LEAST ONCE: consumers dedupe by event id (Ch 20).
  Ordering is per aggregate: use aggregate_id as the Kafka key.
```

### 133.5.6 Pub/sub fan-out

*A publisher sends once to a topic; the broker delivers a copy to every subscription, each consumed independently. Chapter 55.*

```mermaid
graph LR
    PUB[Publisher] --> T[(Topic:<br/>shipment-delivered)]
    T --> S1[Subscription: email]
    T --> S2[Subscription: survey]
    T --> S3[Subscription: billing]
    S1 --> W1[Email workers]
    S2 --> W2[Survey workers]
    S3 --> W3[Billing workers]
```

### 133.5.7 Multi-leader replication and a conflict

*Each region accepts writes locally and replicates to the others; concurrent writes to the same row conflict and must be merged. Chapter 45.*

```mermaid
graph LR
    UE[Users in Europe] --> LE[(Leader EU)]
    UA[Users in US] --> LA[(Leader US)]
    LE <-.->|async, both ways| LA
    LE --> CF{Same row changed<br/>in both regions?}
    LA --> CF
    CF -->|yes| RES[Resolve: LWW,<br/>custom merge, or CRDT]
    CF -->|no| OK[Apply]
```

### 133.5.8 From requirements to capacity

*Estimation flows from users to requests to storage, memory, and bandwidth, each derived from the previous with stated assumptions. Chapters 75 to 79.*

```mermaid
graph LR
    U[Daily active users] --> Q[Requests per user per day]
    Q --> QPS[Average QPS<br/>divide by 86,400]
    QPS --> PK[Peak QPS<br/>times 2 to 10]
    PK --> RW[Read and write split<br/>Ch 76]
    RW --> ST[Storage per year<br/>writes times size<br/>Ch 77]
    RW --> MEM[Cache memory<br/>hot set times size<br/>Ch 78]
    PK --> BW[Bandwidth<br/>QPS times payload<br/>Ch 79]
    ST --> SRV[Servers, shards,<br/>replicas]
    MEM --> SRV
    BW --> SRV
```

## 133.6 Network Diagrams

### 133.6.1 DNS resolution

*A recursive resolver walks root, TLD, and authoritative servers, caching each answer for its TTL. Chapter 31.*

```mermaid
sequenceDiagram
    participant B as Browser
    participant OS as OS stub resolver
    participant R as Recursive resolver
    participant Root as Root server
    participant TLD as .com TLD server
    participant A as Authoritative server

    B->>OS: api.tracking.example
    OS->>R: query, cache miss
    R->>Root: where is .com?
    Root-->>R: TLD servers
    R->>TLD: where is tracking.example?
    TLD-->>R: authoritative servers
    R->>A: A record for api.tracking.example
    A-->>R: 203.0.113.10, TTL 60
    R-->>OS: 203.0.113.10, cached for 60 s
    OS-->>B: 203.0.113.10
```

```
  browser cache -> OS cache -> recursive resolver (ISP or 8.8.8.8 / 1.1.1.1)
                                   |  cache miss
                                   |--> root:          "ask the .com servers"
                                   |--> .com TLD:      "ask ns1.tracking.example"
                                   |--> authoritative: "203.0.113.10, TTL 60"
                                   v
                          every layer caches for the TTL

  Failover speed is bounded by the TTL, and by resolvers and clients
  that ignore it. Low TTL = faster failover, more queries.
```

### 133.6.2 VPC layout: public and private subnets

*Only the load balancer lives in public subnets; services and databases sit in private subnets across availability zones, with egress through NAT. Chapters 29, 30, and 68.*

```mermaid
graph TD
    INET[Internet] --> IGW[Internet gateway]
    subgraph VPC [VPC]
        subgraph AZ1 [Availability zone A]
            PUB1[Public subnet:<br/>load balancer node, NAT]
            PRI1[Private subnet:<br/>app instances]
            DB1[(Data subnet:<br/>primary)]
        end
        subgraph AZ2 [Availability zone B]
            PUB2[Public subnet:<br/>load balancer node, NAT]
            PRI2[Private subnet:<br/>app instances]
            DB2[(Data subnet:<br/>standby)]
        end
    end
    IGW --> PUB1
    IGW --> PUB2
    PUB1 --> PRI1
    PUB2 --> PRI2
    PRI1 --> DB1
    PRI2 --> DB1
    DB1 -.->|sync replication| DB2
```

### 133.6.3 Global traffic: GeoDNS, anycast, CDN, regions

*Users are steered to the nearest healthy edge by anycast or GeoDNS; the edge forwards misses to the nearest healthy region. Chapters 31 and 32.*

```mermaid
graph TD
    EU[User in Europe] -->|anycast IP| EDGE1[Edge PoP Europe]
    AS[User in Asia] -->|anycast IP| EDGE2[Edge PoP Asia]
    US[User in US] -->|anycast IP| EDGE3[Edge PoP US]
    EDGE1 -->|miss| REU[Region eu-west]
    EDGE2 -->|miss| RAP[Region ap-southeast]
    EDGE3 -->|miss| RUS[Region us-east]
    REU -.->|region down: reroute| RUS
```

### 133.6.4 HTTP/1.1, HTTP/2, and HTTP/3 stacks

*HTTP/2 multiplexes streams over one TCP connection but still suffers TCP head-of-line blocking; HTTP/3 moves streams into QUIC over UDP. Chapter 72.*

```mermaid
graph TB
    subgraph H1 [HTTP/1.1]
        A1[HTTP/1.1, one request at a time per connection] --> B1[TLS] --> C1[TCP] --> D1[IP]
    end
    subgraph H2 [HTTP/2]
        A2[HTTP/2, multiplexed streams] --> B2[TLS] --> C2[TCP, one lost packet stalls all streams] --> D2[IP]
    end
    subgraph H3 [HTTP/3]
        A3[HTTP/3] --> B3[QUIC: streams, TLS 1.3 built in, independent loss recovery] --> C3[UDP] --> D3[IP]
    end
```

```
   HTTP/1.1              HTTP/2                    HTTP/3
  +-----------+      +------------------+      +------------------------+
  | HTTP/1.1  |      | HTTP/2 streams   |      | HTTP/3                 |
  +-----------+      +------------------+      +------------------------+
  | TLS       |      | TLS              |      | QUIC (streams + TLS1.3)|
  +-----------+      +------------------+      |  per-stream recovery   |
  | TCP       |      | TCP              |      +------------------------+
  +-----------+      +------------------+      | UDP                    |
  | IP        |      | IP               |      +------------------------+
  +-----------+      +------------------+      | IP                     |
                                               +------------------------+
  HOL blocking:      HOL blocking:              HOL blocking:
  per connection     solved at HTTP layer,      solved at transport layer
  (6 connections)    remains in TCP             (one loss stalls one stream)
```

### 133.6.5 Mutual TLS between services

*Each side presents a certificate issued by an internal CA, so both identities are verified on every connection. Chapters 27 and 68.*

```mermaid
sequenceDiagram
    participant A as Booking sidecar
    participant B as Tracking sidecar
    participant CA as Internal CA

    CA-->>A: short-lived cert, identity booking
    CA-->>B: short-lived cert, identity tracking
    A->>B: ClientHello
    B-->>A: server cert: tracking
    A->>B: client cert: booking
    Note over A,B: both verify the chain to the internal CA
    B->>B: authorise: may booking call tracking?
    A->>B: encrypted request
```

## 133.7 Request Lifecycle Diagrams

### 133.7.1 One public tracking request, end to end

*A single `GET /v1/shipments/{code}` from a partner, every hop and its approximate latency cost. Chapters 1 and 7.*

```mermaid
sequenceDiagram
    participant P as Partner client
    participant DNS as DNS
    participant CDN as CDN edge
    participant GW as API gateway
    participant TR as Tracking service
    participant RD as Redis
    participant CS as Cassandra

    P->>DNS: resolve api.tracking.example
    DNS-->>P: edge IP, cached after first call
    P->>CDN: TLS handshake, then GET /v1/shipments/SHP-88412
    CDN->>CDN: cache lookup, miss for this code
    CDN->>GW: forward over a warm connection
    GW->>GW: authenticate API key, token bucket check
    GW->>TR: route, gRPC or HTTP
    TR->>RD: GET shipment:SHP-88412
    RD-->>TR: miss
    TR->>CS: SELECT events by shipment, LOCAL_QUORUM
    CS-->>TR: rows
    TR->>RD: SET with TTL
    TR-->>GW: 200 JSON
    GW-->>CDN: 200 plus RateLimit headers
    CDN-->>P: 200, cached briefly at the edge
```

```
  partner
    | DNS          0 to 50 ms   (usually 0: cached)
    | TCP + TLS    1 RTT with TLS 1.3 to the NEAREST edge (10 to 40 ms)
  [ CDN edge ]                  cache hit -> return here (most of the win)
    | warm pooled connection to origin, no new handshake
  [ API gateway ]  ~1 to 3 ms   auth (API key lookup cached), rate limit (local bucket)
    |
  [ tracking service ]
    | Redis GET    ~0.5 ms      hit -> return (the common case)
    | Cassandra    ~2 to 10 ms  on miss, one partition read
    | Redis SET    ~0.5 ms
    v
  response back along the same path, RateLimit-* headers added at the gateway

  Budget: p99 under 200 ms. The network to the user dominates; the
  backend's job is to keep its share in single-digit milliseconds.
```

### 133.7.2 An authenticated write: creating a booking

*A booking flows through token validation, an idempotent transactional write with an outbox, and asynchronous fan-out. Chapters 16, 20, 28, 56, and 66.*

```mermaid
sequenceDiagram
    participant U as Customer app
    participant GW as Gateway
    participant BK as Booking service
    participant PG as PostgreSQL
    participant CDC as CDC relay
    participant K as Kafka

    U->>GW: POST /v1/bookings, Bearer JWT, Idempotency-Key
    GW->>GW: verify JWT signature and expiry, check scope bookings:write
    GW->>BK: forward with user id
    BK->>PG: BEGIN
    BK->>PG: claim idempotency key
    BK->>PG: INSERT booking, reserve slot with conditional UPDATE
    BK->>PG: INSERT outbox BookingConfirmed
    BK->>PG: COMMIT
    BK-->>GW: 201 booking id
    GW-->>U: 201
    PG-->>CDC: WAL change
    CDC->>K: publish BookingConfirmed, key booking id
    Note over K: billing, labels, notifications consume independently
```

```
  app --POST + JWT + Idempotency-Key--> gateway
                                          | verify JWT locally (no call to auth server)
                                          v
                                     booking service
                                          | BEGIN
                                          |   claim idempotency key   (retry-safe)
                                          |   INSERT booking
                                          |   UPDATE slots ... WHERE remaining > 0  (no oversell)
                                          |   INSERT outbox event
                                          | COMMIT
  app <---------------- 201 -------------|
                                          :  (asynchronously)
                                     WAL -> CDC -> Kafka -> billing, labels, notifications

  The user waits only for the transaction. Everything else is eventual.
```

### 133.7.3 A request under partial failure

*A slow dependency trips a timeout, retries are bounded, the circuit opens, and a fallback keeps the page useful. Chapters 60 and 61.*

```mermaid
sequenceDiagram
    participant C as Client
    participant TR as Tracking service
    participant CB as Circuit breaker
    participant ETA as ETA service
    participant RD as Redis

    C->>TR: GET shipment with ETA
    TR->>CB: call ETA
    CB->>ETA: request, timeout 150 ms
    ETA--xCB: timeout
    CB->>ETA: one retry with jitter
    ETA--xCB: timeout
    Note over CB: failure rate over threshold, OPEN
    CB-->>TR: fail fast
    TR->>RD: last known ETA
    RD-->>TR: ETA from 20 minutes ago
    TR-->>C: 200, status plus ETA marked approximate
```

### 133.7.4 A rejected request

*A client over its limit is rejected at the gateway with Retry-After before it costs anything downstream. Chapter 62.*

```mermaid
sequenceDiagram
    participant C as Client
    participant GW as Gateway
    participant L as Local bucket
    participant R as Redis

    C->>GW: GET, API key ABC
    GW->>L: tryConsume ABC
    L-->>GW: empty
    GW->>R: request more tokens for ABC
    R-->>GW: 0 granted, refill in 12 s
    GW-->>C: 429, Retry-After 12, RateLimit-Remaining 0
    Note over C,GW: no database, no service, no logging per request
```

## 133.8 Low Level Design Diagrams

### 133.8.1 The shipment domain model

*Core classes of the tracking domain, with an aggregate root that owns its events and enforces valid status transitions. Chapters 80 and 86.*

```mermaid
classDiagram
    class Shipment {
        -ShipmentId id
        -TrackingCode trackingCode
        -ShipmentStatus status
        -List~ScanEvent~ events
        +recordScan(ScanEvent e)
        +status() ShipmentStatus
    }
    class ScanEvent {
        -EventId id
        -DepotCode depot
        -Instant scannedAt
        -ShipmentStatus status
    }
    class Booking {
        -BookingId id
        -CustomerId customer
        -Money price
        +confirm()
        +cancel()
    }
    class Customer {
        -CustomerId id
        -String name
    }
    class ShipmentStatus {
        <<enumeration>>
        BOOKED
        IN_TRANSIT
        OUT_FOR_DELIVERY
        DELIVERED
    }
    Customer "1" --> "*" Booking : places
    Booking "1" --> "1" Shipment : creates
    Shipment "1" *-- "*" ScanEvent : owns
    Shipment --> ShipmentStatus
```

### 133.8.2 Strategy and Factory

*Pricing varies by service level behind one interface, and a factory chooses the implementation. Chapters 82 and 83.*

```mermaid
classDiagram
    class PricingStrategy {
        <<interface>>
        +quote(Parcel p) Money
    }
    class EconomyPricing {
        +quote(Parcel p) Money
    }
    class ExpressPricing {
        +quote(Parcel p) Money
    }
    class PricingFactory {
        +forLevel(ServiceLevel level) PricingStrategy
    }
    class BookingService {
        -PricingFactory factory
        +book(BookingRequest r)
    }
    PricingStrategy <|.. EconomyPricing
    PricingStrategy <|.. ExpressPricing
    PricingFactory ..> PricingStrategy : creates
    BookingService --> PricingFactory
```

### 133.8.3 Decorator and Proxy

*A caching decorator and a metrics decorator wrap the real carrier client without changing its interface. Chapter 84.*

```mermaid
classDiagram
    class CarrierClient {
        <<interface>>
        +track(String code) CarrierStatus
    }
    class HttpCarrierClient {
        +track(String code) CarrierStatus
    }
    class CachingCarrierClient {
        -CarrierClient inner
        -Cache cache
        +track(String code) CarrierStatus
    }
    class MeteredCarrierClient {
        -CarrierClient inner
        -MeterRegistry meters
        +track(String code) CarrierStatus
    }
    CarrierClient <|.. HttpCarrierClient
    CarrierClient <|.. CachingCarrierClient
    CarrierClient <|.. MeteredCarrierClient
    CachingCarrierClient o-- CarrierClient : wraps
    MeteredCarrierClient o-- CarrierClient : wraps
```

### 133.8.4 Repository and dependency injection layering

*Controllers depend on services, services on repository interfaces, and the container injects the implementations. Chapter 85.*

```mermaid
graph TD
    CT[ShipmentController] -->|injected| SV[ShipmentService]
    SV -->|depends on interface| RI[ShipmentRepository<br/>interface]
    JPA[JpaShipmentRepository] -.->|implements| RI
    MEM[InMemoryShipmentRepository<br/>tests] -.->|implements| RI
    DI[Spring container] -.->|wires at startup| CT
    DI -.-> SV
    DI -.-> JPA
```

### 133.8.5 The tracking schema as an ER diagram

*Customers place bookings, each booking creates one shipment, shipments have many scan events and at most one invoice. Chapters 37 and 86.*

```mermaid
erDiagram
    CUSTOMER ||--o{ BOOKING : places
    BOOKING ||--|| SHIPMENT : creates
    SHIPMENT ||--o{ SCAN_EVENT : has
    SHIPMENT ||--o| INVOICE : billed_by
    WAREHOUSE ||--o{ SCAN_EVENT : records
    CUSTOMER {
        bigint id PK
        string name
        string email UK
    }
    BOOKING {
        bigint id PK
        bigint customer_id FK
        string service_level
        timestamp created_at
    }
    SHIPMENT {
        bigint id PK
        bigint booking_id FK
        string tracking_code UK
        string status
    }
    SCAN_EVENT {
        uuid id PK
        bigint shipment_id FK
        string depot_code FK
        timestamp scanned_at
    }
    INVOICE {
        bigint id PK
        bigint shipment_id FK
        bigint amount_minor
    }
    WAREHOUSE {
        string depot_code PK
        string city
    }
```

```
  CUSTOMER 1 ----< BOOKING 1 ---- 1 SHIPMENT 1 ----< SCAN_EVENT >---- 1 WAREHOUSE
                                       |
                                       1
                                       |
                                    0..1 INVOICE   (UNIQUE shipment_id)

  ----<  one to many        ---- 1  one to one        0..1  optional
  tracking_code UNIQUE; scan_event partitioned by shipment in Cassandra (Ch 130)
```

### 133.8.6 Parking lot

*Levels contain spots of several sizes; a ticket links a vehicle to a spot, and a fee strategy prices the stay. Chapter 87.*

```mermaid
classDiagram
    class ParkingLot {
        -List~Level~ levels
        +park(Vehicle v) Ticket
        +leave(Ticket t) Money
    }
    class Level {
        -int number
        -List~Spot~ spots
        +findSpot(VehicleSize s) Spot
    }
    class Spot {
        -SpotSize size
        -Vehicle occupant
        +fits(Vehicle v) boolean
    }
    class Vehicle {
        <<abstract>>
        -String plate
        +size() VehicleSize
    }
    class Car
    class Motorbike
    class Truck
    class Ticket {
        -Spot spot
        -Instant entered
    }
    class FeeStrategy {
        <<interface>>
        +fee(Ticket t, Instant exit) Money
    }
    ParkingLot "1" *-- "*" Level
    Level "1" *-- "*" Spot
    Vehicle <|-- Car
    Vehicle <|-- Motorbike
    Vehicle <|-- Truck
    Ticket --> Spot
    ParkingLot --> FeeStrategy
```

### 133.8.7 State machines: vending machine and elevator

*Behaviour depends on the current state, so each state handles events differently and transitions are explicit. Chapters 94 and 95.*

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> HasMoney: insert coin
    HasMoney --> HasMoney: insert coin
    HasMoney --> Dispensing: select item, enough credit
    HasMoney --> Idle: cancel, refund
    Dispensing --> Idle: item dispensed, change returned
    Dispensing --> OutOfStock: last item taken
    OutOfStock --> Idle: restocked
```

```mermaid
stateDiagram-v2
    [*] --> IdleAtFloor
    IdleAtFloor --> MovingUp: request above
    IdleAtFloor --> MovingDown: request below
    MovingUp --> DoorsOpen: reached a requested floor
    MovingDown --> DoorsOpen: reached a requested floor
    DoorsOpen --> MovingUp: more requests above
    DoorsOpen --> MovingDown: more requests below
    DoorsOpen --> IdleAtFloor: no pending requests
```

### 133.8.8 Seat hold in a booking system

*A seat is held with an expiring lock while the user pays; confirmation converts the hold, expiry releases it. Chapter 91.*

```mermaid
sequenceDiagram
    participant U as User
    participant S as Booking service
    participant R as Redis
    participant D as PostgreSQL
    participant P as Payment

    U->>S: hold seats A5, A6
    S->>R: SET hold:show42:A5 user NX EX 600
    S->>R: SET hold:show42:A6 user NX EX 600
    R-->>S: OK, OK
    S-->>U: held for 10 minutes
    U->>S: pay
    S->>P: charge
    P-->>S: success
    S->>D: INSERT tickets, UNIQUE show and seat
    D-->>S: committed
    S->>R: DEL holds
    S-->>U: confirmed
    Note over R,D: Redis hold is a UX guard. The UNIQUE constraint<br/>in PostgreSQL is the real guarantee.
```

## 133.9 Case Study Diagrams

One high-level diagram per case study in Part 5. Each is the opening architecture diagram of its chapter, reduced to the parts that carry the design; the chapter adds the sequence and component diagrams for its hard parts.

### 133.9.1 URL shortener

*Writes allocate a short code from a pre-generated range; reads are a cached key lookup and a redirect, with clicks logged asynchronously. Chapter 102.*

```mermaid
graph LR
    U[User] -->|POST long URL| W[Write service]
    W --> IDS[ID range allocator]
    W --> DB[(Key-value store<br/>code to URL)]
    V[Visitor] -->|GET /aB3xY9| R[Redirect service]
    R --> C[(Cache)]
    C -->|miss| DB
    R -->|301 or 302| V
    R -.->|click event| K[(Kafka)]
    K -.-> AN[Analytics]
```

```
  CREATE: user -> write service -> next id from an allocated RANGE (no
          coordination per write) -> base62(id) = "aB3xY9" -> store code -> URL

  REDIRECT (100x more frequent):
          visitor -> redirect service -> cache -> (miss) key-value store
                  <- 302 Location: long URL      (301 if analytics not needed:
                                                  browsers cache it forever)
          click event -> Kafka -> analytics      (never on the redirect path)
```

### 133.9.2 WhatsApp

*Clients hold persistent connections to chat servers; messages route by recipient through a session registry and are stored until delivered. Chapter 103.*

```mermaid
graph LR
    A[Sender] -->|persistent connection| CS1[Chat server 1]
    CS1 --> SR[(Session registry<br/>user to server)]
    CS1 -->|route| CS2[Chat server 2]
    CS2 -->|push| B[Recipient]
    CS1 --> MS[(Message store<br/>until delivered)]
    CS2 -.->|offline| PN[Push notification]
    B -.->|delivered, read receipts| CS2
```

```
  sender ==conn==> [chat server 1] --lookup--> (( session registry: bob -> server 2 ))
                        |   \
                        |    \--route--> [chat server 2] ==conn==> bob
                        v                         |
               (( message store ))          bob offline? -> push notification
               kept until ACKed             bob acks -> "delivered" back to sender

  Ticks: sent (server has it), delivered (device has it), read (user saw it).
  End-to-end encryption: servers route ciphertext they cannot read.
```

### 133.9.3 Instagram

*Uploads go to object storage and a processing pipeline; metadata in a sharded database; feeds assembled from followed accounts and served through a CDN. Chapter 104.*

```mermaid
graph LR
    U[User] -->|upload| UP[Upload service]
    UP --> OS[(Object storage)]
    UP -.-> PROC[Resize and transcode]
    PROC --> OS
    UP --> META[(Sharded metadata DB)]
    UP -.-> FAN[Feed fan-out]
    FAN --> FC[(Feed cache)]
    V[Viewer] --> FEED[Feed service]
    FEED --> FC
    V -->|images| CDN[CDN]
    CDN --> OS
```

### 133.9.4 News feed: fan-out on write and on read

*Most authors' posts are pushed into followers' feed caches at write time; celebrity posts are pulled and merged at read time. Chapter 105.*

```mermaid
graph TD
    P[New post] --> D{Author has<br/>millions of followers?}
    D -->|no| FW[Fan-out on write:<br/>push post id into each<br/>follower's feed list]
    FW --> FC[(Feed cache per user)]
    D -->|yes| ST[(Store post only)]
    R[Reader opens feed] --> FS[Feed service]
    FS --> FC
    FS -->|merge celebrity posts<br/>at read time| ST
    FS --> RK[Rank and return]
```

```
  WRITE: post by normal user (300 followers)
           -> push post_id into 300 feed lists      (cheap, done once)
         post by celebrity (30 million followers)
           -> store once, do NOT fan out            (would be 30M writes)

  READ:  feed = precomputed list (normal authors)
              + recent posts of followed celebrities (pulled now)
              -> merge -> rank -> page

  The HYBRID is the answer: push for the many, pull for the few.
```

### 133.9.5 YouTube

*Uploaded video is chunked, transcoded into many renditions in parallel, stored, and served through a CDN; metadata and views are separate paths. Chapter 106.*

```mermaid
graph LR
    U[Creator] --> UP[Resumable upload]
    UP --> RAW[(Raw storage)]
    RAW --> Q[(Transcode queue)]
    Q --> T1[Transcoder: 1080p]
    Q --> T2[Transcoder: 720p]
    Q --> T3[Transcoder: 360p]
    T1 --> OUT[(Segment storage)]
    T2 --> OUT
    T3 --> OUT
    OUT --> CDN[CDN]
    V[Viewer] --> CDN
    V --> API[Metadata API]
    API --> MDB[(Metadata DB)]
```

### 133.9.6 Netflix

*A control plane in the cloud handles browsing, personalisation, and playback authorisation; video bytes come from caches placed inside ISP networks. Chapter 107.*

```mermaid
graph TD
    D[Device] -->|browse, play request| CP[Control plane in cloud<br/>API, personalisation,<br/>playback service]
    CP -->|manifest plus<br/>ranked cache URLs| D
    D -->|video segments| OCA[Open Connect appliance<br/>inside the ISP]
    OCA -.->|off-peak fill| ORIGIN[(Master copies)]
    CP --> DATA[(Cassandra, EVCache)]
```

### 133.9.7 Video streaming delivery

*Video is cut into segments listed in a manifest; the player chooses a bitrate per segment based on measured bandwidth. Chapter 108.*

```mermaid
sequenceDiagram
    participant P as Player
    participant CDN as CDN edge
    P->>CDN: GET manifest.m3u8
    CDN-->>P: renditions 360p, 720p, 1080p
    P->>CDN: segment 1 at 720p
    CDN-->>P: 4 s of video
    Note over P: buffer healthy, bandwidth high
    P->>CDN: segment 2 at 1080p
    Note over P: bandwidth drops
    P->>CDN: segment 3 at 360p
```

### 133.9.8 Google Drive and Dropbox

*Files are split into content-addressed blocks; only changed blocks upload, and a metadata service notifies other devices to sync. Chapter 109.*

```mermaid
graph LR
    C1[Desktop client] -->|changed blocks only| BS[Block service]
    BS --> OBJ[(Block storage<br/>keyed by hash)]
    C1 -->|file version, block list| META[Metadata service]
    META --> MDB[(Metadata DB)]
    META -.->|change notification| NS[Notification service]
    NS -.-> C2[Laptop client]
    C2 -->|fetch missing blocks| BS
```

### 133.9.9 Distributed file storage

*A metadata master maps files to chunks; chunk servers store replicated chunks; clients read data directly from chunk servers. Chapter 110.*

```mermaid
graph TD
    CL[Client] -->|which chunks, where?| MS[Metadata master]
    MS -->|chunk ids, locations| CL
    CL -->|read and write data| CS1[Chunk server 1]
    CL --> CS2[Chunk server 2]
    CS1 -.->|replicate| CS2
    CS2 -.->|replicate| CS3[Chunk server 3]
    CS1 -.->|heartbeat| MS
```

### 133.9.10 Gmail

*Inbound mail passes SMTP and spam filtering into per-user mailbox storage, indexed for search, with clients syncing over an API. Chapter 111.*

```mermaid
graph LR
    EXT[Sending server] -->|SMTP| IN[Inbound MTA]
    IN --> SP[Spam and malware filter]
    SP --> MB[(Mailbox store<br/>sharded by user)]
    MB -.-> IDX[Search indexer]
    IDX --> SI[(Per-user index)]
    WEB[Web and mobile clients] --> API[Mail API]
    API --> MB
    API --> SI
    WEB -->|send| OUT[Outbound MTA]
```

### 133.9.11 Slack

*Messages are persisted per channel, then fanned out over WebSocket gateways to every connected member of the channel. Chapter 112.*

```mermaid
graph LR
    U[User] -->|post message| API[Message API]
    API --> DB[(Messages by channel)]
    API -.-> PS[Channel pub/sub]
    PS --> G1[WebSocket gateway 1]
    PS --> G2[WebSocket gateway 2]
    G1 --> M1[Members connected to 1]
    G2 --> M2[Members connected to 2]
```

### 133.9.12 Reddit

*Votes are written asynchronously and aggregated; hot rankings are recomputed and cached per subreddit and listing. Chapter 113.*

```mermaid
graph LR
    U[User] -->|vote| VA[Vote API]
    VA -.-> Q[(Vote queue)]
    Q --> AGG[Score aggregator]
    AGG --> DB[(Posts and scores)]
    AGG --> RK[Ranking job]
    RK --> LC[(Listing cache:<br/>hot, new, top)]
    R[Reader] --> LS[Listing service]
    LS --> LC
```

### 133.9.13 Bluesky and federated social

*Users' data lives in personal data servers; relays aggregate a firehose, and app views build feeds from it, so hosting and presentation are separable. Chapter 114.*

```mermaid
graph LR
    U1[User A] --> PDS1[Personal data server 1]
    U2[User B] --> PDS2[Personal data server 2]
    PDS1 --> RELAY[Relay: aggregated firehose]
    PDS2 --> RELAY
    RELAY --> AV[App view: indexes, threads]
    RELAY --> FG[Custom feed generators]
    U1 -->|reads| AV
    AV --> FG
```

### 133.9.14 Spotify

*Playback requests are authorised by backend services, audio files stream from a CDN, and listening events feed recommendations. Chapter 115.*

```mermaid
graph LR
    APP[Client] --> API[Backend services]
    API --> META[(Catalogue metadata)]
    APP -->|audio files| CDN[CDN]
    APP -.->|listening events| EV[(Event pipeline)]
    EV --> REC[Recommendation jobs]
    REC --> API
```

### 133.9.15 Airbnb

*Search queries a geo and availability index; booking checks availability transactionally and hands payment to a payment service. Chapter 116.*

```mermaid
graph LR
    G[Guest] --> S[Search service]
    S --> IDX[(Search index:<br/>geo, price, amenities)]
    S --> AV[(Availability calendar)]
    G --> B[Booking service]
    B -->|transactional check| AV
    B --> PAY[Payment service]
    LIST[Listing updates] -.-> IDX
```

### 133.9.16 Uber and ride sharing

*Drivers stream locations into a geospatial index; a dispatch service matches riders to nearby drivers and manages trip state. Chapter 117.*

```mermaid
graph TD
    DR[Driver app] -->|location every few seconds| LOC[Location service]
    LOC --> GEO[(Geospatial index<br/>cells such as H3)]
    RI[Rider app] -->|request ride| DIS[Dispatch service]
    DIS -->|nearby drivers| GEO
    DIS -->|offer| DR
    DR -->|accept| DIS
    DIS --> TRIP[(Trip state)]
    DIS --> PR[Pricing service]
```

```
  driver apps --location every few seconds--> [ location service ] --> (( geo index by cell ))
                                                                     ^
  rider --request--> [ dispatch ] --"drivers in nearby cells"--------+
                         | rank by ETA, offer to best driver
                         | driver accepts (offer expires otherwise, try next)
                         v
                   (( trip state machine )) --> pricing, payments, notifications

  Hard parts: write rate of locations, matching within seconds,
  exactly one driver per trip (conditional update on the trip row).
```

### 133.9.17 Tinder

*Candidate profiles come from a geo-filtered recommendation pool; swipes are stored and a mutual right swipe creates a match. Chapter 118.*

```mermaid
graph LR
    U[User] --> REC[Recommendation service]
    REC --> GEO[(Profiles by location)]
    U -->|swipe| SW[Swipe service]
    SW --> SDB[(Swipes)]
    SW --> M{Reverse swipe<br/>already right?}
    M -->|yes| MATCH[Create match, notify both]
```

### 133.9.18 Amazon e-commerce

*Catalogue and search are read-heavy and cached; cart and checkout are transactional; orders flow asynchronously to fulfilment. Chapter 119.*

```mermaid
graph LR
    U[Shopper] --> CAT[Catalogue and search]
    CAT --> CC[(Cache, search index)]
    U --> CART[Cart service]
    CART --> CDB[(Cart store)]
    U --> CO[Checkout]
    CO --> INV[(Inventory:<br/>conditional decrement)]
    CO --> PAY[Payments]
    CO -.->|OrderPlaced| K[(Event stream)]
    K -.-> FUL[Fulfilment]
    K -.-> NOT[Notifications]
```

### 133.9.19 Search engine

*Crawlers fetch pages, an indexing pipeline builds a sharded inverted index, and queries fan out to shards and merge ranked results. Chapter 120.*

```mermaid
graph LR
    FR[URL frontier] --> CR[Crawlers]
    CR --> DOC[(Document store)]
    DOC --> IX[Indexing pipeline]
    IX --> SH1[(Index shard 1)]
    IX --> SH2[(Index shard 2)]
    Q[Query] --> AG[Query aggregator]
    AG --> SH1
    AG --> SH2
    AG --> RK[Merge and rank]
    CR -.->|new links| FR
```

### 133.9.20 Payment gateway and the Stripe flow

*A payment intent is created idempotently, confirmed against the card network, and settled later; webhooks report outcomes to the merchant. Chapter 121.*

```mermaid
sequenceDiagram
    participant M as Merchant server
    participant PG as Payment gateway
    participant L as Ledger
    participant N as Card network and issuer

    M->>PG: create payment intent, Idempotency-Key
    PG->>L: record intent, pending
    M->>PG: confirm with payment method
    PG->>N: authorise
    N-->>PG: approved
    PG->>L: double-entry: authorised
    PG-->>M: succeeded
    PG-->>M: webhook payment_intent.succeeded, signed
    Note over PG,N: capture and settlement happen later in batches,<br/>reconciled against the ledger
```

```
  merchant --create intent (Idempotency-Key)--> gateway --> ledger: PENDING
  merchant --confirm--> gateway --authorise--> card network --> issuer
                                <--approved--
                        gateway --> ledger: double-entry AUTHORISED
  merchant <--succeeded--    and later   <--signed webhook--

  Never lose or duplicate money: idempotency keys on every mutation,
  an append-only double-entry ledger, daily reconciliation with the network.
```

### 133.9.21 Notification service

*Producers submit notification requests; the service applies preferences and rate limits, then routes to per-channel queues and providers. Chapter 122.*

```mermaid
graph LR
    P[Producing services] --> API[Notification API]
    API --> PREF[(User preferences)]
    API --> DEDUP[Dedup and rate limit]
    DEDUP --> QE[(Email queue)]
    DEDUP --> QS[(SMS queue)]
    DEDUP --> QP[(Push queue)]
    QE --> WE[Email workers]
    QS --> WS[SMS workers]
    QP --> WP[Push workers]
    WE --> PE[Email provider]
    WS --> PS[SMS provider]
    WP --> PP[APNs and FCM]
```

### 133.9.22 Distributed cache

*Clients route keys to cache nodes on a consistent hash ring; each node has replicas, and a membership service tracks health. Chapter 123.*

```mermaid
graph LR
    CL[Client library<br/>consistent hash ring] --> N1[Cache node 1]
    CL --> N2[Cache node 2]
    CL --> N3[Cache node 3]
    N1 -.->|replica| N2
    N2 -.->|replica| N3
    N3 -.->|replica| N1
    MEM[Membership and<br/>health service] -.-> CL
```

### 133.9.23 Ticket booking

*A virtual waiting room meters traffic; seats are held with expiring reservations, and payment converts a hold into a sale. Chapter 124.*

```mermaid
graph LR
    U[Fans] --> WR[Virtual waiting room]
    WR -->|admitted at a fixed rate| BS[Booking service]
    BS --> HOLD[(Seat holds<br/>with expiry)]
    BS --> PAY[Payment]
    PAY --> BS
    BS --> SOLD[(Tickets:<br/>UNIQUE event and seat)]
```

### 133.9.24 Online multiplayer game

*A matchmaker places players into sessions on authoritative game servers that run a fixed tick loop and broadcast state over UDP. Chapter 125.*

```mermaid
graph LR
    P[Players] --> MM[Matchmaking]
    MM --> ALLOC[Server allocator]
    ALLOC --> GS[Authoritative game server<br/>tick loop]
    P <-->|UDP inputs and state| GS
    GS -.->|match result| RES[(Results and rankings)]
```

### 133.9.25 Google Docs: real-time collaboration

*Each document has one session server that orders operations, transforms concurrent edits, and broadcasts them to every editor. Chapter 126.*

```mermaid
sequenceDiagram
    participant A as Editor A
    participant S as Document session server
    participant B as Editor B
    participant L as Operation log

    A->>S: insert "x" at 5, base revision 10
    B->>S: delete at 3, base revision 10
    S->>L: append A as revision 11
    S->>S: transform B against A
    S->>L: append transformed B as revision 12
    S-->>A: ack 11, then B transformed
    S-->>B: A transformed, then ack 12
    Note over A,B: both converge to the same document
```

```
  editor A --op(base 10)--+                         +--> A: ack 11, B'
                          v                         |
                 [ document session server ] -------+
                 one per document: the ORDERER      |
                          ^                         +--> B: A', ack 12
  editor B --op(base 10)--+
                          |
                 (( operation log: rev 11 = A, rev 12 = B' ))

  Concurrent ops are TRANSFORMED against each other (OT) so both editors
  converge. CRDTs are the alternative that needs no central orderer.
```

### 133.9.26 Zoom

*Clients send media once to a selective forwarding unit, which forwards chosen streams and layers to each participant. Chapter 127.*

```mermaid
graph TD
    A[Participant A] -->|one upstream,<br/>several quality layers| SFU[Selective forwarding unit]
    B[Participant B] --> SFU
    C[Participant C] --> SFU
    SFU -->|layers chosen per receiver| A
    SFU --> B
    SFU --> C
    SIG[Signalling service] -.-> A
    SIG -.-> SFU
```

### 133.9.27 Apple AirTags

*Nearby devices detect a tag's rotating Bluetooth identifier and upload an encrypted location report that only the owner can decrypt. Chapter 128.*

```mermaid
graph LR
    TAG[Tag broadcasts<br/>rotating public key] -.->|Bluetooth| FD[Finder device nearby]
    FD -->|location encrypted<br/>to that public key| SRV[(Report server<br/>indexed by key hash)]
    OWN[Owner device<br/>holds private keys] -->|query by key hashes| SRV
    SRV -->|encrypted reports| OWN
    OWN --> MAP[Decrypt and show on map]
```

### 133.9.28 Modern architectures: ChatGPT, Meta serverless, Cloudflare PostgreSQL

*Three self-contained studies: streamed LLM inference behind a scheduler, a function platform scheduling invocations onto warm workers, and a large PostgreSQL deployment scaled with pooling and replicas. Chapter 129.*

```mermaid
graph LR
    subgraph LLM [LLM chat service]
        U1[User] --> API1[API and safety checks]
        API1 --> SCH[Request scheduler<br/>batching]
        SCH --> GPU[GPU inference workers]
        GPU -->|tokens via SSE| U1
    end
    subgraph FN [Serverless platform]
        EV[Events and requests] --> Q2[(Invocation queue)]
        Q2 --> SC2[Scheduler]
        SC2 --> WK[Warm worker pool]
    end
    subgraph PGS [PostgreSQL at scale]
        APPS[Many services] --> POOL[Connection poolers]
        POOL --> PRIM[(Primary)]
        POOL --> REPS[(Replicas)]
        PRIM -.-> REPS
    end
```

## 133.10 Index by Chapter

| Chapter | Topic | Diagram |
|---|---|---|
| 1 | What Is System Design? | 133.2.1, 133.7.1 |
| 2 | High Level Design | 133.2.2 |
| 7 | Latency | 133.7.1 |
| 10, 13 | Availability, Fault Tolerance | 133.2.6 |
| 16 | ACID | 133.7.2 |
| 19 | Strong Consistency | 133.4.9 |
| 20 | Idempotency | 133.4.2, 133.7.2 |
| 23, 24 | Stateless and Stateful Services | 133.2.1, and Chapter 132.8.1 |
| 25, 26 | Monolith, Microservices | 133.2.3 |
| 27 | Service Mesh | 133.2.4, 133.6.5 |
| 28 | API Gateway | 133.2.5, 133.7.2 |
| 29 | Reverse Proxy | 133.3.2 |
| 30 | Load Balancer | 133.3.1 |
| 31 | DNS | 133.6.1, 133.6.3 |
| 32 | CDN | 133.2.10, 133.6.3 |
| 33, 34 | Caching, Cache Invalidation | 133.4.1 |
| 35 | Redis | 133.3.3 |
| 36 | Memcached | 133.3.4 |
| 37 | SQL | 133.8.5 |
| 41 | Replication | 133.5.1 |
| 42 | Sharding | 133.5.3 |
| 43 | Partitioning | 133.5.4 |
| 44, 48 | Leader-Follower, Failover | 133.4.4 |
| 45 | Multi-Leader Replication | 133.5.7 |
| 46 | Leaderless Databases | 133.4.5 |
| 47 | Read Replicas | 133.5.2 |
| 49 | Bloom Filters | 133.3.8 |
| 50 | Consistent Hashing | 133.3.7 |
| 51 | Distributed Locks | 133.4.6 |
| 52 | Distributed Transactions | 133.4.7, 133.5.5 |
| 53 | Kafka | 133.3.5 |
| 54 | RabbitMQ | 133.3.6 |
| 55 | Pub/Sub | 133.5.6 |
| 56 | Event Driven Architecture | 133.2.7, 133.5.5 |
| 57 | CQRS | 133.2.8 |
| 58 | Event Sourcing | 133.2.9 |
| 59 | Saga Pattern | 133.4.8 |
| 60 | Circuit Breaker | 133.3.9, 133.7.3 |
| 61 | Retry Patterns | 133.4.3, 133.7.3 |
| 62 | Rate Limiting | 133.3.10, 133.7.4 |
| 63 | Service Discovery | 133.3.12 |
| 64 | Observability | 133.3.11 |
| 65 | Distributed Tracing | 133.4.12 |
| 66, 67 | Auth, OAuth2 and JWT | 133.4.10, 133.7.2 |
| 68 | Transport Security | 133.4.11, 133.6.5 |
| 69 to 71 | REST, gRPC, GraphQL | 133.2.5, 133.4.14 |
| 72 | HTTP Protocol Family | 133.6.4 |
| 73, 74 | WebSockets, SSE | 133.4.13 |
| 75 to 79 | Back of the Envelope | 133.5.8 |
| 80, 86 | OOP, UML | 133.8.1, 133.8.5 |
| 82, 83 | Creational, Behavioural Patterns | 133.8.2 |
| 84 | Structural Patterns | 133.8.3 |
| 85 | Repository and DI | 133.8.4 |
| 87 | Parking Lot | 133.8.6 |
| 91 | BookMyShow | 133.8.8 |
| 94, 95 | Elevator, Vending Machine | 133.8.7 |
| 102 to 129 | Case studies | 133.9.1 to 133.9.28, in chapter order |
| 130 to 132 | Comparisons | Decision trees in those chapters |

## 133.11 Drawing Diagrams Well

**A good system design diagram passes three checks.**

```
1. ONE QUESTION.    It answers one of the six questions in 133.1.1.
                    If it needs a legend longer than the diagram, split it.
2. TRACEABLE.       You can follow one request through it with a finger.
                    Every arrow has a direction; important ones have a protocol.
3. HONEST.          Every box that can fail is drawn (queues, caches, the DNS).
                    Async edges look different from sync edges.
```

**The most common diagram mistakes in interviews:**

- **Boxes with no arrows,** which describe inventory rather than a system.
- **Bidirectional arrows everywhere,** which hide who calls whom and therefore who depends on whom.
- **A single "database" box** for a system with four datasets that need four different stores (Chapter 130).
- **No distinction between synchronous and asynchronous edges,** which hides where consistency becomes eventual.
- **Drawing the happy path only.** The interviewer's next question is always "what happens when this box fails", so draw the replica, the queue, or the fallback before they ask.

## 133.12 Further Reading

- The Mermaid documentation (mermaid.js.org), for flowchart, sequence, class, state, and ER syntax.
- Simon Brown, the C4 model (c4model.com), for a disciplined hierarchy of context, container, component, and code diagrams that maps closely onto Section 133.1.1.
- Martin Fowler, *UML Distilled*, for the subset of UML worth knowing, especially sequence and class diagrams.
- The AWS Architecture Center and Google Cloud Architecture Center reference diagrams, for conventions used in production design documents.
- The engineering blogs cited in each case study chapter, whose published architecture diagrams are the originals that Section 133.9 simplifies.
- In this book: Chapter 2 for how a high-level diagram is built step by step, Chapter 86 for UML notation, Chapter 99 for drawing under interview time pressure, and Chapters 130 to 132 for the decision trees that sit alongside these diagrams.

---

**Next chapter: Chapter 134, One Hundred Beginner Questions.** The start of Part 8: one hundred questions on the fundamentals, each with a worked answer that explains the reasoning, grouped by theme and pointing back to the chapter where the topic is covered.
