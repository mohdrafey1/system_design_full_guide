# Chapter 113: Reddit

## 113.1 Problem Statement

A link-sharing community site has 40 million monthly users and 25,000 active communities. It runs on a web tier, one large PostgreSQL primary with read replicas, and Memcached. Posts, comments, and votes are rows. A vote is `UPDATE posts SET score = score + 1 WHERE id = ?` inside the request. The front page is `SELECT ... ORDER BY hot_score DESC LIMIT 25`, recomputed every 60 seconds and cached.

**One evening, a single post goes viral. Four things break in three hours.**

**The hot row.** The post collects 380,000 upvotes in three hours, peaking at 900 votes per second. Every vote takes a row lock on the same row. **Vote latency at p99 reaches 14 seconds,** the connection pool is exhausted by transactions waiting on that one lock, and every other write on the site, including new comments on unrelated posts, stalls behind it.

**The cache stampede.** The front-page query takes 9 seconds against 200 million posts. Each time the 60-second cache entry expires, **30,000 concurrent requests miss at once** and each one runs the query. The database falls over roughly once a minute, recovers, and falls over again.

**The comment page.** The viral post has 41,000 comments. Rendering it runs a recursive CTE to assemble the whole tree, sorts every level, and produces 6 MB of HTML. **Each render takes 12 seconds,** and tens of thousands of people are trying to open it.

**The manipulation.** In the same week, 8,000 newly created accounts upvote a spam post to the top of the front page in 20 minutes. **Nothing in the design distinguishes a vote from a real person from a vote from a script.**

**A voting community looks like a forum with a counter. It is a write-heavy system disguised as a read-heavy one, where the hottest writes and the hottest reads land on the same few objects at the same moment, and where some of the writers are adversaries.** This chapter designs it.

## 113.2 Why This Problem Exists

**Readers are writers.** On most content sites a reader generates no writes. Here every upvote is a write, and the readers vastly outnumber the posters.

**Popularity is a power law.** Most posts get a handful of votes; a few get hundreds of thousands. The few are exactly the ones everyone is reading and voting on at the same time, so **write contention and read traffic concentrate on the same rows.**

**Ranking depends on votes and time, both of which keep changing.** A sorted listing that depends on a continuously changing score cannot be computed once and stored naively.

**Comment trees are recursive and unbounded.** A popular thread can have tens of thousands of comments nested dozens deep, and every reader wants the best ones first.

**A large share of traffic is logged out.** Visitors arriving from search engines and shared links see the same page as each other, which makes them very cacheable and very numerous.

**And votes have value, so people fake them.** Anything that decides visibility attracts manipulation, and the system must count votes while doubting some of them.

## 113.3 Real World Analogy

A town square with a giant notice board, run by volunteers.

**Voting.** In the naive version, every resident who likes a notice walks up and adds a tick to a single tally sheet pinned under it. For a popular notice, a queue of thousands forms at one sheet. **The fix is ballot boxes:** residents drop a slip in any box, and a clerk empties the boxes every few seconds, adds up the slips for each notice, and updates the tally once. The count is a few seconds behind, and nobody queues.

**Ranking.** The front board shows the twenty-five best notices. In the naive version, a clerk re-reads every notice ever posted to decide. **The fix is that each neighbourhood keeps its own short list of its top notices,** updated whenever a tally changes, and the front board is assembled by merging those short lists.

**The newest notices get a head start that never expires.** A notice posted this morning starts higher on the board than one posted yesterday, by a fixed amount. Yesterday's notice can still win, but it needs ten times the ticks for every half-day of age. That is Reddit's "hot" formula, and it means a notice's rank only changes when its tally changes, not as the clock moves.

**The discussion.** Under a popular notice, thousands of replies hang in threads. A visitor sees the best few branches, a few levels deep, with "more replies" slips where the rest are folded away. **Nobody unfolds all 41,000.**

**Tourists.** Most people passing through just look. For them, the square posts a photocopy of the board that is refreshed every minute, so they never queue at the clerk's desk. **And when the photocopy expires, only one clerk makes the new one,** while everyone else keeps reading the old copy for a few more seconds.

**Ballot inspectors** watch for a crowd of brand-new residents who all arrived today and all vote for the same notice. Their slips are kept, but quietly not counted.

## 113.4 Simple Explanation

**Four subsystems:**

```
VOTING      record each user's vote; aggregate scores asynchronously
            HARD PART: one post receiving thousands of votes per second

LISTINGS    hot, new, top, rising, per community and merged per user
            HARD PART: sorted order over a score that never stops changing

COMMENTS    trees of tens of thousands, sorted by quality
            HARD PART: render the best few hundred without loading the rest

CACHING     logged-out pages, objects, listings
            HARD PART: very hot keys and synchronised expiry
```

**The ideas that make it work:**

```
VOTE = UPSERT, SCORE = AGGREGATE   record intent per user; count in batches
HOT SCORE CHANGES ONLY ON VOTES    the time term is fixed at creation, so store it
PRECOMPUTED LISTINGS               top N per community, updated on vote events
MERGE ON READ                      a user's front page merges their communities' lists
TREE STRUCTURE SEPARATE FROM TEXT  sort and truncate ids first; fetch bodies last
SERVE LOGGED-OUT FROM THE EDGE     shared pages cached briefly at the CDN
ONE REBUILDER PER KEY              no stampedes on expiry
COUNT VOTES, DOUBT VOTERS          record all; weight or discard suspicious ones
```

**The single most useful mental model:** separate what a vote means to the voter (my arrow is orange, immediately) from what it means to the community (the score and the ranking, a few seconds later). The first must be instant and per user. The second can be eventual and batched, and batching is what makes it scale.

## 113.5 Technical Deep Dive

### 113.5.1 Requirements

**Functional:**

| Requirement | Notes |
|---|---|
| Communities | Subscribe, post links, text, images, video |
| Votes | Up, down, or none on posts and comments; changeable |
| Listings | Hot, new, top (hour, day, week, all), rising, per community |
| Home feed | Merged listing of a user's subscribed communities |
| Comments | Threaded replies, sorted by best, top, new, controversial |
| User state | My votes, saved, hidden, shown on every listing |
| Moderation | Remove, approve, lock, rules, automated filters, reports |
| Anti-abuse | Detect and neutralise vote manipulation and spam |

**Non-functional:**

| Property | Target | Why |
|---|---|---|
| Read latency | p99 under 300 ms for listings and comment pages | Browsing is the product |
| Vote latency | Under 100 ms to acknowledge | A vote must feel instant |
| Score freshness | Seconds | Rankings may lag; nobody can tell |
| Vote durability | A user's vote must persist | Users notice their own vote disappearing |
| Availability | Reads above all | Logged-out readers can be served stale pages |
| Consistency | Read-your-writes for a user's own votes and comments | Global scores may be eventual |

**The key relaxation is score freshness.** A score that is five seconds behind is indistinguishable from a correct one to every reader, and that slack is what lets votes be batched. **A user's own vote, by contrast, must show immediately,** which is a per-user consistency requirement that is cheap to meet separately.

### 113.5.2 Back of the envelope

Using Chapters 75 to 79, with round assumptions:

```
USERS
  Daily active users                    80 million
  Logged-out share of page views        ~ 50 percent

READS
  Page views per DAU per day            20
  Page views per day                    1.6 billion
  Average                               ~ 18,500 per second
  Peak (3x)                             ~ 55,000 per second
  Each page view: 1 listing or 1 comment page, plus ~25 to 200 objects

WRITES
  Votes per day                         300 million
  Average                               ~ 3,500 per second
  Peak (3x)                             ~ 10,000 per second
  Single viral post, peak               ~ 1,000 per second on ONE item
  Comments per day                      10 million        (~ 115 per second)
  Posts per day                         1.5 million       (~ 17 per second)

STORAGE
  Vote record (user, item, direction, time)  ~ 40 bytes
  Votes per year                        300M x 365 x 40 B ~ 4.4 TB
  Comments per year                     10M x 365 x 1 KB  ~ 3.7 TB
  Media                                 object storage, sized separately

LISTINGS
  Active communities                    100,000
  Listing length kept                   1,000 ids
  Sort variants                         ~ 6 (hot, new, rising, top x 3 windows)
  Memory                                100k x 1,000 x 6 x ~16 B ~ 10 GB
```

**What the numbers say:**

1. **Total write volume is small. Write concentration is the problem.** Ten thousand votes per second spread across millions of items is easy; a thousand per second on one row is not. **This is Chapter 42's hot-key problem in its purest form.**
2. **Votes outnumber comments thirty to one and posts two hundred to one.** The vote path deserves its own pipeline.
3. **All precomputed listings fit in memory** on a small Redis cluster (Chapter 35). There is no reason to sort at read time.
4. **Half the page views are logged out** and identical for everyone on the same URL. A CDN with even a 30-second TTL removes most of them from the origin.

### 113.5.3 APIs

**Reddit's public API is a good model**, including its "fullname" identifiers, which prefix an id with its type (`t1_` comment, `t2_` account, `t3_` post, `t5_` community):

```http
GET  /r/{community}/hot?limit=25&after=t3_1h2k9x
GET  /r/{community}/top?t=day&limit=25
GET  /r/{community}/new?limit=25
GET  /                                         (home feed: merged subscriptions)
POST /api/vote          id=t3_1h2k9x&dir=1     (1 up, 0 clear, -1 down)
POST /api/comment       parent=t1_kq81z2&text=...
GET  /comments/{post_id}?sort=confidence&limit=200&depth=10
GET  /api/morechildren?link_id=t3_1h2k9x&children=t1_a,t1_b,t1_c&sort=confidence
```

**A listing response carries ids and the viewer's own state, not computed rankings:**

```json
{
  "kind": "Listing",
  "data": {
    "after": "t3_1h2m40",
    "children": [
      { "kind": "t3",
        "data": { "name": "t3_1h2k9x", "title": "...", "subreddit": "programming",
                  "score": 48211, "num_comments": 3102, "created_utc": 1733212800,
                  "likes": true } }
    ]
  }
}
```

**Three design points:**

- **`dir` is a target state, not an increment.** "Set my vote to up" is idempotent; "add one" is not. Sending it twice, or retrying after a timeout, cannot double-count (Chapter 20).
- **`after` is a cursor** (the last fullname seen), never an offset, so pagination is stable while rankings shift underneath (Chapter 69).
- **`likes` is the viewer's own vote,** merged into the shared listing per request. The listing is shared and cacheable; the overlay is personal and cheap.

**`morechildren` exists because comment pages are truncated.** The first load returns the best part of the tree and placeholders for the rest, and the client fetches folded branches on demand. Section 113.5.7 explains why that is the whole solution to the 41,000-comment page.

### 113.5.4 Data model

**Separate the data by access pattern:**

| Data | Access pattern | Store |
|---|---|---|
| Posts, comments (text and metadata) | By id, in batches | Sharded relational or wide-column store, plus an object cache |
| Votes (who voted what) | By `(user, item)`: "did I vote on these 25 items?" | Sharded by `user_id` |
| Scores (ups, downs, hot value) | By item, updated in batches | Columns on the item, plus listings |
| Listings | Top N ids per community and sort | Redis sorted sets, rebuilt from the store if lost |
| Comment tree structure | Per post: parent to sorted children | One record per post, cached |
| Subscriptions | By user | Sharded by `user_id` |

```sql
CREATE TABLE posts (
  post_id       BIGINT       PRIMARY KEY,
  community_id  BIGINT       NOT NULL,
  author_id     BIGINT       NOT NULL,
  title         TEXT         NOT NULL,
  url           TEXT,
  body          TEXT,
  created_at    TIMESTAMPTZ  NOT NULL,
  ups           INTEGER      NOT NULL DEFAULT 0,
  downs         INTEGER      NOT NULL DEFAULT 0,
  hot           DOUBLE PRECISION NOT NULL,       -- stored: see Section 113.5.6
  num_comments  INTEGER      NOT NULL DEFAULT 0,
  removed       BOOLEAN      NOT NULL DEFAULT FALSE
);
CREATE INDEX ix_posts_community_hot ON posts (community_id, hot DESC)
  WHERE NOT removed;                                -- rebuild source for listings

CREATE TABLE comments (
  comment_id    BIGINT       PRIMARY KEY,
  post_id       BIGINT       NOT NULL,
  parent_id     BIGINT,                             -- NULL for top-level
  author_id     BIGINT       NOT NULL,
  body          TEXT         NOT NULL,
  created_at    TIMESTAMPTZ  NOT NULL,
  ups           INTEGER      NOT NULL DEFAULT 0,
  downs         INTEGER      NOT NULL DEFAULT 0,
  removed       BOOLEAN      NOT NULL DEFAULT FALSE
);
CREATE INDEX ix_comments_post ON comments (post_id);

-- One row per user per item, holding the CURRENT direction. Sharded by user.
CREATE TABLE votes (
  user_id       BIGINT       NOT NULL,
  item_id       BIGINT       NOT NULL,             -- post or comment
  direction     SMALLINT     NOT NULL,             -- -1, 0, 1
  voted_at      TIMESTAMPTZ  NOT NULL,
  counted       BOOLEAN      NOT NULL DEFAULT TRUE, -- FALSE if judged manipulative
  PRIMARY KEY (user_id, item_id)
);
```

**Why `votes` is keyed by user, not by item.** The query on every page view is "which of these 25 posts has this viewer voted on?", a single-shard lookup when keyed by `user_id`. The per-item total is never computed by scanning votes; it is maintained as `ups` and `downs` by the aggregator. **Keying votes by item would put a viral post's 380,000 vote rows on one shard,** recreating the hot spot.

**A note on Reddit's historical schema.** Reddit's open-sourced code stored most objects in a generic "thing and data" layout in PostgreSQL: a narrow table of fixed columns per type (ups, downs, date, flags) and a key-value table for everything else. It made adding fields trivial and pushed nearly all querying into caches and precomputed listings, because a key-value table cannot be indexed usefully. **That trade, schema flexibility in exchange for doing almost all reads from precomputed structures, is the same one this chapter makes deliberately.**

### 113.5.5 Hard part 1: counting votes without a hot row

**Section 113.1's vote path did three things in one synchronous transaction:** record the vote, increment the score, and implicitly change the ranking. Split them.

```
SYNCHRONOUS (per request, per user shard)
  upsert votes(user, item) = direction      -> read-your-writes for MY arrow
  compute delta = new direction - old direction
  publish {item, delta_ups, delta_downs} to Kafka, keyed by item_id

ASYNCHRONOUS (per item, batched)
  aggregator consumes deltas for ~1 second
  one UPDATE per item: ups += sum, downs += sum, hot = f(ups, downs, created)
  update listings that contain the item
```

**The user's vote is recorded in its own shard with no contention,** because each user has one row per item. The score update moves to a consumer that sees every delta for a given item (Kafka partitions by `item_id`, Chapter 53) and collapses a second's worth into one write. **900 row-lock acquisitions per second on the viral post become one.**

```java
@RestController
public class VoteController {

    private final VoteRepository votes;                     // sharded by user_id
    private final KafkaTemplate<Long, VoteDelta> kafka;
    private final AbuseSignals abuse;

    public VoteController(VoteRepository votes, KafkaTemplate<Long, VoteDelta> kafka,
                          AbuseSignals abuse) {
        this.votes = votes;
        this.kafka = kafka;
        this.abuse = abuse;
    }

    @PostMapping("/api/vote")
    public ResponseEntity<Void> vote(@AuthenticationPrincipal Account user,
                                     @RequestParam String id,
                                     @RequestParam int dir) {
        if (dir < -1 || dir > 1) return ResponseEntity.badRequest().build();
        long itemId = Fullname.parseId(id);

        // Target state, not increment: idempotent under retries.
        boolean counted = abuse.shouldCount(user, itemId);
        VoteChange change = votes.upsert(user.id(), itemId, (short) dir, counted);
        if (change.isNoop() || !counted) {
            // Same direction as before, or a vote we record but do not count.
            // The user still sees their own vote; the score does not move.
            return ResponseEntity.noContent().build();
        }

        // Keyed by item: every delta for one item goes to one partition,
        // so a single aggregator owns that item's score.
        kafka.send("vote-deltas", itemId,
                new VoteDelta(itemId, change.deltaUps(), change.deltaDowns()));
        return ResponseEntity.noContent().build();
    }
}
```

**`votes.upsert` returns the delta** by reading the previous direction in the same statement:

```sql
-- PostgreSQL: one round trip, returns the old and new direction.
WITH old AS (
  SELECT direction, counted FROM votes WHERE user_id = :uid AND item_id = :item
  FOR UPDATE
), upserted AS (
  INSERT INTO votes (user_id, item_id, direction, voted_at, counted)
  VALUES (:uid, :item, :dir, now(), :counted)
  ON CONFLICT (user_id, item_id)
  DO UPDATE SET direction = EXCLUDED.direction, voted_at = EXCLUDED.voted_at,
                counted = EXCLUDED.counted
  RETURNING direction
)
SELECT (SELECT direction FROM old) AS old_direction,
       (SELECT counted   FROM old) AS old_counted,
       (SELECT direction FROM upserted) AS new_direction;
```

**The aggregator:**

```java
@Component
public class VoteAggregator {

    private final ScoreRepository scores;
    private final ListingUpdater listings;

    public VoteAggregator(ScoreRepository scores, ListingUpdater listings) {
        this.scores = scores;
        this.listings = listings;
    }

    // Batch listener: Kafka hands over everything polled from this partition,
    // typically a second's worth, and commits the offset after we return.
    @KafkaListener(topics = "vote-deltas", groupId = "score-aggregator",
                   containerFactory = "batchFactory")
    public void onBatch(List<VoteDelta> batch) {
        Map<Long, long[]> perItem = new HashMap<>();
        for (VoteDelta d : batch) {
            long[] acc = perItem.computeIfAbsent(d.itemId(), k -> new long[2]);
            acc[0] += d.deltaUps();
            acc[1] += d.deltaDowns();
        }
        perItem.forEach((itemId, acc) -> {
            if (acc[0] == 0 && acc[1] == 0) return;
            // One UPDATE per item per batch, however many votes arrived.
            ItemScore s = scores.applyDelta(itemId, acc[0], acc[1]);  // recomputes hot
            listings.onScoreChanged(s);
        });
    }
}
```

**Delivery semantics.** Kafka gives at-least-once delivery, so after a crash the aggregator can reapply a batch it had already written. Two remedies: store the last applied offset per partition in the same transaction as the score updates (exactly-once by construction), or accept a tiny, bounded over-count and periodically **reconcile scores from the vote table,** which is the source of truth. **The vote table is the ledger; the score is a cache of its sum.** That framing makes every recovery question easy.

**Showing a viewer their own vote** needs no coordination with the aggregator: the page reads the viewer's `votes` rows for the 25 items on screen, a single-shard query, and colours the arrows. The score next to the arrow may not include the vote for a second or two; clients add the viewer's own change locally so it looks instant.

**Displayed scores are approximate on purpose.** Reddit has long "fuzzed" displayed vote counts, adding noise so that a bot operator cannot tell from the visible number whether their votes are being counted. **The exact number is less useful to the reader than it is to an attacker.**

### 113.5.6 Hard part 2: hot ranking and precomputed listings

**Reddit's "hot" function,** from its open-sourced code, translated to Java:

```java
public final class Ranking {

    // Reddit's epoch: 8 December 2005, 07:46:43 UTC.
    private static final long EPOCH_SECONDS = 1134028003L;

    public static double hot(long ups, long downs, Instant createdAt) {
        long score = ups - downs;
        double order = Math.log10(Math.max(Math.abs(score), 1));
        int sign = Long.signum(score);
        long seconds = createdAt.getEpochSecond() - EPOCH_SECONDS;
        double raw = sign * order + seconds / 45000.0;
        return Math.round(raw * 1e7) / 1e7;          // 7 decimal places
    }
}
```

**Read it slowly, because its shape is the design:**

```
sign * log10(|score|)     votes matter logarithmically:
                          the first 10 votes count as much as the next 90,
                          and as much as the next 900 after that

seconds / 45000           a post created 45,000 s (12.5 hours) later starts
                          one whole point higher, equivalent to 10x the votes

The time term depends on CREATION time, not on NOW.
```

**That last line is the important one.** Many ranking formulas decay with the current time, as in "score divided by age to some power", which means every item's rank changes every second and the whole listing must be recomputed continuously. **Reddit's formula does the opposite: it gives newer posts a permanent head start instead of making older posts decay.** The relative order of two posts changes only when one of them gets votes. So `hot` can be stored as a column, updated by the aggregator on vote batches, and indexed. **Time passing costs nothing.**

**Precomputed listings in Redis sorted sets.** Each community keeps its top 1,000 post ids per sort:

```
# When the aggregator recomputes a post's hot value:
ZADD   listing:hot:programming   7745.1234567  1h2k9x
ZREMRANGEBYRANK listing:hot:programming 0 -1001     # keep only the top 1,000

# New posts:
ZADD   listing:new:programming   1733212800    1h2m40
ZREMRANGEBYRANK listing:new:programming 0 -1001

# Top of the day, with a window:
ZADD   listing:top:day:programming  48211       1h2k9x
# (rebuilt hourly from the store, since items must also LEAVE the window)

# Reading page 2 of hot (25 per page):
ZREVRANGE listing:hot:programming 25 49
```

**Listings are capped at 1,000,** and Reddit's own listings stop paginating at about that depth. Nobody reads page 41, and capping keeps every sorted set small and every update cheap. **A listing is a cache, not a source of truth:** if Redis loses it, it is rebuilt from `ix_posts_community_hot` in the database.

**Only items that matter trigger listing updates.** A vote on a post outside the top 1,000 of its community updates the score but checks the listing's minimum before writing; most votes on obscure posts never touch Redis at all.

**The home feed is a merge on read.** A user subscribed to 50 communities gets a front page made by merging the top of each community's hot listing:

```java
public List<Long> homeFeed(List<Long> communityIds, int limit) {
    // Each source is already sorted by hot, descending. Take the top
    // ~limit from each, then k-way merge with a heap: O(limit * log k).
    record Head(double hot, long postId, Iterator<ScoredId> rest) {}
    PriorityQueue<Head> heap =
            new PriorityQueue<>(Comparator.comparingDouble(Head::hot).reversed());

    for (long c : communityIds) {
        Iterator<ScoredId> it = listings.topHot(c, limit).iterator();
        if (it.hasNext()) {
            ScoredId first = it.next();
            heap.add(new Head(first.score(), first.id(), it));
        }
    }
    List<Long> out = new ArrayList<>(limit);
    while (!heap.isEmpty() && out.size() < limit) {
        Head h = heap.poll();
        out.add(h.postId());
        if (h.rest().hasNext()) {
            ScoredId next = h.rest().next();
            heap.add(new Head(next.score(), next.id(), h.rest()));
        }
    }
    return out;
}
```

**Why merge on read here, when Chapter 105's timeline uses fan-out on write.** On Twitter, every user follows a different set of thousands of accounts, so each home timeline is unique and precomputing it at write time saves repeated work. Here, users subscribe to **communities**, each shared by up to millions of subscribers. There are only 100,000 community listings, each read by many users, so they are precomputed once and shared. **Merging 50 short sorted lists at read time is cheap; maintaining 80 million personal feeds would be enormous and pointless.** In practice, real feeds also blend in normalisation so that one huge community does not drown small ones, but the mechanism is the merge.

### 113.5.7 Hard part 3: comment trees

**Section 113.1 rendered 41,000 comments to show the first screenful.** The fix has three parts: sort within siblings by a quality score, keep the tree's shape separate from comment bodies, and truncate the tree to a budget before fetching any text.

**Sorting by "best".** Sorting by net score favours old comments that have had time to accumulate votes. Sorting by upvote ratio favours a comment with one upvote and no downvotes (100 percent) over one with 900 up and 100 down (90 percent). **The "best" sort, which Reddit adopted in 2009, uses the lower bound of the Wilson score confidence interval:** "given the votes so far, we are confident, at a chosen level (Reddit's code uses 80 percent), that the true upvote fraction is at least this". Few votes produce a wide interval and a low bound; many votes narrow it.

```java
public final class Confidence {

    private static final double Z = 1.281551565545;   // 80% one-sided, as in Reddit's code

    /** Lower bound of the Wilson score interval for the upvote fraction. */
    public static double wilsonLowerBound(long ups, long downs) {
        long n = ups + downs;
        if (n == 0) return 0.0;
        double p = (double) ups / n;
        double z2 = Z * Z;
        double centre = p + z2 / (2 * n);
        double margin = Z * Math.sqrt((p * (1 - p) + z2 / (4 * n)) / n);
        return (centre - margin) / (1 + z2 / n);
    }
}
```

```
ups  downs   ratio   wilson lower bound (z = 1.28)
  1      0   1.00    0.38
 10      0   1.00    0.86
900    100   0.90    0.89
 50     50   0.50    0.44
```

**The structure, separate from the text.** Per post, store a compact tree: for each comment, its children's ids sorted by the chosen sort, with the score needed to keep them sorted. It is small (tens of bytes per comment), so even a 41,000-comment tree is about a megabyte and loads in one read.

```
tree:t3_1h2k9x:confidence
  ROOT      -> [c9, c2, c41, c7, ...]         (sorted by wilson score)
  c9        -> [c12, c88, c3, ...]
  c12       -> [c90, ...]
  ...
```

**Rendering with a budget.** Walk the tree depth-first in sorted order, emitting ids until a budget of comments (say 200) or a depth limit (say 10) is reached. Wherever the walk stops early, emit a "more" stub that lists the remaining child ids for `morechildren`.

```java
public final class CommentPageBuilder {

    public record Node(long id, int depth) {}
    public record More(long parentId, List<Long> childIds, int depth) {}
    public record Page(List<Node> nodes, List<More> stubs) {}

    public Page build(Map<Long, List<Long>> sortedChildren, long root,
                      int maxComments, int maxDepth) {
        List<Node> nodes = new ArrayList<>();
        List<More> stubs = new ArrayList<>();
        walk(sortedChildren, root, 0, maxComments, maxDepth, nodes, stubs);
        return new Page(nodes, stubs);
    }

    private void walk(Map<Long, List<Long>> tree, long parent, int depth,
                      int budget, int maxDepth, List<Node> nodes, List<More> stubs) {
        List<Long> children = tree.getOrDefault(parent, List.of());
        for (int i = 0; i < children.size(); i++) {
            if (nodes.size() >= budget || depth >= maxDepth) {
                // Fold the rest of this sibling group into one stub.
                stubs.add(new More(parent, children.subList(i, children.size()), depth));
                return;
            }
            long child = children.get(i);
            nodes.add(new Node(child, depth));
            walk(tree, child, depth + 1, budget, maxDepth, nodes, stubs);
        }
    }
}
```

**Only after the walk** does the page fetch bodies for the 200 chosen ids, in one batched multi-get from the object cache. **The 41,000-comment page now reads one tree record and 200 comment objects,** and renders in tens of milliseconds.

**Keeping the tree current.** A new comment appends its id to its parent's child list. A vote batch on a comment changes its Wilson score and may move it within its sibling list. Both are writes to the post's tree record, so they are serialised per post: the vote aggregator and the comment writer route tree updates for a post through one partition (keyed by `post_id`), which removes contention without locks. **Small reorderings can be applied lazily,** because a comment moving one place among its siblings a few seconds late is invisible.

**Alternatives for the persistent form of the tree** (Chapter 39 for indexing):

| Representation | Read subtree | Insert | Notes |
|---|---|---|---|
| Adjacency list (`parent_id`) | Recursive query | Cheap | Section 113.1's CTE; fine as the source of truth |
| Materialised path (`/c9/c12/c90`) | Prefix scan | Cheap | Sorting by path gives tree order, not quality order |
| Closure table | Join | Many rows per insert | Flexible queries, heavy writes |
| **Precomputed tree record per post** | **One read** | **Rewrite a small record** | The read-optimised choice; rebuilt from the adjacency list if lost |

**The source of truth stays a plain adjacency list.** The tree record is a cache derived from it, exactly as listings are derived from posts and scores are derived from votes. **The pattern repeats across the whole design: a simple, normalised ledger underneath, and read-optimised structures rebuilt from it.**

### 113.5.8 Caching, logged-out traffic, and stampedes

**Three layers of cache, matching three kinds of sharing:**

```
CDN (Chapter 32)        whole rendered pages for LOGGED-OUT users
                        shared by everyone on the same URL; TTL tens of seconds

Object cache            posts, comments, accounts, communities by id
(Memcached, Ch 36)      shared by every page that shows them

Precomputed structures  listings (Redis), comment trees, per-post counts
                        shared by every viewer of a community or post
```

**Logged-in pages are assembled, not cached whole:** the shared listing and objects come from cache, and a thin per-user overlay (my votes, hidden posts, saved state, blocked users) is applied on top. **Personalisation is a cheap layer over expensive shared work,** never a reason to skip the cache.

**Section 113.1's stampede** happened because 30,000 requests saw an expired key at the same moment and all rebuilt it. Three standard defences (Chapter 34), used together:

```java
@Component
public class ListingCache {

    private final Cache<String, CachedListing> cache;           // local or remote
    private final ConcurrentMap<String, CompletableFuture<CachedListing>> inFlight =
            new ConcurrentHashMap<>();
    private final ListingSource source;

    public ListingCache(Cache<String, CachedListing> cache, ListingSource source) {
        this.cache = cache;
        this.source = source;
    }

    public CachedListing get(String key) {
        CachedListing c = cache.getIfPresent(key);
        if (c != null && !c.isStale()) return c;

        // 1. Request coalescing: one rebuild per key per process;
        //    concurrent callers wait on the same future.
        CompletableFuture<CachedListing> f = inFlight.computeIfAbsent(key, k ->
                CompletableFuture.supplyAsync(() -> source.build(k))
                        .whenComplete((v, e) -> {
                            if (v != null) cache.put(k, v);
                            inFlight.remove(k);
                        }));

        // 2. Stale-while-revalidate: if we hold a stale copy, serve it now
        //    and let the rebuild finish in the background.
        if (c != null) return c;
        return f.join();
    }
}

// 3. Jittered TTLs: each entry's freshness window is base TTL +/- 10%,
//    so keys written together do not all expire together.
```

**Coalescing within a process is not enough across 2,000 processes,** so the rebuild is also guarded by a short lease in the shared cache (Memcached's `add` succeeds for only one caller), and losers serve stale data. **The goal is one rebuild per key across the fleet, not one per process.**

**At the CDN, the same idea is `stale-while-revalidate`** in `Cache-Control`, plus request collapsing at the edge, so a viral page that expires is refetched from origin once per edge location rather than once per viewer.

### 113.5.9 Anti-manipulation and moderation

**Vote manipulation is an arms race, so design for doubt rather than certainty:**

- **Record every vote; decide later whether it counts.** The `counted` flag lets the system neutralise votes retroactively once a ring of accounts is identified, and the reconciler recomputes affected scores from the ledger.
- **Do not tell the attacker.** A discounted vote still shows as cast to its voter. Displayed scores are fuzzed. Feedback is what lets an attacker tune their bots, so withhold it.
- **Weight by signals,** such as account age, verified email, prior behaviour, IP and device clustering, and voting patterns that are too synchronised to be human.
- **Rate-limit by trust** (Chapter 62): new accounts get low limits on votes, posts, and comments, raised as they establish history.
- **Moderation is per community,** with human moderators, automated rule engines (Reddit's AutoModerator is the well-known example), report queues, and site-wide safety teams above them. Removal is a flag on the item, filtered at read time and from listings, so it is reversible.

### 113.5.10 Scaling and failure handling

**Scaling:**

| Component | Scales by |
|---|---|
| Web and API tier | Stateless horizontal scaling (Chapter 21) |
| Votes | Shard by `user_id`; Kafka partitions by `item_id` for aggregation |
| Posts and comments | Shard by id; object cache in front |
| Listings | Redis cluster, partitioned by community (Chapter 35) |
| Comment trees | Partitioned by `post_id`; cached |
| Logged-out reads | CDN |

**Failure handling:**

| Failure | Effect | Handling |
|---|---|---|
| Aggregator lag | Scores and rankings a few minutes stale | Votes are safe in the ledger; scale consumers; nobody can tell a stale score |
| Aggregator double-applies a batch | Small over-count | Offset stored with updates, or periodic reconciliation from the vote table |
| Redis listings lost | Listings empty | Rebuild from the database index; serve the CDN copy meanwhile |
| Comment tree record lost or corrupt | Comment page fails | Rebuild from the adjacency list for that post |
| Cache expiry on a viral key | Stampede | Coalescing, leases, stale-while-revalidate, jittered TTLs |
| Database primary failover | Writes fail for seconds | Votes retried idempotently (target state); reads continue from caches and replicas |
| Whole origin down | Site down for logged-in users | CDN serves stale pages to logged-out users; the site appears read-only |
| Bad infrastructure change | Broad outage | Staged rollouts, tested restore and rollback (Section 113.9's 2023 outage) |

**Read availability is cheap to buy here** because so much is shared and cacheable: an origin outage can be a read-only site for half the audience instead of an error page for everyone.

## 113.6 Architecture Diagram

```mermaid
graph TB
    U[Logged-out readers] --> CDN[CDN<br/>rendered pages<br/>stale-while-revalidate]
    L[Logged-in users] --> API
    CDN -->|miss, collapsed| API[Web / API tier<br/>stateless]

    API -->|my votes, subscriptions| VDB[(Votes and user data<br/>sharded by user_id)]
    API -->|objects by id| OC[Object cache<br/>Memcached]
    OC --> PDB[(Posts and comments<br/>source of truth)]
    API -->|listings| RL[(Redis sorted sets<br/>top 1,000 per community<br/>hot, new, top, rising)]
    API -->|comment tree| CT[(Comment tree records<br/>per post, per sort)]

    API -->|vote delta, keyed by item_id| K[(Kafka: vote-deltas)]
    K --> AG[Vote aggregator<br/>batch per item per second<br/>one UPDATE per item]
    AG -->|ups, downs, hot| PDB
    AG --> RL
    AG --> CT

    API -->|new comment, keyed by post_id| K2[(Kafka: comments)]
    K2 --> TW[Tree writer] --> CT

    AB[Anti-abuse signals<br/>counted or not] -.-> API
    RC[Reconciler<br/>scores from vote ledger] -.-> PDB
```

```
  LOGGED-OUT READERS                         LOGGED-IN USERS
        |                                           |
        v                                           |
  CDN: whole pages, short TTL, stale-while-revalidate, request collapsing
        | miss (one per edge)                       |
        v                                           v
  WEB / API (stateless) ---------------------------------------------+
     |  read:  listing ids  <- REDIS sorted sets (top 1,000 / community)
     |         objects      <- MEMCACHED <- posts, comments store
     |         tree         <- COMMENT TREE record (sorted child ids)
     |         my votes     <- VOTES sharded by user_id (overlay)
     |
     |  vote:  upsert votes(user, item) = dir      (idempotent, my arrow now)
     |         delta -> KAFKA vote-deltas, key = item_id
     |                     |
     |                     v
     |            AGGREGATOR: sum ~1 s per item -> ONE update per item
     |                     |-> posts/comments: ups, downs, hot
     |                     |-> Redis listings (only if within top 1,000)
     |                     '-> comment tree sibling order
     |
     |  comment: insert -> KAFKA comments, key = post_id -> TREE WRITER
     v
  RECONCILER: periodically recompute scores from the vote ledger
  ANTI-ABUSE: record all votes, count only trusted ones, fuzz displayed scores
```

## 113.7 Request Flow

**Flow 1: a vote on a viral post.**

```mermaid
sequenceDiagram
    participant U as User
    participant A as API
    participant V as Votes (user shard)
    participant K as Kafka (key = item)
    participant G as Aggregator
    participant P as Posts store
    participant R as Redis listings

    U->>A: POST /api/vote id=t3_1h2k9x dir=1
    A->>V: upsert (user, item) = 1, returns old = 0
    V-->>A: delta ups +1
    A->>K: VoteDelta(1h2k9x, +1, 0)
    A-->>U: 204 (arrow is orange now)
    Note over K,G: 900 deltas arrive for this item in the next second
    K->>G: batch
    G->>G: sum: ups +870, downs +30
    G->>P: ONE update: ups, downs, hot
    G->>R: ZADD listing:hot:community hot 1h2k9x
```

**Flow 2: opening a 41,000-comment post.**

```mermaid
sequenceDiagram
    participant U as Reader
    participant A as API
    participant CT as Comment tree store
    participant OC as Object cache
    participant V as Votes (user shard)

    U->>A: GET /comments/1h2k9x?sort=confidence
    A->>CT: read tree record (sorted child ids)
    CT-->>A: ~1 MB structure, no text
    A->>A: depth-first walk, budget 200, depth 10, emit "more" stubs
    A->>OC: multi-get 200 comment objects + post
    OC-->>A: objects
    A->>V: my votes on these 201 items
    V-->>A: overlay
    A-->>U: page with 200 comments and "load more" stubs
    U->>A: GET /api/morechildren (folded branch)
```

1. **A vote writes one row in the voter's own shard,** with no contention, and returns immediately.
2. **Score updates are batched per item,** turning hundreds of writes per second into one.
3. **Rankings update only when scores change,** because `hot` does not depend on the current time.
4. **Comment pages read the tree shape first,** truncate to a budget, and only then fetch text.
5. **Per-user state is an overlay** on shared, cached data.

## 113.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Vote endpoint | Record the user's choice | Double counting on retry | Target-state semantics, upsert per `(user, item)` |
| Vote ledger | Source of truth for votes | Hot shard if keyed by item | Shard by `user_id` |
| Vote aggregator | Sum deltas per item | Row-lock contention per vote | Batch per item via Kafka partitioning |
| Reconciler | Correct drift | Over-count after replays | Recompute from the ledger |
| Hot ranking | Order listings | Time-decaying formulas need constant recomputation | Creation-time offset; store and index `hot` |
| Listings | Top N per community and sort | Sorting at read time | Redis sorted sets capped at 1,000 |
| Home feed | Merged subscriptions | Per-user precomputed feeds | k-way merge on read |
| Comment tree record | Sorted structure per post | Loading the whole tree with text | Separate structure from text; budgeted walk |
| Comment sort | Quality ordering | Net score or ratio misleads | Wilson lower bound |
| Object cache | Posts, comments, accounts | Stampede on hot keys | Coalescing, leases, stale-while-revalidate |
| CDN | Logged-out pages | Origin overload on expiry | Short TTL, stale-while-revalidate, collapsing |
| Anti-abuse | Neutralise manipulation | Attackers learn what works | Record all, count selectively, fuzz scores |
| Moderation | Remove or lock content | Irreversible deletes | Flags filtered at read time |

## 113.9 Production Example

**Reddit open-sourced its main codebase for most of its first decade,** and several of this chapter's mechanisms come straight from it. The `hot` function, with its 1134028003 epoch, base-10 logarithm of the net score, and 45,000-second time divisor, is in that code. So is the `confidence` sort, the Wilson score lower bound, which Reddit introduced in 2009 in a blog post written by Randall Munroe, building on Evan Miller's essay "How Not To Sort By Average Rating". The open-source code also shows the "thing and data" PostgreSQL schema, heavy use of Memcached, precomputed listings, and votes processed asynchronously through message queues.

**Reddit's listings stop at about 1,000 items,** which any user who has tried to scroll far back in a community has seen. It is the visible edge of Section 113.5.6's capped, precomputed listings.

**"View Counting at Reddit" (2017)** describes counting unique views per post using HyperLogLog (Chapter 49's probabilistic relatives), with events flowing through Kafka, counters in Redis, and persistence in Cassandra. It is a second example of the same principle as vote aggregation: an approximate, asynchronous count is fine when nobody needs the exact number immediately, and it is orders of magnitude cheaper.

**"How We Built r/place" (2017)** describes a collaborative canvas for the 2017 April Fools' event, storing the canvas as a Redis bitfield with a few bits per pixel and broadcasting updates over WebSockets. It shows the same instincts at a smaller scale: a compact in-memory structure as the hot copy, a durable store behind it, and aggressive CDN caching for the full board.

**Reddit's Pi Day outage (March 14, 2023)** is published in detail as "You Broke Reddit: The Pi-Day Outage". An upgrade of Kubernetes on a core cluster broke cluster networking because a networking configuration selected nodes by a label that the new Kubernetes version no longer applied; the site was down for several hours and recovery required restoring the cluster from backup. **It belongs in Section 113.5.10's last row:** the data design survived intact, and the outage came from infrastructure configuration, which is why staged rollouts and rehearsed restores matter as much as any caching strategy.

**Reddit has also written about moving from its original Python monolith toward services written in Go and a GraphQL API layer,** an incremental migration that kept the data structures in this chapter (listings, trees, vote aggregation) while changing what served them.

## 113.10 Advantages

- **Batching votes per item** removes hot-row contention entirely.
- **Target-state votes are idempotent,** so retries and double clicks are harmless.
- **A creation-time ranking offset** makes `hot` storable and indexable; time passing costs nothing.
- **Capped, precomputed listings** make every listing read a range query on a small sorted set.
- **Merge on read** suits community subscriptions, sharing one listing across millions of readers.
- **Separating tree structure from text** makes enormous threads cheap to render.
- **The Wilson lower bound** ranks comments sensibly regardless of vote volume.
- **Shared caches with per-user overlays** keep logged-in pages cheap.
- **A ledger underneath every derived structure** makes all of them rebuildable.

## 113.11 Limitations

- **Scores and rankings are seconds behind,** which is invisible to readers but complicates debugging and moderation tooling.
- **Listings stop at 1,000,** so deep history is reachable only through search or direct links.
- **Merge on read costs a fan-in per request,** which grows with the number of subscriptions.
- **Tree records must be serialised per post,** so a single extremely active thread has a single writer.
- **Fuzzed scores are deliberately inaccurate,** which some users find frustrating.
- **Anti-abuse is probabilistic,** so some manipulation succeeds and some real votes are discounted.
- **Many derived structures** (scores, listings, trees, caches) each need a rebuild path and monitoring.

## 113.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Asynchronous, batched scores | No hot-row contention | Scores lag by seconds | 900 row locks per second on one post |
| Votes keyed by user | Single-shard "my votes" lookups | Item totals must be maintained separately | Viral items become hot shards |
| Target-state vote API | Idempotent retries | Must read the previous state to compute deltas | Double counting on retries |
| Creation-time `hot` offset | Store and index the rank | Old posts never decay on their own | Recompute every listing continuously |
| Capped precomputed listings | Small, fast sorted sets | No page past ~1,000 | Sorting 200 million posts at read time |
| Merge on read for home feed | One shared listing per community | Per-request merge cost | 80 million personal feeds to maintain |
| Tree structure separate from text | Budgeted rendering of huge threads | A derived structure to maintain | Section 113.1's 12-second, 6 MB page |
| Wilson lower bound | Fair to both new and established comments | Harder to explain than net score | One-vote comments at 100 percent, or old comments forever on top |
| CDN for logged-out pages | Half of traffic never reaches origin | Logged-out users see pages up to a minute old | Origin sized for every anonymous view |
| Record all votes, count selectively | Retroactive neutralisation; attacker gets no feedback | Ledger stores votes that do not count | Manipulators learn which bots work |

The trade at the centre: **give up exact, instantaneous global numbers, which no reader can perceive, in exchange for removing contention from the hottest objects in the system.** Every component that scales here does so because it is allowed to be a few seconds behind a ledger that is always right.

## 113.13 Common Mistakes

- **Incrementing a score column inside the vote request,** creating a hot row on every popular item.
- **Vote APIs that increment** rather than set a target state.
- **Storing votes keyed by item,** concentrating a viral post's votes on one shard.
- **Ranking formulas that decay with current time,** forcing continuous recomputation.
- **Sorting listings at read time** over the whole table.
- **Precomputing a personal feed per user** when users subscribe to shared communities.
- **Loading the entire comment tree with text** to render the first page.
- **Sorting comments by net score or raw ratio.**
- **Cache entries that expire together,** with no coalescing or stale serving.
- **Coalescing per process only,** while a large fleet still stampedes.
- **Showing manipulators exactly which votes counted.**
- **Hard-deleting removed content** instead of flagging it.
- **Derived structures with no rebuild path from the source of truth.**

## 113.14 Interview Questions

1. A post receives 1,000 upvotes per second. How do you record and count them?
2. How do you make voting idempotent?
3. Explain Reddit's hot formula. Why can its result be stored and indexed?
4. How would you build the per-community hot listing? What happens if Redis loses it?
5. Should the home feed be fan-out on write or merge on read? Compare with Twitter.
6. Design storage and rendering for a post with 50,000 comments.
7. Why is sorting comments by net score or by upvote ratio wrong, and what replaces it?
8. A front-page cache entry expires and 30,000 requests miss. What happens, and how do you prevent it?
9. How do you serve logged-out users cheaply while logged-in users see their own votes?
10. How would you detect and neutralise a vote-manipulation ring without alerting it?
11. Estimate the memory needed to hold every community's listings.

## 113.15 Production Best Practices

- **Separate the vote ledger from the score,** and batch score updates per item through a partitioned stream.
- **Make votes target-state upserts,** keyed by `(user, item)` and sharded by user.
- **Keep a reconciler** that recomputes scores from the ledger.
- **Use ranking functions whose time term is fixed at creation,** so ranks can be stored.
- **Precompute listings per community and sort, capped at a fixed length,** with a rebuild path from the database.
- **Merge subscribed listings on read** for the home feed.
- **Store comment tree structure separately from comment text,** walk it with a budget, and fetch text last.
- **Sort comments by a confidence bound,** not by net score or ratio.
- **Serve logged-out pages from the CDN** with short TTLs and `stale-while-revalidate`.
- **Coalesce rebuilds across the fleet** with leases, serve stale on expiry, and jitter TTLs.
- **Apply per-user state as an overlay** on shared cached data.
- **Record every vote, count selectively, fuzz displayed scores,** and rate-limit by account trust.
- **Flag rather than delete** removed content.
- **Monitor aggregator lag, listing rebuild rate, cache hit rate per layer, and stampede indicators** (concurrent misses per key).

## 113.16 Summary

A voting community looks like a forum with a counter on each post, and Section 113.1 shows what happens when it is built that way. A viral post's 900 votes per second queued on one row lock and stalled every write on the site. A front page sorted at read time took nine seconds and fell over each time its cache expired, because thirty thousand requests rebuilt it at once. A 41,000-comment thread took twelve seconds to render because the whole tree was assembled to show its first screen. And eight thousand fresh accounts voted spam onto the front page because every vote counted equally.

**Votes are fixed by separating what a vote means to the voter from what it means to the community.** The voter's choice is a target-state upsert into a ledger keyed by user, which is idempotent, uncontended, and immediately visible to them. The community's view, the score and the ranking, is derived asynchronously: deltas flow through a stream partitioned by item, and an aggregator applies a second's worth as one update. Hundreds of row locks per second become one, and the score is a few seconds behind a ledger that a reconciler can always recompute from.

**Rankings are fixed by a formula that does not depend on the current time.** Reddit's hot function gives newer posts a permanent head start rather than making older posts decay, so a post's rank changes only when its votes change. That makes `hot` a stored, indexed value, and it makes precomputed listings possible: a capped sorted set per community and sort, updated by the aggregator and rebuilt from the database if lost. The home feed merges a user's subscribed listings on read, which is the right answer when subscriptions are to shared communities rather than to individual accounts, the reverse of Chapter 105's timeline.

**Comment trees are fixed by separating structure from text.** A compact per-post record of sorted child ids is walked depth-first with a budget, folding the remainder into "more" stubs, and only then are the few hundred chosen comments fetched. Siblings are ordered by the lower bound of the Wilson score interval, which fairly ranks a comment with ten votes against one with a thousand.

Around all of it sit caches matched to sharing: a CDN for logged-out pages, an object cache for posts and comments, and precomputed structures for listings and trees, each protected against stampedes by coalescing, leases, stale serving, and jittered expiry, with per-user state applied as a thin overlay. **And because votes have value, the system records every vote but counts selectively, withholds feedback from manipulators, and keeps a plain ledger underneath every derived number so that any of them can be corrected after the fact.**

## 113.17 Quick Revision Notes

- **Readers are writers:** votes outnumber comments and posts by orders of magnitude.
- **The problem is write concentration,** not write volume: hot rows on viral items.
- **Vote = target-state upsert** in a ledger keyed by `(user, item)`, sharded by user.
- **Score = batched aggregate:** Kafka keyed by `item_id`, one update per item per second.
- **Ledger is truth; score is a cache.** Reconcile from the ledger.
- **Hot = sign x log10(|score|) + (created - epoch) / 45000.** Time term fixed at creation, so store and index it.
- **Listings:** Redis sorted sets, top 1,000 per community per sort; rebuildable.
- **Home feed:** k-way merge on read of subscribed communities (opposite of Twitter's fan-out on write).
- **Comment trees:** structure separate from text; budgeted depth-first walk; "more" stubs; fetch text last.
- **Best sort = Wilson score lower bound.**
- **Caches:** CDN for logged-out, object cache, precomputed structures; per-user overlay.
- **Stampedes:** coalesce, lease across the fleet, serve stale, jitter TTLs.
- **Anti-abuse:** record all, count selectively, fuzz scores, rate-limit by trust.

## 113.18 Mini Quiz

1. Why does incrementing a score column inside the vote request fail on viral posts, when total vote volume is modest?
2. Why should the vote API accept a direction rather than an increment?
3. Why can Reddit's hot score be stored in a column and indexed, when most time-aware ranking functions cannot?
4. Why does Reddit's home feed merge on read, while Twitter's timeline fans out on write?
5. How does a 41,000-comment post render in tens of milliseconds?
6. A comment has 1 upvote and 0 downvotes; another has 900 and 100. Which ranks higher under "best", and why?
7. Why should a vote judged manipulative still appear counted to the voter?

**Answers**

1. Because the limit is not total throughput but contention on a single row. Ten thousand votes per second spread across millions of items is trivial for a sharded database, but 900 per second on one post means 900 transactions per second all needing the same row lock, serialised one after another. Each waits for the one before it, latency climbs into seconds, and the waiting transactions hold connections, so the connection pool empties and unrelated writes stall too. Batching fixes it: partition vote deltas by item so one consumer owns each item's score, sum a second's worth in memory, and write once, turning 900 lock acquisitions into one.

2. Because "set my vote to up" is idempotent and "add one to the score" is not. A mobile client that times out and retries, a user who double-clicks, or a load balancer that replays a request would each double-count under increment semantics. With target-state semantics, the server upserts the user's row for that item and computes the delta from the previous direction: setting up when it is already up produces a delta of zero and publishes nothing. It also handles changes naturally, since switching from down to up produces a delta of plus one up and minus one down, and clearing a vote produces the inverse of whatever was there.

3. Because its time term depends on the post's creation time, not on the current time. The formula adds the post's age since a fixed epoch divided by 45,000 seconds, so newer posts start higher by a fixed amount forever, while older posts never lose points as time passes. Two posts' relative order therefore changes only when one of them receives votes, which means the value only needs recomputing when the aggregator applies a vote batch. A formula like score divided by a power of current age changes every post's value every second, so it cannot be stored meaningfully and every listing would need continuous recomputation.

4. Because the unit of subscription is different. On Twitter, each user follows an individual mix of accounts, so every home timeline is unique, and precomputing it at write time (for most authors) saves repeating the merge on every read. On Reddit, users subscribe to communities, of which there are far fewer than users, and each community's listing is shared by up to millions of subscribers. Precomputing those listings once serves everyone, and assembling a home feed is a cheap k-way merge of a few dozen short sorted lists. Precomputing tens of millions of personal feeds would duplicate the same community listings into every subscriber's feed for no benefit.

5. By never touching most of it. The comment tree's structure, each comment's sorted child ids, is stored as one compact record per post, around a megabyte for 41,000 comments and a single read. The server walks it depth-first in sorted order with a budget, say 200 comments and depth 10, and emits "load more" stubs wherever it stops. Only then does it fetch the 200 chosen comment bodies from the object cache in one batched multi-get, plus the viewer's votes on those items as an overlay. The other 40,800 comments cost nothing until a reader expands a branch, which triggers a separate request for just that branch.

6. The 900 and 100 comment. Its upvote ratio is 0.90, lower than the other's 1.00, but the Wilson score lower bound asks how confident we can be about the true upvote fraction given the evidence. One vote is almost no evidence, so the interval is wide and its lower bound is low, around 0.38 at the confidence level Reddit's code uses. A thousand votes is strong evidence, so the interval is narrow and its lower bound is close to 0.89. Sorting by net score would favour old comments that had time to accumulate votes, and sorting by ratio would let any single upvoted comment beat a well-established one; the lower bound handles both cases sensibly.

7. Because feedback is what lets an attacker improve. If discounted votes visibly failed to change the voter's arrow or the score, a bot operator could test which accounts, IP ranges, timings, and behaviours get detected, discard the burned ones, and refine the rest. Showing the vote as cast to its voter, while not counting it in the aggregate, and fuzzing displayed scores so the attacker cannot measure the effect, removes that signal. Recording the vote in the ledger with a `counted` flag also means the decision can be revised later in either direction, and the reconciler recomputes affected scores, so a mistaken judgement about a real user is correctable.

## 113.19 Hands-on Exercise

**Part 1: create a hot row.** Build a Spring Boot vote endpoint that runs `UPDATE posts SET ups = ups + 1` synchronously. Drive 1,000 votes per second at one post with a load tool and record p99 latency and connection pool usage. Add traffic to other posts and watch it stall.

**Part 2: batch it.** Change the endpoint to upsert into a `votes` table keyed by `(user_id, item_id)` and publish a delta to Kafka keyed by item. Write a batch consumer that applies one update per item per poll. Repeat Part 1's load and compare.

**Part 3: idempotency and reconciliation.** Retry 10 percent of vote requests and confirm scores do not change. Then kill the aggregator mid-batch so it replays, measure any over-count, and write a reconciler that recomputes scores from the ledger.

**Part 4: hot versus decay.** Implement Reddit's `hot` and a decaying formula such as `(score - 1) / (age_hours + 2)^1.8`. Simulate 100,000 posts and a day of votes. Count how many stored values each formula forces you to recompute per minute.

**Part 5: listings.** Maintain capped Redis sorted sets per community from the aggregator. Delete Redis mid-run and rebuild from the database index. Then build the home feed with a k-way merge across 50 communities and measure its latency.

**Part 6: comment trees.** Generate a post with 50,000 comments in a realistic depth distribution. Time a recursive CTE that loads and sorts the whole tree, then a precomputed tree record with a budgeted walk and a batched body fetch.

**Part 7: Wilson versus ratio.** Simulate comments with true upvote rates drawn from a distribution, and votes arriving over time. Rank by net score, by ratio, and by Wilson lower bound, and measure how often the top 10 contains the truly best comments at each point in time.

**Part 8: stampede.** Give a slow listing query a 10-second TTL and drive 5,000 concurrent readers. Count concurrent rebuilds at expiry. Add per-process coalescing, then a shared-cache lease, then stale-while-revalidate and jittered TTLs, and record the reduction at each step.

## 113.20 Further Reading

- The archived open-source Reddit codebase (`reddit-archive/reddit` on GitHub), especially the sorting functions and the listing and vote-processing code.
- Randall Munroe, "reddit's new comment sorting system" (Reddit blog, 2009), and Evan Miller, "How Not To Sort By Average Rating".
- Reddit Engineering, "View Counting at Reddit" (2017).
- Reddit Engineering, "How We Built r/place" (2017).
- Reddit Engineering, "You Broke Reddit: The Pi-Day Outage" (2023).
- Facebook's *Scaling Memcache at Facebook* (Nishtala et al., NSDI 2013), for leases and stampede protection at fleet scale.
- The `stale-while-revalidate` extension to HTTP `Cache-Control` (RFC 5861).
- Chapter 20 (Idempotency), Chapter 32 (CDN), Chapter 33 (Caching), Chapter 34 (Cache Invalidation, for stampedes), Chapter 35 (Redis, for sorted sets), Chapter 36 (Memcached), Chapter 42 (Sharding, for hot keys), Chapter 49 (Bloom Filters and probabilistic counting), Chapter 53 (Kafka), Chapter 62 (Rate Limiting), and Chapter 105 (News Feed, for the fan-out-on-write alternative).

---

**Next chapter: Chapter 114, Bluesky and Federated Social.** What changes when no single company owns the data: portable identities, user-owned repositories, relays that aggregate a network-wide firehose, and how feeds, moderation, and search are rebuilt when every one of them can be run by someone else.
