# Chapter 137: One Hundred FAANG-style Interview Questions

This chapter is the interview room. Its hundred questions come in two kinds, because a large-company system design interview has two kinds of moment. **Questions 1 to 40 are full prompts,** the "design X" that opens the round, each followed by a condensed answer outline in the order Part 4's framework uses: clarify, estimate, API, data, high-level design, deep dives, failure and trade-offs, then the probes that particular prompt tends to attract. The outlines are deliberately compressed; the full designs are in the case-study chapters cited under each. **Questions 41 to 100 are probes,** the follow-ups an interviewer uses after your first diagram to find where your understanding ends ("what happens if this dies?", "why not just use a cache?", "your estimate is ten times off, does anything change?"), each with what the interviewer is testing and what a strong answer contains. Probes are where the round is decided: most candidates can draw boxes for a URL shortener, and far fewer can defend a choice under three successive "why?" questions. Use the chapter actively. For a prompt, set a 45-minute timer, produce your own design on paper, and only then compare it with the outline. For a probe, answer aloud in under two minutes before reading. Chapter 136 holds the deeper reasoning behind many of these answers, and Chapters 97 to 101 hold the method.

## 137.1 How These Rounds Are Scored

Interviewers at large companies typically score against a rubric with a handful of dimensions. The wording varies by company; the substance is consistent.

| Dimension | What a strong signal looks like | What a weak signal looks like |
|---|---|---|
| **Problem exploration** | Asks the questions that change the design (scale, read/write mix, consistency, latency), then states assumptions and moves on | Starts drawing immediately, or asks twenty questions and never commits |
| **Estimation** | Rough numbers that drive decisions ("120k reads per second means a cache tier, not a bigger database") | Precise arithmetic that changes nothing, or no numbers at all |
| **High-level design** | A simple end-to-end design that works, then refined | A diagram of every technology the candidate knows |
| **Deep dive** | Picks the genuinely hard part and goes deep: data model, partitioning, concurrency, failure | Stays at box level everywhere |
| **Trade-offs** | Names alternatives and why each was rejected, with costs | Presents one option as obviously correct |
| **Failure handling** | Walks through component failures, retries, idempotency, degradation | "We add replicas" for every failure |
| **Communication** | Drives the conversation, checks in, adapts to hints | Monologues, or waits to be led |

The shape of a 45-minute round, which every outline below follows:

```mermaid
flowchart LR
    A[Clarify and scope<br/>5 min] --> B[Estimate<br/>3 to 5 min]
    B --> C[API and data model<br/>5 to 8 min]
    C --> D[High-level design<br/>8 to 10 min]
    D --> E[Deep dives<br/>10 to 15 min]
    E --> F[Failure, trade-offs,<br/>evolution 5 min]
```

```
| Clarify | Estimate | API + data | High-level design | Deep dives (2 or 3) | Failure + trade-offs |
|  ~5 min |  ~4 min  |   ~7 min   |      ~9 min       |      ~12 min        |        ~5 min        |
0         5          9            16                  25                    37                     45 (approx.)
```

**Two rules matter more than any outline.** State your assumptions out loud, with numbers, so the interviewer can redirect you early. And when you choose something, say what you rejected and why; a design without alternatives reads as the only design you know.

## 137.2 Full Design Prompts: Classic Systems

### Q1. Design a URL shortener

**Clarify.** Create short links, redirect, optional custom aliases and expiry, basic click analytics. Links are permanent unless they expire. Redirects must be fast and highly available; creation can be slightly slower.

**Estimate.** Assume 100 million new links per day: about 1,200 writes per second on average, a few thousand at peak. Reads at 100 to 1 give about 120,000 redirects per second on average. Five years is about 180 billion links; at roughly 500 bytes each, about 90 TB before replication. Seven Base62 characters give about 3.5 trillion codes, which is enough.

**API.** `POST /links {longUrl, alias?, expiresAt?}` returns `{code}`; `GET /{code}` returns `301` or `302` to the long URL. Choose `302` if click analytics matter, since `301` is cached by browsers and hides repeat clicks.

**Data.** A key-value table `code -> {longUrl, ownerId, createdAt, expiresAt}`. Access is almost entirely by primary key, so a horizontally partitioned key-value or wide-column store fits; partition by code.

**High-level design.** Stateless creation service with an ID generator; stateless redirect service; a cache (Redis) in front of the store; a CDN or edge cache for very hot links; click events written asynchronously to Kafka for analytics.

**Deep dives.** Code generation: range-allocated counters passed through a keyed permutation give uniqueness without collision checks and without leaking volume (Chapter 136, Q93), versus hashing with collision retries. Caching: hot links follow a power law, so a modest cache absorbs most reads. Analytics must never sit on the redirect path.

**Failure and trade-offs.** Redirect availability matters more than creation: serve redirects from cache and replicas even if the write path is down. Abuse (phishing links) needs scanning and takedown. Custom aliases need a uniqueness check on the write path.

**Probes to expect.** Why not an auto-increment ID? How do you avoid hot keys from a viral link? `301` or `302`? How do you expire links efficiently?

**Covered in:** Chapters 20, 33, 102.

### Q2. Design a rate limiter as a shared service

**Clarify.** Limit per API key and per IP, with different limits per endpoint, across a fleet of gateway instances in several regions. Must add negligible latency, and must not become a single point of failure.

**Estimate.** Assume 1 million requests per second across the fleet and 10 million active keys. A token bucket state is two numbers plus a key, roughly 100 bytes, so about 1 GB of state: fits in a Redis cluster with room to spare.

**API.** Internal: `allow(key, cost) -> {allowed, remaining, retryAfter}`. External contract: `429` with `Retry-After`, plus `RateLimit` headers on every response.

**Data.** Per key: tokens and last refill time (token bucket), or two counters (sliding window counter). TTL on each key so idle clients cost nothing.

**High-level design.** Enforcement library in each gateway instance with a local bucket that draws batches of tokens from a central Redis using an atomic Lua script, so most requests need no network round trip. Configuration service distributes rules.

**Deep dives.** Algorithm choice (token bucket for bursty APIs, sliding window counter for accuracy, never a fixed window alone). Fleet-wide accuracy versus latency (local plus sync). Multi-region budgets split and rebalanced (Chapter 136, Q86).

**Failure and trade-offs.** If Redis is unavailable, fail open to a conservative local limit, never to no limit. Rejection must be cheap. Add a concurrency limit alongside the rate limit, and priority shedding for global overload.

**Probes to expect.** Fail open or closed? How accurate is the limit across 60 instances? How do you limit expensive endpoints differently? What stops rejected clients retrying immediately?

**Covered in:** Chapters 28, 35, 62.

### Q3. Design a distributed key-value store

**Clarify.** `get` and `put` on keys up to 1 KB with values up to 1 MB, very high availability for writes (shopping-cart style), tunable consistency, petabyte scale, multi-datacentre.

**Estimate.** Assume 1 million operations per second and 1 PB of data. At 2 TB usable per node with replication factor 3, about 1,500 nodes; this is a system where nodes fail every day, so failure handling is the normal path.

**API.** `get(key, consistency)` returns values plus a version context; `put(key, value, context, consistency)`.

**Data.** Log-structured merge trees on each node (memtable, write-ahead log, SSTables, compaction) for write-heavy workloads; Bloom filters per SSTable to avoid needless disk reads.

**High-level design.** Dynamo-style: consistent hashing with virtual nodes for placement, replication to the next N nodes, any node can coordinate a request, gossip for membership, quorum reads and writes with tunable R and W.

**Deep dives.** Conflict handling: version vectors to detect concurrent writes, with siblings returned to the client or last-write-wins by choice. Hinted handoff for temporary failures, Merkle-tree anti-entropy repair for permanent divergence, read repair on reads. Compaction strategy and its write amplification.

**Failure and trade-offs.** Sloppy quorums improve write availability and weaken consistency (Chapter 136, Q5). Tombstones and `gc_grace` (Chapter 136, Q20). Choosing leaderless over leader-based trades simple consistency for availability and latency.

**Probes to expect.** Is W plus R greater than N linearizable? How do you add a node? What happens to deletes? How do you detect a failed node without false positives?

**Covered in:** Chapters 41, 46, 49, 50.

### Q4. Design a distributed cache

**Clarify.** An in-memory cache for many services, sub-millisecond reads, terabytes of capacity, eviction, TTLs, tolerating node loss without a database stampede.

**Estimate.** Assume 5 TB of hot data and 2 million operations per second. At about 64 GB usable per node, around 80 primary nodes, plus replicas. Per node, 25,000 operations per second is comfortable for Redis-class servers.

**API.** `get`, `set(key, value, ttl)`, `delete`, plus batch variants; optionally compare-and-set with versions.

**Data.** Hash table per node with an LRU or LFU eviction structure; slab allocation or jemalloc to control fragmentation.

**High-level design.** Client library or proxy that maps keys to nodes by consistent hashing (or hash slots), primary-replica pairs per shard, a configuration service holding the shard map.

**Deep dives.** Hot keys (local caching, replicated hot keys, request coalescing). Node failure (replica promotion, gutter pool, warm-up). Consistency with the database: cache-aside with invalidation, the stale-set race and its fixes (leases, versioned sets).

**Failure and trade-offs.** The cache becomes load-bearing: size the database for realistic worst-case hit rates or protect it with admission control. Replication doubles memory cost and gives fast recovery.

**Probes to expect.** What happens when a node dies? How do you handle a key read 100,000 times per second? How do you keep it consistent with the database? Redis or Memcached?

**Covered in:** Chapters 33, 34, 35, 36, 50, 123.

### Q5. Design a news feed

**Clarify.** Users follow others, post, and see a ranked feed of followed accounts' posts. Feed loads must be fast (p99 under a few hundred milliseconds); a few seconds' delay before a post appears in feeds is acceptable.

**Estimate.** Assume 300 million daily users loading the feed 10 times a day: 3 billion feed reads per day, about 35,000 per second on average and around 100,000 at peak. 150 million posts per day is about 1,700 per second; with 200 followers on average, fan-out on write is about 350,000 timeline inserts per second.

**API.** `POST /posts`; `GET /feed?cursor=...` returns a page of post IDs with hydrated content.

**Data.** Posts table partitioned by post ID; follow graph partitioned by user; per-user timeline cache in Redis holding the most recent few hundred post IDs.

**High-level design.** Post service writes the post and emits an event; fan-out workers push the post ID into followers' timeline caches; feed service reads the timeline, merges celebrity posts, hydrates, ranks, and returns.

```mermaid
flowchart LR
    P[Post service] --> K[(Kafka)]
    K --> F[Fan-out workers]
    F --> T[(Timeline cache)]
    U[Feed service] --> T
    U --> C[(Celebrity post lists)]
    U --> R[Ranking]
```

```
Post service -> Kafka -> Fan-out workers -> Timeline cache (per user)
Feed service -> reads Timeline cache + Celebrity post lists -> Ranking -> client
```

**Deep dives.** Hybrid fan-out: push for ordinary accounts, pull for very high-follower accounts (Chapter 136, Q95). Ranking pipeline and candidate generation. Pagination with cursors over a moving feed.

**Failure and trade-offs.** If fan-out lags, feeds are stale, not broken. Inactive users can be skipped and rebuilt on demand. Storage of timelines in memory is the main cost.

**Probes to expect.** What about a user with 50 million followers? How do you paginate when new posts arrive? How do you handle deletes and privacy changes after fan-out?

**Covered in:** Chapters 55, 105.

### Q6. Design a chat service (WhatsApp)

**Clarify.** One-to-one and group messaging, delivery and read receipts, offline delivery, media, presence. Messages must not be lost and must appear in a consistent order per conversation.

**Estimate.** Assume 500 million daily users sending 40 messages a day: 20 billion messages per day, about 230,000 per second on average and perhaps 700,000 at peak. At about 100 bytes of text plus metadata, about 2 TB per day. Tens of millions of concurrent connections means a large fleet of connection servers.

**API.** A persistent connection (WebSocket or a custom protocol over TCP) carrying `send`, `ack`, `receipt`, and `sync(afterSeq)` frames; media via separate HTTPS upload returning a reference.

**Data.** Per-conversation message log partitioned by conversation ID, with a server-assigned sequence number; per-user inbox of undelivered messages; media in object storage.

**High-level design.** Connection gateways hold client connections; a session registry maps user to gateway; the chat service persists each message, assigns its sequence number, and routes it to recipients' gateways or to their inbox if offline; push notifications wake offline mobile clients.

**Deep dives.** Ordering and gap detection with per-conversation sequence numbers (Chapter 136, Q94). Delivery guarantees: persist before acknowledging the sender, at-least-once delivery to recipients with client-side deduplication by message ID. Group fan-out for large groups.

**Failure and trade-offs.** Gateway failure drops connections; clients reconnect with jitter and sync from their last sequence. End-to-end encryption moves content out of the server's reach, which constrains server-side features such as search.

**Probes to expect.** How do you know which server a user is connected to? What happens when the recipient is offline? How do you order messages in a group? How do you scale connections?

**Covered in:** Chapters 73, 103.

### Q7. Design a notification service

**Clarify.** Send push, SMS, and email on behalf of many internal services, with user preferences, templates, scheduling, rate limits per user, and delivery tracking. Some notifications are transactional (must arrive promptly), others are marketing (can be delayed or dropped).

**Estimate.** Assume 1 billion notifications per day, about 12,000 per second on average, with campaign spikes ten to fifty times higher. Provider limits, not your servers, are usually the bottleneck.

**API.** `POST /notifications {userId, template, params, channels, priority, idempotencyKey, sendAt?}`.

**Data.** Notification records with status per channel; user preferences and device tokens; templates; a scheduled-sends table indexed by due time.

**High-level design.** Ingest API validates and persists, then publishes to priority-separated queues per channel; channel workers apply preferences, quiet hours, and per-user frequency caps, render templates, and call providers; delivery callbacks update status.

**Deep dives.** Priority isolation, so a marketing campaign cannot delay password-reset codes. Idempotency end to end with provider idempotency keys (Chapter 136, Q65). Scheduling millions of sends at the same minute (Chapter 136, Q64).

**Failure and trade-offs.** Provider outages: retries with backoff, failover to a secondary provider for critical channels. At-least-once delivery means rare duplicates; decide per channel whether duplicates or misses are worse.

**Probes to expect.** How do you avoid sending twice? How do you stop a campaign from starving transactional messages? How do you handle invalid device tokens?

**Covered in:** Chapters 20, 54, 62, 122.

### Q8. Design a web crawler

**Clarify.** Crawl a large share of the public web, respect `robots.txt` and politeness, avoid duplicates, refresh pages by change frequency, store content for indexing.

**Estimate.** Assume 1 billion pages per month: about 400 pages per second on average. At 100 KB per page, about 100 TB per month of raw content before compression.

**API.** Internal: seed URLs in, fetched documents out to the indexing pipeline.

**Data.** URL frontier (prioritised queues per host), a seen-URL set (Bloom filter plus durable store), content fingerprints for near-duplicate detection, fetched documents in object storage.

**High-level design.** Frontier service hands URLs to fetchers by host; fetchers resolve DNS through a cache, fetch, and pass content to parsers; parsers extract links, normalise them, check the seen set, and enqueue new ones; content goes to storage and the indexer.

**Deep dives.** Politeness: one queue per host with a minimum delay between fetches, so parallelism comes from many hosts, not many requests to one. Prioritisation by page importance and change rate. Duplicate detection with URL normalisation and content fingerprints (SimHash).

**Failure and trade-offs.** Crawler traps (infinite calendars, session IDs in URLs) need depth and per-host page limits. Fetchers are stateless and replaceable; the frontier must be durable and partitioned by host.

**Probes to expect.** How do you avoid overloading a site? How do you detect duplicate content at different URLs? How do you decide what to recrawl?

**Covered in:** Chapters 49, 120.

### Q9. Design search autocomplete (typeahead)

**Clarify.** Return the top 5 to 10 completions for a prefix as the user types, within about 100 ms end to end, ranked by popularity, with freshness of hours for trending terms.

**Estimate.** Assume 5 billion searches per day with about four autocomplete requests each after debouncing: 20 billion requests per day, about 230,000 per second on average. Responses are tiny and highly cacheable.

**API.** `GET /suggest?q=pre&locale=en` returns a short list.

**Data.** A trie (or a sorted prefix table) where each node stores its precomputed top-k completions, built offline from query logs with frequency decay; partitioned by prefix range.

**High-level design.** Query logs flow to a batch or streaming aggregation that computes term frequencies; a builder produces trie snapshots; suggestion servers load snapshots into memory and serve; CDN and browser caching for short prefixes.

**Deep dives.** Precomputing top-k per node so a lookup is a single traversal, not a subtree search. Freshness: a small real-time layer for trending terms merged with the batch snapshot. Filtering offensive and personal terms.

**Failure and trade-offs.** Serving from immutable in-memory snapshots makes servers stateless and easy to replace. Personalisation multiplies cache keys and should be a re-ranking step, not part of the trie.

**Probes to expect.** How do you update the trie without downtime? How do you handle prefixes with heavy skew (single letters)? How would you add personalisation?

**Covered in:** Chapters 33, 43, 120.

### Q10. Design a unique ID generator

**Clarify.** IDs must be unique across the fleet, roughly time-sortable, 64-bit, generated at high rates without a central bottleneck.

**Estimate.** Assume 1 million IDs per second across hundreds of generators.

**API.** A library call `nextId()` in each service, or a small service if languages vary.

**Data.** None beyond the worker ID assignment.

**High-level design.** Snowflake layout, as Twitter published it: 41 bits of milliseconds since a custom epoch (about 69 years), 10 bits of worker ID, 12 bits of per-millisecond sequence, so each worker issues up to 4,096 IDs per millisecond.

**Deep dives.** Worker ID assignment without collisions (lease from ZooKeeper or etcd, or derive from a stable identity). Clock going backwards: refuse to issue until the clock passes the last timestamp used, or fail loudly. Sequence exhaustion within a millisecond: wait for the next millisecond.

**Failure and trade-offs.** Alternatives: UUIDv4 (no coordination, 128 bits, random order hurts B-tree index locality), UUIDv7 (time-ordered 128-bit), database sequences or range allocation (simple, needs a coordinator). Time-ordered IDs leak creation time.

**Probes to expect.** What happens if the clock moves backwards? What if two workers get the same worker ID? Why not UUIDs?

**Covered in:** Chapters 20, 39, 102.

### Q11. Design Instagram (photo sharing)

**Clarify.** Upload photos, follow users, view a feed, like and comment. Uploads can take seconds; feed and image loads must be fast globally.

**Estimate.** Assume 500 million daily users and 50 million uploads per day. Storing several resized variants at about 2 MB total per photo is about 100 TB per day before replication: object storage, not a database.

**API.** `POST /uploads` returns a pre-signed URL; client uploads directly to object storage; `POST /posts {mediaId, caption}`; `GET /feed`.

**Data.** Media metadata and posts in a partitioned store; follow graph; likes as counters plus a per-post liker set; images in object storage behind a CDN.

**High-level design.** Direct-to-storage uploads; an asynchronous media pipeline that validates, resizes, and strips metadata; post creation triggers feed fan-out (as in Q5); CDN serves all images.

**Deep dives.** Upload path and processing pipeline with idempotent, retryable steps. Like counts at high rates (sharded counters, approximate display). Feed generation and ranking.

**Failure and trade-offs.** A post should appear only when its media is processed; show a placeholder to the uploader meanwhile. CDN cost dominates; choose image formats and sizes per device.

**Probes to expect.** Why pre-signed URLs? How do you count likes on a viral post? How do you serve images fast in every country?

**Covered in:** Chapters 32, 104, 105.

### Q12. Design YouTube (upload and playback)

**Clarify.** Upload videos, transcode them, stream them adaptively on any device, with view counts and recommendations out of scope or brief.

**Estimate.** Assume 500 hours of video uploaded per minute. Transcoding each into five to ten renditions multiplies storage and compute. Playback bandwidth dwarfs everything else: delivery must come from CDN edges.

**API.** Resumable upload (chunked, with an upload session ID); `GET /videos/{id}/manifest` returns an HLS or DASH manifest.

**Data.** Video metadata in a database; original and transcoded segments in object storage; manifests listing renditions and segments.

**High-level design.** Resumable uploads to object storage; a transcoding pipeline that splits video into chunks, transcodes chunks in parallel across a worker fleet, and assembles renditions; manifests published; playback through a CDN with adaptive bitrate selection in the player.

**Deep dives.** Parallel chunked transcoding with a DAG scheduler and retries per chunk. Adaptive bitrate streaming: the player chooses renditions per segment from measured throughput. CDN strategy: popular videos pushed to edges, long-tail videos pulled and cached on demand.

**Failure and trade-offs.** Transcoding steps must be idempotent so a failed chunk is simply retried. Storage cost: keep fewer renditions for rarely watched videos.

**Probes to expect.** How do you resume a failed upload? Why split videos into segments? How do you handle a video that suddenly goes viral?

**Covered in:** Chapters 32, 79, 106, 108.

### Q13. Design Google Drive or Dropbox (file sync)

**Clarify.** Store files, sync across a user's devices, share with others, keep version history. Large files and poor networks must be handled; conflicts must not lose data.

**Estimate.** Assume 100 million users with 10 GB each on average: about 1 EB logical, much less after deduplication. Most traffic is metadata and change notification, not file bytes.

**API.** `POST /blocks` (upload content-addressed blocks), `POST /files/commit {path, blockList, baseVersion}`, `GET /changes?cursor=...` for sync, long-poll or push for notifications.

**Data.** Files split into blocks (a few MB each) identified by content hash, stored once in object storage; metadata database with file versions, block lists, and a per-namespace change journal.

**High-level design.** Client chunks and hashes files, uploads only blocks the server lacks, then commits a new version referencing the block list; other devices learn about changes through notifications and pull the journal from their cursor.

**Deep dives.** Block-level deduplication and delta sync (only changed blocks move). Conflict handling: commit with a base version; on mismatch, keep both as a "conflicted copy" rather than overwrite. Metadata scaling: partition by namespace (user or shared folder).

**Failure and trade-offs.** Uploads are resumable at block granularity. Content hashes double as integrity checks. Cross-user deduplication saves storage but has privacy implications.

**Probes to expect.** How do you sync a one-byte change in a 2 GB file? What happens when two devices edit offline? How do devices learn about changes?

**Covered in:** Chapters 109, 110.

### Q14. Design Reddit (posts, votes, comments, ranking)

**Clarify.** Communities, posts, nested comments, up and down votes, hot and top rankings per community, front page. Vote counts may be approximately current.

**Estimate.** Assume 50 million daily users and 500 million votes per day, about 6,000 votes per second on average, with spikes on viral threads. Reads dominate by orders of magnitude.

**API.** `POST /votes {targetId, direction}` (idempotent per user and target); `GET /r/{community}/hot?after=...`; `GET /posts/{id}/comments?sort=top`.

**Data.** Posts and comments partitioned by post; votes as a per-user, per-target record (to make voting idempotent and changeable) plus aggregated scores; precomputed ranked listings per community.

**High-level design.** Vote service records the user's vote and emits an event; aggregators update scores asynchronously; ranking jobs recompute hot listings and store them in cache; comment trees are served from a cached, pre-sorted structure per post.

**Deep dives.** Hot ranking (score with time decay, so new posts can compete) computed incrementally. Comment trees: store parent pointers, load per post, sort and paginate subtrees, collapse deep threads. Vote manipulation detection.

**Failure and trade-offs.** Asynchronous vote aggregation means scores lag by seconds, which is acceptable. Precomputed listings trade freshness for read cost.

**Probes to expect.** How do you prevent double voting? How do you render a thread with 50,000 comments? How is "hot" computed cheaply?

**Covered in:** Chapters 20, 57, 113.

### Q15. Design Slack (team messaging)

**Clarify.** Workspaces, channels, direct messages, threads, real-time delivery, search, file sharing, presence. Messages are durable and searchable; workspaces vary from a handful of users to hundreds of thousands.

**Estimate.** Assume 20 million daily users, 50 messages each per day: 1 billion messages per day, about 12,000 per second on average. Fan-out matters more than message rate: a message in a 50,000-member channel must reach every online member.

**API.** WebSocket for real-time events; HTTPS for `POST /messages`, history (`GET /channels/{id}/messages?before=...`), and search.

**Data.** Messages partitioned by workspace or channel, with per-channel ordering; channel membership; per-user read cursors; a search index per workspace.

**High-level design.** Message service persists, assigns per-channel order, and publishes; a real-time fan-out tier pushes to connected members' gateways; an edge cache of workspace metadata (Slack has described a service of this kind, Flannel) avoids loading full workspace state on every connect.

**Deep dives.** Large-channel fan-out and connection management. Client boot: lazily loading membership and history rather than everything. Search indexing via the message event stream.

**Failure and trade-offs.** Per-workspace partitioning isolates tenants but creates hot partitions for giant workspaces. Presence is expensive at scale; send it lazily for visible users only.

**Probes to expect.** How do you deliver a message to 50,000 channel members? How does a client catch up after being offline for a week? How do you shard by workspace when one workspace is enormous?

**Covered in:** Chapters 55, 73, 112.

## 137.3 Full Design Prompts: Infrastructure and Data Platforms

### Q16. Design a distributed message queue (a Kafka-like log)

**Clarify.** Durable, ordered, replayable streams with many independent consumer groups; very high throughput; per-partition ordering is enough; configurable retention.

**Estimate.** Assume 2 million messages per second at 1 KB, about 2 GB per second in, times 3 for replication, plus several consumer groups reading out. Seven days of retention is about 1.2 PB before replication, so storage is sequential disk, not memory.

**API.** `produce(topic, key, value)` returning partition and offset; `fetch(topic, partition, offset, maxBytes)`; consumer group coordination and offset commits.

**Data.** Each partition is an append-only log split into segment files with a sparse offset index; consumer offsets stored in an internal compacted topic.

**High-level design.** Brokers own partition replicas; each partition has a leader and followers; producers write to the leader; followers fetch from the leader; a controller (consensus-backed, KRaft in modern Kafka) manages metadata and leader election.

**Deep dives.** Why sequential I/O, page cache, batching, and zero-copy transfer make it fast. Replication with in-sync replica sets, `acks=all`, and `min.insync.replicas` (Chapter 136, Q60). Consumer groups, partition assignment, and rebalancing.

**Failure and trade-offs.** Ordering only per partition; partition count fixes maximum consumer parallelism and is hard to change. Unclean leader election trades durability for availability.

**Probes to expect.** How do you guarantee ordering? What happens when a broker dies? How do consumers track progress? How do you get exactly-once?

**Covered in:** Chapters 12, 41, 53.

### Q17. Design a distributed job scheduler

**Clarify.** Users register jobs with cron schedules or one-off times; jobs run on a worker fleet; at-least-once execution with idempotency guidance; retries; visibility into status and history.

**Estimate.** Assume 10 million registered jobs, with peaks of 500,000 jobs due in the same minute (top of the hour is popular).

**API.** `POST /jobs {schedule, payload, retryPolicy, timeout}`; `GET /jobs/{id}/runs`.

**Data.** Job definitions; a runs table keyed by `(job_id, scheduled_time)` with a unique constraint, so a run is created at most once; due-time index partitioned by time.

**High-level design.** Schedulers compute next fire times and insert run rows ahead of time; dispatchers claim due runs with `FOR UPDATE SKIP LOCKED` (or from sharded queues) and push them to worker queues; workers execute with leases and heartbeats; a reaper re-queues runs whose leases expire.

**Deep dives.** Exactly-once creation of runs via the unique constraint; at-least-once execution with leases, so jobs must be idempotent. Smoothing top-of-hour peaks with jitter. Sharding schedulers by job ID hash.

**Failure and trade-offs.** A worker that pauses past its lease can produce two concurrent executions, so pass a fencing token or run ID to the job's side effects. Missed runs after an outage: catch up or skip, configurable per job.

**Probes to expect.** How do you make sure a job does not run twice? What happens when a worker dies mid-job? How do you handle a million jobs due at midnight?

**Covered in:** Chapters 20, 51, 54.

### Q18. Design a metrics and monitoring system

**Clarify.** Ingest metrics from hundreds of thousands of hosts, store them, query dashboards, and evaluate alert rules with low delay; retain high resolution for days and downsampled data for a year.

**Estimate.** Assume 100 million active series sampled every 10 seconds: 10 million samples per second. With Gorilla-style compression at roughly 1.4 bytes per sample (as Facebook's Gorilla paper reported), about 1.2 TB per day.

**API.** Pull scrape or push ingest endpoint; a query language (PromQL-like); alert rule definitions.

**Data.** Time-series database: series identified by metric name plus labels; an inverted index from label values to series; compressed chunks per series per time block.

**High-level design.** Collectors or agents feed a sharded ingestion tier (sharded by series hash); in-memory head blocks flushed to durable storage; a query tier fans out to shards and merges; a downsampling job; a separate, highly available alerting evaluator.

**Deep dives.** Cardinality control (Chapter 136, Q89). Compression: delta-of-delta timestamps and XOR-encoded values. Alerting must keep working when the main query path is degraded: monitoring is the system you need most during an incident.

**Failure and trade-offs.** Prefer losing a few samples over blocking producers. Run the monitoring of the monitoring system on separate infrastructure.

**Probes to expect.** How do you handle a label with a million values? How do you query a year of data quickly? What monitors the monitoring system?

**Covered in:** Chapters 64, 77.

### Q19. Design a centralised logging pipeline

**Clarify.** Collect logs from all services, search recent logs quickly (minutes of delay at most), retain for 30 days hot and a year cold, at a controllable cost.

**Estimate.** Assume 5,000 hosts at 1 MB per second each in peaks: 5 GB per second, about 430 TB per day raw. Cost is the dominant design constraint.

**API.** Agents ship structured logs; a search API with time range and field filters.

**Data.** Kafka as the buffer; a search index (Elasticsearch or OpenSearch class) for hot data, partitioned by time and by tenant; compressed columnar files in object storage for cold data.

**High-level design.** Host agents batch and ship to Kafka; indexers consume and write daily or hourly indices; queries hit only the relevant time-partitioned indices; lifecycle policies roll indices to cold storage and delete.

**Deep dives.** Backpressure: Kafka absorbs bursts so indexing slowdowns do not drop logs or block applications. Sampling and level-based retention to control cost. Structured logging with trace IDs for correlation.

**Failure and trade-offs.** Applications must never block on logging; drop with a counter rather than slow the request path. Full-text indexing everything is expensive; index selected fields and scan the rest from cheaper storage.

**Probes to expect.** What happens when the indexer falls behind? How do you cut cost by half? How do you stop one noisy service from flooding the pipeline?

**Covered in:** Chapters 53, 64.

### Q20. Design a distributed tracing system

**Clarify.** Record request paths across hundreds of services, show a trace waterfall, find slow and failing requests, with bounded overhead.

**Estimate.** Assume 1 million requests per second, 20 spans each, 500 bytes per span: 10 GB per second unsampled. Sampling is not optional.

**API.** Instrumentation SDK (OpenTelemetry) emitting spans; collector endpoint; query by trace ID, service, latency, and error.

**Data.** Spans keyed by trace ID; secondary indexes on service, operation, duration, and error; short retention for full traces, longer for aggregates.

**High-level design.** Context propagation (W3C `traceparent` headers) through every hop, including asynchronous messaging; SDKs export to local agents; collectors sample, batch, and write to storage; a query UI.

**Deep dives.** Head versus tail sampling (Chapter 136, Q88). Propagation across Kafka and thread pools, where context is most often lost. Deriving service-level metrics from spans.

**Failure and trade-offs.** Tracing must never affect the request path: asynchronous export, bounded buffers, drop on overflow. Tail sampling needs a stateful collector tier.

**Probes to expect.** How do you catch rare errors with sampling? How does context cross a message queue? What is the overhead per request?

**Covered in:** Chapters 64, 65.

### Q21. Design a top-K heavy hitters service (trending items)

**Clarify.** Show the top 100 most viewed products or hashtags over the last minute, hour, and day, updated every few seconds. Approximate counts are acceptable for minute and hour; daily totals should be exact.

**Estimate.** Assume 1 million events per second over 100 million distinct items. Exact counts per item in memory are feasible per shard but expensive to merge every second.

**API.** `GET /trending?window=1h&k=100`.

**Data.** Per window: a count-min sketch for approximate counts plus a min-heap of the current top candidates; exact daily counts from a batch job.

**High-level design.** Events to Kafka partitioned by item; stream processors maintain per-partition sketches and local top-K per tumbling window; an aggregator merges partition top-K lists into a global list; results cached for the API. A batch job computes exact daily results.

**Deep dives.** Count-min sketch error bounds (overestimates only, error proportional to total count divided by width). Why merging local top-K lists is approximate (an item can be just below the cut on every partition), and why partitioning by item key fixes it for that item. Sliding windows from smaller tumbling buckets.

**Failure and trade-offs.** The stream and batch results can differ; publish the batch result as the authoritative daily figure. Bots inflate counts, so filter before counting.

**Probes to expect.** Why not just keep a hash map of counts? How accurate is the sketch? How do you compute a sliding one-hour window?

**Covered in:** Chapters 49, 53, 76.

### Q22. Design an ad click aggregation system

**Clarify.** Count clicks per ad per minute for billing and dashboards; billing must be accurate (no double counting, no loss); dashboards within a minute; handle late and duplicate events and click fraud.

**Estimate.** Assume 10 billion clicks per day, about 115,000 per second on average and several times that at peak.

**API.** Click ingestion endpoint (redirect service) emitting events; `GET /ads/{id}/clicks?from=&to=&granularity=minute`.

**Data.** Raw click events retained immutably in Kafka and object storage; aggregated counts per ad per minute in an OLAP or time-series store.

**High-level design.** Click service logs each click with a unique click ID and redirects; Kafka; a stream processor (Flink-class) deduplicates by click ID, aggregates per ad per event-time minute using watermarks, and writes results idempotently; a batch job recomputes from raw events for reconciliation.

**Deep dives.** Event time versus processing time; watermarks and allowed lateness; late events updating already-emitted windows. Exactly-once aggregation via checkpointed state and idempotent or transactional sinks. Reconciliation between stream and batch for billing.

**Failure and trade-offs.** Hot ads create skewed partitions; pre-aggregate with a random sub-key and combine. Fraud filtering before billing.

**Probes to expect.** How do you avoid double counting after a processor restart? What about clicks that arrive ten minutes late? How do you prove the bill is right?

**Covered in:** Chapters 20, 53, 58.

### Q23. Design an object store (an S3-like service)

**Clarify.** Store and retrieve immutable objects from bytes to terabytes, with very high durability, high availability, multipart upload, listing by prefix, and versioning.

**Estimate.** Assume 100 PB stored and 100,000 requests per second, mostly reads. Metadata (billions of objects) is a database problem; data is a storage-node problem.

**API.** `PUT /bucket/key`, `GET`, `DELETE`, `LIST?prefix=&continuation=`, multipart initiate, upload part, complete.

**Data.** Metadata service maps `(bucket, key, version)` to a list of data placements; data stored in chunks on storage nodes with erasure coding; checksums per chunk.

**High-level design.** Stateless front-end API servers; a partitioned, replicated metadata store (partitioned by bucket and key range, which makes prefix listing efficient); placement service; storage nodes; background repair and scrubbing.

**Deep dives.** Durability math: erasure coding across failure domains versus replication (Chapter 136, Q99). Write path: write chunks, verify, then commit metadata atomically so a partial upload is never visible. Garbage collection of orphaned chunks.

**Failure and trade-offs.** Key-range partitioning makes listing cheap and creates hot partitions for sequential key names; split hot ranges automatically. Repair bandwidth after node loss must be throttled.

**Probes to expect.** How do you get eleven nines of durability? What happens if an upload fails halfway? How does `LIST` work on billions of keys?

**Covered in:** Chapters 12, 43, 110.

### Q24. Design a service discovery and configuration service

**Clarify.** Services register instances, clients discover healthy instances, configuration values propagate to all services within seconds, and the system survives partial failure.

**Estimate.** Assume 50,000 instances, heartbeats every 10 seconds (5,000 per second), and 100,000 watching clients.

**API.** `register(service, address, metadata)` with a lease; `watch(service)` streaming changes; `get/put/watch(configKey)`.

**Data.** Instance records with leases; configuration as versioned key-value pairs.

**High-level design.** A consensus-backed store (etcd or ZooKeeper class) for configuration and leader-sensitive data; registration via leases renewed by heartbeat; clients cache results and receive watch updates; health checks remove failed instances.

**Deep dives.** Consistency versus availability for discovery (Chapter 136, Q80): clients must keep working on cached data when the registry is unreachable. Watch fan-out to 100,000 clients via a caching proxy tier. Safe configuration rollout with staged propagation and validation.

**Failure and trade-offs.** Mass lease expiry during a network blip can deregister a healthy fleet; use self-preservation thresholds. A bad configuration push is a correlated failure (Chapter 136, Q76).

**Probes to expect.** What happens if the registry is down? How fast do clients notice a dead instance? How do you roll out a configuration change safely?

**Covered in:** Chapters 19, 63.

### Q25. Design an API gateway

**Clarify.** One entry point for public APIs: routing, authentication, rate limiting, request transformation, TLS termination, observability; must add minimal latency and scale horizontally.

**Estimate.** Assume 500,000 requests per second; a few milliseconds of added latency is the budget.

**API.** Configuration of routes, plugins, and policies; the data plane proxies requests.

**Data.** Route table and policies distributed from a control plane; rate-limit state in Redis; key and token metadata cached.

**High-level design.** Stateless data-plane proxies (Envoy-class) behind layer 4 load balancers; a control plane pushes configuration; authentication validates JWTs locally and caches API key lookups; rate limiting with local buckets plus a shared store.

**Deep dives.** Keeping the hot path free of synchronous remote calls. Separation of control and data planes, so a control-plane outage leaves traffic flowing on the last good configuration. Per-route timeouts and retries.

**Failure and trade-offs.** The gateway is a shared dependency for everything: deploy it in cells, roll configuration gradually, and keep it thin; business logic in the gateway becomes a distributed monolith.

**Probes to expect.** How do you avoid the gateway becoming a bottleneck? What belongs in the gateway versus the services? How do you roll out a new route safely?

**Covered in:** Chapters 28, 29, 30, 62, 66.

### Q26. Design a feature flag service

**Clarify.** Teams define flags with targeting rules (percentages, user attributes, regions); services evaluate flags on every request; changes take effect within seconds; evaluation must never take down a service.

**Estimate.** Assume 1 million flag evaluations per second across services. Remote evaluation per request is out of the question.

**API.** Admin API to create and change flags; SDK `isEnabled(flag, context)` evaluated locally.

**Data.** Flag definitions and rules, versioned, with an audit log.

**High-level design.** Control plane stores flags in a consistent store; a distribution tier streams updates (server-sent events or long polling) to SDKs; SDKs hold all rules in memory, evaluate locally with deterministic hashing for percentage rollouts, and persist the last known rules locally for startup.

**Deep dives.** Deterministic bucketing (hash of flag key plus user ID) so a user's experience is stable. Safe defaults when the SDK has no rules. Change safety: staged rollouts, automatic rollback on error-rate increases, audit.

**Failure and trade-offs.** Stale rules are acceptable; missing rules must fall back to coded defaults. Old flags become technical debt; track and remove them.

**Probes to expect.** What happens if the flag service is down at startup? How do you make a 10 percent rollout sticky per user? How do you propagate a kill switch within seconds?

**Covered in:** Chapters 13, 63, 74.

### Q27. Design a content delivery network

**Clarify.** Serve static and cacheable dynamic content from edge locations worldwide, with high hit rates, fast purges, TLS, and protection for origins.

**Estimate.** Assume tens of terabits per second at peak across hundreds of points of presence; storage per point of presence is limited, so what to cache where matters.

**API.** Customer configuration (origins, cache rules); purge API; standard HTTP to end users.

**Data.** Per-node cache on SSD and memory; configuration distributed globally.

**High-level design.** Anycast or DNS-based steering to the nearest healthy point of presence; layered caching (edge, regional tier, origin shield) so misses are collapsed before reaching the origin; request coalescing at each layer.

**Deep dives.** Cache keys and `Vary` handling; tiered caching to raise effective hit rate; purge propagation within seconds worldwide; TLS certificate management at scale.

**Failure and trade-offs.** Serve stale on origin errors (`stale-if-error`). A global configuration push is the largest risk; stage it. Consistent hashing within a point of presence avoids duplicate copies.

**Probes to expect.** How does a user reach the nearest edge? What happens on a cache miss for a viral object? How do you purge globally in seconds?

**Covered in:** Chapters 31, 32, 34.

### Q28. Design a web search engine

**Clarify.** Crawl, index, and serve keyword queries with ranked results within a few hundred milliseconds; index billions of documents; freshness of hours for news, days for the rest.

**Estimate.** Assume 10 billion documents and 100,000 queries per second. An inverted index for that corpus spans many thousands of machines, so every query is a fan-out.

**API.** `GET /search?q=...&page=...`.

**Data.** Inverted index: term to posting lists of document IDs with positions and scores, partitioned by document; document store for snippets; ranking signals.

**High-level design.** Crawler (Q8) feeds an indexing pipeline that builds index shards; query servers parse and expand queries, fan out to index shards, each returns its top results, a merger ranks and returns; result caching for popular queries.

**Deep dives.** Partitioning by document (each shard holds a full mini-index; every query hits every shard) versus by term (fewer shards per query; hard to balance). Tail latency at fan-out and hedged requests (Chapter 136, Q30). Multi-stage ranking: cheap scoring first, expensive models on the top candidates.

**Failure and trade-offs.** Replicate shards and return partial results on deadline. Index updates by building new segments and merging rather than mutating in place.

**Probes to expect.** Why partition by document? How do you stay under 200 ms with thousands of shards? How do you get fresh news results in minutes?

**Covered in:** Chapters 7, 43, 120.

### Q29. Design an email service (Gmail)

**Clarify.** Send and receive email over SMTP, store mailboxes, search, labels, threads, spam filtering; mailboxes are large and must never lose mail.

**Estimate.** Assume 1 billion users, 50 received messages a day each: 50 billion messages per day, about 580,000 per second on average. With an average size of 75 KB including attachments, a few PB per day before deduplication and compression.

**API.** SMTP for inter-server mail; a client API for listing, reading, searching, and labelling.

**Data.** Messages stored per user (partitioned by user ID), attachments in deduplicated blob storage, per-user search index, thread and label metadata.

**High-level design.** Inbound SMTP servers accept mail, run spam and malware filtering, and hand off to a delivery service that writes to the recipient's mailbox durably before acknowledging the sending server; outbound queues with retries; per-user search indexing asynchronously.

**Deep dives.** Durability: acknowledge SMTP only after durable, replicated write. Spam classification pipeline. Per-user search with indexes partitioned by user.

**Failure and trade-offs.** SMTP retries from the sending server give natural at-least-once delivery; deduplicate by message ID. Hot mailboxes (very large accounts) need sub-partitioning.

**Probes to expect.** When is it safe to return `250 OK` to the sender? How does search work over a user's ten years of mail? How do you store a 25 MB attachment sent to 1,000 people?

**Covered in:** Chapters 12, 111, 120.

### Q30. Design an LLM chat service (a ChatGPT-like system)

**Clarify.** Users hold multi-turn conversations, responses stream token by token, conversations are saved, and capacity (GPU time) is the scarce resource; fair sharing across free and paid tiers.

**Estimate.** Assume 10 million daily users, 20 messages each: 200 million requests per day, about 2,300 per second on average. The real unit is tokens: at 1,000 output tokens per response and a given per-GPU throughput, the GPU fleet size follows directly, and it dominates cost.

**API.** `POST /conversations/{id}/messages` returning a Server-Sent Events stream of tokens; conversation history endpoints.

**Data.** Conversations and messages in a partitioned store keyed by user and conversation; usage counters for quotas.

**High-level design.** API tier authenticates, checks quotas, assembles the prompt from history; a scheduler routes to inference servers by load and prefix affinity (Chapter 136, Q100); servers use continuous batching; tokens stream back through the API tier; the final message is persisted.

**Deep dives.** Token-based rate limiting and tiered admission control. Load-aware and prefix-aware routing. Streaming connection management and resumption if a stream drops.

**Failure and trade-offs.** Under GPU shortage, degrade gracefully (smaller model, queue with an honest wait estimate) rather than time out. Persist the final response idempotently so a client retry does not double-charge quota.

**Probes to expect.** Why not round-robin load balancing? How do you rate limit when request costs vary 100 times? What happens if the stream disconnects halfway?

**Covered in:** Chapters 30, 62, 74, 129.

## 137.4 Full Design Prompts: Transactional and Real-time Systems

### Q31. Design a payment system

**Clarify.** Merchants charge customers through card networks via external processors; never double charge, never lose a payment, support refunds, webhooks to merchants, and a ledger that reconciles to the cent.

**Estimate.** Assume 50 million payments per day, about 600 per second on average and several thousand at peak. Volume is modest; correctness is the whole problem.

**API.** `POST /payment_intents {amount, currency, idempotencyKey}`; `POST /payment_intents/{id}/confirm`; `POST /refunds`; webhooks to merchants.

**Data.** Payment intents with a strict state machine; a double-entry ledger (every movement is a balanced pair of entries, append-only); idempotency key table; outbox for events.

**High-level design.** API service with idempotency enforcement; payment orchestrator that calls processors with deterministic idempotency keys; ledger service; webhook dispatcher with retries; reconciliation jobs against processor settlement files.

**Deep dives.** Idempotency under concurrent retries (Chapter 136, Q35). Unknown outcomes after timeouts (Chapter 136, Q41). Double-entry ledger as the source of financial truth. Out-of-order webhooks and API responses converging on the same state (Chapter 136, Q98).

**Failure and trade-offs.** Strong consistency for the ledger, eventual for analytics. Every external call is retried with the same key; reconciliation catches whatever retries miss.

**Probes to expect.** How do you prevent a double charge? What if the processor times out? How do you know your books balance? How do you handle a refund that fails?

**Covered in:** Chapters 16, 20, 59, 121.

### Q32. Design a ticket booking system

**Clarify.** Browse events and seat maps, hold seats while paying, complete purchase; no seat sold twice; on-sales for popular events bring enormous spikes.

**Estimate.** Assume normal traffic of 1,000 requests per second and on-sale spikes of millions of users for 50,000 seats within minutes.

**API.** `GET /events/{id}/seats`; `POST /holds {seatIds}` returning a hold with expiry; `POST /orders {holdId, paymentIntentId}`.

**Data.** Seats per event with status (`AVAILABLE`, `HELD`, `SOLD`), hold ID, and expiry; orders; payments.

**High-level design.** Virtual waiting room in front of the on-sale; seat service with conditional updates for holds; hold expiry returning seats; payment via a payment service; seat map reads served from cache with short staleness.

**Deep dives.** Preventing double booking with conditional writes rather than locks across user think time. Contention patterns for "best available" versus specific seats (Chapter 136, Q42). Waiting room admission rate tied to backend capacity, with fairness.

**Failure and trade-offs.** Holds must expire even if the holding client vanishes. Seat maps can be slightly stale; holds cannot be wrong. Bots: rate limits, queue tokens, purchase limits per identity.

**Probes to expect.** How do you stop two people buying the same seat? What happens if payment fails after a hold? How do you survive a million users at 10:00?

**Covered in:** Chapters 16, 59, 62, 91, 124.

### Q33. Design a hotel or home rental booking platform (Airbnb)

**Clarify.** Hosts list properties with availability calendars and prices; guests search by location and dates; booking must never double-book a night; search can be eventually consistent.

**Estimate.** Assume 10 million listings, 100 million searches per day (about 1,200 per second average), and 1 million bookings per day (about 12 per second). Search is a read-heavy discovery problem; booking is a low-volume correctness problem.

**API.** `GET /search?location=&checkIn=&checkOut=&guests=`; `POST /bookings {listingId, checkIn, checkOut, idempotencyKey}`.

**Data.** Listings in a relational store; availability as a per-listing, per-night table or date ranges; a search index (geo plus filters) fed asynchronously.

**High-level design.** Search service queries a geo-capable index and filters by cached availability; booking service performs the authoritative check and write in the listing's database transaction; payment through a payment service; events update the search index.

**Deep dives.** Preventing overlapping bookings: a PostgreSQL exclusion constraint on `(listing_id, daterange)` with `&&` overlap, or per-night rows with unique constraints. Search freshness: an "available" search result may fail at booking time, which is acceptable if rare and handled gracefully. Pricing per night with rules.

**Failure and trade-offs.** Strong consistency only in booking; eventual consistency in search. Calendar sync with external platforms needs reconciliation and conflict handling.

**Probes to expect.** How do you prevent double booking across overlapping date ranges? Why is search allowed to be stale? How do you search by map area efficiently?

**Covered in:** Chapters 16, 39, 89, 116.

### Q34. Design Uber (ride hailing)

**Clarify.** Riders request rides; nearby drivers are matched; both see live locations; ETA and pricing; trips recorded for billing.

**Estimate.** Assume 1 million active drivers sending locations every 4 seconds: 250,000 location updates per second. Ride requests are far fewer, perhaps a few thousand per second at peak.

**API.** Driver app streams locations; `POST /rides {pickup, dropoff}`; driver `accept`; WebSocket or push for live updates.

**Data.** Current driver locations in memory, indexed by geospatial cell; driver state machine; trips in a durable store; location history to Kafka.

**High-level design.** Location service sharded by region and cell (H3-style hexagonal index); matching service queries nearby available drivers, ranks by ETA, and offers the trip; trip service manages lifecycle; pricing and ETA services.

**Deep dives.** Geospatial indexing and neighbour queries. Atomic driver claims so two riders cannot get the same driver (Chapter 136, Q96). Handling region boundaries and hot zones (airports, stadiums).

**Failure and trade-offs.** Locations are ephemeral, so losing a few seconds of them is fine; trips and payments are not. Batch matching improves global efficiency over greedy matching.

**Probes to expect.** How do you find the nearest drivers quickly? How do you avoid double-assigning a driver? What happens when a location shard fails? The same geospatial indexing reappears in proximity matching for dating apps (Chapter 118).

**Covered in:** Chapters 42, 51, 73, 117, 118.

### Q35. Design a food delivery platform

**Clarify.** Customers order from restaurants; restaurants accept and prepare; couriers are assigned and tracked; ETAs at each stage; payment and refunds.

**Estimate.** Assume 5 million orders per day, with a dinner peak of perhaps five times the average rate (around 300 orders per second at peak), and 300,000 active couriers sending locations.

**API.** `POST /orders`; restaurant `accept` and `ready`; courier `accept`, `pickedUp`, `delivered`; live tracking subscriptions.

**Data.** Orders with a state machine; restaurant menus (heavily cached); courier locations in memory; payments.

**High-level design.** Order service orchestrates the order saga (payment authorisation, restaurant confirmation, courier assignment, capture on delivery); dispatch service assigns couriers using location and predicted preparation time; tracking via WebSockets.

**Deep dives.** The order saga with compensations (restaurant rejects: void authorisation). Courier assignment timing (assign so the courier arrives as food is ready). Menu caching and availability updates (an item sold out).

**Failure and trade-offs.** Restaurant tablets go offline: timeouts and phone fallbacks. Authorise at order time, capture at delivery, to avoid refunds.

**Probes to expect.** When do you charge the customer? What if no courier accepts? How do you model order states and transitions?

**Covered in:** Chapters 59, 96, 117.

### Q36. Design an e-commerce checkout and inventory system

**Clarify.** Product catalogue, cart, checkout, inventory that must not oversell (or oversells by a bounded, compensated amount), order pipeline, very high traffic on sale days.

**Estimate.** Assume 100 million catalogue page views per day and 2 million orders per day, with sale-day peaks ten times higher.

**API.** `GET /products/{id}`; cart operations; `POST /checkout {cartId, idempotencyKey}`.

**Data.** Catalogue in a document or relational store with heavy caching and a search index; carts in a key-value store; inventory per SKU per warehouse; orders.

**High-level design.** Read-heavy catalogue behind CDN and caches; cart service; checkout orchestrator that reserves inventory, authorises payment, creates the order, and emits events; fulfilment services downstream.

**Deep dives.** Inventory reservation: reserve at checkout with expiry, decrement atomically, and handle hot SKUs with sharded inventory counters. The checkout saga with compensations. Cart merging between guest and logged-in sessions.

**Failure and trade-offs.** Showing "in stock" on a cached page that is actually sold out is acceptable; accepting an order you cannot fulfil requires compensation (cancel and apologise). Decide where you accept overselling risk and where you do not.

**Probes to expect.** When do you decrement inventory: add to cart, checkout, or payment? How do you handle a hot SKU on a flash sale? What happens if payment succeeds and order creation fails?

**Covered in:** Chapters 52, 59, 119.

### Q37. Design Google Docs (real-time collaborative editing)

**Clarify.** Multiple users edit the same document concurrently with sub-second propagation, see each other's cursors, work briefly offline, and keep version history.

**Estimate.** Most documents have one to a few active editors; the hard limits are per-document (some documents have hundreds of simultaneous viewers), not global throughput.

**API.** WebSocket per open document carrying operations with a base revision; snapshot and history endpoints.

**Data.** Per-document operation log plus periodic snapshots; presence (cursors) kept in memory only.

**High-level design.** A collaboration server owns each active document (chosen by consistent hashing of document ID); it orders incoming operations, transforms them (OT) against concurrent ones, appends to the log, and broadcasts; clients apply local operations optimistically and rebase on server acknowledgements.

**Deep dives.** OT with a central server versus CRDTs (Chapter 136, Q97). Single owner per document and handover when a server fails. Snapshotting to bound load time.

**Failure and trade-offs.** If the owning server dies, clients reconnect to the new owner and resend unacknowledged operations, which must be idempotent by client operation ID. Presence is best effort.

**Probes to expect.** How do two concurrent inserts at the same position resolve? Why a single server per document? How does offline editing reconcile?

**Covered in:** Chapters 18, 50, 73, 126.

### Q38. Design Zoom (video conferencing)

**Clarify.** Group video calls of up to hundreds of participants, low latency (under a few hundred milliseconds mouth to ear), adapting to each participant's bandwidth, screen sharing, recording.

**Estimate.** A 720p stream is around 1.5 to 2.5 Mbps; a 10-person call where everyone sends one stream and receives nine needs a server that forwards about 90 streams. Bandwidth, not compute, dominates.

**API.** Signalling over WebSocket (join, leave, negotiate); media over UDP (RTP via WebRTC or a custom protocol).

**Data.** Meeting metadata and participants; media is never stored except for recordings.

**High-level design.** Selective forwarding units (SFUs): each participant sends one stream (or a few simulcast layers) to the SFU, which forwards to every other participant the layer suited to their bandwidth and layout; regional media servers chosen near participants; cascaded SFUs for global meetings.

**Deep dives.** SFU versus MCU (mixing): SFUs forward without decoding (cheap, scalable), MCUs mix into one stream (cheap for weak clients, expensive for servers). Simulcast and congestion control. Why UDP: late packets are useless, so retransmission is the wrong recovery.

**Failure and trade-offs.** Media server failure needs fast reconnection to another server; signalling state must survive. TURN relays for restrictive networks add latency and cost.

**Probes to expect.** Why not TCP? Why not have every participant send to every other? How do you handle one participant on a poor connection?

**Covered in:** Chapters 7, 72, 79, 127.

### Q39. Design a real-time game leaderboard and match service

**Clarify.** Global and friends leaderboards updated as matches end; players see their rank instantly; matchmaking pairs players of similar skill quickly.

**Estimate.** Assume 50 million players and 10,000 score updates per second at peak, with rank queries several times higher.

**API.** `POST /scores {playerId, matchId, score}`; `GET /leaderboard?top=100`; `GET /players/{id}/rank`.

**Data.** Redis sorted sets keyed by leaderboard (global, regional, seasonal), score as the sort key; durable scores in a database as the source of truth.

**High-level design.** Match servers report results through a validated, idempotent score service; the service writes the database and updates sorted sets (`ZADD`, `ZREVRANK`, `ZREVRANGE`, all logarithmic); friends leaderboards computed on demand from the friend list's scores.

**Deep dives.** Sorted set operations and their complexity; sharding a leaderboard too large for one node (by score range, with approximate global ranks for lower tiers). Authoritative game servers and anti-cheat: never trust client-reported scores.

**Failure and trade-offs.** Sorted sets are rebuilt from the database after a loss. Exact rank for the top, approximate percentile for everyone else, is usually the right product.

**Probes to expect.** How do you get a player's rank among 50 million in milliseconds? What if a match result is reported twice? How do you prevent cheating?

**Covered in:** Chapters 20, 35, 125.

### Q40. Design a lost-item tracker network (Apple AirTags and Find My)

**Clarify.** Small tags without GPS or internet broadcast Bluetooth beacons; nearby phones of strangers report the tag's location; only the owner can see it; privacy for both owner and finders; anti-stalking protections.

**Estimate.** Hundreds of millions of participating phones, each hearing many beacons per day: billions of location reports per day, each small.

**API.** Finder devices upload encrypted reports indexed by a hashed public key; owner devices query by the hashes of the keys their tag would have used.

**Data.** Encrypted location reports keyed by a hash of a rotating public key, retained for a limited time; the server cannot read locations or link reports to an owner.

**High-level design.** As Apple has described publicly: the tag broadcasts a public key that rotates periodically; a finder phone encrypts its own location with that public key and uploads it; the owner, who holds the private keys, derives the expected key sequence, queries for matching reports, and decrypts them locally.

**Deep dives.** End-to-end encryption and key rotation so neither the server nor eavesdroppers can track a tag over time. Report ingestion at scale (write-heavy, short-lived data, partitioned by key hash). Anti-stalking: detecting an unknown tag travelling with a person.

**Failure and trade-offs.** Strong privacy constrains features (no server-side analytics on locations). Rotation trades privacy against query cost for the owner.

**Probes to expect.** How can the server store locations it cannot read? How does the owner find their reports? How do you stop the tag being used to stalk someone?

**Covered in:** Chapters 68, 128.

## 137.5 Probes: Requirements and Estimation

### Q41. "Before you design anything: what would you ask me?"

**What the interviewer is testing.** Whether you can find the requirements that change the architecture, rather than reciting a checklist.

**A strong answer contains.** A short list of questions, each with a reason: **who the users are and the core flows** (to scope features to three or four), **scale** (daily users, request rates, data volume, growth), **the read/write ratio** (decides caching, replicas, fan-out strategy), **consistency requirements per operation** (can a user see stale data here? can two users conflict?), **latency targets** and where they matter, **availability expectations,** and **geographic distribution.** Then a commitment: "I will assume X, Y, Z; stop me if that is wrong." The strong signal is linking each question to a design decision it will change. The weak signal is asking questions whose answers would change nothing, or failing to commit after asking.

**Covered in:** Chapters 5, 6, 97.

### Q42. "Estimate the QPS for this system with 100 million daily active users."

**What the interviewer is testing.** Fluent, rough arithmetic and the habit of deriving peak from average.

**A strong answer contains.** A stated per-user behaviour ("each user makes about 20 reads and 2 writes a day"), then the conversion: 100 million times 20 is 2 billion reads per day; a day is about 86,400 seconds, so roughly 100,000 seconds for mental arithmetic, giving **about 23,000 reads per second on average** (20,000 with the shortcut). Writes are about 2,300 per second. **Peak is a multiple of average,** typically 2 to 5 times for consumer traffic with daily cycles, more for event-driven spikes, so plan for perhaps 70,000 to 100,000 reads per second. Then the consequence: "that read rate is beyond a single database, so a cache and replicas are needed; the write rate fits one well-tuned primary for now." Numbers that drive no decision are wasted time.

**Covered in:** Chapters 75, 76.

### Q43. "How much storage will you need in five years?"

**What the interviewer is testing.** Whether you account for record size, replication, indexes, growth, and tiering, not just multiplication.

**A strong answer contains.** Records per day times bytes per record (state the record's fields to justify the size), times days, then **multipliers stated explicitly:** replication factor (3 times), indexes (often 20 to 50 percent), and headroom (storage should not run above about 70 to 80 percent full). **Growth:** if usage grows 50 percent a year, the fifth year alone is about five times the first, so size for the end of the period. **Separate hot from cold:** recent data on fast storage, older data on object storage, often in compressed columnar form, which changes the cost picture by an order of magnitude. And the design consequence: "this is hundreds of terabytes, so it needs partitioning from day one" or "this is 2 TB, so a single primary with replicas is fine for years".

**Covered in:** Chapters 77, 136.

### Q44. "How much bandwidth does this need?"

**What the interviewer is testing.** Whether you separate ingress from egress and recognise when bandwidth, not compute, is the binding constraint.

**A strong answer contains.** Egress and ingress separately: requests per second times response size, and uploads per second times upload size. For media systems, **egress dominates by orders of magnitude** (one upload, millions of views), which points directly to a CDN, since serving it from origin is neither feasible nor affordable. Convert units carefully (bytes to bits: times 8), and mention compression and the choice of formats and resolutions as levers. Internal bandwidth matters too: replication multiplies write bandwidth by the replica count, and cross-region replication is billed. Audio is lighter per stream than video, yet at the scale of a music service (Chapter 115) it is still a CDN problem. A strong answer ends with a design consequence such as "this is around 2 Tbps at peak, so the origin only serves cache misses".

**Covered in:** Chapters 32, 79, 115.

### Q45. "How many servers do you need?"

**What the interviewer is testing.** Whether you can translate load into capacity with realistic per-server numbers and redundancy.

**A strong answer contains.** A per-instance throughput estimate grounded in what the work is (a stateless API instance doing simple reads might sustain a few thousand requests per second; a CPU-heavy endpoint far fewer), ideally **"I would load test to find the real number, but assume X"**. Then: peak load divided by per-instance capacity, **divided by target utilisation** (run at 50 to 70 percent so a spike or a failed instance does not saturate the rest), plus **N+1 or N+2 per availability zone** and enough spare to lose a zone or region (Chapter 136, Q91). Use Little's law for thread and connection counts: concurrency equals arrival rate times latency. Point out which tier is likely to be the real constraint (often the database or a downstream dependency, not the stateless tier).

**Covered in:** Chapters 8, 75, 78.

### Q46. "How much memory would your cache need?"

**What the interviewer is testing.** Working-set reasoning rather than "cache everything".

**A strong answer contains.** The **working set,** not the whole dataset: for example, items accessed in the last day, or the hot fraction under a power-law distribution. Bytes per cached entry including key and overhead (Redis adds tens of bytes per key; data structures add more), times the number of hot items, plus replication if the cache is replicated. Then the **hit-rate reasoning:** the cache size where the hit-rate curve flattens, and what hit rate the database can survive without (Chapter 136, Q48). For example, "20 million hot shipments at 1 KB each is about 20 GB plus overhead, so a three-shard Redis cluster with replicas; at a 95 percent hit rate the database sees 5 percent of 100,000 reads per second, which it can handle".

**Covered in:** Chapters 33, 78.

### Q47. "Suppose your numbers are ten times too low. Does your design change?"

**What the interviewer is testing.** Whether you know which parts of your design are sensitive to scale and which are not.

**A strong answer contains.** A walk through the design identifying **thresholds:** the stateless tiers scale horizontally and need only more instances; the single database primary that was fine at 2,000 writes per second is not fine at 20,000, so sharding becomes necessary, and with it a partition key choice; a cache that fit one node now needs a cluster; fan-out on write that was affordable becomes too expensive for high-follower accounts; a synchronous call chain may need to become asynchronous. Equally important, **what does not change:** the API, the data model's core entities, the consistency requirements. The strong signal is naming the first thing that breaks and the specific redesign, rather than "add more servers".

**Covered in:** Chapters 9, 42, 99.

### Q48. "Which non-functional requirement is driving your design?"

**What the interviewer is testing.** Whether your architecture follows from requirements or from habit.

**A strong answer contains.** One or two named drivers with their consequences: "read latency at a 100 to 1 read ratio, which is why there is a cache and a CDN", or "no double booking, which is why the booking path is strongly consistent and synchronous while everything else is asynchronous", or "availability of message delivery during partial failures, which is why messages are persisted before acknowledgement and delivery is at-least-once". Then the **requirements you deliberately deprioritised,** such as "search results may be a few seconds stale". Designs are shaped by their binding constraints, and naming them shows the design is reasoned, not assembled.

**Covered in:** Chapters 2, 6, 97, 101.

## 137.6 Probes: Data Modelling and Storage

### Q49. "Why did you choose a relational database here? Why not NoSQL?" (or the reverse)

**What the interviewer is testing.** Whether the choice follows from access patterns and guarantees, not fashion.

**A strong answer contains.** The **access patterns** (key lookups only, or joins and ad hoc queries?), **consistency and transaction needs** (multi-row invariants such as balances and bookings favour relational transactions), **scale** (does the write volume exceed what a sharded relational database can do comfortably?), and **schema evolution.** For example: "bookings need multi-row transactions and constraints, and their volume fits PostgreSQL with sharding by customer, so relational; tracking events are an append-only, high-volume, key-ordered stream queried by tracking code, so a wide-column store fits better". Acknowledge that the line has blurred (distributed SQL databases, NoSQL stores with transactions), and that operational familiarity is a legitimate factor.

**Covered in:** Chapters 37, 38, 130.

### Q50. "What is your partition key, and why?"

**What the interviewer is testing.** Whether you can choose a key that spreads load, keeps common queries local, and survives skew.

**A strong answer contains.** Three tests applied explicitly. **Distribution:** high cardinality and no dominant values, so load spreads (user ID usually passes; country fails). **Locality:** the most frequent queries should hit one partition (if most queries are "a user's items", partition by user). **Skew:** what happens with the largest key (a celebrity, a huge tenant) and the plan for it (sub-partitioning, special handling). Then the cost: queries that do not include the key become scatter-gather or need a secondary index (Chapter 136, Q29). Also mention time-based keys creating write hot spots on range-partitioned stores (Chapter 136, Q32).

**Covered in:** Chapters 42, 43, 50.

### Q51. "Walk me through your schema and indexes."

**What the interviewer is testing.** Concrete data modelling, not just boxes.

**A strong answer contains.** Tables (or collections) with key columns and types, primary keys chosen deliberately (and identifier generation, Q10), relationships, and **an index for each query pattern you described, justified by that query:** for example, `(customer_id, created_at DESC)` to serve "a customer's shipments, newest first" with an index range scan in order. Mention composite index column order (equality columns first, then range or sort), covering indexes for hot queries, and the write cost of every index. Avoid indexing everything. Show awareness of constraints that enforce invariants (unique constraints, exclusion constraints) because they are concurrency control as well as data quality.

**Covered in:** Chapters 39, 40, 86, 98.

### Q52. "How do you paginate this list?"

**What the interviewer is testing.** Knowledge of why offset pagination fails at scale and on changing data.

**A strong answer contains.** **Offset pagination** (`LIMIT 20 OFFSET 10000`) makes the database read and discard all skipped rows, so deep pages get slower, and when items are inserted or deleted between requests, users see duplicates or miss items. **Cursor (keyset) pagination** uses the last item's sort key: `WHERE (created_at, id) < (:lastCreatedAt, :lastId) ORDER BY created_at DESC, id DESC LIMIT 20`, served by an index, constant cost per page, stable under inserts. The cursor is opaque to clients (encoded), includes a tie-breaker for uniqueness, and cannot jump to an arbitrary page, which is usually acceptable for feeds and lists. For sharded data, each shard paginates by cursor and results are merged, with a composite cursor.

**Covered in:** Chapters 39, 69, 98.

### Q53. "A partition you did not expect becomes hot. What do you do now, and next time?"

**What the interviewer is testing.** Operational response plus design learning.

**A strong answer contains.** **Now:** identify the hot key (per-key metrics or sampling), absorb reads with caching and request coalescing, throttle or isolate the offending tenant if the heat is abusive, and split or move the partition if the store supports it. **Next time:** design the key to spread writes (add a sub-key or salt for known hot entities), detect hot keys automatically with alerts, support moving tenants (directory-based placement), and keep headroom on partitions. Distinguish read heat (caching solves most of it) from write heat (needs sharded counters, buffering, or a different data model).

**Covered in:** Chapters 42, 136.

### Q54. "How would you store and query time-series events, such as tracking scans?"

**What the interviewer is testing.** Matching storage to an append-heavy, time-ordered workload.

**A strong answer contains.** Append-only writes, queries mostly "events for entity X, ordered by time" and "aggregates over time windows". Options: a **relational table partitioned by time** (pruning, cheap retention by dropping partitions) with an index on `(entity_id, event_time)`; a **wide-column store** with partition key entity ID and clustering key time, which suits per-entity reads at high write volume; a **time-series database** for metrics-style aggregation. Mention retention and tiering (hot recent data, cold archived data in columnar files), compression, and avoiding time-prefixed keys on range-partitioned stores. Choose per query pattern.

**Covered in:** Chapters 38, 43, 77.

### Q55. "How do you support full-text search over this data?"

**What the interviewer is testing.** Whether you separate the system of record from derived indexes and keep them in sync.

**A strong answer contains.** A **dedicated search engine** (Elasticsearch or OpenSearch class) as a derived index, not the source of truth. Population via **change data capture or the outbox** stream, so every committed change reaches the index, with idempotent indexing by document version so replays and reordering are harmless. Acceptance of **index lag** (seconds), with read-your-writes handled where needed (for example, showing the newly created item from the primary store on the creator's screen). Full reindexing via a new index and an alias switch. Explicitly reject dual writes from the application to the database and the index, which diverge on partial failure.

**Covered in:** Chapters 52, 56, 120.

### Q56. "A user asks you to delete all of their data. How does your system do that?"

**What the interviewer is testing.** Awareness that data spreads into caches, logs, indexes, analytics, backups, and events.

**A strong answer contains.** An **inventory of where personal data lives** (primary stores, replicas, caches, search indexes, analytics warehouses, event logs, backups, third parties). A **deletion workflow** (a saga) that fans out a deletion request to every owner, tracks completion, and retries. Techniques for the hard places: **crypto-shredding** for immutable logs and backups (delete the per-user key), compacted topics with tombstones, retention limits on raw logs, and keeping personal data out of events where possible (Chapter 136, Q62). Verification and audit that the deletion completed within the legal deadline. Design consequence: data minimisation at the start makes this far cheaper.

**Covered in:** Chapters 58, 59, 68.

### Q57. "How do you change the schema without downtime?"

**What the interviewer is testing.** Expand and contract discipline with rolling deployments.

**A strong answer contains.** The **expand, migrate, contract** sequence: add the new column or table (nullable, no locking rewrite), deploy code that writes both old and new, backfill existing rows in small batches, switch reads to the new structure, stop writing the old, and finally drop it. Each step is backward compatible with the previous code version, because during a rolling deploy two versions run at once. Watch for operations that lock tables (adding a column with a volatile default on old database versions, adding an index without `CONCURRENTLY` in PostgreSQL) and for long backfills overloading replicas. The same discipline applies to event schemas and APIs.

**Covered in:** Chapters 37, 40, 98.

### Q58. "Where do you store images, videos, and large attachments?"

**What the interviewer is testing.** Separation of blob storage from metadata.

**A strong answer contains.** **Object storage** for the bytes, with the database holding only metadata and the object key. **Direct uploads** from clients to object storage via pre-signed URLs, so large payloads bypass application servers. Asynchronous processing (thumbnails, transcoding, virus scanning) triggered by upload events. Delivery through a **CDN**, with signed URLs or cookies for private content. Content-addressed keys for deduplication where useful. Lifecycle rules for moving old objects to cheaper storage classes. The reason: databases are poor at large blobs (backup size, replication bandwidth, buffer cache pollution), and object stores are built for exactly this.

**Covered in:** Chapters 32, 104, 110.

### Q59. "Normalise or denormalise?"

**What the interviewer is testing.** Whether you can reason about read cost versus write cost and consistency.

**A strong answer contains.** Normalisation keeps one copy of each fact, so writes are simple and consistent and reads need joins. Denormalisation copies data into the shape reads need, so reads are fast and writes must update every copy, which in a distributed system means asynchronous propagation and temporary inconsistency. **The answer depends on the read/write ratio and the tolerance for staleness:** keep the system of record normalised, and build denormalised read models (CQRS projections, caches, search documents) for hot read paths, updated from change events. Note that joins across shards are expensive, so sharded systems denormalise more by necessity.

**Covered in:** Chapters 37, 38, 57.

### Q60. "How do you model the follow graph for 500 million users?"

**What the interviewer is testing.** Modelling many-to-many relationships for both directions of access at scale.

**A strong answer contains.** Two access patterns: "whom does X follow" and "who follows X". **Store edges twice,** in a following table partitioned by follower and a followers table partitioned by followee, written together (asynchronously reconciled if they live on different partitions). Counts (followers, following) as separate counters, not `COUNT(*)`. Celebrity accounts with tens of millions of followers make the followers list a hot, very large partition; page through it with cursors and sub-partition large lists. Graph databases are an option for multi-hop queries ("friends of friends"), but one-hop access at this scale is usually served from a partitioned key-value or wide-column store, with Facebook's TAO an often-cited example of a graph-shaped cache over a sharded database. In a federated network such as Bluesky (Chapter 114), each follow is instead a record in the follower's own repository, and the "who follows X" direction is built by indexers that aggregate across servers.

**Covered in:** Chapters 42, 105, 114.

## 137.7 Probes: Scaling and Performance

### Q61. "Traffic grows ten times overnight. What breaks first?"

**What the interviewer is testing.** Whether you can find the bottleneck in your own design.

**A strong answer contains.** A walk along the request path, tier by tier, with the **component that has the least headroom and the least elasticity:** usually the primary database (writes, connections), then shared dependencies (a rate-limited third-party API, a single Redis node holding a hot key), then anything with fixed capacity (partition counts, connection limits, thread pools). Stateless tiers autoscale, but **autoscaling has lag** (minutes), so a sudden tenfold increase hits them too. Then the immediate response (shed low-priority work, serve stale cached data, rate limit, queue writes) and the structural response (shard the database, add read replicas, move work asynchronous). Mention that connection counts grow with instance count, so scaling the application tier out can itself exhaust database connections, which is why connection poolers exist.

**Covered in:** Chapters 9, 21, 62, 99.

### Q62. "Where would you add caching, and what exactly would you cache?"

**What the interviewer is testing.** Precise caching decisions with invalidation thought through.

**A strong answer contains.** Caching **at each layer for a reason:** CDN for public, shareable responses; application-level cache (Redis) for hot objects keyed by ID; in-process cache for small, very hot, rarely changing data (configuration, reference data); database buffer cache by default. For each cache: **the key, the value, the TTL and its justification, the invalidation strategy** (TTL only, explicit invalidation on write, or event-driven), and the **failure behaviour** (what happens on a cold cache). Name what you would not cache (per-user data with low reuse, data that must be strictly current) and the race conditions of cache-aside (Chapter 136, Q43).

**Covered in:** Chapters 32, 33, 34.

### Q63. "How do you make this service stateless, and why does it matter?"

**What the interviewer is testing.** Understanding of where state lives and why that enables scaling and resilience.

**A strong answer contains.** Moving **session state to a shared store** (Redis) or into signed tokens on the client; **files to object storage;** in-flight work to durable queues; in-memory caches demoted to optimisations whose loss is harmless. The benefits: any instance can serve any request, so the load balancer needs no stickiness, instances can be added or killed freely, deployments are rolling restarts, and autoscaling works. The cost: every request may need a round trip to the state store, which must itself be scalable and highly available. Name the components that remain stateful deliberately (WebSocket gateways, collaboration servers holding a document, databases) and how they handle failure.

**Covered in:** Chapters 21, 23, 24.

### Q64. "Read replicas or sharding?"

**What the interviewer is testing.** Whether you know which problem each solves.

**A strong answer contains.** **Read replicas scale reads,** not writes, and introduce replication lag that the application must handle (read-your-writes, monotonic reads). They suit read-heavy workloads where the write volume and the dataset fit one primary. **Sharding scales writes and data size,** at the cost of cross-shard queries, cross-shard transactions, resharding, and operational complexity. Order of operations: tune queries and indexes, add caching, add replicas, and shard only when write throughput or dataset size requires it, choosing a partition key from the access patterns. Most systems that shard also keep replicas per shard for availability. And before either, scaling the primary vertically is often the cheapest year of headroom available.

**Covered in:** Chapters 22, 42, 47, 99.

### Q65. "How would you reduce p99 latency?"

**What the interviewer is testing.** Knowledge of where tail latency comes from.

**A strong answer contains.** Measure first: which hop contributes the tail (traces). Then techniques matched to causes: **fewer sequential round trips** (parallelise independent calls, batch, co-locate data); **remove queueing** (lower utilisation, concurrency limits, separate pools for slow work); **hedged requests** for fan-out (Chapter 136, Q30); **caching** for repeated work; **timeouts tuned to the distribution;** garbage collection tuning or allocation reduction for JVM pauses; avoiding cold starts and connection setup (connection pooling, keep-alive, TLS session resumption); and **moving work off the request path** (asynchronous processing). Note that averages hide the tail and that user-facing latency is amplified by page fan-out.

**Covered in:** Chapters 7, 65, 72.

### Q66. "How would you make this multi-region?"

**What the interviewer is testing.** Whether you understand data placement, consistency across regions, and failover.

**A strong answer contains.** Motivation (latency for global users, survival of a region loss, data residency). **Stateless tiers replicate trivially;** data is the hard part. Options: **active-passive** (one region writes, others replicate asynchronously and take over on failure; simple, with RPO greater than zero), **active-active with data partitioned by home region** (each user's data written in one region; avoids conflicts), and **active-active with multi-leader or consensus** (conflict resolution or cross-region latency on writes). Routing (geo DNS or anycast), cache invalidation across regions (Chapter 136, Q51), and capacity for failover (Chapter 136, Q91). Choose per data type, as in Chapter 136, Q9.

**Covered in:** Chapters 14, 15, 45, 48.

### Q67. "Push or pull?"

**What the interviewer is testing.** Reasoning about fan-out direction for feeds, notifications, presence, and data sync.

**A strong answer contains.** **Push** delivers immediately and does work proportional to recipients at write time, wasted on recipients who never look; **pull** does work at read time, only for active readers, with polling cost and latency. The decision depends on the read/write ratio per entity and the fan-out size: push for small audiences and latency-sensitive updates (chat), pull for huge audiences or rarely read data, and **hybrids** where the distribution is skewed (feeds, Q5). For connections, long polling, Server-Sent Events, and WebSockets are push transports, with different costs. For consumers of data, pull-based logs isolate slow consumers (Chapter 136, Q63).

**Covered in:** Chapters 55, 73, 74, 105.

### Q68. "How do you handle a flash crowd, such as a product launch or breaking news?"

**What the interviewer is testing.** Planning for spikes that autoscaling cannot follow.

**A strong answer contains.** **Pre-scaling** for known events; **caching at the edge** with short TTLs and request coalescing so identical requests collapse; **static or pre-rendered pages** for the hottest content; a **virtual waiting room** or queue for transactional flows (ticketing, checkout), admitting users at a rate the backend can handle; **load shedding by priority** for unexpected spikes; **graceful degradation** (turning off expensive features); and protection of shared dependencies with rate and concurrency limits. Mention that autoscaling reacts in minutes while spikes arrive in seconds, so headroom matters.

**Covered in:** Chapters 32, 62, 124.

### Q69. "What does your load balancer do, and which algorithm would you use?"

**What the interviewer is testing.** Understanding beyond "a load balancer goes here".

**A strong answer contains.** **Layer 4 versus layer 7:** connection-level forwarding (fast, protocol-agnostic) versus request-level routing (path routing, header inspection, per-request balancing for HTTP/2 and gRPC, Chapter 136, Q79). Algorithms: round robin (fine for uniform requests), **least outstanding requests** (better for variable request costs), power of two random choices (near-optimal with little state), and consistent hashing (for affinity, such as cache locality or session stickiness). Health checks, connection draining for deploys, slow start for new instances (so a cold instance is not flooded), and the load balancer's own redundancy.

**Covered in:** Chapters 29, 30.

### Q70. "How would you cut the infrastructure cost of this design by 40 percent?"

**What the interviewer is testing.** Cost awareness as an engineering dimension.

**A strong answer contains.** Find where the money goes first (compute, storage, egress, managed services), then levers per category: **right-size** over-provisioned instances and raise utilisation targets with better autoscaling; **tier storage** (move cold data to cheaper classes, compress, shorten retention, drop unused indexes and replicas); **cut egress** with CDN offload, compression, and keeping chatty services in one zone; **cache** to avoid expensive recomputation; **use spot or preemptible capacity** for batch and interruptible work; **reduce sampling and retention** in observability, which is often a surprisingly large line item. State what each saving risks (lower headroom, slower restores) so the trade is explicit.

**Covered in:** Chapters 75, 77, 79, 101.

## 137.8 Probes: Reliability and Failure

### Q71. "Pick any box in your diagram. What happens when it dies?"

**What the interviewer is testing.** Systematic failure analysis of your own design.

**A strong answer contains.** For the chosen component: **detection** (health checks, heartbeats, timeouts), **impact while it is down** (which requests fail, which degrade, which are unaffected), **recovery** (failover to a replica, restart, rebalancing), **data at risk** (anything acknowledged but not durable), and **the recovery's side effects** (cold caches, reconnect storms, replay load). Do it for stateless services (trivial: the load balancer routes around), stateful ones (replication and failover), queues (durability and redelivery), and caches (database protection). A strong candidate volunteers this before being asked and identifies the components where the answer is weakest.

**Covered in:** Chapters 11, 13, 100.

### Q72. "How do you prevent a cascading failure?"

**What the interviewer is testing.** Knowledge of the resilience toolkit and why each tool is needed.

**A strong answer contains.** The mechanism of cascades (a slow dependency consumes threads upstream, overload moves to survivors, retries multiply load) and the corresponding defences: **timeouts** with deadline propagation, **bounded retries with backoff, jitter, and budgets,** **circuit breakers,** **bulkheads** isolating resource pools, **load shedding and admission control,** **rate limits** per client, and **graceful degradation** with fallbacks. Also capacity headroom so a failed peer's load does not overload the rest. Tie each to a failure it prevents (Chapter 136, Q67 to Q74).

**Covered in:** Chapters 13, 60, 61, 62.

### Q73. "Your primary database fails. Walk me through the next sixty seconds."

**What the interviewer is testing.** A concrete, time-ordered understanding of failover.

**A strong answer contains.** **Detection** (seconds: missed heartbeats confirmed by a quorum of monitors), **fencing** the old primary so it cannot accept writes if it is merely partitioned, **choosing the most up-to-date replica** and promoting it, **redirecting clients** (DNS, a proxy, or a virtual IP; connection pools must drop and reconnect), **in-flight transactions fail** and must be retried by idempotent clients, **writes in the replication lag may be lost** with asynchronous replication, and **the new primary's cache is cold,** so latency is elevated for a while. Then follow-ups: the old primary must be rebuilt as a replica, and any unreplicated writes reconciled (Chapter 136, Q13). Mention that the failover should be tested regularly, because untested runbooks fail.

**Covered in:** Chapters 44, 48.

### Q74. "A message is delivered twice. What happens in your system?"

**What the interviewer is testing.** Whether idempotency is built in or assumed.

**A strong answer contains.** A statement that **at-least-once delivery is the norm** (retries, rebalances, redeliveries), so every consumer is designed for duplicates: **natural idempotency** (set state to X, apply version N only if current is N minus 1), **deduplication by message ID** with a retention window longer than the redelivery horizon (Chapter 136, Q40), or **transactional processing** storing offsets with effects. For external side effects, an idempotency key to the provider. Then walk through a concrete consumer in your design and show what a duplicate does: nothing harmful.

**Covered in:** Chapters 20, 53, 56.

### Q75. "A downstream dependency becomes very slow. What does your service do?"

**What the interviewer is testing.** Little's law intuition and protective patterns.

**A strong answer contains.** The danger: slowness is worse than failure because it **holds resources** (Chapter 136, Q72). Defences: **a timeout** set from the dependency's latency distribution; **a bulkhead** so calls to it cannot consume every thread; **a circuit breaker** to fail fast once it is known to be slow; **a fallback** (cached value, default, degraded feature); and **asynchronous decoupling** where the call is not needed for the response. Also signalling back to the caller: fail fast with a clear error rather than making them wait.

**Covered in:** Chapters 8, 60, 61.

### Q76. "How do you deploy changes safely?"

**What the interviewer is testing.** Operational maturity: change is the main cause of outages.

**A strong answer contains.** **Progressive delivery:** canary to a small fraction with automated comparison of error rates and latency against the baseline, then staged rollout by zone and region, with **automatic rollback.** **Backward-compatible changes** (expand and contract for schemas and APIs), so old and new versions coexist during a rolling deploy. **Feature flags** to decouple deploy from release and to provide a kill switch. **Configuration changes treated like code** (Chapter 136, Q76). Connection draining for stateful tiers. And the ability to roll back quickly, tested.

**Covered in:** Chapters 13, 64.

### Q77. "An entire region goes down. What happens?"

**What the interviewer is testing.** Disaster recovery thinking: RPO, RTO, and capacity.

**A strong answer contains.** **Routing** away from the region (health-checked DNS or anycast, with the caveats of client caching, Chapter 136, Q78); **data:** what was replicated synchronously (no loss) versus asynchronously (seconds of loss, reconciled later), and which data had its primary in the failed region (promotion elsewhere); **capacity** in surviving regions to absorb the load (Chapter 136, Q91); **degradation** of features that depended on region-local data; and **failback** after recovery, which is often riskier than failover. Name the RPO and RTO your design achieves and what they cost.

**Covered in:** Chapters 10, 12, 48.

### Q78. "How do you know your system is healthy? What would you alert on?"

**What the interviewer is testing.** Observability tied to user experience.

**A strong answer contains.** **Service level indicators** that reflect users (availability and latency of key operations, measured at the edge), **SLOs** on them, and **burn-rate alerts** on the error budget (Chapter 136, Q90). Alert on symptoms users feel, investigate with causes (CPU, queue depth, replication lag, consumer lag) on dashboards rather than paging on each. Plus specific alerts for silent failures: queue lag growing, dead-letter volume, certificate expiry, replication without synchronous acknowledgement. Logs, metrics, and traces connected by trace ID.

**Covered in:** Chapters 10, 64, 65.

### Q79. "How does your system handle backpressure?"

**What the interviewer is testing.** Bounded queues and flow control across components.

**A strong answer contains.** **Every queue and buffer is bounded,** and each has a defined behaviour when full: block the producer (only where the producer can wait), reject with a retryable error (the usual answer at service boundaries, with `Retry-After`), drop by policy (ephemeral data), or spill to durable storage. Pull-based consumption (Kafka) lets consumers set their own pace. Propagate pressure upstream rather than absorbing it in unbounded memory. Monitor queue depth and age, not just size.

**Covered in:** Chapters 8, 53, 55.

### Q80. "Latency spiked at 14:05 in production. How do you investigate?"

**What the interviewer is testing.** A methodical debugging approach.

**A strong answer contains.** **Scope** (which endpoints, regions, customers; all or some?), **correlate with changes** (deploys, configuration pushes, traffic shifts, dependency incidents at 14:05), **follow the request path** with traces to find which hop grew, then **resource signals** on that hop (saturation, errors, garbage collection, connection pools, database locks and slow queries). Mitigate first (roll back, shift traffic, shed load), then find the root cause. Afterwards, a blameless postmortem with action items that prevent the class of problem, not only the instance.

**Covered in:** Chapters 64, 65.

### Q81. "How would you test this design for failure?"

**What the interviewer is testing.** Whether resilience is verified rather than assumed.

**A strong answer contains.** **Load tests** beyond expected peak, including the recovery phase; **failure injection** in staging and controlled production experiments (kill instances, add latency to dependencies, partition the network, fail a zone), as Netflix popularised with chaos engineering; **game days** where teams practise failovers and runbooks; **testing the fallbacks** themselves; and verifying alerts fire. Each experiment states a hypothesis ("losing one cache node raises database load by under 30 percent") and a blast radius limit.

**Covered in:** Chapters 13, 48.

### Q82. "What is the single point of failure in your design?"

**What the interviewer is testing.** Honest self-critique.

**A strong answer contains.** A real answer, not "none": typically the primary database for a key entity, a configuration or discovery service, the identity provider, DNS, a single third-party provider, or the deployment pipeline. For each, its mitigation (replication with failover, caching of last good state, a secondary provider, cells) and **what remains** (for example, correlated failure across replicas from a bad change). Interviewers reward candidates who find their own weaknesses before being shown them.

**Covered in:** Chapters 1, 10, 13.

## 137.9 Probes: Consistency and Correctness

### Q83. "What consistency does this system need, and where?"

**What the interviewer is testing.** Per-operation consistency decisions.

**A strong answer contains.** A classification of the system's operations: **strongly consistent** where a stale read or a conflict causes irreversible harm (payments, inventory decrements, bookings, uniqueness of usernames); **read-your-writes** where a user would be confused by not seeing their own change (profile edits, posted comments); **eventually consistent** where staleness is harmless (counts, feeds, search, recommendations). Then the mechanisms that deliver each, and their latency or availability costs (Chapter 136, Q9 and Q10). The weak answer picks one model for the whole system.

**Covered in:** Chapters 14, 17, 18, 19.

### Q84. "How do you prevent double booking (or overselling)?"

**What the interviewer is testing.** Concurrency control placed where it works.

**A strong answer contains.** The race (two requests check availability, both see it free, both book). Fixes **at the data store,** which all instances share: a **conditional update** (`UPDATE ... WHERE status = 'AVAILABLE'`, check the affected row count), a **unique or exclusion constraint** that rejects the second write, **pessimistic locking** for short critical sections, or **optimistic concurrency** with versions where contention is low. **Holds with expiry** to bridge user think time without holding locks. Rejection of in-process locks across a fleet (Chapter 136, Q11) and of distributed locks without fencing for correctness (Chapter 136, Q15).

**Covered in:** Chapters 16, 51, 124.

### Q85. "How do you keep the cache consistent with the database?"

**What the interviewer is testing.** Understanding that perfect consistency is not available and which races matter.

**A strong answer contains.** The chosen pattern (usually cache-aside with delete-on-write), its known race (stale set after concurrent read and write, Chapter 136, Q43), and mitigations: short TTLs as a bound, versioned writes, leases, event-driven invalidation from CDC, and delete rather than update on write. Where strict consistency is needed, bypass the cache for that read or use read-through with versioning. State the staleness bound your design achieves.

**Covered in:** Chapters 33, 34.

### Q86. "How do you keep the search index (or any derived store) in sync?"

**What the interviewer is testing.** Derived data pipelines done correctly.

**A strong answer contains.** **One source of truth;** derived stores updated from its **change stream** (CDC or outbox), never by dual writes. **Idempotent, version-aware updates** so retries and reordering do not regress data. **Monitoring of lag** and a **rebuild path** (reindex from the source into a new index, switch an alias). Acceptance of brief staleness and how the product handles it.

**Covered in:** Chapters 52, 56, 57.

### Q87. "Two users edit the same record at the same time. What happens?"

**What the interviewer is testing.** Conflict detection and resolution choices.

**A strong answer contains.** Options with their user experience: **last write wins** (simple, silently loses one edit), **optimistic concurrency** (each edit carries the version it was based on; the second save gets a conflict and must merge or retry, the usual choice for forms), **pessimistic locking or check-out** (one editor at a time; suits long edits of documents in some domains), and **merge** (field-level merges or real-time collaborative techniques, Q37). For distributed replicas, version vectors or CRDTs. Choose per entity based on how often conflicts occur and how costly a lost edit is.

**Covered in:** Chapters 16, 45, 126.

### Q88. "How do you guarantee ordering?"

**What the interviewer is testing.** Precision about what order is needed and at what scope.

**A strong answer contains.** Clarify **the scope of order needed:** almost always per entity (per user, per conversation, per shipment), not global. Then mechanisms: **partitioning by that key** so one log orders it (Kafka partitions), **a single writer or sequencer per key** assigning sequence numbers, **versions** in events so consumers can detect and reject out-of-order or duplicate events. The pitfalls: producer retries without idempotence, multiple producers per key, repartitioning (Chapter 136, Q8), and parallel consumers. Global ordering is expensive and almost never required.

**Covered in:** Chapters 18, 53.

### Q89. "Can you guarantee exactly-once processing?"

**What the interviewer is testing.** Precise understanding of delivery semantics.

**A strong answer contains.** **Exactly-once delivery over an unreliable network is impossible;** what systems achieve is **effectively-once processing:** at-least-once delivery combined with idempotent or transactional effects. Within Kafka, transactions provide exactly-once for read-process-write between topics; outside it, the consumer must store offsets atomically with its effects or make effects idempotent (Chapter 136, Q39). External side effects such as emails depend on the provider's idempotency (Chapter 136, Q65). State the guarantee your design gives at each boundary.

**Covered in:** Chapters 20, 53.

### Q90. "How do you perform a transaction across two services?"

**What the interviewer is testing.** Distributed transaction trade-offs.

**A strong answer contains.** First, **question the boundary:** if two services must change atomically, maybe the data belongs together. Otherwise: **two-phase commit** (atomic, but blocking on coordinator failure and holding locks across services, rarely used across microservices, Chapter 136, Q36); **sagas** with compensating actions, orchestrated or choreographed, with durable state, idempotent steps, and handling of the lack of isolation (Chapter 136, Q37 and Q38); and the **outbox** to make each service's local change and its event atomic. Walk through one concrete failure and compensation in your design.

**Covered in:** Chapters 52, 59.

## 137.10 Probes: Security, Operations, and Evolution

### Q91. "How do you authenticate and authorise requests?"

**What the interviewer is testing.** Practical identity and access design end to end.

**A strong answer contains.** **Authentication** at the edge: OAuth2 and OpenID Connect for users (short-lived access tokens, refresh tokens), API keys or client credentials for integrations, mTLS between services. **Authorisation** in the service that owns the resource, checking the specific object ("may this user read this shipment?"), not just the role; avoid trusting internal headers blindly (Chapter 136, Q83). Token revocation strategy (Chapter 136, Q81). Least privilege for service identities, and audit logs for sensitive actions.

**Covered in:** Chapters 66, 67, 68.

### Q92. "How do you protect the system from abuse and denial of service?"

**What the interviewer is testing.** Layered defence thinking.

**A strong answer contains.** Layers: **network and edge** (DDoS protection, CDN absorption, anycast, WAF rules); **rate limiting** per IP, per key, and per user with cost-based limits for expensive endpoints; **authentication** before expensive work; **cheap rejection** paths; **bot detection** and challenges for sensitive flows (sign-up, checkout); **resource limits** (request size, query complexity for GraphQL, timeouts); and **business-level protections** (purchase limits, fraud scoring). Make abuse expensive for the attacker and cheap for you.

**Covered in:** Chapters 32, 62, 66, 71.

### Q93. "How do you handle secrets and encryption?"

**What the interviewer is testing.** Basic security hygiene at system level.

**A strong answer contains.** **Encryption in transit** everywhere (TLS at the edge, mTLS internally), **encryption at rest** with keys in a key management service, **envelope encryption** (data keys encrypted by master keys) for large data, field-level encryption for especially sensitive data (card numbers, identity documents) with tokenisation where possible. **Secrets in a secret manager,** injected at runtime, never in code or images, rotated automatically, with short-lived credentials preferred. Access audited. Certificate lifecycle monitored (Chapter 136, Q82).

**Covered in:** Chapters 67, 68.

### Q94. "How do you version this API and evolve it without breaking clients?"

**What the interviewer is testing.** Compatibility discipline.

**A strong answer contains.** **Additive changes are compatible** (new optional fields, new endpoints); removing or renaming fields and changing meanings are breaking. Clients must ignore unknown fields (tolerant reader). For breaking changes: a **new version** (URL path or header) run in parallel with the old, with a deprecation period, usage monitoring per client, and communication. For gRPC and protobuf, never reuse field numbers. For GraphQL, deprecate fields and evolve the schema without versions. Same rules for event schemas (Chapter 136, Q66).

**Covered in:** Chapters 69, 70, 71.

### Q95. "The product team wants to add feature X next quarter. How does your design accommodate it?"

**What the interviewer is testing.** Extensibility and whether your boundaries are in the right places.

**A strong answer contains.** Show where the feature attaches: a new consumer of existing events (often the cheapest extension in an event-driven design), a new field in an existing entity, or a new service owning a new concept. Identify **what would need to change** (a data model that cannot represent the feature, a partition key that no longer fits the new access pattern) and be honest about it. In code, the same idea appears as Strategy and Adapter (Chapters 83 and 84) placed at the seams where variation is expected. Extensibility comes from clear ownership boundaries and published events, not from speculative generality built in advance.

**Covered in:** Chapters 56, 81, 83, 84, 101.

### Q96. "Would you build this as a monolith or as microservices?"

**What the interviewer is testing.** Judgement about organisational and technical trade-offs.

**A strong answer contains.** The real drivers: **team size and independence** (microservices let many teams deploy independently), **differing scaling or reliability needs** per component, and **operational maturity** (microservices need observability, deployment automation, and handling of distributed failures). For a new product with one team, a **modular monolith** with clear internal boundaries is usually right, with extraction of services when a boundary has proven stable and has a reason to scale or deploy separately. Note the costs of premature splitting: network calls instead of function calls, distributed transactions, and a distributed monolith if boundaries are wrong.

**Covered in:** Chapters 25, 26, 132.

### Q97. "What would you improve if you had more time?"

**What the interviewer is testing.** Whether you know your design's limits and priorities.

**A strong answer contains.** Two or three specific, prioritised items tied to risks or requirements you deferred: "multi-region active-active for the booking path, because today a region loss means minutes of write unavailability", "a reconciliation job between the ledger and the processor", "tail-latency work on the fan-out". Each with why it matters and roughly what it would take. Generic lists ("add monitoring, add security") are a weak signal.

**Covered in:** Chapter 101.

### Q98. "Summarise the trade-offs you made."

**What the interviewer is testing.** Explicit, defensible decisions.

**A strong answer contains.** A short list of decisions, each with **what was gained, what was given up, and why that was right for these requirements:** "eventual consistency for feeds, gaining availability and cheap reads, accepting a few seconds of staleness"; "fan-out on write for most users, gaining fast reads at the cost of write amplification, with pull for celebrities"; "PostgreSQL sharded by customer, gaining transactions within a customer, at the cost of cross-customer queries going through a separate analytics store". Mention what would make you revisit each decision.

**Covered in:** Chapters 12, 101, 132.

### Q99. "How would you migrate from the existing legacy system to your design?"

**What the interviewer is testing.** Realism about change in running systems.

**A strong answer contains.** **Incremental migration** rather than a big-bang rewrite: the **strangler fig** pattern (route specific functionality to the new system through a facade or gateway, one slice at a time), **data migration** with change data capture, backfill, verification, and cutover per slice (Chapter 136, Q28), **shadow traffic** to compare old and new responses before switching, **feature flags** for gradual rollout, and **rollback** at every step. Plan for running both systems in parallel for a long time, with clear ownership of each piece of data at any moment.

**Covered in:** Chapters 26, 28, 42.

### Q100. "Which part of your design are you least confident about?"

**What the interviewer is testing.** Self-awareness and senior judgement.

**A strong answer contains.** A specific component and the specific uncertainty ("the hot-key behaviour of the timeline cache for celebrity posts; my estimate assumed a uniform follower distribution, and real distributions are heavily skewed"), **how you would reduce the uncertainty** (a load test with production-like skew, a prototype, data from existing systems), and **the fallback plan** if it proves wrong. This is the question that most distinguishes senior candidates: confident about the parts that are standard, precise about the parts that are risky, and with a plan to find out.

**Covered in:** Chapters 99, 101.

## 137.11 Running a Mock Interview With This Chapter

Practising alone builds knowledge; practising with another person builds the skill the interview actually measures. A workable routine:

| Step | Interviewer does | Candidate does |
|---|---|---|
| 1 | Picks a prompt from Q1 to Q40 and gives only its first line | Clarifies, states assumptions with numbers |
| 2 | Answers clarifications briefly; says nothing else for ten minutes | Estimates, sketches API, data model, and high-level design |
| 3 | Asks three probes from Q41 to Q100 that fit the design | Defends, adjusts, names trade-offs |
| 4 | Picks one box and asks Q71 ("what happens when it dies?") | Walks detection, impact, recovery, data at risk |
| 5 | Scores against the rubric in Section 137.1 | Writes down the one probe that went worst and reads its chapter |

For low-level design rounds, run the same routine with the LLD case studies: Parking Lot, ATM, Hotel Booking, Library Management, BookMyShow, Chess, Snake Game, Elevator, Vending Machine, and Food Delivery (Chapters 87 to 96), probing for class responsibilities (Chapters 80 and 81), the patterns used (Chapters 82 to 85), the diagrams (Chapter 86), and what happens to in-process concurrency control once the design runs on more than one machine (Chapter 136, Q11). Swap roles each session. Playing interviewer is underrated: choosing probes forces you to see where a design is weak, which is the same skill as finding it in your own. **Work through all forty prompts at least once, and the probes until every answer comes out in under two minutes without notes.**

---

**Next chapter: Chapter 138, Quick Revision Notes.** The whole book compressed into the facts, rules, and numbers worth carrying into an interview or a design review, chapter by chapter, for the final pass before you need them.
