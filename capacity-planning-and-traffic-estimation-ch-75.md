# Chapter 75: Capacity Planning and Traffic Estimation

## 75.1 Problem Statement

The tracking platform's peak-season capacity plan was written in October. It was one line long:

```
Peak today: 12,000 req/s. Growth: 2x. Provision for 24,000 req/s.
```

Every tier was doubled. API instances went from 60 to 120. Read replicas went from 2 to 4. Redis was left alone, because its dashboard showed 40 percent memory headroom.

On the Monday after Black Friday the plan met reality.

**The front door received 40,000 requests per second, 3.3 times October's peak.** Shipment volume for the week ran at 2.4 times a normal October week, and a storm across the north delayed deliveries, so each shipment was looked up 1.4 times as often as usual. 12,000 x 2.4 x 1.4 = 40,320.

**The API fleet coped.** 120 instances at 3 milliseconds of CPU per request can serve about 80,000 requests per second flat out, so 40,000 ran them at half their CPU.

**The database did not, and its traffic rose fifteen times, not 3.3.** Redis held 6 GB, enough for October's 4 million actively tracked shipments. In peak week 9.6 million shipments were active. The cache held fewer than half of them, the hit ratio fell from 90 percent to 55 percent, and misses went from 1,200 per second to 18,000. Four replicas could serve about 10,000.

**Tracking was down or degraded for 3 hours and 20 minutes on the busiest evening of the year.** Integrations that timed out retried (Chapter 61), which added load to a database that was already the bottleneck, and the customer service queue tripled.

**The plan multiplied one number by one factor. Capacity is a chain of multiplications, and the links do not scale together.** The front door scales linearly with traffic. The cache hit ratio is a non-linear function of working set against memory. The database receives the misses, so it felt the 3.3x traffic increase multiplied by a 4.5x increase in miss ratio.

**Traffic tripled. Database load went up fifteen times. Nobody had estimated the second number, because the plan never followed the traffic past the front door.**

## 75.2 Why This Problem Exists

**Capacity is bought ahead of demand.** An instance takes minutes to add, a read replica hours, a resharding project months. Whatever you need on the peak evening has to be decided weeks or months earlier, from an estimate, because a measurement of that evening does not exist yet.

**Demand arrives as a chain.** Customers ship parcels, parcels generate scans, people and machines look the parcels up, each lookup is several requests, each request is a cache read, and some fraction become database queries. Every link is a multiplier, and an error in any one of them carries through to the end.

**The multipliers are not all constant.** Requests per page view is roughly fixed. Cache hit ratio depends on whether the working set fits in memory, which means it is stable until it suddenly is not. Queueing delay is flat until utilisation nears the knee of Chapter 7's curve and then rises steeply. Planning with linear scaling on a non-linear component is how 3.3x becomes 15x.

**Growth has more than one component.** There is a long-term trend, a seasonal cycle, and one-off events, and they multiply. A plan that applies only the trend, or adds the factors instead of multiplying them, is wrong by the factor it left out.

**Averages hide the number that matters.** Systems fail at peak, the peak is several times the average, and the ratio between them is itself a forecast.

**And nobody owns the estimate after it is written.** A capacity plan made once and never compared against what actually happened cannot improve, so the same wrong multiplier is used again next year.

## 75.3 Real World Analogy

A caterer planning a wedding.

The client says 200 guests. A careless caterer orders food for 200 and stops there.

A good caterer follows the guests through the evening. 200 guests at three courses is 600 plates. The dishwasher clears 120 plates per cycle at 20 minutes a cycle, so plates must be washed between courses or there will not be enough. The bar on a hot July evening serves twice what it serves in March. The canapés go out in a burst when the doors open, not spread across the hour.

Then the client says the guest list has grown to 300 and it might rain.

**The kitchen scales with the guest count. The dishwasher does not scale at all: it has a fixed cycle, and at 900 plates it becomes the bottleneck nobody planned for.** Rain moves the drinks reception indoors into a room that holds 150, so the event does not just get bigger, it changes shape.

**And the marquee had to be booked four months ago.** That is lead time. The caterer cannot wait to see how many people turn up.

Capacity planning is the same discipline: start from the people, follow them through every station, find the station that saturates first, and order what you need before you can see the crowd.

## 75.4 Simple Explanation

**Traffic estimation turns business numbers into load at each component. Capacity planning turns that load into what to provision, and when.**

The whole method is one chain:

```
BUSINESS DRIVERS        shipments/day, active shipments, customers
   x ACTIONS PER DRIVER  polls per shipment, page views per shipment
   = REQUESTS PER DAY    -> per second (divide by ~10^5) -> peak (x peak factor)
   x TIER MULTIPLIERS    cache miss ratio, queries per request, fan-out
   = LOAD PER TIER       req/s at the API, ops/s at Redis, queries/s at the DB
   / CAPACITY PER UNIT   measured by load test, at a safe utilisation
   = UNITS NEEDED        instances, replicas, shards
   x REDUNDANCY          survive a zone, survive a deploy
   = WHAT TO PROVISION
   x GROWTH              trend x season x event, over the lead time
   = WHAT TO PROVISION BY WHEN
```

**Six rules that make the chain trustworthy:**

```
1. WRITE EVERY ASSUMPTION DOWN      so it can be challenged and checked later
2. ROUND HARD                       one or two significant figures; 2x errors
                                    rarely change a design, 100x errors always do
3. KEEP THE UNITS                   req/s, not "12,000"; bytes vs bits (Ch 79)
4. PLAN FOR PEAK, NOT AVERAGE       systems fail at peak
5. FOLLOW THE LOAD TO THE BOTTOM    the database, not the load balancer, broke
6. CALIBRATE AGAINST A MEASUREMENT  if the estimate reproduces today's measured
                                    peak, trust its forecast more
```

**What Section 75.1's plan was missing, in one picture:**

```
                    OCTOBER          PEAK WEEK         RATIO
front door          12,000 req/s     40,000 req/s      3.3x   <- planned 2x
active shipments    4.0 M            9.6 M             2.4x
cache holds         4.4 M entries    4.4 M entries     1.0x   <- not resized
hit ratio           90 %             55 %
DB queries          1,200 /s         18,000 /s         15x    <- never estimated
DB capacity         5,000 /s         10,000 /s         2.0x   <- planned 2x
```

## 75.5 Technical Deep Dive

### 75.5.1 Numbers worth carrying in your head

Estimation is fast only if the conversions are automatic.

```
TIME
  1 day    = 86,400 s       ~ 10^5 s    (rounding up the denominator
                                          makes rates ~15% low; correct
                                          for it or use 86,400 when close)
  1 month  ~ 2.6 million s
  1 year   ~ 31.5 million s ~ 3 x 10^7

RATES (per day -> average per second)
  1 million / day     ~ 12 / s
  10 million / day    ~ 116 / s
  100 million / day   ~ 1,160 / s
  1 billion / day     ~ 11,600 / s

SIZES
  1 KB x 1 million  = 1 GB
  1 KB x 1 billion  = 1 TB
  2^10 ~ 10^3   2^20 ~ 10^6   2^30 ~ 10^9   2^40 ~ 10^12
```

**Per-unit capacity as orders of magnitude**, useful for a first pass and never a substitute for a load test:

| Unit | Rough capacity | What moves it |
|---|---|---|
| Redis node, simple GET/SET | ~10^5 ops/s | Value size, pipelining, network (Chapter 79) |
| Relational database, indexed point read | ~10^3 to 10^4 queries/s per node | Whether the hot set is in memory (Chapter 78) |
| Stateless JSON API, per vCPU | ~10^2 to 10^3 req/s | Serialisation, auth, logging overhead |
| Kafka partition, appends | ~10^4 to 10^5 msgs/s | Message size, batching, acks |
| Spinning disk random reads | ~10^2 IOPS | Seek time |
| NVMe SSD random reads | ~10^5 IOPS | Queue depth |

**The latency numbers in Chapter 7 and the conversions above are enough for every estimate in Part 2.** Everything else is a multiplier you derive or measure for your own system.

### 75.5.2 Worked example 1: traffic from business drivers

The tracking platform, estimated from scratch, as if nothing had been measured. This sheet is the running estimate for all of Part 2; Chapters 76 to 79 reuse its numbers.

**Step 1: the drivers.**

```
Shipments booked:            250,000 / day     (~90 million / year)
Scan events per shipment:    20                 (pick, pack, sort, load,
                                                 hub in/out, out for delivery...)
Days a shipment is tracked:  16                 (about 4 in transit,
                                                 12 after delivery)
Active (tracked) shipments:  250,000 x 16     = 4,000,000
API customer organisations:  400
```

**The active count is the driver that matters for reads, not the daily count.** Nobody looks up a shipment once; it is looked up repeatedly for as long as anyone cares about it.

**Step 2: actions per active shipment per day.**

```
Integration polling:  customers' systems poll every 30 min      48 / day
Consumer tracking:    ~10 page views over 16 days = 0.6 / day
                      x ~25 API requests per page view
                        (4 on load, then 2 every 30 s while open,
                         open ~5 min)                           ~16 / day
Internal:             customer service, ops dashboards          ~1 / day
                                                                ---------
                                                                ~65 / day
```

**Step 3: requests per day and per second.**

```
4,000,000 active x 65 = 260,000,000 requests / day
260,000,000 / 86,400  = ~3,000 req/s average
```

**Step 4: the peak.** The busiest hour, in the evening, carries about 12 percent of the day's requests. Within that hour, integrations whose cron jobs fire on the hour and half hour add bursts of about 1.4x over the hourly average.

```
Busiest hour:   0.12 x 260 M / 3,600 s = ~8,700 req/s
Within-hour:    8,700 x 1.4            = ~12,000 req/s peak
Peak / average: 12,000 / 3,000         = 4x
```

**Step 5: calibrate.** Chapter 6's spec sheet records a measured average of 3,000 and a measured evening peak of 12,000, four times the average. **The estimate reproduces both, so its other outputs deserve more trust than a guess would.** If it had come out at 1,000 or 40,000, one of the multipliers would be wrong, and finding which is the most useful thing the estimate could tell you.

**Step 6: writes, for the read:write ratio.**

```
Scan events:    250,000 x 20   = 5,000,000 / day
Bookings:                         250,000 / day
Total writes:                   5,250,000 / day  = ~61 / s average
Read:write:     3,000 / 61     = ~50:1           (Chapter 6 measured 50:1)
```

**Step 7: the finding.** 192 million of the 260 million daily reads are integration polls. A shipment receives about 1.25 scans per day while active (20 over 16 days) and is polled 48 times, so **roughly 97 percent of polls return exactly what the previous poll returned.** Three quarters of the platform's read load is machines asking a question whose answer has not changed. That is the largest lever in any plan for this system, and it only appears because the estimate was built from drivers rather than from the total.

### 75.5.3 Worked example 2: following the load through the tiers

The front-door number tells you nothing about the database until you multiply it through.

```
TIER          FORMULA                               NORMAL PEAK
API           12,000 req/s                          12,000 req/s
L1 (in-proc)  hit 40% -> passes 60%                 7,200 req/s to Redis
Redis         overall hit ratio 90% (planning)      
Database      12,000 x (1 - 0.90) x 1 query/miss    1,200 queries/s
Writes        night sort window peak                ~300 writes/s
Kafka         one message per scan                  ~300 msgs/s
```

**Converting load to units needs a measured per-unit capacity.** For the tracking platform:

```
API:  3 ms of CPU per request (measured, Chapter 78)
      12,000 x 0.003 s     = 36 cores busy at peak
      target 50% CPU       = 72 vCPU = 36 instances of 2 vCPU
      survive losing 1 of 3 zones:  36 x 3/2 = 54
      rolling-deploy surge and noisy neighbours: ~10%  -> 60 instances

DB:   one tracking query on a miss = shipment row + last 20 events,
      ~2 ms of database CPU; measured ceiling per replica ~2,500/s
      1,200 / 2,500        = 0.5 replicas -> 1, plus 1 for failure = 2
```

**Sixty API instances and two replicas is what the platform runs** (Chapter 62's limiter was spread over exactly those sixty instances). The estimate reproduces the fleet, which is the second calibration.

**Now apply peak week to every link, not just the first:**

| Tier | Normal peak | Peak week | Ratio | Provisioned by the plan | Result |
|---|---|---|---|---|---|
| Front door | 12,000/s | 40,000/s | 3.3x | 24,000/s (autoscaled to more) | OK |
| API CPU | 36 cores | 120 cores | 3.3x | 240 vCPU | OK at 50% |
| Active shipments | 4.0 M | 9.6 M | 2.4x | not considered | |
| Redis hit ratio | 90% | 55% | | Redis not resized | Collapse |
| DB queries | 1,200/s | 18,000/s | **15x** | 10,000/s capacity | **Saturated** |

**The general rule: load at a tier behind a cache is front-door load x (1 - hit ratio).** That makes the miss ratio a multiplier with very high leverage:

```
hit ratio   miss ratio   DB load per 1,000 req/s
  95%          5%              50
  90%         10%             100
  80%         20%             200
  55%         45%             450
```

**Going from 90 to 80 percent sounds like a small decline. It doubles the database's load.** Any plan that grows traffic must also check that the hit ratio survives, which means checking the working set against cache memory (Chapter 78).

### 75.5.4 Growth estimation

**Growth has three components, and they multiply:**

```
forecast(t) = baseline x trend(t) x season(t) x event(t)
```

**Trend.** The long-run rate, fitted from history. October's peak was 6,000 a year earlier and 12,000 now, so the platform doubled in a year:

```
annual factor       2.0
monthly growth      2^(1/12) - 1 = 5.9 %
doubling time       70 / 5.9     = ~12 months      (rule of 70)
```

Fit trend on the logarithm of a monthly peak series, not on raw values: exponential growth is a straight line in log space, and a straight-line fit on raw values will under-forecast it.

**Step changes.** Contract wins are not trend. The national retailer in Chapter 1 took the platform from 30 to 12,000 requests per second in a quarter. Model a known step explicitly, as a separate factor applied from a date, rather than letting it distort the fitted trend.

**Season.** From last year's data, peak week ran at 2.4 times the normal late-October week in shipments. Seasonal factors are measured relative to a baseline period, so the baseline must be the same period the factor was measured against.

**Event.** Disruption changes behaviour as well as volume: when shipments are late, people look them up more. Last year's storm week showed 1.4 times the lookups per active shipment.

**What the plan in Section 75.1 did wrong, precisely:**

```
PLAN:      12,000 x 2.0 (one year of trend)              = 24,000
           ...for a horizon of five weeks.

CORRECT:   12,000 x 1.07 (five weeks of trend: 2^(5/52))
                  x 2.4  (season)
                  x 1.4  (disruption, if planning for a bad week)
                                                          = ~43,000
```

**The plan used a full year's trend for a five-week horizon and ignored the season entirely.** The two errors partly cancelled at the front door, which is why the API survived, and did not cancel anywhere else.

**Lead time decides when to act.** Each resource takes a different time to add:

| Resource | Lead time | How you add it |
|---|---|---|
| API instances | Minutes | Autoscaling |
| Read replica | Hours | Snapshot restore plus catch-up |
| Redis shard | Hours | Resharding with slot migration |
| Larger database instance | Hours, with a failover | Vertical scaling (Chapter 22) |
| Sharded database | Months | Chapter 42 |
| Reserved or physical capacity | Weeks to months | Procurement |

**The trigger point is the utilisation at which you must start, so that the work finishes before you hit the ceiling:**

```
start when:   load >= ceiling x safe_utilisation / (1 + g)^L

  g = 5.9% per month, L = 6 months (resharding), safe = 70%

  (1.059)^6 = 1.41
  start at 70% / 1.41 = ~50% of the ceiling
```

**A six-month project at six percent monthly growth must start when the system is half full.** Teams that start at 80 percent finish at 113 percent.

**Forecasts are ranges.** Produce a low, base, and high case. Provision for the base case and make sure the high case has a tested path: autoscaling limits raised, replicas that can be added in hours, a degradation plan. And remember that growth curves are S-shaped eventually; extrapolating exponential growth forever overbuilds as surely as ignoring it underbuilds.

### 75.5.5 Headroom: how full is full

**No resource should run at 100 percent at peak.** The safe utilisation target accounts for several things at once:

| Reason for headroom | Typical allowance |
|---|---|
| Queueing delay rises steeply past the knee (Chapter 7) | Keep latency-sensitive CPU under 60 to 70% |
| Losing a zone moves its load onto the others | x 1.5 with three zones |
| Rolling deploys take instances out of service | 5 to 10% |
| Forecast error | Whatever your last three forecasts missed by |
| Measured peak capacity is not usable capacity (Chapter 8) | Plan at ~70% of the load test's peak |

**These compound, which is why "50 percent CPU at peak" is not waste.** An API tier at 50 percent loses a zone and runs at 75 percent, which is still below the knee. An API tier planned at 80 percent loses a zone and is asked to run at 120 percent.

**Different resources have different safe targets:**

```
CPU, latency-sensitive service    50 to 60% at peak (with zone loss -> 75 to 90%)
Database CPU                      60 to 70% at peak
Disk space                        alert at 70%, act at 80% (Chapter 77)
Redis memory                      used_memory under ~75% of maxmemory (Chapter 78)
Network                           under 50% of the sustained baseline (Chapter 79)
Connection pools                  sized by Little's law, not by guess (Chapter 78)
```

### 75.5.6 Worked example 3: next year's peak-season plan

Horizon: thirteen months, ending after next year's peak week. Base case.

```
FORECAST
  Normal-week peak in 12 months     12,000 x 2.0             = 24,000 req/s
  Peak week                          24,000 x 2.4             = 57,600 req/s
  Bad peak week (storm)              57,600 x 1.4             = ~81,000 req/s
  Active shipments, peak week        4 M x 2.0 x 2.4          = 19.2 M
  Writes, night peak                 300 x 2.0 x 2.4          = ~1,440 /s

API TIER
  81,000 x 3 ms                      = 243 cores
  / 0.5 target                       = 486 vCPU = 243 instances
  x 1.5 for zone loss                = ~365 instances   <- autoscaling maximum
  normal-week baseline: 24,000 x 0.003 / 0.5 / 2 x 1.5 x 1.1 = ~120 instances

REDIS (Chapter 78 does this in detail)
  19.2 M x 1.35 KB per entry         = 26 GB of data
  / 0.7 for fragmentation and fork   = 37 GB of maxmemory
  -> 3 shards of ~13 GB, 1 replica each

DATABASE READS
  81,000 x 10% miss                  = 8,100 queries/s
  / 2,500 per replica                = 3.2 -> 4, plus 1 for failure = 5 replicas
  only if the hit ratio holds at 90%: if it falls to 80%, 16,200/s -> 8 replicas

DATABASE WRITES
  1,440 /s on the primary            measured ceiling ~4,000/s -> fits, at 36%

STORAGE AND BANDWIDTH
  Chapters 77 and 79
```

**Then look for load you can remove, because it is the cheapest capacity there is.**

| Lever | Mechanism | Effect on the plan |
|---|---|---|
| Webhooks for integrations | Push a status change instead of being polled 48 times a day | Each integration that moves removes ~97% of its read load. Half the integrations moving removes about a third of daily reads |
| Conditional requests | `ETag` plus `If-None-Match`, so an unchanged shipment returns `304` | Less CPU and bandwidth per poll (Chapter 79), same request count |
| Edge micro-caching | Public tracking responses cached at the CDN for 30 s (Chapter 32) | Consumer refresh polling largely served at the edge |
| Size the cache to the working set | Keep the 90% hit ratio at peak | The difference between 5 and 8 replicas |
| Jitter integration poll schedules | Ask customers to avoid :00 and :30, or spread with `Retry-After` hints | Lowers the within-hour burst factor from 1.4 toward 1.0 |

**A capacity plan that only lists hardware is half a plan.** The other half is the list of design changes that reduce demand, with the date by which each must ship to matter.

### 75.5.7 The capacity model as code

A spreadsheet is fine until nobody remembers which cell is the hit ratio. Writing the model as code makes the assumptions reviewable, versioned, and testable against measurements.

```java
/** One link per tier. Every number is an assumption with a name. */
public record CapacityInputs(
        long activeShipments,          // 4_000_000
        double requestsPerActivePerDay,// 65
        double peakToAverage,          // 4.0
        double cacheHitRatio,          // 0.90
        double apiCpuSecondsPerRequest,// 0.003
        int vcpuPerInstance,           // 2
        double apiTargetUtilisation,   // 0.5
        double replicaQueriesPerSecond,// 2_500
        int zones                      // 3
) {}

public record CapacityPlan(double peakRps, int apiInstances,
                           double dbQueriesPerSecond, int readReplicas) {

    public static CapacityPlan from(CapacityInputs in) {
        double perDay  = in.activeShipments() * in.requestsPerActivePerDay();
        double avgRps  = perDay / 86_400.0;
        double peakRps = avgRps * in.peakToAverage();

        // API: cores busy at peak, then utilisation target, then zone loss.
        double cores     = peakRps * in.apiCpuSecondsPerRequest();
        double vcpu      = cores / in.apiTargetUtilisation();
        double instances = vcpu / in.vcpuPerInstance();
        double zoneSafe  = instances * in.zones() / (in.zones() - 1.0);

        // Database: only the misses arrive. Plus one replica for failure.
        double dbQps    = peakRps * (1.0 - in.cacheHitRatio());
        int replicas    = (int) Math.ceil(dbQps / in.replicaQueriesPerSecond()) + 1;

        return new CapacityPlan(peakRps, (int) Math.ceil(zoneSafe * 1.1),
                                dbQps, replicas);
    }
}
```

**And the test that keeps it honest is a calibration against what was measured:**

```java
@Test
void modelReproducesOctoberMeasurements() {
    var october = new CapacityInputs(4_000_000, 65, 4.0, 0.90,
                                     0.003, 2, 0.5, 2_500, 3);
    var plan = CapacityPlan.from(october);

    // Measured in October (Chapter 6 spec sheet, Chapter 62 fleet size).
    assertThat(plan.peakRps()).isCloseTo(12_000, withinPercentage(10));
    assertThat(plan.apiInstances()).isCloseTo(60, withinPercentage(15));
    assertThat(plan.dbQueriesPerSecond()).isCloseTo(1_200, withinPercentage(10));
}

@Test
void peakWeekWithShrunkHitRatioSaturatesTheDatabase() {
    var peakWeek = new CapacityInputs(9_600_000, 65 * 1.4, 4.0, 0.55,
                                      0.003, 2, 0.5, 2_500, 3);
    var plan = CapacityPlan.from(peakWeek);
    // ~40,000 req/s at the door, ~18,000 queries/s at the database.
    assertThat(plan.dbQueriesPerSecond()).isGreaterThan(17_000);
    assertThat(plan.readReplicas()).isGreaterThan(4);   // the plan had 4
}
```

**The second test is Section 75.1 written as a failing assertion.** Had it existed in October, the plan would have been rejected in review.

### 75.5.8 Keeping the estimate honest

**Calibrate per-unit capacity by load test, not by vendor figures.** Load test at 150 percent of expected peak to find where the curve bends, then plan at about 70 percent of the measured peak (Chapter 8).

**Compare every forecast against what happened.** A monthly review that records forecast against actual for each tier, and the multiplier that was furthest off, is how the model improves. Over a year this produces your own seasonal factors and your own forecast error, which is the honest size of the headroom you need.

**Test with production traffic where you can.** Shifting a larger share of live traffic onto a subset of servers, under careful monitoring, measures real capacity with the real request mix, which a synthetic load test only approximates. Section 75.9 describes Meta's published system for exactly this.

**Watch the leading indicators, not only utilisation.** Working set size against cache memory, active shipments, the share of traffic from polling: these move before the database does, and they are what the chain says will move it.

## 75.6 Architecture Diagram

```mermaid
graph TB
    B[Business drivers<br/>250k shipments/day<br/>4M active, 400 integrations] --> A[Actions per active shipment<br/>48 polls + 16 consumer + 1 internal<br/>= 65 per day]
    A --> R[260M requests/day<br/>3,000 req/s average<br/>x4 peak = 12,000 req/s]
    R --> API[API tier: 3 ms CPU each<br/>36 cores at peak, 50% target<br/>x1.5 zone loss = 60 instances]
    API --> C{Cache<br/>hit ratio 90%<br/>ONLY if working set fits}
    C -->|10% miss| DB[(Database replicas<br/>1,200 queries/s<br/>2,500 each, 2 provisioned)]
    G[Growth: trend x season x event<br/>2.0 x 2.4 x 1.4] -.-> R
    G -.->|working set x 4.8| C
    LT[Lead time sets the trigger:<br/>start at ceiling x 0.7 / 1.059^months] -.-> DB
```

```
  BUSINESS DRIVERS     250k shipments/day, 16 days tracked = 4M active
        |
        x 65 actions per active shipment per day
        |   (48 polls, 16 consumer, 1 internal)
        v
  REQUESTS             260M/day = 3,000/s avg, x4 = 12,000/s peak
        |                                       <- calibrated: matches Ch 6
        v
  API TIER             12,000 x 3 ms = 36 cores; /0.5 target; x1.5 zones
        |              = 60 instances           <- calibrated: matches Ch 62
        v
  CACHE                hit 90% IF the 4M working set fits in memory
        |              (peak week: 9.6M active, cache held 4.4M -> 55%)
        |  x (1 - hit ratio)                    <- the multiplier that moved
        v
  DATABASE             1,200 queries/s normally; 18,000 in peak week
                       capacity 2,500 per replica

  GROWTH     trend (2x/yr) x season (2.4) x event (1.4), applied to EVERY link
  LEAD TIME  start work at ceiling x safe utilisation / (1+g)^lead
```

## 75.7 Request Flow

How one evening's traffic turns into load at each tier, normally and in peak week.

```mermaid
sequenceDiagram
    participant U as 40,000 req/s (peak week)
    participant API as API tier (120 instances)
    participant L1 as L1 in-process cache
    participant R as Redis (6 GB, 4.4M entries)
    participant DB as Read replicas (4)

    U->>API: 40,000 req/s (3.3x October)
    Note over API: 3 ms CPU each = 120 cores<br/>on 240 vCPU: 50%, fine
    API->>L1: lookup
    L1-->>API: hit ~40% (hot, skewed consumer traffic)
    API->>R: 24,000 GET/s
    Note over R: 9.6M active shipments, room for 4.4M.<br/>Polling cycles through all of them,<br/>so entries are evicted before reuse.
    R-->>API: overall hit ratio falls 90% -> 55%
    API->>DB: 18,000 queries/s (15x October)
    Note over DB: capacity 4 x 2,500 = 10,000/s.<br/>Queues build, latency rises,<br/>clients time out and retry.
    DB-->>API: timeouts
    API-->>U: errors for 3 h 20 min
```

1. **The front door scaled linearly and the plan covered it,** because autoscaling and CPU per request are both linear.
2. **The cache did not resize,** so the share of the working set it could hold fell from all of it to under half.
3. **The hit ratio collapsed non-linearly,** because uniform polling across 9.6 million shipments defeats an LRU cache too small to hold them (Chapter 78 works through why).
4. **The database received the product of both changes:** 3.3x traffic times 4.5x miss ratio.
5. **Retries made it worse,** which is Chapter 61's warning applied to a capacity shortfall.

## 75.8 Internal Components

The components of a capacity plan, each of which can fail independently.

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Business drivers | The thing that actually grows | Estimating from a total rather than drivers, hiding the polling share | Build from drivers, then sum |
| Actions per driver | Converts drivers into requests | Counting page views instead of requests (Chapter 76) | Count at the boundary each tier sees |
| Peak factor | Peak over average | Planning for the average | Measure from per-second data, not hourly averages |
| Tier multipliers | Hit ratio, queries per request, fan-out | Assumed constant when they depend on size | Recompute each one at the forecast size |
| Per-unit capacity | Load one unit can carry | Vendor figures or untested guesses | Load test; plan at ~70% of measured peak |
| Utilisation target | Headroom | 80% planned, 120% after a zone loss | 50 to 60% for latency-sensitive CPU |
| Redundancy | Survive zone loss and deploys | Capacity sized for all zones healthy | x zones / (zones - 1) |
| Trend | Long-run growth | Fitted on raw values, under-forecasting | Fit in log space |
| Season and event | Periodic and one-off multipliers | Ignored, or added instead of multiplied | Measure against a stated baseline, multiply |
| Lead time | When work must start | Starting at 80% for a six-month project | Trigger at ceiling x safe / (1+g)^L |
| Calibration | Trust in the model | Never checked against reality | The model must reproduce today's measurements |
| Review cadence | Learning | Plan written once | Monthly forecast against actual, per tier |

## 75.9 Production Example

**Google's SRE book** treats demand forecasting and capacity planning as a core SRE responsibility and describes Auxon, an internal tool for intent-based capacity planning. Instead of specifying machines, service owners state requirements such as the latency and redundancy they need, and a solver works out the resources and their placement. The lesson that transfers is the one in Section 75.5.7: the plan should be a model with named inputs that can be re-run, not a figure someone typed.

**Meta's Kraken**, described in an OSDI 2016 paper, measures capacity by shifting live user traffic onto a subset of servers and clusters while watching health metrics, and uses the results to find the resource that saturates first. It exists because synthetic load tests did not reproduce the real request mix well enough. It is the production version of Section 75.5.8's calibration step, at a scale where the difference between estimated and real capacity is large in absolute terms.

**Netflix's Scryer**, introduced on the Netflix Tech Blog, is predictive autoscaling: it forecasts demand from historical patterns, which are strongly daily and weekly, and scales ahead of the forecast rather than reacting to load. That is the growth model of Section 75.5.4 applied at a timescale of hours, with reactive autoscaling kept as a backstop for the surprises that the forecast cannot see.

**Twitter's engineering blog** has described record peaks in tweets per second driven by events such as television broadcasts, many times the normal average, and the re-architecture work done to absorb them. Event multipliers of that kind are why Section 75.5.4 keeps events as a separate factor: they are not visible in the trend and can dwarf the season.

**The common thread** is that none of these organisations trusts a single number. Each builds a model, calibrates it against live measurements, and plans for the peak case with an explicit buffer.

## 75.10 Advantages

- **Problems are found on paper,** months before they are found at peak.
- **The bottleneck is identified in advance,** because the load is followed through every tier.
- **Spending is justified,** with each instance or replica traceable to an assumption.
- **Demand-reducing design changes surface,** such as webhooks replacing polling, which are cheaper than hardware.
- **Lead times are respected,** so slow work like resharding starts early enough.
- **The model improves over time** when forecasts are compared against actuals.
- **Arguments become specific:** a disagreement about a multiplier is resolvable; a disagreement about "we need more capacity" is not.

## 75.11 Limitations

- **Every estimate is wrong;** the aim is to be wrong by less than the headroom.
- **Non-linear components are hard to model,** especially hit ratios and queueing near saturation.
- **Behaviour changes with conditions,** as when disruption made people check shipments 40 percent more often.
- **Per-unit capacity changes with every release,** so the measurement ages.
- **Forecasting events is guesswork,** and the high case may never arrive.
- **Planning for the high case is expensive,** and planning for the base case is a bet.
- **Organisational lead times are often longer than technical ones,** and the model does not capture them unless you add them.

## 75.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Plan for peak | Survives the evening that matters | Idle capacity most of the day | You fail at the peak |
| 50% CPU target | Survives zone loss below the knee | Twice the instances of 100% | A zone loss becomes an outage |
| Autoscaling | Pays for peak only during peak | Lag, limits, and cold starts | Provision for peak permanently |
| Pre-provisioning for season | No scaling lag at the critical moment | Cost for the weeks around it | Rely on autoscaling at its worst moment |
| Removing demand (webhooks) | The cheapest capacity there is | Engineering time and customer migration | Pay for polling indefinitely |
| Detailed model | Finds non-linear bottlenecks | Effort to build and maintain | Front-door-only plans like Section 75.1 |
| Live-traffic capacity tests | Real request mix, real numbers | Operational risk during the test | Synthetic tests that miss the mix |
| Plan for the high case | Survives the bad week | Cost of capacity that may not be used | A tested path to the high case is the alternative |

The trade at the centre: **you pay for capacity you are not using, in exchange for not failing at the moment that matters most.** The right amount of idle capacity is set by the cost of the peak-evening outage, not by the utilisation dashboard on a quiet Tuesday.

## 75.13 Common Mistakes

- **Planning from the average** instead of the peak.
- **Multiplying only the front door** and assuming every tier behind it scales by the same factor.
- **Assuming a constant hit ratio** when the working set is growing and cache memory is not.
- **Using a year's trend for a five-week horizon,** or ignoring the season.
- **Adding growth factors** instead of multiplying them.
- **Vendor or benchmark per-unit figures** instead of a load test of your own service.
- **Sizing for all zones healthy,** so a zone loss overloads the rest.
- **Starting long projects at 80 percent utilisation,** finishing them past 100.
- **Estimating from totals,** which hides the fact that most load is polling.
- **Never comparing forecast against actual,** so the same wrong multiplier is reused.
- **Confusing page views with requests** (Chapter 76).
- **Treating a capacity plan as a hardware list** with no demand-reduction levers.
- **Ignoring retries,** which multiply load exactly when capacity is short.

## 75.14 Interview Questions

1. Walk through estimating requests per second for a system from business numbers. Where do people usually go wrong?
2. Why is planning from the average dangerous? How do you get from average to peak?
3. Traffic triples. Why might database load rise far more than three times?
4. How do trend, seasonality, and events combine in a forecast?
5. What is a trigger point, and how does lead time determine it?
6. Why is 50 percent CPU at peak a reasonable target for a latency-sensitive service?
7. How would you validate that a capacity estimate is right before the peak arrives?
8. A growth rate of six percent a month: what is the doubling time?
9. How do you account for availability zones in a capacity plan?
10. What would you look for to reduce demand rather than add capacity?
11. Your estimate gives 40,000 requests per second; measurement says 12,000. What do you do?

## 75.15 Production Best Practices

- **Build estimates from business drivers,** then sum, so the composition of the load is visible.
- **Plan for the peak,** derived from per-second data, and say what the peak factor is.
- **Follow the load through every tier,** recomputing each multiplier at the forecast size.
- **Check the working set against cache memory** whenever traffic is forecast to grow.
- **Measure per-unit capacity by load test** and plan at about 70 percent of the measured peak.
- **Size for losing a zone,** then add deploy and forecast-error headroom.
- **Model growth as trend x season x event,** each against a stated baseline.
- **Compute trigger points from lead times** and start slow work early.
- **Keep the model in code,** with tests that reproduce today's measurements.
- **List demand-reduction levers** alongside the hardware, with ship dates.
- **Review forecast against actual every month,** per tier.
- **Pre-provision known peaks** rather than trusting autoscaling at the critical moment.
- **Publish the assumptions,** so the people who know the business can correct them.

## 75.16 Summary

Capacity planning decides what to provision and when, from an estimate, because whatever you need on the peak evening must be ordered before that evening can be measured. Section 75.1's plan multiplied the front-door peak by a single growth factor, and it failed in two ways that the method in this chapter is built to prevent: it used the wrong factor, and it applied it only to the first link of the chain.

**Traffic estimation is a chain of multiplications from business drivers to load at each tier.** For the tracking platform, 250,000 shipments a day tracked for 16 days gives 4 million active shipments; each is polled 48 times a day by integrations and accounts for about 17 more requests from consumers and staff, giving 260 million requests a day, 3,000 per second on average and 12,000 at the evening peak. That estimate reproduces Chapter 6's measured figures, which is the calibration that makes the rest of it trustworthy, and it exposes the finding a top-down estimate hides: three quarters of the read load is machines polling for answers that have not changed.

**Load must be followed past the front door,** because the tiers do not scale together. API CPU is linear in requests. The database behind a cache sees the front-door rate multiplied by the miss ratio, and the miss ratio depends on whether the working set fits in memory. In peak week the working set grew 2.4 times, the cache did not, the hit ratio fell from 90 to 55 percent, and database load rose fifteen times while traffic rose 3.3 times. A 10 point fall in hit ratio from 90 percent doubles the database's load, so any plan that grows traffic must recheck the cache.

**Growth is trend times season times event, and each must be measured against the right baseline over the right horizon.** A year's trend applied over five weeks overstates growth; a season ignored understates it by more. Lead time turns the forecast into a schedule: a six-month resharding project at six percent monthly growth must start when the database is about half full. Headroom is not waste: a 50 percent CPU target becomes 75 percent when a zone is lost, which is still below the knee of the latency curve.

Finally, **the cheapest capacity is load you remove.** Webhooks in place of polling, conditional requests, edge caching of public responses, and a cache sized to the working set each reduce the plan more than any instance type can, and a plan that lists only hardware has done half the job.

## 75.17 Quick Revision Notes

- **The chain:** drivers x actions = requests/day; /86,400 x peak factor = peak/s; x tier multipliers = load per tier; / capacity per unit = units; x redundancy = provision.
- **1 million per day is about 12 per second.** 1 day ~ 10^5 s.
- **Plan for peak.** Peak factor from per-second data; tracking platform peak/average = 4.
- **Calibrate:** the estimate must reproduce today's measurements before you trust its forecast.
- **Behind a cache, load = front door x (1 - hit ratio).** 90% to 80% doubles the database load.
- **Recheck the working set against cache memory** whenever traffic grows.
- **Growth = trend x season x event.** Multiply. State the baseline and the horizon.
- **Rule of 70:** doubling time ~ 70 / percent growth per period.
- **Trigger point:** start at ceiling x safe utilisation / (1+g)^lead.
- **Headroom:** 50 to 60% CPU at peak; x zones/(zones-1) for zone loss; plan at 70% of load-tested peak.
- **Running numbers:** 250k shipments/day, 4M active, 260M reads/day, 3,000 avg, 12,000 peak, 61 writes/s avg, 50:1, 3 ms CPU/request, 60 instances, 90% hit, 1,200 DB queries/s at peak.
- **The cheapest capacity is load you remove:** webhooks, 304s, edge caching.

## 75.18 Mini Quiz

1. Front-door traffic rises 3.3 times and the cache hit ratio falls from 90 to 55 percent. By what factor does database load rise?
2. A system records 50 million requests per day. What is the average rate per second, and what further information do you need to size it?
3. A service grows six percent per month. What is the doubling time, and when should a four-month migration start if the safe utilisation is 70 percent?
4. Why does a 50 percent CPU target at peak make sense with three availability zones?
5. The estimate says 3,000 requests per second; production says 3,100. Why is that agreement valuable?
6. Why is "growth 2x" applied to a five-week horizon wrong, even if the annual growth really is 2x?
7. Why should webhooks appear in a capacity plan?

**Answers**

1. Database load is front-door load multiplied by the miss ratio, so both factors multiply. The miss ratio goes from 10 percent to 45 percent, which is a factor of 4.5, and traffic rises by 3.3, so database load rises by 3.3 x 4.5, about 15 times. On the tracking platform that is 1,200 queries per second becoming about 18,000. The lesson is that the multiplier with the most leverage is not the one on the dashboard. Traffic is visible and planned for; hit ratio is treated as a constant, but it depends on whether the working set fits in cache memory, and when the working set outgrows the cache the hit ratio can collapse while traffic grows only moderately.

2. 50 million divided by 86,400 is about 580 per second on average (or about 500 using the 10^5 shortcut, which is roughly 15 percent low). That is the least useful number for sizing, because systems fail at peak. You need the peak factor, ideally from per-second data rather than hourly averages, and the composition of the traffic: which endpoints, which callers, and how many backend operations each request causes. Then you need the per-tier multipliers, such as cache hit ratio and queries per request, and a measured per-unit capacity for each tier. The average is the start of the chain, not the answer.

3. By the rule of 70, the doubling time is about 70 / 6, roughly 12 months. For the trigger point, a four-month lead time at six percent monthly growth means load grows by 1.06^4, about 1.26, during the migration. To finish before load reaches 70 percent of the ceiling, start when load is at 70 / 1.26, about 55 percent of the ceiling. Starting later means the migration finishes with the system above its safe utilisation, possibly above its ceiling, which is precisely when you can least afford the risk of the cutover.

4. Because the headroom is spent on things that will happen. If one of three zones is lost, its share of the load moves onto the remaining two, so their utilisation rises by a factor of 3/2: 50 percent becomes 75 percent. 75 percent is near the knee of the queueing curve but still below the region where latency becomes unbounded. If the service ran at 70 percent normally, the same zone loss would ask the survivors for 105 percent, and a capacity shortfall would become an outage. The target also absorbs deploy surges and forecast error, so it is a calculated allowance rather than waste.

5. Because it is calibration. The estimate is built from assumptions about drivers and actions per driver, any of which could be wrong. When it reproduces a measured number, the combination of assumptions is at least consistent with reality, which is far stronger evidence than any individual assumption being plausible. That gives the forecast built on the same assumptions more credibility. If the estimate had said 40,000 against a measured 3,000, it would show that some multiplier was badly wrong, and finding which one would be more valuable than the estimate itself, because it reveals something about how the system is actually used.

6. Because trend accumulates over time. Doubling per year is about 5.9 percent per month, so five weeks of trend is about 7 percent, not 100 percent. Meanwhile the thing that genuinely changes over those five weeks, the seasonal peak, was left out entirely. In Section 75.1 the two errors happened to partly cancel at the front door, which is why the plan looked reasonable and why the API survived, but the plan then applied its single factor uniformly, so it doubled the replicas and never looked at the working set the season would create. Correct factors are needed not only for the total but for the tiers whose behaviour depends on what grew.

7. Because demand reduction is capacity. On the tracking platform, integration polling is about 192 million of 260 million daily reads, and roughly 97 percent of polls return an unchanged answer. Each integration that moves to webhooks removes nearly all of its read load, and the platform instead sends one event per status change. If half the integrations move before peak season, the forecast shrinks by about a third of daily reads, which is fewer API instances, fewer replicas, a smaller cache, and less bandwidth. A plan that lists only hardware buys capacity to answer questions nobody needed to ask.

## 75.19 Hands-on Exercise

**Part 1: build the driver sheet.** For a system you know, list the business drivers, the actions per driver per day, and derive requests per day, the average per second, and the peak. Write every assumption down with its source.

**Part 2: calibrate.** Pull a month of per-second request counts from your metrics. Compare the measured average and peak with your estimate. Where they differ by more than 2x, find the wrong multiplier.

**Part 3: follow the load down.** Extend the sheet through every tier: cache hit ratio, queries per request, downstream calls. Produce the load at the database and at each dependency at peak.

**Part 4: code the model.** Implement Section 75.5.7's model for your system, with a test that reproduces your measured numbers within 15 percent.

**Part 5: sensitivity.** Vary each input by plus and minus 20 percent and record the change in each tier's load. Find the input with the most leverage. It is usually the hit ratio.

**Part 6: fit growth.** Take twelve or more months of monthly peaks, fit a line to their logarithm, and compute the monthly growth rate and doubling time. Identify any step changes and model them separately.

**Part 7: plan a season.** Using last year's seasonal factor and an event factor, produce a base and a high forecast for next year's peak, then the units needed per tier with zone redundancy.

**Part 8: compute trigger points.** For each slow resource (replicas, shards, larger instances), compute the utilisation at which work must start given its lead time and your growth rate.

**Part 9: find the levers.** List three changes that would reduce demand, estimate the load each removes, and compare their cost with the hardware they replace.

## 75.20 Further Reading

- *Site Reliability Engineering*, Google: the chapter on SRE tenets for demand forecasting and capacity planning, and the chapter on software engineering in SRE for Auxon and intent-based capacity planning.
- Veeraraghavan et al., "Kraken: Leveraging Live Traffic Tests to Identify and Resolve Resource Utilization Bottlenecks in Large Scale Web Services," OSDI 2016.
- The Netflix Tech Blog posts on Scryer, Netflix's predictive autoscaling engine.
- John Allspaw, *The Art of Capacity Planning*, O'Reilly, still the clearest practical treatment of forecasting from measurements.
- Jeff Dean, "Designs, Lessons and Advice from Building Large Distributed Systems," LADIS 2009, for the "numbers everyone should know" approach to estimation.
- Neil Gunther, *Guerrilla Capacity Planning*, for the Universal Scalability Law used in Chapter 8.
- Chapter 6 of this book for the spec sheet these numbers come from, Chapters 7 and 8 for the latency and throughput curves behind the headroom rules, Chapter 33 for hit ratios, and Chapters 76 to 79 for each part of the estimate in depth.

---

**Next chapter: Chapter 76, QPS and the Read Write Ratio.** How to turn daily counts into the per-second numbers that actually size a system, why the same feature can be 29 requests per second or 12,000 depending on where you count, and how the read:write ratio decides whether work belongs on the read path or the write path.
