# Chapter 86: UML for Engineers: Class, Sequence, and ER Diagrams

## 86.1 Problem Statement

The tracking platform is adding two features in one quarter: **multi-parcel shipments**, so a business customer can send several boxes under one booking, and **self-service cancellation**, so a customer can cancel a booking before collection and get a refund.

The design document has one diagram. It is a whiteboard photo turned into boxes and arrows: `Booking API`, `Cancellation`, `Carrier Integration`, `Payments`, `Shipment`, `Parcel`, joined by lines. Five engineers review it in thirty minutes and approve it. **Every one of them reads the diagram correctly by their own conventions, and the conventions are different.**

**The arrow from Cancellation to Carrier Integration.** The author meant "publishes a cancellation request to Kafka". The implementer read an arrow as "calls". The cancellation endpoint was built to call the carrier integration service synchronously. Three weeks after launch, carrier integration has a three-hour outage, and **4,100 cancellations fail with HTTP 500**. Customers who tried to cancel were collected and charged anyway, and support refunded them by hand over the following fortnight.

**The line between Shipment and Parcel.** No numbers at either end. The author meant "a shipment has one or more parcels". The implementer, working from the existing schema, added a `parcel_id` foreign key on `shipments`: one parcel per shipment. When the first large business customer onboards, averaging **14 parcels per order**, the only way to book is 14 separate shipments, with 14 tracking codes and 14 notification emails per order. Fixing it means migrating **220 million shipment rows** to a proper `parcels` table, and the migration takes six weeks.

**And the happy path was the only path.** The diagram showed cancellation as Cancellation, then Carrier, then Payments: cancel, then refund. It did not show what happens when the carrier refuses to cancel because the van has already collected the parcel. The code did exactly what the diagram said: it refunded first and asked the carrier second. **640 shipments in the first month were refunded and then delivered anyway**, and the carrier billed the platform for every one.

**The design was not wrong in the author's head.** It was lost in transmission. An arrow with no defined meaning, a relationship with no cardinality, and a flow with no failure branch each let a correct design be implemented incorrectly, and a review could not catch it because there was nothing precise enough to disagree with. UML's class, sequence, and state diagrams, and the ER diagram that sits alongside them, exist to make those three things precise.

## 86.2 Why This Problem Exists

**Boxes and arrows have no agreed grammar.** An arrow can mean calls, depends on, sends to, inherits from, owns, or "is related to". Each reader fills in their own meaning, and nobody notices that they disagree.

**Diagrams are drawn for the happy path,** because that is the path the author was thinking about. Failure branches are the part most likely to be wrong in code and the part least likely to be drawn.

**Cardinality feels obvious to the person who knows the domain.** "Obviously a shipment can have several parcels" is obvious only to someone who has shipped business freight.

**Reviews approve what they cannot contradict.** A vague diagram gives reviewers nothing to object to, so it passes, and the ambiguity is resolved later by whoever writes the code, alone.

**And diagrams rot.** Drawn once in a slide tool, never updated, they describe a system that no longer exists, so engineers learn not to trust them and stop drawing them carefully.

## 86.3 Real World Analogy

**Architectural drawings for a house.** The architect does not hand the builder a sketch with lines on it. A solid line is a load-bearing wall, a dashed line is something above or below this floor, a door is drawn with its swing so you know which way it opens, and every room has dimensions. **The notation is boring, standard, and the reason a builder who has never met the architect can build the right house.**

And the architect draws several views, each for one question: a floor plan for layout, an elevation for how it looks from the street, a wiring plan for the electrician, a plumbing plan for the plumber. Nobody tries to put all of it on one sheet, because one sheet that shows everything shows nothing clearly.

**Software has the same need.** A class diagram is the floor plan: what exists and how it is connected. A sequence diagram is the wiring plan: what happens, in order, when a switch is pressed. An ER diagram is the foundation survey: what the data is and how it relates, which is the part hardest to change after the concrete is poured.

## 86.4 Simple Explanation

**UML, the Unified Modeling Language, is a standard notation for drawing software.** It defines fourteen diagram types. Working engineers use three or four of them, plus the ER diagram, which is not formally UML but is drawn in the same design documents.

**Each diagram answers one question:**

| Diagram | Answers | Catches |
|---|---|---|
| **Class** | What types exist, what they hold, how they depend on each other | Wrong ownership, cycles, missing interfaces, responsibility in the wrong class |
| **Sequence** | Who calls whom, in what order, synchronously or not, and what happens on failure | Sync where async was meant, missing failure branches, wrong ordering |
| **State machine** | Which states an entity can be in and which transitions are legal | Impossible transitions, missing terminal states |
| **ER (entity relationship)** | What data is stored, its keys, and the cardinality between tables | One-to-one where one-to-many was meant, missing join tables |

**The three precise things Section 86.1 was missing:**

```
ARROW MEANING      sequence diagram: solid arrowhead = synchronous call
                                     open arrowhead  = asynchronous message
CARDINALITY        ER diagram:       ||--|{  = exactly one to one-or-more
FAILURE BRANCHES   sequence diagram: alt / else fragments draw the unhappy path
```

**Use UML as a sketch, with precise notation where precision prevents bugs.** You do not need every UML feature. You need arrowheads, multiplicities, and failure branches to mean exactly one thing.

## 86.5 Technical Deep Dive

### 86.5.1 What UML is, and how much of it you need

UML was unified in the mid-1990s from the notations of Grady Booch, James Rumbaugh, and Ivar Jacobson at Rational Software, and has been maintained by the Object Management Group since 1997. The current specification, UML 2.5.1, is several hundred pages long. **Almost none of that length matters day to day.**

Martin Fowler's *UML Distilled* distinguishes three ways of using it:

| Mode | Purpose | Who uses it |
|---|---|---|
| **Sketch** | Communicate a design, explore alternatives, review | **Nearly every working engineer** |
| Blueprint | A complete specification someone else implements | Some regulated and contract-driven environments |
| Programming language | Diagrams compiled to code | Rare outside model-driven tooling |

**This chapter is about sketching with a precise vocabulary.** A sketch leaves things out deliberately. What it includes must mean exactly one thing.

**Which diagram, at which zoom.** Chapter 2's container diagrams, from Simon Brown's C4 model, describe how services and data stores fit together. UML class and sequence diagrams describe what happens inside one service or across a few. Chapter 4 drew the line between the two levels; this chapter is the notation for the lower one.

### 86.5.2 Class diagrams: the notation

A class is a box with up to three compartments: name, attributes, operations.

```
+---------------------------------------+
| Shipment                              |   name (italic or <<abstract>> if abstract)
+---------------------------------------+
| - id : ShipmentId                     |   attributes:  visibility name : type
| - trackingCode : TrackingCode         |
| - status : TrackingStatus             |
| - parcels : List<Parcel>              |
+---------------------------------------+
| + addParcel(Parcel) : void            |   operations:  visibility name(params) : return
| + applyScan(ScanEvent, Instant) : void|
| + canCancel() : boolean               |
+---------------------------------------+

Visibility:  +  public     -  private     #  protected     ~  package-private
Stereotypes: <<interface>>  <<abstract>>  <<enumeration>>  <<record>>
Static members are underlined.
```

**The six relationships, and what each means in Java.** This table is the part of UML worth memorising, because every relationship maps to a specific code shape:

| Relationship | Mermaid | Drawn as | Means | In Java |
|---|---|---|---|---|
| **Inheritance** (generalisation) | `Parent <\|-- Child` | Solid line, hollow triangle at parent | Child is a Parent | `class Child extends Parent` |
| **Realisation** | `Iface <\|.. Impl` | Dashed line, hollow triangle at interface | Impl fulfils the contract | `class Impl implements Iface` |
| **Composition** | `Whole *-- Part` | Solid line, filled diamond at whole | Whole owns Part; Part dies with Whole | Part created and held privately by Whole |
| **Aggregation** | `Whole o-- Part` | Solid line, hollow diamond at whole | Whole groups Part; Part lives independently | Field referencing an object created elsewhere |
| **Association** | `A --> B` | Solid line, open arrowhead | A holds a long-lived reference to B | Field of type B |
| **Dependency** | `A ..> B` | Dashed line, open arrowhead | A uses B briefly | B as a parameter, local, or return type |

**Multiplicity** goes at the ends of a line and is where Section 86.1's parcel bug lived:

```
1        exactly one
0..1     zero or one (optional)
*        zero or more (same as 0..*)
1..*     one or more
2..5     a specific range
```

In Mermaid: `Shipment "1" *-- "1..*" Parcel : contains`. Read it as **"one shipment contains one or more parcels; each parcel belongs to exactly one shipment."** Had the design document said that, the `parcel_id` column on `shipments` could not have been built without someone noticing it contradicted the diagram.

**What each relationship looks like in code:**

```java
public class Shipment {                                   // aggregate root

    private final ShipmentId id;
    private final CustomerId customerId;                  // ASSOCIATION by id to Customer,
                                                          // another aggregate: reference, not ownership
    private final List<Parcel> parcels = new ArrayList<>(); // COMPOSITION: created here, never shared,
                                                          // gone when the shipment is gone
    private TrackingStatus status;

    public Shipment(ShipmentId id, CustomerId customerId) {
        this.id = id;
        this.customerId = customerId;
        this.status = TrackingStatus.BOOKED;
    }

    public void addParcel(Weight weight, Dimensions dims) {
        parcels.add(new Parcel(ParcelId.next(), weight, dims));   // the whole creates the part
    }

    public List<Parcel> parcels() {
        return List.copyOf(parcels);                       // parts are never handed out mutably
    }

    public void applyScan(ScanEvent scan, Instant now) {   // DEPENDENCY on ScanEvent:
        status = status.transitionTo(scan.status());       // used during the call, not held
    }
}
```

**Composition versus aggregation is about lifecycle, not about "has a".** A parcel cannot exist without its shipment: delete the shipment and its parcels go too, and no other shipment may hold them. That is composition, and in the database it becomes `ON DELETE CASCADE` on a foreign key. A `Route` that groups shipments for a van is aggregation: delete the route and the shipments still exist and get assigned to another route. **When you are not sure, draw a plain association.** Aggregation adds little that a plain association does not, and Fowler's advice in *UML Distilled* is to leave it out.

### 86.5.3 Drawing a class diagram that helps

A class diagram of every class in the service is a printout of the code and no easier to read. **A useful class diagram is drawn for one decision**, shows only the types that decision involves, and makes the dependency structure visible.

```mermaid
classDiagram
    class CancellationService {
        +cancel(ShipmentId, CustomerId) CancellationResult
    }
    class ShipmentRepository {
        <<interface>>
        +findById(ShipmentId) Optional~Shipment~
        +save(Shipment)
    }
    class CancellationRequests {
        <<interface>>
        +publish(CancellationRequested)
    }
    class Shipment {
        -ShipmentId id
        -TrackingStatus status
        +canCancel() boolean
        +markCancellationPending()
    }
    class Parcel {
        -ParcelId id
        -Weight weight
    }
    class KafkaCancellationRequests
    class JpaShipmentRepository

    CancellationService --> ShipmentRepository
    CancellationService --> CancellationRequests
    CancellationService ..> Shipment : loads and modifies
    Shipment "1" *-- "1..*" Parcel : contains
    ShipmentRepository <|.. JpaShipmentRepository
    CancellationRequests <|.. KafkaCancellationRequests
```

```
                     CancellationService
                     + cancel(id, customer)
                      |              |
                      | -->          | -->           (association: held field)
                      v              v
          <<interface>>              <<interface>>
        ShipmentRepository        CancellationRequests
                ^                          ^
                : realises                 : realises   (dashed, hollow triangle)
        JpaShipmentRepository    KafkaCancellationRequests
                                     (ASYNC: publishes to Kafka,
                                      no call to the carrier here)

          CancellationService ..> Shipment               (dependency: used in a call)

          Shipment <filled diamond>------- Parcel
                   1                  1..*                (composition, with multiplicity)
```

**What a reviewer can now check that the box-and-arrow diagram did not allow:**

- `CancellationService` depends on `CancellationRequests`, an interface implemented over Kafka. **There is no dependency on a carrier client at all**, so a synchronous carrier call in the cancel path would visibly contradict the diagram.
- `Shipment` to `Parcel` is `1` to `1..*` composition, so the schema needs a `parcels` table with a foreign key to `shipments`, not the reverse.
- Every arrow points from the use case toward interfaces, and nothing in the domain points at infrastructure. That is Chapter 81's dependency inversion, made visible.

**Four habits that keep class diagrams useful:**

1. **Five to twelve boxes.** More than that and the diagram should be two diagrams.
2. **No getters, setters, or constructors** unless they are the point. Show the operations that carry behaviour.
3. **Show interfaces and the direction of every dependency.** Most design problems are visible as an arrow pointing the wrong way or a cycle.
4. **Look for cycles.** Two classes with arrows to each other cannot be understood, tested, or changed alone, which is the circular dependency Spring Boot rejects (Chapter 85).

### 86.5.4 Sequence diagrams: order, synchrony, and failure

A sequence diagram shows participants as columns and messages as horizontal arrows, with time running downward. **It is the diagram that would have prevented two of Section 86.1's three failures**, because it has precise notation for exactly the two things that went wrong.

**Arrow types, in UML and in Mermaid:**

| Meaning | UML | Mermaid | Use for |
|---|---|---|---|
| **Synchronous call** | Solid line, filled arrowhead | `A->>B: call()` | HTTP, gRPC, method calls: the caller waits |
| **Reply** | Dashed line, open arrowhead | `B-->>A: result` | The return of a synchronous call |
| **Asynchronous message** | Solid line, open arrowhead | `A-)B: event` | Kafka, queues, fire-and-forget: the caller does not wait |
| **Lost or failed message** | Arrow ending in a cross | `A-xB: call()` | Timeouts, dropped messages |

**The distinction between `->>` and `-)` is the 4,100 failed cancellations.** A synchronous arrow says the caller waits for the callee and fails if the callee fails. An asynchronous arrow says the caller hands off and continues. Drawing it correctly makes the coupling visible at review, which is the moment it is cheapest to change.

**Combined fragments draw the branches:**

```
alt / else    one of several branches, chosen by a condition      (if / else)
opt           an optional block                                   (if, no else)
loop          a repeated block                                    (for, while)
par / and     blocks that run concurrently                        (parallel calls)
break         leave the enclosing flow, e.g. on failure           (early return)
critical      a block that must run atomically
```

**The cancellation flow, drawn properly**, with the carrier's refusal as an explicit branch:

```mermaid
sequenceDiagram
    autonumber
    actor U as Customer
    participant API as Cancellation API
    participant DB as PostgreSQL
    participant K as Kafka
    participant CI as Carrier integration
    participant C as Carrier
    participant P as Payments

    U->>API: POST /shipments/{id}/cancel
    API->>DB: one transaction: check canCancel, set CANCELLATION_PENDING, write outbox row
    API-->>U: 202 Accepted (cancellation pending)
    DB-)K: outbox relay publishes CancellationRequested
    K-)CI: CancellationRequested
    CI->>C: cancel consignment
    alt carrier confirms cancellation
        C-->>CI: cancelled
        CI-)K: CarrierCancellationConfirmed
        K-)P: CarrierCancellationConfirmed
        P->>P: refund (idempotency key = shipment id)
        P-)K: RefundIssued
    else carrier refuses: already collected
        C-->>CI: rejected, ALREADY_COLLECTED
        CI-)K: CarrierCancellationRejected
        Note over P: NO refund. Shipment returns to IN_TRANSIT,<br/>customer is told it could not be cancelled
    else carrier unavailable
        CI-xC: timeout
        CI->>CI: retry with backoff (Chapter 61)
        Note over CI,K: the request stays on Kafka, nothing is lost,<br/>and the customer already has a 202
    end
```

```
 Customer    Cancellation API    PostgreSQL      Kafka     Carrier integ.   Carrier   Payments
    |  POST cancel  |                |              |              |            |          |
    |-------------->| BEGIN; mark PENDING; outbox; COMMIT          |            |          |
    |               |--------------->|              |              |            |          |
    |  202 pending  |                |              |              |            |          |
    |<- - - - - - - |                |  relay       |              |            |          |
    |               |                |---- ASYNC -->| CancellationRequested     |          |
    |               |                |              |---- ASYNC -->|            |          |
    |               |                |              |              |== SYNC ===>| cancel   |
    |  alt [confirmed]                                             |<- - - - - -| ok       |
    |               |                |              |<--- ASYNC ---| Confirmed  |          |
    |               |                |              |------------------------- ASYNC ----->| refund
    |  else [rejected: already collected]                          |<- - - - - -| rejected |
    |               |                |              |<--- ASYNC ---| Rejected   |    NO refund
    |  else [carrier unavailable]                                  |== x        | timeout  |
    |               |                |              |  stays queued; retried with backoff  |
    |  end                                                                                 |

  ===> synchronous (caller waits)   ---> asynchronous (caller continues)   - - > reply
```

**Read it and Section 86.1's failures are visible before any code exists.** The API returns `202` after a local transaction and never waits on the carrier, so a carrier outage delays cancellations rather than failing them. The refund happens only on the confirmed branch, so the "refunded then delivered" path does not exist. And the third branch forces the question "what if the carrier is down?", which the original diagram never asked. This is Chapter 59's saga, drawn.

**Rules that make sequence diagrams worth drawing:**

- **Draw every branch that changes money, data, or what the user is told.** The happy path alone is the diagram most likely to mislead.
- **Use the correct arrow for sync and async,** and put a legend in the design document so nobody has to know Mermaid.
- **Show transaction boundaries** with a note or a `rect` block, because "these two writes commit together" is a design decision.
- **Use `autonumber`,** so review comments can say "step 7" instead of "the arrow near the middle".
- **Label messages with the operation and its key data,** not "request" and "response".

### 86.5.5 State machine diagrams: the legal life of an entity

Many entities in a system have a lifecycle, and most bugs in that lifecycle are illegal transitions: a delivered shipment going back to in-transit because a late scan arrived, or a cancelled shipment being collected. **A state diagram makes the legal transitions a closed list**, and anything not drawn is forbidden.

```mermaid
stateDiagram-v2
    [*] --> BOOKED
    BOOKED --> CANCELLATION_PENDING : customer cancels
    CANCELLATION_PENDING --> CANCELLED : carrier confirms
    CANCELLATION_PENDING --> BOOKED : carrier rejects (not yet collected)
    CANCELLATION_PENDING --> IN_TRANSIT : carrier rejects (already collected)
    BOOKED --> IN_TRANSIT : pickup scan
    IN_TRANSIT --> AT_DEPOT : depot scan
    AT_DEPOT --> IN_TRANSIT : depart scan
    AT_DEPOT --> OUT_FOR_DELIVERY : loaded on van
    OUT_FOR_DELIVERY --> DELIVERED : proof of delivery
    OUT_FOR_DELIVERY --> DELIVERY_ATTEMPTED : nobody home
    DELIVERY_ATTEMPTED --> OUT_FOR_DELIVERY : next attempt
    DELIVERY_ATTEMPTED --> RETURNED : attempts exhausted
    DELIVERED --> [*]
    CANCELLED --> [*]
    RETURNED --> [*]
```

```
 [start] -> BOOKED --cancel--> CANCELLATION_PENDING --confirm--> CANCELLED -> [end]
              |                     |   |
              |                     |   +--reject (not collected)--> BOOKED
              |                     +------reject (collected)------> IN_TRANSIT
              | pickup
              v
         IN_TRANSIT <--depart-- AT_DEPOT --load--> OUT_FOR_DELIVERY --POD--> DELIVERED -> [end]
              |                    ^                  |      ^
              +-------depot--------+         no one home|      | retry
                                                      v      |
                                              DELIVERY_ATTEMPTED --exhausted--> RETURNED -> [end]

 Anything not drawn is ILLEGAL: DELIVERED -> IN_TRANSIT, CANCELLED -> anything.
```

**The diagram translates directly into code,** and the code should look like the diagram:

```java
public enum TrackingStatus {
    BOOKED, CANCELLATION_PENDING, CANCELLED, IN_TRANSIT, AT_DEPOT,
    OUT_FOR_DELIVERY, DELIVERY_ATTEMPTED, DELIVERED, RETURNED;

    private static final Map<TrackingStatus, Set<TrackingStatus>> LEGAL = Map.of(
        BOOKED,               EnumSet.of(CANCELLATION_PENDING, IN_TRANSIT),
        CANCELLATION_PENDING, EnumSet.of(CANCELLED, BOOKED, IN_TRANSIT),
        IN_TRANSIT,           EnumSet.of(AT_DEPOT),
        AT_DEPOT,             EnumSet.of(IN_TRANSIT, OUT_FOR_DELIVERY),
        OUT_FOR_DELIVERY,     EnumSet.of(DELIVERED, DELIVERY_ATTEMPTED),
        DELIVERY_ATTEMPTED,   EnumSet.of(OUT_FOR_DELIVERY, RETURNED),
        DELIVERED,            EnumSet.noneOf(TrackingStatus.class),
        CANCELLED,            EnumSet.noneOf(TrackingStatus.class),
        RETURNED,             EnumSet.noneOf(TrackingStatus.class));

    public TrackingStatus transitionTo(TrackingStatus next) {
        if (!LEGAL.get(this).contains(next)) {
            throw new IllegalTransitionException(this, next);
        }
        return next;
    }

    public boolean isTerminal() { return LEGAL.get(this).isEmpty(); }
}
```

**A table-driven test can walk every edge of the diagram** and assert that every pair not on it is rejected. The diagram, the code, and the test are three views of one closed list, and a reviewer can compare them line by line. Chapter 85's `applyScan` calls `transitionTo`, so a late scan after delivery is rejected in the domain, whatever the storage or the caller.

### 86.5.6 ER diagrams: data, keys, and cardinality

An entity relationship diagram describes stored data: entities (tables), their attributes (columns), their keys, and the cardinality of each relationship. Peter Chen introduced the ER model in 1976. The notation engineers draw today is almost always **crow's foot** notation, from the Information Engineering method, because cardinality is readable at a glance.

**Each end of a relationship line carries two marks:** the inner one is the minimum, the outer one is the maximum.

| Mermaid | Crow's foot reads as | Meaning |
|---|---|---|
| `\|\|` | bar, bar | Exactly one |
| `\|o` / `o\|` | circle, bar | Zero or one |
| `\|{` / `}\|` | bar, crow's foot | One or more |
| `o{` / `}o` | circle, crow's foot | Zero or more |

**So `SHIPMENT ||--|{ PARCEL : contains` reads: each parcel belongs to exactly one shipment; each shipment has one or more parcels.** Five characters that would have saved six weeks of migration.

```mermaid
erDiagram
    CUSTOMER ||--o{ SHIPMENT : places
    CARRIER ||--o{ SHIPMENT : carries
    SHIPMENT ||--|{ PARCEL : contains
    SHIPMENT ||--o{ SHIPMENT_STATUS_EVENT : "has history"
    SHIPMENT ||--o| CANCELLATION : "may have"
    ROUTE ||--o{ ROUTE_STOP : includes
    SHIPMENT ||--o{ ROUTE_STOP : "visited by"

    CUSTOMER {
        uuid id PK
        string name
        string billing_account UK
    }
    SHIPMENT {
        uuid id PK
        string tracking_code UK
        uuid customer_id FK
        string carrier_code FK
        string current_status
        timestamptz promised_by
        timestamptz created_at
    }
    PARCEL {
        uuid id PK
        uuid shipment_id FK
        int weight_grams
        int length_mm
        int width_mm
        int height_mm
    }
    SHIPMENT_STATUS_EVENT {
        bigint id PK
        uuid shipment_id FK
        string status
        string source
        timestamptz occurred_at
    }
    CANCELLATION {
        uuid shipment_id PK, FK
        string state
        timestamptz requested_at
    }
    ROUTE {
        uuid id PK
        date route_date
        string van_id
    }
    ROUTE_STOP {
        uuid route_id PK, FK
        uuid shipment_id PK, FK
        int stop_order
    }
    CARRIER {
        string code PK
        string name
    }
```

```
  CUSTOMER 1 ----< 0..* SHIPMENT >0..* ---- 1 CARRIER
                          |  |  |
          1 ... 1..*      |  |  |  1 ... 0..*
     PARCEL >-------------+  |  +-------------< SHIPMENT_STATUS_EVENT
     (shipment_id FK,        |                  (shipment_id FK, append-only history)
      ON DELETE CASCADE)     | 1 ... 0..1
                             +-------------- CANCELLATION
                             |               (PK is also FK: at most one per shipment)
                             | 1 ... 0..*
                             +-------------< ROUTE_STOP >-------------- 1 ROUTE
                                             (route_id, shipment_id) composite PK:
                                             the JOIN TABLE for many-to-many

  Crow's foot:  ||  exactly one    o|  zero or one    |{  one or more    o{  zero or more
```

**Four things the ER diagram makes explicit that the box diagram did not:**

1. **Where the foreign key goes.** On a one-to-many relationship, the foreign key always sits on the "many" side. `||--|{` from `SHIPMENT` to `PARCEL` means `parcels.shipment_id`, never `shipments.parcel_id`. Section 86.1's bug is a foreign key on the wrong side, and crow's foot makes the wrong side look wrong.
2. **Optionality.** `||--o|` to `CANCELLATION` says a shipment has zero or one cancellation. Making the cancellation's primary key also its foreign key to the shipment enforces "at most one" in the schema itself.
3. **Many-to-many needs a join table.** Routes visit many shipments and a shipment may appear on several routes (a failed attempt, then a redelivery). That relationship is drawn through `ROUTE_STOP`, whose composite key is the pair. A many-to-many line with no join table is a diagram that cannot be built.
4. **Keys and uniqueness.** `UK` on `tracking_code` is a business rule (no two shipments share a code) that becomes a unique index.

**The diagram becomes DDL almost mechanically,** which is the test of whether it was precise enough:

```sql
CREATE TABLE parcels (
    id            uuid PRIMARY KEY,
    shipment_id   uuid NOT NULL REFERENCES shipments(id) ON DELETE CASCADE,  -- ||--|{ : composition
    weight_grams  integer NOT NULL CHECK (weight_grams > 0),
    length_mm     integer NOT NULL,
    width_mm      integer NOT NULL,
    height_mm     integer NOT NULL
);
CREATE INDEX parcels_shipment_id_idx ON parcels (shipment_id);   -- FK columns need indexes (Chapter 39)

CREATE TABLE cancellations (
    shipment_id   uuid PRIMARY KEY REFERENCES shipments(id),     -- ||--o| : PK = FK, at most one
    state         text NOT NULL,
    requested_at  timestamptz NOT NULL
);

CREATE TABLE route_stops (
    route_id      uuid NOT NULL REFERENCES routes(id),
    shipment_id   uuid NOT NULL REFERENCES shipments(id),
    stop_order    integer NOT NULL,
    PRIMARY KEY (route_id, shipment_id)                          -- many-to-many join table
);
```

**The "one or more" minimum cannot be enforced by a foreign key alone.** A schema can stop a parcel existing without a shipment, but not a shipment existing without parcels. That half of `||--|{` lives in the domain: the `Shipment` aggregate refuses to be booked with no parcels. The ER diagram tells you the rule exists; deciding where it is enforced is the design.

**Three levels of data model,** and which one a diagram is at should be clear:

| Level | Shows | Audience |
|---|---|---|
| Conceptual | Entities and relationships only, no attributes | Product, domain experts |
| Logical | Attributes, keys, cardinality; database-independent | Engineers in design review |
| Physical | Types, indexes, constraints, partitioning | The engineers writing the migration |

The diagram above is logical with a few physical hints. For an interview or a design review, logical is the right level. Chapter 98 shows how to draw it under interview time pressure.

### 86.5.7 Diagrams as code

**Section 86.1's diagram was a picture.** Nobody could diff it, comment on a line of it, or tell whether it still matched the system six months later.

Diagrams written as text, in **Mermaid** or **PlantUML**, fix most of that:

- **They live in the repository** next to the code they describe, and change in the same pull request.
- **They are reviewed line by line.** A reviewer can comment "this should be `-)`, not `->>`" on the exact line.
- **They render where engineers already read.** GitHub and GitLab render Mermaid blocks in Markdown natively, and many documentation tools do the same.
- **They diff.** A changed cardinality is a one-line diff, visible in review.

**Generate what can be generated.** Class diagrams of an existing codebase can be produced by IDEs such as IntelliJ IDEA. ER diagrams of an existing database can be produced by tools such as SchemaSpy. Generated diagrams are accurate and complete, which makes them good for exploring an unfamiliar codebase and poor for communicating a decision, because they show everything at once.

**The working split:**

```
GENERATED from code or schema      accurate, complete, noisy      for exploring what IS
HAND-WRITTEN as code in the repo   selective, reviewed, focused   for deciding what SHOULD BE
Pictures in slides                 neither                        avoid for anything that lasts
```

**Diagrams rot exactly as fast as comments do.** Put the design document's date and owner at the top, keep diagrams beside the code they describe, and delete diagrams that no longer match rather than leaving them to mislead.

### 86.5.8 Diagrams in interviews and design reviews

In a low-level design interview, which Chapters 87 to 96 practise, the diagrams are how you show the design. **The order matters as much as the notation:**

```
1. Requirements and entities as a list               (2 to 3 minutes)
2. Class diagram: 5 to 10 classes, interfaces,       (5 to 8 minutes)
   key relationships, multiplicities
3. One sequence diagram for the hardest flow,         (5 minutes)
   including its failure branch
4. State diagram if an entity has a lifecycle         (2 minutes)
5. ER diagram if persistence is in scope              (3 minutes)
6. Code for the core classes                          (the remaining time)
```

**On a whiteboard, the notation that matters survives** even when drawn by hand: hollow triangles for inheritance and realisation, filled diamonds for composition, numbers at the ends of lines, solid versus open arrowheads, and a labelled `alt` box for the failure path. An interviewer who sees `1..*` and an `alt` box knows the candidate has thought about cardinality and failure, which is most of what they are looking for.

**In a design review, ask for the diagram that matches the risk.** A change to data ownership needs an ER diagram. A change to a multi-service flow needs a sequence diagram with its failure branches. A change to how a component is structured needs a class diagram. A review that has only a box diagram for any of these is reviewing an impression.

## 86.6 Architecture Diagram

Which diagram answers which design question, and where each one sits relative to the others:

```mermaid
graph TB
    Q[Design question] --> Z{What zoom level?}
    Z -->|services, data stores,<br/>who talks to whom| C4[C4 container diagram<br/>Chapter 2]
    Z -->|inside one service<br/>or across a few| L{What kind of question?}

    L -->|what types exist and<br/>how they depend on each other| CD[Class diagram<br/>relationships + multiplicity]
    L -->|what happens in order,<br/>sync or async, on failure| SD[Sequence diagram<br/>arrow types + alt/else]
    L -->|which transitions<br/>are legal| ST[State machine diagram<br/>closed list of edges]
    L -->|what is stored,<br/>keys, cardinality| ER[ER diagram<br/>crow's foot]

    CD --> CODE1[classes, interfaces,<br/>constructor dependencies]
    SD --> CODE2[call order, transactions,<br/>sagas, retries]
    ST --> CODE3[transition table in an enum<br/>plus edge-walking test]
    ER --> CODE4[DDL: tables, FKs,<br/>unique and join tables]
```

```
                          DESIGN QUESTION
                                |
            +-------------------+--------------------+
            |                                        |
   services and data stores                inside one service, or a few
   C4 container diagram (Ch 2)                       |
                       +--------------+--------------+--------------+
                       |              |              |              |
                  CLASS          SEQUENCE        STATE MACHINE      ER
             what exists,     what happens,     which transitions  what is stored,
             how it depends   in what order,    are legal          keys, cardinality
                              SYNC vs ASYNC,
                              FAILURE branches
                       |              |              |              |
                   classes,      call order,     enum transition    DDL: tables,
                   interfaces,   transactions,   table + test that  FKs on the MANY
                   constructor   sagas, retries  walks every edge   side, join tables
                   dependencies

  Section 86.1:   sync/async arrow       -> sequence diagram  -> 4,100 failed cancellations
                  missing cardinality    -> ER diagram        -> 220M-row migration
                  missing failure branch -> sequence alt/else -> 640 refunds then delivered
```

## 86.7 Request Flow

How a design moves from idea to code through the diagrams, using the cancellation feature:

```mermaid
sequenceDiagram
    autonumber
    participant A as Author
    participant D as Design doc in repo
    participant R as Reviewers
    participant I as Implementer
    participant CI as CI pipeline

    A->>D: requirements and entities
    A->>D: ER diagram: shipment has one or more parcels, zero or one cancellation
    A->>D: state diagram: BOOKED to CANCELLATION_PENDING, then CANCELLED, BOOKED, or IN_TRANSIT
    A->>D: sequence diagram: API returns 202, carrier call async, alt confirmed / rejected / unavailable
    A->>D: class diagram: CancellationService depends on interfaces only
    D->>R: pull request with Mermaid source
    R->>D: comment on line 14: refund must be on the confirmed branch only
    R->>D: comment: what happens if Payments is down after confirmation?
    A->>D: add retry note and idempotency key on refund
    R-->>A: approve
    D->>I: implement from the diagrams
    I->>CI: DDL migration matches ER (parcels.shipment_id FK)
    I->>CI: transition table matches state diagram, plus edge-walking test
    I->>CI: contract test: cancel endpoint never calls the carrier synchronously
    CI-->>I: green
    Note over D,CI: diagrams change in the same PR as the code<br/>whenever the design changes
```

1. **The ER diagram comes first** for a feature that changes data, because the schema is the hardest thing to change later.
2. **The state diagram fixes the legal lifecycle** before anyone writes a transition.
3. **The sequence diagram carries the failure branches,** and that is where review finds the most problems.
4. **The class diagram confirms dependencies point at interfaces,** with no synchronous carrier client in the cancellation path.
5. **Review comments attach to lines of diagram source,** so disagreements are specific and resolved before code.
6. **Each diagram has a mechanical check in CI:** the migration, the transition test, and an architectural test of the dependency rule.

## 86.8 Internal Components

| Notation element | Means exactly | Common misreading | Guard |
|---|---|---|---|
| Hollow triangle, solid line | Inheritance | Read as "uses" | Legend in the document |
| Hollow triangle, dashed line | Implements an interface | Drawn as inheritance | Mark interfaces `<<interface>>` |
| Filled diamond | Composition: owned, shared lifecycle | Used for any "has a" | Ask "does the part die with the whole?" |
| Hollow diamond | Aggregation | Treated as composition | Prefer plain association when unsure |
| Dashed open arrow (class) | Short-lived dependency | Treated as a field | Fields are associations, solid line |
| Multiplicity `1..*` | One or more | Omitted entirely | Every association has both ends labelled |
| `->>` solid arrowhead | Synchronous call, caller waits | Any interaction | Legend; review sync vs async explicitly |
| `-)` open arrowhead | Asynchronous message | Drawn as sync | Queues and topics as participants |
| `alt` / `else` | Mutually exclusive branches | Omitted, happy path only | Every branch that changes money or data |
| State diagram edge | A legal transition | Treated as a suggestion | Transition table plus edge-walking test |
| Crow's foot `\|{` | One or more on that side | Foreign key placed on the wrong side | FK always on the "many" side |
| Join table | Many-to-many | Many-to-many line with no table | Draw the join entity explicitly |

## 86.9 Production Example

**UML itself** came out of industry: Booch, Rumbaugh, and Jacobson unified their notations at Rational Software, and the Object Management Group adopted UML as a standard in 1997. The specification is public, and almost every software engineering curriculum and design book since uses its class and sequence notation.

**Martin Fowler's *UML Distilled*** has been the working engineer's guide for decades precisely because it argues for using a small, precise subset as a sketch. Its advice to drop aggregation in favour of association, and to draw diagrams for communication rather than completeness, is the stance this chapter takes.

**Simon Brown's C4 model** is widely used for architecture diagrams, and it deliberately recommends UML class diagrams for its fourth level, code, while using simpler boxes for the system, container, and component levels above. That division matches Chapter 4's split between HLD and LLD.

**GitHub added native Mermaid rendering in Markdown in 2022,** and GitLab and many documentation platforms do the same, which is what made diagrams as code practical for ordinary teams: the source lives in the repository, renders where it is read, and is reviewed in pull requests.

**Google's engineering practice of design documents**, described publicly by its engineers, centres on written trade-offs supported by diagrams, and the general industry pattern of reviewing designs before implementation is where precise notation earns its keep. **AWS's documentation of the saga pattern and Step Functions** uses sequence and state diagrams in exactly the way Sections 86.5.4 and 86.5.5 do: the failure branches and the legal states are drawn, not left implicit.

**Peter Chen's 1976 paper,** "The Entity-Relationship Model: Toward a Unified View of Data", introduced ER modelling, and crow's foot notation, which grew out of Gordon Everest's work and was popularised by James Martin's Information Engineering, is what nearly every database design tool draws today.

## 86.10 Advantages

- **One meaning per symbol,** so a design survives being read by someone other than its author.
- **Cardinality is explicit,** so foreign keys land on the right side the first time.
- **Failure branches are drawn,** so the paths most likely to be wrong are reviewed.
- **Sync versus async is visible,** so runtime coupling is decided at review, not discovered in an outage.
- **Legal transitions are a closed list** that code and tests can mirror exactly.
- **Reviews have something precise to contradict,** which is what makes them catch problems.
- **Diagrams as code are diffable, reviewable, and versioned** with the system.
- **Interview answers become legible** to the interviewer in minutes.

## 86.11 Limitations

- **Diagrams rot** unless they live with the code and change with it.
- **Full UML is enormous,** and using all of it produces diagrams nobody can read.
- **A diagram is not a proof.** A precise sequence diagram can still describe a flawed design.
- **Generated diagrams show everything,** which hides the decision being made.
- **Notation must be shared to help.** A precise diagram read by someone who does not know the symbols is still ambiguous.
- **Diagrams do not show performance, load, or timing** beyond ordering.
- **Time spent diagramming is time not spent prototyping,** and for small changes a short paragraph is better.

## 86.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Precise UML notation | One meaning per symbol | Team must learn the subset | Boxes and arrows, read differently by each reader |
| Sketch mode | Fast, focused on the decision | Incomplete by design | Blueprint diagrams that are never finished |
| Drawing failure branches | Unhappy paths reviewed | Larger diagrams | Happy-path designs fail in production |
| Explicit multiplicity | Schema correct first time | A few characters per line | Foreign keys on the wrong side |
| State diagrams for lifecycles | Illegal transitions forbidden by design | One more diagram and table | Transitions validated ad hoc, or not at all |
| Diagrams as code | Diffable, reviewed, versioned | Less visual polish | Pictures that rot invisibly |
| Generated diagrams | Accurate, complete | Noisy, no point of view | Hand-drawn diagrams that drift from reality |
| ER at logical level | Database-independent, reviewable | Physical details decided later | Either no data design, or premature index debates |

The trade at the centre: **a few minutes of precise notation buys a design that means the same thing to everyone who reads it.** Section 86.1's three failures cost a three-hour outage of cancellations, a six-week migration, and six hundred and forty refunded deliveries. The three corrections were one arrowhead, five characters of cardinality, and an `alt` box.

## 86.13 Common Mistakes

- **Arrows with no defined meaning,** read as calls by one engineer and events by another.
- **Associations without multiplicity,** leaving one-to-one versus one-to-many to the implementer.
- **Foreign keys on the "one" side** of a one-to-many relationship.
- **Sequence diagrams of the happy path only.**
- **Synchronous arrows drawn for asynchronous messages,** or the reverse.
- **Composition diamonds on everything,** when most relationships are plain associations.
- **Every class in one diagram,** so the decision being reviewed is invisible.
- **Getters, setters, and constructors listed** instead of behaviour.
- **Many-to-many lines with no join table.**
- **Lifecycles described in prose** rather than a state diagram with a closed list of transitions.
- **Diagrams as images in slides** that nobody can diff or update.
- **No legend,** assuming every reader knows the notation.
- **Keeping diagrams that no longer match the system,** which is worse than having none.

## 86.14 Interview Questions

1. What is the difference between composition and aggregation, and how does each appear in code and in the database?
2. How do you show a synchronous call versus an asynchronous message in a sequence diagram, and why does it matter?
3. Draw the relationship "a shipment has one or more parcels" in a class diagram and an ER diagram.
4. On a one-to-many relationship, which table holds the foreign key?
5. How do you model a many-to-many relationship in an ER diagram and in SQL?
6. What is a combined fragment, and when would you use `alt`, `opt`, `loop`, and `par`?
7. When would you draw a state machine diagram, and how does it map to code?
8. What is the difference between inheritance and realisation in a class diagram?
9. Which diagrams would you draw in a forty-five minute LLD interview, and in what order?
10. How do you keep diagrams from going out of date?
11. What can an ER diagram express that a foreign key cannot enforce?

## 86.15 Production Best Practices

- **Agree a small notation subset** for the team and put a legend in every design document.
- **Label both ends of every association** with multiplicity.
- **Distinguish sync and async arrows** in every sequence diagram, and show queues as participants.
- **Draw every branch that changes money, data, or what the user is told,** with `alt`, `else`, and `break`.
- **Mark transaction boundaries** in sequence diagrams.
- **Use a state diagram for any entity with a lifecycle,** and mirror it in a transition table and a test.
- **Draw ER diagrams in crow's foot notation** at the logical level for design review.
- **Put foreign keys on the many side, and draw join tables explicitly.**
- **Keep class diagrams to the decision at hand,** five to twelve boxes.
- **Write diagrams as code in the repository,** and change them in the same pull request as the code.
- **Generate diagrams to explore,** hand-write them to decide.
- **Date every design document** and delete diagrams that no longer match.

## 86.16 Summary

Section 86.1's design was correct in its author's head and lost in transmission. **An arrow with no agreed meaning** became a synchronous call where an asynchronous message was intended, so a carrier outage failed four thousand cancellations. **A relationship with no cardinality** became a foreign key on the wrong side, so the first customer shipping fourteen boxes per order forced a six-week migration of two hundred and twenty million rows. **A flow with no failure branch** refunded customers before the carrier had agreed to cancel, so six hundred and forty parcels were refunded and delivered anyway. Each failure traces to one missing piece of precise notation.

UML supplies that precision, and engineers need only a small part of it, used as a sketch. **Class diagrams** show what types exist and how they depend on each other: hollow triangles for inheritance and realisation, filled diamonds for composition where the part dies with the whole, plain arrows for associations, dashed arrows for short-lived dependencies, and multiplicity at both ends of every line. They are useful when drawn for one decision, small enough to read, and checked for dependencies pointing the wrong way and for cycles.

**Sequence diagrams** show order, synchrony, and failure. A solid arrowhead is a synchronous call the caller waits for; an open arrowhead is an asynchronous message it does not; `alt` and `else` fragments draw the branches. Drawing the cancellation properly, with the API returning `202` after a local transaction, the carrier contacted through Kafka, and the refund only on the confirmed branch, makes all three of Section 86.1's failures visible before code exists. **State machine diagrams** make an entity's legal transitions a closed list that a transition table and an edge-walking test can mirror exactly.

**ER diagrams in crow's foot notation** show stored data, keys, and cardinality. The foreign key of a one-to-many relationship always sits on the many side, a many-to-many needs a drawn join table, and the diagram should translate into DDL almost mechanically, which is the test of its precision. Some rules, such as "at least one parcel", cannot be enforced by a foreign key, and the diagram shows that the rule exists so the design can decide where it lives. **Written as code in the repository,** diagrams are diffable, reviewable on the exact line, and change with the system rather than rotting in a slide deck.

## 86.17 Quick Revision Notes

- **Use UML as a sketch with precise notation.** Class, sequence, state, plus ER.
- **Class relationships:** `<|--` inheritance, `<|..` realisation, `*--` composition (part dies with whole), `o--` aggregation (rarely worth it), `-->` association (field), `..>` dependency (parameter or local).
- **Multiplicity on both ends:** `1`, `0..1`, `*`, `1..*`.
- **Sequence arrows:** `->>` synchronous (waits), `-->>` reply, `-)` asynchronous (does not wait), `-x` lost.
- **Fragments:** `alt`/`else` branches, `opt`, `loop`, `par`, `break`, `critical`. **Draw the failure branches.**
- **State diagrams: anything not drawn is illegal.** Mirror as a transition table and test every edge.
- **Crow's foot:** `||` exactly one, `|o` zero or one, `|{` one or more, `o{` zero or more.
- **FK goes on the MANY side.** Many-to-many needs a join table.
- **Minimum "one or more" is a domain rule;** a foreign key cannot enforce it.
- **Conceptual, logical, physical:** review at logical.
- **Diagrams as code:** Mermaid or PlantUML, in the repo, in the same PR.
- **Interview order:** entities, class, one sequence with failure, state, ER, code.

## 86.18 Mini Quiz

1. A class diagram shows `Order *-- OrderLine` and `Order o-- Customer`. What does each tell you about lifecycle, and how would you implement each?
2. In a sequence diagram, what is the difference between `A->>B` and `A-)B`, and which would you draw for publishing to Kafka?
3. The ER diagram says `SHIPMENT ||--|{ PARCEL`. Which table gets the foreign key, and what part of the relationship can the database not enforce?
4. Why did Section 86.1's refund-before-carrier-confirmation bug survive review, and what notation would have exposed it?
5. Model "a route visits many shipments and a shipment can be on many routes" in an ER diagram and in SQL.
6. A late scan moves a delivered shipment back to in-transit. How would a state diagram have prevented it?
7. Your team's design documents use PNG exports from a drawing tool. What do you propose, and why?

**Answers**

1. `Order *-- OrderLine` is composition: an order line exists only as part of one order, is created by it, is never shared with another order, and is deleted when the order is deleted. In Java the `Order` creates its lines and holds them in a private collection, exposing copies rather than the mutable list; in the database `order_lines.order_id` is a non-null foreign key with `ON DELETE CASCADE`. `Order o-- Customer` is aggregation: the order refers to a customer who exists independently, is shared by many orders, and survives the order's deletion. In Java it is a reference, and for separate aggregates it is better held by id; in the database it is a foreign key with no cascade. Many teams would simply draw the customer relationship as a plain association, which says the same thing with less to argue about.

2. `A->>B` is a synchronous call: A waits for B to respond, so B's latency adds to A's and B's failure is A's failure unless handled. `A-)B` is an asynchronous message: A hands off and continues without waiting for B to process it. Publishing to Kafka should be drawn as `-)` to the topic, with the topic shown as its own participant, and a second `-)` from the topic to the consumer. The distinction matters because it is a statement about runtime coupling: Section 86.1's implementer read an undifferentiated arrow as a call, built a synchronous dependency on carrier integration, and turned its outage into four thousand failed cancellations.

3. `parcels` gets `shipment_id` as a non-null foreign key, because the foreign key always sits on the "many" side of a one-to-many relationship. That enforces the parcel end of the relationship: every parcel belongs to exactly one existing shipment. What the database cannot enforce with a foreign key is the minimum of one at the shipment end: nothing stops a shipment row existing with no parcels. That rule belongs in the domain, where the `Shipment` aggregate refuses to be booked without at least one parcel, or in a deferred constraint or trigger if it must be enforced in the database. The ER diagram's job is to make the rule visible so that someone decides where it lives.

4. Because the diagram showed only the happy path, so there was nothing for reviewers to contradict. A linear sequence of cancel, then refund, reads as correct when every step succeeds, and the question "what if the carrier says no?" never came up. A sequence diagram with an `alt` fragment for the carrier's response, with branches for confirmed, rejected because already collected, and unavailable, forces the author to decide what happens on each branch and places the refund visibly on one of them. Reviewers would have seen that a refund issued before the branch point cannot be right. Drawing every branch that changes money is the rule that catches this class of bug.

5. In the ER diagram, draw `ROUTE ||--o{ ROUTE_STOP` and `SHIPMENT ||--o{ ROUTE_STOP`, making the join entity explicit, with `ROUTE_STOP` carrying both foreign keys and any attributes of the relationship itself, such as the stop order. In SQL, `route_stops` has `route_id` and `shipment_id` as non-null foreign keys and a composite primary key on the pair, which prevents the same shipment appearing twice on one route. An index on `shipment_id` supports the reverse lookup, "which routes has this shipment been on". A many-to-many line drawn directly between `ROUTE` and `SHIPMENT` cannot be built without inventing this table, so the diagram should show it.

6. The state diagram for the shipment lifecycle has no edge from `DELIVERED` to anything: it is a terminal state. Mirrored in code as a transition table, any attempt to move from `DELIVERED` to `IN_TRANSIT` throws an illegal transition error in the domain, so a late or out-of-order scan from the carrier is rejected and logged rather than applied. A test that walks every pair of states and asserts that only the drawn edges are accepted catches any regression in the table. Without the diagram, transitions are usually checked ad hoc, if at all, and the first late scan corrupts what the customer sees.

7. Move diagrams into the repository as Mermaid or PlantUML source in Markdown, next to the code they describe. Text diagrams can be diffed, so a changed cardinality or arrow type is visible in review; reviewers can comment on the exact line; they render natively on GitHub and GitLab; and they change in the same pull request as the code, which is the only reliable way to keep them current. PNG exports cannot be reviewed line by line, cannot be diffed, are owned by whoever has the source file, and rot invisibly until someone builds against a diagram that stopped being true months ago.

## 86.19 Hands-on Exercise

**Part 1: find the ambiguity.** Take a design document from your own team, or Section 86.1's description, and list every arrow and line. For each, write down two plausible readings. Count how many have more than one.

**Part 2: class diagram.** Draw a Mermaid class diagram for the cancellation feature with at most ten classes. Label every association's multiplicity, mark interfaces, and check that no dependency points from the domain to infrastructure. Find and remove any cycle.

**Part 3: sequence diagram with failure.** Draw the cancellation flow with the correct sync and async arrows and an `alt` fragment for confirmed, rejected, and unavailable. Add a fourth branch: Payments is down after the carrier confirms. Decide what happens and draw it.

**Part 4: state machine to code.** Draw the shipment lifecycle as a `stateDiagram-v2`. Implement it as a transition table in an enum. Write a test that walks every pair of states and asserts that exactly the drawn edges are legal.

**Part 5: ER to DDL.** Draw the ER diagram for customers, shipments, parcels, status events, cancellations, routes, and route stops in crow's foot notation. Generate the DDL by hand from it. Then run SchemaSpy, or an equivalent, against the resulting database and compare the generated diagram with yours.

**Part 6: reproduce the parcel bug.** Build the schema with `shipments.parcel_id`, load a multi-parcel order, and see what you are forced to do. Then write the migration to a `parcels` table with a foreign key on the many side, and note how long it would take on 220 million rows.

**Part 7: diagrams as code in review.** Put your diagrams in a repository as Mermaid. Open a pull request that changes one arrow from `->>` to `-)` and one cardinality from `||--||` to `||--|{`, and see how the diff reads to a reviewer.

**Part 8: interview drill.** Pick one of Chapters 87 to 96. Set a timer for forty-five minutes and produce entities, a class diagram, one sequence diagram with a failure branch, a state diagram if relevant, and the core code, in that order.

## 86.20 Further Reading

- *UML Distilled*, Martin Fowler, third edition. The short, practical guide to the subset of UML worth using, and the source of the sketch, blueprint, and programming-language distinction.
- The OMG Unified Modeling Language specification, version 2.5.1, for the definitive notation when a question needs settling.
- Peter Chen, "The Entity-Relationship Model: Toward a Unified View of Data", *ACM Transactions on Database Systems*, 1976.
- Simon Brown's C4 model documentation, for how UML class diagrams fit beneath system, container, and component diagrams.
- The Mermaid documentation for class, sequence, state, and entity relationship diagrams, and the PlantUML language reference.
- *Applying UML and Patterns*, Craig Larman, for using class and sequence diagrams to drive object design.
- Chapter 2 of this book for container diagrams, Chapter 4 for the line between HLD and LLD diagrams, Chapter 39 for indexing foreign keys, Chapter 59 for the saga that the cancellation sequence draws, Chapter 85 for the repository and aggregate behind the class diagram, Chapter 98 for diagrams under interview time pressure, and Chapters 87 to 96 for the case studies where every one of these diagrams is put to work.

---

**Next chapter: Chapter 87, Parking Lot.** The first LLD case study: requirements, entities, a class diagram, the patterns from Chapters 80 to 86 applied where they earn their place, concurrency for spot allocation, and the Java code for a parking lot that handles many entrances at once.
