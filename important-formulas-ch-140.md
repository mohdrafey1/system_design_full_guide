# Chapter 140: Important Formulas

Every formula this book relies on, in one place, each with a worked example. The formulas are grouped by the question they answer rather than by the chapter that introduced them, and each section names its source chapter so you can return to the reasoning behind it. **Three rules for using them.** First, round aggressively: one significant figure is enough to choose an architecture, and false precision wastes interview minutes (Chapter 75). Second, state units at every step, because nearly every estimation error in practice is a units error (bytes against bits, per day against per second). Third, read each formula's "watch out" line, because the formulas are idealisations and the failure modes live in the assumptions. Section 140.22 is the summary table to memorise.

## 140.1 Conventions and Constants

```
1 day    = 86,400 s       ~ 10^5 s   (round up for estimates, say so)
1 month  ~ 30 days        ~ 2.6 x 10^6 s     = 720 h  (730 h for billing)
1 year   = 8,760 h        ~ 3.15 x 10^7 s

1 KB = 10^3 B   1 MB = 10^6 B   1 GB = 10^9 B   1 TB = 10^12 B   1 PB = 10^15 B
(decimal for estimates; 2^10 = 1,024 is close enough to 10^3)

1 byte = 8 bits.  Network rates are in BITS per second, storage in BYTES.
Speed of light in fibre ~ 200,000 km/s  ->  ~1 ms round trip per 100 km
```

Symbols used below: `lambda` is arrival rate, `S` is service time, `rho` is utilisation, `A` is availability, `N` is a count of nodes or replicas, `p` is a probability.

## 140.2 Traffic: From Users to Requests per Second (Chapters 75, 76)

```
average QPS  = DAU x actions per user per day / 86,400
peak QPS     = average QPS x peak factor          (2 to 3 typical; 5 to 10 spiky)
read QPS     = QPS x r / (r + w),   write QPS = QPS x w / (r + w)   for ratio r:w
growth       = load_now x (1 + g)^n               (g per period, n periods)
doubling     ~ 70 / (g in percent) periods        (rule of 70)
```

**Worked example.** The tracking platform has 10 million DAU, each making 20 API calls a day, with a read:write ratio of 9:1 and evening peaks three times the average.

```
average QPS = 10^7 x 20 / 86,400        = 2,315   ~ 2,300 QPS
peak QPS    = 2,300 x 3                 ~ 7,000 QPS
reads       = 7,000 x 0.9               ~ 6,300 QPS at peak
writes      = 7,000 x 0.1               ~   700 QPS at peak
```

Growth at 10 percent per month for a year: `1.1^12 = 3.14`, so plan for about 22,000 peak QPS in twelve months. The rule of 70 gives a doubling time of 7 months (`ln 2 / ln 1.1 = 7.3`), which is the number to quote when someone asks how long the current headroom lasts.

**Watch out:** fan-out multiplies QPS behind the API. One tracking-page load that triggers four backend calls turns 6,300 API reads into 25,000 internal requests.

## 140.3 Storage (Chapter 77)

```
raw per day  = writes per day x bytes per write
total        = raw per day x retention days x replication factor x index overhead
index overhead ~ 1.2 to 2.0 for row stores; media stored separately
```

**Worked example.** Two million shipments a day, each a 2 KB row plus ten tracking events of 500 bytes, kept for three years, replicated three times, with 1.5x for indexes.

```
per shipment  = 2 KB + 10 x 0.5 KB         = 7 KB
per day       = 2 x 10^6 x 7 KB            = 14 GB/day
with indexes  = 14 x 1.5                   = 21 GB/day
3 years       = 21 GB x 1,095              ~ 23 TB
replicated    = 23 TB x 3                  ~ 69 TB
```

Conclusion to draw: 23 TB of logical data is beyond comfortable single-primary territory for hot data, so partition by time (Chapter 43), keep the last 90 days hot (about 2 TB), and archive older partitions to object storage.

**Watch out:** media dwarfs metadata. One 2 MB photo per shipment would add 4 TB per day, which belongs in object storage with its own estimate.

## 140.4 Bandwidth, Transfer Time, and the Bandwidth-Delay Product (Chapters 7, 79)

```
bandwidth (bits/s)  = QPS x bytes per request or response x 8
transfer time       = handshake RTTs x RTT + size / bandwidth
bandwidth-delay     = bandwidth x RTT          (bytes that must be "in flight")
TCP max throughput  = window size / RTT
```

**Worked example 1, egress.** 6,300 read QPS at peak, 3 KB per JSON response:

```
6,300 x 3,000 B x 8 = 151 Mbps   (comfortable for a load balancer tier)
```

**Worked example 2, video.** 200,000 concurrent viewers at 5 Mbps is `10^6 Mbps = 1 Tbps`, which is a CDN problem by definition (Chapter 108).

**Worked example 3, transfer time.** A 10 MB file over a 100 Mbps link with 100 ms RTT, on a new TLS 1.3 connection (TCP 1 RTT, TLS 1 RTT, request 1 RTT):

```
handshakes and request = 3 x 100 ms           = 0.3 s
payload                = 80 Mb / 100 Mbps     = 0.8 s
total                  ~ 1.1 s (plus TCP slow start)
```

**Worked example 4, the window limit.** A 64 KB TCP window over a 100 ms RTT caps throughput at `65,536 B / 0.1 s = 655 KB/s`, about 5 Mbps, no matter how fast the link is. Filling a 1 Gbps link at 100 ms RTT needs a window of `10^9 x 0.1 / 8 = 12.5 MB`. This is why long-distance transfers need window scaling and why parallel streams help.

## 140.5 Caching (Chapters 33, 78)

```
source load         = (1 - H) x request rate
expected latency    = t_cache + (1 - H) x t_source        (cache-aside)
cache size          = hot keys x (key + value + per-key overhead) x fragmentation
hot keys            ~ 20 percent of distinct keys read per day (80/20 heuristic)
```

**Worked example 1, the non-linearity.** 50,000 read QPS reaching the cache tier:

| Hit ratio H | Database QPS | Change |
|---|---|---|
| 0.90 | 5,000 | |
| 0.95 | 2,500 | halved |
| 0.99 | 500 | divided by five |

**A drop from 95 to 90 percent doubles database load with no change in traffic,** which is why hit ratio deserves an alert of its own.

**Worked example 2, latency.** Cache 1 ms, database 20 ms:

```
H = 0.90:  1 + 0.10 x 20 = 3.0 ms
H = 0.99:  1 + 0.01 x 20 = 1.2 ms
```

**Worked example 3, sizing.** 20 million distinct shipments are read per day; 20 percent are hot; each entry is a 2 KB value plus about 100 bytes of key and Redis overhead; allow 1.3x for fragmentation.

```
4 x 10^6 x 2.1 KB x 1.3 ~ 11 GB    -> one Redis primary with a replica
```

**Watch out:** the miss path costs lookup plus source plus write-back, so caching improves the mean and slightly worsens the tail. Size from the measured working set when you have one, not from the heuristic.

## 140.6 Little's Law (Chapters 7, 8, 21)

```
L = lambda x W

L       average number of items in the system (in flight, concurrency)
lambda  average arrival rate (throughput in steady state)
W       average time each item spends in the system (latency)
```

It holds for any stable system regardless of arrival distribution, which is what makes it the most useful formula in the book.

**Worked example 1, connection pool.** The tracking service issues 2,000 database queries per second at 5 ms each:

```
L = 2,000 x 0.005 = 10 connections busy on average, fleet-wide
```

Across 20 instances that is 0.5 per instance, so a pool of 5 to 10 per instance is ample. A pool of 50 per instance would open 1,000 connections to Postgres to do the work of 10 (Chapter 37).

**Worked example 2, the degraded dependency.** 1,000 requests per second, each calling a carrier API that normally answers in 200 ms:

```
normal:    L = 1,000 x 0.2 = 200 threads in flight
degraded:  L = 1,000 x 2.0 = 2,000 threads in flight
```

Same traffic, ten times the threads. This is why slow is worse than down (Chapter 60) and why a concurrency limit protects more than a rate limit (Chapter 62).

**Worked example 3, throughput from concurrency.** Rearranged, `lambda = L / W`. A pool of 10 connections with 5 ms queries supports at most `10 / 0.005 = 2,000` queries per second. Halve the query time and the same pool supports 4,000.

**Worked example 4, consumers.** 5,000 messages per second, 20 ms of processing each, processed one at a time per partition: `L = 5,000 x 0.02 = 100`, so at least 100 partitions (or in-partition parallelism) are needed just to keep up.

## 140.7 Utilisation, Queueing, and Capacity (Chapters 7, 8)

```
utilisation       rho = lambda x S / c         (c servers, S service time)
response time     R ~ S / (1 - rho)            (single-server M/M/1 approximation)
waiting time      W_q ~ rho x S / (1 - rho)
items in system   ~ rho / (1 - rho)
resource ceiling  max rate = resource per second / resource per request
instances needed  N = peak QPS / (QPS per instance x target utilisation)
```

**Worked example 1, the knee.** Service time 10 ms:

| Utilisation | Response time | Multiple of S |
|---|---|---|
| 50% | 20 ms | 2x |
| 70% | 33 ms | 3.3x |
| 80% | 50 ms | 5x |
| 90% | 100 ms | 10x |
| 95% | 200 ms | 20x |
| 99% | 1,000 ms | 100x |

```
R/S
100 |                                              *
    |
 20 |                                         *
 10 |                                    *
  5 |                              *
  2 |  *        *         *
    +---------------------------------------------------> rho
      0.5      0.6       0.7      0.8       0.9  0.95 0.99
```

**The last 20 percent of utilisation costs more latency than the first 80.** Plan latency-sensitive services at 60 to 75 percent.

**Worked example 2, resource ceiling.** A volume delivers 20,000 IOPS and each request costs 4 I/Os: the ceiling is 5,000 requests per second from storage alone, whatever the CPU says. Apply the same division to CPU, network, and connections; the smallest result is the bottleneck (Chapter 8).

**Worked example 3, fleet size.** 7,000 peak QPS, 500 QPS per instance measured by load test, target utilisation 0.7:

```
N = 7,000 / (500 x 0.7) = 20 instances
```

To survive the loss of one of three zones without exceeding the target, the remaining two zones must hold all 20, so deploy `20 x 3/2 = 30`.

**Worked example 4, CPU cores.** 10 ms of CPU per request at 7,000 QPS needs `7,000 x 0.01 = 70` cores of pure work, or `70 / 0.7 = 100` cores at the target utilisation.

**Watch out:** variability makes queueing worse than the formula at the same average. Mixing 1 ms and 1 s requests in one pool hurts the fast ones badly; separate them (Chapter 7).

## 140.8 Amdahl's Law, the Universal Scalability Law, and Batching (Chapter 8)

```
Amdahl:   speedup(N) = 1 / ((1 - p) + p / N)          p = parallel fraction
          ceiling as N -> infinity = 1 / (1 - p)

USL:      C(N) = N / (1 + alpha (N - 1) + beta N (N - 1))
          alpha = contention, beta = coherence (crosstalk)
          peak at N* = sqrt((1 - alpha) / beta)

Batching: per-item cost = fixed / B + variable          B = batch size
```

**Worked example 1, Amdahl.** 95 percent parallel work on 16 cores:

```
1 / (0.05 + 0.95 / 16) = 1 / 0.109 = 9.1x       ceiling: 1 / 0.05 = 20x
```

Five percent of serial work wastes almost half of sixteen cores.

**Worked example 2, USL.** With `alpha = 0.05` and `beta = 0.001`:

```
N* = sqrt(0.95 / 0.001) = 30.8           peak around 31 workers
C(31) = 31 / (1 + 1.5 + 0.93)   = 9.0
C(64) = 64 / (1 + 3.15 + 4.03)  = 7.8    more workers, LESS throughput
```

**Worked example 3, batching.** A Kafka produce or a database commit costs 2 ms fixed (round trip plus fsync) and 0.05 ms per record:

```
B = 1:    2.05 ms per record      ~    490 records/s per thread
B = 100:  0.07 ms per record      ~ 14,300 records/s per thread   (29x)
B = 1000: 0.052 ms per record     ~ 19,200 records/s              (diminishing)
```

Most of the gain arrives by a batch of 50 to 100, which is why `linger.ms` of 5 to 20 ms is enough (Chapter 53).

## 140.9 Tail Latency and Fan-out (Chapters 6, 7, 28)

```
P(at least one of N calls is slow) = 1 - (1 - p)^N       p = per-call slow probability
per-call percentile needed for a page target:
     p_call <= 1 - (1 - p_page)^(1/N)
hedged request (independent copies): P(both slow) = p^2
```

**Worked example 1.** A page makes 20 backend calls, each with a 1 percent chance of exceeding its p99:

```
1 - 0.99^20  = 1 - 0.818 = 18.2 percent of pages hit at least one slow call
1 - 0.99^100 = 63.4 percent with 100 calls
```

**Worked example 2, budgeting backwards.** For only 1 percent of pages to see a slow call across 20 calls:

```
p_call <= 1 - 0.99^(1/20) = 0.0005    -> each dependency needs a p99.95 target
```

**Shared dependencies need tighter percentiles than the page that uses them.**

**Worked example 3, hedging.** Sending a second copy after the p95 latency costs about 5 percent extra load. If slowness is independent between replicas, the chance both copies are slow beyond the p99 is `0.01^2 = 0.0001`, moving that tail from 1 in 100 to roughly 1 in 10,000. Hedge only idempotent reads and cap the hedge rate.

## 140.10 Availability (Chapters 6, 10, 26)

```
series (all required):      A = A1 x A2 x ... x An
parallel (any one enough):  A = 1 - (1 - A1)(1 - A2)...(1 - An)
k of n (each availability a):
                            A = sum over i = k..n of C(n, i) a^i (1 - a)^(n - i)
from failure and repair:    A = MTBF / (MTBF + MTTR)
downtime allowed:           (1 - A) x period
```

```mermaid
flowchart LR
    subgraph Series["Series: multiply"]
        direction LR
        S1["LB 99.99"] --> S2["App 99.9"] --> S3["DB 99.95"]
    end
    subgraph Parallel["Parallel: 1 - product of failures"]
        direction TB
        P1["Replica A 99"]
        P2["Replica B 99"]
    end
```

```
SERIES    [LB 99.99] -> [App 99.9] -> [DB 99.95]     A = product      = 99.84%

PARALLEL      +-- [Replica A 99] --+
          ----+                    +----             A = 1 - 0.01^2   = 99.99%
              +-- [Replica B 99] --+
```

**Worked example 1, series.** A request path with five hard dependencies at 99.9 percent each:

```
0.999^5 = 0.995 -> 99.5 percent, about 3.6 hours of downtime a month
```

Microservice chains do this silently: seven services at 99.9 give 99.3 percent (Chapter 26).

**Worked example 2, parallel.** Two independent replicas at 99 percent: `1 - 0.01 x 0.01 = 0.9999`. Three at 99.9 percent: `1 - 10^-9`. **Only if failures are independent;** a shared config push, image, or zone makes them one component (Chapter 10).

**Worked example 3, a mixed path.** Load balancer 99.99, two app instances at 99.9 in parallel, database with failover 99.95:

```
app tier = 1 - 0.001^2 = 0.999999
total    = 0.9999 x 0.999999 x 0.9995 = 0.9994 -> 99.94 percent
```

The database is the ceiling. Adding app instances changes nothing; improving failover does.

**Worked example 4, quorum availability.** A 2-of-3 quorum with nodes at 99 percent each:

```
P(3 up)       = 0.99^3              = 0.970299
P(exactly 2)  = 3 x 0.99^2 x 0.01   = 0.029403
A             = 0.999702            -> 99.97 percent
```

**Worked example 5, MTTR.** A component fails once every 30 days (720 hours):

```
MTTR 4 h:      720 / 724      = 0.99448 -> 99.45 percent
MTTR 5 min:    720 / 720.083  = 0.99988 -> 99.99 percent
```

Same failure rate, two nines apart. **Recovery speed is usually the cheaper lever.**

**Nines to downtime:**

| Availability | Per year | Per 30 days | Per week | Per day |
|---|---|---|---|---|
| 99% | 3d 15h 36m | 7h 12m | 1h 41m | 14m 24s |
| 99.5% | 1d 19h 48m | 3h 36m | 50m 24s | 7m 12s |
| 99.9% | 8h 46m | 43m 12s | 10m 5s | 1m 26s |
| 99.95% | 4h 23m | 21m 36s | 5m 2s | 43s |
| 99.99% | 52m 34s | 4m 19s | 1m 0s | 8.6s |
| 99.999% | 5m 15s | 25.9s | 6.0s | 0.86s |

**Error budget and burn rate (Chapter 6, and the SRE Workbook):**

```
error budget   = (1 - SLO) x total requests (or minutes) in the window
burn rate      = observed error rate / (1 - SLO)
time to exhaust = window / burn rate
```

**Worked example 6.** A 99.9 percent monthly SLO on 1 billion requests allows 1 million failures. An error rate of 1.44 percent is a burn rate of `0.0144 / 0.001 = 14.4`, which exhausts a 30-day budget in `30 / 14.4 = 2.1` days; sustained for one hour it consumes `14.4 / 720 = 2` percent of the budget. That 14.4x-over-one-hour threshold is the standard fast-burn page.

## 140.11 Durability (Chapter 12)

```
storage overhead, replication     = r            (r full copies, tolerates r - 1 losses)
storage overhead, erasure coding  = (k + m) / k  (k data + m parity, tolerates m losses)
P(daily failure of one disk)      ~ AFR / 365
annual loss rate, r replicas      ~ (r x AFR) x product over remaining copies of
                                    (copies left x P(failure within repair window))
RPO with async replication        = replication lag at the moment of failure
data at risk                      = write rate x lag
```

**Worked example 1, replication.** Disks with a 2 percent annual failure rate, three replicas, 24 hours to re-replicate after a failure:

```
P(a given disk fails within 1 day) = 0.02 / 365 = 5.5 x 10^-5
first failure in the set           = 3 x 0.02   = 0.06 per year
second of the other two in window  = 2 x 5.5 x 10^-5 = 1.1 x 10^-4
last copy in the window            = 5.5 x 10^-5
annual loss probability per set    ~ 0.06 x 1.1 x 10^-4 x 5.5 x 10^-5 ~ 3.6 x 10^-10
```

Halving repair time roughly quarters the loss rate, because the window appears twice. **Fast repair is a durability mechanism,** and correlated failures (same batch of disks, same rack) break the independence this assumes.

**Worked example 2, erasure coding.** RS(10,4) stores 14 fragments for 10 of data: 1.4x overhead, survives any 4 losses. Three-way replication: 3x overhead, survives 2. For 1 PB of cold data that is 1.4 PB against 3 PB of raw disk, which is why object stores erasure-code and hot databases replicate.

**Worked example 3, RPO.** 2,000 writes per second with 3 seconds of async replication lag at the moment the primary dies: up to 6,000 acknowledged writes are lost. Semi-synchronous replication (`ANY 1`) takes that to practically zero at the cost of one cross-zone round trip per commit (Chapter 48).

## 140.12 Quorums and Consensus (Chapters 15, 19, 44, 46)

```
read-after-write (leaderless):   R + W > N
no conflicting write quorums:    W > N / 2
majority quorum:                 q = floor(N / 2) + 1
crash faults tolerated:          f = N - q = floor((N - 1) / 2)     ->  N = 2f + 1
Byzantine faults tolerated:      N >= 3f + 1, quorum 2f + 1
quorum latency:                  the q-th fastest replica's response time
```

**Worked example 1, sizing a consensus cluster.**

| N | Majority q | Failures tolerated |
|---|---|---|
| 1 | 1 | 0 |
| 2 | 2 | 0 |
| 3 | 2 | 1 |
| 4 | 3 | 1 |
| 5 | 3 | 2 |
| 7 | 4 | 3 |

**Even sizes add cost and no tolerance;** two nodes tolerate nothing, which is why two-node failover is unsafe (Chapter 41).

**Worked example 2, tuning N, R, W.** With N = 3:

```
W=2, R=2   overlap (4 > 3), tolerates 1 node down for both   balanced default
W=3, R=1   overlap, cheap reads, any node down blocks writes   read-heavy
W=1, R=1   no overlap (2 < 3): stale reads possible           fastest, eventual
```

**Worked example 3, quorum latency.** Replicas answer in 1 ms (same zone), 2 ms (other zone), and 80 ms (other region). With W = 2 the write completes at the second-fastest response, 2 ms. With W = 3 it completes at 80 ms. **Placement decides the cost of consistency** (Chapter 15).

## 140.13 Partitioning and Consistent Hashing (Chapters 42, 50)

```
modulo hashing N -> N+1:     fraction of keys remapped = N / (N + 1)
consistent hashing add node: fraction moved            = 1 / (N + 1)
load imbalance with V vnodes ~ 1 / sqrt(V)            (relative spread)
ring lookup                  = O(log(N x V))
max useful parallelism       = 1 / k     (k = load fraction of the hottest key)
shards needed                = max(data / per-shard storage, write QPS / per-shard writes)
                               x headroom, rounded up
```

**Worked example 1, why not modulo.** Growing a cache from 10 to 11 nodes with `hash % N` remaps `10/11 = 91` percent of keys, so the cache is effectively cold. With consistent hashing, `1/11 = 9` percent move (Chapter 50).

**Worked example 2, virtual nodes.** 150 virtual nodes per server gives a spread of about `1/sqrt(150) = 8` percent. 100 servers with 200 virtual nodes each is a 20,000-entry ring; a lookup is a binary search of about 15 comparisons.

**Worked example 3, hot key.** One carrier produces 25 percent of all tracking events, partitioned by carrier: whatever the partition count, maximum parallelism is `1 / 0.25 = 4`. Partition by tracking code instead, or salt the hot carrier's key across sub-partitions (Chapter 9).

**Worked example 4, shard count.** 60 TB of data at 2 TB per shard and 40,000 writes per second at 5,000 per shard:

```
storage bound  60 / 2       = 30 shards
write bound    40,000/5,000 = 8 shards
with 50% headroom: 45 -> use 64 logical shards mapped onto fewer machines
```

The storage bound dominates, which is common and is why archiving cold data can postpone sharding.

## 140.14 Bloom Filters (Chapter 49)

```
false positive rate      p = (1 - e^(-k n / m))^k
optimal hash count       k = (m / n) ln 2
bits needed              m = -n ln(p) / (ln 2)^2
bits per item            m / n = -1.44 log2(p)
fraction of bits set     = 1 - e^(-k n / m)       (~50 percent at the optimum)

n items, m bits, k hash functions
```

**Worked example 1, sizing.** One billion tracking codes at a 1 percent false positive rate:

```
bits per item = -1.44 x log2(0.01) = 1.44 x 6.64 = 9.6 bits
m             = 9.6 x 10^9 bits = 1.2 GB
k             = 9.6 x 0.693 = 6.6 -> 7 hash functions
```

At 0.1 percent: 14.4 bits per item, 1.8 GB, `k = 10`. **Each tenfold reduction in error costs 4.8 bits per item,** and memory is independent of item size.

**Worked example 2, over-filling.** The same 1.2 GB filter (k = 7) after 2 billion insertions instead of 1 billion:

```
k n / m       = 7 x 2 x 10^9 / 9.6 x 10^9 = 1.458
e^-1.458      = 0.233
p             = (1 - 0.233)^7 = 0.767^7 = 0.157
```

Doubling the load moves the false positive rate from 1 percent to about 16 percent, silently. Monitor the fill ratio and alert above about 70 percent (Chapter 49).

**Worked example 3, the payoff.** An LSM read checks ten SSTables for a key that exists in one. With 1 percent filters on each, the expected wasted disk reads are `9 x 0.01 = 0.09` instead of 9.

## 140.15 Identifiers and Collisions (Chapters 42, 102)

```
code space          = alphabet ^ length          (base62: 62^L)
birthday collision  P(at least one) ~ 1 - e^(-n^2 / (2 N))
50 percent point    n ~ 1.18 x sqrt(N)
Snowflake           41 bits ms timestamp | 10 bits node | 12 bits sequence
```

**Worked example 1, short-code length.**

| Length L | 62^L | Enough for |
|---|---|---|
| 6 | 5.7 x 10^10 | tens of billions |
| 7 | 3.5 x 10^12 | trillions |
| 8 | 2.2 x 10^14 | |

A URL shortener creating 100 million links a month for ten years needs `1.2 x 10^10` codes: 6 characters would be 21 percent full, so choose 7 and keep the space sparse (Chapter 102).

**Worked example 2, random codes collide early.** Random 7-character codes (`N = 3.5 x 10^12`) after 1 million links:

```
n^2 / 2N = 10^12 / 7.0 x 10^12 = 0.142
P        = 1 - e^-0.142 = 13 percent chance of at least one collision
50 percent at n ~ 1.18 x sqrt(3.5 x 10^12) ~ 2.2 million
```

**Random generation needs a collision check on insert** (a unique constraint), or use counter ranges, which cannot collide.

**Worked example 3, Snowflake capacity.** 41 bits of milliseconds is `2^41 ms = 69.7` years from the chosen epoch; 10 bits of node id is 1,024 generators; 12 bits of sequence is 4,096 ids per millisecond per node, about 4 million per second per node. A clock moving backwards must block or fail generation, or ids repeat.

## 140.16 Retries, Backoff, and Amplification (Chapters 13, 61)

```
exponential delay       d_i = min(cap, base x 2^i)            attempt i = 0, 1, 2...
full jitter             sleep = random(0, d_i)               mean d_i / 2
worst-case total wait   = sum of d_i over the retries
attempts per layer      a = 1 + r                            r retries
amplification, L layers = (1 + r)^L
retry budget            total load <= (1 + b) x primary load  (b ~ 0.1)
success with retries    = 1 - f^(1 + r)                       f = independent failure prob
```

**Worked example 1, the schedule.** Base 100 ms, cap 5 s, five retries:

```
ceilings:   100, 200, 400, 800, 1,600 ms
worst case: 3.1 s of sleeping;  full-jitter mean: ~1.55 s
```

**Worked example 2, amplification.** Three layers (gateway, service, client library), each making 3 attempts:

```
(1 + 2)^3 = 27 attempts at the bottom for one user request
```

During an outage every attempt fails, so the failing dependency receives 27 times its normal load at the moment it can least absorb it. With a 10 percent retry budget the same outage costs `1.1x`.

**Worked example 3, when retries help.** With independent transient failures at `f = 0.01`, two retries give `1 - 0.01^3 = 99.9999` percent success. With correlated failures (the dependency is down) `f` is near 1 and retries only add load, which is why the budget, the breaker, and backoff exist.

**Worked example 4, fitting the deadline.** The caller allows 2 s. Per-attempt timeout 400 ms, 3 attempts, backoff ceilings 100 and 200 ms:

```
worst case = 3 x 400 + 100 + 200 = 1,500 ms   fits, with 500 ms to spare
```

Four attempts would need `1,600 + 700 = 2,300` ms and blow the deadline, so the fourth attempt is pure waste. **Total retry time must fit the caller's budget** (Chapter 61).

## 140.17 Rate Limiting (Chapter 62)

```
token bucket, max admitted in T seconds  = capacity + rate x T
token bucket, wait for c tokens          = (c - tokens) / rate        -> Retry-After
sliding window counter estimate          = previous x (1 - elapsed fraction) + current
fixed window worst case                  = 2 x limit within a short span at a boundary
per-instance limit, real fleet limit     = limit x instances
local buckets + sync, max overshoot      ~ instances x batch size drawn per sync
```

**Worked example 1, token bucket.** Rate 100 per second, capacity 200. An idle client may burst 200 at once; over any 10-second span it may send at most `200 + 100 x 10 = 1,200`. A client with 20 tokens wanting 50 waits `(50 - 20) / 100 = 0.3 s`.

**Worked example 2, sliding window counter.** Limit 100 per minute. The previous minute saw 80, the current minute has 30 so far, and we are 15 seconds (25 percent) into it:

```
estimate = 80 x (1 - 0.25) + 30 = 90    -> allowed (90 < 100)
```

**Worked example 3, the per-instance mistake.** A limit of 200 per second enforced independently on 60 instances lets a client reach `12,000` per second under even balancing.

## 140.18 Messaging and Streams (Chapters 53, 54)

```
partitions needed     P >= max(target throughput / per-partition write rate,
                               target throughput / per-consumer processing rate)
lag drain time        t = lag / (consume rate - produce rate)
retention storage     = ingest rate x retention seconds x replication factor
consumers useful      <= partitions (per consumer group)
```

**Worked example 1, partition count.** Target 200 MB/s; a partition comfortably takes 10 MB/s of writes; one consumer processes 5 MB/s:

```
write bound    200 / 10 = 20
consume bound  200 / 5  = 40
P = 40, plus headroom for growth -> 48 or 64
```

Choose with headroom because increasing the count later breaks key ordering.

**Worked example 2, catching up.** A consumer group is 3.6 million messages behind, consuming 5,000 per second while 3,000 per second still arrive:

```
t = 3,600,000 / (5,000 - 3,000) = 1,800 s = 30 minutes
```

If the consume rate is below the produce rate, lag never drains, and the alert should fire on lag growth, not on its absolute size.

**Worked example 3, retention.** 50 MB/s retained for 7 days at replication factor 3:

```
50 MB/s x 604,800 s = 30.2 TB  x 3 = ~91 TB of broker disk
```

## 140.19 Failover and Recovery Time (Chapters 10, 48)

```
RTO  = detection + decision + promotion + client reconnection + cache warm-up
MTTR = detect + diagnose + mitigate + verify
RPO  = replication lag at failure (async), ~0 with semi-sync
```

**Worked example.** Health check every 5 s with 3 failures to trip (15 s), fencing and consensus decision 10 s, promotion and WAL replay 10 s, clients reconnecting with jittered backoff 20 s, cold cache at reduced throughput for 60 s:

```
RTO ~ 15 + 10 + 10 + 20 = 55 s to accept writes, ~2 minutes to full performance
```

The quoted failover time is usually only the promotion term; **reconnection and warm-up are often larger** (Chapter 48).

## 140.20 Network Latency (Chapters 7, 15, 68)

```
RTT (minimum)       ~ 2 x distance / 200,000 km/s  =  1 ms per 100 km of distance
new HTTPS request   = DNS + TCP (1 RTT) + TLS (1 RTT for 1.3, 2 for 1.2) + request (1 RTT)
sequential calls    = sum of each call's latency
parallel calls      = max of the calls' latencies
```

**Worked example 1, physics.** Mumbai to northern Virginia is about 13,000 km great-circle: a theoretical minimum of about 130 ms round trip, and 180 to 220 ms in practice because cables do not follow great circles.

**Worked example 2, handshakes.** A cold request from Mumbai to a Virginia origin at 200 ms RTT:

```
TLS 1.3:  TCP 200 + TLS 200 + request 200 = 600 ms before DNS
TLS 1.2:  TCP 200 + TLS 400 + request 200 = 800 ms
via an edge 10 ms away with warm origin connections:
          30 ms of handshakes + 200 ms origin round trip = ~230 ms
```

This is the CDN's benefit for uncacheable traffic (Chapter 32).

**Worked example 3, chatty calls.** Five sequential calls of 40 ms each cost 200 ms; the same calls in parallel cost about 40 ms plus the slowest one's tail. Batching them into one call costs one round trip.

## 140.21 Cost (Chapters 9, 75)

```
monthly compute    = instances x hourly price x 730
monthly storage    = GB stored x price per GB-month x replicas
monthly egress     = GB transferred out x price per GB
cost per request   = monthly cost / monthly requests
```

**Worked example.** Using illustrative prices (assumptions, not quotes): 30 instances at $0.20 per hour, 70 TB of replicated storage at $0.10 per GB-month, and 50 TB of egress at $0.05 per GB:

```
compute  30 x 0.20 x 730        = $4,380
storage  70,000 GB x 0.10       = $7,000
egress   50,000 GB x 0.05       = $2,500
total                           ~ $13,900 per month
requests ~ 2,300 QPS x 2.6 x 10^6 s = 6 x 10^9 per month
cost per million requests       ~ $2.30
```

**Track cost per request over time:** flat or falling is healthy; rising means something grows faster than traffic (Chapter 9). Here storage dominates, so archiving cold partitions is the first lever.

## 140.22 Summary Table

| Question | Formula | Ch |
|---|---|---|
| Average QPS | `DAU x actions / 86,400` | 75, 76 |
| Peak QPS | `average x 2 to 10` | 75 |
| Growth | `load x (1 + g)^n`; doubling ~ `70 / g%` | 75 |
| Storage | `writes/day x size x retention x RF x index overhead` | 77 |
| Bandwidth | `QPS x size x 8` bits/s | 79 |
| Transfer time | `RTTs x RTT + size / bandwidth` | 7, 79 |
| TCP throughput cap | `window / RTT` | 7 |
| Source load behind cache | `(1 - H) x QPS` | 33 |
| Latency with cache | `t_cache + (1 - H) x t_source` | 33 |
| Cache size | `hot keys x (key + value + overhead)` | 78 |
| Little's Law | `L = lambda x W` | 7, 8 |
| Response time vs utilisation | `S / (1 - rho)` | 7 |
| Instances | `peak QPS / (per-instance QPS x target rho)` | 21 |
| Amdahl | `1 / ((1 - p) + p / N)` | 8 |
| USL peak | `N* = sqrt((1 - alpha) / beta)` | 8 |
| Batching | `fixed / B + variable` | 8 |
| Fan-out slow fraction | `1 - (1 - p)^N` | 6, 7 |
| Availability, series | `product of Ai` | 10 |
| Availability, parallel | `1 - product of (1 - Ai)` | 10 |
| Availability, repair | `MTBF / (MTBF + MTTR)` | 10 |
| Downtime | `(1 - A) x period` | 6 |
| Burn rate | `error rate / (1 - SLO)` | 6, 64 |
| Erasure coding overhead | `(k + m) / k` | 12 |
| RPO data at risk | `write rate x lag` | 12, 48 |
| Read-after-write quorum | `R + W > N` | 15, 46 |
| Majority and tolerance | `floor(N/2) + 1`; `N = 2f + 1` | 19, 44 |
| Byzantine | `N >= 3f + 1` | 19 |
| Modulo remap fraction | `N / (N + 1)` | 50 |
| Consistent hashing moved | `1 / (N + 1)` | 50 |
| Vnode imbalance | `~ 1 / sqrt(V)` | 50 |
| Hot-key parallelism | `1 / k` | 9 |
| Bloom false positives | `(1 - e^(-kn/m))^k` | 49 |
| Bloom size | `m = -n ln p / (ln 2)^2`, `k = (m/n) ln 2` | 49 |
| Birthday collision | `1 - e^(-n^2 / 2N)` | 102 |
| Backoff | `min(cap, base x 2^i)`, full jitter `random(0, d)` | 61 |
| Retry amplification | `(1 + r)^L` | 13, 61 |
| Token bucket burst | `capacity + rate x T` | 62 |
| Sliding window estimate | `prev x (1 - elapsed) + current` | 62 |
| Kafka partitions | `max(T / partition rate, T / consumer rate)` | 53 |
| Lag drain time | `lag / (consume - produce)` | 53 |
| RTT from distance | `~1 ms per 100 km` | 7 |

---

**Next chapter: Chapter 141, Architecture Checklist.** A design review checklist that turns the whole book into questions: requirements, data, scaling, reliability, security, observability, operations, and cost, each item tied to the chapter that explains why it matters.
