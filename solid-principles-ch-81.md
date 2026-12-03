# Chapter 81: SOLID Principles

## 81.1 Problem Statement

The tracking platform's `QuoteService` prices every shipment the company carries: road, air, and ocean freight, four customer tiers, eleven surcharges, and currency conversion. The same class also writes the quote audit record, renders and emails the quote PDF, and publishes a `QuoteIssued` event. It is 2,100 lines long, and last quarter it received commits from four different teams.

On a Tuesday, the ocean freight team switches the fuel surcharge to follow a new bunker fuel index. They change a private helper, `fuelSurchargeRate(mode)`, test ocean quotes, and deploy. Air freight's surcharge also flows through that helper, through a branch nobody on the ocean team knew existed.

**For nine hours, air freight quotes are 11 percent low. 2,300 bookings are accepted at the wrong price, a $186,000 shortfall** the company absorbs because issued quotes are contractually binding.

The refactor that follows is well intentioned, and it makes things worse in three new ways.

**A `PalletQuote extends ParcelQuote` subclass throws `UnsupportedOperationException` from `volumetricWeight()`,** because pallets are priced by floor space, not volume. The new generic surcharge calculator calls `volumetricWeight()` on every quote it is given. **0.8 percent of quote requests fail with a 500 for two days** before anyone connects the errors to pallets.

**The new `ShipmentRepository` interface has 34 methods.** The pricing tests need a fake of it, and writing one means implementing 34 methods, 33 of which pricing never calls. So the tests use a mocking framework instead, each test stubs nine interactions, every refactor breaks them, and **three weeks later the pricing tests are marked `@Disabled`.**

**The pricing core imports `com.carrierx.sdk.RateResponse` directly.** The carrier ships SDK version 4 with a renamed field, and the pricing module, which contains no carrier-specific logic at all, stops compiling. **A routine library upgrade blocks every pricing release for a week.**

Four failures, and they look unrelated: a shared helper, a bad subclass, a fat interface, and a leaked library type. **They are the same question asked badly four times: when this changes, what else is forced to change?** SOLID is five ways of asking that question, and each one names a specific way the answer goes wrong.

## 81.2 Why This Problem Exists

**Code that changes together gets put together, and then it stops changing together.** Air and ocean fuel surcharges started as the same formula, so sharing a helper was reasonable. A year later they belong to different teams responding to different markets, and the shared helper has become a hidden wire between them.

**Inheritance is used for reuse, not substitutability.** `PalletQuote` extended `ParcelQuote` to inherit forty lines of address and tax handling. Nobody asked whether a pallet quote could stand in for a parcel quote everywhere a parcel quote is used, which is the only question that makes inheritance safe.

**Interfaces grow by accretion.** Every new query gets added to the one repository interface everyone already injects. No single addition is wrong, and the sum is an interface no client needs and every client depends on.

**Dependencies point the way the code was written, not the way it should flow.** The pricing code was written by calling the carrier SDK first and wrapping logic around it, so the core of the business depends on a vendor's library rather than the vendor's library depending on the business's needs.

**And the cost lands on someone else.** The ocean team did not break their own code. The engineer who added the 34th method did not write the pricing tests. The pricing team did not choose the SDK upgrade date. **Coupling transfers the cost of a change from the person making it to a person who was not consulted,** which is why it accumulates.

## 81.3 Real World Analogy

A restaurant kitchen.

**Single responsibility:** the pastry chef and the grill chef work at separate stations. When the pastry menu changes for the season, nobody touches the grill. If they shared one station and one set of mise en place, a new dessert would rearrange the steak prep, and Tuesday night's steaks would come out wrong. Section 81.1's shared helper is a shared station.

**Open/closed:** a well-run kitchen adds a dish by adding a recipe card and a station step, not by rebuilding the pass. The pass is closed to modification and the menu is open to extension.

**Liskov substitution:** when the head chef is off, the sous chef covers. That only works if the sous chef can cook every dish on the menu to the same standard. A cover chef who says "I don't do fish" is not a substitute, and the first fish order of the night finds out. That is `PalletQuote` throwing on `volumetricWeight()`.

**Interface segregation:** the waiter's order pad has the menu items and the table number. It does not list the walk-in freezer's temperature controls, the supplier invoices, and the deep-fat fryer's maintenance schedule. A waiter handed the full kitchen manual to take an order is the 34-method repository.

**Dependency inversion:** the head chef's recipes say "two hundred grams of plum tomatoes", not "tomatoes from Rossi's farm, crate format B, delivered Tuesdays". Suppliers meet the kitchen's specification. When Rossi changes crate sizes, the recipes do not change; the receiving clerk deals with it. The recipe is high-level policy, the supplier is a detail, and **the specification belongs to the kitchen.**

## 81.4 Simple Explanation

**SOLID is five principles for keeping the change radius of a class small.** Robert C. Martin assembled them in the early 2000s from earlier work by Bertrand Meyer, Barbara Liskov, and others; Michael Feathers coined the acronym.

| Principle | Statement | The smell it fixes |
|---|---|---|
| **S**ingle Responsibility | A class should have one reason to change: it answers to one actor | Two teams' changes collide in one file |
| **O**pen/Closed | Open for extension, closed for modification | Every new variant edits a working switch |
| **L**iskov Substitution | A subtype must be usable anywhere its supertype is, without surprises | `UnsupportedOperationException`, `instanceof` checks before calls |
| **I**nterface Segregation | No client should depend on methods it does not use | A fake needs 34 methods to test one |
| **D**ependency Inversion | High-level policy and low-level detail both depend on abstractions owned by the policy | The business core breaks when a vendor library changes |

**What each one protects:**

```
SRP   protects one actor from another actor's changes
OCP   protects working code from new variants
LSP   protects callers from subtypes that break the contract
ISP   protects clients from changes to methods they never call
DIP   protects business policy from infrastructure detail
```

**And the honest caveat, stated up front:** these are diagnostics, not a checklist. Applied to code that is not changing, they produce indirection with no benefit. Section 81.5.6 covers when to stop.

## 81.5 Technical Deep Dive

### 81.5.1 Single Responsibility: one actor, not one thing

**"A class should do one thing" is the common reading and it is wrong.** `QuoteService.calculate` does one thing: it calculates a quote. The problem is not the number of things; it is the number of people who can ask for it to change.

Martin's own clarified wording: **a module should be responsible to one, and only one, actor.** An actor is a group of people who request changes for the same reason: the air freight pricing team, the ocean freight pricing team, finance's audit requirements, the marketing team that owns the quote email.

Measure it directly from history:

```bash
# Who changes this file? Distinct authors' teams = distinct actors.
git log --since="6 months ago" --format='%an' -- \
    src/main/java/com/tracking/pricing/QuoteService.java | sort | uniq -c | sort -rn

# Which files change in the same commits as it? High co-change with
# unrelated features is the SRP smell, visible in data.
git log --since="6 months ago" --name-only --format='' \
    -- src/main/java/com/tracking/pricing | sort | uniq -c | sort -rn | head -20
```

**The fuel surcharge bug is an SRP violation even though the helper "did one thing".** It served two actors. Here is the shape of the fix:

```java
// Each tariff answers to one team. Duplication between them is ALLOWED:
// they happen to look alike today, and they will diverge, because the
// markets they model diverge.
@Component
public class AirFreightTariff implements Tariff {
    public FreightMode mode() { return FreightMode.AIR; }

    public Money fuelSurcharge(Quote q) {
        // Jet fuel index, monthly, published by the air pricing team.
        return q.baseCharge().times(airFuelIndex.currentRate());
    }
}

@Component
public class OceanFreightTariff implements Tariff {
    public FreightMode mode() { return FreightMode.OCEAN; }

    public Money fuelSurcharge(Quote q) {
        // Bunker adjustment factor, per container, per trade lane.
        return bunkerIndex.factorFor(q.lane()).times(q.containerCount());
    }
}
```

**This is accidental duplication, and removing it was the original mistake.** Two pieces of code that look identical but change for different reasons are not duplicates; they are coincidences. Merging them couples two actors. The rule of thumb from Chapter 3, extract on the second occurrence, needs a qualifier: **extract when two occurrences change for the same reason.**

And the rest of `QuoteService` splits along actor lines:

```
QuoteService (2,100 lines, 4 actors)
   -> QuoteCalculator      pricing teams       (rules, tariffs, surcharges)
   -> QuoteAuditLog        finance             (what must be recorded, retention)
   -> QuotePdfRenderer     marketing           (layout, branding)
   -> QuoteIssuedPublisher integration team    (event schema)
   -> QuoteApplicationService                  (orchestration only, thin)
```

### 81.5.2 Open/Closed: choose what you are closed against

Bertrand Meyer stated the principle in 1988: a module should be open for extension and closed for modification. His mechanism was inheritance. Martin's later version uses interfaces and polymorphism, and that is the useful one today.

**The point is not "never edit code".** It is that the most frequent kind of change should be possible by adding code, without editing code that already works and is already tested.

The pricing platform adds a new surcharge every few weeks: peak season, remote area, dangerous goods, residential delivery, oversize. Before:

```java
// Every new surcharge edits this method. Every edit risks every other surcharge.
Money surcharges(Quote q) {
    Money total = Money.zero(q.currency());
    if (q.isPeakSeason())     total = total.plus(q.baseCharge().times(0.12));
    if (q.isRemoteArea())     total = total.plus(Money.of("18.00", q.currency()));
    if (q.hasDangerousGoods()) total = total.plus(dgFee(q));
    // ... eight more, and the ninth is being added on a Friday afternoon
    return total;
}
```

After:

```java
public interface SurchargeRule {
    boolean appliesTo(Quote quote);
    Money amount(Quote quote);
    String code();            // printed on the invoice line
}

@Component
public class RemoteAreaSurcharge implements SurchargeRule {
    private final RemoteAreaDirectory remoteAreas;

    public RemoteAreaSurcharge(RemoteAreaDirectory remoteAreas) {
        this.remoteAreas = remoteAreas;
    }

    public boolean appliesTo(Quote q) { return remoteAreas.contains(q.destination().postcode()); }
    public Money amount(Quote q)      { return Money.of("18.00", q.currency()); }
    public String code()              { return "RAS"; }
}

@Component
public class SurchargeCalculator {
    private final List<SurchargeRule> rules;      // Spring injects every rule

    public SurchargeCalculator(List<SurchargeRule> rules) { this.rules = rules; }

    public List<SurchargeLine> apply(Quote q) {
        return rules.stream()
            .filter(r -> r.appliesTo(q))
            .map(r -> new SurchargeLine(r.code(), r.amount(q)))
            .toList();
    }
}
```

**A new surcharge is a new class.** `SurchargeCalculator` is closed against that change: it has not been edited since it was written, and no new surcharge can break an existing one.

**But it is not closed against everything, and it cannot be.** If finance decides surcharges must now compound (each applied to the running total rather than the base), `SurchargeCalculator` changes. **You choose which changes the design is closed against, and you choose based on which changes actually happen.** Craig Larman calls this *protected variation*: identify the points of predicted variation and put a stable interface around them. That is Chapter 3's "put the seam on the axis of change", in different words.

### 81.5.3 Liskov Substitution: subtypes keep the contract

Barbara Liskov introduced the idea in 1987, and Liskov and Jeannette Wing formalised it in 1994. The working version: **if code works correctly with a supertype, it must work correctly with every subtype, without knowing which one it has.**

**The type checker cannot enforce this.** `PalletQuote extends ParcelQuote` compiles. LSP is about behaviour, and behaviour is a contract the compiler does not see. The rules a subtype must follow:

| Rule | Meaning | Violation in Section 81.1 terms |
|---|---|---|
| **Preconditions cannot be strengthened** | A subtype accepts at least what the parent accepts | A subtype that rejects weights over 30 kg the parent allowed |
| **Postconditions cannot be weakened** | A subtype promises at least what the parent promises | A subtype `total()` that may return null where the parent never does |
| **Invariants must be preserved** | Whatever was always true of the parent stays true | A subtype whose `total()` can be negative |
| **No new exceptions** | Callers handle what the parent's contract declares | `volumetricWeight()` throwing `UnsupportedOperationException` |
| **History constraint** | A subtype cannot allow state changes the parent forbids | A mutable subtype of an immutable parent |

The incident, and why the obvious fix is wrong:

```java
public class ParcelQuote {
    public Weight volumetricWeight() {
        return Weight.kg(lengthCm * widthCm * heightCm / 5000.0);   // industry divisor
    }
}

public class PalletQuote extends ParcelQuote {
    @Override
    public Weight volumetricWeight() {
        // Pallets are priced by floor positions, not volume.
        throw new UnsupportedOperationException("pallets have no volumetric weight");
    }
}

// The generic calculator, written against ParcelQuote, explodes on pallets.
Weight chargeable = max(q.actualWeight(), q.volumetricWeight());

// The "fix" that makes it worse: every caller now has to know every subtype.
Weight chargeable = (q instanceof PalletQuote)
        ? q.actualWeight()
        : max(q.actualWeight(), q.volumetricWeight());
```

**An `instanceof` check before calling a method is the signature of an LSP violation.** It means the subtype is not substitutable, and the caller has absorbed the knowledge that should have been in the type hierarchy.

**The fix is to model what pallets and parcels genuinely share,** which is a chargeable basis, not a volumetric weight:

```java
public sealed interface Consignment permits Parcel, Pallet, Container {
    ChargeableBasis chargeableBasis();          // every subtype can answer this
}

public record Parcel(Weight actual, Dimensions dims) implements Consignment {
    public ChargeableBasis chargeableBasis() {
        Weight volumetric = dims.volumetricWeight(5000);
        return ChargeableBasis.byWeight(Weight.max(actual, volumetric));
    }
}

public record Pallet(Weight actual, int floorPositions) implements Consignment {
    public ChargeableBasis chargeableBasis() {
        return ChargeableBasis.byFloorPositions(floorPositions);
    }
}
```

Every `Consignment` honours the contract of `chargeableBasis()`. The calculator never asks what it has.

**Enforce LSP with contract tests:** write the supertype's contract once as an abstract test class, and run it against every implementation.

```java
abstract class ConsignmentContractTest {
    abstract Consignment validConsignment();

    @Test void chargeable_basis_is_never_null() {
        assertThat(validConsignment().chargeableBasis()).isNotNull();
    }

    @Test void chargeable_basis_is_positive() {
        assertThat(validConsignment().chargeableBasis().units()).isPositive();
    }
}

class PalletTest extends ConsignmentContractTest {
    Consignment validConsignment() { return new Pallet(Weight.kg(400), 2); }
}
// A new subtype that cannot pass the inherited tests is not a subtype.
```

**Two LSP violations live in the JDK itself, and both are instructive.** `java.sql.Timestamp` extends `java.util.Date`, and its Javadoc states that `Timestamp.equals` is not symmetric with `Date.equals` and that the inheritance "really denotes implementation inheritance, and not type inheritance". A `Timestamp` cannot safely be used where a `Date` is expected. And the collections framework's "optional operations" mean `List.add` may throw `UnsupportedOperationException` on an immutable list such as `List.of(...)`. That second one was a deliberate, documented trade by the collections designers to avoid an explosion of interfaces, and it is the reason a method accepting `List<T>` should not assume it can mutate it.

### 81.5.4 Interface Segregation: role interfaces

**A client should depend only on the methods it uses.** The 34-method repository violated this for every client, and the cost showed up in two places: tests needed enormous fakes, and any change to any of the 34 signatures recompiled and potentially broke every client.

```java
// One interface, every client depends on all of it.
public interface ShipmentRepository {
    Optional<Shipment> findById(UUID id);
    Optional<Shipment> findByTrackingCode(TrackingCode code);
    List<Shipment> findByCustomer(long customerId, Pageable page);
    List<Shipment> findOverdue(Instant asOf);
    List<QuoteRecord> quoteHistory(long customerId, Lane lane, int limit);
    void save(Shipment s);
    void bulkUpdateStatus(List<UUID> ids, ShipmentStatus status);
    // ... 27 more
}
```

Split by **role**, meaning by what a particular client needs:

```java
// What pricing needs: past quotes on a lane, to apply loyalty discounts.
public interface QuoteHistory {
    List<QuoteRecord> recent(long customerId, Lane lane, int limit);
}

// What the scan consumer needs.
public interface ShipmentLookup {
    Optional<Shipment> byTrackingCode(TrackingCode code);
}

public interface ShipmentStore extends ShipmentLookup {
    void save(Shipment shipment);
}

// One implementation can still provide all of them. Segregation is about
// what clients SEE, not about how many classes implement the storage.
@Repository
class JpaShipmentRepository implements QuoteHistory, ShipmentStore, OverdueShipments {
    // ...
}
```

The pricing test now needs this:

```java
QuoteHistory noHistory = (customerId, lane, limit) -> List.of();
```

**One line, a lambda, because `QuoteHistory` has one method.** The disabled tests in Section 81.1 were an ISP violation expressing itself as a testing problem, which is Chapter 3's rule that test difficulty is a design signal.

**ISP also protects clients from change.** When `bulkUpdateStatus` gains a parameter, only clients of the interface that declares it are affected. With one fat interface, every client is touched by every change, and in a multi-module build every one recompiles.

### 81.5.5 Dependency Inversion: who owns the interface

The principle has two parts:

```
1. High-level modules should not depend on low-level modules.
   Both should depend on abstractions.
2. Abstractions should not depend on details.
   Details should depend on abstractions.
```

**The part almost everyone misses is ownership.** Introducing an interface is not enough. If the interface lives in the carrier integration module and mirrors the SDK's shape, the pricing core still depends on the integration module, and the dependency has not been inverted at all. **The abstraction must be defined by, and live with, the high-level policy that uses it.**

```
BEFORE: dependencies follow the call direction

  pricing (business policy)
      |
      v
  carrierx-sdk (vendor library)        SDK v4 renames a field
                                       -> pricing stops compiling

AFTER: the interface is OWNED by pricing; the adapter depends on it

  pricing (business policy)
      defines: interface CarrierRates { Money rateFor(Lane, ChargeableBasis) }
      ^
      |  implements
      |
  carrier-integration (adapter)
      CarrierXRatesAdapter implements CarrierRates
      |
      v
  carrierx-sdk                         SDK v4 renames a field
                                       -> ONE adapter class changes
```

```java
// In the pricing module. Expressed in pricing's language, with pricing's
// types. Nothing here knows CarrierX exists.
package com.tracking.pricing.ports;

public interface CarrierRates {
    Money rateFor(Lane lane, ChargeableBasis basis);
}
```

```java
// In the integration module. The ONLY class that imports the SDK.
package com.tracking.integration.carrierx;

@Component
class CarrierXRatesAdapter implements CarrierRates {
    private final CarrierXClient client;

    CarrierXRatesAdapter(CarrierXClient client) { this.client = client; }

    @Override
    public Money rateFor(Lane lane, ChargeableBasis basis) {
        RateResponse r = client.getRate(new RateRequest(
            lane.origin().unlocode(), lane.destination().unlocode(),
            basis.units(), basis.unitCode()));
        // Translate the vendor's vocabulary into ours, here and only here.
        return Money.of(r.getTotalCharge(), Currency.getInstance(r.getCurrencyCode()));
    }
}
```

**Dependency injection is not dependency inversion.** Spring can inject `CarrierXClient` straight into `QuoteCalculator`, and that is injection with no inversion: the business core still depends on the vendor. DI is the wiring mechanism (Chapter 85); DIP is a statement about which direction the source-code dependencies point. This shape, with business-owned interfaces called ports and infrastructure classes called adapters, is Alistair Cockburn's hexagonal architecture.

**Enforce it, because it erodes silently.** One import is all it takes. ArchUnit turns the rule into a failing test:

```java
@AnalyzeClasses(packages = "com.tracking")
class ArchitectureTest {

    @ArchTest
    static final ArchRule pricing_does_not_touch_vendor_sdks =
        noClasses().that().resideInAPackage("com.tracking.pricing..")
            .should().dependOnClassesThat()
            .resideInAnyPackage("com.carrierx..", "com.tracking.integration..");
}
```

### 81.5.6 How the principles interact, and when to stop

**The five principles are one idea viewed from five sides,** and fixing one usually fixes another. Splitting `QuoteService` by actor (SRP) produced small classes whose dependencies were easy to put behind role interfaces (ISP), which made the carrier port natural to define in pricing (DIP), which made new carriers additive (OCP).

**They also conflict with simplicity, and over-applying them is a real failure mode:**

| Principle | Over-applied looks like | Cost |
|---|---|---|
| SRP | One class per method; `ShipmentStatusValidatorFactoryImpl` | Reading one flow means opening twenty files |
| OCP | Plugin points on axes that never vary | Speculative generality; indirection paid forever |
| LSP | Refusing all inheritance, even for sealed data hierarchies | Duplicated code that could have been shared safely |
| ISP | One interface per method per client | Interface sprawl, every class implementing nine of them |
| DIP | An interface in front of every class, including value objects and pure functions | Mirrored interface/impl pairs with one implementation each |

**The working rules:**

```
Apply a principle in response to a change you have OBSERVED, or one
with concrete evidence behind it. Not to one you can imagine.

Two actors already editing one file        -> SRP split is earned
Third surcharge added via the same switch  -> OCP extraction is earned
An instanceof check before a call          -> LSP fix is earned
A fake needing methods the test never uses -> ISP split is earned
A vendor change breaking business code     -> DIP port is earned
```

Dan North's critique of SOLID, and his alternative framing called CUPID, makes the case that the principles are often applied as rules rather than judgement. It is worth reading precisely because it pushes back. **The principles are good questions. They are bad mandates.**

### 81.5.7 SOLID at the service level

The same five ideas reappear one level up, in High Level Design, and seeing the mapping helps in interviews:

| Principle | Inside a service | Between services |
|---|---|---|
| SRP | A class answers to one actor | A service is owned by one team (Chapter 26) |
| OCP | New variant = new class | New consumer = new subscriber, producer untouched (Chapter 55) |
| LSP | Subtypes honour the contract | A new API version honours the old contract for old clients (Chapter 69) |
| ISP | Role interfaces per client | Backend-for-frontend APIs, GraphQL field selection (Chapter 71) |
| DIP | Business core owns its ports | Anti-corruption layer around a vendor or legacy system |

## 81.6 Architecture Diagram

The pricing component after the refactor, showing dependency direction.

```mermaid
graph TB
    subgraph app[Application layer]
        QAS[QuoteApplicationService<br/>orchestration only]
    end

    subgraph pricing[Pricing core: business policy]
        QC[QuoteCalculator]
        T[Tariff interface<br/>Air / Ocean / Road: one actor each]
        SR[SurchargeRule interface<br/>one class per surcharge]
        CR[CarrierRates port<br/>OWNED by pricing]
        QH[QuoteHistory port<br/>one method]
        C[Consignment sealed<br/>Parcel / Pallet / Container]
    end

    subgraph infra[Adapters: details]
        CXA[CarrierXRatesAdapter]
        JPA[JpaShipmentRepository<br/>implements QuoteHistory, ShipmentStore]
    end

    SDK[carrierx-sdk v4]
    DB[(PostgreSQL)]

    QAS --> QC
    QC --> T
    QC --> SR
    QC --> CR
    QC --> QH
    QC --> C
    CXA -.implements.-> CR
    JPA -.implements.-> QH
    CXA --> SDK
    JPA --> DB

    AU[ArchUnit test:<br/>pricing must not import<br/>SDK or integration] -.guards.-> pricing
```

```
   QuoteApplicationService         (thin: load, call, save, publish)
            |
            v
   +---------------- PRICING CORE (policy) -----------------+
   |  QuoteCalculator                                        |
   |     uses: Tariff            (Air | Ocean | Road)   SRP |
   |           SurchargeRule[]   (one class each)       OCP |
   |           Consignment       (sealed, substitutable) LSP |
   |           QuoteHistory      (1 method)              ISP |
   |           CarrierRates      (port OWNED here)       DIP |
   +---------------------------------------------------------+
            ^                              ^
            | implements                   | implements
   CarrierXRatesAdapter            JpaShipmentRepository
            |                              |
            v                              v
      carrierx-sdk v4                 PostgreSQL

   Arrows from adapters point UP into the core.
   Nothing in the core points DOWN at a vendor or a database.
   SDK upgrade -> one adapter changes. New surcharge -> one new class.
```

## 81.7 Request Flow

An air freight quote for a pallet, after the refactor.

```mermaid
sequenceDiagram
    participant API as QuoteController
    participant AS as QuoteApplicationService
    participant QC as QuoteCalculator
    participant T as AirFreightTariff
    participant CR as CarrierRates (port)
    participant AD as CarrierXRatesAdapter
    participant SC as SurchargeCalculator
    participant QH as QuoteHistory (port)
    participant AU as QuoteAuditLog

    API->>AS: quote(request)
    AS->>QC: calculate(Pallet(400 kg, 2 positions), lane, AIR)
    QC->>QC: consignment.chargeableBasis() -> 2 floor positions
    Note over QC: no instanceof: every Consignment answers this
    QC->>CR: rateFor(lane, basis)
    CR->>AD: (Spring wires the adapter)
    AD->>AD: SDK call, translate RateResponse -> Money
    AD-->>QC: Money 1,240.00 USD
    QC->>T: fuelSurcharge(quote)
    T-->>QC: jet fuel index applied (ocean code never runs)
    QC->>SC: apply(quote)
    SC-->>QC: [RAS 18.00, PEAK 148.80]
    QC->>QH: recent(customer, lane, 5)
    QH-->>QC: 5 prior quotes -> loyalty discount
    QC-->>AS: Quote
    AS->>AU: record(quote)
    AS-->>API: 200 QuoteResponse
```

1. **The application service orchestrates and decides nothing.** Pricing rules, audit rules, and rendering each answer to their own actor.
2. **The consignment answers `chargeableBasis()` itself,** so the calculator has no `instanceof` and pallets cannot crash it.
3. **The calculator calls a port it owns.** The vendor SDK appears only inside the adapter, so an SDK upgrade cannot break this flow.
4. **The air tariff is a separate class from the ocean tariff,** so the Tuesday bunker index change from Section 81.1 cannot reach this request.
5. **Surcharges are a list of independent rules,** so the peak-season rule added last week did not edit the remote-area rule that also applied here.
6. **Pricing's history dependency is one method,** which is why its tests are one-line lambdas and still enabled.

## 81.8 Internal Components

| Principle | Detector | Typical violation | Fix | Over-application warning |
|---|---|---|---|---|
| SRP | Distinct teams in `git log` for one file; high co-change | Shared helper serving two pricing teams | Split by actor; tolerate accidental duplication | One method per class |
| OCP | The same switch edited for every new variant | `if` chain of surcharges | Interface plus a list of implementations | Plugin points nobody extends |
| LSP | `instanceof` before a call; `UnsupportedOperationException` | `PalletQuote extends ParcelQuote` | Model the true shared contract; contract tests | Banning safe sealed hierarchies |
| ISP | Fakes implementing methods the test never calls | 34-method repository | Role interfaces per client | One interface per method |
| DIP | Business package imports vendor or framework types | Pricing imports `RateResponse` | Port owned by policy; adapter at the edge; ArchUnit | Interfaces in front of value objects |

## 81.9 Production Example

**Spring MVC's `DispatcherServlet` is a large-scale demonstration of open/closed.** It does not know how to invoke a controller. It asks a list of `HandlerMapping` beans which handler serves a request, then asks a list of `HandlerAdapter` beans which one can invoke that handler. Annotated `@Controller` methods, functional `RouterFunction` handlers, and plain `HttpRequestHandler` beans are all supported by registering mappings and adapters, and the servlet's core dispatch loop does not change when a new handler style is added. That is Section 81.5.2's `SurchargeCalculator`, at framework scale.

**The JDK documents its own Liskov violation.** The Javadoc for `java.sql.Timestamp` states that its `equals` is not symmetric with `java.util.Date.equals` and that code should not treat `Timestamp` values generically as `Date` instances, because the inheritance "really denotes implementation inheritance, and not type inheritance". It is a rare case of a standard library writing down, in the reference documentation, that a subclass is not a subtype.

**The Java collections framework's "optional operations"** are a deliberate, documented trade-off against ISP. The designers chose a small number of interfaces (`List`, `Set`, `Map`) with mutation methods that may throw `UnsupportedOperationException`, rather than separate read-only and mutable interfaces for each, to keep the API small. The cost is exactly Section 81.5.3's: a method receiving a `List` cannot know whether `add` works. Kotlin's standard library later made the opposite choice, separating `List` from `MutableList`, which is the ISP-respecting design.

**Alistair Cockburn's hexagonal architecture,** also called ports and adapters, is dependency inversion applied to a whole service: the domain defines ports, and HTTP, databases, message brokers, and vendor APIs are adapters at the edge. It is widely used in Spring Boot services, and tools like ArchUnit exist largely to keep the dependency direction from eroding.

**And Robert Martin's own clarification of SRP,** in his 2014 post "The Single Responsibility Principle", replaced "one reason to change" with "one actor", using the example of a payroll class whose calculation, reporting, and persistence answer to the CFO, the COO, and the CTO respectively. Section 81.1's fuel surcharge is the same story with freight teams instead of executives.

## 81.10 Advantages

- **Changes stay local.** One team's change lands in one team's class, so it cannot break another team's pricing.
- **New variants are additive.** New surcharges, tariffs, and carriers are new classes; tested code is not reopened.
- **Substitutable subtypes remove runtime surprises.** No `UnsupportedOperationException` waiting for an unusual input.
- **Tests are small and stay enabled.** Role interfaces make fakes one-line lambdas.
- **Vendor and framework churn is contained.** An SDK upgrade touches one adapter.
- **Teams can work in parallel** without merge conflicts in a shared 2,100-line file.
- **The architecture is enforceable,** with dependency rules checked by tests rather than by memory.

## 81.11 Limitations

- **The principles are vague enough to justify almost anything,** which is why they need evidence of change behind each application.
- **More types and more files.** Reading a flow means following interfaces to implementations.
- **Accidental duplication is deliberate,** which feels wrong to engineers trained to remove all duplication.
- **They are about compile-time structure.** They say nothing about runtime concerns: latency, concurrency, distribution.
- **Prediction is hard.** OCP closes the design against changes you expect; the unexpected change still edits the core.
- **They can be cargo-culted,** producing interface-per-class codebases that are harder to change than the code they replaced.

## 81.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Split by actor (SRP) | One team's change cannot break another's | Accidental duplication; more classes | Shared helpers wire unrelated teams together |
| Interface plus list of rules (OCP) | New variants without editing working code | Indirection; ordering and interaction rules become explicit work | Every variant edits the same method |
| Contract-preserving subtypes (LSP) | Callers need no knowledge of subtypes | Harder modelling; sometimes no inheritance at all | `instanceof` checks spread through callers |
| Role interfaces (ISP) | Tiny fakes; changes reach only affected clients | More interfaces to name and find | Fat interfaces; disabled tests |
| Policy-owned ports (DIP) | Vendor churn contained in adapters | Translation code; mapping between vocabularies | Business code breaks on library upgrades |
| ArchUnit rules | Dependency direction cannot erode silently | Rules to maintain as modules move | One import undoes the design |
| Not applying a principle | Simpler, more direct code | Larger change radius if variation arrives | Speculative abstraction paid for forever |

The trade at the centre: **every principle buys a smaller change radius with more structure.** Structure is only worth paying for where change actually arrives, and the evidence for where it arrives is in your version control history, not in your imagination.

## 81.13 Common Mistakes

- **Reading SRP as "do one thing"** and producing one-method classes, instead of separating by actor.
- **Removing accidental duplication,** coupling two teams' code because it happened to look alike.
- **OCP on axes that never vary,** adding plugin points nobody will extend.
- **Inheritance for reuse** with no check of substitutability.
- **Throwing `UnsupportedOperationException` from an override** and calling it a subtype.
- **Fixing LSP violations with `instanceof`** at the call site.
- **One repository interface for every client,** growing by accretion.
- **Interfaces defined next to the implementation** and shaped like the vendor's API, so the dependency is not inverted.
- **Confusing dependency injection with dependency inversion.**
- **Vendor and framework types leaking into domain signatures** (`RateResponse` as a parameter to pricing logic).
- **No automated dependency rules,** so the architecture erodes one import at a time.
- **Treating SOLID as a checklist** applied to code that is not changing.

## 81.14 Interview Questions

1. What does "one reason to change" mean? Why is "a class should do one thing" a misleading reading?
2. Two blocks of code are identical. When should you not merge them?
3. Give an example of applying open/closed. What is the design closed against, and what is it not closed against?
4. State the Liskov Substitution Principle, and list the rules a subtype must follow.
5. Why is an `instanceof` check before a method call a design smell?
6. Is `List.of(...)` throwing on `add` an LSP violation? Defend your answer.
7. What is interface segregation, and how does a violation show up in tests?
8. What is the difference between dependency injection and dependency inversion?
9. Where should the interface live in dependency inversion, and why does it matter?
10. How do you prevent a hexagonal architecture from eroding over time?
11. When does applying SOLID make a codebase worse?

## 81.15 Production Best Practices

- **Look at `git log` before splitting a class.** Distinct actors and high co-change are the evidence for SRP.
- **Split by actor, and tolerate duplication between actors.** Extract shared code only when it changes for the same reason.
- **Put extension points where variants are added frequently,** and nowhere else.
- **Use `List<Interface>` injection for rule sets,** so new rules are new beans.
- **Never override a method to throw `UnsupportedOperationException`.** Model the shared contract instead.
- **Write contract tests for every interface with several implementations,** and run them against each one.
- **Prefer sealed interfaces with records for closed hierarchies of data;** they rarely violate LSP because there is no inherited implementation.
- **Define role interfaces per client,** and let one adapter implement several.
- **Define ports in the business module, in business vocabulary.** Adapters translate.
- **Keep vendor SDK types out of every signature outside the adapter.**
- **Enforce dependency direction with ArchUnit** or module boundaries.
- **Use constructor injection with interfaces as parameter types,** so the wiring makes inversion visible (Chapter 85).
- **Review abstractions with the removal test from Chapter 3,** and delete those that buy nothing.

## 81.16 Summary

SOLID is five principles for keeping the change radius of code small, and Section 81.1 shows each failure in production: an ocean freight change that underpriced air freight by $186,000, a subclass that threw on 0.8 percent of quotes, a fat interface that killed the pricing tests, and a vendor SDK upgrade that blocked pricing releases for a week. **They are one question asked five ways: when this changes, what else is forced to change?**

**Single responsibility is about actors, not tasks.** A class should answer to one group of people who request changes for the same reason. The fuel surcharge helper did one thing and served two teams, so one team's change broke the other's quotes. The fix splits by actor and accepts that two tariffs which look alike today are accidental duplicates that will diverge. **Open/closed** means the most frequent kind of change should be possible by adding code: a new surcharge is a new class in a list of rules, and the calculator is never reopened. No design is closed against every change, so you choose the axes from evidence, which is Larman's protected variation and Chapter 3's seams.

**Liskov substitution** is the contract that makes inheritance safe: a subtype may not demand more, promise less, break invariants, or throw what the parent does not. The type checker cannot see behaviour, so `PalletQuote` compiled and failed at runtime, and the `instanceof` patch spread the knowledge of subtypes into every caller. Modelling what pallets and parcels truly share, a chargeable basis, and enforcing it with contract tests fixes it. **Interface segregation** gives each client only the methods it uses, so a pricing test needs a one-line lambda instead of a 34-method fake, and a change to one query does not touch every client. **Dependency inversion** is about ownership: the business core defines the ports it needs in its own language, and vendor adapters implement them at the edge, so an SDK upgrade changes one adapter. Dependency injection is only the wiring; inversion is the direction of the source-code arrows, and ArchUnit can keep it from eroding.

Finally, **the principles are diagnostics, not mandates.** Each one has a characteristic over-application that produces more indirection than it removes. Apply them where version control shows change arriving, and nowhere else.

## 81.17 Quick Revision Notes

- **SOLID = five ways to ask: when this changes, what else must change?**
- **SRP: one ACTOR, not one task.** Measure with `git log` authors and co-change.
- **Accidental duplication is not duplication.** Do not merge code that changes for different reasons.
- **OCP: new variant = new class.** Inject `List<Rule>`. You choose which changes you are closed against.
- **LSP: subtype keeps the contract.** No stronger preconditions, no weaker postconditions, invariants kept, no new exceptions.
- **`instanceof` before a call and `UnsupportedOperationException` in an override = LSP violation.**
- **Contract tests:** abstract test class run against every implementation.
- **JDK LSP examples:** `Timestamp extends Date` (asymmetric equals), optional operations on `List`.
- **ISP: role interfaces per client.** One adapter can implement many. Fat interface = huge fakes = disabled tests.
- **DIP: the POLICY owns the interface.** Adapters depend inward. Ports and adapters (hexagonal).
- **DI is not DIP.** Injection is wiring; inversion is dependency direction.
- **Enforce with ArchUnit.**
- **Apply in response to observed change.** Over-applied SOLID is its own mess.

## 81.18 Mini Quiz

1. The fuel surcharge helper "did one thing". Why was it still an SRP violation?
2. Two tariff classes contain identical twelve-line methods. A reviewer asks you to extract them into a shared base class. What do you check first?
3. `PalletQuote` overrides `volumetricWeight()` to throw. Which LSP rule does this break, and why is adding `instanceof` checks the wrong fix?
4. A pricing test needs a fake `ShipmentRepository` with 34 methods. Which principle is violated, and what is the fix?
5. The team introduces `interface CarrierRateClient` in the carrier integration module, mirroring the SDK's methods, and injects it into pricing. Is the dependency inverted?
6. When would adding an extension point for open/closed make the code worse?

**Answers**

1. Because SRP is about who can request a change, not how many operations the code performs. The helper served two actors, the air pricing team and the ocean pricing team, whose fuel surcharges respond to different indices in different markets. When the ocean team changed it for their reasons, the air team's quotes changed too, without the air team being consulted or the change being tested against air quotes. A module answering to one actor means one team's legitimate change cannot alter another team's behaviour. Splitting the helper into an air tariff and an ocean tariff, even though they looked identical at the time, is what removes the hidden wire between the two teams.

2. Whether the two methods change for the same reason. If both apply a rule owned by one actor, such as a tax calculation mandated by one regulation, they are true duplicates and should be extracted, because a change to that rule must be applied to both and forgetting one is a bug. If they belong to different actors, such as the air and ocean pricing teams, they are accidental duplicates that happen to coincide today, and merging them couples the two teams so the next change by either one silently affects the other. The history helps: if the two copies have always changed in the same commits, they are real duplicates; if they have been changed separately, keep them separate. And even for true duplicates, prefer extracting a shared function or a composed collaborator over a base class, for the fragile base class reasons in Chapter 80.

3. It breaks the rule that a subtype may not throw exceptions the parent's contract does not declare, and more broadly that a subtype may not weaken the parent's postcondition, since `ParcelQuote.volumetricWeight()` promises to return a weight. Code written correctly against `ParcelQuote` fails when handed a `PalletQuote`, so the subclass is not substitutable. Adding `instanceof` checks moves the knowledge of every subtype into every caller: each new consignment type now requires finding and editing every call site, which is precisely the change radius inheritance was supposed to reduce. The correct fix is to model what the types genuinely share, a chargeable basis, so that every type can honour the contract and no caller needs to know which one it holds.

4. Interface segregation. The pricing code uses one method, past quotes on a lane, but depends on an interface with 34, so its tests must provide all 34 and every change to any of them affects pricing. The fix is a role interface, `QuoteHistory`, with the one method pricing needs, which the existing JPA repository implements alongside the other role interfaces for other clients. The pricing test then supplies a one-line lambda. Note that nothing about storage changes: one class can still implement every role. Segregation is about what each client sees.

5. No. An interface exists, but it is owned by the low-level module and shaped like the vendor's API, so pricing still depends on the integration module, and a change to the SDK's vocabulary will still flow through the interface into pricing. Dependency inversion requires the high-level module to own the abstraction: pricing defines `CarrierRates` in its own terms, such as a lane and a chargeable basis returning money, and the integration module implements it, translating the vendor's types inside the adapter. The direction of the source-code dependency is what flips, so that the integration module depends on pricing and not the other way round.

6. When the axis it opens never actually varies. An extension point costs an interface, an indirection on every read of the code, configuration or registration machinery, and the cognitive load of wondering what else might be plugged in. If only one implementation ever exists and no second one is ever requested, all of that is paid forever and bought nothing. It also makes the code worse if it guesses the wrong axis: the design is now rigid in the direction change actually arrives and flexible in a direction nobody uses. The defence is evidence: add the extension point when the second or third variant actually appears, or when the version control history shows the same switch being edited repeatedly.

## 81.19 Hands-on Exercise

**Part 1: measure actors.** Pick a large class in a codebase you work on. Use `git log` to list distinct authors and the files most often changed in the same commits. Group the authors by team or purpose and write down how many actors the class serves.

**Part 2: split by actor.** Build a small version of Section 81.1's `QuoteService` with air and ocean freight sharing a fuel surcharge helper. Write tests for both. Change the ocean rule and watch the air test fail. Split into two tariffs and confirm the same change no longer reaches air.

**Part 3: open/closed.** Implement surcharges as an `if` chain, then as a `List<SurchargeRule>`. Add three new surcharges to each version, and record how many existing methods you edited in each.

**Part 4: break Liskov.** Implement `PalletQuote extends ParcelQuote` with a throwing override, and a generic calculator that fails on it. Write an abstract contract test for the supertype and watch the pallet test class fail it. Remodel with a sealed `Consignment` and confirm every implementation passes.

**Part 5: segregate.** Write a fake for a 20-method repository interface to test one pricing rule. Then define a one-method role interface and rewrite the test with a lambda. Compare line counts.

**Part 6: invert.** Put a vendor SDK type into a pricing method signature. Upgrade the SDK (or simulate a renamed field) and see which modules fail to compile. Move the interface into pricing, write an adapter, and repeat. Add an ArchUnit rule and confirm a deliberate violating import fails the build.

## 81.20 Further Reading

- *Agile Software Development, Principles, Patterns, and Practices*, Robert C. Martin. The original book-length treatment of all five principles.
- *Clean Architecture*, Robert C. Martin. The restated SRP in terms of actors, and the dependency rule at architecture scale.
- Robert C. Martin, "The Single Responsibility Principle" (blog post, 2014), for the actor-based definition.
- Barbara Liskov and Jeannette Wing, "A Behavioral Notion of Subtyping", *ACM Transactions on Programming Languages and Systems*, 1994.
- *Object-Oriented Software Construction*, Bertrand Meyer, for the original open/closed principle and design by contract.
- *Applying UML and Patterns*, Craig Larman, for protected variation.
- Alistair Cockburn, "Hexagonal Architecture" (the ports and adapters article).
- The ArchUnit user guide, for executable architecture rules in Java.
- Dan North, "CUPID: for joyful coding", for a thoughtful critique of SOLID as rules.
- The Javadoc for `java.sql.Timestamp` and for `java.util.Collection` (the "optional operations" section).
- Chapter 3 of this book for seams and axes of change, Chapter 80 for the OOP foundations, Chapters 82 to 84 for the patterns these principles produce, Chapter 85 for dependency injection, and Chapter 26 for the same ideas applied to service ownership.

---

**Next chapter: Chapter 82, Creational Patterns: Singleton, Factory, Builder.** Where objects come from, and why that matters more than it looks: why every `new` is a coupling decision, why the classic Singleton is usually global state in disguise, how factories turn a 23-file vendor switch into one, and how builders make swapped constructor arguments impossible.
