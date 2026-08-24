# Chapter 49: Bloom Filters

## 49.1 Problem Statement

The tracking platform lets customers check whether a tracking code exists before they submit it, so the UI can say "we do not recognise that code" instantly instead of after a lookup.

There are 4.2 billion tracking codes. The check runs 90,000 times per second, and 78 percent of the codes checked do not exist, because people mistype them or paste codes from other carriers.

**Checking the database costs a disk read per miss.** Seventy thousand disk reads per second for questions whose answer is "no". The index on `tracking_code` is 190 gigabytes and does not fit in memory (Chapter 39), so each miss is a real read.

**Caching does not help,** because Chapter 33's negative caching only works for codes that get checked repeatedly, and mistyped codes are unique almost every time. The hit ratio on the negative cache is 3 percent.

**Holding the set in memory is not viable.** Four point two billion codes at 12 bytes each is 50 gigabytes before any data structure overhead, and a `HashSet` of that size in the JVM is closer to 200 gigabytes.

**A trie or compressed structure gets it to maybe 18 gigabytes,** which is a large machine dedicated to answering a yes/no question.

The team wants something that answers "does this code exist" for 4.2 billion items, in RAM, on every application instance, in microseconds.

**A Bloom filter does it in 5 gigabytes with a 1 percent error rate, and the error is only ever in one direction.**

## 49.2 Why This Problem Exists

**Exact membership requires storing the members.** Any structure that can answer "is X in this set" with certainty must, in the general case, retain enough information to distinguish X from everything else, and that has an information-theoretic floor proportional to the set size.

**Most membership questions are answered "no",** and the cost of establishing "no" is the same as establishing "yes" in an exact structure, which is wasteful when the answer is nearly always the same.

**A wrong answer is not always equally bad.** Saying "it might be here" when it is not costs you one unnecessary lookup. Saying "it is not here" when it is costs you correctness. Those are wildly different, and an exact structure charges you for protection against both.

**And the cost of "might be here" is bounded and cheap,** because there is a real store behind the filter that will give the correct answer. The filter is not the source of truth, it is a way to avoid consulting the source of truth most of the time.

## 49.3 Real World Analogy

A doorman with a bad memory and a rule.

You want to know whether a particular person is in the building, and there are four million people. The doorman cannot remember four million names.

**Instead they keep a small board with a thousand lamps.** When someone enters, the doorman applies three fixed rules to the person's name, each producing a lamp number, and lights those three lamps.

**To check whether someone is inside,** apply the same three rules and look at those three lamps.

**If any of the three is dark, that person is definitely not inside.** Certain, because entering would have lit all three.

**If all three are lit, they are probably inside.** Or three other people between them happened to light exactly those three lamps. That is a false positive, and the doorman then checks the register properly.

**Note what cannot happen: the doorman never says "not inside" about someone who is.** Errors run in one direction only, which is what makes the arrangement usable.

**And people cannot leave.** Turning off a lamp might unlight it for someone else who needed it. That is why a Bloom filter supports adding and not removing.

## 49.4 Simple Explanation

**A Bloom filter is a bit array plus several hash functions, which answers "definitely not present" or "possibly present" using a few bits per item.**

```
A bit array of m bits, all zero. k hash functions.

ADD "TRK9F31":
  h1("TRK9F31") = 17    -> set bit 17
  h2("TRK9F31") = 943   -> set bit 943
  h3("TRK9F31") = 2011  -> set bit 2011

CHECK "TRK9F31":
  bits 17, 943, 2011 -> all 1 -> POSSIBLY PRESENT

CHECK "TRK0000":
  h1 = 88 -> bit 88 is 0 -> DEFINITELY NOT PRESENT. Stop.
```

**The asymmetry is the entire value:**

| Answer | Meaning | Certain? |
|---|---|---|
| **Definitely not present** | The item was never added | **Yes, always** |
| **Possibly present** | It was added, or other items collided | No. Verify against the real store |

**False positives happen. False negatives cannot.** So a Bloom filter is only useful in front of something that can give the true answer, and its job is to avoid asking most of the time.

**The size, which is the surprising part:**

```
For n items at false positive rate p:

  m = -n x ln(p) / (ln 2)^2        bits
  k = (m / n) x ln 2               hash functions

n = 4.2 billion, p = 1 percent:
  m = 40.3 billion bits = 5.0 GB
  k = 7 hash functions

That is 9.6 BITS PER ITEM, for items averaging 12 bytes.
About 40 times smaller than storing them.

And critically: the size depends on the COUNT and the error rate,
NOT on the size of the items. Billion-character strings cost the
same 9.6 bits each.
```

**The cost is fixed per item regardless of item size**, which is why this works for URLs, file paths, and long keys where exact structures scale with content length.

## 49.5 Technical Deep Dive

### 49.5.1 The false positive rate, derived

Understanding where the formula comes from tells you which parameter to change when the rate is wrong.

```
m bits, k hash functions, n items inserted.

Probability one specific bit is NOT set by one hash of one item:
                                        1 - 1/m
After k hashes of n items:              (1 - 1/m)^(kn)
Which for large m approximates to:      e^(-kn/m)

So the probability a bit IS set:        1 - e^(-kn/m)

A false positive needs ALL k bits set:  (1 - e^(-kn/m))^k
```

Three things follow directly, and they are the practical levers:

**More bits reduces the error rate exponentially.** Doubling `m` roughly squares `p`.

**More hash functions helps, then hurts.** Each additional hash adds a bit that must match, which reduces false positives, and also sets more bits, filling the array faster. The optimum is `k = (m/n) ln 2`, which sets about half the bits.

**Inserting more items than planned degrades gracefully but permanently.** There is no error, no resize, just a rising false positive rate.

```
Filter sized for 1,000,000 items at 1 percent:

  1,000,000 items ->  1.0 percent  as designed
  2,000,000 items ->  9.4 percent
  4,000,000 items -> 37.0 percent
 10,000,000 items -> 84.0 percent  ->  useless, and silent

THIS is the failure mode. Nothing errors. The filter just
stops filtering, and the store behind it takes full load.
```

**Monitor the fill ratio, not just the item count.** When more than about 70 percent of bits are set, the filter is past its design point.

### 49.5.2 Choosing the parameters

```
Given: n (expected items) and p (acceptable false positive rate)

bits per item = -ln(p) / (ln 2)^2 = -1.44 x log2(p)

  p = 10 percent   ->  4.8 bits per item
  p = 1 percent    ->  9.6 bits per item
  p = 0.1 percent  -> 14.4 bits per item
  p = 0.01 percent -> 19.2 bits per item

Each 10x reduction in error costs 4.8 more bits per item.
Cheap. Which is why over-provisioning is usually correct.
```

**Choosing `p` is an economic calculation, not a preference:**

```
cost of a false positive = one unnecessary lookup against the store
frequency                = p x (rate of negative queries)

Section 49.1:
  90,000 queries/s, 78 percent negative = 70,200 negative/s

  p = 10 percent  -> 7,020 wasted lookups/s. Too many.
  p = 1 percent   ->   702 wasted lookups/s. Fine. 5.0 GB
  p = 0.1 percent ->    70 wasted lookups/s. 7.6 GB

1 percent is right: it removes 99 percent of a load that was
70,000 disk reads per second, for 5 GB of RAM.
```

**The general rule: pick the largest `p` whose false positive load the backing store can absorb comfortably.** Chasing a lower rate costs memory for diminishing returns.

### 49.5.3 Hashing, and why you do not need k hash functions

Computing seven independent hashes per lookup would be slow. **Kirsch-Mitzenmacher optimisation** shows two are enough:

```
g_i(x) = h1(x) + i x h2(x)      for i = 0 .. k-1

Two hashes generate k indices with no meaningful increase
in the false positive rate. Every real implementation does this.
```

```java
// A Bloom filter in the shape every production implementation uses.
public final class BloomFilter {

    private final long[] bits;
    private final int numBits;
    private final int numHashes;

    public BloomFilter(long expectedItems, double falsePositiveRate) {
        // Derived from the formulas in 49.5.2, not chosen by feel.
        this.numBits = (int) Math.ceil(
            -expectedItems * Math.log(falsePositiveRate) / (Math.log(2) * Math.log(2)));
        this.numHashes = Math.max(1, (int) Math.round(
            (double) numBits / expectedItems * Math.log(2)));
        this.bits = new long[(numBits + 63) / 64];
    }

    public void add(byte[] item) {
        long h = Hashing.murmur3_128().hashBytes(item).asLong();
        int h1 = (int) h, h2 = (int) (h >>> 32);
        for (int i = 0; i < numHashes; i++) {
            int idx = Math.floorMod(h1 + i * h2, numBits);   // Kirsch-Mitzenmacher
            bits[idx >>> 6] |= 1L << (idx & 63);
        }
    }

    // The contract: false means DEFINITELY absent. true means MAYBE.
    public boolean mightContain(byte[] item) {
        long h = Hashing.murmur3_128().hashBytes(item).asLong();
        int h1 = (int) h, h2 = (int) (h >>> 32);
        for (int i = 0; i < numHashes; i++) {
            int idx = Math.floorMod(h1 + i * h2, numBits);
            if ((bits[idx >>> 6] & (1L << (idx & 63))) == 0) {
                return false;      // one dark bit is proof of absence
            }
        }
        return true;
    }
}
```

**Use a non-cryptographic hash.** MurmurHash3 or xxHash. SHA-256 is 50 times slower and buys nothing here, since there is no adversary being defended against by hash strength alone. (Section 49.5.6 covers the case where there is.)

**Use Guava's implementation rather than the above** in production. The code exists to show the mechanism.

```java
BloomFilter<CharSequence> filter = BloomFilter.create(
    Funnels.stringFunnel(StandardCharsets.UTF_8),
    4_200_000_000L,     // expected insertions
    0.01);              // acceptable false positive rate
```

### 49.5.4 The variants, and which problem each solves

**Counting Bloom filter: supports deletion.** Replace each bit with a small counter, typically 4 bits. Add increments, remove decrements.

```
Cost: 4x the memory.
Risk: counter overflow, after which deletions corrupt the filter.
Use when: the set genuinely shrinks and you can afford the memory.
```

**Cuckoo filter: deletion, better locality, and often smaller.** Stores short fingerprints in a cuckoo hash table.

```
+ Supports deletion without 4x memory
+ Better cache locality: 2 memory accesses, not k
+ Smaller than Bloom below about 3 percent false positive rate
- Insertion can fail when the table is nearly full
- More complex
```

**Scalable Bloom filter: unbounded growth.** A chain of filters, each larger and with a tighter error rate. When one fills, add another. Solves Section 49.5.1's degradation problem when `n` is genuinely unknown, at the cost of checking every filter in the chain.

**Blocked Bloom filter: cache-friendly.** Confine all `k` bits for an item to one cache line, so a lookup is one cache miss rather than `k`. Slightly worse false positive rate, several times faster. This is what high-performance systems use.

| Variant | Delete | Memory | Speed | Use when |
|---|---|---|---|---|
| **Standard** | No | Baseline | k cache misses | The default |
| Counting | Yes | 4x | k misses | The set shrinks |
| **Cuckoo** | Yes | Often smaller | 2 misses | Deletion needed, or p < 3 percent |
| Scalable | No | Grows | k x filters | n is unknown |
| **Blocked** | No | Slightly more | **1 miss** | Throughput matters |

### 49.5.5 Where it is already working for you

**LSM-tree storage engines** (Chapter 39). This is the most important use and the one people meet without knowing.

```
A read in Cassandra, RocksDB, or LevelDB may need to check
many immutable SSTables. Without a filter, that is many disk
reads per lookup, most returning nothing.

Each SSTable carries a Bloom filter over its keys.
  filter says no  -> skip the file entirely, zero disk I/O
  filter says yes -> read it

With 10 SSTables and 1 percent false positives, a read for a key
in one file touches 1 file plus about 0.1 expected false hits,
instead of 10. This is what makes LSM reads viable.
```

```sql
-- Cassandra exposes this directly. The trade is memory against read I/O.
ALTER TABLE events WITH bloom_filter_fp_chance = 0.01;
-- 0.01 is the default for LeveledCompactionStrategy
-- 0.1 for SizeTieredCompactionStrategy (bigger files, filter matters less)
```

**Chrome's Safe Browsing** historically used one so the browser could check URLs against a malware list locally, only contacting Google when the local filter said "maybe". Privacy and latency both improved: most URLs never leave the machine.

**Content delivery networks** use them to answer "have we ever seen this object" before deciding to cache it, avoiding caching one-hit objects.

**Bitcoin's SPV clients** used them to request only potentially relevant transactions without revealing exactly which addresses they cared about. This is also where their privacy weakness became well documented.

**Database join optimisation.** Build a filter over the join key on the small side and use it to discard rows on the large side before the join, cutting the data that must be shuffled or hashed.

**And Chapter 33's negative caching problem** is exactly this: a Bloom filter answers "this key definitely does not exist" without a cache entry per key, which is what Section 49.1's 3 percent negative-cache hit ratio needed.

### 49.5.6 The failure modes

**Silent degradation from over-filling.** Section 49.5.1. The most common real problem.

```java
// Monitor the fill ratio, which is the real health signal.
// Item count alone does not tell you when the filter stopped working.
double fillRatio = (double) Long.bitCount(bits) / numBits;
if (fillRatio > 0.7) {
    metrics.gauge("bloom.fill_ratio").set(fillRatio);
    alerts.warn("Bloom filter past its design point; rebuild with a larger n");
}
```

**Rebuilding requires the full source data.** A filter cannot be resized or merged with a differently sized one, so growth means iterating the entire set again. Plan for that.

**Distributed staleness.** If each instance holds its own filter and items are added elsewhere, the local filter can produce **false negatives** relative to the true set, which breaks the one guarantee that made it safe.

```
Instance A adds key K to the store and to ITS filter.
Instance B's filter does not have K.
B answers "definitely not present" for a key that exists. WRONG.

Fixes:
  - one shared filter in Redis (Redis has BF.ADD / BF.EXISTS)
  - broadcast additions to all instances
  - rebuild periodically and accept a bounded staleness window
  - only use local filters for immutable sets (SSTables, published data)
```

**That last option is why LSM filters work so cleanly:** an SSTable is immutable, so its filter can never become stale.

**Adversarial input.** An attacker who knows your hash functions can craft inputs that all collide, driving the false positive rate for their queries to 100 percent and defeating the filter entirely. If input is untrusted, use a keyed hash with a secret seed.

## 49.6 Architecture Diagram

```mermaid
graph TB
    Q[Query: does TRK0000 exist?] --> BF{Bloom filter<br/>5 GB in RAM<br/>4.2 billion codes<br/>p = 1 percent}

    BF -->|"any bit is 0<br/>~99 percent of negatives"| NO[DEFINITELY NOT<br/>return immediately<br/>ZERO disk I/O]
    BF -->|"all bits are 1"| DB[(Database<br/>190 GB index)]

    DB -->|found| YES[exists]
    DB -->|not found| FP[FALSE POSITIVE<br/>~1 percent of negatives<br/>one wasted lookup]

    style NO fill:#dfd
    style FP fill:#fdd
```

```
  90,000 queries/s, 78 percent of them negative

        query
          |
   BLOOM FILTER   5 GB RAM, on every instance, ~200 ns
          |
    +-----+---------------------------+
    |                                 |
  any bit 0                      all bits 1
    |                                 |
  DEFINITELY NOT                 check the database
  return now, no I/O                  |
  ~69,500 queries/s            +------+------+
                               |             |
                            found        NOT found
                           (real hit)   FALSE POSITIVE
                                        ~700 queries/s
                                        one wasted lookup each

  70,200 negative lookups/s  ->  ~700/s reach the database
  A 99 percent reduction, for 5 GB and a bounded, one-directional error.
```

## 49.7 Request Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant A as App
    participant BF as Bloom filter (in-process)
    participant DB as Database

    Note over C,DB: The common case: a mistyped code
    C->>A: GET /track/TRK0000
    A->>BF: mightContain("TRK0000")
    BF->>BF: h1=88 -> bit 88 is 0
    BF-->>A: false (stopped at the first dark bit)
    A-->>C: 404 not found (180 ns, no I/O)

    Note over C,DB: A real code
    C->>A: GET /track/TRK9F31
    A->>BF: mightContain("TRK9F31")
    BF->>BF: all 7 bits set
    BF-->>A: true (maybe)
    A->>DB: SELECT ... WHERE tracking_code = 'TRK9F31'
    DB-->>A: row
    A-->>C: shipment

    Note over C,DB: False positive: 1 percent of negatives
    C->>A: GET /track/TRK7X22
    A->>BF: mightContain("TRK7X22")
    Note over BF: all 7 bits set by OTHER items
    BF-->>A: true (maybe)
    A->>DB: SELECT ...
    DB-->>A: no rows
    A-->>C: 404 (correct answer, one wasted lookup)
```

1. **A single dark bit ends the check immediately,** which is why negative lookups are the fast path.
2. **The filter never contacts the database for a definite negative,** and that is 99 percent of negatives.
3. **A "maybe" always verifies against the real store,** which is what keeps the answer correct.
4. **A false positive costs exactly one unnecessary lookup** and returns the right answer to the user.
5. **The user-visible result is never wrong,** only occasionally slower.

## 49.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Bit array | Stores membership evidence | Sized for the wrong `n`, so it over-fills | Size from a measured `n` with headroom |
| Hash functions | Map items to bit positions | Correlated hashes raise the error rate | Murmur3 or xxHash, Kirsch-Mitzenmacher |
| `k` (hash count) | Bits checked per item | Not the optimum, so a worse rate for the memory | `k = (m/n) ln 2` |
| `p` (target rate) | Sets memory per item | Chosen by feel, not by backing-store capacity | Compute the false positive load |
| Fill ratio | Real health signal | Unmonitored, so silent degradation | Alert above 70 percent |
| Backing store | Provides the true answer | Assumed unnecessary; the filter treated as truth | Always verify a "maybe" |
| Rebuild process | Handles growth | Needs the full source set, unplanned for | Keep the source enumerable |
| Distribution | Consistency across instances | Local filters go stale, causing false NEGATIVES | Shared filter, broadcast, or immutable sets only |
| Hash seed | Resists adversarial input | Known seed, so collisions can be crafted | Secret seed for untrusted input |

## 49.9 Production Example

**Cassandra, RocksDB, LevelDB, and every LSM engine** attach a Bloom filter to each SSTable, and this is the highest-impact deployment of the structure in production software. Without it, a read must consult every file that could contain the key; with it, a read touches the one file that has it plus a small expected number of false hits. It is what makes the LSM read path from Chapter 39 viable at all, and the filter's false positive chance is directly tunable as a memory-versus-read-I/O trade.

**Google's Chrome Safe Browsing** used a local Bloom filter over known-malicious URLs, so the browser could clear the overwhelming majority of URLs without any network request. Both privacy and latency improved, and the design is a clean illustration of "the filter answers no, the server answers maybe".

**Akamai published measurements** showing that a large fraction of objects are requested exactly once, and used a Bloom filter to avoid caching an object until its second request. That single change substantially reduced cache churn, and it is a use where "possibly seen before" is a perfectly adequate signal.

**Medium** used one to track which articles a reader had already seen, so recommendations excluded them. A false positive means occasionally not recommending an article the reader had not seen, which is entirely acceptable, and the memory saving over exact tracking per reader was large.

**And Bitcoin's BIP 37** is the instructive failure. SPV clients used Bloom filters to request relevant transactions without revealing their addresses, and analysis showed the filters leaked enough information to deanonymise wallets in practice. **A Bloom filter obscures membership; it does not conceal it.**

## 49.10 Advantages

- **Extraordinary space efficiency:** roughly 10 bits per item at 1 percent error, independent of item size.
- **Constant time for both operations,** with `k` bit tests and no comparisons or allocation.
- **No false negatives, ever,** which is what makes it safe to use as a gate.
- **Item size is irrelevant,** so long keys cost the same as short ones.
- **Filters over the same parameters union with a bitwise OR,** which distributes and merges trivially.
- **The error rate is a tunable parameter** with a closed-form relationship to memory.
- **It is already in your stack,** in every LSM database you run.

## 49.11 Limitations

- **False positives are unavoidable,** so a backing store is mandatory.
- **No deletion** in the standard form, requiring counting or cuckoo variants.
- **No resizing.** Growth means a full rebuild from source data.
- **Silent degradation when over-filled,** with no error and no signal except the fill ratio.
- **It cannot enumerate or retrieve.** Membership only, never the items themselves.
- **Distributed instances go stale,** producing false negatives, which breaks the core guarantee.
- **It is not a privacy mechanism,** despite frequently being used as one.
- **Adversarial input can defeat it** if the hash seed is known.

## 49.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Use a Bloom filter | ~99 percent of negative lookups eliminated | Some false positives; memory | Full lookup cost on every negative query |
| Lower `p` | Fewer wasted lookups | 4.8 more bits per item per 10x | More load on the backing store |
| Counting variant | Deletion supported | 4x memory; overflow risk | Rebuild whenever the set shrinks |
| Cuckoo filter | Deletion, better locality, often smaller | Insertion can fail; more complex | Standard Bloom's constraints |
| Blocked variant | One cache miss instead of `k` | Slightly worse error rate | k cache misses per lookup |
| Scalable variant | Handles unknown `n` | Must check every filter in the chain | Silent degradation as `n` grows |
| Shared filter (Redis) | Consistent across instances | A network hop per check | Local filters that go stale |
| Secret hash seed | Resists adversarial collisions | Cannot share filters across processes | Craftable false positives |

The trade at the centre: **you are exchanging a small, one-directional, bounded error for an enormous reduction in space and I/O.** It is one of the few genuinely lopsided trades in systems engineering, which is why the structure is fifty years old and still everywhere.

## 49.13 Common Mistakes

- **Trusting a "maybe" without verifying,** which turns false positives into wrong answers.
- **Sizing for today's `n`,** so the filter silently degrades as data grows.
- **Not monitoring the fill ratio,** which is the only signal that it has stopped working.
- **Local filters with distributed writes,** producing false negatives and breaking the guarantee.
- **Using a cryptographic hash,** paying 50 times the cost for no benefit.
- **Expecting deletion** from a standard filter.
- **Assuming it provides privacy.** It obscures membership; it does not hide it.
- **Choosing `p` by feel** instead of from the backing store's capacity for false positive load.
- **Not planning the rebuild,** discovering too late that the source set is not enumerable.
- **Using one where an exact structure fits.** For a million items, a hash set is simpler and fine.
- **A known hash seed with untrusted input,** allowing crafted collisions.

## 49.14 Interview Questions

1. What is a Bloom filter and what exactly does each of its two answers guarantee?
2. Why can it have false positives but never false negatives?
3. How much memory for a billion items at 1 percent error, and how do you compute it?
4. How do you choose the false positive rate?
5. What happens when you insert more items than it was sized for?
6. Why does the memory not depend on item size?
7. How would you support deletion, and what does each option cost?
8. Why does every LSM-tree database use one?
9. Explain the distributed staleness problem and three fixes.
10. Why is it not a privacy mechanism?
11. When would you not use one?

## 49.15 Production Best Practices

- **Size from a measured `n` with generous headroom,** because memory is cheap and degradation is silent.
- **Compute `p` from the backing store's capacity** for the resulting false positive load.
- **Monitor the fill ratio and alert above 70 percent.** Item count is not enough.
- **Use a library.** Guava, or Redis's `BF.*` commands. Do not hand-roll it.
- **Always verify a positive** against the real store. The filter is a gate, not an answer.
- **Use a fast non-cryptographic hash** with the two-hash optimisation.
- **For distributed use, share the filter or restrict local filters to immutable sets.**
- **Plan the rebuild path,** and keep the source set enumerable.
- **Use a secret hash seed** where input is untrusted.
- **Track hit rate, false positive rate, and lookups avoided,** to confirm it is earning its memory.
- **Consider a blocked filter** when lookup throughput matters, and a cuckoo filter when deletion does.

## 49.16 Summary

A Bloom filter answers set membership with a bit array and a handful of hash functions, using roughly ten bits per item at a one percent error rate, and its usefulness comes entirely from an asymmetry: **it can say "definitely not present" with certainty, and "possibly present" without it.**

That asymmetry is what makes it safe. A false positive costs one unnecessary lookup against a store that will give the correct answer anyway, so the user-visible result is never wrong, only occasionally slower. A false negative would be a correctness failure, and the structure cannot produce one, because a bit that was set by an insertion is never unset.

The economics are lopsided in a way that is rare. Four point two billion tracking codes occupy fifty gigabytes stored exactly and five gigabytes as a filter, and the filter removes ninety-nine percent of seventy thousand disk reads per second. **The size depends on the item count and the error rate, never on how large the items are**, so it works equally well for URLs, file paths, and long identifiers where exact structures scale with content length. And each tenfold reduction in the error rate costs only 4.8 more bits per item, which is why over-provisioning is usually the right call.

Two failure modes deserve to be remembered because both are silent. **Inserting more items than the filter was sized for degrades it continuously and without error**, so a filter sized for a million items and given four million has a thirty-seven percent false positive rate and is doing almost nothing, while every metric except the fill ratio looks normal. And **local filters in a distributed system go stale**, which produces false negatives relative to the true set and destroys the one guarantee the whole design rests on. That is why the LSM-tree use is so clean: an SSTable is immutable, so its filter can never be wrong.

Which brings up the thing worth noticing about this chapter. You are almost certainly already running Bloom filters, in every LSM-based database in your stack, doing the work that makes reads over many immutable files affordable. Understanding them is less about deciding to adopt one than about recognising the shape: **a cheap, approximate, one-directional test in front of an expensive exact one.** That pattern generalises far beyond this data structure.

## 49.17 Quick Revision Notes

- **Bit array plus `k` hash functions.** Add sets `k` bits; check tests them.
- **"Definitely not present" is certain. "Possibly present" is not.** No false negatives, ever.
- **Always verify a positive** against the real store.
- **Size:** `m = -n ln(p) / (ln 2)^2`, `k = (m/n) ln 2`. About **9.6 bits per item at 1 percent**.
- **Each 10x lower error costs 4.8 more bits per item.** Over-provision.
- **Memory is independent of item size.**
- **Over-filling degrades it silently.** Monitor the **fill ratio**, alert above 70 percent.
- **No deletion.** Counting filter (4x memory) or cuckoo filter (better) if you need it.
- **Blocked filter** for one cache miss instead of `k`. **Scalable** for unknown `n`.
- **Two hashes suffice:** `g_i = h1 + i x h2` (Kirsch-Mitzenmacher). Use Murmur3, not SHA.
- **Local filters go stale in distributed systems -> FALSE NEGATIVES.** Share it, or use it only on immutable sets.
- **Every LSM database uses one per SSTable.** That is what makes LSM reads viable.
- **Not a privacy mechanism.** Filters union with bitwise OR.

## 49.18 Mini Quiz

1. Why are false negatives impossible?
2. How much memory for one billion items at 0.1 percent error?
3. What happens if you insert four times the planned number of items?
4. Why is memory independent of item size?
5. Why do local Bloom filters break in a distributed system?
6. Why does every LSM-tree database attach one to each SSTable?
7. When is a Bloom filter the wrong choice?

**Answers**

1. Because adding an item sets specific bits to one and nothing ever sets a bit back to zero. If an item was inserted, every one of the `k` bits its hashes select is guaranteed to be set, so a check for that item finds them all set and returns "possibly present". The only way to return "definitely not" is to find at least one of those bits at zero, which cannot happen for an item that was added. Collisions can cause bits to be set by other items, which produces false positives, but there is no mechanism that clears a bit, so the negative answer is always trustworthy. This is exactly why the standard filter cannot support deletion: clearing bits for a removed item would unset bits that another item still depends on, which would introduce false negatives and destroy the guarantee.

2. About 1.8 gigabytes. The bits per item is `-ln(p) / (ln 2)^2`, which for `p = 0.001` gives roughly 14.4 bits. A billion items at 14.4 bits is 14.4 billion bits, or about 1.8 gigabytes. For comparison, one percent would need 9.6 bits per item and about 1.2 gigabytes, so tightening the error rate tenfold costs roughly fifty percent more memory. The optimal number of hash functions is `(m/n) ln 2`, which here is about ten. The useful intuition is that each additional 4.8 bits per item divides the false positive rate by ten, which is why sizing generously is almost always the right economic decision.

3. The false positive rate rises to roughly thirty-seven percent, and nothing reports a problem. There is no error, no exception, and no capacity limit to hit, because inserting simply sets more bits in an array that was already allocated. Once a large fraction of bits are set, most checks find all `k` bits set regardless of whether the item was ever added, so the filter passes nearly everything through to the backing store and provides almost no benefit while still consuming its full memory. The only observable signal is the proportion of bits set, which is why the fill ratio rather than the insertion count is the metric to monitor and alert on.

4. Because items are only ever passed through hash functions, and a hash reduces input of any length to a fixed-size value. The filter stores no part of the item, only the positions its hashes selected, so a ten-character tracking code and a two-thousand-character URL each consume exactly `k` bit positions. This is a genuine structural advantage over exact structures such as hash sets or tries, whose memory grows with total content length, and it is why Bloom filters are so effective for URLs, file paths, and long composite keys. The corollary is that the filter can never return the items, only answer questions about them.

5. Because each instance's filter reflects only the insertions that instance performed. If one instance adds a key to the shared store and to its own local filter, other instances have no knowledge of it, so their filters will report "definitely not present" for a key that genuinely exists. That is a false negative, and it breaks the single guarantee the whole design depends on, so the system will confidently return incorrect answers. The remedies are to hold one shared filter, for example using Redis's Bloom filter commands, to broadcast every insertion to all instances, to rebuild periodically and accept a bounded staleness window, or to restrict local filters to sets that are immutable once created, which is exactly why per-SSTable filters are safe.

6. Because an LSM read may need to consult many immutable files to find a key, and most of those files do not contain it. Without a filter, the engine performs a disk read per file, so a lookup across ten SSTables costs ten reads, nine of them wasted. With a filter per file, the engine tests each filter in memory and skips any file whose filter says the key is definitely absent, so a lookup touches the one file that has the key plus a small expected number of false hits determined by the configured rate. This turns the read amplification that would otherwise make LSM trees unusable into a bounded and tunable cost, and it works perfectly here because an SSTable never changes after it is written, so its filter can never become stale.

7. When the set is small enough that an exact structure fits comfortably, since a hash set for a million items is simpler, exact, supports deletion and iteration, and costs a few tens of megabytes. When you need to retrieve items rather than merely test membership, because the filter stores nothing recoverable. When false positives are genuinely unacceptable and there is no backing store to verify against, which means there is nothing to make the "maybe" answer safe. When the set shrinks frequently, unless you accept a counting or cuckoo variant. And when the real requirement is privacy, since the filter obscures membership without concealing it and has been shown to leak enough for practical deanonymisation.

## 49.19 Hands-on Exercise

**Part 1: build one.** Implement the structure from Section 49.5.3 with Murmur3 and the two-hash optimisation. Insert a million items, query a million absent ones, and measure the actual false positive rate against the predicted one.

**Part 2: verify the formula.** Sweep `p` from 10 percent to 0.01 percent, recording memory and measured error at each. Plot both against the closed-form prediction.

**Part 3: over-fill it.** Size for a million items, then insert two, four, and ten million, measuring the false positive rate and the fill ratio at each step. Confirm nothing errors.

**Part 4: measure the saving.** Put a filter in front of a database lookup with a workload that is 78 percent negative. Record disk reads and p99 latency with and without it.

**Part 5: compare hashes.** Benchmark Murmur3, xxHash, and SHA-256 in the same filter. Record throughput and the measured false positive rate for each.

**Part 6: break it with distribution.** Run three instances with local filters and add items on only one. Count the false negatives on the others. Then move to a shared Redis filter and confirm the count is zero.

**Part 7: try the variants.** Implement or benchmark counting and cuckoo filters at the same target error rate. Compare memory, lookup speed, and deletion behaviour.

**Part 8: tune an LSM engine.** Change `bloom_filter_fp_chance` in Cassandra or RocksDB across a range and measure read latency and memory. This is the trade in a system you actually run.

## 49.20 Further Reading

- *Space/Time Trade-offs in Hash Coding with Allowable Errors*, Burton Bloom, 1970. Four pages, and still the clearest statement of the idea.
- *Less Hashing, Same Performance: Building a Better Bloom Filter*, Kirsch and Mitzenmacher, 2006, for the two-hash optimisation.
- *Cuckoo Filter: Practically Better Than Bloom*, Fan et al., 2014.
- *Scalable Bloom Filters*, Almeida et al., 2007.
- *Network Applications of Bloom Filters: A Survey*, Broder and Mitzenmacher, for the breadth of uses.
- Guava's `BloomFilter` source, and Redis's RedisBloom module documentation.
- Chapter 33 of this book for negative caching, Chapter 39 for LSM trees and the SSTable use, and Chapter 50 for the other small structure that quietly runs distributed systems.

---

**Next chapter: Chapter 50, Consistent Hashing.** The structure referenced in six chapters so far and explained in none: how to distribute keys across a changing set of nodes without moving nearly all of them, why virtual nodes are not an optimisation but a requirement, and what it costs.
