# Chapter 120: Search Engine

## 120.1 Problem Statement

A team builds a general web search engine. Version one is the design most engineers would sketch in ten minutes: a crawler that pulls URLs from one shared queue, four hundred fetcher threads, a document store, and a search cluster that indexes every page it is handed. The target is two billion pages and a p99 query latency of 300 milliseconds.

**In the first week, thirty sites block the crawler's entire IP range.** The queue is FIFO, and one link-heavy page on a small hosting provider enqueued forty thousand URLs from the same host. Four hundred fetchers drained them at **14,000 requests per minute against a server that serves its real users at a few hundred**. To that host, the crawler was a denial of service attack.

**38% of fetched pages are duplicates or near-duplicates.** Session identifiers in URLs, printer-friendly versions, `?sort=asc` and `?sort=desc`, mirrors of the same documentation. And one site's calendar widget generates a "next month" link forever: **eleven million URLs from a single domain, every one of them a valid, unique, empty page.**

**The query "the best way to learn piano" has a p99 of 3.1 seconds.** The posting list for "the" holds 1.9 billion entries, and the engine intersects every term's full list before scoring.

**A full index rebuild takes six days.** So a news event is not searchable for up to a week, and the team's answer, rebuilding more often, would need six times the hardware.

**And the top result for a popular commercial query is a page that repeats the query 400 times in white text on a white background,** because ranking is term frequency weighted by rarity, and the web is not a neutral corpus. It is written by people who want to rank.

**A search engine is four distinct systems that happen to share data: a crawler that must be polite and skeptical, an indexer that must compress, a ranker that must resist manipulation, and a server that must touch the entire corpus within a fraction of a second. Each fails in its own way, and version one failed in all four.**

## 120.2 Why This Problem Exists

**The web is unbounded and adversarial.** There is no list of all pages. You discover them by following links, and some links lead to infinite generated spaces, some to duplicates, and some to content built specifically to deceive your ranking. A crawler that trusts what it finds will drown.

**Every query must consider the whole corpus.** A key-value lookup touches one record. A search for "piano lessons" must, in principle, consider every one of ten billion documents and return the best ten. The only way that fits in 200 milliseconds is to precompute the answer to "which documents contain this word", which is the inverted index, and to split that index across thousands of machines that all answer in parallel.

**Common words make the index lopsided.** Term frequency follows a power law (Zipf's law): a handful of words appear in most documents, and most words appear in very few. The lists you most need to process quickly are the ones that are longest.

**Relevance is not a function anyone can write down.** "Best" depends on the query's intent, the page's quality, its authority, its freshness, and the user's language and location. It has to be learned from data and evaluated continuously, and every signal you use will be gamed.

**And freshness costs money.** Recrawling and reindexing everything daily is prohibitively expensive at this scale, yet a search engine that cannot find yesterday's news is broken for a large class of queries. The design has to spend freshness where it matters.

## 120.3 Real World Analogy

**The index at the back of a textbook.** You do not read the whole book to find where "photosynthesis" is discussed. You look up the word, and the index lists page numbers. An inverted index is exactly this, for ten billion "pages", built by a machine.

Now extend it to a city's library system.

**Scouts** visit bookshops and bring back new books (the crawler). A good scout does not empty one small shop's shelves in an afternoon, does not bring back a second copy of a book the library already has, and recognises a "book" that is just the same page photocopied a thousand times.

**Cataloguers** build the back-of-book index across the whole collection (the indexer). The entry for "the" would run to millions of pages, so nobody bothers to write out those numbers verbatim: they write the gaps between them, which are small.

**The collection is split across two hundred branch libraries** (shards), each with its own index. A question goes to all branches at once; each sends back its ten best books; the central desk merges them (the serving tree). If one branch is slow, the central desk does not wait all day.

**And a reference librarian decides which ten books to hand you first** (the ranker). Not the book that mentions your topic most often, which might be a pamphlet that repeats the word on every line, but the one that other good books cite, that was written recently enough, and that answers what you meant.

## 120.4 Simple Explanation

**A search engine is four pipelines.** Three run offline, continuously; one runs online, per query.

```
OFFLINE (continuous)                                  ONLINE (per query, < 200 ms)

  CRAWL        URL frontier -> fetchers -> raw pages
     |
  PROCESS      parse, extract text and links, detect      user query
               duplicates, detect spam, compute PageRank      |
     |                                                    QUERY UNDERSTANDING
  INDEX        build per-shard inverted indexes,          spell, tokenize, expand
               compress, publish to serving                    |
     |                                                    FAN OUT to every shard
     +---------------> serving index on leaf machines <-- each returns its top k
                                                               |
                                                          MERGE + RE-RANK
                                                               |
                                                          SNIPPETS from doc store
                                                               |
                                                          ten blue links
```

**The inverted index, the one data structure everything depends on:**

```
Documents                         Inverted index (term -> posting list)
  d1: "piano lessons for kids"      piano   -> [d1, d2, d4]
  d2: "learn piano online"          lessons -> [d1, d4]
  d3: "guitar lessons online"       online  -> [d2, d3]
  d4: "piano lessons near me"       guitar  -> [d3]

Query "piano lessons" = intersect(piano, lessons) = [d1, d4]
Then score d1 and d4 and return them in order.
```

**Four decisions shape the whole design:**

| Decision | Choice | Why |
|---|---|---|
| How to split the index | **By document** | Each shard is independent and complete; a query goes to all of them |
| How to rank | **In stages** | Cheap scoring over thousands, expensive scoring over a few hundred |
| How to stay fresh | **Tiers by change rate** | Recrawl news pages in minutes, static pages in weeks |
| How to stay fast | **Cache, replicate, and never wait for the slowest shard** | Tail latency at fan-out dominates |

## 120.5 Technical Deep Dive

### 120.5.1 Requirements

**Functional requirements** (Chapter 5):

- Discover and fetch pages across the public web, respecting `robots.txt`.
- Build a searchable index of page text, titles, anchor text, and metadata.
- Accept a free-text query and return the ten most relevant results, with title, URL, and a snippet showing the query terms in context.
- Support pagination, language and region filters, and phrase queries in quotes.
- Reflect newly published, high-importance pages (news) within minutes; ordinary pages within days to weeks.

**Out of scope** for this chapter: autocomplete, image and video search, ads, and personalisation beyond language and region. Each is a system of its own.

**Non-functional requirements** (Chapter 6):

| Property | Target | Why this number |
|---|---|---|
| Query latency | **p50 under 100 ms, p99 under 300 ms** at the server | Users notice delays well under a second; the network adds more |
| Availability | **99.99%** for queries | Search is the front door; degraded results beat an error page |
| Freshness | News in minutes, popular pages in hours, long tail in weeks | Spend crawl budget where change matters |
| Corpus | **10 billion indexed documents** | Design target for this chapter |
| Politeness | Never exceed a host's crawl budget | Being blocked loses the content permanently |
| Relevance | Measured offline (NDCG) and online (click metrics, A/B tests) | Must not regress silently |

**Consistency is deliberately weak** (Chapter 18). Two users may see slightly different results for seconds while a new index version rolls out. Nobody is harmed, and demanding strong consistency across thousands of index machines would cost availability for no benefit.

### 120.5.2 Back of the envelope

Using the methods of Chapters 75 to 79.

**Corpus storage (Chapter 77):**

```
Documents indexed:            10 billion
Average raw HTML:             100 KB  -> 1 PB raw
Compressed (about 5x):        20 KB   -> 200 TB stored raw pages
Extracted text per doc:       about 10 KB -> 100 TB of text

Inverted index:
  unique terms per doc        ~600
  postings                    10B x 600 = 6 trillion
  docId gap + term freq       ~2 bytes per posting compressed -> ~12 TB
  positions (for phrases)     ~1,500 occurrences x ~1.5 bytes x 10B -> ~22 TB
  total                       ~35 TB, before replication
```

**Crawl rate and bandwidth (Chapters 76 and 79):**

```
Refresh the whole corpus every 30 days:
  10B / (30 x 86,400 s) = ~3,900 pages/s
Plus hot pages recrawled hourly, plus discovery of new pages:
  design for ~10,000 pages/s

Bandwidth: 10,000 x 100 KB = 1 GB/s = ~8 Gbps inbound, sustained

Politeness: at most one request per host every few seconds,
so 10,000 pages/s needs tens of thousands of hosts in flight
at once. The crawler is wide, not deep.
```

**Query load:**

```
Queries per day:              500 million
Average QPS:                  500M / 86,400 = ~5,800
Peak (3x average):            ~17,000 QPS

Result cache hit rate:        assume 40% (head queries repeat heavily)
QPS reaching the index:       ~10,000 at peak
```

**The fan-out multiplier, which is the number that sizes the fleet:**

```
Shard size: 50 million documents   -> 10B / 50M = 200 shards
Index per shard: 35 TB / 200 = ~175 GB
  docId and frequency portion (~60 GB) in RAM, positions on SSD

EVERY query goes to EVERY shard (document partitioning).
So each shard must serve the full ~10,000 QPS, not 10,000 / 200.

One leaf replica sustains ~500 QPS on its shard
  -> 10,000 / 500 = 20 replicas per shard
  -> 200 shards x 20 replicas = 4,000 leaf machines
  -> plus 30% headroom for failures and deploys: ~5,200
```

**This is why caching and tiering matter so much.** A 40% result cache removes 40% of 5,000 machines' work. A small first tier holding the best billion documents, answering most queries without touching the rest, cuts it again. Section 120.5.9 covers both.

**Document store for snippets:** 100 TB of text, replicated three times (Chapter 41), is 300 TB, read only for the ten documents shown per query: 17,000 QPS x 10 = 170,000 point reads per second at peak, which is a key-value workload (Chapter 38).

### 120.5.3 APIs

The public surface is small. The internal surfaces carry the complexity.

```http
GET /search?q=piano+lessons&lang=en&region=GB&start=0&num=10
```

```json
{
  "query": "piano lessons",
  "corrected_query": null,
  "total_estimated": 48200000,
  "results": [
    {
      "url": "https://www.example-music.org/lessons/beginner",
      "title": "Beginner Piano Lessons: Free Course",
      "snippet": "Step by step <b>piano lessons</b> for adults who have never played...",
      "rank": 1
    }
  ],
  "latency_ms": 87,
  "partial": false
}
```

**`partial` is a deliberate part of the contract.** If a shard fails to answer in time, the response is served without it and flagged, rather than delayed or failed (Section 120.5.9).

**The internal leaf API**, called by aggregators over gRPC (Chapter 70):

```protobuf
syntax = "proto3";

message LeafSearchRequest {
  repeated string terms      = 1;   // normalised, after query understanding
  repeated Phrase phrases    = 2;   // terms that must appear adjacently
  string lang                = 3;
  uint32 top_k               = 4;   // e.g. 1000 candidates per shard
  uint32 deadline_ms         = 5;   // the leaf stops and returns what it has
}

message Phrase { repeated string terms = 1; }

message Candidate {
  uint64 doc_id              = 1;
  float  score               = 2;   // first-stage score (BM25 + static rank)
  bytes  features            = 3;   // compact feature vector for re-ranking
}

message LeafSearchResponse {
  repeated Candidate candidates = 1;
  bool  truncated               = 2;  // deadline hit before full evaluation
  uint64 matched_estimate       = 3;
}
```

### 120.5.4 Data model

**Four stores, each shaped by its access pattern.**

**Document store, keyed by reversed URL.** The Bigtable paper's canonical example is exactly this "Webtable": rows keyed by reversed hostname so that pages from one domain sort together, which makes per-site processing a range scan.

```
Row key:   com.example-music.www/lessons/beginner
Columns:
  contents:html    (versioned by crawl timestamp, compressed)
  meta:title, meta:lang, meta:fetch_status, meta:last_fetched
  meta:simhash     (64-bit near-duplicate fingerprint)
  anchor:<source>  (anchor text from each page linking here)
  rank:pagerank, rank:spam_score
```

**URL frontier state**, which the crawler reads and writes constantly:

```sql
CREATE TABLE url_state (
    url_hash        BIGINT PRIMARY KEY,      -- 64-bit fingerprint of normalised URL
    url             TEXT NOT NULL,
    host            TEXT NOT NULL,
    priority        REAL NOT NULL,           -- importance x change rate
    next_fetch_at   TIMESTAMPTZ NOT NULL,
    last_status     SMALLINT,
    content_hash    BIGINT,                  -- detect "fetched, unchanged"
    change_count    INT DEFAULT 0,           -- estimates change frequency
    fetch_count     INT DEFAULT 0
);
-- In practice this lives in a sharded key-value store, partitioned by host
-- so one crawler node owns each host and politeness needs no coordination.
```

**Inverted index segments**, immutable files per shard (Section 120.5.7).

**Link graph**, a compressed adjacency list of roughly ten billion nodes and hundreds of billions of edges, consumed by the offline PageRank job.

### 120.5.5 High level design

```mermaid
graph LR
    subgraph Offline
        F[URL frontier] --> FE[Fetchers]
        FE --> DS[(Document store<br/>reversed URL keys)]
        DS --> P[Processing<br/>parse, dedupe, spam, links]
        P --> LG[(Link graph)]
        LG --> PR[PageRank job]
        P -->|new URLs| F
        P --> IB[Index builders<br/>per shard]
        PR --> IB
        IB --> SEG[(Index segments)]
    end
    subgraph Online
        U[User] --> FR[Frontend]
        FR --> QC[(Result cache)]
        FR --> QU[Query understanding]
        QU --> ROOT[Root]
        ROOT --> AG1[Aggregator]
        ROOT --> AG2[Aggregator]
        AG1 --> L1[Leaf shard 1..N]
        AG2 --> L2[Leaf shard N+1..M]
        ROOT --> RR[Re-ranker]
        RR --> SN[Snippet service]
        SN --> DS
    end
    SEG -.->|publish versions| L1
    SEG -.->|publish versions| L2
```

```
OFFLINE                                         ONLINE

URL frontier --> fetchers --> document store    user -> frontend -> result cache (hit? done)
     ^                           |                          |
     |                       processing                query understanding
     |                 (parse, dedupe, spam,                |
     +---- new URLs ---- extract links)                    ROOT
                                 |                    /      |      \
                      link graph -> PageRank     AGG       AGG      AGG     (one per rack)
                                 |               / | \     / | \    / | \
                         index builders        leaf leaf leaf ... 200 shards x 20 replicas
                         (one per shard)                     |
                                 |                     top 1000 per shard
                       immutable index segments            |
                                 |                  merge -> re-rank top few hundred
                  publish new version to leaves             |
                  (versioned, rolled out gradually)   snippets from document store
                                                           |
                                                      ten results
```

**The boundary between offline and online is the published index version.** Builders produce immutable segments; leaves load a new version in the background and switch atomically. The online path never waits for the offline path, and a bad build can be rolled back by pointing at the previous version.

### 120.5.6 Deep dive 1: the crawler

Section 120.1's first two failures: impoliteness and drowning in duplicates and traps.

**The URL frontier is two layers of queues, not one.** This is the Mercator design (Heydon and Najork), and it separates the two questions a crawler must answer: *what is most important to fetch next* and *whom am I allowed to fetch from right now*.

```
                     new URLs (from processing)
                              |
                     [ URL-seen filter ]  <- Bloom filter (Chapter 49)
                              |
                    PRIORITISER: importance x change rate
                              |
      FRONT QUEUES (by priority):  F1 (highest)  F2  ...  Fk
                              |    biased selection, high priority favoured
                              v
      BACK QUEUES (one per host):  example.com | news.site | blog.host | ...
                              |
      HEAP of hosts keyed by "earliest time I may contact this host again"
                              |
                     fetcher threads take the host at the top of the heap,
                     fetch ONE URL, then push the host back with
                     next_allowed = now + politeness_delay(host)
```

**The heap is what enforces politeness without coordination.** A fetcher can only take a host whose next-allowed time has passed, so no host ever sees more than one request at a time from this crawler node, and the delay adapts to the host.

```java
public class PoliteFrontier {

    private record HostSlot(String host, Instant nextAllowed) {}

    private final Map<String, Deque<String>> backQueues = new HashMap<>();
    private final PriorityQueue<HostSlot> ready =
            new PriorityQueue<>(Comparator.comparing(HostSlot::nextAllowed));
    private final RobotsCache robots;
    private final Clock clock;

    public PoliteFrontier(RobotsCache robots, Clock clock) {
        this.robots = robots;
        this.clock = clock;
    }

    /** Called when the prioritiser releases a URL from a front queue. */
    public synchronized void enqueue(String url, String host) {
        Deque<String> q = backQueues.get(host);
        if (q == null) {
            q = new ArrayDeque<>();
            backQueues.put(host, q);
            ready.add(new HostSlot(host, clock.instant()));   // new host: eligible now
        }
        q.addLast(url);
    }

    /** Returns the next URL that may be fetched now, or empty if none is due. */
    public synchronized Optional<String> next() {
        HostSlot slot = ready.peek();
        if (slot == null || slot.nextAllowed().isAfter(clock.instant())) {
            return Optional.empty();                         // nobody is due yet
        }
        ready.poll();
        // The host is now IN FLIGHT: it is out of the heap, so no other fetcher
        // can take it. Its queue stays registered, so enqueue() cannot re-add it.
        return Optional.ofNullable(backQueues.get(slot.host()).pollFirst());
    }

    /** Called after a fetch completes, with how long the server took. */
    public synchronized void release(String host, Duration responseTime) {
        Deque<String> q = backQueues.get(host);
        if (q == null) return;
        if (q.isEmpty()) {
            backQueues.remove(host);       // refilled from the front queues later
            return;
        }
        // Adaptive delay: wait a multiple of the server's own response time,
        // and never less than robots.txt Crawl-delay or a floor.
        Duration delay = max(robots.crawlDelay(host),
                             max(Duration.ofSeconds(1), responseTime.multipliedBy(10)));
        ready.add(new HostSlot(host, clock.instant().plus(delay)));
    }

    private static Duration max(Duration a, Duration b) { return a.compareTo(b) >= 0 ? a : b; }
}
```

**The adaptive delay is the subtle part.** Waiting ten times the server's response time means a fast, well-provisioned site is crawled quickly and a struggling one is automatically backed off. A slow response is the server telling you something, and the crawler listens.

**Partition the frontier by host.** Each crawler node owns a set of hosts (consistent hashing on hostname, Chapter 50), so politeness for a host is enforced in exactly one place and needs no distributed lock (Chapter 51). Section 120.1's crawler had four hundred fetchers sharing one queue, which made per-host limits impossible to enforce.

**Everything else the fetcher must do:**

| Concern | Mechanism |
|---|---|
| `robots.txt` | Fetch per host, cache for about a day, obey `Disallow` and `Crawl-delay`; if it returns 5xx, treat the whole site as disallowed until it recovers |
| DNS | A local caching resolver per crawler node; DNS lookups at 10,000 pages/s would otherwise dominate latency (Chapter 31) |
| URL normalisation | Lowercase scheme and host, remove default ports and fragments, sort query parameters, strip known session parameters |
| URL-seen test | A Bloom filter (Chapter 49) in front of the URL store; a false positive skips one URL, which is acceptable |
| Conditional fetch | Send `If-Modified-Since` / `If-None-Match`; a `304` costs almost nothing |
| Traps | Cap URLs per host per crawl cycle, cap path depth, cap URL length, detect repeating path segments (`/a/b/a/b/a/b`) |
| Budget | Each host's crawl budget scales with its importance (PageRank) and observed change rate |

**Duplicates are caught twice.** Exact duplicates by a content hash. Near-duplicates (the same article with a different ad block, timestamp, or navigation) by **SimHash**, a fingerprint where similar documents produce fingerprints differing in only a few bits. Google's crawler work (Manku, Jain and Das Sarma, WWW 2007) used 64-bit SimHash fingerprints and treated documents within a Hamming distance of 3 as near-duplicates.

```java
public final class SimHash {

    /** 64-bit SimHash over word 3-shingles. Similar texts -> few differing bits. */
    public static long fingerprint(List<String> tokens) {
        int[] v = new int[64];
        for (int i = 0; i + 3 <= tokens.size(); i++) {
            String shingle = tokens.get(i) + " " + tokens.get(i + 1) + " " + tokens.get(i + 2);
            long h = murmur64(shingle);
            for (int bit = 0; bit < 64; bit++) {
                v[bit] += ((h >>> bit) & 1L) == 1L ? 1 : -1;   // each feature votes per bit
            }
        }
        long fp = 0L;
        for (int bit = 0; bit < 64; bit++) {
            if (v[bit] > 0) fp |= (1L << bit);
        }
        return fp;
    }

    public static boolean nearDuplicate(long a, long b) {
        return Long.bitCount(a ^ b) <= 3;
    }

    private static long murmur64(String s) {
        // Any good 64-bit hash works; Guava's Hashing.murmur3_128().hashString(...).asLong()
        return com.google.common.hash.Hashing.murmur3_128()
                .hashString(s, java.nio.charset.StandardCharsets.UTF_8).asLong();
    }
}
```

**Finding all fingerprints within three bits of a new one, among ten billion, is not a linear scan.** The published technique splits the 64 bits into blocks and keeps several sorted tables keyed on different block permutations: if two fingerprints differ in at most three bits, then with four 16-bit blocks at least one block is identical, so an exact lookup on that block finds every candidate. It is the same idea as Chapter 39's index, applied to bit patterns.

**Recrawl scheduling is where freshness is bought.** Each URL carries an estimate of how often it changes, learned from how often consecutive fetches differed. The next fetch time is set from that estimate and the page's importance:

```
priority(url) = importance(url) x estimated_change_rate(url)

homepage of a major news site:  changes every few minutes -> recrawl in minutes
a product page:                 changes weekly            -> recrawl in days
a 2009 blog post:               never changed in 30 fetches -> recrawl in months
```

**Sitemaps and push protocols** (such as IndexNow, used by Bing and others) let sites announce changes instead of waiting to be polled, which is cheaper for both sides.

### 120.5.7 Deep dive 2: the inverted index

Section 120.1's third and fourth failures: slow queries on common terms, and six-day rebuilds.

**A posting list is a sorted list of document ids, plus per-document data.**

```
term "piano":
  docIds:     [ 1043, 1050, 1891, 20117, 20118, ... ]       sorted ascending
  term freq:  [    2,    1,    7,     1,     3, ... ]
  positions:  [ [14, 88], [3], [1,9,22,40,51,60,71], ... ] for phrase queries
```

**Compression is not an optimisation; it is the design.** A raw 32-bit docId per posting for 6 trillion postings is 24 TB for docIds alone. Store the *gaps* between consecutive ids instead, and the numbers become small, because a common term appears in nearby documents. Small numbers encode in one byte.

```
docIds:   1043   1050   1891   20117   20118
gaps:     1043      7    841   18226       1
varint:   2 B     1 B    2 B     3 B     1 B   = 9 bytes instead of 20
```

```java
public final class PostingEncoder {

    /** Delta + variable-byte encoding. 7 bits per byte; high bit = "more bytes follow". */
    public static byte[] encode(int[] sortedDocIds) {
        ByteArrayOutputStream out = new ByteArrayOutputStream(sortedDocIds.length * 2);
        int prev = 0;
        for (int id : sortedDocIds) {
            int gap = id - prev;
            prev = id;
            while ((gap & ~0x7F) != 0) {
                out.write((gap & 0x7F) | 0x80);
                gap >>>= 7;
            }
            out.write(gap);
        }
        return out.toByteArray();
    }

    public static int[] decode(byte[] bytes, int count) {
        int[] ids = new int[count];
        int pos = 0, prev = 0;
        for (int i = 0; i < count; i++) {
            int value = 0, shift = 0, b;
            do {
                b = bytes[pos++] & 0xFF;
                value |= (b & 0x7F) << shift;
                shift += 7;
            } while ((b & 0x80) != 0);
            prev += value;
            ids[i] = prev;
        }
        return ids;
    }
}
```

Variable-byte is the teaching version. **Production engines use block-based schemes** (PForDelta and its variants, or SIMD-friendly bit packing as in Lucene), which encode 128 gaps at a fixed bit width per block and decode them with vector instructions, several times faster than byte-at-a-time decoding.

**Skip pointers make intersection sub-linear.** Every 128 postings, store the docId and byte offset of the block. Intersecting "the" (1.9 billion entries) with "piano" (40 million) then means walking "piano" and *jumping* through "the", never decoding the blocks that cannot contain a match.

```java
/** Intersect by always advancing the iterator that is behind. advance() uses skip data. */
public static List<Integer> intersect(List<PostingIterator> lists) {
    // Drive from the shortest list: it bounds the number of candidates.
    lists.sort(Comparator.comparingLong(PostingIterator::cost));
    PostingIterator lead = lists.get(0);
    List<Integer> result = new ArrayList<>();

    int doc = lead.nextDoc();
    outer:
    while (doc != PostingIterator.NO_MORE_DOCS) {
        for (int i = 1; i < lists.size(); i++) {
            int other = lists.get(i).advance(doc);      // skip to first id >= doc
            if (other == PostingIterator.NO_MORE_DOCS) break outer;
            if (other > doc) {
                doc = lead.advance(other);              // lead jumps forward instead
                continue outer;
            }
        }
        result.add(doc);
        doc = lead.nextDoc();
    }
    return result;
}
```

**Section 120.1's 3.1-second query intersected full lists before scoring.** With the shortest list driving and skips on the long ones, the work is proportional to the rarest term, not the most common one.

**Partitioning: by document or by term.** This is Chapter 43's choice, applied to an index.

| | Document-partitioned | Term-partitioned |
|---|---|---|
| Each shard holds | All terms, for a subset of documents | Some terms, for all documents |
| A query touches | **Every shard** | Only the shards owning its terms |
| Multi-term queries | Intersected locally on each shard | Long posting lists shipped between machines |
| Load balance | Even: documents are spread uniformly | Skewed: "the" lives on one shard |
| Losing a shard | Lose a slice of documents (partial results) | Lose whole terms (queries fail outright) |
| Used by | **Every major web engine and Elasticsearch** | Rarely, at scale |

**Document partitioning wins despite the fan-out**, because intersection and scoring stay local, load is even, and a failed shard degrades results instead of breaking queries. The cost is that every shard sees every query, which is why Section 120.5.2's replica count is driven by total QPS.

**Building the index is a batch job, and updating it is the hard part.** A full build is a MapReduce-shaped pipeline: map each document to `(term, docId, tf, positions)`, group by shard, sort by term then docId within each shard, write compressed segments. That is Section 120.1's six-day rebuild, and it is fine as a periodic base build. It is not how freshness is achieved.

**Freshness comes from segments, the same idea as an LSM tree** (Chapter 38):

```
leaf shard 17 serves:

  BASE segment        (built weekly, 50M docs, heavily optimised)
  + DAILY segment     (docs changed since the base)
  + REALTIME segment  (docs changed in the last minutes, small, in memory)
  + DELETION bitmap   (docIds superseded or removed; masked at query time)

A query searches all segments and merges.
Background merges fold small segments into larger ones.
A changed document is written to the newest segment
and its old docId is marked deleted.
```

**This is how Lucene, and therefore Elasticsearch and OpenSearch, work:** immutable segments, a periodic refresh that makes new segments searchable (near-real-time search), deletions as bitmaps, and background merges. Google described moving its own indexing from large batch rebuilds to incremental processing with Caffeine and the Percolator system (Peng and Dabek, OSDI 2010), reporting that the average age of documents in search results dropped by roughly half.

### 120.5.8 Deep dive 3: ranking

Section 120.1's fifth failure: the keyword-stuffed page at position one.

**Ranking runs in stages, each more expensive and applied to fewer documents.**

```
Stage 0   MATCH          all docs containing the terms         millions per shard
Stage 1   CHEAP SCORE    BM25 + static rank, top-k pruning     keep top 1,000 per shard
Stage 2   LEARNED RANK   hundreds of features, gradient-       over ~1,000 merged candidates
                         boosted trees
Stage 3   DEEP RE-RANK   neural model over query and passage   over the top ~50
Stage 4   POLICY         diversity, dedupe by site, safety     final 10
```

**Stage 1: BM25**, the standard term-weighting formula. It improves on raw term frequency in exactly the ways the stuffed page exploited:

```
score(D, Q) = sum over terms t in Q of
              IDF(t) x  tf(t,D) x (k1 + 1)
                        ----------------------------------------
                        tf(t,D) + k1 x (1 - b + b x |D| / avgdl)

IDF(t) = ln( 1 + (N - n(t) + 0.5) / (n(t) + 0.5) )

k1 ~ 1.2   term frequency SATURATES: the 400th repetition adds almost nothing
b  ~ 0.75  long documents are normalised, so length does not buy score
```

```java
public final class Bm25 {
    private static final double K1 = 1.2;
    private static final double B = 0.75;

    private final long totalDocs;
    private final double avgDocLength;

    public Bm25(long totalDocs, double avgDocLength) {
        this.totalDocs = totalDocs;
        this.avgDocLength = avgDocLength;
    }

    public double idf(long docFreq) {
        return Math.log(1.0 + (totalDocs - docFreq + 0.5) / (docFreq + 0.5));
    }

    public double termScore(int tf, int docLength, long docFreq) {
        double norm = K1 * (1.0 - B + B * docLength / avgDocLength);
        return idf(docFreq) * (tf * (K1 + 1.0)) / (tf + norm);
    }
}
```

**Saturation alone does not defeat spam;** it only removes the incentive to repeat a word four hundred times. The page that repeats it five times in a reasonable-length document still scores well. That is what query-independent signals are for.

**Top-k without scoring everything: WAND.** For each term, precompute the maximum score it can contribute to any document. While scanning, if the sum of the maximum contributions of the terms a document *could* match cannot beat the current tenth-best score, skip it without decoding its frequencies. Block-max variants store a maximum per block of postings and skip whole blocks. On typical web queries this avoids fully scoring the vast majority of matching documents, which is what makes Stage 1 affordable on common terms.

**Static rank: signals about the page, not the query.** Computed offline and stored per document, so they cost nothing at query time.

**PageRank** is the original and best-known. A link is a vote, and a vote from an important page counts more:

```
PR(p) = (1 - d) / N  +  d x  sum over pages q linking to p of  PR(q) / outlinks(q)

d = 0.85 (the probability a "random surfer" follows a link rather than jumping)
Computed by iteration over the whole link graph until it converges,
which takes on the order of tens of iterations, as a batch job.
```

**PageRank defeats Section 120.1's stuffed page** because nobody reputable links to it. It does not defeat link farms, networks of pages that link to each other to manufacture votes, which is why modern static rank combines link analysis with spam classifiers, site-level quality signals, and many others.

**Stage 2: learning to rank.** Each candidate becomes a feature vector: BM25 per field (title, body, anchor text, URL), term proximity, static rank, spam score, freshness, language match, click-derived signals. A model trained on human relevance judgements and click logs (LambdaMART, gradient-boosted trees optimised for a ranking metric such as NDCG, is the classic choice) produces the final score. **Anchor text deserves special mention:** the words *other* people use to link to a page are often a better description than the page's own text, and they are much harder for the page's author to manipulate. Brin and Page's original paper made this point.

**Stage 3: deep models.** Transformer-based re-rankers that read the query and a passage together capture meaning that term matching misses ("cheap flights" matching "low-cost airfare"). They are expensive per document, so they run on tens of candidates, not millions. Dense retrieval (embedding documents and queries into vectors and searching by nearest neighbour) is increasingly used as a *second* candidate generator alongside the inverted index, merged before Stage 2.

**Evaluation is part of the ranking system, not an afterthought.** Every ranking change is measured offline against a judged query set (NDCG at 10) and then online with an interleaving or A/B experiment on a small traffic slice. A change that improves one and regresses the other does not ship.

### 120.5.9 Deep dive 4: serving and tail latency

**The serving tree.** A root fans out to aggregators (roughly one per rack), each fanning out to the leaves for its shards. Leaves return their top 1,000 with scores; aggregators merge to their top 1,000; the root merges globally and calls the re-ranker.

**Fan-out turns rare slowness into common slowness.** If each leaf has a 1% chance of taking more than 100 ms, a query touching 200 leaves is slow with probability:

```
1 - 0.99^200 = 0.866

87% of queries hit at least one slow leaf.
The p99 of a single leaf becomes the p13 of the whole query.
```

**This is Dean and Barroso's "The Tail at Scale" (CACM 2013), and the remedies are the ones they describe:**

```java
/** Aggregator fan-out with a deadline, hedging, and partial results. */
public AggregatedResult search(LeafSearchRequest req, Duration budget) {
    Instant deadline = clock.instant().plus(budget);
    Map<Integer, CompletableFuture<LeafSearchResponse>> perShard = new HashMap<>();

    for (int shard : myShards) {
        CompletableFuture<LeafSearchResponse> primary =
                callReplica(primaryReplica(shard), req, deadline);

        // HEDGE: if the primary has not answered by the shard's p95,
        // send the same request to a second replica and take whichever wins.
        CompletableFuture<LeafSearchResponse> backup = delayed(hedgeDelay(shard))
                .thenCompose(x -> primary.isDone()
                        ? primary                                   // already answered: no hedge
                        : callReplica(otherReplica(shard), req, deadline));
        CompletableFuture<LeafSearchResponse> hedged = primary.applyToEither(backup, r -> r);
        perShard.put(shard, hedged);
    }

    CompletableFuture<Void> all = CompletableFuture.allOf(
            perShard.values().toArray(new CompletableFuture[0]));
    try {
        all.get(Duration.between(clock.instant(), deadline).toMillis(), TimeUnit.MILLISECONDS);
    } catch (TimeoutException e) {
        metrics.counter("search.partial").increment();   // proceed with what we have
    } catch (InterruptedException | ExecutionException e) {
        metrics.counter("search.shard_error").increment();
    }

    List<LeafSearchResponse> answered = perShard.values().stream()
            .filter(f -> f.isDone() && !f.isCompletedExceptionally())
            .map(CompletableFuture::join)
            .toList();

    boolean partial = answered.size() < perShard.size();
    return AggregatedResult.mergeTopK(answered, req.getTopK(), partial);
}
```

**Hedging costs a few percent of extra load** if the hedge delay is set at the shard's p95, because only one request in twenty sends a second copy, and it removes most of the tail. **Partial results** are the other half: for a web search, results missing one shard of two hundred are almost indistinguishable from complete ones, and a 300 ms answer beats a 2-second one. The `partial` flag in the API keeps this honest for monitoring.

**Caching at three levels** (Chapter 33):

| Cache | Key | Hit rate driver | Invalidation |
|---|---|---|---|
| **Result cache** at the frontend | normalised query + lang + region + page | Head queries repeat enormously | Short TTL (minutes), plus flush on index version change |
| **Posting list cache** on leaves | term | Common terms reused across queries | Tied to segment lifetime |
| **Document cache** for snippets | docId | Popular results shown repeatedly | Tied to document version |

**Tiered indexing cuts cost further.** A first tier holds the highest-quality billion documents across far fewer shards. Most queries find ten excellent results there and stop; only queries with too few good matches (rare terms, long-tail intent) fall through to the full index. The cost of the full tier is paid only by the queries that need it.

**Snippets are generated per result, at query time**, because the best snippet depends on the query. The snippet service fetches the document text (or a compact pre-processed form of it), finds the passage with the densest cluster of query terms, and highlights them. Ten point reads per query is cheap; it is computing snippets for all 1,000 candidates that would not be.

**Query understanding happens before fan-out**, once per query: language detection, tokenisation and normalisation matching the indexer's exactly (a mismatch here silently returns nothing), spelling correction from query logs ("did you mean"), and synonym or abbreviation expansion. It is cheap relative to fan-out and it changes what every leaf searches for.

### 120.5.10 Scaling

| Dimension | Lever |
|---|---|
| More documents | More shards (Chapter 42); each shard stays a fixed size |
| More queries | More replicas per shard, result cache, tiering |
| Faster crawl | More crawler nodes, each owning more hosts; bandwidth and politeness are the limits, not CPU |
| Fresher index | Smaller, more frequent segments; recrawl scheduling by change rate |
| Global users | Full serving stacks in several regions, routed by DNS (Chapter 31) and anycast; index built once and shipped to every region |

**Index distribution is a bandwidth problem.** Shipping a new 35 TB base index to twenty replicas in each of several regions is petabytes of transfer per build. Builds are therefore staged (one replica set first, then peer-to-peer copy within a data centre) and incremental segments are what ship frequently.

### 120.5.11 Failure handling

| Failure | Effect | Handling |
|---|---|---|
| Leaf replica dies | One replica fewer for that shard | Load balancer drops it (Chapter 30); others absorb; hedging masks the transition |
| All replicas of a shard slow | Missing 0.5% of the corpus | Deadline and partial results; alert on sustained partial rate |
| Bad index build | Relevance collapses or crashes leaves | Validate builds offline (query sample, result overlap with previous version); canary to a few replicas; instant rollback to the previous version |
| Crawler blocked by a site | Content goes stale | Adaptive politeness, honour `robots.txt`, publish a crawler contact page and verifiable user agent |
| Spider trap | Frontier floods with junk | Per-host URL caps, depth caps, repeating-segment detection |
| Query of death | One query pattern crashes every leaf at once | Per-query CPU and memory limits; the root quarantines a query signature that kills leaves (Dean describes this in his WSDM 2009 talk) |
| Region outage | Users in that region lose search | Route to the next region (Chapter 10); every region holds a full index |

**The query of death deserves emphasis because fan-out makes it catastrophic.** A malformed query that crashes one leaf crashes *every* leaf, because every leaf receives it. Without a circuit that stops resending it, the whole serving fleet restarts in a loop (Chapter 60 applied to requests rather than dependencies).

## 120.6 Architecture Diagram

```mermaid
graph TB
    subgraph Crawl
        SEED[Seeds, sitemaps, IndexNow] --> PRI[Prioritiser<br/>importance x change rate]
        PRI --> FQ[Front queues<br/>by PRIORITY]
        FQ --> BQ[Back queues<br/>one per HOST]
        BQ --> HEAP[Host heap<br/>next allowed time]
        HEAP --> FET[Fetchers<br/>robots.txt, DNS cache,<br/>conditional GET]
    end
    FET --> DOC[(Document store<br/>reversed-URL rows)]
    DOC --> PROC[Processing<br/>parse, SimHash dedupe,<br/>spam, links, anchors]
    PROC -->|new URLs via Bloom filter| PRI
    PROC --> GRAPH[(Link graph)] --> PR[PageRank batch]
    PROC --> BUILD[Index builders<br/>base + daily + realtime segments]
    PR --> BUILD
    BUILD --> VAL{Validate build<br/>canary, compare}
    VAL --> LEAF[Leaf replicas<br/>200 shards x 20]

    USER[User] --> FE[Frontend] --> RC[(Result cache)]
    FE --> QU[Query understanding<br/>spell, tokenise, expand]
    QU --> ROOT[Root] --> AGG[Aggregators<br/>deadline, HEDGE, partial results]
    AGG --> LEAF
    ROOT --> RR[Learned ranker<br/>then neural re-rank top 50]
    RR --> SNIP[Snippets] --> DOC
```

```
CRAWL                                          SERVE
seeds, sitemaps ---> prioritiser               user -> frontend -> RESULT CACHE
                      |                                  |
          front queues (by priority)            query understanding
                      |                                  |
          back queues (one per host)                    ROOT
                      |                         /         |          \
          heap: host -> next allowed time    AGG         AGG         AGG
                      |                      deadline + hedge + partial results
          fetchers (robots, DNS cache, 304)     |          |           |
                      |                       leaves: 200 shards x 20 replicas
               DOCUMENT STORE                 each returns top 1,000 by BM25+static
                      |                                  |
   processing: SimHash dedupe, spam,          merge -> LambdaMART -> neural top 50
   links, anchor text  ---> new URLs                     |
                      |                       snippets (10 doc reads)
        link graph -> PAGERANK                           |
                      |                              ten results
   index builders: base + daily + realtime
                      |
   VALIDATE -> canary -> publish version -> leaves
```

## 120.7 Request Flow

```mermaid
sequenceDiagram
    participant U as User
    participant FE as Frontend
    participant C as Result cache
    participant Q as Query understanding
    participant R as Root
    participant A as Aggregator
    participant L as Leaves (shards)
    participant RR as Re-ranker
    participant S as Snippets

    U->>FE: GET /search?q=piano lesons
    FE->>C: lookup(normalised query)
    C-->>FE: miss
    FE->>Q: understand
    Q-->>FE: "piano lessons" (corrected), lang=en
    FE->>R: search, budget 200 ms
    R->>A: fan out to every aggregator
    A->>L: LeafSearchRequest, deadline 120 ms
    Note over A,L: one shard slow past its p95: HEDGE to a second replica
    L-->>A: top 1,000 per shard (BM25 + static rank, WAND pruned)
    A-->>R: merged top 1,000 (one shard missing: partial=true)
    R->>RR: rank 1,000 candidates with features
    RR-->>R: top 10
    R->>S: snippets for 10 docIds
    S-->>R: highlighted passages
    R-->>FE: results
    FE->>C: store (TTL minutes)
    FE-->>U: 10 results, 94 ms
```

1. **The result cache is checked first,** because a large share of queries are repeats and a hit costs nothing downstream.
2. **Query understanding runs once,** correcting and normalising the query before it is multiplied across two hundred shards.
3. **Every shard is queried in parallel under a deadline,** and slow replicas are hedged rather than waited for.
4. **Each leaf prunes with WAND** and returns only its top candidates, so the network carries thousands of scored ids, not millions.
5. **Expensive ranking runs once, centrally, on the merged candidates,** never on the full match set.
6. **Snippets are computed for the ten results shown,** using the query, at the last moment.

## 120.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Prioritiser | Decide what to fetch next | Crawls junk while important pages go stale | Importance x change-rate scheduling |
| Per-host back queues | Politeness | One host flooded by many fetchers | One queue per host, heap of next-allowed times |
| `robots.txt` cache | Respect site rules | Ignored, so the crawler is blocked | Cached per host; 5xx means disallow |
| URL-seen filter | Avoid refetching | Unbounded growth of the URL set | Bloom filter plus normalisation |
| Near-duplicate detector | Avoid indexing copies | 38% of the index is duplicates | SimHash, Hamming distance 3, permuted tables |
| Trap detector | Avoid infinite URL spaces | Millions of empty pages from one host | Per-host caps, depth limits, repeat detection |
| Index builder | Produce segments | Six-day rebuild, stale results | Base plus incremental segments, merges |
| Posting compression | Fit the index in memory | Index too large for RAM, disk-bound queries | Delta plus block bit-packing |
| Skip data | Fast intersection | Full scans of common terms | Skips every block; drive from rarest term |
| Stage 1 scorer | Cheap top-k per shard | Scoring every match | BM25 plus WAND or block-max pruning |
| Static rank | Query-independent quality | Spam ranks highly | PageRank plus spam and quality classifiers |
| Learned ranker | Final ordering | Silent relevance regressions | Offline NDCG plus online experiments |
| Aggregator | Fan-out and merge | Tail latency from one slow shard | Deadlines, hedging, partial results |
| Result cache | Absorb repeat queries | Stale after index updates | Short TTL, flush on version change |
| Index publisher | Roll out versions | Bad build reaches every leaf | Validation, canary, rollback |

## 120.9 Production Example

**Google's original design** is described in Brin and Page's 1998 paper, "The Anatomy of a Large-Scale Hypertextual Web Search Engine". It introduced PageRank and the use of anchor text as a description of the target page, and it laid out the crawl, index, and serve separation that this chapter follows. Its "barrels" were a partitioned inverted index, and it already treated compression as central.

**Jeff Dean's WSDM 2009 keynote, "Challenges in Building Large-Scale Information Retrieval Systems",** walks through roughly a decade of Google's serving architecture: the move to document-partitioned indexes, replication for throughput, the root, parent and leaf serving tree, keeping the index in memory, compression formats, result caching, and the query-of-death problem. It is the most detailed public account of Section 120.5.9.

**Incremental indexing at Google** is described in the Percolator paper (Peng and Dabek, OSDI 2010), which explains why the batch MapReduce rebuild was replaced for freshness and how transactional incremental processing over Bigtable took its place. The Bigtable paper (OSDI 2006) uses the reversed-URL "Webtable" as its running example, which is Section 120.5.4's document store.

**Lucene, Elasticsearch, and OpenSearch** are the open-source embodiment of Section 120.5.7: immutable segments, near-real-time refresh, deletion bitmaps, merge policies, skip data, and block-compressed postings, with BM25 as the default similarity since Lucene 6. Most companies' site search, log search, and product search run on this architecture, with document-partitioned shards and replicas exactly as described here.

**Microsoft's BitFunnel** (SIGIR 2017) describes an alternative used in Bing's first-stage matching: signature files built from Bloom-filter-like bit vectors (Chapter 49) instead of posting lists, trading a controlled false positive rate for very fast bitwise matching. It is a useful reminder that the inverted index is the default, not the only option.

**Mercator** (Heydon and Najork, 1999) is the source of the two-layer frontier in Section 120.5.6, and **Common Crawl** publishes its crawler's output as an open dataset, which is the practical way to experiment with web-scale indexing without crawling anything.

## 120.10 Advantages

- **The inverted index turns "search everything" into "read a few lists"**, which is the only reason sub-second web search is possible.
- **Document partitioning scales linearly:** more documents means more shards, each the same size and independently replaceable.
- **Failures degrade quality slightly instead of causing errors,** because a missing shard is a missing slice of results.
- **Staged ranking spends compute where it matters,** on the few hundred candidates that might be shown.
- **Segmented indexes give freshness without full rebuilds,** and immutability makes rollback trivial.
- **Static rank costs nothing at query time,** because the hard computation runs offline.
- **The offline and online paths are decoupled by versioned index publication,** so neither can block the other.

## 120.11 Limitations

- **Every query hits every shard,** so replica count scales with total QPS and the fleet is large.
- **Tail latency is a permanent fight** at high fan-out; hedging and partial results manage it rather than remove it.
- **Freshness is bounded by crawl budget and politeness,** not by engineering effort alone.
- **Ranking signals are adversarially gamed** and must be continuously defended.
- **Relevance cannot be proven correct,** only measured against judgements and user behaviour.
- **Index distribution is expensive:** shipping tens of terabytes to many replicas in many regions per build.
- **Term matching misses meaning;** semantic retrieval adds cost and its own failure modes.
- **The crawler can only see what is linked and allowed,** so parts of the web are invisible by design.

## 120.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Document partitioning | Local intersection, even load, graceful shard loss | Every query fans out to every shard | Term partitioning ships huge lists and fails whole terms |
| Positions in the index | Phrase and proximity queries | Roughly doubles index size | "New York" matches pages about York with new things |
| Index in RAM | Low, predictable latency | Many machines and lots of memory | Disk-bound leaves and a long tail |
| Staged ranking | Expensive models affordable | Early stages may drop a relevant document | Either a weak ranker or an unaffordable one |
| Partial results | Bounded latency | Occasionally a slightly worse result set | p99 set by the slowest of 200 shards |
| Hedged requests | Most of the tail removed | A few percent extra leaf load | Fan-out amplifies every slow replica |
| Result cache | Large share of queries served for free | Results stale for minutes | Leaves sized for every repeat query |
| Incremental segments | Freshness in minutes | Merge cost, deletion overhead | Freshness bounded by full rebuild time |
| Adaptive politeness | Not blocked; sites cooperate | Slower crawl of fragile hosts | Banned from the content you need |
| Tiered index | Most queries answered by a small tier | Two systems to build and tune | Full fleet cost on every query |

The trade at the centre: **you precompute almost everything offline so the online path only reads, and you accept slightly stale, slightly partial answers to keep that read inside 200 milliseconds.** A search engine that insisted on complete, perfectly fresh results for every query would answer slowly or not at all.

## 120.13 Common Mistakes

- **One shared crawl queue,** so per-host politeness cannot be enforced and sites block the crawler.
- **Ignoring `robots.txt` failures,** treating a 5xx as "no rules" instead of "do not crawl yet".
- **No near-duplicate detection,** filling a third of the index with copies.
- **No trap limits,** letting one calendar widget generate millions of URLs.
- **Storing raw docIds,** making the index several times larger than necessary.
- **Intersecting from the longest list,** or without skips, so common terms dominate latency.
- **Term-partitioning the index** to avoid fan-out, then discovering that "the" lives on one overloaded machine.
- **Pure TF-IDF ranking** with no saturation, length normalisation, or static quality signal.
- **Waiting for every shard,** so p99 equals the slowest replica's p99.99.
- **Different tokenisation at index time and query time,** silently returning nothing for some queries.
- **Full rebuilds as the only freshness mechanism.**
- **Shipping a ranking change without offline and online evaluation.**
- **Pushing a new index to every leaf at once,** with no canary and no rollback.

## 120.14 Interview Questions

1. Estimate the size of the index and the number of serving machines for ten billion documents and 15,000 QPS.
2. Why partition the index by document rather than by term, given that it fans every query out to every shard?
3. How does a crawler stay polite at 10,000 pages per second?
4. How would you detect near-duplicate pages among ten billion?
5. How do you make the index fresh within minutes without rebuilding it?
6. Why is a query containing "the" not slow in a well-built engine?
7. What is BM25 and what problems with raw term frequency does it solve?
8. What does PageRank capture, and what does it fail to capture?
9. With 200 shards per query, how do you keep p99 under 300 ms?
10. How would you roll out a new index version safely?
11. What is a query of death, and why is it worse in a search engine than elsewhere?
12. How do you know a ranking change made results better?

## 120.15 Production Best Practices

- **Separate the frontier into priority queues and per-host queues,** and enforce politeness with a heap of next-allowed times.
- **Partition crawling by host** so politeness is local and needs no coordination.
- **Adapt the crawl delay to each host's response time** and honour `Crawl-delay`.
- **Normalise URLs, filter seen URLs with a Bloom filter, and fingerprint content with SimHash.**
- **Cap URLs and depth per host** to contain traps.
- **Schedule recrawls by importance times observed change rate.**
- **Partition the index by document,** with shards of fixed size.
- **Compress postings with delta encoding and block bit-packing; keep skip data.**
- **Build base segments in batch and freshness segments incrementally,** with deletion bitmaps and background merges.
- **Rank in stages,** using BM25 with WAND-style pruning first and learned models on the survivors.
- **Fan out with deadlines, hedge at the p95, and return partial results flagged as such.**
- **Cache results with a short TTL and flush on index version changes.**
- **Validate, canary, and keep the previous index version ready for rollback.**
- **Quarantine query signatures that crash leaves.**
- **Gate every ranking change on offline NDCG and an online experiment.**

## 120.16 Summary

A search engine is four systems sharing data: a crawler, a processing pipeline, an indexer, and a serving tree. Section 120.1's version one failed in each. Its crawler shared a single queue across four hundred fetchers and hammered small sites until they blocked it; it stored duplicates and fell into a calendar trap; its queries scanned the full posting list of every common word; its index took six days to rebuild; and its ranking was won by a page that repeated the query four hundred times.

**The crawler's job is to be polite and skeptical.** Politeness comes from structure, not good intentions: front queues ordered by priority, back queues with one host each, and a heap that hands a fetcher only a host whose next-allowed time has passed, with the delay adapting to how quickly that host responds. Partitioning the frontier by host makes politeness a local property. Skepticism comes from URL normalisation, a Bloom filter of seen URLs, SimHash fingerprints that catch near-duplicates within a few bits, and hard per-host caps that contain traps. Freshness is bought by spending crawl budget in proportion to importance times observed change rate.

**The index is an inverted index, partitioned by document, compressed hard.** Delta-encoded docIds and block bit-packing shrink postings enough to keep the frequently used portion in memory, and skip data lets intersections be driven by the rarest term while jumping through the common ones. Document partitioning means every query touches every shard, which makes total QPS the number that sizes the fleet, but it keeps intersection local, load even, and shard failures graceful. Freshness comes from segments: a large base built in batch, small incremental segments, deletion bitmaps, and background merges, the same structure as an LSM tree and the one Lucene uses.

**Ranking is staged.** BM25 with saturation and length normalisation, plus query-independent static rank such as PageRank, produces a cheap first-stage score, and WAND-style pruning avoids scoring most matches at all. A learned model over hundreds of features ranks the merged candidates, and a neural re-ranker handles the top few dozen. Every change is measured offline and online, because relevance cannot be proven, only measured.

**Serving is a fight with the tail.** At two hundred shards, a 1% chance of a slow leaf makes most queries slow, so aggregators use deadlines, hedge requests at the shard's p95, and return partial results with an honest flag. Result caches absorb repeated head queries, tiered indexes let most queries stop at a small high-quality tier, and versioned index publication with validation, canaries, and rollback keeps a bad build from reaching every leaf at once.

## 120.17 Quick Revision Notes

- **Four systems:** crawl, process, index, serve. Offline and online meet at a **versioned, immutable index**.
- **Frontier = priority front queues + per-host back queues + heap of next-allowed times.** Partition by host.
- **Adaptive politeness:** delay = max(Crawl-delay, floor, ~10x response time).
- **Dedupe:** URL normalisation, Bloom filter for seen URLs, **SimHash (64-bit, Hamming distance 3)** for near-duplicates.
- **Traps:** per-host URL caps, depth caps, repeating-segment detection.
- **Recrawl priority = importance x change rate.**
- **Inverted index:** term -> sorted docIds + tf + positions. **Delta + block bit-packing + skips.**
- **Intersect from the rarest term, skip through the common ones.**
- **Partition by DOCUMENT:** every query hits every shard; **replicas scale with total QPS.**
- **Freshness: base + incremental segments + deletion bitmap + merges** (LSM, Lucene).
- **Ranking stages:** match -> BM25 + static rank (WAND) -> learned ranker -> neural top 50 -> policy.
- **BM25:** k1 ~ 1.2 saturates tf, b ~ 0.75 normalises length.
- **PageRank:** link = vote, d = 0.85, offline iteration; defeated by link farms alone.
- **Tail at scale:** 1 - 0.99^200 = 87% of queries hit a slow leaf. **Deadline, hedge at p95, partial results.**
- **Cache results** (short TTL, flush on version change), posting lists, documents.
- **Canary and roll back index versions;** quarantine queries of death.

## 120.18 Mini Quiz

1. Why does document partitioning mean the number of replicas per shard depends on total QPS?
2. Four hundred fetchers share one FIFO queue. Why is politeness impossible, and what fixes it?
3. Why are docId gaps stored instead of docIds?
4. A query contains "the" and "harpsichord". Which list drives the intersection, and why?
5. Why does BM25 alone not stop spam?
6. Each leaf is slow 1% of the time and a query touches 200 leaves. What fraction of queries is slow, and what do you do about it?
7. How can a search engine show a news story ten minutes after publication when its base index is rebuilt weekly?

**Answers**

1. Because with document partitioning each shard holds a complete index for its slice of documents, and any of those documents might be a top result for any query, so every query must be sent to every shard. A shard therefore receives the entire query stream, not a fraction of it. If the system takes 10,000 queries per second after caching, each of the 200 shards takes 10,000 per second, and if one replica can sustain 500, each shard needs about 20 replicas. Adding shards increases corpus capacity but does nothing for query throughput, which is why result caching and tiered indexing, which reduce how many queries reach the full fleet, are among the most valuable optimisations.

2. Because nothing in a shared FIFO queue knows or controls how many fetchers are currently talking to a given host. When a link-heavy page enqueues thousands of URLs from one site, they sit together in the queue and many fetchers pick them up simultaneously, so the site receives hundreds of concurrent requests. The fix is structural: a back queue per host, a heap ordering hosts by the earliest time each may be contacted again, and a rule that a fetcher takes one URL from the host at the top of the heap and then pushes the host back with a delay. Partitioning hosts across crawler nodes by consistent hashing means each host is owned by exactly one node, so the rule is enforced locally without distributed coordination.

3. Because posting lists are sorted, so consecutive docIds for a term are close together, and the differences between them are much smaller numbers than the ids themselves. Small numbers can be encoded in fewer bits, one byte with variable-byte encoding or a handful of bits with block bit-packing, where a raw id needs four bytes. Across trillions of postings this shrinks the index several-fold, which is the difference between keeping the hot portion in memory and reading it from disk on every query. Compression therefore improves latency, not just storage cost, because decoding small integers from memory is far faster than reading uncompressed ones from SSD.

4. "Harpsichord", because it is the rarer term with the shorter list, and every result must contain both terms. Walking the short list produces at most a few thousand candidates; for each one, the iterator over "the" uses skip data to jump directly to the block that could contain that docId, decoding only that block and never touching the billions of entries in between. The cost of the intersection is therefore proportional to the rarest term's length, not the most common term's. Driving from "the" would decode its entire list to test each entry against "harpsichord", which is the slow query from Section 120.1.

5. BM25 makes the most blatant manipulation pointless, because term frequency saturates (the hundredth repetition adds almost nothing) and long documents are normalised, so stuffing a page with keywords no longer pays. But it only measures how well the page's text matches the query, and a spam page can match the query perfectly with a normal number of repetitions. Nothing in BM25 asks whether the page is any good. That requires query-independent signals: link-based authority such as PageRank, which a page cannot easily award itself, spam and quality classifiers, site reputation, and behavioural signals, combined in a learned ranker that weighs them against textual relevance.

6. The probability a query avoids every slow leaf is 0.99 to the power 200, about 0.134, so roughly 87% of queries are slowed by at least one leaf, and a single leaf's p99 effectively becomes the whole query's median behaviour. Three remedies work together. A deadline caps how long the aggregator waits. Hedging sends a duplicate request to a second replica when the first has not answered by about the shard's p95, which costs a few percent of extra load and removes most of the tail because two independent replicas are rarely both slow. And partial results let the query complete without a straggling shard, which for web search loses very little quality because one shard of two hundred rarely contains an irreplaceable top result.

7. Through layered segments and prioritised crawling. The news site's homepage is recrawled every few minutes because its importance and observed change rate are both high, so the new article's URL is discovered almost immediately and fetched with high priority. Instead of waiting for the weekly base build, the document is indexed into a small real-time segment on the relevant leaf shard, which is searchable within seconds to minutes, and any older version is masked by a deletion bitmap. Queries search the base, daily, and real-time segments together and merge the results, and background merges later fold the small segments into larger ones. This is the same design as Lucene's near-real-time search and Google's incremental indexing.

## 120.19 Hands-on Exercise

**Part 1: build a polite crawler.** Implement the two-layer frontier from Section 120.5.6 with a per-host heap and adaptive delays. Point it at a local test server that logs concurrent connections per client, and confirm it never exceeds one at a time. Then replace it with a single shared queue and watch the count climb.

**Part 2: find the traps.** Write a test site with a calendar that links to the next month forever and a page that appends a random session parameter to every link. Confirm your crawler's normalisation and per-host caps contain both.

**Part 3: detect near-duplicates.** Download a few thousand pages from the Common Crawl dataset. Compute 64-bit SimHash fingerprints and list pairs within Hamming distance 3. Inspect them and decide whether 3 is the right threshold for your sample.

**Part 4: build and compress an index.** Build an inverted index over the same pages with delta and variable-byte encoding. Measure its size against an uncompressed version. Add skip data every 128 postings.

**Part 5: make a common term cheap.** Time the intersection of a very common term with a rare one, first driving from the common list without skips, then from the rare list with skips. Explain the ratio.

**Part 6: rank.** Implement BM25 and compare its top ten for a few queries against raw TF-IDF. Add a keyword-stuffed document and observe where each ranks it.

**Part 7: fight the tail.** Run 20 leaf processes, each injecting a 500 ms delay on 1% of requests, behind an aggregator. Measure p99 with no deadline, with a deadline and partial results, and with hedging at the p95. Record the extra load hedging adds.

**Part 8: go incremental.** Add a real-time segment and a deletion bitmap to your index. Update a document and confirm the new version is searchable immediately and the old one is masked. Then merge segments and confirm results are unchanged.

## 120.20 Further Reading

- Brin and Page, "The Anatomy of a Large-Scale Hypertextual Web Search Engine" (1998), for the original architecture, PageRank, and anchor text.
- Jeff Dean, "Challenges in Building Large-Scale Information Retrieval Systems", WSDM 2009 keynote, for the evolution of Google's serving system.
- Dean and Barroso, "The Tail at Scale", *Communications of the ACM*, 2013, for hedged requests and partial results.
- Peng and Dabek, "Large-scale Incremental Processing Using Distributed Transactions and Notifications" (Percolator), OSDI 2010, for incremental indexing.
- Chang et al., "Bigtable: A Distributed Storage System for Structured Data", OSDI 2006, for the Webtable data model.
- Heydon and Najork, "Mercator: A Scalable, Extensible Web Crawler", 1999, for the frontier design.
- Manku, Jain and Das Sarma, "Detecting Near-Duplicates for Web Crawling", WWW 2007, for SimHash at web scale.
- Manning, Raghavan and Schütze, *Introduction to Information Retrieval*, for inverted indexes, compression, BM25, and evaluation.
- Robertson and Zaragoza, "The Probabilistic Relevance Framework: BM25 and Beyond", for the theory behind BM25.
- Broder et al., "Efficient Query Evaluation using a Two-Level Retrieval Process" (WAND), CIKM 2003.
- Goodwin et al., "BitFunnel: Revisiting Signatures for Search", SIGIR 2017.
- The Lucene and Elasticsearch documentation on segments, merges, and near-real-time search.
- Chapters 42 and 43 for sharding and partitioning, Chapter 49 for Bloom filters, Chapter 50 for consistent hashing, Chapter 33 for caching, Chapter 61 for the retry and hedging background, Chapters 75 to 79 for the estimation methods used in Section 120.5.2, and Chapter 99 for presenting this design in an interview.

---

**Next chapter: Chapter 121, Payment Gateway and the Stripe Flow.** From a system that tolerates stale and partial answers to one that tolerates neither: how a payment moves from authorisation to capture to settlement, why idempotency and a double-entry ledger are non-negotiable, and how webhooks and reconciliation catch what everything else misses.
