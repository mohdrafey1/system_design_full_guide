# Chapter 106: YouTube

## 106.1 Problem Statement

A video platform for education creators receives 3 million uploads a month. Its first architecture is a Spring Boot monolith: the browser POSTs the video file to the application server, the server writes it to disk, and a background worker transcodes it into six resolutions, one after the other, with FFmpeg. A `videos` row in PostgreSQL holds the title, status, and a `views` column.

Three things go wrong in the same quarter.

**Uploads fail.** A teacher uploads a 4 GB lecture recorded in 4K over home broadband at 20 Mbps. That is 27 minutes of upload, as a single HTTP request. Any blip in those 27 minutes, a Wi-Fi handover or a laptop lid closing, fails the request and the upload starts again from zero. **31 percent of uploads over 1 GB never complete.** Meanwhile 400 concurrent uploads hold 400 application threads for half an hour each, and the API's thread pool exhausts every weekday evening.

**Processing is slow.** One worker transcodes one video, sequentially, rendition by rendition. A two-hour 4K lecture takes **nine hours** to become watchable. On Monday mornings, when teachers upload the week's material, the queue reaches a **14-hour backlog**, and a lecture uploaded for a 9 AM class is ready at 11 PM.

**And then a video goes viral.** A chemistry demonstration is shared widely and reaches **40,000 plays per second.** Every play runs `UPDATE videos SET views = views + 1 WHERE id = ?`. Every one of those updates contends for the same row lock. The shard's primary pins at 100 percent CPU, and every other video on that shard can no longer update its metadata: titles cannot be edited, new uploads assigned to the shard hang in `PROCESSING`. A counter on one video took out a slice of the platform. **And a third of the "views" turn out to be a bot farm** reloading the page.

**A video platform is three systems wearing one name: an ingestion system that must never lose a creator's bytes, a batch compute system that turns one file into dozens, and a delivery system serving more traffic than any origin could. Each needs its own design, and the small metadata that ties them together must never sit on the path of the bytes.**

## 106.2 Why This Problem Exists

**Video files are enormous relative to everything else.** A single upload is gigabytes, while the metadata describing it is a couple of kilobytes. Any design that moves bytes through the same servers, connections, or databases as metadata lets the bytes crowd out everything else.

**Networks are unreliable over long durations.** The probability that a connection survives unbroken falls with every minute it is open. A 30-minute upload over consumer broadband or mobile data should be expected to break, so an upload protocol that cannot resume is a protocol that loses work.

**Transcoding is expensive and embarrassingly parallel,** and the naive implementation uses none of the parallelism. A video is a sequence of independently decodable groups of frames; a resolution ladder is a set of independent outputs. Processing them serially on one machine leaves almost all of the available speedup unused.

**Popularity is a power law, and it is unknown at upload time.** Most videos are watched a handful of times; a tiny fraction are watched millions of times. You cannot know which at upload, so you cannot know how much to spend encoding, storing, or caching each one, and the design must adapt after the fact.

**Counters on popular items are hot keys.** One row receiving tens of thousands of writes per second is a contention problem no database solves by being faster. Chapter 9's hot-key arithmetic applies: the average is small, the maximum is unbounded.

**And counts have value, so they attract fraud.** A view count drives ranking, recommendations, and creator revenue, which means someone will try to inflate it. A counter that counts every request is a counter that counts bots.

## 106.3 Real World Analogy

A publishing house that receives manuscripts from anyone in the world.

**Receiving manuscripts (upload).** Authors post their manuscripts in numbered envelopes, one chapter per envelope, to a warehouse rather than to the editor's desk. If envelope 7 is lost, the author resends envelope 7, not the whole book. The editor never handles paper; they receive a note saying "manuscript 4471 is complete in bay 12".

**Typesetting (transcoding).** Each manuscript must be produced as a hardback, a paperback, a large-print edition, an audiobook, and an e-book. One typesetter doing all five editions of a 600-page book, page by page, takes weeks. The publishing house splits the book into chapters, gives each chapter to a different typesetter for each edition, and binds the results. **The same work, done by fifty people at once, finishes in a day.**

**Print runs (storage and encoding effort).** Nobody knows which book will be a bestseller. A new book gets a modest run in standard editions. When it starts selling, the publisher orders the premium editions and a large print run. Spending premium effort on every book would bankrupt the house.

**Bookshops (delivery).** Books are not posted from the warehouse to each reader. They are stocked in bookshops near readers, popular books in every shop, obscure ones only in a regional distribution centre that shops order from.

**The bestseller list (view counting).** Every shop reports sales in a nightly batch, not by phoning head office each time a book is sold. The list is a few hours behind and nobody minds. And the auditors discard sales where one buyer bought four thousand copies.

## 106.4 Simple Explanation

**YouTube accepts video uploads, converts each one into many formats and resolutions, stores them, and streams them to viewers worldwide, along with metadata, counts, comments, search, and recommendations.**

**Three paths, each with a different shape:**

```
UPLOAD PATH      creator -> resumable chunks -> object storage
                 write-heavy, bytes-heavy, must never lose data
                 latency: minutes are fine, failure is not

PROCESSING PATH  original -> split -> encode in parallel -> package -> publish
                 compute-heavy, batch, retryable
                 latency: minutes, and "watchable soon" beats "perfect later"

WATCH PATH       viewer -> metadata API -> manifest -> segments from a CDN
                 read-heavy, bandwidth-heavy, latency-critical
                 latency: playback starts in under two seconds
```

**The metadata service is the thin control plane in the middle:** small rows describing videos, channels, renditions, and status. It never carries video bytes.

| Concern | The naive design | The design that works |
|---|---|---|
| Upload | One HTTP request through the app server | Resumable chunks, straight to object storage |
| Transcoding | One machine, one video, sequential | Split into segments, encode all segments and renditions in parallel |
| Encoding effort | Same for every video | Cheap encodes first, expensive codecs when a video proves popular |
| Delivery | Origin servers | CDN and caches inside ISPs, adaptive bitrate (Chapter 108) |
| View count | `UPDATE ... + 1` per play | Events to a log, validated, aggregated, written in batches |

## 106.5 Technical Deep Dive

### 106.5.1 Requirements

**Functional:**

- Creators upload videos of up to 12 hours or 256 GB, from browsers and mobile apps, with resume after interruption.
- Uploaded videos are processed into multiple resolutions and codecs, with thumbnails, and become watchable.
- Viewers watch videos with adaptive quality on any device and network.
- Videos have titles, descriptions, visibility (public, unlisted, private), and channels.
- Views, likes, and comments are recorded and displayed.
- Viewers can search and receive recommendations (designed in outline here; Chapter 120 covers search).

**Non-functional:**

| Requirement | Target | Why |
|---|---|---|
| Upload durability | No acknowledged chunk ever lost | Creators may not keep the original |
| Time to watchable | p95 under 10 minutes for a 10-minute 1080p video | Creators publish to an audience waiting now |
| Playback start | p95 under 2 seconds | Viewers abandon slow starts |
| Rebuffering | Under 1% of watch time | The dominant quality-of-experience metric |
| Watch path availability | 99.99% | Playback is the product |
| Upload path availability | 99.9% | Resumable clients tolerate short outages |
| View counts | Eventually accurate, minutes of lag acceptable, fraud filtered | Revenue depends on them; real-time precision does not matter |

### 106.5.2 Back of the envelope estimates

YouTube has stated publicly that more than 500 hours of video are uploaded every minute and, in 2017, that viewers watch over a billion hours a day. Those two published figures are the inputs; everything derived below uses this chapter's own assumptions, not YouTube's internal numbers.

**Uploads:**

```
500 hours/minute x 1,440 minutes/day     = 720,000 hours of video per day
average length 10 minutes                 = ~4.3M uploads/day = ~50/s average
original at ~8 Mbps (1080p source)        = 3.6 GB per hour
720,000 h x 3.6 GB                        = ~2.6 PB/day of originals
```

**Renditions:**

```
H.264 ladder:  1080p 5.0 + 720p 2.5 + 480p 1.2 + 360p 0.7 + 240p 0.4 + 144p 0.15
             = ~10 Mbps total = ~4.5 GB per source hour
VP9 ladder:    roughly 30% smaller for similar quality = ~3.2 GB per source hour
Both:          ~7.7 GB per source hour x 720,000 h = ~5.5 PB/day

Total new storage: ~8 PB/day before replication, ~3 EB/year
```

**Transcoding compute:**

```
Assume a full H.264 ladder costs ~6 CPU-hours per source hour (software encode)
720,000 h x 6 = ~4.3M CPU-hours/day = ~180,000 cores, continuously
A newer codec (VP9, AV1) costs several times more per output.
```

**Watch traffic:**

```
1 billion hours/day x 3,600 s x 3 Mbps average delivered bitrate
  = 1.08 x 10^19 bits/day / 86,400 s = ~125 Tbps average, ~250 Tbps peak

Average view ~6 minutes  -> ~10B views/day -> ~116,000 view events/s average
A single viral video:      tens of thousands of plays per second
```

**Metadata:**

```
~2 KB per video row x 4.3M/day = ~8.6 GB/day = ~3 TB/year
```

**Four findings, and each one shapes the design:**

1. **Storage is the dominant cost,** at exabytes per year. Long-tail videos must live on cheap, erasure-coded, colder storage, and it is worth asking whether every rendition of every video needs to exist at all.
2. **Encoding compute is enormous,** which is why spending premium encoding effort on every upload is unaffordable and why YouTube built custom video transcoding hardware (Section 106.9).
3. **Egress is hundreds of terabits per second.** No origin can serve that; delivery is a CDN and ISP-embedded cache problem (Chapter 32, Chapter 108).
4. **Metadata is tiny.** Three terabytes a year fits a sharded relational database comfortably, so it should be kept relational, transactional, and far away from the bytes.

### 106.5.3 API design

**Upload is a session, not a request.** The client creates a session, uploads parts directly to object storage using pre-signed URLs, and completes the session. The API servers never touch the bytes.

```http
POST /v1/uploads
Content-Type: application/json

{ "fileName": "lecture-07.mp4", "sizeBytes": 4294967296,
  "sha256": "9b2c...e41a", "title": "Organic Chemistry, Lecture 7",
  "visibility": "PRIVATE" }

201 Created
{ "uploadId": "up_7Fq2", "videoId": "v_kX93pLr2Qe1",
  "partSizeBytes": 16777216, "partCount": 256,
  "expiresAt": "2026-12-10T19:00:00Z" }
```

```http
POST /v1/uploads/up_7Fq2/parts:sign
{ "partNumbers": [1, 2, 3, 4, 5, 6, 7, 8] }

200 OK
{ "parts": [ { "partNumber": 1, "url": "https://storage.example.com/...&partNumber=1&X-Amz-Signature=..." },
             ... ] }
```

```http
GET /v1/uploads/up_7Fq2            resume: which parts does the server already have?
200 OK
{ "receivedParts": [1, 2, 3, 4, 5, 6, 7, 9], "status": "UPLOADING" }

POST /v1/uploads/up_7Fq2:complete  all parts present, verify, hand to processing
202 Accepted
{ "videoId": "v_kX93pLr2Qe1", "status": "PROCESSING" }
```

**Watch path:**

```http
GET /v1/videos/v_kX93pLr2Qe1
200 OK
{ "videoId": "v_kX93pLr2Qe1", "title": "Organic Chemistry, Lecture 7",
  "channel": { "id": "ch_221", "name": "Dr. Rao" },
  "durationSeconds": 3712, "viewCount": 18240, "likeCount": 1022,
  "manifests": {
     "hls":  "https://cdn.example.com/v/kX93pLr2Qe1/master.m3u8?exp=1764800000&sig=...",
     "dash": "https://cdn.example.com/v/kX93pLr2Qe1/manifest.mpd?exp=1764800000&sig=..." },
  "thumbnails": { "default": "https://i.example.com/kX93pLr2Qe1/hq.jpg" } }

POST /v1/events/playback              batched heartbeats from the player
{ "sessionId": "ps_88a1", "videoId": "v_kX93pLr2Qe1",
  "events": [ { "type": "START", "t": 0 }, { "type": "HEARTBEAT", "t": 30, "rendition": "720p" } ] }
204 No Content
```

**The important decisions in those contracts:** the upload's part size and count are chosen by the server, so it can tune them; `202 Accepted` on completion tells the client processing is asynchronous; the manifest URLs are signed and expiring, so private and unlisted videos cannot be hot-linked indefinitely; and views are not a "view" endpoint at all but a stream of playback events, which is what makes validation possible (Section 106.5.9).

### 106.5.4 Data model

| Data | Access pattern | Store |
|---|---|---|
| Video metadata, channels, status | Read by ID constantly, updated rarely, transactional | Sharded MySQL (Vitess) by `video_id`, heavily cached |
| Upload sessions | Created, updated per part, completed | Same relational store, short-lived rows |
| Original files | Written once, read by the pipeline a few times | Object storage, then cold tier |
| Renditions and segments | Written once, read by CDNs on miss | Object storage, tiered by popularity |
| Transcoding jobs and tasks | DAG state, idempotent transitions | Relational, sharded by `video_id` |
| Playback events | Append-only, enormous volume | Kafka, then a data warehouse |
| Counters (views, likes) | Hot increments, cached reads | Aggregated in a stream processor, stored in a counter table, cached |
| Comments | By video, newest or top first, high write on hot videos | Wide-column (Bigtable or Cassandra style), by `video_id` |

```sql
CREATE TABLE videos (
    video_id       CHAR(11)     PRIMARY KEY,      -- random, URL-safe, not sequential
    channel_id     BIGINT       NOT NULL,
    title          VARCHAR(100) NOT NULL,
    description    TEXT,
    visibility     ENUM('PUBLIC','UNLISTED','PRIVATE') NOT NULL,
    status         ENUM('UPLOADING','PROCESSING','READY','FAILED','REMOVED') NOT NULL,
    duration_ms    INT,
    original_key   VARCHAR(255),                  -- object storage key, never the bytes
    created_at     DATETIME(3)  NOT NULL,
    published_at   DATETIME(3),
    INDEX idx_channel_published (channel_id, published_at)
);

CREATE TABLE renditions (
    video_id     CHAR(11)    NOT NULL,
    codec        ENUM('H264','VP9','AV1') NOT NULL,
    height       SMALLINT    NOT NULL,
    bitrate_kbps INT         NOT NULL,
    storage_tier ENUM('HOT','WARM','COLD') NOT NULL,
    path_prefix  VARCHAR(255) NOT NULL,           -- segments live under this prefix
    PRIMARY KEY (video_id, codec, height)
);

-- Counters are NOT a column on videos. They are a separate table written
-- in aggregated batches, so a viral video never contends on the metadata row.
CREATE TABLE video_counters (
    video_id    CHAR(11) PRIMARY KEY,
    view_count  BIGINT   NOT NULL DEFAULT 0,     -- 64-bit, see Section 106.9
    like_count  BIGINT   NOT NULL DEFAULT 0,
    updated_at  DATETIME(3) NOT NULL
);
```

**Three choices worth defending.** Video IDs are random rather than sequential, so they cannot be enumerated to discover unlisted videos and they spread evenly across shards (Chapter 42). Counters live in their own table, so Section 106.1's lock contention cannot touch the metadata row. And the database holds object storage keys, never bytes, so its size tracks the number of videos, not their length.

**Object storage layout:**

```
originals/{video_id}/source.mp4                     cold after processing
renditions/{video_id}/h264/1080p/init.mp4
renditions/{video_id}/h264/1080p/seg_00001.m4s ... seg_01856.m4s
renditions/{video_id}/vp9/720p/...
renditions/{video_id}/audio/aac_128k/...
manifests/{video_id}/master.m3u8, manifest.mpd
thumbnails/{video_id}/hq.jpg, sprite_00.jpg
```

### 106.5.5 High level design

```
                  +-------------------- control plane ---------------------+
creator --(1)---> | Upload API  -> upload sessions (MySQL)                  |
   |              | Metadata API -> videos, renditions, counters (Vitess)   |
   |              +---------------------------------------------------------+
   +--(2) parts--> object storage (originals)         (bytes never touch the API)
                         |
                  (3) upload.completed -> Kafka
                         |
                  Processing orchestrator -> task queue -> encoder fleet
                         |                                     |
                         +------------ renditions ------------>+ object storage
                         |
                  (4) video.ready -> Kafka -> search indexer, notifications, recommender

viewer --(5)--> Metadata API (cached) -> signed manifest URLs
       --(6)--> CDN / ISP caches -> origin shield -> object storage
       --(7)--> playback events -> Kafka -> validation -> counters, analytics
```

**The bytes take the short path and the decisions take the central one.** Uploads go from the client straight into object storage; segments go from storage through caches to the viewer. The API servers handle only small requests: create a session, sign some URLs, return metadata.

### 106.5.6 Deep dive one: resumable upload

**Upload in parts, straight to storage, and let the client resume from the parts the server has.** S3's multipart upload, Google Cloud Storage's resumable uploads, and the open tus protocol all implement this shape.

```java
@RestController
@RequestMapping("/v1/uploads")
@RequiredArgsConstructor
public class UploadController {

    private static final long PART_SIZE = 16L * 1024 * 1024;     // 16 MiB
    private static final Duration URL_TTL = Duration.ofHours(1);

    private final S3Client s3;
    private final S3Presigner presigner;
    private final UploadSessionRepository sessions;
    private final VideoRepository videos;
    private final KafkaTemplate<String, UploadCompleted> kafka;

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    @Transactional
    public CreateUploadResponse create(@AuthenticationPrincipal Creator creator,
                                       @Valid @RequestBody CreateUploadRequest req) {
        String videoId = VideoIds.random();                      // 11 URL-safe chars
        String key = "originals/" + videoId + "/source";

        String s3UploadId = s3.createMultipartUpload(b -> b
                .bucket(Buckets.ORIGINALS).key(key)).uploadId();

        int partCount = (int) Math.ceilDiv(req.sizeBytes(), PART_SIZE);
        videos.insertUploading(videoId, creator.channelId(), req.title(), req.visibility(), key);
        UploadSession s = sessions.save(UploadSession.start(
                videoId, s3UploadId, key, req.sizeBytes(), partCount, req.sha256()));

        return new CreateUploadResponse(s.id(), videoId, PART_SIZE, partCount, s.expiresAt());
    }

    @PostMapping("/{uploadId}/parts:sign")
    public SignedParts sign(@PathVariable String uploadId, @RequestBody SignPartsRequest req) {
        UploadSession s = sessions.findActive(uploadId).orElseThrow(NotFoundException::new);
        List<SignedPart> parts = req.partNumbers().stream()
                .filter(n -> n >= 1 && n <= s.partCount())
                .map(n -> new SignedPart(n, presigner.presignUploadPart(p -> p
                        .signatureDuration(URL_TTL)
                        .uploadPartRequest(u -> u.bucket(Buckets.ORIGINALS)
                                .key(s.objectKey()).uploadId(s.s3UploadId()).partNumber(n)))
                        .url().toString()))
                .toList();
        return new SignedParts(parts);
    }

    // Resume: the storage service is the source of truth for which parts arrived.
    @GetMapping("/{uploadId}")
    public UploadStatus status(@PathVariable String uploadId) {
        UploadSession s = sessions.findActive(uploadId).orElseThrow(NotFoundException::new);
        List<Integer> received = s3.listPartsPaginator(b -> b
                        .bucket(Buckets.ORIGINALS).key(s.objectKey()).uploadId(s.s3UploadId()))
                .parts().stream().map(Part::partNumber).toList();
        return new UploadStatus(received, s.status());
    }

    @PostMapping("/{uploadId}:complete")
    @ResponseStatus(HttpStatus.ACCEPTED)
    public CompleteResponse complete(@PathVariable String uploadId) {
        UploadSession s = sessions.findActive(uploadId).orElseThrow(NotFoundException::new);
        if (s.status() == SessionStatus.COMPLETED) {
            return new CompleteResponse(s.videoId(), "PROCESSING");     // idempotent repeat
        }
        List<CompletedPart> parts = s3.listPartsPaginator(b -> b
                        .bucket(Buckets.ORIGINALS).key(s.objectKey()).uploadId(s.s3UploadId()))
                .parts().stream()
                .map(p -> CompletedPart.builder().partNumber(p.partNumber()).eTag(p.eTag()).build())
                .toList();
        if (parts.size() != s.partCount()) {
            throw new ConflictException("missing parts: have " + parts.size() + " of " + s.partCount());
        }
        s3.completeMultipartUpload(b -> b.bucket(Buckets.ORIGINALS).key(s.objectKey())
                .uploadId(s.s3UploadId())
                .multipartUpload(m -> m.parts(parts)));

        sessions.markCompleted(uploadId);
        // Outbox in production (Chapter 56); shown directly for brevity.
        kafka.send("upload.completed", s.videoId(), new UploadCompleted(s.videoId(), s.objectKey()));
        return new CompleteResponse(s.videoId(), "PROCESSING");
    }
}
```

**What this buys, against Section 106.1:**

- **A broken connection loses at most one 16 MiB part,** not 27 minutes. The client asks which parts arrived and sends the rest.
- **The client can upload several parts in parallel,** which on a high-latency link is often faster than one stream.
- **API threads are held for milliseconds,** not half an hour, because the bytes go straight to storage.
- **Integrity is checked twice:** storage verifies each part as it arrives and returns an ETag for it, and the pipeline's first step verifies the assembled file against the SHA-256 the client declared when it opened the session.
- **Abandoned sessions expire.** A lifecycle rule aborts incomplete multipart uploads after seven days, or abandoned parts accumulate as invisible storage cost forever.

**Processing can begin before the upload finishes.** Facebook's published SVE system starts processing segments as they arrive, so a video is ready shortly after its last byte lands. This needs the client to upload parts in order and the pipeline to split at part boundaries; it is the main lever for "time to watchable" on long videos.

### 106.5.7 Deep dive two: the transcoding pipeline

**Section 106.1's nine hours came from doing serially what is parallel in two dimensions:** across time (segments of the video) and across outputs (renditions and codecs).

```
                    source.mp4 (2 hours)
                          |
            PROBE: duration, resolution, frame rate, codecs, rotation
            VALIDATE: is it a video? policy and copyright checks start in parallel
                          |
            SPLIT at keyframes into ~10 s chunks (no re-encode)  -> 720 chunks
            EXTRACT audio once (encoded separately, whole track)
                          |
         +----------------+----------------+  ...  (720 chunks x 6 renditions
         |                |                |        = 4,320 independent tasks)
   chunk 1 @1080p   chunk 1 @720p   ...  chunk 720 @144p
         |                |                |
         +----------------+----------------+
                          |
            JOIN: all tasks for a rendition done -> concatenate, segment, package
                          |
            MANIFESTS (HLS + DASH), THUMBNAILS, STORYBOARD SPRITES
                          |
            PUBLISH: status READY, emit video.ready
```

**Splitting is cheap because it does not re-encode:**

```bash
# Split at existing keyframes into ~10 s chunks. "-c copy" copies the
# compressed stream, so this takes seconds even for a 2-hour file.
ffmpeg -i source.mp4 -map 0:v:0 -c copy -f segment -segment_time 10 \
       -reset_timestamps 1 chunks/chunk_%05d.mp4

# Audio is extracted and encoded ONCE for the whole track. Encoding audio
# per chunk produces audible clicks at every boundary.
ffmpeg -i source.mp4 -map 0:a:0 -c:a aac -b:a 128k audio/aac_128k.m4a
```

**Each task encodes one chunk at one rendition, with fixed keyframe spacing:**

```bash
# Every rendition uses the same keyframe interval (2 s at 24 fps) and no
# scene-cut keyframes, so segment boundaries line up across renditions.
# That alignment is what lets a player switch quality mid-video (Chapter 108).
ffmpeg -i chunks/chunk_00007.mp4 -an \
       -c:v libx264 -preset medium -profile:v high \
       -b:v 5000k -maxrate 5350k -bufsize 7500k \
       -vf scale=-2:1080 \
       -g 48 -keyint_min 48 -sc_threshold 0 \
       out/h264_1080p/chunk_00007.mp4
```

**The orchestrator must survive duplicate and lost task messages,** because the queue delivers at least once and encoder machines are often preemptible. Three rules make it safe:

1. **Every task's output path is deterministic:** `out/{video}/{codec}_{height}/chunk_{n}.mp4`. Re-running a task overwrites the same object with the same content, so a duplicate is harmless.
2. **Task completion is a conditional state transition,** so a duplicate completion cannot double-count.
3. **The join fires exactly once,** when the last task for a rendition completes.

```java
@Component
@RequiredArgsConstructor
public class TranscodeTaskCompletionHandler {

    private final JdbcTemplate jdbc;
    private final PackagingQueue packaging;

    @KafkaListener(topics = "transcode.task.done", groupId = "orchestrator")
    @Transactional
    public void onTaskDone(TaskDone done) {
        // Only the FIRST completion of a task flips its state. A redelivered
        // message, or a second worker finishing a speculatively duplicated
        // task, updates zero rows and stops here.
        int changed = jdbc.update("""
                UPDATE transcode_tasks SET status = 'DONE', finished_at = NOW(3)
                WHERE task_id = ? AND status <> 'DONE'
                """, done.taskId());
        if (changed == 0) return;

        // Decrement the rendition's remaining count in the same transaction.
        jdbc.update("""
                UPDATE transcode_renditions SET remaining = remaining - 1
                WHERE video_id = ? AND rendition = ?
                """, done.videoId(), done.rendition());

        Integer remaining = jdbc.queryForObject("""
                SELECT remaining FROM transcode_renditions
                WHERE video_id = ? AND rendition = ? FOR UPDATE
                """, Integer.class, done.videoId(), done.rendition());

        // Exactly one transaction sees zero: that one triggers packaging.
        if (remaining != null && remaining == 0) {
            packaging.enqueue(done.videoId(), done.rendition());
        }
    }
}
```

**A stuck task is retried by a sweeper,** not by the worker: any task `IN_PROGRESS` past three times its expected duration is re-queued. If the original worker was merely slow and finishes later, the conditional update absorbs it. **Speculative duplicates for the slowest tasks** (the last 1 percent) shorten the tail of time to watchable, which is the same trick MapReduce used for stragglers.

**Watchable fast, perfect later.** The pipeline does not wait for the whole ladder:

```
Priority 1: 360p and 720p H.264        -> publish READY as soon as these finish
Priority 2: remaining H.264 renditions -> added to the manifest when done
Priority 3: VP9 ladder                 -> for videos with meaningful viewership
Priority 4: AV1 ladder, higher-effort  -> only for videos that become popular
```

**This is how the encoding bill stays finite.** Most uploads are watched a handful of times, so they never earn priority 3 or 4. A video that crosses a view threshold is re-queued for more efficient codecs, because at that point every bit saved is multiplied by millions of plays. **Spend encoding compute in proportion to expected egress,** since compute is paid once and bandwidth is paid per view.

**Separate queues for separate urgency.** Fresh uploads for time to watchable, popularity upgrades, and bulk re-encodes (a new codec rolled out across the back catalogue) each have their own queue and fleet share. A back-catalogue migration must never delay a creator's new upload.

### 106.5.8 Deep dive three: playback and delivery

Chapter 108 covers streaming delivery in full. What matters for YouTube's design is the shape:

**The player asks the metadata API for a signed manifest URL, then everything else comes from caches.**

```
#EXTM3U
#EXT-X-VERSION:7
#EXT-X-INDEPENDENT-SEGMENTS
#EXT-X-MEDIA:TYPE=AUDIO,GROUP-ID="aud",NAME="en",DEFAULT=YES,URI="audio/aac_128k/index.m3u8"
#EXT-X-STREAM-INF:BANDWIDTH=5350000,RESOLUTION=1920x1080,CODECS="avc1.640028,mp4a.40.2",AUDIO="aud"
h264/1080p/index.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=2700000,RESOLUTION=1280x720,CODECS="avc1.64001f,mp4a.40.2",AUDIO="aud"
h264/720p/index.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=800000,RESOLUTION=640x360,CODECS="avc1.64001e,mp4a.40.2",AUDIO="aud"
h264/360p/index.m3u8
```

**The player picks a rendition per segment** based on measured throughput and buffer level, which is adaptive bitrate streaming. Each segment is a few seconds of video and an independent HTTP GET, so it is cacheable like any static file.

**The long tail is the delivery problem specific to YouTube.** A curated catalogue like Netflix's (Chapter 107) can predict what will be watched and push it to caches in advance. A user-generated catalogue cannot: there are billions of videos, most rarely watched, and any of them can become popular in an hour.

```
HEAD (a small % of videos, most of the views)
   cached at the edge everywhere, including caches inside ISPs
   hit ratio very high

TORSO
   cached at regional tiers, filled on first request

LONG TAIL (most videos, few views each)
   cache misses are normal; served from an origin shield in front of storage
   the origin must be built to absorb a steady miss rate, not assume ~100% hits
```

**A tiered cache with an origin shield (Chapter 32)** keeps the miss rate on storage bounded: a long-tail segment missed by fifty edges is fetched from storage once, by the shield. **Request coalescing at the shield** stops a newly viral video's first seconds from producing thousands of simultaneous storage reads, which is Chapter 9's stampede in the delivery layer.

**Signed URLs protect access.** The manifest and segment URLs carry an expiry and a signature computed with a key shared between the metadata service and the CDN, so the CDN can validate access without calling back to the origin. Private videos stay private, and a leaked URL stops working within hours.

### 106.5.9 Deep dive four: counting views

**Section 106.1's counter failed three ways: contention, coupling, and fraud.** The fix addresses each.

**Never increment a row per view.** Playback events go to Kafka, a stream processor validates and aggregates them, and the counter table receives one write per video per few seconds, regardless of how many views happened.

```
player heartbeats --> Playback events API --> Kafka: playback.events
                                                (partitioned by video_id)
                                                        |
                                          Stream processor (per partition)
                                           1. sessionise: START + heartbeats
                                           2. qualify: watched long enough
                                           3. de-duplicate: same viewer, same
                                              video, short window = one view
                                           4. score fraud signals
                                           5. aggregate counts per video, 5 s
                                                        |
                              +-------------------------+----------------------+
                              |                                                |
                 video_counters: += count                    Kafka: views.qualified
                 (one UPDATE per video per 5 s)               -> warehouse, revenue,
                              |                                  offline fraud review
                  Counter cache (Redis), read by the watch page
```

```java
@Component
@RequiredArgsConstructor
public class ViewAggregator {

    private final ViewQualifier qualifier;          // sessionising and qualification rules
    private final StringRedisTemplate redis;
    private final JdbcTemplate jdbc;

    // Per-instance buffer. Partitioning by video_id means each video's events
    // land on one instance, so there is no cross-instance contention.
    private final ConcurrentHashMap<String, LongAdder> pending = new ConcurrentHashMap<>();

    @KafkaListener(topics = "playback.events", groupId = "view-aggregator")
    public void onEvent(PlaybackEvent e) {
        Optional<QualifiedView> view = qualifier.offer(e);
        if (view.isEmpty()) return;

        // De-duplicate: one view per (viewer, video) per hour. SET NX with a TTL
        // is atomic, so two instances cannot both count the same view.
        String dedupKey = "vd:" + view.get().viewerKey() + ":" + e.videoId();
        Boolean first = redis.opsForValue().setIfAbsent(dedupKey, "1", Duration.ofHours(1));
        if (!Boolean.TRUE.equals(first)) return;

        pending.computeIfAbsent(e.videoId(), k -> new LongAdder()).increment();
    }

    // One write per video per interval, no matter how viral it is.
    // 40,000 views/s on one video becomes one UPDATE every 5 seconds.
    @Scheduled(fixedDelay = 5_000)
    public void flush() {
        List<Object[]> batch = new ArrayList<>();
        for (String videoId : pending.keySet()) {
            LongAdder adder = pending.remove(videoId);
            long n = adder == null ? 0 : adder.sum();
            if (n > 0) batch.add(new Object[] { videoId, n });
        }
        if (batch.isEmpty()) return;
        jdbc.batchUpdate("""
                INSERT INTO video_counters (video_id, view_count, updated_at)
                VALUES (?, ?, NOW(3))
                ON DUPLICATE KEY UPDATE view_count = view_count + VALUES(view_count),
                                        updated_at = NOW(3)
                """, batch);
        batch.forEach(r -> redis.opsForValue().increment("vc:" + r[0], (Long) r[1]));
    }
}
```

**Two honest caveats about that code.** Removing an adder and then summing it can miss an increment that lands between the two calls, so production code swaps in a fresh map atomically rather than removing entries one by one. And a crash between the Kafka offset commit and the flush loses up to five seconds of counts; committing offsets only after the flush, or writing aggregates through a stream processor with exactly-once state (Kafka Streams or Flink, Chapter 53), closes that gap. **For a displayed view count, a few lost or delayed seconds are acceptable. For creator payouts, they are not,** which is why the revenue path uses the qualified-view log in the warehouse, reconciled in batch, rather than the live counter.

**The displayed count is a different number from the paid count.** The live counter is fast and approximately right. The audited count is computed later, after offline fraud analysis has removed views that looked valid in real time. A platform that shows a count which later drops is common: YouTube was widely reported, in earlier years, to pause public counts at around 300 views while early views were verified.

**For likes,** the same aggregation applies to the counter, but the like itself is a per-user row (`(video_id, user_id)`) because a user must be able to see and undo their own like, and the uniqueness constraint is what prevents double likes.

### 106.5.10 Recommendations and search, in outline

**Recommendations drive most watching on large video platforms,** and YouTube's published design (Covington, Adams and Sargin, 2016) has the two-stage shape introduced in Chapter 105:

```
CANDIDATE GENERATION     millions of videos -> hundreds
  a neural network maps the user's watch and search history to an embedding,
  and nearest-neighbour search finds videos with nearby embeddings

RANKING                  hundreds -> an ordered dozen
  a richer model scores each candidate with many more features,
  trained to predict expected watch time rather than click probability
```

**Training on watch time rather than clicks** is the published detail worth remembering: optimising for clicks rewards misleading thumbnails, while optimising for watch time rewards videos people actually watch.

**Search** is an inverted index over titles, descriptions, captions, and transcripts, updated from `video.ready` and metadata-change events. Chapter 120 designs it.

### 106.5.11 Scaling and failure handling

**Metadata.** Sharded MySQL by `video_id`, with a caching tier in front; a watch-page read is a cache hit for nearly every popular video. Channel-to-videos queries use a secondary table keyed by channel, maintained alongside. This is the scale problem Vitess was built for (Section 106.9).

**Storage tiers.** Originals move to cold, erasure-coded storage once processing completes. Renditions of videos with no views in months move to a cheaper tier; the rarely used high renditions of long-tail videos can even be deleted and regenerated on demand from the original, trading a delayed first play for a large storage saving. **Erasure coding** stores a file as, for example, 10 data fragments plus 4 parity fragments across 14 machines, surviving any four losses at 1.4x overhead instead of 3x for replication (Chapter 110).

**Processing.** The encoder fleet runs on preemptible or spare capacity, because every task is idempotent and short. Queue depth per priority class is the scaling signal. **Hardware encoders** change the economics entirely at this scale.

**Failure table:**

| Failure | Effect | Degradation |
|---|---|---|
| Client connection drops mid-upload | Current part fails | Resume from the parts already stored |
| Upload API down | New sessions cannot start | Clients retry with backoff; in-flight part uploads go direct to storage and continue |
| Encoder dies mid-task | One chunk incomplete | Sweeper re-queues; deterministic output path makes the retry safe |
| Encoding backlog | Time to watchable rises | Priority queues; publish at 360p and 720p first; pause back-catalogue work |
| Corrupt or unusual source | Task fails repeatedly | Retry limit, then FAILED with a reason the creator can act on |
| CDN edge or PoP down | Viewers rerouted | DNS and anycast steer to the next nearest PoP (Chapter 31) |
| Origin storage slow | Long-tail misses stall | Shield coalescing; serve lower renditions that are cached |
| Counter pipeline lagging | Counts stale | Watch page shows the cached count; nobody is harmed by a stale count |
| Metadata shard down | Some videos' pages fail | Serve cached metadata; replicas promote (Chapter 48) |

**The property to name:** the upload path favours durability over latency, the processing path favours throughput and retryability, and the watch path favours availability above everything, serving a stale count or a lower resolution rather than an error. **Each path's failure handling matches what its users care about.**

## 106.6 Architecture Diagram

```mermaid
graph TB
    CR[Creator app] -->|create session, sign parts| UA[Upload API]
    CR -->|PUT parts directly| OS[(Object storage<br/>originals)]
    UA --> MD[(Metadata: Vitess / MySQL<br/>videos, sessions, renditions)]
    UA -->|upload.completed| K[[Kafka]]

    K --> OR[Processing orchestrator<br/>probe, split, DAG state]
    OR --> TQ[[Task queues<br/>fresh / upgrade / backfill]]
    TQ --> EF[Encoder fleet<br/>idempotent chunk x rendition tasks<br/>preemptible, hardware encoders]
    EF --> RS[(Object storage<br/>renditions, manifests, thumbnails)]
    EF -->|task.done| OR
    OR -->|video.ready| K
    K --> IDX[Search indexer]
    K --> REC[Recommender]
    K --> NOTIF[Subscriber notifications]

    V[Viewer player] -->|watch page| MAPI[Metadata API + cache]
    MAPI --> MD
    MAPI --> CC[(Counter cache)]
    V -->|signed manifest, segments| EDGE[CDN edge and ISP caches]
    EDGE --> SH[Origin shield<br/>coalesce misses]
    SH --> RS

    V -->|playback events| PE[Events API]
    PE --> K2[[Kafka: playback.events<br/>by video_id]]
    K2 --> AG[Stream processor<br/>qualify, dedupe, fraud, aggregate]
    AG --> CT[(video_counters<br/>one write per video per 5 s)]
    AG --> CC
    K2 --> WH[(Warehouse<br/>audited counts, revenue)]
```

```
  CREATOR                                         VIEWER
     |  session + signed URLs                        |  watch page (metadata, signed manifest)
     v                                               v
 Upload API ---- Metadata (Vitess) ---------- Metadata API + cache
     |                 ^                             |
     |  parts go DIRECT to storage                   |  segments
     v                 |                             v
 originals (object storage)                 CDN edge / ISP caches
     |                 |                             |  miss
 upload.completed      |                       origin shield (coalesces)
     v                 |                             |
 Orchestrator: probe, split at keyframes,           v
   720 chunks x 6 renditions = 4,320 tasks   renditions (object storage)
     |                 ^                             ^
 task queues: fresh | upgrade | backfill             |
     v                 |                             |
 encoder fleet (idempotent, preemptible) ------------+
     |
 video.ready -> search, recommendations, notifications

 PLAYBACK EVENTS -> Kafka (by video) -> qualify, dedupe, fraud, aggregate
                 -> video_counters: ONE write per video per 5 s
                 -> warehouse: audited counts for revenue

 bytes take the short path; decisions take the central one
```

## 106.7 Request Flow

```mermaid
sequenceDiagram
    participant C as Creator
    participant U as Upload API
    participant S as Object storage
    participant K as Kafka
    participant O as Orchestrator
    participant E as Encoders
    participant V as Viewer
    participant M as Metadata API
    participant CDN as CDN / shield

    C->>U: POST /v1/uploads (size, sha256)
    U->>S: create multipart upload
    U-->>C: uploadId, 256 parts of 16 MiB
    C->>U: sign parts 1..8
    U-->>C: pre-signed URLs
    C->>S: PUT parts 1..8 (parallel)
    Note over C,S: Wi-Fi drops during part 9
    C->>U: GET /v1/uploads/{id}
    U->>S: list parts
    U-->>C: have 1..8, resume at 9
    C->>S: PUT parts 9..256
    C->>U: complete
    U->>S: complete multipart upload
    U->>K: upload.completed
    U-->>C: 202 PROCESSING

    K->>O: upload.completed
    O->>O: probe, split into 720 chunks, extract audio
    O->>E: 4,320 tasks, 360p and 720p first
    E-->>O: task.done (duplicates absorbed)
    O->>O: 360p and 720p complete, package, manifests
    O->>M: status READY
    Note over O,E: higher renditions keep arriving<br/>and are added to the manifest

    V->>M: GET /v1/videos/{id}
    M-->>V: metadata, cached count, signed manifest URL
    V->>CDN: manifest, then segments
    CDN-->>V: segments (edge hit, or shield fetch from storage)
    V->>M: playback events (batched)
```

1. **The upload is a session of parts** sent straight to storage, and a broken connection resumes from the last stored part.
2. **Completion is asynchronous;** the creator gets `202` and a status to poll.
3. **Processing splits the video into thousands of independent tasks** and publishes as soon as the first useful renditions are ready.
4. **The viewer's only call to the control plane is the metadata request;** every byte afterwards comes from caches.
5. **Playback produces events, not counter updates,** and counts are aggregated downstream.

## 106.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Upload API | Sessions, signing, completion | Holds threads while bytes stream through it | Bytes go direct to storage via pre-signed URLs |
| Multipart storage | Durable parts | Abandoned parts accumulate cost | Lifecycle rule aborts incomplete uploads |
| Orchestrator | Builds and tracks the processing DAG | Double-triggers packaging on duplicate completions | Conditional state transitions; exactly-once join |
| Task queues | Separate urgency classes | Back-catalogue work delays fresh uploads | One queue and fleet share per class |
| Encoder fleet | Chunk x rendition encodes | Preemption, stragglers | Deterministic outputs, sweeper, speculative duplicates |
| Packager | Segments and manifests | Misaligned keyframes break quality switching | Fixed GOP across all renditions |
| Metadata store | Videos, renditions, status | Bytes or hot counters on its rows | Keys only; counters in a separate table |
| Signed URLs | Access control at the edge | Leaked links valid forever | Short expiry, key shared with the CDN |
| CDN and shield | Serve segments | Long-tail misses and viral stampedes on storage | Tiered cache, request coalescing |
| Playback events | Raw viewing signal | Treated as counter increments | Stream processing, qualification, de-duplication |
| View aggregator | Turns events into counts | Row contention; lost counts on crash | Batched writes; commit after flush; warehouse reconciliation |
| Storage tiering | Cost control | Exabytes on the hot tier | Popularity-based tiers, erasure coding, regenerate on demand |

## 106.9 Production Example

**Vitess came from YouTube.** YouTube's metadata lived in MySQL, and as it grew, the team built Vitess (from 2010) to shard MySQL transparently: a proxy layer that routes queries to the right shard, pools connections, protects the database from expensive queries, and manages resharding. It is now an open-source CNCF project used well beyond YouTube. Section 106.5.11's metadata tier is that design, and early public talks by YouTube engineers describe the path that led there: a single MySQL primary, then replicas, then sharding as write load outgrew one machine.

**The view counter overflowed.** In December 2014, YouTube announced that *Gangnam Style* had exceeded 2,147,483,647 views, the maximum of a signed 32-bit integer, and that the counter had been moved to a 64-bit integer. It is the most famous illustration of why counters are `BIGINT` from day one, and the reason for the comment in Section 106.5.4's schema.

**YouTube built its own transcoding hardware.** Google's paper *Warehouse-Scale Video Acceleration: Co-design and Deployment in the Wild* (ASPLOS 2021) describes the Video Coding Unit (the "Argos" chip), an accelerator deployed in YouTube's data centres to encode video, motivated by exactly Section 106.5.2's finding: the compute needed to encode every upload into multiple modern codecs had grown beyond what was economical on general-purpose CPUs.

**Facebook's SVE paper is the clearest published account of the parallel pipeline.** *SVE: Distributed Video Processing at Facebook Scale* (SOSP 2017) describes splitting videos into segments at upload, processing segments in parallel across a fleet, and overlapping upload with processing so that videos become available much sooner than with a sequential, whole-file pipeline. Section 106.5.7 follows that shape.

**YouTube's recommender** is described in *Deep Neural Networks for YouTube Recommendations* (RecSys 2016): two stages, candidate generation and ranking, with ranking trained to predict expected watch time. **Google Global Cache** places Google's caching servers inside ISP networks so that popular YouTube content is served from within the viewer's own provider, which is the head of Section 106.5.8's distribution handled at the network edge. And **YouTube's Data API supports resumable uploads** with exactly the session-and-resume shape of Section 106.5.6.

## 106.10 Advantages

- **Resumable, direct-to-storage uploads** turn network failures into minor delays and keep API servers light.
- **Segment-level parallelism** makes time to watchable roughly independent of video length.
- **Idempotent tasks** make the processing fleet safe on preemptible, cheap capacity.
- **Popularity-driven encoding** spends compute where it saves bandwidth.
- **Separating bytes from metadata** keeps the control plane small, relational, and fast.
- **Tiered caching** absorbs the head of the distribution and bounds the cost of the tail.
- **Event-based counting** removes hot-row contention and makes fraud filtering possible.
- **Per-path failure handling** degrades each path in the way its users tolerate.

## 106.11 Limitations

- **Storage grows without bound** at exabytes per year, and tiering only slows the bill.
- **The long tail defeats caching;** a steady miss rate on storage is permanent.
- **Displayed counts are approximate and lag,** and can drop after fraud review.
- **Chunked encoding can show small quality seams** at chunk boundaries unless rate control is managed carefully.
- **Popularity-driven encoding means a newly viral video** is briefly served with less efficient codecs.
- **The pipeline is many moving parts:** orchestrator, queues, sweepers, packagers, each with its own failure modes.
- **Regenerating deleted renditions on demand** delays the first play of a revived long-tail video.
- **Recommendation quality depends on signals** that are themselves targets for manipulation.

## 106.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Resumable multipart upload | Interrupted uploads resume | Session state, part bookkeeping, cleanup | Large uploads fail and restart from zero |
| Direct to storage via signed URLs | API threads freed; storage scales the bytes | Signing service, CORS, URL expiry handling | App servers exhaust on concurrent uploads |
| Chunked parallel transcoding | Minutes to watchable, not hours | DAG orchestration, join logic, boundary artefacts | Time to watchable scales with length |
| Publish low renditions first | Creators publish quickly | Viewers briefly see a reduced ladder | Every video waits for its slowest rendition |
| Popularity-driven codecs | Compute tracks value | Delay before popular videos are optimised | Premium encoding of videos nobody watches |
| Tiered storage and regeneration | Large storage savings | Slower first play for revived videos | Exabytes on the hot tier |
| Origin shield and coalescing | Bounded storage load on misses and spikes | Another hop, another tier to operate | Viral spikes and long-tail misses hit storage directly |
| Event-sourced view counts | No contention; fraud filtering; audit trail | Lag, approximation, pipeline to run | Section 106.1's hot row and bot inflation |
| Separate live and audited counts | Fast display and correct payouts | Two numbers that can disagree | Either slow display or wrong payouts |

The trade at the centre: **match the spend on each video to what that video turns out to be worth.** Uploads are cheap to accept and expensive to perfect, so do the minimum immediately and invest further only when views justify it. A design that treats every upload as a future bestseller is unaffordable, and one that treats every upload as long tail serves its most-watched videos badly.

## 106.13 Common Mistakes

- **Uploading through the application servers,** tying API threads to multi-gigabyte transfers.
- **Single-request uploads with no resume,** so long uploads mostly fail.
- **Transcoding a whole video on one machine,** sequentially across renditions.
- **Encoding audio per chunk,** producing clicks at every boundary.
- **Variable keyframe placement across renditions,** so the player cannot switch quality cleanly.
- **Non-deterministic task output paths,** so retries create orphaned or conflicting files.
- **Counting task completions without a conditional update,** so duplicates trigger packaging twice.
- **The same encoding effort for every upload,** regardless of views.
- **Back-catalogue re-encodes on the same queue as fresh uploads.**
- **A `views` column on the metadata row,** incremented per play.
- **32-bit counters.**
- **Counting every play request as a view,** with no qualification, de-duplication, or fraud filtering.
- **Paying creators from the live counter** instead of an audited batch count.
- **Assuming a near-100 percent cache hit ratio,** and sizing the origin for the head rather than the tail.
- **Unsigned or non-expiring media URLs** for private and unlisted videos.

## 106.14 Interview Questions

1. How do you let a creator upload a 50 GB file over an unreliable connection?
2. Why should upload bytes bypass your API servers, and how do you still control access?
3. How do you make a two-hour video watchable within minutes of upload?
4. Why must keyframes be aligned across renditions?
5. Transcoding tasks are delivered at least once on preemptible machines. How do you keep the pipeline correct?
6. How do you decide how much encoding effort a video deserves?
7. Estimate the storage YouTube adds per day. What does the number tell you?
8. A video gets 50,000 views per second. How do you count them?
9. How do you stop bots from inflating view counts?
10. How is caching for YouTube different from caching for Netflix?
11. Where is the metadata stored, and why is it separate from the video bytes?
12. Walk through what happens when an encoder machine is preempted halfway through a task.
13. How would you reduce storage cost for videos nobody watches?

## 106.15 Production Best Practices

- **Upload in parts, directly to object storage,** with server-side session tracking and resume.
- **Verify checksums per part** and abort abandoned multipart uploads with a lifecycle rule.
- **Split at keyframes and encode chunks in parallel** across all renditions.
- **Encode audio once** per track, separately from video chunks.
- **Fix the GOP length and disable scene-cut keyframes** so segments align across renditions.
- **Make every task idempotent** with deterministic output paths and conditional completion.
- **Publish as soon as the first usable renditions exist,** and add the rest progressively.
- **Spend encoding effort in proportion to popularity,** re-encoding videos as they cross thresholds.
- **Separate queues by urgency:** fresh uploads, popularity upgrades, and back-catalogue work.
- **Keep metadata relational and small,** with bytes referenced by key, never stored.
- **Put counters in their own table,** written in aggregated batches, with 64-bit types.
- **Count views from qualified, de-duplicated playback events,** and pay from an audited batch count.
- **Use a tiered CDN with an origin shield** and request coalescing, and size the origin for the long tail.
- **Sign and expire media URLs.**
- **Tier storage by popularity** and erasure-code cold data.

## 106.16 Summary

YouTube looks like one product, and Section 106.1 shows why it is three systems. Pushing gigabyte uploads through application servers as single requests meant a third of large uploads never finished and the API exhausted its threads every evening. Transcoding each video sequentially on one machine made a two-hour lecture take nine hours to become watchable. And incrementing a view column on every play turned one viral video into a hot row that pinned a database shard, blocked unrelated videos, and counted a bot farm as an audience.

**The upload path is about never losing a creator's bytes.** A resumable, multipart protocol sends the file in parts directly to object storage using pre-signed URLs, so a broken connection loses one part rather than the whole transfer, the client resumes by asking which parts arrived, and the API servers handle only small control requests. The metadata database records an object key, never the bytes, which keeps it small enough to stay relational and transactional at billions of videos.

**The processing path is about parallelism and spending wisely.** A video is split at keyframes into chunks without re-encoding, and every chunk is encoded at every rendition as an independent task, turning one nine-hour job into thousands of short ones that finish in minutes. Tasks write to deterministic paths and complete through conditional state transitions, so duplicate delivery and preempted machines are harmless and the fleet can run on cheap capacity. The pipeline publishes as soon as the first usable renditions exist and adds the rest progressively, and it spends expensive codecs only on videos that prove popular, because encoding is paid once while bandwidth is paid on every view.

**The watch path is about caches and honest counting.** The player makes one request to the control plane for metadata and a signed manifest, and every segment after that comes from CDN and ISP-embedded caches; unlike a curated catalogue, a user-generated one has a permanent long tail of cache misses, so a shield tier with request coalescing protects storage. Views arrive as playback events into a log, are qualified, de-duplicated, and screened for fraud, and are aggregated into one counter write per video every few seconds, however viral the video is. The displayed count is fast and approximate; the count that pays creators is audited later in batch. Each of the three paths fails in the way its users can tolerate: uploads resume, processing retries, and playback serves a lower resolution or a stale count rather than an error.

## 106.17 Quick Revision Notes

- **Three systems:** upload (durability), processing (throughput), watch (availability and latency).
- **Bytes take the short path, decisions take the central one.** Metadata never carries bytes.
- **Resumable multipart upload, direct to storage via pre-signed URLs.** Resume by listing stored parts. Abort abandoned uploads.
- **Split at keyframes (`-c copy`), encode chunk x rendition in parallel.** Audio encoded once, separately.
- **Fixed GOP, no scene-cut keyframes:** aligned segments let the player switch quality.
- **Idempotent tasks:** deterministic output paths, conditional `DONE` transitions, exactly-once join.
- **Watchable fast, perfect later:** 360p and 720p first; VP9 and AV1 only when popularity pays for them.
- **Separate queues:** fresh uploads, upgrades, back catalogue.
- **Estimates:** ~720,000 hours uploaded per day; ~8 PB/day of new storage; hundreds of Tbps egress; metadata ~3 TB/year.
- **Long tail defeats caching:** tiered CDN, origin shield, request coalescing.
- **Views = events, not increments.** Qualify, dedupe, fraud filter, aggregate, one write per video per few seconds. **64-bit counters** (Gangnam Style).
- **Live count for display, audited batch count for payouts.**
- **Storage tiering and erasure coding;** regenerate rarely used renditions on demand.

## 106.18 Mini Quiz

1. Why should video uploads bypass the API servers entirely?
2. What makes splitting a video into chunks cheap, and why is audio handled separately?
3. Why must every rendition use the same keyframe interval?
4. A task-completion message is delivered twice. What stops packaging from running twice?
5. Why not encode every upload in AV1 immediately?
6. Why does YouTube's caching problem differ from Netflix's?
7. A video receives 40,000 views per second. How many database writes does the counter take in your design, and why is the display count allowed to be wrong?

**Answers**

1. Because the bytes and the control decisions have completely different shapes. An upload is gigabytes flowing for tens of minutes, while the decisions about it (who may upload, where it goes, whether it is complete) are a few small requests. Routing the bytes through application servers ties a thread and a connection to every in-progress upload for its full duration, so a few hundred concurrent uploads exhaust the API, as in Section 106.1. Pre-signed URLs let the API make the authorisation decision once, cheaply, and then let the client send parts directly to object storage, which is built to absorb exactly that load. Access stays controlled because each URL is scoped to one part of one upload and expires.

2. Splitting uses stream copy, which cuts the already-compressed video at existing keyframes without decoding or re-encoding anything, so even a two-hour file is split in seconds. Each chunk begins with a keyframe and can therefore be decoded and re-encoded independently, which is what makes the parallelism possible. Audio is different because audio frames do not align with video keyframes and audio encoders carry state across frames; encoding audio separately per chunk introduces small discontinuities at every chunk boundary, which are heard as clicks. Encoding the whole audio track once is cheap relative to video, so there is no reason to parallelise it.

3. Because adaptive bitrate playback switches between renditions at segment boundaries, and a segment can only start at a keyframe. If 1080p places keyframes at different times from 720p, the segment boundaries of the two renditions do not line up, and the player cannot move from one to the other without a gap, a jump, or downloading overlapping data. Fixing the GOP length and disabling scene-cut keyframe insertion means every rendition has keyframes at exactly the same timestamps, so segment N of every rendition covers exactly the same interval of the video, and the player can choose any rendition for any segment.

4. The completion handler performs a conditional update that flips the task from its current state to `DONE` only if it is not already `DONE`, and proceeds only if that update changed a row. The second delivery finds the task already done, changes nothing, and returns before touching the rendition's remaining count. The decrement and the check for zero happen in the same transaction as the state flip, so exactly one completion observes the count reaching zero and enqueues packaging. Deterministic output paths complete the picture: even if two workers both encode the same chunk, they write the same object, so the duplicate work is wasted but never wrong.

5. Because AV1 encoding costs several times more compute than H.264 per output, and most uploads are watched only a handful of times. The saving from a more efficient codec is bandwidth, which is paid on every view, while the encoding cost is paid once per video. For a video watched ten times, the extra compute dwarfs the bandwidth saved; for a video watched ten million times, the bandwidth saved dwarfs the compute. Encoding cheaply at upload and re-encoding with efficient codecs once a video crosses a view threshold spends compute where it pays for itself, which is the only affordable policy at hundreds of hours uploaded per minute.

6. Netflix's catalogue is curated and comparatively small, and its popularity is largely predictable, so content can be copied to caches inside ISP networks ahead of demand and nearly every request is a cache hit. YouTube's catalogue is billions of user-uploaded videos with a power-law popularity distribution that is unknown at upload time and can change within an hour. The head of that distribution caches extremely well, but the long tail, which is most videos, is requested too rarely to stay cached anywhere, so a steady stream of misses is permanent. YouTube's design therefore needs tiered caching with an origin shield and coalescing, and an origin sized to absorb the tail, rather than relying on pre-positioning.

7. About one write every five seconds for that video, because playback events go to a log partitioned by video, a stream processor qualifies and de-duplicates them, and the aggregator accumulates a count in memory and flushes a single increment per video per interval. The view rate determines the size of the increment, not the number of writes, so a viral video costs the database the same as an obscure one. The displayed count may be slightly behind or slightly off because it is not the number anyone relies on for money: it informs viewers, and a few seconds of lag or a small error harms nobody. The count that determines creator revenue is computed later in batch from the qualified-view log, after offline fraud analysis, which is where accuracy actually matters.

## 106.19 Hands-on Exercise

**Part 1: break a single-request upload.** Build a Spring Boot endpoint that accepts a 2 GB file in one request. Throttle the client to 20 Mbps and kill the connection at 90 percent. Measure what was lost, and count the threads held by 50 concurrent uploads.

**Part 2: build resumable upload.** Implement Section 106.5.6 against MinIO or S3: create session, sign parts, upload in parallel, kill the client mid-way, resume from `listParts`, and complete. Add a lifecycle rule and confirm abandoned uploads are cleaned up.

**Part 3: transcode sequentially, then in parallel.** Encode a 20-minute 1080p video into a six-rendition ladder with one FFmpeg process, and time it. Then split at keyframes, encode chunks across eight worker processes, concatenate, and compare time and output size.

**Part 4: break and fix quality switching.** Package renditions with default FFmpeg keyframe settings and play them in hls.js while throttling the network. Observe glitches on rendition switches. Re-encode with a fixed GOP and `-sc_threshold 0` and repeat.

**Part 5: make the pipeline idempotent.** Deliver every task-completion message twice and kill workers randomly. Show that a naive counter triggers packaging more than once, then implement conditional transitions and show it triggers exactly once.

**Part 6: count views badly, then well.** Drive 20,000 increments per second at one row with `UPDATE ... + 1` and measure lock waits and latency for unrelated rows on the same database. Replace it with Kafka plus an aggregator writing every five seconds and compare.

**Part 7: filter fraud.** Generate playback events from a script that reloads one video from three IP addresses. Add qualification (minimum watch time) and de-duplication, and measure how many fake views remain.

**Part 8: estimate.** Redo Section 106.5.2 with your own assumptions for average bitrate, ladder, and codec mix. Calculate how storage changes if renditions of videos with fewer than ten views in 90 days are deleted and regenerated on demand.

## 106.20 Further Reading

- Covington, Adams, and Sargin, *Deep Neural Networks for YouTube Recommendations*, RecSys 2016.
- Ranganathan et al., *Warehouse-Scale Video Acceleration: Co-design and Deployment in the Wild*, ASPLOS 2021, on YouTube's video coding hardware.
- Huang et al., *SVE: Distributed Video Processing at Facebook Scale*, SOSP 2017, for parallel segment-based processing.
- The Vitess documentation and project history, for sharding MySQL at YouTube scale.
- Google's resumable upload protocol documentation for the YouTube Data API, and the tus resumable upload protocol specification.
- Amazon S3 documentation on multipart upload and pre-signed URLs.
- RFC 8216, *HTTP Live Streaming*, and ISO/IEC 23009-1, MPEG-DASH, for the manifest formats.
- The FFmpeg documentation on the segment muxer and encoder rate control options.
- Chapters in this book: Chapter 9 (hot keys and stampedes), Chapter 12 (durability), Chapter 20 (idempotency), Chapter 32 (CDN and origin shields), Chapter 42 (sharding), Chapter 53 (Kafka), Chapter 56 (outbox), Chapters 75 to 79 (estimation), Chapter 105 (two-stage ranking), Chapter 107 (Netflix, the curated contrast), Chapter 108 (video streaming delivery and adaptive bitrate), Chapter 110 (distributed file storage and erasure coding), and Chapter 120 (search).

---

**Next chapter: Chapter 107, Netflix.** The other kind of video platform: a curated catalogue whose popularity can be predicted, which lets Netflix place video inside ISPs before anyone presses play, and a control plane in the cloud designed on the assumption that every component in it will fail.
