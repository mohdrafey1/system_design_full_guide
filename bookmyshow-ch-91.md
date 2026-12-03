# Chapter 91: BookMyShow

## 91.1 Problem Statement

Friday, 10:00. Advance booking opens for the opening night of the year's biggest film. The booking service runs twelve Spring Boot instances behind a load balancer, backed by PostgreSQL.

**For the 19:00 IMAX show, 312 seats, 4,100 users open the seat map in the first ninety seconds.**

The seat booking code had passed every test:

```java
// Looks correct. Is correct, for exactly one user at a time.
ShowSeat seat = showSeatRepository.find(showId, seatId);
if (seat.getStatus() == SeatStatus.AVAILABLE) {
    seat.setStatus(SeatStatus.BOOKED);
    seat.setBookingId(bookingId);
    showSeatRepository.save(seat);
}
```

**57 seats are sold twice.** Two requests read `AVAILABLE` within the same few milliseconds, both pass the check, both write `BOOKED`, and the second write silently overwrites the first. On opening night, 57 pairs of customers arrive holding tickets for the same seat. Every one of them paid.

**The fix is `synchronized` on the method.** The next big release double-books 41 seats, because there are twelve JVMs and a Java monitor only excludes threads inside one of them.

**The second fix is `SELECT ... FOR UPDATE`, holding the row lock while the user pays.** Payment with OTP and 3-D Secure takes a median of 40 seconds and sometimes five minutes. Each waiting checkout holds a database connection and a transaction. **Each instance's pool of 50 connections exhausts within seconds of opening**, the seat map query queues behind them, and 30 percent of users see a timeout before they ever choose a seat.

**The third fix marks seats `BOOKED` the moment they are chosen, before payment, with no expiry.** Users who close the tab, fail payment, or simply wander off leave their seats taken forever. **The show is displayed as sold out at 10:14, and plays at 69 percent occupancy.**

Every one of these is the same mistake in a different form: **treating "this seat is mine" as either a check or a database lock, when it is a piece of state with a lifetime of its own.** A seat in a checkout is neither free nor sold. It is held, by someone, until a specific time, and the design must say so explicitly.

## 91.2 Why This Problem Exists

**Seats are a finite, non-fungible inventory.** A hotel can sell "a double room" and decide which one later (Chapter 89). A cinema sells seat F12, and there is exactly one F12. Contention concentrates on specific rows, which is the worst case for any concurrency scheme.

**Demand arrives as a spike, not a rate.** A booking window opening at a known minute delivers a large fraction of the day's traffic in the first few minutes, all aimed at the same few shows and the same central seats.

**Check-then-act across a network is never atomic by itself.** Reading a row and writing it later are two operations, and anything can happen between them on another instance. Chapter 16's isolation levels only help if the check and the act are in one transaction with the right lock, or are one statement.

**The purchase spans a slow external system.** Payment takes tens of seconds to minutes, involves the user's bank, and can fail or succeed late. **No database lock should live that long**, yet the seat must be protected for that whole period.

**And users abandon.** A large fraction of seat selections never become bookings. Any reservation that does not expire on its own leaks inventory, and leaked inventory in a cinema is unrecoverable once the film starts.

## 91.3 Real World Analogy

An old-fashioned box office with a paper seat chart on the counter.

**The naive version:** two clerks at two windows each glance at the chart, see F12 empty, and each sell it. Neither did anything wrong individually. **The chart was read by two people and written by two people, and nothing made the read and the write one act.** That is Section 91.1's first bug.

**The pencil version:** a clerk who wants F12 must physically pick up the pencil and write on the chart, and there is only one pencil. Whoever holds the pencil decides. This works, until a clerk keeps the pencil in their hand while the customer at their window rummages for a wallet for five minutes, and the other eleven clerks wait. That is Section 91.1's third bug: a lock held for the length of a payment.

**The sticky note version, which is the right one:** the clerk takes the pencil only long enough to stick a note on F12 that says "held for window 3 until 19:08", then puts the pencil down immediately. Other clerks see the note and offer different seats. If the customer pays, the clerk replaces the note with "SOLD". If 19:08 passes, **anyone may treat the note as void and sell the seat, without asking window 3.**

Two lessons carry over exactly. **The pencil (the real lock) is held for seconds; the sticky note (the hold) lasts minutes, and it is data, not a lock.** And **the note carries its own expiry**, so an abandoned checkout releases itself without anybody having to remember to clean it up.

## 91.4 Simple Explanation

**A booking is two steps: hold the seats, then confirm the hold.**

```
AVAILABLE --hold(user, seats)--> HELD (holdId, expiresAt)
HELD      --confirm(holdId)----> BOOKED (bookingId)       payment succeeded
HELD      --expiresAt passes---> AVAILABLE                 nobody needs to act
HELD      --release(holdId)----> AVAILABLE                 user cancelled
BOOKED    --cancel/refund------> AVAILABLE                 optional, policy driven
```

**Three rules make it correct:**

```
1. HOLD IS ATOMIC AND ALL-OR-NOTHING
   One statement changes every requested seat from free to held,
   or changes none. Never "you got F12 but not F13".

2. AN EXPIRED HOLD IS A FREE SEAT
   Every query that asks "is this seat free?" treats
   HELD with expiresAt < now() exactly like AVAILABLE.
   A background sweeper is tidiness, never correctness.

3. CONFIRM ONLY YOUR OWN, LIVE HOLD
   Confirmation succeeds only where hold_id matches yours AND
   the hold has not expired. Otherwise the seat may already be
   someone else's, and you refund rather than overwrite.
```

**And the one sentence to remember:** **database locks are held for milliseconds to change a seat's state; the state itself, with an expiry timestamp, is what protects the seat for minutes.**

| Approach | Correct across instances | Survives slow payment | Releases abandoned seats |
|---|---|---|---|
| Read then write | No | Yes | Yes |
| `synchronized` | No (one JVM only) | Yes | Yes |
| `FOR UPDATE` held through payment | Yes | **No** (pool exhaustion) | Yes, on disconnect |
| Mark `BOOKED` on selection | Yes | Yes | **No** |
| **Conditional update to `HELD` with expiry** | **Yes** | **Yes** | **Yes** |

## 91.5 Technical Deep Dive

### 91.5.1 Requirements

This chapter designs the booking core of a BookMyShow-style system: the classes inside the booking service. The surrounding distributed system (search, the waiting room in front of hot shows, payments at scale, regional deployment) is Chapter 124's HLD case study.

**Functional:**

- Browse movies by city, then cinemas and shows for a movie on a date.
- View the seat map for a show, with each seat's type, price, and availability.
- Select up to ten seats and hold them for a fixed period (eight minutes here).
- Pay for held seats; on success the booking is confirmed and a ticket issued.
- Release a hold explicitly (user goes back) or implicitly (hold expires).
- Cancel a confirmed booking subject to a cancellation policy, with a refund.
- Notify the user on confirmation and cancellation.

**Non-functional:**

- **No seat is ever sold twice.** This is the one requirement with zero tolerance.
- No seat stays unavailable after an abandoned checkout beyond the hold period.
- Hold latency under 200 milliseconds at p99, even when hundreds of users contend for one show.
- A payment that succeeds must produce either a confirmed booking or an automatic refund. Never neither.
- The service is stateless across instances (Chapter 23), so any instance can serve any request.

**Out of scope for the LLD:** the virtual queue, recommendation, food and beverage add-ons, dynamic pricing models beyond a pluggable strategy.

### 91.5.2 Entities

Apply Chapter 3's procedure: write the behaviour as sentences, pull out nouns, filter.

```
A city has cinemas. A cinema has screens. A screen has a fixed layout of seats.
A movie is shown on a screen at a start time: that is a show.
For each show, every seat has its own availability: that is a show seat.
A user holds some show seats, then pays, and the hold becomes a booking.
A booking has a payment, and may later be cancelled and refunded.
```

| Candidate | Keep? | Reason |
|---|---|---|
| `Movie` | Yes | Catalogue entity, read-mostly |
| `Cinema` | Yes | Has an address and a city; owns screens |
| `Screen` | Yes | Owns the physical seat layout |
| `Seat` | Yes | Physical seat: row, number, type. **Never changes per show** |
| `Show` | Yes | Movie on a screen at a time; the unit of inventory |
| `ShowSeat` | **Yes, and it is the key class** | Availability of one seat for one show. This is where every concurrency question lives |
| `SeatHold` | Yes, value object | The result of a successful hold: id, seats, expiry, locked prices |
| `Booking` | Yes | The confirmed purchase, with its own state machine |
| `Payment` | Yes | One attempt against the gateway, idempotent by hold id |
| `Ticket` | No | A rendering of a confirmed booking, not separate state |
| `SeatManager` | No | Says nothing. The responsibilities split into hold, confirm, and query services |

**The single most important modelling decision is separating `Seat` from `ShowSeat`.** A seat is furniture: F12 in Screen 3 exists for years. Its availability is per show: F12 at 19:00 is booked, F12 at 22:30 is free. Putting a `status` field on `Seat` is the classic beginner model, and it cannot represent two shows on one screen.

### 91.5.3 Class design

```mermaid
classDiagram
    class Movie {
        +long id
        +String title
        +Duration runtime
        +String language
    }
    class Cinema {
        +long id
        +String name
        +String city
        +List~Screen~ screens
    }
    class Screen {
        +long id
        +String name
        +List~Seat~ seats
    }
    class Seat {
        +long id
        +String row
        +int number
        +SeatType type
    }
    class Show {
        +long id
        +Movie movie
        +Screen screen
        +Instant startsAt
    }
    class ShowSeat {
        +long showId
        +long seatId
        +SeatStatus status
        +UUID holdId
        +Instant holdExpiresAt
        +Long bookingId
        +isFree(Instant now) boolean
    }
    class SeatHold {
        +UUID holdId
        +long showId
        +long userId
        +List~Long~ seatIds
        +Money total
        +Instant expiresAt
    }
    class Booking {
        +long id
        +UUID holdId
        +BookingStatus status
        +Money amount
        +transitionTo(BookingStatus next)
    }
    class SeatHoldService {
        +hold(showId, userId, seatIds) SeatHold
        +release(holdId)
    }
    class BookingService {
        +startCheckout(holdId) Booking
        +onPaymentResult(PaymentResult r)
    }
    class PricingStrategy {
        <<interface>>
        +price(Show, Seat) Money
    }
    class PaymentGateway {
        <<interface>>
        +charge(idempotencyKey, Money) PaymentResult
        +refund(paymentId) RefundResult
    }
    class BookingListener {
        <<interface>>
        +onConfirmed(Booking)
        +onCancelled(Booking)
    }

    Cinema "1" *-- "many" Screen
    Screen "1" *-- "many" Seat
    Show --> Movie
    Show --> Screen
    Show "1" *-- "many" ShowSeat
    ShowSeat --> Seat
    SeatHoldService ..> ShowSeat : conditional update
    SeatHoldService ..> PricingStrategy
    BookingService ..> SeatHold
    BookingService ..> PaymentGateway
    BookingService ..> BookingListener
    Booking --> SeatHold
```

```
  Cinema 1---* Screen 1---* Seat (row, number, type)        PHYSICAL, long-lived
                   ^
                   |
  Movie <--- Show -+  (movie on a screen at a time)
                |
                1
                |
                * ShowSeat (showId, seatId, status, holdId,     PER SHOW, contended
                            holdExpiresAt, bookingId)
                     ^
                     | conditional UPDATE, all-or-nothing
                     |
  SeatHoldService ---+---> PricingStrategy (interface)   prices locked at hold time
        |
        v  returns SeatHold (holdId, seats, total, expiresAt)
        |
  BookingService ----> PaymentGateway (interface)        idempotency key = holdId
        |  confirm: UPDATE ... WHERE hold_id = ? AND hold_expires_at > now()
        v
     Booking (PENDING_PAYMENT -> CONFIRMED | EXPIRED | FAILED -> CANCELLED)
        |
        +----> BookingListener (interface): email, SMS, analytics, loyalty
```

### 91.5.4 The data model, because the data model is the lock

In this design the database row is where mutual exclusion actually happens, so the schema is part of the LLD.

```sql
CREATE TABLE show_seat (
    show_id          BIGINT       NOT NULL REFERENCES show(id),
    seat_id          BIGINT       NOT NULL REFERENCES seat(id),
    status           VARCHAR(10)  NOT NULL DEFAULT 'AVAILABLE',  -- AVAILABLE | HELD | BOOKED
    hold_id          UUID,
    held_by_user     BIGINT,
    hold_expires_at  TIMESTAMPTZ,
    price_minor      BIGINT       NOT NULL,                      -- price in paise/cents
    booking_id       BIGINT,
    PRIMARY KEY (show_id, seat_id),
    CONSTRAINT held_has_expiry  CHECK (status <> 'HELD'   OR (hold_id IS NOT NULL AND hold_expires_at IS NOT NULL)),
    CONSTRAINT booked_has_owner CHECK (status <> 'BOOKED' OR booking_id IS NOT NULL)
);

CREATE INDEX show_seat_hold ON show_seat (hold_id) WHERE hold_id IS NOT NULL;

CREATE TABLE booking (
    id             BIGSERIAL    PRIMARY KEY,
    hold_id        UUID         NOT NULL UNIQUE,   -- one booking per hold, ever
    user_id        BIGINT       NOT NULL,
    show_id        BIGINT       NOT NULL,
    status         VARCHAR(20)  NOT NULL,
    amount_minor   BIGINT       NOT NULL,
    payment_id     VARCHAR(64),
    created_at     TIMESTAMPTZ  NOT NULL DEFAULT now(),
    updated_at     TIMESTAMPTZ  NOT NULL DEFAULT now()
);
```

Three details in that schema do real work.

**The primary key `(show_id, seat_id)` means there is exactly one row per seat per show,** so there is exactly one place where F12 at 19:00 can be marked. Double booking now requires two transactions to both succeed in changing one row from free to taken, and the next section makes that impossible.

**The `CHECK` constraints make illegal states unrepresentable.** A `HELD` row without an expiry would be a seat held forever, which is Section 91.1's fourth bug. The database now refuses to store it, whatever a future developer writes.

**`booking.hold_id UNIQUE` makes confirmation idempotent.** A payment callback delivered twice (Chapter 20) cannot create two bookings for one hold, because the second insert violates the constraint.

### 91.5.5 Seat locking: the options, compared honestly

Every option below has been shipped by someone. The question is which one fits a hold that lasts minutes, across many instances, under heavy contention on a few rows.

| Option | How | Verdict |
|---|---|---|
| **JVM lock** (`synchronized`, `ReentrantLock`) | Exclude threads in one process | **Wrong** with more than one instance. Section 91.1's second bug |
| **Pessimistic lock through payment** | `SELECT ... FOR UPDATE`, pay, commit | **Wrong**: transaction and connection held for minutes. Section 91.1's third bug |
| **Optimistic version column** | Read with `version`, update `WHERE version = ?` | Correct, but under contention most writers fail and retry, and multi-seat needs every version to match |
| **Conditional update** | `UPDATE ... WHERE status is free` and count rows | **Correct, one round trip, no retry loop.** The default |
| **Distributed lock in Redis** | `SET seat-key holdId NX PX 480000` per seat | Fast front line for hot shows, but the database must still be the fence (Chapter 51) |
| **Unique constraint** | Insert a row per (show, seat) into `seat_claim` | Correct and simple; expiry needs a delete, so it fits confirmed bookings better than holds |

**The conditional update is the heart of the design.** It turns check-then-act into a single statement, so there is no gap between check and act for another instance to fall into:

```sql
-- Hold seats F12, F13, F14 for show 9001, all or nothing.
UPDATE show_seat
   SET status          = 'HELD',
       hold_id         = :holdId,
       held_by_user    = :userId,
       hold_expires_at = now() + INTERVAL '8 minutes'
 WHERE show_id = :showId
   AND seat_id = ANY(:seatIds)
   AND (   status = 'AVAILABLE'
        OR (status = 'HELD' AND hold_expires_at < now()));   -- rule 2: expired = free

-- The application compares the row count with the number requested.
-- Fewer rows updated means somebody else got at least one seat:
-- roll the whole transaction back, so no partial hold survives.
```

**Why is this safe under concurrency?** In PostgreSQL at the default `READ COMMITTED` level, when two transactions try to update the same row, the second blocks on the first's row lock. When the first commits, **the second re-evaluates its `WHERE` clause against the newly committed row**. It now sees `status = 'HELD'` with a future expiry, the predicate is false, and the row is not updated. Exactly one transaction wins each seat, with no application-level lock at all. MySQL InnoDB gives the same outcome for this statement, because `UPDATE` reads the latest committed version of the row under its row lock.

**The row lock is held only until the hold transaction commits,** which is a few milliseconds. The protection that lasts eight minutes is the `HELD` status and the timestamp, which are data. This is the sticky note from Section 91.3.

**Rule 2 is enforced inside the same predicate.** An expired hold is free to the very statement that takes it over, so correctness never depends on a cleanup job having run on time.

**Use the database clock, `now()`, not the application clock.** Twelve instances have twelve clocks that drift. If instance A writes an expiry using its own clock and instance B compares using its own, a skew of a few seconds lets B take a seat A still believes is held. One clock, the database's, removes the question.

### 91.5.6 Deadlocks, and why sorted order matters

Two users select overlapping seats in different orders: Asha wants `{F12, F13}` and Ben wants `{F13, F12}`. If Asha's statement locks F12 then waits for F13, while Ben's locks F13 then waits for F12, that is a deadlock. PostgreSQL detects it after `deadlock_timeout` (one second by default) and aborts one transaction.

**The fix is to always acquire rows in the same order.** Sort the seat ids before issuing the statement, and for complete control over lock order, lock explicitly:

```sql
-- Deterministic lock order: every transaction locks the lower seat id first,
-- so a cycle (A waits for B while B waits for A) cannot form.
SELECT seat_id
  FROM show_seat
 WHERE show_id = :showId AND seat_id = ANY(:sortedSeatIds)
 ORDER BY seat_id
   FOR UPDATE;
```

**And still handle the deadlock exception**, because it costs nothing and covers any path you did not think of. Spring translates PostgreSQL's deadlock and lock-timeout errors into subclasses of `PessimisticLockingFailureException`; one quick retry is the right response, since the competing transaction is a few milliseconds from finishing. If the retry also fails, the controller maps the exception to a 409 with "those seats are being booked, please choose others".

**Bounding the wait matters as much as avoiding the cycle.** Under a hot show, hundreds of transactions can queue behind one popular row. `SET LOCAL lock_timeout = '500ms'` inside the hold transaction makes a request fail fast with "those seats are being booked, please choose others", which is a far better experience than a spinner, and it keeps connections from piling up behind a single row.

### 91.5.7 The hold service in Java

The domain object first. It has no database code, so its rules can be tested in microseconds.

```java
public enum SeatStatus { AVAILABLE, HELD, BOOKED }

public final class ShowSeat {
    private final long showId;
    private final long seatId;
    private final SeatStatus status;
    private final UUID holdId;
    private final Instant holdExpiresAt;
    private final Long bookingId;

    // constructor and getters omitted

    /** Rule 2 in one place: an expired hold is a free seat. */
    public boolean isFree(Instant now) {
        return status == SeatStatus.AVAILABLE
            || (status == SeatStatus.HELD && holdExpiresAt.isBefore(now));
    }

    /** What the seat map shows. Never reveals who holds a seat. */
    public SeatAvailability availability(Instant now) {
        if (isFree(now)) return SeatAvailability.AVAILABLE;
        return status == SeatStatus.BOOKED ? SeatAvailability.SOLD
                                           : SeatAvailability.UNAVAILABLE;
    }
}
```

The repository holds the SQL from Section 91.5.5. It returns counts, not entities, because the count is the answer.

```java
@Repository
public class ShowSeatRepository {

    private final NamedParameterJdbcTemplate jdbc;

    public ShowSeatRepository(NamedParameterJdbcTemplate jdbc) { this.jdbc = jdbc; }

    public void lockInOrder(long showId, List<Long> sortedSeatIds) {
        jdbc.query("""
            SELECT seat_id FROM show_seat
             WHERE show_id = :showId AND seat_id IN (:seatIds)
             ORDER BY seat_id
               FOR UPDATE
            """,
            Map.of("showId", showId, "seatIds", sortedSeatIds),
            rs -> { });
    }

    public int holdIfFree(long showId, List<Long> seatIds, UUID holdId,
                          long userId, Duration ttl) {
        return jdbc.update("""
            UPDATE show_seat
               SET status = 'HELD', hold_id = :holdId, held_by_user = :userId,
                   hold_expires_at = now() + make_interval(secs => :ttlSeconds)
             WHERE show_id = :showId
               AND seat_id IN (:seatIds)
               AND (status = 'AVAILABLE'
                    OR (status = 'HELD' AND hold_expires_at < now()))
            """,
            new MapSqlParameterSource()
                .addValue("showId", showId)
                .addValue("seatIds", seatIds)
                .addValue("holdId", holdId)
                .addValue("userId", userId)
                .addValue("ttlSeconds", ttl.toSeconds()));
    }

    public int confirmHold(UUID holdId, long bookingId) {
        return jdbc.update("""
            UPDATE show_seat
               SET status = 'BOOKED', booking_id = :bookingId,
                   hold_id = NULL, held_by_user = NULL, hold_expires_at = NULL
             WHERE hold_id = :holdId
               AND status = 'HELD'
               AND hold_expires_at > now()
            """,
            Map.of("holdId", holdId, "bookingId", bookingId));
    }

    public int releaseHold(UUID holdId) {
        return jdbc.update("""
            UPDATE show_seat
               SET status = 'AVAILABLE', hold_id = NULL,
                   held_by_user = NULL, hold_expires_at = NULL
             WHERE hold_id = :holdId AND status = 'HELD'
            """,
            Map.of("holdId", holdId));
    }

    public Instant holdExpiry(UUID holdId) {
        return jdbc.queryForObject(
            "SELECT max(hold_expires_at) FROM show_seat WHERE hold_id = :holdId",
            Map.of("holdId", holdId), OffsetDateTime.class).toInstant();
    }
}
```

And the service. Notice how little it does: validation, ordering, one statement, one count check.

```java
@Service
public class SeatHoldService {

    static final int MAX_SEATS = 10;
    static final Duration HOLD_TTL = Duration.ofMinutes(8);

    private final ShowSeatRepository seats;
    private final HoldPricer pricer;
    private final JdbcTemplate jdbc;

    public SeatHoldService(ShowSeatRepository seats, HoldPricer pricer, JdbcTemplate jdbc) {
        this.seats = seats;
        this.pricer = pricer;
        this.jdbc = jdbc;
    }

    @Retryable(retryFor = PessimisticLockingFailureException.class,
               maxAttempts = 2, backoff = @Backoff(delay = 20))
    @Transactional
    public SeatHold hold(long showId, long userId, List<Long> requestedSeatIds) {
        List<Long> seatIds = requestedSeatIds.stream().distinct().sorted().toList();
        if (seatIds.isEmpty() || seatIds.size() > MAX_SEATS) {
            throw new InvalidSelectionException("Select between 1 and " + MAX_SEATS + " seats");
        }

        // Fail fast instead of queueing behind a hot row.
        jdbc.execute("SET LOCAL lock_timeout = '500ms'");

        seats.lockInOrder(showId, seatIds);                    // deadlock-free order
        UUID holdId = UUID.randomUUID();
        int held = seats.holdIfFree(showId, seatIds, holdId, userId, HOLD_TTL);

        if (held != seatIds.size()) {
            // Unchecked exception: @Transactional rolls back the seats we did take,
            // so the user never ends up with half a selection.
            throw new SeatsUnavailableException(showId, seatIds);
        }

        Money total = pricer.priceAndRecord(showId, seatIds, holdId);  // price locked now
        return new SeatHold(holdId, showId, userId, seatIds, total,
                            seats.holdExpiry(holdId));
    }

    @Transactional
    public void release(UUID holdId) {
        seats.releaseHold(holdId);   // idempotent: releasing twice updates zero rows
    }
}
```

**Two choices in that code are worth defending.**

**The count check is the whole correctness argument.** If three seats were requested and three rows changed, all three were free and are now yours. If two changed, someone else won one, and rolling back returns the other two. There is no window in which a seat is half-claimed and visible to anyone else, because the partial change was never committed.

**`@Retryable` sits outside `@Transactional`.** Spring's retry advice must wrap the transaction so that each attempt starts a fresh transaction. A retry inside a transaction that PostgreSQL has already aborted would fail immediately. The annotation order on one method works here because Spring Retry's interceptor is ordered before the transaction interceptor by default; if in doubt, put the retry on a separate calling bean, which removes the question.

### 91.5.8 Confirmation, payment, and the race at the end of the hold

The hold is the easy half. The hard half is that **payment happens outside your database, takes an unknown time, and its result can arrive after the hold has expired.**

```
19:00:00  Asha holds F12 (expires 19:08:00)
19:07:50  Asha submits payment; gateway redirects to her bank for OTP
19:08:00  hold expires; F12 is free by rule 2
19:08:05  Ben holds F12 and starts paying
19:08:30  Asha's bank approves. The gateway calls back: SUCCESS.
          F12 now belongs to Ben's hold. Asha has paid for nothing.
```

**Two mechanisms handle it, and both are needed.**

**First, extend the hold when payment starts.** Moving the booking to `PENDING_PAYMENT` pushes the seats' expiry out by a payment grace period (five minutes here), but only if the hold is still live. This removes nearly all of the race, because users who reach the payment step usually finish it.

```sql
UPDATE show_seat
   SET hold_expires_at = now() + INTERVAL '5 minutes'
 WHERE hold_id = :holdId AND status = 'HELD' AND hold_expires_at > now();
```

**Second, confirmation is conditional, and losing is handled, not ignored.** `confirmHold` updates only seats still held by this hold and not yet expired. If the count is short, the payment succeeded for seats that are gone, and **the only correct action is an automatic refund**. Never overwrite Ben's hold: that recreates Section 91.1's double booking through the back door.

The booking has its own state machine, enforced in one place:

```java
public enum BookingStatus {
    PENDING_PAYMENT, CONFIRMED, PAYMENT_FAILED, EXPIRED, REFUND_PENDING, CANCELLED;

    private static final Map<BookingStatus, Set<BookingStatus>> ALLOWED = Map.of(
        PENDING_PAYMENT, EnumSet.of(CONFIRMED, PAYMENT_FAILED, EXPIRED, REFUND_PENDING),
        CONFIRMED,       EnumSet.of(REFUND_PENDING),
        REFUND_PENDING,  EnumSet.of(CANCELLED),
        PAYMENT_FAILED,  EnumSet.noneOf(BookingStatus.class),
        EXPIRED,         EnumSet.noneOf(BookingStatus.class),
        CANCELLED,       EnumSet.noneOf(BookingStatus.class));

    public boolean canMoveTo(BookingStatus next) {
        return ALLOWED.get(this).contains(next);
    }
}
```

```java
@Service
public class BookingService {

    private final BookingRepository bookings;
    private final ShowSeatRepository seats;
    private final PaymentGateway gateway;
    private final RefundOutbox refundOutbox;            // rows processed by a worker
    private final List<BookingListener> listeners;      // Observer, Chapter 83

    // constructor omitted; extendForPayment runs the UPDATE shown above

    @Transactional
    public Booking startCheckout(UUID holdId, long userId) {
        // hold_id is UNIQUE: a double-clicked "Pay" button returns the same booking.
        return bookings.findByHoldId(holdId).orElseGet(() -> {
            int extended = seats.extendForPayment(holdId, Duration.ofMinutes(5));
            if (extended == 0) throw new HoldExpiredException(holdId);
            return bookings.insertPending(holdId, userId);
        });
    }

    /** Called by the payment webhook. May be delivered more than once. */
    @Transactional
    public void onPaymentResult(PaymentResult result) {
        Booking booking = bookings.lockByHoldId(result.idempotencyKey());   // FOR UPDATE

        if (booking.status() != BookingStatus.PENDING_PAYMENT) {
            return;   // duplicate webhook: already processed, do nothing (Chapter 20)
        }
        if (!result.succeeded()) {
            booking.transitionTo(BookingStatus.PAYMENT_FAILED);
            seats.releaseHold(booking.holdId());
            bookings.save(booking);
            return;
        }

        int confirmed = seats.confirmHold(booking.holdId(), booking.id());
        if (confirmed == booking.seatCount()) {
            booking.transitionTo(BookingStatus.CONFIRMED);
            bookings.save(booking);
            afterCommit(() -> listeners.forEach(l -> l.onConfirmed(booking)));
        } else {
            // Paid, but the hold was lost. Refund, never overwrite another user's seats.
            booking.transitionTo(BookingStatus.REFUND_PENDING);
            bookings.save(booking);
            seats.releaseHold(booking.holdId());   // free any seats still under our hold
            refundOutbox.enqueue(booking.id(), result.paymentId());
        }
    }

    private void afterCommit(Runnable action) {
        TransactionSynchronizationManager.registerSynchronization(
            new TransactionSynchronization() {
                @Override public void afterCommit() { action.run(); }
            });
    }
}
```

**Four production details hide in that method.**

**The idempotency key sent to the gateway is the hold id.** If the client retries the charge, or the user double-clicks, the gateway (Stripe, Razorpay, and most others support idempotency keys) recognises the repeat and charges once. Chapter 20 is the general treatment.

**The webhook handler locks the booking row and checks its status first.** Gateways deliver webhooks at least once, so the second delivery of `SUCCESS` must be a no-op. The status check under `FOR UPDATE` makes it one, even when two deliveries arrive on two instances at the same moment.

**The refund goes through an outbox, not a direct call inside the transaction.** Calling the gateway inside a database transaction either holds the transaction open during a network call or, if the call succeeds and the commit fails, issues a refund for a booking that still says `PENDING_PAYMENT`. Writing a refund request row in the same transaction and processing it afterwards is the transactional outbox from Chapter 56, and this whole flow is a two-step saga with a compensating action (Chapter 59).

**Notifications fire after commit.** An email that says "booking confirmed" for a transaction that then rolls back is a support ticket. `afterCommit` defers the listeners until the confirmation is durable.

### 91.5.9 Hold expiry: lazy first, sweeper second

**Correctness comes from rule 2:** every query treats an expired hold as free, so a seat is reusable the instant its hold expires, whether or not anything else has run.

**A sweeper exists for tidiness**: so that `status` columns are accurate for reporting, so that `PENDING_PAYMENT` bookings whose holds lapsed are moved to `EXPIRED`, and so that the user who abandoned checkout can be sent a "your seats were released" message.

```java
@Component
public class HoldExpirySweeper {

    private final JdbcTemplate jdbc;

    public HoldExpirySweeper(JdbcTemplate jdbc) { this.jdbc = jdbc; }

    // Runs on every instance; SKIP LOCKED makes them divide the work instead of
    // contending for it, and LIMIT keeps each transaction short.
    @Scheduled(fixedDelay = 15_000)
    @Transactional
    public void sweep() {
        jdbc.update("""
            UPDATE show_seat s
               SET status = 'AVAILABLE', hold_id = NULL,
                   held_by_user = NULL, hold_expires_at = NULL
              FROM (SELECT show_id, seat_id FROM show_seat
                     WHERE status = 'HELD' AND hold_expires_at < now() - INTERVAL '30 seconds'
                     LIMIT 500
                       FOR UPDATE SKIP LOCKED) expired
             WHERE s.show_id = expired.show_id AND s.seat_id = expired.seat_id
            """);
    }
}
```

**The thirty-second margin is deliberate.** The sweeper never races a hold that has only just lapsed, because the lazy path already handles that case, and giving a webhook a few extra seconds to land costs nothing.

**If the sweeper stops for an hour, nothing is oversold and nothing is lost.** Seats look `HELD` in the raw table but are free to every hold query and shown as available on every seat map. That is the test of whether expiry was designed correctly: **turn the cleanup job off and confirm the system is still right.**

### 91.5.10 Pricing as a strategy, locked at hold time

Prices vary by seat type, by day, by show format, and by promotion. That is an axis of variation in Chapter 3's sense, so it gets an interface.

```java
public interface PricingStrategy {
    Money price(Show show, Seat seat);
}

@Component
public class SeatTypePricing implements PricingStrategy {
    private final Map<SeatType, Money> base;     // from configuration
    public SeatTypePricing(PricingProperties props) { this.base = props.base(); }
    public Money price(Show show, Seat seat) { return base.get(seat.type()); }
}

/** Decorator (Chapter 84): wraps any strategy and adds a weekend premium. */
public class WeekendPremium implements PricingStrategy {
    private final PricingStrategy inner;
    private final BigDecimal multiplier;
    public WeekendPremium(PricingStrategy inner, BigDecimal multiplier) {
        this.inner = inner; this.multiplier = multiplier;
    }
    public Money price(Show show, Seat seat) {
        Money p = inner.price(show, seat);
        DayOfWeek d = show.localStart().getDayOfWeek();
        boolean weekend = d == DayOfWeek.SATURDAY || d == DayOfWeek.SUNDAY;
        return weekend ? p.times(multiplier) : p;
    }
}
```

**The price is computed and stored at hold time, then never recomputed.** A user who held seats at one price and paid at another, because a surge rule fired in the eight minutes between, has been charged an amount they never saw. `HoldPricer.priceAndRecord` writes the price into each held row (or a `hold_price` table) inside the hold transaction, and the booking amount is the sum of what was recorded.

### 91.5.11 Patterns used, and where

| Pattern | Chapter | Where it appears | What it buys |
|---|---|---|---|
| Strategy | 83 | `PricingStrategy` | New pricing rules without touching booking code |
| Decorator | 84 | `WeekendPremium` wrapping a base strategy | Composable price rules |
| Observer | 83 | `BookingListener` for email, SMS, loyalty, analytics | Booking code does not know who cares |
| Repository | 85 | `ShowSeatRepository`, `BookingRepository` | SQL in one place; the service is testable with fakes |
| Facade | 84 | A `BookingFacade` behind the controller orchestrating hold, checkout, and status | One entry point for the API layer |
| State machine | 83's family | `BookingStatus.canMoveTo` | Illegal transitions refused in one place |
| Builder | 82 | `Show` and `SeatHold` construction in tests and admin tools | Readable construction of many-field objects |

**What is deliberately not abstracted:** the hold algorithm itself. There is one correct way to take seats atomically in this database, and an interface around `holdIfFree` would add indirection with no second implementation on the horizon. If a Redis front line is added (Section 91.5.12), it is added in front of the database path, not instead of it.

### 91.5.12 When the database row becomes the bottleneck

A conditional update serialises writers per row, and on a normal show that is invisible. **On a hot show the same thirty central seats receive most of the hold attempts, and requests queue on a handful of row locks.** Three measures, cheapest first:

**Fail fast on contention.** The `lock_timeout` from Section 91.5.6 keeps the queue short and returns a clear error, which sends the user to another seat.

**Serve the seat map from a cache, and make holds the only writes.** Seat-map reads outnumber hold attempts by an order of magnitude. A Redis bitmap or hash per show (Chapter 35), refreshed on every hold, confirm, and release, absorbs them. A stale map only means a user occasionally picks a seat that the hold then refuses, which the UI already handles.

**Put a Redis hold in front of the database for the hottest shows.** A Lua script checks every requested seat key and sets all of them only if all are free, so the multi-seat hold is atomic in Redis too. Keys share a hash tag such as `{show:9001}` so that they land in one Redis Cluster slot and the script can touch them all.

```lua
-- KEYS: seat keys for one show, e.g. hold:{show:9001}:F12
-- ARGV[1] = holdId, ARGV[2] = ttl in ms
for i = 1, #KEYS do
    if redis.call('EXISTS', KEYS[i]) == 1 then return 0 end
end
for i = 1, #KEYS do
    redis.call('SET', KEYS[i], ARGV[1], 'PX', ARGV[2])
end
return 1
```

**The database conditional update still runs afterwards, and it is still the authority.** Chapter 51 explains why a Redis lock alone cannot guarantee exclusion: failover can lose a key, and a paused process can act after its lease ends. Here that does not matter, because **the final `UPDATE ... WHERE status is free` and the `hold_id` check at confirmation are the fence**. Redis turns away most of the losers cheaply; the database decides the winners.

Beyond that, a virtual waiting room that admits users to a show at a controlled rate is the real answer for the very largest releases, and it belongs to the HLD in Chapter 124.

## 91.6 Architecture Diagram

```mermaid
graph TB
    U[User app] --> API[Booking API<br/>12 stateless instances]
    API --> F[BookingFacade]
    F --> SM[SeatMapService<br/>reads cached availability]
    F --> HS[SeatHoldService<br/>sorted lock + conditional UPDATE<br/>all-or-nothing]
    F --> BS[BookingService<br/>state machine, webhook handler]

    SM --> RC[(Redis<br/>seat map cache,<br/>optional hold front line)]
    HS -.->|hot shows only| RC
    HS --> DB[(PostgreSQL<br/>show_seat: ONE row per seat per show<br/>THE fence)]
    BS --> DB
    BS --> PG[PaymentGateway<br/>idempotency key = holdId]
    PG -->|webhook, at least once| BS
    BS --> OB[(Refund outbox)]
    OB --> RW[Refund worker]
    BS -->|after commit| L[BookingListeners<br/>email, SMS, loyalty]

    SW[HoldExpirySweeper<br/>tidiness, not correctness<br/>SKIP LOCKED] --> DB
    PR[PricingStrategy<br/>price locked at hold time] -.-> HS
```

```
  user app
     |
  Booking API (12 stateless instances)
     |
  BookingFacade
     |---- SeatMapService ------> Redis seat-map cache (stale is fine:
     |                             the hold will refuse a taken seat)
     |
     |---- SeatHoldService
     |        sort seat ids -> SELECT ... ORDER BY seat_id FOR UPDATE
     |        UPDATE ... SET HELD WHERE (AVAILABLE or hold expired)
     |        rows == requested ? commit : roll back everything
     |        price locked now (PricingStrategy)
     |                 |
     |                 v
     |        PostgreSQL show_seat  <-- THE FENCE. one row per seat per show
     |                 ^
     |---- BookingService
              startCheckout: extend hold by payment grace, insert PENDING_PAYMENT
              PaymentGateway.charge(idempotencyKey = holdId)
              webhook (at least once) -> lock booking, check status
                  success + hold live    -> BOOKED, CONFIRMED, notify after commit
                  success + hold lost    -> REFUND_PENDING via outbox (never overwrite)
                  failure                -> release hold, PAYMENT_FAILED

  HoldExpirySweeper: every 15 s, SKIP LOCKED, 30 s margin.
  Turn it off and the system is still correct.
```

## 91.7 Request Flow

Two users race for the same seats, one wins, and the winner's payment arrives late.

```mermaid
sequenceDiagram
    participant A as Asha
    participant B as Ben
    participant H as SeatHoldService
    participant DB as PostgreSQL
    participant BS as BookingService
    participant G as Payment gateway

    A->>H: hold(show 9001, [F13, F12])
    B->>H: hold(show 9001, [F12])
    H->>DB: Asha: lock F12, F13 in order, UPDATE to HELD
    H->>DB: Ben: lock F12 (waits on Asha's row lock)
    DB-->>H: Asha: 2 rows updated, commit
    DB-->>H: Ben: WHERE re-evaluated, F12 is HELD, 0 rows
    H-->>B: SeatsUnavailable, choose another seat
    H-->>A: SeatHold(holdId h1, expires 19:08)

    A->>BS: startCheckout(h1) at 19:07:50
    BS->>DB: extend hold to 19:12:50, insert PENDING_PAYMENT
    BS->>G: charge(idempotencyKey h1)
    G-->>BS: webhook SUCCESS at 19:08:30
    BS->>DB: lock booking, status is PENDING_PAYMENT
    BS->>DB: UPDATE seats to BOOKED WHERE hold_id h1 AND not expired
    DB-->>BS: 2 rows: hold was live
    BS->>DB: booking CONFIRMED, commit
    BS-->>A: confirmation email (after commit)

    G-->>BS: webhook SUCCESS again (duplicate delivery)
    BS->>DB: lock booking, status is CONFIRMED
    Note over BS: no-op. Idempotent by status check and hold_id UNIQUE
```

1. **Seat ids are sorted and locked in order,** so overlapping selections queue instead of deadlocking.
2. **One conditional `UPDATE` takes every requested seat or none,** decided by comparing the row count with the request.
3. **The losing request re-evaluates the predicate after the winner commits,** sees `HELD`, and changes nothing.
4. **Starting payment extends a live hold,** closing most of the window in which a hold expires mid-payment.
5. **Confirmation is conditional on the hold being yours and live;** a short count means refund, never overwrite.
6. **Duplicate webhooks are no-ops,** because the booking's status is checked under a row lock and `hold_id` is unique.

## 91.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| `ShowSeat` row | One seat for one show | Status on `Seat`, so two shows share availability | Separate `Seat` (physical) from `ShowSeat` (per show) |
| Hold statement | Takes seats atomically | Check-then-act across two statements | One conditional `UPDATE`, count compared with request |
| Multi-seat hold | All or nothing | Partial holds committed | Throw and roll back on a short count |
| Lock order | Prevents deadlock | Overlapping selections in different orders | Sort ids; `ORDER BY seat_id FOR UPDATE`; retry once |
| Lock wait | Bounded contention | Hundreds queue on one hot row | `lock_timeout`; fail fast with a clear message |
| Hold expiry | Releases abandoned seats | Holds without expiry leak inventory | `hold_expires_at` required by a `CHECK`; expired treated as free |
| Clock | Compares expiry | App clocks drift across instances | Database `now()` only |
| Sweeper | Tidies expired holds | Treated as the correctness mechanism | Lazy expiry in every predicate; sweeper only tidies |
| Payment grace | Covers slow payments | Hold expires during OTP | Extend a live hold when checkout starts |
| Confirmation | Hold becomes booking | Overwrites another user's newer hold | `WHERE hold_id = ? AND not expired`; short count means refund |
| Webhook handler | Processes payment results | Duplicate delivery creates two bookings | Status check under row lock; `hold_id UNIQUE` |
| Refund path | Compensates lost holds | Gateway called inside a transaction | Outbox row, worker calls the gateway |
| Pricing | Computes amounts | Price changes between hold and payment | Price recorded at hold time |
| Listeners | Notifications | Email sent for a rolled-back booking | Fire after commit |

## 91.9 Production Example

**Every major ticketing and cinema site uses the hold-with-a-timer model**, and it is visible from the outside: you choose seats, a countdown appears, and the seats are released if it reaches zero. BookMyShow, Fandango, Ticketmaster, and cinema chains' own apps all expose it. The countdown is the user-facing face of `hold_expires_at`, and its universality is the strongest evidence that the alternatives in Section 91.5.5 were tried and abandoned.

**Ticketmaster's high-demand on-sales** are the public example of why the LLD is not enough on its own. Its published explanations of large presales, including the 2022 Taylor Swift Eras Tour presale, describe demand far beyond any previous peak and the use of a queue that admits fans in batches. The queue is what keeps the seat-level design in this chapter operating in the regime it was designed for. That system-level layer is Chapter 124.

**Airline reservation systems** have held inventory with time limits for decades: a booking can be created and the seat held until a ticketing time limit, after which it is released automatically. It is the same two-phase idea applied to a different non-fungible seat.

**PostgreSQL's `FOR UPDATE SKIP LOCKED`**, used by the sweeper, is the same feature behind well-known Postgres-backed job queues such as Que and GoodJob in the Ruby world and many Java equivalents: many workers divide rows between them without contending, which is why it suits a cleanup job that runs on every instance.

**Stripe's idempotency keys** are documented in detail in Stripe's API reference and in its engineering post on designing robust APIs with idempotency. The pattern here, using the hold id as the key so that a repeated charge for the same hold is recognised and not repeated, is exactly the use those documents describe.

## 91.10 Advantages

- **No seat can be sold twice,** because exactly one row represents each seat for each show and one conditional statement decides who takes it.
- **Database locks last milliseconds,** so connection pools survive an opening-minute spike.
- **Abandoned checkouts release themselves** at a known time, with no dependence on a cleanup job.
- **Multi-seat selections are atomic,** so a group never gets a partial set of seats.
- **Deadlock-free by construction,** through sorted lock order, with a retry for anything missed.
- **Payment races resolve to refunds,** never to overwritten seats.
- **Duplicate webhooks and double clicks are harmless,** through idempotency keys and unique constraints.
- **Pricing and notifications vary without touching booking code,** through Strategy and Observer.

## 91.11 Limitations

- **Hot rows serialise writers.** The most popular seats on the most popular show queue on their row locks, which is why the waiting room in Chapter 124 exists.
- **A hold period is a guess.** Too short and users lose seats mid-payment; too long and abandoned seats sit idle while others are told the show is full.
- **Late payments still produce refunds,** which are a poor experience even when they are correct.
- **One database is the fence,** so the booking core for a show cannot be split across databases without moving to sharding by show (Chapter 42), which this design permits but does not need at cinema scale.
- **A Redis front line adds a second state store** that must be kept consistent with the first, even though the database stays authoritative.
- **Seat maps from a cache are stale,** so users occasionally pick a seat that the hold then refuses.

## 91.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Hold then confirm | Seats protected during payment without a long lock | A state machine and expiry to manage | Choose between double booking and pool exhaustion |
| Conditional update | One statement, no retry loop, correct | Writers serialise on hot rows | Check-then-act races, or optimistic retry storms |
| Optimistic version column instead | No waiting on row locks | Most contenders fail and retry under load | Nothing better for this workload |
| Sorted lock order | No deadlocks | One extra `SELECT ... FOR UPDATE` | Occasional one-second deadlock aborts |
| `lock_timeout` | Fast failure under contention | Some users told to pick again | Requests queue, pools fill |
| Lazy expiry | Correct even if cleanup stops | Every predicate must include the expiry rule | Seats leak whenever the sweeper lags |
| Payment grace extension | Few holds expire mid-payment | Abandoned payments hold seats longer | Many paid-but-lost refunds |
| Price locked at hold | User pays what they saw | Promotions starting mid-hold do not apply | Charged amounts differ from displayed ones |
| Redis front line | Cheap rejection of losers on hot shows | Second store, consistency to manage | All contention lands on the database |
| Outbox for refunds | No network call inside a transaction | A worker and a table to operate | Refunds lost or issued for uncommitted state |

The trade at the centre: **you accept that every seat in a checkout is unavailable to everyone else for a few minutes**, in exchange for never selling it twice and never holding a database lock longer than a statement. The hold period is the dial, and it is set by how long real payments take, not by guesswork.

## 91.13 Common Mistakes

- **Putting `status` on `Seat`** rather than on a per-show `ShowSeat`.
- **Check-then-act in two statements,** with or without an ORM hiding it.
- **`synchronized` or a JVM lock** in a service with more than one instance.
- **Holding `FOR UPDATE` across the payment call.**
- **Holds without an expiry,** or an expiry enforced only by a cleanup job.
- **Partial holds committed** when some requested seats were taken.
- **Locking seats in request order,** inviting deadlocks between overlapping selections.
- **Using the application clock for expiry** across many instances.
- **Confirming without checking the hold id and expiry,** overwriting another user's seats.
- **Calling the payment gateway or refund API inside a database transaction.**
- **No idempotency key on the charge,** so a double click charges twice.
- **Treating the webhook as exactly-once.**
- **Recomputing price at payment time.**
- **Sending confirmation emails before commit.**
- **Trusting a Redis lock alone** as the guarantee against double booking.

## 91.14 Interview Questions

1. Why must `ShowSeat` be a separate entity from `Seat`?
2. Two users click the same seat in the same millisecond on different instances. Walk through exactly what prevents a double booking.
3. Why not hold a `SELECT ... FOR UPDATE` lock while the user pays?
4. How do you make a five-seat selection all or nothing?
5. How can two hold requests deadlock, and how do you prevent it?
6. What happens to a seat when the user closes the tab? Who frees it, and when?
7. Payment succeeds after the hold expired and another user now holds the seat. What should the system do?
8. How do you make the payment webhook safe to deliver twice?
9. Optimistic locking with a version column: would it work here, and how does it behave under heavy contention?
10. Where would Redis help, and why can it not be the only guarantee?
11. How would you choose the hold duration?
12. Which design patterns does this design use, and which did you deliberately avoid?

## 91.15 Production Best Practices

- **Model per-show availability as its own row,** keyed by `(show_id, seat_id)`.
- **Take seats with one conditional `UPDATE`** and compare the row count with the request.
- **Roll back the whole hold on a short count,** so selections are all or nothing.
- **Lock in sorted order and retry once on deadlock;** set `lock_timeout` to fail fast.
- **Store holds as data with an expiry,** never as a long-lived database or distributed lock.
- **Treat an expired hold as free in every predicate,** and keep the sweeper for tidiness only.
- **Use the database clock** for every expiry write and comparison.
- **Extend a live hold when payment starts,** by a grace period sized from real payment latency data.
- **Confirm conditionally on the hold id and expiry;** refund when the count is short.
- **Use the hold id as the payment idempotency key** and as a unique key on bookings.
- **Process webhooks idempotently** under a row lock, and expect duplicates.
- **Issue refunds through an outbox,** never from inside the transaction.
- **Lock prices at hold time.**
- **Fire notifications after commit.**
- **Monitor hold success rate, hold-to-booking conversion, expired-hold rate, and paid-but-lost refunds per show,** and alert when refunds rise, because it means the hold period is too short.
- **Load test the opening minute** with hundreds of clients aimed at the same ten seats, and assert that bookings never exceed seats.

## 91.16 Summary

A movie booking system looks like a catalogue with a purchase button, and Section 91.1 shows how quickly that view fails. Reading a seat's status and writing it in a later statement sold 57 seats twice, because nothing made the read and the write one act. A Java `synchronized` block only excluded threads in one of twelve JVMs. Holding a database row lock while the user paid exhausted every connection pool in seconds, because payment takes minutes. And marking seats sold on selection, with no expiry, left a third of the show unavailable to anyone after users abandoned their checkouts.

**The design that works treats a seat in a checkout as a distinct state with its own lifetime.** A seat is `AVAILABLE`, `HELD` by a specific hold until a specific time, or `BOOKED` by a specific booking. Taking seats is one conditional `UPDATE` that moves every requested seat from free to held or none of them, and the row count tells the application whether it won. The database enforces mutual exclusion through the row lock and the re-evaluated predicate, and that lock lasts milliseconds. **What protects the seat for minutes is the hold itself, stored as data with an expiry timestamp.** Every query treats an expired hold as free, so abandoned checkouts release themselves at a known moment even if no cleanup job runs.

**The harder half is the end of the hold**, where an external payment can succeed after the seat has passed to someone else. The design narrows that window by extending a live hold when payment starts, and handles what remains by confirming only seats still held by this hold and refunding when that fails, never overwriting the other user's claim. Idempotency keys, unique constraints on the hold id, a status check under a row lock in the webhook handler, an outbox for refunds, and notifications deferred until after commit make the payment path safe against double clicks, duplicate webhooks, and partial failures.

The class design around this core is deliberately plain. `Seat` is furniture and `ShowSeat` is availability; pricing is a Strategy decorated with rules and locked at hold time; notifications are Observers fired after commit; repositories keep SQL in one place; and a small enum enforces the booking state machine. The one thing not abstracted is the hold algorithm, because there is one correct way to take seats in this database, and that is the statement worth getting exactly right.

## 91.17 Quick Revision Notes

- **`Seat` is physical; `ShowSeat` is availability per show.** Primary key `(show_id, seat_id)`.
- **Seat states:** `AVAILABLE`, `HELD (holdId, expiresAt)`, `BOOKED (bookingId)`.
- **Hold = one conditional `UPDATE`** `WHERE status = AVAILABLE OR (HELD AND expired)`; **rows updated must equal rows requested, else roll back.**
- **Database locks last milliseconds; holds last minutes and are data.**
- **Expired hold = free seat, in every predicate.** The sweeper is tidiness, not correctness.
- **Database clock (`now()`) only,** never application clocks.
- **Sort seat ids and lock in order** to avoid deadlocks; retry once; `lock_timeout` to fail fast.
- **Never** JVM locks across instances, `FOR UPDATE` across payment, or holds without expiry.
- **Start of payment extends a live hold** by a grace period.
- **Confirm `WHERE hold_id = ? AND not expired`.** Short count means **refund, never overwrite**.
- **Idempotency key = hold id;** `booking.hold_id UNIQUE`; webhooks are at least once.
- **Refunds via outbox;** notifications after commit.
- **Price locked at hold time** (Strategy plus Decorator).
- **Redis can front hot shows; the database is still the fence.** The waiting room is Chapter 124.

## 91.18 Mini Quiz

1. Why does `synchronized` fail to prevent double booking in a twelve-instance deployment?
2. A hold request for three seats updates two rows. What should happen, and why?
3. Why does the conditional `UPDATE` not double-book when two transactions target the same row at once?
4. Why must expiry be checked in every hold predicate rather than relying on a sweeper?
5. Why compare expiry with the database clock instead of the application clock?
6. Payment succeeds for a hold that expired thirty seconds earlier, and the seat is now held by someone else. What does the system do?
7. Why is the hold id a good payment idempotency key?

**Answers**

1. A Java monitor only excludes threads that share one JVM's heap. With twelve instances behind a load balancer, two requests for the same seat usually land on different instances, each acquires its own instance's lock without contention, and both perform the read-then-write against the shared database. Mutual exclusion has to be enforced where the shared state lives, which is the database row, or by a distributed mechanism that the database ultimately fences. The bug is especially dangerous because it passes every local test, where only one instance runs, and appears only in production under concurrent load across the fleet.

2. The whole transaction should roll back, so the two seats that were taken are released immediately, and the user is told that the selection is no longer available. A count of two means another user won the third seat between the user seeing the map and submitting. Committing the two seats would leave the user with a partial selection they did not ask for, holding seats that probably do not suit a group of three, and blocking those two seats from everyone else until the hold expires. Throwing an unchecked exception inside the `@Transactional` method gives the rollback automatically, and a follow-up read can tell the user which seat was lost.

3. Because the second transaction's update blocks on the row lock held by the first, and when the first commits, PostgreSQL at `READ COMMITTED` re-evaluates the second statement's `WHERE` clause against the newly committed version of the row. The row now says `HELD` with a future expiry, the predicate `status = 'AVAILABLE' OR (status = 'HELD' AND hold_expires_at < now())` is false, and the second statement updates zero rows for that seat. There is no point at which both transactions see the seat as free and both write, because the check and the write are one statement evaluated under the row lock. The application then sees the short count and reports the seat as unavailable.

4. Because a sweeper is a separate process that can lag, crash, be throttled, or be deployed with a bug, and if correctness depends on it then every one of those events silently leaks inventory: seats look held long after their holders left, and the show appears sold out while seats sit empty. Building the expiry rule into the predicate that takes seats means a hold stops protecting a seat at exactly the moment it expires, with nothing else needing to run. The sweeper then becomes a tidiness job that updates status columns for reporting and triggers abandonment notifications, and the test of a correct design is that turning it off changes nothing a customer can observe.

5. Because the expiry is written by one instance and compared by another, and every machine's clock drifts by some amount. If instance A writes an expiry eight minutes ahead using a clock that runs three seconds fast, and instance B compares using a clock that runs two seconds slow, the hold's effective length differs from eight minutes by five seconds in a direction nobody chose. In the worst case a seat can be taken over while the original holder's instance still believes the hold is live. Using `now()` in the SQL for both writing and comparing means a single clock defines every hold, so the question of skew between application instances does not arise.

6. It refunds the payment and marks the booking `REFUND_PENDING`, and it does not touch the other user's hold. The conditional confirmation `UPDATE ... WHERE hold_id = ? AND hold_expires_at > now()` updates fewer rows than the booking has seats, which is the signal that the hold was lost. Overwriting the newer hold would reintroduce double booking, because the second user may already be paying for that seat. The refund request is written to an outbox in the same transaction and processed by a worker, so a failed commit cannot leave a refund issued for a booking still marked pending. The extension of the hold at the start of payment exists precisely to make this path rare, and its frequency is a metric worth alerting on.

7. Because it identifies exactly one intended purchase: one user, one show, one set of seats, at one locked price. Any retry of the charge for that purchase, whether from a double click, a client retry after a timeout, or a page refresh, carries the same key, and the gateway returns the original result instead of charging again. A fresh random key per request would make each retry a new charge. The same id is also unique on the `booking` table, so the booking side is idempotent in the same way, and both halves of the transaction agree on what counts as a duplicate.

## 91.19 Hands-on Exercise

**Part 1: reproduce the double booking.** Build the naive read-then-write in Spring Boot against PostgreSQL, run two instances, and fire 200 concurrent requests at one seat with a load tool or a JUnit test using an `ExecutorService`. Count how many bookings succeed. Then add `synchronized` and repeat across two instances.

**Part 2: exhaust the pool.** Implement `FOR UPDATE` held across a simulated payment that sleeps 30 seconds, with a pool of 10 connections. Send 20 checkout requests and observe how the seat map endpoint behaves.

**Part 3: build the hold.** Implement Section 91.5.7's `SeatHoldService`. Rerun Part 1's test against it and assert that exactly one hold succeeds per seat, across both instances.

**Part 4: force a deadlock.** Remove the sorting and the explicit ordered lock, and run pairs of requests for `{A, B}` and `{B, A}` in a loop. Watch for `deadlock detected` in the PostgreSQL log. Restore the ordering and confirm they disappear.

**Part 5: turn the sweeper off.** Create holds with a one-minute TTL, abandon them, disable the sweeper, and confirm new users can hold those seats after the minute passes and that the seat map shows them as available.

**Part 6: lose a hold mid-payment.** Make a fake payment gateway whose webhook arrives after the hold expires and after a second user has held the seat. Confirm the first booking ends `REFUND_PENDING`, the outbox has a refund row, and the second user's hold is untouched.

**Part 7: deliver every webhook twice.** Configure the fake gateway to send each webhook twice, concurrently, to two instances. Assert exactly one confirmation email and one `CONFIRMED` booking per hold.

**Part 8: measure the hot seat.** Aim 500 concurrent clients at the same ten seats for 60 seconds with and without `lock_timeout`. Plot p99 hold latency and connection pool usage, and write one paragraph on what a waiting room would add.

## 91.20 Further Reading

- PostgreSQL documentation, "Concurrency Control", especially the sections on `READ COMMITTED` behaviour for `UPDATE`, explicit row locks, `SKIP LOCKED`, and deadlocks.
- *Designing Data-Intensive Applications*, Martin Kleppmann, chapter 7 on transactions, for lost updates, write skew, and why check-then-act fails.
- Stripe's API documentation on idempotent requests, and Stripe's engineering post "Designing robust and predictable APIs with idempotency".
- Chris Richardson's microservices.io pages on the transactional outbox and saga patterns.
- Martin Kleppmann, "How to do distributed locking", for why a Redis lock needs a fence.
- Spring Framework reference documentation on declarative transactions and `TransactionSynchronization`, and the Spring Retry project documentation.
- Chapter 16 (ACID) and Chapter 19 (Strong Consistency) for the isolation guarantees used here, Chapter 20 for idempotency, Chapter 51 for distributed locks and fencing, Chapter 56 for the outbox, Chapter 59 for sagas and compensation, Chapters 82 to 85 for the patterns, Chapter 89 for the related hotel booking design, and Chapter 124 for the system-level ticket booking HLD with its waiting room.

---

**Next chapter: Chapter 92, Chess.** A design with no database at its core and every rule in the domain model: how to represent pieces and the board, why "a legal move" is harder than "a valid piece movement", how castling, en passant, and promotion fit without special-casing everything, and how two players and a clock stay consistent over a network.
