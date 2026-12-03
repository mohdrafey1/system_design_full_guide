# Chapter 102: URL Shortener

## 102.1 Problem Statement

A marketing platform offers its customers short links. The first version took a weekend: hash the long URL with MD5, take the first six characters as base62, and `UPSERT` the row into PostgreSQL. It worked for eighteen months.

**By then it held 50 million links, and roughly 22,000 of them pointed somewhere their owner never chose.** Six base62 characters give 56.8 billion codes, and the birthday bound says 50 million random draws from that space produce about `n² / 2N = (5 x 10⁷)² / (2 x 5.68 x 10¹⁰) ≈ 22,000` collisions. The upsert silently replaced the older destination with the newer one. It was discovered when a bank's link to its card activation page started sending customers to a gambling site.

The fix was an auto-increment column encoded in base62. **Within a week a scraper had walked the entire code space.** Sequential codes are enumerable by definition: at 500 requests per second, 50 million links take about 28 hours to visit, and among them were links to shared documents, private calendar invites, and internal dashboards that customers had assumed were unguessable.

Then a celebrity posted one of the links. **Redirects went from 400 per second to 45,000 per second in ninety seconds,** and every redirect performed a synchronous `INSERT` into a `clicks` table on the same primary that served lookups. The primary sustains about 6,000 inserts per second. Redirect p99 rose from 20 milliseconds to 11 seconds, **for every link on the platform, not just the viral one.**

To cut load, an engineer switched the redirect from `302` to `301`. Load fell immediately. **So did the click counts that customers pay for,** because browsers cache a `301` and the repeat clicks never reached the platform again.

**A URL shortener looks like one table and one endpoint. It is actually two systems: a tiny write path with a hard uniqueness problem, and an enormous, spiky read path with an analytics firehose attached. Every failure above came from treating it as one.**

## 102.2 Why This Problem Exists

**Short means a small namespace.** The whole value of the product is that the code is short, and a short code drawn from a small space collides, can be guessed, or both. Length, uniqueness, and unguessability pull against each other, and the code generation scheme decides which one you give up.

**Reads outnumber writes by two orders of magnitude, and the reads are not uniform.** A link is created once and may be clicked a million times, most of them in the hour after someone famous shares it. Average load is irrelevant; the design is set by the hottest single key.

**The redirect is on someone else's critical path.** A user clicked a link in an email or a post and is staring at a blank tab. Every millisecond the shortener adds is latency on a page it does not own, which is why the redirect budget is tens of milliseconds.

**Analytics is a write per read.** Counting clicks turns a read-only path into a read path with a write attached, and if that write is synchronous it inherits the read path's spikes at write-path cost.

**And a short link is a promise that outlives the service.** Links are printed on posters, embedded in books, and saved in documents nobody will edit. A shortener that loses data, changes a destination, or shuts down breaks those links permanently, which makes durability a first-class requirement for what looks like a toy.

## 102.3 Real World Analogy

A coat check at a busy theatre.

You hand over a coat and get a small numbered ticket. **The ticket is short because it only has to be unique within this cloakroom,** not globally meaningful. That is the short code.

**If the attendant numbered tickets by tearing a corner off your coat's label,** two coats from the same brand would get the same ticket, and the second one would be hung on the first one's hook. That is hashing and truncating.

**If tickets are numbered 1, 2, 3 in order,** anyone holding ticket 212 knows ticket 213 exists and can try to claim it. That is the sequential code and the enumeration attack.

**A good cloakroom hands out tickets from pre-printed books,** each attendant with their own book of numbers so they never coordinate and never clash. That is range allocation.

**At the interval, three hundred people want their coats at once,** and almost nobody is handing coats in. The cloakroom is designed for the interval, not for the arrival. That is the read-heavy, spiky redirect path.

**And the manager wants to know how many coats were collected per hour.** If every attendant stops to write in the ledger before handing each coat back, the queue at the interval doubles. Instead they drop a tally slip in a box and someone counts the box later. That is asynchronous analytics.

## 102.4 Simple Explanation

**A URL shortener maps a short code to a long URL, and answers a request for the code with an HTTP redirect to the long URL.**

```
CREATE   POST /v1/links  {"longUrl": "https://example.com/very/long/path?utm=..."}
         -> 201 {"shortUrl": "https://sho.rt/aZ3kQ9x"}

REDIRECT GET /aZ3kQ9x
         -> 302 Found
            Location: https://example.com/very/long/path?utm=...
```

**Four problems carry the whole design:**

```
1. GENERATE a code that is short, unique, and not guessable
2. REDIRECT fast, under spikes concentrated on single codes
3. COUNT clicks without putting a write on the redirect path
4. KEEP links working for years, through failures and abuse
```

**The numbers that shape it:**

| Quantity | Value | Consequence |
|---|---|---|
| New links | ~3 per second | The write path is trivial in volume |
| Redirects | ~300 per second average, 32,000 in a spike | The read path is the system |
| Read to write | ~100:1 | Cache everything |
| Link storage | ~50 GB per year | One PostgreSQL primary for a decade |
| Click events | ~2 TB per year raw | A separate analytics store |
| Codes of length 7 | 3.5 trillion | Room for random codes with negligible collision |

**TinyURL and Bitly are the same design under different constraints.** TinyURL is the anonymous, create-and-forget version. Bitly is the account-based, analytics-and-branding version, which adds a per-link click pipeline and custom domains. This chapter designs the core once, then adds Bitly's extensions in Sections 102.5.7 and 102.5.8.

## 102.5 Technical Deep Dive

### 102.5.1 Requirements

This uses the constraints from Chapter 2's Section 2.19 exercise, so you can compare your own design against it.

**Functional:**

- Create a short link for a long URL, anonymously (TinyURL) or under an account (Bitly).
- Optional custom alias (`sho.rt/spring-sale`), rejected if taken.
- Optional expiry, after which the link returns `410 Gone`.
- Redirect a short link to its destination.
- Per-link analytics: total clicks, clicks over time, rough geography, referrer.
- Owners can disable or delete their links. The platform can disable abusive links.
- Extension: branded custom domains (`go.acme.com/launch`).

**Non-functional:**

- 100 million new links per year. 10 billion redirects per year, with 100x spikes during viral events.
- Redirect p99 under 50 milliseconds, measured at the client, globally.
- Redirect availability 99.99%. Creation availability 99.9% is acceptable, because a failed create is retried by a human and a failed redirect is a broken link in a printed poster.
- **Durability: a link, once acknowledged, must never be lost or silently changed.** This is the requirement Section 102.1 violated.
- Codes must not be enumerable.
- Analytics may lag by up to a minute and may be approximate by a few percent.

**Out of scope:** link previews, QR code rendering beyond returning the URL, A/B destination routing. Naming non-goals stops the design from expanding into a marketing suite (Chapter 2, Section 2.5.6).

### 102.5.2 Back of the envelope

Using Chapter 75's method and Chapter 76's QPS conversion, with roughly 31.5 million seconds in a year:

```
WRITES
  100,000,000 links / 31,500,000 s      ~ 3.2 creates/s average
  campaign peaks 10x                     ~ 32 creates/s

READS
  10,000,000,000 redirects / 31,500,000 ~ 317 redirects/s average
  daily peak 3x                          ~ 1,000/s
  viral spike 100x                       ~ 32,000/s, mostly on ONE code

READ:WRITE                               ~ 100:1
```

**Storage, Chapter 77:**

```
Per link:  code 7 B + long URL ~200 B + owner, timestamps, status ~50 B
           + index and row overhead          ~ 500 B per link
Per year:  100M x 500 B                       = 50 GB
10 years:                                      = 500 GB, plus replicas

Click events: ~200 B each (code, time, country, referrer, device class)
           10B x 200 B                         = 2 TB per year raw
           daily rollups per (link, day, country)
                                               = a few GB per year
```

**Cache, Chapter 78.** Click distribution is heavily skewed: most links are clicked in their first days and rarely after. If the links clicked in the last 24 hours number around 5 million:

```
5,000,000 x 500 B = 2.5 GB   -> one Redis node holds the entire hot set
Per-instance local cache: 100,000 entries x 500 B = 50 MB of heap
```

**Bandwidth, Chapter 79.** A redirect response is a status line, a `Location` header, and a few other headers, roughly 500 bytes:

```
32,000/s x 500 B = 16 MB/s at the worst spike
```

**What the arithmetic says, and it is the most useful output of the whole exercise:**

- **The write path needs no scaling for a decade.** Three writes per second and 500 GB fit one PostgreSQL primary with replicas. Sharding the link table would be design for its own sake.
- **The read path is the system, and its problem is concentration, not volume.** 32,000 requests per second on one key is a hot key problem (Chapter 50, Section 50.5.4), not a throughput problem.
- **The click stream is the largest dataset by forty times**, and it is written on every read. It needs its own pipeline and its own store.
- **Bandwidth is irrelevant.** The redirect is tiny and the destination's bytes are someone else's.

### 102.5.3 API design

Following Chapter 98's approach: concrete status codes, idempotency on writes, and the exact redirect response.

**Create:**

```http
POST /v1/links
Authorization: Bearer <token>
Idempotency-Key: 6f1c2a9e-campaign-42
Content-Type: application/json

{
  "longUrl": "https://shop.example.com/sale?utm_source=newsletter",
  "customAlias": "spring-sale",
  "domain": "sho.rt",
  "expiresAt": "2027-03-31T23:59:59Z"
}
```

```http
HTTP/1.1 201 Created
Location: /v1/links/sho.rt/spring-sale
Content-Type: application/json

{
  "shortUrl": "https://sho.rt/spring-sale",
  "domain": "sho.rt",
  "code": "spring-sale",
  "longUrl": "https://shop.example.com/sale?utm_source=newsletter",
  "createdAt": "2026-12-03T10:15:00Z",
  "expiresAt": "2027-03-31T23:59:59Z"
}
```

Error cases are part of the contract: `409 Conflict` when the custom alias is taken, `422 Unprocessable Entity` for an invalid or blocklisted destination, `429` with `Retry-After` when the caller exceeds its creation limit (Chapter 62). The `Idempotency-Key` makes a retried create return the same link rather than a second one (Chapter 20).

**Redirect:**

```http
GET /aZ3kQ9x HTTP/1.1
Host: sho.rt
```

```http
HTTP/1.1 302 Found
Location: https://shop.example.com/sale?utm_source=newsletter
Cache-Control: private, max-age=0
Content-Length: 0
```

`404 Not Found` for a code that never existed, `410 Gone` for an expired or deleted one, and `451 Unavailable For Legal Reasons` or a warning interstitial for a link disabled for abuse. The distinction between 404 and 410 matters to crawlers and to support staff.

**Stats:**

```http
GET /v1/links/sho.rt/spring-sale/clicks?from=2026-12-01&to=2026-12-03&groupBy=day,country

200 OK
{
  "total": 48211,
  "series": [
    {"day": "2026-12-01", "country": "IN", "clicks": 20112},
    {"day": "2026-12-01", "country": "US", "clicks": 8034},
    {"day": "2026-12-02", "country": "IN", "clicks": 12880}
  ],
  "approximate": true,
  "lagSeconds": 40
}
```

`approximate` and `lagSeconds` are in the response deliberately. They tell the client the truth about Section 102.5.1's non-functional requirement, which prevents the support ticket that begins "my numbers do not match".

**Manage:** `GET /v1/links/{domain}/{code}`, `DELETE /v1/links/{domain}/{code}` returning `204`, and `PATCH` to change expiry. Whether the destination itself may be edited is a product decision with a technical consequence, covered in Section 102.5.6.

### 102.5.4 Data model

Access patterns first (Chapter 2, Section 2.5.2):

| Access pattern | Frequency | Shape |
|---|---|---|
| Resolve `(domain, code)` to destination | Every redirect, 32,000/s at peak | Point lookup by key |
| Create link, unique on `(domain, code)` | 3/s | Conditional insert |
| List an owner's links, newest first | Dashboard loads, rare | Range scan by owner |
| Clicks per link per day per country | Dashboard loads | Aggregate over time range |
| Append a click | Every redirect | Append only, never updated |

**Two stores, because there are two shapes.** Links are a small, durable, point-lookup dataset. Clicks are a large, append-only, aggregate-query dataset. Putting them in the same database is exactly what made Section 102.1's viral link take down every redirect.

**Links in PostgreSQL:**

```sql
CREATE TABLE links (
    domain      VARCHAR(253) NOT NULL,
    code        VARCHAR(32)  NOT NULL,
    long_url    TEXT         NOT NULL,
    owner_id    BIGINT,                      -- NULL for anonymous links
    created_at  TIMESTAMPTZ  NOT NULL DEFAULT now(),
    expires_at  TIMESTAMPTZ,
    status      SMALLINT     NOT NULL DEFAULT 0,   -- 0 active, 1 disabled, 2 deleted
    PRIMARY KEY (domain, code)
);

CREATE INDEX links_owner_created_idx ON links (owner_id, created_at DESC)
    WHERE owner_id IS NOT NULL;
```

The primary key is `(domain, code)` rather than `code` alone from day one. **That single decision is what makes custom domains a feature instead of a migration**, because `go.acme.com/launch` and `sho.rt/launch` are different links. Deleted links keep their row with `status = 2` so the code is never reissued to someone else, which would be Section 102.1's collision bug reintroduced by policy.

**Why PostgreSQL rather than a key-value store.** At 500 GB over ten years and three writes per second, one primary with two replicas is sufficient, and the unique constraint on the primary key gives exactly the conditional insert the create path needs. DynamoDB or Cassandra would also work well, since every redirect is a single-key lookup, and they become the better choice if the product grows to billions of links per year. **The choice does not matter much because the database is not on the hot path. The cache is.**

**Clicks in a column store.** ClickHouse is a good fit (BigQuery, Druid, or Pinot are alternatives): append-heavy, compressed by column, fast at `GROUP BY` over time ranges.

```sql
CREATE TABLE clicks (
    domain        LowCardinality(String),
    code          String,
    ts            DateTime,
    country       LowCardinality(String),
    referrer_host String,
    device        LowCardinality(String),
    is_bot        UInt8
)
ENGINE = MergeTree
PARTITION BY toYYYYMM(ts)
ORDER BY (domain, code, ts)
TTL ts + INTERVAL 13 MONTH;

-- Daily rollup, maintained on insert. Dashboards read this, not the raw table.
CREATE MATERIALIZED VIEW clicks_daily_mv
ENGINE = SummingMergeTree
PARTITION BY toYYYYMM(day)
ORDER BY (domain, code, day, country)
AS SELECT domain, code, toDate(ts) AS day, country, count() AS clicks
   FROM clicks
   WHERE is_bot = 0
   GROUP BY domain, code, day, country;
```

Raw clicks expire after thirteen months; rollups are kept for the life of the link. `SummingMergeTree` merges rows asynchronously, so queries must still `sum(clicks)` rather than read a single row.

### 102.5.5 Generating the short code

This is the first hard part, and the one Section 102.1 got wrong twice.

**How long must the code be?** With an alphabet of 62 characters (`0-9`, `a-z`, `A-Z`):

```
length 6:  62^6 = 56.8 billion
length 7:  62^7 = 3.52 trillion
length 8:  62^8 = 218 trillion

Ten years at 100M/year = 1 billion links.
In 7 characters, occupancy = 1B / 3.52T = 0.028%.
```

Seven characters is the usual answer, and occupancy is the number that matters, because it decides both collision retries and guessability.

**The five approaches:**

| Approach | Unique | Unguessable | Coordination | Verdict |
|---|---|---|---|---|
| Hash URL, truncate | **No**, birthday collisions | Somewhat | None | Wrong without a collision check, and with one it is just random codes with extra steps |
| Auto-increment, base62 | Yes | **No**, enumerable | One sequence | Wrong for a public shortener |
| Range allocation, base62 | Yes | No, unless permuted | One fetch per block | Good for throughput, needs a permutation |
| Random code, conditional insert | Yes, by the constraint | **Yes**, at low occupancy | None | **The default** |
| Pre-generated key service | Yes | Yes | A separate service | Works, rarely worth the extra system |

**Random code with a conditional insert** is the right default at this scale. Generate seven random base62 characters with a cryptographically secure generator and insert with a uniqueness constraint. If the insert reports a conflict, generate another. At 0.028% occupancy the expected number of retries per create is about 0.0003, so in practice the loop runs once.

```java
@Service
public class LinkCreationService {

    private static final char[] ALPHABET =
        "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ".toCharArray();
    private static final int CODE_LENGTH = 7;
    private static final int MAX_ATTEMPTS = 5;

    private final SecureRandom random = new SecureRandom();
    private final JdbcTemplate jdbc;
    private final DestinationValidator validator;

    public LinkCreationService(JdbcTemplate jdbc, DestinationValidator validator) {
        this.jdbc = jdbc;
        this.validator = validator;
    }

    public Link create(CreateLinkRequest req, Long ownerId) {
        validator.check(req.longUrl());     // scheme, length, Safe Browsing, blocklist

        if (req.customAlias() != null) {
            if (!tryInsert(req.domain(), req.customAlias(), req, ownerId)) {
                throw new AliasTakenException(req.customAlias());   // -> 409
            }
            return new Link(req.domain(), req.customAlias(), req.longUrl());
        }

        for (int attempt = 0; attempt < MAX_ATTEMPTS; attempt++) {
            String code = randomCode();
            if (tryInsert(req.domain(), code, req, ownerId)) {
                return new Link(req.domain(), code, req.longUrl());
            }
            // Conflict: someone already holds this code. Draw again.
        }
        // Five consecutive collisions at 0.03% occupancy is effectively impossible.
        // If it happens, the code space is fuller than we think: alert, do not loop.
        throw new IllegalStateException("code space exhausted or generator broken");
    }

    private boolean tryInsert(String domain, String code, CreateLinkRequest req, Long ownerId) {
        // The uniqueness check and the write are ONE statement. A separate
        // SELECT-then-INSERT is a race: two creators can both see "free".
        int rows = jdbc.update("""
            INSERT INTO links (domain, code, long_url, owner_id, expires_at)
            VALUES (?, ?, ?, ?, ?)
            ON CONFLICT (domain, code) DO NOTHING
            """, domain, code, req.longUrl(), ownerId,
                 req.expiresAt() == null ? null : Timestamp.from(req.expiresAt()));
        return rows == 1;
    }

    private String randomCode() {
        char[] out = new char[CODE_LENGTH];
        for (int i = 0; i < CODE_LENGTH; i++) {
            out[i] = ALPHABET[random.nextInt(ALPHABET.length)];
        }
        return new String(out);
    }
}
```

**`ON CONFLICT DO NOTHING` is the entire fix for Section 102.1's first failure.** The original code used an upsert, which turned a collision into a silent overwrite. A conditional insert turns it into a retry. Never let a create path update an existing link.

**Range allocation, when creation throughput is high.** If the product generates links in bulk (a messaging platform wrapping every link in every message, as Twitter's `t.co` does), a database round trip per code becomes the cost to avoid. Each instance reserves a block of a global counter and hands out numbers locally, which is the Flickr ticket server idea:

```java
@Component
public class RangeAllocator {

    private static final long BLOCK_SIZE = 10_000;
    private final JdbcTemplate jdbc;
    private long next = 0;
    private long end = 0;

    public RangeAllocator(JdbcTemplate jdbc) { this.jdbc = jdbc; }

    // One database call per 10,000 ids. A crashed instance wastes the
    // remainder of its block, which is harmless: gaps are fine, reuse is not.
    public synchronized long nextId() {
        if (next >= end) {
            Long block = jdbc.queryForObject("SELECT nextval('link_id_blocks')", Long.class);
            next = block * BLOCK_SIZE;
            end = next + BLOCK_SIZE;
        }
        return next++;
    }
}
```

**But a counter is enumerable, so it must be permuted before encoding.** A bijection on `[0, 62^7)` maps consecutive counters to scattered codes while keeping uniqueness for free:

```java
// Multiplicative permutation modulo M = 62^7. Multiplying by A is a bijection
// on [0, M) whenever gcd(A, M) = 1. Since M = 2^7 x 31^7, A must be odd and
// not divisible by 31. Uniqueness is preserved; adjacency is destroyed.
static final long M = 3_521_614_606_208L;   // 62^7
static final long A = 1_580_030_173L;       // odd, not a multiple of 31
static final long B = 1_234_567_891L;

static String codeFor(long counter) {
    long permuted = (mulMod(counter, A, M) + B) % M;   // both terms < M, no overflow
    return Base62.encode(permuted, 7);      // left-pad to 7 characters
}

static long mulMod(long x, long y, long m) {
    return BigInteger.valueOf(x).multiply(BigInteger.valueOf(y))
                     .mod(BigInteger.valueOf(m)).longValueExact();
}
```

**Be honest about what this buys.** It defeats casual enumeration: code 1000 and code 1001 are nowhere near each other. It is not cryptographic: an attacker with a handful of known codes and their creation order can solve for `A` and `B`. When links protect anything sensitive (shared documents, password reset flows), use random codes of eight or more characters, or a keyed block cipher over the counter. The 2016 paper *Gone in Six Characters* showed what happens otherwise: researchers scanned short-link services and found large numbers of links to cloud storage documents and personal map directions simply by enumerating codes.

**Custom aliases** go through the same conditional insert with the user's string as the code. Validate them against a reserved list (`api`, `admin`, `login`, `static`, and every path your own application uses), restrict the character set, and apply a minimum length so customers cannot squat on the short random space.

**Deduplication: should the same long URL return the same code?** For anonymous links (TinyURL), returning an existing code saves space, and an index on a hash of the URL makes it cheap. **For account links (Bitly), never dedupe across owners**, because two customers shortening the same URL each want their own click counts and their own ability to delete. Per-owner dedupe, keyed on `(owner_id, sha256(long_url))`, is reasonable.

### 102.5.6 The redirect path

The second hard part: 32,000 requests per second, under 50 milliseconds, concentrated on one key.

**Which status code.** This is a product decision with an analytics consequence:

| Code | Cached by browsers | Method preserved | Analytics | Use when |
|---|---|---|---|---|
| `301 Moved Permanently` | **Yes, often indefinitely** | No | **Repeat clicks invisible** | Destination never changes and analytics do not matter |
| `302 Found` | No, unless headers say so | Not guaranteed | Every click seen | **Default for an analytics product** |
| `307 Temporary Redirect` | No, unless headers say so | Yes | Every click seen | Same as 302, stricter semantics |
| `308 Permanent Redirect` | Yes | Yes | Repeat clicks invisible | Rare for shorteners |

**A 301 is a promise to the whole internet that the destination will never change.** Browsers honour it by caching, which is why Section 102.1's click counts fell, and it also means an owner who later edits the destination cannot reach users whose browsers already cached the old one. If the product lets owners edit destinations, it must not use 301. Some shorteners choose 301 anyway for search-engine reasons and accept the undercount; the important thing is to choose knowingly. `Cache-Control: private, max-age=0` on a 302 keeps shared caches and browsers from storing it.

**Three cache layers, because one hot key defeats one cache:**

```
L1  in-process Caffeine cache, per instance, ~100k entries, TTL 60 s
      absorbs the hot key entirely: a viral link is ONE map lookup
L2  Redis, the shared hot set, ~2.5 GB, TTL 24 h
      absorbs the long tail across instances
L3  PostgreSQL read replicas
      only on a miss in both
```

**The L1 cache is what solves the hot key.** A single Redis node serving 32,000 requests per second for one key is fine in raw throughput, but it is one shard and one network hop per redirect. A local cache makes the viral link cost nothing beyond a hash map lookup on each of the redirect instances, and Redis sees one request per instance per minute.

**Negative caching.** A scanner requesting random codes misses every layer and lands on the database. Cache "this code does not exist" for a short time, and rate-limit 404s per client IP (Chapter 62). A Bloom filter of all existing codes (Chapter 49) is an alternative that rejects non-existent codes without any lookup, at the cost of rebuilding it periodically since Bloom filters do not support deletion.

```java
@RestController
public class RedirectController {

    private final LinkResolver resolver;
    private final ClickPublisher clicks;

    public RedirectController(LinkResolver resolver, ClickPublisher clicks) {
        this.resolver = resolver;
        this.clicks = clicks;
    }

    @GetMapping("/{code:[0-9A-Za-z][0-9A-Za-z_-]{2,31}}")
    public ResponseEntity<Void> redirect(@PathVariable String code,
                                         @RequestHeader("Host") String host,
                                         HttpServletRequest request) {
        String domain = host.toLowerCase(Locale.ROOT);
        ResolvedLink link = resolver.resolve(domain, code);

        return switch (link.state()) {
            case ACTIVE -> {
                // Fire and forget. The redirect NEVER waits for analytics.
                clicks.publish(ClickEvent.from(domain, code, request));
                yield ResponseEntity.status(HttpStatus.FOUND)
                        .location(URI.create(link.longUrl()))
                        .header(HttpHeaders.CACHE_CONTROL, "private, max-age=0")
                        .build();
            }
            case EXPIRED, DELETED -> ResponseEntity.status(HttpStatus.GONE).build();
            case DISABLED         -> ResponseEntity.status(HttpStatus.FOUND)
                        .location(URI.create("/warning?c=" + code)).build();
            case NOT_FOUND        -> ResponseEntity.notFound().build();
        };
    }
}
```

```java
@Component
public class LinkResolver {

    private final Cache<String, ResolvedLink> local = Caffeine.newBuilder()
            .maximumSize(100_000)
            .expireAfterWrite(Duration.ofSeconds(60))
            .build();

    private final StringRedisTemplate redis;
    private final LinkRepository replicas;

    public LinkResolver(StringRedisTemplate redis, LinkRepository replicas) {
        this.redis = redis;
        this.replicas = replicas;
    }

    public ResolvedLink resolve(String domain, String code) {
        String key = domain + "/" + code;
        // Caffeine's get() loads once per key under concurrency, so 10,000
        // simultaneous misses on a viral code produce ONE load, not 10,000.
        return local.get(key, k -> loadShared(k, domain, code));
    }

    private ResolvedLink loadShared(String key, String domain, String code) {
        String cached = redis.opsForValue().get("link:" + key);
        if (cached != null) return ResolvedLink.deserialize(cached);

        ResolvedLink link = replicas.find(domain, code)
                .map(ResolvedLink::of)
                .orElse(ResolvedLink.NOT_FOUND);

        // Negative results cached briefly; positive results for a day.
        Duration ttl = link == ResolvedLink.NOT_FOUND ? Duration.ofMinutes(5) : Duration.ofHours(24);
        redis.opsForValue().set("link:" + key, link.serialize(), ttl);
        return link;
    }
}
```

**Expiry is evaluated at read time** inside `ResolvedLink.of`, by comparing `expires_at` to the current time, so a cached link stops redirecting the moment it expires without waiting for the cache to drop it. A periodic job then marks expired rows; the redirect never depends on that job having run.

**Disabling a link must beat the cache.** When abuse is reported, the moderation service updates the row, deletes the Redis key, and publishes an invalidation event that every redirect instance consumes to evict from L1. Without that event, a malicious link keeps redirecting for up to the L1 TTL on every instance, which is why the TTL is short (Chapter 34).

**Edge caching.** A CDN (Chapter 32) or edge compute platform can serve redirects from points of presence near the user, which is the only way to hit 50 milliseconds p99 for users on another continent from the origin. The catch is analytics: a redirect served from the edge never reaches the origin. **If redirects are cached at the edge, clicks must be collected at the edge**, by streaming edge request logs into the click pipeline, or by running the lookup in an edge worker that emits the event itself. Caching at the edge without moving click collection there is Section 102.1's 301 mistake made one layer down.

### 102.5.7 Click analytics: the Bitly extension

The third hard part, and what Section 102.1's synchronous insert got wrong.

**The rule is Chapter 2's: if the user is not waiting for it, get it off the request path.** The person clicking a link is waiting for the destination, not for a row in a clicks table.

```
redirect instance --(async, buffered)--> Kafka: clicks
                                            |
                            stream processor (enrich, bot-filter)
                                            |
                         +------------------+------------------+
                         v                                     v
                ClickHouse raw + rollups               Redis HLL uniques
                         |
                  stats API reads rollups
```

**The publisher must never block the redirect,** including when Kafka is slow or down:

```java
@Component
public class ClickPublisher {

    private final KafkaTemplate<String, ClickEvent> kafka;
    private final MeterRegistry metrics;

    public ClickPublisher(KafkaTemplate<String, ClickEvent> kafka, MeterRegistry metrics) {
        this.kafka = kafka;
        this.metrics = metrics;
    }

    public void publish(ClickEvent event) {
        try {
            // Keyed by link so one link's clicks land on one partition, which keeps
            // per-link aggregation local to one consumer. The producer batches
            // (linger.ms) and has a bounded buffer with max.block.ms set near zero.
            kafka.send("clicks", event.domain() + "/" + event.code(), event)
                 .whenComplete((r, ex) -> {
                     if (ex != null) metrics.counter("clicks.dropped").increment();
                 });
        } catch (Exception e) {
            // Buffer full or broker unreachable: drop the event, count the drop,
            // and keep redirecting. A lost click is a rounding error; a failed
            // redirect is a broken link.
            metrics.counter("clicks.dropped").increment();
        }
    }
}
```

With `max.block.ms` set to a few milliseconds and a bounded `buffer.memory`, a Kafka outage degrades analytics, not redirects. **That is a deliberate ordering of the two requirements**, and Section 102.5.1 states it: redirects at 99.99%, analytics approximate. If losing clicks is unacceptable for a contractual reason, write events to a local append-only file and ship it asynchronously, which still keeps the broker off the request path.

**Keying by link creates a hot partition during a viral event**, since all 32,000 clicks per second for one link land on one partition. Two answers: pre-aggregate in the redirect instance (count clicks per link per second in memory and publish one event per link per second carrying a count), or key by a random salt and aggregate in two stages. Pre-aggregation reduces Kafka traffic by orders of magnitude during exactly the event that threatens it.

**Enrichment happens in the stream processor, not the redirect.** Geography comes from a GeoIP lookup on the client IP; the raw IP is then discarded, because storing it turns the analytics store into a personal data store with retention and deletion obligations (Chapter 68). The referrer is reduced to its host. The user agent becomes a device class.

**Bot filtering matters more than it sounds.** Link preview fetchers in messaging apps, security scanners in corporate email gateways, and crawlers all request short links, often within seconds of a link being posted. Email security gateways that pre-click every link in an inbound message can make a campaign look as if it had a 100% click rate. Filter known bot user agents, flag clicks from known scanner IP ranges, and keep `is_bot` as a column rather than dropping the rows, so the filter can be improved and rerun.

**Unique visitors with HyperLogLog.** Counting distinct visitors exactly needs a set per link per day; HyperLogLog gives about 0.81% standard error in at most 12 KB per key:

```redis
PFADD   uniq:sho.rt/spring-sale:2026-12-03  "v:9f2c1e..."   # hashed visitor id
PFCOUNT uniq:sho.rt/spring-sale:2026-12-03
PFMERGE uniq:sho.rt/spring-sale:2026-w49  uniq:sho.rt/spring-sale:2026-12-01 uniq:sho.rt/spring-sale:2026-12-02 uniq:sho.rt/spring-sale:2026-12-03
EXPIRE  uniq:sho.rt/spring-sale:2026-12-03  3456000
```

`PFMERGE` is what makes HyperLogLog the right structure here: daily sketches merge into weekly and monthly ones without double counting a visitor who came back, which daily counters can never do.

**Reading stats** queries the rollup:

```sql
SELECT day, country, sum(clicks) AS clicks
FROM clicks_daily_mv
WHERE domain = 'sho.rt' AND code = 'spring-sale'
  AND day BETWEEN '2026-12-01' AND '2026-12-03'
GROUP BY day, country
ORDER BY day, clicks DESC;
```

### 102.5.8 Custom domains: the other Bitly extension

A customer wants `go.acme.com/launch` instead of `sho.rt/aZ3kQ9x`. Bitly calls these branded short domains. Three things change.

**Routing.** The customer points their domain at the shortener: a `CNAME` for a subdomain, or `A` and `AAAA` records to the shortener's anycast addresses for an apex domain, since an apex cannot hold a `CNAME` (Chapter 31). The redirect service reads the `Host` header, which is why the code above lowercases it and why the primary key includes `domain`.

**Verification.** Before accepting a domain, prove the customer controls it, usually with a TXT record containing a token. Without verification, a customer can claim a domain they do not own and serve redirects from it the moment its owner points DNS there.

**TLS, which is the genuinely hard part.** Every custom domain needs a certificate, and there may be hundreds of thousands of domains. The workable pattern is automated ACME issuance (Let's Encrypt or another ACME CA) after verification, certificates stored centrally, and the TLS terminator selecting the certificate by SNI at handshake time (Chapter 68). The operational traps are the CA's rate limits during bulk onboarding, renewals for domains whose owners have since pointed DNS elsewhere (renewal fails, which is correct, and must not page anyone), and certificate lookup latency on the handshake path, which needs its own cache.

```
Customer DNS: go.acme.com CNAME custom.sho.rt
                         |
   TLS terminator: SNI "go.acme.com" -> cert store (cached) -> handshake
                         |
   Redirect service: Host "go.acme.com", path "/launch"
                         -> resolve(domain="go.acme.com", code="launch")
```

**Per-domain configuration** follows naturally: a custom 404 page, a default destination for the bare domain, and per-domain analytics. Each is a column on a `domains` table, read through the same cache layers as links.

### 102.5.9 Abuse, expiry, and the durability promise

**Shorteners are a favourite tool of phishing,** because a short code hides the destination. Every serious shortener scans destinations at creation (Google Safe Browsing or a similar reputation service, plus an internal blocklist), rescans periodically because destinations change after a link is created, and can disable a link globally within seconds. Twitter's `t.co` wraps every link posted on the platform partly so that it can check destinations against malicious-site lists at click time, not just at creation.

**Creation must be rate limited** per account and per IP (Chapter 62), with CAPTCHA or account verification for anonymous creation. Otherwise the shortener becomes free infrastructure for spam campaigns, and its domain ends up on blocklists that break every legitimate link too, which is a failure mode unique to shared-domain products.

**Expiry and deletion** never free the code for reuse. The row stays, marked expired or deleted, and the redirect returns `410`. Reissuing a code means a poster printed last year now points at a stranger's destination.

**Durability is the product.** Links live in PostgreSQL with synchronous replication to at least one standby (Chapter 48), point-in-time recovery, and backups tested by restoring them. Google's turndown of goo.gl is the reference for what is at stake: it stopped accepting new links in 2019 and later announced that existing links would stop redirecting, which affected links embedded across years of documents and printed material. A link is a promise the service makes on behalf of everyone who published it.

### 102.5.10 Scaling and failure handling

**Scaling, component by component:**

| Component | How it scales | Limit to watch |
|---|---|---|
| Redirect service | Stateless, add instances (Chapter 23) | L1 hit rate, GC pauses |
| L1 cache | Per instance, automatic | Memory per instance |
| Redis | One node with a replica, then Redis Cluster if the hot set grows | Single-key throughput, already absorbed by L1 |
| PostgreSQL | One primary, read replicas | Replica lag on newly created links |
| Kafka | Partitions keyed by link, pre-aggregated in instances | Hot partition during viral events |
| ClickHouse | Shards by `(domain, code)` hash | Merge backlog |
| Creation service | Stateless, separate deployment from redirects | Database primary, comfortably |

**Separate the create and redirect deployments.** They have different availability targets, different scaling curves, and different failure blast radii. A bad deploy of the dashboard must not be able to break redirects.

**Read-your-writes on create.** A link created on the primary and immediately clicked may miss on a lagging replica. The creation service writes the new link into Redis as part of the create, so the first redirect finds it in L2 without touching a replica (Chapter 47).

**Failure handling, box by box:**

| Failure | User sees | Design response |
|---|---|---|
| Redis down | Slightly slower redirects | L1 absorbs hot links; misses go to replicas, protected by a circuit breaker (Chapter 60) |
| Replicas down | Hot links still work | L1 and L2 serve; cold links fail until replicas return; promote or fall back to primary with a concurrency limit |
| Primary down | Creates fail with 503 | Redirects unaffected. Fail over (Chapter 48); creation retries with idempotency keys |
| Kafka down | Nothing | Click events dropped and counted; analytics gap flagged in the stats API |
| ClickHouse down | Stale dashboard | Kafka retains events; consumers catch up when it returns |
| Region down | Redirects from another region | DNS or anycast steers traffic (Chapter 31); links are replicated cross-region asynchronously |
| Viral spike | Nothing | L1 absorbs it; click pre-aggregation protects Kafka |

**The pattern across the table is that redirects depend on as little as possible.** In the steady state a hot redirect touches only the instance's own memory, and nothing else in the system can make it fail.

### 102.5.11 TinyURL versus Bitly

Same core, different constraints:

| Dimension | TinyURL-style | Bitly-style |
|---|---|---|
| Users | Anonymous | Accounts, teams, API keys |
| Code | Random, or deduplicated per URL | Random per owner, never deduplicated across owners |
| Expiry | Typically never | Optional, per link |
| Destination edits | No | Often yes, so 301 is ruled out |
| Analytics | None or a public counter | The product: time series, geography, referrers, uniques |
| Domains | One | Shared plus branded custom domains |
| Redirect code | 301 is defensible | 302 or 307 |
| Abuse exposure | High, anonymous creation | Lower, accounts are accountable |
| The hard part | Code generation and durability | The click pipeline and custom-domain TLS |

**In an interview, ask which one is meant.** "Design TinyURL" and "Design Bitly" share a diagram and differ in where the time should be spent.

## 102.6 Architecture Diagram

```mermaid
graph TB
    U[Browser clicks sho.rt/aZ3kQ9x] --> DNS[DNS / anycast]
    DNS --> EDGE[Edge PoP<br/>TLS by SNI<br/>per-IP limits]
    EDGE --> RS[Redirect service<br/>stateless<br/>L1 Caffeine cache]
    RS --> RD[(Redis<br/>hot set + negative cache)]
    RD -.miss.-> PGR[(PostgreSQL replicas)]
    PGP[(PostgreSQL primary<br/>links, domains)] --> PGR
    RS -.async, buffered.-> K[[Kafka: clicks<br/>pre-aggregated per link]]

    API[Client / dashboard] --> CS[Creation service<br/>validate, generate, insert]
    CS --> PGP
    CS --> RD
    CS --> SB[Safe Browsing<br/>and blocklist]

    K --> SP[Stream processor<br/>GeoIP, bot filter]
    SP --> CH[(ClickHouse<br/>raw + daily rollups)]
    SP --> HLL[(Redis HLL<br/>unique visitors)]
    STATS[Stats API] --> CH
    STATS --> HLL

    MOD[Moderation] --> PGP
    MOD -.invalidate.-> RS
```

```
                       browser: GET sho.rt/aZ3kQ9x
                                  |
                       DNS / anycast  ->  EDGE PoP (TLS by SNI, per-IP limits)
                                  |
                  +---------------v----------------+
                  |  REDIRECT SERVICE (stateless)  |   99.99%, p99 < 50 ms
                  |  L1 Caffeine: viral link = one |
                  |  map lookup, no network        |
                  +-------+----------------+-------+
                          |                 \  async, buffered, drop on failure
                     L2 Redis                \
                 (hot set, 404 cache)       Kafka: clicks (pre-aggregated)
                          | miss                  |
                  PostgreSQL replicas       stream processor
                          ^                 (GeoIP, bot filter, drop raw IP)
                          | replication      |                 |
   CREATION SVC ---> PostgreSQL primary   ClickHouse          Redis HLL
   validate, Safe     (links, domains)    raw + rollups       uniques
   Browsing, random   ON CONFLICT         |
   code, conditional  DO NOTHING          STATS API  (approximate, lagSeconds)
   insert, warm Redis

   MODERATION: disable row -> delete Redis key -> broadcast L1 eviction
```

## 102.7 Request Flow

**Creating a link:**

```mermaid
sequenceDiagram
    participant C as Client
    participant CS as Creation service
    participant V as Safe Browsing
    participant PG as PostgreSQL primary
    participant R as Redis

    C->>CS: POST /v1/links, Idempotency-Key
    CS->>R: idempotency key seen?
    R-->>CS: no
    CS->>V: check destination
    V-->>CS: clean
    CS->>CS: random 7-char code
    CS->>PG: INSERT ON CONFLICT DO NOTHING
    PG-->>CS: 1 row inserted
    CS->>R: SET link:sho.rt/aZ3kQ9x, warm L2
    CS->>R: store idempotency key with response
    CS-->>C: 201 Created, shortUrl
```

**A redirect during a viral spike:**

```mermaid
sequenceDiagram
    participant B as Browser
    participant E as Edge
    participant RS as Redirect instance
    participant L1 as L1 cache
    participant R as Redis
    participant K as Kafka

    B->>E: GET /aZ3kQ9x
    E->>RS: forward, Host sho.rt
    RS->>L1: get sho.rt/aZ3kQ9x
    L1-->>RS: hit, ACTIVE, not expired
    RS->>RS: count click in memory for this second
    RS-->>B: 302 Found, Location destination
    Note over RS,K: once per second per link, not per click
    RS->>K: ClickBatch aZ3kQ9x, count 412
    Note over B,R: Redis and PostgreSQL were not touched
```

1. **The create path checks idempotency, validates the destination, and inserts conditionally,** so retries are safe and collisions become retries rather than overwrites.
2. **The create warms Redis,** so the first click does not depend on replica lag.
3. **A hot redirect is served from process memory,** with Caffeine coalescing concurrent misses into one load.
4. **The response is a 302 with `Cache-Control: private, max-age=0`,** so every click returns and is counted.
5. **Click events are aggregated per link per second and published asynchronously,** so a viral event produces a small, steady stream instead of a firehose on one partition.

## 102.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Code generator | Unique, short, unguessable codes | Hash truncation collides; counters enumerate | Random codes with conditional insert; permuted counters if ranges are needed |
| Conditional insert | Atomic uniqueness | Upsert overwrites an existing link | `ON CONFLICT DO NOTHING`, never update on create |
| Alias validator | Custom codes | Aliases shadow application routes | Reserved word list, character set, minimum length |
| Destination validator | Abuse prevention | Phishing links on a trusted domain | Safe Browsing at create, periodic rescans, global disable |
| L1 cache | Absorbs hot keys | Stale disabled links | Short TTL plus broadcast eviction |
| L2 Redis | Shared hot set | Stampede on miss | Per-key load coalescing in L1, negative cache |
| Links database | Durable source of truth | Data loss breaks printed links forever | Synchronous standby, PITR, tested restores |
| Redirect handler | The product | Synchronous analytics write | Fire and forget, bounded buffer, drop on failure |
| Status code policy | Cacheability | 301 hides repeat clicks and blocks edits | 302 or 307 for analytics products |
| Click pipeline | Analytics | Hot partition on viral link | Per-instance pre-aggregation |
| Bot filter | Analytics accuracy | Scanners inflate clicks | Flag, do not drop, so rules can improve |
| Uniques | Distinct visitors | Exact sets per link are huge | HyperLogLog, merged across days |
| Custom domain TLS | Branded links | Certificate issuance and renewal at scale | ACME automation, SNI lookup cache |

## 102.9 Production Example

**Bitly** is unusually well documented for its size because of what it open-sourced. **NSQ, the realtime distributed messaging platform, was built at Bitly** to move the event stream generated by link clicks and API calls through their processing pipeline, and its design (no single broker, messages pushed to consumers, at-least-once delivery) reflects exactly Section 102.5.7's need: a high-volume stream whose producers must never block. **Bitly also open-sourced dablooms**, a scalable counting Bloom filter built for fast membership checks against a large, changing set of URLs such as known-bad links, which is Section 102.5.9's abuse problem meeting Chapter 49's data structure. Bitly's link redirects being served by its own infrastructure is what makes click analytics, its core product, possible at all.

**Twitter's `t.co`** is the other well-known design. Every link posted on Twitter is wrapped, regardless of its length, so the shortener is used for safety (destinations checked against lists of malicious sites when clicked) and for measurement, rather than for saving characters. It is the high-creation-throughput case that motivates Section 102.5.5's range allocation, because every tweet with a link creates one.

**Flickr's ticket servers**, described in their 2010 engineering post, are the reference for range-based ID generation: two MySQL servers issuing IDs from auto-increment with offset increments, cheap and simple. Chapter 42's Snowflake IDs are the coordination-free alternative.

**The goo.gl turndown** is the durability lesson in Section 102.5.9, and **the *Gone in Six Characters* study** is the enumeration lesson in Section 102.5.5. Together they cover the two ways a shortener betrays the people who published its links: losing them, and exposing them.

## 102.10 Advantages

- **The write path is tiny,** so one relational primary provides strong uniqueness with no distributed coordination.
- **Reads cache almost perfectly,** because links are immutable or nearly so, and a hot link costs one in-memory lookup.
- **Random codes need no coordination** and are unguessable at low occupancy.
- **Asynchronous analytics** keeps the redirect's latency and availability independent of the click pipeline.
- **`(domain, code)` keys** make custom domains a configuration feature rather than a migration.
- **HyperLogLog and rollups** make analytics cheap to store and fast to query.
- **The design degrades gracefully:** almost every dependency can fail while hot redirects continue.

## 102.11 Limitations

- **Short codes are guessable in principle.** Unguessability holds only while occupancy stays low, and short codes must never be treated as secrets for sensitive content.
- **Analytics are approximate** by design: dropped events under failure, bot filtering heuristics, HyperLogLog error.
- **302 redirects cost a round trip on every click,** which 301 would avoid for repeat visitors.
- **Edge caching and accurate analytics conflict** unless clicks are collected at the edge.
- **Cache invalidation for disabled links** is bounded by the L1 TTL if the broadcast is missed.
- **A shared domain shares reputation,** so abuse by one customer can get every customer's links blocked.
- **Custom domain TLS** adds certificate lifecycle management at large scale.

## 102.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Random codes | No coordination, unguessable | Rare retries, no ordering | Counters enumerate; hashes collide |
| Range allocation | No database call per code | Needs a permutation to hide order | A round trip per create |
| Seven characters | 3.5 trillion codes | One more character than six | Occupancy rises, collisions and guessing rise |
| 302 over 301 | Every click counted, destinations editable | A round trip per repeat click | Repeat clicks invisible, edits ignored |
| L1 in-process cache | Hot key costs nothing | Staleness up to the TTL | Viral link hammers one Redis shard |
| Async click events | Redirect independent of analytics | Events can be lost | Section 102.1's outage |
| Pre-aggregation | Small, steady click stream | Per-click detail lost in transit | Hot partition during viral events |
| Separate analytics store | Each store fits its shape | Two systems to run | Clicks and links compete for one primary |
| Never reuse codes | Links never point at strangers | Code space consumed forever | Old posters redirect to new owners |
| Edge redirects | Low global latency | Clicks must be collected at the edge | 50 ms p99 is unreachable far from origin |

The trade at the centre: **the redirect is allowed to depend on almost nothing, and analytics is allowed to be slightly wrong.** Every component choice follows from ranking those two requirements explicitly.

## 102.13 Common Mistakes

- **Hashing and truncating** without a collision check, or with an upsert that overwrites.
- **Sequential codes** on a public shortener, inviting enumeration.
- **A separate `SELECT` then `INSERT`** for uniqueness, which races.
- **Writing a click row synchronously** on every redirect.
- **Using 301 without deciding to,** then losing analytics and the ability to edit destinations.
- **A single cache layer,** so the viral link becomes a Redis hot key.
- **No negative caching,** so scanners reach the database.
- **Keying links by code alone,** making custom domains a migration.
- **Reusing deleted or expired codes.**
- **Deduplicating long URLs across accounts,** merging two customers' analytics.
- **Sharding the links table** for 3 writes per second.
- **Counting scanner and preview-bot clicks** as human clicks.
- **Storing raw IP addresses** in analytics forever.
- **Caching at the edge** without moving click collection there.

## 102.14 Interview Questions

1. How long should the short code be? Show the arithmetic.
2. Compare hashing, counters, and random generation for codes. Which would you choose and why?
3. Why is `SELECT` then `INSERT` wrong for uniqueness, and what replaces it?
4. 301 or 302? What changes if owners can edit destinations?
5. One link receives 30,000 requests per second. Walk through what protects the system.
6. How do you count clicks without slowing down the redirect?
7. How would you count unique visitors per link per month?
8. How do you support custom domains? What is the hardest part?
9. A link is reported as phishing. How quickly can you stop it redirecting, and what bounds that time?
10. Does the links table need sharding? Justify with numbers.
11. How do you prevent enumeration of links?
12. What changes between designing TinyURL and designing Bitly?

## 102.15 Production Best Practices

- **Use random seven-character codes** from a secure generator with a conditional insert. Eight or more for anything sensitive.
- **Never update on create,** and never reuse a code.
- **Key links by `(domain, code)` from day one.**
- **Use 302 or 307** if analytics or destination edits matter; choose 301 only deliberately.
- **Cache in process, then in Redis,** with per-key load coalescing and negative caching.
- **Warm the shared cache on create** so new links do not depend on replica lag.
- **Publish clicks asynchronously with a bounded, non-blocking buffer,** and count drops.
- **Pre-aggregate clicks per link per second** in each redirect instance.
- **Enrich and filter in the stream processor,** and discard raw IPs after GeoIP.
- **Use HyperLogLog for uniques** and rollups for dashboards.
- **Separate the create and redirect deployments.**
- **Scan destinations at creation and periodically,** and make global disable take effect in seconds.
- **Rate limit creation and 404s per client.**
- **Automate custom-domain verification and certificates** with ACME and SNI.
- **Treat durability as the product:** synchronous standby, PITR, tested restores.
- **Expose `approximate` and lag in the stats API** so clients know what the numbers mean.

## 102.16 Summary

A URL shortener maps a short code to a long URL and answers a request for the code with a redirect. It looks like one table and one endpoint, and Section 102.1 shows what happens when it is built that way: hash truncation collided and an upsert silently redirected a bank's customers to a gambling site, sequential codes let a scraper walk every private link in a day, a synchronous click insert let one viral link take down every redirect on the platform, and a switch to 301 to reduce load quietly destroyed the analytics customers were paying for.

**The arithmetic reframes the problem.** At 100 million links per year the write path is three per second and the link table is 50 gigabytes a year, which one PostgreSQL primary serves for a decade. The read path is a hundred times larger on average and spikes a hundredfold on a single key, and the click stream is forty times larger than the link data. The design effort belongs on the redirect and the analytics, not on scaling link storage.

**Code generation is the uniqueness problem.** Seven base62 characters give 3.5 trillion codes, so a billion links occupy 0.03% of the space, which makes random codes with a conditional insert both collision-tolerant and unguessable. Hashing and truncating collides by the birthday bound; counters are enumerable unless permuted, and a permutation hides order without being a secret. The insert itself must be the uniqueness check, never a separate query, and never an update.

**The redirect is engineered to depend on nothing.** An in-process cache makes a viral link cost one hash map lookup, Redis holds the shared hot set and negative results, replicas handle the cold tail, and disabling a link is a row update plus broadcast eviction. The status code is a product decision: a 302 returns every click to the service so it can be counted and so destinations can change, while a 301 promises the destination never changes and lets browsers hide repeat clicks.

**Analytics is a write per read, so it is moved off the read path entirely.** Clicks are aggregated in memory, published asynchronously through a buffer that drops rather than blocks, enriched and bot-filtered in a stream processor, and stored in a column store with daily rollups and HyperLogLog sketches for unique visitors. Bitly's extensions, the analytics product and branded custom domains, sit on this core: custom domains need `(domain, code)` keys, DNS verification, and automated certificates selected by SNI. And because a short link is printed and embedded where nobody will ever edit it, durability is not a non-functional detail. It is the promise the product makes on behalf of everyone who used it.

## 102.17 Quick Revision Notes

- **Two systems:** a tiny write path with a uniqueness problem, and a huge, spiky read path with an analytics firehose.
- **Numbers:** ~3 creates/s, ~300 redirects/s average, **32,000/s on one key in a spike**, 50 GB links/year, 2 TB clicks/year.
- **62^7 = 3.5 trillion.** A billion links is 0.03% occupancy.
- **Random code + `INSERT ... ON CONFLICT DO NOTHING`.** Retry on conflict. Never upsert.
- **Hash-and-truncate collides** (birthday bound). **Counters enumerate** unless permuted.
- **Never reuse codes.** Deleted and expired links return 410.
- **Primary key `(domain, code)`** makes custom domains free.
- **302 or 307 for analytics.** 301 is cached by browsers and blocks destination edits.
- **L1 in-process cache solves the hot key.** Redis for the shared hot set. Negative cache for 404s.
- **Clicks: async, buffered, drop on failure, pre-aggregated per second.** Never on the redirect path.
- **HyperLogLog for uniques**, `PFMERGE` for weeks and months. ClickHouse rollups for dashboards.
- **Edge caching requires edge click collection.**
- **Custom domains:** CNAME or anycast A records, TXT verification, ACME certificates, SNI.
- **Abuse:** Safe Browsing at create and periodically, global disable in seconds, rate-limit creation and 404s.
- **TinyURL vs Bitly:** same core; Bitly adds accounts, analytics, editable destinations, branded domains.

## 102.18 Mini Quiz

1. Why does hashing a URL and keeping six characters produce collisions long before the code space is full?
2. An engineer proposes checking whether a random code exists with `SELECT`, then inserting it. What is wrong?
3. Why can a counter-based code generator be unique but still unsafe for a public shortener?
4. Why does switching from 302 to 301 reduce load, and what does it cost?
5. A single link receives 32,000 redirects per second. Why is an in-process cache more important than Redis here?
6. Kafka is down. What should the redirect service do with click events, and why?
7. Why should deleted short codes never be reissued?
8. Why must the links table key include the domain even before custom domains are offered?

**Answers**

1. Because collisions depend on the number of pairs of links, not the number of links, which is the birthday bound. With N possible codes and n links, the expected number of colliding pairs is about n² / 2N. Six base62 characters give 56.8 billion codes, so at 50 million links the expected count is about 22,000, even though the space is less than 0.1% full. Hash truncation behaves like random selection for this purpose, so it inherits the bound, and unlike random generation it cannot simply draw again on a collision without changing the input. Any scheme that does not detect collisions at insert time will silently overwrite or misroute links at a rate that grows with the square of the dataset.

2. It is a race. Two creators can both run the `SELECT`, both see the code as free, and both insert; with an upsert or no constraint, the second silently wins and the first owner's link now points at the second owner's destination. Even with a unique constraint, the check is redundant work. The correct pattern makes the write itself the check: `INSERT ... ON CONFLICT (domain, code) DO NOTHING` and inspect the affected row count, retrying with a new code when it is zero. Uniqueness is then enforced by the database atomically, which is the only place it can be enforced correctly under concurrency.

3. A counter guarantees uniqueness, since each number is issued once, but consecutive numbers produce adjacent codes, so anyone holding one link can find its neighbours by incrementing. A scraper can walk the entire space at a few hundred requests per second, and among the links will be shared documents and private pages that their creators assumed were unguessable. A permutation, such as multiplying by a constant coprime to the space size, scatters consecutive counters while staying a bijection, which defeats casual enumeration. It is still not cryptographic, because a few known code and order pairs reveal the constants. For sensitive links, use longer random codes or a keyed block cipher.

4. A 301 tells browsers the move is permanent, and browsers cache it, often indefinitely, so a user who clicks the same link again is redirected locally without contacting the shortener. That removes the repeat-click load. It also removes the repeat clicks from the analytics, which for a product like Bitly means the numbers customers pay for are systematically low. And because the cached redirect never returns to the service, an owner who changes the destination cannot reach users whose browsers cached the old one. A 302 or 307 with `Cache-Control: private, max-age=0` returns every click, at the cost of one round trip per click.

5. Because the problem is concentration, not volume. Redis can serve 32,000 gets per second, but all of them hit the one shard that owns the key, each redirect pays a network hop, and any hiccup on that shard affects every click on the viral link. An in-process cache serves the link from each redirect instance's own memory, so the cost of a hot link is a hash map lookup and Redis sees one request per instance per TTL. Caffeine's per-key loading also coalesces concurrent misses when the entry expires, so the instance makes one Redis call instead of thousands. The hotter a key, the better a local cache works, which is the opposite of how a sharded shared cache behaves.

6. Drop the events, count the drops, and keep redirecting. The producer is configured with a bounded buffer and a near-zero blocking timeout, so when the broker is unreachable the send fails immediately rather than waiting. The requirements rank redirect availability at 99.99% and analytics as approximate, so a lost click is an acceptable rounding error, while a redirect that waits on Kafka turns an analytics outage into a broken-link outage for every user on the platform. The stats API should flag the gap so customers are not misled. If clicks must not be lost for contractual reasons, spool them to local disk and ship them later, which still keeps the broker off the request path.

7. Because the old link still exists in places nobody controls: printed posters, books, emails, PDFs, and other people's websites. Reissuing the code to a new owner means every one of those references now sends readers to a stranger's destination, which is Section 102.1's collision bug reintroduced as a policy, and potentially a phishing vector if an attacker can obtain recently released codes. Keeping the row with a deleted or expired status, and returning `410 Gone`, costs a negligible amount of code space at 0.03% occupancy and keeps every published link either correct or explicitly dead.

8. Because the key is the hardest thing to change later. If links are keyed by code alone, adding custom domains means either forcing codes to be unique across every domain, which prevents two customers from both having `/launch`, or migrating the primary key of the most important table under live traffic. Including the domain from the start costs a few bytes per row, and the redirect handler already has the domain in the `Host` header. It is Chapter 2's lesson in miniature: the decisions that are expensive to reverse are the data layout decisions, so they should be made deliberately on day one.

## 102.19 Hands-on Exercise

**Part 1: measure the birthday bound.** Generate 50 million random six-character base62 codes and count collisions. Compare with `n² / 2N`. Repeat at seven characters.

**Part 2: build the create path.** Implement Section 102.5.5's random generator with `ON CONFLICT DO NOTHING`. Run 32 concurrent threads creating links against a pre-filled table at 50% occupancy of a small code space, and verify no link is ever overwritten.

**Part 3: enumerate yourself.** Switch to a counter with base62 encoding and write a scraper that discovers every link from one sample. Add the multiplicative permutation and repeat. Then recover the permutation constants from five known codes and their creation order.

**Part 4: survive the viral link.** Load test the redirect service at 30,000 requests per second on one code with only Redis caching. Add the Caffeine L1 and compare Redis load, p99 latency, and behaviour when Redis is restarted mid-test.

**Part 5: break analytics.** Write clicks synchronously to PostgreSQL and repeat Part 4. Then move to asynchronous Kafka publishing with per-second pre-aggregation. Stop Kafka during the test and confirm redirects are unaffected and drops are counted.

**Part 6: 301 versus 302.** Serve a link with each code and click it ten times in a browser. Compare how many requests reach your service. Change the destination and observe which browsers still go to the old one.

**Part 7: uniques.** Feed a million synthetic visitor ids, with repeats across days, into daily HyperLogLog keys. Merge them into a weekly key and compare with the exact distinct count.

**Part 8: custom domains.** Point a domain you control at a local redirect service, verify it with a TXT record, obtain a certificate from Let's Encrypt's staging environment, and serve it by SNI.

## 102.20 Further Reading

- Martin Georgiev and Vitaly Shmatikov, *Gone in Six Characters: Short URLs Considered Harmful for Cloud Services* (2016), for the enumeration risk measured on real services.
- Flickr Engineering, *Ticket Servers: Distributed Unique Primary Keys on the Cheap* (2010), for range-based ID generation.
- The NSQ documentation and design notes, originally from Bitly, for a click-scale event pipeline.
- Bitly's open-source dablooms project, for scalable counting Bloom filters applied to URL blocklists.
- RFC 9110, *HTTP Semantics*, sections on 301, 302, 307, and 308, for the exact redirect semantics.
- Philippe Flajolet and colleagues, *HyperLogLog: the analysis of a near-optimal cardinality estimation algorithm* (2007), and the Redis documentation for `PFADD`, `PFCOUNT`, and `PFMERGE`.
- The Google Safe Browsing API documentation, for destination scanning.
- RFC 8555, *Automatic Certificate Management Environment (ACME)*, for automated certificates at custom-domain scale.
- Chapter 2 for the exercise this chapter answers, Chapter 20 for idempotency, Chapter 32 for CDNs, Chapters 33 and 34 for caching and invalidation, Chapter 49 for Bloom filters, Chapter 50 for hot keys, Chapter 53 for Kafka, Chapter 62 for rate limiting, and Chapters 75 to 79 for the estimation method.

---

**Next chapter: Chapter 103, WhatsApp.** A messaging system for billions of users: millions of persistent connections per region, store-and-forward delivery with the ticks that prove it, group fan-out, and end-to-end encryption that means the server never sees what it delivers.
