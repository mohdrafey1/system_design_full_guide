# Chapter 107: Netflix

## 107.1 Problem Statement

A regional streaming service has 9 million subscribers. Its biggest original series releases its finale at 8 PM on a Sunday, and marketing has spent a month making sure everyone knows.

**3.2 million streams start in the first fifteen minutes.**

Video is delivered through a commercial CDN in front of the company's own origin storage. At an average of 5 Mbps per stream, 3.2 million streams need 16 Tbps; the CDN contract was sized for 4 Tbps of committed capacity. Worse, the episode was published at 7:59 PM, so **every edge cache is cold at the exact moment demand peaks.** Four hundred edge locations miss at once and fetch the same segments from origin. The origin, built for 200 Gbps of cache fills, receives 1.4 Tbps of requests, and its storage tier starts timing out.

**The control plane fails at the same time, for a different reason.** The home page API calls fourteen backend services synchronously to build the page: profile, continue watching, recommendations, artwork, ratings, and so on. The recommendations service slows under the load, with p99 going from 80 milliseconds to 9 seconds. The home page has no timeouts on that call, so its threads pile up waiting, its thread pool exhausts, and **the home page fails for everyone**, including the subscribers whose video would have played perfectly. A slow recommendation row took out the button that starts the finale.

**At 9:10 PM, the cloud provider's load balancing degrades in the company's only region.** Every service is deployed there. The outage is total for 47 minutes, during the most-watched hour in the company's history, and it trends on social media under the show's name.

**Streaming at scale is two problems with opposite shapes. The data plane moves terabits of predictable bytes, so it should be placed close to viewers before anyone asks for them. The control plane is hundreds of small services making decisions, so it must be built on the assumption that any of them can fail at any moment, including the region they run in.**

## 107.2 Why This Problem Exists

**Video bytes dwarf everything else,** and they flow continuously for the whole viewing session. A control-plane request is kilobytes, once; a two-hour film is gigabytes, streamed. Paying for those bytes to cross the internet backbone from a central origin, at peak, is the most expensive thing a streaming service can do.

**Demand is synchronised.** Evenings in each time zone, weekends, and above all releases concentrate viewing into narrow peaks. Capacity sized for the average fails at the moment that matters most, and that moment is announced in advance.

**But a curated catalogue is predictable.** Unlike YouTube (Chapter 106), a subscription service chooses its catalogue, knows its release calendar, and has years of viewing data. It can forecast with useful accuracy what each region will watch tomorrow. **Predictable demand means caches can be filled before the demand arrives,** which is the opposite of the cold-cache stampede in Section 107.1.

**A page built from many services is only as available as their product, unless it is designed not to be.** Fourteen synchronous dependencies at 99.9 percent each give 0.999^14, about 98.6 percent, if any one failure fails the page. **Availability multiplies down through synchronous call chains,** and the only way out is to make most dependencies optional.

**Thousands of device types** (televisions, consoles, phones, browsers, set-top boxes) differ in codecs, DRM systems, screen sizes, and memory. One service must encode, package, and describe content for all of them.

**And cloud regions fail.** Not often, but a region-wide degradation of a shared service such as load balancing or DNS happens to every large cloud provider. A single-region deployment inherits that failure in full.

## 107.3 Real World Analogy

A supermarket chain before a public holiday.

**The naive shop** keeps almost nothing on the shelves and orders from the central warehouse whenever a customer asks for something. On a normal Tuesday it copes. On the day before the holiday, every customer wants the same ten items at once, every shop orders them from the warehouse at the same moment, and the warehouse's loading bay jams. **That is a cold cache meeting synchronised demand.**

**The chain that does it well** forecasts the holiday from last year's sales, and overnight, when the roads are empty, its lorries stock every shop with what that neighbourhood will buy. The shops near universities get more instant noodles; the ones in suburbs get more turkey. On the day itself, nearly everything is bought from a shelf that was filled in advance, and the warehouse is quiet. **That is Open Connect:** forecast, fill overnight, serve locally.

**The checkout is the control plane.** If the card machine fails, a good shop takes cash rather than closing. If the loyalty-points system is down, it sells the groceries anyway and adds the points later. **A failing optional feature must never stop the sale.** Section 107.1's home page closed the shop because the loyalty system was slow.

**And a chain does not depend on one warehouse.** It runs several, each able to supply the others' shops for a while if one floods. That is running active in multiple regions.

## 107.4 Simple Explanation

**Netflix lets subscribers browse a personalised catalogue and stream video on thousands of device types, with playback starting quickly and rarely rebuffering.**

**Two planes, deliberately separated:**

```
CONTROL PLANE  (in the cloud, several regions, active-active)
  everything that is a DECISION: sign-up, sign-in, browse, search,
  recommendations, which file to play, which server to fetch it from,
  DRM licences, bookmarks, billing
  small requests, hundreds of microservices, failure is normal

DATA PLANE  (Open Connect: Netflix's own CDN, largely inside ISPs)
  everything that is BYTES: video and audio segments
  huge volume, predictable content, filled ahead of demand
  served from appliances a few network hops from the viewer
```

**Three ideas carry the whole design:**

| Idea | What it fixes from Section 107.1 |
|---|---|
| **Pre-position content near viewers, filled off-peak from a forecast** | Cold caches and origin stampedes at release time |
| **Every non-essential dependency has a timeout and a fallback** | One slow service failing the whole page |
| **Run active in several regions, and rehearse losing one** | A single region's outage being total |

**And a fourth that saves bandwidth before it is spent:** encode each title individually, so a simple animated show uses far fewer bits than an action film at the same visual quality.

## 107.5 Technical Deep Dive

### 107.5.1 Requirements

**Functional:**

- Subscribers sign in, choose a profile, and browse a personalised home page of rows.
- Search the catalogue; view title details.
- Play any title on any supported device, with adaptive quality, subtitles, and audio tracks.
- Resume where they left off on any device ("continue watching").
- Download titles for offline viewing on mobile.
- Content is encrypted and licensed per device (DRM).

**Non-functional:**

| Requirement | Target | Why |
|---|---|---|
| Playback start | p95 under 2 s | The first seconds decide whether a viewer stays |
| Rebuffering | Very rare, a small fraction of a percent of play time | The strongest predictor of abandonment |
| Video quality | Highest the network sustains, judged perceptually | Subscribers pay for quality |
| Control-plane availability | 99.99% for "can I press play" | Downtime is public and costs subscribers |
| Region failure | Survive the loss of a whole region with minutes of disruption | Regions do fail |
| Data plane cost | Minimise transit bandwidth | Bandwidth is the largest variable cost |
| Bookmarks | Eventually consistent across devices within seconds | Cross-device resume |

### 107.5.2 Back of the envelope estimates

Design targets for this chapter, not Netflix's figures:

**Peak streaming:**

```
Accounts:                 250M
Peak concurrency:         10% of accounts streaming at the evening peak = 25M streams
Average delivered rate:   5 Mbps (4K TVs at 15+, phones at ~1)
Peak egress:              25M x 5 Mbps = 125 Tbps
```

**No single site can serve 125 Tbps, and the internet backbone would charge dearly to carry it.** Spread across thousands of ISP locations, it is a few hundred gigabits to a few terabits at each, which is the scale of a handful of servers.

**The catalogue:**

```
Titles:                   ~50,000 hours of content
Renditions per title:     ~10 resolutions/bitrates x 3 codecs (H.264, HEVC, AV1)
Average rendition rate:   ~3 Mbps = ~1.35 GB per hour
Video:                    50,000 h x 30 x 1.35 GB = ~2 PB
Plus audio tracks, subtitles in dozens of languages, and DRM variants: a few PB in total
```

**A few petabytes is the most important number in this chapter.** It means the entire catalogue is small enough to replicate widely, and the popular part of it, a fraction of the catalogue that accounts for most viewing, fits on a single rack of storage-dense servers. **YouTube's catalogue grows by petabytes per day (Chapter 106) and can never be fully pre-positioned. Netflix's can.**

**Per ISP site:**

```
An ISP with 2M subscriber households, 15% streaming at peak, 5 Mbps
  = 300,000 streams x 5 Mbps = 1.5 Tbps
At ~100 Gbps served per appliance, ~15 to 20 appliances, with headroom
Overnight fill of new and newly popular content, say 40 TB in an 8-hour window:
  40 x 10^12 x 8 bits / 28,800 s = ~11 Gbps, during the ISP's quietest hours
```

**The control plane:**

```
Home page loads:          100M daily active profiles x 5 loads = 500M/day
                          = ~6,000/s average, ~30,000/s peak
Fan-out per home page:    tens of backend calls  -> ~1M internal requests/s at peak
Playback heartbeats:      25M streams, one every ~60 s = ~420,000 writes/s
Playback starts:          a few thousand per second, spiking at releases
```

**Two findings:** the control plane is a high-RPS microservice system whose biggest risk is fan-out and dependency failure, not raw volume; and heartbeats are the largest write stream, so bookmarks must be cheap, idempotent, latest-wins writes.

### 107.5.3 The control plane and the data plane

```
            +------------------- CONTROL PLANE (cloud, 3+ regions) -------------------+
device ---> | edge gateway -> API (GraphQL federation) -> hundreds of services         |
   |        | playback service: entitlement, manifest, DRM licence, STEERING          |
   |        | data: Cassandra (multi-region), EVCache, in-memory catalogue datasets   |
   |        +-------------------------------------------------------------------------+
   |                         | "fetch from these appliances, in this order"
   |                         v
   +-- video segments --> OPEN CONNECT APPLIANCE inside the viewer's ISP
                              (filled overnight from the forecast;
                               on a miss, falls back to the next appliance in the list)
```

**The boundary is clean and deliberate.** The control plane never serves video bytes. The data plane makes no business decisions: an appliance serves the files it holds to clients carrying valid, signed URLs, and reports its health and contents. Each side can be scaled, deployed, and failed independently, and a control-plane deploy cannot break playback that is already running.

### 107.5.4 API design

**Device UIs talk to one graph.** Netflix moved its consumer API to federated GraphQL (Chapter 71): each domain team owns a subgraph, and a gateway composes them into a single schema that devices query.

```graphql
# Owned by the home-page team's subgraph; rows resolved from other subgraphs.
type Query {
  homePage(profileId: ID!): HomePage!
}

type HomePage {
  rows(first: Int = 20): [Row!]!
}

type Row {
  id: ID!
  title: String!              # "Continue Watching", "Because you watched ..."
  kind: RowKind!
  items(first: Int = 40): [TitleCard!]!
}

type TitleCard {
  title: Title!
  artworkUrl(width: Int!): String     # personalised artwork, may be null on fallback
  progress: Float                      # 0.0 to 1.0, continue-watching rows only
}

enum RowKind { CONTINUE_WATCHING PERSONALISED TRENDING GENRE }
```

**The playback request is a separate, carefully protected path:**

```http
POST /playback/v1/start
Authorization: Bearer eyJ...
Content-Type: application/json

{ "profileId": "p_31a", "titleId": 81234567,
  "device": { "model": "tv-2024-x", "codecs": ["av1", "hevc", "h264"],
              "hdr": ["dolby-vision", "hdr10"], "drm": "widevine-l1",
              "maxHeight": 2160 } }

200 OK
{ "playbackSessionId": "ps_7c1e",
  "streams": [
     { "id": "v_av1_2160_15000", "codec": "av1",  "height": 2160, "kbps": 15000 },
     { "id": "v_av1_1080_4300",  "codec": "av1",  "height": 1080, "kbps": 4300 },
     { "id": "v_av1_720_2100",   "codec": "av1",  "height": 720,  "kbps": 2100 } ],
  "audio": [ { "id": "a_en_ddp51", "lang": "en", "channels": 6 } ],
  "urls": [
     { "rank": 1, "base": "https://oca-17.isp-a.example.net/...?sig=..." },
     { "rank": 2, "base": "https://oca-04.isp-a.example.net/...?sig=..." },
     { "rank": 3, "base": "https://oca-2.ixp-lon.example.net/...?sig=..." } ],
  "licenseUrl": "https://licence.example.com/widevine/ps_7c1e",
  "resumeAtMs": 1843000 }
```

```http
POST /playback/v1/heartbeat
{ "playbackSessionId": "ps_7c1e", "positionMs": 1903000,
  "stream": "v_av1_1080_4300", "bufferMs": 24000, "url": "oca-17" }
204 No Content
```

**Every field in the start response reflects a design decision.** The stream list is filtered to what this device can decode and is entitled to. The URLs are a ranked list, not a single URL, so the client can fail over between appliances without another control-plane call. The licence is fetched separately from the video, so the encrypted segments are cacheable for everyone while the keys are issued per device. And the resume position is included, so "continue watching" costs no extra request.

### 107.5.5 Data model

| Data | Access pattern | Store |
|---|---|---|
| Catalogue metadata (titles, seasons, artwork, availability by country) | Read on nearly every request, changes in batches | Published as a versioned in-memory dataset to every service (Netflix's Hollow), not queried per request |
| Viewing history and bookmarks | Written by heartbeats, read for resume and recommendations | Cassandra, replicated across regions |
| Precomputed recommendations, rows | Read on every home page | EVCache (memcached-based, replicated) over persistent stores |
| Subscriber, plan, billing | Transactional, lower volume | Relational store |
| Playback and quality events | Enormous append-only stream | Kafka-based pipeline into the data warehouse |
| Open Connect contents and health | Which appliance has which file, which is healthy | Control-plane service fed by appliance reports |

**Catalogue metadata as an in-memory dataset** is the less obvious choice. Every service needs title data constantly, and it changes in batches (a new season, an expiring licence). Instead of every service querying a database, a producer publishes a compact, versioned snapshot plus deltas, and every consumer holds the whole dataset in memory. **Reads become local memory lookups with no network dependency,** and if the producer fails, consumers keep serving the last good version.

```sql
-- Cassandra: viewing history by profile, newest first.
-- Partition per profile, so "what has this profile watched" is one read.
CREATE TABLE viewing_history (
    profile_id    text,
    watched_at    timeuuid,
    title_id      bigint,
    position_ms   bigint,
    duration_ms   bigint,
    device_type   text,
    PRIMARY KEY ((profile_id), watched_at)
) WITH CLUSTERING ORDER BY (watched_at DESC);

-- Latest position per title, for resume. Heartbeats overwrite one cell;
-- Cassandra's last-write-wins on the cell is exactly the semantics wanted.
CREATE TABLE bookmarks (
    profile_id    text,
    title_id      bigint,
    position_ms   bigint,
    updated_at    timestamp,
    PRIMARY KEY ((profile_id), title_id)
);
```

**Bookmarks suit a leaderless, multi-region store (Chapter 46).** The write is a blind overwrite, the latest value is the right one, and a few seconds of cross-region lag only means a phone resumes a few seconds earlier than the television stopped. A strongly consistent store would pay cross-region latency on 420,000 writes per second for no user-visible benefit. **The trap is clock skew:** last-write-wins uses timestamps, and a device with a wrong clock can overwrite a newer position, so the write timestamp should be assigned by the server, never taken from the client.

### 107.5.6 Deep dive one: Open Connect and proactive caching

**Netflix built its own CDN, Open Connect, because no general-purpose CDN is shaped for this workload.** A general CDN caches on demand, for many customers, from a few large points of presence. Netflix's demand is a single customer's, enormous, and predictable, so it can do three things a general CDN cannot.

**First: put the servers inside the ISPs.** Open Connect Appliances (OCAs) are storage-dense servers that Netflix provides to ISPs to install in their own networks, plus larger deployments at internet exchange points. Video served from inside the ISP never crosses the ISP's upstream links, which saves the ISP money and is why ISPs host them.

**Second: fill them before demand, in a window the ISP chooses.**

```
Every day, for each appliance cluster:
  1. FORECAST   what this cluster's viewers will watch tomorrow
                (viewing history in this region, release calendar,
                 trending titles, per-title popularity curves)
  2. PLAN       the set of files that maximises the predicted share of
                bytes served locally, within the cluster's storage
  3. FILL       during the ISP's off-peak window (often overnight), appliances
                download new files, from peers or upstream appliances where
                possible, rather than all from the origin
  4. SERVE      at peak, nearly every request is a hit on a file placed
                before anyone asked for it
```

**This is the inversion that fixes Section 107.1.** A finale published at 8 PM is on every appliance by the afternoon (its release date is known weeks ahead), so at 8 PM the edge is warm, and the origin sees almost nothing. **The cache is filled by a forecast, not by a miss.**

**Third: spread files across a cluster deterministically.** Within a site of many appliances, each file is placed on a subset of them by consistent hashing (Chapter 50), with popular files placed on more of them. Steering then knows which appliances hold a file without asking them, and adding or removing an appliance moves only a small share of files.

```java
@Service
@RequiredArgsConstructor
public class PlacementService {

    private final ConsistentHashRing<Appliance> ring;      // per cluster, virtual nodes
    private final PopularityForecast forecast;

    // How many copies a file gets depends on how much traffic it will serve:
    // a hit series episode needs many appliances' bandwidth, a niche
    // documentary needs one copy for durability of service.
    public List<Appliance> holdersOf(String fileId, String clusterId) {
        double expectedShare = forecast.expectedTrafficShare(fileId, clusterId);
        int copies = (int) Math.max(1, Math.min(ring.size(clusterId),
                Math.ceil(expectedShare * ring.size(clusterId) * HEADROOM)));
        return ring.walk(clusterId, fileId, copies);   // next N distinct appliances on the ring
    }

    private static final double HEADROOM = 1.5;
}
```

**Steering chooses, for each playback, which appliances to use.** The playback service asks steering for the best appliances that hold the chosen files, ranked by network proximity to the client (the ISP's routing information, announced to the appliance over BGP, tells steering which client addresses an appliance serves) and by current health and load.

```java
@Service
@RequiredArgsConstructor
public class SteeringService {

    private final ClientNetworkResolver networks;    // client IP -> serving clusters, nearest first
    private final PlacementService placement;
    private final ApplianceHealth health;            // fed by appliance reports every few seconds
    private final UrlSigner signer;

    public List<RankedUrl> steer(InetAddress client, String fileId, int want) {
        List<RankedUrl> result = new ArrayList<>(want);
        // Walk clusters from nearest (inside the client's ISP) to farthest
        // (an exchange point, then other regions), collecting healthy holders.
        for (Cluster cluster : networks.clustersFor(client)) {
            placement.holdersOf(fileId, cluster.id()).stream()
                    .filter(health::isServing)
                    .sorted(Comparator.comparingDouble(health::loadFactor))   // least loaded first
                    .limit(want - result.size())
                    .forEach(a -> result.add(new RankedUrl(result.size() + 1,
                            signer.sign(a.baseUrl(), fileId, Duration.ofHours(6)))));
            if (result.size() == want) break;
        }
        return result;     // the client tries rank 1, falls back to 2, then 3
    }
}
```

**Why a ranked list matters:** if appliance 17 fails mid-stream, the player moves to the next URL for the next segment, with no control-plane call and usually no visible interruption. **Failover is a client decision made from information the control plane supplied in advance.** That is what lets the data plane keep working even during a control-plane incident: sessions already playing hold their URL lists and continue.

**What an appliance is:** Netflix's published work describes OCAs running FreeBSD and nginx, with engineering effort focused on moving bytes from disk to network efficiently (Section 107.9). The software is deliberately simple. The intelligence (what to store, who to serve) lives in the control plane.

### 107.5.7 Deep dive two: encoding for quality per bit

**Every bit saved is saved on every stream, at every peak, for the life of the title.** That makes encoding efficiency the cheapest bandwidth Netflix can buy.

**The fixed ladder is wasteful.** A single bitrate ladder applied to all content (say 1080p at 5,800 kbps) gives far more bits than needed to a simple animated show and too few to a grainy, fast-moving action film. **Per-title encoding** (published by Netflix in 2015) analyses each title and chooses its own ladder: the bitrates and resolutions at which that title looks best for each bandwidth.

```
Illustrative, not real figures:

                     fixed ladder     per-title: animation   per-title: action film
1080p                5,800 kbps       2,300 kbps             7,500 kbps
720p                 3,000 kbps       1,200 kbps             4,000 kbps
480p                 1,050 kbps         550 kbps             1,800 kbps

The animation reaches the same perceived quality with far fewer bits,
so viewers on slow connections get 1080p instead of 480p. The action
film gets the bits it needs to avoid visible artefacts.
```

**The idea extends to shots.** Netflix's later Dynamic Optimizer work encodes each shot of a title with its own parameters, because a quiet dialogue scene and an explosion within the same film have very different needs. Shot boundaries are natural chunk boundaries, which fits the chunked parallel encoding of Chapter 106: **split by shot, encode each shot at several settings, choose the combination that maximises quality for each target bitrate.**

**"Looks best" needs a measurable definition.** PSNR, the classic metric, correlates poorly with what people see. Netflix developed **VMAF** (Video Multimethod Assessment Fusion), a perceptual quality metric trained on human viewing scores, and open-sourced it in 2016. Every encoding decision above optimises VMAF per bit, not PSNR per bit.

**The pipeline, end to end:**

```
studio master (mezzanine, very high bitrate)
   -> inspect and validate
   -> split into shots / chunks
   -> encode chunks in parallel at many candidate settings, per codec
        H.264 (every device), HEVC (4K and HDR TVs), AV1 (newer devices)
   -> measure VMAF per chunk per setting
   -> choose the per-title (or per-shot) ladder: best quality at each bitrate
   -> assemble streams, package, encrypt per DRM system
        (Widevine, PlayReady, FairPlay)
   -> publish to origin storage; register files with Open Connect
   -> fill appliances on the forecast schedule
```

**This is the opposite trade from YouTube's.** YouTube encodes cheaply first because most uploads are rarely watched (Chapter 106). Netflix knows every title will be streamed at scale, so it spends far more compute per title up front, searching many encodings for the best one, because that compute is repaid in bandwidth on every stream.

### 107.5.8 Deep dive three: a control plane that expects failure

**Section 107.1's home page failed because one slow, optional dependency was allowed to consume the threads of an essential one.** The fix is a set of rules applied to every call between services.

**Rule one: every call has a timeout,** set from the dependency's measured latency, not a default of thirty seconds.

**Rule two: every non-essential call has a fallback.** If personalised recommendations are unavailable, show a precomputed popular row for the subscriber's country. If personalised artwork fails, show the default artwork. If ratings fail, omit them.

**Rule three: isolate dependencies from each other** with bulkheads, so one slow dependency can exhaust only its own share of threads or connections.

**Rule four: stop calling a dependency that is failing,** with a circuit breaker (Chapter 60), so it gets room to recover and callers fail fast instead of waiting.

**Netflix built Hystrix to apply these rules** and open-sourced it; it has since been placed in maintenance mode, with Resilience4j recommended for new work. In Spring Boot:

```yaml
resilience4j:
  timelimiter:
    instances:
      recommendations:
        timeoutDuration: 150ms          # from the dependency's p99.9, plus a margin
  circuitbreaker:
    instances:
      recommendations:
        slidingWindowType: COUNT_BASED
        slidingWindowSize: 100
        failureRateThreshold: 50        # open when half of recent calls fail
        slowCallDurationThreshold: 120ms
        slowCallRateThreshold: 50       # or when half are slow
        waitDurationInOpenState: 10s
        permittedNumberOfCallsInHalfOpenState: 10
  thread-pool-bulkhead:
    instances:
      recommendations:
        maxThreadPoolSize: 40           # this dependency can never take more
        coreThreadPoolSize: 20
        queueCapacity: 20
```

```java
@Service
@RequiredArgsConstructor
public class RecommendationRowsClient {

    private final RecommendationsGrpcClient recs;
    private final FallbackRows fallbackRows;          // precomputed per country, in memory
    private final MeterRegistry metrics;

    // Bulkhead, circuit breaker, and time limit together. Resilience4j's
    // Spring aspects apply them in a fixed order around this method.
    @Bulkhead(name = "recommendations", type = Bulkhead.Type.THREADPOOL)
    @TimeLimiter(name = "recommendations")
    @CircuitBreaker(name = "recommendations", fallbackMethod = "popularInCountry")
    public CompletableFuture<List<Row>> personalisedRows(Profile profile) {
        return CompletableFuture.completedFuture(recs.rowsFor(profile.id(), 20));
    }

    // Same signature plus the exception. Called on timeout, open circuit,
    // full bulkhead, or error. The page still renders, with a worse row.
    private CompletableFuture<List<Row>> popularInCountry(Profile profile, Throwable cause) {
        metrics.counter("homepage.fallback", "dependency", "recommendations",
                "cause", cause.getClass().getSimpleName()).increment();
        return CompletableFuture.completedFuture(fallbackRows.forCountry(profile.country()));
    }
}
```

**Classify every dependency of a page as essential or optional,** and only essential failures may fail the page:

```
HOME PAGE
  essential:  authentication, profile, catalogue (in memory, cannot fail remotely)
  optional:   personalised rows   -> fallback: popular in country
              continue watching   -> fallback: hide the row
              personalised art    -> fallback: default artwork
              ratings, badges     -> fallback: omit

PLAYBACK START
  essential:  entitlement, stream selection, steering, licence
  optional:   resume position     -> fallback: start from the beginning, offer resume later
              quality telemetry   -> fallback: drop it
```

**Retries need a budget.** A retry on a failing dependency multiplies its load exactly when it can least absorb it (Chapter 61). Retries are limited to idempotent calls, use backoff with jitter, and are capped as a fraction of traffic, so a failing dependency sees perhaps 10 percent extra load from retries rather than three times its normal load.

**The edge gateway sheds load by priority.** Under overload, requests that start playback are admitted before requests that prefetch artwork or log telemetry (Chapter 62's priority shedding). Netflix has written about prioritised load shedding at its edge gateway (Zuul) along exactly these lines: **a user waiting for a video to start matters more than a background request.**

**And the whole system is tested by breaking it.** Netflix's Chaos Monkey terminates production instances at random during business hours, so instance loss is routine rather than an incident; later tools injected latency and failures between services and simulated losing an entire region. **A fallback that has never run in production is a hypothesis.** Chaos engineering is how the four rules above are proven to work, continuously, in the real system.

### 107.5.9 Deep dive four: surviving the loss of a region

**Section 107.1's third failure was a single region.** The control plane runs active-active in several cloud regions: every region serves live traffic all the time, and each subscriber is normally routed to a nearby one.

```
                 DNS / traffic steering (by geography, adjustable)
                /                     |                      \
        region US-East          region US-West           region EU
        full stack              full stack               full stack
        Cassandra replica       Cassandra replica        Cassandra replica
        EVCache                 EVCache                  EVCache
              \__________ asynchronous replication ___________/
```

**What active-active requires:**

- **Every region can serve any subscriber.** No data lives only in one region; Cassandra replicates across regions asynchronously, and EVCache replicates cache writes across regions so a moved user does not land on a cold cache.
- **Writes are designed to tolerate cross-region lag.** Bookmarks are last-write-wins (Section 107.5.5); viewing history is append-only; idempotency keys make retried writes safe (Chapter 20). Nothing in the streaming path needs a cross-region transaction.
- **Spare capacity, or the ability to add it fast.** If one of three regions fails, the other two absorb its traffic, so each must reach about 1.5 times its normal load. Holding that idle is expensive; pre-scaling quickly when an evacuation starts is the alternative.

**Region evacuation:**

```
1. Detect: error rates in one region exceed thresholds, or an operator decides
2. Scale:  surviving regions scale up ahead of the shift (autoscaling is too slow
           if it waits for the traffic to arrive)
3. Shift:  steering moves the failing region's users to the survivors in steps,
           watching error rates and latency
4. Serve:  users land on regions that already hold their data (replicated)
5. Return: when the region recovers, shift back gradually
```

**The data plane barely notices.** Video comes from appliances in the ISP, not from any cloud region, and sessions already playing hold their URL lists. **A region evacuation affects new requests to the control plane;** it does not interrupt the bytes already flowing.

**Netflix rehearses this.** Its published Chaos Kong exercises simulate the loss of a whole region by evacuating it deliberately, which is the only way to know that the capacity, replication, and steering actually work at full scale.

### 107.5.10 Personalisation

**Netflix has written that the large majority of what members watch is discovered through recommendations,** which makes personalisation a core system rather than a feature. Its published architecture splits the work by how fresh the result must be:

| Tier | Runs | Latency | Example |
|---|---|---|---|
| **Offline** | Batch, on large data, hours | None for the user | Training models; computing candidate rows for every profile |
| **Nearline** | Triggered by events, seconds to minutes | Not on the request path | Updating rows after the member finishes a title |
| **Online** | On the request | Milliseconds | Final ordering of rows for this device and time of day |

**The home page reads mostly precomputed results** from EVCache, with a thin online layer that adapts them. That is why Section 107.5.8's fallback is credible: if the online layer or the recommendations service is unavailable, the last precomputed rows, or a country-level popular row, are always at hand.

**Even the artwork is personalised.** Netflix has described choosing which image to show for a title per member, for example showing a romantic still to a member who watches romance and an action still to one who watches action, using models that learn which artwork leads members to watch. Artwork is a large fraction of what is fetched to render a home page, so it is served from cache-friendly URLs, with selection done in the control plane.

### 107.5.11 Scaling and failure handling

**Failure table:**

| Failure | Effect | Degradation |
|---|---|---|
| An appliance dies mid-stream | Segments fail from that URL | Player moves to the next ranked URL; no control-plane call |
| A whole ISP cluster down | Local cache unavailable | Steering ranks exchange-point or upstream clusters; more transit, playback continues |
| Forecast misses a surprise hit | Cluster lacks a popular file | Misses served by upstream clusters; the file is filled into the cluster within hours |
| Recommendations slow | Home page dependency degraded | Timeout, circuit opens, popular-in-country rows |
| Catalogue publisher down | No new metadata | Services keep serving the last in-memory version |
| Cassandra node down | Reduced replicas | Quorum reads and writes continue (Chapter 46) |
| Licence service degraded | New playbacks cannot start | Essential: protected with the most capacity headroom and its own bulkheads |
| A whole cloud region degrades | Control plane errors for its users | Evacuate to the other regions; data plane unaffected |
| Release-night spike | Playback starts surge | Pre-scaled control plane; content already filled; priority shedding at the edge |

**Live events break the core assumption,** and they are worth naming because they are the exception that proves the design. A live broadcast cannot be filled overnight, because it does not exist yet. Every viewer wants the same seconds of video at the same moment, so the problem becomes Section 107.1's cold-cache stampede in real time, solved with a different toolkit: low-latency live packaging, tiered fan-out of segments through caches as they are produced, and request coalescing at every tier (Chapter 108). Netflix's own large live events, widely reported in 2024 to have suffered buffering for some viewers, show how different that problem is from on-demand streaming.

## 107.6 Architecture Diagram

```mermaid
graph TB
    D[Devices: TV, phone, browser, console] -->|browse, GraphQL| GW[Edge gateway<br/>auth, routing,<br/>priority load shedding]
    D -->|start playback| GW
    GW --> GQL[GraphQL federation gateway]
    GQL --> HP[Home page subgraph]
    GQL --> TS[Title subgraph]
    HP --> RECS[Recommendations<br/>timeout, breaker, bulkhead]
    HP --> CW[Continue watching]
    HP --> ART[Artwork personalisation]
    RECS -.fallback.-> POP[Popular in country<br/>precomputed, in memory]

    GW --> PB[Playback service]
    PB --> ENT[Entitlement]
    PB --> ST[Steering]
    PB --> LIC[DRM licence]
    PB --> BM[(Cassandra: bookmarks,<br/>viewing history)]
    ST --> OCH[(Appliance health<br/>and contents)]

    subgraph Region["Each of several cloud regions, active-active"]
        GW
        GQL
        HP
        TS
        RECS
        CW
        ART
        PB
        ENT
        ST
        LIC
        BM
        EVC[(EVCache)]
        CAT[In-memory catalogue<br/>versioned dataset]
    end

    D ==>|video segments<br/>ranked URL list| OCA[Open Connect appliances<br/>inside the viewer's ISP]
    OCA -.miss.-> IXP[Appliances at<br/>exchange points]
    IXP -.miss.-> ORG[(Origin storage<br/>in the cloud)]
    ENC[Encoding pipeline<br/>per-title, VMAF, AV1 / HEVC / H.264<br/>DRM packaging] --> ORG
    FC[Popularity forecast<br/>and fill planner] -.nightly fill.-> OCA
    OCA -.health, contents.-> OCH
```

```
                        DEVICES
          | browse / play (small)        | video segments (huge)
          v                              v
 +------- CONTROL PLANE: each region, active-active -------+    DATA PLANE: OPEN CONNECT
 | edge gateway: auth, routing, PRIORITY load shedding      |
 |   |                                                      |    appliance inside ISP  <-- rank 1
 |   +-> GraphQL federation                                 |      | miss / failure
 |   |     home page: recs [timeout|breaker|bulkhead]       |    appliance inside ISP  <-- rank 2
 |   |                 -> fallback: popular in country      |      |
 |   |                 continue watching, artwork (optional)|    appliance at IXP      <-- rank 3
 |   |                                                      |      | miss
 |   +-> playback: entitlement, STEERING, licence           |    origin storage (cloud)
 |         |            | ranked, signed URLs --------------+------^
 |         |            +-> appliance health + contents     |
 |       Cassandra (bookmarks, history, multi-region)       |    filled NIGHTLY from the
 |       EVCache (replicated), in-memory catalogue          |    popularity FORECAST
 +----------------------------------------------------------+
         ^ async replication between regions ^              encoding pipeline:
         region lost -> evacuate users to the others        per-title ladders, VMAF,
                                                            AV1/HEVC/H.264, DRM

   decisions in the cloud, bytes inside the ISP; a control-plane incident
   does not stop video that is already playing
```

## 107.7 Request Flow

```mermaid
sequenceDiagram
    participant D as Device
    participant G as Edge gateway
    participant H as Home page (GraphQL)
    participant R as Recommendations
    participant P as Playback service
    participant S as Steering
    participant L as Licence
    participant O1 as Appliance rank 1
    participant O2 as Appliance rank 2
    participant B as Bookmarks

    D->>G: homePage(profileId)
    G->>H: query
    H->>R: personalised rows (150 ms limit)
    R--xH: timeout
    H->>H: fallback: popular in country
    H-->>D: page renders, one generic row
    Note over H,R: an optional dependency failed,<br/>the page did not

    D->>G: POST /playback/v1/start (codecs, DRM, max height)
    G->>P: start (admitted first under load)
    P->>P: entitlement, choose streams for this device
    P->>S: holders of these files near this client
    S-->>P: 3 ranked, signed URLs
    P->>B: resume position
    B-->>P: 30:43
    P-->>D: streams, URLs, licence URL, resume 30:43
    D->>L: licence request (device-bound)
    L-->>D: keys
    D->>O1: segments
    O1-->>D: 200 (filled last night)
    Note over O1: appliance fails mid-stream
    D->>O2: next segment from rank 2
    O2-->>D: 200
    Note over D,O2: failover with no control-plane call
    D->>P: heartbeat (position, stream, buffer)
    P->>B: bookmark (server timestamp, last write wins)
```

1. **The home page treats recommendations as optional;** a timeout produces a fallback row, not an error.
2. **Playback start is the protected path,** admitted first under load and returning everything the device needs in one response.
3. **Steering returns a ranked list of appliances** that already hold the files, inside the client's ISP where possible.
4. **The licence is fetched separately,** so encrypted segments are shared and cacheable while keys are per device.
5. **Appliance failure is handled by the client,** moving down the list with no control-plane involvement.
6. **Heartbeats keep the bookmark current** with a server-assigned timestamp.

## 107.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Open Connect appliance | Serves segments inside the ISP | Hardware or network failure | Ranked URL list; client fails over |
| Fill planner | Decides what each cluster holds | Forecast misses a surprise hit | Upstream tiers serve misses; refill within hours |
| Placement (consistent hashing) | Which appliances hold which files | Uneven load from popular files | More copies for popular files |
| Steering | Ranks appliances per client | Steering toward unhealthy appliances | Health reports every few seconds; load-aware ranking |
| Encoding pipeline | Per-title, per-shot ladders | Wasted bits or visible artefacts | VMAF-driven selection |
| DRM packaging and licence | Content protection per device | Licence outage blocks playback | Essential tier: headroom, isolation, multi-region |
| Edge gateway | Auth, routing, shedding | Overload treated uniformly | Priority shedding: playback first |
| GraphQL federation | One API over many domains | One subgraph slows the page | Per-field timeouts and nullable optional fields |
| Resilience layer | Timeouts, breakers, bulkheads, fallbacks | One dependency exhausts shared threads | Per-dependency bulkheads and fallbacks |
| In-memory catalogue | Title metadata in every service | Publisher failure | Keep serving the last good version |
| Cassandra and EVCache | Bookmarks, history, rows, multi-region | Cross-region lag; clock skew | Last-write-wins with server timestamps |
| Region steering | Routes users to regions | A region fails | Active-active, pre-scaling, rehearsed evacuation |
| Chaos tooling | Proves the above works | Fallbacks that never ran | Continuous fault injection in production |

## 107.9 Production Example

**The Christmas Eve 2012 outage.** On 24 December 2012, an AWS Elastic Load Balancing problem in the US-East region disrupted Netflix streaming on many devices for hours. Netflix's public write-up was candid that the failure of a single region's shared service had taken down a large part of its service, and in 2013 it described its move to active-active operation across multiple AWS regions: each region capable of serving all users, data replicated with Cassandra, and the ability to shift traffic between regions. Section 107.5.9 is that design, and Section 107.1's third failure is the problem it answered.

**Open Connect.** Netflix announced Open Connect in 2012 and has since described it as delivering its video traffic from appliances placed in ISP networks and at internet exchange points, filled during off-peak windows based on predicted popularity, with clients steered to appliances by a control plane in AWS. Netflix engineers have presented their work on serving very high throughput from a single FreeBSD-based appliance, including talks on reaching 400 Gb/s from one server, which is why a handful of appliances can serve an entire ISP's peak. Netflix's technology blog has also described distributing content within a cluster using consistent hashing and popularity data.

**Per-title encoding and VMAF.** Netflix published *Per-Title Encode Optimization* in 2015, describing ladders chosen per title, and later the Dynamic Optimizer, which optimises encoding per shot. It open-sourced VMAF in 2016, and VMAF has become a widely used perceptual quality metric across the industry. Netflix has also written about adopting AV1 for streaming to supported devices.

**Resilience engineering.** Netflix introduced Chaos Monkey in 2011 and open-sourced it with the Simian Army, later describing Chaos Kong (region evacuation exercises) and a chaos automation platform that runs controlled experiments on production traffic. It open-sourced Hystrix for latency and fault tolerance, Eureka for service discovery (Chapter 63), and Zuul as its edge gateway, and it has written about prioritised load shedding in Zuul. Hystrix is now in maintenance mode, and Resilience4j fills the same role in Spring Boot.

**The API and the data layer.** Netflix has described its move to federated GraphQL for its consumer API and open-sourced the DGS framework, a GraphQL server framework built on Spring Boot. EVCache, its memcached-based replicated cache, and Hollow, its library for distributing in-memory datasets, are both open source. Its 2015 paper with the ACM (*The Netflix Recommender System: Algorithms, Business Value, and Innovation*, Gomez-Uribe and Hunt) states that recommendations account for the large majority of hours streamed, which is why personalisation sits in the core architecture.

## 107.10 Advantages

- **Pre-positioned content turns release-night peaks into cache hits** rather than origin stampedes.
- **Serving from inside ISPs** cuts transit cost and latency, and gives ISPs a reason to host the appliances.
- **Client-side failover across ranked URLs** keeps playback running through appliance and control-plane failures.
- **Per-title and per-shot encoding** saves bandwidth on every stream for the life of each title.
- **Fallbacks on every optional dependency** keep the page and the play button available when features fail.
- **Active-active regions** turn a region failure into a traffic shift.
- **In-memory catalogue data** removes a network dependency from nearly every request.
- **Chaos engineering** keeps the resilience mechanisms honest, continuously.

## 107.11 Limitations

- **Building and operating a CDN** is a large, specialised investment that only makes sense at enormous scale.
- **Forecasts miss:** a surprise hit is served from farther away until the next fill.
- **Live content defeats pre-positioning** and needs a different design.
- **Expensive per-title encoding** only pays off for a catalogue that is watched heavily.
- **Fallbacks degrade the product** silently, and must be monitored or they become the normal state.
- **Active-active needs spare capacity** in every region, or fast and rehearsed pre-scaling.
- **Eventual consistency across regions** brings last-write-wins hazards such as clock skew.
- **Hundreds of microservices** carry real operational and cognitive cost (Chapter 26).

## 107.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Own CDN inside ISPs | Lowest latency, lowest transit cost, full control | Hardware, ISP partnerships, an operations organisation | Pay a general CDN and inherit its shape |
| Proactive fill from a forecast | Warm caches at peak, quiet origin | Forecasting system; storage spent on predictions | Section 107.1's cold-cache stampede at release |
| Ranked URL list to the client | Failover without the control plane | Client complexity; steering must know placement | Every appliance failure needs a new control-plane call |
| Per-title and per-shot encoding | Fewer bits for the same quality | Much more compute per title | Fixed ladders: wasted bits or visible artefacts |
| Timeouts, breakers, bulkheads, fallbacks | Optional failures stay optional | Fallback content to build; degraded states to monitor | One slow service fails the page (Section 107.1) |
| Active-active regions | Region loss is survivable | Duplicate infrastructure, replication, capacity headroom | A region outage is a total outage |
| Last-write-wins bookmarks | Cheap multi-region writes | Clock-skew hazards; no history of conflicts | Cross-region latency on every heartbeat |
| In-memory catalogue | No network call for metadata | Memory per service; a publishing pipeline | Every request depends on a metadata service |
| Chaos engineering | Confidence that failure handling works | Deliberate risk; safeguards to build | Fallbacks that fail the first time they are needed |

The trade at the centre: **spend heavily ahead of time so that the moment of demand is cheap.** Encoding effort, fill bandwidth, spare regional capacity, and fallback content are all paid for before anyone presses play, so that at 8 PM on release night the bytes are already local, the page renders whatever fails, and a region can disappear without anyone noticing more than a pause.

## 107.13 Common Mistakes

- **Serving release-night traffic from a cold, on-demand cache,** so the peak is also the miss storm.
- **Assuming a general CDN's committed capacity** covers a synchronised peak.
- **Returning a single video URL,** so any appliance failure needs a control-plane round trip.
- **No timeouts on internal calls,** or timeouts copied from library defaults.
- **No fallback for optional features,** so they fail the page.
- **Shared thread pools across dependencies,** letting one slow dependency starve the others.
- **Retries without budgets,** multiplying load on a failing dependency.
- **Treating all requests equally under overload,** shedding playback starts along with telemetry.
- **Single-region deployment** for a service whose downtime is public.
- **Active-active on paper,** with no spare capacity or rehearsed evacuation.
- **Client-supplied timestamps for last-write-wins.**
- **One bitrate ladder for all content.**
- **Optimising encodes for PSNR** instead of a perceptual metric.
- **Fallbacks that are never exercised,** discovered broken during the incident they were built for.
- **Unmonitored fallbacks,** so the degraded product quietly becomes the normal one.

## 107.14 Interview Questions

1. Why did Netflix build its own CDN instead of using a commercial one?
2. How does Open Connect avoid a cache stampede when a hugely popular episode is released?
3. What is the difference between the control plane and the data plane here, and why separate them?
4. Why does the playback API return several URLs instead of one?
5. How does steering decide which appliance a client should use?
6. Why does Netflix encode each title differently, and how does it decide the ladder?
7. The recommendations service is slow. Walk through what the home page does.
8. Which dependencies of playback start are essential, and how do you protect them?
9. How does Netflix survive losing an AWS region?
10. Why are bookmarks a good fit for a leaderless, multi-region store, and what is the trap?
11. How would your design change for a live event?
12. Compare Netflix's caching problem with YouTube's.
13. Fourteen synchronous dependencies at 99.9 percent each. What is the page's availability, and how do you raise it?

## 107.15 Production Best Practices

- **Separate the control plane from the data plane** completely; the control plane never serves bytes.
- **Pre-position content by forecast,** filling during off-peak windows, so peaks hit warm caches.
- **Place popular files on more appliances,** using consistent hashing for deterministic placement.
- **Return a ranked list of signed URLs** so clients fail over on their own.
- **Encode per title, and per shot where possible,** optimising a perceptual metric such as VMAF.
- **Give every internal call a timeout** derived from measured latency.
- **Classify dependencies as essential or optional,** and give every optional one a fallback.
- **Isolate dependencies with bulkheads** and protect them with circuit breakers.
- **Budget retries** and use them only for idempotent operations.
- **Shed load by priority** at the edge, with playback first.
- **Run active-active across regions,** with replicated data and rehearsed evacuation.
- **Pre-scale before shifting traffic,** rather than waiting for autoscaling to react.
- **Assign last-write-wins timestamps on the server.**
- **Distribute read-mostly reference data in memory** to every service that needs it.
- **Inject failures in production continuously,** and alert on fallback rates.

## 107.16 Summary

Netflix's design is best understood through Section 107.1, where a streaming service failed three times in one evening. Its CDN caches were cold at the moment a finale was released, so four hundred edges stampeded an origin built for a fraction of the load. Its home page called fourteen services synchronously with no timeouts, so a slow recommendations service exhausted the page's threads and hid the play button from subscribers whose video would have played perfectly. And it ran in one cloud region, so when that region's load balancing degraded, the outage was total during the most-watched hour the company had ever had.

**The data plane answers the first failure by moving bytes before anyone asks for them.** A subscription catalogue is a few petabytes, curated, and predictable, which a user-generated catalogue is not. Netflix places its own appliances inside ISPs and at exchange points, forecasts what each location will watch, and fills the appliances during the ISP's quiet hours, so at release time nearly every request is a hit on a file that was placed the night before. Files are spread across a cluster by consistent hashing, with popular titles on more appliances, and the control plane steers each playback to a ranked list of nearby, healthy appliances that hold the right files, so the client can fail over by itself. Encoding is tuned per title and per shot against a perceptual quality metric, because a bit saved in encoding is saved on every stream for the life of the title.

**The control plane answers the second failure by expecting every dependency to fail.** Every call has a timeout set from measured latency, every optional dependency has a fallback (popular rows instead of personalised ones, default artwork instead of personalised art), dependencies are isolated with bulkheads so one cannot starve the others, and circuit breakers stop callers from waiting on something already failing. Retries are budgeted, and the edge sheds load by priority so starting playback always outranks background work. None of this is trusted until it has been broken deliberately, which is why Netflix pioneered chaos engineering in production.

**Active-active regions answer the third.** Every region serves live traffic and can serve any subscriber, data is replicated across regions with stores and write patterns that tolerate lag, such as last-write-wins bookmarks timestamped by the server, and losing a region becomes a rehearsed evacuation: pre-scale the survivors, shift traffic in steps, return gradually. Because video comes from the ISP rather than the region, playback already in progress barely notices. The common thread is spending in advance (encoding, filling, spare capacity, fallback content) so that the moment of demand, and the moment of failure, are cheap. The exception is live streaming, which cannot be filled in advance and therefore needs the different delivery design of Chapter 108.

## 107.17 Quick Revision Notes

- **Two planes:** control plane in the cloud (decisions), data plane in Open Connect (bytes). **The control plane never serves video.**
- **Curated catalogue = a few PB, predictable.** It can be pre-positioned; YouTube's cannot.
- **Open Connect:** appliances inside ISPs and at IXPs, **filled off-peak from a popularity forecast.** Warm at release time.
- **Placement by consistent hashing,** more copies for popular files.
- **Steering returns a RANKED list of signed URLs;** the client fails over without the control plane.
- **Per-title, then per-shot encoding,** optimised for **VMAF** (perceptual), not PSNR. H.264, HEVC, AV1. DRM per device.
- **Spend compute up front** because every title streams at scale (the opposite of YouTube).
- **Availability multiplies down synchronous chains:** 0.999^14 = ~98.6%.
- **Timeouts, fallbacks, bulkheads, circuit breakers** on every dependency. **Optional must stay optional.**
- **Retry budgets; priority load shedding** (playback first).
- **Active-active regions,** async replication (Cassandra, EVCache), **pre-scale then shift**, rehearsed with Chaos Kong.
- **Bookmarks: last-write-wins, SERVER timestamps.**
- **Catalogue as an in-memory dataset** in every service.
- **Chaos engineering:** a fallback that never ran is a hypothesis.
- **Live breaks pre-positioning** (Chapter 108).

## 107.18 Mini Quiz

1. Why can Netflix pre-position content when YouTube cannot?
2. A finale is released at 8 PM. What does Open Connect's state look like at 7:59 PM, and why?
3. Why does the playback service return a ranked list of URLs rather than one?
4. A home page has fourteen synchronous dependencies, each 99.9 percent available. What is its availability, and what changes it?
5. Why is per-title encoding worth far more compute per title for Netflix than for YouTube?
6. One of three regions fails. What must already be true for the evacuation to work?
7. Bookmarks are last-write-wins across regions. What can go wrong, and how do you prevent it?

**Answers**

1. Because the size and predictability of the two catalogues differ by orders of magnitude. Netflix's catalogue is curated, a few petabytes in total, released on a known calendar, and backed by years of viewing data per region, so the popular part of it fits on a rack of appliances and what each location will watch tomorrow can be forecast with useful accuracy. YouTube's catalogue grows by petabytes per day of user uploads whose popularity is unknown at upload time and can change within an hour, so the long tail can never be placed everywhere in advance and the head is only known after demand arrives. Pre-positioning needs both a catalogue small enough to copy and demand predictable enough to forecast, and only Netflix has both.

2. The episode has already been on the appliances for hours. Its release date was known weeks in advance, the forecast marked it as extremely popular in every region, and the fill planner scheduled it, with many copies per cluster, into the ISPs' off-peak fill windows, typically the previous night or earlier that day. At 7:59 PM every appliance cluster that will serve it holds it, steering knows which appliances those are, and the origin will see almost no requests for it at 8 PM. This is the inversion of Section 107.1, where the cache was filled by misses at the peak; here it is filled by a forecast before the peak.

3. Because it makes failover a client decision that needs no further help from the control plane. If the first appliance fails or slows mid-stream, the player simply fetches the next segment from the second URL, and then the third, which typically happens without a visible interruption. With a single URL, every appliance failure would require the client to call the playback service again, adding latency at the worst moment and creating a burst of control-plane traffic precisely when a cluster fails and many clients need new URLs at once. It also means sessions already playing keep working during a control-plane incident, because they hold everything they need.

4. If any single failure fails the page, availability is the product, 0.999 to the fourteenth power, about 98.6 percent, which is roughly ten hours of failure a month. What changes it is making most dependencies optional: with timeouts, circuit breakers, bulkheads, and fallbacks, a failure of recommendations, artwork, ratings, or continue watching degrades the page instead of failing it, so the page's availability depends only on its few essential dependencies, such as authentication and profile, plus the reliability of the fallbacks themselves. Removing a dependency from the synchronous essential chain, for instance by holding the catalogue in memory, takes it out of the product entirely.

5. Because the compute is paid once per title while the saving is paid out on every stream. Every Netflix title is expected to be streamed by large numbers of members, repeatedly, for years, so a ladder that saves twenty percent of the bits for the same perceived quality saves twenty percent of that title's bandwidth on every one of those streams, and also lets members on slow connections get higher resolution. Most YouTube uploads are watched a handful of times, so spending the same search effort on them would cost far more compute than the bandwidth it could ever save. YouTube therefore encodes cheaply first and upgrades only proven-popular videos, while Netflix can afford to optimise every title up front.

6. Four things. The surviving regions must already hold the evacuated users' data, which means continuous cross-region replication of everything the control plane needs, such as bookmarks, viewing history, and cache contents. They must have, or be able to obtain quickly, enough capacity to absorb a third more traffic each, which means either standing headroom or pre-scaling triggered before traffic shifts, because reactive autoscaling is too slow. The routing layer must be able to move users between regions in controlled steps. And the whole procedure must have been rehearsed at full scale, because an evacuation that has never been exercised will discover its gaps, such as a service deployed in only one region or a cache that is cold, during the real outage.

7. Last-write-wins resolves concurrent writes by timestamp, so a write carrying a later timestamp beats one carrying an earlier timestamp regardless of which actually happened later. If timestamps come from devices, a television whose clock is ten minutes fast can overwrite the position a phone saved afterwards, and the member resumes at the wrong place; a device whose clock is wrong by days can pin the bookmark indefinitely. Assigning the timestamp on the server, from synchronised server clocks, removes device clocks from the decision. The remaining cross-region lag is a few seconds, which only means a device occasionally resumes a few seconds early, an acceptable cost for avoiding cross-region coordination on hundreds of thousands of writes per second.

## 107.19 Hands-on Exercise

**Part 1: stampede a cold cache.** Put an nginx caching proxy in front of a MinIO origin holding a packaged HLS title. Have 2,000 simulated clients start playback in the same minute and measure origin requests and latency. Then pre-warm the cache from a "forecast" list and repeat.

**Part 2: build steering.** Implement Section 107.5.6's placement with a consistent hash ring of ten appliances, giving popular files more copies. Write a steering endpoint that returns a ranked, signed URL list. Kill an appliance and confirm only its files move and a player fails over to rank 2.

**Part 3: client failover.** Configure hls.js (or a small Java client) with a list of base URLs. Stop the first server mid-playback and measure the gap in segment delivery.

**Part 4: fail the home page, then save it.** Build a Spring Boot home page that calls five services synchronously. Add 9 seconds of latency to one and measure availability. Add Resilience4j timeouts, circuit breakers, thread-pool bulkheads, and fallbacks, and repeat.

**Part 5: retry storm.** Make a dependency fail half its calls and give callers three retries each. Measure the load it receives. Add a retry budget and compare.

**Part 6: per-title encoding.** Encode an animated clip and an action clip at several bitrates, compute VMAF for each with FFmpeg's `libvmaf`, and plot quality against bitrate. Choose a ladder per clip and compare it with a fixed ladder.

**Part 7: evacuate a region.** Run the same service in two Docker Compose "regions" with a replicated Cassandra cluster. Route users by a header, kill one region, and move its users. Measure errors with and without pre-scaling the survivor.

**Part 8: break last-write-wins.** Write bookmarks from two clients, one with its clock set ten minutes ahead, using client timestamps. Show the wrong resume position. Switch to server timestamps and repeat.

## 107.20 Further Reading

- Netflix Technology Blog, *Active-Active for Multi-Regional Resiliency* (2013), and the post on the Christmas Eve 2012 outage.
- Netflix Open Connect documentation and overview, and the Netflix Technology Blog posts on content distribution and popularity in Open Connect.
- Drew Gallatin's talks on serving Netflix video at 400 Gb/s from FreeBSD (EuroBSDCon 2021).
- Netflix Technology Blog, *Per-Title Encode Optimization* (2015), *Toward a Practical Perceptual Video Quality Metric* (VMAF, 2016), and the Dynamic Optimizer posts.
- Gomez-Uribe and Hunt, *The Netflix Recommender System: Algorithms, Business Value, and Innovation*, ACM Transactions on Management Information Systems, 2015.
- Netflix Technology Blog, *System Architectures for Personalization and Recommendation* (2013), for offline, nearline, and online computation; and *Artwork Personalization at Netflix* (2017).
- Netflix Technology Blog posts on Chaos Monkey, Chaos Kong, and the Chaos Automation Platform; Basiri et al., *Chaos Engineering*, IEEE Software, 2016.
- Netflix Technology Blog, *How Netflix Scales its API with GraphQL Federation* (2020), and the DGS framework documentation.
- The Resilience4j documentation, and the Hystrix repository's README on its maintenance status.
- The EVCache and Hollow open-source projects.
- Chapters in this book: Chapter 10 (availability arithmetic), Chapter 13 (fault tolerance and bulkheads), Chapter 26 (microservices), Chapter 32 (CDN), Chapter 45 and Chapter 46 (multi-leader and leaderless replication), Chapter 50 (consistent hashing), Chapter 60 (circuit breakers), Chapter 61 (retries), Chapter 62 (priority shedding), Chapter 63 (service discovery), Chapter 71 (GraphQL), Chapters 75 to 79 (estimation), Chapter 106 (YouTube, the user-generated contrast), and Chapter 108 (streaming delivery, adaptive bitrate, and live).

---

**Next chapter: Chapter 108, Video Streaming Infrastructure.** The delivery layer under Chapters 106 and 107: how adaptive bitrate players choose a rendition segment by segment, how HLS and DASH describe a stream, how CDNs and origin shields carry it, and why live streaming is a harder problem than video on demand.
