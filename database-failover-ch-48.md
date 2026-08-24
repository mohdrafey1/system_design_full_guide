# Chapter 48: Database Failover

## 48.1 Problem Statement

Chapter 44 built the machinery: quorum, fencing, promotion, rewind. The tracking platform has all of it, running Patroni with a three-node etcd cluster. On paper the recovery time objective is 30 seconds.

The first real failover takes **eleven minutes and forty seconds** to full service. Here is where the time actually went, because almost none of it is in the part Chapter 44 covered.

**0 to 22 s: detection.** The leader's host was fine; its disk stalled. Patroni's health check ran a query that hung rather than failing, so the check timed out rather than erroring, and the lease had to expire.

**22 to 31 s: promotion.** Election, fencing, and 6 seconds of replay backlog. This is the only part anyone had measured.

**31 to 94 s: connection pools.** Two hundred application instances held established TCP connections to the old leader. Those sockets did not error, they hung, until each instance's socket timeout fired. Nobody had set one, so the JVM default applied.

**94 to 160 s: thundering herd.** All 200 instances reconnected simultaneously. The new leader, with a cold buffer cache, received 10,000 connection attempts in four seconds and rejected most of them. The instances retried immediately, without backoff.

**160 to 400 s: cold cache.** The new leader's `shared_buffers` was empty. Queries that took 2 milliseconds took 200. Every timeout in the application fired, and the retry storm from Chapter 61 began.

**400 to 700 s: downstream recovery.** The notification service's circuit breaker had opened during the outage and its half-open probe interval was 60 seconds. Kafka consumer lag had built to 400,000 messages. Two batch jobs had died and needed manual restart.

**And 340 acknowledged writes were gone,** because the synchronous standby had been removed from the configuration during an unrelated maintenance three weeks earlier, and nobody noticed.

**The database failed over in 31 seconds. The system recovered in 11 minutes.** That gap is what this chapter is about.

## 48.2 Why This Problem Exists

**Failover is a system event, not a database event.** The database is one participant. Connection pools, caches, circuit breakers, message consumers, and batch jobs all have their own recovery behaviour, and they compose badly.

**Detection is the largest and least measured term.** A hung process is harder to detect than a dead one, because nothing errors, and health checks that share the failure mode do not fire.

**Clients hold state the database cannot change.** An established TCP connection to a demoted leader does not know it has been demoted, and the socket will not error until something times out.

**A new leader is cold,** so it is slower exactly when it is receiving all the traffic, which is where Chapter 13's metastable failure begins.

**And configuration drifts silently.** The synchronous standby was removed and nothing tested it, because the only test of a failover configuration is a failover.

## 48.3 Real World Analogy

An airline diverting a flight to another airport.

**The decision itself takes seconds.** The captain declares, ATC assigns, and the aircraft turns. That is the promotion, and it is the part everyone imagines when they think about diversion.

**Then the passengers are at an airport with no arrangements.** Ground crew who did not expect them, no gate assigned, baggage systems that do not know these bags are here. The plane landed in minutes; the passengers reach their destination hours later.

**Everyone arrives at once.** Two hundred people at a desk staffed for a trickle. Each one asks the same question and the queue does not move, which is a thundering herd.

**The alternate airport is not warmed up for this.** Its staff know the routine but not this flight, so everything takes longer than at the home airport, which is a cold cache.

**Connecting flights, hotel bookings, and hire cars all fail independently,** each with their own rebooking process and their own delays. That is the downstream recovery.

**And the emergency equipment was checked eighteen months ago.** The diversion is when you discover what was quietly missing.

## 48.4 Simple Explanation

**Failover is switching to a standby when the primary fails, and it is a system-wide event whose duration is dominated by everything except the switch.**

The two numbers that define the requirement:

| | Meaning | Question it answers |
|---|---|---|
| **RTO** Recovery Time Objective | How long until service resumes | How much downtime is acceptable? |
| **RPO** Recovery Point Objective | How much data may be lost | How many seconds of writes can vanish? |

**RPO is set entirely by your replication configuration** and nothing else can change it:

```
Async replication only        RPO = the replication lag at failure
                                    (unbounded; 340 writes in Section 48.1)

One synchronous standby       RPO = 0 for committed writes
                                    (and writes block if it is unreachable)

Semi-sync, ANY 1 of 3         RPO = 0, tolerating two failures
                                    THIS is the practical answer
```

**RTO is the sum of terms, and the database is one of them:**

```
RTO = detection
    + agreement
    + fencing
    + replay backlog
    + promotion
    + client reconnection        <- usually the largest, and unmeasured
    + cache warm-up              <- the tail nobody counts
    + downstream recovery        <- circuit breakers, consumers, jobs

Section 48.1:
      22  + 9              + 63             + 240        + 300
   detection  promotion   reconnection    cache warm   downstream
   ------------------------------------------------------------
   = 634 seconds, against a stated RTO of 30.
```

**The single most useful thing in this chapter:** the stated RTO is almost always just the second term. Measure the whole sum, once, on a real system, and use that number.

## 48.5 Technical Deep Dive

### 48.5.1 Detection: the hardest term

Section 48.1's first 22 seconds. Three failure modes, and health checks usually catch only one.

| Failure | What the node does | Detected by |
|---|---|---|
| **Crash** | Process gone, connections refused | Anything. Instant |
| **Host loss** | No response at all | TCP timeout. Seconds |
| **Hang** | Accepts connections, never responds | **Only a timed, end-to-end check** |

The third is the dangerous one because it defeats naive checks:

```
BAD:   TCP connect succeeds -> healthy
       A hung Postgres still accepts connections.

BAD:   SELECT 1 returns -> healthy
       Answered from a cached plan, no disk touched. A stalled
       disk passes this check indefinitely.

GOOD:  a check that WRITES, with a hard timeout, and treats
       "no answer within the timeout" as a failure rather than
       as an unknown to retry.
```

```sql
-- A check that actually exercises the write path. If the disk has
-- stalled, this cannot complete, which is exactly what we need to know.
-- The timeout must be enforced by the CLIENT, not hoped for.
SET statement_timeout = '2s';
INSERT INTO heartbeat (node, at) VALUES ('leader', now())
ON CONFLICT (node) DO UPDATE SET at = now();
```

**The detection trade is a genuine dilemma:**

```
Aggressive (2 s timeout, 2 consecutive failures = 4 s):
  fast recovery
  a GC pause or a load spike triggers an unnecessary failover,
  and each unnecessary failover costs the full 11 minutes

Conservative (5 s timeout, 3 failures = 15 s):
  no false positives
  15 seconds added to every real failure
```

**The resolution is not a better threshold, it is better evidence.** Distinguish "slow" from "gone" by checking several independent signals: is the process alive, is the host reachable, is the disk responding, are replicas still receiving WAL. A leader that is slow but still streaming to replicas is degraded, not dead, and demoting it may be worse than leaving it.

### 48.5.2 Client reconnection: the largest term

Section 48.1's 63 seconds, and it is entirely in your control.

**The problem: an established TCP connection to a demoted leader does not error.** It sits there. Without an explicit timeout, the socket waits for the OS default, which can be minutes.

```java
// The settings that turn a 63-second reconnection into a 3-second one.
HikariConfig config = new HikariConfig();

// 1. Bound how long a query may hang. This is the one that matters most:
//    without it, a request thread is stuck until the OS gives up.
config.addDataSourceProperty("socketTimeout", "5");        // seconds
config.addDataSourceProperty("connectTimeout", "3");
config.addDataSourceProperty("tcpKeepAlive", "true");

// 2. Validate a connection before handing it out, cheaply.
config.setValidationTimeout(1_000);
config.setConnectionTimeout(3_000);

// 3. Recycle connections so a stale one cannot live forever.
config.setMaxLifetime(600_000);      // 10 minutes
config.setKeepaliveTime(120_000);
```

```
# Server side: PostgreSQL detects dead clients so their locks
# and transactions are released rather than held indefinitely.
tcp_keepalives_idle = 60
tcp_keepalives_interval = 10
tcp_keepalives_count = 3
```

**The thundering herd** is the second half. Two hundred instances discovering the failure simultaneously reconnect simultaneously.

```java
// Reconnect with jittered backoff. Without jitter, every instance
// retries at exactly the same moments and the herd never disperses.
long delay = Math.min(MAX_DELAY, BASE_DELAY * (1L << attempt));
long jittered = ThreadLocalRandom.current().nextLong(delay / 2, delay);
```

Chapter 61 covers this properly. The key point here: **a database that just became the leader has the least capacity it will ever have, and that is the moment it receives every client at once.**

The structural fix is a proxy holding the client connections:

```
200 app instances -> PgBouncer -> 40 server connections -> leader

Failover: PgBouncer reconnects its 40. The 200 client connections
are never disturbed. Reconnection time drops from 63 seconds to
roughly the promotion time, and there is no herd.
```

**This is the strongest argument for a connection pooler,** and it is usually presented as a connection-count argument instead.

### 48.5.3 Cold cache: the tail nobody counts

Section 48.1's 240 seconds. The new leader's buffer cache is empty, so every query does disk I/O.

```
Leader before failure:  shared_buffers 32 GB, 99.4 percent hit ratio
New leader at t=0:      shared_buffers empty, 0 percent hit ratio

Query that took 2 ms now takes 200 ms.
Every application timeout fires.
Retries multiply the load.
The new leader, already cold, is now handling 3x traffic.

This is Chapter 13's metastable failure, and it can persist
long after the original fault is gone.
```

Three mitigations, in order of effectiveness:

**Keep the cache warm continuously.** `pg_prewarm` with `autoprewarm` periodically dumps the list of cached blocks and restores it on start:

```sql
-- The buffer contents are recorded periodically and reloaded on startup.
-- On a replica this keeps its cache close to the leader's.
CREATE EXTENSION pg_prewarm;
-- postgresql.conf:
--   shared_preload_libraries = 'pg_prewarm'
--   pg_prewarm.autoprewarm = on
--   pg_prewarm.autoprewarm_interval = 300s
```

**Serve read traffic on the standby before promotion.** A replica used as a read replica (Chapter 47) has a warm cache for the read working set, which is most of it. This is a strong secondary reason to use replicas for reads.

**Admit load gradually after promotion.** Rather than accepting all traffic instantly, ramp it, so the cache fills without the system collapsing.

```java
// Ramp admission after a failover, so a cold leader is not asked
// for full throughput while it cannot deliver it.
public class WarmupAdmission {
    private final Instant promotedAt;

    public boolean admit() {
        Duration since = Duration.between(promotedAt, Instant.now());
        if (since.toSeconds() > 120) return true;              // fully warm
        double fraction = 0.2 + 0.8 * (since.toSeconds() / 120.0);
        return ThreadLocalRandom.current().nextDouble() < fraction;
    }
}
```

Shedding 80 percent of traffic for the first seconds sounds drastic, and it is much better than accepting all of it and serving none of it, which is what Section 48.1 did.

### 48.5.4 Downstream recovery

Section 48.1's final 300 seconds, and it is the term people never think about because it is not in the database at all.

| Component | Behaviour after failover | Fix |
|---|---|---|
| **Circuit breakers** | Opened during the outage; stay open for the reset interval | Short half-open probes; probe on external signal |
| **Kafka consumers** | Lag accumulated; may rebalance repeatedly | Sized headroom; avoid rebalance storms |
| **Batch jobs** | Died mid-run | Idempotent and restartable, not manual |
| **Caches** | Hold pre-failover data; may hold data that was rolled back | Bounded TTLs (Chapter 34) |
| **In-flight requests** | Unknown outcome: committed or not | Idempotency keys (Chapter 20) |
| **Distributed locks** | Held by dead processes | Lease-based, expiring (Chapter 51) |

**The in-flight request problem deserves attention** because it is a correctness issue, not a latency one:

```
Client sends a write. The leader commits it. The leader dies before
the acknowledgement reaches the client.

Client sees a timeout. Did the write happen?
  - If replicated: yes, and a retry duplicates it
  - If not replicated: no, and a retry is necessary

The client cannot distinguish these cases. Ever.
```

**The only answer is idempotency.** Chapter 20's idempotency key makes the retry produce the same outcome regardless of which case occurred. Without it, every failover produces some duplicated and some lost operations, and you will not know which.

**The rollback case is worse and subtler.** If the old leader committed writes that were not replicated, promotion discards them (`pg_rewind`, Chapter 44). A cache populated from those writes now holds data that never existed in the surviving history. Bounded TTLs are what limit the damage.

### 48.5.5 The runbook

Failover should be a rehearsed procedure, not an improvised one. Even fully automated, the human procedure matters for the cases automation declines to handle.

```
BEFORE (continuously, not at incident time)
  [ ] Synchronous standby configured and VERIFIED this week
  [ ] maximum_lag_on_failover set to your RPO tolerance
  [ ] Client socket timeouts set in every service
  [ ] Connection pooler in place
  [ ] Cache warming enabled on standbys
  [ ] Idempotency keys on every write path
  [ ] Failover rehearsed within the last month, with the time recorded

DURING
  1. Confirm the leader is genuinely failed, not slow.
     Check: process alive? host reachable? disk responding?
     replicas still receiving WAL?
  2. Note the current replication lag on each standby.
     This is your actual RPO for this event. Write it down.
  3. Let automation proceed, or promote the MOST CURRENT standby.
  4. Verify fencing took effect. The old leader must be unable to write.
  5. Confirm the proxy is routing to the new leader.
  6. Ramp traffic rather than admitting it all at once.
  7. Verify downstream: circuit breakers closed, consumer lag falling,
     batch jobs restarted.

AFTER
  8. Reconcile: identify writes lost to the promotion. The rewind
     log tells you which. Notify whoever needs to know.
  9. Rebuild or rewind the old leader and reattach it.
 10. Restore the synchronous standby configuration.
 11. Record the ACTUAL time for each phase. This becomes your RTO.
```

**Step 2 is the one that gets skipped and matters most,** because after promotion the evidence of what was lost is gone.

### 48.5.6 Testing: the only thing that makes any of this true

**A failover configuration that has not been exercised is a hypothesis.** Section 48.1's missing synchronous standby existed for three weeks and nothing revealed it.

```
Monthly, in production, during business hours, announced:
  planned switchover. Measure every phase.

Quarterly, in staging, unannounced:
  kill -9 the leader. Measure.
  Stall the leader's disk. Measure detection specifically.
  Partition the leader from etcd but not from clients. Verify fencing.
  Fail over with a 60-second replica lag. Verify RPO enforcement.

Continuously, automated:
  verify the synchronous standby is present and current
  verify replication lag is within budget
  alert if no failover has been rehearsed in 45 days
```

**Business hours matters.** A failover rehearsed at 3am with no traffic measures none of the terms that dominate: connection reconnection, thundering herd, cold cache, and downstream recovery all require load to be visible.

## 48.6 Architecture Diagram

```mermaid
graph TB
    C[Clients] --> PB[PgBouncer<br/>holds client connections;<br/>only IT reconnects on failover]
    PB --> HA[HAProxy<br/>routes by node role]

    HA --> L[(LEADER)]
    HA -.->|after promotion| S1[(Standby A<br/>synchronous<br/>RPO = 0)]

    L -->|WAL sync| S1
    L -->|WAL async| S2[(Standby B<br/>read replica:<br/>WARM CACHE)]

    E[etcd quorum<br/>lease, term, fencing] -.-> L
    E -.-> S1

    HC[Health check:<br/>WRITES with a hard timeout<br/>detects a HUNG leader,<br/>not just a dead one] -.-> L

    subgraph "recovery terms after promotion"
        R1[reconnection: absorbed by PgBouncer]
        R2[cache warm: pg_prewarm + read traffic]
        R3[downstream: breakers, consumers, jobs]
    end
```

```
  clients
     |
  PgBouncer   <- holds the 200 client connections.
     |           On failover ONLY these 40 server conns reconnect.
  HAProxy        Removes the reconnection term and the herd entirely.
     |
   LEADER --sync--> standby A   RPO = 0. Promotion candidate.
     |    --async-> standby B   serves reads -> CACHE IS WARM
     |
   etcd: lease + term + fencing
   health check: WRITES, hard timeout -> catches a HUNG leader

  RTO = detection + promotion + reconnection + cache warm + downstream
        ^^^^^^^^^                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
        largest and              the terms nobody measures, and
        least measured           usually the majority of the total
```

## 48.7 Request Flow

```mermaid
sequenceDiagram
    participant A as App
    participant PB as PgBouncer
    participant L as Leader
    participant S as Standby A
    participant E as etcd

    Note over A,E: Leader's disk stalls. Process alive, accepting connections.
    A->>PB: write
    PB->>L: write
    L--xPB: no response (hung, not failed)
    Note over PB: socketTimeout = 5 s fires.<br/>WITHOUT it: minutes.
    PB-->>A: error

    E->>L: health check: INSERT with 2 s timeout
    L--xE: timeout (a SELECT 1 would have PASSED)
    E->>E: 2 consecutive failures, lease expires

    E->>L: FENCE: revoke, kill, or isolate
    E->>S: promote (term 8)
    S->>S: replay backlog
    S->>E: registered as leader

    PB->>PB: reconnect 40 server connections
    Note over A,PB: the 200 client connections were never disturbed

    A->>PB: retry with idempotency key
    PB->>S: write
    Note over S: cold cache: 200 ms, not 2 ms.<br/>Admission ramps over 120 s.
    S-->>A: committed (idempotency key prevents a duplicate)
```

1. **The hang is detected by a check that writes,** because a read-only check would pass.
2. **The client's socket timeout bounds its exposure,** which is the difference between 5 seconds and minutes.
3. **Fencing precedes promotion,** always.
4. **The pooler absorbs reconnection,** so clients never see the herd.
5. **The retry carries an idempotency key,** because the original write's outcome is unknowable.
6. **Admission ramps while the cache warms,** so a cold leader is not asked for full throughput.

## 48.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Health check | Detects failure | Read-only check passes on a hung node | A write with a hard client-side timeout |
| Detection thresholds | Trade speed against false positives | Too aggressive, so healthy leaders are replaced | Multiple independent signals |
| Synchronous standby | Sets RPO to zero | Silently removed; never verified | Continuous automated verification |
| `maximum_lag_on_failover` | Caps data loss on promotion | Unset, so a far-behind standby is promoted | Set to your RPO tolerance |
| Fencing | Disables the old leader | Skipped, producing split brain | STONITH or storage revocation |
| Client socket timeout | Bounds hang exposure | Absent, so OS defaults apply | 3 to 5 seconds, everywhere |
| Connection pooler | Absorbs reconnection | Absent, so 200 instances reconnect at once | PgBouncer in transaction mode |
| Backoff with jitter | Disperses the herd | Absent, so retries synchronise | Exponential with full jitter |
| Cache warming | Removes the cold-cache tail | Absent, so 4 minutes of degraded service | `pg_prewarm`, plus reads on standbys |
| Admission ramp | Protects a cold leader | Absent, so metastable failure | Gradual traffic ramp post-promotion |
| Idempotency keys | Make retries safe | Absent, so failover duplicates writes | On every write path |
| Rehearsal | Makes the RTO a fact | Never run, so the number is a guess | Monthly, under load, timed |

## 48.9 Production Example

**GitHub's 2018 incident**, referenced in Chapter 41, is the canonical study of the gap between database failover and system recovery. The database-level event resolved in under a minute; full consistency took over 24 hours, almost all of it reconciliation rather than restoration.

**Amazon Aurora** attacks the terms in Section 48.4 structurally rather than procedurally. Because storage is shared and replicated at the storage layer, promotion does not require replaying a backlog, and the buffer cache is decoupled from the database process so it survives a restart. Failover times in the tens of seconds come from removing terms, not from tuning them.

**Netflix's Chaos Monkey and the broader chaos engineering practice** exist precisely because of Section 48.5.6. The only way to know your failover works is to cause failures continuously, in production, so that the configuration drift in Section 48.1 is found by a rehearsal rather than by an outage.

**Every managed database's published RTO refers to the promotion step.** Their documentation is usually accurate and describes only the terms they control. The reconnection, cache, and downstream terms are yours, and they are typically the majority.

## 48.10 Advantages

- **Recovery in seconds to minutes** rather than the hours a restore from backup takes.
- **RPO of zero is achievable** with a synchronous standby, so no acknowledged write is lost.
- **Automation removes human response time,** which is otherwise the dominant term at 3am.
- **The same machinery serves planned maintenance,** turning upgrades into switchovers.
- **Rehearsal turns an incident into a procedure,** and the confidence is worth as much as the mechanism.
- **The terms are individually addressable.** Each one in Section 48.4 has a known fix.

## 48.11 Limitations

- **RTO is dominated by terms outside the database,** so database-level tuning has limited effect.
- **Detection cannot be both fast and certain,** and a hung node is genuinely hard to classify.
- **Zero RPO costs write latency and availability,** since a synchronous standby must be reachable.
- **A new leader is always cold,** and no configuration fully removes that.
- **In-flight request outcomes are unknowable,** so idempotency is mandatory rather than optional.
- **Configuration drifts silently** and only a rehearsal detects it.
- **Automation can fail over unnecessarily,** and each false positive costs a full recovery cycle.

## 48.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Aggressive detection | Lower RTO on real failures | False positives, each costing a full recovery | Slower recovery from genuine failures |
| Synchronous standby | RPO of zero | Write latency; blocked writes if unreachable | Unbounded data loss on promotion |
| `maximum_lag_on_failover` | Bounds data loss | Refuses to promote, so longer unavailability | Silent loss of acknowledged writes |
| Connection pooler | Removes reconnection and the herd | Another tier to operate and make redundant | The largest RTO term stays |
| Admission ramp | Protects a cold leader | Deliberate shedding for a period | Metastable failure after promotion |
| Cache warming | Removes the cold tail | Background I/O; longer standby startup | Minutes of degraded service post-promotion |
| Automatic failover | No human response time | Risk of unnecessary failover | Downtime measured in pager response |
| Monthly rehearsal | The RTO becomes a measured fact | Deliberate disruption, and the effort | An RTO that is a hypothesis |

The trade at the centre: **every term you shorten costs either money, latency, or deliberate disruption.** The one that costs least and returns most is rehearsal, and it is the one most consistently skipped.

## 48.13 Common Mistakes

- **Quoting RTO as the promotion time,** ignoring every other term.
- **Health checks that do not write,** so a hung leader passes.
- **No client socket timeout,** making reconnection the largest term.
- **No jitter on reconnect,** producing a herd against a cold leader.
- **No admission ramp,** so a cold leader receives full traffic and collapses.
- **No idempotency keys,** so every failover duplicates and loses writes unpredictably.
- **Never verifying the synchronous standby,** so RPO is silently unbounded.
- **Rehearsing at 3am with no traffic,** which measures none of the dominant terms.
- **Not recording lag before promoting,** losing the evidence of what was lost.
- **Ignoring downstream recovery:** breakers, consumer lag, and batch jobs.
- **Reattaching an old leader without a rewind.**
- **Treating failover as a database concern** rather than a system-wide one.

## 48.14 Interview Questions

1. Define RTO and RPO. What determines each?
2. Your database fails over in 30 seconds and the system recovers in 11 minutes. Where does the time go?
3. Why is a hung leader harder to detect than a dead one, and what check catches it?
4. Why is client reconnection often the largest term, and how do you shrink it?
5. What is the cold-cache problem and what are three mitigations?
6. A client times out mid-write during a failover. Did the write happen? What must be true for the retry to be safe?
7. Why does a connection pooler help failover more than it helps connection counts?
8. What is the trade in detection thresholds, and how do you avoid it being a pure trade?
9. Why should failover be rehearsed under load and during business hours?
10. What downstream components need their own recovery after a database failover?
11. How would you verify your RPO is actually what you think it is?

## 48.15 Production Best Practices

- **Measure the full RTO once, under load,** and publish that number rather than the promotion time.
- **Health check with a write and a hard client-side timeout.**
- **Use multiple independent signals** to distinguish slow from dead.
- **Run a synchronous standby with `ANY 1 (a, b, c)`,** and verify its presence continuously and automatically.
- **Set `maximum_lag_on_failover`** to encode your RPO tolerance explicitly.
- **Set socket and connect timeouts in every service.** This is the highest-value change available.
- **Put a connection pooler between the fleet and the database.**
- **Jitter all reconnection backoff.**
- **Enable cache warming on standbys,** and serve read traffic from them so their caches are warm.
- **Ramp admission after promotion** rather than accepting full load immediately.
- **Idempotency keys on every write path,** without exception.
- **Rehearse monthly, under load, during business hours, and record every phase.**
- **Record replication lag before promoting,** so you know your actual RPO for that event.

## 48.16 Summary

Failover looks like a database operation and is a system-wide event. Chapter 44 covered the mechanism: detect, agree, fence, promote. This chapter is about the observation that the mechanism is usually the smallest part of the elapsed time.

**RPO is determined entirely by replication configuration.** Asynchronous replication means the loss is whatever had not shipped, which is unbounded and worst under load. A synchronous standby makes it zero, at the cost of write latency and of blocking if that standby is unreachable, which is why the practical answer is to require acknowledgement from any one of several. And the configuration must be verified continuously, because Section 48.1's platform lost 340 acknowledged writes to a change made three weeks earlier that nothing tested.

**RTO is a sum, and the database is one term.** Detection is the largest and least measured, because a hung leader accepts connections and answers trivial queries while doing nothing useful, so a health check has to actually write and has to enforce its own timeout. Client reconnection is usually the next largest, because an established TCP connection to a demoted leader does not error, it hangs, and without an explicit socket timeout the operating system's default applies. Then the reconnections arrive simultaneously against a leader with an empty cache, which is slower than it has ever been, and the retries multiply the load, which is Chapter 13's metastable failure arriving on schedule. And after all of that, circuit breakers are still open, consumer lag is still draining, and batch jobs are still dead.

Each term has a known fix, and the two with the best return are unglamorous. **Set socket timeouts everywhere**, which converts minutes into seconds for a configuration change. And **put a connection pooler in front of the database**, which absorbs reconnection entirely, because only the pooler's few dozen server connections reconnect while the fleet's connections to the pooler are never disturbed.

The one non-negotiable correctness requirement is idempotency. A client whose write times out during a failover cannot ever determine whether it committed, and no amount of engineering makes that knowable. An idempotency key makes the retry produce the same outcome either way. Without one, every failover silently duplicates some operations and loses others, and you will not know which.

Finally: **an untested failover configuration is a hypothesis.** Rehearse monthly, under real load, during business hours, and record every phase separately. Rehearsing at 3am with no traffic measures the promotion and none of the terms that dominate. The number you get will not be the number you assumed, and that gap is the whole point of measuring it.

## 48.17 Quick Revision Notes

- **RPO** is set by replication config alone. Async = unbounded loss. Semi-sync `ANY 1 of N` = zero, practically.
- **RTO = detection + promotion + reconnection + cache warm + downstream.** The stated RTO is usually only the second term.
- **Detection is hardest for a HUNG node.** `SELECT 1` passes on a stalled disk. Health checks must write, with a hard timeout.
- **Distinguish slow from dead** using multiple signals: process, host, disk, WAL streaming to replicas.
- **Client reconnection is often the largest term.** Set `socketTimeout` and `connectTimeout` everywhere.
- **A pooler absorbs reconnection entirely** and removes the thundering herd. Best argument for PgBouncer.
- **Jitter all reconnect backoff.**
- **A new leader is cold.** `pg_prewarm`, serve reads from standbys, ramp admission after promotion.
- **In-flight writes have unknowable outcomes.** Idempotency keys are mandatory.
- **Downstream recovery:** circuit breakers, consumer lag, batch jobs, caches holding rolled-back data.
- **Record lag BEFORE promoting.** That is your actual RPO for the event.
- **Rehearse monthly, under load, in business hours.** An untested config is a hypothesis.

## 48.18 Mini Quiz

1. Why does a database that fails over in 30 seconds leave a system down for 11 minutes?
2. Why does `SELECT 1` fail to detect a stalled leader?
3. Why is client reconnection often the single largest term, and what is the cheapest fix?
4. Why does a connection pooler help failover so much?
5. A write times out during failover. What can the client conclude, and what makes the retry safe?
6. Why must failover rehearsals happen under load?
7. How would you discover that your synchronous standby had been removed three weeks ago?

**Answers**

1. Because promotion is one term in a sum and usually the smallest. Detection has to elapse first, and for a hung rather than crashed leader that can take tens of seconds. Then every client holding an established connection to the old leader must discover it is useless, which without an explicit socket timeout takes as long as the operating system's default. Then all of them reconnect at once to a leader whose buffer cache is empty, so queries that took milliseconds take hundreds of milliseconds, application timeouts fire, and retries multiply the load. And after the database is healthy, circuit breakers are still open, message consumer lag is still draining, and batch jobs that died mid-run need restarting. The database recovered; the system had not.

2. Because it can be answered entirely from memory using a cached plan, touching no disk at all. A leader whose storage has stalled still has a running process, still accepts TCP connections, and still returns a constant, so every layer of a naive health check reports success while the node is incapable of doing any useful work. The check has to exercise the failing subsystem, which means performing a write that must reach disk, and it has to enforce a timeout on the client side rather than waiting indefinitely, because the characteristic symptom of a stall is a request that never returns rather than one that errors.

3. Because a TCP connection to a demoted or hung leader does not produce an error, it simply stops responding, and the socket will wait for the operating system's default timeout, which can be minutes. Every request thread holding such a connection is blocked for that entire period, so the application is unavailable long after the database has a healthy new leader. The cheapest fix by a wide margin is setting an explicit socket timeout of a few seconds in the JDBC driver configuration, along with a connect timeout and TCP keepalives. It is a configuration change in each service that converts the largest term in the recovery time from minutes to seconds.

4. Because it relocates the reconnection problem to a small number of connections that it manages itself. Two hundred application instances connect to the pooler, and the pooler maintains a few dozen connections to the database. When the leader changes, only the pooler's server-side connections need to be re-established, and it does that quickly and in a controlled way. The application instances' connections to the pooler are never disturbed, so they experience a brief pause rather than a reconnection storm. This removes both the reconnection term and the thundering herd against a cold leader, which is a larger benefit than the connection-count reduction that poolers are usually justified by.

5. Nothing definitive. The write may have committed and been replicated, in which case a retry duplicates it; it may have committed on the old leader without replicating, in which case promotion discarded it and the retry is necessary; or it may never have been applied at all. The client observed a timeout, and a timeout is indistinguishable across all three cases regardless of how long it waits or what it inspects afterward. What makes the retry safe is an idempotency key carried with the request and enforced at the point of insertion, so that a write which already succeeded is recognised and produces the same result rather than a second record. Without one, every failover produces an unknown mixture of duplicates and losses.

6. Because the terms that dominate the recovery time only exist when there is traffic. With no load, there are no established client connections to time out, no fleet to reconnect simultaneously, no thundering herd, no cold-cache degradation because nothing is querying, and no downstream circuit breakers or consumer lag to recover. A 3am rehearsal against an idle system measures detection and promotion, which are the two terms that were already the smallest, and reports a reassuring number that bears no relation to what happens during the day. Rehearsing under real load during business hours is uncomfortable, which is exactly why it produces a number you can trust.

7. Only by checking for it continuously and automatically, because nothing else will reveal it. The system behaves identically with and without a synchronous standby right up until a failover occurs, at which point the difference is silent data loss. The check is straightforward: query the replication state on the leader and assert that at least one standby is present in a synchronous state and that its lag is within the expected range, then alert if that assertion fails. This belongs alongside the other continuous verifications, and the general principle is that any configuration whose absence is invisible during normal operation must be asserted by a monitor rather than assumed.

## 48.19 Hands-on Exercise

**Part 1: measure the real RTO.** With a load generator running at realistic traffic, kill the leader. Record timestamps for: last successful write, detection, promotion complete, first successful write, latency returned to baseline, and downstream fully recovered. Compute each phase separately.

**Part 2: defeat a naive health check.** Stall the leader's disk with a fault injector while keeping the process alive. Confirm a `SELECT 1` check reports healthy. Replace it with a timed write check and measure the detection improvement.

**Part 3: measure the reconnection term.** Run 50 client instances with no socket timeout and fail over, recording time to first successful write. Set `socketTimeout` to 5 seconds and repeat. Then put PgBouncer in front and repeat again.

**Part 4: see the herd.** Fail over with 200 clients and no backoff jitter, and plot connection attempts per second at the new leader. Add jittered exponential backoff and compare.

**Part 5: measure the cold cache.** Record query latency for the first five minutes after promotion. Enable `pg_prewarm` autoprewarm and repeat. Then serve read traffic from the standby before promotion and repeat again.

**Part 6: prove the RPO.** Write continuously with sequence numbers. Fail over with async-only replication and count the gap. Add a synchronous standby and confirm the gap is zero.

**Part 7: duplicate a write.** Without idempotency keys, fail over during writes and count duplicates and losses. Add keys and confirm both counts are zero.

**Part 8: check downstream.** After a failover, measure how long until circuit breakers close, consumer lag returns to baseline, and any batch jobs are running. Add this to your RTO.

## 48.20 Further Reading

- GitHub's October 2018 incident report, for the full distance between database recovery and system recovery.
- Patroni's documentation on failover, switchover, and `maximum_lag_on_failover`.
- *Amazon Aurora: On Avoiding Distributed Consensus for I/Os, Commits, and Membership Changes*, SIGMOD 2018, for failover terms removed structurally.
- *Chaos Engineering*, Rosenthal and Jones, for the practice that makes Section 48.5.6 routine.
- Brendan Gregg's writing on detecting stalled versus slow systems, for the detection problem generally.
- Chapter 41 of this book for replication, Chapter 44 for the failover mechanism, Chapter 13 for metastable failure, Chapter 20 for idempotency, Chapter 47 for read replicas and warm caches, and Chapter 61 for retry and backoff.

---

**Next chapter: Chapter 49, Bloom Filters.** A change of scale, from cluster-wide events to a single data structure: how to answer "is this definitely not here" in a few bits per item, why being wrong in only one direction is what makes it useful, and the places it is quietly doing work in systems you already use.
