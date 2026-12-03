# Chapter 79: Bandwidth

## 79.1 Problem Statement

A release adds a disruption banner to the tracking platform. When weather or a strike affects a region, every tracking response for a shipment in that region carries a short notice: "Deliveries in the North West may be delayed by one day."

The implementation is four lines. On each request, read the key `network:status` from Redis, a JSON document describing all 900 warehouses, about 40 KB, then pick out the region the shipment is in, about 200 bytes. In staging, at 50 requests per second, it moved 2 MB per second and nobody noticed.

**In production the evening ramp began at 18:00.** At about 7,800 requests per second, the Redis node's outbound traffic crossed 2.5 Gbps, its baseline network allowance. The node kept up, because it was spending burst credits that allowed short periods at up to 10 Gbps.

**At 19:12 the credits ran out.** At 12,000 requests per second the key alone was 12,000 x 40 KB = 480 MB per second, 3.84 Gbps, and the node was now held to 2.5. Packets queued and were dropped. **Every key on that shard slowed down, not just the banner:** Redis GET p99 went from 0.4 milliseconds to 900, tracking API threads waited on Redis, and tracking p99 reached 6 seconds for 47 minutes.

**The dashboards were green.** Redis CPU was 18 percent, memory 40 percent, operations per second normal. Nobody had graphed bytes per second per node, and the only evidence was a counter on the network interface named `bw_out_allowance_exceeded`, rising steadily.

**Three things about the incident are worth stating plainly:**

**The internal traffic was 200 times the external traffic.** Each response sent the client 200 bytes of banner and pulled 40 KB across the data centre to produce it.

**The value changed once a minute and was read 720,000 times per change.** It is Chapter 76's read:write lesson, arriving through the network instead of the CPU.

**And the failure was invisible to every capacity number except the one nobody estimated.** QPS was fine. Memory was fine. CPU was fine. Bandwidth is the fourth resource, and it is the one people forget.

## 79.2 Why This Problem Exists

**Bandwidth is consumed by bytes, and most estimates count requests.** Two endpoints with the same QPS can differ by a thousand times in bytes, and the per-request size is rarely written down.

**Units are mixed constantly.** Networks are specified in bits per second, payloads in bytes, bills in gigabytes per month, and storage in binary units. A factor of 8 or of 1,000 is easy to lose between them.

**Most traffic is internal and unmonitored.** Cache reads, database results, replication, log shipping, and service-to-service calls usually exceed what leaves for the internet, and are graphed far less often.

**Network limits are per node and often soft.** Cloud instances have a baseline bandwidth and a burst allowance, packet-rate limits, and connection-tracking limits. A node can exceed its baseline for a while, which makes the failure arrive late, during the peak, rather than in testing.

**Distance limits throughput as well as latency.** A single TCP connection across an ocean cannot fill a fast link unless its window is large enough and loss is low, so the bandwidth you buy is not the bandwidth one transfer gets.

**And bandwidth costs money in a way CPU does not.** Data leaving a cloud provider, and data crossing zones and regions inside it, is billed per gigabyte, so a design's traffic pattern is also a line on the monthly bill.

## 79.3 Real World Analogy

A city's water supply.

The reservoir holds plenty of water. That is storage. The treatment works can clean plenty of water. That is CPU. **But the water reaches the houses through pipes, and each pipe has a diameter.**

A new housing estate connects to an existing main. Each house uses an ordinary amount of water. Then someone fits every house with a garden sprinkler that runs off a fire hydrant connection: each house now draws two hundred times what it needs, to water one flowerbed. **The reservoir is full and the treatment works are idle, and nobody on the street has any pressure.** That is Section 79.1: a full Redis node with idle CPU, and a saturated pipe.

**The main can surge for a while,** drawing on pressure stored in the network, which is why the problem appears forty minutes into the evening rather than at once.

**Long pipelines are slow to fill,** and a pipe across a mountain range delivers less than its diameter suggests unless the pressure is kept up. That is the bandwidth-delay product.

**And the water company bills by volume at the boundary,** cheaply inside the city and expensively for water sent to the next county. That is egress pricing.

## 79.4 Simple Explanation

**Bandwidth is bytes per second on a link.** Every request moves bytes in and bytes out, on every hop it touches.

```
bandwidth on a link = requests per second x bytes per request on that link x 8
                      (bits per second, which is how links are specified)
```

**Four places to estimate it:**

```
NORTH-SOUTH     clients to the platform and back: API, static assets, uploads
EAST-WEST       inside the platform: cache, database, replication, logs, services
PER NODE        each node's own interface limits: baseline, burst, packet rate
LONG DISTANCE   across regions: bandwidth-delay product, loss, bulk transfers
```

**The conversions to carry:**

```
1 byte              = 8 bits
1 Gbps              = 125 MB/s
1 Mbps sustained    = ~324 GB per month
1 TB per month      = ~3 Mbps average
```

**And the questions this chapter answers for the tracking platform:**

```
How much leaves for the internet, and what does it cost?
How much moves internally, and on which nodes?
Which single node or key carries the most bytes?
How long does a bulk copy across regions take?
```

## 79.5 Technical Deep Dive

### 79.5.1 Units, without the traps

| Quantity | Usual unit | Trap |
|---|---|---|
| Link capacity | Gbps, Mbps (bits, decimal) | Bytes to bits is x8 |
| Payload | KB, MB (bytes) | KiB is 1,024 bytes, KB is 1,000; ~2 to 10% difference |
| Monthly transfer | GB, TB (bytes, decimal) | Billing uses decimal gigabytes |
| Storage | GiB, TiB in many tools | Mixed with decimal in dashboards |
| Packet rate | packets per second | Small packets hit pps limits before bandwidth limits |

**Per second to per month, and back:**

```
1 month ~ 2.6 million seconds

1 Mbps   = 125 KB/s  x 2.6M s    = ~324 GB / month
1 Gbps   = 125 MB/s  x 2.6M s    = ~324 TB / month
1 TB / month  / 2.6M s           = ~385 KB/s  = ~3.1 Mbps average
```

**Average is not peak.** A link carrying 1 TB a month averages 3 Mbps and may peak at four times that in the evening, exactly as requests do (Chapter 76).

### 79.5.2 Bytes on the wire for one request

**The payload is not the whole message.** Headers, encryption framing, and packet headers are added on every request.

```
REQUEST (GET /track/9F31KQ7ZT2LA from an integration)
  request line, Host, Authorization (API key), User-Agent,
  Accept, Accept-Encoding, traceparent                     ~400 B
  TLS record framing + TCP/IP headers                      ~100 B
                                                           -------
                                                           ~0.5 KB in

RESPONSE
  status line, Content-Type, Content-Encoding, Cache-Control,
  ETag, RateLimit-* (Chapter 62), traceparent              ~450 B of headers
  body: tracking view JSON                                 1.2 KB raw
                                                           ~0.4 KB gzipped
  TLS framing + TCP/IP headers                             ~150 B
                                                           -------
  uncompressed                                             ~1.8 KB out
  gzipped                                                  ~1.0 KB out
```

**Headers are almost half of a compressed response.** On HTTP/1.1 they are sent in full every time. HTTP/2 and HTTP/3 compress them against previous requests on the same connection (Chapter 72), which matters most for exactly this kind of small, repetitive API traffic.

**The polling pattern offers a larger saving.** Chapter 75 found that about 97 percent of polls return an unchanged shipment. With an `ETag`, an unchanged poll is answered with headers only:

```http
GET /track/9F31KQ7ZT2LA HTTP/1.1
If-None-Match: "v42"

HTTP/1.1 304 Not Modified
ETag: "v42"
Cache-Control: private, max-age=0
RateLimit-Remaining: 847
```

```java
// Spring: ETag on the tracking view's version. An unchanged poll costs
// a cache lookup and ~0.35 KB on the wire, with no body serialised.
@GetMapping("/track/{code}")
public ResponseEntity<TrackingView> track(@PathVariable String code, WebRequest request) {
    TrackingView view = trackingService.track(code);
    String etag = "\"v" + view.version() + "\"";
    if (request.checkNotModified(etag)) {
        return null;                       // Spring has already set 304 and the ETag
    }
    return ResponseEntity.ok().eTag(etag).body(view);
}
```

```
Polls per day:           192 M,  ~97% unchanged       = ~186 M could be 304s
Saving per 304:          ~1.0 KB - ~0.35 KB           = ~0.65 KB
Saving per day:          186 M x 0.65 KB              = ~121 GB of ~260 GB
```

**Conditional requests remove nearly half the API's outbound bytes,** without changing the request count, and also save the serialisation and compression CPU of Chapter 78.

### 79.5.3 North-south: what leaves for the internet

**The tracking API:**

```
PEAK (19:00)
  out:  12,000 req/s x ~1.0 KB          = ~12 MB/s   = ~96 Mbps
  in:   12,000 req/s x ~0.5 KB          = ~6 MB/s    = ~48 Mbps
  uncompressed responses would be       x1.8         = ~173 Mbps out

PER DAY AND MONTH
  out:  260 M x ~1.0 KB                 = ~260 GB/day   = ~7.8 TB/month
  with 304s for unchanged polls         = ~139 GB/day   = ~4.2 TB/month
```

**A hundred megabits per second at peak is modest.** The API's external bandwidth is not where this platform's network risk lies, which is itself a useful finding: effort belongs elsewhere.

**The tracking page's static assets, through the CDN (Chapter 32):**

```
Page views:                      2.5 M / day
First visits (~40%):             1.0 M x ~600 KB (JS, CSS, fonts, images, gzipped)  = 600 GB
Repeat visits (~60%):            1.5 M x ~50 KB  (HTML, revalidations)               =  75 GB
                                                                                    -------
                                                                                    ~675 GB/day
                                                                                    ~20 TB/month

Evening peak:  12% of page views in the busiest hour = ~83 views/s x ~270 KB avg
               = ~22 MB/s = ~180 Mbps from the CDN
Origin:        at ~98% CDN hit ratio, ~13.5 GB/day reaches the origin
```

**The static page outweighs the API by about 2.6 times in bytes,** and the CDN carries 98 percent of it. Without the CDN, the origin's outbound traffic would be dominated by JavaScript bundles, not tracking data.

**Proof-of-delivery photos, upload and download:**

```
UPLOAD (drivers' phones, over mobile networks)
  200,000 / day x ~200 KB            = ~40 GB/day in
  over ~10 delivery hours            = ~1.1 MB/s = ~9 Mbps average, ~27 Mbps at 3x peak

DOWNLOAD (recipients and support, through the CDN)
  full photo: ~30% of recipients     60,000 x 200 KB     = ~12 GB/day
  thumbnails on delivered pages      ~1 M x 20 KB        = ~20 GB/day
                                                          ~32 GB/day, ~1 TB/month
```

**The decision that dominates photo bandwidth is made on the phone.** A camera original is about 4 MB. Uploading originals would be 800 GB a day over mobile networks, and Section 79.5.8 shows what it would do to the driver waiting for the upload to finish.

### 79.5.4 Connections and handshakes

**Opening a connection costs bytes, round trips, and CPU before any data moves.** A full TLS handshake sends the server's certificate chain, typically 3 to 5 KB, and takes one round trip with TLS 1.3 after the TCP handshake's own round trip (Chapter 68).

**An integration that opens a new connection for every request pays this every time:**

```
192 M polls/day x ~5 KB handshake       = ~960 GB/day
compared with the polls' own responses  = ~192 GB/day

the certificate chain costs FIVE TIMES the data
```

**Plus two round trips of latency per request and an asymmetric-crypto operation at the load balancer for each one.** Connection reuse, keep-alive, and TLS session resumption remove almost all of it, and HTTP/2 multiplexes many requests on one connection. Publish client guidance and measure new connections per second per API key; a client with a ratio of new connections to requests near 1 is paying the handshake every time.

### 79.5.5 East-west: inside the platform

**The internal flows at the evening peak:**

| Flow | Calculation | Peak rate |
|---|---|---|
| API to Redis (GETs) | 7,200/s x ~1.3 KB | ~9.4 MB/s, ~75 Mbps |
| API to Redis (SETs on miss) | 1,200/s x ~1.3 KB | ~1.6 MB/s, ~13 Mbps |
| Replicas to API (miss queries) | 1,200/s x ~8 KB (shipment + 20 event rows) | ~9.6 MB/s, ~77 Mbps |
| WAL to each replica | ~10 GB/day, night peak ~1 MB/s | ~8 Mbps per replica |
| Kafka produce, night peak | 300/s x ~500 B | ~0.15 MB/s |
| Kafka replication (RF 3) | 2 copies of produce | ~0.3 MB/s |
| Kafka consumers (4 groups) | 4 x produce | ~0.6 MB/s |
| Log shipping, uncompressed | 390 GB/day, evening peak ~3x average | ~13 MB/s, ~108 Mbps |
| Log shipping, compressed | ~10x smaller | ~1.3 MB/s |

**Uncompressed log shipping is the largest single internal flow.** It is larger than the cache traffic and larger than the database results, and it is rarely in anyone's bandwidth estimate. Compressing in transit, which every common log shipper supports, cuts it by about ten times.

**Zones turn internal flows into a bill.** With three zones and a service whose primary lives in one, about two thirds of the calls to it cross a zone boundary, and cloud providers typically charge for traffic crossing zones in each direction.

```
Redis reads, per day:     260 M x 0.6 L1 miss x ~1.3 KB   = ~200 GB/day
cross-zone share:         ~2/3                            = ~135 GB/day, ~4 TB/month

Database results:         read replicas placed in each zone, with zone-local
                          routing for reads: cross-zone share near zero
```

**Placing read replicas and cache replicas in every zone and routing reads to the local one** removes most cross-zone bytes, at the cost of reading from a replica that may lag (Chapter 47). Writes still cross to the primary's zone, but writes are the small side of a 50:1 ratio.

### 79.5.6 Per-node limits and hot keys

**Every node has its own network limits, and cloud instances usually have several:**

```
BANDWIDTH        a baseline, and for smaller sizes a burst allowance funded by credits
PACKET RATE      packets per second; small packets hit this before bandwidth
CONNECTIONS      tracked flows per interface, when security groups track state
```

**Smaller instance sizes advertised as "up to" a figure often sustain only a fraction of it,** with the rest available for limited periods. A node that is fine in a load test lasting ten minutes can fail forty minutes into a real peak, which is Section 79.1.

**The hot key, worked:**

```
BEFORE                         key network:status, 40 KB, read on every request
  12,000 req/s x 40 KB         = 480 MB/s   = 3.84 Gbps out of ONE Redis node
  node baseline                ~2.5 Gbps   -> throttled when burst credits run out
  bytes sent to clients        12,000 x ~200 B = 2.4 MB/s     (internal: 200x external)

FIX 1: per-region keys         network:status:NW (~200 B)
  12,000 x 0.2 KB              = 2.4 MB/s  = ~19 Mbps

FIX 2: L1 cache for 5 s        60 instances refresh every 5 s
  60 / 5 x 40 KB               = 480 KB/s  = ~4 Mbps

either fix: ~1,000x less
```

```java
// The shared, slowly changing value is cached per instance for a few
// seconds. Staleness of 5 s on a banner that changes once a minute is
// invisible; 1,000x less traffic on the Redis node is not.
private final LoadingCache<String, NetworkStatus> networkStatus =
    Caffeine.newBuilder()
        .maximumSize(1)
        .refreshAfterWrite(Duration.ofSeconds(5))   // background refresh, no stall
        .build(key -> redis.get("network:status", NetworkStatus.class));

public Optional<String> bannerFor(Region region) {
    return networkStatus.get("network:status").noticeFor(region);
}
```

**Finding big and hot keys before they find you:**

```
$ redis-cli --bigkeys          # largest key of each type, by sampling
$ redis-cli --memkeys          # keys using the most memory
$ redis-cli --hotkeys          # most frequently accessed (requires an LFU policy)

127.0.0.1:6379> INFO stats
total_net_output_bytes:94818457600
instantaneous_output_kbps:468750.12      <- KB/s despite the name: ~3.8 Gbps, the incident
```

**On the host, the interface's allowance counters are the direct evidence:**

```
$ ethtool -S eth0 | grep allowance
     bw_in_allowance_exceeded: 0
     bw_out_allowance_exceeded: 1843021     <- packets queued or dropped
     pps_allowance_exceeded: 0
     conntrack_allowance_exceeded: 0
```

**Graph bytes per second per node, and alert on these counters,** alongside CPU and memory. A shard's network is shared by every key on it, so one hot key degrades all of them.

### 79.5.7 Long distance: the bandwidth-delay product

**A TCP connection can only have one window of unacknowledged data in flight,** so its throughput is at most the window divided by the round-trip time.

```
throughput <= window / RTT

London to the US East coast, RTT ~80 ms
  64 KB window (no window scaling)     64 KB / 0.08 s  = 800 KB/s  = ~6.4 Mbps
  to sustain 100 Mbps you need         100 Mbps x 0.08 s / 8       = 1 MB of window
  to sustain 1 Gbps you need                                        = 10 MB of window
```

**Modern operating systems scale windows automatically, but loss still caps a single connection.** The Mathis approximation for a long-lived TCP flow is roughly `MSS / (RTT x sqrt(loss))`:

```
MSS 1,460 B, RTT 80 ms, loss 0.01%
  1,460 / (0.08 x 0.01) x ~1.2  = ~2.2 MB/s  = ~18 Mbps per connection
```

**Cross-region transfers use parallel streams for this reason,** and replication tools that use a single connection can lag on a long, slightly lossy path even with a fast link.

**The tracking platform's disaster recovery region:**

```
CONTINUOUS
  WAL                          ~10 GB/day
  photos                       ~44 GB/day
  Kafka mirror                 ~2.5 GB/day
                               ~57 GB/day = ~0.66 MB/s = ~5 Mbps average
                               comfortable on any link, even at 4x peak

INITIAL SEED (or rebuilding a lost region)
  hot database ~4.8 TB (year 3)    at 1 Gbps effective:    4.8 TB / 125 MB/s = ~11 hours
                                   at 100 Mbps effective:                    = ~4.4 days
  photos ~59 TB                    at 1 Gbps effective:                      = ~5.5 days
```

**Bulk copies are measured in days.** Where the data is large enough, providers offer physical transfer devices shipped by courier, because for tens of terabytes a lorry still beats a link. The planning consequence is that a disaster-recovery region must be seeded and kept current long before it is needed: you cannot copy 59 TB in an emergency.

### 79.5.8 Bandwidth as latency

**Transfer time is size divided by bandwidth, and on slow links it dominates.**

```
200 KB photo, driver's phone
  good 4G uplink, ~10 Mbps          0.16 s
  weak signal, ~1 Mbps              1.6 s
  very weak, ~250 kbps              6.4 s

4 MB original, same links           3.2 s,  32 s,  128 s
```

**A driver waiting two minutes to upload a photo at every door is a product failure,** which is why the client resizes before uploading, and uploads in the background with retry and resumption so the driver can move on.

**TCP slow start makes the first round trips special.** A new connection begins with an initial congestion window of 10 segments, about 14 KB, and roughly doubles it each round trip. A response under 14 KB arrives in one round trip; a 100 KB response on a fresh connection needs several.

```
tracking response, ~1 KB         one round trip
tracking page first load, ~600 KB   several round trips per connection,
                                    which is why it comes from a CDN edge
                                    a few milliseconds away (Chapter 32)
```

**Keep the critical first response small, and keep connections warm.** On mobile networks with 50 to 100 millisecond round trips, every extra round trip is visible to the user.

### 79.5.9 What bandwidth costs

**Illustrative planning prices.** Real prices vary by provider, region, volume tier, and contract; check yours. These are of the right order for list prices at moderate volume:

```
internet egress from a cloud region     ~$0.08 per GB
CDN egress                              ~$0.04 per GB
crossing between zones                  ~$0.01 per GB in each direction
between regions                         ~$0.02 per GB
ingress                                 usually free
```

**The tracking platform's monthly transfer bill, today:**

| Flow | Volume per month | Price | Cost |
|---|---|---|---|
| API egress, before 304s | 7.8 TB | $0.08 | ~$620 |
| API egress, with 304s | 4.2 TB | $0.08 | ~$335 |
| Static assets via CDN | 20 TB | $0.04 | ~$800 |
| Photos via CDN | 1 TB | $0.04 | ~$40 |
| Cross-zone, Redis | 4 TB | $0.02 | ~$80 |
| Cross-zone, logs uncompressed | ~7.8 TB | $0.02 | ~$155 |
| Cross-zone, logs compressed | ~0.8 TB | $0.02 | ~$15 |
| DR region replication | ~1.7 TB | $0.02 | ~$35 |
| **Total, with the fixes** | | | **~$1,300** |

**And the cost of the mistakes in this chapter, priced the same way:**

```
integrations opening a connection per request    +960 GB/day  = ~29 TB/month  ~$2,300
uploading photo originals instead of resized     +760 GB/day ingress: free in money,
                                                 expensive in drivers' time
Section 79.1's hot key, cross-zone for 3 h/day   ~480 MB/s x 2/3 x 10,800 s
                                                 = ~3.5 TB/day = ~100 TB/month   ~$2,000
```

**The hot key would have cost more per month than all of the platform's correct traffic.** Bandwidth mistakes appear on two dashboards: latency, when a link saturates, and the bill, when it does not.

## 79.6 Architecture Diagram

```mermaid
graph TB
    I[Integrations<br/>reuse connections: 5 KB handshake<br/>vs 1 KB response] --> LB[Load balancer, TLS<br/>in ~48 Mbps, out ~96 Mbps at peak<br/>304s cut egress ~47%]
    B[Browsers] --> CDN[CDN<br/>static ~20 TB/month<br/>~180 Mbps at peak, 98% hit]
    CDN -->|~2% to origin| LB
    D[Drivers' phones<br/>resize 4 MB to 200 KB] --> OBJ[Object storage<br/>photos in ~40 GB/day]
    OBJ --> CDN
    LB --> API[API fleet, 3 zones]
    API -->|~75 Mbps| R[Redis shard<br/>baseline ~2.5 Gbps, burst 10<br/>ONE hot 40 KB key = 3.84 Gbps]
    API -->|~77 Mbps, zone-local| DB[(Read replicas, one per zone)]
    API -->|108 Mbps raw, ~11 compressed| LOG[Log cluster]
    DB -.->|WAL ~10 GB/day| DR[DR region<br/>~57 GB/day, ~5 Mbps<br/>seed: 11 h to 5.5 days]
```

```
  INTERNET (north-south)
    integrations  ---> LB (TLS)   in ~48 Mbps / out ~96 Mbps at peak
                                  304 Not Modified for unchanged polls: -47% egress
                                  new connection per request: +5 KB handshake each
    browsers      ---> CDN        static ~675 GB/day, ~180 Mbps peak, 98% hit
    drivers       ---> object     photos ~40 GB/day in, resized ON THE PHONE (20x)
                       storage

  INSIDE (east-west), evening peak
    API -> Redis          ~75 Mbps   (7,200 GET/s x 1.3 KB)
    API <- replicas       ~77 Mbps   (zone-local reads: no cross-zone cost)
    API -> logs           ~108 Mbps raw, ~11 compressed  <- largest internal flow
    Kafka                 < 10 Mbps total

  PER NODE
    one Redis shard: baseline ~2.5 Gbps, burst to 10 on credits
    network:status (40 KB) x 12,000/s = 3.84 Gbps  -> throttled at 19:12
    fix: per-region keys or a 5 s L1 cache          -> ~1,000x less

  LONG DISTANCE
    DR replication ~57 GB/day (~5 Mbps); seeding 4.8 TB = ~11 h at 1 Gbps
    one TCP stream at 80 ms RTT, 0.01% loss: ~18 Mbps -> use parallel streams
```

## 79.7 Request Flow

Section 79.1's evening, at the network layer.

```mermaid
sequenceDiagram
    participant C as Callers
    participant API as API instance (x60)
    participant R as Redis shard (baseline 2.5 Gbps)
    participant N as Node network allowance

    C->>API: 18:00, 6,500 req/s
    API->>R: GET network:status (40 KB) per request
    R->>N: 260 MB/s = 2.1 Gbps, under baseline
    C->>API: 18:30, 7,800 req/s
    R->>N: 2.5 Gbps: baseline crossed
    Note over N: burst credits spent to allow more
    C->>API: 19:00, 12,000 req/s
    R->>N: 480 MB/s = 3.84 Gbps
    Note over N: 19:12 credits exhausted: held to 2.5 Gbps.<br/>bw_out_allowance_exceeded rising
    N-->>R: packets queued and dropped
    R-->>API: ALL keys on the shard slow: GET p99 0.4 ms -> 900 ms
    API-->>C: tracking p99 6 s for 47 minutes
    Note over R: CPU 18%, memory 40%: every graph green<br/>except the one nobody had drawn

    Note over API,R: FIX: 5 s L1 cache of the shared value
    API->>R: 60 instances x 1 GET per 5 s = 480 KB/s
```

1. **The failure scaled with bytes, not requests,** so it appeared only when request rate times value size crossed the node's limit.
2. **Burst credits delayed it,** turning a deterministic limit into a forty-minute fuse.
3. **The interface is shared by every key,** so one hot key degraded the whole shard.
4. **CPU and memory were irrelevant,** which is why the dashboards did not show it.
5. **The fix reduced bytes per request,** not capacity, by 1,000 times.

## 79.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Bytes per request | The multiplier | Never written down | Measure request and response sizes per endpoint |
| Headers and framing | Overhead on every message | Ignored for small payloads | HTTP/2 header compression; trim headers |
| Compression | Fewer body bytes | Off, or applied to tiny bodies | gzip or brotli for text above ~1 KB |
| Conditional requests | Skip unchanged bodies | Full bodies for unchanged polls | `ETag` and `304` |
| Connection reuse | Avoid handshakes | New TLS connection per request | Keep-alive, resumption, client guidance |
| CDN | Offload static and blobs | Origin serves bundles and photos | Long cache lifetimes, versioned assets |
| East-west flows | Internal traffic | Unestimated, unmonitored | Per-flow estimate; bytes per node graphs |
| Zone placement | Cross-zone traffic and cost | Two thirds of calls cross zones | Zone-local replicas and routing |
| Per-node allowance | Interface limits | Baseline exceeded; burst masks it | Graph bytes/s per node; alert on allowance counters |
| Hot keys | Concentrated bytes | One big key read per request | Local caching, split keys, `--hotkeys` |
| Long-distance links | Cross-region throughput | Single stream capped by window or loss | Parallel streams; window tuning |
| Transfer pricing | Monthly bill | Mistakes appear as cost | Price each flow in the estimate |

## 79.9 Production Example

**Netflix's Open Connect** is the clearest published case of bandwidth driving architecture. Rather than serving video from cloud regions, Netflix places its own caching appliances inside internet service providers' networks and at exchange points, filled during off-peak hours, so that the overwhelming majority of its traffic is served from a box near the viewer and never crosses the long-haul internet. It is Section 79.5.3's CDN reasoning taken to its conclusion: when bytes dominate, move the bytes, not the servers.

**Cloudflare's blog posts on the relative cost of bandwidth around the world** compared what it costs to deliver traffic in different regions and found differences of many times between the cheapest and most expensive markets, driven by local transit prices and interconnection. The lesson for estimation is that the price column in Section 79.5.9 is not a constant; where your users are is part of the bandwidth estimate.

**AWS's EC2 documentation on instance network bandwidth** describes baseline bandwidth, burst bandwidth funded by a credit mechanism for smaller instance sizes, and separate allowances for packets per second and tracked connections. The ENA driver exposes counters such as `bw_out_allowance_exceeded` that increment when an allowance is exceeded. This is the documented mechanism behind Section 79.1: a node can exceed its baseline for a while and then be held to it, and the counter is the only direct evidence.

**Meta's "Scaling Memcache at Facebook"** paper describes incast congestion, where a web server's requests to many cache servers return at once and overflow switch buffers. The fix was a sliding window on the client that limits outstanding requests, trading a little latency for avoiding packet loss. It is a reminder that bandwidth problems are not only about sustained rates: bursts of many responses converging on one link cause loss at rates well below the link's average capacity.

## 79.10 Advantages

- **The fourth resource is estimated,** so a release cannot saturate a link unseen.
- **Bytes per request become a design parameter,** shrunk by compression, `304`s, and header trimming.
- **Hot keys and big keys are found** before they degrade a shard.
- **Internal flows are visible,** including the ones larger than external traffic.
- **Zone placement cuts cost** without changing behaviour.
- **Cross-region plans are realistic,** with seed times measured in days.
- **The transfer bill is predictable,** and mistakes are priced before they ship.

## 79.11 Limitations

- **Bytes per request vary with content,** so averages can hide heavy endpoints.
- **Cloud network allowances are not always published in full,** and must be measured.
- **Burst behaviour makes short load tests misleading.**
- **Compression ratios depend on the data,** and binary data does not compress.
- **Mobile network conditions vary widely,** so upload estimates are ranges.
- **Pricing changes and varies by region and contract.**
- **Some internal flows are hard to attribute,** such as service mesh sidecars and health checks.

## 79.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Compression | ~65% fewer body bytes | ~0.1 ms CPU per response | More bandwidth and egress cost |
| ETags and `304` | Skip unchanged bodies | Version tracking per resource | Full bodies for every poll |
| Long-lived connections | No repeated handshakes | Connection state on the load balancer | Handshake bytes and round trips per request |
| CDN | Offload and low latency | CDN cost, invalidation (Chapter 32) | Origin serves every byte |
| Zone-local reads | No cross-zone cost | Replica lag | Two thirds of reads billed across zones |
| Local caching of shared values | Removes hot-key traffic | Seconds of staleness | One node carries every read of the key |
| Smaller instance sizes | Lower cost | Lower baseline bandwidth | Bigger instances with headroom |
| Resizing uploads on device | 20x less upload | Lower resolution | Slow uploads, larger storage |
| Continuous DR replication | Recovery region always current | Ongoing transfer | Days to seed in an emergency |

The trade at the centre: **bytes are cheapest when they are never sent.** Caching close to the consumer, sending only what changed, and shrinking what must be sent beat buying a bigger pipe, and the right amount of staleness to accept for that is usually seconds.

## 79.13 Common Mistakes

- **Estimating requests and never bytes.**
- **Confusing bits and bytes,** losing a factor of 8.
- **Ignoring headers and framing** on small responses.
- **Sending full bodies to pollers** when nothing changed.
- **New TLS connections per request** from integrations.
- **Serving static assets and photos from the origin.**
- **Unmonitored internal flows,** especially uncompressed log shipping.
- **Reading a large shared key on every request.**
- **Graphing CPU and memory per node but not bytes per second.**
- **Load tests too short to exhaust burst credits.**
- **Assuming a fast link means a fast single transfer** across regions.
- **Planning to seed a disaster-recovery region during the disaster.**
- **Uploading camera originals** from mobile devices.
- **Leaving transfer cost out of the estimate** until the bill arrives.

## 79.14 Interview Questions

1. How do you estimate the bandwidth an API needs at peak? What goes into bytes per request?
2. Convert 7.8 TB per month into an average bit rate. What would you expect the peak to be?
3. Why might internal traffic exceed external traffic, and where would you look first?
4. A Redis node is at 18 percent CPU and the service is timing out. What would you check?
5. How do conditional requests reduce bandwidth for a polling API?
6. Why can one TCP connection not fill a fast transatlantic link?
7. How long does it take to copy 5 TB to another region, and what would you do about it?
8. What drives cross-zone transfer cost, and how do you reduce it?
9. Why should a mobile app resize photos before uploading?
10. What is a hot key, and how do you find and fix one?

## 79.15 Production Best Practices

- **Record request and response sizes per endpoint,** and put bytes per request in the estimate.
- **Compress text responses** and use HTTP/2 or HTTP/3 for header compression.
- **Support `ETag` and `304`** on anything that is polled.
- **Require connection reuse from integrations** and monitor new connections per request.
- **Serve static assets and blobs from a CDN** with long, versioned cache lifetimes.
- **Estimate east-west flows** as carefully as north-south, including logs.
- **Compress logs in transit.**
- **Keep reads zone-local** with replicas in every zone.
- **Graph bytes per second per node** and alert on interface allowance counters.
- **Cache shared, slowly changing values locally** for a few seconds.
- **Scan for big and hot keys** regularly.
- **Load test long enough** to exhaust burst allowances.
- **Replicate continuously to the DR region,** and know the seed time.
- **Price every flow** and review the transfer bill against the estimate monthly.

## 79.16 Summary

Section 79.1's banner read a 40 KB key from Redis on every tracking request to extract 200 bytes. At 12,000 requests per second that was 3.84 Gbps out of one Redis node with a baseline of about 2.5, carried for forty minutes on burst credits and then throttled. Every key on the shard slowed, tracking p99 reached 6 seconds, and the dashboards showed 18 percent CPU and 40 percent memory, because nobody had estimated or graphed the fourth resource. The fix, caching the shared value per instance for five seconds or splitting it by region, cut the traffic by about a thousand times.

**Bandwidth is requests times bytes per request, on every link a request touches.** Bytes per request include headers and framing: a tracking response is 1.2 KB of JSON, about 0.4 KB gzipped, and about 1 KB on the wire once 450 bytes of headers and framing are added. At peak the API sends about 96 Mbps to the internet and 260 GB a day. Because 97 percent of polls return an unchanged shipment, `ETag` and `304 Not Modified` remove nearly half of those bytes without changing the request count. Connection reuse matters more still: an integration that opens a TLS connection per request sends five times more handshake than data.

**External traffic is often not the largest.** The tracking page's static assets outweigh the API by 2.6 times and belong on a CDN. Inside the platform, cache reads, database results, and especially uncompressed log shipping each rival or exceed the API's egress, and zones turn them into a bill unless reads are served from replicas in the same zone. Every node has its own limits for bandwidth, packets, and connections, often with a burst allowance that masks the baseline in short tests, and one hot key concentrates bytes onto a single interface shared by every other key on that shard.

**Distance and device constrain bandwidth too.** A single TCP stream across an 80 millisecond round trip is limited by its window and by loss, about 18 Mbps at 0.01 percent loss, so cross-region copies use parallel streams, and seeding a disaster-recovery region takes hours for the database and days for the photos: it must be done long before it is needed. On a driver's phone, uploading a 4 MB original over a weak signal takes minutes, which is why resizing on the device is both a bandwidth and a product decision.

Finally, **bandwidth has a price.** Egress, cross-zone, and cross-region transfer are billed per gigabyte, so every flow in the estimate is also a line on the monthly bill. Priced the same way, Section 79.1's hot key would have cost more per month than all of the platform's correct traffic, which is the clearest argument for estimating bytes before shipping a feature rather than after.

## 79.17 Quick Revision Notes

- **Bandwidth = requests/s x bytes per request x 8** (bits, as links are specified).
- **1 Gbps = 125 MB/s. 1 Mbps sustained ~ 324 GB/month. 1 TB/month ~ 3 Mbps average.**
- **Tracking response:** 1.2 KB JSON -> ~0.4 KB gzipped -> ~1.0 KB on the wire with headers and framing.
- **API at peak:** ~96 Mbps out, ~48 Mbps in. 260 GB/day, 7.8 TB/month.
- **ETag + 304** for unchanged polls: ~47% less API egress.
- **TLS handshake ~5 KB:** new connection per poll = 5x the data. Reuse connections.
- **Static via CDN:** ~675 GB/day, 2.6x the API; 98% offload.
- **Photos:** resize 4 MB -> 200 KB on the phone; ~40 GB/day upload.
- **East-west:** Redis ~75 Mbps, DB results ~77 Mbps, logs ~108 Mbps raw (compress them).
- **Cross-zone:** ~2/3 of calls to a single-zone service. Zone-local replicas.
- **Per node:** baseline, burst credits, pps, conntrack. Alert on `bw_out_allowance_exceeded`.
- **Hot key:** 40 KB x 12,000/s = 3.84 Gbps. Fix: local cache or split key, ~1,000x less.
- **BDP:** throughput <= window / RTT. Loss caps one stream (~18 Mbps at 80 ms, 0.01%).
- **Seeding DR:** 4.8 TB at 1 Gbps ~ 11 h; 59 TB of photos ~ 5.5 days.
- **Slow start:** first ~14 KB in one round trip. Keep critical responses small.

## 79.18 Mini Quiz

1. An endpoint serves 12,000 requests per second with 1 KB responses. What is its outbound bandwidth in Mbps, and how much does it send per month at an average of 3,000 per second?
2. Why is the API's external bandwidth not this platform's main network risk?
3. A Redis node shows 18 percent CPU, yet every key on it is slow. What is the likely cause, and what is the evidence?
4. How much does an integration that opens a new TLS connection for each poll add, compared with the poll's response?
5. How long does it take to copy 4.8 TB to another region at 1 Gbps, and what does that imply?
6. A single TCP transfer between London and Virginia reaches only 15 Mbps on a 10 Gbps link. Why?
7. Why does resizing photos on the driver's phone matter more than any server-side optimisation for uploads?

**Answers**

1. 12,000 x 1 KB = 12 MB per second, times 8 is 96 Mbps. For the month, use the average rate rather than the peak: 3,000 x 1 KB = 3 MB per second, times about 2.6 million seconds in a month, is about 7.8 TB. Mixing the two is a common error in both directions: sizing links on the monthly average underestimates the peak by four times on this platform, and multiplying the peak by the seconds in a month overstates the bill by the same factor. Links are sized on peak bits per second; bills are computed from total bytes.

2. Because at about 96 Mbps at peak it is small compared with any modern link, and it is spread across a load balancer designed for far more. The estimate is useful precisely because it shows this, directing attention to where the risk is: the static assets, which are larger but sit on a CDN; the internal flows, such as uncompressed log shipping and cache traffic, which are comparable in size and less monitored; and individual nodes, where a single hot key can concentrate several gigabits per second on one interface. A bandwidth estimate that stops at the internet boundary misses most of the bytes.

3. The node's network interface is saturated or throttled. A shard's interface carries the traffic of every key on it, so when one key, or the total, exceeds the node's allowance, packets are queued and dropped for all keys and every command's latency rises, even though Redis's single thread is mostly idle. The evidence is in bytes, not operations: `instantaneous_output_kbps` and `total_net_output_bytes` in `INFO stats`, bytes per second on the host, and the interface's allowance counters, such as `bw_out_allowance_exceeded`, rising. `redis-cli --bigkeys` and `--hotkeys` then identify which key is responsible.

4. About five times the response's bytes, plus latency and CPU. A full TLS handshake sends the server's certificate chain and handshake messages, around 3 to 5 KB, against a response of about 1 KB. Across 192 million polls a day that is around 960 GB of handshakes against 192 GB of responses. Each new connection also adds the TCP and TLS round trips before the request can be sent, and an asymmetric cryptographic operation at the load balancer. Keep-alive, HTTP/2 multiplexing, and TLS session resumption remove almost all of it, so client guidance and monitoring of new connections per request are worth more than any server-side tuning here.

5. 4.8 TB is 4.8 million MB; at 1 Gbps, which is 125 MB per second, that is about 38,400 seconds, roughly 11 hours, and that assumes the full link rate is achieved, which long-distance TCP often does not without parallel streams. At 100 Mbps effective it would be about four and a half days. The implication is that a disaster-recovery region cannot be populated during a disaster. It must be seeded in advance and kept current by continuous replication, which for this platform is only about 57 GB a day, around 5 Mbps on average. For much larger datasets, physical transfer devices are often faster than any network link.

6. Because a single TCP connection's throughput is bounded by its window divided by the round-trip time, and by packet loss. At about 80 milliseconds, sustaining 1 Gbps needs a window of about 10 MB; if the window is smaller, throughput is capped regardless of link speed. Even with large windows, a small loss rate limits a long-lived connection: by the Mathis approximation, 0.01 percent loss at 80 milliseconds caps a single stream at roughly 18 Mbps. The remedies are window tuning on both ends and, more reliably, splitting the transfer across many parallel connections so that each one's limit adds up.

7. Because the constraint is the phone's uplink, which the server cannot change. A 4 MB original takes about 32 seconds at 1 Mbps and over two minutes at 250 kbps, which is a driver standing at a doorstep waiting, at every delivery. Resizing to 200 KB before upload cuts that by twenty times, and also reduces upload volume from about 800 GB to 40 GB a day and storage by the same factor (Chapter 77). Server-side compression or faster ingestion cannot help, because the bytes have to cross the slowest link first; only sending fewer of them does.

## 79.19 Hands-on Exercise

**Part 1: measure bytes per request.** For three endpoints, capture full request and response sizes on the wire, including headers, with and without compression. Record headers as a share of the total.

**Part 2: build the north-south sheet.** Multiply by peak and daily request rates for each endpoint, add static assets and uploads, and convert to Mbps at peak and TB per month.

**Part 3: add ETags.** Implement `ETag` and `304` on a polled endpoint. Replay a polling workload and measure the reduction in bytes out and in CPU.

**Part 4: measure handshakes.** Drive the same request rate with connection reuse on and off. Compare bytes, latency, and load balancer CPU.

**Part 5: map east-west flows.** List every internal flow: cache, database, replication, Kafka, logs, service calls. Estimate each at peak and find the largest. Check whether it is compressed.

**Part 6: find the hot key.** Run `redis-cli --bigkeys` and, with an LFU policy, `--hotkeys`. For the largest frequently read key, compute its bandwidth at peak.

**Part 7: exhaust a burst allowance.** On a small cloud instance, run a sustained transfer above its baseline. Record how long until throughput falls, and watch the allowance counters.

**Part 8: test a long path.** Between two regions, measure single-stream and multi-stream throughput with a tool such as `iperf3`. Compare with window over round-trip time.

**Part 9: price it.** Using your provider's prices, compute the monthly transfer bill for each flow, then the cost of one realistic mistake from Section 79.5.9.

## 79.20 Further Reading

- The Netflix Open Connect documentation and Netflix Tech Blog posts on its content delivery architecture.
- Cloudflare blog: "The Relative Cost of Bandwidth Around the World" and its follow-up.
- AWS EC2 documentation on instance network bandwidth, and on monitoring network performance with ENA allowance metrics.
- Nishtala et al., "Scaling Memcache at Facebook," NSDI 2013, for incast and the client-side sliding window.
- Mathis, Semke, Mahdavi, and Ott, "The Macroscopic Behavior of the TCP Congestion Avoidance Algorithm," ACM SIGCOMM CCR, 1997.
- RFC 6928, "Increasing TCP's Initial Window," and RFC 9110 on conditional requests and `ETag`.
- Ilya Grigorik, *High Performance Browser Networking*, for bandwidth, latency, TCP, TLS, and mobile networks.
- Chapter 32 for CDNs, Chapter 35 for Redis, Chapter 47 for read replicas, Chapter 68 for TLS, Chapter 72 for HTTP/2 and HTTP/3, Chapter 76 for the read:write reasoning behind the hot key fix, and Chapter 77 for the photo and replication volumes used here.

---

**Next chapter: Chapter 80, Object-Oriented Programming.** Part 3 moves from sizing systems to designing the code inside them, starting with the object-oriented ideas that every later pattern depends on: encapsulation, abstraction, inheritance, and polymorphism, and when each one helps or hurts.
