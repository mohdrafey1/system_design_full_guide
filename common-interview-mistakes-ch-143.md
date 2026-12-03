# Chapter 143: Common Interview Mistakes

Most candidates who fail a system design interview did not lack knowledge. They knew what a cache is, what sharding does, and why Kafka retains messages. They lost points on the way: they designed before asking, spent twelve minutes on arithmetic nobody used, drew a diagram with no data flowing through it, or answered "it depends" without ever saying on what. This chapter catalogues those mistakes, grouped by the phase of the interview in which they happen, using the five-phase method of Chapters 97 to 101. Each entry has the same three parts: **what it looks like** (so you can recognise it in yourself), **why it costs you** (what the interviewer actually concludes), and **what to do instead** (a concrete behaviour you can practise). Read it once end to end, then before each mock interview reread the section for the phase you did worst in last time. Section 143.15 is a scorecard for grading your own practice sessions.

## 143.1 Where Points Are Lost

A forty-five minute design interview has a shape, and the mistakes cluster at its seams.

```mermaid
gantt
    title A forty-five minute design interview
    dateFormat mm
    axisFormat %M
    section Phases
    Clarify requirements        :a1, 00, 5m
    Estimate scale              :a2, after a1, 4m
    API design                  :a3, after a2, 4m
    Data model                  :a4, after a3, 5m
    High level design           :a5, after a4, 10m
    Deep dives and scaling      :a6, after a5, 12m
    Trade-offs and wrap-up      :a7, after a6, 5m
```

```
 min  0     5    9   13     18          28                40    45
      |-----|----|----|------|-----------|-----------------|-----|
      CLARIFY EST  API  DATA   HIGH LEVEL   DEEP DIVES        WRAP
      (Ch 97)       (Ch 98)    (Ch 99)      (Ch 99, 100)     (Ch 101)

 Most common losses:
   0 to 5    designing before asking; no non-functional requirements
   5 to 9    arithmetic theatre; numbers that never influence anything
   9 to 18   vague APIs; schema with no access patterns
  18 to 28   boxes without data flow; components named but not justified
  28 to 40   going deep on the wrong thing; ignoring failure
  40 to 45   no trade-offs; running out of time before the summary
```

**What interviewers grade is consistent across companies,** even when the rubric wording differs:

| Signal | What they are asking themselves | Phases where it shows |
|---|---|---|
| **Problem scoping** | Did they find out what actually needs building? | Clarify, estimate |
| **Design soundness** | Would this work, end to end? | API, data, high level |
| **Depth** | Do they understand the mechanisms, not just the names? | Deep dives |
| **Trade-off reasoning** | Can they compare options and commit? | Every phase, especially wrap-up |
| **Failure awareness** | Have they thought about what breaks? | Deep dives, reliability |
| **Communication** | Could I work with this person on a real design? | Throughout |

**A design that is merely correct scores in the middle.** The top scores go to designs where each decision is visibly driven by a requirement, and where the candidate names what they are giving up.

## 143.2 Before the Interview: Preparation Mistakes

### 143.2.1 Memorising designs instead of learning the method

**What it looks like.** You have read twenty case studies and can recite the URL shortener architecture. The interviewer asks for a URL shortener with a twist ("links expire after one click, and the system must work offline in a ship's local network") and you deliver the memorised design anyway.

**Why it costs you.** The twist is the interview. Reciting a standard answer to a non-standard question tells the interviewer you pattern-match rather than reason, which is the opposite of the skill being tested.

**What to do instead.** Study case studies for their **decisions**, not their diagrams. For each one (Chapters 102 to 129) write down the three requirements that drove the design and what would change if each were different. Practise variations: "Chapter 102 but with one-click expiry", "Chapter 117 but for scooters with no drivers".

### 143.2.2 Reading without ever drawing

**What it looks like.** Weeks of reading, zero designs produced from a blank page against a clock.

**Why it costs you.** Recognising a good design and producing one under time pressure are different skills. The first forty-five minute attempt is always a mess, and it is better for it to happen at home.

**What to do instead.** Do at least ten timed designs before the real interview, out loud, on a whiteboard or a drawing tool. Record yourself. Chapter 145's roadmap schedules these from week ten onward.

### 143.2.3 No mock interviews with a human

**What it looks like.** All practice is solo.

**Why it costs you.** You never experience being interrupted, redirected, or asked "why?" three times in a row, and the first time it happens is the interview that matters.

**What to do instead.** Do at least three mocks with another engineer, swapping roles. **Being the interviewer teaches you more than being the candidate,** because you see how quickly a vague answer loses you.

### 143.2.4 Skipping the fundamentals for the case studies

**What it looks like.** Jumping straight to "Design Uber" without being able to explain replication lag, consistent hashing, or why a cache stampede happens.

**Why it costs you.** Deep dives are where the fundamentals are tested. "What happens when the leader fails?" requires Chapter 48, not a memory of Uber's architecture.

**What to do instead.** Make sure you can answer each Quick Revision Notes section in Chapters 1 to 74 from memory before spending most of your time on case studies. Chapter 138 condenses them.

### 143.2.5 Not knowing your own numbers

**What it looks like.** You cannot say roughly how many requests per second one application server handles, how fast an SSD read is, or how much data fits in RAM on one machine.

**Why it costs you.** Every estimate and every scaling decision depends on these. Without them, "we'll need more servers" has no number attached and cannot be checked.

**What to do instead.** Memorise the latency table and capacity rules of thumb in Chapter 140. Know that a main memory reference is around a hundred nanoseconds, a same-datacenter round trip around half a millisecond, and that a single well-tuned relational primary handles thousands to tens of thousands of simple writes per second.

### 143.2.6 Preparing only for high level design

**What it looks like.** The interview turns out to be "design the classes for a parking lot" and you start drawing load balancers.

**Why it costs you.** Low level design interviews grade object modelling, patterns, and code structure, not distributed systems. Drawing infrastructure signals you did not listen.

**What to do instead.** Ask the recruiter which format to expect. Prepare both: Chapters 80 to 96 for low level design, 97 to 129 for high level design. Section 143.12 lists the LLD-specific mistakes.

## 143.3 The First Five Minutes: Clarifying Requirements

### 143.3.1 Designing before asking

**What it looks like.** The prompt is "Design a ticket booking system." Within thirty seconds you have drawn a load balancer.

**Why it costs you.** The prompt is deliberately vague. **Not asking is itself the first answer,** and it tells the interviewer you will build the wrong thing at work too. Every component you draw before knowing the scale or consistency needs is a guess they will have to watch you undo.

**What to do instead.** Spend the first three to five minutes on questions (Chapter 97). Who are the users? What are the three most important things they do? How many of them? What must never go wrong? Then write the answers on the board where both of you can see them.

### 143.3.2 Asking questions without writing down the answers

**What it looks like.** You ask good questions, nod at the answers, and never refer to them again.

**Why it costs you.** The design drifts away from the requirements, and twenty minutes later you propose eventual consistency for seat reservations because you forgot the interviewer said double-booking is unacceptable.

**What to do instead.** Keep a requirements box in the corner of the board: functional requirements, non-functional requirements with numbers, and explicit out-of-scope items. Point to it when making decisions: "Because we said no double-booking, the reservation path needs a transaction here."

### 143.3.3 Listing features instead of choosing them

**What it looks like.** "Users can sign up, log in, search, book, cancel, get refunds, leave reviews, share on social media, get recommendations, chat with support..."

**Why it costs you.** You cannot design twelve features in forty minutes, so either the design is shallow everywhere or you never reach the hard parts. It also suggests you cannot prioritise.

**What to do instead.** Name the two or three core features and say explicitly that the rest are out of scope unless the interviewer wants them: "I'll focus on search, seat hold, and payment confirmation. Reviews and recommendations I'll treat as out of scope; tell me if you want any of them." (Chapter 5.)

### 143.3.4 Forgetting non-functional requirements

**What it looks like.** Functional requirements are clear, but you never ask about latency, availability, consistency, or durability.

**Why it costs you.** **Non-functional requirements are what make it a design problem.** "Store a short URL and redirect" is trivial; "at 100,000 redirects per second with p99 under 20 milliseconds and 99.99 percent availability" is a system. Without them, none of your later choices can be justified (Chapter 6).

**What to do instead.** Ask for, or propose, a number for each: scale (users, QPS), latency target, availability target, consistency needs per operation, and data retention. If the interviewer says "you decide", decide out loud and write it down.

### 143.3.5 Treating consistency as one global setting

**What it looks like.** "The system will be strongly consistent" or "we'll use eventual consistency", applied to everything.

**Why it costs you.** Real systems mix both. A ticket booking system needs strong consistency for seat allocation and is fine with eventual consistency for the "seats remaining" counter on the listing page. A single global choice either makes the system slow everywhere or wrong where it matters (Chapters 18 and 19).

**What to do instead.** Classify each operation: "Seat hold and payment: strongly consistent. Event listings and availability counts: eventually consistent, a few seconds stale is fine."

### 143.3.6 Asking questions forever

**What it looks like.** Twelve minutes of clarification, including questions about the colour of the booking button.

**Why it costs you.** Over-clarifying looks like stalling, and it steals time from the parts that carry the most weight.

**What to do instead.** Cap clarification at five minutes. Ask the questions whose answers change the architecture (scale, consistency, read/write ratio, latency, geography). For the rest, state an assumption and move on: "I'll assume a single country for now."

### 143.3.7 Not stating assumptions

**What it looks like.** You silently assume a million users and design accordingly; the interviewer was thinking a hundred million.

**Why it costs you.** The interviewer cannot correct an assumption they never hear, and they will grade your design against the scale they had in mind.

**What to do instead.** Say every assumption aloud and write the important ones down. Assumptions are cheap to state and expensive to discover late.

## 143.4 Estimation

### 143.4.1 Arithmetic theatre

**What it looks like.** Eight minutes computing storage to three significant figures, then never mentioning the result again.

**Why it costs you.** **An estimate that does not change a decision is wasted time.** The interviewer is not grading your arithmetic; they are grading whether you can use numbers to decide.

**What to do instead.** Estimate only what drives a choice, and say which choice it drives: "About 1,200 writes per second, which one PostgreSQL primary handles, so no sharding yet." Round aggressively (Chapters 75 to 79).

### 143.4.2 Skipping estimation entirely

**What it looks like.** "Let's assume it's big" and straight into sharding.

**Why it costs you.** Without numbers you cannot justify sharding, caching, or a CDN, so they look like reflexes. Worse, you may add complexity the scale does not need.

**What to do instead.** Spend three to four minutes on QPS (average and peak), read/write ratio, storage growth per year, and bandwidth if media is involved. Those four numbers settle most architecture questions.

### 143.4.3 Forgetting peak versus average

**What it looks like.** "100 million requests per day is about 1,200 per second", and the design is sized for 1,200.

**Why it costs you.** Traffic is not flat. Peaks are commonly several times the average, and event-driven systems (ticket drops, flash sales) see far higher spikes. A design sized for the average falls over at exactly the moment that matters (Chapter 76).

**What to do instead.** Compute the average, then apply a peak factor appropriate to the domain and say why: "Ticket sales open at a fixed time, so I'll design for a burst far above average and use a virtual queue to shape it." (Chapter 124.)

### 143.4.4 Getting the units wrong by a thousand

**What it looks like.** Confusing megabytes and gigabytes, or seconds in a day (86,400, rounded to 100,000), producing an answer off by orders of magnitude.

**Why it costs you.** An estimate that is wrong by a thousand leads to the wrong architecture, and an interviewer who notices will doubt every other number.

**What to do instead.** Write units next to every number. Use powers of ten: 10^5 seconds per day, 2.5 x 10^6 seconds per month. Sanity check the final answer against something you know: "Two petabytes per year for a text-only service seems far too high; let me recheck."

### 143.4.5 Not connecting estimates to hardware

**What it looks like.** "We need 50,000 QPS" and then nothing about how many machines that implies.

**Why it costs you.** The point of the number is to compare it to capacity.

**What to do instead.** Divide by a per-machine figure: "At a few thousand requests per second per application instance, that is roughly 20 instances with headroom. The database cannot take 50,000 reads per second from one primary, so we need a cache or replicas." (Chapter 78.)

## 143.5 API Design

### 143.5.1 Vague endpoints

**What it looks like.** "There'll be a booking API."

**Why it costs you.** An API is a contract, and a vague one hides every hard decision: what identifies a booking, what the client sends, what happens on retry.

**What to do instead.** Write two to four concrete endpoints with method, path, key parameters, and response (Chapter 98):

```
POST /events/{eventId}/holds        {seatIds, idempotencyKey} -> {holdId, expiresAt}
POST /holds/{holdId}/confirm        {paymentToken}            -> {bookingId}
GET  /events/{eventId}/seats?section=A                        -> [{seatId, status}]
```

### 143.5.2 No idempotency on writes that move money or inventory

**What it looks like.** `POST /payments` with no idempotency key.

**Why it costs you.** Networks fail after the server commits and before the client hears back, so clients retry. Without idempotency a retry charges the customer twice. Interviewers at payment, booking, and commerce companies ask about this almost every time (Chapter 20).

**What to do instead.** Add an `Idempotency-Key` header to every non-idempotent write, and explain the server-side check: store the key with the result, return the stored result on a repeat.

### 143.5.3 Ignoring pagination

**What it looks like.** `GET /users/{id}/orders` returns everything.

**Why it costs you.** A user with fifty thousand orders breaks the endpoint, and offset pagination on large tables gets slower with every page.

**What to do instead.** Use cursor-based pagination by default and say why: stable under inserts, constant cost per page (Chapters 40 and 69).

### 143.5.4 Choosing a protocol without a reason

**What it looks like.** "We'll use GraphQL" or "gRPC everywhere" with no explanation.

**Why it costs you.** It sounds like fashion. The interviewer will ask why, and "it's modern" is not an answer.

**What to do instead.** Tie it to a requirement: REST for a public API, gRPC between internal services, WebSockets for bidirectional real-time, SSE for one-way push (Chapter 131, Section 142.5).

### 143.5.5 Leaking internals into the API

**What it looks like.** Database auto-increment ids in public URLs, or response shapes mirroring table columns.

**Why it costs you.** Sequential ids let anyone enumerate your data and reveal your volume; coupling the API to the schema means every migration is a breaking change.

**What to do instead.** Use opaque identifiers externally, version the API, and shape responses around client needs (Chapter 69).

## 143.6 Data Model and Storage

### 143.6.1 Choosing the database before the access patterns

**What it looks like.** "We'll use Cassandra" in the first sentence of the data model discussion.

**Why it costs you.** The choice cannot be justified because the queries are unknown, so it looks like a reflex. If the follow-up questions reveal joins or transactions, you have to retract it.

**What to do instead.** List the access patterns first ("get booking by id, list bookings by user newest first, find available seats for an event"), then choose the store that makes them cheap (Chapter 98, Section 142.2).

### 143.6.2 "NoSQL because it scales"

**What it looks like.** SQL is dismissed as "not scalable".

**Why it costs you.** It is factually weak: relational databases scale reads with replicas and writes with sharding, and many of the largest systems run on sharded MySQL or PostgreSQL. It signals a slogan rather than understanding (Chapters 37 and 38).

**What to do instead.** Choose on access pattern and consistency needs. Say what you would lose: "DynamoDB gives us predictable latency at any scale, but we lose ad hoc queries and multi-item transactions are limited, which is acceptable because every access is by user id."

### 143.6.3 No partition key, or a bad one

**What it looks like.** "We'll shard the data" with no key named, or sharding by timestamp.

**Why it costs you.** The shard key is the whole decision. A timestamp key sends every new write to one shard (a hot spot), and a key that does not match the main query forces scatter-gather on every read (Chapters 42 and 43).

**What to do instead.** Name the key and test it against the access patterns: "Shard by user id. Most queries are per user, so they hit one shard. The cost is that a global query like top bookings today needs a separate analytics path."

### 143.6.4 Forgetting indexes

**What it looks like.** A schema with no indexes, or one index on every column.

**Why it costs you.** Missing indexes make the main queries full scans; too many make every write slower.

**What to do instead.** For each access pattern, name the index that serves it, including composite indexes whose column order matches the query (Chapter 39).

### 143.6.5 Storing blobs in the database

**What it looks like.** Profile photos, videos, or PDFs in a `BYTEA` column.

**Why it costs you.** It bloats backups and replication, wastes buffer pool memory, and cannot be served from a CDN.

**What to do instead.** Bytes in object storage, metadata and the object key in the database, uploads via pre-signed URLs (Section 142.7).

### 143.6.6 No plan for data growth

**What it looks like.** A design that works for year one, with no mention of what happens at year three.

**Why it costs you.** Retention, archival, and tiering are part of the design, and storage cost often becomes the largest line item.

**What to do instead.** State retention ("scan events kept hot for 90 days, then moved to object storage") and how old data is moved (Chapter 77).

## 143.7 High Level Design

### 143.7.1 Boxes without arrows

**What it looks like.** A diagram of components (gateway, services, database, cache, queue) with no lines, or lines with no direction and no labels.

**Why it costs you.** **A design is how data moves, not which boxes exist.** Without flows the interviewer cannot tell whether a write reaches the cache, whether the queue is upstream or downstream of the database, or whether the design works at all.

**What to do instead.** Draw the two or three main request paths explicitly, numbered, and walk through them: "1. Client posts the hold. 2. The booking service takes a row lock on the seats. 3. On commit it publishes `SeatHeld` to Kafka. 4. The notification service consumes it."

### 143.7.2 Every component from the catalogue

**What it looks like.** Load balancer, API gateway, service mesh, Kafka, Redis, Elasticsearch, a CDN, three databases, and a data lake, for a system with 500 requests per second.

**Why it costs you.** Each component must be justified, operated, and kept consistent with the others. Adding them by reflex suggests you do not know when they are needed, which is the judgement being assessed.

**What to do instead.** Start with the simplest design that meets the requirements, then add a component only when a requirement or an estimate demands it, and say which one: "The read rate is 40 times the write rate and tolerates 30 seconds of staleness, so now a cache earns its place."

### 143.7.3 Microservices by default

**What it looks like.** Twelve services on the first diagram.

**Why it costs you.** Service boundaries are expensive to get wrong, and the interviewer will ask how a booking that touches four services stays consistent. You will end up needing sagas for something a single transaction would have handled (Chapters 25, 26, 59).

**What to do instead.** Draw a few services aligned with clearly separate responsibilities, or a modular monolith, and explain where you would split later and why.

### 143.7.4 A single point of failure nobody mentions

**What it looks like.** One database, one cache node, one queue broker, and no word about what happens when it fails.

**Why it costs you.** Interviewers look for this specifically. Failing to see it suggests you have never been paged for one.

**What to do instead.** As you draw each stateful component, say how it survives failure: "PostgreSQL with a synchronous standby in another zone and automated failover; Redis with replicas; Kafka with replication factor 3." (Chapters 10, 13, 48.)

### 143.7.5 Synchronous chains

**What it looks like.** The order service calls inventory, which calls pricing, which calls tax, which calls a third-party API, all synchronously on the user's request.

**Why it costs you.** Latencies add and availabilities multiply. Five dependencies at 99.9 percent each give roughly 99.5 percent for the chain, and one slow dependency exhausts threads everywhere upstream (Chapters 7, 10, 60).

**What to do instead.** Keep the synchronous path short. Move anything the user does not need to wait for onto a queue. Put timeouts and circuit breakers on the remaining calls.

### 143.7.6 Ignoring the read path versus the write path

**What it looks like.** One flow serving both reads and writes, designed around whichever you thought of first.

**Why it costs you.** Most systems are dominated by one or the other, and the right design differs. A news feed is read-heavy and pushes work to write time (fan-out on write); a logging system is write-heavy and pushes work to read time.

**What to do instead.** Draw the read path and the write path separately, size each from the read/write ratio (Chapter 76), and optimise the dominant one (Chapters 57 and 105).

## 143.8 Deep Dives and Scaling

### 143.8.1 Going deep on the wrong component

**What it looks like.** Fifteen minutes on the load balancing algorithm in a design whose hard problem is preventing double-booking.

**Why it costs you.** The deep dive is where depth is measured, and spending it on a solved, generic component shows you could not identify what is hard about this particular problem.

**What to do instead.** Ask yourself, and say aloud, "What is the hardest part of this system?" For ticket booking it is contention on hot seats; for a chat app it is delivery and ordering to offline devices; for a URL shortener it is key generation at scale. Go there first, or ask the interviewer which part they want explored.

### 143.8.2 Naming a technique without the mechanism

**What it looks like.** "We'll use consistent hashing." Follow-up: "How does it work, and why is it better than modulo?" Silence.

**Why it costs you.** Name-dropping without understanding is the most common way strong-looking candidates lose depth points, because interviewers are trained to ask one level deeper.

**What to do instead.** For every technique you name, be ready to explain how it works, what problem it solves, and what it costs. "Consistent hashing places keys and nodes on a ring, so adding a node only moves the keys between it and its predecessor, roughly 1/N of them, instead of almost all of them with modulo. Virtual nodes smooth out the imbalance." (Chapter 50.)

### 143.8.3 "Just add a cache"

**What it looks like.** Every scaling question is answered with Redis.

**Why it costs you.** A cache raises immediate questions you have not answered: what is the key, what is the TTL, how is it invalidated on write, what happens on a stampede, what is the expected hit ratio. If the data changes on every read, a cache does nothing.

**What to do instead.** Specify the pattern (cache-aside, write-through), the key, the TTL, the invalidation strategy, and the stampede protection, and estimate the hit ratio (Chapters 33 and 34).

### 143.8.4 Sharding as the first scaling move

**What it looks like.** The database "might get slow", so it is sharded immediately.

**Why it costs you.** Sharding is the most expensive scaling step and it removes cross-shard joins and transactions. Proposing it before simpler steps suggests you do not know the escalation order.

**What to do instead.** Walk the ladder: query optimisation and indexes, vertical scaling, read replicas, caching, then partitioning by function, and only then sharding, each justified by a number (Chapters 9, 22, 40, 42, 47).

### 143.8.5 Forgetting hot keys

**What it looks like.** A well-partitioned design that assumes traffic is uniform across keys.

**Why it costs you.** Real traffic is skewed. One celebrity's posts, one viral URL, or one popular concert sends a large share of traffic to one partition, and adding partitions does not help.

**What to do instead.** Raise hot keys before you are asked: replicate hot read keys across cache nodes, add a random suffix to spread hot write keys, or handle celebrities with a separate path (Chapters 42 and 105).

### 143.8.6 Hand-waving distributed transactions

**What it looks like.** "The order service and the payment service will both update in a transaction."

**Why it costs you.** There is no transaction across two services' databases unless you build one, and the interviewer will ask how. Two-phase commit has blocking and availability costs; sagas have compensation complexity (Chapters 52 and 59).

**What to do instead.** Either keep the invariant inside one service's database, or choose a saga explicitly and describe the compensating action for each step, plus the outbox pattern to publish events reliably.

### 143.8.7 Ignoring concurrency

**What it looks like.** "Check if the seat is free, then book it."

**Why it costs you.** Two users do that check at the same moment and both succeed. Race conditions are the core of booking, inventory, and payment problems, and missing one is a major signal.

**What to do instead.** Name the mechanism: a conditional update (`UPDATE seats SET status = 'HELD' WHERE id = ? AND status = 'FREE'`), optimistic locking with a version column, a row lock, or a unique constraint, and explain why it is safe (Chapters 16, 51, 124).

## 143.9 Reliability, Failure Handling, and Security

### 143.9.1 Designing only the happy path

**What it looks like.** The design works when every component is up.

**Why it costs you.** Senior engineers are distinguished by what they do when things fail. An interviewer who has to ask "what if Kafka is down?" for every component will mark failure awareness low.

**What to do instead.** For each critical dependency, state what happens when it is slow and when it is down, and what the user sees (Chapter 100). "If the recommendation service is down, the page renders without recommendations. If payment is down, holds stay valid for ten minutes and we show a retry message."

### 143.9.2 Retries without backoff or idempotency

**What it looks like.** "If the call fails, we retry."

**Why it costs you.** Immediate retries multiply load on a struggling dependency and cause retry storms; retries without idempotency duplicate side effects (Chapters 20 and 61).

**What to do instead.** Exponential backoff with jitter, a retry budget, retries only on retryable errors, and idempotency keys on the operations being retried.

### 143.9.3 No monitoring or alerting story

**What it looks like.** The design ends at deployment.

**Why it costs you.** A system you cannot observe is a system you cannot operate, and interviewers for senior roles expect you to mention it.

**What to do instead.** In one or two sentences: the key metrics (latency percentiles, error rate, queue lag, saturation), tracing across services, and alerts on user-facing symptoms rather than causes (Chapters 64 and 65).

### 143.9.4 Security as an afterthought, or not at all

**What it looks like.** No mention of authentication, authorisation, encryption, or abuse.

**Why it costs you.** Public APIs need authentication and rate limiting; personal data needs encryption and access control. Omitting them in a payments or health design is a serious gap.

**What to do instead.** Mention the essentials briefly and appropriately: authentication at the gateway (OAuth2, JWT), authorisation checks in services, TLS everywhere, encryption at rest for sensitive data, rate limiting per client (Chapters 62, 66 to 68).

### 143.9.5 Multi-region without a reason

**What it looks like.** Active-active across three continents for a system with a single-country user base.

**Why it costs you.** Multi-region writes bring conflict resolution, replication lag, and large cost. Proposing it without a requirement shows you do not weigh cost.

**What to do instead.** Start with one region across multiple availability zones. Add regions for a stated reason (latency for global users, regulatory residency, or regional disaster recovery), and say whether it is active-passive or active-active and how conflicts are handled (Chapter 45).

## 143.10 Trade-offs and Wrap-up

### 143.10.1 "It depends", and then stopping

**What it looks like.** Asked to choose between two options, you say "it depends" and list factors without ever deciding.

**Why it costs you.** "It depends" is the start of an answer. Stopping there looks like an inability to commit, which is a real problem in an engineer who will make decisions.

**What to do instead.** **Say what it depends on, then decide for this system:** "It depends on whether we need replay. Here we do, because analytics must reprocess after bugs, so Kafka."

### 143.10.2 Presenting choices with no downside

**What it looks like.** Every decision is described only by its benefits.

**Why it costs you.** Every design decision costs something. Not naming the cost suggests you do not see it.

**What to do instead.** For each major decision, name what you gave up: "Fan-out on write makes reads fast, at the cost of heavy writes for users with many followers, which is why celebrities use fan-out on read." (Chapter 101.)

### 143.10.3 Running out of time before summarising

**What it looks like.** The interviewer says "we have two minutes left" while you are halfway through a deep dive.

**Why it costs you.** The interviewer's final impression is an unfinished design, and you lose the chance to show you know its weaknesses.

**What to do instead.** Watch the clock. At about 40 minutes, stop and summarise: the design in three sentences, the two biggest trade-offs, and what you would do next with more time.

### 143.10.4 Defending a mistake instead of fixing it

**What it looks like.** The interviewer points out a problem and you argue that it is not really a problem.

**Why it costs you.** Interviewers often raise issues to see how you take feedback. Defending a real flaw signals you will be hard to work with.

**What to do instead.** Acknowledge it, think briefly, and adjust: "You're right, that check-then-act races. I'll make it a conditional update instead." **Changing your design in response to a good point is a positive signal,** not a negative one. If you genuinely disagree, explain why with reasoning, not insistence.

### 143.10.5 No future improvements

**What it looks like.** The interview ends with the diagram.

**Why it costs you.** Senior candidates are expected to know where their design will strain next.

**What to do instead.** Close with two or three concrete next steps tied to growth: "At ten times this load, the seat table becomes the bottleneck for popular events, so I would partition it by event and add a virtual waiting room." (Chapter 101.)

## 143.11 Communication Throughout

### 143.11.1 Silent thinking

**What it looks like.** Long stretches of drawing or thinking without speaking.

**Why it costs you.** The interviewer grades your reasoning, and they cannot grade what they cannot hear. Silence also prevents them from steering you away from a dead end.

**What to do instead.** Think aloud, even when uncertain: "I'm deciding between a queue and a direct call here. The user doesn't need the email to be sent before we respond, so I'll use a queue."

### 143.11.2 Monologue

**What it looks like.** Twenty minutes of uninterrupted talking, never checking in.

**Why it costs you.** The interviewer may have wanted to steer you to a specific area and could not. It also feels like a presentation rather than a collaboration.

**What to do instead.** Check in at phase boundaries: "That's my high level design. Do you want me to go deeper on booking contention or on the notification path?"

### 143.11.3 Ignoring hints

**What it looks like.** The interviewer asks "what happens if two people book the same seat?" and you answer briefly and return to your plan.

**Why it costs you.** **An interviewer's question is almost always a hint about where the points are.** Brushing it off means missing the area they wanted to assess.

**What to do instead.** Treat each question as a redirection. Answer it fully, and ask whether they want you to go further there.

### 143.11.4 Jargon without substance

**What it looks like.** "We'll make it eventually consistent with a CQRS event-sourced saga orchestrated over a service mesh."

**Why it costs you.** Dense jargon invites a follow-up on each term, and if any one answer is shallow the credibility of the rest drops.

**What to do instead.** Use a term only when you can explain it in one sentence, and explain it the first time: "CQRS, meaning a separate read model built from events, so the listing page reads from a denormalised view."

### 143.11.5 A messy board

**What it looks like.** Components scattered, arrows crossing, requirements erased to make space.

**Why it costs you.** The interviewer has to reconstruct your design from fragments, and you lose track of it yourself.

**What to do instead.** Fix a layout: requirements and estimates on one side, the diagram flowing left to right or top to bottom from client to storage, a separate area for deep-dive details. Practise with whatever tool the interview uses.

### 143.11.6 Overconfidence about things you do not know

**What it looks like.** Inventing details about how a specific product works when you are unsure.

**Why it costs you.** Interviewers often know the product well. A confident wrong answer is worse than an honest "I'm not sure".

**What to do instead.** Say what you know, what you would check, and reason from first principles: "I'm not certain of DynamoDB's exact per-partition limit, but each partition has a throughput ceiling, so a hot key needs to be spread."

### 143.11.7 Underselling with excessive hedging

**What it looks like.** "I'm not sure, maybe, I think possibly we could perhaps use a cache?"

**Why it costs you.** Constant hedging reads as a lack of conviction even when the idea is right.

**What to do instead.** State decisions plainly and give the reason. Reserve uncertainty for things you are genuinely uncertain about.

## 143.12 Low Level Design Interviews

### 143.12.1 Code before entities

**What it looks like.** Writing a `ParkingLot` class with methods before identifying the nouns and their relationships.

**Why it costs you.** The structure ends up shaped by the order in which you thought of things, and it needs restructuring halfway through.

**What to do instead.** Clarify the requirements, list the entities and relationships, sketch a class diagram, then code (Chapters 3, 86, 87).

### 143.12.2 God classes

**What it looks like.** One `ParkingLotManager` doing allocation, pricing, payment, and display.

**Why it costs you.** It violates single responsibility and makes every change risky, which is what LLD interviews are designed to detect (Chapter 81).

**What to do instead.** Split by responsibility: allocation strategy, pricing strategy, payment processing, each behind an interface.

### 143.12.3 Patterns for their own sake

**What it looks like.** A factory, a builder, a singleton, and an abstract factory in a 200-line design.

**Why it costs you.** Patterns are solutions to specific problems. Applying them without the problem adds indirection and suggests memorisation.

**What to do instead.** Use a pattern when its problem appears, and name the problem: "Pricing differs by vehicle type and will change, so a Strategy" (Chapters 82 to 84).

### 143.12.4 Ignoring concurrency in LLD

**What it looks like.** A parking lot that assigns the same spot to two cars entering at once.

**Why it costs you.** Interviewers frequently ask "what if two requests arrive together?" and expect thread-safety thinking.

**What to do instead.** Identify shared mutable state and protect it: synchronised allocation, `ConcurrentHashMap`, atomic operations, or a lock per floor (Chapters 87 and 94).

### 143.12.5 No extensibility story

**What it looks like.** Asked to add electric vehicle charging spots, you modify six classes.

**Why it costs you.** Extensibility is the main thing LLD tests. Open/closed design should allow new types with minimal change.

**What to do instead.** Design around interfaces and enumerated extension points, and walk through how a new requirement would slot in.

### 143.12.6 Not writing any actual code

**What it looks like.** Forty-five minutes of diagrams and no code.

**Why it costs you.** Many LLD interviews expect working core methods. Diagrams alone do not show you can implement the design.

**What to do instead.** Leave at least fifteen minutes for code of the central methods: `park()`, `unpark()`, `calculateFee()`.

## 143.13 Recovering in the Middle of an Interview

Every candidate makes some of the mistakes above in a real interview. **What separates strong candidates is how quickly they notice and recover.** The moves below are worth practising as deliberately as the design itself.

| Situation | Recovery move |
|---|---|
| You realise you skipped requirements | "Before I go further, let me check two assumptions: roughly how many users, and does this need to be strongly consistent for X?" It costs a minute and resets the design. |
| You are lost in a deep dive | "Let me step back to the high level design and make sure the main flow is complete, then return here." |
| The interviewer finds a flaw | Acknowledge, fix, and state the trade-off of the fix. Do not apologise repeatedly. |
| You do not know something | Reason from first principles and say what you would verify. |
| You are running out of time | Stop, summarise the design and its top two trade-offs, and list what you would cover next. |
| You chose a technology and now doubt it | "On reflection, the access pattern here is mostly joins, so I'd swap Cassandra for PostgreSQL. Here's what that changes." Changing your mind with a reason scores well. |
| Your mind goes blank | Return to the requirements box and re-read it aloud. The next step usually becomes obvious. |

```mermaid
flowchart LR
    N["Notice: something is off"] --> S["Say it aloud"]
    S --> R["Return to the requirements"]
    R --> F["Fix with a stated reason"]
    F --> T["Name the trade-off of the fix"]
    T --> C["Continue"]
```

```
  NOTICE  ->  SAY IT  ->  BACK TO REQUIREMENTS  ->  FIX WITH A REASON  ->  NAME THE COST  ->  CONTINUE
```

**The interviewer cannot penalise a mistake you corrected yourself as heavily as one they had to find,** and correcting it out loud shows exactly the self-review habit they want on their team.

## 143.14 A Worked Contrast: Two Candidates, One Prompt

The prompt: **"Design the public tracking page for a logistics company."** Both candidates know the same material. The transcripts below are condensed.

**Candidate A, first three minutes.**

> "So we'll have a load balancer, then an API gateway, then a tracking microservice. It reads from Cassandra because tracking data is big. We'll put Redis in front. Kafka for events. And a CDN."

Every component is plausible. None is justified. The interviewer asks "why Cassandra?" and Candidate A says "it scales well for writes", but the page is read-only. The interviewer asks "how stale can the page be?" and Candidate A has not considered it. By minute twenty they are defending choices rather than designing.

**Candidate B, first three minutes.**

> "Let me check scope. Users enter a tracking code and see the current status and history. Is that the core, or do we also cover notifications? Just the page, good. Roughly how many lookups? Say 50 million a day, so about 600 per second average, and peaks after delivery-window emails maybe ten times that, so 6,000 per second. How fresh must it be? Within a minute is fine. And the scan events themselves come from warehouses at a much higher rate, which I'll treat as an input to this system."

Then:

> "This is overwhelmingly read-heavy and tolerates a minute of staleness, so the read path is the design. Scan events land in Kafka; a consumer writes the latest status and history per tracking code into a store keyed by tracking code. The page reads from that store through Redis with a 30 second TTL, and the static assets come from a CDN. 6,000 reads per second at a high hit ratio is a few hundred per second to the store. The hard part is the hot key: a viral parcel, or a big retailer's batch of a million parcels where customers all check at once. Shall I go there?"

**Same knowledge, different scores.** Candidate B asked the questions whose answers drove the design, used numbers to justify each component, kept the read path at the centre, and identified the hard problem without being asked. Candidate A listed technologies.

| | Candidate A | Candidate B |
|---|---|---|
| Requirements | None asked | Scope, scale, freshness |
| Estimates | None | QPS with peak, connected to cache load |
| Component choice | By reflex | Each tied to a requirement |
| Hard problem | Not identified | Hot keys, raised proactively |
| Communication | Monologue | Checked in before the deep dive |

## 143.15 Self-Assessment Scorecard

Score each practice session from 1 (missing) to 4 (strong). Track scores over time; the lowest row is what to practise next.

| Area | 1: missing | 2: weak | 3: solid | 4: strong |
|---|---|---|---|---|
| **Clarification** | Started drawing immediately | Asked a few questions, did not write answers | Functional and non-functional requirements written down | Also stated scope boundaries and assumptions, in under five minutes |
| **Estimation** | None | Numbers computed, never used | QPS, storage, peak factor | Each number tied to a design decision |
| **API** | None | Endpoint names only | Methods, paths, parameters | Plus idempotency, pagination, versioning where relevant |
| **Data model** | None | Database named with no reason | Entities, keys, access patterns | Plus indexes, partition key, growth plan |
| **High level design** | Boxes only | Boxes with some arrows | Numbered read and write flows | Each component justified by a requirement |
| **Deep dive** | None | Generic component | The hard part, mechanism explained | Alternatives compared, failure modes covered |
| **Failure handling** | Happy path only | Mentioned replicas | Per-dependency behaviour when slow or down | Plus retries, idempotency, degradation, observability |
| **Trade-offs** | None stated | "It depends" | A cost named for each decision | Decisions changed in response to new information |
| **Time management** | Unfinished | Rushed ending | Summary delivered | Summary plus future improvements |
| **Communication** | Silent or monologue | Occasional check-ins | Thinks aloud, takes hints | Collaborative, clear board, concise |

**A total of 30 or more across ten rows is a strong session.** Most candidates start between 15 and 20, and the fastest gains come from Clarification, Estimation, and Trade-offs, because those are habits rather than knowledge.

## 143.16 A Pre-Interview Checklist

The night before, read this and nothing else.

```
[ ] I will ask before I draw. Five minutes, then commit.
[ ] I will write requirements, with numbers, where both of us can see them.
[ ] I will estimate only what changes a decision, and say which decision.
[ ] I will write concrete endpoints, with idempotency on risky writes.
[ ] I will list access patterns before naming a database.
[ ] I will draw numbered flows, not just boxes.
[ ] I will name the hardest part and go there.
[ ] For every component: what happens when it is slow, and when it is down.
[ ] For every decision: what it costs.
[ ] At 40 minutes I will summarise, no matter what.
[ ] Every question from the interviewer is a hint.
```

## 143.17 Quick Revision Notes

- **Ask before you draw.** Five minutes of clarification, written down, then commit.
- **Non-functional requirements make it a design problem.** Get numbers for scale, latency, availability, consistency.
- **Consistency is per operation,** not a global switch.
- **Estimate only what drives a decision,** and include the peak.
- **Concrete endpoints,** with idempotency keys on payment and booking writes, and cursor pagination.
- **Access patterns before database choice.** "NoSQL scales" is a slogan.
- **Name the shard key** and test it against the queries and hot keys.
- **Draw flows, not boxes.** Number them and walk through them.
- **Add components only when a requirement demands them.** Simple first.
- **Find the hard part and go deep there.** Explain mechanisms, not names.
- **Check-then-act races** must be closed with a conditional update, lock, or constraint.
- **Design for failure:** what happens when each dependency is slow or down.
- **"It depends, and here it depends on X, so I choose Y."**
- **Name the cost of every decision.**
- **Summarise at 40 minutes** with trade-offs and next steps.
- **Think aloud, check in, treat questions as hints,** and fix mistakes openly.
- **LLD:** entities before code, single responsibility, patterns only for their problem, thread safety, write real methods.

## 143.18 Further Reading

- Alex Xu, *System Design Interview: An Insider's Guide*, volumes 1 and 2, for the four-step framework and worked examples.
- Martin Kleppmann, *Designing Data-Intensive Applications*, for the depth behind every deep-dive question.
- Gayle Laakmann McDowell, *Cracking the Coding Interview*, the chapter on system design and scalability, for the interviewer's perspective.
- The engineering blogs of the companies you are interviewing with, for their published architectures and vocabulary.
- *The Pragmatic Engineer* newsletter and Gergely Orosz's writing on senior engineering interviews.
- Chapters 97 to 101 of this book for the method these mistakes deviate from, Chapter 139 for the interview cheat sheets, Chapter 140 for the numbers to memorise, Chapter 141 for the architecture checklist, and Chapter 137 for practice questions in the FAANG style.

---

**Next chapter: Chapter 144, Glossary.** Every term the book defines, in alphabetical order, each with a short definition and the chapter where it is covered properly, so that a word met anywhere in the book can be traced back to its explanation.
