# Chapter 60: Circuit Breaker

## 60.1 Problem Statement

The tracking platform's shipment API calls the address validation service on every booking. Address validation is a small, unimportant dependency: if it is unavailable, the platform can accept the booking and validate later.

On a Thursday afternoon the address service's database gets slow. Not down, slow. Queries that took 20 milliseconds take 8 seconds.

**Within 90 seconds the entire shipment API is down.** Not degraded. Down, returning nothing, for every endpoint including ones that never touch address validation.

Here is the sequence.

**Request threads accumulate on the slow call.** Each booking request occupies a thread for 8 seconds instead of 40 milliseconds. At 400 requests per second, that is 3,200 threads needed to keep up. The pool has 200.

**The thread pool exhausts, so every endpoint fails.** Requests for tracking pages, label downloads, and health checks all queue behind the same exhausted pool. **A non-critical dependency has taken down critical paths.**

**Retries make it worse.** The client retries three times with no backoff, so each failing booking occupies a thread for 24 seconds and generates three times the load on a service that is already struggling.

**Recovery does not happen when the address service recovers.** By then there is a backlog of queued requests, and the platform immediately re-saturates. It stays down for 20 minutes after the dependency is healthy, which is Chapter 13's metastable failure.

**And the health check reported healthy throughout,** because it checked whether the process was running.

**The dependency failing was not the problem.** The problem is that a slow dependency was allowed to consume an unbounded amount of a shared resource, and nothing gave up.

## 60.2 Why This Problem Exists

**Slow is worse than down.** A failed connection returns in milliseconds and frees the thread. A slow response holds the thread for the full timeout, and threads are the scarcest resource in a synchronous service.

**Waiting is the default and it is unbounded.** Without an explicit timeout, a caller waits as long as the network and the operating system allow, which can be minutes.

**Retrying a failing dependency adds load to something already failing,** which is the opposite of what helps.

**Resources are shared across endpoints,** so one dependency's slowness consumes capacity that unrelated requests need.

**And nothing detects that a dependency is failing** unless something is counting, so every request rediscovers the failure independently, at full cost.

## 60.3 Real World Analogy

The electrical breaker the pattern is named after, which is a better analogy than most because the mechanism matches exactly.

**A short circuit draws enormous current.** Without protection, the wiring heats until something catches fire. The fault is in one appliance; the damage is to the whole building.

**The breaker trips.** It detects that current has exceeded a threshold and physically opens the circuit. The faulty appliance stops working, and **so does everything else on that circuit**, which is a deliberate and correct trade: losing one circuit beats losing the building.

**It stays open until someone resets it.** It does not close the moment the current drops, because the fault is probably still there and re-closing into a short simply trips it again.

**And when you do reset it, you find out immediately whether the fault is fixed.** Flip it, and either the circuit holds or it trips again in a second. That single test is cheap and definitive.

**The important property: the breaker fails fast.** Once open, there is no delay, no heat, no risk. The failure is instant and contained, which is exactly what a slow dependency prevents you from having.

## 60.4 Simple Explanation

**A circuit breaker monitors calls to a dependency, and when failures exceed a threshold, it stops making calls and fails immediately instead.**

```
CLOSED                    OPEN                      HALF-OPEN
calls pass through        calls fail INSTANTLY      a few trial calls
failures are counted      no thread is held         succeed -> CLOSED
                          no load on the            fail    -> OPEN
threshold exceeded        dependency
    -> OPEN                   after a wait
                              -> HALF-OPEN
```

**What it actually converts:**

```
WITHOUT:  slow failure. 8 seconds per request, thread held,
          load added to a struggling dependency, caller degrades
          and takes down unrelated endpoints.

WITH:     fast failure. Microseconds, no thread held, no load
          on the dependency, caller degrades gracefully on ONE
          feature while everything else works.

The breaker does not make the dependency work. It makes YOUR
service survive the dependency not working.
```

**The two things it must be paired with, or it does nothing:**

| Companion | Why |
|---|---|
| **A timeout** | A breaker counts failures; without a timeout, a slow call is never a failure |
| **A fallback** | Failing fast is only useful if there is something to do instead |

**A breaker without a timeout is useless**, because the failure it is supposed to detect never registers. This is the single most common implementation error, and Section 60.1's platform had a breaker configured.

**And the question that determines whether you need one at all:**

```
If this dependency is unavailable, what should happen?

  The operation cannot proceed -> a breaker gives you a fast, clear
     failure instead of a slow one. Useful.

  The operation can proceed without it -> a breaker plus a fallback
     turns an outage into a degraded feature. VERY useful.
     This is Section 60.1: address validation was optional all along.

  Every dependency is critical and nothing can degrade -> the breaker
     only converts slow failure to fast failure, which is still worth
     having, because fast failure does not exhaust threads.
```

## 60.5 Technical Deep Dive

### 60.5.1 The state machine

```
                 failure rate > threshold
                 (over a sliding window,
      CLOSED  ---- with a minimum call count) ----> OPEN
        ^                                            |
        |                                            | wait duration
        | trial calls succeed                        v
        +--------------------------------------  HALF-OPEN
                                                     |
                        trial calls fail             |
                        <--------------------------- +
```

**Each transition has a parameter, and getting them wrong is how a breaker causes an outage.**

```java
CircuitBreakerConfig config = CircuitBreakerConfig.custom()

    // COUNT-BASED or TIME-BASED window. Time-based is usually right,
    // because it tracks "recent behaviour" rather than "last N calls".
    .slidingWindowType(SlidingWindowType.TIME_BASED)
    .slidingWindowSize(60)                    // seconds

    // The threshold. 50 percent is a common default and is often
    // too high: at 50 percent failure your users are already suffering.
    .failureRateThreshold(50)

    // CRITICAL: do not trip on a tiny sample. Without this, two
    // failures out of two calls at 3am opens the breaker.
    .minimumNumberOfCalls(20)

    // SLOW CALLS COUNT AS FAILURES. This is the setting that would
    // have saved Section 60.1: the dependency was never failing,
    // it was slow, so a failure-rate-only breaker never tripped.
    .slowCallRateThreshold(50)
    .slowCallDurationThreshold(Duration.ofSeconds(2))

    // How long to stay open before testing.
    .waitDurationInOpenState(Duration.ofSeconds(20))

    // Trial calls in half-open. Small: this is a probe, not a ramp.
    .permittedNumberOfCallsInHalfOpenState(5)
    .automaticTransitionFromOpenToHalfOpenEnabled(true)

    // Which exceptions count. A 404 is not a dependency failure.
    .ignoreExceptions(NotFoundException.class, ValidationException.class)
    .recordExceptions(IOException.class, TimeoutException.class)
    .build();
```

**The `slowCallDurationThreshold` is the most important line for Section 60.1.** A dependency returning correct answers in 8 seconds has a zero percent failure rate, so a breaker configured only on failures never opens while the caller dies. **Slow calls must count.**

**And `ignoreExceptions` matters more than it looks.** A dependency correctly returning "not found" for 60 percent of requests is working perfectly; counting those as failures opens the breaker on healthy behaviour.

### 60.5.2 Timeouts: the thing the breaker depends on

```java
// Without these, the breaker has nothing to detect.
// The timeout is what CREATES the failure signal.
HttpClient client = HttpClient.newBuilder()
    .connectTimeout(Duration.ofMillis(500))
    .build();

HttpRequest request = HttpRequest.newBuilder(uri)
    .timeout(Duration.ofSeconds(2))         // <- read timeout, per request
    .build();
```

**Choosing the timeout is a real decision, not a round number:**

```
Set it from the dependency's p99, plus headroom.

  address service p50 = 20 ms, p99 = 180 ms
  timeout = 1 s   (>5x p99: real slowness is caught, normal
                   variation is not)

TOO SHORT: healthy slow requests fail, the breaker opens on a
           working dependency, and you have caused the outage.
TOO LONG:  threads are held, which is Section 60.1.

And the timeout must be SHORTER than the caller's own budget.
If your SLA is 500 ms, a 2 s dependency timeout is already a
violation before the breaker considers it a failure.
```

**Timeout budgets should be allocated down the call chain:**

```
user-facing request budget:   500 ms
  |- auth check                40 ms
  |- shipment lookup          120 ms
  |- address validation       150 ms   <- timeout, not "however long"
  |- own processing           100 ms
  |- headroom                  90 ms

Each hop knows its slice. Without this, timeouts multiply and
a three-hop chain with 2-second timeouts can take 6 seconds.
```

### 60.5.3 Bulkheads: containing the blast radius

The breaker stops calls to the failing dependency. **A bulkhead stops one dependency from consuming all of a shared resource in the first place.**

```
WITHOUT BULKHEADS                   WITH BULKHEADS
one thread pool: 200                address validation:  20 threads
  address calls    ->               shipment lookup:     80 threads
  shipment lookup  ->  ALL 200      pricing:             40 threads
  pricing          ->  consumed     everything else:     60 threads
                       by the
                       slow one     A slow address service can consume
                                    at most 20. The other 180 keep working.
```

```java
// Resilience4j bulkhead: bound the concurrent calls to one dependency.
BulkheadConfig bulkhead = BulkheadConfig.custom()
    .maxConcurrentCalls(20)
    .maxWaitDuration(Duration.ZERO)     // do not queue: reject immediately
    .build();
```

**`maxWaitDuration(ZERO)` is deliberate.** Queueing for a bulkhead slot reintroduces the waiting the bulkhead exists to prevent. Reject immediately and let the fallback handle it.

**Bulkheads and breakers solve different halves of the same problem,** and Section 60.1 needed both: the bulkhead would have contained the damage to 20 threads while the breaker was still deciding to open.

**The strongest version is a separate thread pool per dependency,** which isolates completely at the cost of more threads and context switching. Netflix's Hystrix defaulted to this; Resilience4j defaults to semaphore-based bulkheads, which are cheaper and do not isolate blocking behaviour as completely.

### 60.5.4 Fallbacks: what makes fast failure useful

**A breaker without a fallback converts a slow error into a fast error.** That is worth having. **A breaker with a fallback converts an outage into a degraded feature**, which is much better.

| Fallback | Example | When |
|---|---|---|
| **Cached value** | The last known good result | Data changes slowly |
| **Default value** | "Address not verified" | The absence is tolerable |
| **Degraded feature** | Skip validation, flag for review | The step is optional |
| **Queue for later** | Validate asynchronously | It can be deferred |
| **Fail the request clearly** | 503 with `Retry-After` | Nothing else is correct |

```java
@Service
public class AddressValidationClient {

    @CircuitBreaker(name = "addressValidation", fallbackMethod = "fallback")
    @Bulkhead(name = "addressValidation")
    @TimeLimiter(name = "addressValidation")
    public CompletableFuture<ValidationResult> validate(Address address) {
        return CompletableFuture.supplyAsync(() -> client.validate(address));
    }

    // Section 60.1's actual requirement: the booking does not need this.
    // Accept it, mark it for later, and keep the platform up.
    private CompletableFuture<ValidationResult> fallback(Address a, Throwable t) {
        metrics.counter("address.validation.degraded").increment();
        reviewQueue.enqueue(a);         // validate asynchronously later
        return CompletableFuture.completedFuture(ValidationResult.unverified());
    }
}
```

**That fallback is the whole answer to Section 60.1.** The dependency was never critical; nothing in the design expressed that, so its failure became a total outage.

**The fallback must not depend on the failing dependency,** and it must be fast. A fallback that calls another service, or that does a database query which is itself slow, moves the problem rather than solving it.

### 60.5.5 The ways a breaker causes the outage

**Thresholds too sensitive.** A breaker that opens on two failures out of two calls will open constantly during normal variation, and each opening is a self-inflicted outage.

```
minimumNumberOfCalls must be high enough that the failure rate
is statistically meaningful. 20 is a reasonable floor for a
busy endpoint; for a low-traffic one, use a count-based window
or a longer time window.
```

**Timeouts too short**, so healthy requests are classified as failures.

**No jitter on half-open probes across a fleet.** Two hundred instances all transitioning to half-open at the same moment send 200 probes simultaneously to a recovering dependency, re-killing it.

```java
// Jitter the wait duration per instance so the fleet does not
// probe in lockstep. Without this, recovery is repeatedly aborted.
Duration wait = baseWait.plusMillis(
    ThreadLocalRandom.current().nextLong(0, baseWait.toMillis() / 2));
```

**Breaker state shared incorrectly.** A breaker should be per instance, because instance A being unable to reach the dependency does not mean instance B cannot. A shared breaker turns one instance's network problem into a fleet-wide outage.

**Too coarse a granularity.** One breaker for an entire service means a single failing endpoint opens the breaker for healthy ones. Breakers should be per endpoint, or per dependency-plus-operation.

**And opening on client errors.** A dependency returning 400 for malformed requests is working; the caller is wrong. Counting 4xx as failures opens the breaker while the dependency is healthy.

### 60.5.6 Observability

```java
// State transitions are events worth alerting on. A breaker that
// opens is a dependency that has failed, and someone should know.
circuitBreaker.getEventPublisher()
    .onStateTransition(e -> {
        log.warn("Breaker {} {} -> {}", e.getCircuitBreakerName(),
                 e.getStateTransition().getFromState(),
                 e.getStateTransition().getToState());
        metrics.counter("circuitbreaker.transition",
            "name", e.getCircuitBreakerName(),
            "to", e.getStateTransition().getToState().name()).increment();
    })
    .onCallNotPermitted(e ->
        metrics.counter("circuitbreaker.rejected",
            "name", e.getCircuitBreakerName()).increment());
```

| Metric | Alert when | Means |
|---|---|---|
| Breaker state | Open for more than a minute | A dependency is down |
| Transition rate | Frequent flapping | Thresholds are wrong, or the dependency is unstable |
| Calls not permitted | Rising | How much traffic is being shed |
| Fallback rate | Rising | How degraded the feature is |
| Slow call rate | Rising while failure rate is flat | **The Section 60.1 signature** |

**That last row is worth watching specifically,** because a rising slow-call rate with a flat failure rate is the early warning for exactly the failure this chapter opens with.

## 60.6 Architecture Diagram

```mermaid
graph TB
    R[Request] --> BH{Bulkhead<br/>max 20 concurrent<br/>-> contains the blast radius}
    BH -->|"no slot"| FB[Fallback]
    BH -->|slot| CB{Circuit breaker}

    CB -->|CLOSED| TO{Timeout 1 s<br/>CREATES the failure signal}
    CB -->|OPEN| FB
    CB -->|HALF-OPEN| P[5 trial calls, jittered]

    TO -->|"success < 1 s"| OK[Result]
    TO -->|"timeout or error<br/>or SLOW"| REC[record failure]
    REC --> CB

    FB --> DEG[Degraded result:<br/>unverified + review queue<br/>-> the booking SUCCEEDS]

    style FB fill:#ffd
    style DEG fill:#dfd
```

```
  request
     |
  BULKHEAD: max 20 concurrent to this dependency
     |          -> a slow dependency can consume at most 20 threads,
     |             not all 200. The other 180 keep serving.
     |  no slot -> FALLBACK immediately (never queue)
     v
  CIRCUIT BREAKER
     |
   CLOSED -> call, with a 1 s TIMEOUT
     |         (the timeout is what CREATES the failure signal;
     |          without it a slow call is never counted)
     |
     |  slow calls count as failures  <- THE setting Section 60.1 needed
     |  failure rate > 50% over 60 s, min 20 calls
     v
   OPEN -> fail in microseconds, no thread held, NO LOAD on the
     |     struggling dependency
     |  after 20 s (JITTERED, or 200 instances probe at once)
     v
   HALF-OPEN -> 5 trial calls -> succeed: CLOSED / fail: OPEN

  FALLBACK: unverified + enqueue for later
     -> the booking SUCCEEDS. A non-critical dependency stays
        non-critical, which is what Section 60.1 got wrong.
```

## 60.7 Request Flow

```mermaid
sequenceDiagram
    participant U as User
    participant S as Shipment API
    participant CB as Breaker
    participant A as Address service

    Note over U,A: Normal
    U->>S: book shipment
    S->>CB: validate address
    CB->>A: POST /validate (timeout 1 s)
    A-->>CB: valid (30 ms)
    CB-->>S: valid
    S-->>U: 201 booked

    Note over U,A: The dependency becomes SLOW (not down)
    U->>S: book shipment
    S->>CB: validate
    CB->>A: POST /validate
    A--xCB: 1 s timeout
    Note over CB: recorded as a failure AND a slow call.<br/>Without a timeout this would hold a thread for 8 s.
    CB->>CB: slow call rate 68% > 50% -> OPEN
    CB-->>S: fallback: unverified
    S-->>U: 201 booked (flagged for review)

    Note over U,A: Breaker OPEN
    U->>S: book shipment
    S->>CB: validate
    CB-->>S: fallback immediately (microseconds, NO call made)
    S-->>U: 201 booked
    Note over CB,A: the address service receives ZERO load<br/>and can actually recover

    Note over CB,A: After 20 s (jittered)
    CB->>A: 1 trial call
    A-->>CB: valid (25 ms)
    CB->>CB: probes pass -> CLOSED
```

1. **The timeout converts a slow call into a countable failure,** which is what the breaker needs.
2. **Slow calls count toward the threshold,** so a dependency that never errors still trips it.
3. **Once open, no call is made at all,** so the dependency receives no load and can recover.
4. **The fallback keeps the booking working,** which is the actual requirement.
5. **Probes are few and jittered,** so a recovering dependency is not immediately re-killed by the fleet.

## 60.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Timeout | Creates the failure signal | Absent, so slow calls are never failures | Set from p99, shorter than your own budget |
| Failure threshold | When to open | Too low, so it flaps; too high, so it opens too late | 50 percent with a meaningful minimum |
| `minimumNumberOfCalls` | Statistical significance | Absent, so two failures open it | 20 or more on busy endpoints |
| **Slow call threshold** | **Catches degradation without errors** | **Absent: Section 60.1's exact failure** | **Count slow calls as failures** |
| Sliding window | What "recent" means | Count-based on low traffic is stale | Time-based, typically 30 to 60 s |
| Wait duration | Recovery pause | Not jittered, so the fleet probes in lockstep | Jitter per instance |
| Half-open probes | Tests recovery | Too many, re-killing the dependency | A handful, not a ramp |
| Exception classification | What counts | 4xx counted, so a healthy service trips it | Ignore client errors and not-found |
| Bulkhead | Bounds resource consumption | Absent, so one dependency takes all threads | Per-dependency limit, no queueing |
| Fallback | Makes fast failure useful | Absent, or itself slow or dependent | Fast, independent, and tested |
| Granularity | Scope of the breaker | Per service, so one endpoint trips all | Per dependency and operation |
| Breaker scope | Per instance vs shared | Shared, so one instance's problem is fleet-wide | Per instance |

## 60.9 Production Example

**Netflix's Hystrix** popularised the pattern, and their published reasoning is Section 60.1 exactly: at their scale, with each request touching many services, a single slow dependency without isolation reliably takes down the caller. Their default of a separate thread pool per dependency was a deliberate choice to isolate blocking completely.

**Hystrix is now in maintenance mode and Resilience4j is the recommended successor**, which is worth knowing because a great deal of writing still references Hystrix. The pattern is identical; the implementation is lighter, functional, and does not require a thread pool per dependency.

**Service meshes** (Chapter 27) implement circuit breaking at the proxy, so it applies uniformly without application code. Envoy's outlier detection ejects hosts that are failing, which is a breaker at host granularity rather than dependency granularity, and the two compose.

**AWS SDKs** ship with adaptive retry and timeout behaviour precisely because the naive alternative, retrying immediately on failure with no backoff, is what turns a partial outage into a total one.

**And the failure mode that appears in published post-mortems repeatedly** is the one in Section 60.5.5: a breaker configured too sensitively, or with too short a timeout, opening on a healthy dependency and causing the outage it was installed to prevent.

## 60.10 Advantages

- **Converts slow failure into fast failure,** which is what protects thread pools.
- **Removes load from a struggling dependency,** allowing it to recover.
- **Contains failure to one feature** rather than the whole service.
- **Makes degradation explicit and designed** rather than accidental.
- **Fails fast, so users get an answer** instead of a hanging request.
- **Provides a clear signal** that a dependency is unhealthy.
- **Prevents metastable failure,** where a system stays down after the cause is fixed.

## 60.11 Limitations

- **Useless without a timeout,** which is the most common misconfiguration.
- **It does not fix the dependency,** only your survival of its failure.
- **Fallbacks must exist and be meaningful,** or you have only changed the error's speed.
- **Badly tuned, it causes outages** by opening on healthy dependencies.
- **Per-instance state means inconsistent behaviour** across a fleet.
- **It cannot help if every dependency is critical,** beyond making failure fast.
- **Adds configuration surface** that must be maintained per dependency.
- **Half-open probing can re-kill a recovering dependency** without jitter.

## 60.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Circuit breaker | Fast failure; dependency relief | Configuration; risk of tripping on healthy | Thread exhaustion from one slow dependency |
| Lower failure threshold | Trips earlier, protects sooner | More false trips | Slower protection, more damage first |
| Higher `minimumNumberOfCalls` | No trips on tiny samples | Slower to open on low-traffic endpoints | Flapping on normal variation |
| Slow calls count as failures | Catches degradation without errors | Needs a sensible duration threshold | Section 60.1: a breaker that never trips |
| Bulkhead | Bounded blast radius | Threads reserved; rejections under load | One dependency consuming everything |
| Separate thread pools | Complete isolation | More threads, context switching | Semaphore bulkheads, less isolation |
| Rich fallback | Degradation instead of failure | Fallback code to write and maintain | Fast errors instead of slow ones |
| Shorter timeout | Threads freed sooner | Healthy slow requests fail | Threads held longer under degradation |

The trade at the centre: **you accept giving up on some requests in order to keep the service alive for the rest.** That is only the right trade when you have decided in advance which requests are worth giving up on, which is what a fallback expresses.

## 60.13 Common Mistakes

- **A breaker with no timeout,** so slow calls are never counted and it never opens.
- **Not counting slow calls,** which misses degradation without errors entirely.
- **`minimumNumberOfCalls` too low,** so it trips on two failures.
- **Timeouts too short,** turning healthy variation into failures.
- **No jitter on half-open,** so a fleet re-kills a recovering dependency.
- **Counting 4xx as failures,** opening on a healthy service.
- **One breaker per service** instead of per dependency and operation.
- **No fallback,** so the breaker only changes the error's speed.
- **A fallback that is slow or that calls another service.**
- **No bulkhead,** so the damage before the breaker opens is already fatal.
- **Sharing breaker state across instances,** making one instance's problem everyone's.
- **Timeouts that exceed the caller's own budget,** so the SLA is violated before the breaker acts.
- **Not alerting on breaker state,** so an open breaker is invisible.

## 60.14 Interview Questions

1. What problem does a circuit breaker solve, and why is slow worse than down?
2. Describe the three states and every transition.
3. Why is a breaker useless without a timeout?
4. Your dependency is slow but returns correct answers. Will a breaker open? What setting is required?
5. What is a bulkhead and how does it differ from a breaker?
6. How would you choose a timeout value?
7. What is a fallback and what must be true of it?
8. How can a circuit breaker cause an outage?
9. Why must half-open probes be jittered across a fleet?
10. Should breaker state be per instance or shared? Why?
11. What metric warns you before Section 60.1 happens?

## 60.15 Production Best Practices

- **Always set an explicit timeout,** derived from the dependency's p99 and bounded by your own budget.
- **Enable slow-call detection.** This is the setting that catches degradation.
- **Set `minimumNumberOfCalls` high enough to be meaningful,** at least 20 on busy endpoints.
- **Use time-based sliding windows,** typically 30 to 60 seconds.
- **Jitter the open-state wait per instance.**
- **Keep half-open probes to a handful.**
- **Ignore client errors and not-found** in failure counting.
- **One breaker per dependency and operation,** not per service.
- **Keep breaker state per instance.**
- **Add a bulkhead per dependency,** rejecting rather than queueing.
- **Write a meaningful fallback,** fast and independent of the failing dependency.
- **Allocate a timeout budget across the call chain** rather than setting each independently.
- **Alert on breaker state, transition rate, and rejection rate,** and watch slow-call rate specifically.
- **Test with induced latency,** not only with induced failure.

## 60.16 Summary

A circuit breaker monitors calls to a dependency and, once failures exceed a threshold, stops making them and fails immediately instead. The point is not to make the dependency work; it is to make your service survive the dependency not working.

**The failure it exists to prevent is Section 60.1's, and the crucial detail is that slow is worse than down.** A dependency that refuses connections returns in milliseconds and frees the thread. A dependency that answers correctly in eight seconds holds a request thread for eight seconds, and threads are the scarcest resource in a synchronous service. At four hundred requests per second against a two hundred thread pool, the pool exhausts in well under a minute, and every endpoint fails, including ones that never touched the slow dependency. **A non-critical dependency takes down critical paths**, and then the system stays down after the dependency recovers because the backlog immediately re-saturates it.

**A breaker without a timeout does nothing**, and this is the most common implementation error. The breaker counts failures, and a slow call is not a failure until something declares it one, which is exactly what a timeout does. **Slow calls must also count toward the threshold in their own right**, because a dependency returning correct answers slowly has a zero percent error rate and will never trip a failure-rate-only breaker while the caller dies. Section 60.1's platform had a breaker configured and it never opened.

**A breaker needs a companion on each side.** In front, a bulkhead bounding how much of a shared resource one dependency may consume, so the damage during the seconds before the breaker opens is contained to twenty threads rather than two hundred. Behind, a fallback, because failing fast is worth something and degrading gracefully is worth far more. Section 60.1's address validation was optional all along; nothing in the design expressed that, so its slowness became a total outage, and a three-line fallback accepting the booking as unverified and queueing it for later review would have prevented the entire incident.

Finally, **a badly tuned breaker causes the outage it was installed to prevent.** Thresholds that trip on two failures, timeouts shorter than the dependency's normal p99, counting client errors as dependency failures, and unjittered half-open probes from two hundred instances arriving simultaneously at a recovering service are all ways to convert a healthy dependency into an unavailable one. The settings are not decoration, and the one metric worth watching before anything goes wrong is a rising slow-call rate against a flat failure rate, which is the signature of the exact failure this chapter opens with.

## 60.17 Quick Revision Notes

- **Slow is worse than down.** A slow call holds a thread; a fast failure does not.
- **Three states:** CLOSED (calls pass, failures counted) -> OPEN (fail instantly, no calls) -> HALF-OPEN (a few probes) -> CLOSED or OPEN.
- **A breaker without a TIMEOUT is useless.** The timeout creates the failure signal.
- **SLOW CALLS MUST COUNT AS FAILURES,** or a degraded dependency never trips it.
- **`minimumNumberOfCalls` >= 20,** or it trips on two failures.
- **Time-based sliding window,** 30 to 60 seconds.
- **JITTER the open-state wait,** or 200 instances probe a recovering dependency at once.
- **Ignore 4xx and not-found.** A dependency returning them is healthy.
- **Per dependency AND operation,** not per service. **Per instance,** not shared.
- **BULKHEAD in front:** bound concurrent calls, reject rather than queue.
- **FALLBACK behind:** cached, default, degraded, deferred, or a clear 503. Must be fast and independent.
- **Allocate a timeout BUDGET down the chain,** or timeouts multiply.
- **The early warning: slow-call rate rising while failure rate is flat.**
- **A badly tuned breaker causes outages.** Test with induced LATENCY, not just failure.

## 60.18 Mini Quiz

1. Why is a slow dependency more dangerous than a failed one?
2. Why does a breaker with no timeout never open?
3. Your dependency returns correct answers in 8 seconds. Will a standard breaker trip?
4. What does a bulkhead add that a breaker does not?
5. Why must half-open probes be jittered?
6. How would you pick a timeout value?
7. How can a circuit breaker cause the outage it was meant to prevent?

**Answers**

1. Because a failed connection returns almost immediately, releasing the request thread to serve someone else, whereas a slow response occupies that thread for its entire duration. Threads are the scarcest resource in a synchronous service, so a dependency that takes eight seconds instead of forty milliseconds multiplies the number of threads needed to sustain the same request rate by two hundred. The pool exhausts, and once it does every endpoint fails, including those that never call the slow dependency, because they queue behind the same exhausted resource. A hard failure is self-limiting; slowness consumes capacity without bound, which is why it converts one dependency's degradation into a total outage.

2. Because a breaker opens on failures, and without a timeout a slow call is never classified as one. The call eventually returns successfully, after however long the network and operating system permit, so the failure rate stays at zero while every request holds a thread for the full duration. The breaker's counters look perfectly healthy right up until the service dies of thread exhaustion. The timeout is what converts "this is taking too long" into a countable failure event, which is why it is not an optional companion to the pattern but a prerequisite for it functioning at all.

3. Not with default settings, because its failure rate is zero: every call returns a correct answer. This is precisely the gap that requires the slow-call configuration, which classifies any call exceeding a duration threshold as a slow call and trips the breaker when the slow-call rate crosses its own threshold, independently of errors. Setting a slow-call duration threshold of around two seconds with a fifty percent rate threshold means a dependency that has degraded without failing will open the breaker. Without it, the most common real-world degradation pattern, getting slower rather than erroring, is entirely invisible to the protection you installed.

4. It bounds how much of a shared resource one dependency may consume, which limits the damage during the window before the breaker has gathered enough evidence to open. The breaker is reactive and needs a statistically meaningful sample, so for some seconds the dependency is still being called, and without a bulkhead those calls can consume every thread in the pool. A bulkhead limiting that dependency to twenty concurrent calls means the worst case is twenty threads occupied while the remaining capacity continues serving unrelated requests. It should reject immediately rather than queue for a slot, since queueing reintroduces exactly the waiting it exists to prevent.

5. Because every instance in the fleet independently opens its breaker at roughly the same moment, waits the same configured duration, and therefore transitions to half-open simultaneously. Two hundred instances each sending five probes produces a thousand requests arriving at a dependency that is only just recovering, which is often enough to overwhelm it again, whereupon every breaker reopens and the cycle repeats. Adding a random component to each instance's wait duration spreads the probes over time, so the recovering dependency receives a trickle it can absorb, and instances whose probes succeed close their breakers and gradually restore normal traffic rather than all of it arriving at once.

6. From the dependency's observed latency distribution rather than from a round number. Take its p99 under normal conditions and allow several times that as headroom, so genuine slowness is caught while ordinary variation is not: a dependency with a p99 of 180 milliseconds might get a one-second timeout. The value must also fit within the caller's own latency budget, because a two-second dependency timeout inside a request with a 500 millisecond target has already violated the target before the breaker considers anything wrong. In a multi-hop chain, the budget should be allocated explicitly across the hops, otherwise independently chosen timeouts multiply and a three-hop call can take far longer than any single timeout suggests.

7. By opening on a dependency that is actually healthy. A failure threshold with no meaningful minimum call count will trip on two failures out of two calls during a quiet period, taking a working dependency offline for everyone. A timeout set below the dependency's normal p99 classifies routine requests as failures, so the breaker opens under normal load. Counting client errors such as 400 or 404 as dependency failures trips it while the dependency is behaving correctly. And unjittered half-open probing repeatedly kills a recovering service, extending an outage indefinitely. In each case the protection mechanism becomes the fault, which is why these settings need to be derived from measurements and tested with induced latency rather than chosen by intuition.

## 60.19 Hands-on Exercise

**Part 1: reproduce the outage.** Build a service with a 200-thread pool calling a dependency you can slow down. Introduce 8-second latency and measure how long until unrelated endpoints fail.

**Part 2: add a timeout only.** Set a 1-second timeout with no breaker. Measure the improvement and note that the dependency still receives full load.

**Part 3: add a breaker without slow-call detection.** Make the dependency slow but not failing. Confirm the breaker never opens.

**Part 4: enable slow calls.** Add the slow-call threshold and confirm the breaker now opens. Measure the time to open and the thread pool's recovery.

**Part 5: add a bulkhead.** Measure how many threads the slow dependency consumes before the breaker opens, with and without a bulkhead.

**Part 6: add a fallback.** Implement the unverified-plus-queue fallback and confirm bookings still succeed with the dependency completely down.

**Part 7: cause a self-inflicted outage.** Set `minimumNumberOfCalls` to 2 and a timeout below the dependency's p99. Run normal traffic and count how often the breaker opens on a healthy dependency.

**Part 8: kill a recovery.** Run 50 instances with identical wait durations. Recover the dependency and watch the synchronised probe storm re-open every breaker. Add jitter and compare.

## 60.20 Further Reading

- *Release It!*, Michael Nygard, chapters on circuit breakers, bulkheads, and stability patterns. This is the source of the pattern's popularity and remains the best treatment.
- Resilience4j's documentation, particularly on slow-call detection and bulkhead types.
- Netflix's Hystrix wiki, for the reasoning behind thread pool isolation, noting that Hystrix is now in maintenance.
- Envoy's outlier detection documentation, for circuit breaking at the proxy layer.
- Marc Brooker's writing on timeouts, retries, and backoff, which is unusually precise about the maths.
- Chapter 13 of this book for metastable failure, Chapter 27 for service meshes, Chapter 61 for retries, which compose with breakers, and Chapter 62 for rate limiting, which is the other side of the same protection.

---

**Next chapter: Chapter 61, Retry Patterns.** The mechanism that most often turns a partial failure into a total one: why naive retries amplify load exactly when a system can least absorb it, what backoff and jitter actually do to the arrival distribution, and the small number of rules that make retrying safe.
