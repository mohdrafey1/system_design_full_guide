# Chapter 103: WhatsApp

## 103.1 Problem Statement

A regional messaging app has 40 million users. At the evening peak 6 million of them are connected at once, spread across 120 gateway servers holding about 50,000 persistent connections each. Messages are written to PostgreSQL, and each gateway keeps an in-memory queue of messages waiting to be pushed to its connected users.

**One evening a gateway runs out of memory and dies. Roughly 180,000 messages in its in-memory queues vanish.** Every one of their senders had already seen the "sent" tick, because the server acknowledged a message when it entered the queue, not when it was durable. Nobody knows which messages were lost, so nobody can tell their users.

**Then the reconnect storm.** The 50,000 clients on the dead gateway reconnect immediately, with no backoff and no jitter. Each reconnect authenticates against PostgreSQL and runs "fetch every message since my last sync", which is a query sized for a steady trickle of reconnects, not 50,000 in three seconds. **The database, sized for 5,000 such queries per second, receives about 16,000.** Its latency climbs to seconds. Other gateways refresh session state against the same database, their health checks time out, the load balancer marks them unhealthy, and their clients reconnect too. **Within eight minutes all 6 million users are disconnected, and the app is unusable for 47 minutes.**

The post-incident review finds two more problems that had been quietly happening all along. **Clients retried a send when they did not get an ack within five seconds, with no message identifier,** so slow networks produced duplicate messages. And **two messages sent half a second apart were sometimes delivered in reverse order,** because different worker threads wrote them.

And a product decision was waiting to make things worse: groups had just been raised to 5,000 members, and the server fanned each group message out to 5,000 inboxes inside the sender's request.

**A chat system is not a database with a send button. It is a delivery system across two unreliable endpoints, with millions of long-lived connections that are themselves state, and with a receipt that is a promise about durability. Every failure above came from breaking one of those three things.**

## 103.2 Why This Problem Exists

**A persistent connection is state that lives on one specific server** (Chapter 24). The server that holds your connection is the only one that can push to you right now, so routing a message means knowing where every online device is connected, and losing a server means losing every connection on it at once.

**Mobile networks are unreliable by default.** Phones switch between Wi-Fi and cellular, lose signal in lifts, and get suspended by the operating system. Connections drop constantly, and every drop is followed by a reconnect and a sync. A design that is fine at the average reconnect rate collapses at the correlated one.

**Delivery spans two devices the server does not control.** The sender may lose its ack, the recipient may be offline for a week, and either may retry. Exactly-once delivery is impossible over this path (Chapter 20); what is achievable is at-least-once delivery with deduplication, which requires a stable identifier per message.

**Fan-out multiplies everything.** One group message becomes thousands of deliveries, and with several devices per user, each delivery becomes several more.

**And end-to-end encryption removes the server's ability to look.** The server cannot read, index, transform, or deduplicate content. It routes opaque ciphertext and must still guarantee delivery, ordering, and fan-out.

## 103.3 Real World Analogy

A postal system with sealed letters and post office boxes.

**You hand a sealed letter to the counter, and you get a receipt.** The receipt means the post office now has it and will not lose it, not that it has arrived. A counter clerk who issues receipts for letters left on an unattended trolley has made Section 103.1's mistake.

**The letter goes into the recipient's box at their local branch,** and stays there until they collect it. If they are away for a month, it waits. That is the per-device inbox, and it is why the system tolerates recipients being offline.

**If the recipient is standing at the counter, the clerk hands it over directly,** and the recipient signs for it. The signature travels back to the sender as a second receipt. That is the double tick, and opening the letter is the blue tick.

**The post office knows which branch every resident uses.** That is the session registry. When a branch closes suddenly, its customers should not all rush to the next branch in the same minute, or that branch's queue becomes the next disaster.

**The envelope is sealed with a lock only the recipient can open.** The post office can see the address, the size, and the time, but not the contents. That is end-to-end encryption, and it is also why the post office cannot tell two identical letters apart unless the sender numbers them.

## 103.4 Simple Explanation

**WhatsApp-style messaging keeps a persistent connection from every online device to a gateway, stores each message durably in the recipient device's inbox before acknowledging it, pushes it over the recipient's connection if one exists, and deletes it once the recipient acknowledges.**

```
sender device                 server                        recipient device
     |                          |                                 |
     |--- msg(id=m1) ---------->|  1. append to recipient inbox   |
     |<-- ack(m1)  [one tick] --|     (durable FIRST)             |
     |                          |--- deliver(m1, seq=812) ------->|
     |                          |<-- ack(seq<=812) ---------------|
     |<-- delivered(m1) [two] --|  2. delete from inbox           |
     |                          |                                 |
     |                          |<-- read(m1) --------------------|
     |<-- read(m1) [blue] ------|                                 |
```

**The ticks are durability promises,** and the design follows from making them true:

| Tick | Means | Must be true before it is shown |
|---|---|---|
| One grey | The server has it | Message durably stored in every recipient device's inbox, or in the group fan-out log |
| Two grey | A recipient device has it | That device acknowledged receipt |
| Two blue | The recipient read it | The recipient's app reported it was displayed, if read receipts are on |

**The building blocks:**

```
GATEWAY          holds persistent connections; stateless about messages
SESSION REGISTRY which gateway holds each online device's connection
INBOX            per-device durable queue, ordered by sequence number
ROUTER           appends to inboxes, then pushes to the right gateway
GROUP FAN-OUT    expands one group message into per-device deliveries
KEY DIRECTORY    public identity and prekeys for end-to-end encryption
MEDIA STORE      encrypted blobs, uploaded once, fetched by recipients
PUSH             APNs / FCM to wake an app with no connection
```

**What the server never does:** read message content, store messages after delivery, or keep a permanent history. The phone is the system of record for conversation history. That single decision makes the storage problem small and the delivery problem hard.

## 103.5 Technical Deep Dive

### 103.5.1 Requirements

**Functional:**

- One-to-one text messages, delivered in order, with sent, delivered, and read receipts.
- Group messages, up to 1,024 members (WhatsApp's current published limit).
- Media: images, video, voice notes, documents.
- Multiple devices per account: one phone plus several linked devices, each able to send and receive independently.
- Offline delivery: messages wait on the server for a device that is offline, up to a retention limit.
- Presence: last seen and online, typing indicators.
- End-to-end encryption for all of the above.

**Non-functional:**

- Hundreds of millions of concurrent connections at peak.
- Message delivery latency under 500 milliseconds p99 when both devices are online, within a region.
- **No message acknowledged with a tick may ever be lost.**
- At-least-once delivery, with duplicates suppressed by message identifier at the receiving device.
- Per-conversation ordering for messages from one sender.
- Survive the loss of a gateway, a rack, or a data centre without a reconnect storm becoming an outage.
- The server stores undelivered messages only, for at most 30 days. WhatsApp's own FAQ describes this retention for undelivered messages.

**Out of scope:** voice and video calls (Chapter 127's territory), payments, broadcast channels (covered briefly in Section 103.5.7), cloud backup of history.

### 103.5.2 Back of the envelope

Assume 2 billion monthly users and 100 billion messages per day, the order of magnitude Meta has publicly cited, with 1 billion daily actives. Chapter 75's method:

```
MESSAGES
  100,000,000,000 / 86,400 s            ~ 1.16 million messages/s average
  peak 2.5x                              ~ 3 million/s
  New Year's Eve, regional spikes        ~ 5x or more, briefly

FRAMES ON THE WIRE (Chapter 76)
  each message: deliver + delivery receipt + read receipt
                + server ack to sender   ~ 4 frames
  peak                                   ~ 12 million frames/s
```

**Connections, the dominant number:**

```
Concurrent devices at peak, assume       500 million
Per gateway, tuned Erlang/BEAM           ~ 1 to 2 million (WhatsApp published 2M+ in 2012)
Per gateway, tuned JVM + Netty/epoll     ~ 200,000 to 500,000 is a sane planning figure

At 250,000 per gateway:   500M / 250k   = 2,000 gateways
Headroom to absorb a zone failure (1.5x) = 3,000 gateways

Memory per connection (TLS state, buffers, session object): ~30 KB
250,000 x 30 KB                          = 7.5 GB per gateway
```

**Connection churn, which is what actually stresses the control plane:**

```
1B daily users x ~50 connects/day (network switches, app suspends)
                                          = 50 billion connects/day
                                          ~ 580,000 connects/s average
Each connect: authenticate, register session, sync inbox
```

**Storage, Chapter 77. The server does not keep history, so storage is a queue, not an archive:**

```
Average encrypted envelope                ~ 1 KB
Fraction of deliveries that wait for an
offline device, assume                    ~ 5%
Average wait, assume                      ~ 8 hours

Little's law: items in queue = arrival rate x time in queue
  1.16M/s x 5% x 28,800 s                 ~ 1.7 billion messages
  x 1 KB                                  ~ 1.7 TB, ~5 TB with 3x replication

Compare: keeping everything forever
  100B x 1 KB x 365                       ~ 36 PB per year
```

**The single decision to delete on delivery turns a 36-petabyte-per-year archive into a 5-terabyte queue.** That is the most consequential number in the chapter.

**Media, Chapter 79:**

```
Assume 10% of messages carry media, averaging 300 KB
  10B/day x 300 KB                       ~ 3 PB/day uploaded
  ~ 35 GB/s, ~ 280 Gbps average ingress, downloads several times that
```

**What the arithmetic says:** text messaging is a **connection and routing problem** (hundreds of millions of sockets, half a million connects per second), not a storage problem. Media is the **bandwidth and storage** problem, and it is handled by a completely separate path. Presence, checked in Section 103.5.10, turns out to be the most dangerous fan-out of all.

### 103.5.3 Protocol and API

**Messaging runs over one long-lived, encrypted connection per device,** not over request and response. WhatsApp uses its own binary protocol, historically derived from XMPP, over a transport encrypted with the Noise Protocol Framework. A WebSocket (Chapter 73) or a raw TLS socket with length-prefixed protobuf frames is the equivalent shape in a design interview. HTTP polling is wrong here, because a billion devices polling every few seconds is hundreds of millions of requests per second that mostly return nothing.

**The frame types:**

```protobuf
syntax = "proto3";

message Envelope {
  string message_id        = 1;  // client-generated UUID: the idempotency key
  string sender_id         = 2;  // set by the SERVER from the authenticated session
  uint32 sender_device     = 3;  // likewise, never trusted from the client
  string recipient_id      = 4;
  uint32 recipient_device  = 5;
  string group_id          = 6;  // empty for one-to-one
  int64  client_ts_ms      = 7;  // for display only, never for ordering
  int64  server_ts_ms      = 8;
  uint64 inbox_seq         = 9;  // assigned by the recipient device's inbox
  Kind   kind              = 10;
  bytes  ciphertext        = 11; // opaque to the server

  enum Kind {
    CIPHERTEXT         = 0;  // established pairwise session
    PREKEY_MESSAGE     = 1;  // first message, establishes the session
    SENDER_KEY_MESSAGE = 2;  // group message under a sender key
    RECEIPT            = 3;  // delivered or read
  }
}

message SendBatch      { repeated Envelope envelopes = 1; }      // one per recipient device
message ServerAck      { string message_id = 1; int64 server_ts_ms = 2; }
message DeviceMismatch { string recipient_id = 1; repeated uint32 missing = 2; repeated uint32 stale = 3; }
message InboxAck       { uint64 up_to_seq = 1; }                 // cumulative, like TCP
message SyncRequest    { uint64 after_seq = 1; uint32 limit = 2; }
```

Three fields carry the design. **`message_id` is generated by the sender's device,** so a retry carries the same identifier and can be deduplicated; this is the fix for Section 103.1's duplicates. **`sender_id` is overwritten by the server** from the authenticated connection, so a client cannot forge a sender. **`inbox_seq` is assigned by the server per recipient device,** and it is the only ordering the system trusts; device clocks are wrong too often to order anything.

**Ordinary HTTPS APIs** handle everything that is request and response:

```http
PUT  /v1/keys                          upload identity key, signed prekey, one-time prekeys
GET  /v1/keys/{userId}/{deviceId}      fetch a prekey bundle to start a session
GET  /v1/devices/{userId}              current device list for client fan-out
POST /v1/media/uploads                 returns a pre-signed upload URL for an encrypted blob
GET  /v1/media/{blobId}                download an encrypted blob
```

Splitting the protocol this way keeps the gateways doing one job, holding connections and moving small frames, while bulky or cacheable work goes through ordinary stateless HTTP services behind a load balancer.

### 103.5.4 Data model

| Data | Access pattern | Store | Why |
|---|---|---|---|
| Session registry | Write on connect and disconnect, read on every message | Redis Cluster, sharded by user | 580,000 writes/s, tiny values, losable and rebuildable |
| Device inboxes | Append, range read after a sequence, range delete | Cassandra or another LSM store, partitioned by `(user, device)` | High write rate, ordered by sequence within a partition |
| Recent message ids | Dedupe check on append | Inside the inbox partition, plus an in-memory window | Must be atomic with the append |
| Accounts and devices | Read on connect and on device-list fetch | Sharded relational store, cached | Small, consistency matters for device lists |
| Prekeys | Fetch and consume one per new session | Key-value store with atomic pop | A one-time prekey must be handed out once |
| Groups and membership | Read on every group send | Sharded store, cached | Read-heavy, changes rarely |
| Media blobs | Write once, read by recipients, expire | Object storage plus CDN | Large, immutable, encrypted |

**The inbox, in CQL:**

```sql
CREATE TABLE inbox (
    user_id     text,
    device_id   int,
    seq         bigint,
    message_id  text,
    envelope    blob,
    PRIMARY KEY ((user_id, device_id), seq)
) WITH CLUSTERING ORDER BY (seq ASC)
  AND default_time_to_live = 2592000;      -- 30 days: undelivered messages expire

-- Sync: everything after the device's acknowledged position.
SELECT seq, envelope FROM inbox
 WHERE user_id = ? AND device_id = ? AND seq > ? LIMIT 200;

-- Ack: ONE range delete, not one delete per message.
DELETE FROM inbox WHERE user_id = ? AND device_id = ? AND seq <= ?;
```

**The queue-in-an-LSM-store trap.** Deleting each message individually writes a tombstone per message, and a device that receives thousands of messages produces a partition full of tombstones that every later read must skip, which is a well-known way to make Cassandra reads slow. Two habits avoid it: acknowledge cumulatively and delete with a single range tombstone, and always read with `seq > acked`, so reads start after the deleted range instead of scanning through it. The 30-day TTL bounds what an abandoned device can accumulate.

**The session registry:**

```redis
HSET  session:u_4471  1  "gw-eu-0193:conn-77f2:epoch-12"   # device 1 on gateway 193
HSET  session:u_4471  2  "gw-eu-0410:conn-1a09:epoch-12"   # linked laptop
HGETALL session:u_4471
HDEL  session:u_4471  2                                    # laptop disconnected
```

**Note what is deliberately absent: a per-heartbeat TTL refresh.** Refreshing 500 million keys every 30 seconds is about 17 million writes per second for information that almost never changes. Instead, gateways heartbeat to a membership service, entries carry the gateway identifier, and the router treats an entry pointing at a dead gateway as offline. Registry writes happen only on connect and disconnect.

### 103.5.5 Connections: the gateway tier

This is the first hard part. Section 103.1 died here.

**A gateway is a connection holder and nothing else.** It terminates the encrypted transport, authenticates the device, registers the session, forwards inbound frames to the router, and writes outbound frames to sockets. It holds no messages that are not also durable elsewhere, which is what Section 103.1's gateway got wrong: when its memory held the only copy of 180,000 messages, its crash was data loss.

**Holding hundreds of thousands of connections per server** requires event-driven I/O, where a few threads multiplex all sockets through `epoll` or `kqueue`, rather than a thread per connection. WhatsApp's Erlang/BEAM runtime gives each connection a lightweight process measured in kilobytes, which is how it famously served over two million connections per server in 2012 (Chapter 4 discusses this as an implementation capability shaping architecture). In Java the equivalent is Netty, or Spring WebFlux on Netty:

```java
@Component
public class ChatSocketHandler implements WebSocketHandler {

    private final DeviceAuthenticator auth;
    private final SessionRegistry registry;
    private final MessageRouter router;
    private final LoginAdmission admission;

    public ChatSocketHandler(DeviceAuthenticator auth, SessionRegistry registry,
                             MessageRouter router, LoginAdmission admission) {
        this.auth = auth;
        this.registry = registry;
        this.router = router;
        this.admission = admission;
    }

    @Override
    public Mono<Void> handle(WebSocketSession ws) {
        // Admission control BEFORE any expensive work. During a reconnect
        // storm this rejects cheaply and tells the client when to come back.
        if (!admission.tryAdmit()) {
            return ws.close(new CloseStatus(4029, "retry-after:" + admission.retryAfterSeconds()));
        }

        return auth.authenticate(ws.getHandshakeInfo())
            .flatMap(device -> {
                Sinks.Many<WebSocketMessage> outbound = Sinks.many().unicast().onBackpressureBuffer();
                registry.register(device, ws.getId(), outbound);

                Mono<Void> in = ws.receive()
                    .map(frame -> Frames.parse(frame.getPayload()))
                    // concatMap, NOT flatMap: frames from one connection are handled
                    // strictly in order. This is the per-sender ordering guarantee.
                    .concatMap(frame -> router.onInbound(device, frame)
                        .doOnNext(reply -> outbound.tryEmitNext(ws.binaryMessage(f -> Frames.write(f, reply)))))
                    .then();

                Mono<Void> out = ws.send(outbound.asFlux());

                return Mono.when(in, out)
                    .doFinally(sig -> registry.unregister(device, ws.getId()));
            });
    }
}
```

**`concatMap` instead of `flatMap` is the whole fix for Section 103.1's ordering bug.** Two frames from one connection are processed one after the other, so the second message cannot be appended to the recipient's inbox before the first.

**Heartbeats** detect dead connections that the operating system has not noticed, which on mobile networks is most of them: a phone that loses signal never sends a TCP FIN. The client pings every 30 to 60 seconds, the server closes a connection after missing two, and the interval is a trade between battery, NAT timeout behaviour on carrier networks, and how quickly the server learns a device is gone.

**Reconnect storms** are the failure that turned one crashed gateway into a full outage. Four defences, all of them needed:

```
1. CLIENT: exponential backoff with FULL jitter (Chapter 61)
     wait = random(0, min(cap, base x 2^attempt))
   50,000 clients spread over a minute instead of three seconds.

2. GATEWAY: login admission control (Chapter 62)
     a token bucket on new sessions per gateway; excess rejected
     cheaply, before authentication, with a retry-after hint.

3. SYNC IS CHEAP: reconnect sync is a range read on one partition
     "seq > 811 LIMIT 200", not a query across conversations.

4. HEALTH CHECKS MUST NOT DEPEND ON SHARED STATE
     a gateway whose database calls are slow is not dead. Marking it
     unhealthy because a dependency is slow spreads the failure.
```

**Deploys must drain gradually.** Restarting a gateway is a self-inflicted reconnect storm. A draining gateway stops accepting new connections, then tells its connected clients to reconnect, spread over several minutes with a random delay per client, so the load lands on the rest of the fleet as a gentle slope rather than a cliff.

**Where users connect.** Clients connect to the nearest point of presence, found by DNS or anycast (Chapter 31), which terminates the transport close to the user; the connection is then carried to the user's home region over the provider's backbone. Short round trips matter for mobile clients, because every reconnect handshake costs several of them.

### 103.5.6 Delivery: store, forward, acknowledge

The second hard part, and the one the ticks depend on.

**The invariant: a message is durable in the recipient's inbox before the sender sees one tick.** Everything after that, live delivery, receipts, deletion, can fail and be retried without loss.

**Appending must be idempotent, and the deduplication must be atomic with the append.** A separate "have I seen this message_id?" check followed by an append has a gap: if the server marks the id as seen and crashes before appending, the client's retry is deduplicated and the message is lost. The inbox owner therefore performs both in one step:

```java
@Service
public class MessageRouter {

    private final InboxService inboxes;
    private final SessionRegistry registry;
    private final GatewayClient gateways;
    private final PushNotifier push;
    private final DeviceDirectory devices;
    private final Clock clock;

    // constructor omitted

    public Mono<Object> onInbound(Device sender, Frame frame) {
        return switch (frame) {
            case SendBatch batch -> send(sender, batch);
            case InboxAck ack    -> inboxes.ack(sender.userId(), sender.deviceId(), ack.getUpToSeq())
                                           .then(Mono.empty());
            default              -> Mono.empty();
        };
    }

    private Mono<Object> send(Device sender, SendBatch batch) {
        // The sender encrypted one envelope per recipient device. If its view
        // of the recipient's devices is out of date, reject the WHOLE batch so
        // it can fetch the current list and re-encrypt. Accepting a partial
        // batch would silently skip a device the user just linked.
        Optional<DeviceMismatch> mismatch = devices.check(batch);
        if (mismatch.isPresent()) return Mono.just((Object) mismatch.get());

        long now = clock.millis();
        return Flux.fromIterable(batch.getEnvelopesList())
            .map(e -> e.toBuilder()
                       .setSenderId(sender.userId())        // never trust the client
                       .setSenderDevice(sender.deviceId())
                       .setServerTsMs(now)
                       .build())
            // 1. Durable, idempotent append to every recipient device's inbox.
            .concatMap(e -> inboxes.appendIfAbsent(e)
                                   .doOnNext(seq -> deliverLive(e.toBuilder().setInboxSeq(seq).build())))
            .then(Mono.just((Object) ServerAck.newBuilder()       // 2. One tick, only now.
                       .setMessageId(batch.getEnvelopes(0).getMessageId())
                       .setServerTsMs(now).build()));
    }

    private void deliverLive(Envelope e) {
        // 3. Best effort. If the device is offline or the push fails, the message
        // is already safe in the inbox and will be fetched on the next sync.
        registry.locate(e.getRecipientId(), e.getRecipientDevice())
            .ifPresentOrElse(
                loc -> gateways.push(loc, e).subscribe(ok -> {}, err -> push.wake(e)),
                ()  -> push.wake(e));
    }
}
```

**The inbox service is the single writer for each inbox.** Requests for a given `(user, device)` are routed by consistent hashing (Chapter 50) to one inbox owner, which serialises appends and assigns the next sequence number. That is how ordering is guaranteed without distributed locks: one owner, one counter, one order. When ownership moves after a failure, the new owner reads the highest stored `seq` for the partition before accepting appends, and the dedupe window of recent `message_id`s is stored with the inbox rows so it survives the move.

**Receipts are messages too.** When the recipient's device acknowledges `up_to_seq = 812`, the inbox deletes everything up to 812, and a `RECEIPT` envelope travelling the other way tells the sender's devices which `message_id`s were delivered. The sender's two ticks are therefore delivered through exactly the same durable path as the message, and survive the sender being offline when they happen.

**At-least-once on the wire, exactly-once on the screen.** A device can receive the same envelope twice: live delivery succeeded but the ack was lost, so the next sync returns it again. The receiving app deduplicates on `message_id` before displaying, which is the end-to-end argument in practice: only the endpoint can guarantee no duplicates, so the endpoint must.

**Sync after reconnect** is a single ordered range read:

```
device: SyncRequest(after_seq = 811, limit = 200)
server: SELECT ... WHERE (user, device) = ? AND seq > 811 LIMIT 200
device: processes, dedupes, then InboxAck(up_to_seq = 1011)
server: DELETE ... seq <= 1011, sends delivery receipts to senders
repeat until empty
```

Facebook's Messenger described the same shape in its Iris system: an ordered queue of updates per user, with each device keeping its own position in it. **A per-device sequence number turns "what did I miss?" from a query into a pointer.**

**What about ordering across senders?** Each recipient device's inbox has one order, and messages from one sender appear in the order that sender sent them. Two different senders' messages in a group may be interleaved differently on two different recipients' devices if they were sent within milliseconds of each other. For chat this is acceptable and invisible. Products that need every member to see an identical order sequence messages through a single per-conversation owner first, which is the approach Chapter 112 takes for Slack channels.

### 103.5.7 Groups

**A group message is one send and many deliveries.** With 1,024 members and an average of two devices each, a single message becomes about 2,000 inbox appends. Doing that inside the sender's request is Section 103.1's last problem: the sender's tick waits on the slowest of 2,000 writes.

**So group sends are fanned out asynchronously.** The router appends the message once to a durable group fan-out log (a Kafka topic partitioned by group, Chapter 53), acknowledges the sender with one tick, and fan-out workers expand it into per-device inbox appends. The tick's promise still holds, because the log entry is durable and the fan-out is retried until complete.

**Sender keys make group encryption affordable.** Encrypting a message separately for 2,000 devices means 2,000 encryptions and 2,000 different ciphertexts uploaded from one phone. The Signal Protocol's group mechanism, which WhatsApp's encryption whitepaper describes, instead has each member generate a **sender key** and distribute it once to every other member over their existing pairwise encrypted sessions. After that, the sender encrypts each group message **once** with its sender key, uploads one ciphertext, and the server fans out the same bytes to every member device.

```
WITHOUT sender keys:  phone encrypts 2,000 times, uploads 2,000 ciphertexts
WITH sender keys:     phone encrypts once, uploads once
                      server copies one ciphertext into 2,000 inboxes
```

**Membership changes are where the cost returns.** When someone leaves, every remaining member must generate a new sender key and redistribute it pairwise, so the departed member cannot read future messages. That is why group size is capped: both fan-out and rekeying grow with membership, and the cap (256 for years, raised in 2022 first to 512 and then to 1,024) is a capacity decision expressed as a product limit.

**Broadcast is a different system.** WhatsApp Channels, with audiences of millions, are one-to-many and are not end-to-end encrypted; at that size, per-device push fan-out and pairwise sender-key distribution make no sense, and the design looks like a news feed with pull-based reads (Chapter 105) rather than like a chat group.

### 103.5.8 End-to-end encryption and multiple devices

This is not a cryptography chapter, but the encryption decides the architecture, so the system designer needs its shape.

**Keys live on devices; the server publishes public keys.** Each device has a long-term identity key pair, a signed prekey, and a batch of one-time prekeys. It uploads the public halves to the key directory. To message a device for the first time, the sender fetches a prekey bundle, performs the X3DH key agreement offline, and sends a `PREKEY_MESSAGE` that lets the recipient derive the same session, even if the recipient is offline. After that, the Double Ratchet derives a new key for every message, giving forward secrecy (a stolen key does not decrypt past messages) and recovery after compromise.

**What this means for the server:**

- **One-time prekeys must be handed out exactly once,** so fetching one is an atomic pop, and the server asks devices to upload more when their supply runs low. An exhausted supply falls back to the signed prekey alone, with slightly weaker properties.
- **The server can see metadata but not content:** who messaged whom, when, how large, and from which IP. Minimising and not retaining that metadata is a separate design goal.
- **The server cannot deduplicate, compress, scan, or search content.** Features that need content, such as link previews, are generated on the sending device.
- **Identity key changes are visible to users** as a "security code changed" notice, which is how a user would notice a server substituting keys.

**Multiple devices multiply every send.** In WhatsApp's multi-device design, published by Meta's engineering team in 2021, each linked device has its own identity key, and the sending device encrypts each message separately for every device of the recipient and every other device of the sender, so a user's own laptop sees what their phone sent. This is client fan-out:

```
Alice (phone + laptop) messages Bob (phone + tablet + laptop)

Alice's phone encrypts 4 times:
  Bob/phone, Bob/tablet, Bob/laptop   (recipient devices)
  Alice/laptop                        (sender's other devices)
and sends ONE SendBatch with 4 envelopes.
```

**The device list must be current, and the server enforces it.** If Bob linked a tablet a minute ago and Alice's phone does not know yet, the batch is missing an envelope for it. The server compares the batch with Bob's registered devices and rejects with `DeviceMismatch`, the phone fetches the new list, establishes a session with the tablet, and resends. That is the `devices.check(batch)` line in Section 103.5.6, and without it a newly linked device silently misses messages. The device list itself is signed by the primary device, so the server cannot add a device to an account on its own.

**Transport encryption is separate.** The connection between device and server is encrypted too (WhatsApp uses Noise Pipes), which hides metadata from the network, and it is a different layer from end-to-end encryption, which hides content from the server (Chapter 68).

### 103.5.9 Media

**Media never travels through the gateway.** A 20 MB video over the same connection as text frames would block every message behind it for that device, and gateways would need the bandwidth of a CDN. Media takes a separate path:

```
1. Sender generates a random media key, encrypts the file locally.
2. POST /v1/media/uploads -> pre-signed URL. PUT the encrypted blob to object storage.
3. Sender sends an ordinary message whose ciphertext contains:
     blob id, media key, SHA-256 of the encrypted blob, MIME type, thumbnail
4. Recipient receives the message, downloads the blob via CDN,
   verifies the hash, decrypts with the key from the message.
```

**The storage only ever holds encrypted bytes,** and the key travels inside an end-to-end encrypted message, so the server stores media it cannot open. Blobs expire once downloaded by all recipients or after the retention period. Forwarding can reuse an already uploaded blob, since the forwarder holds its key, which spares both the phone's upload and the storage.

**Uploads must be resumable,** because a phone on a train will lose a 20 MB upload at 70% more often than not. Chunked uploads with per-chunk acknowledgement, or a resumable protocol such as tus, mean a dropped connection costs one chunk rather than the whole file. Downloads use HTTP range requests for the same reason. Chapter 110 covers blob storage, and Chapter 32 the CDN that serves it.

### 103.5.10 Presence, last seen, and typing

**Presence is the most expensive feature per byte in the system,** and the arithmetic shows why naive presence is impossible:

```
Broadcast every online/offline change to every contact:
  1B users x 50 state changes/day x 200 contacts
  = 10 trillion presence events/day
  ~ 115 million events/s

That is ~40x the MESSAGE rate, for information nobody is looking at.
```

**So presence is subscribed, not broadcast.** A device subscribes to a contact's presence only while that conversation is open on screen, and unsubscribes when it closes. Most users have one or zero chats open at any moment, so the fan-out collapses from 200 contacts to roughly one viewer. The presence service keeps an in-memory map from user to current subscribers and pushes changes only to them.

**Last seen is stored, not streamed.** The timestamp is written on disconnect, coalesced (writing it on every heartbeat would be millions of writes per second for a value read rarely), and read when someone opens the chat. Privacy settings that hide it are enforced at read time.

**Typing indicators are ephemeral.** They are never stored, never retried, and never queued for an offline device: if the frame is lost, nothing is lost. **Classifying each feature's delivery guarantee explicitly** (messages: durable, at-least-once; receipts: durable; typing: fire-and-forget; presence: best effort, subscription-scoped) is what stops the expensive guarantee from leaking into the cheap features.

### 103.5.11 Offline devices and push notifications

**A device with no connection cannot be pushed to over the gateway,** and mobile operating systems kill background connections to save battery. When the router finds no session for a recipient device, it sends a push notification through APNs or FCM (Chapter 122).

**The push carries nothing readable.** Under end-to-end encryption the server has no plaintext to include. The notification either wakes the app so it can connect, sync, and decrypt locally before showing a notification, or carries the encrypted envelope for an on-device extension to decrypt. Either way the push provider sees no content.

**Push is collapsed and rate limited.** Fifty messages in a busy group should not be fifty pushes that each wake the app; a collapse key per conversation and a short coalescing delay turn them into one. Push providers rate limit senders too, so a burst of wake-ups for a large group must be smoothed.

### 103.5.12 Scaling, regions, and failure handling

**Home regions.** Each user has a home region where their inboxes and session entries live. Gateways in every region accept connections, and a message for a user homed elsewhere is forwarded across the backbone to that region's router. This keeps each user's inboxes single-writer and in one place, which is what keeps ordering simple.

**Scaling, component by component:**

| Component | How it scales | Limit to watch |
|---|---|---|
| Gateways | Add servers; connections rebalance on reconnect | Connections per server, file descriptors, memory |
| Session registry | Redis Cluster, sharded by user | Connect-rate writes during storms |
| Inbox owners | Consistent-hash ring by `(user, device)` | Hot inboxes for very active accounts |
| Inbox storage | Add nodes; partitions are small | Tombstones from per-message deletes |
| Group fan-out | Kafka partitions by group, more workers | Fan-out lag for 1,024-member groups |
| Key directory | Read-heavy, cached; prekey pops are writes | Prekey exhaustion for popular devices |
| Media | Object storage and CDN | Egress cost |
| Presence | In-memory, sharded by user | Subscription churn |

**Failure handling:**

| Failure | User sees | Design response |
|---|---|---|
| Gateway crash | Brief reconnect | No messages lost: gateways hold nothing that is not durable. Jittered reconnect plus admission control |
| Inbox owner crash | Seconds of delay | Ownership moves on the ring; new owner reads max `seq` before appending; sender retries with the same `message_id` |
| Session registry shard lost | Live delivery falls back to push | Rebuilt as devices reconnect; inbox is the source of truth |
| Inbox storage node lost | Nothing | Replication factor 3, quorum writes before the tick |
| Push provider outage | Offline devices learn late | Messages wait in the inbox; delivered on next app open |
| Group fan-out lag | Some members receive late | Durable log; workers catch up; sender already has one tick |
| Region loss | Reconnect to another region | Inbox replicated cross-region; promoted region may redeliver, and clients dedupe by `message_id` |
| Deploy | Nothing visible | Gateways drain over minutes with randomised reconnect hints |

**The pattern behind the whole table:** the only state that matters is the inbox, it is durable and replicated before any tick is shown, and every other component either holds rebuildable state (registry, presence) or no state at all (gateways, routers). **A crash anywhere except storage costs latency, never messages.**

## 103.6 Architecture Diagram

```mermaid
graph TB
    D1[Sender device] -->|persistent encrypted connection| PoP[Nearest PoP<br/>DNS / anycast]
    D2[Recipient device] -->|persistent encrypted connection| PoP
    PoP --> GW[Gateways<br/>hold connections only<br/>admission control on login]
    GW <--> REG[(Session registry<br/>Redis Cluster<br/>written on connect and disconnect)]
    GW --> RT[Router<br/>stamps sender, checks device list]
    RT --> IB[Inbox owners<br/>consistent-hash by user and device<br/>single writer, assigns seq]
    IB --> IS[(Inbox store<br/>Cassandra, RF 3<br/>TTL 30 days)]
    RT -->|group send| GL[[Kafka: group fan-out log]]
    GL --> FW[Fan-out workers] --> IB
    IB -->|live delivery| GW
    IB -->|no session| PN[Push: APNs / FCM<br/>no plaintext]
    D1 -->|HTTPS| KD[Key directory<br/>identity, prekeys, device lists]
    D1 -->|HTTPS, encrypted blob| MS[(Media store + CDN)]
    D2 -->|HTTPS| MS
    GW <--> PR[Presence service<br/>subscriptions for open chats only]
```

```
  sender device                                             recipient device
       |  persistent encrypted connection (Noise / TLS)             |
       v                                                            v
   nearest PoP  ------------------------------------------------  nearest PoP
       |                                                            |
   GATEWAYS (connections only, nothing in memory that matters) <----+
       |      ^         \__ session registry (Redis): device -> gateway
       |      |              written on connect/disconnect only
       v      | live delivery
   ROUTER: overwrite sender_id, check device list, split 1:1 vs group
       |                         \
       |  one-to-one              \ group
       v                           v
   INBOX OWNERS                Kafka: group fan-out log --> fan-out workers
   (consistent hash,                                           |
    single writer per          <-------------------------------+
    (user, device), seq)
       |
   INBOX STORE (RF 3, TTL 30 days)    durable BEFORE the sender's first tick
       |
       +-- no session -> PUSH (APNs/FCM, no plaintext) -> app wakes, syncs

   side paths over HTTPS:  key directory (prekeys, device lists)
                           media: encrypted blob -> object store -> CDN
   presence: subscriptions only for chats currently open on screen
```

## 103.7 Request Flow

**A one-to-one message, recipient online:**

```mermaid
sequenceDiagram
    participant A as Alice phone
    participant G1 as Gateway A
    participant R as Router
    participant I as Inbox owner
    participant S as Inbox store
    participant G2 as Gateway B
    participant B as Bob phone

    A->>G1: SendBatch, message_id m1, 1 envelope per Bob device
    G1->>R: forward in connection order
    R->>R: set sender from session, check device list
    R->>I: appendIfAbsent for Bob device 1
    I->>S: write seq 812, quorum
    S-->>I: ok
    I-->>R: seq 812
    R-->>A: ServerAck m1, one tick
    I->>G2: deliver seq 812
    G2->>B: Envelope m1, seq 812
    B->>B: decrypt, dedupe on m1, display
    B->>G2: InboxAck up_to_seq 812
    G2->>I: ack 812
    I->>S: range delete seq up to 812
    I->>R: RECEIPT delivered m1 for Alice devices
    R-->>A: two ticks
```

**A reconnect after a gateway crash:**

```mermaid
sequenceDiagram
    participant B as Bob phone
    participant G as New gateway
    participant AD as Admission
    participant REG as Registry
    participant I as Inbox owner

    Note over B: connection lost, wait random 0 to 30 s
    B->>G: connect
    G->>AD: tryAdmit
    AD-->>G: rejected, retry after 12 s
    G-->>B: close 4029, retry after 12 s
    Note over B: backs off with jitter
    B->>G: connect again
    G->>AD: tryAdmit
    AD-->>G: admitted
    G->>REG: HSET session Bob device 1 to this gateway
    B->>G: SyncRequest after_seq 812
    G->>I: range read seq after 812, limit 200
    I-->>G: 37 envelopes
    G-->>B: envelopes
    B->>G: InboxAck up_to_seq 849
```

1. **The sender's frames are processed in connection order,** which gives per-sender ordering.
2. **The server overwrites the sender identity and checks the device list** before accepting anything.
3. **The append is durable and idempotent before the first tick,** which is the promise Section 103.1 broke.
4. **Live delivery is best effort,** because the inbox already holds the message.
5. **Acknowledgement is cumulative and deletion is one range,** so a busy inbox does not fill with tombstones.
6. **Reconnects are jittered and admitted at a controlled rate,** and sync is a pointer read, so a gateway crash is a ripple rather than a cascade.

## 103.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Gateway | Holds connections | Holds the only copy of messages | Stateless about messages; durable append before ack |
| Heartbeats | Detect dead sockets | Silent half-open connections | Client ping every 30 to 60 s, close after two misses |
| Login admission | Protects the control plane | Reconnect storm cascades | Token bucket per gateway, cheap rejection with retry hint |
| Session registry | Device to gateway map | Per-heartbeat refresh writes | Write on connect and disconnect, gateway liveness separately |
| Router | Validates and routes | Trusts client-supplied sender | Sender stamped from the session |
| Device list check | Multi-device correctness | New device silently misses messages | Reject mismatched batches |
| Inbox owner | Single writer, sequence | Two writers, inconsistent order | Consistent-hash ownership, max `seq` read on takeover |
| Idempotent append | Dedupe retries | Separate check then append loses messages | Dedupe atomic with the append |
| Inbox store | Durable queue | Tombstone build-up | Cumulative ack, range delete, read after acked position |
| Group fan-out | Expands group sends | Inline fan-out blocks the sender | Durable log, asynchronous workers |
| Sender keys | Group encryption | Encrypt per member device | One ciphertext per group message |
| Key directory | Prekeys and device lists | One-time prekey reused | Atomic pop, replenishment |
| Media path | Large payloads | Media blocking text frames | Separate HTTPS upload, encrypted blobs, resumable |
| Presence | Online status | Broadcast to all contacts | Subscribe only for open chats |
| Push | Wakes offline apps | Plaintext in push payloads | Content-free or encrypted pushes, collapse keys |

## 103.9 Production Example

**WhatsApp's own engineering talks** are the primary source for the connection tier. Their 2012 blog post reported more than two million concurrent TCP connections on a single server, and Rick Reed's Erlang Factory talks (2012 and 2014, the latter titled *That's 'Billion' with a 'B': Scaling to the Next Level at WhatsApp*) describe running Erlang on FreeBSD, tuning both the BEAM runtime and the kernel, and serving a very large user base with a small engineering team and a small server fleet. The architecture worked because the implementation capability, cheap per-connection processes, matched the problem's dominant number, concurrent connections.

**The WhatsApp Encryption Overview whitepaper** documents the Signal Protocol integration described in Section 103.5.8: identity keys, signed and one-time prekeys, the session setup, sender keys for groups, the encryption of media with per-attachment keys, and Noise Pipes for the transport. **Meta's 2021 engineering post on multi-device** explains why each device got its own identity key and why the sender encrypts for every device, which is Section 103.5.8's client fan-out and device-list check.

**Facebook Messenger's Iris**, described in Facebook's 2014 engineering post on mobile-first messaging infrastructure, is the reference for Section 103.5.6's sync model: an ordered queue of updates per user, with a separate position for each device, so a reconnecting device asks for everything after its position rather than reconstructing state.

**Signal's server is open source and written in Java**, which makes it the closest real codebase to this chapter's examples. It keeps messages for devices that have not yet fetched them in a Redis-backed cache with DynamoDB behind it, deletes them once the device acknowledges, and rejects sends whose device lists are stale, which is the same set of decisions this chapter makes.

## 103.10 Advantages

- **Deleting on delivery** turns tens of petabytes of history into a few terabytes of queue.
- **Durable append before the tick** makes every receipt a true statement.
- **Stateless gateways** make server loss a latency event, not a data loss event.
- **Per-device sequence numbers** make sync a pointer read, cheap even in a storm.
- **Single-writer inboxes** give ordering without distributed locks.
- **Client-generated message ids** make retries safe end to end.
- **Sender keys** make group sends cost one encryption and one upload.
- **End-to-end encryption** means a server compromise does not expose message content.
- **Subscription-scoped presence** removes the largest potential fan-out entirely.

## 103.11 Limitations

- **No server-side history.** A lost phone without a backup loses its conversations, and new devices see only what is sent after linking unless history is transferred device to device.
- **The server cannot search, scan, or preview content,** which pushes those features onto devices.
- **Metadata is still visible** to the server even when content is not.
- **Multi-device multiplies every send** by the number of devices on both sides.
- **Group size is bounded** by fan-out and rekeying cost.
- **Cross-sender ordering can differ between recipients** in a group.
- **Hundreds of millions of persistent connections** make deploys, failovers, and capacity planning slow and careful operations.
- **Offline messages expire,** so a device offline for longer than the retention window misses them.

## 103.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Persistent connections | Instant push, no polling load | Stateful gateways, reconnect storms | Billions of empty polls per hour |
| Delete on delivery | Tiny storage, less data to protect | No server history | A 36 PB/year archive |
| Durable append before tick | Receipts are true | A quorum write on the send path | Section 103.1's lost messages |
| Single writer per inbox | Ordering without locks | Ownership handoff on failure | Concurrent writers reorder messages |
| Client message ids | Safe retries | Clients must dedupe | Duplicates on every slow network |
| Async group fan-out | Fast tick for large groups | Members receive at slightly different times | Sender waits on 2,000 writes |
| Sender keys | One encryption per group send | Rekey on every membership change | Per-device encryption from the phone |
| Client fan-out for devices | Server never holds keys | More envelopes per send | Server-side decryption to fan out |
| Subscribed presence | Fan-out near one | Presence only for open chats | 115 million events per second |
| End-to-end encryption | Server cannot read content | No server-side features on content | Server compromise exposes everything |

The trade at the centre: **the server gives up history, content, and convenience in exchange for a small, durable, content-blind delivery system that never loses an acknowledged message.**

## 103.13 Common Mistakes

- **Acknowledging before the message is durable.**
- **Keeping undelivered messages only in gateway memory.**
- **Reconnecting without backoff and jitter,** and with no server-side admission control.
- **Health checks that fail when a shared dependency is slow,** spreading one failure across the fleet.
- **No client-generated message id,** so retries duplicate.
- **Deduplication as a separate step from the append.**
- **Ordering by client timestamps.**
- **Processing frames from one connection concurrently,** reordering a sender's messages.
- **Fanning out group messages inside the sender's request.**
- **Deleting inbox entries one at a time** in an LSM store.
- **Refreshing session TTLs on every heartbeat.**
- **Broadcasting presence to every contact.**
- **Sending media over the messaging connection.**
- **Putting plaintext in push payloads** in an encrypted system.
- **Accepting sends with a stale device list.**

## 103.14 Interview Questions

1. What exactly does each tick promise, and what must happen before each is shown?
2. How do you route a message to a user connected to one of 3,000 gateways?
3. A gateway with 250,000 connections dies. Walk through what happens and what protects the system.
4. How do you guarantee messages from one sender arrive in order?
5. A client times out and resends. How do you avoid a duplicate?
6. Why should deduplication be atomic with the inbox append?
7. How do group messages work for a 1,024-member group? Where does encryption cost go?
8. How does end-to-end encryption change what the server can do?
9. How does multi-device work, and what happens when the recipient links a new device mid-conversation?
10. Estimate storage if messages are deleted on delivery versus kept forever.
11. Why is naive presence impossible at this scale, and what replaces it?
12. How are offline devices notified without exposing message content?

## 103.15 Production Best Practices

- **Make the first tick mean durable,** with a quorum write to the recipient's inbox.
- **Keep gateways stateless about messages.** Anything in their memory must also be on disk elsewhere.
- **Generate message ids on the sending device** and dedupe on the receiving device.
- **Make the inbox append idempotent,** with deduplication inside the same write.
- **Give each inbox a single owner** that assigns sequence numbers.
- **Process each connection's frames in order.**
- **Acknowledge cumulatively and delete by range.**
- **Use full-jitter backoff on clients** and token-bucket admission on gateways.
- **Drain gateways over minutes during deploys.**
- **Write the session registry on connect and disconnect,** and track gateway liveness separately.
- **Fan out groups asynchronously** from a durable log, and cap group size by measured cost.
- **Use sender keys for groups** and rotate them on every departure.
- **Reject sends with stale device lists.**
- **Send media over HTTPS as encrypted, resumable uploads,** never over the messaging connection.
- **Scope presence to open conversations;** treat typing as fire-and-forget.
- **Keep push payloads content-free** and collapse them per conversation.
- **Classify every feature's delivery guarantee explicitly.**

## 103.16 Summary

WhatsApp-style messaging keeps one persistent, encrypted connection per online device, stores each message durably in the recipient device's inbox before acknowledging it, pushes it live when the device is connected, and deletes it once the device acknowledges. Section 103.1 shows the failures that follow from getting any part of that wrong: acknowledging messages held only in a gateway's memory lost 180,000 of them in one crash, an unjittered reconnect storm against a shared database turned that crash into a 47-minute outage for six million users, missing message identifiers produced duplicates, and concurrent processing reordered a single sender's messages.

**The arithmetic sets the shape.** At around 100 billion messages a day the system moves over a million messages per second, but the dominant numbers are hundreds of millions of concurrent connections and over half a million connects per second. Because the server deletes on delivery, the storage is a queue of a few terabytes rather than an archive growing by tens of petabytes a year, which is the single most consequential design decision. Text is a connection and routing problem; media is a bandwidth problem and travels on a separate path; presence, done naively, would be the largest fan-out in the system.

**Delivery rests on three mechanisms.** A per-device inbox with a single owner assigns sequence numbers, which provides ordering without locks and turns reconnect sync into a pointer read. Client-generated message identifiers, deduplicated atomically with the append and again on the receiving device, make retries safe from end to end, which is the only form of exactly-once that exists over this path. And the ticks are durability statements: one tick after a quorum write, two after the device acknowledges, delivered back to the sender through the same durable path.

**Groups and encryption push work to the edges.** Group sends are written once to a durable log and fanned out asynchronously, and sender keys let the phone encrypt each group message once while the server copies a single ciphertext to every member device; membership changes force rekeying, which is why group size is capped. End-to-end encryption means the server publishes keys and routes opaque bytes, and multi-device means the sender encrypts per device, with the server rejecting sends whose device list is stale. Gateways hold connections and nothing else, reconnects are jittered and admitted at a controlled rate, and every component except the inbox store holds either rebuildable state or none, so a crash anywhere else costs latency, never messages.

## 103.17 Quick Revision Notes

- **Ticks:** one = durable in recipient inbox, two = device acked, blue = read.
- **Durable before ack.** Never acknowledge what is only in memory.
- **Gateways hold connections, not messages.** Crash costs latency, never data.
- **Numbers:** ~1.2M messages/s, ~500M concurrent connections, **~580,000 connects/s**, inbox ~5 TB vs 36 PB/year if kept.
- **Per-device inbox, single owner, sequence numbers.** Sync = `seq > acked`.
- **Client `message_id`** for retries. **Dedupe atomic with append.** Receiver dedupes too.
- **Order:** process each connection's frames in order (`concatMap`). Never order by client clocks.
- **Cumulative ack, range delete** to avoid tombstone build-up.
- **Reconnect storms:** full-jitter backoff, login admission control, cheap sync, health checks independent of shared state, gradual drain on deploy.
- **Registry written on connect/disconnect only,** not per heartbeat.
- **Groups:** durable fan-out log, async workers, **sender keys** (encrypt once), rekey on leave, cap at 1,024.
- **E2EE:** identity key, signed prekey, one-time prekeys (atomic pop), X3DH then Double Ratchet. Server sees metadata only.
- **Multi-device:** client encrypts per device; server **rejects stale device lists.**
- **Media:** encrypted blob via HTTPS + CDN, key inside the message, resumable uploads.
- **Presence:** subscribe for open chats only. Typing is fire-and-forget.
- **Push:** no plaintext, collapse per conversation.

## 103.18 Mini Quiz

1. Why is acknowledging a message when it enters a gateway's memory queue wrong, even if the gateway rarely crashes?
2. A gateway holding 50,000 connections dies. Why can that take down every other gateway, and what prevents it?
3. Why must deduplication happen in the same step as the inbox append?
4. How does the design guarantee that two messages from Alice to Bob arrive in the order Alice sent them?
5. Why does deleting messages on delivery matter so much to the design?
6. Why do sender keys make large groups affordable, and what makes them expensive again?
7. Bob links a tablet. Alice's phone does not know yet and sends a message. What happens?
8. Why is presence subscribed rather than broadcast?

**Answers**

1. Because the tick is a promise to the sender that the message is safe, and a message held only in one process's memory is not safe. The sender stops retrying the moment it sees the tick, so if the gateway then crashes, nothing anywhere in the system knows the message existed, and neither the sender nor the recipient can recover it. A crash being rare does not help: with thousands of gateways, some gateway is always the one crashing, and each crash loses everything in flight on it, silently. The fix is to make the first tick follow a quorum write to the recipient's inbox, so a gateway crash afterwards loses nothing and a crash before it causes a retry with the same message identifier.

2. Because all 50,000 clients reconnect at once, and every reconnect does real work: authentication, session registration, and a sync. If clients retry immediately and the sync is an expensive query against a shared database, the database receives several times its capacity within seconds, its latency rises, and other gateways that depend on it start failing their own health checks. The load balancer then removes healthy gateways, their clients reconnect too, and the storm grows. Prevention takes four layers: clients back off with full jitter so reconnects spread over a minute, gateways admit new sessions through a token bucket and reject the excess cheaply with a retry hint, sync is a cheap range read by sequence number on one partition, and health checks do not depend on the shared dependency's latency.

3. Because a separate check creates a window in which the message is marked as seen but not yet stored. If the server records the message identifier, then crashes before the append completes, the client's retry arrives carrying the same identifier, the dedupe check says it is a duplicate, and the server acknowledges a message that was never stored. The message is lost and the sender has a tick. When the dedupe and the append are one operation on the inbox owner, either both happen or neither does, so a retry either finds the stored message and returns its sequence number, or performs the append for the first time.

4. Two properties combine. Alice's phone sends frames over one connection, and the gateway and router process that connection's frames strictly one after another, so her second message cannot be appended before her first. And Bob's device inbox has a single owner that assigns increasing sequence numbers, so the order of appends is the order of sequence numbers, and Bob's device processes envelopes in sequence order. Client timestamps play no part, because phone clocks are often wrong. What is not guaranteed is a single global order across different senders in a group, which may interleave differently for different recipients and is acceptable for chat.

5. Because it turns the storage problem from an archive into a queue. Keeping every message forever at a hundred billion a day is roughly 36 petabytes a year of data that must be stored, replicated, protected, and never lost. Deleting on delivery means the server holds only what is waiting for an offline device, which by Little's law is around a few terabytes. That makes inbox partitions small, makes replication and failover cheap, and reduces the amount of sensitive data a breach could expose. The cost is that the phone becomes the system of record for history, which is why backups and device-to-device history transfer exist as separate features.

6. Without them, the sending phone must encrypt a group message separately for every member device and upload every ciphertext, which for a large group with multiple devices per member is thousands of encryptions and uploads from a phone on a mobile network. With sender keys, each member distributes one symmetric sender key to the others once, over the existing pairwise sessions, and afterwards encrypts each group message once and uploads one ciphertext that the server copies to every member device. The cost returns on membership change: when a member leaves, every remaining member must generate and redistribute a new sender key so the departed member cannot read future messages. Both the fan-out and the rekeying scale with group size, which is why the size is capped.

7. Alice's phone encrypts envelopes for Bob's phone and laptop and for her own other devices, but none for the tablet, because its device list is stale. The server compares the batch with Bob's registered devices, finds the tablet missing, and rejects the whole batch with a device mismatch rather than accepting part of it. Alice's phone fetches Bob's current device list, fetches a prekey bundle for the tablet, establishes a session, encrypts an additional envelope, and resends the batch with the same message identifier. Without that check, the tablet would silently miss every message sent until Alice's phone happened to refresh its list, and nobody would notice.

8. Because broadcasting every online and offline change to every contact is a fan-out larger than the messaging system itself. With a billion users changing state dozens of times a day and a couple of hundred contacts each, that is on the order of ten trillion events a day, over a hundred million per second, almost all of them delivered to people who are not looking. Presence only matters to someone who has the conversation open on screen, so devices subscribe to a contact's presence while that chat is open and unsubscribe when it closes. Fan-out drops from hundreds per change to about one, last seen is stored and read on demand, and typing indicators are treated as fire-and-forget frames with no storage at all.

## 103.19 Hands-on Exercise

**Part 1: build a gateway.** Implement a WebSocket gateway with Spring WebFlux that authenticates a device, registers it in Redis, and echoes frames. Load test it with a connection generator and record connections per server, memory per connection, and file descriptor limits.

**Part 2: lose messages, then stop.** Acknowledge sends when they enter an in-memory queue, kill the gateway mid-test, and count lost messages. Move the acknowledgement after a durable append to a Cassandra inbox and repeat.

**Part 3: duplicates and ordering.** Have clients retry after a short timeout without message ids and count duplicates. Add client-generated ids with atomic dedupe. Then process frames with `flatMap` and measure reordering; switch to `concatMap`.

**Part 4: cause a reconnect storm.** With 50,000 simulated clients, kill a gateway and watch a shared database during the reconnect. Add full-jitter backoff, then login admission control, and compare the peak load.

**Part 5: tombstones.** Write 100,000 messages to one inbox partition, delete them one at a time, and measure read latency. Repeat with cumulative acks and range deletes.

**Part 6: group fan-out.** Implement a 1,024-member group with inline fan-out and measure the sender's ack latency. Move fan-out behind a Kafka topic and measure again.

**Part 7: presence arithmetic.** Simulate 100,000 users with 200 contacts and realistic connect churn. Count presence events under broadcast and under subscription for open chats.

**Part 8: read the real thing.** Read the WhatsApp Encryption Overview and the Signal server source. Find where the server checks device lists and where it deletes delivered messages.

## 103.20 Further Reading

- WhatsApp, *WhatsApp Encryption Overview* (technical whitepaper), for the Signal Protocol integration, sender keys, media encryption, and Noise Pipes.
- Meta Engineering, *How WhatsApp enables multi-device capability* (2021).
- Rick Reed, *That's 'Billion' with a 'B': Scaling to the Next Level at WhatsApp*, Erlang Factory 2014, and his 2012 talk on scaling to millions of connections.
- WhatsApp's 2012 blog post on reaching two million connections on one server.
- Moxie Marlinspike and Trevor Perrin, *The X3DH Key Agreement Protocol* and *The Double Ratchet Algorithm*, Signal specifications.
- Facebook Engineering, *Building Mobile-First Infrastructure for Messenger* (2014), for the Iris per-user ordered queue.
- The Signal Server source code on GitHub, a production Java implementation of the delivery side.
- Trevor Perrin, *The Noise Protocol Framework*.
- Chapter 20 for idempotency, Chapter 24 for stateful services, Chapter 50 for consistent hashing, Chapter 53 for Kafka, Chapter 61 for backoff with jitter, Chapter 62 for admission control, Chapter 68 for transport security, Chapter 73 for WebSockets, Chapter 110 for blob storage, Chapter 112 for Slack's channel ordering, and Chapter 122 for push notifications.

---

**Next chapter: Chapter 104, Instagram.** A photo and video platform where the hard problems are not the posts themselves: a media pipeline that ingests a hundred million uploads a day, a CDN that serves them at terabits per second, feeds that must be fast even when a celebrity with tens of millions of followers posts, and counters that cannot be a single database row.
