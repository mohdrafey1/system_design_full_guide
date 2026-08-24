# Chapter 54: RabbitMQ

## 54.1 Problem Statement

A different team at the same company runs label generation. A shipment is booked, a PDF label must be produced by a rendering service that takes between 200 milliseconds and 40 seconds depending on the carrier, and the result is emailed.

They put it on Kafka, because that is what the platform team runs. Six weeks in:

**One carrier's rendering service is down and its partition is blocked.** The consumer retries the same record, fails, retries again. Every other shipment assigned to that partition is stuck behind one message that cannot be processed. Twelve thousand labels are delayed by a single failing dependency.

**Retry with backoff is impossible without stopping the partition.** There is no way to say "try this one message again in 30 seconds" while continuing with the others, because the offset is a single position and moving past a record means abandoning it.

**Express shipments cannot jump the queue.** Everything is processed in offset order, and a next-day parcel sits behind 8,000 economy ones.

**Scaling is capped at the partition count.** Twelve partitions means at most twelve workers, and label rendering is slow and CPU-bound, so they want sixty.

**And a message that will never succeed has nowhere to go.** They wrote a manual offset-skipping script, which is now a production runbook step.

None of this is Kafka being bad. **It is a work queue implemented on an event log.** The requirements here are per-message acknowledgement, per-message retry with delay, priority, and worker counts independent of any partitioning, and RabbitMQ provides all four directly.

## 54.2 Why This Problem Exists

**Distributing work and distributing facts are different problems.** A fact is broadcast to everyone who cares and its order relative to other facts matters. A work item goes to exactly one worker, its order rarely matters, and it must be individually retryable.

**A log's position is a single number,** so acknowledging record 500 implicitly acknowledges everything before it. Per-message acknowledgement is structurally impossible.

**Slow, variable work does not fit a partitioned model,** because a partition is processed serially and one 40-second item blocks everything behind it.

**Retry needs somewhere to put the message meanwhile,** and a log has no concept of "come back to this later".

**And routing by hash is not routing by rule.** Work often needs to go to a specific worker pool based on its content, not on a hash of a key.

## 54.3 Real World Analogy

A restaurant kitchen's ticket rail, versus the logbook from Chapter 53.

**Tickets arrive and are hung on the rail.** Each is a job. Whichever chef is free takes the next one, cooks it, and **removes the ticket when the dish leaves**. The ticket is gone because the work is done.

**A ticket that cannot be completed is put back.** Missing ingredient, so it goes back on the rail to be attempted again shortly, or onto a separate hook for the manager to deal with. **The other tickets keep moving**, which is the property Section 54.1 lacked.

**Some tickets go on a priority hook.** A dish for a table that has been waiting is taken next, regardless of when its ticket arrived.

**Tickets are routed by station.** Grill tickets to the grill, pastry to pastry. The expeditor decides by reading the ticket, not by a fixed rotation. That is an exchange with routing rules.

**Add three more chefs and three more tickets get taken concurrently.** Nothing in the rail's design limits how many people can work from it.

**And nobody keeps the tickets.** Once the dish is served, the ticket is binned. If you want a record of what was cooked, that is a different book, kept for a different purpose.

## 54.4 Simple Explanation

**RabbitMQ is a message broker that tracks every message individually, routes messages to queues by rules, and delivers each message to exactly one consumer of a queue.**

```
KAFKA (Chapter 53)                  RABBITMQ
an append-only log                  a broker with queues

[0][1][2][3][4][5]                  producer -> EXCHANGE -> queue -> worker
      ^     ^                                       |
   consumer offsets                                 +--> queue -> worker

reading does not consume            acking REMOVES the message
ordering per partition              per-message ack, retry, delay, priority
consumers <= partitions             any number of consumers per queue
retained for replay                 gone once acked
```

**The routing model, which is RabbitMQ's distinctive feature:**

```
Producers never publish to a queue. They publish to an EXCHANGE
with a routing key, and the exchange decides which queues get it.

  direct   -> routing key must match the binding key exactly
  topic    -> pattern matching: "label.render.*", "shipment.#"
  fanout   -> every bound queue gets a copy
  headers  -> match on message headers instead of a routing key
```

```
                                +--> queue: label.render.dhl  -> workers
producer -> exchange (topic) ---+--> queue: label.render.ups  -> workers
   routing key:                 +--> queue: audit.all         -> audit
   "label.render.dhl"                (bound with "#")
```

**This decouples producer from topology.** The producer says what happened; bindings decide who receives it, and adding a consumer means adding a binding rather than changing the producer, which is the property Chapter 53 gets from consumer groups and RabbitMQ gets from exchanges.

**The four capabilities Section 54.1 needed:**

| Need | RabbitMQ mechanism |
|---|---|
| One failing message must not block others | Per-message ack and nack |
| Retry this one in 30 seconds | Dead letter exchange with a TTL, or a delay plugin |
| Express before economy | Priority queues |
| 60 workers | Any number of consumers per queue |

## 54.5 Technical Deep Dive

### 54.5.1 Acknowledgement, and where messages actually go

```
Message states:
  Ready         waiting in the queue
  Unacked       delivered to a consumer, outcome not yet known
  (removed)     acked, and gone

basic.ack     -> done, remove it
basic.nack (requeue=true)  -> put it back for redelivery
basic.nack (requeue=false) -> route to the dead letter exchange, or drop
basic.reject               -> same as nack for a single message
```

**The unacked state is the important one.** A message delivered but not acknowledged is held by the broker; if the consumer's connection drops, it is automatically requeued. **That is how per-message reliability works, and it is what a log's offset cannot express.**

```java
// Manual ack. Auto-ack means the broker considers it delivered the
// moment it hits the socket, so a crash mid-processing loses it.
channel.basicConsume(queue, false, (tag, delivery) -> {
    try {
        process(delivery.getBody());
        channel.basicAck(delivery.getEnvelope().getDeliveryTag(), false);
    } catch (TransientException e) {
        // requeue=true: try again. Beware infinite loops, see 54.5.2.
        channel.basicNack(delivery.getEnvelope().getDeliveryTag(), false, true);
    } catch (PermanentException e) {
        // requeue=false: send to the dead letter exchange. Does not block others.
        channel.basicNack(delivery.getEnvelope().getDeliveryTag(), false, false);
    }
}, tag -> {});
```

**Prefetch is the setting that determines throughput and fairness:**

```java
// Without this, RabbitMQ pushes as many messages as it can to each
// consumer. A fast consumer that grabbed 5,000 messages leaves the
// others idle, and a crash requeues all 5,000 at once.
channel.basicQos(20);      // at most 20 unacked per consumer

Guidance:
  slow work (seconds)     -> prefetch 1 to 5
  fast work (milliseconds)-> prefetch 100 to 500
  Too low: consumers idle between round trips.
  Too high: uneven distribution and large requeues on failure.
```

For Section 54.1's 40-second renders, prefetch 1 is correct: take one, finish it, take the next.

### 54.5.2 Retry and dead lettering, done properly

The naive approach is an infinite loop:

```
nack with requeue=true
  -> message goes back to the FRONT of the queue
  -> redelivered immediately
  -> fails again
  -> infinite hot loop, consuming CPU and blocking real work
```

**The correct pattern uses a dead letter exchange plus a TTL to build a delay:**

```java
// The retry queue: messages sit here for 30 seconds, then are
// dead-lettered BACK to the work queue. That is the delay mechanism.
Map<String, Object> retryArgs = Map.of(
    "x-message-ttl", 30_000,
    "x-dead-letter-exchange", "work.exchange",
    "x-dead-letter-routing-key", "label.render");
channel.queueDeclare("label.render.retry.30s", true, false, false, retryArgs);

// The work queue dead-letters to the retry exchange on rejection.
Map<String, Object> workArgs = Map.of(
    "x-dead-letter-exchange", "retry.exchange",
    "x-dead-letter-routing-key", "label.render.30s");
channel.queueDeclare("label.render", true, false, false, workArgs);
```

```
work queue -> nack(requeue=false) -> retry queue (TTL 30 s)
                                            |
                                     TTL expires
                                            |
                                     dead-lettered back to work queue

Exponential backoff: several retry queues with different TTLs.
  retry.5s -> retry.30s -> retry.300s -> dead letter queue (terminal)
```

**Bound the attempts, or a permanently failing message cycles forever:**

```java
// x-death headers record the dead-letter history. Count them and
// give up after a limit, or the retry loop never terminates.
List<Map<String, Object>> deaths =
    (List<Map<String, Object>>) props.getHeaders().get("x-death");
long attempts = deaths == null ? 0
    : (Long) deaths.get(0).get("count");

if (attempts >= 5) {
    publishTo("dlq.terminal", body, props);   // a human looks at this
    channel.basicAck(tag, false);
    return;
}
```

**The dead letter queue must be monitored.** An unmonitored DLQ is a place where problems go to be forgotten, and its depth is one of the most useful alerts in a messaging system.

### 54.5.3 Durability: four things that must all be true

A message survives a broker restart only if **every one** of these holds:

```
1. The queue is DURABLE          declared with durable=true
2. The message is PERSISTENT     delivery_mode=2
3. The producer got a CONFIRM    publisher confirms enabled
4. The consumer uses MANUAL ACK  auto-ack loses in-flight work

Miss any one and messages are lost, silently.
```

```java
// Publisher confirms: without these, basicPublish returns immediately
// and a broker crash loses the message with no error at the producer.
channel.confirmSelect();
channel.basicPublish(exchange, routingKey,
    MessageProperties.PERSISTENT_TEXT_PLAIN,     // delivery_mode = 2
    body);
if (!channel.waitForConfirms(5_000)) {
    throw new PublishFailedException("broker did not confirm");
}
```

**Persistent does not mean synchronously fsynced.** RabbitMQ writes to disk asynchronously by default, so a broker crash within a fraction of a second can lose confirmed messages. For stronger guarantees, use a quorum queue, which replicates via Raft.

**Quorum queues are the modern default for anything important:**

| | Classic queue | Quorum queue |
|---|---|---|
| Replication | Optional mirroring, historically problematic | **Raft consensus** |
| Data safety | Weaker; split-brain issues under partition | **Strong; majority-based** |
| Performance | Faster for transient work | Slower, higher memory |
| Message TTL | Supported | Supported |
| Priority | **Supported** | **Not supported** |
| Use for | Transient, high-throughput, or priority work | Anything that must not be lost |

**Note the priority row**, because it is a real constraint: if you need both priority and quorum durability, you need separate queues per priority level rather than a priority queue.

### 54.5.4 Priority, and its limits

```java
// Declare the maximum priority. Higher numbers are delivered first.
Map<String, Object> args = Map.of("x-max-priority", 10);
channel.queueDeclare("label.render", true, false, false, args);

// Publish express shipments at a higher priority.
AMQP.BasicProperties props = new AMQP.BasicProperties.Builder()
    .priority(8).deliveryMode(2).build();
channel.basicPublish("", "label.render", props, body);
```

**Three caveats that matter:**

**Priority only applies to messages waiting in the queue.** Already-delivered messages are being worked on, so a high-priority message arriving cannot preempt them. With a high prefetch, many messages are already delivered and priority barely functions. **Priority queues need a low prefetch to work.**

**More priority levels cost more.** RabbitMQ maintains internal structures per level; 5 to 10 is the practical range, and dozens is a mistake.

**Priority queues cannot be quorum queues.** As above.

**The alternative that often works better is separate queues plus weighted consumers:**

```
queue: label.render.express    -> 20 workers
queue: label.render.standard   -> 40 workers

Simpler, works with quorum queues, and capacity per class is
explicit rather than emergent.
```

### 54.5.5 Flow control and the memory problem

**RabbitMQ holds messages in memory when it can,** which is fast and is also the source of its most common outage.

```
Consumers stop. Producers continue.
  -> the queue grows
  -> memory rises toward vm_memory_high_watermark (default 0.4)
  -> RabbitMQ applies BACK PRESSURE: producers are BLOCKED
  -> if publishing is on a request thread, the API stops responding

Kafka does not have this failure mode: a backlog is disk, and
producers are unaffected.
```

Three defences:

```
# 1. Bound the queue. Overflow behaviour is a deliberate choice.
x-max-length: 100000
x-overflow: reject-publish     # reject new messages (producer sees an error)
                               # alternative: drop-head (lose the oldest)

# 2. Lazy queues: keep messages on disk rather than in memory.
x-queue-mode: lazy             # slower, but the memory ceiling disappears
                               # (quorum queues do this by default)

# 3. Never publish synchronously from a request thread without a timeout.
```

```java
// Blocked-connection handling. Without this, a blocked broker
// silently hangs your publishing threads.
connection.addBlockedListener(
    reason -> { blocked.set(true);  alerts.raise("broker blocked: " + reason); },
    () ->     { blocked.set(false); }
);
```

**Bounded queues are a design decision, not a safety net.** An unbounded queue means an unbounded failure, and choosing between rejecting publishes and dropping old messages is a decision the product should make explicitly.

### 54.5.6 Spring AMQP

```java
@Configuration
class RabbitConfig {

    @Bean Queue workQueue() {
        return QueueBuilder.durable("label.render")
            .deadLetterExchange("retry.exchange")
            .deadLetterRoutingKey("label.render.30s")
            .maxLength(100_000)
            .overflow(QueueBuilder.Overflow.rejectPublish)
            .build();
    }

    @Bean Queue retryQueue() {
        return QueueBuilder.durable("label.render.retry.30s")
            .ttl(30_000)
            .deadLetterExchange("work.exchange")     // back to work after the TTL
            .deadLetterRoutingKey("label.render")
            .build();
    }

    @Bean SimpleRabbitListenerContainerFactory listenerFactory(
            ConnectionFactory cf) {
        SimpleRabbitListenerContainerFactory f =
            new SimpleRabbitListenerContainerFactory();
        f.setConnectionFactory(cf);
        f.setPrefetchCount(1);                 // slow work: one at a time
        f.setAcknowledgeMode(AcknowledgeMode.MANUAL);
        f.setConcurrentConsumers(20);
        f.setMaxConcurrentConsumers(60);       // NOT capped by any partition count
        return f;
    }
}
```

```java
@Component
class LabelRenderListener {

    @RabbitListener(queues = "label.render", containerFactory = "listenerFactory")
    public void onMessage(LabelJob job, Channel channel,
                          @Header(AmqpHeaders.DELIVERY_TAG) long tag,
                          @Header(name = "x-death", required = false) List<Map<String,Object>> deaths)
            throws IOException {

        long attempts = deaths == null ? 0 : (Long) deaths.get(0).get("count");
        if (attempts >= 5) {
            terminalDlq.send(job);          // give up; a human investigates
            channel.basicAck(tag, false);
            return;
        }

        try {
            // Must be idempotent: requeue and redelivery mean this
            // may run more than once (Chapter 20).
            renderer.render(job);
            channel.basicAck(tag, false);
        } catch (CarrierUnavailableException e) {
            // Only THIS message is delayed. Everything else keeps moving,
            // which is the entire reason for choosing a broker here.
            channel.basicNack(tag, false, false);   // -> retry queue
        }
    }
}
```

## 54.6 Architecture Diagram

```mermaid
graph TB
    P[Producer] -->|"routing key<br/>label.render.dhl"| EX{Topic exchange}

    EX -->|"label.render.*"| Q1[Queue: label.render<br/>quorum, bounded, DLX set]
    EX -->|"#"| QA[Queue: audit.all]

    Q1 --> W1[Worker 1]
    Q1 --> W2[Worker 2]
    Q1 --> W60[... 60 workers ...<br/>NOT capped by partitions]

    W1 -->|"nack, requeue=false"| RX{Retry exchange}
    RX --> R1[retry.5s<br/>TTL 5 s]
    RX --> R2[retry.30s<br/>TTL 30 s]
    R1 -.->|TTL expires -> DLX| EX
    R2 -.->|TTL expires -> DLX| EX

    W1 -->|"after 5 attempts"| DLQ[Terminal DLQ<br/>MONITOR THIS]
```

```
  producer, routing key "label.render.dhl"
       |
   EXCHANGE (topic)   <- routing is a RULE, not a hash
       |
   +---+------------------+
   |                      |
 queue: label.render   queue: audit.all   (bound with "#")
   |
   +-- worker 1  \
   +-- worker 2   |  ANY number of consumers.
   +-- ...        |  No partition count to cap it.
   +-- worker 60 /
   |
   | one message fails
   v
 nack(requeue=false) -> retry queue (TTL 30 s) -> back to work queue
       |                                          OTHER MESSAGES KEEP MOVING
       | after 5 attempts
       v
 terminal DLQ  <- monitor the depth. Unmonitored DLQs hide problems.
```

## 54.7 Request Flow

```mermaid
sequenceDiagram
    participant P as Producer
    participant E as Exchange
    participant Q as Queue
    participant W1 as Worker 1
    participant W2 as Worker 2
    participant R as Retry queue (TTL 30s)

    P->>E: publish, key "label.render.dhl", persistent
    E->>Q: routed by binding
    Q-->>P: publisher confirm
    Note over P,Q: confirm = the broker accepted it

    Q->>W1: deliver msg A (prefetch 1)
    Q->>W2: deliver msg B
    Note over W1,W2: two messages in flight, independently tracked

    W2->>Q: ack B (done, removed)
    Q->>W2: deliver msg C
    Note over W2: W2 keeps working while<br/>W1 is still on A

    W1->>W1: DHL renderer is down
    W1->>Q: nack A (requeue=false)
    Q->>R: dead-lettered to the retry queue
    Note over Q: msg A is OUT of the work queue.<br/>Nothing is blocked behind it.

    R->>R: 30 s TTL expires
    R->>Q: dead-lettered back
    Q->>W1: redeliver A (x-death count = 1)
```

1. **Publisher confirms tell the producer the broker accepted the message,** which `basicPublish` alone does not.
2. **Each message is tracked individually** from ready to unacked to removed.
3. **A failing message leaves the queue entirely** rather than blocking the ones behind it.
4. **The retry queue's TTL is the delay mechanism,** with dead lettering returning it afterward.
5. **The `x-death` header counts attempts,** so retries terminate rather than loop forever.

## 54.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Exchange | Routes by rule | Producers publishing directly to queues | Publish to exchanges; bind queues |
| Binding | Connects exchange to queue | Missing, so messages are silently dropped | Alternate exchange for unroutable messages |
| Queue | Holds ready messages | Unbounded, so memory exhaustion | `x-max-length` plus an overflow policy |
| Acknowledgement | Confirms processing | Auto-ack, so a crash loses in-flight work | Manual ack, always |
| Prefetch | Unacked messages per consumer | Too high, so uneven work and large requeues | Low for slow work, high for fast |
| Dead letter exchange | Where rejected messages go | Not configured, so they are dropped | Set a DLX on every work queue |
| Retry queue TTL | Provides the delay | Absent, so nack becomes a hot loop | TTL queues, dead-lettering back |
| `x-death` header | Counts attempts | Ignored, so retries never terminate | Cap attempts; route to a terminal DLQ |
| Publisher confirms | Producer-side durability | Disabled, so publishes are fire and forget | `confirmSelect` and wait |
| Persistence | Survives a restart | `delivery_mode=1`, or a non-durable queue | Durable queue plus persistent messages |
| Quorum queue | Replicated durability | Classic mirrored queues under partition | Quorum queues for important work |
| Memory watermark | Back pressure | Blocked producers hanging request threads | Lazy or quorum queues; blocked listeners |
| Terminal DLQ | Holds unprocessable messages | Unmonitored, so problems are hidden | Alert on depth |

## 54.9 Production Example

**Celery, Sidekiq, and effectively every background job framework** are built on this model, and the reason is Section 54.1's requirements: jobs need individual retry with backoff, per-job failure isolation, and worker counts unrelated to any partitioning. RabbitMQ is Celery's canonical broker for exactly that.

**Instagram used RabbitMQ with Celery** for asynchronous work at large scale during their growth, and the pattern is the standard one: web requests enqueue jobs, a pool of workers processes them, and failures retry individually.

**Reddit's queue processing** and many similar systems use the same shape, and the published operational lessons converge on the ones in Section 54.5.5: bound your queues, watch memory, and treat a growing queue as an alert rather than a buffer.

**CloudAMQP's public write-ups** are unusually candid about the failure modes, particularly memory-driven producer blocking and the historical problems with classic mirrored queues, which is why quorum queues exist.

**And the useful counter-example is Section 54.1 itself.** Kafka is an excellent event log and a poor task queue, and the failure was not a technology choice so much as applying a streaming primitive to a work-distribution problem.

## 54.10 Advantages

- **Per-message acknowledgement,** so one failure never blocks unrelated work.
- **Per-message retry with delay,** built from TTL queues and dead lettering.
- **Flexible routing** by exact key, pattern, fanout, or headers, decided by bindings rather than by the producer.
- **Consumer count is unconstrained,** unlike a partitioned log.
- **Priority queues** for latency-sensitive work.
- **Dead letter queues** give unprocessable messages a destination and an owner.
- **Quorum queues** provide replicated durability via Raft.
- **Mature client and framework support,** particularly Spring AMQP and the job frameworks.

## 54.11 Limitations

- **No replay.** Acknowledged messages are gone, so a consumer bug is unrecoverable from the broker.
- **Lower throughput than a log,** typically tens of thousands per second per queue rather than hundreds of thousands.
- **Memory pressure blocks producers,** which can stall request threads.
- **Ordering is not guaranteed with multiple consumers** on one queue, and requeue can reorder.
- **Priority queues need a low prefetch** and are unavailable on quorum queues.
- **Adding a consumer type means topology changes,** rather than simply starting a new reader.
- **Durability requires four settings to be correct,** and missing any one loses messages silently.
- **Queue depth is state the broker must hold,** so a stalled consumer is the broker's problem.

## 54.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Broker over log | Per-message ack, retry, priority | No replay; lower throughput | Section 54.1's blocked partitions |
| Manual ack | No loss on consumer crash | An extra round trip per message | Auto-ack, and lost in-flight work |
| Low prefetch | Even distribution; priority works | More round trips, lower throughput | Uneven work and large requeues |
| Quorum queues | Replicated, Raft-backed durability | Slower, more memory, no priority | Weaker durability under failure |
| Lazy queues | No memory ceiling | Slower, disk-bound | Producer blocking at the watermark |
| Bounded queues | Failure is bounded and explicit | Messages rejected or dropped | Unbounded backlog and a memory outage |
| Retry queues | Delayed retry without blocking | More topology to manage | Hot requeue loops |
| Priority queues | Latency-sensitive work first | Low prefetch required; no quorum | Separate queues per class, which is often better |

The trade at the centre: **RabbitMQ gives you per-message control and gives up replay and peak throughput.** Chapter 53 makes the opposite trade, and choosing correctly is almost entirely a question of whether you are distributing work or distributing facts.

## 54.13 Common Mistakes

- **Auto-ack,** which loses every in-flight message when a consumer crashes.
- **`nack(requeue=true)` on a permanent failure,** producing an infinite hot loop.
- **No dead letter exchange,** so rejected messages are silently dropped.
- **Not counting `x-death`,** so retries never terminate.
- **An unmonitored dead letter queue,** where problems accumulate unseen.
- **Unbounded queues,** leading to memory exhaustion and blocked producers.
- **Publishing synchronously from a request thread** without a timeout or blocked-connection handling.
- **Missing one of the four durability requirements,** losing messages silently.
- **High prefetch with slow work,** making distribution uneven and priority ineffective.
- **Expecting ordering with multiple consumers** on one queue.
- **Classic mirrored queues** instead of quorum queues for important data.
- **Using it for event streaming,** where replay and many independent consumers are needed.

## 54.14 Interview Questions

1. When would you choose RabbitMQ over Kafka, and when the reverse?
2. Explain exchanges, bindings, and the four exchange types.
3. Why does a nack with requeue cause problems, and what is the correct retry pattern?
4. What four things must be true for a message to survive a broker restart?
5. What is prefetch and how do you choose it?
6. Why do priority queues need a low prefetch?
7. What happens when consumers stop and producers do not?
8. Compare classic and quorum queues.
9. How would you implement exponential backoff?
10. Why can a message be processed twice, and what does that require of consumers?
11. What is a dead letter queue and why must it be monitored?

## 54.15 Production Best Practices

- **Manual acknowledgement always.** Never auto-ack anything that matters.
- **Set a dead letter exchange on every work queue.**
- **Build retry with TTL queues that dead-letter back,** never with requeue loops.
- **Cap attempts using `x-death`** and route exhausted messages to a terminal DLQ.
- **Alert on dead letter queue depth,** and give it an owner.
- **Bound every queue** with `x-max-length` and an explicit overflow policy.
- **Use quorum queues** for anything whose loss matters.
- **Use lazy queues** for large backlogs, or accept the memory ceiling deliberately.
- **Set prefetch from the work duration:** low for slow work, high for fast.
- **Enable publisher confirms** and handle a failed confirm.
- **Register a blocked-connection listener** and alert on it.
- **Make consumers idempotent,** since redelivery is normal (Chapter 20).
- **Alert on queue depth and its rate of change,** and on unacked message counts.
- **Prefer separate queues per priority class** over priority queues where possible.

## 54.16 Summary

RabbitMQ is a message broker that tracks every message individually, and that single property is what separates it from Chapter 53's log. A message is delivered, held in an unacknowledged state while a consumer works on it, and removed when acknowledged. If the consumer dies, it is redelivered. If it fails, it can be rejected individually and sent somewhere else.

That is what Section 54.1's label rendering needed and Kafka structurally cannot provide. A log's position is a single number, so acknowledging one record implicitly acknowledges everything before it, and there is no way to say "skip this one for now and come back in thirty seconds". One failing message therefore blocks its partition and everything queued behind it. With a broker, the failing message leaves the queue entirely, waits in a retry queue whose TTL provides the delay, and comes back later while every other message continues to be processed.

**Routing is the other distinctive feature.** Producers publish to an exchange with a routing key and never name a queue, and bindings decide which queues receive the message, by exact match, by pattern, by broadcast, or by headers. Adding a new consumer means adding a binding, which keeps the producer unchanged, and pattern routing means work can be directed by content rather than by a hash of a key.

Three operational facts are worth carrying. **Durability requires four separate things to be true**: a durable queue, persistent messages, publisher confirms, and manual acknowledgement, and missing any one loses messages with no error anywhere. **Retry must be built from TTL queues that dead-letter back**, never from requeue, because requeue puts the message straight back at the front and produces a hot loop that consumes CPU and blocks real work. And **queues must be bounded**, because RabbitMQ holds messages in memory and an unconsumed backlog eventually hits the memory watermark, at which point the broker blocks producers, which stalls whatever thread was publishing, which in a web application means the API stops responding.

The choice against Kafka comes down to one question. **Are you distributing work or distributing facts?** Work items go to one worker, need individual retry and priority, and are finished when done, which is a broker. Facts are read by many independent consumers, may need replaying after a bug, and benefit from retention and very high throughput, which is a log. Section 54.1's team had a work queue and reached for a log because it was what the platform ran, and every problem they had followed from that. The two technologies are not competitors so much as answers to different questions, and plenty of systems correctly run both.

## 54.17 Quick Revision Notes

- **Per-message ack.** Delivered -> unacked -> removed on ack. A crash requeues automatically.
- **Publish to EXCHANGES, never queues.** Types: direct, topic, fanout, headers. Bindings decide routing.
- **Consumer count is unconstrained.** No partition cap.
- **Retry = nack(requeue=false) -> TTL queue -> dead-letter back.** Never requeue=true for permanent failures.
- **Cap retries with the `x-death` count** and route to a terminal DLQ. **Monitor DLQ depth.**
- **Durability needs FOUR things:** durable queue, persistent message, publisher confirms, manual ack.
- **Quorum queues (Raft) for anything important.** No priority support on them.
- **Prefetch:** low (1 to 5) for slow work, high (100+) for fast. Priority needs low prefetch.
- **Bound every queue** with `x-max-length` and an overflow policy, or memory exhaustion blocks producers.
- **Blocked producers stall request threads.** Register a blocked-connection listener.
- **Lazy queues** keep messages on disk, removing the memory ceiling.
- **No replay.** Acked is gone. A consumer bug is unrecoverable from the broker.
- **Redelivery is normal, so consumers must be idempotent.**
- **Work -> broker. Facts -> log.**

## 54.18 Mini Quiz

1. Why does one failing message not block others in RabbitMQ but does in Kafka?
2. Why is `nack(requeue=true)` the wrong retry mechanism, and what replaces it?
3. What four things must be true for a message to survive a broker restart?
4. Why do priority queues barely work with a high prefetch?
5. What happens when consumers stop and producers keep publishing?
6. Why can a message be delivered twice, and what does that require?
7. When is Kafka the better choice?

**Answers**

1. Because RabbitMQ tracks the state of each message individually, so a message can be rejected and routed elsewhere while its neighbours continue to be delivered and acknowledged independently. Kafka tracks a single offset per partition per consumer group, which represents a position in a sequence rather than a set of individual states, so committing offset 500 necessarily means every record before it is considered handled. There is no way to advance past a record while still intending to process it later, so a consumer that cannot handle a record either stops, blocking everything behind it, or skips it permanently. The workaround in Kafka is to route failures to a separate dead letter topic and commit past them, which reimplements part of what a broker provides natively.

2. Because requeue places the message back at the head of the queue for immediate redelivery, so a message failing for a persistent reason is retried instantly, fails instantly, and repeats, forming a hot loop that consumes CPU, floods logs, and starves genuine work of consumer capacity. The correct mechanism is to reject with requeue set to false so the message is dead-lettered into a dedicated retry queue that has a message time-to-live and is itself configured to dead-letter back to the work queue. The message waits there for the TTL, providing the delay, and then returns for another attempt. Chaining several such queues with increasing TTLs gives exponential backoff, and counting the `x-death` header terminates the cycle after a bounded number of attempts.

3. The queue must be declared durable so it survives a restart rather than being recreated empty. The message must be published with delivery mode two so the broker writes it to disk rather than holding it only in memory. Publisher confirms must be enabled and the confirm actually awaited, since `basicPublish` returns without any assurance the broker accepted the message and a crash in that window loses it silently. And consumers must use manual acknowledgement, because auto-acknowledgement treats the message as delivered the moment it is written to the socket, so a consumer crash mid-processing loses it. All four are required; any one missing produces silent loss under some failure, which is why this is the most commonly misconfigured aspect of RabbitMQ.

4. Because priority is applied only when choosing which of the messages currently waiting in the queue to deliver next, and a high prefetch means most messages have already been delivered to consumers and are sitting in their local buffers. A newly arrived high-priority message therefore queues behind everything already dispatched, and if each consumer is holding two hundred messages the effective delay is the time to process all of them. Priority cannot preempt work already in progress or already handed out. Reducing prefetch to one or a small number keeps messages in the queue where the priority ordering is actually applied, which is why priority and high prefetch are mutually incompatible goals.

5. The queue grows, and because RabbitMQ prefers to keep messages in memory for speed, memory consumption rises with it. Once the node reaches its memory high watermark, the broker applies back pressure by blocking publishing connections, so producers stop being able to publish. If publishing happens on a request-handling thread without a timeout, those threads block, the thread pool fills, and the API stops responding, converting a consumer outage into a full application outage. The defences are bounding queues with a maximum length and an explicit overflow policy, using lazy or quorum queues that keep messages on disk, and registering a blocked-connection listener so the condition is detected and alerted rather than manifesting as unexplained hangs.

6. Because acknowledgement happens after processing, so a consumer that completes its work and then crashes before acknowledging leaves the message in an unacknowledged state, and the broker requeues it when the connection drops. The same occurs on a network partition, a connection timeout, or any redelivery triggered by a nack. This is at-least-once delivery, and it is the correct default because the alternative, acknowledging before processing, loses messages instead. It requires consumers to be idempotent, typically by recording a message identifier and checking it before performing side effects, so that a second delivery produces the same outcome rather than a duplicate charge, duplicate email, or duplicate row.

7. When you are distributing facts rather than work. Kafka retains records after consumption, so multiple independent consumer groups can read the same stream without affecting each other and a new consumer can be added without any change to the producer or the topology. It supports replaying history, which makes a consumer bug recoverable by resetting offsets and reprocessing, something a broker cannot offer because acknowledged messages are gone. And its throughput is an order of magnitude higher, because it uses sequential writes, batching, zero-copy reads, and per-partition rather than per-message bookkeeping. Those properties matter for event streams, analytics pipelines, and change data capture, and they are worth more than the per-message control you give up.

## 54.19 Hands-on Exercise

**Part 1: block a Kafka partition, then fix it.** Reproduce Section 54.1: consume from a partition where one message always fails. Confirm everything behind it stalls. Reimplement on RabbitMQ and confirm other messages continue.

**Part 2: build a hot loop.** Use `nack(requeue=true)` on a permanently failing message and observe the CPU and redelivery rate. Replace it with a TTL retry queue and compare.

**Part 3: exponential backoff.** Build retry queues at 5, 30, and 300 seconds chained by dead lettering, with an attempt cap from `x-death`. Verify the timing and that it terminates.

**Part 4: lose messages four ways.** Individually violate each durability requirement, restart the broker, and count what is lost each time.

**Part 5: measure prefetch.** With work taking 2 seconds, benchmark prefetch at 1, 10, and 200 across five consumers. Record throughput, distribution fairness, and requeue size when a consumer is killed.

**Part 6: break priority.** Publish mixed-priority messages with prefetch 200 and measure how long high-priority messages actually wait. Drop prefetch to 1 and repeat.

**Part 7: exhaust memory.** Stop consumers and publish until the watermark is reached. Observe producers blocking and, if publishing from a web handler, the API hanging. Add bounded queues and a blocked listener, then switch to lazy queues and compare.

**Part 8: compare the two.** Run the same workload through RabbitMQ and Kafka, measuring peak throughput, behaviour with one poison message, and effort required to add a second independent consumer.

## 54.20 Further Reading

- RabbitMQ's own documentation on reliability guides, quorum queues, and dead letter exchanges, which is unusually good.
- *RabbitMQ in Depth*, Gavin Roy, particularly on exchanges and durability.
- CloudAMQP's blog posts on production pitfalls, especially memory and flow control.
- The Celery documentation on retry, backoff, and acknowledgement, as a working example of the patterns.
- Spring AMQP's reference documentation for the listener container and retry configuration.
- Chapter 53 of this book for Kafka and the opposite trade, Chapter 55 for pub/sub as a general pattern, Chapter 20 for idempotency, Chapter 61 for retry patterns, and Chapter 131 for the consolidated comparison.

---

**Next chapter: Chapter 55, Pub/Sub.** Stepping back from both implementations to the pattern underneath: what publish-subscribe actually promises, why the decoupling it provides is both its main benefit and its main hazard, and how to keep a system built on events comprehensible.
