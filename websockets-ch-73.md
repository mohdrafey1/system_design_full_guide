# Chapter 73: WebSockets

## 73.1 Problem Statement

The tracking platform's dispatch console shows every vehicle and shipment in a depot updating live: arrivals, departures, loading status, delays. 3,200 dispatchers use it, and alongside them the 40,000 warehouse devices from Chapter 24 hold WebSocket connections to the same gateway fleet of sixteen instances. Chapter 24 fixed the deploy-time reconnection storm. Five other failures arrive in the first quarter.

**Fifteen out of sixteen updates never arrive.** Shipment events come from Kafka. The first version consumed them in one consumer group, so each event went to exactly one gateway instance, which delivered it to whichever of its own local sessions had subscribed to that depot. The dispatcher watching the depot was almost always connected to a different instance. In testing there was one instance, and it worked perfectly.

**The fix burns the fleet's CPU.** Every instance is switched to its own consumer group, so every instance reads every event. At the morning peak of 30,000 events per second, each instance deserialises all 30,000 to deliver about one sixteenth of them. Gateway CPU sits at 85 percent doing work it immediately throws away.

**Ghost connections.** Dispatchers report boards that freeze: the green "live" indicator is on and nothing moves. About 6 percent of sessions are in this state at any moment. Quiet depots go minutes without an event, and corporate firewalls and carrier NATs silently drop idle flows, sending nothing to either side. The browser believes it is connected, the server believes it is connected, and the TCP connection between them no longer exists. The gateway is also holding state for 9,000 of these dead sessions.

**One slow laptop kills an instance.** A dispatcher on hotel Wi-Fi stops reading, and the server keeps writing into an unbounded per-session queue. During the morning wave, a few hundred slow clients accumulate 2.6 GB of buffered messages, and the instance runs out of memory, taking 2,700 healthy connections with it.

**Updates vanish during reconnects.** When a connection drops and the client reconnects four seconds later, it resumes with whatever is published next. Anything published during those four seconds is gone, so the board shows a vehicle as "loading" that left the depot twenty minutes ago.

**And access is never re-checked.** The JWT is passed as `?token=` in the connection URL, so it appears in every proxy access log. It is validated once at the handshake. A dispatcher whose access was revoked when they moved to another company kept receiving that depot's live data for nine days, until their laptop rebooted.

**A WebSocket is a TCP connection with a thin framing layer on top. Routing, liveness, flow control, delivery guarantees, and authorisation over time are not provided. Every one of them is your job, and Section 73.1 is what happens when nobody does it.**

## 73.2 Why This Problem Exists

**HTTP cannot push.** Request and response means the server speaks only when asked. Before WebSockets, live updates meant polling, which wastes most requests, or long polling, which holds a request open and still pays headers and a reconnect per message.

**A WebSocket is a raw pipe with no semantics.** It carries frames in both directions and nothing else: no topics, no acknowledgements, no sequence numbers, no replay. Everything Kafka or a message broker would give you (Chapters 53 to 55) has to be rebuilt if you need it.

**It is a stateful connection in a fleet designed to be stateless.** The connection lives on one instance, but the events that should flow down it are produced anywhere. Chapter 23's interchangeable instances do not apply to the thing that holds the socket, and Chapter 24's stateful patterns do.

**TCP does not tell you the peer has gone.** A connection with no traffic looks identical whether the other end is idle or vanished. Only sending something, and noticing that nothing comes back, distinguishes them.

**Every middlebox has an idle timeout,** and almost none of them tell either end when they enforce it.

**Writing to a socket is not delivering to a person.** A successful write puts bytes in a kernel buffer. Whether they reach the client, and whether the client processed them before disconnecting, is unknown unless the protocol on top says so.

**And a long-lived connection outlives the facts it was authorised on.** An HTTP request is authorised once and finishes in milliseconds. A WebSocket can live for days, and tokens expire and permissions change while it does.

## 73.3 Real World Analogy

Letters versus a phone line.

**HTTP is letters.** You write, they reply. Each exchange is complete, self-addressed and independent. If you want news, you must keep writing to ask, which is polling.

**A WebSocket is an open phone line.** Either party can speak whenever they like. That is the whole benefit, and every problem in Section 73.1 has a phone equivalent.

**The silent line.** Nobody has spoken for ten minutes. Is the other person there, or did the call drop? The only way to know is to say "are you still there?" and wait for an answer. That is a ping. Without it you can sit on a dead line for an hour.

**The switchboard.** You are connected to operator 11. A message for you arrives at operator 3. Unless operator 3 knows which operator holds your line, or shouts every message to every operator, it never reaches you. That is fan-out across a fleet.

**The listener who has stopped listening.** If you keep talking at full speed to someone who has put the phone down, your words go nowhere, and if you are writing them down to repeat later you will eventually run out of paper. That is the slow consumer.

**The dropped call.** When the line drops and you call back, whatever was said in between is lost unless one of you says "where were we?" and the other can repeat from that point. That is resume with sequence numbers.

**And the guard who checked your ID when the call began** and never checks again, even after your badge has been cancelled. That is authorisation at handshake only.

## 73.4 Simple Explanation

**A WebSocket starts as an HTTP request that asks to become something else.** The server agrees with `101 Switching Protocols`, and from then on the same TCP connection carries WebSocket frames in both directions, for as long as both sides keep it open.

**The four ways to get server updates to a client:**

| Technique | How | Latency | Cost | Direction |
|---|---|---|---|---|
| Polling | Ask every N seconds | Up to N seconds | Mostly empty requests | Client asks |
| Long polling | Ask; server holds the request until there is news | Low | Headers and a new request per message | Client asks |
| Server Sent Events (Chapter 74) | One long HTTP response streaming events | Low | One connection, plain HTTP | **Server to client only** |
| **WebSocket** | Upgraded connection, frames both ways | **Lowest** | One connection, custom protocol on top | **Both ways** |

**What you get, and what you must build:**

```
THE PROTOCOL GIVES YOU             YOU MUST BUILD
--------------------------------   ---------------------------------------
a two-way message channel          routing: which instance holds which client
text and binary frames             fan-out across the fleet
ping and pong frames               a heartbeat policy that actually uses them
a close handshake with a code      reconnect with backoff and jitter
                                   sequence numbers and resume after reconnect
                                   backpressure for slow consumers
                                   authentication that is not in a URL
                                   re-authorisation while the connection lives
```

**Use a WebSocket when the client also sends frequently** on the same channel: chat, collaborative editing, multiplayer games, a device that streams telemetry up and receives commands down. **If data only flows from server to client, Server Sent Events (Chapter 74) is usually simpler,** because it is plain HTTP and resume is built in. The dispatch console both receives updates and sends commands (assign a vehicle, hold a shipment), which is why it uses a WebSocket.

## 73.5 Technical Deep Dive

### 73.5.1 The handshake

A WebSocket begins as an ordinary HTTP/1.1 `GET` with upgrade headers (RFC 6455):

```http
GET /ws/dispatch?ticket=3f9c1e7a HTTP/1.1
Host: gateway.example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
Sec-WebSocket-Protocol: dispatch.v2
Origin: https://dispatch.example.com

HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
Sec-WebSocket-Protocol: dispatch.v2
```

**`Sec-WebSocket-Accept`** is the base64 of the SHA-1 of the client's key concatenated with the fixed GUID `258EAFA5-E914-47DA-95CA-C5AB0DC85B11`. It is not security. It proves the server understood the WebSocket handshake, so a confused HTTP server or cache cannot accidentally accept an upgrade it does not implement.

**`Sec-WebSocket-Protocol`** negotiates the application protocol on top. Use it to version your message format, so a deploy that changes the protocol can serve old and new clients side by side.

**`Origin` is the check that matters for security.** Browsers attach cookies to the handshake like any other request, and the same-origin policy does not stop a page on another site from opening a WebSocket to yours. If you authenticate by cookie and do not check `Origin`, any website the dispatcher visits can open a socket as them and read the live feed. This is **cross-site WebSocket hijacking**, and the fix is an explicit allow-list of origins at the handshake.

**After the `101`, HTTP is gone from that connection.** Proxies must explicitly support the upgrade: nginx needs `proxy_http_version 1.1` and forwarded `Upgrade` and `Connection` headers, and some older corporate proxies simply break it, which is why libraries historically fell back to long polling. WebSockets can also run over HTTP/2 (RFC 8441) and HTTP/3 (RFC 9220) using extended `CONNECT`, which lets them share a multiplexed connection, though most deployments still use HTTP/1.1 upgrade.

### 73.5.2 Frames, masking, and close codes

After the handshake, data travels as frames:

```
 0               1               2               3
+-+-+-+-+-------+-+-------------+-------------------------------+
|F|R|R|R| opcode|M| Payload len |    Extended payload length    |
|I|S|S|S|  (4)  |A|     (7)     |   (16 bits if len = 126,      |
|N|V|V|V|       |S|             |    64 bits if len = 127)      |
| |1|2|3|       |K|             |                               |
+-+-+-+-+-------+-+-------------+-------------------------------+
|   Masking key (32 bits, present only if MASK = 1)             |
+---------------------------------------------------------------+
|   Payload data                                                |
+---------------------------------------------------------------+

Overhead: 2 to 14 bytes per frame, versus hundreds of bytes of
headers per HTTP request. This is why chatty traffic is cheap.
```

| Opcode | Frame | Notes |
|---|---|---|
| `0x0` | Continuation | Later fragments of a fragmented message |
| `0x1` | Text | UTF-8, validated by the receiver |
| `0x2` | Binary | Protobuf, MessagePack, compressed blobs |
| `0x8` | Close | Carries a status code and reason |
| `0x9` | Ping | Peer must answer with a pong |
| `0xA` | Pong | Answer to a ping, or an unsolicited heartbeat |

**Every frame from client to server must be masked** with a random four-byte key. This is not encryption, since the key travels in the frame. It exists so that an attacker's script cannot place chosen bytes on the wire that a broken intermediary cache might misread as an HTTP request, which was a real attack on early drafts. Servers do not mask.

**Close codes tell the other side why,** and they decide whether a client should reconnect:

| Code | Meaning | Client should |
|---|---|---|
| 1000 | Normal closure | Not reconnect unless the user wants to |
| 1001 | Going away (server shutting down, page navigating) | Reconnect with jitter |
| 1006 | Abnormal: no close frame received | Reconnect with backoff (never sent on the wire; reported locally) |
| 1008 | Policy violation (for example, authorisation revoked) | **Not** reconnect with the same credentials |
| 1011 | Server error | Reconnect with backoff |
| 1012 | Service restart | Reconnect with jitter |
| 1013 | Try again later (overloaded) | Reconnect after a longer delay |
| 4000 to 4999 | Application-defined | Whatever your protocol defines |

**A 1006 is the signature of a dead connection,** and its frequency is one of the most useful metrics a gateway can export.

**Compression** is available through the `permessage-deflate` extension (RFC 7692). It saves bandwidth on repetitive JSON, and it costs a compression context per connection, often tens of kilobytes. At forty thousand connections that is significant memory, so measure before enabling it, or compress only large messages.

### 73.5.3 Liveness: finding out a connection is dead

Section 73.1's ghost connections exist because **TCP only detects a dead peer when it tries to send.** An idle connection whose NAT mapping has been silently dropped looks exactly like a healthy idle connection to both ends. TCP keepalive exists, but its default first probe on Linux is after two hours, far longer than any middlebox waits.

**Every hop between client and server has an idle timeout:**

| Hop | Typical default idle timeout |
|---|---|
| AWS Application Load Balancer | 60 seconds (configurable) |
| nginx `proxy_read_timeout` | 60 seconds |
| Corporate firewalls, carrier NATs | Often a few minutes; unknown and not yours to configure |
| Mobile OS when an app is backgrounded | Connection may be suspended or killed |

**The fix is a heartbeat shorter than the shortest idle timeout on the path,** sent from the server, with a deadline for the answer:

```java
@Component
public class Heartbeat {

    private static final long PING_EVERY_MS = 25_000;   // under every 60 s idle timeout
    private static final long DEAD_AFTER_MS = 60_000;   // two missed pongs plus margin

    private final SessionRegistry sessions;
    private final Clock clock;

    @Scheduled(fixedRate = PING_EVERY_MS)
    public void pingAll() {
        long now = clock.millis();
        for (TrackedSession s : sessions.all()) {
            if (now - s.lastSeenMillis() > DEAD_AFTER_MS) {
                // No pong, no message: the connection is gone even though
                // TCP has not noticed. Free the state now, not in two hours.
                s.closeQuietly(CloseStatus.SESSION_NOT_RELIABLE);
                continue;
            }
            s.sendPing();    // the browser answers pings automatically
        }
    }
}

// In the handler: any inbound frame, pong or data, proves liveness.
@Override
protected void handlePongMessage(WebSocketSession session, PongMessage message) {
    sessions.touch(session.getId(), clock.millis());
}
```

**The browser side needs its own detection,** because the JavaScript WebSocket API cannot send pings and does not expose received ones. The standard answer is an application-level rule: if no message of any kind, including a server heartbeat message, arrives within some interval, assume the connection is dead, close it, and reconnect. Without that, the browser half of Section 73.1's ghost connection stays green forever.

**Reconnect with exponential backoff and full jitter** (Chapter 61), and honour close codes: reconnect after 1001, 1006, 1011, 1012 and 1013, but not after 1008. Chapter 24 covered the server half of this, draining over minutes with jittered reconnect hints so a deploy does not return 40,000 clients at once.

### 73.5.4 Fan-out across a fleet

Section 73.1's first two failures are one design question: **an event is produced somewhere, and the connection that needs it is on one specific instance among sixteen. How does the event get there?**

| Design | How | Strength | Weakness |
|---|---|---|---|
| Broadcast | Every instance receives every event and filters | Simple, no registry | Work scales with events x instances (Section 73.1's 85 percent CPU) |
| **Topic subscription** | Each instance subscribes to the topics its local clients want | Instance receives only what it delivers | A subscription per active topic per instance |
| Registry routing | A shared map of user to instance; send to that instance directly | Precise for one-to-one messages | The registry must be kept accurate as connections move |

**Topic subscription is the usual answer for one-to-many updates** such as "everything about depot 14", and **registry routing is the usual answer for one-to-one messages** such as "a command for this specific device". Many systems run both.

**Topic subscription with Redis pub/sub,** where an instance subscribes to a depot's channel when its first local client asks for that depot, and unsubscribes when its last one leaves:

```java
@Component
public class DepotFanout {

    private final RedisMessageListenerContainer container;
    private final Map<String, Set<TrackedSession>> local = new ConcurrentHashMap<>();
    private final Map<String, MessageListener> listeners = new ConcurrentHashMap<>();

    public void subscribe(String depotId, TrackedSession session) {
        local.compute(depotId, (id, subscribers) -> {
            if (subscribers == null) {
                // First local subscriber: start receiving this depot's events.
                // This instance now gets only depots its clients care about.
                subscribers = ConcurrentHashMap.newKeySet();
                MessageListener l = (msg, pattern) -> deliver(id, msg.getBody());
                listeners.put(id, l);
                container.addMessageListener(l, new ChannelTopic("depot:" + id));
            }
            subscribers.add(session);
            return subscribers;
        });
    }

    public void unsubscribe(String depotId, TrackedSession session) {
        local.computeIfPresent(depotId, (id, subscribers) -> {
            subscribers.remove(session);
            if (!subscribers.isEmpty()) return subscribers;
            // Last local subscriber gone: stop receiving, return null to remove.
            container.removeMessageListener(listeners.remove(id), new ChannelTopic("depot:" + id));
            return null;
        });
    }

    private void deliver(String depotId, byte[] payload) {
        Set<TrackedSession> subscribers = local.getOrDefault(depotId, Set.of());
        for (TrackedSession s : subscribers) {
            s.enqueue(payload);   // bounded and non-blocking: Section 73.5.5
        }
    }
}
```

**Where the events come from:** one small relay service consumes the Kafka topic in a single consumer group, so each event is read once, and publishes it to the depot's Redis channel. The gateways never touch Kafka. That turns Section 73.1's "every instance reads all 30,000 events per second" into "each instance receives only events for depots it is currently serving".

**Redis pub/sub is fire and forget.** If an instance is disconnected from Redis for two seconds, it misses two seconds of events with no record. That is acceptable only because Section 73.5.6 adds a durable sequence and resume on top. For one-to-one routing, the registry is a key per device mapping to an instance identifier, written on connect and deleted on close, with a TTL refreshed by the heartbeat so a crashed instance's entries expire on their own.

### 73.5.5 Slow consumers and backpressure

**The server can produce faster than a client can read,** and a WebSocket has no built-in answer beyond TCP's flow control, which merely fills the kernel's send buffer and then blocks or queues in your process. Section 73.1's out-of-memory crash was an unbounded application queue behind a full socket.

**Every per-connection outbound queue must be bounded, and you must decide what happens when it fills.** Spring provides a decorator that enforces both a time limit and a buffer limit on sends:

```java
@Override
public void afterConnectionEstablished(WebSocketSession raw) {
    // Sends are serialised per session (WebSocketSession is not safe for
    // concurrent sends), and bounded in time and bytes.
    WebSocketSession session = new ConcurrentWebSocketSessionDecorator(
            raw,
            5_000,                 // a single send may block at most 5 s
            256 * 1024,            // at most 256 KB buffered for this client
            ConcurrentWebSocketSessionDecorator.OverflowStrategy.TERMINATE);

    sessions.register(raw.getId(), session, principalOf(raw));
}
```

**What to do when a client falls behind depends on the data:**

| Data | Strategy | Why |
|---|---|---|
| Latest state (vehicle position, status) | **Coalesce**: keep only the newest value per key | Old positions are worthless; the newest one is all the client needs |
| Event stream where order matters | **Disconnect** and let the client resume (Section 73.5.6) | The resume path already handles gaps correctly |
| Low-value notifications | **Drop oldest** | Losing some is acceptable |
| Everything | **Never queue without bound** | That is how one slow laptop kills 2,700 connections |

**Coalescing is the most underused of these.** A dispatcher's board needs the current status of each vehicle, not every intermediate one. A per-session map from vehicle ID to latest update, flushed whenever the socket is writable, means a slow client receives fewer, fresher messages and the server's memory per client is bounded by the number of vehicles rather than by the event rate.

### 73.5.6 Delivery guarantees: sequence numbers and resume

**A WebSocket gives you at-most-once delivery across reconnects.** Messages written while the connection was dying, and messages published while the client was reconnecting, are lost. Section 73.1's departed vehicle that still shows "loading" is the visible result.

**The fix has three parts: a sequence number on every message, a bounded replay log on the server, and a resume request from the client.**

```
server  ->  {"seq":"1733212800123-0","depot":"14","type":"VEHICLE_DEPARTED",...}
            client stores lastSeq after processing each message

connection drops, client reconnects
client  ->  {"type":"resume","depot":"14","lastSeq":"1733212800123-0"}

server: is lastSeq still inside the replay log?
  yes -> send every event after lastSeq, then continue live
  no  -> send {"type":"snapshot", ...current state of depot 14...}, then live
```

A Redis Stream per depot is a convenient replay log, because its entry IDs are ordered and serve directly as sequence numbers. The relay from Section 73.5.4 writes each event with `XADD depot:14:events MAXLEN ~ 10000 * ...` and publishes the same payload, with its ID, on the pub/sub channel.

```java
public void resume(TrackedSession session, String depotId, String lastSeq) {
    String key = "depot:" + depotId + ":events";
    RecordId last = RecordId.of(lastSeq);

    // Oldest entry still retained. If the client is older than that,
    // the gap cannot be filled from the log: send a snapshot instead.
    List<MapRecord<String, Object, Object>> oldest = redis.opsForStream()
            .range(key, Range.unbounded(), Limit.limit().count(1));

    if (oldest.isEmpty() || isBefore(last, oldest.get(0).getId())) {
        session.enqueue(snapshotService.depotSnapshot(depotId));   // includes its own seq
    } else {
        List<MapRecord<String, Object, Object>> missed = redis.opsForStream()
                .range(key, Range.rightUnbounded(Range.Bound.exclusive(lastSeq)));
        missed.forEach(r -> session.enqueue(toFrame(r)));
    }
    fanout.subscribe(depotId, session);
}

private static boolean isBefore(RecordId a, RecordId b) {
    return a.getTimestamp() < b.getTimestamp()
        || (a.getTimestamp().equals(b.getTimestamp()) && a.getSequence() < b.getSequence());
}
```

**There is a race to handle:** an event can arrive by pub/sub while the replay is being sent, and appear twice. Clients therefore **ignore any message whose sequence is not newer than their `lastSeq`**, which makes delivery at-least-once on the wire and effectively exactly-once in the client's state, the same idempotent-consumer idea as Chapter 20.

**For commands flowing up from the client,** the same reasoning applies in reverse. A command like "hold shipment TRK-48213" carries a client-generated ID, the server acknowledges it with a message referencing that ID, and the client resends unacknowledged commands after reconnecting. The server deduplicates on the ID.

### 73.5.7 Authentication and authorisation over a long connection

**Do not put long-lived tokens in the URL.** Query strings are written to access logs at every proxy and load balancer, and Section 73.1's JWTs were readable by anyone with log access. The browser WebSocket API does not allow custom headers, so the usual options are:

| Approach | How | Notes |
|---|---|---|
| **Short-lived ticket** | Client calls an authenticated REST endpoint, gets a single-use ticket valid for 30 seconds, connects with `?ticket=` | Logged value is useless after first use; the common choice |
| Auth as first message | Connect, then send the token in the first frame; server closes if it does not arrive within seconds | Token never in a URL; unauthenticated connections exist briefly |
| Cookie | Same-site session cookie sent on the handshake | **Requires a strict `Origin` check** (Section 73.5.1) |

```java
@Component
public class TicketHandshakeInterceptor implements HandshakeInterceptor {

    private final StringRedisTemplate redis;

    @Override
    public boolean beforeHandshake(ServerHttpRequest request, ServerHttpResponse response,
                                   WebSocketHandler handler, Map<String, Object> attributes) {
        String ticket = UriComponentsBuilder.fromUri(request.getURI()).build()
                .getQueryParams().getFirst("ticket");
        // GETDEL: the ticket works exactly once, so a copy in a log is worthless.
        String principal = ticket == null ? null
                : redis.opsForValue().getAndDelete("ws-ticket:" + ticket);
        if (principal == null) {
            response.setStatusCode(HttpStatus.UNAUTHORIZED);
            return false;
        }
        attributes.put("principal", principal);
        return true;
    }

    @Override
    public void afterHandshake(ServerHttpRequest request, ServerHttpResponse response,
                               WebSocketHandler handler, Exception exception) { }
}

@Configuration
@EnableWebSocket
public class WebSocketConfig implements WebSocketConfigurer {

    private final DispatchSocketHandler handler;
    private final TicketHandshakeInterceptor tickets;

    @Override
    public void registerWebSocketHandlers(WebSocketHandlerRegistry registry) {
        registry.addHandler(handler, "/ws/dispatch")
                .addInterceptors(tickets)
                .setAllowedOrigins("https://dispatch.example.com");   // the CSWSH guard
    }
}
```

**Authentication at the handshake is necessary and not sufficient.** Three more checks keep a connection honest over its lifetime:

1. **Authorise every subscription,** not only the connection. "Subscribe to depot 14" must check that this principal may see depot 14, at the moment of subscribing.
2. **Bound the session's lifetime to its credential.** Record the token's expiry at the handshake; when it passes, ask the client to refresh over the socket, and close with 1008 if it does not.
3. **Push revocations to the gateways.** When a user's access is removed, publish a revocation event; every gateway closes that principal's sessions with 1008. This is what would have ended Section 73.1's nine days of leaked data within a second.

Chapter 66 covers the authorisation model and Chapter 67 the token formats.

### 73.5.8 Capacity: what a connection costs

**An idle WebSocket costs memory, a file descriptor, and nothing else.** That is why a single well-tuned server can hold hundreds of thousands of them. The limits you hit are rarely CPU:

| Resource | Limit | Fix |
|---|---|---|
| File descriptors | Default per-process limits as low as 1,024 | Raise `ulimit -n` and the service manager's limit |
| Memory per connection | Read and write buffers, TLS state, compression context, your session object | Measure it; keep session objects small; be careful with `permessage-deflate` |
| Ephemeral ports at a proxy | A proxy talking to one backend address and port has roughly 64,000 source ports per proxy IP | More backend ports or addresses, or more proxy source IPs |
| Threads | Thread-per-connection servers hold a thread per idle socket | Non-blocking servers: Tomcat NIO, Netty, Spring WebFlux |
| Fan-out CPU | Serialising one event for thousands of subscribers | Serialise once per event, write the same bytes to every session |

**Balance by least connections,** which for once is the right metric (Chapter 30), because each connection is a long-lived unit of memory and fan-out work. And plan for the connection-level imbalance that follows every deploy and scale-out: new instances start empty and only fill as old connections churn, so draining (Chapter 24) and periodic gentle rebalancing matter.

**Terminate WebSockets on a dedicated gateway tier,** separate from your request-serving APIs. Their scaling metric is connections rather than requests per second, their deploys need slow draining, and their failure blasts out reconnection storms. Mixing them into an ordinary service gives that service all three properties.

## 73.6 Architecture Diagram

```mermaid
graph TB
    C[Dispatch consoles and devices] -->|wss, ticket auth, Origin checked| LB[L7 load balancer<br/>least connections<br/>idle timeout above heartbeat]
    LB --> G1[Gateway 1]
    LB --> G2[Gateway 2]
    LB --> GN[Gateway 16]

    K[(Kafka: shipment events)] --> R[Relay<br/>ONE consumer group]
    R -->|XADD, bounded| RS[(Redis Streams<br/>replay log per depot)]
    R -->|PUBLISH depot:14| PS[(Redis pub/sub)]

    PS -->|only depots with<br/>local subscribers| G1
    PS --> G2
    PS --> GN
    RS -.->|resume after lastSeq<br/>or snapshot| G1

    REG[(Registry: device -> gateway<br/>TTL refreshed by heartbeat)] -.-> G2
    REV[Revocation events] -.->|close with 1008| GN
```

```
 consoles, devices
       |  wss://  (short-lived ticket, Origin allow-list)
       v
 L7 LOAD BALANCER   least connections; idle timeout > heartbeat interval
       |
  +----+-----------+---------------+
  v                v               v
 GW 1            GW 2   ...      GW 16      each: bounded per-session queues,
  ^                ^               ^         25 s pings, 60 s dead deadline
  |  subscribe     |               |
  |  per depot     |               |
 REDIS PUB/SUB  <------ PUBLISH depot:14 ------+
 (only depots that local clients want)         |
                                               |
 REDIS STREAMS  <------ XADD (MAXLEN ~10000) --+--- RELAY <--- KAFKA
 (replay log: resume after lastSeq,                 one consumer group,
  or snapshot if too old)                           each event read ONCE

 REGISTRY: device -> gateway, for one-to-one commands
 REVOCATIONS: published to all gateways -> close that principal with 1008
```

## 73.7 Request Flow

A dispatcher's connection dropping and resuming without losing an update:

```mermaid
sequenceDiagram
    participant D as Dispatcher browser
    participant A as REST API
    participant G as Gateway 7
    participant RS as Redis Streams
    participant PS as Redis pub/sub

    D->>A: POST /ws-tickets (Bearer token)
    A-->>D: ticket 3f9c (single use, 30 s)
    D->>G: GET /ws/dispatch?ticket=3f9c, Upgrade
    G->>G: GETDEL ticket, check Origin
    G-->>D: 101 Switching Protocols
    D->>G: subscribe depot 14
    G->>PS: SUBSCRIBE depot:14 (first local subscriber)
    PS-->>G: event seq 120-0
    G-->>D: event seq 120-0 (client stores lastSeq)
    Note over D,G: Wi-Fi drops. Events 121-0 and 122-0 are published.
    D->>D: no message for 60 s: assume dead, reconnect with jitter
    D->>A: POST /ws-tickets
    A-->>D: ticket 8b21
    D->>G: Upgrade (may be a different gateway)
    D->>G: resume depot 14 after 120-0
    G->>RS: XRANGE depot:14:events (120-0 +
    RS-->>G: 121-0, 122-0
    G-->>D: 121-0, 122-0, then live
    Note over D: duplicates with seq <= lastSeq are ignored
```

1. **The credential in the URL is a single-use ticket,** so the access log holds nothing reusable.
2. **The gateway subscribes to the depot's channel only because a local client asked,** so it receives only relevant events.
3. **The client detects the dead connection itself,** because the browser cannot see pings.
4. **Reconnection may land on any gateway,** because nothing needed lives only on the old one.
5. **Resume replays exactly the missed events** from the durable log, or sends a snapshot if the gap is too old.
6. **Duplicates are discarded by sequence number,** making the client's state correct despite at-least-once delivery.

## 73.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Handshake | Upgrade HTTP to WebSocket | Cross-site hijacking; proxies that strip `Upgrade` | `Origin` allow-list; proxy upgrade config |
| Credential | Identify the client | Long-lived token in URL and logs | Single-use ticket or auth-as-first-message |
| Heartbeat | Detect dead connections | Ghost connections for hours | Server pings under the smallest idle timeout; client-side silence timeout |
| Close codes | Tell the peer why | Clients reconnecting after a policy close | Honour 1008; reconnect only on transient codes |
| Outbound queue | Buffer between producer and socket | Unbounded growth, out of memory | Bounded per session; coalesce, drop, or disconnect |
| Fan-out | Get events to the right instance | Single consumer group drops 15 of 16 | Topic subscription or registry routing |
| Relay | Read the event source once | Every gateway consuming everything | One consumer group; publish per topic |
| Replay log | Fill gaps after reconnect | Events lost during reconnection | Sequence numbers, bounded stream, snapshot fallback |
| Registry | Device to instance for direct messages | Stale entries after crashes | TTL refreshed by heartbeat |
| Re-authorisation | Keep access current | Revoked users still connected | Expiry-bound sessions; pushed revocations |
| Reconnect policy | Return after failure | Synchronised storms | Exponential backoff with full jitter; server drain hints |

## 73.9 Production Example

**Slack's real-time messaging architecture,** described in their 2023 engineering post, has exactly Section 73.5.4's shape. Clients hold WebSocket connections to gateway servers, which subscribe on the client's behalf to channel servers that own channels by consistent hashing (Chapter 50). A message is sent to the channel server for that channel, which pushes it to every gateway with a subscriber. Gateways are deployed across regions so a client connects nearby, and the gateway tier is separate from the request-serving API, which is Section 73.5.8's advice.

**Discord's gateway** holds millions of concurrent WebSocket connections, built on Elixir and the BEAM, and Discord has published a series of posts about scaling it: fan-out to very large guilds, managing per-session processes, and compressing gateway traffic to cut bandwidth. Their gateway protocol is also a good public reference for Section 73.5.6: it has sequence numbers, explicit heartbeats with acknowledgements, and a resume operation that replays missed events after a reconnect, falling back to a fresh session when resume is impossible.

**Figma's multiplayer editing** uses WebSockets from each client to a multiplayer server that holds the document's state, as described in their post on how their multiplayer technology works. All clients editing one document connect to the same server process, which is registry routing taken to its natural conclusion: the document is the unit of affinity.

**AWS API Gateway WebSocket APIs** externalise the registry entirely. Each connection gets a connection ID, backends send messages by posting to a management endpoint for that ID, and the service enforces an idle timeout and a maximum connection duration, which makes reconnect-and-resume a requirement rather than an option for anyone building on it.

**WhatsApp's Erlang servers,** each holding millions of long-lived connections, demonstrate Section 73.5.8's point that idle connections cost memory rather than CPU. Their mobile protocol is not WebSocket, but the economics are the same.

## 73.10 Advantages

- **True two-way, low-latency messaging** on one connection.
- **Tiny per-message overhead,** 2 to 14 bytes instead of hundreds of bytes of HTTP headers.
- **No polling waste:** the server sends only when there is something to send.
- **Works in every browser** and through most modern proxies.
- **Binary frames** carry efficient encodings such as protobuf.
- **Close codes** give a clear signal for reconnect policy.
- **Idle connections are cheap,** so very large connection counts per server are feasible.

## 73.11 Limitations

- **No delivery guarantees:** at most once across reconnects unless you build sequencing and replay.
- **No routing, topics or fan-out:** you build them, usually with a broker behind the gateways.
- **Stateful connections** complicate deploys, scaling and load balancing.
- **Silent death** requires heartbeats on both sides.
- **No built-in backpressure** beyond TCP; queues must be bounded by you.
- **The browser API cannot set headers,** complicating authentication.
- **Long-lived authorisation** must be re-checked explicitly.
- **Some proxies and networks break upgrades,** and every middlebox imposes its own idle timeout.

## 73.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| WebSocket over polling | Low latency, no wasted requests | Stateful connection tier | Most requests return "nothing new" |
| WebSocket over SSE | Client can send on the same channel | Custom protocol, no built-in resume | One-way only, but plain HTTP |
| Broadcast fan-out | No registry, simple | Work = events x instances | Must track who wants what |
| Topic subscription | Each instance gets only what it delivers | Subscription churn | Broadcast cost, or a registry |
| Sequence numbers and replay | No gaps across reconnects | A replay log and resume protocol | Silent loss during reconnection |
| Bounded queues | One client cannot exhaust memory | Slow clients are disconnected or lose data | One slow laptop kills an instance |
| Coalescing | Slow clients get fresh state cheaply | Only valid for state, not event streams | Stale backlogs |
| Short heartbeat | Dead connections found fast | Constant small traffic, mobile battery | Ghost connections |
| Dedicated gateway tier | Isolates connection-shaped scaling | Another tier to run | APIs inherit draining and storms |

The trade at the centre: **a WebSocket gives you the lowest-latency two-way channel available in a browser, and in exchange hands you every guarantee that request and response gave you for free.** It is worth it when clients genuinely talk back. When they do not, Chapter 74's Server Sent Events gives most of the benefit with far less to build.

## 73.13 Common Mistakes

- **Delivering events from one consumer group** to whichever instance happens to consume them.
- **Broadcasting every event to every instance** as the fleet grows.
- **No heartbeat,** or a heartbeat longer than the shortest idle timeout on the path.
- **Relying on server pings alone,** with no client-side silence timeout.
- **Unbounded outbound queues** per session.
- **Treating a successful write as delivery.**
- **No sequence numbers,** so reconnection silently loses events.
- **Long-lived tokens in the connection URL.**
- **No `Origin` check** with cookie authentication.
- **Authorising only at the handshake,** never at subscription or over time.
- **Reconnecting immediately and without jitter.**
- **Reconnecting after a 1008 policy close** with the same credentials, forever.
- **Hosting WebSockets inside an ordinary API service,** so its deploys drop connections.
- **Low file descriptor limits** discovered at the first traffic peak.

## 73.14 Interview Questions

1. Walk through the WebSocket handshake. What does `Sec-WebSocket-Accept` prove, and what does it not?
2. How do you deliver an event to a client connected to one of fifty gateway instances?
3. Why can a WebSocket appear connected when it is not, and how do you detect it on each side?
4. A client reconnects after five seconds. How do you ensure it misses nothing?
5. How do you handle a client that cannot read as fast as you send?
6. How do you authenticate a browser WebSocket, and why not put the JWT in the URL?
7. A user's access is revoked. How do their open connections find out?
8. When would you choose Server Sent Events over WebSockets?
9. What limits how many connections one server can hold?
10. How do you deploy a WebSocket gateway without a reconnection storm?
11. Why is least connections the right balancing algorithm here, unlike for HTTP/2?

## 73.15 Production Best Practices

- **Run a dedicated gateway tier** for WebSockets, scaled on connections.
- **Fan out by topic subscription** from a relay that reads the event source once; use a registry for one-to-one messages.
- **Server pings every 20 to 30 seconds,** under the smallest idle timeout on the path, and close sessions that miss two.
- **Client-side silence timeout** and reconnect with exponential backoff and full jitter.
- **Bound every outbound queue;** coalesce state, disconnect on stream overflow.
- **Sequence every message** and support resume from a bounded replay log, with a snapshot fallback.
- **Make client handling idempotent** by ignoring sequences already seen.
- **Authenticate with a single-use ticket** or a first-message token; never a long-lived token in a URL.
- **Check `Origin`** against an allow-list at every handshake.
- **Authorise each subscription,** bind sessions to credential expiry, and push revocations.
- **Version the message protocol** with `Sec-WebSocket-Protocol`.
- **Drain slowly on deploy** with jittered reconnect hints (Chapter 24).
- **Export connection count, 1006 rate, queue depth, resume rate and snapshot rate** per instance.
- **Raise file descriptor limits** and load test to your target connection count before launch.

## 73.16 Summary

A WebSocket turns one HTTP request into a long-lived, two-way channel. The client sends an HTTP/1.1 `GET` with upgrade headers, the server answers `101 Switching Protocols`, and from then on the connection carries small frames in both directions. That is all the protocol provides: text and binary messages, ping and pong, and a close handshake with a status code. Section 73.1 is a catalogue of what happens when a team assumes it provides more.

**Routing is the first missing piece.** An event is produced somewhere, and the connection that needs it lives on one instance among many. A single consumer group delivers each event to an arbitrary instance and loses most of them; broadcasting to every instance works but costs events times instances. The usual answer is topic subscription, where each gateway subscribes only to what its local clients want, fed by a relay that reads the source once, plus a registry for one-to-one messages.

**Liveness and flow control come next.** TCP cannot tell an idle peer from a vanished one, and middleboxes silently drop idle flows, so servers must ping below the smallest idle timeout on the path and browsers, which cannot see pings, need their own silence timeout. A slow client behind an unbounded queue will take down an instance, so every queue is bounded, with state coalesced to its latest value and event streams disconnected and resumed rather than buffered forever.

**Delivery is at most once across reconnects** unless every message carries a sequence number, the server keeps a bounded replay log, and the client resumes from its last sequence, with a snapshot when the gap is too old and duplicates discarded by sequence.

**And authorisation must last as long as the connection.** Tokens go in a single-use ticket or the first message, never a logged URL; `Origin` is checked; subscriptions are authorised individually, sessions are bound to token expiry, and revocations are pushed so access ends within a second. Built this way, a WebSocket gateway is a small distributed system of its own. When clients do not need to send, Chapter 74 offers most of the benefit for much less of that work.

## 73.17 Quick Revision Notes

- **Handshake:** HTTP/1.1 `GET` + `Upgrade: websocket` -> `101`. `Sec-WebSocket-Accept` proves understanding, not identity.
- **Check `Origin`:** cookies are sent on the handshake; without the check, any site can hijack the socket.
- **Frames:** 2 to 14 bytes overhead; text, binary, close, ping, pong. **Client frames are masked** (against cache poisoning, not for secrecy).
- **Close codes:** 1000 normal, 1001 going away, **1006 abnormal (dead connection)**, **1008 policy (do not reconnect)**, 1011 error, 1012 restart, 1013 try later.
- **TCP cannot tell idle from dead.** Server ping every 20 to 30 s; close after two misses. **Client silence timeout** too.
- **Fan-out:** relay reads Kafka once; **topic subscription** per gateway via Redis pub/sub; **registry** for one-to-one.
- **Bound every outbound queue.** Coalesce state; disconnect event streams; never unbounded.
- **At most once across reconnects** unless you add **sequence numbers + replay log + resume**, with snapshot fallback.
- **Ignore seq <= lastSeq** on the client: at-least-once on the wire, correct state in the client.
- **No long-lived tokens in URLs.** Single-use ticket or first-message auth.
- **Authorise each subscription; bind to token expiry; push revocations** (close 1008).
- **Dedicated gateway tier, least connections, slow drain, jittered reconnects.**
- **Use SSE (Chapter 74) if the client never needs to send.**

## 73.18 Mini Quiz

1. Why did fifteen of sixteen updates never arrive in Section 73.1?
2. Both ends think a connection is open, and it is not. How is that possible, and how do you fix it on each side?
3. Why is `Sec-WebSocket-Accept` not an authentication mechanism, and what is the real handshake-time security check?
4. A client reconnects after a four-second outage. What is needed so it misses nothing?
5. A dispatcher on a bad network falls behind. What should the server do?
6. Why is putting a JWT in the WebSocket URL a problem, and what replaces it?
7. Why should WebSockets live on a dedicated gateway tier?

**Answers**

1. Because the events were consumed from Kafka by one consumer group shared by all sixteen gateways, so Kafka delivered each event to exactly one instance, determined by partition assignment rather than by who needed it. That instance delivered the event only to its own local subscribers, and the dispatcher watching that depot was connected to one of the other fifteen instances most of the time, so the event was consumed, acknowledged, and dropped. It worked in testing because a single instance held every connection. The fix is to route events by interest: a relay consumes the topic once and publishes each event to a per-depot channel, and each gateway subscribes only to the depots its local clients want.

2. Because TCP detects a dead peer only when it tries to send and gets no acknowledgement, and an idle connection sends nothing. Firewalls and carrier NATs silently discard idle flows after their own timeouts, without notifying either end, so both sides keep believing in a connection that no longer has a path. On the server, send a WebSocket ping every 20 to 30 seconds, under the smallest idle timeout on the path, which both keeps middleboxes from expiring the flow and detects death when pongs stop; close the session after about two missed intervals. On the browser, which cannot send or observe pings, run an application-level silence timeout: if no message of any kind arrives within, say, 60 seconds, including the server's heartbeat messages, close and reconnect.

3. Because it is computed from a value the client chose and a public constant, so anyone can produce it. It proves only that the server understood the WebSocket protocol, preventing a non-WebSocket server or cache from accidentally accepting an upgrade. The real check is `Origin`: browsers send cookies on the handshake and do not apply the same-origin policy to WebSocket connections, so a malicious page can open a socket to your gateway with the victim's cookies. Validating `Origin` against an allow-list, alongside proper authentication of the client, is what prevents cross-site WebSocket hijacking.

4. Three things working together. Every message must carry a monotonically increasing sequence number per topic, which the client records after processing. The server must keep a bounded replay log of recent messages per topic, such as a Redis Stream capped at a few thousand entries. And on reconnect the client sends its last sequence, the server replays everything after it from the log and then continues live, or sends a full snapshot if the client's sequence has already been trimmed. Because a live event can arrive during the replay, the client also ignores anything not newer than its last sequence, so duplicates are harmless.

5. Never queue for it without bound, because that is how a few hundred slow clients exhausted an instance's memory and took down 2,700 healthy connections. Bound the per-session buffer in both bytes and send time. Then choose by data type: for state such as vehicle status, coalesce, keeping only the newest value per vehicle so the slow client receives fewer and fresher messages; for an ordered event stream, disconnect the client once its buffer overflows and let it resume from its last sequence, since the resume path already handles gaps correctly; for low-value notifications, dropping the oldest is acceptable.

6. Because URLs are logged by every proxy, load balancer and gateway on the path, so a long-lived bearer token in the query string is readable by anyone with access to those logs and can be replayed until it expires. The browser API cannot set an `Authorization` header, which is why people do it. The usual replacement is a single-use ticket: the client calls an authenticated REST endpoint, receives a random ticket valid for thirty seconds, and connects with it; the gateway deletes the ticket on first use, so a logged copy is worthless. Sending the token as the first message after connecting is the main alternative.

7. Because a connection tier differs from a request tier in every operational dimension. It scales on concurrent connections and memory, not requests per second. Its deploys must drain over minutes with jittered reconnect hints. And its failures produce reconnection storms that hit authentication and the event backplane at once. Hosting WebSockets inside an ordinary API service imposes slow drains, connection-based scaling and storm risk on all of that service's endpoints; a dedicated tier contains them and lets the request-serving services stay stateless.

## 73.19 Hands-on Exercise

**Part 1: build a gateway.** Write a Spring Boot WebSocket endpoint that lets a browser subscribe to a depot and receive events. Connect from two browser tabs and publish test events.

**Part 2: reproduce the fan-out bug.** Run three gateway instances behind a load balancer, consuming from one Kafka consumer group. Count how many events each subscriber receives. Then implement the relay and per-depot Redis channels, and confirm every subscriber receives every event.

**Part 3: create a ghost connection.** Put a proxy with a 30-second idle timeout between client and server, or drop traffic with a firewall rule without sending resets. Observe that both sides still believe they are connected. Add server pings and a client silence timeout, and measure detection time.

**Part 4: kill an instance with a slow client.** Write a client that connects and never reads. Publish at a high rate and watch heap usage on the gateway. Add `ConcurrentWebSocketSessionDecorator` with a 256 KB limit and confirm the instance stays healthy. Then implement coalescing for status messages.

**Part 5: lose and recover events.** Disconnect a client for five seconds while publishing. Count missing events. Add sequence numbers, a Redis Stream replay log and a resume message, and confirm zero loss. Shrink the stream's `MAXLEN` until resume falls back to a snapshot.

**Part 6: secure the handshake.** Implement the ticket interceptor and an `Origin` allow-list. From a page on another origin, attempt to open a socket with cookies and confirm it is rejected. Publish a revocation and confirm the affected sessions close with 1008 within a second.

**Part 7: find your limits.** Using a load generator, open connections until something fails. Record which limit you hit first (file descriptors, memory, or ephemeral ports at the proxy), fix it, and repeat.

## 73.20 Further Reading

- RFC 6455, *The WebSocket Protocol*; RFC 7692 (`permessage-deflate`); RFC 8441 and RFC 9220 (WebSockets over HTTP/2 and HTTP/3).
- Slack Engineering, *Real-time Messaging* (2023), for gateway servers, channel servers and consistent hashing.
- Discord's developer documentation for the Gateway (heartbeats, sequence numbers, resume) and Discord Engineering posts on scaling Elixir and compressing gateway traffic.
- Figma's engineering post on how its multiplayer technology works.
- AWS documentation for API Gateway WebSocket APIs, for the externalised connection registry model.
- The Spring Framework reference, WebSocket chapter, including `ConcurrentWebSocketSessionDecorator` and STOMP support.
- OWASP guidance on WebSocket security, including cross-site WebSocket hijacking.
- Chapter 24 of this book for draining connection-oriented services, Chapter 30 for balancing long-lived connections, Chapter 55 for pub/sub, Chapter 61 for backoff with jitter, Chapter 20 for idempotent consumers, and Chapters 66 and 67 for authentication and tokens.

---

**Next chapter: Chapter 74, Server Sent Events.** Most "real-time" features only need data to flow one way, from server to client. Server Sent Events does that over plain HTTP, with reconnection and resume built into the browser, and with a different set of traps: proxies that buffer the stream, a six-connection limit under HTTP/1.1, and a server implementation that can quietly hold one thread per viewer.
