# Chapter 108: Video Streaming Infrastructure

## 108.1 Problem Statement

A streaming platform with four million subscribers carries its first live football final. Chapters 106 and 107 designed the product around it: the catalogue, the recommendations, the upload flow. This chapter is about the layer underneath, the one that turns a camera feed or a master file into pictures on a screen, and on the night of the final it fails in five separate ways.

**Peak concurrency reaches 1.8 million viewers, and the rebuffering ratio reaches 9 percent.** For every hour of football, the average viewer spends more than five minutes looking at a spinner.

**The media playlists are cached at the CDN for 60 seconds,** the CDN's default for responses without a `Cache-Control` header. Segments are 6 seconds long. A player refreshing its playlist sees a list that is up to ten segments out of date, finds nothing new to download, drains its buffer, and stalls.

**The encoder's keyframe interval is 5 seconds while segments are 6 seconds,** so most segments do not begin with a keyframe and the renditions are not aligned with each other. Every quality switch either glitches or forces the player to fetch a second segment to find a decodable frame, and the ABR logic switches often because the network is congested.

**Every new segment is requested by 1.8 million players within the same two seconds.** Each edge server that does not yet hold it forwards every concurrent miss to the origin rather than one. The origin, sized for 2,000 requests per second, receives about 40,000 requests for a single segment in two seconds, slows down, and the slowness spreads to every rendition.

**Glass-to-glass latency is 45 seconds.** Viewers learn about the winning goal from a push notification on their phone before they see it on the television.

And on the VOD side, the monthly CDN bill has a quieter problem: **every title is encoded with the same fixed ladder, topping out at 1080p at 5.8 Mbps,** so an animated series that looks identical at 2 Mbps is delivered at nearly three times the bandwidth it needs.

**Video delivery is not file download with a play button. It is a pipeline of encoding, packaging, caching, and client-side control loops, and each stage has a parameter that, set carelessly, breaks all the stages after it.**

## 108.2 Why This Problem Exists

**Video is the largest thing most systems ever serve.** An hour of 1080p video at 5 Mbps is about 2.25 GB, which is millions of times the size of a typical API response. Bandwidth, not compute, is the dominant cost and the dominant constraint, so every design decision is ultimately a decision about bytes on the wire.

**The network between the CDN and the viewer is not under your control,** and it changes from second to second. A phone moving between cells, a household where someone starts a download, a congested peering link at 9 p.m.: the player has to keep playing through all of them, which means it must adapt continuously.

**Devices disagree about almost everything.** Codecs, containers, DRM systems, maximum resolutions, and manifest formats differ between a five-year-old smart television, an iPhone, and a browser. A single encoded file serves none of them well.

**Live and on-demand look similar and are not.** VOD content exists in full before anyone watches it, so it can be encoded slowly and carefully and cached for months. Live content exists for a few seconds before everyone wants it at once, which turns every new segment into a synchronised flash crowd.

**And the failures are subtle.** A wrong keyframe interval or a missing cache header produces no error message. It produces a slightly higher rebuffering ratio, which shows up as users quietly giving up.

## 108.3 Real World Analogy

A national newspaper distributing a daily edition.

**The printing press is the encoder.** It turns the editors' copy into physical papers. It prints several editions: a broadsheet for home delivery, a compact for commuters, a large-print version. **Those are the renditions of the bitrate ladder,** the same content in different sizes for different readers.

**The papers are bundled in fixed-size bundles**, each bundle starting with a fresh page so a reader can start anywhere. **Those are segments,** and the rule that every bundle begins at a clean page boundary is the keyframe alignment rule. If the compact edition's bundles started mid-article, a reader switching from broadsheet to compact would land in the middle of a sentence.

**The regional depots are the CDN.** Nobody drives to the printing press; they buy from the newsagent, who stocks from the depot. Yesterday's paper never changes, so depots keep it as long as they like. **Today's index of what has been printed, though, changes every hour,** and a depot that keeps a week-old index tells readers that nothing new exists. That is Section 108.1's 60-second playlist cache.

**The reader is the ABR algorithm.** On a crowded train they take the compact; at home, the broadsheet. They choose based on how much room they have, and they choose again every few minutes.

**And a breaking-news special edition is live streaming.** Every newsagent in the country wants the same bundle at the same moment. If each newsagent phones the press separately, the press does nothing but answer phones. **The depot has to collect one copy and hand it to every newsagent who asked,** which is request collapsing.

## 108.4 Simple Explanation

**Video streaming splits a video into short segments, encodes each segment at several quality levels, and lets the player choose which quality to fetch for each segment based on the network it currently has.**

Four stages, each with one job:

```
ENCODE      master file or live feed -> several renditions
            (the "ladder": 240p at 0.3 Mbps ... 4K at 15 Mbps)
            every rendition has keyframes at the SAME timestamps

PACKAGE     cut each rendition into segments of 2 to 6 seconds,
            write manifests (HLS .m3u8, DASH .mpd) that list them,
            encrypt for DRM

DELIVER     segments are plain HTTP objects, served from a CDN.
            segments never change -> cache forever
            live manifests change every segment -> cache for ~1 s

PLAY        the player fetches the manifest, then segments one by one,
            measuring throughput and buffer level, and picks the
            rendition for each NEXT segment (adaptive bitrate, ABR)
```

**Why segments, not one long file?** Because a segment is the unit of adaptation, of caching, and of recovery. The player can switch quality at every segment boundary, the CDN can cache each segment as a small immutable object, and a failed request costs a few seconds of video rather than the whole stream.

**Why plain HTTP?** Because HTTP is what every CDN, every proxy, every firewall, and every device already handles. HLS and DASH won over the older stateful streaming protocols precisely because they turned video delivery into ordinary cacheable web traffic.

**VOD versus live, the core difference:**

| | VOD | Live |
|---|---|---|
| Encoding time | Hours available, slow high-quality encodes | Must keep up with real time |
| Manifest | Written once, immutable | Updated every segment |
| Cache behaviour | Long tail; most titles cold, a few very hot | Everyone wants the same newest segment at once |
| Latency | Irrelevant beyond startup time | The defining quality metric |
| Failure recovery | Re-encode later | Redundant pipelines running in parallel |

## 108.5 Technical Deep Dive

### 108.5.1 Requirements

Chapter 97's method: clarify first, so the estimates have something to estimate.

**Functional requirements**

- Ingest VOD master files (up to several hundred GB for a feature film mezzanine) and produce playable streams.
- Ingest live feeds (RTMP or SRT from a broadcast encoder) and make them playable within seconds.
- Play on browsers, iOS, Android, smart televisions, and set-top boxes, each with its own codec and DRM support.
- Adapt quality continuously to network conditions without user action.
- Seek anywhere in VOD; pause, rewind, and catch up in live (a DVR window).
- Protect premium content with DRM and short-lived signed URLs.
- Report playback quality per session, so the platform can see and steer around problems.

**Non-functional requirements** (Chapter 6), expressed as the quality of experience metrics the industry actually tracks:

| Metric | Target | Why it matters |
|---|---|---|
| **Video start time** (p90) | Under 2 seconds | Users abandon quickly when start is slow |
| **Rebuffering ratio** | Under 0.5 percent of watch time | The single strongest predictor of abandonment |
| **Exits before video start** | Under 1 percent | Failed or slow starts, measured directly |
| **Average delivered bitrate** | As high as the network allows | Picture quality |
| **Live glass-to-glass latency** | Under 10 s standard, under 5 s low-latency | Spoilers, betting, social viewing |
| **Availability of playback** | 99.99 percent | A failed start is a lost viewer |
| **Cost per GB delivered** | Minimised | Egress dominates the bill |

**Notice that "the video plays" is not on the list.** Every metric is about how well and how quickly it plays, because a stream that plays with stalls is, for the user, a stream that does not work.

### 108.5.2 Back of the envelope estimates

Using Chapters 75, 77, and 79. The platform has 4 million subscribers, 2.5 million daily viewers, and 90 minutes of average daily watch time per viewer.

**Concurrency and egress (Chapter 79):**

```
viewer-minutes per day   = 2.5 M x 90 min       = 225 M minutes
average concurrency      = 225 M / 1,440 min    = ~156,000 viewers
peak-to-average (evening)= ~3x                  = ~470,000 viewers
live event peak          = measured             = 1,800,000 viewers

average delivered bitrate  ~4 Mbps (mixed devices, adaptive)

evening peak egress   = 470,000 x 4 Mbps   = ~1.9 Tbps
live event egress     = 1.8 M  x 4 Mbps    = ~7.2 Tbps

daily egress          = 225 M min x 60 s x 4 Mbps / 8
                      = 225 M x 30 MB      = ~6.75 PB per day
```

**Egress is the number that decides the architecture.** At 7.2 Tbps, no origin, no single data centre, and no single CDN contract is the answer on its own. If a modern edge server delivers 40 Gbps comfortably, the live event needs about 180 edge servers at full saturation and roughly twice that with headroom, spread across the regions where the viewers are.

**Request rate (Chapter 76):**

```
standard HLS, 4-second segments:
  segment requests  = 1.8 M / 4 s           = 450,000 per second
  playlist requests = 1.8 M / 4 s           = 450,000 per second

low-latency HLS, 1-second parts:
  part requests     = 1.8 M / 1 s           = 1,800,000 per second
  playlist requests ~ the same again (blocking reloads)
```

**Lowering latency multiplies the request rate.** Section 108.5.10 returns to this; it is the price of low latency.

**Storage for VOD (Chapter 77):**

```
new content per day          = 300 hours
ladder per codec             = 8 renditions, summing to ~14 Mbps
codecs                       = H.264 (everything) + AV1 (modern devices)
                               AV1 ladder ~ 60% of H.264 bitrate -> ~8.5 Mbps
total encoded bitrate        = ~22.5 Mbps per hour of content
encoded bytes per hour       = 22.5 Mbps x 3,600 s / 8 = ~10 GB
mezzanine (source) per hour  = ~50 Mbps -> ~22.5 GB

per day  = 300 x (10 + 22.5) GB    = ~9.75 TB
per year = ~3.6 PB, before replication
```

**Storage is cheap relative to egress.** Storing ten more renditions per title costs far less than delivering one rendition 10 percent less efficiently, which is why the industry spends so much compute on encoding: compute is paid once per title, egress is paid per view.

**Transcoding compute:**

```
300 hours/day x 16 renditions = 4,800 rendition-hours per day
a slow high-quality encode at ~0.5x real time per worker slot:
  4,800 h / 0.5 = 9,600 worker-hours per day
  / 24 h        = ~400 worker slots running continuously

AV1 is several times slower than H.264 at comparable settings,
so in practice the AV1 rungs dominate the compute budget.
```

### 108.5.3 APIs

The playback path has one API that matters, called once per session. Everything after it is plain HTTP GETs for manifests and segments, served by the CDN.

```http
POST /v1/playback/sessions
Authorization: Bearer eyJ...
Content-Type: application/json

{
  "contentId": "match-2026-final",
  "device": {
    "model": "tv-model-x",
    "codecs": ["avc1", "hvc1", "av01"],
    "drm": ["widevine"],
    "maxHeight": 2160,
    "hdr": true
  }
}
```

```json
{
  "sessionId": "ps_7f3a9c",
  "manifests": [
    { "cdn": "cdn-a", "url": "https://a.cdn.example.com/live/final/master.m3u8?tok=..." },
    { "cdn": "cdn-b", "url": "https://b.cdn.example.com/live/final/master.m3u8?tok=..." }
  ],
  "drm": { "system": "widevine", "licenseUrl": "https://license.example.com/wv" },
  "telemetryUrl": "https://qoe.example.com/v1/beacons",
  "tokenExpiresAt": "2026-12-03T23:30:00Z"
}
```

**The response is a ranked list of CDNs, not one URL.** The player tries them in order and falls back on failure, which is Section 108.5.11's multi-CDN failover implemented on the client, where it reacts in seconds rather than at DNS TTL speed (Chapter 31).

Supporting APIs, internal to the platform:

```
POST /v1/assets                     register a VOD master, returns upload URL
POST /v1/assets/{id}/transcode      start the encoding workflow
GET  /v1/assets/{id}                status: ingested, encoding, packaged, live
POST /v1/live/channels              provision ingest endpoints (primary, backup)
POST /v1/beacons                    QoE telemetry from players (batched)
POST /wv | /fps | /pr               DRM license servers
```

### 108.5.4 Data model

The metadata is small and relational, and PostgreSQL (Chapter 37) handles it comfortably. **The bytes live in object storage (Chapter 110) and the CDN; the database stores only what describes them.**

```sql
CREATE TABLE asset (
    asset_id       UUID PRIMARY KEY,
    content_id     TEXT NOT NULL,              -- the catalogue item (Ch 106, 107)
    kind           TEXT NOT NULL CHECK (kind IN ('VOD', 'LIVE')),
    status         TEXT NOT NULL,              -- INGESTED, ENCODING, PACKAGED, FAILED
    duration_ms    BIGINT,
    mezzanine_uri  TEXT,                       -- s3://masters/...
    created_at     TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE rendition (
    rendition_id   UUID PRIMARY KEY,
    asset_id       UUID NOT NULL REFERENCES asset,
    codec          TEXT NOT NULL,              -- avc1.640028, av01.0.08M.08
    width          INT  NOT NULL,
    height         INT  NOT NULL,
    bitrate_bps    INT  NOT NULL,              -- peak, as signalled in the manifest
    avg_bitrate_bps INT NOT NULL,
    vmaf_mean      NUMERIC(5,2),               -- measured quality, Section 108.5.6
    segment_prefix TEXT NOT NULL               -- s3://packaged/{asset}/{rendition}/
);

CREATE TABLE playback_session (
    session_id     TEXT PRIMARY KEY,
    user_id        BIGINT NOT NULL,
    asset_id       UUID NOT NULL,
    cdn_ranked     TEXT[] NOT NULL,
    started_at     TIMESTAMPTZ NOT NULL
);
```

**Segment-level data is never in the database.** A two-hour film at 4-second segments, 16 renditions, is 28,800 segments; across a catalogue that is billions of rows that nothing ever needs to query. Segment URLs are derived from a template (`{prefix}/seg_{number}.m4s`), which is exactly what DASH's `SegmentTemplate` expresses.

QoE beacons go to Kafka (Chapter 53) and a time-series or analytical store, not to PostgreSQL: at 1.8 million sessions each beaconing every 30 seconds, that is 60,000 events per second during the event.

### 108.5.5 High level design

Two pipelines share a delivery layer.

```
VOD:   upload -> object store -> split into chunks -> parallel encode
       -> quality check -> package (HLS + DASH from CMAF) -> encrypt
       -> object store (origin) -> CDN -> player

LIVE:  venue encoder -> ingest (RTMP/SRT) -> live transcoder (real time)
       -> packager (writes segments + rolling manifest every segment)
       -> origin -> shield -> CDN edges -> player
```

**The two pipelines differ in where the time pressure is.** VOD trades time for quality and efficiency: an encode can take hours if it saves 20 percent of the bitrate for the next five years of views. Live trades quality for time: the encoder uses faster presets and the packager must emit each segment the moment it is complete.

**They converge at the origin,** and from there the delivery path is identical: the CDN sees HTTP GETs for manifests and segments and does not know or care which pipeline produced them.

### 108.5.6 Deep dive 1: the encoding ladder

**A ladder is the set of renditions a title is encoded into.** A classic fixed ladder:

| Rung | Resolution | H.264 bitrate | Typical client |
|---|---|---|---|
| 1 | 416 x 234 | 0.3 Mbps | Phone on a weak cellular link |
| 2 | 640 x 360 | 0.75 Mbps | Phone, congested Wi-Fi |
| 3 | 768 x 432 | 1.1 Mbps | |
| 4 | 960 x 540 | 1.75 Mbps | Tablet |
| 5 | 1280 x 720 | 2.5 Mbps | Laptop |
| 6 | 1280 x 720 | 3.5 Mbps | |
| 7 | 1920 x 1080 | 5.0 Mbps | Television |
| 8 | 1920 x 1080 | 6.5 Mbps | Television, good connection |

**Three rules make a ladder work.**

**Rule 1: keyframes at identical timestamps in every rendition.** A player switches renditions at segment boundaries, and it can only start decoding a segment if it begins with an independently decodable frame (an IDR frame in H.264). So the keyframe interval must divide the segment duration exactly, and every rendition must place keyframes at the same moments. That is Section 108.1's third failure: a 5-second keyframe interval with 6-second segments.

```bash
# 24 fps source, 4-second segments -> a keyframe every 96 frames, fixed.
# -sc_threshold 0 stops the encoder inserting extra keyframes on scene
# cuts, which would make GOP boundaries differ between renditions.
ffmpeg -i chunk_017.mov \
  -c:v libx264 -preset slow -profile:v high \
  -b:v 2500k -maxrate 2750k -bufsize 5000k \
  -vf "scale=-2:720" \
  -g 96 -keyint_min 96 -sc_threshold 0 \
  -an chunk_017_720p.mp4
```

**Rule 2: constrain peak bitrate, not only average.** `-maxrate` and `-bufsize` cap how far the encoder may exceed the target in complex scenes. A rendition advertised at 2.5 Mbps that spikes to 8 Mbps in an action sequence will stall a player that chose it based on 3 Mbps of measured throughput. **The manifest's `BANDWIDTH` attribute must be the real peak**, because that is the number the player plans with.

**Rule 3: rungs should be spaced so each step is a visible quality difference.** Two rungs that look identical waste storage and cause pointless switching; a gap that is too large means a small throughput drop causes a jarring quality drop.

**Per-title encoding.** A fixed ladder assumes every title has the same complexity, and they do not. A dialogue scene in a static room compresses far better than a football match with crowd shots and fast camera pans. **Netflix's per-title encoding** (published in 2015) encodes each title at many resolution and bitrate points, measures quality, and builds the ladder from the points on the convex hull, the encodes that give the best quality for each bitrate. For a simple animated title the ladder tops out at a much lower bitrate; for a grainy action film it goes higher. **That is the fix for Section 108.1's VOD bill.** Netflix later extended the idea to individual shots within a title (the Dynamic Optimizer), choosing encoding parameters per shot.

**Quality has to be measured, not assumed.** PSNR correlates poorly with what people see. **VMAF**, which Netflix open-sourced in 2016, combines several perceptual features with a model trained on human ratings, and it is now a common industry metric for building ladders and for catching encoding regressions.

**Chunked parallel encoding.** A two-hour film encoded serially at a slow preset takes many hours per rendition. Instead:

```
1. Split the mezzanine at keyframe-safe points into chunks
   (for example 1 to 3 minutes, or at shot boundaries).
2. Encode every chunk x rendition pair as an independent task,
   in parallel across hundreds of workers.
3. Stitch the encoded chunks per rendition.
4. Validate: duration, keyframe positions, bitrate peaks, VMAF.
```

**A two-hour title becomes thousands of independent tasks,** so wall-clock time is bounded by the slowest chunk, not the total. Failure handling is per task: a worker dying re-runs one chunk, not the film. This is a workflow problem (Chapter 59's sagas are related; in practice a workflow engine orchestrates the DAG), and the tasks are idempotent because each writes a deterministic output path.

```java
// Orchestrating the chunk x rendition fan-out. Each task is idempotent:
// its output key is derived from its inputs, so a retried task overwrites
// the same object, and a completed one can be skipped.
@Service
public class TranscodeWorkflow {

    private final ChunkPlanner planner;
    private final TaskQueue queue;            // Kafka or SQS, at-least-once
    private final LadderSelector ladders;

    public void start(Asset asset) {
        List<Chunk> chunks = planner.splitAtKeyframes(asset.mezzanineUri(), Duration.ofMinutes(2));
        Ladder ladder = ladders.forTitle(asset);        // per-title, Section 108.5.6

        for (Rendition r : ladder.renditions()) {
            for (Chunk c : chunks) {
                String outKey = "encoded/%s/%s/chunk_%05d.mp4"
                        .formatted(asset.id(), r.id(), c.index());
                queue.publish(new EncodeTask(asset.id(), c, r, outKey));
            }
        }
        // A completion tracker counts finished tasks per rendition and
        // triggers stitch + validation when a rendition's chunks are all done.
    }
}
```

**Codecs.** H.264 plays everywhere and is the baseline. HEVC is required for HDR on many Apple and television devices. VP9 and AV1 deliver substantially better compression and are royalty-free, and AV1 costs much more to encode. **The standard strategy is H.264 for universal reach plus a modern codec for the devices that support it,** because the modern codec's bitrate savings are paid back on every view of popular titles.

### 108.5.7 Deep dive 2: packaging, manifests, and protection

**HLS** (Apple) and **DASH** (MPEG standard) do the same thing: a manifest lists renditions and, for each, the segments in order. A player that understands the manifest needs nothing else from the server.

**HLS master playlist,** listing renditions:

```
#EXTM3U
#EXT-X-VERSION:7
#EXT-X-INDEPENDENT-SEGMENTS
#EXT-X-STREAM-INF:BANDWIDTH=400000,AVERAGE-BANDWIDTH=330000,RESOLUTION=416x234,CODECS="avc1.42e00c,mp4a.40.2",FRAME-RATE=25.000
v234/index.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=2750000,AVERAGE-BANDWIDTH=2500000,RESOLUTION=1280x720,CODECS="avc1.64001f,mp4a.40.2",FRAME-RATE=25.000
v720/index.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=7000000,AVERAGE-BANDWIDTH=6200000,RESOLUTION=1920x1080,CODECS="avc1.640028,mp4a.40.2",FRAME-RATE=25.000
v1080/index.m3u8
```

**HLS media playlist for VOD,** immutable once written:

```
#EXTM3U
#EXT-X-VERSION:7
#EXT-X-TARGETDURATION:4
#EXT-X-PLAYLIST-TYPE:VOD
#EXT-X-MEDIA-SEQUENCE:0
#EXT-X-MAP:URI="init.mp4"
#EXTINF:4.000,
seg_00000.m4s
#EXTINF:4.000,
seg_00001.m4s
#EXTINF:4.000,
seg_00002.m4s
#EXT-X-ENDLIST
```

**The same content in DASH,** using a template so the manifest does not list every segment:

```xml
<MPD xmlns="urn:mpeg:dash:schema:mpd:2011" type="static"
     mediaPresentationDuration="PT1H42M10S" minBufferTime="PT2S"
     profiles="urn:mpeg:dash:profile:isoff-live:2011">
  <Period>
    <AdaptationSet mimeType="video/mp4" segmentAlignment="true" startWithSAP="1">
      <SegmentTemplate timescale="1000" duration="4000" startNumber="0"
                       initialization="$RepresentationID$/init.mp4"
                       media="$RepresentationID$/seg_$Number%05d$.m4s"/>
      <Representation id="v234"  bandwidth="400000"  width="416"  height="234"  codecs="avc1.42e00c"/>
      <Representation id="v720"  bandwidth="2750000" width="1280" height="720"  codecs="avc1.64001f"/>
      <Representation id="v1080" bandwidth="7000000" width="1920" height="1080" codecs="avc1.640028"/>
    </AdaptationSet>
  </Period>
</MPD>
```

**`segmentAlignment="true"` and `startWithSAP="1"` are the manifest saying Rule 1 is true.** The player trusts them; if the encoder lied, switching breaks.

**CMAF removes the duplication.** Historically HLS used MPEG-TS segments and DASH used fragmented MP4, so a platform stored and cached every segment twice. **CMAF** (Common Media Application Format) standardises fragmented MP4 segments that both HLS and DASH can reference, so one set of segment files serves both manifest formats. Half the storage, and more importantly, **twice the CDN cache efficiency,** because an HLS viewer and a DASH viewer now request the same object.

**Segment duration is a three-way trade:**

| Shorter segments (2 s) | Longer segments (6 to 10 s) |
|---|---|
| Faster adaptation to network changes | Slower reaction to throughput drops |
| Lower live latency | Higher live latency |
| More requests, more manifest churn | Fewer requests, better CDN efficiency |
| Slightly worse compression (more keyframes) | Slightly better compression |

**Four seconds is a common compromise for VOD; live often uses 2 to 6 seconds, or low-latency parts (Section 108.5.10).**

**Just-in-time packaging** is an alternative to writing manifests and segments for every format ahead of time: store one mezzanine-like set of encoded renditions and let a packager at the origin produce HLS or DASH on request. It saves storage when many formats and DRM schemes are needed; it costs origin CPU on every cache miss. Large VOD services commonly pre-package for the hot path and use just-in-time packaging for the long tail or for new formats.

**DRM.** Premium content is encrypted per segment, and the decryption key is delivered by a license server only to an authorised, trusted player. Three DRM systems cover the market: Widevine (Android, Chrome, many televisions), FairPlay (Apple), and PlayReady (Windows, many televisions). **Common Encryption (CENC)** lets one encrypted file carry the signalling for all three. The catch is the encryption mode: FairPlay requires `cbcs`, and older Widevine and PlayReady devices only support `cenc`, so a platform serving legacy devices may need two encrypted copies. Newer devices support `cbcs` across all three, which is why the industry is converging on it.

**Signed URLs** protect the manifests and segments from casual hotlinking. They do not replace DRM, because a signed URL is just a password in a query string that anyone holding it can share until it expires.

```java
// A CDN token: HMAC over a path prefix and an expiry. The edge validates
// it without calling the origin, so rejection is cheap (Chapter 62's
// principle). Scoping to a prefix lets one token cover every segment
// of the asset rather than signing each of 28,800 URLs.
@Component
public class CdnTokenSigner {

    private final byte[] secret;

    public CdnTokenSigner(@Value("${cdn.token-secret}") String secret) {
        this.secret = Base64.getDecoder().decode(secret);
    }

    public String sign(String pathPrefix, Instant expiresAt) {
        long exp = expiresAt.getEpochSecond();
        String payload = "exp=" + exp + "~acl=" + pathPrefix + "*";
        try {
            Mac mac = Mac.getInstance("HmacSHA256");
            mac.init(new SecretKeySpec(secret, "HmacSHA256"));
            String sig = HexFormat.of().formatHex(
                    mac.doFinal(payload.getBytes(StandardCharsets.UTF_8)));
            return payload + "~hmac=" + sig;
        } catch (GeneralSecurityException e) {
            throw new IllegalStateException("HMAC unavailable", e);
        }
    }
}
```

### 108.5.8 Deep dive 3: adaptive bitrate in the player

**The player is a control loop.** For each next segment it decides which rendition to fetch, with two inputs: how fast recent downloads were, and how many seconds of video are already buffered.

**Throughput-based ABR** picks the highest rendition whose bitrate is below the estimated throughput times a safety factor. It reacts quickly, and it is fooled by noisy estimates: one fast download makes it switch up, the next slow one switches it down, and the picture oscillates.

**Buffer-based ABR** ignores throughput once playing and maps buffer level directly to rendition: a nearly empty buffer means the lowest rung, a full buffer means the highest. **The insight, from the BBA work by Huang and colleagues at Stanford with Netflix (SIGCOMM 2014), is that the buffer already integrates everything about the network:** if it is growing, the current rendition is sustainable; if it is shrinking, it is not. Buffer-based selection produces fewer rebuffers and fewer pointless switches, but at startup the buffer is empty and carries no information.

**Hybrid ABR** combines them: throughput during startup and when the buffer is low, buffer level once there is a cushion. **BOLA** (used in the dash.js reference player) frames the choice as utility maximisation over buffer level; **MPC** (Yin and colleagues, SIGCOMM 2015) plans several segments ahead using a throughput prediction; **Pensieve** (Mao and colleagues, SIGCOMM 2017) learns a policy with reinforcement learning.

A practical hybrid, as it might look in an Android player (ExoPlayer and its successor Media3 are written in Java):

```java
public final class HybridAbrSelector {

    private static final double SAFETY_FACTOR  = 0.8;   // never plan on 100% of the estimate
    private static final double RESERVOIR_S    = 8.0;   // below this, protect against stalls
    private static final double CUSHION_S      = 24.0;  // reservoir -> reservoir+cushion maps to the ladder

    private final List<Rendition> ladder;               // ascending by peak bitrate
    private final BandwidthEstimator estimator;

    public HybridAbrSelector(List<Rendition> ladder, BandwidthEstimator estimator) {
        this.ladder = List.copyOf(ladder);
        this.estimator = estimator;
    }

    public Rendition select(double bufferSeconds, Rendition current) {
        Rendition byThroughput = highestAtOrBelow(estimator.estimateBps() * SAFETY_FACTOR);

        // Startup or danger: the buffer carries no information, or too little
        // to absorb a slow download. Trust throughput, and never go UP here.
        if (bufferSeconds < RESERVOIR_S) {
            return min(byThroughput, current == null ? byThroughput : current);
        }

        // Steady state: the buffer level chooses the rung.
        double fraction = Math.min(1.0, (bufferSeconds - RESERVOIR_S) / CUSHION_S);
        Rendition byBuffer = ladder.get((int) Math.floor(fraction * (ladder.size() - 1)));

        // Switch up at most one rung per decision, and only if throughput
        // agrees the rung is sustainable. Switching down is immediate.
        if (current != null && byBuffer.bitrateBps() > current.bitrateBps()) {
            Rendition oneUp = ladder.get(Math.min(ladder.indexOf(current) + 1, ladder.size() - 1));
            return min(oneUp, byThroughput.bitrateBps() >= oneUp.bitrateBps() ? oneUp : current);
        }
        return byBuffer;
    }

    private Rendition highestAtOrBelow(double bps) {
        Rendition best = ladder.get(0);                 // the lowest rung is always allowed
        for (Rendition r : ladder) {
            if (r.bitrateBps() <= bps) best = r;
        }
        return best;
    }

    private static Rendition min(Rendition a, Rendition b) {
        return a.bitrateBps() <= b.bitrateBps() ? a : b;
    }
}
```

**The bandwidth estimator matters as much as the selector.** A single sample is noisy; a long average reacts too slowly when the network drops. A common answer, used by Google's Shaka Player, is two exponentially weighted moving averages with different half-lives, taking the lower of the two: **fast to notice a drop, slow to believe a rise.**

```java
public final class DualEwmaEstimator implements BandwidthEstimator {

    private final Ewma fast = new Ewma(2.0);    // half-life in seconds of downloaded media
    private final Ewma slow = new Ewma(5.0);
    private static final long MIN_BYTES = 16_000; // ignore tiny downloads: latency, not bandwidth

    @Override
    public synchronized void sample(long bytes, double seconds) {
        if (bytes < MIN_BYTES || seconds <= 0) return;
        double bps = bytes * 8 / seconds;
        fast.add(seconds, bps);
        slow.add(seconds, bps);
    }

    @Override
    public synchronized double estimateBps() {
        return Math.min(fast.value(), slow.value());
    }

    private static final class Ewma {
        private final double alpha;             // per second of weight
        private double estimate = 0, totalWeight = 0;

        Ewma(double halfLifeSeconds) { this.alpha = Math.exp(Math.log(0.5) / halfLifeSeconds); }

        void add(double weight, double value) {
            double adj = Math.pow(alpha, weight);
            estimate = value * (1 - adj) + adj * estimate;
            totalWeight += weight;
        }

        // Correct the zero-initialisation bias early in the session.
        double value() {
            double zeroFactor = 1 - Math.pow(alpha, totalWeight);
            return zeroFactor == 0 ? 0 : estimate / zeroFactor;
        }
    }
}
```

**Startup is its own problem.** The player has no throughput history. Options, all used in production: start at a conservative middle rung; seed the estimate from the last session on this device; let the playback API (Section 108.5.3) suggest a starting rung from what similar sessions on the same network saw. **A small first segment at a low rung gets pixels on the screen fast, then the ABR climbs**, which trades a few seconds of lower quality for a faster start, almost always the right trade since start time drives abandonment.

### 108.5.9 Deep dive 4: CDN delivery

Chapter 32 covered CDNs in general. Video has four properties that change the configuration.

**Property 1: segments are immutable.** A segment, once written, never changes. Its URL can therefore be cached for as long as the CDN is willing:

```
segments and init files:  Cache-Control: public, max-age=31536000, immutable
VOD manifests:            Cache-Control: public, max-age=86400
live media playlists:     Cache-Control: public, max-age=1     (or half a segment)
live master playlist:     Cache-Control: public, max-age=60    (rarely changes)
```

**Section 108.1's live failure was a single missing header.** A live media playlist cached for 60 seconds with 6-second segments is ten segments stale. **The playlist TTL must be shorter than the segment duration,** typically half of it or less.

```java
// Setting the headers at the origin, by object type. The CDN honours them,
// so this one method decides the cache behaviour of the whole platform.
@Component
public class MediaCacheHeaders {

    public CacheControl forPath(String path, boolean live, Duration segmentDuration) {
        if (path.endsWith(".m4s") || path.endsWith("init.mp4")) {
            return CacheControl.maxAge(Duration.ofDays(365)).cachePublic().immutable();
        }
        if (path.endsWith(".m3u8") || path.endsWith(".mpd")) {
            if (!live) return CacheControl.maxAge(Duration.ofDays(1)).cachePublic();
            if (path.endsWith("master.m3u8")) return CacheControl.maxAge(Duration.ofMinutes(1)).cachePublic();
            // Live media playlist: at most half a segment, never more.
            long seconds = Math.max(1, segmentDuration.toSeconds() / 2);
            return CacheControl.maxAge(Duration.ofSeconds(seconds)).cachePublic();
        }
        return CacheControl.noStore();
    }
}
```

**Property 2: live creates synchronised flash crowds.** Every player is near the live edge, so every player requests segment N+1 within about a second of it appearing. **Request collapsing** (also called request coalescing) at the edge means that when 5,000 requests for the same uncached object arrive at one edge, it sends one request upstream and serves all 5,000 from the single response. **An origin shield** (Section 32.5.5) adds a second collapsing tier, so the origin sees one request per shield location per segment per rendition:

```
without collapsing:  1.8 M players -> every concurrent edge miss reaches origin
                     -> ~40,000 origin requests per segment (Section 108.1)

with edge collapsing + shield:
  origin requests per segment = shields x renditions
                              = 6 shields x 8 renditions = 48 per 4 seconds
```

**That is three orders of magnitude, from configuration alone.**

**Property 3: VOD has a long tail.** A small number of titles account for most viewing, and the rest are watched rarely. Hot titles are cached at every edge; the tail lives in the shield or origin. **For a predictable catalogue, the cache can be filled before demand arrives.** Netflix's Open Connect does exactly this: Netflix places its own caching appliances inside ISP networks and at internet exchanges, and fills them during off-peak hours with the content predicted to be popular in that region the next day. Viewing traffic then mostly stays inside the ISP, and the fill traffic moves when links are quiet.

**Property 4: the bottleneck is often the last network, not the CDN.** Multi-CDN strategies exist because no single CDN performs best on every ISP in every region at every hour. **CDN steering** uses real QoE data: the playback service (Section 108.5.3) ranks CDNs per session by recent measured throughput and error rates for the viewer's network (ASN) and region, and the player fails over mid-session when a CDN degrades.

```java
@Service
public class CdnSteering {

    private final QoeStatsRepository stats;   // rolling 5-minute aggregates per (cdn, asn, region)
    private final List<String> contracted;    // cdn-a, cdn-b, cdn-c

    public List<String> rank(int asn, String region) {
        return contracted.stream()
                .sorted(Comparator.comparingDouble((String cdn) -> score(cdn, asn, region)).reversed())
                .toList();
    }

    private double score(String cdn, int asn, String region) {
        QoeStats s = stats.get(cdn, asn, region);
        if (s == null || s.sessions() < 50) return 0.5;          // little data: neutral
        // Rebuffering dominates; throughput breaks ties; errors are disqualifying.
        if (s.errorRate() > 0.02) return 0.0;
        return 0.7 * (1 - Math.min(1, s.rebufferRatio() * 50))
             + 0.3 * Math.min(1, s.p50ThroughputBps() / 20_000_000.0);
    }
}
```

**Commercial constraints matter too.** CDN contracts often have committed volumes, so steering is a blend of quality and cost, and it should be explicit in the scoring rather than hidden in configuration.

### 108.5.10 Live versus VOD, and the latency budget

**Where live latency comes from:**

```
capture and contribution encode (venue)       ~1 s
contribution network to ingest                ~0.5 s
live transcode (one GOP must be buffered)     ~1 to 2 s
packaging: a segment exists only when COMPLETE   = segment duration
CDN propagation                               ~0.2 s
player hold-back from the live edge           = 3 x segment duration (HLS default)
player buffer and decode                      ~0.5 s

with 6-second segments:  1 + 0.5 + 2 + 6 + 0.2 + 18 + 0.5  = ~28 s
```

**The two terms that dominate are both multiples of segment duration.** Section 108.1's 45 seconds came from 10-second segments in a previous configuration and a default hold-back; shrinking segments is the first lever.

**Shorter segments alone hit a wall.** 1-second segments mean 1-second GOPs (worse compression), a manifest update every second, and a request rate four to six times higher. **Low-latency protocols decouple the unit of delivery from the unit of encoding:**

- **LL-HLS** publishes **partial segments** (parts) of 200 milliseconds to 1 second as they are produced, and lets a player issue a **blocking playlist reload**: it asks for the playlist "as soon as part X of segment N exists", and the server holds the request until it does. The player learns about new media immediately rather than by polling.
- **LL-DASH** uses CMAF chunks delivered with HTTP chunked transfer encoding: the segment request starts before the segment is complete, and bytes flow as each chunk is encoded.

```
#EXTM3U
#EXT-X-VERSION:9
#EXT-X-TARGETDURATION:4
#EXT-X-PART-INF:PART-TARGET=1.0
#EXT-X-SERVER-CONTROL:CAN-BLOCK-RELOAD=YES,PART-HOLD-BACK=3.0
#EXT-X-MEDIA-SEQUENCE:1520
#EXT-X-MAP:URI="init.mp4"
#EXTINF:4.000,
seg_1520.m4s
#EXT-X-PART:DURATION=1.0,URI="seg_1521.part0.m4s",INDEPENDENT=YES
#EXT-X-PART:DURATION=1.0,URI="seg_1521.part1.m4s"
#EXT-X-PRELOAD-HINT:TYPE=PART,URI="seg_1521.part2.m4s"
```

**A player asks for `index.m3u8?_HLS_msn=1521&_HLS_part=2`** and the origin responds only once part 2 exists. With 1-second parts and a 3-second part hold-back, end-to-end latency of a few seconds is achievable over ordinary CDNs.

**The costs are real.** The request rate rises with the part rate (Section 108.5.2: 1.8 million requests per second for parts alone). The CDN must support holding blocking requests and must include the `_HLS_msn` and `_HLS_part` parameters in the cache key. And a smaller buffer means less protection against network jitter, so **low latency and low rebuffering pull in opposite directions,** and the player's ABR must be more conservative.

**For sub-second latency** (auctions, interactive streams, video calls, Chapter 127), HTTP segment delivery is the wrong tool. **WebRTC** delivers media over UDP with per-packet adaptation, and it scales through SFU fan-out trees rather than through CDN caching, at a far higher cost per viewer.

**Choosing the latency target:**

| Target | Technique | Cost per viewer | Good for |
|---|---|---|---|
| 20 to 30 s | Standard HLS/DASH, 6 s segments | Lowest | Most live TV, where nobody compares |
| 5 to 10 s | Standard HLS/DASH, 2 s segments, tuned hold-back | Low | Sports where spoilers matter somewhat |
| 2 to 5 s | LL-HLS, LL-DASH | Moderate | Sports, betting, live commerce |
| Under 1 s | WebRTC | High | Interaction, auctions, calls |

### 108.5.11 Scaling and failure handling

**Live redundancy is parallel, not standby.** A live event cannot be re-encoded later, so two complete pipelines run at once: two contribution feeds, two ingest points in different regions, two transcoders, two packagers, two origins. **The trick that makes failover seamless is deterministic segmentation:** both packagers number segments from the source timecode, for example `segment = floor((utc_ms - epoch_ms) / segment_ms)`, so segment 1521 from pipeline A and segment 1521 from pipeline B cover exactly the same media. The CDN (or the player) can fetch any segment from either origin, and a pipeline failure loses nothing.

```
     venue
    /     \
  feed A   feed B          (separate network paths)
    |       |
 ingest A  ingest B        (different regions)
    |       |
 encode A  encode B        (timecode-locked)
    |       |
 package A package B       (segment N is identical in meaning)
    \       /
   origin group             (CDN fails over A -> B per request)
        |
     shields -> edges -> players
```

**Failure modes and their handling:**

| Failure | Detection | Handling |
|---|---|---|
| One edge server | Health checks | CDN routes around it; player retries the segment |
| A whole CDN degrades in a region | Player errors, QoE beacons | Player fails over to the next CDN in its list mid-session; steering demotes it for new sessions |
| Origin overloaded by live misses | Origin latency, shield miss rate | Collapsing at edge and shield; pre-warm shields by pushing new segments |
| Live encoder or packager dies | Missing segments, stale playlist | Origin group fails over to pipeline B; deterministic numbering keeps the timeline continuous |
| Contribution feed drops | Ingest input loss | Switch to backup feed; insert slate rather than stopping the timeline |
| Stale live playlist | Playlist age metric at edges | Short TTLs; alert on playlist age above one segment |
| A VOD encode is corrupt | Validation step (duration, keyframes, VMAF) | Never published; retry the failing chunks |
| DRM license server down | License error rate | Multi-region license service; cache licenses with sensible durations so active sessions continue |
| Network throughput collapses | Player throughput and buffer | ABR drops rungs; the lowest rung exists for exactly this case |

**Scaling the VOD side is mostly about caches.** Origins are object storage behind a shield. Edge capacity scales with the CDN contracts or embedded appliances. **The scarce resource is egress capacity close to viewers at peak hour,** and every percent of bitrate saved by better encoding is a percent of that capacity freed.

**Scaling the transcoding side is a queue and a fleet.** The fan-out in Section 108.5.6 turns encoding into many small independent tasks, so it scales horizontally (Chapter 21) on interruptible compute, because a lost task costs one chunk. Priorities keep new releases ahead of back-catalogue re-encodes.

**Observability is the QoE pipeline.** Server metrics cannot see a stall; only the player can. Every player beacons start time, rebuffer events, bitrate switches, errors, and CDN used. Aggregated by CDN, ASN, region, device, and title, those beacons are how Section 108.1's failures would have been visible in the first minute rather than in the next morning's complaints (Chapter 64).

## 108.6 Architecture Diagram

```mermaid
graph TB
    subgraph VOD pipeline
        UP[Master upload] --> OS1[(Object store:<br/>mezzanine)]
        OS1 --> SPLIT[Chunk planner<br/>split at keyframes]
        SPLIT --> Q[Task queue]
        Q --> ENC[Encoder fleet<br/>chunk x rendition tasks<br/>per-title ladder]
        ENC --> VAL[Validate:<br/>keyframes, peaks, VMAF]
        VAL --> PKG[Packager: CMAF<br/>HLS + DASH manifests<br/>CENC encryption]
    end

    subgraph Live pipeline
        VENUE[Venue encoder] -->|SRT A| ING1[Ingest A]
        VENUE -->|SRT B| ING2[Ingest B]
        ING1 --> LT1[Live transcode A]
        ING2 --> LT2[Live transcode B]
        LT1 --> LP1[Packager A<br/>timecode-numbered segments]
        LT2 --> LP2[Packager B]
    end

    PKG --> ORIG[(Origin:<br/>object storage)]
    LP1 --> ORIG
    LP2 --> ORIG
    ORIG --> SH[Origin shields<br/>request collapsing]
    SH --> CDNA[CDN A edges]
    SH --> CDNB[CDN B edges]
    CDNA --> P[Player<br/>ABR control loop]
    CDNB --> P

    P -->|POST session| API[Playback API<br/>entitlement, device profile,<br/>CDN ranking, signed token]
    P -->|license| DRM[DRM license servers]
    P -->|beacons| QOE[QoE pipeline<br/>Kafka -> analytics]
    QOE -.->|per-ASN CDN scores| API
```

```
 VOD                                         LIVE
 master upload                               venue encoder
     |                                        |          |
 object store (mezzanine)                 ingest A    ingest B   (two regions)
     |                                        |          |
 split at keyframes -> task queue         transcode A transcode B
     |                                        |          |
 encoder fleet (chunk x rendition,        packager A  packager B
   per-title ladder, fixed GOP)            (segment number from timecode:
     |                                      A and B are interchangeable)
 validate (keyframes, peaks, VMAF)             \        /
     |                                          \      /
 package: CMAF + HLS/DASH + CENC                 \    /
     \__________________________________________  \  /
                                                origin (object storage)
                                                     |
                                       shields: collapse concurrent misses
                                                     |
                                   CDN A edges              CDN B edges
                         segments: immutable, cache 1 year
                         live playlists: TTL <= half a segment
                                         \               /
                                              PLAYER
                       POST /playback/sessions -> ranked CDNs, token, DRM URL
                       ABR: throughput at startup, buffer in steady state
                       beacons -> QoE pipeline -> CDN steering scores
```

## 108.7 Request Flow

A viewer presses play on the live final.

```mermaid
sequenceDiagram
    participant P as Player
    participant API as Playback API
    participant E as CDN edge
    participant S as Shield
    participant O as Origin
    participant L as License server

    P->>API: POST /playback/sessions (device codecs, DRM)
    API->>API: entitlement, device profile, rank CDNs by QoE for this ASN
    API-->>P: [cdn-a URL, cdn-b URL], token, license URL
    P->>E: GET master.m3u8?tok=...
    E-->>P: master (cached 60 s)
    P->>E: GET v540/index.m3u8 (conservative first rung)
    E->>S: miss (TTL 2 s expired)
    S->>O: one request for all waiting edges
    O-->>S: playlist
    S-->>E: playlist
    E-->>P: playlist
    P->>E: GET v540/init.mp4, seg_1520.m4s
    E-->>P: hit (immutable, cached)
    P->>L: license request (key ID from init segment)
    L-->>P: content key, policy
    Note over P: first frame on screen; buffer builds
    P->>P: ABR: buffer 14 s, throughput 9 Mbps -> up one rung
    P->>E: GET v720/seg_1521.m4s
    E-->>P: hit
    Note over P,E: CDN A degrades: three segment requests time out
    P->>P: fail over to cdn-b URL, same segment numbers
    P->>API: beacon: rebuffer 0.4 s, cdn-a errors
```

1. **One API call per session** returns everything the player needs: ranked CDNs, a token, and the license URL. After that, playback never touches the application servers.
2. **The player starts conservatively,** gets a picture on screen, then climbs one rung at a time as the buffer grows.
3. **A playlist miss at the edge is collapsed at the shield,** so the origin sees one request per shield regardless of audience size.
4. **Segments are immutable and almost always hit,** because thousands of players requested the same one moments earlier.
5. **CDN failover happens in the player,** using the same segment numbers, in seconds rather than DNS TTLs.
6. **The beacon closes the loop:** CDN A's errors on this ASN lower its score for the next sessions.

## 108.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Chunk planner | Splits masters for parallel encoding | Splits off keyframes, causing glitches at seams | Split only at closed-GOP keyframes; validate seams |
| Encoder fleet | Produces renditions | Wrong GOP, peak bitrate spikes | Fixed GOP dividing segment duration; `maxrate`/`bufsize` |
| Ladder selector | Chooses renditions per title | Fixed ladder wastes bandwidth | Per-title convex hull using VMAF |
| Validator | Gates publication | Corrupt or misaligned output published | Check durations, keyframes, peaks, quality before packaging |
| Packager | Segments, manifests, encryption | Duplicate HLS and DASH storage | CMAF segments shared by both |
| Live packager | Rolling manifests | Pipelines with divergent numbering | Segment number derived from timecode |
| Origin | Source of truth for segments | Overload from live misses | Shield tier and collapsing |
| CDN edge | Serves bytes near viewers | Stale playlists, miss storms | TTL rules per object type; request collapsing |
| Playback API | Session setup | Single CDN URL, no failover | Ranked CDN list per session |
| CDN steering | Chooses CDNs | Static weights ignore real QoE | Scores from beacons per ASN and region |
| ABR in player | Chooses rendition per segment | Oscillation, stalls | Hybrid buffer and throughput logic; up one rung at a time |
| Bandwidth estimator | Measures throughput | Over-trusts one fast sample | Dual EWMA, take the minimum |
| DRM license service | Issues keys | Outage stops all premium playback | Multi-region, sensible license durations |
| QoE pipeline | Measures experience | Server metrics miss stalls | Player beacons aggregated by CDN, ASN, device |

## 108.9 Production Example

**Netflix** is the most thoroughly documented example of the VOD side. Its tech blog describes **per-title encoding** (2015), which builds each title's ladder from its own rate-quality convex hull, and the later **Dynamic Optimizer**, which applies the same idea per shot. It open-sourced **VMAF** to measure perceptual quality at scale. Its encoding pipeline splits titles into chunks encoded in parallel on a large compute fleet. And its delivery network, **Open Connect**, places Netflix-built cache appliances inside ISP networks and at exchange points, filled proactively during off-peak hours based on predicted regional popularity, so most viewing bytes never cross the wider internet. Chapter 107 covers the rest of Netflix's architecture.

**YouTube** encodes an enormous volume of uploads and has published work on a custom video transcoding accelerator, described in the ASPLOS 2021 paper on warehouse-scale video acceleration, because encoding modern codecs for every upload at that scale on general-purpose CPUs was too costly. Its delivery runs on Google's edge network and caches placed inside ISPs (Google Global Cache). Chapter 106 covers YouTube as a product.

**Apple's Low-Latency HLS** specification (introduced in 2019 and folded into the HLS specification) defines partial segments, blocking playlist reloads, and preload hints, as in Section 108.5.10. **The DASH Industry Forum** publishes the corresponding low-latency DASH guidelines using CMAF chunks.

**The ABR research line** that production players draw on is public: BBA from Stanford and Netflix (SIGCOMM 2014), MPC from Carnegie Mellon (SIGCOMM 2015), BOLA (INFOCOM 2016, implemented in dash.js), and Pensieve from MIT (SIGCOMM 2017).

**Large live events** on every major platform use the shape in Section 108.5.11: redundant contribution feeds, redundant encoding and packaging in separate regions, origin shielding with request collapsing, and multi-CDN delivery steered by client-side measurements.

## 108.10 Advantages

- **Plain HTTP delivery** means every CDN, proxy, and device can carry video without special infrastructure.
- **Immutable segments cache perfectly,** so popular content costs the origin almost nothing.
- **Adaptive bitrate keeps playback going** through network changes that would stall a single-bitrate stream.
- **Per-title encoding cuts egress** for simple content without hurting complex content.
- **CMAF lets one set of segments serve HLS and DASH,** halving storage and doubling cache efficiency.
- **Chunked parallel encoding** turns hours of encoding into minutes and isolates failures to one chunk.
- **Deterministic live segmentation** makes redundant pipelines interchangeable.
- **Client-side multi-CDN failover** recovers in seconds.

## 108.11 Limitations

- **HTTP segment delivery has a latency floor** set by segment and part durations; sub-second needs WebRTC.
- **Low latency multiplies request rates** and shrinks the buffer that protects against stalls.
- **Encoding is expensive,** especially for modern codecs, and every new codec multiplies storage.
- **Device fragmentation forces multiple codecs, DRM modes, and manifests.**
- **ABR is a heuristic on a noisy signal,** and no algorithm is best on every network.
- **Live events create flash crowds** that no amount of caching makes free; edge capacity must exist at peak.
- **Signed URLs are not content protection,** and DRM adds license-server dependencies and device constraints.
- **Server-side metrics are blind to the viewer's experience** without client telemetry.

## 108.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Many rungs in the ladder | Smooth adaptation | Storage, encoding compute, cache fragmentation | Big quality jumps on small throughput changes |
| Per-title ladders | Lower egress for simple content | Analysis encodes per title | Every title pays the worst case's bitrate |
| Modern codec (AV1) alongside H.264 | Large bitrate savings on capable devices | Much higher encoding cost, double storage | Higher egress on every view |
| Short segments | Faster adaptation, lower latency | More requests, worse compression | Slower adaptation, higher latency |
| LL-HLS / LL-DASH | Latency of a few seconds | Request rate, CDN features, rebuffer risk | 20 to 30 seconds behind real time |
| CMAF | One segment set for HLS and DASH | Older devices may need TS | Double storage and halved cache efficiency |
| Just-in-time packaging | Storage savings, format agility | Origin CPU per miss | Every format stored in advance |
| Buffer-based ABR | Fewer stalls and switches | Slow start, slow to climb | Oscillation under noisy throughput |
| Multi-CDN | Resilience, performance per network | Contracts, steering, operational complexity | One CDN's bad day is your outage |
| Embedded ISP caches | Bytes stay inside the ISP | Hardware fleet, partnerships | Paying transit for every byte |
| Redundant live pipelines | Seamless failover | Double the live infrastructure | An encoder crash ends the broadcast |

The trade at the centre: **compute and complexity are paid once, bandwidth is paid on every view.** Almost every design choice in this chapter spends more on encoding, packaging, or control logic to send fewer bytes or the right bytes, because at scale the bytes are what cost money and what stall.

## 108.13 Common Mistakes

- **Keyframe interval not dividing the segment duration,** or scene-cut keyframes making renditions misaligned.
- **Advertising average bitrate as `BANDWIDTH`,** so players choose rungs whose peaks they cannot sustain.
- **Long or missing cache headers on live playlists,** producing stale manifests and stalls.
- **Short cache headers on segments,** throwing away the property that makes video cheap to deliver.
- **No request collapsing or shield for live,** sending the flash crowd to the origin.
- **A fixed ladder for every title,** paying action-film bitrates for cartoons.
- **Throughput-only ABR,** oscillating on noisy estimates.
- **Starting at the top rung,** so the first segment takes seconds and the start time suffers.
- **A single CDN URL with no client-side failover.**
- **One live pipeline,** or two pipelines with independently numbered segments that cannot substitute for each other.
- **Treating signed URLs as DRM.**
- **Judging success by server metrics** instead of rebuffer ratio and start time measured in the player.
- **Chasing low latency for content where nobody notices,** paying the request rate and rebuffer cost for nothing.

## 108.14 Interview Questions

1. Why is video split into segments, and how do you choose the segment duration?
2. Why must keyframes be aligned across renditions, and what breaks if they are not?
3. Explain throughput-based, buffer-based, and hybrid ABR. Which would you ship?
4. What cache headers would you set for segments, VOD manifests, and live manifests, and why?
5. A live event has 2 million viewers. Estimate egress and request rate, and explain how the origin survives.
6. What is per-title encoding and why does it save money?
7. How does LL-HLS reduce latency, and what does it cost?
8. When would you use WebRTC instead of HLS?
9. How do you make live streaming survive an encoder failure without viewers noticing?
10. How do you choose between CDNs per session, and how does the player fail over?
11. What is CMAF and why does it matter for CDN efficiency?
12. Which metrics define streaming quality, and where are they measured?

## 108.15 Production Best Practices

- **Fix the GOP:** keyframe interval divides segment duration, identical across renditions, no scene-cut keyframes.
- **Cap peak bitrate** with VBV settings and signal the true peak in the manifest.
- **Build ladders per title** from measured quality (VMAF), not a fixed table.
- **Encode in parallel chunks** with idempotent tasks and a validation gate before publishing.
- **Package once as CMAF** and serve both HLS and DASH from it.
- **Cache segments forever; cache live playlists for at most half a segment.**
- **Enable request collapsing at the edge and an origin shield** for every live channel.
- **Use hybrid ABR:** conservative throughput-based startup, buffer-based steady state, up one rung at a time.
- **Estimate bandwidth with a fast and a slow average, taking the lower.**
- **Return ranked CDNs per session** and fail over in the player.
- **Run two live pipelines in separate regions** with timecode-derived segment numbering.
- **Choose the latency target from the content,** not from what is technically possible.
- **Instrument the player:** start time, rebuffer ratio, bitrate, exits before start, by CDN, ASN, device, and title.
- **Rehearse big live events** with load tests against the CDN and origin, and pre-warm shields.

## 108.16 Summary

Video streaming infrastructure is the layer under every video product, and Section 108.1 shows how it fails: not with errors but with stalls, delay, and a bandwidth bill. A live final reached a 9 percent rebuffering ratio because of a cache header, a keyframe setting, a missing collapsing tier, and segment durations that guaranteed 45 seconds of delay. None of them were bugs in the usual sense. Each was a parameter in a pipeline whose stages depend on each other.

**The pipeline is encode, package, deliver, play.** Encoding turns a master or live feed into a ladder of renditions with keyframes at identical timestamps, so a player can switch at any segment boundary, and with peak bitrates capped so the manifest's advertised bandwidth is honest. Per-title encoding, guided by a perceptual metric such as VMAF, builds each title's ladder from its own complexity, which is the largest single lever on egress because compute is paid once per title while bandwidth is paid per view. Chunked parallel encoding makes this affordable in wall-clock time and isolates failures to individual chunks.

**Packaging cuts renditions into segments and writes the manifests that describe them.** HLS and DASH do the same job, and CMAF lets both reference one set of fragmented MP4 segments, halving storage and doubling cache efficiency. Segment duration trades adaptation speed and latency against request rate and compression. DRM encrypts segments once with Common Encryption for the three DRM systems the market uses, while signed URLs only deter casual reuse.

**Delivery is a CDN problem with four video-specific properties.** Segments are immutable and should be cached for a year; live playlists change every segment and must be cached for at most half of one. Live audiences form synchronised flash crowds at the live edge, so request collapsing at edges and shields is what keeps the origin seeing dozens of requests per segment instead of tens of thousands. VOD has a predictable long tail that can be pre-positioned, as Netflix's Open Connect does inside ISPs. And because no CDN is best on every network, the playback API ranks CDNs per session from measured QoE and the player fails over itself.

**Playback is a control loop in the client.** Throughput-based ABR reacts quickly but oscillates; buffer-based ABR uses the buffer as an integrated signal of network health and stalls less; production players combine them, starting conservatively and climbing one rung at a time. **Live adds a latency budget dominated by multiples of the segment duration,** which LL-HLS and LL-DASH break by delivering parts or chunks as they are produced, at the price of many more requests and a thinner buffer. Below a second, WebRTC replaces HTTP altogether. And live redundancy works only when two complete pipelines number their segments from the same timecode, so either can serve any segment and a failure is invisible to the viewer.

## 108.17 Quick Revision Notes

- **Pipeline: encode -> package -> deliver (CDN) -> play (ABR).**
- **Keyframes at identical timestamps in every rendition;** GOP divides segment duration; disable scene-cut keyframes.
- **Signal true peak bitrate** in `BANDWIDTH`; cap peaks with `maxrate`/`bufsize`.
- **Per-title encoding** builds the ladder from each title's convex hull; **VMAF** measures quality.
- **Chunked parallel encoding:** idempotent chunk x rendition tasks, validate before publishing.
- **CMAF:** one set of fMP4 segments for both HLS and DASH.
- **Segments immutable -> cache one year. Live playlists -> TTL at most half a segment.**
- **Request collapsing + origin shield** turn a live flash crowd into dozens of origin requests.
- **ABR:** throughput (fast, noisy), buffer (stable, slow start), **hybrid in production.**
- **Bandwidth estimate:** fast and slow EWMA, take the minimum.
- **Latency budget dominated by segment duration x (1 + hold-back segments).**
- **LL-HLS:** parts, blocking playlist reload, preload hints; a few seconds, many more requests.
- **WebRTC for sub-second;** HTTP segments cannot get there.
- **Live redundancy:** two pipelines, two regions, segment numbers from timecode.
- **Multi-CDN:** ranked per session from QoE beacons; player fails over.
- **Measure in the player:** start time, rebuffer ratio, bitrate, exits before start.

## 108.18 Mini Quiz

1. Segments are 6 seconds and the encoder's keyframe interval is 5 seconds. What goes wrong?
2. Why should a live media playlist never be cached for longer than about half a segment?
3. 1.8 million viewers each request the newest 4-second segment within a second of it appearing. How many requests does the origin see with and without collapsing?
4. Why does buffer-based ABR stall less than throughput-based ABR, and what is its weakness?
5. Why does per-title encoding save money, and why is spending extra encoding compute worth it?
6. What dominates glass-to-glass latency in standard HLS, and how does LL-HLS change it?
7. How do two redundant live pipelines produce interchangeable segments?

**Answers**

1. Most segments will not start with a keyframe, because keyframes land at 0, 5, 10, 15 seconds while segment boundaries fall at 0, 6, 12, 18. A segment beginning at 6 seconds cannot be decoded on its own: its first frames depend on the keyframe at 5 seconds, which lives in the previous segment. When the player switches rendition at that boundary, it either shows corrupted frames until the next keyframe, or must fetch the preceding segment of the new rendition as well, wasting bandwidth and time. Worse, if any rendition's keyframes are placed differently (for example by scene-cut detection), the renditions are misaligned and switching breaks unpredictably. The fix is a fixed GOP whose length divides the segment duration exactly, identical in every rendition, with scene-cut keyframe insertion disabled.

2. Because a live media playlist is the only way the player learns that new segments exist. If the CDN serves a cached copy, the player sees the same list on every refresh and finds nothing new to download, while its buffer drains at one second per second. A 60-second TTL with 6-second segments means the playlist can be ten segments out of date, which is more than most players buffer, so they stall. Keeping the TTL at half a segment duration or less means the player is never more than half a segment behind the true live edge, which its buffer absorbs. Segments themselves can be cached forever because they never change; it is only the list of them that moves.

3. Without collapsing, every edge server forwards each concurrent cache miss upstream until the first response arrives and is cached. With hundreds of edge servers each receiving thousands of near-simultaneous requests, the origin can see tens of thousands of requests for one segment in the first couple of seconds, which is what overwhelmed the origin in Section 108.1. With request collapsing at each edge, each edge sends one request; with an origin shield also collapsing, the origin sees one request per shield location per rendition. Six shields and eight renditions means 48 origin requests per 4-second segment period, regardless of whether the audience is ten thousand or ten million. The audience size has moved entirely onto the edge tier, which is designed to carry it.

4. Throughput estimates are noisy: one fast download suggests a high rung, the next slow one forces a drop, and the player oscillates, sometimes choosing a rung it cannot sustain and stalling. The buffer, by contrast, integrates the network's behaviour over time. If it is rising, the current rate is sustainable; if it is falling, it is not, regardless of what any single sample said. Mapping buffer level to rendition therefore makes decisions on a smoothed, directly relevant signal, and research such as the BBA experiments with Netflix found substantially fewer rebuffers. Its weakness is startup: an empty buffer carries no information, so a pure buffer-based player starts at the bottom and climbs slowly. Production players use throughput at startup and when the buffer is low, then hand over to buffer-based selection, which is the hybrid approach.

5. A fixed ladder encodes every title as if it were the hardest to compress, so simple content such as animation or static dialogue is delivered at far more bits than it needs to look the same. Per-title encoding measures each title's rate-quality curve and chooses rungs from its convex hull, so simple titles get lower bitrates at equal perceptual quality and complex titles get the bitrates they genuinely require. The analysis and extra encodes cost compute once per title, while the bitrate savings apply to every view for the life of the title. For any title watched more than a modest number of times, the egress saved far exceeds the compute spent, which is why large services invest heavily in encoding efficiency.

6. Two terms dominate, and both are multiples of the segment duration. A segment only exists once it is complete, so packaging adds one segment duration; and players start a standard distance behind the live edge, by default three target durations in HLS, to keep a safety buffer. With 6-second segments, that is roughly 24 seconds before encoding and network delays are added. LL-HLS decouples delivery from the segment: the packager publishes partial segments of around one second as they are produced, players hold back only a few parts, and blocking playlist reloads let a player learn about each new part immediately instead of polling. End-to-end latency falls to a few seconds, at the cost of a much higher request rate and a thinner buffer against network jitter.

7. Both pipelines derive the segment number from the source timecode rather than from their own counters, for example by dividing the UTC time of the segment's first frame since a fixed epoch by the segment duration. Since both encoders receive the same feed and use the same GOP structure, segment 1521 from pipeline A and segment 1521 from pipeline B cover exactly the same span of the event and have the same name. The origin group, the CDN, or the player can therefore fetch any segment from either pipeline, and if pipeline A dies, requests fall through to B with no gap or discontinuity in the timeline. If each packager numbered segments from its own start time, the two playlists would disagree, and failover would force players to resynchronise, which viewers see as a stall or a jump.

## 108.19 Hands-on Exercise

**Part 1: build a ladder.** Take a 2-minute clip and encode it with ffmpeg at five rungs, with a fixed GOP that divides a 4-second segment duration. Verify keyframe positions in every rendition with `ffprobe -show_frames` and confirm they match exactly.

**Part 2: break alignment.** Re-encode one rung with scene-cut keyframes enabled and a 5-second GOP. Package it, play it in hls.js or Shaka Player while throttling the network to force switches, and observe the glitches.

**Part 3: package as CMAF.** Use a packager (Shaka Packager or Bento4) to produce one set of CMAF segments with both an HLS master playlist and a DASH MPD. Play each in a browser player and confirm, in the network panel, that both request the same segment files.

**Part 4: per-title ladder.** Encode an animated clip and a high-motion sports clip at a grid of resolutions and bitrates. Compute VMAF for each against the source, plot quality against bitrate, and pick each clip's convex hull. Compare the bitrate needed for the same VMAF score.

**Part 5: implement ABR.** Implement Section 108.5.8's hybrid selector and dual EWMA estimator against a simulated network trace (for example a public 4G trace). Measure rebuffer ratio, average bitrate, and switch count for throughput-only, buffer-only, and hybrid.

**Part 6: simulate a live flash crowd.** Run a live packager writing segments every 4 seconds behind an nginx cache. Fire 10,000 concurrent requests for each new segment and count origin requests with `proxy_cache_lock` off, then on.

**Part 7: misconfigure the playlist TTL.** Cache the live playlist for 60 seconds and measure how far behind and how often a player stalls. Reduce to half a segment and repeat.

**Part 8: estimate a real event.** For a 3-million-viewer event at an average of 5 Mbps, compute egress, segment and playlist request rates for 6-second segments and for 1-second LL-HLS parts, and the number of 40 Gbps edge servers needed with 50 percent headroom.

## 108.20 Further Reading

- Netflix Technology Blog: "Per-Title Encode Optimization" (2015), the Dynamic Optimizer posts, and "Toward A Practical Perceptual Video Quality Metric" (VMAF, 2016).
- Netflix Open Connect documentation and overview, for embedded ISP caching and proactive fill.
- Te-Yuan Huang et al., "A Buffer-Based Approach to Rate Adaptation: Evidence from a Large Video Streaming Service", SIGCOMM 2014.
- Xiaoqi Yin et al., "A Control-Theoretic Approach for Dynamic Adaptive Video Streaming over HTTP", SIGCOMM 2015 (MPC).
- Kevin Spiteri et al., "BOLA: Near-Optimal Bitrate Adaptation for Online Videos", INFOCOM 2016.
- Hongzi Mao et al., "Neural Adaptive Video Streaming with Pensieve", SIGCOMM 2017.
- Parthasarathy Ranganathan et al., "Warehouse-Scale Video Acceleration: Co-design and Deployment in the Wild", ASPLOS 2021 (YouTube).
- RFC 8216, HTTP Live Streaming, and Apple's HLS Authoring Specification and Low-Latency HLS documentation.
- ISO/IEC 23009-1 (MPEG-DASH), ISO/IEC 23000-19 (CMAF), and the DASH Industry Forum interoperability and low-latency guidelines.
- The Shaka Player and dash.js source code, for readable production ABR and bandwidth estimation.
- Chapter 32 of this book for CDNs, Chapter 79 for bandwidth estimation, Chapter 31 for DNS-based steering, Chapter 106 (YouTube) and Chapter 107 (Netflix) for the products built on this layer, Chapter 110 for the object storage under the origin, and Chapter 127 for real-time media with WebRTC.

---

**Next chapter: Chapter 109, Google Drive and Dropbox.** The file sync problem: how to move only the bytes that changed, store each unique block once, keep a metadata journal that every device can follow, and decide what happens when two laptops edit the same file offline.
