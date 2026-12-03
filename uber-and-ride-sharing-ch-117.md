# Chapter 117: Uber and Ride Sharing

## 117.1 Problem Statement

A ride-hailing company launches in three cities with a sensible first architecture: one Spring Boot service, PostgreSQL with PostGIS, and a `drivers` table holding each driver's current position. The driver app sends its location every four seconds as an `UPDATE`. Matching a rider is a nearest-neighbour query. It works perfectly with 3,000 drivers.

Then New Year's Eve in the largest city. **41,000 drivers are online and riders request 9,000 trips per minute at a quarter past midnight.**

**Location writes alone are 10,250 `UPDATE` statements per second against one table.** Each rewrites a row, a GiST index entry, and a WAL record. Autovacuum cannot keep pace with the dead tuples, the table bloats, and update latency reaches 2.8 seconds at p99. Positions in the database are now up to 40 seconds stale, so matching dispatches drivers who have already left the neighbourhood.

**Matching saturates the same database.** One hundred and fifty nearest-neighbour queries per second run against a bloated index that is being rewritten ten thousand times per second. CPU sits at 100 percent and both reads and writes slow down together.

**1,140 trips are assigned to drivers who are already on a trip.** Two requests run concurrently, both select the same nearest available driver, both write `driver_id`, and the driver's app shows whichever write arrived last. The other rider waits for a car that is not coming.

**Surge pricing oscillates between 1.0x and 3.4x within four minutes.** It is computed on every request by counting recent requests in a 2 km radius, so drivers chase the surge, the area floods with supply, the multiplier collapses, they leave, and it spikes again. Riders quoted 2.1x are charged 3.4x because the price is computed at trip end.

**And 212 riders are charged twice.** A driver's phone loses signal in an underpass while tapping "complete trip", retries on reconnect, and the completion handler is not idempotent.

**Ride sharing is not a CRUD application with a map. It is a real-time market: a write-heavy stream of positions, a spatial index that must be fresh within seconds, a matching decision that must assign each driver exactly once, a price fixed at the moment it is quoted, and a trip that is a durable state machine driven by unreliable phones.**

## 117.2 Why This Problem Exists

**Location is a stream, not a record.** A driver's position is worth something for about ten seconds. Storing every update durably in a transactional database pays the full cost of durability for data whose value decays almost immediately.

**Nearness is two-dimensional, and ordinary indexes are one-dimensional.** A B-tree on latitude finds a horizontal strip around the planet, not a neighbourhood. Spatial queries need a spatial index, and that index has to absorb updates at stream rate, which most spatial indexes are not built for.

**A driver is a contested resource.** Many riders can see the same driver as their best option at the same instant, and exactly one may get them. That is the classic distributed concurrency problem from Chapter 51, arriving thousands of times per minute.

**Markets are local and they react.** Demand and supply are per neighbourhood and per minute, and price changes behaviour, which changes demand and supply. A naive price is a feedback loop that oscillates.

**Phones are unreliable clients.** Every action from a moving car on a cellular network can be delayed, duplicated, or lost. The server must treat each one as possibly repeated, which is Chapter 20's idempotency applied to every transition of every trip.

**And almost everything partitions by geography, but not perfectly.** A rider at the edge of one zone wants a driver from the next, airports concentrate supply, and one city centre can be busier than an entire country.

## 117.3 Real World Analogy

A taxi dispatch office before smartphones.

**A wall map with pins.** Drivers radio their position every few minutes and a clerk moves their pin. Nobody writes each position into a ledger, because a position from an hour ago is useless. **The map is the index, and it is deliberately in memory, on the wall.**

**The map is divided into numbered zones.** When a call comes in from zone 14, the dispatcher looks at zone 14 and the zones touching it, not at the whole city. That is a spatial index: turn "near this point" into "in these few buckets".

**Two dispatchers, one driver.** If two dispatchers both radio driver 7 at the same moment, the driver gets two jobs. The office fixes this in one of two ways: each zone has exactly one dispatcher, or a driver's pin is physically taken off the map by whoever assigns them, and nobody else can pick it up. **Ownership or an atomic claim. There is no third option.**

**The fare board.** On a busy night the office posts "zone 14: plus 50 percent" and updates it every ten minutes, not every call, and it writes the agreed fare on the customer's ticket when the booking is made. **A price that changes between booking and arrival is a dispute.**

**The trip book.** Each job is a line in a logbook: called, assigned, picked up, dropped off, paid. If the driver calls in "dropped off" twice, the clerk sees it is already marked and does nothing. **The logbook is the trip's state machine, and it is the only thing in the office that must never be lost.**

## 117.4 Simple Explanation

**A ride-sharing platform is five systems with very different properties, and the design works only when each is built for its own shape.**

```
LOCATION INGESTION    millions of tiny writes per minute; soft state; loss of
                      one update is harmless, staleness is not

GEOSPATIAL INDEX      "which available drivers are near this point?"
                      in memory, partitioned by geography, rebuilt from pings

MATCHING / DISPATCH   choose a driver, offer, accept; each driver assigned
                      to AT MOST ONE trip; latency matters, fairness matters

PRICING / SURGE       per-area, per-minute multiplier from supply and demand;
                      the quote is LOCKED when shown to the rider

TRIP SERVICE          durable state machine: requested, assigned, arriving,
                      in progress, completed, paid; every transition idempotent
```

**The properties each part needs:**

| Subsystem | Volume | Durability | Consistency | Latency target |
|---|---|---|---|---|
| Location ingestion | **Very high write** | Low (soft state) | Last write wins | Under 1 s to index |
| Geospatial index | High read and write | None (rebuildable) | Approximate is fine | Under 50 ms per query |
| Matching | Moderate | Assignment must persist | **Exactly one driver per trip** | Seconds |
| Surge | Low write, high read | Quotes must persist | Quote is immutable | Recomputed each minute |
| Trip | Moderate | **High** | **Strong per trip** | Under 200 ms per transition |

**The one sentence that explains most of the design:**

```
SEPARATE THE HOT, SOFT, APPROXIMATE STATE (where drivers are)
FROM THE COLD, DURABLE, EXACT STATE (what trips exist and who is on them).

Section 117.1's database put both in one table,
and every failure in it follows from that.
```

## 117.5 Technical Deep Dive

### 117.5.1 Requirements

Chapter 97's first step: pin down what is being built.

**Functional requirements**

1. Drivers go online and offline and stream their location while online.
2. A rider sees nearby available cars on a map and an estimated pickup time.
3. A rider gets a fare quote, including any surge, before requesting.
4. A rider requests a trip; the system finds a driver and offers the trip; the driver accepts or declines.
5. Both parties see each other's live position until pickup, and the rider sees the route during the trip.
6. The driver marks arrival, start, and completion; the fare is charged at completion.
7. Either party can cancel, with fees according to policy.
8. Trip history and receipts are available afterwards.

**Non-functional requirements**

| Property | Target | Why |
|---|---|---|
| Location freshness | Index reflects a ping within 1 s | Stale positions cause bad matches |
| Nearby-cars query | p99 under 50 ms | Called on every map refresh |
| Time to first offer | p95 under 3 s from request | Riders abandon slow apps |
| Assignment correctness | A driver is on at most one active trip | Section 117.1's 1,140 failures |
| Trip durability | No acknowledged transition lost | Money and safety depend on it |
| Availability | 99.99 percent for request and trip flows | A lost trip strands a person |
| Price integrity | Charged fare matches quote, within stated rules | Trust and regulation |

**Out of scope here:** driver onboarding and background checks, the payment processor itself (Chapter 121), food delivery (Chapter 96 covers its LLD), and shared or pooled rides beyond a note in Section 117.5.8.

### 117.5.2 Back of the envelope

Using Chapter 75's method, with assumptions stated so they can be challenged.

```
ASSUMPTIONS (global, peak hour)
  drivers online at peak               1,500,000
  location ping interval               4 s
  riders with the app open at peak     3,000,000
  map refresh for nearby cars          every 5 s
  trips per day                        25,000,000
  peak-to-average ratio                3x

LOCATION WRITES (Chapter 76)
  1,500,000 / 4 s                      = 375,000 writes/s
  payload ~100 bytes                   = 37.5 MB/s ingress, ~300 Mbit/s (Chapter 79)

NEARBY-CAR READS
  3,000,000 / 5 s                      = 600,000 queries/s
  -> reads exceed writes, and both are far beyond one database

TRIP REQUESTS
  25,000,000 / 86,400                  = ~290 /s average
  x 3 peak                             = ~870 /s, call it 1,000 /s
  each request: 1 quote + ~3 offer attempts + ~8 state transitions

INDEX MEMORY (Chapter 78)
  1,500,000 drivers x ~200 bytes       = 300 MB
  -> THE ENTIRE LIVE INDEX FITS IN ONE MACHINE'S RAM.
     The problem is write rate and query rate, not size.

LOCATION HISTORY (Chapter 77)
  375,000/s x 86,400 s                 = ~32 billion points/day
  x ~40 bytes compressed               = ~1.3 TB/day
  -> object storage or a time-series store, never the trip database

TRIP RECORDS
  25,000,000 x ~3 KB                   = ~75 GB/day, ~27 TB/year
```

**Three conclusions drive the architecture.** The live index is small enough to hold in memory, so it should be. Location writes and nearby reads each run in the hundreds of thousands per second, so they must be partitioned and kept off the transactional store. And trip writes are modest, around a thousand per second at peak with a few transitions each, which a sharded relational or document store handles comfortably, so the trip store can afford strong consistency.

### 117.5.3 APIs

**The driver location stream** is the highest-volume interface and uses a persistent connection (Chapter 73 for WebSockets, Chapter 70 for gRPC streaming). A new HTTP request every four seconds per driver would spend most of its bytes on headers and TLS.

```protobuf
syntax = "proto3";
package ridehail.location.v1;

message LocationUpdate {
  string driver_id     = 1;
  double lat           = 2;
  double lng           = 3;
  float  heading_deg   = 4;
  float  speed_mps     = 5;
  float  accuracy_m    = 6;
  int64  device_ts_ms  = 7;   // when the GPS fix was taken
  int64  seq           = 8;   // monotonic per driver session
  DriverStatus status  = 9;
}

enum DriverStatus {
  OFFLINE = 0;
  AVAILABLE = 1;
  EN_ROUTE_TO_PICKUP = 2;
  ON_TRIP = 3;
}

service DriverGateway {
  // Client streams locations; server streams offers and trip updates back.
  rpc Connect(stream DriverMessage) returns (stream ServerMessage);
}

message DriverMessage { oneof body { LocationUpdate location = 1; OfferReply reply = 2; } }
message ServerMessage { oneof body { TripOffer offer = 1; TripUpdate trip = 2; } }
message OfferReply    { string offer_id = 1; bool accepted = 2; }
message TripOffer     { string offer_id = 1; string trip_id = 2; double pickup_lat = 3;
                        double pickup_lng = 4; int32 eta_seconds = 5; int64 expires_at_ms = 6; }
message TripUpdate    { string trip_id = 1; string state = 2; int64 version = 3; }
```

**Rider and trip endpoints** are ordinary REST (Chapter 69), each mutating call carrying an idempotency key:

```http
POST /v1/quotes
{"pickup": {"lat": 12.9716, "lng": 77.5946},
 "dropoff": {"lat": 12.9352, "lng": 77.6245},
 "product": "STANDARD"}

201 Created
{"quote_id": "q_8f2c", "fare_minor": 41500, "currency": "INR",
 "surge_multiplier": 1.4, "pickup_eta_s": 240,
 "expires_at": "2026-12-31T18:47:30Z"}
```

```http
POST /v1/trips
Idempotency-Key: 6c0d6b1e-4a3f-4d0e-9b55-2d8f6a1c9e70
{"quote_id": "q_8f2c", "payment_method_id": "pm_23"}

202 Accepted
{"trip_id": "t_91ab", "state": "MATCHING", "version": 1}
```

```
GET  /v1/trips/{tripId}                    current state and version
POST /v1/trips/{tripId}/cancel             Idempotency-Key, reason
POST /v1/trips/{tripId}/arrive             driver; Idempotency-Key, expected_version
POST /v1/trips/{tripId}/start              driver; Idempotency-Key, expected_version
POST /v1/trips/{tripId}/complete           driver; Idempotency-Key, expected_version, odometer data
GET  /v1/nearby-drivers?lat=&lng=&product= rider map; coarse, cached, anonymised
```

**`expected_version` makes every driver transition a compare-and-set,** so a retried "complete" after the trip is already complete is recognised as a duplicate rather than applied twice, which is Section 117.1's double charge.

### 117.5.4 Data model

**Hot, soft state** lives in memory in the location and matching tier, and is rebuilt from pings if lost:

```
driver_state (in memory, keyed by driver_id)
  driver_id, lat, lng, heading, speed, status, vehicle_product,
  cell_id (H3 resolution 9), last_seq, last_seen_ms, active_trip_id

cell_index (in memory, keyed by H3 cell)
  cell_id -> set of AVAILABLE driver_ids
```

**Durable trip state** lives in a sharded store, partitioned by `city_id` so that a city's trips and its matching tier sit in the same region:

```sql
CREATE TABLE trips (
    trip_id          uuid PRIMARY KEY,
    city_id          int          NOT NULL,
    rider_id         bigint       NOT NULL,
    driver_id        bigint,
    state            text         NOT NULL,   -- see Section 117.5.10
    version          bigint       NOT NULL DEFAULT 1,
    quote_id         text         NOT NULL,
    fare_minor       bigint       NOT NULL,   -- locked from the quote
    currency         char(3)      NOT NULL,
    pickup_lat       double precision NOT NULL,
    pickup_lng       double precision NOT NULL,
    dropoff_lat      double precision,
    dropoff_lng      double precision,
    requested_at     timestamptz  NOT NULL,
    updated_at       timestamptz  NOT NULL
);

-- A driver can be on at most one active trip: enforced by the database,
-- not only by application logic. This index makes Section 117.1's
-- double assignment impossible to commit.
CREATE UNIQUE INDEX one_active_trip_per_driver
    ON trips (driver_id)
    WHERE state IN ('DRIVER_ASSIGNED', 'DRIVER_ARRIVED', 'IN_PROGRESS');

CREATE TABLE trip_events (
    trip_id          uuid         NOT NULL,
    version          bigint       NOT NULL,
    event_type       text         NOT NULL,
    idempotency_key  text         NOT NULL,
    payload          jsonb        NOT NULL,
    created_at       timestamptz  NOT NULL,
    PRIMARY KEY (trip_id, version),
    UNIQUE (trip_id, idempotency_key)
);
```

**Quotes** live in Redis with a TTL, plus a durable copy written when a trip references one. **Surge multipliers** live in Redis keyed by cell and minute. **Location history** flows through Kafka (Chapter 53) to object storage partitioned by `(city, date, hour)`, with a per-trip route table built from it for fare calculation and receipts.

### 117.5.5 High level design

```
DRIVER APP --stream--> EDGE GATEWAYS --> LOCATION SERVICE --> GEO INDEX (memory, per city shard)
                              |                  |
                              |                  +--> Kafka: driver-locations --> history, ETA training,
                              |                                                   surge supply counts
                              |
                              +<-- offers / trip updates (push)

RIDER APP --REST--> API GATEWAY --> QUOTE SERVICE --> SURGE (Redis), ETA SERVICE
                               \--> TRIP SERVICE --> trips DB (sharded by city)
                                        |
                                        +--> MATCHING SERVICE --> GEO INDEX (query)
                                        |          \--> offer via EDGE GATEWAY to driver
                                        +--> Kafka: trip-events --> payments, receipts,
                                                                    notifications, analytics
```

**The edge gateways hold millions of long-lived connections** and do almost nothing else: authenticate, decode, forward. **The location service owns the geo index.** **The trip service owns trip state and is the only writer to it.** **Matching is a function** from (request, nearby supply) to an offer, plus the atomic claim that makes the offer exclusive. Everything downstream of a trip consumes `trip-events` asynchronously, so a slow receipt mailer never slows a pickup.

### 117.5.6 Deep dive: location ingestion

**The write path must never touch a disk synchronously.** Each update goes from the driver's connection to the in-memory index in well under a second, and separately onto Kafka for everyone who needs history.

```java
@Component
public class LocationIngestor {

    private final DriverStateStore states;      // in-memory, this shard's drivers
    private final GeoIndex geoIndex;            // H3 cell -> available drivers
    private final KafkaTemplate<String, LocationUpdate> kafka;
    private final H3Core h3 = H3Core.newInstance();

    public void onUpdate(LocationUpdate u) {
        DriverState prev = states.get(u.getDriverId());

        // 1. Drop out-of-order and duplicate updates. Mobile networks deliver
        //    late packets; applying them would move the driver backwards.
        if (prev != null && u.getSeq() <= prev.lastSeq()) {
            return;
        }

        // 2. Reject physically impossible jumps (GPS glitch or spoofing).
        if (prev != null && impliedSpeedMps(prev, u) > 70.0) {
            metrics.counter("location.rejected.teleport").increment();
            return;
        }

        long cell = h3.latLngToCell(u.getLat(), u.getLng(), 9);
        DriverState next = DriverState.from(u, cell);
        states.put(next);

        // 3. Only AVAILABLE drivers are candidates for matching, so only
        //    they live in the cell index. A cell change is a move.
        geoIndex.update(u.getDriverId(),
                        prev == null ? null : prev.cellIfAvailable(),
                        next.cellIfAvailable());

        // 4. History and downstream consumers: asynchronous, keyed by driver
        //    so one driver's points stay ordered within a partition.
        kafka.send("driver-locations", u.getDriverId(), u);
    }
}
```

**Four rules for this path:**

- **Last write wins by sequence number, not by arrival time.** The device's monotonic `seq` is the ordering, because arrival order on a cellular network is arbitrary.
- **Loss is acceptable, staleness is not.** If an update is dropped, the next one arrives in four seconds. A driver who has not pinged for 20 seconds is removed from the index rather than left as a ghost.
- **Adapt the rate.** An idle driver parked for ten minutes does not need four-second pings; a driver approaching a waiting rider benefits from one-second pings because the rider is watching the car move. Rate is a client policy the server can push.
- **Smooth on the client, not the server.** GPS in dense city centres jumps between buildings. Map-matching (snapping to the road network) and a Kalman-style filter on the phone produce cleaner points and smaller payloads.

**Why Kafka is not on the critical path.** If the index were fed only from Kafka, every consumer lag spike would make the index stale, which is the exact failure in Section 117.1. The ingestor updates its own memory first and publishes in parallel; downstream consumers tolerate seconds of lag, the matcher does not.

### 117.5.7 Deep dive: geospatial indexing

**The question is always the same: given a point, which drivers are within a few kilometres?** The trick every spatial index uses is to map two-dimensional space onto cells with identifiers, so "near this point" becomes "in this small set of cells", which a hash map answers instantly.

**Why a B-tree on (lat, lng) fails.** A composite index on latitude then longitude can find all rows with latitude in a range, which is a thin horizontal band around the whole Earth, and must then filter each by longitude. The work grows with the band's population, not the neighbourhood's.

**Geohash** interleaves the bits of latitude and longitude and encodes them in base 32. Each extra character subdivides the cell into 32 smaller ones, so a shared prefix means nearby, most of the time.

| Precision | Approximate cell size | Typical use |
|---|---|---|
| 4 | 39 km x 19.5 km | Region |
| 5 | 4.9 km x 4.9 km | City district |
| 6 | 1.2 km x 0.61 km | Neighbourhood |
| 7 | 153 m x 153 m | Street block |

```
Geohash's flaw: the Z-order curve has seams.

  +--------+--------+
  | tdr1w  | tdr1y  |     Two points 20 m apart either side of a seam
  |      x | y      |     can share almost no prefix. A prefix search
  +--------+--------+     on "tdr1w" misses y entirely.
  | tdr1t  | tdr1v  |
  +--------+--------+
  FIX: always search the cell AND its 8 neighbours.
```

**Quadtrees** split a cell into four only where density demands it, so a dense city centre has small cells and a rural area has large ones. They adapt well to uneven density but are harder to distribute, because the tree's shape changes as drivers move.

**Google S2** projects the sphere onto a cube and fills each face with a Hilbert curve. Cells are close to square, the curve has better locality than a Z-order, and any region can be covered by a small set of cells at mixed levels.

**H3**, open-sourced by Uber, tiles the Earth with hexagons in sixteen resolutions (0 to 15). Its decisive property for a market is that **every neighbour of a hexagon is the same distance away.** A square has four edge neighbours and four corner neighbours at different distances; a hexagon has six, all equivalent, which makes "expand the search by one ring" and "smooth this value with its neighbours" uniform operations.

| Resolution | Average hexagon area | Average edge length | Use in this design |
|---|---|---|---|
| 7 | ~5.2 km² | ~1.2 km | Surge pricing area |
| 8 | ~0.74 km² | ~460 m | Demand forecasting |
| 9 | ~0.11 km² | ~170 m | Driver index cell |

| Scheme | Cell shape | Neighbour distance | Strength | Weakness |
|---|---|---|---|---|
| Geohash | Rectangle | Unequal | Simple strings, prefix search, built into Redis | Seams; distortion away from equator |
| Quadtree | Square, adaptive | Unequal | Adapts to density | Hard to shard; rebalancing as drivers move |
| S2 | Near-square | Unequal | Good locality; precise region covers | Cells are not uniform neighbours |
| **H3** | **Hexagon** | **Equal** | **Uniform rings; ideal for smoothing and aggregation** | Hexagons do not subdivide exactly into children |

**The index, using H3:**

```java
@Component
public class H3GeoIndex implements GeoIndex {

    private static final int RES = 9;
    private final H3Core h3 = H3Core.newInstance();     // com.uber:h3 v4
    private final ConcurrentMap<Long, Set<String>> cells = new ConcurrentHashMap<>();
    private final DriverStateStore states;              // same shard's driver state

    @Override
    public void update(String driverId, Long oldCell, Long newCell) {
        if (Objects.equals(oldCell, newCell)) return;
        if (oldCell != null) {
            cells.computeIfPresent(oldCell, (c, s) -> { s.remove(driverId); return s.isEmpty() ? null : s; });
        }
        if (newCell != null) {
            cells.computeIfAbsent(newCell, c -> ConcurrentHashMap.newKeySet()).add(driverId);
        }
    }

    /**
     * Expanding ring search: look at the pickup cell, then ring 1, ring 2...
     * until enough candidates are found or the radius cap is reached.
     * At resolution 9, k = 6 covers roughly a 2 km radius.
     */
    public List<Candidate> nearby(double lat, double lng, int wanted, int maxK) {
        long origin = h3.latLngToCell(lat, lng, RES);
        List<Candidate> found = new ArrayList<>();
        for (int k = 0; k <= maxK && found.size() < wanted * 3; k++) {
            List<Long> ring = (k == 0) ? List.of(origin) : h3.gridRingUnsafe(origin, k);
            for (long cell : ring) {
                for (String id : cells.getOrDefault(cell, Set.of())) {
                    DriverState d = states.get(id);
                    if (d != null && d.isAvailable()) {
                        found.add(new Candidate(id, haversineMeters(lat, lng, d.lat(), d.lng())));
                    }
                }
            }
        }
        // Straight-line distance is only a pre-filter. The matcher re-ranks
        // the shortlist by road ETA, because a driver 300 m away across a
        // river can be 15 minutes from the pickup.
        found.sort(Comparator.comparingDouble(Candidate::meters));
        return found.subList(0, Math.min(found.size(), wanted * 3));
    }
}
```

(`gridRingUnsafe` returns only the hexagons at exactly distance k and can fail near the twelve pentagons H3 places in the oceans; production code falls back to `gridDisk` and filters, which is what the library recommends.)

**The same idea with Redis**, which suits a single city shard and needs no custom service:

```
GEOADD drivers:available:blr 77.5946 12.9716 d:4411
GEOSEARCH drivers:available:blr FROMLONLAT 77.5950 12.9720 BYRADIUS 2 km ASC COUNT 20 WITHDIST
ZREM drivers:available:blr d:4411          # driver accepted a trip
```

Redis stores each member's 52-bit geohash as a sorted-set score and searches the nine covering cells (Chapter 35). **Note the argument order: longitude first.** Swapping it puts a Bangalore driver in the Arabian Sea, and it is the most common bug in geospatial code.

**Partitioning the index.** At 375,000 writes per second globally, the index is sharded by geography. The natural first cut is the city, because trips almost never cross cities and a city maps cleanly to a region. A very large city is split further by coarse H3 parent cells (resolution 4 or 5), assigned to shards so that each carries similar load rather than similar area (Chapter 42's lesson about skew). **A query near a shard boundary asks both shards**, which is why the matcher calls the index through a router that knows which shards a ring touches.

### 117.5.8 Deep dive: matching and dispatch

**Matching has two halves: choosing the driver, and making the choice exclusive.** Section 117.1 got the first roughly right and the second completely wrong.

**Choosing.** The simplest policy is greedy: for each request, offer the driver with the lowest ETA. It is fast and it is locally optimal and globally poor.

```
Greedy, two riders R1 and R2 arriving 1 s apart, two drivers A and B:

         A      B
  R1   2 min  3 min      Greedy gives R1 -> A (2), then R2 -> B (9).   Total 11 min.
  R2   3 min  9 min      Batched gives R1 -> B (3), R2 -> A (3).       Total  6 min.
```

**Batched matching** collects requests for a short window, a second or two, and solves the assignment for all of them together, minimising total ETA (a bipartite matching problem; the Hungarian algorithm or a min-cost flow solver, or a fast heuristic at scale). The window trades a little latency for every rider for a better result across all of them. Uber has described moving from greedy toward batched, globally optimised dispatch for exactly this reason. **Pooled rides** extend the same machinery: the solver also considers drivers already carrying a rider whose route passes near the new pickup.

**Ranking signals beyond ETA:** the driver's heading (a driver pointed away from the pickup on a one-way road is further than they look), the vehicle product, acceptance likelihood, and fairness over time so the same drivers do not receive every trip.

**Making it exclusive.** A driver may be shortlisted by many concurrent matches. The offer must claim the driver atomically, and the claim must expire if the driver does not answer.

```lua
-- KEYS[1] = driver:{id}:state   ARGV[1] = trip_id   ARGV[2] = offer ttl ms
-- Claim succeeds only if the driver is AVAILABLE and unclaimed. The claim
-- expires on its own, so a crashed matcher cannot strand a driver.
local status = redis.call('HGET', KEYS[1], 'status')
if status ~= 'AVAILABLE' then return 0 end
local ok = redis.call('SET', KEYS[1] .. ':offer', ARGV[1], 'NX', 'PX', ARGV[2])
if not ok then return 0 end
redis.call('HSET', KEYS[1], 'status', 'OFFERED')
return 1
```

**The cleaner alternative is ownership.** Because the index is already sharded by geography, each driver is owned by exactly one matching shard at a time. If all matching for a cell runs on the shard that owns it, single-threaded per shard or per cell, two matches cannot claim the same driver, because only one process can see that driver as available. Uber's early dispatch system took this path, sharding supply by S2 cell across a ring of Node.js processes using its Ringpop library (consistent hashing with SWIM gossip membership, Chapter 50). **Ownership removes the race; an atomic claim survives it.** Most designs use both: ownership for the common case and a claim for the boundaries.

**The database is the last line of defence.** Even with both, the trip service's accept transition is a conditional update, and the partial unique index from Section 117.5.4 rejects any second active trip for a driver:

```java
@Transactional
public AcceptResult accept(UUID tripId, long driverId, String offerId, long expectedVersion) {
    int updated = jdbc.update("""
        UPDATE trips
           SET driver_id = ?, state = 'DRIVER_ASSIGNED',
               version = version + 1, updated_at = now()
         WHERE trip_id = ? AND state = 'MATCHING' AND version = ?
        """, driverId, tripId, expectedVersion);

    if (updated == 0) {
        // The trip moved on: rider cancelled, offer expired and went to
        // another driver, or this is a duplicate accept. Release the driver.
        return AcceptResult.STALE;
    }
    // If the driver somehow already holds an active trip, the partial
    // unique index throws here and the transaction rolls back.
    events.append(tripId, expectedVersion + 1, "DRIVER_ASSIGNED", offerId);
    return AcceptResult.ACCEPTED;
}
```

**The offer loop.** Offer to the best driver with a 10 to 15 second timeout. On decline or timeout, release the claim and offer to the next candidate, refreshing the shortlist if the first one is now old. After a bounded number of attempts or about a minute, move the trip to `NO_DRIVERS_AVAILABLE` and tell the rider, rather than retrying forever.

### 117.5.9 Deep dive: surge pricing

**Surge is a feedback controller, not a formula.** Its job is to raise price where demand exceeds supply, which both rations demand and attracts drivers, and to do so without the oscillation of Section 117.1.

```
Every minute, per H3 resolution-7 cell:

  demand  = trip requests + riders who opened the app and looked at a price
  supply  = AVAILABLE drivers + drivers finishing a trip nearby within ~5 min
  ratio   = demand / max(supply, 1)

  raw multiplier   = curve(ratio)                  e.g. 1.0 below ratio 1.2, rising after
  spatial smooth   = blend with the 6 neighbours   (hexagons make this uniform)
  temporal smooth  = EMA with the previous minute  (damps oscillation)
  hysteresis       = only step down after N stable minutes
  clamp            = within [1.0, regulatory or policy cap]
```

**Why each step exists.** Spatial smoothing stops a sharp price edge one street wide, which drivers can game and riders can walk across. Temporal smoothing and hysteresis stop Section 117.1's oscillation, where the price reacted faster than supply could physically move. The cap is often a legal requirement during emergencies.

**The pipeline** is a stream job (Kafka Streams or Flink) reading `driver-locations` for supply and `quote-requests` and `trip-events` for demand, windowed per cell per minute, writing the multiplier to Redis and publishing it so quote servers cache it locally. Surge is computed once per cell per minute, not once per request, so its cost is independent of request volume.

**The quote is the contract.** A rider sees a price, and that price is locked:

```java
public record Quote(String quoteId, long riderId, long fareMinor, String currency,
                    double surgeMultiplier, long cellId, Instant expiresAt, String signature) {}

@Service
public class QuoteService {

    public Quote create(long riderId, LatLng pickup, LatLng dropoff, Product product) {
        long cell = h3.latLngToCell(pickup.lat(), pickup.lng(), 7);
        double surge = surgeCache.multiplierFor(cell);          // local cache, refreshed each minute
        RouteEstimate route = eta.estimate(pickup, dropoff);   // distance and duration
        long fare = pricing.fare(product, route, surge);

        Quote q = new Quote(newId(), riderId, fare, "INR", surge, cell,
                            Instant.now().plus(Duration.ofMinutes(2)), null);
        Quote signed = signer.sign(q);
        redis.opsForValue().set("quote:" + q.quoteId(), json(signed), Duration.ofMinutes(5));
        return signed;
    }

    public Quote redeem(String quoteId, long riderId) {
        Quote q = parse(redis.opsForValue().get("quote:" + quoteId));
        if (q == null || q.riderId() != riderId || Instant.now().isAfter(q.expiresAt())
                || !signer.verify(q)) {
            throw new QuoteExpiredException();   // client fetches a fresh quote
        }
        return q;
    }
}
```

**The trip stores the quoted fare**, and completion charges that fare unless the trip changes materially (a new destination, a long detour), in which case the change rule is explicit. Uber's move to upfront pricing is this idea at product level.

### 117.5.10 Deep dive: the trip state machine

**A trip is a durable state machine, and every transition is a compare-and-set with an idempotency key.** That is the whole of Chapter 59's lesson applied to one entity: state persisted after every step, transitions idempotent, timers durable.

```mermaid
stateDiagram-v2
    [*] --> MATCHING: rider requests with valid quote
    MATCHING --> DRIVER_ASSIGNED: driver accepts
    MATCHING --> NO_DRIVERS: attempts exhausted
    MATCHING --> CANCELLED: rider cancels
    DRIVER_ASSIGNED --> DRIVER_ARRIVED: driver at pickup
    DRIVER_ASSIGNED --> MATCHING: driver cancels, rematch
    DRIVER_ASSIGNED --> CANCELLED: rider cancels, fee may apply
    DRIVER_ARRIVED --> IN_PROGRESS: trip started
    DRIVER_ARRIVED --> CANCELLED: rider no-show timeout
    IN_PROGRESS --> COMPLETED: driver completes
    COMPLETED --> PAID: payment captured
    COMPLETED --> PAYMENT_FAILED: capture declined
    PAYMENT_FAILED --> PAID: retry or new method
    NO_DRIVERS --> [*]
    CANCELLED --> [*]
    PAID --> [*]
```

```
                 +--> NO_DRIVERS
                 |
 [request] --> MATCHING --accept--> DRIVER_ASSIGNED --arrive--> DRIVER_ARRIVED --start--> IN_PROGRESS
                 ^   |                 |   |                        |                       |
                 |   +--cancel--+      |   +--cancel (fee?)--+      +--no-show--+        complete
                 +--driver cancels-----+                     |                  |           v
                                                             v                  v       COMPLETED
                                                         CANCELLED <------------+           |
                                                                                    capture |
                                                                       PAYMENT_FAILED <--+--+--> PAID
```

```java
@Transactional
public Trip transition(UUID tripId, Transition t, long expectedVersion, String idemKey) {
    // Duplicate request: the same idempotency key already produced an event.
    Optional<TripEvent> prior = events.findByKey(tripId, idemKey);
    if (prior.isPresent()) {
        return trips.find(tripId);                     // replay: same answer, no new effect
    }

    Trip trip = trips.find(tripId);
    if (!t.allowedFrom(trip.state())) {
        throw new IllegalTransitionException(trip.state(), t);
    }

    int updated = trips.compareAndSet(tripId, expectedVersion, t.target());
    if (updated == 0) {
        throw new ConcurrentModificationException("trip " + tripId + " changed");
    }
    // Same transaction: the event row and the state change commit together.
    // An outbox relay publishes trip_events to Kafka (Chapter 56).
    events.append(tripId, expectedVersion + 1, t.name(), idemKey);
    return trips.find(tripId);
}
```

**Section 117.1's double charge is gone for two independent reasons.** The retried "complete" carries the same idempotency key, so it returns the stored result. And even without the key, the second attempt's `expectedVersion` is stale, so the compare-and-set fails. Payment is a consumer of the `COMPLETED` event, keyed by trip id with the processor's own idempotency key (Chapter 121), so it too cannot charge twice.

**Durable timers** drive the transitions nobody triggers: the offer that expires, the rider who never appears at pickup, the trip stuck in `MATCHING`. These belong in a workflow engine or a timer table polled by a scheduler, never in an in-memory `ScheduledExecutorService` that a deploy erases. Uber built Cadence, later forked as Temporal, partly for this class of long-running, timer-driven business process.

**Payment never blocks the trip.** The rider is out of the car when the trip completes; a slow or failed capture becomes `PAYMENT_FAILED`, retried asynchronously and surfaced to the rider later. Coupling trip completion to the payment processor's availability would turn a processor incident into stranded drivers who cannot accept their next trip.

### 117.5.11 Scaling

**Partition everything by city first.** Trips, matching, surge, and the live index are all city-local, so each city (or group of small cities) maps to a cell of the architecture in one region. A failure or a bad deploy affects one city, not the planet, which is the blast-radius argument behind cell-based architecture.

**Split hot cities by load, not area.** A city centre can be denser than an entire small city. Divide large cities into coarse H3 parent cells and assign them to index and matching shards by measured load, rebalancing when the evening commute moves demand from offices to homes.

**Serve the rider map from a coarse snapshot.** The 600,000 nearby-car reads per second from Section 117.5.2 do not need per-request precision; the map shows approximate positions and is redrawn every few seconds. Each index shard publishes a per-cell snapshot every one or two seconds (car positions rounded, driver ids replaced by ephemeral tokens), and an edge cache answers map queries from it. **The exact index serves the matcher; the approximate snapshot serves eyeballs.**

**Keep the edge gateways dumb and many.** They hold connections, which makes them stateful in Chapter 24's sense: a gateway restart drops thousands of drivers who must reconnect. Drain connections gradually during deploys, spread reconnects with jitter (Chapter 61), and route a reconnecting driver to any gateway, since driver state lives in the location tier, not the gateway.

**The trip store** at around a thousand requests per second and a few thousand transitions per second is comfortable for a sharded relational store or a document store with conditional writes. Uber has written about building Schemaless, an append-only sharded layer over MySQL, and later Docstore, for this class of data.

### 117.5.12 Failure handling

| Failure | Effect | Handling |
|---|---|---|
| Location shard crashes | Its drivers vanish from the index | Restart or fail over; **the index refills from the next pings within seconds**, because it is soft state |
| Kafka lag | History and surge go stale | Matching unaffected (it reads memory); surge holds the last value, then decays toward 1.0 |
| Matching shard crashes mid-offer | Offers in flight are orphaned | Claims carry a TTL and expire; the trip's durable timer re-enters matching |
| Driver phone offline | No pings, no replies | Removed from index after ~20 s; offers time out; active trip continues and reconciles on reconnect |
| Duplicate driver action | Retried "start" or "complete" | Idempotency key plus version compare-and-set |
| Payment processor down | Captures fail | Trips still complete; captures retry with backoff; `PAYMENT_FAILED` path |
| Surge pipeline down | No new multipliers | Quote service uses last known values with a maximum age, then falls back to 1.0x |
| Whole region down | City's trips unreachable | Fail over the city to a standby region; trip DB replicated; in-flight trip state reconciled |

**Region failover with trips in progress** is the hard case. The live index can be rebuilt in seconds from pings that start flowing to the new region, but in-flight trips need their state. Uber has described an approach where the driver's phone holds an encrypted digest of the current trip state, so that if a datacenter fails over before replication catches up, the phone can replay it to the new region. **The phone becomes a replica of last resort**, which is an unusual and very effective use of the one component that is always present during the trip.

## 117.6 Architecture Diagram

```mermaid
graph TB
    DA[Driver app<br/>pings every 4 s] -->|bidirectional stream| EG[Edge gateways<br/>millions of connections]
    RA[Rider app] -->|REST| AG[API gateway]

    EG --> LS[Location service<br/>sharded by city and H3 parent cell]
    LS --> GI[(Geo index in memory<br/>H3 res 9 cell to drivers)]
    LS -->|async| K1[[Kafka: driver-locations]]

    AG --> QS[Quote service]
    QS --> SC[(Redis: surge per cell<br/>and signed quotes)]
    QS --> ETA[ETA and routing service]

    AG --> TS[Trip service<br/>the only writer of trip state]
    TS --> TDB[(Trips DB<br/>sharded by city)]
    TS --> MS[Matching service<br/>batched assignment]
    MS -->|nearby query| GI
    MS -->|atomic claim| CL[(Driver claims<br/>TTL)]
    MS -->|offer| EG

    TDB -->|outbox| K2[[Kafka: trip-events]]
    K2 --> PAY[Payments]
    K2 --> NOT[Notifications]
    K2 --> AN[Analytics and receipts]

    K1 --> SURGE[Surge stream job<br/>per cell per minute]
    K2 --> SURGE
    SURGE --> SC
    K1 --> HIST[(Location history<br/>object storage)]
    GI -->|snapshot every 1 to 2 s| MAP[Rider map cache<br/>coarse, anonymised]
    AG --> MAP
```

```
 DRIVER APP ==stream==> EDGE GATEWAYS ==> LOCATION SERVICE ==> GEO INDEX (memory, H3 res 9)
      ^                       |                 |                   |           |
      |  offers, trip updates |                 +--> Kafka          |           +--> map snapshot
      +-----------------------+                 |  driver-locations |                 (coarse, 1-2 s)
                              ^                 |      |            |                     ^
                              |                 |      +--> SURGE JOB (per cell/min)      |
                              |                 |      |        |                         |
                              |                 |      +--> history (object storage)      |
                              |                 |               v                         |
 RIDER APP --REST--> API GATEWAY --> QUOTE SVC ---------> REDIS (surge, signed quotes)    |
                         |  \                                                             |
                         |   +------------------------------------------------------------+
                         v
                    TRIP SERVICE --CAS--> TRIPS DB (by city) --outbox--> Kafka trip-events
                         |                                                    |
                         v                                                    +--> payments
                    MATCHING SERVICE --query--> GEO INDEX                     +--> notifications
                         |--atomic claim (TTL)--> claims                      +--> receipts, analytics
                         +--offer--> EDGE GATEWAYS --> driver

  HOT, SOFT, APPROXIMATE (memory) .......... where drivers are
  COLD, DURABLE, EXACT (database) .......... what trips exist and who is on them
```

## 117.7 Request Flow

```mermaid
sequenceDiagram
    participant R as Rider app
    participant Q as Quote service
    participant T as Trip service
    participant M as Matching
    participant G as Geo index
    participant E as Edge gateway
    participant D as Driver app

    R->>Q: POST /quotes (pickup, dropoff)
    Q->>Q: surge for cell (local cache), ETA, fare
    Q-->>R: quote q_8f2c, 1.4x, expires in 2 min
    R->>T: POST /trips (quote_id, Idempotency-Key)
    T->>T: redeem quote, insert trip MATCHING v1
    T-->>R: 202 trip t_91ab MATCHING
    T->>M: match(t_91ab, pickup)
    M->>G: nearby(pickup, k rings)
    G-->>M: 18 candidates by distance
    M->>M: re-rank by road ETA, batch with concurrent requests
    M->>M: atomic claim on driver 4411 (TTL 15 s)
    M->>E: offer to 4411
    E->>D: TripOffer (expires in 15 s)
    D->>E: accept
    E->>T: accept(t_91ab, 4411, expected v1)
    T->>T: CAS MATCHING v1 to DRIVER_ASSIGNED v2
    T-->>R: push: driver assigned, live position follows
    Note over D,T: arrive, start, complete: each a CAS with an idempotency key
    D->>T: complete (key K9, expected v4)
    T->>T: CAS to COMPLETED v5, outbox event
    D->>T: complete again after tunnel (key K9)
    T-->>D: same result, no new event
    T--)R: receipt after payment consumer captures the quoted fare
```

1. **The quote is created first and locked**, so the price the rider accepts is the price on the trip.
2. **Trip creation is idempotent** on the rider's key and returns immediately in `MATCHING`; matching runs asynchronously and progress is pushed.
3. **The geo index returns a distance shortlist, and the matcher re-ranks by road ETA**, ideally across a small batch of concurrent requests.
4. **The offer claims the driver atomically with a TTL**, so a second matcher cannot offer the same driver and a crash cannot strand one.
5. **Accept is a compare-and-set on the trip's version**, backed by the database's one-active-trip constraint.
6. **Every later transition is idempotent**, so the retried completion produces the stored answer, not a second charge.

## 117.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Edge gateways | Hold driver and rider connections | Deploy drops thousands of connections at once | Gradual drain, jittered reconnects, stateless routing |
| Location ingestor | Apply pings to memory, publish to Kafka | Out-of-order pings move drivers backwards | Per-driver sequence numbers, last write wins by `seq` |
| Geo index | Cell to available drivers | Ghost drivers from missed offline events | Expiry after ~20 s without a ping |
| Index router | Finds shards a search ring touches | Boundary queries miss drivers next door | Query every shard the ring intersects |
| Matching service | Choose and offer a driver | Double assignment under concurrency | Shard ownership plus atomic claim plus DB constraint |
| Driver claim | Make an offer exclusive | Claim never released after a crash | TTL on the claim |
| ETA service | Road-network travel time | Straight-line distance used instead | Distance only as pre-filter; rank by ETA |
| Surge job | Multiplier per cell per minute | Oscillation; sharp edges | Spatial and temporal smoothing, hysteresis, caps |
| Quote service | Lock a price | Price recomputed at trip end | Signed quote with expiry stored on the trip |
| Trip service | Durable state machine | Duplicate transitions from retries | Idempotency key plus version compare-and-set |
| Timer scheduler | Offer expiry, no-shows, stuck trips | In-memory timers lost on deploy | Durable timers or workflow engine |
| Outbox relay | Publish trip events | Event lost between DB commit and Kafka | Transactional outbox (Chapter 56) |
| Payment consumer | Capture fare after completion | Double capture | Processor idempotency key derived from trip id |

## 117.9 Production Example

**H3.** Uber open-sourced H3 in 2018 and has described using it for dividing cities into hexagonal areas for pricing and market analysis. The motivation published with it is the one in Section 117.5.7: hexagons have uniform neighbours, so smoothing, aggregation, and ring expansion behave the same in every direction, which squares and rectangles cannot offer.

**Ringpop and early dispatch.** In public talks about scaling its real-time market platform around 2015, Uber described a dispatch system in Node.js that indexed supply using Google's S2 cells and distributed ownership across processes with Ringpop, its library for consistent hashing over SWIM gossip membership. It is the ownership approach from Section 117.5.8: route all work for a region of the map to the process that owns it. The same talks describe keeping trip state recoverable from the driver's phone during datacenter failover.

**Storage.** Uber's engineering blog describes Schemaless, a sharded, append-only datastore built on MySQL, created when trip data outgrew a single PostgreSQL instance, and later Docstore. It also published a widely read post on its reasons for moving from PostgreSQL to MySQL, which centred on write amplification and replication behaviour under heavy update load, the same class of problem as Section 117.1's location table.

**Push.** Uber has written about RAMEN, its real-time push platform for delivering trip updates and offers to apps over long-lived connections, later moved to gRPC bidirectional streaming. It is Section 117.5.3's gateway at production scale.

**ETA.** Uber's DeepETA post describes predicting arrival times by combining a routing engine's estimate with a deep learning model that corrects its residual error. That split, a physical route estimate plus a learned correction, is the standard shape for the ETA service in Section 117.6.

**Workflows.** Uber built Cadence for durable, long-running workflows with timers and retries; its authors later founded Temporal on a fork of it. Section 117.5.10's durable timers are exactly that problem.

## 117.10 Advantages

- **Separating soft from durable state** lets each be built for its own load: memory for 375,000 pings per second, a transactional store for a thousand trips per second.
- **The live index is self-healing,** because it is rebuilt from the next round of pings after any failure.
- **Hexagonal cells make spatial operations uniform,** so ring search and surge smoothing need no special cases.
- **Geographic partitioning gives locality and blast-radius isolation** in the same decision.
- **Ownership plus an atomic claim plus a database constraint** makes double assignment impossible rather than unlikely.
- **Locked quotes make pricing predictable** and disputes rare.
- **An idempotent, versioned state machine** absorbs every retry a mobile network produces.
- **Asynchronous downstream consumers** keep payments, receipts, and analytics off the pickup's critical path.

## 117.11 Limitations

- **In-memory indexes lose data on crash,** acceptable only because the data is soft and refills in seconds.
- **Geographic shards are unevenly loaded** and the load moves with the time of day.
- **Shard boundaries complicate queries,** since a pickup near an edge needs two shards.
- **Batched matching adds latency** for every rider in exchange for better global outcomes.
- **Surge is a controller that can still misbehave** around events, outages, and emergencies, and needs human override.
- **Straight-line distance is a poor proxy** for travel time, so the ETA service becomes a critical dependency.
- **Location data is sensitive.** Storing billions of points per day creates privacy and retention obligations that the architecture must honour.
- **Region failover with in-flight trips** remains genuinely hard and needs explicit design.

## 117.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| In-memory geo index | Microsecond queries, stream-rate updates | Lost on crash (refills from pings) | Section 117.1's database melts |
| H3 hexagons | Uniform neighbours, clean smoothing | Hexagons do not nest exactly | Edge and corner special cases everywhere |
| Geohash in Redis | Simple, built in, no custom service | Seams; per-shard only; rectangle distortion | A custom index to build and run |
| Partition by city | Locality, blast-radius isolation | Uneven load; cross-city trips need care | Global hot spots and global outages |
| Batched matching | Lower total ETA across riders | A second or two of added latency | Greedy assignments, locally optimal, globally poor |
| Shard ownership of drivers | No assignment race in the common case | Rebalancing ownership is complex | Every offer needs a distributed claim |
| Atomic claim with TTL | Safe at boundaries and after crashes | One extra round trip per offer | Double assignment at shard edges |
| Surge smoothing and hysteresis | Stable prices, fewer games | Slower reaction to real changes | Oscillation as drivers chase price |
| Locked quotes | Predictable fare | Platform absorbs price movement after the quote | Disputes, refunds, regulatory risk |
| Payment after completion, async | Trip never blocked by processor | Some fares fail to capture | Processor outages strand drivers |

The trade at the centre: **precision where it is owed, approximation everywhere else.** The assignment of a driver and the fare charged are exact, durable, and serialised. The positions on the map, the candidate shortlist, and the surge value are approximate, in memory, and recomputed constantly. Treat the approximate data exactly and the system cannot keep up; treat the exact data approximately and you charge people twice.

## 117.13 Common Mistakes

- **Writing every location ping to the transactional database,** paying full durability for data worthless in ten seconds.
- **Applying pings in arrival order** rather than device sequence order.
- **Searching one geohash cell** and missing drivers across the seam.
- **Passing latitude where longitude belongs** in Redis GEO commands.
- **Ranking by straight-line distance** instead of road ETA.
- **No atomic claim on the driver,** so concurrent matches double-assign.
- **Claims without a TTL,** so a crashed matcher strands drivers as permanently "offered".
- **Computing surge per request** instead of per cell per minute.
- **No smoothing or hysteresis on surge,** causing oscillation.
- **Computing the fare at trip end** rather than locking the quote.
- **Non-idempotent trip transitions,** so tunnel retries double-charge.
- **In-memory timers** for offer expiry and no-shows.
- **Coupling trip completion to payment capture.**
- **Feeding the matcher's index only from Kafka,** so consumer lag becomes stale matches.

## 117.14 Interview Questions

1. Estimate the location write rate and the size of the live index. What do the two numbers tell you about the design?
2. Why is a B-tree on latitude and longitude a poor spatial index?
3. Compare geohash, quadtrees, S2, and H3. Why might a ride-sharing company prefer hexagons?
4. How do you find drivers near a point that lies on a cell boundary?
5. Two riders' requests select the same driver concurrently. Walk through every mechanism that prevents double assignment.
6. Why might batched matching beat greedy nearest-driver assignment?
7. How would you compute surge pricing, and how do you stop it oscillating?
8. A driver taps "complete trip" in a tunnel and the request is retried three times. What happens?
9. How would you shard the system, and what happens at shard boundaries and in very dense city centres?
10. A region fails with 40,000 trips in progress. How do you recover them?
11. How would you serve 600,000 nearby-car map queries per second?
12. Where should payment happen relative to trip completion, and why?

## 117.15 Production Best Practices

- **Keep live location in memory, partitioned by geography,** and stream history to cheap storage asynchronously.
- **Order location updates by device sequence number** and drop stale or physically impossible ones.
- **Expire drivers who stop pinging** so the index never contains ghosts.
- **Use a cell-based spatial index and always search neighbouring cells.**
- **Pre-filter by distance, rank by road ETA.**
- **Make offers exclusive with an atomic, expiring claim,** and back it with a database constraint.
- **Consider batched assignment** once request density makes greedy choices conflict.
- **Compute surge per cell per minute** with spatial and temporal smoothing and hard caps.
- **Lock prices in signed, expiring quotes** stored on the trip.
- **Model the trip as a versioned state machine** with idempotency keys on every transition.
- **Use durable timers** for every transition triggered by the absence of an action.
- **Publish trip events through a transactional outbox** and keep payments, receipts, and analytics asynchronous.
- **Isolate cities into cells** so failures and deploys have a bounded blast radius.
- **Rehearse region failover with trips in progress,** not only with an idle system.
- **Set retention and access policies for location history** from day one.

## 117.16 Summary

A ride-sharing platform looks like a map with a database behind it, and Section 117.1 shows what happens when it is built that way: a city's worth of drivers pinging every four seconds produced ten thousand updates per second against one table, the bloated index made every position stale, concurrent matches assigned the same driver to different riders, the surge price swung wildly, and retried completions charged riders twice. None of these were bugs in the usual sense. They were the consequence of treating five systems with completely different shapes as one.

**The design begins with the estimate.** Hundreds of thousands of location writes and nearby-car reads per second, against a live index that fits in a few hundred megabytes, means the index belongs in memory, partitioned by geography, and rebuilt from pings rather than recovered from disk. Trip writes, by contrast, are a few thousand per second, small enough for a sharded transactional store that can afford strong consistency. Separating the hot, soft, approximate state of where drivers are from the cold, durable, exact state of what trips exist is the single decision that makes everything else tractable.

**Spatial indexing turns "near this point" into "in these few cells".** Geohash does it with interleaved bits and prefix strings and needs neighbour cells searched to cover its seams; quadtrees adapt to density but are hard to distribute; S2 has excellent locality; H3's hexagons give every neighbour the same distance, which makes ring searches and the spatial smoothing of prices uniform. The index produces a distance shortlist, and road ETA decides the ranking.

**Matching must be both good and exclusive.** Batched assignment beats greedy nearest-driver selection once requests compete for the same drivers, and exclusivity comes in layers: geographic ownership removes most races, an atomic claim with a TTL handles boundaries and crashes, and a partial unique index in the trip store makes a second active trip for one driver impossible to commit.

**Price and trip are contracts.** Surge is a per-cell, per-minute controller with smoothing, hysteresis, and caps, and the fare a rider sees is locked into a signed, expiring quote carried by the trip. The trip itself is a durable state machine whose every transition is a versioned compare-and-set with an idempotency key, whose timeouts are durable timers, and whose events flow through an outbox to payments and receipts that never block the ride. That is Chapter 59's discipline applied to a single entity that a person is sitting inside.

## 117.17 Quick Revision Notes

- **Five subsystems:** location ingestion, geo index, matching, pricing, trip state. **Different shapes, different stores.**
- **Estimate:** ~375,000 pings/s, ~600,000 map reads/s, **live index ~300 MB: fits in RAM.** Trips ~1,000/s peak.
- **Location is soft state:** memory first, Kafka for history, **order by device sequence**, expire after ~20 s.
- **Spatial index = point to cells.** Geohash (seams: **search 9 cells**), quadtree (adaptive), S2 (Hilbert), **H3 (hexagons, uniform neighbours)**.
- **Redis GEO: longitude first.**
- **Distance pre-filters; ETA ranks.**
- **Batched matching** minimises total ETA across concurrent requests.
- **Exclusive assignment in three layers:** shard ownership, **atomic claim with TTL**, **DB partial unique index**.
- **Surge:** per cell per minute; **spatial + temporal smoothing, hysteresis, caps.**
- **Quote is locked:** signed, expiring, stored on the trip.
- **Trip = versioned state machine;** every transition **CAS + idempotency key**; **durable timers**; outbox events.
- **Payment never blocks trip completion.**
- **Partition by city;** split hot cities by load; boundary queries hit two shards.
- **Map view from coarse snapshots,** matcher from the exact index.

## 117.18 Mini Quiz

1. Why does the live driver index belong in memory rather than in the database?
2. A rider requests a pickup exactly on a geohash cell boundary and the nearest driver is 30 metres away in the adjacent cell. What goes wrong, and what is the fix?
3. Why do hexagons suit surge pricing better than squares?
4. Name three independent mechanisms that prevent a driver being assigned to two trips.
5. Why is surge computed per cell per minute rather than per request?
6. The driver's "complete trip" request is retried after a timeout. Why is the rider not charged twice?
7. The Kafka cluster carrying location updates lags by 90 seconds. What breaks and what does not?

**Answers**

1. Because the data's properties match memory and contradict a transactional store. The estimate says the whole index is a few hundred megabytes, so it fits comfortably in RAM, while the write rate is hundreds of thousands of updates per second, which in a relational database means row rewrites, index rewrites, WAL, and vacuum pressure for every ping, exactly Section 117.1's collapse. Durability buys nothing here: a position is stale within seconds, and if a shard crashes, the next round of pings rebuilds its index within about four seconds. Paying for durability on data that heals itself faster than a database could recover it is pure cost. The durable record of where a trip went is still kept, but asynchronously through Kafka into cheap storage, off the matching path.

2. A prefix search on the rider's geohash cell finds only drivers in that cell, and geohash's Z-order curve means two points either side of a seam can share almost none of their prefix, so the driver 30 metres away is simply not returned. The matcher then offers a driver hundreds of metres further away, or reports no drivers at all in a sparse area. The fix is to always search the cell and its eight neighbours, then filter the candidates by exact distance, which is what Redis's GEOSEARCH does internally. With H3 the equivalent is an expanding ring search from the pickup cell, and at a shard boundary the router must also query the neighbouring shard, since the adjacent cell may belong to a different process.

3. Because surge depends on comparing and blending each area with its surroundings, and a hexagon's six neighbours are all at the same distance from its centre, while a square has four edge neighbours and four corner neighbours at different distances. Smoothing a hexagon's multiplier with its neighbours therefore weights every direction equally without special cases, and expanding outward ring by ring produces roughly circular regions rather than diamonds or squares. That uniformity prevents artefacts such as a sharp price change along one street or a diagonal bias in how demand spreads, both of which drivers and riders notice and exploit. Hexagons do not subdivide perfectly into smaller hexagons, which is their cost, but for aggregation and smoothing at a fixed resolution they are the better shape.

4. First, geographic ownership: each driver is owned by exactly one matching shard, so in the common case only one process can see that driver as available. Second, an atomic claim when making the offer, such as a Redis script that checks the driver is available and sets an offer key with `NX` and a TTL, so two matchers at a shard boundary cannot both offer the same driver, and a crashed matcher's claim expires by itself. Third, the trip store: accept is a compare-and-set on the trip's state and version, and a partial unique index on `driver_id` over active states makes a second active trip for the same driver impossible to commit. Each layer catches what the previous one can miss, and the last one is enforced by the database rather than by any code path that might have a bug.

5. Because per-request computation makes the price's cost and its volatility both scale with request volume, which is backwards. Counting recent requests in a radius on every request means the busiest moments generate the most expensive queries, and the value reacts instantly to small fluctuations, so drivers respond to a spike, flood the area, the price collapses, they leave, and it spikes again, which is Section 117.1's oscillation. Computing once per cell per minute in a stream job makes the cost constant, and it creates a natural place to apply spatial smoothing with neighbouring cells, temporal smoothing with the previous minute, hysteresis before stepping down, and caps. Quote servers then read a cached value that is consistent for everyone in the cell for that minute, which is also fairer.

6. Two independent mechanisms. The retry carries the same idempotency key as the original, and the trip service finds the event already recorded under that key and returns the stored result without applying any new effect. Even without the key, the retry carries an `expected_version` that is now stale, because the first attempt already advanced the trip from `IN_PROGRESS` to `COMPLETED`, so the compare-and-set updates zero rows and no second completion event is written. Payment is triggered by the single `COMPLETED` event through the outbox, and the payment consumer passes an idempotency key derived from the trip id to the processor, so even a redelivered event cannot capture twice.

7. History, surge, and anything else that consumes the topic go stale: the surge job sees supply from ninety seconds ago, location history is delayed, and analytics lag. Matching does not break, because the ingestor updates the in-memory index first and publishes to Kafka in parallel, so the index the matcher reads is still current within a second. That separation is deliberate: if the index were fed from Kafka, consumer lag would directly become stale matching, and drivers would be dispatched from where they were a minute and a half ago. The surge service should hold its last value while its input is stale and decay toward 1.0 if the staleness persists, rather than computing a multiplier from data it knows is old.

## 117.19 Hands-on Exercise

**Part 1: reproduce Section 117.1.** Create a PostgreSQL table of 20,000 drivers with a PostGIS point and a GiST index. Drive 5,000 location updates per second and run nearest-neighbour queries concurrently. Record update latency, query latency, and table bloat over ten minutes.

**Part 2: build the in-memory index.** Implement Section 117.5.7's H3 index with the `com.uber:h3` library. Feed it the same update stream and measure update and query latency. Confirm that killing and restarting it refills the index from the next pings.

**Part 3: geohash seams.** Store drivers in Redis with `GEOADD`. Write a naive search over a single geohash prefix and a correct `GEOSEARCH`. Place a rider and a driver either side of a cell boundary and show the naive search misses the driver.

**Part 4: double assignment.** Run two matchers concurrently against the same set of drivers without a claim and count drivers assigned twice. Add the Redis claim script with a TTL, then the partial unique index, and confirm the count reaches zero. Kill a matcher mid-offer and confirm the claim expires.

**Part 5: greedy versus batched.** Generate 200 riders and 200 drivers in a dense area arriving over 60 seconds. Compare total and p95 pickup ETA under greedy assignment and under a two-second batch solved with the Hungarian algorithm.

**Part 6: surge stability.** Simulate drivers who move toward higher multipliers with a two-minute lag. Compute surge per request and plot the oscillation. Add per-minute computation, neighbour smoothing, an EMA, and hysteresis, and plot again.

**Part 7: the tunnel retry.** Implement the trip state machine with versions and idempotency keys. Script a client that sends "complete" three times with the same key and different delays, and confirm exactly one `COMPLETED` event and one capture.

**Part 8: durable timers.** Implement offer expiry and rider no-show as rows in a timer table polled by a scheduler. Restart the service mid-offer and confirm the expiry still fires.

## 117.20 Further Reading

- Uber Engineering, "H3: Uber's Hexagonal Hierarchical Spatial Index", and the H3 documentation at h3geo.org, for resolutions, ring operations, and the reasons for hexagons.
- Matt Ranney's talks on scaling Uber's real-time market platform, for the dispatch architecture, S2 cells, Ringpop, and phone-held trip state during failover.
- Uber Engineering's posts on Schemaless, Docstore, and "Why Uber Engineering Switched from Postgres to MySQL", for trip storage under heavy write load.
- Uber Engineering, "Uber's Real-Time Push Platform", for the RAMEN connection layer.
- Uber Engineering, "DeepETA: How Uber Predicts Arrival Times Using Deep Learning".
- The Cadence and Temporal documentation, for durable workflows and timers.
- Google's S2 Geometry library documentation, for the Hilbert-curve cell hierarchy.
- The Redis documentation for `GEOADD` and `GEOSEARCH`.
- *Designing Data-Intensive Applications*, Martin Kleppmann, on partitioning and on linearizable compare-and-set.
- Chapters in this book: 20 (Idempotency), 35 (Redis), 42 (Sharding), 50 (Consistent Hashing), 51 (Distributed Locks), 53 (Kafka), 56 (Event Driven Architecture and the outbox), 59 (Saga Pattern), 73 (WebSockets), 75 to 79 (estimation), 96 (Food Delivery, the LLD counterpart), 116 (Airbnb, for geo search over static listings), 121 (Payment Gateway), and 128 (Apple AirTags, for a different location-ingestion problem).

---

**Next chapter: Chapter 118, Tinder.** A different geospatial problem: instead of matching one rider to the nearest driver once, generating a personalised deck of nearby people for every user, never showing a profile twice, and detecting mutual likes exactly once when two people swipe on each other at the same moment.
