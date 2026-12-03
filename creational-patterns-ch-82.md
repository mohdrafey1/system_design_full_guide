# Chapter 82: Creational Patterns: Singleton, Factory, Builder

## 82.1 Problem Statement

In one month, the tracking platform's booking service has three incidents. None of them is in business logic. **All three are in how objects get created.**

**The constructor.** Bookings are created like this:

```java
new ShipmentRequest(customerId, originWarehouseId, destinationWarehouseId,
                    pickupFrom, pickupTo, weight, declaredValue,
                    serviceLevel, insured, signatureRequired, reference);
```

Eleven parameters. `originWarehouseId` and `destinationWarehouseId` are both `long`. `pickupFrom` and `pickupTo` are both `Instant`. A new bulk import endpoint for a retail customer passes the two warehouse ids in the wrong order. It compiles, it passes review, and its tests use the same warehouse for both. **2,740 shipments are booked backwards, and 2,740 pickup drivers arrive at recipients' front doors to collect parcels that are not there.**

**The `new`.** The carrier client is constructed directly wherever it is needed:

```java
CarrierClient client = new CarrierXClient(config.apiKey(), config.baseUrl());
```

It appears at **23 call sites**: booking, label printing, returns, rate lookups, cancellations, address validation, and the admin tool. When the contract for the Germany lanes moves to a different carrier, someone has to find and edit all 23. They find 22. The returns flow keeps generating labels for the old carrier, and **for 11 days, 1,900 returned parcels are refused at the depot** because the labels belong to a carrier that no longer collects from it.

**The singleton.** Rate cards are held in a hand-written singleton:

```java
public class RateCardCache {
    private static RateCardCache instance;
    private final Map<Lane, RateCard> cards = new HashMap<>();

    public static RateCardCache getInstance() {
        if (instance == null) instance = new RateCardCache();
        return instance;
    }
}
```

A scheduled thread updates the `HashMap` in place every 15 minutes while request threads read it. `HashMap` is not safe for concurrent writes and reads; a read during a resize can miss entries that are present. **About 0.4 percent of quotes fail intermittently for six weeks,** and nobody can reproduce it locally. Meanwhile the twelve service instances each refresh on their own schedule, so after a rate change **the same lane quotes two different prices for up to fifteen minutes depending on which instance answers.** And the test suite passes or fails depending on test order, because the static instance carries state from one test into the next.

**Creation is where coupling is born.** Every `new` names a concrete class, every constructor call encodes an argument order the compiler cannot check for same-typed values, and every `getInstance()` is a hidden global. Creational patterns exist to put those three decisions somewhere deliberate.

## 82.2 Why This Problem Exists

**Constructors have no names.** `new ShipmentRequest(a, b, c, ...)` tells the reader nothing about which argument is which. Java has no named parameters and no default values, so classes with many optional fields grow long constructors or many overloads.

**Value objects cannot separate values of the same kind.** Chapter 80's `Weight` and `Money` make a weight and a declared value impossible to swap. They cannot help with an origin and a destination, because both genuinely are warehouses.

**`new` hard-codes a concrete class into the caller.** A caller that writes `new CarrierXClient(...)` depends on CarrierX forever, and the knowledge of which carrier serves which lane is copied into every caller instead of living in one place.

**Global access is convenient.** `RateCardCache.getInstance()` works from anywhere with no wiring. That convenience is exactly the problem: dependencies become invisible, tests cannot substitute them, and lifecycle (when is it created, refreshed, discarded) is nobody's job.

**And "one instance" is ambiguous.** One per class loader, one per JVM, one per Spring container, and one per cluster are four different things. The tracking platform needed one rate card version per point in time across twelve instances, and the classic singleton gave it one mutable map per JVM.

## 82.3 Real World Analogy

**A car rental desk is a factory.** You ask for "a compact, automatic, for five days". You do not ask for a specific car by chassis number. The desk decides which vehicle you get, based on what is on the lot and which fleet supplier currently has the contract. When the rental company switches suppliers, customers keep asking for "a compact" and nothing about how they ask changes. Section 82.1's 23 call sites were 23 customers each walking into the car park and picking a car themselves.

**A sandwich order slip is a builder.** Bread, filling, cheese, extras, each written in a labelled box. Nobody confuses the bread box with the filling box, even though both are "a kind of food". The slip is checked at the counter before anything is made: no bread, no sandwich. You never receive half a sandwich assembled from an incomplete order. Section 82.1's eleven-argument constructor is shouting the order down a corridor in a fixed sequence and hoping the cook hears it in the same order.

**An airport control tower is a singleton, done properly.** There is exactly one per airport, not one in the world, and pilots do not find it by wandering the airfield; they are told its frequency. If the tower is replaced during renovation, pilots are given a new frequency and their procedures do not change. "One per airport, assigned and announced" is a Spring singleton bean. "One in the world, found by everyone directly" is `getInstance()`.

## 82.4 Simple Explanation

**Creational patterns decide how objects are made, so that callers do not have to.**

| Pattern | Problem it solves | Modern Java and Spring form | Danger |
|---|---|---|---|
| **Singleton** | Exactly one instance of something | A Spring bean in singleton scope, injected | The classic `getInstance()` is hidden global state |
| **Static factory method** | Constructors have no names and always return a new object of the exact class | `Money.of(...)`, `List.of(...)`, `TrackingCode.parse(...)` | Less discoverable than constructors |
| **Factory** | The caller should not choose the concrete class | A component that selects an implementation from a registry | A factory with one product is just indirection |
| **Abstract Factory** | Several related objects must come from the same family | One interface returning a matched set | Rigid when families do not really exist |
| **Builder** | Many parameters, many optional, some same-typed | `Shipment.builder().origin(a).destination(b).build()` | Builders that skip validation in `build()` |

**One decision per pattern:**

```
SINGLETON  decides HOW MANY        -> one, but let the container own it
FACTORY    decides WHICH CLASS     -> the caller asks for a role, not a type
BUILDER    decides HOW ASSEMBLED   -> named steps, validated once, then immutable
```

## 82.5 Technical Deep Dive

### 82.5.1 Singleton: the classic forms, and why to avoid them

**The classic singleton has two jobs: guarantee one instance, and provide global access to it.** The first is sometimes legitimate. The second is the problem.

The implementations, from worst to best, because you will meet all of them in existing code:

```java
// 1. Lazy, unsynchronised. Section 82.1's version. Two threads can both see
//    null and create two instances; and nothing about publication is safe.
public static RateCardCache getInstance() {
    if (instance == null) instance = new RateCardCache();
    return instance;
}

// 2. Double-checked locking. Correct ONLY with volatile (Java 5 and later).
//    Without volatile, another thread can see a non-null reference to an
//    object whose constructor has not finished.
private static volatile RateCardCache instance;
public static RateCardCache getInstance() {
    RateCardCache local = instance;
    if (local == null) {
        synchronized (RateCardCache.class) {
            local = instance;
            if (local == null) instance = local = new RateCardCache();
        }
    }
    return local;
}

// 3. Initialisation-on-demand holder. Lazy and thread safe with no locking,
//    because the JVM initialises a class exactly once, on first use.
public class RateCardCache {
    private RateCardCache() { }
    private static class Holder { static final RateCardCache INSTANCE = new RateCardCache(); }
    public static RateCardCache getInstance() { return Holder.INSTANCE; }
}

// 4. Enum singleton. Effective Java Item 3's recommendation: thread safe,
//    serialisation safe, and reflection cannot create a second instance.
public enum RateCardCache {
    INSTANCE;
    public RateCard forLane(Lane lane) { ... }
}
```

**All four share the real defect: every caller reaches for the instance by name.** That makes three things hard.

```
TESTING     A test cannot substitute a fake rate card source.
            Static state leaks from one test into the next, so test
            ORDER changes results (Section 82.1's flaky suite).

VISIBILITY  QuoteCalculator's constructor says it needs nothing, yet it
            depends on RateCardCache. Dependencies are hidden in the body.

LIFECYCLE   Who creates it, when it refreshes, when it shuts down, what
            happens on a config change: all implicit, all nobody's job.
```

**And "one" is per class loader, not per system.** In a servlet container with several applications, each has its own class loader and its own "singleton". Across twelve service instances there are twelve. **A singleton never guarantees a single source of truth across a fleet,** which is why Section 82.1's instances quoted different prices.

### 82.5.2 The singleton you actually want: a container-managed bean

Spring beans are singletons by default: **one instance per application context, created by the container and injected into whoever declares the dependency.** You keep "exactly one" and drop "global access".

```java
@Component
public class RateCardCache {

    private final RateCardRepository repository;

    // Readers see either the old map or the new one, never a half-built one.
    // The map itself is immutable, so concurrent reads need no locking.
    private volatile Map<Lane, RateCard> cards = Map.of();

    public RateCardCache(RateCardRepository repository) {
        this.repository = repository;
    }

    @PostConstruct
    void load() { refresh(); }

    @Scheduled(fixedDelayString = "${rates.refresh:PT1M}")
    public void refresh() {
        Map<Lane, RateCard> fresh = repository.loadAllActive();   // build off to the side
        this.cards = Map.copyOf(fresh);                           // publish atomically
    }

    public Optional<RateCard> forLane(Lane lane) {
        return Optional.ofNullable(cards.get(lane));
    }
}

@Component
public class QuoteCalculator {
    private final RateCardCache rates;                // the dependency is VISIBLE

    public QuoteCalculator(RateCardCache rates) {     // and replaceable in tests
        this.rates = rates;
    }
}
```

**Three fixes in that class:**

1. **Copy-on-write publication.** A new immutable map is built off to the side and swapped in with one `volatile` write. Readers never see a map being modified, which removes the 0.4 percent failures. This is the right shape whenever reads vastly outnumber writes.
2. **Constructor injection.** `QuoteCalculator` declares what it needs, and a test can hand it a `RateCardCache` built over an in-memory repository.
3. **The container owns lifecycle.** `@PostConstruct` loads it, `@Scheduled` refreshes it, and the context shutting down discards it.

**The fleet-wide inconsistency needs a different fix,** because no in-process object can solve a cross-process problem. Two options:

```
Option A: effective-dated rate cards (preferred)
  Each card has effective_from. Instances load upcoming cards ahead of time.
  A quote uses the card effective AT THE QUOTE'S TIMESTAMP.
  Every instance gives the same answer for the same instant, regardless
  of when it last refreshed. Consistency comes from data, not timing.

Option B: push invalidation
  Publish "rates changed" over Redis pub/sub or Kafka; every instance
  reloads on receipt. Shrinks the window from 15 minutes to seconds,
  but does not close it. Chapter 34 covers why.
```

**When a classic static singleton is still right:** stateless, immutable, process-wide utilities with no dependencies and nothing to substitute in tests, such as a precompiled `Pattern` constant or `Runtime.getRuntime()`. If it holds mutable state, talks to anything, or might need faking, make it a bean.

### 82.5.3 Static factory methods: named constructors

*Effective Java* Item 1: consider static factory methods instead of constructors. They fix several constructor limitations at once.

```java
public record TrackingCode(String value) {
    // Validation lives in the canonical constructor (Chapter 80).

    // A name that says what the input is and what happens to it.
    public static TrackingCode parse(String raw) {
        return new TrackingCode(raw.trim().toUpperCase(Locale.ROOT));
    }

    public static Optional<TrackingCode> tryParse(String raw) {
        try { return Optional.of(parse(raw)); }
        catch (IllegalArgumentException e) { return Optional.empty(); }
    }
}

public record Money(BigDecimal amount, Currency currency) {
    private static final Map<Currency, Money> ZEROS = new ConcurrentHashMap<>();

    public static Money of(String amount, String currencyCode) {
        return new Money(new BigDecimal(amount), Currency.getInstance(currencyCode));
    }

    // May return a CACHED instance: value objects are immutable, so sharing is safe.
    public static Money zero(Currency c) {
        return ZEROS.computeIfAbsent(c, k -> new Money(BigDecimal.ZERO, k));
    }
}
```

**What static factories can do that constructors cannot:**

| Capability | Example |
|---|---|
| **Have a name** | `Duration.ofDays(2)` versus a constructor taking a number and a unit |
| **Return a cached instance** | `Integer.valueOf(42)` returns a cached object for -128 to 127; `Boolean.valueOf` never allocates |
| **Return a subtype** | `EnumSet.noneOf` returns a `RegularEnumSet` for up to 64 constants and a `JumboEnumSet` above that |
| **Hide the implementation class entirely** | `List.of(...)` returns internal immutable list classes callers never name |
| **Return `Optional` or a result type** | `tryParse` instead of a constructor that can only throw |

**Naming conventions, so readers know what to expect:** `of` and `valueOf` for conversion from parameters, `from` for conversion from another type, `parse` for strings, `getInstance` for a possibly shared instance, `newInstance` or `create` for a guaranteed new one.

### 82.5.4 Factory: the caller asks for a role, not a class

Section 82.1's 23 call sites each decided which carrier client to construct. **The decision about which carrier serves which lane is one piece of knowledge, and it was copied 23 times.** A factory gives it one home.

```java
public interface CarrierClient {
    CarrierCode code();
    Label createLabel(Shipment shipment);
    Money rate(Lane lane, ChargeableBasis basis);
    void cancel(CarrierReference ref);
}

@Component
public class CarrierClientFactory {

    private final Map<CarrierCode, CarrierClient> byCode;
    private final LaneAssignments assignments;          // lane -> carrier, from the DB

    // Spring injects every CarrierClient bean. Adding a carrier is a new class.
    public CarrierClientFactory(List<CarrierClient> clients, LaneAssignments assignments) {
        this.byCode = clients.stream()
            .collect(Collectors.toUnmodifiableMap(CarrierClient::code, c -> c));
        this.assignments = assignments;
    }

    public CarrierClient forLane(Lane lane) {
        CarrierCode code = assignments.carrierFor(lane, ShipmentDirection.OUTBOUND);
        return require(code);
    }

    public CarrierClient forReturn(Lane lane) {
        CarrierCode code = assignments.carrierFor(lane, ShipmentDirection.RETURN);
        return require(code);
    }

    private CarrierClient require(CarrierCode code) {
        CarrierClient client = byCode.get(code);
        if (client == null) throw new IllegalStateException("no client for carrier " + code);
        return client;
    }
}
```

```java
// Every one of the 23 call sites now reads like this:
CarrierClient carrier = carriers.forReturn(shipment.lane());
Label label = carrier.createLabel(shipment);
```

**Moving the Germany lanes is now a row update in `lane_assignments`,** with no code change at all, and the returns flow cannot be missed because it asks the same factory. Note that `forReturn` is its own method: the factory makes the outbound-versus-return distinction explicit, where the old code buried it in whichever call site happened to be in the returns package.

**Vocabulary, because the names are used loosely:**

```
STATIC FACTORY METHOD   a static method that creates instances (82.5.3)

SIMPLE FACTORY          an object whose method picks and returns an implementation
                        (CarrierClientFactory above). Not a GoF pattern, the
                        most common one in practice.

FACTORY METHOD (GoF)    a superclass defines the algorithm and calls an abstract
                        create method; SUBCLASSES decide the concrete product.

ABSTRACT FACTORY (GoF)  an interface for creating a FAMILY of related objects
                        that must be used together (82.5.5).
```

The GoF Factory Method, for completeness, because it appears in frameworks:

```java
// The report sequence is fixed; the subclass decides which exporter is created.
public abstract class ManifestReport {
    public final byte[] generate(List<Shipment> shipments) {
        ManifestExporter exporter = createExporter();      // the factory method
        exporter.header(depot());
        shipments.forEach(exporter::row);
        return exporter.finish();
    }
    protected abstract ManifestExporter createExporter();
    protected abstract DepotCode depot();
}
```

It is inheritance-based, so Chapter 80's fragile base class caveats apply. In Spring code, injecting a `ManifestExporter` or a `Supplier<ManifestExporter>` into a final class usually achieves the same thing with composition.

### 82.5.5 Abstract Factory: families that must match

**Some objects only work in matched sets.** Each carrier integration needs three collaborators: a rate client, a label generator, and a tracking event parser. A CarrierX label with a CarrierY tracking parser produces tracking numbers the parser cannot read. Choosing each one independently, in different places, makes mismatches possible.

```java
// One interface, one method per member of the family.
public interface CarrierIntegration {
    CarrierCode code();
    RateClient rates();
    LabelGenerator labels();
    TrackingEventParser trackingParser();
}

@Component
class CarrierXIntegration implements CarrierIntegration {
    private final CarrierXHttpClient http;          // shared by all three members

    CarrierXIntegration(CarrierXHttpClient http) { this.http = http; }

    public CarrierCode code()                       { return CarrierCode.CARRIER_X; }
    public RateClient rates()                       { return new CarrierXRateClient(http); }
    public LabelGenerator labels()                  { return new CarrierXLabelGenerator(http); }
    public TrackingEventParser trackingParser()     { return new CarrierXEventParser(); }
}

// The caller gets the whole family from one choice, so the members match.
CarrierIntegration carrier = integrations.forLane(lane);
Label label = carrier.labels().generate(shipment);
// ... later, scans for that label are parsed by carrier.trackingParser()
```

**The JDK uses this shape** in `javax.xml.parsers.DocumentBuilderFactory`, which returns a parser implementation chosen at runtime, and JDBC follows it loosely: a driver's `Connection` creates `Statement` and `PreparedStatement` objects that belong to that same driver. You never construct a PostgreSQL statement and hand it to an Oracle connection, because the connection is the factory for its own family.

**Do not reach for Abstract Factory when the members do not need to match.** If any rate client works with any label generator, independent factories or plain injection are simpler.

### 82.5.6 Builder: named, validated, immutable

**Builders solve three problems at once:** too many constructor parameters, same-typed parameters that can be swapped, and objects that must be complete and valid before anyone can see them.

The two alternatives a builder replaces, and what is wrong with each:

```java
// Telescoping constructors: one per combination of optional fields.
// Still positional, still swappable, and it explodes combinatorially.
ShipmentRequest(long customer, long origin, long destination)
ShipmentRequest(long customer, long origin, long destination, boolean insured)
ShipmentRequest(long customer, long origin, long destination, boolean insured, boolean signature)
// ...

// JavaBeans: a no-arg constructor and setters. Readable, but the object is
// visible in an INCOMPLETE state between the calls, it cannot be immutable,
// and nothing checks that required fields were set at all.
ShipmentRequest r = new ShipmentRequest();
r.setOrigin(destination);   // still swappable, just more readable about it
r.setCustomerId(42);
// forgot setDestination: discovered at the depot
```

The builder:

```java
public final class ShipmentRequest {
    private final CustomerId customer;
    private final WarehouseId origin;
    private final WarehouseId destination;
    private final TimeWindow pickupWindow;
    private final Weight weight;
    private final Money declaredValue;
    private final ServiceLevel serviceLevel;
    private final boolean insured;
    private final boolean signatureRequired;
    private final String customerReference;

    private ShipmentRequest(Builder b) {
        this.customer = b.customer;
        this.origin = b.origin;
        this.destination = b.destination;
        this.pickupWindow = b.pickupWindow;
        this.weight = b.weight;
        this.declaredValue = b.declaredValue;
        this.serviceLevel = b.serviceLevel;
        this.insured = b.insured;
        this.signatureRequired = b.signatureRequired;
        this.customerReference = b.customerReference;
    }

    public static Builder builder() { return new Builder(); }

    public static final class Builder {
        private CustomerId customer;
        private WarehouseId origin;
        private WarehouseId destination;
        private TimeWindow pickupWindow;
        private Weight weight;
        private Money declaredValue;
        private ServiceLevel serviceLevel = ServiceLevel.STANDARD;   // defaults live here
        private boolean insured = false;
        private boolean signatureRequired = false;
        private String customerReference;

        private Builder() { }

        public Builder customer(CustomerId c)           { this.customer = c; return this; }
        public Builder from(WarehouseId origin)         { this.origin = origin; return this; }
        public Builder to(WarehouseId destination)      { this.destination = destination; return this; }
        public Builder pickupBetween(Instant start, Instant end) {
            this.pickupWindow = new TimeWindow(start, end);   // TimeWindow validates start < end
            return this;
        }
        public Builder weight(Weight w)                 { this.weight = w; return this; }
        public Builder declaredValue(Money v)           { this.declaredValue = v; return this; }
        public Builder serviceLevel(ServiceLevel s)     { this.serviceLevel = s; return this; }
        public Builder insured()                        { this.insured = true; return this; }
        public Builder signatureRequired()              { this.signatureRequired = true; return this; }
        public Builder reference(String ref)            { this.customerReference = ref; return this; }

        // ONE place where the whole object is checked. Nobody ever sees an
        // invalid ShipmentRequest, because one cannot be constructed.
        public ShipmentRequest build() {
            List<String> missing = new ArrayList<>();
            if (customer == null)     missing.add("customer");
            if (origin == null)       missing.add("origin");
            if (destination == null)  missing.add("destination");
            if (pickupWindow == null) missing.add("pickupWindow");
            if (weight == null)       missing.add("weight");
            if (!missing.isEmpty()) {
                throw new IllegalStateException("ShipmentRequest missing: " + missing);
            }
            if (origin.equals(destination)) {
                throw new IllegalStateException("origin and destination are the same warehouse");
            }
            if (insured && declaredValue == null) {
                throw new IllegalStateException("insured shipments need a declared value");
            }
            return new ShipmentRequest(this);
        }
    }
}
```

```java
// The call site from Section 82.1, rewritten. Swapping origin and destination
// now requires writing .from(destination).to(origin), which a reviewer reads.
ShipmentRequest request = ShipmentRequest.builder()
    .customer(customerId)
    .from(row.originWarehouse())
    .to(row.destinationWarehouse())
    .pickupBetween(row.pickupStart(), row.pickupEnd())
    .weight(Weight.kg(row.weightKg()))
    .signatureRequired()
    .build();
```

**What the builder bought, mapped to the incident:** names at the call site for every argument (the swap becomes visible in review), defaults in one place, cross-field rules such as "origin differs from destination" and "insured needs a value" enforced in `build()`, and an immutable result that can be shared across threads.

**Step builders** go further and make required fields a compile-time guarantee: `builder()` returns an interface with only `customer(...)`, which returns an interface with only `from(...)`, and so on until the optional fields and `build()` appear. It is worth it for objects built in many places by many teams, and overkill for objects built in two.

**Lombok's `@Builder` saves the typing and has three traps:**

```java
@Builder
public class ShipmentRequest {
    private boolean signatureRequired = true;   // TRAP 1: IGNORED by the builder.
                                                // Without @Builder.Default the
                                                // builder leaves it false.
    @Builder.Default
    private ServiceLevel serviceLevel = ServiceLevel.STANDARD;   // correct
}
// TRAP 2: no required-field checks. .build() happily returns nulls.
//         Add validation in a constructor annotated with @Builder, or
//         write the build() checks yourself.
// TRAP 3: @Builder on a class generates an all-args constructor, so the
//         positional constructor you were escaping still exists.
```

**Test data builders** are the most underrated use of the pattern. Tests need valid objects with one or two interesting fields; a builder preloaded with sensible defaults lets each test state only what matters to it.

```java
public final class Shipments {
    public static ShipmentRequest.Builder aShipmentRequest() {
        return ShipmentRequest.builder()
            .customer(new CustomerId(1))
            .from(new WarehouseId(10))
            .to(new WarehouseId(20))
            .pickupBetween(Instant.parse("2026-03-02T09:00:00Z"),
                           Instant.parse("2026-03-02T12:00:00Z"))
            .weight(Weight.kg(2));
    }
}

@Test
void insured_shipment_requires_declared_value() {
    assertThatThrownBy(() -> aShipmentRequest().insured().build())
        .hasMessageContaining("declared value");
}
```

Had the bulk import tests used distinct origin and destination warehouses, as this default builder does, the swap in Section 82.1 would have failed a test before it reached a driver.

### 82.5.7 Creation and lifecycle in Spring

**The Spring container is itself a factory,** and most creational decisions in a Spring Boot service are really scope decisions.

| Scope | Instances | Use for | Trap |
|---|---|---|---|
| `singleton` (default) | One per application context | Stateless services, clients, caches with safe publication | Mutable fields shared by all threads (Chapter 3) |
| `prototype` | New on every lookup | Stateful helpers, builders | Injected into a singleton, it is created **once** |
| `request` | One per HTTP request | Request-scoped context | Unavailable on Kafka consumer threads |
| `session` | One per HTTP session | Rarely appropriate in stateless services (Chapter 23) | Ties users to instances |

**The prototype-in-singleton trap:**

```java
@Component @Scope("prototype")
class ManifestAccumulator { private final List<Row> rows = new ArrayList<>(); }

@Component
class ManifestJob {
    // BUG: injected once when ManifestJob is created. Every run shares
    // one accumulator, and rows pile up across runs.
    private final ManifestAccumulator acc;

    // FIX: ask the container for a fresh one each time.
    private final ObjectProvider<ManifestAccumulator> accumulators;

    void run() {
        ManifestAccumulator fresh = accumulators.getObject();
        // ...
    }
}
```

**`@Bean` methods are factory methods,** and they are the right place for creation logic that does not belong in the class being created, such as configuring a third-party client:

```java
@Configuration
class CarrierConfig {
    @Bean
    CarrierXHttpClient carrierXHttpClient(CarrierXProperties props, RestClient.Builder rest) {
        return new CarrierXHttpClient(rest
            .baseUrl(props.baseUrl())
            .defaultHeader("X-Api-Key", props.apiKey())
            .build());
    }
}
```

**Object pools are a creational pattern you should almost never write.** Allocation in a modern JVM is extremely cheap, and pooling ordinary objects adds contention and stale-state bugs. Pool only objects that are genuinely expensive to create and hold external resources: database connections (HikariCP), threads (`ExecutorService`), and HTTP connections (the client's connection manager). Those pools already exist; use them.

### 82.5.8 Choosing

```
Need exactly one, process-wide, with dependencies or state?
    -> Spring singleton bean, injected. Not getInstance().

Need exactly one, stateless, immutable, no dependencies?
    -> static final constant or enum. Fine.

Constructor would benefit from a name, caching, or returning a subtype?
    -> static factory method.

Caller should not know which implementation it gets?
    -> factory (registry of injected implementations, selected by key).

Several objects must come from the same family?
    -> abstract factory.

More than about four parameters, optional fields, same-typed fields,
or cross-field validation?
    -> builder, validating in build(), producing an immutable object.
```

## 82.6 Architecture Diagram

```mermaid
classDiagram
    class BookingService {
        -CarrierIntegrations integrations
        -RateCardCache rates
        +book(ShipmentRequest) Booking
    }
    class ShipmentRequest {
        <<immutable>>
        +builder() Builder$
    }
    class Builder {
        +from(WarehouseId) Builder
        +to(WarehouseId) Builder
        +weight(Weight) Builder
        +insured() Builder
        +build() ShipmentRequest
    }
    class CarrierIntegrations {
        <<factory>>
        -Map~CarrierCode,CarrierIntegration~ byCode
        -LaneAssignments assignments
        +forLane(Lane) CarrierIntegration
        +forReturn(Lane) CarrierIntegration
    }
    class CarrierIntegration {
        <<abstract factory>>
        +rates() RateClient
        +labels() LabelGenerator
        +trackingParser() TrackingEventParser
    }
    class CarrierXIntegration
    class CarrierYIntegration
    class RateCardCache {
        <<singleton bean>>
        -volatile Map~Lane,RateCard~ cards
        +forLane(Lane) Optional~RateCard~
        +refresh()
    }
    class LaneAssignments {
        +carrierFor(Lane, Direction) CarrierCode
    }

    ShipmentRequest *-- Builder : built by
    BookingService ..> ShipmentRequest : receives
    BookingService --> CarrierIntegrations
    BookingService --> RateCardCache
    CarrierIntegrations --> LaneAssignments
    CarrierIntegrations --> CarrierIntegration
    CarrierIntegration <|.. CarrierXIntegration
    CarrierIntegration <|.. CarrierYIntegration
```

```
  BULK IMPORT / API
        |
        |  ShipmentRequest.builder()
        |     .from(origin).to(destination)    <- named: a swap is visible
        |     .pickupBetween(...).weight(...)
        |     .build()                         <- validated ONCE, then immutable
        v
  BookingService
        |                          \
        |                           \  injected, not getInstance()
        v                            v
  CarrierIntegrations  (factory)    RateCardCache  (singleton BEAN)
    lane -> carrier from DB           volatile immutable map,
    forLane / forReturn               swapped atomically on refresh,
        |                             effective-dated cards so all
        v                             12 instances agree per instant
  CarrierIntegration  (abstract factory)
    +----------------+------------------+
    | rates()        | labels()         | trackingParser()
    +----------------+------------------+
      all three from ONE carrier: they always match

  Move a lane to a new carrier = one row in lane_assignments. Zero code.
  Add a carrier = one new CarrierIntegration class. Zero edits.
```

## 82.7 Request Flow

A bulk import row becomes a booking with a label.

```mermaid
sequenceDiagram
    participant IMP as BulkImportController
    participant B as ShipmentRequest.Builder
    participant BS as BookingService
    participant RC as RateCardCache (bean)
    participant F as CarrierIntegrations (factory)
    participant LA as LaneAssignments
    participant CI as CarrierYIntegration
    participant LG as CarrierYLabelGenerator

    IMP->>B: builder().from(W10).to(W20).pickupBetween(..).weight(2 kg)
    IMP->>B: build()
    B->>B: validate: required fields, origin != destination
    B-->>IMP: immutable ShipmentRequest
    IMP->>BS: book(request)
    BS->>RC: forLane(W10 to W20)
    RC-->>BS: RateCard effective at request time
    BS->>F: forLane(lane)
    F->>LA: carrierFor(lane, OUTBOUND)
    LA-->>F: CARRIER_Y (row updated last week)
    F-->>BS: CarrierYIntegration
    BS->>CI: labels()
    CI-->>BS: CarrierYLabelGenerator
    BS->>LG: generate(shipment)
    LG-->>BS: Label (CarrierY format)
    BS-->>IMP: Booking + label
```

1. **The builder names every field,** so `from` and `to` cannot be swapped silently.
2. **`build()` validates the whole object once,** including cross-field rules no constructor of the old shape could express clearly.
3. **The rate card comes from an injected bean,** read without locks from an immutable map, and selected by effective date so every instance prices this instant identically.
4. **The factory decides the carrier from data,** so last week's lane move needed no deployment.
5. **The abstract factory supplies the label generator from the same family** as the rate client and the tracking parser, so the label and the later scans match.

## 82.8 Internal Components

| Component | Decides | Failure when absent or misused | Guard |
|---|---|---|---|
| Classic singleton (`getInstance`) | How many, plus global access | Hidden dependencies, order-dependent tests, unsafe lazy init | Prefer a container-managed bean |
| Singleton bean | How many, container-owned | Mutable fields shared by every thread | Immutable state, or copy-on-write with `volatile` |
| Copy-on-write publication | How readers see updates | In-place `HashMap` mutation under concurrent reads | Build new, publish with one `volatile` write |
| Effective-dated data | Fleet-wide consistency | Instances disagree after a refresh | Select by timestamp, not by refresh time |
| Static factory method | Naming, caching, subtype choice | Constructors that cannot explain themselves | `of`, `from`, `parse`, `tryParse` |
| Factory (registry) | Which implementation | `new ConcreteClass` copied to every call site | `List<Interface>` injection plus a selection key |
| Abstract factory | Which family | Mismatched collaborators from different vendors | One interface returning all members |
| Builder | How a complex object is assembled | Positional swaps; half-built objects | Named steps; validation in `build()`; immutable result |
| Test data builder | Valid defaults for tests | Tests with identical origin and destination hide swaps | Distinct, realistic defaults |
| Spring scopes | Instance lifetime | Prototype injected into singleton once | `ObjectProvider<T>` |

## 82.9 Production Example

**The JDK's newer APIs use builders and static factories almost exclusively.** `java.net.http.HttpClient.newBuilder()` configures timeouts, redirect policy, and executors before producing an immutable client; `HttpRequest.newBuilder()` does the same for requests. `List.of`, `Map.of`, and `Set.of` are static factories that return internal immutable implementations callers never name. `Integer.valueOf` returns cached instances for small values, which is why `Integer` comparison with `==` appears to work for small numbers and fails for large ones, a classic interview trap that comes directly from a static factory's caching.

**`EnumSet` is *Effective Java*'s showcase for returning a subtype.** `EnumSet.noneOf` and its siblings return a `RegularEnumSet`, backed by a single `long`, when the enum has 64 or fewer constants, and a `JumboEnumSet` backed by a `long[]` otherwise. Callers only ever see `EnumSet`, so the JDK could add or remove implementations without breaking anyone.

**Protocol Buffers generate a builder for every message type,** and the built messages are immutable. That choice is what makes protobuf messages safe to share between threads and cache, and it is the same shape as Section 82.5.6 generated by a compiler. Chapter 70 covers protobuf in the context of gRPC.

**Spring itself is the factory pattern at scale.** `BeanFactory` and `ApplicationContext` create, configure, and wire every object in the application, and `FactoryBean` lets a bean be a factory for another object. Spring's own HTTP client APIs, `RestClient.builder()` and `WebClient.builder()`, follow the builder pattern, and Spring Boot pre-configures a builder bean so that applications start from consistent defaults.

**`Runtime.getRuntime()` is a legitimate classic singleton.** There is genuinely one runtime per JVM, it has no dependencies to inject, and nobody needs to substitute it in a test of business logic. It is a useful contrast to Section 82.1's rate card cache, which had state, a refresh cycle, and a fleet-wide consistency requirement, and was therefore never a good candidate.

## 82.10 Advantages

- **One place decides which implementation is used,** so a vendor change is a data change or one new class.
- **Families of collaborators always match,** because they come from one factory.
- **Complex objects are valid by construction** and immutable afterwards.
- **Call sites name every argument,** so swaps become visible in review.
- **Container-managed singletons are injectable,** so tests can substitute them and dependencies are visible in constructors.
- **Static factories can cache, name, and hide implementations,** which constructors cannot.
- **Test data builders make tests short and realistic,** stating only the fields that matter.

## 82.11 Limitations

- **Builders are verbose to write by hand,** and generated ones (Lombok) have their own traps.
- **Factories add a level of indirection;** "which class actually runs" requires looking up configuration or data.
- **Abstract factories are rigid** when a new member is added to the family: every implementation must change.
- **Singleton beans are still shared across threads,** so their state still needs concurrency design.
- **No in-process pattern provides fleet-wide consistency.** That takes data design or messaging.
- **Static factory methods are less discoverable** than constructors in an IDE and in documentation.
- **Over-use is common:** a factory with one product, or a builder for a three-field record, adds code and buys nothing.

## 82.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Builder | Named, validated, immutable construction | Boilerplate; a second class | Positional swaps; half-built objects |
| Constructor or record | Shortest code | Positional arguments | Fine below about four parameters, risky above |
| Lombok `@Builder` | No hand-written builder | Ignored field defaults; no required checks | Hand-written builder, or validation in the constructor |
| Static factory method | Names, caching, subtype freedom | Less discoverable | Constructors that always allocate and cannot explain themselves |
| Registry factory | Implementation chosen in one place, from data | Indirection | `new` scattered across call sites |
| Abstract factory | Matched families | Adding a member touches every family | Mismatched collaborators possible |
| Singleton bean | One instance, injectable, container lifecycle | Shared across threads | Global `getInstance()` and hidden dependencies |
| Classic static singleton | Zero wiring | Untestable, hidden, order-dependent tests | Acceptable only for stateless constants |
| Copy-on-write publication | Lock-free consistent reads | A full copy per update | Data races on shared mutable maps |

The trade at the centre: **creational patterns move a decision out of every caller into one place, and charge you an indirection for it.** That is worth it exactly when the decision is made in many places or changes over time, which is true of carrier selection and false of most three-field value objects.

## 82.13 Common Mistakes

- **`getInstance()` for anything with state or dependencies,** instead of a bean.
- **Lazy singletons without `volatile` or a holder class,** publishing partially constructed objects.
- **Mutating a shared map in place** while other threads read it.
- **Assuming a singleton is one per system,** when it is one per class loader and twelve per fleet.
- **`new ConcreteVendorClient(...)` at every call site,** so a vendor change is a search-and-edit project.
- **Choosing family members independently,** producing labels and parsers from different carriers.
- **Long positional constructors** with several parameters of the same type.
- **JavaBeans setters for objects that must be complete,** exposing them in invalid intermediate states.
- **Builders that do not validate in `build()`,** which is most of the point.
- **Lombok field initialisers without `@Builder.Default`,** silently replaced by zero values.
- **Test fixtures with unrealistic defaults,** such as the same warehouse for origin and destination.
- **Prototype beans injected into singletons,** created once instead of per use.
- **Hand-written object pools** for objects that are cheap to allocate.
- **A factory or builder for a class with one implementation and three fields.**

## 82.14 Interview Questions

1. What is wrong with the classic Singleton pattern? When is it still acceptable?
2. Write a thread-safe lazy singleton in Java. Why does double-checked locking need `volatile`?
3. What is the difference between a Spring singleton bean and a classic singleton?
4. A singleton cache gives different answers on different instances. Why, and how do you fix it?
5. What advantages do static factory methods have over constructors?
6. Explain the difference between a simple factory, the Factory Method pattern, and Abstract Factory.
7. When would you use Abstract Factory rather than separate factories?
8. When should you use a builder instead of a constructor? Why validate in `build()`?
9. What are the pitfalls of Lombok's `@Builder`?
10. What happens when a prototype-scoped bean is injected into a singleton?
11. When is an object pool a good idea?

## 82.15 Production Best Practices

- **Let the Spring container own singletons;** inject them through constructors.
- **Keep singleton bean state immutable,** or publish updates with copy-on-write through a `volatile` field.
- **Design fleet-wide consistency in the data** (effective dates, versions), not in object lifetimes.
- **Use static factories with conventional names** (`of`, `from`, `parse`) for value objects.
- **Select implementations in one factory** fed by injected `List<Interface>` and a configuration or database key.
- **Use an abstract factory only where family members must match.**
- **Use a builder above about four parameters,** or whenever two parameters share a type.
- **Validate required fields and cross-field rules in `build()`,** and make the result immutable.
- **Use test data builders with realistic, distinct defaults.**
- **With Lombok, use `@Builder.Default`** and add explicit validation.
- **Use `ObjectProvider<T>` for per-use instances** inside singletons.
- **Never hand-write a pool** for cheap objects; use the pools the platform already provides for connections and threads.

## 82.16 Summary

Creational patterns decide how objects come into existence, and Section 82.1 shows why that decision deserves design: an eleven-argument constructor sent 2,740 drivers to the wrong addresses, a concrete class constructed at 23 call sites left 1,900 returns with labels for the wrong carrier, and a hand-written singleton produced six weeks of unreproducible quote failures and prices that differed by instance. **Creation is where coupling is born,** and these patterns move each creation decision out of every caller and into one deliberate place.

**The classic Singleton bundles two things,** a guarantee of one instance and global access to it, and the second is the defect. It hides dependencies, makes tests order-dependent, leaves lifecycle to nobody, and only ever means one per class loader. The correct implementations (holder class, enum, double-checked locking with `volatile`) fix thread safety, not those problems. **A Spring singleton bean keeps "one instance" and replaces global access with injection.** Its state still needs care: an immutable map swapped through a `volatile` field gives lock-free consistent reads. Cross-instance consistency is a data problem, solved with effective-dated rate cards or push invalidation, never with an in-process object.

**Factories make the caller ask for a role rather than a class.** Static factory methods give constructors names, caching, and the freedom to return subtypes. A registry factory built from injected implementations turns carrier selection into one lookup driven by data, so moving a lane is a row update and the returns flow cannot be forgotten. An abstract factory hands out a matched family of collaborators, so a label and the parser for its scans always come from the same carrier.

**Builders make complex construction named, validated, and immutable.** Every argument is labelled at the call site, defaults live in one place, and `build()` enforces required fields and cross-field rules before anyone can see the object. Lombok's `@Builder` removes the typing and needs `@Builder.Default` and explicit validation to be safe. Test data builders with realistic defaults would have caught the swapped warehouses before production. Used where a decision is made in many places or changes over time, these patterns pay for their indirection many times over; used on a three-field record with one implementation, they are noise.

## 82.17 Quick Revision Notes

- **Creation is where coupling is born:** `new` names a class; positional args hide meaning; `getInstance()` hides a dependency.
- **Classic singleton = one instance + GLOBAL ACCESS. The global access is the defect.**
- **Thread-safe lazy singleton:** holder class, enum, or double-checked locking WITH `volatile`.
- **One per class loader, not per system.** Twelve instances = twelve singletons.
- **Use a Spring singleton bean,** injected. Keep state immutable; publish with copy-on-write and `volatile`.
- **Fleet consistency is a DATA problem:** effective-dated records, or push invalidation.
- **Static factories:** named, can cache (`Integer.valueOf`), can return subtypes (`EnumSet`), can hide classes (`List.of`).
- **Registry factory:** inject `List<Interface>`, map by key, select from config or DB.
- **Factory Method (GoF):** subclass decides the product. **Abstract Factory:** a matched FAMILY.
- **Builder:** above about four params or any same-typed params. Validate in `build()`. Immutable result.
- **Lombok `@Builder`:** needs `@Builder.Default`; no required-field checks.
- **Test data builders** with realistic, distinct defaults.
- **Prototype in singleton = created once.** Use `ObjectProvider<T>`.
- **Do not pool cheap objects.** Pool connections and threads, with existing pools.

## 82.18 Mini Quiz

1. Section 82.1's singleton used `HashMap` updated in place by a scheduler thread. Why did some quotes fail, and what is the fix inside one JVM?
2. With that fixed, the twelve instances still quote different prices for fifteen minutes after a change. Why can no singleton implementation fix this, and what does?
3. Why does double-checked locking without `volatile` fail?
4. Twenty-three call sites construct a carrier client directly. What exactly does a factory change, beyond saving lines of code?
5. When is Abstract Factory the right choice rather than separate factories for each collaborator?
6. Chapter 80 said value objects prevent swapped arguments. Why did they not prevent the swapped warehouses, and what does?
7. A class uses Lombok `@Builder` and has `private boolean signatureRequired = true;`. What does `builder().build()` produce, and why?

**Answers**

1. `HashMap` is not designed for concurrent modification. When the scheduler thread inserts entries and the map resizes, it rebuilds its internal bucket array, and a reader running at the same moment can look in a bucket that has not yet been populated and miss an entry that logically exists, or observe other inconsistent internal state. The reader gets null for a lane that has a rate card, and the quote fails. It happens only under concurrent load and only during the brief resize windows, which is why it was intermittent and unreproducible locally. The fix is to never mutate the map that readers use: build a complete new map off to the side, wrap it as immutable with `Map.copyOf`, and assign it to a `volatile` field in one write. Readers then always see either the complete old map or the complete new map, with no locking on the read path.

2. Because a singleton, however implemented, is one instance per class loader in one JVM, and the twelve instances are twelve JVMs with twelve independent copies. Each refreshes on its own schedule, so for a window after a change some have the new rates and some the old. Making the window smaller with push invalidation over Redis pub/sub or Kafka helps but cannot close it, because the messages arrive at different instances at different moments. The robust fix is in the data: give each rate card an effective-from time, load upcoming cards before they take effect, and price every quote using the card effective at the quote's timestamp. Every instance then computes the same answer for the same instant regardless of when it last refreshed.

3. Because without `volatile` the Java memory model allows the write of the reference to `instance` to become visible to another thread before the writes performed inside the constructor. A second thread executing the unsynchronised first check can see a non-null `instance` and return it, then read fields the constructor has not finished setting, observing default values such as null or zero. Declaring the field `volatile` establishes a happens-before relationship: everything the constructing thread did before the volatile write is visible to any thread that reads the non-null value. The holder-class idiom and the enum singleton avoid the issue entirely by relying on the JVM's guarantee that class initialisation happens exactly once and is safely published.

4. It moves one piece of knowledge, which carrier serves which lane and direction, from 23 places to one. Before, the knowledge was implicit in each call site's choice of class, so changing it required finding every site, and missing one was a silent production bug that ran for 11 days. With a factory, callers state what they need, such as the client for returns on this lane, and the factory answers from a single source, ideally a database table. Moving a lane becomes a data change with no deployment, the returns flow cannot be forgotten because it asks the same factory, and tests can supply a factory that returns fakes. Adding a new carrier is one new implementation class that the registry picks up automatically.

5. When the objects must be used together and are only correct as a matched set. A carrier's label generator, rate client, and tracking parser share formats, reference numbers, and authentication; a label produced by one carrier's generator cannot be tracked by another carrier's parser. If each is chosen by a separate factory, each choice is an opportunity to mismatch, and the selection logic is repeated three times. An abstract factory makes one choice, the carrier, and returns every member from it, so they cannot disagree. If the collaborators are genuinely independent and any combination works, separate factories or plain injection are simpler and the abstract factory's rigidity is a cost with no benefit.

6. Because value objects distinguish values of different kinds, and an origin and a destination are the same kind: both are warehouses, both are `WarehouseId`. Wrapping them in types turns a weight-for-value swap into a compile error, but both warehouse arguments would have the same type, so a swap still compiles. What prevents it is naming at the call site, which a builder provides: `.from(origin).to(destination)` makes the meaning of each value explicit, so a swap reads as obviously wrong in review, and the builder's `build()` can add checks such as origin and destination differing. Test data builders with distinct default warehouses would also have exposed the swap in the bulk import's tests.

7. It produces an object with `signatureRequired` set to false. Lombok's builder has its own field for each property, initialised to the Java default, and passes that value to the generated all-arguments constructor, so the field initialiser on the class is bypassed when the object is built through the builder. Lombok warns about this at compile time, but warnings are easy to ignore. The fix is to annotate the field with `@Builder.Default`, which moves the initialiser into the builder so an unset field gets the declared default.

## 82.19 Hands-on Exercise

**Part 1: break a singleton.** Implement Section 82.1's `RateCardCache` with an in-place `HashMap` and a scheduler that rewrites it continuously. Hammer it with 50 reader threads and count lookups that return null for lanes that exist. Rewrite it as a Spring bean with copy-on-write and a `volatile` field, and confirm the count drops to zero.

**Part 2: fleet consistency.** Run three instances that refresh rate cards on different schedules, change a rate, and record how long they disagree. Add effective-from dates and price by quote timestamp, and confirm all three agree for every instant.

**Part 3: the factory.** Create a small codebase with `new CarrierXClient(...)` in ten places. Introduce `CarrierClientFactory` with `forLane` and `forReturn`, backed by a table. Move a lane to a second carrier with an `UPDATE` statement and confirm every flow, including returns, follows it.

**Part 4: abstract factory.** Implement two carrier families, each with a rate client, label generator, and tracking parser. Deliberately pair one carrier's labels with the other's parser and observe the failure. Introduce `CarrierIntegration` and show the mismatch can no longer be written.

**Part 5: the builder.** Replace an eleven-argument constructor with a hand-written builder that validates required fields and cross-field rules. Write a test data builder with distinct defaults. Reintroduce the origin and destination swap in a call site and confirm a test catches it.

**Part 6: Lombok traps.** Annotate a class with `@Builder` and a field initialiser without `@Builder.Default`. Build an object and inspect the field. Add `@Builder.Default` and repeat.

**Part 7: scopes.** Inject a prototype bean with a mutable list into a singleton, call it three times, and observe the list grow. Switch to `ObjectProvider` and confirm each call gets a fresh instance.

## 82.20 Further Reading

- *Effective Java*, Joshua Bloch, third edition. Item 1 (static factory methods), Item 2 (builders), Item 3 (enforcing a singleton with an enum or private constructor), and Item 83 (lazy initialisation, including double-checked locking).
- *Design Patterns: Elements of Reusable Object-Oriented Software*, Gamma, Helm, Johnson, and Vlissides. The original definitions of Singleton, Factory Method, Abstract Factory, Builder, and Prototype.
- *Java Concurrency in Practice*, Brian Goetz et al., chapters on safe publication and immutability, for why the singleton and copy-on-write details work.
- Nat Pryce, "Test Data Builders: an alternative to the Object Mother pattern", and *Growing Object-Oriented Software, Guided by Tests* by Freeman and Pryce.
- The Spring Framework reference documentation on bean scopes, `ObjectProvider`, and `FactoryBean`.
- The Javadoc for `java.net.http.HttpClient.Builder`, `java.util.EnumSet`, and `java.util.List.of`.
- The Project Lombok documentation for `@Builder`, including `@Builder.Default`.
- Chapter 80 of this book for value objects and immutability, Chapter 3 for thread safety in Spring singletons, Chapter 34 for invalidation across instances, Chapter 81 for the principles these patterns serve, and Chapter 85 for dependency injection in depth.

---

**Next chapter: Chapter 83, Behavioural Patterns: Observer, Strategy.** How objects collaborate once they exist: Strategy for swapping an algorithm without touching its caller, Observer for reacting to events without the source knowing who is listening, and the production failure modes of each, from a slow listener that takes down scan ingestion to an event fired for a transaction that never committed.
