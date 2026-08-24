# Chapter 62: Rate Limiting

## 62.1 Problem Statement

The tracking platform exposes a public API. One customer's integration has a bug: a retry loop with no backoff, running in a scheduled job across forty of their servers.

**They generate 180,000 requests per second against an API sized for 12,000.**

**Everything goes down for everyone.** Not just that customer's requests. The database saturates, connection pools exhaust, and every other customer's integration starts timing out. One misconfigured client took out a platform serving four hundred organisations.

A rate limit is added. It makes things worse in three new ways.

**A fixed window of 12,000 per minute allows 24,000 in one second.** Requests arriving at 11:59:59.9 and 12:00:00.1 fall in different windows, so the boundary permits double the limit instantaneously, which is exactly when the database falls over.

**The limit is enforced per instance.** With sixty API instances each allowing 200 requests per second, the real limit is 12,000 per second per client, not the intended 200. Under uneven load balancing it is unpredictable.

**And a well-behaved customer gets throttled** because the limit is global rather than per client, so the noisy integration consumes the entire budget and everyone else is rejected.

**Then a fourth problem:** rejected clients retry immediately, so the rejection load is itself a load, and the limiter is now the bottleneck.

**A rate limit is not a configuration value. It is a distributed system with its own algorithm, its own storage, its own failure modes, and its own effect on client behaviour.**

## 62.2 Why This Problem Exists

**Capacity is finite and demand is not.** Without an explicit limit, the system's limit is discovered by failing, and failure under overload is not graceful.

**One client can consume everything.** Fair sharing does not happen by itself, so a single bad integration is indistinguishable from a denial of service attack in its effects.

**Counting requests across a fleet requires shared state,** which is a distributed systems problem with latency, availability, and consistency trade-offs.

**Time windows have edges,** and naive windowing permits bursts at the boundary that defeat the limit's purpose.

**And rejecting a request is not free.** It costs a connection, a thread, and often a retry, so a limiter that rejects badly can consume as much capacity as serving would have.

## 62.3 Real World Analogy

A nightclub door, and the four ways of counting.

**No limiter:** everyone enters until the building is dangerously full, at which point nobody can move and the evening is ruined for everybody. That is Section 62.1's first paragraph.

**Fixed window:** the doorman admits 100 people per hour, resetting on the hour. At 10:59 he admits the last 100 of that hour, and at 11:01 he admits 100 more. Two hundred people entered in two minutes, and the building cannot hold them. **The boundary is the flaw.**

**Sliding window:** he counts how many entered in the last sixty minutes, continuously. No boundary, no burst. It requires remembering when each person entered, which is more work.

**Token bucket:** a bowl of tokens by the door, refilled at a steady rate, holding at most 100. Entering costs a token. If the club has been quiet the bowl is full and a coach party of 100 can enter at once, then nobody until the bowl refills. **Bursts are permitted up to the bucket size, and the long-run average is the refill rate.**

**Leaky bucket:** people enter a queue and are admitted at exactly one every thirty seconds, regardless of arrival rate. Perfectly smooth output, and a coach party waits. **Output rate is constant; arrival bursts are absorbed by the queue, and the queue can overflow.**

**And the distributed problem:** the club has four doors. If each doorman counts independently and allows 100, four hundred people enter. They need a shared count, and asking a central office before admitting each person is slow.

## 62.4 Simple Explanation

**Rate limiting caps how many requests a client may make in a period, rejecting or delaying the excess.**

**Four algorithms, and the differences are real:**

```
FIXED WINDOW            counter per period, resets at the boundary
  simple, cheap         FLAW: 2x the limit across a boundary

SLIDING WINDOW LOG      timestamp per request, count those in the window
  exact                 COST: memory proportional to the limit

SLIDING WINDOW COUNTER  weighted blend of the current and previous window
  approximate, cheap    THE PRACTICAL DEFAULT

TOKEN BUCKET            tokens refill at a rate, requests consume one
  allows bursts         THE OTHER PRACTICAL DEFAULT

LEAKY BUCKET            queue drains at a fixed rate
  perfectly smooth      adds latency; queue can overflow
```

**Choosing between them:**

| Need | Use |
|---|---|
| API limits where occasional bursts are fine | **Token bucket** |
| Strictly smooth downstream load | **Leaky bucket** |
| Accurate limits, cheap, no boundary burst | **Sliding window counter** |
| Exact enforcement, low limits | Sliding window log |
| Nothing. It is never the right answer alone | Fixed window |

**The three dimensions of any limit:**

```
WHAT is limited:   requests, bytes, cost units, concurrent connections
WHO is limited:    per API key, per user, per IP, per endpoint, global
WHERE enforced:    edge, gateway, service, or a combination
```

**And the crucial design point that Section 62.1 missed:**

```
LIMIT PER CLIENT, NOT GLOBALLY.

A global limit means one bad client consumes everyone's budget,
which is the fairness failure. A per-client limit means the bad
client is throttled and everyone else is unaffected.

Then add a global limit BEHIND it as a backstop, for the case
where many clients are individually within their limits and
the aggregate still exceeds capacity.
```

## 62.5 Technical Deep Dive

### 62.5.1 The algorithms, implemented

**Fixed window**, shown to explain why it is wrong:

```java
// Section 62.1's second problem. A client can send 12,000 at
// 11:59:59.999 and 12,000 at 12:00:00.001 = 24,000 in 2 ms.
String key = "rl:" + clientId + ":" + (now.getEpochSecond() / 60);
long count = redis.incr(key);
if (count == 1) redis.expire(key, 120);
return count <= limit;
```

**Sliding window counter.** Cheap, and it removes the boundary burst by weighting the previous window:

```lua
-- Weighted estimate: the previous window contributes in proportion
-- to how much of it still falls inside the sliding window.
-- Accurate to a few percent, at two counters per client.
local now      = tonumber(ARGV[1])
local window   = tonumber(ARGV[2])
local limit    = tonumber(ARGV[3])

local currentKey  = KEYS[1] .. ':' .. math.floor(now / window)
local previousKey = KEYS[1] .. ':' .. (math.floor(now / window) - 1)

local current  = tonumber(redis.call('GET', currentKey))  or 0
local previous = tonumber(redis.call('GET', previousKey)) or 0

-- How far into the current window are we?
local elapsed = (now % window) / window
local estimate = previous * (1 - elapsed) + current

if estimate >= limit then return 0 end

redis.call('INCR', currentKey)
redis.call('EXPIRE', currentKey, window * 2)
return 1
```

**Token bucket.** The most flexible, and the standard choice for public APIs:

```lua
-- Lazy refill: compute tokens from elapsed time rather than
-- running a background refiller. Atomic because it is one script.
local now      = tonumber(ARGV[1])   -- seconds, fractional
local rate     = tonumber(ARGV[2])   -- tokens per second
local capacity = tonumber(ARGV[3])   -- burst size
local cost     = tonumber(ARGV[4])   -- usually 1

local state = redis.call('HMGET', KEYS[1], 'tokens', 'ts')
local tokens = tonumber(state[1]) or capacity
local ts     = tonumber(state[2]) or now

-- Refill for the elapsed time, capped at capacity.
tokens = math.min(capacity, tokens + (now - ts) * rate)

if tokens < cost then
    redis.call('HMSET', KEYS[1], 'tokens', tokens, 'ts', now)
    redis.call('EXPIRE', KEYS[1], math.ceil(capacity / rate) * 2)
    -- Return how long until enough tokens exist: this becomes Retry-After.
    return {0, math.ceil((cost - tokens) / rate)}
end

tokens = tokens - cost
redis.call('HMSET', KEYS[1], 'tokens', tokens, 'ts', now)
redis.call('EXPIRE', KEYS[1], math.ceil(capacity / rate) * 2)
return {1, 0}
```

**Two parameters, two meanings:**

```
rate     = the sustained throughput a client is entitled to
capacity = how much burst is allowed

rate=100/s, capacity=100   -> a client idle for 1 s may send 100 at once
rate=100/s, capacity=1000  -> a client idle for 10 s may send 1,000 at once

Capacity should reflect how much burst your system can absorb,
which is usually a small multiple of the rate.
```

**Leaky bucket**, when downstream needs perfectly smooth input:

```java
// Requests queue and are released at a fixed rate. Nothing downstream
// ever sees a burst, and the cost is latency plus a bounded queue.
public class LeakyBucket {
    private final Queue<Request> queue = new ArrayBlockingQueue<>(1000);
    private final RateLimiter drain = RateLimiter.create(100.0);   // per second

    public boolean submit(Request r) {
        return queue.offer(r);      // false = queue full, reject immediately
    }

    @Scheduled(fixedDelay = 1)
    public void drainQueue() {
        while (drain.tryAcquire()) {
            Request r = queue.poll();
            if (r == null) return;
            downstream.process(r);
        }
    }
}
```

### 62.5.2 Distributed enforcement

Section 62.1's third problem: sixty instances each enforcing the limit independently.

| Approach | Accuracy | Latency | Availability |
|---|---|---|---|
| **Per instance, limit/N** | Poor under uneven load | None | Perfect |
| **Central store (Redis) per request** | **Exact** | One round trip per request | Depends on Redis |
| **Local with periodic sync** | Approximate | None on the hot path | Good |
| **Sticky routing per client** | Exact per client | None | Client-affinity risk |

```java
// The practical compromise: a local bucket that syncs with the
// shared store periodically. Most requests are decided locally;
// the shared state converges. Accurate enough, and fast.
public class HybridRateLimiter {

    private final ConcurrentMap<String, LocalBucket> local = new ConcurrentHashMap<>();

    public boolean tryAcquire(String clientId) {
        LocalBucket b = local.computeIfAbsent(clientId, this::fetchShare);

        // Hot path: no network call at all.
        if (b.tryConsume()) return true;

        // Local allowance spent: ask the shared store for more.
        // This is where the network cost is paid, and only when needed.
        long granted = sharedStore.requestMoreTokens(clientId, BATCH_SIZE);
        if (granted > 0) { b.add(granted); return b.tryConsume(); }
        return false;
    }

    // Each instance requests a batch of the client's global allowance,
    // so the sum across instances respects the global limit.
    @Scheduled(fixedDelay = 1000)
    public void syncUsage() {
        local.forEach((client, bucket) ->
            sharedStore.reportConsumed(client, bucket.drainConsumedCount()));
    }
}
```

**And the limiter must fail in a defined direction:**

```java
// Redis is down. What happens?
try {
    return limiter.tryAcquire(clientId);
} catch (RedisException e) {
    metrics.counter("ratelimit.store_unavailable").increment();
    // FAIL OPEN: allow traffic. The limiter's outage does not
    // become the platform's outage. Correct for most APIs.
    //
    // FAIL CLOSED: reject. Correct when the limit protects
    // something that genuinely cannot absorb overload, such as
    // a payment provider with a contractual cap.
    return failOpenPolicy;
}
```

**Fail open is usually right,** because a rate limiter exists to protect against excess load, and making it a hard dependency means its failure causes the outage it was preventing. **A local fallback limiter** covers the gap: when the shared store is unavailable, fall back to a conservative per-instance limit rather than to no limit at all.

### 62.5.3 Communicating limits to clients

Section 62.1's fourth problem: rejected clients retrying immediately.

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 12
RateLimit-Limit: 1000
RateLimit-Remaining: 0
RateLimit-Reset: 12
Content-Type: application/json

{"error": "rate_limit_exceeded",
 "message": "Limit of 1000 requests per minute exceeded.",
 "retry_after_seconds": 12}
```

**`Retry-After` is the most important header in this chapter,** because it converts a rejected client from a source of load into a cooperating one. A client that retries immediately after a 429 generates rejection load indefinitely; a client honouring `Retry-After` stops until the limit resets.

**Return limit headers on successful responses too**, so a well-behaved client can slow down before hitting the limit rather than discovering it by rejection.

```java
// Headers on EVERY response, not only on rejection. This lets a good
// client self-regulate, which is far better than throttling it.
response.setHeader("RateLimit-Limit", String.valueOf(limit));
response.setHeader("RateLimit-Remaining", String.valueOf(remaining));
response.setHeader("RateLimit-Reset", String.valueOf(secondsUntilReset));
```

**Reject cheaply.** A 429 should cost as little as possible: no database query, no authentication beyond identifying the client, no logging per request. Section 62.1's limiter became a bottleneck because rejection was as expensive as serving.

### 62.5.4 What to limit, and cost-based limiting

**Requests per second is a poor proxy for load** when requests differ enormously in cost.

```
GET /shipments/{id}          1 database read
GET /shipments?search=...    a full-text query plus 50 rows
POST /shipments/bulk         500 inserts

Limiting all three at "100 per minute" means the bulk endpoint
can consume 500x the resources of the lookup endpoint within
the same limit.
```

```java
// Cost-based: each endpoint declares its weight, and the client
// spends from a budget rather than a request count.
public int costOf(Request r) {
    return switch (r.endpoint()) {
        case "GET /shipments/{id}"  -> 1;
        case "GET /shipments"       -> 5;
        case "POST /shipments/bulk" -> 10 * r.itemCount();
        default -> 1;
    };
}
// Then: tokenBucket.tryConsume(clientId, costOf(request))
```

**GitHub and Shopify both use cost-based limiting** for their GraphQL APIs, where a single query's cost varies by orders of magnitude depending on what it requests, and a request count is meaningless.

**And layer the limits:**

```
per client per endpoint    fine-grained fairness
per client overall         one client's total
per IP                     unauthenticated abuse
global                     absolute capacity backstop
concurrent requests        protects thread pools specifically
```

**The concurrency limit is often more valuable than the rate limit**, because it directly protects the resource that actually exhausts. A client making 100 requests per second that each take 10 milliseconds uses one thread; the same rate with 5-second responses uses 500.

### 62.5.5 Beyond rejection: shedding, prioritising, and degrading

**Rejecting is not the only response to overload.**

| Response | When |
|---|---|
| **Reject with 429** | The client exceeded its own limit |
| **Queue briefly** | A short burst that will clear |
| **Shed by priority** | Global overload: drop low-value work first |
| **Degrade** | Serve a cheaper response (Chapter 60's fallback) |
| **Backpressure** | Slow the client by delaying the response |

```java
// Priority shedding under global overload. Not all requests are
// equally valuable, and dropping the cheapest to lose is far better
// than dropping uniformly.
public boolean admit(Request r) {
    double load = loadEstimator.current();      // 0.0 to 1.0
    return switch (r.priority()) {
        case CRITICAL -> true;                  // payments, always
        case HIGH     -> load < 0.95;           // user-facing reads
        case NORMAL   -> load < 0.85;           // background sync
        case LOW      -> load < 0.70;           // analytics, prefetch
    };
}
```

**This is Chapter 8's admission control**, and under genuine overload it is more valuable than a per-client rate limit, because the problem is aggregate capacity rather than any individual client's behaviour.

### 62.5.6 Where to enforce

```
CDN / edge          cheapest rejection; coarse; protects everything behind
API gateway         per-client limits, auth-aware; the usual place
Service             fine-grained, endpoint-specific, cost-aware
Database / pool     concurrency limits protecting the scarcest resource
```

**Enforce at multiple layers with different purposes**, not the same limit repeated:

```
edge:      per-IP flood protection (crude, very cheap)
gateway:   per-API-key limits (the contractual limit)
service:   per-endpoint cost limits (fairness across operations)
pool:      concurrency limits (protects threads and connections)
```

**The earlier a request is rejected, the cheaper it is.** A request rejected at the CDN costs nothing; the same request rejected in the service has already consumed a connection, a thread, authentication, and routing.

## 62.6 Architecture Diagram

```mermaid
graph TB
    C[Clients] --> E[Edge / CDN<br/>per-IP flood protection<br/>CHEAPEST rejection]
    E --> G[API gateway<br/>per-API-key token bucket<br/>the CONTRACTUAL limit]
    G --> S[Service<br/>per-endpoint COST limits]
    S --> AC{Admission control<br/>global overload:<br/>shed by PRIORITY}
    AC --> D[(Database)]

    R[(Redis: shared token buckets)] -.-> G
    L[Local bucket per instance<br/>synced periodically<br/>-> no round trip on the hot path] -.-> G

    FO[Redis down -> FAIL OPEN<br/>to a conservative LOCAL limit,<br/>never to NO limit] -.-> R

    G -->|429| H[Retry-After + RateLimit-*<br/>-> converts a rejected client<br/>from load into a cooperator]
```

```
  clients
     |
   EDGE:     per-IP flood protection      <- cheapest place to reject
     |
   GATEWAY:  per-API-KEY token bucket     <- the contractual limit
     |         local bucket + periodic sync with Redis
     |         (no round trip on the hot path)
     |         Redis down -> FAIL OPEN to a conservative local limit
     |
     |  rejected -> 429 + Retry-After + RateLimit-* headers
     |              -> the client STOPS instead of retrying immediately
     v
   SERVICE:  per-endpoint COST limits     <- a bulk write costs 500x a lookup
     |
   ADMISSION CONTROL: under GLOBAL overload, shed by PRIORITY
     |   critical (payments) always; analytics first to go
     v
   database

  PER CLIENT, not globally -> one bad integration is throttled
                              and everyone else is unaffected
  Global limit BEHIND it    -> backstop for aggregate overload
```

## 62.7 Request Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant G as Gateway
    participant L as Local bucket
    participant R as Redis
    participant S as Service

    C->>G: request (key ABC)
    G->>L: tryConsume(ABC)
    L-->>G: allowed (local allowance)
    Note over L: no network call: the hot path is in-process
    G->>S: forward
    S-->>C: 200 + RateLimit-Remaining: 847

    Note over C,R: the client's local allowance runs out
    C->>G: request
    G->>L: tryConsume(ABC)
    L-->>G: empty
    G->>R: request a batch of ABC's global allowance
    R-->>G: granted 100
    G->>L: add 100
    G->>S: forward

    Note over C,R: the client exceeds its GLOBAL limit
    C->>G: request
    G->>R: request more
    R-->>G: 0 granted, 12 s until refill
    G-->>C: 429, Retry-After: 12, RateLimit-Remaining: 0
    Note over C,G: the client WAITS. Without Retry-After it would<br/>retry immediately and the rejections become load.

    Note over G,R: Redis becomes unavailable
    G->>R: request more
    R--xG: timeout
    G->>L: FAIL OPEN to a conservative local limit
    Note over G,L: the limiter's outage does not become the<br/>platform's outage, and traffic is still bounded
```

1. **The hot path is local,** so most requests cost no network round trip.
2. **Batches of the global allowance are drawn from the shared store,** so the sum across instances respects the real limit.
3. **A rejection carries `Retry-After`,** which stops the client rather than inviting an immediate retry.
4. **Limit headers appear on successful responses,** so a good client self-regulates.
5. **A shared-store failure degrades to a conservative local limit,** not to no limit and not to a total outage.

## 62.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Algorithm | How usage is counted | Fixed window, allowing 2x at boundaries | Token bucket or sliding window counter |
| Limit scope | Who is limited | Global only, so one client starves everyone | Per client first, global as a backstop |
| Burst capacity | Tolerated burstiness | Too large, so a burst overwhelms downstream | A small multiple of the rate |
| Shared state | Fleet-wide counting | Per instance, so the real limit is limit x N | Shared store, or local plus sync |
| Hot-path cost | Latency added | A round trip per request | Local buckets with periodic sync |
| Failure policy | Behaviour when the store is down | Undefined; often fails closed by accident | Explicit; usually fail open to a local limit |
| `Retry-After` | Client pacing | Absent, so rejections become load | Always present on 429 |
| Limit headers | Client self-regulation | Only on rejection | On every response |
| Rejection cost | Cost of saying no | As expensive as serving | Reject early and cheaply |
| Cost model | What a request consumes | Request count for wildly varying endpoints | Weighted cost per endpoint |
| Concurrency limit | Protects thread pools | Absent, so slow requests exhaust threads | Limit concurrent requests as well as rate |
| Priority shedding | Behaviour under global overload | Uniform rejection | Shed low-value work first |

## 62.9 Production Example

**Stripe's rate limiting** is a good public reference for Section 62.5.3: they publish limits, return clear headers, distinguish limit types, and their documentation instructs clients to honour `Retry-After` with exponential backoff. The API is designed to make well-behaved clients easy to build, which is more effective than any enforcement mechanism.

**GitHub's GraphQL API uses cost-based limiting,** calculating a query's cost before executing it and charging that against a points budget. It is the clearest production example of Section 62.5.4, and it exists because a request count is meaningless when one query can request a hundred times the data of another.

**Cloudflare and other edge providers** implement Section 62.5.6's first layer, rejecting floods before they reach an origin at all. This is the cheapest possible rejection and is why it belongs at the edge rather than in the application.

**Google's SRE Book** treats this as adaptive throttling and admission control rather than fixed limits, arguing that a static limit is either too low during normal operation or too high during degradation, and that shedding by priority under measured load is more effective.

**And Envoy's local and global rate limiting** implements Section 62.5.2's hybrid directly: a local token bucket per proxy with periodic reconciliation against a global service, which is the standard production shape.

## 62.10 Advantages

- **Protects capacity from any single client,** which is the fairness property.
- **Turns an outage into a bounded rejection rate,** so degradation is graceful.
- **Makes limits contractual and visible,** so clients can design against them.
- **Cheap rejection at the edge** costs far less than serving.
- **Cost-based limiting reflects actual resource use** rather than request counts.
- **Priority shedding preserves the most valuable work** under genuine overload.
- **Concurrency limits protect thread pools directly,** which rate alone does not.

## 62.11 Limitations

- **A limit is a guess** about capacity, and capacity varies with request mix.
- **Distributed enforcement is genuinely hard,** trading accuracy against latency.
- **Rejection is not free,** and a badly built limiter becomes the bottleneck.
- **Rejected clients may retry immediately,** amplifying rather than reducing load.
- **Per-instance limits are wrong** by a factor of the instance count.
- **Fixed windows permit double the limit** at boundaries.
- **The limiter is a dependency** whose failure must be handled deliberately.
- **Legitimate bursts are punished** if burst capacity is set too low.

## 62.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Rate limiting | Protection and fairness | Legitimate traffic sometimes rejected | One client can take down the platform |
| Token bucket | Bursts allowed; simple; smooth average | Bursts can still overwhelm downstream | Strictly smooth, but bursty clients rejected |
| Leaky bucket | Perfectly smooth downstream load | Added latency; queue can overflow | Downstream sees bursts |
| Sliding window counter | Accurate, cheap, no boundary burst | Approximate by a few percent | Exactness, at higher memory cost |
| Central store per request | Exact fleet-wide enforcement | A round trip on every request | Approximation, or per-instance error |
| Local plus sync | No hot-path latency | Approximate; brief overshoot possible | A round trip per request |
| Fail open | The limiter's outage is not yours | Unbounded traffic while the store is down | The limiter becomes a single point of failure |
| Cost-based limits | Reflects real resource consumption | A cost model to define and maintain | Cheap and expensive requests treated equally |
| Priority shedding | Valuable work survives overload | Priority classification required | Uniform rejection, dropping payments too |

The trade at the centre: **you reject some legitimate traffic in order to serve the rest reliably.** Refusing to make that trade means the system makes it for you, by failing, and failure is distributed far less fairly than a limiter.

## 62.13 Common Mistakes

- **Fixed windows,** permitting double the limit at boundaries.
- **Per-instance enforcement,** making the real limit `limit x instances`.
- **Global-only limits,** so one bad client starves everyone.
- **No `Retry-After`,** so rejected clients retry immediately and the rejections become load.
- **Limit headers only on rejection,** giving good clients no way to self-regulate.
- **Expensive rejection,** with authentication, database lookups, and per-request logging.
- **No defined failure policy** for the limiter's own store.
- **Failing closed by accident,** turning a Redis blip into a total outage.
- **Request counts where costs vary by orders of magnitude.**
- **No concurrency limit,** so slow requests exhaust threads within the rate limit.
- **Burst capacity far larger than downstream can absorb.**
- **Uniform shedding under overload,** dropping payments alongside analytics.
- **Limits never revisited** as capacity changes.

## 62.14 Interview Questions

1. Compare the four algorithms. When is each right?
2. Why is a fixed window dangerous, and by how much can it be exceeded?
3. How do you enforce a limit across sixty instances? What are the options and trade-offs?
4. Should a rate limiter fail open or closed? Justify it.
5. Why is `Retry-After` so important?
6. Why is a request count a poor proxy for load, and what replaces it?
7. Why might a concurrency limit matter more than a rate limit?
8. How do token bucket and leaky bucket differ in what they guarantee?
9. What should happen under global overload when every client is within its limit?
10. Where in the stack should limits be enforced, and why more than one place?
11. How do you choose the burst capacity?

## 62.15 Production Best Practices

- **Limit per client first,** with a global limit as a backstop.
- **Use a token bucket or sliding window counter.** Never a fixed window alone.
- **Set burst capacity to a small multiple of the rate,** bounded by what downstream absorbs.
- **Enforce with shared state, using local buckets plus periodic sync** to avoid a per-request round trip.
- **Define the failure policy explicitly,** and fail open to a conservative local limit.
- **Always return `Retry-After` on 429,** and limit headers on every response.
- **Make rejection cheap:** identify the client, reject, and do nothing else.
- **Use cost-based limits** where endpoint costs vary by orders of magnitude.
- **Add a concurrency limit** alongside the rate limit.
- **Implement priority shedding** for global overload, protecting critical work.
- **Enforce at multiple layers with different purposes,** rejecting as early as possible.
- **Publish limits in your API documentation** and make them predictable.
- **Monitor rejection rate per client,** and alert when a normally quiet client starts being throttled.
- **Load test the limiter itself,** including the rejection path.

## 62.16 Summary

Rate limiting caps how much a client may consume, and Section 62.1 shows why it is not optional: without one, a single customer's misconfigured retry loop generated fifteen times the platform's capacity and took down an API serving four hundred organisations. The system's limit is discovered either by design or by failing, and failing distributes the damage far less fairly.

**The algorithm matters and the differences are real.** A fixed window is the obvious implementation and it permits double the limit across a boundary, which is exactly the burst that breaks things. A token bucket refills at a steady rate and allows bursts up to its capacity, which suits public APIs where clients are naturally bursty. A leaky bucket produces perfectly smooth downstream load at the cost of latency and a queue that can overflow. A sliding window counter approximates exact enforcement cheaply by weighting the previous window, and it is the right default when you want accuracy without allowing bursts. Fixed windows are never the right answer on their own.

**Two design choices in Section 62.1 mattered more than the algorithm.** The limit was global rather than per client, so the misbehaving integration consumed everyone's budget and well-behaved customers were throttled by someone else's bug; limits belong per client, with a global limit behind them as a capacity backstop. And enforcement was per instance, so sixty instances each allowing the intended share meant the real limit was sixty times higher and unpredictable under uneven load balancing. Fleet-wide enforcement needs shared state, and the practical shape is a local bucket per instance drawing batches from a shared store, so the hot path costs no network round trip while the aggregate still respects the limit.

**Two things determine whether the limiter helps or becomes the problem.** Rejection must be cheap, because a 429 that performs authentication, a database lookup, and a log write costs as much as serving the request. And the response must carry `Retry-After`, because a client that retries immediately after rejection turns the rejections themselves into load, and the single header is what converts a rejected client from a source of pressure into a cooperating one. Returning limit headers on successful responses too lets a good client slow down before hitting the limit, which is better for everyone than throttling it.

Finally, a rate limit is not the only tool and often not the most important one. **A concurrency limit frequently protects more than a rate limit does**, because threads are what actually exhaust, and a hundred requests per second taking five seconds each occupies five hundred threads within any rate limit you would set. And **under genuine aggregate overload, where every client is individually within its limit, the right response is admission control that sheds by priority**, dropping analytics and prefetching before user-facing reads and never dropping payments. That is Chapter 8's problem, and a per-client rate limit does not address it at all.

## 62.17 Quick Revision Notes

- **Four algorithms:** fixed window (**2x burst at boundaries: never use alone**), sliding window log (exact, memory-heavy), **sliding window counter** (cheap, accurate, the default), **token bucket** (allows bursts, the API default), leaky bucket (perfectly smooth, adds latency).
- **Token bucket:** `rate` = sustained throughput, `capacity` = allowed burst.
- **LIMIT PER CLIENT, not globally.** Global as a backstop behind it.
- **Per-instance enforcement means the real limit is `limit x instances`.**
- **Distributed: local buckets + periodic sync** with a shared store. No round trip on the hot path.
- **Define the failure policy. Usually FAIL OPEN to a conservative local limit,** never to no limit.
- **`Retry-After` on every 429.** Without it, rejections become load.
- **Limit headers on EVERY response,** so good clients self-regulate.
- **Rejection must be CHEAP.** Identify, reject, stop.
- **Cost-based limits** where endpoint costs vary by orders of magnitude.
- **A CONCURRENCY limit often matters more than a rate limit** (threads are what exhaust).
- **Under global overload: shed by PRIORITY,** not uniformly.
- **Enforce at multiple layers:** edge (per IP), gateway (per key), service (per endpoint cost), pool (concurrency).

## 62.18 Mini Quiz

1. Why can a fixed window allow twice the intended limit?
2. Sixty instances each enforce 200 requests per second. What is the actual limit?
3. Should a rate limiter fail open or closed?
4. Why is `Retry-After` the most important part of a 429 response?
5. Why is counting requests a poor proxy for load?
6. Why might a concurrency limit protect you better than a rate limit?
7. Every client is within its limit and the system is overloaded. What now?

**Answers**

1. Because the counter resets at a fixed boundary rather than tracking a rolling period, so a client can exhaust its entire allowance at the very end of one window and its entire allowance again at the very start of the next. With a limit of twelve thousand per minute, twelve thousand requests at 11:59:59.9 and another twelve thousand at 12:00:00.1 are both permitted, delivering twenty-four thousand requests within a fraction of a second. The average over any full minute is respected, and the instantaneous rate that actually breaks the database is double the intended one. A sliding window counter fixes this by weighting the previous window's count in proportion to how much of it still falls within the rolling period.

2. Twelve thousand per second, sixty times the intended limit, and in practice it is worse than that because it depends on load balancing. If a client's requests distribute evenly across instances they see the full sixty-fold allowance; if they land disproportionately on a few instances they may be throttled at a much lower rate. The limit is therefore both wrong and unpredictable, which is the worst combination because clients cannot design against it. Correct enforcement requires shared state, either a central store consulted per request, or the usual compromise of a local bucket per instance that draws batches from a shared allowance so the sum across instances respects the global figure.

3. Usually open, meaning that when the shared state store is unavailable the limiter permits traffic rather than rejecting it. The reasoning is that a rate limiter exists to protect against excess load, and making it a hard dependency means its own failure causes precisely the outage it was installed to prevent, which is a strictly worse outcome than briefly unbounded traffic. The important refinement is to fail open to a conservative local limit rather than to no limit at all, so each instance still bounds what it forwards. The exception is where the limit protects something that genuinely cannot absorb overload, such as a downstream provider with a contractual cap or a system where excess requests cost money, in which case failing closed is correct and should be a deliberate documented decision.

4. Because without it the rejected client has no information about when to try again, and the overwhelmingly common client behaviour is to retry immediately. That converts every rejection into another request, so a client being limited generates continuous load consisting entirely of requests that will be refused, and the limiter itself becomes the bottleneck while providing no relief. With `Retry-After`, a cooperating client stops until the limit resets, so the load actually drops. It also makes the limit predictable and designable-against, which combined with limit headers on successful responses lets a well-behaved client pace itself and never be throttled at all, which is a far better outcome than enforcement.

5. Because different endpoints consume wildly different resources. A lookup by primary key is one indexed read; a full-text search with fifty results is a substantially heavier query; a bulk write of five hundred items is three orders of magnitude more work than the lookup. Limiting all of them at the same number of requests per minute means a client can consume hundreds of times more capacity through one endpoint than another while remaining formally compliant. Assigning each endpoint a cost weight and charging that against a budget, as GitHub does for its GraphQL API, makes the limit reflect actual resource consumption, which is what you were trying to bound in the first place.

6. Because the resource that actually exhausts under load is usually threads or connections, and the number of those in use is the arrival rate multiplied by the service time, not the arrival rate alone. A client sending a hundred requests per second that each complete in ten milliseconds occupies about one thread; the same hundred per second against a degraded dependency taking five seconds occupies five hundred. The rate limit sees no change at all, while the thread pool exhausts and every endpoint fails, which is Chapter 60's failure arriving through the rate limiter's blind spot. Limiting concurrent in-flight requests per client bounds the resource directly, and it automatically tightens when the system slows down, which is exactly when you need it to.

7. Rate limiting per client no longer helps, because nobody is misbehaving; the aggregate demand simply exceeds capacity. The correct response is admission control that sheds load by priority rather than uniformly. Classify work by value, so payment processing and user-facing reads are protected while background synchronisation, analytics ingestion, and prefetching are dropped first, and tie the thresholds to a measured load signal so shedding intensifies as pressure rises. Uniform rejection at this point is the worst option, because it drops the most valuable requests at the same rate as the least valuable ones, and a system that fails to complete payments while faithfully serving analytics has made its trade badly.

## 62.19 Hands-on Exercise

**Part 1: break a fixed window.** Implement one and send the full limit just before a boundary and again just after. Confirm double the limit passes within milliseconds.

**Part 2: implement all four.** Build fixed window, sliding window counter, token bucket, and leaky bucket. Drive each with a bursty arrival pattern and plot admitted requests over time.

**Part 3: get the distributed limit wrong.** Enforce per instance across ten instances and measure the actual limit a client achieves. Then implement local buckets with periodic sync and measure again.

**Part 4: fail the store.** Take Redis down with a fail-closed limiter and observe the outage. Switch to fail-open with a conservative local limit and compare.

**Part 5: measure the cost of rejection.** Implement an expensive rejection path with authentication and logging, and measure the throughput of rejections. Make it cheap and compare.

**Part 6: watch clients ignore you.** Return a 429 without `Retry-After` and measure the sustained rejection load from a naive client. Add the header and a compliant client, and compare.

**Part 7: cost-based limiting.** Assign weights to three endpoints of very different cost. Confirm a client can no longer consume disproportionate capacity within the same limit.

**Part 8: exhaust threads within the limit.** Slow a dependency so requests take five seconds, staying within the rate limit throughout, and watch the thread pool exhaust. Add a concurrency limit and confirm it holds.

## 62.20 Further Reading

- Stripe's rate limiting documentation and their engineering post on the topic, for a well-designed public API contract.
- GitHub's GraphQL rate limit documentation, for cost-based limiting in practice.
- *Site Reliability Engineering*, Google, chapters on handling overload and addressing cascading failures, for adaptive throttling and priority shedding.
- Envoy's local and global rate limiting documentation, for the hybrid architecture.
- The IETF draft on `RateLimit` header fields, for the emerging standard.
- Cloudflare's engineering posts on rate limiting at the edge.
- Chapter 8 of this book for admission control, Chapter 60 for circuit breakers, Chapter 61 for the client-side counterpart, and Chapter 28 for the API gateway where these limits usually live.

---

**Next chapter: Chapter 63, Service Discovery.** How services find each other when instances appear and disappear continuously: why static configuration stops working, what a registry actually guarantees, and the failure modes of the mechanism every request depends on.
