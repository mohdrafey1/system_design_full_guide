# Chapter 90: Library Management

## 90.1 Problem Statement

A city library network has 14 branches, 410,000 items, and 68,000 active members. Its integrated library system was replaced three years ago by a custom Spring Boot application, and in the last year three problems have reached the city council.

**A hold queue waited five months on a copy that no longer existed.** The catalogue stores one row per physical copy. A search for a popular novel returns 23 results, one per copy, and members place holds on whichever result they click, which is usually the first. In March the first-listed copy was lost. **41 members queued on that one barcode for five months while the other 22 copies circulated freely** to members who happened to click lower down.

**Two copies returned in the same second went to the same member.** The network installed self-service return kiosks. On return, the code finds the first waiting hold for the title and allocates the copy to it. When two copies come back at two branches at the same moment, both transactions read the same first hold, both allocate to it, and **member A receives two "your book is ready" messages for two branches while member B, next in the queue, receives nothing.** The second copy sits on a hold shelf for a week until the pickup window expires. There are 160 such collisions in the first month after the kiosks go live.

**A policy change took three weeks and blocked 2,300 children.** The council votes to stop charging overdue fines on children's accounts. Fine calculation lives in the return controller as a chain of `if` blocks keyed on age and item type, with the blocking threshold checked in a different class. The change takes three weeks to ship, and in that time **2,300 children's accounts cross the fine threshold and are blocked from borrowing**, which is the precise outcome the policy was meant to prevent.

All three are low-level design failures: **a missing distinction between a book and a copy of it, a check-then-act race on a shared queue, and a volatile policy buried in a controller.** This chapter designs the system so that each becomes structurally impossible or a one-class change.

## 90.2 Why This Problem Exists

**"Book" means two different things.** To a member, a book is a title: *this* novel, by this author, in this edition. To the circulation desk, a book is a physical object with a barcode that can be lost, damaged, or in a van between branches. A model with one entity for both forces every feature to pick one meaning, and holds pick the wrong one.

**Holds are a shared queue with concurrent consumers.** Every returned copy of a title is a consumer of that title's hold queue. Returns happen at kiosks, desks, and book drops across many branches, so two consumers taking the head of the queue at once is routine, not rare.

**Circulation policy varies along several axes at once.** Loan periods, renewal limits, loan limits, and fines differ by member type (adult, child, student, staff), by item type (book, DVD, reference, laptop), and sometimes by branch. Policies change by council decision, often with short notice, and the code that applies them is in the busiest path of the system.

**Time is a domain concept with library-specific rules.** Due dates skip closed days, fines may not accrue on days the branch was shut, and "today" depends on the branch's calendar, not the server's clock.

**And items move.** A copy borrowed at one branch can be returned at another and needed at a third, so routing a returned item is a decision with several outcomes, not a status flip.

## 90.3 Real World Analogy

A restaurant waitlist on a busy evening.

**A party waits for "a table for four", not for table 7.** If the host wrote parties against specific tables, a party assigned to table 7 would wait for table 7 even while tables 3 and 12 sat empty. That is Section 90.1's five-month queue. The waitlist is for a kind of table; any suitable table that frees up serves the next party.

**Two tables clear at once.** Two servers each glance at the list, each sees the Garcia party at the top, and each walks a different table over to them. The Garcias are offered two tables and the Patels, next on the list, are offered none. The fix is a rule: **when you take a name off the list, you cross it out before anyone else can read it,** and the second server, finding the top name crossed out, takes the next one. That is `SKIP LOCKED` in Section 90.5.6.

**A called party has ten minutes to come to the stand.** If they do not, they lose their turn and the table goes to the next party. That is the hold pickup window.

**House rules vary by guest.** Members of the restaurant's club can book ahead; walk-ins cannot; children eat free on Sundays. Those rules are written on a card at the host's stand, and when the owner changes one, the host swaps the card. Nobody rebuilds the stand. **That is the policy object in Section 90.5.7.**

## 90.4 Simple Explanation

**A library management system keeps a catalogue of titles, tracks every physical copy, lends copies to members under rules that depend on who they are and what they borrow, queues holds per title, and charges or waives fines according to policy.**

**The distinction that fixes the first failure:**

```
Book      (a TITLE: ISBN, title, authors, subjects)     what members search and hold
BookItem  (a COPY: barcode, branch, status)             what the desk scans and lends

One Book has many BookItems. Search returns Books. Holds attach to Books.
Loans attach to BookItems.
```

**The core entities:**

| Entity | Responsibility |
|---|---|
| `Book` | A catalogue title, identified by ISBN |
| `BookItem` | One physical copy, its location and status |
| `Member` | A borrower, with a member type and standing |
| `Loan` | One copy lent to one member, with a due date |
| `Hold` | A member's place in the queue for a title |
| `Fine` | An amount owed, linked to the loan that caused it |
| `CirculationPolicy` | Loan period, limits, renewals, and fine rules for a member type and item type |
| `PolicyResolver` | Finds the policy that applies to a given member, item, and branch |
| `CheckoutRule` | One reason a checkout might be refused |
| `CirculationService` | Coordinates checkout, return, renewal, and holds |

**And the three design rules:**

```
1. HOLD TITLES, LEND COPIES.
2. TAKING THE HEAD OF A HOLD QUEUE IS ATOMIC:
   lock the hold row, and let concurrent returns SKIP a locked hold.
3. POLICY IS DATA PLUS SMALL OBJECTS, resolved per member type, item
   type, and branch. Changing it never edits circulation code.
```

## 90.5 Technical Deep Dive

### 90.5.1 Clarifying the requirements

| Question | Answer assumed here | Why it matters |
|---|---|---|
| One branch or many? | A network of branches sharing one catalogue | Items move; holds have pickup branches |
| What is lent? | Books, DVDs, audiobooks; reference items are not lent | Item type drives policy |
| Member types? | Adult, child, student, staff | Member type drives policy |
| Who can place holds? | Members in good standing, up to a limit | Hold rules |
| Hold on a title or a copy? | A title (any copy) | The central modelling decision |
| Pickup window? | 7 days once ready | Hold expiry |
| Renewals? | Allowed up to a limit, unless others are waiting | Renewal must consult the hold queue |
| Fines? | Per day overdue, capped, per policy, possibly none | Fine policy must be swappable |
| Closed days? | No fines for days the branch was closed; due dates move off closed days | Needs a calendar |
| Self-service? | Kiosks for checkout and return | Concurrency is real |
| Notifications? | Hold ready, due soon, overdue | Observer and scheduled jobs |

**Non-functional requirements:** modest throughput (a few thousand circulation transactions an hour across the network at peak), strict correctness on hold allocation and loan state, an audit trail for every item movement, and policy changes deployable as configuration within a day.

**Out of scope:** acquisitions and budgets, inter-library loan with other networks, digital lending platforms, and full bibliographic cataloguing standards beyond the fields circulation needs.

### 90.5.2 Finding the entities: titles versus copies

Library science solved this modelling problem long before software did. The **FRBR** model (Functional Requirements for Bibliographic Records, from IFLA, since consolidated into the IFLA Library Reference Model) distinguishes four levels:

```
Work           the abstract creation          "Pride and Prejudice"
Expression     a realisation of it            the original English text; a French translation
Manifestation  a published edition            the 2003 Penguin Classics paperback (one ISBN)
Item           a single physical copy         barcode 31234000456789 at Central Library
```

**A circulation system needs at least two of these:** the manifestation, which members search and hold (`Book`, keyed by ISBN), and the item, which the desk lends (`BookItem`, keyed by barcode). Holding at the work level, "any edition of *Pride and Prejudice*", is a useful extension once the two-level model is right.

| Candidate | Keep? | Reason |
|---|---|---|
| `Book` | Yes | The title members search, hold, and see availability for |
| `BookItem` | Yes | The physical copy with location and status |
| `Author` | As a value on `Book` | Circulation does not need author behaviour |
| `Member` | Yes | Standing, type, home branch |
| `Librarian` subclass of `Member` | **No** | Staff permissions are an authorisation concern (Chapter 66), not a subtype of borrower |
| `Loan` | Yes | The lending fact, with dates and renewals |
| `Hold` | Yes | Queue position and lifecycle |
| `Fine` | Yes | Money owed, auditable |
| `Branch` | Yes | Location, calendar, time zone |
| `Library` god object | **No** | "Library does everything" is the controller from Section 90.1 under a new name |
| `CirculationPolicy` | Yes, value object | Volatile rules as data |
| `CheckoutRule` | Yes, interface | Each refusal reason as its own small class |

**The rejected `Librarian extends Member`** is worth defending in an interview. A librarian who borrows a book is a member like any other; a librarian who waives a fine is exercising a permission. Modelling the second as inheritance means every permission change becomes a class hierarchy change. Chapter 80's guidance applies: inheritance for "is a kind of with the same behaviour", not for "also has some powers".

### 90.5.3 The class design

```mermaid
classDiagram
    class Book {
        +String isbn
        +String title
        +List authors
        +ItemFormat format
    }
    class BookItem {
        +String barcode
        +String isbn
        +String homeBranch
        -String currentBranch
        -ItemStatus status
        -Long reservedForHold
        +checkOutTo(memberId)
        +toHoldShelf(holdId, branch)
        +sendTo(branch)
        +shelve(branch)
    }
    class Member {
        +String id
        +MemberType type
        -MemberStatus status
        +String homeBranch
    }
    class Loan {
        +String barcode
        +String memberId
        +LocalDate issuedOn
        -LocalDate dueOn
        -int renewals
        -LocalDate returnedOn
        +renew(LocalDate)
        +close(LocalDate)
    }
    class Hold {
        +String isbn
        +String memberId
        +String pickupBranch
        -HoldStatus status
        -String itemBarcode
        -LocalDate expiresOn
        +inTransit(barcode)
        +ready(barcode, today, window)
        +fulfil()
        +expire()
    }
    class CirculationPolicy {
        +Period loanPeriod
        +int maxLoans
        +int maxRenewals
        +int maxHolds
        +BigDecimal blockThreshold
        +FinePolicy fines
    }
    class FinePolicy {
        <<interface>>
        +fineFor(Loan, LocalDate, LibraryCalendar) BigDecimal
    }
    class CheckoutRule {
        <<interface>>
        +check(CheckoutContext) Optional
    }
    class CirculationService {
        +checkout(memberId, barcode, branch) Loan
        +checkIn(barcode, branch) ReturnOutcome
        +renew(loanId) Loan
        +placeHold(memberId, isbn, branch) Hold
    }

    Book "1" o-- "many" BookItem
    Member "1" --> "many" Loan
    Member "1" --> "many" Hold
    Loan --> BookItem
    Hold --> Book
    CirculationService --> PolicyResolver
    CirculationService --> CheckoutRule
    PolicyResolver --> CirculationPolicy
    CirculationPolicy --> FinePolicy
    DailyFine ..|> FinePolicy
    NoFines ..|> FinePolicy
```

```
   Book (TITLE, ISBN) 1 ---- * BookItem (COPY, barcode)
     ^                           status: AVAILABLE | ON_LOAN | ON_HOLD_SHELF
     |                                   | IN_TRANSIT | LOST | WITHDRAWN
     | holds attach HERE         ^
     |                           | loans attach HERE
   Hold                        Loan
   (member, pickup branch,     (member, issued, due, renewals, returned)
    WAITING -> IN_TRANSIT
    -> READY -> FULFILLED
    or EXPIRED / CANCELLED)

   CirculationService  (stateless coordinator)
     |-- PolicyResolver --> CirculationPolicy (member type x item format x branch)
     |                          loanPeriod, maxLoans, maxRenewals, maxHolds,
     |                          blockThreshold, FinePolicy (DailyFine | NoFines)
     |-- List<CheckoutRule>     MemberInGoodStanding, UnderLoanLimit,
     |                          FinesBelowThreshold, ItemAvailableToMember
     |-- LibraryCalendar        closed days per branch
     |-- repositories           (Chapter 85)
     '-- events (Observer)      HoldReady, DueSoon, Overdue -> notifications
```

### 90.5.4 Items have a lifecycle, and routing is the interesting part

```mermaid
stateDiagram-v2
    [*] --> AVAILABLE: catalogued
    AVAILABLE --> ON_LOAN: checked out
    AVAILABLE --> ON_HOLD_SHELF: trapped for a hold at this branch
    AVAILABLE --> IN_TRANSIT: trapped for a hold elsewhere
    ON_LOAN --> AVAILABLE: returned, no hold, at home branch
    ON_LOAN --> ON_HOLD_SHELF: returned, next hold picks up here
    ON_LOAN --> IN_TRANSIT: returned, needed elsewhere or not at home
    IN_TRANSIT --> ON_HOLD_SHELF: arrives for a hold
    IN_TRANSIT --> AVAILABLE: arrives home
    ON_HOLD_SHELF --> ON_LOAN: collected by the hold's member
    ON_HOLD_SHELF --> ON_HOLD_SHELF: pickup window expired, next hold here
    ON_HOLD_SHELF --> IN_TRANSIT: expired, next hold elsewhere
    ON_HOLD_SHELF --> AVAILABLE: expired, no more holds
    ON_LOAN --> LOST: declared lost
    LOST --> AVAILABLE: found and returned
    AVAILABLE --> WITHDRAWN: removed from stock
```

```
                 checkout                 return (routing decision)
  AVAILABLE ---------------> ON_LOAN -----------+
     ^  |                                        |
     |  | trapped for a hold                     +--> next hold picks up HERE  -> ON_HOLD_SHELF
     |  v                                        +--> next hold picks up THERE -> IN_TRANSIT
     | ON_HOLD_SHELF / IN_TRANSIT                +--> no hold, not home branch -> IN_TRANSIT
     |                                           +--> no hold, home branch     -> AVAILABLE
     +-- arrives home, or hold expired with nobody else waiting

  ON_LOAN --(overdue N days or reported)--> LOST --(found)--> AVAILABLE
```

```java
public final class BookItem {

    private final String barcode;
    private final String isbn;
    private final String homeBranch;
    private final ItemFormat format;
    private String currentBranch;
    private ItemStatus status;
    private Long reservedForHold;            // set while ON_HOLD_SHELF or IN_TRANSIT for a hold
    private String transitTo;

    public void checkOutTo(String memberId, Long fulfillingHoldId) {
        boolean freeCopy = status == ItemStatus.AVAILABLE && reservedForHold == null;
        boolean ownHold  = status == ItemStatus.ON_HOLD_SHELF
                           && Objects.equals(reservedForHold, fulfillingHoldId);
        if (!freeCopy && !ownHold) throw new ItemNotLendableException(barcode, status);
        status = ItemStatus.ON_LOAN;
        reservedForHold = null;
    }

    public void toHoldShelf(long holdId, String branch) {
        requireIn(EnumSet.of(ItemStatus.ON_LOAN, ItemStatus.AVAILABLE,
                             ItemStatus.IN_TRANSIT, ItemStatus.ON_HOLD_SHELF), "hold shelf");
        status = ItemStatus.ON_HOLD_SHELF;
        reservedForHold = holdId;
        currentBranch = branch;
        transitTo = null;
    }

    public void sendTo(String branch, Long forHold) {
        requireIn(EnumSet.of(ItemStatus.ON_LOAN, ItemStatus.AVAILABLE,
                             ItemStatus.ON_HOLD_SHELF), "transit");
        status = ItemStatus.IN_TRANSIT;
        reservedForHold = forHold;
        transitTo = branch;
    }

    public void shelve(String branch) {
        requireIn(EnumSet.of(ItemStatus.ON_LOAN, ItemStatus.IN_TRANSIT,
                             ItemStatus.ON_HOLD_SHELF, ItemStatus.LOST), "shelve");
        status = ItemStatus.AVAILABLE;
        reservedForHold = null;
        currentBranch = branch;
        transitTo = null;
    }

    private void requireIn(Set<ItemStatus> allowed, String action) {
        if (!allowed.contains(status)) throw new IllegalItemTransitionException(barcode, status, action);
    }

    // accessors omitted
}
```

**The item enforces its own transitions,** as `Ticket` does in Chapter 87 and `Reservation` does in Chapter 89. Lending a copy reserved for someone else's hold is refused by the object itself, whatever the service code above it does.

### 90.5.5 Checkout: rules as small objects

A checkout can be refused for several independent reasons, and the desk needs to see all of them at once: "card expired, and you have 9 of 10 items, and you owe 12.50 against a limit of 10". Each reason is a class.

```java
public record CheckoutContext(Member member, BookItem item, CirculationPolicy policy,
                              int openLoans, BigDecimal finesOwed, Optional<Hold> readyHold,
                              LocalDate today) { }

public interface CheckoutRule {
    Optional<Violation> check(CheckoutContext ctx);
}

@Component
class MemberInGoodStanding implements CheckoutRule {
    public Optional<Violation> check(CheckoutContext c) {
        if (c.member().status() != MemberStatus.ACTIVE)
            return Optional.of(Violation.of("MEMBER_NOT_ACTIVE", "Membership is " + c.member().status()));
        if (c.member().expiresOn().isBefore(c.today()))
            return Optional.of(Violation.of("CARD_EXPIRED", "Card expired " + c.member().expiresOn()));
        return Optional.empty();
    }
}

@Component
class UnderLoanLimit implements CheckoutRule {
    public Optional<Violation> check(CheckoutContext c) {
        return c.openLoans() >= c.policy().maxLoans()
            ? Optional.of(Violation.of("LOAN_LIMIT", c.openLoans() + " of " + c.policy().maxLoans()))
            : Optional.empty();
    }
}

@Component
class FinesBelowThreshold implements CheckoutRule {
    public Optional<Violation> check(CheckoutContext c) {
        return c.finesOwed().compareTo(c.policy().blockThreshold()) >= 0
            ? Optional.of(Violation.of("FINES", "Owes " + c.finesOwed()))
            : Optional.empty();
    }
}

@Component
class ItemAvailableToMember implements CheckoutRule {
    public Optional<Violation> check(CheckoutContext c) {
        BookItem item = c.item();
        if (item.status() == ItemStatus.AVAILABLE && item.reservedForHold() == null) return Optional.empty();
        if (item.status() == ItemStatus.ON_HOLD_SHELF
                && c.readyHold().map(h -> h.id().equals(item.reservedForHold())).orElse(false)) {
            return Optional.empty();
        }
        return Optional.of(Violation.of("ITEM_UNAVAILABLE", "Item is " + item.status()));
    }
}
```

```java
@Service
public class CirculationService {

    private final MemberRepository members;
    private final BookItemRepository items;
    private final LoanRepository loans;
    private final HoldRepository holds;
    private final FineRepository fines;
    private final PolicyResolver policies;
    private final List<CheckoutRule> rules;      // Spring injects every CheckoutRule bean
    private final LibraryCalendar calendar;
    private final ApplicationEventPublisher events;
    private final Clock clock;

    // constructor omitted

    @Transactional
    public Loan checkout(String memberId, String barcode, String branchId) {
        // Lock order everywhere: member, then item, then holds.
        Member member = members.lock(memberId);       // serialises one member's kiosks
        BookItem item = items.lock(barcode);          // serialises one copy
        LocalDate today = calendar.today(branchId, clock);
        CirculationPolicy policy = policies.resolve(member.type(), item.format(), branchId);
        Optional<Hold> readyHold = holds.findReady(memberId, item.isbn());

        CheckoutContext ctx = new CheckoutContext(member, item, policy,
            loans.countOpen(memberId), fines.outstanding(memberId), readyHold, today);

        List<Violation> violations = rules.stream()
            .map(rule -> rule.check(ctx))
            .flatMap(Optional::stream)
            .toList();
        if (!violations.isEmpty()) throw new CheckoutRefusedException(violations);

        item.checkOutTo(memberId, readyHold.map(Hold::id).orElse(null));
        readyHold.ifPresent(Hold::fulfil);

        LocalDate due = calendar.nextOpenDay(branchId, today.plus(policy.loanPeriod()));
        Loan loan = Loan.open(barcode, memberId, branchId, today, due);

        items.save(item);
        readyHold.ifPresent(holds::save);
        return loans.save(loan);                      // unique open loan per barcode backs this up
    }
}
```

**Why lock the member.** A family sharing one card at two self-checkout kiosks can otherwise both pass the "9 of 10 loans" check and end with 11. Locking the member row serialises that member's transactions; it costs nothing because one member rarely does two things at once. **Why lock the item.** Two desks scanning the same barcode (it happens with mislabelled copies) cannot both lend it. A partial unique index on open loans per barcode backs both up in the schema (Section 90.5.10).

**Adding a rule is one class.** "Laptops may only be borrowed by members over 16" is a new `CheckoutRule` bean; the service and every existing rule are untouched. This is Chapter 81's open/closed principle, and the `List<CheckoutRule>` injection is the same registry idea as Chapter 3's `SenderRegistry`.

**Due dates skip closed days.** A three-week loan that would fall due on a public holiday moves to the next open day at the issuing branch. `LibraryCalendar` owns that knowledge, and `today` comes from the branch's calendar and zone rather than the server clock.

### 90.5.6 Holds: a queue per title, consumed atomically

```mermaid
stateDiagram-v2
    [*] --> WAITING: placed on a title
    WAITING --> IN_TRANSIT: copy allocated at another branch
    WAITING --> READY: copy allocated at pickup branch
    IN_TRANSIT --> READY: copy arrives
    READY --> FULFILLED: member checks it out
    READY --> EXPIRED: pickup window passes
    WAITING --> CANCELLED: member cancels
    READY --> CANCELLED: member cancels
```

**Section 90.1's collision, precisely:**

```
t=0   kiosk A returns copy 1        kiosk B returns copy 2
t=1   SELECT first WAITING hold     SELECT first WAITING hold
      -> hold 101 (member A)        -> hold 101 (member A)        <- same row read
t=2   allocate copy 1 to 101        allocate copy 2 to 101        <- both "win"
t=3   member A: two notifications; member B (hold 102): none
```

Check-then-act again, now on a queue. The fix is that **taking the head of the queue locks it, and a concurrent taker skips locked heads**:

```sql
-- The next eligible hold for this title. A concurrent return that
-- reaches this query while hold 101 is locked takes hold 102 instead.
SELECT *
FROM   hold
WHERE  isbn = :isbn
AND    status = 'WAITING'
AND    (not_before IS NULL OR not_before <= :today)   -- member's "suspend until" date
ORDER  BY queued_at, id
LIMIT  1
FOR UPDATE SKIP LOCKED;
```

```
t=1   kiosk A: lock hold 101         kiosk B: 101 locked -> SKIP -> lock hold 102
t=2   copy 1 -> member A             copy 2 -> member B
```

**This is the same `SKIP LOCKED` as Chapter 87's spot claim and Chapter 89's expiry job,** applied to a FIFO queue. One subtlety deserves mention in an interview: if kiosk A's transaction rolls back after kiosk B skipped hold 101, hold 102 was served before 101. **The queue is FIFO in the normal case and slightly unfair only after a failure,** and the next returned copy will go to hold 101. For a library that is the right trade; strict ordering under failure would require serialising all returns of a title, which brings back the waiting that `SKIP LOCKED` removes.

The return path, with routing:

```java
@Transactional
public ReturnOutcome checkIn(String barcode, String branchId) {
    BookItem item = items.lock(barcode);
    LocalDate today = calendar.today(branchId, clock);

    Optional<Loan> open = loans.findOpenByBarcode(barcode);
    if (open.isPresent()) {
        Loan loan = open.get();
        loan.close(today);
        loans.save(loan);
        assessFine(loan, today, branchId);
    }

    // Route the copy. Holds first: a waiting member outranks the shelf.
    Optional<Hold> next = holds.lockNextWaiting(item.isbn(), today);   // SKIP LOCKED
    ReturnOutcome outcome;
    if (next.isPresent()) {
        Hold hold = next.get();
        if (hold.pickupBranch().equals(branchId)) {
            item.toHoldShelf(hold.id(), branchId);
            hold.ready(barcode, today, calendar.openDaysAfter(branchId, today, PICKUP_OPEN_DAYS));
            events.publishEvent(new HoldReady(hold.id(), hold.memberId(), branchId));
            outcome = ReturnOutcome.holdShelf(hold.id());
        } else {
            item.sendTo(hold.pickupBranch(), hold.id());
            hold.inTransit(barcode);
            outcome = ReturnOutcome.transit(hold.pickupBranch());
        }
        holds.save(hold);
    } else if (!item.homeBranch().equals(branchId)) {
        item.sendTo(item.homeBranch(), null);
        outcome = ReturnOutcome.transit(item.homeBranch());
    } else {
        item.shelve(branchId);
        outcome = ReturnOutcome.shelve();
    }
    items.save(item);
    return outcome;                                 // the kiosk prints a routing slip
}
```

**The return path is where hold allocation belongs,** not a background job that scans for available copies. The moment a copy is scanned is the moment someone is physically holding it and can put it on the right trolley; a job that runs later means the copy is shelved and then has to be found again.

**Placing a hold has its own rules,** enforced the same way as checkout rules: the member is in good standing, under the hold limit, does not already have this title on loan, and does not already have an active hold on it.

```sql
-- One active hold per member per title, enforced by the database.
CREATE UNIQUE INDEX one_active_hold_per_member_title
    ON hold (member_id, isbn)
    WHERE status IN ('WAITING', 'IN_TRANSIT', 'READY');
```

**And if a copy is sitting on a shelf when the hold is placed?** The hold is still recorded as `WAITING`, and a daily pick list asks staff at the holding branch to pull that copy and scan it. The scan runs the same allocation as a return, so the hold is satisfied by the normal path rather than by a special case.

**Expired pickups re-enter the routing.** A nightly job finds `READY` holds past their expiry date, marks them `EXPIRED`, and puts each copy through the same routing as a return: to the next waiting hold, in transit, or back to the shelf. One routing method, used by returns, pick lists, and expiries, means the three paths cannot drift apart.

### 90.5.7 Policy: a matrix of data plus small objects

Section 90.1's three-week fine change came from policy written as code in a controller. **Policy here is a value object, chosen by a resolver from a table of rules, and the fine calculation inside it is a strategy.**

```java
public record CirculationPolicy(
        int version,                 // recorded on every fine it produces
        Period loanPeriod,
        int maxLoans,
        int maxRenewals,
        int maxHolds,
        BigDecimal blockThreshold,
        FinePolicy fines) { }

public sealed interface FinePolicy permits FinePolicy.DailyFine, FinePolicy.NoFines {

    BigDecimal fineFor(Loan loan, LocalDate returnedOn, LibraryCalendar calendar);

    /** perDay for each OPEN day late, capped; nothing if returned within grace days. */
    record DailyFine(BigDecimal perDay, BigDecimal cap, int graceDays) implements FinePolicy {
        @Override
        public BigDecimal fineFor(Loan loan, LocalDate returnedOn, LibraryCalendar calendar) {
            if (!returnedOn.isAfter(loan.dueOn())) return BigDecimal.ZERO;
            // Days the issuing branch was closed do not count against the member.
            long lateOpenDays = calendar.openDaysBetween(loan.branchId(), loan.dueOn(), returnedOn);
            if (lateOpenDays <= graceDays) return BigDecimal.ZERO;
            return perDay.multiply(BigDecimal.valueOf(lateOpenDays)).min(cap);
        }
    }

    /** The children's policy from Section 90.1, as one line of configuration. */
    record NoFines() implements FinePolicy {
        @Override
        public BigDecimal fineFor(Loan loan, LocalDate returnedOn, LibraryCalendar calendar) {
            return BigDecimal.ZERO;
        }
    }
}
```

**The resolver picks the most specific matching rule,** falling back through wildcards. The shape is a matrix of member type, item format, and branch, which is how established library systems express circulation rules.

```java
@Component
public class PolicyResolver {

    public static final String ANY = "*";

    private record Key(String branch, String memberType, String format) { }

    private final Map<Key, CirculationPolicy> rules;   // loaded from the circulation_rule table

    public PolicyResolver(CirculationRuleRepository repo) {
        this.rules = repo.findAll().stream().collect(Collectors.toUnmodifiableMap(
            r -> new Key(r.branch(), r.memberType(), r.format()), CirculationRule::toPolicy));
        if (!rules.containsKey(new Key(ANY, ANY, ANY))) {
            throw new IllegalStateException("A default circulation rule (*, *, *) is required");
        }
    }

    public CirculationPolicy resolve(MemberType memberType, ItemFormat format, String branch) {
        String m = memberType.name(), f = format.name();
        // Most specific first. The first match wins.
        List<Key> candidates = List.of(
            new Key(branch, m, f), new Key(branch, m, ANY), new Key(branch, ANY, f),
            new Key(ANY, m, f),    new Key(ANY, m, ANY),    new Key(ANY, ANY, f),
            new Key(ANY, ANY, ANY));
        return candidates.stream()
            .map(rules::get)
            .filter(Objects::nonNull)
            .findFirst()
            .orElseThrow();                              // unreachable: default checked at startup
    }
}
```

```
circulation_rule
 branch  member_type  format   loan  max_loans  renewals  fine_type  per_day  cap    block
 *       *            *        21d   10         2         DAILY      0.25     5.00   10.00
 *       CHILD        *        21d   10         2         NONE       -        -      -
 *       *            DVD      7d    5          1         DAILY      1.00     10.00  10.00
 *       STAFF        *        42d   30         5         NONE       -        -      -
 CENTRAL *            LAPTOP   1d    1          0         DAILY      5.00     50.00  0.01
```

**Section 90.1's change is now one row:** `(*, CHILD, *)` with `fine_type = NONE`. No code changes, no deployment, and because `blockThreshold` comes from the same row, the blocking rule and the fine rule can no longer disagree, which is what stranded 2,300 children in the original system.

**A cache of rules must refresh when the table changes.** The resolver above loads at startup for clarity; in production, reload on a change event or on a short interval, and make the policy version that applied to each fine part of the fine record, so a later dispute can be answered with the rule that was in force at the time.

### 90.5.8 Renewals and fines

```java
@Transactional
public Loan renew(long loanId, String branchId) {
    Loan loan = loans.lock(loanId);
    Member member = members.get(loan.memberId());
    BookItem item = items.get(loan.barcode());
    CirculationPolicy policy = policies.resolve(member.type(), item.format(), loan.branchId());
    LocalDate today = calendar.today(branchId, clock);

    if (loan.renewals() >= policy.maxRenewals()) throw new RenewalRefusedException("RENEWAL_LIMIT");
    // Others waiting and no free copy to serve them: this copy must come back.
    if (holds.countWaiting(item.isbn()) > items.countUnreservedAvailable(item.isbn())) {
        throw new RenewalRefusedException("ON_HOLD_FOR_OTHERS");
    }
    if (today.isAfter(loan.dueOn())) assessFine(loan, today, branchId);   // charge lateness so far

    LocalDate newDue = calendar.nextOpenDay(loan.branchId(), today.plus(policy.loanPeriod()));
    loan.renew(newDue);
    return loans.save(loan);
}

private void assessFine(Loan loan, LocalDate asOf, String branchId) {
    Member member = members.get(loan.memberId());
    BookItem item = items.get(loan.barcode());
    CirculationPolicy policy = policies.resolve(member.type(), item.format(), loan.branchId());
    BigDecimal amount = policy.fines().fineFor(loan, asOf, calendar);
    if (amount.signum() > 0) {
        fines.save(Fine.overdue(loan.memberId(), loan.id(), amount, policy.version()));
    }
}
```

**Renewal must consult the hold queue,** or popular titles never come back: the member at the front of a 40-person queue waits while the borrower renews three times. The rule refuses renewal only when the waiting holds outnumber the copies free to serve them, so a title with ten copies on the shelf and one hold can still be renewed.

**Fines are records, not computed on demand.** Each `Fine` stores its amount, the loan that caused it, and the policy version that produced it. Payments and waivers are further records against it. A member's balance is the sum of those records, which makes the fine history auditable and makes a waiver a staff action with an author, not an edit to a number.

**Lost items** follow the same shape. A loan overdue by a configured number of days marks the item `LOST` and records a replacement charge; if the copy turns up, the return path shelves it, and the policy decides whether the replacement charge is refunded.

### 90.5.9 Notifications and the catalogue

**Notifications are Observers** (Chapter 83) of circulation events, and they must fire only for committed changes.

```java
@Component
public class MemberNotifications {

    private final NotificationClient notify;          // Chapter 122's notification service

    public MemberNotifications(NotificationClient notify) { this.notify = notify; }

    // AFTER_COMMIT: if the return transaction rolls back, nobody is told
    // their book is ready. Section 90.1's duplicate messages partly came
    // from notifying inside transactions that later failed.
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void on(HoldReady e) {
        notify.send(e.memberId(), "HOLD_READY", Map.of("branch", e.branchId()));
    }
}

@Component
public class DueDateReminders {

    private final LoanRepository loans;
    private final NotificationClient notify;
    private final Clock clock;

    // constructor omitted

    @Scheduled(cron = "0 0 8 * * *")
    public void remindDueSoon() {
        LocalDate inTwoDays = LocalDate.now(clock).plusDays(2);
        loans.findOpenDueOn(inTwoDays).forEach(l ->
            notify.send(l.memberId(), "DUE_SOON", Map.of("barcode", l.barcode(), "due", inTwoDays)));
    }
}
```

**The catalogue search returns titles, with availability derived from copies.** At LLD scale an in-memory inverted index shows the idea; at network scale the catalogue belongs in a search engine (Chapter 120) fed by change events.

```java
public final class CatalogueIndex {

    private final ConcurrentMap<String, Set<String>> isbnsByToken = new ConcurrentHashMap<>();

    public void index(Book book) {
        tokens(book.title() + " " + String.join(" ", book.authors()) + " " + String.join(" ", book.subjects()))
            .forEach(t -> isbnsByToken.computeIfAbsent(t, k -> ConcurrentHashMap.newKeySet()).add(book.isbn()));
    }

    /** ISBNs matching every token in the query (AND semantics). */
    public Set<String> search(String query) {
        List<String> terms = tokens(query).toList();
        if (terms.isEmpty()) return Set.of();
        Set<String> result = new HashSet<>(isbnsByToken.getOrDefault(terms.get(0), Set.of()));
        for (String t : terms.subList(1, terms.size())) {
            result.retainAll(isbnsByToken.getOrDefault(t, Set.of()));
        }
        return result;
    }

    private static Stream<String> tokens(String text) {
        return Arrays.stream(text.toLowerCase(Locale.ROOT).split("[^\\p{L}\\p{N}]+"))
                     .filter(s -> s.length() > 1);
    }
}
```

**One search result per title, never one per copy.** The result shows "3 of 23 copies available, 41 holds", computed from `book_item` and `hold`, and the hold button attaches to the title. That single change is the fix for Section 90.1's five-month queue.

### 90.5.10 Persistence

```sql
CREATE TABLE book (
    isbn        text PRIMARY KEY,
    title       text   NOT NULL,
    authors     text[] NOT NULL,
    subjects    text[] NOT NULL DEFAULT '{}',
    format      text   NOT NULL                     -- BOOK | DVD | AUDIOBOOK | LAPTOP
);

CREATE TABLE book_item (
    barcode           text PRIMARY KEY,
    isbn              text NOT NULL REFERENCES book(isbn),
    home_branch       text NOT NULL,
    current_branch    text NOT NULL,
    status            text NOT NULL,                -- AVAILABLE | ON_LOAN | ON_HOLD_SHELF | IN_TRANSIT | LOST | WITHDRAWN
    reserved_for_hold bigint,
    transit_to        text,
    version           bigint NOT NULL DEFAULT 0
);
CREATE INDEX book_item_isbn ON book_item (isbn, status);

CREATE TABLE loan (
    id          bigserial PRIMARY KEY,
    barcode     text NOT NULL REFERENCES book_item(barcode),
    member_id   text NOT NULL,
    branch_id   text NOT NULL,
    issued_on   date NOT NULL,
    due_on      date NOT NULL,
    renewals    int  NOT NULL DEFAULT 0,
    returned_on date
);
-- A copy can be on at most one open loan, whatever the code does.
CREATE UNIQUE INDEX one_open_loan_per_item ON loan (barcode) WHERE returned_on IS NULL;
CREATE INDEX loan_member_open ON loan (member_id) WHERE returned_on IS NULL;

CREATE TABLE hold (
    id            bigserial PRIMARY KEY,
    isbn          text        NOT NULL REFERENCES book(isbn),
    member_id     text        NOT NULL,
    pickup_branch text        NOT NULL,
    status        text        NOT NULL,             -- WAITING | IN_TRANSIT | READY | FULFILLED | EXPIRED | CANCELLED
    queued_at     timestamptz NOT NULL,
    not_before    date,                             -- member-suspended holds
    item_barcode  text,
    ready_on      date,
    expires_on    date
);
CREATE INDEX hold_queue ON hold (isbn, queued_at, id) WHERE status = 'WAITING';
CREATE UNIQUE INDEX one_active_hold_per_member_title
    ON hold (member_id, isbn) WHERE status IN ('WAITING', 'IN_TRANSIT', 'READY');

CREATE TABLE fine (
    id             bigserial PRIMARY KEY,
    member_id      text          NOT NULL,
    loan_id        bigint        REFERENCES loan(id),
    kind           text          NOT NULL,          -- OVERDUE | LOST | DAMAGE
    amount         numeric(10,2) NOT NULL,
    policy_version int           NOT NULL,
    created_on     date          NOT NULL
);
CREATE TABLE fine_adjustment (
    id        bigserial PRIMARY KEY,
    fine_id   bigint        NOT NULL REFERENCES fine(id),
    kind      text          NOT NULL,               -- PAYMENT | WAIVER
    amount    numeric(10,2) NOT NULL,
    staff_id  text,
    at        timestamptz   NOT NULL
);
```

**The partial indexes do three jobs.** `hold_queue` contains only waiting holds, so the head-of-queue query stays fast however long the history grows. `one_open_loan_per_item` and `one_active_hold_per_member_title` turn two business rules into constraints the database enforces, which is Chapter 87's lesson: the check in Java is the fast path and the friendly error; the constraint is the guarantee.

## 90.6 Architecture Diagram

```mermaid
graph TB
    K[Self-service kiosks] --> CS[CirculationService<br/>stateless coordinator]
    D[Staff desks] --> CS
    W[Member website and app] --> CS
    W --> SR[Catalogue search<br/>one result per TITLE<br/>availability derived from copies]

    CS --> PR[PolicyResolver<br/>branch x member type x format<br/>most specific wins]
    PR --> RT[(circulation_rule table)]
    CS --> RL[CheckoutRules<br/>one class per refusal reason]
    CS --> CAL[LibraryCalendar<br/>open days per branch]
    CS --> DB[(PostgreSQL<br/>book, book_item, loan, hold, fine<br/>partial unique indexes)]
    CS -->|return: next hold<br/>FOR UPDATE SKIP LOCKED| DB
    CS -.AFTER_COMMIT events.-> N[Notifications<br/>hold ready, due soon, overdue]
    J[Nightly jobs<br/>expire pickups, declare lost,<br/>pick lists] --> CS
```

```
   kiosks        staff desks        website / app
      \              |                /     \
       v             v               v       v
   +-------------------------------------+   catalogue search
   | CirculationService (stateless)      |   (titles; "3 of 23 available,
   |  checkout: lock member, item;       |    41 holds"; hold on the TITLE)
   |            run every CheckoutRule   |
   |  return:   close loan, assess fine, |
   |            lock next WAITING hold   |
   |            FOR UPDATE SKIP LOCKED,  |
   |            route: hold shelf |      |
   |            transit | shelf          |
   |  renew:    limit + hold queue check |
   +-------------------------------------+
       |            |             |              :
       v            v             v              : AFTER_COMMIT
  PolicyResolver  LibraryCalendar  PostgreSQL    v
  (rule matrix,   (closed days,    book, book_item,   notifications
   * wildcards,    due-date        loan (1 open per    (hold ready, due soon,
   most specific)  shifting)       item), hold (1      overdue)
                                   active per member
                                   per title), fine

   nightly: expire READY holds -> same routing as a return; declare LOST; pick lists
```

## 90.7 Request Flow

```mermaid
sequenceDiagram
    participant KA as Kiosk A (Central)
    participant KB as Kiosk B (Riverside)
    participant S as CirculationService
    participant DB as PostgreSQL
    participant N as Notifications

    KA->>S: return copy 1 of ISBN X
    KB->>S: return copy 2 of ISBN X
    S->>DB: A: lock item 1, close loan, fine 0.75
    S->>DB: B: lock item 2, close loan, no fine
    S->>DB: A: next WAITING hold for X FOR UPDATE SKIP LOCKED
    DB-->>S: A: hold 101 (member M1, pickup Central)
    S->>DB: B: next WAITING hold for X FOR UPDATE SKIP LOCKED
    DB-->>S: B: 101 locked, skipped: hold 102 (member M2, pickup Central)
    S->>DB: A: item 1 ON_HOLD_SHELF for 101, hold READY, expires in 7 open days
    S->>DB: B: item 2 IN_TRANSIT to Central for 102
    DB-->>S: commit A
    S-->>KA: slip: HOLD SHELF, M1
    S-->>N: AFTER_COMMIT HoldReady(M1, Central)
    DB-->>S: commit B
    S-->>KB: slip: TRANSIT to Central

    Note over KB,S: two days later, item 2 arrives at Central and is scanned
    S->>DB: item 2 ON_HOLD_SHELF, hold 102 READY
    S-->>N: HoldReady(M2, Central)
```

1. **Each return locks its own item,** then closes the loan and assesses a fine under the resolved policy.
2. **Each return takes the next waiting hold with `SKIP LOCKED`,** so two simultaneous returns serve two different members.
3. **Routing depends on where the copy is and where the hold wants it,** and the kiosk prints the result so the copy goes on the right trolley.
4. **Notifications fire after commit,** so a rolled-back return tells nobody anything.
5. **Arrival of a transit item runs the same routing,** so a hold can be satisfied by a return, an arrival, a pick list, or an expiry through one code path.

## 90.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| `Book` and `BookItem` | Title versus copy | Holds on a specific copy wait forever | Holds attach to titles |
| Catalogue search | Discovery | One result per copy | Results per title, availability derived |
| Hold queue | Waiting members per title | Two returns allocate to one hold | `FOR UPDATE SKIP LOCKED` on the head |
| Routing on return | Where the copy goes | Allocation by a later batch; copy shelved then lost track of | Decide at the scan, print a slip |
| `BookItem` transitions | Item lifecycle | Lending a copy reserved for someone else | Guarded inside the entity |
| `CheckoutRule` list | Refusal reasons | One giant `if`; only the first reason shown | One class per rule; all violations reported |
| Member lock | Per-member limits | Two kiosks exceed the loan limit | Lock member row first |
| Open-loan index | One loan per copy | Two desks lend one copy | Partial unique index |
| `PolicyResolver` | Rule selection | Policy in code; fine and block rules disagree | Rule table, most specific wins, one row per policy |
| `FinePolicy` | Fines | Hard-coded; closed days charged | Sealed strategies; calendar-aware |
| `LibraryCalendar` | Open days and "today" | Due on a holiday; server clock used | Branch calendar and zone |
| Renewal check | Return of popular titles | Endless renewals while others wait | Refuse when holds exceed free copies |
| Fine records | Money owed | Edited balances, no audit | Immutable fines plus adjustments |
| Notifications | Member messages | Sent for rolled-back changes | `AFTER_COMMIT` listeners |

## 90.9 Production Example

**Koha**, the open-source integrated library system first released in New Zealand in 2000 and now used by libraries worldwide, expresses circulation policy as a matrix of rules by library, patron category, and item type, with defaults that apply when no specific rule matches. Section 90.5.7's resolver is that shape in miniature, and it exists for the same reason: policy changes often and by committee, so it must be data that staff can edit, not code that developers must ship.

**Evergreen**, another open-source library system, was built by the Georgia Public Library Service for PINES, a statewide consortium in which a member of one library can place holds on copies held by many others. Its design treats hold targeting across a large network of branches, transits, and pickup locations as a central concern, which is Section 90.5.6 at the scale of a whole state.

**FRBR and its successor, the IFLA Library Reference Model,** are the library world's published answer to Section 90.1's first failure. They separate the abstract work from its editions and from individual copies precisely so that discovery and requests can operate at the right level, and library catalogues built on them group copies under titles rather than listing each barcode.

**Fine-free policies** show why fine calculation must be swappable. In 2019 the American Library Association adopted a resolution describing monetary library fines as a form of social inequity, and a number of large public library systems, Chicago Public Library among them, eliminated overdue fines. A system where that decision is one row in a rules table can follow such a change in a day. Section 90.1's system took three weeks and blocked thousands of children in the meantime.

## 90.10 Advantages

- **Holds are served by any copy,** so queues move as fast as the collection allows.
- **Simultaneous returns serve different members,** with no lock waits between them.
- **Policy changes are data changes,** deployable the same day.
- **Fine and blocking rules come from one row,** so they cannot disagree.
- **Every refusal reason is shown at once,** and each is a small, testable class.
- **Items cannot enter invalid states,** and copies cannot be double-lent.
- **Fines are auditable records** with the policy version that produced them.
- **One routing method** serves returns, arrivals, pick lists, and expiries.

## 90.11 Limitations

- **`SKIP LOCKED` is FIFO only in the absence of failures;** a rolled-back return lets a later hold jump ahead.
- **A rules matrix can grow hard to reason about,** with many overlapping wildcard rows.
- **Title-level holds ignore edition preferences** unless work-level grouping is added.
- **Pick lists depend on staff** finding copies that the system believes are on the shelf.
- **Notifications after commit can still fail to send,** so a hold can be ready without the member knowing until a retry succeeds.
- **The in-memory catalogue index does not scale** to a large network; a search engine is needed.

## 90.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Title and copy as separate entities | Holds served by any copy; search per title | Two entities everywhere | Queues stuck on one copy |
| `SKIP LOCKED` on the hold queue | Concurrent returns serve different holds | FIFO bent after a rollback | Collisions, or returns serialised per title |
| Allocate at return time | Copy routed while in hand | Return path does more work | Copies shelved and then searched for |
| Rules as classes | Open for new rules; all reasons shown | More classes than one method | One `if` chain every change touches |
| Policy as a data matrix | Same-day policy changes | Matrix needs governance | Code releases for council decisions |
| Sealed `FinePolicy` | Compiler knows every fine type | New fine types need code | Arbitrary scripts in configuration |
| Lock the member on checkout | Loan limits hold across kiosks | Serialises one member's actions | Limits exceeded by shared cards |
| Fines as records | Auditable, explainable | More rows than a balance column | Unexplained edited balances |
| `AFTER_COMMIT` notifications | No messages for rolled-back changes | A sent message can still be lost | Members told about holds that never happened |

The central trade: **the model is slightly larger so the behaviour can be simpler.** Two entities where one seemed enough, a rules table where an `if` seemed enough, and fine records where a number seemed enough, and in return each failure in Section 90.1 has nowhere to happen.

## 90.13 Common Mistakes

- **One entity for title and copy,** so holds attach to barcodes.
- **Search results per copy.**
- **Reading the head of the hold queue without locking it.**
- **Plain `FOR UPDATE` on the queue head,** serialising every return of a popular title.
- **Allocating holds in a batch job** instead of at the scan.
- **Policy as `if` blocks in a controller,** with the block threshold in another class.
- **Fines computed on the fly** with no record of the policy that produced them.
- **Charging fines for days the branch was closed;** due dates on holidays.
- **The server clock as "today"** instead of the branch calendar.
- **Renewals that ignore the hold queue.**
- **Notifying inside the transaction,** before it commits.
- **A `Librarian extends Member` hierarchy** for what is really authorisation.
- **No unique constraint on open loans per copy.**

## 90.14 Interview Questions

1. What is the difference between a `Book` and a `BookItem`, and which one does a hold attach to?
2. Two copies of the same title are returned at two branches in the same second. Walk through your design.
3. Why `SKIP LOCKED` rather than plain `FOR UPDATE` for the hold queue? What does it cost?
4. Where should hold allocation happen: on return, or in a background job?
5. How do you model circulation policies that vary by member type, item type, and branch?
6. The council abolishes fines for children tomorrow. What changes in your system?
7. How do you prevent a shared family card from exceeding the loan limit at two kiosks?
8. When should a renewal be refused?
9. How are fines calculated, and how do you handle days the library was closed?
10. How do you ensure members are not told a hold is ready when the transaction failed?
11. Should `Librarian` extend `Member`?
12. How would you support holds on "any edition" of a work?

## 90.15 Production Best Practices

- **Separate titles from copies;** search and hold titles, lend copies.
- **Take the head of a hold queue with `FOR UPDATE SKIP LOCKED`.**
- **Allocate holds at the moment a copy is scanned,** and print routing slips.
- **Use one routing method** for returns, arrivals, pick lists, and expiries.
- **Guard item and hold transitions inside the entities.**
- **Express each checkout refusal reason as its own rule** and report all of them.
- **Lock in a fixed order:** member, then item, then holds.
- **Keep policy in a rules table** with wildcard defaults and a mandatory catch-all row.
- **Derive fines and blocking thresholds from the same policy.**
- **Record fines and adjustments immutably,** with the policy version.
- **Use a branch calendar** for today, due dates, and chargeable days.
- **Refuse renewals when holds exceed free copies.**
- **Send notifications after commit,** with retries in the notification service.
- **Back business rules with partial unique indexes.**

## 90.16 Summary

A library management system keeps a catalogue of titles, tracks every physical copy, lends copies under rules that depend on the member and the item, queues holds per title, and charges or waives fines by policy. Section 90.1's network made three design mistakes: it modelled title and copy as one entity, so 41 members waited five months on a lost barcode; it read the head of a hold queue without locking it, so simultaneous returns allocated two copies to one member and none to the next; and it buried fine policy in a controller, so a one-sentence council decision took three weeks and blocked 2,300 children.

**The modelling fix is the oldest idea in the domain.** Library cataloguing has long distinguished the work, its editions, and individual copies, and a circulation system needs at least two of those levels: `Book`, the title members search for and hold, and `BookItem`, the copy the desk scans and lends. Search returns one result per title with availability derived from its copies, and a hold on a title is satisfied by whichever copy comes back first. A hold can no longer wait on a copy that does not exist.

**The concurrency fix is the same `SKIP LOCKED` that served the parking lot and the hotel,** applied to a queue. A return locks the head of the title's waiting holds; a simultaneous return finds that row locked, skips it, and takes the next. Two returns serve two members without either waiting. The cost is that ordering bends slightly if a transaction rolls back after another has skipped past it, which is the right trade for a library. Allocation happens at the moment of the scan, through one routing method shared by returns, transit arrivals, pick lists, and expired pickups, and items and holds guard their own transitions so that a copy reserved for one member cannot be lent to another.

**The policy fix is to make policy data.** A circulation policy is a value object resolved from a matrix of branch, member type, and item format, most specific row first, with a mandatory default. The fine calculation inside it is a sealed strategy, `DailyFine` or `NoFines`, aware of the branch calendar so closed days are never charged. The blocking threshold lives in the same row as the fine rule, so the two cannot disagree, and the children's fine-free policy becomes one row. Checkout refusal reasons are separate rule classes that each answer one question, so a new rule is a new class and the desk sees every reason at once.

Finally, the supporting details keep the design honest: members and items are locked in a fixed order so shared cards cannot exceed limits, partial unique indexes enforce one open loan per copy and one active hold per member per title, fines are immutable records carrying the policy version, renewals are refused only when waiting holds outnumber free copies, and notifications fire after commit so nobody is told about a hold that never happened.

## 90.17 Quick Revision Notes

- **`Book` = title (ISBN). `BookItem` = copy (barcode).** Hold titles, lend copies.
- **FRBR / IFLA LRM:** work, expression, manifestation, item. Circulation needs manifestation and item.
- **Search returns titles,** with availability derived from copies.
- **Hold queue head: `FOR UPDATE SKIP LOCKED`.** Concurrent returns serve different holds.
- **FIFO bends only after a rollback.** Acceptable.
- **Allocate at the scan,** print a routing slip: hold shelf, transit, or shelf.
- **One routing method** for returns, arrivals, pick lists, expiries.
- **Item states:** AVAILABLE, ON_LOAN, ON_HOLD_SHELF, IN_TRANSIT, LOST, WITHDRAWN. Guarded in `BookItem`.
- **Hold states:** WAITING, IN_TRANSIT, READY, FULFILLED, EXPIRED, CANCELLED.
- **Checkout rules:** one class each; report every violation.
- **Lock order:** member, item, holds.
- **Policy = rules table:** branch x member type x format, most specific wins, `(*, *, *)` required.
- **`FinePolicy` sealed:** `DailyFine` (open days only, grace, cap) or `NoFines`.
- **Fine and block threshold from the same row.**
- **Fines are records** with policy version; payments and waivers are adjustments.
- **Renew only if** under the limit and holds do not exceed free copies.
- **Notifications `AFTER_COMMIT`.**
- **Partial unique indexes:** one open loan per copy; one active hold per member per title.

## 90.18 Mini Quiz

1. Why did holds on a specific copy cause a five-month wait, and what model prevents it?
2. Two copies are returned at once. Why do both get allocated to the same hold without `SKIP LOCKED`, and what does `SKIP LOCKED` change?
3. What is the cost of using `SKIP LOCKED` on a FIFO hold queue?
4. Why is hold allocation done at return time rather than by a periodic job?
5. How does the policy design turn "no fines for children" into a one-row change?
6. Why lock the member row during checkout?
7. Why should notifications use `AFTER_COMMIT` listeners?

**Answers**

1. Because each hold was attached to one barcode, so it could only be satisfied by that physical copy. When the copy was lost, nothing would ever return it, and the queue behind it could not move, while 22 other copies of the same title circulated to members who happened to click on them. Members never wanted a particular copy; they wanted the title. Separating `Book`, the title identified by ISBN, from `BookItem`, the physical copy identified by barcode, lets holds attach to the title and be satisfied by whichever copy is returned next. Search returns one result per title with availability derived from its copies, so members cannot place copy-level holds by accident.

2. Without a lock, each return's transaction reads the first waiting hold, and both reads happen before either transaction writes, so both see the same hold. Each then allocates its copy to that hold and commits, and neither notices the other because they wrote different item rows. The first member gets two copies and the next member gets none, which is check-then-act on a shared queue. With `FOR UPDATE SKIP LOCKED`, the first transaction locks the hold row it reads; the second, reaching the same row, skips it because it is locked and takes the next waiting hold. Each copy is allocated to a different member, and neither transaction waits for the other.

3. Ordering becomes strict only in the absence of failures. If the first transaction locks the head hold and the second skips it to take the next one, and then the first transaction rolls back, the head hold returns to waiting having been passed over by a later one. It will be served by the next returned copy, so the delay is usually short, but strict FIFO was briefly violated. Strict ordering under all failures would require every return of a title to wait for the previous one to commit, using plain `FOR UPDATE`, which serialises returns of popular titles and reintroduces the waiting that `SKIP LOCKED` was chosen to remove. For a library, slight unfairness after rare failures is a much better trade than queues of kiosks waiting on each other.

4. Because the moment of return is when a person is physically holding the copy and can act on the decision immediately: put it on the hold shelf, put it in a transit crate for another branch, or reshelve it. If allocation happened later in a batch job, the copy would be reshelved first, and someone would then have to find it again to fulfil the hold, adding a day or more and a chance of the copy being borrowed by a walk-in in the meantime. Allocating at the scan also keeps one routing method responsible for every case, which the system reuses for transit arrivals, pick-list scans, and expired pickups so those paths cannot drift apart.

5. Circulation policy is a value object selected by a resolver from a rules table keyed by branch, member type, and item format, with wildcards and a most-specific-wins order. The fine calculation inside the policy is a sealed strategy, either `DailyFine` with its rate, cap, and grace days, or `NoFines`. Adding a row for any branch, member type `CHILD`, and any format, with fine type `NONE`, makes every children's loan resolve to `NoFines` without any code change. Because the blocking threshold is a field of the same policy row, the rule that blocks borrowing and the rule that charges fines are changed together and cannot disagree, which is exactly what left 2,300 children blocked in Section 90.1.

6. Because loan limits are checked by counting the member's open loans, and two concurrent checkouts for the same member, such as a family sharing one card at two kiosks, can both count nine of ten and both proceed, leaving eleven loans. Locking the member row at the start of checkout serialises transactions for that member, so the second sees the first's loan in its count. The cost is negligible because one member rarely performs two transactions at the same instant. Taking the member lock before the item lock on every path, and the hold lock after both, keeps the lock order consistent so these transactions cannot deadlock with returns.

7. Because an event published inside a transaction can be delivered before the transaction commits, and the transaction can still roll back. A return that allocates a copy to a hold, sends "your book is ready", and then fails on a later statement leaves a member travelling to a branch for a book that is not on the shelf. `@TransactionalEventListener(phase = AFTER_COMMIT)` delivers the event only once the change is durable, so every notification describes something that actually happened. The remaining risk is the opposite one, a committed change whose notification fails to send, which the notification service handles with retries (Chapter 122), and which is far less harmful than a false notification.

## 90.19 Hands-on Exercise

**Part 1: the model.** Implement `Book`, `BookItem`, `Loan`, and `Hold` with guarded transitions. Write a test for every invalid transition, including lending a copy reserved for another member's hold.

**Part 2: reproduce the collision.** Implement return allocation that reads the first waiting hold without locking. Return 10 copies of one title concurrently against 10 waiting holds and count members who received more than one copy. Switch to `FOR UPDATE SKIP LOCKED` and confirm each hold receives exactly one copy.

**Part 3: measure the alternative.** Use plain `FOR UPDATE` instead and measure the time for 50 concurrent returns of one popular title. Compare with `SKIP LOCKED`.

**Part 4: the rollback case.** Force the first of two concurrent returns to roll back after the second has skipped its hold. Confirm the skipped hold is served by the next return, and write down how long it waited.

**Part 5: policy as data.** Build `PolicyResolver` from a table. Add a fine-free children's rule and a one-day laptop rule at one branch, and verify the most specific rule wins in each combination. Record how many Java files changed. The target is zero.

**Part 6: calendars.** Implement `LibraryCalendar` with closed days per branch. Test a loan due on a public holiday, a return after a closed weekend, and a return within the grace period.

**Part 7: renewals.** Test renewal refusal with three copies and two holds (allowed when a free copy exists) and with three copies all on loan and four holds (refused).

**Part 8: notifications.** Publish `HoldReady` from a return that throws after allocation. Confirm that with a plain `@EventListener` the notification is sent, and with `AFTER_COMMIT` it is not.

## 90.20 Further Reading

- IFLA, *Functional Requirements for Bibliographic Records* and the *IFLA Library Reference Model*, for the work, expression, manifestation, and item distinction.
- The Koha documentation on circulation and fine rules, for policy as a matrix of library, patron category, and item type.
- The Evergreen ILS documentation on holds and transits, for hold targeting across a large consortium.
- The MARC 21 Format for Bibliographic Data, Library of Congress, for how catalogue records are structured in practice.
- The PostgreSQL documentation on `SELECT ... FOR UPDATE SKIP LOCKED` and partial indexes.
- The Spring Framework documentation on `@TransactionalEventListener`, for publishing events after commit.
- *Domain-Driven Design*, Eric Evans, for entities, value objects, and keeping invariants inside aggregates, which is what the guarded transitions here do.
- Chapter 3 of this book for the LLD method, Chapter 80 for inheritance versus composition, Chapter 81 for open/closed, Chapter 83 for Strategy and Observer, Chapter 85 for repositories and dependency injection, Chapter 87 and Chapter 89 for the same `SKIP LOCKED` claim on spots and holds, Chapter 120 for catalogue search at scale, and Chapter 122 for notification delivery.

---

**Next chapter: Chapter 91, BookMyShow.** Seat selection for a cinema when thousands open the same seat map at once: temporary seat locks, show-level inventory, and why the approach that works for one user at a time collapses on opening night.
