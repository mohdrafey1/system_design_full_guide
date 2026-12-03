# Chapter 76: QPS and the Read Write Ratio

## 76.1 Problem Statement

The tracking platform launches delivery ETAs. A new ETA service computes "arriving between 14:00 and 16:00" for a shipment by calling a third-party routing provider twice: once for the current leg, once for the remaining route.

The ETA team sized it carefully, from product analytics:

```
Tracking page views:   2,500,000 / day
Average:               2,500,000 / 86,400 = ~29 req/s
Peak (4x):             ~116 req/s
Provisioned:           200 req/s, 4 instances
Routing provider:      contract cap 250 calls/s; we need 2 x 116 = 232. Fits.
```

Every number on that sheet was correct. The launch evening went like this:

**At 19:00 the ETA service received 12,000 requests per second, 103 times its estimate.** The tracking API team had added `eta` to the shipment response, so every tracking API request called the ETA service. That included every integration poll, and integration polls are three quarters of the traffic. A page view is not a request: one page view is about 25 API requests, and most requests are not page views at all.

**The routing provider was asked for 24,000 calls per second against a cap of 250.** It answered with `429`. The ETA client retried three times, so the provider saw up to four attempts for every call.

**The ETA service exhausted its threads, and the tracking API waited on it.** The call was synchronous with a 2-second timeout, so tracking API threads sat blocked. Tracking p99 went from 180 milliseconds to 9 seconds and the error rate reached 38 percent for two hours, until the feature flag was turned off.

**And the deeper mistake was not the QPS estimate.** An ETA changes only when a scan moves the shipment, about 35 times per second across the whole platform in the evening. It was being recomputed 12,000 times per second. **For each time the answer could have changed, it was computed about 340 times.** The read:write ratio of the ETA said, before a line of code was written, that this value should be computed when it changes and read when it is asked for.

**QPS is not a property of a feature. It is a property of a boundary,** and the ratio of reads to writes at that boundary decides where the work belongs.

## 76.2 Why This Problem Exists

**User actions and requests are different units.** Product analytics counts page views, sessions, and users. Services receive requests. Between the two sit the client's behaviour, auto-refresh, retries, and machine callers that no analytics tool records.

**Every hop multiplies.** A page view becomes many API requests; an API request becomes several cache reads, database queries, and downstream calls; a retry policy multiplies whatever fails. The QPS at a deep tier is the product of every multiplier above it.

**Daily totals hide the shape of the day.** Requests do not arrive evenly. The evening peak, the hourly cron burst, and the one-second spike within it are what saturate resources, and none of them is visible in a daily number.

**The read:write ratio is quoted as one number when it is many.** It differs by service, by tier, and by hour. The tracking API is 50:1 over a day, 340:1 at the evening peak, and the database behind the cache is write-heavy at 2 a.m.

**And the ratio is rarely used for what it is good for.** It is quoted in design reviews and then ignored, when it is the single best guide to whether a value should be computed on the read path or the write path.

## 76.3 Real World Analogy

A railway station's departures board.

A train's departure time changes rarely: a few times a day at most, when a delay is announced. The board is read constantly, by thousands of passengers every hour.

**One design computes the departure time when someone looks.** Each passenger who glances at the board triggers a phone call to the signal box to ask where the train is. A thousand passengers, a thousand calls, and the signal box cannot do its actual job.

**The other design computes it when it changes.** The signal box updates the board when a delay occurs. Passengers read the board for free, however many there are.

The ratio of glances to delays is the read:write ratio, and it tells you which design is right. If it is thousands to one, update on change. If every glance were followed by a change, which never happens with departure boards but does happen with some data, computing on read would be fine.

**And counting passengers is not counting glances.** A passenger waiting forty minutes looks at the board twenty times. Size the board by passengers and you are off by a factor of twenty, which is Section 76.1's error.

## 76.4 Simple Explanation

**QPS, queries per second, is the rate at which a component receives requests.** It is always measured at a boundary: the load balancer, a service, a cache, a database, a third-party API.

**Getting it right needs three numbers, not one:**

```
VOLUME       how many per day          from business drivers (Chapter 75)
SHAPE        peak over average         from the daily curve and the bursts in it
BOUNDARY     which component counts    multiply through every hop above it
```

**The read:write ratio is reads divided by writes at the same boundary, over the same window.**

```
READ-HEAVY (100:1 and up)      cache, replicate, precompute on write, CDN
MODERATE (10:1)                cache the hot set, index carefully
BALANCED (around 1:1)          optimise both paths; keep writes cheap
WRITE-HEAVY (1:10 and below)   append-only, batch, few indexes, LSM storage,
                               derive read views asynchronously
```

**The most useful thing the ratio tells you:**

```
If a value is READ far more often than it CHANGES,
compute it when it changes and store the answer.

ETA:  reads 12,000/s, changes ~35/s  ->  340:1  ->  compute on write.
```

## 76.5 Technical Deep Dive

### 76.5.1 From a daily count to queries per second

The conversion is one division, and the shortcut is worth knowing:

```
average QPS = count per day / 86,400

shortcut:   1 million / day  ~ 12 / s
            divide by 10^5 for a quick figure, then add ~15%
```

| Per day | Average per second | Tracking platform example |
|---|---|---|
| 250,000 | ~3 | Shipments booked |
| 2,500,000 | ~29 | Tracking page views |
| 5,000,000 | ~58 | Scan events |
| 5,250,000 | ~61 | All writes (scans plus bookings) |
| 62,500,000 | ~720 | Consumer API requests |
| 192,000,000 | ~2,200 | Integration polls |
| 260,000,000 | ~3,000 | All tracking API requests |

**The table already contains Section 76.1's error.** The ETA team used row two. The ETA service received row seven.

### 76.5.2 From average to peak

**Three methods, in increasing order of accuracy.**

**Method 1: a peak factor.** Multiply the average by a typical peak-to-average ratio. Consumer-facing systems commonly see 2x to 4x on a daily cycle; the tracking platform measured 4x. Quick, and wrong whenever your traffic shape is unusual.

**Method 2: the busiest hour's share, then the burst within it.** This is the one to use when you have, or can estimate, a daily profile. The tracking platform's hourly shares:

```
HOUR    SHARE   req/s          HOUR    SHARE   req/s
00-05   1.5%    ~1,100 each    17      6%      ~4,300
06-08   3%      ~2,200 each    18      9%      ~6,500
09-16   5%      ~3,600 each    19      12%     ~8,700   <- busiest hour
                               20      8%      ~5,800
                               21      4%      ~2,900
                               22-23   1.5%    ~1,100 each
```

```
Busiest hour average:   0.12 x 260 M / 3,600 s       = ~8,700 req/s
Burst within the hour:  integrations polling at :00 and :30
                        measured 1.4x the hourly average
Peak:                   8,700 x 1.4                   = ~12,000 req/s
```

**Method 3: measure the per-second distribution.** Take per-second request counts over a month and use a high percentile, such as the 99.9th, as the planning peak. This captures bursts the other two methods cannot see.

**Averaging windows hide bursts, and the window is chosen by whoever configured the dashboard:**

```
SAME 60 SECONDS AT 19:00, three ways to report it

1-minute average:        ~8,700 req/s     <- the dashboard
peak 1-second:           ~12,000 req/s    <- what the thread pool felt
peak 100-millisecond:    ~1,700 in 100 ms <- 17,000 req/s equivalent,
                                             what the connection pool felt
```

**Size for the window over which the resource can absorb a burst.** A queue with 5 seconds of buffer can be sized on 5-second peaks. A connection pool with no queue must be sized on sub-second peaks.

**And peaks differ by direction.** Reads and writes do not peak together on this platform:

```
                      READS (API)      WRITES (scans + bookings)
Evening peak, 19:00   ~12,000 /s       ~35 /s     (daytime delivery scans)
Night sort, 02:00     ~1,100 /s        ~300 /s    (sort centres at full speed)
```

The night write peak comes from the sort window: 60 percent of the day's 5 million scans happen in the 8 hours from 22:00 to 06:00, which is about 104 per second on average, and trucks unloading in waves plus scanners syncing in batches push the busiest seconds to about 3x that.

### 76.5.3 QPS at each boundary

**The same user action produces a different QPS at every component it passes through.** Counting at the wrong boundary is the commonest estimation error in design reviews.

```
ONE CONSUMER PAGE VIEW, followed down

Browser                      1 page view
CDN                          1 HTML + ~12 static assets (mostly cache hits)
API (tracking)               ~25 requests over 5 minutes
                               4 on load: status, events, eta, branding
                               2 every 30 s while open, for ~5 min
L1 in-process cache          25 lookups, ~40% hit
Redis                        ~15 GETs
Database                     ~2.5 queries (10% overall miss)
ETA service (Section 76.1)   25 calls   <- the coupling nobody estimated
Routing provider             50 calls
```

**And the whole platform at the evening peak, by boundary:**

| Boundary | QPS at 19:00 peak | Derived from |
|---|---|---|
| Tracking API | 12,000 | Section 76.5.2 |
| L1 in-process caches (all instances) | 12,000 lookups | Every request checks L1 |
| Redis | 7,200 GETs | 60% pass through L1 |
| Read replicas | 1,200 queries | 10% overall miss |
| Primary database | ~35 writes x 3 statements | Insert scan, update shipment, insert outbox row |
| Kafka | ~35 messages | One per scan |
| ETA service, computed on read | 12,000 | Every tracking request |
| ETA service, computed on write | ~10 | Only scans that change the leg |
| Routing provider, on read | 24,000 | 2 calls per ETA |
| Routing provider, on write | ~20 | 2 calls per recompute |

**Every row is a different number for the "same" traffic.** A design review that asks "what is the QPS?" without asking "at which component?" will get the first row and size the eighth.

### 76.5.4 Amplification: fan-out, N+1, and retries

**The QPS at a tier is the QPS above it times the amplification of the hop between.** Three kinds of amplification account for almost every surprise.

**Fan-out:** one request calls several things.

```
GET /shipments/{code}   ->  shipment + events + eta + branding
                            = 4 downstream reads per request
```

**N+1 queries:** a list endpoint that queries once per item.

```java
// 1 query for the list, then 1 per shipment: 51 queries for a page of 50.
// At 200 list requests/s that is 10,200 queries/s from a 200 req/s endpoint.
List<Shipment> page = shipmentRepo.findByCustomerId(customerId, PageRequest.of(0, 50));
for (Shipment s : page) {
    s.setLatestEvent(scanEventRepo.findTopByShipmentIdOrderByScannedAtDesc(s.getId()));
}

// Fixed: one query for the page, one batched query for its latest events.
List<Long> ids = page.stream().map(Shipment::getId).toList();
Map<Long, ScanEvent> latest = scanEventRepo.findLatestForShipments(ids);  // 2 queries total
```

**Retries:** a failing dependency receives more traffic exactly when it can least absorb it.

```
attempts per call with up to r retries, when every attempt fails:  1 + r

Section 76.1:  24,000 provider calls/s x (1 + 3) = up to 96,000 attempts/s
               against a cap of 250/s
```

**Amplifications multiply, so write the chain out:**

```
QPS(provider) = QPS(API) x calls(ETA per request) x calls(provider per ETA)
                         x attempts(per call under failure)

Section 76.1 estimate:   116 x 1 x 2 x 1   =       232 /s   (counted page views)
Launch evening reality:  12,000 x 1 x 2 x 4 = up to 96,000 /s
```

**A factor of four hundred, from a sheet with no wrong numbers on it.** Each figure was right for the boundary it described; it was multiplied into the wrong boundary. Chapter 61's retry budgets and Chapter 60's circuit breaker bound the last factor; only estimating at the right boundary bounds the others.

### 76.5.5 The read:write ratio, measured properly

**Definition: reads divided by writes, at one boundary, over one window.** All three parts matter.

**Over a day, at the tracking API:**

```
reads:   260,000,000 / day   = ~3,000 /s
writes:    5,250,000 / day   = ~61 /s
ratio:   ~50:1                                  (Chapter 6 measured 50:1)
```

**At different hours, at the same boundary:**

```
19:00   12,000 reads/s : 35 writes/s    = ~340:1
02:00    1,100 reads/s : 300 writes/s   = ~3.7:1
```

**At different tiers, at the same hour:**

```
                       19:00 (evening)         02:00 (night sort)
API                    12,000 : 35   340:1     1,100 : 300    3.7:1
Database (after cache) 1,200 : 35     34:1       110 : 300    1:2.7  <- WRITE-heavy
scan_events table      reads only on misses;  written on every scan
```

**Behind the cache, at 2 a.m., the database does nearly three times as many writes as reads.** A design that tuned the database purely for reads, because "the system is 50:1 read-heavy", would put eight indexes on `scan_events` and discover at the night sort that every insert pays for all eight (Chapter 77 shows what that does to storage, too).

**Per entity, the ratio can be extreme:**

| Value | Reads per second | Changes per second | Ratio | Implication |
|---|---|---|---|---|
| Shipment status | ~12,000 (peak) | ~35 | ~340:1 | Cache, invalidate on scan |
| ETA | ~12,000 (peak) | ~10 to 35 | ~340:1 or more | Compute on write |
| Warehouse name | thousands | a few per year | effectively infinite | Load at startup, cache forever |
| Scan event history | ~1,200 (misses) | ~35 to 300 | ~4:1 to 1:4 | Append-only; index only what is queried |
| Rate-limit counter (Chapter 62) | 1 per request | 1 per request | 1:1 | In-memory store, atomic ops |

### 76.5.6 What the ratio decides

**Rule: if a value is read far more often than it changes, compute it when it changes.** Section 76.1, done properly:

```
COMPUTE ON READ (launch)                  COMPUTE ON WRITE (fix)
trigger:  every tracking request          trigger: a scan that changes the leg
rate:     12,000/s at evening peak        rate:    night peak 300 scans/s,
                                                    ~30% change the leg = ~90/s
provider: 24,000 calls/s                  provider: ~180 calls/s  (cap 250)
latency:  provider on the read path       latency: zero added to reads
staleness: none                           staleness: until the next scan,
                                                     which is when it can change
```

```java
// The ETA is recomputed when something that affects it happens,
// and stored with the shipment. Reads never call the provider.
@KafkaListener(topics = "scan-events", groupId = "eta-recompute")
public void onScan(ScanEvent event) {
    Shipment shipment = shipments.findById(event.shipmentId()).orElseThrow();

    // Most scans (pack, label, sort-in) do not change the route leg.
    if (!legChanged(shipment, event)) return;

    Eta eta = routing.estimate(shipment.currentLeg(), shipment.remainingRoute());
    shipments.updateEta(shipment.id(), eta);            // durable
    trackingCache.evict(shipment.trackingCode());       // next read rebuilds
}

// The read path: no provider, no extra service call.
public TrackingView track(String code) {
    return trackingCache.get(code, () -> TrackingView.from(shipments.byCode(code)));
}
```

**The general mapping from ratio to design:**

| Ratio at the boundary | Do | Avoid |
|---|---|---|
| Very read-heavy (100:1 and up) | Cache; read replicas (Chapter 47); denormalise; precompute; CDN for public reads | Recomputing per read; synchronous fan-out on the read path |
| Read-heavy (10:1) | Cache the hot set; index for the read queries | Indexes nobody reads |
| Balanced | Keep both paths simple; batch where possible | Heavy indexing; read-time joins on hot paths |
| Write-heavy (1:10 and below) | Append-only logs; batching; LSM storage such as Cassandra or RocksDB (Chapter 38); derive read views asynchronously (Chapter 57) | Many secondary indexes; synchronous read-model updates; per-write fsync without batching |

**Fan-out on write versus fan-out on read** is the same decision at larger scale. Chapter 105's timelines precompute each follower's feed when a post is written, because timelines are read far more often than posts are written, and switch to read-time merging for accounts with millions of followers, where the write fan-out would be enormous.

### 76.5.7 QPS per partition and per key

**A system's total QPS can be comfortable while one partition is saturated.** Divide by partitions only when the key spreads load evenly.

```
Kafka scan-events topic, night peak 300 msgs/s, 12 partitions

keyed by shipment_id:   300 / 12           = ~25 /s per partition   even
keyed by merchant_id:   national retailer is 61% of volume (Chapter 9)
                        0.61 x 300          = ~183 /s on one partition
                        the other 11 share 117 /s
```

**Per-key QPS matters for caches and locks.** If one shipment is polled by three integrations every 30 seconds and viewed by a support team, its key sees a few requests per second, which is nothing. A single key holding a shared value read on every request, such as a network-status summary, sees the full 12,000 per second on one Redis shard. Chapter 79 shows what that does to the shard's network.

**The planning question is always: what is the QPS of the busiest partition, and of the busiest key, at peak?**

### 76.5.8 Measuring QPS and the ratio in production

Spring Boot with Micrometer already records a request counter per endpoint. The queries that turn it into the numbers in this chapter:

```promql
# Average QPS over the last minute, per endpoint
sum by (uri) (rate(http_server_requests_seconds_count{job="tracking-api"}[1m]))

# The busiest minute of the last day
max_over_time(
  sum(rate(http_server_requests_seconds_count{job="tracking-api"}[1m]))[1d:1m]
)

# Read:write ratio at the API boundary, over 5 minutes
  sum(rate(http_server_requests_seconds_count{job="tracking-api", method="GET"}[5m]))
/ sum(rate(http_server_requests_seconds_count{job="tracking-api", method=~"POST|PUT|PATCH|DELETE"}[5m]))

# Amplification: connection checkouts per API request (a proxy for queries)
  sum(rate(hikaricp_connections_usage_seconds_count{job="tracking-api"}[5m]))
/ sum(rate(http_server_requests_seconds_count{job="tracking-api"}[5m]))
```

**A scrape interval of 15 or 30 seconds cannot show one-second peaks.** For per-second distributions, count at the load balancer from access logs, or keep a per-second counter in the service and export its maximum:

```java
// Records the busiest second in each scrape interval, so dashboards
// show the burst the thread pool felt, not the average that hid it.
@Component
public class PeakPerSecond {
    private final AtomicLong currentSecond = new AtomicLong();
    private final AtomicInteger countThisSecond = new AtomicInteger();
    private final AtomicInteger maxSinceScrape = new AtomicInteger();

    public PeakPerSecond(MeterRegistry registry) {
        Gauge.builder("http.requests.peak_per_second", maxSinceScrape,
                      m -> m.getAndSet(0)).register(registry);
    }

    public void record() {
        long sec = System.currentTimeMillis() / 1000;
        if (currentSecond.getAndSet(sec) != sec) countThisSecond.set(0);
        int n = countThisSecond.incrementAndGet();
        maxSinceScrape.accumulateAndGet(n, Math::max);
    }
}
```

**Measure the ratio per tier and per hour, and put it in the design document alongside the daily figure.** The daily figure is the one people quote; the per-tier, per-hour figures are the ones that size things.

## 76.6 Architecture Diagram

```mermaid
graph TB
    U[2.5M page views/day<br/>= 29/s: the WRONG boundary] --> API
    I[400 integrations<br/>192M polls/day] --> API
    API[Tracking API<br/>3,000/s avg, 12,000/s peak<br/>reads:writes 340:1 at 19:00] --> L1[L1 caches<br/>12,000 lookups/s]
    L1 -->|60% pass| R[Redis<br/>7,200 GET/s]
    R -->|10% overall miss| DB[(Replicas<br/>1,200 queries/s)]
    S[Scanners<br/>night peak 300/s] --> K[Kafka scan-events<br/>key: shipment_id<br/>~25/s per partition]
    K --> P[(Primary<br/>3 statements per scan)]
    K --> E[ETA recompute<br/>~90/s at night peak<br/>only when the leg changes]
    E --> RP[Routing provider<br/>~180 calls/s, cap 250]
    E -.->|store ETA, evict cache| R
    X[Launch design:<br/>ETA on read = 12,000/s<br/>provider 24,000/s] -.->|replaced by| E
```

```
  READ PATH (evening peak)                    WRITE PATH (night peak)

  page views 29/s  <- not what the API sees   scanners 300 scans/s
  integrations + consumers                          |
        |                                     Kafka, keyed by shipment_id
  TRACKING API   12,000/s                     (~25/s per partition; keyed by
        |          reads:writes ~340:1         merchant it would be 183/s on one)
  L1 caches      12,000 lookups/s                   |
        | 60% pass                            primary DB: 3 statements per scan
  REDIS           7,200 GET/s                       |
        | 10% overall miss                    ETA recompute: only when the leg
  REPLICAS        1,200 queries/s             changes (~30%) = ~90/s
                                                    |
  at 02:00 the DB behind the cache is         routing provider ~180/s (cap 250)
  WRITE-heavy: 110 reads vs 300 writes
                                              ETA stored with the shipment;
  ETA ON READ (launch): 12,000/s to ETA,      cache evicted; reads never call
  24,000/s to the provider, x4 on retry       the provider
```

## 76.7 Request Flow

The launch evening, with the multipliers at each hop.

```mermaid
sequenceDiagram
    participant C as Callers (12,000 req/s)
    participant API as Tracking API
    participant ETA as ETA service (sized 200/s)
    participant P as Routing provider (cap 250/s)

    C->>API: 12,000 req/s (75% integration polls)
    API->>ETA: 12,000 req/s (1 per request, synchronous)
    Note over ETA: estimate was 116/s at peak:<br/>it counted page views, not requests
    ETA->>P: 24,000 calls/s (2 per ETA)
    P-->>ETA: 429 Too Many Requests
    ETA->>P: retry x3 -> up to 96,000 attempts/s
    Note over ETA: threads exhausted waiting on the provider
    API->>ETA: waits up to 2 s per request
    Note over API: tracking threads blocked:<br/>p99 180 ms -> 9 s, 38% errors
    API-->>C: errors for 2 hours

    Note over C,P: AFTER: ETA computed on write
    C->>API: 12,000 req/s
    API-->>C: ETA read from the cached shipment, no call out
    Note over ETA,P: ~90 recomputes/s at the night peak,<br/>~180 provider calls/s, under the cap
```

1. **The estimate counted page views,** a unit the ETA service never receives.
2. **The real boundary saw every API request,** three quarters of them from machines.
3. **Each hop multiplied:** two provider calls per ETA, four attempts per call under failure.
4. **The synchronous coupling** let the ETA failure consume the tracking API's threads (Chapter 60).
5. **The fix used the read:write ratio,** moving the computation to the path that runs about 340 times less often.

## 76.8 Internal Components

The parts of a QPS and ratio estimate, and how each goes wrong.

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Daily volume | Starting count | From the wrong unit (page views, users) | Count what the boundary receives |
| Daily profile | Hourly shape | Assumed flat | Busiest hour's share from data |
| Burst factor | Peaks within the hour | Hidden by 1-minute averages | Per-second distribution, high percentile |
| Boundary | Where QPS is counted | Front-door QPS used for a deep tier | Write the QPS per component |
| Fan-out | Calls per request | Undocumented coupling | Map every downstream call per endpoint |
| N+1 | Queries per list item | 51 queries for a page of 50 | Batch queries; measure queries per request |
| Retry factor | Attempts under failure | Multiplies load on the failing component | Retry budgets (Chapter 61), circuit breakers (Chapter 60) |
| Read:write ratio | Where work belongs | One daily figure applied everywhere | Per tier, per hour, per entity |
| Change rate | How often a value can change | Ignored, so values are recomputed per read | Compute on write when reads far exceed changes |
| Partition QPS | Load on the busiest shard | Total divided evenly when the key is skewed | Busiest partition at peak |
| Key QPS | Load on the busiest key | One shared key on every request | Local caching of shared values |
| Measurement | Ground truth | Scrape interval coarser than the burst | Per-second peaks exported explicitly |

## 76.9 Production Example

**Martin Kleppmann's *Designing Data-Intensive Applications*** opens its discussion of load with Twitter's published figures from 2012: posting tweets averaged several thousand requests per second with peaks above ten thousand, while home timeline reads ran at hundreds of thousands per second. The read:write ratio, combined with the fan-out of each tweet to followers, is what drove Twitter to precompute timelines on write, with a hybrid for accounts with very large follower counts. It is Section 76.5.6 at internet scale, and Chapter 105 works through it.

**Twitter's engineering blog** described a record of over 140,000 tweets per second during a television broadcast in Japan in 2013, against a typical rate of a few thousand per second, and the re-architecture that allowed the system to absorb it without degrading. A 25x burst over the typical rate is why Section 76.5.2 insists on measured per-second peaks rather than a standard multiplier.

**Meta's TAO paper** (USENIX ATC 2013) describes a social graph store whose workload is overwhelmingly reads, with writes a small fraction of a percent of operations. The design follows the ratio: a large, geographically distributed caching layer serves reads, with writes going through to a single leader per shard and invalidations propagated outward. The read:write ratio is the design rationale, stated explicitly.

**Amazon DynamoDB's capacity units** make QPS and item size directly billable, which is a useful discipline even if you never use DynamoDB. A read capacity unit is one strongly consistent read per second of an item up to 4 KB, or two eventually consistent reads; a write capacity unit is one write per second of up to 1 KB. The tracking platform's 1,200 miss reads per second of 1.2 KB items would need 1,200 read units strongly consistent or 600 eventually consistent, and 300 writes per second of 0.6 KB scan events would need 300 write units. Expressing load this way forces the estimate to include item size and consistency, which a bare QPS hides.

## 76.10 Advantages

- **Estimates at the right boundary** catch 100x errors before launch.
- **Peaks from the daily profile and bursts** size the components that actually saturate.
- **Writing the amplification chain** exposes coupling, N+1 queries, and retry storms on paper.
- **The read:write ratio per entity** tells you where to compute each value.
- **Per-tier, per-hour ratios** reveal write-heavy tiers hidden inside read-heavy systems.
- **Partition and key QPS** catch hot spots that totals hide.
- **Measured ratios** turn design debates into arithmetic.

## 76.11 Limitations

- **Amplification changes with every release,** so the chain must be remeasured.
- **Bursts below the metrics resolution** are invisible without special instrumentation.
- **Change rates are hard to know in advance** for new features.
- **Compute-on-write adds staleness** bounded by how often writes arrive.
- **Compute-on-write wastes work** for values nobody ever reads.
- **Machine callers behave differently** from people and are poorly captured by product analytics.
- **Ratios shift with product changes,** such as webhooks replacing polling.

## 76.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Compute on write | Read path cheap and fast; load scales with changes | Staleness; work for values never read; write-path complexity | Every read pays, at read QPS |
| Compute on read | Always fresh; no wasted work | Cost multiplied by the read rate | Staleness or write-path work |
| Cache on read, invalidate on write | Cheap reads, simple | Miss path still pays; invalidation correctness (Chapter 34) | Every read hits the source |
| Read replicas | Read capacity scales out | Replication lag; more instances | One node serves all reads |
| Fewer indexes on write-heavy tables | Cheaper inserts, less storage | Slower ad hoc queries | Every write pays for every index |
| Synchronous fan-out | Simple, fresh | Read QPS multiplied into every dependency | Async or precomputed data |
| Per-second peak sizing | Survives real bursts | More capacity than the 1-minute view suggests | Bursts exhaust pools invisibly |
| Retries | Recovers transient failures | Multiplies load on failing components | Transient errors reach callers |

The trade at the centre: **work done on the write path is paid once per change; work done on the read path is paid once per read.** When reads outnumber changes by hundreds to one, moving work to the write path is usually the largest single saving available, and the cost is a staleness window you can usually state and accept.

## 76.13 Common Mistakes

- **Counting page views, users, or sessions** when the component receives requests.
- **Sizing a deep tier from front-door QPS** without multiplying through the hops.
- **Using a daily average** for a component that fails at peak.
- **Trusting 1-minute averages** for pools that fail in sub-second bursts.
- **Quoting one read:write ratio** for every tier and every hour.
- **Recomputing values per read** that change far less often than they are read.
- **Ignoring machine callers,** which are frequently most of the traffic.
- **N+1 queries** turning a modest endpoint into thousands of queries per second.
- **Retries without budgets,** multiplying load on the component that is already failing.
- **Dividing total QPS by partition count** when the key is skewed.
- **A shared key read on every request,** concentrating the full QPS on one shard.
- **Synchronous calls added to a hot read path** without asking the callee's QPS.

## 76.14 Interview Questions

1. How do you convert a daily count into a peak QPS? What information do you need beyond the daily number?
2. A product manager says the page gets 2.5 million views a day. What QPS does the API see?
3. What is the read:write ratio of a system, and why is a single number misleading?
4. When should a derived value be computed on write instead of on read?
5. How do retries change the load on a failing dependency?
6. What is an N+1 query and how does it affect QPS estimates?
7. How do you find the QPS of the busiest partition?
8. Your metrics show a peak of 8,700 requests per second, but the connection pool is exhausting. Why might both be true?
9. Give an example of a write-heavy tier inside a read-heavy system.
10. How does the read:write ratio influence the choice of storage engine?

## 76.15 Production Best Practices

- **State the boundary with every QPS figure.** "12,000 req/s at the tracking API, 19:00 peak."
- **Derive peaks from the daily profile and measured bursts,** not a generic multiplier.
- **Write out the amplification chain** for every new dependency on a hot path.
- **Ask the caller's QPS before exposing a service** to a new caller.
- **Measure the read:write ratio per tier and per hour,** and record both in the design document.
- **Compute on write** when a value is read hundreds of times per change.
- **Keep write-heavy tables lean** on indexes, even in a read-heavy system.
- **Batch list queries** and track queries per request as a metric.
- **Budget retries** and break circuits on persistent failure.
- **Check partition and key distribution** at peak, not only the total.
- **Export per-second peaks** where pools or queues have little buffer.
- **Re-estimate after product changes** that alter caller behaviour, such as webhooks.

## 76.16 Summary

QPS is a property of a boundary, not of a feature. Section 76.1's ETA service was sized from tracking page views, 29 per second on average and about 116 at peak, and every number on the sheet was correct. The service actually received every tracking API request, 12,000 per second at the evening peak, because three quarters of tracking traffic is integration polling that no product analytics tool records and each consumer page view produces about 25 API requests. The estimate was right for one boundary and applied to another.

**Getting QPS right takes volume, shape, and boundary.** Volume comes from business drivers. Shape comes from the daily profile: the tracking platform's busiest hour carries 12 percent of the day, about 8,700 requests per second, and cron-aligned polling bursts lift the peak to 12,000. Sub-second bursts sit higher still, and a 1-minute dashboard average hides them from exactly the pools they exhaust. Boundary means multiplying through every hop: fan-out, N+1 queries, and retries each multiply the QPS seen below them, and Section 76.1's chain went from 232 provider calls per second on paper to as many as 96,000 under retry.

**The read:write ratio is not one number.** The tracking API is 50:1 over a day, 340:1 at the evening peak, and under 4:1 at 2 a.m.; the database behind the cache is write-heavy during the night sort, doing nearly three times as many writes as reads. A design tuned for "50:1 read-heavy" everywhere will overload the tier that is not.

**The ratio's most valuable use is deciding where work belongs.** A value read far more often than it changes should be computed when it changes. Recomputing the ETA on each scan that changes the route leg costs about 90 recomputes and 180 provider calls per second at the night peak, against 12,000 and 24,000 on the read path, and removes the provider from the latency of every read. Precomputed timelines, cached shipment views, and read models in CQRS are all the same decision: pay once per change, not once per read.

## 76.17 Quick Revision Notes

- **QPS belongs to a boundary.** Always say which component.
- **1 million per day ~ 12 per second.** 260M/day ~ 3,000/s.
- **Peak = busiest hour share x daily / 3,600 x burst factor.** Tracking: 0.12 x 260M / 3,600 x 1.4 ~ 12,000.
- **1-minute averages hide 1-second bursts.** Size pools on the burst.
- **Amplification multiplies:** fan-out x N+1 x retries (1 + r under failure).
- **Page views are not requests:** ~25 API requests per tracking page view; 75% of requests are polls.
- **Read:write is per tier, per hour, per entity.** API 50:1 daily, 340:1 at 19:00, 3.7:1 at 02:00; DB at 02:00 is 1:2.7.
- **Read far more than changed: compute on write.** ETA: 12,000/s on read vs ~90/s on write.
- **Write-heavy tables stay lean** on indexes, even in read-heavy systems.
- **Busiest partition and busiest key,** not the average.
- **DynamoDB units:** 1 RCU = 1 strong read/s up to 4 KB (or 2 eventual); 1 WCU = 1 write/s up to 1 KB.

## 76.18 Mini Quiz

1. 2.5 million page views a day, 25 API requests per page view. What is the average API QPS from page views, and why might the API's real QPS still be much higher?
2. The busiest hour carries 10 percent of 50 million daily requests and bursts within it are 1.5x. What is the planning peak?
3. A service retries up to twice. Its dependency starts failing every call. By what factor does load on the dependency rise?
4. Reads of a value run at 5,000 per second; the value changes 5 times per second. Where should it be computed, and what is the cost?
5. Why can the database behind a cache be write-heavy in a read-heavy system?
6. A Kafka topic carries 1,000 messages per second over 20 partitions, keyed by customer. One customer is 40 percent of traffic. What does the busiest partition receive?
7. Dashboards show 8,700 requests per second at the peak minute, yet a 200-connection pool with 10 ms queries is exhausted. How?

**Answers**

1. 2.5 million x 25 = 62.5 million requests a day, about 720 per second on average. The real QPS can be far higher because page views capture only browser traffic. Machine callers, such as integrations polling on a schedule, background jobs, and partner systems, never produce a page view and do not appear in product analytics. On the tracking platform they account for 192 million of the 260 million daily requests. The right way to estimate is from the boundary inward: list every caller of the API, estimate each caller's request rate, and sum, rather than starting from a product metric and hoping it covers everyone.

2. 10 percent of 50 million is 5 million requests in the busiest hour, which is 5,000,000 / 3,600, about 1,390 per second on average across that hour. A 1.5x burst factor makes the planning peak about 2,100 per second. Compare that with the naive daily average of about 580 per second, which understates the peak by a factor of 3.6, and with a generic 2x multiplier, which would give about 1,160 and still be too low. The busiest hour's share and the burst within it are what make the estimate fit this system's shape.

3. Up to three times. Each call makes one attempt plus up to two retries, and when every attempt fails all three are made, so the dependency receives three attempts for every original call, exactly when it is already unable to serve one. If the callers themselves are retried by their own callers, the factors multiply across layers, which is how retry storms arise. That is why retries need budgets, such as retrying only while retries are under 10 percent of traffic, and why a circuit breaker should stop calls entirely once failure is persistent (Chapters 60 and 61).

4. On write. The value is read 1,000 times for each time it changes, so computing it on read repeats identical work 999 times out of 1,000. Computing it when it changes costs 5 computations per second and makes every read a lookup of a stored result. The cost is staleness and write-path complexity: the stored value is only as fresh as the last change event, which is acceptable precisely because the value only changes when that event occurs. The other cost is computing values that nobody reads, which matters when most entities are never read; when reads outnumber changes 1,000 to 1 that cost is negligible.

5. Because the cache absorbs most reads and none of the writes. If 90 percent of reads are served from cache, the database receives only 10 percent of reads but 100 percent of writes, so the ratio behind the cache is ten times less read-heavy than at the API. Then add time of day: the tracking platform's writes peak during the night sort while reads are low, so at 2 a.m. the database receives about 110 reads and 300 writes per second. Tuning that tier as read-heavy, with many indexes, makes the night peak expensive, and only a per-tier, per-hour ratio reveals it.

6. The busiest customer's 40 percent, 400 messages per second, all hash to a single partition because they share a key. The other 600 per second are spread over the remaining partitions, roughly 30 per second each if evenly distributed (some of which may also land on the hot partition). The busiest partition therefore sees over 400 per second while the average is 50, an eight-fold imbalance. Consumers are assigned per partition, so that partition's consumer must process eight times the average, and adding partitions does not help, because a single key cannot be split. The fix is a key that spreads load, such as shipment id, with ordering preserved per shipment rather than per customer.

7. Because the minute average hides sub-second bursts. 8,700 per second over a minute is consistent with some 100 millisecond windows carrying 1,700 requests, an instantaneous rate of 17,000 per second. By Little's law, the connections needed equal the arrival rate times the hold time: at 17,000 per second with each query holding a connection for 10 milliseconds, that is 170 connections busy on average during the burst, and with queueing variance and slower queries some instants exceed 200. The pool exhausts in a window the dashboard cannot show. The fix is to measure per-second or finer peaks, and to size pools with a bounded queue and timeout rather than relying on the average.

## 76.19 Hands-on Exercise

**Part 1: count at every boundary.** Pick one user action in a system you know. Follow it down through every service, cache, database, and third party, and write the number of calls at each hop.

**Part 2: build the daily profile.** Export a week of hourly request counts. Compute each hour's share, find the busiest hour, and derive the peak with Method 2 of Section 76.5.2.

**Part 3: find the hidden burst.** Instrument a service with Section 76.5.8's per-second peak gauge. Compare the busiest second with the busiest minute's average over a week.

**Part 4: measure amplification.** Add a metric for database queries per request on each endpoint. Find the endpoint with the highest ratio and check it for N+1 queries.

**Part 5: break it with retries.** Make a stub dependency fail every call and drive the caller at a fixed rate with retries set to 0, 1, and 3. Record the attempts per second the stub receives in each case.

**Part 6: ratio per tier and per hour.** Compute the read:write ratio at the API, at the cache, and at the database, for the busiest read hour and the busiest write hour. Find any tier that is write-heavy.

**Part 7: move work to the write path.** Find a derived value computed on read. Measure its reads per second and its change rate. Reimplement it as compute on write, then compare CPU and latency.

**Part 8: find the hot partition.** For a keyed topic or sharded table, compute per-partition rates at peak. Report the ratio of busiest to average.

## 76.20 Further Reading

- Martin Kleppmann, *Designing Data-Intensive Applications*, Chapter 1, for load parameters and the Twitter fan-out example.
- Raffi Krikorian, "Timelines at Scale," QCon San Francisco 2012, for Twitter's read:write ratio and fan-out on write.
- The Twitter engineering blog post "New Tweets per second record, and how!" (2013), for a measured event peak and how the system absorbed it.
- Bronson et al., "TAO: Facebook's Distributed Data Store for the Social Graph," USENIX ATC 2013.
- Amazon DynamoDB documentation on read and write capacity units, for capacity expressed as QPS times item size.
- The Prometheus documentation on `rate`, `irate`, and subqueries, for what a given window can and cannot show.
- Chapter 7 for Little's law and queueing, Chapter 33 for caching, Chapter 57 for CQRS read models, Chapters 60 and 61 for limiting retry amplification, Chapter 75 for the running estimate, and Chapter 105 for fan-out on write at scale.

---

**Next chapter: Chapter 77, Storage and Database Sizing.** Why a scan event that is 200 bytes on paper occupies 600 on disk, how growth and retention turn daily volumes into terabytes, and how to tell from the numbers when a single database is enough and when it is not.
