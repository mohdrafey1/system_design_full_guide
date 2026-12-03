# Chapter 116: Airbnb

## 116.1 Problem Statement

A home rental marketplace with 4 million listings prepares for a weekend when one city hosts a football final. Searches for that city rise from 900 per second to 31,000 per second. Three things break, and each one costs the company money and trust in a different currency.

**Search lies.** Availability in the search index is refreshed by a job every six hours. By Friday morning, **34 percent of listings shown as available are already booked.** Guests pick a place, fill in their details, and reach checkout, where 19 percent of attempts fail with "these dates are no longer available". Most of those guests do not try again.

**Booking double-sells.** The reservation service checks for overlapping reservations with a `SELECT`, and if none exists, it inserts one. Two guests booking the same flat 40 milliseconds apart both pass the check. **Over the weekend, 1,140 listings are booked twice for the same nights.** Another 600 double bookings come from hosts who also list on other sites, because the imported external calendars synchronise every three hours. Hosts must cancel on guests who have flights booked to the final.

**Payments double-charge.** A call to the payment processor times out after the processor has already charged the card. The reservation service retries with a fresh request, and **310 guests are charged twice.** Separately, 74 guests are charged once and get no reservation, because the service crashed between the successful charge and the reservation insert. Support spends the following week issuing refunds by hand.

**The three failures are the three shapes of a marketplace.** Search is read-heavy, latency-sensitive, and can tolerate slight staleness if the truth is checked later. Booking is low volume and must be exactly correct, because a night can be sold once. Payments cross a boundary into systems you do not control, where a timeout tells you nothing about what happened. **The design succeeds by giving each its own consistency model, and by never letting the fast, stale one make a decision that belongs to the slow, correct one.**

## 116.2 Why This Problem Exists

**Inventory is unique and perishable.** A hotel has a hundred identical rooms; a listing has exactly one, for exactly one set of nights. A night unsold is lost forever, and a night sold twice is a broken promise to a real person. This is the opposite of a social feed, where showing slightly wrong data costs nothing.

**Reads outnumber writes by orders of magnitude.** Guests search and browse hundreds of times for every booking. A design that makes every search consult the source of truth for availability is slow and expensive; a design that trusts a cache for booking decisions double-sells.

**Availability changes from several directions.** Bookings, cancellations, host blocks, minimum-stay rules, and external calendars from other sites all change what is bookable, and some of those sources are polled rather than pushed.

**Money moves through external systems** with their own failure modes. A payment processor may succeed, fail, or succeed after your timeout fired. Without an idempotency discipline, the only safe-looking reaction to a timeout, retrying, is the one that charges twice.

**And the booking spans several services.** Holding dates, authorising payment, confirming the reservation, notifying the host, and scheduling the payout cannot share one database transaction once they are separate services (Chapter 52), so partial failure has to be designed for explicitly.

## 116.3 Real World Analogy

A seaside town's holiday lettings agency, before the internet.

**The window display is search.** Cards for each cottage are pinned in the window with a "free this summer" sticker. The stickers are updated each evening, so by afternoon some are wrong. Nobody minds, **because nobody books from the window.** You walk inside.

**The ledger at the desk is the booking system.** Each cottage has one page, one line per night. The clerk writes your name on those lines in ink, and if a line already has a name, you cannot have it. **Two clerks never write on the same page at once**, because there is only one page per cottage and only one pen on it at a time. The window can be stale; the ledger cannot.

**The cash office is payments.** It writes a receipt number on every transaction before taking money. If the phone line to the bank drops mid-call, the clerk does not simply take the money again; they ring back and ask "did receipt 4471 go through?" **The receipt number is the idempotency key.**

**And other agencies letting the same cottage** phone each evening to say what they sold. Between calls, both agencies can sell the same night, which is Section 116.1's six hundred cross-platform double bookings.

## 116.4 Simple Explanation

**Four subsystems, each with the consistency it needs:**

```
SUBSYSTEM     JOB                                    CONSISTENCY
search        find candidate listings fast           eventually consistent (seconds)
pricing       compute a quote for exact dates        consistent at quote time; quote expires
booking       sell each night at most once           STRONG, per listing
payments      move money exactly once                idempotent, reconciled, double-entry
```

**The rule that fixes Section 116.1:**

```
SEARCH SUGGESTS.  BOOKING DECIDES.

Search may show a listing that was booked a moment ago. That is acceptable
if, and only if, the booking step re-checks availability against the source
of truth and the source of truth makes double-selling impossible.

Fresher search reduces disappointment. It never provides correctness.
```

**How each failure is fixed:**

```
stale search      -> stream availability changes into the index in seconds (CDC)
double booking    -> the database enforces "no overlapping stays per listing"
                     with a constraint, not with application checks
double charging   -> every payment carries an idempotency key, end to end;
                     a timeout is answered by asking, never by charging again
charged, no stay  -> a saga: hold dates, authorise, confirm, capture,
                     with compensation at every step and a reconciliation job
```

## 116.5 Technical Deep Dive

### 116.5.1 Requirements

**Functional requirements** (Chapter 5):

- **Guests:** search by place or map area, dates, guests, price, and amenities; view a listing with photos, calendar, and a total price; book instantly or send a request to book; pay; message the host; cancel under the listing's policy; review after the stay.
- **Hosts:** create and edit listings; manage a calendar (block nights, set prices, minimum stays); accept or decline requests; import and export external calendars; receive payouts.
- **Platform:** a double-blind review system, trust and safety checks, multi-currency pricing and payouts, notifications.

**Non-functional requirements** (Chapter 6):

- **No double booking from bookings made on this platform. Ever.** This is a correctness invariant, not an SLO.
- **No duplicate charges;** every charge corresponds to exactly one reservation or is refunded automatically.
- **Search latency:** p95 under 400 ms server side, including ranking.
- **Search freshness:** availability changes reflected in search within about a minute.
- **Booking latency:** p95 under 2 s including payment authorisation.
- **Availability:** 99.95 percent for search and booking; listing pages degrade gracefully.
- **Global:** guests and hosts in different currencies and time zones.

### 116.5.2 Back of the envelope

Using Chapters 75 to 79, design for **7 million active listings, 120 million searches per day, and 1.2 million bookings per day.** These are design inputs, not Airbnb's published figures.

```
TRAFFIC (Chapter 76)
  searches          120M/day            ~ 1,400/s average
  peak (5x, plus map panning re-queries) ~ 7,000 to 10,000/s
  listing page views 300M/day           ~ 3,500/s average
  quotes             60M/day            ~ 700/s average
  bookings           1.2M/day           ~ 14/s average, ~150/s peak

  search : booking   ~ 100 : 1
  view   : booking   ~ 250 : 1
```

**Booking is a tiny write rate.** One hundred and fifty per second across seven million listings means that **contention on any single listing is rare**, and serialising bookings per listing costs almost nothing. That observation drives Section 116.5.7.

```
AVAILABILITY STATE (Chapter 77, Chapter 78)
  bookable horizon     2 years          = 730 nights
  as rows: 7M x 730 nights              ~ 5.1B listing-nights
           x ~40 bytes                  ~ 200 GB
  as a bitmap: 730 bits = 92 bytes per listing
           7M x 92 B                    ~ 640 MB
```

**The entire marketplace's availability fits in 640 MB of memory as bitmaps.** That makes an in-memory availability filter on every search node feasible, and it is a good example of Chapter 78's point that choosing the representation changes the sizing by orders of magnitude.

```
LISTING CONTENT
  listing documents  7M x ~5 KB         ~ 35 GB   (search index, x replicas)
  photos             7M x 30 photos x 4 sizes x ~200 KB ~ 170 TB, served by CDN

PAYMENTS
  1.2M bookings/day x ~6 ledger entries ~ 7M ledger rows/day
  over 7 years (retention)              ~ 18B rows, append-only
```

### 116.5.3 APIs

**Search returns candidates; it never promises availability:**

```http
GET /v2/search?ne=48.902,2.469&sw=48.815,2.224&checkin=2027-07-17&checkout=2027-07-20
               &adults=4&price_max=350&currency=EUR&amenities=wifi,kitchen&cursor=...
200 OK
{
  "results": [
    { "listingId": 88213409, "title": "Canal-side flat, 2 bedrooms",
      "lat": 48.871, "lng": 2.365, "rating": 4.91,
      "totalPrice": { "amount": 912.40, "currency": "EUR" },
      "thumbnail": "https://img.example-cdn.net/88213409/1/w720.jpg" }
  ],
  "cursor": "eyJvZmZzZXQiOjE4fQ",
  "searchId": "s-5c01..."
}
```

**A quote fixes the price and exchange rate for a short window:**

```http
POST /v2/quotes
{ "listingId": 88213409, "checkin": "2027-07-17", "checkout": "2027-07-20",
  "guests": { "adults": 4 }, "currency": "EUR" }

201 Created
{ "quoteId": "q-7f3a...", "expiresAt": "2027-06-01T10:30:00Z",
  "nights": [ { "date": "2027-07-17", "price": 260.00 },
              { "date": "2027-07-18", "price": 260.00 },
              { "date": "2027-07-19", "price": 230.00 } ],
  "cleaningFee": 60.00, "serviceFee": 102.40, "taxes": 0.00,
  "total": { "amount": 912.40, "currency": "EUR" },
  "hostCurrency": "EUR", "fxRate": null,
  "cancellationPolicy": "MODERATE" }
```

**Booking carries a client-generated idempotency key** (Chapter 20):

```http
POST /v2/reservations
Idempotency-Key: 3a9e5b0c-2f4e-4f7c-9a65-8c2d71f0b4e1
{ "quoteId": "q-7f3a...", "paymentMethodId": "pm-41b...", "messageToHost": "Hi! ..." }

201 Created
{ "reservationId": "HMX4Q2ZT9P", "status": "CONFIRMED", "total": { "amount": 912.40, "currency": "EUR" } }

409 Conflict
{ "error": "DATES_UNAVAILABLE", "message": "Those nights were just booked." }
```

**Hosts manage the calendar, and export it for other sites:**

```http
PUT /v2/listings/88213409/calendar
{ "ranges": [ { "start": "2027-08-01", "end": "2027-08-08", "blocked": true },
              { "start": "2027-07-01", "end": "2027-09-01", "price": 240.00, "minNights": 3 } ] }

GET /v2/listings/88213409/calendar.ics?token=...        (iCalendar export)
```

### 116.5.4 Data model

**The occupancy table is the heart of the system.** Every reason a night is unavailable (a reservation, a hold during checkout, a host block, an imported external booking) is one row, and the database forbids overlaps:

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

CREATE TYPE occupancy_kind AS ENUM ('HOLD', 'RESERVATION', 'HOST_BLOCK', 'EXTERNAL');

CREATE TABLE occupancy (
    id            BIGSERIAL PRIMARY KEY,
    listing_id    BIGINT        NOT NULL,
    stay          DATERANGE     NOT NULL,    -- [checkin, checkout): checkout night is free
    kind          occupancy_kind NOT NULL,
    reservation_id TEXT,
    expires_at    TIMESTAMPTZ,               -- only for HOLD
    created_at    TIMESTAMPTZ   NOT NULL DEFAULT now(),
    active        BOOLEAN       NOT NULL DEFAULT true,

    -- THE INVARIANT: no two active occupancies of one listing overlap.
    CONSTRAINT no_double_booking
        EXCLUDE USING gist (listing_id WITH =, stay WITH &&)
        WHERE (active)
);

CREATE INDEX ON occupancy (listing_id, lower(stay)) WHERE active;
CREATE INDEX ON occupancy (expires_at) WHERE kind = 'HOLD' AND active;
```

**Half-open ranges make back-to-back stays work.** `[2027-07-17, 2027-07-20)` and `[2027-07-20, 2027-07-23)` do not overlap, so one guest can check out on the morning another checks in. Closed ranges would wrongly reject that.

**Databases without exclusion constraints** get the same guarantee from one row per night with a unique key, which costs more rows and works everywhere:

```sql
-- MySQL-compatible alternative: one row per occupied night.
CREATE TABLE occupied_night (
    listing_id     BIGINT NOT NULL,
    night          DATE   NOT NULL,
    occupancy_id   BIGINT NOT NULL,
    PRIMARY KEY (listing_id, night)       -- a second booking of a night fails here
);
```

**The rest of the booking schema:**

```sql
CREATE TABLE reservation (
    reservation_id  TEXT PRIMARY KEY,                -- short, human-readable code
    listing_id      BIGINT NOT NULL,
    guest_id        BIGINT NOT NULL,
    host_id         BIGINT NOT NULL,
    checkin         DATE NOT NULL,
    checkout        DATE NOT NULL,
    status          TEXT NOT NULL,                   -- PENDING_PAYMENT, CONFIRMED, CANCELLED, ...
    quote_id        TEXT NOT NULL,
    total_minor     BIGINT NOT NULL,                 -- money in minor units, never floats
    currency        CHAR(3) NOT NULL,
    idempotency_key UUID NOT NULL UNIQUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    version         INT NOT NULL DEFAULT 0
);

CREATE TABLE nightly_price (
    listing_id  BIGINT,
    night       DATE,
    price_minor BIGINT NOT NULL,
    min_nights  SMALLINT,
    PRIMARY KEY (listing_id, night)
);
```

**Partitioning by `listing_id`** (Chapter 42) puts every row that the double-booking invariant touches on the same shard. **The conflict domain is one listing, so correctness never needs a cross-shard transaction.** A guest's list of trips, which needs lookup by `guest_id`, is a separate read model fed by events (Chapter 57), not a cross-shard query.

**Money is integers in minor units with a currency code.** Never floating point. A ledger that cannot add up exactly is not a ledger.

### 116.5.5 High level design

```mermaid
graph TB
    G[Guest / host apps] --> GW[API gateway + GraphQL aggregation]

    GW --> SR[Search service]
    GW --> LS[Listing service]
    GW --> PR[Pricing / quote service]
    GW --> RS[Reservation service<br/>saga orchestrator]
    GW --> MS[Messaging]
    GW --> RV[Reviews]

    SR --> IDX[(Search index<br/>geo + filters + blocked ranges)]
    SR --> AV[Availability bitmaps<br/>in memory]
    SR --> RK[Ranking model]
    SR --> PR

    RS --> DB[(Booking DB<br/>sharded by listing_id<br/>occupancy EXCLUDE constraint)]
    RS --> PAY[Payments service<br/>idempotent, ledger]
    PAY --> PSP[External payment<br/>processors]
    PAY --> LED[(Double-entry ledger)]

    DB -->|CDC| K[[Kafka]]
    K --> IXR[Indexer] --> IDX
    K --> AV
    K --> NOT[Notifications]
    K --> PO[Payout scheduler]
    K --> TRIPS[(Guest trips read model)]

    ICS[iCal importer<br/>polls external calendars] --> DB
    LS --> CDN[Photo CDN]
```

```
                           guest / host apps
                                  |
                     [API GATEWAY + GraphQL aggregation]
          /         |          |            |              \           \
     [SEARCH]   [LISTING]  [PRICING]   [RESERVATION]    [MESSAGING]  [REVIEWS]
      |   |   \     |          ^        (saga orchestrator)
      |   |    \  [PHOTO CDN]  |             |         \
      |   |     \--------------+             v          v
      |   |                          [BOOKING DB]     [PAYMENTS] --> [PROCESSORS]
      |   |                           sharded by        |  idempotency keys
      |   |                           listing_id        v
      |   |                           EXCLUDE no     [LEDGER] double-entry
      |   |                           overlaps
      |   |                              |
      |   |                              | CDC (every occupancy change)
      |   |                              v
      |   |                           [KAFKA] --> indexer --> [SEARCH INDEX]
      |   +---- [AVAILABILITY BITMAPS] <-+   --> notifications
      +-------- [SEARCH INDEX]           +   --> payout scheduler
                                         +   --> guest trips read model

   [iCAL IMPORTER] polls other sites' calendars -> EXTERNAL occupancy rows

   SEARCH SUGGESTS (eventually consistent, seconds behind)
   BOOKING DECIDES (the constraint is the only source of truth)
```

**The direction of data flow is the key property.** The booking database is the single writer of availability. Search, availability bitmaps, notifications, payouts, and the trips view are all downstream projections fed by change data capture. **Nothing downstream is ever consulted to decide whether a night can be sold.**

**Airbnb's own evolution followed this shape.** It began as a Ruby on Rails monolith and migrated over several years to a service-oriented architecture, with a GraphQL-based aggregation layer (Viaduct) between clients and services. Chapter 25 and Chapter 26 cover the general migration path.

### 116.5.6 Deep dive 1: search that is fast and nearly fresh

**Search is two stages: retrieve candidates cheaply, then rank a few hundred expensively.**

```
STAGE 1  RETRIEVAL       ~ 10 to 50 ms
  geo:        listings inside the map bounding box or near the place
  hard filters: guests, price band, property type, amenities, instant book
  availability: no blocked range intersects [checkin, checkout)
  -> up to ~1,000 candidates

STAGE 2  PRICING         ~ 30 to 80 ms
  exact total price for the dates, for the top ~300 candidates
  (nightly prices vary; fees; length-of-stay discounts)

STAGE 3  RANKING         ~ 30 to 100 ms
  ML model scores each candidate for this guest and query
  -> top 18 to 20 for the page, plus map pins
```

**Retrieval as an index query.** Each listing document holds its location as a `geo_point` and its unavailable periods as an array of `date_range` values, so availability becomes a range intersection filter inside the same query:

```json
{
  "size": 1000,
  "_source": ["listing_id"],
  "query": {
    "bool": {
      "filter": [
        { "geo_bounding_box": { "location": {
            "top_left":     { "lat": 48.902, "lon": 2.224 },
            "bottom_right": { "lat": 48.815, "lon": 2.469 } } } },
        { "range": { "max_guests": { "gte": 4 } } },
        { "range": { "base_price_eur": { "lte": 350 } } },
        { "terms_set": { "amenities": {
            "terms": ["wifi", "kitchen"],
            "minimum_should_match_script": { "source": "params.num_terms" } } } },
        { "range": { "min_nights": { "lte": 3 } } }
      ],
      "must_not": [
        { "range": { "blocked": {
            "gte": "2027-07-17", "lt": "2027-07-20", "relation": "intersects" } } }
      ]
    }
  }
}
```

**Freshness comes from streaming, not from batch.** Every insert or deactivation in the `occupancy` table is captured from the database log (Debezium or equivalent, Chapter 56) onto Kafka. An indexer consumes it and updates that listing's `blocked` ranges, typically within seconds. Section 116.1's six-hour batch becomes a lag measured in seconds, and stale results drop from a third of listings to a handful.

```java
@Component
public class AvailabilityIndexer {

    private final OccupancyRepository occupancy;   // read replica of the booking DB
    private final SearchIndexClient index;

    @KafkaListener(topics = "booking.occupancy.changes", concurrency = "12")
    public void onChange(OccupancyChanged event, Acknowledgment ack) {
        // Do not apply the delta blindly. Re-read the listing's full set of
        // active occupancies and write it whole: idempotent, order-independent,
        // and self-healing if an earlier event was missed (Chapter 20).
        List<DateRange> blocked = occupancy.activeRanges(event.listingId(),
                LocalDate.now(), LocalDate.now().plusDays(730));

        index.updatePartial(event.listingId(), Map.of(
                "blocked", blocked.stream().map(DateRange::toIndexJson).toList(),
                "availability_version", event.lsn()));          // reject older writes
        ack.acknowledge();
    }
}
```

**Writing the whole blocked set rather than a delta** means a reordered or replayed event can never leave the index wrong, because each write states the complete truth as of a log position. The `availability_version` lets the index ignore a write older than one it already applied, which is the same versioned-write idea as Chapter 34.

**An in-memory bitmap filter is the alternative at higher scale.** Section 116.5.2 showed that all availability fits in about 640 MB. A search node can hold a bitmap per listing, updated from the same Kafka topic, and filter candidates after a geo-and-attributes retrieval:

```java
@Component
public class AvailabilityBitmaps {

    private static final int HORIZON = 730;
    private final ConcurrentHashMap<Long, long[]> bits = new ConcurrentHashMap<>();
    private volatile LocalDate epoch = LocalDate.now();     // day 0 of the bitmap

    /** True if every night in [checkin, checkout) is free. */
    public boolean isFree(long listingId, LocalDate checkin, LocalDate checkout) {
        long[] words = bits.get(listingId);
        if (words == null) return true;                       // unknown: let booking decide
        int from = (int) ChronoUnit.DAYS.between(epoch, checkin);
        int to   = (int) ChronoUnit.DAYS.between(epoch, checkout);
        if (from < 0 || to > HORIZON) return false;
        for (int day = from; day < to; day++) {
            if ((words[day >>> 6] & (1L << (day & 63))) != 0) return false;
        }
        return true;
    }

    public void replace(long listingId, List<DateRange> blocked) {
        long[] words = new long[(HORIZON + 63) / 64];
        for (DateRange r : blocked) {
            int from = Math.max(0, (int) ChronoUnit.DAYS.between(epoch, r.start()));
            int to   = Math.min(HORIZON, (int) ChronoUnit.DAYS.between(epoch, r.end()));
            for (int d = from; d < to; d++) words[d >>> 6] |= 1L << (d & 63);
        }
        bits.put(listingId, words);                           // atomic swap per listing
    }
}
```

**Notice the unknown case returns true.** A missing bitmap means "this node does not know", and the safe answer for a suggestion system is to show the listing and let booking decide. **The filter may err toward showing a booked listing; it must never be the reason a booking is refused.**

**Ranking is where Airbnb has published the most.** Its papers describe moving search ranking from gradient-boosted trees to deep neural networks (KDD 2019, *Applying Deep Learning to Airbnb Search*) and learning listing embeddings from click sessions for real-time personalisation (KDD 2018, *Real-time Personalization using Embeddings for Search Ranking at Airbnb*). The marketplace twist is that ranking must serve both sides: a listing the guest loves but the host will decline is a bad result, so host acceptance likelihood and booking probability matter as much as click probability.

**Hot regions.** Section 116.1's 31,000 searches per second for one city land on the index shards holding that city if the index is partitioned geographically. Two mitigations: partition the index by listing ID hash rather than geography, so every query fans out but load spreads evenly (Chapter 43), and add read replicas of the whole index (Chapter 47), because search is read-only and replicas scale it linearly. A short-lived result cache keyed by the normalised query (rounded bounding box, dates, guests, filters) absorbs map-panning repeats, at the cost of seconds of staleness that booking already tolerates.

### 116.5.7 Deep dive 2: never selling a night twice

**Section 116.1's bug is the classic check-then-act race** (Chapter 51):

```
guest A: SELECT overlapping -> none
guest B: SELECT overlapping -> none            (A has not inserted yet)
guest A: INSERT reservation                    OK
guest B: INSERT reservation                    OK   <- double booking
```

**Four ways to close it, compared:**

| Approach | How | Verdict |
|---|---|---|
| Application check, then insert | `SELECT` then `INSERT` | **Broken.** The race above |
| Lock the listing row | `SELECT ... FOR UPDATE` on the listing, then check and insert | Correct; serialises bookings per listing, which is cheap at this write rate |
| **Database constraint** | Exclusion constraint on `(listing_id, stay)`, or unique `(listing_id, night)` | **Correct and simplest.** The database refuses the second insert |
| Distributed lock | Redis lock on the listing, then check and insert | Weaker: a lock that expires mid-transaction allows the race (Chapter 51). Unnecessary when the data is in one database |

**The constraint is the right default** because the invariant lives in the same place as the data, and no code path, batch job, admin tool, or future service can violate it, even one written by someone who never read this chapter.

**Holds make checkout safe without blocking the calendar forever.** Between "Book" and a confirmed payment there are seconds of authorisation, sometimes minutes of 3-D Secure challenge. A `HOLD` occupancy reserves the nights for that window; the constraint treats it like a reservation; a sweeper deactivates expired holds.

```java
@Service
public class ReservationService {

    private static final Duration HOLD_TTL = Duration.ofMinutes(15);

    private final JdbcTemplate jdbc;
    private final QuoteService quotes;
    private final PaymentsClient payments;
    private final ReservationRepository reservations;
    private final TransactionTemplate tx;

    public ReservationResult book(UUID idempotencyKey, String quoteId,
                                  String paymentMethodId, long guestId) {
        // 0. Replay: the same key returns the same outcome, whatever happened before.
        Optional<Reservation> existing = reservations.findByIdempotencyKey(idempotencyKey);
        if (existing.isPresent()) return ReservationResult.of(existing.get());

        Quote q = quotes.requireValid(quoteId, guestId);       // not expired, price locked
        String reservationId = ReservationCodes.next();

        // 1. HOLD: the constraint decides. One short local transaction.
        try {
            tx.executeWithoutResult(s -> {
                // Expired holds still count under the constraint (its predicate
                // cannot use now()), so clear this listing's expired holds first.
                // A stalled sweeper then costs nothing on the booking path.
                jdbc.update("""
                    UPDATE occupancy SET active = false
                    WHERE listing_id = ? AND kind = 'HOLD' AND active AND expires_at < now()
                    """, q.listingId());
                reservations.insertPending(reservationId, q, guestId, idempotencyKey);
                jdbc.update("""
                    INSERT INTO occupancy (listing_id, stay, kind, reservation_id, expires_at)
                    VALUES (?, daterange(?, ?, '[)'), 'HOLD', ?, now() + ?::interval)
                    """, q.listingId(), q.checkin(), q.checkout(), reservationId,
                        HOLD_TTL.toMinutes() + " minutes");
            });
        } catch (DataIntegrityViolationException e) {
            if (isExclusionViolation(e)) return ReservationResult.datesUnavailable();
            if (isDuplicateIdempotencyKey(e)) {
                // A concurrent request with the same key won the race; return its result.
                return ReservationResult.of(reservations.findByIdempotencyKey(idempotencyKey).orElseThrow());
            }
            throw e;
        }

        // 2. AUTHORISE payment. Idempotent on the reservation ID (Section 116.5.8).
        PaymentResult auth = payments.authorise(reservationId, q.total(), paymentMethodId);

        // 3. CONFIRM or COMPENSATE, each a local transaction.
        if (auth.approved()) {
            tx.executeWithoutResult(s -> {
                int held = jdbc.update("""
                    UPDATE occupancy SET kind = 'RESERVATION', expires_at = NULL
                    WHERE reservation_id = ? AND kind = 'HOLD' AND active
                    """, reservationId);
                if (held != 1) throw new HoldExpiredException(reservationId);
                reservations.markConfirmed(reservationId);
                outbox.publish(new ReservationConfirmed(reservationId, q));   // Chapter 56 outbox
            });
            payments.capture(reservationId);   // or capture later, per policy
            return ReservationResult.confirmed(reservationId);
        }

        tx.executeWithoutResult(s -> {
            jdbc.update("UPDATE occupancy SET active = false WHERE reservation_id = ?", reservationId);
            reservations.markPaymentDeclined(reservationId);
        });
        return ReservationResult.paymentDeclined(auth.declineCode());
    }

    private static boolean isExclusionViolation(Throwable t) {
        for (; t != null; t = t.getCause()) {
            if (t instanceof SQLException s && "23P01".equals(s.getSQLState())) return true;
        }
        return false;
    }

    private static boolean isDuplicateIdempotencyKey(Throwable t) {
        for (; t != null; t = t.getCause()) {
            if (t instanceof SQLException s && "23505".equals(s.getSQLState())
                    && String.valueOf(s.getMessage()).contains("idempotency_key")) return true;
        }
        return false;
    }
}
```

**Three properties worth naming:**

- **The race is decided by the constraint,** surfaced as SQLSTATE `23P01` (exclusion violation) and returned to the guest as `409 DATES_UNAVAILABLE`.
- **No transaction is held open across the payment call.** Holding a database transaction and its locks during a network call to an external processor is how a slow processor becomes a database outage.
- **If the hold expires during a slow authorisation,** the confirm step updates zero rows and the saga must void the authorisation. The sweeper and the confirm step race safely because both are conditional updates on the same row.

**The booking flow is a saga** (Chapter 59), orchestrated by the reservation service and persisted in the reservation's status so a crash at any step resumes rather than forgets:

```
PENDING_PAYMENT --authorised--> CONFIRMED --captured--> PAID --check-in + 24h--> PAYOUT_SCHEDULED
       |                            |
       | declined / expired         | host cancels, guest cancels
       v                            v
   CANCELLED                    CANCELLED + refund per policy (compensation)
   (hold released,              (occupancy deactivated, payment refunded,
    auth voided)                 ledger reversal entries)
```

**A recovery worker scans for reservations stuck in `PENDING_PAYMENT`** beyond the hold TTL, asks the payments service for the authoritative status under the same idempotency key, and drives each one to `CONFIRMED` or `CANCELLED`. **That worker is what removes Section 116.1's seventy-four "charged, no reservation" cases**, because a crash between steps is now a delay, not a loss.

**Request to Book** works the same way with a longer clock. The host has a fixed response window (Airbnb publishes 24 hours); the payment is authorised but not captured; the design must choose whether to hold the dates during that window. Holding protects the guest and costs the host other bookings if they decline; not holding means acceptance can fail. Either is defensible; what is not defensible is leaving it unspecified.

**Cross-platform double bookings are a different problem with a weaker fix.** Hosts who list on several sites export their calendar as iCalendar and import the others'. Importing is polling: the iCal importer fetches each external feed periodically, diffs it, and writes `EXTERNAL` occupancy rows. **Between polls, both platforms can sell the same night,** and no constraint inside one platform can prevent it. Mitigations are partial: poll more often for active listings, serve the export feed with short cache lifetimes, and offer channel managers an API with push updates. **Be honest about which invariants you can enforce: inside your database, absolutely; across someone else's, only probabilistically.**

### 116.5.8 Deep dive 3: payments that never charge twice

**A timeout is not a failure. It is the absence of information.** The processor may have charged the card, declined it, or never received the request. Section 116.1 treated it as a failure and retried with a new request, which the processor correctly treated as a new charge.

**Idempotency must hold end to end:**

```
client          -> Idempotency-Key on POST /reservations
reservation svc -> reservation_id is the business key for the payment
payments svc    -> idempotency record keyed by (reservation_id, operation)
processor       -> the processor's own idempotency key header on every call
```

**Airbnb published its approach in "Avoiding Double Payments in a Distributed Payments System" (2019),** describing Orpheus, a general-purpose idempotency library. Its central idea is to split each request into three phases with separate database transactions: a **pre-RPC** phase that records the request and takes a lease on the idempotency key, the **RPC** phase that calls the external system with no database transaction open, and a **post-RPC** phase that records the response. Errors are classified as retryable or not, and a repeated request with the same key returns the stored response instead of calling the processor again.

**The same pattern in Spring Boot:**

```java
@Service
public class IdempotentPaymentExecutor {

    private final IdempotencyRepository store;
    private final ProcessorClient processor;
    private final TransactionTemplate tx;

    public PaymentResult authorise(String reservationId, Money amount, String paymentMethodId) {
        String key = reservationId + ":AUTHORISE";

        // PRE-RPC: record intent and take a lease. If a response already exists,
        // return it: this is the whole point.
        IdempotencyRecord rec = tx.execute(s -> {
            IdempotencyRecord r = store.findForUpdate(key)
                    .orElseGet(() -> store.insertNew(key, amount, paymentMethodId));
            if (r.hasFinalResponse()) return r;
            if (r.leaseHeldByOther(Instant.now()))
                throw new ConcurrentRequestException(key);       // another worker is mid-flight
            store.takeLease(key, Instant.now().plusSeconds(30));
            return r;
        });
        if (rec.hasFinalResponse()) return rec.response();

        // RPC: no database transaction open. The processor deduplicates on
        // the same key, so a retry of a call that actually succeeded returns
        // the original charge rather than creating a new one.
        PaymentResult result;
        try {
            result = processor.authorise(amount, paymentMethodId, /* idempotencyKey */ key);
        } catch (ProcessorTimeoutException | ProcessorUnavailableException e) {
            // Unknown outcome. Keep the record open; the recovery worker or the
            // next retry calls again with the SAME key and learns the truth.
            tx.executeWithoutResult(s -> store.releaseLease(key));
            throw new RetryableUnknownOutcome(key, e);
        }

        // POST-RPC: record the final response. Non-retryable declines are final too.
        tx.executeWithoutResult(s -> store.saveResponse(key, result));
        return result;
    }
}
```

**The critical line is the comment on the timeout.** The executor never decides that an unknown outcome was a failure. It retries with the same key, and the processor's own idempotency returns the original result. **Two keys, yours and the processor's, both derived from the same business identifier, make a retry safe at every hop.**

**Double-entry bookkeeping** records every money movement as balanced entries, so the books always sum to zero and any discrepancy is detectable (Chapter 121 covers payment systems in full):

```
On capture (guest pays 912.40 EUR):
  DEBIT   guest_receivable          912.40
  CREDIT  host_payable              810.00     (nights + cleaning fee, held until check-in)
  CREDIT  platform_revenue          102.40     (service fee)
                                    ------
  debits 912.40 = credits 912.40: every transaction balances

On payout (24 h after check-in):
  DEBIT   host_payable              810.00
  CREDIT  cash_out_in_transit       810.00

On guest cancellation with 50% refund:
  reversal entries, never UPDATE or DELETE of existing rows
```

**Payout timing matters for trust and fraud.** Airbnb's published practice is to release host payouts about a day after the guest checks in, which means the platform holds funds through the riskiest window and can refund a guest whose listing did not match its description.

**Reconciliation is the safety net.** A daily job compares the ledger with the processors' settlement reports. Every capture without a reservation, every reservation without a capture, and every amount mismatch becomes an exception that is resolved automatically (refund, void) or routed to a person. **No idempotency design is perfect against bugs; reconciliation is how you find out.**

**Multi-currency.** The guest pays in their currency, the host is paid in theirs, and the exchange rate is fixed at quote time and stored with the quote, so the amount the guest agreed to never changes underneath them. Ledger entries record both the original currency amount and the converted amount; the platform carries the FX exposure between capture and payout.

### 116.5.9 Pricing, reviews, and messaging

**Pricing** produces a quote from nightly prices, length-of-stay discounts, cleaning fees, service fees, and taxes. Airbnb offers hosts price suggestions from a demand model (described in its KDD 2018 paper on dynamic pricing); the host stays in control of the final price. Two rules matter for the system: **a quote is immutable and expires**, so the price a guest saw is the price they pay, and **search shows an estimated total for the top candidates only**, because computing exact quotes for a thousand candidates on every map pan is wasted work.

**Reviews are double-blind.** Airbnb's published policy is that guest and host each have 14 days after checkout to review, and neither review is visible until both are submitted or the window closes. That is a small state machine with a scheduled deadline:

```sql
CREATE TABLE review (
    reservation_id TEXT,
    author_role    TEXT,               -- GUEST or HOST
    rating         SMALLINT,
    body           TEXT,
    submitted_at   TIMESTAMPTZ NOT NULL,
    published_at   TIMESTAMPTZ,        -- NULL until reveal
    PRIMARY KEY (reservation_id, author_role)
);

-- Reveal when the second review arrives (run in the same transaction as the insert),
-- and by a scheduled job for windows that closed with only one review.
UPDATE review SET published_at = now()
WHERE reservation_id = :rid AND published_at IS NULL
  AND ( (SELECT count(*) FROM review WHERE reservation_id = :rid) = 2
        OR :checkout_date + INTERVAL '14 days' <= now() );
```

**Double-blind reveal prevents retaliation**, and it is a good example of a product rule that is really a consistency rule: no reader may observe one review before the pair is complete.

**Messaging** between guest and host is a per-conversation ordered log (Chapter 103 and Chapter 112 cover messaging systems). Its marketplace-specific concerns are trust and safety: scanning for attempts to move payment off-platform, and linking every thread to a listing and reservation so support can see context.

### 116.5.10 Scaling and failure handling

**Scaling each tier:**

```
SEARCH       stateless query nodes; index replicas for read throughput;
             ID-hash partitioning to avoid hot cities; short result cache
AVAILABILITY bitmaps replicated to every search node (640 MB); fed by CDC
LISTINGS     read-through cache (Chapter 33); photos via CDN (Chapter 32)
BOOKING DB   sharded by listing_id; each shard leader-follower (Chapter 44);
             booking writes are ~150/s, so shards are sized for data, not load
PAYMENTS     modest throughput; scaled for correctness and isolation,
             bulkheaded per processor (Chapter 60)
EVENTS       Kafka partitioned by listing_id, preserving per-listing order
```

**Failure handling:**

| Failure | Effect | Handling |
|---|---|---|
| Search index lagging | Some booked listings shown | Booking re-checks via the constraint; lag alarm; 409 handled in UX with alternatives |
| CDC pipeline down | Search freshness degrades | Index serves stale; booking unaffected; replay from log position on recovery |
| Booking shard leader fails | Bookings for those listings fail briefly | Failover (Chapter 48); clients retry with the same idempotency key |
| Processor timeout | Unknown payment outcome | Retry with same key; recovery worker resolves; never a new key |
| Processor outage | Cannot authorise | Circuit breaker (Chapter 60); fail over to a second processor where the card allows; holds expire cleanly |
| Crash between steps | Partial saga | Status persisted; recovery worker drives forward or compensates |
| Hold sweeper down | Expired holds block nights | Booking path clears a listing's expired holds before inserting; sweeper is idempotent and catches up |
| iCal feed unreachable | External bookings not imported | Keep last known blocks; alert host after repeated failures |
| Ledger and processor disagree | Money mismatch | Daily reconciliation; automatic void or refund; human review queue |
| Region outage | Users in region affected | Stateless tiers fail over; booking DB promotes replicas in another region with care for in-flight holds |
| Hot listing (a viral property) | Contention on one listing | Constraint serialises it; only one guest can win; others receive a fast 409 |

**The governing rule: degrade search, never correctness.** Every failure in the suggestion path produces staler or fewer results. Every failure in the booking path produces a refusal or a delay, never a double sale or a double charge.

## 116.6 Architecture Diagram

```mermaid
graph LR
    subgraph Suggest["SEARCH SUGGESTS (eventually consistent)"]
        Q[Search query] --> RET[Retrieve: geo + filters<br/>+ blocked-range filter]
        RET --> BM[Bitmap check<br/>unknown = show]
        BM --> PRI[Exact price<br/>top ~300]
        PRI --> RANK[ML ranking]
    end

    subgraph Decide["BOOKING DECIDES (strong, per listing)"]
        B[Book with Idempotency-Key] --> H[INSERT HOLD<br/>EXCLUDE constraint]
        H -->|23P01| X[409 dates unavailable]
        H --> AU[Authorise payment<br/>same key end to end]
        AU --> CF[Confirm: HOLD -> RESERVATION<br/>+ outbox event]
        AU -->|declined| CP[Compensate: release hold]
    end

    subgraph Money["PAYMENTS (idempotent, reconciled)"]
        AU --> PRE[pre-RPC: record + lease]
        PRE --> RPC[processor call<br/>no DB txn open]
        RPC --> POST[post-RPC: store response]
        POST --> LED[(Double-entry ledger)]
        REC[Daily reconciliation] -.-> LED
    end

    CF -->|CDC| K[[Kafka]]
    K --> RET
    K --> BM
```

```
  SEARCH SUGGESTS (seconds stale is fine)
    query -> retrieve (geo, filters, blocked ranges NOT intersecting dates)
          -> bitmap check (unknown -> show it; booking will decide)
          -> exact price for top ~300 -> ML ranking -> page of ~20

  BOOKING DECIDES (exactly correct, per listing)
    Book + Idempotency-Key
      -> INSERT HOLD  [EXCLUDE (listing_id =, stay &&)]   -- 23P01 -> 409
      -> authorise payment (same business key end to end)
      -> UPDATE HOLD -> RESERVATION, outbox event         -- or compensate
      -> capture; payout ~24 h after check-in

  PAYMENTS (never twice)
      pre-RPC  record intent, take lease       (txn 1)
      RPC      processor call, its own idempotency key, NO txn open
      post-RPC store final response            (txn 2)
      timeout  -> unknown, retry SAME key; never a new one
      ledger   double-entry, append-only; daily reconciliation vs processor

  booking DB --CDC--> Kafka --> search index, bitmaps, notifications, payouts
  (one writer of availability; everything else is a projection)
```

## 116.7 Request Flow

```mermaid
sequenceDiagram
    participant G as Guest app
    participant S as Search
    participant P as Pricing
    participant R as Reservation svc
    participant D as Booking DB
    participant Y as Payments
    participant X as Processor
    participant K as Kafka

    G->>S: search Paris, 17 to 20 July, 4 guests
    S-->>G: 20 results (one booked 2 s ago, index not yet updated)
    G->>P: POST /quotes (listing 88213409)
    P-->>G: quote q-7f3a, 912.40 EUR, expires in 30 min
    G->>R: POST /reservations, Idempotency-Key K1
    R->>D: INSERT reservation + HOLD occupancy
    D-->>R: ERROR 23P01 exclusion violation
    R-->>G: 409 DATES_UNAVAILABLE
    Note over G: app shows similar available listings

    G->>R: POST /reservations (another listing), Idempotency-Key K2
    R->>D: INSERT reservation + HOLD
    D-->>R: OK
    R->>Y: authorise(res HMX4Q2, 912.40 EUR)
    Y->>X: authorise, processor idempotency key HMX4Q2:AUTHORISE
    X--xY: timeout (charge actually succeeded)
    Y->>X: retry, SAME key
    X-->>Y: approved (original authorisation returned)
    Y-->>R: approved
    R->>D: HOLD -> RESERVATION, status CONFIRMED, outbox row
    R-->>G: 201 CONFIRMED HMX4Q2
    D->>K: CDC: occupancy changed (listing)
    K->>S: indexer rewrites blocked ranges for the listing
```

1. **Search returns a listing that was booked seconds ago,** which is acceptable because it only suggests.
2. **The booking attempt hits the exclusion constraint,** and the guest gets a fast, honest 409 with alternatives.
3. **The second attempt holds the dates in one short transaction,** then authorises payment with no transaction open.
4. **A processor timeout is retried with the same key,** and the processor returns the original authorisation instead of charging again.
5. **Confirmation converts the hold and writes an outbox event** in one local transaction.
6. **CDC updates search within seconds,** so the next guest does not see the listing for those dates.

## 116.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Search index | Candidate retrieval | Stale availability | CDC updates in seconds; booking re-checks |
| Availability bitmaps | Fast date filter | Missing or stale | Unknown means show; never refuses a booking |
| Ranking model | Order candidates | Slow inference | Rank only the top few hundred; timeout to a simpler score |
| Pricing and quotes | Exact, locked price | Price drift between view and pay | Immutable, expiring quotes with FX rate |
| Occupancy table | Source of truth for nights | Check-then-act race | Exclusion constraint or unique per night |
| Holds | Reserve during checkout | Never released | TTL, sweeper, conditional confirm |
| Reservation saga | Orchestrates booking | Crash mid-flow | Persisted status, recovery worker, compensation |
| Idempotency store | Deduplicates requests | New key on retry | Business-derived keys; three-phase execution |
| Processor client | External payments | Timeout as failure | Unknown outcome; retry same key |
| Ledger | Records money | Mutable rows, floats | Append-only, double-entry, minor units |
| Reconciliation | Detects mismatches | Absent | Daily comparison with settlement reports |
| CDC and Kafka | Projections | Lag or loss | Log positions, idempotent whole-state writes |
| iCal importer | External calendars | Polling gap | Frequent polls for active listings; honest limits |
| Review reveal | Double-blind | Early visibility | Reveal only when both submitted or deadline |

## 116.9 Production Example

**Airbnb's payments engineering is the clearest public source for this chapter.** The 2019 post *Avoiding Double Payments in a Distributed Payments System* describes Orpheus, the idempotency library behind Section 116.5.8: requests split into pre-RPC, RPC, and post-RPC phases with separate transactions, leases on idempotency keys, explicit classification of retryable and non-retryable errors, and stored responses returned on replay. Airbnb's later posts on its payments platform describe moving payments into dedicated services with a ledger designed for auditability.

**Search ranking is extensively published.** *Real-time Personalization using Embeddings for Search Ranking at Airbnb* (Grbovic and Cheng, KDD 2018) describes listing embeddings learned from booking and click sessions. *Applying Deep Learning to Airbnb Search* (Haldar et al., KDD 2019) and its follow-ups describe the move from gradient-boosted trees to neural ranking and, candidly, the many experiments that failed along the way. Airbnb's pricing paper, *Customized Regression Model for Airbnb Dynamic Pricing* (KDD 2018), covers host price suggestions.

**Architecture and infrastructure.** Airbnb has described its migration from a Rails monolith ("Monorail") to a service-oriented architecture, and Viaduct, its GraphQL-based data-oriented service mesh. Earlier, it published SmartStack for service discovery (Chapter 63) and *How We Partitioned Airbnb's Main Database in Two Weeks*, which split a single MySQL database by function. Airbnb also created Apache Airflow and Apache Superset, and open-sourced Chronon, its feature platform for machine learning.

**Product policies cited in this chapter are Airbnb's public ones:** a 24-hour response window for requests to book, host payouts released about a day after check-in, double-blind reviews with a 14-day window, and calendar import and export via iCalendar. The double-booking constraint design in Section 116.5.7 is a standard technique rather than a description of Airbnb's internal schema.

## 116.10 Advantages

- **The double-booking invariant is enforced by the database,** so no code path can violate it.
- **The conflict domain is one listing,** so correctness never needs cross-shard transactions.
- **Search is fast and nearly fresh** without being trusted for decisions.
- **Holds plus a saga** make checkout safe across slow payment flows.
- **End-to-end idempotency keys** make every retry safe, including after timeouts.
- **Double-entry ledger plus reconciliation** catches the bugs idempotency misses.
- **CDC gives one writer of availability** and many cheap projections.
- **Availability as bitmaps** fits the whole marketplace in memory.

## 116.11 Limitations

- **Search can still show a just-booked listing,** so the UX must handle 409s gracefully.
- **Cross-platform double bookings cannot be prevented** with polled iCal feeds.
- **Holds take nights off the market** during checkout, occasionally blocking another guest.
- **Exclusion constraints are PostgreSQL-specific;** per-night rows cost more storage elsewhere.
- **Payment flows across many processors and methods** are genuinely complex to make idempotent.
- **Reconciliation finds errors after the fact,** not before.
- **Two-sided ranking is hard to evaluate,** because guest and host objectives conflict.

## 116.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Search eventually consistent | Fast, cheap, scalable | Occasional 409 at checkout | Every search hits the source of truth |
| CDC into search | Seconds of staleness | Pipeline to operate | Hours of staleness (Section 116.1) |
| DB constraint for availability | Invariant holds for every code path | Database-specific features | Races in application checks |
| Row lock instead of constraint | Portable | Easy to forget in one code path | Same race the constraint prevents |
| Distributed lock | Works across stores | Lease expiry races; extra dependency | Unnecessary when data is in one DB |
| Holds during checkout | Safe slow payments | Nights briefly off the market | Payment succeeds, nights gone |
| Saga with recovery worker | No partial bookings | State machine to maintain | Charged with no reservation |
| End-to-end idempotency keys | No double charges | Key plumbing everywhere | Timeouts cause duplicate charges |
| Double-entry ledger | Auditable, self-checking | More rows, more care | Money errors go unnoticed |
| Shard by listing_id | Local invariants | Guest views need projections | Cross-shard transactions |

**The central trade:** a marketplace splits into a suggestion system and a decision system. **The suggestion system buys speed with staleness; the decision system buys correctness with a small amount of latency on a tiny write volume.** The mistake in Section 116.1 was letting the suggestion system's staleness leak into decisions, and letting the decision system's correctness depend on application code rather than on the database.

## 116.13 Common Mistakes

- **Check-then-insert for availability,** the race that double-books.
- **Trusting search or a cache** to decide whether a night can be sold.
- **Closed date ranges,** so back-to-back stays are rejected.
- **Holding a database transaction open across the payment call.**
- **Treating a timeout as a failure** and retrying with a new key.
- **Idempotency only at the API edge,** not through to the processor.
- **Money as floating point,** or currencies without explicit codes.
- **Mutable ledger rows** instead of reversal entries.
- **No recovery worker** for sagas stuck mid-flow.
- **Applying CDC deltas blindly,** so reordered events corrupt the index.
- **Partitioning the search index by geography** and melting the shard for a hot city.
- **Promising no cross-platform double bookings** while polling iCal every few hours.

## 116.14 Interview Questions

1. Estimate the storage for every listing's availability for two years. What representation would you choose, and why?
2. Why is it acceptable for search to show a booked listing?
3. Show the race in check-then-insert and three ways to close it. Which would you pick?
4. Why does sharding by `listing_id` matter for correctness?
5. Why use half-open date ranges?
6. How do holds work, and what happens if a hold expires mid-payment?
7. Walk through the booking saga and its compensations.
8. A payment call times out. What do you do, and why must you not generate a new key?
9. Describe Orpheus's three phases and why no transaction is open during the RPC.
10. How would you keep the search index fresh, and how do you handle out-of-order events?
11. Why can you not prevent double bookings across platforms?
12. How would you design double-blind reviews?
13. How do you handle a hot city during a major event?

## 116.15 Production Best Practices

- **Enforce the availability invariant in the database** with an exclusion constraint or per-night unique keys.
- **Use half-open ranges** `[checkin, checkout)` everywhere.
- **Partition booking data by listing,** so the invariant is always shard-local.
- **Let search suggest and booking decide;** design the UX for a fast, helpful 409.
- **Stream availability changes into search** via CDC; write whole state per listing with a version.
- **Hold nights during checkout** with a TTL, a sweeper, and a conditional confirm.
- **Never hold a database transaction across an external call.**
- **Persist the saga's state** and run a recovery worker for stuck reservations.
- **Derive idempotency keys from business identifiers** and pass them to the processor.
- **Treat timeouts as unknown outcomes;** retry with the same key, never a new one.
- **Keep an append-only double-entry ledger** in integer minor units.
- **Reconcile daily** against processor settlement reports.
- **Fix price and FX in an expiring quote.**
- **Replicate the search index and partition it by ID hash** to absorb hot regions.

## 116.16 Summary

Section 116.1's marketplace failed in the three ways a marketplace can. Search showed a third of booked listings as available because availability reached the index by batch every six hours. Bookings double-sold more than a thousand listings because availability was checked by the application and then inserted, a race two guests could both win. And payments charged hundreds of guests twice because a timeout was treated as a failure and retried as a new charge, while a crash between charging and inserting left dozens of guests paying for reservations that did not exist.

**The architecture separates suggesting from deciding.** Search retrieves candidates by place, filters, and dates from an index fed by change data capture in seconds, prices only the top few hundred, and ranks them with a model; it is allowed to be slightly stale because it never decides anything. The booking path decides, and its decision rests on a single invariant enforced by the database: no two active occupancies of one listing may overlap, expressed as an exclusion constraint over half-open date ranges or as unique rows per night. Because that invariant concerns one listing, partitioning by listing keeps it on one shard, and because booking volume is tiny relative to listings, serialising per listing costs nothing.

**The booking itself is a saga.** A hold reserves the nights in one short transaction, payment is authorised with no transaction open, and confirmation converts the hold and emits an event in another, with compensation on decline and a recovery worker that drives any stuck reservation forward or back. Payments carry idempotency keys derived from the reservation all the way to the processor, so a timeout is answered by retrying the same request and learning what happened, which is the approach Airbnb published as Orpheus. A double-entry ledger records every movement, and daily reconciliation against the processors catches whatever the rest of the design missed.

**The lesson that generalises beyond Airbnb:** decide which component is allowed to make each decision, give that component the strongest guarantee the data store can enforce, and let everything else be a fast, stale projection that only suggests. Be equally clear about what you cannot guarantee: across another platform's calendar, polling makes double bookings rarer, never impossible.

## 116.17 Quick Revision Notes

- **Search suggests, booking decides.** Stale search is fine; stale decisions are not.
- **Availability invariant in the database:** `EXCLUDE USING gist (listing_id WITH =, stay WITH &&)`, or unique `(listing_id, night)`.
- **Half-open ranges** `[checkin, checkout)` allow back-to-back stays.
- **Shard by `listing_id`:** the conflict domain is one listing, so no cross-shard transactions.
- **2 years of availability for 7M listings = ~640 MB as bitmaps.**
- **CDC into search** with whole-state, versioned writes per listing.
- **Holds with TTL** during checkout; sweeper; conditional confirm.
- **Saga:** hold, authorise, confirm, capture, payout; compensations; recovery worker.
- **Never hold a DB transaction across a payment call.**
- **Timeout = unknown outcome.** Retry with the SAME key. Orpheus: pre-RPC, RPC, post-RPC.
- **Double-entry, append-only ledger in minor units;** daily reconciliation with processors.
- **Quotes are immutable and expire,** fixing price and FX.
- **Cross-platform iCal sync is polling:** reduces, never eliminates, double bookings.
- **Double-blind reviews:** reveal when both submitted or 14 days pass.

## 116.18 Mini Quiz

1. Two guests book the same nights 40 ms apart. With an exclusion constraint, what exactly happens?
2. Why is it safe for the availability bitmap to return "free" when it has no data?
3. Why should booking data be sharded by listing rather than by guest?
4. A processor call times out. Why is generating a new idempotency key wrong?
5. The service crashes after authorising payment and before confirming. What happens next?
6. Why write the whole blocked set to the search index instead of applying deltas?
7. Why can a guest still be double-booked across two platforms?

**Answers**

1. Both requests begin transactions and insert a `HOLD` occupancy for the same listing with overlapping ranges. The exclusion constraint's index makes the second insert wait for the first transaction to finish; when the first commits, the second insert is checked against the committed row, the ranges overlap, and PostgreSQL raises SQLSTATE `23P01`, an exclusion violation. The reservation service catches it and returns `409 DATES_UNAVAILABLE`, ideally with similar available listings. No application code had to check anything, and no ordering of the two requests can produce two active occupancies, because the database refuses the state itself.

2. Because the bitmap belongs to the suggestion system, and its only job is to avoid showing listings that are obviously unavailable. If it wrongly shows a booked listing, the cost is one guest getting a 409 at booking time, which the booking path handles correctly. If it wrongly hid an available listing, the cost would be a lost booking, and if it were ever consulted to refuse a booking, a missing entry would block a legitimate sale. Making unknown mean "show it" keeps the bitmap strictly advisory, so its staleness or incompleteness can reduce result quality but never correctness.

3. Because the invariant that must be enforced, no overlapping occupancies, concerns a single listing. If all of a listing's occupancy rows live on one shard, the constraint is a local check inside one database and needs no distributed transaction or lock. Sharding by guest would scatter one listing's reservations across many shards, making the check a cross-shard operation that is slow, complex, and exactly where races reappear. The guest-centric view, a list of my trips, is a read query that tolerates staleness, so it is served from a projection built from reservation events rather than by sharding the source of truth around it.

4. Because a timeout carries no information about whether the processor executed the request. It may have charged the card and the response was lost. A new key tells the processor this is a different payment, and it will dutifully charge again, which is precisely Section 116.1's three hundred double charges. Retrying with the same key lets the processor recognise the request: if the first attempt succeeded, it returns the original result without charging again, and if it never arrived, it executes it now. The outcome converges to exactly one charge either way.

5. The reservation remains in `PENDING_PAYMENT` with an active hold, and its status is persisted. A recovery worker periodically scans for reservations in that state past a threshold, asks the payments service for the authoritative outcome under the same idempotency key, which returns the stored authorisation, and then drives the saga forward by converting the hold to a reservation and confirming. If the hold had expired and the nights were taken by someone else in the meantime, the confirm step updates zero rows and the worker compensates by voiding the authorisation and notifying the guest. Either way the guest is never charged without a reservation.

6. Because CDC events can arrive out of order or be replayed after a consumer restart, and applying a delta such as "remove block for reservation X" in the wrong order relative to "add block for reservation Y" can leave the index in a state that never existed in the database. Re-reading the listing's complete set of active occupancies and writing all of it makes each update idempotent and order-independent: whatever event triggered it, the index ends up matching the database as of that read. Recording the source log position as a version lets the index reject a write older than one already applied, so a delayed update cannot overwrite a newer one.

7. Because the two platforms have separate databases and no shared constraint. Each learns about the other's bookings only by polling an iCalendar export feed at intervals, typically minutes to hours apart. If a guest books on the other platform and a guest books here between two polls, both platforms see the night as free at the moment of sale, and both sales succeed. Polling more often narrows the window, and push-based channel manager APIs narrow it further, but no design inside one platform can enforce an invariant across another platform's data. The honest product answer is to reduce the window and handle the remaining conflicts with clear rebooking and compensation policies.

## 116.19 Hands-on Exercise

**Part 1: reproduce the race.** Implement check-then-insert booking in Spring Boot against PostgreSQL. Fire 200 concurrent requests for the same listing and dates and count successful bookings.

**Part 2: fix it with the constraint.** Add the `occupancy` table with the exclusion constraint and half-open ranges. Repeat Part 1 and confirm exactly one success and 199 clean 409s. Confirm back-to-back stays still succeed.

**Part 3: the per-night alternative.** Implement the `occupied_night` design in MySQL and compare storage, insert latency, and behaviour under the same concurrent test.

**Part 4: holds and expiry.** Add holds with a 2-minute TTL, a sweeper, and a conditional confirm. Simulate a payment that takes 3 minutes and confirm the saga voids the authorisation when the hold has expired and the nights were resold.

**Part 5: idempotent payments.** Build a fake processor that honours an idempotency key and randomly times out after succeeding. Implement the three-phase executor and confirm, over 10,000 bookings, that no card is charged twice and no charge lacks a reservation.

**Part 6: crash recovery.** Kill the reservation service at random points in the saga. Implement the recovery worker and verify every reservation ends in `CONFIRMED` or `CANCELLED` with matching payment state.

**Part 7: fresh search.** Stream occupancy changes with Debezium into Kafka and an Elasticsearch index with a `date_range` field. Measure the lag from booking to search exclusion, then inject reordered events and confirm whole-state, versioned writes keep the index correct.

**Part 8: bitmaps.** Load 7 million synthetic listings with random bookings into the in-memory bitmap structure. Measure memory and the time to filter 1,000 candidates for a date range.

## 116.20 Further Reading

- Airbnb Engineering, *Avoiding Double Payments in a Distributed Payments System* (2019), on Orpheus and three-phase idempotency.
- Grbovic and Cheng, *Real-time Personalization using Embeddings for Search Ranking at Airbnb* (KDD 2018).
- Haldar et al., *Applying Deep Learning to Airbnb Search* (KDD 2019), and the follow-up papers on improving deep learning for search ranking.
- Ye et al., *Customized Regression Model for Airbnb Dynamic Pricing* (KDD 2018).
- Airbnb Engineering posts on the migration from the Rails monolith to a service-oriented architecture, Viaduct, SmartStack, and *How We Partitioned Airbnb's Main Database in Two Weeks*.
- The PostgreSQL documentation on range types and exclusion constraints, and the Debezium documentation on change data capture.
- Stripe's documentation on idempotent requests, for the processor side of end-to-end idempotency.
- Chapter 20 for idempotency, Chapter 51 for why distributed locks are weaker than constraints, Chapter 52 and Chapter 59 for distributed transactions and sagas, Chapter 56 for the outbox and CDC, Chapter 57 for read models, Chapter 42 for sharding, Chapter 89 for the low level design of hotel booking, Chapter 121 for payment systems, and Chapter 124 for ticket booking, which shares the inventory problem under far higher contention.

---

**Next chapter: Chapter 117, Uber and Ride Sharing.** A marketplace where the inventory moves: tracking millions of drivers in real time, matching riders to nearby drivers in seconds with geospatial indexes, pricing by live supply and demand, and keeping a trip's state correct across phones that lose signal.
