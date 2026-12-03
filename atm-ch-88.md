# Chapter 88: ATM

## 88.1 Problem Statement

A regional bank runs 1,400 ATMs. Each machine talks to the bank's authorisation host over a private network, and the terminal software was rewritten in-house the previous year.

Salary day. Between noon and 2 p.m. a congested link between the ATM network and the host pushes response times past the terminal's 30-second timeout, and about 3 percent of withdrawals time out.

**The terminal treats a timeout as a decline.** It shows "Transaction declined", returns the card, and dispenses nothing. But most of those requests had reached the host, and the host had approved and debited them; only the reply was late. **2,700 customers are debited for cash they never received.** The call centre takes 11,000 calls that afternoon, and manual reversals take nine days.

A fix is rushed out within the week: on timeout, retry the withdrawal. **Each retry is sent as a new transaction with a new trace number,** so the host cannot tell it from a fresh withdrawal. When the first request had in fact been approved, the retry is approved too, the customer receives one set of notes, and **380 customers are debited twice.**

A third defect surfaces in the dispute data. **A customer who presses Cancel while notes are being counted** sends the terminal into a state its code never anticipated: it ejects the card, the customer takes it and walks away, the notes are presented to nobody, and after 30 seconds the machine retracts them into its reject bin. No reversal is sent, because no code path existed for "cash retracted after cancel". **64 customers are debited for cash that went back into the machine.**

Every one of these is a low-level design failure. **An ATM is a state machine with an irreversible physical side effect, connected to a ledger over a network that can fail at any instant,** and the design has to keep money exact through every combination of those.

## 88.2 Why This Problem Exists

**Cash cannot be rolled back.** A database write can be undone; notes in a customer's hand cannot. So the order of operations is not a detail: the machine must never dispense without an approval, and every approval that is not followed by a dispense must be undone.

**A timeout is an unknown outcome, not a failure.** The request may have been lost on the way out, processed with the reply lost on the way back, or still be in a queue at the host. Treating it as either success or failure is wrong half the time. Chapter 61 makes the same point about retries in general; at an ATM the cost of getting it wrong is visible on a bank statement.

**Retries without identity duplicate effects.** If the host cannot recognise a retry as the same request, every retry is a new withdrawal. Chapter 20's idempotency is the cure, and the ATM industry built it in decades ago in the form of trace numbers.

**The session has many states and many events,** arriving from the customer, the card reader, the dispenser, the network, and timers, often on different threads. Code that checks a handful of booleans to decide what to do will miss combinations, and the missing combination is where Section 88.1's Cancel bug lived.

**And the hardware is varied and slow.** Card readers, PIN pads, dispensers, and printers come from several vendors, fail in device-specific ways, and take seconds to act. Business logic that talks to them directly becomes untestable and vendor-locked.

## 88.3 Real World Analogy

A bank teller behind glass, with a back office on the phone.

A customer asks for 5,000. The teller does not open the drawer first. **The teller phones the back office, quotes a reference number, and asks for approval.** The back office checks the balance, writes "approved, ref 4417" in its ledger, and debits the account.

**The line goes dead mid-call.** A careless teller says "sorry, declined" and sends the customer away. But the back office may have written the debit before the line dropped. The careful teller does two things: gives no cash, because there is no approval, and **sends a note to the back office saying "cancel ref 4417 if you recorded it"**. If the back office never saw ref 4417, the note costs nothing. If it did, the note undoes the debit. Either way the customer ends up correct.

**The teller does not ask twice under a new reference.** Calling back and saying "approve 5,000 for this customer, ref 4418" would risk two debits. If anything, the teller asks again with the same ref 4417, and the back office, recognising it, gives the same answer as before.

**The teller writes everything in a daybook before acting,** so that at the end of the day the cash in the drawer, the daybook, and the back office's ledger can be reconciled line by line.

**And the teller follows a script.** At each step only certain actions make sense: you cannot count out cash before the customer has proved who they are, and you do not abandon the counting halfway because the customer said "never mind". That script is the state machine.

## 88.4 Simple Explanation

**An ATM controller runs a session as a state machine, gets an approval from the bank's host before dispensing, and guarantees that every approval is either matched by dispensed cash or undone by a reversal.**

Three rules carry the whole design:

```
1. NEVER DISPENSE WITHOUT AN APPROVAL for this exact transaction.

2. EVERY REQUEST THAT MAY HAVE REACHED THE HOST ENDS IN EXACTLY
   ONE OF: cash dispensed, or a reversal sent (and retried until
   the host acknowledges it).

3. EVERY REQUEST CARRIES A TRACE NUMBER, and retries reuse it,
   so the host can recognise duplicates and reversals can name
   exactly what they undo.
```

**The parts, each with one job:**

| Part | Responsibility |
|---|---|
| `Atm` | The context: owns the current state and the event queue |
| `AtmState` implementations | Decide what each event means in this state, and which state comes next |
| `Devices` facade | Hides card reader, PIN pad, dispenser, screen, printer behind one interface |
| `CashPlanner` | Works out which notes make up an amount, given what the cassettes hold |
| `HostClient` | Sends authorisation requests and reversals to the bank |
| `ReversalQueue` | Durable store-and-forward of reversals until acknowledged |
| `Journal` | Write-ahead record of every step, for reconciliation |
| Host `WithdrawalService` | Idempotent, concurrency-safe debit and reversal against the account |

**The patterns:** State (Chapter 83's behavioural family) for the session, Facade and Adapter (Chapter 84) for the hardware, Repository (Chapter 85) on the host, and idempotent messaging (Chapter 20) between them.

## 88.5 Technical Deep Dive

### 88.5.1 Clarifying the requirements

| Question | Answer assumed here | Why it matters |
|---|---|---|
| Which transactions? | Cash withdrawal, balance enquiry; deposit and transfer as extensions | Withdrawal is the hard one: it has a physical effect |
| Who authorises? | The card issuer's host, over the network; no offline withdrawals | The terminal never decides balances |
| How is the PIN verified? | At the host, from an encrypted PIN block | The terminal never sees the PIN in clear |
| Which notes? | Four cassettes, configurable denominations | Drives the dispensing algorithm |
| Limits? | Per-transaction maximum, per-card daily limit, hardware maximum notes per dispense | Limits are enforced in two places for different reasons |
| Card before cash? | Yes: return the card, then present notes | Customers forget cards less often if they must take them first |
| What if notes are not taken? | Retract after a timeout and reverse | Needs an explicit path |
| Receipts? | Optional | Printer failure must not affect the transaction |

**Non-functional requirements:**

```
Correctness:  money exact. No debit without cash, no cash without debit,
              no double debit. Every discrepancy reconcilable from records.
Security:     PIN never in clear outside the PIN pad and the host HSM.
              Card data masked in logs and journals.
Availability: a network failure must never strand a customer's money.
Latency:      host reply typically within a few seconds; timeout bounded.
Audit:        a write-ahead electronic journal on every terminal.
```

**Out of scope:** the card network's routing between banks, EMV chip cryptography in detail, cash replenishment logistics, and the core banking ledger itself.

### 88.5.2 Two halves, one contract

An ATM design is two LLDs that share a protocol.

**The terminal** runs the session: it reads cards, collects the encrypted PIN, asks the host for approval, drives the dispenser, and owns the journal and the reversal queue. It never knows a balance.

**The host** owns accounts: it verifies the PIN, checks limits and funds, debits idempotently, and applies reversals. It never knows what the dispenser did except through messages.

```
TERMINAL                                   HOST
  session state machine                      account and card data
  device control                             PIN verification (HSM)
  cash planning                              limits, balance checks
  journal (write-ahead)                      idempotent debit by trace number
  reversal store-and-forward     <------>    idempotent reversal
```

**The contract between them is the trace number.** Each withdrawal gets a System Trace Audit Number (STAN, the term from ISO 8583) from the terminal. The host keys its record on terminal id, STAN, and business date, because STAN is a six-digit counter that wraps. A retry reuses the STAN. A reversal names the STAN it undoes.

### 88.5.3 The class design

```mermaid
classDiagram
    class Atm {
        -AtmState state
        -Session session
        -BlockingQueue events
        +post(AtmEvent)
        +runEventLoop()
    }
    class AtmState {
        <<interface>>
        +onCardInserted(Atm, CardData) AtmState
        +onPinEntered(Atm, PinBlock) AtmState
        +onWithdrawal(Atm, Money) AtmState
        +onHostReply(Atm, HostReply) AtmState
        +onHostTimeout(Atm, Stan) AtmState
        +onDevice(Atm, DeviceEvent) AtmState
        +onCancel(Atm) AtmState
    }
    class IdleState
    class PinEntryState
    class MenuState
    class AwaitingHostState
    class ReturningCardState
    class DispensingState
    class Session {
        +CardData card
        +PinBlock pin
        +Transaction current
    }
    class Devices {
        <<interface>>
        +ejectCard()
        +retainCard()
        +dispense(DispensePlan)
        +show(Screen)
    }
    class CashPlanner {
        +plan(Money) Optional
    }
    class HostClient {
        <<interface>>
        +sendWithdrawal(WithdrawalRequest, Consumer)
        +sendReversal(Reversal) Ack
    }
    class ReversalQueue {
        +enqueue(Reversal)
        +drain()
    }
    class Journal {
        +write(JournalEntry)
    }

    Atm --> AtmState
    Atm --> Session
    Atm --> Devices
    Atm --> CashPlanner
    Atm --> HostClient
    Atm --> ReversalQueue
    Atm --> Journal
    IdleState ..|> AtmState
    PinEntryState ..|> AtmState
    MenuState ..|> AtmState
    AwaitingHostState ..|> AtmState
    ReturningCardState ..|> AtmState
    DispensingState ..|> AtmState
    ReversalQueue --> HostClient
```

```
                    Atm  (context; ONE event-loop thread owns state)
       events in --> [ BlockingQueue<AtmEvent> ] --> current AtmState
                          ^       ^        ^            |
            device threads  network  timers             | returns next state
                                                        v
   AtmState <<interface>>   (default: ignore + log the unexpected event)
     IdleState -> PinEntryState -> MenuState -> AwaitingHostState
                                                  -> ReturningCardState
                                                  -> DispensingState -> IdleState

   Atm uses:
     Devices      (Facade over CardReader, PinPad, Dispenser, Screen, Printer;
                   each an Adapter over a vendor driver)
     CashPlanner  (which notes make the amount, given cassette stock)
     HostClient   (withdrawal request, reversal)
     ReversalQueue (DURABLE; retried until the host acknowledges)
     Journal      (WRITE-AHEAD record of every step)

   HOST: WithdrawalService --> AccountRepository, AtmTxnRepository,
                               DailyUsageRepository, PinVerifier (HSM)
```

### 88.5.4 The session as a state machine

**Why a state machine, explicitly.** Section 88.1's Cancel bug happened because the code decided what Cancel meant by inspecting flags: `if (cardInserted && !dispensing) ... else if ...`. Some combination of flags was never considered. With the State pattern, **every state must say what every event means, and the default is to ignore unexpected events safely**, so a new event or a new state cannot silently fall through to the wrong branch.

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> PinEntry: card read OK
    Idle --> Idle: unreadable card, eject
    PinEntry --> Menu: PIN captured
    PinEntry --> Ending: cancel or timeout, eject card
    Menu --> AwaitingHost: withdrawal, amount plannable
    Menu --> Menu: amount not plannable, explain
    Menu --> Ending: cancel, eject card
    AwaitingHost --> ReturningCard: APPROVED, eject card
    AwaitingHost --> Menu: DECLINED
    AwaitingHost --> PinEntry: wrong PIN, tries left
    AwaitingHost --> Ending: PIN tries exhausted, retain card
    AwaitingHost --> Ending: TIMEOUT, queue reversal, eject card
    ReturningCard --> Dispensing: card taken, dispense
    ReturningCard --> Ending: card not taken, retain card, queue reversal
    Dispensing --> Ending: notes taken
    Dispensing --> Ending: notes retracted, queue reversal
    Dispensing --> Ending: dispenser fault, queue reversal for undispensed amount
    Ending --> Idle
```

```
 Idle --card--> PinEntry --pin--> Menu --withdraw--> AwaitingHost
                   |                |                    |
                cancel           cancel     APPROVED ----+---- DECLINED -> Menu
                   v                v          |         |
                 Ending           Ending       v      TIMEOUT -> reversal, eject -> Ending
                                         ReturningCard
                                               | card taken
                                               v
                                          Dispensing
                                   notes taken -> Ending
                                   retracted   -> reversal -> Ending
                                   fault       -> partial reversal -> Ending

 CANCEL in AwaitingHost or Dispensing is IGNORED ("please wait"):
 the money is already in motion and only the protocol may stop it.
```

The state interface. Each handler returns the next state, so transitions are explicit values rather than hidden assignments.

```java
public interface AtmState {

    String name();

    default AtmState onCardInserted(Atm atm, CardData card)  { return ignore(atm, "card inserted"); }
    default AtmState onPinEntered(Atm atm, PinBlock pin)     { return ignore(atm, "pin entered"); }
    default AtmState onWithdrawal(Atm atm, Money amount)     { return ignore(atm, "withdrawal"); }
    default AtmState onBalance(Atm atm)                      { return ignore(atm, "balance"); }
    default AtmState onHostReply(Atm atm, HostReply reply)   { return ignore(atm, "host reply " + reply.stan()); }
    default AtmState onHostTimeout(Atm atm, Stan stan)       { return ignore(atm, "host timeout " + stan); }
    default AtmState onDevice(Atm atm, DeviceEvent event)    { return ignore(atm, event.toString()); }
    default AtmState onCancel(Atm atm)                       { return ignore(atm, "cancel"); }
    default AtmState onCustomerTimeout(Atm atm)              { return ignore(atm, "customer timeout"); }

    // An event that makes no sense in this state is recorded and changes nothing.
    // Recording it matters: a late host reply after a timeout shows up here.
    private AtmState ignore(Atm atm, String event) {
        atm.journal().write(JournalEntry.ignored(name(), event));
        return this;
    }
}
```

The context. **One thread owns the state.** Device callbacks, network replies, and timers arrive on their own threads, but they only post events; the event loop is the sole reader and writer of `state` and `session`.

```java
public final class Atm {

    private final String atmId;
    private final Devices devices;
    private final HostClient host;
    private final CashPlanner planner;
    private final ReversalQueue reversals;
    private final Journal journal;
    private final StanGenerator stans;
    private final Timers timers;

    private final BlockingQueue<AtmEvent> events = new LinkedBlockingQueue<>();

    // Touched ONLY by the event-loop thread. No locks needed, none used.
    private AtmState state = new IdleState();
    private Session session;

    public Atm(String atmId, Devices devices, HostClient host, CashPlanner planner,
               ReversalQueue reversals, Journal journal, StanGenerator stans, Timers timers) {
        this.atmId = atmId; this.devices = devices; this.host = host; this.planner = planner;
        this.reversals = reversals; this.journal = journal; this.stans = stans; this.timers = timers;
    }

    /** Safe to call from any thread: device drivers, network client, timers. */
    public void post(AtmEvent event) { events.add(event); }

    public void runEventLoop() throws InterruptedException {
        while (!Thread.currentThread().isInterrupted()) {
            AtmEvent event = events.take();
            AtmState before = state;
            state = event.applyTo(before, this);
            if (state != before) journal.write(JournalEntry.transition(before.name(), state.name()));
        }
    }

    // accessors used by states: devices(), host(), planner(), reversals(), journal(),
    // timers(), atmId(), nextStan(), session(), startSession(CardData), endSession()
}

public sealed interface AtmEvent {
    AtmState applyTo(AtmState s, Atm atm);

    record CardInserted(CardData card)  implements AtmEvent { public AtmState applyTo(AtmState s, Atm a) { return s.onCardInserted(a, card); } }
    record PinEntered(PinBlock pin)     implements AtmEvent { public AtmState applyTo(AtmState s, Atm a) { return s.onPinEntered(a, pin); } }
    record Withdrawal(Money amount)     implements AtmEvent { public AtmState applyTo(AtmState s, Atm a) { return s.onWithdrawal(a, amount); } }
    record HostReplied(HostReply reply) implements AtmEvent { public AtmState applyTo(AtmState s, Atm a) { return s.onHostReply(a, reply); } }
    record HostTimedOut(Stan stan)      implements AtmEvent { public AtmState applyTo(AtmState s, Atm a) { return s.onHostTimeout(a, stan); } }
    record Device(DeviceEvent event)    implements AtmEvent { public AtmState applyTo(AtmState s, Atm a) { return s.onDevice(a, event); } }
    record Cancel()                     implements AtmEvent { public AtmState applyTo(AtmState s, Atm a) { return s.onCancel(a); } }
}
```

**This single-threaded event loop is the concurrency design for the terminal,** and it is worth defending in an interview. The alternative is locking every state access, which works until someone calls a slow device method while holding the lock, or a device callback arrives on a thread that already holds a different lock. A queue with one consumer has no lock ordering to get wrong. It is the same idea as an actor, and the same reason Redis (Chapter 35) executes commands on one thread.

### 88.5.5 The withdrawal: never dispense without an approval

```java
public final class MenuState implements AtmState {

    public String name() { return "MENU"; }

    @Override
    public AtmState onWithdrawal(Atm atm, Money amount) {
        // 1. Can we physically pay this out? Ask BEFORE involving the host,
        //    so we never obtain an approval we cannot honour.
        Optional<DispensePlan> plan = atm.planner().plan(amount);
        if (plan.isEmpty()) {
            atm.devices().show(Screen.amountUnavailable(atm.planner().suggestions(amount)));
            return this;
        }

        // 2. A new transaction with a new trace number. Retries reuse it.
        Transaction tx = atm.session().newWithdrawal(atm.nextStan(), amount, plan.get());

        // 3. WRITE-AHEAD: the journal records the request before it leaves.
        //    If power fails a millisecond later, reconciliation knows a request
        //    with this STAN may have reached the host.
        atm.journal().write(JournalEntry.authRequested(tx));

        atm.host().sendWithdrawal(
            WithdrawalRequest.of(atm.atmId(), tx, atm.session().card(), atm.session().pin()),
            reply -> atm.post(new AtmEvent.HostReplied(reply)));
        atm.timers().start(Timers.HOST, Duration.ofSeconds(30),
            () -> atm.post(new AtmEvent.HostTimedOut(tx.stan())));

        atm.devices().show(Screen.PLEASE_WAIT);
        return new AwaitingHostState(tx);
    }

    @Override
    public AtmState onCancel(Atm atm) {
        atm.devices().ejectCard();
        return new EndingState();
    }
}
```

```java
public record AwaitingHostState(Transaction tx) implements AtmState {

    public String name() { return "AWAITING_HOST"; }

    @Override
    public AtmState onHostReply(Atm atm, HostReply reply) {
        if (!reply.stan().equals(tx.stan())) {
            // A reply for some earlier transaction. Its timeout already queued
            // a reversal, so the protocol has it covered. Record and ignore.
            atm.journal().write(JournalEntry.staleReply(reply));
            return this;
        }
        atm.timers().cancel(Timers.HOST);
        atm.journal().write(JournalEntry.hostReplied(tx, reply));

        return switch (reply.outcome()) {
            case APPROVED -> {
                atm.devices().ejectCard();                 // card before cash
                yield new ReturningCardState(tx);
            }
            case WRONG_PIN -> {
                atm.devices().show(Screen.wrongPin(reply.pinTriesLeft()));
                yield new PinEntryState();
            }
            case PIN_TRIES_EXCEEDED -> {
                atm.devices().retainCard();                // instructed by the issuer
                yield new EndingState();
            }
            case DECLINED -> {
                atm.devices().show(Screen.declined(reply.reason()));
                yield new MenuState();
            }
        };
    }

    @Override
    public AtmState onHostTimeout(Atm atm, Stan stan) {
        if (!stan.equals(tx.stan())) return this;

        // UNKNOWN OUTCOME. The host may have debited. Section 88.1's terminal
        // called this a decline and stopped. The correct response:
        //   - do NOT dispense (there is no approval), and
        //   - DO queue a reversal for this STAN, durably, before anything else.
        atm.reversals().enqueue(Reversal.full(atm.atmId(), tx, ReversalReason.TIMEOUT));
        atm.journal().write(JournalEntry.timedOut(tx));
        atm.devices().show(Screen.UNABLE_TO_COMPLETE_NOT_CHARGED);
        atm.devices().ejectCard();
        return new EndingState();
    }

    @Override
    public AtmState onCancel(Atm atm) {
        // The request is in flight. Cancelling here cannot stop the host, so
        // the customer waits for the protocol to finish one way or the other.
        atm.devices().show(Screen.PLEASE_WAIT);
        return this;
    }
}
```

**Why not retry on timeout?** Section 88.1's second failure. A retry with a new STAN is a new withdrawal. A retry with the same STAN is safe, because the host recognises it and replays its original answer, and some networks do resend this way. But it keeps the customer at the machine for another long timeout during exactly the period when the network is struggling. **Reverse and let the customer try again** is simpler and leaves no money in limbo, because the reversal makes the first attempt certainly void before the second begins.

```java
public record DispensingState(Transaction tx) implements AtmState {

    public String name() { return "DISPENSING"; }

    @Override
    public AtmState onDevice(Atm atm, DeviceEvent event) {
        return switch (event) {
            case DeviceEvent.NotesTaken taken -> {
                atm.journal().write(JournalEntry.dispensed(tx, taken.counted()));
                yield new EndingState();
            }
            case DeviceEvent.NotesRetracted retracted -> {
                // Presented, not taken within the timeout, pulled back in.
                atm.reversals().enqueue(Reversal.full(atm.atmId(), tx, ReversalReason.CASH_RETRACTED));
                atm.journal().write(JournalEntry.retracted(tx, retracted.counted()));
                yield new EndingState();
            }
            case DeviceEvent.DispenseFault fault -> {
                // The dispenser reports how much it actually presented.
                Money notDispensed = tx.amount().minus(fault.presented());
                if (notDispensed.isPositive()) {
                    atm.reversals().enqueue(Reversal.partial(atm.atmId(), tx, notDispensed,
                                                             ReversalReason.DEVICE_FAULT));
                }
                atm.journal().write(JournalEntry.dispenseFault(tx, fault));
                yield new OutOfServiceState();
            }
            default -> this;
        };
    }

    @Override
    public AtmState onCancel(Atm atm) {
        // Section 88.1's third failure lived here. Notes are being counted.
        // Cancel means nothing now; only the device outcome decides.
        return this;
    }
}
```

**Notice where the Cancel bug went.** It did not need a special fix. `DispensingState.onCancel` returns `this`, and the retraction path, which already existed for "customer walked away", queues the reversal. The State pattern turned a missing combination of flags into a method that every state is forced to answer.

**Retraction is a business decision, not just engineering.** Some networks and banks have disabled cash retraction because of fraud in which a customer takes some notes and leaves the rest to be retracted, then disputes the whole amount. Whether to retract, and how to reverse when the retracted count differs from the dispensed count, is a policy that belongs in configuration, with the journal recording the counted notes either way.

### 88.5.6 Reversals: store and forward until acknowledged

A reversal that is lost is Section 88.1's first failure again. **The reversal queue is durable, ordered, and retried until the host acknowledges.**

```java
public final class ReversalQueue {

    private final DurableLog log;          // local, fsync'd before enqueue returns
    private final HostClient host;
    private final ScheduledExecutorService scheduler =
        Executors.newSingleThreadScheduledExecutor();

    public ReversalQueue(DurableLog log, HostClient host) {
        this.log = log;
        this.host = host;
        scheduler.scheduleWithFixedDelay(this::drain, 0, 5, TimeUnit.SECONDS);
    }

    /** Returns only after the reversal is on disk. A crash after this cannot lose it. */
    public void enqueue(Reversal reversal) {
        log.append(reversal);
    }

    void drain() {
        for (Reversal r : log.pending()) {             // oldest first, survives reboots
            try {
                Ack ack = host.sendReversal(r);        // same STAN on every attempt
                if (ack.accepted()) log.markDone(r.id());
            } catch (HostUnavailableException e) {
                return;                                 // try the whole queue again next tick
            }
        }
    }
}
```

**Three properties make this safe.** The reversal is on disk before the terminal tells the customer anything, so a power cut cannot lose it. Every attempt carries the same STAN, so the host applies it at most once however many times it arrives (Chapter 20). And the queue drains on a timer forever, so a host outage of hours delays reversals rather than losing them. **Chapter 59's sagas use the same idea:** a compensating action that must eventually succeed, retried until it does.

**A reversal can overtake the request it reverses.** The original request is stuck in a congested link; the terminal times out, the reversal travels on a fresh connection and arrives first. The host has no record of that STAN. If it simply acknowledges and forgets, the late original will then be processed as a normal withdrawal, and the customer is debited with no cash. **The host must record a tombstone: "STAN 004417 from ATM 0193 is reversed",** so that when the original arrives it is declined. Section 88.5.7 implements this.

### 88.5.7 The host: idempotent debit and reversal

The host's withdrawal service has three jobs: recognise duplicates, apply limits and balance checks without races, and apply reversals exactly once.

```sql
CREATE TABLE account (
    id                bigint PRIMARY KEY,
    ledger_balance    numeric(14,2) NOT NULL,
    available_balance numeric(14,2) NOT NULL   -- ledger minus holds
);

CREATE TABLE card (
    id            bigint PRIMARY KEY,
    account_id    bigint        NOT NULL REFERENCES account(id),
    daily_limit   numeric(14,2) NOT NULL,
    pin_tries     int           NOT NULL DEFAULT 0,
    status        text          NOT NULL   -- ACTIVE | BLOCKED
);

CREATE TABLE atm_txn (
    atm_id        text          NOT NULL,
    stan          int           NOT NULL,  -- six digits, wraps
    business_date date          NOT NULL,  -- so a wrapped STAN is a new key
    card_id       bigint,
    account_id    bigint,
    amount        numeric(14,2),
    reversed_amt  numeric(14,2) NOT NULL DEFAULT 0,
    status        text          NOT NULL,  -- PENDING | APPROVED | DECLINED | REVERSED | REVERSED_UNSEEN
    reply_code    text,
    PRIMARY KEY (atm_id, stan, business_date)
);

CREATE TABLE card_daily_usage (
    card_id       bigint        NOT NULL,
    business_date date          NOT NULL,
    withdrawn     numeric(14,2) NOT NULL DEFAULT 0,
    PRIMARY KEY (card_id, business_date)
);
```

```java
@Service
public class WithdrawalService {

    private final AtmTxnRepository txns;
    private final CardRepository cards;
    private final AccountRepository accounts;
    private final DailyUsageRepository usage;
    private final PinVerifier pins;          // calls the HSM; never sees a clear PIN

    // constructor omitted

    @Transactional
    public HostReply withdraw(WithdrawalRequest req) {
        TxnKey key = req.key();                       // (atmId, stan, businessDate)

        // 1. Idempotency. INSERT ... ON CONFLICT DO NOTHING. If the row already
        //    exists this is a retry, or the reversal got here first: replay the
        //    recorded answer and do nothing else.
        if (!txns.insertPendingIfAbsent(key, req.cardId(), req.amount())) {
            return txns.get(key).replayReply();       // REVERSED_UNSEEN replays as DECLINED
        }

        Card card = cards.lockById(req.cardId());     // SELECT ... FOR UPDATE
        if (card.isBlocked()) return decline(key, ReplyCode.CARD_BLOCKED);

        if (!pins.verify(card, req.pinBlock())) {
            card.recordWrongPin();                     // increments; blocks at the limit
            cards.save(card);
            return card.isBlocked()
                ? txns.finish(key, HostReply.pinTriesExceeded(key))
                : txns.finish(key, HostReply.wrongPin(key, card.pinTriesLeft()));
        }
        card.resetPinTries();
        cards.save(card);

        // 2. Lock in a fixed order (account, then usage) on every code path,
        //    so two concurrent withdrawals cannot deadlock each other.
        Account account = accounts.lockById(card.accountId());
        DailyUsage today = usage.lockOrCreate(card.id(), req.businessDate());

        if (today.withdrawn().add(req.amount()).compareTo(card.dailyLimit()) > 0) {
            return decline(key, ReplyCode.DAILY_LIMIT);
        }
        if (account.available().compareTo(req.amount()) < 0) {
            return decline(key, ReplyCode.INSUFFICIENT_FUNDS);
        }

        // 3. Debit. Both checks above and this write happen under the same locks,
        //    so a joint account at two ATMs cannot both pass the balance check.
        account.debit(req.amount());
        today.add(req.amount());
        accounts.save(account);
        usage.save(today);
        return txns.finish(key, HostReply.approved(key, account.available()));
    }

    @Transactional
    public Ack reverse(ReversalAdvice advice) {
        TxnKey key = advice.key();

        // Reversal arrived before the original (or the original never arrived):
        // write a tombstone so a late original is declined, and acknowledge.
        if (txns.insertReversedUnseenIfAbsent(key)) return Ack.accepted(key);

        AtmTxn txn = txns.lock(key);
        if (!txn.isApproved()) return Ack.accepted(key);   // nothing to undo, or already undone

        Money amount = advice.amountToReverse(txn);          // full, or the undispensed part
        Account account = accounts.lockById(txn.accountId());
        DailyUsage day = usage.lockOrCreate(txn.cardId(), key.businessDate());

        account.credit(amount);
        day.subtract(amount);
        txn.markReversed(amount);
        accounts.save(account); usage.save(day); txns.save(txn);
        return Ack.accepted(key);
    }

    private HostReply decline(TxnKey key, ReplyCode code) {
        return txns.finish(key, HostReply.declined(key, code));
    }
}
```

**The two races the host prevents.** A duplicate request, from a terminal retry or a network-level resend, hits the primary key and replays the original answer, so it can never debit twice. Two withdrawals from a joint account at two machines both lock the account row, so the second sees the balance after the first; without the lock, both could pass the balance check and overdraw it. That is check-then-act again, the same bug as Chapter 87's double-assigned parking spot, and the cure is the same: make the check and the write atomic, here with a row lock (Chapter 16) inside one transaction.

**Available balance versus ledger balance.** Real core banking systems distinguish the two: holds and pending authorisations reduce the available balance immediately, while the ledger balance changes when the transaction posts. This chapter debits both at once for simplicity. In a design where card authorisations become holds that post later, `debit` reduces `available_balance` and a later posting step reduces `ledger_balance`.

### 88.5.8 Dispensing notes: why greedy is not enough

The classic interview answer is a **Chain of Responsibility**: a handler per denomination, largest first, each taking as many notes as it can and passing the remainder on. It is greedy, and with unlimited notes of standard denominations it works.

**With limited stock it fails.** A machine holds only 50s and 20s, and a customer asks for 60. Greedy takes one 50, cannot make the remaining 10, and declines. Three 20s would have worked. With real cassettes running low through the day, this happens constantly: the machine refuses amounts it could pay.

The fix is a small bounded search. Four cassettes and a hardware cap on notes per dispense make the search space tiny.

```java
public final class CashPlanner {

    private final NavigableMap<Integer, Integer> stock;   // denomination -> notes available
    private final int maxNotesPerDispense;

    public CashPlanner(Map<Integer, Integer> stock, int maxNotesPerDispense) {
        this.stock = new TreeMap<>(stock);
        this.maxNotesPerDispense = maxNotesPerDispense;
    }

    /**
     * Finds a combination of notes for the amount, preferring larger notes
     * (fewer notes, slower cassette depletion of small ones). Empty if impossible.
     */
    public Optional<DispensePlan> plan(Money amount) {
        int target = amount.wholeUnits();
        List<Integer> denoms = new ArrayList<>(stock.descendingKeySet());
        int[] chosen = new int[denoms.size()];
        return search(target, 0, 0, denoms, chosen)
            ? Optional.of(DispensePlan.of(denoms, chosen))
            : Optional.empty();
    }

    private boolean search(int remaining, int i, int notesSoFar, List<Integer> denoms, int[] chosen) {
        if (remaining == 0) return true;
        if (i == denoms.size()) return false;

        int d = denoms.get(i);
        int most = Math.min(remaining / d, stock.get(d));
        most = Math.min(most, maxNotesPerDispense - notesSoFar);

        // Try the most notes of this denomination first, then back off.
        // Backing off is exactly what greedy cannot do.
        for (int n = most; n >= 0; n--) {
            chosen[i] = n;
            if (search(remaining - n * d, i + 1, notesSoFar + n, denoms, chosen)) return true;
        }
        chosen[i] = 0;
        return false;
    }

    /** Called only after the device confirms what it actually presented. */
    public void consume(DispensePlan presented) {
        presented.notes().forEach((d, n) -> stock.merge(d, -n, Integer::sum));
    }
}
```

```
amount 60, stock {50: 10, 20: 10}

  greedy:   50 x1 -> remaining 10 -> 20 x0 -> remaining 10 -> FAIL
  search:   50 x1 -> remaining 10 -> 20 x0 -> FAIL, back off
            50 x0 -> remaining 60 -> 20 x3 -> remaining 0  -> OK: 3 x 20
```

**The planner runs before the host is contacted** (Section 88.5.5, step 1), so the machine never obtains an approval it cannot honour. **Stock is decremented only from the device's confirmed count,** not from the plan, because dispensers detect double-picked or damaged notes and divert them to a reject bin, so what was planned and what was presented can differ. When stock in any cassette falls below a threshold, the planner's owner publishes a low-cash event (Chapter 83's Observer) that the bank's cash management system consumes.

### 88.5.9 The hardware boundary: Adapter and Facade

The states should not know that the dispenser is from one vendor and the card reader from another, or how either one reports errors.

```java
/** What the session logic needs from the hardware, and nothing more. */
public interface Devices {
    void show(Screen screen);
    void ejectCard();
    void retainCard();
    void dispense(DispensePlan plan);        // result arrives later as a DeviceEvent
    void printReceipt(Receipt receipt);      // best effort; failure never affects money
}

/** Adapter: translates one vendor's dispenser API into our events. */
public final class VendorXDispenserAdapter implements Dispenser {

    private final VendorXDispenserDriver driver;
    private final Consumer<DeviceEvent> sink;

    public VendorXDispenserAdapter(VendorXDispenserDriver driver, Consumer<DeviceEvent> sink) {
        this.driver = driver;
        this.sink = sink;
    }

    @Override
    public void dispense(DispensePlan plan) {
        driver.dispenseAsync(toVendorMix(plan), result -> {
            switch (result.code()) {
                case VendorXDispenserDriver.OK        -> sink.accept(new DeviceEvent.NotesPresented(plan));
                case VendorXDispenserDriver.TAKEN     -> sink.accept(new DeviceEvent.NotesTaken(plan));
                case VendorXDispenserDriver.RETRACTED -> sink.accept(new DeviceEvent.NotesRetracted(fromVendor(result.counts())));
                default -> sink.accept(new DeviceEvent.DispenseFault(fromVendor(result.counts()), result.code()));
            }
        });
    }
}
```

**The adapter's `sink` is `atm::post`.** Device callbacks arrive on the driver's thread and are turned into events on the queue, which is how the single-threaded event loop in Section 88.5.4 stays the only writer of state. The `Devices` facade composes the adapters, and in tests a fake implementation of `Devices` scripts any sequence of device events, including the faults that are nearly impossible to provoke on real hardware.

The industry formalised this boundary long ago. **CEN/XFS** (Extensions for Financial Services) is the standard device abstraction that most ATM application software is written against, with vendor service providers implementing it for their hardware, and XFS4IoT is its newer successor. It is the Adapter pattern at industry scale.

### 88.5.10 PIN handling and the security boundary

**The application never sees the PIN.** The keypad is an encrypting PIN pad: the digits are encrypted inside tamper-resistant hardware as they are typed, formatted as an ISO 9564 PIN block combined with the card number, and encrypted under a key the application software cannot read. The terminal forwards ciphertext. The host passes it to a hardware security module, which decrypts and verifies inside its own boundary. **At no point does a clear PIN exist in general-purpose memory or a log.**

```java
// The type system enforces the rule: there is no way to get digits out.
public final class PinBlock {
    private final byte[] encrypted;
    private final String keyId;

    public PinBlock(byte[] encrypted, String keyId) {
        this.encrypted = encrypted.clone();
        this.keyId = keyId;
    }

    public byte[] encrypted() { return encrypted.clone(); }
    public String keyId() { return keyId; }

    @Override public String toString() { return "PinBlock[****]"; }   // never logged
}
```

**The try counter lives with the issuer,** so that guessing at three different machines does not get three times the attempts. When the limit is reached, the host blocks the card and may instruct the terminal to retain it, which is the `PIN_TRIES_EXCEEDED` branch in Section 88.5.5.

**Card numbers are masked** in the journal and every log (first six and last four digits at most is common practice). And the device layer is itself an attack surface: so-called jackpotting attacks install malware that commands the dispenser directly through the device abstraction, which is why production terminals whitelist executables, encrypt the link between the PC core and the dispenser, and physically secure the cabinet.

### 88.5.11 The journal: write-ahead, then reconcile

```java
public interface Journal {
    /** Appends and flushes to durable storage before returning. */
    void write(JournalEntry entry);
}

public record JournalEntry(Instant at, String type, String stan, String maskedPan,
                           String amount, String detail) {

    public static JournalEntry authRequested(Transaction tx) {
        return new JournalEntry(Instant.now(), "AUTH_REQUESTED", tx.stan().toString(),
                                tx.maskedPan(), tx.amount().toString(), "");
    }
    // dispensed, retracted, timedOut, transition, ignored, staleReply, ...
}
```

**Write before acting, every time.** The journal entry for a request is written before the request is sent; the entry for a dispense command before the command. After a power failure mid-transaction, the journal says exactly how far the terminal got, and **the end-of-day balancing process** compares three independent records: the terminal's journal, the cassette counts (physical cash remaining plus reject bin), and the host's transaction log. Any discrepancy, such as an approval with no dispensed entry and no reversal, is a specific STAN to investigate, not a mystery. In Section 88.1 the bank needed nine days because none of these records was designed to be compared.

## 88.6 Architecture Diagram

```mermaid
graph TB
    subgraph Terminal
        EV[Device threads, network replies, timers] -->|post events| Q[Event queue]
        Q --> L[Event loop: ONE thread<br/>owns AtmState and Session]
        L --> ST[State objects<br/>Idle, PinEntry, Menu,<br/>AwaitingHost, ReturningCard, Dispensing]
        ST --> DV[Devices facade<br/>Adapters per vendor, XFS]
        ST --> CP[CashPlanner<br/>bounded search over cassette stock]
        ST --> J[(Journal<br/>WRITE-AHEAD)]
        ST --> RQ[(ReversalQueue<br/>durable, retried until ACK)]
    end
    ST -->|withdrawal, STAN| H[Host WithdrawalService]
    RQ -->|reversal, same STAN| H
    H --> HSM[HSM<br/>PIN verification]
    H --> DB[(Accounts, cards,<br/>atm_txn keyed by ATM + STAN + date,<br/>daily usage)]
    J -.end of day.-> R[Reconciliation<br/>journal vs cassettes vs host log]
    DB -.-> R
```

```
  TERMINAL
  device / network / timer threads
          | post(event)
          v
  [ event queue ] --> EVENT LOOP (one thread) --> current AtmState
                                                     |
       +------------------+-------------------+------+---------------+
       v                  v                   v                      v
  Devices facade     CashPlanner          Journal              ReversalQueue
  (vendor adapters,  (search, not         (write-ahead,         (on disk; retried
   XFS)               greedy; before       flushed before        forever; same STAN)
                      asking the host)     each action)
                                                                     |
  ------------------------- network ---------------------------------|----
                                                                     v
  HOST  WithdrawalService
         1. INSERT atm_txn (atm, stan, date) ON CONFLICT -> replay answer
         2. verify PIN via HSM (ciphertext only)
         3. lock account, then daily usage (fixed order)
         4. check limit and funds, debit, record APPROVED
        reverse(): tombstone if unseen; else credit once, mark REVERSED

  END OF DAY: journal  vs  cassette counts  vs  host log  -> every gap is a STAN
```

## 88.7 Request Flow

```mermaid
sequenceDiagram
    participant C as Customer
    participant T as Terminal (event loop)
    participant D as Dispenser
    participant J as Journal
    participant H as Host
    participant R as ReversalQueue

    C->>T: card, PIN (encrypted by PIN pad)
    C->>T: withdraw 60
    T->>T: CashPlanner: 3 x 20 (greedy would fail)
    T->>J: AUTH_REQUESTED stan 004417
    T->>H: withdraw 60, stan 004417
    H->>H: insert atm_txn (ATM 0193, 004417, today)
    H->>H: verify PIN, lock account, check, debit
    H-->>T: APPROVED 004417
    T->>C: eject card
    C->>T: card taken
    T->>D: dispense 3 x 20
    D-->>T: notes taken
    T->>J: DISPENSED 004417

    Note over T,H: next customer: the reply is lost
    T->>J: AUTH_REQUESTED stan 004418
    T->>H: withdraw 200, stan 004418
    H->>H: debit, APPROVED (reply lost in the network)
    T->>T: 30 s timeout: UNKNOWN outcome
    T->>R: enqueue reversal 004418 (on disk first)
    T->>C: "Not completed, you have not been charged", eject card
    R->>H: reverse 004418
    H->>H: credit 200, mark REVERSED
    H-->>R: ACK
    Note over R,H: if the host were down, R retries every 5 s until ACK
```

1. **The planner runs first,** so the host is only asked for amounts the machine can pay out.
2. **The journal entry precedes the request,** so a crash at any later point leaves evidence.
3. **The host's first act is the idempotency insert,** so any duplicate replays the original answer.
4. **Card before cash** reduces forgotten cards.
5. **A timeout produces a durable reversal before the customer is told anything,** and the message "you have not been charged" is true by construction: either the host never debited, or the reversal will undo it.

## 88.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| State objects | Meaning of each event per state | Unhandled event/state combination | Default handler ignores and journals |
| Event loop | Serialises all state changes | Races between device, network, timer threads | One thread owns state; others only post |
| `CashPlanner` | Chooses notes | Greedy refuses payable amounts | Bounded backtracking search |
| Stock tracking | Cassette counts | Plan differs from what was presented | Decrement from device-confirmed counts |
| STAN | Transaction identity | Retry treated as a new withdrawal | Retries reuse STAN; host keys on it |
| Host idempotency | Duplicate detection | Double debit | Primary key insert, replay on conflict |
| Host locking | Balance and limit checks | Joint account overdrawn by concurrent ATMs | Row locks in a fixed order |
| `ReversalQueue` | Undo approvals without cash | Lost reversal; customer debited | Durable, retried until ACK |
| Reversal tombstone | Reversal before original | Late original debits after reversal | Insert REVERSED_UNSEEN; late original declined |
| Journal | Evidence for reconciliation | Gaps after power failure | Write-ahead, flushed before each action |
| `PinBlock` | Carries the PIN | Clear PIN in memory or logs | Ciphertext only; `toString` masked |
| `Devices` facade | Hardware abstraction | Vendor lock-in; untestable logic | Adapters behind one interface; fakes in tests |

## 88.9 Production Example

**ISO 8583** is the message standard most card networks and ATM hosts use, and its design embodies this chapter's protocol. Messages carry a System Trace Audit Number for matching and duplicate detection. An ATM cash withdrawal is commonly a single financial request (the 0200 message class) that debits on approval, and when the terminal cannot complete it, a reversal advice (the 0420 class) undoes it; advices are resent until acknowledged, with a repeat indicator on retransmission. The rule "every request ends in a completion or a reversal" is the standard's, not this chapter's invention.

**CEN/XFS** is the device abstraction most ATM application software is written against, so that the same application can run on hardware from different manufacturers. Each vendor ships service providers that implement the standard interfaces for its card readers, PIN pads, and dispensers, which is Section 88.5.9's Adapter pattern at industry scale. Its successor, XFS4IoT, moves the same abstraction to a message-based interface.

**Terminal protocols such as NCR's NDC** drive the customer session from state tables and screens downloaded by the host. The session flow is literally a configurable state machine, and banks change it by changing tables rather than terminal code, which is the strongest possible argument for modelling the session as explicit states.

**Reconciliation from the electronic journal** is standard practice: when a customer disputes a withdrawal, the bank compares the journal for that STAN, the cassette and reject bin counts from the next replenishment, and the host log. Section 88.5.11's write-ahead journal exists to make that comparison decisive.

## 88.10 Advantages

- **Money stays exact through network failures,** because every possibly-processed request ends in cash or a durable reversal.
- **Duplicates cannot double-debit,** because the host keys on terminal, STAN, and date.
- **Every event has a defined meaning in every state,** so combinations like Cancel during dispensing cannot fall through.
- **No locks on the terminal,** because one thread owns the session.
- **The machine pays amounts greedy would refuse,** using a bounded search over real stock.
- **Hardware vendors are swappable,** and device faults are testable with fakes.
- **PINs never exist in clear** outside secure hardware.
- **Disputes resolve from records,** not investigation.

## 88.11 Limitations

- **A reversal can take hours to land** during a host outage, so a customer may see a debit before the credit.
- **The single-threaded loop must never block,** so every device and network call must be asynchronous.
- **The planner's search is exponential in principle;** it is tiny only because there are few cassettes and a notes cap.
- **Reversal and retraction policies interact with fraud** in ways engineering cannot settle alone.
- **The terminal depends on the host for everything;** no offline withdrawals means no service during a long outage.
- **Partial dispense faults rely on the device's count,** which can itself be wrong; physical reconciliation is the final word.

## 88.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| State pattern | Every event handled in every state | More classes than a switch | Flag combinations fall through, as in Section 88.1 |
| Single-threaded event loop | No locks; deterministic ordering | Handlers must never block | Races between device, network, and timer threads |
| Reverse on timeout | Money never in limbo | Customer must retry | Debits without cash, or double debits on retry |
| Retry with the same STAN | Customer may still get cash | Longer wait during network trouble | Not needed if reversing instead |
| Durable reversal queue | Reversals survive crashes and outages | Local storage and a drain process | Lost reversals become customer disputes |
| Host row locks | No overdraft from concurrent ATMs | Serialises a joint account's withdrawals | Check-then-act overdrafts |
| Bounded search for notes | Pays every payable amount | Slightly more code than greedy | Payable amounts refused as stock runs low |
| Card before cash | Fewer forgotten cards | One more state | Cards left in machines |
| Retracting untaken cash | Notes not left for the next person | Retraction fraud risk | Unattended cash in the slot |

The central trade: **the customer's convenience is given up before the bank's correctness is.** Reversing on timeout and asking the customer to try again is less convenient than retrying silently, and it is the only choice that cannot leave money in an unknown place.

## 88.13 Common Mistakes

- **Treating a timeout as a decline,** with no reversal.
- **Retrying with a new trace number,** creating a second withdrawal.
- **Dispensing before an approval,** or on an approval for a different STAN.
- **Asking the host before checking the machine can pay the amount.**
- **Greedy note selection** with limited cassette stock.
- **Decrementing stock from the plan** instead of the device-confirmed count.
- **Session logic in nested flags** instead of explicit states.
- **Honouring Cancel while money is in motion.**
- **Locks around state accessed from device callback threads,** inviting deadlocks.
- **A reversal kept in memory** and lost on reboot.
- **No tombstone** for a reversal that arrives before the original.
- **Balance check and debit in separate transactions** on the host.
- **Clear PINs or full card numbers in logs.**
- **Journal entries written after the action** they describe.

## 88.14 Interview Questions

1. What are the states of an ATM session, and which events can occur in each?
2. Why use the State pattern rather than a status enum and a switch?
3. The host does not reply within 30 seconds. What does the terminal do, and why?
4. Why must a retry reuse the trace number?
5. A reversal arrives at the host before the withdrawal it reverses. What happens?
6. Two people withdraw from a joint account at two ATMs at the same instant. How is overdraft prevented?
7. Design the note dispensing algorithm. Why does greedy fail?
8. How does the terminal handle concurrency between device callbacks, network replies, and timers?
9. Where is the PIN verified, and where does it exist in clear?
10. The customer presses Cancel while notes are being counted. What happens?
11. How would you reconcile a disputed withdrawal a week later?

## 88.15 Production Best Practices

- **Model the session as explicit states;** default every unexpected event to "ignore and journal".
- **Run the session on one event-loop thread;** other threads only post events.
- **Check the machine can pay an amount before asking the host.**
- **Give every request a trace number, reuse it on retry,** and key the host's record on terminal, trace number, and business date.
- **On timeout, never dispense; always queue a durable reversal.**
- **Retry reversals until acknowledged,** across reboots and outages.
- **Record tombstones for reversals of unseen transactions.**
- **Lock host rows in a fixed order** and do check and debit in one transaction.
- **Use a bounded search for notes,** and decrement stock from device-confirmed counts.
- **Ignore Cancel while money is in motion.**
- **Keep the PIN encrypted end to end;** mask card numbers everywhere.
- **Write the journal before every action** and reconcile journal, cassettes, and host log daily.
- **Put hardware behind adapters** and test fault sequences with fakes.

## 88.16 Summary

An ATM is a state machine with an irreversible physical effect, connected to a ledger over a network that can fail at any moment. Section 88.1's bank got three things wrong and each cost real customers real money: it treated a timeout as a decline, so thousands were debited without cash; it fixed that by retrying under new trace numbers, so hundreds were debited twice; and its flag-based session logic had no path for Cancel during dispensing, so retracted cash was never reversed.

**The protocol rule is simple to state and must be implemented without exception: never dispense without an approval for this exact transaction, and make every request that may have reached the host end in either dispensed cash or a reversal.** A timeout is an unknown outcome, so the terminal neither dispenses nor assumes failure: it writes a reversal to durable storage, tells the customer they have not been charged, and retries the reversal until the host acknowledges it. The trace number ties it together. Retries reuse it, so the host recognises duplicates and replays its original answer; reversals name it, so they undo exactly one transaction; and the host records a tombstone when a reversal overtakes its original, so the late original is declined instead of debiting.

**On the terminal, the State pattern and a single-threaded event loop carry the design.** Each state defines what each event means, with a safe default of ignoring and journalling the unexpected, which is how Cancel during dispensing became a method that returns `this` rather than a missing branch. Device callbacks, network replies, and timers arrive on their own threads but only post events to a queue, so one thread owns all session state and no locks are needed. Hardware sits behind a facade of vendor adapters, the same idea the industry standardised as CEN/XFS, which also makes fault sequences testable with fakes.

**On the host, correctness is idempotency plus atomic check-and-debit.** An insert keyed on terminal, trace number, and business date detects duplicates before anything else happens, and row locks taken in a fixed order make the balance and daily-limit checks and the debit one atomic step, so concurrent withdrawals from a joint account cannot overdraw it. The PIN is verified inside an HSM and never exists in clear outside secure hardware.

Finally, two details separate a working design from a textbook one. Note dispensing with limited cassette stock needs a small backtracking search, because greedy refuses amounts the machine could pay. And a write-ahead journal, compared daily against cassette counts and the host log, turns every dispute into a specific trace number with three independent records, rather than the nine days of manual work in Section 88.1.

## 88.17 Quick Revision Notes

- **Never dispense without an approval for this STAN.**
- **Every request that may have reached the host ends in cash or a reversal.**
- **Timeout = UNKNOWN.** No cash; durable reversal; "you have not been charged".
- **Retries reuse the STAN.** A new STAN is a new withdrawal.
- **Host idempotency key:** terminal id + STAN + business date (STAN wraps).
- **Reversal before original:** write a tombstone; decline the late original.
- **Reversal queue:** on disk before the customer is told; retried until ACK.
- **State pattern:** every state answers every event; default = ignore and journal.
- **One event-loop thread owns the session;** device, network, timer threads only post.
- **Cancel during AwaitingHost or Dispensing is ignored.**
- **Check the machine can pay before asking the host.**
- **Greedy fails with limited stock** (60 from 50s and 20s). Use bounded backtracking.
- **Decrement stock from device-confirmed counts,** not the plan.
- **Host:** lock account then usage (fixed order); check and debit in one transaction.
- **PIN:** encrypted in the PIN pad, verified in the HSM, never in clear.
- **Journal is write-ahead;** reconcile journal vs cassettes vs host log daily.

## 88.18 Mini Quiz

1. Why is a timeout neither a success nor a failure, and what should the terminal do?
2. What exactly went wrong with Section 88.1's "retry on timeout" fix?
3. A reversal reaches the host before the original withdrawal. What must the host do?
4. Why does the terminal run all session logic on a single thread?
5. A machine has only 50s and 20s. Show why greedy fails for 60, and what the planner does instead.
6. Why is the cash planner consulted before the host is contacted?
7. Two withdrawals from a joint account arrive at the host simultaneously. Walk through why the account cannot be overdrawn.

**Answers**

1. Because the terminal cannot tell which of three things happened: the request was lost before reaching the host, the host processed it and the reply was lost, or the request is still queued and will be processed later. In the first case no debit exists; in the other two one exists or will. Calling it a decline is wrong whenever the host debited, which in Section 88.1 was most of the time, and calling it a success is wrong whenever it did not. The terminal therefore takes the one action that is correct in every case: it does not dispense, because there is no approval, and it writes a reversal for that trace number to durable storage and retries it until the host acknowledges. If the host never saw the request, the reversal is a harmless no-op that leaves a tombstone; if it did, the reversal undoes the debit. The customer can be told truthfully that they have not been charged.

2. The retry used a new trace number, so the host saw a second, independent withdrawal rather than a repeat of the first. Whenever the first request had actually been approved and only its reply lost, the host approved the second as well. The customer received cash once, from the second approval, and was debited twice, because nothing ever reversed the first. Retrying is not inherently wrong: a retry carrying the same trace number would have hit the host's idempotency key and received the original answer. The defect was giving a repeated attempt a new identity, which is the general idempotency failure from Chapter 20.

3. It must record that the transaction is reversed even though it has never seen it, by inserting a tombstone row keyed on terminal, trace number, and business date with a status such as REVERSED_UNSEEN, and then acknowledge the reversal. If it merely acknowledged and kept nothing, the delayed original would arrive later, find no record, and be processed as a normal withdrawal, debiting a customer whose terminal has already told them they were not charged and has dispensed nothing. With the tombstone, the original's idempotency insert conflicts, the host replays the recorded outcome as a decline, and no debit happens. The order in which messages arrive no longer matters, which is the property you want from any protocol over an unreliable network.

4. Because events arrive concurrently from several sources: card reader and dispenser callbacks on driver threads, host replies on network threads, and timers on their own threads. If each of those modified the session directly, every access would need locking, and the interleavings are exactly the subtle cases that matter, such as a host reply arriving at the same instant as its timeout. Locks also invite deadlocks when a device callback arrives on a thread holding another lock. With a single event loop, every other thread only posts an event to a queue, and one thread applies events one at a time to the current state. Ordering is deterministic, there is nothing to lock, and a reply that arrives after its timeout is simply an event that the current state ignores and journals.

5. Greedy takes as many of the largest denomination as fit: one 50, leaving 10. No combination of 20s makes 10, so greedy declines, even though three 20s make 60. Greedy cannot undo its first choice. The planner searches instead: it tries the largest count of 50s first, and when the remainder cannot be completed it backs off to one fewer 50, here zero, and tries again with 20s, finding three. Because an ATM has only a few cassettes and a hardware limit on notes per dispense, the search space is tiny and the backtracking costs nothing measurable. The preference for larger notes first is kept, so the common case still uses the fewest notes.

6. Because an approval debits the customer, and an approval the machine cannot honour must then be reversed. If the host were asked first, a request for an amount the cassettes cannot make would be approved, the dispense would be impossible, a reversal would be queued, and the customer would see a debit and a later credit for a transaction that never had a chance of succeeding. Checking locally first rejects such amounts instantly, without network traffic, and lets the screen suggest amounts the machine can pay. It also means the host is only ever asked for withdrawals that will physically complete unless something genuinely fails.

7. Both transactions first insert their own idempotency rows, which do not conflict because they have different trace numbers. Each then takes a row lock on the account with `SELECT ... FOR UPDATE`. Only one can hold it; the other waits. The first checks the available balance, debits, records approval, and commits, releasing the lock. The second then acquires the lock and reads the balance as it is after the first debit, so if the remaining funds are insufficient it declines. Without the lock both would read the same starting balance, both would pass the check, and both would debit, which is check-then-act. Taking the account lock and then the daily-usage lock in the same order on every path means the two transactions can wait for each other but never deadlock.

## 88.19 Hands-on Exercise

**Part 1: the state machine.** Implement the states in Section 88.5.4 with the default "ignore and journal" handler. Write a table-driven test that sends every event to every state and asserts the resulting state. Every cell must be a deliberate answer.

**Part 2: the event loop.** Build `Atm` with a `BlockingQueue` and one consumer thread. Fire a host reply and its timeout at the same instant from two threads, 10,000 times. Assert that each run ends with exactly one of: dispensed, or reversal queued. Never both, never neither.

**Part 3: the fake host.** Build a fake host that can approve, decline, approve and drop the reply, or delay the reply past the timeout. Run 1,000 withdrawals with random behaviour and reconcile: total debited minus total reversed must equal total dispensed.

**Part 4: break it like Section 88.1.** Change the timeout handler to "decline, no reversal" and rerun Part 3. Then change it to "retry with a new STAN". Record the reconciliation gap each time.

**Part 5: the host.** Implement `WithdrawalService` against PostgreSQL. Send the same request twice concurrently and assert one debit. Send a reversal before its original and assert the original is declined. Run 50 concurrent withdrawals against an account that can afford 10 and assert exactly 10 approvals.

**Part 6: the planner.** Implement greedy and the bounded search. Generate random stock levels and amounts, and count how many payable amounts greedy refuses.

**Part 7: device faults.** With a fake `Devices`, script a partial dispense fault (presented 40 of 100) and a retraction. Assert the correct partial and full reversals are queued.

**Part 8: durability.** Kill the process immediately after `ReversalQueue.enqueue` returns, restart, and assert the reversal is sent. Then kill it immediately before, and assert the customer was not told "not charged".

## 88.20 Further Reading

- ISO 8583, *Financial transaction card originated messages*, for message classes, the System Trace Audit Number, and reversal advices.
- The CEN/XFS specifications and the XFS4IoT specification, for the standard ATM device abstraction.
- ISO 9564, *Financial services: Personal Identification Number (PIN) management and security*, for PIN block formats and handling rules.
- The PCI PIN Security Requirements published by the PCI Security Standards Council, for how PINs must be protected end to end.
- *Design Patterns*, Gamma et al., for State, Chain of Responsibility, Adapter, and Facade.
- *Java Concurrency in Practice*, Goetz et al., for thread confinement, the principle behind the single event loop.
- *Designing Data-Intensive Applications*, Martin Kleppmann, chapter 8, for why timeouts cannot distinguish a lost request from a lost reply.
- Chapter 20 of this book for idempotency, Chapter 59 for compensating actions, Chapter 61 for retries and unknown outcomes, Chapter 16 for row locking, Chapter 83 for behavioural patterns, Chapter 84 for Adapter and Facade, and Chapter 121 for the card payment flow at network scale.

---

**Next chapter: Chapter 89, Hotel Booking.** Inventory that is measured in nights rather than units: half-open date ranges, holds that expire, overbooking on purpose rather than by accident, and why you sell room types but assign rooms.
