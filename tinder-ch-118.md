# Chapter 118: Tinder

## 118.1 Problem Statement

A dating app reaches 18 million daily active users. Its architecture is the one most teams would draw: a profiles table in PostgreSQL, one Elasticsearch cluster holding every profile with a `geo_point`, and a `swipes` table recording every left and right swipe.

**At 21:00 local time on a Sunday, deck generation p99 reaches 2.4 seconds.** Every deck request is a `geo_distance` query with age and gender filters, scored and sorted, against a single index of 60 million documents. The evening peak in one timezone lands on shards that also hold every other timezone's users, so the whole cluster runs hot for one city's evening.

**Seven percent of cards shown are people the user has already swiped on.** The query excludes previously swiped profiles with a `must_not` `terms` filter, capped at the most recent 1,000 ids because larger lists made the query slower still. Heavy users have swiped tens of thousands of times, and their old swipes reappear. Users notice immediately.

**Around 0.3 percent of mutual likes never become matches.** The swipe handler inserts the like, then checks whether the other person already liked back. When two people swipe right on each other within the same 50 milliseconds, each transaction checks before the other's insert is visible, both see no reciprocal like, and neither creates the match. At the app's volume that is several thousand lost matches a day, and each one is two users who both said yes.

**Peak swipe ingestion is 95,000 writes per second** into the `swipes` table with an index on `(target_id, swiper_id)` for the reciprocal check. A small number of very popular profiles receive a disproportionate share of right swipes, so the index pages for those targets become hot spots, and lock waits on them spill into the whole write path.

**Match notifications arrive up to four minutes late** because they are sent by a cron job that scans for new matches every few minutes.

**A dating app looks like a profile store with a search box. It is a personalised, geo-filtered recommendation system with a write-heavy event log behind it, a set-membership problem that grows without bound, and a distributed join (did they also like me?) that must produce each match exactly once.**

## 118.2 Why This Problem Exists

**Every query is personalised.** A news site can cache its front page; a dating deck depends on the viewer's location, their preferences, the candidate's preferences (which must also include the viewer), and everything the viewer has already seen. Almost nothing is shareable between two users' decks.

**The swipe log grows without bound.** Each active user adds dozens to hundreds of swipes a day, and every one of them is a permanent exclusion from that user's future decks. A filter expressed as "not in this list" gets slower every day the user stays.

**Matching is a join across two writes.** "A liked B" and "B liked A" are written by different users on different devices at arbitrary times. Detecting the moment both are true, once and only once, is a concurrency problem, and the naive insert-then-check has a race in it.

**Attention is extremely skewed.** A small fraction of profiles receive a large fraction of right swipes. Any storage partitioned by the person being swiped on inherits that skew as hot partitions.

**Load follows the sun.** Usage peaks in the evening in each timezone, so a geographically mixed cluster sees one region's peak as load on all of its shards.

**And the domain carries safety obligations.** Blocks must be absolute, distance must not reveal exact location, and fake or abusive accounts must be stopped at scale. These are correctness requirements, not features.

## 118.3 Real World Analogy

A matchmaker in a large city, with a filing system.

**Index cards in boxes by neighbourhood.** When a client asks to meet someone nearby, the matchmaker pulls the boxes for the client's neighbourhood and the adjacent ones, not every card in the city. **That is geosharding: the search starts with geography.** A busy neighbourhood gets its own box; three quiet villages share one, so every box is about the same size.

**Each client has a stamp card.** Every time the matchmaker shows someone's card, it is stamped on the client's sheet. Rather than reading the whole history of stamps, the matchmaker keeps a compact grid of punched holes: if the hole for a person is punched, skip them. Occasionally a hole for someone never shown is already punched by coincidence, and that person is skipped too. That is acceptable. **Showing someone twice is not.** That grid is a Bloom filter.

**Two clients, one envelope.** When client A says yes to client B, the matchmaker does not write it in A's file and then check B's file, because B might be saying yes in the next room at the same moment. Instead there is one envelope per pair, and both answers go into that same envelope, one at a time. **Whoever adds the second yes is the one who opens the envelope and announces the match.** The envelope is the single place where the race is resolved.

**The prepared stack.** Before a client arrives, the matchmaker prepares a stack of cards for them, so the evening does not start with a search. When the stack runs low, an assistant prepares more in the back room.

## 118.4 Simple Explanation

**Four flows carry nearly all the load:**

```
LOCATION + PROFILE   user updates where they are and who they want to see
                     -> the profile is (re)indexed in its geoshard

DECK (RECS)          "show me people near me who match my filters and
                     whose filters match me, that I have not seen"
                     candidate generation -> filtering -> ranking -> cached deck

SWIPE                left, right, or super like; ~100k writes/s at peak
                     -> record it, mark it seen, check for a mutual like

MATCH                both liked each other -> create the match EXACTLY ONCE
                     -> notify both in real time -> open a chat
```

**The hard parts, and what solves each:**

| Hard part | Naive approach | What works |
|---|---|---|
| Personalised geo query at scale | One global index, query per card | **Geosharded index, decks generated in batches and cached** |
| Never show a profile twice | `NOT IN (all swiped ids)` | **Per-user Bloom filter, plus a final check at serve time** |
| Mutual like detection | Insert, then check the other direction | **One record per pair, atomic update, unique match key** |
| Popular profiles | Partition likes by target | **Partition the pair record by pair id**, spreading the skew |
| Timely notification | Scan for new matches periodically | **Event on match creation, pushed over a live connection** |

**The rule that fixes the lost matches:**

```
NEVER DETECT A MUTUAL CONDITION BY READING TWO PLACES.

"Insert mine, then read theirs" races with "insert theirs, then read mine".
Put both halves of the condition in ONE record, update it atomically,
and let the update that completes the condition be the one that acts.
```

## 118.5 Technical Deep Dive

### 118.5.1 Requirements

**Functional requirements**

1. Users create a profile with photos, bio, and preferences (age range, distance, genders of interest).
2. The app reports the user's location when opened and periodically while in use.
3. A user receives a deck of nearby candidates who fit their preferences and whose preferences include them.
4. The user swipes left (pass), right (like), or super like on each candidate.
5. When two users like each other, both are notified of a match in real time.
6. Matched users can chat; either can unmatch, which ends the conversation for both.
7. Users can block and report; a blocked user never appears again and cannot message.
8. Optional premium features: see who liked you, rewind the last swipe, change location.

**Non-functional requirements**

| Property | Target | Why |
|---|---|---|
| Deck fetch | p99 under 200 ms | The first card after opening the app |
| Swipe acknowledgement | p99 under 100 ms | Users swipe several times a second |
| Re-shown profiles | Effectively zero | The most visible quality failure |
| Match detection | **Exactly once** for every mutual like | Section 118.1's lost matches; no duplicate matches either |
| Match notification | Under 2 s | The moment matters |
| Block enforcement | **Strong**: never shown, never delivered | Safety |
| Location privacy | Never expose exact position | Trilateration attacks are real |
| Availability | Deck and swipe degrade gracefully; never hard-fail | A blank deck loses the session |

**Out of scope:** the chat system itself (Chapter 103 covers it end to end), payments for subscriptions (Chapter 121), and the detailed machine learning behind ranking.

### 118.5.2 Back of the envelope

```
ASSUMPTIONS
  monthly active users                75,000,000
  daily active users                  25,000,000
  swipes per DAU per day              100
  right-swipe share                   ~30 percent
  deck size per fetch                 50 cards
  peak-to-average                     3x (evening, per timezone)

SWIPES (Chapter 76)
  25M x 100                           = 2.5 billion swipes/day
  / 86,400                            = ~29,000 /s average
  x 3                                 = ~90,000 /s peak
  likes                               = ~750 million/day

DECK FETCHES
  2.5B swipes / 50 per deck           = 50 million deck fetches/day
                                      = ~580 /s average, ~1,700 /s peak
  -> few requests, but each is an expensive personalised query
     returning ~50 to 200 candidates after filtering

SWIPE STORAGE (Chapter 77)
  per swipe: swiper 8 B + target 8 B + type 1 B + ts 8 B + overhead
                                      = ~50 B stored
  2.5B x 50 B                         = 125 GB/day, ~45 TB/year raw
  -> a log, not a relational table with secondary indexes on every row

SEEN-SET MEMORY (Chapter 78, Chapter 49)
  Bloom filter at 1% false positives  = ~9.6 bits per element
  a user with 20,000 swipes           = ~24 KB
  25M active users x average ~5,000   = ~6 KB each, ~150 GB total
  -> a sharded Redis cluster, not a single node

PROFILE INDEX
  75M profiles x ~1 KB indexed fields = ~75 GB
  -> geosharded so each query touches only nearby shards

PHOTO BANDWIDTH (Chapter 79)
  2.5B card views x first photo ~150 KB = ~375 TB/day egress
  -> CDN with aggressive caching and prefetch of the next cards (Chapter 32)
```

**Three conclusions.** Swipes are a high-volume append-only log and should be stored as one. Deck generation is low in request count but expensive per request, which makes it a candidate for precomputation and caching rather than per-card queries. And photos dominate bandwidth by orders of magnitude, so the CDN and image pipeline matter more to the bill than any database.

### 118.5.3 APIs

```http
GET /v2/recs?count=50
Authorization: Bearer <token>

200 OK
{"results": [
   {"user_id": "u_7731", "name": "Asha", "age": 29,
    "distance_km": 4,
    "photos": ["https://img.cdn.example/u_7731/p1_640.webp"],
    "deck_token": "d_19c2:0"}
 ],
 "next_refill_hint_s": 30}
```

**`distance_km` is rounded and computed from a coarsened position**, never exact (Section 118.5.10). **`deck_token` ties each swipe to the deck it came from**, which lets ranking learn from what was shown and lets the server reject swipes on profiles it never served (a common bot signal).

```http
POST /v2/swipes
Idempotency-Key: 0f9e4c1a-8b67-4bde-a1e1-2c03f3a9d6b4
{"swipes": [
   {"target_id": "u_7731", "action": "LIKE",  "deck_token": "d_19c2:0", "client_ts": 1764787200123},
   {"target_id": "u_1204", "action": "PASS",  "deck_token": "d_19c2:1", "client_ts": 1764787201480}
 ]}

200 OK
{"results": [
   {"target_id": "u_7731", "match": {"match_id": "m_0a91", "created": true}},
   {"target_id": "u_1204", "match": null}
 ]}
```

**Swipes are batched by the client** when the connection is poor, and the batch carries an idempotency key so a retry after a timeout is harmless (Chapter 20).

```
GET    /v2/matches?cursor=...          paginated, newest first
DELETE /v2/matches/{matchId}           unmatch (idempotent)
POST   /v2/blocks                      {"target_id": "..."}
PUT    /v2/me/location                 {"lat": .., "lng": ..}  rate limited
PUT    /v2/me/preferences              age range, distance, genders
WS     /v2/live                        match, message, and typing events pushed
```

### 118.5.4 Data model

**Profiles**, the source of truth, sharded by `user_id` in a document or relational store:

```sql
CREATE TABLE profiles (
    user_id          bigint PRIMARY KEY,
    birth_date       date        NOT NULL,
    gender           text        NOT NULL,
    interested_in    text[]      NOT NULL,
    age_min          smallint    NOT NULL,
    age_max          smallint    NOT NULL,
    max_distance_km  smallint    NOT NULL,
    lat              double precision,
    lng              double precision,
    geoshard_id      int,
    last_active_at   timestamptz NOT NULL,
    status           text        NOT NULL   -- ACTIVE, HIDDEN, BANNED
);
```

**The recommendation index** is a derived read model (Chapter 57): one search document per active profile, placed in the geoshard covering its location, rebuilt from profile change events.

**Swipes** as an append-only log in a wide-column store (Cassandra, ScyllaDB, or DynamoDB), partitioned by the swiper so "everything I have swiped" is one partition:

```
swipes_by_swiper
  PARTITION KEY  swiper_id
  CLUSTERING     target_id
  columns        action, created_at
```

**Pair state**, the record that resolves the mutual-like race, partitioned by the pair:

```
pair_likes
  PARTITION KEY  pair_id = (low_user_id, high_user_id)
  columns        low_likes_high (bool), high_likes_low (bool),
                 low_super (bool), high_super (bool), updated_at
```

**Matches**, one row per pair, with a per-user list for fast loading:

```sql
CREATE TABLE matches (
    low_user_id   bigint      NOT NULL,
    high_user_id  bigint      NOT NULL,
    match_id      uuid        NOT NULL,
    created_at    timestamptz NOT NULL,
    status        text        NOT NULL,     -- ACTIVE, UNMATCHED
    PRIMARY KEY (low_user_id, high_user_id) -- the exactly-once guarantee
);
-- user_matches (user_id, created_at desc, match_id, other_user_id)
-- written from the MatchCreated event, partitioned by user_id
```

**Seen sets** as Bloom filters in Redis, one key per user. **Blocks** in a small, strongly consistent table keyed by both directions, replicated into a fast lookup cache.

### 118.5.5 High level design

```
CLIENT --> API GATEWAY --+--> PROFILE SERVICE --> profiles DB --CDC--> Kafka: profile-changes
                         |                                                  |
                         |                                                  v
                         |                                       INDEXER --> GEOSHARDED SEARCH
                         |                                                  ^
                         +--> RECS SERVICE --> deck cache (Redis list) -----+ candidate generation
                         |        |--> seen filter (Redis Bloom)            + ranking service
                         |        +--> block cache
                         |
                         +--> SWIPE SERVICE --> pair_likes (atomic) --> matches (unique)
                         |        |                                        |
                         |        +--> Kafka: swipes --> swipes_by_swiper  +--> Kafka: match-created
                         |                          --> seen filter                    |
                         |                          --> ranking features               v
                         |                                              NOTIFICATION + LIVE GATEWAY
                         +--> CHAT SERVICE (Chapter 103), keyed by match_id
```

**Three services carry the core.** The recs service owns decks and never writes swipes. The swipe service owns the atomic pair update and match creation and does nothing else on its synchronous path. Everything else, the swipe log, the seen filter update, ranking features, notifications, flows from Kafka events, so a slow consumer never slows a swipe.

### 118.5.6 Deep dive: generating the deck

**Generating a deck is a funnel:** cheap filters over many candidates first, expensive scoring over few candidates last.

```
  geoshards covering my radius             ~ hundreds of thousands of profiles
        |  hard filters in the index: active, gender, age, their filters include me
        v
  candidates                               ~ several thousand
        |  exclude: seen (Bloom), blocked, already matched
        v
  eligible                                 ~ a thousand
        |  ranking model: likelihood of mutual interest, recency, distance, diversity
        v
  deck                                     ~ 100 to 200, cached; served 50 at a time
```

**Geosharding.** A single global index makes every query pay for the whole world. Partitioning by geography means a query in one city touches only the shards covering that city. **The shards must be balanced by load, not by area**, because a square kilometre of a capital holds more active users than a thousand square kilometres of countryside. Tinder has written about doing exactly this: dividing the map into S2 cells, grouping contiguous cells into geoshards so each holds a similar number of active users, and querying every geoshard a user's search radius overlaps.

```
  Geoshards sized by active users, not area:

  +-------------------------------+------+
  |                               |  G2  |
  |          G1 (rural,           +--+---+
  |          large area)          |G3|G4 |     dense city centre: many
  |                               +--+---+     small geoshards
  |                               |  G5  |
  +-------------------------------+------+

  A user near G3 with a 10 km radius queries G3, G4, G2, G5.
  A rural user with 50 km may query only G1.
```

**Mutual preference filtering** is the condition most implementations forget. Showing a 25-year-old to someone whose range is 25 to 35 is wasted if that 25-year-old's own range is 30 to 40, because their like can never be returned. Both directions go into the query:

```json
{
  "size": 2000,
  "query": {
    "bool": {
      "filter": [
        { "term":  { "status": "ACTIVE" } },
        { "terms": { "gender": ["woman"] } },
        { "term":  { "interested_in": "man" } },
        { "range": { "age": { "gte": 25, "lte": 35 } } },
        { "range": { "age_min": { "lte": 31 } } },
        { "range": { "age_max": { "gte": 31 } } },
        { "geo_distance": { "distance": "15km", "location": { "lat": 12.97, "lon": 77.59 } } },
        { "range": { "last_active_at": { "gte": "now-7d" } } }
      ]
    }
  },
  "_source": ["user_id", "location", "age", "rank_features"]
}
```

Every clause is in `filter` context, so it is cached and unscored, which is far cheaper than scoring (the ranking happens afterwards, in a separate service). The requester is a 31-year-old man here: the `age_min` and `age_max` clauses check that the candidate's preferences include him. **The candidate's distance preference** (do they want people this far away?) can be checked after retrieval, because it involves the pair's distance.

**Ranking** is a model scoring each eligible candidate for the probability of a mutual like and a conversation, not only the requester's interest. Tinder has said publicly that the Elo-style "desirability" score it once used is no longer part of its approach. **Ranking also shapes the market**: a ranker that shows the most-liked profiles to everyone concentrates attention further, overwhelms those users, and leaves most others unseen. Exposure caps and diversity are system requirements, not polish.

**Precompute and cache the deck.** The deck is generated once, stored as a Redis list, and served in pages as the user swipes. A refill is triggered asynchronously when fewer than about 30 cards remain, so the user never waits for generation after the first deck.

```java
@Service
public class RecsService {

    private static final int REFILL_THRESHOLD = 30;

    public List<Card> nextCards(long userId, int count) {
        String key = "deck:" + userId;
        List<String> ids = redis.opsForList().leftPop(key, count);

        if (ids == null || ids.isEmpty()) {
            // Cold start or expired deck: generate synchronously this once.
            ids = generator.generate(userId).stream().limit(count).toList();
        }
        if (redis.opsForList().size(key) < REFILL_THRESHOLD) {
            refillQueue.submit(userId);                 // async, deduplicated per user
        }

        // Final check at serve time. The deck may be minutes old: since it was
        // built the user may have swiped some of these on another device,
        // blocked someone, or a candidate may have been banned or gone hidden.
        Set<Long> blocked = blocks.blockedEitherWay(userId);
        return ids.stream()
                .map(Long::valueOf)
                .filter(id -> !seen.mightContain(userId, id))
                .filter(id -> !blocked.contains(id))
                .map(profiles::cardFor)
                .filter(Card::isActive)
                .toList();
    }
}
```

**The deck is a cache of a decision, so it can be stale.** That is acceptable for ranking and unacceptable for blocks, which is why the serve-time check exists.

### 118.5.7 Deep dive: never showing a profile twice

**The exclusion set is the user's entire swipe history**, and Section 118.1 showed that passing it into the search query fails at a few thousand ids. Three alternatives:

| Approach | Memory per heavy user (20,000 swipes) | False positives | False negatives | Notes |
|---|---|---|---|---|
| Exact set of ids in Redis | ~160 KB (8-byte ids) plus overhead | None | None | Exact; memory heavy at scale |
| **Bloom filter, 1% FP** | **~24 KB** | ~1 in 100 unseen skipped | **None** | Never re-shows; cheap |
| Swipe-log lookup per candidate | None in cache | None | None | Thousands of reads per deck |

**A Bloom filter (Chapter 49) has exactly the error profile this problem wants.** It can say "maybe seen" for a profile the user has not seen, which wastes one candidate out of a hundred. It never says "not seen" for a profile the user has seen, so nothing reappears. Wasting one percent of candidates is invisible; showing one percent of people again is Section 118.1's complaint.

```
# RedisBloom: reserve with expected size and error rate, then add and test.
BF.RESERVE seen:42 0.01 5000 EXPANSION 2
BF.MADD    seen:42 7731 1204 9921
BF.MEXISTS seen:42 7731 5555 1204
1) (integer) 1
2) (integer) 0
3) (integer) 1
```

**Sizing and growth.** A Bloom filter's false positive rate rises as it fills beyond its design capacity. `EXPANSION` makes RedisBloom stack a new, larger sub-filter when one fills, keeping the rate bounded for users who swipe far more than expected. **The swipe log is the source of truth**, so a lost or corrupted filter is rebuilt by replaying `swipes_by_swiper` for that user, which is one partition read.

**Updating the filter.** The swipe service adds the target to the filter synchronously along with the pair update, because the next deck page may be served a second later. The swipe log write can be asynchronous via Kafka; the filter update cannot be.

**Old swipes can be forgiven deliberately.** Some products let passed profiles reappear after months. That is a product decision implemented by rotating filters by time window (one filter per quarter, consult only the recent ones for passes, all of them for likes and blocks), not an accident of a capped `NOT IN`.

### 118.5.8 Deep dive: swipes and exactly-once match detection

**The race, precisely:**

```
time   A's request                          B's request
 t0    INSERT like (A -> B)
 t1                                         INSERT like (B -> A)
 t2    SELECT like (B -> A)?   not visible  (B's txn not committed)
 t3                                         SELECT like (A -> B)?  not visible
 t4    COMMIT: no match                     COMMIT: no match

Both likes exist. No match exists. Neither request will ever look again.
```

Under snapshot isolation each transaction reads a snapshot from before the other committed, so this is not a rare timing fluke; any two swipes that overlap in time lose the match. Raising the isolation level to serialisable would make one of them abort and retry, which is correct but expensive at 90,000 swipes per second.

**The fix is to put both halves of the condition in one record.** The pair `(min(A,B), max(A,B))` has one row. Each like updates its own flag on that row atomically and reads the other flag in the same operation. Concurrent updates to one row are serialised by the store, so whichever runs second sees both flags true.

```sql
-- One statement: insert or update this user's flag and return the
-- resulting state of both flags. The row lock on conflict serialises
-- concurrent likes on the same pair.
INSERT INTO pair_likes (low_id, high_id, low_likes_high, high_likes_low, updated_at)
VALUES (:low, :high, :lowLikes, :highLikes, now())
ON CONFLICT (low_id, high_id) DO UPDATE
   SET low_likes_high = pair_likes.low_likes_high OR EXCLUDED.low_likes_high,
       high_likes_low = pair_likes.high_likes_low OR EXCLUDED.high_likes_low,
       updated_at     = now()
RETURNING low_likes_high AND high_likes_low AS mutual;
```

**`mutual` can be true for more than one request,** for example a retry of the second like, or a super like arriving after a like. So the match itself is created with a unique key, and only the request whose insert succeeds publishes the event:

```java
@Service
public class SwipeService {

    @Transactional
    public SwipeResult like(long swiperId, long targetId, boolean superLike) {
        if (blocks.blockedEitherWay(swiperId, targetId)) {
            return SwipeResult.noMatch();                    // silently ignore
        }
        long low  = Math.min(swiperId, targetId);
        long high = Math.max(swiperId, targetId);
        boolean swiperIsLow = swiperId == low;

        boolean mutual = pairLikes.upsertAndCheck(low, high,
                swiperIsLow,  /* low likes high  */
                !swiperIsLow  /* high likes low  */);

        if (!mutual) {
            return SwipeResult.noMatch();
        }

        // Exactly once: the primary key (low, high) admits one row. A retry,
        // or the other user's concurrent request, inserts nothing.
        UUID matchId = UUID.randomUUID();
        int inserted = jdbc.update("""
            INSERT INTO matches (low_user_id, high_user_id, match_id, created_at, status)
            VALUES (?, ?, ?, now(), 'ACTIVE')
            ON CONFLICT (low_user_id, high_user_id) DO NOTHING
            """, low, high, matchId);

        if (inserted == 1) {
            // Same transaction: the outbox row commits with the match.
            outbox.append("match-created", new MatchCreated(matchId, low, high));
            return SwipeResult.newMatch(matchId);
        }
        return SwipeResult.existingMatch(matches.idFor(low, high));
    }
}
```

**In a wide-column store** the same logic uses the store's conditional writes: a DynamoDB `UpdateItem` with `ReturnValues=ALL_NEW` on the pair item, then a `PutItem` with `attribute_not_exists(pk)` for the match. In Cassandra, a lightweight transaction (`IF NOT EXISTS`) on the match row provides the exactly-once creation, and since LWTs cost a Paxos round, they are used only for the rare mutual case, not for every swipe.

**Why partition by pair rather than by target.** If likes were stored only by the person being liked, a very popular profile's partition would receive a large share of all right swipes, and every one of those writes and reciprocal checks would contend on it. Partitioning by pair id hashes each like to a different partition, so the popular profile's likes spread across the whole cluster. "Who liked me" (a premium feature) is a separate, asynchronously maintained view partitioned by target, where the skew affects only a read model that can be paginated and lag by seconds.

**Passes are cheap.** A left swipe needs only the seen filter update and an asynchronous log write; it touches `pair_likes` not at all, which removes roughly 70 percent of swipes from the contended path.

**Swipe ingestion at 90,000 per second.** The synchronous path is: authenticate, rate-limit (bots swipe right on everyone, Chapter 62), update the seen filter, and for likes only, the pair upsert. Everything else (the full swipe log, ranking features, analytics, the "who liked me" view) is produced to a Kafka topic keyed by swiper id and consumed asynchronously.

### 118.5.9 Deep dive: match notification and chat

**A match must reach both users within seconds,** and Section 118.1's cron scan made that impossible. The outbox relay publishes `match-created` to Kafka (Chapter 56); a notification consumer sends it to each user's live connection if they have one, and as a mobile push otherwise (Chapter 122 for the notification service).

```
match-created --> notification consumer --+--> live gateway: user online? push over WebSocket
                                          +--> otherwise APNs / FCM push
                                          +--> user_matches view (both users' lists)
                                          +--> chat service: create conversation m_0a91
```

**The swiper who completed the match learns synchronously** from the swipe response (the "It's a match" screen), and the other user learns from the push. Both paths can deliver to the same device, so the client deduplicates by `match_id`.

**Chat** is Chapter 103's design with one difference: a conversation exists only between matched users, so the chat service checks the match's status (and the block table) before accepting a message. **Unmatch is a state change on the match row**, propagated as an event that hides the conversation for both users and removes it from both match lists; messages are retained for safety investigations according to policy, not deleted immediately.

### 118.5.10 Location, privacy, and safety

**Location updates move a profile between geoshards.** The profile service records the new coordinates and geoshard id, and the indexer deletes the document from the old shard and indexes it in the new one. Updates are rate-limited and coalesced: a user walking around the block does not need reindexing every few seconds, so updates within a few hundred metres of the indexed position are skipped.

**Never expose exact distance.** If an API returns precise distance, an attacker can query from three spoofed positions and trilaterate a user's location to within metres. Security researchers have publicly demonstrated this class of attack against dating apps. The defences are to round displayed distance to whole kilometres or miles, compute it from a coarsened position (for example the centre of a small cell, rather than the true point), and rate-limit and detect rapid location changes.

**Blocks are strongly consistent.** A block writes to the block table synchronously, invalidates both users' cached decks, and is enforced at three points: candidate filtering, serve-time deck filtering, and the chat service. **Eventual consistency is acceptable for rankings and unacceptable for blocks**, which is why the block check is never only in the asynchronous index.

**Abuse at scale.** New photos pass through an asynchronous moderation pipeline (classifiers, then human review for uncertain cases) before the profile is indexed. Swipe-rate limits and behavioural signals catch bots that like everyone. Reports feed a review queue and can hide a profile from all decks within seconds by flipping its status, which the serve-time check honours even before the index is updated.

### 118.5.11 Scaling

**Geoshards by load, rebalanced over time.** As cities grow, geoshards are split; as usage falls, merged. Because the recommendation index is a derived read model, a reshard can be done by building the new layout from the profile change stream and switching reads over, rather than migrating in place.

**Follow the sun.** Each geoshard's load peaks in its own evening. Placing geoshards in the cloud region nearest their users keeps latency low and lets each region scale for its own peak, rather than one cluster provisioning for the sum of every timezone's peak.

**Decks absorb read load.** One generation serves 100 to 200 swipes, so the expensive query runs about once per 150 user actions. Refills are deduplicated per user and scheduled with jitter so a push campaign that opens the app for millions at once does not stampede the search tier (Chapter 33's thundering herd).

**Swipe throughput** scales with the partitioned stores and Kafka partitions; neither the pair table nor the swipe log has any global hot spot once partitioned by pair and by swiper respectively.

**Photos** are resized into a few fixed variants at upload, stored in object storage, and served from a CDN; the client prefetches the next few cards' first photos while the user looks at the current one, so the next swipe feels instant.

### 118.5.12 Failure handling

| Failure | Effect | Handling |
|---|---|---|
| Search tier slow or down | No new decks | Serve remaining cached deck; fall back to a simpler query (distance and recency only) on a smaller replica |
| Ranking service down | Candidates unranked | Serve candidates ordered by recency and distance; degrade, do not fail |
| Bloom filter node lost | Seen sets missing | Rebuild per user from the swipe log on next deck request; meanwhile check the swipe log directly for that user |
| Pair-likes store unavailable | Likes cannot be evaluated | Accept the swipe into a durable queue, acknowledge, evaluate later; the match is created a little late, never lost |
| Kafka lag | Swipe log, notifications delayed | Synchronous path unaffected; notifications late; alert on lag |
| Duplicate swipe batch | Retried after timeout | Idempotency key on the batch; pair upsert and match insert are idempotent anyway |
| Live gateway restart | Users lose live connection | Reconnect with jitter; missed match events fetched via `GET /matches` since a cursor |
| Region outage | Users in that region cannot swipe | Fail over geoshards to another region; decks regenerate from the replicated index |

**The guiding rule: a user should never see a blank screen.** A slightly worse deck from a fallback query is far better than an error, because a dating session that fails to load is a session that does not happen.

## 118.6 Architecture Diagram

```mermaid
graph TB
    C[Mobile client] --> GW[API gateway<br/>auth, rate limits]
    C <-->|WebSocket| LG[Live gateway]

    GW --> PS[Profile service]
    PS --> PDB[(Profiles DB<br/>sharded by user)]
    PDB -->|CDC| KP[[Kafka: profile-changes]]
    KP --> IDX[Indexer]
    IDX --> GS[(Geosharded search index<br/>shards balanced by active users)]

    GW --> RS[Recs service]
    RS --> DC[(Deck cache<br/>Redis lists)]
    RS --> GS
    RS --> RK[Ranking service]
    RS --> BF[(Seen sets<br/>Redis Bloom filters)]
    RS --> BL[(Blocks<br/>strongly consistent)]

    GW --> SS[Swipe service]
    SS --> BF
    SS --> PL[(Pair likes<br/>partitioned by pair id)]
    SS --> MT[(Matches<br/>unique low, high)]
    SS --> KS[[Kafka: swipes]]
    MT -->|outbox| KM[[Kafka: match-created]]

    KS --> SL[(Swipe log<br/>partitioned by swiper)]
    KS --> FE[Ranking features]
    KS --> WL[Who liked me view]
    KM --> NS[Notification service]
    NS --> LG
    NS --> PUSH[APNs / FCM]
    KM --> CH[Chat service<br/>Chapter 103]

    C -->|photos| CDN[CDN] --> OBJ[(Object storage)]
```

```
                         +-------------------- CDN <-- object storage (photos)
                         |
 CLIENT --REST--> API GATEWAY (auth, swipe rate limits)
   ^ \                |            |                         |
   |  \               v            v                         v
   |   \        PROFILE SVC    RECS SVC                   SWIPE SVC
   |    \           |           |  |  |  \                  |   |   \
   |     \          v           |  |  |   +-> ranking        |   |    +--> Kafka swipes --> swipe log (by swiper)
   |      \    profiles DB      |  |  +-> blocks (strong)     |   |                     --> ranking features
   |       \        | CDC       |  +-> seen Bloom <-----------+   |                     --> who-liked-me view
   |        \       v           v                                 v
   |         \   Kafka -->  INDEXER --> GEOSHARDED INDEX     PAIR LIKES (by pair id, atomic upsert)
   |          \                         ^      |                  |
   |           \              deck cache (Redis lists)            v  mutual?
   |            \                                            MATCHES (PK low,high: exactly once)
   |             \                                                |  outbox
   |              +--WebSocket-- LIVE GATEWAY <-- NOTIFY <-- Kafka match-created --> chat (Ch 103)
   |                                                 \
   +--------------------------------------------------+--> APNs / FCM when offline
```

## 118.7 Request Flow

```mermaid
sequenceDiagram
    participant A as User A
    participant B as User B
    participant S as Swipe service
    participant F as Seen filter
    participant P as Pair likes
    participant M as Matches
    participant K as Kafka
    participant N as Notifications

    Note over A,B: both swipe right on each other within 50 ms
    A->>S: LIKE B (key kA)
    B->>S: LIKE A (key kB)
    S->>F: add B to seen(A)
    S->>F: add A to seen(B)
    S->>P: upsert pair (A,B) set A-likes-B
    P-->>S: mutual = false (row locked, A first)
    S-->>A: no match yet
    S->>P: upsert pair (A,B) set B-likes-A
    P-->>S: mutual = true (sees A's flag after A commits)
    S->>M: INSERT match (A,B) ON CONFLICT DO NOTHING
    M-->>S: 1 row inserted
    S->>K: outbox: match-created m_0a91
    S-->>B: It's a match, m_0a91
    K->>N: match-created
    N->>A: push over WebSocket: match with B
    N->>B: push (deduplicated by match_id on device)
    Note over B,S: B's request times out on the client and retries with key kB
    B->>S: LIKE A (key kB)
    S->>P: upsert, mutual = true
    S->>M: INSERT match ON CONFLICT DO NOTHING
    M-->>S: 0 rows
    S-->>B: existing match m_0a91, no new event
```

1. **Both likes land on the same pair row**, and the store serialises the two updates, so the second one necessarily sees the first.
2. **The update that completes the pair attempts the match insert**, and the primary key admits exactly one row.
3. **The match event leaves through the outbox**, so it is published if and only if the match committed.
4. **Notifications are pushed within seconds**, live if connected, through mobile push otherwise.
5. **A retry finds the existing match** and produces no second event or notification.

## 118.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Geoshard map | Assigns map cells to index shards | Shards sized by area, so city shards overload | Size by active users; split and merge over time |
| Indexer | Builds search documents from profile changes | Index lags; moved users in old shard | CDC with ordering per user; delete-then-insert on shard change |
| Candidate query | Hard filters in the index | One-directional preferences waste likes | Filter both users' preferences |
| Ranking service | Orders eligible candidates | Concentrates attention on few profiles | Exposure caps and diversity constraints |
| Deck cache | Precomputed cards per user | Stale blocks or bans served | Serve-time check against blocks, seen set, status |
| Refill worker | Regenerates decks asynchronously | Stampede after a push campaign | Per-user dedup and jittered scheduling |
| Seen filter | Bloom filter of swiped ids | Over-full filter, rising false positives | Expansion or rotation; rebuild from swipe log |
| Pair likes | Atomic store of both directions | Insert-then-check race | One row per pair, atomic upsert returning both flags |
| Matches table | Exactly-once match record | Duplicate matches from retries | Primary key on (low, high), insert-if-absent |
| Outbox relay | Publishes match events | Event without match, or match without event | Outbox in the same transaction (Chapter 56) |
| Live gateway | Pushes match and message events | Missed events while disconnected | Cursor-based catch-up on reconnect |
| Block service | Enforces blocks everywhere | Eventually consistent block lets a message through | Synchronous write; checked at deck, serve, and chat |
| Location service | Updates coordinates and geoshard | Precise distance leaks location | Coarsened position, rounded distance, rate limits |

## 118.9 Production Example

**Geosharded recommendations.** Tinder's engineering blog describes moving from a single recommendation index to geosharding: the map is divided into S2 cells, contiguous cells are grouped into geoshards balanced by user activity rather than area, and a user's query is sent to every geoshard its search radius overlaps. The posts also discuss keeping the index consistent as users move between shards. This is Section 118.5.6's design, and it was motivated by the same failure as Section 118.1: one large index paying the cost of the whole world for every local query.

**Matching algorithms.** Tinder has written that the Elo-based desirability score it was once known for is no longer used, and that recommendations take into account factors such as activity and proximity. Hinge has publicly described its "Most Compatible" feature as based on the Gale-Shapley stable matching algorithm, a reminder that a dating recommender is a two-sided matching problem, not a one-sided search.

**Gateway and platform.** Tinder has published posts on building its own API gateway (TAG) to give many backend teams consistent routing, authentication, and rate limiting, and on migrating its infrastructure to Kubernetes. Both are Section 118.6's edge layer at production scale.

**Real-time delivery.** Tinder has described replacing client polling with a persistent WebSocket connection for pushing updates such as matches and messages to the app. That is the change from Section 118.1's cron scan to Section 118.5.9's event-driven push.

**Bloom filters for seen sets.** Recommender systems that must avoid re-showing items commonly use Bloom filters for this purpose; Medium, for example, has written about using them to avoid recommending posts a reader has already seen. The error profile (false positives only) is the reason, exactly as in Section 118.5.7.

## 118.10 Advantages

- **Geosharding makes every query local,** so cost scales with the neighbourhood, not the world.
- **Balanced shards by active users** prevent dense cities from becoming hot spots.
- **Precomputed decks** run the expensive query once per hundred-plus swipes.
- **Bloom filters guarantee no re-shown profiles** in a few kilobytes per user.
- **One record per pair** makes mutual detection correct without serialisable isolation.
- **A unique match key** makes match creation exactly once, regardless of retries.
- **Partitioning likes by pair** spreads the attention skew across the cluster.
- **Event-driven notification** delivers matches in seconds and keeps the swipe path short.
- **Graceful degradation** keeps a deck on screen through most component failures.

## 118.11 Limitations

- **Decks are stale by design,** so serve-time checks are mandatory for safety-critical exclusions.
- **Bloom filters waste a small share of candidates** and cannot remove an item without rebuilding.
- **Geoshard boundaries mean fan-out** for users near edges or with large radii.
- **Resharding is operational work** as populations shift.
- **"Who liked me" partitions by target** and inherits the skew, mitigated only because it is an asynchronous read model.
- **Ranking shapes behaviour,** so its failures are product failures that metrics may not reveal quickly.
- **Location data creates privacy obligations** that constrain API design.
- **Moderation pipelines add delay** between sign-up and appearing in decks.

## 118.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Geosharded index | Local queries, regional scaling | Boundary fan-out, resharding work | Every query pays for the whole world |
| Precomputed decks | One expensive query per many swipes | Staleness; serve-time checks needed | Query load multiplied by swipes per deck |
| Bloom filter seen set | Tiny memory, never re-shows | ~1% of candidates skipped | Exact sets (memory) or capped lists (re-shows) |
| Pair-partitioned likes | Correct mutual check, skew spread | "Who liked me" needs a separate view | Insert-then-check race or hot partitions |
| Unique match key | Exactly-once matches | One conditional insert per mutual like | Duplicate matches from retries |
| Async swipe log | Short synchronous path | Log lags by seconds | Every swipe waits on several writes |
| Strong block enforcement | Safety guarantee | Synchronous writes and extra checks | A blocked user reappears or messages |
| Ranking with exposure caps | Healthier two-sided market | Lower short-term engagement for some | Attention concentrates on a few profiles |
| Coarsened distance | Location privacy | Less precise distance display | Trilateration of users |

The trade at the centre: **approximate and cached for discovery, exact and synchronous for commitments.** Which profiles appear, in what order, can be minutes old and probabilistically filtered. Whether two people matched, and whether one has blocked the other, must be exact the moment it is asked.

## 118.13 Common Mistakes

- **One global search index** for a workload that is inherently local.
- **Geoshards sized by area** rather than by active users.
- **Filtering only the viewer's preferences,** wasting likes that can never be returned.
- **Passing the swipe history into the query** as a `NOT IN` list.
- **Capping the exclusion list,** so old swipes reappear.
- **Insert-then-check for mutual likes,** losing matches under concurrency.
- **No unique constraint on matches,** so retries create duplicates.
- **Partitioning likes by target,** creating hot partitions on popular profiles.
- **Trusting a cached deck for blocks and bans.**
- **Returning exact distances** or allowing unlimited location changes.
- **Polling or cron jobs for match notification.**
- **Generating decks synchronously on every request,** or refilling without deduplication.
- **Failing the deck request** instead of degrading to a simpler query.

## 118.14 Interview Questions

1. Estimate swipe volume, deck fetch rate, and the memory needed to track what each user has seen.
2. How would you shard the profile index, and how do you handle users near shard boundaries?
3. Why filter on the candidate's preferences as well as the viewer's?
4. How do you guarantee a user never sees the same profile twice? Why is a Bloom filter suitable, and what does it cost?
5. Two users like each other at the same instant. Show the race in the naive design and fix it.
6. How do you make match creation exactly once in the presence of retries?
7. A few profiles receive a very large share of likes. How does your storage design cope?
8. How are matches delivered to both users in real time?
9. How do you enforce blocks given that decks are cached?
10. How do you prevent an attacker from locating a user through the distance field?
11. The search tier is down. What does a user see?

## 118.15 Production Best Practices

- **Geoshard the recommendation index by load,** and query every shard the search radius overlaps.
- **Filter both directions of preference** in the candidate query.
- **Put hard filters in filter context** and rank in a separate service.
- **Precompute decks, refill asynchronously,** and deduplicate refills per user.
- **Check blocks, bans, and the seen set at serve time.**
- **Use a Bloom filter per user for the seen set,** with expansion or rotation, rebuildable from the swipe log.
- **Store likes per pair** and detect mutuality with one atomic operation.
- **Create matches with a unique key** and publish through an outbox.
- **Keep passes off the contended path.**
- **Push matches over a live connection,** with cursor-based catch-up.
- **Coarsen and round distance;** rate-limit location changes.
- **Apply exposure caps** so ranking does not concentrate attention.
- **Degrade to simpler queries** rather than return an empty deck.
- **Rate-limit swipes** and detect accounts that like everyone.

## 118.16 Summary

A dating app's core looks like a search over nearby profiles plus a table of swipes, and Section 118.1 shows how that breaks: one global index made every local query pay for the world and ran hot through each timezone's evening, a capped exclusion list let thousands of old swipes reappear, insert-then-check mutual detection lost several thousand matches a day to a race, popular profiles turned the swipe index into a hot spot, and a periodic scan delayed match notifications by minutes.

**Discovery is a funnel built for locality.** Geosharding divides the map into cells grouped by active users rather than area, so a query touches only the shards its radius overlaps and each region scales for its own evening peak. Hard filters, including the candidate's own preferences, run in the index's cheap filter context; ranking runs afterwards on a much smaller set and is responsible for the health of a two-sided market, not only for engagement. Because a deck serves a hundred or more swipes, it is generated once, cached, refilled asynchronously, and checked again at serve time for anything safety-critical that may have changed since.

**Never showing a profile twice is a set-membership problem** over a history that grows without bound, and a Bloom filter has exactly the right error profile: it occasionally skips a profile the user has not seen, which is invisible, and never fails to skip one they have, which is the property users judge the product by. The swipe log remains the source of truth, so a filter can always be rebuilt.

**Matching is a distributed join that must happen exactly once.** Reading two places to detect a condition that two concurrent writers create is a race under any snapshot-isolated store. Putting both halves of the condition in one record per pair, updated atomically, guarantees that the second like sees the first, and a unique key on the match makes its creation exactly once regardless of retries. Partitioning those records by pair rather than by target also spreads the extreme skew of attention across the cluster. The match leaves through an outbox and reaches both users in seconds over a live connection, while blocks and location privacy are enforced as correctness requirements rather than features.

## 118.17 Quick Revision Notes

- **Four flows:** location/profile, deck, swipe, match.
- **Estimate:** ~2.5B swipes/day, **~90k/s peak**; decks ~1.7k/s peak but expensive; **photos dominate bandwidth**.
- **Geoshard by active users,** not area; query all shards the radius overlaps.
- **Filter both directions** of preference; rank separately.
- **Precompute decks;** async refill; **serve-time check** for blocks, bans, seen.
- **Seen set = Bloom filter:** false positives only, **never re-shows**; ~9.6 bits per item at 1%; rebuild from swipe log.
- **Never detect a mutual condition by reading two places.**
- **One row per pair,** atomic upsert returning both flags.
- **Unique (low, high) match key** = exactly-once match; publish via **outbox**.
- **Partition likes by pair,** not target, to spread popularity skew.
- **Passes skip the pair store.**
- **Matches pushed live;** cursor catch-up after reconnect.
- **Blocks strongly consistent;** distance **coarsened and rounded**.
- **Degrade, never blank.**

## 118.18 Mini Quiz

1. Why are geoshards sized by active users instead of by area?
2. Why does the candidate query check the candidate's age range as well as the viewer's?
3. A Bloom filter for a user's seen set returns "maybe present" for a profile the user never saw. What happens, and why is that acceptable?
4. Explain why insert-then-check loses matches even when both inserts succeed.
5. Both users' requests reach the pair upsert and both return `mutual = true` (one is a retry). Why is there still exactly one match?
6. Why partition likes by pair id rather than by the person being liked?
7. A user blocks someone who is already in their cached deck. How is the blocked profile kept off screen?

**Answers**

1. Because query cost and load depend on how many active profiles a shard holds and how many users query it, not on how much land it covers. A shard covering a fixed area of a capital city would hold orders of magnitude more users than the same area of countryside, so it would be both the largest index and the most queried, and it would peak during that city's evening while rural shards sat idle. Grouping map cells so each geoshard holds a similar number of active users gives every shard similar index size and query load, which makes capacity planning per shard meaningful. The cost is that dense areas have many small shards, so a user with a large radius in a city may fan out to several shards, which is acceptable because each of those queries is small.

2. Because a like can only become a match if the candidate could like the viewer back, and the candidate's preferences decide that. Showing a 31-year-old a candidate whose own age range is 22 to 28 wastes a card, wastes the viewer's like, and creates a one-sided pool where some users see many people who will never see them. Including the candidate's `age_min`, `age_max`, and `interested_in` as filters in the index query removes those candidates before ranking, which both improves match rates and reduces the work done downstream. The candidate's maximum distance preference depends on the pair's distance, so it is checked after retrieval, but it is still checked.

3. The profile is skipped, even though the user has never seen it. That is a false positive, and at a 1 percent design rate it removes about one eligible candidate in a hundred from the deck, which the user cannot perceive because there are many other candidates. The alternative error, a false negative, would mean showing someone the user already swiped on, which users notice instantly and which Section 118.1 identified as the most visible quality failure. A Bloom filter never produces false negatives, so it gives the guarantee users care about at roughly a tenth of the memory of storing the ids exactly. The cost is that items cannot be removed individually, so features like forgetting old passes are implemented by rotating filters over time windows.

4. Because each transaction reads a snapshot that does not include the other's uncommitted insert. User A's transaction inserts A likes B and then reads for B likes A, while user B's transaction does the mirror image; if the two overlap, each read happens before the other's commit, so each sees no reciprocal like and commits without a match. Both inserts succeed, so the data contains a mutual like, but the match is created only at swipe time and neither request will ever check again. Serialisable isolation would abort one of them, which is correct but costly at tens of thousands of swipes per second. The structural fix is to make the condition live in a single row so the store's row-level serialisation does the work.

5. Because creating the match is a separate, idempotent step with a uniqueness guarantee. The pair upsert can legitimately report mutual for more than one request: the like that completed the pair, a retry of it after a client timeout, or a later super like on an existing match. Each of those attempts an insert into the matches table with primary key `(low_user_id, high_user_id)` and `ON CONFLICT DO NOTHING`, and the database admits exactly one row. Only the request that inserted the row writes the outbox event, so exactly one `match-created` event and one set of notifications are produced, while the others return the existing match id to their client.

6. Because the distribution of likes received is extremely skewed, and partitioning by target turns that skew into hot partitions. If every like for a very popular profile lands on that profile's partition, the partition handles a disproportionate share of the cluster's writes and reciprocal checks and becomes the bottleneck for everyone who swipes on that person. Partitioning by the pair hashes each (liker, target) combination to a different partition, so a popular profile's likes are spread across the whole cluster and no partition is special. The mutual check also becomes a single-row operation, which is what makes it correct. The feature that does need likes grouped by target, "who liked me", is served from an asynchronous view where skew affects only pagination of a read model.

7. By checking blocks at serve time, not only at deck generation. The block is written synchronously to the block store and triggers invalidation of both users' cached decks, but invalidation is asynchronous and the client may already hold a page of cards. So the recs service filters every page it serves against the block set for both directions, the client receives a block event that removes the card locally, and the chat and swipe services also check blocks so that a stale card cannot produce a match or a message. Blocks are a safety guarantee, which is why they are enforced at every point a stale cache could otherwise leak through.

## 118.19 Hands-on Exercise

**Part 1: one index versus geoshards.** Load 2 million synthetic profiles with a skewed density (a few dense cities, sparse countryside) into one Elasticsearch index. Measure query latency for city users. Split into geoshards balanced by user count and measure again, including users near shard boundaries.

**Part 2: mutual preferences.** Run the candidate query with only the viewer's filters and count candidates whose own preferences exclude the viewer. Add the reverse filters and measure the change in candidate count.

**Part 3: re-shown profiles.** Implement exclusion with a capped `must_not` list of 1,000 ids, simulate a user with 20,000 swipes, and count re-shown profiles. Replace it with a RedisBloom filter and confirm zero re-shows. Measure the false positive rate against the design rate as the filter grows past its reserved capacity, with and without `EXPANSION`.

**Part 4: reproduce the lost match.** Implement insert-then-check in PostgreSQL under the default isolation level. Fire 10,000 pairs of simultaneous mutual likes and count matches created. Replace it with Section 118.5.8's pair upsert and unique match insert and confirm exactly 10,000 matches.

**Part 5: retries.** Send each like three times with random delays. Confirm one match row and one `match-created` outbox event per pair.

**Part 6: hot targets.** Generate likes following a Zipf distribution over targets. Store them partitioned by target and then by pair id in a Cassandra or DynamoDB local instance, and compare the maximum partition write rate.

**Part 7: blocks and stale decks.** Cache a deck, block a profile in it, and serve the next page. Confirm the serve-time check removes it, then remove the check and confirm it leaks.

**Part 8: trilateration.** Expose exact distance from an endpoint and locate a test user from three positions. Then coarsen the position to a cell centre and round the distance, and measure how far the estimate is from the true position.

## 118.20 Further Reading

- Tinder Engineering, "Geosharded Recommendations" (Parts 1 to 3), for S2-based geoshards balanced by load and consistency across shard moves.
- Tinder Engineering, "Powering Tinder: The Method Behind Our Matching", for the public statement on moving beyond Elo.
- Tinder Engineering posts on TAG, the Tinder API Gateway, and on the migration to Kubernetes.
- Hinge's public description of its Most Compatible feature and the Gale-Shapley stable marriage algorithm, and D. Gale and L. S. Shapley, "College Admissions and the Stability of Marriage" (1962).
- Burton Bloom, "Space/Time Trade-offs in Hash Coding with Allowable Errors" (1970), and the RedisBloom documentation for `BF.RESERVE` and scalable filters.
- The Elasticsearch documentation on filter context and `geo_distance` queries.
- Google's S2 Geometry library documentation.
- *Designing Data-Intensive Applications*, Martin Kleppmann, chapter 7, on write skew and phantoms, the anomaly class behind Section 118.5.8's race.
- Chapters in this book: 20 (Idempotency), 33 (Caching), 42 (Sharding), 49 (Bloom Filters), 53 (Kafka), 56 (Event Driven Architecture and the outbox), 57 (CQRS), 62 (Rate Limiting), 73 (WebSockets), 103 (WhatsApp, for the chat system), 116 (Airbnb, for geo search), 117 (Uber, for geospatial indexing), 120 (Search Engine), and 122 (Notification Service).

---

**Next chapter: Chapter 119, Amazon E-commerce.** A product page assembled from dozens of services, a cart that must always accept a write, inventory that must not oversell when a million people want the same item at 10:00, and a checkout that crosses inventory, payment, and fulfilment without a shared transaction.
