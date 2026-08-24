# Chapter 51: Distributed Locks

## 51.1 Problem Statement

The tracking platform runs a nightly job that generates carrier settlement files. It must run exactly once: two runs produce two files, and the carrier is paid twice.

It ran on one instance, so a `synchronized` block was enough. Then the service was scaled to twelve instances and the job started running twelve times.

**A lock is added in Redis: `SET job:settlement locked NX`.** The job now runs once. Six weeks later it runs twice again, on a night when one instance had a nine-second garbage collection pause. The instance holding the lock stopped, the lock's TTL expired, a second instance acquired it and started, and then the first instance resumed and continued as though it still held the lock. **Two writers, no error, duplicate settlement files.**

**The TTL is raised to five minutes to be safe.** An instance is then killed mid-job by a deploy, and the lock is held by a dead process for five minutes while nothing runs. The job misses its window.

**A `finally` block releases the lock,** which introduces a worse bug: instance A's lock expires, instance B acquires it, and instance A's `finally` deletes B's lock. Now B is running unprotected and a third instance can acquire.

**Redis fails over,** and because replication is asynchronous (Chapter 35), the lock was on the old primary and not on the replica. The promoted replica has no lock, a second instance acquires it immediately, and two jobs run.

Every one of these is the same underlying fact: **a distributed lock cannot prevent a process from acting, it can only inform it.** A lock that a process merely believes it holds is not mutual exclusion.

## 51.2 Why This Problem Exists

**Single-machine locks work because the OS controls the threads.** A thread that does not hold the mutex cannot enter the critical section, because the scheduler enforces it. In a distributed system nothing controls the process, so a lock is advisory by construction.

**A process can pause arbitrarily and cannot tell.** Garbage collection, CPU starvation, hypervisor suspension, disk stalls. When it resumes, it has no way to know time has passed, so it continues believing it holds a lock that expired.

**Locks need timeouts or they leak,** because a holder can die without releasing. Adding a timeout is what creates the pause problem, so it is not avoidable, only manageable.

**Network calls have no bounded latency,** so a request sent while holding a valid lock can arrive after it has expired.

**And the lock service is itself a distributed system** with its own failover, replication lag, and partition behaviour, each of which can produce two holders.

## 51.3 Real World Analogy

A key to a shared workshop, on a hook, with a fifteen-minute rule.

**Take the key, use the workshop, put the key back.** Simple, and it works while everyone behaves.

**Someone might not come back,** so there is a rule: if the key has been gone fifteen minutes, assume they have finished and use the spare. Necessary, or one forgetful person locks the workshop forever.

**Now the failure.** Someone takes the key, starts work, and is called away for twenty minutes without realising. The rule kicks in, a second person takes the spare and starts. The first returns, still holding the key, still believing they have exclusive use, and both are now working on the same machine.

**Nobody did anything wrong.** The first person had no way to know twenty minutes had passed rather than five.

**And "put the key back" is dangerous too.** If the first person returns and hangs up the key, they have just released the second person's claim, and a third can now take it.

**The fix is not a better key.** It is a sign-in book at the machine itself: each user writes an increasing number, and the machine refuses anyone whose number is lower than the last one recorded. Now the person who was away is rejected when they try to use it, because someone with a higher number has been there. **The machine enforces exclusion, not the key.**

That sign-in number is a fencing token, and it is the only mechanism in this chapter that actually works.

## 51.4 Simple Explanation

**A distributed lock is a shared claim that at most one process should act, and the critical word is "should".**

```
SINGLE MACHINE                    DISTRIBUTED
synchronized (obj) { ... }        SET lock NX PX 30000
   |                                 |
The OS scheduler PREVENTS         The lock service RECORDS a claim.
other threads from entering.      Nothing prevents a process from
Enforcement is real.              acting anyway. Enforcement is
                                  by convention.
```

**The three things a distributed lock must handle, and the tension between them:**

| Requirement | Mechanism | Creates |
|---|---|---|
| **Mutual exclusion** | Only one holder at a time | The core purpose |
| **Deadlock freedom** | The lock expires (a lease) | The pause problem |
| **Fault tolerance** | The lock service is replicated | Failover can lose the lock |

**Every distributed lock is a lease, not a lock**, because a lock without expiry is a lock that a crashed process holds forever. And a lease introduces the possibility that the holder is wrong about holding it.

**The one question that decides your design:**

```
"If two processes both believe they hold this lock, what happens?"

Wasted work, duplicate effort, both produce the same result
  -> a lease is fine. This is an EFFICIENCY lock.

Corruption, double payment, lost data, two settlement files
  -> a lease is NOT enough. You need a FENCING TOKEN, and the
     protected resource must check it. This is a CORRECTNESS lock.
```

**Most people build a correctness lock using efficiency-lock machinery,** which is Section 51.1 in one sentence.

**And the best distributed lock is usually no lock at all:**

| Instead of a lock | Use |
|---|---|
| Ensuring a job runs once | A conditional insert on a unique key |
| Preventing double processing | Idempotency (Chapter 20) |
| Serialising updates to a row | A database transaction with `SELECT FOR UPDATE` |
| Single writer per entity | Partition by entity; one owner per partition |
| Leader for a task | Leader election (Chapter 44) |

## 51.5 Technical Deep Dive

### 51.5.1 The naive implementation and its four bugs

```
SET lock:settlement <value> NX PX 30000
... do the work ...
DEL lock:settlement
```

**Bug 1: no unique value, so anyone can release anyone's lock.**

```
A acquires. A's lease expires. B acquires.
A finishes and calls DEL. It deletes B's lock.
C acquires. B and C both running.
```

Fix: a unique value per holder, and release only if it matches. That must be atomic, which means a script:

```lua
-- Release only if we still hold it. Check-then-delete is a race
-- unless it happens atomically inside the server.
if redis.call("GET", KEYS[1]) == ARGV[1] then
    return redis.call("DEL", KEYS[1])
else
    return 0
end
```

**Bug 2: the TTL is a guess.** Too short and a slow job loses the lock mid-run. Too long and a crash blocks everything for that duration. There is no correct value, because you cannot bound how long the work takes.

Partial fix: a watchdog that extends the lease while the work is genuinely progressing.

```java
// Extend the lease periodically. This narrows the window; it does not
// close it, because the extender thread can be paused too.
scheduler.scheduleAtFixedRate(() -> {
    extendIfStillOurs(lockKey, token, Duration.ofSeconds(30));
}, 10, 10, TimeUnit.SECONDS);
```

**Bug 3: the process pause.** The one that cannot be fixed by the lock service.

```
A acquires, TTL 30 s
A begins work
A: 45-second GC pause                    <- A cannot detect this
   lease expires at t=30
   B acquires at t=31, begins work
A resumes at t=45, continues writing     <- A still believes it holds it

TWO WRITERS. No error anywhere.
```

**Bug 4: lock service failover.** Redis replication is asynchronous.

```
A acquires on the primary.
Primary dies before replicating.
Replica is promoted with no lock.
B acquires immediately.

TWO HOLDERS, and the lock service reports success to both.
```

### 51.5.2 Fencing tokens: the only real fix

The mechanism from Section 51.3. **The lock issues a monotonically increasing number, and the protected resource rejects anything with a stale number.**

```
A acquires, gets token 33
A pauses
Lease expires. B acquires, gets token 34
B writes to storage with token 34   -> accepted, storage records 34
A resumes, writes with token 33     -> REJECTED: 33 < 34

The pause still happened. The damage did not.
```

```java
// The lock returns a token. The token is not decoration; every
// protected operation must carry it and the resource must check it.
public record Lease(String key, String owner, long fencingToken, Instant expiresAt) {}

public void writeSettlementFile(Lease lease, byte[] content) {
    // The RESOURCE enforces exclusion, not the lock service.
    // This is the entire idea.
    storage.writeIfTokenIsHighest(
        "settlement-" + date, content, lease.fencingToken());
}
```

```sql
-- The resource-side check, in a database. One statement, atomic,
-- and it does not care whether the lock service was correct.
UPDATE settlement_runs
SET    content = ?, last_token = ?
WHERE  run_date  = ?
  AND  last_token < ?;         -- a stale token affects zero rows

-- Zero rows updated means you were fenced. Treat it as a hard failure.
```

**The catch, and it is the reason fencing is rarer than it should be: the resource must support it.** A database can. Object storage sometimes can, via conditional writes or preconditions. A third-party API generally cannot, and a filesystem cannot.

**When the resource cannot check a token, you cannot have a correctness lock.** The honest options are to make the operation idempotent so a duplicate is harmless, to make it detectable and reconcilable afterward, or to accept the risk explicitly.

### 51.5.3 Redlock, and the argument about it

Redlock is the algorithm Redis's author proposed for locking across independent Redis instances.

```
Given 5 independent Redis masters (NOT replicas of each other):

1. Record the start time.
2. Try to acquire the lock on all 5, with a short per-instance timeout.
3. If acquired on a MAJORITY (3), and elapsed time < TTL,
   the lock is held, with validity = TTL - elapsed.
4. Otherwise release on all instances.
```

It removes Bug 4: a single instance failing no longer loses the lock, because a majority still holds it.

**Martin Kleppmann's critique, which is the important part to understand:**

**It relies on bounded clock drift.** Lease expiry is computed from local clocks. An NTP jump on one instance can expire a lease early, allowing a second holder.

**It does not fix the pause problem at all.** A GC pause between acquisition and use makes the lease invalid regardless of how many instances agreed.

**Therefore it is not safe for correctness** without fencing tokens, and Redlock does not naturally provide monotonic tokens across independent instances.

**Antirez's response** is that the clock assumptions are reasonable in practice and that the pause problem affects every lock system equally.

**Both are right about different things**, and the practical conclusion is what matters:

```
Efficiency lock (duplicate work is merely wasteful):
  a single Redis lease is fine. Redlock is over-engineering.

Correctness lock (duplicate work corrupts):
  you need fencing tokens, and then the lock service matters
  much less, because the RESOURCE is enforcing exclusion.
  Use ZooKeeper or etcd, which give monotonic tokens naturally.
```

**The insight worth carrying: if you have fencing tokens, the lock service just needs to be a token source. If you do not have fencing tokens, no lock service is safe.**

### 51.5.4 ZooKeeper and etcd: locks built on consensus

Both provide primitives that make correct locking straightforward, because both are built on a consensus protocol (Chapter 44).

**ZooKeeper** uses ephemeral sequential nodes:

```
Client creates /locks/settlement/lock-0000000033   (ephemeral, sequential)

- SEQUENTIAL: the number is monotonic and cluster-wide.
              THIS IS YOUR FENCING TOKEN, for free.
- EPHEMERAL:  the node disappears when the SESSION ends, not on
              a fixed timer.

The lowest-numbered node holds the lock.
Others watch the node immediately below theirs, avoiding a
herd when the lock is released.
```

**The session model is genuinely better than a TTL.** ZooKeeper tracks the client's session via heartbeats, and a client whose session expires is told so and can stop work, rather than discovering nothing at all. It narrows the pause window because the client learns it has lost the lock, though it does not eliminate it, because the notification can also be delayed.

**etcd** uses leases plus a revision number:

```java
// etcd: the lease keeps the lock alive; the revision is the token.
Lease lease = client.getLeaseClient().grant(30).get();
client.getLeaseClient().keepAlive(lease.getID(), observer);

LockResponse lock = client.getLockClient()
    .lock(ByteSequence.from("settlement", UTF_8), lease.getID()).get();

// The key's mod revision is monotonic across the cluster: a fencing token.
long fencingToken = lock.getHeader().getRevision();
```

| | Redis lease | Redlock | ZooKeeper | etcd |
|---|---|---|---|---|
| Fencing token | No, must be added | Awkward | **Yes, sequential** | **Yes, revision** |
| Survives lock-service failover | No (async replication) | Yes, majority | **Yes, consensus** | **Yes, consensus** |
| Failure detection | TTL only | TTL only | **Session heartbeat** | Lease keepalive |
| Latency | Sub-millisecond | Several round trips | Milliseconds | Milliseconds |
| Operational cost | Low, usually already present | High, 5 instances | Higher | Moderate |
| Correct for correctness locks | **No** | **Contested** | **Yes, with fencing** | **Yes, with fencing** |

**Use Redis for efficiency locks. Use etcd or ZooKeeper, with fencing, for correctness locks.**

### 51.5.5 Database locks: the option people forget

If your protected resource is a database, the database already provides everything.

```sql
-- Pessimistic row lock. The database enforces it, in the same
-- transaction as the work. No lease, no clock, no pause problem,
-- because the lock is released by the transaction ending.
BEGIN;
SELECT * FROM settlement_runs WHERE run_date = '2026-08-12' FOR UPDATE;
-- ... do the work ...
COMMIT;
```

**This is genuinely a real lock, not an advisory one**, because the database refuses conflicting access rather than trusting the client. A paused client holds the lock until its connection dies, and then the transaction rolls back.

**PostgreSQL advisory locks** extend this to arbitrary identifiers:

```sql
-- Session-scoped, tied to the connection. Released automatically
-- when the connection drops, so a dead process cannot hold it.
SELECT pg_try_advisory_lock(hashtext('settlement-2026-08-12'));
-- ... work ...
SELECT pg_advisory_unlock(hashtext('settlement-2026-08-12'));
```

**And the simplest correct answer for "run exactly once" needs no lock at all:**

```sql
-- A unique constraint IS mutual exclusion, enforced by the database,
-- with no lease, no clock, and no possibility of two winners.
INSERT INTO job_runs (job_name, run_date, started_at, instance)
VALUES ('settlement', '2026-08-12', now(), ?)
ON CONFLICT (job_name, run_date) DO NOTHING;

-- Inserted a row -> you run. Zero rows -> someone else is running.
```

**Section 51.1's entire problem is solved by this, with no distributed lock at all.** The database enforces uniqueness, the enforcement is real rather than advisory, and there is no TTL to guess.

The limitation is that the work must be resumable if the winner dies, which is handled by recording completion and having a separate recovery path for runs that started and never finished.

### 51.5.6 Building it properly, when you must

```java
public class FencedLock {

    private final EtcdClient etcd;
    private final Duration leaseTtl = Duration.ofSeconds(30);

    public Optional<Lease> tryAcquire(String key) {
        long leaseId = etcd.grantLease(leaseTtl);
        etcd.keepAlive(leaseId);                    // watchdog

        LockResult r = etcd.tryLock(key, leaseId);
        if (!r.acquired()) { etcd.revokeLease(leaseId); return Optional.empty(); }

        // The revision is monotonic cluster-wide. This is the token
        // that makes the lock safe, and it must reach the resource.
        return Optional.of(new Lease(key, leaseId, r.revision()));
    }
}
```

```java
public void runSettlement(LocalDate date) {
    Optional<Lease> maybe = lock.tryAcquire("settlement:" + date);
    if (maybe.isEmpty()) { log.info("another instance holds it"); return; }

    Lease lease = maybe.get();
    try {
        List<Payment> payments = computePayments(date);

        // EVERY protected write carries the token, and the resource
        // rejects a stale one. This is what survives a GC pause.
        int updated = jdbc.update("""
            UPDATE settlement_runs
            SET content = ?, last_token = ?, completed_at = now()
            WHERE run_date = ? AND last_token < ?
            """, serialise(payments), lease.token(), date, lease.token());

        if (updated == 0) {
            // We were fenced. Someone with a higher token has been here.
            // This is not an error to retry; it means we lost the lock.
            throw new FencedException("stale token " + lease.token());
        }
    } finally {
        lock.release(lease);      // best effort; the lease expiry is the guarantee
    }
}
```

**Three principles in that code.** The token reaches the resource and is checked there. Release is best effort, with lease expiry as the real guarantee. And being fenced is a distinct outcome from failing, because it means another process is legitimately doing the work.

## 51.6 Architecture Diagram

```mermaid
graph TB
    A[Instance A] -->|1. acquire| L[Lock service<br/>etcd / ZooKeeper<br/>consensus-backed]
    B[Instance B] -->|1. acquire| L

    L -->|"granted, token 33"| A
    L -->|"denied"| B

    A -->|2. work| W1[compute payments]
    A -.->|"GC PAUSE 45 s<br/>lease expires"| P[A is stopped<br/>and cannot know it]

    L -->|"lease expired -> granted, token 34"| B
    B -->|3. write with token 34| R[(Resource<br/>checks: token > last_token)]
    R -->|accepted, last_token = 34| OK[written]

    P -.->|"A resumes, writes with token 33"| R
    R -->|"33 < 34 -> REJECTED"| F[FENCED<br/>no corruption]

    style F fill:#dfd
    style P fill:#fdd
```

```
  A acquires -> token 33          B blocked
      |
  A starts work
      |
  A: 45-SECOND GC PAUSE  <- A cannot detect this, ever
      |                     lease expires at 30 s
      |                     B acquires -> token 34
      |                     B writes with 34 -> resource records 34
      |
  A resumes, still believing it holds the lock
  A writes with token 33
      |
  RESOURCE: 33 < 34  ->  REJECTED

  The lock did NOT prevent A from acting. Nothing can.
  The RESOURCE prevented A's action from taking effect.

  Without a fencing token, A's write succeeds and you have
  two settlement files and a carrier paid twice.
```

## 51.7 Request Flow

```mermaid
sequenceDiagram
    participant A as Instance A
    participant B as Instance B
    participant E as etcd
    participant DB as Database

    A->>E: grant lease (30 s), lock "settlement"
    E-->>A: acquired, revision 33
    A->>A: keepalive every 10 s
    B->>E: lock "settlement"
    Note over B,E: blocks: A holds it

    A->>A: compute payments
    Note over A: 45-SECOND GC PAUSE<br/>keepalive thread is ALSO paused
    E->>E: lease not renewed -> expires
    E-->>B: acquired, revision 34

    B->>DB: UPDATE ... WHERE last_token < 34
    DB-->>B: 1 row (last_token now 34)

    Note over A: resumes, unaware
    A->>DB: UPDATE ... WHERE last_token < 33
    DB-->>A: 0 rows
    Note over A,DB: FENCED. A detects it and aborts.<br/>No duplicate file. No double payment.
```

1. **The lock grants exclusivity and a monotonic token,** and the token is the part that matters.
2. **The keepalive thread pauses with everything else,** which is why watchdogs narrow but never close the window.
3. **The lock service correctly grants to B,** having no way to know A is merely paused.
4. **The resource rejects the stale token,** which is where exclusion is actually enforced.
5. **Being fenced is a detectable outcome,** so A aborts rather than silently doing damage.

## 51.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Lock record | The claim itself | Not unique per holder, so anyone can release it | Unique owner value, checked on release |
| Lease TTL | Prevents deadlock on crash | Too short (mid-work loss) or too long (blocked) | Watchdog renewal, plus fencing |
| Watchdog | Extends the lease during work | Pauses with the process | Fencing tokens; do not rely on it |
| Fencing token | Makes exclusion real | Absent, or not checked by the resource | Monotonic token, verified at the resource |
| Resource-side check | Where exclusion is enforced | Resource cannot check tokens | Idempotency, or accept the risk explicitly |
| Release | Frees the lock early | Non-atomic check-then-delete deletes another's lock | Lua script comparing the owner |
| Lock service replication | Survives node failure | Async replication loses the lock on failover | Consensus-backed store (etcd, ZooKeeper) |
| Session or keepalive | Detects a dead holder | TTL only, so no notification of loss | Session-based detection where available |
| Clock assumptions | Lease expiry maths | NTP jumps expire leases early | Fencing; do not depend on clocks for safety |
| Fenced outcome | Signals lost ownership | Treated as a retryable error | Distinct exception, abort rather than retry |

## 51.9 Production Example

**Kubernetes leader election** uses a lease object in the API server, backed by etcd, with a resource version that acts as a fencing token. Controllers renew their lease and, importantly, are expected to stop acting when renewal fails. It is a good example of the pattern: the lock is a lease, the underlying store is consensus-backed, and the design assumes the holder can be wrong.

**HDFS NameNode failover** was one of the first well-documented uses of fencing, and their term for it is unambiguous: before a standby becomes active, the previous active is fenced, historically by revoking its storage access or powering it off. **They concluded that a lock alone was insufficient and that physically preventing the old holder was required**, which is the same conclusion as Chapter 44's fencing.

**Martin Kleppmann's *How to do distributed locking*** and Salvatore Sanfilippo's response are the canonical exchange on Redlock, and reading both is more valuable than reading either. The lasting contribution is the fencing token argument, which reframes the question from "which lock service is safe" to "does the resource verify a token".

**Chubby**, Google's lock service, is the ancestor of ZooKeeper and its paper is candid that most users wanted it for leader election and coarse-grained locking rather than fine-grained mutual exclusion, and that sequencers, which are fencing tokens, were necessary for correctness.

**And the most common production pattern is none of the above:** a unique constraint or a conditional update in a database, doing the job without a lock service at all.

## 51.10 Advantages

- **Coordination across processes** where no shared memory exists.
- **Prevents duplicate work,** which is often the real requirement and is well served by a simple lease.
- **Leader election** for singleton tasks, without building consensus yourself.
- **Rate and concurrency limiting** across a fleet.
- **Consensus-backed services provide fencing tokens for free,** as sequence numbers or revisions.
- **Well-supported primitives exist,** so the machinery need not be written.
- **Failure is bounded by the lease,** so a crashed holder does not block forever.

## 51.11 Limitations

- **It is advisory. It cannot prevent a process from acting**, only inform it.
- **Process pauses cannot be detected by the paused process,** and no lock service can fix this.
- **Every lease TTL is a guess,** with real costs at both extremes.
- **Without fencing tokens, no distributed lock is safe for correctness.**
- **Many resources cannot verify a token,** which puts correctness out of reach.
- **The lock service is a dependency and a bottleneck,** and its failover can produce two holders.
- **Clock assumptions leak into safety** in TTL-based designs.
- **Latency is added to every protected operation.**

## 51.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Distributed lock at all | Coordination across processes | Latency, a dependency, advisory-only safety | Duplicate work, or a different design |
| Short TTL | A crashed holder blocks briefly | Slow work loses the lock mid-run | Long blocking after a crash |
| Long TTL | Work is unlikely to lose the lock | A dead holder blocks for the full TTL | Frequent mid-work lease loss |
| Watchdog renewal | The TTL need not cover the whole job | Pauses with the process; more complexity | A TTL that must exceed the worst-case runtime |
| Fencing tokens | **Real safety under pauses and failover** | The resource must support checking them | No correctness guarantee at all |
| Redis over etcd | Sub-millisecond, already deployed | Loses the lock on failover; no natural token | Higher latency and another system |
| Redlock | Survives one instance's failure | Five instances; clock assumptions; still needs fencing | Single-instance failure loses the lock |
| Database unique constraint | Real enforcement, no lease, no clock | Only where a database is the coordination point | A lock service and its failure modes |

The trade at the centre: **you can have a cheap lock or a safe one.** A lease is cheap and cannot guarantee exclusion. Safety requires the resource to participate, and if it cannot, the honest response is to redesign around idempotency rather than to add a more sophisticated lock.

## 51.13 Common Mistakes

- **Using a lock for correctness without fencing tokens,** which is Section 51.1 entirely.
- **Non-atomic release,** deleting another holder's lock.
- **No unique owner value,** so any process can release any lock.
- **Assuming a GC pause cannot happen.** It can, and it will, at the worst time.
- **Relying on Redis leases across a failover,** where async replication loses the lock.
- **Treating a fenced result as a retryable error,** and retrying into the conflict.
- **Choosing a TTL longer than the work,** producing long blocks after a crash.
- **A watchdog as the safety mechanism,** when it pauses with the process.
- **Building a lock where a unique constraint would do.**
- **Locking at too coarse a granularity,** serialising work that need not be.
- **No timeout on lock acquisition,** so a stuck lock blocks every instance forever.
- **Assuming the lock service is always available,** with no defined behaviour when it is not.

## 51.14 Interview Questions

1. Why is a distributed lock fundamentally different from a `synchronized` block?
2. Walk through the process-pause failure. Why can no lock service prevent it?
3. What is a fencing token and why is it the only real fix?
4. What must be true of the protected resource for fencing to work? What if it is not?
5. Why is deleting a lock key on release dangerous?
6. What is Redlock and what is the argument about it?
7. How does ZooKeeper's ephemeral sequential node help, and what does it not solve?
8. When would you use a database unique constraint instead of a lock?
9. How do you choose a lease TTL?
10. Distinguish an efficiency lock from a correctness lock. Why does it matter?
11. Your lock service is unavailable. What should your application do?

## 51.15 Production Best Practices

- **First ask whether you need a lock at all.** A unique constraint, a conditional update, or idempotency usually removes the need.
- **Classify the lock as efficiency or correctness** before choosing anything.
- **For correctness, use fencing tokens,** and verify them at the resource.
- **Use etcd or ZooKeeper for correctness locks,** since both give monotonic tokens naturally.
- **Redis leases are fine for efficiency locks,** and only those.
- **Always use a unique owner value and an atomic compare-and-delete release.**
- **Run a watchdog to extend leases,** while treating fencing as the actual safety mechanism.
- **Set an acquisition timeout,** so a stuck lock does not block the fleet.
- **Make a fenced result a distinct outcome,** logged and alerted, never silently retried.
- **Keep critical sections short,** and do slow or external work outside them where possible.
- **Define behaviour when the lock service is down:** fail closed for correctness, fail open for efficiency.
- **Test with induced pauses.** `SIGSTOP` the holder mid-work and verify the resource fences it.

## 51.16 Summary

A distributed lock is not a lock. A `synchronized` block works because the operating system prevents other threads from entering the critical section; enforcement is real. Across machines nothing has that power, so a distributed lock records a claim and trusts every participant to respect it. **It cannot prevent a process from acting, it can only inform it**, and once you internalise that sentence the rest of the chapter follows.

The complication is that locks must expire, or a crashed holder blocks forever. So every distributed lock is a lease, and a lease introduces the failure that Section 51.1 hit twice: a process can be paused, by garbage collection or CPU starvation or a hypervisor, for longer than its lease, and **the paused process has no way to detect that time has passed.** It resumes still believing it holds the lock, while another process legitimately holds it. Two writers, no error anywhere, and a carrier paid twice.

No lock service fixes this. Not Redis, not Redlock, not ZooKeeper. The fix has to come from somewhere else, and the only thing that works is a **fencing token**: the lock issues a monotonically increasing number, every protected operation carries it, and the resource rejects anything with a number lower than one it has already seen. The pause still happens; the damage does not, because exclusion is enforced at the resource rather than trusted at the client.

That reframes the whole question. It is not "which lock service is safe", it is "does my resource verify a token". If it does, a database, object storage with conditional writes, then you can build a correct lock and the lock service mostly just needs to be a reliable source of monotonic tokens, which etcd and ZooKeeper provide naturally. If it does not, a third-party API, a filesystem, then **you cannot have a correctness lock at all**, and the honest responses are to make the operation idempotent, to make duplicates detectable and reconcilable, or to state the accepted risk rather than to pretend a better lock solves it.

Which leads to the most useful advice in this chapter: **most distributed locks should not exist.** Section 51.1's requirement was "this job must run once per day", and the correct implementation is a unique constraint on `(job_name, run_date)` with a conditional insert. The database enforces it for real rather than advisorily, there is no TTL to guess, no clock to trust, and no pause window at all. Before reaching for a lock service, check whether a unique constraint, a conditional update, a transaction, or a partitioning scheme that gives each entity a single owner would do the job. Usually one of them will.

## 51.17 Quick Revision Notes

- **Distributed locks are ADVISORY.** They inform, they do not prevent. A `synchronized` block prevents.
- **Every distributed lock is a LEASE,** because a crashed holder must not block forever.
- **The pause problem:** a paused process cannot know its lease expired. **No lock service fixes this.**
- **Fencing tokens are the only real fix:** monotonic number, carried on every write, **checked by the resource**.
- **If the resource cannot check a token, you cannot have a correctness lock.** Use idempotency instead.
- **Efficiency lock** (duplicate work is wasteful) -> a Redis lease is fine.
- **Correctness lock** (duplicates corrupt) -> fencing required.
- **Release must be atomic** with an owner check, or you delete someone else's lock.
- **Redis loses locks on failover** because replication is async.
- **Redlock** survives instance failure, relies on clocks, and still needs fencing.
- **ZooKeeper ephemeral sequential nodes** and **etcd revisions** give fencing tokens for free.
- **A unique constraint is real mutual exclusion** with no lease and no clock. Prefer it.
- **Being fenced is a distinct outcome.** Abort, do not retry.

## 51.18 Mini Quiz

1. Why can no lock service prevent two processes from acting concurrently?
2. What is a fencing token and where must it be checked?
3. Why is `DEL lock` a dangerous way to release a lock?
4. Why does a Redis lock become unsafe during a Redis failover?
5. Why does a watchdog that extends the lease not solve the pause problem?
6. When should you use a database unique constraint instead of a distributed lock?
7. What should your application do when the lock service is unavailable?

**Answers**

1. Because a lock service can only record who holds a claim; it has no ability to stop a process from executing code or issuing writes. On a single machine the operating system scheduler physically prevents a thread without the mutex from entering the critical section, but across machines there is no equivalent authority. Combined with the fact that leases must expire, so that a crashed holder does not block forever, this means a process can be paused past its expiry, another can legitimately acquire, and the first can resume and continue acting while still believing it holds the lock. Neither process has done anything wrong and the lock service behaved correctly, which is why the fix cannot live in the lock service.

2. A monotonically increasing number issued with the lock, such that each successive acquisition receives a strictly higher value. Every operation on the protected resource carries the token, and the resource records the highest token it has seen and rejects any operation presenting a lower one. The critical point is that it must be checked **at the resource**, not at the client, because the client is exactly the component whose belief about holding the lock cannot be trusted. A paused process that resumes and writes with an old token has its write rejected by the resource, so exclusion is enforced by the thing being protected rather than by the coordination service, which is the only arrangement that survives arbitrary pauses and lock service failures.

3. Because between deciding to release and performing the deletion, your lease may already have expired and another process may hold the lock, so the deletion removes their claim rather than yours. A third process can then acquire while the second is still working, producing exactly the concurrent execution the lock existed to prevent. The fix is to store a unique value identifying the holder and to release only if that value still matches, and to do the comparison and deletion atomically inside the lock service, typically with a small script, since a separate read followed by a delete has the same race in a slightly narrower window.

4. Because Redis replication is asynchronous, so the primary acknowledges the lock acquisition to the client before the write has reached any replica. If the primary fails in that window and a replica is promoted, the new primary has no record of the lock, and a second process asking for it is granted it immediately. Both processes now hold what they believe is an exclusive lock and the lock service reported success to both. This is not a configuration error to be tuned away; it is inherent to asynchronous replication, and it is why a single Redis lease is acceptable for efficiency locks but not for anything where two holders cause corruption.

5. Because the watchdog runs inside the same process and is subject to the same pauses. A garbage collection pause, CPU starvation, or hypervisor suspension stops every thread, including the one responsible for renewing the lease, so precisely when renewal is most needed it cannot happen. The watchdog is still worthwhile, because it lets you set a lease shorter than the worst-case job duration and it handles the common case where work simply takes longer than expected. But it narrows the window rather than closing it, and treating it as the safety mechanism means the system is correct only when the process is healthy, which is not a useful guarantee.

6. Whenever the coordination point is a database and the requirement can be expressed as "only one of these may exist". Inserting a row keyed on the job name and run date with a conflict-do-nothing clause gives exactly one winner, enforced by the database rather than trusted at the client, with no lease to expire, no clock to depend on, and no window in which two processes both believe they succeeded. It handles the crashed-holder case through the transaction and connection lifecycle rather than a timer. The remaining design work is to record completion separately from start, so that a run which began and never finished can be detected and recovered by a distinct path rather than being retried blindly.

7. It depends on which kind of lock it is, and that decision should be made deliberately rather than defaulting to whatever the client library does on error. For a correctness lock, fail closed: do not perform the protected work, raise an alert, and let the operation be retried once coordination is available, because proceeding without the lock risks the corruption the lock exists to prevent. For an efficiency lock, fail open is often reasonable: proceed and accept that the work may be duplicated, since duplication is merely wasteful and unavailability of the whole feature is worse. Either way the behaviour should be explicit in code and tested, because an undefined answer becomes whatever the timeout handling happens to do.

## 51.19 Hands-on Exercise

**Part 1: build the naive lock.** Implement `SET NX PX` with `DEL` release. Run it from ten instances and confirm it appears to work.

**Part 2: delete someone else's lock.** Make one holder sleep past its TTL, then release. Confirm it deletes the new holder's lock and that a third instance can then acquire. Fix it with a unique value and a Lua compare-and-delete.

**Part 3: cause the pause.** Send `SIGSTOP` to the lock holder mid-work for longer than the TTL, then `SIGCONT`. Confirm two processes write concurrently with no error.

**Part 4: fence it.** Add a monotonic token from etcd and a resource-side check with `WHERE last_token < ?`. Repeat Part 3 and confirm the resumed process is rejected.

**Part 5: lose a lock to failover.** Acquire on a Redis primary, kill it before replication, promote the replica, and acquire from a second instance. Confirm both hold it.

**Part 6: compare the services.** Implement the same lock on Redis, etcd, and ZooKeeper. Measure acquisition latency, behaviour under lock-service failover, and how each surfaces loss of ownership.

**Part 7: remove the lock entirely.** Reimplement Section 51.1's requirement as a unique constraint with conditional insert. Run twelve instances concurrently and confirm exactly one proceeds. Compare the code size with Part 4.

**Part 8: define unavailability behaviour.** Take the lock service down and observe what your application does. Then implement explicit fail-closed and fail-open paths and test both.

## 51.20 Further Reading

- *How to do distributed locking*, Martin Kleppmann, 2016, and Salvatore Sanfilippo's response. Read both; the fencing token argument is the lasting contribution.
- *The Chubby lock service for loosely-coupled distributed systems*, Burrows, OSDI 2006, especially on sequencers.
- ZooKeeper's recipes documentation, for the ephemeral sequential node pattern.
- etcd's concurrency API documentation, for leases and revisions as tokens.
- Redis's documentation on distributed locks, including its own caveats.
- Kubernetes' leader election implementation, as a production example of lease plus resource version.
- Chapter 20 of this book for idempotency, which frequently removes the need for a lock, Chapter 37 for database locking, Chapter 44 for leader election and fencing, and Chapter 52 for the transactions this chapter's locks are often trying to substitute for.

---

**Next chapter: Chapter 52, Distributed Transactions.** What happens when one logical operation must span two systems that cannot share a transaction: why two-phase commit blocks, what "exactly once" actually means, and the patterns that are used instead because the correct answer is usually to avoid the problem.
