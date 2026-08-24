# Chapter 53: Kafka

## 53.1 Problem Statement

The tracking platform emits scan events: 400,000 per second at peak, consumed by six systems. Notifications, the customer-facing tracking page, the analytics warehouse, fraud detection, the carrier reconciliation job, and a machine learning feature pipeline.

It started as direct HTTP calls from the scanning service to each consumer. That failed for obvious reasons, so a message queue was added. The queue is now the problem.

**Adding a seventh consumer requires changing the producer,** because each consumer needs its own queue and the producer must publish to each one.

**When the analytics warehouse is down for maintenance, its queue grows to 90 gigabytes** and the broker runs out of disk, taking down the queues for every other consumer with it.

**A bug in the notification consumer corrupted a day of state,** and there is no way to reprocess. The messages were acknowledged and deleted. The only recovery is a database export and a hand-written repair script.

**Message order is not preserved.** A shipment's `DELIVERED` event is processed before its `OUT_FOR_DELIVERY` event because two consumer threads picked them up concurrently, and the tracking page shows a parcel going backwards.

**And throughput caps at about 30,000 messages per second,** because every message is tracked individually by the broker, acknowledged individually, and deleted individually.

Every one of these follows from one design decision: **the queue treats a message as a thing to be delivered and destroyed.** Kafka treats it as a record appended to a log that stays there, and almost everything different follows from that.

## 53.2 Why This Problem Exists

**A queue's model is delivery.** A message exists to be consumed and removed, so consumers compete for messages, only one gets each, and once acknowledged it is gone. That model fits work distribution and fits event distribution badly.

**Per-message bookkeeping is expensive.** Tracking delivery state for each of 400,000 messages per second, individually, is where the throughput ceiling comes from.

**One consumer's failure becomes everyone's problem** when consumers share broker resources and a stalled consumer's backlog is the broker's memory or disk.

**Deleting on acknowledgement destroys the ability to recover from bugs,** because the input that produced the bad state no longer exists.

**And ordering is incompatible with parallel delivery** unless something guarantees that related messages go to the same consumer in sequence.

## 53.3 Real World Analogy

A ship's logbook, versus a stack of message slips on a spike.

**The message slip model.** Each instruction is written on a slip and handed to whoever is free. They act on it and bin it. Fast for distributing work, and the instruction is gone afterward, so if someone acts on it wrongly there is nothing to consult. Two people working from the spike can act out of order.

**The logbook model.** Every event is written in order, in a bound book, and the book is kept. Nobody removes entries.

**Anyone can read the book,** and each reader keeps their own bookmark. The navigator has read to page 400, the engineer to page 380, and neither affects the other. **Adding a new reader requires nothing from the writer**, which is the property Section 53.1's producer lacked.

**A reader who was away comes back and reads on from their bookmark.** No entries were lost while they were absent, because entries are not consumed by reading.

**And a reader who realises they misread yesterday can move their bookmark back and reread.** That is the recovery that a binned slip makes impossible.

**Order is preserved within one book.** For volume you keep several books, split by subject, and each book is individually ordered even though there is no single order across all of them. That is partitioning, and it is where Kafka's ordering guarantee begins and ends.

## 53.4 Simple Explanation

**Kafka is a distributed, partitioned, replicated, append-only log that retains records for a configured time regardless of whether they have been consumed.**

```
QUEUE                              LOG (Kafka)
producer -> [msg][msg][msg]        producer appends ->
                  |                  [0][1][2][3][4][5][6][7][8]
            consumer takes one                  ^        ^     ^
            and it is DELETED                   |        |     |
                                          consumer A   B    C
Consumers COMPETE.                        each with its OWN offset
Message is gone after ack.
                                    Nothing is deleted on read.
                                    Retention is by TIME or SIZE.
```

**The four structural ideas:**

| Concept | What it is |
|---|---|
| **Topic** | A named log, split into partitions |
| **Partition** | An ordered, append-only sequence. **The unit of ordering and parallelism** |
| **Offset** | A record's position in a partition. Consumers track their own |
| **Consumer group** | A set of consumers sharing the work; each partition goes to exactly one member |

**The guarantee, stated precisely, because people get it wrong:**

```
Kafka guarantees ORDER WITHIN A PARTITION. Not within a topic.

Records with the same key go to the same partition, so:
  all events for shipment 9f31 are ordered relative to each other
  events for 9f31 and 44b1 have NO defined order between them

If you need global ordering, you need one partition, which means
one consumer, which means no parallelism. That trade is the design.
```

**Why the throughput is different in kind:**

```
Sequential disk writes:      no random I/O, append only
Zero-copy reads:             sendfile() from page cache to socket,
                             never through application memory
Batching:                    thousands of records per network round trip
Per-partition bookkeeping:   the broker tracks one offset per consumer
                             group per partition, NOT per message

That last one is the big one. 400,000 messages/s with per-message
delivery state is expensive. With per-partition offsets, the broker
tracks a few dozen numbers.
```

## 53.5 Technical Deep Dive

### 53.5.1 Partitions: the decision that shapes everything

```
Topic "shipment-events", 12 partitions

partition 0: [0][1][2][3][4][5] ...        ordered
partition 1: [0][1][2][3] ...              ordered
...
partition 11: [0][1][2][3][4][5][6] ...    ordered

No ordering ACROSS partitions.

Which partition?
  key present -> hash(key) % numPartitions     <- deterministic
  key absent  -> sticky round robin            <- batching-friendly
```

**Choosing the key is the most consequential decision:**

| Key | Ordering guaranteed for | Risk |
|---|---|---|
| `shipment_id` | One shipment's events | Good cardinality, even spread |
| `customer_id` | One customer's events | Skew if a customer is huge |
| `depot_id` | One depot's events | **Severe skew.** LHR is 31 percent |
| none | Nothing | Best spread, no ordering |

Section 53.1's out-of-order delivery is fixed by keying on `shipment_id`: every event for that parcel lands in one partition and is consumed in order by one consumer.

**Partition count is nearly permanent.** Increasing it changes `hash(key) % n` for existing keys, so a key that was in partition 3 may map to partition 7, and **ordering breaks across the change**: old events for a shipment are in one partition and new ones in another.

```
Sizing rule:
  target throughput / per-partition throughput = minimum partitions
  and: max consumers in a group = partition count

  400,000 msg/s, ~10 MB/s per partition, 1 KB messages
    -> 400 MB/s / 10 MB/s = 40 partitions minimum
    -> round up for headroom and future consumers: 60

Costs of too many:
  more open file handles and memory per broker
  longer leader election on broker failure
  more end-to-end latency (more batches, each less full)
```

**Over-provision moderately, because increasing later breaks key ordering.**

### 53.5.2 Replication and the in-sync replica set

Each partition has one leader and several followers. Chapter 44's model, applied per partition.

```
Topic with replication.factor = 3, partition 4:

  broker 1: LEADER      <- all reads and writes for this partition
  broker 2: follower    \
  broker 3: follower    /  fetch from the leader continuously

ISR (in-sync replicas) = replicas caught up within replica.lag.time.max.ms
A follower falling behind is REMOVED from the ISR.
Only an ISR member may be elected leader.
```

**The producer's `acks` setting is where durability is actually decided:**

| `acks` | Waits for | Loss on leader failure |
|---|---|---|
| `0` | Nothing | Anything in flight. Fire and forget |
| `1` | Leader's local write | **Records not yet replicated** |
| `all` | Every in-sync replica | **None**, if `min.insync.replicas` >= 2 |

```
acks=all ALONE IS NOT ENOUGH.

If the ISR has shrunk to just the leader, then "all in-sync
replicas" means one replica, and acks=all provides no redundancy.

You need BOTH:
  acks=all
  min.insync.replicas=2      <- refuse writes if fewer than 2 in ISR

Together: every acknowledged record is on at least 2 brokers.
Without the second, a degraded cluster silently loses durability.
```

**And `unclean.leader.election.enable` must be false.** When true, a partition with no surviving ISR member elects an out-of-sync replica, which silently discards committed records in exchange for availability. That trade is almost never the right one for an event log.

### 53.5.3 Consumer groups and rebalancing

```
Topic: 12 partitions.  Consumer group "notifications" with 4 members.

  consumer A -> partitions 0,1,2
  consumer B -> partitions 3,4,5
  consumer C -> partitions 6,7,8
  consumer D -> partitions 9,10,11

Add a fifth consumer -> REBALANCE, partitions redistributed
Consumer C dies       -> REBALANCE, its partitions reassigned

More consumers than partitions -> the extras sit IDLE.
```

**Different groups are independent**, which is Section 53.1's first problem solved. The analytics group being 90 gigabytes behind does not affect the notification group at all, because each group has its own offsets and the data is on disk either way.

**Rebalancing is the main operational pain.** With the default eager protocol, **every consumer stops** during a rebalance:

```
Consumer misses a heartbeat
  -> group coordinator triggers a rebalance
  -> ALL consumers stop, revoke their partitions
  -> partitions reassigned
  -> consumers resume

A slow consumer whose processing exceeds max.poll.interval.ms is
kicked out, triggering a rebalance, which slows everyone, which
causes more timeouts. A rebalance storm.
```

```java
// The settings that prevent rebalance storms.
props.put("partition.assignment.strategy",
    "org.apache.kafka.clients.consumer.CooperativeStickyAssignor");
    // Cooperative: only the moving partitions are revoked.
    // Consumers keep processing their other partitions throughout.

props.put("max.poll.interval.ms", "300000");   // must EXCEED your
                                                // worst-case batch processing
props.put("max.poll.records", "100");           // bound the batch so the
                                                // above is achievable
props.put("session.timeout.ms", "45000");
props.put("heartbeat.interval.ms", "3000");     // heartbeats are on a
                                                // background thread
props.put("group.instance.id", "notif-consumer-3");   // static membership:
                                                // a restart within the timeout
                                                // does NOT trigger a rebalance
```

**`group.instance.id` is worth knowing.** Static membership means a rolling deploy does not cause a rebalance per instance, which turns a deployment from a throughput event into a non-event.

### 53.5.4 Delivery semantics, precisely

```
AT MOST ONCE
  commit the offset BEFORE processing
  crash after commit, before processing -> record LOST

AT LEAST ONCE                                    <- the default, and correct
  commit the offset AFTER processing
  crash after processing, before commit -> record REPROCESSED

EXACTLY ONCE
  Kafka transactions: consume, process, and produce atomically
  WITHIN KAFKA. Does not extend to your database.
```

```java
// At-least-once done properly: process, then commit.
// Combined with idempotent processing, this is effectively-once.
while (true) {
    ConsumerRecords<String, Event> records = consumer.poll(Duration.ofMillis(500));
    for (ConsumerRecord<String, Event> r : records) {
        // MUST be idempotent: this record may arrive twice (Chapter 20).
        processor.handle(r.key(), r.value());
    }
    consumer.commitSync();     // after processing, never before
}
```

**Kafka's exactly-once is real and narrower than it sounds:**

```java
// Atomic across Kafka partitions and the consumer's own offsets.
producer.initTransactions();
producer.beginTransaction();
producer.send(new ProducerRecord<>("enriched", key, enriched));
producer.sendOffsetsToTransaction(offsets, consumerGroupMetadata);
producer.commitTransaction();
// Reader must set isolation.level=read_committed to skip aborted records.
```

That is atomic for Kafka-to-Kafka. **It does not include your database**, so a consumer writing to Postgres still needs idempotency, and a producer writing to Postgres still needs Chapter 52's outbox pattern.

**Idempotent producers should always be on:**

```java
props.put("enable.idempotence", "true");   // default since 3.0
// Sequence numbers per producer per partition let the broker discard
// duplicates caused by producer retries. Free, and prevents a real bug.
```

### 53.5.5 Retention, compaction, and reprocessing

**The property Section 53.1's queue lacked.** Records stay for a configured period regardless of consumption.

```
retention.ms = 604800000        # 7 days
retention.bytes = -1            # no size limit

Consequences:
  - a consumer down for 3 days catches up on return
  - a bug can be fixed and the last 7 days REPROCESSED
  - a new consumer can start from the beginning
  - the log is a source of truth for its retention window
```

```bash
# Reprocessing after a bug fix. This is the capability that a queue
# cannot offer, and the reason Section 53.1's incident was unrecoverable.
kafka-consumer-groups.sh --bootstrap-server broker:9092 \
  --group notifications --reset-offsets --to-datetime 2026-08-11T00:00:00.000 \
  --topic shipment-events --execute
```

**Log compaction** is the other retention mode, and it changes what a topic is:

```
cleanup.policy = compact

Retains the LATEST record per key, forever. Older records for the
same key are removed in the background.

  key=9f31 -> [PENDING][IN_TRANSIT][DELIVERED]
  after compaction:              [DELIVERED]

The topic becomes a durable, replayable snapshot of current state
per key. A new consumer reads it and reconstructs the full state.
```

Compacted topics are how Kafka stores consumer offsets internally, and how change data capture streams work: replay the topic and you have the current state of every row.

**A tombstone**, a record with a null value, marks a key for deletion during compaction, which is how a key is removed from a compacted topic.

### 53.5.6 Producer configuration that matters

```java
Properties props = new Properties();

// Durability
props.put("acks", "all");                   // with min.insync.replicas=2
props.put("enable.idempotence", "true");    // no duplicates from retries
props.put("retries", Integer.MAX_VALUE);    // safe with idempotence on
props.put("max.in.flight.requests.per.connection", "5");  // 5 is safe WITH
                                            // idempotence; without it,
                                            // >1 can REORDER on retry

// Throughput: batching is where the performance comes from
props.put("linger.ms", "10");               // wait up to 10 ms to fill a batch
props.put("batch.size", "65536");           // 64 KB
props.put("compression.type", "zstd");      // large win; broker stores compressed

// Bound the caller
props.put("delivery.timeout.ms", "120000");
props.put("max.block.ms", "5000");          // do not block a request thread forever
```

**`linger.ms` is the throughput dial most people leave at zero.** Waiting 10 milliseconds to fill a batch can multiply throughput several times, at the cost of 10 milliseconds of latency. For an event stream that is almost always the right trade.

**And `max.in.flight.requests.per.connection` above 1 without idempotence enabled can reorder records on retry**, which silently breaks the ordering guarantee people rely on.

## 53.6 Architecture Diagram

```mermaid
graph TB
    P1[Producer] -->|"key=shipment_id<br/>-> hash -> partition"| T

    subgraph T["Topic: shipment-events, 12 partitions, RF=3"]
        PA[Partition 0<br/>leader: broker1<br/>ISR: b1,b2,b3]
        PB[Partition 1<br/>leader: broker2<br/>ISR: b2,b3,b1]
        PC[... 10 more ...]
    end

    T --> G1[Group: notifications<br/>own offsets]
    T --> G2[Group: analytics<br/>own offsets<br/>90 GB behind: NOBODY CARES]
    T --> G3[Group: fraud<br/>own offsets]

    R[Retention 7 days:<br/>nothing deleted on read<br/>-> reprocess after a bug<br/>-> new consumers start anywhere] -.-> T
```

```
  producer, key = shipment_id
        |
   hash(key) % 12 -> partition   (ordering guaranteed WITHIN a partition)
        |
  +-----+-------------------------------------------+
  | TOPIC: 12 partitions, replication factor 3       |
  |                                                  |
  |  p0 [0][1][2][3][4][5]...  leader b1, ISR b1,b2,b3
  |  p1 [0][1][2][3]...        leader b2, ISR b2,b3,b1
  |  ...                                             |
  |  acks=all + min.insync.replicas=2                |
  |    -> every acked record is on >= 2 brokers      |
  +--------------------------------------------------+
        |            |             |
   group:        group:        group:
   notifications  analytics     fraud
   offset 8,441   offset 12     offset 8,440
                  (90 GB behind, and it affects NOBODY:
                   each group has its own offsets and the
                   data is on disk regardless)

  Retention 7 days -> reprocess after a bug; add a consumer
  with no producer change. Both impossible with a queue.
```

## 53.7 Request Flow

```mermaid
sequenceDiagram
    participant P as Producer
    participant L as Partition leader (b1)
    participant F1 as Follower (b2)
    participant F2 as Follower (b3)
    participant C as Consumer group

    P->>P: key=9f31 -> hash -> partition 4
    P->>P: accumulate into a batch (linger.ms=10)
    P->>L: produce batch (acks=all, compressed)
    L->>L: append to the log segment (sequential write)
    F1->>L: fetch
    F2->>L: fetch
    F1-->>L: replicated to offset 8442
    Note over L: min.insync.replicas=2 satisfied
    L-->>P: acked, offsets 8440-8442

    C->>L: fetch from offset 8440
    L-->>C: records (zero-copy from page cache)
    C->>C: process (MUST be idempotent)
    C->>L: commit offset 8443
    Note over C,L: commit AFTER processing = at-least-once.<br/>Crash before commit -> reprocessed, which is<br/>harmless because processing is idempotent.
```

1. **The key determines the partition,** which is what preserves per-shipment ordering.
2. **Records are batched and compressed** before the network call, which is where throughput comes from.
3. **The leader appends sequentially,** with no random I/O.
4. **The acknowledgement waits for the in-sync replicas,** so durability is real if `min.insync.replicas` is set.
5. **Consumers fetch with zero copy,** straight from the page cache to the socket.
6. **The offset is committed after processing,** giving at-least-once, made safe by idempotency.

## 53.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Partition | Ordering and parallelism unit | Too few, capping consumers; too many, overhead | Size from throughput; over-provision moderately |
| Message key | Determines partition | Skewed key, so a hot partition | Choose for cardinality and even spread |
| Partition count | Fixed in practice | Increasing breaks key ordering | Set generously up front |
| ISR | Replicas eligible for leadership | Shrinks to one, so `acks=all` means nothing | `min.insync.replicas=2` |
| `acks` | Durability level | `1`, so unreplicated records are lost | `all` plus `min.insync.replicas` |
| Unclean leader election | Availability during total ISR loss | Enabled, so committed records vanish | Keep it disabled |
| Consumer group | Independent consumption | Shared across teams, so rebalances collide | One group per logical consumer |
| Rebalance protocol | Redistributes partitions | Eager protocol stops everyone | Cooperative sticky assignor |
| `max.poll.interval.ms` | Liveness bound for a consumer | Shorter than processing time, so eviction storms | Exceed worst-case batch time; bound the batch |
| Offset commit | Progress tracking | Committed before processing, so records are lost | Commit after processing |
| Retention | How long records live | Too short to reprocess or catch up | Days, sized to your recovery needs |
| Compaction | Latest value per key | Applied to an event log by mistake | Use only for state topics |
| Idempotent producer | Removes retry duplicates | Disabled, and in-flight > 1 reorders | Enable it; it is free |

## 53.9 Production Example

**LinkedIn built Kafka** to replace exactly Section 53.1's architecture: point-to-point pipelines between systems that had to be modified whenever a consumer was added. The founding insight, articulated in Jay Kreps's writing on the log, is that a durable ordered log is the right integration primitive because it decouples producers from consumers in time as well as in space.

**Uber runs trillions of messages per day** through Kafka for trip events, and their published material is useful on two specific points: consumer lag as the primary operational signal, and the value of a dead letter topic rather than blocking the partition on a poison message.

**Netflix uses it as the backbone of their data pipeline,** with the same shape as Section 53.1's fix: one event stream, many independent consumer groups, none affecting the others.

**Kafka Connect and Debezium** make the change data capture pipeline from Chapters 34 and 52 a configuration exercise rather than a codebase, streaming database changes into compacted topics that downstream systems replay.

**And the compacted topic as a state store** is worth noting because it is used inside Kafka itself: consumer offsets live in a compacted topic called `__consumer_offsets`, which means Kafka's own coordination is built on the primitive it provides.

## 53.10 Advantages

- **Consumers are fully independent.** Adding one requires no producer change and affects nobody.
- **Records are retained after consumption,** so bugs can be fixed and history reprocessed.
- **Very high throughput** from sequential I/O, batching, zero copy, and per-partition bookkeeping.
- **Ordering within a partition** gives per-entity ordering with parallelism across entities.
- **Durability is configurable and real,** with `acks=all` plus `min.insync.replicas`.
- **A slow consumer affects only itself,** since backlog is disk rather than broker memory.
- **Compacted topics give durable, replayable state per key.**
- **A large ecosystem:** Connect, Streams, Debezium, schema registries.

## 53.11 Limitations

- **No ordering across partitions,** and global ordering means one partition and no parallelism.
- **Partition count is effectively fixed,** since increasing it breaks key ordering.
- **No per-message acknowledgement,** so one poison message can block a partition.
- **Not a task queue.** Per-message retry, delays, and priorities are awkward or absent.
- **Rebalances are disruptive** without cooperative assignment and static membership.
- **Exactly-once is Kafka-internal only,** and does not extend to your database.
- **Operationally heavy:** brokers, coordination, storage, monitoring, and now KRaft or ZooKeeper.
- **Storage cost grows with retention,** since everything is kept.

## 53.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Log over queue | Independent consumers; replay; throughput | No per-message ack; ordering only per partition | Section 53.1's coupling and unrecoverable bugs |
| More partitions | More parallelism and throughput | Overhead; longer elections; ordering fixed at creation | A consumer count ceiling |
| Keyed messages | Per-entity ordering | Skew if the key is uneven | No ordering guarantee at all |
| `acks=all` + min ISR | No loss of acknowledged records | Higher latency; writes fail if the ISR shrinks | Silent loss on leader failure |
| Longer retention | Replay and recovery | Storage cost | No recovery from consumer bugs |
| Compaction | Durable state per key | Loses history; only valid for state topics | Full history, larger topics |
| `linger.ms` > 0 | Multiplied throughput | Added latency equal to the linger | Small batches, far lower throughput |
| Kafka transactions | Atomic Kafka-to-Kafka | Latency, complexity; excludes your database | At-least-once plus idempotency, which is usually fine |
| Static membership | Deploys stop causing rebalances | Instance identity must be managed | A rebalance per instance per deploy |

The trade at the centre: **Kafka gives up per-message control to gain throughput, replay, and consumer independence.** If you need per-message retries, delays, and priorities, that is Chapter 54's RabbitMQ, and choosing wrongly between them is the most common mistake in this area.

## 53.13 Common Mistakes

- **Expecting topic-wide ordering.** The guarantee is per partition only.
- **Wrong partition key,** producing skew or losing the ordering you needed.
- **Too few partitions,** capping consumer parallelism permanently.
- **Increasing partitions on a keyed topic,** silently breaking ordering.
- **`acks=all` without `min.insync.replicas=2`,** which provides no redundancy when the ISR shrinks.
- **Unclean leader election enabled,** silently discarding committed records.
- **Committing offsets before processing,** which loses records on crash.
- **Assuming Kafka's exactly-once covers your database.** It does not.
- **`max.poll.interval.ms` shorter than processing time,** causing rebalance storms.
- **No dead letter topic,** so one poison message blocks a partition forever.
- **`linger.ms=0`,** leaving most of the available throughput unused.
- **Using it as a task queue,** where per-message retry and priority are needed.
- **Not monitoring consumer lag,** which is the single most important metric.

## 53.14 Interview Questions

1. How does a log differ from a queue, and what does that difference buy?
2. What exactly does Kafka guarantee about ordering?
3. How is the partition for a record chosen, and why does the key matter?
4. Why is `acks=all` insufficient on its own?
5. Explain consumer groups and rebalancing. What makes rebalances painful?
6. Compare at-most-once, at-least-once, and exactly-once here. Which do you use?
7. What does Kafka's exactly-once cover, and what does it not?
8. What is log compaction and when would you use it?
9. Why is increasing the partition count problematic?
10. When would you use RabbitMQ instead?
11. What is the single most important metric to monitor and why?

## 53.15 Production Best Practices

- **Key by the entity whose ordering you need,** checking the distribution for skew.
- **Over-provision partitions,** since increasing later breaks ordering.
- **`acks=all` with `min.insync.replicas=2` and replication factor 3.**
- **Keep unclean leader election disabled.**
- **Enable idempotent producers** and keep in-flight requests bounded.
- **Set `linger.ms` to 5 to 20 milliseconds** and enable compression.
- **Commit offsets after processing,** and make processing idempotent.
- **Use the cooperative sticky assignor and static membership.**
- **Set `max.poll.interval.ms` above your worst-case batch time,** and bound `max.poll.records` so that is achievable.
- **Route poison messages to a dead letter topic** rather than blocking the partition.
- **Alert on consumer lag per group per partition,** in both records and time.
- **Set retention from your recovery requirements,** not from disk convenience.
- **Use a schema registry** so producer changes cannot break consumers.
- **Rehearse a reprocess,** so resetting offsets is a known procedure rather than an experiment.

## 53.16 Summary

Kafka is a distributed, partitioned, replicated, append-only log, and almost everything that distinguishes it from a message queue follows from one decision: **reading does not consume.** Records stay for their retention period whether or not anyone has read them, and each consumer group tracks its own position independently.

That single change fixes every problem in Section 53.1. Adding a consumer requires nothing from the producer, because a new group simply starts reading from wherever it likes. A consumer that is down for three days catches up on return rather than causing a broker to fill. A bug that corrupted a day of state is recoverable, because the input that produced it is still there and offsets can be reset. And throughput is different in kind, because the broker tracks one offset per group per partition instead of delivery state for every individual message.

The guarantee to state precisely, because it is the most commonly misremembered thing about Kafka: **ordering holds within a partition, never across a topic.** Records with the same key land in the same partition and are therefore ordered relative to each other, which is why keying on the entity whose sequence matters, `shipment_id` rather than `depot_id`, is the fix for out-of-order processing. Global ordering requires a single partition, which means a single consumer and no parallelism, and that trade is the whole design rather than a limitation to be worked around.

Two configuration facts deserve to be remembered exactly. **`acks=all` alone does not give you durability**, because if the in-sync replica set has shrunk to just the leader then "all in-sync replicas" is one replica; it must be paired with `min.insync.replicas=2` so writes are refused rather than silently unreplicated. And **Kafka's exactly-once is Kafka-internal**: it makes consume-process-produce atomic across Kafka partitions and offsets, and it stops at the boundary of your database, so a consumer writing to Postgres still needs idempotency and a producer writing from Postgres still needs Chapter 52's outbox.

Finally, the choice against Chapter 54's RabbitMQ, since the two get compared constantly. **Kafka gives up per-message control to buy throughput, replay, and consumer independence.** There is no per-message acknowledgement, no per-message delay, no priority, and a poison message blocks its partition unless you route it to a dead letter topic. If you need those, you want a broker. If you need many independent consumers reading a high-volume stream that you may want to replay, you want a log, and the fact that the log is also a durable record of what happened is frequently worth more than the messaging.

## 53.17 Quick Revision Notes

- **A log, not a queue. Reading does not consume.** Retention is by time or size.
- **Consumer groups are independent,** each with its own offsets. Add a consumer without touching the producer.
- **Ordering is PER PARTITION only.** Key by the entity whose order matters.
- **Partition count caps consumer parallelism** and is effectively permanent: increasing it breaks key ordering.
- **`acks=all` + `min.insync.replicas=2` + RF 3.** `acks=all` alone is not durability.
- **Keep unclean leader election disabled,** or committed records can vanish.
- **Commit offsets AFTER processing** = at-least-once. Combine with idempotency.
- **Kafka's exactly-once is Kafka-to-Kafka only.** Not your database.
- **Enable idempotent producers.** In-flight > 1 without it reorders on retry.
- **`linger.ms` 5 to 20 ms plus compression** is where throughput comes from.
- **Cooperative sticky assignor + static membership** to avoid rebalance storms.
- **`max.poll.interval.ms` must exceed worst-case batch processing;** bound `max.poll.records`.
- **Compaction keeps the latest value per key:** a durable, replayable state snapshot.
- **Consumer lag is the metric.** Alert on it in records and in time.
- **Not a task queue.** No per-message ack, delay, or priority. That is RabbitMQ.

## 53.18 Mini Quiz

1. What does Kafka guarantee about ordering, and what does it not?
2. Why is `acks=all` insufficient without `min.insync.replicas`?
3. Why does increasing the partition count break things?
4. What exactly does Kafka's exactly-once cover?
5. Why does one slow consumer group not affect the others?
6. What causes a rebalance storm and how do you prevent it?
7. When is RabbitMQ the better choice?

**Answers**

1. It guarantees that records within a single partition are delivered to a consumer in the exact order they were appended, identified by monotonically increasing offsets. It guarantees nothing about ordering across partitions of the same topic, so two records written a microsecond apart to different partitions may be processed in either order by different consumers. Since a record's partition is determined by hashing its key, all records sharing a key are ordered relative to each other, which is why keying by the entity whose sequence matters gives you per-entity ordering while still allowing parallel consumption across entities. Achieving a total order across an entire topic requires a single partition, which limits the topic to one consumer in each group and therefore eliminates parallelism entirely.

2. Because `acks=all` means "wait for all replicas currently in the in-sync replica set", and that set shrinks when followers fall behind. If two followers have lagged past the threshold and been removed, the ISR contains only the leader, so `acks=all` is satisfied by the leader alone and the acknowledged record exists on exactly one broker. Losing that broker loses the record, with no error at any point. Setting `min.insync.replicas` to two makes the broker reject produce requests when the ISR is smaller than two, so the producer receives an error rather than a false acknowledgement. The pair together give the actual guarantee people believe `acks=all` provides on its own: every acknowledged record exists on at least two brokers.

3. Because the partition for a keyed record is computed as the hash of the key modulo the partition count, so changing the count changes the destination for most existing keys. Records for a given shipment written before the change are in one partition and those written after are in another, and since ordering is only guaranteed within a partition, the events for that shipment are no longer ordered relative to each other. A consumer may process a later event before an earlier one, which silently breaks whatever invariant the keying was there to preserve. There is no migration that fixes this without reprocessing, which is why partition count should be set generously at topic creation and treated as permanent thereafter.

4. Atomicity across Kafka itself: a transaction can write to multiple partitions and topics and commit the consumer's input offsets, and either all of it becomes visible to readers using `read_committed` isolation or none of it does. That makes a consume-process-produce pipeline within Kafka genuinely exactly-once from the perspective of downstream Kafka consumers. It does not extend beyond Kafka, so if the processing step writes to a database, that write is not part of the transaction and can succeed while the Kafka commit fails or vice versa. Any consumer writing to external state therefore still needs idempotent processing, and any producer deriving records from a database still needs the outbox pattern from Chapter 52.

5. Because consumption does not remove data and each group's progress is tracked independently. A group that is far behind simply has a lower offset; the records it has not yet read are on disk in the same log segments that other groups have already passed, and they would be there regardless because retention is time-based rather than consumption-based. The broker holds one offset per group per partition, which is a few numbers, not a per-consumer copy of undelivered messages. This is precisely the difference from a queue, where an unconsumed backlog is state the broker must hold, so a stalled consumer consumes broker memory or disk and can exhaust resources shared with every other consumer.

6. A consumer taking longer than `max.poll.interval.ms` between calls to poll, which the group coordinator interprets as the consumer having failed, so it evicts it and triggers a rebalance. Under the default eager protocol every consumer in the group stops and revokes its partitions during that rebalance, which delays their processing, which makes them more likely to exceed the interval themselves, producing a cascade. The prevention is threefold: set `max.poll.interval.ms` comfortably above your worst-case time to process a full batch, bound `max.poll.records` so that worst case is actually achievable, and use the cooperative sticky assignor so that only the partitions genuinely being reassigned are revoked while everything else keeps processing. Static membership additionally stops routine restarts from triggering rebalances at all.

7. When you need per-message control rather than a stream. RabbitMQ acknowledges individual messages, so one failing message can be retried or dead-lettered without affecting anything else, whereas in Kafka a poison message blocks its partition until it is skipped or routed away. It supports per-message delays, priorities, and time-to-live, and it offers flexible routing through exchanges so a message can be directed by pattern rather than by partition hash. Those are the properties of a task queue: work items distributed to whichever worker is free, each independently retryable. Kafka's strengths, replay, retention, very high throughput, and many independent consumer groups, are the properties of an event stream, and choosing between the two is really a question of whether you are distributing work or distributing facts.

## 53.19 Hands-on Exercise

**Part 1: break ordering.** Produce shipment events with no key to a 12-partition topic and consume with 12 consumers. Count how often a `DELIVERED` event is processed before its predecessor. Add `shipment_id` as the key and confirm it goes to zero.

**Part 2: create a hot partition.** Key by `depot_id` with a realistic skewed distribution and measure per-partition throughput. Compare with keying by `shipment_id`.

**Part 3: lose acknowledged records.** With `acks=1`, produce continuously and kill the partition leader. Count acknowledged records missing after the new leader is elected. Set `acks=all` with `min.insync.replicas=2` and repeat.

**Part 4: defeat `acks=all`.** With `acks=all` and no `min.insync.replicas`, stop two of three brokers so the ISR shrinks to one, produce, then kill the leader. Count the losses.

**Part 5: cause a rebalance storm.** Set `max.poll.interval.ms` below your processing time and watch the group thrash. Fix it with the cooperative assignor, a bounded batch, and a longer interval.

**Part 6: reprocess after a bug.** Consume a day of events with a deliberately buggy processor. Fix it, reset the group's offsets by timestamp, and reprocess. Confirm the state is correct.

**Part 7: measure the batching effect.** Benchmark producer throughput at `linger.ms` of 0, 5, 20, and 100, with and without compression. Plot throughput against added latency.

**Part 8: use compaction.** Create a compacted topic keyed by shipment, write a full state history, force compaction, and confirm a new consumer reading from the beginning reconstructs current state without the full history.

## 53.20 Further Reading

- *The Log: What every software engineer should know about real-time data's unifying abstraction*, Jay Kreps. The best single explanation of why the log is the right primitive.
- *Kafka: a Distributed Messaging System for Log Processing*, Kreps et al., 2011. The original paper.
- *Kafka: The Definitive Guide*, Narkhede, Shapira and Palino, particularly the chapters on reliable delivery and internals.
- Confluent's documentation on exactly-once semantics, which is precise about the boundaries.
- Uber's engineering posts on Kafka at scale, especially on consumer lag and dead letter handling.
- Chapter 52 of this book for the outbox pattern that feeds Kafka, Chapter 54 for RabbitMQ and when to prefer it, Chapter 55 for pub/sub generally, Chapter 58 for event sourcing built on this primitive, and Chapter 131 for the consolidated comparison.

---

**Next chapter: Chapter 54, RabbitMQ.** The other answer: a broker that tracks every message individually, routes by pattern rather than by hash, and supports the per-message retries, delays, and priorities that a log deliberately does not.
