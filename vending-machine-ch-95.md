# Chapter 95: Vending Machine

## 95.1 Problem Statement

An operator runs 1,200 snack and drink machines in hospitals, railway stations, and office lobbies. A new controller firmware is rolled out to add contactless card payments. It is built by a small team in six weeks and passes a bench test on three machines.

**In the first month after rollout, customer complaints rise from about 250 a month to 3,100, and refunds and chargebacks cost the operator $38,000.** None of the hardware changed. Every fault is in the controller software.

**Paid, nothing dropped.** A customer inserts $2.00 and selects B4. The software's stock count says B4 has three items, because a route driver refilled the machine without updating the count. In reality the coil is empty. The motor turns, nothing falls, and the sale is recorded as complete. **The machine kept the money because it trusted a counter instead of a sensor.**

**Two items for one payment.** A customer presses B4 twice in quick succession. The keypad handler and the selection handler run on different threads, both read the state as "has money", and both start a vend. About 0.4 percent of sales dispense two items.

**Wrong change.** A $1.35 item paid with $2.00 should return 65 cents. The firmware computes change in `double`: `2.00 - 1.35` is `0.6499999999999999`, which becomes 64 cents after truncation. The machine has no 1-cent coins, so the greedy change routine pays 60 cents and stops. Separately, a machine with plenty of dimes but no nickels refuses to make 30 cents of change it could have made with three dimes, because greedy took a quarter first and then found no nickel.

**Charged, nothing dispensed.** A thunderstorm causes a brief power cut across a hospital campus. Forty-one machines were mid-transaction. Their cards had been authorised, and on reboot the controller had no record of the transaction at all, so it neither dispensed nor released the authorisation. **The authorisations were captured by a nightly batch job, and 410 customers across the fleet were charged for products they never received** over the month.

**And charged for a jam.** When a spiral jammed, the controller logged the fault and still captured the card payment, because capture was triggered by "vend started" rather than "item detected".

**A vending machine looks like the simplest possible state machine. It is actually a small payment terminal, a cash-handling device, and an inventory system that must stay correct across concurrent hardware events and power loss.**

## 95.2 Why This Problem Exists

**Money must be exact, and the default numeric type is not.** Binary floating point cannot represent most decimal fractions, so arithmetic on prices in `double` drifts by fractions of a cent that become whole cents on rounding.

**The physical world and the software's model of it diverge.** Counters say three items; the coil is empty. Software that trusts its own model over a sensor will charge for things that did not happen.

**Events arrive concurrently from independent hardware.** A coin mechanism, a bill validator, a keypad, a card reader, a drop sensor, and timers all deliver events on their own schedule, often on their own threads. Without a single point of serialisation, two events can both see the same state and both act on it.

**Change-making with a limited supply of coins is not the textbook greedy problem.** Greedy is optimal for well-designed coin systems with unlimited coins. A real machine has a finite number of each coin in its tubes, and greedy fails the moment one denomination runs out.

**Card payments are two-phase.** Authorisation reserves money; capture takes it. Anything that can fail between them, a jam, a power cut, a lost network, must lead to a defined outcome, or the customer pays for nothing.

**And a machine runs unattended for weeks.** There is nobody to ask what happened. Whatever the controller knew before a reboot is lost unless it was written durably.

## 95.3 Real World Analogy

A market stall run by one careful shopkeeper.

**The shopkeeper serves one customer at a time.** When two people shout their orders at once, they do not hand out two items for one payment; they finish one transaction before starting the next. That is the single event loop.

**Their behaviour depends on where they are in the sale.** Before you pay, they will tell you prices but not hand anything over. Once you have paid, they will take your order. While they are bagging your item, they ignore new orders. That is the State pattern: same requests, different response per stage.

**They count change from what is actually in the till.** If they have no 5-cent coins, they do not give you 60 cents and shrug; they work out whether three dimes would do, and if they genuinely cannot make change, they say so before taking your money. That is bounded change-making, decided before the sale.

**For card payments they put a hold on your card, hand over the goods, and only then complete the charge.** If the item turns out to be missing, they release the hold. That is authorise, dispense, capture.

**And they write each sale in a ledger as it happens,** so if the lights go out halfway through, they can look at the ledger afterwards and know which customers were charged and which were served. That is the transaction journal.

## 95.4 Simple Explanation

**A vending machine controller is a state machine that turns hardware events into one of three outcomes per transaction: product dispensed and paid for, or money returned, or a recorded fault with the customer made whole.**

```
STATES              what the machine will accept
  Idle              coin, selection
  HasCredit         more coins, selection, cancel
  AwaitingCard      card tap, cancel, timeout
  Authorising       authorisation result, timeout
  Dispensing        drop detected, drop timeout    (ignores everything else)
  OutOfService      nothing from customers
```

**Five design decisions remove every fault in Section 95.1:**

| Fault | Decision |
|---|---|
| Paid, nothing dropped | **Trust the drop sensor, not the counter.** Payment settles only on a detected drop |
| Two items for one payment | **One event loop.** All hardware events are serialised; `Dispensing` ignores selections |
| Wrong change | **Money in integer minor units**, and **change computed with a bounded algorithm before vending** |
| Charged, nothing dispensed after a power cut | **Durable journal** of each step, and recovery on boot |
| Charged for a jam | **Authorise, dispense, then capture**, and void the authorisation on failure |

**The patterns that carry the design:**

| Pattern | Where | Chapter |
|---|---|---|
| State | `VendingState` and one class per state | This chapter; a close relative of Strategy (83) |
| Strategy | `ChangeMaker` implementations | 83 |
| Adapter | `PaymentGateway`, `CoinMechanism`, `Dispenser` over vendor hardware | 84 |
| Observer | Telemetry, low-stock, and jam notifications | 83 |
| Value object | `Money`, `Coin`, `CoinSet` | 80 |

## 95.5 Technical Deep Dive

### 95.5.1 Requirements

**Functional requirements:**

1. Customers pay with coins or a contactless card, select a slot, and receive the product.
2. The machine returns correct change using the coins it actually holds, and refuses a cash sale it cannot make change for before taking the product's price.
3. Cancel returns inserted money.
4. A sale completes only when the drop sensor confirms an item fell. A failed vend refunds the customer and marks the slot faulty.
5. Card payments authorise first and capture only after a confirmed drop. Failed vends void the authorisation.
6. After a power loss, every in-flight transaction is resolved: completed, refunded, or flagged.
7. Operators can update prices and stock (the planogram) locally or remotely.
8. The machine reports sales, low stock, jams, and low coin tubes to a fleet server.
9. "Exact change only" is displayed when the coin tubes cannot cover common overpayments.

**Non-functional requirements:**

| Property | Target | Why |
|---|---|---|
| Money correctness | Zero rounding error, ever | Section 95.1's 64 cents |
| No double vend | Zero, under any button timing | Section 95.1's 0.4 percent |
| Customer never charged without product | Zero, including across power loss | Section 95.1's 410 customers |
| Selection response | Under 200 ms | The customer presses again otherwise |
| Card authorisation wait | Timeout at 15 s, then void | Networks on unattended devices are unreliable |
| Offline tolerance | Sell with cash while offline; queue captures | Connectivity is intermittent |

**Out of scope:** the motor and coin-mechanism firmware, the payment network, and the fleet server's design.

### 95.5.2 Entities and responsibilities

| Class | One-sentence responsibility |
|---|---|
| `Money` | Immutable amount in integer minor units (cents) |
| `Coin` | Enum of accepted denominations and their value |
| `CoinSet` | Immutable multiset of coins: a payout, a refund, or tube contents |
| `CoinBank` | Tracks coins in the tubes and in escrow for the current transaction |
| `ChangeMaker` | Finds a payout for an amount from a limited supply of coins |
| `Slot`, `Inventory` | Product, price, count, and fault status per slot, with reservations |
| `Transaction` | Immutable record of one sale: id, slot, price, payment method, change or authorisation |
| `VendingState` | Interface: how the machine responds to each event in one stage of a sale |
| `VendingMachine` | Context: owns the current state and the single event loop |
| `PaymentGateway` | Authorise, capture, and void card payments, with idempotency keys |
| `Dispenser` | Turns a slot motor; the drop sensor reports success or timeout |
| `TransactionJournal` | Durable, append-only record of every step of every transaction |
| `RecoveryService` | Resolves incomplete transactions on boot |
| `MachineListener` | Receives sales, jams, low stock, and state changes for telemetry |

**Rejected names:** `VendingManager`, `PaymentHelper`, `CoinUtils`. And one rejected design: a `VendingMachine` class with a `String state` field and a `switch` in every method, which is exactly what the firmware in Section 95.1 was.

### 95.5.3 Class design

```mermaid
classDiagram
    class VendingMachine {
        -VendingState state
        -ExecutorService loop
        +onCoin(Coin)
        +onSelect(SlotCode)
        +onCancel()
        +onCardPresented(CardToken)
        +onAuthResult(AuthResult)
        +onDropDetected(SlotCode)
        +onDropTimeout(SlotCode)
    }
    class VendingState {
        <<interface>>
        +insertCoin(VendingMachine, Coin) VendingState
        +select(VendingMachine, SlotCode) VendingState
        +cancel(VendingMachine) VendingState
        +cardPresented(VendingMachine, CardToken) VendingState
        +authResult(VendingMachine, AuthResult) VendingState
        +dropDetected(VendingMachine, SlotCode) VendingState
        +dropTimeout(VendingMachine, SlotCode) VendingState
        +prompt() String
    }
    class IdleState
    class HasCreditState {
        -Money credit
    }
    class AwaitingCardState {
        -SlotCode slot
        -Money price
    }
    class AuthorisingState {
        -Transaction tx
    }
    class DispensingState {
        -Transaction tx
    }
    class OutOfServiceState
    class Money {
        <<record>>
        -long cents
    }
    class CoinBank {
        +escrow(Coin)
        +returnEscrow() CoinSet
        +commitEscrow()
        +available() CoinSet
        +payOut(CoinSet)
    }
    class ChangeMaker {
        <<interface>>
        +makeChange(Money, CoinSet) Optional~CoinSet~
    }
    class BoundedChangeMaker
    class Inventory {
        +available(SlotCode) Optional~Product~
        +reserve(SlotCode)
        +commit(SlotCode)
        +release(SlotCode)
        +markJammed(SlotCode)
    }
    class PaymentGateway {
        <<interface>>
        +authorise(String, CardToken, Money)
        +capture(String, String, Money)
        +voidAuth(String, String)
    }
    class TransactionJournal {
        +append(JournalEntry)
        +incomplete() List~JournalEntry~
    }
    class Dispenser {
        <<interface>>
        +dispense(SlotCode)
    }
    class MachineListener {
        <<interface>>
    }

    VendingMachine --> VendingState
    VendingState <|.. IdleState
    VendingState <|.. HasCreditState
    VendingState <|.. AwaitingCardState
    VendingState <|.. AuthorisingState
    VendingState <|.. DispensingState
    VendingState <|.. OutOfServiceState
    VendingMachine --> CoinBank
    VendingMachine --> ChangeMaker
    ChangeMaker <|.. BoundedChangeMaker
    VendingMachine --> Inventory
    VendingMachine --> PaymentGateway
    VendingMachine --> Dispenser
    VendingMachine --> TransactionJournal
    VendingMachine --> MachineListener
    HasCreditState ..> Money
    CoinBank ..> Money
```

ASCII version:

```
                      +-------------------------------+
  hardware events --> |        VendingMachine         |   (the context)
  (any thread)        |  single-thread event loop     |
                      |  state: VendingState ---------+---> one class per state:
                      +-------------------------------+       Idle
                        |     |      |       |      |         HasCredit(credit)
                        |     |      |       |      |         AwaitingCard(slot, price)
                 CoinBank  Inventory |   Dispenser  |         Authorising(tx)
                 tubes +   slots +   |   + drop     |         Dispensing(tx)
                 escrow    reserve   |   sensor     |         OutOfService
                    |                |              |
               ChangeMaker      PaymentGateway   TransactionJournal
               <<strategy>>     <<adapter>>      append-only, fsync
               bounded DP       authorise /      every step, before
                                capture / void   acting on it
                                                    |
                                              RecoveryService (on boot)

   MachineListener (observer): sales, jams, low stock, coin tubes -> telemetry
```

### 95.5.4 Money is an integer, always

Section 95.1's 64 cents, reproduced:

```java
double paid = 2.00, price = 1.35;
double change = paid - price;          // 0.6499999999999999
int cents = (int) (change * 100);      // 64, not 65
```

**Binary floating point cannot represent 1.35 exactly**, so subtraction produces a value a hair below 0.65, and truncation turns the hair into a whole cent. Rounding instead of truncating hides this case and fails elsewhere. The fix is structural: represent money as an integer count of the smallest unit, and never construct it from a `double`.

```java
/** Integer minor units. No double anywhere, not even in a constructor. */
public record Money(long cents) implements Comparable<Money> {

    public static final Money ZERO = new Money(0);

    public Money {
        if (cents < 0) throw new IllegalArgumentException("negative money: " + cents);
    }

    public static Money ofCents(long cents) { return new Money(cents); }

    public Money plus(Money other)  { return new Money(Math.addExact(cents, other.cents)); }
    public Money minus(Money other) { return new Money(Math.subtractExact(cents, other.cents)); }
    public boolean isLessThan(Money other) { return cents < other.cents; }
    public boolean isZero() { return cents == 0; }

    @Override public int compareTo(Money o) { return Long.compare(cents, o.cents); }

    @Override public String toString() {
        return String.format("%d.%02d", cents / 100, cents % 100);
    }
}

public enum Coin {
    NICKEL(5), DIME(10), QUARTER(25), DOLLAR(100);

    private final int cents;
    Coin(int cents) { this.cents = cents; }
    public int cents() { return cents; }
    public Money value() { return Money.ofCents(cents); }
}
```

`BigDecimal` is also correct, and is the right choice where amounts need fractional minor units (currency conversion, tax at four decimal places). For a vending machine, where every amount is a whole number of cents, `long` is simpler, faster, and impossible to misuse with the wrong `MathContext`. **A single-currency machine does not need a currency field; a fleet that crosses borders does,** and then `Money` carries a `Currency` and refuses arithmetic across currencies.

### 95.5.5 The State pattern, in full

Section 95.1's firmware had a `String state` field and a `switch` in every handler. Each new feature added a case to seven switches, and the double vend happened because two handlers each read the field and acted on it.

**The State pattern inverts that.** Each state is a class that implements every event. The machine holds the current state and delegates each event to it, and the state returns the next state. Adding a state adds a class; changing how one state behaves edits one class.

```java
public interface VendingState {

    // Defaults describe "not accepted in this state". Each state overrides
    // only the events it actually handles, which makes each class short.

    default VendingState insertCoin(VendingMachine m, Coin coin) {
        m.coinBank().reject(coin);                 // back to the return cup
        return this;
    }
    default VendingState select(VendingMachine m, SlotCode slot) { return this; }
    default VendingState cancel(VendingMachine m) { return this; }
    default VendingState cardPresented(VendingMachine m, CardToken card) { return this; }
    default VendingState authResult(VendingMachine m, AuthResult result) { return this; }
    default VendingState dropDetected(VendingMachine m, SlotCode slot) { return this; }
    default VendingState dropTimeout(VendingMachine m, SlotCode slot) { return this; }
    default VendingState timeout(VendingMachine m) { return this; }

    /** How long this state may wait for the customer or the network. */
    default Optional<Duration> timeoutAfter() { return Optional.empty(); }

    String prompt();
}
```

**States carry the data of the stage they represent.** `HasCreditState` holds the credit; `DispensingState` holds the transaction. When the machine leaves a state, that data goes with it, so there is no stale `credit` field left over from the previous customer, which is a classic source of free vends.

```java
public final class IdleState implements VendingState {

    public static final IdleState INSTANCE = new IdleState();

    @Override
    public VendingState insertCoin(VendingMachine m, Coin coin) {
        m.coinBank().escrow(coin);
        return new HasCreditState(coin.value());
    }

    @Override
    public VendingState select(VendingMachine m, SlotCode slot) {
        // Selecting first means the customer intends to pay by card.
        return m.inventory().available(slot)
            .<VendingState>map(p -> new AwaitingCardState(slot, p.price()))
            .orElseGet(() -> { m.display().flash("SOLD OUT"); return this; });
    }

    @Override public String prompt() { return "Insert coins or make a selection"; }
}
```

The cash sale. Note the order: **check stock, check price, check change, journal, reserve, and only then dispense.**

```java
public record HasCreditState(Money credit) implements VendingState {

    @Override
    public VendingState insertCoin(VendingMachine m, Coin coin) {
        m.coinBank().escrow(coin);
        return new HasCreditState(credit.plus(coin.value()));
    }

    @Override
    public VendingState select(VendingMachine m, SlotCode slot) {
        Optional<Product> product = m.inventory().available(slot);
        if (product.isEmpty()) {
            m.display().flash("SOLD OUT, choose again");
            return this;
        }
        Money price = product.get().price();
        if (credit.isLessThan(price)) {
            m.display().flash("Price " + price + ", inserted " + credit);
            return this;
        }

        // Decide change BEFORE vending. Escrowed coins count as available,
        // because they become ours the moment the sale completes.
        Money change = credit.minus(price);
        Optional<CoinSet> payout = m.changeMaker()
            .makeChange(change, m.coinBank().availableIncludingEscrow());
        if (payout.isEmpty()) {
            m.display().flash("Cannot make change. Use exact money or cancel");
            return this;
        }

        Transaction tx = Transaction.cash(m.ids().next(), slot, price, credit, payout.get());
        m.journal().append(JournalEntry.of(tx, TxStep.DISPENSE_STARTED));   // durable first
        m.inventory().reserve(slot);
        m.dispenser().dispense(slot);                                       // then act
        return new DispensingState(tx);
    }

    @Override
    public VendingState cancel(VendingMachine m) {
        // Return the very coins inserted, not "equivalent value": always possible.
        m.coinBank().returnEscrow();
        return IdleState.INSTANCE;
    }

    @Override public String prompt() { return "Credit " + credit + ". Make a selection"; }
}
```

**Escrow makes cancel trivially correct.** The coins of the current transaction are tracked separately until the sale completes, so a refund returns exactly those coins and can never fail for lack of change. Real coin mechanisms route coins into tubes immediately, so "escrow" here is the controller's accounting of which coins in the tubes belong to the open transaction.

The card path, in two states. The authorisation is asynchronous because it crosses a network:

```java
public record AwaitingCardState(SlotCode slot, Money price) implements VendingState {

    @Override
    public VendingState cardPresented(VendingMachine m, CardToken card) {
        Transaction tx = Transaction.card(m.ids().next(), slot, price);
        m.journal().append(JournalEntry.of(tx, TxStep.AUTH_REQUESTED));
        // The transaction id is the idempotency key for every payment call.
        m.payments().authorise(tx.id(), card, price,
            result -> m.onAuthResult(result));          // callback re-enters via the loop
        return new AuthorisingState(tx);
    }

    @Override public VendingState cancel(VendingMachine m)  { return IdleState.INSTANCE; }
    @Override public VendingState timeout(VendingMachine m) { return IdleState.INSTANCE; }
    @Override public Optional<Duration> timeoutAfter() { return Optional.of(Duration.ofSeconds(30)); }
    @Override public String prompt() { return slot + ": " + price + ". Tap card"; }
}

public record AuthorisingState(Transaction tx) implements VendingState {

    @Override
    public VendingState authResult(VendingMachine m, AuthResult result) {
        if (!result.transactionId().equals(tx.id())) return this;   // stale callback
        if (!result.approved()) {
            m.journal().append(JournalEntry.of(tx, TxStep.DECLINED));
            m.display().flash("Card declined");
            return IdleState.INSTANCE;
        }
        Transaction authorised = tx.withAuthorisation(result.authorisationId());
        m.journal().append(JournalEntry.of(authorised, TxStep.DISPENSE_STARTED));
        m.inventory().reserve(tx.slot());
        m.dispenser().dispense(tx.slot());
        return new DispensingState(authorised);
    }

    @Override
    public VendingState timeout(VendingMachine m) {
        // The approval might still arrive later. Void by transaction id so a
        // late approval is cancelled at the processor rather than captured.
        m.journal().append(JournalEntry.of(tx, TxStep.VOID_REQUESTED));
        m.payments().voidAuth(tx.id(), null);
        m.display().flash("Payment timed out. You have not been charged");
        return IdleState.INSTANCE;
    }

    @Override public Optional<Duration> timeoutAfter() { return Optional.of(Duration.ofSeconds(15)); }
    @Override public String prompt() { return "Authorising..."; }
}
```

And the state where Section 95.1's double vend and jam charges are decided:

```java
public record DispensingState(Transaction tx) implements VendingState {

    // select(), cancel(), cardPresented() use the defaults: ignored.
    // A second press of B4 while dispensing does nothing. That single fact,
    // plus the event loop, is the whole fix for the double vend.

    @Override
    public VendingState dropDetected(VendingMachine m, SlotCode slot) {
        m.journal().append(JournalEntry.of(tx, TxStep.DISPENSED));
        m.inventory().commit(slot);
        switch (tx.method()) {
            case CASH -> {
                m.coinBank().commitEscrow();
                m.coinBank().payOut(tx.change());
                m.journal().append(JournalEntry.of(tx, TxStep.SETTLED));
            }
            // Journalled as CAPTURE_PENDING; CAPTURED is its terminal step (95.5.8).
            case CARD -> m.captureQueue().enqueue(tx);
        }
        m.listeners().forEach(l -> l.onSale(tx));
        return IdleState.INSTANCE;
    }

    @Override
    public VendingState dropTimeout(VendingMachine m, SlotCode slot) {
        // Nothing fell. Trust the sensor over the count (Section 95.1).
        m.journal().append(JournalEntry.of(tx, TxStep.DISPENSE_FAILED));
        m.inventory().release(slot);
        m.inventory().markJammed(slot);                  // stop selling this slot
        m.listeners().forEach(l -> l.onJam(slot));
        return switch (tx.method()) {
            case CASH -> {
                m.display().flash("Item unavailable. Choose another or cancel");
                yield new HasCreditState(tx.credit());   // money stays in escrow
            }
            case CARD -> {
                m.payments().voidAuth(tx.id(), tx.authorisationId());
                m.journal().append(JournalEntry.of(tx, TxStep.SETTLED));
                m.display().flash("Item unavailable. You have not been charged");
                yield IdleState.INSTANCE;
            }
        };
    }

    @Override public String prompt() { return "Dispensing..."; }
}
```

**The transition table, which the classes implement:**

| State | Coin | Select | Cancel | Card | Auth result | Drop detected | Drop timeout | Timeout |
|---|---|---|---|---|---|---|---|---|
| Idle | escrow, to HasCredit | to AwaitingCard | | | | | | |
| HasCredit | escrow, add credit | vend if stock, price, change OK | return escrow, to Idle | | | | | |
| AwaitingCard | reject | | to Idle | authorise, to Authorising | | | | to Idle |
| Authorising | reject | | | | approved: vend; declined: to Idle | | | void, to Idle |
| Dispensing | reject | **ignored** | **ignored** | | | settle, to Idle | refund or void | |
| OutOfService | reject | | | | | | | |

**State pattern or enum with a switch?** The elevator in Chapter 94 used a transition table, because there the states mainly gated permission and behaviour lived in a few handlers. Here, every state responds differently to most events and carries different data, so a class per state keeps each response next to its data. **The test is how much behaviour differs per state.** When it is a little, a table is shorter; when it is a lot, classes are clearer.

### 95.5.6 One event loop: the double vend, removed

The double vend, as it happened:

```java
// THE BUG. Keypad handler runs on the GPIO interrupt thread; the debounced
// "selection confirmed" path runs on a worker. Both check, both act.
public void onSelect(SlotCode slot) {
    if (state.equals("HAS_MONEY") && credit >= priceOf(slot)) {   // both threads see true
        dispenser.dispense(slot);                                 // both dispense
        state = "DISPENSING";
    }
}
```

**The context serialises every event onto one thread.** Hardware callbacks can arrive on any thread; they only enqueue work.

```java
public final class VendingMachine {

    private final ExecutorService loop = Executors.newSingleThreadExecutor(
        r -> new Thread(r, "vending-event-loop"));
    private final ScheduledExecutorService timers =
        Executors.newSingleThreadScheduledExecutor();

    // Read and written ONLY on the loop thread.
    private VendingState state = IdleState.INSTANCE;
    private ScheduledFuture<?> pendingTimeout;

    // ---- Hardware and network callbacks: any thread, just enqueue. ----
    public void onCoin(Coin c)                 { submit(s -> s.insertCoin(this, c)); }
    public void onSelect(SlotCode slot)        { submit(s -> s.select(this, slot)); }
    public void onCancel()                     { submit(s -> s.cancel(this)); }
    public void onCardPresented(CardToken t)   { submit(s -> s.cardPresented(this, t)); }
    public void onAuthResult(AuthResult r)     { submit(s -> s.authResult(this, r)); }
    public void onDropDetected(SlotCode slot)  { submit(s -> s.dropDetected(this, slot)); }
    public void onDropTimeout(SlotCode slot)   { submit(s -> s.dropTimeout(this, slot)); }

    private void submit(Function<VendingState, VendingState> event) {
        loop.execute(() -> {
            VendingState next = event.apply(state);    // state read on the loop thread
            if (next != state) {
                listeners.forEach(l -> l.onStateChanged(state, next));
                state = next;
                armTimeout(next);
            }
            display.show(state.prompt());
        });
    }

    /**
     * Timeouts are events too, delivered through the same loop. Each timer is
     * armed for one state INSTANCE, and does nothing if the machine has moved on.
     */
    private void armTimeout(VendingState armedFor) {
        if (pendingTimeout != null) pendingTimeout.cancel(false);
        pendingTimeout = armedFor.timeoutAfter()
            .map(after -> timers.schedule(
                () -> submit(s -> s == armedFor ? s.timeout(this) : s),
                after.toMillis(), TimeUnit.MILLISECONDS))
            .orElse(null);
    }
}
```

**Trace the double press now.** Two `onSelect(B4)` calls enqueue two tasks. The loop runs the first: `HasCreditState.select` journals, dispenses, and returns `DispensingState`. The loop runs the second: `DispensingState.select` is the default, which does nothing. **One item, by construction, not by timing.**

**Timeouts are declared by states and armed by the context.** A state says how long it is willing to wait (`timeoutAfter`), and the context arms a timer for that exact state instance when it is installed. Cancelling the old future is best effort, because a timer may already be running; the identity check `s == armedFor` is what actually makes a late timer harmless, since every new state is a new object. It is the same idea as the generation number on the elevator's dwell timer in Chapter 94. **Any timer that can outlive the state that scheduled it must be able to recognise that it is stale.**

### 95.5.7 Making change from a limited supply

**Greedy change-making takes the largest coin that fits, repeatedly.** For US and euro coins with an unlimited supply it is optimal, because those coin systems are designed to be *canonical*. It fails in two situations, and a vending machine meets the second one daily.

```
Non-canonical denominations: coins {1, 3, 4}, change of 6
  greedy:  4 + 1 + 1   (3 coins)
  optimal: 3 + 3       (2 coins)

Limited supply, canonical coins: change of 30, tubes hold
  quarters: 8, dimes: 6, nickels: 0
  greedy:  25, then needs 5, no nickels   -> FAILS
  correct: 10 + 10 + 10                   -> possible
```

**Section 95.1's machine failed the second case,** refusing or short-changing a sale it could have completed. The fix is a bounded change-making algorithm: dynamic programming over the amount, where each denomination can be used at most as many times as there are coins in its tube.

```java
public interface ChangeMaker {
    /** A payout of exactly this amount from the given supply, using the fewest coins. */
    Optional<CoinSet> makeChange(Money amount, CoinSet supply);
}

public final class BoundedChangeMaker implements ChangeMaker {

    private static final int INF = Integer.MAX_VALUE / 2;

    @Override
    public Optional<CoinSet> makeChange(Money amount, CoinSet supply) {
        int target = Math.toIntExact(amount.cents());
        if (target == 0) return Optional.of(CoinSet.EMPTY);

        List<Coin> coins = List.copyOf(supply.denominations());
        int n = coins.size();

        // best[a] = fewest coins to make 'a' using the denominations seen so far.
        int[] best = new int[target + 1];
        Arrays.fill(best, INF);
        best[0] = 0;
        // take[i][a] = how many of coin i were used to reach 'a' at stage i.
        int[][] take = new int[n][target + 1];

        for (int i = 0; i < n; i++) {
            int value = coins.get(i).cents();
            int limit = supply.count(coins.get(i));
            int[] next = best.clone();
            for (int a = value; a <= target; a++) {
                for (int k = 1; k <= limit && k * value <= a; k++) {
                    int candidate = best[a - k * value] + k;
                    if (candidate < next[a]) {
                        next[a] = candidate;
                        take[i][a] = k;
                    }
                }
            }
            best = next;
        }

        if (best[target] >= INF) return Optional.empty();

        // Walk back through the stages to recover which coins were used.
        CoinSet.Builder payout = CoinSet.builder();
        int remaining = target;
        for (int i = n - 1; i >= 0; i--) {
            int k = take[i][remaining];
            if (k > 0) {
                payout.add(coins.get(i), k);
                remaining -= k * coins.get(i).cents();
            }
        }
        return Optional.of(payout.build());
    }
}
```

**Is the cost acceptable?** Change amounts are at most a few dollars, so `target` is a few hundred; there are four to six denominations; tube counts are tens of coins. That is well under a million basic operations, a few milliseconds at most on a small embedded processor, against a 200 ms responsiveness budget. **The textbook warning that change-making is NP-hard is about amounts with many digits, not about 65 cents.**

**And the fewest-coins objective is a choice.** An operator might prefer to pay out from the fullest tube to avoid overflowing it into the cash box, or to conserve nickels because they run out first. That is why `ChangeMaker` is a strategy interface: a `TubeBalancingChangeMaker` can weight coins by how full each tube is without touching any state class.

**"Exact change only" is computed, not configured.** After each sale the machine checks whether it could make change for each product price from the likely overpayments (the next whole dollar, and a $5 bill if a bill validator is fitted). If any check fails, it lights the indicator.

```java
public boolean exactChangeOnly(Collection<Money> prices, CoinSet tubes) {
    return prices.stream().anyMatch(price -> {
        Money overpay = Money.ofCents(((price.cents() / 100) + 1) * 100);   // next dollar
        return changeMaker.makeChange(overpay.minus(price), tubes).isEmpty();
    });
}
```

### 95.5.8 Card payments: authorise, dispense, capture

**The two-phase card model maps exactly onto the physical sale.** An authorisation places a hold on the customer's funds; a capture takes them; a void releases the hold. Capturing before the product is confirmed in the tray is how Section 95.1 charged people for jams.

```
TAP CARD  -> authorise(txId, card, price)   hold placed
DISPENSE  -> motor turns
DROP?     -> yes: capture(txId, authId)      customer pays
             no:  void(txId, authId)         hold released, never charged
POWER CUT -> recovery decides from the journal (95.5.9)
```

```java
/** Adapter over whichever card reader and processor the machine uses. */
public interface PaymentGateway {
    void authorise(String txId, CardToken card, Money amount, Consumer<AuthResult> callback);
    void capture(String txId, String authorisationId, Money amount);
    void voidAuth(String txId, String authorisationId);
}
```

**Every call carries the transaction id as an idempotency key** (Chapter 20). A capture retried after a network timeout must not charge twice; a void sent twice must not fail the second time. The processor deduplicates on the key.

**Captures are store-and-forward,** because unattended machines lose connectivity routinely and a sale must not wait on the network after the product has dropped. The capture is written to a durable queue and sent by a background sender with retry and backoff (Chapter 61):

```java
public final class CaptureQueue {

    private final TransactionJournal journal;
    private final PaymentGateway payments;

    public void enqueue(Transaction tx) {
        journal.append(JournalEntry.of(tx, TxStep.CAPTURE_PENDING));
    }

    @Scheduled(fixedDelay = 30_000)
    public void drain() {
        for (JournalEntry pending : journal.withLatestStep(TxStep.CAPTURE_PENDING)) {
            Transaction tx = pending.transaction();
            try {
                payments.capture(tx.id(), tx.authorisationId(), tx.price());
                journal.append(JournalEntry.of(tx, TxStep.CAPTURED));
            } catch (PaymentUnavailableException e) {
                return;    // offline: try the whole queue again next cycle
            }
        }
    }
}
```

This is the outbox pattern from Chapter 52 on a single device: the decision to capture and the record that it is owed are written in one durable place, and delivery happens separately. **Authorisations expire** (typically within days, depending on the card network and merchant category), so a machine that stays offline too long can lose the right to capture; the operator monitors capture-queue age per machine for exactly that reason.

### 95.5.9 Surviving power loss: the journal and recovery

Section 95.1's 410 charged customers are the result of one missing component. **Every step that has an external effect is journalled durably before the effect is performed**, and on boot the controller reads the journal and resolves every transaction that did not reach a terminal step.

```java
public enum TxStep {
    AUTH_REQUESTED, DECLINED, VOID_REQUESTED,
    DISPENSE_STARTED, DISPENSED, DISPENSE_FAILED,
    CAPTURE_PENDING, CAPTURED, SETTLED
}

public final class TransactionJournal {

    private final FileChannel channel;
    private final JournalCodec codec;

    /** Append and force to storage. Returns only once the entry survives power loss. */
    public synchronized void append(JournalEntry entry) {
        try {
            ByteBuffer record = codec.encodeWithChecksum(entry);
            while (record.hasRemaining()) channel.write(record);
            channel.force(false);      // fsync the data, as Chapter 12 describes
        } catch (IOException e) {
            throw new JournalUnavailableException(e);   // machine goes out of service
        }
    }
}
```

**Cash is journalled too.** Each coin escrowed before a selection is recorded the same way, so a power cut while a customer is still feeding coins restores their credit rather than swallowing it.

**Records carry a checksum,** because power can fail during a write, leaving a torn final record. Recovery reads records until the first one that fails its checksum and discards the remainder, which is the same rule a database write-ahead log uses.

**Recovery is a decision table over the last durable step of each transaction:**

| Last step | What is known | Action on boot |
|---|---|---|
| `AUTH_REQUESTED` | An authorisation may exist | Void by transaction id |
| `DECLINED`, `SETTLED`, `CAPTURED` | Terminal | Nothing |
| `VOID_REQUESTED` | Void may not have reached the processor | Send void again (idempotent) |
| `DISPENSE_STARTED` | **Unknown whether an item fell** | Favour the customer: void or refund; flag slot for audit |
| `DISPENSED` | Item fell, payment not settled | Settle: queue capture, or pay out change |
| `DISPENSE_FAILED` | Nothing fell | Void, or restore cash credit |
| `CAPTURE_PENDING` | Owed, not yet captured | Leave in the capture queue |

```java
public final class RecoveryService {

    public void recoverOnBoot() {
        for (JournalEntry last : journal.latestStepOfIncompleteTransactions()) {
            Transaction tx = last.transaction();
            switch (last.step()) {
                case AUTH_REQUESTED, VOID_REQUESTED, DISPENSE_FAILED -> releaseFunds(tx);
                case DISPENSE_STARTED -> {
                    // The motor may or may not have completed a turn. We cannot
                    // know, so take the cheaper error: refund, and count the slot.
                    releaseFunds(tx);
                    inventory.flagForCount(tx.slot());
                    listeners.forEach(l -> l.onUnknownVendOutcome(tx));
                }
                case DISPENSED -> settle(tx);
                default -> { /* terminal or already queued */ }
            }
        }
    }

    private void releaseFunds(Transaction tx) {
        if (tx.method() == PaymentMethod.CARD) {
            payments.voidAuth(tx.id(), tx.authorisationId());   // idempotent
        } else {
            // The customer may have walked away. Restore the credit on the
            // display for a short window; afterwards record it as unclaimed
            // credit in the audit so the operator can reconcile it.
            pendingCashCredit.restore(tx.credit());
        }
        journal.append(JournalEntry.of(tx, TxStep.SETTLED));
    }
}
```

**The `DISPENSE_STARTED` row is the important judgement.** The machine genuinely does not know whether the product fell. Refunding risks giving away one snack; capturing risks charging a customer for nothing, which produces a complaint, a possible chargeback fee, and lost trust. **Choose the cheaper error deliberately and write the reason down.** That is the same reasoning as failing open in Chapter 62.

### 95.5.10 Inventory, sensors, and telemetry

**The drop sensor is the source of truth for a sale; the counter is the source of truth for nothing.** A slot's count is used to show "sold out" early and to plan restocking, but a vend's success is decided by the sensor. When the two disagree, the sensor wins and the disagreement is reported.

```java
public final class Inventory {

    private final Map<SlotCode, Slot> slots = new HashMap<>();   // loop thread only
    private final List<MachineListener> listeners;

    public Optional<Product> available(SlotCode code) {
        Slot s = slots.get(code);
        if (s == null || s.jammed() || s.count() - s.reserved() <= 0) return Optional.empty();
        return Optional.of(s.product());
    }

    public void reserve(SlotCode code) { slots.computeIfPresent(code, (k, s) -> s.reserveOne()); }
    public void release(SlotCode code) { slots.computeIfPresent(code, (k, s) -> s.releaseOne()); }

    public void commit(SlotCode code) {
        Slot s = slots.computeIfPresent(code, (k, slot) -> slot.commitOne());
        if (s != null && s.count() <= s.lowStockThreshold()) {
            listeners.forEach(l -> l.onLowStock(code, s.count()));
        }
    }

    public void markJammed(SlotCode code) {
        slots.computeIfPresent(code, (k, s) -> s.withJammed(true));
    }
}
```

`Slot` is an immutable record and each operation returns a new one, so there is never a half-updated slot. **Listeners are the Observer pattern** (Chapter 83): the telemetry publisher, the "exact change" indicator, and the local display subscribe without the inventory knowing they exist. Telemetry batches events and sends them when connected; a machine that is offline for a day still reports its full history when it reconnects.

## 95.6 Architecture Diagram

```mermaid
graph TB
    subgraph Hardware
        CM[Coin mechanism<br/>tubes]
        KP[Keypad]
        CR[Card reader]
        DS[Dispenser motors<br/>+ drop sensor]
    end
    CM -->|onCoin| VM
    KP -->|onSelect, onCancel| VM
    CR -->|onCardPresented| VM
    DS -->|onDropDetected / onDropTimeout| VM
    VM[VendingMachine<br/>SINGLE event loop<br/>delegates to current state] --> ST[VendingState<br/>Idle, HasCredit, AwaitingCard,<br/>Authorising, Dispensing, OutOfService]
    ST --> CB[CoinBank<br/>tubes + escrow]
    ST --> CH[ChangeMaker<br/>bounded DP, before vending]
    ST --> INV[Inventory<br/>reserve, commit, jammed]
    ST --> J[(TransactionJournal<br/>append + fsync<br/>BEFORE each effect)]
    ST --> PG[PaymentGateway adapter<br/>authorise, capture, void<br/>idempotency key = txId]
    J --> CQ[CaptureQueue<br/>store and forward]
    CQ --> PG
    J --> RS[RecoveryService<br/>on boot]
    VM --> OBS[Listeners: telemetry,<br/>low stock, jams, exact change]
```

```
   coin mech   keypad   card reader   drop sensor      (events on any thread)
       \         |          |            /
        +--------+----------+-----------+
                         |
              VendingMachine: ONE event loop
                         |
              current VendingState (one class per state)
                         |
   +-----------+---------+----------+--------------+
   |           |         |          |              |
 CoinBank  ChangeMaker  Inventory  Journal        PaymentGateway
 tubes +   bounded DP   reserve /  append+fsync   authorise
 escrow    decided      commit /   BEFORE every   capture (after DROP only)
           BEFORE vend  jammed     external       void (on jam, timeout,
                                   effect          recovery)
                                     |
                         +-----------+-----------+
                         |                       |
                   CaptureQueue             RecoveryService
                   store and forward        on boot: resolve every
                   retries with txId        incomplete transaction

   Observers: telemetry, low stock, jams, "exact change only"
```

## 95.7 Request Flow

A card sale where the first spiral jams and the customer is not charged, followed by the customer choosing another item with cash.

```mermaid
sequenceDiagram
    participant C as Customer
    participant VM as VendingMachine loop
    participant J as Journal
    participant PG as PaymentGateway
    participant D as Dispenser

    C->>VM: select B4
    VM->>VM: Idle -> AwaitingCard(B4, 1.35)
    C->>VM: tap card
    VM->>J: AUTH_REQUESTED tx-77 (fsync)
    VM->>PG: authorise(tx-77, card, 1.35)
    VM->>VM: AwaitingCard -> Authorising
    PG-->>VM: approved, auth A-9
    VM->>J: DISPENSE_STARTED tx-77 (fsync)
    VM->>D: dispense(B4)
    VM->>VM: Authorising -> Dispensing
    C->>VM: presses B4 again
    VM->>VM: Dispensing ignores select
    D-->>VM: drop timeout (nothing fell)
    VM->>J: DISPENSE_FAILED tx-77
    VM->>PG: void(tx-77, A-9)
    VM->>VM: mark B4 jammed, Dispensing -> Idle
    Note over C,VM: "Item unavailable. You have not been charged"
    C->>VM: inserts 2.00 in coins
    VM->>VM: Idle -> HasCredit(2.00)
    C->>VM: select C2 (1.35)
    VM->>VM: makeChange(0.65) from tubes + escrow: possible
    VM->>J: DISPENSE_STARTED tx-78
    VM->>D: dispense(C2)
    D-->>VM: drop detected
    VM->>J: DISPENSED, SETTLED tx-78
    VM-->>C: 0.65 change, Dispensing -> Idle
```

1. **Selection before card means a card sale,** and the machine shows the price before any money moves.
2. **The journal entry precedes every external effect,** so a power cut at any arrow leaves a record of what may have happened.
3. **The transaction id is the idempotency key** for authorise, capture, and void.
4. **A second press during dispensing is ignored** by the state, and the single loop guarantees it is processed after the transition.
5. **The drop sensor decides the outcome.** No drop means void, and the slot is taken out of sale.
6. **Change is decided before vending,** from coins that actually exist, including the customer's own escrowed coins.

## 95.8 Internal Components

| Component | Responsibility | Failure mode if done naively | Guard |
|---|---|---|---|
| `Money` | Exact amounts | `double` drift, lost cents | `long` minor units, no `double` constructor |
| `VendingState` classes | Per-stage behaviour | `switch` on a string in every handler | One class per state, defaults for "not accepted" |
| Event loop | Serialise events | Two threads both vend | Single-thread executor |
| `CoinBank` escrow | Track this transaction's coins | Cancel cannot refund for lack of change | Return the escrowed coins themselves |
| `ChangeMaker` | Payout from limited supply | Greedy fails when a tube is empty | Bounded DP, decided before vending |
| Exact change indicator | Warn before sale | Customer finds out after inserting money | Computed from tubes after every sale |
| `Inventory` | Stock and faults | Counter trusted over reality | Drop sensor decides; jammed slots withdrawn |
| `PaymentGateway` | Card two-phase | Capture before drop | Capture only after drop; void on failure |
| Idempotency key | Safe retries | Double capture on retry | Transaction id on every call |
| `CaptureQueue` | Offline captures | Sale blocked on network | Store and forward, monitored age |
| `TransactionJournal` | Durability | State lost on power cut | Append, checksum, fsync before effect |
| `RecoveryService` | Resolve in-flight sales | Charged customers, no product | Decision table, favour the customer when unknown |
| Timers | Card and session timeouts | Stale timer acts on a new sale | Armed per state instance; a stale timer is a no-op |

## 95.9 Production Example

**The MDB/ICP standard is the real-world version of this chapter's hardware seams.** Published by NAMA (the National Automatic Merchandising Association) with the European Vending Association, MDB (Multi-Drop Bus) defines how a vending machine controller talks to coin changers, bill validators, and cashless readers. The coin changer reports tube status, the controller's equivalent of `CoinBank.available()`, and the cashless device protocol has an explicit sequence of vend request, vend approved or denied, and vend success or failure: the authorise, dispense, then capture or void flow of Section 95.5.8, standardised. **The industry arrived at the same two-phase design because charging on "vend started" produces exactly Section 95.1's complaints.**

**EVA DTS, with its DEX/UCS data format, is the standard audit trail** for collecting sales, cash, and fault data from machines. It is the production form of the journal and telemetry in Sections 95.5.9 and 95.5.10: an operator reconciles what each machine says it sold against cash collected and stock consumed.

**Drop sensors that verify a product actually fell** are common on modern snack machines; when nothing is detected the controller retries the motor or returns credit so the customer can choose again. This is Section 95.5.5's `dropTimeout`, and its existence in commercial machines is the evidence that counters cannot be trusted.

**Authorise then capture is a standard card-payment capability.** Stripe's PaymentIntents API, for example, documents a manual capture mode in which a payment is authorised first and captured later, and it supports idempotency keys on requests. Unattended retail uses this model for the reason Section 95.5.8 gives: the amount is only owed once the goods are delivered.

**And the State pattern's best-known teaching example is a vending machine.** *Head First Design Patterns* introduces State with a gumball machine whose `if` chains become unmanageable as features are added, and refactors it into one class per state. It is the same move as Section 95.5.5, and it is popular precisely because vending machines make the failure of the `switch` approach obvious.

## 95.10 Advantages

- **Exact money,** because no floating-point value ever represents an amount.
- **No double vend,** by construction rather than by timing.
- **Change problems are discovered before the sale,** not after the product has dropped.
- **Customers are never charged for nothing,** across jams, timeouts, and power cuts.
- **Each state is small and testable** in isolation with fake hardware.
- **New payment methods are new states and a new adapter,** not edits across every handler.
- **Offline operation** continues for cash and queues captures for cards.
- **The journal doubles as an audit trail** for reconciliation and disputes.

## 95.11 Limitations

- **More classes than a switch.** Six state classes plus defaults is more files to navigate for a small machine.
- **Unknown outcomes remain.** After a power cut mid-dispense, the machine still cannot know whether the item fell; it can only choose a policy.
- **fsync on every step costs time and flash endurance,** acceptable at hundreds of sales a day, a real constraint at high volume.
- **Store-and-forward captures can expire** if a machine stays offline beyond the authorisation window.
- **Drop sensors fail too,** occasionally missing a small or light product, so a sensor fault can refund a successful vend.
- **The DP change-maker optimises one objective;** operators may want tube balancing instead.
- **A single event loop means one slow handler stalls everything,** so handlers must never block on the network.

## 95.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| State pattern | Per-state behaviour and data in one place | More classes | Switches in every handler, drift between them |
| Single event loop | No races, sequential reasoning | Handlers must be non-blocking | Double vends under fast presses |
| `long` cents | Exactness, speed | Fractional cents need `BigDecimal` | Lost cents on rounding |
| Bounded DP change | Finds change whenever possible | Slightly more code than greedy | Refused or short-changed sales when a tube empties |
| Change decided before vend | No product without change | Occasionally refuses a sale | Product dispensed, change unpaid |
| Authorise, then capture after drop | Never charged for a jam | Two calls per sale; expiry risk | Charged for nothing |
| Journal with fsync | Correct across power loss | Write latency, flash wear | Section 95.1's 410 charged customers |
| Favour the customer when unknown | Trust, no chargebacks | Occasional lost product | Complaints and chargeback fees |
| Store-and-forward capture | Sales continue offline | Delayed revenue, expiry monitoring | Sales blocked when the network drops |

**The trade at the centre: when the machine cannot know what happened, it must still decide who bears the loss.** Designing that decision explicitly, and choosing the cheaper error, is what separates a machine that generates complaints from one that does not.

## 95.13 Common Mistakes

- **`double` or `float` for money.**
- **A `String` or enum state field with a `switch` in every method,** which drifts as features are added.
- **Handling hardware callbacks on their own threads** without serialising them.
- **Greedy change-making with a finite coin supply.**
- **Deciding change after vending,** so the customer has the product and the machine owes them money it cannot pay.
- **Trusting the stock counter over the drop sensor.**
- **Capturing card payments on "vend started"** rather than on a detected drop.
- **No durable journal,** so a power cut erases knowledge of in-flight payments.
- **Journalling after the effect** instead of before it.
- **No idempotency key** on capture and void, so retries double-charge or fail.
- **Timers that cannot recognise they are stale,** acting on the next customer's transaction.
- **Blocking the event loop on network calls,** freezing the keypad during authorisation.
- **Leaving a jammed slot on sale,** so the next customer hits the same jam.

## 95.14 Interview Questions

**Q: What states does a vending machine have, and why use the State pattern?**
Idle, HasCredit, AwaitingCard, Authorising, Dispensing, OutOfService. Each responds differently to most events and holds different data, so a class per state keeps behaviour and data together and makes adding a state a new class rather than edits to every handler.

**Q: How do you prevent a double vend?**
Serialise every hardware event through one event loop so state is read and changed by one thread, and make the Dispensing state ignore selections.

**Q: How do you represent money?**
As an integer count of minor units in an immutable value type. Never floating point.

**Q: How do you make change?**
With a bounded dynamic programme over the amount, limiting each coin to its tube count. Decide it before vending, and refuse the sale if it is impossible.

**Q: When does greedy change-making fail?**
For non-canonical coin systems, and for any coin system when the supply of some coin is limited, such as no nickels for 30 cents of change.

**Q: How do card payments work in your design?**
Authorise on tap, dispense, capture only on a detected drop, void on jam or timeout. The transaction id is the idempotency key on every call, and captures are queued durably and sent when connected.

**Q: The power fails mid-sale. What happens on reboot?**
A recovery service reads the journal and resolves each incomplete transaction from its last durable step. Where the outcome is unknown, it chooses the customer-favouring action and flags the slot.

**Q: Why journal before acting rather than after?**
Because a crash between the effect and the journal write leaves an effect with no record, which recovery cannot resolve. Journal first means recovery always knows what might have happened.

**Q: How would you add a new payment method, say a mobile wallet?**
A new adapter implementing the gateway, and if its flow differs, one or two new states. No existing state changes beyond the entry transition.

**Q: How do you know a slot is empty if the counter says otherwise?**
You do not trust the counter for the sale; the drop sensor decides. A timeout withdraws the slot and reports a count mismatch.

## 95.15 Production Best Practices

- **Represent money as integer minor units** in an immutable type with no floating-point constructor.
- **Serialise all hardware events through one loop,** and never block it on I/O.
- **One class per state,** with defaults for events a state does not accept.
- **Carry per-transaction data inside the state,** so leaving the state discards it.
- **Decide change before vending,** with a bounded algorithm over real tube counts.
- **Compute "exact change only"** from the tubes after every sale.
- **Trust sensors over counters,** and withdraw a slot on its first failed vend.
- **Authorise, dispense, capture after drop, void on failure.** Never capture on vend start.
- **Use the transaction id as an idempotency key** on every payment call.
- **Journal durably before every external effect,** with checksums for torn writes.
- **Write recovery as a decision table** and test every row with simulated power cuts.
- **Choose the cheaper error deliberately** for unknown outcomes, and document it.
- **Queue captures durably** and alert on queue age before authorisations expire.
- **Send telemetry for jams, low stock, and count mismatches,** so the route driver arrives with the right products.

## 95.16 Summary

A vending machine is a state machine wrapped around three harder problems: exact money, concurrent hardware events, and correctness across failure. Section 95.1's firmware failed at all three and cost its operator twelve times its normal complaint volume in a month, with no hardware fault involved.

**Money is an integer.** Floating point cannot represent most prices exactly, and a value a hair below 65 cents becomes 64 on truncation. An immutable `Money` type in cents, with no way to construct it from a `double`, removes that class of bug permanently.

**Behaviour is organised by state.** Each stage of a sale, from idle through credit, card authorisation, and dispensing, is a class that implements every event and carries the data of that stage. Adding a payment method adds a state and an adapter rather than an edit to every handler. All hardware events are serialised through a single event loop, so the double vend in Section 95.1 is impossible by construction: the second press is processed after the machine has entered the dispensing state, which ignores it.

**Change is computed from coins that exist, before the product drops.** Greedy change-making is optimal only for canonical coin systems with unlimited supply, and a machine with an empty nickel tube breaks it daily. A bounded dynamic programme finds change whenever change is possible, costs milliseconds at vending-machine amounts, and is a strategy that can be replaced by tube balancing. The escrowed coins of the current customer make cancellation always refundable.

**The physical world is the source of truth.** A sale succeeds when the drop sensor sees an item, not when the counter says one exists. Card payments follow the same rule: authorise on tap, capture only after a detected drop, void on a jam or timeout, with the transaction id as the idempotency key and captures queued durably for when the network returns. Every step with an external effect is journalled and forced to storage before the effect happens, so after a power cut a recovery service can resolve every incomplete transaction. Where the outcome genuinely cannot be known, the design chooses the cheaper error on purpose: refund the customer, flag the slot, and accept the occasional lost snack rather than the chargeback and the lost trust.

## 95.17 Quick Revision Notes

- **Money = `long` minor units** in an immutable record. **Never `double`.** `2.00 - 1.35` in `double` truncates to 64 cents.
- **States:** Idle, HasCredit, AwaitingCard, Authorising, Dispensing, OutOfService.
- **State pattern:** one class per state, defaults for "not accepted", **state carries its own data.**
- **Table vs State pattern:** little behaviour per state, use a table (Chapter 94); lots, use classes.
- **One event loop** for all hardware callbacks. **Dispensing ignores select** = no double vend.
- **Escrow** the current customer's coins: cancel always refunds exactly.
- **Greedy change fails** for non-canonical coins **and for limited supply** (30 cents, no nickels).
- **Bounded DP change-maker,** decided **before** vending. Cheap at vending amounts.
- **"Exact change only" is computed** from the tubes.
- **Drop sensor, not the counter, decides a sale.** Withdraw jammed slots.
- **Card: authorise, dispense, capture after DROP, void on failure.** Transaction id = idempotency key.
- **Captures store-and-forward** (outbox on a device). Watch authorisation expiry.
- **Journal + fsync BEFORE each effect,** checksummed records.
- **Recovery = decision table** over the last durable step. **Unknown outcome: favour the customer.**
- **Timers must recognise when they are stale.**

## 95.18 Mini Quiz

1. Why does `(int) ((2.00 - 1.35) * 100)` produce 64, and what is the structural fix?
2. The tubes hold eight quarters, six dimes, and no nickels. Change of 30 cents is needed. What does greedy do, and what should happen?
3. Why does the State pattern fit a vending machine better than the transition table used for the elevator?
4. Explain exactly why the single event loop prevents a double vend.
5. Why must card capture wait for the drop sensor?
6. Power fails after `DISPENSE_STARTED` was journalled. What should recovery do, and why?
7. Why journal before an external effect rather than after it?

**Answers**

1. Because 1.35 has no exact binary floating-point representation, so the subtraction yields 0.6499999999999999, multiplying by 100 gives 64.99999999999999, and the cast truncates toward zero to 64. Rounding would fix this particular case but not the underlying problem, which is that every arithmetic step on a `double` amount can introduce error and a sequence of steps can push a value either side of a rounding boundary. The structural fix is to represent money as an integer count of cents in an immutable value type, perform all arithmetic in integers (with overflow checks), and never provide a way to construct an amount from a `double`, so the bug cannot be written at all.

2. Greedy takes the largest coin not exceeding the remaining amount, so it takes a quarter, leaving 5 cents, then finds no nickel and fails. Depending on implementation it either refuses the sale or pays 25 cents and stops, short-changing the customer. Change is in fact possible: three dimes make 30 cents. A bounded dynamic programme over the amount, where each denomination can be used at most as many times as its tube holds, explores those combinations and finds three dimes. It must run before the product is dispensed, so that if change is truly impossible the machine says so while the customer can still cancel.

3. Because in a vending machine almost every event means something different in each state, and each state carries different data. A coin is credit in Idle and HasCredit, but rejected while authorising or dispensing; a selection is a card sale intent in Idle, a purchase in HasCredit, and ignored while dispensing. Putting that in one table or switch scatters each state's logic across every event handler and leaves per-transaction data as loose fields on the machine. With one class per state, each class reads as a complete description of one stage of a sale, holds that stage's data, and a new state is a new class. The elevator's states mostly gated whether movement was allowed, with behaviour concentrated in a few handlers, so a compact table was the clearer representation there.

4. Because every event, whatever thread the hardware delivered it on, becomes a task on one single-threaded executor, and the state field is only read and written inside those tasks. Two presses of B4 therefore become two tasks that run one after the other, never concurrently. The first runs against `HasCreditState`, journals, starts the dispense, and returns `DispensingState`, which the loop installs before taking the next task. The second runs against `DispensingState`, whose `select` does nothing. There is no window in which both presses can observe "has credit", which is exactly the window the original two-thread design left open.

5. Because the payment is owed only once the customer has the product, and the only evidence of that is the sensor. Capturing at vend start charges the customer even when the spiral jams or the slot is empty despite the counter, which is precisely how Section 95.1 charged people for nothing. Waiting for the drop allows the machine to void the authorisation when nothing falls, so the hold disappears from the customer's statement and no money moves. The cost is small: an authorisation already guarantees the funds, so delaying capture by a few seconds, or until the network returns, loses nothing as long as the authorisation has not expired.

6. Recovery cannot know whether the motor completed its turn and the product fell, because the next journal step was never written. It should choose the customer-favouring outcome: void the card authorisation or restore cash credit, mark the transaction settled, flag the slot so the next service visit counts it, and report an unknown-outcome event. The reasoning is economic and reputational: the worst case of refunding is one lost product worth a dollar or two, while the worst case of capturing is a customer charged for nothing, a complaint, possibly a chargeback with a fee, and lost trust in the fleet. Choosing the cheaper error deliberately, and recording why, is the design.

7. Because a crash can happen between any two instructions. If the effect happens first and the crash occurs before the journal write, the effect exists with no record of it, and recovery cannot resolve what it does not know about: an authorisation sits on a card, or a motor turned, with nothing in the journal. If the journal is written and forced first, then after any crash recovery knows that the effect may have happened, and can resolve it, either by checking with the external system or by applying the policy for unknown outcomes. This is the write-ahead rule that databases follow for the same reason (Chapter 12), applied to a vending machine.

## 95.19 Hands-on Exercise

**Part 1: break money.** Implement the change calculation with `double` and run every price from 5 cents to $3.00 in 5-cent steps against overpayments of $1, $2, and $5. Count how many produce the wrong change after truncation. Replace with `Money` in cents and confirm zero.

**Part 2: implement the states.** Build all six state classes and the context with a single-thread executor. Use fake coin mechanism, keypad, card reader, and dispenser classes. Write one test per row of the transition table.

**Part 3: reproduce the double vend.** Replace the event loop with direct calls on two threads and fire 10,000 double presses with random microsecond gaps. Count double vends. Restore the loop and confirm zero.

**Part 4: change-making.** Implement greedy and the bounded DP. Generate random tube contents and random change amounts and count the cases where greedy fails but DP succeeds. Then implement a tube-balancing strategy and compare how quickly each empties the nickel tube over a simulated week of sales.

**Part 5: the card path.** Build a fake gateway that randomly delays, declines, and times out. Assert that no transaction is ever captured without a drop, and that every authorisation is either captured or voided.

**Part 6: pull the plug.** Write a test harness that kills the controller at a random point in each of 10,000 simulated transactions, then runs recovery. Assert that no customer is captured without a drop, that every authorisation reaches a terminal state, and that every unknown outcome is flagged.

**Part 7: go offline.** Disconnect the gateway for a simulated 48 hours of sales. Confirm cash sales continue, card captures queue, and all captures complete when the connection returns.

## 95.20 Further Reading

- Gamma, Helm, Johnson, Vlissides, *Design Patterns*, for the State pattern and its relationship to Strategy.
- Freeman and Robson, *Head First Design Patterns*, the gumball machine chapter, for the State refactoring from `if` chains.
- NAMA and EVA, the MDB/ICP specification, for how real controllers talk to coin changers, bill validators, and cashless readers.
- EVA DTS and the DEX/UCS standard, for vending audit data.
- Jeffrey Shallit, "What This Country Needs Is an 18 Cent Piece" (*The Mathematical Intelligencer*, 2003), and Kozen and Zaks, "Optimal Bounds for the Change-Making Problem" (1994), for when greedy change-making is optimal.
- Joshua Bloch, *Effective Java*, the item on avoiding `float` and `double` when exact answers are required.
- Stripe's documentation on placing a hold on a payment method (manual capture) and on idempotent requests.
- Chapter 12 for durability and fsync, Chapter 20 for idempotency, Chapter 52 for the outbox pattern, Chapter 61 for retries with backoff, Chapter 83 for Strategy and Observer (State is their close relative, implemented in full here), Chapter 84 for Adapter, and Chapter 94 for the transition-table alternative.

---

**Next chapter: Chapter 96, Food Delivery.** The last and largest LLD case study: an order lifecycle shared by customers, restaurants, and riders, pricing that must not change after checkout, assigning each order to exactly one rider under contention, and refunds that follow the order's state rather than a support agent's guess.
