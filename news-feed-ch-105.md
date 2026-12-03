# Chapter 105: News Feed: Facebook and Twitter Timeline

## 105.1 Problem Statement

A social app has 40 million daily users. Its home feed is built the obvious way: when you open the app, the feed service looks up everyone you follow and asks the database for their recent posts.

```sql
SELECT * FROM posts
WHERE author_id IN (/* the 300 accounts this user follows */)
ORDER BY created_at DESC
LIMIT 50;
```

**At 60,000 feed opens per second in the evening peak, p99 feed latency is 4.2 seconds.** The posts table is sharded across 64 database shards by author, so one feed open becomes a scatter across most of them, and every shard does a sort for every user. Database CPU sits at 90 percent from 7 PM to 11 PM.

The team rebuilds it the other way round. When someone posts, a fan-out worker writes the post's ID into a precomputed timeline in Redis for every one of their followers. Reading a feed becomes one Redis range read. **p99 drops to 8 milliseconds.** Everyone celebrates.

Then a televised awards show happens.

**A pop star with 31 million followers posts six times in ten minutes.** Each post is 31 million Redis writes. The fan-out fleet sustains 400,000 writes per second, so each of her posts occupies the entire fleet for 78 seconds. Forty other celebrities, averaging 8 million followers, are posting too. **The fan-out queue reaches 41 minutes of lag.** An ordinary user's post to their 150 friends sits in the same queue behind 960 million celebrity deliveries, so a message saying "on my way, 5 minutes" arrives 41 minutes later.

**And Redis holds 2.1 TB of timelines,** most of them for users who have not opened the app in months, rewritten on every post from anyone they follow and never read.

**Then a third complaint arrives from the product team:** a user following 900 accounts receives 1,400 new posts a day and scrolls through about 40. A purely chronological feed shows them whichever 40 were posted most recently, which is mostly noise from high-volume accounts, and the post from their sister announcing a pregnancy is item 312.

**Fan-out is a choice about when to pay: at write time, in proportion to followers, or at read time, in proportion to followees. Neither is right for every account, so the production answer is both, chosen per author. And once the feed is ranked, the timeline stops being the answer and becomes the candidate list.**

## 105.2 Why This Problem Exists

**A feed is a join between the social graph and the content store, evaluated for every user, many times a day.** "Posts by people I follow, newest first" is one line of SQL, and at scale it is the most expensive query in the company.

**Reads vastly outnumber writes.** A user opens the feed many times a day and posts rarely, so moving work from the read path to the write path is the obvious optimisation. That is why fan-out on write exists.

**But the follower distribution is a power law.** The median account has a few hundred followers; the largest have tens of millions. Fan-out on write costs one write per follower per post, so the average is cheap and the tail is unbounded. Chapter 9's lesson applies directly: **when a distribution has a long tail, the right answer is often two mechanisms rather than one clever mechanism.**

**Most precomputed work is wasted.** A timeline written for a user who never opens the app is pure cost, and in any consumer product a large fraction of registered users are inactive on any given day.

**Freshness is a user-visible requirement.** A post that appears forty minutes late is a product bug even though nothing was lost, which turns fan-out lag into a latency SLO rather than a background-job metric.

**And attention is the scarce resource, not storage.** Once a user follows more content than they can read, the order of the feed decides what they see at all. Chronological order is one ranking function, and usually not the best one.

## 105.3 Real World Analogy

Newspapers, and two ways of getting them.

**Home delivery (fan-out on write).** The paper is printed, and a carrier walks a route putting one copy in every subscriber's letterbox. In the morning you open the door and the paper is already there: reading is instant. The cost is paid by the carrier, once per subscriber, whether or not you read it today. The letterboxes of people on holiday fill up with papers nobody reads.

**The newsstand (fan-out on read).** Nothing is delivered. When you want to read, you walk to the newsstand and pick up a copy of each paper you follow. Publishing is free; the cost is paid by you, every time you read, and it grows with the number of papers you follow.

**The celebrity problem is the national daily.** A local newsletter with 300 subscribers is happy to hand-deliver. A national paper with 30 million readers cannot get a carrier to every door before breakfast, so it ships bundles to newsstands, and readers pick it up on the way. **That is the hybrid: small publishers deliver, huge publishers are collected,** and your morning reading is the letterbox plus a stop at the stand for the two or three big papers you take.

**And ranking is an editor.** You subscribe to forty papers and have twenty minutes. An editor who knows you reads all forty and hands you the twelve articles you would most want, in the order you would want them. That editor needs every paper in front of them first, which is why the hybrid's job ends at assembling candidates.

## 105.4 Simple Explanation

**A news feed shows each user recent content from the accounts they follow, ordered by recency or by predicted interest.**

**Two ways to build it:**

```
FAN-OUT ON WRITE (push)
  on post:  for each follower F: append post_id to timeline[F]
  on read:  return timeline[me][0..50]
  write cost: O(followers)      read cost: O(1), one range read
  breaks on: celebrities, and wasted work for inactive users

FAN-OUT ON READ (pull)
  on post:  store the post once
  on read:  for each account A I follow: fetch recent posts of A, merge, sort
  write cost: O(1)              read cost: O(followees)
  breaks on: read latency and read load, every single feed open
```

**The hybrid, which is what production systems run:**

```
Author has fewer than ~1M followers  -> push into followers' timelines
Author has more                      -> do not push; followers pull at read time

Read = my precomputed timeline  +  recent posts of the few celebrities I follow
       (one range read)            (a handful of hot, heavily cached lists)
```

**Why the hybrid works:** pulling is expensive when you follow hundreds of ordinary accounts, because each is a different key. Pulling is cheap for celebrities, because there are few of them and every one of their followers reads the same tiny list, which is the most cacheable data in the system.

**And the ranked feed is a pipeline on top:**

```
candidates  ->  hydrate features  ->  score  ->  re-rank for diversity  ->  page
(timeline +     (author affinity,     (ML        (no five posts in a        (stable
 celebrities +   age, engagement)      model)     row from one author)       cursor)
 recommendations)
```

| Feed style | Fan-out choice | Why |
|---|---|---|
| Chronological, asymmetric follow (Twitter's classic timeline) | **Push, with pull for celebrities** | Unbounded follower counts, cheap reads needed |
| Ranked, symmetric friends with a cap (Facebook) | **Pull, with heavy caching** | Bounded fan-in, ranking needs all candidates anyway |
| Ranked, asymmetric follow (modern Twitter, Instagram) | **Hybrid for candidates, then rank** | Both problems at once |

## 105.5 Technical Deep Dive

### 105.5.1 Requirements

**Functional:**

- A user can publish a post (text, plus references to media stored elsewhere).
- A user can follow and unfollow other accounts. Follows are asymmetric.
- A user can read their home feed: posts from accounts they follow, newest first or ranked, paginated with infinite scroll.
- A user can read any account's profile timeline (that account's own posts).
- Deleted posts disappear from feeds. Blocked and muted accounts never appear.
- New posts appear in followers' feeds quickly.

**Non-functional:**

| Requirement | Target | Why this number |
|---|---|---|
| Feed read latency | p99 under 200 ms at the service | The feed is the first screen of the app |
| Fan-out freshness | p99 under 10 s for ordinary authors | "On my way" must arrive before you do |
| Availability of reads | 99.99% | A blank feed is the app being down |
| Availability of posting | 99.95% | Posting can queue briefly; reading cannot fail |
| Consistency | Eventual, with read-your-own-writes for the author | You must see your own post immediately (Chapter 18) |
| Durability | No accepted post lost | A post is user content (Chapter 12) |

**Out of scope for this chapter:** media upload and storage (Chapter 104 for photos, Chapter 106 for video), search (Chapter 120), notifications (Chapter 122), and direct messaging (Chapter 103).

### 105.5.2 Back of the envelope estimates

The methods are Chapters 75 to 79. Design targets, not any real company's figures:

```
Users:          500M registered, 200M daily active
Feed reads:     10 page loads per DAU per day
                200M x 10 = 2B/day = ~23,000/s average
                evening peak 3x  = ~70,000/s

Posts:          0.5 per DAU per day = 100M/day = ~1,160/s average
                live-event peak 5x = ~6,000/s

Fan-out:        mean followers per posting account = 200
                (the median is far lower; the tail pulls the mean up)
                100M x 200 = 20B timeline inserts/day = ~230,000/s average
                peak ~1,000,000/s

Read:write      2B feed reads vs 100M posts  =  20:1 at the request level
                but 20B timeline inserts vs 2B reads = push does 10x MORE
                operations than it saves. It still wins, because inserts are
                tiny, asynchronous, and nobody waits on them.
```

**Storage for posts:**

```
Post row:       ~1 KB (text, IDs, timestamps, counters, media refs)
100M/day x 1 KB = 100 GB/day = ~36 TB/year, before replication
x3 replicas      = ~110 TB/year
```

Large but ordinary for a sharded store. **The interesting number is the timeline cache:**

```
Cached timelines:   users active in the last 30 days, say 300M
Entries per timeline: capped at 800 post IDs
Bytes per entry:    ~20 (8-byte timestamp score + ID, compact encoding)
300M x 800 x 20 B = 4.8 TB
one replica each  = ~9.6 TB of Redis
at ~50 GB usable per node = ~200 nodes
```

**Three design-relevant findings from twelve lines of arithmetic:**

1. **Push generates ten times more operations than reads do.** Every one of those operations must be cheap and pipelined, and the push fleet is sized by the tail, not the mean.
2. **Caching only active users is not an optimisation; it is the design.** Caching all 500M registered users would add 3 TB of timelines that are almost never read.
3. **The 800-entry cap is the main memory lever.** Nobody scrolls past a few hundred items, and older history can be rebuilt from the post store.

### 105.5.3 API design

Clients use REST (Chapter 69); internal service calls use gRPC (Chapter 70).

```http
POST /v1/posts
Idempotency-Key: 6f1c2d0e-8a77-4d3b-9b1a-2f6e1a9c4b10
Content-Type: application/json

{ "text": "On my way, 5 minutes", "mediaIds": [] }

201 Created
{ "postId": "1801234567890123", "createdAt": "2026-12-03T19:42:11.123Z" }
```

```http
GET /v1/feed?limit=20&cursor=eyJ0cyI6MTc2NDc5MDkzMTEyMywiaWQiOiIxODAxMjM0NTY3ODkwMTIzIn0

200 OK
{
  "items": [
    { "postId": "1801234567890123", "author": { "id": "u_77", "name": "Asha" },
      "text": "On my way, 5 minutes", "createdAt": "2026-12-03T19:42:11.123Z",
      "likeCount": 3, "reason": "FOLLOWING" }
  ],
  "nextCursor": "eyJ0cyI6MTc2NDc5MDkwMDAwMCwiaWQiOiIxODAxMjM0NTYwMDAwMDAwIn0"
}
```

```http
POST   /v1/users/{id}/follow        204 No Content
DELETE /v1/users/{id}/follow        204 No Content
GET    /v1/users/{id}/posts?cursor= profile timeline
```

**Three decisions hidden in those endpoints.** `Idempotency-Key` on post creation means a client retrying on a flaky mobile network cannot create a duplicate post (Chapter 20). The cursor is opaque, so the server can change what it encodes (a timestamp and ID for a chronological feed, a session and offset for a ranked one) without breaking clients. And there is no `offset` parameter, because offset pagination over a feed that grows at the top shows duplicates on every page as new posts push old ones down.

### 105.5.4 Data model

| Data | Access pattern | Store | Key |
|---|---|---|---|
| Posts | Write once, read by ID in batches, read by author newest first | Wide-column (Cassandra) or sharded MySQL | `post_id`, plus an author index |
| Follow graph | "Who follows X" (fan-out), "Whom does Y follow" (pull, rebuild) | Two tables, one per direction | `(followee_id, follower_id)` and `(follower_id, followee_id)` |
| Home timelines | Insert at the head, read a range, trim the tail | Redis sorted sets | `tl:{user_id}` |
| Author recent posts | Read by many followers, for celebrities | Redis, plus in-process cache | `ap:{author_id}` |
| User stats | Follower count, celebrity flag, last active | Key-value, cached | `user_id` |

**Post IDs are time-ordered (Snowflake style),** a 64-bit integer of millisecond timestamp, worker ID, and sequence. Sorting by ID is sorting by time, and an ID can be generated on any instance without coordination. Chapter 102 covers ID generation.

```sql
-- Cassandra: posts by author, newest first. Partitioned by author,
-- so "recent posts of A" is one partition read. Bucketed by month
-- so a prolific author's partition does not grow without bound.
CREATE TABLE posts_by_author (
    author_id   bigint,
    month       int,          -- e.g. 202612
    post_id     bigint,
    text        text,
    media_ids   list<text>,
    created_at  timestamp,
    PRIMARY KEY ((author_id, month), post_id)
) WITH CLUSTERING ORDER BY (post_id DESC);

-- The follow graph, stored twice because both directions are hot.
CREATE TABLE followers (
    followee_id bigint, follower_id bigint, created_at timestamp,
    PRIMARY KEY (followee_id, follower_id));

CREATE TABLE following (
    follower_id bigint, followee_id bigint, created_at timestamp,
    PRIMARY KEY (follower_id, followee_id));
```

**Storing the graph twice is the normal answer, not a smell.** The two directions are different access patterns, and a single table can serve only one of them as a partition read. The cost is writing both on follow, which is a small and rare write.

**The timeline stores IDs, not posts.** A post is written once to the post store and referenced from millions of timelines. Storing the full post in each timeline would multiply storage by the follower count and make edits and deletes impossible. The read path hydrates IDs into posts with a batched multi-get against a post cache, which is a near-perfect cache workload because recent posts are exactly what everyone is reading.

### 105.5.5 High level design

Five services, two paths. The full diagram is Section 105.6.

```
WRITE PATH:  client -> Post service -> post store (durable, ack the user)
                                    -> Kafka: posts.created
                                         -> Fan-out service -> Redis timelines
                                         -> other consumers (search, notifications)

READ PATH:   client -> Feed service -> Redis timeline (pushed part)
                                    -> celebrity recent-post cache (pulled part)
                                    -> merge -> rank -> hydrate from post cache
```

**The post is durable before fan-out begins.** The user's request returns as soon as the post is in the post store and the event is in Kafka; fan-out is asynchronous. This is Chapter 2's rule, **synchronous on the read path, asynchronous on the write fan-out,** and it means a fan-out backlog delays delivery but never loses a post or slows down posting.

### 105.5.6 Deep dive one: fan-out on write

**The naive consumer loads every follower and writes to each timeline in one go.** For an author with 900,000 followers that is one message that takes seconds to process, holds a consumer thread, and on a crash halfway through is redelivered and replayed from the start. Split it.

```
posts.created  (one event per post)
     |
     v
Fan-out planner: page through the author's followers 5,000 at a time,
                 drop inactive users, emit one batch task per page
     |
     v
fanout.batches (one event per 5,000 followers, partitioned by batch)
     |
     v
Fan-out workers: pipeline 5,000 Redis inserts, ack
```

**Batches make the work parallel, bounded, and restartable.** A crash loses at most one batch's progress, and a large author's fan-out spreads across every worker instead of pinning one.

```java
@Component
@RequiredArgsConstructor
public class FanoutPlanner {

    private static final int BATCH_SIZE = 5_000;

    private final FollowerGraphClient graph;
    private final ActivityIndex activity;           // last-active timestamps
    private final CelebrityPolicy celebrities;
    private final KafkaTemplate<String, FanoutBatch> kafka;

    @KafkaListener(topics = "posts.created", groupId = "fanout-planner")
    public void onPostCreated(PostCreated post) {
        // Celebrities are never pushed. Their followers pull at read time.
        if (celebrities.isCelebrity(post.authorId())) {
            return;
        }
        String cursor = null;
        int batchNo = 0;
        do {
            FollowerPage page = graph.followers(post.authorId(), cursor, BATCH_SIZE);
            List<Long> active = activity.filterActiveWithin(page.followerIds(), Duration.ofDays(30));
            if (!active.isEmpty()) {
                // Key by post and batch number so a replayed planner produces
                // the same batches, and the worker's writes are idempotent anyway.
                kafka.send("fanout.batches", post.postId() + ":" + batchNo,
                        new FanoutBatch(post.postId(), post.createdAtMillis(), active));
            }
            batchNo++;
            cursor = page.nextCursor();
        } while (cursor != null);
    }
}
```

**The worker writes to Redis sorted sets, and the choice of structure is a correctness decision:**

```redis
# Score is the post's creation time in MILLISECONDS, member is the post ID.
# A 64-bit Snowflake ID cannot be the score: Redis scores are doubles,
# exact only to 2^53, and Snowflake IDs exceed that. Two different posts
# would get the same score and the order would silently break.
ZADD tl:42 1764790931123 "1801234567890123"

# Keep only the newest 800. Ranks are ascending by score, so remove
# everything from the oldest up to the 801st newest.
ZREMRANGEBYRANK tl:42 0 -801

# Expire timelines that stop being read, so inactive users drop out by themselves.
EXPIRE tl:42 2592000
```

**Why a sorted set and not a list?** Kafka delivers at least once, so a batch can be processed twice. `LPUSH` twice puts the post in the timeline twice. **`ZADD` of the same member twice is a no-op,** so the write is idempotent and redelivery is harmless. The cost is memory: a sorted set above 128 entries switches to a skip list at roughly three times the bytes per entry. Raising `zset-max-listpack-entries` to 1,000 keeps 800-entry timelines in the compact encoding, where inserts are O(n) memory moves over a few kilobytes, which is cheap. A list with de-duplication at read time is the other valid answer; Twitter's published design used lists.

```java
@Component
@RequiredArgsConstructor
public class FanoutWorker {

    private static final int TIMELINE_MAX = 800;
    private static final long TTL_SECONDS = Duration.ofDays(30).toSeconds();

    private final StringRedisTemplate redis;
    private final MeterRegistry metrics;

    @KafkaListener(topics = "fanout.batches", groupId = "fanout-workers", concurrency = "32")
    public void onBatch(FanoutBatch batch) {
        String member = Long.toString(batch.postId());
        double score = batch.createdAtMillis();

        // One pipelined round trip for 5,000 users rather than 15,000 round trips.
        // In Redis Cluster the client splits the pipeline by slot.
        redis.executePipelined((RedisCallback<Object>) conn -> {
            for (Long userId : batch.followerIds()) {
                byte[] key = ("tl:" + userId).getBytes(StandardCharsets.UTF_8);
                conn.zSetCommands().zAdd(key, score, member.getBytes(StandardCharsets.UTF_8));
                conn.zSetCommands().zRemRange(key, 0, -(TIMELINE_MAX + 1));
                conn.keyCommands().expire(key, TTL_SECONDS);
            }
            return null;
        });

        // Freshness is the SLO, so measure it where it is decided.
        metrics.timer("fanout.delivery_lag")
               .record(Duration.ofMillis(System.currentTimeMillis() - batch.createdAtMillis()));
    }
}
```

**Two rules make push survive production:**

- **Only active users get timelines.** A user who has not opened the app in 30 days has no `tl:` key (the TTL removed it) and is filtered out by the planner. When they return, the feed service rebuilds their timeline by pulling (Section 105.5.7), once. That single rule removed most of Section 105.1's 2.1 TB.
- **Fan-out lag is a service level objective,** measured from post creation to timeline insert, alerted on p99, with separate dashboards for ordinary and large authors. Without the metric, a 41-minute backlog is invisible until users complain.

### 105.5.7 Deep dive two: fan-out on read, and the hybrid

**Pure pull is the newsstand.** For a user following 300 accounts, a feed read must fetch 300 recent-post lists and merge them. That is Section 105.1's first failure: 300 keys, 300 cache lookups or partition reads, and a k-way merge, on every read, for every user, at 70,000 reads per second.

**But pull is cheap in one specific case.** If an author has 31 million followers, every one of those followers' reads asks for the same thing: that author's last few dozen posts. It is one key, read millions of times, changing a few times an hour. **That is the most cacheable object in the system,** and it can live in every feed service instance's local memory.

```
Push cost of one celebrity post:    31,000,000 Redis writes, now, on the queue
Pull cost of the same post:          each follower's read adds one LOCAL cache hit
                                     on a list that is identical for all of them
```

**So the hybrid classifies authors:**

```java
@Component
public class CelebrityPolicy {

    // Hysteresis: become a celebrity at 1M followers, stop at 800K. Without it,
    // an account hovering at the threshold flips mode on every follow and
    // unfollow, and every flip changes where its posts come from.
    static final long ENTER = 1_000_000;
    static final long EXIT  =   800_000;

    private final UserStatsClient stats;

    public CelebrityPolicy(UserStatsClient stats) { this.stats = stats; }

    public boolean isCelebrity(long authorId) {
        UserStats s = stats.get(authorId);                 // cached
        return s.celebrity();                              // flag, updated by a job
    }

    // Run periodically, not on every follow.
    public boolean nextFlag(boolean current, long followerCount) {
        return current ? followerCount >= EXIT : followerCount >= ENTER;
    }
}
```

**And the read path merges two sources:**

```java
@Service
@RequiredArgsConstructor
public class FeedReader {

    private final TimelineCache timelines;          // Redis tl:{user}
    private final FollowingClient following;        // whom do I follow
    private final AuthorPostsCache authorPosts;     // celebrity recent posts, local + Redis
    private final TimelineRebuilder rebuilder;

    public List<TimelineEntry> candidates(long userId, FeedCursor cursor, int want) {
        // 1. The pushed part: one range read. Absent means the user was
        //    inactive and their timeline expired, so rebuild it once.
        List<TimelineEntry> pushed = timelines.readBefore(userId, cursor, want);
        if (pushed == null) {
            pushed = rebuilder.rebuild(userId).stream()
                    .filter(cursor::isAfter).limit(want).toList();
        }

        // 2. The pulled part: recent posts of the celebrities this user follows.
        //    Usually a handful of accounts, and each list is a local cache hit.
        List<Long> celebs = following.celebritiesFollowedBy(userId);   // cached per user
        List<TimelineEntry> pulled = celebs.stream()
                .flatMap(a -> authorPosts.recent(a).stream())
                .filter(cursor::isAfter)
                .toList();

        // 3. Merge newest first. Distinct by post ID covers the window
        //    where an author has just changed mode and appears in both.
        return Stream.concat(pushed.stream(), pulled.stream())
                .collect(Collectors.toMap(TimelineEntry::postId, e -> e, (a, b) -> a))
                .values().stream()
                .sorted(TimelineEntry.NEWEST_FIRST)
                .limit(want)
                .toList();
    }
}
```

```java
// Cursor ordering: newest first by timestamp, ties broken by post ID.
// Comparing on both is what stops a page boundary from skipping or
// repeating posts that share a millisecond.
public record FeedCursor(long ts, long postId) {
    public static final FeedCursor START = new FeedCursor(Long.MAX_VALUE, Long.MAX_VALUE);

    public boolean isAfter(TimelineEntry e) {
        return e.ts() < ts || (e.ts() == ts && e.postId() < postId);
    }
}
```

```redis
# The Redis side of readBefore: newest first, at or below the cursor's
# timestamp. The caller drops entries with the cursor's timestamp and an ID
# at or above the cursor's, which handles same-millisecond ties exactly.
ZREVRANGEBYSCORE tl:42 1764790931123 -inf WITHSCORES LIMIT 0 60
```

**Choosing the threshold is an economic decision with a known shape:**

| Threshold too low (pull many authors) | Threshold too high (push huge authors) |
|---|---|
| Users follow many "celebrities", so reads merge dozens of lists | One post floods the fan-out queue |
| Local cache holds too many author lists to stay hot | Ordinary posts wait behind celebrity deliveries |
| Read latency rises for everyone | Freshness SLO breaks at exactly the moments that matter (live events) |

**The middle band** is worth a third treatment in large systems: accounts between, say, 100,000 and 1 million followers are pushed, but on a separate lower-priority topic with its own workers, so that a burst from mid-size accounts cannot delay ordinary users' posts. **Isolate the expensive work so the cheap work never queues behind it.** That is the bulkhead from Chapter 13 applied to a queue.

**Mode transitions need care.** When an account crosses into celebrity mode, its followers' timelines still hold its old pushed posts; the read-side de-duplication handles the overlap and the old entries age out. When it leaves celebrity mode, its recent posts are not in anyone's timeline yet, so a one-off backfill job pushes the last day of posts to active followers. Hysteresis keeps both rare.

**Rebuild on return.** When an inactive user comes back, the rebuild is a pull over everyone they follow, bounded to the last few days and capped at 800 entries, then written to `tl:{user}`. It is expensive once, which is fine. **It is dangerous in bulk:** after a Redis node is lost, thousands of users rebuild simultaneously. The rebuilder must be rate limited and coalesced per user (Chapter 62, Chapter 9's stampede), and the feed must serve a degraded result (pull only from the 50 most-interacted-with followees) rather than queue reads behind rebuilds.

### 105.5.8 Deep dive three: ranking

**Once the feed is ranked, the timeline is no longer the feed. It is the candidate source.**

```
                  CANDIDATE GENERATION              (thousands -> ~1,500)
   pushed timeline  +  celebrity pull  +  out-of-network recommendations
                               |
                  FEATURE HYDRATION                 (batched lookups)
   author affinity, post age, engagement so far, media type, past behaviour
                               |
                  SCORING                           (~1,500 -> scored)
   ML model predicts P(like), P(reply), P(dwell), P(hide), ... and combines
                               |
                  RE-RANKING AND FILTERS            (-> ordered page)
   author diversity, remove seen, blocks/mutes, integrity filters, ads slots
                               |
                  SESSION CACHE                     (stable pagination)
```

**The score is a weighted combination of predicted actions,** not a single "interest" number. Meta's published description of News Feed ranking works this way: models predict the probability of each kind of interaction, and the predictions are combined with weights reflecting how much each interaction is valued.

```java
@Service
@RequiredArgsConstructor
public class FeedRanker {

    private final FeatureStore features;
    private final ScoringClient model;              // gRPC to the model server
    private final RankingWeights weights;           // versioned config, A/B testable

    public List<RankedPost> rank(long viewerId, List<TimelineEntry> candidates) {
        // Batched: one call for all candidates, never one call per post.
        Map<Long, FeatureVector> fv = features.hydrate(viewerId, candidates);
        Map<Long, Predictions> p = model.predict(viewerId, fv);

        List<RankedPost> scored = candidates.stream()
                .map(c -> {
                    Predictions pr = p.get(c.postId());
                    double score = weights.like()    * pr.like()
                                 + weights.reply()   * pr.reply()
                                 + weights.reshare() * pr.reshare()
                                 + weights.dwell()   * pr.dwell()
                                 - weights.hide()    * pr.hide();     // negative signals matter
                    return new RankedPost(c, score);
                })
                .sorted(Comparator.comparingDouble(RankedPost::score).reversed())
                .toList();

        return diversify(scored, 2);
    }

    // No more than maxRun consecutive posts from one author. A greedy pass
    // that defers an over-represented author's post to the next open slot.
    static List<RankedPost> diversify(List<RankedPost> sorted, int maxRun) {
        List<RankedPost> out = new ArrayList<>(sorted.size());
        Deque<RankedPost> deferred = new ArrayDeque<>();
        for (RankedPost p : sorted) {
            if (runLength(out, p.authorId()) < maxRun) {
                out.add(p);
                drainDeferred(out, deferred, maxRun);
            } else {
                deferred.add(p);
            }
        }
        out.addAll(deferred);                       // leftovers go to the end
        return out;
    }

    private static void drainDeferred(List<RankedPost> out, Deque<RankedPost> deferred, int maxRun) {
        for (Iterator<RankedPost> it = deferred.iterator(); it.hasNext(); ) {
            RankedPost d = it.next();
            if (runLength(out, d.authorId()) < maxRun) { out.add(d); it.remove(); }
        }
    }

    private static int runLength(List<RankedPost> out, long authorId) {
        int n = 0;
        for (int i = out.size() - 1; i >= 0 && out.get(i).authorId() == authorId; i--) n++;
        return n;
    }
}
```

**Ranking breaks cursor pagination,** and this is the part most designs miss. A chronological cursor says "posts older than this timestamp". A ranked feed has no such order: scores change as engagement arrives, so re-ranking for page two produces a different order, and the user sees duplicates and misses posts.

**The fix is a feed session:** rank once when the user opens the feed, store the ordered list of post IDs in Redis with a 30-minute TTL, and page through that stored list by offset. The opaque cursor encodes the session ID and position. Pull to refresh creates a new session.

```redis
# Ranked session: the ordered post IDs for this feed open.
RPUSH fs:42:9c1e 1801234567890123 1801234500000000 1801234400000000 ...
EXPIRE fs:42:9c1e 1800
LRANGE fs:42:9c1e 20 39          # page two
```

**Ranking is also where latency goes.** Candidate generation is a few cache reads, but hydrating features for 1,500 posts and scoring them is the dominant cost of the request. Three standard controls:

- **A two-stage ranker:** a cheap model cuts 1,500 candidates to 300, and the expensive model scores only those. This is the same shape as YouTube's published recommender (Chapter 106).
- **A latency budget with a fallback:** if the model server misses its deadline (say 80 ms), serve the candidates in chronological order. A slightly worse feed beats a spinner, and this is Chapter 60's fallback.
- **Precompute for the next open:** a background job ranks the feed for highly active users shortly before they typically open the app, so the session is ready.

### 105.5.9 The edge cases that define correctness

| Event | What must happen | How |
|---|---|---|
| **Post deleted** | Disappears from every feed | Do not chase it through 31M timelines. Mark deleted in the post store; hydration drops it. Timelines hold IDs, so a dangling ID costs 20 bytes until it ages out |
| **Unfollow** | Their posts stop appearing | Filter at read time against the following set (cached); optionally a lazy cleanup job. Never block the unfollow on timeline edits |
| **New follow** | Their recent posts appear soon | Backfill: push the followee's last N posts into the follower's timeline asynchronously |
| **Block or mute** | Never shown | Read-time filter against the viewer's block list, always applied, because a fan-out race must never show a blocked user's post |
| **Author's own post** | Visible to the author immediately | Read-your-own-writes: insert into the author's own timeline synchronously in the post request, or merge the author's last few posts at read time (Chapter 18) |
| **Edit** | New text everywhere | Free, because timelines hold IDs and hydration reads the current version |
| **Private account** | Only approved followers | The follow graph only contains approved followers, so fan-out is correct; profile reads check permission |

**Notice the pattern: correctness lives on the read path.** Fan-out is an optimisation that may be late, duplicated, or partially applied. Filters for deletion, blocks, and unfollows are applied on every read, so a lagging or replayed fan-out can make the feed stale but never wrong.

### 105.5.10 Scaling and failure handling

**Timeline cache.** Redis Cluster partitioned by `user_id` (Chapter 50's consistent hashing, through Redis's hash slots), one replica per primary. Losing a node loses a slice of timelines, which is recoverable by rebuild, so the cache does not need durability. It needs **rebuild rate limiting**, or the loss of one node becomes a stampede on the post store.

**Celebrity hot keys.** `ap:{author}` for the largest accounts is read on a large fraction of all feed requests. **Hold it in each feed instance's local memory** with a TTL of a few seconds, refreshed from Redis. A few seconds of staleness on a celebrity's post is invisible; a hot Redis shard serving millions of reads per second for one key is not.

**Fan-out fleet.** Scales with Kafka partitions (Chapter 53). Separate topics, consumer groups, and capacity for ordinary and mid-size authors, so priority is structural. **Under backlog, drop work rather than delay it:** if a batch is older than an hour, skip it, because those followers will see the post through rebuild or not at all, and an hour-old delivery is worth little.

**Post store.** Sharded by author for profile reads, with a post-by-ID cache in front for hydration (Chapter 123). Recent posts have extreme temporal locality, so the hit rate on the hydration cache is very high.

**Failure table:**

| Failure | Effect | Degradation |
|---|---|---|
| Fan-out backlog | Posts arrive late | Priority topics; drop stale batches; alert on lag SLO |
| Redis timeline node lost | Some users have no timeline | Rebuild rate limited; serve pull-from-top-followees meanwhile |
| Ranking model slow or down | Feed latency rises | Deadline, then chronological fallback |
| Post store slow | Hydration fails | Serve cached hydrated posts; drop items that cannot be hydrated rather than fail the page |
| Graph service down | Fan-out and rebuild stop | Reads continue from existing timelines; fan-out resumes from Kafka afterwards |
| Kafka unavailable | New posts cannot fan out | Posts still saved; outbox table drains to Kafka on recovery (Chapter 56) |

**The property worth naming: every failure degrades freshness or quality, and none of them blanks the feed.** That is the result of correctness living on the read path and fan-out being an asynchronous optimisation over durable data.

## 105.6 Architecture Diagram

```mermaid
graph TB
    C[Mobile and web clients] --> GW[API gateway<br/>auth, rate limits]
    GW --> PS[Post service]
    GW --> FS[Feed service]

    PS -->|1. durable write| PDB[(Post store<br/>Cassandra, by author)]
    PS -->|2. outbox to| K[[Kafka: posts.created]]

    K --> FP[Fan-out planner<br/>skip celebrities<br/>skip inactive users]
    FP --> G[(Follow graph<br/>followers / following)]
    FP --> KB[[Kafka: fanout.batches<br/>ordinary and mid-size topics]]
    KB --> FW[Fan-out workers<br/>pipelined ZADD + trim]
    FW --> TL[(Redis Cluster<br/>tl:user, 800 IDs, 30-day TTL)]

    K --> AP[(Redis: ap:author<br/>celebrity recent posts)]

    FS -->|pushed part| TL
    FS -->|pulled part| AP
    FS --> LC[Local cache<br/>celebrity lists, seconds TTL]
    FS --> RK[Ranking: features + model<br/>deadline then chronological fallback]
    FS --> SC[(Redis: feed sessions<br/>ranked IDs, 30 min)]
    FS --> PC[(Post cache<br/>hydrate IDs to posts)]
    PC --> PDB

    FS -.timeline missing.-> RB[Rebuilder<br/>rate limited, coalesced]
    RB --> G
    RB --> PDB
```

```
                         clients
                            |
                       API gateway
                   /                  \
           POST service              FEED service
               |                    /   |    |    \
   (1) post store (durable)        /    |    |     \
   (2) Kafka posts.created   timeline  celeb  rank  hydrate
               |              (push)  (pull)  model  post cache
     +---------+---------+       |      |      |        |
     |                   |       |      |      |        +--> post store
 fan-out planner     ap:{author} |      |   deadline ->
  - skip celebrities  (celebrity |      |   chronological fallback
  - skip inactive      recent    |      |
     |                 posts) <--+------+  local cache, seconds TTL
 fanout.batches                  |
 (ordinary / mid-size topics)    |
     |                           |
 fan-out workers  --ZADD+trim--> Redis Cluster tl:{user}
                                 800 IDs, 30-day TTL
                                 missing -> rebuilder (rate limited)

  WRITE: durable first, fan out asynchronously, celebrities never pushed
  READ:  pushed timeline + pulled celebrities -> merge -> filter -> rank -> page
  CORRECTNESS (deletes, blocks, unfollows) is enforced on READ
```

## 105.7 Request Flow

```mermaid
sequenceDiagram
    participant A as Author (300 followers)
    participant P as Post service
    participant DB as Post store
    participant K as Kafka
    participant F as Fan-out
    participant R as Redis timelines
    participant V as Viewer
    participant FS as Feed service
    participant CC as Celebrity cache
    participant M as Ranker

    A->>P: POST /v1/posts (Idempotency-Key)
    P->>DB: insert post 1801...123
    P->>K: posts.created (via outbox)
    P-->>A: 201 Created
    Note over A,P: the author's request ends here.<br/>Fan-out never blocks posting.

    K->>F: post 1801...123, author not a celebrity
    F->>F: page followers, drop inactive (300 -> 210)
    F->>R: pipelined ZADD tl:{f} + ZREMRANGEBYRANK, x210
    Note over F,R: p99 lag from post to timeline under 10 s

    V->>FS: GET /v1/feed
    FS->>R: ZREVRANGEBYSCORE tl:viewer (pushed part)
    FS->>CC: recent posts of 3 followed celebrities (local hit)
    FS->>FS: merge, de-duplicate, filter deleted/blocked/unfollowed
    FS->>M: score ~1,500 candidates (80 ms deadline)
    M-->>FS: scores
    FS->>FS: diversify, store session fs:viewer:sid
    FS-->>V: page 1 + cursor(session, offset 20)

    V->>FS: GET /v1/feed?cursor=...
    FS->>FS: LRANGE session 20..39, hydrate
    FS-->>V: page 2, stable order, no duplicates
```

1. **Posting returns once the post is durable and the event is queued.** Fan-out is someone else's job.
2. **Fan-out skips celebrities and inactive users,** which removes the two largest sources of wasted or dangerous work.
3. **The feed read merges two sources,** one range read plus a handful of locally cached celebrity lists.
4. **Filtering happens on every read,** so deletes, blocks, and unfollows are correct regardless of fan-out state.
5. **Ranking runs under a deadline with a chronological fallback,** and its output is stored as a session so pagination is stable.

## 105.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Post service | Durable write, idempotent create | Duplicate posts on mobile retry | `Idempotency-Key` (Chapter 20) |
| Outbox and Kafka | Hands posts to fan-out reliably | Post saved, event lost | Transactional outbox (Chapter 56) |
| Fan-out planner | Turns one post into bounded batches | One huge task per celebrity, replayed from scratch on crash | Batches of 5,000; skip celebrities and inactive users |
| Fan-out workers | Write IDs into timelines | Duplicates on redelivery; queue lag | `ZADD` is idempotent; priority topics; drop stale batches |
| Timeline cache | Precomputed feed per active user | Memory explosion; node loss | 800 cap, 30-day TTL, rebuild on miss |
| Celebrity policy | Chooses push or pull per author | Flapping at the threshold | Hysteresis, periodic recomputation |
| Celebrity post cache | Pulled part of the feed | Hot key on one Redis shard | Local in-process cache with a seconds TTL |
| Follow graph | Both directions of the relationship | One direction needs a scatter query | Stored twice, one table per direction |
| Rebuilder | Creates timelines for returning users | Stampede after cache loss | Rate limited, coalesced per user, degraded result |
| Ranker | Orders candidates by predicted value | Slow model blocks the feed | Deadline plus chronological fallback; two-stage scoring |
| Feed session store | Stable pagination over a ranked list | Duplicates and gaps across pages | Ranked once per open, paged by offset |
| Read-time filters | Deletes, blocks, unfollows, privacy | Stale or replayed fan-out shows forbidden content | Applied to every read, unconditionally |

## 105.9 Production Example

**Twitter's home timeline is the canonical fan-out-on-write system.** Raffi Krikorian's talk *Timelines at Scale* (QCon, 2012) describes it in detail: each active user's home timeline was a list of tweet IDs held in Redis, capped at roughly 800 entries and replicated across several machines. When a tweet was posted, a fan-out service looked up the author's followers in Twitter's graph store (FlockDB) and inserted the tweet ID into each follower's timeline. Users who had not logged in for a long period had no cached timeline and had it rebuilt on return. The talk is frank about the cost of very large accounts, whose tweets took a long time to reach every follower, and Twitter's design handled the largest accounts by merging their tweets at read time instead of fanning them out. Sections 105.5.6 and 105.5.7 are that design.

**Twitter's 2023 open-sourced recommendation algorithm shows the ranked layer on top.** The published description of the "For You" timeline has a candidate-sourcing stage that gathers about 1,500 tweets, roughly half from accounts the user follows and half from outside their network; a neural network that scores them by predicted engagement; and a set of heuristics and filters for author diversity, content balance, and visibility. The pushed timeline is now one candidate source among several, which is exactly Section 105.5.8's point.

**Facebook made the opposite choice.** Facebook's published description of Multifeed (2015) is a fan-out-on-read system: leaf servers hold each user's recent actions in memory, and at read time an aggregator queries the leaves for the actions of all of the viewer's friends, then ranks them. That works because Facebook's friend graph is symmetric and capped at 5,000 friends, so the read-time fan-in is bounded, and because the feed was ranked from the start: ranking needs every candidate in front of it anyway, so precomputing a chronological list would save little. The social graph itself lives in TAO (USENIX ATC 2013), a graph-aware cache over sharded MySQL built for exactly the "who are my friends" reads this requires.

**Meta's published explanation of News Feed ranking** describes the multi-prediction approach in Section 105.5.8: models predict the likelihood of several kinds of interaction for each candidate, and those predictions are combined with weights into a single relevance score, then adjusted for integrity and diversity before display.

**The two companies answered the same question differently because their constraints differ:** unbounded follower counts and a chronological product pushed Twitter toward write-time fan-out; bounded friend counts and a ranked product pushed Facebook toward read-time fan-in. Both ended up with hybrids at the margin.

## 105.10 Advantages

- **Push makes the dominant operation trivial:** a feed read is one range read plus hydration.
- **The hybrid bounds both costs,** pushing where followers are few and pulling where the content is shared and cacheable.
- **Asynchronous fan-out decouples posting from delivery,** so a backlog delays posts but never loses or blocks them.
- **IDs in timelines make edits and deletes cheap** and keep timeline memory small.
- **Read-time filtering makes correctness independent of fan-out state.**
- **Caching only active users** aligns memory spend with actual reads.
- **Ranking turns the timeline into a candidate source,** so recommendations and follow content mix naturally.
- **Every failure degrades gracefully** to a staler or less personalised feed rather than an empty one.

## 105.11 Limitations

- **Push wastes work** on followers who never read the post, even with inactive-user filtering.
- **Two code paths are more complex** than one, and the transitions between them need backfill and de-duplication.
- **Freshness is eventual;** a large fan-out still takes seconds, and a backlog takes longer.
- **The timeline cap loses history,** so deep scrolling must fall back to slower pulls.
- **Ranking is expensive and opaque,** dominating read latency and making "why did I see this" hard to answer.
- **Ranked feeds need session state** for pagination, which a chronological feed did not.
- **Rebuilds after cache loss** are a stampede risk that must be engineered against explicitly.
- **The celebrity threshold is a tuning parameter** that shifts as the follower distribution changes.

## 105.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Fan-out on write | O(1) feed reads | O(followers) writes per post; wasted work | Every read scatters across followees (Section 105.1, first failure) |
| Fan-out on read | Free posting; no wasted work | O(followees) work per read | Celebrity posts flood the fan-out queue (second failure) |
| Hybrid by follower count | Bounded cost on both paths | Two code paths, transitions, a threshold to tune | One of the two failures, depending on which you kept |
| IDs in timelines, not posts | Small memory; edits and deletes are free | A hydration step on every read | Timelines multiply post storage by follower count |
| Sorted set over list | Idempotent inserts under redelivery | More memory unless the encoding is tuned | Duplicates on every Kafka redelivery |
| Active users only | Memory tracks real readers | Rebuild cost when users return | Terabytes of timelines nobody reads |
| Read-time filtering | Correct regardless of fan-out lag or replay | Filter cost on every read | Deleted and blocked content leaks through stale timelines |
| Ranked feed | Users see what matters to them | Latency, model infrastructure, session state | Users see whatever was posted last |
| Feed session for pagination | Stable pages, no duplicates | Redis state per open feed | Re-ranking per page duplicates and skips posts |
| Chronological fallback | Feed survives ranker failure | A worse feed during degradation | A slow model becomes a blank feed |

The trade at the centre: **you choose, per author, whether to pay at write time or at read time,** and the right choice depends on how many people will read what that author writes. Treating every author the same is what Section 105.1 did, twice, and it failed in opposite directions.

## 105.13 Common Mistakes

- **One fan-out strategy for all authors,** so either reads or celebrity posts break.
- **Fanning out to every follower,** including the majority who will not open the app today.
- **Storing full posts in timelines,** multiplying storage and making edits impossible.
- **Using the Snowflake ID as a Redis sorted-set score,** which loses precision above 2^53 and silently misorders posts.
- **Non-idempotent timeline writes** (`LPUSH`) with at-least-once delivery, producing duplicate posts.
- **One giant fan-out task per post,** replayed from the beginning after any crash.
- **Ordinary and celebrity fan-out on the same queue,** so a pop star delays everyone's posts.
- **Filtering deletes and blocks only at fan-out time,** so a replayed or lagging fan-out leaks them.
- **Offset pagination on a feed that grows at the top,** showing duplicates on every page.
- **Re-ranking on every page,** producing a different order each time.
- **No deadline on ranking,** so a slow model blanks the feed instead of degrading it.
- **Unthrottled rebuilds** after a cache node is lost.
- **No fan-out lag metric,** so a 40-minute backlog is discovered by users.
- **No hysteresis on the celebrity threshold,** so accounts flap between modes.

## 105.14 Interview Questions

1. Compare fan-out on write and fan-out on read. What does each cost, and when does each break?
2. A user with 50 million followers posts. Walk through what happens in your design.
3. Why is pulling celebrity posts at read time cheap, when pulling ordinary posts is expensive?
4. How do you choose the celebrity threshold, and what happens when an account crosses it?
5. Why store post IDs in timelines rather than posts?
6. How do you make timeline writes safe under at-least-once delivery?
7. A user deletes a post that was fanned out to 2 million timelines. What do you do?
8. How do you handle a user returning after six months of inactivity?
9. Why did Facebook choose fan-out on read and Twitter fan-out on write?
10. How does ranking change pagination, and how do you fix it?
11. A Redis node holding 2 percent of timelines dies. What happens, and what must you have built in advance?
12. How do you guarantee that an author sees their own post immediately?
13. The ranking model is timing out. What does the user see?

## 105.15 Production Best Practices

- **Write the post durably first, then fan out asynchronously.** Posting must not depend on delivery.
- **Classify authors and use a hybrid,** with hysteresis on the threshold.
- **Fan out only to recently active users,** with a TTL on timelines and rebuild on return.
- **Store IDs, cap the timeline,** and hydrate from a post cache.
- **Make timeline writes idempotent** (`ZADD`) and fan-out tasks small, batched, and restartable.
- **Isolate fan-out by author size** on separate topics and worker pools.
- **Treat fan-out lag as an SLO,** measured and alerted at p99.
- **Enforce deletes, blocks, mutes, and unfollows on read,** always.
- **Cache celebrity recent posts in process memory** with a short TTL.
- **Rate limit and coalesce rebuilds,** and serve a degraded feed rather than queue behind them.
- **Rank under a deadline** with a chronological fallback, and use two-stage scoring.
- **Store ranked sessions** for stable pagination, with opaque cursors.
- **Guarantee read-your-own-writes** for the author.
- **Drop fan-out work that is too old to matter** rather than delivering it late.

## 105.16 Summary

A news feed is the social graph joined with the content store, evaluated for every user many times a day, and Section 105.1 shows the two ways to get it wrong. Computing the join at read time scattered every feed open across most of the database's shards and drove p99 to four seconds. Precomputing it at write time made reads take eight milliseconds and then collapsed during an awards show, because a single post from an account with 31 million followers is 31 million writes, and forty such accounts posting together put ordinary users' posts forty minutes behind.

**The two approaches pay the same cost at different times.** Fan-out on write pays at post time in proportion to the author's followers, which is cheap for the median account and unbounded for the tail. Fan-out on read pays at read time in proportion to the accounts the reader follows, which is expensive for every read of every user. **The production answer is a hybrid chosen per author:** push for ordinary accounts, and for the few accounts with enormous followings, push nothing and let followers pull their recent posts at read time. That pull is cheap precisely because those accounts are few and their recent posts are identical for millions of readers, which makes them the most cacheable data in the system, held in every feed instance's local memory.

**The rest of the design is about where correctness lives.** Timelines hold post IDs rather than posts, capped at a few hundred, kept only for recently active users, and written with an idempotent sorted-set insert so at-least-once delivery cannot duplicate them. Deletes, blocks, mutes, and unfollows are enforced on every read, so a lagging, partial, or replayed fan-out can make a feed stale but never wrong. Posting is durable before fan-out begins, fan-out lag is measured as a service level objective, and large authors are isolated on separate queues so the expensive work never delays the cheap work. Every failure in the system degrades freshness or quality, and none of them empties the feed.

**Ranking turns the timeline from the answer into the candidate list.** A modern feed gathers on the order of a thousand candidates from the pushed timeline, the pulled celebrity posts, and recommendations from outside the user's network, hydrates features, scores them with a model that predicts several kinds of engagement, and re-ranks for diversity. That stage dominates latency, so it runs under a deadline with a chronological fallback, and because scores shift between requests, the ranked order is stored as a session so pagination stays stable. Twitter and Facebook arrived at different defaults because their graphs differ, asymmetric and unbounded versus symmetric and capped, and both now combine push, pull, and ranking: one fan-out problem, answered by matching the mechanism to the shape of the distribution.

## 105.17 Quick Revision Notes

- **Feed = social graph JOIN content, per user, many times a day.**
- **Fan-out on write:** O(followers) per post, O(1) read. **Breaks on celebrities** and wastes work on inactive users.
- **Fan-out on read:** O(1) per post, O(followees) per read. **Breaks on read latency.**
- **HYBRID:** push for ordinary authors, **pull for celebrities** (few, hot, perfectly cacheable). Threshold with **hysteresis**.
- **Durable write first, fan out asynchronously.** Posting never waits for delivery.
- **Timelines hold IDs,** capped (~800), **active users only**, TTL, rebuild on return.
- **`ZADD` is idempotent;** `LPUSH` is not. Score = **millisecond timestamp**, never a 64-bit ID (double precision).
- **Batch fan-out** (thousands of followers per task), pipelined, restartable. **Separate queues by author size.**
- **Fan-out lag is an SLO.** Drop work too old to matter.
- **Correctness on READ:** deletes, blocks, mutes, unfollows filtered every time.
- **Ranking: candidates -> features -> score -> diversify -> session.** Deadline plus chronological fallback.
- **Ranked pagination needs a stored session,** not a timestamp cursor.
- **Twitter: push plus celebrity pull. Facebook: pull (bounded friends, ranked from the start).**

## 105.18 Mini Quiz

1. Why is fan-out on read expensive for ordinary accounts but cheap for celebrities?
2. Why must the timeline sorted-set score not be the Snowflake post ID?
3. A post was fanned out to 2 million timelines and is then deleted. Do you remove it from all of them?
4. Why does Facebook's Multifeed use fan-out on read when Twitter used fan-out on write?
5. Why does a ranked feed need a session for pagination?
6. A Redis node holding 2 percent of timelines fails during peak. What goes wrong if you did nothing in advance?
7. Why is it acceptable for fan-out to drop a batch that is an hour old?

**Answers**

1. Because the cost of pulling is dominated by the number of distinct keys read and how cacheable they are. A user following 300 ordinary accounts must read 300 different recent-post lists, each of which is read by only that account's few hundred followers, so the lists are lukewarm in cache and the work is repeated for every user on every feed open. A celebrity's recent-post list is a single key read by millions of followers and changing a few times an hour, so it stays hot in every feed instance's local memory and each additional read costs a memory lookup. The same mechanism is expensive or nearly free depending on the shape of the access: many keys each read by few people, or few keys each read by many.

2. Because Redis sorted-set scores are IEEE double-precision floats, which represent integers exactly only up to 2^53. A Snowflake ID uses the full 64 bits, with the timestamp in the high bits, so most IDs exceed 2^53 and are rounded when stored as a score. Two posts created in the same region of time can round to the same score, or their relative order can invert, and the timeline is silently misordered with no error anywhere. Using the millisecond timestamp as the score keeps every value well within exact range, and storing the ID as the member keeps it intact; ties within a millisecond are then broken by comparing the member IDs, which is what the cursor does.

3. No. Chasing a post through 2 million timelines is a second fan-out as expensive as the first, it races with any fan-out still in flight, and it can never be certain it reached every copy. Instead the deletion is recorded once in the post store, and the read path's hydration step drops any ID whose post is deleted, so the post disappears from every feed the moment the flag is set. The dangling ID costs about 20 bytes in each timeline until it is trimmed off the end by newer posts. This is the general principle of the design: fan-out is an optimisation that may be stale, and correctness is enforced on read.

4. Because the constraints that make each approach expensive point in opposite directions for the two products. Facebook's friend graph is symmetric and capped at 5,000 friends, so the read-time fan-in is bounded, and the feed was ranked from the beginning, which means ranking needs every candidate from every friend in hand anyway; precomputing a chronological list would not save the read-time work. Twitter's follow graph is asymmetric with no limit on followers, and the product was a chronological timeline where reads vastly outnumber writes, so precomputing the timeline turned the dominant operation into a single range read. Each picked the approach whose expensive case was rare for its graph, and each added a hybrid for the cases where it was not.

5. Because a ranked order is not stable over time. Scores depend on engagement, recency, and model state, all of which change between the request for page one and the request for page two. A timestamp cursor only works when items have a fixed order; with ranking, recomputing the order for page two moves some posts above the cut, which the user never sees, and some below it, which the user sees twice. Ranking once when the feed is opened, storing the ordered list of IDs in a short-lived session, and paging through that list by position gives the user a consistent sequence, and pull-to-refresh starts a new session when they want fresh ranking.

6. Every user whose timeline lived on that node gets a cache miss at once, and each miss triggers a rebuild that pulls recent posts from everyone the user follows. Several million rebuilds, each scattering across hundreds of authors, hit the post store simultaneously, which is a stampede that can take down the post store and with it hydration for every user, turning a 2 percent cache loss into a full outage. The defences must exist beforehand: rebuilds rate limited and coalesced per user, a degraded read that pulls only from the user's most-interacted-with followees while the full rebuild waits, and a replica for each Redis primary so most node failures are a failover rather than a data loss at all.

7. Because the value of delivering a post through fan-out decays quickly, and late delivery competes with fresh work for the same capacity. An hour-old batch is usually the residue of a backlog; delivering it now pushes every newer post further behind and extends the backlog, while the followers concerned have probably already opened their feed. Those who have not will still see the post if it ranks highly, through rebuild, profile views, or candidate sources outside the timeline. Dropping stale work restores freshness for everyone faster, and it is safe because the post itself was durably stored before fan-out began, so nothing is lost except a late copy of a pointer.

## 105.19 Hands-on Exercise

**Part 1: build pull and measure it.** Load a synthetic graph of 100,000 users with power-law follower counts and 10 million posts into PostgreSQL. Implement fan-out on read with an `IN` query, and measure p99 feed latency as followee count grows from 50 to 2,000.

**Part 2: build push.** Add a Spring Boot fan-out consumer reading from Kafka and writing to Redis sorted sets. Measure feed read latency again, and measure fan-out throughput in inserts per second with and without pipelining.

**Part 3: break push with a celebrity.** Give one account 5 million followers and have it post ten times in a minute while ordinary accounts keep posting. Plot fan-out lag for the ordinary accounts' posts. Then put celebrity and ordinary fan-out on separate topics and compare.

**Part 4: build the hybrid.** Implement the celebrity flag with hysteresis and the read-time merge. Confirm the celebrity's posts appear in followers' feeds with no fan-out, and measure read latency with the celebrity list in a local cache versus fetched from Redis on every read.

**Part 5: prove idempotency.** Force Kafka redelivery of a batch. Show that `LPUSH` duplicates the post and `ZADD` does not. Then store a Snowflake ID as the score and find two IDs that collide or invert.

**Part 6: delete and block.** Delete a post that was fanned out, and block an author whose posts are in a timeline. Confirm both disappear on the next read without touching any timeline.

**Part 7: rank and paginate.** Add a scoring function and diversity pass. Paginate the ranked feed while engagement counts change between requests, and count duplicates and gaps. Then add feed sessions and count again.

**Part 8: lose a cache node.** Flush a tenth of the timeline keys during load. Observe the rebuild stampede on the post store, then add rate limiting, per-user coalescing, and a degraded read path, and repeat.

## 105.20 Further Reading

- Raffi Krikorian, *Timelines at Scale*, QCon San Francisco 2012 (video and slides on InfoQ), for Twitter's fan-out-on-write design.
- Twitter Engineering, *Twitter's Recommendation Algorithm* (2023), and the open-sourced `the-algorithm` repository, for candidate sourcing, ranking, and filtering.
- Facebook Engineering, *Serving Facebook Multifeed: Efficiency, performance gains through redesign* (2015), for fan-out on read with aggregators and leaves.
- Bronson et al., *TAO: Facebook's Distributed Data Store for the Social Graph*, USENIX ATC 2013.
- Meta, *How machine learning powers Facebook's News Feed ranking algorithm* (2021), for multi-prediction ranking.
- Silberstein et al., *Feeding Frenzy: Selectively Materializing Users' Event Feeds*, SIGMOD 2010, for the formal analysis of when to push and when to pull per producer and consumer pair.
- Martin Kleppmann, *Designing Data-Intensive Applications*, Chapter 1, which uses Twitter's home timeline as its opening example of describing load.
- Chapters in this book: Chapter 2 (synchronous reads, asynchronous fan-out), Chapter 9 (long-tail distributions), Chapter 18 (eventual consistency and read-your-own-writes), Chapter 20 (idempotency), Chapter 33 and Chapter 35 (caching and Redis), Chapter 50 (consistent hashing), Chapter 53 (Kafka), Chapter 56 (outbox), Chapter 60 (fallbacks), Chapter 62 (rate limiting rebuilds), Chapters 75 to 79 (estimation), Chapter 104 (Instagram, the same feed with media), and Chapter 123 (distributed caches).

---

**Next chapter: Chapter 106, YouTube.** A system where the writes are enormous: hours of video uploaded every minute, each one chunked, transcoded into a dozen renditions in parallel, and served to billions of viewers, with a view counter that has to survive a single video being watched a hundred thousand times a second.
