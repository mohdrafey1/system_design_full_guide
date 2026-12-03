# Chapter 101: Trade-offs and Future Improvements

## 101.1 Problem Statement

The locker network's second peak season arrives with 6,000 sites. Chapter 97's occupancy estimate said the network would run at about 94 percent, and it does. Urban lockers sit at 100 percent for days at a time.

Operations proposes an obvious lever. **Shorten the pickup window from 72 hours to 48 for the peak weeks.** Most recipients collect within a day; the long tail of slow collectors holds compartments that new parcels need. Modelling on the pilot's own dwell data shows that a 48-hour window cuts average dwell from 18 hours to about 15, total hold time from 22 hours to 19, and peak occupancy from 94 percent to about 82.

**They cannot do it.** The 72-hour window is a constant in the locker firmware: the keypad itself refuses codes after 72 hours, computed on the device. Changing it means a firmware release, and a staged over-the-air rollout to 6,000 lockers on cellular links, with the canary stages that firmware for a door-opening device demands, takes six weeks. **Peak season is three weeks long.**

**41,000 parcels are redirected to home delivery** over those three weeks because their chosen locker was full, at a cost per parcel well above a locker drop, and with merchants asking why the locker option keeps disappearing at checkout.

**Nobody made a mistake in the code.** The mistake was a decision whose cost nobody stated: putting a business policy into firmware made it a decision that could not be reversed in less than six weeks, and nobody had asked how fast it would need to change.

The interview version of this failure is the last five minutes. At 0:40 the interviewer asks: **"What are the main trade-offs in your design, and what would you improve with more time?"**

The candidate answers: "I think the design is pretty solid overall. With more time I'd add machine learning to predict demand, move everything to Kubernetes, and maybe use GraphQL for the API."

The interviewer follows up: **"What did choosing PostgreSQL cost you?"** "Nothing really, it scales well with replicas." **"What would you change first if traffic grew ten times?"** "I'd shard the database." **"On what key?"** A pause.

**The debrief:** "Could not state the cost of any decision. Future improvements were technologies, not problems. No connection between the improvements and the requirements or numbers established earlier. Leaning no hire despite a reasonable design."

**A reasonable design, and the last five minutes erased most of its credit.** The candidate had made good decisions without knowing what they cost, which to an interviewer is indistinguishable from making them by luck.

## 101.2 Why This Problem Exists

**Every design decision has a cost, and candidates are trained to defend rather than to price.** The instinct under evaluation is to present your choices as correct. But the interviewer already knows every choice has a downside; what they are testing is whether you know which one, and whether you chose it deliberately.

**"What would you improve?" sounds like an invitation to list technologies.** It is actually a question about judgement: given what you now know about this system's requirements, numbers and weak points, where would the next unit of effort go, and why there?

**Reversibility is invisible at design time.** The 72-hour constant looked like an ordinary implementation detail. Whether a decision can be undone in an hour, a week or a quarter depends on where it lives (configuration, database, service code, device firmware, a partner's integration), and nobody thinks about that unless they ask deliberately.

**The last minutes are the ones the interviewer remembers.** A strong middle followed by a weak close leaves the impression of a candidate who built something without understanding it. A modest middle followed by a precise close, naming costs, triggers and priorities, leaves the impression of an engineer who knows exactly where the design is weak and what to do about it.

**And phase 9 is the first to be squeezed.** If the earlier phases ran over, it gets two minutes instead of five, so it has to be compact and prepared, not improvised.

## 101.3 Real World Analogy

Buying a house, and the survey report at the end.

**A good surveyor does not tell you the house is perfect.** They tell you: the roof has ten years left, budget for it in year eight; the boiler is fine; the damp in the cellar is cosmetic now but will matter if you convert it. **Each finding is a cost, with a time and a trigger.** That is a trade-off ledger.

**Some features of a house are cheap to change and some are not.** Paint, furniture and the kitchen layout are easy. The foundations, the position of load-bearing walls and the plot boundary are not. A sensible buyer spends their scrutiny on the foundations and does not agonise over the paint. **That is the distinction between one-way and two-way doors,** and Section 101.1's firmware constant was a policy built into the foundations.

**And the renovation plan.** A good plan is not "install smart home technology". It is: "fix the roof before it leaks (it will, in year eight); convert the cellar when we need the room (when the second child arrives); leave the kitchen alone (it works)." **Each improvement is tied to a problem, ranked by when the problem arrives,** and some things are deliberately left alone. That is how future improvements should sound at minute 42.

## 101.4 Simple Explanation

**Phase 9 (0:40 to 0:45) has four parts:**

```
0:40  SUMMARY          60 s   requirements -> design -> how it meets the constraint
0:41  TRADE-OFFS       2 min  the 3 or 4 decisions that mattered, each priced
0:43  IMPROVEMENTS     90 s   ranked by numbers: what breaks first, what was out
                              of scope, what residual risk remains
0:44  CLOSE            30 s   invite the interviewer's direction; your questions
```

**Every trade-off is one sentence with four parts:**

```
"I chose X over Y            the decision and the real alternative
 because <requirement or number>,   the reason, pointing at the sheet
 which costs <specific cost>.      what you gave up, concretely
 I'd revisit it if <trigger>."     the measurable condition that changes it
```

**Every improvement comes from one of four sources, never from a technology list:**

```
1. WHAT BREAKS FIRST     from the scaling walk (Chapter 99)
2. WHAT WAS OUT OF SCOPE from the requirements sheet (Chapter 97)
3. WHAT RISK REMAINS     from the failure and security walk (Chapter 100)
4. THE CONSTRAINT AT THE NEXT SCALE   here: occupancy
```

**And one classification sharpens both:**

```
ONE-WAY DOOR   expensive or slow to reverse    -> scrutinise, justify, mention
               (device protocol, shard key, data model semantics,
                anything in firmware or in partners' integrations)

TWO-WAY DOOR   cheap and fast to reverse       -> decide quickly, move on
               (cache strategy, band thresholds, instance counts,
                any policy held as DATA rather than code)
```

## 101.5 Technical Deep Dive

### 101.5.1 Stating a trade-off well

**The difference between a weak and a strong trade-off statement is precision about cost:**

| Weak | Strong |
|---|---|
| "PostgreSQL is reliable and scales." | "I chose PostgreSQL over a distributed key-value store because the reservation needs an atomic check-and-claim with a constraint, and we write a few hundred per second. It costs us a single writer, which becomes the limit at around ten times today's volume. I'd shard by region when write rate or table size approaches that." |
| "Caching makes it fast." | "I replicated the whole availability map into every search instance rather than caching it, because it's 3 MB and must stay fresh at 94 percent occupancy. It costs startup time and a change stream to operate. If the dataset grew past a few hundred megabytes, I'd move it to a shared Redis geo index." |
| "Offline mode improves reliability." | "I made the locker the authority for physical events, which keeps pickups working through any outage. It costs a reconciliation problem: the cloud learns about deposits and collections late, so expiry had to become a request rather than a decision." |

**Three habits make a trade-off statement strong.**

**Name the real alternative.** "I chose PostgreSQL" is not a trade-off; "I chose PostgreSQL over DynamoDB" is, because it tells the interviewer which option you rejected and invites the right follow-up.

**Price it in the system's own units.** Latency in milliseconds, capacity in parcels, cost in courier visits, risk in probability. Chapters 97 to 100 produced all of these numbers; the trade-offs should reuse them.

**Give a trigger, not a feeling.** "I'd revisit it if writes exceeded a few thousand per second" can be monitored. "I'd revisit it if it became a problem" cannot.

### 101.5.2 The decision ledger

**Every decision from the interview, with its price.** In five minutes you will speak three or four rows; the rest are there for follow-up questions.

| # | Decision (Ch) | Over | Because | Costs | Revisit when | Door |
|---|---|---|---|---|---|---|
| 1 | Locker decides offline, reports facts (98, 100) | Cloud grants each action | N1: hours offline | Late facts; reconciliation; expiry as request | Never, while links are cellular | **One-way** (device protocol) |
| 2 | Reserve capacity counts, not compartments (98) | Specific compartment | Device knows physical state; jams; offline | Cannot promise a door | A product needs named doors | Two-way |
| 3 | Conditional UPDATE on a capacity row (98) | Redis counter; FOR UPDATE | N2 in one statement, in the system of record | Row serialisation per (locker, size) | One row exceeds a few hundred claims/s | Two-way |
| 4 | PostgreSQL, single primary (98, 99) | Distributed database | Constraints, transactions; hundreds of writes/s | Single writer; vertical limit | ~10x writes, or multi-region writes | Medium |
| 5 | Shard key `region_id` (98, 99) | Locker ID hash | Every hot query is one locker in one region | Uneven region sizes | A region outgrows one shard | **One-way** once sharded |
| 6 | Full in-memory read model (99) | Redis geo cache | 3 MB, 10k/s, fresh at 94% | Startup time; change stream to run | Dataset beyond a few hundred MB | Two-way |
| 7 | Bands, not counts (98, 99) | Exact free counts | N3 staleness; tiny update rate | Less detail for merchants | Merchants need ranking by free space | Medium (partner API) |
| 8 | Synchronous standby (100) | Async replication | Zero lost promises | 1 to 2 ms per write; standby coupling | Cross-region replication needed | Two-way |
| 9 | 8-digit codes, capped lockout, signed QR (100) | 6-digit codes | Attack success ~0.002%/day | Longer to type; lockouts during attacks | Attack telemetry changes | Medium (printed on notices) |
| 10 | Single region, three zones (100) | Multi-region active | Lockers survive region loss for pickups anyway | Reservations down in a region outage | Contracts require regional DR | Two-way |
| 11 | **Policy as manifest data** (100, 101) | **Policy in firmware** | **Section 101.1** | Manifest schema to version | n/a | Makes other doors two-way |

**Row 11 is the lesson of Section 101.1 encoded as a decision.** Pickup windows, lockout thresholds, deposit rules and retrieval policies travel in the manifest as data, so a change reaches every online locker within minutes:

```json
{
  "manifest_version": 1843,
  "policy": {
    "policy_version": 27,
    "pickup_window_hours": 48,
    "lockout": {"after_failures": [5, 10, 24], "lock_minutes": [1, 60, 1440]},
    "accept_unknown_deposits_offline": false,
    "effective_from": "2026-11-20T00:00:00Z"
  },
  "parcels": ["..."]
}
```

**Moving a decision from code to data is the standard way to turn a one-way door into a two-way door.** The firmware still has to understand the fields, so the manifest schema itself becomes the one-way decision, and it gets versioned and reviewed accordingly.

### 101.5.3 One-way and two-way doors in an interview

**Spend your scrutiny on the one-way doors.** In the ledger above, three decisions are expensive to reverse:

**The device protocol (row 1).** Every locker in the field speaks it. Changing it means firmware updates across the fleet, which Section 101.1 measured at six weeks for 6,000 lockers. This is why Chapter 98 spent time on the device API's shape (fact reporting, manifest pulling, sequence numbers) and why the manifest carries a version: **the most important property of a one-way door is that it was built to be extended without being replaced.**

**The shard key (row 5).** Once data is distributed by `region_id`, moving to another key means migrating every row. Choosing it during data modelling, when it cost a sentence, is far cheaper than choosing it at ten times the load.

**The partner API's shape (row 7).** Merchants integrate once and upgrade rarely. Bands rather than counts is visible in every integration. Versioning the path (`/v1/`) is what keeps future changes additive.

**And move quickly through the two-way doors.** Cache strategy, instance counts, band thresholds, hold durations: all can be changed in a deploy or a configuration push. An interviewer who sees you deliberate for three minutes over Redis versus Memcached for a 3 MB dataset learns that you do not know which decisions matter.

**Saying this classification out loud is itself a strong signal:** "The decisions I'd be most careful about are the device protocol and the shard key, because they're the hardest to reverse. The caching and the thresholds I'm comfortable changing later."

### 101.5.4 Where future improvements come from

**Never from a technology list.** "Kubernetes, GraphQL and machine learning" are tools, not improvements, and they reveal that the candidate has not connected the question to the system. Every improvement should start from a problem the interview has already established, with a number attached.

**Source 1: what breaks first.** Chapter 99's scaling walk found that at ten times the load, the PostgreSQL primary is the first software limit and physical capacity is the first real one. Both are improvements.

**Source 2: what was out of scope.** Chapter 97 parked customer drop-off returns. Raising it now closes the loop and shows the out of scope list was a decision, not an omission.

**Source 3: what risk remains.** Chapter 100 stated two: reservations are unavailable during a regional outage, and revoked QR tokens work on offline lockers until they sync.

**Source 4: the central constraint at the next scale.** Occupancy was 94 percent at peak. Anything that reduces it, or makes it hurt less, is worth more than any other improvement, because it is the constraint the whole design revolved around.

### 101.5.5 The improvements, worked

**1. Peak occupancy: dynamic pickup windows.** With policy in the manifest (row 11), shorten the pickup window during peak weeks, with reminders at 24 and 40 hours. Section 101.1's modelling: 94 percent peak occupancy falls to about 82 percent. **Cost:** more retrievals of uncollected parcels and some unhappy recipients. **Effort:** small, once policy is data. **This is the first improvement to name,** because it attacks the central constraint directly and costs almost nothing.

**2. Peak occupancy: overflow and overbooking.** Some reservations are never deposited: the delivery fails, the parcel misses the van. If, say, 5 percent of reservations never arrive, their held capacity is wasted. Airlines solve the same problem by overbooking. **But the arithmetic shows overbooking does not work per locker:**

```
One locker, 30 medium compartments, 95% of reservations arrive.
Accept 31:  P(all 31 arrive) = 0.95^31 = ~20%
            -> one parcel in five days turned away. Too risky.

A cluster of nearby lockers pooling 300 medium compartments:
Accept 309: arrivals ~ Binomial(309, 0.95), mean 293.6, sd 3.8
            P(more than 300 arrive) = ~2.7%
            -> 9 extra parcels (3%) for a small overflow risk,
               absorbed by a neighbour in the same cluster.
```

**Pooling makes overbooking safe, and pooling requires overflow:** a courier arriving at a full locker must be redirected to a nearby one with space, which means the courier app gets a "redirect" response with the same alternatives logic as Chapter 98's 409. **Overflow first, then overbooking at the cluster level.** The calculation is a short function:

```java
// Largest number of reservations to accept for `capacity` units such that
// P(more than `capacity` parcels actually arrive) stays at or below maxRisk.
public final class Overbooking {

    public static int limit(int capacity, double arrivalRate, double maxRisk) {
        int n = capacity;
        while (probArrivalsExceed(capacity, n + 1, arrivalRate) <= maxRisk) {
            n++;
        }
        return n;
    }

    // X ~ Binomial(n, p). Returns P(X > capacity).
    static double probArrivalsExceed(int capacity, int n, double p) {
        double tail = 0.0;
        for (int k = capacity + 1; k <= n; k++) {
            tail += Math.exp(logChoose(n, k) + k * Math.log(p) + (n - k) * Math.log1p(-p));
        }
        return tail;
    }

    private static double logChoose(int n, int k) {
        return logFactorial(n) - logFactorial(k) - logFactorial(n - k);
    }

    private static double logFactorial(int n) {
        double s = 0.0;
        for (int i = 2; i <= n; i++) s += Math.log(i);
        return s;
    }
}
// Overbooking.limit(30, 0.95, 0.05)  -> 30   (no overbooking per locker)
// Overbooking.limit(300, 0.95, 0.05) -> about 309 (pooled cluster)
```

**Cost:** a changed meaning for the capacity row (promises may now exceed physical units by a calculated margin), which touches the CHECK constraint from Chapter 98 and is therefore close to a one-way door. **This is why it is second, not first.**

**3. Customer drop-off returns (from out of scope).** Recipients reserve a compartment to drop a return; a courier collects it. **What changes:** a new actor flow and a new reservation type competing for the same capacity. **The data model extends cleanly** because capacity is already counted per (locker, size); returns get their own quota per locker so they cannot starve inbound parcels at peak. The manifest gains expected returns, and the device protocol gains one event type, which is an extension of a one-way door rather than a replacement of it.

**4. Write scaling at ten times: shard by region.** Planned since Chapter 98. Each region's shard holds its lockers, capacity rows, parcels and custody events; a routing layer maps locker to region. No reservation crosses shards. **Trigger:** primary write rate or table growth approaching the limits measured in load tests, not a date.

**5. Regional disaster recovery (residual risk).** Today a regional cloud outage stops reservations and new manifests. **Note what it does not stop:** pickups and expected deposits continue, because the lockers are statically stable. That lowers this improvement's priority considerably, and saying so is a strong answer. When it is needed, the reservation database's zero-loss requirement makes active-active across regions hard (two regions accepting claims for the same capacity row is Chapter 45's conflict problem), so the likely shape is a warm standby region with asynchronous replication and a deliberate, measured recovery point for reservations.

**6. Where to build the next lockers.** Search logs and 409 rates per geo cell show where shoppers wanted a locker and found none. **This is the only improvement that adds physical capacity,** which Chapter 99 showed is the real limit at ten times. It is an analytics pipeline, not a change to the serving path.

**Ranked:**

| # | Improvement | Problem, with its number | Effort | Door | Priority |
|---|---|---|---|---|---|
| 1 | Dynamic pickup windows | Peak 94% -> ~82% | Small (policy is data) | Two-way | **First** |
| 2 | Overflow, then pooled overbooking | ~3% more capacity per cluster | Medium | Near one-way | Second |
| 6 | Placement analytics from 409s | Physical limit at 10x | Medium, off the serving path | Two-way | Third |
| 3 | Drop-off returns | Parked in Chapter 97 | Medium | Extends protocol | When product asks |
| 4 | Shard by region | Primary limit at ~10x | Large | One-way | On trigger |
| 5 | Regional DR | Reservations down in a region outage | Large | Two-way | Low: pickups already survive |

**Notice what is absent:** Kubernetes, GraphQL and machine learning. Any of them might be used to implement something above, but none of them is an improvement on its own.

### 101.5.6 Closing the interview

**The sixty-second summary,** delivered at 0:40, before the trade-offs:

```
"To summarise: we built a parcel locker network for 30,000 sites and a
million parcels a day, with two constraints: lockers must work offline
for hours, and the network is 94 percent full at peak.

Lockers decide locally from a manifest and report facts with sequence
numbers, so pickups never depend on the network. Reservations claim
capacity with a single conditional update in PostgreSQL, so we never
promise the same space twice. Search serves from a full in-memory copy
kept fresh by events, about a second behind, without touching the
reservation database. Expiry is a request the locker confirms, and
pickup codes are bounded by a capped lockout."
```

**Then the trade-offs** (rows 1, 4, 6 and 11 of the ledger, two minutes), **then the improvements** (the top three, ninety seconds), **then hand back:** "Is there any part you'd like me to go deeper on?" If there is time, ask the interviewer a real question about how their team handles something you designed, such as device fleets, peak readiness or schema migrations. It is a conversation between engineers, and ending it like one is the right note.

**Three things not to do in the last five minutes:**

- **Introduce a new major component.** At 0:44 there is no time to justify it, and an unjustified box undoes the discipline of Chapter 99.
- **Disown the design.** "Honestly, I'd probably do it completely differently" tells the interviewer the last forty minutes were not your best judgement.
- **Run past time.** Stopping on the minute is a small, visible demonstration that you can work to a budget.

### 101.5.7 The whole interview, assembled

**This is what the board looks like at each checkpoint** when the framework from Chapters 97 to 101 runs to time:

| Clock | Phase | On the board | Chapter |
|---|---|---|---|
| 0:00 | Plan stated | Nine phases, rough timing | 97 |
| 0:04 | Functional | Five actors (including the locker), F1 to F5, out of scope list | 97 |
| 0:07 | Non-functional | N1 to N7; **N1 offline circled** | 97 |
| 0:11 | Estimates | 10k/s search, ~400/s reserve, 1k/s devices, 3 MB map; **94% peak occupancy circled** | 97 |
| 0:15 | API | Partner REST, device manifest and events; idempotency on `shipment_id`; 409 with alternatives; bands | 98 |
| 0:20 | Data model | Access pattern table; four stores; `locker_capacity` with CHECK and conditional UPDATE; `region_id` named | 98 |
| 0:28 | HLD | Twelve justified boxes, three paths, every arrow labelled; search has no database | 99 |
| 0:35 | Deep dives | In-memory read model via compacted topic; device fleet and reconnect storms; scaling walk | 99 |
| 0:40 | Failure and security | Failure walk; static stability; authority split; durability chain; code arithmetic | 100 |
| 0:45 | Close | Summary; four priced trade-offs; three ranked improvements; handed back | 101 |

**Read down the "on the board" column and notice the thread.** The offline constraint circled at 0:07 reappears in the device API at 0:15, the authority split at 0:35 and the one-way door at 0:41. The occupancy number circled at 0:11 reappears in the bands at 0:15, the event-driven freshness at 0:28 and the first improvement at 0:43. **An interview that scores well is not ten good answers. It is one problem, understood early, carried consistently through every phase.**

## 101.6 Architecture Diagram

The design's planned evolution, with the improvements placed where they attach:

```mermaid
graph LR
    subgraph V1["v1: the interview design"]
        A1[Offline lockers<br/>manifest + event log]
        A2[Conditional UPDATE<br/>single primary]
        A3[In-memory search<br/>compacted topic]
        A4[Policy as manifest data]
    end
    subgraph V2["v2: peak occupancy"]
        B1[Dynamic pickup windows<br/>94% -> ~82%]
        B2[Courier overflow redirect]
        B3[Pooled overbooking<br/>~3% per cluster]
        B4[Placement analytics<br/>from 409s per cell]
    end
    subgraph V3["v3: 10x and beyond"]
        C1[Shard by region_id]
        C2[Drop-off returns<br/>with per-locker quota]
        C3[Warm standby region]
    end
    A4 --> B1
    A2 --> B2 --> B3
    A3 --> B4
    A2 --> C1
    A1 --> C2
    C1 --> C3
```

```
  v1  INTERVIEW DESIGN           v2  PEAK OCCUPANCY               v3  10x AND BEYOND
  ---------------------          -------------------------        ----------------------
  policy as manifest data  --->  dynamic pickup windows
                                 (94% -> ~82%, two-way door)
  conditional UPDATE,      --->  courier overflow redirect  --->  shard by region_id
  single primary                 then pooled overbooking          (planned since Ch 98)
                                 (~3% per cluster; per locker         |
                                  it is unsafe: 20% risk)             v
  in-memory search         --->  placement analytics              warm standby region
  (compacted topic)              (409s and searches per cell:     (low priority: pickups
                                  where to add PHYSICAL capacity)  survive region loss)
  offline lockers,         ------------------------------------>  drop-off returns
  manifest + event log                                            (one new event type,
                                                                   per-locker quota)

  ORDER: attack the central constraint first (occupancy), cheapest lever first
         (policy is data), one-way doors last and only on measured triggers.
```

## 101.7 Request Flow

The last five minutes as an exchange:

```mermaid
sequenceDiagram
    participant C as Candidate
    participant I as Interviewer

    Note over C,I: 0:40
    C->>I: 60-second summary: two constraints, how each is met
    I->>C: What are the main trade-offs?
    C->>I: Offline authority: works through outages, costs late facts and reconciliation
    C->>I: PostgreSQL over a distributed store: costs a single writer, shard by region at ~10x
    C->>I: Full in-memory search: costs startup and a change stream, revisit past a few hundred MB
    C->>I: One-way doors: device protocol and shard key. So policy travels as data
    I->>C: What would you do next?
    C->>I: 1 Dynamic pickup windows: 94% to ~82% at peak, policy change only
    C->>I: 2 Overflow, then overbooking pooled per cluster (per locker it is 20% risky)
    C->>I: 3 Placement analytics from 409s: the only lever that adds physical capacity
    C->>I: Regional DR is lower priority: pickups already survive a region outage
    Note over C,I: 0:44
    C->>I: Any part you'd like me to go deeper on?
    I-->>C: No, that's time. Questions for me?
    C->>I: How does your team roll out policy changes to device fleets?
    Note over C,I: 0:45, on time
```

1. **The summary restates the two constraints** and how the design meets each, in sixty seconds.
2. **Each trade-off names the alternative, the cost and the trigger.**
3. **The one-way doors are named,** with the design response (policy as data).
4. **Improvements are ranked by the numbers,** starting with the central constraint.
5. **A low priority is justified,** which shows judgement as clearly as a high one.
6. **The candidate hands control back and finishes on time.**

## 101.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Sixty-second summary | Frames the close around the constraints | Re-explains the whole diagram | Constraints, then one sentence per key mechanism |
| Trade-off sentence | Prices a decision | "It's reliable and scales" | Alternative, reason, cost, trigger |
| Decision ledger | Answers follow-up questions | Decisions remembered vaguely | One row per decision from phases 3 to 8 |
| Door classification | Directs scrutiny | Equal deliberation on every choice | One-way: device protocol, shard key, partner API |
| Policy as data | Makes policy reversible | Business rules in firmware | Versioned policy in the manifest |
| Improvement sources | Ties improvements to the system | Technology lists | Breaks first, out of scope, residual risk, constraint at next scale |
| Ranking | Shows judgement | Unordered wish list | Problem size with a number, effort, door type |
| Justified low priority | Shows depth | Every idea treated as urgent | Explain why it matters less (DR vs static stability) |
| Hand back | Lets the interviewer direct the final minutes | Monologue to the end | "Any part you'd like me to go deeper on?" |
| Time discipline | Demonstrates working to a budget | Running over | Stop on the minute |

## 101.9 Production Example

**Jeff Bezos's 2015 letter to Amazon shareholders** introduced the distinction between Type 1 decisions (consequential and irreversible, one-way doors, to be made slowly and carefully) and Type 2 decisions (changeable and reversible, two-way doors, to be made quickly by small groups). His warning was that large organisations tend to apply the heavyweight Type 1 process to everything, which slows them down. Section 101.5.3 applies the same distinction inside a single design.

**Michael Nygard's "Documenting Architecture Decisions"** (2011) proposed the Architecture Decision Record: a short document per significant decision recording its context, the decision, its status and its consequences, including the negative ones. The decision ledger in Section 101.5.2 is a compressed set of ADRs, and the "consequences" section is where the costs live. Many teams keep ADRs in the repository next to the code they describe.

**Google's SRE practice of error budgets** is a production mechanism for making a trade-off explicit and measurable: a service that targets 99.9 percent availability has a budget of 0.1 percent unavailability to spend on releases and experiments, and when it is spent, reliability work takes priority. It turns "reliability versus velocity" from an argument into a number with a trigger, which is the shape of a good trade-off statement.

**Revenue management in the airline industry,** covered in Talluri and van Ryzin's *The Theory and Practice of Revenue Management*, is the established body of work behind Section 101.5.5's overbooking calculation. Its central result, that the safe overbooking margin depends on the pooled volume and the variance of no-shows, is why the locker network overbooks per cluster and not per locker.

**Shopify's engineering posts on their modular monolith,** and Martin Fowler's "MonolithFirst", argue for deferring one-way architectural decisions (such as splitting into microservices) until the system and its boundaries are understood. They are the large-scale version of naming the shard key early but sharding only on a measured trigger.

## 101.10 Advantages

- **Converts a good design into visible judgement,** in the minutes the interviewer remembers.
- **Prices every decision** in the system's own units.
- **Gives follow-up questions ready answers** through the ledger.
- **Directs scrutiny to one-way doors,** where it pays.
- **Turns policy into data,** making the most frequently changed decisions reversible.
- **Ties improvements to problems and numbers,** not to technologies.
- **Ranks improvements,** showing what matters most and what can wait.
- **Assembles the whole interview** around one consistent thread.

## 101.11 Limitations

- **Five minutes, often fewer,** if earlier phases overran.
- **Costs and triggers are estimates,** and may be challenged.
- **Door classification is a judgement,** and reasonable engineers disagree on the middle cases.
- **Modelled benefits are only as good as the model,** such as the dwell distribution behind 94 to 82 percent.
- **Overbooking analysis assumes independent arrivals,** which bad weather or a carrier outage violates.
- **Interviewers sometimes skip this phase entirely,** in favour of more depth elsewhere.

## 101.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Summary before trade-offs | The interviewer sees the whole design at once | Sixty seconds of the last five minutes | Trade-offs without context |
| Pricing each trade-off | Visible judgement | Requires the numbers from earlier phases | "It's reliable and scales" |
| Three or four trade-offs spoken | Fits the time | Others left for follow-ups | Rushed list or overrun |
| Door classification | Scrutiny where it pays | A judgement call to make aloud | Equal deliberation over paint and foundations |
| Policy as data | Fast reversal of business rules | Versioned schema; firmware must support it | Section 101.1's six-week firmware rollout |
| Improvements from four sources | Tied to the system | No room for fashionable technology | A technology wish list |
| Dynamic windows first | Cheapest lever on the central constraint | More retrievals, some unhappy recipients | 41,000 parcels sent to home delivery |
| Overbooking only when pooled | Safe extra capacity | Requires overflow first | 20% turn-away risk per locker |
| Low priority for regional DR | Effort spent where it matters | Reservations down in a rare region outage | Large effort for a failure the lockers already survive |

The trade at the centre: **you spend the last five minutes pricing your own design instead of defending it, and in exchange the interviewer learns that the good decisions were deliberate.** The candidate in Section 101.1 had made most of the same decisions and could not say what any of them cost, so the interviewer could not tell judgement from luck.

## 101.13 Common Mistakes

- **"The design is pretty solid"** as the answer to "what are the trade-offs?".
- **Trade-offs with no alternative named.**
- **Costs stated as feelings,** not in milliseconds, parcels or probabilities.
- **Triggers like "if it becomes a problem".**
- **Treating every decision as equally weighty.**
- **Business policy hard-coded in places slow to change,** such as firmware or partner contracts.
- **Future improvements as technology lists:** Kubernetes, GraphQL, machine learning.
- **Improvements unconnected to the requirements, numbers or risks** established earlier.
- **No ranking,** so everything sounds equally urgent.
- **Forgetting the out of scope list** parked in the first minutes.
- **Overbooking per unit** without doing the arithmetic.
- **Introducing a new major component at minute 44.**
- **Disowning the design** at the end.
- **Running past time.**

## 101.14 Interview Questions

1. What are the three most important trade-offs in your design? State the cost of each.
2. What did choosing PostgreSQL cost you? When would you change it?
3. Which of your decisions would be hardest to reverse? What did you do about that?
4. What would you improve first, and why that rather than anything else?
5. How would you increase locker capacity at peak without building lockers?
6. Would you overbook lockers like airlines overbook seats? Show the arithmetic.
7. How would you add customer drop-off returns? What changes in the data model?
8. Do you need multi-region? Justify your answer either way.
9. What would you do differently if the pickup window had to vary by locker?
10. Summarise your design in sixty seconds.
11. If you had one more engineer for a quarter, where would they work?

## 101.15 Production Best Practices

- **Summarise in sixty seconds,** leading with the constraints.
- **State each trade-off with alternative, reason, cost and trigger.**
- **Price costs in the system's own units,** reusing earlier numbers.
- **Keep a decision ledger** for follow-up questions, and as ADRs in real projects.
- **Classify decisions as one-way or two-way,** and scrutinise the one-way ones.
- **Move policy from code to data** wherever the policy may need to change quickly.
- **Version the schemas that make one-way doors extensible,** such as the manifest.
- **Derive improvements from four sources:** breaks first, out of scope, residual risk, the constraint at the next scale.
- **Rank improvements by problem size, effort and reversibility.**
- **Attack the central constraint with the cheapest lever first.**
- **Do the arithmetic before proposing statistical techniques** such as overbooking.
- **Justify low priorities** as clearly as high ones.
- **Hand control back, ask a real question, and stop on time.**

## 101.16 Summary

Phase 9 runs from 0:40 to 0:45 and determines how the interviewer remembers everything before it. It has four parts: a sixty-second summary that restates the constraints and how the design meets them, two minutes of trade-offs, ninety seconds of ranked improvements, and a hand-back. Section 101.1 shows what an unprepared close costs. The candidate had a reasonable design and could not say what any decision cost, offered technologies instead of improvements, and could not name a shard key, and the debrief turned on those five minutes. The production version of the same failure was a business policy compiled into firmware, which turned a configuration change into a six-week rollout and sent 41,000 parcels to home delivery.

**A trade-off is one sentence with four parts:** the decision and its real alternative, the reason pointing at a requirement or number, the specific cost in the system's own units, and a measurable trigger for revisiting it. The decision ledger collects every such sentence from the interview, from the offline authority split to the synchronous standby, so that follow-up questions have prepared answers. Three or four rows are spoken; the rest wait.

**Not every decision deserves the same scrutiny.** One-way doors, decisions that are expensive or slow to reverse, deserve the most: here, the device protocol, the shard key and the partner API's shape. Two-way doors such as cache strategy, thresholds and instance counts should be decided quickly. The most useful technique in this chapter turns one into the other: **policy held as versioned data in the manifest** rather than as constants in firmware, so that pickup windows, lockout rules and deposit rules can change in minutes.

**Future improvements come from four sources, never from a technology list:** what breaks first, what was left out of scope, what risk remains, and the central constraint at the next scale. For the locker network, the first improvement attacks peak occupancy with the cheapest available lever, dynamic pickup windows, cutting peak occupancy from 94 to about 82 percent. The second is overflow followed by overbooking, and the binomial arithmetic shows why it must be pooled: overbooking a single 30-compartment locker by one parcel turns a parcel away about one day in five, while a 300-compartment cluster can safely accept about 3 percent more. Regional disaster recovery is deliberately ranked low, because static stability means pickups already survive a region outage, and justifying a low priority shows as much judgement as justifying a high one.

**Assembled, Chapters 97 to 101 are one interview, not five topics.** The offline constraint circled at minute seven shaped the device API, the authority split, and the most important one-way door. The occupancy figure circled at minute eleven shaped the bands, the event-driven freshness, and the first improvement. That thread, one problem understood early and carried consistently through every phase, is what the framework exists to produce, and it is what Part 5 applies to twenty-eight real systems.

## 101.17 Quick Revision Notes

- **Phase 9, 0:40 to 0:45:** summary (60 s), trade-offs (2 min), improvements (90 s), hand back (30 s).
- **Trade-off = alternative + reason + cost + trigger.** Costs in the system's units.
- **Decision ledger:** one row per decision; speak 3 or 4.
- **One-way doors:** device protocol, shard key, partner API. Scrutinise them.
- **Two-way doors:** caches, thresholds, instance counts. Decide fast.
- **Policy as data, not code.** A firmware constant cost six weeks and 41,000 parcels.
- **Improvements from:** what breaks first, out of scope, residual risk, constraint at next scale. **Never a technology list.**
- **First improvement: dynamic pickup windows,** 94% -> ~82% at peak.
- **Overbooking only pooled:** per locker (30, 95%) ~20% turn-away risk; per 300-unit cluster ~3% extra at ~2.7% risk.
- **Regional DR ranked low:** static stability already protects pickups.
- **Stop on time; hand back; ask a real question.**
- **One problem, understood early, carried through every phase.**

## 101.18 Mini Quiz

1. What makes "PostgreSQL is reliable and scales well" a weak trade-off statement?
2. Why was the 72-hour pickup window a one-way door, and how is that fixed?
3. Why are Kubernetes and GraphQL not future improvements?
4. Why is dynamic pickup windows ranked above overbooking?
5. Why does overbooking fail per locker but work per cluster?
6. Why is regional disaster recovery ranked low for this system?
7. What should the sixty-second summary contain?

**Answers**

1. It names no alternative, no cost and no trigger, so it tells the interviewer nothing about whether the choice was deliberate. Every option has a downside, and the interviewer knows PostgreSQL's: a single writer with a vertical scaling limit. A strong statement names what was rejected (a distributed key-value store), why PostgreSQL fits this system (an atomic check-and-claim with a constraint, at a few hundred writes per second), what it costs (one primary, which becomes the limit around ten times today's writes) and the measurable condition for revisiting it (write rate or table growth approaching the limits found in load tests, at which point shard by region). That version shows the decision was made from the requirements and numbers rather than from habit.

2. Because the value lived in device firmware, and changing firmware across a fleet of thousands of door-opening devices on cellular links requires a staged rollout with canaries, which took six weeks for 6,000 lockers. The decision itself, how long a recipient may take to collect, is a business policy that operations may reasonably want to change within days, for peak season or by region. Placing it in firmware made a frequently changing decision as hard to reverse as the device protocol. The fix is to hold policy as versioned data in the manifest, so the firmware understands the policy fields once and their values can change in minutes. The manifest schema becomes the one-way door instead, and it is designed to be extended.

3. Because they are tools, not answers to a problem the interview established. An improvement should start from something the design does badly or will do badly, with a number: peak occupancy at 94 percent, a primary that limits writes at ten times, returns left out of scope, reservations unavailable during a regional outage. Kubernetes might be how instances are deployed, and GraphQL might be an API style, but neither changes occupancy, write scaling or availability for this system. Listing them signals that the candidate has stopped thinking about the system in front of them, which is exactly the opposite of what the question is testing.

4. Because it attacks the central constraint with the cheapest and most reversible lever available. With policy already held as manifest data, shortening the pickup window during peak weeks is a configuration change that takes effect within minutes, and the modelled effect is large: average dwell falls from 18 to about 15 hours and peak occupancy from 94 to about 82 percent. Overbooking changes what the capacity row means, allowing promises to exceed physical units by a calculated margin, which touches the CHECK constraint that guarantees no double booking, requires overflow redirection to exist first, and is much harder to reverse. When two improvements address the same problem, the cheaper and more reversible one goes first.

5. Because the risk of overbooking depends on the variance of arrivals relative to the capacity, and small pools have high relative variance. For a single locker with 30 medium compartments and 95 percent of reservations arriving, accepting 31 means all 31 arrive with probability 0.95 to the power 31, about 20 percent, so a parcel is turned away roughly one day in five. Pooling 300 compartments across nearby lockers, the number of arrivals out of 309 reservations has a mean of about 294 and a standard deviation of about 4, so exceeding 300 has a probability of about 2.7 percent, and the occasional excess parcel goes to a neighbour with space. Pooling is what makes the statistics work, and overflow redirection is what makes pooling possible.

6. Because the most important function of the system, letting recipients collect and couriers deposit expected parcels, already survives a complete regional cloud outage. Lockers are statically stable: they hold manifests with everything needed to verify pickups and expected deposits, and they log events locally until the cloud returns. A region outage stops new reservations and new manifests, which is a real but bounded impact. Meanwhile, multi-region for the reservation database is genuinely hard, because two regions accepting claims on the same capacity row creates exactly the conflict the never-double-book requirement forbids. Large effort against a reduced impact ranks low, and saying so with this reasoning shows more judgement than proposing it reflexively.

7. The two constraints and how the design meets each, in about four sentences. For the locker network: the scale (30,000 sites, a million parcels a day), the constraints (offline lockers and 94 percent peak occupancy), and then one sentence per key mechanism: lockers decide from manifests and report facts by sequence number, reservations claim capacity with a single conditional update so nothing is promised twice, search serves from an in-memory copy kept fresh by events without touching the reservation database, and expiry is a request the locker confirms. It should not re-walk the diagram box by box. Its purpose is to show the interviewer the whole design as one coherent answer to one problem before the trade-offs begin.

## 101.19 Hands-on Exercise

**Part 1: price your decisions.** For any system you have designed, write five trade-off statements in the four-part form. For each, check that the cost is in concrete units and the trigger is measurable.

**Part 2: classify the doors.** Take the ledger in Section 101.5.2 and classify each row yourself before reading the "Door" column. Discuss with a partner the rows where you disagree.

**Part 3: find a policy in code.** In a codebase you work on, find three business rules held as constants. Estimate how long each would take to change in production. Design a way to hold one of them as versioned data.

**Part 4: model the pickup window.** Generate a synthetic dwell distribution with a mean of 18 hours and a long tail to 72. Apply a 48-hour cap with reminders that pull some late collections earlier. Compute the new mean dwell and peak occupancy, and compare with Section 101.1.

**Part 5: overbooking arithmetic.** Implement the `Overbooking.limit` function and tabulate safe limits for capacities of 10, 30, 100, 300 and 1,000 at arrival rates of 90, 95 and 98 percent with a 5 percent risk ceiling. Explain the pattern.

**Part 6: rank improvements.** For the price alert service from Chapter 97's exercise, list improvements from each of the four sources, attach a number to each, and rank them.

**Part 7: the full forty-five minutes.** Run the complete interview for the price alert service with a partner as interviewer, using the clock and checkpoints from Chapter 97. Record it. Afterwards, fill in the "on the board" column of Section 101.5.7 for your run and find where the thread broke.

**Part 8: the close, cold.** Deliver phase 9 for the locker network in exactly five minutes without notes, including the summary, four trade-offs and three ranked improvements.

## 101.20 Further Reading

- Jeff Bezos, 2015 Letter to Amazon Shareholders, on Type 1 and Type 2 decisions.
- Michael Nygard, "Documenting Architecture Decisions" (2011), and the ADR GitHub organisation's templates.
- *Site Reliability Engineering*, Google, chapter on embracing risk and error budgets.
- Kalyan Talluri and Garrett van Ryzin, *The Theory and Practice of Revenue Management*, on overbooking.
- Martin Fowler, "MonolithFirst", and Shopify Engineering, "Deconstructing the Monolith".
- *System Design Interview: An Insider's Guide*, Alex Xu, on wrapping up a design interview.
- Chapters 97 to 100 of this book for the decisions this chapter prices, Chapter 132 for architecture decision trees, Chapter 141 for the architecture checklist, and Chapter 143 for common interview mistakes.

---

**Next chapter: Chapter 102, URL Shortener.** The first of Part 5's case studies, where the framework from Chapters 97 to 101 is applied end to end to a system with a read to write ratio in the hundreds: short code generation without collisions, redirects served at the edge, and Bitly's analytics and custom domains as extensions.
