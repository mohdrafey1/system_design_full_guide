# Chapter 112: Slack

## 112.1 Problem Statement

A team chat product serves 4 million daily users across 90,000 workspaces. Every client holds one WebSocket to a fleet of 120 "socket servers". When a user posts, the API writes the message to MySQL and then loops over the channel's members, looking up which socket server holds each one and sending it there. When a client connects, it calls `GET /boot`, which returns everything the client might need: every user in the workspace, every channel, and an unread count per channel.

**At 8:55 on a Monday, a deploy restarts the socket fleet. Four things go wrong in the next hour.**

**The reconnect storm.** 3.1 million clients reconnect within 90 seconds, and every one of them calls `/boot`. The largest workspace has 60,000 members and its boot payload is 28 MB, so its 45,000 online clients pull **1.26 TB in two minutes.** Database reads go from 8,000 to 400,000 per second. Boot requests time out, clients retry immediately, and the retries keep the load high long after the deploy has finished. **The outage lasts 47 minutes, and the deploy itself took four.**

**The big channel.** Once things recover, someone posts in `#announcements`, which has all 60,000 members. The API loop makes 60,000 lookups and 60,000 sends to 120 servers. **The last member sees the message 40 seconds after the first,** and every other message from that API instance queues behind it.

**The unread counts.** `/boot` computes unread counts with `COUNT(*) WHERE ts > last_read` for each of a user's channels. A user in 400 channels causes 400 queries, **and those queries are 60 percent of database load during the storm.**

**The duplicates.** On flaky mobile networks, a `POST` that times out after the server has committed is retried by the client. **The same message appears twice** in 0.3 percent of posts, and support tickets about "Slack posting my message twice" become the top complaint category.

**A chat system is not a CRUD app with a socket attached. It is a stateful real-time network whose hardest moments are not peak messaging but synchronised reconnection, where the cost of starting a session matters more than the cost of a message.** This chapter designs it.

## 112.2 Why This Problem Exists

**Persistent connections are state** (Chapter 24). A stateless HTTP fleet can be restarted one instance at a time with no client noticing. A socket fleet cannot: every restart disconnects every client on that host, and those clients all come back at once.

**Fan-out is proportional to membership, not to traffic.** One message to a 60,000-member channel is 60,000 deliveries. The write is cheap and the broadcast is not.

**Clients are caches of server state.** A chat client shows channels, members, names, avatars, unread markers, and presence. Every reconnect must bring that cache up to date, and the naive way is to resend all of it.

**Mobile networks drop connections constantly.** A phone changing from Wi-Fi to cellular reconnects. A laptop waking from sleep reconnects. Reconnection is not an edge case; it is a large share of all traffic.

**Users expect ordering and exactly-once display,** across devices, over a network that offers at-least-once delivery and no global clock.

**And tenancy is uneven.** Most workspaces are small, a few are enormous, and a design that treats "workspace" as the unit of everything has a handful of tenants that do not fit.

## 112.3 Real World Analogy

A conference centre with hundreds of meeting rooms and thousands of attendees.

**Each room has a scribe** who writes down everything said and announces it. That scribe is the **channel server**: it owns a set of rooms, and anything posted to one of its rooms goes through it.

**Attendees wear earpieces connected to relay stations on each floor.** Each relay serves the attendees near it. That is the **gateway server**: it holds the connections.

**The scribe does not call 60,000 attendees.** It tells each relay station that has at least one listener for that room, perhaps 300 stations, and each station repeats the announcement to its own listeners. **Fan-out happens in two hops, and the expensive hop is local.** Section 112.1's API called each attendee individually.

**The archive downstairs** holds the written record of every room, so latecomers can read what they missed. That is the **message store**.

**Monday morning.** The doors open at 9:00 and everybody arrives at once. In the old system, reception hands each arrival a printed directory of every attendee and every room in the building: 28 MB of paper. The queue reaches the car park. **The fix is a badge with only your own rooms on it, plus a help desk on each floor that can answer "who is this person?" when you actually need to know.** That is lazy loading behind an edge cache.

**And the doors do not open all at once.** Attendees are let in over several minutes, in a randomised order. That is jittered reconnection.

## 112.4 Simple Explanation

**Three paths, each with a different design:**

```
WRITE PATH      client -> API -> persist message -> hand to channel server
                HARD PART: idempotent, ordered within a channel

REAL-TIME PATH  channel server -> gateway servers -> client sockets
                HARD PART: fan-out to every online member in well under a second

SESSION PATH    connect -> small snapshot -> lazy load the rest -> subscribe
                HARD PART: millions reconnecting at once
```

**The ideas that make it work:**

```
PERSIST, THEN FAN OUT        a message exists once it is in the database;
                             real-time delivery is best-effort on top of that
CLIENT_MSG_ID                the client names its message, so retries are harmless
TS PER CHANNEL               a monotonic id per channel gives one order everywhere
CHANNEL -> CHANNEL SERVER    consistent hashing; one owner per channel
FAN OUT TO GATEWAYS          hundreds of servers, not tens of thousands of users
SMALL BOOT, LAZY LOAD        send what the screen needs; fetch the rest on demand
RESUME, DO NOT RELOAD        on reconnect, ask for what changed since last seen
JITTER EVERYTHING            reconnects, retries, and cache expiry
```

**The single most useful mental model:** the database is the truth and the socket is a hint. A client that misses a real-time event loses nothing, because the next time it looks at the channel it reads history from the store. That frees the real-time path to be fast and lossy, which is what lets it scale.

## 112.5 Technical Deep Dive

### 112.5.1 Requirements

**Functional:**

| Requirement | Notes |
|---|---|
| Workspaces, channels, DMs | Public and private channels; one-to-one and group DMs |
| Post, edit, delete messages | With threads (replies attached to a parent message) |
| Real-time delivery | To every online member's every connected device |
| History | Scroll back through a channel, paginated |
| Read state and unreads | Per user per channel; mention counts and badges |
| Presence and typing | Who is online, who is typing in this channel |
| Reactions, files, search | Reactions are small writes; files in object storage; per-workspace search |
| Notifications | Mobile push and email for users not actively connected (Chapter 122) |
| Shared channels | One channel visible from more than one workspace |

**Non-functional:**

| Property | Target | Why |
|---|---|---|
| Delivery latency | p99 under 500 ms sender to online recipients | The product is "real time" |
| Durability | A message acknowledged to the sender is never lost | It is a record of work |
| Ordering | One order per channel, identical on every client | Conversations must read the same for everyone |
| Exactly-once display | No duplicate messages on retry | Section 112.1's top complaint |
| Availability | 99.99 percent target for posting and reading | Teams stop working without it |
| Reconnect | A fleet restart must not cause an outage | Section 112.1's 47 minutes |
| Tenant isolation | One huge workspace must not degrade small ones | Uneven tenancy |

**Ordering is per channel, not global.** Nobody needs to know whether a message in `#eng` came before one in `#sales`. Per-channel order is cheap; global order is a bottleneck. This is the same scoping move that Chapter 103 makes per conversation.

### 112.5.2 Back of the envelope

Using Chapters 75 to 79, with round assumptions:

```
USERS AND CONNECTIONS
  Daily active users                 30 million
  Devices per active user            1.4 (desktop plus phone)
  Peak concurrent connections        ~ 60% of DAU x 1.4 ~ 25 million sockets
  Connections per gateway host       ~ 50,000 (memory and CPU for TLS, heartbeats)
  Gateway hosts at peak              25M / 50k = 500, plus headroom ~ 700

MESSAGES
  Messages per DAU per day           40
  Messages per day                   1.2 billion
  Average                            ~ 14,000 per second
  Peak (work hours, several regions) ~ 4x average ~ 55,000 per second

FAN-OUT
  Average online recipients per message, counted in devices   ~ 25
  Message deliveries at peak         55,000 x 25 ~ 1.4 million per second
  Other events (typing, reactions, presence, edits, read markers)
                                     several times the message rate
  Total socket events at peak        ~ 5 to 10 million per second
  Per gateway host                   10M / 700 ~ 14,000 events per second

STORAGE
  Message row with metadata          ~ 1 KB
  Per day                            1.2B x 1 KB = 1.2 TB
  Per year                           ~ 440 TB, ~ 1.3 PB with 3 replicas
  Files                              in object storage, sized separately

BOOT (the number that matters)
  Naive boot for a 60,000-member workspace     ~ 28 MB per client
  Lazy boot (own channels, visible users only) ~ 50 to 200 KB per client
  Fleet-wide reconnect, 25M clients over 5 minutes
     naive: impossible for the largest tenants
     lazy:  25M x 150 KB / 300 s ~ 12.5 GB/s, servable from edge caches
```

**What the numbers say:**

1. **Messages are a modest write load.** Tens of thousands per second fits a sharded relational store comfortably.
2. **Socket events are two orders of magnitude larger than messages,** so the real-time tier is where the hardware goes.
3. **Boot cost dominates incidents.** A normal day is easy; a synchronised reconnect, at naive boot sizes, is not survivable. **Shrinking the boot payload by 100x is the single most valuable optimisation in this design.**

### 112.5.3 APIs

**Writes and history over HTTPS; real-time events over a WebSocket (Chapter 73).** Slack's public Web API uses method-style names, and they are a reasonable model:

```http
POST /api/chat.postMessage
  { "channel": "C024BE91L", "text": "Deploy is green", "thread_ts": null,
    "client_msg_id": "6f1d6a8e-2b0c-4c2e-9a53-0f3b1d9a7c11" }
  -> { "ok": true, "channel": "C024BE91L", "ts": "1733212800.000200" }

GET  /api/conversations.history?channel=C024BE91L&limit=50&cursor=...
GET  /api/conversations.replies?channel=C024BE91L&ts=1733212800.000200
POST /api/conversations.mark   { "channel": "C024BE91L", "ts": "1733212800.000200" }
GET  /api/users.info?user=U012AB3CD           (lazy lookups, served via edge cache)
GET  /api/client.boot                           (small: own channels, own prefs)
```

**A real-time event on the socket:**

```json
{
  "type": "message",
  "channel": "C024BE91L",
  "user": "U012AB3CD",
  "text": "Deploy is green",
  "ts": "1733212800.000200",
  "client_msg_id": "6f1d6a8e-2b0c-4c2e-9a53-0f3b1d9a7c11",
  "event_seq": 88123
}
```

**Two fields carry the correctness of the whole system:**

- **`ts` is the message's identity within its channel,** a timestamp-shaped string that is unique and monotonic per channel. Slack's API uses exactly this: a message is addressed by `(channel, ts)`, and threads refer to their parent by `thread_ts`. It doubles as the sort key and as the pagination cursor.
- **`client_msg_id` is generated by the client before the first send,** so a retried post carries the same id and the server can recognise it. **This is Chapter 20's idempotency key, and it is the whole fix for Section 112.1's duplicates.**

### 112.5.4 Data model

**Relational, sharded.** Chat data is relational (users belong to workspaces, members belong to channels, messages belong to channels) and the write rate is moderate, so sharded MySQL or PostgreSQL is a sound choice. The design question is the shard key.

```sql
CREATE TABLE messages (
  channel_id     BIGINT       NOT NULL,
  ts_micros      BIGINT       NOT NULL,   -- the message id within the channel
  user_id        BIGINT       NOT NULL,
  thread_ts      BIGINT       NULL,       -- parent message, if this is a reply
  client_msg_id  BINARY(16)   NOT NULL,
  body           MEDIUMTEXT   NOT NULL,
  edited_at      TIMESTAMP    NULL,
  deleted        BOOLEAN      NOT NULL DEFAULT FALSE,
  PRIMARY KEY (channel_id, ts_micros),
  UNIQUE KEY uq_client_msg (channel_id, client_msg_id),
  KEY ix_thread (channel_id, thread_ts, ts_micros)
);

CREATE TABLE channel_members (
  channel_id     BIGINT  NOT NULL,
  user_id        BIGINT  NOT NULL,
  last_read_ts   BIGINT  NOT NULL DEFAULT 0,
  mention_count  INT     NOT NULL DEFAULT 0,   -- unread @-mentions, maintained on write
  muted          BOOLEAN NOT NULL DEFAULT FALSE,
  PRIMARY KEY (channel_id, user_id)
);

-- The reverse direction: "which channels is this user in?" A different
-- access pattern, so a different table with a different shard key.
CREATE TABLE user_channels (
  user_id        BIGINT  NOT NULL,
  channel_id     BIGINT  NOT NULL,
  workspace_id   BIGINT  NOT NULL,
  PRIMARY KEY (user_id, channel_id)
);
```

**Choosing the shard key** (Chapter 42):

| Shard key | Good | Bad |
|---|---|---|
| `workspace_id` | Everything for a team in one place; simple | **The largest workspaces become hot shards;** shared channels span workspaces |
| `channel_id` for messages and membership | History and posting touch one shard; big workspaces spread out | "All channels for a user" needs its own table |
| `user_id` for per-user tables | Boot and sidebar touch one shard | Fan-out queries across users are scatter-gather |

**The answer is different keys for different tables.** Messages and channel membership shard by `channel_id`. Per-user tables (`user_channels`, preferences) shard by `user_id`. Each query names its shard key, so none of them scatters. Vitess expresses this directly with per-table vindexes:

```json
{
  "sharded": true,
  "vindexes": { "hash": { "type": "hash" } },
  "tables": {
    "messages":        { "column_vindexes": [ { "column": "channel_id", "name": "hash" } ] },
    "channel_members": { "column_vindexes": [ { "column": "channel_id", "name": "hash" } ] },
    "user_channels":   { "column_vindexes": [ { "column": "user_id",    "name": "hash" } ] }
  }
}
```

**The cost is maintaining two copies of membership** (`channel_members` and `user_channels`) in different shards. Writes to both go through an outbox (Chapter 52) so they converge, and joins and leaves are rare compared with messages.

### 112.5.5 Hard part 1: the write path, ordering, and idempotency

**The order of operations is the design:**

```
1. Client generates client_msg_id, shows the message locally as "sending"
2. POST chat.postMessage
3. Server assigns ts (monotonic per channel)
4. INSERT ... with UNIQUE (channel_id, client_msg_id)
     duplicate -> return the EXISTING ts, do nothing else
5. COMMIT                                   <- the message now exists
6. Hand the event to the channel server     <- best effort, async
7. Return { ok, ts } to the client          <- client replaces "sending" with ts
```

**Persist before fan-out.** If step 6 fails, the message is still durable and every client will see it on its next history read. If fan-out happened first and the insert failed, some users would have seen a message that does not exist.

**Assigning `ts`.** It must be unique and strictly increasing within a channel, close to wall-clock time (so it reads as a timestamp), and cheap. A per-channel high-water mark in Redis does it in one atomic script:

```lua
-- KEYS[1] = "ts:" .. channel_id     ARGV[1] = now in microseconds
-- Returns max(now, last + 1): monotonic even if this host's clock is behind
-- another's, and never more than a few microseconds ahead of real time
-- under normal load.
local last = tonumber(redis.call('GET', KEYS[1]) or '0')
local now  = tonumber(ARGV[1])
local nextTs = math.max(now, last + 1)
redis.call('SET', KEYS[1], nextTs, 'EX', 86400)
return nextTs
```

**The database's primary key `(channel_id, ts_micros)` is the safety net.** If Redis loses the high-water mark (failover, eviction) and hands out a value that already exists, the insert fails with a duplicate key, and the service retries with `last + 1` read from the database. **Redis makes it fast; the unique key makes it correct.**

```java
@Service
public class MessageService {

    private final MessageRepository messages;
    private final ChannelTsAllocator tsAllocator;
    private final MembershipService membership;
    private final OutboxRepository outbox;
    private final TransactionTemplate tx;

    public MessageService(MessageRepository messages, ChannelTsAllocator tsAllocator,
                          MembershipService membership, OutboxRepository outbox,
                          PlatformTransactionManager txManager) {
        this.messages = messages;
        this.tsAllocator = tsAllocator;
        this.membership = membership;
        this.outbox = outbox;
        this.tx = new TransactionTemplate(txManager);
    }

    public PostResult post(long userId, PostMessageRequest req) {
        if (!membership.canPost(userId, req.channelId())) {
            throw new ForbiddenException("not_in_channel");
        }
        // Idempotency (Chapter 20): a retried POST with the same
        // client_msg_id returns the original ts and posts nothing.
        Optional<Message> existing =
                messages.findByChannelIdAndClientMsgId(req.channelId(), req.clientMsgId());
        if (existing.isPresent()) {
            return PostResult.duplicate(existing.get().ts());
        }

        for (int attempt = 0; attempt < 3; attempt++) {
            long ts = tsAllocator.next(req.channelId());
            try {
                Message saved = insertWithOutbox(userId, req, ts);
                return PostResult.created(saved.ts());
            } catch (DuplicateKeyException e) {
                // Two possibilities: a concurrent retry of the SAME message
                // won the race (client_msg_id collision), or the allocator
                // handed out a used ts. Distinguish and act accordingly.
                Optional<Message> raced =
                        messages.findByChannelIdAndClientMsgId(req.channelId(), req.clientMsgId());
                if (raced.isPresent()) {
                    return PostResult.duplicate(raced.get().ts());
                }
                tsAllocator.resyncFromDatabase(req.channelId());
            }
        }
        throw new ServiceUnavailableException("ts_allocation_failed");
    }

    // A TransactionTemplate rather than @Transactional on a private method:
    // Spring's proxy does not intercept calls from inside the same bean.
    private Message insertWithOutbox(long userId, PostMessageRequest req, long ts) {
        return tx.execute(status -> {
            Message m = messages.save(Message.of(req.channelId(), ts, userId,
                    req.threadTs(), req.clientMsgId(), req.text()));
            // The fan-out event is written in the same transaction, so it
            // exists if and only if the message does (Chapter 52).
            outbox.save(OutboxEvent.messagePosted(m));
            return m;
        });
    }
}
```

**On the client, the `client_msg_id` also deduplicates the real-time echo.** The sender's own devices receive the message on their sockets too. The sending device matches the incoming `client_msg_id` against its local "sending" entry and replaces it rather than displaying a second copy.

**Threads** are messages with a `thread_ts`. They live in the same channel shard, ordered by the same `ts`, and are fetched with the `ix_thread` index. Reply counts on the parent are maintained asynchronously from the outbox, because a slightly stale "14 replies" is harmless.

### 112.5.6 Hard part 2: real-time fan-out

**Section 112.1's API looped over 60,000 members.** The fix has three parts: an owner per channel, two-level fan-out, and a lossy real-time tier backed by durable history.

**Roles:**

```
GATEWAY SERVER   holds client WebSockets (tens of thousands each)
                 knows, for each local socket, which channels it subscribes to
                 deployed in many regions, close to users

CHANNEL SERVER   owns a slice of channels, chosen by consistent hashing (Chapter 50)
                 for each owned channel: the set of GATEWAYS with a subscriber
                 receives each event once, forwards it once per gateway

PRESENCE SERVER  owns presence state for a slice of users, same hashing idea
```

**Two-level fan-out, in numbers.** A message to a 60,000-member channel with 45,000 online devices spread across 600 gateways costs the channel server **600 sends**, not 45,000. Each gateway then delivers to its own local sockets from memory, which is fast because it involves no network lookups.

```java
@Component
public class ChannelServer {

    // channelId -> gateways that currently have at least one subscriber.
    private final ConcurrentMap<Long, Set<GatewayId>> subscribers = new ConcurrentHashMap<>();
    private final GatewayClient gateways;

    public ChannelServer(GatewayClient gateways) {
        this.gateways = gateways;
    }

    public void subscribe(long channelId, GatewayId gw) {
        subscribers.computeIfAbsent(channelId, id -> ConcurrentHashMap.newKeySet()).add(gw);
    }

    public void unsubscribe(long channelId, GatewayId gw) {
        subscribers.computeIfPresent(channelId, (id, set) -> {
            set.remove(gw);
            return set.isEmpty() ? null : set;     // drop empty entries
        });
    }

    /** Called by the outbox relay after the message is committed. */
    public void publish(long channelId, ChannelEvent event) {
        Set<GatewayId> targets = subscribers.getOrDefault(channelId, Set.of());
        for (GatewayId gw : targets) {
            // Asynchronous, non-blocking. A slow gateway does not delay others.
            gateways.sendAsync(gw, channelId, event);
        }
    }
}
```

```java
@Component
public class GatewayFanout {

    // channelId -> local sessions subscribed to it. Populated at connect
    // time from the user's channel list, and on join and leave.
    private final ConcurrentMap<Long, Set<ClientSession>> local = new ConcurrentHashMap<>();

    public void onChannelEvent(long channelId, ChannelEvent event) {
        byte[] frame = event.serializeOnce();          // serialise once, send many
        for (ClientSession s : local.getOrDefault(channelId, Set.of())) {
            if (!s.offer(frame, event.priority())) {
                // Bounded per-socket queue is full: this client cannot keep up.
                // Ephemeral events were already dropped; now drop the client
                // and let it resume from its last event_seq on reconnect.
                s.closeWithResume("slow_consumer");
            }
        }
    }
}
```

**Backpressure per socket.** Each session has a bounded outbound queue with priorities. **Under pressure, ephemeral events go first:** typing indicators and presence changes are dropped before messages, because a missed "Alice is typing" is harmless and a missed message is merely late (it is in history). A client too slow to drain even messages is disconnected and resumes, which is cheaper than letting its queue grow without bound and exhausting the gateway's memory.

**Routing with consistent hashing.** Every gateway and API host needs to know which channel server owns channel `C024BE91L`. A small coordination service holds the hash ring, and hosts cache it. When a channel server dies, its arc of the ring moves to neighbours, gateways re-subscribe the affected channels to the new owners, and events posted in the gap are recovered by clients from history. **Because the database is the truth, losing a channel server's in-memory state loses nothing durable.**

**Presence is the noisiest data in the system.** Every user going idle, active, or offline is an event, and in a naive design each one fans out to everyone who might display that user. **The scalable design is subscription by visibility:** a client subscribes to presence only for users currently on its screen (open DM list, visible member list), and resubscribes as the view changes. A 60,000-person workspace then generates presence traffic proportional to what people are looking at, not to its size squared.

**Very large channels get special treatment.** Above a membership threshold, typing indicators are suppressed, `@channel` and `@here` are restricted or rate-limited, and reaction counts are coalesced before broadcast. These are product decisions made because the fan-out cost of a single action grows with the channel.

### 112.5.7 Hard part 3: boot, reconnect, and the Monday morning storm

**Section 112.1's outage was a session-start problem.** Three changes fix it.

**First: a small boot, then lazy loading.** The client needs, to draw its first screen: its own user and preferences, the list of channels it belongs to with names and unread state, and the users visible in the first open channel. It does not need 60,000 user profiles.

```
NAIVE BOOT                          LAZY BOOT
every user in the workspace         own profile and prefs
every channel in the workspace      own channels only, with unread markers
every channel's member list         members of the open channel, on demand
unread counts via COUNT(*)          last_read_ts and mention_count, stored
~28 MB for the largest tenant       ~50 to 200 KB, independent of workspace size
```

**Lazy lookups go through an edge cache.** "Who is `U012AB3CD`?" is asked by thousands of clients in the same workspace. A cache tier close to users (Chapter 32 and Chapter 33), keyed by workspace and object id and invalidated by change events, answers almost all of them without touching the database. Slack published exactly this design as Flannel (Section 112.9).

**Second: resume instead of reboot.** A gateway tags each event it delivers with a per-session `event_seq`. A briefly disconnected client reconnects with its last seen sequence and the gateway, which keeps a short in-memory buffer, replays what it missed. If the buffer has rolled over, the client falls back to fetching recent history per open channel using the last `ts` it saw. **Only a client that has been away for a long time does a full boot.**

**Third: never let a fleet reconnect at once.**

```java
public final class ReconnectPolicy {

    private static final Duration BASE = Duration.ofMillis(500);
    private static final Duration CAP  = Duration.ofMinutes(2);

    /**
     * Full jitter (Chapter 61): a uniformly random delay up to an
     * exponentially growing ceiling. Spreads a fleet's reconnects
     * across the whole window instead of synchronising them.
     */
    public static Duration delayFor(int attempt, Duration serverHint) {
        if (serverHint != null) {
            // The server said when to come back (for example during a
            // drain). Honour it, with jitter so the hint itself is not
            // a synchronisation point.
            long hint = serverHint.toMillis();
            return Duration.ofMillis(hint + ThreadLocalRandom.current().nextLong(hint / 2 + 1));
        }
        long ceiling = Math.min(CAP.toMillis(),
                BASE.toMillis() * (1L << Math.min(attempt, 20)));
        return Duration.ofMillis(ThreadLocalRandom.current().nextLong(ceiling + 1));
    }
}
```

**On the server side:**

- **Drain gateways slowly during deploys.** A gateway being replaced sends its clients a "reconnect" message spread over several minutes, each with a jittered delay, instead of dropping 50,000 sockets in one second.
- **Admission control on connects and boots** (Section 62.5.5). When boot latency rises, gateways accept new connections at a fixed rate and return a `retry_after` hint to the rest. A slow queue to connect is far better than a collapsed database.
- **Boot requests are cheap to serve,** because they hit the edge cache and stored counters rather than computing anything.

**Unread state without counting.** Section 112.1 computed unread counts with `COUNT(*)` per channel. The fix is to store what the sidebar needs:

```
channel_members.last_read_ts    advanced by conversations.mark (monotonic: only forward)
channel_members.mention_count   incremented when a message mentions the user,
                                reset when they read past it
channel "latest_ts"             cached per channel, updated on post

Sidebar bold?   latest_ts > last_read_ts            (a comparison, not a count)
Badge number?   mention_count                        (stored, not computed)
Exact unread N? computed lazily for the open channel only, capped at "99+"
```

```sql
-- Mark as read: only move forward, so a stale device cannot un-read
-- messages that a newer device has already read.
UPDATE channel_members
   SET last_read_ts = GREATEST(last_read_ts, :ts),
       mention_count = CASE WHEN :ts >= :latest_mention_ts THEN 0 ELSE mention_count END
 WHERE channel_id = :channelId AND user_id = :userId;
```

**The read marker is itself an event.** When the user reads a channel on the desktop, the phone must clear its badge. The update is published to the user's own sessions through the same gateway path, so all devices converge.

### 112.5.8 Search, files, and notifications

**Search** indexes messages per workspace, partitioned so that a query routes to the shards holding that workspace (the same argument as Chapter 111's per-user mail index, with the workspace as the scope). Permissions are enforced at query time by filtering to channels the user can see, because a private channel's messages must never appear in a non-member's results. Indexing is asynchronous from the outbox.

**Files** go directly from client to object storage with a pre-signed upload URL; the message stores only a reference. Thumbnails and previews are generated asynchronously. This keeps large payloads off the API and gateway tiers entirely.

**Notifications** for users without an active desktop session go through a notification service (Chapter 122): the outbox event is evaluated against the user's preferences (mentions only, DMs, muted channels, do-not-disturb hours), and a mobile push or email is sent. **The decision needs to know whether the user is active elsewhere,** which is a presence lookup, and it is deliberately delayed by a short interval so that a user reading on their laptop is not also buzzed on their phone.

### 112.5.9 Scaling and failure handling

**Scaling each tier:**

| Tier | Scales by | Notes |
|---|---|---|
| Gateways | Adding hosts; connections are spread by the load balancer | Stateful; drained slowly |
| Channel servers | Adding hosts; consistent hashing moves a fraction of channels | In-memory state rebuilt by re-subscription |
| API | Stateless horizontal scaling (Chapter 21) | |
| Message store | Resharding by `channel_id` (Vitess splits shards online) | Chapter 42 |
| Edge cache | Adding regions and nodes | Shields the database during storms |
| Job queue | Kafka partitions, consumer groups (Chapter 53) | Outbox relay, indexing, notifications, unfurls |

**Failure handling:**

| Failure | Effect | Handling |
|---|---|---|
| Gateway host dies | ~50,000 clients disconnected | Clients reconnect with jitter and resume from `event_seq` or history |
| Channel server dies | Real-time events for its channels pause briefly | Ring reassigns; gateways resubscribe; clients recover gaps from history |
| Message shard primary fails | Posts to its channels fail for seconds | Failover (Chapter 48); clients retry with the same `client_msg_id` |
| Redis ts allocator fails | Slower posts | Fall back to `MAX(ts)+1` from the database; unique key preserves correctness |
| Edge cache cold or shrunk | Lookups fall through to the database | Request coalescing, admission control, keep the cache warm across deploys |
| Fleet-wide reconnect | Boot storm | Small boots, resume, jitter, drain, admission control |
| Region network impairment | Clients cannot reach the nearest gateways | DNS and anycast steer to another region; retries with jitter |

**The pattern behind the worst row is self-sustaining overload:** a trigger (a deploy, a cache loss, a network blip) causes slow responses, slow responses cause client retries, and the retries keep the load high after the trigger has gone. **The trigger is rarely the problem; the retry loop is.** Every defence in Section 112.5.7 is aimed at breaking that loop.

## 112.6 Architecture Diagram

```mermaid
graph TB
    C[Clients: desktop, web, mobile]

    C -->|HTTPS: post, history, mark| API[API tier<br/>stateless]
    C -->|WebSocket| GW[Gateway servers<br/>many regions<br/>hold sockets, local fan-out]
    C -->|lazy lookups| EC[Edge cache<br/>users, channels<br/>per workspace]

    API -->|insert + outbox<br/>UNIQUE client_msg_id| DB[(Message store<br/>Vitess / sharded MySQL<br/>messages by channel_id<br/>user_channels by user_id)]
    API --> TS[(Redis<br/>per-channel ts high-water)]
    EC --> DB

    DB -->|outbox relay| K[(Kafka job queue)]
    K --> CS[Channel servers<br/>consistent hash ring<br/>channel -> gateways]
    CS -->|one send per gateway| GW
    K --> IX[Search indexer] --> SI[(Search index<br/>per workspace)]
    K --> NS[Notification service] --> PN[Mobile push / email]

    GW <-->|presence subscriptions| PS[Presence servers]
    CS -.-> RM[Ring manager<br/>membership of channel servers]
    GW -.-> RM
```

```
  CLIENTS (desktop, web, mobile)
     |  HTTPS: post, history, mark          |  WebSocket                 |  lazy lookups
     v                                       v                            v
  API (stateless)                     GATEWAY SERVERS              EDGE CACHE
     |  1. ts from Redis (per channel)   (regional, ~50k sockets    (users, channels,
     |  2. INSERT, UNIQUE client_msg_id   each, local fan-out,       per workspace)
     |  3. outbox row, same txn           bounded queues)               |
     v                                       ^                            |
  MESSAGE STORE  (Vitess)                    |  one send per GATEWAY,     |
    messages, channel_members by channel_id  |  not per user              |
    user_channels by user_id  <--------------+----------------------------+
     |                                       |
     | outbox relay                          |
     v                                       |
  KAFKA ----> CHANNEL SERVERS (consistent hash ring: channel -> owner)
     |          channel -> set of gateways with subscribers
     +----> SEARCH INDEXER -> per-workspace index
     +----> NOTIFICATION SERVICE -> mobile push / email (offline users)

  PRESENCE SERVERS <-> gateways: subscribe only to users on screen

  RECONNECT: jittered backoff -> resume from event_seq -> else history since ts
             -> only long-absent clients do a (small) full boot
```

## 112.7 Request Flow

**Flow 1: posting a message to a large channel.**

```mermaid
sequenceDiagram
    participant A as Alice's laptop
    participant API as API
    participant R as Redis (ts)
    participant DB as Message store
    participant K as Kafka
    participant CS as Channel server
    participant G as Gateways (600)
    participant B as Bob's phone

    A->>A: client_msg_id = 6f1d..., show "sending"
    A->>API: chat.postMessage(C024, text, 6f1d...)
    API->>R: next ts for C024
    R-->>API: 1733212800000200
    API->>DB: INSERT message + outbox (one txn)
    DB-->>API: committed
    API-->>A: ok, ts=1733212800.000200
    DB->>K: outbox relay: message.posted
    K->>CS: owner of C024
    CS->>G: one send per subscribed gateway
    G->>B: local fan-out to subscribed sockets
    G->>A: echo to Alice's other devices
    Note over A: matches client_msg_id, replaces "sending", no duplicate
```

**Flow 2: a timed-out post is retried.**

```mermaid
sequenceDiagram
    participant A as Alice's phone
    participant API as API
    participant DB as Message store

    A->>API: chat.postMessage(..., client_msg_id=9ab4...)
    API->>DB: INSERT (commits)
    Note over A,API: response lost on a network switch
    A->>API: retry, same client_msg_id=9ab4...
    API->>DB: find by (channel, client_msg_id)
    DB-->>API: exists, ts=1733212805.000031
    API-->>A: ok, ts=1733212805.000031 (no second message)
```

**Flow 3: a gateway is drained during a deploy.**

```mermaid
sequenceDiagram
    participant G1 as Old gateway
    participant C as Client
    participant G2 as New gateway
    participant DB as Store / edge cache

    G1->>C: reconnect, retry_after 0 to 300 s (jittered per client)
    C->>C: wait the given delay
    C->>G2: connect, resume from event_seq 88123
    alt within G2's replay window or recent history
        G2-->>C: missed events
    else gap too old
        C->>DB: history since last ts per open channel
    end
    Note over C,G2: no full boot, no 28 MB payload, no storm
```

1. **The message is durable before any fan-out,** through an outbox written in the same transaction.
2. **`ts` is monotonic per channel,** fast from Redis and guaranteed unique by the primary key.
3. **Retries carry the same `client_msg_id`** and return the original `ts`.
4. **Fan-out is two-level:** the channel server sends once per gateway, and gateways fan out locally.
5. **Reconnects are spread over minutes and resume from a sequence or a `ts`,** never by reloading the workspace.

## 112.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| API tier | Posts, history, marks | Duplicates on retry | `client_msg_id` unique per channel |
| ts allocator | Per-channel order | Reused or backwards ts after failover | `max(now, last+1)`; primary key as backstop |
| Message store | Source of truth | Hot shard for huge workspaces | Shard messages by `channel_id`, not workspace |
| Outbox relay | Committed message to event | Dual write, phantom or lost events | Outbox in the same transaction (Chapter 52) |
| Channel servers | Own channels, fan out to gateways | Per-user fan-out from one process | Fan out per gateway; consistent hashing |
| Gateway servers | Hold sockets, local fan-out | Memory blow-up from slow clients | Bounded priority queues; drop ephemeral first |
| Presence servers | Online state | Quadratic presence traffic | Subscribe only to visible users |
| Edge cache | Lazy lookups | Cold cache sends a storm to the database | Warm across deploys; coalesce requests |
| Boot endpoint | First screen | Snapshot grows with workspace size | Own channels only; lazy load the rest |
| Read state | Unreads, badges | `COUNT(*)` per channel at boot | Stored `last_read_ts` and `mention_count` |
| Reconnect logic | Return after disconnect | Synchronised reconnect storm | Full jitter, server hints, slow drains |
| Search | Per-workspace index | Private messages leaked to non-members | Permission filter at query time |
| Notification service | Offline delivery | Double notifications across devices | Presence check and short delay |

## 112.9 Production Example

**Slack's engineering blog describes its real-time architecture** in terms close to Section 112.5.6: gateway servers that hold client WebSocket connections and are deployed in multiple regions near users, channel servers that own channels assigned by consistent hashing and hold in-memory state about which gateways are subscribed, presence servers for online status, and a service that manages the hash ring. A message posted through the web application is persisted first and then handed to the channel server for broadcast through the gateways. **The two-level fan-out, and the database as truth with the real-time tier on top, are the published design.**

**Flannel**, described in a 2017 Slack engineering post, is Section 112.5.7's edge cache. Slack's original real-time API started a session by returning a snapshot of the entire team, which grew with team size and became untenable for the largest customers and during reconnect storms. Flannel is an application-level cache, placed near users, that serves a much smaller boot and answers lazy lookups for users and channels, kept current by subscribing to change events. **It is the clearest published example of fixing session-start cost rather than message cost.**

**Slack migrated its datastore from MySQL sharded by workspace to Vitess** and wrote about it in 2020. Sharding by workspace had produced exactly the hot-shard problem described in Section 112.5.4 for the largest customers, and Vitess allowed different tables to be sharded by different keys, such as channel or user, and shards to be split online.

**Slack's job queue** (for work such as indexing, notifications, and link unfurling) was originally Redis-based. Slack described putting Kafka in front of it to absorb bursts durably after Redis memory exhaustion caused incidents, which is Chapter 53's buffering argument in practice.

**Two published incident reports show Section 112.5.9's self-sustaining overload.** In January 2021, on the first working day after the holidays, a surge of returning clients met cloud networking capacity that did not scale up fast enough, causing packet loss; Slack's write-up describes how the resulting slowness and the reaction of automated scaling compounded the problem. In February 2022, a routine infrastructure change reduced the effective cache capacity, cache misses sent an expensive query pattern to the database, and client retries kept the database overloaded after the original trigger was gone. **In both, the trigger was ordinary and the amplification came from retries and reconnection,** which is why reconnect and retry discipline is a first-class part of the design rather than a client detail.

**Discord**, a comparable real-time system, has published how it runs its gateway and guild processes on Elixir and the BEAM, with one process per guild coordinating fan-out to sessions, and how it handles very large servers with special fan-out paths. The shape, an owner per conversation space fanning out to connection-holding processes, is the same as Section 112.5.6.

## 112.10 Advantages

- **Persisting before fan-out** makes durability independent of the real-time tier.
- **`client_msg_id` makes retries harmless** end to end, including the sender's own echo.
- **Per-channel `ts`** gives one order on every client at the cost of one atomic increment.
- **Two-level fan-out** turns 45,000 network sends into a few hundred.
- **A lossy real-time tier backed by history** can drop, shed, and restart freely.
- **Small boots and lazy loading** make session cost independent of workspace size.
- **Resume by sequence or `ts`** makes most reconnects nearly free.
- **Sharding by channel and by user** keeps every query on one shard and spreads the largest tenants.

## 112.11 Limitations

- **Stateful gateways and channel servers** need careful deploys and drains.
- **Two membership tables** in different shards must be kept consistent asynchronously.
- **Real-time delivery is best-effort,** so clients must implement gap detection and history catch-up correctly.
- **Very large channels still cost** proportionally to their online membership, and need product limits.
- **Edge caches add an invalidation problem** (Chapter 34): a renamed user may appear with the old name briefly.
- **Per-channel ordering only;** cross-channel causality (a reply in another channel) is not preserved.
- **Shared channels across workspaces** complicate permissions, search, and data residency.
- **Presence by subscription** means presence for off-screen users is unknown until looked at.

## 112.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Persist then fan out | No phantom messages; durable on ack | Slightly higher latency than fan-out first | Users may see messages that do not exist |
| `client_msg_id` idempotency | No duplicates on retry | A unique index per channel | Section 112.1's duplicate posts |
| Per-channel `ts` | Total order within a channel, cheap | No global order | A global sequencer bottleneck, or no order at all |
| Two-level fan-out | Sends per gateway, not per user | Subscription state on channel servers | Per-user sends, 40-second broadcasts |
| Lossy real-time tier | Fast, sheddable, restartable | Clients must detect gaps | Real-time tier needs full durability |
| Shard by channel and user | No hot workspace shards | Duplicated membership data | The largest tenant becomes the hottest shard |
| Lazy boot plus edge cache | Boot size independent of workspace | Cache invalidation, more round trips | Section 112.1's 28 MB boots |
| Stored unread state | Sidebar without counting | Write on every mark and mention | `COUNT(*)` per channel per boot |
| Jittered reconnect and slow drains | No reconnect storm | Deploys take longer | A four-minute deploy becomes a 47-minute outage |
| Presence by subscription | Presence cost follows attention | Presence unknown for off-screen users | Presence traffic grows with workspace size squared |

The trade at the centre: **make the real-time path cheap by allowing it to be wrong, and make it safe to be wrong by keeping one durable source of truth.** Every fast, lossy component in this design is acceptable because a client can always ask the database what actually happened.

## 112.13 Common Mistakes

- **Fan-out from the API process, per user,** as in Section 112.1.
- **Broadcasting before the message is committed.**
- **No client-generated idempotency key,** so mobile retries create duplicates.
- **Server-side wall-clock timestamps as message ids,** with collisions and reordering across hosts.
- **Sharding everything by workspace,** so the largest tenants are the hottest shards.
- **A boot payload that grows with the workspace.**
- **Computing unread counts at read time.**
- **Reconnecting immediately, or with backoff but no jitter.**
- **Restarting a socket fleet all at once** instead of draining with spread-out reconnect hints.
- **Unbounded per-socket queues,** letting one slow client exhaust a gateway's memory.
- **Treating typing and presence like messages,** with the same delivery guarantees and fan-out.
- **Letting `last_read_ts` move backwards** when an older device syncs.
- **Searching without a permission filter.**

## 112.14 Interview Questions

1. Design the path from "user presses Enter" to "message appears on every member's devices". Where is the message durable?
2. How do you prevent duplicate messages when mobile clients retry?
3. How do you guarantee that all members see a channel's messages in the same order?
4. A channel has 60,000 members. How do you deliver a message to all of them in under a second?
5. What shard key would you use for messages? What about "list a user's channels"?
6. A deploy restarts every socket server. What happens, and how do you make it a non-event?
7. How do you compute unread counts and badges without counting messages?
8. How does presence scale in a 100,000-person workspace?
9. A channel server crashes. What is lost?
10. Estimate the number of WebSocket servers needed. What limits connections per host?
11. How would you design search so that private channel messages never leak?

## 112.15 Production Best Practices

- **Persist first, publish through an outbox,** and treat the real-time tier as a hint.
- **Require a client-generated `client_msg_id`** on every post and enforce it with a unique key.
- **Allocate per-channel monotonic `ts`** with a fast allocator and a database constraint as the backstop.
- **Fan out in two levels,** channel owner to gateways, gateways to sockets.
- **Bound every per-socket queue,** prioritise messages over ephemeral events, and disconnect clients that cannot keep up.
- **Shard by the access key of each table:** channel for messages and membership, user for per-user views.
- **Keep the boot payload small and constant;** lazy-load everything else through an edge cache.
- **Store read state and mention counts;** never count at read time.
- **Resume from a sequence number or last `ts`** before falling back to a full boot.
- **Use full-jitter backoff on every client reconnect and retry,** and honour server-provided delays.
- **Drain stateful tiers slowly during deploys,** and rate-limit connection admission.
- **Subscribe to presence by visibility.**
- **Monitor connect rate, boot latency, fan-out latency percentiles, gateway queue depth, and cache hit rate,** and alert on the connect rate, which is the earliest sign of a storm.

## 112.16 Summary

A team chat system looks like messages in a database plus a socket to push them. Section 112.1's design worked on a normal day and failed on a Monday morning: a four-minute deploy turned into a 47-minute outage because three million clients reconnected at once and each requested a snapshot that, for the largest workspace, was 28 MB. The same design looped over 60,000 members to deliver one announcement, counted unread messages with hundreds of queries per user, and posted duplicate messages whenever a mobile client retried.

**The write path is governed by two identifiers.** A `client_msg_id`, generated by the client before the first attempt, makes posting idempotent, so a retry after a lost response returns the original message instead of creating another. A `ts`, monotonic per channel, gives every client the same order, and it can be allocated cheaply because ordering is needed only within a channel. The message is committed with an outbox row in the same transaction before anything is broadcast, so the real-time tier can never show a message that does not exist.

**The real-time path is fast because it is allowed to lose things.** Channel servers own channels by consistent hashing and know which gateways have subscribers; gateways hold the sockets and fan out locally. A message to 45,000 online devices becomes a few hundred network sends. Per-socket queues are bounded and prioritised, typing and presence are shed first, and presence is subscribed to only for users on screen. None of this needs to be durable, because the database is the truth and any client can recover a gap from history.

**The session path is where incidents happen, and it is fixed by making sessions cheap to start.** A small boot that contains only the user's own channels and stored read state, with everything else lazy-loaded through an edge cache, makes session cost independent of workspace size. Resuming from a sequence number or a last `ts` makes most reconnects nearly free. Full-jitter backoff on clients, slow drains on deploys, and admission control on connects prevent the synchronised retry loop that, in Slack's own published incidents, turned ordinary triggers into extended outages.

**Sharding by the access key of each table, channel for messages and user for per-user views, keeps every query on one shard and stops the largest tenants from becoming the hottest shards.** That was Slack's reason for moving from workspace sharding to Vitess, and it is the general lesson: shard by how data is read, not by how it is owned.

## 112.17 Quick Revision Notes

- **Three paths:** write (idempotent, ordered), real-time (fan-out), session (boot and reconnect).
- **Persist, then fan out,** via an outbox. Database is truth; socket is a hint.
- **`client_msg_id`** from the client, unique per channel: retries are harmless.
- **`ts` monotonic per channel:** `max(now, last+1)`, primary key as backstop. No global order needed.
- **Two-level fan-out:** channel server to gateways (hundreds), gateways to sockets (local).
- **Consistent hashing** assigns channels to channel servers.
- **Bounded per-socket queues;** drop typing and presence first; disconnect slow consumers.
- **Presence by subscription** to visible users only.
- **Shard messages by `channel_id`, per-user tables by `user_id`.** Not by workspace.
- **Small boot + lazy load + edge cache.** Boot size independent of workspace size.
- **Stored `last_read_ts` and `mention_count`;** `last_read_ts` only moves forward.
- **Resume from `event_seq`, else history since last `ts`, else full boot.**
- **Full jitter on reconnects;** slow drains on deploys; admission control on connects.
- **The trigger is rarely the problem; the retry loop is.**

## 112.18 Mini Quiz

1. Why must the message be committed before it is sent to the channel server?
2. A client's `POST` times out and it retries. What makes the second attempt safe?
3. Why is ordering per channel sufficient, and how is `ts` kept monotonic?
4. How many network sends does the channel server make for a message to a 60,000-member channel?
5. Why is it acceptable for a channel server to lose all its in-memory state on a crash?
6. Why did Section 112.1's four-minute deploy cause a 47-minute outage?
7. How does the sidebar know a channel is unread without counting messages?

**Answers**

1. Because broadcast is irreversible and the insert can fail. If the event were sent first and the commit then failed, on a constraint violation, a shard failover, or a timeout, every online member would have seen a message that does not exist in history, and it would vanish on their next reload. Committing first means anything a client is shown is durable. Writing the fan-out event to an outbox table in the same transaction makes the pair atomic: the relay publishes the event if and only if the message committed, so there is neither a phantom message nor a committed message that is never announced.

2. The `client_msg_id`, which the client generated before the first attempt and sends again unchanged on the retry. The server looks up `(channel_id, client_msg_id)` and, finding the message from the first attempt, returns its original `ts` without inserting anything. A unique key on those columns covers the race where both attempts arrive concurrently: one insert wins and the other fails with a duplicate key, which the server translates into the same "already posted" response. The same id lets the sender's other devices recognise the real-time echo of a message they already display, so no duplicate appears anywhere.

3. Because users only perceive order within a conversation: nobody can tell, or cares, whether a message in one channel preceded one in another, so a global order would add a sequencing bottleneck for no visible benefit. Within a channel, `ts` is allocated as the larger of the current time in microseconds and the previous value plus one, atomically in Redis, which keeps it strictly increasing even when hosts' clocks disagree, while staying close to wall-clock time. The database primary key `(channel_id, ts)` is the backstop: if the allocator loses its state and issues a used value, the insert fails and the service resynchronises from the stored maximum rather than creating two messages with one identity.

4. One per gateway that has at least one subscriber to the channel, which is a few hundred rather than 60,000. If 45,000 member devices are online and spread across 600 gateways, the channel server sends 600 copies, and each gateway delivers to its own local sockets from an in-memory map with no further network lookups. Serialising the event once per gateway and reusing the bytes for every local socket keeps the per-recipient cost tiny. That is the difference between Section 112.1's 40-second broadcast and a sub-second one, without any change to the hardware.

5. Because nothing on the channel server is the source of truth. Its state is a cache of which gateways subscribe to which channels, plus events in flight. Every message was committed to the database before reaching it. On a crash, the hash ring assigns its channels to other servers, gateways resubscribe their local sockets' channels to the new owners, and any event lost in the gap is recovered by clients when they notice a sequence gap or open the channel and read history. Designing the real-time tier to be disposable is what allows it to be fast, in-memory, and simple.

6. Because the deploy was only the trigger. Restarting the socket fleet disconnected every client at once; every client reconnected immediately and requested a boot snapshot whose size grew with workspace size, 28 MB for the largest tenant; the database could not serve the burst, so boots timed out; and clients retried immediately, keeping the load high long after the deploy finished. The loop of slowness causing retries causing slowness sustained the outage. The fix breaks every link: slow, jittered drains so clients do not reconnect together, full-jitter backoff so retries spread out, resume instead of reboot so most reconnects cost almost nothing, a small constant-size boot served from an edge cache, and admission control that makes excess clients wait rather than collapse the database.

7. By comparing two stored values instead of counting rows. Each channel has a cached `latest_ts`, updated on every post, and each membership row has a `last_read_ts`, advanced when the user reads. The channel is bold in the sidebar when `latest_ts > last_read_ts`, which is a comparison costing nothing. The badge number comes from a stored `mention_count`, incremented at fan-out time when a message mentions the user and reset when they read past it. An exact unread count, if the product shows one, is computed lazily only for the channel being opened and capped. Section 112.1's hundreds of `COUNT(*)` queries per boot disappear entirely.

## 112.19 Hands-on Exercise

**Part 1: build the write path.** Implement `chat.postMessage` in Spring Boot over PostgreSQL or MySQL, with a `client_msg_id` unique key and a Redis Lua `ts` allocator. Fire 10,000 posts with a client that randomly drops responses and retries. Confirm zero duplicates and a strictly increasing `ts` per channel.

**Part 2: break the allocator.** Flush the Redis key mid-test so the allocator restarts from zero. Confirm the unique key rejects reused values and the service resynchronises without losing or duplicating messages.

**Part 3: naive versus two-level fan-out.** Run 20 gateway processes holding 100,000 simulated sockets in total. Deliver a message to a 50,000-member channel by per-user sends from one process, then by a channel server sending once per gateway. Measure time to last delivery.

**Part 4: slow consumers.** Make 1 percent of simulated clients read slowly. Without bounded queues, watch gateway memory grow; with bounded priority queues, confirm typing events are dropped first and slow clients are disconnected and resume correctly.

**Part 5: the boot storm.** Implement a naive `/boot` returning all users and channels for a 50,000-user workspace, then disconnect 50,000 clients at once with immediate reconnect. Measure database load and time to recover. Repeat with a small boot, lazy lookups through a cache, and full-jitter reconnect.

**Part 6: resume.** Add a per-session `event_seq` and a replay buffer on the gateway. Disconnect clients for 5 seconds, 5 minutes, and 5 hours, and verify they recover by replay, by history since last `ts`, and by full boot respectively.

**Part 7: unread state.** Replace `COUNT(*)` unread computation with `last_read_ts`, `latest_ts`, and `mention_count`. Verify that marking read on one device clears badges on another, and that an older device cannot move `last_read_ts` backwards.

**Part 8: kill a channel server.** Run three channel servers on a consistent hash ring, kill one under load, and measure how long until fan-out for its channels resumes. Confirm no committed message is missing from any client after it catches up from history.

## 112.20 Further Reading

- Slack Engineering, "Real-time Messaging" (2023), on gateway servers, channel servers, presence servers, and consistent hashing.
- Slack Engineering, "Flannel: An Application-Level Edge Cache to Make Slack Scale" (2017).
- Slack Engineering, "Scaling Datastores at Slack with Vitess" (2020).
- Slack Engineering, "Scaling Slack's Job Queue", on putting Kafka in front of Redis.
- Slack's published incident reports for January 4, 2021 and February 22, 2022.
- The Slack Web API documentation for `chat.postMessage`, `conversations.history`, and the meaning of `ts` and `thread_ts`.
- Discord Engineering posts on scaling Elixir and on handling very large servers, for a comparable design.
- The Vitess documentation on VSchema and vindexes.
- Marc Brooker's AWS Architecture Blog post "Exponential Backoff And Jitter", for the reconnect policy.
- Chapter 20 (Idempotency), Chapter 24 (Stateful Services), Chapter 42 (Sharding), Chapter 50 (Consistent Hashing), Chapter 52 (the outbox pattern), Chapter 53 (Kafka), Chapter 61 (Retry Patterns), Chapter 62 (Rate Limiting and admission control), Chapter 73 (WebSockets), Chapter 103 (WhatsApp, for one-to-one messaging), Chapter 111 (Gmail, for per-scope search), and Chapter 122 (Notification Service).

---

**Next chapter: Chapter 113, Reddit.** A system where millions of votes decide what millions of readers see: counting votes without hot rows, ranking listings that change every second, storing and rendering comment trees tens of thousands deep, and serving logged-out readers almost entirely from cache.
