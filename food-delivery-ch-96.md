# Chapter 96: Food Delivery

## 96.1 Problem Statement

A regional food delivery platform serves one mid-sized city: 900 restaurants, 2,000 active riders on a busy evening, and an order service written as a Spring Boot application over PostgreSQL. On a Friday between 19:00 and 21:00 it takes 6,800 orders. On Monday the operations team presents the weekend's damage.

**340 orders were accepted by two riders.** The order was offered to several nearby riders at once, two tapped "Accept" within the same second, both requests read the delivery as unassigned, and both wrote their own rider id. The last write won in the database, but both apps showed "Accepted", both riders rode to the restaurant, and one waited fifteen minutes for food that had already left.

**1,150 customers were charged a different amount from the one they saw at checkout.** Several restaurants raised menu prices during the rush. The payment capture step recalculated the total from the live menu rather than from what the customer agreed to.

**Free-delivery coupons charged a delivery fee.** The pricing code applied the coupon first, removing a delivery fee that did not exist yet, and then added the delivery fee and the rain surcharge afterwards. On other orders a percentage coupon was applied to a subtotal that already included the fees, so the platform discounted its own fee revenue.

**212 cancelled orders were dispatched anyway.** A restaurant rejected an order because an ingredient had run out. Seconds later its tablet, working through a queue of stale actions, sent "start preparing" for the same order. The status column was updated by a plain `setStatus` from whichever request came last, so the order went from `CANCELLED` back to `PREPARING`, a rider was dispatched, and the customer, already refunded, received a notification that their food was on its way.

**95 customers were charged twice for one meal.** On a weak mobile connection the "Place order" request timed out on the client, the app retried, and the server created a second order with a second payment.

**And every refund was calculated by a support agent by hand**, from a spreadsheet of rules that differed between agents.

**Six failures, one cause: the order's lifecycle, its price, and its ownership were never modelled. They were columns that any code path could overwrite.**

## 96.2 Why This Problem Exists

**An order has many writers.** The customer, the restaurant, the rider, the payment provider, timers, and support agents all change an order, from different devices, over unreliable networks, often seconds apart. Without one authority deciding which changes are legal from which state, the last writer wins, and the last writer is frequently a stale one.

**Prices are computed from data that keeps changing.** Menus, surge multipliers, coupons, and fees all change during the evening. A total recomputed later is a different total, and the customer agreed to the first one.

**Pricing rules interact, and order matters.** A coupon that waives delivery must run after the delivery fee exists. A percentage discount must know which lines it applies to. Without an explicit order of evaluation, the result depends on the order in which developers happened to add rules.

**Assignment is a race by nature.** Offering an order to several riders improves speed and creates contention; offering to one rider at a time is safe and slow. Either way, accepting an order must be an atomic claim, not a read followed by a write.

**Mobile networks retry.** A request that timed out may have succeeded. Without an idempotency key, retries create duplicates, and duplicates of payments are the most expensive kind.

**And cancellation has consequences that depend on how far the order has got.** Cancelling before the restaurant starts cooking costs nothing; cancelling after the rider has collected the food costs the restaurant and the rider real money. If the rules are not code, they are opinions.

## 96.3 Real World Analogy

A busy restaurant kitchen with a ticket rail.

**Every order is a paper ticket, and the ticket moves along the rail in one direction:** received, cooking, plated, collected. Nobody moves a ticket backwards, and a ticket that has been spiked as cancelled does not go back on the rail because a cook shouts "starting table nine". That is the order state machine with legal transitions.

**Each person may only move tickets at certain points.** The head chef accepts or rejects; cooks mark tickets plated; waiters collect. A waiter cannot mark a dish cooked. That is the actor permission on each transition.

**The price is written on the ticket when the order is taken.** If the owner reprices the menu at 8 p.m., the 7:55 tables pay what they were quoted. That is the price snapshot.

**When a plate is ready, it goes to exactly one waiter.** Two waiters reaching for the same plate is resolved by whoever's hand is on it first, and the other walks away. That is the atomic claim.

**And the manager has a printed policy for what happens when a table walks out:** before cooking, no charge; after cooking, the kitchen is paid for the food. Nobody improvises. That is the refund policy derived from state.

## 96.4 Simple Explanation

**A food delivery order is a long-running process with one state machine, one frozen price, and one rider, and every change to it must go through a single authority that checks the change is legal.**

```
ORDER LIFECYCLE
  CREATED -> PLACED -> ACCEPTED -> PREPARING -> READY_FOR_PICKUP
          -> PICKED_UP -> DELIVERED

  side exits: PAYMENT_FAILED, REJECTED, CANCELLED
  each transition: which EVENT triggers it, and which ACTOR may send it

DELIVERY (separate lifecycle, separate aggregate)
  UNASSIGNED -> OFFERED -> ACCEPTED -> AT_RESTAURANT -> PICKED_UP -> DELIVERED
```

**Six decisions remove Section 96.1's six failures:**

| Failure | Decision | Chapter |
|---|---|---|
| Two riders on one order | **Atomic conditional claim** in the database | 16, 37 |
| Charged a different price | **Immutable price snapshot** from a quote the customer accepted | 80 |
| Coupon and fee interaction | **Pricing pipeline with explicit phases** | 83 (Strategy) |
| Cancelled order revived | **State machine with actor permissions,** plus optimistic versioning | 16 |
| Double charge on retry | **Idempotency key** on order placement and payment | 20 |
| Inconsistent refunds | **Refund policy as code,** a function of state and actor | 59 |

**And the patterns that carry it:**

| Pattern | Where |
|---|---|
| State machine (table form) | `OrderStateMachine`, `DeliveryStatus` |
| Strategy | `PricingRule`, `RiderRankingStrategy`, `RefundPolicy` |
| Adapter | `PaymentProvider` over payment gateways (Chapter 84) |
| Observer / domain events | `OrderStatusChanged` to notifications, ETA, analytics (Chapter 83) |
| Repository and dependency injection | `OrderRepository`, `DeliveryRepository` (Chapter 85) |
| Aggregate | `Order` and `Delivery` as separate consistency boundaries |

## 96.5 Technical Deep Dive

### 96.5.1 Requirements and scope

This chapter designs the **order service's internals**: the classes, state, and concurrency inside the component that owns orders and deliveries. Locating riders on a map, geospatial indexing, and city-scale dispatch optimisation are high level design concerns covered with Uber in Chapter 117. The boundary matters in an interview: say it out loud, as Chapter 4 recommends.

**Functional requirements:**

1. A customer builds a cart from one restaurant's menu and requests a price quote.
2. The quote itemises items, fees, discounts, and taxes, and is valid for a fixed time.
3. The customer places an order against a quote. The charged amount equals the quoted amount.
4. Payment is authorised at placement and captured at delivery (or at a policy-defined point).
5. The restaurant accepts or rejects within a time limit; no response is an automatic rejection.
6. The order moves through preparation, pickup, and delivery, driven by restaurant and rider actions.
7. A delivery is offered to riders and claimed by exactly one.
8. Cancellations are allowed at defined points by defined actors, with refunds and payouts computed by policy.
9. Customers, restaurants, and riders are notified of every status change.

**Non-functional requirements:**

| Property | Target | Why |
|---|---|---|
| Exactly one rider per delivery | Always | Section 96.1's 340 double assignments |
| Charged amount equals quoted amount | Always | Section 96.1's 1,150 customers |
| No duplicate orders from retries | Always | Section 96.1's 95 double charges |
| No illegal status transitions | Rejected with an error, never applied | Section 96.1's revived orders |
| Status change to notification | Under 2 s | Customers watch the tracking screen |
| Peak load | ~1 order placement per second per city, ~50 status events per second | 6,800 orders in two hours, each with roughly ten events |

The load is modest per city. **The difficulty of this system is correctness under concurrency, not throughput,** which is exactly what makes it an LLD problem.

### 96.5.2 Entities and responsibilities

| Class | One-sentence responsibility |
|---|---|
| `Money` | Signed amount in minor units with a currency |
| `Cart`, `CartLine` | The customer's current selection from one restaurant, mutable until quoting |
| `MenuItem` | A restaurant's item and its current price, owned by the menu service |
| `PricingRule` | Adds lines to a price breakdown in one phase |
| `PricingEngine` | Runs pricing rules in phase order to produce a breakdown |
| `PriceQuote` | Immutable, expiring, itemised price for one cart |
| `PriceSnapshot` | The accepted quote's lines, frozen inside the order forever |
| `Order` | Aggregate: lines, frozen price, status, and status history |
| `OrderStatus`, `OrderEvent`, `Actor` | The vocabulary of the lifecycle |
| `OrderStateMachine` | The table of legal transitions and who may trigger each |
| `Delivery` | Aggregate: the rider assignment and its own lifecycle |
| `RiderRankingStrategy` | Orders candidate riders for an offer |
| `DeliveryAssigner` | Makes offers, handles expiry, and performs the atomic claim |
| `PaymentProvider` | Authorise, capture, void, refund, with idempotency keys |
| `RefundPolicy` | Decides refund and payouts from state at cancellation and the cancelling actor |
| `OrderLifecycleService` | Application service: load, apply event, save, emit, in one transaction |
| `OutboxEvent` | Event row written in the same transaction as the state change (Chapter 52) |

**Two aggregates, not one.** `Order` and `Delivery` change for different reasons, at different rates, by different actors. A rider's app updates the delivery many times during a trip; the order's status changes a handful of times. Putting both in one aggregate with one version number means every rider update contends with every restaurant update. **Separate aggregates, linked by order id, each with its own optimistic version,** is the standard answer, and it follows Vaughn Vernon's rule of designing small aggregates.

### 96.5.3 Class design

```mermaid
classDiagram
    class Order {
        -UUID id
        -long version
        -UUID customerId
        -UUID restaurantId
        -String idempotencyKey
        -OrderStatus status
        -PriceSnapshot price
        -List~OrderLine~ lines
        -List~StatusChange~ history
        +apply(OrderEvent, Actor, Instant, String) OrderStatusChanged
    }
    class OrderStateMachine {
        +resolve(OrderStatus, OrderEvent, Actor) Transition
    }
    class OrderStatus {
        <<enumeration>>
        CREATED
        PLACED
        ACCEPTED
        PREPARING
        READY_FOR_PICKUP
        PICKED_UP
        DELIVERED
        PAYMENT_FAILED
        REJECTED
        CANCELLED
    }
    class PriceSnapshot {
        <<immutable>>
        -List~PriceLine~ lines
        -Money total
    }
    class PricingEngine {
        -List~PricingRule~ rules
        +quote(Cart, PricingInputs) PriceQuote
    }
    class PricingRule {
        <<interface>>
        +phase() PricingPhase
        +apply(PricingContext)
    }
    class Delivery {
        -UUID orderId
        -long version
        -DeliveryStatus status
        -UUID riderId
        -Set~UUID~ offeredTo
        -Instant offerExpiresAt
    }
    class DeliveryAssigner {
        +offer(UUID)
        +claim(UUID, UUID) boolean
        +expireOffers()
    }
    class RiderRankingStrategy {
        <<interface>>
        +rank(Order, List~RiderCandidate~) List~RiderCandidate~
    }
    class PaymentProvider {
        <<interface>>
        +authorise(String, Money, PaymentMethodRef) AuthResult
        +capture(String, String, Money)
        +voidAuthorisation(String, String)
        +refund(String, String, Money)
    }
    class RefundPolicy {
        <<interface>>
        +decide(Order, Actor) RefundDecision
    }
    class OrderLifecycleService {
        +handle(UUID, OrderEvent, Actor, String)
    }
    class OrderRepository {
        <<interface>>
    }
    class OutboxRepository {
        <<interface>>
    }

    Order --> OrderStatus
    Order --> PriceSnapshot
    Order ..> OrderStateMachine
    PricingEngine --> PricingRule
    PricingEngine ..> PriceSnapshot
    DeliveryAssigner --> RiderRankingStrategy
    DeliveryAssigner --> Delivery
    OrderLifecycleService --> OrderRepository
    OrderLifecycleService --> OutboxRepository
    OrderLifecycleService --> PaymentProvider
    OrderLifecycleService --> RefundPolicy
    OrderLifecycleService --> Order
```

ASCII version:

```
  customer app       restaurant tablet       rider app        timers, support
       |                    |                    |                  |
       +--------------------+---------+----------+------------------+
                                      |
                        OrderLifecycleService     (application service:
                        load -> apply -> save      one local transaction
                        -> outbox                  per event)
                         |        |         |
              OrderRepository  RefundPolicy  PaymentProvider <<adapter>>
                         |      <<strategy>>  authorise / capture /
                         v                    void / refund, idempotent
   +----------------------------------+      +------------------------------+
   | Order  (aggregate, @Version)     |      | Delivery (aggregate,@Version)|
   |   status --> OrderStateMachine   |      |   status, riderId, offeredTo |
   |              (from, event, actor)|      |   claimed ATOMICALLY by one  |
   |              -> to, or REJECTED  |      |   conditional UPDATE         |
   |   price: PriceSnapshot (frozen)  |      +------------------------------+
   |   history: StatusChange[]        |              ^
   +----------------------------------+              | DeliveryAssigner
                ^                                    | RiderRankingStrategy
                | snapshot of an accepted quote      |
   PricingEngine: rules run in PHASE order
     ITEMS -> ITEM_DISCOUNTS -> FEES -> ORDER_DISCOUNTS -> TAXES

   OutboxEvent rows --> relay --> Kafka --> notifications, ETA, analytics
```

### 96.5.4 The order lifecycle: a state machine with actors

Section 96.1's revived order came from `order.setStatus(PREPARING)`. **A setter has no idea what the current state is, who is calling, or whether the change makes sense.** Replace it with events, and a table that maps (current state, event, actor) to the next state.

```
                       PAYMENT_AUTHORISED (system)
   CREATED ------------------------------------------> PLACED
     | PAYMENT_DECLINED (system)                         |
     v                                                   | RESTAURANT_ACCEPTS (restaurant)
   PAYMENT_FAILED                                        v
                       RESTAURANT_REJECTS            ACCEPTED
   PLACED ------------------------------> REJECTED       | START_PREPARING (restaurant)
     (restaurant, or system on timeout)                  v
                                                     PREPARING
                                                         | MARK_READY (restaurant)
                                                         v
                                                  READY_FOR_PICKUP
                                                         | RIDER_PICKS_UP (rider)
                                                         v
                                                     PICKED_UP
                                                         | RIDER_DELIVERS (rider)
                                                         v
                                                     DELIVERED

   CANCEL is legal from PLACED (customer, support, system),
   from ACCEPTED and PREPARING (restaurant, support),
   from READY_FOR_PICKUP and PICKED_UP (support only).
   Nothing leaves DELIVERED, REJECTED, CANCELLED, or PAYMENT_FAILED.
```

```java
public enum OrderStatus {
    CREATED, PLACED, ACCEPTED, PREPARING, READY_FOR_PICKUP, PICKED_UP, DELIVERED,
    PAYMENT_FAILED, REJECTED, CANCELLED;

    public boolean isTerminal() {
        return this == DELIVERED || this == PAYMENT_FAILED
            || this == REJECTED || this == CANCELLED;
    }
}

public enum OrderEvent {
    PAYMENT_AUTHORISED, PAYMENT_DECLINED,
    RESTAURANT_ACCEPTS, RESTAURANT_REJECTS, START_PREPARING, MARK_READY,
    RIDER_PICKS_UP, RIDER_DELIVERS, CANCEL
}

public enum Actor { CUSTOMER, RESTAURANT, RIDER, SYSTEM, SUPPORT }

public record Transition(OrderStatus from, OrderEvent event, OrderStatus to, Set<Actor> actors) { }
```

```java
public final class OrderStateMachine {

    private static final Map<OrderStatus, Map<OrderEvent, Transition>> TABLE = index(List.of(
        t(CREATED,          PAYMENT_AUTHORISED, PLACED,           SYSTEM),
        t(CREATED,          PAYMENT_DECLINED,   PAYMENT_FAILED,   SYSTEM),
        t(PLACED,           RESTAURANT_ACCEPTS, ACCEPTED,         RESTAURANT),
        t(PLACED,           RESTAURANT_REJECTS, REJECTED,         RESTAURANT, SYSTEM),
        t(PLACED,           CANCEL,             CANCELLED,        CUSTOMER, SUPPORT, SYSTEM),
        t(ACCEPTED,         START_PREPARING,    PREPARING,        RESTAURANT),
        t(ACCEPTED,         CANCEL,             CANCELLED,        RESTAURANT, SUPPORT),
        t(PREPARING,        MARK_READY,         READY_FOR_PICKUP, RESTAURANT),
        t(PREPARING,        CANCEL,             CANCELLED,        RESTAURANT, SUPPORT),
        t(READY_FOR_PICKUP, RIDER_PICKS_UP,     PICKED_UP,        RIDER),
        t(READY_FOR_PICKUP, CANCEL,             CANCELLED,        SUPPORT),
        t(PICKED_UP,        RIDER_DELIVERS,     DELIVERED,        RIDER),
        t(PICKED_UP,        CANCEL,             CANCELLED,        SUPPORT)));

    public static Transition resolve(OrderStatus from, OrderEvent event, Actor actor) {
        Transition t = TABLE.getOrDefault(from, Map.of()).get(event);
        if (t == null) {
            throw new IllegalTransitionException(from, event);       // HTTP 409
        }
        if (!t.actors().contains(actor)) {
            throw new ActorNotPermittedException(actor, event, from); // HTTP 403
        }
        return t;
    }

    private static Transition t(OrderStatus from, OrderEvent e, OrderStatus to, Actor... actors) {
        return new Transition(from, e, to, EnumSet.copyOf(Arrays.asList(actors)));
    }

    private static Map<OrderStatus, Map<OrderEvent, Transition>> index(List<Transition> all) {
        Map<OrderStatus, Map<OrderEvent, Transition>> table = new EnumMap<>(OrderStatus.class);
        for (Transition t : all) {
            table.computeIfAbsent(t.from(), k -> new EnumMap<>(OrderEvent.class)).put(t.event(), t);
        }
        return Collections.unmodifiableMap(table);
    }
}
```

**The aggregate is the only code that changes status,** and it records every change with its cause:

```java
@Entity
@Table(name = "orders",
       uniqueConstraints = @UniqueConstraint(columnNames = {"customer_id", "idempotency_key"}))
public class Order {

    @Id private UUID id;
    @Version private long version;                 // optimistic concurrency (Chapter 16)
    @Column(name = "customer_id") private UUID customerId;
    private UUID restaurantId;
    @Column(name = "idempotency_key") private String idempotencyKey;

    @Enumerated(EnumType.STRING)
    private OrderStatus status;

    @Embedded private PriceSnapshot price;         // frozen at placement, never recomputed

    @OneToMany(cascade = CascadeType.ALL, orphanRemoval = true)
    @JoinColumn(name = "order_id")
    private List<OrderLine> lines = new ArrayList<>();

    @ElementCollection
    @CollectionTable(name = "order_status_history")
    private List<StatusChange> history = new ArrayList<>();

    protected Order() { }                          // for JPA

    public OrderStatusChanged apply(OrderEvent event, Actor actor, Instant at, String reason) {
        Transition t = OrderStateMachine.resolve(status, event, actor);
        OrderStatus previous = status;
        status = t.to();
        history.add(new StatusChange(previous, status, event, actor, at, reason));
        return new OrderStatusChanged(id, previous, status, event, actor, at);
    }

    // No setStatus(). Not public, not package-private, not anywhere.
    public OrderStatus status() { return status; }
    public PriceSnapshot price() { return price; }
    public UUID id() { return id; }
}
```

**Now replay Section 96.1's revived order.** The restaurant rejects: `PLACED` plus `RESTAURANT_REJECTS` gives `REJECTED`. The stale "start preparing" arrives: `REJECTED` has no transitions at all, so `resolve` throws, the tablet receives a 409 with the current status, and its UI refreshes. **The stale write cannot be applied, because the rule lives in the model rather than in each caller.**

**And the concurrent case.** A customer cancels at the same instant the restaurant accepts. Both requests load version 7 with status `PLACED`, both transitions are individually legal, and both try to save. The `@Version` column turns the second save into `UPDATE ... WHERE id = ? AND version = 7`, which matches zero rows, and JPA raises an optimistic locking failure. The application service retries once by reloading: the order is now `ACCEPTED` (or `CANCELLED`), and the retried event is evaluated against the new state, where it may legitimately fail. **Either way, the outcome is a legal sequence, never a blend of two.**

```java
@Service
public class OrderLifecycleService {

    private final OrderRepository orders;
    private final OutboxRepository outbox;
    private final Clock clock;

    // Retry wraps the transaction, so every attempt reloads the order in a
    // fresh transaction and re-evaluates the event against the latest state.
    @Retryable(retryFor = ObjectOptimisticLockingFailureException.class,
               maxAttempts = 3, backoff = @Backoff(delay = 20, multiplier = 2))
    @Transactional
    public OrderStatus handle(UUID orderId, OrderEvent event, Actor actor, String reason) {
        Order order = orders.findById(orderId)
            .orElseThrow(() -> new OrderNotFoundException(orderId));

        OrderStatusChanged change = order.apply(event, actor, clock.instant(), reason);

        // Same transaction as the state change: either both commit or neither.
        // A relay publishes outbox rows to Kafka afterwards (Chapter 52).
        outbox.save(OutboxEvent.of("order", orderId, change));
        return order.status();
    }
}
```

**Actor identity comes from authentication, not from the request body.** A restaurant tablet's token says which restaurant it is (Chapter 66); the controller maps the token to `Actor.RESTAURANT` and also checks that the order belongs to that restaurant. A request body that says `"actor": "SUPPORT"` is ignored.

### 96.5.5 Pricing: phases, rules, and a frozen snapshot

Two of Section 96.1's failures were pricing failures: a total recomputed after checkout, and rules applied in an accidental order. **The fix for the first is a snapshot; the fix for the second is phases.**

**Phases make evaluation order part of the design** rather than a side effect of list order:

```
ITEMS            menu price x quantity, plus options          (from the menu, at quote time)
ITEM_DISCOUNTS   "20% off pizzas", restaurant promotions      (sees item lines only)
FEES             delivery fee, small-order fee, surge         (sees discounted items)
ORDER_DISCOUNTS  coupons: free delivery, 10% off, $5 off     (sees items AND fees)
TAXES            per jurisdiction, on taxable lines           (sees everything above)
```

```java
public record Money(long minor, Currency currency) {
    public Money plus(Money o)  { requireSame(o); return new Money(Math.addExact(minor, o.minor), currency); }
    public Money negate()       { return new Money(Math.negateExact(minor), currency); }
    public boolean isNegative() { return minor < 0; }
    public static Money zero(Currency c) { return new Money(0, c); }

    /** Basis points, rounded explicitly. Discounts round in the customer's favour. */
    public Money percent(int basisPoints, RoundingMode mode) {
        BigDecimal result = BigDecimal.valueOf(minor)
            .multiply(BigDecimal.valueOf(basisPoints))
            .divide(BigDecimal.valueOf(10_000), 0, mode);
        return new Money(result.longValueExact(), currency);
    }

    private void requireSame(Money o) {
        if (!currency.equals(o.currency)) throw new IllegalArgumentException("currency mismatch");
    }
}

public enum LineType { ITEM, ITEM_DISCOUNT, DELIVERY_FEE, SURGE_FEE, SMALL_ORDER_FEE,
                       ORDER_DISCOUNT, TAX }

/** One line of the breakdown the customer sees. Discounts are negative amounts. */
public record PriceLine(LineType type, String label, Money amount, boolean taxable) { }

public enum PricingPhase { ITEMS, ITEM_DISCOUNTS, FEES, ORDER_DISCOUNTS, TAXES }

public interface PricingRule {
    PricingPhase phase();
    void apply(PricingContext ctx);
}
```

```java
public final class PricingContext {

    private final Cart cart;
    private final PricingInputs inputs;          // distance, surge factor, coupon, jurisdiction
    private final List<PriceLine> lines = new ArrayList<>();

    public void add(PriceLine line) { lines.add(line); }

    public Money sum(Set<LineType> types) {
        return lines.stream()
            .filter(l -> types.contains(l.type()))
            .map(PriceLine::amount)
            .reduce(Money.zero(inputs.currency()), Money::plus);
    }

    public List<PriceLine> lines() { return List.copyOf(lines); }
    public Cart cart() { return cart; }
    public PricingInputs inputs() { return inputs; }
}
```

Three rules, each a small class with one job:

```java
@Component
public class DeliveryFeeRule implements PricingRule {
    public PricingPhase phase() { return PricingPhase.FEES; }

    public void apply(PricingContext ctx) {
        Money base = ctx.inputs().baseDeliveryFee(ctx.inputs().distanceMetres());
        ctx.add(new PriceLine(LineType.DELIVERY_FEE, "Delivery", base, true));
        if (ctx.inputs().surgeBasisPoints() > 0) {
            Money surge = base.percent(ctx.inputs().surgeBasisPoints(), RoundingMode.HALF_EVEN);
            ctx.add(new PriceLine(LineType.SURGE_FEE, "Busy-time fee", surge, true));
        }
    }
}

@Component
public class FreeDeliveryCouponRule implements PricingRule {
    public PricingPhase phase() { return PricingPhase.ORDER_DISCOUNTS; }

    public void apply(PricingContext ctx) {
        if (!ctx.inputs().coupon().map(Coupon::isFreeDelivery).orElse(false)) return;
        // Runs after FEES, so the fee exists. Whether surge is waived too is a
        // product decision, and here it is written down rather than accidental.
        Money waived = ctx.sum(EnumSet.of(LineType.DELIVERY_FEE));
        ctx.add(new PriceLine(LineType.ORDER_DISCOUNT, "Free delivery", waived.negate(), true));
    }
}

@Component
public class PercentOffFoodCouponRule implements PricingRule {
    public PricingPhase phase() { return PricingPhase.ORDER_DISCOUNTS; }

    public void apply(PricingContext ctx) {
        Optional<Coupon> c = ctx.inputs().coupon().filter(Coupon::isPercentOffFood);
        if (c.isEmpty()) return;
        // Food only: items after item discounts. Never the fees (Section 96.1).
        Money food = ctx.sum(EnumSet.of(LineType.ITEM, LineType.ITEM_DISCOUNT));
        Money off = food.percent(c.get().basisPoints(), RoundingMode.UP);   // customer's favour
        Money capped = off.minor() > c.get().cap().minor() ? c.get().cap() : off;
        ctx.add(new PriceLine(LineType.ORDER_DISCOUNT, c.get().label(), capped.negate(), true));
    }
}
```

The engine sorts by phase once, and every quote runs the same sequence:

```java
@Component
public class PricingEngine {

    private final List<PricingRule> rules;

    public PricingEngine(List<PricingRule> rules) {       // Spring injects every rule bean
        this.rules = rules.stream()
            .sorted(Comparator.comparing(PricingRule::phase))
            .toList();
    }

    public PriceQuote quote(Cart cart, PricingInputs inputs, Clock clock) {
        PricingContext ctx = new PricingContext(cart, inputs);
        rules.forEach(rule -> rule.apply(ctx));
        Money total = ctx.sum(EnumSet.allOf(LineType.class));
        if (total.isNegative()) {
            throw new IllegalStateException("negative total for cart " + cart.id());
        }
        return new PriceQuote(UUID.randomUUID(), cart.customerId(), cart.contentHash(),
                              ctx.lines(), total, clock.instant().plus(Duration.ofMinutes(10)));
    }
}
```

**Adding a rule is a new class with a phase,** and the engine picks it up through injection, which is Chapter 3's "new requirement, new file" test. Two rules in the same phase must not depend on each other; if they do, they are in the wrong phase, or the phase needs splitting. A property test that runs random carts through every coupon combination and asserts the total is never negative and never below the food cost minus the maximum discount catches most interaction bugs before production.

**The quote is the contract.** It has an id, the hash of the cart it priced, the itemised lines, the total, and an expiry. When the customer places an order, they present the quote id. The order copies the quote's lines into an immutable `PriceSnapshot`, and payment is authorised and later captured for exactly that total. **A menu price change at 20:00 changes future quotes and no existing order,** which is Section 96.1's 1,150 customers fixed by construction.

```java
@Embeddable
public class PriceSnapshot {
    @ElementCollection
    @CollectionTable(name = "order_price_lines")
    private List<PriceLineEmbeddable> lines;     // copied from the quote, never edited
    private long totalMinor;
    private String currency;
    private UUID quoteId;                        // traceability: which quote was accepted

    protected PriceSnapshot() { }
    // No setters. Refunds and adjustments are separate records, not edits here.
}
```

### 96.5.6 Placing an order: idempotency and the payment boundary

Section 96.1's 95 double charges came from a retried request. **The client generates an idempotency key once per checkout attempt** and sends it with every retry. The server stores it with a unique constraint and returns the existing order for a repeated key (Chapter 20).

```java
@Service
public class OrderPlacementService {

    private final OrderRepository orders;
    private final QuoteStore quotes;
    private final PaymentProvider payments;
    private final OrderLifecycleService lifecycle;
    private final TransactionTemplate tx;
    private final Clock clock;

    public PlacedOrder place(PlaceOrderCommand cmd) {
        // 1. A repeated key returns the original result. Cheap fast path.
        Optional<Order> existing =
            orders.findByCustomerIdAndIdempotencyKey(cmd.customerId(), cmd.idempotencyKey());
        if (existing.isPresent()) return PlacedOrder.of(existing.get());

        // 2. Validate the quote: this customer, this cart, not expired.
        PriceQuote quote = quotes.find(cmd.quoteId())
            .filter(q -> q.customerId().equals(cmd.customerId()))
            .filter(q -> q.cartHash().equals(cmd.cartHash()))
            .filter(q -> q.expiresAt().isAfter(clock.instant()))
            .orElseThrow(QuoteInvalidException::new);   // client re-quotes and shows the new price

        // 3. Create the order in CREATED. Short transaction, no network calls inside.
        Order order;
        try {
            order = tx.execute(s -> orders.save(Order.create(cmd, quote, clock.instant())));
        } catch (DataIntegrityViolationException duplicateKey) {
            // Two retries raced past step 1. The unique constraint picked a winner.
            return PlacedOrder.of(orders
                .findByCustomerIdAndIdempotencyKey(cmd.customerId(), cmd.idempotencyKey())
                .orElseThrow());
        }

        // 4. Authorise OUTSIDE the transaction. The order id is the payment's
        //    idempotency key, so a retry of this step cannot authorise twice.
        AuthResult auth = payments.authorise(order.id().toString(),
                                             order.price().total(), cmd.paymentMethod());

        // 5. Record the outcome as a lifecycle event.
        lifecycle.handle(order.id(),
            auth.approved() ? OrderEvent.PAYMENT_AUTHORISED : OrderEvent.PAYMENT_DECLINED,
            Actor.SYSTEM, auth.reference());
        return PlacedOrder.of(order.id(), auth.approved());
    }
}
```

**Why is the payment call outside the database transaction?** Holding a transaction open across a network call to a payment provider holds row locks and a pooled connection for hundreds of milliseconds or seconds, and if the provider is slow the connection pool drains (Chapter 60's failure). Splitting it creates a new gap: the process can crash after step 3 and before step 5, leaving an order in `CREATED` with an unknown payment outcome. **The gap is closed by a sweeper, not by a longer transaction:**

```java
@Scheduled(fixedDelay = 60_000)
public void resolveStuckCreatedOrders() {
    for (Order o : orders.findByStatusAndCreatedAtBefore(OrderStatus.CREATED,
                                                         clock.instant().minusSeconds(120))) {
        // Ask the provider using the same idempotency key. It knows the truth.
        PaymentStatus s = payments.lookup(o.id().toString());
        OrderEvent e = s.authorised() ? OrderEvent.PAYMENT_AUTHORISED : OrderEvent.PAYMENT_DECLINED;
        lifecycle.handle(o.id(), e, Actor.SYSTEM, "reconciled by sweeper");
    }
}
```

This is the general pattern for any step that crosses a boundary: **a local record of intent, an idempotent external call keyed by that record, and a reconciler that resolves anything left in between.** It is a two-step saga (Chapter 59), and the same shape as the vending machine's journal in Chapter 95.

### 96.5.7 Assigning exactly one rider

**Ranking is a strategy; claiming is a database operation.** Keep them apart, because ranking changes often (product experiments, ML models, city-specific tuning) and claiming must never change its guarantee.

**Ranking.** The naive rule is "nearest idle rider". Production systems care about something subtler: **the rider should arrive at the restaurant when the food is ready.** Arrive early and the rider waits unpaid, unavailable for other orders; arrive late and the food goes cold.

```java
public record RiderCandidate(UUID riderId, Duration etaToRestaurant,
                             double acceptanceRate, int activeDeliveries) { }

public interface RiderRankingStrategy {
    List<RiderCandidate> rank(Order order, Duration foodReadyIn, List<RiderCandidate> nearby);
}

@Component
public class ReadyTimeMatchingStrategy implements RiderRankingStrategy {

    private static final double EARLY_WEIGHT = 1.0;   // seconds of rider idle time
    private static final double LATE_WEIGHT  = 2.0;   // seconds of food getting cold: worse

    @Override
    public List<RiderCandidate> rank(Order order, Duration foodReadyIn, List<RiderCandidate> nearby) {
        return nearby.stream()
            .filter(r -> r.activeDeliveries() == 0)
            .sorted(Comparator.comparingDouble(r -> cost(r, foodReadyIn)))
            .toList();
    }

    double cost(RiderCandidate r, Duration foodReadyIn) {
        long gap = r.etaToRestaurant().toSeconds() - foodReadyIn.toSeconds();
        double mismatch = gap < 0 ? -gap * EARLY_WEIGHT : gap * LATE_WEIGHT;
        // A rider who usually declines delays the order by a whole offer timeout.
        double declinePenalty = (1.0 - r.acceptanceRate()) * 30;
        return mismatch + declinePenalty;
    }
}
```

**Offering.** The assigner offers to the top few candidates at once, with a short expiry. Parallel offers are faster than one-at-a-time, and they are exactly what created Section 96.1's race.

**Claiming.** Accepting an offer is a single conditional `UPDATE`. The database evaluates the condition and performs the write atomically, so of two simultaneous accepts, **exactly one changes a row**.

```sql
CREATE TABLE deliveries (
    order_id          UUID PRIMARY KEY REFERENCES orders(id),
    status            TEXT        NOT NULL,       -- UNASSIGNED, OFFERED, ACCEPTED, ...
    rider_id          UUID,
    offered_to        UUID[]      NOT NULL DEFAULT '{}',
    offer_expires_at  TIMESTAMPTZ,
    version           BIGINT      NOT NULL DEFAULT 0
);

-- A rider can hold at most one active delivery. The database enforces it,
-- so no code path can forget. (With batching, this constraint moves to a
-- batches table: one active batch per rider.)
CREATE UNIQUE INDEX one_active_delivery_per_rider
    ON deliveries (rider_id)
 WHERE status IN ('ACCEPTED', 'AT_RESTAURANT', 'PICKED_UP');
```

```java
public interface DeliveryRepository extends JpaRepository<Delivery, UUID> {

    /** Returns 1 if this rider won the delivery, 0 if someone else did or the offer lapsed. */
    @Modifying
    @Query(value = """
        UPDATE deliveries
           SET rider_id = :riderId,
               status = 'ACCEPTED',
               version = version + 1
         WHERE order_id = :orderId
           AND status = 'OFFERED'
           AND :riderId = ANY (offered_to)
           AND offer_expires_at > now()
        """, nativeQuery = true)
    int claim(@Param("orderId") UUID orderId, @Param("riderId") UUID riderId);
}

@Service
public class DeliveryAssigner {

    private final DeliveryRepository deliveries;
    private final OutboxRepository outbox;

    @Transactional
    public ClaimResult accept(UUID orderId, UUID riderId) {
        int won;
        try {
            won = deliveries.claim(orderId, riderId);
        } catch (DataIntegrityViolationException alreadyBusy) {
            // The partial unique index fired: this rider already has an active job.
            return ClaimResult.RIDER_BUSY;
        }
        if (won == 0) {
            return ClaimResult.TAKEN;   // the app shows "No longer available" immediately
        }
        outbox.save(OutboxEvent.of("delivery", orderId, new RiderAssigned(orderId, riderId)));
        return ClaimResult.WON;
    }
}
```

**Read-then-write is the bug; a conditional write is the fix.** The original code loaded the delivery, checked `riderId == null` in Java, set the field, and saved. Both requests passed the check before either wrote. Moving the check into the `WHERE` clause makes the check and the write one atomic step, which is the cheapest correctness technique in Chapter 16. A `@Version` column on the entity would also work, raising an optimistic lock failure for the loser; the conditional update is preferred here because it expresses the business rule (still offered, offered to you, not expired) in one statement and needs no retry logic. **Neither needs a distributed lock** (Chapter 51), because the database row is already the single point of truth.

**Expiry and re-offering** run on a schedule. Several instances of the service run the sweeper, so it must not process the same delivery twice:

```sql
-- Each sweeper instance takes a disjoint batch of expired offers.
SELECT order_id
  FROM deliveries
 WHERE status = 'OFFERED' AND offer_expires_at <= now()
 ORDER BY offer_expires_at
 LIMIT 50
   FOR UPDATE SKIP LOCKED;
```

`SKIP LOCKED` lets each instance lock different rows without waiting on each other, which turns a table into a safe work queue. Each expired delivery is re-ranked excluding riders who already declined or let it lapse, and offered again with a widening radius.

### 96.5.8 Cancellation and refunds: policy as code

Section 96.1's refunds were improvised. **The refund is a pure function of facts the system already has:** the order's status at cancellation, who cancelled, and the frozen price.

| Status when cancelled | Cancelled by | Customer gets | Restaurant gets | Rider gets |
|---|---|---|---|---|
| `PLACED` | Customer, system | Full (authorisation voided) | Nothing | Nothing |
| `ACCEPTED` | Restaurant | Full | Nothing, and a reliability mark | Nothing |
| `PREPARING` | Restaurant | Full | Nothing | Nothing |
| `PREPARING` | Support (customer request) | Fees only | Food cost | Nothing |
| `READY_FOR_PICKUP` | Support | Fees only | Food cost | Nothing |
| `PICKED_UP` | Support (rider incident) | Full | Food cost | Fee for distance ridden |

The table is a sample policy, and markets differ. **What must not differ is that it is code, versioned, tested, and applied identically by every path**, whether the cancellation came from the app, the restaurant, or an agent.

```java
public record RefundDecision(Money customerRefund, Money restaurantPayout,
                             Money riderPayout, boolean voidInsteadOfRefund) { }

public interface RefundPolicy {
    RefundDecision decide(Order order, OrderStatus statusAtCancel, Actor cancelledBy);
}

@Component
public class StandardRefundPolicy implements RefundPolicy {

    @Override
    public RefundDecision decide(Order order, OrderStatus at, Actor by) {
        PriceSnapshot p = order.price();
        Money zero = Money.zero(p.currency());
        return switch (at) {
            case PLACED -> new RefundDecision(p.total(), zero, zero, true);
            case ACCEPTED -> new RefundDecision(p.total(), zero, zero, true);
            case PREPARING, READY_FOR_PICKUP -> by == Actor.RESTAURANT
                ? new RefundDecision(p.total(), zero, zero, true)
                : new RefundDecision(p.feesTotal(), p.foodTotal(), zero, false);
            case PICKED_UP -> new RefundDecision(p.total(), p.foodTotal(),
                                                 riderPartialFee(order), false);
            default -> throw new IllegalStateException("not cancellable from " + at);
        };
    }
}
```

**Void versus refund matters.** Before capture, the right action is to void the authorisation: the hold disappears and no money moves. After capture, it is a refund, which is a new money movement that can take days to reach the customer. Capturing late in the lifecycle, at pickup or delivery, makes most cancellations voids, which is cheaper and kinder.

**Executing the decision is a saga** (Chapter 59): void or refund the payment, record restaurant and rider adjustments, cancel the delivery and release the rider, notify all three parties. Each step is triggered from the outbox event `OrderStatusChanged(to = CANCELLED)`, is idempotent by order id plus step name, and retries independently. **The cancellation itself commits immediately**; the consequences converge shortly after.

### 96.5.9 Events and observers

Notifications, ETA updates, the restaurant tablet, analytics, and the support timeline all care about status changes. **None of them should be called from inside `Order.apply`**, or the order aggregate would depend on every consumer, and a slow push-notification provider would slow down order transitions.

Two mechanisms, for two scopes:

```java
// In-process, after commit: for side effects inside this service that must
// only happen if the transaction committed (cache eviction, metrics).
@Component
public class OrderMetrics {
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void on(OrderStatusChanged e) {
        meterRegistry.counter("orders.transition", "to", e.to().name()).increment();
    }
}
```

```
Across services: the OUTBOX row written in the same transaction (Chapter 52)
  orders tx:  UPDATE orders ...; INSERT INTO outbox (...)   -- atomic
  relay:      outbox -> Kafka topic "order-events", key = order_id
  consumers:  notification service, ETA service, analytics, support timeline

Key by order_id, so every event for one order lands in one partition and
consumers see them IN ORDER (Chapter 53). Consumers are idempotent on
(order_id, version), because the relay delivers at least once.
```

**This is the Observer pattern** (Chapter 83) stretched across a service boundary, which is publish/subscribe (Chapter 55). The `@TransactionalEventListener` is the in-process form; the outbox is the durable form. Using a plain `@EventListener` for cross-service effects is a common mistake: it fires before commit, so a notification can go out for a transition that is then rolled back.

## 96.6 Architecture Diagram

```mermaid
graph TB
    CA[Customer app] -->|quote, place order<br/>Idempotency-Key| API[Order API<br/>actor from auth token]
    RT[Restaurant tablet] -->|accept, reject, ready| API
    RA[Rider app] -->|accept offer, picked up, delivered| API
    API --> PE[PricingEngine<br/>phases: ITEMS, ITEM_DISCOUNTS,<br/>FEES, ORDER_DISCOUNTS, TAXES]
    PE --> QS[(Quote store<br/>10 min expiry)]
    API --> OPS[OrderPlacementService<br/>idempotent, quote-validated]
    OPS --> PP[PaymentProvider adapter<br/>authorise, capture, void, refund<br/>key = order id]
    API --> OLS[OrderLifecycleService<br/>load, apply, save, outbox]
    OLS --> SM[OrderStateMachine<br/>from, event, actor -> to]
    OLS --> DB[(PostgreSQL<br/>orders @Version<br/>deliveries<br/>outbox)]
    API --> DA[DeliveryAssigner<br/>conditional UPDATE claim<br/>unique active rider index]
    DA --> RS[RiderRankingStrategy]
    DA --> DB
    DB --> RELAY[Outbox relay] --> K[Kafka order-events<br/>key = order_id]
    K --> N[Notifications]
    K --> ETA[ETA service]
    K --> SAGA[Cancellation saga<br/>RefundPolicy]
    SAGA --> PP
```

```
  customer app        restaurant tablet        rider app
       |                     |                     |
       +---------------------+---------------------+
                             |
                   Order API (actor from the auth token)
          +------------------+------------------+-------------------+
          |                  |                  |                   |
   PricingEngine     OrderPlacementService  OrderLifecycleService  DeliveryAssigner
   phased rules      idempotency key        load -> apply ->       rank (strategy)
   -> PriceQuote     quote validated        save + outbox          offer to top N
   (expires 10m)     CREATED -> authorise   via OrderStateMachine  claim = ONE
                     -> PLACED              (from, event, actor)   conditional UPDATE
                          |                        |                    |
                   PaymentProvider          +------+--------------------+
                   (key = order id)         |   PostgreSQL               |
                   authorise / capture /    |   orders (@Version)        |
                   void / refund            |   deliveries (+ partial    |
                          ^                 |     unique index per rider)|
                          |                 |   outbox                   |
                          |                 +-------------+--------------+
                          |                               |
                          |                        outbox relay
                          |                               |
                          |               Kafka "order-events" (key = order_id)
                          |                 |            |             |
                          +---- cancellation saga   notifications   ETA, analytics
                                (RefundPolicy)
```

## 96.7 Request Flow

An order from quote to delivery, including two riders racing for the same offer and a stale restaurant action.

```mermaid
sequenceDiagram
    participant C as Customer app
    participant API as Order API
    participant PE as PricingEngine
    participant PP as PaymentProvider
    participant DB as PostgreSQL
    participant R1 as Rider A
    participant R2 as Rider B
    participant T as Restaurant tablet

    C->>API: POST /quotes (cart)
    API->>PE: quote(cart)
    PE-->>C: quote Q1: items 24.00, delivery 2.99, coupon -2.99, tax, total 26.16
    C->>API: POST /orders (Q1, Idempotency-Key K)
    API->>DB: INSERT order CREATED (customer, K) unique
    API->>PP: authorise(order id, 26.16)
    Note over C,API: client times out and retries with key K
    C->>API: POST /orders (Q1, key K)
    API-->>C: existing order returned, no second charge
    PP-->>API: approved
    API->>DB: apply PAYMENT_AUTHORISED: CREATED -> PLACED + outbox
    T->>API: RESTAURANT_ACCEPTS, then START_PREPARING
    API->>DB: PLACED -> ACCEPTED -> PREPARING
    API->>R1: offer (expires 30 s)
    API->>R2: offer (expires 30 s)
    R1->>API: accept
    R2->>API: accept
    API->>DB: UPDATE ... WHERE status = 'OFFERED' (A)
    DB-->>API: 1 row: A wins
    API->>DB: UPDATE ... WHERE status = 'OFFERED' (B)
    DB-->>API: 0 rows
    API-->>R2: no longer available
    T->>API: MARK_READY
    R1->>API: RIDER_PICKS_UP, then RIDER_DELIVERS
    API->>PP: capture(order id, 26.16) exactly the quoted total
    T->>API: stale START_PREPARING from offline queue
    API-->>T: 409: order is DELIVERED
```

1. **The quote is itemised and expiring,** and the customer sees exactly what they will pay.
2. **The idempotency key makes the retry return the original order,** and the payment's own key makes a repeated authorisation impossible.
3. **Payment happens outside the database transaction,** with a sweeper for the gap.
4. **Every status change is an event checked against the state machine,** with the actor taken from authentication.
5. **Two riders accept; one conditional update wins.** The loser hears immediately, not after riding to the restaurant.
6. **Capture uses the snapshot total,** never a recomputation.
7. **A stale action is rejected with the current status,** not applied.

## 96.8 Internal Components

| Component | Responsibility | Failure mode if done naively | Guard |
|---|---|---|---|
| `OrderStateMachine` | Legal transitions and actors | `setStatus` from anywhere; stale writes revive orders | Table of (from, event, actor) to next |
| `Order` aggregate | Status, lines, frozen price, history | Fields edited by many services | Only `apply` changes status; `@Version` |
| `OrderLifecycleService` | One transaction per event | Event applied, notification lost or sent for a rollback | Outbox in the same transaction |
| `PricingEngine` | Ordered rule evaluation | Coupons before fees; discounts on fees | Explicit phases |
| `PricingRule`s | One pricing concern each | One giant `calculateTotal` | Strategy per rule, injected |
| `PriceQuote` | The price the customer agrees to | Recomputed at capture | Expiring quote, cart hash, snapshot copied into order |
| `Money` | Exact amounts, explicit rounding | `double`, implicit rounding | Minor units; rounding mode per rule |
| Idempotency key | Safe retries | Duplicate orders and charges | Unique (customer, key); order id as payment key |
| Payment boundary | External money movement | Transaction held across network calls | Short transactions plus a reconciling sweeper |
| `DeliveryAssigner.claim` | Exactly one rider | Read, check, write race | Conditional `UPDATE`; partial unique index |
| Offer sweeper | Re-offer expired offers | Two instances process one delivery | `FOR UPDATE SKIP LOCKED` |
| `RefundPolicy` | Refunds and payouts | Agents improvise | Pure function of state, actor, snapshot |
| Cancellation saga | Execute consequences | Partial compensation | Idempotent steps from the outbox |
| Event consumers | Notifications, ETA, analytics | Out-of-order or duplicate processing | Partition by order id; dedupe on version |

## 96.9 Production Example

**Chris Richardson's *Microservices Patterns* uses a food delivery application, FTGO, as its running example,** and it is the most detailed published design of this exact domain. The book models the order as an aggregate with an explicit state machine, implements order creation as a saga across order, kitchen, accounting, and delivery services, and uses the transactional outbox for reliable events. Its `Order` and `Ticket` aggregates make the same split this chapter makes between `Order` and `Delivery`: separate lifecycles, separate consistency boundaries.

**DoorDash's engineering blog has described its dispatch system** as an optimisation over many deliveries and many Dashers at once, using predictions of food preparation time and travel time, rather than greedily assigning the nearest driver. That is Section 96.5.7's ranking idea at city scale: the objective is arrival matched to readiness, not proximity. The LLD consequence is the one this chapter draws: ranking sits behind an interface so that a sophisticated optimiser can replace a simple heuristic without touching how a claim is made atomic.

**Uber's engineering blog introduced its Michelangelo machine learning platform using Uber Eats' estimated time of delivery as an example,** predicting how long a meal will take to prepare and deliver from features of the restaurant, the order, and current conditions. Those predictions are the `foodReadyIn` and `etaToRestaurant` inputs to the ranking strategy.

**Stripe's idempotency keys are the canonical public design for safe retries of payment requests,** and Brandur Leach's widely read article on implementing Stripe-like idempotency keys in PostgreSQL walks through the same structure as Section 96.5.6: record the key durably, make each external call idempotent, and recover requests interrupted between steps.

**And PostgreSQL's `SKIP LOCKED`** is documented as the mechanism for building queue-like workloads on a table, which is how Section 96.5.7's offer sweeper runs safely on several instances.

## 96.10 Advantages

- **Exactly one rider per delivery,** enforced by the database, not by hope.
- **Customers pay the quoted total,** because the price is a snapshot rather than a calculation.
- **Pricing rules compose predictably,** because their order is a declared phase.
- **Stale and illegal transitions are rejected,** with a clear error and the current state.
- **Retries are safe** at both the order and payment levels.
- **Refunds are consistent and auditable,** because they are computed from state.
- **Every status change has a recorded cause and actor,** which turns disputes into lookups.
- **New rules, strategies, and consumers are new classes,** not edits to the order.

## 96.11 Limitations

- **More moving parts.** Quotes, snapshots, outbox, sweepers, and sagas are each simple, and together they are a lot to understand.
- **Eventual consistency for consequences.** Notifications, refunds, and ETA updates trail the state change by seconds.
- **Quote expiry creates friction.** A customer who lingers must re-quote and may see a different price.
- **Optimistic concurrency retries under contention,** and a pathological burst on one order can exhaust retries.
- **The refund table encodes business policy,** so changes need product sign-off and versioning, not just a deploy.
- **The partial unique index assumes one active delivery per rider;** batching requires remodelling.
- **The state machine is linear.** Real operations add states (rider reassigned mid-trip, partial orders, substitutions) that complicate it.

## 96.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Explicit state machine with actors | Illegal and stale transitions rejected | Table maintenance as states grow | Section 96.1's revived orders |
| `@Version` on aggregates | Concurrent edits serialised safely | Retries under contention | Lost updates |
| Separate `Order` and `Delivery` aggregates | Less contention, clearer ownership | Two records to keep in step | Rider pings contend with restaurant actions |
| Pricing phases | Deterministic rule interaction | Rules must fit a phase | Coupon and fee ordering bugs |
| Quote plus snapshot | Charged equals shown | Quote storage, expiry friction | Charged a recomputed price |
| Idempotency key with unique constraint | Safe client retries | Key storage and lookup | Duplicate orders and charges |
| Payment outside the transaction plus sweeper | Short transactions, healthy pool | A reconciler to build and monitor | Pool exhaustion when the provider is slow |
| Parallel offers plus conditional claim | Fast assignment, still exactly one | Losers see "no longer available" | Slow one-at-a-time offers, or double assignment |
| Capture late (at delivery) | Most cancellations are voids | Authorisation must outlive the order | Refunds for most cancellations |
| Outbox for events | No lost or phantom notifications | Relay, ordering, dedupe | Notifications for rolled-back changes |

**The trade at the centre is speed versus single ownership.** Offering to several riders, letting several actors act concurrently, and retrying freely all make the system faster and friendlier, and every one of them creates contention. The design accepts the contention and resolves it at one point each: the conditional update, the version column, the idempotency key. **Concurrency is allowed everywhere and resolved in exactly one place per resource.**

## 96.13 Common Mistakes

- **A public `setStatus`,** letting any code path move an order anywhere.
- **Trusting the actor field in the request body** instead of the authenticated identity.
- **Read-check-write for rider assignment,** instead of a conditional update.
- **Recomputing price at capture** from the live menu.
- **Pricing rules in a list with no declared order.**
- **Percentage discounts applied to fees** when the product meant food.
- **`double` for money, or rounding left to the library default.**
- **No idempotency key on order placement,** or a key without a unique constraint.
- **Holding a database transaction open across a payment call.**
- **No reconciler** for orders stuck between local commit and external confirmation.
- **Publishing events with `@EventListener` before commit,** or calling consumers directly from the aggregate.
- **One giant aggregate** for order, delivery, and payment, so every update contends.
- **Refunds decided by people** rather than computed from state.
- **Capturing payment at placement,** turning every cancellation into a slow refund.

## 96.14 Interview Questions

**Q: What are the core entities and aggregates?**
Order (lines, frozen price, status, history) and Delivery (rider assignment and its lifecycle) as separate aggregates; Cart and PriceQuote before ordering; Payment through an adapter; RefundPolicy and ranking strategies as pluggable policies.

**Q: How do you model the order lifecycle?**
An explicit table of (from state, event, permitted actors) to next state. The aggregate's only mutator is `apply(event, actor)`, which consults the table and records history. No setter for status.

**Q: How do you ensure only one rider gets an order?**
A conditional `UPDATE` that sets the rider only where the delivery is still offered, offered to this rider, and unexpired; the row count says who won. A partial unique index stops a rider holding two active deliveries.

**Q: How do you stop a stale restaurant action from overriding a cancellation?**
Terminal states have no outgoing transitions, so the stale event is rejected. Concurrent conflicting events are serialised by the version column and re-evaluated after reload.

**Q: How is the price computed, and how do you guarantee the customer pays what they saw?**
Rules run in declared phases: items, item discounts, fees, order discounts, taxes. The result is an expiring quote; placing an order copies it into an immutable snapshot, and authorise and capture use that total.

**Q: How do you prevent duplicate orders when the client retries?**
A client-generated idempotency key with a unique constraint per customer, returning the existing order on repeat, and the order id as the idempotency key for the payment call.

**Q: Why not call the payment provider inside the database transaction?**
It holds locks and a connection across a slow network call and drains the pool under provider latency. Use short local transactions, an idempotent external call, and a sweeper that reconciles stuck orders.

**Q: How do you compute refunds?**
As a pure function of status at cancellation, cancelling actor, and the snapshot, executed as an idempotent saga triggered from the outbox. Void before capture, refund after.

**Q: How do notifications stay consistent with the order state?**
Outbox rows written in the same transaction, relayed to a topic keyed by order id so events stay ordered, with consumers deduplicating on order id and version.

**Q: How would you add order batching, one rider carrying two orders?**
Introduce a Batch aggregate that owns the rider claim, move the one-active-assignment constraint to batches, and extend the ranking strategy to score pairs. Order lifecycles are unchanged.

## 96.15 Production Best Practices

- **Model the lifecycle as a transition table with actors,** and remove every status setter.
- **Derive the actor from authentication,** and check resource ownership as well as role.
- **Version every aggregate** and retry optimistic failures a bounded number of times.
- **Keep aggregates small:** order and delivery separate, linked by id.
- **Price in declared phases,** with each rule a small injected strategy and property tests over coupon combinations.
- **Quote, then snapshot.** Never recompute a placed order's price.
- **Money in minor units with explicit rounding modes,** and a stated direction for discounts.
- **Idempotency keys on every client-initiated write that can be retried,** backed by a unique constraint.
- **Never hold a database transaction across a network call;** reconcile the gap with a sweeper.
- **Claim with a conditional update,** and back invariants with database constraints.
- **Use `SKIP LOCKED` for table-backed work queues** run by several instances.
- **Authorise at placement, capture late,** so most cancellations are voids.
- **Write refund policy as code,** versioned and tested per market.
- **Publish events through an outbox,** keyed by order id, with idempotent consumers.
- **Record every transition's cause and actor,** and expose it to support tooling.

## 96.16 Summary

A food delivery order is a long-running process touched by customers, restaurants, riders, payment providers, timers, and support agents, often concurrently and often with stale information. Section 96.1's platform modelled none of that: status was a column anyone could overwrite, price was a calculation that could be rerun, and assignment was a read followed by a write. Six visible failures on one Friday night all followed from that.

**The order's lifecycle is an explicit state machine with actors.** A table maps each current state and event to the next state and the actors permitted to cause it; the aggregate's only mutator consults the table and records the change with its cause. Stale actions against terminal states are rejected with the current status, and concurrent conflicting actions are serialised by a version column and re-evaluated against whatever state won. Order and delivery are separate aggregates, because they change at different rates for different reasons, and joining them would make every rider update contend with every restaurant update.

**Price is computed once and then frozen.** Pricing rules are small strategies that run in declared phases, so a free-delivery coupon always sees the delivery fee, and a percentage discount applies only to the lines it names. The result is an itemised, expiring quote; placing an order copies it into an immutable snapshot, and both authorisation and capture use that total. A menu change during the rush changes future quotes and nothing else.

**Every contended resource has exactly one point of resolution.** A rider claims a delivery with a conditional update whose row count names the single winner, backed by a partial unique index that stops a rider holding two active jobs. A retried order placement is resolved by an idempotency key with a unique constraint, and the order id is the payment's idempotency key. Payment calls stay outside database transactions, and a sweeper reconciles any order left between a local commit and an external confirmation.

**Consequences are computed, not improvised.** Refunds and payouts are a pure function of the status at cancellation, who cancelled, and the frozen price, executed as an idempotent saga from the outbox. Notifications and other consumers receive events through the same outbox, keyed by order id so they arrive in order. The result is a design where concurrency is permitted everywhere for speed and resolved in exactly one place per resource for correctness, which is the shape of almost every LLD problem in this part of the book.

## 96.17 Quick Revision Notes

- **Two aggregates:** `Order` (lines, frozen price, status, history) and `Delivery` (rider, offers). Each has `@Version`.
- **Lifecycle:** CREATED, PLACED, ACCEPTED, PREPARING, READY_FOR_PICKUP, PICKED_UP, DELIVERED; exits PAYMENT_FAILED, REJECTED, CANCELLED.
- **Transition table: (from, event) to next, with permitted ACTORS.** No `setStatus`. Terminal states have no exits.
- **Actor comes from the auth token,** never the request body.
- **Concurrent events:** version conflict, reload, re-evaluate. Outcome is always a legal sequence.
- **Pricing phases:** ITEMS, ITEM_DISCOUNTS, FEES, ORDER_DISCOUNTS, TAXES. Each rule is a strategy with a phase.
- **Quote (itemised, expiring, cart hash) to snapshot (frozen in order).** Capture = snapshot total.
- **Money in minor units; explicit rounding; discounts round in the customer's favour.**
- **Idempotency key + unique constraint** on placement; **order id = payment idempotency key.**
- **No network calls inside DB transactions;** a **sweeper** resolves stuck CREATED orders.
- **Rider claim = one conditional UPDATE;** row count names the winner. **Partial unique index:** one active delivery per rider.
- **`FOR UPDATE SKIP LOCKED`** for multi-instance sweepers.
- **Refund = f(status at cancel, actor, snapshot).** Void before capture, refund after. **Capture late.**
- **Events via outbox,** keyed by order id, idempotent consumers. `@TransactionalEventListener(AFTER_COMMIT)` in-process.

## 96.18 Mini Quiz

1. Two riders tap "Accept" in the same millisecond. Walk through what happens in this design.
2. Why is `Order.setStatus` dangerous even if every caller "checks the status first"?
3. A free-delivery coupon is applied, but the customer is still charged a delivery fee. What design flaw is most likely, and what is the fix?
4. Why is the price snapshot copied into the order rather than referenced from the quote?
5. Why is the payment authorisation outside the database transaction, and what new problem does that create?
6. Why are `Order` and `Delivery` separate aggregates?
7. A support agent cancels an order in `PREPARING` at the customer's request. Using the sample policy, what happens to the money, and why is capturing late helpful?

**Answers**

1. Both requests reach `DeliveryAssigner.accept`, and each runs the conditional `UPDATE` that sets the rider only where the delivery's status is still `OFFERED`, the rider is in the offered set, and the offer has not expired. The database executes the two updates one after the other on that row: the first matches, changes status to `ACCEPTED`, and reports one row; the second re-evaluates the `WHERE` clause against the updated row, finds the status is no longer `OFFERED`, and reports zero rows. The first rider receives "won" and an outbox event is written in the same transaction; the second receives "no longer available" immediately and never rides to the restaurant. If the winner already held another active delivery, the partial unique index would have rejected the update instead, so the invariant of one active job per rider also holds.

2. Because checking and setting are two separate steps, and the state can change between them. Two callers can each read `PLACED`, each decide their change is legal, and each write, so the final status depends on timing rather than rules. Worse, each caller implements its own idea of which transitions are legal, so the rules drift: the restaurant tablet's path allowed `PREPARING` after a cancellation because nobody wrote that check there. Replacing the setter with `apply(event, actor)` puts the rules in one table owned by the aggregate, and the version column makes the read and write atomic with respect to other writers, so a stale or conflicting change is rejected instead of silently winning.

3. The coupon rule ran before the delivery fee rule, so when it looked for a delivery fee to waive there was nothing to waive, and the fee was added afterwards at full price. It is a rule-ordering bug, and it arises whenever rules are applied in list or registration order with no declared semantics. The fix is to give every rule a phase and run phases in a fixed order (items, item discounts, fees, order discounts, taxes), so a coupon in the order-discount phase always sees every fee. It also forces an explicit product decision about whether surge fees are waived, which was previously decided by accident.

4. Because the order must be self-contained and immutable with respect to price for its whole life. Quotes expire and may be purged from their store; menus, fees, and coupon definitions change. If the order held only a reference, a later recomputation or a purged quote would leave the order's price undefined or different, which is exactly how Section 96.1 charged 1,150 customers a different amount. Copying the itemised lines and total into the order at placement makes the price part of the order record: capture, receipts, refunds, and disputes all read the same frozen numbers, and adjustments are recorded as separate entries rather than edits.

5. A payment call crosses the network to a provider whose latency is outside your control. Inside a transaction it would hold row locks and a pooled database connection for its whole duration, so a slow provider would drain the connection pool and stall every other request, which is the cascading failure of Chapter 60. Moving the call outside creates a gap: the order can be committed in `CREATED` and the process can crash before recording the authorisation result. The gap is closed by making the payment call idempotent, keyed by the order id, and running a sweeper that finds orders stuck in `CREATED` and asks the provider for the outcome using the same key, then applies the matching event.

6. Because they change for different reasons, at different rates, under different actors. The order's status changes perhaps eight times, mainly from the restaurant and the customer; the delivery changes with offers, expiries, claims, and rider progress, sometimes many times a minute. A single aggregate with one version number would make every rider update conflict with every restaurant update, producing retries and lost work for no business reason. Separate aggregates, each with its own version and linked by order id, keep each consistency boundary as small as its invariant requires: the order guarantees legal lifecycle transitions, and the delivery guarantees exactly one rider.

7. The policy for `PREPARING` cancelled by support at the customer's request refunds the fees to the customer and pays the restaurant for the food, since the kitchen has started cooking and the cancellation is not the restaurant's fault; the rider receives nothing because no trip was made. The decision is computed from the snapshot, so the amounts are exact and identical to what any other path would compute. Because payment was only authorised at placement and is captured late, the customer's side is handled by capturing only the food portion (or voiding and charging the food amount, depending on the provider's support for partial capture) rather than capturing the full total and then issuing a refund that takes days to arrive. Late capture turns most cancellations into cheap, immediate adjustments instead of refunds.

## 96.19 Hands-on Exercise

**Part 1: the state machine.** Implement `OrderStateMachine` and the `Order` aggregate with no status setter. Write a table-driven test that tries every (status, event, actor) combination and asserts that exactly the transitions in Section 96.5.4 succeed.

**Part 2: break and fix assignment.** Implement claim as load, check `riderId == null`, set, save. Fire 1,000 pairs of concurrent accepts against PostgreSQL in Testcontainers and count double assignments. Replace it with the conditional `UPDATE` and the partial unique index, and confirm zero.

**Part 3: pricing phases.** Implement the five phases and at least five rules, including free delivery, percent off food with a cap, a small-order fee, and surge. Write a property-based test over random carts and coupon combinations asserting that the total is never negative and that fees are never discounted by food-only coupons. Then shuffle rule registration order and confirm totals do not change.

**Part 4: quote and snapshot.** Change a menu price between quoting and placing, and between placing and capturing. Assert that the placed order and the captured amount equal the quote total.

**Part 5: idempotent placement.** Send the same placement request ten times concurrently with one idempotency key. Assert one order and one authorisation. Then kill the process between the order insert and the authorisation result, run the sweeper, and assert the order reaches `PLACED` or `PAYMENT_FAILED` correctly.

**Part 6: stale actions.** Reject an order, then replay a `START_PREPARING` from an offline tablet queue. Assert a 409 with the current status. Then send a customer cancel and a restaurant accept concurrently and assert the final state is one of the two legal outcomes, never a mixture.

**Part 7: refunds as code.** Implement `StandardRefundPolicy` and test every row of the policy table. Add a market-specific policy as a new class, and count how many existing files changed.

## 96.20 Further Reading

- Chris Richardson, *Microservices Patterns*, for the FTGO food delivery application, order sagas, aggregates, and the transactional outbox.
- Vaughn Vernon, "Effective Aggregate Design" (three-part essay) and *Implementing Domain-Driven Design*, for small aggregates and consistency boundaries.
- Eric Evans, *Domain-Driven Design*, for aggregates, value objects, and repositories.
- Brandur Leach, "Implementing Stripe-like Idempotency Keys in Postgres", and Stripe's API documentation on idempotent requests and manual capture.
- The PostgreSQL documentation on `SELECT ... FOR UPDATE SKIP LOCKED` and on partial indexes.
- DoorDash's engineering blog posts on dispatch and delivery assignment, and Uber's engineering post introducing Michelangelo, for prediction-driven assignment.
- Martin Fowler, *Patterns of Enterprise Application Architecture*, for optimistic offline locking and the money pattern.
- Chapter 16 for optimistic concurrency and conditional writes, Chapter 20 for idempotency, Chapter 52 for the outbox, Chapter 53 for partition ordering, Chapter 59 for sagas, Chapter 66 for authentication and authorisation, Chapters 83 to 85 for Strategy, Observer, Adapter, Repository, and dependency injection, Chapter 95 for the journal-and-recover pattern on a device, and Chapter 117 for rider dispatch at city scale.

---

**Next chapter: Chapter 97, The Framework and Clarifying Requirements.** Part 4 begins: the reusable method for a forty-five minute system design interview, starting with the first ten minutes, where clarifying scope and estimating scale decide whether the rest of the interview designs the right system.
