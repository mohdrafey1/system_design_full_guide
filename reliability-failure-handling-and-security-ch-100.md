# Chapter 100: Reliability, Failure Handling, and Security

## 100.1 Problem Statement

After the Saturday outage in Chapter 97, the tracking platform makes its lockers work offline. The first version does it quickly: the manifest sent to each locker includes the six-digit pickup codes for its parcels, and the locker compares typed codes against the list. Two incidents follow within a month.

**The first is theft.** The keypad has no lockout. Over one weekend, 37 parcels disappear from nine lockers in two cities. The camera footage shows people standing at the keypad for an hour at a time, typing codes. The arithmetic explains why it works: a locker holding 80 parcels has 80 valid codes out of 1,000,000, so each guess succeeds with probability 1 in 12,500. **At one guess every three seconds, an hour of typing gives about a 9 percent chance of opening a door, and a four-hour afternoon about 32 percent.** Nobody had calculated it.

**The second is a disagreement between the cloud and a locker.** A cellular outage takes 1,100 lockers offline for four hours on the third day of many parcels' 72-hour pickup windows. While they are offline, the server's expiry sweeper marks 290 parcels as expired and schedules couriers to retrieve them. Meanwhile, recipients collect many of those parcels from the offline lockers, which record the pickups locally. When the lockers reconnect, the server has already dispatched 260 courier visits, of which 214 find an empty compartment. **31 parcels that were collected are recorded as lost,** because the retrieval courier's "not found" scan arrived before the locker's pickup event, and the merchants are refunded for parcels their customers already have.

The interview version arrives at 0:35. The candidate is asked about reliability and security and says: "We'd run everything across three availability zones, add retries with exponential backoff, use replicas for the database, and secure it with HTTPS and OAuth."

**Every word is reasonable and none of it is about this system.** The interviewer asks: **"The locker has been offline for six hours. A recipient types her code. Walk me through what happens."** The candidate's design has the locker call the API, which is the Saturday outage again. Then: **"How long is the pickup code, and what stops someone guessing it?"** Six digits, no lockout, which is the weekend theft.

**The debrief:** "Generic reliability answer. Did not walk own design. Missed the offline failure mode the requirements had circled, and could not quantify the security of the code."

## 100.2 Why This Problem Exists

**Generic reliability answers are easy to produce and score nothing.** "Multiple zones, retries, replicas" applies to every system, which is exactly why it reveals nothing about whether the candidate understands this one. The interviewer is scoring whether you can **walk your own diagram** and find the failures specific to it.

**Distributed systems fail partially.** Chapter 13 makes the point in general: some components fail while others continue, and the continuing ones keep acting on information that is no longer true. The expiry sweeper was correct about the clock and wrong about the parcel, because the locker that knew the truth could not tell it.

**Offline operation creates two sources of truth.** The moment a locker can act without the cloud, the cloud and the locker can disagree, and the design must say in advance which one wins for which kind of fact. Without that rule, disagreements are resolved by whichever event arrives first, which is arbitrary.

**Security is treated as a protocol checklist** (HTTPS, OAuth) rather than as a threat model. The weakest point in this system is not the network; it is a keypad in a public place with a short numeric secret, and only arithmetic exposes how weak it is.

**And phase 8 gets five minutes.** It is the phase most often squeezed when earlier phases overrun, and it carries a whole scoring axis (operational maturity, Chapter 97, Section 97.5.2). The method has to produce signal quickly.

## 100.3 Real World Analogy

A bank branch in a town where the phone line to head office sometimes goes down.

**When the line is up,** every withdrawal is checked against the central ledger. When it is down, the branch does not close. It follows a rule book written in advance: a customer may withdraw up to a limit using their passbook, and every transaction is written in a local ledger, numbered in sequence. When the line returns, the local ledger is sent to head office, line by line.

**The rule book is the point.** The branch knows what it may do alone (small withdrawals, verified locally) and what it may not (large transfers, new accounts). **That is static stability:** the branch keeps working on the last known state, within limits decided before the outage, without needing head office to make decisions.

**Some facts belong to the branch and some to head office.** If a customer withdrew cash at the branch during the outage, that happened; head office cannot decide it did not. If head office closed the account during the outage, the branch cannot know until the line returns. **Physical facts belong to the place where they happened; policy belongs to the centre.** The expiry incident in Section 100.1 happened because head office acted on the account as if the branch had done nothing.

**And the passbook signature.** A branch can verify a customer's signature against a specimen card it holds locally, without calling anyone. That is the pickup verifier in the manifest. And a vault with a four-digit combination and no lockout is not secure no matter how strong the bank's network encryption is, which is Section 100.1's weekend.

## 100.4 Simple Explanation

**Phase 8 (0:35 to 0:40): walk every box on the diagram and ask three questions.**

```
For each component:
  1. HOW does it fail?           crash, slow, partitioned, wrong, compromised
  2. WHAT does the user see?     error, delay, wrong answer, nothing
  3. WHAT do we do?              DETECT -> CONTAIN -> RECOVER
```

**In five minutes, you cannot cover every row in depth.** So:

```
0:35  one sentence per box: "if X fails, users see Y, we do Z"     (2 min)
0:37  go deep on the failure tied to the central constraint         (2 min)
      here: the locker offline for hours
0:39  security: threat model by actor, then the weakest point      (1 min)
      here: the pickup code at a public keypad
```

**Three ideas carry this phase for the locker network:**

```
STATIC STABILITY    the locker keeps working on its last manifest, within
                    rules decided in advance, when the cloud is unreachable

AUTHORITY SPLIT     the locker is the authority for PHYSICAL facts
                    (a door opened, a parcel went in, a parcel came out);
                    the cloud is the authority for PROMISES
                    (reservations, expiry policy, who may open what)

QUANTIFIED SECURITY the code's strength is arithmetic: valid codes divided
                    by code space, times guesses allowed. Calculate it.
```

## 100.5 Technical Deep Dive

### 100.5.1 Walking the diagram

**Take Chapter 99's diagram and fill one row per component.** This is the table to have in your head; in the interview, speak one line of it per box.

| Component | Failure | User sees | Detect | Contain and recover |
|---|---|---|---|---|
| Search instance | Crash or lag | Nothing (others serve) or stale bands | Health check; lag over 30 s | Load balancer removes it; restart rebuilds from compacted topic |
| All search instances | Kafka unavailable | Bands frozen at last state | Lag alarm on all | **Serve stale with `as_of`**; reservation remains truth |
| Reservation service | Crash | Retry succeeds on another instance | Health check | Stateless; natural idempotency makes retries safe |
| PostgreSQL primary | Crash | Reservations refused for ~30 s | Failover manager | Promote synchronous standby; 503 with `Retry-After` meanwhile |
| Outbox relay | Stops | Search freshness degrades | Outbox age alarm | Rows wait in the table; relay resumes from the oldest |
| Kafka | Broker loss | Nothing (replicated) | Under-replicated partitions | `acks=all`, `min.insync.replicas=2`, replication factor 3 |
| Lifecycle service | Crash or bug | Delayed status, delayed notifications | Consumer lag | Idempotent consumers; replay from Kafka |
| Device gateway | Node loss | Lockers reconnect elsewhere | Connection count drop | Jittered reconnect; lockers operate offline meanwhile |
| Locker link | Offline for hours | **Nothing at the locker** | Missed heartbeats | **Static stability, Section 100.5.2** |
| Locker hardware | Door jams | Courier cannot use that compartment | Door sensor | Device marks it out of service, assigns another, reports |
| Notification platform | Down | Code arrives late | Delivery lag | Queue holds messages; app shows code too |
| Recipient | Never collects | Parcel expires | Deadline sweep | **Retrieval only after the locker confirms, Section 100.5.3** |
| Whole region | Outage | Reservations unavailable | Multi-zone health | Run across three zones; region failover is a future improvement (Chapter 101) |

**Notice the pattern in the "user sees" column.** The design tries to make most failures invisible or soft: stale bands instead of errors, delayed notifications instead of lost ones, an offline locker that still opens. **Only the reservation primary's failover produces a visible error,** and that is a deliberate choice from Chapter 14: during the failover window the system refuses reservations rather than risk double booking.

**The database row deserves one more sentence,** because the interviewer will ask. Asynchronous replication can lose the last few committed transactions on failover (Chapter 48), which here would be a reservation the merchant was told succeeded. **The reservation database uses synchronous replication to one standby,** so a commit is acknowledged only after the standby has it. That adds a millisecond or two of latency per write within a region, against a 300 millisecond budget, and makes the recovery point objective zero for promises.

### 100.5.2 The locker offline: static stability

**This is the deep dive, because N1 is the circled constraint.** The design goal: **an offline locker behaves exactly as an online one for every action it can verify locally, and refuses only what it cannot.**

**What the locker holds, refreshed whenever it is online:**

```
MANIFEST (per locker, versioned)
  expected parcels     shipment barcode hash, size, hold deadline
  deposited parcels    compartment, pickup verifier, pickup deadline,
                       retrieval flag (Section 100.5.3)
  revoked tokens       parcel IDs whose QR tokens must be refused
  server public key    for verifying signed QR tokens
  policy               lockout rules, deposit rules, version

LOCAL EVENT LOG (on flash, write-ahead)
  seq, occurred_at, type, parcel, compartment, actor
  kept until the cloud acknowledges seq
```

**Each action, offline:**

| Action | Can the locker verify it locally? | Offline behaviour |
|---|---|---|
| Courier deposits an expected parcel | Yes: barcode hash in manifest | **Accept.** Assign a free compartment, log `DEPOSITED` |
| Courier deposits an unknown parcel | No: no reservation in manifest | **Refuse.** Courier takes it to the nearest online locker or back to the depot |
| Recipient enters a valid code | Yes: verifier in manifest | **Open.** Log `COLLECTED` |
| Recipient scans a signed QR | Yes: signature and expiry | **Open.** Log `COLLECTED` |
| Courier retrieves an expired parcel | Yes: retrieval flag in manifest | **Open.** Log `RETRIEVED` |
| Courier retrieves a parcel not flagged | No | **Refuse.** Expiry is a cloud decision |

**The refusals are as important as the acceptances.** An offline locker refusing an unknown parcel costs one courier detour. Accepting it would consume capacity the cloud may have promised to someone else, breaking N2 in a way nobody discovers until a reserved parcel arrives to a full locker.

**The recipient never needs the cloud.** Her code reached her phone hours earlier, and the verifier for it reached the locker in the same manifest update that recorded the deposit. When she arrives, everything needed to open the door is already in the locker. **That is the whole of static stability: the decision's inputs are delivered before they are needed, so the decision does not depend on anything that can fail at the moment it is made.**

**And a hard constraint follows for the manifest:** a deposit made while the locker is offline produces a pickup code that the cloud only issues after the locker reconnects and reports the deposit. If the locker is offline for six hours after the deposit, the recipient is notified six hours late. **The alternative is to have the cloud issue the code at reservation time,** so the verifier is already in the manifest before the courier arrives and the recipient can be notified with the code as soon as the courier's handheld reports the scan. That is the design chosen here: codes are generated at reservation, the verifier rides in the manifest with the expected parcel, and the locker activates it at deposit.

### 100.5.3 Who wins a disagreement

**Section 100.1's expiry incident was a disagreement with no rule for resolving it.** The rule:

```
PHYSICAL FACTS: the locker is the authority.
  A door opened, a parcel went in, a parcel came out. These happened.
  The cloud records them; it never overrides them.

PROMISES AND POLICY: the cloud is the authority.
  Reservations, deadlines, who may open what, when to retrieve.
  The locker obeys the latest manifest it has.

A CLOUD DECISION ABOUT A PHYSICAL OBJECT is a REQUEST to the locker,
  not a fact, until the locker confirms it.
```

**Applied to expiry:** when a parcel's deadline passes, the lifecycle service does not mark it expired and dispatch a courier. It marks it `RETRIEVAL_REQUESTED` and adds a retrieval flag to the manifest. Retrieval is scheduled only for parcels at lockers that are online and have acknowledged the manifest version containing the flag, at which point the locker's own state confirms the parcel is still there. **An offline locker's parcels are never dispatched for retrieval;** they wait until the locker reconnects and reports what actually happened.

**On reconnect, the locker's log is applied in sequence order.** A `COLLECTED` event at 14:10 device time for a parcel whose deadline was 13:00 is still a collection: the parcel is with its owner, the capacity is released, and the retrieval request is cancelled. Late collection is a policy question (charge a fee, or allow it); it is never a lost parcel.

**Order by sequence, not by clock.** Device clocks drift and may be wrong after a power cycle. Each locker's events are ordered by its own monotonic sequence number (Chapter 98's primary key), and `occurred_at` is used only for reporting and policy, never to decide what happened first. Events from different lockers never need ordering against each other, because every parcel lives in exactly one locker.

```java
@Component
public class CustodyEventHandler {

    private final ParcelRepository parcels;
    private final CapacityRepository capacity;
    private final RetrievalScheduler retrievals;
    private final ProcessedEvents processed;

    @KafkaListener(topics = "locker-events", groupId = "parcel-lifecycle")
    @Transactional
    public void on(LockerEvent e) {
        // Idempotency: the device's (locker, seq) identifies the event.
        if (!processed.markIfNew(e.lockerId(), e.seq())) return;

        switch (e.type()) {
            case DEPOSITED -> {
                // Physical fact: record it, move reserved -> occupied once.
                if (parcels.transition(e.parcelId(), RESERVED, DEPOSITED, e.compartmentNo())) {
                    capacity.moveReservedToOccupied(e.lockerId(), e.size());
                }
            }
            case COLLECTED -> {
                // Physical fact: wins over any pending retrieval request,
                // whatever the deadline said.
                if (parcels.transitionFromAny(e.parcelId(),
                        Set.of(DEPOSITED, RETRIEVAL_REQUESTED), COLLECTED)) {
                    capacity.releaseOccupied(e.lockerId(), e.size());
                    retrievals.cancelIfScheduled(e.parcelId());
                }
            }
            case RETRIEVED -> {
                if (parcels.transition(e.parcelId(), RETRIEVAL_REQUESTED, RETRIEVED)) {
                    capacity.releaseOccupied(e.lockerId(), e.size());
                }
            }
            case DOOR_FAULT -> capacity.markOutOfService(e.lockerId(), e.compartmentNo());
        }
    }
}
```

**Every counter change is guarded by a status transition,** as in Chapter 98, so a duplicate or reordered event cannot release capacity twice. The `processed` check and the state change happen in the same transaction, so a crash between them cannot apply an event without recording it, or record it without applying it.

### 100.5.4 Never losing a custody event

**N5 says custody events are never lost.** Trace the path and close every gap:

| Hop | Risk | Guard |
|---|---|---|
| Door sensor to locker log | Power loss before write | Write-ahead to flash before acknowledging the action on screen |
| Locker log to gateway | Link drops mid-upload | Events kept until the cloud acknowledges their sequence number |
| Gateway to Kafka | Broker failure | Producer `acks=all`, idempotent producer; gateway acks the device only after Kafka acks |
| Kafka storage | Broker loss | Replication factor 3, `min.insync.replicas=2` |
| Kafka to lifecycle service | Crash mid-processing | Commit offset after the database transaction; idempotent handler |
| Database write to change events | Crash between write and publish | **Transactional outbox** (Chapter 99) |
| Long-term retention | Table growth | Monthly partitions archived to object storage before drop |

```yaml
# Gateway producer: a custody event is acknowledged to the locker only
# after it is durable on at least two Kafka brokers.
spring:
  kafka:
    producer:
      acks: all
      retries: 2147483647
      properties:
        enable.idempotence: true
        max.in.flight.requests.per.connection: 5
        delivery.timeout.ms: 120000
    consumer:
      enable-auto-commit: false
      isolation-level: read_committed
```

**The chain is only as strong as its acknowledgements.** Each hop acknowledges the previous one only after its own write is durable. The locker deletes an event only after the cloud acknowledges it; the gateway acknowledges only after Kafka has it on two brokers. **If any hop acknowledges early, an event can be lost in the gap, and custody evidence has no tolerance for that.**

### 100.5.5 Timeouts, retries and degradation on the request path

**The merchant path, which is synchronous, gets explicit budgets** (Chapters 60 and 61):

```
merchant timeout (their side)          3 s
  gateway -> reservation service       1 s timeout, no retry at the gateway
    reservation service -> PostgreSQL  statement timeout 500 ms
  on 503 during failover               Retry-After: 5
merchant retries                       with backoff and jitter; natural
                                       idempotency makes every retry safe
```

**Retry in one layer only.** If the gateway, the service and the client all retried three times, one slow database call could become 27. The client retries, because only the client knows whether the checkout is still waiting; the inner layers fail fast.

**A circuit breaker around the database** in the reservation service converts a struggling primary into fast 503s, so threads are not held for the full timeout while the merchant has already given up (Chapter 60).

**Degradation, decided in advance:**

| Dependency down | Degraded behaviour |
|---|---|
| Availability stream | Search serves last known bands with `as_of`; 409s rise slightly |
| Reservation primary (failover) | 503 with `Retry-After`; checkout offers home delivery if retries fail |
| Notification platform | Messages queue; recipient app and tracking page show the code |
| Device gateway | Lockers run offline on their manifests |
| Telemetry store | Heartbeats dropped; online status computed from gateway connections instead |

**Reconciliation is the last line of defence.** Every night, each locker reports a snapshot of its physical state (which compartments hold which parcels), and a job compares it with the database. Mismatches go to an operations queue. **Reconciliation catches the bugs you did not anticipate,** and in a system that mixes physical and digital state, there will be some.

### 100.5.6 Security: the threat model by actor

**Start from actors, because Chapter 97 already listed them.** For each: how is it authenticated, what may it do, and what is the worst it could do if compromised?

| Actor | Authentication | Authorization | Worst case if compromised | Mitigation |
|---|---|---|---|---|
| Merchant | OAuth2 client credentials (Chapter 67) | Own shipments only | **Reservation hoarding:** fill lockers with fake holds | Per-merchant rate limits and active-hold quotas (Chapter 62) |
| Courier | OAuth2 with short-lived tokens on a managed handheld | Parcels on their route today | Open compartments of other parcels | Locker only opens for barcodes in its manifest; retrievals only when flagged |
| Recipient | Pickup code or signed QR | One parcel | Collect someone else's parcel | Section 100.5.7 |
| Locker device | **mTLS with a per-device certificate in a secure element** (Chapter 68) | Its own manifest and events only | Forged events: fake collections | Per-device identity; events from locker A cannot mention locker B's parcels; reconciliation |
| Ops staff | SSO with MFA | Role-based; remote door open requires two people | Remote opening of any door | Audit log, dual approval, alerts on remote opens |

**Data minimisation is part of security.** The locker holds no names, phone numbers or addresses: only barcode hashes, verifiers and compartment numbers. A stolen locker controller leaks nothing personal. Personal data stays in the cloud, encrypted at rest, with retention limits.

**Physical compromise is out of the software's reach.** Someone who breaks open a locker can take its contents regardless of any code. The software's job is to ensure that compromising one locker does not compromise others: per-device keys, per-locker verifier keys, and no fleet-wide secrets on any device.

### 100.5.7 Security: the pickup code, quantified

**The keypad is the weakest point in the system** because it is public, unattended and accepts a short secret. Section 100.1's arithmetic generalises:

```
p(guess succeeds) = active parcels at the locker / code space
P(success over N guesses) ~= 1 - e^(-N x p)
```

For a locker with 80 active parcels:

| Code | Keypad policy | Guesses per day | P(success) per locker per day |
|---|---|---|---|
| 6 digits | No lockout, one guess per 3 s | 28,800 | **~90%** |
| 6 digits | 5 failures, then 15 minute lockout | ~480 | ~3.8% |
| 6 digits | Progressive lockout, capped at 24 failures per day | 24 | ~0.19% |
| **8 digits** | **Progressive lockout, capped at 24 failures per day** | **24** | **~0.002%** |

**The calculation drives the choice:** eight-digit codes with a progressive lockout (a minute after five failures, an hour after ten, keypad disabled for the day after twenty-four, with an operations alert and the camera clip attached). The signed QR in the recipient's app is the preferred path and cannot be guessed at all. **A lockout without a cap only slows the attacker; a cap bounds them.** Codes are unique among active parcels at their locker, which the server checks when generating them.

**The code is never stored in plain form,** on the locker or in the database. The cloud generates it, sends it once to the notification platform, and keeps only a verifier. The locker receives the verifier in its manifest:

```java
// On the locker. The manifest maps verifier -> parcel. The per-locker key
// lives in the secure element; a stolen manifest is useless elsewhere.
public final class KeypadVerifier {

    private final Mac mac;                                  // HmacSHA256, locker key
    private final Map<ByteBuffer, ManifestParcel> byVerifier;
    private final ProgressiveLockout lockout;

    public KeypadResult tryCode(String code, Instant now) {
        if (lockout.isLocked(now)) {
            return KeypadResult.locked(lockout.unlocksAt());
        }
        byte[] v = mac.doFinal(code.getBytes(StandardCharsets.US_ASCII));
        ManifestParcel p = byVerifier.get(ByteBuffer.wrap(v));
        if (p == null || !p.isCollectable(now)) {
            lockout.recordFailure(now);         // alerts ops at the daily cap
            return KeypadResult.rejected();
        }
        lockout.reset();
        return KeypadResult.open(p.compartmentNo());
    }
}
```

**The signed QR token works offline and cannot be forged,** because the locker holds only the server's public key:

```java
// Token body: parcelId, lockerId, expiresAt. Signed by the cloud with
// Ed25519; verified on the locker with no network call.
public final class PickupTokenVerifier {

    private final PublicKey cloudKey;      // delivered in the manifest, rotatable
    private final long lockerId;
    private final Set<UUID> revoked;       // from the manifest

    public Optional<UUID> verify(PickupToken token, Instant now) throws GeneralSecurityException {
        Signature sig = Signature.getInstance("Ed25519");
        sig.initVerify(cloudKey);
        sig.update(token.body());
        if (!sig.verify(token.signature())) return Optional.empty();

        PickupClaim claim = PickupClaim.parse(token.body());
        if (claim.lockerId() != lockerId)      return Optional.empty();  // wrong locker
        if (now.isAfter(claim.expiresAt()))    return Optional.empty();  // expired
        if (revoked.contains(claim.parcelId())) return Optional.empty(); // cancelled
        return Optional.of(claim.parcelId());
    }
}
```

**The residual risk, stated honestly:** an offline locker cannot learn of a revocation issued after its last sync, so a token revoked during an outage may still work until the locker reconnects. Short token lifetimes bound that window. **Saying the residual risk out loud is a stronger answer than claiming there is none.**

### 100.5.8 Reliability targets and what to measure

**Tie the targets from Chapter 97's sheet to measurements** (Chapter 64):

| Requirement | SLI | Target |
|---|---|---|
| N7 reservation availability | Successful reservation responses (excluding 409) / all | 99.95% |
| N7 search availability | Successful search responses / all | 99.9% |
| N3 search freshness | Consumer lag on `locker-availability` | < 30 s for 99.9% of minutes |
| N4 door latency | Code entry to door unlatch, measured on the device | < 2 s for 99.9% |
| N1 offline operation | Pickups succeeding while offline / attempted while offline | Same as online |
| N5 custody | Reconciliation mismatches per day | Zero unexplained |

**N4 is measured on the device,** because it is the only place the user's experience is visible, and it should be the same whether the locker is online or offline. If offline door latency differs from online, something on the pickup path is calling the cloud, which the design said it must not.

## 100.6 Architecture Diagram

Chapter 99's design with failure domains and authority marked:

```mermaid
graph TB
    subgraph Locker["LOCKER: authority for PHYSICAL facts"]
        KP[Keypad and QR reader<br/>HMAC verifier, signed tokens<br/>progressive lockout]
        MF[Manifest<br/>expected, deposited, flags,<br/>revocations, public key]
        LOG[Local event log<br/>seq, write-ahead, kept until acked]
        SE[Secure element<br/>device cert, locker key]
    end

    subgraph Cloud["CLOUD: authority for PROMISES and POLICY"]
        DG[Device gateway<br/>mTLS per device]
        K[[Kafka<br/>acks=all, RF 3, min ISR 2]]
        LC[Lifecycle service<br/>idempotent, transition-guarded]
        PG[(PostgreSQL<br/>sync standby, RPO 0)]
        REC[Nightly reconciliation]
    end

    KP --> MF
    KP --> LOG
    LOG -->|upload, ack by seq| DG
    DG -->|ack only after Kafka ack| K
    K --> LC
    LC --> PG
    PG -->|manifest delta,<br/>retrieval REQUESTS| MF
    LOG -.->|daily physical snapshot| REC
    REC -.-> PG
```

```
  LOCKER  (authority for PHYSICAL facts)          CLOUD  (authority for PROMISES)
  +-------------------------------------+         +---------------------------------+
  | keypad: HMAC(locker key, code)      |         | device gateway: mTLS per device |
  |   progressive lockout, capped/day   |         |   acks only after Kafka acks    |
  | QR: Ed25519 signature, expiry,      |  events | Kafka: acks=all, RF 3, ISR 2    |
  |   revocation list                   | ------> | lifecycle: idempotent, guarded  |
  | manifest: expected, deposited,      |  by seq |   by status transitions         |
  |   retrieval FLAGS, public key       |         | PostgreSQL: sync standby, RPO 0 |
  | local log: write-ahead, kept until  | <------ |                                 |
  |   cloud acks the sequence number    | manifest| expiry -> RETRIEVAL_REQUESTED   |
  | secure element: device cert, key    |  delta  |   (a request, not a fact)       |
  +-------------------------------------+         | nightly reconciliation vs locker|
                                                  +---------------------------------+
  OFFLINE: everything left of the line keeps working for every action it can verify.
           It REFUSES what it cannot: unknown deposits, unflagged retrievals.
  RULE:    a cloud decision about a physical object is a request until the locker confirms.
```

## 100.7 Request Flow

A pickup during a six-hour outage, then reconnection and reconciliation:

```mermaid
sequenceDiagram
    participant R as Recipient
    participant L as Locker (offline)
    participant G as Device gateway
    participant K as Kafka
    participant LC as Lifecycle service
    participant DB as PostgreSQL

    Note over L: offline since 09:00; manifest v1843 from 08:55
    Note over LC: 13:00 deadline passes for parcel P
    LC->>DB: P -> RETRIEVAL_REQUESTED (no courier: locker offline)
    R->>L: 14:10 types 8-digit code
    L->>L: HMAC(locker key, code) found in manifest: P, compartment 17
    L->>L: write-ahead COLLECTED seq 5521, open door 17
    L-->>R: door opens in under 2 s
    Note over L: 15:00 link returns, after jittered delay
    L->>G: upload seq 5490..5530
    G->>K: produce, acks=all
    K-->>G: ack
    G-->>L: acked through 5530
    K->>LC: COLLECTED P (seq 5521)
    LC->>DB: dedupe (locker, 5521); P RETRIEVAL_REQUESTED -> COLLECTED; release capacity
    Note over LC,DB: physical fact wins; no courier was dispatched; nothing marked lost
    L->>G: pull manifest delta since v1843
```

1. **The deadline passes while the locker is offline;** the cloud records a request, not a fact, and dispatches nobody.
2. **The recipient's code is verified locally** in milliseconds against a verifier delivered hours earlier.
3. **The collection is written to flash before the door opens.**
4. **On reconnect, upload is jittered and acknowledged by sequence** only once Kafka holds the events durably.
5. **The lifecycle service applies the physical fact,** which overrides the pending retrieval request, releases capacity exactly once, and leaves nothing marked lost.

## 100.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Failure walk | Finds this system's failures | Generic "zones, retries, replicas" | One row per box: fails how, user sees what, we do what |
| Manifest | Inputs for offline decisions | Missing data, so the locker must call the cloud | Codes and verifiers delivered at reservation |
| Offline rules | What the locker may do alone | Accepts unknown deposits, breaking N2 | Accept only what it can verify; refuse the rest |
| Authority split | Resolves disagreements | First event to arrive wins | Locker for physical facts, cloud for promises |
| Retrieval requests | Expiry without false losses | Cloud dispatches couriers to offline lockers | Request in manifest; dispatch only when confirmed |
| Sequence ordering | Correct order per locker | Device clocks drift | Order by device sequence, never by timestamp |
| Event durability chain | N5 | Early acknowledgement leaves a gap | Each hop acks only after its own durable write |
| Synchronous standby | No lost reservations on failover | Async replication loses recent commits | Sync replication to one standby |
| Retry placement | Bounded amplification | Retries at every layer | Client retries; inner layers fail fast |
| Reconciliation | Catches unanticipated bugs | Drift between physical and digital state | Nightly locker snapshot compared with the database |
| Device identity | Trust per locker | Shared fleet secret | Per-device certificate in a secure element |
| Pickup code | Recipient authentication | Guessable at a public keypad | 8 digits, progressive capped lockout, alert |
| Signed QR | Unguessable offline pickup | Revocation not yet synced | Short lifetimes; residual risk stated |
| Data minimisation | Limits device compromise | Personal data on devices | No names, phones or addresses on lockers |

## 100.9 Production Example

**AWS's "Static stability using Availability Zones"** in the Amazon Builders' Library defines the property Section 100.5.2 relies on: a system that keeps operating in its last known good state when a dependency fails, without needing to make new decisions or acquire new resources during the failure. The article's examples are data-plane and control-plane separations inside AWS; the locker's manifest is the same idea, with the cloud as control plane and the locker as data plane.

**The Builders' Library articles on timeouts, retries and backoff with jitter,** and on avoiding insurmountable queue backlogs, are the source for Section 100.5.5's single retry layer and Section 99.5.5's jittered reconnects. Marc Brooker's companion post on exponential backoff and jitter shows with simulations why synchronised retries produce load spikes.

**AWS IoT Core's device shadow** is a published, general-purpose form of Section 100.5.3's split: the cloud holds a "desired" state and the device reports its "reported" state, and the two are reconciled when the device connects. Physical reality is what the device reports; the desired state is a request.

**The FIDO Alliance and the general literature on online guessing attacks,** along with NIST SP 800-63B's guidance on rate limiting failed authentication attempts for short secrets, support Section 100.5.7's approach: a short secret is acceptable only when the number of guesses is strictly bounded, and the bound must be calculated rather than assumed.

**Netflix's chaos engineering practice,** described in their technology blog and in *Chaos Engineering* by Basiri and colleagues, is the operational habit behind Section 100.5.1: rather than assuming the failure table is right, deliberately fail each component in production-like conditions and verify that users see what the table says they will.

## 100.10 Advantages

- **Specific to the design,** so it scores where generic answers do not.
- **Covers every box quickly,** then spends depth on the circled constraint.
- **Static stability keeps lockers working** through outages of any length, for every verifiable action.
- **The authority split resolves disagreements by rule,** eliminating false losses.
- **The event durability chain makes custody evidence lossless** across every hop.
- **Synchronous standby removes lost reservations** on failover.
- **Quantified security replaces guesswork** with a calculated bound on attack success.
- **Reconciliation catches what nobody anticipated.**

## 100.11 Limitations

- **Five minutes cannot cover every failure in depth;** the walk is a summary.
- **Offline lockers refuse unknown deposits,** costing courier detours.
- **Notifications for offline deposits** depend on the courier handheld's report, or are delayed until reconnection.
- **Revocations reach offline lockers late.**
- **Synchronous replication adds write latency** and couples the primary to its standby's health.
- **Progressive lockout can lock out legitimate recipients** during an attack on their locker.
- **Reconciliation finds problems after the fact,** not before.
- **Physical attacks are outside the software's control.**

## 100.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Static stability on the locker | Pickups and deposits through any outage | Manifest sync, local logs, device complexity | Section 97.1's Saturday |
| Refuse unverifiable actions offline | N2 holds even offline | Courier detours | Capacity promised twice |
| Expiry as a request | No false losses, no wasted trips | Retrieval waits for reconnection | Section 100.1's 214 wasted visits and 31 false losses |
| Synchronous standby | Zero lost reservations | ~1 to 2 ms per write; standby health matters | Promises lost on failover |
| Refuse reservations during failover | Correctness over availability | ~30 s of 503s | Possible double booking |
| Single retry layer | Bounded amplification | Inner layers fail fast | One slow call becomes dozens |
| 8-digit codes with capped lockout | Attack success near zero | Longer to type; attack can block a locker | Section 100.1's weekend theft |
| Signed QR | Unguessable, offline-verifiable | App needed; late revocation | Keypad codes only |
| Per-device certificates | One compromised locker stays one | Certificate lifecycle to manage | Fleet-wide secret |
| Nightly reconciliation | Unknown bugs found | A job and a queue to run | Drift accumulates silently |

The trade at the centre: **you give the locker enough data and authority to act alone, and accept the complexity of reconciling it later, in exchange for a system whose most visible function never depends on the network.** The pilot refused that trade once and stranded 2,100 people; it then made the trade carelessly and lost 37 parcels to arithmetic.

## 100.13 Common Mistakes

- **"Multiple zones, retries, replicas"** as the entire reliability answer.
- **Not walking your own diagram** box by box.
- **Spending phase 8 on generic failures** and never reaching the circled constraint.
- **Devices that call the cloud** for decisions they could make locally.
- **Offline devices accepting actions they cannot verify.**
- **Two sources of truth with no rule** for which wins.
- **Cloud decisions about physical objects treated as facts.**
- **Ordering device events by timestamp.**
- **Acknowledging before the write is durable,** at any hop.
- **Asynchronous replication for promises** that must survive failover.
- **Retries at every layer.**
- **Security as a protocol list** with no threat model.
- **Short secrets with no calculated bound** on guesses.
- **A lockout with no daily cap.**
- **Personal data on devices** in public places.
- **Claiming no residual risk.**

## 100.14 Interview Questions

1. Walk your diagram. For each box: how does it fail, what does the user see, what do you do?
2. A locker has been offline for six hours. A recipient types her code. What happens?
3. What may an offline locker do, and what must it refuse? Why?
4. The cloud and a locker disagree about a parcel. Who wins?
5. How do you guarantee no custody event is ever lost? Trace every hop.
6. Your primary database fails over. Can a merchant's confirmed reservation be lost?
7. Where do you retry, and where do you not?
8. How long is the pickup code? Prove it is secure enough.
9. How does a locker verify a QR code with no network?
10. What happens if a locker is stolen?
11. How do you stop a merchant hoarding capacity?
12. What would you measure to know the system meets its requirements?

## 100.15 Production Best Practices

- **Walk every box:** fails how, user sees what, detect, contain, recover.
- **Go deep on the failure tied to the central constraint.**
- **Deliver decision inputs before they are needed** (static stability).
- **Write offline rules explicitly:** accept what can be verified locally, refuse the rest.
- **Split authority:** physical facts at the device, promises in the cloud.
- **Turn cloud decisions about physical objects into requests** confirmed by the device.
- **Order device events by sequence number,** never by device clock.
- **Acknowledge only after durable writes,** at every hop.
- **Use synchronous replication for promises;** refuse writes during failover.
- **Retry in one layer,** with backoff and jitter; fail fast elsewhere.
- **Define degraded behaviour per dependency** before you need it.
- **Reconcile physical and digital state nightly.**
- **Threat model by actor:** authentication, authorization, worst case, mitigation.
- **Calculate guessing bounds** for any short secret; cap guesses per day.
- **Prefer signed, offline-verifiable tokens** over short codes where possible.
- **Use per-device identity** in hardware; keep personal data off devices.
- **State residual risks** explicitly.

## 100.16 Summary

Phase 8 runs from 0:35 to 0:40, and in five minutes it must produce a scoring axis of its own. The method is to walk Chapter 99's diagram box by box, asking how each component fails, what the user sees, and how the system detects, contains and recovers. Spoken as one sentence per box, the walk takes two minutes and shows that the design's failures were considered individually. The remaining time goes to the failure tied to the central constraint, and then to security. Section 100.1 shows the alternative: a generic answer about zones, retries and replicas, which applies to every system and therefore reveals nothing about this one.

**The deep failure is the offline locker, and the answer is static stability.** The locker holds a manifest with everything it needs to decide alone: expected parcels with barcode hashes, pickup verifiers, retrieval flags, revocations and the cloud's public key. Codes are generated at reservation so their verifiers reach the locker before the parcel does. Offline, the locker accepts every action it can verify locally and refuses the rest, because accepting an unknown deposit would consume capacity the cloud may have promised elsewhere. Every action is written to a local log before the door opens and kept until the cloud acknowledges its sequence number.

**Offline operation creates two sources of truth, and a rule resolves them.** The locker is the authority for physical facts; the cloud is the authority for promises and policy; and a cloud decision about a physical object is a request until the locker confirms it. Expiry therefore becomes a retrieval request, dispatched only to lockers that have confirmed the parcel is still there, and a collection reported after reconnection overrides any pending retrieval. That rule eliminates both the wasted courier visits and the false losses in Section 100.1. Events are ordered by each locker's sequence number rather than its clock, applied idempotently, and guarded by status transitions so counters move exactly once.

**The rest of the reliability design closes specific gaps.** Custody events pass through a chain in which every hop acknowledges only after its own durable write. The reservation database replicates synchronously to one standby, so a failover cannot lose a confirmed promise, and refuses reservations for the half minute it takes rather than risk double booking. Retries happen in one layer, degraded behaviour is defined per dependency in advance, and nightly reconciliation compares each locker's physical state with the database to catch the bugs nobody anticipated.

**Security starts from the actors and ends with arithmetic.** Merchants, couriers, recipients, lockers and operations staff each get an authentication method, a scope, a worst case and a mitigation, from per-merchant hold quotas to per-device certificates in secure elements. The weakest point is a short secret on a public keypad, and the calculation in Section 100.5.7 shows that six digits without a lockout give a guesser a 90 percent daily chance at a full locker. Eight digits with a capped progressive lockout reduce it to about two in a hundred thousand, and signed QR tokens verified offline with the cloud's public key remove guessing altogether, with the residual risk of late revocation stated honestly.

## 100.17 Quick Revision Notes

- **Phase 8, 0:35 to 0:40.** Two minutes walking boxes, two on the constraint, one on security.
- **Per box: fails how, user sees what, detect, contain, recover.**
- **Static stability:** decision inputs delivered before they are needed; the locker works on its last manifest.
- **Offline: accept what can be verified locally, refuse the rest.**
- **Authority split:** locker = physical facts; cloud = promises and policy.
- **Cloud decisions about physical objects are REQUESTS** until confirmed. Expiry -> retrieval request.
- **Order by device sequence, never device clock.**
- **Every hop acks only after a durable write.** `acks=all`, RF 3, min ISR 2, outbox.
- **Sync standby for promises (RPO 0); refuse writes during failover.**
- **Retry in ONE layer.** Fail fast elsewhere.
- **Nightly reconciliation** of physical vs digital state.
- **Threat model by actor:** authN, authZ, worst case, mitigation.
- **Code security = active parcels / code space x guesses.** 6 digits, no lockout: ~90%/day. **8 digits, capped lockout: ~0.002%.**
- **Signed QR (Ed25519), verified offline;** state the late-revocation risk.

## 100.18 Mini Quiz

1. Why does "multiple availability zones, retries and replicas" score poorly as a reliability answer?
2. What exactly makes the locker statically stable for pickups?
3. Why must an offline locker refuse a parcel that is not in its manifest?
4. How does the authority split prevent Section 100.1's false losses?
5. Why use synchronous replication for the reservation database, and what does it cost?
6. A locker holds 80 parcels with 6-digit codes and a "5 failures, 15 minute lockout" policy. Is that secure?
7. Why is a signed QR token safe to verify offline, and what is its weakness?

**Answers**

1. Because it applies to every system and therefore demonstrates nothing about this one. The interviewer is scoring whether the candidate can find the failures specific to their own design, and the most important failure here, a locker offline for hours with a recipient standing in front of it, is not addressed by zones, retries or database replicas at all: none of them help a device that cannot reach the cloud. The answer that scores walks the actual diagram, names each component's failure and its user-visible effect, and then goes deep on the failure tied to the requirement the candidate circled at minute seven. Specificity is the signal.

2. Every input to the pickup decision is delivered to the locker before the pickup happens, so the decision depends on nothing that can fail at that moment. The code is generated at reservation time; its verifier, computed with the locker's own key, travels to the locker in the manifest with the expected parcel; the recipient receives the code on her phone. When she types it, the locker computes the HMAC locally, finds the parcel and compartment in its manifest, writes the collection to its local log and opens the door. No network call is on that path, online or offline, which is also why the two-second door latency is the same in both cases.

3. Because accepting it would consume physical capacity that only the cloud knows how to account for. The cloud may already have promised that compartment's capacity to a reservation the locker has not yet heard about, since its manifest is hours old. If the locker accepted the unknown parcel, the reserved parcel could arrive to a full locker, breaking the never-double-book requirement in a way nobody would discover until a courier stood in front of it. Refusing costs one courier detour to another locker or the depot, which is cheaper and visible immediately. The general rule is that an offline device may do anything it can verify locally and nothing whose correctness depends on state it cannot see.

4. It changes what the cloud does when a deadline passes. Instead of marking the parcel expired and dispatching a courier, which treats a policy decision as a physical fact, the cloud records a retrieval request and adds a flag to the manifest. Couriers are dispatched only for lockers that are online and have confirmed the parcel is still there. If the locker was offline and the recipient collected the parcel in the meantime, the locker's collection event arrives on reconnection and, being a physical fact, overrides the pending request: the parcel is marked collected and capacity is released. No courier was sent to an empty compartment, and no "not found" scan exists to make the parcel look lost.

5. Because with asynchronous replication a failover can lose the most recent committed transactions, and here those are reservations the merchant has already been told succeeded. The merchant would then ship a parcel to a locker with no record of its reservation, and the capacity could be promised to someone else. Synchronous replication to one standby means a commit is acknowledged only after the standby has it, so the promoted standby has every confirmed reservation. The cost is a millisecond or two of extra latency per write within a region, which is small against a 300 millisecond budget, and a dependency on the standby's health, usually handled by allowing a fallback to asynchronous mode with an alert if the standby fails.

6. No. Each guess succeeds with probability 80 in 1,000,000, or 1 in 12,500. The lockout permits five guesses per quarter hour, about 480 per day, so the probability of opening some door within a day is roughly 1 minus e to the power of minus 480 divided by 12,500, which is about 3.8 percent. Across a network of thousands of lockers, a small number of persistent attackers would succeed regularly. The fix is to cap guesses per day, not just slow them, and to widen the code space: eight digits with a progressive lockout capped at 24 failures per day gives about 0.002 percent per locker per day, with an operations alert when the cap is reached.

7. Because verifying a signature requires only the public key, which is not secret, and forging one requires the private key, which never leaves the cloud. The locker checks that the signature is valid, the token names this locker, and it has not expired, all without a network call, and an attacker cannot construct a valid token by guessing because the signature space is astronomically large. The weakness is revocation: if a parcel is cancelled or its token reissued while the locker is offline, the locker does not learn of it until it next syncs, so the old token keeps working for that interval. Short token lifetimes bound the window, and stating that residual risk explicitly is part of a strong answer.

## 100.19 Hands-on Exercise

**Part 1: walk a diagram.** Take Chapter 99's diagram and fill the table in Section 100.5.1 without looking. Then compare. For each row you missed, write the user-visible effect.

**Part 2: build static stability.** Implement a locker simulator with a manifest, a keypad verifier and a local event log. Cut its network for six hours of simulated time while scripted recipients and couriers act. Confirm every verifiable action succeeds and every unverifiable one is refused.

**Part 3: reproduce the expiry incident.** Implement expiry as a fact with immediate courier dispatch. Run the outage from Part 2 across a deadline. Count wasted visits and false losses. Re-implement expiry as a request and rerun.

**Part 4: break the durability chain.** Make the gateway acknowledge the locker before Kafka acknowledges. Kill a broker mid-upload and count lost events. Restore the correct ordering and repeat.

**Part 5: attack the keypad.** Simulate an attacker typing one code every three seconds against a locker with 80 active parcels. Measure time to first success under each policy in Section 100.5.7. Compare with the formula.

**Part 6: offline QR tokens.** Implement Ed25519 signing in a Spring Boot service and verification on the simulator. Revoke a token while the locker is offline and measure how long it remains usable.

**Part 7: fail over.** Run PostgreSQL with asynchronous replication, make reservations at a high rate, and kill the primary. Count confirmed reservations missing on the new primary. Switch to synchronous replication and repeat.

**Part 8: five minutes.** Present phase 8 for the locker network to a partner in exactly five minutes: the walk, the offline deep dive, and the code arithmetic.

## 100.20 Further Reading

- Amazon Builders' Library, "Static stability using Availability Zones", "Timeouts, retries, and backoff with jitter", and "Avoiding insurmountable queue backlogs".
- Marc Brooker, "Exponential Backoff And Jitter", AWS Architecture Blog.
- AWS IoT Core developer guide, "Device Shadow service".
- NIST Special Publication 800-63B, Digital Identity Guidelines, on throttling failed authentication attempts.
- Ali Basiri et al., *Chaos Engineering*, and the Netflix Technology Blog on chaos experimentation.
- *Site Reliability Engineering*, Google, chapters on service level objectives and handling overload.
- RFC 8032, Edwards-Curve Digital Signature Algorithm (EdDSA).
- Chapters 12 (durability), 13 (fault tolerance), 14 (CAP), 48 (database failover), 60 (circuit breaker), 61 (retry patterns), 64 (observability), 66 (authentication and authorization), 67 (OAuth2 and JWT) and 68 (transport security) of this book, and Chapter 128 for another fleet of intermittently connected devices.

---

**Next chapter: Chapter 101, Trade-offs and Future Improvements.** Phase 9, the last five minutes: assembling every decision from the interview into a ledger of what was gained, what it cost and which choices are reversible, then answering "what would you do next?" with improvements ranked by the numbers rather than by fashion.
