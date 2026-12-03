# Chapter 78: Memory, Cache Sizing, and CPU

## 78.1 Problem Statement

After Chapter 75's peak-season outage, the tracking API team decided to depend less on Redis. Each of the 60 API instances already had a small in-process cache (Chapter 33's L1) holding 50,000 entries. They raised it to 500,000.

The sizing looked comfortable:

```
500,000 entries x 1.2 KB = 600 MB.  Heap is 1.5 GB (-Xmx1536m, 2 GiB container).  Fits.
```

The deploy went out at 11:00. **For three hours nothing happened, because the caches were filling.**

**At 14:10 the first instances started spending most of their time collecting garbage.** Live data was approaching the size of the heap, so each collection freed almost nothing and the next one started immediately. Garbage collection took 70 percent of CPU, and tracking p99 rose from 180 milliseconds to 8.7 seconds.

**Then instances died with `OutOfMemoryError`,** failed their liveness probes, and were restarted by Kubernetes. Each restarted instance came back with an empty cache and a cold JIT compiler, sent all its traffic to Redis, and began filling again. The fleet ran a three-hour sawtooth all afternoon, and the evening peak arrived halfway up one of the teeth.

**That evening someone raised the heap to 2 GB in the same 2 GiB container.** Within the hour pods were being killed by the kernel with exit code 137. The heap now fit; the process did not.

**Three estimates were wrong, and none of them was arithmetic:**

**A 1.2 KB entry occupied about 2.9 KB in the heap.** The 1.2 KB was its JSON size in Redis. In Java it was an object graph: ten scan events, each with its own strings and timestamps, every object with a header, every reference padded. The cache held 1.45 GB of live data in a 1.5 GB heap.

**A JVM is more than its heap.** Metaspace, compiled code, thread stacks, direct buffers, and the collector's own structures needed about 600 MB more.

**And a per-instance cache is multiplied by the instance count.** Sixty instances holding the same 500,000 hottest entries used 87 GB of RAM across the fleet, to cache data that Redis held once in about 0.7 GB.

**Memory and CPU estimates fail when the unit you measured is not the unit that occupies the machine.** This chapter sizes each one in the unit that counts.

## 78.2 Why This Problem Exists

**The same data has different sizes in different places.** JSON on the wire, a Redis value, a Java object graph, and a PostgreSQL row are four representations with four sizes, and an estimate made in one is routinely applied to another.

**Every memory consumer has overhead that is invisible in the data.** Redis adds per-key bookkeeping and allocator rounding. The JVM adds object headers, alignment, and everything outside the heap. PostgreSQL adds memory per connection and per sort.

**Cache hit ratio depends on memory non-linearly, and on the access pattern even more.** Skewed traffic gets most of its hits from a small fraction of memory. Uniform traffic gets a hit ratio roughly equal to the fraction of keys that fit, and a recency-based cache facing a cyclic scan larger than itself gets almost none.

**CPU per request is rarely measured,** so instance counts are set by habit or by an autoscaler's reaction, and nobody knows what one more feature costs.

**And memory and CPU trade against each other and against bandwidth.** Compression, serialised caches, and precomputation all move cost from one resource to another, and an estimate that looks at one resource alone cannot see the trade.

## 78.3 Real World Analogy

A library with a reading room, a stack, and a reserve shelf.

**The reserve shelf** by the desk holds the books students ask for most. It is small, and a book on it is handed over in seconds. That is the cache. In term time, a hundred books account for most requests, so a shelf of a hundred books satisfies most students. That is skew.

**But the library's own auditors come every month** and ask for every book in the catalogue, one after another. The reserve shelf is no help to them at all: each book they want was put back in the stack long before they ask for it again. That is uniform, cyclic access, and it is what integration polling looks like to a cache.

**A book's catalogue entry is one line. The book itself is three hundred pages.** Sizing the reserve shelf by counting catalogue lines is Section 78.1's 1.2 KB against 2.9 KB.

**And every branch library keeping its own reserve shelf of the same hundred books** needs a hundred books per branch. Sixty branches, six thousand copies of the same hundred books.

**The librarians are the CPU.** Each request takes a librarian a few minutes. The number of librarians you need is requests per hour times minutes per request, divided by the minutes a librarian can actually work in an hour, with someone spare for when a librarian is off sick.

## 78.4 Simple Explanation

**Memory goes to three places, and each is sized differently:**

```
CACHE TIER (Redis)       entries x (key + value + per-key overhead)
                         x fragmentation, / safe fill, split into shards

APPLICATION (JVM)        heap = live data x 3 to 4
                         process = heap + metaspace + code + threads
                                   + direct buffers + GC structures

DATABASE                 enough page cache for the HOT SET
                         + per-connection memory x connections
```

**Cache size buys hit ratio, and the curve depends on the traffic:**

```
SKEWED (consumers)       a small fraction of memory gives most of the hits
UNIFORM (polling)        hit ratio ~ fraction of keys that fit
CYCLIC + LRU             near zero once the cycle is larger than the cache
```

**CPU is sized from a measured cost per request:**

```
cores busy  = requests per second x CPU seconds per request
vCPU needed = cores busy / target utilisation
instances   = vCPU needed / vCPU per instance, x zones/(zones - 1), + deploy margin

tracking API: 12,000 x 3 ms = 36 cores; /0.5 = 72 vCPU; /2 = 36; x1.5 = 54; +10% = 60
```

**And threads and connections are sized by Little's law:**

```
in flight = arrival rate x time each one is held
```

## 78.5 Technical Deep Dive

### 78.5.1 Sizing Redis from the working set

**Step 1: the working set.** The data that is requested repeatedly within its freshness window. For tracking, that is the active shipments: 4 million today (Chapter 75).

**Step 2: the real bytes per entry.** Never compute it; measure one.

```
127.0.0.1:6379> SET trk:9F31KQ7ZT2LA '{"code":"9F31KQ7ZT2LA","status":"IN_TRANSIT",...}' EX 1800
OK
127.0.0.1:6379> STRLEN trk:9F31KQ7ZT2LA
(integer) 1214
127.0.0.1:6379> MEMORY USAGE trk:9F31KQ7ZT2LA
(integer) 1352
```

**The difference between 1,214 and 1,352 is per-key overhead:** the hash table entry, the object header, the string headers for key and value, the entry in the expiry table, and the allocator rounding the value up to its next size class. For small values the overhead can exceed the data, which is why caches of tiny objects need more memory than their contents suggest.

**Step 3: data, fragmentation, and headroom.**

```
TODAY
  4,000,000 x 1,352 B                 = 5.4 GB      used_memory
  x 1.15 fragmentation (measured)     = 6.2 GB      resident
  maxmemory was set to 6 GB           -> holds ~4.4 M entries   (Chapter 75)

NEXT PEAK SEASON (Chapter 75's plan)
  19,200,000 x 1,352 B                = 26 GB       used_memory
  / 0.7 for fragmentation, replication buffers, client buffers
                                      = 37 GB of maxmemory
  -> 3 shards of ~13 GB maxmemory, each on a node with ~20 to 26 GB RAM
  -> 1 replica per shard              = 6 nodes
```

```
127.0.0.1:6379> INFO memory
used_memory_human:5.41G
used_memory_rss_human:6.22G
mem_fragmentation_ratio:1.15
maxmemory_human:6.00G
maxmemory_policy:allkeys-lfu
```

**Why leave 30 percent free:** fragmentation rises with churn; replication and client output buffers grow during bursts; and if persistence is enabled, a background save forks the process, and every page written during the save is copied, up to doubling memory on a write-heavy node. A cache that does not need persistence should turn it off on the primaries.

**Step 4: the eviction policy.** `allkeys-lfu` keeps frequently used keys and suits skewed traffic. `volatile-*` policies only evict keys with a TTL, so a cache full of keys without TTLs stops accepting writes. `noeviction` is correct for a datastore and wrong for a cache.

### 78.5.2 Hit ratio as a function of memory

**For skewed traffic, a little memory buys most of the hits.** Chapter 33 measured the consumer side of tracking: the top 1 percent of keys serve about 60 percent of requests, the top 10 percent about 90 percent.

```
SKEWED (consumer tracking)

entries cached       memory (x1.35 KB)    hit ratio
   40,000 (1%)          ~54 MB              ~60%
  400,000 (10%)        ~540 MB              ~90%
4,000,000 (100%)       ~5.4 GB              ~97%  (the rest: first reads, invalidations)
```

**For uniform traffic there is no such bargain.** Every active shipment is polled every 30 minutes, regardless of popularity. With a frequency-aware policy, the cache holds some fixed subset of polled keys, and the hit ratio is roughly the fraction that fits:

```
UNIFORM (integration polling)       hit ratio ~ entries cached / working set
```

**And a recency-based cache facing cyclic access larger than itself does worse still.** LRU evicts the least recently used key. If 9.6 million shipments are polled in a 30-minute cycle and the cache holds 4.4 million, every key is evicted before its turn comes round again. Hits come only from keys that a consumer happened to refresh in between.

**Chapter 75's peak week, worked:**

```
At the evening peak, about half the requests were polls, half consumers.

                    share    hit ratio    contribution
consumers           0.50     ~95%         0.475     (skewed, and recent)
polls, LRU          0.50     ~15%         0.075     (cycle 9.6M > cache 4.4M)
                                          -----
overall                                   ~55%      -> what was observed

Same cache, frequency-aware policy:
polls               0.50     ~40%         0.20      (~3.9M of 9.6M polled keys held)
overall                                   ~68%

Cache sized to the working set (9.6M x 1.35 KB = ~13 GB):
overall                                   ~90%+
```

**The eviction policy recovers some of the loss. Only memory recovers all of it.** When most traffic is uniform, the working set must fit. The other answer is to make the traffic less uniform, which is what replacing polls with webhooks does (Chapter 75).

**The marginal value of memory follows from the curve.** Going from 90 to 95 percent halves the database's load (Chapter 33). On a skewed workload that last 5 percent can cost as much memory as the first 90; on a uniform one it is linear. Compute the database load at each candidate size and price the memory against the replicas it saves.

### 78.5.3 In-process caches: the size of a Java object

**A JSON document and the Java objects parsed from it are different sizes.** On a 64-bit JVM with compressed references (any heap under about 32 GB):

```
object header              12 bytes
reference                   4 bytes
alignment                   every object rounded up to a multiple of 8

String                     24 B object + byte[] (16 B header + 1 B per Latin-1 char,
                           rounded to 8)  -> a 12-char code is 24 + 32 = 56 B
Instant                    24 B
ArrayList of 10            24 B + Object[] (16 + 10 x 4 = 56 B)   = 80 B
enum constant              shared, costs only the 4-byte reference
```

**The TrackingView, counted:**

```
TrackingView object          header + 8 refs                      ~48 B
tracking code String                                               ~56 B
origin, destination Strings  ~20 chars each                       ~128 B
two Instants                                                       ~48 B
ArrayList of 10 events                                             ~80 B
10 x ScanEvent:
    ScanEvent object         header + 5 refs                       32 B
    Instant                                                        24 B
    location String          ~20 chars                             64 B
    description String       ~40 chars                             80 B
    warehouse code String    ~8 chars                              48 B
                                                    each          248 B   x10 = 2,480 B
cache key String                                                   ~56 B
Caffeine node + hash map node + table slot                        ~100 B
                                                                  -------
                                                                  ~2.9 KB per entry
```

**2.4 times the JSON size.** Measure instead of counting, once, with Java Object Layout:

```java
// org.openjdk.jol:jol-core. Walks the whole object graph.
TrackingView view = loadRealisticView();
System.out.println(GraphLayout.parseInstance(view).totalSize());   // ~2,800 bytes
```

**Four ways to make an L1 cache fit, each a different trade:**

| Approach | Bytes per entry | Cost |
|---|---|---|
| Object graph as is | ~2.9 KB | Memory |
| Canonicalise repeated strings: event descriptions to an enum, warehouse codes interned | ~1.6 KB | Code change; the 40 event types and 900 warehouses are a closed set |
| Store the serialised bytes, deserialise on hit | ~1.3 KB | ~20 to 50 microseconds of CPU per hit |
| Cache only the hottest 1% | any | Lower L1 hit ratio, ~40 to 60% |

**And bound the cache by bytes, not by entry count,** so a change in entry size cannot silently exhaust the heap:

```java
@Bean
public Cache<String, TrackingView> trackingL1() {
    return Caffeine.newBuilder()
        // A budget in bytes, not a count. 120 MB of a 1.25 GB heap.
        .maximumWeight(120L * 1024 * 1024)
        .weigher((String key, TrackingView v) -> v.estimatedBytes())
        // Short TTL: L1 is per instance and cannot be invalidated
        // fleet-wide cheaply, so bound its staleness (Chapter 34).
        .expireAfterWrite(Duration.ofSeconds(30))
        .recordStats()
        .build();
}

// In TrackingView: a cheap estimate calibrated once against JOL.
public int estimatedBytes() {
    return 450 + events.size() * 248;
}
```

**And remember the multiplier.** A per-instance cache costs its size times the instance count. 120 MB across 60 instances is 7.2 GB of fleet memory, which is fine for the hottest 1 percent of keys. 1.45 GB across 60 is 87 GB, which is Section 78.1.

### 78.5.4 The JVM is more than its heap

**A container limit applies to the whole process.** For the tracking API, measured with Native Memory Tracking (`-XX:NativeMemoryTracking=summary`, then `jcmd <pid> VM.native_memory summary`):

```
CONTAINER LIMIT                               2,048 MB

metaspace (Spring Boot, ~25k classes)           ~150 MB
code cache (JIT-compiled code)                   ~60 MB
thread stacks (~230 threads x up to 1 MB)       ~230 MB   (reserved; count it)
direct buffers (Netty in Lettuce, HTTP client)   ~64 MB
GC structures (G1 remembered sets, card table)  ~100 MB   (~8% of heap)
malloc arenas, native libraries, other           ~60 MB
                                                --------
non-heap                                        ~664 MB
safety margin                                   ~100 MB
                                                --------
heap available                                ~1,280 MB    -> -Xmx1280m (~62%)
```

**The original -Xmx1536m left 512 MB for 664 MB of non-heap.** It survived only because thread stacks are rarely fully committed. -Xmx2g left nothing, and the kernel's out-of-memory killer ended the process.

```yaml
# Kubernetes container spec. The JVM sizes its heap from the container
# limit, so changing the limit cannot silently break the ratio.
resources:
  requests: { cpu: "2", memory: "2Gi" }
  limits:   { cpu: "2", memory: "2Gi" }
env:
  - name: JAVA_TOOL_OPTIONS
    value: >-
      -XX:MaxRAMPercentage=62
      -XX:MaxMetaspaceSize=256m
      -XX:MaxDirectMemorySize=128m
      -XX:ReservedCodeCacheSize=128m
      -Xss512k
      -XX:+ExitOnOutOfMemoryError
```

**How big should the heap be?** A long-standing guideline from *Java Performance* is three to four times the live data set, the old generation's occupancy after a full collection, which keeps collection overhead low. Measure live data from the GC log after a full collection or from a heap histogram.

```
live data without L1                     ~250 MB
+ L1 bounded at 120 MB                   ~370 MB
x 3 to 4                                 ~1.1 to 1.5 GB      fits in 1,280 MB

with Section 78.1's 500,000-entry L1     ~1,700 MB live
x 3 to 4                                 ~5 to 7 GB          no 2 GiB container can hold it
```

**`-XX:+ExitOnOutOfMemoryError` matters operationally:** a JVM that has thrown an out-of-memory error is in an undefined state, and exiting promptly gives a clean restart instead of an hour of garbage-collection thrash.

### 78.5.5 Database memory: the hot set and the connections

**The database needs enough memory to keep the hot set out of storage.** Chapter 77 showed why: one shipment's events are scattered across about 20 pages, so a miss that reaches disk costs about 20 random reads.

```
HOT SET (what tracking misses touch): the last 16 days

scan_events   16 days x 3.0 GB/day       = 48 GB   (heap and indexes)
shipments     16 days x 0.6 GB/day       = ~10 GB
                                           -------
today                                      ~58 GB
end of year one (2x)                       ~116 GB
```

**PostgreSQL uses two layers:** its own `shared_buffers`, conventionally about a quarter of RAM, and the operating system's page cache for most of the rest. The hot set has to fit in the two together, after per-connection memory.

**Connections cost memory too.** Each connection is a process using several megabytes at rest, and each sort or hash in a query can use up to `work_mem` on top.

```
REPLICA WITH 64 GB
  shared_buffers                          16 GB
  600 connections (60 instances x 10)     x ~10 MB = ~6 GB
  work_mem 16 MB, a few nodes per query   bursts of several GB
  OS and other                            ~2 GB
  page cache left                         ~38 GB
  total cache for the hot set             ~54 GB   <  58 GB  -> misses reach storage

REPLICA WITH 128 GB, connections pooled
  shared_buffers                          32 GB
  40 server connections via PgBouncer     ~0.4 GB
  page cache left                         ~90 GB
  total cache                             ~120 GB  >  58 GB today, ~116 GB at year one
```

**Today 128 GB holds the hot set comfortably. By the end of year one it is only just enough,** and the next step is either a larger instance or a read model that stores each shipment's events together, so a miss reads one page rather than twenty.

**Size the pool by Little's law, not by habit:**

```
busy connections = queries per second x seconds each query holds a connection

normal peak:     1,200 /s x 0.002 s     = 2.4 busy on average
peak week:      18,000 /s x 0.002 s     = 36 busy (if the database could keep up)

provisioned:    60 instances x 10       = 600 connections
```

**Six hundred connections for a workload that keeps two or three busy.** Each idle connection still costs memory and adds contention when they all wake at once. HikariCP's own guidance on pool sizing starts from the database's cores, not the application's instance count. A transaction-mode pooler such as PgBouncer lets 600 application connections share a few dozen server connections, which frees memory for the hot set.

### 78.5.6 CPU per request

**CPU is sized from one measured number: CPU seconds per request.** Measure it under realistic load:

```
Load test, one instance, steady 300 req/s for 10 minutes
process CPU (from cgroup accounting):  0.90 cores
CPU per request:                       0.90 / 300 = 3.0 ms
```

**And find where it goes with a profiler** (async-profiler, or Java Flight Recorder, rendered as a flame graph):

```
Spring MVC dispatch, filters, Tomcat         0.7 ms
API key check (cached) and security          0.3 ms
Redis client and deserialisation             0.5 ms
Jackson serialisation of the response        0.6 ms
gzip of ~1.2 KB                              0.1 ms
structured logging                           0.4 ms
metrics and tracing                          0.2 ms
garbage collection, amortised                0.2 ms
                                             ------
                                             3.0 ms
```

**The application logic is a small part of it.** Logging costs four times as much as compression. Most services that think they are "IO bound" spend most of their CPU on framework, serialisation, and observability.

**From CPU per request to instances:**

```
cores busy at peak     12,000 x 0.003           = 36
target utilisation     50%                      = 72 vCPU
per instance           2 vCPU                   = 36 instances
zone loss (3 zones)    x 3/2                    = 54
deploy surge, noise    +10%                     = ~60 instances     (Chapter 62's fleet)
```

**Two cautions.** A vCPU is often one hyperthread, so two vCPUs on one physical core do not deliver twice one vCPU's throughput; measure per-instance capacity at the target rather than extrapolating from one thread. And CPU per request changes with releases: a new log line on the hot path, or a larger response, moves the number, so the load test belongs in the release process.

**CPU on the other tiers:**

```
DATABASE   1,200 queries/s x ~2 ms of CPU     = 2.4 cores of an 8 vCPU replica
           measured ceiling ~2,500/s per replica when the hot set is cached
REDIS      7,200 GET/s; one core executes ~100,000 simple commands/s
           = ~7% of a core. Redis's limit here is network, not CPU (Chapter 79)
KAFKA      ~300 messages/s at the night peak: negligible
TLS        terminated at the load balancer; new handshakes cost far more
           than resumed ones (Chapter 79)
```

### 78.5.7 Threads: CPU's companion

**Threads are sized by Little's law, and they run out before CPU when something is slow.**

```
per instance at peak:  200 req/s x 50 ms mean latency   = 10 requests in flight
Tomcat pool:           200 threads                      -> 20x headroom

ETA launch (Chapter 76): 200 req/s x 2 s timeout        = 400 in flight
                                                        -> exhausted, at 30% CPU
```

**An instance can exhaust its threads with idle CPU,** which is why the concurrency limit in Chapter 62 and the circuit breaker in Chapter 60 protect a resource that CPU dashboards cannot see. Virtual threads make threads cheap, but they do not make the slow dependency any faster: the requests still wait, and the connection pool or the dependency becomes the queue instead (Chapter 8).

### 78.5.8 Trading memory, CPU, and bandwidth

**Most optimisations move cost between resources rather than remove it.** Knowing the exchange rate is what makes the choice.

| Technique | Saves | Costs | Worth it when |
|---|---|---|---|
| gzip responses | ~65% of response bytes | ~0.1 ms CPU per response | Almost always for text over the internet (Chapter 79) |
| Serialised L1 entries | ~55% of L1 memory | ~20 to 50 µs CPU per hit | The cache is memory-bound |
| Canonicalised strings or enums | ~45% of object memory | Code, and a closed value set | Values repeat heavily |
| Compute on write (Chapter 76) | Read CPU and dependency calls | Write-path CPU, staleness | Reads far exceed changes |
| Larger cache | Database CPU and IO | Memory | The miss path is expensive |
| Binary serialisation | CPU and bytes | Tooling, readability | Internal, high-volume paths |
| Less logging on the hot path | ~0.4 ms CPU per request, and storage | Diagnosability | Logs are sampled or structured well |

**For the tracking platform, cutting the hot-path logging in half saves about 0.2 ms per request,** which is 2.4 cores at peak, four instances after zone and deploy margins. Small per request, real at 12,000 requests per second.

### 78.5.9 The memory and CPU sheet

**The tracking platform today, with next peak season alongside:**

| Tier | Today | Next peak season | Driven by |
|---|---|---|---|
| API instances | 60 x (2 vCPU, 2 GiB) | Autoscale to ~365 | 3 ms CPU per request; 50% target; zone loss |
| API heap | ~1.28 GB, L1 bounded at 120 MB | Same per instance | Live data x 3 to 4 |
| Redis | 1 shard, 6 GB maxmemory, 1 replica | 3 shards x ~13 GB, 1 replica each | Working set x 1.35 KB / 0.7 |
| Read replicas | 2 x 128 GB, 8 vCPU | 5 x 128 GB, larger at year one | Hot set in memory; 2,500 queries/s each |
| DB connections | 40 server connections via pooler | ~60 | Little's law, database cores |
| Primary | 128 GB, 16 vCPU | Same | Writes ~1,440/s at peak, ceiling ~4,000/s |

## 78.6 Architecture Diagram

```mermaid
graph TB
    REQ[12,000 req/s at peak] --> API[API instance: 2 vCPU, 2 GiB<br/>3 ms CPU per request<br/>heap 1.28 GB + ~660 MB non-heap]
    API --> L1[L1 Caffeine<br/>bounded by BYTES: 120 MB<br/>~2.9 KB per entry as objects<br/>x 60 instances = 7.2 GB fleet]
    L1 -->|60% pass| R[Redis<br/>4M x 1,352 B = 5.4 GB<br/>x1.15 fragmentation<br/>allkeys-lfu]
    R -->|10% overall miss| PB[PgBouncer<br/>600 client -> 40 server connections]
    PB --> DB[(Replica 128 GB<br/>hot set: 16 days = ~58 GB<br/>must fit in buffers + page cache)]
    U[Uniform polling over 9.6M keys<br/>with a 4.4M LRU cache] -.->|hit ratio collapses| R
    LL[Little's law:<br/>in flight = rate x hold time] -.-> PB
    LL -.-> API
```

```
  12,000 req/s
      |
  API INSTANCE   2 vCPU, 2 GiB container
      |          CPU: 3 ms/request -> 36 cores fleet-wide at peak -> 60 instances
      |          memory: heap 1.28 GB (62%) + metaspace, code, threads,
      |                  direct buffers, GC structures ~660 MB
      |
  L1 CAFFEINE    bounded by BYTES (120 MB), not entries
      |          1.2 KB JSON = ~2.9 KB of Java objects
      |          per-instance: x60 across the fleet
      | 60% pass
  REDIS          4M entries x 1,352 B (MEMORY USAGE) = 5.4 GB, x1.15 frag
      |          hit ratio depends on the ACCESS PATTERN:
      |            skewed consumers: 10% of keys -> 90% of hits
      |            uniform polling:  hit ~ fraction of keys that fit
      |            cyclic + LRU:     near zero when the cycle > the cache
      | 10% miss
  PGBOUNCER      600 client connections -> ~40 server connections
      |          (Little's law: 1,200/s x 2 ms = 2.4 busy)
  REPLICA        128 GB: hot set (16 days, ~58 GB today) in shared_buffers
                 + page cache, or each miss costs ~20 random reads
```

## 78.7 Request Flow

Where memory and CPU are spent on one tracking request, hit and miss.

```mermaid
sequenceDiagram
    participant C as Client
    participant T as Tomcat thread
    participant L1 as L1 (heap)
    participant R as Redis
    participant PB as PgBouncer
    participant DB as Replica

    C->>T: GET /track/9F31KQ7ZT2LA
    Note over T: dispatch, filters, auth: ~1.0 ms CPU
    T->>L1: get(code)
    alt L1 hit (~40%)
        L1-->>T: TrackingView (~2.9 KB of objects)
    else L1 miss
        T->>R: GET trk:9F31KQ7ZT2LA
        Note over R: 1,352 bytes in memory, ~1.2 KB on the wire
        alt Redis hit
            R-->>T: JSON, deserialised: ~0.5 ms CPU
        else overall miss (~10%)
            T->>PB: borrow connection (held ~2 ms)
            PB->>DB: shipment + last 20 events
            Note over DB: hot set in memory: ~2 ms CPU<br/>not in memory: ~20 random reads
            DB-->>T: rows
            T->>R: SET with TTL
        end
        T->>L1: put (weighed in bytes)
    end
    Note over T: serialise ~0.6 ms, gzip ~0.1 ms,<br/>log ~0.4 ms, metrics ~0.2 ms
    T-->>C: 200, ~1 KB on the wire
```

1. **Most CPU is spent outside the business logic,** in dispatch, serialisation, and logging.
2. **The L1 entry costs 2.4 times its JSON size** because it is an object graph.
3. **Redis stores the JSON plus about 140 bytes of overhead per key.**
4. **The connection is held only for the query,** so a few dozen server connections serve the whole fleet.
5. **Whether the database answer costs 2 ms or twenty disk reads** depends entirely on whether the hot set fits in memory.

## 78.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Working set | What must be cached | Sized from total data or from today | Active entities at the forecast peak |
| Bytes per Redis entry | Cache memory | Value size without per-key overhead | `MEMORY USAGE` on real keys |
| Fragmentation and buffers | Headroom | maxmemory equal to RAM | Keep used memory ~70% of the node |
| Eviction policy | Which keys survive | LRU under cyclic access; `noeviction` on a cache | LFU for skewed traffic; size for uniform |
| Java object size | L1 memory | JSON size used for heap estimates | JOL once; bound caches by weight |
| Per-instance multiplier | Fleet memory | Large L1 x instance count | Small L1 for the hottest keys only |
| Non-heap memory | Process size | Heap equal to the container limit | `MaxRAMPercentage`, NMT, caps on each region |
| Heap size | GC overhead | Live data close to heap size | Heap 3 to 4x live data |
| Database hot set | IO avoidance | Hot set larger than buffer plus page cache | Size RAM to the hot set, or change the layout |
| Connections | Database memory | Pool per instance x instances | Little's law; transaction pooling |
| CPU per request | Instance count | Never measured | Load test; profile; track per release |
| Threads | Concurrency | Exhausted by a slow dependency at low CPU | Concurrency limits, timeouts, breakers |

## 78.9 Production Example

**Meta's "Scaling Memcache at Facebook"** (NSDI 2013) describes partitioning memcached servers into separate pools for keys with different access patterns, because keys with high churn and low reuse were evicting valuable keys from a shared pool. A small pool serves frequently accessed keys whose misses are cheap, a larger one serves keys that are expensive to miss. It is the production answer to Section 78.5.2: when traffic with different shapes shares one cache, the uniform or churning part damages the skewed part, and separating them restores the hit ratio of each.

**Twitter's study of its in-memory caches** (Yang, Yue, and Rashmi, OSDI 2020) analysed traces from a large number of production cache clusters and found that object sizes are often small, so per-object metadata is a significant share of memory, that write-heavy cache workloads are more common than usually assumed, and that TTLs strongly shape the working set. Each finding is an argument for measuring bytes per entry and working set directly, as Section 78.5.1 does, rather than estimating from values alone.

**HikariCP's "About Pool Sizing"** page on its project wiki argues from first principles that a database's throughput is bounded by its cores and disks, so a pool larger than a small multiple of the database's cores adds contention without adding throughput. Its suggested starting formula is based on the database server's core count and effective spindles, not on the number of application instances, which is Section 78.5.5's argument.

**Netflix's engineering blog post "Java in Flames"** showed how to produce mixed-mode flame graphs that include JIT-compiled Java frames, kernel, and native code in one view. It is the technique behind Section 78.5.6's breakdown: without a profile, CPU per request is a single opaque number; with one, the cost of logging, serialisation, and frameworks becomes visible and negotiable.

## 78.10 Advantages

- **Caches are sized for the working set** and the hit ratio the plan depends on.
- **Process memory includes everything,** so containers are not killed by the kernel.
- **Per-instance caches stay small,** and their fleet-wide cost is explicit.
- **Database memory is sized to the hot set,** so misses cost milliseconds, not disk reads.
- **Connection counts follow from Little's law,** freeing memory and reducing contention.
- **Instance counts follow from measured CPU per request,** traceable and reviewable.
- **Trades between memory, CPU, and bandwidth** are made with known exchange rates.

## 78.11 Limitations

- **Hit ratio curves change with traffic mix,** so a curve measured in October may not hold in December.
- **Per-entry sizes change with features,** such as adding fields to a view.
- **CPU per request varies by endpoint and payload,** so a single figure is an average.
- **vCPU performance varies** with hyperthreading, noisy neighbours, and instance generation.
- **Non-heap memory is hard to bound exactly,** and native libraries can surprise.
- **Hot sets depend on query patterns** that a schema change can shift.
- **Measurements age with every release.**

## 78.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Larger Redis | Higher hit ratio, less DB load | Memory, more shards | Misses multiply database load |
| LFU eviction | Better under skew and mixed traffic | Slower to adapt to new hot keys | LRU, damaged by scans and cycles |
| Large L1 per instance | Fewer Redis calls | Memory x instances; staleness per instance | More Redis traffic |
| Serialised L1 | Half the memory | CPU on every hit | Object graphs, 2.4x the bytes |
| Heap at 60% of container | No kernel OOM kills | Less heap | Process killed with exit 137 |
| Large database RAM | Hot set in memory | Cost per node, per replica | Misses become random reads |
| Transaction pooling | Few server connections | Session features unavailable | Hundreds of idle backends |
| 50% CPU target | Survives zone loss, bursts | Instances | Overload after a zone failure |
| Lower log volume | CPU and storage | Diagnosability | 13% of request CPU spent on logging |

The trade at the centre: **memory buys hit ratio, and hit ratio buys everything behind the cache.** Whether that memory is cheap depends on the access pattern: for skewed traffic a little memory buys a lot, and for uniform traffic only the whole working set will do.

## 78.13 Common Mistakes

- **Using the JSON or serialised size** for an in-memory object graph.
- **Sizing Redis from value sizes** without per-key overhead and fragmentation.
- **Setting maxmemory equal to node RAM.**
- **Expecting LRU to cope with cyclic access** larger than the cache.
- **Bounding a cache by entry count** rather than bytes.
- **Forgetting that per-instance caches multiply** by the instance count.
- **Setting the heap equal to the container limit.**
- **Sizing the heap with no reference to live data.**
- **Database RAM sized to the total data or to nothing,** rather than the hot set.
- **Connection pools sized per instance** with no fleet-wide total.
- **Never measuring CPU per request,** leaving instance counts to habit.
- **Treating vCPUs as physical cores.**
- **Ignoring threads,** which exhaust at low CPU when a dependency slows.

## 78.14 Interview Questions

1. How do you size a Redis cache for a given working set? What overheads apply?
2. Why might an LRU cache's hit ratio collapse when traffic grows only modestly?
3. A cache entry is 1.2 KB in Redis. How large is it in a Java heap, and why?
4. How do you choose a JVM heap size inside a 2 GiB container?
5. What is a database's hot set, and how do you size memory for it?
6. How many database connections does a service need? How do you calculate it?
7. Walk through turning a request rate into a number of instances.
8. Why can a service run out of threads while its CPU is mostly idle?
9. When is a per-instance cache a bad idea?
10. What is the exchange rate between compression CPU and bandwidth?

## 78.15 Production Best Practices

- **Measure bytes per entry** with `MEMORY USAGE` in Redis and JOL in Java, once per data shape.
- **Size caches to the working set at the forecast peak,** not to today's.
- **Keep Redis used memory near 70 percent** of the node, and turn off persistence on pure caches.
- **Choose LFU for skewed or mixed traffic;** size for the whole working set when traffic is uniform.
- **Bound in-process caches by weight,** with short TTLs, and count their fleet-wide cost.
- **Set heap as a percentage of the container** and cap metaspace, direct memory, and code cache.
- **Use Native Memory Tracking** to measure non-heap memory under load.
- **Size heap at three to four times live data.**
- **Size database RAM to the hot set,** and recheck as data grows.
- **Pool connections by Little's law,** with a transaction pooler in front of the database.
- **Measure CPU per request in the release pipeline,** and profile the hot path.
- **Plan CPU at 50 to 60 percent of peak** with zone loss accounted for.
- **Limit concurrency per dependency,** because threads exhaust before CPU.

## 78.16 Summary

Section 78.1's cache was sized at 500,000 entries of 1.2 KB, 600 MB, in a 1.5 GB heap. Each entry was 1.2 KB as JSON in Redis and about 2.9 KB as Java objects, so the cache held 1.45 GB of live data in a 1.5 GB heap, and garbage collection consumed the CPU. Raising the heap to 2 GB inside a 2 GiB container then got the process killed by the kernel, because the JVM needs several hundred megabytes outside its heap. And sixty instances each caching the same entries spent 87 GB of fleet memory on data Redis held in 0.7 GB.

**Cache memory is sized from the working set, in the representation the cache actually stores.** For Redis, `MEMORY USAGE` gives the real cost per key, 1,352 bytes for a 1,214-byte value; multiply by the working set, allow for fragmentation and buffers by keeping used memory near 70 percent of the node, and shard when one node is not enough. For Java, an object graph costs headers, references, alignment, and a separate object for every string and timestamp, typically two to three times the serialised size, so in-process caches should be bounded by bytes and kept to the hottest keys.

**Hit ratio depends on memory through the access pattern.** Skewed consumer traffic gets 90 percent of its hits from 10 percent of the keys. Uniform polling gets a hit ratio about equal to the fraction of keys that fit, and an LRU cache facing a polling cycle larger than itself gets almost none, which is why Chapter 75's peak week fell from 90 to 55 percent when the working set outgrew a cache that had not been resized. An eviction policy recovers some of that; only memory sized to the working set recovers all of it.

**Processes and databases need memory beyond their data.** A JVM's heap should be about three to four times its live data, and the container must also hold metaspace, compiled code, thread stacks, direct buffers, and the collector's structures. A database must keep its hot set, sixteen days of scan events and shipments, about 58 GB today and 116 GB by the end of year one, in shared buffers plus page cache, or each miss costs about twenty random reads. Connection pools are sized by Little's law: 1,200 queries per second holding a connection for 2 milliseconds keep about three busy, not the 600 that sixty instances with ten connections each would open.

**CPU is sized from one measured number.** The tracking API spends 3 milliseconds of CPU per request, most of it in the framework, serialisation, and logging rather than the business logic; 12,000 requests per second therefore need 36 busy cores, 72 vCPUs at a 50 percent target, and with zone loss and deploy margin the sixty instances the platform runs. Threads are sized by the same law as connections, and they run out before CPU does when a dependency slows down.

## 78.17 Quick Revision Notes

- **Three memory consumers:** cache tier, application process, database. Size each in its own representation.
- **Redis:** entries x `MEMORY USAGE` per key (1,352 B for a 1,214 B value) x 1.15 fragmentation; keep used ~70% of node.
- **Working set today:** 4M x 1.35 KB = 5.4 GB. Next season: 19.2M = 26 GB -> 3 shards.
- **Hit ratio:** skewed: 10% of keys -> 90%. Uniform: ~fraction that fits. Cyclic + LRU: near zero.
- **Java object = 2 to 3x JSON.** TrackingView: 1.2 KB JSON -> ~2.9 KB heap. Measure with JOL.
- **Bound L1 by bytes** (`maximumWeight`), keep it small: it multiplies by instance count.
- **JVM process = heap + ~600 MB** (metaspace, code, threads, direct, GC). Use `MaxRAMPercentage` ~60 to 65.
- **Heap = 3 to 4x live data.**
- **DB hot set:** 16 days = ~58 GB today, ~116 GB at year one. Must fit in buffers + page cache.
- **Connections = rate x hold time:** 1,200/s x 2 ms = 2.4 busy. Pool with PgBouncer.
- **CPU:** 12,000 x 3 ms = 36 cores; /0.5; /2 vCPU; x1.5 zones; +10% = 60 instances.
- **Threads = rate x latency:** 200/s x 2 s = 400 > 200 threads. Exhaust at low CPU.

## 78.18 Mini Quiz

1. Redis reports 1,352 bytes for a key whose value is 1,214 bytes. Where do the other bytes go, and why does it matter for small values?
2. A cache holds 4.4 million entries. 9.6 million keys are polled in a 30-minute cycle. Why is LRU's hit ratio for polls near zero?
3. Why does a 1.2 KB JSON document occupy about 2.9 KB as Java objects?
4. A service runs in a 2 GiB container. Why is `-Xmx2g` wrong, and what should it be?
5. A database handles 1,200 queries per second, each holding a connection for 2 milliseconds. How many connections are needed?
6. A service needs 3 ms of CPU per request at 12,000 requests per second, on 2 vCPU instances across 3 zones. How many instances?
7. Why can a service exhaust its thread pool at 30 percent CPU?

**Answers**

1. The extra 138 bytes are Redis's per-key bookkeeping: the entry in the main hash table, the object header for the value, the string headers for both key and value, the entry in the expiry table because the key has a TTL, and the allocator rounding the value's allocation up to its next size class. For a 1.2 KB value that is about 11 percent, which matters but does not dominate. For small values it can exceed the data itself: a cache of 50-byte values may need two or three times the bytes of its contents. That is why the bytes per entry must be measured with `MEMORY USAGE` on real keys rather than estimated from value sizes, and why caches of many tiny objects sometimes pack them into hashes to share the overhead.

2. LRU evicts whichever key was used least recently. Polling touches all 9.6 million keys once per 30 minutes, so between two polls of any given key, about 9.6 million other distinct keys are accessed. A cache that holds 4.4 million entries has evicted the key long before its next poll arrives, because 4.4 million more recent keys have pushed it out. The poll misses, reloads the key, and pushes out another that will be needed soon. The only polls that hit are for keys that a consumer happened to read in the meantime. A frequency-based policy does better by holding a stable subset, giving a hit ratio near the fraction of keys that fit, but only a cache sized to the working set gives the planned 90 percent.

3. Because Java represents it as a graph of separate objects, each with overhead. Every object carries a 12-byte header and is rounded up to a multiple of 8 bytes. Every string is two objects, a 24-byte `String` and a byte array with its own 16-byte header. Every timestamp is a 24-byte `Instant`. A view with ten scan events contains around fifty objects, so headers, references, alignment, and per-string overhead add up to more than the characters themselves: each event, about 120 bytes of JSON, becomes about 248 bytes of objects. Add the cache's own node structures and the entry reaches about 2.9 KB. Canonicalising repeated strings, storing serialised bytes, or caching fewer entries are the ways to reduce it.

4. Because the container limit applies to the whole process, and the JVM uses a substantial amount of memory outside the heap: metaspace for class metadata, the code cache for compiled code, a stack for every thread, direct buffers used by network libraries, and the garbage collector's own data structures. For a Spring Boot service these come to roughly 600 MB, so a 2 GB heap in a 2 GiB container guarantees the process will exceed its limit and be killed by the kernel. Measure non-heap use with Native Memory Tracking, set the heap as a percentage of the container, around 60 to 65 percent here, roughly 1.25 GB, and cap metaspace and direct memory so they cannot grow without limit.

5. By Little's law, the average number of busy connections is the arrival rate times the hold time: 1,200 x 0.002 = 2.4. Allowing for bursts and variance, a pool of perhaps 10 to 20 server connections serves this comfortably, and the database's own cores bound how many can do useful work at once. Sixty application instances each opening ten connections would create 600, nearly all idle, each costing the database memory, and all of them contending when a slowdown wakes them together. A transaction-mode pooler lets the application side keep its pools while the database sees only the few dozen it can use.

6. 12,000 x 0.003 = 36 cores busy at peak. At a 50 percent utilisation target that needs 72 vCPU, or 36 instances of 2 vCPU. To survive losing one of three zones at peak, the remaining two must carry the full load, so multiply by 3/2: 54 instances. Add about 10 percent for instances out of service during rolling deploys and for noisy neighbours, which gives about 60. Each step is a stated assumption, which means each can be challenged: a lower CPU cost per request, a different target, or two zones instead of three would each change the answer in a predictable way.

7. Because threads are occupied by waiting as well as by computing. By Little's law, the threads in use equal the request rate times the time each request holds a thread. At 200 requests per second and 50 milliseconds each, 10 threads are busy. If a dependency slows to 2 seconds, the same 200 requests per second hold 400 threads, more than a 200-thread pool has, while the CPU does almost nothing because waiting costs no CPU. New requests queue or are rejected, and the service fails at 30 percent CPU. That is why concurrency limits, timeouts, and circuit breakers protect a resource that CPU-based autoscaling and dashboards cannot see.

## 78.19 Hands-on Exercise

**Part 1: measure Redis.** Load 100,000 realistic keys. Record `MEMORY USAGE` for a sample and `INFO memory` totals. Compute per-key overhead and the fragmentation ratio.

**Part 2: draw the hit ratio curve.** Replay a day of request logs against caches of 1, 5, 10, 25, 50, and 100 percent of the working set, once with LRU and once with LFU. Plot hit ratio against size.

**Part 3: break LRU.** Generate a cyclic access pattern over N keys against an LRU cache of 0.5N. Measure the hit ratio, then switch to a frequency-based policy and compare.

**Part 4: measure a Java object.** Use JOL to measure one realistic cached object. Compare with its JSON size. Then canonicalise repeated strings and measure again.

**Part 5: kill a container.** Run a Spring Boot service in a container with the heap set equal to the limit. Drive load until it is killed. Then enable Native Memory Tracking, measure non-heap use, and set `MaxRAMPercentage` accordingly.

**Part 6: find live data.** Run under load, trigger a full collection, and read the old generation's occupancy from the GC log. Size the heap at three to four times that.

**Part 7: size a pool.** Measure query rate and mean connection hold time. Compute the pool size with Little's law, set it, and load test at peak.

**Part 8: measure CPU per request.** Load test one instance at a steady rate, record process CPU, and divide. Then profile with async-profiler and list the five largest costs.

**Part 9: exhaust threads.** Add a dependency that sleeps for 2 seconds and drive the service at its normal rate. Watch threads exhaust while CPU stays low. Add a concurrency limit and compare.

## 78.20 Further Reading

- Nishtala et al., "Scaling Memcache at Facebook," NSDI 2013.
- Yang, Yue, and Rashmi, "A large scale analysis of hundreds of in-memory cache clusters at Twitter," OSDI 2020.
- The Redis documentation on memory optimisation, `MEMORY USAGE`, `INFO memory`, and eviction policies.
- The OpenJDK Java Object Layout (JOL) project and Aleksey Shipilëv's writing on Java object layout.
- Charlie Hunt and Binu John, *Java Performance*, for heap sizing from live data.
- The HikariCP wiki page "About Pool Sizing."
- Brendan Gregg, *Systems Performance*, and the Netflix Tech Blog post "Java in Flames."
- Chapter 7 for Little's law, Chapter 8 for throughput and thread counts, Chapter 33 for hit ratios, Chapter 35 for Redis internals, Chapter 60 for circuit breakers, Chapter 75 for the plan these numbers feed, and Chapter 77 for the hot set's on-disk size.

---

**Next chapter: Chapter 79, Bandwidth.** Why a Redis node at 18 percent CPU can still take down the tracking API, how to convert requests into bits per second on every link, and what the network costs, in throughput, in latency, and on the monthly bill.
