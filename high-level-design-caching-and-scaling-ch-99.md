# Chapter 99: High Level Design, Caching, and Scaling

## 99.1 Problem Statement

With reservations fixed (Chapter 98), the tracking platform expands the locker network from 400 sites to 6,000. Search is built the obvious way: each request runs a PostGIS query against the same PostgreSQL primary that holds reservations, with a Redis cache in front keyed by the shopper's rounded coordinates and parcel size, expiring after ten minutes.

On the evening of the first Black Friday, search traffic reaches 1,900 requests per second. Three things go wrong at once.

**The cache hit rate is 31 percent.** Shoppers' coordinates, even rounded to three decimal places, are nearly unique, so most requests miss and fall through to PostgreSQL.

**The misses land on the reservation database.** PostgreSQL CPU reaches 96 percent. Reservation latency at the 99th percentile climbs from 40 milliseconds to 4.2 seconds. Merchants' integrations time out at three seconds and retry, which adds load to a database that is already saturated. **Search, which may be thirty seconds stale, has taken down reservations, which must never be wrong.**

**And the hits are wrong.** Network occupancy that evening is above 90 percent, and a cached result can be ten minutes old. **22 percent of reservations made from cached search results return "locker full",** because the locker filled long before the cache entry expired. Merchants see failed checkouts at the moment that matters most to them.

The interview version fails differently but for the same reason. At 0:20 a candidate draws fourteen boxes: a CDN, two load balancers, an API gateway, a search service on Elasticsearch, a reservation service on Cassandra, a Redis cluster, Kafka, a Flink job "for real-time availability", Spark for analytics, a notification service, Kubernetes, and a service mesh. For a system whose estimates (Chapter 97) say 10,000 reads and 400 writes per second at three years.

The interviewer asks two questions. **"When a reservation takes the last medium compartment, trace how that reaches the search result."** The candidate points at four boxes and cannot say which writes to which, or how long it takes. **"Which of these boxes handles a locker that has been offline for two hours?"** None of them.

**Fourteen boxes, no labelled arrows, no traced path, and the two hard problems untouched.** The debrief: "Breadth without depth. Every component named; no component justified."

## 99.2 Why This Problem Exists

**A high level design is easy to draw and hard to justify.** Any candidate can produce boxes. What the interviewer is scoring is whether each box exists because a requirement demands it, and whether the arrows between them describe a path the candidate can trace.

**Read and write paths have opposite requirements** but get drawn through the same boxes. Search tolerates staleness and needs throughput; reservations need correctness and tolerate low throughput. Sharing a database between them means the cheap, tolerant workload can starve the expensive, intolerant one, which is exactly the Black Friday failure.

**Caches are added by reflex, keyed by whatever the request contains,** and expired by time. The key decides the hit rate and the expiry decides the staleness, and neither was chosen with the access pattern in mind. Chapter 33 covers caching in general; this chapter is about choosing the right cache for one specific read path in an interview.

**Staleness costs depend on state, not on time.** A ten-minute TTL is harmless when lockers are 38 percent full and harmful at 94 percent. Chapter 97's occupancy estimate predicted this precisely, and designs that ignore their own estimates fail precisely where the estimate said they would.

**Scaling discussions default to "add more servers and shard"** without asking which component actually breaks first. In this system the first thing to break at ten times demand is not software at all.

**And the clock.** Phases 6 and 7 together have fifteen minutes. A candidate who spends ten of them drawing has five left for depth, and depth on the hard part is a scoring axis of its own (Chapter 97, Section 97.5.2).

## 99.3 Real World Analogy

A railway station's departure board.

**The timetable is printed in a booklet,** updated twice a year. It is a cache with a six-month TTL. It is fine for planning next week and useless for knowing whether the 18:05 is delayed right now.

**The departure board** is a copy of the live state, pushed to every screen in the station whenever something changes. Nobody queries the signalling system when they look up at the board; the board already has the answer, updated by events within seconds. **That is the search read model in Section 99.5.4:** a full copy of a small dataset, held where it is read, kept fresh by change events rather than by expiry.

**The board shows "On time", "Delayed" and "Cancelled", not the train's exact position.** Coarse states change rarely, so updates are few and the board is easy to keep correct. That is Chapter 98's availability bands.

**The ticket office is separate from the board.** Ten thousand people looking at departure screens never slow down the clerk selling the last seat on the 18:05, because the board and the booking system do not share a queue. **That is the separation of read and write paths** whose absence caused Section 99.1.

**And when the board is wrong,** the ticket office is still the truth: you cannot board without a ticket. The reservation is the source of truth; the search result is advice.

## 99.4 Simple Explanation

**Phase 6 (0:20 to 0:28): the high level design.** Draw it in three passes, one per path, and label every arrow:

```
PASS 1  READ PATH     merchant search -> ... -> data       (F1)
PASS 2  WRITE PATH    merchant reserve -> ... -> database  (F2)
PASS 3  DEVICE PATH   locker <-> ... -> events, manifests  (F3, F4, F5)

Every arrow labelled SYNC or ASYNC.
Every box justified by a line on the requirements sheet.
```

**Phase 7 (0:28 to 0:35): deep dives.** Pick the two hard parts, say why they are hard, and go deep on mechanisms:

```
HARD PART 1  Fresh search at 94% occupancy           (caching)
             10,000/s, 30 s staleness allowed, 3 MB dataset
HARD PART 2  A fleet of 30,000 intermittently        (scaling)
             connected devices, reconnecting in storms
(Reservation contention was the third, and Chapter 98 already solved it.)
```

**The caching decision, in one table:**

| Option | Hit rate | Freshness | Verdict |
|---|---|---|---|
| Query the database per search | n/a | Exact | Puts reads on the write path. Section 99.1 |
| Cache keyed by coordinates, TTL | Low (keys nearly unique) | Up to the TTL | Section 99.1 again |
| Cache keyed by geo cell, TTL | Higher | Up to the TTL | Better, still stale at peak |
| **Full in-memory copy, updated by events** | **100% by construction** | **About a second** | **The 3 MB dataset makes it possible** |

**And the scaling question, asked per component:**

```
For each box: what is its load at today's peak, at 3x, and at 10x?
Which one breaks first? What is the plan when it does?
```

## 99.5 Technical Deep Dive

### 99.5.1 Drawing the design in three passes

**Start from the callers in the API (Chapter 98) and follow each request to its data.** Only then add infrastructure, and only infrastructure a requirement asks for.

**Pass 1, the read path (F1).** Merchant checkout calls `GET /v1/lockers`. It reaches a stateless search service through the API gateway (Chapter 28), which authenticates the merchant and applies its rate limit (Chapter 62). The search service answers from memory. **No database on this path.** Arrow labels: sync from merchant to search; async from the availability stream into search.

**Pass 2, the write path (F2).** Merchant calls `POST /v1/reservations`. The reservation service runs Chapter 98's conditional update on the PostgreSQL primary and writes outbox rows in the same transaction. An outbox relay publishes to Kafka. Arrow labels: sync to the primary; async from outbox to Kafka.

**Pass 3, the device path (F3, F4, F5).** Lockers hold a persistent MQTT connection to a device gateway, authenticated with per-device certificates. The gateway forwards events to Kafka, partitioned by locker. A device sync service builds manifests from PostgreSQL and notifies lockers of new versions; lockers pull deltas. A parcel lifecycle service consumes custody events, moves parcel state, adjusts capacity, and runs the expiry sweeps. Telemetry goes to a time-series store. Notifications to recipients go through the company's existing notification platform (Chapter 122) via Kafka.

**Then justify every box against the requirements sheet:**

| Component | Exists because | Sheet line |
|---|---|---|
| API gateway | Merchant auth, per-merchant rate limits | N6, abuse |
| Search service (stateless, in-memory) | 10,000/s reads, 30 s staleness allowed | F1, N3 |
| Reservation service | Strongly consistent claims | F2, N2 |
| PostgreSQL primary and replicas | Constraints, transactions, sweeps | N2, A2 to A7 |
| Outbox relay | Change events that cannot be lost | N3, N5 |
| Kafka | Durable, ordered per locker, replayable | N5, fan-out to search and lifecycle |
| Availability projector | Turns capacity changes into band changes | N3 |
| Device gateway (MQTT) | 30,000 persistent, flaky cellular links | N1 |
| Device sync service | Manifests for offline operation | N1, N4 |
| Parcel lifecycle service | State machine, expiry, custody | F3 to F5, N5 |
| Time-series store | 1,000/s lossy telemetry | A8 |
| Notification platform (existing) | Pickup codes to recipients | F4 |

**Twelve boxes, every one with a reason.** Compare Section 99.1's fourteen, where Elasticsearch, Flink, Spark, Cassandra and a service mesh had no line on the sheet to point to. **If a box cannot be justified in one sentence by a requirement or an estimate, it should not be on the board.** You can add Elasticsearch later if a requirement for free-text search appears; the interviewer will respect that more than its presence now.

**Two things worth saying out loud while drawing:**

**"Search never touches the reservation database."** That sentence is the Black Friday lesson, and it is the most important property of the diagram.

**"The locker is the authority for physical state; the cloud is the authority for promises."** The cloud decides what is reserved; the locker decides which door opened and when. Chapter 100 builds the failure handling on that split.

### 99.5.2 Choosing the deep dives

**Say which parts are hard, and why, then offer a choice:** "The two hardest parts are keeping search fresh at 94 percent occupancy and running a fleet of intermittently connected devices. Reservation contention was the third, and I covered it with the data model. I'd like to go into search freshness first, unless you'd prefer the device side."

**This is a signal in itself.** Knowing which parts of a design are hard is the difference between a candidate who has built systems and one who has read about them. The interviewer may redirect you, often to the part they find most interesting, and following them is correct.

**A part is hard when two requirements pull against each other.** Search: high throughput (10,000 per second) against freshness that matters most exactly when the system is busiest (94 percent). Devices: offline operation (N1) against a central authority for promises (N2), with the fleet reconnecting in storms. Anything without such a tension is not a deep dive; it is a box.

### 99.5.3 Deep dive 1: why the obvious caches fail

**Work through the options with numbers,** because that is what the interviewer is scoring.

**Option A: query PostgreSQL per search.** A PostGIS radius query over 30,000 lockers with a GiST index costs a few milliseconds. At 10,000 per second that is tens of CPU cores of database work, on the same primary that must keep reservations under 300 milliseconds. Read replicas help (Chapter 47), but they are still a database doing per-request geometry for a dataset that changes far less often than it is read.

**Option B: cache keyed by coordinates, ten-minute TTL.** Section 99.1 measured it: a 31 percent hit rate, because the key space is the shopper's location, and stale results at the worst moment. **The hit rate of a cache is decided by its key, and keying by an input that is nearly unique per request produces a cache that mostly misses.**

**Option C: cache keyed by geo cell.** Divide the map into cells (geohash or Uber's H3, Section 99.9) about a kilometre across and cache the lockers per cell. A search computes the handful of cells covering its radius and fetches them. The key space is now bounded (a country is a few hundred thousand cells, most empty), so the hit rate is high. **But it still expires by time,** and at 94 percent occupancy a TTL short enough to be fresh (seconds) gives a low hit rate, while one long enough to hit well (minutes) is stale.

**The pattern in all three:** the cache is filled by reads and invalidated by time. **The fix is to invert both: fill it from writes, and invalidate it by events.**

### 99.5.4 Deep dive 1: the full in-memory read model

**Chapter 97's memory estimate makes this possible: the entire availability dataset is about 3 MB.** Thirty thousand lockers, each with an ID, coordinates, status and three availability bands. At ten times the network it is 30 MB. That fits in the heap of every search instance with room to spare.

**So do not cache it. Replicate it.** Every search instance holds a complete copy, indexed by geo cell, and applies changes as they happen. Every search is answered from memory: no network call, no miss, a 100 percent hit rate by construction.

**How the copy stays fresh:**

```
reservation commits  -> outbox row (same transaction)
outbox relay         -> Kafka topic capacity-changes        (~100 ms)
availability projector reads the capacity row, computes bands,
  publishes ONLY IF A BAND CHANGED
                     -> Kafka topic locker-availability     (compacted,
                        key = locker_id, value = latest bands)
every search instance consumes locker-availability          (~ms)

end to end: about one second, against a requirement of 30 s
```

**The compacted topic is the snapshot.** Kafka log compaction (Chapter 53) keeps at least the latest value for every key. A new search instance reads the topic from the beginning, which gives it the current bands for all 30,000 lockers, then keeps consuming live changes. There is no separate snapshot service, no cold-start query against the database, and no difference between "loading" and "updating".

**Bands make the update rate small.** A reservation changes a count; it changes a band only when the locker crosses a threshold (five free to four free, or one free to none). Most reservations produce no availability event at all. This is why Chapter 98 chose bands: **the API shape was chosen so that the cache would be cheap to keep fresh.**

```java
@Component
public class AvailabilityIndex {

    // Geo cell -> lockers in that cell. Cells ~1 km across.
    private final ConcurrentHashMap<Long, ConcurrentHashMap<Long, LockerView>> byCell =
            new ConcurrentHashMap<>();
    private final ConcurrentHashMap<Long, LockerView> byId = new ConcurrentHashMap<>();

    public void apply(LockerView next) {
        LockerView prev = byId.put(next.lockerId(), next);
        if (prev != null && prev.cell() != next.cell()) {
            ConcurrentHashMap<Long, LockerView> old = byCell.get(prev.cell());
            if (old != null) old.remove(next.lockerId());
        }
        byCell.computeIfAbsent(next.cell(), c -> new ConcurrentHashMap<>())
              .put(next.lockerId(), next);
    }

    public List<LockerHit> near(double lat, double lng, int radiusM, Size size, int limit) {
        return GeoCells.covering(lat, lng, radiusM).stream()
                .map(byCell::get)
                .filter(Objects::nonNull)
                .flatMap(cell -> cell.values().stream())
                .filter(v -> v.active() && v.band(size) != Band.FULL)
                .map(v -> new LockerHit(v, Geo.distanceMetres(lat, lng, v.lat(), v.lng())))
                .filter(hit -> hit.distanceM() <= radiusM)
                .sorted(Comparator.comparingInt(LockerHit::distanceM))
                .limit(limit)
                .toList();
    }
}
```

```java
@Component
public class AvailabilityConsumer {

    private final AvailabilityIndex index;
    private final FreshnessTracker freshness;

    // A unique group per instance: EVERY instance must see EVERY partition,
    // because each holds the full copy. This is broadcast, not work sharing.
    @KafkaListener(
        topics = "locker-availability",
        groupId = "search-#{T(java.util.UUID).randomUUID()}",
        properties = "auto.offset.reset=earliest")
    public void onChange(ConsumerRecord<Long, LockerAvailability> rec) {
        index.apply(LockerView.from(rec.key(), rec.value()));
        freshness.observe(rec.timestamp());
    }
}
```

**Freshness is monitored, not assumed.** Each instance tracks its consumer lag. Its readiness check (Chapter 63) fails if lag exceeds the thirty-second requirement, so a lagging instance is taken out of the load balancer instead of serving answers outside N3. Responses include `as_of`, so a merchant can see how fresh the answer is.

**And the reservation remains the truth.** Bands are at most about a second stale in normal operation, so a LIMITED locker can still become FULL between search and reservation. That case returns Chapter 98's 409 with alternatives, and at one second of staleness it is rare rather than Section 99.1's 22 percent.

**What about Redis?** A shared Redis with `GEOSEARCH` is a reasonable alternative and worth naming:

```
GEOADD lockers:geo -0.1246 51.5308 48213
HSET   lockers:avail:48213 S AVAILABLE M LIMITED L FULL
GEOSEARCH lockers:geo FROMLONLAT -0.1270 51.5290 BYRADIUS 2 km ASC COUNT 50
```

It adds a network hop and a shared dependency to every search, in exchange for one copy instead of one per instance. **With a 3 MB dataset, the in-process copy wins:** no hop, no shared failure, and the copies are kept consistent by the same stream. If the dataset were 30 GB, the answer would flip to Redis or a dedicated geo index, and saying so shows the choice was made from the numbers.

**Not every read needs a cache.** Recipient status (A7) is about 100 per second, tolerates seconds of staleness, and is served from a read replica. Adding a cache there adds an invalidation problem for no measurable gain.

**And the CDN?** Search results depend on the shopper's coordinates and must be fresh, so they are not CDN-cacheable in a useful way. The CDN (Chapter 32) still serves the merchant widget's static assets and locker photos, which is worth one sentence and no more.

### 99.5.5 Deep dive 2: the device fleet

**The numbers from Chapter 97:** 30,000 lockers, each with a persistent connection, 1,000 heartbeats per second, a few hundred business events per second, and regional cellular outages that take thousands of lockers offline together.

**Why MQTT over a persistent connection.** Lockers sit behind carrier NAT on cellular links. They cannot accept inbound connections, so the cloud cannot call them. A persistent outbound connection to a broker lets the cloud push "your manifest changed" instantly, with small keepalive packets that suit metered cellular data. MQTT's quality-of-service levels and session persistence suit links that drop often. HTTPS polling remains as a fallback when MQTT is unavailable. Chapter 73 covers the same push problem for browsers with WebSockets.

**Manifests: notify, then pull.** When a reservation commits, the device sync service bumps the locker's `manifest_version` and publishes a small notification on the locker's topic. The locker pulls the delta since its last version over HTTPS. The notification carries no data, so a lost notification costs nothing: the locker also pulls on reconnect and on a timer. **Notifications are hints; the pull is the protocol.**

**Events: partitioned by locker, in order.** The device gateway writes every event to a Kafka topic keyed by `locker_id`, so all events from one locker land in one partition, in order. The parcel lifecycle service consumes them and applies each event exactly once using Chapter 98's sequence-number deduplication.

**The reconnect storm.** A regional outage takes 8,000 lockers offline for two hours. When the network returns, they all reconnect within seconds, each uploading a backlog. Two hours of a busy locker is a few dozen custody events plus a few hundred telemetry samples:

```
8,000 lockers x ~500 buffered messages      = 4,000,000 messages
if all arrive in 10 s                       = 400,000 messages/s   <- spike
with reconnect jitter spread over 5 minutes = ~13,000 messages/s   <- easy
```

**Two defences, both cheap.** Devices reconnect after a random delay (jitter, Chapter 61), spreading the storm over minutes. And events land in Kafka, not directly in PostgreSQL, so even an unjittered spike is absorbed by the log and drained at the consumers' pace. **The queue converts a spike in arrivals into a backlog in processing,** which is Chapter 53's core value, and custody events are never dropped. Telemetry, which is lossy by requirement (A8), is sampled down during the catch-up.

### 99.5.6 Scaling: what breaks first

**Do not say "we shard and add servers". Walk the components with numbers.**

| Component | Design peak (3 years) | Per unit, roughly | Units, N+1 across 3 zones | At 10x |
|---|---|---|---|---|
| Search service | 10,000/s | A few thousand/s from memory | 6 | 100,000/s: ~40 instances; memory still 30 MB |
| Reservation service | ~400/s | ~1,000/s, database bound | 3 | Stateless; scales out freely |
| PostgreSQL primary | ~400 claims/s plus ~1,000 other writes/s | Thousands of small writes/s on good hardware | 1 primary, 2 replicas | Tens of thousands of writes/s and ~10 GB of new rows a day: **shard by region** |
| Kafka | ~5,000 messages/s, storms to ~15,000 | Far above this per broker | 3 brokers | Add partitions and brokers |
| Device gateway | 30,000 connections | Tens of thousands of connections or more per node | 3 | 300,000 connections: scale the broker cluster |
| Time-series store | 1,000 points/s | | Managed | 10,000 points/s: unremarkable |

**At three times today, nothing changes shape.** Every component scales horizontally (Chapter 21) or has years of headroom. That is the correct answer and should be given plainly: "This design handles the three-year target without structural change."

**At ten times, the PostgreSQL primary is the first software limit.** Not throughput alone, but the combination of write rate, table growth, vacuum and connection count on a single writer. **The plan was named in Chapter 98: shard by `region_id`.** Every hot query is scoped to one locker and every locker to one region, so a reservation never crosses shards. Each region's shard is a smaller copy of today's database (Chapter 42). Custody events are already partitioned by month and archived.

**But the first thing to break at ten times is not software.** Run Chapter 97's occupancy calculation at ten times the parcels with the same lockers:

```
10M parcels/day x 0.9 day hold = 9M holds  vs  2.4M compartments  = 375%
```

**No amount of software scales physical compartments.** Ten times the parcels requires roughly ten times the lockers, and the software scales with the sites. Saying this in an interview is valuable: it shows you read your own estimates, and it moves the conversation to the levers software does control, which Chapter 100 and Chapter 101 cover (shorter holds, dynamic expiry, overbooking, overflow to nearby lockers).

### 99.5.7 Scaling for a known peak

**Peak season is predictable.** Chapter 97's 2.5 times arrives every November. Two practices follow.

**Pre-scale on a calendar, not on a signal.** Autoscaling reacts after load rises, and a cold instance that must read the compacted topic before it is ready takes a minute to join. Scale search and the device gateway to peak capacity a week before, and test at that size. Autoscaling then handles the unexpected, not the expected.

**Isolate the paths so peak load cannot cross them.** Search has its own instances and no database. Reservations have their own instances and the primary. Device ingestion has its own gateway and Kafka topics. **A bulkhead** (Chapter 13) between paths is what stops a search spike from becoming a reservation outage, which is Section 99.1's entire failure in one sentence.

## 99.6 Architecture Diagram

```mermaid
graph TB
    subgraph Callers
        M[Merchant checkout]
        R[Recipient app]
        L[Locker devices x30k<br/>cellular, often offline]
    end

    M --> GW[API gateway<br/>merchant auth, rate limits]
    R --> GW
    GW -->|sync| SS[Search service x6<br/>FULL in-memory copy<br/>no database]
    GW -->|sync| RS[Reservation service x3]
    GW -->|sync| PS[Parcel status]

    RS -->|sync: conditional UPDATE<br/>+ outbox, one txn| PG[(PostgreSQL primary<br/>reservations, capacity)]
    PG --> REP[(Read replicas)]
    PS --> REP
    PG -->|outbox relay, async| K[[Kafka]]

    K -->|capacity-changes| AP[Availability projector<br/>publish only on BAND change]
    AP -->|locker-availability<br/>compacted, key=locker_id| K
    K -->|broadcast to every instance| SS

    L <-->|MQTT, mTLS| DG[Device gateway]
    DG -->|events by locker_id| K
    K --> LC[Parcel lifecycle service<br/>state machine, expiry, custody]
    LC --> PG
    DSS[Device sync service<br/>manifests] --> PG
    DSS -->|notify version| DG
    L -->|pull manifest delta| DSS
    DG -->|telemetry| TS[(Time-series store)]
    K --> NP[Notification platform<br/>Ch 122]
```

```
  MERCHANT / RECIPIENT                                        LOCKERS (30k, cellular)
        |                                                            ^  |
   API GATEWAY (auth, per-merchant rate limit)                MQTT,  |  | events
        |                    |                     |          mTLS   |  v
   SEARCH x6           RESERVATION x3        PARCEL STATUS     DEVICE GATEWAY
   full 3 MB copy      conditional UPDATE    reads replicas         |      \
   in memory           + outbox, ONE txn          |                 |       -> TIME-SERIES
   NO DATABASE              |                     |                 |          (telemetry)
        ^                   v                     |                 v
        |            POSTGRESQL PRIMARY ----> READ REPLICAS      KAFKA (events by locker_id)
        |                   |   ^                                   |
        |      outbox relay |   |                                   v
        |                   v   +-------------------------- PARCEL LIFECYCLE
        |                 KAFKA capacity-changes                (state, expiry, custody)
        |                   |
        |          AVAILABILITY PROJECTOR (publishes only when a BAND changes)
        |                   |
        +---- KAFKA locker-availability (compacted, key = locker_id)
              broadcast: every search instance consumes every partition

  DEVICE SYNC: reads PostgreSQL, notifies "manifest v1843" via gateway,
               locker PULLS the delta. Notification = hint; pull = protocol.

  RULES:  search never touches the reservation database   (the Black Friday lesson)
          cloud = authority for PROMISES; locker = authority for PHYSICAL state
```

## 99.7 Request Flow

How a reservation that takes the last medium compartment reaches every search result:

```mermaid
sequenceDiagram
    participant M as Merchant
    participant RS as Reservation svc
    participant PG as PostgreSQL
    participant OR as Outbox relay
    participant K as Kafka
    participant AP as Availability projector
    participant SS as Search instances (all)

    M->>RS: POST /reservations (locker 48213, M)
    RS->>PG: UPDATE capacity (last M) + INSERT parcel + INSERT outbox, COMMIT
    RS-->>M: 201 Created
    OR->>PG: poll outbox
    OR->>K: capacity-changes {48213, M}
    K->>AP: consume
    AP->>PG: read capacity row (replica acceptable)
    Note over AP: M was LIMITED (1 free), now FULL: band changed
    AP->>K: locker-availability key=48213 {S: AVAILABLE, M: FULL, L: FULL}
    K->>SS: every instance receives it
    Note over SS: index updated in memory, about 1 s after commit
    M->>SS: GET /lockers near 48213, size M
    SS-->>M: 48213 omitted; 48190 and 48377 returned
```

1. **The reservation commits its change event in the same transaction,** so the event cannot be lost (Chapter 100).
2. **The projector publishes only when a band changes,** so most reservations generate no search update at all.
3. **The compacted topic is both the change stream and the snapshot.**
4. **Every search instance consumes every change,** because each holds the full copy.
5. **About one second end to end,** against a requirement of thirty, and no search ever touches PostgreSQL.

## 99.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Three-pass drawing | Every path traced | Boxes with unlabelled arrows | Read, write, device; sync or async on each arrow |
| Box justification | Each component earns its place | Fourteen boxes for 400 writes/s | One sentence per box, pointing at the sheet |
| Read/write separation | Tolerant load cannot starve strict load | Search queries the reservation primary | Search has no database at all |
| Search read model | 10,000/s from memory | Cache keyed by coordinates, low hit rate | Full copy; 100% hits by construction |
| Freshness mechanism | Updates within N3 | TTL expiry, stale at peak | Event-driven via compacted topic |
| Availability projector | Converts counts to bands | Publishes every change | Publish on band change only |
| Freshness monitor | Enforces the 30 s bound | Silent lag | Readiness fails above 30 s of lag |
| Device gateway | 30,000 persistent links | Reconnect storm | Jittered reconnect; Kafka absorbs bursts |
| Manifest notifications | Fast updates to lockers | Lost notification leaves a locker stale | Hint only; pull on reconnect and timer |
| Event partitioning | Per-locker order | Events reordered across partitions | Key by `locker_id` |
| Scaling walk | Finds what breaks first | "Shard everything" | Per-component load at 1x, 3x, 10x |
| Shard plan | Write scaling at 10x | Cross-shard reservations | Shard by `region_id`; all locker data co-located |
| Calendar pre-scaling | Known peaks | Autoscaling lag on cold instances | Scale a week ahead, test at size |

## 99.9 Production Example

**Facebook's "Scaling Memcache at Facebook"** (NSDI 2013) is the classic paper on Section 99.5.3's problem at enormous scale. Its key move matches this chapter's: rather than relying on expiry, Facebook invalidated caches from the database's commit stream, with a daemon reading MySQL's log and broadcasting deletes, so cache freshness was driven by writes rather than by time. The paper also documents leases to prevent thundering herds and stale sets, which are the failure modes of read-filled caches.

**Uber's H3** is an open source hexagonal hierarchical geospatial index, built for exactly the "what is near this point" problem in Section 99.5.3's option C and Section 99.5.4's cell index. Uber's engineering blog explains why hexagons have more uniform neighbour distances than square geohash cells, which simplifies radius queries. Either works for 30,000 lockers; H3 is what you would name if asked for a production-grade choice. Chapter 117 uses it for ride matching.

**Kafka's log compaction,** described in the Apache Kafka documentation and in Jay Kreps's essay "The Log: What every software engineer should know about real-time data's unifying abstraction", is the mechanism behind Section 99.5.4's snapshot-free read model. Kreps describes exactly this use: a compacted topic as a table, from which a new consumer can rebuild state by reading from the start.

**The transactional outbox pattern,** documented by Chris Richardson on microservices.io and implemented by Debezium for change data capture, is the standard way to make a database write and an event publication atomic without distributed transactions. It is how Section 99.7's first step guarantees the change reaches Kafka.

**AWS IoT Core and other managed MQTT brokers** document the device patterns in Section 99.5.5: persistent sessions, per-device X.509 certificates, and guidance to add jitter to reconnects so that a fleet does not reconnect in lockstep after an outage.

## 99.10 Advantages

- **Every component is justified** by a requirement or an estimate.
- **Every path is traceable,** with sync and async labelled.
- **Read and write paths are isolated,** so search load cannot harm reservations.
- **Search hits memory every time,** with no cache misses and no database queries.
- **Freshness is about a second,** driven by events, and monitored against the requirement.
- **Band-based updates** keep the change stream small.
- **The device fleet survives reconnect storms** through jitter and a buffering log.
- **The scaling walk finds the real limit** and a planned response to it.

## 99.11 Limitations

- **Every search instance holds a full copy,** which only works because the dataset is small.
- **Startup requires reading the compacted topic,** so instances take time to become ready.
- **Freshness depends on the outbox, Kafka and the projector,** three components on the update path.
- **Bands mean search cannot rank by exact free space.**
- **A single primary remains the write bottleneck** until sharding.
- **MQTT brokers are a specialised component** that the team must operate or buy.
- **Physical capacity does not scale with software,** and no diagram fixes that.

## 99.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Search with no database | Reservations protected from read load | A read model to build and keep fresh | Section 99.1's Black Friday |
| Full in-memory copy | 100% hit rate, no network hop | Memory per instance; startup time | Misses or a hop on every search |
| Event-driven freshness | About one second, even at peak | Outbox, Kafka and projector on the update path | TTL staleness exactly when occupancy is high |
| Publish only on band change | Small change stream | Less detail in search | Every reservation fans out to every instance |
| Compacted topic as snapshot | No snapshot service | Reliance on Kafka compaction | A cold-start query against the database |
| In-process index over Redis GEO | No shared dependency on the read path | N copies | One shared copy, one hop per search |
| MQTT persistent connections | Push to devices behind NAT | A broker to run | Polling delay and wasted cellular data |
| Kafka between gateway and database | Storms become backlog, not outage | Event processing latency | Reconnect storms hit PostgreSQL directly |
| Single primary until 10x | Simplicity, transactions | A known future migration | Sharding cost paid years early |

The trade at the centre: **you build and operate a change stream so that the read path can be fresh, fast and independent of the write path.** The pilot's design avoided that work and paid for it on its busiest evening of the year, in both directions at once: stale reads and a slow write path.

## 99.13 Common Mistakes

- **Drawing boxes before tracing paths,** with no arrows labelled.
- **Components with no requirement behind them,** such as Elasticsearch with no text search.
- **Reads and writes through the same database** when their requirements differ.
- **Caching keyed by raw request input,** producing a cache that mostly misses.
- **TTL expiry where freshness matters,** especially when staleness costs most at peak.
- **Caching every read,** including low-volume ones a replica serves perfectly.
- **Not using your own estimates:** a 3 MB dataset treated like a 3 TB one.
- **Kafka consumers in one group** when every instance needs every message.
- **No freshness monitoring,** so a lagging instance serves silently stale answers.
- **Device protocols that need inbound connections** to devices behind NAT.
- **No jitter on reconnect,** so an outage's end becomes a second outage.
- **"We shard" as the whole scaling answer,** without saying what breaks first.
- **Forgetting the physical limit** in a system with physical capacity.
- **Ten minutes drawing, five minutes of depth.**

## 99.14 Interview Questions

1. Draw the high level design. Justify each component against a requirement.
2. Trace a search request end to end. Where does the data come from?
3. A reservation takes the last compartment. How long until search reflects it, and how?
4. Why not cache search results in Redis with a TTL?
5. Why is it acceptable for every search instance to hold the whole dataset? When would it stop being acceptable?
6. How does a new search instance start up?
7. How do you know search is within its staleness requirement?
8. Why MQTT for the lockers? Why not HTTPS?
9. Eight thousand lockers reconnect after an outage. What happens?
10. What breaks first at 3x? At 10x?
11. How would you shard, and why on that key?
12. How do you prepare for peak season?

## 99.15 Production Best Practices

- **Draw in three passes,** read, write and device, labelling every arrow sync or async.
- **Justify every box** in one sentence from the requirements sheet.
- **Separate read and write paths** whenever their requirements differ.
- **Choose the cache from the dataset size:** replicate small datasets fully; cache large ones by a bounded key.
- **Key caches by a bounded space** such as geo cells, never by raw input.
- **Invalidate by events,** not by time, when staleness has a cost.
- **Shape the data for cheap freshness,** such as bands instead of counts.
- **Use a compacted topic as a snapshot** for small read models.
- **Monitor freshness against the requirement** and fail readiness when exceeded.
- **Do not cache low-volume reads** that a replica serves well.
- **Use persistent outbound connections for devices** behind NAT, with notifications as hints and pulls as the protocol.
- **Jitter reconnects and put a log between devices and the database.**
- **Walk every component at 1x, 3x and 10x;** name what breaks first.
- **Pre-scale for known peaks,** and isolate paths with bulkheads.

## 99.16 Summary

Phases 6 and 7 run from 0:20 to 0:35. The high level design is drawn in three passes, one per path: the read path from merchant search to its data, the write path from reservation to database, and the device path between lockers and the cloud. Every arrow is labelled synchronous or asynchronous, and every box is justified by a line on Chapter 97's requirements sheet. The resulting twelve components are fewer than the candidate's fourteen in Section 99.1, and each one has a reason; Elasticsearch, Flink and a service mesh are absent because no requirement asks for them.

**The most important property of the diagram is that search never touches the reservation database.** The pilot's Black Friday failure came from sharing one: search traffic that tolerated staleness saturated the primary that had to keep reservations correct, and reservation latency rose a hundredfold. Separating the paths is a bulkhead, and it costs only the work of building a read model.

**The first deep dive is fresh search at 94 percent occupancy.** Querying the database puts reads on the write path. A cache keyed by coordinates mostly misses because the key is nearly unique. A cache keyed by geo cell hits well but expires by time, which is stale exactly when lockers are fullest. Chapter 97's estimate that the whole availability dataset is 3 MB permits the better answer: replicate it fully into every search instance, indexed by geo cell, and keep it fresh with events. Reservations write an outbox row in the same transaction; a projector publishes to a compacted Kafka topic only when an availability band changes; every instance consumes every change. The compacted topic doubles as the snapshot for new instances. Freshness is about one second against a requirement of thirty, monitored per instance, and the reservation remains the source of truth for the rare race.

**The second deep dive is the device fleet.** Thirty thousand lockers behind cellular NAT hold persistent MQTT connections, receive manifest notifications as hints, and pull deltas as the actual protocol. Events are keyed by locker in Kafka to preserve order. A regional outage's end produces a reconnect storm that would spike to hundreds of thousands of messages per second, and jittered reconnects plus a buffering log turn that spike into a modest backlog.

**The scaling walk asks what breaks first, per component.** At three times today, nothing changes shape. At ten times, the PostgreSQL primary is the first software limit, and the plan named in Chapter 98, sharding by region, handles it. But the first thing that breaks at ten times is physical: the same lockers would be 375 percent occupied. Saying so shows the design was built from its own numbers, and it leads directly to the levers software can pull, which the last two chapters of this Part take up.

## 99.17 Quick Revision Notes

- **Phase 6, 0:20 to 0:28: HLD. Phase 7, 0:28 to 0:35: deep dives.**
- **Three passes: read, write, device.** Every arrow sync or async.
- **Every box justified by a requirement.** No justification, no box.
- **Search never touches the reservation database.** Bulkhead the paths.
- **Pick deep dives where two requirements pull against each other.** Offer the interviewer a choice.
- **Cache hit rate is decided by the key;** raw coordinates mostly miss.
- **TTL caches are stalest when occupancy is highest.**
- **3 MB dataset -> full in-memory copy per instance,** 100% hits.
- **Fresh by events:** outbox -> Kafka -> projector (band changes only) -> compacted topic -> every instance. About 1 s.
- **Compacted topic = snapshot.** Unique consumer group per instance (broadcast).
- **Readiness fails if lag > 30 s.**
- **Devices: MQTT, notify as hint, pull as protocol, jittered reconnect, Kafka buffers storms.**
- **Scaling: 3x no change; 10x shard PostgreSQL by region; physical capacity breaks first (375%).**
- **Pre-scale for known peaks.**

## 99.18 Mini Quiz

1. Why did the pilot's Black Friday failure affect reservations, which were not the overloaded feature?
2. Why did the coordinate-keyed cache achieve only a 31 percent hit rate?
3. Why does a TTL-based cache fail worst at peak in this system specifically?
4. Why does each search instance use its own Kafka consumer group?
5. What makes the compacted topic usable as a snapshot?
6. Why is the manifest notification only a hint?
7. The interviewer asks "how does this scale to 10x?" Give the answer.

**Answers**

1. Because search and reservations shared a PostgreSQL primary, so the two paths were coupled through its CPU. Search misses ran PostGIS queries on the primary at nearly 1,900 per second, pushing CPU to 96 percent, and every reservation transaction then queued behind them. Reservation latency rose from 40 milliseconds to over four seconds, merchants timed out at three seconds and retried, and the retries added load to the saturated database. The overloaded feature tolerated thirty seconds of staleness and did not need the primary at all; the harmed feature needed correctness and did. Separating the paths, so that search has no database on its request path, removes the coupling entirely.

2. Because the hit rate of a cache is determined by how often requests share a key, and the key was the shopper's location. Even rounded to three decimal places, which is roughly a hundred metres, shoppers' coordinates spread across a very large number of distinct values, so most requests produced a key no previous request had used. The cache stored many entries that were each read about once, which is the definition of a cache that does not help. Keying by geo cell bounds the key space so that many requests share each key, and replicating the whole dataset removes keys from the question altogether.

3. Because the cost of staleness in this system rises with occupancy, and occupancy is highest at peak. When the network is 38 percent full, a locker shown as available ten minutes ago almost certainly still has space, so the stale answer is harmless. At 94 percent, many popular lockers are within one or two parcels of full, so a result that was correct ten minutes ago is frequently wrong, and each wrong result becomes a failed reservation at checkout. The TTL that was tuned on quiet days is therefore wrong on exactly the days that matter, which is why the freshness mechanism must be driven by change events rather than by time.

4. Because each instance holds the complete dataset and must therefore receive every change. Kafka consumer groups divide a topic's partitions among their members so that each message is processed once by the group, which is right for work distribution and wrong here: with six instances in one group, each would receive about a sixth of the lockers' updates and the other five sixths of its copy would go stale. Giving each instance a unique group makes every instance an independent subscriber to the whole topic, which is broadcast semantics. The topic is small and compacted, so the cost of six full subscriptions is negligible.

5. Log compaction guarantees that Kafka retains at least the most recent record for every key, discarding older records for the same key over time. Because the topic is keyed by locker ID and each record carries the full current bands for that locker, reading the topic from the beginning yields the latest state of every locker, which is exactly a snapshot. A new instance consumes from the earliest offset, builds its index, marks itself ready once caught up, and continues consuming live changes with no change of mechanism. No separate snapshot service or database query is needed, and the snapshot can never disagree with the change stream because they are the same log.

6. Because delivery to a device on a flaky cellular link cannot be relied upon, and the system must stay correct when it fails. The notification carries no data, only the fact that a newer manifest version exists, so losing it loses nothing that cannot be recovered. The locker also pulls its manifest delta on every reconnect and on a periodic timer, comparing its version with the server's. The pull is therefore the real protocol and the notification only shortens the delay in the common case. Designing it the other way, with the data in the push, would make a dropped message a missing parcel at the locker.

7. Walk the components: "At 3x, nothing changes shape: search, reservation and lifecycle services are stateless and scale out, the read model is still a few megabytes, and the primary has headroom. At 10x, the first software limit is the PostgreSQL primary, from write rate, table growth and connections together, and the plan is to shard by region, which I chose as the partition key because every hot query is scoped to one locker in one region, so no reservation crosses shards. The device gateway and Kafka add nodes and partitions. But the first real limit is physical: ten times the parcels in the same lockers is 375 percent occupancy, so growth needs more sites, and the software levers are shorter holds, dynamic expiry and overbooking, which I'd cover under trade-offs."

## 99.19 Hands-on Exercise

**Part 1: justify every box.** Take any high level design you have drawn before. For each component, write the requirement or estimate that justifies it. Remove every box without one and redraw.

**Part 2: measure a bad cache.** Generate a million search requests with realistic, clustered shopper coordinates. Cache by coordinates rounded to three decimal places and measure the hit rate. Then cache by 1 km geo cells and compare.

**Part 3: build the read model.** Implement the in-memory index from Section 99.5.4 with 30,000 synthetic lockers. Load test it to find requests per second per core. Measure heap usage.

**Part 4: wire the change stream.** Implement outbox, relay, projector and a compacted topic. Start a new search instance and measure time to ready. Reserve the last compartment and measure end-to-end propagation to every instance.

**Part 5: break freshness.** Pause the projector for sixty seconds. Confirm the readiness check removes lagging instances. Decide what should happen when every instance is lagging, and implement it.

**Part 6: reconnect storm.** Simulate 8,000 devices reconnecting at the same instant, each uploading 500 messages, with and without jitter. Measure peak ingestion rate and consumer backlog drain time.

**Part 7: the scaling walk.** For the price alert service from Chapter 97's exercise, produce the table in Section 99.5.6. Identify what breaks first at 10x.

**Part 8: present in fifteen minutes.** Draw the HLD for the locker network in eight minutes, then deliver one deep dive in seven. Have a partner interrupt with "trace that path" at random.

## 99.20 Further Reading

- Rajesh Nishtala et al., "Scaling Memcache at Facebook", NSDI 2013.
- Uber Engineering, "H3: Uber's Hexagonal Hierarchical Spatial Index", and the H3 documentation.
- Jay Kreps, "The Log: What every software engineer should know about real-time data's unifying abstraction".
- Apache Kafka documentation on log compaction and consumer groups.
- Chris Richardson, microservices.io, "Pattern: Transactional outbox", and the Debezium documentation.
- AWS IoT Core developer guide, on MQTT persistent sessions and device reconnection best practices.
- Redis documentation for `GEOADD` and `GEOSEARCH`.
- Chapters 2 (high level design), 13 (bulkheads), 21 (horizontal scaling), 32 (CDN), 33 and 34 (caching and invalidation), 42 (sharding), 47 (read replicas), 53 (Kafka), 57 (CQRS, of which this read model is an instance) and 73 (persistent connections) of this book.

---

**Next chapter: Chapter 100, Reliability, Failure Handling, and Security.** Phase 8: walking every box on this diagram and asking what happens when it fails, how a locker keeps working through six hours offline without letting anyone open the wrong door, and why a six-digit pickup code is weaker than it looks.
