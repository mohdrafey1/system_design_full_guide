# Chapter 123: Distributed Cache

## 123.1 Problem Statement

A large online marketplace runs a shared cache platform. Forty nodes, 2.4 terabytes of RAM, consistent hashing in the client library (the team read Chapter 50), and about 60 services reading through it: product details, prices, sessions, seller profiles, rendered search fragments. On an ordinary day it serves 6 million operations per second at a 98.5 percent hit ratio, and the PostgreSQL fleet behind it is sized for the 90,000 reads per second that miss.

Black Friday, 21:04. Four things go wrong inside forty minutes.

**One node's host fails.** Consistent hashing does its job: only that node's 2.5 percent of keys are affected. But the client timeout is one second, and those keys receive 150,000 requests per second. **Every caller thread that touches a dead-node key blocks for a full second,** so the product service's Tomcat pools exhaust in under three seconds and requests for perfectly healthy keys start failing too. When the clients finally mark the node down, its keys remap to their ring successors, which are cold, and **the database receives 150,000 extra reads per second on top of its 90,000.** It was sized for 90,000.

**A flash-sale product page is shared on social media.** Its one key receives 700,000 reads per second. Consistent hashing balances keys, not traffic, so all 700,000 land on one node. **The node's network card saturates at 25 gigabits, and every other key on that node, 2.5 percent of the whole keyspace, now times out as well.**

**A price is corrected from 49.99 to 89.99.** The pricing service updates the row and deletes the cache key. Thirty milliseconds earlier, a slow reader had missed, read the old row, and was about to write it back. It does, after the delete. **The wrong price stays cached for the full one hour TTL, and 3,100 orders are placed at 49.99.**

**And the security team asks for an emergency kernel patch.** Each node is restarted in turn. A restarted node comes back empty, so forty restarts produce forty cold-cache stampedes, one every three minutes, for two hours.

**Consistent hashing answered one question: where does a key live. It did not answer what happens when that place is gone, overloaded, wrong, or empty.** Those four questions are what designing a distributed cache from scratch actually means.

## 123.2 Why This Problem Exists

**A cache's value is the load it keeps off the database, so its failures are measured in database load.** Chapter 33 showed the hit ratio is non-linear: falling from 98.5 to 95 percent more than triples the misses. Any event that cools part of the cache is a database event.

**A cache is a distributed system that pretends to be a hash map.** It has partitioning (Chapter 42), replication (Chapter 41), membership and failure detection (Chapter 50), and consistency with a source of truth (Chapter 34). Each of those has its own failure modes, and a hash map has none of them.

**Traffic is skewed far more than keys are.** Popularity follows a power law, so a few keys receive a large fraction of reads, and no placement function fixes a single key that is hotter than one machine.

**Caches are usually built without durability on purpose,** because RAM is the point, which means every restart, deploy, and failure throws data away and the system must survive that routinely, not exceptionally.

**And the read path and the write path race.** A cache filled from the database on a miss and invalidated on a write has two independent writers to the same key, with no ordering between them. Without a protocol, the stale value wins some fraction of the time, and at millions of operations per second "some fraction" happens every minute.

## 123.3 Real World Analogy

A chain of warehouses that stock copies of popular products near customers, backed by one central factory.

**Partitioning** is deciding which warehouse stocks which product. A good rule (consistent hashing) means opening a new warehouse moves only a small share of products. A bad rule moves almost all of them.

**A warehouse burning down** is a node failure. If the delivery drivers keep driving to the ashes for an hour before rerouting, every order behind them is late, which is the one second timeout. If the factory suddenly gets every order that warehouse used to serve, it is overwhelmed, which is the database stampede. **A standby warehouse that takes over the burned one's customers** while the factory catches up is the gutter pool in Section 123.5.7.

**One viral product** cannot be served from one warehouse no matter how well you assign products, because that warehouse's loading dock has a fixed width. **You stock the viral product in several warehouses and in every delivery van,** which is key replication and the client-side near cache.

**The stale price** is a delivery driver who picked up the old catalogue, got stuck in traffic, and pinned it to the wall after the new catalogue had already been posted. The fix is a rule that a catalogue can only be posted by whoever was handed a fresh permission slip, and posting a new catalogue cancels all outstanding slips. That is a lease.

## 123.4 Simple Explanation

**A distributed cache spreads a key-value store across many machines' RAM, so reads that would hit a database are served in under a millisecond, and it keeps doing that while machines fail, join, overheat, and restart.**

**The design has four layers, and each answers one of Section 123.1's questions:**

```
WHERE does a key live?          partitioning: consistent hashing or hash slots
                                (Chapter 50), plus a config service that
                                tells every client the same topology

WHAT if that node is gone?      fast failure detection, short timeouts,
                                replicas in other zones, a gutter pool,
                                and never a full-second wait

WHAT if one key is too hot?     near cache in the client, key replication,
                                request coalescing, leases

WHAT if the value is wrong?     delete on write, leases against stale sets,
                                CDC-driven invalidation, short TTLs as a net
```

**The numbers that drive every decision:**

```
read p99 target         < 1 ms in the same zone
hit ratio               98 percent or better (Chapter 33's non-linearity)
failure blast radius    losing one node must not raise DB load by more
                        than the DB's headroom
hottest key             must be servable at 10x one node's capacity
```

**And the central principle:**

```
THE CACHE IS ALLOWED TO LOSE DATA. IT IS NOT ALLOWED TO LOSE
THE DATABASE.

Every mechanism in this chapter exists to make sure that when
the cache misses, it misses gradually, one caller per key, and
never all at once.
```

## 123.5 Technical Deep Dive

### 123.5.1 Requirements

**Functional:**

| Operation | Semantics |
|---|---|
| `get(key)` | Return the value or a miss |
| `multiGet(keys)` | Batch read, the common case for page rendering |
| `set(key, value, ttl)` | Store with an expiry |
| `delete(key)` | Remove; used for invalidation |
| `cas(key, value, token)` | Set only if unchanged since the token was issued |
| `incr / decr` | Atomic counters, for rate limits and quotas |
| `leaseGet(key)` | A miss that also grants (or withholds) the right to fill |

**Non-functional:**

| Property | Target | Why |
|---|---|---|
| Latency | p50 under 300 microseconds, p99 under 1 ms in-zone | A page does 50 to 200 cache reads |
| Throughput | 10 million ops per second at peak, linear scaling | Black Friday is roughly 1.7x an ordinary peak |
| Availability | 99.99 percent of reads answered (hit or fast miss) | A slow miss is worse than a fast miss |
| Blast radius | One node loss raises DB reads by under 20 percent | The database's headroom |
| Elasticity | Add or remove nodes without a hit ratio cliff | Capacity changes during peaks |
| Consistency | Bounded staleness; no permanent stale entries | Section 123.1's price |
| Durability | None required | The database is the source of truth |
| Isolation | One tenant cannot evict another's working set | 60 services share the platform |

**Out of scope:** persistence, transactions across keys, and querying by value. A cache that grows those features is becoming a database, which is Chapter 35's Redis, and the design changes.

### 123.5.2 Back of the envelope

Using Chapter 76's QPS method and Chapter 78's memory sizing.

```
TRAFFIC
  peak ops                10,000,000 per second
  read : write+delete     19 : 1
  reads                   9,500,000 per second
  writes + deletes          500,000 per second

DATA
  items                   4 billion
  average key             60 bytes
  average value           600 bytes
  per-item overhead       ~56 bytes (header, pointers, CAS, expiry)
  per item                ~716 bytes
  raw                     4e9 x 716 B = ~2.9 TB
  + 20% slab/fragmentation headroom   = ~3.5 TB
  x 2 copies (two zones, 123.5.7)     = ~7 TB

MEMORY-BOUND NODE COUNT
  node: 128 GB RAM, 100 GB usable for items
  7,000 GB / 100 GB       = 70 nodes

THROUGHPUT-BOUND NODE COUNT
  plan 250,000 ops/s per node at a p99 under 1 ms
  reads go to one copy, writes go to both:
    9.5M + 2 x 0.5M = 10.5M ops/s
  10.5M / 250k            = 42 nodes

BANDWIDTH-BOUND NODE COUNT (Chapter 79)
  9.5M reads x ~700 B     = ~6.7 GB/s = ~53 Gbps aggregate
  25 Gbps NIC, plan 40% utilisation = 10 Gbps per node
  53 / 10                 = 6 nodes

ANSWER: memory binds. 70 nodes, provisioned as 80 (40 per zone)
        so one node's loss stays inside the throughput budget.
```

**Two numbers in that estimate change the design.** First, **memory binds and throughput does not,** so each node has spare throughput, which is what lets a neighbour absorb a failed node's traffic. Second, the per-node bandwidth budget is 10 Gbps, roughly 1.4 million 700-byte responses per second. **Any single key above about 200,000 reads per second is a problem no partitioning scheme solves,** which is why Section 123.5.8 exists.

**The blast radius check:**

```
hit ratio 98.5%  -> DB reads = 9.5M x 0.015 = 142,500 per second
one node of 40 per zone lost, no replica, no gutter:
  its 2.5% of reads become misses: 9.5M x 0.025 = 237,500 extra
  DB load rises 2.7x                              -> outage

with a second zone's copy serving the lost range:
  extra DB load ~0                                 -> survivable
```

### 123.5.3 API and wire protocol

**The protocol is the latency budget.** At 300 microseconds per read, HTTP and JSON are too expensive; real caches speak a compact binary or line protocol over long-lived TCP connections, pipelined.

The Memcached **meta protocol** is a good model because it carries the anti-stampede semantics in the protocol itself:

```
# Get value (v), remaining TTL (t), and CAS token (c).
mg product:8841 v t c
VA 512 t2981 c90213
<512 bytes>

# On a miss, vivify a placeholder with a 30 s TTL (N30).
mg product:8841 v c N30
   -> miss: the server creates an empty placeholder and returns
      the W flag to this caller ("you won, go fill it")
mg product:8841 v c N30
   -> placeholder exists: this caller receives the Z flag
      ("someone else is already filling it")

# Recache early: if fewer than 30 s remain (R30), one caller wins W
# while everyone else keeps receiving the still-valid value.
mg product:8841 v t R30

# Invalidate by marking stale (I) instead of deleting, so readers
# can be served the stale value briefly while one caller refills.
md product:8841 I
```

**The client-facing API** is a library, not a network endpoint, because the library owns routing, timeouts, near caching, and the lease logic:

```java
public interface DistributedCache {
    Optional<byte[]> get(String key);
    Map<String, byte[]> multiGet(Collection<String> keys);
    void set(String key, byte[] value, Duration ttl);
    void delete(String key);
    boolean cas(String key, byte[] value, long casToken, Duration ttl);
    long incr(String key, long delta, Duration ttl);

    // Read-through with stampede protection built in:
    // exactly one caller per key runs the loader.
    <T> T getOrLoad(String key, Duration ttl, Codec<T> codec, Supplier<T> loader);
}
```

**Keys are namespaced per tenant** (`pricing:v3:sku:8841`) so a tenant can be quota'd, flushed, or versioned (Chapter 34's versioned keys) without touching anyone else.

### 123.5.4 Data model: inside one node

A node is a hash table of items plus a memory manager. **Every design decision inside the node is about keeping p99 under a millisecond while memory is always full,** because a cache at steady state is always evicting.

**Item layout:**

```
+-----------------------------------------------------------+
| hash chain ptr | LRU prev | LRU next | expiry (32) | flags |
| CAS (64)       | key len  | value len| slab class  |       |
| key bytes ...  | value bytes ...                           |
+-----------------------------------------------------------+
  ~56 bytes of header per item. At 4 billion items that is
  224 GB of pure overhead, which is why small values are
  expensive and why the estimate above counts it.
```

**Memory allocation: slabs, not malloc.** Chapter 36's slab allocator divides memory into classes of fixed-size chunks (96 B, 120 B, 152 B, growing by a factor of about 1.25). An item goes in the smallest class that fits. No fragmentation over time and O(1) allocation, at the cost of internal waste and **slab calcification**, where memory assigned to one class early cannot serve a class that became popular later. A background slab rebalancer moves pages between classes.

**Eviction: segmented LRU, or frequency-aware admission.** Plain LRU lets one large scan evict the entire hot set. Two better options:

```
SEGMENTED LRU (modern Memcached)
  HOT  -> new items land here briefly
  WARM -> items accessed twice are promoted here
  COLD -> eviction happens from the tail of COLD only
  A scan fills HOT and COLD and never touches WARM.

W-TinyLFU (Caffeine, and several newer cache servers)
  a small admission window + a frequency sketch
  a new item displaces a victim only if it has been seen
  more often than the victim. One-hit wonders never get in.
```

**Expiry: lazy plus sampled.** Checking TTLs on read is free; a background crawler reclaims expired items nobody reads. Never scan the whole table in one pass, because Chapter 35's single long operation is a latency spike for every request on the node.

**Threading.** Chapter 36's model: a listener thread accepts connections, N worker threads each run an event loop over their share of connections, and the hash table uses striped locks. **The node must use all its cores,** because Section 123.5.2 budgets 250,000 ops per second per node.

**Multi-tenancy inside the node.** Sixty services sharing one LRU means a batch job warming millions of rarely read keys evicts the checkout service's sessions. Two options: separate pools per tenant class (the Facebook approach, Section 123.9), or per-tenant memory quotas enforced in the node. **Separate pools are simpler and are the default for anything latency critical.**

### 123.5.5 High level design

```mermaid
graph TB
    subgraph App["Application instance"]
        SVC[Service code] --> LIB[Cache client library<br/>ring + near cache + leases]
    end
    LIB -->|topology watch| CFG[(Config service<br/>etcd / ZooKeeper)]
    CTRL[Cluster controller<br/>health, resharding, warmup] --> CFG
    LIB -->|reads: local zone| ZA[Zone A pool<br/>40 nodes]
    LIB -->|writes/deletes: both zones| ZA
    LIB -->|writes/deletes: both zones| ZB[Zone B pool<br/>40 nodes]
    LIB -.->|zone A node down| ZB
    LIB -.->|both down| GUT[Gutter pool<br/>small, short TTL]
    LIB -->|miss, one caller per key| DB[(PostgreSQL)]
    DB -->|CDC| CDC[Debezium -> Kafka]
    CDC --> INV[Invalidation workers] -->|delete| ZA
    INV -->|delete| ZB
    CTRL -.->|probes| ZA
    CTRL -.->|probes| ZB
```

```
 APPLICATION INSTANCE
   service code -> cache client library
                    | consistent hash ring (from config service)
                    | near cache for hot keys (Section 123.5.8)
                    | lease / single-flight logic
                    | 20 ms timeouts, never 1 s
                    |
     +--------------+------------------------------+
     | reads (local zone)                          | writes + deletes (both zones)
     v                                             v
  ZONE A POOL (40 nodes)                      ZONE B POOL (40 nodes)
     |  node down? read zone B's copy instead
     |  both down?  GUTTER POOL (short TTL), never straight to DB
     v
  miss -> exactly ONE caller per key loads from PostgreSQL

  PostgreSQL --CDC--> Kafka --> invalidation workers --> delete in BOTH zones

  CONTROL PLANE
    config service (etcd): the one topology every client agrees on
    cluster controller: health probes, add/remove nodes, warm new nodes
```

**Three topology choices, and why this design uses a smart client:**

| Routing | How | Gains | Costs |
|---|---|---|---|
| **Smart client** | Library hashes the key and connects directly | One network hop; no proxy fleet | Library in every language; upgrades are slow |
| **Proxy** (mcrouter, twemproxy, Envoy) | Client talks to a local or remote proxy that routes | Thin clients; central routing policy | Extra hop; another fleet to run |
| **Server-side** (Redis Cluster) | Any node answers or redirects with MOVED | Clients learn topology from the servers | Redirect hops during resharding; cluster bus |

**Smart client with a sidecar proxy as the escape hatch** is the common answer at scale: the JVM services use the library, other languages go through a local proxy that implements the same routing. **What must never happen is two clients disagreeing about topology,** which is why both read it from the same config service.

### 123.5.6 Deep dive 1: partitioning, routing, and resharding without going cold

**Ring or slots.** Two production shapes:

```
CONSISTENT HASH RING (Chapter 50)
  each node owns ~150 virtual points on a 2^32 ring
  key -> first point clockwise
  adding node 41 of 41 moves ~1/41 of keys

HASH SLOTS (Redis Cluster)
  16,384 fixed slots; slot = CRC16(key) mod 16384
  a slot map assigns slots to nodes
  resharding moves whole slots, explicitly, one at a time
```

**Slots are easier to operate** because the unit of movement is explicit and countable: "move slots 4,096 to 4,351 from node 7 to node 41" is a plan an operator can read, pause, and roll back. **A ring is simpler to build** and needs no slot map. This design uses a ring with virtual nodes, versioned in the config service.

```java
// The client's routing table. Immutable: a topology change builds a
// new Ring and swaps the reference atomically, so a request never sees
// half of an old topology and half of a new one.
public final class Ring {
    private final NavigableMap<Long, CacheNode> points;
    private final long version;

    public Ring(List<CacheNode> nodes, int vnodes, long version) {
        TreeMap<Long, CacheNode> m = new TreeMap<>();
        for (CacheNode n : nodes) {
            for (int i = 0; i < vnodes; i++) {
                m.put(hash64(n.id() + "#" + i), n);
            }
        }
        this.points = Collections.unmodifiableNavigableMap(m);
        this.version = version;
    }

    public CacheNode nodeFor(String key) {
        Map.Entry<Long, CacheNode> e = points.ceilingEntry(hash64(key));
        return (e != null ? e : points.firstEntry()).getValue();
    }

    // multiGet is the hot path for page rendering: group keys by node so
    // a 120-key page costs one request per node, sent in parallel.
    public Map<CacheNode, List<String>> group(Collection<String> keys) {
        Map<CacheNode, List<String>> byNode = new HashMap<>();
        for (String k : keys) {
            byNode.computeIfAbsent(nodeFor(k), n -> new ArrayList<>()).add(k);
        }
        return byNode;
    }

    private static long hash64(String s) {
        // xxHash or murmur3; must be identical in every client language.
        return LongHashFunction.xx3().hashChars(s);
    }
}
```

**The topology must be one fact, not many opinions.** If client A believes key K lives on node 7 and client B believes it lives on node 41, then a delete from A and a set from B land on different nodes and the stale copy on node 7 survives until its TTL. The config service holds `{version, nodes}`; clients watch it and swap rings atomically; nodes reject requests stamped with a topology version older than their own during a migration window.

**Adding a node without a cold range.** Consistent hashing limits the movement to 1/N of keys, but those keys still arrive at an empty node. At 10 million ops per second, 1/41 of reads is 230,000 misses per second for as long as the new node is cold. **Warm it first:**

```
1. Controller adds node 41 to the config as WARMING.
2. Clients send reads for node 41's ranges to the OLD owner (still
   authoritative) and DUAL-WRITE sets and deletes to both.
3. A warmer copies node 41's ranges from the old owners
   (scan by slot or by hash range, rate limited).
4. When the copy is complete, the controller flips node 41 to ACTIVE.
   Clients now read from it. The old owners' copies age out by TTL.
```

**Dual-writing deletes during the warm phase is the part people forget.** Without it, an invalidation that arrives mid-copy goes only to the old owner, and the warmer then copies the stale value onto the new one.

**Rolling restarts** are the same problem: a restarted node is empty. Two fixes, and production uses both: **warm restart** (Memcached can keep its item memory in a file on tmpfs or a DAX device and restore it after a restart, so a process restart is not a cold start), and **restart-from-peer**, where the zone B copy repopulates zone A's node before it rejoins.

### 123.5.7 Deep dive 2: replication, failure detection, and surviving node loss

Section 123.1's first failure had two parts: callers waiting a full second, and a database receiving a dead node's entire load. **Both are fixed by deciding, in advance, exactly where a read goes when its node is unavailable.**

**Replicate across zones, read locally.** Every write and delete goes to both zone pools; every read goes to the local zone. This is the shape Netflix publishes for EVCache.

```
write(K)  -> zone A node(K) and zone B node(K), in parallel
read(K)   -> zone A node(K)
             timeout / down -> zone B node(K)       (cross-zone hop, ~1 ms)
             both down      -> gutter pool
             gutter miss    -> database, one caller per key
```

**Replication here is best effort, and that is deliberate.** There is no consensus, no log, and no acknowledgement quorum: a write that reaches only one zone leaves the other zone with a miss or an older value, which a TTL bounds. **A cache replicates for availability of reads, not durability of writes,** so it accepts weak consistency between copies that a database never would (Chapter 41).

**Failure detection is a client job first and a controller job second.**

```java
// Per-node health in the client. Timeouts are short because a cache
// read that takes 20 ms has already failed: the database is faster.
public final class NodeHealth {
    private static final Duration OP_TIMEOUT   = Duration.ofMillis(20);
    private static final int      TRIP_AFTER   = 5;      // consecutive failures
    private static final Duration PROBE_EVERY  = Duration.ofMillis(500);

    private final AtomicInteger consecutiveFailures = new AtomicInteger();
    private volatile long downUntilNanos = 0;

    public boolean available() {
        return System.nanoTime() >= downUntilNanos;
    }

    public void onSuccess() { consecutiveFailures.set(0); }

    public void onFailure() {
        if (consecutiveFailures.incrementAndGet() >= TRIP_AFTER) {
            // Stop sending traffic; one probe per interval decides when
            // it comes back. This is Chapter 60's circuit breaker per node.
            downUntilNanos = System.nanoTime() + PROBE_EVERY.toNanos();
        }
    }
}
```

**Twenty milliseconds, not one second.** The arithmetic from Section 123.1: 150,000 requests per second each waiting one second means 150,000 threads in flight. At 20 milliseconds it is 3,000 for at most a hundred milliseconds, after which the per-node breaker opens and the wait drops to zero. **A cache timeout should be shorter than the database query it protects,** because otherwise the miss path is faster than the failure path.

**The controller confirms and acts.** Clients report failures; the controller probes from several vantage points, and only after a quorum agrees does it mark the node DOWN in the config service. **Clients must not remove a node from the ring on their own,** because a client with a partitioned network link would remap keys that every other client still routes to the original node, and the two populations then write to different places (Chapter 50's membership problem).

**The gutter pool** handles the moment when both copies of a range are unavailable, or when there is only one zone. It is a small, separate pool (a few percent of the main pool's size). When a node is down, clients send its reads and fills to the gutter instead of remapping onto healthy ring neighbours. Entries in the gutter get a short TTL, around ten seconds.

```
WHY NOT REMAP TO THE RING SUCCESSOR?
  The successor is already full and busy. Remapping doubles its
  load, it may fail too, and the failure cascades around the ring.
  When the original node returns, its stale copies are served again.

WHY THE GUTTER?
  It is empty and idle by design, so it absorbs the load.
  Short TTLs mean nothing stale survives long, which removes the
  need to invalidate the gutter on every write.
```

**This is the mechanism Facebook's memcache paper describes,** and the paper reports that it sharply reduces client-visible failures while shielding the backing databases from the load a failed server would otherwise send them.

**Do not fail over to the database directly.** Every miss that falls through must go through single-flight (Section 123.5.8), so a dead node with 50,000 distinct hot keys produces at most 50,000 database reads, once each, rather than 150,000 per second continuously.

### 123.5.8 Deep dive 3: hot keys, stampedes, and staying consistent with the database

**Hot keys.** Section 123.1's flash-sale product: 700,000 reads per second on one key, while one node's budget is about 250,000 operations and 10 Gbps. Placement cannot help, so the answer is copies.

**Layer one, a near cache in the client.** Each application instance keeps a small in-process cache (Caffeine) for keys detected as hot, with a TTL of one to five seconds. Two hundred instances each serving the hot key from local memory turns 700,000 network reads into about 200 refreshes per TTL period.

```java
// Hot key detection in the client: a frequency sketch over a sliding
// window. Keys above the threshold are promoted to the near cache.
public final class HotKeyTracker {
    private volatile CountMinSketch sketch = newSketch();
    private final Set<String> hot = ConcurrentHashMap.newKeySet();
    private final long threshold;   // reads per window, per instance

    public HotKeyTracker(long threshold) { this.threshold = threshold; }

    public void record(String key) {
        sketch.add(key, 1);
        if (sketch.estimateCount(key) > threshold) hot.add(key);
    }

    public boolean isHot(String key) { return hot.contains(key); }

    @Scheduled(fixedRate = 5_000)
    public void rotate() {          // a new window every 5 s
        sketch = newSketch();
        hot.clear();
    }

    private static CountMinSketch newSketch() {
        // stream-lib's sketch: 0.01% error, 99% confidence, fixed seed.
        return new CountMinSketch(0.0001, 0.99, 42);
    }
}

public Optional<byte[]> get(String key) {
    hotKeys.record(key);
    if (hotKeys.isHot(key)) {
        byte[] local = nearCache.getIfPresent(key);   // Caffeine, 2 s TTL
        if (local != null) return Optional.of(local);
    }
    Optional<byte[]> v = remoteGet(key);
    if (hotKeys.isHot(key)) v.ifPresent(b -> nearCache.put(key, b));
    return v;
}
```

**The near cache costs staleness** bounded by its TTL, and that is the trade: two seconds of staleness on a product description is acceptable; on a stock count at checkout it is not, so the checkout path bypasses it.

**Layer two, key replication on the server side.** For keys known in advance to be hot (the homepage banner, a flash-sale SKU), the client writes `K#0` to `K#7` on eight different nodes and readers pick one at random. Writes cost 8x; reads spread 8x. This is Chapter 50's "replication rather than placement".

**Stampedes.** When a hot key expires, every concurrent reader misses. Chapter 33 listed the defences; in a distributed cache the strongest is in the server: **leases**.

```
LEASE PROTOCOL (Facebook's memcache, and Memcached's meta N/W/Z flags)

reader 1: get K -> MISS + lease token 7731        (you fill it)
reader 2: get K -> MISS + "wait"                  (someone is filling)
reader 2: retries after 10 ms -> HIT, once reader 1 has set it
reader 1: loads from DB, set K value token=7731   -> ACCEPTED

The database sees ONE read for K, not one per concurrent reader.
```

**Leases also fix Section 123.1's stale price,** which is the subtler win.

```
WITHOUT LEASES
  t0   reader R misses K, reads row: price 49.99
  t1   writer W updates row to 89.99, deletes K
  t2   R sets K = 49.99                     <- stale, lives one hour

WITH LEASES
  t0   R misses K, receives lease 7731, reads row: 49.99
  t1   W updates row, deletes K -> THE DELETE INVALIDATES LEASE 7731
  t2   R sets K = 49.99 token=7731 -> REJECTED (lease no longer valid)
  t3   next reader misses, gets a fresh lease, reads 89.99
```

```java
// Read-through with leases. The cache server enforces the rule that a
// set is only accepted with a lease token that no delete has revoked.
public <T> T getOrLoad(String key, Duration ttl, Codec<T> codec, Supplier<T> loader) {
    for (int attempt = 0; attempt < 5; attempt++) {
        LeaseResult r = client.leaseGet(key);
        switch (r.status()) {
            case HIT:
                return codec.decode(r.value());
            case MISS_LEASE_GRANTED: {
                T fresh = loader.get();                       // the ONE database read
                client.leaseSet(key, codec.encode(fresh), r.token(), ttl);
                // If a delete arrived in between, the set is rejected by the
                // server and the next reader loads the newer row. Correct either way.
                return fresh;
            }
            case MISS_LEASE_HELD_ELSEWHERE:
                if (r.staleValue() != null) {
                    return codec.decode(r.staleValue());      // serve stale while refilling
                }
                sleepQuietly(Duration.ofMillis(10L << attempt)); // 10, 20, 40, 80 ms
                break;
        }
    }
    // The filler is slow or died. Fall through once, bounded by a
    // per-key semaphore so this path cannot itself become a stampede.
    return loadWithPerKeyLimit(key, loader);
}
```

**Invalidation: delete, from the change stream.** Chapter 34's rules apply. The writer deletes rather than sets (a set from the writer races with other writers; a delete is idempotent). And deletes come from the database's change stream as well as from the writing service, because services forget, deploy partially, or crash between commit and delete.

```java
// Every committed row change becomes a delete in both zones. This is the
// shape of Facebook's mcsqueal and of Uber's CacheFront invalidation.
@KafkaListener(topics = "pg.public.prices", groupId = "cache-invalidator")
public void onChange(ChangeEvent event, Acknowledgment ack) {
    String key = "pricing:v3:sku:" + event.after().get("sku_id");
    cache.deleteAllZones(key);          // idempotent, safe to repeat
    ack.acknowledge();                  // only after both zones confirmed
}
```

**The combination gives bounded staleness:** the service's own delete makes the common case immediate, the CDC delete catches every missed or failed one within seconds, leases stop slow readers from resurrecting old values, and the TTL is the last net for anything all three missed.

### 123.5.9 Scaling

**Scaling the pool:** add nodes with warming (Section 123.5.6). Because memory binds, adding nodes adds hit ratio as well as headroom; Chapter 33's curve says to measure the hit ratio against cache size before buying RAM.

**Scaling the fan-out:** a page that reads 200 keys spread over 80 nodes sends up to 80 requests and must wait for the slowest. **The tail of a fan-out is the tail of the slowest node,** so at 80 nodes a 1-in-100 slow response hits most pages. Fixes: batch by node (Section 123.5.6), limit outstanding requests per client (Facebook's sliding window against incast), and hedge requests to the other zone after the p95 latency.

**Scaling across regions:** each region runs its own pools. The database replicates across regions (Chapter 44), and each region's invalidation workers consume that region's change stream, so a cache is never invalidated before its local replica has the new row. **Invalidating a regional cache from the primary region's stream is a bug,** because the next miss reads the not-yet-replicated row from the local replica and caches the old value.

**Scaling tenants:** separate pools for workloads with different shapes (small hot session keys versus large rendered fragments), quotas within shared pools, and per-tenant hit ratio and eviction metrics so a tenant that thrashes is visible.

### 123.5.10 Failure handling

| Failure | Detection | Response | DB impact |
|---|---|---|---|
| Single node crash | Client timeouts, controller probe quorum | Read other zone; gutter if none | Near zero |
| Slow node (GC, noisy neighbour) | p99 per node in client | Breaker opens; hedge to other zone | Near zero |
| Whole zone pool lost | Controller | All reads to the other zone (capacity planned for it) | Small |
| Hot key | Client sketch; per-node ops metric | Near cache plus key replication | None |
| Expiry stampede | Lease contention metric | Leases; serve stale while refilling | One read per key |
| Missed invalidation | CDC lag; stale-read sampling | CDC delete; TTL as the final net | None |
| Restart / deploy | Planned | Warm restart, or refill from peer zone | Near zero |
| Config service down | Watch error | Keep the last known topology; block topology changes | None |
| Network partition, client side | Only this client sees failures | Client opens breakers locally; does NOT change the ring | Small |

## 123.6 Architecture Diagram

```mermaid
graph TB
    subgraph Region["One region"]
        APP[App instances<br/>client library: ring, near cache,<br/>leases, 20 ms timeouts, breakers]
        subgraph AZA["Zone A"]
            PA[Main pool A<br/>40 nodes, segmented LRU]
        end
        subgraph AZB["Zone B"]
            PB[Main pool B<br/>40 nodes]
        end
        G[Gutter pool<br/>short TTL]
        CFG[(Config service<br/>versioned topology)]
        CTRL[Controller<br/>probes, warmup, resharding]
        DB[(PostgreSQL primary + replicas)]
        K[Kafka: CDC stream]
        INV[Invalidation workers]
    end
    APP -->|read local| PA
    APP -->|write + delete| PA
    APP -->|write + delete| PB
    APP -.->|A down| PB
    APP -.->|both down| G
    APP -->|lease winner only| DB
    APP --> CFG
    CTRL --> CFG
    DB --> K --> INV
    INV --> PA
    INV --> PB
```

```
                       +----------------------------+
                       |   config service (etcd)    |<---- controller: probes,
                       |   topology v812            |      warmup, add/remove
                       +-------------+--------------+
                                     | watch
  +----------------------------------v-----------------------------------+
  | APP INSTANCE: client library                                         |
  |   ring v812 | near cache (hot keys, 2 s) | leases | breakers | 20 ms |
  +-----+----------------------+------------------------+----------------+
        | read (local)         | write/delete both      | lease winner only
        v                      v                        v
  +-----------+          +-----------+            +-------------+
  | POOL A    |  <-----> | POOL B    |            | PostgreSQL  |
  | zone A    |  fallback| zone B    |            +------+------+
  +-----------+          +-----------+                   | CDC
        |  both down                                     v
        v                                         Kafka -> invalidation
  +-----------+                                   workers -> delete in A and B
  | GUTTER    |  short TTL, empty by design
  +-----------+
```

## 123.7 Request Flow

```mermaid
sequenceDiagram
    participant S as Service
    participant L as Client library
    participant A as Zone A node
    participant B as Zone B node
    participant D as Database

    S->>L: getOrLoad(product:8841)
    L->>A: lease-get product:8841
    A-->>L: MISS, lease 7731
    L->>D: SELECT product 8841
    D-->>L: row
    L->>A: lease-set token 7731
    L->>B: set (replica)
    L-->>S: value

    Note over S,D: concurrent readers during the fill
    S->>L: getOrLoad(product:8841)
    L->>A: lease-get
    A-->>L: MISS, lease held elsewhere
    L->>L: wait 10 ms
    L->>A: lease-get
    A-->>L: HIT

    Note over A: node A crashes
    S->>L: get(product:8841)
    L->>A: get (20 ms timeout)
    A--xL: timeout x5, breaker opens
    L->>B: get from zone B
    B-->>L: HIT
    Note over L,D: no database load from the failure
```

1. **The first reader to miss receives a lease** and is the only one to query the database.
2. **Concurrent readers wait briefly or receive the stale value,** never query the database.
3. **The fill goes to both zones,** so either zone can answer next time.
4. **A dead node costs at most five 20 millisecond timeouts per client** before its breaker opens.
5. **The other zone's copy answers,** and the database never sees the failure.

## 123.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Client library | Routing, timeouts, near cache, leases | Long timeouts block callers | 20 ms timeouts; per-node breakers |
| Ring / slot map | Key to node | Clients disagree on topology | One versioned topology in the config service |
| Config service | Source of truth for membership | Unavailable during a change | Clients keep last known topology |
| Controller | Health, resharding, warmup | Flaps a node in and out | Probe quorum; hysteresis |
| Cache node | Stores items in RAM | Slow under eviction pressure | Segmented LRU or W-TinyLFU; slab rebalancer |
| Zone replica | Second copy for reads | Diverges from primary copy | TTLs; deletes to both zones |
| Gutter pool | Absorbs a dead node's load | Holds stale data | Short TTL, around 10 s |
| Near cache | Hot key absorption | Serves stale data | TTL of 1 to 5 s; bypass on critical paths |
| Lease mechanism | One filler per key; blocks stale sets | Filler dies holding a lease | Lease timeout; bounded fallback |
| CDC invalidation | Catches every committed change | Consumer lag | Lag alerts; deletes are idempotent |
| Warmer | Fills new or restarted nodes | Copies a value invalidated mid-copy | Dual-write deletes during warmup |

## 123.9 Production Example

**Facebook's "Scaling Memcache at Facebook"** (NSDI 2013) is the reference design for this chapter and is worth reading in full. It describes leases for both stampedes and stale sets, the gutter pool for node failures, mcsqueal for invalidations driven by the MySQL commit log, regional pools and cold-cluster warmup, and the incast problem created by a page's fan-out. Most of Sections 123.5.7 and 123.5.8 are that paper's lessons, restated.

**Netflix's EVCache** is a Memcached-based distributed cache that replicates every write to a copy in each availability zone and reads from the local zone, falling back to another zone on a miss or failure. Netflix has published about its cross-region replication through Kafka and about a cache warmer that populates new clusters from existing ones so that scaling does not create a cold cache, which is Section 123.5.6's warming step.

**Twitter's Twemcache and Pelikan** document the in-node concerns of Section 123.5.4: slab calcification, the cost of per-item overhead at billions of small items, and the case for a cache server designed around predictable tail latency rather than feature breadth.

**Uber's CacheFront** puts an integrated cache in front of their Docstore database and publishes the consistency approach in Section 123.5.8: reads through the cache, invalidation driven by the database's change stream, and an explicit measurement of how stale the cache is, so staleness is a number rather than a hope.

**Redis Cluster and Amazon ElastiCache** show the server-side routing alternative: 16,384 hash slots, `MOVED` and `ASK` redirections during resharding, and replicas promoted by the cluster itself. It is the right choice when the cache needs Redis's data structures (Chapter 35), with the cost that failover involves the cache servers agreeing among themselves.

**Memcached's meta protocol and warm restart** are the server features that turned several of these patterns from client conventions into protocol semantics: the `N`, `R`, `W`, `Z` and `I` flags in Section 123.5.3 implement leases and stale-while-revalidate, and warm restart lets a process restart keep its memory.

## 123.10 Advantages

- **Sub-millisecond reads** at millions of operations per second, which no database matches at the same cost.
- **Linear scaling** for both memory and throughput, because nodes share nothing.
- **Node loss is invisible** to the database with zone replicas and a gutter pool.
- **Hot keys are absorbed** by the near cache and key replication rather than melting one node.
- **Stampedes collapse to one database read per key** with leases.
- **Staleness is bounded** by layered invalidation rather than by TTL alone.
- **Capacity can be added during a peak** because warming removes the cold-range cliff.

## 123.11 Limitations

- **No durability.** Anything only in the cache is gone on restart; it must always be re-derivable.
- **Consistency is bounded, never strong.** Replicas, near caches and gutters each add a window of staleness.
- **Replication doubles memory,** which is the largest line on the bill when memory binds.
- **The smart client is a distributed system in a library,** and every language needs a faithful implementation.
- **Fan-out amplifies tail latency,** so one slow node affects most pages.
- **Multi-key operations are not atomic** across nodes.
- **Leases add a round trip and a wait** for readers that lose the race.

## 123.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Smart client routing | One hop, no proxy fleet | A library per language, slow upgrades | Extra hop through a proxy |
| Hash slots vs ring | Explicit, reviewable resharding | A slot map to manage | Movement is implicit in ring geometry |
| Two-zone replication | Node and zone loss invisible to the DB | 2x memory; divergent copies | A dead node's range hits the database |
| Gutter pool | Absorbs failures without cascading | Small extra pool; short-lived staleness | Ring successors overload and cascade |
| 20 ms timeouts | Failures cost almost nothing | False timeouts under brief spikes | Caller threads exhaust on one dead node |
| Near cache | Hot keys absorbed in process | Seconds of staleness | One key can saturate one node |
| Leases | One fill per key; no stale sets | A wait and a retry for losers | Stampedes and resurrected stale values |
| CDC invalidation | Every committed change invalidated | Kafka, Debezium, consumer lag | Missed deletes live until TTL |
| Warm before activate | No cold range on scale-out | Slower scale-out; dual writes | A hit ratio dip on every topology change |

**The trade at the centre: you spend memory, complexity, and a little staleness to make the cache's failures invisible to the database.** A cache that is cheap and simple but turns every node loss into a database event has not removed load from the database; it has only postponed it to the worst possible moment.

## 123.13 Common Mistakes

- **Cache timeouts longer than the database query,** so a dead node is worse than no cache.
- **Clients removing nodes from the ring on their own,** splitting the fleet into two topologies.
- **Remapping a dead node's keys onto ring neighbours,** cascading the overload.
- **Falling through to the database on every miss** without single-flight or leases.
- **Setting the cache from the writer** instead of deleting, racing with other writers.
- **No defence against the slow-reader stale set,** so old values outlive the write.
- **Trusting the writing service to invalidate,** with no change-stream backstop.
- **Invalidating a regional cache before the regional replica has the row.**
- **One shared LRU for all tenants,** so a batch job evicts the checkout path.
- **Activating new nodes cold** during the peak that motivated adding them.
- **Ignoring per-item overhead** when values are small, so memory estimates are wrong by a third.
- **Treating the cache as a database,** with data that exists nowhere else.

## 123.14 Interview Questions

1. Estimate the node count for 10 million ops per second and 4 billion items. Which resource binds?
2. A node dies. Walk through exactly what happens to reads for its keys, and to database load.
3. Why should a cache client's timeout be shorter than the database query it protects?
4. Why not remap a dead node's keys to its ring successor?
5. One key receives 700,000 reads per second. What do you do?
6. Explain how leases prevent both stampedes and stale sets.
7. How do you keep the cache consistent with the database when writers sometimes forget to invalidate?
8. Smart client, proxy, or server-side routing: when is each right?
9. How do you add a node during a peak without a hit ratio dip?
10. How do you invalidate caches in multiple regions without caching stale replica reads?
11. Why replicate a cache at all, given the database is the source of truth?

## 123.15 Production Best Practices

- **Size by the binding resource,** usually memory, and verify throughput and bandwidth have headroom for a failed neighbour.
- **Keep one versioned topology** in a config service; clients swap rings atomically.
- **Use timeouts in tens of milliseconds** with per-node circuit breakers.
- **Replicate across zones and read locally,** falling back cross-zone before the database.
- **Run a gutter pool** for ranges with no healthy copy, with short TTLs.
- **Use leases or single-flight on every read-through path.**
- **Delete on write, and back it with CDC-driven deletes.**
- **Detect hot keys in the client** and serve them from a near cache with a seconds-scale TTL.
- **Warm new and restarted nodes** before they take reads; dual-write deletes while warming.
- **Separate pools for workloads with different shapes** or criticality.
- **Monitor per-node p99, per-tenant hit ratio, eviction rate, lease contention, and CDC lag.**
- **Game-day the failures:** kill a node, kill a zone, inject a hot key, and watch database load.

## 123.16 Summary

A distributed cache spreads a key-value store across many machines' memory so reads that would hit the database return in under a millisecond. Section 123.1's team had already solved the part most people think of as the design, placing keys with consistent hashing, and still had four outages in forty minutes, because placement answers where a key lives and says nothing about what happens when that place is gone, overloaded, wrong, or empty.

**The estimate shapes the design.** At 10 million operations per second and 4 billion items, memory binds and throughput does not, which means each node has spare throughput to absorb a failed neighbour's reads. The same estimate shows that one node's bandwidth caps a single key at a few hundred thousand reads per second, so hot keys are a certainty that partitioning cannot address.

**Node loss is handled by deciding in advance where a read goes.** Writes and deletes go to a copy in each zone and reads go to the local copy, so a dead node's reads are served by the other zone. Short timeouts and per-node circuit breakers mean a dead node costs callers a few milliseconds rather than a full second each, and a controller with a probe quorum, not each client individually, changes the topology. A small gutter pool with short TTLs absorbs ranges with no healthy copy, instead of remapping onto busy neighbours and cascading the failure around the ring.

**Hot keys and stampedes are handled with copies and leases.** A near cache in each client serves detected hot keys from process memory for a second or two, and known hot keys are replicated across several nodes. Leases let exactly one reader per key fill a miss while others wait or receive the stale value, which collapses a stampede to one database read. The same lease, revoked by a delete, stops a slow reader from writing back a value that was invalidated while it was loading, which is exactly Section 123.1's stale price.

**Consistency with the database is layered, not assumed.** The writing service deletes, the database's change stream deletes again in every zone to catch anything missed, leases stop stale sets, and the TTL is the final net. Cold ranges are avoided by warming new and restarted nodes before they serve reads. The result is a cache that is allowed to lose data constantly and never lets that loss reach the database all at once, which is the only property that justifies running one.

## 123.17 Quick Revision Notes

- **The cache may lose data; it may not lose the database.** Every miss must be gradual, one caller per key.
- **Estimate:** 10M ops/s, 4B items at ~716 B each, x2 zones = ~7 TB. **Memory binds** (70 nodes); throughput needs 42.
- **One node's NIC caps a single key** at a few hundred thousand reads per second: **hot keys need copies, not placement.**
- **One versioned topology** in a config service. **Clients never remove nodes on their own.**
- **Timeouts in tens of ms,** per-node breakers. **A cache timeout must be shorter than the DB query.**
- **Write both zones, read local,** fall back cross-zone, then **gutter pool** (short TTL), then DB with single-flight.
- **Never remap a dead node onto ring neighbours:** it cascades.
- **Leases:** one filler per key (stampede fix) and **a delete revokes the lease** (stale-set fix).
- **Delete, do not set, on write.** Back it with **CDC deletes.** TTL is the last net.
- **Near cache with 1 to 5 s TTL** for detected hot keys; bypass on correctness-critical paths.
- **Warm before activate;** dual-write deletes during warmup. **Warm restart** for rolling deploys.
- **Regional invalidation from the regional change stream,** never before the local replica has the row.
- **Separate pools** for different workload shapes and criticality.

## 123.18 Mini Quiz

1. The estimate gives 70 nodes for memory and 42 for throughput. Why is the spare throughput valuable rather than wasted?
2. A node dies and the client timeout is one second. Why does this take down healthy keys too?
3. Why is the gutter pool better than remapping a dead node's keys to its ring successor?
4. A reader misses, reads the database, and sets the value after a writer's delete. How do leases prevent this?
5. One key receives 700,000 reads per second. Why does adding nodes not help?
6. Why must invalidations be driven by the change stream as well as by the writing service?
7. A new node is added during Black Friday. What goes wrong if it is activated immediately, and what is the fix?

**Answers**

1. Because spare throughput is exactly what lets the system absorb failures without involving the database. When a node fails, its reads must be served somewhere, and in this design they go to the other zone's copy of the same range, which is another node that was already serving its own local traffic. If every node ran at its throughput limit, the fallback node would saturate under the doubled load and fail too. Since memory forces 70 nodes while throughput needs only 42, each node runs at roughly 60 percent of its throughput budget, so absorbing a failed peer's reads keeps it within budget. Sizing to the binding resource and then checking the others for failure headroom is the general method from Chapter 75.

2. Because blocking threads, not the dead node, is what exhausts capacity. The dead node's keys receive 150,000 requests per second, and each one holds a caller's thread for a full second before timing out, so the services need 150,000 threads in flight just to wait. Their request pools are a few hundred threads per instance and fill within seconds, after which requests for keys on perfectly healthy nodes cannot get a thread either. This is Chapter 60's cascade, delivered through the cache client. A 20 millisecond timeout with a per-node circuit breaker that opens after a handful of failures caps the waiting at a tiny fraction of that and then drops it to zero.

3. Because the ring successor is already a full, busy node, and remapping sends it the dead node's entire load on top of its own. If the extra load pushes it over its limit it fails as well, its keys remap to the next successor, and the failure walks around the ring. Remapping also leaves stale copies behind: when the original node returns, it serves whatever values it held before the failure, which may have been invalidated in the meantime on the successor. The gutter pool is empty and idle by design, so it absorbs the load without risk to the main pool, and its short TTLs mean anything it caches expires within seconds, which removes the need to invalidate it.

4. The cache server issues a lease token with the miss, and a delete of that key revokes every outstanding lease on it. The slow reader's set carries its token, so when the set arrives after the writer's delete, the server sees a revoked token and rejects the set. The cache entry stays empty, the next reader misses, receives a new lease, and reads the updated row. Without leases the cache has two independent writers to the same key, the read-path fill and the write-path invalidation, with no ordering between them, and whichever arrives last wins. Leases impose an order: a fill is valid only if no invalidation happened since the miss that started it.

5. Because partitioning distributes keys, and one key always maps to exactly one node however many nodes there are. Adding nodes spreads the other keys more thinly but leaves the hot key's 700,000 reads on whichever node owns it, which exceeds its throughput and network budget. The fix is copies of the key: a near cache in each application instance that serves the key from process memory with a short TTL, so most reads never cross the network, and for known hot keys, writing the value under several suffixed keys on different nodes and having readers choose one at random. Both trade a bounded amount of staleness or write amplification for read capacity that scales with the number of copies.

6. Because the writing service is not a reliable source of invalidations. It can crash between committing the transaction and deleting the key, it can be deployed partially with old code that forgets a new cache key, another service or a migration script can change the row directly, and a delete can fail on the network. Any of those leaves a stale entry for the full TTL. The database's change stream records every committed change regardless of who made it, so a consumer that converts each change into deletes in every zone catches all of them within seconds. The service's own delete remains for speed, the change stream supplies completeness, and deletes are idempotent so doing both is harmless.

7. The new node takes ownership of about one fortieth of the keyspace and has none of it, so every read in its range misses. At peak that is hundreds of thousands of misses per second arriving at the database at the moment of highest load, the same cold-range cliff Chapter 50 describes in smaller form. The fix is to add the node in a warming state: clients keep reading its ranges from the old owners, send writes and deletes to both old and new owners, and a warmer copies the ranges across at a controlled rate. Only when the copy completes does the controller mark the node active and clients start reading from it. Dual-writing deletes during the copy matters, because otherwise an invalidation made mid-copy reaches only the old owner and the warmer copies the stale value onto the new node.

## 123.19 Hands-on Exercise

**Part 1: build the client.** Implement a ring with virtual nodes over four local Memcached or Redis processes, with `multiGet` grouped by node. Confirm adding a fifth node moves about a fifth of keys.

**Part 2: kill a node with a long timeout.** Set a one second timeout and a 200-thread caller pool. Drive 5,000 requests per second, kill one node, and watch requests for healthy keys fail. Switch to 20 milliseconds with a per-node breaker and repeat.

**Part 3: add zone replication and a gutter.** Run two pools as "zones". Write to both, read from one, fall back to the other. Add a gutter pool. Kill a node and graph database queries per second before, during, and after.

**Part 4: create a stampede.** Give one key a 5 second TTL and 2,000 concurrent readers. Count database queries at expiry. Add single-flight, then leases (Memcached's meta `N` flag), and count again.

**Part 5: reproduce the stale price.** Add a deliberate 200 millisecond delay between a reader's database read and its cache set, and race it with a writer's update and delete. Confirm the stale value survives. Add leases and confirm the stale set is rejected.

**Part 6: melt a node with a hot key.** Send 80 percent of traffic to one key and watch that node's latency and every other key on it. Add hot key detection and a near cache with a 2 second TTL, and measure again.

**Part 7: CDC invalidation.** Run PostgreSQL with Debezium into Kafka and a consumer that deletes cache keys. Update rows directly with `psql`, bypassing the service, and confirm the cache is invalidated within seconds.

**Part 8: warm a new node.** Add a node with and without the warming phase during sustained load, and compare database load in the first minute.

## 123.20 Further Reading

- Nishtala et al., "Scaling Memcache at Facebook," NSDI 2013. The reference for leases, gutter pools, mcsqueal, regional pools and incast.
- Netflix Technology Blog posts on EVCache, including cross-region replication and cache warming.
- Twitter's engineering posts on Twemcache and the Pelikan cache framework.
- Uber Engineering, "How Uber Serves Over 40 Million Reads Per Second from Online Storage Using an Integrated Cache" (CacheFront).
- Memcached documentation on the meta protocol and warm restart.
- The Redis Cluster specification, for hash slots, `MOVED` and `ASK`, and failover.
- Einziger, Friedman and Manes, "TinyLFU: A Highly Efficient Cache Admission Policy," and the Caffeine project's design notes.
- Karger et al., "Consistent Hashing and Random Trees," and Mirrokni et al., "Consistent Hashing with Bounded Loads."
- Chapter 33 of this book for caching patterns and stampedes, Chapter 34 for invalidation, Chapter 35 for Redis, Chapter 36 for Memcached internals, Chapter 50 for consistent hashing and membership, Chapter 60 for circuit breakers, and Chapters 75 to 79 for the estimation methods used in Section 123.5.2.

---

**Next chapter: Chapter 124, Ticket Booking.** What happens when three million people try to buy fifty thousand seats at the same second: virtual waiting rooms, seat holds that expire, and why "never sell a seat twice" and "stay up under a thousandfold surge" pull the design in opposite directions.
