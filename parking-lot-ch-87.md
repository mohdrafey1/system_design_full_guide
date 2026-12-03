# Chapter 87: Parking Lot

## 87.1 Problem Statement

A shopping centre opens a new multi-storey car park: four levels, 640 spots, three entry gates and three exit gates. The software behind it is one Spring Boot service, written in a fortnight. Gate terminals call it to issue tickets, pay stations call it to price them, and a display board at the entrance shows how many spaces are free.

The first busy Saturday brings 1,100 entries in three hours. Four things go wrong.

**Two gates assign the same spot 37 times in one afternoon.** The code finds the first free spot, then marks it occupied, in two steps. When two cars arrive at two gates within the same few milliseconds, both gates read spot L2-047 as free, both print it on a ticket, and two drivers meet at one space.

**The display board says FULL while 46 spots are free on level 4.** The free count is an `int` field, incremented on exit and decremented on entry. Increments race and get lost, and an entry that fails after decrementing never puts the count back. By 3 p.m. the counter has drifted so far that the barrier refuses cars into a garage that is 93 percent occupied.

**Motorcycles are charged the van rate for nine days.** Pricing is a 300-line `calculateFee` method of nested `if` blocks. Adding EV charging inserts a new branch, the branch shadows the motorcycle case, and 1,900 tickets are overcharged before a customer complaint finds it.

**A lost ticket has no code path at all.** Attendants raise the barrier by hand, nothing is recorded, and the end-of-month reconciliation is short by an amount nobody can explain.

None of these is exotic. **Every one is a low-level design failure inside a box that the high-level diagram drew correctly**, which is the gap Chapter 3 described. The parking lot is the most common LLD interview question for exactly this reason: it is small enough to hold in your head, and it still contains entity modelling, polymorphism, pluggable policy, shared mutable state under concurrency, and a lifecycle with money attached.

## 87.2 Why This Problem Exists

**Spots are shared mutable state contested by independent actors.** Three entry gates are three concurrent writers to the same pool. Any design that reads, decides, and then writes in separate steps will double-assign under load, and load is exactly when it matters.

**Counts maintained separately from the data drift.** A counter that is updated alongside the real state is a second source of truth. Every bug, crash, or race that touches one and not the other makes them disagree, and nothing ever reconciles them.

**Pricing is the axis that changes most often.** Hourly rates, grace periods, daily caps, night rates, EV charging, event-day surcharges, validation from shops. If all of that lives in one method, every new rule is an edit to code that every other rule depends on.

**Vehicle and spot types tempt deep inheritance.** `Car extends Vehicle`, `Motorcycle extends Vehicle`, `CompactSpot extends Spot`: a hierarchy that adds classes without adding behaviour, and then makes compatibility rules awkward to express.

**And the physical world has edge cases software forgets:** lost tickets, a driver who pays and then sits in the queue for twenty minutes, a gate that loses network mid-transaction, a car that leaves without the barrier recording it.

## 87.3 Real World Analogy

A coat check at a theatre.

Hooks of different sizes line the wall: small ones for jackets, large ones for coats and bags. A guest hands over a coat, the attendant picks a hook, and the guest receives a numbered token. At the end of the night the token is exchanged for the coat and a small fee.

**Two attendants, one wall.** On a busy night both attendants glance at the wall, both see hook 47 empty, and both hang a coat on it. The fix is not "look more carefully". It is a rule that **taking a hook and removing it from the empty set is one action**: each attendant takes a token off a board of free tokens, and a token cannot be taken twice. That is Section 87.5.6.

**The chalkboard count.** Someone keeps a chalk tally of free hooks by the door, adding and subtracting as coats come and go. After a busy night it is wrong, because somebody forgot to update it once. The reliable answer is to count the free tokens on the board. **Derive the number from the state; do not maintain it beside the state.**

**Sizes.** A jacket can go on a large hook if the small ones run out, but a coat cannot go on a small hook. The attendant prefers the smallest hook that fits so the large ones stay available for coats. That is the compatibility rule and the allocation strategy in Section 87.5.4.

**The lost token.** The theatre has a written policy: describe the coat, show ID, pay a fixed fee, and the attendant writes it in the book. A coat check without that rule ends up with attendants improvising, which is the barrier raised by hand in Section 87.1.

## 87.4 Simple Explanation

**A parking lot system issues a ticket when a vehicle enters, assigns it a compatible spot, prices the stay when it leaves, takes payment, and frees the spot.**

The design has five moving parts, and each one sits on an axis of change:

```
ALLOCATION    which free spot does this vehicle get?     -> Strategy
PRICING       how much does this stay cost?              -> Strategy + Decorator
CONCURRENCY   two gates, one spot                        -> atomic claim
LIFECYCLE     ACTIVE -> PAID -> CLOSED (or LOST)         -> state on the ticket
EVENTS        displays and audit react to changes        -> Observer
```

**The core entities, each with a one-sentence job:**

| Entity | Responsibility |
|---|---|
| `Vehicle` | Identifies a vehicle by plate and says which spot types it fits |
| `Spot` | An immutable description of one physical space |
| `ParkingLevel` | Owns which spots on one floor are free, and hands them out atomically |
| `ParkingLot` | Holds the levels and answers availability |
| `SpotAllocationStrategy` | Chooses a spot for a vehicle |
| `Ticket` | Records one stay and enforces its lifecycle |
| `FeePolicy` | Prices a stay |
| `ParkingService` | Coordinates entry, payment, and exit |

**And the two rules that would have prevented every failure in Section 87.1:**

```
1. CLAIMING A SPOT IS ONE ATOMIC OPERATION.
   Never "find a free spot" then "mark it taken" as two steps.

2. AVAILABILITY IS DERIVED, NEVER MAINTAINED.
   The free count is the size of the free set, not a counter
   kept beside it.
```

## 87.5 Technical Deep Dive

### 87.5.1 Clarifying the requirements

In an interview, the first five minutes decide the next forty. Ask, then write the answers down where both of you can see them.

| Question | Answer assumed here | Why it changes the design |
|---|---|---|
| Single lot or many? | One lot, several levels; multi-lot as an extension | Multi-lot adds a lot identifier everywhere and moves allocation server-side |
| Which vehicle types? | Motorcycle, car, EV car, van | Drives the compatibility table |
| Which spot types? | Motorcycle, compact, large, EV charging | Same |
| Can a small vehicle use a larger spot? | Yes, as a fallback | Allocation needs an ordered preference list |
| Can a large vehicle span several spots? | No (extension at the end) | Spanning turns allocation into a contiguous-range search |
| Ticket or licence plate recognition? | Paper or QR ticket; ANPR as an extension | ANPR makes the plate the key instead of a ticket id |
| How is it priced? | Per started hour by vehicle type, 15 free minutes, daily cap, EV energy charged per kWh | The pricing design has to compose these |
| Where is payment taken? | Pay stations and at the exit gate | Paid tickets need an exit window |
| Lost ticket? | Fixed lost-ticket fee, recorded | Needs its own lifecycle state |
| Concurrent gates? | Three entry, three exit, possibly separate instances of the service | Makes concurrency a first-class requirement |

**Non-functional requirements** are modest in volume and strict in correctness:

```
Throughput:   a few entries per second at peak; trivially small
Latency:      gate decision under 300 ms (a driver is waiting at a barrier)
Correctness:  ZERO double assignments; availability exact
Availability: a gate must still open if the central service is down
              (fail-safe: issue an unassigned ticket, reconcile later)
Audit:        every ticket, payment, and manual barrier raise recorded
```

**Out of scope**, said explicitly: reservations in advance, monthly permits, dynamic pricing by demand, and the payment provider's internals. Saying what you will not build is part of the requirements, and Chapter 5 explains why.

### 87.5.2 Finding the entities

Apply Chapter 3's procedure. Write the behaviour as sentences:

```
A vehicle arrives at an entry gate.
  The system finds a free spot the vehicle fits, preferring the closest
  and smallest suitable one, and issues a ticket naming that spot.
A driver pays at a pay station or at the exit.
  The system prices the stay from entry time, vehicle type, and energy used.
A vehicle reaches an exit gate.
  The system checks the ticket is paid (or takes payment), opens the
  barrier, and frees the spot.
Display boards show free spots per level and type.
```

Nouns: vehicle, gate, spot, level, lot, ticket, payment, fee, display. Verbs: find, issue, price, pay, open, free, show.

| Candidate | Keep? | Reason |
|---|---|---|
| `Vehicle` | Yes, as a record | Plate and type; no behaviour beyond that |
| `Car`, `Motorcycle` subclasses | **No** | No behaviour differs; an enum carries the only real difference |
| `Spot` | Yes, immutable | Id, level, type, distance. Its free or taken status is not stored on it |
| `ParkingLevel` | Yes | Owns the free set for one floor; the unit of atomic claiming |
| `ParkingLot` | Yes | Holds levels and computes availability |
| `Gate` | As an id only | Gates are hardware clients of the service, not domain objects |
| `Ticket` | Yes | Owns the stay's lifecycle and payment state |
| `FeePolicy` | Yes, interface | Pricing is the most volatile axis |
| `SpotAllocationStrategy` | Yes, interface | Operators change allocation rules (close level 4 at night) |
| `ParkingManager` | **No** | Says nothing. `ParkingService` coordinates, and says so |
| `DisplayBoard` | Yes, as a listener | Reacts to events; never owns state |

**The decision worth defending is the missing subclasses.** Chapter 80 covers inheritance versus composition properly. Here the test is simple: does `Car` do anything `Motorcycle` does not? It does not. The only difference is which spots it fits, and that is data. An enum with a compatibility list expresses it in one place, and adding a vehicle type is one constant rather than a class plus edits to every `instanceof` check.

### 87.5.3 The class design

```mermaid
classDiagram
    class ParkingService {
        +enter(Vehicle, String gateId) Ticket
        +quote(String ticketId) BigDecimal
        +pay(String ticketId, PaymentMethod, String key) Ticket
        +exit(String ticketId, String gateId) ExitDecision
        +reportLost(String plate) Ticket
    }
    class ParkingLot {
        -List levels
        +levels() List
        +availability() Map
    }
    class ParkingLevel {
        -int number
        -EnumMap free
        +claim(SpotType) Optional
        +release(Spot)
        +freeCount(SpotType) int
    }
    class Spot {
        +String id
        +int level
        +SpotType type
        +int distanceMetres
    }
    class Vehicle {
        +String plate
        +VehicleType type
    }
    class Ticket {
        -TicketStatus status
        -Instant entryAt
        -BigDecimal amountPaid
        +markPaid(BigDecimal, Instant)
        +close(Instant)
        +markLost()
    }
    class SpotAllocationStrategy {
        <<interface>>
        +allocate(VehicleType, List) Optional
    }
    class FeePolicy {
        <<interface>>
        +fee(PricingContext) BigDecimal
    }
    class HourlyRate
    class GracePeriod
    class DailyCap
    class EnergyCharge
    class TicketRepository {
        <<interface>>
    }

    ParkingService --> ParkingLot
    ParkingService --> SpotAllocationStrategy
    ParkingService --> FeePolicy
    ParkingService --> TicketRepository
    ParkingLot "1" *-- "many" ParkingLevel
    ParkingLevel "1" *-- "many" Spot
    Ticket --> Vehicle
    Ticket --> Spot
    NearestFirstStrategy ..|> SpotAllocationStrategy
    HourlyRate ..|> FeePolicy
    GracePeriod ..|> FeePolicy
    DailyCap ..|> FeePolicy
    EnergyCharge ..|> FeePolicy
    GracePeriod o-- FeePolicy : wraps
    DailyCap o-- FeePolicy : wraps
    EnergyCharge o-- FeePolicy : wraps
```

```
                         ParkingService
           (coordinates entry, payment, exit; holds no mutable state)
            |              |               |                 |
            v              v               v                 v
       ParkingLot   SpotAllocation     FeePolicy      TicketRepository
            |        Strategy <<if>>   <<interface>>     <<interface>>
            |            ^                 ^
     1..* ParkingLevel   |                 |
            |      NearestFirst     HourlyRate (base)
            |      LevelFill        GracePeriod  --wraps--> FeePolicy
     1..* Spot  (immutable)         DailyCap     --wraps--> FeePolicy
                                    EnergyCharge --wraps--> FeePolicy

  Ticket ---> Vehicle (plate, VehicleType)
         ---> Spot
         status: ACTIVE -> PAID -> CLOSED, or ACTIVE -> LOST -> PAID -> CLOSED

  Free/taken status lives ONLY in ParkingLevel's free sets.
  Spot has no status field, so there is nothing to drift.
```

Chapter 86 covers class diagram notation. Two relationships carry the design: **composition** (a lot owns its levels, a level owns its spots, and they share a lifetime) and **the decorator wrapping** on `FeePolicy`, where each rule holds another `FeePolicy` and the chain is assembled in configuration.

### 87.5.4 Vehicles, spots, and compatibility

```java
public enum SpotType { MOTORCYCLE, COMPACT, LARGE, EV }

public enum VehicleType {
    // Order within each list is preference: smallest suitable spot first,
    // so large spots stay free for the vehicles that actually need them.
    MOTORCYCLE(SpotType.MOTORCYCLE, SpotType.COMPACT, SpotType.LARGE),
    CAR(SpotType.COMPACT, SpotType.LARGE),
    EV_CAR(SpotType.EV, SpotType.COMPACT, SpotType.LARGE),
    VAN(SpotType.LARGE);

    private final List<SpotType> fits;

    VehicleType(SpotType... fits) { this.fits = List.of(fits); }

    public List<SpotType> fitsInPreferenceOrder() { return fits; }
}

public record Vehicle(String plate, VehicleType type) {
    public Vehicle {
        Objects.requireNonNull(type, "type");
        plate = plate.replaceAll("\\s", "").toUpperCase(Locale.ROOT);
        if (plate.isEmpty()) throw new IllegalArgumentException("plate");
    }
}

public record Spot(String id, int level, SpotType type, int distanceMetres)
        implements Comparable<Spot> {

    private static final Comparator<Spot> ORDER =
        Comparator.comparingInt(Spot::distanceMetres).thenComparing(Spot::id);

    // Natural order is "closest to the lifts first". The free sets in
    // ParkingLevel rely on this, so pollFirst() returns the best spot.
    @Override public int compareTo(Spot other) { return ORDER.compare(this, other); }
}
```

**Three small decisions here matter.**

`Spot` is a record and has no `status` field. In Section 87.1 the spot had a `boolean occupied` and the level also had a count, and the two disagreed. **One fact, one owner:** whether a spot is free is owned by the level's free set and nowhere else.

The plate is normalised in the record's constructor, so `"KA 01 AB 1234"` and `"ka01ab1234"` are the same vehicle everywhere. That matters for the duplicate-entry check in Section 87.5.6.

The compatibility list is ordered. An EV prefers a charging bay, then a compact, then a large spot. **Preference order is a business rule, and it lives in exactly one place.**

### 87.5.5 Allocation: a strategy over the right data structure

The question "which free spot is closest?" is asked on every entry. A list scanned each time is O(n) and invites the find-then-mark race. **A sorted concurrent set answers it in O(log n) and removes the spot in the same operation.**

```java
public final class ParkingLevel {

    private final int number;
    // Filled in the constructor and never replaced, so the map itself is
    // safely published. The SETS inside it are the concurrent part.
    private final Map<SpotType, ConcurrentSkipListSet<Spot>> free =
        new EnumMap<>(SpotType.class);
    private final Map<String, Spot> byId;

    public ParkingLevel(int number, Collection<Spot> spots) {
        this.number = number;
        for (SpotType t : SpotType.values()) free.put(t, new ConcurrentSkipListSet<>());
        spots.forEach(s -> free.get(s.type()).add(s));
        this.byId = spots.stream()
            .collect(Collectors.toUnmodifiableMap(Spot::id, s -> s));
    }

    /**
     * Atomically removes and returns the best free spot of this type.
     * pollFirst() on ConcurrentSkipListSet is a single atomic operation:
     * two threads can never receive the same spot.
     */
    public Optional<Spot> claim(SpotType type) {
        return Optional.ofNullable(free.get(type).pollFirst());
    }

    public void release(Spot spot) {
        if (!byId.containsKey(spot.id())) {
            throw new IllegalArgumentException(spot.id() + " is not on level " + number);
        }
        if (!free.get(spot.type()).add(spot)) {
            // Releasing an already-free spot means a lifecycle bug upstream.
            // Fail loudly rather than silently "fixing" it.
            throw new IllegalStateException("Double release of " + spot.id());
        }
    }

    /** Derived from the set, so it cannot drift. size() is O(n) but n is a few hundred. */
    public int freeCount(SpotType type) { return free.get(type).size(); }

    public Optional<Spot> spot(String id) { return Optional.ofNullable(byId.get(id)); }

    public int number() { return number; }
}
```

**`ConcurrentSkipListSet.size()` walks the set** and is a moment-in-time estimate under concurrent modification. For a display board with a few hundred spots per level that is microseconds and perfectly adequate. What it can never do is drift, because there is no second number to disagree with.

The strategy decides the search order; the level guarantees atomicity.

```java
public interface SpotAllocationStrategy {
    Optional<Spot> allocate(VehicleType vehicle, List<ParkingLevel> levels);
}

/** Smallest suitable type first, then the lowest level, then the closest spot. */
@Component
public class NearestFirstStrategy implements SpotAllocationStrategy {

    @Override
    public Optional<Spot> allocate(VehicleType vehicle, List<ParkingLevel> levels) {
        for (SpotType type : vehicle.fitsInPreferenceOrder()) {
            for (ParkingLevel level : levels) {          // levels sorted by preference
                Optional<Spot> spot = level.claim(type);
                if (spot.isPresent()) return spot;
            }
        }
        return Optional.empty();
    }
}

/** Fill levels bottom-up and keep the top level closed at night to save lighting. */
public class LevelFillStrategy implements SpotAllocationStrategy {

    private final Predicate<ParkingLevel> open;

    public LevelFillStrategy(Predicate<ParkingLevel> open) { this.open = open; }

    @Override
    public Optional<Spot> allocate(VehicleType vehicle, List<ParkingLevel> levels) {
        for (ParkingLevel level : levels) {
            if (!open.test(level)) continue;
            for (SpotType type : vehicle.fitsInPreferenceOrder()) {
                Optional<Spot> spot = level.claim(type);
                if (spot.isPresent()) return spot;
            }
        }
        return Optional.empty();
    }
}
```

**Notice the two loops are nested in opposite orders.** `NearestFirstStrategy` asks "smallest suitable type anywhere, then larger types", which protects large spots. `LevelFillStrategy` asks "anything on level 1, then level 2", which concentrates cars. Both are reasonable, operators genuinely switch between them, and that is exactly why allocation is a Strategy (Chapter 83) rather than a method on `ParkingLot`. Swapping them changes no other class.

### 87.5.6 Concurrency: the double-assignment race

This is the part of the question interviewers actually probe. The broken version from Section 87.1:

```java
// BROKEN. Two gates run this concurrently and both get L2-047.
Spot spot = spots.stream()
    .filter(s -> !s.isOccupied() && s.fits(vehicle))
    .findFirst()
    .orElseThrow(LotFullException::new);
// <-- a second thread can be exactly here, holding the same spot
spot.setOccupied(true);
```

**Check-then-act on shared state is the bug,** and it has the same shape whether the state is a Java object, a database row, or a Redis key. There are three correct fixes, depending on where the state lives.

**Option 1: a single process owns the state in memory.** The `pollFirst()` claim above. The check and the act are one atomic operation inside the data structure, so there is nothing to race. This is correct when exactly one instance of the service owns the lot, which for a single garage is often the honest deployment.

**Option 2: `synchronized` around find and mark.** Also correct in one process, and simpler to explain. It serialises every claim on the whole lot, which at a few entries per second costs nothing. **In an interview, say that this is fine at this scale** and then say why you would still prefer the per-type concurrent set: no lock to forget, and no lock held across code that might later grow a network call.

**Option 3: several service instances share a database.** In-memory atomicity is now meaningless, because each instance has its own memory. The claim must be atomic in the database.

```sql
-- One statement claims the best free spot. Concurrent gates each get
-- a different row: SKIP LOCKED makes a second transaction skip a row
-- the first has locked instead of waiting for it.
UPDATE spot
SET    status = 'OCCUPIED', ticket_id = :ticketId, updated_at = now()
WHERE  id = (
    SELECT id
    FROM   spot
    WHERE  lot_id = :lotId
    AND    spot_type = :spotType
    AND    status = 'FREE'
    ORDER  BY level_no, distance_m
    LIMIT  1
    FOR UPDATE SKIP LOCKED
)
RETURNING id, level_no;
```

**Why `SKIP LOCKED` and not plain `FOR UPDATE`.** With plain `FOR UPDATE`, the second gate's subquery finds the same best row and blocks on its lock. When the first gate commits, PostgreSQL re-checks the row under READ COMMITTED, sees `status = 'OCCUPIED'`, and drops it, and because the `LIMIT 1` was already applied the statement can return no row at all even though other spots are free. The gate reports "lot full" for a garage with free spaces. `SKIP LOCKED` sends the second transaction straight to the next unlocked row, which is the behaviour you want for allocating interchangeable items. Chapter 16 covers the isolation levels behind this, and Chapter 124 meets the same problem at much larger scale with ticket seats.

```java
@Repository
public class JdbcSpotClaimRepository implements SpotClaimRepository {

    private final NamedParameterJdbcTemplate jdbc;

    public JdbcSpotClaimRepository(NamedParameterJdbcTemplate jdbc) { this.jdbc = jdbc; }

    @Override
    public Optional<ClaimedSpot> claim(long lotId, SpotType type, String ticketId) {
        List<ClaimedSpot> rows = jdbc.query("""
            UPDATE spot SET status = 'OCCUPIED', ticket_id = :ticketId, updated_at = now()
            WHERE id = (SELECT id FROM spot
                        WHERE lot_id = :lotId AND spot_type = :type AND status = 'FREE'
                        ORDER BY level_no, distance_m
                        LIMIT 1
                        FOR UPDATE SKIP LOCKED)
            RETURNING id, level_no
            """,
            Map.of("lotId", lotId, "type", type.name(), "ticketId", ticketId),
            (rs, i) -> new ClaimedSpot(rs.getString("id"), rs.getInt("level_no"), type));
        return rows.stream().findFirst();
    }
}
```

**Two more races hide in the same flow.**

**The double tap.** A gate terminal times out waiting for the service and retries the entry request. Without protection, the same car gets two tickets and two spots. **The fix is idempotency at the data layer** (Chapter 20): one active ticket per plate, enforced by the database rather than by a check in Java.

```sql
CREATE UNIQUE INDEX one_active_ticket_per_plate
    ON ticket (lot_id, plate)
    WHERE status IN ('ACTIVE', 'PAID', 'LOST');
```

A retried entry hits the unique index, the service catches the violation, and returns the existing ticket. The terminal prints the same ticket twice, which is harmless.

**Release racing with claim.** Exit frees a spot at the same moment an entry claims one. With a concurrent set or a single `UPDATE`, both are atomic operations on different elements or rows, so there is no interleaving that corrupts state. **The general principle: make every state change a single atomic operation on the owner of that state, and most races disappear without a lock in sight.** When you genuinely need to coordinate across services rather than within one database, that is Chapter 51's distributed locks, and it is not needed here.

### 87.5.7 Pricing: Strategy plus Decorator

The 300-line `calculateFee` in Section 87.1 mixed five rules. Pull them apart and each one is a few lines:

```
base:      price per started hour, by vehicle type
grace:     the first 15 minutes are free
cap:       never more than the daily maximum per 24 hours
energy:    EV charging billed per kWh, always
```

Each rule either computes a price or adjusts the price of something it wraps. **That is the Decorator pattern** (Chapter 84): every rule implements the same interface and holds another instance of it.

```java
public record PricingContext(VehicleType vehicle, Duration parked, BigDecimal energyKwh) {
    public PricingContext withParked(Duration d) {
        return new PricingContext(vehicle, d, energyKwh);
    }
}

public interface FeePolicy {
    BigDecimal fee(PricingContext ctx);
}

/** The base rule. Every vehicle type must have a rate, checked at startup. */
public final class HourlyRate implements FeePolicy {

    private final Map<VehicleType, BigDecimal> perHour;

    public HourlyRate(Map<VehicleType, BigDecimal> perHour) {
        EnumSet<VehicleType> missing = EnumSet.allOf(VehicleType.class);
        missing.removeAll(perHour.keySet());
        if (!missing.isEmpty()) {
            // Section 87.1's motorcycle bug was a missing case falling through
            // to the wrong branch. Here a missing rate refuses to start.
            throw new IllegalArgumentException("No hourly rate for " + missing);
        }
        this.perHour = new EnumMap<>(perHour);
    }

    @Override
    public BigDecimal fee(PricingContext ctx) {
        long minutes = ctx.parked().toMinutes();
        long startedHours = Math.max(1, (minutes + 59) / 60);   // round UP
        return perHour.get(ctx.vehicle()).multiply(BigDecimal.valueOf(startedHours));
    }
}

public final class GracePeriod implements FeePolicy {
    private final FeePolicy inner;
    private final Duration grace;

    public GracePeriod(FeePolicy inner, Duration grace) { this.inner = inner; this.grace = grace; }

    @Override
    public BigDecimal fee(PricingContext ctx) {
        return ctx.parked().compareTo(grace) <= 0 ? BigDecimal.ZERO : inner.fee(ctx);
    }
}

/** Charges whole days at the cap, then the inner policy for the remainder, capped. */
public final class DailyCap implements FeePolicy {
    private final FeePolicy inner;
    private final BigDecimal cap;

    public DailyCap(FeePolicy inner, BigDecimal cap) { this.inner = inner; this.cap = cap; }

    @Override
    public BigDecimal fee(PricingContext ctx) {
        long days = ctx.parked().toDays();
        Duration remainder = ctx.parked().minusDays(days);
        BigDecimal fullDays = cap.multiply(BigDecimal.valueOf(days));
        BigDecimal partial = remainder.isZero()
            ? BigDecimal.ZERO
            : inner.fee(ctx.withParked(remainder)).min(cap);
        return fullDays.add(partial);
    }
}

public final class EnergyCharge implements FeePolicy {
    private final FeePolicy inner;
    private final BigDecimal perKwh;

    public EnergyCharge(FeePolicy inner, BigDecimal perKwh) { this.inner = inner; this.perKwh = perKwh; }

    @Override
    public BigDecimal fee(PricingContext ctx) {
        BigDecimal energy = ctx.energyKwh().multiply(perKwh).setScale(2, RoundingMode.HALF_UP);
        return inner.fee(ctx).add(energy);
    }
}
```

The chain is assembled in one place:

```java
@Configuration
public class PricingConfig {

    @Bean
    public FeePolicy feePolicy() {
        FeePolicy base = new HourlyRate(Map.of(
            VehicleType.MOTORCYCLE, new BigDecimal("20.00"),
            VehicleType.CAR,        new BigDecimal("40.00"),
            VehicleType.EV_CAR,     new BigDecimal("40.00"),
            VehicleType.VAN,        new BigDecimal("80.00")));

        // Order is semantics. EnergyCharge is OUTERMOST, so a driver who
        // charges for ten minutes pays for the energy even inside the grace
        // period. Put GracePeriod outermost and that energy is free.
        return new EnergyCharge(
                   new GracePeriod(
                       new DailyCap(base, new BigDecimal("400.00")),
                       Duration.ofMinutes(15)),
                   new BigDecimal("18.00"));
    }
}
```

**Decorator order is a business decision written as code,** and it deserves a comment and a test for each ordering question a product manager might ask. Money is `BigDecimal`, never `double`: `0.1 + 0.2` is not `0.3` in binary floating point, and a fee calculator that is off by a fraction of a cent on every ticket produces exactly the unexplained reconciliation gap in Section 87.1.

**Adding a night rate, a shop validation discount, or an event-day surcharge** is now one new class and one line in `PricingConfig`. No existing rule changes, which is Chapter 81's open/closed principle earning its keep rather than being recited.

### 87.5.8 The ticket lifecycle

```mermaid
stateDiagram-v2
    [*] --> ACTIVE: vehicle enters
    ACTIVE --> PAID: payment taken
    ACTIVE --> LOST: driver reports lost ticket
    LOST --> PAID: lost-ticket fee taken
    PAID --> CLOSED: exits within the exit window
    PAID --> PAID: overstays window, pays the difference
    CLOSED --> [*]
```

```
ACTIVE --pay--> PAID --exit within 15 min--> CLOSED
   |              |
   |              +--exit after the window--> owes the extra time, pays again (still PAID)
   |
   +--report lost--> LOST --pay lost fee--> PAID
```

```java
public final class Ticket {

    private final String id;
    private final Vehicle vehicle;
    private final String spotId;
    private final Instant entryAt;

    private TicketStatus status = TicketStatus.ACTIVE;
    private BigDecimal amountPaid = BigDecimal.ZERO;
    private Instant lastPaidAt;
    private Instant exitAt;

    private Ticket(String id, Vehicle vehicle, String spotId, Instant entryAt) {
        this.id = id; this.vehicle = vehicle; this.spotId = spotId; this.entryAt = entryAt;
    }

    public static Ticket issue(String id, Vehicle vehicle, Spot spot, Instant now) {
        return new Ticket(id, vehicle, spot.id(), now);
    }

    /** What the driver owes right now, given everything already paid. */
    public BigDecimal amountDue(FeePolicy pricing, BigDecimal energyKwh,
                                Instant now, Duration exitWindow, BigDecimal lostFee) {
        if (status == TicketStatus.CLOSED) return BigDecimal.ZERO;
        if (status == TicketStatus.PAID && !now.isAfter(lastPaidAt.plus(exitWindow))) {
            return BigDecimal.ZERO;
        }
        BigDecimal total = pricing.fee(new PricingContext(
            vehicle.type(), Duration.between(entryAt, now), energyKwh));
        if (status == TicketStatus.LOST) total = total.max(lostFee);
        return total.subtract(amountPaid).max(BigDecimal.ZERO);
    }

    public void markPaid(BigDecimal amount, Instant now) {
        require(status == TicketStatus.ACTIVE || status == TicketStatus.LOST
                || status == TicketStatus.PAID, "pay");
        amountPaid = amountPaid.add(amount);
        lastPaidAt = now;
        status = TicketStatus.PAID;
    }

    public void markLost() {
        require(status == TicketStatus.ACTIVE, "report lost");
        status = TicketStatus.LOST;
    }

    public void close(Instant now) {
        require(status == TicketStatus.PAID, "close");
        exitAt = now;
        status = TicketStatus.CLOSED;
    }

    private void require(boolean ok, String action) {
        if (!ok) throw new IllegalTicketTransitionException(id, status, action);
    }

    // accessors (id(), spotId(), status()) omitted
}
```

**The ticket enforces its own transitions.** Nobody outside can set `status`, so a closed ticket cannot be paid again and an unpaid ticket cannot be closed, no matter which service method is buggy. This is encapsulation in Chapter 80's sense: not getters and setters, but **an object that refuses to enter an invalid state**.

**`amountDue` handles the overstay without a special case.** It recomputes the full fee from entry to now and subtracts what was paid. A driver who paid at 14:00 and reaches the barrier at 14:40, beyond a fifteen-minute window, owes exactly the extra started hours, and the same code covers the first payment and the top-up.

**The lost ticket is a state, not an attendant's judgment.** The service looks up the active ticket by plate (the unique index guarantees there is at most one), marks it lost, and prices it at the larger of the lost-ticket fee and the real fee. Every manual raise of the barrier in Section 87.1 becomes an audited transition.

### 87.5.9 Putting it together

`ParkingService` is the facade (Chapter 84) that gate terminals and pay stations call. It coordinates and holds no mutable state of its own, so as a Spring singleton shared by every request thread it is safe by construction, which is Chapter 3's Section 3.5.6 rule.

```java
@Service
public class ParkingService {

    private final ParkingLot lot;
    private final SpotAllocationStrategy allocator;
    private final FeePolicy pricing;
    private final TicketRepository tickets;
    private final PaymentGateway payments;
    private final ApplicationEventPublisher events;
    private final TicketIdGenerator ids;
    private final Clock clock;
    private final ParkingProperties props;

    public ParkingService(ParkingLot lot, SpotAllocationStrategy allocator, FeePolicy pricing,
                          TicketRepository tickets, PaymentGateway payments,
                          ApplicationEventPublisher events, TicketIdGenerator ids,
                          Clock clock, ParkingProperties props) {
        this.lot = lot; this.allocator = allocator; this.pricing = pricing;
        this.tickets = tickets; this.payments = payments; this.events = events;
        this.ids = ids; this.clock = clock; this.props = props;
    }

    public Ticket enter(Vehicle vehicle, String gateId) {
        Optional<Ticket> existing = tickets.findOpenByPlate(vehicle.plate());
        if (existing.isPresent()) return existing.get();     // gate retry: same ticket

        Spot spot = allocator.allocate(vehicle.type(), lot.levels())
            .orElseThrow(() -> new LotFullException(vehicle.type()));
        try {
            Ticket ticket = Ticket.issue(ids.next(), vehicle, spot, clock.instant());
            tickets.save(ticket);                      // unique index is the real guard
            events.publishEvent(new SpotClaimed(spot, ticket.id(), gateId));
            return ticket;
        } catch (DuplicateKeyException race) {
            lot.release(spot);                         // compensate: give the spot back
            return tickets.findOpenByPlate(vehicle.plate()).orElseThrow();
        } catch (RuntimeException e) {
            lot.release(spot);
            throw e;
        }
    }

    public BigDecimal quote(String ticketId) {
        Ticket t = tickets.get(ticketId);
        return t.amountDue(pricing, energyFor(t), clock.instant(),
                           props.exitWindow(), props.lostTicketFee());
    }

    public Ticket pay(String ticketId, PaymentMethod method, String idempotencyKey) {
        Ticket t = tickets.get(ticketId);
        BigDecimal due = quote(ticketId);
        if (due.signum() == 0) return t;
        payments.charge(method, due, idempotencyKey);    // Chapter 20: retry-safe
        t.markPaid(due, clock.instant());
        return tickets.save(t);
    }

    public ExitDecision exit(String ticketId, String gateId) {
        Ticket t = tickets.get(ticketId);
        BigDecimal due = quote(ticketId);
        if (due.signum() > 0) return ExitDecision.payFirst(due);

        t.close(clock.instant());
        tickets.save(t);
        Spot spot = lot.spot(t.spotId()).orElseThrow();
        lot.release(spot);
        events.publishEvent(new SpotReleased(spot, t.id(), gateId));
        return ExitDecision.open();
    }

    private BigDecimal energyFor(Ticket t) { /* from the charger integration */ return BigDecimal.ZERO; }
}
```

**`Clock` is injected** rather than calling `Instant.now()`. Every pricing test then sets the time explicitly, and "a driver who stays 24 hours and 1 minute" is a one-line test instead of a day-long wait. Chapter 85 covers why constructor injection makes this possible.

**The compensating release** in `enter` matters. Once a spot is claimed, every failure path must give it back, or the lot leaks capacity one exception at a time, which is the drift from Section 87.1 by a different route.

**The display board is an Observer** (Chapter 83). It listens for `SpotClaimed` and `SpotReleased` and re-reads the derived counts; it never keeps its own tally.

```java
@Component
public class EntranceDisplay {

    private final ParkingLot lot;
    private final DisplayDriver driver;

    public EntranceDisplay(ParkingLot lot, DisplayDriver driver) {
        this.lot = lot; this.driver = driver;
    }

    @EventListener({SpotClaimed.class, SpotReleased.class})
    public void refresh() {
        // Re-derive from the source of truth on every change. Never
        // increment or decrement a number of our own.
        driver.show(lot.availability());
    }
}
```

### 87.5.10 Persistence

```sql
CREATE TABLE spot (
    id          text PRIMARY KEY,                    -- 'L2-047'
    lot_id      bigint      NOT NULL,
    level_no    int         NOT NULL,
    spot_type   text        NOT NULL,
    distance_m  int         NOT NULL,
    status      text        NOT NULL DEFAULT 'FREE', -- FREE | OCCUPIED | OUT_OF_SERVICE
    ticket_id   text,
    updated_at  timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX spot_free_idx
    ON spot (lot_id, spot_type, level_no, distance_m)
    WHERE status = 'FREE';                            -- partial index: only free rows

CREATE TABLE ticket (
    id           text PRIMARY KEY,
    lot_id       bigint        NOT NULL,
    plate        text          NOT NULL,
    vehicle_type text          NOT NULL,
    spot_id      text          NOT NULL REFERENCES spot(id),
    status       text          NOT NULL,              -- ACTIVE | LOST | PAID | CLOSED
    entry_at     timestamptz   NOT NULL,
    amount_paid  numeric(10,2) NOT NULL DEFAULT 0,
    last_paid_at timestamptz,
    exit_at      timestamptz,
    version      bigint        NOT NULL DEFAULT 0     -- optimistic locking
);
CREATE UNIQUE INDEX one_active_ticket_per_plate
    ON ticket (lot_id, plate) WHERE status IN ('ACTIVE', 'PAID', 'LOST');

CREATE TABLE payment (
    id              bigserial PRIMARY KEY,
    ticket_id       text          NOT NULL REFERENCES ticket(id),
    amount          numeric(10,2) NOT NULL,
    idempotency_key text          NOT NULL UNIQUE,
    provider_ref    text,
    paid_at         timestamptz   NOT NULL
);
```

**The partial index on free spots** keeps the claim query fast regardless of how many spots are occupied, because only free rows are in it. **The `version` column** gives optimistic locking (Chapter 19) on tickets, so a payment at a pay station and a payment at the exit cannot both apply to the same ticket without one of them noticing. **The payment table's unique idempotency key** means a pay station that retries after a timeout cannot charge twice.

When a single garage runs one instance with in-memory levels, the database is still the record of tickets and payments, and the in-memory free sets are rebuilt at startup from `SELECT ... WHERE status = 'FREE'`. **The in-memory structure is a fast index over durable state, never the only copy.**

### 87.5.11 What not to build

**A GoF Singleton for `ParkingLot`.** The textbook answer makes `ParkingLot` a static singleton because there is one lot. Chapter 82 covers why that is a poor choice in a Spring application: a static instance cannot be replaced in tests, hides its dependencies, and breaks the moment a second lot appears. A Spring bean is already a single instance per application context, without any of those costs.

**A class per vehicle type.** Covered in Section 87.5.4.

**An abstract `Spot` hierarchy with `isFree()` on each subclass.** The status belongs to the level.

**A generic rules engine for pricing.** Five decorators are readable, testable, and enough. A rules engine is a second programming language that nobody on the team reads.

**The extensions worth naming in an interview, briefly:** multi-spot vehicles (allocation becomes a search for N contiguous free spots on one level, so a sorted set per row rather than per type); ANPR (the plate replaces the ticket id as the lookup key, and the unique index on active plates is already there); reservations (a claimed spot with a future start time and a no-show expiry); and multiple lots (lot id becomes part of every key, and allocation moves entirely to the database path in Section 87.5.6).

## 87.6 Architecture Diagram

```mermaid
graph TB
    EG[Entry gate terminals x3] --> PS[ParkingService<br/>facade, stateless coordinator]
    XG[Exit gate terminals x3] --> PS
    PAY[Pay stations] --> PS

    PS --> AL[SpotAllocationStrategy<br/>NearestFirst / LevelFill]
    AL --> LV[ParkingLevel x4<br/>ConcurrentSkipListSet per SpotType<br/>pollFirst = ATOMIC claim]
    PS --> FP[FeePolicy chain<br/>EnergyCharge -> GracePeriod -> DailyCap -> HourlyRate]
    PS --> TR[(PostgreSQL<br/>ticket, spot, payment<br/>unique active plate)]
    PS --> PG[Payment provider<br/>idempotency key]
    PS -.events.-> DB[Entrance display<br/>Observer: re-derives counts]
    PS -.events.-> AU[Audit log<br/>every transition, every manual raise]
```

```
   entry gates (3)     exit gates (3)     pay stations
         \                  |                 /
          v                 v                v
   +-----------------------------------------------------+
   | ParkingService  (facade; no mutable fields)          |
   |                                                      |
   |  SpotAllocationStrategy --> ParkingLevel x4          |
   |     NearestFirst | LevelFill    free set per type    |
   |                                 pollFirst() = ATOMIC |
   |                                                      |
   |  FeePolicy chain:                                    |
   |    EnergyCharge -> GracePeriod -> DailyCap -> Hourly |
   +-----------------------------------------------------+
         |                  |                    :
         v                  v                    : events
   PostgreSQL          payment provider          v
   ticket, spot,       (idempotency key)    display boards (derive counts)
   payment                                  audit log
   UNIQUE active ticket per plate

   Multi-instance deployment: the claim moves into PostgreSQL
   (UPDATE ... FOR UPDATE SKIP LOCKED); the in-memory sets go away.
```

## 87.7 Request Flow

```mermaid
sequenceDiagram
    participant G as Entry gate
    participant S as ParkingService
    participant A as Allocator
    participant L as ParkingLevel
    participant DB as PostgreSQL
    participant D as Display
    participant X as Exit gate
    participant P as Payment

    G->>S: enter(KA01AB1234, CAR, gate E2)
    S->>DB: find open ticket for plate
    DB-->>S: none
    S->>A: allocate(CAR)
    A->>L: claim(COMPACT) on level 1
    L-->>A: empty
    A->>L: claim(COMPACT) on level 2
    L-->>A: L2-047 (removed from free set atomically)
    S->>DB: insert ticket T-9001 (unique active plate)
    DB-->>S: ok
    S-->>D: SpotClaimed event
    D->>L: re-derive free counts
    S-->>G: ticket T-9001, spot L2-047, open barrier

    Note over G,S: gate times out and retries
    G->>S: enter(KA01AB1234, CAR, gate E2)
    S->>DB: find open ticket for plate
    DB-->>S: T-9001
    S-->>G: same ticket, no second spot

    X->>S: exit(T-9001)
    S->>S: amountDue = fee(entry to now) - paid
    S-->>X: pay 120.00 first
    X->>P: charge 120.00 (idempotency key)
    P-->>X: approved
    X->>S: pay(T-9001)
    X->>S: exit(T-9001)
    S->>DB: ticket CLOSED
    S->>L: release(L2-047)
    S-->>D: SpotReleased event
    S-->>X: open barrier
```

1. **The allocator walks preference order, but each claim is a single atomic operation** on the level, so two gates never receive the same spot.
2. **The retried entry finds the existing ticket** and returns it. The unique index is the guarantee; the lookup is the fast path.
3. **The display re-derives counts on every event** and never keeps a tally of its own.
4. **Exit recomputes the fee from the ticket's facts,** so an overstay after payment is priced by the same code as the first payment.
5. **The spot is released only after the ticket is closed and saved,** so a crash between the two leaves a closed ticket with an occupied spot, which a reconciliation job can detect, rather than a free spot with an open ticket, which would double-assign.

## 87.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| `ParkingLevel` free sets | Own which spots are free | Find-then-mark race | `pollFirst()` claim, atomic |
| Database claim | Multi-instance allocation | `FOR UPDATE` returning nothing under contention | `FOR UPDATE SKIP LOCKED` |
| Availability | Display and barrier decisions | Separate counter drifts | Derived from the free set |
| `SpotAllocationStrategy` | Chooses spot order | Large spots consumed by small vehicles | Preference-ordered compatibility |
| `VehicleType` | Compatibility data | Missing case falls through | Enum with exhaustive lists |
| `FeePolicy` chain | Pricing | Rule order produces wrong totals | Order fixed in one config, tested per question |
| `HourlyRate` | Base price | Vehicle with no rate | Fails at startup |
| `Ticket` | Lifecycle and payment state | Invalid transitions from buggy callers | Transitions guarded inside the object |
| Unique active plate | Idempotent entry | Gate retry issues two tickets | Partial unique index |
| Payment idempotency key | Retry-safe charging | Pay station retry charges twice | Unique key per payment attempt |
| `Clock` | Time source | Untestable pricing | Injected, fixed in tests |
| Compensation on entry failure | Returns claimed spots | Capacity leaks one exception at a time | Release in every failure path |
| Display listener | Shows availability | Keeps its own tally | Re-derives on each event |

## 87.9 Production Example

**The parking lot is a teaching problem first,** and its best-known treatment is the object-oriented design chapter of Gayle Laakmann McDowell's *Cracking the Coding Interview*, which uses it to show how to scope an ambiguous design question before modelling it. The design in this chapter follows the same opening move: clarify, then model only what the clarified requirements need.

**The allocation race is the same problem as every inventory claim in production.** PostgreSQL added `SKIP LOCKED` in version 9.5 specifically for workloads where many consumers each need to take a different row from a pool, and its documentation describes queue-like tables as the intended use. Job queues built on PostgreSQL rely on exactly the `UPDATE ... WHERE id = (SELECT ... FOR UPDATE SKIP LOCKED LIMIT 1)` shape shown in Section 87.5.6. Ticket and seat booking (Chapter 124) is the same claim with far higher contention.

**Real garages increasingly use automatic number plate recognition** rather than paper tickets, with cameras at entry and exit and payment by plate at a kiosk, in an app, or automatically against a registered card. The design change is smaller than it looks: the plate becomes the lookup key, and the one-active-ticket-per-plate index this chapter already needs for idempotency becomes the primary access path.

**The decorator pricing chain** is the shape most tariff engines converge on in practice, whether parking, telecom, or utilities: a base rate plus an ordered list of adjustments, each simple, with the order itself treated as configuration that operators review.

## 87.10 Advantages

- **No double assignments,** because claiming a spot is one atomic operation wherever the state lives.
- **Availability is exact,** because it is derived from the free set rather than maintained beside it.
- **New pricing rules are new classes,** not edits to existing rules.
- **New allocation policies swap in** without touching entry, exit, or pricing.
- **Retries are safe,** with idempotent entry and payment enforced in the database.
- **Tickets cannot enter invalid states,** because the object guards its own transitions.
- **Every component is testable in milliseconds,** with an injected clock and fake repositories.
- **Lost tickets and manual raises are audited transitions,** not improvisation.

## 87.11 Limitations

- **The in-memory free set works for one instance only.** Several instances need the database claim, which costs a round trip per entry.
- **`ConcurrentSkipListSet.size()` is O(n) and approximate** under concurrent change. Fine for hundreds of spots, wrong for a very large lot's hot path.
- **Spot-level assignment is a promise drivers do not keep.** People park where they like, and sensors are needed for the system to know the truth.
- **Decorator chains get hard to read** once there are more than a handful of rules, and the order becomes easy to get wrong.
- **Fail-safe gate behaviour weakens correctness.** A gate that opens with an unassigned ticket during an outage must be reconciled afterwards.
- **Multi-spot vehicles break the simple per-type set,** needing a contiguous-range search.

## 87.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Enum vehicle types | One place for compatibility; no class explosion | Behaviour per type would need a switch | `instanceof` checks spread through the code |
| In-memory concurrent free sets | Microsecond, lock-free claims | Single instance only; rebuilt at startup | A database round trip on every entry |
| Database claim with `SKIP LOCKED` | Correct across instances | Round trip per claim; DB is the bottleneck | Double assignment across instances |
| `synchronized` allocation | Simplest correct single-process version | Serialises all claims | Nothing at this scale; a bottleneck at large scale |
| Derived availability | Cannot drift | Computed on read | Counters that disagree with reality |
| Decorator pricing | Rules compose; open for extension | Order is subtle | A monolithic method every change touches |
| Spot assigned at entry | Drivers guided; occupancy known per spot | Drivers ignore it | Only a lot-level count is known |
| Fail-safe gates | Gates open during outages | Reconciliation afterwards | Cars trapped behind barriers |
| Static Singleton lot | Familiar from textbooks | Untestable; one lot forever | Nothing lost; use a Spring bean |

The trade at the centre: **atomicity has to live where the state lives.** In one process that is a concurrent data structure; across processes it is the database. Choosing the deployment shape decides which, and the rest of the design should not care.

## 87.13 Common Mistakes

- **Find a free spot, then mark it taken,** as two operations on shared state.
- **A `status` field on `Spot` plus a separate free count,** two sources of truth that drift.
- **Plain `FOR UPDATE` with `LIMIT 1`** for pool allocation, reporting "full" under contention.
- **A class per vehicle type** with no behaviour difference.
- **One pricing method** with every rule in nested conditionals.
- **`double` for money.**
- **Rounding hours down,** so a 61-minute stay costs one hour.
- **`Instant.now()` inside domain code,** making time-based rules untestable.
- **No idempotency on entry,** so a gate retry issues a second ticket and a second spot.
- **Forgetting to release a claimed spot** when ticket creation fails.
- **No lost-ticket path,** so staff improvise and nothing is recorded.
- **A static Singleton** for the lot.
- **Mutable fields on the service bean,** shared across every request thread.

## 87.14 Interview Questions

1. What questions do you ask before drawing a single class?
2. Why not `Car extends Vehicle`? When would subclasses be justified?
3. Two entry gates request a spot at the same instant. Walk through what happens in your design.
4. How does your answer change when the service runs as three instances?
5. Why `SKIP LOCKED` rather than plain `FOR UPDATE`?
6. How is the free count on the display board computed, and why not a counter?
7. Design pricing so that a night rate can be added without editing existing code.
8. Does the order of your pricing decorators matter? Give an example.
9. A driver pays, then sits in the exit queue for 25 minutes. What do they owe?
10. A gate times out and resends the entry request. What prevents two tickets?
11. How would you support vans that need two adjacent spots?
12. Should `ParkingLot` be a Singleton?

## 87.15 Production Best Practices

- **Clarify requirements and write down what is out of scope** before modelling.
- **Make every state change one atomic operation** on the owner of that state.
- **Use `FOR UPDATE SKIP LOCKED`** for allocating interchangeable rows across instances.
- **Derive counts from state.** Never maintain a counter beside the data it counts.
- **Model vehicle and spot types as enums** with ordered compatibility lists.
- **Put pricing behind an interface and compose rules,** with the order fixed in one place and covered by tests.
- **Use `BigDecimal` for money** and round in one documented place.
- **Inject `Clock`** and test every time boundary: grace period, hour boundaries, the cap, midnight.
- **Enforce idempotency in the database:** one active ticket per plate, one payment per idempotency key.
- **Guard lifecycle transitions inside the entity.**
- **Compensate every claimed resource on failure.**
- **Audit every manual override** as a first-class transition.
- **Rebuild in-memory indexes from durable state at startup.**
- **Run a reconciliation job** comparing occupied spots against open tickets.

## 87.16 Summary

A parking lot system issues a ticket on entry, assigns a compatible spot, prices the stay, takes payment, and frees the spot on exit. Section 87.1's garage got all of that right at the level of boxes and arrows and failed inside the boxes: two gates assigned the same spot dozens of times in an afternoon, a drifting counter turned cars away from a garage with free spaces, a monolithic pricing method overcharged motorcycles for nine days, and lost tickets had no path at all.

**The concurrency failure has one cause and one cure.** Finding a free spot and marking it taken as two separate steps lets two gates claim the same spot, because the state changes between the check and the act. The cure is to make the claim a single atomic operation wherever the state lives. In one process, a concurrent sorted set's `pollFirst()` removes and returns the best spot in one step. Across several service instances, the same claim is a single `UPDATE` whose subquery uses `FOR UPDATE SKIP LOCKED`, and the `SKIP LOCKED` matters, because plain `FOR UPDATE` with a limit can return nothing under contention and report a full garage that is not full. Idempotent entry, enforced by a unique index on active plates, closes the last race: a gate's retry.

**The drift failure is a modelling mistake.** A spot with its own status flag and a level with its own count are two sources of truth, and every crash or race that touches one and not the other makes them disagree. Owning "is this spot free?" in exactly one place, the level's free set, and deriving every count from it removes the possibility of drift rather than reducing its frequency.

**The pricing failure is an axis-of-change mistake,** the same one Chapter 3 describes. Pricing is the most volatile part of the system, so it belongs behind an interface. A base hourly rate wrapped by decorators for the grace period, the daily cap, and energy charging keeps each rule a few lines long and makes a new rule a new class. The order of decorators is a business decision expressed in code, and it deserves its own tests. Money is `BigDecimal`, hours round up, and time comes from an injected clock so every boundary can be tested in milliseconds.

Finally, the ticket owns its lifecycle and refuses invalid transitions, which turns lost tickets and overstays into ordinary, audited states. And several textbook reflexes are deliberately absent: no subclass per vehicle type, because vehicles differ only in data; no static Singleton for the lot, because a Spring bean is already one instance without the testing cost; and no rules engine, because five small decorators are clearer.

## 87.17 Quick Revision Notes

- **Clarify first:** vehicle and spot types, compatibility, pricing rules, payment points, lost tickets, number of gates and instances.
- **Vehicles and spots are enums,** with an ordered compatibility list. **No subclass per vehicle type.**
- **`Spot` is immutable and has no status.** The level's free set owns "free".
- **Claim atomically:** `ConcurrentSkipListSet.pollFirst()` in one process; `UPDATE ... (SELECT ... FOR UPDATE SKIP LOCKED LIMIT 1)` across instances.
- **Plain `FOR UPDATE` + `LIMIT 1` can return no row** under contention. Use `SKIP LOCKED`.
- **Availability is derived, never counted separately.**
- **Allocation is a Strategy:** nearest-first versus level-fill.
- **Pricing is Strategy + Decorator:** `EnergyCharge -> GracePeriod -> DailyCap -> HourlyRate`. **Order is semantics.**
- **`BigDecimal` for money, round hours UP, inject `Clock`.**
- **Ticket lifecycle:** ACTIVE, LOST, PAID, CLOSED, guarded inside `Ticket`.
- **Overstay:** recompute fee from entry to now minus amount paid.
- **Idempotency:** unique active ticket per plate; unique payment idempotency key.
- **Compensate:** release the spot if ticket creation fails.
- **Display board is an Observer** that re-derives counts.
- **No static Singleton:** a Spring bean already is one instance.

## 87.18 Mini Quiz

1. Why does "find the first free spot, then mark it occupied" fail, even if each step is fast?
2. In the multi-instance version, what goes wrong with plain `FOR UPDATE` and `LIMIT 1`?
3. Why is the display board's free count derived rather than maintained?
4. Why are there no `Car` and `Motorcycle` subclasses?
5. A driver with an EV charges for ten minutes and leaves inside the grace period. With the decorator order in Section 87.5.7, what do they pay, and what would change if the order were reversed?
6. A gate terminal sends an entry request, times out, and sends it again. What happens?
7. Ticket creation fails with a database error after a spot has been claimed. What must happen, and what goes wrong if it does not?

**Answers**

1. Because the state can change between the check and the act, and speed does not close that gap, it only narrows it. Two gates each read the spot as free, each conclude it is theirs, and each write "occupied"; the second write does not fail because it is writing the same value, so neither gate ever learns about the other. Under load, with many arrivals per second at peak, a window of even a millisecond is hit regularly, which is how Section 87.1 produced 37 collisions in one afternoon. The fix is to make the check and the act a single atomic operation on the owner of the state: `pollFirst()` on a concurrent set removes and returns in one step, and a single SQL `UPDATE` with a locking subquery does the same in the database. Adding a sleep, a re-check, or "being careful" does not fix it.

2. Both transactions' subqueries choose the same best row, because it is the first by distance. The second blocks on the first's row lock. When the first commits, PostgreSQL under READ COMMITTED re-evaluates the locked row against the `WHERE` clause, finds it is no longer `FREE`, and excludes it, but the `LIMIT 1` has already been applied to the original candidate set, so the subquery can produce no row at all. The `UPDATE` affects nothing and the gate reports the lot as full while other spots are free. Under contention it also serialises gates on one hot row. `SKIP LOCKED` tells the second transaction to skip rows another transaction has locked and take the next candidate, which is exactly right when the rows are interchangeable.

3. Because a maintained counter is a second source of truth, and any operation that updates one and not the other makes them disagree permanently. A lost increment from a race, an entry that throws after decrementing, or a crash between two writes all leave the counter wrong, and nothing ever corrects it, so the error accumulates. That is how the board in Section 87.1 said FULL with 46 free spots. Deriving the count from the free set every time means it can be momentarily stale but never wrong in a way that persists, because there is no independent number to drift. The cost is computing it on read, which for a few hundred spots per level is negligible.

4. Because the subclasses would carry no behaviour. The only thing that differs between a car and a motorcycle in this system is which spot types they fit, and that is data, which an enum with an ordered list expresses in one place. Subclasses would add classes without adding methods, and the compatibility rule would end up either duplicated across subclasses or expressed as `instanceof` checks in the allocator, which is the scattered-conditional problem the design is trying to remove. Subclasses become justified when types genuinely behave differently: if vans had to be guided by a different routing algorithm, or motorcycles were billed by an entirely different mechanism, a polymorphic method would earn its place.

5. With `EnergyCharge` outermost, the grace period zeroes the parking fee because the stay is under fifteen minutes, and then `EnergyCharge` adds the energy cost on top, so the driver pays for the kilowatt-hours delivered and nothing for parking. If `GracePeriod` were outermost, it would see a stay under fifteen minutes and return zero before ever calling the inner policies, so the energy would be free too. Neither is a bug in code; they are two business policies. The point is that decorator order encodes a business decision, so it must be chosen deliberately, written in one place, commented, and covered by a test that asks the question in plain terms.

6. The service first looks up an open ticket for that plate and, finding the one created by the first request, returns it, so the gate prints the same ticket and no second spot is claimed. If the two requests are processed concurrently and both miss the lookup, both claim a spot and both try to insert a ticket, but the partial unique index on active tickets per plate lets only one insert succeed. The loser catches the duplicate-key error, releases the spot it claimed, and returns the winner's ticket. The lookup is the fast path; the unique index is the guarantee, which is the general pattern for idempotency in Chapter 20.

7. The claimed spot must be released back to the free set, because the claim and the ticket insert are not one atomic operation in the in-memory design. If it is not released, the spot is neither free nor attached to any ticket, so it is lost to the system until a restart rebuilds the free sets from the database. Each such failure leaks one spot, and under a burst of database errors the garage can appear to fill up while physically empty, which is the capacity drift from Section 87.1 by a different route. The `catch` blocks in `enter` perform this compensation. In the database version the claim and the ticket insert can share one transaction, so a failure rolls both back and the compensation is automatic.

## 87.19 Hands-on Exercise

**Part 1: reproduce the race.** Implement the broken find-then-mark allocator over a list of 100 spots. Run 50 threads each entering 20 vehicles simultaneously and count spots assigned to more than one ticket. Then switch to `ConcurrentSkipListSet.pollFirst()` and confirm the count is zero across 100 runs.

**Part 2: reproduce the drift.** Maintain an `int` free counter beside the free set. Inject a random exception after the decrement in 1 percent of entries and run 10,000 entries and exits. Compare the counter with the set's size. Then delete the counter.

**Part 3: the database claim.** Create the `spot` table with 640 rows. Run the claim query from 20 concurrent connections using plain `FOR UPDATE`, and count how often it returns no row while free spots remain. Switch to `SKIP LOCKED` and repeat.

**Part 4: build the pricing chain.** Implement the four decorators. Write tests for: 14 minutes, 15 minutes, 16 minutes, 61 minutes, 23 hours 59 minutes, 24 hours, 24 hours 1 minute, 49 hours, and an EV charging 12 kWh in 10 minutes. Then reverse the order of `EnergyCharge` and `GracePeriod` and record which tests change.

**Part 5: add a rule without editing.** Add a night rate (a flat fee for stays entirely between 22:00 and 06:00) as a new decorator. Record every existing file you had to touch. The target is one: the configuration.

**Part 6: idempotent entry.** Add the partial unique index. Send the same entry request twice concurrently and confirm one ticket, one spot, and no leaked spot.

**Part 7: the lifecycle.** Write tests that attempt every invalid transition (pay a closed ticket, close an unpaid ticket, report a paid ticket lost) and confirm each is refused. Then test the overstay: pay at 14:00, exit at 14:40, with a 15-minute exit window.

**Part 8: interview rehearsal.** Set a 45-minute timer. Clarify requirements aloud, draw the class diagram, write `ParkingLevel.claim`, the pricing interface, and `Ticket`, and explain the multi-instance claim. Then compare what you produced with this chapter and list what you skipped.

## 87.20 Further Reading

- *Cracking the Coding Interview*, Gayle Laakmann McDowell, the object-oriented design chapter, for the parking lot as an interview problem and how to scope it.
- *Design Patterns: Elements of Reusable Object-Oriented Software*, Gamma, Helm, Johnson, and Vlissides, for Strategy, Decorator, Observer, Facade, and the original Singleton.
- *Head First Design Patterns*, Freeman and Robson, second edition, for an approachable treatment of the Decorator pattern using a pricing example very close to this chapter's.
- *Java Concurrency in Practice*, Goetz et al., chapters on atomicity and concurrent collections, for why check-then-act fails and what `ConcurrentSkipListSet` guarantees.
- *Effective Java*, Joshua Bloch, third edition, items on enums, immutability, and avoiding `float` and `double` for exact values.
- The PostgreSQL documentation for `SELECT ... FOR UPDATE` and the `SKIP LOCKED` option, including the notes on locking clauses with `LIMIT`.
- Chapter 3 of this book for the LLD method used here, Chapters 80 to 86 for the principles and patterns (OOP, SOLID, Singleton and Factory, Strategy and Observer, Decorator and Facade, Repository and DI, UML), Chapter 16 for isolation levels, Chapter 20 for idempotency, Chapter 51 for distributed locks, and Chapter 124 for the same claim problem at ticket-booking scale.

---

**Next chapter: Chapter 88, ATM.** A state machine with a cash drawer attached: modelling the session with the State pattern, dispensing notes when the cassettes run low, and keeping money exact when the network between the machine and the bank fails halfway through a withdrawal.
