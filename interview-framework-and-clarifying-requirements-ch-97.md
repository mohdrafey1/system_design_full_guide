# Chapter 97: The Framework and Clarifying Requirements

## 97.1 Problem Statement

The tracking platform runs a pilot: 400 parcel lockers in supermarkets and train stations. A courier deposits a parcel, the recipient gets a text with a six-digit code, types it into the locker's keypad, and a door opens. The design took two engineers three weeks, and it worked in every test.

On a Saturday afternoon in the pilot's fifth month, the mobile network operator that carries the lockers' cellular links has a regional outage lasting three hours and ten minutes.

**The lockers validate pickup codes by calling the central API.** No network, no validation, no open door.

**2,100 recipients stand in front of lockers that will not open.** Support receives 1,400 calls in the afternoon. Forty-one parcels contain prescription medication. The supermarket chain hosting the lockers asks, in writing, whether the pilot should continue.

**Nobody had asked the question "what happens when a locker is offline?"** The requirement was not hard. A locker can verify a code locally if it is given the right data in advance, and Chapter 100 shows how. But that changes the data model, the API, the device protocol, and the security design, and retrofitting it took four months.

The same failure happens in interviews, compressed into forty-five minutes.

A candidate is asked to "design a parcel locker network". By minute two they are drawing: an API gateway, a Cassandra cluster "because lockers are write heavy", a Kafka topic, a Redis cache. At minute nine they announce "ten million lockers, so about 500,000 writes per second". At minute thirty-one the interviewer asks the question from the Saturday afternoon: **"what happens when a locker loses its network connection?"**

The candidate's design has no answer. Every box assumes the locker is a thin client calling the cloud. There are fourteen minutes left, and redesigning the device protocol, the data model and the security scheme in fourteen minutes is not possible.

**The debrief reads:** "Technically fluent. Chose components before knowing what the system had to do. Scale estimate was off by three orders of magnitude (the real network is 30,000 sites, writes are a few hundred per second). Never found the central constraint. No hire."

**The candidate knew every technology on the board. What they lacked was a method**, and specifically the first ten minutes of one: finding out what the system must do, what it must survive, and how big it is, before deciding anything.

## 97.2 Why This Problem Exists

**Interview prompts are deliberately underspecified.** "Design a parcel locker network" is five words. The interviewer is not hiding the requirements to trick you; the requirements are the first thing being tested. A real project starts the same way, with a sentence from a product manager, and Chapter 5 shows what happens when that sentence is treated as a specification.

**Drawing feels like progress, and asking feels like stalling.** Under time pressure the instinct is to produce something visible. Two minutes of questions feels slower than two boxes on a whiteboard, so candidates skip the questions, and pay for it at minute thirty-one.

**The constraint that shapes the design is rarely the one in the prompt.** "Parcel locker" suggests a reservation problem. The constraint that actually shapes the architecture is that the devices are on unreliable cellular links. It only surfaces if you ask about the environment, not just the features.

**Scale estimates anchor everything after them,** and an unexamined guess anchors badly. Ten million lockers and 500,000 writes per second justify Cassandra and sharding; thirty thousand lockers and a few hundred writes per second justify a single PostgreSQL primary. **Being off by 2x changes nothing. Being off by 1000x changes every decision on the board.**

**Forty-five minutes is short and has no structure by default.** Without a plan, time drains into whatever the candidate finds interesting, usually the component they know best, and the phases that carry the most signal (failure handling, trade-offs) are the ones squeezed out at the end.

**And interviewers score signals, not diagrams.** A finished diagram for the wrong system scores lower than a half-finished diagram for the right one. The framework exists to produce the signals in order, within the time, with the requirements established first.

## 97.3 Real World Analogy

A good family doctor has a ten minute appointment.

**A bad doctor hears "I have a headache" and writes a prescription.** Fast, confident, and sometimes dangerously wrong, because a headache with a stiff neck and a fever is not a paracetamol problem.

**A good doctor takes a history first.** When did it start? Where exactly? Anything else: fever, vision changes, a recent fall? What medication are you on? Each question is chosen because one of its answers would change the treatment. Nobody asks about your favourite colour.

**Then vital signs:** temperature, blood pressure, pulse. A handful of numbers, taken quickly, that rule out whole categories of problem. A temperature of 39.5 changes everything; whether it is 37.1 or 37.2 changes nothing.

**Only then a diagnosis and a plan,** and a good doctor states what they are not treating today and when to come back.

The mapping is close:

| Doctor | Interview |
|---|---|
| Ten minute appointment | Forty-five minute interview, time boxed |
| History taking | Clarifying functional and non-functional requirements |
| "Any fever?" (the question that changes treatment) | "Can the locker be offline?" (the question that changes the design) |
| Vital signs | Back of the envelope estimates |
| Diagnosis and plan | API, data model, high level design |
| "Come back if it gets worse" | Failure handling and future improvements |

**The history is not a delay before the real work. It is the part of the work that decides whether the rest is correct.**

## 97.4 Simple Explanation

**The framework is nine phases in a fixed order, each with a time box and a concrete output written on the board.**

```
CLOCK   PHASE                                   OUTPUT ON THE BOARD          CH
0:00    1 Clarify functional requirements       actors, core flows, non-goals 97
0:04    2 Clarify non-functional requirements   targets that change design    97
0:07    3 Estimate scale                        QPS, storage, memory, the
                                                one number that matters       97
0:11    4 API design                            5 to 8 endpoints              98
0:15    5 Data model and storage                entities, access patterns     98
0:20    6 High level design                     component diagram             99
0:28    7 Deep dives: caching, scaling,         the two hard parts, solved    99
          the hard part
0:35    8 Reliability, failure, security        failure table, threat list   100
0:40    9 Trade-offs, future improvements       decision ledger, roadmap     101
0:45    end
```

**The order is not arbitrary.** Each phase consumes the output of the one before. The API is derived from the functional requirements. The data model is derived from the API's access patterns. The components are derived from the data model and the non-functional targets. Failure handling walks the components. Trade-offs are a review of the decisions already made. **Skipping a phase means a later phase is built on a guess.**

**This chapter covers phases 1 to 3, the first eleven minutes.** They produce four things:

```
1. WHAT it does      3 to 5 core flows, plus an explicit OUT OF SCOPE list
2. HOW WELL          the non-functional targets that change the architecture
3. HOW BIG           requests per second, storage, memory, at peak and in 3 years
4. THE CONSTRAINT    the one requirement or number that shapes everything else
```

**The fourth output is the one candidates miss.** Every good interview problem has a central constraint. For a URL shortener (Chapter 102) it is the read to write ratio. For WhatsApp (Chapter 103) it is persistent connections. For the parcel locker network it is two things together: **lockers must work offline, and in peak season the network is 94 percent full.** Find it, write it down, circle it, and refer back to it for the rest of the interview.

**And one rule governs every question you ask in phases 1 and 2:**

```
Ask a question only if at least one plausible answer would change
your design. If every answer leads to the same boxes, do not ask it.
```

## 97.5 Technical Deep Dive

### 97.5.1 The framework and its clock

The nine phases above are the original twelve interview steps (clarify, estimate, APIs, high level design, database, caching, scaling, reliability, failure handling, security, trade-offs, future improvements) folded into the shape of a real interview. They also follow the six HLD decisions of Chapter 2, with the non-functional pass split into its three concerns.

**Three clock checkpoints, and what to do if you miss them:**

| Checkpoint | Should be done | If you are late |
|---|---|---|
| **0:11** | Requirements written, estimates done, constraint circled | Stop asking. State remaining assumptions in one sentence each and move on |
| **0:20** | API and data model on the board | Collapse the API to the three core endpoints; draw the schema for the hot table only |
| **0:35** | Diagram complete, one deep dive finished | Skip the second deep dive. Failure handling carries more signal than a second optimisation |

**Say the plan out loud at the start.** Thirty seconds: "I'll spend about ten minutes on requirements and scale, then APIs and data, then the architecture, then failure and trade-offs. Stop me if you'd like to go deeper anywhere." This does two things. It shows the interviewer you have a method, and it gives them permission to redirect you early instead of waiting while you go the wrong way.

**The interviewer can and will redirect.** "Let's skip the API, I'm more interested in how you'd handle reservations." That is not a failure of the framework; it is information about what they are scoring. Follow them, and keep the remaining phases in order.

### 97.5.2 What the interviewer is actually scoring

Most large companies score design interviews along four or five axes. The labels differ; the substance is consistent.

| Signal | What it looks like | Framework phase that produces it |
|---|---|---|
| **Problem navigation** | Turns a vague prompt into a scoped problem; finds the central constraint | 1, 2, 3 |
| **Solution design** | A coherent architecture that satisfies the requirements | 4, 5, 6 |
| **Technical depth** | Goes deep on the hard part with mechanisms, not names | 7 |
| **Operational maturity** | Failure modes, recovery, security, observability | 8 |
| **Judgement and communication** | Trade-offs stated with costs; explains while designing | 9, and throughout |

**Two consequences follow.** First, the first eleven minutes produce a whole scoring axis, so rushing them forfeits a fifth of the evaluation before any design exists. Second, depth is scored on the hard part, not on every part, so knowing which part is hard (phase 1 to 3's fourth output) determines where your depth gets spent.

**Seniority shifts the weighting.** A junior candidate is expected to produce a working design with prompting. A senior candidate is expected to drive the conversation, find the constraint unprompted, and raise failure and trade-offs without being asked. The framework is the same; what changes is how much of it the interviewer has to pull out of you.

### 97.5.3 Clarifying functional requirements

**Goal: three to five core flows, each a sentence, plus an explicit out of scope list.** Chapter 5 is the full treatment; this is the interview-sized version.

**The question bank, in order:**

```
1. WHO uses it?            list every actor, including machines
2. WHAT do they do?        the core flows, one verb each
3. WHICH flows matter most? pick 3 to 5; everything else is out of scope
4. WHAT is explicitly OUT?  say it, write it, get a nod
5. ANY special flows?       expiry, cancellation, admin, abuse
```

**Actors first, because each actor implies an interface.** Missing an actor means missing an API, a security boundary, and a failure mode. In the locker problem, candidates list "user" and "courier" and forget the locker itself, which is an actor with its own protocol, its own connectivity, and its own trust level.

**The worked dialogue,** compressed. This is what four minutes of good questions sounds like:

```
INTERVIEWER: Design a parcel locker network.

CANDIDATE:   Before I draw anything I'd like about ten minutes on what it
             must do and how big it is. First, who are the actors? I'm
             thinking recipients, couriers, the lockers themselves, and
             someone choosing the locker. Is that a shopper at checkout?

INTERVIEWER: Yes. Merchants integrate with us, and at checkout the
             shopper picks a locker near them.

CANDIDATE:   So the flows I'm hearing: search lockers near a point;
             reserve space when the order ships; courier deposits;
             recipient is notified and collects with a code. What
             happens to a parcel nobody collects?

INTERVIEWER: After 72 hours it expires and a courier takes it back.

CANDIDATE:   Do parcels come in sizes, and do compartments?

INTERVIEWER: Three sizes: small, medium, large.

CANDIDATE:   Customer returns dropped into lockers, payments, courier van
             routing, the hardware itself: can I treat those as out of
             scope for now and come back to returns at the end?

INTERVIEWER: That's fine.
```

**Notice what the candidate did:** proposed actors rather than asking an open question, restated the flows to get a confirmation, asked about the lifecycle end (expiry), asked about sizes because they change the data model, and **named the non-goals explicitly**, parking one (returns) as a future improvement to raise in phase 9.

**Proposing beats asking open questions.** "Who are the actors?" gets a vague answer and costs a minute. "I'm thinking recipients, couriers, lockers and a shopper at checkout, is that right?" gets a yes or a correction in ten seconds and shows you have already started thinking.

### 97.5.4 Clarifying non-functional requirements

**Goal: the handful of targets that change the architecture.** Chapter 6 is the full treatment. In an interview, filter ruthlessly by the rule in Section 97.4.

**The questions that most often change a design:**

| Question | Why it changes the design |
|---|---|
| **What must never be wrong?** (per operation) | Decides strong vs eventual consistency per flow (Chapters 18, 19) |
| **What may be stale, and how stale?** | Decides where caches and replicas are allowed (Chapters 33, 47) |
| **What must keep working when X fails?** | Decides offline modes, fallbacks, redundancy (Chapter 13) |
| **How fast must the user-facing step be?** | Decides what is on the synchronous path (Chapter 7) |
| **What must never be lost?** | Decides durability, write paths, event logs (Chapter 12) |
| **Who must not be able to do what?** | Decides authentication, authorization, threat model (Chapter 66) |
| **Any regulatory or regional constraints?** | Decides data residency, retention, audit |

**Ask them per operation, not per system.** "Should it be consistent?" has no useful answer. "Can two shipments be promised the last medium compartment at the same locker?" has a precise one: no, never. "Can the checkout search show a locker as available when it filled up twenty seconds ago?" has a different precise one: yes, as long as the reservation catches it.

**The worked dialogue, continued:**

```
CANDIDATE:   The lockers: how are they connected, and what happens when a
             locker loses connectivity?

INTERVIEWER: Cellular. Outages of minutes are common, hours happen.
             Recipients still expect to collect.

CANDIDATE:   So pickup and deposit must work with the locker offline for
             hours. That's the biggest constraint so far; I'll circle it.
             Can we ever promise the same space twice?

INTERVIEWER: No. A parcel arriving at a full locker is expensive. It goes
             back to the depot.

CANDIDATE:   And the checkout search, can it be slightly stale?

INTERVIEWER: A little. Shoppers shouldn't see a full locker as open often.

CANDIDATE:   I'll assume search may lag by up to 30 seconds, with the
             reservation as the source of truth. How fast should the door
             open after the code is typed?

INTERVIEWER: People are standing there. A couple of seconds.

CANDIDATE:   And custody: if a parcel goes missing we need to prove who
             deposited and who collected?

INTERVIEWER: Yes. Claims depend on it.
```

**Every answer here changes a box.** Offline operation moves code verification onto the device (Chapter 100). No double booking puts reservations on a strongly consistent store (Chapter 98). Thirty seconds of staleness permits a cache for search (Chapter 99). Two seconds at the door rules out any synchronous cloud call on the pickup path even when online, because cellular round trips plus a backend call can exceed it at the tail. Custody evidence demands an append-only event log that never loses a write.

**When the interviewer says "you decide",** decide out loud with a number and a reason: "I'll take 99.95 percent for the reservation API because a failed reservation loses a sale, and 99.9 percent for search because the merchant can fall back to home delivery." A stated assumption with a reason scores; a shrug does not.

### 97.5.5 Estimating scale in four minutes

**Goal: order-of-magnitude numbers for requests per second, storage, memory and bandwidth, at peak and with growth, plus the one number that changes the design.** Part 2 (Chapters 75 to 79) teaches each calculation in depth. In the interview, the method is a fixed sequence:

```
1. Ask for or assume the drivers    users, sites, items per day
2. Requests per second              per day / 100,000  (86,400 rounded)
3. Peak                             x daily peak factor x seasonal factor
4. Growth                           x growth over the planning horizon
5. Storage                          rows x bytes x retention
6. Memory                           what must be hot, and does it fit?
7. Bandwidth                        only if payloads are large
8. Circle the number that matters
```

**Round aggressively and say so.** A day is 100,000 seconds. A year is 400 days if it makes the arithmetic easier. Interviewers do not check your arithmetic to the digit; they check that the order of magnitude is right and that you know what it implies.

**The drivers, from the interviewer or assumed:**

```
CANDIDATE:   How many locker sites, and how big?
INTERVIEWER: About 30,000 sites, averaging 80 compartments.
CANDIDATE:   Parcels per day?
INTERVIEWER: A million on a normal day. Peak season is about two and a
             half times that.
CANDIDATE:   I'll assume 3x growth over three years, and that shoppers run
             about 20 locker searches for every parcel actually shipped,
             since most browse and abandon. Does that sound reasonable?
INTERVIEWER: Fine.
```

**The estimate, as it should appear on the board:**

```
SEARCH      20M/day / 100k s              =    200/s average
            x 4 evening peak              =    800/s
            x 2.5 peak season             =  2,000/s
            x 3 growth                    =  6,000/s    -> design for 10k/s

RESERVE     1M/day / 100k s               =     10/s average
            x 5 (orders ship in batches)  =     50/s
            x 2.5 x 3                     =   ~400/s    -> tiny; the issue is
                                                          contention, not volume

DEVICES     30,000 lockers, heartbeat every 30 s = 1,000/s, constant
            -> the LARGEST write stream is machines, not people

READ:WRITE  search 200/s : reserve 10/s   =  ~20:1, cacheable reads
```

**Then occupancy, which is the estimate that changes the design.** A compartment is held from the moment a parcel is reserved (when it goes out for delivery, about four hours before deposit) until the recipient collects (about eighteen hours on average). Little's Law says the number of things in a system equals the arrival rate times the time each one stays:

```
OCCUPANCY   holds in system = arrival rate x hold time        (Little's Law)
            hold time = 4 h reserved-but-empty + 18 h dwell = 22 h = ~0.9 day

            normal day:  1.0M/day x 0.9 = 0.9M  of 2.4M compartments =  38%
            peak season: 2.5M/day x 0.9 = 2.25M of 2.4M compartments =  94%

            94% across the network means the popular urban lockers are
            at 100% for days at a time.                    <- CIRCLE THIS
```

**This number reshapes phases 4 to 9.** At 38 percent, a stale search result almost never matters, because there is nearly always space. At 94 percent, a search result that says "available" for a full locker is wrong often, and every wrong one is a failed checkout. It drives banded availability in the API (Chapter 98), event-driven cache updates instead of a TTL (Chapter 99), short reservation holds and expiry tuning (Chapter 100), and overbooking as a future improvement (Chapter 101). **No other estimate on the board changes as much.**

A two-line check you can run before the interview to keep the arithmetic honest:

```java
// Little's Law occupancy check. Run it with peak inputs, not averages:
// capacity problems only exist at peak.
record LockerLoad(double parcelsPerDay, double holdHours, long compartments) {
    double utilisation() {
        double concurrentHolds = parcelsPerDay * (holdHours / 24.0);
        return concurrentHolds / compartments;
    }
}
// new LockerLoad(1_000_000, 22, 2_400_000).utilisation()  -> 0.38
// new LockerLoad(2_500_000, 22, 2_400_000).utilisation()  -> 0.95
```

**Storage, memory and bandwidth, quickly:**

```
STORAGE     parcel record ~1 KB x 1M/day        = 1 GB/day   = ~365 GB/yr
            custody events 6 x 300 B per parcel  = 1.8 GB/day = ~650 GB/yr
            heartbeats 1,000/s x 200 B           = 17 GB/day  -> NOT in the
                                                   main database; time-series
                                                   store, 30 day retention
            hot working set: 90 days of parcels  = ~90 to 270 GB over 3 yrs
                                                 -> one PostgreSQL primary

MEMORY      availability map: 30k sites x ~100 B = 3 MB
                                                 -> fits in every instance

BANDWIDTH   search reply ~4 KB x 10k/s           = 40 MB/s at design peak
                                                 -> unremarkable
```

**Each line ends with an implication, not just a number.** "365 GB per year" is a number. "One PostgreSQL primary is fine for years, so no sharding in v1" is an implication, and implications are what the interviewer is scoring. The 3 MB line is the most useful of all: **the entire availability dataset fits in memory on every search instance**, which Chapter 99 exploits directly.

### 97.5.6 The requirements sheet

At 0:11 the left side of the board should look like this, and it stays visible for the rest of the interview:

```
PARCEL LOCKER NETWORK                                 written by 0:11

ACTORS   shopper (via merchant checkout), courier, recipient,
         LOCKER DEVICE, ops staff

FUNCTIONAL (v1)
 F1  search lockers near a point with space for a size (S/M/L)
 F2  reserve capacity at a locker when a shipment goes out
 F3  courier deposits; locker assigns and opens a compartment
 F4  recipient notified with a pickup code; code opens the door
 F5  uncollected after 72 h -> expire; courier retrieves for return
OUT OF SCOPE  drop-off returns (revisit at end), payments, van routing,
              hardware, merchant billing

NON-FUNCTIONAL
 N1 (*)  deposit and pickup work with the locker OFFLINE for hours
 N2      never promise the same capacity twice   -> strongly consistent
 N3      search may lag up to 30 s; reservation is the source of truth
 N4      door opens < 2 s after a valid code     -> no cloud call on path
 N5      custody events never lost               -> append-only, durable
 N6      codes unguessable; only the right door opens
 N7      reservation API 99.95%, search 99.9%

SCALE
 30k sites x 80 = 2.4M compartments; 1M parcels/day, 2.5x season, 3x growth
 search 10k/s design peak; reserve ~400/s; devices 1,000/s constant
 storage ~1 TB/yr total; availability map 3 MB
 (*) OCCUPANCY 94% IN PEAK SEASON
```

**The asterisks mark the central constraint.** Everything from Chapter 98 onward is checked against this sheet. When the interviewer asks "why did you do that?", the best answer points at a line on it.

### 97.5.7 Handling difficult answers

**"I don't know, what do you think?"** Propose a number with a reason, and move on. Never stall waiting for permission.

**"It needs to be infinitely scalable."** Translate it: "I'll design for 10x today's peak, with a clear path beyond that, and I'll point out what breaks first." No system is infinitely scalable, and saying so politely is a signal of maturity.

**"Everything must be strongly consistent and highly available."** Point at the operations: "For reservations I'll choose consistency over availability, so during a partition we refuse reservations rather than double book. For search I'll choose availability. Is that the right split?" This is Chapter 14 applied per operation, and it is the conversation the interviewer was hoping for.

**The interviewer gives no numbers at all.** Derive them from something both of you know. "If this is a country of 60 million people and 1 in 60 receives a locker parcel per day, that's a million parcels a day." A derivation is more convincing than a number pulled from nowhere, and it can be corrected.

**You realise at minute 20 that a requirement was missed.** Say so, add it to the sheet, and state the change it forces. This is not a failure. Silently ignoring it is.

## 97.6 Architecture Diagram

The framework as a pipeline, with what each phase hands to the next:

```mermaid
graph LR
    P1[1 Functional<br/>actors, flows,<br/>non-goals] --> P2[2 Non-functional<br/>targets per operation]
    P2 --> P3[3 Estimates<br/>QPS, storage, memory<br/>THE NUMBER]
    P3 --> P4[4 API<br/>one endpoint per flow]
    P4 --> P5[5 Data model<br/>access patterns first]
    P5 --> P6[6 High level design<br/>components]
    P6 --> P7[7 Deep dives<br/>caching, scaling,<br/>the hard part]
    P7 --> P8[8 Failure and security<br/>walk every box]
    P8 --> P9[9 Trade-offs and<br/>future improvements]
    P3 -.->|central constraint<br/>checked at every phase| P9
```

```
 0:00          0:07        0:11      0:15      0:20         0:28      0:35       0:40     0:45
  |  1 FUNC  |  2 NFR  |  3 EST  |  4 API  |  5 DATA  |  6 HLD   | 7 DEEP  | 8 FAIL  | 9 T/O |
  |  actors  | targets | QPS,    | one     | access   | boxes,   | cache,  | walk    | ledger|
  |  flows   | per op  | storage,| endpoint| patterns | sync vs  | scale,  | every   | road- |
  |  non-    |         | memory, | per     | then     | async    | the hard| box;    | map   |
  |  goals   |         | THE     | flow    | schema   |          | part    | threats |       |
  |          |         | NUMBER  |         |          |          |         |         |       |
  +----------+---------+----+----+---------+----------+----------+---------+---------+-------+
                            |
             central constraint, circled, checked at every later phase
             "offline lockers" + "94% full in peak season"

  CHAPTER 97 ----------------+ CHAPTER 98 --------+ CH 99 -----------+ CH 100 --+ CH 101 +
```

The worked problem's context diagram at the end of phase 3 (Chapter 2's level 1 view: the system as one box, with its actors):

```mermaid
graph LR
    S[Shopper at checkout] --> M[Merchant platform]
    M -->|search, reserve| LN[Parcel locker network]
    CO[Courier app] -->|deposit, retrieve| LN
    R[Recipient] -->|code at keypad| L[Locker device<br/>cellular, often OFFLINE]
    L <-->|sync, events| LN
    LN -->|pickup code| NP[Notification platform]
    LN -->|custody events| TP[Tracking platform]
    OPS[Ops console] --> LN
```

```
   shopper -> merchant platform --search, reserve-->  +----------------------+
                                                      |                      |
   courier app ---------deposit, retrieve-----------> |  PARCEL LOCKER       | --> notification platform
                                                      |  NETWORK             |      (pickup codes)
   recipient --code--> LOCKER DEVICE <==sync=======>  |                      | --> tracking platform
                       (cellular, OFFLINE for hours)  |                      |      (custody events)
   ops console -------------------------------------> +----------------------+

   Five actors. The one most candidates forget is the locker itself.
```

## 97.7 Request Flow

The first eleven minutes as an exchange. The candidate drives; the interviewer confirms, corrects, and supplies numbers.

```mermaid
sequenceDiagram
    participant C as Candidate
    participant I as Interviewer

    I->>C: Design a parcel locker network
    C->>I: Plan: 10 min requirements and scale, then API, data, design, failure, trade-offs
    C->>I: Actors: shopper via merchant, courier, recipient, locker device. Right?
    I-->>C: Yes
    C->>I: Flows: search, reserve, deposit, notify and collect. What if nobody collects?
    I-->>C: Expires after 72 h, courier retrieves
    C->>I: Returns, payments, routing, hardware out of scope?
    I-->>C: Fine
    Note over C: 0:04 functional done
    C->>I: How are lockers connected? What if offline?
    I-->>C: Cellular. Hours of outage happen. Must still work
    Note over C: circles N1: OFFLINE
    C->>I: Can capacity be promised twice? Can search be stale?
    I-->>C: Never twice. Search a little stale is fine
    Note over C: 0:07 non-functional done
    C->>I: Sites, compartments, parcels per day, seasonality?
    I-->>C: 30k sites, 80 each, 1M/day, 2.5x season
    C->>I: Assuming 3x growth and 20 searches per parcel
    Note over C: estimates on the board, occupancy 94% at peak
    C->>I: Two constraints drive this: offline lockers and 94% peak occupancy. Moving to the API
    Note over C,I: 0:11 checkpoint met
```

1. **The candidate announces the plan,** so the interviewer can redirect early.
2. **Questions are proposals,** confirmed or corrected in seconds.
3. **Non-goals are stated and agreed,** with one parked for the end.
4. **Non-functional questions are asked per operation,** and the central constraint is circled the moment it appears.
5. **Numbers are requested, then assumptions are stated** for anything not given.
6. **The phase ends with a one-sentence summary of the constraint,** which becomes the thread running through the rest of the interview.

## 97.8 Internal Components

The parts of the first eleven minutes, and how each one fails:

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Plan statement | Shows method, invites redirection | Absent, so the interviewer cannot steer you | Thirty seconds, at the very start |
| Actor list | Each actor implies an interface and a trust boundary | Machines forgotten (the locker) | Ask "what else talks to this system?" |
| Core flows | What the API will be derived from | Twelve flows, so nothing gets designed deeply | Three to five, one sentence each |
| Out of scope list | Bounds the problem | Unstated, so the interviewer assumes you forgot | Say it, write it, get a nod |
| Non-functional targets | Decide consistency, caching, offline, durability | Asked per system, so answers are useless | Ask per operation |
| Central constraint | Focuses depth on the hard part | Never identified | Circle it, restate it at 0:11 |
| Drivers | Sites, users, items per day | Invented without saying so | Ask first, then state assumptions |
| QPS with peak and growth | Sizes the compute and storage | Average only | Daily peak x seasonal x growth |
| Storage and memory | Decides sharding and caching | Totals with no implication | End every line with "so..." |
| Requirements sheet | The reference for the whole interview | Erased or buried | Left side of the board, kept visible |
| Clock checks | Protect the later phases | Requirements run to minute 20 | Hard checkpoint at 0:11 |

## 97.9 Production Example

**Amazon's "working backwards" process** starts a product with a press release and an FAQ, written before any design, describing what the customer experiences and answering the hard questions. It is phase 1 institutionalised: the functional requirements and non-goals are fixed in prose before anyone is allowed to draw boxes. The FAQ's internal section is where non-functional questions and constraints are confronted early, when changing them costs a sentence.

**Google's design doc culture,** as described publicly by its engineers, puts "Context and scope" and "Goals and non-goals" at the top of every design document. The non-goals section is explicit for the reason Section 97.5.3 gives: a goal nobody wrote down as out of scope is a goal somebody assumes you will deliver.

**Jeff Dean's "Numbers Everyone Should Know"**, the latency table circulated from his talks on building large systems at Google, is the canonical justification for back of the envelope estimation. His point was not the specific values, which change with hardware, but that a designer who knows them to an order of magnitude can reject a bad design in a minute of arithmetic instead of a month of building.

**Google's SRE practice of defining SLOs before building** is phase 2 in production form: availability and latency targets are agreed per user-facing operation, and they then determine redundancy, caching and alerting. *The Site Reliability Workbook* walks through choosing SLIs per operation rather than per system, which is exactly the per-operation questioning in Section 97.5.4.

**Parcel locker operators in practice** design their devices to operate locally when connectivity drops, because lockers sit in basements, stations and car parks where cellular coverage is poor. It is the physical-world version of the central constraint, and it is why the worked problem in this Part is a good one: the constraint is invisible from the prompt and obvious from one question.

## 97.10 Advantages

- **Produces a whole scoring axis** (problem navigation) in the first eleven minutes.
- **Finds the central constraint early,** while acting on it is still cheap.
- **Anchors every later decision to a written requirement,** so "why?" always has an answer.
- **Prevents 1000x estimation errors,** which silently invalidate every later choice.
- **Gives the interviewer a plan to steer,** turning the interview into a collaboration.
- **Protects the later phases** with clock checkpoints, so failure and trade-offs are not squeezed out.
- **Transfers directly to real work:** the same sheet is the first page of a design document.

## 97.11 Limitations

- **Costs a quarter of the interview** before anything is drawn, which feels slow and can look slow if done without purpose.
- **Questions can become a stall** when asked without a design consequence in mind.
- **Estimates rest on assumptions,** and a confidently wrong assumption anchors as badly as no estimate.
- **The interviewer may not want it:** some prefer to supply requirements in a block and go straight to design.
- **A fixed clock is a guide, not a law.** Some problems need longer on requirements (an ambiguous product), some shorter (a well-known system).
- **It does not replace knowledge.** A perfect requirements phase followed by a weak design still fails.

## 97.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Ten minutes on requirements and scale | Right problem, right size, constraint found | Less time for design | Correct design for the wrong problem |
| Proposing rather than asking | Fast confirmations; shows thinking | Risk of anchoring the interviewer to your guess | Slow, open-ended answers |
| Per-operation consistency questions | Precise targets | More questions | "Should it be consistent?" with no usable answer |
| Explicit out of scope list | Bounded problem, no false expectations | Something you dropped may be scored | Interviewer assumes you forgot |
| Rounded estimates | Fast, focused on magnitude | Imprecision | Four minutes of long division |
| Peak and growth factors | Design survives real load | Risk of over-engineering if inflated | A design sized for an average day |
| Hard 0:11 checkpoint | Later phases protected | Some requirements stay assumptions | Requirements run to minute 20 |

The trade at the centre: **you spend a quarter of the interview before drawing anything, in exchange for the certainty that what you draw is the right thing.** A candidate who refuses that trade gets more time to design, and spends it designing for ten million lockers and an always-on network.

## 97.13 Common Mistakes

- **Drawing in the first two minutes,** before a single requirement is confirmed.
- **Asking questions with no design consequence** ("what language is the app written in?").
- **Forgetting machine actors** such as devices, partner systems and schedulers.
- **Listing twelve features** and designing none of them deeply.
- **Never stating what is out of scope.**
- **Asking "should it be consistent and available?"** for the whole system instead of per operation.
- **Estimating averages only,** with no peak or seasonal factor.
- **Inventing numbers silently** instead of stating them as assumptions.
- **Numbers with no implication:** "365 GB per year" with no "so one primary is fine".
- **Long division on the whiteboard.** Round to powers of ten.
- **Missing the central constraint,** and spending the deep dive on a part that was never hard.
- **Erasing the requirements** to make room for the diagram.
- **Running requirements to minute 20,** leaving no time for failure handling.

## 97.14 Interview Questions

These are questions interviewers ask about the opening phase itself, or prompts used to test it:

1. You are asked to design a parcel locker network. What are your first five questions, and why each?
2. How do you decide which clarifying questions are worth asking?
3. Which non-functional requirement most changes this design, and how did you find it?
4. Estimate the requests per second for the locker search. Show peak and growth.
5. Why is occupancy, not QPS, the most important estimate here?
6. The interviewer says "make it as scalable as possible". How do you respond?
7. The interviewer gives you no numbers. How do you estimate?
8. What do you put out of scope, and why say it out loud?
9. How would your design change if lockers were always online?
10. You realise at minute 25 that you missed a requirement. What do you do?
11. How does the weighting of this phase differ for a junior and a senior candidate?

## 97.15 Production Best Practices

- **State the plan in the first thirty seconds,** with the phases and rough timing.
- **Propose actors and flows,** then ask for confirmation.
- **Include machines as actors:** devices, partner systems, scheduled jobs.
- **Limit the core to three to five flows,** each one sentence.
- **Write the out of scope list,** and park one item for future improvements.
- **Ask non-functional questions per operation,** filtered by "would any answer change the design?".
- **Ask for drivers, then state assumptions** with a reason for each.
- **Estimate peak, season and growth,** not averages.
- **Round to powers of ten,** and use 100,000 seconds per day.
- **End every number with its implication.**
- **Look for the estimate that changes the design,** often occupancy, fan-out, or working set size, not raw QPS.
- **Circle the central constraint** and restate it before moving on.
- **Keep the requirements sheet visible** for the whole interview.
- **Hit the 0:11 checkpoint,** converting open questions into stated assumptions if needed.

## 97.16 Summary

The framework is nine phases in a fixed order with a clock: clarify functional requirements, clarify non-functional requirements, estimate scale, design the API, design the data model, draw the high level design, deep dive into caching, scaling and the hard part, walk failure handling and security, and close with trade-offs and future improvements. The order matters because each phase consumes the output of the previous one, and skipping a phase means a later one is built on a guess. Three checkpoints, at 0:11, 0:20 and 0:35, protect the later phases, which carry heavy signal and are the ones squeezed out when the early phases overrun.

**This chapter covered the first eleven minutes,** and Section 97.1 shows what skipping them costs, twice. The pilot's lockers validated codes online because nobody asked what happens offline, and a three-hour network outage stranded 2,100 recipients. The candidate drew Cassandra and Kafka at minute two, estimated a thousand times the real scale, and met the offline question at minute thirty-one with no time to recover. Both had the technical skill; both lacked the questions.

**The functional phase produces actors, three to five core flows, and an explicit out of scope list.** Proposing rather than asking open questions makes it fast. Including machine actors, especially the locker device itself, is what surfaces the interfaces candidates miss. **The non-functional phase produces the targets that change the architecture,** asked per operation: reservations must never double book, search may be thirty seconds stale, pickup must work offline and open the door within two seconds, custody events must never be lost. Every one of those answers moves a box later.

**The estimation phase produces numbers with implications.** For the locker network: search peaks around 10,000 requests per second at three years, reservations a few hundred, devices a constant 1,000 heartbeats per second, storage around a terabyte a year, and an availability map of 3 MB that fits in memory everywhere. **But the number that changes the design is occupancy:** by Little's Law, peak season holds 2.25 million parcels in 2.4 million compartments, 94 percent full. That single figure is why search staleness matters, why reservations must be short, and why overbooking becomes a future improvement.

**Every good problem has a central constraint,** and finding it is the most valuable output of the first eleven minutes. For this one it is offline lockers in a network that is nearly full at peak. Circle it, keep it on the board, and check every later decision against it. The next four chapters build the rest of the interview on exactly that sheet.

## 97.17 Quick Revision Notes

- **Nine phases, 45 minutes:** functional (0:00), non-functional (0:04), estimates (0:07), API (0:11), data (0:15), HLD (0:20), deep dives (0:28), failure and security (0:35), trade-offs (0:40).
- **Checkpoints at 0:11, 0:20, 0:35.** Late? Convert questions to assumptions and move.
- **State the plan in thirty seconds** at the start.
- **Ask only questions whose answers would change the design.**
- **Propose, then confirm.** Faster than open questions.
- **Actors include machines.** The locker device is an actor.
- **3 to 5 core flows; explicit OUT OF SCOPE.**
- **Non-functional questions per operation:** what must never be wrong, what may be stale, what must keep working when X fails.
- **Estimate: drivers -> per day / 100k -> x peak x season x growth -> storage -> memory.**
- **Every number ends with "so...".**
- **Find the number that changes the design.** Here: **occupancy 94% at peak** (Little's Law).
- **Central constraint:** offline lockers plus near-full network. Circle it.

## 97.18 Mini Quiz

1. Why does the framework put API design after estimation and before the data model?
2. What makes a clarifying question worth asking?
3. Why is the locker device listed as an actor?
4. Why ask non-functional questions per operation rather than for the whole system?
5. Search averages 200 per second today. Why design for 10,000?
6. Why is occupancy the most important estimate for this problem?
7. You reach minute 16 still asking questions. What do you do?

**Answers**

1. Because each phase consumes the output of the previous one. Estimation must come before the API because the numbers decide what the API needs (for example, whether search returns exact counts or bands, and whether pagination matters), and the API must come before the data model because the data model is derived from the access patterns the endpoints imply. Designing tables first is how candidates end up with a schema that cannot serve the queries the product needs, such as a locker table storing compartments as a JSON blob that cannot answer "which lockers near this point have a free medium compartment" without scanning everything. Writing the endpoints first makes every access pattern concrete, so the schema can be designed to serve them.

2. That at least one plausible answer would change the design. "Can the locker be offline?" passes: yes means verification on the device, a sync protocol and local event logs; no means a simple online call. "Which programming language does the app use?" fails, because no answer moves a box. Applying the filter keeps the clarifying phase to a few minutes and makes every question visibly purposeful, which is itself a signal. It also tells you what to do with each answer: if a question passed the filter, its answer belongs on the requirements sheet with the design consequence written beside it.

3. Because every actor implies an interface, a trust level and a set of failure modes, and the locker has all three in a form unlike any human user. It has its own protocol for syncing manifests and uploading events, it must be authenticated as a device rather than a person, and it has the system's most important failure mode: losing connectivity for hours while people stand in front of it. Candidates who list only "users and couriers" design the locker as a thin client calling the cloud, which is precisely the design that failed in Section 97.1. Naming it as an actor in minute one is what makes the offline question occur to you at all.

4. Because the honest answers differ by operation, and a system-wide answer is either useless or wrong. Reservations must never double book, so they need a strongly consistent store and should refuse writes during a partition rather than risk two promises. Search can tolerate thirty seconds of staleness, so it can be served from a cache or an in-memory copy. Pickup must work with no network at all. Asking "should the system be consistent?" forces the interviewer to pick one answer for all three, which produces either an over-engineered search or an unsafe reservation path. Per-operation questions produce precise targets, which is Chapter 14's trade-off made concrete.

5. Because the design has to survive the worst realistic hour over its planning horizon, not the average one. The average of 200 per second becomes about 800 in the evening shopping peak, about 2,000 on a peak-season evening, and about 6,000 after three years of growth at three times. Rounding up to 10,000 adds headroom for estimation error and unexpected spikes such as a merchant promotion. The resulting figure is still modest, which is itself the useful conclusion: a handful of stateless instances serving from memory handle it, so search needs no exotic technology, and the interesting problems in this system lie elsewhere.

6. Because it is the figure that changes the behaviour of the system, while the throughput figures turn out to be small. By Little's Law, the number of parcels holding compartments is the arrival rate times the hold time. With a hold of about 0.9 days, a normal day of one million parcels occupies 38 percent of 2.4 million compartments, while a peak-season day of 2.5 million occupies 94 percent, and because demand is uneven the popular urban lockers are completely full. At 38 percent, stale availability barely matters; at 94 percent it causes frequent failed reservations. That single number drives banded availability in the API, event-driven cache updates, short reservation holds, expiry tuning and overbooking, which is more design consequence than every QPS estimate combined.

7. Stop asking and convert. List the remaining open points as assumptions in one sentence each ("I'll assume pickup codes are numeric and the expiry is 72 hours"), restate the central constraint, and move to the API. The time already spent cannot be recovered, and every further minute comes out of the failure handling and trade-off phases, which carry strong signal and cannot be rushed convincingly. Interviewers are generally comfortable with stated assumptions, and they will correct any that matter. What they cannot score is a failure handling discussion that never happened because the clock ran out.

## 97.19 Hands-on Exercise

**Part 1: time yourself cold.** Set a timer for eleven minutes and run phases 1 to 3 for "design a price alert service" (users set a target price on a product and are notified when it drops below). Record yourself. Count the questions that had no design consequence.

**Part 2: find the actors.** For the price alert service, list every actor including machines (price feeds, scrapers, the notification platform). For each, write the interface it implies and one way it can fail.

**Part 3: rewrite questions as proposals.** Take every open question from Part 1 and rewrite it as a proposal the interviewer can confirm in five seconds. Rerun the phase and compare the time taken.

**Part 4: per-operation targets.** For the locker network, write the consistency, staleness, latency and availability target for each of F1 to F5. Then do the same for the price alert service.

**Part 5: estimate and circle.** Produce the full estimate block for the price alert service with peak, season and growth. Find the number that changes the design (hint: how many alerts must be evaluated when one popular product's price changes?).

**Part 6: change one answer.** Rerun the locker requirements with one answer changed: lockers are always online. List every later decision in Chapters 98 to 100 that would change. Then change a different answer: occupancy at peak is 40 percent. List what changes now.

**Part 7: the hostile interviewer.** Have a partner play an interviewer who answers "you decide" to every question. Practise proposing numbers with reasons and moving on within the 0:11 checkpoint.

**Part 8: write the sheet.** Produce the final requirements sheet for the price alert service in the format of Section 97.5.6, with the central constraint marked.

## 97.20 Further Reading

- *System Design Interview: An Insider's Guide*, Alex Xu, chapters on the framework and back of the envelope estimation.
- Jeff Dean, "Designs, Lessons and Advice from Building Large Distributed Systems" (LADIS 2009 keynote), for the numbers every engineer should know.
- Malte Ubl, "Design Docs at Google", for context, scope, goals and non-goals.
- Colin Bryar and Bill Carr, *Working Backwards*, for Amazon's press release and FAQ process.
- *The Site Reliability Workbook*, Google, chapter on implementing SLOs, for per-operation targets.
- John Little's original result on queueing ("A Proof for the Queuing Formula: L = λW", 1961), and any operations research text, for Little's Law.
- Chapters 5 and 6 of this book for functional and non-functional requirements in depth, Chapter 2 for the six HLD decisions this framework expands, Chapter 14 for per-operation consistency trade-offs, and Chapters 75 to 79 for every estimation technique used here.

---

**Next chapter: Chapter 98, API and Database Design in an Interview.** Phases 4 and 5 of the same interview: turning the requirements sheet into five endpoints and a schema derived from access patterns, and why the last medium compartment at a busy station locker decides what the database must guarantee.
