# Chapter 115: Spotify

## 115.1 Problem Statement

A music streaming service with 80 million daily listeners prepares for the biggest album release of the year. It goes live at midnight. Three systems fail in the first week, and they fail in three different ways.

**Delivery fails in the first ten minutes.** 6.5 million listeners press play on the same 14 tracks within 600 seconds. None of those tracks has ever been requested, so every one of 380 CDN edge locations misses, for every track, in every one of five encodings, at the same moment. **The origin object store receives 26,000 simultaneous requests for 70 files** and starts returning throttling errors. Playback start time, normally 250 ms, climbs to 11 seconds. Clients retry every two seconds, and the retries keep the origin saturated for 25 minutes.

**Counting fails over the following week.** Play events are uploaded by phones on unreliable networks, and the upload is retried whenever an acknowledgement is lost. Nothing deduplicates them. **2.4 percent of plays are counted twice.** Separately, a farm of 9,000 automated accounts loops one track for 31 seconds at a time, just over the threshold at which a play counts as a stream. When the monthly royalty statements go out, both errors are in them. Because royalties are paid from a shared pool in proportion to stream share, **every inflated stream took money from every other artist on the service.**

**Personalisation fails at the evening peak.** The home screen is assembled on request by calling fourteen services, including a recommendation model with a p99 of 1.8 seconds. At peak, **22 percent of home screen loads time out**, and those users see a spinner instead of music.

**The three failures have nothing in common except the product.** Delivery is a bandwidth and caching problem with no tolerance for latency. Counting is an accounting problem with no tolerance for error, and plenty of tolerance for latency. Personalisation is a computation problem that is mostly offline and must be served in milliseconds. **Spotify's architecture is three different systems, each designed for its own failure mode, sharing a catalogue and a user.**

## 115.2 Why This Problem Exists

**Audio is small per file and enormous in aggregate.** A track is a few megabytes. Tens of millions of concurrent listeners turn that into terabits per second, and that traffic must come from caches near the listener, because no origin can serve it.

**Popularity is extremely skewed and extremely sudden.** A small fraction of the catalogue receives most plays, and a new release goes from zero to millions of requests at a scheduled instant. Caches handle the steady skew well and the sudden spike badly, because a cache that has never seen an object must miss.

**Plays are money.** Under a pro-rata model, each rights holder's payout is their share of all streams in a market multiplied by the royalty pool. A counting error is therefore not a vanity metric problem; it moves money between parties who never consented to it, and fraud exploits any gap.

**Events originate on unreliable devices.** Phones go offline, retry, upload days later from a flight, and run modified clients. The event stream is at-least-once, out of order, late, and partly adversarial by nature.

**Personalisation needs the whole history of every user.** Good recommendations come from patterns across billions of plays, which is batch computation over large datasets. Users expect the result instantly, which is a lookup. Joining those two time scales at request time is what failed in Section 115.1.

## 115.3 Real World Analogy

A national chain of record shops, a royalty collection society, and a team of DJs.

**The shops are the CDN.** Popular records are stocked locally, and a shop that runs out orders from the central warehouse. For a big release, a sensible chain **ships stock to every shop the day before**, sealed until the release hour. A chain that waits for the first customer to ask means every shop phones the warehouse at 00:01, and the warehouse's phone line melts. That is Section 115.1's first failure.

**The collection society is the play-counting pipeline.** It receives reports from thousands of venues of which songs were played. Some reports arrive twice, some arrive weeks late, and a few venues invent plays to boost a friend's royalties. The society cannot pay from raw reports; it deduplicates by report number, waits for late reports before closing the period, audits suspicious venues, and only then divides the pot.

**The DJs are personalisation.** A good DJ does not plan your set while you wait at the door. They prepared crates in advance from what they know of the crowd, and at the moment of playing they pick from those crates based on the room. **Preparation is slow and thorough; selection is fast and local.**

## 115.4 Simple Explanation

**Spotify is three systems behind one app:**

```
SYSTEM            JOB                                  WHAT MATTERS
delivery          get audio bytes to the device        start latency, no stutter, cost per GB
accounting        count plays, pay rights holders      correctness, dedupe, fraud, auditability
personalisation   decide what to suggest               relevance, freshness, millisecond serving
```

**Plus shared foundations:** the catalogue (tracks, albums, artists, rights per market), user state (library, playlists, follows), search, and device control (Spotify Connect).

**The core moves, one per failure in Section 115.1:**

```
1. Audio files are immutable and content-addressed, so they cache forever.
   Scheduled releases are PRE-POSITIONED at edges before they go live.
   Release time is enforced by when URLs are issued, not by file absence.

2. Every play carries a unique ID created on the device. The pipeline
   deduplicates on that ID, waits for late events, filters fraud, and
   only then computes royalty counts in batch.

3. Recommendations are precomputed offline into per-user candidate lists.
   The home screen picks and ranks from those lists in milliseconds,
   and falls back to a cached or generic version rather than spinning.
```

## 115.5 Technical Deep Dive

### 115.5.1 Requirements

**Functional requirements** (Chapter 5):

- Play any track in the catalogue with fast start, seeking, and gapless transitions.
- Download for offline listening, protected by DRM.
- Library, playlists (including collaborative playlists), follows.
- Search across tracks, artists, albums, playlists, and podcasts.
- Personalised home, Discover Weekly, Daily Mixes, radio, autoplay.
- Control playback on another device (Spotify Connect).
- Artists and labels see stream counts; rights holders are paid per period.
- New releases go live at a scheduled time, typically midnight local time in each market.

**Non-functional requirements** (Chapter 6):

- **Playback start:** p90 under 300 ms for warm content, under 1 s for cold content.
- **Stutter:** fewer than 1 in 200 sessions rebuffer.
- **Playback availability:** 99.99 percent; playback must survive the failure of personalisation, search, and social features.
- **Play counting:** no event loss beyond a tiny measured rate, **zero double counting in royalty reports**, and late events up to the period close included.
- **Home screen:** p99 under 400 ms server side, always returns something.
- **Catalogue scale:** over 100 million tracks, each in several encodings, with per-market rights.

**Notice the asymmetry.** Playback needs latency and availability. Accounting needs correctness and tolerates hours of delay. Personalisation tolerates staleness of a day or a week. **Designing all three to the strictest requirement would make each one wrong.**

### 115.5.2 Back of the envelope

Using Chapters 75 to 79, design for **600 million monthly users, 250 million daily, 2 hours of listening per daily user.** These are design inputs, not Spotify's published figures.

```
CONCURRENCY
  250M DAU x 2 h / 24 h              ~ 21M average concurrent listeners
  evening peak (1.5x)                ~ 31M concurrent

BANDWIDTH (Chapter 79)
  mix of 96 / 160 / 320 kbps, average ~ 160 kbps
  31M x 160 kbps                     ~ 5 Tbps at peak
  per day: 250M x 2 h x 3600 s x 20 KB/s ~ 36 PB/day of audio egress
```

**Five terabits per second is CDN territory.** No origin design survives it; the origin's job is to fill caches, not to serve listeners.

```
PLAYS
  average track ~ 3.5 min            -> ~34 tracks per user per day
  250M x 34                          ~ 8.5B play starts per day
  average                            ~ 100,000 plays/s
  each play: start, progress, end, plus skips, seeks, errors
  ~6 events per play                 ~ 600,000 events/s average
  all client telemetry (UI, perf)    several times that again
```

```
CATALOGUE STORAGE (Chapter 77)
  100M tracks x 3.5 min
  lossy encodings (96 + 160 + 320 kbps Ogg, plus AAC variants)
                                     ~ 25 MB per track
  lossless FLAC                      ~ 30 MB per track
  100M x 55 MB                       ~ 5.5 PB, x3 replication ~ 16 PB
  previews, cover art, canvases      small by comparison
```

```
CACHE WORKING SET (Chapter 78)
  top 1M tracks carry the majority of plays (skew)
  1M x 25 MB lossy                   ~ 25 TB
  an edge site holding a few hundred TB caches the long head comfortably
```

```
PLAYLISTS
  billions of playlists, most small and rarely read
  a few editorial playlists followed by tens of millions
  -> read skew of the same shape as Chapter 105's celebrity problem
```

**What the numbers say:** delivery is about edge caching and pre-positioning; events are a firehose of hundreds of thousands per second that must be counted exactly; and the catalogue is petabytes but nearly immutable, which is the easiest kind of data to scale.

### 115.5.3 APIs

**Playback is two calls: resolve where the bytes are, then fetch a key to decrypt them.**

```http
GET /playback/v1/tracks/6rqhFgbbKwnb9MLmUQDhG6/files?market=DE&formats=OGG_VORBIS_160,OGG_VORBIS_96
Authorization: Bearer <access token>

200 OK
{
  "trackId": "6rqhFgbbKwnb9MLmUQDhG6",
  "playable": true,
  "files": [
    { "fileId": "a3f9c1e07b...", "format": "OGG_VORBIS_160", "bytes": 4235112,
      "urls": [ "https://audio-cdn-a.example.net/a3/f9/a3f9c1e07b?exp=1764316800&sig=...",
                "https://audio-cdn-b.example.net/a3/f9/a3f9c1e07b?exp=1764316800&sig=..." ] },
    { "fileId": "51c08e9d2a...", "format": "OGG_VORBIS_96", "bytes": 2541070,
      "urls": [ "..." ] }
  ],
  "keyId": "k-2f81...",
  "normalization": { "trackGainDb": -6.2, "albumGainDb": -5.8 }
}
```

```http
POST /license/v1/keys
{ "keyId": "k-2f81...", "fileId": "a3f9c1e07b...", "deviceId": "d-7712...", "offline": false }

200 OK
{ "wrappedKey": "base64...", "expiresAt": "2026-12-03T00:00:00Z" }
```

**Events are uploaded in batches, each event carrying an ID minted on the device:**

```http
POST /events/v1/batch
Content-Type: application/json

{
  "deviceId": "d-7712...",
  "events": [
    { "eventId": "0f6c1e4a-8a3e-4b8e-9f62-1c9e5d3b7a10", "type": "PLAY_START",
      "playId": "p-91c2...", "trackId": "6rqhFgbbKwnb9MLmUQDhG6",
      "context": "spotify:playlist:37i9dQZF1DXcBWIGoYBM5M",
      "clientTs": "2026-11-28T21:04:11.120Z", "offline": false },
    { "eventId": "8b1d7f20-...", "type": "PLAY_END",
      "playId": "p-91c2...", "msPlayed": 187340, "reason": "TRACK_DONE",
      "clientTs": "2026-11-28T21:07:18.461Z", "offline": false }
  ]
}

202 Accepted
{ "acceptedThrough": "8b1d7f20-..." }
```

**Playlists are revisioned, and every change states the revision it was based on:**

```http
POST /playlists/v1/37i9dQZF1DX.../changes
{ "baseRevision": 412,
  "ops": [ { "op": "ADD", "position": 0, "uris": ["spotify:track:6rqhFgbbKwnb9MLmUQDhG6"] },
           { "op": "REMOVE", "itemIds": ["it-88a1..."] } ] }

200 OK
{ "revision": 414, "rebasedFrom": 412 }
```

```http
GET /home/v1?timezone=Europe/Berlin&deviceType=MOBILE
-> { "sections": [ { "id": "recently-played", ... }, { "id": "made-for-you", ... } ],
     "degraded": false }
```

**The playback API returns several files and several CDN hostnames on purpose.** The client chooses the encoding by network conditions and fails over between CDNs without asking the server again.

### 115.5.4 Data model

**The catalogue is relational, read-mostly, and replicated everywhere.** It changes when labels deliver, a few hundred thousand times a day at most, and is read millions of times a second through caches.

```sql
CREATE TABLE track (
    track_id        CHAR(22) PRIMARY KEY,         -- base62 ID, as in spotify:track:...
    isrc            CHAR(12) NOT NULL,            -- industry recording code
    album_id        CHAR(22) NOT NULL REFERENCES album(album_id),
    title           TEXT NOT NULL,
    duration_ms     INT NOT NULL,
    explicit        BOOLEAN NOT NULL DEFAULT false,
    release_at_local TIME NOT NULL DEFAULT '00:00'  -- go-live time in each market
);

CREATE TABLE track_rights (
    track_id    CHAR(22) REFERENCES track(track_id),
    market      CHAR(2),                          -- ISO country code
    available_from TIMESTAMPTZ NOT NULL,          -- computed per market timezone
    available_until TIMESTAMPTZ,
    rights_holder_id BIGINT NOT NULL,
    PRIMARY KEY (track_id, market)
);

CREATE TABLE audio_file (
    file_id     CHAR(40) PRIMARY KEY,             -- hash of the encrypted bytes
    track_id    CHAR(22) REFERENCES track(track_id),
    format      TEXT NOT NULL,                    -- OGG_VORBIS_160, AAC_256, FLAC_16 ...
    bytes       BIGINT NOT NULL,
    key_id      TEXT NOT NULL,
    UNIQUE (track_id, format)
);
```

**Per-market rights are why one song can have several track IDs.** The same recording may be licensed through different releases in different countries, so a link shared from one market may point at a track unavailable in another. Spotify's public Web API documents "track relinking", where the service substitutes an equivalent playable track for the listener's market. **Rights are data, evaluated on every playback resolve, and they are the reason `market` appears in the playback API.**

**User state is wide-column, partitioned by user** (Chapter 38 and Chapter 42):

```sql
-- Library: saved tracks, albums, followed artists. One partition per user.
CREATE TABLE library_item (
    user_id   text,
    kind      text,          -- TRACK, ALBUM, ARTIST, PLAYLIST
    added_at  timestamp,
    uri       text,
    PRIMARY KEY ((user_id, kind), added_at, uri)
) WITH CLUSTERING ORDER BY (added_at DESC, uri ASC);

-- Playlist as a change log plus periodic snapshots.
CREATE TABLE playlist_change (
    playlist_id text,
    revision    bigint,
    author      text,
    ops         blob,        -- serialized list of ADD / REMOVE / MOVE
    created_at  timestamp,
    PRIMARY KEY ((playlist_id), revision)
);

CREATE TABLE playlist_snapshot (
    playlist_id text,
    revision    bigint,
    items       blob,        -- full ordered list at this revision
    PRIMARY KEY ((playlist_id), revision)
) WITH CLUSTERING ORDER BY (revision DESC);

-- Precomputed recommendations, rewritten by batch jobs.
CREATE TABLE user_recs (
    user_id     text,
    shelf       text,        -- DISCOVER_WEEKLY, DAILY_MIX_1, ...
    generated_at timestamp,
    items       blob,
    PRIMARY KEY ((user_id), shelf)
);
```

**Plays live in the data platform, not in an operational database.** They land as immutable, time-partitioned files in object storage and a warehouse (Spotify moved this pipeline to Google Cloud: Pub/Sub, Dataflow, Cloud Storage, BigQuery), because they are written once, read in bulk, and never updated.

### 115.5.5 High level design

```mermaid
graph TB
    subgraph Client["Client (mobile, desktop, web, speakers)"]
        PL[Player + decoder]
        CACHE[(Encrypted local cache)]
        EQ[(Durable event queue)]
    end

    subgraph Edge
        GW[API gateway]
        CDN[Multi-CDN edges<br/>immutable audio files]
    end

    subgraph Playback
        PB[Playback resolve<br/>rights + file selection]
        LIC[License / key service]
        CAT[(Catalogue<br/>replicated, cached)]
    end

    subgraph User
        LIB[Library + playlists]
        HOME[Home / personalisation serving]
        SRCH[Search]
        CONN[Connect: device state]
    end

    subgraph Data["Data platform"]
        ING[Event ingestion]
        BUS[[Event bus<br/>Pub/Sub or Kafka]]
        DD[Dedupe + sessionise<br/>streaming]
        LAKE[(Hourly partitions<br/>object store + warehouse)]
        ROY[Royalty + fraud batch]
        ML[Recommendation training<br/>+ batch candidate generation]
        KV[(Recs KV store)]
    end

    ORIGIN[(Audio origin<br/>object storage)]
    INGEST[Label delivery<br/>transcode + encrypt] --> ORIGIN
    INGEST --> CAT
    INGEST -->|pre-position before release| CDN

    PL --> GW
    GW --> PB --> CAT
    GW --> LIC
    PL -->|range GETs| CDN
    CDN -->|miss via shield| ORIGIN
    PL --> CACHE
    EQ --> ING --> BUS --> DD --> LAKE
    LAKE --> ROY
    LAKE --> ML --> KV
    GW --> HOME --> KV
    GW --> LIB
    GW --> SRCH
    GW --> CONN
```

```
                     +---------------------- CLIENT ----------------------+
                     | player | encrypted cache | durable event queue      |
                     +----+-------------+-----------------+---------------+
          resolve, keys   |             | range GETs      | batched events
                          v             v                 v
                    [API GATEWAY]   [MULTI-CDN EDGE]   [EVENT INGEST]
                     |   |   |   \        |  miss            |
          playback --+   |   |    \       v                  v
          resolve        |   |     \  [ORIGIN SHIELD]    [EVENT BUS]
          (rights,       |   |      \     |                  |
           files)        |   |       \    v                  v
             |           |   |        \ [ORIGIN OBJECT   [DEDUPE + SESSIONISE]
         [CATALOGUE]  [LIBRARY] [HOME] \  STORE]             |
                       [PLAYLISTS]  |   \                    v
                                    |  [SEARCH]       [HOURLY PARTITIONS]
                                    |  [CONNECT]        /             \
                                    v                  v               v
                              [RECS KV STORE] <-- [ML BATCH]     [ROYALTY + FRAUD]
                                                                  (closes per period)
  LABEL DELIVERY -> transcode, normalise, encrypt -> ORIGIN + CATALOGUE
                 -> PRE-POSITION scheduled releases at every edge before go-live

  Three systems, three time scales:
    delivery        milliseconds, served from edges
    personalisation computed in hours, served in milliseconds from KV
    accounting      seconds to ingest, days to close, must be exact
```

**The critical isolation property: playback depends only on the gateway, playback resolve, the catalogue, keys, and the CDN.** Home, search, playlists, and the entire data platform can be down and a user with a track in their queue keeps listening, and with a cached key and file, keeps listening offline.

### 115.5.6 Deep dive 1: getting audio to the ear in 300 ms

**Ingestion turns a label's master into immutable, encrypted, normalised files.**

```
label delivery (DDEX metadata + lossless master)
   -> validate metadata, rights, territories, release date
   -> transcode: Ogg Vorbis 96 / 160 / 320, AAC variants, FLAC for lossless
   -> measure loudness; store gain values (playback normalisation targets
      about -14 LUFS by default, per Spotify's published guidance)
   -> encrypt each file with a per-file key; store the key in the key service
   -> file_id = hash(encrypted bytes)  ->  write once to the origin store
   -> catalogue rows written, but NOT playable until available_from per market
```

**Content-addressed file IDs make cache invalidation unnecessary** (Chapter 34). A file never changes; a re-encode produces a new file ID. Edges can cache audio with an effectively infinite TTL.

**Pre-positioning fixes Section 115.1's release-night failure.** Release dates are known days in advance. The ingestion system pushes the new files to every edge, or more commonly issues warming requests through each CDN's prefetch interface, hours before midnight. The files are encrypted and their URLs are not issued until `available_from`, so **the bytes are at the edge before anyone is allowed to ask for them.** At 00:00, every request is an edge hit.

```java
@Component
public class ReleasePrepositioner {

    private final ReleaseSchedule schedule;
    private final List<CdnPrefetchClient> cdns;   // one per CDN vendor

    // Every 15 minutes, warm anything going live in the next 12 hours.
    @Scheduled(cron = "0 */15 * * * *")
    public void warmUpcomingReleases() {
        Instant horizon = Instant.now().plus(Duration.ofHours(12));
        for (ScheduledRelease r : schedule.goingLiveBefore(horizon)) {
            if (r.alreadyWarmed()) continue;
            // Expected demand decides how widely to push: a superstar album
            // goes to every edge; a niche release relies on normal misses.
            List<String> paths = r.files().stream()
                    .filter(f -> f.format().isDefaultTier())
                    .map(f -> f.cdnPath())
                    .toList();
            Set<String> regions = r.forecastDemand() > HIGH_DEMAND
                    ? Region.ALL : r.primaryMarketsRegions();
            cdns.forEach(cdn -> cdn.prefetch(paths, regions));
            schedule.markWarmed(r.id());
        }
    }
}
```

**Even without pre-positioning, two cache mechanisms must exist** (Chapter 32 and Chapter 33): **request coalescing** at each edge, so a thousand simultaneous misses for one file produce one upstream fetch, and **an origin shield** tier between edges and origin, so hundreds of edges produce one fetch per file per shield region rather than one each. Section 115.1 had neither, which is why 380 edges times 70 files became 26,000 origin requests instead of perhaps 70.

**Release time is enforced at URL issuance:**

```java
@Service
public class PlaybackResolveService {

    private final CatalogueCache catalogue;
    private final UrlSigner signer;

    public PlaybackResponse resolve(String trackId, Market market, Account account,
                                    List<Format> acceptable) {
        Track track = catalogue.track(trackId);
        TrackRights rights = catalogue.rights(trackId, market)
                .or(() -> catalogue.relinkedRights(track.isrc(), market))   // relinking
                .orElse(null);

        Instant now = Instant.now();
        if (rights == null || now.isBefore(rights.availableFrom())
                || (rights.availableUntil() != null && now.isAfter(rights.availableUntil()))) {
            return PlaybackResponse.unplayable(trackId, "NOT_AVAILABLE_IN_MARKET");
        }

        List<FileRef> files = catalogue.files(rights.trackId()).stream()
                .filter(f -> acceptable.contains(f.format()))
                .filter(f -> account.tier().allows(f.format()))        // e.g. 320 kbps, lossless
                .map(f -> new FileRef(f.fileId(), f.format(), f.bytes(),
                        signer.signForAllCdns(f.cdnPath(), Duration.ofHours(6))))
                .toList();

        return PlaybackResponse.playable(rights.trackId(), files, catalogue.keyId(rights.trackId()));
    }
}
```

**Signed, expiring URLs** (Chapter 32) stop the CDN from becoming a public download service, and **issuing them only after `available_from`** turns the release time into a metadata check that costs nothing at the edge.

**The client does most of the latency work:**

```
START FAST
  - request the first chunk with an HTTP Range GET; begin decoding after
    a few hundred milliseconds of audio are buffered
  - on a weak network, start at 96 kbps and step up for later tracks
  - keep a warm connection to the CDN (HTTP/2 or HTTP/3, Chapter 72)

NEVER GAP
  - when the current track nears its end, resolve and prefetch the next
    track in the queue, so the transition is a local buffer swap

SURVIVE BAD NETWORKS
  - keep a bounded on-disk cache of encrypted files, LRU by last play;
    repeat plays (most plays are repeats) cost no network at all
  - fail over between CDN hostnames on error or slow first byte

OFFLINE
  - downloads are the same encrypted files plus keys bound to the device;
    the account must come online periodically (Spotify documents a
    30-day check-in) so licences and subscription can be revalidated
```

**History matters here.** Spotify's original desktop client used a peer-to-peer network alongside its servers: clients served cached audio to each other, and the 2010 paper by Kreitz and Niemelä describes how most playback was served from the local cache and peers rather than from Spotify's servers. Spotify phased P2P out in the mid-2010s. **CDN costs had fallen, mobile clients could not participate as peers, and a server-and-CDN model was simpler to operate and control.** The local cache survived, because the cheapest byte is still the one already on the device.

### 115.5.7 Deep dive 2: counting plays exactly, for money

**The royalty pipeline's contract: every real play counted exactly once, fraudulent plays excluded, late plays included until the period closes, and every number reproducible.**

**Step 1: the device makes events durable and idempotent before sending them.**

```
- A playId is minted when playback starts. All events for that play carry it.
- Every event has a UUID eventId.
- Events are appended to an on-device queue (SQLite) BEFORE upload,
  and removed only after the server acknowledges them.
- Offline plays queue for days and upload when connectivity returns,
  flagged offline=true with their original client timestamps.
```

**Retrying until acknowledged makes delivery at-least-once; the eventId makes deduplication possible.** That is Chapter 20 applied to telemetry: the retry in Section 115.1 was correct, the missing piece was the server side.

**Step 2: ingestion acknowledges only after durable hand-off:**

```java
@RestController
@RequestMapping("/events/v1")
public class EventIngestController {

    private final Publisher publisher;          // Pub/Sub or Kafka producer
    private final EventValidator validator;

    @PostMapping("/batch")
    public ResponseEntity<Ack> ingest(@RequestBody EventBatch batch,
                                      @AuthenticationPrincipal Account account) {
        List<CompletableFuture<String>> sends = new ArrayList<>();
        for (ClientEvent e : batch.events()) {
            if (!validator.wellFormed(e)) continue;          // drop garbage, never block the batch
            sends.add(publisher.publish(
                    "client-events",
                    e.playIdOrEventId(),                      // ordering key: one play's events together
                    Map.of("eventId", e.eventId(),            // Dataflow deduplicates on this attribute
                           "clientTs", e.clientTs().toString(),  // event time for windowing
                           "accountId", account.id(),
                           "receivedAt", Instant.now().toString()),
                    e.toBytes()));
        }
        // Acknowledge only once the bus has durably accepted every event.
        // If this times out, the client retries the whole batch, and the
        // duplicates are removed downstream by eventId.
        CompletableFuture.allOf(sends.toArray(CompletableFuture[]::new))
                .orTimeout(5, TimeUnit.SECONDS).join();
        return ResponseEntity.accepted().body(new Ack(batch.lastEventId()));
    }
}
```

**Step 3: streaming deduplication and sessionisation.** On Google Cloud, Dataflow's Pub/Sub source can deduplicate on a message attribute, which removes retries within its deduplication window:

```java
Pipeline p = Pipeline.create(options);

PCollection<ClientEvent> events = p
    .apply("ReadEvents", PubsubIO.readMessagesWithAttributes()
            .fromSubscription(options.getSubscription())
            .withIdAttribute("eventId")                // drops redelivered duplicates
            .withTimestampAttribute("clientTs"))       // EVENT time, not arrival time
    .apply("Parse", MapElements.via(new ParseClientEvent()));

events
    .apply("ByPlay", WithKeys.of((ClientEvent e) -> e.playId())
            .withKeyType(TypeDescriptors.strings()))
    .apply("Window", Window.<KV<String, ClientEvent>>into(
                FixedWindows.of(Duration.standardHours(1)))
            .withAllowedLateness(Duration.standardDays(30))   // offline uploads
            .triggering(AfterWatermark.pastEndOfWindow()
                    .withLateFirings(AfterProcessingTime.pastFirstElementInPane()
                            .plusDelayOf(Duration.standardMinutes(10))))
            .accumulatingFiredPanes())
    .apply("GroupPlay", GroupByKey.create())
    .apply("ToPlayRecord", ParDo.of(new BuildPlayRecord()))   // msPlayed, track, context, offline
    .apply("WriteHourly", BigQueryIO.<PlayRecord>write()
            .to(new HourlyPartitionByEventTime())
            .withFormatFunction(PlayRecord::toTableRow)
            .withWriteDisposition(BigQueryIO.Write.WriteDisposition.WRITE_APPEND));
```

**Event time, not arrival time, places a play in its period.** An offline play from the 28th that uploads on the 3rd belongs to the 28th. Allowed lateness keeps the window open for it; accumulating panes mean a late firing re-emits the whole play.

**Step 4: the authoritative count is a batch job that deduplicates again.** Streaming deduplication is best-effort (its window is bounded); **the royalty number is computed in batch from raw records with a key that makes double counting impossible:**

```sql
-- One row per play, taking the maximum progress reported for that playId.
-- A play counts as a stream only once and only at 30 seconds or more,
-- the threshold commonly cited for royalty-bearing streams.
WITH plays AS (
  SELECT
    play_id,
    ANY_VALUE(account_id)   AS account_id,
    ANY_VALUE(track_id)     AS track_id,
    ANY_VALUE(market)       AS market,
    MIN(event_ts)           AS started_at,
    MAX(ms_played)          AS ms_played
  FROM play_records
  WHERE DATE(event_ts) BETWEEN @period_start AND @period_end
  GROUP BY play_id
),
eligible AS (
  SELECT p.*
  FROM plays p
  LEFT JOIN fraud_verdicts f
    ON f.account_id = p.account_id AND f.period = @period
  WHERE p.ms_played >= 30000
    AND (f.verdict IS NULL OR f.verdict = 'CLEAN')
)
SELECT market, track_id, COUNT(*) AS streams
FROM eligible
GROUP BY market, track_id;
```

**`GROUP BY play_id` is the guarantee.** Whatever duplicates survived the streaming layer, each play contributes once. Rerunning the job on the same inputs gives the same output, which matters when an auditor asks how a number was produced.

**Step 5: fraud detection before the period closes.** Section 115.1's 9,000 accounts playing one track for 31 seconds each are statistically loud: plays clustered just over the threshold, accounts created together, the same small set of tracks, payment instruments or devices shared, no skips, no library activity, round-the-clock listening. A classifier runs over the period's plays and writes `fraud_verdicts`; streams from flagged accounts are excluded before royalties are computed. Spotify has publicly described detecting and removing artificial streams and has introduced policies aimed at making artificial streaming unprofitable, which is the economic half of the defence.

**Step 6: royalty calculation and period close.**

```
streamshare(rights holder, market) = their eligible streams / all eligible streams
payout = streamshare x royalty pool for that market and period
```

**The pro-rata model is why counting errors are not Spotify's problem alone.** A double-counted stream for one track reduces every other track's share of a fixed pool. Accuracy is a fairness obligation to every rights holder, which is why the pipeline deduplicates twice, uses event time, waits for late data, and keeps raw inputs immutable so any period can be recomputed.

### 115.5.8 Deep dive 3: personalisation computed offline, served in milliseconds

**The home screen in Section 115.1 failed because it computed recommendations at request time.** The fix is to move almost all of the computation to batch and keep only cheap, contextual ranking on the request path.

```
OFFLINE (hours to a week)
  play history (warehouse)
    -> collaborative filtering: factorise the user x track play matrix
       (implicit-feedback matrix factorisation) into user and track vectors
    -> content signals: audio features, text from playlists and the web
    -> track and artist embeddings
    -> per-user candidate sets: Discover Weekly, Daily Mixes, Release Radar,
       "because you listened to X" shelves
    -> written to a key-value store keyed by user_id

NEARLINE (minutes)
  recent plays and skips update short-term taste and "recently played"

ONLINE (milliseconds)
  home request -> fetch candidate shelves from KV + recent context
              -> rank shelves and items with a light model
              -> filter: availability in market, explicit setting, already heard
              -> return, with fallbacks at every step
```

**Discover Weekly is the canonical example.** Spotify engineers have described it publicly: a weekly batch job combining collaborative filtering over playlists and listening history with other signals, generating thirty tracks per user and writing them to a store from which the app reads them. **Serving Discover Weekly is a key lookup**, which is why it can be shown to hundreds of millions of users on Monday morning without a recommendation model in the request path.

**Nearest-neighbour search over embeddings** is how "similar tracks" and radio candidates are found. Spotify open-sourced Annoy, an approximate nearest-neighbour library built on random projection trees, and later Voyager, based on HNSW graphs. Both trade a little recall for orders of magnitude less latency than exact search over millions of vectors.

**Home serving, with a deadline and a fallback for every dependency:**

```java
@Service
public class HomeService {

    private static final Duration BUDGET = Duration.ofMillis(250);

    private final RecsStore recs;            // precomputed shelves (KV)
    private final RecentlyPlayed recent;     // nearline
    private final ShelfRanker ranker;        // light model, in-process
    private final HomeSnapshotCache snapshots;
    private final EditorialHome editorial;   // per-market, non-personalised
    private final Executor pool;

    public HomeResponse home(Account user, RequestContext ctx) {
        var shelvesF = supplyAsync(() -> recs.shelves(user.id()), pool)
                .completeOnTimeout(List.of(), 120, MILLISECONDS);
        var recentF  = supplyAsync(() -> recent.lastN(user.id(), 20), pool)
                .completeOnTimeout(List.of(), 80, MILLISECONDS);

        try {
            List<Shelf> shelves = shelvesF.get(BUDGET.toMillis(), MILLISECONDS);
            List<RecentItem> recentItems = recentF.getNow(List.of());

            if (shelves.isEmpty()) {
                // Recs store slow or missing: last good personalised home.
                return snapshots.get(user.id())
                        .map(h -> h.markDegraded())
                        .orElseGet(() -> editorial.forMarket(ctx.market()).markDegraded());
            }

            List<Shelf> ranked = ranker.rank(shelves, recentItems, ctx)   // in-process, ~ms
                    .stream()
                    .map(s -> s.filterAvailable(ctx.market(), user.explicitAllowed()))
                    .filter(s -> !s.isEmpty())
                    .toList();

            HomeResponse response = HomeResponse.of(recentItems, ranked);
            snapshots.putAsync(user.id(), response);
            return response;

        } catch (TimeoutException | ExecutionException | InterruptedException e) {
            // Never a spinner. Something is always better than nothing.
            return snapshots.get(user.id()).orElseGet(() -> editorial.forMarket(ctx.market()))
                    .markDegraded();
        }
    }
}
```

**Three levels of degradation** (Chapter 60's fallback pattern): fresh personalised home, last good personalised home, editorial home for the market. **The user always gets music to press play on**, which is the actual requirement Section 115.1's design forgot.

**Exploration matters as much as accuracy.** Spotify has published research on using contextual bandits on the home screen to balance showing what a user is known to like with exploring what they might like, because a recommender that only exploits converges on a narrow loop of the same artists.

### 115.5.9 Playlists: collaborative edits and celebrity playlists

**A playlist is an ordered list edited concurrently by its owner and, for collaborative playlists, by others,** from devices that may be offline. Two problems: concurrent edits, and enormous read skew on editorial playlists.

**Concurrent edits are resolved by rebasing operations, not by locking.** Each change states its base revision. If the playlist has moved on, the server transforms the incoming operations against the intervening ones (Chapter 126 covers operational transformation in depth):

```java
@Service
public class PlaylistService {

    private final PlaylistChangeRepository changes;
    private final PlaylistSnapshotRepository snapshots;

    @Transactional
    public ChangeResult apply(String playlistId, long baseRevision, List<Op> ops, String author) {
        long head = changes.headRevision(playlistId);

        List<Op> rebased = ops;
        if (baseRevision < head) {
            // Someone else edited since this client last synced. Transform
            // our ops against theirs: positions shift for their inserts and
            // removes; removing an item they already removed becomes a no-op.
            List<Op> concurrent = changes.opsBetween(playlistId, baseRevision, head);
            rebased = OpTransformer.transform(ops, concurrent);
        }

        long next = head + 1;
        // Conditional insert on (playlist_id, revision): if another writer took
        // 'next' first, this fails and the caller retries with the new head.
        if (!changes.insertIfAbsent(playlistId, next, author, rebased)) {
            throw new ConcurrentRevisionException(playlistId, next);
        }
        if (next % 50 == 0) snapshots.writeAsync(playlistId, next);   // bound replay cost
        return new ChangeResult(next, baseRevision);
    }
}
```

**Items are identified by stable item IDs, not by position or track URI,** because the same track can appear twice and positions shift under concurrent edits. Removing "item it-88a1" is unambiguous; removing "position 7" is not.

**Editorial playlists followed by tens of millions are a read-scaling problem.** They change a few times a week and are read constantly. Serve them as immutable snapshots keyed by `(playlist_id, revision)`, cached at the edge with long TTLs, with clients asking only "what is the current revision?" (Chapter 105's celebrity skew, solved with Chapter 34's versioned keys).

### 115.5.10 Search and Spotify Connect, briefly

**Search** is an inverted index over the catalogue, playlists, and podcasts, with prefix matching for type-ahead, typo tolerance, transliteration across scripts, and a ranking dominated by popularity and the user's own history. Two constraints are specific to music: **results must be filtered by market availability** (the same rights check as playback), and **the index must be updated at release time**, so a new album is findable at midnight. Chapter 120 covers search engine design in full.

**Spotify Connect** lets a phone control playback on a speaker or another device. Each device holds a persistent connection to the backend, and the cloud holds the authoritative player state (current track, position, queue, active device). A "play on speaker" command updates that state and pushes it to the target device, which then resolves and streams the audio itself from the CDN. **The controlling phone never carries the audio**, so control survives the phone leaving the network. This is Chapter 73's persistent connections used for state synchronisation rather than chat.

### 115.5.11 Scaling and failure handling

**Scaling each tier:**

```
AUDIO        multi-CDN with weighted steering by cost and performance;
             origin shield; request coalescing; pre-positioning for releases;
             client cache absorbs repeat plays
CATALOGUE    read replicas and per-region caches (Chapter 47, Chapter 33);
             writes only from ingestion
PLAYBACK     stateless resolve service, horizontally scaled (Chapter 23);
             rights and file lists cached per track
USER STATE   partitioned by user_id (Chapter 42); playlists by playlist_id
EVENTS       partitioned bus; autoscaling stream workers; hourly partitions
BATCH        elastic cluster capacity for nightly and weekly jobs
SERVING ML   precomputed KV lookups; light in-process ranking
```

**Failure handling:**

| Failure | Effect | Handling |
|---|---|---|
| One CDN degraded | Slow starts in some regions | Client fails over between CDN hostnames; steering shifts weight |
| Origin overloaded on a release | Edge misses fail | Pre-positioning, shield, coalescing; misses are rare by design |
| Playback resolve down | No new tracks start | Cached resolves and keys on device; queued next track already prefetched |
| Key service down | Cannot decrypt uncached files | Keys cached per device with expiry; offline keys unaffected |
| Event ingest down | Events not accepted | Device queue retains them; uploads later; no loss |
| Event bus duplicates | Duplicate events | Streaming dedupe by eventId; batch dedupe by playId |
| Late offline uploads | Plays outside their window | Event-time windows with allowed lateness; period closes after a grace interval |
| Fraud wave | Inflated counts | Classifier verdicts before period close; counts recomputable |
| Recs store slow | Home slow | Deadline; last good snapshot; editorial fallback |
| Recommendation batch job fails | Stale Discover Weekly | Serve last week's list; alert; rerun (outputs are idempotent overwrites) |
| Playlist write conflict | Concurrent revision | Conditional insert fails; client or server rebases and retries |
| Region outage | Users in region affected | Stateless tiers fail over (Chapter 48); audio still from CDN; user state replicated |

**The governing rule is that every non-playback failure degrades a feature, never playback.** Bulkheads (Chapter 60) separate the playback path's thread pools and dependencies from everything else, so a slow search cluster cannot starve the resolve service.

## 115.6 Architecture Diagram

```mermaid
graph LR
    subgraph Delivery["1. DELIVERY: milliseconds"]
        C[Client player] -->|resolve| PB[Playback resolve<br/>rights at URL issuance]
        C -->|keys| K[Key service]
        C -->|range GET| E[CDN edge<br/>coalescing]
        E --> SH[Origin shield] --> O[(Origin)]
        PRE[Release pre-positioner] -.->|warm before go-live| E
    end

    subgraph Accounting["2. ACCOUNTING: exact, late-tolerant"]
        Q[(Device event queue<br/>eventId, playId)] --> IN[Ingest: ack after durable]
        IN --> BUS[[Bus]] --> DF[Stream dedupe<br/>event-time windows]
        DF --> WH[(Warehouse<br/>hourly partitions)]
        WH --> FR[Fraud verdicts]
        WH --> RY[Royalty batch<br/>GROUP BY play_id]
        FR --> RY
    end

    subgraph Personal["3. PERSONALISATION: offline, served fast"]
        WH --> TR[Batch CF + embeddings]
        TR --> KV[(Per-user shelves)]
        H[Home service<br/>250 ms budget] --> KV
        H -.->|fallback| SN[(Last good home)]
        H -.->|fallback| ED[Editorial home]
    end
```

```
 1. DELIVERY (milliseconds)
    client --resolve--> [PLAYBACK RESOLVE]  rights + release time checked HERE
           --keys-----> [KEY SERVICE]
           --range GET-> [CDN EDGE] --miss--> [SHIELD] --miss--> [ORIGIN]
                            ^ coalescing        ^ one fetch per region
           [PRE-POSITIONER] warms scheduled releases hours before go-live

 2. ACCOUNTING (exact, tolerant of hours of delay)
    device queue (eventId, playId) -> ingest (ack only after bus accepts)
      -> bus -> streaming dedupe by eventId, event-time windows, 30-day lateness
      -> warehouse hourly partitions (immutable)
      -> fraud verdicts --+
      -> royalty batch ---+--> GROUP BY play_id, ms_played >= 30 s, clean only
                               -> streamshare x pool, per market, per period

 3. PERSONALISATION (computed offline, served in milliseconds)
    warehouse -> batch collaborative filtering + embeddings -> per-user shelves (KV)
    home request -> KV lookup + light ranking, 250 ms budget
                 -> fallback: last good home -> editorial home. Never a spinner.
```

## 115.7 Request Flow

```mermaid
sequenceDiagram
    participant U as Client
    participant G as Gateway
    participant P as Playback resolve
    participant K as Key service
    participant E as CDN edge
    participant I as Event ingest
    participant B as Event bus

    U->>G: GET /tracks/{id}/files?market=DE
    G->>P: resolve
    P->>P: rights for DE, available_from passed, tier allows 320
    P-->>U: files + signed URLs (2 CDNs) + keyId
    U->>K: POST /keys (keyId, deviceId)
    K-->>U: wrapped key (cached on device)
    U->>E: GET file, Range: bytes=0-262143
    E-->>U: 206 Partial Content (edge HIT, pre-positioned)
    Note over U: decoding starts after ~few hundred ms of audio
    U->>U: append PLAY_START(eventId, playId) to device queue
    U->>I: POST /events/batch
    I->>B: publish with eventId attribute
    B-->>I: acked
    I-->>U: 202 acceptedThrough
    Note over U: near end of track: resolve and prefetch NEXT track
    U->>U: append PLAY_END(playId, msPlayed=187340)
    U->>I: POST /events/batch (network drops the response)
    U->>I: retry same batch
    I->>B: publish again (duplicate)
    Note over B: streaming dedupe drops the duplicate by eventId,<br/>batch royalty job counts the play once by playId
```

1. **Resolve checks rights and release time,** and returns signed URLs for more than one CDN.
2. **The key is fetched once and cached,** so repeat plays and offline plays need no key call.
3. **The first byte comes from the edge,** pre-positioned for releases and coalesced on misses.
4. **Events are durable on the device before upload** and deleted only after acknowledgement.
5. **A lost acknowledgement causes a retry,** and duplicates are removed twice: by `eventId` in streaming, by `playId` in batch.
6. **The next track is prefetched,** so transitions are gapless and survive brief network loss.

## 115.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Ingestion and transcoding | Turn masters into files | Bad metadata or rights | Validation before publish; rights as data |
| Content-addressed files | Immutable audio objects | Overwrites break caches | New file ID per encode; never overwrite |
| Pre-positioner | Warms releases | Cold edges at go-live | Warm hours ahead, by forecast demand |
| CDN edge and shield | Serve bytes | Miss stampede | Coalescing, shield tier, multi-CDN |
| Playback resolve | Rights, files, URLs | Release leaks or unavailable tracks | Check `available_from` at issuance; relinking |
| Key service | Decryption keys | Outage blocks new plays | Device key cache; offline keys |
| Device event queue | Durable telemetry | Loss on app kill | Persist before upload; delete on ack |
| Event ingest | Accept batches | Ack before durability | Ack after bus confirms |
| Streaming dedupe | Remove retries | Bounded window | Batch dedupe by `playId` as the guarantee |
| Royalty batch | Authoritative counts | Double counting; fraud | `GROUP BY play_id`, 30 s threshold, verdicts |
| Recommendation batch | Candidate shelves | Job failure | Serve previous output; idempotent reruns |
| Home service | Assemble the screen | Slow dependencies | Deadlines; snapshot and editorial fallbacks |
| Playlist service | Revisioned edits | Concurrent changes | Base revision, rebase, conditional insert |
| Connect | Cross-device control | Stale player state | Cloud-authoritative state pushed to devices |

## 115.9 Production Example

**Spotify's own published engineering record supports most of this chapter.** The 2010 paper by Gunnar Kreitz and Fredrik Niemelä, *Spotify: Large Scale, Low Latency, P2P Music-on-Demand Streaming*, describes the original architecture of servers, peer-to-peer distribution, and aggressive client caching, and explains how low playback latency was achieved. Spotify later retired the peer-to-peer layer in favour of servers and CDNs.

**Spotify migrated its infrastructure to Google Cloud,** announced in 2016, and its engineering blog series on event delivery describes moving its event pipeline from a Kafka-based system to Cloud Pub/Sub with Dataflow, with events landing in hourly buckets in Cloud Storage for downstream batch processing. That is the shape of Section 115.5.7's ingestion layer. Spotify also built Scio, a Scala API for Apache Beam and Dataflow, and earlier Luigi, a batch workflow orchestrator, both open source.

**Personalisation has been described in talks and papers.** Discover Weekly's design (collaborative filtering, playlist co-occurrence signals, weekly batch generation, served from a store) was presented publicly by Spotify engineers. Annoy and Voyager are Spotify's open-source approximate nearest-neighbour libraries. Spotify research has published on contextual bandits for home screen personalisation and explanation.

**Operationally,** Spotify is known for Backstage, its open-source developer portal, built to manage thousands of services owned by autonomous teams, and its documentation for artists covers loudness normalisation targets and how streams are counted. Its public statements on artificial streaming describe detection and policy measures rather than mechanisms, so Section 115.5.7's fraud design is a general one.

## 115.10 Advantages

- **Audio is immutable and content-addressed,** so caching is trivially correct and cheap at every layer.
- **Pre-positioning turns a release-night stampede into edge hits.**
- **Release time is a metadata check at URL issuance,** costing nothing at the edge.
- **The client cache makes repeat plays free** and survives poor networks.
- **Device-side durable queues plus server dedupe** give at-least-once delivery and exactly-once counting.
- **Batch royalty counts are reproducible and auditable.**
- **Precomputed recommendations make personalised screens a key lookup.**
- **Playback is isolated from every non-playback dependency.**

## 115.11 Limitations

- **Pre-positioning needs demand forecasts;** a surprise viral hit still starts cold.
- **Multi-CDN adds steering and cost-management complexity.**
- **Royalty numbers are final only after the period closes,** so artist dashboards show provisional counts.
- **Fraud detection is probabilistic,** and adversaries adapt.
- **Batch recommendations are stale by design;** a taste change shows up in days, not seconds.
- **Per-market rights make the catalogue genuinely complex,** and relinking is imperfect.
- **DRM and offline keys add client complexity** and periodic online requirements.

## 115.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| CDN plus client cache | Terabits served near the user | CDN spend; cache management | Origin cannot serve the load |
| Peer-to-peer (historical) | Lower server bandwidth | Complexity; no mobile peers; less control | (Spotify removed it as CDNs got cheaper) |
| Content-addressed files | No invalidation, infinite TTL | New ID on every re-encode | Stale or mixed audio in caches |
| Pre-positioning releases | No cold-start stampede | Bandwidth spent warming unplayed files | Origin melts at midnight |
| Rights at URL issuance | Release control at zero edge cost | Signed URL expiry management | Leaks before release, or edge logic |
| Device durable queue | No event loss offline | Duplicates and late data | Lost plays and lost royalties |
| Batch royalty computation | Exact, reproducible | Hours to days of delay | Fast but unauditable numbers |
| Offline recommendations | Millisecond serving at scale | Staleness | Request-time models that time out |
| Fallback homes | Always shows music | Sometimes less personal | Spinners at peak |
| Rebased playlist ops | Concurrent offline edits | Transformation logic | Lost edits or locking |

**The central trade:** each subsystem picks the opposite end of the latency and correctness spectrum from its neighbours. **Delivery gives up nothing on latency and accepts eventual everything; accounting gives up latency entirely to be exact; personalisation gives up freshness to be fast.** The design works because those choices are made separately rather than once for the whole system.

## 115.13 Common Mistakes

- **Letting a scheduled release hit cold caches,** with no pre-positioning, shield, or coalescing.
- **Enforcing release time by withholding files** instead of withholding URLs.
- **Mutable audio objects,** so re-encodes need cache invalidation.
- **Uploading events without a device-generated ID,** making deduplication impossible.
- **Acknowledging events before the bus accepts them,** losing plays on a crash.
- **Counting by processing time,** so offline plays land in the wrong period.
- **Relying on streaming dedupe alone** for money, when its window is bounded.
- **Computing royalties before fraud verdicts.**
- **Calling a recommendation model synchronously** on the home path without a deadline.
- **No fallback home,** so personalisation failure becomes a blank screen.
- **Identifying playlist items by position,** so concurrent edits remove the wrong track.
- **Sharing thread pools between playback and everything else.**

## 115.14 Interview Questions

1. Estimate peak audio bandwidth for 30 million concurrent listeners. What does it imply about the origin?
2. A huge album goes live at midnight. Walk through what happens at the CDN, and how you prevent the stampede.
3. How do you enforce release times and regional rights without per-request logic at the edge?
4. Why are audio files content-addressed, and what does that buy you?
5. How does the client achieve fast start and gapless playback?
6. How do you count plays exactly once when phones retry and upload offline plays days later?
7. Why is double counting a fairness problem under a pro-rata royalty model?
8. Where would you deduplicate, and why twice?
9. How do you detect artificial streaming?
10. Why is Discover Weekly a key lookup at serving time?
11. Design the home screen so it never shows a spinner.
12. How do collaborative playlists handle concurrent offline edits?
13. Why did Spotify move away from peer-to-peer delivery?

## 115.15 Production Best Practices

- **Make audio immutable and content-addressed;** cache it with effectively infinite TTL.
- **Pre-position scheduled releases** at edges, scaled by forecast demand.
- **Run an origin shield and request coalescing** for everything that still misses.
- **Enforce availability when issuing signed URLs,** not at the edge or by withholding files.
- **Return multiple encodings and multiple CDNs** so the client adapts and fails over alone.
- **Prefetch the next track** and keep a bounded encrypted local cache.
- **Persist events on the device before upload** with an `eventId` and a `playId`.
- **Acknowledge only after durable hand-off** to the bus.
- **Window by event time** with allowed lateness that covers offline uploads.
- **Compute money in batch with an idempotent key** (`GROUP BY play_id`), after fraud verdicts.
- **Keep raw events immutable** so any period can be recomputed and audited.
- **Precompute recommendations** and keep request-time work to light ranking.
- **Give every home dependency a deadline and a fallback.**
- **Bulkhead the playback path** from every other feature.

## 115.16 Summary

Section 115.1's service failed three ways in one week, and the failures had nothing in common except the app. Release night was a caching failure: millions of listeners requested files no edge had seen, every edge missed at once, and the origin collapsed under tens of thousands of simultaneous fetches. The royalty statement was an accounting failure: retried uploads double-counted plays and a bot farm inflated one track, and under a pro-rata pool that money came out of every other artist's pocket. And the evening home screen was a computation failure: a recommendation model in the request path timed out for a fifth of users.

**Delivery is solved by treating audio as immutable bytes that live at the edge.** Files are transcoded, normalised, encrypted, and named by their content hash, so they cache forever and never need invalidating. Scheduled releases are pushed to edges before go-live, and release time and regional rights are enforced when the playback service issues signed URLs, so the bytes can be in place before anyone may ask for them. Shields and request coalescing handle the misses that remain, and the client does the rest: range requests for a fast start, adaptive bitrate, a local cache that makes repeat plays free, and prefetching of the next track for gapless playback.

**Accounting is solved by giving up latency to be exact.** Every play gets an ID on the device, events are durable before upload and deleted only after acknowledgement, and ingestion acknowledges only after the bus has them. Duplicates are removed twice: by event ID in the streaming layer, and by play ID in the batch job that produces the authoritative count, which windows by event time so offline plays land in the right period, applies the thirty-second threshold, excludes accounts flagged as fraudulent, and is reproducible from immutable inputs.

**Personalisation is solved by moving computation offline.** Collaborative filtering and embeddings run in batch over the play history and write per-user shelves to a key-value store, so Discover Weekly is a lookup and the home screen is a fetch plus light ranking under a strict deadline, falling back to the last good home and then to an editorial home. **The lesson that generalises: one product can need three opposite consistency and latency models, and the architecture should give each subsystem its own rather than forcing one compromise on all of them.**

## 115.17 Quick Revision Notes

- **Three systems:** delivery (milliseconds), accounting (exact, late-tolerant), personalisation (offline, served fast).
- **~5 Tbps at peak** for ~30M concurrent listeners at 160 kbps: CDN only.
- **Audio files are immutable and content-addressed.** Infinite TTL, no invalidation.
- **Pre-position releases** hours before go-live. **Shield + coalescing** for misses.
- **Release time and rights are enforced at signed-URL issuance.**
- **Client:** range GET first chunk, adaptive bitrate, encrypted LRU cache, prefetch next track, multi-CDN failover.
- **Events:** device-side durable queue, `eventId` per event, `playId` per play, ack after bus durability.
- **Dedupe twice:** streaming by `eventId`, batch by `playId` (the guarantee).
- **Event time windows** with allowed lateness for offline plays.
- **Stream = play with 30 s or more, from a clean account.** Pro-rata: errors move money between artists.
- **Recommendations precomputed in batch** (CF, embeddings, ANN via Annoy/Voyager) into a KV store.
- **Home: 250 ms budget,** fallback to last good home, then editorial. Never a spinner.
- **Playlists:** revisioned change log, base revision, rebase, stable item IDs, snapshot editorial playlists.
- **Playback is bulkheaded** from every other feature.

## 115.18 Mini Quiz

1. Why does a new release overwhelm the origin when steady-state traffic does not?
2. Why enforce release time at URL issuance rather than by uploading files at midnight?
3. A phone retries an event batch three times. How many streams are counted?
4. An offline listener uploads plays nine days late. How are they handled?
5. Why does a double-counted stream hurt other artists?
6. Why not run the recommendation model on every home request?
7. Two collaborators remove and insert tracks offline at the same time. What happens?

**Answers**

1. In steady state, popular tracks are already cached at every edge and the long tail misses at a rate the origin can absorb, so the origin sees only a trickle. A new release has never been requested, so every edge misses on it at once, for every track and every encoding, at exactly the scheduled moment. Without request coalescing, each edge also sends one upstream fetch per concurrent client, and without a shield each of hundreds of edges goes to the origin independently. The result is tens of thousands of simultaneous origin requests for a handful of files, which is why the fixes are pre-positioning, coalescing, and a shield tier, all of which turn many misses into one fetch.

2. Because uploading files at the release moment guarantees cold caches at exactly the moment of peak demand, which is the failure in Section 115.1. If files are uploaded and pushed to edges days or hours ahead, the only remaining question is who may access them and when, which the playback resolve service answers by issuing signed, expiring URLs only after `available_from` for the listener's market. The edge needs no knowledge of release schedules or rights; it simply serves any request with a valid signature. Because the files are encrypted and URLs cannot be forged, having them on the edge early leaks nothing.

3. One. All three uploads carry the same event IDs, so the streaming layer's deduplication on the `eventId` attribute drops the redeliveries that fall inside its window. Any duplicate that slips through, for example because a retry arrived after that window, is removed in the batch royalty job, which groups by `play_id` and takes the maximum progress reported for that play. A play is then counted as one stream if its maximum `ms_played` is at least thirty seconds and the account is not flagged. The retries were correct behaviour; correctness comes from the identifiers that let the server recognise them.

4. They carry their original client timestamps and an offline flag, and the pipeline windows by event time rather than arrival time, so the plays are assigned to the day and period in which they happened. The streaming windows allow lateness of thirty days, so a late firing re-emits the updated play records into the correct hourly partition. If the royalty period for those days has not yet closed, they are included in the batch count. If it has closed, they are handled by the period policy, typically carried into an adjustment, and because raw events are immutable the effect is reproducible and auditable.

5. Under a pro-rata model, the royalty pool for a market and period is fixed, and each rights holder receives their share of all eligible streams multiplied by that pool. Adding a fake or duplicate stream to one track raises that track's share and therefore lowers every other track's share by a small amount. The total paid does not change; the money moves from honest rights holders to whoever was overcounted. That is why counting accuracy and fraud exclusion are fairness obligations to the whole catalogue, not just internal metrics hygiene.

6. Because recommendation quality comes from computation over the full play history, which takes far longer than a request budget, and running even a moderately heavy model per request at hundreds of thousands of requests per second is expensive and has a long latency tail. Section 115.1 shows the outcome: a 1.8-second p99 in the request path timed out a fifth of home loads at peak. Precomputing per-user shelves in batch turns the expensive part into a key lookup, leaving only light contextual ranking on the request path, and the slight staleness costs almost nothing because taste changes over days, not milliseconds.

7. Each client sends its operations with the revision it last saw. The first change to arrive is applied as the next revision. The second arrives with an older base revision, so the server fetches the operations committed in between and transforms the incoming ones against them: insert positions shift to account for the other client's inserts and removals, and removing an item that was already removed becomes a no-op. Because items are identified by stable item IDs rather than positions, a removal always targets the intended entry even though positions moved. The revision is written with a conditional insert, so if two writers race for the same revision number one fails and retries against the new head.

## 115.19 Hands-on Exercise

**Part 1: size it.** For 25 million concurrent listeners with a bitrate mix of 20 percent 96 kbps, 60 percent 160 kbps, and 20 percent 320 kbps, compute peak egress. Then estimate the edge cache needed to hold the top one million tracks in the default encoding.

**Part 2: reproduce the stampede.** Put Nginx in front of a slow origin (add 200 ms latency), fire 2,000 concurrent requests for one uncached file, and count origin hits. Enable `proxy_cache_lock` and compare.

**Part 3: pre-position and gate by URL.** Build a resolve endpoint in Spring Boot that issues HMAC-signed URLs only after `available_from`, verify signatures at the proxy, and warm the cache before go-live. Confirm the first post-release request is a hit.

**Part 4: durable client events.** Write a client that appends events to SQLite, uploads batches, and deletes only acknowledged events. Kill it mid-upload and drop acknowledgements at random; confirm no event is lost.

**Part 5: count exactly.** Generate a day of synthetic plays with 3 percent duplicate uploads and 5 percent offline plays arriving up to ten days late. Implement the batch query grouping by `play_id` with event-time partitions, and confirm counts match ground truth exactly.

**Part 6: detect fraud.** Inject 1,000 bot accounts that loop a single track for 31 seconds. Build simple features (play length distribution, skip rate, account age, track diversity) and a rule or model that flags them. Measure precision and recall.

**Part 7: offline recommendations.** Train implicit matrix factorisation on a public listening dataset, build an approximate nearest-neighbour index over track vectors with Annoy or Voyager, write per-user lists to Redis, and serve them from a home endpoint with a 250 ms deadline and fallbacks.

**Part 8: collaborative playlists.** Implement revisioned playlist changes with rebasing. Simulate two clients making concurrent inserts and removals from the same base revision and verify both intents are preserved.

## 115.20 Further Reading

- Kreitz and Niemelä, *Spotify: Large Scale, Low Latency, P2P Music-on-Demand Streaming* (IEEE P2P 2010).
- Spotify Engineering blog: the "Spotify's Event Delivery" series on moving event delivery to Google Cloud Pub/Sub and Dataflow, and posts on the Google Cloud migration.
- Hu, Koren, Volinsky, *Collaborative Filtering for Implicit Feedback Datasets* (2008), the foundation of implicit-feedback matrix factorisation.
- Talks by Spotify engineers on Discover Weekly and the recommendation stack; Spotify Research publications on bandits for home personalisation.
- The Annoy and Voyager repositories, for approximate nearest-neighbour search.
- Akidau et al., *The Dataflow Model* (VLDB 2015), and *Streaming Systems*, for event time, watermarks, and allowed lateness.
- Spotify for Artists documentation on loudness normalisation and stream counting; the Spotify Web API documentation on track relinking.
- Chapter 32 for CDNs, Chapter 33 and Chapter 34 for caching and versioned keys, Chapter 20 for idempotency, Chapter 53 and Chapter 55 for event buses, Chapter 60 for fallbacks and bulkheads, Chapter 79 for bandwidth estimation, Chapter 106 and Chapter 108 for video delivery, and Chapter 126 for operational transformation.

---

**Next chapter: Chapter 116, Airbnb.** A two-sided marketplace where the hard problems are inventory and money: searching millions of listings by place, dates, and price, guaranteeing that two guests never book the same night, and moving payments across currencies without ever charging anyone twice.
