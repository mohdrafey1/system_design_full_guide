# Chapter 80: Object-Oriented Programming

## 80.1 Problem Statement

The tracking platform's `Shipment` class is a JPA entity with Lombok's `@Data` on top. It has 31 fields, 31 getters, and 31 public setters. The status field is written from **14 different places** across six services' worth of code: the booking controller, the carrier scan consumer, the returns flow, an admin tool, two batch jobs, and a handful of support scripts.

On a Saturday, a regional depot loses connectivity for five hours. When it comes back, its scanners flush their buffers, and the carrier integration delivers the backlog to the scan consumer in whatever order the scanners send it. Many of those scans are "in transit" events recorded hours before the parcels were delivered.

The scan consumer does what it has always done:

```java
shipment.setStatus(ShipmentStatus.IN_TRANSIT);
shipment.setCurrentDepot(scan.depotCode());
```

**41,000 shipments that were already `DELIVERED` flip back to `IN_TRANSIT`.** Customers refresh the tracking page and see their delivered parcel back on a truck. When the depot's delivery scans replay an hour later, the status moves to `DELIVERED` again, and the notification service, which triggers on the transition into `DELIVERED`, sends **9,300 customers a second "your parcel has been delivered" message.** Billing triggers on the same transition. **2,100 shipments are invoiced twice.**

The postmortem finds a second, unrelated bug in the same class. `getTrackingEvents()` returns the entity's internal `List<TrackingEvent>`. A reporting helper written months earlier hides internal warehouse scans from the customer view like this:

```java
shipment.getTrackingEvents().removeIf(TrackingEvent::isInternal);
```

The list is mapped with `orphanRemoval = true`, the helper runs inside a transaction, and Hibernate's dirty checking does exactly what it was told. **Over three weeks, 600,000 internal scan rows were deleted from the database** by a method whose author believed it was formatting a report.

The proposed fix is to add an `if (status != DELIVERED)` check in the scan consumer. That fixes one of fourteen call sites. The next out-of-order scan arriving through the returns flow will do the same thing.

**The rule "a delivered shipment never goes back in transit" had no home.** It was not written down anywhere in the code, because the class that should have owned it was a bag of public fields with extra steps. **An object is not a struct with methods attached. It is the one place a rule is allowed to live.**

## 80.2 Why This Problem Exists

**Java syntax does not make code object oriented.** Writing `class` and `private` produces nothing on its own. A class whose every field has a public setter has no encapsulation at all; it is a C struct with longer method names.

**Frameworks pull towards data bags.** JPA wants a no-argument constructor. Jackson wants setters or a default constructor. The JavaBeans convention from the 1990s made getters and setters for every field the default shape of a Java class. Lombok's `@Data` generates all of it in one annotation. None of these tools are wrong, but together they make the path of least resistance a class with no behaviour.

**OOP is taught with the wrong examples.** `Dog extends Animal` and `Circle extends Shape` teach inheritance as taxonomy, which is the least useful part of object orientation and the most dangerous. They do not teach the part that matters in production: an object exists to keep its own data consistent.

**Procedural code is easier to write the first time.** A service method that loads an entity, sets three fields, and saves it reads cleanly and ships fast. The cost appears when a second, third, and fourteenth service method set the same fields with slightly different rules, and nobody can say which of them is the real rule.

**And the failure is invisible until data is wrong.** No test fails, no compiler complains, and the code review for each of the fourteen call sites looked fine in isolation. The problem only exists in aggregate, which is exactly where nobody looks.

## 80.3 Real World Analogy

A bank branch.

**You cannot walk into the vault and edit the ledger with a pencil.** You go to a teller window and ask for an operation: deposit, withdraw, transfer. The teller checks the rules (is there enough money, is this account frozen, is this a valid signature) and then updates the ledger. The ledger is never touched by anyone who has not gone through that check. **That is encapsulation: state changes only through operations that enforce the rules.**

**The passbook you take home is a copy.** If you scribble in it, the bank's ledger is unaffected. That is a defensive copy, and Section 80.1's `removeIf` bug is what happens when the bank hands out the real ledger instead.

**You do not need to know how the bank clears a cheque.** You hand it over and it is cleared, whether by a clearing house, an internal transfer, or a correspondent bank abroad. That is abstraction: you see the operation, not the machinery.

**The teller handles a cheque, a banker's draft, and a foreign currency note with the same instruction: "deposit this".** Each instrument knows how it is verified and cleared. The teller does not keep a rulebook with a section per instrument type. That is polymorphism.

**And inheritance is the bank's account hierarchy.** A savings account is an account, so it inherits deposits and withdrawals. That works until head office changes how withdrawals are recorded, and every specialised account that quietly relied on the old behaviour breaks at once. Inheritance is useful and it is the tightest coupling the bank has.

## 80.4 Simple Explanation

**An object combines state, the behaviour that changes that state, and an identity.** The point of putting them together is that the behaviour can guarantee the state stays valid.

**The four pillars, described by what each one prevents:**

```
ENCAPSULATION   the object guards its own state
                prevents: the same rule scattered across 14 call sites

ABSTRACTION     callers see WHAT an object does, not HOW
                prevents: callers depending on internals that will change

POLYMORPHISM    one call, behaviour chosen by the object's type
                prevents: if/switch on type repeated everywhere

INHERITANCE     a subtype reuses and extends a supertype
                prevents: duplication
                CAUSES:   the tightest coupling in the language
```

**Two kinds of object, and confusing them causes real bugs:**

| | Entity | Value object |
|---|---|---|
| Identity | Has one, survives change (`shipment 9f31` stays itself) | None; defined entirely by its values |
| Equality | Same identity | Same values |
| Mutability | Changes over time, through methods | Immutable |
| Examples | `Shipment`, `Warehouse`, `Booking` | `TrackingCode`, `Money`, `Weight`, `Address` |
| Java shape | Class with private state and behaviour | `record` |

**The one-line rule of OOP that matters most in production:**

```
TELL, DON'T ASK.

Ask:   if (shipment.getStatus() == OUT_FOR_DELIVERY) {
           shipment.setStatus(DELIVERED);
       }
       The rule lives in the caller. Every caller has its own copy.

Tell:  shipment.markDelivered(at, signedBy);
       The rule lives in the object. There is exactly one copy.
```

## 80.5 Technical Deep Dive

### 80.5.1 Encapsulation is invariant protection

**An invariant is a statement that must be true of an object at every moment a caller can observe it.** For a shipment:

```
1. status only moves forward through the lifecycle
   (BOOKED -> PICKED_UP -> IN_TRANSIT -> OUT_FOR_DELIVERY -> DELIVERED),
   with EXCEPTION and RETURNED as defined side branches
2. a DELIVERED shipment has a deliveredAt timestamp and a signer
3. the tracking history is append-only and ordered by scan time
4. the tracking code never changes after booking
```

Encapsulation is not "make fields private". **It is arranging the class so that no sequence of public method calls can break an invariant.** Here is Section 80.1's class rebuilt that way.

```java
public enum ShipmentStatus {
    BOOKED, PICKED_UP, IN_TRANSIT, OUT_FOR_DELIVERY, DELIVERED, EXCEPTION, RETURNED;

    // The lifecycle is data, in one place, next to the states it constrains.
    private static final Map<ShipmentStatus, Set<ShipmentStatus>> ALLOWED = Map.of(
        BOOKED,           Set.of(PICKED_UP, EXCEPTION),
        PICKED_UP,        Set.of(IN_TRANSIT, EXCEPTION),
        IN_TRANSIT,       Set.of(IN_TRANSIT, OUT_FOR_DELIVERY, EXCEPTION),
        OUT_FOR_DELIVERY, Set.of(DELIVERED, IN_TRANSIT, EXCEPTION),
        EXCEPTION,        Set.of(IN_TRANSIT, RETURNED),
        DELIVERED,        Set.of(),
        RETURNED,         Set.of());

    public boolean canMoveTo(ShipmentStatus next) {
        return ALLOWED.get(this).contains(next);
    }

    public boolean isTerminal() {
        return ALLOWED.get(this).isEmpty();
    }
}
```

```java
@Entity
@Table(name = "shipments")
public class Shipment {

    @Id private UUID id;

    @Embedded private TrackingCode trackingCode;     // value object, never reassigned

    @Enumerated(EnumType.STRING)
    private ShipmentStatus status;

    private String currentDepot;
    private Instant statusChangedAt;                 // scan time of the last transition
    private Instant deliveredAt;
    private String signedBy;

    @Version private long version;                   // see Section 80.5.8

    @OneToMany(mappedBy = "shipment", cascade = CascadeType.ALL, orphanRemoval = true)
    @OrderBy("scannedAt ASC")
    private List<TrackingEvent> events = new ArrayList<>();

    protected Shipment() { }                         // for JPA only, not for callers

    public static Shipment book(TrackingCode code) {
        Shipment s = new Shipment();
        s.id = UUID.randomUUID();
        s.trackingCode = code;
        s.status = ShipmentStatus.BOOKED;
        s.statusChangedAt = Instant.now();
        return s;
    }

    /**
     * The ONLY way a carrier scan changes this shipment. Every rule about
     * scans lives here, so every caller gets the same rules for free.
     */
    public ScanOutcome recordScan(CarrierScan scan) {
        // History is always appended, even for scans that do not change status.
        events.add(new TrackingEvent(this, scan));

        if (status.isTerminal()) {
            return new ScanOutcome.IgnoredTerminal(status);   // Section 80.1's bug, gone
        }
        if (scan.scannedAt().isBefore(statusChangedAt)) {
            return new ScanOutcome.IgnoredStale(scan.scannedAt());
        }
        if (!status.canMoveTo(scan.impliedStatus())) {
            return new ScanOutcome.Rejected(status, scan.impliedStatus());
        }
        this.status = scan.impliedStatus();
        this.statusChangedAt = scan.scannedAt();
        this.currentDepot = scan.depotCode();
        return new ScanOutcome.Applied(status);
    }

    public void markDelivered(Instant at, String signer) {
        if (!status.canMoveTo(ShipmentStatus.DELIVERED)) {
            throw new IllegalStateTransition(status, ShipmentStatus.DELIVERED);
        }
        if (signer == null || signer.isBlank()) {
            throw new IllegalArgumentException("delivery requires a signer");
        }
        this.status = ShipmentStatus.DELIVERED;          // invariant 2 holds:
        this.deliveredAt = at;                           // the fields change
        this.signedBy = signer;                          // together or not at all
        this.statusChangedAt = at;
    }

    // Read access without write access. Section 80.1's removeIf now throws
    // UnsupportedOperationException instead of deleting 600,000 rows.
    public List<TrackingEvent> events() {
        return Collections.unmodifiableList(events);
    }

    public List<TrackingEvent> customerVisibleEvents() {
        return events.stream().filter(e -> !e.isInternal()).toList();
    }

    public ShipmentStatus status()      { return status; }
    public TrackingCode trackingCode()  { return trackingCode; }
}
```

Read what changed, line by line.

- **No setters.** Every state change has a name that describes a business event: `book`, `recordScan`, `markDelivered`. The fourteen call sites in Section 80.1 now all go through the same rule, because there is no other door.
- **The lifecycle is in one place.** Adding a `HELD_AT_CUSTOMS` state is an edit to one enum, and every caller inherits it.
- **`recordScan` returns an outcome rather than throwing.** An out-of-order scan is an expected event in logistics, not a bug, so it is a value (the same reasoning as Chapter 3's `SendResult`).
- **`events()` returns a read-only view.** The caller can read the history; it cannot edit the entity's internals through the back door.
- **The `protected` constructor** satisfies JPA without giving application code a way to build a shipment with no status.

**The reporting helper that deleted 600,000 rows now has an obvious correct path,** `customerVisibleEvents()`, and the wrong path fails loudly the first time it runs.

### 80.5.2 Value objects: the cheapest bug prevention in the language

Section 80.1's class held `String trackingCode`, `BigDecimal weightKg`, and `BigDecimal declaredValue`. Three problems follow from that, and value objects fix all three.

```java
// A tracking code is not "any string". The rule for what makes one valid
// lives in exactly one place, and an invalid one cannot exist.
public record TrackingCode(String value) {
    private static final Pattern FORMAT = Pattern.compile("^TP[0-9A-Z]{10}$");

    public TrackingCode {                       // compact constructor: validation
        Objects.requireNonNull(value, "tracking code");
        if (!FORMAT.matcher(value).matches()) {
            throw new IllegalArgumentException("invalid tracking code: " + value);
        }
    }
}

// Money is an amount AND a currency. Adding USD to EUR must not compile
// into a silent bug; it must fail.
public record Money(BigDecimal amount, Currency currency) {
    public Money {
        Objects.requireNonNull(amount);
        Objects.requireNonNull(currency);
        amount = amount.setScale(currency.getDefaultFractionDigits(), RoundingMode.HALF_EVEN);
    }

    public Money plus(Money other) {
        if (!currency.equals(other.currency)) {
            throw new CurrencyMismatchException(currency, other.currency);
        }
        return new Money(amount.add(other.amount), currency);
    }
}

public record Weight(BigDecimal kilograms) {
    public Weight {
        if (kilograms.signum() <= 0) throw new IllegalArgumentException("weight must be positive");
    }
}
```

**What this buys, concretely:**

| Without value objects | With them |
|---|---|
| `quote(String origin, String dest, BigDecimal w, BigDecimal v)` accepts swapped weight and value | `quote(Lane lane, Weight w, Money v)` makes the swap a compile error |
| Every service re-validates tracking codes, slightly differently | Validated once, at construction; an invalid one cannot exist |
| `amount1.add(amount2)` across currencies is silently wrong | `plus` throws on mismatch |
| `new BigDecimal("10.0").equals(new BigDecimal("10.00"))` is `false` | Scale normalised in the constructor, so equality behaves |

**Value objects are immutable,** so they can be shared between threads, used as `HashMap` keys, and cached without any reasoning about who else holds a reference. Java `record` types give you immutability, `equals`, `hashCode`, and `toString` by construction. JPA can map them with `@Embeddable` (Hibernate 6.2 and later supports records as embeddables directly).

**The `BigDecimal` equality trap is worth a sentence on its own:** `BigDecimal.equals` compares scale, so `10.0` and `10.00` are not equal, and a `HashSet<BigDecimal>` will hold both. `compareTo` ignores scale. Normalising inside a value object's constructor removes the trap for every caller.

### 80.5.3 Entities and identity: equals and hashCode

**An entity's identity survives every change to its fields.** Shipment `9f31` is the same shipment after it moves from `BOOKED` to `DELIVERED`. So an entity's `equals` must not depend on mutable fields, and this is the source of a classic JPA bug.

```java
// BUG: Lombok @Data generates equals/hashCode over ALL fields.
// Put a shipment in a HashSet, change its status, and the set can no
// longer find it: the hash bucket was chosen with the old status.
Set<Shipment> batch = new HashSet<>();
batch.add(shipment);
shipment.recordScan(scan);       // status changes, hashCode changes
batch.contains(shipment);        // false
```

**Three workable strategies:**

| Strategy | How | Catch |
|---|---|---|
| **Business key** | `equals` on `trackingCode`, which never changes | Requires a natural immutable key |
| **Assigned UUID** | Generate the id in the constructor, compare on it | Id exists before persist, so it is stable |
| **Database-generated id** | Compare on id, return a constant `hashCode` | Works, but every entity lands in one hash bucket |

```java
// The assigned-UUID strategy used in Section 80.5.1: the id is set
// before the object is ever saved, so it never changes.
@Override
public boolean equals(Object o) {
    if (this == o) return true;
    if (!(o instanceof Shipment other)) return false;
    return id.equals(other.id);
}

@Override
public int hashCode() {
    return id.hashCode();
}
```

**Never put `@Data` or `@EqualsAndHashCode` with default settings on a JPA entity.** Beyond the mutable-hash problem, an `equals` over a lazily loaded collection can trigger database queries, or recurse infinitely across a bidirectional relationship.

### 80.5.4 Abstraction: designing from the caller's side

**An abstraction is good when the caller can use it correctly without knowing anything about its implementation.** The test is what the caller must know.

```java
// Shallow: the caller must know the provider exists, how to authenticate,
// how pagination works, and how to map its error codes.
public interface CarrierApi {
    HttpResponse get(String path, Map<String, String> headers);
}

// Deep: the caller states what it wants. Authentication, retries,
// pagination, and the carrier's error vocabulary are all hidden.
public interface CarrierTracking {
    List<CarrierScan> scansSince(TrackingCode code, Instant since);
}
```

John Ousterhout's framing in *A Philosophy of Software Design* is the useful one: **a deep module has a small interface hiding a large implementation.** `CarrierTracking` has one method and hides several hundred lines. `CarrierApi` has one method and hides almost nothing, so every caller ends up re-implementing the hidden part.

**Interface or abstract class?**

| | Interface | Abstract class |
|---|---|---|
| Multiple per class | Yes | No, single inheritance |
| State (fields) | No (constants only) | Yes |
| Constructor | No | Yes |
| Shared behaviour | `default` methods, stateless | Full methods with state |
| Use for | A capability many unrelated classes can have | A skeletal implementation that subclasses complete |
| JDK example | `List`, `Comparable`, `Runnable` | `AbstractList`, `AbstractMap` |

**Default to an interface.** Add an abstract class as an optional skeleton behind it when several implementations share real code, which is exactly how the JDK pairs `List` with `AbstractList`. Implementers can extend the skeleton or not, and callers only ever see the interface.

### 80.5.5 Polymorphism: removing the switch

**Polymorphism means one call site, with behaviour selected by the runtime type of the object.** Its practical job is deleting conditionals on type.

```java
// Before: the rule for each service level is spread across every method
// that cares about service levels. There are nine such methods.
public Duration promisedTransitTime(Shipment s) {
    switch (s.getServiceLevel()) {
        case "STANDARD": return Duration.ofDays(5);
        case "EXPRESS":  return Duration.ofDays(2);
        case "SAME_DAY": return Duration.ofHours(8);
        default: throw new IllegalArgumentException();
    }
}
// ... and the same switch in pricing, SLA breach detection,
// cut-off times, label printing, and four more places.
```

```java
// After: each service level carries its own rules. Adding OVERNIGHT is
// one new class, and no existing method changes.
public interface ServiceLevel {
    Duration promisedTransitTime();
    LocalTime orderCutoff();
    Money surcharge(Weight weight);
}

public final class Express implements ServiceLevel {
    public Duration promisedTransitTime() { return Duration.ofDays(2); }
    public LocalTime orderCutoff()        { return LocalTime.of(17, 0); }
    public Money surcharge(Weight w)      { return Money.usd("12.00"); }
}
```

**Java 21 adds a second tool, and the choice between them is real.** Sealed interfaces plus pattern matching in `switch` let you write the switch, but have the compiler check that every case is handled.

```java
public sealed interface ScanOutcome {
    record Applied(ShipmentStatus newStatus)          implements ScanOutcome { }
    record IgnoredStale(Instant scannedAt)            implements ScanOutcome { }
    record IgnoredTerminal(ShipmentStatus status)     implements ScanOutcome { }
    record Rejected(ShipmentStatus from, ShipmentStatus to) implements ScanOutcome { }
}

// No default branch. Add a fifth outcome and this stops compiling,
// which is exactly the reminder you want.
String describe(ScanOutcome o) {
    return switch (o) {
        case ScanOutcome.Applied a         -> "status now " + a.newStatus();
        case ScanOutcome.IgnoredStale s    -> "stale scan from " + s.scannedAt();
        case ScanOutcome.IgnoredTerminal t -> "shipment already " + t.status();
        case ScanOutcome.Rejected r        -> "illegal move " + r.from() + " to " + r.to();
    };
}
```

**When to use which.** This is the expression problem, and the answer depends on which axis grows.

| What changes more often | Use | Because |
|---|---|---|
| New **types** (service levels, carriers, channels) | **Polymorphic interface** | A new type is one new class; existing code untouched |
| New **operations** over a fixed set of types (describe, metrics, serialise) | **Sealed hierarchy + exhaustive switch** | A new operation is one new method; the compiler finds every case |

`ServiceLevel` gains new levels and keeps the same operations, so it is an interface. `ScanOutcome` is a closed set of results that many different callers interpret differently, so it is sealed. **Both are polymorphism; they put the seam on different axes,** which is Chapter 3's question again.

### 80.5.6 Inheritance and the fragile base class

**Inheritance couples a subclass to the implementation of its parent, not just its interface.** The subclass breaks when the parent's internals change, even if the parent's public contract does not. This example is adapted from *Effective Java*, Item 18, because it is the clearest one ever written.

```java
// Count how many scans have ever been added to a set, for a metric.
public class CountingScanSet extends HashSet<CarrierScan> {
    private int addCount = 0;

    @Override public boolean add(CarrierScan s) {
        addCount++;
        return super.add(s);
    }

    @Override public boolean addAll(Collection<? extends CarrierScan> c) {
        addCount += c.size();
        return super.addAll(c);
    }

    public int addCount() { return addCount; }
}

CountingScanSet set = new CountingScanSet();
set.addAll(List.of(scanA, scanB, scanC));
set.addCount();    // 6, not 3
```

**Why 6:** `HashSet.addAll` is inherited from `AbstractCollection`, which implements it by calling `add` once per element. That call dispatches to the overridden `add`, which counts again. The subclass depended on an undocumented detail of the parent's implementation. If a future JDK changed `addAll` to not call `add`, the count would silently become correct in one version and wrong again in another.

**Composition removes the coupling.** Wrap instead of extend, and forward:

```java
public class CountingScanSet implements Set<CarrierScan> {
    private final Set<CarrierScan> delegate;
    private int addCount = 0;

    public CountingScanSet(Set<CarrierScan> delegate) { this.delegate = delegate; }

    @Override public boolean add(CarrierScan s) {
        addCount++;
        return delegate.add(s);
    }

    @Override public boolean addAll(Collection<? extends CarrierScan> c) {
        addCount += c.size();
        return delegate.addAll(c);      // calls the DELEGATE's add, not ours
    }

    // ... the remaining Set methods forward to delegate
    public int addCount() { return addCount; }
}
```

**The wrapper depends only on the `Set` interface,** so it works with any set implementation, and no change inside `HashSet` can break it. This is the Decorator pattern (Chapter 84), and it is the reason Resilience4j in Chapter 3 wraps calls rather than asking you to subclass anything.

**When inheritance is the right tool:**

- **A genuine "is a" relationship where the subtype can stand in for the parent everywhere.** That is the Liskov Substitution Principle, and Chapter 81 gives it the precision it needs.
- **A class designed and documented for extension,** where the parent states which methods call which overridable methods. `AbstractList` documents exactly what a subclass must implement and what it gets for free.
- **Template Method,** where the parent owns the fixed sequence and subclasses fill named steps. Chapter 83 compares it with Strategy.
- **Sealed hierarchies of data,** as with `ScanOutcome`, where the parent is an interface and there is no inherited implementation to be fragile.

**Otherwise, make the class `final`.** *Effective Java*, Item 19: design and document for inheritance, or else prohibit it. A class that is not `final` is an implicit promise that subclassing it is safe, and almost nobody has checked whether it is.

### 80.5.7 Rich domain model versus anemic domain model

Martin Fowler named Section 80.1's shape the **anemic domain model**: entities that are bags of getters and setters, with all the logic in service classes that manipulate them. It looks object oriented and is procedural.

```java
// Anemic: the service asks for data, makes decisions, and pushes data back.
@Service
public class DeliveryService {
    public void deliver(UUID id, String signer) {
        Shipment s = repo.findById(id).orElseThrow();
        if (s.getStatus() != OUT_FOR_DELIVERY) throw new IllegalStateException();
        s.setStatus(DELIVERED);
        s.setDeliveredAt(Instant.now());
        s.setSignedBy(signer);
        // forgot nothing this time; the next copy of this method might
    }
}

// Rich: the service orchestrates, the entity decides.
@Service
public class DeliveryService {
    @Transactional
    public void deliver(UUID id, String signer) {
        Shipment s = repo.findById(id).orElseThrow();
        s.markDelivered(clock.instant(), signer);
    }
}
```

**Where logic belongs:**

| Logic | Home | Why |
|---|---|---|
| Rules about one entity's own state | **The entity** | It owns the data, so it owns the rules |
| Rules about a value (format, arithmetic) | **The value object** | `Money.plus`, `TrackingCode` validation |
| Rules spanning several entities | **A domain service** | `QuoteCalculator` needs lane, tariff, and customer contract |
| Transactions, loading, saving, calling other systems | **An application service** | Orchestration, not decisions |
| HTTP, JSON, Kafka | **Controllers and consumers** | Protocol translation only (Chapter 3) |

**Law of Demeter, the practical version: talk to your neighbours, not their neighbours.**

```java
// Train wreck: this caller now depends on Shipment, Route, Leg, and Carrier,
// and breaks when any of them changes shape.
String name = shipment.getRoute().getLegs().get(0).getCarrier().getName();

// Ask the object that owns the knowledge.
String name = shipment.firstLegCarrierName();
```

**Rich models have a cost, and it is honest to name it.** Entities with behaviour are harder to serialise directly, and they tempt people to return them from controllers, exposing internals. The answer is the separation Chapter 57 describes: entities for writes and invariants, flat records for reads and API responses.

### 80.5.8 Objects across threads and instances

**An object's invariants hold inside one object, in one JVM, at one moment.** The tracking platform runs twelve instances of the scan consumer. Two of them can load the same shipment at the same time.

```
Instance A loads shipment 9f31 (status OUT_FOR_DELIVERY, version 7)
Instance B loads shipment 9f31 (status OUT_FOR_DELIVERY, version 7)
A: recordScan(DELIVERED)   -> valid from A's copy, status DELIVERED
B: recordScan(EXCEPTION)   -> valid from B's copy, status EXCEPTION
A saves. B saves. B's write wins.

A delivered shipment is now in EXCEPTION. Each object enforced the
invariant perfectly on its own copy, and the database got the wrong answer.
```

**The `@Version` field in Section 80.5.1 closes this.** Hibernate issues `UPDATE ... WHERE id = ? AND version = 7`; the second writer updates zero rows and gets an `OptimisticLockException`.

```java
@Component
public class ScanConsumer {

    @KafkaListener(topics = "carrier-scans")
    @Retryable(retryFor = OptimisticLockingFailureException.class,
               maxAttempts = 3, backoff = @Backoff(delay = 50))
    @Transactional
    public void onScan(CarrierScan scan) {
        Shipment s = repo.findByTrackingCode(scan.trackingCode()).orElseThrow();
        ScanOutcome outcome = s.recordScan(scan);   // rules run on FRESH state
        metrics.counter("scan.outcome", "type", outcome.getClass().getSimpleName()).increment();
    }
}
```

**On retry the shipment is reloaded, so the rules run against the state the other instance committed,** and the late `EXCEPTION` scan is correctly rejected because `DELIVERED` is terminal. The object provides the rule; the version column makes the rule hold across instances. Chapter 11 covers version columns as a reliability guard and Chapter 51 covers when you need a real distributed lock instead.

**Within one JVM, immutability is the cheapest thread safety there is.** `TrackingCode`, `Money`, and `ScanOutcome` are records and can be shared freely between threads. The `Shipment` entity is mutable, so it must never be shared between request threads: load it per request, inside a transaction, and let it go.

## 80.6 Architecture Diagram

The `Shipment` aggregate after Section 80.5's redesign.

```mermaid
classDiagram
    class Shipment {
        <<entity>>
        -UUID id
        -TrackingCode trackingCode
        -ShipmentStatus status
        -List~TrackingEvent~ events
        -long version
        +book(TrackingCode) Shipment$
        +recordScan(CarrierScan) ScanOutcome
        +markDelivered(Instant, String)
        +events() List~TrackingEvent~
        +customerVisibleEvents() List~TrackingEvent~
    }
    class ShipmentStatus {
        <<enumeration>>
        BOOKED
        PICKED_UP
        IN_TRANSIT
        OUT_FOR_DELIVERY
        DELIVERED
        EXCEPTION
        RETURNED
        +canMoveTo(ShipmentStatus) boolean
        +isTerminal() boolean
    }
    class TrackingCode {
        <<record>>
        +String value
    }
    class Money {
        <<record>>
        +BigDecimal amount
        +Currency currency
        +plus(Money) Money
    }
    class TrackingEvent {
        <<entity>>
        -Instant scannedAt
        -String depotCode
        +isInternal() boolean
    }
    class ScanOutcome {
        <<sealed interface>>
    }
    class Applied
    class IgnoredStale
    class IgnoredTerminal
    class Rejected
    class ServiceLevel {
        <<interface>>
        +promisedTransitTime() Duration
        +surcharge(Weight) Money
    }

    Shipment *-- TrackingEvent : owns, append only
    Shipment --> TrackingCode
    Shipment --> ShipmentStatus
    Shipment ..> ScanOutcome : returns
    ScanOutcome <|.. Applied
    ScanOutcome <|.. IgnoredStale
    ScanOutcome <|.. IgnoredTerminal
    ScanOutcome <|.. Rejected
    ServiceLevel ..> Money
```

```
                      +-------------------------------+
                      |  Shipment   <<entity>>        |
                      |  id, trackingCode, status,    |
                      |  events, version              |
                      |-------------------------------|
                      |  book(code)       (factory)   |
   callers  ------->  |  recordScan(scan) -> outcome  |   NO setters.
  (14 of them,        |  markDelivered(at, signer)    |   Every change is a
   one door)          |  events()  -> read-only view  |   named business event.
                      +-------------------------------+
                         |            |            |
              owns 1..*  |   uses     |   uses     |  returns
                         v            v            v
               TrackingEvent   ShipmentStatus   ScanOutcome <<sealed>>
               (append only)   (lifecycle as    Applied | IgnoredStale |
                               data, one place) IgnoredTerminal | Rejected

   VALUE OBJECTS (records, immutable, shareable across threads):
       TrackingCode   validated once, cannot exist invalid
       Money          amount + currency, mismatch throws
       Weight         positive by construction

   ACROSS INSTANCES: @Version column -> second writer fails -> reload, retry
```

## 80.7 Request Flow

A late "in transit" scan for a shipment that was delivered an hour ago, arriving at two instances at once with a genuine delivery scan.

```mermaid
sequenceDiagram
    participant K as Kafka (carrier-scans)
    participant A as ScanConsumer (instance A)
    participant B as ScanConsumer (instance B)
    participant R as ShipmentRepository
    participant DB as PostgreSQL

    K->>A: scan DELIVERED for TP4K2M9X0Q7A
    K->>B: scan IN_TRANSIT (late, 3 h old)
    A->>R: findByTrackingCode
    R->>DB: SELECT ... (version 7, OUT_FOR_DELIVERY)
    B->>R: findByTrackingCode
    R->>DB: SELECT ... (version 7, OUT_FOR_DELIVERY)
    A->>A: shipment.recordScan(DELIVERED) -> Applied
    B->>B: shipment.recordScan(IN_TRANSIT) -> IgnoredStale (older than last change)
    A->>DB: UPDATE ... SET status='DELIVERED', version=8 WHERE version=7
    DB-->>A: 1 row
    B->>DB: INSERT tracking_event; UPDATE ... SET version=8 WHERE version=7
    Note over B,DB: the new event dirties the shipment, so its version is checked
    DB-->>B: 0 rows -> OptimisticLockException
    Note over B: rollback, reload, retry
    B->>R: findByTrackingCode
    R->>DB: SELECT ... (version 8, DELIVERED)
    B->>B: shipment.recordScan(IN_TRANSIT) -> IgnoredTerminal
    B->>DB: INSERT tracking_event (history kept), UPDATE version=9 WHERE version=8
    DB-->>B: 1 row
    Note over A,B: status never regresses; history is complete;<br/>no second "delivered" notification, no double invoice
```

1. **Both consumers go through `recordScan`,** the only door into the shipment's status. There is no setter to call instead.
2. **The rules run inside the object,** so the stale check and the terminal check are applied identically on every instance and every code path.
3. **The late scan is still recorded in the history,** because the invariant is "status only moves forward", not "discard old information". Support can see that the depot sent it.
4. **The version column turns a race into a retry.** Instance B's write fails, it reloads the committed state, and the object's rules then reject the regression.
5. **Outcomes are values, so the consumer can count them.** A spike in `IgnoredStale` is how operations learns that a depot reconnected after an outage, without anyone reading logs.

## 80.8 Internal Components

| Concept | What it guarantees | Failure when misused | Guard |
|---|---|---|---|
| Encapsulation | State changes only through rule-enforcing methods | Public setters; the rule lives in 14 callers | No setters; methods named after business events |
| Invariant | A statement always true of the object | Never written down, so never enforced | Write the list; enforce each in one method |
| Defensive copy / read-only view | Callers cannot mutate internals | Returning the live collection (600,000 rows deleted) | `Collections.unmodifiableList`, or `List.copyOf` |
| Value object | Valid by construction, immutable, compared by value | Primitives everywhere; swapped arguments compile | Records with validating compact constructors |
| Entity identity | Equality survives state changes | `@Data` equality over mutable fields | `equals` on a stable id or business key |
| Abstraction | Callers depend on what, not how | Shallow wrappers that leak the implementation | Deep interfaces: small surface, large hidden body |
| Subtype polymorphism | New types added without touching callers | `switch` on type in nine places | Interface per varying concept |
| Sealed hierarchy | Compiler checks every case is handled | `default` branches hiding new cases | Exhaustive `switch` with no `default` |
| Inheritance | Reuse along a true "is a" relationship | Fragile base class; double counting | Composition by default; `final` unless designed for extension |
| Rich domain model | Decisions live with the data | Anemic entities, logic copied into services | Tell, don't ask |
| Optimistic locking | Invariants hold across instances | Lost updates between two valid in-memory copies | `@Version` plus reload and retry |

## 80.9 Production Example

**The Java Collections Framework is the most widely used object-oriented design most engineers will ever touch,** and it demonstrates almost every point in this chapter. Callers program against interfaces (`List`, `Map`, `Set`), which *Effective Java* Item 64 makes explicit as "refer to objects by their interfaces". Implementers get skeletal abstract classes (`AbstractList`, `AbstractMap`) whose documentation states precisely which methods must be implemented and which call which, which is what designing for inheritance looks like. And `Collections.unmodifiableList` returns a read-only view, the exact tool that would have stopped Section 80.1's `removeIf`.

**`java.time` replaced `java.util.Date` because mutability was the problem.** `Date` is mutable, so a `Date` returned from a getter could be changed by the caller, and the old date and calendar classes were notorious for thread-safety bugs (`SimpleDateFormat` held as a shared static field being the classic, as Chapter 3 noted). JSR-310, led by Stephen Colebourne and Oracle, designed `Instant`, `LocalDate`, `ZonedDateTime`, and `DateTimeFormatter` as immutable value types. It is the JDK's own admission that value objects should have been immutable from the start.

**Joshua Bloch's `InstrumentedHashSet`** in *Effective Java* is the canonical fragile base class demonstration, and Section 80.5.6 follows it. Bloch also notes that the JDK itself contains inheritance mistakes, citing `Stack` extending `Vector` and `Properties` extending `Hashtable`, where composition would have been correct. Chapter 81 returns to one of those in detail.

**Spring's `JdbcTemplate` chose composition over inheritance.** Instead of asking you to subclass a DAO base class and override hook methods, it takes callback objects (`RowMapper`, `PreparedStatementCreator`, `ResultSetExtractor`) and calls them. The template owns connection handling, exception translation, and resource cleanup; your code supplies the varying part as an object. It is the same structure as Section 80.5.6's wrapper, and it is why `JdbcTemplate` has stayed stable across two decades of Spring releases.

**Domain-Driven Design, by Eric Evans,** gave names to Section 80.5's ideas as they apply to business software: entities, value objects, aggregates that protect invariants, and domain services for logic that spans objects. Martin Fowler's short "AnemicDomainModel" and "TellDontAsk" articles describe the failure in Section 80.1 and its fix, and both are worth ten minutes.

## 80.10 Advantages

- **One rule, one place.** The lifecycle and the scan rules exist once, so fourteen callers cannot hold fourteen versions.
- **Invalid states become unrepresentable.** A `TrackingCode` that fails validation cannot exist, so no downstream code has to check.
- **Bugs fail loudly and early.** A caller mutating a read-only view gets an exception on the first test run, not 600,000 missing rows.
- **New types are new files.** A new service level or carrier is a class, not an edit to nine switches.
- **Compiler-checked handling.** Sealed outcomes force every caller to decide what to do with each case.
- **Immutable values are free thread safety.** No locks, no reasoning, no defensive copying of the values themselves.
- **Tests are small.** `Shipment.recordScan` can be tested with no database, no Spring, and no Kafka, because the rule lives in a plain object.

## 80.11 Limitations

- **Frameworks fight you.** JPA, Jackson, and some mapping libraries want default constructors and setters, and keeping a rich model clean takes deliberate effort.
- **Rich entities are awkward on the read side.** Rendering a list of 500 shipments through entities loads behaviour you do not need; Chapter 57's separate read model is usually the answer.
- **More types.** `TrackingCode`, `Money`, and `Weight` are three files where there were three `String` and `BigDecimal` fields.
- **Objects do not span processes.** An invariant enforced in memory does not hold across instances without a version column, a lock, or a single writer.
- **Polymorphism hides control flow.** "What happens when this is called" can require finding every implementation, which an IDE helps with and a code review does not.
- **Over-modelling is real.** Not every concept needs a class; a tracking page DTO with no rules is correctly a plain record.

## 80.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Encapsulated entity, no setters | One home per rule | Friction with frameworks; more methods | Rules scatter across every caller |
| Value objects | Validity by construction; no swapped arguments | More small types to write and map | Primitive obsession; validation repeated, inconsistently |
| Read-only views | Callers cannot corrupt internals | A wrapper per access | One careless helper edits persisted state |
| Interface plus implementations | New types without touching callers | Indirection; harder to trace | A switch on type in every method |
| Sealed hierarchy plus switch | New operations cheap; compiler checks cases | New types touch every switch | Unchecked `default` branches hide missing cases |
| Inheritance | Reuse with little code | Coupling to the parent's implementation | Duplication, or composition with forwarding code |
| Composition | Robust to the wrapped class changing | Forwarding boilerplate | Fragile base class bugs |
| Rich domain model | Decisions live with data | Harder serialisation; read paths need separate models | Anemic entities with logic copied into services |
| Optimistic locking | Invariants hold across instances | Retries under contention | Lost updates from two valid in-memory copies |

The trade at the centre: **you spend design effort up front deciding where each rule lives, in exchange for never having to find all the places a rule was copied.** Code without that decision is faster to write the first time and more expensive every time after.

## 80.13 Common Mistakes

- **`@Data` on entities,** generating setters for every field and an `equals` over mutable state.
- **Setters named after fields instead of methods named after events,** so `setStatus` can express any transition, legal or not.
- **Returning internal collections,** so callers edit persisted state through a getter.
- **Validation in controllers rather than in value objects,** so the Kafka consumer path skips it.
- **Primitive obsession:** `String` for codes, `BigDecimal` for both money and weight, `long` for both customer and shipment ids.
- **Inheritance for reuse** where there is no true substitutability, producing fragile base classes.
- **Deep hierarchies** (`AbstractBaseShipmentImpl` three levels down) where nobody can find which method runs.
- **Switching on type** instead of asking the object, repeated in many methods.
- **`default` branches on sealed types,** which defeat the exhaustiveness check that was the point.
- **Anemic models with "manager" services** making every decision about data they do not own.
- **Train wrecks** (`a.getB().getC().getD()`), coupling the caller to four classes.
- **Assuming in-memory invariants hold across instances** without a version column or lock.
- **Sharing mutable entities between threads,** for example caching a loaded `Shipment` in a singleton bean.

## 80.14 Interview Questions

1. What is encapsulation actually for? Answer without using the words "private" or "hiding".
2. What is the difference between an entity and a value object? Give an example of each from a logistics domain.
3. Why is `@Data` dangerous on a JPA entity? Name two separate problems.
4. Explain the fragile base class problem with a concrete example. How does composition fix it?
5. When is inheritance the right choice?
6. Interface or abstract class: how do you choose?
7. When would you use a sealed interface with pattern matching instead of polymorphic methods?
8. What is an anemic domain model, and why is it a problem?
9. What does "tell, don't ask" mean in practice?
10. Two service instances load the same entity and both apply valid changes. What goes wrong, and how do you prevent it?
11. Why are immutable objects thread safe?

## 80.15 Production Best Practices

- **Write down each entity's invariants** before writing its methods. If you cannot list them, the class has no reason to exist as an object.
- **No public setters on entities.** Name state changes after business events.
- **Keep lifecycle rules as data in one place,** such as an enum with allowed transitions.
- **Use records for value objects,** and validate in the compact constructor.
- **Return read-only views or copies of collections,** never the live internal list.
- **Base entity `equals` and `hashCode` on a stable identity,** never on mutable fields.
- **Default to interfaces;** add a skeletal abstract class only when implementations share real code.
- **Make classes `final` unless they are designed and documented for extension.**
- **Prefer composition over inheritance** for reuse.
- **Use sealed types for closed sets of outcomes,** and never add a `default` branch to their switches.
- **Return expected outcomes as values,** and reserve exceptions for broken contracts.
- **Add `@Version` to every entity that more than one instance may write,** and retry on conflict.
- **Separate read models from write entities** once read shapes diverge from the invariants (Chapter 57).

## 80.16 Summary

Object-oriented programming is usually taught as four pillars and an animal hierarchy, and that framing misses the part that matters in production. **An object exists to keep its own data consistent.** It bundles state with the only operations allowed to change that state, so that every rule about that data lives in one place and every caller gets it for free. Section 80.1's `Shipment` had private fields and public setters, which is syntactically object oriented and behaviourally a struct, and the rule that a delivered parcel never goes back in transit had nowhere to live. Fourteen call sites wrote the status directly, one of them wrote it wrongly, and 41,000 shipments regressed, producing duplicate notifications and double invoices.

**Encapsulation is invariant protection,** not field hiding. The redesigned entity has no setters; state changes through methods named after business events, the lifecycle is data in one enum, out-of-order scans return an outcome value rather than corrupting state, and the tracking history is exposed through a read-only view so a reporting helper can no longer delete persisted rows through a getter. **Value objects** extend the same idea to small concepts: a `TrackingCode` validated in its constructor cannot exist in an invalid form, `Money` refuses to add across currencies, and distinct types for weight and value turn a swapped argument from a customs incident into a compile error. **Entities** need equality based on stable identity, which is why generated `equals` over mutable fields breaks hash-based collections.

**Abstraction and polymorphism put seams where things vary.** A deep interface hides a large implementation behind a small surface. Subtype polymorphism removes switches on type when new types arrive often; sealed hierarchies with exhaustive switches handle the opposite case, a closed set of types with many operations, and the compiler checks every case. **Inheritance is the tightest coupling in the language,** because a subclass depends on its parent's implementation as well as its contract; the fragile base class problem is real, composition with forwarding avoids it, and classes not designed for extension should be `final`.

Finally, **an object's invariants hold within one object in one process.** With twelve consumer instances, two valid in-memory copies can produce an invalid stored result. A version column turns that race into a retry against fresh state, and the object's rules then do the rest. That combination, rules in the object and concurrency control at the storage boundary, is what this book's LLD case studies (Chapters 87 to 96) build on, and Chapter 81 gives the principles behind it their standard names.

## 80.17 Quick Revision Notes

- **An object = state + the behaviour that changes it + identity.** Its job is to keep its own data valid.
- **Encapsulation = invariant protection,** not "private fields". No setters; methods named after business events.
- **Tell, don't ask.** Rules live in the object, not in the caller.
- **Return read-only views of internal collections,** or copies. Never the live list.
- **Entity:** identity survives change; equality on a stable id. **Value object:** immutable, equality by value, use a `record`.
- **Never `@Data` on a JPA entity.** Mutable hash codes, setters everywhere, lazy-loading surprises.
- **Value objects kill primitive obsession** and make swapped arguments a compile error.
- **Deep abstraction:** small interface, large hidden implementation.
- **Interface by default;** abstract class as an optional skeleton behind it.
- **New types often -> polymorphic interface. New operations often -> sealed type + exhaustive switch.**
- **Inheritance couples to the parent's IMPLEMENTATION.** Fragile base class. Prefer composition; `final` unless designed for extension.
- **Anemic domain model** = procedural code wearing class syntax.
- **Law of Demeter:** no train wrecks.
- **In-memory invariants do not span instances.** `@Version` + reload + retry.
- **Immutable objects are thread safe by construction.**

## 80.18 Mini Quiz

1. Section 80.1's `Shipment` had every field private. Why did it still have no encapsulation?
2. A helper calls `shipment.getTrackingEvents().removeIf(...)` and rows vanish from the database. Explain the mechanism and the fix.
3. Why is putting a `Shipment` with Lombok `@Data` into a `HashSet` and then changing its status a bug?
4. A colleague writes `class CountingScanSet extends HashSet<CarrierScan>` and overrides both `add` and `addAll`. What goes wrong, and why does composition fix it?
5. When should you prefer a sealed interface with an exhaustive `switch` over polymorphic methods on an interface?
6. `quote(BigDecimal weight, BigDecimal value)` was called with the arguments swapped, and nothing failed until customs. What design change makes this impossible?
7. Each instance enforces the shipment lifecycle perfectly, yet a delivered shipment ends up in `EXCEPTION`. How, and what is the fix?

**Answers**

1. Because private fields with public setters for every one of them give any caller the power to put the object into any combination of values, including combinations that violate its rules. Encapsulation is not about whether the field is reachable by name; it is about whether every path that changes the state passes through code that enforces the invariants. A `setStatus` method can express a move from `DELIVERED` to `IN_TRANSIT` just as easily as a legal one, so the rule had to be re-implemented by every caller, and with fourteen callers one of them inevitably got it wrong. Replacing setters with methods named after business events, such as `recordScan` and `markDelivered`, gives the rule a single home that every caller must pass through.

2. The getter returned the entity's internal `List`, so the caller held a reference to the very collection Hibernate tracks. The relationship was mapped with `orphanRemoval = true`, which tells Hibernate that an element removed from the collection should be deleted from the database. The helper ran inside a transaction, so at flush time dirty checking saw the removals and issued deletes. The author believed they were filtering a report; they were editing persisted state through a back door. The fix is to never expose the live collection: return `Collections.unmodifiableList(events)` so mutation throws immediately, and provide a purpose-built method such as `customerVisibleEvents()` that returns a filtered copy for the legitimate need.

3. `@Data` generates `equals` and `hashCode` over all fields, including `status`. A `HashSet` places an element in a bucket based on its hash code at insertion time. When the status changes, the hash code changes, but the element stays in the old bucket, so `contains` computes the new hash, looks in a different bucket, and returns false, and `remove` silently does nothing. The set now holds an element it cannot find. An entity's identity must survive state changes, so its `equals` and `hashCode` should depend only on a stable identifier, such as a UUID assigned at construction or an immutable business key like the tracking code.

4. `HashSet` inherits `addAll` from `AbstractCollection`, which implements it by calling `add` for each element. That call dispatches to the subclass's overridden `add`, so every element is counted once in `addAll` and again in `add`, giving double the true count. The subclass silently depended on an implementation detail of its parent that is not part of the `Set` contract, and a JDK change to that detail would change the behaviour without any change to the subclass. A wrapper that implements `Set` and forwards to a held delegate depends only on the interface: when its `addAll` calls `delegate.addAll`, the delegate's internal calls go to the delegate's own `add`, not the wrapper's, so each element is counted exactly once regardless of how the delegate is implemented.

5. When the set of types is closed and stable but the set of operations over them keeps growing. `ScanOutcome` has four cases that change rarely, while many different callers want to interpret them differently: logging, metrics, notifications, the admin UI. Putting each of those operations as a method on the outcome types would force the outcome types to know about logging, metrics, and UI concerns. A sealed hierarchy keeps the types as plain data, and each operation is a `switch` in the caller that needs it, with the compiler refusing to compile if a case is missing. When new types arrive often and the operations are stable, as with service levels or carriers, the polymorphic interface wins because a new type is one new class and no existing code changes.

6. Replace the primitive parameters with value objects: `quote(Weight weight, Money declaredValue)`. The two arguments now have different types, so passing them in the wrong order is a compile error rather than a customs hold three days later. The value objects also carry their own validation, so a `Weight` cannot be zero or negative and a `Money` always has a currency, which removes a class of downstream checks. This is the cheapest bug prevention available in Java, because records make each type a few lines long.

7. Two instances loaded the same shipment at the same time, each saw `OUT_FOR_DELIVERY`, and each applied a transition that was legal from that state: one to `DELIVERED`, one to `EXCEPTION`. Both in-memory objects were valid. Both saved, and the last write won, overwriting the delivery. The invariant was enforced per object, but there were two objects representing one shipment. A version column fixes it: each update includes `WHERE version = n`, so the second writer updates zero rows and gets an optimistic lock exception. On retry it reloads the committed state, sees `DELIVERED`, and the object's own rules reject the move because `DELIVERED` is terminal. The object supplies the rule and the database supplies the atomicity.

## 80.19 Hands-on Exercise

**Part 1: reproduce the regression.** Build Section 80.1's `Shipment` with `@Data` and public setters, and a scan consumer that calls `setStatus` directly. Feed it a delivery scan followed by an older in-transit scan, and observe the status regress.

**Part 2: encapsulate.** Remove every setter. Write the invariant list for the shipment, then implement `book`, `recordScan`, and `markDelivered`, with the lifecycle as an enum of allowed transitions. Write unit tests for every illegal transition with no Spring context and no database.

**Part 3: break the back door.** Reproduce the `removeIf` deletion against a real PostgreSQL database with `orphanRemoval = true`. Count the deleted rows. Then return an unmodifiable view and confirm the same helper fails on its first run.

**Part 4: value objects.** Replace `String trackingCode`, `BigDecimal weight`, and `BigDecimal declaredValue` with records. Find every call site that no longer compiles, and note how many of them had the arguments in a suspicious order.

**Part 5: the fragile base class.** Implement `CountingScanSet extends HashSet` and confirm the double count. Rewrite it with composition and confirm it counts correctly over both `HashSet` and `TreeSet` delegates.

**Part 6: polymorphism versus sealed types.** Implement service levels both ways: as an interface with one class per level, and as a sealed hierarchy with switches in three operations. Add a new service level to each, then add a new operation to each, and record how many files changed in all four cases.

**Part 7: two instances, one shipment.** Run two consumer instances against the same database with no version column and send conflicting scans concurrently. Reproduce the lost update. Add `@Version` with retry and confirm the invariant holds under the same load.

## 80.20 Further Reading

- *Effective Java*, Joshua Bloch, third edition. Items 17 (minimise mutability), 18 (favour composition over inheritance, with the `InstrumentedHashSet` example), 19 (design and document for inheritance or else prohibit it), 10 and 11 (`equals` and `hashCode`), and 64 (refer to objects by their interfaces).
- *Domain-Driven Design*, Eric Evans. Entities, value objects, aggregates, and domain services, as they apply to business software.
- *Implementing Domain-Driven Design*, Vaughn Vernon. The practical companion, including aggregate design and optimistic concurrency.
- Martin Fowler's bliki articles "AnemicDomainModel" and "TellDontAsk".
- *A Philosophy of Software Design*, John Ousterhout, for deep versus shallow modules.
- *Object-Oriented Software Construction*, Bertrand Meyer, for invariants, preconditions, and postconditions as the foundation of class design.
- JEP 395 (Records), JEP 409 (Sealed Classes), and JEP 441 (Pattern Matching for switch), for the modern Java features used in this chapter.
- The Javadoc for `java.util.AbstractList` and `java.util.Collections.unmodifiableList`, as worked examples of designing for extension and of read-only views.
- Chapter 3 of this book for the LLD reasoning this chapter builds on, Chapter 57 for separating read models from write entities, Chapter 11 and Chapter 51 for version columns and locks across instances, Chapter 58 for entities rebuilt from events, and Chapters 81 to 85 for the principles and patterns that follow from this one.

---

**Next chapter: Chapter 81, SOLID Principles.** The five principles that name the instincts in this chapter and in Chapter 3: what "one reason to change" actually means, why a subclass that throws `UnsupportedOperationException` is a production incident, and why depending on abstractions is about who owns the interface rather than whether one exists.
