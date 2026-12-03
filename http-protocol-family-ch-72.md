# Chapter 72: The HTTP Protocol Family

## 72.1 Problem Statement

The tracking platform's public tracking page is what a recipient sees after tapping the link in a delivery SMS. It loads one HTML document and 74 subresources: scripts, stylesheets, a map library, map tiles, carrier logos, and three JSON calls for shipment events. Two thirds of its traffic comes from phones.

**Over HTTP/1.1, p75 load time on mobile is 4.8 seconds.** Browsers open at most six connections per origin, so 74 requests queue six at a time. An earlier team had "fixed" this with domain sharding: static assets spread across `static1`, `static2` and `static3`, which gives eighteen connections and eighteen TCP and TLS handshakes, each costing two to three round trips on a 150 ms mobile link.

**HTTP/2 is enabled at the CDN. Desktop p75 drops from 2.4 to 1.5 seconds,** and the release is declared a success.

**Two weeks later, mobile p95 is worse than before: 7.1 seconds against 6.2.** The slowest users are on rural cellular networks losing 2 to 3 percent of packets. Under HTTP/1.1, a lost packet stalled one connection out of eighteen. Under HTTP/2, the 74 requests share one TCP connection, so a single lost packet stalls every response behind it until the retransmission arrives, and congestion control halves the sending rate for the whole page rather than for one sixth of it.

**The sharding is still there, and now it hurts.** The shard hostnames resolve to different edge addresses, so the browser cannot coalesce them onto one connection. The page opens four HTTP/2 connections whose priority schemes cannot see each other, and map tiles on a shard compete for bandwidth with the critical JavaScript on the main origin.

**The driver app has a different problem.** Handheld scanners roam between warehouse Wi-Fi and cellular about forty times per shift. Each switch changes the device's IP address, and a TCP connection is identified by its address and port pair, so every switch kills every connection. In-flight scan uploads hang until a 30-second read timeout, then retry over a fresh connection with fresh handshakes. **Eleven percent of scan uploads take more than ten seconds.**

**HTTP/3 is switched on at the edge.** Mobile p95 on the tracking page falls to 4.9 seconds. The driver app barely improves, because the layer 4 load balancer in front of the driver API hashes UDP packets on the address and port tuple. When a phone changes network, its packets land on a different backend that has never heard of the connection, and QUIC's connection migration, the feature that was supposed to fix the scanners, fails every single time.

**Every version of HTTP removed one form of head-of-line blocking and exposed the next one underneath. Choosing a version is choosing which layer your waiting happens in, and every layer between the client and your code has to agree.**

## 72.2 Why This Problem Exists

**HTTP's meaning never changed, only its wire format.** Methods, status codes, headers and caching rules are the same in every version. What changed is how those messages are framed and carried, and each framing has a different relationship with the transport underneath it.

**TCP delivers an ordered byte stream, and nothing else.** It has no idea that the bytes belong to 74 independent responses. If byte 40,000 is lost, bytes 40,001 onward wait in the kernel, even if they belong to an unrelated response that is otherwise complete. This is a property of TCP, and no HTTP version that runs over TCP can remove it.

**Connections cost round trips, and round trips cost time that bandwidth cannot buy back.** A new HTTPS connection over TCP and TLS 1.2 costs three round trips before the first request byte. On a 150 ms link that is 450 ms of nothing, as Chapter 7 showed. Every workaround for HTTP/1.1, from sharding to spriting, traded more connections or fewer requests against this cost.

**Mobile networks lose packets and change addresses.** Data centre links lose almost nothing and never move. The protocols were tuned for the second environment and deployed into the first.

**And TCP cannot be changed.** It lives in operating system kernels that update slowly, and it passes through firewalls, NATs and middleboxes that inspect and rewrite its headers. Any new TCP behaviour breaks somewhere on the path. That ossification is why the fix for TCP's head-of-line blocking had to be built on UDP, in user space, with its own headers encrypted so that middleboxes could never learn to depend on them again.

## 72.3 Real World Analogy

A courier depot delivering a customer's order of 74 parcels.

**HTTP/1.0 is one van per parcel.** Each van needs its own paperwork at the gate before leaving, which is the handshake, and then delivers one parcel and comes back.

**HTTP/1.1 with keep-alive is one van making several deliveries,** but strictly one at a time: it cannot hand over the second parcel until the first has been signed for. The depot allows six vans per customer. To go faster, the depot pretends the customer is three different customers so it can send eighteen vans, which is domain sharding, and each van still needs its own paperwork.

**HTTP/2 is one large van carrying every parcel at once,** with all of them interleaved in the back, labelled by which order they belong to. No parcel waits for another to be signed for. **But there is one van on one road, and if it gets a flat tyre, every parcel waits.** On a good road this is much faster than eighteen vans. On a road full of potholes it can be slower, because eighteen vans would only lose one each time.

**HTTP/3 is a convoy of motorbikes under one dispatch record.** Each parcel rides its own bike, so a puncture delays only that parcel. The paperwork is done once for the whole convoy and is shorter. And the dispatch record is keyed by an order number rather than the customer's street address, so if the customer moves house mid-delivery the convoy follows them instead of returning everything to the depot. **That last property only works if the depot's sorting office routes by order number too.** If it routes by street address, the moved customer's parcels go to a clerk who has never heard of them, which is the load balancer in Section 72.1.

## 72.4 Simple Explanation

**HTTP is one set of semantics carried by three wire formats.** HTTP/1.1 is text over TCP. HTTP/2 is binary frames multiplexed over one TCP connection. HTTP/3 is binary frames over QUIC, a transport built on UDP.

```
VERSION    TRANSPORT         MULTIPLEXING             HEAD-OF-LINE BLOCKING
HTTP/1.1   TCP (+TLS)        none: one request at a   at the HTTP layer: a slow
                             time per connection      response blocks the connection
HTTP/2     TCP (+TLS)        many streams on one      at the TCP layer: one lost
                             connection               packet blocks every stream
HTTP/3     QUIC over UDP     many streams, each       per stream only: a lost packet
           (TLS 1.3 built in) independent in transport blocks only its own stream
```

**The story in one picture:**

```
HTTP/1.1   request A ----response A----> request B ----response B---->
           B waits for A to finish.          BLOCKED AT LAYER 7.
           Workaround: six connections, then sharding to get eighteen.

HTTP/2     A, B, C interleaved as frames on ONE TCP connection.
           Layer 7 blocking: GONE.
           One packet lost -> TCP holds A, B and C until it is resent.
                                             BLOCKED AT LAYER 4.

HTTP/3     A, B, C as independent QUIC streams over UDP.
           Packet carrying part of B lost -> only B waits.
                                             BLOCKED PER STREAM ONLY.
```

**What each version costs you in round trips before the first request byte:**

| Stack | New connection | Resumed connection |
|---|---|---|
| TCP + TLS 1.2 (HTTP/1.1 or HTTP/2) | 3 RTT | 2 RTT |
| TCP + TLS 1.3 (HTTP/1.1 or HTTP/2) | 2 RTT | 1 RTT (0-RTT data possible) |
| QUIC (HTTP/3) | **1 RTT** | **0 RTT** |

**When each matters:**

| Hop | Usual best choice | Why |
|---|---|---|
| Browser or mobile app to edge | **HTTP/3 with HTTP/2 fallback** | Lossy links, changing networks, high RTT |
| Edge to origin | HTTP/2 or HTTP/1.1 keep-alive | Low loss, long-lived pooled connections |
| Service to service | **HTTP/2** (often as gRPC, Chapter 70) or HTTP/1.1 pools | Low loss; multiplexing saves connections |
| Inside one host | Whatever is simplest | No network to optimise for |

**The rule that Section 72.1 learned the hard way:** a newer version is not uniformly faster. HTTP/2 wins on good networks and can lose on lossy ones. HTTP/3 wins on lossy and mobile networks and buys little on a quiet data centre link, at a real CPU cost.

## 72.5 Technical Deep Dive

### 72.5.1 Semantics versus framing

Since 2022 the HTTP specifications are split along exactly this line. **RFC 9110 defines HTTP semantics** (methods, status codes, header fields, content negotiation, conditional requests) and **RFC 9111 defines caching.** Those apply to every version. Then each wire format has its own document: RFC 9112 for HTTP/1.1, RFC 9113 for HTTP/2, RFC 9114 for HTTP/3.

This matters in practice because **a proxy can translate between versions without changing meaning.** A browser speaks HTTP/3 to the CDN, the CDN speaks HTTP/2 to the gateway, and the gateway speaks HTTP/1.1 to a legacy service. Your Spring controller sees the same `GET /shipments/TRK-48213` in every case.

It also means **the performance properties of a request depend on the hop, not on the application.** Asking "does our API use HTTP/2?" is the wrong question. The right one is "which version runs on each hop, and what does each hop's transport do when a packet is lost?"

### 72.5.2 HTTP/1.1: text, keep-alive, and the six-connection ceiling

An HTTP/1.1 exchange is human-readable text:

```http
GET /api/v1/shipments/TRK-48213/events HTTP/1.1
Host: track.example.com
Accept: application/json
Accept-Encoding: gzip, br
User-Agent: Mozilla/5.0 (Linux; Android 14)

HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 1834
Cache-Control: private, max-age=15

{"trackingCode":"TRK-48213","events":[ ... ]}
```

**Persistent connections are the default in HTTP/1.1,** so one TCP connection carries many requests in sequence, which removes the handshake per request that HTTP/1.0 paid. But the connection carries **one request at a time.** The client cannot send the second request until the first response has been fully received, because nothing in the framing says which response belongs to which request. Responses are delimited only by `Content-Length` or by chunked transfer encoding, which is also why ambiguity between those two is the basis of request smuggling (Chapter 29).

**Pipelining was the attempted fix, and it failed.** A client may send several requests without waiting, but the server must return responses in the same order. A slow first response therefore blocks the fast ones behind it, which is head-of-line blocking at the HTTP layer made explicit. Worse, many proxies mishandled pipelined requests, so browsers shipped with pipelining disabled and it never became usable on the open internet.

**So browsers parallelise with connections instead,** capped at six per origin. Every performance technique of the HTTP/1.1 era is a way around that cap or around the per-request overhead:

| Technique | What it does | What it costs |
|---|---|---|
| Domain sharding | More hostnames, so more connections | Extra DNS lookups, handshakes, and congestion windows starting cold |
| Spriting and concatenation | Fewer, larger resources | Changing one icon invalidates the whole bundle's cache |
| Inlining | Small resources embedded in HTML or CSS | Not separately cacheable |
| Cookie-free static domains | Smaller request headers | Another hostname, another connection |

**Every one of these becomes harmful under HTTP/2,** which is why Section 72.1's leftover sharding made the HTTP/2 rollout worse. Concatenated bundles defeat fine-grained caching that HTTP/2 makes cheap, and extra hostnames defeat the single connection that HTTP/2 depends on.

**HTTP/1.1 is still the right answer in places.** Between a proxy and a backend in the same data centre, a pool of keep-alive connections is simple, debuggable with `tcpdump` and a text editor, and has no multiplexing state to get wrong. Its weakness is that a pool of N connections allows only N concurrent requests, so a slow dependency exhausts the pool, which is Chapter 60's failure.

### 72.5.3 HTTP/2: one connection, many streams

HTTP/2 keeps the semantics and replaces the text with a **binary framing layer.** Every message is split into frames, every frame carries a stream identifier, and frames from different streams interleave freely on one connection.

```
+-----------------------------------------------+
| Length (24 bits)                              |
+---------------+---------------+---------------+
| Type (8)      | Flags (8)     |
+-+-------------+---------------+-------------------------------+
|R| Stream Identifier (31 bits)                                 |
+=+=============================================================+
| Frame Payload (Length bytes)                                  |
+---------------------------------------------------------------+

Nine bytes of header per frame. The stream identifier is what makes
multiplexing possible: the receiver reassembles frames by stream.
```

**The frame types worth knowing:**

| Frame | Purpose |
|---|---|
| `HEADERS` | Opens a stream and carries compressed request or response headers |
| `DATA` | Body bytes for a stream |
| `SETTINGS` | Connection parameters, including `MAX_CONCURRENT_STREAMS` and initial window size |
| `WINDOW_UPDATE` | Flow control credit, per stream and per connection |
| `RST_STREAM` | Cancels one stream without closing the connection |
| `PING` | Liveness and round trip measurement |
| `GOAWAY` | Graceful shutdown: "finish what you have, open nothing new" (Chapter 30's draining) |

```
One TCP connection, three concurrent requests:

  [HEADERS s1][HEADERS s3][DATA s1][DATA s5 hdr..][DATA s3][DATA s1][DATA s3 END]...
       |           |          |                       |         |
   stream 1    stream 3   stream 1                stream 3   stream 1

Stream 3 finishes before stream 1. No response waits for another
at the HTTP layer. Layer 7 head-of-line blocking is gone.
```

**HPACK compresses headers** (RFC 7541). HTTP/1.1 resends the same 500 to 800 bytes of headers on every request: cookies, user agent, accept headers. HPACK keeps a static table of 61 common header fields and a dynamic table of recently sent ones that both ends maintain in lockstep, so a repeated header becomes a one or two byte index. On a page with 74 requests that is tens of kilobytes saved, which matters most on the uplink, where mobile bandwidth is scarcest. **HPACK requires frames to be processed in order,** because both ends must update the dynamic table identically, and that requirement is exactly what TCP's ordered delivery provides and exactly what QUIC will not.

**Flow control exists at two levels,** per stream and per connection, through `WINDOW_UPDATE` credits. Its job is to stop one large download from consuming the buffers that other streams need. The default initial window of 65,535 bytes is small for high-bandwidth, high-latency links, so servers and proxies usually raise it.

**`MAX_CONCURRENT_STREAMS` replaces the six-connection limit** with a negotiated limit, commonly 100 or more. One connection now carries what eighteen used to.

**Prioritisation was ambitious and mostly failed.** RFC 7540 defined a dependency tree with weights, which few servers implemented well and many implemented incorrectly. RFC 9113 deprecated it, and RFC 9218 replaced it with a simple `Priority` header carrying an urgency from 0 to 7 and an incremental flag, which works for HTTP/2 and HTTP/3 alike.

**Server push also failed.** The server could send resources it predicted the client would need before the client asked. In practice it often pushed things the browser already had cached, wasting bandwidth on exactly the slow links it was meant to help. Chrome removed support in 2022. Preload hints and the `103 Early Hints` status code do the same job with the client in control.

**Connection coalescing** lets a browser reuse one HTTP/2 connection for several hostnames when the certificate covers them all and they resolve to the same address. This is the mechanism that would have rescued Section 72.1's shards, had they resolved to the same edge IP. When a server receives a coalesced request it should not serve, it answers `421 Misdirected Request` and the client opens a new connection.

**Browsers only speak HTTP/2 over TLS,** negotiated through ALPN with the identifier `h2`. Cleartext HTTP/2, `h2c`, exists and is used between services inside a trusted network, typically by gRPC, but no browser supports it.

### 72.5.4 Why HTTP/2 inherits TCP's head-of-line blocking

HTTP/2 removed head-of-line blocking from the HTTP layer and left it in the transport. TCP numbers bytes, not streams. When a segment is lost, the receiving kernel holds every later byte in its buffer and delivers nothing to the application until the gap is filled.

```
Sender writes frames:   [s1 DATA][s3 DATA][s5 DATA][s1 DATA][s3 DATA]
TCP segments:           seg 1    seg 2    seg 3    seg 4    seg 5

seg 2 is LOST.

Receiver kernel has:    seg 1    ----     seg 3    seg 4    seg 5
Delivered to HTTP/2:    seg 1    ... nothing more until seg 2 is resent

Streams 1 and 5 are complete in the buffer and cannot be read.
One lost packet belonging to stream 3 has stalled every stream.
Cost: at least one RTT for the retransmission, often far more
if the loss is detected by timeout rather than duplicate ACKs.
```

**There is a second penalty that is easy to miss: congestion control.** TCP responds to loss by cutting its congestion window. With HTTP/1.1's six or eighteen connections, one loss slows one connection while the others carry on, so the page as a whole backs off by a small fraction. With HTTP/2's single connection, one loss halves the throughput of the entire page. Several connections also start with several initial congestion windows, so they ramp up faster than one.

**The result is a crossover.** At low loss, HTTP/2's single warm connection, compressed headers, and lack of handshakes win clearly. As loss rises past roughly one or two percent, the single connection's stalls and backoffs begin to outweigh those gains, and many parallel HTTP/1.1 connections can finish first. **That is precisely Section 72.1's split: desktop users on clean networks got faster, rural mobile users got slower.** Averages hid it, which is why Chapter 7 insists on percentiles broken down by network type.

**Inside a data centre this rarely matters,** because loss is close to zero and RTT is under a millisecond. That is why HTTP/2 is an excellent choice between services, as gRPC demonstrates, even though it can be a poor choice to a phone on a train.

### 72.5.5 QUIC: a new transport over UDP

Fixing TCP's head-of-line blocking requires a transport that knows about streams. Changing TCP was impractical (Section 72.2), so QUIC (RFC 9000) is built on UDP and implemented in user space, inside the browser and the server process rather than the kernel. **UDP provides almost nothing, which is the point: QUIC supplies reliability, ordering, congestion control and encryption itself, and it does them per stream.**

**Independent streams.** Each QUIC stream is ordered within itself, and streams are independent of each other. A lost packet carrying bytes of stream 3 delays stream 3 only. Streams 1 and 5 are delivered to the application immediately.

```
QUIC packets:   pkt 1 [s1]   pkt 2 [s3]   pkt 3 [s5]   pkt 4 [s1, s3]
pkt 2 LOST.

Delivered:      s1 complete   s5 complete   s3 waits for the resend of pkt 2

The waiting moved from the connection to the stream.
```

**TLS 1.3 is built in, not layered on.** The QUIC handshake and the TLS handshake are the same exchange, so a new connection costs one round trip instead of TCP's one plus TLS's one. A resumed connection can carry request data in the very first flight, which is **0-RTT**. Everything except a few fields of the packet header is encrypted, including packet numbers and acknowledgements.

**0-RTT data can be replayed.** An attacker who captures the first flight can resend it, and the server cannot distinguish the copy from the original before the handshake completes. So 0-RTT is safe only for idempotent requests (Chapter 20). A `GET` for a tracking page is fine; a `POST` that books a collection is not. Servers and CDNs typically accept 0-RTT only for safe methods, and RFC 8470 defines the `Early-Data` header and the `425 Too Early` status so an origin can refuse early data that reached it through a proxy.

**Connection IDs make connections survive address changes.** A TCP connection is identified by the four-tuple of source address, source port, destination address and destination port. Change any of them, as a phone does when it moves from Wi-Fi to cellular, and the connection is gone. A QUIC connection is identified by connection IDs carried in each packet. When the client's address changes, it keeps sending with the same connection, the server validates the new path, and the streams continue. **This is the feature that should have fixed Section 72.1's scanners,** and it only works if everything between the client and the server routes packets by connection ID rather than by four-tuple.

**Better loss recovery.** TCP retransmits a lost segment with the same sequence number, so when an acknowledgement arrives the sender cannot tell whether it acknowledges the original or the retransmission, which corrupts its RTT estimate. QUIC never reuses a packet number. Retransmitted data goes in a new packet with a new number, which removes the ambiguity and makes loss detection more accurate.

**Encrypted headers prevent the next ossification.** Because middleboxes cannot read QUIC's transport fields, they cannot build behaviour that depends on them, so QUIC can evolve without breaking the path. This is a deliberate design response to what happened to TCP.

**Amplification protection.** Because UDP has no handshake, a spoofed address could make a server flood a victim. QUIC servers send at most three times the bytes received from an unvalidated address, and clients pad their first packet to 1,200 bytes to give the server a budget.

### 72.5.6 HTTP/3: HTTP semantics on QUIC

HTTP/3 (RFC 9114) maps HTTP's request and response onto QUIC streams: one bidirectional stream per request. Multiplexing, flow control and stream cancellation, which HTTP/2 implemented itself, are now QUIC's job, so HTTP/3's own framing is thinner.

**HPACK could not be reused,** because it depends on in-order delivery and QUIC deliberately does not provide ordering across streams. **QPACK** (RFC 9204) uses separate unidirectional streams to send dynamic table updates, and lets the encoder choose whether a header block may refer to entries the decoder might not have received yet. Choosing not to costs some compression and avoids reintroducing head-of-line blocking through the header table.

**Discovery: a client cannot know in advance that a server speaks HTTP/3,** since it is a different transport on a different protocol. Two mechanisms advertise it:

```http
HTTP/2 200 OK
alt-svc: h3=":443"; ma=86400
```

The first visit uses HTTP/2 over TCP. The `Alt-Svc` header tells the client that HTTP/3 is available on UDP port 443 for the next 86,400 seconds, and later requests try it. The newer **HTTPS DNS record** (RFC 9460) carries `alpn="h3,h2"` in DNS itself, so the client can try HTTP/3 on the very first connection.

**Fallback is mandatory, not optional.** Some enterprise and public networks block or throttle UDP on port 443. Browsers race QUIC against TCP or fall back quickly when QUIC fails, so a blocked network degrades to HTTP/2 rather than to an error. **Any custom client you ship must do the same.**

**What HTTP/3 asks of the operator:**

| Concern | What changes |
|---|---|
| Firewalls and security groups | UDP 443 must be open inbound, alongside TCP 443 |
| Layer 4 load balancing | Must route by **QUIC connection ID**, not four-tuple, or migration breaks (Section 72.1) |
| CPU | Higher than TCP plus TLS per byte, because the kernel and NIC offloads built for TCP do not apply in the same way; UDP segmentation offload narrows the gap |
| Observability | Packet captures show ciphertext; you need qlog or endpoint logging to debug |
| DDoS protection | UDP floods are cheap to generate; edge providers absorb them, origins usually should not |
| Rate limiting by IP (Chapter 62) | Unchanged in principle, but the source address can now change within one connection |

**Most teams therefore terminate HTTP/3 at the edge.** The CDN or edge proxy speaks QUIC to the world and HTTP/2 or HTTP/1.1 over TCP to the origin, which sits on a low-loss path where QUIC buys little. This captures nearly all of the user-facing benefit and none of the operational cost inside your own network.

### 72.5.7 Configuring it in practice

**Spring Boot, serving HTTP/2.** Browsers require TLS for HTTP/2, so enable both:

```yaml
# application.yml: HTTP/2 over TLS, negotiated with ALPN as "h2".
server:
  port: 8443
  http2:
    enabled: true
  ssl:
    enabled: true
    key-store: classpath:tracking-api.p12
    key-store-type: PKCS12
    key-store-password: ${KEYSTORE_PASSWORD}
```

Behind a TLS-terminating proxy, the service usually receives plain HTTP. Tomcat, Jetty and Undertow can accept cleartext `h2c` for service-to-service traffic, but the common and simpler arrangement is for the proxy to hold HTTP/2 or HTTP/3 toward clients and a keep-alive HTTP/1.1 or HTTP/2 pool toward the service.

**Calling other services over HTTP/2 from Java.** The JDK's built-in client negotiates HTTP/2 and falls back to HTTP/1.1 automatically:

```java
@Configuration
public class HttpClientConfig {

    @Bean
    public RestClient shipmentClient() {
        HttpClient jdkClient = HttpClient.newBuilder()
                .version(HttpClient.Version.HTTP_2)   // prefer h2, fall back to 1.1
                .connectTimeout(Duration.ofSeconds(2))
                .build();

        JdkClientHttpRequestFactory factory = new JdkClientHttpRequestFactory(jdkClient);
        factory.setReadTimeout(Duration.ofSeconds(5));

        // One HttpClient instance shared across the application: it owns
        // the connection, and creating one per call throws away the
        // multiplexed connection and pays the handshake every time.
        return RestClient.builder()
                .baseUrl("https://shipment-service.internal")
                .requestFactory(factory)
                .build();
    }
}
```

**The single most common mistake here is constructing a new client per request,** which discards the connection and its warm congestion window and turns every call into a fresh handshake. HTTP/2's benefits exist only while the connection lives.

**At the edge, nginx serving HTTP/3, HTTP/2 and HTTP/1.1 together:**

```nginx
server {
    # HTTP/3 over QUIC on UDP 443, and HTTP/2 or HTTP/1.1 over TCP 443.
    listen 443 quic reuseport;
    listen 443 ssl;
    http2 on;

    server_name track.example.com;
    ssl_certificate     /etc/ssl/track.example.com.crt;
    ssl_certificate_key /etc/ssl/track.example.com.key;
    ssl_protocols       TLSv1.3;                   # QUIC requires TLS 1.3

    # Advertise HTTP/3 to clients that arrived over TCP.
    add_header Alt-Svc 'h3=":443"; ma=86400' always;

    location /api/ {
        proxy_pass http://tracking_api;            # keep-alive pool to the origin
        proxy_http_version 1.1;
        proxy_set_header Connection "";
    }
}
```

**Verifying what you actually negotiated,** because configuration and reality diverge often:

```
curl -sI --http2 https://track.example.com/      -> "HTTP/2 200"
curl -sI --http3 https://track.example.com/      -> "HTTP/3 200" (curl built with HTTP/3)
Browser devtools, Network tab, Protocol column   -> h3, h2 or http/1.1 per request
Edge or CDN logs                                 -> protocol field per request
```

**Log the negotiated protocol per request at the edge,** and break latency percentiles down by it. That one dimension would have shown Section 72.1's mobile regression within a day instead of two weeks.

### 72.5.8 Security properties that differ by version

**HTTP/2 Rapid Reset (CVE-2023-44487).** In 2023, attackers exploited the fact that a client can open a stream and cancel it immediately with `RST_STREAM`. Cancelled streams do not count against `MAX_CONCURRENT_STREAMS`, so one connection could generate an effectively unbounded request rate while the server did real work for each. Google, Cloudflare and AWS jointly disclosed attacks in the hundreds of millions of requests per second. The fix is server-side accounting of resets per connection and closing abusive connections, now in all major servers. **The lesson is that multiplexing moves limits from the connection count to per-connection behaviour,** and rate limiting by connection (Chapter 62) must account for it.

**Downgrade smuggling.** A proxy that accepts HTTP/2 and forwards HTTP/1.1 must rewrite HTTP/2's explicit frame lengths into `Content-Length` or chunked encoding. If it passes through a client-supplied `Content-Length` that disagrees with the real body length, the backend sees two requests where the proxy saw one. This is Chapter 29's smuggling attack arriving through translation, and the mitigation is the same: the proxy must validate and normalise, never forward ambiguous framing.

**0-RTT replay,** covered in Section 72.5.5. Accept early data only for idempotent requests. And because QUIC encrypts its transport headers, network-level inspection of HTTP/3 is largely impossible by design, so security policy moves to the endpoints.

## 72.6 Architecture Diagram

```mermaid
graph LR
    B[Browser on lossy mobile] -->|HTTP/3 over QUIC, UDP 443<br/>fallback HTTP/2 over TCP| E[Edge / CDN<br/>terminates QUIC and TLS<br/>Alt-Svc + HTTPS DNS record]
    D[Driver scanner<br/>Wi-Fi to cellular] -->|HTTP/3, connection ID<br/>survives address change| L4[Layer 4 LB<br/>routes by QUIC CONNECTION ID<br/>not by four-tuple]
    L4 --> E
    E -->|HTTP/2 or HTTP/1.1 keep-alive<br/>low-loss path| G[API gateway]
    G -->|HTTP/2, gRPC, Chapter 70| S1[Shipment service]
    G -->|HTTP/1.1 keep-alive pool| S2[Legacy booking service]
    S1 -->|HTTP/2| S3[Event service]
```

```
 PHONE (lossy, roaming)                          DATA CENTRE (no loss, sub-ms RTT)

 browser ---- HTTP/3 (QUIC/UDP) ----+
   |   fallback: HTTP/2 over TCP    |
                                    v
 scanner -- HTTP/3 --> L4 LB ----> EDGE ---- HTTP/2 or 1.1 keep-alive ----> GATEWAY
                       routes by    terminates QUIC + TLS                     |
                       CONNECTION   advertises h3 via Alt-Svc        HTTP/2 (gRPC)
                       ID, so       and HTTPS DNS records                     |
                       migration                                       SERVICES
                       survives

 Per-stream blocking only   |   TCP head-of-line blocking exists but loss is ~0,
 matters HERE, at the edge  |   so HTTP/2 multiplexing is pure gain here
```

**The shape to remember: the newest protocol at the edge, where loss and mobility live, and the simplest adequate protocol inside, where they do not.**

## 72.7 Request Flow

The driver scanner uploading a scan over HTTP/3, changing network partway through:

```mermaid
sequenceDiagram
    participant S as Scanner
    participant L as L4 LB (routes by connection ID)
    participant E as Edge (QUIC)
    participant G as Gateway

    S->>L: Initial (ClientHello, padded to 1200 bytes)
    L->>E: forward (connection ID C1 -> edge 4)
    E-->>S: Handshake (ServerHello, certificate, finished)
    Note over S,E: ONE round trip: transport and TLS 1.3 together
    S->>E: stream 0: POST /scans (body, 40 KB)
    E->>G: HTTP/2 POST /scans
    Note over S: Wi-Fi lost, phone moves to cellular, NEW IP address
    S->>L: packet from new address, connection ID C1
    L->>E: same edge 4, because routing uses C1, not the address
    E-->>S: PATH_CHALLENGE
    S->>E: PATH_RESPONSE
    Note over S,E: new path validated, stream 0 continues
    G-->>E: 201 Created
    E-->>S: stream 0: 201 Created
    Note over S,E: no timeout, no new handshake, no retry
```

```
Same upload over HTTP/2 on TCP:

  scanner --SYN/ACK + TLS (2-3 RTT)--> edge, POST /scans ...
  Wi-Fi lost, new IP
  old TCP connection is dead; scanner does not know yet
  ... waits for 30 s read timeout ...
  new TCP connection, new TLS handshake (2-3 RTT)
  retry POST /scans  (must be idempotent: Chapter 20)

That 30 s wait is Section 72.1's "11 percent over ten seconds".
```

1. **The handshake is one round trip,** because QUIC carries TLS 1.3 inside its own handshake.
2. **The upload is one stream;** if a packet is lost, only this stream waits.
3. **The address change keeps the connection,** because packets carry a connection ID and the load balancer routes on it.
4. **The server validates the new path** before sending much to it, which prevents an attacker redirecting traffic by spoofing addresses.
5. **The edge converts to HTTP/2** for the low-loss hop to the gateway, so nothing behind the edge has to know QUIC exists.

## 72.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Connection pool (HTTP/1.1) | Reuse TCP connections, one request each at a time | Pool exhausted by slow responses | Bound pool, timeouts, circuit breaker (Chapter 60) |
| Framing layer (HTTP/2, HTTP/3) | Interleave streams on one connection | Implementation bugs, reset floods | Current server versions, per-connection reset limits |
| HPACK / QPACK tables | Header compression | Memory abuse via large tables | Bounded table size in `SETTINGS` |
| Flow control windows | Stop one stream starving others | Default 64 KB window throttles fast links | Raise initial windows on high bandwidth-delay paths |
| `MAX_CONCURRENT_STREAMS` | Concurrency per connection | Too low serialises requests; too high invites abuse | 100 to a few hundred, plus per-connection rate limits |
| ALPN negotiation | Picks `h2` or `http/1.1` during TLS | Silent fallback to HTTP/1.1 | Log negotiated protocol per request |
| `Alt-Svc` / HTTPS DNS record | Advertises HTTP/3 | Advertised while UDP is blocked | Client fallback; monitor h3 share |
| QUIC connection IDs | Identify connections independent of address | L4 balancer hashing four-tuple breaks migration | Connection-ID-aware load balancing |
| 0-RTT | Request data in the first flight | Replay of non-idempotent requests | Early data for safe methods only, `425 Too Early` |
| `GOAWAY` | Graceful drain | Abrupt close mid-stream on deploy | Send `GOAWAY`, wait for in-flight streams |
| Version translation at proxies | h3 to h2 to h1.1 across hops | Smuggling through inconsistent lengths | Validate and normalise framing |

## 72.9 Production Example

**Google designed QUIC and deployed it before it was standardised.** The SIGCOMM 2017 paper *The QUIC Transport Protocol: Design and Internet-Scale Deployment* describes running it for Chrome and mobile apps talking to Google services, and reports measurable reductions in search latency and a substantial reduction in YouTube rebuffering, with the largest gains on the slowest and lossiest connections. That last point is the whole of Section 72.5.4: the benefit concentrates in the tail, which is exactly where averages hide it.

**Meta moved the large majority of its app traffic to QUIC and HTTP/3** using its open source `mvfst` implementation, and wrote publicly about the reductions in request errors and tail latency it saw in its mobile apps, particularly in regions with poor networks. Their write-up is also candid about the operational work: load balancers that route by connection ID, so that migration and server restarts do not break connections, are part of their published design (Katran and its QUIC support).

**Cloudflare enabled HTTP/3 for its customers early** using its open source `quiche` library and has published extensively on the deployment, including measurement of where HTTP/3 helps and where it does not. Cloudflare, Google and AWS also jointly disclosed the HTTP/2 Rapid Reset attack in 2023 (Section 72.5.8), and the disclosure posts are an excellent account of how multiplexing changes the shape of denial of service.

**Uber published its experiments with QUIC for its rider and driver apps,** motivated by Section 72.1's environment exactly: phones on congested, lossy cellular networks. The reported gains were again concentrated in tail latency.

**gRPC is the canonical HTTP/2 deployment inside data centres** (Chapter 70), and the reason Chapter 30 had to explain why connection-level load balancing fails for multiplexed protocols.

## 72.10 Advantages

- **HTTP/2 removes HTTP-layer head-of-line blocking** and the six-connection ceiling, so one connection carries a whole page.
- **Header compression** saves significant uplink bandwidth on request-heavy pages.
- **Fewer connections** mean fewer handshakes, warmer congestion windows, and less server memory.
- **HTTP/3 removes transport-layer head-of-line blocking,** so loss affects one stream rather than all of them.
- **QUIC's one round trip handshake,** and 0-RTT on resumption, cut connection latency on high-RTT links.
- **Connection migration** keeps requests alive across network changes on mobile devices.
- **Semantics are unchanged across versions,** so proxies translate freely and applications need no changes.

## 72.11 Limitations

- **HTTP/2 can be slower than HTTP/1.1 on lossy networks,** because one loss stalls and slows every stream.
- **HTTP/1.1 era optimisations become harmful** under HTTP/2 and must be removed deliberately.
- **HTTP/2 prioritisation and server push largely failed** in practice.
- **HTTP/3 needs UDP 443 open,** and some networks block it, so fallback is permanent.
- **QUIC costs more CPU per byte** than kernel TCP with hardware offload.
- **Connection migration needs connection-ID-aware load balancing,** which many layer 4 balancers lack.
- **Encrypted transport headers reduce network-level observability** and debugging needs new tooling.
- **0-RTT is replayable,** restricting it to idempotent requests.
- **Multiplexing creates new abuse patterns,** such as Rapid Reset.

## 72.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| HTTP/1.1 keep-alive pools | Simplicity, debuggability, no multiplexing state | One request per connection; pool exhaustion | You need HTTP/2 to multiplex |
| HTTP/2 | One connection, header compression, no layer 7 HOL | TCP HOL and whole-connection backoff on loss | Many connections and handshakes |
| HTTP/3 at the edge | Per-stream loss isolation, 1-RTT, migration | CPU, UDP exposure, new tooling, fallback path | Tail latency on lossy and mobile networks |
| HTTP/3 inside the data centre | Uniformity | Cost with almost no benefit on low-loss links | Nothing meaningful is lost |
| 0-RTT | One fewer round trip on resumption | Replay risk | One RTT added on resumed connections |
| Domain sharding (HTTP/1.1 only) | More parallel connections | Handshakes, defeats HTTP/2 coalescing | Six connections per origin |
| Bundling assets | Fewer requests under HTTP/1.1 | Coarse cache invalidation | Many small requests, cheap under HTTP/2 |
| Terminating at the edge | Origin stays simple | Two protocol hops, translation risk | Origin must run QUIC itself |

The trade at the centre: **each version moves head-of-line blocking down a layer, and each move costs operational complexity.** HTTP/2 is worth that cost almost everywhere. HTTP/3 is worth it where loss and mobility are real, which in practice means between the user and your edge, and rarely anywhere behind it.

## 72.13 Common Mistakes

- **Assuming a newer version is uniformly faster,** and measuring only averages.
- **Leaving domain sharding, spriting and bundling in place** after moving to HTTP/2.
- **Constructing an HTTP client per request,** which discards the connection that makes HTTP/2 worthwhile.
- **Balancing HTTP/2 connections at layer 4** and getting skewed backends (Chapter 30).
- **Routing QUIC by four-tuple,** which breaks connection migration silently.
- **Shipping an HTTP/3-only client** with no TCP fallback for networks that block UDP.
- **Accepting 0-RTT for non-idempotent requests.**
- **Forgetting to open UDP 443** in security groups and firewalls, then concluding HTTP/3 "does not help".
- **Not logging the negotiated protocol,** so regressions by version are invisible.
- **Forwarding client-supplied `Content-Length` when translating h2 to h1.1.**
- **Leaving HTTP/2 flow control windows at defaults** on high bandwidth, high latency paths.
- **Running HTTP/3 to the origin for its own sake** and paying CPU for no benefit.

## 72.14 Interview Questions

1. What is head-of-line blocking, and where does it occur in each HTTP version?
2. Why can HTTP/2 be slower than HTTP/1.1 on a lossy network?
3. Why was QUIC built on UDP rather than as a change to TCP?
4. How does QUIC make a connection survive a change of IP address, and what must the load balancer do for it to work?
5. Why could HTTP/3 not reuse HPACK?
6. What is 0-RTT, and why is it restricted to idempotent requests?
7. How does a client discover that a server supports HTTP/3?
8. Which HTTP version would you use between services in one data centre, and why?
9. Why do HTTP/1.1 performance techniques hurt under HTTP/2?
10. What did the HTTP/2 Rapid Reset attack exploit?
11. Why does connection-level load balancing break with HTTP/2?

## 72.15 Production Best Practices

- **Serve HTTP/3 with HTTP/2 fallback at the edge;** terminate QUIC there.
- **Use HTTP/2 or keep-alive HTTP/1.1 pools behind the edge,** where loss is negligible.
- **Remove HTTP/1.1 workarounds** (sharding, spriting, excessive bundling) when you adopt HTTP/2.
- **Share one HTTP client per destination per process,** and let it keep its connections.
- **Log the negotiated protocol on every request** and break latency percentiles down by protocol and network type.
- **Open UDP 443** and make layer 4 balancing connection-ID-aware before announcing HTTP/3.
- **Accept 0-RTT only for safe, idempotent methods.**
- **Send `GOAWAY` and drain** on deploys, so multiplexed streams finish cleanly.
- **Raise HTTP/2 flow control windows** on high bandwidth-delay paths.
- **Keep servers and proxies patched;** protocol implementation bugs are the main HTTP/2 and HTTP/3 risk.
- **Normalise framing at every version-translating proxy.**
- **Use least-request balancing or client-side balancing for multiplexed traffic** (Chapter 30).

## 72.16 Summary

HTTP is one set of semantics carried by three wire formats. The meaning of a request, its method, status, headers and caching rules, is defined once in RFC 9110 for every version. What changed is framing, and the history of that framing is one problem solved twice: head-of-line blocking, first at the HTTP layer and then at the transport layer.

**HTTP/1.1 carries one request at a time per connection,** so a slow response blocks everything behind it. Pipelining failed because responses still returned in order and intermediaries mishandled it, so browsers parallelised with six connections per origin, and a decade of practice, from domain sharding to bundling, existed only to work around that ceiling and the handshake each connection costs.

**HTTP/2 fixed the HTTP layer** by interleaving frames from many streams on one connection, with HPACK compressing repetitive headers. On clean networks it is substantially faster. But TCP delivers one ordered byte stream, so a single lost packet holds every stream's data until it is retransmitted, and congestion control slows the whole page. On lossy mobile networks that can make HTTP/2 slower than HTTP/1.1, which is Section 72.1's regression: invisible in averages, obvious in the p95 for rural cellular users.

**HTTP/3 fixed the transport layer** by moving to QUIC, built on UDP in user space because TCP itself could not be changed. QUIC delivers each stream independently, merges TLS 1.3 into a one round trip handshake, offers replayable 0-RTT data for idempotent requests, and identifies connections by ID so a phone changing networks keeps its requests alive. Its costs are CPU, UDP that some networks block, encrypted headers that defeat packet-level debugging, and load balancers that must route by connection ID, without which migration fails silently as it did for the scanners.

The design follows from where loss and mobility live. **Put the newest protocol at the edge and terminate it there. Behind the edge, use HTTP/2 or keep-alive HTTP/1.1,** because a data centre link loses almost nothing. Then measure by protocol and network type, because every version's benefit concentrates in the tail and every regression hides in the average.

## 72.17 Quick Revision Notes

- **One semantics (RFC 9110), three wire formats:** HTTP/1.1 (text, TCP), HTTP/2 (binary frames, one TCP connection), HTTP/3 (frames on QUIC over UDP).
- **HTTP/1.1:** one request at a time per connection; pipelining failed; **six connections per origin.**
- **HTTP/2:** streams, frames, HPACK, flow control, `MAX_CONCURRENT_STREAMS`. **Removes layer 7 HOL; keeps TCP HOL.**
- **On loss, HTTP/2 stalls every stream and halves the whole page's congestion window.** It can lose to HTTP/1.1 above about 1 to 2 percent loss.
- **QUIC:** user-space transport on UDP, independent streams, TLS 1.3 built in, **1-RTT new, 0-RTT resumed.**
- **0-RTT is replayable:** idempotent requests only.
- **Connection IDs enable migration.** The L4 balancer must route by connection ID, not four-tuple.
- **QPACK replaces HPACK** because QUIC does not order streams relative to each other.
- **Discovery:** `Alt-Svc: h3=":443"` or HTTPS DNS records. **Always fall back to TCP.**
- **Server push is dead;** use preload and `103 Early Hints`. Priorities: RFC 9218 `Priority` header.
- **HTTP/3 at the edge, HTTP/2 or HTTP/1.1 keep-alive inside.**
- **Remove HTTP/1.1 workarounds** under HTTP/2. **Share HTTP clients;** never build one per request.
- **Log the negotiated protocol** and read percentiles per protocol and network type.

## 72.18 Mini Quiz

1. HTTP/2 multiplexes requests on one connection. Why does a lost packet still delay unrelated responses?
2. Why was the mobile p95 in Section 72.1 worse after enabling HTTP/2, while desktop improved?
3. Why did QUIC's connection migration fail for the scanners even after HTTP/3 was enabled?
4. Why is 0-RTT limited to idempotent requests?
5. You run 40 services in one data centre. Should they talk HTTP/3 to each other?
6. Why does domain sharding become harmful under HTTP/2?
7. Why did HTTP/3 need a new header compression scheme?

**Answers**

1. Because HTTP/2's streams exist only above TCP, and TCP delivers a single ordered byte stream. The frames of many responses are interleaved into one sequence of bytes, and when a segment is lost the receiving kernel holds every later byte until the retransmission fills the gap, regardless of which HTTP/2 stream those bytes belong to. A response whose frames all arrived intact therefore cannot be read by the application until a packet carrying part of a different response is resent. HTTP/2 removed head-of-line blocking at the HTTP layer and left it in the transport, and only a transport that understands streams, which is QUIC, can remove it there.

2. Because HTTP/2's trade depends on packet loss and the two groups were on different networks. On clean desktop connections, one warm connection with compressed headers and no repeated handshakes is a clear gain. On rural cellular links losing 2 to 3 percent of packets, every loss stalls all 74 requests instead of one connection's share, and congestion control halves the sending rate of the whole page rather than of one connection among eighteen. Because those users are a minority, the average improved while the p95 regressed, which is why protocol changes must be judged by percentile and network type.

3. Because migration depends on every hop routing packets by QUIC connection ID, and the layer 4 balancer hashed on the four-tuple. When a scanner changed network its source address changed, so the hash changed and its packets went to a backend holding no state for that connection, which could neither decrypt nor continue it, so the client started again exactly as it would with TCP. The fix is a connection-ID-aware balancer, typically one where servers encode their own identifier into the connection IDs they issue, so any balancer instance can route a packet correctly whatever its source address.

4. Because 0-RTT data is sent before the handshake completes, using keys from a previous session, and the server cannot prove it is not a replay. An attacker who captures the first flight can resend it and the server processes it again. For a `GET` of a tracking page that is harmless; for a request that books a collection or charges a payment, it performs the action twice. So servers accept early data only for safe, idempotent methods, and a proxy forwarding early data marks it with `Early-Data: 1` so the origin can answer `425 Too Early` and force a retry after the handshake.

5. Generally no. QUIC's advantages are per-stream loss isolation, a faster handshake, and connection migration. Inside a data centre loss is close to zero, round trips are sub-millisecond, pooled connections make handshake cost irrelevant, and servers do not change addresses. What remains are QUIC's costs: more CPU per byte than offloaded kernel TCP, less mature tooling, and packet captures that show only ciphertext. HTTP/2, often as gRPC, gives the multiplexing benefit with mature tooling. HTTP/3 belongs between your users and your first proxy.

6. Because HTTP/2's performance depends on one connection, and sharding deliberately creates more. Each shard needs its own DNS lookup, TCP and TLS handshakes and a cold congestion window, the overhead HTTP/2 exists to remove. If the shards cannot be coalesced, because they resolve to different addresses or are not covered by one certificate, the browser keeps separate connections whose prioritisation cannot see each other, so low-priority images on one compete with critical scripts on another. Under HTTP/2, serve everything from as few origins as possible.

7. Because HPACK assumes header blocks are processed in the order sent, since both ends must update a shared dynamic table identically, and HTTP/2 gets that ordering free from TCP. QUIC deliberately does not order streams relative to one another, so a header block on one stream could refer to a table entry inserted by a block on another that has not arrived. Using HPACK unchanged would corrupt the table or make every stream wait for every other, reintroducing the head-of-line blocking QUIC removes. QPACK sends table updates on dedicated streams and lets the encoder decide whether a block may depend on entries the decoder might not have yet, trading some compression for independence.

## 72.19 Hands-on Exercise

**Part 1: see the six-connection ceiling.** Serve a page with 80 small images over HTTP/1.1 with TLS. Open browser devtools, look at the waterfall, and count the connections and the queued requests.

**Part 2: enable HTTP/2.** Turn on `server.http2.enabled` in Spring Boot or `http2 on` in nginx. Reload, confirm the Protocol column shows `h2`, and compare the waterfall. Note the single connection and the absence of queueing.

**Part 3: add packet loss.** On Linux, use `tc qdisc add dev eth0 root netem loss 3% delay 75ms` on the server or a router. Measure page load for HTTP/1.1 with domain sharding and for HTTP/2, twenty runs each, and compare medians and p95. Reproduce the crossover in Section 72.5.4.

**Part 4: enable HTTP/3.** Configure nginx with `listen 443 quic` and `Alt-Svc`, open UDP 443, and repeat Part 3. Confirm the Protocol column shows `h3` from the second load onward, and explain why the first load did not.

**Part 5: block UDP.** Drop UDP 443 with a firewall rule and confirm the browser falls back to HTTP/2 without an error. Then write a client that only speaks HTTP/3 and watch it fail, which is the reason fallback must be built in.

**Part 6: break migration.** Put a layer 4 balancer that hashes on the four-tuple in front of two QUIC servers. Start a large upload from a laptop and switch networks mid-transfer. Observe the failure. Then read how a connection-ID-aware balancer encodes a server identifier into connection IDs, and explain how it fixes the problem.

**Part 7: measure the client mistake.** Write a Java loop that makes 1,000 calls to an HTTP/2 service, first constructing a new `HttpClient` per call and then sharing one. Compare total time and count the TLS handshakes on the server.

## 72.20 Further Reading

- RFC 9110 (HTTP Semantics), RFC 9112 (HTTP/1.1), RFC 9113 (HTTP/2), RFC 9114 (HTTP/3), RFC 9000 (QUIC), RFC 9204 (QPACK), RFC 7541 (HPACK), RFC 9218 (Extensible Prioritization), RFC 9460 (SVCB and HTTPS DNS records), RFC 8470 (Using Early Data in HTTP).
- Ilya Grigorik, *High Performance Browser Networking*, O'Reilly, freely available online, for TCP, TLS, HTTP/1.1 and HTTP/2 performance from first principles.
- Robin Marx's articles and talks on HTTP/3 and QUIC head-of-line blocking and prioritisation, for the clearest explanation of what QUIC does and does not fix.
- Langley et al., *The QUIC Transport Protocol: Design and Internet-Scale Deployment*, SIGCOMM 2017.
- Meta Engineering, posts on deploying QUIC and HTTP/3 with `mvfst`, and the Katran load balancer.
- Cloudflare blog posts on HTTP/3, `quiche`, and the HTTP/2 Rapid Reset disclosure; Google Cloud's companion post on the same attack.
- Uber Engineering's post on employing QUIC to improve mobile app performance.
- Chapter 7 of this book for round trip arithmetic, Chapter 29 for request smuggling, Chapter 30 for load balancing multiplexed connections, Chapter 68 for TLS, and Chapter 70 for gRPC on HTTP/2.

---

**Next chapter: Chapter 73, WebSockets.** Everything in this chapter is request and response: the client asks and the server answers. WebSockets turn one HTTP request into a long-lived, two-way channel where either side can speak at any time, and with that comes a new set of problems: connections that die silently, fan-out across a fleet, slow consumers, and the question of what happens to messages sent while a client was reconnecting.
