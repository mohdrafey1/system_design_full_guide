# Chapter 98: API and Database Design in an Interview

## 98.1 Problem Statement

The parcel locker pilot from Chapter 97 had a second problem, and it surfaced in its first peak-season week.

**340 parcels arrived at lockers with no space for them.** Each one went back on the van, back to the depot, and out again the next day, at roughly the cost of a second delivery. The investigation found two causes, both in code that had passed every test.

**210 came from a race on the busiest station lockers.** The reservation code read the locker's compartments, found a free medium one, and wrote the reservation. Two merchants reserving within the same few milliseconds both read "one medium free", and both wrote a reservation for it. On a quiet locker this never happens. On a station locker taking a reservation every few seconds during the evening shipping batch, it happened daily.

**130 came from retries.** A merchant's reservation call timed out at their side after the locker network had already committed it. The merchant retried, and a second reservation was created for the same shipment. The first was never used and never released, so it held a compartment for its full hold time, and at 94 percent occupancy (Chapter 97's number) a phantom hold is a real parcel turned away.

**Neither bug is visible on a whiteboard,** and that is exactly why interviewers probe for them.

At 0:11 in the interview, a candidate writes:

```
POST /reserveLocker?lockerId=17       -> {"compartment": "B4"}

lockers(id, name, lat, lng, compartments JSONB)
```

The interviewer asks three questions.

**"A shopper in central London wants lockers within two kilometres with a free medium compartment. What query runs?"** The candidate's schema has no spatial index and no way to filter on compartment state without parsing JSON, so the answer is: read all 30,000 lockers and filter in the application. At the design peak of 10,000 searches per second, that is **300 million row reads per second.**

**"Two merchants reserve the last medium compartment at the same moment. What happens?"** Both read the JSON, both find B4 free, both write. **Double booking, Section 98.1's 210 parcels.**

**"The merchant's request times out and they retry. What happens?"** A second reservation. **Section 98.1's other 130.**

Three questions, four minutes, and the candidate's design has failed on access patterns, concurrency and idempotency, before a single component box exists.

## 98.2 Why This Problem Exists

**The API is the first place the requirements become concrete,** and concreteness exposes gaps. "Couriers deposit parcels" sounds complete until you write the endpoint and have to decide who calls it: the courier's app, or the locker? Under the offline constraint the answer must be the locker, and that one decision reshapes the whole device protocol.

**Schemas get designed from nouns instead of queries.** "There are lockers, they have compartments" produces a `lockers` table with a compartments column. It describes the world accurately and serves the actual queries badly, because the queries are "near a point with free capacity of a size" and "atomically take one unit of capacity", and neither is about nouns.

**Concurrency is invisible on a whiteboard.** A diagram shows one request at a time. The double booking only exists when two requests interleave, and nothing in a drawing makes you think about interleaving unless you deliberately ask "what if two of these happen at once?"

**Networks lose responses, not just requests.** A timeout tells the client nothing about whether the server acted. Chapter 20 covers this fully: without idempotency, every retry is a gamble, and at scale the gamble loses thousands of times a day.

**Technology arrives before requirements.** "Lockers are IoT, so a time-series database" or "it needs to scale, so Cassandra" are choices made from a category name rather than from the access patterns. The right store follows from what you read and write, how often, and with what guarantees, and in this system there are four different answers.

## 98.3 Real World Analogy

A busy restaurant, designed in the right order.

**The menu comes first.** It is the contract with the customer: what they can order, what they get, at what price. Customers never see the kitchen and do not care how it is laid out. Change the kitchen and the menu stays the same. That is the API.

**The kitchen is laid out around the menu, not around the ingredients.** A good chef does not organise the kitchen alphabetically by ingredient. The station for the most ordered dish is closest to the pass; the things used together are stored together; prep is done before service for anything ordered often. **That is designing the data model from access patterns.** A kitchen organised by ingredient is "accurate" and slow, like the `compartments JSONB` column.

**Table bookings go in one book, written in pen, by one host.** Two hosts with two books will eventually give the same table to two parties at eight o'clock. The single book is a strongly consistent store, and the rule "check and write in one motion" is the conditional update in Section 98.5.6.

**And the regular who phones twice.** "I booked a table for four at eight, I just want to check it's there." A good host looks up the name before writing anything; a careless one writes a second booking. The customer's name is the idempotency key, and it is natural rather than invented, which is the best kind.

## 98.4 Simple Explanation

**Phase 4 (0:11 to 0:15): API design.** Five rules:

```
1. One endpoint per core flow. F1 to F5 each map to something callable.
2. Resources as nouns, actions as HTTP methods (Chapter 69).
3. Every write that can be retried is idempotent: a key, natural or explicit.
4. Return what the caller needs for the NEXT step (alternatives on failure).
5. Match the protocol to the caller: REST for partners, a sync protocol
   for devices, async (202) for anything slow.
```

**Phase 5 (0:15 to 0:20): data model.** Five steps, in this order:

```
1. List the ACCESS PATTERNS   each read and write, its rate, its guarantee
2. Choose the STORE per pattern   not one database for everything
3. Write the SCHEMA for the hot entities
4. Add the INDEXES the patterns need
5. Name the PARTITION KEY you would shard on later
```

**And the one thing that must be settled inside phase 5, not deferred to the deep dive:**

```
WHAT MUST NEVER BE WRONG, AND HOW DOES THE DATABASE GUARANTEE IT?

For the locker network: never promise more capacity than exists.
Guarantee: a counter row per (locker, size), a CHECK constraint,
and a conditional UPDATE that checks and claims in one statement.
```

Interviewers probe concurrency on the data model because it separates candidates who know what a database guarantees from those who know what it is called.

## 98.5 Technical Deep Dive

### 98.5.1 From flows to endpoints

Take the requirements sheet from Chapter 97 and map every flow to a caller and an endpoint. **Do the mapping out loud;** it catches missing requirements.

| Flow | Caller | Endpoint | Sync or async |
|---|---|---|---|
| F1 search | Merchant checkout | `GET /v1/lockers` | Sync, read |
| F2 reserve | Merchant (on ship) | `POST /v1/reservations` | Sync, must confirm |
| F2 cancel | Merchant | `DELETE /v1/reservations/{id}` | Sync |
| F3 deposit | **Locker device** | `POST /v1/devices/{lockerId}/events` | Async, batched |
| F3, F4 prepare | **Locker device** | `GET /v1/devices/{lockerId}/manifest` | Sync pull, when online |
| F4 status | Recipient | `GET /v1/parcels/{parcelId}` | Sync, read |
| F5 expire | Internal scheduler | none public; produces events | Async |

**Two design decisions are visible in that table, and both come from N1 (offline).**

**Deposits and pickups are reported by the locker, not requested by a person.** If the courier's app called `POST /deposits` and waited for the cloud to open a door, an offline locker could not accept parcels. Instead the locker decides locally and reports what happened afterwards. **The API records facts; it does not grant permission.**

**The locker pulls a manifest of what to expect.** While online, it downloads the parcels heading to it, with the data needed to verify a courier's barcode and a recipient's code. When offline, it works from the last manifest. Chapter 100 covers how the verifiers are built so that this is secure.

**This is the moment to say so to the interviewer:** "Because of the offline requirement, the device API is fact-reporting and manifest-pulling rather than request-response. Everything else is conventional REST." It shows the central constraint reaching the API, which is exactly the thread Chapter 97 said to keep pulling.

### 98.5.2 The endpoints on the board

**At whiteboard granularity, this is enough for phase 4:**

```
PARTNER API (REST, OAuth2 client credentials per merchant)
 F1  GET    /v1/lockers?lat=&lng=&radius_m=&size=&limit=     -> bands, not counts
 F2  POST   /v1/reservations    {shipment_id, locker_id, size}
                                -> 201 reservation | 409 + nearest alternatives
     DELETE /v1/reservations/{id}                            -> releases capacity
 F4  GET    /v1/parcels/{id}    (recipient, signed link)     -> status, deadline, QR

DEVICE API (mTLS per locker; MQTT or HTTPS, Chapter 99)
 F3  GET    /v1/devices/{locker}/manifest?since={version}    -> delta since version
     POST   /v1/devices/{locker}/events   [ {seq, type, ...}, ... ]
                                -> {acked_through_seq}
```

**Then pick one endpoint and go into detail.** Choose the one with the most design content, which here is the reservation:

```http
POST /v1/reservations HTTP/1.1
Authorization: Bearer <merchant token>
Content-Type: application/json

{
  "shipment_id": "TRK-7Q4M2K9P",
  "locker_id": 48213,
  "size": "M"
}
```

```http
HTTP/1.1 201 Created
Location: /v1/reservations/7b1e0c52-9d7e-4c0e-a1c6-3f5a0c8e2d11

{
  "reservation_id": "7b1e0c52-9d7e-4c0e-a1c6-3f5a0c8e2d11",
  "shipment_id": "TRK-7Q4M2K9P",
  "locker_id": 48213,
  "size": "M",
  "status": "RESERVED",
  "deposit_by": "2026-12-03T14:00:00Z",
  "pickup_deadline_hours": 72
}
```

**The failure response carries what the caller needs next.** At 94 percent occupancy, "full" is common, and a bare 409 forces the merchant to run a second search:

```http
HTTP/1.1 409 Conflict

{
  "error": "locker_full",
  "locker_id": 48213,
  "size": "M",
  "alternatives": [
    {"locker_id": 48190, "distance_m": 420, "availability": "AVAILABLE"},
    {"locker_id": 48377, "distance_m": 880, "availability": "LIMITED"}
  ]
}
```

**Search returns availability bands, not counts:**

```json
{
  "lockers": [
    {"locker_id": 48213, "name": "Central Station East", "distance_m": 140,
     "availability": {"S": "AVAILABLE", "M": "LIMITED", "L": "FULL"}}
  ],
  "as_of": "2026-12-03T09:41:07Z"
}
```

**Why bands?** The count is stale by up to thirty seconds anyway (N3), so "2 free" is false precision. Bands (`AVAILABLE` at five or more, `LIMITED` at one to four, `FULL` at zero) change far less often than counts, which makes them much cheaper to keep fresh in a cache (Chapter 99), and they do not leak exact utilisation to every merchant. **The API shape is chosen by the non-functional requirement, not by what the database happens to store.**

### 98.5.3 What makes an interview API good

**Idempotency on every retryable write** (Chapter 20). Two options:

| Key type | Example | When |
|---|---|---|
| **Natural key** | `shipment_id`: a shipment can hold at most one reservation | Whenever the domain already has one. Best option |
| **Explicit key** | `Idempotency-Key` header, stored with the response | When no natural key exists, such as "send a payment" |

**The reservation has a natural key,** so a retry with the same shipment returns the original reservation (200 with the same body), and a request for the same shipment with a different locker returns 409 `shipment_already_reserved`. That single rule eliminates Section 98.1's 130 phantom holds.

**Status codes that mean something:** 201 created, 200 for an idempotent replay, 409 for a business conflict, 422 for invalid input, 429 with `Retry-After` for rate limits (Chapter 62), 503 with `Retry-After` when reservations are deliberately refused during a database failover (Chapter 100).

**Cursor pagination for lists,** never offset, because offset pagination over a changing set skips and repeats rows and gets slower with depth. Search does not need it here (a limit of 20 is the product), but the ops console's parcel listings do.

**Version in the path** (`/v1/`) for a partner API, because merchants integrate once and upgrade rarely. Internal service APIs can evolve with schema compatibility rules instead (Chapter 70).

**Protocol per caller, said in one sentence each:**

| Caller | Protocol | Why |
|---|---|---|
| Merchants | REST over HTTPS (Chapter 69) | Universal, cacheable reads, easy partner onboarding |
| Lockers | MQTT, or HTTPS polling as fallback | Persistent, cheap on cellular, works over flaky links |
| Internal services | gRPC or events on Kafka (Chapters 70, 53) | Typed contracts; asynchronous where nobody waits |
| Recipient app | REST, plus push notifications | Status reads; the code arrives by SMS or push |

**What not to do in four minutes:** list every field, design error envelopes, debate PUT versus PATCH. Five to eight endpoints at whiteboard granularity, one in detail, idempotency stated. Then move on.

### 98.5.4 Access patterns first

**Before any table, list what the system reads and writes, how often, and with what guarantee.** The numbers come straight from Chapter 97's estimates:

| # | Access pattern | Rate (design peak) | Guarantee | Latency |
|---|---|---|---|---|
| A1 | Lockers near a point with free capacity of size X | 10,000/s | Stale up to 30 s | p99 < 100 ms |
| A2 | Claim one unit of capacity at (locker, size) | ~400/s, bursty per locker | **Never over-commit** | p99 < 300 ms |
| A3 | Find the reservation for a shipment | ~400/s | Exact | < 50 ms |
| A4 | Manifest delta for one locker since version V | ~1,000/s | Exact, ordered | < 500 ms |
| A5 | Append device events (deposit, collect, door) | ~200/s, bursts on reconnect | **Never lost**, deduplicated | Async |
| A6 | Reservations whose hold expired; parcels past deadline | Every minute | Exact | Batch |
| A7 | Parcel status for a recipient | ~100/s | Seconds stale acceptable | < 200 ms |
| A8 | Heartbeats and telemetry | 1,000/s constant | Lossy acceptable | Async |
| A9 | Custody history for a parcel (claims) | Rare | Complete | Seconds |

**Reading the table tells you the storage design before you name a product.** A1 is high volume, geographic, and tolerates staleness: a read model, served from memory. A2 is low volume and must never be wrong: a transactional store with constraints. A5 and A9 are append-only and must never lose a write: a durable log, plus an append-only table. A8 is high volume, lossy, and time-ordered: not the transactional database at all.

### 98.5.5 Choosing the store per pattern

| Patterns | Store | Why this and not the alternative |
|---|---|---|
| A2, A3, A4, A6, A7 | **PostgreSQL** primary with replicas (Chapters 37, 47) | Transactions, CHECK constraints and conditional updates make A2 safe in one statement. Write volume is hundreds per second; hot data is tens to hundreds of GB. Nothing here needs a distributed database |
| A1 | **In-memory read model** in the search service, fed by change events (Chapter 99) | The whole dataset is 3 MB (Chapter 97). A database query per search is waste |
| A5, A9 | **Kafka** (Chapter 53) then an **append-only partitioned table**, archived to object storage | Durable, ordered per locker, replayable; the table serves claims lookups |
| A8 | **Time-series store**, 30 day retention | 17 GB a day of lossy telemetry does not belong in the transactional database |

**Say why not NoSQL, because the interviewer may ask.** "A2 needs an atomic check-and-increment with a constraint, A3 needs a unique key, and A6 needs range scans on time with a status filter. PostgreSQL does all three natively, and at a few hundred writes per second a single primary has years of headroom. If writes grew a hundredfold I would shard by region, which Section 98.5.8 plans for. A key-value store with conditional writes could do A2 as well; I would choose it if we needed multi-region active writes, which we don't." That answer cites access patterns and numbers, which is what scores (Chapter 130 has the full comparison).

### 98.5.6 The schema, and the row that guarantees N2

```sql
CREATE TABLE lockers (
    locker_id         BIGINT PRIMARY KEY,
    region_id         SMALLINT     NOT NULL,           -- future shard key
    name              TEXT         NOT NULL,
    location          GEOGRAPHY(POINT, 4326) NOT NULL,  -- PostGIS
    status            TEXT         NOT NULL
                      CHECK (status IN ('ACTIVE', 'MAINTENANCE', 'RETIRED')),
    manifest_version  BIGINT       NOT NULL DEFAULT 0,  -- bumps on every change
    last_seen_at      TIMESTAMPTZ
);
CREATE INDEX lockers_location_gix ON lockers USING GIST (location);

CREATE TABLE compartments (
    locker_id       BIGINT   NOT NULL REFERENCES lockers,
    compartment_no  SMALLINT NOT NULL,
    size            CHAR(1)  NOT NULL CHECK (size IN ('S', 'M', 'L')),
    status          TEXT     NOT NULL
                    CHECK (status IN ('FREE', 'OCCUPIED', 'OUT_OF_SERVICE')),
    PRIMARY KEY (locker_id, compartment_no)
);

-- One row per (locker, size). This row is where "never over-commit" lives.
CREATE TABLE locker_capacity (
    locker_id       BIGINT  NOT NULL REFERENCES lockers,
    size            CHAR(1) NOT NULL,
    total           INT     NOT NULL,
    out_of_service  INT     NOT NULL DEFAULT 0,
    reserved        INT     NOT NULL DEFAULT 0,   -- promised, not yet deposited
    occupied        INT     NOT NULL DEFAULT 0,   -- deposited, not yet collected
    PRIMARY KEY (locker_id, size),
    CHECK (reserved >= 0 AND occupied >= 0 AND out_of_service >= 0),
    CHECK (reserved + occupied + out_of_service <= total)
);

CREATE TABLE locker_parcels (
    parcel_id         UUID        PRIMARY KEY,
    shipment_id       TEXT        NOT NULL UNIQUE,  -- natural idempotency key
    merchant_id       BIGINT      NOT NULL,
    locker_id         BIGINT      NOT NULL REFERENCES lockers,
    size              CHAR(1)     NOT NULL,
    status            TEXT        NOT NULL CHECK (status IN
                      ('RESERVED','DEPOSITED','COLLECTED','EXPIRED',
                       'RETRIEVAL_REQUESTED','RETRIEVED','CANCELLED')),
    compartment_no    SMALLINT,                     -- set by the device at deposit
    hold_expires_at   TIMESTAMPTZ NOT NULL,
    pickup_deadline   TIMESTAMPTZ,
    pickup_verifier   BYTEA,                        -- never the code itself (Ch 100)
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX lp_locker_status   ON locker_parcels (locker_id, status);
CREATE INDEX lp_hold_sweep      ON locker_parcels (hold_expires_at)
                                WHERE status = 'RESERVED';
CREATE INDEX lp_deadline_sweep  ON locker_parcels (pickup_deadline)
                                WHERE status = 'DEPOSITED';

-- Append-only custody log. The device assigns seq; a re-upload of the same
-- event carries the same (locker_id, device_seq, occurred_at), so the
-- primary key deduplicates it even across retries after reconnect.
CREATE TABLE custody_events (
    locker_id    BIGINT      NOT NULL,
    device_seq   BIGINT      NOT NULL,
    occurred_at  TIMESTAMPTZ NOT NULL,              -- device clock
    received_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    parcel_id    UUID,
    event_type   TEXT        NOT NULL,              -- DEPOSITED, COLLECTED, ...
    actor        TEXT        NOT NULL,              -- courier id, 'recipient'
    payload      JSONB       NOT NULL,
    PRIMARY KEY (locker_id, device_seq, occurred_at)
) PARTITION BY RANGE (occurred_at);
```

**Four decisions in that schema deserve a sentence each in the interview.**

**Reservations claim capacity, not a specific compartment.** The server knows counts; the locker knows which doors are physically free and working. The device assigns the compartment at deposit, which works offline, survives a jammed door, and keeps the server's hot row small. **The trade-off,** stated in Chapter 101: the server cannot promise "compartment B4", and nobody needs it to.

**The CHECK constraint is the last line of defence.** Even if application code has a bug, the database refuses any state where promises exceed physical capacity. A constraint is cheaper than a postmortem.

**The code is never stored, only a verifier.** Chapter 100 builds it.

**Custody events are partitioned by time,** so a month can be archived to object storage and dropped in one operation, and deduplicated by the device's own sequence number, so a locker re-uploading its backlog after a six-hour outage cannot create duplicates.

### 98.5.7 Concurrency: the last medium compartment

**This is the question the interviewer will ask, and Section 98.1's 210 parcels are the reason.** Four ways to claim capacity, compared:

| Approach | How | Verdict |
|---|---|---|
| Read, check in code, write | `SELECT`, `if (free > 0)`, `UPDATE` | **Wrong.** The race in Section 98.1 |
| Pessimistic lock | `SELECT ... FOR UPDATE`, then update | Correct; holds the lock across application code |
| Optimistic version | `UPDATE ... WHERE version = ?`, retry on conflict | Correct; retries under contention on hot lockers |
| **Conditional update** | `UPDATE ... SET reserved = reserved + 1 WHERE <has space>` | **Correct, one round trip, shortest lock.** The choice |

```java
@Service
public class ReservationService {

    private static final Duration HOLD = Duration.ofHours(6);

    private final JdbcTemplate jdbc;
    private final LockerParcelRepository parcels;
    private final Outbox outbox;
    private final Clock clock;

    // Constructor injection omitted for brevity.

    @Transactional
    public Reservation reserve(ReserveCommand cmd) {
        // 1. Idempotency on the natural key. A retry returns the original.
        Optional<LockerParcel> existing = parcels.findByShipmentId(cmd.shipmentId());
        if (existing.isPresent()) {
            return replayOrConflict(existing.get(), cmd);
        }

        // 2. Check and claim in ONE statement. The WHERE clause is the check,
        //    and the row lock taken by UPDATE serialises concurrent claims on
        //    this (locker, size) for a few milliseconds only.
        int claimed = jdbc.update("""
                UPDATE locker_capacity
                   SET reserved = reserved + 1
                 WHERE locker_id = ? AND size = ?
                   AND reserved + occupied + out_of_service < total
                """, cmd.lockerId(), cmd.size().code());
        if (claimed == 0) {
            throw new LockerFullException(cmd.lockerId(), cmd.size());
        }

        // 3. Record the parcel. If a concurrent retry for the same shipment
        //    got here first, UNIQUE(shipment_id) throws, and the whole
        //    transaction, including the capacity increment, rolls back.
        LockerParcel parcel = LockerParcel.reserved(
                cmd, clock.instant().plus(HOLD));
        parcels.insert(parcel);

        // 4. Same transaction: the change event cannot be lost (Chapter 100).
        outbox.append(new CapacityChanged(cmd.lockerId(), cmd.size()));
        outbox.append(new ManifestChanged(cmd.lockerId(), parcel.id()));
        return Reservation.from(parcel);
    }
}
```

```java
@RestController
@RequestMapping("/v1/reservations")
public class ReservationController {

    private final ReservationService service;
    private final AlternativesFinder alternatives;

    @PostMapping
    public ResponseEntity<?> reserve(@Valid @RequestBody ReserveRequest req,
                                     @AuthenticationPrincipal Merchant merchant) {
        ReserveCommand cmd = req.toCommand(merchant.id());
        try {
            Reservation r = service.reserve(cmd);
            HttpStatus status = r.replayed() ? HttpStatus.OK : HttpStatus.CREATED;
            return ResponseEntity.status(status)
                    .location(URI.create("/v1/reservations/" + r.id()))
                    .body(r);
        } catch (DuplicateKeyException race) {
            // A concurrent duplicate committed first: return what it created.
            return ResponseEntity.ok(service.findByShipment(cmd.shipmentId()));
        } catch (LockerFullException full) {
            return ResponseEntity.status(HttpStatus.CONFLICT).body(
                    LockerFullResponse.of(full, alternatives.near(cmd.lockerId(), cmd.size())));
        }
    }
}
```

**Is the row lock a bottleneck?** Quantify it rather than guess. Each claim holds the row for a few milliseconds, so one (locker, size) row sustains a few hundred claims per second. The busiest station locker receives, at most, a few reservations per minute even in peak season. **Contention is per row, and the rows are spread across 90,000 (locker, size) pairs.** The total of ~400 claims per second is a light load for one primary. The interviewer is checking that you know where the lock is and how long it is held, not that you avoid locks.

**Why not Redis `DECR` for capacity?** It is fast and atomic, but now the promise lives in a store that is not the system of record, and a Redis failover can lose acknowledged writes (Chapter 35). For a guarantee the interviewer called "never", the promise and the record of it belong in the same transaction.

**Releasing capacity is the mirror image,** and must be idempotent too: cancellation, hold expiry and collection each move exactly one counter, guarded by the parcel's status transition, so a duplicate event cannot decrement twice.

```sql
-- Release on hold expiry: the status transition guards the counter.
WITH expired AS (
    UPDATE locker_parcels
       SET status = 'EXPIRED', updated_at = now()
     WHERE parcel_id = $1 AND status = 'RESERVED'
    RETURNING locker_id, size
)
UPDATE locker_capacity c
   SET reserved = reserved - 1
  FROM expired e
 WHERE c.locker_id = e.locker_id AND c.size = e.size;
-- Run twice: the second time the CTE matches no row, so nothing moves.
```

### 98.5.8 Indexes and the partition key

**Every index corresponds to an access pattern.** Name it out loud:

| Index | Serves | Note |
|---|---|---|
| GiST on `lockers.location` | A1 fallback, building the read model | Search itself runs in memory (Chapter 99) |
| PK on `locker_capacity` | A2 | The claim is a single-row update by key |
| UNIQUE on `shipment_id` | A3, idempotency | Doubles as the guard against duplicate reservations |
| `(locker_id, status)` | A4, A7 | Building a locker's manifest |
| Partial on `hold_expires_at WHERE RESERVED` | A6 | Small, because only live holds are indexed |
| Partial on `pickup_deadline WHERE DEPOSITED` | A6 | Same |
| PK on `custody_events` | A5 deduplication | Per partition, by month |

**Partial indexes are worth mentioning** because they show you understand the shape of the data. At any moment a few hundred thousand reservations are live out of hundreds of millions of rows; indexing only the live ones keeps the sweeper's index tiny (Chapter 39).

**Name the partition key now, even though you will not shard yet.** Every hot query is scoped to one locker, and every locker belongs to a region. **`region_id` is the shard key,** with all of a locker's rows co-located, so a reservation never crosses shards. Chapter 99 shows the numbers that say v1 does not need it, and what would trigger it. Saying it now shows the interviewer the data model was built to be split, which is the scaling conversation they will start in eight minutes.

## 98.6 Architecture Diagram

The data model as an entity relationship diagram (Chapter 86's notation):

```mermaid
erDiagram
    LOCKERS ||--o{ COMPARTMENTS : has
    LOCKERS ||--|{ LOCKER_CAPACITY : "one row per size"
    LOCKERS ||--o{ LOCKER_PARCELS : holds
    LOCKER_PARCELS ||--o{ CUSTODY_EVENTS : "custody trail"
    LOCKERS {
        bigint locker_id PK
        smallint region_id "shard key"
        geography location "GiST"
        bigint manifest_version
    }
    LOCKER_CAPACITY {
        bigint locker_id PK
        char size PK
        int total
        int reserved
        int occupied
        int out_of_service
    }
    LOCKER_PARCELS {
        uuid parcel_id PK
        text shipment_id UK "idempotency"
        text status
        timestamptz hold_expires_at
        bytea pickup_verifier
    }
    CUSTODY_EVENTS {
        bigint locker_id PK
        bigint device_seq PK
        timestamptz occurred_at PK "partition"
        text event_type
    }
```

```
  LOCKERS (30k rows)                      LOCKER_CAPACITY (90k rows)  <- the hot row
  locker_id PK, region_id (shard key)     (locker_id, size) PK
  location GEOGRAPHY + GiST         1--3  total, reserved, occupied, out_of_service
  manifest_version                        CHECK reserved+occupied+oos <= total
        |1                                 claimed by ONE conditional UPDATE
        |
        |n
  LOCKER_PARCELS (hundreds of M rows, ~1M/day)
  parcel_id PK, shipment_id UNIQUE   <- natural idempotency key
  status RESERVED -> DEPOSITED -> COLLECTED
                             \-> RETRIEVAL_REQUESTED -> RETRIEVED | COLLECTED
         RESERVED -> EXPIRED (hold lapsed) | CANCELLED
  partial indexes on live holds and live deadlines only
        |1
        |n
  CUSTODY_EVENTS (append-only, partitioned by month, archived)
  PK (locker_id, device_seq, occurred_at)  <- re-uploads deduplicate

  OUTSIDE POSTGRESQL:
    search read model (3 MB, in memory)   telemetry (time-series, 30 days)
```

## 98.7 Request Flow

A reservation in the worst realistic conditions: a hot locker, a concurrent competitor, and a lost response.

```mermaid
sequenceDiagram
    participant MA as Merchant A
    participant MB as Merchant B
    participant API as Reservation service
    participant DB as PostgreSQL

    Note over DB: locker 48213 size M: total 30, reserved 4, occupied 25, oos 0 (1 left)
    MA->>API: POST /reservations shipment TRK-A
    MB->>API: POST /reservations shipment TRK-B
    API->>DB: UPDATE capacity SET reserved+1 WHERE has space (A)
    API->>DB: UPDATE capacity SET reserved+1 WHERE has space (B)
    Note over DB: B waits on A's row lock
    DB-->>API: A: 1 row updated
    API->>DB: INSERT parcel TRK-A, outbox events, COMMIT
    DB-->>API: B: 0 rows updated (no space after A)
    API-->>MB: 409 locker_full + alternatives 48190, 48377
    API--xMA: 201 Created (response lost in the network)
    MA->>API: retry POST /reservations shipment TRK-A
    API->>DB: SELECT by shipment_id TRK-A
    DB-->>API: existing reservation
    API-->>MA: 200 OK, same reservation
    Note over MA,DB: one promise per unit of capacity, one reservation per shipment
```

1. **Both claims race to the same row;** the row lock serialises them for milliseconds.
2. **The WHERE clause re-evaluates after the lock,** so B sees no space and updates nothing.
3. **B gets a 409 with alternatives,** so the checkout can offer the next locker without a second search.
4. **A's response is lost;** A retries.
5. **The natural key finds the original,** and A gets the same reservation with a 200. No phantom hold.

## 98.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Flow to endpoint map | Every requirement callable | A flow with no endpoint, found at minute 30 | Map F1 to F5 out loud |
| Device API | Fact reporting, manifest pulling | Request-response, so offline lockers stop | Device decides locally, reports later |
| Idempotency key | Safe retries | Absent, so retries duplicate | Natural key (`shipment_id`) where it exists |
| Error responses | Tell the caller what to do next | Bare 409 forces another search | Alternatives in the body |
| Availability bands | Stable, cacheable search output | Exact counts, stale and churny | AVAILABLE, LIMITED, FULL |
| Access pattern table | Derives the storage design | Skipped; tables designed from nouns | Rate, guarantee, latency per pattern |
| Store per pattern | Right tool per guarantee | One database for everything | Transactional, log, read model, time-series |
| Capacity row | Where N2 is enforced | Read-then-write race | Conditional UPDATE plus CHECK constraint |
| Release path | Returns capacity | Double decrement on duplicate events | Guarded by status transition |
| Custody log | Evidence for claims | Duplicates on re-upload | PK on device sequence |
| Partial indexes | Cheap sweeps | Full indexes on huge tables | Index only live rows |
| Partition key | Future sharding | Chosen after the fact | `region_id`, named now |

## 98.9 Production Example

**Stripe's idempotency keys** are the best known public treatment of Section 98.5.3. Their engineering blog post "Designing robust and predictable APIs with idempotency" explains why a client must be able to retry any mutating request safely, how the server stores the key with the result, and why a retried request returns the original response rather than repeating the action. Their API reference documents the `Idempotency-Key` header for every POST.

**Google's API Improvement Proposals (AIPs)** codify Section 98.5.3's rules for resource-oriented design: standard methods mapped to HTTP verbs, resource names as nouns, cursor-based pagination with page tokens, and explicit guidance against offset pagination. They are a useful reference for what a reviewed, consistent API looks like across thousands of endpoints.

**Amazon DynamoDB's data modelling guidance,** and the widely watched re:Invent talks on advanced DynamoDB design, teach access-patterns-first modelling more forcefully than any relational text, because DynamoDB punishes a schema designed from nouns. The method in Section 98.5.4 (list every access pattern, then design keys to serve them) is the same discipline applied to any store. DynamoDB's conditional writes (`ConditionExpression`) are its equivalent of Section 98.5.7's conditional UPDATE.

**PostgreSQL's documentation on concurrency control** describes exactly why Section 98.5.7's conditional update is safe: under the default READ COMMITTED isolation, an UPDATE that waits on a row lock re-evaluates its WHERE clause against the newly committed row version before applying. That behaviour is what makes "check and claim in one statement" correct without a higher isolation level.

## 98.10 Advantages

- **Derives the API from the requirements,** exposing gaps before any component exists.
- **Puts the central constraint into the API,** visibly, through the device protocol.
- **Makes retries safe** with a natural idempotency key.
- **Derives the storage design from access patterns,** so every store has a reason.
- **Enforces the never-wrong requirement in the database,** in one statement, with a constraint behind it.
- **Plans the shard key early,** so scaling is an extension rather than a migration.
- **Gives the interviewer concrete material** to probe: queries, locks, keys, indexes.

## 98.11 Limitations

- **Nine minutes is not enough** to design every endpoint or every table; something stays sketched.
- **Access-pattern rates are estimates,** and a wrong estimate picks the wrong store.
- **Capacity reservation without specific compartments** cannot promise a particular door.
- **Bands hide information** some merchants may want.
- **A single primary is a single writer,** and its failover is a short window where reservations are refused (Chapter 100).
- **Interviewers vary:** some want SQL, some want only entities and keys, and the right depth must be read from them.

## 98.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Device reports facts, pulls manifests | Works offline (N1) | Server learns of deposits late | Offline lockers stop accepting parcels |
| Natural idempotency key | Safe retries with no extra table | Only works where the domain has one | Duplicate reservations and phantom holds |
| Availability bands | Stable, cacheable, no false precision | Less detail for merchants | Churny counts that are stale anyway |
| Alternatives in 409 | One round trip to recover | Extra query on the failure path | A second search per failed reservation |
| Capacity counters, not compartments | Small hot row; device handles jammed doors | No promise of a specific door | Server must track every door's physical state |
| Conditional UPDATE | Correct, one statement, short lock | Row-level serialisation per (locker, size) | Double booking under concurrency |
| PostgreSQL for reservations | Transactions, constraints, range scans | Single writer; vertical limit | Re-implementing constraints in application code |
| Separate stores per pattern | Each guarantee met by the right tool | More systems to operate | Telemetry and search load on the transactional database |
| Custody log keyed by device sequence | Re-uploads deduplicate | Depends on devices numbering correctly | Duplicated custody evidence |

The trade at the centre: **you accept a slightly less informative API and a database that can only promise counts, in exchange for a guarantee that holds under concurrency, retries and offline devices.** The candidate in Section 98.1 had the richer model, compartment by compartment in JSON, and it could not keep a single promise.

## 98.13 Common Mistakes

- **Designing tables before endpoints,** from nouns rather than queries.
- **No idempotency on writes,** or idempotency mentioned with no key named.
- **Inventing an idempotency key** when the domain already has a natural one.
- **Request-response device APIs** in a system whose devices go offline.
- **Read, check, write** for anything that must never be over-committed.
- **Redis as the system of record** for a promise that must survive failover.
- **One database for every pattern,** including telemetry.
- **Returning exact counts that are stale anyway.**
- **Bare error responses** that force the caller to start over.
- **Indexes with no named access pattern,** or none on the sweep queries.
- **Offset pagination** over changing data.
- **Choosing NoSQL "because it scales"** with no access pattern or number behind it.
- **Spending all nine minutes on field names.**

## 98.14 Interview Questions

1. Walk me from the requirements to your endpoints. Which flow was hardest to map, and why?
2. Why does the locker report deposits instead of the courier's app requesting them?
3. How do you make reservation retries safe? What is the key?
4. Two merchants reserve the last medium compartment simultaneously. Show me exactly what the database does.
5. Why not `SELECT ... FOR UPDATE`? Why not Redis?
6. Why does search return bands instead of counts?
7. List your access patterns. Which one decided the database?
8. Why PostgreSQL and not Cassandra or DynamoDB?
9. How do you prevent a duplicate device upload from double counting a deposit?
10. What is your shard key, and why name it before you need it?
11. How would the schema change if reservations had to name a specific compartment?

## 98.15 Production Best Practices

- **Map every core flow to an endpoint out loud,** and note the caller for each.
- **Let the central constraint shape the API:** here, fact-reporting devices and manifests.
- **Use a natural idempotency key where one exists;** otherwise an explicit `Idempotency-Key`.
- **Return the next step on failure,** such as alternatives on a full locker.
- **Shape responses by the non-functional requirement:** bands where staleness is allowed.
- **List access patterns with rate, guarantee and latency** before any table.
- **Choose the store per pattern,** and justify each with a number.
- **Enforce never-wrong guarantees in the database:** conditional updates plus CHECK constraints.
- **Guard every counter change with a status transition,** so duplicates are harmless.
- **Deduplicate device events on the device's own sequence number.**
- **Use partial indexes** for sweeps over live rows.
- **Partition append-only logs by time** for cheap archival.
- **Name the shard key during data modelling,** even if v1 does not shard.
- **Go deep on one endpoint and one table,** not shallow on all of them.

## 98.16 Summary

Phases 4 and 5 run from 0:11 to 0:20 and turn the requirements sheet into a contract and a data model. **The API comes first because it forces every requirement to become concrete,** and concreteness exposes what the sheet left vague. Mapping each core flow to a caller and an endpoint is where the central constraint reaches the design for the first time: because lockers go offline (N1), deposits and pickups cannot be permissions requested from the cloud. The locker decides locally, reports facts afterwards, and pulls a manifest of expected parcels whenever it is online. The rest is conventional REST for merchants, with one endpoint covered in detail.

**A good interview API makes retries safe, failures useful, and responses honest.** The reservation uses the shipment ID as a natural idempotency key, so a retry after a lost response returns the original reservation instead of creating the phantom holds that cost the pilot 130 parcels. A full locker returns a 409 with nearby alternatives, which matters at 94 percent peak occupancy. And search returns availability bands rather than counts, because counts are stale by up to thirty seconds anyway and bands change far less often, which makes the cache in Chapter 99 cheap to keep fresh.

**The data model starts from access patterns, not nouns.** Listing each read and write with its rate, guarantee and latency reveals four different storage needs: a transactional store for reservations, an in-memory read model for search, a durable log and append-only table for custody events, and a time-series store for telemetry. PostgreSQL is chosen for the transactional part because the hard access pattern needs an atomic check and claim, a unique key and time-range sweeps, and the volume is a few hundred writes per second, which a single primary handles for years.

**The never-wrong requirement is enforced in the database.** A `locker_capacity` row per locker and size, a CHECK constraint that refuses over-commitment, and a conditional UPDATE that checks and claims in one statement make the double booking from Section 98.1 impossible. Releases are guarded by status transitions so duplicates cannot decrement twice; custody events deduplicate on the device's sequence number; partial indexes keep sweeps cheap; and `region_id` is named as the future shard key. The interviewer's three questions from Section 98.1, about the query, the race and the retry, now each have a one-sentence answer.

## 98.17 Quick Revision Notes

- **Phase 4, 0:11 to 0:15: API. Phase 5, 0:15 to 0:20: data model.**
- **One endpoint per core flow, with its caller.** Map it out loud.
- **Offline devices report facts and pull manifests;** they do not request permission.
- **Idempotency on every retryable write.** Prefer a natural key (`shipment_id`).
- **Failure responses carry the next step:** 409 plus alternatives.
- **Bands, not counts,** when staleness is allowed anyway.
- **Access patterns first:** rate, guarantee, latency. Then store, schema, indexes, shard key.
- **Store per pattern:** PostgreSQL (reservations), in-memory (search), Kafka plus append-only table (custody), time-series (telemetry).
- **Never over-commit = conditional UPDATE + CHECK constraint.** Never read, check, write.
- **Releases guarded by status transitions.** Duplicates harmless.
- **Custody events deduplicate on device sequence;** partitioned by month.
- **Partial indexes for live rows. Shard key `region_id`, named now.**

## 98.18 Mini Quiz

1. Why does designing endpoints before tables produce a better schema?
2. Why is `shipment_id` a better idempotency key than a client-generated header here?
3. What exactly makes the conditional UPDATE safe under concurrency?
4. Why reserve capacity counts rather than specific compartments?
5. Why does search return bands rather than free counts?
6. A locker re-uploads 4,000 events after a six-hour outage, some already received. What prevents duplicates?
7. The interviewer asks "why not Cassandra?" Give the answer in three sentences.

**Answers**

1. Because endpoints make the access patterns concrete, and a schema can only serve access patterns it was designed for. Designing tables first produces a model of the nouns, such as a locker with a JSON list of compartments, which describes the world accurately but cannot answer "lockers near this point with a free medium compartment" without scanning every row, nor "claim one unit atomically" without a read-modify-write race. Writing `GET /v1/lockers?lat&lng&size` and `POST /v1/reservations` first turns each into a precise access pattern with a rate and a guarantee, and those patterns dictate a spatial index, a read model for search, and a per-size capacity row with a conditional update. The schema then exists to serve the product rather than to describe it.

2. Because the domain already guarantees that one shipment has at most one locker reservation, so the key exists, is unique, and is known to every caller without coordination. An explicit `Idempotency-Key` header depends on every merchant generating and reusing keys correctly across retries, and it needs a separate table to store keys and responses. With the natural key, the UNIQUE constraint on `shipment_id` both detects the retry and prevents a concurrent duplicate, and the server can distinguish a genuine retry (same locker and size, return the original) from a conflicting request (different locker, return 409). Explicit keys remain the right tool where no natural key exists, such as charging a card.

3. The check and the claim happen in one statement that holds a row lock. When two transactions run `UPDATE locker_capacity SET reserved = reserved + 1 WHERE ... AND reserved + occupied + out_of_service < total` on the same row, the second blocks on the first's row lock. After the first commits, PostgreSQL re-evaluates the second's WHERE clause against the newly committed version of the row; if the last unit is gone, the condition is false and zero rows update. There is no window between reading and writing in which another transaction can intervene, which is exactly the window the pilot's read-check-write code left open. The CHECK constraint sits behind it so that even a bug elsewhere cannot persist an over-committed state.

4. Because the server does not reliably know which doors are physically usable, and the locker does. Doors jam, sensors fail, and a compartment can be occupied by a parcel the server has not heard about yet because the locker was offline. If the server promised compartment B4 and B4 jammed, the courier would be stuck; if the device assigns any free compartment of the right size at deposit, it handles jams and offline operation naturally. Counting also keeps the contended state to one small row per locker and size. The cost is that nobody can be promised a specific door, which no requirement asked for. If one did, the schema would add a compartment assignment with a unique constraint per active parcel, at the price of more complex failure handling.

5. Because the requirement allows up to thirty seconds of staleness, so an exact count is not actually exact when the shopper sees it, and presenting "2 free" implies precision the system does not have. Bands such as AVAILABLE (five or more), LIMITED (one to four) and FULL change only when a locker crosses a threshold, not on every reservation, which drastically reduces the update rate the search cache must absorb. The reservation remains the source of truth and catches the cases where a LIMITED locker has just become full. Bands also avoid exposing exact utilisation data to every merchant, which is commercially sensitive.

6. The primary key on `(locker_id, device_seq, occurred_at)`. The device assigns a monotonically increasing sequence number to every event when it happens and records its own timestamp at that moment, and a re-upload sends the same values, so an insert of an event already stored conflicts on the key and is skipped with `ON CONFLICT DO NOTHING`. The device API also returns the highest sequence acknowledged, so the locker can drop its local backlog up to that point and resume from there. Because counters only move when a parcel's status transitions, an event that does slip through twice still cannot move a counter twice.

7. "The hard access pattern is an atomic check and claim on capacity with a constraint that must never be violated, plus a unique key per shipment and time-range sweeps over live holds, and PostgreSQL does all three natively. Our write volume is a few hundred per second and our hot data a few hundred gigabytes, which a single primary with replicas handles for years. I would reconsider if we needed multi-region active writes or a hundredfold growth in writes, and the schema is already keyed by region so that sharding is an extension rather than a redesign."

## 98.19 Hands-on Exercise

**Part 1: reproduce the race.** Implement read, check in code, write against PostgreSQL. Fire 50 concurrent reservations at a (locker, size) with one unit free. Count how many succeed.

**Part 2: fix it three ways.** Implement `SELECT ... FOR UPDATE`, optimistic versioning with retry, and the conditional UPDATE. Rerun Part 1 for each and measure latency at the 99th percentile under 200 concurrent requests on one hot row.

**Part 3: lose a response.** Put a proxy between client and service that drops 10 percent of responses after the server commits. Retry without idempotency and count phantom holds. Add the `shipment_id` rule and confirm zero.

**Part 4: write the access pattern table** for the price alert service from Chapter 97's exercise. Choose a store per pattern and justify each with a number.

**Part 5: design the device sync.** Write the manifest delta response format and the event batch format. Simulate a locker offline for six hours generating 4,000 events, then reconnecting with a flaky link that drops every third upload. Confirm no duplicates and no gaps.

**Part 6: test the guard.** Disable the conditional WHERE clause and confirm the CHECK constraint still rejects over-commitment. Note what error the application sees, and handle it.

**Part 7: explain it in four minutes.** Present the API and schema to a partner playing the interviewer, who asks the three questions from Section 98.1. Time yourself.

## 98.20 Further Reading

- Stripe engineering blog, "Designing robust and predictable APIs with idempotency", and Stripe's API reference on idempotent requests.
- Google API Improvement Proposals (aip.dev), especially resource-oriented design, standard methods, and pagination.
- Alex DeBrie, *The DynamoDB Book*, for access-pattern-first modelling.
- PostgreSQL documentation, "Concurrency Control" and "Explicit Locking", for how UPDATE re-evaluates its WHERE clause under READ COMMITTED.
- PostGIS documentation on geography types and GiST indexes.
- Martin Kleppmann, *Designing Data-Intensive Applications*, chapters on data models and transactions.
- Chapters 20 (idempotency), 37 (SQL), 39 (indexing), 42 (sharding), 69 (REST), 70 (gRPC) and 86 (UML and ER diagrams) of this book, and Chapter 124 for the same contention problem in ticket booking.

---

**Next chapter: Chapter 99, High Level Design, Caching, and Scaling.** Phases 6 and 7: turning the API and data model into a component diagram, then going deep on the two hard parts, serving 10,000 searches per second from a 3 MB dataset that must stay fresh at 94 percent occupancy, and scaling the whole system to three times its size without changing its shape.
