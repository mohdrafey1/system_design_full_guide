# Chapter 127: Zoom

## 127.1 Problem Statement

A startup builds Huddle, a video meeting product. The first version uses WebRTC in its simplest form: every participant's browser connects directly to every other participant's browser. No media servers, no bandwidth bill. Two-person calls are excellent.

**Then customers start holding six-person stand-ups.**

```
Six participants, full mesh:
  each person SENDS their video 5 times       5 x 1.5 Mbps = 7.5 Mbps uplink
  each person RECEIVES 5 streams              5 x 1.5 Mbps = 7.5 Mbps downlink
  each laptop ENCODES its camera 5 times      (one encoder per peer connection)

Typical home broadband uplink:                about 5 to 20 Mbps, shared
```

**38% of calls with more than four participants report frozen video,** and laptops' fans spin up within a minute because each one is encoding the same camera five times. A ten-person call is unusable.

**Version 2 adds an MCU**, a server that receives every participant's stream, decodes them all, composes a grid image, and re-encodes one stream per participant. Uplink and downlink drop to one stream each. But the MCU decodes and re-encodes every stream in real time: **one meeting of ten consumes about four CPU cores**, and the compute bill exceeds revenue by a factor of three. Decoding, compositing, and re-encoding add around 200 milliseconds of latency, so people talk over each other. And everyone sees the same fixed grid, so nobody can pin a speaker.

**Version 3 replaces the MCU with an SFU**, a server that forwards packets without decoding them. Cost collapses. Then the remaining failures arrive:

- **Users in Mumbai join a meeting hosted on an SFU in Virginia.** Round trip about 250 ms, packet loss around 3% on the long path, and their audio sounds robotic.
- **A 300-person all-hands exceeds what one SFU can forward** and every participant's video stutters.
- **When an SFU process crashes, the whole meeting drops** and 40 people rejoin manually.
- **9% of enterprise users cannot connect at all,** because their corporate firewall blocks UDP.
- **One participant on hotel Wi-Fi drags everyone down:** the SFU forwards the speaker's 1.5 Mbps stream to them regardless, their link congests, and the client's keyframe requests make the speaker's encoder spike for everyone.

**Video conferencing is a routing problem under a real-time deadline.** Every packet must arrive within roughly 150 milliseconds or it is worthless, so there is no time to retransmit much, no time to buffer, and the system must adapt every stream to every receiver's network continuously. This chapter covers how WebRTC works, why the SFU won, and how a Zoom-scale system places, cascades, and protects meetings.

## 127.2 Why This Problem Exists

**The deadline is short and hard.** ITU-T G.114 recommends one-way delay under about 150 milliseconds for conversation to feel natural. A late packet is not slow data, it is lost data, because the moment it was meant to be played has passed. That is why real-time media runs over UDP with its own loss handling rather than over TCP, whose in-order retransmission causes the head-of-line blocking of Chapter 72.

**Bandwidth scales with participants, and users' links do not.** In a mesh, each participant's uplink grows linearly with meeting size; across the meeting, traffic grows quadratically. Home connections are usually asymmetric, with uplink a fraction of downlink, so the uplink is what breaks first.

**Every receiver's network is different and changing.** One participant is on fibre, another on 4G in a moving car. A single stream at a single quality is either too poor for the first or too heavy for the second. The system must deliver different qualities to different receivers of the same sender, and change them second by second.

**Encoding is expensive, decoding is cheap, and forwarding is cheapest.** Real-time video encoding is one of the most CPU-intensive things a laptop does. Any architecture that encodes more than once per sender (mesh) or decodes and re-encodes on a server (MCU) pays for it in battery or in servers.

**Networks between the two endpoints are hostile.** Most clients sit behind NAT, many behind firewalls that block UDP, and some behind proxies that permit only HTTPS. Establishing a path at all is a protocol of its own.

## 127.3 Real World Analogy

A committee of ten people in different cities needs to see each other's daily reports.

**Mesh:** every member photocopies their report nine times and posts one to each other member. Each member's local post office is overwhelmed by outgoing mail, and the photocopier runs all day. Fine for three people, absurd for ten.

**MCU:** every member sends one report to a central editorial office. The office reads all ten, writes a single combined digest, and posts the digest to everyone. Each member sends one and receives one. But the office needs a large staff of editors reading and rewriting everything, the digest takes time to produce, and everyone gets the same digest whether they wanted it or not.

**SFU:** every member sends one report to a central sorting office. The office does not read anything. It forwards copies of the sealed envelopes to whoever subscribed. **Each member sends one and receives what they chose, and the office needs only sorting machines, not editors.** The cost is that each member receives several envelopes rather than one digest.

**Simulcast** is each member sending the sorting office three editions of their report: a full edition, a summary, and a one-line headline. The office forwards the full edition to members on fast connections and the headline to members on slow ones, without ever rewriting anything itself.

**And cascading** is sorting offices in different countries exchanging one copy of each envelope between them, rather than every member posting internationally.

## 127.4 Simple Explanation

**A video meeting is many streams of real-time packets, and the design question is where streams are copied, mixed, or adapted.**

```
MESH       every client sends to every other client directly
           uplink:  (N-1) streams per client     encode: (N-1) times
           server:  none (signalling only)       works up to about 4

MCU        server decodes all, composes one picture, re-encodes per receiver
           uplink:  1 stream     downlink: 1 stream
           server:  N decodes + N encodes  ->  very CPU-heavy, adds latency

SFU        server forwards packets without decoding, chooses per receiver
           uplink:  1 stream (or 3 simulcast layers)
           downlink: up to N-1 streams, each at a quality the receiver can take
           server:  bandwidth and packet rate, almost no CPU per stream
```

**Choosing between them:**

| Situation | Topology |
|---|---|
| Two people | **Peer to peer**, falling back to a relay |
| Three or more people, general meetings | **SFU** |
| Very large meetings and webinars | **Cascaded SFUs**, forwarding only the active speakers |
| Phone dial-in, legacy room systems, one composed recording | **MCU-style mixing** for that leg only |
| Receivers with very weak devices | MCU-style composition for those receivers only |

**And the design point that Section 127.1 missed:** an SFU does not make bandwidth disappear, it moves the decision about each stream to the server. **The server must choose, for every receiver and every sender, which quality to forward, based on that receiver's measured network**, or one weak receiver degrades everyone.

## 127.5 Technical Deep Dive

### 127.5.1 Requirements

**Functional requirements** (Chapter 5):

- Schedule and join meetings by ID or link, with passcodes and waiting rooms.
- Audio and video for 2 to 1,000 participants; webinars with larger view-only audiences.
- Screen sharing, chat, reactions, raise hand.
- Gallery view and speaker view; each participant chooses their own layout.
- Mute controls, host controls, breakout rooms.
- Cloud recording, and dial-in by phone.

**Non-functional requirements** (Chapter 6):

| Property | Target | Why |
|---|---|---|
| Mouth-to-ear latency | **Under 150 ms one way** where geography allows; never above about 400 ms | Conversation breaks down beyond it |
| Join time | Under 3 s to first audio | First impressions |
| Audio continuity | **Audio is never sacrificed for video** | People tolerate frozen video, not lost words |
| Adaptation | Quality per receiver, adjusted within seconds | Networks vary and change |
| Connectivity | Works behind NAT, through UDP-blocking firewalls | Enterprise networks |
| Availability | A server failure costs seconds of interruption, not a dropped meeting | Chapter 13 |
| Security | Encrypted in transit always; end-to-end optional | Chapter 68 |

### 127.5.2 Back of the envelope

Assumptions for Huddle at scale (Chapters 75 to 79):

```
Peak concurrent participants              2 M
Average meeting size                      5   -> 400 K concurrent meetings
Video on                                  60% of participants

BITRATES (typical, VP8 or H.264 at 30 fps)
  Audio, Opus                             about 32 to 48 kbps
  Video 180p                              about 150 kbps
  Video 360p                              about 500 kbps
  Video 720p                              about 1.5 Mbps
  Simulcast sender, all three layers      about 2.2 Mbps uplink

SFU INGRESS
  1.2 M video senders x about 1.5 Mbps (not every layer always sent)
    + 2 M x 40 kbps audio                 about 1.9 Tbps

SFU EGRESS
  Each receiver: one 720p speaker + three 360p gallery tiles
    + up to three audio streams           about 3.1 Mbps
  2 M x 3.1 Mbps                          about 6.2 Tbps
  -> egress is about 3x ingress; that is the SFU's defining cost

PACKET RATE (the real SFU bottleneck)
  Average media packet about 1,000 bytes
  6.2 Tbps / 8,000 bits                   about 775 M packets/s egress
  A well-tuned SFU node, about 1 to 2 M packets/s forwarded
  -> roughly 400 to 800 SFU nodes at peak, spread across regions

THE MCU ALTERNATIVE (why it lost)
  Decoding 1.2 M video streams and encoding 2 M composed outputs,
  at roughly a core or more per 720p real-time encode
  -> on the order of millions of cores, versus hundreds of SFU nodes

RELAY (TURN)
  About 10% of participants need a relay  -> 200 K relayed sessions
  Relayed traffic passes TWICE through relay bandwidth (in and out)

RECORDING
  5% of meetings recorded, composed at about 2 Mbps
  20 K concurrent recordings x 2 Mbps     40 Gbps written
  Per recorded hour                       about 0.9 GB
```

**The estimate settles the architecture by itself.** An SFU fleet is measured in hundreds of nodes and is bound by packets per second and network egress; an MCU fleet for the same load is measured in millions of cores. **Everything else in the chapter is about making SFU forwarding adapt to each receiver.**

### 127.5.3 APIs

Meeting management is REST. Media negotiation and in-meeting control run over a signalling WebSocket (Chapter 73). Media itself runs over separate UDP (or relayed TCP) paths.

```http
POST /v1/meetings                       { "topic": "...", "start": "...", "passcode": "..." }
POST /v1/meetings/{id}/join             -> join token, assigned media servers, ICE servers
GET  /v1/meetings/{id}/participants
POST /v1/meetings/{id}/recordings       start cloud recording
```

```json
// Join response: where to send media, and how to get through NAT
{ "participantId": "p_19c",
  "signalingUrl": "wss://sig-ap-south-1.huddle.example/m/842-117-903",
  "sfu": { "region": "ap-south-1", "node": "sfu-aps1-047" },
  "iceServers": [
    { "urls": "stun:stun.huddle.example:3478" },
    { "urls": ["turn:turn-aps1.huddle.example:3478?transport=udp",
               "turns:turn-aps1.huddle.example:443?transport=tcp"],
      "username": "1735689600:p_19c", "credential": "hmac..." } ],
  "token": "eyJ..." }
```

**Signalling messages** carry the SDP offer and answer, ICE candidates, and in-meeting control:

```json
{ "type": "offer",     "sdp": "v=0\r\no=- 4611731400430051336 2 IN IP4 127.0.0.1\r\n..." }
{ "type": "candidate", "candidate": "candidate:1 1 udp 2122260223 192.168.1.20 54400 typ host" }
{ "type": "subscribe", "tracks": [ {"participant": "p_07a", "kind": "video", "maxHeight": 720},
                                   {"participant": "p_3d1", "kind": "video", "maxHeight": 180} ] }
{ "type": "activeSpeaker", "participant": "p_07a" }
{ "type": "mute", "participant": "p_3d1", "kind": "audio" }
```

**Simulcast is negotiated in SDP.** The sender declares three encodings of one camera track, each with a restriction identifier (`rid`):

```
m=video 9 UDP/TLS/RTP/SAVPF 96
a=mid:1
a=sendonly
a=rtpmap:96 VP8/90000
a=rtcp-fb:96 nack
a=rtcp-fb:96 nack pli
a=rtcp-fb:96 transport-cc
a=extmap:3 http://www.ietf.org/id/draft-holmer-rmcat-transport-wide-cc-extensions-01
a=rid:q send
a=rid:h send
a=rid:f send
a=simulcast:send q;h;f
```

### 127.5.4 Data model

```sql
-- Durable: meetings and their configuration (PostgreSQL, Chapter 37)
CREATE TABLE meetings (
    meeting_id     BIGINT PRIMARY KEY,       -- the number people type
    host_user_id   TEXT NOT NULL,
    topic          TEXT,
    passcode_hash  TEXT,
    waiting_room   BOOLEAN NOT NULL DEFAULT true,
    scheduled_at   TIMESTAMPTZ,
    settings       JSONB NOT NULL
);

CREATE TABLE recordings (
    recording_id   TEXT PRIMARY KEY,
    meeting_id     BIGINT NOT NULL,
    started_at     TIMESTAMPTZ NOT NULL,
    duration_s     INT,
    storage_key    TEXT,                     -- object storage
    status         TEXT NOT NULL             -- recording | processing | ready
);
```

```
-- Ephemeral: live meeting state (Redis, Chapter 35), TTL refreshed by heartbeats
meeting:842117903:home       -> "sfu-use1-112"        home SFU, SET NX on first join
meeting:842117903:sfus       -> { use1: sfu-use1-112, aps1: sfu-aps1-047 }   cascade members
meeting:842117903:roster     -> hash participantId -> {name, role, sfu, joinedAt}
sfu:sfu-aps1-047:load        -> { pps: 910000, egressGbps: 7.1, meetings: 2140 }
```

**Live meeting state is deliberately ephemeral.** A meeting is a few hours of soft state that is rebuilt from heartbeats if lost; putting it in a transactional database would add latency to every join and mute for no durability benefit.

### 127.5.5 High level design

```
client
  |-- HTTPS --> meeting service        create, join, auth, passcode, waiting room
  |-- WSS ----> signalling service     SDP, ICE, subscriptions, mute, roster
  |-- UDP ----> SFU (nearest region)   media: SRTP over DTLS, RTCP feedback
  |   or TCP/TLS 443 via TURN relay    when UDP is blocked
  |
SFU regions --- cascade links --- SFU regions      one copy of each stream per region
  |
  +-- recording workers      join as invisible participants, compose, upload
  +-- PSTN gateway           mixes audio for phone dial-in (MCU-style, audio only)
  +-- QoS telemetry          per-stream loss, jitter, RTT, bitrate -> analytics
```

**The design separates three planes.** The control plane (meeting service, signalling) is ordinary request-response and scales like any stateless web tier (Chapter 23). The media plane (SFUs, TURN) is stateful per meeting, bound by packets per second, and placed geographically. The derived plane (recording, telemetry) consumes media or metrics without being on the real-time path.

### 127.5.6 WebRTC in one pass

WebRTC is a set of standards that browsers and native SDKs implement. Five pieces matter for design:

```
SDP         Session Description Protocol: the offer/answer listing codecs,
            tracks, simulcast layers, and encryption fingerprints.
            Exchanged over YOUR signalling channel; WebRTC defines none.

ICE         Interactive Connectivity Establishment: gather candidate
            addresses, test pairs, pick the best one that works.
  host        the device's own address
  srflx       public address learned from a STUN server (through NAT)
  relay       an address on a TURN server that relays all media

STUN        "what is my public address?"  Cheap. Works through most NATs.
TURN        "relay my media for me."  Expensive. Works through almost anything,
            including TCP or TLS on port 443 when UDP is blocked.

DTLS-SRTP   keys are negotiated with DTLS over the media path, then media
            is encrypted with SRTP. Mandatory in WebRTC.

RTP / RTCP  RTP carries media packets with sequence numbers and timestamps.
            RTCP carries feedback: receiver reports, NACK (resend this),
            PLI (send a keyframe), and bandwidth estimates.
```

**Section 127.1's firewall failure is a TURN deployment problem.** UDP-blocked networks need a TURN server reachable over TCP or TLS on port 443, which looks like ordinary HTTPS to the firewall. It adds latency (TCP's head-of-line blocking returns), so ICE tries UDP first and falls back only when nothing else works. **TURN credentials must be short-lived**, generated per join with an HMAC as shown in the join response, so the relay cannot be used as a free open proxy.

### 127.5.7 Deep dive 1: SFU versus MCU, by the numbers

**Per-participant bandwidth for a meeting of N people, each sending video at bitrate B:**

| | Mesh | MCU | SFU | SFU with simulcast |
|---|---|---|---|---|
| Client uplink | (N - 1) x B | B | B | about 1.5 x B (three layers) |
| Client downlink | (N - 1) x B | B | up to (N - 1) x B | chosen per receiver, bounded by layout |
| Client encodes | N - 1 | 1 | 1 | 1 (three resolutions) |
| Server CPU | none | **N decodes + N encodes** | forwarding only | forwarding only |
| Added latency | none | **decode + compose + encode** | sub-millisecond forwarding | same |
| Per-receiver layout | yes | **no**, one composition | yes | yes |
| End-to-end encryption possible | yes | **no**, server must decode | yes | yes |

**Three reasons the SFU won,** and only the first is cost:

1. **Server CPU.** Forwarding a packet costs microseconds; transcoding costs a core. That is the difference between hundreds of servers and millions of cores in Section 127.5.2.
2. **Latency.** An MCU must wait for frames from every participant, decode, compose, and encode. An SFU forwards a packet the moment it arrives.
3. **Flexibility and privacy.** Each receiver chooses its own layout, and because the SFU never needs to decode media, end-to-end encryption becomes possible.

**The SFU's cost is downlink.** A gallery of 25 tiles is 25 streams to the receiver. The answer is that the receiver almost never needs 25 high-quality streams: tiles in a 5-by-5 grid are small, so the SFU forwards the 180p layer for each; and beyond a gallery's visible page, it forwards nothing at all. **The layout drives the subscription, and the subscription drives the bandwidth.**

**MCU-style mixing survives where composition is genuinely needed.** Phone dial-in needs one mixed audio stream, because a phone line carries one. Legacy hardware room systems often expect one composed video stream. And a cloud recording wants one composed file. Each of these runs as a separate participant-like process attached to the SFU, so the cost is paid only for those legs.

**Audio is often mixed even in SFU systems**, or more precisely, selected: forwarding every participant's audio in a 300-person meeting is wasteful when at most three people talk at once. The SFU reads the audio level that clients attach to each packet as an RTP header extension and forwards only the loudest few streams, which needs no decoding.

### 127.5.8 Deep dive 2: Adapting every stream to every receiver

**Section 127.1's hotel Wi-Fi participant** shows the core problem: one sender, many receivers, very different networks. Three mechanisms cooperate.

**1. Simulcast or SVC on the sender.** With simulcast, the sender encodes the camera three times at different resolutions and sends all three; the SFU picks one per receiver. With SVC (scalable video coding), the sender produces one layered stream, and the SFU drops enhancement layers for weak receivers. Both let the SFU change quality per receiver **without transcoding**.

| | Simulcast | SVC |
|---|---|---|
| Sender uplink | Higher (independent encodes) | Lower (layers share data) |
| Sender CPU | Three encodes | One layered encode |
| Codec support | Broad (VP8, H.264, VP9, AV1) | VP9, AV1, H.264 SVC extensions |
| SFU logic | Switch between streams at keyframes | Drop layers, switch more smoothly |

**2. Bandwidth estimation per receiver.** The receiver (or the SFU, using transport-wide feedback) measures packet arrival times and loss. Rising one-way delay means a queue is building somewhere on the path, before any loss occurs. Google Congestion Control, described in an IETF draft, uses this delay gradient to estimate available bandwidth, and the transport-wide congestion control extension lets the sender side compute it from per-packet arrival feedback.

**3. Layer selection in the SFU.** For each receiver, the SFU takes the bandwidth estimate and allocates it across that receiver's subscriptions in priority order:

```java
public class SubscriberAllocator {

    public record Layer(String rid, int height, long bitrateBps) {}

    public record Subscription(String senderId, int tileHeightPx, Priority priority,
                               List<Layer> availableLayers) {}

    public enum Priority { SCREEN_SHARE, ACTIVE_SPEAKER, PINNED, GALLERY }

    private static final long AUDIO_RESERVE_BPS = 120_000;   // audio is never starved

    /** Decide which layer of each sender this receiver gets. */
    public Map<String, Optional<Layer>> allocate(long estimatedBps, List<Subscription> subs) {
        long budget = Math.max(0, estimatedBps - AUDIO_RESERVE_BPS);
        Map<String, Optional<Layer>> result = new LinkedHashMap<>();

        List<Subscription> ordered = subs.stream()
                .sorted(Comparator.comparing(Subscription::priority))
                .toList();

        // Pass 1: give everyone the lowest layer, highest priority first,
        // so a constrained receiver still sees every visible tile.
        for (Subscription s : ordered) {
            Layer lowest = s.availableLayers().stream()
                    .min(Comparator.comparingLong(Layer::bitrateBps)).orElse(null);
            if (lowest != null && lowest.bitrateBps() <= budget) {
                result.put(s.senderId(), Optional.of(lowest));
                budget -= lowest.bitrateBps();
            } else {
                result.put(s.senderId(), Optional.empty());   // video paused for this tile
            }
        }

        // Pass 2: upgrade in priority order, never beyond what the tile can display.
        for (Subscription s : ordered) {
            Optional<Layer> current = result.get(s.senderId());
            if (current.isEmpty()) continue;
            for (Layer candidate : sortedByBitrateDesc(s.availableLayers())) {
                boolean usefulSize = candidate.height() <= s.tileHeightPx() * 1.25;
                long extra = candidate.bitrateBps() - current.get().bitrateBps();
                if (usefulSize && extra > 0 && extra <= budget) {
                    result.put(s.senderId(), Optional.of(candidate));
                    budget -= extra;
                    break;
                }
            }
        }
        return result;
    }

    private static List<Layer> sortedByBitrateDesc(List<Layer> layers) {
        return layers.stream().sorted(Comparator.comparingLong(Layer::bitrateBps).reversed()).toList();
    }
}
```

**Four details make this work in production:**

- **Hysteresis.** Downgrade immediately when the estimate drops, but upgrade only after the estimate has exceeded the next layer's needs by a margin for several seconds. Otherwise quality oscillates every second.
- **Switch at keyframes.** A receiver cannot start decoding a new layer mid-stream; it needs a keyframe. The SFU requests one from the sender (an RTCP PLI) and switches when it arrives. **Keyframe requests must be rate-limited per sender**, because Section 127.1's single bad receiver requesting keyframes repeatedly forced the speaker's encoder into large keyframes for everyone.
- **Pause unused layers.** If no receiver currently wants a sender's 720p layer, the SFU tells the sender to stop encoding it, saving the sender's uplink and CPU.
- **Audio first.** Audio is reserved before any video is allocated. When bandwidth collapses, video degrades to thumbnails and then stops; audio continues.

**Loss recovery under a deadline.** Retransmission only helps if it arrives in time:

```
RTT 40 ms:   NACK -> retransmit (RTX) arrives in about 40 ms. Worth it.
RTT 250 ms:  a retransmit arrives after the frame's play time. Useless.
             Use forward error correction instead: send redundant data
             (FEC, or Opus in-band FEC for audio) so the receiver can
             reconstruct a lost packet without asking.

Jitter buffer: the receiver holds packets briefly (adaptive, roughly
20 to 200 ms) to absorb arrival variation. Larger = smoother but later.
```

**This is why Section 127.1's Mumbai users suffered twice:** the long path had higher loss, and its round trip was too long for retransmissions to arrive in time. Moving the SFU closer, as the next section does, fixes both.

### 127.5.9 Deep dive 3: Placement and cascading

**Rule: every participant connects to an SFU near them.** The long-haul hop then runs between SFUs, over well-provisioned backbone links, rather than across each participant's last mile.

```
Without cascading: meeting hosted in us-east-1
  Mumbai user  --- public internet, 250 ms, 3% loss ---> SFU us-east-1

With cascading:
  Mumbai user  --- 15 ms ---> SFU ap-south-1 ===backbone===> SFU us-east-1 <--- NY users
                              one copy of each stream crosses between regions,
                              regardless of how many receivers are on each side
```

**Placement logic:**

```java
@Service
public class MeetingPlacement {

    private final StringRedisTemplate redis;
    private final SfuDirectory directory;      // live load per SFU node

    /** Returns the SFU this participant should connect to. */
    public SfuNode place(long meetingId, Region participantRegion) {
        String sfusKey = "meeting:" + meetingId + ":sfus";

        // 1. Does the meeting already have an SFU in this participant's region?
        Object existing = redis.opsForHash().get(sfusKey, participantRegion.code());
        if (existing != null && directory.isHealthy((String) existing)) {
            return directory.get((String) existing);
        }

        // 2. Choose the least-loaded healthy node in the participant's region,
        //    by packets per second, the real bottleneck.
        SfuNode chosen = directory.leastLoaded(participantRegion)
                .orElseGet(() -> directory.leastLoaded(participantRegion.nearestNeighbour())
                        .orElseThrow(() -> new NoCapacityException(participantRegion)));

        // 3. Register it atomically. If another join raced us, use theirs.
        boolean won = redis.opsForHash().putIfAbsent(sfusKey, participantRegion.code(), chosen.id());
        redis.expire(sfusKey, Duration.ofHours(2));
        if (!won) {
            return directory.get((String) redis.opsForHash().get(sfusKey, participantRegion.code()));
        }

        // 4. Tell the meeting's existing SFUs to open cascade links to the new one.
        cascadeController.link(meetingId, chosen);
        return chosen;
    }
}
```

**Large meetings need a fan-out tree, not one big SFU.** A 1,000-person meeting where every participant must receive the active speaker is 1,000 copies of the same stream. Splitting participants across several SFUs in each region, each receiving one copy from an upstream SFU, turns one hot node into a tree. **And forwarding only the last N active speakers' video** (often called "last-N") bounds what each SFU must carry regardless of meeting size: in a 1,000-person meeting, only a handful of people are on camera in anyone's view at once.

**Webinars separate speakers from audience.** Panellists use the full interactive path. Attendees receive a forwarded or composed stream through a broadcast tier with larger buffers; at very large audiences, that tier can be HTTP-based live streaming through a CDN (Chapter 108), trading a few seconds of latency for unlimited scale.

### 127.5.10 Scaling

| Pressure | Mechanism | Chapter |
|---|---|---|
| Join and control traffic | Stateless meeting and signalling services behind load balancers | 23, 30 |
| Media forwarding | SFU fleet per region, scaled by packets per second | 21 |
| Geography | Participants on the nearest SFU; cascading between regions | 32 |
| Large meetings | Fan-out tree of SFUs, last-N forwarding | 55 |
| Firewalled users | TURN over TCP/TLS 443, provisioned for doubled bandwidth | 68 |
| Deploys | Drain SFUs: no new meetings, wait for existing ones to end or migrate | 21 |
| Demand spikes | Burst capacity in public cloud alongside owned data centres | 9 |

**SFUs cannot be rolled like stateless services.** Restarting one interrupts every meeting on it. Deployment marks a node as draining, places all new meetings elsewhere, and either waits for current meetings to end or migrates them with an ICE restart during a quiet moment.

### 127.5.11 Failure handling

| Failure | Detection | Recovery |
|---|---|---|
| SFU process crashes | Clients see RTP and RTCP stop; signalling sees heartbeat loss within a few seconds | Signalling assigns a new SFU in the region; clients perform an **ICE restart** to it; media resumes in seconds; roster survives in Redis |
| Cascade link fails | Missing inter-SFU RTCP | Re-route via another region or re-link; meanwhile each side keeps local participants working |
| Whole region down | Health checks, DNS | Joins placed in the neighbouring region; existing meetings reconnect there |
| Participant's network degrades | Rising delay, loss in feedback | Bandwidth estimate drops; allocator downgrades layers, then pauses video, keeps audio |
| UDP blocked | ICE finds no UDP pair | Relay over TURN on TCP or TLS 443 |
| Keyframe storm from one receiver | Spike in PLI rate | Rate-limit keyframe requests per sender; serve the receiver a lower layer |
| Signalling service restart | WebSocket closes | Client reconnects and resumes; **media keeps flowing**, because it does not pass through signalling |
| Recording worker dies | Missing heartbeats | Restart and resume into a new segment; recordings stored as segments and stitched |

**The most important property is that control and media fail independently.** A signalling outage must not drop calls already in progress, and a media server failure must not require users to rejoin. Keeping the roster and meeting state outside the SFU (Chapter 24's externalised state) is what makes a fast ICE restart to a new node possible.

### 127.5.12 Security

**Transport encryption is mandatory in WebRTC:** media is encrypted with SRTP using keys negotiated over DTLS. But that is hop by hop. **The SFU terminates DTLS, so it can see media in the clear**, which is acceptable for most meetings and unacceptable for some.

**End-to-end encryption on top of an SFU** is possible precisely because the SFU does not need to decode media. The sender encrypts each frame's payload with a key shared only among participants, leaving enough header data for the SFU to route; the SFU forwards ciphertext. The IETF standardised this frame-level scheme as SFrame (RFC 9605), and browsers expose the hook through encoded-transform APIs. **The costs are real:** cloud recording, phone dial-in, and server-side features such as live transcription stop working, because they all require plaintext on the server.

**Meeting access is the other half.** Meeting IDs are short numbers that people type, so they can be guessed. Passcodes, waiting rooms, authenticated-only meetings, and rate limits on join attempts per source (Chapter 62) are what prevent uninvited participants.

## 127.6 Architecture Diagram

```mermaid
graph TB
    subgraph Control plane
        MS[Meeting service<br/>create, join, auth]
        SIG[Signalling service<br/>SDP, ICE, subscriptions]
        R[(Redis<br/>roster, SFU map, load)]
        DB[(PostgreSQL<br/>meetings, recordings)]
    end

    subgraph Region us-east
        SFU1[SFU us-east<br/>forward, select layers]
        T1[TURN relay<br/>TCP/TLS 443]
    end

    subgraph Region ap-south
        SFU2[SFU ap-south]
    end

    NY[New York participants] -->|UDP SRTP| SFU1
    FW[Firewalled participant] -->|TLS 443| T1 --> SFU1
    MU[Mumbai participants] -->|UDP SRTP| SFU2
    SFU1 <==>|cascade: one copy per stream| SFU2

    NY -.->|WSS| SIG
    MU -.->|WSS| SIG
    SIG --> R
    MS --> DB
    MS --> R

    SFU1 --> REC[Recording worker<br/>composes, uploads]
    SFU1 --> PSTN[PSTN gateway<br/>mixed audio]
    SFU1 --> QOS[QoS telemetry]
    SFU2 --> QOS
```

```
                    CONTROL PLANE (stateless, request-response)
   meeting service: create, join, passcode, waiting room   -> PostgreSQL
   signalling (WSS): SDP offer/answer, ICE, subscriptions   -> Redis (roster,
                                                               SFU map, load)
   ------------------------------------------------------------------------
                    MEDIA PLANE (stateful, packets per second)

   New York users --UDP/SRTP--> [ SFU us-east ] <==cascade==> [ SFU ap-south ] <--UDP-- Mumbai users
   firewalled user --TLS 443--> [ TURN ] --^       one copy of each stream
                                                  crosses between regions
   per receiver, the SFU:
     estimates bandwidth -> reserves audio -> lowest layer for every tile
     -> upgrades by priority (screen share, speaker, pinned, gallery)
     -> switches layers at keyframes, rate-limits keyframe requests
   ------------------------------------------------------------------------
                    DERIVED PLANE (off the real-time path)
   recording workers (compose, upload)   PSTN gateway (mixed audio)
   QoS telemetry (loss, jitter, RTT per stream)
```

## 127.7 Request Flow

```mermaid
sequenceDiagram
    participant C as Client (Mumbai)
    participant M as Meeting service
    participant S as Signalling
    participant P as Placement
    participant F as SFU ap-south
    participant U as SFU us-east

    C->>M: POST /meetings/842117903/join (passcode)
    M->>P: place(meeting, ap-south)
    P->>P: no SFU in ap-south yet, pick least loaded, SET NX
    P->>U: link cascade to SFU ap-south
    M-->>C: token, signalling URL, SFU, ICE servers (STUN, TURN)
    C->>S: WSS connect, offer SDP (audio + 3 simulcast layers)
    S->>F: allocate transport
    F-->>S: answer SDP + candidates
    S-->>C: answer, candidates
    C->>F: ICE checks, DTLS handshake
    C->>F: SRTP audio + video q, h, f
    F->>U: forward each stream once over the cascade
    U->>F: New York participants' streams, once
    F->>C: audio (loudest 3) + speaker 720p + gallery 180p
    Note over C,F: bandwidth estimate drops on the client's network
    F->>F: allocator: keep audio, speaker down to 360p, gallery paused
    F->>C: lower layers after the next keyframe
```

1. **Join returns a placement,** chosen in the participant's region, plus short-lived relay credentials.
2. **Signalling negotiates media,** but media never flows through signalling.
3. **ICE finds the best working path,** falling back to a TLS relay on port 443 if UDP is blocked.
4. **The sender uploads once,** in three simulcast layers, to a nearby SFU.
5. **Streams cross between regions once,** over the cascade, not once per receiver.
6. **The SFU adapts per receiver,** protecting audio first and degrading video by priority.

## 127.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Meeting service | Create, join, authorise | Guessable meeting IDs | Passcodes, waiting rooms, join rate limits |
| Signalling | SDP, ICE, subscriptions, roster | Coupled to media, so its restart drops calls | Media path independent of signalling |
| Placement | Choose SFU per region | Meeting pinned to one distant region | Nearest SFU per participant, cascade between |
| SFU | Forward packets, pick layers | Single SFU per meeting, crash drops meeting | External roster; ICE restart to a new node |
| Bandwidth estimator | Per-receiver capacity | Reacts only to loss, too late | Delay-gradient estimation, transport-wide feedback |
| Layer allocator | Quality per receiver | One weak receiver degrades all | Per-receiver selection; audio reserved |
| Keyframe handling | Layer switches, recovery | Keyframe storms | Rate-limit PLI per sender |
| Cascade links | Inter-region forwarding | Per-receiver long-haul copies | One copy per stream per region |
| TURN | Relay through NAT and firewalls | Open relay abuse; UDP-only deployment | Short-lived HMAC credentials; TCP and TLS 443 |
| Recording | Compose and store | Worker failure loses the recording | Segmented recording, resumable |
| PSTN gateway | Phone dial-in | Treated as a full video participant | Audio-only mixing leg |
| QoS telemetry | Measure quality | Only server metrics, blind to users | Per-stream client-side loss, jitter, RTT |

## 127.9 Production Example

**Zoom** has described its platform publicly as a distributed architecture of its own data centres running what it calls multimedia routers, rather than MCUs: media is routed and adapted rather than transcoded, using multi-bitrate and scalable encodings so different receivers get different qualities, with UDP preferred and fallback to TCP and HTTPS-like transport through restrictive networks. **In 2020 Zoom publicly reported growth from about ten million daily meeting participants at the end of 2019 to around three hundred million in April 2020**, later clarifying that the figure counted meeting participants rather than unique users, and announced that it was adding capacity in public clouds, including AWS and Oracle Cloud, alongside its own data centres. That surge is the strongest public case for Section 127.5.10's mix of owned capacity and cloud burst. Zoom also published an end-to-end encryption design in 2020 that encrypts media on the client so its servers forward ciphertext, which is the SFU property of Section 127.5.12, and documented that features such as cloud recording are unavailable when it is enabled.

**Discord's engineering blog** described in 2018 how it serves millions of concurrent voice users with a custom SFU written in C++, why it chose an SFU over mesh and mixing, and how it modified the WebRTC stack for its native clients. It is a good published account of operating SFUs at scale.

**Jitsi Videobridge** is an open-source SFU whose documentation describes simulcast layer selection, last-N forwarding, and its cascading mechanism for spreading one conference across bridges in different regions. **LiveKit**, another open-source SFU, documents its region-aware routing and per-subscriber layer selection. Both are useful for seeing Sections 127.5.8 and 127.5.9 as real code.

**Independent analyses of Zoom's early web client**, notably by webrtcHacks, found it did not use WebRTC's media stack at first, instead running its own codecs in WebAssembly and sending media over WebSockets and later data channels. It illustrates that WebRTC is one implementation of these ideas, not a requirement for them; the topology decisions in this chapter apply either way.

## 127.10 Advantages

- **Server cost scales with packets, not with transcoding,** so the SFU fleet is orders of magnitude smaller than an MCU fleet.
- **Per-receiver quality** means one weak network does not degrade everyone.
- **Per-receiver layout,** since nothing is composed on the server.
- **Low latency:** forwarding adds well under a millisecond.
- **End-to-end encryption remains possible,** because the SFU never needs plaintext.
- **Cascading keeps last-mile paths short** and moves long haul onto backbones.
- **Audio-first allocation** preserves the conversation under severe degradation.

## 127.11 Limitations

- **Downlink grows with visible tiles,** so receivers rely on the SFU to choose layers well.
- **Senders pay for simulcast** in uplink and CPU.
- **SFUs are stateful,** so failures interrupt meetings and deploys require draining.
- **TURN relays are expensive** and add latency, but some users cannot connect without them.
- **End-to-end encryption disables server features** such as recording and transcription.
- **Packet rate, not bandwidth, is often the SFU bottleneck,** and kernel networking tuning becomes necessary.
- **Physics still applies:** participants on opposite sides of the world have at least the backbone latency between them.

## 127.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| SFU over MCU | Orders of magnitude less server CPU; lower latency | Higher receiver downlink | Millions of cores, added latency |
| Mesh for two people | No server media cost | Fails beyond a handful of users | Every call pays SFU cost |
| Simulcast | Per-receiver quality without transcoding | About 1.5x sender uplink, three encodes | One quality for everyone |
| SVC | Less uplink than simulcast | Narrower codec and hardware support | Simulcast's uplink cost |
| Cascading | Short last-mile paths | Inter-SFU complexity | Long lossy paths for remote users |
| Last-N forwarding | Bounded cost for huge meetings | Silent participants' video not shown | Large meetings overwhelm SFUs |
| TURN over TLS 443 | Works through restrictive firewalls | Relay bandwidth; TCP latency | 5 to 10% of enterprise users cannot join |
| FEC over retransmission on long paths | Recovers loss within the deadline | Extra bandwidth always | Retransmissions arrive too late |
| End-to-end encryption | Server cannot see media | No recording, dial-in, transcription | Provider can access media |

The trade at the centre: **the SFU moves cost from server CPU to receiver bandwidth, and then spends server intelligence to keep that bandwidth bounded.** Every refinement in the chapter, simulcast, layer selection, last-N, and cascading, exists to make that move pay off.

## 127.13 Common Mistakes

- **Mesh beyond three or four participants.**
- **An MCU for general meetings,** paying transcoding cost for every stream.
- **One quality forwarded to every receiver.**
- **Allocating video bandwidth before reserving audio.**
- **Unlimited keyframe requests,** letting one bad receiver degrade a sender for all.
- **Hosting a whole meeting in one region,** forcing distant users across the public internet.
- **Deploying TURN on UDP only,** leaving firewalled users unable to connect.
- **Long-lived or static TURN credentials,** creating an open relay.
- **Media state coupled to signalling,** so a signalling restart drops calls.
- **Rolling SFUs like stateless services,** interrupting every meeting on each node.
- **Retransmitting on long paths** where the retransmission arrives after its deadline.
- **Measuring quality only on the server,** blind to what users actually experience.
- **Short guessable meeting IDs without passcodes or waiting rooms.**

## 127.14 Interview Questions

1. Compare mesh, MCU, and SFU in bandwidth, CPU, latency, and flexibility.
2. Why does real-time media use UDP, and how does it handle loss?
3. Walk through how two WebRTC clients establish a media path, including NAT traversal.
4. What are simulcast and SVC, and why does an SFU need one of them?
5. How does an SFU decide which quality to send each receiver?
6. A participant on a poor network degrades the meeting for everyone. Why, and how do you fix it?
7. How do you serve a meeting with participants on three continents?
8. How do you scale to a 1,000-person meeting?
9. What happens when an SFU crashes mid-meeting?
10. How can a meeting be end-to-end encrypted when it passes through a server? What breaks?
11. Estimate SFU egress for two million concurrent participants. What is the real bottleneck?
12. Why do some systems still use MCU-style mixing?

## 127.15 Production Best Practices

- **Use an SFU for three or more participants;** peer to peer for two, with relay fallback.
- **Send simulcast or SVC** and select layers per receiver.
- **Reserve bandwidth for audio first,** always.
- **Estimate bandwidth from delay, not only loss,** using transport-wide feedback.
- **Apply hysteresis to upgrades** and downgrade immediately.
- **Rate-limit keyframe requests per sender.**
- **Connect each participant to a nearby SFU** and cascade between regions.
- **Forward only the last N active speakers' video** in large meetings.
- **Deploy TURN on UDP, TCP, and TLS 443,** with short-lived HMAC credentials.
- **Keep meeting state outside the SFU** so failover is an ICE restart, not a rejoin.
- **Drain SFUs before deploys.**
- **Measure quality from clients:** loss, jitter, RTT, freezes, and audio concealment per stream.
- **Plan capacity in packets per second** as well as bits per second.
- **Protect meeting access** with passcodes, waiting rooms, and join rate limits.

## 127.16 Summary

A video meeting is a set of real-time streams that must arrive within about 150 milliseconds or be worthless, and the architectural question is where those streams are copied, mixed, or adapted. Section 127.1 tried the three classic answers. A full mesh made each participant upload and encode their video once per other participant, which collapsed beyond four people because home uplinks cannot carry it. An MCU decoded, composed, and re-encoded everything on the server, which fixed client bandwidth at the cost of several CPU cores per meeting, added latency, and forced one layout on everyone.

**The SFU won because forwarding a packet costs microseconds while transcoding a stream costs a core.** For two million concurrent participants, an SFU fleet is hundreds of nodes bounded by packets per second and egress bandwidth, while an MCU fleet would be millions of cores. The SFU also keeps latency low, lets every receiver choose its own layout, and, because it never needs to decode media, makes end-to-end encryption possible. Its cost is receiver downlink, and the rest of the design exists to keep that bounded.

**Adaptation per receiver is the heart of the system.** Senders upload simulcast layers or a scalable stream, so the SFU can give each receiver a different quality without transcoding. Bandwidth is estimated per receiver from delay gradients before loss appears. The SFU reserves audio first, gives every visible tile its lowest layer, and then upgrades by priority up to what each tile can display, switching only at keyframes and rate-limiting keyframe requests so one weak receiver cannot degrade a sender for everyone. On long paths, forward error correction replaces retransmission, because a retransmitted packet arrives after its deadline.

**Placement turns a global meeting into regional ones.** Each participant connects to a nearby SFU, and SFUs in different regions exchange one copy of each stream over backbone links, which fixes the long lossy last-mile paths that made distant users sound robotic. Large meetings use fan-out trees and forward only the last few active speakers. TURN on TCP and TLS 443 lets firewalled users connect at all. And because meeting state lives outside the SFU, a crashed media server costs an ICE restart of a few seconds rather than a dropped meeting.

## 127.17 Quick Revision Notes

- **Deadline about 150 ms one way.** Late packets are lost packets. Hence UDP plus its own loss handling.
- **Mesh:** uplink (N - 1) x B, encodes N - 1. Dies past about four.
- **MCU:** 1 up, 1 down, but **N decodes + N encodes** on the server, added latency, one layout.
- **SFU:** forwards without decoding. **Cost moves to receiver downlink.** The standard answer.
- **Simulcast** (three independent encodes) or **SVC** (one layered stream): per-receiver quality without transcoding.
- **Per-receiver allocation:** reserve audio, lowest layer for every tile, upgrade by priority, cap at tile size.
- **Hysteresis on upgrades; switch at keyframes; rate-limit PLI.**
- **Bandwidth estimation from delay gradient** (GCC, transport-wide CC), not only loss.
- **Short RTT: NACK and retransmit. Long RTT: FEC.**
- **Nearest SFU per participant; cascade between regions,** one copy per stream.
- **Large meetings:** last-N forwarding, fan-out trees; webinars via a broadcast tier.
- **ICE:** host, STUN (srflx), TURN (relay). **TURN on TLS 443** for firewalls; short-lived credentials.
- **State outside the SFU** so failover is an ICE restart.
- **E2EE via frame encryption (SFrame)** works with SFUs; breaks recording, dial-in, transcription.

## 127.18 Mini Quiz

1. In a nine-person mesh with 1.5 Mbps video, what is each participant's uplink?
2. Why does an MCU add latency that an SFU does not?
3. Why can an SFU support end-to-end encryption while an MCU cannot?
4. One participant on weak Wi-Fi makes the speaker's video stutter for everyone. What is the likely mechanism?
5. Why use FEC instead of retransmission for a user 250 ms away?
6. Why does cascading improve quality for distant participants even though the total distance is unchanged?
7. An SFU crashes. Why does the meeting survive with only a short interruption?

**Answers**

1. Twelve megabits per second. In a mesh each participant sends a separate copy of their stream to each of the other eight participants, so the uplink is eight times 1.5 Mbps. Most home connections have an uplink in the range of five to twenty megabits shared with everything else in the household, so this saturates or exceeds it, and the camera is also being encoded eight times, which is why laptops overheat. The quadratic growth across the meeting is why meshes are limited to very small calls.

2. Because an MCU must produce a new picture. It has to wait for frames from every participant, decode each one, compose them into a layout, and encode the result before sending anything, so every stream accumulates decode, composition, synchronisation, and encode delay, plus any waiting for the slowest input. An SFU simply reads a packet's headers, decides which receivers should get it, and forwards it immediately, which takes well under a millisecond. In a medium where the total budget for natural conversation is around 150 milliseconds, the MCU's added delay is a significant fraction of the whole.

3. Because encryption end to end means the server never has the key, and an MCU cannot do its job without plaintext: it has to decode every stream to compose them. An SFU only needs the routing information in packet headers, such as which participant and which layer a packet belongs to, and never inspects the media payload. So participants can encrypt each frame's payload with a key shared only among themselves, as SFrame standardises, and the SFU forwards ciphertext. The cost is that anything else that needs plaintext on the server, such as cloud recording, phone dial-in mixing, and live transcription, stops working.

4. Keyframe requests. When the weak receiver loses packets it cannot decode further frames until it receives a keyframe, so it sends repeated keyframe requests, and if the SFU passes them to the speaker, the speaker's encoder produces large keyframes over and over. Keyframes are several times larger than ordinary frames, so the speaker's uplink congests and quality drops for every receiver. The fix is twofold: rate-limit keyframe requests per sender at the SFU, and give the weak receiver a lower simulcast layer based on its bandwidth estimate so it stops losing packets in the first place.

5. Because a retransmission costs at least one round trip, and at 250 milliseconds the retransmitted packet arrives after the frame it belongs to was supposed to be played, so it is useless when it arrives. Forward error correction sends redundant information alongside the media continuously, which lets the receiver reconstruct a lost packet immediately without asking. It costs extra bandwidth all the time, which is why it is reserved for paths where retransmission cannot meet the deadline; on short paths, asking for a resend is cheaper.

6. Because the quality problem is not distance alone but the kind of network the distance is crossed on. Without cascading, a distant participant's packets cross the public internet end to end, through many networks with variable congestion, and their own last-mile connection carries that long path's loss and jitter. With cascading, they connect over a short path to a nearby SFU, and the long haul runs between SFUs over provisioned backbone links with far lower loss. Short last-mile round trips also make retransmissions useful again. And each stream crosses between regions once rather than once per distant receiver.

7. Because the SFU holds only forwarding state, while the meeting's state, its roster, its placements, and its configuration, lives outside it. When clients and signalling detect the failure, signalling assigns a new SFU in the same region and the clients perform an ICE restart to it, re-establishing transport and resuming their published and subscribed streams. That takes seconds and requires no action by users. If the meeting state lived inside the SFU, its crash would destroy the meeting and every participant would have to rejoin manually, which is Section 127.1's failure.

## 127.19 Hands-on Exercise

**Part 1: break a mesh.** Build a WebRTC mesh call in the browser with a minimal WebSocket signalling server. Add participants one at a time and record uplink usage and CPU at two, four, and six participants.

**Part 2: run an SFU.** Deploy an open-source SFU such as LiveKit or Jitsi Videobridge locally. Repeat Part 1's measurements and compare uplink and CPU.

**Part 3: watch simulcast.** Enable simulcast, then throttle one receiver's network with a traffic-control tool. Observe the SFU switching that receiver to a lower layer while others stay at high quality.

**Part 4: write the allocator.** Implement `SubscriberAllocator` and drive it with a recorded bandwidth trace and a changing layout. Add hysteresis and measure how often quality changes with and without it.

**Part 5: the keyframe storm.** Simulate a receiver with 15% loss that requests keyframes on every loss. Measure the sender's bitrate with and without per-sender keyframe rate limiting.

**Part 6: NAT and firewalls.** Block UDP for one client. Confirm the connection fails with STUN only, then succeeds through a TURN server on TCP 443. Measure the added latency.

**Part 7: kill an SFU.** Run two SFU nodes with meeting state in Redis. Kill the node hosting a meeting and measure time until media resumes after an ICE restart.

**Part 8: estimate.** Redo Section 127.5.2 for 10 million concurrent participants with an average meeting size of 12. Calculate egress, packet rate, and SFU count, and decide where last-N forwarding is required.

## 127.20 Further Reading

- *High Performance Browser Networking*, Ilya Grigorik, the WebRTC chapter, for ICE, STUN, TURN, DTLS, and SRTP in one place.
- RFC 8825 (WebRTC overview), RFC 8445 (ICE), RFC 8656 (TURN), RFC 3550 (RTP), and RFC 9605 (SFrame).
- The IETF draft *A Google Congestion Control Algorithm for Real-Time Communication*, and the transport-wide congestion control extension draft.
- ITU-T Recommendation G.114, on one-way transmission time.
- Zoom's published materials on its architecture and its 2020 end-to-end encryption whitepaper.
- Discord engineering blog, "How Discord Handles Two and Half Million Concurrent Voice Users using WebRTC", 2018.
- Jitsi Videobridge documentation on simulcast, last-N, and cascading; LiveKit documentation on its SFU design.
- webrtcHacks articles on SFU design, simulcast, and analyses of production clients.
- Chapter 7 of this book for latency budgets, Chapter 24 for stateful services, Chapter 62 for join rate limiting, Chapter 68 for transport encryption, Chapter 72 for head-of-line blocking, Chapter 73 for the signalling channel, and Chapter 108 for broadcast-scale video delivery.

---

**Next chapter: Chapter 128, Apple AirTags.** Finding a lost item using a billion devices that belong to strangers, without any of them, or Apple, learning where it is: rotating keys, end-to-end encrypted location reports, and the privacy engineering that makes crowd-sourced finding possible.
