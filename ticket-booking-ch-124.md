# Chapter 124: Ticket Booking

## 124.1 Problem Statement

A ticketing platform puts a stadium tour on sale: eight shows, 52,000 reserved seats each, 416,000 seats in total. On-sale opens at 10:00:00. Marketing expected a busy morning.

**3.2 million people arrive between 09:55 and 10:02.** On an ordinary day the platform peaks at 40,000 requests per second across every event it sells.

**At 10:00:00 the seat map endpoint receives 1.1 million requests per second.** Each seat map is assembled from the database on request, so the read replicas saturate within seconds, the event service's connection pools exhaust, and the whole platform, including every unrelated small event on sale that morning, returns errors for 22 minutes. Users who see an error press refresh, which is another request.

**The users who get through buy 1,870 seats that were already sold.** The hold logic reads a seat's status, checks it is available, then writes it as held. Two requests for the same seat both read "available" in the gap between the read and the write, and both succeed.

**640 people are charged for seats they do not have.** A hold lasts eight minutes, stored as a Redis key with a TTL. Card payments with 3-D Secure challenges routinely take longer than that, the hold silently expires, another buyer takes the seat, and the first buyer's charge completes afterwards with nothing to attach it to.

**And 31 percent of the first show's seats are bought within four minutes by 0.2 percent of the accounts.** Scripts that refresh every 50 milliseconds beat every human, and the seats appear on resale sites before 10:30 at six times face value.

**Ticket booking is two systems with opposite rules joined at the checkout button.** The front is a flash crowd that must scale out, shed load gracefully, and be fair. The back is an inventory of unique items that must never be sold twice. Section 124.1's platform applied the back's rules to the front (every request hit the database) and the front's rules to the back (eventually consistent holds in a cache). This chapter separates them.

## 124.2 Why This Problem Exists

**Demand is concentrated into one second by design.** A published on-sale time tells every buyer to arrive at the same instant. Ordinary traffic forecasting (Chapter 75) does not apply: the peak is set by the size of the fan base, not by the platform's history.

**Supply is fixed and tiny relative to demand.** Sixty buyers per seat means almost every request ends in "sold out", and the system must say no millions of times cheaply and fairly.

**Each seat is unique,** so the inventory cannot be eventually consistent. Two people may not both own seat 14 in row F, and no reconciliation process fixes that after the fact without an angry customer.

**The purchase spans an external system.** Payment providers take seconds to minutes and fail independently, so the seat must be reserved across a window during which the platform does not control the outcome (Chapter 59's saga problem).

**And the incentive to cheat is large.** Underpriced scarce goods create a resale margin, so bots are a funded adversary rather than an occasional nuisance, and fairness has to be engineered.

## 124.3 Real World Analogy

A popular bakery that releases 200 cakes at 9:00 every Saturday.

**Without a queue,** a thousand people crowd the counter, shout over each other, and the staff cannot serve anyone. Nobody gets a cake for twenty minutes and the shop next door, which shares the entrance, cannot serve its customers either. That is Section 124.1's outage.

**With a numbered ticket machine outside,** people wait on the pavement, not inside. The staff call numbers at the rate they can actually serve. The shop stays calm, and the people at the back can see their position and decide whether to wait. **That is the virtual waiting room: the crowd still exists, but it waits somewhere cheap.**

**For fairness at opening,** the bakery hands out tickets in random order to everyone who was in line before 9:00, so camping overnight or sprinting from the car does not matter. After 9:00, it is first come, first served.

**At the counter, a cake is set aside with your name on it** while you find your wallet. If you walk away, after ten minutes it goes back on the shelf. If you are at the card machine when the ten minutes run out, the cashier does not hand it to the next person mid-payment: **a cake being paid for is no longer on the shelf.**

**And the person buying forty cakes with forty different disguises** is stopped at the ticket machine, by requiring a loyalty card registered weeks ago and one ticket per card.

## 124.4 Simple Explanation

**A ticket booking system lets many buyers compete for a fixed set of unique seats, guarantees each seat is sold once, and stays up when demand is a thousand times capacity.**

**Split the design into three zones with different rules:**

```
ZONE 1: THE CROWD             waiting room at the edge
  millions of users           cheap, horizontally scaled, static where
                              possible, fair ordering, bot filtering
                              NEVER touches the inventory database

ZONE 2: THE SHOPPERS          admitted users with an access token
  tens of thousands           seat map from caches, holds against the
                              inventory, admission rate set by capacity

ZONE 3: THE INVENTORY         one source of truth per event
  hundreds of writes/s        atomic conditional updates, holds with
                              expiry, payment saga, never sells twice
```

**The rules that fix Section 124.1:**

```
1. Admit users at the rate checkout can serve them. Everyone else
   waits in a queue that costs almost nothing per user.
2. A hold is a CONDITIONAL WRITE in the database:
   "set HELD where AVAILABLE". Never read, then write.
3. A seat in payment cannot expire. Authorise the card, confirm
   the seat, then capture. If the seat is lost, void, never refund.
4. The seat map may be seconds stale. The hold is the arbiter.
5. Fairness is engineered: randomise arrivals before the on-sale
   time, one queue position per verified account.
```

## 124.5 Technical Deep Dive

### 124.5.1 Requirements

**Functional:**

- Browse events; view a venue's seat map with current availability.
- Join a waiting room for high-demand on-sales; see position and estimated wait.
- Select specific seats (reserved) or a quantity in a section (general admission).
- Hold selected seats for a fixed time while checking out.
- Pay; receive tickets (barcodes) by email and in the app.
- Release a hold explicitly or by expiry; cancel and refund per event policy.

**Non-functional:**

| Property | Target | Why |
|---|---|---|
| Correctness | **Zero double sales** | A seat is a unique physical object |
| Surge tolerance | 100x to 1,000x normal arrival rate at on-sale | Demand concentrated into one second |
| Isolation | One mega on-sale must not affect other events | Section 124.1's collateral outage |
| Fairness | Arrivals before on-sale randomised; FIFO after; bots excluded | Trust and regulation |
| Hold integrity | A hold never expires while its payment is in flight | Section 124.1's 640 charges |
| Seat map freshness | Availability stale by at most a few seconds | Users can tolerate a 409 on click |
| Latency | Hold p99 under 300 ms; queue status under 100 ms | Interactive flow |
| Availability | Waiting room 99.99 percent during on-sale | Its failure is the outage |

**Out of scope here:** resale marketplaces, dynamic pricing, and the seat-selection user interface. The LLD of a booking flow is Chapter 91.

### 124.5.2 Back of the envelope

Using Chapter 75's surge method and Chapter 76's QPS calculations.

```
DEMAND
  arrivals              3.2 million users, 09:55 to 10:02
  inventory             8 shows x 52,000 = 416,000 seats
  average order         2.6 seats -> ~160,000 orders
  users per order       3.2M / 160k = 20 users per available order

WITHOUT A QUEUE
  each user refreshes the seat map every ~2 s
  3.2M / 2 s            = 1.6 million requests per second
  each assembled from the database -> Section 124.1

WITH A QUEUE
  queue status poll every 20 s (jittered), served from edge + Redis
  3.2M / 20 s           = 160,000 tiny requests per second
  ~200 bytes each       = ~32 MB/s, trivial for a CDN edge

CHECKOUT CAPACITY (the number that sets the admission rate)
  payment provider agreed burst      300 authorisations per second
  plan for                           250 orders per second
  conversion of admitted users       ~0.8 (some find nothing they want)
  ADMISSION RATE                     250 / 0.8 = ~310 users per second

  time to sell out                   160,000 / 250 = ~11 minutes

USERS INSIDE (Little's Law, Chapter 8)
  average time in the purchase flow  6 minutes = 360 s
  concurrent shoppers                310 x 360 = ~112,000
  requests per shopper               ~20 over 6 minutes
  Zone 2 load                        112k x 20 / 360 = ~6,200 rps

INVENTORY WRITES
  holds                              ~310 per second, ~2.6 seats each
  confirmations                      ~250 per second
  -> ~1,500 seat row updates per second, all on 416,000 rows
  -> one PostgreSQL primary handles this; CONTENTION, not volume,
     is the risk (everyone wants the front rows)

SEAT MAP PAYLOAD (Chapter 79)
  full layout JSON (geometry, labels)  ~1.5 MB, static -> CDN
  availability as a bitmap             52,000 bits = 6.5 KB per show
```

**Three conclusions shape the design.** First, **the admission rate is a function of downstream capacity, not of demand,** and here it is about 310 users per second regardless of whether 300,000 or 3 million arrive. Second, **the inventory is small:** 416,000 rows and 1,500 writes per second fit one well-run database, so sharding the inventory is not the problem; contention on popular seats is. Third, **the seat map splits into a static 1.5 MB layout and a 6.5 KB availability bitmap,** and only the bitmap changes.

### 124.5.3 APIs

```http
POST /v1/events/{eventId}/queue
  -> 202 {"queueTicket": "qt_8f2...", "position": null, "status": "PRE_QUEUE"}

GET /v1/queue/{queueTicket}
  -> 200 {"status": "WAITING", "position": 418204, "etaSeconds": 1340,
          "pollAfterSeconds": 20}
  -> 200 {"status": "ADMITTED", "accessToken": "eyJ...", "expiresInSeconds": 900}

GET /v1/events/{eventId}/layout            (static, CDN, immutable URL)
GET /v1/events/{eventId}/availability?section=112
  -> 200 {"version": 99812, "bitmap": "base64...", "staleAfterMs": 2000}

POST /v1/events/{eventId}/holds
  Authorization: Bearer <accessToken>
  Idempotency-Key: 6c1e...
  {"seats": ["112-F-14", "112-F-15"]}           reserved
  {"section": "GA-FLOOR", "quantity": 2}         general admission
  -> 201 {"holdId": "h_77a", "seats": [...], "expiresAt": "10:14:31Z"}
  -> 409 {"error": "seats_unavailable", "unavailable": ["112-F-15"]}

POST /v1/orders
  Idempotency-Key: 91ab...
  {"holdId": "h_77a", "paymentMethodId": "pm_..."}
  -> 202 {"orderId": "o_5d1", "status": "PAYMENT_PENDING"}

GET  /v1/orders/{orderId}       -> CONFIRMED | FAILED | PAYMENT_PENDING
DELETE /v1/holds/{holdId}       -> releases seats immediately
```

**Two design points.** Every mutating call carries an `Idempotency-Key` (Chapter 20), because a buyer on a congested network will retry, and a retried hold or order must not reserve or charge twice. And **the access token from the queue is required by every Zone 2 endpoint,** checked at the gateway with a signature verification and no database call (Chapter 67), so a user who skips the queue gets a 401 at the edge.

### 124.5.4 Data model

```sql
-- Static venue geometry: reused across every event at the venue.
CREATE TABLE seats (
    venue_id    BIGINT  NOT NULL,
    seat_id     TEXT    NOT NULL,          -- '112-F-14'
    section_id  TEXT    NOT NULL,
    row_label   TEXT    NOT NULL,
    seat_number INT     NOT NULL,
    quality     INT     NOT NULL,          -- for best-available ordering
    PRIMARY KEY (venue_id, seat_id)
);

-- The inventory: one row per seat per event. THIS is the contended table.
CREATE TABLE event_seats (
    event_id        BIGINT      NOT NULL,
    seat_id         TEXT        NOT NULL,
    section_id      TEXT        NOT NULL,
    quality         INT         NOT NULL,
    price_cents     INT         NOT NULL,
    status          TEXT        NOT NULL DEFAULT 'AVAILABLE',
        -- AVAILABLE | HELD | PAYMENT_PENDING | SOLD
    hold_id         UUID,
    hold_expires_at TIMESTAMPTZ,
    order_id        UUID,
    version         BIGINT      NOT NULL DEFAULT 0,
    PRIMARY KEY (event_id, seat_id),
    CHECK (status <> 'SOLD' OR order_id IS NOT NULL)
) PARTITION BY HASH (event_id);

CREATE INDEX event_seats_best_available
    ON event_seats (event_id, section_id, quality DESC)
    WHERE status = 'AVAILABLE';

-- General admission: a counter, not rows.
CREATE TABLE ga_inventory (
    event_id    BIGINT NOT NULL,
    section_id  TEXT   NOT NULL,
    capacity    INT    NOT NULL,
    held        INT    NOT NULL DEFAULT 0,
    sold        INT    NOT NULL DEFAULT 0,
    PRIMARY KEY (event_id, section_id),
    CHECK (held >= 0 AND sold >= 0 AND held + sold <= capacity)
);

CREATE TABLE holds (
    hold_id     UUID PRIMARY KEY,
    event_id    BIGINT      NOT NULL,
    user_id     BIGINT      NOT NULL,
    expires_at  TIMESTAMPTZ NOT NULL,
    status      TEXT        NOT NULL,      -- ACTIVE | CONVERTED | RELEASED | EXPIRED
    idem_key    TEXT        NOT NULL UNIQUE
);

CREATE TABLE orders (
    order_id      UUID PRIMARY KEY,
    hold_id       UUID   NOT NULL UNIQUE REFERENCES holds,
    user_id       BIGINT NOT NULL,
    amount_cents  BIGINT NOT NULL,
    status        TEXT   NOT NULL,    -- PAYMENT_PENDING | CONFIRMED | FAILED
    payment_ref   TEXT,
    idem_key      TEXT   NOT NULL UNIQUE,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

**Three choices carry weight.** The `CHECK` on `ga_inventory` makes overselling general admission impossible at the database level, whatever the application does. The `UNIQUE` on `orders.hold_id` means one hold can become at most one order, so a retried checkout cannot create two. And `event_seats` is partitioned by `event_id`, so one event's rows are co-located and a mega on-sale's partition can be watched on its own.

### 124.5.5 High level design

```mermaid
graph TB
    U[Buyers and bots] --> CDN[CDN / edge<br/>static layout, WAF, bot scoring]
    CDN --> WR[Waiting room service<br/>edge workers + Redis]
    WR -->|admitted: signed access token| GW[API gateway<br/>verifies token, rate limits]
    GW --> AV[Availability service<br/>bitmaps in Redis]
    GW --> INV[Inventory service<br/>holds]
    GW --> ORD[Order service<br/>checkout saga]
    INV --> DB[(PostgreSQL<br/>event_seats, holds)]
    ORD --> DB
    ORD --> PAY[Payment provider<br/>authorise / capture / void]
    DB -->|outbox / CDC| K[Kafka]
    K --> AV
    K --> TIX[Ticket issuance]
    K --> NOTIF[Notifications]
    SWEEP[Hold expiry sweeper] --> DB
    ADM[Admission controller] -->|rate from checkout health| WR
    ORD -.->|latency, error rate| ADM
```

```
  BUYERS (3.2M) -----> CDN / EDGE: static layout, WAF, bot scoring
                          |
  ZONE 1                  v
                  WAITING ROOM (edge workers + Redis)
                    pre-queue randomised at 10:00:00, FIFO after
                    status polls every ~20 s, never touches inventory
                          | admits ~310 users/s  <---- ADMISSION CONTROLLER
                          | (signed access token)       reads checkout health
  ZONE 2                  v
                  API GATEWAY: verify token signature, per-user limits
                    |              |                  |
                    v              v                  v
              AVAILABILITY    INVENTORY          ORDER SERVICE (saga)
              bitmaps in      conditional        authorise -> confirm -> capture
              Redis, 2 s      UPDATE holds              |
                    ^              |                    v
  ZONE 3            |              v              PAYMENT PROVIDER
                    |        POSTGRESQL (event_seats, holds, orders)
                    |              | outbox / CDC
                    +------- KAFKA +--> ticket issuance, notifications
                                   ^
                    hold expiry sweeper (display only; holds expire lazily)
```

**The boundary between zones is the whole design.** Zone 1 scales with the crowd and touches nothing stateful except a queue. Zone 2 scales with the admission rate, which is set by Zone 3's capacity. Zone 3 never sees more load than it was sized for, because the admission controller is the only door into it.

### 124.5.6 Deep dive 1: the virtual waiting room

**Why a queue rather than more servers.** Even if Zone 2 could scale to 1.6 million requests per second, the inventory cannot sell faster than 250 orders per second, so the extra capacity would only let more people discover more quickly that seats are gone, while contending on the same rows. **A queue converts a load problem into a waiting problem,** and waiting is cheap: a position in Redis and a poll every twenty seconds.

**Ordering: randomise the pre-queue, then FIFO.**

```
09:30 to 10:00:00   users who arrive join the PRE-QUEUE (no order)
10:00:00            pre-queue is shuffled once; each user gets a
                    random position among the pre-queue population
10:00:00 onward     new arrivals are appended in arrival order
```

**Without the shuffle, position is decided by who sends a request in the first millisecond after 10:00:00,** which is a contest won by scripts and by users closest to the data centre. Randomising the early arrivals removes the incentive to hammer the endpoint at the opening second, which is the single largest source of the spike.

```java
// Joining and admitting, against Redis. Positions are scores in a sorted set.
@Service
public class WaitingRoom {

    private final StringRedisTemplate redis;
    private final AccessTokenIssuer tokens;

    // Atomic join: one position per account, idempotent on retry.
    // Before the on-sale, joiners go into an unordered pre-queue set.
    // KEYS: 1 queue zset, 2 sequence, 3 open flag, 4 pre-queue set
    private static final RedisScript<Long> JOIN = RedisScript.of("""
        local existing = redis.call('ZSCORE', KEYS[1], ARGV[1])
        if existing then return tonumber(existing) end
        if redis.call('EXISTS', KEYS[3]) == 0 then
            redis.call('SADD', KEYS[4], ARGV[1])
            return -1                      -- PRE_QUEUE: no position yet
        end
        local pos = redis.call('INCR', KEYS[2])
        redis.call('ZADD', KEYS[1], pos, ARGV[1])
        return pos
        """, Long.class);

    // At 10:00:00, atomically: open the sale, freeze the pre-queue, and
    // reserve positions 1..N for it, so later arrivals get N+1 onward.
    // KEYS: 1 open flag, 2 pre-queue set, 3 frozen set, 4 sequence
    private static final RedisScript<Long> OPEN = RedisScript.of("""
        redis.call('SET', KEYS[1], '1')
        if redis.call('EXISTS', KEYS[2]) == 0 then return 0 end
        redis.call('RENAME', KEYS[2], KEYS[3])
        local n = redis.call('SCARD', KEYS[3])
        redis.call('SET', KEYS[4], n)
        return n
        """, Long.class);

    public long join(long eventId, long userId) {
        String p = "wr:" + eventId;
        return redis.execute(JOIN,
            List.of(p + ":queue", p + ":seq", p + ":open", p + ":prequeue"),
            String.valueOf(userId));
    }

    public void openSale(long eventId) {
        String p = "wr:" + eventId;
        redis.execute(OPEN, List.of(p + ":open", p + ":prequeue", p + ":frozen", p + ":seq"));

        // Shuffle the frozen pre-queue into positions 1..N. Users polling
        // during these few seconds are still shown PRE_QUEUE.
        List<String> early = new ArrayList<>(redis.opsForSet().members(p + ":frozen"));
        Collections.shuffle(early, new SecureRandom());
        byte[] queueKey = (p + ":queue").getBytes();
        redis.executePipelined((RedisCallback<Object>) conn -> {
            for (int i = 0; i < early.size(); i++) {
                conn.zSetCommands().zAdd(queueKey, i + 1, early.get(i).getBytes());
            }
            return null;
        });
    }

    // Status: position is the score minus the admitted watermark.
    public QueueStatus status(long eventId, long userId) {
        Double score = redis.opsForZSet().score("wr:" + eventId + ":queue", String.valueOf(userId));
        if (score == null) return QueueStatus.notInQueue();
        long admittedUpTo = Long.parseLong(
            Objects.requireNonNullElse(redis.opsForValue().get("wr:" + eventId + ":admitted"), "0"));
        if (score <= admittedUpTo) {
            return QueueStatus.admitted(tokens.issue(eventId, userId, Duration.ofMinutes(15)));
        }
        long ahead = score.longValue() - admittedUpTo;
        long rate = currentAdmissionRate(eventId);
        return QueueStatus.waiting(ahead, ahead / Math.max(rate, 1), jitteredPoll());
    }
}
```

**Admission is a watermark, not a dequeue.** The admission controller advances `wr:{event}:admitted` by the current rate every second; everyone with a position at or below the watermark is admitted on their next poll. That makes admission O(1) regardless of queue length, and a status check is one `ZSCORE` and one `GET`.

**The rate is a feedback loop, not a constant.**

```java
// Every second: admit more when checkout is healthy, fewer when it is not.
// This is Chapter 62's adaptive admission control, driven by the
// downstream system's own health rather than a guess made last week.
@Scheduled(fixedRate = 1_000)
public void advance() {
    CheckoutHealth h = checkoutMetrics.lastTenSeconds(eventId);
    double rate = currentRate;
    if (h.p99HoldLatencyMs() > 300 || h.paymentErrorRate() > 0.02
            || h.activeShoppers() > maxActiveShoppers) {
        rate = Math.max(minRate, rate * 0.7);        // back off fast
    } else {
        rate = Math.min(maxRate, rate + 10);         // recover slowly
    }
    currentRate = rate;
    redis.opsForValue().increment("wr:" + eventId + ":admitted", (long) rate);
}
```

**Admit against active shoppers, not only a rate.** When admitted users abandon quickly, the rate can rise; when they linger, Little's Law says active shoppers grow and the rate must fall. Cloudflare's Waiting Room exposes exactly this as its primary control: a target number of active users on the site.

**The access token** is a short-lived signed JWT (Chapter 67) bound to `{userId, eventId, exp}`. The gateway verifies the signature without a database call, and the inventory service rejects a hold whose token does not match the authenticated user, so one admitted token cannot be shared across a bot farm.

**Sold out must propagate to the queue.** When inventory reaches zero, the waiting room tells everyone still queued immediately, rather than letting 2 million people wait forty minutes to discover it. A Kafka event from the inventory service sets `wr:{event}:soldout`, which the status endpoint returns on the next poll.

**Bots.** No single mechanism works; they layer:

| Layer | Mechanism | Stops |
|---|---|---|
| Pre-registration | Verified fan sign-up days earlier, invitation codes | Mass fresh accounts |
| Queue join | One position per account; bot score at the edge; challenge on suspicion | Scripted join floods |
| Token binding | Access token tied to user and event | Token sharing |
| Purchase limits | Max tickets per account, per payment card, per address | One buyer taking hundreds |
| Rate limits | Per user and per IP limits on holds (Chapter 62) | Rapid hold cycling |
| Post-sale | Cancel orders linked by card, device, or address clusters | What got through |

**The pre-shuffle is itself an anti-bot measure,** because it removes the speed advantage, which is the advantage bots are built for.

### 124.5.7 Deep dive 2: holds that never sell a seat twice

Section 124.1's 1,870 double sales came from read-then-write. **The fix is to make the check and the write one atomic statement,** so the database, not the application, decides who wins.

**The options, compared:**

| Approach | Correct? | Under contention | Verdict |
|---|---|---|---|
| Read status, then update | **No.** Race between read and write | Double sales | Section 124.1 |
| `SELECT ... FOR UPDATE`, then update | Yes | Buyers queue on row locks; deadlocks on multi-seat holds in different orders | Acceptable with sorted lock order |
| **Conditional `UPDATE ... WHERE status = 'AVAILABLE'`** | **Yes** | No waiting; losers get zero rows and a fast 409 | **The default** |
| Redis `SET NX` per seat, DB later | Only if Redis is the source of truth | Fast | Two sources of truth, which diverge on failure |
| Distributed lock per seat (Chapter 51) | Yes, with fencing | Lock service on the hot path | Unnecessary when the DB can do it |

**The hold, all or nothing:**

```java
@Service
public class HoldService {

    private static final Duration HOLD_TTL = Duration.ofMinutes(8);
    private final JdbcTemplate jdbc;

    @Transactional
    public Hold holdSeats(long eventId, long userId, List<String> seatIds, String idemKey) {
        // Idempotent retry: the same key returns the same hold.
        Optional<Hold> existing = holds.findByIdemKey(idemKey);
        if (existing.isPresent()) return existing.get();

        UUID holdId = UUID.randomUUID();
        Instant expiresAt = Instant.now().plus(HOLD_TTL);

        // ONE statement checks and claims. An expired hold counts as available,
        // so correctness never depends on the sweeper having run.
        List<String> claimed = jdbc.queryForList("""
            UPDATE event_seats
               SET status = 'HELD', hold_id = ?, hold_expires_at = ?,
                   version = version + 1
             WHERE event_id = ?
               AND seat_id = ANY(?)
               AND (status = 'AVAILABLE'
                    OR (status = 'HELD' AND hold_expires_at < now()))
            RETURNING seat_id
            """, String.class,
            holdId, Timestamp.from(expiresAt), eventId,
            seatIds.toArray(String[]::new));    // pgjdbc binds String[] as text[]

        if (claimed.size() != seatIds.size()) {
            // Someone else has at least one of these seats. Roll back the
            // partial claim so the buyer never holds half a pair.
            List<String> unavailable = new ArrayList<>(seatIds);
            unavailable.removeAll(claimed);
            throw new SeatsUnavailableException(unavailable);   // -> 409, rollback
        }

        holds.insert(new Hold(holdId, eventId, userId, expiresAt, "ACTIVE", idemKey));
        outbox.add(new SeatsHeld(eventId, holdId, claimed));    // -> availability bitmap
        return holds.findById(holdId).orElseThrow();
    }
}
```

**Why the conditional update is correct.** PostgreSQL takes a row lock on each row the `UPDATE` modifies, and a concurrent `UPDATE` on the same row waits, then re-evaluates the `WHERE` against the committed new version. The second buyer's predicate `status = 'AVAILABLE'` is now false, so it claims zero rows for that seat. **Exactly one transaction can move a seat out of AVAILABLE,** which is Chapter 16's isolation doing the work.

**Lazy expiry in the predicate is the important detail.** `OR (status = 'HELD' AND hold_expires_at < now())` means an expired hold is reclaimable at the moment someone wants the seat, whether or not any background job has noticed. **The sweeper becomes a display concern** (returning the seat to the availability bitmap) rather than a correctness one, so a sweeper outage cannot strand inventory.

**Best available reduces contention.** When 300 users per second all click row A of the front section, nearly all of them lose and retry. Letting the server choose removes the herd:

```sql
-- "Give me the best 2 seats in section 112." SKIP LOCKED means
-- concurrent requests each take different rows instead of queuing
-- behind the same ones: contention turns into parallelism.
WITH picked AS (
    SELECT seat_id
      FROM event_seats
     WHERE event_id = $1 AND section_id = $2 AND status = 'AVAILABLE'
     ORDER BY quality DESC, seat_id
     LIMIT $3
     FOR UPDATE SKIP LOCKED
)
UPDATE event_seats s
   SET status = 'HELD', hold_id = $4, hold_expires_at = now() + interval '8 minutes',
       version = version + 1
  FROM picked
 WHERE s.event_id = $1 AND s.seat_id = picked.seat_id
RETURNING s.seat_id;
```

**Adjacency** (two seats together) makes best-available harder: the query must find a run of consecutive seat numbers in one row. Production systems precompute candidate blocks per row and claim a block as a unit, falling back to splitting the party only when the user agrees.

**General admission is a counter, and a counter is a hot row.**

```sql
-- Atomic and bounded by the CHECK constraint. Zero rows = sold out.
UPDATE ga_inventory
   SET held = held + $3
 WHERE event_id = $1 AND section_id = $2
   AND held + sold + $3 <= capacity
RETURNING capacity - held - sold AS remaining;
```

At a few hundred updates per second on one row, PostgreSQL serialises them through the row lock, each taking well under a millisecond, which is enough. **When it is not, split the counter:** sixteen bucket rows each owning one sixteenth of the capacity, a request picks a random bucket and tries its neighbours on failure. That trades a little unfairness near sell-out (one bucket empty while another has two tickets) for sixteen times the write concurrency.

### 124.5.8 Deep dive 3: holds, payment, and the race that charged 640 people

Section 124.1's failure: the hold expired while the card was being charged. **Three rules close it.**

**Rule 1: a seat in payment cannot expire.** When checkout starts, the hold moves to `PAYMENT_PENDING` with a payment deadline long enough for the slowest legitimate payment (say 15 minutes). The lazy-expiry predicate only reclaims `HELD`, never `PAYMENT_PENDING`, so no other buyer can take the seat while the charge is in flight.

**Rule 2: authorise, confirm, capture.** Never take money before the seat is confirmed.

```
1. Order created, PAYMENT_PENDING; seats moved HELD -> PAYMENT_PENDING
2. AUTHORISE the card (funds reserved, nothing charged yet)
3. CONFIRM the seats: PAYMENT_PENDING -> SOLD, conditional on hold_id
4. CAPTURE the authorisation (money moves)
5. Emit OrderConfirmed -> issue tickets, send email

If step 3 fails, VOID the authorisation: the buyer is never charged.
If step 2 fails, release the seats back to AVAILABLE.
If step 4 fails, retry capture (idempotent); the seat stays sold.
```

**This is Chapter 59's saga with the compensations chosen to be cheap.** A void is invisible to the buyer; a refund after a charge is a support ticket, a days-long wait, and sometimes a chargeback.

```java
@Service
public class CheckoutSaga {

    @Transactional
    public Order start(UUID holdId, String paymentMethodId, String idemKey) {
        // UNIQUE(orders.hold_id) and UNIQUE(orders.idem_key) make retries safe.
        Order order = orders.findByIdemKey(idemKey)
            .orElseGet(() -> orders.insertPending(holdId, idemKey));

        int moved = jdbc.update("""
            UPDATE event_seats
               SET status = 'PAYMENT_PENDING',
                   hold_expires_at = now() + interval '15 minutes'
             WHERE hold_id = ? AND status = 'HELD' AND hold_expires_at > now()
            """, holdId);
        if (moved == 0 && !order.isAlreadyInPayment()) {
            throw new HoldExpiredException(holdId);          // nothing charged yet
        }
        outbox.add(new AuthorisePayment(order.id(), paymentMethodId, order.amountCents()));
        return order;
    }

    // Called when the provider reports the authorisation succeeded
    // (synchronously, or via webhook: both paths are idempotent).
    @Transactional
    public void onAuthorised(UUID orderId, String authorisationId) {
        Order order = orders.lockById(orderId);
        if (order.status() != OrderStatus.PAYMENT_PENDING) return;   // duplicate webhook

        int confirmed = jdbc.update("""
            UPDATE event_seats SET status = 'SOLD', order_id = ?
             WHERE hold_id = ? AND status = 'PAYMENT_PENDING'
            """, orderId, order.holdId());

        if (confirmed == order.seatCount()) {
            orders.markConfirmed(orderId, authorisationId);
            outbox.add(new CapturePayment(orderId, authorisationId));
            outbox.add(new OrderConfirmed(orderId));
        } else {
            // Should be impossible under Rule 1, but money safety must not
            // depend on "impossible". Void, never charge.
            orders.markFailed(orderId, "SEATS_LOST");
            outbox.add(new VoidAuthorisation(orderId, authorisationId));
        }
    }
}
```

**The outbox (Chapter 56) is what makes the saga reliable.** Each step's database change and the message that triggers the next step commit in one transaction, so a crash between them cannot leave a confirmed seat with no capture or an authorisation with no void. A relay publishes outbox rows to Kafka; consumers call the payment provider with an idempotency key derived from the order, so a redelivered message never authorises or captures twice.

**Rule 3: reconcile anyway.** A nightly job (and an hourly one during on-sales) compares the payment provider's authorisations and captures against orders. Any authorisation without a confirmed order is voided; any capture without one is refunded and investigated. **Reconciliation is how you find the bug your saga did not anticipate,** before a regulator does.

**Payment deadlines also end.** A `PAYMENT_PENDING` seat whose deadline passes with no provider response is not released blindly: the sweeper first queries the provider for the authorisation's state, then voids it if present, and only then returns the seat to AVAILABLE.

### 124.5.9 The seat map at a million viewers

**Separate what changes from what does not** (Chapter 57's CQRS):

```
LAYOUT        geometry, labels, sections, prices    1.5 MB, immutable
              -> CDN, content-hashed URL, cached for a year

AVAILABILITY  one bit per seat per event             6.5 KB per show
              -> Redis bitmap per section, built from inventory events
              -> served with a 1 to 2 s edge micro-cache
```

```
# Building availability from the inventory's events:
SETBIT avail:{event}:112  417 0      # seat index 417 in section 112 held
SETBIT avail:{event}:112  417 1      # hold expired or released
GET    avail:{event}:112             # the whole section in one read
```

**A one second edge micro-cache** means that however many clients poll, the origin sees at most one request per section per second per edge location. For 3.2 million viewers polling every two seconds that is the difference between 1.6 million origin requests per second and a few thousand.

**Staleness is safe because the hold is the arbiter.** A user who clicks a seat that was taken half a second ago receives a 409 with the unavailable seat ids, and the client refreshes that section. **The map is advice; the conditional update is the decision.** Trying to make the map strongly consistent would put the inventory database behind every viewer, which is Section 124.1.

**Push instead of poll** (Chapter 74's server-sent events) suits admitted shoppers, a few hundred thousand connections each subscribed to the sections they are looking at. It is not worth it for the 3 million in the queue, who do not see the map at all.

### 124.5.10 Scaling and isolation

**Partition by event, isolate by demand.** Ninety-nine percent of events sell slowly and share infrastructure. A known mega on-sale gets an isolated path: its own waiting room instance, its own availability keys, and, when needed, a dedicated database partition or even a dedicated database, provisioned and warmed the day before. **The on-sale date is known weeks in advance,** so this is scheduled scaling, not autoscaling; autoscaling reacts in minutes to a spike that lasts seconds.

**Never let the mega event share failure with the small ones.** Section 124.1's collateral outage happened because every event shared the same event service and connection pools. Bulkheads (Chapter 13) at the gateway, separate pools per tier of event, and the waiting room in front of only the hot event keep the rest of the platform selling normally.

**Multi-region:** the waiting room runs at the edge globally. The inventory for one event has **one home region** with a single writer, because two regions accepting holds for the same seat is a multi-leader conflict (Chapter 45) with no acceptable resolution. Buyers far from the home region pay one cross-region round trip on a hold, which is fine for an operation done a few times per purchase.

**Load test the on-sale, not the platform.** Replay a synthetic crowd at twice the expected size against a staging copy with production-sized data, including bots, abandoned holds, slow 3-D Secure flows, and a payment provider returning errors. The failure in Section 124.1 would have appeared in the first minute of such a test.

### 124.5.11 Failure handling

| Failure | Effect without design | Response |
|---|---|---|
| Arrival spike | Origin overload, platform-wide outage | Waiting room at the edge; Zone 1 never touches inventory |
| Inventory DB slow | Holds time out, users retry, load rises | Admission controller backs off the rate within seconds |
| Concurrent holds on one seat | Double sale | Conditional update; exactly one wins |
| Hold expiry sweeper down | Seats stranded as HELD | Lazy expiry in the hold predicate |
| Payment slower than hold | Charged with no seat | PAYMENT_PENDING cannot expire; authorise before confirm |
| Seat confirm fails after authorise | Charge with no seat | Void the authorisation |
| Duplicate webhook or retry | Double confirm, double capture | Idempotency keys; state checks |
| Crash mid-saga | Stuck order | Outbox; idempotent consumers; reconciliation |
| Redis (queue) node fails | Queue positions lost | Replicated Redis; positions also in the signed queue ticket |
| Sold out | Millions wait for nothing | Sold-out event to the queue immediately |
| Bots | Inventory captured for resale | Layered defences, Section 124.5.6 |

## 124.6 Architecture Diagram

```mermaid
graph TB
    subgraph Z1["Zone 1: the crowd (millions)"]
        B[Browsers / apps] --> E[CDN edge<br/>layout cached, WAF, bot score]
        E --> W[Waiting room<br/>randomised pre-queue, FIFO after<br/>Redis sorted set + watermark]
    end
    subgraph Z2["Zone 2: shoppers (tens of thousands)"]
        G[Gateway<br/>JWT access token, per-user limits]
        A[Availability<br/>Redis bitmaps, 1 s micro-cache]
        H[Inventory service<br/>conditional UPDATE holds]
        O[Order service<br/>authorise, confirm, capture]
    end
    subgraph Z3["Zone 3: the truth"]
        P[(PostgreSQL<br/>event_seats, holds, orders)]
        X[Kafka via outbox]
    end
    W -->|admitted| G
    G --> A
    G --> H --> P
    G --> O --> P
    O --> PAY[Payment provider]
    P --> X --> A
    X --> T[Tickets + email]
    AC[Admission controller] --> W
    O -.->|health| AC
    H -.->|health| AC
```

```
 ZONE 1 (millions)          ZONE 2 (tens of thousands)        ZONE 3 (one truth)
 ------------------         --------------------------        ------------------
 browsers                   gateway: verify JWT,
   |                          per-user limits
 CDN edge                      |       |         |
   layout (static)             v       v         v
   WAF, bot score          avail.   inventory   orders ------> payment provider
   |                       bitmaps  cond.       saga:          authorise
 WAITING ROOM              (Redis)  UPDATE      authorise ->   capture / void
   pre-queue shuffled         ^        \        confirm ->
   at 10:00:00                |         \       capture        PostgreSQL
   FIFO after                 |          +------------------>  event_seats
   watermark admission        |                                holds, orders
   |                          |                                   |
   +--- ~310 users/s -------> |          Kafka <------ outbox ----+
        (rate set by     <----+-------- availability, tickets, email
         checkout health:
         ADMISSION CONTROLLER)
```

## 124.7 Request Flow

```mermaid
sequenceDiagram
    participant U as Buyer
    participant W as Waiting room
    participant G as Gateway
    participant I as Inventory
    participant O as Orders
    participant P as Payment provider
    participant D as PostgreSQL

    U->>W: join queue (09:58)
    W-->>U: PRE_QUEUE
    Note over W: 10:00:00 pre-queue shuffled
    U->>W: poll status
    W-->>U: position 41,200, poll in 20 s
    U->>W: poll status
    W-->>U: ADMITTED + access token (15 min)
    U->>G: GET availability (section 112)
    G-->>U: bitmap v99812 (1 s micro-cache)
    U->>G: POST hold [112-F-14, 112-F-15]
    G->>I: verified token
    I->>D: UPDATE ... WHERE status='AVAILABLE' RETURNING
    D-->>I: 2 rows
    I-->>U: 201 hold h_77a, expires 10:14:31
    U->>O: POST order (hold h_77a)
    O->>D: seats HELD -> PAYMENT_PENDING (cannot expire)
    O->>P: authorise
    P-->>O: authorised (after 3-D Secure, 11 min)
    O->>D: PAYMENT_PENDING -> SOLD
    O->>P: capture
    O-->>U: CONFIRMED, tickets issued
```

1. **The buyer joins before the on-sale and is randomised with everyone else who did.**
2. **Polling the queue costs a Redis lookup,** never an inventory query.
3. **Admission issues a signed token,** which the gateway verifies with no database call.
4. **The map comes from a bitmap that may be a second stale,** and that is fine.
5. **The hold is one conditional update,** so two buyers cannot both win.
6. **Payment begins only after the seats are locked into PAYMENT_PENDING,** which survives an eleven minute 3-D Secure challenge.
7. **Money is captured only after the seats are SOLD.**

## 124.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| CDN edge | Static layout, WAF, micro-cache | Cache miss storm on a new URL | Pre-warm; content-hashed URLs |
| Waiting room | Holds the crowd cheaply and fairly | Becomes the bottleneck itself | Edge-hosted; O(1) status; replicated Redis |
| Admission controller | Sets the rate into Zone 2 | Fixed rate overloads a slow backend | Feedback from hold latency and payment errors |
| Access token | Proof of admission | Shared across bots | Bound to user and event; short expiry |
| Availability service | Seat map state for viewers | Inventory DB behind every viewer | Bitmaps from events; micro-cache |
| Inventory service | Holds and releases seats | Read-then-write double sales | Conditional update; lazy expiry |
| GA counter | Quantity-based inventory | Hot row | CHECK constraint; split counters if needed |
| Order saga | Checkout across payment | Charge without seat | Authorise, confirm, capture; void on failure |
| Outbox relay | Reliable step transitions | Lost messages on crash | Same transaction as state change |
| Expiry sweeper | Returns expired holds to the map | Down, so the map shows seats as held | Not needed for correctness |
| Reconciliation | Matches payments to orders | Silent drift | Scheduled; alerts on any mismatch |

## 124.9 Production Example

**Ticketmaster's 2022 presale for a major stadium tour** is the public reference for Section 124.1. The company stated publicly that demand and bot traffic far exceeded anything it had planned for, the presale was disrupted, and the general sale was cancelled; the episode led to a US Senate hearing in early 2023. Ticketmaster's own published descriptions of its approach emphasise the mechanisms in Section 124.5.6: **Verified Fan** pre-registration to separate humans from bots before the sale, a **Smart Queue** that randomises users who arrive before the on-sale time, and purchase limits per account.

**Cloudflare's Waiting Room** is documented in Cloudflare's engineering blog. It runs at the edge, keeps users in a queue page served without touching the origin, and admits them based on a configured number of total active users and new users per minute, which is the active-shopper control in Section 124.5.6. The posts describe the hard part as keeping an accurate global count across many edge locations, which they solve by aggregating per-location state rather than consulting a single central counter on every request.

**Queue-it**, a widely used commercial waiting room, documents the randomised pre-queue followed by FIFO, and the signed token handed to the origin on admission, which is the design in Section 124.5.6.

**AWS publishes a "Virtual Waiting Room on AWS" reference solution** that implements the watermark approach: users receive a position, a serving counter advances at a controlled rate, and an admitted user exchanges their position for a signed JWT that the protected site validates.

**Stripe's documentation on separate authorisation and capture** describes the payment primitive Section 124.5.8 depends on: place a hold on the card, capture later, or cancel the authorisation so the customer is never charged. Hotel and ticketing businesses are the classic users of this flow.

**PostgreSQL's `FOR UPDATE SKIP LOCKED`** was added in version 9.5 for exactly the "many workers claim distinct rows from one pool" problem, and it is the mechanism behind Section 124.5.7's best-available allocation.

## 124.10 Advantages

- **Zero double sales,** guaranteed by the database rather than by application timing.
- **The platform survives any crowd size,** because the crowd waits in Zone 1 and Zone 1 is cheap.
- **Unrelated events keep selling** during a mega on-sale, through isolation and bulkheads.
- **Buyers are never charged for seats they do not get,** because capture follows confirmation.
- **Fairness is defensible:** randomised early arrivals and one position per verified account.
- **Holds expire correctly even if background jobs fail,** because expiry is checked in the claim.
- **The admission rate adapts** to the real health of checkout and payment.

## 124.11 Limitations

- **Waiting is a poor experience,** however fair; forty minutes in a queue to find a sell-out angers people.
- **Bots adapt,** so anti-bot measures are an ongoing arms race rather than a solution.
- **The seat map is stale by seconds,** so users sometimes click seats already taken.
- **Popular seats still contend,** and best-available is the only real remedy.
- **Long payment holds take seats off sale** for up to fifteen minutes, slowing the sale for others.
- **A single home region per event** adds latency for distant buyers on holds.
- **Pre-registration excludes casual fans** who did not know to sign up.

## 124.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Virtual waiting room | Backend sees only what it can serve | Users wait; another system to run | The crowd hits the inventory directly |
| Randomised pre-queue | No reward for speed; smaller opening spike | Early arrivers lose a strict advantage | Bots and nearby users win the first second |
| Adaptive admission | Rate tracks real capacity | A control loop to tune | Fixed rate overloads a slow backend |
| Conditional update | Correct without locks held across requests | Losers retry | Double sales, or lock queues |
| Lazy expiry in the predicate | Sweeper failure is harmless | Slightly more complex query | Stranded inventory when the sweeper stalls |
| PAYMENT_PENDING that cannot expire | Nobody charged for a lost seat | Seats off sale during slow payments | Section 124.1's 640 charges |
| Authorise, confirm, capture | Failures cost a void, not a refund | Two payment calls instead of one | Refunds and chargebacks |
| Stale seat map | Millions of viewers cost almost nothing | 409s on click | Inventory DB behind every viewer |
| Split GA counter | More write concurrency | Slight unfairness near sell-out | One hot row limits throughput |
| One home region per event | No cross-region seat conflicts | Latency for distant buyers | Multi-leader conflicts on unique seats |

**The trade at the centre: you make most users wait, and see slightly stale data, so that the few who are buying get a correct and fast transaction.** Trying to give everyone immediate, fresh access is how Section 124.1 gave nobody any access at all.

## 124.13 Common Mistakes

- **Read-then-write holds,** which sell seats twice under concurrency.
- **Holds stored only in a cache** with a TTL, diverging from the database on failure.
- **Charging before confirming the seat,** so failures need refunds rather than voids.
- **Hold expiry that can fire mid-payment.**
- **Relying on a sweeper for correctness,** so a stalled job strands seats.
- **Building the seat map from the inventory database** on every request.
- **No waiting room,** or one that queries the database for each status check.
- **A fixed admission rate** chosen in advance and never adjusted to live health.
- **FIFO from the first millisecond,** rewarding bots and proximity.
- **Not telling the queue the event sold out.**
- **Shared pools and services** so one on-sale takes down every event.
- **No idempotency keys** on hold and order endpoints.
- **Relying on autoscaling** for a spike with a known start time.
- **No reconciliation** between payment provider records and orders.

## 124.14 Interview Questions

1. Three million users arrive for 50,000 seats. How do you decide how many to let in per second?
2. Two users click the same seat at the same moment. Show exactly how your design guarantees one wins.
3. A hold is eight minutes and a payment can take twelve. What happens, and how do you fix it?
4. Why authorise, confirm, and then capture, rather than charging first?
5. How do you make a waiting room fair against bots?
6. Why can the seat map be stale when the inventory cannot?
7. How do you implement general admission inventory, and what happens when the counter row gets hot?
8. How do you stop one huge on-sale from affecting every other event on the platform?
9. Your hold expiry job stops running. What breaks?
10. Would you run inventory multi-region active-active? Why or why not?
11. How do you know your system never charged anyone without issuing a ticket?

## 124.15 Production Best Practices

- **Put a waiting room in front of every high-demand on-sale,** hosted at the edge, with O(1) status checks.
- **Randomise pre-on-sale arrivals,** then FIFO.
- **Drive the admission rate from checkout health** and cap active shoppers, using Little's Law to size it.
- **Bind access tokens to user and event,** short-lived, verified without a database call.
- **Claim seats with one conditional statement;** all or nothing for multi-seat holds.
- **Check expiry lazily in the claim predicate;** use the sweeper only for display.
- **Offer best-available with `SKIP LOCKED`** to turn contention into parallelism.
- **Make PAYMENT_PENDING immune to expiry,** with its own longer deadline.
- **Authorise, confirm, capture; void on failure.**
- **Use an outbox and idempotent consumers** for every saga step, and idempotency keys on every API.
- **Serve the layout from a CDN and availability from bitmaps** with a micro-cache.
- **Isolate mega on-sales** and scale them on a schedule, not by autoscaling.
- **Reconcile payments against orders** hourly during on-sales.
- **Load test each mega on-sale** at twice the expected crowd, with bots and slow payments.

## 124.16 Summary

A ticket booking system sells a fixed set of unique seats to far more buyers than there are seats, at a moment chosen in advance and announced to everyone. Section 124.1's platform failed in four ways at once: the crowd overwhelmed the origin and took down every event, concurrent holds sold 1,870 seats twice, holds expired during slow payments and 640 people were charged for nothing, and bots took almost a third of the first show. Each failure came from applying the wrong set of rules to the wrong part of the system.

**The front of the system is a crowd problem.** The answer is a virtual waiting room at the edge that holds millions of users at the cost of a sorted-set entry and a status poll every twenty seconds, and admits them at the rate checkout can actually serve. That rate comes from a feedback loop on hold latency, payment errors, and active shoppers, not from a number chosen last week. Fairness is engineered: arrivals before the on-sale time are randomised so speed earns nothing, positions are one per verified account, and access tokens are bound to the user. When the event sells out, the queue is told at once.

**The back of the system is an inventory problem.** Holds are a single conditional update that moves a seat out of AVAILABLE only if it is still available, so the database guarantees exactly one winner and a loser receives a fast 409. Expiry is evaluated inside that predicate, so correctness never depends on a background job. Best-available allocation with `SKIP LOCKED` turns a herd of buyers contending for the front row into parallel claims on distinct seats, and general admission is a counter constrained by a CHECK so overselling is impossible at the storage level.

**The bridge between them is the checkout saga.** A seat entering payment moves to a state that cannot expire, the card is authorised before the seat is confirmed, and money is captured only after the seat is sold, so every failure path ends in a void the buyer never sees rather than a refund. An outbox and idempotency keys make each step survive crashes and retries, and reconciliation against the payment provider catches whatever the design missed. The seat map, meanwhile, is deliberately stale by a second or two, served as a static layout plus a small bitmap, because the hold is the arbiter and the map is only advice. The result is a system where most people wait and a few buy, and both groups are treated correctly.

## 124.17 Quick Revision Notes

- **Two systems, opposite rules:** the crowd (scale out, shed, be fair) and the inventory (never sell twice).
- **Admission rate = checkout capacity / conversion,** about 310 users per second here, independent of crowd size.
- **Little's Law:** active shoppers = admission rate x time in flow (~112,000 here).
- **Waiting room at the edge:** sorted set + watermark, O(1) status, never touches inventory.
- **Randomise the pre-queue, FIFO after.** Removes the reward for speed and shrinks the spike.
- **Adaptive admission:** back off fast on hold latency or payment errors, recover slowly.
- **Hold = one conditional UPDATE ... WHERE status = 'AVAILABLE' RETURNING.** Never read-then-write.
- **Lazy expiry in the predicate;** the sweeper is for display only.
- **Best available with `FOR UPDATE SKIP LOCKED`** turns contention into parallelism.
- **GA = counter with a CHECK constraint;** split into buckets if the row gets hot.
- **PAYMENT_PENDING cannot expire.** Authorise, confirm, capture. **Void, never refund.**
- **Outbox + idempotency keys + reconciliation** for the saga.
- **Seat map = static layout on CDN + availability bitmap** (6.5 KB per 52,000 seats) with a 1 s micro-cache. **The map is advice; the hold decides.**
- **Isolate mega on-sales; scale on schedule;** one home region per event's inventory.

## 124.18 Mini Quiz

1. Why does adding more application servers not solve the on-sale problem?
2. Two transactions run the conditional hold update on the same seat at once. What exactly happens?
3. Why put expiry inside the hold predicate rather than relying on a sweeper?
4. Why authorise the card before confirming the seat, and capture only after?
5. Why randomise users who arrive before the on-sale time instead of serving them in arrival order?
6. The availability bitmap says a seat is free, but the hold returns 409. Is this a bug?
7. Why give each mega event's inventory one home region instead of accepting holds everywhere?

**Answers**

1. Because the binding constraint is not the number of requests the front end can accept but the rate at which seats can be sold. Payment authorisations, inventory writes, and the number of seats themselves cap the platform at a few hundred orders per second, so more servers only allow more users to reach the inventory at once, where they contend for the same rows, mostly lose, and retry. The result is more load on the scarcest component with no more sales. A waiting room accepts that most users must wait, keeps them somewhere cheap, and admits them at the rate the inventory and payment path can serve, which makes the backend's load independent of the crowd's size.

2. The first transaction to reach the row takes a row lock, sets the status to HELD, and continues. The second blocks on that lock. When the first commits, PostgreSQL re-evaluates the second transaction's WHERE clause against the newly committed row version; the status is no longer AVAILABLE and the hold has not expired, so the predicate is false and the row is not updated. The second transaction's `RETURNING` produces fewer rows than requested, the application rolls back any seats it did claim, and the buyer receives a 409. If the first transaction had rolled back instead, the second would see AVAILABLE and succeed. Either way exactly one transaction moves the seat, which is the guarantee read-then-write could not provide.

3. Because a background job can stall, crash, fall behind, or be deployed with a bug, and if expiry depends on it, every seat whose hold expired during the stall stays HELD and cannot be sold, which strands inventory during the very minutes it is most valuable. With the condition `status = 'HELD' AND hold_expires_at < now()` inside the claim, an expired hold is treated as available at the exact moment another buyer wants the seat, regardless of whether anything has cleaned it up. The sweeper still runs, but only to return expired seats to the availability bitmap so the map looks right, which is a cosmetic job whose failure is harmless.

4. Because the order of operations decides what a failure costs. If the card is charged first and the seat confirmation then fails, the platform holds money for nothing and must issue a refund, which takes days, generates support contacts, and can become a chargeback. Authorising first reserves funds without moving them, so if seat confirmation fails the platform voids the authorisation and the buyer never sees a charge. Capturing only after the seats are SOLD means money moves only when the buyer definitely has tickets. Combined with a PAYMENT_PENDING state that cannot expire, this removes Section 124.1's charges-without-seats entirely, with reconciliation as the final check.

5. Because in strict arrival order, position is decided in the first few milliseconds after the on-sale time, and that contest is won by scripts sending requests continuously and by users with the lowest network latency to the data centre, not by real fans. It also rewards everyone for hammering the endpoint at exactly 10:00:00, which creates the largest spike of the day. Shuffling everyone who arrived during the pre-queue window gives each of them an equal chance, removes the value of speed, and lets people arrive calmly at any point before the start. After the on-sale time, arrival order is fair again, because arriving later is a choice rather than a reflex contest.

6. No, it is the design working. The bitmap is built asynchronously from inventory events and served with a short micro-cache, so it reflects the state of a second or two ago. In that interval another buyer claimed the seat. The hold's conditional update is the only authoritative check, and it correctly refused. The client should show which seats were unavailable and refresh the section. Making the map strongly consistent would require every viewer's request to read the inventory database, and with millions of viewers that is Section 124.1's outage. The correct design accepts a little staleness in advice in exchange for correctness in decisions.

7. Because a seat can only be sold once, and accepting holds in two regions means two leaders can each claim the same seat before they replicate to each other. Multi-leader conflict resolution (Chapter 45) works by picking a winner after the fact, which for a unique seat means telling one buyer that the seat they were promised is gone, possibly after they paid. Routing all holds for an event to a single home region with one writer means the database's normal isolation gives one winner immediately. Buyers far from that region pay one cross-region round trip per hold, which is acceptable for an action performed a few times per purchase, while the waiting room and seat map still run at the edge near every user.

## 124.19 Hands-on Exercise

**Part 1: reproduce the double sale.** Implement read-then-write holds in Spring Boot on PostgreSQL. Fire 200 concurrent requests for the same seat and count how many succeed.

**Part 2: fix it.** Replace the hold with the conditional `UPDATE ... RETURNING`. Repeat Part 1 and confirm exactly one success. Extend to two-seat holds with overlapping seats and confirm no buyer ends with half a pair.

**Part 3: strand inventory.** Implement expiry with a sweeper only, stop the sweeper, and show expired holds blocking sales. Add lazy expiry to the predicate and repeat.

**Part 4: best available.** Run 500 concurrent "best two in section 112" requests with plain `FOR UPDATE` and then with `SKIP LOCKED`. Compare throughput and p99 latency.

**Part 5: the payment race.** Use Stripe test mode (or a stub with configurable delay). Make payment take longer than the hold and show a charge without a seat. Implement PAYMENT_PENDING and authorise, confirm, capture, and show the failure path ends in a void.

**Part 6: build a waiting room.** Implement join, shuffle, watermark admission, and status in Redis. Simulate 500,000 queued users polling with jitter and measure Redis load. Add the adaptive admission loop and inject hold latency to watch the rate back off.

**Part 7: the seat map.** Serve availability from a Redis bitmap built from outbox events. Put a 1 second cache in front and measure origin requests under 100,000 simulated viewers.

**Part 8: reconcile.** Write a job comparing stub payment records against orders. Inject a crash between authorisation and confirmation and confirm the job finds and voids it.

## 124.20 Further Reading

- Ticketmaster's published descriptions of Verified Fan and Smart Queue, and public reporting and testimony on the 2022 presale disruption.
- Cloudflare blog posts on building Waiting Room on Workers and Durable Objects.
- Queue-it documentation on randomised pre-queues and token validation.
- AWS Solutions Library, "Virtual Waiting Room on AWS."
- Stripe documentation on placing a hold on a payment method (separate authorisation and capture).
- PostgreSQL documentation on `SELECT ... FOR UPDATE SKIP LOCKED` and on concurrency control for `UPDATE`.
- Chris Richardson, *Microservices Patterns*, on sagas and the transactional outbox.
- Chapter 8 for Little's Law and admission control, Chapter 13 for bulkheads, Chapter 16 for isolation, Chapter 20 for idempotency, Chapter 45 for multi-leader conflicts, Chapter 51 for distributed locks, Chapter 56 for the outbox, Chapter 57 for CQRS, Chapter 59 for sagas, Chapter 62 for rate limiting, Chapter 67 for JWT, Chapter 74 for server-sent events, Chapters 75 to 79 for estimation, Chapter 89 and Chapter 91 for the LLD of hotel and movie booking, and Chapter 121 for the payment gateway.

---

**Next chapter: Chapter 125, Online Multiplayer Game.** Where the hard constraint is not correctness under contention but time itself: matchmaking millions of players into fair matches, authoritative servers ticking sixty times a second, and the tricks that let a player with 80 milliseconds of latency still feel that every shot landed where they aimed.
