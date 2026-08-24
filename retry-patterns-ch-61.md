# Chapter 61: Retry Patterns

## 61.1 Problem Statement

The tracking platform's carrier integration service calls six carrier APIs. Every client has retries, because retries are obviously good: a transient network blip should not fail a booking.

**A carrier's API has a 40-second degradation.** Not an outage, a slowdown, during which about 30 percent of requests time out.

**The platform generates eleven times its normal load against that carrier.** Three retry attempts per request, and each layer of the stack has its own retries: the HTTP client retries three times, the service wrapper retries three times, and the message consumer retries three times. Three times three times three is 27 attempts for one logical operation.

**The carrier's 40-second degradation becomes a 25-minute outage,** because the retry load kept it saturated long after the original cause cleared. Chapter 13's metastable failure, caused entirely by the callers.

**Every instance retried at exactly the same moments,** because the backoff was `attempt * 1000` milliseconds with no randomness. Four hundred instances all retried at t=1s, t=2s, t=3s, producing three sharp spikes rather than a spread.

**Two hundred duplicate shipments were created,** because the first attempt actually succeeded and its response was lost, and the retry created a second booking.

**And a request that was going to fail anyway consumed 27 seconds of a request thread** before giving up, which is Chapter 60's thread exhaustion arriving by a different route.

**Retries are the most commonly implemented and most commonly harmful resilience pattern.** Naive retrying converts a partial failure into a total one, reliably, and at the worst possible moment.

## 61.2 Why This Problem Exists

**Retrying adds load to a system that is already failing,** which is the opposite of what a struggling system needs.

**Retries multiply through layers.** Each layer adds its own, and the total is the product rather than the sum, which nobody calculates.

**Synchronised retries produce spikes.** Without randomness, every client retries at the same instants, so a system recovering from a burst receives another burst.

**A timeout means the outcome is unknown,** so a retry may duplicate work that already succeeded.

**And retrying is trivially easy to add.** One annotation, one configuration line, and no thought about the aggregate effect across a fleet.

## 61.3 Real World Analogy

Redialling a busy phone line, and what happens when everyone does it.

**One person redialling immediately is harmless.** The line is busy, they try again, eventually they get through.

**Ten thousand people redialling immediately is the problem.** The exchange was already at capacity, and now it receives ten thousand extra attempts per second on top of the original demand. The line stays busy for far longer than the original cause required.

**Everyone redialling on the same rhythm is worse still.** If every phone retries exactly five seconds after failing, the exchange receives a wall of calls every five seconds with idle gaps between, which is much harder to absorb than the same volume spread evenly.

**And some calls should not be redialled at all.** If the number does not exist, redialling ten thousand times will not make it exist. Distinguishing "busy" from "disconnected" is the difference between a useful retry and a pointless one.

**The correct behaviour is: wait longer each time, wait a random amount, give up after a few attempts, and do not redial numbers that do not exist.** That is the whole chapter.

## 61.4 Simple Explanation

**A retry re-attempts a failed operation, and the entire discipline is about not making things worse.**

```
NAIVE                               CORRECT
try 3 times, immediately            try N times, with EXPONENTIAL backoff
                                    plus JITTER, only for RETRYABLE errors,
                                    with a RETRY BUDGET, on IDEMPOTENT
                                    operations, and give up cleanly.
```

**The four questions every retry must answer:**

| Question | Wrong answer | Right answer |
|---|---|---|
| **Should this be retried?** | Everything | Only transient failures |
| **How long between attempts?** | Fixed, or none | Exponential, with jitter |
| **How many times?** | 3, always | Bounded by a budget, not just a count |
| **Is it safe to retry?** | Assumed | Only if idempotent (Chapter 20) |

**The load arithmetic nobody does:**

```
Normal load:              1,000 req/s
Failure rate:             30 percent
Retries:                  3 attempts

Retried requests:         300/s x 3 extra attempts = 900/s extra
Total load:               1,900/s

Now the failure rate rises because of the extra load,
so more requests retry, so load rises further.

THIS IS A POSITIVE FEEDBACK LOOP, and it is why a 40-second
degradation becomes a 25-minute outage.
```

**And the multiplication across layers:**

```
HTTP client retries:   3
Service wrapper:       3
Message consumer:      3
                      ---
Total attempts:       27 for ONE logical operation

RULE: retry at ONE layer. Usually the outermost one that
knows enough to decide.
```

## 61.5 Technical Deep Dive

### 61.5.1 What is retryable

**Retrying a permanent failure is pure waste and pure harm.**

| Failure | Retryable? | Why |
|---|---|---|
| Connection refused | **Yes** | The target may be restarting |
| Connection timeout | **Yes** | Transient network |
| Read timeout | **Careful** | The outcome is unknown; only if idempotent |
| 429 Too Many Requests | **Yes**, honouring `Retry-After` | Explicitly a "try later" |
| 503 Service Unavailable | **Yes** | Explicitly transient |
| 502 / 504 | **Yes** | Upstream problem, may clear |
| 500 Internal Server Error | **Sometimes** | May be a deterministic bug |
| 400 Bad Request | **No** | The request is wrong; it will always be wrong |
| 401 / 403 | **No** | Credentials will not change by retrying |
| 404 Not Found | **No** | It will not appear |
| 409 Conflict | **No** | Requires different input |
| 422 Validation | **No** | Deterministic |

```java
// Classification, not a blanket policy. This alone removes most
// of the wasted load in Section 61.1.
private boolean isRetryable(Throwable t) {
    if (t instanceof ConnectException || t instanceof SocketTimeoutException) return true;
    if (t instanceof HttpException http) {
        int code = http.statusCode();
        return code == 429 || code == 503 || code == 502 || code == 504;
    }
    return false;      // default to NOT retrying
}
```

**Default to not retrying.** An unclassified error is more likely to be a bug than a blip, and retrying a deterministic failure three times triples the load for zero chance of success.

### 61.5.2 Backoff and jitter

**Exponential backoff** spreads attempts over increasing intervals, giving the dependency time to recover:

```
attempt 1: wait 100 ms
attempt 2: wait 200 ms
attempt 3: wait 400 ms
attempt 4: wait 800 ms
...capped at some maximum

base x 2^attempt, capped
```

**Jitter** is the part that matters more and is more often omitted.

```
WITHOUT JITTER: 400 instances fail at t=0
                ALL retry at t=100ms  -> a spike of 400
                ALL retry at t=300ms  -> a spike of 400
                ALL retry at t=700ms  -> a spike of 400

                The dependency sees walls of traffic separated
                by silence, which is far harder to absorb than
                the same volume spread evenly.

WITH FULL JITTER: each instance waits random(0, backoff)
                  attempts spread smoothly across the interval
                  the dependency sees a manageable rate
```

**The three jitter strategies, and which to use:**

```java
// FULL JITTER. AWS's published analysis found this gives the
// lowest total work and the best spread. It is the default answer.
long delay = ThreadLocalRandom.current().nextLong(0, Math.min(cap, base * (1L << attempt)));

// EQUAL JITTER. Half fixed, half random. Guarantees a minimum wait,
// which matters if immediate retry is harmful.
long temp = Math.min(cap, base * (1L << attempt));
long delay = temp / 2 + ThreadLocalRandom.current().nextLong(0, temp / 2);

// DECORRELATED JITTER. Grows based on the PREVIOUS delay rather
// than the attempt number. Good for long-running retry loops.
long delay = Math.min(cap, ThreadLocalRandom.current().nextLong(base, previous * 3));
```

**Full jitter is the right default.** AWS's analysis of these variants is worth reading and the conclusion is that full jitter completes work faster with less total load than the alternatives, which is counter-intuitive because it sometimes retries sooner.

```java
// Resilience4j, configured properly.
RetryConfig config = RetryConfig.custom()
    .maxAttempts(3)                              // TOTAL, including the first
    .intervalFunction(IntervalFunction
        .ofExponentialRandomBackoff(
            Duration.ofMillis(100),              // initial
            2.0,                                 // multiplier
            0.5))                                // randomisation factor
    .retryOnException(this::isRetryable)         // classification, not blanket
    .failAfterMaxAttempts(true)
    .build();
```

### 61.5.3 Retry budgets: the mechanism that actually prevents Section 61.1

**Attempt counts bound retries per request. They do not bound retries in aggregate**, which is what causes the feedback loop.

```
maxAttempts=3 means each request retries at most twice.
With 100 percent failure, total load is still 3x normal.

A RETRY BUDGET bounds the RATIO of retries to primary requests
across the whole client.

  budget: retries may be at most 10 percent of primary requests
  -> at 1,000 req/s, at most 100 retries/s, EVER
  -> a total dependency failure produces 1,100 req/s, not 3,000
```

```java
// A retry budget: a token bucket refilled in proportion to
// successful primary requests. This is the single most effective
// mechanism against retry storms.
public class RetryBudget {

    private final AtomicLong tokens = new AtomicLong();
    private final double ratio;          // e.g. 0.1 = 10 percent
    private final long maxTokens;

    // Called on every primary request. Earns retry capacity.
    public void recordPrimary() {
        tokens.updateAndGet(t -> Math.min(maxTokens, t + 1));
    }

    // Called before every retry. Returns false when the budget is spent.
    public boolean tryConsume() {
        return tokens.getAndUpdate(t -> t > 0 ? t - (long) (1 / ratio) : t) > 0;
    }
}
```

**With a budget, a total dependency outage produces at most 10 percent extra load rather than 200 percent.** Section 61.1's eleven-times amplification becomes 1.1 times.

**gRPC and Envoy both implement retry budgets natively,** and their existence in those systems is a strong signal that attempt counts alone are known to be insufficient.

### 61.5.4 Retry at one layer only

Section 61.1's 27 attempts.

```
BAD:                              GOOD:
HTTP client:      3 retries       HTTP client:      0 retries
Service wrapper:  3 retries       Service wrapper:  3 retries  <- ONE place
Message consumer: 3 retries       Message consumer: 0 retries
                = 27                            (redelivery handles it)
```

**Choose the layer that knows enough to decide:**

- **Too low** (the HTTP client) does not know whether the operation is idempotent or whether a fallback exists.
- **Too high** (the user) is not a retry mechanism.
- **Usually right:** the service client wrapping the dependency, which knows the operation's semantics and has the circuit breaker and fallback.

**Explicitly disable retries at every other layer**, because most libraries enable them by default and their defaults are additive.

```java
// Disable the client's own retries. The wrapper handles it.
HttpClient client = HttpClient.newBuilder()
    .connectTimeout(Duration.ofSeconds(1))
    .build();      // java.net.http does not retry by default: verify yours
```

**And retry budgets must be shared across the layers that remain,** or two budgets multiply just as two attempt counts do.

### 61.5.5 Idempotency: what makes retrying safe at all

Section 61.1's 200 duplicate shipments. Chapter 20 covers this fully; the retry-specific rules are:

```
A read timeout means the outcome is UNKNOWN, not FAILED.

  The request may have arrived and succeeded.
  The response may have been lost.
  Retrying performs it AGAIN.
```

```java
// The idempotency key must be generated ONCE, outside the retry loop.
// Generated inside, every attempt is a new logical operation and
// the mechanism does nothing.
public BookingResult bookWithRetry(BookingRequest req) {
    String idempotencyKey = Ulid.next();      // ONCE, before any attempt

    return retry.executeSupplier(() ->
        carrierClient.book(idempotencyKey, req));     // SAME key every attempt
}
```

| Operation | Naturally idempotent? |
|---|---|
| `GET` | Yes |
| `PUT` with a full representation | Yes |
| `DELETE` | Yes, though the response differs |
| `POST` creating a resource | **No.** Needs an idempotency key |
| Incrementing a counter | **No** |
| Sending an email | **No.** Needs deduplication |
| Charging a card | **No.** Needs an idempotency key |

**Never retry a non-idempotent operation without a key.** If the dependency does not support idempotency keys, then a read timeout is unresolvable by retry and must be resolved by querying the outcome (Chapter 52) or reconciled later.

### 61.5.6 Composing with circuit breakers and timeouts

The three patterns compose in a specific order, and getting it wrong breaks them.

```
CORRECT NESTING (outermost to innermost):

  Retry
    -> Circuit Breaker
      -> Bulkhead
        -> Timeout
          -> the actual call

Why this order:
  - Timeout innermost: it creates the failure signal
  - Bulkhead inside the breaker: limits concurrency of ATTEMPTS
  - Breaker inside retry: once OPEN, retries fail INSTANTLY
    without touching the dependency, which is what makes a
    retry storm harmless
  - Retry outermost: it retries the whole protected call
```

```java
// Resilience4j decorator order. Read it inside-out.
Supplier<Result> decorated = Decorators
    .ofSupplier(() -> client.call(req))
    .withBulkhead(bulkhead)
    .withCircuitBreaker(circuitBreaker)
    .withRetry(retry)                 // outermost
    .decorate();
```

**Putting the breaker outside the retry is the common mistake:** the retry then exhausts all its attempts against a failing dependency before the breaker ever sees a single failure, which defeats both.

**And retry attempts must fit inside the caller's timeout budget:**

```
Request budget:           2 s
Dependency timeout:       500 ms
Max attempts:             3
Backoff (with jitter):    up to 100 + 200 ms

Worst case: 3 x 500 ms + 300 ms backoff = 1.8 s. Fits.

With a 1-second dependency timeout: 3 x 1 s + 300 ms = 3.3 s.
DOES NOT FIT. The caller times out mid-retry, so the last
attempts are pure waste against a dependency already struggling.
```

### 61.5.7 What to do when retries are exhausted

**Giving up is a decision, and it needs a defined behaviour.**

| Option | When |
|---|---|
| **Fall back** (Chapter 60) | A degraded result is acceptable |
| **Queue for later** | It can be completed asynchronously |
| **Dead letter** | A consumer, so the message is preserved (Chapter 54) |
| **Fail the request with `Retry-After`** | The client should decide |
| **Compensate** | Part of a saga (Chapter 59) |

```java
// The worst option is to swallow the failure silently.
// The second worst is to log it and return null.
try {
    return retry.executeSupplier(this::call);
} catch (Exception e) {
    metrics.counter("retry.exhausted", "dependency", "carrier").increment();
    reviewQueue.enqueue(req);                    // it is not lost
    return Result.deferred();                    // and the caller knows
}
```

**Alert on retry exhaustion rate.** It is a leading indicator of a dependency degrading, and it is usually invisible because each individual request eventually returns something.

## 61.6 Architecture Diagram

```mermaid
graph TB
    R[Request] --> RT{Retry<br/>outermost}
    RT --> BU{Retry budget<br/>retries <= 10% of primaries<br/>-> THE storm preventer}
    BU -->|"budget spent"| GU[Give up: fallback / queue / DLQ]
    BU -->|"budget available"| CB{Circuit breaker}
    CB -->|OPEN| GU
    CB -->|CLOSED| BH{Bulkhead}
    BH --> TO{Timeout 500 ms<br/>creates the failure signal}
    TO --> D[Dependency]

    TO -->|"fail: is it RETRYABLE?"| CL{Classify}
    CL -->|"4xx: NO"| GU
    CL -->|"timeout, 429, 503: YES"| BO[Backoff:<br/>random 0..base x 2^n<br/>FULL JITTER]
    BO --> RT

    style GU fill:#ffd
```

```
  request
     |
   RETRY  (outermost)
     |
   RETRY BUDGET: retries <= 10% of primary requests
     |    -> a TOTAL dependency outage adds 10% load, not 200%
     |    -> THIS is what prevents Section 61.1's 11x amplification
     |  spent -> give up (fallback / queue / DLQ)
     v
   CIRCUIT BREAKER
     |  OPEN -> fail instantly, retries cost NOTHING and reach
     |          the dependency NOT AT ALL
     v
   BULKHEAD -> bounds concurrent attempts
     v
   TIMEOUT 500 ms  <- creates the failure signal
     v
   dependency
     |
   failed: CLASSIFY
     |  4xx / validation -> DO NOT RETRY (permanent)
     |  timeout / 429 / 503 -> retry after FULL JITTER backoff:
     |                          random(0, base x 2^attempt)
     |                          NOT fixed, or 400 instances spike together
     v
   attempts exhausted -> a DEFINED behaviour, never a silent swallow
```

## 61.7 Request Flow

```mermaid
sequenceDiagram
    participant C as Caller
    participant R as Retry + budget
    participant CB as Breaker
    participant D as Carrier API

    C->>R: book (idempotency key K, generated ONCE)
    R->>CB: attempt 1
    CB->>D: POST /book (key K, timeout 500 ms)
    D--xCB: timeout
    Note over CB,D: outcome UNKNOWN: it may have succeeded

    R->>R: retryable? yes. Budget available? yes.
    R->>R: wait random(0, 100 ms) = 63 ms
    Note over R: FULL JITTER. Without it, 400 instances<br/>all retry at exactly 100 ms.

    R->>CB: attempt 2 (SAME key K)
    CB->>D: POST /book (key K)
    D-->>CB: 200, existing booking
    Note over D: the first attempt HAD succeeded.<br/>The key made the retry safe.
    CB-->>R: booking
    R-->>C: booking (one shipment, not two)

    Note over R,D: Later, the dependency degrades badly
    R->>R: budget exhausted (retries hit 10% of primaries)
    R-->>C: give up immediately: queued for later
    Note over R,D: the carrier receives 1.1x load, not 11x
```

1. **The idempotency key is generated once, before any attempt,** which is what makes retrying safe.
2. **A timeout means unknown,** and the key resolves it: the retry returns the original booking.
3. **Backoff is fully jittered,** so a fleet spreads rather than spiking.
4. **The budget caps aggregate retry load,** regardless of how many requests are failing.
5. **Exhaustion has a defined behaviour,** not a silent failure.

## 61.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Error classification | Decides what to retry | Blanket retry, including 4xx | Explicit allow-list; default to not retrying |
| Backoff | Spaces attempts | Fixed or absent, so a struggling dependency is hammered | Exponential with a cap |
| **Jitter** | **Spreads a fleet's attempts** | **Absent, so synchronised spikes** | **Full jitter: `random(0, backoff)`** |
| Max attempts | Bounds per request | Treated as sufficient protection | Necessary, not sufficient; add a budget |
| **Retry budget** | **Bounds aggregate retry load** | **Absent: the feedback loop** | **Retries <= ~10 percent of primaries** |
| Layer placement | Where retries happen | Every layer, so attempts multiply | Exactly one layer; disable elsewhere |
| Idempotency key | Makes retry safe | Generated inside the loop | Once, before the first attempt |
| Composition order | Retry outside breaker | Breaker outside retry, defeating both | Retry -> breaker -> bulkhead -> timeout |
| Time budget | Total retry time | Exceeds the caller's budget | Sum of attempts plus backoff must fit |
| Exhaustion behaviour | What happens on giving up | Silent swallow, or a null return | Fallback, queue, DLQ, or explicit error |
| `Retry-After` | Server-directed pacing | Ignored | Honour it; it is authoritative |

## 61.9 Production Example

**AWS's *Exponential Backoff and Jitter* post** is the reference for Section 61.5.2 and its conclusion is genuinely counter-intuitive: full jitter, which sometimes retries sooner than equal jitter, completes the same work faster with less total load, because the spread matters more than the delay. It is short and worth reading directly.

**Google's SRE Book** documents retry budgets as standard practice, and the chapter on handling overload states plainly that per-request attempt limits are insufficient and that the ratio of retries to primary requests is what must be bounded.

**Envoy and gRPC both implement retry budgets natively,** with configuration expressed as a percentage of active requests. Their presence in general-purpose infrastructure is evidence that this is not an exotic optimisation.

**Stripe's idempotency keys** exist substantially so that clients can retry safely, and their API documentation is explicit that a client should retry on network failure and that the key makes it safe. That combination, an API designed for retry plus clients that retry, is what makes payment integrations reliable.

**And the failure in Section 61.1 appears in published post-mortems repeatedly,** usually described as "retry storm" or "retry amplification". It is one of the most common causes of a partial outage becoming a total one, and it is always self-inflicted by the callers.

## 61.10 Advantages

- **Transient failures become invisible,** which is genuinely most failures in a distributed system.
- **Enormous reliability improvement for very little code,** when done correctly.
- **Backoff gives a struggling dependency room to recover.**
- **Jitter turns a fleet's synchronised behaviour into a smooth arrival distribution.**
- **A budget bounds the worst case** regardless of how bad the failure is.
- **Composes with breakers and fallbacks** into layered protection.
- **Idempotency keys make retries safe even for writes.**

## 61.11 Limitations

- **Retries add load to a failing system,** which is inherently the wrong direction.
- **They cannot help with permanent failures,** and retrying them is pure waste.
- **A read timeout leaves an unknown outcome** that retry alone cannot resolve safely.
- **They consume the caller's time budget,** which can violate its own SLA.
- **They multiply across layers** in ways nobody calculates.
- **Attempt counts do not bound aggregate load.**
- **They can duplicate work** without idempotency.
- **They hide degradation,** since a request that eventually succeeds looks fine.

## 61.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Retry at all | Transient failures become invisible | Added load; possible duplication | Every blip is a user-visible failure |
| Exponential backoff | The dependency gets recovery room | Higher latency for retried requests | Immediate retries hammering a failing service |
| Full jitter | Smooth arrival distribution | Slightly less predictable timing | Synchronised fleet-wide spikes |
| More attempts | Higher success under transient failure | More load, more latency, more duplication risk | Failures surface sooner |
| **Retry budget** | **Bounded worst-case amplification** | **Some retries refused during a bad outage** | **The positive feedback loop** |
| One retry layer | Predictable total attempts | Lower layers must be explicitly disabled | Multiplication into dozens of attempts |
| Idempotency keys | Safe retry of writes | The dependency must support them | Duplicate side effects on unknown outcomes |
| Honouring `Retry-After` | Server-directed, optimal pacing | Longer waits when the server asks | Retrying against explicit instructions |

The trade at the centre: **retries convert a small probability of failure into a larger amount of load.** That is a good trade at low failure rates and a catastrophic one at high failure rates, which is exactly backwards from what you want, and every mechanism in this chapter exists to correct that inversion.

## 61.13 Common Mistakes

- **Retrying everything,** including 4xx and validation errors.
- **No jitter,** producing synchronised fleet-wide spikes.
- **Fixed delay,** or no delay at all.
- **No retry budget,** so aggregate load is unbounded.
- **Retrying at every layer,** multiplying attempts into the dozens.
- **Idempotency keys generated inside the retry loop.**
- **Retrying non-idempotent operations without a key.**
- **Circuit breaker outside the retry,** so all attempts are exhausted before the breaker sees anything.
- **Total retry time exceeding the caller's budget,** so late attempts are pure waste.
- **Ignoring `Retry-After`,** which is the server telling you exactly what to do.
- **Silently swallowing exhaustion,** so degradation is invisible.
- **Not alerting on retry rate,** which is a leading indicator of dependency trouble.
- **Retrying a read timeout on a write** without a way to resolve the unknown outcome.

## 61.14 Interview Questions

1. Why can retries make an outage worse?
2. Which failures should be retried and which should not?
3. What does jitter do, and why does it matter more than backoff?
4. Why is `maxAttempts=3` insufficient protection?
5. What is a retry budget and what does it bound?
6. Where in a stack should retries live, and why only one place?
7. Why must an idempotency key be generated outside the retry loop?
8. In what order do retry, circuit breaker, bulkhead, and timeout compose, and why?
9. A write times out. Is retrying safe? What must be true?
10. What should happen when retries are exhausted?
11. Why is a request that succeeds on the third attempt still a problem?

## 61.15 Production Best Practices

- **Classify errors explicitly and default to not retrying.**
- **Use exponential backoff with full jitter:** `random(0, min(cap, base * 2^attempt))`.
- **Implement a retry budget** bounding retries to around 10 percent of primary requests.
- **Retry at exactly one layer,** and explicitly disable retries everywhere else.
- **Generate idempotency keys once, before the first attempt.**
- **Never retry a non-idempotent write without a key** or a way to query the outcome.
- **Compose as retry outside breaker outside bulkhead outside timeout.**
- **Ensure total retry time fits the caller's budget,** including backoff.
- **Honour `Retry-After` when present.**
- **Define exhaustion behaviour explicitly:** fallback, queue, dead letter, or a clear error.
- **Alert on retry rate and retry exhaustion rate,** as leading indicators.
- **Report attempts in traces,** so a slow request that succeeded on attempt three is visible.
- **Load test with induced failure,** measuring the amplification factor your configuration actually produces.

## 61.16 Summary

Retrying is the easiest resilience pattern to add and the easiest to get catastrophically wrong. A transient failure genuinely should not become a user-visible error, and a naive retry converts a dependency's forty-second degradation into a twenty-five minute outage, reliably, by adding load to something that is already failing.

**The core problem is a positive feedback loop.** A failing dependency causes retries, retries increase load, increased load raises the failure rate, and the higher failure rate causes more retries. Section 61.1's eleven-times amplification is that loop compounded by a second problem: retries configured independently at three layers of the stack multiply rather than add, so one logical operation became twenty-seven attempts and nobody had calculated it.

**Four mechanisms correct it, and they are not optional extras.** Classify errors and default to not retrying, because retrying a 400 three times triples the load with zero chance of success. Back off exponentially so the dependency gets recovery room. **Add full jitter**, which matters more than the backoff itself: without randomness four hundred instances retry at identical instants and the dependency receives walls of traffic separated by silence, which is far harder to absorb than the same volume spread smoothly. And **impose a retry budget**, because an attempt count bounds retries per request while doing nothing about the aggregate, and bounding retries to roughly ten percent of primary requests turns a total dependency outage into 1.1 times normal load rather than three times.

**Two correctness rules sit alongside the load rules.** A read timeout means the outcome is unknown rather than failed, so retrying a write may duplicate work that already succeeded, which is Section 61.1's two hundred duplicate shipments. An idempotency key makes that safe, and **it must be generated once before the first attempt**, because a key created inside the retry loop is a new key on every attempt and the mechanism does nothing at all.

Finally, composition order. **Retry outside circuit breaker outside bulkhead outside timeout.** The timeout creates the failure signal, the bulkhead bounds concurrent attempts, and the breaker sits inside the retry so that once it opens, retries fail instantly without reaching the dependency at all. That is what makes a retry storm harmless: the storm still happens, and it costs microseconds and generates no load. Putting the breaker outside the retry is the common mistake, and it means every attempt is exhausted against a failing dependency before the breaker observes a single failure, which defeats both patterns simultaneously.

## 61.17 Quick Revision Notes

- **Retries add load to a failing system.** Positive feedback loop: failures -> retries -> load -> more failures.
- **Classify errors. Default to NOT retrying.** 4xx, validation, and auth are permanent.
- **Exponential backoff** with a cap.
- **FULL JITTER matters more than backoff:** `random(0, min(cap, base * 2^attempt))`. Without it, a fleet spikes in lockstep.
- **`maxAttempts` bounds per request, NOT aggregate load.**
- **RETRY BUDGET: retries <= ~10% of primary requests.** Turns 3x amplification into 1.1x.
- **Retry at ONE layer.** Three layers of 3 attempts is 27, not 9.
- **Idempotency key generated ONCE, before the first attempt.**
- **A read timeout means UNKNOWN, not failed.** Retrying a write without a key duplicates it.
- **Composition: retry -> breaker -> bulkhead -> timeout.** Breaker INSIDE retry, or attempts are exhausted before it sees anything.
- **Total retry time must fit the caller's budget,** backoff included.
- **Honour `Retry-After`.**
- **Exhaustion needs a DEFINED behaviour,** never a silent swallow.
- **Alert on retry rate and exhaustion rate:** leading indicators of degradation.

## 61.18 Mini Quiz

1. How does retrying turn a partial failure into a total one?
2. Why does jitter matter more than the backoff curve?
3. Why is `maxAttempts=3` insufficient?
4. Why must the circuit breaker sit inside the retry rather than outside?
5. Why must an idempotency key be generated outside the retry loop?
6. A write times out. Is retrying safe?
7. Why is a request that succeeded on attempt three still worth alerting on?

**Answers**

1. Through a positive feedback loop. A dependency degrades and starts failing some requests; every failed request generates additional attempts, so the load on the already-struggling dependency increases rather than decreases; the higher load raises the failure rate further; and the higher failure rate produces still more retries. With three attempts and a high failure rate the dependency receives roughly three times normal traffic precisely when it can handle least, which keeps it saturated long after the original cause has cleared. That is Chapter 13's metastable failure, and it is self-inflicted by the callers rather than caused by the dependency, which is why the outage outlasts its trigger by an order of magnitude.

2. Because backoff controls how long an individual client waits, while jitter controls whether the fleet's attempts arrive together or spread out. Four hundred instances that all fail at the same moment and all wait exactly one hundred milliseconds will all retry at exactly the same instant, producing a spike of four hundred simultaneous requests followed by silence, then another spike. A dependency recovering from overload finds walls of traffic far harder to absorb than the same total volume arriving smoothly. Full jitter, waiting a uniformly random duration between zero and the backoff value, converts those spikes into an even arrival rate, and AWS's analysis found this completes the same work faster with less total load than variants that wait longer but more predictably.

3. Because it bounds attempts per request and says nothing about the total. If every request is failing, then every request makes its full three attempts, so the aggregate load is three times normal regardless of the limit. The limit protects an individual caller from waiting indefinitely; it does not protect the dependency from amplification, which is the failure that matters. A retry budget addresses the aggregate directly by capping the ratio of retries to primary requests across the whole client, typically around ten percent, so that a complete dependency outage produces slightly more load than normal rather than triple, and the feedback loop cannot form.

4. Because the breaker's purpose is to stop calls reaching a failing dependency, and if it sits outside the retry then the retry has already exhausted every attempt before the breaker evaluates a single result. Each logical request therefore delivers its full multiple of attempts to the struggling dependency, and the breaker's protection arrives only at the level of whole requests rather than individual calls. With the breaker inside, each attempt passes through it, so once the failure threshold is crossed the breaker opens and every subsequent retry fails in microseconds without any network call at all. The retry storm still occurs and becomes completely harmless, which is precisely the composition you want.

5. Because the key's entire purpose is that all attempts at the same logical operation carry the same value, allowing the receiving system to recognise a repeat and return the original outcome rather than performing the action again. A key generated inside the loop produces a fresh value on every attempt, so the dependency sees each one as a distinct operation and executes it, which creates exactly the duplicate the key was meant to prevent. Generating it once before the first attempt, and passing that same value through every retry including retries that occur after a process restart if the operation is durable, is what makes the mechanism function.

6. Only if the operation is idempotent or carries an idempotency key that the dependency honours. A timeout means the outcome is unknown, not that it failed: the request may have arrived, been processed successfully, and had its response lost in transit, in which case retrying performs the write a second time. Without a key this produces duplicate bookings, duplicate charges, or duplicate emails, which is Section 61.1's two hundred duplicate shipments. If the dependency does not support idempotency keys, retrying is unsafe and the correct approach is to query the dependency for the operation's status, or to record the attempt and reconcile it later, rather than guessing.

7. Because it is a leading indicator that the dependency is degrading, and it is otherwise completely invisible. The request returned successfully, the user saw no error, the caller's error rate is zero, and every dashboard looks healthy, while in fact a third of calls to that dependency are failing and being masked. By the time the failure rate is high enough to exhaust retries and surface as user-visible errors, the problem is already severe. Tracking the retry rate and the retry exhaustion rate as first-class metrics, and recording attempt counts in traces, turns a hidden degradation into an early warning, which is often the difference between a small intervention and an incident.

## 61.19 Hands-on Exercise

**Part 1: reproduce the storm.** Build a client with three immediate retries against a dependency you can degrade. Introduce a 30 percent failure rate and measure the load multiplier at the dependency.

**Part 2: multiply the layers.** Enable retries at the HTTP client, a service wrapper, and a consumer. Count the actual attempts per logical operation.

**Part 3: measure jitter.** Run 200 clients with fixed backoff and plot arrivals per 50 millisecond bucket. Repeat with full jitter and compare the peak-to-average ratio.

**Part 4: add a budget.** Implement a 10 percent retry budget. Drive the dependency to a 100 percent failure rate and measure the load multiplier with and without it.

**Part 5: duplicate a write.** Make a booking call time out after actually succeeding, and retry without a key. Count duplicates. Add a key generated outside the loop and confirm exactly one booking.

**Part 6: break the key.** Move the key generation inside the retry loop and confirm duplicates return.

**Part 7: get the order wrong.** Compose with the breaker outside the retry, and measure how many calls reach the dependency during a failure. Swap the order and compare.

**Part 8: exceed the budget.** Configure retries whose total time exceeds the caller's timeout. Confirm the caller times out mid-retry and that the final attempts are pure waste.

## 61.20 Further Reading

- *Exponential Backoff and Jitter*, Marc Brooker, AWS Architecture Blog. Short, quantitative, and the source for full jitter.
- *Site Reliability Engineering*, Google, chapter 22 on handling overload, for retry budgets.
- *Timeouts, retries and backoff with jitter*, AWS Builders' Library. The most complete practical treatment available.
- Envoy's retry policy documentation, particularly `retry_budget`.
- gRPC's retry design documentation, for budgets and throttling in a general-purpose client.
- Resilience4j's retry module and its decorator composition documentation.
- Chapter 13 of this book for metastable failure, Chapter 20 for idempotency, Chapter 60 for circuit breakers, which retries must compose with, and Chapter 62 for rate limiting, the server-side counterpart.

---

**Next chapter: Chapter 62, Rate Limiting.** The other side of the same problem: rather than each client restraining itself, the server enforcing a limit. The four algorithms compared honestly, why distributed enforcement is harder than it looks, and how to make a limit that protects the service without punishing well-behaved callers.
