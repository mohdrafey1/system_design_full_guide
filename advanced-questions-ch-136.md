# Chapter 136: One Hundred Advanced Questions

These hundred questions are for after you have worked through the book, not instead of it. Chapters 134 and 135 test whether you know what a concept is and when to use it. This chapter tests whether you can reason about it when it is failing: a replica that is behind at the wrong moment, a lock held by a process that no longer knows it lost it, a retry that multiplies itself through four layers, a cache that serves stale data forever because two correct operations interleaved badly. **The textbook answer to every question here is incomplete, and the question is designed to find where.** Use the chapter in three passes. First, read only the question and write your answer down before reading ours; an answer you only recognise is not an answer you can produce. Second, compare, and for every gap, read the chapter cited at the end of the answer. Third, a week later, attempt the questions you got wrong without looking. Questions are grouped by theme, but many cross themes deliberately, because production failures do. Where the running tracking platform (shipments, tracking codes, bookings, warehouses, the public tracking API, Spring Boot services on PostgreSQL, Redis, and Kafka) fits, the questions use it; the case-study questions use their own systems.

| Section | Theme | Questions |
|---|---|---|
| 136.1 | Consistency, ordering, and time | 1 to 12 |
| 136.2 | Replication, consensus, and failover | 13 to 24 |
| 136.3 | Partitioning, sharding, and hot keys | 25 to 33 |
| 136.4 | Transactions, sagas, and idempotency | 34 to 45 |
| 136.5 | Caching at scale | 46 to 54 |
| 136.6 | Messaging and event-driven systems | 55 to 66 |
| 136.7 | Resilience, overload, and cascading failure | 67 to 77 |
| 136.8 | Networking, discovery, protocols, and security | 78 to 86 |
| 136.9 | Observability and capacity | 87 to 92 |
| 136.10 | Case-study edge cases | 93 to 100 |
| 136.11 | The recurring shapes of advanced answers | |

**How to judge your own answer.** A strong answer to an advanced question has four parts: the mechanism that fails (not just "it is inconsistent" but which interleaving produces which wrong value), a fix, the cost of the fix, and the condition under which the fix itself fails. If your answer stops after the fix, it is an intermediate answer.

## 136.1 Consistency, Ordering, and Time

### Q1. Read-your-writes with a cookie

**Question.** A customer updates a shipment's delivery instructions. The write goes to the PostgreSQL leader; the next page load reads from a replica and shows the old instructions. The team fixes it by setting a cookie that routes the customer's reads to the leader for five seconds after any write. Where does this still break?

**Answer.** It breaks in at least four places. **Replication lag is not bounded by five seconds:** during a batch import or a vacuum on the replica, lag reaches thirty seconds or more, and the cookie expires while the replica is still behind. **The cookie is per device,** so the customer who updates on a laptop and checks on a phone sees the old value, because read-your-writes is a property of the user, not the browser. **A failover breaks it from the other side:** if the leader fails and an asynchronous follower is promoted, the write the customer saw acknowledged may not exist on the new leader at all (Question 13). And **pinning to the leader moves load to the one node you cannot scale horizontally;** a popular write path turns the five-second rule into a large fraction of all reads hitting the leader. The robust version replaces a time guess with a position: after a write, return the leader's log sequence number (in PostgreSQL, `pg_current_wal_lsn()`) to the client as a token, store it against the user rather than the device, and route reads to any replica whose `pg_last_wal_replay_lsn()` has reached it, falling back to the leader only if none has. That is causal reasoning with an explicit version, and it degrades gracefully: under heavy lag, more reads go to the leader, which is correct, instead of returning stale data, which is not.

**Covered in:** Chapters 18, 19, 44, 47.

### Q2. Serializable but not linearizable

**Question.** Give a concrete case where a system is serializable but not linearizable, and explain why the tracking platform might care.

**Answer.** Serializability is a property of transactions: the outcome equals some serial order. It says nothing about that order matching real time. Linearizability is a property of single objects: once a write completes, every later read, in wall-clock terms, sees it. **A read-only transaction served from a replica's snapshot is serializable, because it can be placed in the serial order at the point of that snapshot, which may be several seconds in the past.** It is not linearizable, because a client that has already seen the write acknowledged can then read the older value. On the tracking platform: a warehouse operator marks a parcel as `LOADED`, the scanner shows success, and a dispatcher one second later runs a "parcels not yet loaded" report on a replica that still lists it, and assigns a second truck. Every transaction was serializable; the business still double-dispatched. The guarantee you wanted was strict serializability (serializable plus real-time order), which is what Spanner calls external consistency and achieves with TrueTime and commit wait. The cheaper practical fix is the one from Question 1: carry the version the operator just wrote into the dispatcher's read, or run decisions that depend on recency against the leader.

**Covered in:** Chapters 16, 19.

### Q3. Last-write-wins across regions with skewed clocks

**Question.** Two regions accept writes to the same customer profile and resolve conflicts with last-write-wins using each region's wall clock. Clocks are skewed by 200 milliseconds. What goes wrong, specifically, and what do you replace it with?

**Answer.** **Last-write-wins silently discards writes that were causally later but carry a smaller timestamp.** If region A's clock runs 200 ms ahead, a customer who changes their phone number in A at true time T and then corrects a typo in B at T plus 100 ms will lose the correction: A's write carries T plus 200, B's carries T plus 100, and B's write is dropped on both sides with no error anywhere. Deletes are worse, because a delete stamped by a slow clock loses to an earlier update and the record reappears. The failure is invisible: no exception, no conflict log, just data that reverted. Replacement depends on the data. **For records with a natural owner, avoid multi-leader writes for that record:** give each customer a home region and route writes there, which removes conflicts instead of resolving them. Where concurrent writes are inherent, detect them with version vectors so concurrent updates are recognised as concurrent rather than ordered by a clock, and resolve them with type-specific merges: CRDT counters and observed-remove sets for counters and collections, and explicit application-level merge or user choice for fields like an address. If you must order by time, use hybrid logical clocks, which preserve causality between events that saw each other while staying close to physical time.

**Covered in:** Chapters 18, 45, 46.

### Q4. Ordering events across services by timestamp

**Question.** The tracking timeline sorts events from six services by `System.currentTimeMillis()` recorded at each service. Customers occasionally see "Out for delivery" before "Arrived at depot". Why, and what does a hybrid logical clock give you that the wall clock does not?

**Answer.** Each service's clock is independently synchronised by NTP, which typically holds clocks within a few milliseconds but can be off by far more after a VM migration, a leap-second smear mismatch, or an NTP failure, and **the JVM's wall clock can move backwards when NTP steps it.** Two events a few milliseconds apart on different hosts therefore have no reliable order from their timestamps. A hybrid logical clock (HLC) combines the physical time with a logical counter: each node takes the maximum of its own physical clock and the highest timestamp it has seen in any received message, and increments a counter when they tie. **The result is that if event A causally precedes event B (B's service received a message that carried A's timestamp), then HLC(A) is less than HLC(B), guaranteed, regardless of clock skew,** while the value stays within the skew bound of real time. It does not order concurrent, unrelated events meaningfully, and it cannot, because nothing determines their order. For the timeline, the better fix is usually domain ordering: each shipment's events go through one Kafka partition keyed by tracking code, and the timeline sorts by the scan's sequence on that partition, or by a per-shipment sequence number assigned by the service that owns the shipment, with the device's own timestamp shown as a display value rather than used as the sort key.

**Covered in:** Chapters 18, 53, 65.

### Q5. Is W plus R greater than N linearizable?

**Question.** A leaderless store uses N = 3, W = 2, R = 2. A colleague says that because the read and write quorums overlap, the system is linearizable. Give a counterexample.

**Answer.** Quorum overlap guarantees that a read contacts at least one node with the latest completed write. It does not guarantee linearizability, for several reasons. **First, writes in progress:** a write of value 2 reaches node A but not yet B or C. Reader 1 queries A and B, sees 2 on A, and returns 2. Reader 2, starting after reader 1 finished, queries B and C and returns 1. A later read returned an older value than an earlier one, which linearizability forbids. **Second, a failed write is not rolled back:** if the write reached only one node and the client was told it failed, that value may still be returned by later reads and propagated by read repair. **Third, sloppy quorums and hinted handoff** mean the W nodes that acknowledged may not be among the N home nodes, so a later read quorum need not intersect them. **Fourth, last-write-wins on clock timestamps** can order concurrent writes against real time. The ABD algorithm fixes the first case by having the reader write back the newest value it saw to a quorum before returning, which costs a second round trip on reads. Cassandra's lightweight transactions use Paxos for linearizable compare-and-set at roughly four round trips. The honest summary: **quorums give you a probability of freshness and a tunable latency trade, not a consistency model.**

**Covered in:** Chapters 19, 46.

### Q6. Status goes backwards on refresh

**Question.** A customer refreshes the tracking page and sees `DELIVERED`, then refreshes again and sees `IN_TRANSIT`. Nothing was ever written with `IN_TRANSIT` after `DELIVERED`. Explain the mechanism and give the cheapest fix.

**Answer.** This is a violation of monotonic reads. The load balancer sent the first refresh to a replica that had applied the `DELIVERED` update and the second to a replica that had not, so **each read was individually valid and the sequence was not.** Eventual consistency promises convergence, not that a single reader never moves backwards in time. The cheapest fix is to make the same reader always hit the same replica: route by a hash of the session or customer identifier to a replica, so the reader moves forward with one replica's applied log. It costs some load balance and fails on replica failover, when the reader moves to a replica that may be further behind. The more robust fix is the version token from Question 1: the response carries the highest version or LSN the client has seen, and subsequent reads go only to replicas at or beyond it. For the tracking page specifically there is also a domain fix: shipment status is a forward-only state machine, so the API can carry the status version in the response and the client can refuse to render a lower one, and the cache layer in front of the API can do the same with a versioned set (Question 43).

**Covered in:** Chapters 18, 47.

### Q7. Replies before their parents

**Question.** Users of a shipment discussion thread occasionally see a reply appear before the message it replies to. Messages are written to a partitioned store and fanned out through pub/sub. How do you get causal order without a global total order?

**Answer.** The reply and its parent were written to different partitions, replicated independently, and delivered through independent channels, so nothing related their visibility. **Causal consistency only requires that if B depends on A, nobody sees B without A,** which is far cheaper than ordering everything. There are two practical approaches. **Co-locate causally related data:** partition by thread identifier rather than message identifier, so a thread's messages share one log and one order, which is what chat systems do by assigning each conversation a server-side sequence number (Question 94). This works when causality is contained within a key, which it usually is. **Or track dependencies explicitly:** each write carries the identifiers and versions it depends on (the parent message), and a replica or client holds back a write until its dependencies are visible locally. This is the approach of the COPS system ("Don't Settle for Eventual", SOSP 2011), and it handles causality that crosses keys at the cost of metadata and delayed visibility. On the client, the cheap version is to render a reply with a placeholder and fetch the parent on demand. A global sequencer would also work, and it becomes the throughput ceiling and single point of failure you were partitioning to avoid.

**Covered in:** Chapters 18, 43, 55, 103.

### Q8. Kafka ordering that is not

**Question.** Events for one shipment are produced with the tracking code as the key, so they go to one partition. Yet the consumer occasionally sees them out of order. Name two causes, and explain what happens to ordering if you increase the partition count.

**Answer.** **Cause one: producer retries with multiple in-flight batches.** With `max.in.flight.requests.per.connection` greater than one and the idempotent producer disabled, batch 1 can fail transiently while batch 2 succeeds, then batch 1 is retried and lands after batch 2. The idempotent producer (`enable.idempotence=true`, the default since Kafka 3.0) attaches a producer ID and per-partition sequence numbers, so the broker rejects out-of-sequence batches and ordering is preserved with up to five in-flight requests. **Cause two: more than one producer.** Ordering in Kafka is per partition per producer; if two service instances both emit events for the same shipment, their relative order is whatever order they reached the broker, which is unrelated to the order the business events occurred. The fix is a single owner per shipment, or a sequence number in the event so the consumer can reorder or reject. **Increasing the partition count changes the key-to-partition mapping** (the default partitioner is a hash of the key modulo partition count), so a shipment's new events go to a different partition than its old ones, and during the transition a consumer can process a new event from partition 7 before the older, still-unconsumed event in partition 3. Plan partition counts up front, or perform the change with a drain: pause producers for the affected keys, let consumers catch up, then switch.

**Covered in:** Chapters 20, 53.

### Q9. Which operations choose consistency during a partition?

**Question.** The tracking platform runs in two regions. During a network partition between them, which operations should keep serving (availability) and which should refuse (consistency)? Justify each.

**Answer.** **CAP is a choice per operation, not per system,** and the deciding question is the cost of a wrong answer versus the cost of no answer. **Public tracking reads should stay available:** a status that is a few minutes stale costs almost nothing, while an error page costs a support call and trust. **Event ingestion from scanners should stay available too,** because scans are facts that happened and are naturally mergeable: append them locally and reconcile later, ordering by per-device sequence. **Booking creation, carrier capacity reservation, and payment must choose consistency:** two regions each selling the last slot on the same truck, or each accepting a charge for the same booking, creates obligations that cannot be merged afterwards, only apologised for. The practical design gives each booking, and each unit of capacity, a home region that is the only one allowed to write it; during a partition, the other region rejects or queues those writes. A middle category deserves explicit design: **profile edits** can accept writes in both regions with a merge rule if conflicts are rare and cheap to resolve, and **cancellation** can be accepted locally as a request and confirmed asynchronously. The mistake is a single platform-wide setting, because it is wrong for half the operations whichever way it is set.

**Covered in:** Chapters 14, 15, 17, 45.

### Q10. Why PACELC's else clause dominates

**Question.** Explain why the latency versus consistency trade-off in PACELC matters more day to day than the partition trade-off, with numbers for a two-region deployment.

**Answer.** Partitions between regions are rare, measured in minutes per year. **The latency cost of consistency is paid on every single write, every second of every day.** If the tracking platform commits bookings synchronously across a region pair with a 70 ms round trip, every commit costs at least one round trip, and a consensus protocol with a leader in one region and a quorum across three costs at least that for clients near the leader and two round trips for clients far from it. A booking flow with four sequential writes adds roughly 280 to 560 ms of pure network time. At the same time, the throughput of a hot row under strict ordering is bounded by one commit per round trip if each transaction must see the previous one: about fourteen per second at 70 ms. That is why the "else" choice drives architecture: **systems choose EL (latency) for most data and pay EC only where correctness demands it,** keeping synchronous replication within a region (availability zones a millisecond apart) and replicating across regions asynchronously, or placing each record's leader near the users who write it so the consistent path is short. Spanner-style systems do not escape this; they make it explicit by placing leaders and quorums deliberately.

**Covered in:** Chapters 7, 14, 15.

### Q11. The parking lot that double-allocates in production

**Question.** A parking-lot design (Chapter 87) uses a Singleton `ParkingLot` with a `synchronized allocateSpot()` method and passes every unit test. Deployed with four entry-gate kiosks, each running its own JVM against one PostgreSQL database, it allocates the same spot twice. Why, and where should the invariant live?

**Answer.** **A Singleton is one instance per class loader, and `synchronized` is a monitor in one JVM's memory.** With four JVMs there are four singletons and four unrelated locks, so two gates can both read spot 17 as free and both write the allocation. The low-level design was correct for its stated scope, and that scope silently stopped being true when the deployment became distributed. **The invariant must move to the one component all gates share, which is the database.** The cleanest form is a conditional update that is both the check and the write: `UPDATE spot SET status = 'OCCUPIED', ticket_id = ? WHERE id = ? AND status = 'FREE'`, then treat an update count of zero as "taken, choose another". Alternatively, a partial unique index on active allocations per spot lets the database reject the second insert. A `SELECT ... FOR UPDATE SKIP LOCKED` query picks a free spot without two gates contending for the same row. What does not work is a distributed lock around the in-memory method, because it adds a lease with all of Question 15's failure modes to protect state that already lives in a transactional store. The lesson generalises: **in-process concurrency control in an LLD design is a statement about one process; say so in the interview, and name where the invariant lives once there are many.** The same trap appears in the ATM (Chapter 88), where the balance check must be a conditional debit in the bank's store rather than a lock inside the ATM process, and in BookMyShow (Chapter 91), where a seat hold must be a conditional write rather than a synchronized method.

**Covered in:** Chapters 3, 4, 16, 51, 82, 85, 87, 88, 91.

### Q12. Write skew under snapshot isolation

**Question.** Two dispatchers each run: "count available trucks at depot D; if at least one, assign one to my urgent shipment". Both see one truck, both assign it. The database runs PostgreSQL at `REPEATABLE READ`. Why did isolation not prevent it, and what are the fixes?

**Answer.** PostgreSQL's `REPEATABLE READ` is snapshot isolation: each transaction reads a consistent snapshot and a write conflict is detected only if **both transactions write the same row.** Here each read the same rows but, if the assignment writes a row in an assignments table rather than updating the truck, they wrote different rows, so no conflict was detected. This anomaly is write skew: each transaction's premise was made false by the other's write. Fixes, in order of preference for this case: **materialise the conflict** by making both transactions update the same row, for example `UPDATE truck SET assigned_to = ? WHERE id = ? AND assigned_to IS NULL`, which turns write skew into an ordinary write conflict on one row; **lock the premise** with `SELECT ... FOR UPDATE` on the truck rows being counted, which serialises the two dispatchers; or **run at `SERIALIZABLE`,** where PostgreSQL's serializable snapshot isolation tracks read-write dependencies and aborts one of the two with a serialization failure, which the application must retry. Serializable is the most general and costs aborts under contention plus mandatory retry logic. Constraints (a unique index on active assignment per truck) are the most robust where the invariant can be expressed as one.

**Covered in:** Chapters 16, 19.

## 136.2 Replication, Consensus, and Failover

### Q13. The acknowledged write that vanished, and the reused key

**Question.** The leader acknowledges a booking insert, then crashes before the row replicates. An asynchronous follower is promoted. What happens to that booking, and what can go wrong with its primary key?

**Answer.** The booking is lost: the customer received a confirmation for a row the new leader never saw. That alone is the stated cost of asynchronous replication, an RPO greater than zero. **The less obvious failure is the identifier.** The new leader's sequence is behind the old one, so the next booking inserted receives the same primary key the lost booking had. Anything outside the database that recorded the old key (a Redis cache entry, a Kafka event, an email with a link, a document in the search index) now points at a different customer's booking. Kleppmann's *Designing Data-Intensive Applications* describes a published GitHub incident of exactly this shape: an out-of-date MySQL follower was promoted, its auto-increment counter reused keys that were also used in Redis, and private data was shown to the wrong users. Defences: **do not use database sequences as identifiers that leave the database;** use UUIDs or a Snowflake-style generator, or at least advance sequences well past the old leader's high-water mark on promotion. **Use semi-synchronous replication for data where loss is unacceptable,** with the caveats of Question 18. And on promotion, **treat the old leader's unreplicated tail as an incident artefact,** extracting and reconciling it rather than discarding it when the node comes back.

**Covered in:** Chapters 12, 44, 48.

### Q14. The leader that paused for thirty seconds

**Question.** A leader holds a lease that expires after ten seconds. It enters a 30-second garbage-collection pause. A new leader is elected. The old one wakes up and, believing it is still leader, writes to shared storage. How do you prevent the stale write?

**Answer.** The old leader cannot prevent it by itself, because **a paused process cannot know it was paused**: it resumes mid-instruction, and any check of "do I still hold the lease?" made just before the pause is already stale when the write executes. Checking the clock again narrows the window and never closes it. **The protection must be at the resource being written, not at the writer.** Each lease grant comes with a fencing token, a number that strictly increases with every new grant (in ZooKeeper, the zxid or znode version; in etcd, the revision; in Raft-based systems, the term). Every write carries the token, and the storage rejects any write whose token is lower than the highest it has already seen.

```mermaid
sequenceDiagram
    participant L1 as Old leader
    participant C as Lock service
    participant L2 as New leader
    participant S as Storage
    L1->>C: acquire lease
    C-->>L1: granted, token 33
    Note over L1: GC pause 30 s, lease expires at 10 s
    L2->>C: acquire lease
    C-->>L2: granted, token 34
    L2->>S: write(token 34)
    S-->>L2: ok, highest seen = 34
    Note over L1: wakes, still thinks it is leader
    L1->>S: write(token 33)
    S-->>L1: REJECTED, 33 < 34
```

```
Old leader   Lock service   New leader   Storage (highest token)
   |-- acquire ->|                          |  (0)
   |<- token 33 -|                          |
   |  [GC pause, lease expires]             |
   |             |<- acquire --|            |
   |             |- token 34 ->|            |
   |             |             |- write 34 >|  (34) accepted
   |  [wakes]                               |
   |------------------- write 33 ---------->|  (34) REJECTED: 33 < 34
```

If the storage cannot check tokens (a third-party API, an object store without conditional writes), you cannot make the lock safe for correctness; make the operation idempotent or conditional instead (for example, a conditional put keyed on a version). The older alternative, STONITH ("shoot the other node in the head"), powers off the old leader before promoting, which works only when the fencing action itself is reliable.

**Covered in:** Chapters 48, 51.

### Q15. Is a Redis lock safe for this job?

**Question.** A nightly job that writes invoice PDFs to object storage is protected by `SET lock:invoices <uuid> NX PX 60000`. Is this safe? Would Redlock across five Redis nodes make it safe?

**Answer.** It depends on what the lock is for. **If it is an efficiency lock,** preventing two instances from doing the same work wastefully, it is fine: an occasional double run costs compute, and the next run overwrites identical files. **If it is a correctness lock,** where two concurrent holders would corrupt data, it is not safe, and neither is Redlock. Any lease-based lock can be held by two processes at once when the holder pauses (garbage collection, page fault, VM steal, a slow network write) past the lease expiry: the lock is granted to a second process while the first is still mid-write. A single Redis node adds a second failure: on failover, the asynchronous replica may not have the key, so a second client acquires it immediately. Redlock addresses the failover case by requiring a majority of independent nodes, but Kleppmann's critique ("How to do distributed locking", 2016) showed it still depends on bounded pauses and bounded clock drift, and **it does not produce a fencing token, so the resource cannot reject the stale holder.** For correctness, either use a lock service that issues fencing tokens (ZooKeeper, etcd) with a resource that checks them, or remove the need for the lock: write each PDF under a deterministic key with a conditional "create if absent", so two concurrent writers are harmless.

**Covered in:** Chapters 35, 51.

### Q16. Why a majority, and why not four nodes?

**Question.** Why does Raft require a majority to elect a leader and commit an entry, rather than letting the most up-to-date reachable node take over? And why is a four-node cluster a poor choice?

**Answer.** **Majorities are the only sets guaranteed to intersect:** any two majorities of the same cluster share at least one node. A committed entry has been stored on a majority, and any future leader must collect votes from a majority, so at least one voter has the entry; Raft's election restriction makes a voter refuse candidates whose log is less up to date than its own, so the winner must hold every committed entry. **"The most up-to-date reachable node" is not safe** because reachability is local: during a partition, each side sees a different set of nodes, each side can pick its own most up-to-date node, and you have two leaders accepting conflicting writes. Requiring a majority means at most one side can elect a leader. **A four-node cluster needs three votes,** so it tolerates one failure, exactly as a three-node cluster does, while adding a node that can fail and adding latency, since commits wait for the third-fastest of four instead of the second-fastest of three. A two-two partition leaves neither side with a majority, so the whole cluster stops. Clusters are therefore sized 3, 5, or 7: tolerating 1, 2, or 3 failures respectively, with diminishing returns because every write waits for a larger quorum.

**Covered in:** Chapters 19, 44, 48.

### Q17. A consensus cluster across two data centres

**Question.** The team runs a three-node etcd cluster with two nodes in data centre A and one in data centre B, "for resilience". What failures does this survive, and what should they do?

**Answer.** It survives the loss of B, or of any one node. **It does not survive the loss of A,** because the single node in B cannot form a majority of three, and the cluster stops accepting writes; everything that depends on it for leader election, configuration, or locks stops with it. So the deployment survives the less likely failure (losing the smaller site) and fails on the more likely one in proportion to how much runs in A. **A two-site topology cannot tolerate the loss of either site with majority quorum, whatever the split**, because one site always holds at least half of the nodes. The fix is a third failure domain: three sites with one node each, or 2 plus 2 plus 1, where the third site can be a small tie-breaker in a different region or availability zone. The cost is cross-site latency on every commit, which is why consensus clusters are usually spread across availability zones in one region (a millisecond or two apart) rather than across distant regions. If a third site is genuinely impossible, accept that losing site A requires a manual, deliberate recovery (forcing a new cluster from B's node with possible loss of recent writes), and write the runbook before you need it.

**Covered in:** Chapters 10, 13, 48.

### Q18. Semi-synchronous replication that quietly becomes asynchronous

**Question.** To get zero data loss, the team enables semi-synchronous replication: the leader waits for one follower to acknowledge before committing. The follower has a slow disk for an hour. What happens, and what is the better configuration?

**Answer.** With strict synchronous replication to a single named follower, **the leader stalls whenever that follower is slow,** so a degraded follower becomes a degraded leader: commit latency rises to the follower's disk latency and a follower crash stops writes entirely. That is why MySQL's semi-synchronous replication has a timeout (`rpl_semi_sync_master_timeout`, ten seconds by default) after which the leader falls back to asynchronous replication and continues. **The dangerous part is the fallback: the durability guarantee silently downgraded.** If the leader fails during that hour, acknowledged writes can be lost, exactly what the setting was meant to prevent, and nothing told the team the guarantee was gone. Better configurations: **wait for any one of several followers** (PostgreSQL's `synchronous_standby_names = 'ANY 1 (s1, s2, s3)'`), so one slow follower does not stall commits; **alert whenever the leader runs without a synchronous acknowledgement**, treating it as a reduced-durability incident; and decide explicitly whether you prefer stalled writes or possible loss during that state. For the strongest form, use a consensus-replicated store where commit requires a majority, which tolerates a minority of slow or failed replicas by construction.

**Covered in:** Chapters 12, 41, 44.

### Q19. Two regions edit the same delivery address

**Question.** A multi-leader deployment lets both regions update a booking. The customer changes the delivery address in one region while a support agent changes it in the other. Discuss conflict handling for an address, a "parcels scanned" counter, and a set of "special handling" tags.

**Answer.** Each data type needs its own answer because **"merge" means different things for different types.** For the **address**, there is no correct automatic merge: two different addresses cannot be combined, and last-write-wins loses one silently. The best answer is to avoid the conflict: give each booking a home region where all its writes happen, so the agent's edit routes to the customer's region. If that is not possible, detect the conflict with version vectors and surface it (keep both versions, flag the booking, and have a human or a rule such as "customer edits beat agent edits" pick one). For the **counter**, increments from both sides must both count, and last-write-wins would lose one region's increments; a PN-counter CRDT keeps a per-region count and sums them, which merges correctly in any order. For the **tag set**, a plain union resurrects tags one side removed; an observed-remove set (OR-Set) tags each add with a unique identifier so a remove deletes only the adds it has seen, and a concurrent add survives. **The point an interviewer is listening for is that multi-leader conflict resolution is a data-modelling decision made per field,** and the cheapest conflict to resolve is the one that routing prevented.

**Covered in:** Chapters 18, 45.

### Q20. The node that returned after the tombstones were gone

**Question.** In a Cassandra cluster with default settings, a node is down for twelve days and then rejoins. During its absence, many rows were deleted. What can happen, and what operational rule prevents it?

**Answer.** Deletes in a leaderless store are writes of tombstones, markers that say "this row is deleted as of time T". The returning node never received those tombstones, because hinted handoff only stores hints for the hint window (three hours by default), so it still holds the old live rows. **Tombstones are purged during compaction after `gc_grace_seconds`, ten days by default.** If the node rejoins after the other replicas have purged their tombstones, a read or repair sees live data on the returning node and nothing on the others, and anti-entropy repair "fixes" the others by copying the deleted rows back. **Deleted data resurrects.** The rule is that every node must complete a full repair at least once within `gc_grace_seconds`, and a node that has been down longer than that must not simply rejoin: wipe it and bootstrap it as a new node so it streams current data, tombstones included. Lowering `gc_grace_seconds` to reduce tombstone overhead (a common tuning) shortens this safety window correspondingly, so it is only safe when repairs are reliably more frequent.

**Covered in:** Chapters 46.

### Q21. Choosing the failure-detection timeout

**Question.** The database failover system declares the leader dead after 5 seconds of missed heartbeats. Someone proposes 1 second "to reduce downtime". Argue both directions with the failure modes.

**Answer.** **A shorter timeout reduces detection time and increases false positives.** A leader that is alive but slow (a long checkpoint, a garbage-collection pause in the proxy, a brief network congestion event, a burst of load) misses heartbeats for a second far more often than for five. Each false positive triggers a failover, which is not free: connections are dropped, in-flight transactions fail, caches on the new leader are cold (Chapter 48 shows the cold cache is often the largest part of recovery time), and with asynchronous replication, acknowledged writes in the replication lag are lost. Worse, **a failover caused by load moves that load to a cold node, which is now even slower,** and can trigger a second failover: flapping. **A longer timeout means every real failure costs that much more unavailability.** The reasoned answer: measure the distribution of heartbeat gaps during normal peaks and set the timeout well beyond its tail; require several consecutive misses plus a confirming check from an independent observer (a quorum of monitors), so one monitor's network blip cannot trigger it; add a cool-down that prevents a second automatic failover within some minutes; and recognise that detection is usually not the largest term in recovery time, client reconnection and cache warm-up are, so cutting the timeout from 5 to 1 second saves four seconds out of perhaps sixty.

**Covered in:** Chapters 13, 48.

### Q22. All ten replicas fall behind at once

**Question.** Every night at 02:00, all ten PostgreSQL read replicas fall behind by several minutes simultaneously, and tracking reads become stale. The leader is not under unusual load. What are the likely mechanisms, and the fixes?

**Answer.** Lag on every replica at once points to the replication stream rather than to any replica's hardware. **The most likely cause is a large write burst on the leader that replicas apply more slowly than the leader produced it:** a nightly batch that updates millions of rows in one transaction, or a bulk delete. The leader executed it with many concurrent backends; the replica replays WAL with a single startup process, so replay is effectively serial and falls behind any highly parallel write burst. A second mechanism is **replay conflicts**: long-running reporting queries on replicas hold snapshots that conflict with the vacuum records being replayed, and PostgreSQL either pauses replay (up to `max_standby_streaming_delay`) or cancels the query; with `hot_standby_feedback` on, the leader instead retains dead rows and bloats. A third is **network bandwidth** from the leader to ten replicas carrying a large WAL volume. Fixes: break the batch into small transactions with pauses, throttled by observed replica lag; schedule heavy reporting on a dedicated replica excluded from the tracking-read pool; cascade replication (replicas feeding replicas) to reduce the leader's outbound bandwidth; and make the application lag-aware, routing reads that need freshness to replicas under a lag threshold, as in Question 1, so stale replicas are removed from rotation automatically.

**Covered in:** Chapters 40, 44, 47.

### Q23. RPO zero and RTO five minutes across regions

**Question.** A stakeholder requires that the booking database survive the loss of an entire region with zero data loss (RPO 0) and recover within five minutes (RTO 5 min). The regions are 80 ms apart. What does this cost, and what would you propose?

**Answer.** **RPO zero across regions means every commit must be durable in a second region before it is acknowledged,** which costs at least one 80 ms round trip per commit, more under consensus protocols, and lowers the throughput ceiling for any sequential chain of commits on the same data (Question 10). A booking flow with several sequential writes would add a few hundred milliseconds. There is no configuration that avoids this; it is the speed of light. Options to present: **(a) synchronous cross-region replication** for the booking tables only, accepting the latency on the booking path and keeping tracking data asynchronous; **(b) a three-region consensus store** (Spanner, CockroachDB, or similar) with the leader placed in the primary region, so a commit needs the nearer of two other regions, which also gives automatic failover well within five minutes; **(c) synchronous replication across availability zones within a region plus asynchronous cross-region,** which gives RPO zero for anything short of a full region loss and a small RPO (seconds) for a region loss, at almost no latency cost. Most businesses, shown the numbers, choose (c) and quantify the seconds of exposure, then cover the residual risk with an idempotent replay from upstream (payment provider records, Kafka in another region). **The real skill is turning "zero" into a priced decision.**

**Covered in:** Chapters 10, 12, 15, 48.

### Q24. When chain replication beats primary-backup

**Question.** Describe chain replication and explain when it is a better choice than primary-backup or quorum replication.

**Answer.** In chain replication (van Renesse and Schneider, OSDI 2004), replicas form a line. **Writes enter at the head and propagate node by node to the tail; the tail acknowledges the write and serves all reads.** Because a write is acknowledged only when it reaches the tail, and reads are served only by the tail, every read sees every acknowledged write: the protocol is linearizable with no quorum reads and no read-time coordination. Its advantages: the head does the work of accepting a write only once, rather than sending to all followers in parallel, so the leader's outbound bandwidth is one copy; and recovery is simple, because a failed middle node is removed by linking its neighbours. The costs: **write latency grows with chain length,** since a write traverses every node serially, and the tail is a read hot spot. CRAQ (Terrace and Freedman, 2009) fixes the read bottleneck by letting any node serve reads for objects that have no pending write, asking the tail for the version only when the object is dirty, which suits read-heavy workloads with strong consistency requirements. Chain replication needs an external configuration manager (itself consensus-backed) to decide chain membership, because the chain cannot detect its own partitions. It appears in object stores and in systems where linearizable reads at high volume matter more than write latency.

**Covered in:** Chapters 19, 41.

## 136.3 Partitioning, Sharding, and Hot Keys

### Q25. One tracking code at fifty thousand reads per second

**Question.** A tracking code is posted on social media during a product launch and receives 50,000 reads per second through the public API. Everything for that code lives on one database shard and one Redis node. What happens, and how do you absorb it?

**Answer.** Partitioning spreads keys, not load on a single key, so **all 50,000 requests land on one Redis node and, on every cache miss or expiry, on one shard.** A single Redis node can serve a simple GET at high rates, but the network interface and the single command thread are shared with every other key on that node, so neighbouring tenants slow down too. On expiry, every concurrent request misses together and the shard receives a stampede (Question 46). The defences stack. **Coalesce requests:** at each API instance, collapse concurrent misses for the same key into one backend call (single-flight); Discord has written about coalescing concurrent reads for the same hot channel in its data services layer in front of the database. **Add a short in-process cache** (one to two seconds) in each API instance, which turns 50,000 requests per second into roughly one request per instance per second at the backend. **Cache at the CDN:** a public tracking response with `Cache-Control: max-age=5` absorbs nearly all of it at the edge. **Replicate hot keys** inside the cache tier by writing copies under suffixed keys (`track:ABC#0` to `track:ABC#7`) and reading a random one, if the cache tier is still the bottleneck. And detect hot keys automatically (sampled key counts per node) rather than learning about them from an outage.

**Covered in:** Chapters 32, 33, 35, 42.

### Q26. A counter incremented thirty thousand times per second

**Question.** The operations dashboard maintains a "shipments processed today" counter as a single row updated on every scan, 30,000 times per second at peak. The row's lock contention is now the database's top wait event. Redesign it.

**Answer.** **A single row is a single serialisation point:** each update takes the row lock, writes a new tuple version, and generates WAL, so throughput is bounded by how fast one row can be updated serially, and every waiting transaction holds a connection. The answer is to stop writing a hot aggregate synchronously. **Shard the counter:** keep N rows (say 64) and have each increment pick one at random or by instance identifier; reads sum the N rows. Contention drops by N, and the read becomes slightly more expensive. **Better, move the aggregate off the write path entirely:** scans are already Kafka events, so a stream processor counts them in memory per window and writes the total once per second, which turns 30,000 writes per second into one. If the value must be visible with sub-second freshness, keep the running count in Redis with `INCRBY` from each instance's local buffer flushed every 100 ms, accepting a bounded undercount if an instance dies with an unflushed buffer. **The real question to ask is how exact and how fresh the dashboard number has to be,** because the answer for "approximately right within a second" is far cheaper than "exact at every instant", and the dashboard almost certainly needs the former.

**Covered in:** Chapters 8, 42, 53, 76.

### Q27. Resharding with modulo versus consistent hashing

**Question.** Keys are placed by `hash(key) mod 8`. You grow to 12 shards. What fraction of keys move? What fraction would move with consistent hashing?

**Answer.** With modulo placement, a key stays put only if `h mod 8 = h mod 12`. Both values are determined by `h mod 24`, so check the 24 residues: for 0 to 7, `h mod 8 = h mod 12 = h`, so those 8 stay; for 8 to 23, the two values never coincide. **So only 8 of 24, one third, stay, and two thirds of all keys move.** Each moved key is a cache miss or a data copy, so growing by 50 percent costs a near-total reshuffle. With consistent hashing, adding 4 nodes to 8 moves only the keys the new nodes take over, ideally **4 of 12, one third,** the minimum possible because the new nodes must end up owning their share. In practice, with virtual nodes the moved fraction is close to that ideal. Many sharded databases avoid both by **pre-splitting into many logical shards** (for example 1,024 slots, as Redis Cluster does with 16,384 hash slots) mapped to physical nodes by a table: growing means reassigning whole slots, moving exactly the data you choose, at the cost of a mapping that must be stored and distributed consistently.

**Covered in:** Chapters 42, 50.

### Q28. Resharding a live database without downtime

**Question.** The bookings database must move from 4 shards to 16 while serving traffic. Describe a procedure that does not lose writes, does not serve wrong reads, and can be rolled back.

**Answer.** The shape that works is **copy, catch up, verify, switch, with the old copy as the rollback.** First, create the new shards and **backfill** them with a consistent snapshot of the rows that will move, while **change data capture** (the PostgreSQL logical replication stream, or the MySQL binlog) records every change made after the snapshot. Second, **apply the change stream** to the new shards continuously until lag is near zero. Third, **verify**: compare row counts and checksums per key range between old and new, and run shadow reads that query both and log mismatches without serving the new result. Fourth, **cut over per key range:** briefly block writes for that range (milliseconds to seconds), wait for the change stream to drain, flip the routing table entry, and unblock. Writes are never lost because the old location was read-only before the new one went live. Fifth, **keep the reverse stream running** (new shard back to old) for a period so rollback is another routing flip. Vitess implements this pattern with VReplication, and Shopify has published Ghostferry, its tool for moving data between MySQL shards using the same copy-plus-binlog approach. The common mistake is application-level dual writes, which diverge on any partial failure and give you two copies you cannot reconcile.

**Covered in:** Chapters 42, 43, 52.

### Q29. "All shipments for customer X" when sharded by tracking code

**Question.** Shipments are sharded by tracking code. The customer portal needs "all shipments for customer X, newest first, paginated". Compare the options.

**Answer.** **Scatter-gather** queries every shard and merges: simple, always consistent with the primary data, and its latency is the slowest shard's, its load multiplies by the shard count for every portal page, and pagination across shards is awkward (each shard must return its top N, and deep pages get expensive). **A global secondary index** keyed by customer, maintained asynchronously from the change stream, answers with one lookup, at the price of being eventually consistent (a just-created shipment may be missing for a moment) and of being another system to keep correct. **Re-shard by customer** so a customer's shipments are co-located, and embed the shard number in the tracking code so lookups by code still route directly; this makes the customer query local but creates hot shards for very large customers (Question 33). **Maintain a denormalised read model** per access pattern (a customer-shipments table, partitioned by customer, populated from events) in CQRS style, which costs storage and pipeline complexity and is the usual answer at scale. **The right choice depends on the query's share of traffic and its freshness requirement:** a rarely used admin report tolerates scatter-gather; the portal's main page should not.

**Covered in:** Chapters 39, 42, 43, 57.

### Q30. The tail latency of fan-out

**Question.** A request fans out to 50 shards in parallel and waits for all of them. Each shard has a p99 latency of 100 ms and a median of 10 ms. Roughly what is the p99 of the whole request, and what techniques help?

**Answer.** The request is as slow as its slowest shard. **The probability that all 50 respond faster than their own p99 is 0.99 to the power 50, about 0.61,** so about 39 percent of fan-out requests experience at least one shard's p99 tail. The overall request's median is therefore already near the per-shard p99, and its p99 sits deep in the per-shard tail, near the p99.98 of a single shard. This is Dean and Barroso's point in "The Tail at Scale" (CACM 2013): **at fan-out, rare per-component slowness becomes the common case.** Techniques: **hedged requests,** sending a second copy of a slow sub-request to another replica after a delay equal to, say, the per-shard p95, and using whichever returns first, which costs a few percent extra load and removes most of the tail; **tied requests,** sending to two replicas at once with each told to cancel the other when it starts; **partial results** with a deadline, returning what arrived and marking the response incomplete, which suits search and feeds; **reducing fan-out** through better partitioning so most queries touch few shards; and **removing tail causes** at the shard (background compaction, garbage collection, noisy neighbours).

**Covered in:** Chapters 7, 42, 120.

### Q31. Virtual nodes and the imbalance they fix

**Question.** A consistent-hashing ring with six physical nodes and one token each shows one node holding 31 percent of keys. Why, how many virtual nodes do you need, and what do more virtual nodes cost?

**Answer.** With one token per node, each node owns the arc between its token and its predecessor's, and **six random points on a circle produce very uneven arcs:** the largest arc of six is expected to be around 2.5 times the average, so 31 percent instead of 17 percent is normal, not bad luck. Virtual nodes give each physical node many tokens, so its share is the sum of many small arcs, and by the law of large numbers the relative imbalance falls roughly as one over the square root of the token count: with around 100 tokens per node, the load spread narrows to around 10 percent. **The costs are real:** the ring's metadata grows with the token count, and when a node fails or joins, it streams data to or from many peers at once (good for rebuild speed, bad for the number of simultaneous connections and for availability, because with many tokens per node, losing any two nodes is more likely to lose some range's quorum). Cassandra moved its default from 256 tokens to 16 in version 4.0, combined with a token allocation algorithm that chooses tokens to balance load rather than picking them randomly, which gets most of the balance with far fewer tokens. **Balance on key count also ignores key heat;** bounded-load consistent hashing addresses skew in traffic rather than in key placement.

**Covered in:** Chapters 46, 50.

### Q32. Time-partitioned tracking events

**Question.** Tracking events are partitioned by day. In PostgreSQL this works well. The same scheme on a range-partitioned distributed store (HBase or Bigtable, row key starting with the date) creates a severe hot spot. Explain the difference.

**Answer.** In single-node PostgreSQL, **declarative partitioning is about pruning and lifecycle, not distribution:** all partitions live on one server, so concentrating writes on today's partition costs nothing extra, while queries for a date range scan only relevant partitions, and old data is dropped by detaching a whole partition instead of deleting millions of rows. In a range-partitioned distributed store, **partitions (regions or tablets) are the unit of distribution across servers,** so a row key that starts with the timestamp sends every new write to the single tablet holding the end of the key range: one server takes the entire write load while the rest are idle, and splitting that tablet only moves the hot spot to the new end. Fixes: **lead the key with something high-cardinality** that spreads writes, such as the tracking code or a hash bucket prefix (`hash(tracking_code) mod 32`, then the timestamp), and accept that a time-range scan must now query all 32 buckets; or **store per entity with time in the suffix** (`tracking_code#reverse_timestamp`), which suits "events for this shipment, newest first" well and makes global time scans the expensive query. Bigtable's schema design guidance explicitly warns against keys that start with a timestamp for this reason.

**Covered in:** Chapters 42, 43.

### Q33. The tenant that is forty percent of a shard

**Question.** The platform shards customer data by customer ID. One enterprise customer has grown to 40 percent of the data and 55 percent of the load on its shard, and other customers on that shard have degraded latency. What are your options?

**Answer.** Hashing by customer assumes customers are roughly similar in size, and **power-law growth breaks that assumption eventually for every multi-tenant system.** Options, roughly in order of effort: **isolate first** with per-tenant concurrency limits and query quotas at the service layer, so the large tenant cannot starve neighbours today; **move the neighbours** off the shard, which is cheaper than moving the large tenant because their data is small; **give the large tenant a dedicated shard** (or cell), which requires a directory-based placement layer (a lookup from tenant to shard) instead of pure hashing; and if a single shard cannot hold the tenant at all, **sub-shard the tenant by a secondary key** (for example, its own warehouse or region), which means queries for that tenant become cross-shard and the data model must allow it. Directory-based placement is the general lesson: hashing makes placement automatic and inflexible; a directory makes it explicit and movable, at the cost of a highly available lookup that every request needs (cache it aggressively, since it changes rarely). AWS describes cell-based architecture as bounding blast radius this way, and the same principle applies within one database tier.

**Covered in:** Chapters 13, 42, 62.

## 136.4 Transactions, Sagas, and Idempotency

### Q34. The outbox and what it does not solve

**Question.** The booking service writes the booking to PostgreSQL and then publishes `BookingCreated` to Kafka; a crash between the two loses the event. The team adopts the transactional outbox. What problems remain?

**Answer.** The outbox fixes atomicity: the booking row and an outbox row commit in one local transaction, and a relay (a poller or CDC with Debezium) publishes outbox rows to Kafka. **It does not give exactly-once delivery.** The relay can publish and crash before marking the row sent, so the event is published again on restart; consumers must therefore be idempotent (Question 40). **Ordering needs care:** a polling relay with several threads, or several relay instances, can publish events out of commit order; sequence by a monotonic outbox ID, use a single relay per partition key, or use CDC, which reads the WAL in commit order. **Commit order is not ID order** with sequences: a transaction that took ID 101 can commit after one that took 102, so a poller reading `WHERE id > last_seen` can skip 101 permanently; CDC avoids this, and pollers must handle it (for example, re-scanning a lag window). **The outbox table grows** and must be pruned without long-running deletes that bloat the table. And **the relay is now critical infrastructure** whose lag must be monitored, because a stopped relay looks like a quiet day to every downstream consumer.

**Covered in:** Chapters 20, 52, 53, 56.

### Q35. Two requests with the same idempotency key at the same time

**Question.** A mobile client retries a "create booking" request with the same `Idempotency-Key`. The original and the retry arrive at two different instances within a millisecond. Walk through a correct implementation.

**Answer.** The naive version, "look up the key; if absent, process and store the result", lets both instances see the key as absent and both create a booking. **The key must be claimed atomically before any work is done.** Insert a row `(client_id, idempotency_key, request_hash, status = 'IN_PROGRESS')` with a unique constraint on `(client_id, idempotency_key)`. Exactly one insert succeeds. The loser receives a unique-violation and then reads the row: if it is `IN_PROGRESS`, return `409 Conflict` (or wait briefly and poll) so the client retries later; if `COMPLETED`, return the stored response verbatim. The winner performs the work and, **in the same local transaction as the business write,** updates the key row to `COMPLETED` with the response body, so the key and the effect commit or roll back together. Further details matter: scope keys to the client so one client cannot collide with another's; store a hash of the request body and reject reuse of a key with a different body (`422`), which catches client bugs; handle the winner crashing mid-request by letting `IN_PROGRESS` rows expire after a timeout so a retry can reclaim them, which is only safe if the work was transactional or is itself recoverable; and retain keys for at least the client's retry horizon. Stripe's published idempotency design and Brandur Leach's write-up of implementing it in PostgreSQL follow this structure.

```mermaid
sequenceDiagram
    participant A as Instance A
    participant B as Instance B
    participant DB as PostgreSQL
    A->>DB: INSERT key K, IN_PROGRESS
    B->>DB: INSERT key K, IN_PROGRESS
    DB-->>A: ok
    DB-->>B: unique violation
    B->>DB: SELECT key K
    DB-->>B: IN_PROGRESS
    B-->>B: return 409, client retries later
    A->>DB: BEGIN; insert booking; UPDATE key K COMPLETED + response; COMMIT
```

**Covered in:** Chapters 16, 20.

### Q36. The coordinator dies after everyone voted yes

**Question.** In two-phase commit, every participant votes yes and then the coordinator crashes before sending the decision. What state are participants in, why can they not decide on their own, and how do modern systems make 2PC tolerable?

**Answer.** Each participant has promised it can commit: it has written its changes durably and **holds its locks, because it must be able to commit if told to.** It cannot abort unilaterally, because the coordinator may have decided commit and told another participant already, and it cannot commit unilaterally, because the coordinator may have decided abort (another participant may have voted no, or the coordinator may have timed out). So it is **in doubt and blocked** until the coordinator recovers and reads its decision log, and every row it locked is unavailable to other transactions for that whole time. Asking other participants helps only if one of them has received the decision. Three-phase commit removes the blocking only under assumptions (bounded delays, no partitions) that real networks violate. **What makes 2PC tolerable in practice is making the coordinator itself fault tolerant:** Spanner runs each participant and the coordinator as Paxos-replicated groups, so "the coordinator crashed" means a new leader of the coordinator group takes over with the decision log intact. Without such infrastructure, the conclusion is Chapter 52's: keep 2PC inside one database where the engine handles it, and use sagas with compensations across services.

**Covered in:** Chapters 52, 59.

### Q37. The compensation that cannot succeed

**Question.** A booking saga fails at step 4 and must compensate step 2, a card charge, by refunding it. The payment provider's refund API is down for two days. What should the saga do?

**Answer.** **A compensation is not optional and cannot be allowed to fail permanently; it must be retried until it succeeds.** Design requirements follow. The saga's state, including "compensation for step 2 pending", must be durable, so the saga survives deploys and restarts over two days (Chapter 59's failure was an in-memory saga). The refund call must be **idempotent**, using a deterministic idempotency key derived from the saga and step identifiers, so a retry after a timeout cannot refund twice. Retries use **exponential backoff with jitter and a long horizon,** since the provider outage is measured in days, not seconds. After a threshold, the saga moves to a `COMPENSATION_STUCK` state that **pages a human and appears on a dashboard of stuck sagas,** with enough context to refund manually through another channel. The customer should be told the truth ("your refund is being processed") rather than nothing. **Some steps can use forward recovery instead:** if the failure at step 4 is transient, retry step 4 rather than unwinding everything. And order the saga so that steps likely to fail run before steps that are expensive to compensate, which is why a charge should come as late as possible, after reservations that can be released cheaply.

**Covered in:** Chapters 59, 61, 121.

### Q38. A saga's intermediate state is visible

**Question.** A saga reserves carrier capacity, then fails at payment and releases it. Meanwhile another customer was told the truck was full and went elsewhere. Sagas have no isolation. What countermeasures exist?

**Answer.** **Each saga step commits locally, so every other transaction sees the intermediate states,** including reservations that will be undone: the saga equivalent of dirty reads. The standard countermeasures, from the literature Chris Richardson summarises in *Microservices Patterns*: **semantic locks,** where the reservation is written as `PENDING` and other flows treat pending capacity differently (for example, showing "may become available" or allowing a waitlist), and the saga finally marks it `CONFIRMED` or removes it; **commutative updates,** designing operations so order does not matter (incrementing and decrementing capacity counters rather than setting them); **pessimistic ordering of steps,** placing the steps most likely to fail (payment authorisation) before the steps that expose state to others (capacity reservation), so failures happen before anyone else can observe the partial work; **rereading values** before a step acts, to detect that the world changed since the saga started; and **short hold times,** with pending reservations expiring automatically so a crashed saga cannot block capacity indefinitely. The interview point is that a saga trades isolation for availability and autonomy, and **the business, not the database, decides which anomalies are acceptable.**

**Covered in:** Chapters 52, 59.

### Q39. What Kafka exactly-once really covers

**Question.** The team enables Kafka transactions and `isolation.level=read_committed` and announces that the event pipeline is now exactly-once. The consumer of `ShipmentDelivered` sends an email and updates a PostgreSQL row. Is it exactly-once?

**Answer.** No. **Kafka's exactly-once semantics cover a read-process-write cycle that stays inside Kafka:** a transaction atomically writes output records and commits the consumer's input offsets, so either both happen or neither does, and read-committed consumers never see aborted output. The moment processing has a side effect outside Kafka, that atomicity ends. If the consumer sends the email, updates PostgreSQL, and crashes before committing the offset, the message is redelivered and both effects happen again. Making the database effect exactly-once requires **storing the consumed offset in the same PostgreSQL transaction as the update** (and seeking to it on startup) or making the update idempotent (a conditional update keyed on the event ID or on the shipment's state). The email cannot be made exactly-once by the consumer at all; **it is at-least-once plus deduplication,** either via the email provider's idempotency key where one exists or via a "sent" record written before or after with a known small window of risk (Question 65). The accurate statement is: effectively-once processing is achieved end to end by at-least-once delivery combined with idempotent effects, and Kafka transactions are one tool for the Kafka-internal part.

**Covered in:** Chapters 20, 53, 56.

### Q40. How long to remember processed message IDs

**Question.** An idempotent consumer records processed event IDs in a table and skips duplicates. Someone proposes keeping IDs for one hour to save space. What should determine the retention window?

**Answer.** **The window must be longer than the longest time a duplicate can arrive after the original,** or duplicates beyond it are processed again. Redelivery can come from far more than a quick retry: a consumer group reset to an earlier offset after a bug fix, a replay of the topic from the beginning to rebuild a projection, a producer-side relay that crashes and republishes an outbox backlog days later, or a cross-region mirror catching up after a long partition. With a seven-day topic retention, replay can deliver week-old duplicates. Options: keep IDs for at least the topic retention plus margin, and partition the dedup table by time so expiry is a cheap partition drop; or **prefer natural idempotency, which needs no window:** if the event carries the aggregate's version (shipment 482, version 17), the consumer applies it only if its stored version is 16, so any duplicate or older event is rejected forever with no ID table at all. For state-transition events this is both cheaper and stronger. The one-hour proposal is safe only if you can guarantee no replay beyond an hour, which is a promise that the first operational incident usually breaks.

**Covered in:** Chapters 20, 53, 58.

### Q41. The payment request that timed out

**Question.** The booking service calls a payment provider to charge a card; the call times out after 10 seconds. Was the customer charged? How should the system be designed so this question has an answer?

**Answer.** **A timeout is not a failure; it is an unknown outcome.** The request may never have arrived, may have been processed and the response lost, or may still be processing. Retrying with a new request risks a double charge; giving up risks taking money for nothing. The design that makes the outcome knowable: **send every charge with an idempotency key derived from the booking** (not generated per attempt), so retrying the same key returns the original result rather than charging again; **persist the intent first** (a payment row in state `PENDING` with that key) before calling out, so a crash after the call leaves a record of what may have happened; **retry with the same key** within the provider's key retention window; if retries cannot resolve it, **query the provider** for the payment by key or by your reference; and run a **reconciliation job** that compares your `PENDING` and `SUCCEEDED` rows against the provider's settlement reports and webhooks, resolving anything left. The customer-facing state during the uncertainty is "payment processing", never "failed", because telling a customer the charge failed when it succeeded produces a second purchase. Webhooks may arrive before the API response, so the handlers for both must converge on the same idempotent state transition.

**Covered in:** Chapters 20, 61, 121.

### Q42. Five hundred seats, ten thousand buyers

**Question.** A ticket sale opens with 500 seats and 10,000 concurrent buyers. Compare optimistic concurrency, pessimistic locking, and an atomic inventory counter, and describe the design you would ship.

**Answer.** **Optimistic concurrency** (version column, retry on conflict) is excellent at low contention and collapses here: thousands of transactions read the same inventory row, one wins each round, the rest abort and retry, and retries multiply the load exactly when it peaks. **Pessimistic locking** (`SELECT ... FOR UPDATE` on the inventory row) serialises buyers correctly but turns the row into a queue of blocked transactions, each holding a database connection; the pool exhausts and unrelated requests fail. Locking individual seat rows with `SKIP LOCKED` helps for "any seat" sales but not for popular specific seats. **An atomic counter in Redis** (a Lua script that decrements only if positive) handles very high rates on one key, and it is not the source of truth, so it must be reconciled. The shippable design layers these: **a virtual waiting room** admits buyers at a rate the backend can serve, which removes most of the contention before it reaches any store; **a fast admission check** (the Redis counter) rejects buyers once inventory is gone, so the database sees roughly 500 successful attempts plus a margin rather than 10,000; **a durable hold** is written to PostgreSQL with a conditional update and an expiry (say ten minutes), and payment converts the hold to a sale; expired holds return to inventory. The database's conditional write is the final authority, so a Redis counter that drifts can only over-admit to the hold step, never oversell.

**Covered in:** Chapters 16, 35, 62, 124.

### Q43. The stale cache entry that never goes away

**Question.** The service updates a shipment in PostgreSQL, then deletes its Redis entry. Readers on a miss load from the database and set the cache with a 24-hour TTL. Occasionally a shipment shows a stale status for a whole day. Give the interleaving and three fixes.

**Answer.** The interleaving: **reader R misses the cache and reads version 1 from the database, then stalls** (a GC pause, a slow network). Writer W updates the database to version 2 and deletes the cache key, which is already absent. R resumes and **sets the cache to version 1.** The cache now holds stale data, and nothing will invalidate it until the TTL expires a day later. Each operation was correct; the race is between the reader's read and its set. A replica read makes the window much wider, because R can read version 1 from a lagging replica long after W committed. Fixes: **versioned sets,** where the cache stores the row version and the set is a Lua script that writes only if the cached version is absent or older, which handles R's late set but not the "absent" case unless deletes leave a version tombstone; **leases,** as in Facebook's "Scaling Memcache at Facebook" (NSDI 2013): a miss returns a lease token, a delete invalidates outstanding leases, and a set with an invalidated lease is rejected, which closes this exact race and also throttles stampedes; **CDC-driven invalidation** that deletes the key after the change is applied, plus a delayed second delete a second or two later, which narrows the window; and always **a TTL short enough that the worst case is tolerable** rather than a day.

**Covered in:** Chapters 33, 34, 35.

### Q44. Changing the shape of two years of events

**Question.** An event-sourced shipment service has stored two years of `ParcelScanned` events. The business needs to split the `location` string into structured fields. How do you evolve the schema without breaking replay?

**Answer.** **Events are immutable facts, so you never edit history in place;** you teach the code to read old and new shapes. Strategies, from least to most invasive. **Weak schema with defaults:** add the new structured fields as optional and keep `location`; old events simply lack the new fields, and readers fall back to parsing the string. **Versioned events with upcasting:** introduce `ParcelScanned` version 2 and write an upcaster that converts version 1 events to version 2 shape as they are loaded, so the aggregate and projections only ever handle the latest version; the stored bytes never change, and the conversion logic lives in one place. **Copy and transform:** write a new event stream with all historical events converted, verify it, and switch readers to it, which is the right choice when the upcaster logic becomes a maze of versions, at the cost of a large migration and the need to handle events arriving during it. The constraints: upcasters must be deterministic and pure (replay must produce the same state every time), parsing failures in old free-text data must have an explicit fallback, and **events published to other services are a public contract,** governed by schema-registry compatibility rules (Question 66), separately from internal storage.

**Covered in:** Chapters 53, 58.

### Q45. A projection rebuild that takes fourteen hours

**Question.** A CQRS read model built from an event store must be rebuilt after a bug fix. A full replay takes fourteen hours, during which queries return wrong data. How do you make rebuilds routine?

**Answer.** First, **never rebuild in place.** Build the new projection into a new table or index alongside the live one (blue-green), let it replay from the start while the old one keeps serving, catch it up to the live position, verify it, and switch reads atomically; the old projection is the rollback. Queries during the rebuild return the old, known-imperfect data rather than half-built data. Second, **make replay faster:** the projection must be idempotent and track its position, so it can be restarted and parallelised; partition the event stream by aggregate and replay partitions concurrently, since a projection keyed by shipment does not need cross-shipment ordering; batch writes to the target store rather than one write per event; and disable secondary indexes on the target until the bulk load finishes. Third, **reduce what must be replayed:** snapshots help aggregates load quickly, but projections can also start from a checkpoint of a previous good projection if the bug only affected events after some point. Fourth, **measure replay throughput as a capacity metric,** because event volume grows every day and a rebuild that takes fourteen hours today takes thirty in two years. The underlying principle is that in an event-sourced system **the ability to rebuild projections is a feature you must keep working,** not an emergency procedure.

**Covered in:** Chapters 57, 58.

## 136.5 Caching at Scale

### Q46. Stampede on a hot key's expiry

**Question.** A cached carrier-rates table is read 20,000 times per second and expires every five minutes. At each expiry the database spikes and the API's p99 jumps for several seconds. Compare three fixes.

**Answer.** At expiry, every request in the window between the miss and the refill goes to the database: if the rebuild query takes 200 ms, that is roughly 4,000 identical queries, which slow the query further and widen the window. **Request coalescing (single-flight):** only one caller per key rebuilds; the others wait for its result. Done per instance, this reduces the stampede to one query per instance; done across the fleet with a short Redis lock (`SET NX` with a few seconds' expiry), to one query in total, at the cost of a lock that can be lost (waiters must time out and fall back). **Serve stale while revalidating:** store the value with a soft expiry earlier than the hard TTL; the first reader after the soft expiry triggers an asynchronous refresh while everyone, including that reader, gets the stale value. Latency never spikes, at the cost of slightly stale data, which is fine for rates. **Probabilistic early expiration** (the XFetch algorithm of Vattani, Chierichetti, and Lowenstein): each reader recomputes early with a probability that rises as expiry approaches, weighted by how long the recompute takes, so one reader refreshes slightly before expiry without any coordination. For a single hot, expensive key, the most robust option is to **stop expiring it at all** and refresh it on a schedule or on change events, so readers never miss.

**Covered in:** Chapters 33, 34.

### Q47. A cache node dies and takes its neighbour with it

**Question.** A memcached tier uses consistent hashing. One node fails; its keys remap to the next node on the ring, which then becomes overloaded and fails too, and the failure walks around the ring. Why, and how did Facebook address this?

**Answer.** Consistent hashing moves a failed node's keys to its ring successor, so **one node suddenly receives roughly double its normal load,** plus a burst of misses that it must answer while its cache is cold for those keys, plus the database load from those misses. If nodes run near capacity, that is enough to fail it, and the pattern repeats: a cascading failure created by the very mechanism meant to limit disruption. Virtual nodes help by spreading the failed node's keys across many successors rather than one, which is the first fix. Facebook's "Scaling Memcache at Facebook" (NSDI 2013) describes a second: **a gutter pool,** a small set of otherwise idle memcached servers. When a client gets no response from a server, it retries against the gutter pool instead of rehashing to a live server; gutter entries expire quickly, so stale data is bounded. The failed node's load lands on spare capacity rather than on peers that are already busy. The other defences are headroom (do not run cache nodes near saturation, because their failure load must go somewhere), **bounded-load consistent hashing,** which caps any node's share and overflows to the next node, and protecting the database behind the cache with admission control so a burst of misses cannot take it down.

**Covered in:** Chapters 36, 50, 123.

### Q48. Restarting with a cold cache

**Question.** After a full Redis cluster replacement, the cache starts empty. The database, sized for a 95 percent hit rate, receives twenty times its normal read load and falls over. How do you restore a cache tier safely?

**Answer.** **A database sized for a 95 percent hit rate cannot survive a 0 percent hit rate,** because misses scale by 20 times (5 percent to 100 percent). The cache has become load-bearing, and its contents are capacity. Options: **warm before serving,** by copying data from the old cluster or a replica into the new one before switching traffic, which is the approach Netflix has described for EVCache, populating new replicas from existing copies rather than from the database; **shift traffic gradually** to the new cache tier (1, 5, 25, 100 percent), letting it fill under controlled miss load; **keep replicas** so a node replacement draws from a warm copy, not the database; **protect the database explicitly** with a concurrency limit on cache-miss loads, so excess misses wait or fail fast instead of overwhelming it, and shed low-priority reads during warm-up; and **coalesce misses** so hot keys are loaded once. The design lesson is to treat cache warm-up time as part of recovery time objectives and to test it, because the moment a cache is cold is usually the moment after another incident, when traffic and retries are already high.

**Covered in:** Chapters 33, 35, 48, 107.

### Q49. Tracking codes that do not exist

**Question.** Attackers enumerate random tracking codes at 5,000 requests per second. Every one is a cache miss, because codes that do not exist are never cached, and every miss hits the database. Design the defence, including what can go wrong with it.

**Answer.** **Negative caching** stores "not found" results with a short TTL, which helps repeated lookups of the same missing code but not enumeration, where every code is new. **A Bloom filter of existing tracking codes** in front of the database answers "definitely does not exist" in memory: with a 1 percent false-positive rate, 99 percent of random codes are rejected without touching the database, at about 9.6 bits per stored code (roughly 120 MB for 100 million codes). The pitfalls: **insertion lag,** where a newly created code is not yet in the filter and a customer who just booked sees "not found"; fix it by adding to the filter synchronously on creation, or by falling back to the database for codes whose embedded creation time is recent. **Filters do not support deletion** (use a counting filter or periodic rebuilds), and rebuilt filters must be distributed to every instance. **The deeper fixes are upstream:** rate limit the public API per client and per IP, require a second factor for full details (postcode), and **make tracking codes unguessable,** with enough random bits that enumeration finds almost nothing, which turns a database problem into a non-event. A checksum digit in the code lets you reject most random guesses at the edge with no lookup at all.

**Covered in:** Chapters 49, 62, 102.

### Q50. Write-behind and the node that died

**Question.** To absorb write bursts, scan events are written to Redis and acknowledged; a background process flushes them to PostgreSQL every few seconds. A Redis primary fails. What is lost, and when is write-behind acceptable?

**Answer.** Everything acknowledged but not yet flushed to PostgreSQL is at risk, and **Redis's own durability is weaker than it looks.** With AOF and `appendfsync everysec`, up to a second of writes can be lost on a crash; replication to the replica is asynchronous, so a failover can lose whatever had not replicated; and with RDB snapshots only, minutes can be lost. The flush backlog adds to this. The client was told "saved", so the loss is silent. **Write-behind is acceptable only for data where loss is tolerable or recoverable:** counters, view statistics, presence, data that can be regenerated from an upstream source. Scan events are facts the business needs, so they need a durable acknowledgement. The alternatives: write them to Kafka with `acks=all` and an adequate `min.insync.replicas` (Question 60), which is designed for exactly this kind of durable high-throughput append, and consume into PostgreSQL in batches; or, if Redis must stay, keep scanner devices retaining events until a durable acknowledgement arrives, so a loss can be replayed from the edge. **The test for any write path is: what did the client get told, and what survives which single failure after that?**

**Covered in:** Chapters 12, 33, 35, 53.

### Q51. Invalidating caches in two regions

**Question.** The tracking platform runs caches in two regions, with the database leader in region A and a replica in region B. On a write, region A invalidates both regions' caches. Region B still serves stale data. Explain the race and the published fix.

**Answer.** The invalidation travels faster than the data. **Region A deletes region B's cache entry; a reader in B immediately misses, reads from B's database replica, which has not yet applied the write, and repopulates the cache with the old value.** The invalidation happened, and it made things worse by triggering a refill from stale data. Facebook's memcache paper describes the fix: **drive invalidations from each region's own replication stream,** so a region's caches are invalidated only after its local database has applied the change. Their daemon (mcsqueal) tails the database commit log in each region and issues deletes there, so invalidation and data arrive in the right order. For the writer's own region-B users who must read their write, they also describe a **remote marker:** set a marker in B's cache before writing to the leader, so B's readers that see the marker go to the leader region for that key until replication catches up and the marker is removed. The general principle: **invalidate after the data source the readers will refill from is up to date, not after the primary write.**

**Covered in:** Chapters 34, 45, 47.

### Q52. CROSSSLOT errors and the two-million-field hash

**Question.** In Redis Cluster, a `MULTI`/`EXEC` that updates a shipment hash and a customer index fails with `CROSSSLOT`. Separately, a hash with two million fields causes multi-second latency spikes. Explain both and fix them.

**Answer.** Redis Cluster places each key in one of 16,384 hash slots, and **multi-key operations (transactions, Lua scripts, `MGET`) require all keys to be in the same slot,** because the cluster does not coordinate across nodes. The shipment key and the customer index key hash to different slots. The fix is a hash tag: only the part inside `{...}` is hashed, so `{cust:42}:shipments` and `{cust:42}:profile` land together. Use tags deliberately, because putting too much under one tag creates a hot slot. The latency spike comes from **Redis executing commands on one thread:** `HGETALL` on two million fields, or `DEL` of the key, blocks every other client on that node for the duration. Slot migration of such a key also blocks, because the key moves atomically. Fixes: split the big key into many keys by a sub-key hash; iterate with `HSCAN` instead of `HGETALL`; delete with `UNLINK`, which reclaims memory in a background thread; and **find big keys proactively** with `redis-cli --bigkeys` or `MEMORY USAGE` sampling. The interview point is that Redis is fast because it is single-threaded and in memory, and both properties have to be designed around.

**Covered in:** Chapters 35, 123.

### Q53. Choosing a TTL from first principles

**Question.** How would you derive a TTL for cached shipment summaries rather than picking "five minutes"? Include hit-rate reasoning and why jitter matters.

**Answer.** A TTL is set by two independent constraints. **The upper bound is staleness tolerance:** if the cache is not invalidated on writes, the TTL is the maximum time a reader can see stale data, so it comes from the product requirement ("a status may be up to 60 seconds old"). If the cache is invalidated on writes, the TTL is only a safety net for missed invalidations, and can be longer. **The lower bound is hit rate:** a key read at rate r per second, cached for T seconds, costs about one miss per T seconds, so its hit rate is roughly rT divided by (rT plus 1). A key read once per minute with a 60-second TTL hits only about half the time; a key read 100 times per second hits about 99 percent of the time even with a one-second TTL, and 99.9 percent with a ten-second one. So **short TTLs are nearly free for hot keys and useless for cold ones,** and the long tail of cold keys determines both hit rate and memory. **Jitter** matters because keys populated together (after a deploy, a cache flush, or a batch job) expire together, producing synchronised miss storms; adding a random 10 to 20 percent to each TTL spreads expiry out. Finally, measure: plot hit rate against TTL from production traces rather than guessing.

**Covered in:** Chapters 33, 34, 78.

### Q54. When twenty percent of keys is not enough

**Question.** The usual sizing rule says caching the hottest 20 percent of keys gives about 80 percent of hits. When does this fail, and what eviction policy handles it?

**Answer.** The rule holds for Zipf-like popularity, where a small fraction of keys gets most requests, which is common for user-facing reads. **It fails in three ways.** When access is **closer to uniform** (every tracking code is read a few times shortly after creation, then never again), the hit rate is roughly the cached fraction of the working set, so 20 percent of keys gives about 20 percent of hits. When the workload has **scans** (a nightly report touching every shipment once), LRU evicts the genuinely hot keys to make room for keys that will never be read again, and the hit rate collapses during and after the scan. And when the working set **grows over time** while the cache does not, hit rate erodes slowly enough that nobody notices until the database saturates. For scan resistance and skew, **frequency-aware admission beats pure recency:** W-TinyLFU, used by the Java Caffeine library, keeps a compact frequency sketch and admits a new key only if it is likely to be more popular than the one it would evict, with a small LRU window for new arrivals. Redis offers LFU eviction (`allkeys-lfu`) for similar reasons. The method is to **measure the hit-rate curve** (hit rate against cache size) from real access logs, then size the cache where the curve flattens.

**Covered in:** Chapters 33, 35, 78.

## 136.6 Messaging and Event-Driven Systems

### Q55. The rebalance storm

**Question.** A Kafka consumer group processing label-generation events keeps rebalancing every few minutes, reprocessing the same messages each time, and lag grows steadily. Diagnose and fix.

**Answer.** The likely mechanism: **processing a batch takes longer than `max.poll.interval.ms`** (five minutes by default), because label generation occasionally calls a slow external service. The consumer does not call `poll()` within the interval, the group coordinator considers it dead, and a rebalance revokes its partitions. Its uncommitted batch is reassigned and **reprocessed by another consumer, which hits the same slow messages and is also evicted.** With the older eager rebalancing protocol, every rebalance stops every consumer in the group, so throughput drops for everyone. Fixes, in order: **reduce `max.poll.records`** so each batch completes well within the interval; **bound the slow work** with timeouts so no message can take minutes; **move slow work off the poll thread** with pause and resume, so the consumer keeps polling (heartbeating) while a worker pool processes, committing offsets only for completed messages; **use the cooperative sticky assignor,** which moves only the partitions that need to move instead of revoking all of them; and **use static membership** (`group.instance.id`) so a restarting consumer reclaims its partitions without a rebalance. Then measure processing time per message as a first-class metric, because the storm is a symptom of tail latency in processing.

**Covered in:** Chapters 53, 61.

### Q56. A poison message blocks a partition

**Question.** A malformed event in partition 9 makes the consumer throw on every attempt. Partition 9's lag grows while other partitions are fine. How do you handle poison messages without breaking per-key ordering?

**Answer.** **Kafka has no per-message acknowledgement;** the consumer's position is an offset, so it cannot skip one message and continue while remembering to come back. A naive retry loop blocks the partition forever, and a naive skip loses the event silently. The standard pattern: classify errors. **Transient errors** (a dependency timeout) are retried in place with backoff for a bounded time. **Permanent errors** (deserialisation failure, validation failure) go to a **dead-letter topic** with the original payload, headers, and error, and the consumer commits past them. Non-blocking retry topics (retry after 1 minute, after 10 minutes, then dead letter) handle errors that might succeed later without blocking the partition. **The ordering problem:** if events for shipment X must be applied in order, moving X's event 5 to a retry topic and continuing to X's event 6 applies events out of order. Where per-key order matters, **park the key:** record that key X is blocked, route all subsequent X events to the parking topic behind event 5, and continue processing other keys; when event 5 is fixed and replayed, the parked events follow. Always alert on dead-letter volume, and build a replay tool, because a dead-letter topic nobody reads is just a slower way to lose data.

**Covered in:** Chapters 53, 54, 61.

### Q57. Tasks from ten milliseconds to ten minutes

**Question.** A work queue carries tasks whose processing time ranges from 10 ms (status updates) to 10 minutes (customs document generation). Compare Kafka and RabbitMQ for this workload.

**Answer.** **Kafka's unit of parallelism is the partition, and a partition is consumed in order by one consumer.** A ten-minute task at the head of a partition delays every task behind it in that partition, including thousands of 10 ms tasks: head-of-line blocking. You can process a partition's messages concurrently inside the consumer, but committing offsets then requires tracking the lowest incomplete offset, and a crash reprocesses everything after it. **RabbitMQ's model fits this better:** messages are acknowledged individually, competing consumers take messages as they are free, and a prefetch count of one (or a small number) makes each consumer take a new task only when it finishes the last, so long tasks occupy one worker and short tasks flow past on others. Unacknowledged messages are redelivered when a consumer dies. The better design, whichever broker you use, is **separate queues for different task classes,** so ten-minute tasks get their own worker pool sized for them and cannot starve short ones. Kafka is moving toward queue semantics with share groups (KIP-932, "Queues for Kafka"), which allow per-record acknowledgement and more consumers than partitions; check its maturity in your version before relying on it.

**Covered in:** Chapters 53, 54, 131.

### Q58. Adding consumers does not reduce lag

**Question.** Consumer lag on the `tracking-events` topic keeps growing. The team doubles the consumer instances from 12 to 24 and lag does not improve. Give the possible reasons.

**Answer.** **If the topic has 12 partitions, consumers 13 to 24 are idle;** a partition is assigned to at most one consumer in a group, so consumer parallelism is capped at the partition count. Even with enough partitions, there are other causes. **A hot partition:** one large customer's keys hash to one partition, so its lag grows while others are empty, and no number of consumers helps because that partition is processed by one consumer. **The bottleneck is downstream:** if each event writes to PostgreSQL and the database is saturated, more consumers produce more contention, not more throughput. **Per-message synchronous processing:** each consumer handles one event at a time with a round trip to a database, so throughput per partition is one over the round-trip time; batching writes per poll often improves throughput by an order of magnitude. **Rebalancing:** adding instances triggers rebalances, and if consumers are slow to start or the group is unstable (Question 55), throughput falls. The diagnosis order: lag per partition (hot partition?), consumer CPU and time per message (slow processing?), downstream saturation, and partition count. Adding partitions changes key placement (Question 8), so plan it, do not use it as a reflex.

**Covered in:** Chapters 8, 53.

### Q59. Strict per-shipment order at higher throughput

**Question.** Events must be processed in order per shipment, but one partition's consumer cannot keep up with its partition's rate, and adding partitions requires a migration. What can you do inside the consumer?

**Answer.** **Kafka gives order per partition, but you only need order per key,** and each partition contains many keys. So a consumer can process different keys from the same partition concurrently, as long as events for the same key stay sequential. Implement it by dispatching each record to one of N worker queues chosen by `hash(key) mod N`; each worker processes its queue in order. The difficulty is **offset commits:** records complete out of offset order, so the consumer may only commit up to the lowest offset that is not yet complete, and must track completion per offset. After a crash, records above the committed offset are reprocessed, so processing must be idempotent (Question 40). Confluent's open-source Parallel Consumer library implements this pattern, including key-ordered concurrency and offset tracking. The limits: **a single very hot key is still sequential,** so if one shipment or one customer key dominates, the real fix is a finer key (per shipment rather than per customer) where the business allows; and memory for in-flight records must be bounded so a slow key cannot accumulate an unbounded backlog. When the migration is affordable, more partitions are simpler, but key-level parallelism often provides the headroom without one.

**Covered in:** Chapters 20, 53.

### Q60. acks=all with one in-sync replica

**Question.** A topic has replication factor 3 and producers use `acks=all`. The team assumes acknowledged events survive any single broker failure. `min.insync.replicas` is left at its default of 1. Are they right?

**Answer.** No. **`acks=all` means "acknowledged by all replicas currently in the in-sync replica set", not "by all three replicas".** If two followers fall out of the ISR (they lag beyond `replica.lag.time.max.ms` during a network blip or a slow disk), the ISR shrinks to just the leader, and with `min.insync.replicas=1` the leader keeps accepting and acknowledging writes on its own. If that broker then fails, those acknowledged writes exist nowhere else and are lost; and if unclean leader election is enabled, an out-of-sync follower can become leader and truncate history. The correct configuration for important data is **replication factor 3, `min.insync.replicas=2`, `acks=all`, and `unclean.leader.election.enable=false`** (the default in modern Kafka): a write is acknowledged only when at least two brokers have it, and if the ISR drops to one, producers get `NotEnoughReplicas` errors instead of a false acknowledgement. That trade is deliberate: **you choose to lose availability of writes rather than durability of acknowledged writes,** which is the right choice for tracking events and bookings. Monitor under-replicated partitions, because a shrinking ISR is the warning before this failure.

**Covered in:** Chapters 12, 41, 53.

### Q61. Choreography that nobody can explain

**Question.** The tracking platform's event-driven choreography has grown to fourteen services reacting to each other's events. A bug causes `ShipmentUpdated` to trigger a pricing recalculation that emits `ShipmentUpdated`, and the loop runs for an hour. What went wrong architecturally, and what do you change?

**Answer.** Choreography's strength, that services react to events without knowing who emitted them, is also its weakness: **the business flow exists nowhere as an artefact, only as the emergent sum of fourteen services' subscriptions.** Nobody could see that pricing both consumed and produced `ShipmentUpdated`, so a cycle was possible and undetectable until it ran. Changes: **make events specific** (`DeliveryAddressChanged`, `PriceRecalculated`) instead of generic `Updated` events, so a service subscribes to the facts it actually cares about and a service's own output does not match its own input; **move the core multi-step flows to orchestration** (a booking saga with an explicit state machine), keeping choreography for genuinely independent reactions such as notifications and analytics; **propagate causation metadata** (correlation and causation IDs, and a hop count in headers) and have consumers drop events past a hop limit, which turns an infinite loop into a logged anomaly; **trace event flows** so the actual graph is observable; and **maintain an event catalogue** that lists producers and consumers per event, so cycles are visible in review. The interview line: choreography scales the number of teams, orchestration scales the comprehensibility of a flow, and **critical flows need comprehensibility more.**

**Covered in:** Chapters 56, 59, 65.

### Q62. Fat events, thin events, and the right to erasure

**Question.** Compare thin notification events (`ShipmentDelivered {id}`) with fat events carrying full state, in terms of coupling, load, replay, and handling a customer's request to delete their personal data.

**Answer.** **Thin events** keep the event schema small and stable, and every consumer calls back to the source service for details. That couples consumers to the source's availability and latency, multiplies load on the source (one event, N callbacks), and introduces a race: by the time the consumer calls back, the state may have changed again, so it processes a state that is not the one the event announced. **Fat events** (event-carried state transfer) let consumers build local copies with no callbacks, which improves autonomy and replay (a new consumer can rebuild everything from the log), at the cost of larger events, a wider public contract that is harder to change, and **personal data copied into every consumer and into an immutable log.** Erasure is the hard part: you cannot edit Kafka history or an event store in place. Options: keep personal data out of events and reference it by ID (thin for PII, fat for the rest); use compacted topics where a tombstone for a key eventually removes it; or **crypto-shredding**, encrypting each customer's personal fields with a per-customer key and deleting the key on an erasure request, which renders every copy unreadable, including those in backups. Consumers' local copies must also honour deletion events, which is a contract to document and test.

**Covered in:** Chapters 56, 58, 68.

### Q63. A slow subscriber in push-based pub/sub

**Question.** A push-based pub/sub system delivers shipment events to twelve subscriber endpoints. One subscriber's endpoint slows to a crawl. What happens to the others, and how should delivery be designed?

**Answer.** If delivery is a shared loop that pushes each event to every subscriber in turn, **one slow subscriber slows delivery to everyone,** and if events buffer in shared memory, it eventually exhausts the publisher. The design principle is **per-subscriber isolation:** each subscription has its own queue, its own delivery workers, its own retry state, and its own bounded buffer, so a slow consumer only grows its own backlog. Then decide explicitly what happens when that backlog hits its bound: block the publisher (only acceptable when all subscribers are critical and fast), **drop the oldest or newest messages** (acceptable for ephemeral data such as live location), spill to durable storage and keep retrying with backoff (the usual choice for business events), or suspend the subscription and alert its owner. Push delivery also needs **flow control:** limit concurrent outstanding deliveries per subscriber and back off on errors or slow responses, as Google Cloud Pub/Sub does for push subscriptions. The alternative that avoids most of this is a **pull model** with a durable log, where each subscriber reads at its own pace from its own offset, so the slow consumer is simply behind, which is why Kafka's design isolates consumers by default.

**Covered in:** Chapters 55, 62.

### Q64. Fifty million reminders due tomorrow

**Question.** For every booking, the platform must send a reminder 24 hours before pickup. That is 50 million scheduled sends a day, many at the same minute. Kafka has no delayed delivery. Design the scheduler.

**Answer.** Do not hold timers in application memory (they vanish on restart) and do not sleep in consumer threads. **Persist each reminder as a row with a due time** in a table indexed on `(due_at, status)`, partitioned by time so old rows are dropped cheaply. A pool of scheduler workers repeatedly claims due rows with `SELECT ... WHERE due_at <= now() AND status = 'PENDING' ORDER BY due_at LIMIT 500 FOR UPDATE SKIP LOCKED`, marks them claimed, and publishes them to the notification pipeline; `SKIP LOCKED` lets many workers pull concurrently without contending for the same rows. A claimed row that is not completed within a lease time is reclaimable, so a crashed worker does not lose reminders, and the send must be idempotent by reminder ID (Question 65). **Peaks need smoothing:** if two million reminders fall due at 09:00, add jitter to due times where the business allows, and rate-limit dispatch to what providers accept. At larger scales, shard the table by a hash of the booking and give each worker set its own shards. Alternatives: **bucketed delay topics** (one topic per delay tier, consumers pause until each message's due time), which suit a few fixed delays rather than arbitrary times; RabbitMQ's delayed-message plugin; or a hierarchical timing wheel in a dedicated service for very fine-grained timers.

**Covered in:** Chapters 54, 61, 77, 122.

### Q65. Never send the SMS twice

**Question.** Product requires that a customer never receive the same delivery SMS twice and never miss one. Is it achievable? What do you build?

**Answer.** **Not both, strictly, across an external provider.** Between your system and the SMS gateway there is a moment where the request has been sent and the response not received; if your process dies or the call times out there, you cannot know whether the message was sent. Retrying risks a duplicate; not retrying risks a miss. This is the two generals problem applied to a side effect, and no amount of internal exactly-once machinery removes it. What you build: **record the intent durably with a deterministic ID** before sending (notification ID derived from shipment and event); **pass that ID as the provider's idempotency key** where the provider supports one, which moves deduplication to the only party who knows whether it was sent; **mark sent on success,** and on an ambiguous failure retry with the same key; and where the provider offers no idempotency, **choose per channel** which failure is worse. For a delivery SMS a rare duplicate is better than a miss; for "your card was charged" a duplicate causes alarm, so you might query the provider's message status before retrying. Then measure both rates, because "never" becomes "less than one in a million" once the window is understood.

**Covered in:** Chapters 20, 61, 122.

### Q66. The producer deploy that crashed every consumer

**Question.** The shipment service removes a field from its `ShipmentEvent` and deploys. Three consumer services crash on deserialisation. What process and tooling prevent this?

**Answer.** **Events are an API with many clients you do not deploy,** and they need the same compatibility discipline as a public API. Tooling: a **schema registry** (Confluent Schema Registry, or similar) that stores every version of each topic's schema and **rejects registration of a new version that violates the configured compatibility mode.** Backward compatibility (new consumers can read old data) allows deleting fields and adding optional ones, and dictates upgrading consumers first; forward compatibility (old consumers can read new data) allows adding fields and deleting optional ones, and dictates upgrading producers first; full compatibility requires both. Here, removing a field that consumers required violated forward compatibility, and a registry configured for it would have failed the producer's build. With **Protocol Buffers,** fields are identified by number, so removal is safe for consumers that treat fields as optional, as long as **the field number is reserved and never reused** for a different meaning. Process: run compatibility checks in CI, deprecate before removing (stop populating, confirm no consumer reads it, then remove), and give consumers a contract test against the producer's schema. The tolerant-reader principle on the consumer side (ignore unknown fields, default missing optional ones) absorbs most of the rest.

**Covered in:** Chapters 53, 56, 70.

## 136.7 Resilience, Overload, and Cascading Failure

### Q67. Retries that multiply through the stack

**Question.** A public API call passes through the gateway, the tracking service, the ETA service, and the routing service before reaching a map provider. Each layer makes up to three attempts on failure. The map provider starts failing. How much load does it receive per user request, and what is the fix?

**Answer.** **Retries multiply across layers.** Each layer makes up to 3 attempts, and each attempt triggers up to 3 attempts in the layer beneath, so the map provider sees up to 3 to the power 4, **81 requests per user request,** exactly when it is failing, which guarantees it stays down. Meanwhile each layer's threads wait through all of its retries, so latency also multiplies, and user retries on top of that add another factor.

```mermaid
flowchart LR
    U[User: 1 request] --> G[Gateway: 3 attempts]
    G --> T[Tracking: 3 x 3 = 9]
    T --> E[ETA: 27]
    E --> R[Routing: 81 to the map provider]
```

```
User      1 request
Gateway   x3  ->   3 calls to Tracking
Tracking  x3  ->   9 calls to ETA
ETA       x3  ->  27 calls to Routing
Routing   x3  ->  81 calls to the map provider (which is already failing)
```

Fixes, as in Google's *Site Reliability Engineering* chapter on handling overload: **retry at one layer only,** usually the one closest to the failing dependency or the outermost, and have other layers fail fast; signal "do not retry" upstream with explicit error codes so that an overloaded response is not retried by the caller; **use a retry budget,** for example retries may be at most 10 percent of requests per client, so retries cannot multiply load during a widespread failure; use **exponential backoff with jitter**; and put a **circuit breaker** in front of the provider, which stops calls entirely once failure is established. The deadline should also propagate (Question 69), so no layer retries work whose caller has already given up.

**Covered in:** Chapters 60, 61, 62.

### Q68. A circuit breaker that opened for everyone

**Question.** The tracking service's circuit breaker around the customs API opened because one customer's malformed requests were returning errors. Every customer's customs lookups then failed for a minute. What design error is this, and what is the right granularity?

**Answer.** **The breaker's scope was wider than the failure's scope.** A circuit breaker should model "this dependency is unhealthy", but it was fed errors caused by one tenant's bad input, which say nothing about the dependency's health. Two corrections. **Classify errors:** only failures that indicate dependency distress (timeouts, connection errors, 5xx responses, explicit overload signals) count toward the breaker; client errors (4xx from invalid input) are the caller's problem and must not open a circuit. **Choose granularity to match failure domains:** per dependency endpoint (the customs "declarations" endpoint can fail while "status" works), per downstream host or region where those fail independently, and, if one tenant's traffic genuinely damages the dependency, per tenant combined with a bulkhead (a separate concurrency limit per tenant), so a tenant's traffic is contained without denying others. Finer breakers have a cost: each needs enough traffic to produce a statistically meaningful error rate, so a per-tenant breaker for a low-volume tenant may never close or open sensibly; use minimum request thresholds. **Breakers on a shared dependency should prevent the dependency's failure from spreading, not spread a client's failure to everyone.**

**Covered in:** Chapters 13, 60.

### Q69. The timeout that is longer than its caller's

**Question.** Service A calls B with a 2-second timeout. B calls C with a 3-second timeout and retries once. Why is this configuration wrong, and how should timeouts work across a call chain?

**Answer.** **A gives up at 2 seconds, but B keeps working for up to 6 seconds** (two attempts of 3 seconds), consuming threads, connections, and C's capacity on a request whose result nobody will ever read. Under load, that orphaned work is a large fraction of all work, and it is exactly the condition (slow C) in which capacity is scarcest. The rule is that **each hop's timeout must fit within the remaining budget of its caller,** and the right mechanism is **deadline propagation:** the edge sets an absolute deadline (now plus, say, 2 seconds), passes it on every call (gRPC propagates deadlines natively; over HTTP, use a header), and each service computes its remaining time, subtracts a margin for its own work, uses that as the timeout for its downstream calls, and **refuses to start work, or to retry, when the remaining budget is too small to succeed.** Retries then happen only when there is time for them. Timeouts should be set from measured latency distributions (a little above the dependency's p99.9), not round numbers, and checked against the call graph so that sequential calls inside a service fit inside its own budget.

**Covered in:** Chapters 7, 61, 70.

### Q70. The outage that outlived its cause

**Question.** A five-minute database slowdown ends, but the tracking API stays down for another forty minutes even though the database is healthy. What kind of failure is this, and how do you recover and prevent it?

**Answer.** This is a **metastable failure** (Bronson and colleagues, HotOS 2021): a trigger pushes the system into a bad state, and a **sustaining feedback loop** keeps it there after the trigger is gone. Typical loops: **retries,** where clients that timed out during the slowdown retry, so offered load exceeds capacity and requests keep timing out, generating more retries; **cold caches,** where the slowdown evicted or expired cache entries, so the healthy database now faces a miss rate it cannot serve; **queues of dead work,** where requests whose callers have timed out are still being processed in FIFO order, so the system spends all its capacity on work nobody wants (Question 74); and **connection storms,** where every client reconnects at once. Recovery requires **breaking the loop,** usually by removing load: shed a large fraction of traffic deliberately (return 503 with `Retry-After`), drain queues, then ramp admission back up gradually while caches warm. Prevention: retry budgets and jittered backoff, so retries cannot multiply load; deadline propagation and LIFO or CoDel queues, so dead work is dropped; admission control tied to measured capacity; and **load tests that include the recovery phase,** not just the peak, since a system that degrades gracefully but never recovers fails the test that matters.

**Covered in:** Chapters 13, 61, 62.

### Q71. Two million clients reconnect at once

**Question.** After a ten-minute outage of the WebSocket gateway for live tracking, two million mobile clients reconnect within seconds of recovery and knock it over again. Design for recovery.

**Answer.** Connection establishment is expensive (TCP and TLS handshakes, authentication, subscription setup, initial state fetch), so **the system's capacity to accept new connections is far lower than its capacity to hold existing ones.** Two million simultaneous reconnects exceed it by orders of magnitude, and each failed attempt is retried, so the herd never thins. Client side: **reconnect with exponential backoff and full jitter** (a random delay between zero and the current backoff ceiling), so arrivals spread over minutes instead of seconds; respect a server-provided `Retry-After` on rejection; and on reconnect, fetch only state since a version the client already has, not the full state. Server side: **cap the connection acceptance rate** per gateway node and reject excess quickly and cheaply, before TLS where possible, rather than accepting connections the node cannot serve; prioritise reconnects for active sessions over background clients; make the initial state fetch cacheable; and scale the gateway fleet ahead of recovery if the outage was planned. **Test recovery explicitly** by dropping all connections in a load test and measuring time to steady state, because a system that cannot survive its own recovery has an outage that ends only when users give up.

**Covered in:** Chapters 61, 62, 73.

### Q72. Little's law and the slow dependency

**Question.** The tracking service handles 2,000 requests per second with a median latency of 50 ms and a thread pool of 200. Its geocoding dependency slows from 30 ms to 2 seconds. Use Little's law to predict what happens.

**Answer.** **Little's law: concurrency equals arrival rate times time in system.** Normally, 2,000 per second times 0.05 seconds is about 100 requests in flight, within 200 threads. With geocoding at 2 seconds, each request takes at least 2 seconds, so sustaining 2,000 per second would need 4,000 concurrent threads. **With 200 threads, throughput collapses to at most 200 divided by 2, about 100 requests per second,** and the rest queue. The queue grows by roughly 1,900 requests per second, so latency rises without bound until requests time out, and because every endpoint shares the pool, endpoints that never touch geocoding also fail. This is how one slow dependency takes down a service that is otherwise healthy. Defences: **a timeout on geocoding** well below 2 seconds, with a fallback (cached or approximate location); **a bulkhead,** a separate, smaller pool or concurrency limit for geocoding calls so they cannot consume all 200 threads; **a circuit breaker** that fails fast once geocoding is known to be slow; and **adaptive concurrency limits** (Netflix's concurrency-limits library applies TCP-style congestion control to request concurrency) that lower admitted concurrency as latency rises. Note that a rate limit would not have helped: the arrival rate never changed.

**Covered in:** Chapters 8, 60, 62.

### Q73. Isolating reads from bookings

**Question.** Public tracking reads and booking writes run in the same Spring Boot service with one Tomcat thread pool and one HikariCP pool. A read-traffic surge exhausts both and bookings fail. Design the isolation.

**Answer.** Shared pools mean **the noisiest workload sets everyone's fate.** Bulkheads partition resources so one workload's exhaustion cannot spread. Options, from strongest to cheapest: **separate deployments** for the read path and the booking path, with separate autoscaling and separate database connection budgets (the cleanest, and natural if the read path is moved to a read replica anyway); within one service, **separate executors** per workload (dedicated thread pools for booking endpoints) and **separate connection pools** (a small reserved HikariCP pool for bookings against the leader, a larger one for reads against replicas); and **concurrency limits per endpoint class** at the service entry, so reads beyond their limit are rejected with 503 before they consume a thread. The database side also needs isolation: per-role connection limits and statement timeouts so a read surge cannot hold all of the leader's connections. **Prioritise explicitly:** under pressure, shed reads before bookings, and serve reads from cache or CDN with stale data rather than failing them. The trade-off is utilisation: reserved capacity sits idle when its workload is quiet, which is the price of guaranteeing it is there when needed.

**Covered in:** Chapters 13, 23, 60, 62.

### Q74. Why a LIFO queue can be better under overload

**Question.** Under overload, the request queue in front of the tracking service grows, and every request waits behind the queue and times out at the client before it is served. Explain why FIFO is the wrong policy here and what Facebook published as an alternative.

**Answer.** **FIFO under sustained overload serves the oldest requests first, which are exactly the ones whose clients have already given up.** Once the queue is longer than the client timeout, every request served is wasted work, the server is at 100 percent utilisation, and goodput (useful completions) falls to zero. Ben Maurer's "Fail at Scale" (ACM Queue, 2015) describes two techniques Facebook uses. **Controlled delay (CoDel), adapted to request queues:** if the queue has not been empty at any point in the last interval (say 100 ms), it is standing rather than absorbing a burst, so requests that have waited longer than a short threshold are dropped immediately instead of being served late; when the queue drains regularly, normal timeouts apply. **Adaptive LIFO:** under congestion, switch the queue to last-in-first-out, so the newest requests, whose clients are still waiting, are served first and old requests are dropped; under normal load, FIFO preserves fairness. Combined with deadline propagation, the server can also check each request's deadline when it dequeues it and drop expired ones without doing the work. The goal shifts from serving every request to **maximising the number of requests served within their deadline.**

**Covered in:** Chapters 8, 61, 62.

### Q75. Degrading the tracking page gracefully

**Question.** The tracking page combines shipment status, an ETA from a machine-learning service, a map, and recommended products. The ETA service is down. Design the degradation so the page still works.

**Answer.** Start by **ranking the page's components by criticality:** status and event history are the core (without them the page has no purpose); ETA is important but approximable; the map is enhancement; recommendations are optional. Then give each non-core dependency **a timeout, a fallback, and an independent failure path,** so the page assembles with whatever succeeded. For the ETA: **a fallback estimate** computed from the carrier's service level and the last scan location ("expected by Thursday") or the last ETA cached for that shipment, with the UI saying "estimated" so the degraded value is honest; a **circuit breaker** so the page stops waiting on a known-dead service; and a short timeout (say 150 ms) so the healthy path is not slowed by a sick dependency. Recommendations fail silently. The map can be replaced by a text location. **Feature flags** let operators turn off expensive components during incidents. The design must be tested: **inject failures** (Chapter 13's chaos testing) into each dependency in staging and in controlled production experiments, because fallbacks that are never exercised fail when needed, typically because the fallback path depends on the same broken thing. The response should also indicate partial content so caches do not store a degraded page for long.

**Covered in:** Chapters 13, 60.

### Q76. Redundancy that failed all at once

**Question.** The tracking service runs nine replicas across three availability zones. A configuration push with a bad regular expression reaches all nine within thirty seconds, and every replica pegs its CPU. What does this say about redundancy, and how do you reduce this class of failure?

**Answer.** **Redundancy protects against independent failures; a bad change is a correlated failure that hits every replica identically.** Nine copies of the same bug provide no protection, and the availability math that assumes independence (Question 77) is simply invalid. Several widely discussed industry outages have come from global configuration pushes of exactly this kind. Reducing the blast radius: **stage every change, including configuration,** through canary (one replica, then one zone, then one region) with automatic health checks and automatic rollback between stages, so a bad push is stopped after damaging a small fraction; **treat configuration as code,** with validation, tests, and review, including resource-safety checks such as regular expression complexity limits; **cell-based architecture,** where the system is split into independent cells, each serving a subset of customers, and changes roll out cell by cell; **keep the last known good configuration** and fall back to it automatically when a new one fails validation or causes crashes; and **diversity where it is cheap,** such as not rolling both the primary and the fallback path in the same step. The general lesson is that **the most common cause of outages is change,** so the deployment system is part of your availability design.

**Covered in:** Chapters 10, 13.

### Q77. Availability arithmetic with dependencies

**Question.** A request depends serially on six services, each 99.9 percent available. What is the composite availability? If each were deployed as two independent replicas, each 99 percent available, what then? What assumption makes both numbers optimistic?

**Answer.** **Serial dependencies multiply:** 0.999 to the power 6 is about 0.994, so 99.4 percent, roughly 52 hours of unavailability per year, against the 8.8 hours each service promises individually. **Parallel redundancy multiplies unavailability:** two independent replicas each 99 percent available are both down 0.01 times 0.01, 0.0001 of the time, giving 99.99 percent per service, and six such services serially give about 99.94 percent. Both numbers assume **independent failures,** which real systems violate: replicas share deployments, configuration, dependencies, network, and load (Question 76), so when one replica fails from overload, its peer receives its traffic and is more likely to fail too. They also ignore **failover time** (detection plus recovery) and treat availability as binary, when partial degradation is common. The practical conclusions: **minimise the number of hard serial dependencies** on the request path (make the rest asynchronous or optional with fallbacks); a service cannot be more available than the product of its hard dependencies; and spend effort on **correlation** (independent deployments, zones, cells), because that is where computed nines disappear.

**Covered in:** Chapters 10, 11, 13.

## 136.8 Networking, Discovery, Protocols, and Security

### Q78. DNS failover that took thirty minutes

**Question.** The platform fails over its API from one region to another by changing a DNS record with a 60-second TTL. Some partner integrations keep hitting the dead region for thirty minutes. Why?

**Answer.** **The TTL is an instruction that caches may ignore, and many do.** Some recursive resolvers enforce minimum TTLs. Client libraries and runtimes cache on their own: the JVM caches successful lookups according to `networkaddress.cache.ttl` (30 seconds by default when no security manager is installed, but forever under some older configurations with a security manager), and applications that resolve a hostname once at startup and hold the address forever never see the change at all. **Long-lived connections** are not affected by DNS at all: an HTTP connection pool keeps its existing connections to the old region until they fail or are closed, and if the old region's load balancer still accepts connections but the backends behind it are failing, the client keeps using them. Mitigations: set `networkaddress.cache.ttl` explicitly and document it for integrators; bound connection lifetime in clients and pools (maximum connection age); **make the failed region fail fast** (close listeners or return a clear error) so clients reconnect and re-resolve; and prefer **anycast or a global load balancer** for failover, which changes routing without depending on client caches. DNS failover is useful, but its recovery time is set by the worst-behaved client, not by the TTL.

**Covered in:** Chapters 30, 31, 48.

### Q79. gRPC load that never rebalances

**Question.** The tracking service calls the ETA service over gRPC through a layer 4 load balancer. After scaling the ETA service from 4 to 12 instances, the original 4 still receive nearly all traffic. Explain and fix.

**Answer.** **gRPC runs over HTTP/2, which multiplexes many requests over one long-lived TCP connection.** A layer 4 load balancer balances connections, not requests, and each client opened its connections when only 4 instances existed. Those connections persist indefinitely, so every request on them goes to the original instances; the 8 new instances receive only connections from clients that started after they joined. Fixes: **balance per request at layer 7,** with a proxy that understands HTTP/2 (Envoy, a service mesh sidecar, or an L7 load balancer) and spreads individual streams across backends; **client-side load balancing,** where the gRPC client resolves all backend addresses through service discovery, keeps a connection to each, and picks per request (round robin or least-outstanding-requests); and **cap connection lifetime** on the server with `MAX_CONNECTION_AGE`, which sends a graceful GOAWAY after a period so clients reconnect and rediscover the larger set. The same phenomenon affects any connection-pooled protocol (database connections, HTTP keep-alive), and the lesson is that **a load balancer distributes whatever unit it sees,** so check which unit that is.

**Covered in:** Chapters 30, 63, 70, 72.

### Q80. Service discovery: consistency or availability?

**Question.** During a network partition, should the service registry refuse to answer (consistency) or return possibly stale instance lists (availability)? Justify the choice with how clients behave.

**Answer.** **For discovery, a stale answer is almost always better than no answer.** If the registry refuses to serve during a partition, no service can find any other, and a partial network problem becomes a total outage. A stale list, by contrast, contains mostly correct instances plus some that may be dead, and clients already handle dead instances: connection failures, timeouts, health-checked load balancing, and retries to another instance. Netflix's Eureka is designed this way: in "self-preservation" mode, when it suddenly stops receiving many heartbeats (which more likely indicates a network problem than mass instance death), it stops expiring registrations rather than deleting most of the fleet from the registry. Knewton's widely cited post "Eureka! Why You Shouldn't Use ZooKeeper for Service Discovery" made the same argument: a strongly consistent store's minority side refuses to serve. Strongly consistent stores remain the right choice for **leader election, locks, and configuration that must be agreed upon,** where two different answers are harmful. Many systems combine them: a consistent store (etcd in Kubernetes) as the source of truth, with clients caching the last good answer so the data path keeps working when the control plane does not.

**Covered in:** Chapters 14, 63.

### Q81. Revoking a stolen JWT

**Question.** An attacker steals a customer's access token, a JWT valid for one hour. Services validate JWTs locally by signature. How do you revoke it, and what does each option cost?

**Answer.** **Local signature validation is what makes JWTs scale, and it is exactly what makes them unrevocable:** a valid signature and an unexpired `exp` mean the token is accepted, with no lookup to consult. Options: **short access token lifetimes** (five to fifteen minutes) with refresh tokens, where the refresh token is stored server-side and revocable, so the exposure window is bounded by the access token's TTL; this is the baseline. **A denylist of revoked token IDs** (`jti`), held in Redis or pushed to services, checked on every request; entries need live only until the token's expiry, so the list stays small, but every service now has a lookup or a subscription, which reintroduces some of the state JWTs avoided. **A per-user token version or "not before" timestamp,** where revoking increments the user's version and tokens with an older version are rejected; this revokes all of a user's tokens at once (the right response to a compromise) and needs only a small per-user cache. **Token introspection** (asking the authorisation server on every request) gives instant revocation at the cost of a network call and a central dependency per request. A practical combination: short TTLs, revocable refresh tokens, and a per-user version checked from a cache with a short refresh interval, accepting revocation within seconds.

**Covered in:** Chapters 66, 67.

### Q82. Every certificate expired at once

**Question.** The service mesh issues mTLS certificates to every workload. The certificate authority's rotation job fails silently for a week; certificates were issued with seven-day lifetimes; at 03:00 on day eight, every service-to-service call fails. How should certificate management be designed?

**Answer.** Short-lived certificates are good security practice, and they turn certificate issuance into **an availability-critical, continuously running system:** if issuance stops, the platform has an outage scheduled for the remaining lifetime. Design principles: **renew early,** at around half of the lifetime, so a failed renewal leaves days of margin to notice and repair; **alert on the minimum remaining certificate lifetime across the fleet,** and on issuance failures, not just on expiry; **avoid synchronised issuance,** where every certificate was minted in the same hour (a cold start, or a bulk re-issue) and therefore expires in the same hour; spread renewals with jitter. **Make the CA highly available** with redundant issuers and a well-protected root, and keep **an emergency procedure** to extend validity or mint certificates manually. Test it by deliberately stopping issuance in a staging environment and measuring how long until something alerts. The deeper lesson applies to any expiring credential (API keys, OAuth client secrets, cloud access tokens, TLS certificates on public endpoints): **expiry is a time bomb with a known detonation time,** so monitoring the remaining time is cheap and failing to is a well-documented cause of large outages.

**Covered in:** Chapters 27, 64, 68.

### Q83. Trusting a header inside the network

**Question.** The API gateway authenticates users and forwards requests with an `X-User-Id` header. Internal services trust that header. What can go wrong, and what is the better model?

**Answer.** **Every internal service now trusts any caller that can set a header,** so any compromised internal service, misconfigured proxy, or debugging tool can impersonate any user by sending `X-User-Id: <anyone>`. If the gateway ever fails to strip an incoming `X-User-Id` from external requests, an external attacker can impersonate users directly. Authorisation also tends to concentrate in the gateway, which knows the user but not the resource's ownership rules, so services skip checks like "does this shipment belong to this customer?", the source of broken object-level authorisation, consistently at the top of the OWASP API Security Top 10. The better model: **propagate a verifiable credential,** either the original JWT or an internal token minted by the gateway and signed, which each service validates; **authenticate services to each other** with mTLS so a service knows which workload is calling (zero trust: being inside the network grants nothing); **authorise in the service that owns the resource,** checking that this user may perform this action on this object; and for actions taken on behalf of a user by a background process, use explicit delegation with scoped tokens rather than an all-powerful service identity. The cost is per-service verification and policy, which is cheap compared with the alternative.

**Covered in:** Chapters 27, 28, 66, 67.

### Q84. HTTP/2 on a lossy mobile network

**Question.** Mobile tracking clients on poor networks see worse latency on HTTP/2 than on HTTP/1.1 with six connections. Why, and what does HTTP/3 change?

**Answer.** HTTP/2 multiplexes all requests on one TCP connection, solving HTTP/1.1's application-level head-of-line blocking. **But TCP delivers bytes in order, so a single lost packet stalls every stream on that connection** until it is retransmitted, even streams whose data arrived intact. On a lossy network, one connection with all streams suffers more than six independent HTTP/1.1 connections, where a loss stalls only one. HTTP/3 runs over **QUIC, which implements streams in the transport layer over UDP,** with loss recovery per stream, so a lost packet stalls only the stream it belongs to. QUIC also brings **0-RTT and 1-RTT handshakes** (combining transport and TLS 1.3 setup), which matters on high-latency mobile links, and **connection migration:** a connection is identified by a connection ID rather than by the IP and port tuple, so a phone moving from Wi-Fi to cellular keeps its connection instead of reconnecting, which particularly helps long-lived streams such as live tracking updates. The costs: UDP is sometimes blocked or rate-limited by middleboxes (clients must fall back to TCP), QUIC's user-space implementations use more CPU per byte than kernel TCP, and 0-RTT data can be replayed, so it must be restricted to idempotent requests.

**Covered in:** Chapters 7, 68, 72.

### Q85. Deploying a WebSocket fleet without a reconnect storm

**Question.** The live-tracking WebSocket fleet has 200 servers holding 4 million connections. A deploy restarts every server. How do you roll it out without a reconnect storm or users losing updates?

**Answer.** Restarting a server drops all its connections at once, and restarting many servers quickly means a large fraction of the 4 million clients reconnect within seconds (Question 71). **Roll slowly and drain gently.** Remove a server from the load balancer so it receives no new connections; then **close its existing connections gradually over minutes,** with a close frame or an application message telling clients to reconnect with a randomised delay, rather than all at once; wait for the connection count to fall to near zero, then restart. Batch size is set by how many reconnects the remaining fleet can absorb per second, so with 20,000 connections per server and an acceptance budget of, say, 5,000 connections per second across the fleet, each server takes a few seconds to drain safely, and the rollout takes as long as it takes. **No updates should be lost:** clients resume from the last event sequence they received, and the server side delivers events from a durable source (Kafka or a per-shipment event log) from that sequence, so a reconnection gap becomes a replay, not a loss. **Decouple connection holding from business logic,** keeping the WebSocket gateway thin and rarely deployed while the services behind it deploy freely; most changes then never touch the connection tier.

**Covered in:** Chapters 61, 73, 103.

### Q86. One rate limit, three regions

**Question.** A customer's API contract allows 1,000 requests per second globally. The API is served from three regions. Enforcing the limit with a single central counter adds 80 ms to every request outside the counter's region. Design the enforcement.

**Answer.** **Exact global enforcement requires global coordination on every request,** which is too expensive, so the design accepts bounded inaccuracy. **Split the budget across regions,** initially in proportion to each region's recent share of that customer's traffic (for example 600, 300, 100), and enforce each share locally with the local-bucket-plus-sync design from Chapter 62. **Rebalance periodically:** every few seconds, each region reports its usage to the others (asynchronously, off the request path), and shares are recomputed so a region that is over its share while others are under it receives more. During the rebalance interval the customer can exceed the global limit only by the amount of unused share in other regions, and can be under-served slightly if traffic shifts suddenly. **Decide on the failure mode:** if regions cannot communicate, each keeps its last share, which is safe (the total stays at the limit) but might throttle a customer whose traffic moved. An alternative is to round each region up to a floor so a customer can always make some progress anywhere. Since contracts are usually about fairness and protection rather than exact counting, **a limit that is exact within a few percent over seconds is what customers actually need.**

**Covered in:** Chapters 45, 62.

## 136.9 Observability and Capacity

### Q87. The p99 is green and users are unhappy

**Question.** The dashboard shows the tracking API's p99 at 180 ms, well within target, yet users complain that the tracking page is slow. Give three reasons this can happen.

**Answer.** **One: the percentile is averaged.** If the dashboard averages per-host p99 values, the result is not the fleet's p99; percentiles cannot be averaged, and averaging hides the hosts with the worst tails. Store latency as histograms (Prometheus histograms, HDR histograms) and compute percentiles from merged distributions. **Two: the page is not one request.** A page load makes perhaps 30 API calls; if each has a 1 percent chance of exceeding the p99, about 26 percent of page loads include at least one slow call, so the user-perceived tail is the per-request tail amplified by fan-out (Question 30). Measure latency at the user, with real user monitoring of page timings. **Three: the measurement point is wrong.** The service records time from when its handler starts, missing time spent queued in the server's accept backlog, the load balancer, TLS, and the client's network; under load, that queueing is where the time goes. Load tests have a related bias, **coordinated omission** (described by Gil Tene): a test client that waits for each response before sending the next sends fewer requests exactly when the system is slow, so it never measures the latency that real, independent users experience. Trust user-facing measurements over server-side ones.

**Covered in:** Chapters 7, 64.

### Q88. The rare error that sampling never catches

**Question.** Distributed tracing samples 1 percent of requests at the edge (head-based). An error that affects 0.05 percent of bookings is almost never present in the sampled traces. What are the options and their costs?

**Answer.** **Head-based sampling decides at the start of the request, before anyone knows whether it will be interesting,** so a 0.05 percent error appears in only 1 percent of its occurrences, about one in 200,000 requests, which is effectively never at moderate traffic. Options: **tail-based sampling,** where every span is sent to a collector tier that buffers complete traces for a few seconds and then decides to keep all traces with errors or high latency plus a small random fraction of normal ones. It catches the rare cases, at the cost of shipping and buffering 100 percent of spans to the collectors and making the collector tier stateful (all spans of a trace must reach the same collector, typically by trace ID load balancing). **Rule-based head sampling,** with higher rates for low-volume, high-value paths (100 percent of bookings, 0.1 percent of tracking reads), is cheaper and catches problems on paths you anticipated. **Exemplars and logs:** every error log line carries a trace ID, and services retain a short in-memory buffer of recent spans that can be flushed when an error occurs. In practice, sample by path value, keep all errors via tail sampling where budget allows, and **connect metrics, logs, and traces through trace IDs** so an anomaly in a metric leads to a concrete example.

**Covered in:** Chapters 64, 65.

### Q89. The label that took down the metrics system

**Question.** An engineer adds `tracking_code` as a label on the `api_request_duration` histogram to debug one customer. The Prometheus server runs out of memory within a day. Explain, and give the right way to get per-shipment visibility.

**Answer.** **Each unique combination of label values is a separate time series,** and a histogram multiplies that by its bucket count. With 10 million active tracking codes, 12 buckets, and a few other labels (endpoint, status code), the series count goes from thousands to hundreds of millions, each with its own memory for the head block and index, and Prometheus's memory scales with active series. This is **cardinality explosion,** and a time-series database cannot absorb unbounded identifiers. The rule: **metric labels must have bounded, small value sets** (endpoint, status class, region, customer tier), and per-entity detail belongs in signals designed for high cardinality. **Logs and traces** carry the tracking code as a field (structured logging, span attributes), are queryable by it, and are sampled or retained for a limited period. **Exemplars** attach a trace ID to a histogram bucket observation, linking an aggregate spike to a concrete request without adding cardinality. For per-customer metrics where needed, aggregate by customer **only for a bounded set** (the top hundred customers, others grouped as `other`). Also enforce it: series limits per scrape target, cardinality monitoring, and review of new metrics, because the next engineer will try the same thing.

**Covered in:** Chapters 64, 65.

### Q90. Alerting on error budget burn rate

**Question.** The tracking API has a 99.9 percent availability SLO over 30 days. Explain multi-window burn-rate alerting and why it beats "alert if the error rate exceeds 1 percent for five minutes".

**Answer.** A 99.9 percent SLO over 30 days gives an **error budget** of 0.1 percent of requests. **Burn rate** is how fast you are consuming it: a burn rate of 1 uses exactly the budget over 30 days; a burn rate of 14.4 uses 2 percent of the monthly budget in one hour. The Google SRE Workbook recommends alerting on burn rate, with paging for fast burns (for example, 14.4 times over 1 hour, which consumes 2 percent of the budget, and 6 times over 6 hours, which consumes 5 percent) and tickets for slow burns (for example, 1 times over 3 days, consuming 10 percent). **Each alert requires a short window to agree as well** (5 minutes for the 1-hour alert, 30 minutes for the 6-hour one), so the alert stops firing soon after the problem stops rather than staying red for an hour. Compared with a static threshold: "1 percent for 5 minutes" is a 10 times burn rate that pages for brief blips (alert fatigue) while missing a sustained 0.5 percent error rate, which never crosses the threshold yet exhausts the monthly budget in six days. **Burn-rate alerts measure what the users and the SLO actually care about,** the cumulative unreliability, and scale urgency to how quickly it is accumulating.

**Covered in:** Chapters 10, 64.

### Q91. How much capacity for losing a region

**Question.** Global peak traffic is P. The platform runs active-active in three regions and must survive the loss of any one region at peak without degradation. How much capacity is needed in total, and how does the answer change with two or five regions?

**Answer.** If one region is lost, the remaining regions must carry the full peak. **With three regions, two must carry P, so each region needs P/2, and total provisioned capacity is 1.5P,** 50 percent above peak. With **two regions,** the survivor must carry all of P, so each needs P and the total is 2P (100 percent overhead). With **five regions,** four carry P, so each needs P/4 and the total is 1.25P. In general, N regions need N/(N minus 1) times P. That is the arithmetic argument for more, smaller failure domains. Then the corrections that make the real number higher: **traffic is not evenly distributed** (regions serve different populations and peak at different times; the binding case is losing the largest region at its peak); **failover is not instant capacity** (autoscaling lags, caches in the receiving region are cold for the failed region's users, so their hit rate is lower and database load rises); **headroom for growth** between capacity reviews; and **within-region redundancy** (losing an availability zone inside a surviving region during the failover). Present it as a formula plus explicit margins, and note that pre-provisioned capacity can be smaller if you are willing to shed low-priority traffic during a region loss, which is often the economical answer.

**Covered in:** Chapters 10, 21, 75, 76.

### Q92. Sizing three years of tracking events

**Question.** The platform handles 10 million shipments per day, each producing about 30 tracking events of about 500 bytes. Events are kept for three years with replication factor 3. Estimate storage, and list what the estimate omits.

**Answer.** Raw daily volume: 10 million times 30 is 300 million events per day; times 500 bytes is **about 150 GB per day.** Over three years (about 1,095 days): **about 164 TB raw.** With three replicas: **about 490 TB.** Indexes on tracking code and timestamp typically add 20 to 50 percent of the base table size, so roughly **600 to 750 TB** of provisioned storage before headroom, and storage systems should not run above about 70 to 80 percent full, which pushes the provisioned figure toward a petabyte. What the estimate omits, and an interviewer will ask about: **compression** (event data with repeated fields compresses well, often by 3 to 5 times in columnar or compressed stores, which changes the answer more than any other factor); **growth** (if volume grows 40 percent a year, year three is about double year one, so size for the end of the period, not the start); **backups and snapshots** (another full copy at least, usually in cheaper storage); **Kafka retention** of the same events; and **tiering:** events older than 90 days are rarely read, so moving them to object storage in a columnar format cuts cost by an order of magnitude. The estimate's purpose is to show that **hot storage should hold months, not years,** and that the archive design is the real decision.

**Covered in:** Chapters 75, 77.

## 136.10 Case-Study Edge Cases

### Q93. URL shortener IDs: counters leak, hashes collide

**Question.** For a URL shortener, sequential counter-based IDs are enumerable and reveal business volume, and truncated hashes of the URL collide. Design an ID scheme that avoids both, at tens of thousands of creations per second across many instances.

**Answer.** Hash truncation is attractive because identical URLs map to the same code, but **seven Base62 characters of a hash give about 3.5 trillion values,** and by the birthday bound collisions become likely after a few million URLs, so every insert needs a collision check and a retry with a salt, which is a database read on the write path. Counters guarantee uniqueness, and **a raw counter is a public dashboard of your growth and an invitation to scrape every link in order.** The scheme that gets both properties: **unique numbers from range allocation,** where each instance leases a block of IDs (say 10,000 at a time) from a coordinator (a database sequence or a consensus store), so creation needs no coordination per request and a crashed instance merely wastes the rest of its block; then **pass each number through a keyed bijective permutation** over the ID space (a small Feistel network, or a format-preserving cipher) and encode the result in Base62. Because the permutation is a bijection, uniqueness is preserved and no collision check is needed; because it is keyed, consecutive numbers produce unrelated-looking codes, so neither volume nor order leaks. Custom aliases go through a separate uniqueness check. The remaining design choice is whether identical long URLs should share a code, which needs a separate index on the URL hash and is usually unnecessary.

**Covered in:** Chapters 20, 102.

### Q94. Message order in a group chat across regions

**Question.** In a WhatsApp-style group chat with members in several regions, members sometimes see messages in different orders, and members who were offline see gaps. How do you give each group a consistent order and gap-free delivery?

**Answer.** Client timestamps cannot order messages (clocks differ, and phones lie), and receipt order differs per member because messages travel different paths. **Give each conversation a single sequencer:** the server that owns the conversation (chosen by hashing the conversation ID) assigns a monotonically increasing sequence number to each message as it accepts it, and stores the message durably in the conversation's log before acknowledging the sender. Every member then renders messages in sequence order, so everyone sees the same order, and **gaps become detectable:** a client that has seen up to 41 and receives 44 knows to fetch 42 and 43. Offline members reconnect and request "everything after sequence 41", which the conversation log answers. This is causality by co-location (Question 7): ordering is per conversation, which is all users need, and conversations are spread across servers for scale. Members in other regions experience the cross-region latency to the sequencer on send; that is the price of one order. If the owning server fails, ownership moves with the log (replicated), and the new owner continues from the last durable sequence. End-to-end encryption does not change this, because sequence numbers are metadata the server assigns outside the encrypted payload.

**Covered in:** Chapters 18, 50, 103.

### Q95. Fan-out on write for an account with fifty million followers

**Question.** A news feed uses fan-out on write: each post is inserted into every follower's precomputed timeline. A celebrity with 50 million followers posts. What happens, and what is the standard hybrid design?

**Answer.** **One post becomes 50 million timeline writes.** At a sustained rate of, say, a million timeline inserts per second, it takes nearly a minute to deliver, during which followers see the post at wildly different times, and the fan-out queue delays every other user's posts behind it. Several celebrities posting at once saturates the fan-out tier, and most of those writes go to inactive users who will never read them. The hybrid, described in Twitter's published talks on timeline architecture: **fan-out on write for ordinary accounts, fan-out on read for very high-follower accounts.** Ordinary posts are pushed into followers' cached timelines; celebrity posts are not. When a user loads their timeline, the service reads their precomputed timeline and **merges in recent posts from the handful of high-follower accounts they follow,** fetched from those accounts' own post lists, which are hot and heavily cached. Refinements: skip fan-out to users inactive for weeks and rebuild their timelines on their next visit; set the threshold for "celebrity" by follower count and posting rate; and rank after merging. **The hybrid moves cost from a write amplified by followers to a read amplified by followed celebrities,** which is far smaller per user.

**Covered in:** Chapters 55, 105.

### Q96. Two riders, one driver

**Question.** A ride-sharing service receives location updates from a million active drivers every four seconds and matches riders to nearby drivers. Two riders' requests are matched to the same driver simultaneously. Explain the scale problem and the matching conflict.

**Answer.** A million drivers every four seconds is **250,000 location writes per second,** each of which overwrites the previous position and is useful for only a few seconds. Writing that to a durable database with indexes is wasteful; the standard design keeps **current locations in memory, sharded by geographic cell,** using a hierarchical geospatial index (Uber open-sourced H3, a hexagonal grid), so "drivers near this point" queries the rider's cell and its neighbours on the shard owning that region, while the location stream is also written to Kafka for analytics and trip records. The matching conflict is a **write-skew-shaped race:** two matchers each read "driver D is available" and each offer D a trip. The fix is to make the claim atomic on one owner: **driver state lives with a single owner** (the shard owning the driver, or a per-driver record with conditional update), and a match is a compare-and-set from `AVAILABLE` to `OFFERED(trip)` that only one matcher can win; the loser selects the next candidate. Offers expire if the driver does not accept within seconds, returning D to `AVAILABLE`. Batching matches per cell over a short window (a second or two) also improves global efficiency, since matching riders and drivers together beats greedy first-come matching.

**Covered in:** Chapters 42, 51, 117.

### Q97. Operational transformation or CRDTs for collaborative editing

**Question.** For a real-time collaborative document editor, compare operational transformation (OT) and CRDTs. Why does a central server make OT practical?

**Answer.** Both solve the same problem: concurrent edits made against different versions of a document must converge to the same result on every replica while preserving each user's intent. **OT transforms operations against each other:** if Alice inserts at position 5 while Bob deletes position 2, Alice's insert is transformed to position 4 before applying it after Bob's. The transformation functions are notoriously hard to get right for every pair of operation types when there is no central ordering, and several published peer-to-peer OT algorithms were later shown to be incorrect. **A central server removes most of the difficulty:** it imposes a single order on operations, so each client only transforms its pending operations against the server's sequence, which is the approach of the Jupiter system and of Google Docs. **CRDTs give each character a unique, ordered identifier,** so concurrent inserts and deletes commute and converge without transformation and without a central server, which suits offline-first and peer-to-peer editing. Their costs have been metadata overhead (identifiers and tombstones per character), which modern implementations such as Yjs and Automerge have reduced substantially. Figma has written that it uses a server-authoritative design inspired by CRDTs for its object properties rather than OT. **Choose OT with a central server when you have one anyway; choose CRDTs when offline or peer-to-peer editing is a requirement.**

**Covered in:** Chapters 18, 126.

### Q98. A double charge from a flaky mobile network

**Question.** In a payment flow, a mobile app's checkout request times out on a train, the user taps "Pay" again, and the provider's webhook confirming the first payment arrives before the server's API response to either request. The user is charged twice. Trace the faults and fix the design.

**Answer.** Three things went wrong. **The retry created a new payment rather than resuming the first,** because the idempotency key was generated per tap rather than per checkout; the fix is to create the payment intent server-side when checkout begins, give the client its ID, and have every "Pay" tap, retry, or app restart confirm that same intent, so the provider sees one payment however many times the client tries. **The server's state machine was not ready for out-of-order events:** the webhook for payment 1 arrived while the server still considered it `PENDING`, and if the handler only accepts transitions it initiated, the webhook can be dropped or misapplied. Webhook and API-response handlers must both apply **idempotent, monotonic transitions** (`PENDING` to `SUCCEEDED`, never backwards), keyed by the provider's payment ID, so whichever arrives first wins and the second is a no-op. **There was no reconciliation:** a nightly or hourly job comparing the provider's records with internal records would have found two captured payments for one order and refunded one automatically. Additionally, disable the "Pay" button while a request is in flight, and on app restart, query the intent's status before offering to pay again. This is Stripe's published payment intent model in outline.

**Covered in:** Chapters 20, 59, 121.

### Q99. Silent corruption in distributed file storage

**Question.** A distributed file store keeps three replicas of every block. A disk returns corrupted data without reporting an error. How is this detected, and how does erasure coding change the economics of durability and repair?

**Answer.** **Replication protects against lost copies, not wrong ones;** a corrupted replica is served as confidently as a good one, and if repair copies it, the corruption spreads. Detection requires **end-to-end checksums:** each block (or each smaller chunk within it) is stored with a checksum computed at write time by the client; every read verifies it, and a mismatch causes the reader to use another replica and report the bad one for repair. Since rarely read data can rot unnoticed until every copy is bad, **background scrubbing** reads and verifies all data periodically. GFS and HDFS both checksum chunks and verify on read, and HDFS runs a periodic block scanner. **Erasure coding** stores data as k data fragments plus m parity fragments, any k of which reconstruct the original: Reed-Solomon (6, 3), the HDFS default policy, tolerates three lost fragments at 1.5 times storage, versus three-way replication's 3 times for tolerating two losses. The costs: **repair reads k fragments over the network** to rebuild one, so repair traffic is several times higher than copying a replica, and reads of a degraded block need reconstruction. That is why systems often keep recent, hot data replicated and move cold data to erasure coding, as Facebook described for its f4 warm blob storage.

**Covered in:** Chapters 12, 110.

### Q100. Why round-robin fails for LLM inference

**Question.** An LLM chat service streams responses to users over Server-Sent Events from a fleet of GPU inference servers. Round-robin load balancing produces long queues on some servers while others are idle. Why, and how should requests be routed?

**Answer.** Round-robin assumes requests cost roughly the same, and **LLM requests vary by orders of magnitude:** a long prompt with a long generated answer can occupy a GPU many times longer than a short exchange, and the output length is unknown when the request is routed. Each server also holds a limited **KV cache** in GPU memory for in-flight sequences; once full, new requests queue. So equal request counts mean very unequal load. Modern inference servers use **continuous batching** (introduced by the Orca system, used in vLLM and similar engines), adding and removing sequences from the running batch at each generation step, which makes a server's capacity depend on its current token load and memory, not its request count. Routing should therefore be **load-aware,** using signals the servers report: queue depth, KV-cache utilisation, and tokens in flight, sending each request to the least loaded server. It should also be **prefix-aware:** requests sharing a long prefix (a system prompt, or earlier turns of the same conversation) are cheaper on a server that already has that prefix cached, so routing a conversation to the same server, balanced against load, saves computation. Streaming over SSE makes each request a long-lived connection, so the gateway must track active streams rather than connections, and admission control must reject or queue at the edge with `Retry-After` when the fleet's token capacity is exhausted.

**Covered in:** Chapters 30, 62, 74, 129.

## 136.11 The Recurring Shapes of Advanced Answers

Read back over the hundred answers and the same few shapes appear repeatedly. Knowing them lets you reason about questions this chapter does not contain.

| Shape | What it says | Where it appeared |
|---|---|---|
| **The resource must enforce it** | A writer cannot know it is stale; the store must reject stale writes (fencing tokens, conditional writes, version checks) | Q11, Q14, Q15, Q43, Q96 |
| **A timeout is an unknown, not a failure** | Every remote side effect needs an idempotency key and a way to ask what happened | Q35, Q37, Q41, Q65, Q98 |
| **Co-locate what must be ordered** | Order per key, not globally; one owner per key gives order cheaply | Q7, Q8, Q19, Q94 |
| **Positions beat time guesses** | Use LSNs, versions, and sequence numbers instead of "wait five seconds" or wall-clock timestamps | Q1, Q3, Q4, Q6, Q40 |
| **Multiplication is the enemy** | Retries, fan-out, and hot keys turn small effects into large ones; budget and bound them | Q25, Q30, Q67, Q87, Q95 |
| **Correlated failure defeats redundancy** | Copies only help when failures are independent; changes, load, and config are correlated | Q17, Q47, Q76, Q77 |
| **Recovery is its own load test** | Cold caches, reconnect storms, and retry loops make recovery harder than steady state | Q21, Q48, Q70, Q71, Q85 |
| **Guarantees degrade silently** | Fallbacks to async, shrinking ISRs, and expiring certificates remove guarantees without errors | Q18, Q60, Q82 |
| **Consistency is chosen per operation** | Different data in the same system deserves different guarantees | Q9, Q10, Q23, Q86 |
| **Bounded everything** | Queues, buffers, label sets, retry counts, and hold times all need explicit limits | Q56, Q63, Q74, Q89 |

**If an answer you write does not name the interleaving, the fix, the cost of the fix, and where the fix stops working, it is not finished.** That four-part shape is what distinguishes the senior answer, and Chapter 137 applies it under interview conditions.

---

**Next chapter: Chapter 137, One Hundred FAANG-style Interview Questions.** The same material under interview conditions: full "design X" prompts with condensed answer outlines, and the follow-up probes interviewers use to find the edge of a candidate's understanding, each with what a strong answer contains.
