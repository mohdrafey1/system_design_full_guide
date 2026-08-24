# Chapter 50: Consistent Hashing

## 50.1 Problem Statement

The tracking platform's Memcached tier has ten nodes holding 400 gigabytes of rendered pages and shipment lookups, at a 96 percent hit ratio. Black Friday is approaching, so capacity is added: an eleventh node, at 14:00 on a Tuesday.

**The hit ratio drops from 96 percent to 9 percent in under a second.**

The client library used `hash(key) % node_count`. Going from 10 to 11 changes the target node for roughly 91 percent of keys. Every one of those keys is now looked up on a node that has never seen it.

**The database receives 91 percent of a load it has been shielded from for two years.** It saturates in four seconds. Connection pools exhaust, request threads block, and the platform is fully down 20 seconds after a routine capacity addition.

**Removing the node makes it worse,** because that remaps another 91 percent, and the cache is now cold everywhere.

**Recovery takes 40 minutes,** most of it spent slowly ramping traffic back while the cache refills, with the database at its limit throughout.

The post-mortem's first line is accurate and unhelpful: "adding cache capacity caused an outage." The real finding is one line of client configuration.

**Consistent hashing moves 1/11 of keys instead of 91 percent.** The hit ratio would have dipped from 96 to 87 percent, the database would have seen a brief bump, and nobody would have noticed.

## 50.2 Why This Problem Exists

**Modulo hashing binds every key's location to the total node count.** Change the count and you have changed the function, so nearly every key's answer changes with it.

**The fraction that stays put is tiny.** Going from N to N+1, a key keeps its node only when `hash % N == hash % (N+1)`, which is about 1/(N+1) of keys.

**Cache misses are not independent failures.** They all arrive at the same backing store simultaneously, so a remapping event is a load spike, not a gradual degradation.

**Scaling is the moment you least want an outage,** because you scale under load, and a remapping storm hits a system already near its limit.

**And node failure is the same event, unplanned.** A node dying reduces the count by one, so the same remapping happens without anyone choosing it.

## 50.3 Real World Analogy

A left-luggage office with numbered lockers, where the assignment rule is "take the number on your ticket, divide by the number of lockers, use the remainder".

**It works perfectly while the locker count is fixed.** Everyone computes the same answer, nobody needs a register, and finding your bag is arithmetic.

**Then the office adds one locker.** Every remainder changes. Almost everybody's bag is now supposed to be in a different locker from where it actually is, so effectively nothing can be found and every enquiry becomes a full search of the back room.

**The alternative: arrange the lockers in a circle** and give each locker a position on it. A bag's ticket number maps to a position on the same circle, and the bag goes in the first locker clockwise from that position.

**Adding a locker inserts one new position.** It takes over only the arc between itself and the previous locker. Every bag outside that arc is exactly where it was.

**Removing a locker hands its arc to the next one clockwise.** Again, only that locker's bags move.

**And if the lockers are unevenly spaced,** one covers a huge arc and gets most of the bags. The fix is to give each physical locker many positions scattered around the circle, so the arcs average out. That is virtual nodes, and it is the part that makes the scheme actually work.

## 50.4 Simple Explanation

**Consistent hashing maps both keys and nodes onto the same circular space, and a key belongs to the first node clockwise from it.**

```
Hash space: 0 to 2^32 - 1, wrapped into a ring.

                     0 / 2^32
                        |
              nodeD ----+---- nodeA
                   /         \
                  |           |
            key K x            |     K walks clockwise -> nodeA
                  |           |
                   \         /
              nodeC ----+---- nodeB
```

**Why adding a node moves so little:**

```
Add nodeE between nodeA and nodeB.

Before: keys in the arc (nodeA, nodeB] -> nodeB
After:  keys in (nodeA, nodeE] -> nodeE     <- ONLY THESE MOVE
        keys in (nodeE, nodeB] -> nodeB     <- unchanged
        every other arc                     <- unchanged

Expected fraction moved: 1/N.
```

**The comparison in one table, for a 10-node cluster:**

| Operation | Modulo hashing | Consistent hashing |
|---|---|---|
| Add the 11th node | **91 percent of keys move** | **9 percent move** |
| Remove a node | **90 percent move** | **10 percent move** |
| Hit ratio after | 9 percent | 87 percent |
| Backing store spike | Catastrophic | Absorbable |

**The problem the basic scheme has, and its fix:**

```
With N nodes placed at random on the ring, arc sizes vary a lot.
Standard deviation of load is roughly 1/sqrt(N), so with 10 nodes
one may own 3x the average.

Worse, when a node fails, its ENTIRE arc goes to one neighbour,
which then owns double the load and may fail too. Cascading.

FIX: give each physical node V virtual positions (V = 100 to 500).
  -> arcs average out; load imbalance drops to a few percent
  -> a failed node's load spreads across ALL remaining nodes,
     not onto one neighbour
```

**Virtual nodes are not a refinement, they are the thing that makes consistent hashing usable.** A production implementation without them is a load-imbalance and cascading-failure problem waiting to happen.

## 50.5 Technical Deep Dive

### 50.5.1 The ring, implemented

```java
public class ConsistentHashRing<T> {

    // The ring: hash position -> node. Sorted, so the clockwise
    // walk is a binary search rather than a scan.
    private final NavigableMap<Long, T> ring = new TreeMap<>();
    private final int virtualNodesPerNode;

    public ConsistentHashRing(int virtualNodesPerNode) {
        // 150 is a common default. Below ~100, imbalance becomes visible.
        this.virtualNodesPerNode = virtualNodesPerNode;
    }

    public void addNode(T node, String nodeId) {
        for (int i = 0; i < virtualNodesPerNode; i++) {
            // The virtual node's position must be stable and derived
            // ONLY from the node's identity, never from the current
            // membership, or positions would move when the cluster changes.
            ring.put(hash(nodeId + "#" + i), node);
        }
    }

    public void removeNode(String nodeId) {
        for (int i = 0; i < virtualNodesPerNode; i++) {
            ring.remove(hash(nodeId + "#" + i));
        }
    }

    public T getNode(String key) {
        if (ring.isEmpty()) return null;
        long h = hash(key);
        // "First node clockwise", with wraparound at the top of the ring.
        Map.Entry<Long, T> e = ring.ceilingEntry(h);
        return (e != null ? e : ring.firstEntry()).getValue();
    }

    // N distinct PHYSICAL nodes, for replication (Chapter 41).
    // Skipping duplicates matters: without it, several replicas can
    // land on the same machine and the redundancy is imaginary.
    public List<T> getNodes(String key, int count) {
        List<T> result = new ArrayList<>(count);
        if (ring.isEmpty()) return result;
        long h = hash(key);
        for (Map.Entry<Long, T> e : ring.tailMap(h, true).entrySet()) {
            if (!result.contains(e.getValue())) result.add(e.getValue());
            if (result.size() == count) return result;
        }
        for (Map.Entry<Long, T> e : ring.entrySet()) {       // wrap around
            if (!result.contains(e.getValue())) result.add(e.getValue());
            if (result.size() == count) break;
        }
        return result;
    }

    private long hash(String s) {
        return Hashing.murmur3_128().hashUnencodedChars(s).asLong();
    }
}
```

Lookup is `O(log(N x V))` from the `TreeMap`. With 10 nodes and 150 virtual nodes each, that is a binary search over 1,500 entries: about 11 comparisons, well under a microsecond.

**Three details in that code carry the correctness:**

**Virtual node positions derive only from the node's identity.** If they depended on the current cluster membership, adding a node would move existing positions and defeat the entire purpose.

**`getNodes` skips duplicate physical nodes.** Without that check, three "replicas" can be three virtual nodes of one machine, and the replication factor is a fiction.

**The hash must be well distributed.** `String.hashCode()` clusters badly and produces uneven arcs regardless of virtual node count.

### 50.5.2 Choosing the virtual node count

The parameter that determines load balance.

```
Load imbalance falls roughly as 1/sqrt(V):

  V = 1     -> standard deviation ~100 percent of the mean. Unusable.
  V = 10    -> ~30 percent
  V = 100   -> ~10 percent
  V = 150   -> ~8 percent      <- common default
  V = 500   -> ~4.5 percent
  V = 1000  -> ~3 percent

Cost: memory and lookup time, both O(N x V).
  1,000 nodes x 500 virtual = 500,000 ring entries
  ~20 MB, and a binary search of 19 steps. Still trivial.
```

**Rules of thumb by cluster size:**

| Nodes | Virtual per node | Why |
|---|---|---|
| 3 to 10 | 200 to 500 | Small N needs more virtual nodes to smooth |
| 10 to 100 | 150 to 250 | The standard range |
| 100 to 1,000 | 100 to 150 | N itself provides smoothing |
| 1,000+ | 50 to 100 | Ring size becomes the constraint |

**Virtual nodes also give you weighting for free.** A machine with twice the memory gets twice the virtual nodes and therefore roughly twice the keys, which is how heterogeneous clusters are handled without special cases.

```java
// A node with 128 GB gets twice the ring positions of a 64 GB node,
// so it takes roughly twice the keyspace. No other mechanism needed.
int virtualNodes = BASE_VIRTUAL_NODES * (node.memoryGb() / 64);
```

### 50.5.3 The alternatives, and when they win

Consistent hashing is not the only answer, and two alternatives are better for specific cases.

**Rendezvous hashing (highest random weight).** For each key, compute `hash(key, node)` for every node and pick the highest.

```java
// No ring, no virtual nodes, no imbalance. O(N) per lookup.
public T getNode(String key, List<T> nodes) {
    return nodes.stream()
        .max(comparingLong(n -> hash(key + "#" + n.id())))
        .orElseThrow();
}
```

| | Consistent hashing | Rendezvous hashing |
|---|---|---|
| Lookup cost | **O(log(N x V))** | O(N) |
| Memory | O(N x V) ring | **None** |
| Load balance | Needs virtual nodes | **Perfect, inherently** |
| Keys moved on change | 1/N | **1/N, optimal** |
| Weighting | Virtual node count | Weighted hash formula |
| Ordered replica list | Walk the ring | **Sort by weight, free** |

**Rendezvous is simpler and better for small N,** which is under a few hundred nodes, and it gives a naturally ordered fallback list. Consistent hashing wins when N is large enough that O(N) per lookup matters.

**Jump consistent hash.** Google's algorithm: no memory, perfect balance, `O(log N)`, in about ten lines.

```java
// Maps a key to a bucket in [0, numBuckets). Optimal distribution,
// minimal movement, no data structure at all.
public static int jumpHash(long key, int numBuckets) {
    long b = -1, j = 0;
    while (j < numBuckets) {
        b = j;
        key = key * 2862933555777941757L + 1;
        j = (long) ((b + 1) * (Double.longBitsToDouble(
            ((key >>> 33) + 1L) << 30) ));
    }
    return (int) b;
}
```

**Its limitation is decisive:** buckets must be numbered `0..n-1`, and you can only add or remove at the end. It cannot handle an arbitrary node failing in the middle. Perfect for sharding into a numbered set of shards; useless for a cache tier where any node can die.

| Use | Choose |
|---|---|
| Cache tier, arbitrary nodes fail | **Consistent hashing** |
| Under a few hundred nodes, want simplicity | **Rendezvous** |
| Numbered shards, only grow or shrink at the end | **Jump hash** |
| Very large N, need ordered replica lists | **Consistent hashing** |

### 50.5.4 Bounded loads, and the hot key problem

Consistent hashing balances **keys**, not **traffic**. If one key is 30 percent of requests, its node is overloaded regardless of ring geometry.

**Consistent hashing with bounded loads** caps any node at `(1 + epsilon)` times the average, spilling to the next node clockwise when full:

```
Standard:  key -> first node clockwise. That node may be at 300 percent.

Bounded:   key -> first node clockwise WITH SPARE CAPACITY.
           Cap = (1 + epsilon) x average, typically epsilon = 0.25.

  -> no node exceeds 125 percent of average
  -> slightly more keys move on change
  -> lookups need current load information
```

Vimeo published this for their video delivery tier, and it is the right tool when key popularity is heavily skewed.

**For a genuinely hot key, the answer is replication rather than placement:**

```
Hot key K is 30 percent of traffic.

Place it on the first R nodes clockwise instead of the first 1,
and have readers pick one at random.

  -> load spread across R nodes
  -> writes must go to all R
  -> this is what CDNs do for viral content
```

### 50.5.5 Membership: the part that is actually hard

The ring is straightforward. **Every client agreeing on the ring is not.**

```
Instance A believes: [n1, n2, n3, n4]
Instance B believes: [n1, n2, n3]        (has not seen n4 yet)

For keys in n4's arc:
  A writes to n4
  B reads from n3
  -> B misses, reloads from the source, writes to n3
  -> the key now exists on two nodes with two values

For a cache this is a hit-ratio and staleness problem.
For a data store it is data loss.
```

Three approaches:

| Approach | Mechanism | Trade |
|---|---|---|
| **Configuration + deploy** | The node list is config; changes are deployed | Slow, and simple, and auditable |
| **Service discovery** | Clients watch etcd, Consul, or ZooKeeper | Fast, with a window of disagreement |
| **Gossip** | Nodes exchange membership peer to peer | No central dependency; slower convergence |

**Removing a node safely is the ordering that matters:**

```
WRONG:  kill the node, then update membership
        -> clients hit a dead node until they learn, and time out

RIGHT:  1. mark the node draining; clients stop sending NEW keys
        2. wait for the membership change to propagate everywhere
        3. verify no client still routes to it
        4. then remove it
```

**And adding a node has its own transient**, which is Section 50.1's problem in miniature: the new node owns an arc and its cache is empty, so 1/N of keys miss until it warms. That is absorbable; 91 percent is not.

### 50.5.6 Where it is already running

**Memcached clients** (ketama). Section 50.1's fix is one configuration line, and it is the origin of the widely used ketama implementation.

**Cassandra and DynamoDB** place data on a token ring with virtual nodes; Cassandra's `num_tokens` is exactly Section 50.5.2's parameter.

**Load balancers** use it for session affinity without shared state: `ring hash` and `maglev` in Envoy, `hash` with consistent in HAProxy. A backend leaving does not reshuffle every user's affinity.

**CDN request routing.** Which edge server holds which object, so adding capacity does not invalidate the whole cache tier.

**Sharded application state,** where each instance owns a slice of work partitioned by a key.

**And Chapter 42's virtual shards are the same idea in a different presentation:** hashing into a large fixed number of buckets and mapping buckets to machines gives you the same "adding a machine moves a bounded fraction" property, with explicit control over which buckets move.

## 50.6 Architecture Diagram

```mermaid
graph TB
    K[Key: shipment:9f31] --> H[hash -> position on the ring]
    H --> R{Walk clockwise to the<br/>first virtual node}

    R --> V1[vnode n2#47 -> node2]

    subgraph "the ring: 10 nodes x 150 vnodes = 1,500 positions"
        P1[...n1#3...n3#88...n2#47...n4#12...]
    end

    V1 --> N2[(node2)]

    ADD[Add node11:<br/>150 new positions inserted.<br/>Each takes ONLY the arc back<br/>to the previous position.<br/>-> 1/11 of keys move] -.-> P1
    FAIL[node4 dies:<br/>its 150 arcs go to 150 DIFFERENT<br/>successors, so the load spreads<br/>across ALL nodes, not onto one] -.-> P1
```

```
   MODULO HASHING                    CONSISTENT HASHING

   node = hash(key) % 10             ring of 1,500 vnode positions
                                     key -> first position clockwise
   add an 11th node:
   node = hash(key) % 11             add an 11th node:
                                     insert its 150 positions
   91 PERCENT OF KEYS MOVE
   hit ratio 96 -> 9 percent         each new position takes only the
   database takes 91 percent of      arc back to the previous one
   a load it never sees
   -> OUTAGE                         9 PERCENT of keys move
                                     hit ratio 96 -> 87 percent
                                     -> a bump nobody notices

   VIRTUAL NODES matter twice:
     1. arcs average out    -> load imbalance ~8 percent, not ~100
     2. a dead node's 150 arcs go to 150 different successors
        -> no neighbour doubles -> no cascade
```

## 50.7 Request Flow

```mermaid
sequenceDiagram
    participant A as App
    participant R as Ring (in-process)
    participant N2 as Cache node 2
    participant N7 as Cache node 7
    participant DB as Database

    Note over A,DB: Steady state
    A->>R: getNode("shipment:9f31")
    R->>R: hash -> 0x8A3F; ceilingEntry -> vnode "node2#47"
    R-->>A: node2
    A->>N2: GET shipment:9f31
    N2-->>A: hit

    Note over A,DB: An 11th node is added
    A->>R: ring updated: +150 positions for node11
    A->>R: getNode("shipment:9f31")
    R-->>A: node2 (unchanged: this key's arc did not move)

    A->>R: getNode("shipment:44b1")
    R-->>A: node11 (this key's arc DID move)
    A->>N7: (would have been node7)
    A->>DB: miss on node11 -> load from source
    DB-->>A: row
    Note over A,DB: ~9 percent of keys do this, once.<br/>Under modulo hashing it would be 91 percent,<br/>all at the same instant.
```

1. **The lookup is a binary search in memory,** with no network call to decide placement.
2. **Most keys are unaffected by a membership change,** which is the entire property.
3. **The keys that do move miss once and repopulate,** producing a bounded load bump.
4. **The backing store sees 1/N of traffic extra,** not 91 percent, and absorbs it.

## 50.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Hash function | Places keys and nodes on the ring | Poor distribution, so uneven arcs | Murmur3 or xxHash, never `String.hashCode()` |
| Ring structure | Maps position to node | Linear scan instead of a sorted map | `TreeMap` or a sorted array with binary search |
| Virtual nodes | Smooth load; spread failure | Too few, so imbalance and cascading | 100 to 500 per node |
| Virtual node naming | Determines positions | Depends on membership, so positions move | Derive only from the node's own identity |
| Replica selection | N distinct physical nodes | Duplicates counted, so redundancy is imaginary | Skip repeated physical nodes |
| Membership view | Which nodes exist | Clients disagree, so keys land in two places | Service discovery, with a bounded window |
| Removal procedure | Taking a node out | Killed before propagation, so clients time out | Drain, propagate, verify, then remove |
| Weighting | Heterogeneous hardware | Equal shares to unequal machines | Virtual node count proportional to capacity |
| Load bounding | Caps per-node traffic | Hot keys overload one node | Bounded loads, or replicate hot keys |
| Warm-up | New node's cache is empty | Full traffic to a cold node | Accept the 1/N dip, or pre-warm |

## 50.9 Production Example

**Amazon's Dynamo paper** introduced consistent hashing with virtual nodes to a wide audience, and it is worth reading for the explicit reasoning about why plain consistent hashing was insufficient: non-uniform load distribution and, more importantly, that a failed node's entire range fell onto a single successor. Virtual nodes solved both, and every subsequent system copied the approach.

**Cassandra's `num_tokens`** is that parameter, and its default moved from 256 to 16 in version 4.0 for an instructive reason: more virtual nodes means better balance and also means each node shares data ranges with more peers, which increases the probability that any given set of simultaneous failures loses a full replica set. **Availability considerations can push virtual node counts down**, which is a trade the original framing does not capture.

**Ketama**, from Last.fm, is the Memcached client implementation that Section 50.1's team needed, and it is the reason "consistent hashing" and "ketama" are used almost interchangeably in caching contexts.

**Envoy and other modern proxies** expose ring hash and maglev as load balancing policies, so session affinity survives backend changes without any shared session store.

**Discord shards by guild** across a consistent hash ring so that adding capacity does not relocate most guilds, which is Section 50.5.6's application-state case.

**And Google's Maglev paper** describes a variant tuned specifically for load balancers, prioritising lookup speed and near-perfect balance over minimal disruption, because a load balancer's requirements differ from a cache's.

## 50.10 Advantages

- **Membership changes move 1/N of keys** instead of nearly all of them.
- **Adding capacity becomes safe,** which is the difference between scaling routinely and Section 50.1.
- **Node failure is the same bounded event,** unplanned.
- **Placement requires no coordination.** Every client computes the same answer from the same membership.
- **Lookups are fast and local,** a binary search in memory.
- **Heterogeneous hardware is handled by virtual node counts,** with no special cases.
- **Replica sets fall out naturally** by continuing clockwise.
- **It is universal,** appearing in caches, databases, proxies, CDNs, and sharded services.

## 50.11 Limitations

- **It balances keys, not traffic.** A hot key overloads its node regardless.
- **Virtual nodes are mandatory,** and the basic scheme without them is unusable.
- **Membership agreement is the hard part,** and disagreement puts one key in two places.
- **A new node is cold,** so its arc misses until it warms.
- **Range queries are destroyed,** since hashing scatters adjacent keys.
- **More virtual nodes can reduce availability** by widening data sharing across peers.
- **Rebalancing still moves data** in stateful systems, even if only 1/N of it.
- **It is more complex than modulo,** which is why modulo keeps getting written.

## 50.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Consistent over modulo | 1/N moved instead of ~all | More complex; a ring to maintain | Section 50.1's outage on every scaling event |
| More virtual nodes | Better balance; failure spreads | Memory, lookup time, wider data sharing | Imbalance and cascading failure |
| Rendezvous instead | No ring; perfect balance; simpler | O(N) per lookup | A structure to maintain, plus imbalance to manage |
| Jump hash instead | No memory; optimal; ten lines | Only end-of-range changes | Handling of arbitrary node failure |
| Bounded loads | No node exceeds a cap | More keys move; needs load data | Hot arcs overloading nodes |
| Replicating hot keys | Traffic spread for the hottest items | Writes to R nodes; staleness | One node saturated by one key |
| Service discovery | Fast membership propagation | A dependency, and a disagreement window | Deploys to change membership |
| Weighted virtual nodes | Heterogeneous clusters handled | Rebalancing when weights change | Equal load onto unequal machines |

The trade at the centre: **you accept a more complex placement function in exchange for making membership changes routine rather than catastrophic.** Given that membership changes happen every time a node fails, whether you planned it or not, this is not really optional.

## 50.13 Common Mistakes

- **Using `hash(key) % N`.** Section 50.1, and it is still the most common cache client default in hand-written code.
- **No virtual nodes,** producing large imbalance and cascading failure on node loss.
- **Too few virtual nodes,** under about 100, where imbalance is still visible.
- **Deriving virtual node positions from cluster membership,** so positions move on every change.
- **Counting duplicate physical nodes as replicas,** making redundancy imaginary.
- **`String.hashCode()` or another weak hash,** clustering positions.
- **Different membership views across clients,** putting one key on two nodes.
- **Removing a node before propagating the change,** so clients time out against a dead host.
- **Assuming it solves hot keys.** It balances keys, not traffic.
- **Expecting range queries to work.** Hashing destroys locality by design.
- **Not warming a new node,** then being surprised by its 1/N miss rate.
- **Reaching for it at three nodes,** where rendezvous hashing is simpler and better.

## 50.14 Interview Questions

1. Why does adding one node to a ten-node modulo-hashed cache cause an outage?
2. Explain the ring. Why does adding a node move only 1/N of keys?
3. What are virtual nodes and what two distinct problems do they solve?
4. How many virtual nodes would you use, and what does increasing them cost?
5. Compare consistent hashing with rendezvous hashing. When is each better?
6. What is jump consistent hash and why can it not replace the ring in a cache tier?
7. Does consistent hashing solve hot keys? Explain.
8. What happens when two clients disagree about membership?
9. How would you safely remove a node from a live ring?
10. How do you handle machines with different capacities?
11. Why might more virtual nodes reduce availability?

## 50.15 Production Best Practices

- **Never use modulo hashing for anything distributed.** This is the single highest-value rule here.
- **Always use virtual nodes,** 150 as a starting default, 200 to 500 for small clusters.
- **Derive virtual node positions from node identity alone,** never from membership.
- **Use a well-distributed non-cryptographic hash.** Murmur3 or xxHash.
- **Ensure every client has the same membership view,** via service discovery with bounded propagation.
- **Drain before removing:** stop new keys, propagate, verify, then remove.
- **Skip duplicate physical nodes** when building replica sets.
- **Weight virtual node counts by capacity** on heterogeneous hardware.
- **Monitor per-node key count and request rate separately.** Balanced keys does not mean balanced traffic.
- **Handle hot keys by replication,** or use bounded loads.
- **Consider rendezvous hashing below a few hundred nodes.** Often simpler and better balanced.
- **Test a membership change under load** and measure the actual hit ratio dip.

## 50.16 Summary

Consistent hashing exists to answer one question: how do you decide which node holds a key, such that changing the set of nodes does not change the answer for most keys?

Modulo hashing fails at this completely. Binding placement to the node count means changing the count changes nearly every answer, and Section 50.1 is what that looks like in production: a routine capacity addition remapping 91 percent of keys, a cache hit ratio collapsing from 96 to 9 percent in under a second, and a database that had been shielded for two years taking full uncached load simultaneously. The outage was not caused by adding a node; it was caused by one line of client configuration written years earlier.

The ring fixes it by giving nodes positions in the same hash space as keys, with each key belonging to the first node clockwise. Inserting a node inserts a position, and that position takes over only the arc back to its predecessor. Everything outside that arc is untouched, so the expected fraction of keys that move is 1/N.

**Virtual nodes are not an optimisation of this scheme, they are what makes it work.** With one position per node, arc sizes vary enough that a ten-node cluster can have a node owning three times the average, and far worse, when a node dies its entire arc lands on a single neighbour which then owns double the load and may fail in turn. Giving each machine a hundred or more scattered positions reduces imbalance to a few percent and, critically, spreads a failed node's load across every remaining node rather than onto one. Dynamo's authors called this out explicitly, and every system since has followed.

Two things the ring does not do are worth stating plainly. **It balances keys, not traffic**, so a single key taking thirty percent of requests overloads its node no matter how even the arcs are, and the answers there are bounded loads or replicating the hot key. And **it does not solve membership agreement**, which is the genuinely hard part: two clients with different views of the cluster will route the same key to different nodes, which for a cache costs hit ratio and staleness and for a data store costs correctness.

Finally, it is worth knowing the alternatives, because consistent hashing is not always the best fit. **Rendezvous hashing** is simpler, needs no ring or virtual nodes, balances perfectly by construction, and gives you an ordered replica list for free, at the cost of an O(N) lookup that is irrelevant below a few hundred nodes. **Jump consistent hash** is ten lines with no memory and optimal distribution, but only supports adding and removing at the end of a numbered range, which rules it out wherever an arbitrary node can die. The ring wins when N is large and any node can disappear, which describes most cache and storage tiers, which is why it is the one you meet everywhere.

## 50.17 Quick Revision Notes

- **Modulo hashing remaps ~all keys** when N changes. **Never use it distributed.**
- **The ring:** keys and nodes on one hash space; key belongs to the first node clockwise.
- **Adding or removing a node moves 1/N of keys.**
- **Virtual nodes are mandatory,** 100 to 500 per node. They (1) smooth arcs and (2) spread a failed node's load across all peers, preventing cascades.
- **Imbalance falls as 1/sqrt(V).** V=150 gives ~8 percent.
- **Virtual node positions must derive from node identity only,** never from membership.
- **Skip duplicate physical nodes** when building replica sets.
- **Lookup is O(log(N x V))**, a binary search on a `TreeMap`.
- **Weighting comes free** from virtual node counts.
- **Balances keys, not traffic.** Hot keys need replication or bounded loads.
- **Membership agreement is the hard part.** Disagreement puts one key on two nodes.
- **Drain before removing:** stop new keys, propagate, verify, remove.
- **Alternatives:** rendezvous (simpler, perfect balance, O(N), best under ~hundreds of nodes); jump hash (no memory, optimal, but end-of-range changes only).

## 50.18 Mini Quiz

1. Why does going from 10 to 11 nodes remap about 91 percent of keys under modulo hashing?
2. What two distinct problems do virtual nodes solve?
3. Why must virtual node positions be derived from node identity rather than cluster membership?
4. Does consistent hashing fix a hot key? What does?
5. What goes wrong when two clients disagree about which nodes exist?
6. When is rendezvous hashing the better choice?
7. Why might increasing the virtual node count reduce availability?

**Answers**

1. Because the placement function is the remainder of the hash divided by the node count, so changing the divisor changes the result for almost every input. A key stays on the same node only when its hash gives the same remainder under both divisors, and for 10 and 11 that coincidence occurs for roughly one key in eleven, leaving about ninety-one percent to move. The severity comes from all those keys moving at the same instant, so the cache misses arrive simultaneously and the backing store receives the full uncached load in one burst rather than gradually. This is why the failure is an immediate outage rather than a slow degradation.

2. First, load distribution. With a single position per node, the arcs between positions vary considerably in size, so some nodes own far more of the keyspace than others, and with ten nodes a three-fold imbalance is entirely possible. Many scattered positions per node average the arcs out, reducing imbalance to a few percent. Second, and more importantly, failure spreading. With one position per node, a failed node's entire arc transfers to a single successor, which suddenly owns twice the load and may fail under it, cascading around the ring. With a hundred and fifty positions, the failed node's hundred and fifty arcs transfer to a hundred and fifty different successors, so every surviving node absorbs a small fraction and no one node is overwhelmed.

3. Because if a position depended on the current cluster membership, for example by including the node count or an index within the current node list, then every membership change would recompute the positions of existing nodes and move them around the ring. That would relocate arcs belonging to nodes that had not changed at all, causing large numbers of keys to move and destroying the one property the scheme exists to provide. Deriving each position from a stable identifier such as the node's hostname or unique identifier plus a replica index means a node's positions are fixed for its lifetime, so adding or removing a different node inserts or removes positions without disturbing anyone else's.

4. No. The ring distributes keys evenly across nodes, but it says nothing about how often each key is requested, so a single key receiving thirty percent of all traffic sends thirty percent of all traffic to whichever node owns it regardless of how well balanced the arcs are. The fixes operate at a different level. Replicating the hot key across several consecutive nodes on the ring and having readers choose among them spreads the traffic, at the cost of writing to all of them and accepting some staleness, which is what content delivery networks do for viral objects. Alternatively, consistent hashing with bounded loads caps each node at a multiple of the average and spills excess keys to the next node with capacity, which handles moderate skew automatically.

5. The same key is routed to different nodes by different clients. In a cache this means the key is written on one node and looked up on another, so the second client misses, reloads from the source, and writes its own copy, leaving the key present on two nodes with two independent lifetimes and potentially two different values. The hit ratio suffers and staleness becomes possible in ways the invalidation design did not anticipate. In a data store the consequence is more serious, because a write accepted by one node is invisible to a reader routed elsewhere, which is data loss from the application's perspective. This is why membership propagation, and specifically bounding how long clients can disagree, is the genuinely difficult part of operating a ring.

6. When the number of nodes is small enough that an O(N) lookup is negligible, which in practice means up to several hundred. It computes a hash of the key combined with each node's identifier and selects the highest, so it needs no ring, no virtual nodes, and no tuning, and it achieves perfect load distribution inherently rather than approximately. It also moves the optimal fraction of keys on a membership change, and sorting the nodes by their computed weights yields an ordered fallback list for free, which is convenient for replica placement. The only reason to prefer the ring is that its lookup cost grows logarithmically rather than linearly, which starts to matter when the node count reaches thousands and lookups are on a hot path.

7. Because each virtual node position places a portion of a node's data adjacent to a different peer on the ring, so increasing the count means each node shares data ranges with a larger number of other nodes. With replication, a replica set is formed from consecutive distinct nodes around the ring, so a node with many positions participates in many more distinct replica sets. If several nodes fail simultaneously, the probability that some replica set has lost all of its members rises with the number of overlapping sets, so higher virtual node counts increase the chance that any given multi-node failure causes actual unavailability of some data. Cassandra reduced its default token count from 256 to 16 in version 4.0 for exactly this reason, trading slightly worse balance for meaningfully better availability under correlated failures.

## 50.19 Hands-on Exercise

**Part 1: reproduce the outage.** Assign a million keys across ten nodes with `hash % 10`, then with `hash % 11`, and count how many changed node. Repeat with a ring and compare.

**Part 2: measure imbalance.** With one virtual node per physical node, distribute a million keys across ten nodes and record the per-node counts. Repeat at 10, 100, 150, and 500 virtual nodes, plotting the standard deviation against V.

**Part 3: kill a node.** With one virtual node each, remove a node and record where its keys went. Confirm they all land on one neighbour. Repeat at 150 virtual nodes and confirm they spread.

**Part 4: verify the 1/N property.** For clusters of 5, 10, 50, and 200 nodes, add one node and measure the fraction of keys that move. Compare with 1/(N+1).

**Part 5: compare the algorithms.** Implement rendezvous hashing and jump hash. Compare lookup latency, distribution quality, and keys moved on change, across cluster sizes from 3 to 1,000.

**Part 6: break replica selection.** Build replica sets without skipping duplicate physical nodes and count how often the three "replicas" include the same machine twice. Add the check and confirm it goes to zero.

**Part 7: disagree about membership.** Run two clients with different node lists and write and read the same keys. Count how many end up on two nodes with different values.

**Part 8: measure a real cache.** Configure a Memcached client with modulo hashing, add a node under load, and record the hit ratio. Switch to ketama and repeat. Record both numbers.

## 50.20 Further Reading

- *Consistent Hashing and Random Trees*, Karger et al., STOC 1997. The original paper.
- *Dynamo: Amazon's Highly Available Key-value Store*, DeCandia et al., SOSP 2007, for virtual nodes and the reasoning behind them.
- *A Fast, Minimal Memory, Consistent Hash Algorithm*, Lamping and Veach, 2014, the jump hash paper. Two pages.
- *Maglev: A Fast and Reliable Software Network Load Balancer*, Eisenbud et al., NSDI 2016.
- *Consistent Hashing with Bounded Loads*, Mirrokni et al., 2016, and Vimeo's write-up of using it.
- Ketama's original documentation, for the Memcached implementation.
- Chapter 36 of this book for Memcached's client-side sharding, Chapter 42 for virtual shards, Chapter 46 for the token ring in leaderless databases, and Chapter 30 for load balancer affinity.

---

**Next chapter: Chapter 51, Distributed Locks.** From placement to coordination: why a lock that works perfectly on one machine becomes unsafe across several, what a lease actually guarantees, and why the most widely copied distributed locking recipe is also the most argued about.
