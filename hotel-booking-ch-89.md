# Chapter 89: Hotel Booking

## 89.1 Problem Statement

A hotel group runs 38 hotels with 5,900 rooms. It sells rooms through its own website, a call centre, and two online travel agencies connected through a channel manager. The booking engine is a Spring Boot service on PostgreSQL.

New Year's weekend exposes four defects.

**214 double bookings.** The engine checks availability with one query, counting reservations that overlap the requested dates, and then inserts the reservation in a second step. When the website and an agency feed both sell the last deluxe king for 31 December within the same second, both counts say one room is left and both inserts succeed. **31 guests are "walked"**: relocated to competitor hotels at the group's expense, with a free night as an apology.

**1,100 room-nights show as sold out but are empty.** The overlap query is written with inclusive comparisons, `check_in <= :checkOut AND check_out >= :checkIn`. A guest checking out on 31 December blocks a guest checking in on 31 December, even though one leaves at 11:00 and the other arrives at 15:00. On the busiest night of the year the engine turns away guests for rooms that are free.

**Abandoned checkouts hold rooms for hours.** A reservation is created as soon as a guest reaches the payment page, and only a cleanup job at 3 a.m. removes the ones never paid. **At peak, 9 percent of the next week's inventory is held by people who closed their browser.**

**Cancellation penalties are applied in the wrong time zone.** The policy says "free cancellation until 48 hours before 15:00 on the day of arrival". The server computes it in UTC. For the group's hotel at UTC+4, the deadline lands four hours early, and guests who cancelled within the policy are charged a night. 140 refund disputes follow.

**Each failure is a modelling decision,** not a scaling problem: how dates are represented, what exactly is being sold, where the atomic boundary of a booking sits, and how long a promise lasts. This chapter builds the design that gets those decisions right.

## 89.2 Why This Problem Exists

**Hotel inventory is measured in nights, not units.** A booking for three nights consumes one unit of inventory on each of three dates. Availability is the minimum across those nights, and a booking is only valid if every night can be reserved together, atomically.

**Date ranges have edges, and the edges are ambiguous.** Is checkout day occupied? Is the range inclusive? In which time zone does a "day" begin? Every one of these questions, answered inconsistently in two places, produces either double bookings or phantom sell-outs.

**Several sales channels write to the same inventory.** Website, call centre, and agency feeds are independent concurrent writers, and the agencies see availability through a sync that lags. Check-then-insert across those writers oversells.

**A booking is a multi-step process with money in the middle.** Between choosing a room and paying, the room must be held, or it can be sold to someone else; but a hold that never expires is inventory lost to abandoned sessions.

**And hotels do not sell specific rooms.** Guests book a room type at a rate; the specific room is assigned near arrival, when housekeeping status, preferences, and early departures are known. A model that books room 412 for a guest six months in advance fights the way the business actually works.

## 89.3 Real World Analogy

The paper reservations ledger behind an old hotel's front desk.

It is a grid: one row per room type, one column per night, and in each cell the number of rooms still available. **A booking for the 30th to the 2nd crosses out one unit in the cells for the 30th and the 31st, and not the 2nd,** because the guest leaves on the morning of the 2nd and that room is sold again that afternoon. The checkout date is where the stay ends, not a night of it.

**The clerk does not assign room numbers in the ledger.** Room numbers are decided on the morning of arrival, on a separate board, once the clerk knows which rooms are clean and who is staying on.

**A caller who is "just checking with their partner" gets a pencilled hold,** valid until 18:00. At 18:00 the clerk rubs it out. Pencil, not ink, and a deadline, not an open promise.

**Two clerks share one ledger.** If both look at the last cell for the 31st, both see "1", and both take a booking, the hotel has sold one room twice. The rule in a well-run hotel is that **only the person holding the ledger may write in it**, and the other clerk waits. That is the row lock in Section 89.5.5.

**And the clerk knows the hotel's clock.** "Free cancellation until two days before arrival" means two days before 15:00 at the hotel, not at head office.

## 89.4 Simple Explanation

**A hotel booking system sells room types for ranges of nights, reserves every night atomically, holds inventory briefly while the guest pays, and assigns specific rooms close to arrival.**

**The decisions that make it work:**

```
DATES        half-open ranges [checkIn, checkOut). Checkout day is NOT a night.
             Overlap:  a.in < b.out  AND  b.in < a.out

INVENTORY    a row per (hotel, room type, night) with total and reserved.
             A booking increments every night in ONE transaction, rows
             locked in date order. A CHECK constraint refuses oversell.

HOLDS        a reservation starts HELD with an expiry (e.g. 10 minutes).
             An expiry job releases it. Confirmation checks the hold is live.

PRICE        priced per night from a rate calendar, adjusted by rules,
             and frozen on the reservation at hold time.

POLICY       cancellation rules are objects, evaluated in the HOTEL'S zone.

ROOMS        sell room types; assign room numbers near arrival.
```

**The core entities:**

| Entity | Responsibility |
|---|---|
| `Hotel` | Identity, time zone, check-in time |
| `RoomType` | What is sold: deluxe king, twin, suite |
| `Room` | A physical room with a number and housekeeping status |
| `InventoryNight` | Total, reserved, and overbooking allowance for one type on one night |
| `StayDates` | A half-open date range with overlap and iteration built in |
| `Reservation` | One booking and its lifecycle |
| `Quote` | Night-by-night price, frozen at hold time |
| `CancellationPolicy` | Penalty for cancelling at a given instant |
| `RoomAssigner` | Chooses specific rooms for arrivals |

## 89.5 Technical Deep Dive

### 89.5.1 Clarifying the requirements

| Question | Answer assumed here | Why it changes the design |
|---|---|---|
| One hotel or a chain? | A chain; hotels in different time zones | Every date calculation needs the hotel's zone |
| What does a guest book? | A room type at a rate plan for a date range | Inventory is per type per night, not per room |
| Multiple rooms per booking? | Yes, up to a small number of the same type | Reserve `n` on every night |
| Sales channels? | Website, call centre, agency feeds | Concurrent writers; agencies see lagged availability |
| Payment? | Card authorised at booking; charged per rate plan rules | Hold must survive the payment step |
| Cancellation? | Per rate plan: free until a deadline, or non-refundable | Policy objects |
| Overbooking? | Deliberate, a small allowance per night set by revenue management | Part of the inventory row |
| Room assignment? | At or before arrival, by the front desk or automatically | Separate step and model |
| Modify dates? | Yes, as cancel-and-rebook within one transaction | Reuses the same primitives |

**Non-functional requirements:**

```
Correctness:  never sell beyond (rooms - out of order + overbook allowance)
              for any night. Back-to-back stays always allowed.
Holds:        expire within seconds of their deadline, not hours.
Search:       fast and allowed to be slightly stale.
Booking:      strongly consistent; allowed to be slower.
Idempotency:  a retried booking request never creates a second reservation.
Audit:        every state change of a reservation recorded.
```

**The split between search and booking is the most useful non-functional decision in the chapter.** Search runs thousands of times per booking and can read from a cache or replica (Chapters 33 and 47) because nothing is promised by a search result. Booking re-checks under a lock, so stale search costs at most an occasional "sorry, that just sold out", never an oversell.

### 89.5.2 Finding the entities: sell types, assign rooms

The single most important modelling decision is **what the inventory unit is.**

| Model | What a booking reserves | Consequence |
|---|---|---|
| Room-level | Room 412 for 30 Dec to 2 Jan | Inventory fragments: three single free nights in three different rooms cannot serve one three-night stay without a room change, so the hotel refuses bookings it could accommodate |
| **Room-type level** | One deluxe king on each of 30 and 31 Dec | Any combination of rooms that covers the nights works; rooms assigned later |

Room-type inventory is how hotels operate, and it removes the fragmentation problem from the booking path entirely. **The cost is that assignment becomes its own problem**, solved in Section 89.5.11, and that the system must guarantee that type-level counts are always physically assignable. They are, as long as reserved never exceeds rooms available on any night, by the interval partitioning result in that section.

Room-level booking is still right for some products: a vacation rental with one unit, a specific named suite, or a meeting room. Section 89.5.6 covers that case with a different mechanism.

### 89.5.3 The class design

```mermaid
classDiagram
    class ReservationService {
        +search(SearchRequest) List
        +hold(HoldRequest) Reservation
        +confirm(String id, PaymentAuth) Reservation
        +cancel(String id) Cancellation
        +expireHolds()
    }
    class Reservation {
        -ReservationStatus status
        -StayDates stay
        -int rooms
        -Quote quote
        -Instant holdExpiresAt
        +confirm(PaymentAuth, Instant)
        +cancel(Instant)
        +expire(Instant)
        +checkIn(String roomNumber)
    }
    class StayDates {
        +LocalDate checkIn
        +LocalDate checkOut
        +nights() int
        +overlaps(StayDates) boolean
        +eachNight() List
    }
    class InventoryNight {
        +LocalDate date
        -int total
        -int outOfOrder
        -int reserved
        -int overbookLimit
        +available() int
        +reserve(int)
        +release(int)
    }
    class PricingEngine {
        +quote(QuoteRequest) Quote
    }
    class PriceRule {
        <<interface>>
        +apply(Quote, StayContext) Quote
    }
    class CancellationPolicy {
        <<interface>>
        +penalty(Reservation, Instant, Hotel) BigDecimal
    }
    class Hotel {
        +ZoneId zone
        +LocalTime checkInTime
    }
    class RoomAssigner {
        +assign(List, List) Map
    }

    ReservationService --> InventoryRepository
    ReservationService --> ReservationRepository
    ReservationService --> PricingEngine
    ReservationService --> CancellationPolicy
    Reservation --> StayDates
    Reservation --> Quote
    InventoryRepository ..> InventoryNight
    PricingEngine --> PriceRule
    LengthOfStayDiscount ..|> PriceRule
    CityTax ..|> PriceRule
    FreeUntil ..|> CancellationPolicy
    NonRefundable ..|> CancellationPolicy
```

```
                      ReservationService  (stateless coordinator)
        |               |                 |                |              |
        v               v                 v                v              v
  InventoryRepository  ReservationRepo  PricingEngine  CancellationPolicy  Clock
  (lock nights in       (Reservation:   (rate calendar   <<sealed>>
   DATE ORDER)           HELD ->         + PriceRule     FreeUntil
        |                CONFIRMED ->    list, in order) NonRefundable
        v                ...)                |
  InventoryNight                       LengthOfStayDiscount
   total, outOfOrder,                  ExtraGuestCharge
   reserved, overbookLimit             CityTax (always last)
   CHECK reserved <= total - ooo + overbook

  Reservation --> StayDates [checkIn, checkOut)   half-open
              --> Quote (per-night lines, frozen at hold time)

  RoomAssigner: arrivals x rooms -> room numbers (interval partitioning)
```

### 89.5.4 Dates: half-open ranges in the hotel's time zone

Section 89.1's sell-out of free rooms came from one comparison operator. **Represent a stay as a half-open range, `[checkIn, checkOut)`: it includes the check-in night and excludes the checkout date.** Every calculation then becomes simple and consistent.

```java
public record StayDates(LocalDate checkIn, LocalDate checkOut) {

    public StayDates {
        Objects.requireNonNull(checkIn, "checkIn");
        Objects.requireNonNull(checkOut, "checkOut");
        if (!checkOut.isAfter(checkIn)) {
            throw new IllegalArgumentException("checkOut must be after checkIn");
        }
    }

    /** 30 Dec to 2 Jan is 3 nights: 30, 31, 1. */
    public int nights() {
        return (int) ChronoUnit.DAYS.between(checkIn, checkOut);
    }

    /** The nights actually occupied. Excludes checkOut. */
    public List<LocalDate> eachNight() {
        return checkIn.datesUntil(checkOut).toList();
    }

    /** Half-open overlap. Back-to-back stays (a.checkOut == b.checkIn) do NOT overlap. */
    public boolean overlaps(StayDates other) {
        return checkIn.isBefore(other.checkOut) && other.checkIn.isBefore(checkOut);
    }
}
```

```
  stay A: [28 Dec, 31 Dec)    nights 28, 29, 30
  stay B: [31 Dec,  2 Jan)    nights 31, 1

  half-open:  A.in < B.out (28 < 2 Jan)  AND  B.in < A.out (31 < 31)? NO
              -> no overlap. Correct: A leaves the morning B arrives.

  inclusive (Section 89.1):  A.in <= B.out AND A.out >= B.in (31 >= 31) YES
              -> "overlap". Wrong: the room is refused for B.
```

**Use `LocalDate` for stay dates, not `Instant` or `LocalDateTime`.** A stay is a set of hotel nights, a calendar concept in the hotel's local calendar. It has no time of day and no zone. Converting it to an instant introduces exactly the off-by-a-day errors that appear only for hotels far from the server's zone.

**Times that matter (cancellation deadlines, hold expiries, check-in at 15:00) are computed in the hotel's `ZoneId`.** The `Hotel` entity carries it, and every policy that turns a date into a deadline uses it. Section 89.5.9 shows the cancellation case.

### 89.5.5 Inventory: reserve every night atomically

```sql
CREATE TABLE room_type_inventory (
    hotel_id        bigint NOT NULL,
    room_type_id    bigint NOT NULL,
    stay_date       date   NOT NULL,
    total_rooms     int    NOT NULL,
    out_of_order    int    NOT NULL DEFAULT 0,
    reserved        int    NOT NULL DEFAULT 0,
    overbook_limit  int    NOT NULL DEFAULT 0,
    PRIMARY KEY (hotel_id, room_type_id, stay_date),
    CHECK (reserved >= 0),
    -- The database itself refuses to oversell, whatever the code does.
    CHECK (reserved <= total_rooms - out_of_order + overbook_limit)
);
```

**One row per room type per night.** A chain with 38 hotels, an average of six room types, and inventory loaded 400 days ahead has about 91,000 rows: trivially small, and every booking touches only as many rows as it has nights.

**The `CHECK` constraint is the last line of defence.** Even if every application check is wrong, an `UPDATE` that would push `reserved` beyond the allowed maximum fails. Section 89.1's double booking cannot be written to the database at all.

The booking transaction locks the nights it needs **in date order**, checks every one, and then increments every one.

```java
public interface InventoryRepository {
    /** SELECT ... WHERE stay_date >= :in AND stay_date < :out ORDER BY stay_date FOR UPDATE */
    List<InventoryNight> lockNights(long hotelId, long roomTypeId, StayDates stay);
    void saveAll(List<InventoryNight> nights);
}

public final class InventoryNight {
    private final LocalDate date;
    private final int total, outOfOrder, overbookLimit;
    private int reserved;

    // constructor omitted

    public int available() { return total - outOfOrder + overbookLimit - reserved; }

    public void reserve(int rooms) {
        if (rooms > available()) throw new SoldOutException(date);
        reserved += rooms;
    }

    public void release(int rooms) {
        if (rooms > reserved) throw new IllegalStateException("Release exceeds reserved on " + date);
        reserved -= rooms;
    }

    public LocalDate date() { return date; }
}
```

```java
@Service
public class ReservationService {

    private static final Duration HOLD_TTL = Duration.ofMinutes(10);

    private final InventoryRepository inventory;
    private final ReservationRepository reservations;
    private final PricingEngine pricing;
    private final HotelRepository hotels;
    private final ReservationIdGenerator ids;
    private final ApplicationEventPublisher events;
    private final Clock clock;

    // constructor omitted

    @Transactional
    public Reservation hold(HoldRequest req) {
        // Idempotency (Chapter 20): a retried request returns the original.
        // A unique constraint on idempotency_key backs this up under races.
        Optional<Reservation> prior = reservations.findByIdempotencyKey(req.idempotencyKey());
        if (prior.isPresent()) return prior.get();

        StayDates stay = req.stay();
        List<InventoryNight> nights = inventory.lockNights(req.hotelId(), req.roomTypeId(), stay);

        // Every night must exist (inventory is loaded) and every night must have room.
        if (nights.size() != stay.nights()) {
            throw new NotOnSaleException(req.hotelId(), req.roomTypeId(), stay);
        }
        for (InventoryNight night : nights) {
            if (night.available() < req.rooms()) throw new SoldOutException(night.date());
        }
        nights.forEach(n -> n.reserve(req.rooms()));
        inventory.saveAll(nights);

        Quote quote = pricing.quote(QuoteRequest.from(req));
        Reservation reservation = Reservation.hold(
            ids.next(), req, quote, clock.instant().plus(HOLD_TTL));
        reservations.save(reservation);

        events.publishEvent(new InventoryChanged(req.hotelId(), req.roomTypeId(), stay));
        return reservation;
    }
}
```

**Why lock in date order.** Two bookings for overlapping ranges, 30 to 31 December and 31 December to 1 January, both need the row for the 31st. If one locked rows in ascending order and the other in some other order, each could hold a row the other needs and wait forever: a deadlock, which PostgreSQL detects and resolves by aborting one transaction. **Locking every multi-row set in the same global order makes that cycle impossible.** `ORDER BY stay_date FOR UPDATE` gives every booking the same order.

**Why not a single `UPDATE ... SET reserved = reserved + 1 WHERE stay_date BETWEEN ...`?** It is shorter, and with the `CHECK` constraint it is even safe against oversell, because any night that would exceed the limit fails the whole statement. But it gives a worse error (a constraint violation rather than "sold out on 31 December"), and the order in which a multi-row `UPDATE` locks rows is not something to rely on for deadlock avoidance. The explicit lock-check-write version is clearer and is what to present in an interview, with the `CHECK` constraint mentioned as the backstop.

**This is the same check-then-act problem as Chapter 87's parking spot and Chapter 88's joint account,** generalised to a set of rows: the check across all nights and the write across all nights must be one atomic step.

### 89.5.6 When the unit really is a room: exclusion constraints

For products sold as a specific unit, such as a named suite, a single-unit rental, or a meeting room, room-level booking is correct, and PostgreSQL can enforce "no two bookings of the same room overlap" in the schema.

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

CREATE TABLE room_booking (
    id             bigserial PRIMARY KEY,
    room_id        bigint    NOT NULL,
    stay           daterange NOT NULL,      -- '[2026-12-30,2027-01-02)'
    reservation_id text      NOT NULL,
    status         text      NOT NULL,      -- ACTIVE | CANCELLED
    -- No two ACTIVE bookings for the same room may overlap.
    EXCLUDE USING gist (room_id WITH =, stay WITH &&) WHERE (status = 'ACTIVE')
);
```

**`daterange` is half-open by default**, so `[30 Dec, 2 Jan)` and `[2 Jan, 5 Jan)` do not overlap and back-to-back bookings insert cleanly. A concurrent insert that would overlap fails with an exclusion violation, which the service maps to "no longer available". No application lock, no check-then-insert, and no way to get the comparison operator wrong, because the database owns it.

Chapter 116 uses this shape for Airbnb, where each listing is a unit; this chapter uses counts because hotels sell types.

### 89.5.7 Holds and the reservation lifecycle

```mermaid
stateDiagram-v2
    [*] --> HELD: inventory reserved, expiry set
    HELD --> CONFIRMED: payment authorised before expiry
    HELD --> EXPIRED: expiry job, inventory released
    HELD --> CANCELLED: guest abandons explicitly
    CONFIRMED --> CANCELLED: cancellation policy applied, inventory released
    CONFIRMED --> CHECKED_IN: room assigned at arrival
    CONFIRMED --> NO_SHOW: not arrived by cut-off
    CHECKED_IN --> CHECKED_OUT
    EXPIRED --> [*]
    CANCELLED --> [*]
    NO_SHOW --> [*]
    CHECKED_OUT --> [*]
```

```
 HELD --pay before expiry--> CONFIRMED --arrive--> CHECKED_IN --leave--> CHECKED_OUT
  |                             |
  +--expiry job--> EXPIRED      +--cancel--> CANCELLED (penalty per policy)
  |  (inventory released)       +--no arrival--> NO_SHOW
  +--abandon--> CANCELLED
```

```java
public final class Reservation {

    private final String id;
    private final long hotelId, roomTypeId;
    private final StayDates stay;
    private final int rooms;
    private final Quote quote;
    private final String idempotencyKey;
    private ReservationStatus status;
    private Instant holdExpiresAt;
    private String paymentAuthId;
    private String assignedRoom;

    public void confirm(PaymentAuth auth, Instant now) {
        require(status == ReservationStatus.HELD, "confirm");
        if (now.isAfter(holdExpiresAt)) throw new HoldExpiredException(id);
        paymentAuthId = auth.id();
        status = ReservationStatus.CONFIRMED;
    }

    public void expire(Instant now) {
        require(status == ReservationStatus.HELD && now.isAfter(holdExpiresAt), "expire");
        status = ReservationStatus.EXPIRED;
    }

    public void cancel() {
        require(status == ReservationStatus.HELD || status == ReservationStatus.CONFIRMED, "cancel");
        status = ReservationStatus.CANCELLED;
    }

    public void checkIn(String roomNumber) {
        require(status == ReservationStatus.CONFIRMED, "check in");
        assignedRoom = roomNumber;
        status = ReservationStatus.CHECKED_IN;
    }

    /** True if this reservation still consumes inventory. */
    public boolean holdsInventory() {
        return status == ReservationStatus.HELD || status == ReservationStatus.CONFIRMED
            || status == ReservationStatus.CHECKED_IN;
    }

    private void require(boolean ok, String action) {
        if (!ok) throw new IllegalReservationTransitionException(id, status, action);
    }

    // static factory hold(...), accessors omitted
}
```

**Expiring holds promptly** replaces Section 89.1's 3 a.m. cleanup. A job runs every few seconds, takes a batch of expired holds with `SKIP LOCKED` so several instances can share the work without collision, and releases their inventory.

```java
@Component
public class HoldExpiryJob {

    private final ReservationRepository reservations;
    private final InventoryRepository inventory;
    private final Clock clock;

    // constructor omitted

    @Scheduled(fixedDelay = 5_000)
    @Transactional
    public void expireHolds() {
        Instant now = clock.instant();
        // SELECT ... WHERE status = 'HELD' AND hold_expires_at < :now
        // ORDER BY hold_expires_at LIMIT 200 FOR UPDATE SKIP LOCKED
        for (Reservation r : reservations.lockExpiredHolds(now, 200)) {
            r.expire(now);
            List<InventoryNight> nights = inventory.lockNights(r.hotelId(), r.roomTypeId(), r.stay());
            nights.forEach(n -> n.release(r.rooms()));
            inventory.saveAll(nights);
            reservations.save(r);
        }
    }
}
```

**The race between confirm and expiry is settled by the reservation row lock and the state machine.** `confirm` locks the reservation row; the expiry job locks it too. Whichever gets it first wins: if confirmation wins, the status is `CONFIRMED` and the job's query no longer selects it; if the job wins, `confirm` finds `EXPIRED` and throws `HoldExpiredException`. The payment authorisation obtained just before must then be voided, which is why payment is authorised (not captured) at this step: an authorisation can be released without moving money. Chapter 121 covers that distinction.

**A grace margin helps the customer.** Showing the guest a ten-minute countdown while the server allows eleven means a guest who pays at 9:58 on their screen is never refused because of clock skew or a slow payment provider.

**Lock order across the whole service:** hold locks inventory then inserts a reservation; expiry and cancellation lock the reservation then inventory. These never deadlock with each other because `hold` never locks an existing reservation row. If a future feature needed both orders, the fix is to pick one global order and use it everywhere.

### 89.5.8 Pricing per night, frozen at hold time

Hotel prices vary by night. A three-night stay over a Friday and Saturday has three different nightly rates, then rules on top: a long-stay discount, extra guest charges, taxes.

```java
public record NightPrice(LocalDate night, BigDecimal amount) { }

public record QuoteLine(String code, String description, BigDecimal amount) { }

public record Quote(String currency, List<NightPrice> nights, List<QuoteLine> adjustments) {
    public BigDecimal roomTotal() {
        return nights.stream().map(NightPrice::amount).reduce(BigDecimal.ZERO, BigDecimal::add);
    }
    public BigDecimal total() {
        return adjustments.stream().map(QuoteLine::amount).reduce(roomTotal(), BigDecimal::add);
    }
    public Quote plus(QuoteLine line) {
        List<QuoteLine> next = new ArrayList<>(adjustments);
        next.add(line);
        return new Quote(currency, nights, List.copyOf(next));
    }
    /** Price of the first n nights, used by cancellation penalties. */
    public BigDecimal firstNights(int n) {
        return nights.stream().limit(n).map(NightPrice::amount).reduce(BigDecimal.ZERO, BigDecimal::add);
    }
}

public interface PriceRule {
    Quote apply(Quote quote, StayContext ctx);
}

public final class LengthOfStayDiscount implements PriceRule {
    private final int minNights;
    private final BigDecimal percent;          // e.g. 10

    public LengthOfStayDiscount(int minNights, BigDecimal percent) {
        this.minNights = minNights; this.percent = percent;
    }

    @Override
    public Quote apply(Quote q, StayContext ctx) {
        if (ctx.stay().nights() < minNights) return q;
        BigDecimal discount = q.roomTotal().multiply(percent)
            .divide(BigDecimal.valueOf(100), 2, RoundingMode.HALF_UP).negate();
        return q.plus(new QuoteLine("LOS", minNights + "+ nights discount", discount));
    }
}

public final class CityTax implements PriceRule {
    private final BigDecimal perPersonPerNight;

    public CityTax(BigDecimal perPersonPerNight) { this.perPersonPerNight = perPersonPerNight; }

    @Override
    public Quote apply(Quote q, StayContext ctx) {
        BigDecimal tax = perPersonPerNight
            .multiply(BigDecimal.valueOf(ctx.guests()))
            .multiply(BigDecimal.valueOf(ctx.stay().nights()));
        return q.plus(new QuoteLine("CITY_TAX", "City tax", tax));
    }
}

@Component
public class PricingEngine {

    private final RateCalendar rates;          // (hotel, roomType, ratePlan, date) -> amount
    private final List<PriceRule> rules;       // ordered; taxes LAST

    public PricingEngine(RateCalendar rates, List<PriceRule> rules) {
        this.rates = rates; this.rules = List.copyOf(rules);
    }

    public Quote quote(QuoteRequest req) {
        List<NightPrice> nights = req.stay().eachNight().stream()
            .map(d -> new NightPrice(d, rates.rateFor(req.hotelId(), req.roomTypeId(), req.ratePlanId(), d)
                                            .multiply(BigDecimal.valueOf(req.rooms()))))
            .toList();
        Quote quote = new Quote(req.currency(), nights, List.of());
        StayContext ctx = StayContext.from(req);
        for (PriceRule rule : rules) quote = rule.apply(quote, ctx);
        return quote;
    }
}
```

**Each rule adds a line rather than silently changing a total,** so the guest's confirmation, the front desk folio, and the accounting export all show the same breakdown, and a disputed price can be explained line by line. **Rule order is configuration,** as in Chapter 87: taxes come after discounts because tax is computed on what the guest pays.

**The quote is frozen on the reservation.** When revenue management raises the 31 December rate an hour after a booking, the booked guest's price does not change. The reservation stores its `Quote`; nothing re-prices it unless the guest changes the booking. This sounds obvious and is a common bug: computing the price at checkout from the current rate calendar.

### 89.5.9 Cancellation policies, in the hotel's time zone

```java
public sealed interface CancellationPolicy
        permits CancellationPolicy.FreeUntil, CancellationPolicy.NonRefundable {

    BigDecimal penalty(Reservation r, Instant cancelledAt, Hotel hotel);

    /** Free until `before` ahead of check-in time at the hotel; then `penaltyNights` charged. */
    record FreeUntil(Duration before, int penaltyNights) implements CancellationPolicy {
        @Override
        public BigDecimal penalty(Reservation r, Instant cancelledAt, Hotel hotel) {
            Instant deadline = r.stay().checkIn()
                .atTime(hotel.checkInTime())          // 15:00 local
                .atZone(hotel.zone())                 // the HOTEL'S zone, not the server's
                .minus(before)
                .toInstant();
            return cancelledAt.isAfter(deadline)
                ? r.quote().firstNights(penaltyNights)
                : BigDecimal.ZERO;
        }
    }

    record NonRefundable() implements CancellationPolicy {
        @Override
        public BigDecimal penalty(Reservation r, Instant cancelledAt, Hotel hotel) {
            return r.quote().total();
        }
    }
}
```

**The fix for Section 89.1's disputes is one line: `.atZone(hotel.zone())`.** Building the deadline as a local date and time at the hotel, then converting to an instant, makes it correct for every hotel in the chain and across daylight saving changes. Comparing against `cancelledAt` as an `Instant` means the guest's own zone does not matter.

**A sealed interface** (Java 17) lets the compiler know every policy type, so a `switch` over policies in reporting code is checked for exhaustiveness. Adding a policy, such as "free until 7 days, then 50 percent", is a new record and the compiler points to every place that must consider it. Chapter 83 calls this the Strategy pattern; the sealed form is the modern Java way to write a closed family of strategies.

**Cancellation releases inventory in the same transaction** that changes the status, locking the reservation and then the nights. The penalty is recorded on the reservation and captured from the payment authorisation; the remainder is released.

### 89.5.10 Overbooking on purpose

Hotels deliberately sell more rooms than they have on nights when history says some guests will not arrive. This is not the defect from Section 89.1; it is a revenue decision, made per night, with a known and bounded risk.

```
total_rooms    = 120
out_of_order   = 2
overbook_limit = 4     (set by revenue management from no-show history)

sellable       = 120 - 2 + 4 = 122
```

**The difference between deliberate overbooking and Section 89.1's double bookings is that one is bounded and chosen and the other is unbounded and accidental.** The `overbook_limit` column puts the decision in data, where revenue management controls it per night, and the `CHECK` constraint enforces it like any other limit. When more guests arrive than rooms exist, the hotel runs a defined "walk" process: a pre-arranged room at a nearby hotel, transport, and compensation, triggered by the room assigner reporting that arrivals exceed rooms.

The airline industry runs the same practice on seats. In both, the model only works if the overbooking limit is the only way inventory can exceed capacity.

### 89.5.11 Assigning rooms: interval partitioning

Near arrival, each confirmed reservation needs a specific room. Assignment over a planning window is a classic algorithm: **interval partitioning**. Sort stays by check-in; keep a min-heap of rooms ordered by the date each becomes free; give each stay the room that frees earliest, if it is free by the stay's check-in.

```java
public final class RoomAssigner {

    private record RoomFree(String room, LocalDate freeFrom) { }

    /**
     * Assigns rooms of ONE type to stays over a window. Rooms already occupied
     * by in-house guests start with freeFrom = their departure date.
     */
    public Map<String, String> assign(List<Reservation> stays, Map<String, LocalDate> roomsFreeFrom) {
        PriorityQueue<RoomFree> heap = new PriorityQueue<>(Comparator.comparing(RoomFree::freeFrom));
        roomsFreeFrom.forEach((room, from) -> heap.add(new RoomFree(room, from)));

        List<Reservation> byArrival = stays.stream()
            .sorted(Comparator.comparing((Reservation r) -> r.stay().checkIn())
                              .thenComparing(r -> r.stay().checkOut()))
            .toList();

        Map<String, String> assignment = new LinkedHashMap<>();
        for (Reservation r : byArrival) {
            RoomFree earliest = heap.peek();
            if (earliest == null || earliest.freeFrom().isAfter(r.stay().checkIn())) {
                // More stays than rooms on some night: the overbooking materialised.
                throw new WalkRequiredException(r.id(), r.stay().checkIn());
            }
            heap.poll();
            assignment.put(r.id(), earliest.room());
            // Half-open: the room is free again ON the checkout date.
            heap.add(new RoomFree(earliest.room(), r.stay().checkOut()));
        }
        return assignment;
    }
}
```

**Why this matters to the inventory design.** The greedy algorithm uses the minimum number of rooms possible, which equals the maximum number of stays on any single night (a result proved in standard algorithms texts such as Kleinberg and Tardos). So if the per-night counts in Section 89.5.5 never exceed the rooms available, a complete assignment always exists. **That is the formal justification for selling room types: the per-night count is sufficient.**

Real assignment adds preferences (high floor, accessible room, connecting rooms, a returning guest's favourite) and constraints (in-house guests do not move, rooms out of order). Those turn it into a scoring problem on top of the same skeleton. The heap-based core still guarantees feasibility; preferences choose among feasible rooms.

### 89.5.12 Search, channels, and staleness

**Availability for a date range is the minimum over its nights:**

```sql
SELECT room_type_id,
       MIN(total_rooms - out_of_order + overbook_limit - reserved) AS bookable
FROM   room_type_inventory
WHERE  hotel_id = :hotelId
AND    stay_date >= :checkIn AND stay_date < :checkOut
GROUP  BY room_type_id
HAVING COUNT(*) = :nights                -- inventory loaded for every night
AND    MIN(total_rooms - out_of_order + overbook_limit - reserved) >= :rooms;
```

**Search may read stale data; booking may not.** This query can run against a read replica or a short-lived cache, because the hold in Section 89.5.5 re-checks every night under lock. The worst outcome of staleness is a guest who sees a room, clicks, and is told it just sold, which is acceptable. The worst outcome of locking during search is a site that cannot serve its traffic.

**Agency channels are stale search with someone else's booking button.** A channel manager pushes availability to each agency, and between pushes an agency can sell a room the hotel has already sold. Three mitigations, usually combined:

```
push on every change    InventoryChanged events written to an outbox
                        (Chapter 52) in the same transaction, then sent
                        to the channel manager, so lag is seconds, not minutes
close out near zero     stop selling on agencies when 1 or 2 rooms remain
book through the hold   agency bookings arrive as hold+confirm calls on
                        this engine, so the CHECK constraint still applies;
                        a rejection becomes an agency-side error, not a walk
```

**The third is the one that guarantees correctness.** Every channel, however stale its view, must write through the same locked path. Section 89.1's double bookings came from exactly the case where two writers each trusted their own read.

## 89.6 Architecture Diagram

```mermaid
graph TB
    W[Website] --> API[ReservationService]
    CC[Call centre] --> API
    CM[Channel manager<br/>agency bookings] --> API

    W -->|search| S[Search<br/>replica or cache<br/>STALE is fine]
    S --> RR[(Read replica)]

    API -->|hold: lock nights in DATE ORDER| DB[(PostgreSQL primary<br/>room_type_inventory with CHECK<br/>reservation, idempotency key)]
    API --> PE[PricingEngine<br/>rate calendar + ordered rules<br/>quote frozen on reservation]
    API --> PAY[Payment provider<br/>authorise, capture later]
    API --> OB[(Outbox)]
    OB --> CM2[Channel manager push<br/>availability to agencies]

    J[HoldExpiryJob<br/>every 5 s, SKIP LOCKED] --> DB
    RA[RoomAssigner<br/>interval partitioning near arrival] --> DB
```

```
  website      call centre      channel manager (agency bookings)
     |  \            |              |
     |   search      |              |
     |    v          v              v
     |  replica   +--------------------------------------+
     |  (stale    | ReservationService (stateless)       |
     |   is OK)   |  hold:    lock nights ORDER BY date  |
     |            |           check all, reserve all     |
     |            |  confirm: lock reservation, check    |
     |            |           hold live, CONFIRMED       |
     |            |  cancel:  policy in HOTEL zone,      |
     |            |           release nights             |
     |            +--------------------------------------+
     |               |            |             |
     |               v            v             v
     |        PostgreSQL     PricingEngine   payment provider
     |        inventory rows   (per night,   (authorise now,
     |        CHECK reserved    rules, frozen  capture per policy)
     |          <= rooms - ooo   quote)
     |             + overbook
     |        reservations (unique idempotency key)
     |        outbox --> channel manager --> agencies (push availability)
     |
  HoldExpiryJob (every 5 s, SKIP LOCKED): HELD past expiry -> EXPIRED, release
  RoomAssigner (near arrival): heap by free-from date -> room numbers
```

## 89.7 Request Flow

```mermaid
sequenceDiagram
    participant G as Guest (website)
    participant S as ReservationService
    participant DB as PostgreSQL
    participant P as Payment
    participant A as Agency (via channel manager)
    participant J as Expiry job

    G->>S: search Dubai, deluxe king, 30 Dec to 2 Jan
    S->>DB: MIN(bookable) over 30, 31, 1 (replica)
    DB-->>S: 1 left
    G->>S: hold (idempotency key K1)
    S->>DB: lock nights 30, 31, 1 ORDER BY date FOR UPDATE
    A->>S: hold 31 Dec to 1 Jan (same type)
    S->>DB: lock nights 31, 1 ... waits for G's transaction
    S->>DB: G: check all, reserved + 1, insert HELD (expires +10 min)
    DB-->>S: commit
    S-->>G: HELD, quote frozen, pay within 10 min
    DB-->>S: A's lock acquired, 31 Dec now 0 available
    S-->>A: SOLD OUT 31 Dec (no walk, no double booking)

    G->>P: authorise card
    P-->>G: auth id
    G->>S: confirm(reservation, auth)
    S->>DB: lock reservation, status HELD and not expired
    S->>DB: CONFIRMED
    S-->>G: confirmed

    Note over J,DB: another guest abandons at the payment page
    J->>DB: HELD and expired, FOR UPDATE SKIP LOCKED
    J->>DB: EXPIRED, release nights (date order)
```

1. **Search reads a replica,** and its answer is a hint, not a promise.
2. **The hold locks every night in date order,** so overlapping bookings queue on the shared night rather than deadlocking.
3. **The second writer sees the first writer's result,** so the agency is told "sold out" instead of the hotel discovering a double booking on arrival.
4. **The quote is frozen at hold time,** and the payment is an authorisation that can be voided.
5. **Confirmation re-checks the hold under the reservation's lock,** so it races safely with the expiry job.
6. **Abandoned holds are released within seconds,** not at 3 a.m.

## 89.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| `StayDates` | Half-open date range | Inclusive overlap refuses back-to-back stays | `a.in < b.out && b.in < a.out`, in one place |
| Inventory rows | Per type per night counts | Check-then-insert oversells | Lock all nights, check all, write all, one transaction |
| Lock order | Multi-row locking | Deadlocks between overlapping stays | `ORDER BY stay_date FOR UPDATE` everywhere |
| `CHECK` constraint | Database-level limit | Application bug oversells | Constraint refuses the write |
| Holds | Inventory during payment | Abandoned sessions hold rooms for hours | TTL plus a frequent expiry job |
| Confirm vs expire | Concurrent transitions | Confirmed after expiry, or expired after confirm | Reservation row lock plus state guard |
| `Quote` | Frozen per-night price | Re-priced at checkout from new rates | Stored on the reservation |
| `PriceRule` list | Discounts, charges, taxes | Wrong order (tax before discount) | Ordered configuration, line items |
| `CancellationPolicy` | Penalties | Server time zone used | Deadline built in the hotel's `ZoneId` |
| Overbook limit | Deliberate oversell | Unbounded accidental oversell | Data per night; enforced by the same constraint |
| `RoomAssigner` | Room numbers near arrival | Fragmentation; no feasible assignment | Interval partitioning on a heap |
| Search path | Availability queries | Locking on reads kills throughput | Replica or cache; booking re-checks |
| Outbox and channel push | Agency availability | Lagging agencies oversell | Push on change; agencies book through the hold path |
| Idempotency key | Retry safety | A retried booking creates two reservations | Unique key, return the original |

## 89.9 Production Example

**PostgreSQL's range types and exclusion constraints** were designed for exactly the room-level case. The PostgreSQL documentation's own example of an exclusion constraint prevents overlapping reservations of the same room using a range column and the `&&` overlap operator, which is Section 89.5.6. Range types default to the half-open `[)` form for discrete types like dates, which encodes this chapter's date rule in the type itself.

**Hotel distribution through channel managers** is the industry's standard architecture: a hotel's property management or central reservation system holds the inventory, and a channel manager pushes availability and rates to online travel agencies. Overbooking caused by sync lag between those systems is a well-known operational problem, and the industry's mitigations are the ones in Section 89.5.12: faster, event-driven pushes, closing channels as inventory runs low, and making agency bookings write through the inventory owner.

**Deliberate overbooking** is standard revenue management in both hotels and airlines, based on forecasts of no-shows and late cancellations. Published revenue management literature, such as Talluri and van Ryzin's *The Theory and Practice of Revenue Management*, treats overbooking limits as an optimisation of expected revenue against the cost of walking a guest. The engineering requirement that follows is the one in Section 89.5.10: the limit must be explicit data, and it must be the only path to selling beyond capacity.

**Airbnb's engineering writing on availability and calendar systems** (Chapter 116) shows the room-level variant at scale, where each listing is its own unit and the calendar per listing is the inventory.

## 89.10 Advantages

- **No double bookings,** because all nights are reserved in one locked transaction and a constraint backs it up.
- **No phantom sell-outs,** because half-open dates make back-to-back stays non-overlapping by construction.
- **Abandoned checkouts release rooms in seconds,** recovering inventory at peak.
- **Prices are stable and explainable,** frozen per night with visible adjustment lines.
- **Policies are correct in every time zone.**
- **Overbooking is a controlled decision,** not an accident.
- **Room types maximise sellable inventory,** with assignment provably feasible when counts are respected.
- **Search scales independently of booking,** because it may be stale.

## 89.11 Limitations

- **A hot night serialises bookings,** because every booking for 31 December locks the same row. At hotel scale that is fine; at event-ticket scale it is not (Chapter 124).
- **Holds still lock inventory away from other buyers** for up to the TTL.
- **Type-level inventory cannot promise a specific room** without a separate mechanism.
- **Agencies remain eventually consistent,** so some bookings will be refused after the guest thought they had a room.
- **Pre-loaded inventory rows must exist** for every bookable night, which needs a loader and monitoring.
- **Real room assignment preferences** are a scoring problem beyond the greedy core.

## 89.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Room-type inventory | No fragmentation; matches operations | Assignment is a separate step | Bookings refused that could be accommodated |
| Room-level with exclusion constraint | Specific unit guaranteed; schema-enforced | Fragmentation across units | Right only for single-unit products |
| Lock nights, check, write | Clear errors; deterministic lock order | More code than one `UPDATE` | Relying on constraint errors and implicit lock order |
| `CHECK` constraint | Oversell impossible even with buggy code | Constraint errors to map | One bug away from Section 89.1 |
| Short hold TTL | Inventory recovered quickly | Slow payers may lose the room | Phantom-held inventory |
| Frozen quote | Stable price for the guest | Revenue upside lost on later rate rises | Price changes between hold and pay |
| Hotel-zone deadlines | Correct penalties everywhere | Every policy needs the hotel | Disputes for distant hotels |
| Explicit overbook limit | Revenue from expected no-shows | Occasional walks | Either empty rooms or uncontrolled oversell |
| Stale search | Search scales cheaply | Occasional "just sold out" | Locks or primary reads on every search |

The central trade: **search is optimistic and booking is pessimistic.** Everything a guest browses can be slightly out of date, and the one step that makes a promise takes locks and checks everything again.

## 89.13 Common Mistakes

- **Inclusive date ranges,** treating the checkout date as an occupied night.
- **Checking availability and inserting the reservation in separate transactions.**
- **Locking nights in inconsistent orders,** producing deadlocks under load.
- **Booking specific rooms months ahead** when the business sells room types.
- **Holds without expiry,** or expiry handled by a nightly batch.
- **Confirming without re-checking the hold** under a lock.
- **Re-pricing at payment** from the current rate calendar.
- **Computing deadlines in the server's time zone.**
- **`LocalDateTime` or `Instant` for stay dates** instead of `LocalDate`.
- **Overbooking by accident** rather than by an explicit per-night limit.
- **Trusting agency availability** instead of making agency bookings write through the same locked path.
- **Locking during search.**
- **No idempotency key on booking requests.**
- **Capturing payment at booking for refundable rates,** making cancellations into refunds instead of voided authorisations.

## 89.14 Interview Questions

1. How do you represent a stay, and how do you test two stays for overlap?
2. Do you sell rooms or room types? Defend the choice.
3. Two channels book the last room for overlapping dates at the same instant. Walk through what your design does.
4. Why lock the nights in date order?
5. How do holds work, and what happens when payment completes just as the hold expires?
6. How is a three-night stay priced, and what happens if rates change after the guest books?
7. A guest at a hotel in another time zone cancels near the deadline. How do you compute the penalty?
8. How would you support deliberate overbooking without allowing accidental overbooking?
9. How do you assign rooms near arrival, and how do you know an assignment exists?
10. Search is slow under load. What can be relaxed, and what cannot?
11. How do agency bookings stay consistent with your inventory?
12. When would you use a PostgreSQL exclusion constraint instead of counts?

## 89.15 Production Best Practices

- **Half-open date ranges everywhere,** with one `overlaps` implementation.
- **`LocalDate` for nights; the hotel's `ZoneId` for any deadline.**
- **Sell room types; assign rooms near arrival.**
- **One inventory row per type per night,** with a `CHECK` constraint on the maximum.
- **Lock all nights in date order, check all, write all,** in one transaction.
- **Holds with short TTLs** and a frequent `SKIP LOCKED` expiry job.
- **Re-check the hold under the reservation lock** at confirmation.
- **Authorise payment at booking, capture per policy.**
- **Freeze the quote** with per-night lines and adjustment lines.
- **Express cancellation policies as a sealed family** of strategies.
- **Put overbooking limits in data,** per night, under revenue management's control.
- **Serve search from replicas or caches;** never lock for search.
- **Push availability changes through an outbox** and make every channel book through the same path.
- **Idempotency keys on every booking request.**
- **Monitor inventory loading** so no bookable night is missing rows.

## 89.16 Summary

A hotel booking system sells room types for ranges of nights, reserves every night atomically, holds inventory briefly while the guest pays, and assigns specific rooms close to arrival. Section 89.1's hotel group made four modelling mistakes and each had a price: check-then-insert across concurrent channels produced 214 double bookings and 31 walked guests; an inclusive date comparison refused 1,100 free room-nights on the busiest night of the year; holds without a prompt expiry locked away 9 percent of the next week's inventory; and deadlines computed in the server's time zone charged guests who had cancelled within policy.

**Dates are the foundation.** A stay is a half-open range of hotel nights, `[checkIn, checkOut)`, so the checkout date is not occupied and back-to-back stays do not overlap. One `overlaps` method, `a.in < b.out && b.in < a.out`, used everywhere, removes the phantom sell-outs. Stay dates are `LocalDate`, a calendar concept with no zone, and every deadline built from them is constructed in the hotel's own time zone, which removes the penalty disputes.

**Inventory is one row per room type per night, and a booking is one transaction that locks all its nights in date order, checks every one, and increments every one.** The lock turns concurrent channels into a queue on the shared nights; the date order prevents deadlocks between overlapping stays; and a `CHECK` constraint on the row makes oversell impossible even if application code is wrong. Deliberate overbooking is a per-night allowance in the same row, enforced by the same constraint, so the only way to sell beyond capacity is the way revenue management chose. Selling types rather than rooms avoids fragmentation, and interval partitioning shows that whenever the per-night counts are respected, a complete room assignment exists.

**Holds make the multi-step booking safe.** A reservation starts as a hold with a short expiry, a job releases expired holds every few seconds using `SKIP LOCKED`, and confirmation re-checks the hold under the reservation's row lock, so payment and expiry race safely. Payment is authorised rather than captured, so a lost race voids an authorisation rather than issuing a refund. Prices are computed per night from a rate calendar, adjusted by an ordered list of rules that each add a visible line, and frozen on the reservation.

Finally, **search is optimistic and booking is pessimistic.** Availability queries read replicas or caches and may be stale, because the hold re-checks everything under lock; agencies see lagged availability pushed through an outbox, and their bookings write through the same locked path. A stale view can cost a guest an occasional "just sold out". It can never again cost the hotel a double booking.

## 89.17 Quick Revision Notes

- **Stay = `[checkIn, checkOut)`.** Checkout date is not a night. Overlap: `a.in < b.out && b.in < a.out`.
- **`LocalDate` for nights;** deadlines built in the **hotel's `ZoneId`**.
- **Sell room TYPES, assign ROOMS near arrival.**
- **Inventory row per (hotel, type, night):** total, out of order, reserved, overbook limit.
- **`CHECK (reserved <= total - out_of_order + overbook_limit)`** as the backstop.
- **Booking = one transaction:** lock nights `ORDER BY date FOR UPDATE`, check all, reserve all.
- **Date order prevents deadlocks** between overlapping stays.
- **Holds:** HELD with a short TTL; expiry job every few seconds with `SKIP LOCKED`.
- **Confirm re-checks the hold under the reservation's row lock.**
- **Authorise at booking, capture per policy.**
- **Quote:** per-night prices + ordered rule lines; **frozen** on the reservation. Taxes last.
- **Cancellation policies:** sealed Strategy family.
- **Overbooking:** explicit per-night limit, the only path past capacity.
- **Room assignment:** interval partitioning with a min-heap of rooms by free-from date.
- **Search stale, booking strict.** Agencies push via outbox, book via the same locked path.
- **Exclusion constraint** (`daterange`, `&&`) when the unit really is one room.

## 89.18 Mini Quiz

1. Why does `check_in <= :out AND check_out >= :in` refuse valid bookings?
2. Why is reserving a multi-night stay a single transaction, and why lock nights in date order?
3. Why sell room types instead of specific rooms?
4. Payment completes just as the hold expires. What happens?
5. Why freeze the quote on the reservation?
6. What is the difference between deliberate overbooking and Section 89.1's double bookings, in the data model?
7. Why can search read stale data while booking cannot?

**Answers**

1. Because it treats both ends of each range as included, so a stay ending on a date and another beginning on the same date are judged to overlap. A guest checking out on 31 December leaves in the morning and the room is ready for a guest arriving that afternoon, so in reality the stays share no night. The inclusive comparison blocks the second booking and the hotel refuses a room it could sell. Treating stays as half-open ranges, where the checkout date is excluded, gives the correct test `a.checkIn < b.checkOut && b.checkIn < a.checkOut`, under which back-to-back stays do not overlap. Putting that test in one method on `StayDates` and using it everywhere stops the two halves of a codebase from disagreeing.

2. Because the booking is only valid if every night is available, and the check and the reservation must be atomic across all of them. If nights were reserved one at a time in separate transactions, a booking could take the 30th, then find the 31st sold out, leaving a half-reserved stay to clean up, and two bookings could each check a night before either reserved it, which is Section 89.1's double booking. Inside one transaction the nights are locked, checked together, and incremented together. Date order matters because two overlapping bookings share some nights: if they locked shared rows in different orders, each could hold a row the other needs and both would wait, which is a deadlock. When every transaction locks in ascending date order, the second booking simply waits behind the first on the first shared night, and no cycle can form.

3. Because the guest only cares about the type, and committing to a specific room months ahead fragments inventory. With room-level booking, three free nights spread across three different rooms cannot host a three-night stay without moving the guest, so the hotel refuses bookings it could accommodate. Type-level counts treat all rooms of a type as interchangeable until near arrival, when housekeeping status, early departures, and preferences are known. Interval partitioning guarantees that if the number of reservations on every night never exceeds the rooms available, a complete assignment exists, so the counts lose nothing. Room-level booking remains right when the product genuinely is a single unit, where a PostgreSQL exclusion constraint enforces non-overlap directly.

4. Both the confirmation and the expiry job lock the reservation row, so one of them goes first and the other sees its result. If confirmation wins, it finds the reservation `HELD` and not yet expired, marks it `CONFIRMED`, and the expiry job's query no longer selects it. If the expiry job wins, it marks the reservation `EXPIRED` and releases the inventory, and confirmation then finds a non-`HELD` status and throws `HoldExpiredException`. The service then voids the payment authorisation it just obtained, which is why payment is authorised rather than captured at this point. Allowing the server a minute's grace beyond the countdown the guest sees makes the second outcome rare in practice without weakening the guarantee.

5. Because the guest agreed to a specific price, and the rate calendar keeps changing. If the price were recomputed at payment or at checkout from current rates, a revenue manager raising the 31 December rate would silently change the price of reservations already made, which is both a customer-trust problem and frequently a legal one. Freezing the per-night prices and every adjustment line on the reservation at hold time means the confirmation, the folio, and the invoice all agree. Changes happen only when the guest modifies the booking, which is a cancel and rebook that produces a new quote.

6. Deliberate overbooking is an explicit `overbook_limit` value on each inventory row, chosen by revenue management, and the `CHECK` constraint allows `reserved` up to rooms minus out-of-order plus that limit and no further. It is bounded, visible, and per night, and when it materialises the room assigner reports a walk in advance. Section 89.1's double bookings had no representation in the data at all: they came from two transactions each checking a count and inserting independently, so the oversell was unbounded and discovered only when guests arrived. The data model difference is that one is a column the constraint enforces, and the other was a race the schema could not see.

7. Because a search result promises nothing, and a booking is the only step that makes a promise. Search runs many times for every booking, so serving it from a read replica or a short cache is what lets the site scale, and the cost of staleness is that a guest occasionally clicks a room that has just sold and is told so at the hold step. The hold re-reads every night under a lock on the primary, so no stale value can ever cause an oversell. Locking or reading the primary during search would buy accuracy for a number that is out of date the moment it is displayed anyway, while making search compete for the same locks as bookings.

## 89.19 Hands-on Exercise

**Part 1: dates.** Implement `StayDates`. Write tests for back-to-back stays, containment, identical ranges, a one-night stay, and a stay crossing a year boundary. Then write the inclusive version and confirm which tests fail.

**Part 2: reproduce the double booking.** Implement check-then-insert in two transactions. Run 50 concurrent bookings for the last room and count successes. Then implement the locked transaction and confirm exactly one succeeds.

**Part 3: provoke a deadlock.** Lock nights in ascending order in one code path and descending order in another, and run overlapping bookings concurrently until PostgreSQL reports a deadlock. Fix the order and confirm the deadlocks stop.

**Part 4: the constraint.** Add the `CHECK` constraint, remove the application's availability check, and confirm the database still refuses to oversell.

**Part 5: holds.** Implement the expiry job. Create 1,000 holds with a 10-second TTL, let 900 expire, and measure how quickly inventory returns. Race 100 confirmations against the job at the expiry boundary and confirm no reservation ends up both expired and confirmed.

**Part 6: time zones.** Implement `FreeUntil` with and without `.atZone(hotel.zone())`. Test a hotel at UTC+4 and one at UTC-5 with cancellations one hour either side of the deadline, including across a daylight saving change.

**Part 7: room assignment.** Generate 200 random stays over 30 days for a type with 20 rooms, keeping per-night counts at or below 20. Run the assigner and confirm it always succeeds. Then push one night to 21 and confirm it reports a walk for that night.

**Part 8: exclusion constraint.** Build the `room_booking` table with `daterange` and the exclusion constraint. Insert back-to-back bookings, then overlapping ones concurrently, and confirm the database's behaviour matches `StayDates.overlaps`.

## 89.20 Further Reading

- The PostgreSQL documentation on range types and exclusion constraints, including its room reservation example.
- The PostgreSQL documentation on explicit locking and deadlocks, for lock ordering.
- *Algorithm Design*, Kleinberg and Tardos, the greedy algorithms chapter, for interval partitioning and its optimality proof.
- *The Theory and Practice of Revenue Management*, Talluri and van Ryzin, for overbooking as an optimisation.
- *Designing Data-Intensive Applications*, Martin Kleppmann, chapter 7, for write skew and why check-then-insert fails under concurrency.
- The `java.time` package documentation, particularly `LocalDate`, `ZonedDateTime`, and `ZoneId`, for date and zone handling.
- *Effective Java*, Joshua Bloch, third edition, for immutable value types such as `StayDates` and `Quote`.
- Chapter 16 of this book for isolation and locking, Chapter 20 for idempotency, Chapter 47 for read replicas, Chapter 52 for the outbox, Chapter 83 for Strategy, Chapter 87 for the single-unit claim problem, Chapter 116 for Airbnb's per-listing calendars, Chapter 121 for authorise versus capture, and Chapter 124 for booking at event scale.

---

**Next chapter: Chapter 90, Library Management.** The difference between a book and a copy of it, holds that queue for a title rather than a shelf item, loan and fine rules that vary by member, and what happens when two copies come back at two branches in the same second.
