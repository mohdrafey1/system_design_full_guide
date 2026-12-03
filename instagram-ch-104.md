# Chapter 104: Instagram

## 104.1 Problem Statement

A photo-sharing app has 30 million users. Its upload endpoint does everything inside one request: receive the full 4 MB photo, resize it into four renditions, write all five files to object storage, insert the post row, and fan the post out to followers. On a phone with a good connection that takes about 2.4 seconds.

**At the evening peak, 900 uploads arrive per second.** By Little's law, 900 per second held for 2.4 seconds each is about 2,160 requests in flight, and the API fleet has 2,000 worker threads in total. **The upload path consumes every thread, and feed reads, which share the pool, start queueing behind photo resizing.** The app does not crash. It just stops loading for everyone, every evening, for about forty minutes.

Then a singer with 12 million followers posts. Fan-out on write enqueues 12 million feed insertions onto the single shared fan-out queue, which drains at about 5,000 per second. **That is 40 minutes of work, and every ordinary user's post waits behind it.** People post a photo, ask their friends whether they can see it, and are told no.

**The singer's post then receives 90,000 likes in its first minute,** each one an `UPDATE posts SET like_count = like_count + 1` on the same row. A single row can take only a few hundred locked updates per second. **The like endpoint's p99 rises from 40 milliseconds to 9 seconds,** its waiting transactions exhaust the shard's connection pool, and comments on every post on that shard start failing too.

And the month's CDN bill arrives at 33 times the forecast. **Image URLs had been signed per request with an expiring token in the query string, and the CDN included the query string in its cache key,** so every request was a unique URL and a cache miss. The hit rate fell from 97% to nearly zero, and the origin served everything.

**Instagram is not a database of posts with images attached. It is four systems with different physics: a media pipeline that must never sit on a request thread, a CDN whose cache key is a design decision, a feed whose cost is set by the largest follower count, and counters that cannot be a single row. Every failure above came from treating one of them like an ordinary CRUD endpoint.**

## 104.2 Why This Problem Exists

**Media is large, slow to process, and arrives over bad networks.** A post is a few hundred bytes of metadata and several megabytes of pixels. Processing those pixels takes seconds of CPU, and uploading them takes seconds of a phone's flaky connection. Any design that holds a request thread for that time ties the API's capacity to the slowest phone on the worst network.

**Reads outnumber writes by orders of magnitude, and they are reads of large objects.** Every post is viewed many times, by people all over the world, in the hours after it is posted. Serving those bytes from origin is unaffordable, so the CDN is not an optimisation but the primary read path, and its hit rate is a budget line.

**The social graph is extremely skewed.** Most accounts have hundreds of followers; a few have hundreds of millions. Any per-follower work on the write path is fine for the median account and catastrophic for the tail, and the tail is precisely the content everyone wants to see.

**Popularity concentrates writes too.** Likes and comments arrive on the same few posts at the same moment, so a counter that is one row is a lock that thousands of users queue for.

**And users judge the product by perceived speed.** They expect their own post to appear immediately and their feed to load instantly, which forces the design to hide asynchronous work behind optimistic interfaces rather than make users wait for it.

## 104.3 Real World Analogy

A newspaper with a photo desk, a printing press, a delivery network, and a letters page.

**The photo desk does not develop film at the front counter.** A photographer drops off film, gets a receipt, and the lab develops it in the back, in several print sizes, while the counter serves the next customer. That is the asynchronous media pipeline; Section 104.1's upload endpoint developed the film at the counter.

**The printed paper goes to thousands of newsagents,** so readers collect it locally instead of from the printing works. If every copy had a unique serial number that newsagents treated as a different edition, no newsagent could stock it and every reader would travel to the printing works. That is the CDN and the cache key.

**Home delivery works for ordinary columnists:** their pieces are slipped into each subscriber's paper. **For a celebrity columnist read by half the country, the paper does not print a personal copy for every reader.** It prints one column and every edition picks it up. That is fan-out on write for ordinary accounts and fan-out on read for celebrities.

**And the letters page does not stop the presses to update a tally each time a reader writes in agreement.** Someone counts the sack of letters every hour and prints "over 12,000 of you wrote in". That is the aggregated counter, and the approximate number displayed.

## 104.4 Simple Explanation

**Instagram lets users upload photos and videos, follow other users, and browse a feed of posts from the people they follow, ranked by predicted interest, with likes, comments, stories, and recommendations around it.**

**Four subsystems, each with its own dominant constraint:**

```
MEDIA PIPELINE    upload -> process -> renditions        constraint: never on a request thread
MEDIA DELIVERY    object store -> CDN -> phone           constraint: cache hit rate
FEED              who should see this post, ranked       constraint: the largest follower count
ENGAGEMENT        likes, comments, counts                constraint: hot rows on popular posts
```

**The write of a post, end to end:**

```
1. Phone resizes and uploads media directly to the upload service (resumable).
2. Phone creates the post, referencing the upload ids.       -> 202, PROCESSING
3. Workers produce renditions, strip metadata, run checks.   -> PUBLISHED
4. Fan-out writes the post id into active followers' feeds
   (unless the author is a celebrity, whose posts are pulled at read time).
5. The author already sees the post, rendered from the local photo.
```

**The read of a feed:**

```
1. Collect candidates: precomputed feed + recent posts of followed celebrities.
2. Rank them with a model predicting what this viewer will engage with.
3. Hydrate: post metadata, media URLs, counts, "liked by me", from caches.
4. Phone fetches images from the CDN, choosing the rendition for its screen.
```

## 104.5 Technical Deep Dive

### 104.5.1 Requirements

**Functional:**

- Upload photos and videos (single or carousel), with caption and location.
- Follow and unfollow accounts; public and private accounts.
- Home feed of posts from followed accounts, ranked.
- Profile grid of a user's posts, newest first.
- Like, unlike, comment; see counts and who liked.
- Stories: photos and short videos visible for 24 hours, with a viewer list for the author.
- Explore: recommended posts from accounts the user does not follow.
- Search for users and hashtags. Notifications for likes, comments, follows.

**Non-functional:**

- Hundreds of millions of daily active users, global.
- Feed load p99 under 500 milliseconds for the first page, with images appearing progressively.
- **Uploading must never degrade reading.** Upload capacity and read capacity are isolated.
- A post becomes visible to followers within seconds for ordinary accounts and within a minute for the largest.
- Media is durable: an acknowledged upload is never lost.
- Counts may be approximate and slightly stale; the set of likes must be exact (a user either liked a post or did not).
- Availability over consistency for feeds (Chapter 14): a slightly stale feed beats an error.

**Out of scope:** direct messages (Chapter 103's design), Reels ranking in depth, ads, live video (Chapter 108 covers the delivery layer).

### 104.5.2 Back of the envelope

Instagram has publicly reported over 2 billion monthly users, and reported around 95 million photos and videos uploaded per day as far back as 2016. Design targets, using Chapter 75's method:

```
USERS
  daily actives, assume                    500 million

UPLOADS
  feed posts, assume                       100 million/day
  100M / 86,400                            ~ 1,160/s average, ~3,500/s peak
  story items, assume                      300 million/day  ~ 3,500/s average

FEED READS (Chapter 76)
  500M DAU x 10 sessions x 2 pages         = 10 billion feed pages/day
                                           ~ 116,000/s average, ~350,000/s peak
  read:write on posts                      ~ 100:1 by request count
```

**Media storage, Chapter 77:**

```
Photo: client-resized original ~1.5 MB + renditions ~1 MB     ~ 2.5 MB
Video: original + adaptive bitrate ladder                       ~ 30 MB
Mix, assume 80% photo, 20% video:
  80M x 2.5 MB = 200 TB/day     20M x 30 MB = 600 TB/day
  total                          ~ 800 TB/day ~ 290 PB/year logical

Stored with replication factor 3   ~ 870 PB/year
Stored with erasure coding ~1.4x   ~ 400 PB/year
```

**Metadata, also Chapter 77:**

```
Post row + media rows + indexes   ~ 1 KB       x 100M/day = 100 GB/day ~ 36 TB/year
Follow graph: 2B users x ~200 edges = 400B edges
  stored in both directions, ~30 B per edge     ~ 24 TB
Precomputed feeds: 500M actives x 500 entries x 16 B ~ 4 TB
```

**Bandwidth, Chapter 79:**

```
10B feed pages x 10 posts                     = 100B media fetches/day
                                              ~ 1.16 million/s average
Average mobile photo rendition ~150 KB:
  1.16M/s x 150 KB                            ~ 174 GB/s ~ 1.4 Tbps average, photos alone
Peak 3x, plus video                           many Tbps
```

**What the arithmetic says:**

- **Media is the cost.** Hundreds of petabytes a year of storage and terabits per second of egress mean storage tiering and CDN hit rate are financial decisions, not technical niceties. A 1% drop in hit rate at 4 Tbps is 40 Gbps more from origin.
- **Metadata needs sharding** (36 TB a year and growing), but it is ordinary rows and ordinary sharding (Chapter 42).
- **Feed reads at hundreds of thousands per second must not compute much.** Precomputed feeds are about 4 TB, which fits in a memory tier, so the read path can be lookups rather than queries.
- **The follow graph is large and skewed**, which Section 104.5.7 turns into a design rule.

### 104.5.3 API design

**Upload, in two steps, so that bytes never pass through the API servers:**

```http
POST /v1/media/uploads
Content-Type: application/json

{"type": "PHOTO", "sizeBytes": 1532211, "sha256": "9b1f...", "width": 1080, "height": 1350}

201 Created
{"uploadId": "up_8Hq2", "uploadUrl": "https://upload.example-cdn.com/up_8Hq2",
 "chunkSize": 524288, "expiresAt": "2026-12-03T11:15:00Z"}
```

The phone then sends chunks to `uploadUrl` with `Content-Range`, and after a dropped connection asks the upload service for the last committed offset and resumes from there. Chapter 103's media path uses the same resumable shape.

**Create the post:**

```http
POST /v1/posts
Idempotency-Key: 41f0c9d2-7a55-4e0b-9c1e-5d2b8f6e3a10

{"uploadIds": ["up_8Hq2", "up_8Hq3"], "caption": "Sunday at the coast", "locationId": 21890}

202 Accepted
{"postId": "3279448711032619520", "status": "PROCESSING"}
```

`202` because renditions do not exist yet (Chapter 2, Section 2.5.5). The phone shows the post immediately from its local copy, so the author never sees the processing delay.

**Feed and profile, cursor-paginated (Chapter 98):**

```http
GET /v1/feed?cursor=eyJzbmFwIjoi...&limit=10

200 OK
{
  "items": [{
    "postId": "3279448711032619520",
    "author": {"id": "1092", "username": "maya.k", "avatarUrl": "https://cdn.example.com/a/1092/150.jpg"},
    "media": [{
      "type": "PHOTO",
      "aspectRatio": 0.8,
      "placeholder": "LKO2?U%2Tw=w]~RBVZRi};RPxuwH",
      "renditions": [
        {"width": 1080, "url": "https://cdn.example.com/m/5f9c.../1080.avif"},
        {"width": 640,  "url": "https://cdn.example.com/m/5f9c.../640.avif"},
        {"width": 320,  "url": "https://cdn.example.com/m/5f9c.../320.avif"}
      ]
    }],
    "caption": "Sunday at the coast",
    "likeCount": 1204, "commentCount": 38, "likedByMe": false
  }],
  "nextCursor": "eyJzbmFwIjoi..."
}
```

Three response details carry design weight. **Several renditions** let the phone pick the smallest one that fills its screen, which is the largest single lever on egress. **A tiny placeholder** (a BlurHash string, a few dozen bytes) lets the phone paint a blurred preview before the image arrives, so the feed feels instant. **The cursor encodes a snapshot of the ranked feed,** so new posts arriving between pages do not shift items and produce duplicates.

**Engagement, idempotent by construction:**

```http
PUT    /v1/posts/{postId}/likes/me     -> 204   (liking twice is still one like)
DELETE /v1/posts/{postId}/likes/me     -> 204
POST   /v1/posts/{postId}/comments     -> 201, with Idempotency-Key
PUT    /v1/users/{userId}/followers/me -> 200 {"state": "FOLLOWING" | "REQUESTED"}
```

`PUT` on a resource named for the caller makes retries harmless without an idempotency key (Chapter 20), and `REQUESTED` covers private accounts that must approve followers.

### 104.5.4 Data model, IDs, and sharding

**Access patterns first:**

| Access pattern | Shape | Store |
|---|---|---|
| Profile grid: a user's posts, newest first | Range scan by author | PostgreSQL, sharded by author `user_id` |
| Post by id | Point lookup, extremely hot | Memcached in front of the author's shard |
| Who I follow, who follows me | Two range scans, skewed sizes | Edge tables stored in both directions, sharded by the first id |
| My feed | Ordered list of post ids | Redis sorted sets, or Cassandra for durability |
| Did I like these 10 posts | Batch point lookups by viewer | Likes by `user_id` |
| Who liked this post | Range scan by post | Likes by `post_id` |
| Counts | Read constantly, incremented constantly | Aggregated counters, cached |
| Media bytes | Write once, read many | Object storage plus CDN |

**Shard by author, so a profile is one shard.** Posts, their media rows, and the author's outgoing data live on the shard that owns the author's `user_id`. Many logical shards (thousands) are mapped onto fewer physical databases, so growth means moving logical shards between machines rather than resharding (Chapter 42, Section 42.5.2's virtual shards, which is the scheme Instagram published).

**IDs that carry their own shard and time.** Instagram's 2012 post *Sharding & IDs at Instagram* described generating 64-bit IDs inside PostgreSQL from a millisecond timestamp, the logical shard number, and a per-shard sequence. Adapted:

```sql
-- 41 bits: milliseconds since a custom epoch   (~69 years of range)
-- 13 bits: logical shard id                    (8,192 logical shards)
-- 10 bits: per-shard sequence, modulo 1024     (1,024 ids per ms per shard)
CREATE SEQUENCE shard_0042.post_id_seq;

CREATE OR REPLACE FUNCTION shard_0042.next_id(OUT result bigint) AS $$
DECLARE
    our_epoch  bigint := 1577836800000;   -- 2020-01-01T00:00:00Z
    seq_id     bigint;
    now_millis bigint;
    shard_id   int    := 42;
BEGIN
    SELECT nextval('shard_0042.post_id_seq') % 1024 INTO seq_id;
    SELECT FLOOR(EXTRACT(EPOCH FROM clock_timestamp()) * 1000) INTO now_millis;
    result := (now_millis - our_epoch) << 23;
    result := result | (shard_id << 10);
    result := result | seq_id;
END;
$$ LANGUAGE plpgsql;

CREATE TABLE shard_0042.posts (
    id           bigint      NOT NULL DEFAULT shard_0042.next_id(),
    author_id    bigint      NOT NULL,
    caption      text,
    location_id  bigint,
    status       smallint    NOT NULL DEFAULT 0,   -- 0 processing, 1 published, 2 removed
    created_at   timestamptz NOT NULL DEFAULT now(),
    PRIMARY KEY (id)
);
CREATE INDEX ON shard_0042.posts (author_id, id DESC) WHERE status = 1;
```

Any service holding a post id can find its shard without a lookup:

```java
public final class PostIds {
    private PostIds() {}

    public static int logicalShard(long id) {
        return (int) ((id >>> 10) & 0x1FFF);            // 13 bits
    }

    public static Instant createdAt(long id) {
        long millis = (id >>> 23) + 1_577_836_800_000L;
        return Instant.ofEpochMilli(millis);
    }
}
// physical database = shardMap.lookup(PostIds.logicalShard(id)), cached in every service
```

**IDs sort by time,** so "newest first" is `ORDER BY id DESC` with no separate timestamp index, and feed entries can be merged across shards by comparing ids.

**The follow graph is stored twice:**

```sql
-- On the follower's shard: "who do I follow?"   used by feed reads
CREATE TABLE following (follower_id bigint, followee_id bigint, created_at timestamptz,
                        PRIMARY KEY (follower_id, followee_id));

-- On the followee's shard: "who follows me?"    used by fan-out
CREATE TABLE followers (followee_id bigint, follower_id bigint, created_at timestamptz,
                        PRIMARY KEY (followee_id, follower_id));
```

**Two copies, because the two directions are different access patterns on different shards,** and a query that has to scan every shard to find a celebrity's followers is a query that cannot run. The follow service writes both, through an outbox so that a crash between the two writes is repaired rather than left inconsistent (Chapter 52).

**Likes are stored twice for the same reason:** `likes_by_post (post_id, user_id)` answers "who liked this", and `likes_by_user (user_id, post_id)` answers "did I like these ten posts" on one shard. The count is a third, separate thing, covered in Section 104.5.8.

### 104.5.5 The media pipeline

The first hard part, and Section 104.1's thread exhaustion.

**The rule: bytes and CPU never touch an API request thread.** The API servers handle small JSON requests in milliseconds. Uploading is handled by a separate upload service built for long-lived, slow connections, and processing by workers consuming a queue. Each tier scales on its own metric, and a surge of uploads cannot starve feed reads, because they no longer share anything.

**The phone does part of the work.** It resizes to the largest size the product displays (there is no point uploading 48 megapixels to show 1080 pixels wide), compresses, and starts uploading as soon as the user has chosen and edited the photo, while they are still typing the caption. Instagram's early team described this trick publicly as a large part of why posting felt instant. By the time the user taps Share, the upload is often finished.

**The processing pipeline:**

```
upload complete
    |
    v
Kafka: media.uploaded  (keyed by media id)
    |
    v
processing worker (sandboxed)
    1. verify hash and size against the upload declaration
    2. decode safely   (image decoders are an attack surface: isolate them)
    3. strip EXIF metadata, especially GPS coordinates
    4. renditions: 1080, 640, 320, 150 px, in AVIF/WebP and JPEG fallback
    5. placeholder: BlurHash string, stored with the media row
    6. perceptual hash, for matching known abusive images
    7. safety classifiers
    8. video: transcode to an adaptive bitrate ladder (Chapter 108)
    |
    v
object storage writes (immutable keys) -> media row READY
    |
    v
when every media item of a post is READY: post PUBLISHED -> Kafka: post.published
```

**Stripping location metadata is a safety requirement, not a nicety.** Photos taken on phones routinely embed precise GPS coordinates, and publishing them exposes where people live.

**Processing must be idempotent,** because Kafka delivers at least once and workers crash mid-job. Deterministic output keys make it so: rendering media `5f9c` at 640 pixels always writes `m/5f9c.../640.avif`, and doing it twice writes identical bytes to the same key.

```java
@Component
public class MediaProcessingWorker {

    private static final int[] WIDTHS = {1080, 640, 320, 150};

    private final ObjectStore store;
    private final ImageCodec codec;            // runs in a sandboxed process
    private final MediaRepository media;
    private final PostPublisher posts;

    // constructor omitted

    @KafkaListener(topics = "media.uploaded", groupId = "media-processing", concurrency = "8")
    public void process(MediaUploaded event) {
        MediaRecord rec = media.find(event.mediaId());
        if (rec.status() == MediaStatus.READY) return;       // redelivery: already done

        byte[] original = store.get(rec.uploadKey());
        if (!Sha256.of(original).equals(rec.declaredSha256())) {
            media.markFailed(rec.id(), "hash mismatch");
            return;
        }

        DecodedImage img = codec.decodeStrippingMetadata(original);   // EXIF and GPS removed
        for (int w : WIDTHS) {
            if (w > img.width()) continue;                            // never upscale
            byte[] avif = codec.encode(img.resize(w), Format.AVIF);
            byte[] jpeg = codec.encode(img.resize(w), Format.JPEG);
            // Deterministic keys: reprocessing overwrites with identical bytes.
            store.putImmutable(rec.keyFor(w, "avif"), avif);
            store.putImmutable(rec.keyFor(w, "jpg"),  jpeg);
        }

        media.markReady(rec.id(), BlurHash.encode(img), img.width(), img.height());

        // The last media item to finish publishes the post. The check and the
        // status change are one conditional UPDATE, so two workers finishing
        // the last two items at once publish exactly once.
        posts.publishIfAllMediaReady(rec.postId());
    }
}
```

`publishIfAllMediaReady` is a single statement, `UPDATE posts SET status = 1 WHERE id = ? AND status = 0 AND NOT EXISTS (SELECT 1 FROM post_media WHERE post_id = ? AND status <> 'READY')`, and only the worker whose update returns one row emits `post.published`, through an outbox.

**Read-your-writes for the author.** The author's phone already has the image, so it inserts the post into its own feed and profile grid locally the moment the API returns `202`. When the author's profile is fetched from the server, the profile service includes their own `PROCESSING` posts. Nobody else sees the post until it is `PUBLISHED`.

### 104.5.6 Media storage and delivery

**Make every media URL immutable, then cache it forever.** A rendition's bytes never change once written; an edited image is a new media id. Immutable objects get:

```http
Cache-Control: public, max-age=31536000, immutable
```

and the CDN, browsers, and the app's disk cache can all keep them without revalidation (Chapter 32). Invalidation becomes unnecessary because nothing is ever updated in place (Chapter 34's best case).

**The cache key is a design decision.** Section 104.1's CDN bill came from putting a per-request signature into the URL and letting the CDN treat each signature as a distinct object. Access control for media is still needed (private accounts, removed posts), so the signature must exist; it just must not fragment the cache:

```
WRONG  cache key = full URL including ?sig=...&exp=...
       every viewer, every request, a different key: hit rate ~0%

RIGHT  edge validates the signature, then caches on the PATH only
       /m/5f9c.../640.avif  is one object for every authorised viewer

ALSO   signatures with coarse expiry (hours, not per request),
       so even a naive key fragments the cache by a small factor
```

**Tiered storage, because popularity decays with age.** A post receives most of its views in its first days. Facebook's published photo storage work describes this tier structure directly: **Haystack** (OSDI 2010) packed many photos into large files with an in-memory index so a read costs one disk seek instead of several filesystem metadata lookups, and **f4** (OSDI 2014) moved older, less frequently read objects to erasure-coded warm storage, cutting the effective replication factor from 3.6 to 2.8 or 2.1 while keeping them online.

```
HOT    first days: replicated, fast media, behind an origin shield
WARM   weeks to years: erasure coded (~1.4x overhead instead of 3x)
CDN    in front of both; the hit rate decides what origin must serve
```

At hundreds of petabytes per year, the difference between 3x replication and 1.4x erasure coding is the difference between building one data centre's worth of disks and building two. Chapter 110 covers the blob store itself.

**Origin shield.** A tier of CDN caches between edge locations and origin means a newly viral image is fetched from origin once per shield region rather than once per edge location.

**Choose the rendition on the phone.** The app picks the smallest rendition at least as wide as the rendered size in physical pixels, and prefers AVIF where the device decodes it. Serving a 1080-pixel image into a 320-point slot on a low-density screen roughly quadruples the bytes for no visible benefit, which across a trillion image fetches is the largest lever on egress after the hit rate.

### 104.5.7 Feed generation

The second hard part. Chapter 105 treats news feed fan-out in full; this section covers the decisions specific to Instagram's shape.

**Fan-out on write, for ordinary authors.** When a post is published, a fan-out worker reads the author's followers and inserts the post id into each follower's precomputed feed. Reading the feed is then a single ordered range read. With a median follower count in the hundreds, this is cheap, and it moves work from the read path (hundreds of thousands per second) to the write path (thousands per second).

**Fan-out on read, for celebrities.** For an author with 12 million followers, fan-out on write is Section 104.1's 40-minute queue. Above a follower threshold, posts are not fanned out at all. Instead, each celebrity's recent posts are kept in a small cached list, and at read time the feed service merges the viewer's precomputed feed with the recent posts of the celebrities they follow. A viewer follows few such accounts, so the merge is a handful of extra cache reads.

**Fan out only to active followers.** A large share of any account's followers have not opened the app in weeks. Writing into their feeds is wasted work and wasted memory. The worker skips followers with no recent activity, and when such a user returns, their feed is rebuilt by pulling recent posts from the accounts they follow, once.

**And never let one author block everyone.** The fan-out job for a large author is split into chunks of a few thousand followers spread across many partitions, so it runs in parallel and ordinary authors' jobs are never queued behind it. Section 104.1's single shared queue was a head-of-line blocking problem as much as a fan-out problem.

```java
@Component
public class FanoutWorker {

    private static final long CELEBRITY_THRESHOLD = 1_000_000;
    private static final int  CHUNK = 5_000;
    private static final int  FEED_CAP = 500;

    private final FollowerStore followers;
    private final ActivityIndex activity;
    private final StringRedisTemplate redis;
    private final KafkaTemplate<String, FanoutChunk> kafka;
    private final CelebrityPosts celebrities;

    // constructor omitted

    @KafkaListener(topics = "post.published", groupId = "fanout-planner")
    public void plan(PostPublished post) {
        long count = followers.count(post.authorId());
        if (count >= CELEBRITY_THRESHOLD) {
            celebrities.addRecent(post.authorId(), post.postId(), post.publishedAtMillis());
            return;                                         // pulled at read time
        }
        // Split into chunks keyed by post and chunk index, NOT by author, so one
        // large author's chunks spread across partitions and run in parallel.
        List<List<Long>> pages = followers.pageIds(post.authorId(), CHUNK);
        for (int i = 0; i < pages.size(); i++) {
            kafka.send("fanout.chunks", post.postId() + ":" + i,
                       new FanoutChunk(post.postId(), post.publishedAtMillis(), pages.get(i)));
        }
    }

    @KafkaListener(topics = "fanout.chunks", groupId = "fanout-writer", concurrency = "16")
    public void write(FanoutChunk chunk) {
        List<Long> active = activity.filterActive(chunk.followerIds(), Duration.ofDays(30));
        String member = Long.toString(chunk.postId());
        // Score is the publish time in ms, which a double represents exactly.
        // The 64-bit post id itself would NOT survive conversion to a double.
        double score = chunk.publishedAtMillis();

        redis.executePipelined((RedisCallback<Object>) conn -> {
            for (long follower : active) {
                byte[] key = ("feed:" + follower).getBytes(StandardCharsets.UTF_8);
                conn.zSetCommands().zAdd(key, score, member.getBytes(StandardCharsets.UTF_8));
                conn.zSetCommands().zRemRange(key, 0, -(FEED_CAP + 1));   // keep newest 500
            }
            return null;
        });
    }
}
```

Each chunk is an independent, idempotent job: re-running it re-adds the same members with the same scores, which changes nothing, so Kafka's at-least-once delivery is harmless here.

**Reading the feed:**

```java
public FeedPage read(long viewerId, FeedCursor cursor, int limit) {
    if (cursor.snapshotId() != null) {
        return snapshots.page(viewerId, cursor, limit);      // stable pagination
    }

    // 1. Candidates: pushed posts plus pulled celebrity posts.
    Set<String> pushed = redis.opsForZSet().reverseRange("feed:" + viewerId, 0, 499);
    List<Long> celebs = following.celebritiesFollowedBy(viewerId);
    List<Long> pulled = celebrities.recentPosts(celebs, Duration.ofDays(3));

    List<Long> candidates = Stream.concat(pushed.stream().map(Long::parseLong), pulled.stream())
                                  .distinct().toList();

    // 2. Rank. If the ranking service is slow or down, fall back to newest first:
    //    a chronological feed is a degraded feed, an empty one is an outage.
    List<Long> ranked = ranker.rank(viewerId, candidates)
                              .timeout(Duration.ofMillis(150))
                              .onErrorReturn(chronological(candidates))
                              .block();

    // 3. Snapshot the ranked order so the next pages do not shift.
    String snapshotId = snapshots.save(viewerId, ranked, Duration.ofMinutes(30));

    // 4. Hydrate only the first page: metadata, renditions, counts, likedByMe.
    return hydrator.hydrate(viewerId, ranked.subList(0, Math.min(limit, ranked.size())),
                            FeedCursor.of(snapshotId, limit));
}
```

**Ranking** replaced the chronological feed in 2016. In outline, ranking is a pipeline: gather a few hundred candidates, fetch features (the viewer's past interactions with the author, the post's early engagement, media type, recency), score each candidate with models predicting the probability of actions such as liking, commenting, or spending time, combine those into one value, then apply rules for diversity (not five posts in a row from one author). The system design point is the **timeout with a chronological fallback**: ranking is an enhancement, and its failure must degrade the feed rather than empty it.

**Hydration is where the read fan-out actually happens.** Ten posts need ten post records, ten authors, their renditions, ten pairs of counts, and ten "liked by me" bits. Each is a batched multi-get against a cache (Memcached for post and user objects, the counter cache, and `likes_by_user` for the viewer), so a feed page is a handful of parallel round trips rather than dozens of sequential ones. Chapter 36's Memcached chapter and Facebook's *Scaling Memcache at Facebook* paper describe this tier.

**Unfollows and removals** are applied at read time: hydration drops posts whose author the viewer no longer follows, or which have been removed, so the precomputed feed never has to be scrubbed synchronously.

### 104.5.8 Counters and engagement

The third hard part: Section 104.1's single hot row.

**Separate the fact from the count.** Whether a user liked a post is a fact that must be exact and idempotent. How many users liked it is a number that may be approximate and a few seconds stale. They are stored differently.

**The fact: an idempotent insert, with an event in the same transaction:**

```java
@Service
public class LikeService {

    private final JdbcTemplate jdbc;     // the post's shard, routed by PostIds.logicalShard
    private final Outbox outbox;

    public LikeService(JdbcTemplate jdbc, Outbox outbox) {
        this.jdbc = jdbc;
        this.outbox = outbox;
    }

    @Transactional
    public void like(long viewerId, long postId) {
        int inserted = jdbc.update("""
            INSERT INTO likes_by_post (post_id, user_id, created_at)
            VALUES (?, ?, now())
            ON CONFLICT (post_id, user_id) DO NOTHING
            """, postId, viewerId);

        // Only a NEW like changes the count. A retried PUT inserts nothing,
        // emits nothing, and the count stays correct.
        if (inserted == 1) {
            outbox.append("post.liked", new PostLiked(postId, viewerId, +1));
        }
    }
}
```

The `likes_by_user` copy and the notification to the author are produced from the `post.liked` event, so the request path does one insert on one shard and nothing else.

**The count: aggregated before it is written.** A counter service consumes `post.liked` events, sums them per post in memory, and flushes once per second:

```
1,500 likes/s on one post
  -> one consumer partition (events keyed by post id)
  -> in-memory sum per post
  -> once per second:
       UPDATE post_counters SET likes = likes + 1500 WHERE post_id = ?   (one row lock per second)
       HINCRBY counts:3279448711032619520 likes 1500                      (cache)
```

**One update per second instead of fifteen hundred** removes the hot row entirely, and it is the same pre-aggregation pattern Chapter 102 uses for click events. For a post receiving so many likes that even one consumer partition is hot, shard the counter: split it into N sub-counters keyed `post_id:k`, increment a random one, and sum all N on read, which is cached anyway.

**Display approximately.** "1.2M likes" needs no exactness, so the cached count is shown as is. When the exact number matters (the author viewing their own post's insights), it is read from the durable counter row.

**Cache refills on hot keys need protection.** When the cached count for a very popular post expires, thousands of concurrent readers miss at once and all go to the database, which is a thundering herd. Instagram engineers have described exactly this problem for like counts on very popular posts, and the standard mitigation is the lease mechanism from Facebook's Memcache paper: the first reader to miss gets a lease and refills the cache, and everyone else briefly waits or uses the stale value (Chapter 34).

**Comments** are rows on the post's shard, paginated by id, with the count maintained the same way as likes. Comment ranking (showing the most relevant first) is a smaller instance of feed ranking.

### 104.5.9 Stories

**Stories differ from posts in exactly one dimension that matters: they expire after 24 hours.** That changes three design choices.

**Pull, not push, for the tray.** Writing every story into every follower's feed would create millions of entries that live for a day. Instead, each author has a cached record of their active stories (ids and expiry times). When a viewer opens the app, the tray service reads the "has active story" record for each account the viewer follows, in one multi-get, ranks the authors (close friends and frequent interactions first, unseen before seen), and returns the tray. A viewer follows hundreds of accounts, so this is hundreds of cache keys in one batched call, which is cheap.

**Expiry is a read-time filter plus a background job.** The tray ignores stories past `expires_at`, so nothing depends on the cleanup job having run. Expired story media is then moved out of the hot path: kept privately for the author's archive or deleted, depending on settings.

**Seen state and viewer lists are high-volume writes.** Every view writes "viewer saw story" twice, once for the viewer's tray (which stories are unseen) and once for the author's viewer list. Both are append-only, keyed for their reader (`seen:{viewerId}` and `viewers:{storyId}`), written asynchronously, and expire after the story does.

**Prefetch is what makes stories feel instant.** The app downloads the first segment of the first few stories in the tray before the user taps, so the first story plays immediately.

### 104.5.10 Explore, search, and notifications

**Explore recommends posts from accounts the viewer does not follow,** so it cannot start from the follow graph. Instagram's 2019 engineering post on the Explore recommender describes the general shape: learn embeddings of accounts from interaction sequences, generate candidates from accounts similar to those the viewer engages with, then rank them through successively more expensive models, a cheap model over many thousands of candidates, a heavier one over hundreds, and the most expensive over the final few dozen. **The multi-stage funnel is the system design idea,** because no single model can be both accurate enough and cheap enough to score everything.

**Search** is a typeahead over usernames, full names, and hashtags, served by an index (Chapter 120) and personalised by boosting accounts in the viewer's graph.

**Notifications** come from events: `post.liked`, `comment.created`, `user.followed`. A notification service (Chapter 122) aggregates them ("maya.k and 99 others liked your post") so a popular post produces a handful of notifications rather than thousands of pushes.

### 104.5.11 Scaling and failure handling

**Scaling, component by component:**

| Component | How it scales | Limit to watch |
|---|---|---|
| API servers | Stateless, add instances | Never share pools with uploads |
| Upload service | Separate fleet for slow connections | Concurrent connections, not request rate |
| Processing workers | Kafka partitions, add workers, autoscale on lag | CPU per rendition, video transcode time |
| Object storage | Add capacity, tier by age | Cost per petabyte, erasure coding repair traffic |
| CDN | Provider capacity, multiple CDNs | Hit rate, cache key fragmentation |
| PostgreSQL shards | Move logical shards between machines | Hot shards for very popular authors |
| Feed store | Redis cluster by viewer | Memory: only active users, capped at 500 entries |
| Fan-out | Chunked jobs, many partitions | Lag on large authors near the threshold |
| Counters | Pre-aggregation, sharded counters | Consumer partition hot spots |
| Caches | Memcached pools by object type | Thundering herd on hot keys: leases |

**Failure handling:**

| Failure | User sees | Design response |
|---|---|---|
| Processing backlog | Post shows as uploading longer | Author sees it locally; autoscale workers on Kafka lag |
| Ranking service slow | Chronological feed | 150 ms timeout, chronological fallback |
| Feed store node lost | Slightly older feed | Rebuild by pulling recent posts from followed accounts |
| Counter service down | Counts frozen | Events retained in Kafka; counts catch up |
| Shard primary down | Writes fail for one slice of users | Failover (Chapter 48); reads continue from replicas and cache |
| Memcached node lost | Higher latency | Consistent hashing limits the remapped share (Chapter 50); leases prevent herds |
| CDN provider degraded | Slow images | Multi-CDN steering by measured performance |
| Region down | Reconnect elsewhere | Stateless tiers in every region; databases fail over; feeds rebuild |

**The pattern behind the table** is that the read path has a cheaper answer at every level: ranked feed, else chronological; precomputed feed, else pulled; fresh count, else cached count; nearest CDN, else another. **Each fallback is less good and still useful,** which is what availability over consistency means for a feed.

## 104.6 Architecture Diagram

```mermaid
graph TB
    P[Phone] -->|small JSON| API[API servers<br/>stateless]
    P -->|resumable chunks| UP[Upload service<br/>separate fleet]
    P -->|images, video| CDN[CDN edge<br/>cache key = path only]
    CDN --> SH[Origin shield] --> OS[(Object storage<br/>hot replicated, warm erasure coded)]

    UP --> OS
    UP --> K1[[Kafka: media.uploaded]]
    K1 --> MW[Processing workers<br/>sandboxed decode, strip EXIF<br/>renditions, safety checks]
    MW --> OS
    MW --> PG[(PostgreSQL shards<br/>posts, media, follows, likes<br/>sharded by user id)]
    MW --> K2[[Kafka: post.published]]

    K2 --> FP[Fan-out planner<br/>celebrity threshold]
    FP --> K3[[Kafka: fanout.chunks]]
    K3 --> FW[Fan-out writers<br/>active followers only]
    FW --> FS[(Feed store<br/>Redis sorted sets, cap 500)]
    FP --> CP[(Celebrity recent posts)]

    API --> FD[Feed service<br/>merge, rank, snapshot]
    FD --> FS
    FD --> CP
    FD --> RK[Ranking<br/>150 ms timeout]
    FD --> HY[Hydrator] --> MC[(Memcached<br/>posts, users, leases)]
    MC -.miss.-> PG

    API --> LK[Like service<br/>idempotent insert + outbox]
    LK --> PG
    LK --> K4[[Kafka: post.liked]]
    K4 --> CT[Counter aggregator<br/>flush once per second]
    CT --> CC[(Counter cache + rows)]
    K4 --> NT[Notifications]
```

```
                                PHONE
          small JSON |          | resumable chunks          | image/video bytes
                     v          v                           v
              API SERVERS   UPLOAD SERVICE             CDN EDGE (key = path only)
              (stateless)   (slow connections)              |
                     |          |                       ORIGIN SHIELD
                     |          v                           |
                     |     Kafka media.uploaded       OBJECT STORAGE
                     |          |                     hot: replicated
                     |    PROCESSING WORKERS -------> warm: erasure coded
                     |    sandbox, strip GPS,
                     |    renditions, safety
                     |          |
                     |   posts PUBLISHED -> Kafka post.published
                     |                         |
                     |                  FAN-OUT PLANNER
                     |          followers < 1M |         >= 1M
                     |                         v            \
                     |           chunks of 5,000 across      celebrity recent-posts list
                     |           many partitions               (pulled at read time)
                     |                         |
                     |           FAN-OUT WRITERS (active followers only)
                     |                         |
                     |                 FEED STORE: Redis zset per viewer, cap 500
                     v                         |
              FEED SERVICE: pushed + pulled -> RANK (timeout -> chronological)
                     |        -> snapshot for paging -> HYDRATE (Memcached multi-get)
                     |
              LIKE SERVICE: INSERT ... ON CONFLICT DO NOTHING + outbox
                     |
              Kafka post.liked -> COUNTER AGGREGATOR (one write per post per second)
                               -> notifications (aggregated)
```

## 104.7 Request Flow

**Posting a photo:**

```mermaid
sequenceDiagram
    participant P as Phone
    participant U as Upload service
    participant API as API
    participant K as Kafka
    participant W as Processing worker
    participant S as Object storage
    participant F as Fan-out

    Note over P: user picks and edits photo, upload starts before caption is done
    P->>U: POST /v1/media/uploads
    U-->>P: uploadId, uploadUrl
    P->>U: chunks with Content-Range
    U->>S: store original
    U->>K: media.uploaded
    P->>API: POST /v1/posts, uploadIds, Idempotency-Key
    API-->>P: 202 PROCESSING
    Note over P: post shown locally from the phone's own copy
    K->>W: media.uploaded
    W->>S: renditions at deterministic keys
    W->>W: media READY, conditional publish
    W->>K: post.published
    K->>F: plan fan-out, below celebrity threshold
    F->>F: chunks of 5,000, active followers only
    Note over F: followers see the post within seconds
```

**Loading the feed:**

```mermaid
sequenceDiagram
    participant P as Phone
    participant FD as Feed service
    participant FS as Feed store
    participant CP as Celebrity posts
    participant RK as Ranking
    participant MC as Memcached
    participant CDN as CDN

    P->>FD: GET /v1/feed
    FD->>FS: ZREVRANGE feed viewer 0 499
    FD->>CP: recent posts of followed celebrities
    FD->>RK: rank 540 candidates
    RK-->>FD: ranked ids within 150 ms
    FD->>FD: save snapshot for pagination
    FD->>MC: multi-get posts, authors, counts, likedByMe
    MC-->>FD: hydrated items
    FD-->>P: 10 items with renditions and placeholders
    P->>P: paint placeholders immediately
    P->>CDN: GET 640.avif for each visible item
    CDN-->>P: cached image, no origin trip
```

1. **Upload bytes go to a separate service**, and start before the user finishes the caption.
2. **Post creation returns 202** and the author sees the post locally at once.
3. **Processing is asynchronous, sandboxed, and idempotent**, publishing the post exactly once when all media are ready.
4. **Fan-out is chunked, skips inactive followers, and skips celebrities entirely.**
5. **The feed merges pushed and pulled candidates, ranks with a fallback, and snapshots for stable paging.**
6. **Hydration is batched multi-gets,** and images come from the CDN on a path-only cache key.

## 104.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Upload service | Receives bytes | Shares threads with reads | Separate fleet, resumable chunks |
| Processing workers | Renditions and checks | Inline processing; unsafe decoding | Async via Kafka, sandboxed codecs |
| Metadata stripping | Privacy | Publishes home GPS coordinates | Strip EXIF on every image |
| Rendition keys | Idempotent output | Duplicate or partial objects on retry | Deterministic, immutable keys |
| Publish step | Post visibility | Published twice or never | Conditional update plus outbox |
| CDN cache key | Hit rate | Per-request signatures fragment the cache | Validate at edge, key on path |
| Storage tiers | Cost | Everything at 3x replication | Erasure-coded warm tier |
| ID generator | Shard and time in the id | Lookups to find a post's shard | 41-bit time, 13-bit shard, 10-bit sequence |
| Follow edges | Both directions | Scatter-gather to find followers | Stored twice, outbox-repaired |
| Fan-out | Feed population | Celebrity blocks the queue | Threshold, chunking, active followers only |
| Feed store | Precomputed feeds | Unbounded memory | Cap at 500, active users only |
| Ranking | Ordering | Outage empties the feed | Timeout and chronological fallback |
| Hydrator | Assembles items | Sequential lookups | Batched multi-gets, leases |
| Like service | The fact | Double counting on retry | `ON CONFLICT DO NOTHING`, count only new likes |
| Counter aggregator | The number | Hot row lock | Per-second pre-aggregation, sharded counters |
| Stories tray | 24-hour content | Push fan-out of short-lived entries | Pull from cached active-story records |

## 104.9 Production Example

**Instagram's engineering blog** documented the early architecture in unusual detail. *Sharding & IDs at Instagram* (2012) describes the logical-shard scheme and the PostgreSQL-generated 64-bit IDs that Section 104.5.4 adapts. *Storing hundreds of millions of simple key-value pairs in Redis* describes mapping media ids to user ids for hundreds of millions of photos by bucketing keys into Redis hashes, which cut memory dramatically compared with one top-level key per photo, a good example of Chapter 78's memory estimation turning into a data-structure decision. Chapter 37's SQL chapter and Chapter 54's RabbitMQ chapter cover their use of PostgreSQL and of Celery workers for asynchronous jobs.

**Lisa Guo's QCon 2017 talk, *Scaling Instagram Infrastructure***, covers the later architecture after the move into Facebook's data centres: Django application servers, PostgreSQL, Cassandra, and Memcached across multiple regions, the effort to make Python efficient at that scale, and the problem of like counts on extremely popular posts, which Section 104.5.8 addresses with aggregated counters and Memcache-style leases. Instagram has also published work on Cassandra tail latency (the RocksDB-based storage engine they called Rocksandra) and on turning off Python's garbage collector to improve memory sharing between worker processes.

**Facebook's photo storage papers**, Haystack (2010) and f4 (2014), are the published reference for the media tier in Section 104.5.6: why per-photo filesystem metadata is too expensive at this scale, and why age-based tiering into erasure-coded warm storage saves so much. **Facebook's *Scaling Memcache at Facebook* (NSDI 2013)** describes leases, regional pools, and the invalidation pipeline behind the hydration tier.

**Instagram's 2019 post *Powered by AI: Instagram's Explore recommender system*** describes the multi-stage candidate generation and ranking funnel in Section 104.5.10.

## 104.10 Advantages

- **Uploads cannot starve reads,** because bytes and processing run on separate fleets.
- **Perceived speed is high:** early upload, local rendering, placeholders, and prefetch hide asynchronous work.
- **Immutable media caches forever,** so the CDN serves the overwhelming majority of bytes.
- **Erasure-coded warm storage** roughly halves the disk cost of old media.
- **IDs locate their own shard and sort by time,** removing lookups and indexes.
- **Hybrid fan-out** keeps feed reads cheap and celebrity posts tractable.
- **Pre-aggregated counters** turn thousands of row updates into one per second.
- **Every read-path component has a degraded fallback,** so partial failures produce worse feeds rather than errors.

## 104.11 Limitations

- **Followers of large accounts see posts slightly differently** (pulled rather than pushed), and the threshold must be tuned.
- **Counts are approximate and briefly stale.**
- **Precomputed feeds cost memory** and must be rebuilt for returning users.
- **Ranking makes feeds harder to reason about and debug**, and its quality depends on models outside this design.
- **Duplicate storage of edges and likes** must be kept consistent through outboxes and repair jobs.
- **Media processing adds seconds** before followers can see a post.
- **Hundreds of petabytes of media** make storage cost a permanent engineering concern.
- **Sharding by author creates hot shards** for extremely popular accounts, mitigated mostly by caching.

## 104.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Separate upload fleet | Reads isolated from uploads | Another service to run | Section 104.1's thread exhaustion |
| Async processing | Fast API, retries, scaling on lag | Post visible after seconds | Seconds of CPU on request threads |
| Client-side resize | Less upload and storage | Client complexity and device variance | Uploading 48 MP to show 1080 px |
| Immutable media URLs | Cache forever, no invalidation | Edits create new objects | CDN revalidation and stale images |
| Path-only cache key | High hit rate with access control | Edge must validate signatures | Section 104.1's CDN bill |
| Erasure-coded warm tier | ~1.4x instead of 3x | Slower reads and repair traffic | Twice the disks for old media |
| Fan-out on write | Cheap reads | Write amplification per follower | Feed reads compute on every load |
| Celebrity pull | Bounded fan-out | Read-time merge | 40-minute fan-out queues |
| Active-follower fan-out | Less work and memory | Rebuild on return | Writing feeds nobody reads |
| Ranked feed | Engagement | Complexity, fallback needed | Chronological only |
| Aggregated counters | No hot rows | Approximate, delayed counts | Lock queue on popular posts |

The trade at the centre: **the system accepts seconds of delay and approximate numbers in exchange for a read path that is always fast, always cheap, and never blocked by the write path.**

## 104.13 Common Mistakes

- **Processing media inside the upload request.**
- **Routing upload bytes through API servers** that also serve reads.
- **Keeping EXIF location data** in published images.
- **Non-deterministic rendition keys,** so retries create orphans or duplicates.
- **Per-request URL signatures in the CDN cache key.**
- **Storing all media at 3x replication forever.**
- **Fanning out celebrity posts on write.**
- **One shared fan-out queue,** so a large author blocks everyone.
- **Fanning out to inactive followers.**
- **Using 64-bit IDs as Redis sorted set scores,** which lose precision as doubles.
- **No fallback when ranking fails.**
- **Offset pagination on a ranked feed,** producing duplicates between pages.
- **`UPDATE ... SET count = count + 1` on every like.**
- **Counting retried likes twice.**
- **Pushing stories into every follower's feed.**

## 104.14 Interview Questions

1. Walk through a photo upload from the phone to followers' feeds. Where is it synchronous and why?
2. Why should upload bytes never pass through the API servers?
3. How would you design media storage for hundreds of petabytes per year?
4. Your CDN hit rate drops from 97% to 10%. What do you check first?
5. Fan-out on write or on read? What about an account with 300 million followers?
6. How do you generate post IDs across thousands of shards? What do you want the ID to encode?
7. A post receives 2,000 likes per second. How do you keep the count correct and the database alive?
8. How do you paginate a ranked feed without duplicates?
9. The ranking service is down. What does the user see?
10. How do stories differ in design from posts, and why?
11. Estimate egress bandwidth for feed images. What are the two biggest levers to reduce it?
12. How does the author see their post instantly when processing takes seconds?

## 104.15 Production Best Practices

- **Upload directly to a dedicated, resumable upload service,** never through API servers.
- **Resize on the phone and start uploading before the user taps Share.**
- **Process asynchronously in sandboxed workers,** with deterministic, immutable output keys.
- **Strip EXIF and GPS metadata from every published image.**
- **Publish posts with a conditional update and an outbox,** exactly once.
- **Serve media with `immutable`, year-long cache headers,** and key the CDN on the path only.
- **Tier storage by age** into erasure-coded warm storage, with an origin shield in front.
- **Return several renditions and a placeholder;** let the phone choose the smallest that fits.
- **Generate IDs that encode time and logical shard.**
- **Store follow edges and likes in both directions** for their two access patterns.
- **Use hybrid fan-out:** push for ordinary authors, pull for celebrities, active followers only, chunked across partitions.
- **Cap precomputed feeds** and score sorted sets by time, not by 64-bit id.
- **Rank with a timeout and a chronological fallback,** and snapshot ranked feeds for pagination.
- **Separate the like fact from the like count;** pre-aggregate counts and use leases on hot cache keys.
- **Pull stories at read time** from cached per-author records.
- **Give every read-path component a cheaper fallback.**

## 104.16 Summary

Instagram stores and serves photos and videos, maintains a follow graph, and builds a ranked feed for every user, with likes, comments, stories, and recommendations around it. Section 104.1 shows how it fails when built as an ordinary CRUD application: resizing photos on request threads exhausted the pool and stopped feeds loading every evening, fanning out a 12-million-follower post through one shared queue delayed every other post by forty minutes, incrementing a like count on a single row locked a whole shard, and per-request signatures in the CDN cache key turned a 97% hit rate into a bill 33 times the forecast.

**The arithmetic says media is the cost.** A hundred million uploads a day is only about a thousand writes per second of metadata, but it is around 800 terabytes a day of media and terabits per second of egress. That makes the media pipeline, the CDN, and storage tiering the centre of the design. Bytes go to a dedicated resumable upload service, processing runs asynchronously in sandboxed workers that strip location metadata and write renditions to deterministic immutable keys, and posts are published exactly once when all their media are ready. Immutable URLs are cached for a year, the CDN keys on the path rather than the signature, and older media moves to erasure-coded warm storage, which is the lesson of Facebook's Haystack and f4 work.

**The feed's cost is set by the largest follower count.** Ordinary authors' posts are pushed into the precomputed feeds of their active followers, in chunks spread across many partitions so that no author can block another. Celebrities' posts are not fanned out at all; they are pulled and merged at read time. The feed service merges candidates, ranks them with a timeout and a chronological fallback, snapshots the ranked order so pagination is stable, and hydrates the page through batched cache reads. IDs that encode a millisecond timestamp and a logical shard make every post locatable and time-sortable without lookups.

**Engagement separates the fact from the number.** A like is an idempotent insert whose event is written in the same transaction, so retries never double count, and the count is aggregated in memory and written once per second per post, with sharded counters and cache leases for the most extreme cases. Stories, which expire in a day, are pulled from per-author records rather than pushed. Throughout, the system trades seconds of delay and approximate numbers for a read path that is always fast and never blocked by writes, and every component on that path has a cheaper fallback, so failure produces a slightly worse feed rather than an empty screen.

## 104.17 Quick Revision Notes

- **Four systems:** media pipeline, media delivery, feed, engagement. Each has a different dominant constraint.
- **Numbers:** ~100M posts/day (~1,200/s), ~800 TB media/day, ~350,000 feed reads/s peak, Tbps of image egress.
- **Bytes never on API threads.** Dedicated resumable upload service; async sandboxed processing.
- **Phone resizes and uploads early;** author sees the post locally; API returns 202.
- **Strip EXIF/GPS.** Deterministic immutable rendition keys make retries safe.
- **CDN:** `immutable`, one-year TTL, **cache key = path only**, origin shield.
- **Storage tiers:** hot replicated, warm erasure coded (Haystack, f4).
- **IDs:** 41-bit ms time + 13-bit logical shard + 10-bit sequence. Sort by time, locate shard.
- **Shard by author;** follow edges and likes stored in both directions.
- **Hybrid fan-out:** push below a follower threshold, pull for celebrities, active followers only, chunked across partitions.
- **Feed store:** Redis zset per viewer, cap 500, **score = time, not the 64-bit id.**
- **Rank with a timeout, fall back to chronological;** snapshot for pagination.
- **Likes:** `INSERT ... ON CONFLICT DO NOTHING` + outbox; counts aggregated per second; sharded counters; leases.
- **Stories:** pull from per-author active-story records; expiry filtered at read time.

## 104.18 Mini Quiz

1. Why did resizing photos inside the upload request stop feeds from loading?
2. Why does including a per-request signature in the CDN cache key matter so much?
3. Why are celebrity posts pulled at read time instead of pushed?
4. Why should a Redis sorted set feed use the publish time as the score rather than the post ID?
5. How does the like path stay correct when the phone retries a like request?
6. Why is the like count written once per second rather than once per like?
7. Why are follow edges stored twice?
8. What should the feed service do when ranking is slow, and why?

**Answers**

1. Because the upload requests held API worker threads for the whole time it took to receive, resize, and store the photo, about 2.4 seconds each, and by Little's law 900 uploads per second at 2.4 seconds is about 2,160 requests in flight against a pool of 2,000 threads. Feed reads used the same pool, so they queued behind photo processing. The fix is isolation: upload bytes go to a separate service built for slow connections, processing runs in workers that consume a queue, and the API servers handle only small JSON requests. Each tier then scales on its own metric, and no surge of uploads can starve reads.

2. Because a CDN serves an object from cache only when a later request maps to the same cache key. If the key includes a signature that is different for every request, every request is a unique object, the hit rate falls to nearly zero, and the origin serves all traffic. At terabits per second, that multiplies origin egress and cost by the inverse of the old miss rate, about 33 times when the hit rate was 97%. Access control is still needed, so the signature must be validated, but at the edge, after which the response is cached on the path alone. Coarse signature expiry reduces the damage even when a naive key is used.

3. Because fan-out on write costs one feed insertion per follower, so a post by an account with 12 million followers is 12 million writes, which at a few thousand per second is tens of minutes, and other authors' posts wait behind it in a shared queue. The followers of very large accounts get the post late and everyone else gets theirs late too. Above a follower threshold, posts are instead stored once in a small recent-posts list, and at read time the feed service merges the viewer's precomputed feed with the recent posts of the few celebrities they follow. The merge costs a few extra cache reads per feed load, which is far cheaper than millions of writes per post.

4. Because Redis sorted set scores are double-precision floating point numbers, which represent integers exactly only up to 2 to the power 53. A 64-bit ID that packs a 41-bit timestamp into its top bits is far larger than that, so converting it to a double rounds away the low bits, and IDs created in the same millisecond, or close together, can collide or misorder. Publish time in milliseconds is well within the exact range, so it is a safe score, and the post ID is stored as the member, where it is a string and loses nothing.

5. Because the like itself is an insert into a table whose primary key is the post and user pair, with `ON CONFLICT DO NOTHING`. A retry tries to insert the same pair, inserts nothing, and the service sees zero affected rows. The event that drives the count is written to an outbox in the same transaction only when a row was actually inserted, so a retry neither creates a second like nor emits a second increment. The API uses `PUT` on a resource named for the caller, which makes the idempotency visible in the contract as well as in the implementation.

6. Because a single row can only be updated a few hundred times per second when every update takes a row lock, and a popular post receives thousands of likes per second. Updating per like creates a queue of transactions waiting for the lock, which exhausts the shard's connection pool and affects every other request on that shard. Aggregating like events in memory per post and writing the sum once per second turns any rate of likes into one locked update per second per post. For posts so hot that even one consumer partition struggles, the counter is split into several sub-counters that are summed on read. The cost is a count that is approximate for about a second, which nobody can perceive.

7. Because the two directions are different access patterns that land on different shards. Feed reads need "who does this viewer follow", which is served from the viewer's shard. Fan-out needs "who follows this author", which is served from the author's shard. Storing only one direction would force the other query to scatter across every shard, which for a celebrity's millions of followers is a query that cannot run within any reasonable budget. The cost of storing edges twice is keeping the copies consistent, which the follow service handles by writing through an outbox and running a repair job.

8. Return a chronological feed. Ranking is called with a short timeout, around 150 milliseconds, and if it is slow or failing the service orders the candidates it already has by recency and continues to hydration. A chronological feed is less engaging, but it is a complete and useful feed, while waiting on ranking would make the whole feed slow and failing on ranking would show the user an empty screen. Ranking is an enhancement on top of the candidate set, so its failure should degrade the result rather than remove it.

## 104.19 Hands-on Exercise

**Part 1: exhaust the pool.** Build an upload endpoint that resizes images on the request thread, sharing a thread pool with a feed endpoint. Load test uploads and measure feed latency. Then move uploads to a separate service with Kafka-driven processing and repeat.

**Part 2: idempotent processing.** Implement the processing worker with deterministic keys and a conditional publish. Kill it mid-job repeatedly and confirm every post is published exactly once with no orphaned objects.

**Part 3: strip metadata.** Take photos with your phone's location enabled, run them through your pipeline, and verify with an EXIF tool that no coordinates survive.

**Part 4: break the CDN.** Put a CDN or a caching reverse proxy in front of an image store. Serve with per-request signatures in the cache key and measure hit rate. Validate signatures at the edge and key on path, and measure again.

**Part 5: fan-out under skew.** Generate a follow graph with a power-law distribution. Implement pure fan-out on write and measure the time to deliver a post from the largest account. Add the celebrity threshold, chunking, and active-follower filtering, and compare both the delay and the total writes.

**Part 6: the sorted set precision bug.** Insert post IDs as Redis sorted set scores and find two that collide or misorder. Switch to time-based scores.

**Part 7: the hot like.** Drive 2,000 likes per second at one post with per-like `UPDATE`s and watch lock waits. Add an outbox and a per-second aggregator, and compare database load and the like endpoint's p99.

**Part 8: estimate your own egress.** Using your feed's real page size and image sizes, compute daily egress at 1 million users. Then compute the saving from choosing renditions by screen size, and from a 2% improvement in CDN hit rate.

## 104.20 Further Reading

- Instagram Engineering, *Sharding & IDs at Instagram* (2012).
- Instagram Engineering, *Storing hundreds of millions of simple key-value pairs in Redis*.
- Lisa Guo, *Scaling Instagram Infrastructure*, QCon London 2017.
- Instagram Engineering, *Powered by AI: Instagram's Explore recommender system* (2019).
- Instagram Engineering, *Dismissing Python Garbage Collection at Instagram* (2017), and the post on Rocksandra and Cassandra tail latency (2018).
- Beaver and colleagues, *Finding a needle in Haystack: Facebook's photo storage*, OSDI 2010.
- Muralidhar and colleagues, *f4: Facebook's Warm BLOB Storage System*, OSDI 2014.
- Nishtala and colleagues, *Scaling Memcache at Facebook*, NSDI 2013.
- The BlurHash project, for compact image placeholders.
- Chapter 20 for idempotency, Chapter 32 for CDNs, Chapter 34 for cache invalidation and leases, Chapter 36 for Memcached, Chapter 42 for sharding and virtual shards, Chapter 52 for the outbox, Chapters 75 to 79 for the estimates, Chapter 105 for feed fan-out in depth, Chapter 108 for video delivery, Chapter 110 for blob storage, and Chapter 122 for notifications.

---

**Next chapter: Chapter 105, News Feed: Facebook and Twitter Timeline.** The fan-out problem in full: why Twitter and Facebook arrived at different answers to the same question, how hybrid push and pull is tuned, and how ranking, pagination, and consistency work when hundreds of millions of feeds must load in under a second.
