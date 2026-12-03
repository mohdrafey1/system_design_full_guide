# Chapter 129: ChatGPT Architecture, Meta Serverless, Cloudflare PostgreSQL Scaling

## 129.1 Problem Statement

Three published incidents, from three companies, in three different kinds of system.

**OpenAI, 11 December 2024.** ChatGPT, the API, and Sora were down or badly degraded for a little over four hours, from 3:16 PM to 7:38 PM Pacific time. The cause, according to OpenAI's public write-up, was not a model, a GPU shortage, or a traffic spike. **It was a new telemetry service**, deployed across clusters to collect Kubernetes metrics, whose configuration made a very large number of nodes issue expensive requests to the Kubernetes API servers at once. The API servers were overwhelmed. Service discovery depended on them in ways that DNS caching had hidden, so failures spread as caches expired. And rolling the change back needed the Kubernetes control plane that the change had just taken down.

**Meta, described in the XFaaS paper (SOSP 2023).** During peak hours, the social-graph database TAO was running at expected high load when a high-volume serverless function added more. TAO began failing requests, the function's retries amplified the load into several other services, and an indexing service was overloaded in turn. **Finding the cause and mitigating it took a full day**, and ended with a large share of all function executions on Meta's serverless platform being paused by hand.

**Cloudflare, 2 November 2020.** A network switch in one rack entered a partially working state for six minutes. The etcd cluster used for database leader election lost the ability to elect a leader. The PostgreSQL cluster manager, unable to confirm its primary was healthy, promoted a synchronous replica, which worked without data loss, but a defect meant every replica then had to be rebuilt. The authentication database's primary, deprived of the replica that normally absorbed its reads, overloaded. **API success rates dipped as low as 75%, the dashboard ran up to 80 times slower, and the incident lasted six hours and 33 minutes.**

**None of these failures was in the component people usually worry about.** Not the language model, not the function code, not PostgreSQL's storage engine. Each was a control mechanism, a load path, or a protection that was missing or misbehaved under pressure. This chapter studies the three systems behind these incidents, ChatGPT's serving and data layer, Meta's XFaaS, and Cloudflare's PostgreSQL fleet, **using only what their builders have published, and saying so wherever the details are not public.**

## 129.2 Why This Problem Exists

**Each system runs a workload that breaks a familiar assumption.**

**LLM inference is not a stateless request.** A chat response is generated one token at a time over seconds, holding gigabytes of per-request state (the attention key-value cache) on a GPU that costs far more than a CPU server. The request is long-lived, streamed, and expensive in a way that varies by orders of magnitude between a short question and a long document. Chapter 62's lesson that request counts are a poor proxy for cost applies with full force.

**Serverless at hyperscale is a capacity planning problem disguised as a programming model.** Functions are easy to write, so thousands of teams write them, and their load is spiky: the XFaaS paper reports a peak-to-trough ratio as high as 4.3. Provisioning for peak wastes most of the fleet most of the day; provisioning for average fails at peak. And every function calls something else, so the platform can overload its downstream services faster than any single team could.

**A relational database at global scale still has one writer.** PostgreSQL's leader-follower replication (Chapter 44) scales reads with replicas, but writes, connections, and failover all concentrate on one primary. Many tenants sharing a cluster compete for the same CPU, connections, and locks, so one tenant's batch job becomes everyone's latency.

**And all three depend on control systems that are invisible when healthy.** Kubernetes API servers, etcd, quota services, cluster managers, and service discovery are on nobody's request path diagram. They are on every request path in practice, and they fail in degraded, partial ways that are harder to handle than clean crashes.

## 129.3 Real World Analogy

**ChatGPT is a kitchen with a few extraordinarily expensive ovens.** Each dish is cooked a layer at a time, and each oven can hold many dishes at once if the chef is clever about loading it. Leaving an oven half empty wastes a fortune; overfilling it means every dish comes out late. The kitchen's skill is batching orders into ovens continuously, starting each customer's plate as early as possible, and serving it course by course as it cooks, which is streaming.

**XFaaS is a laundry service for a city.** Some customers need shirts back in an hour; others are happy with tomorrow. Rather than building enough machines for the Monday morning peak, the laundry runs urgent loads immediately and saves the "by tomorrow" loads for the quiet night shift, keeping machines busy around the clock. And when the water company says pressure is dropping, the laundry slows down, rather than draining the mains for the whole street.

**Cloudflare's PostgreSQL is an apartment building on one water main.** Every flat draws from the same supply. When one tenant fills a swimming pool, everyone's shower runs cold. The fix is a flow limiter on each flat's supply that tightens when building pressure drops, plus a second building across town that can take over if the main bursts.

## 129.4 Simple Explanation

**Three systems, three central problems, and one shared lesson.**

| | ChatGPT | Meta XFaaS | Cloudflare PostgreSQL |
|---|---|---|---|
| Workload | Streamed LLM responses | Trillions of function calls per day | OLTP for control-plane services |
| Scarce resource | GPU memory and time | Worker capacity at peak | Primary database, connections |
| Central technique | Batching and caching on GPUs; read scaling on PostgreSQL | Defer delay-tolerant work; pace calls to downstream services | Per-tenant connection limits; automated HA |
| Published failure | Control-plane overload (Dec 2024) | Downstream overload (TAO) | Partial network failure, cascading through HA |
| What is published | Database layer, incidents, API behaviour | Full architecture paper | Talks and blog posts on HA and isolation |
| What is not | Model serving internals, fleet size | Code-level details, some parameters | Cluster counts, current topology |

**The shared lesson:**

```
EVERY LAYER MUST PROTECT THE LAYER BELOW IT,
AND THE PROTECTION MUST NOT BECOME THE NEXT FAILURE.

ChatGPT:     token-based rate limits, cache leases, query blocking,
             and a telemetry agent that overloaded the control plane
XFaaS:       AIMD back-pressure on function execution, added after
             functions overloaded TAO
Cloudflare:  per-tenant pool limits in PgBouncer, and an HA system
             whose automatic promotion deepened a partial failure
```

## 129.5 Technical Deep Dive

### 129.5.1 How to read these studies

Each study separates three kinds of statement:

```
PUBLISHED     stated by the company in a post, paper, talk, or status write-up.
              Cited in Section 129.20.
INDUSTRY      published techniques that systems of this kind commonly use,
              from papers and open-source projects. NOT claimed for the company.
ASSUMPTION    numbers chosen for an estimate, labelled as such.
```

**Where a company has not published a detail, the study says so rather than guessing.** That matters most for ChatGPT, whose model serving stack is largely unpublished.

### 129.5.2 Study A: ChatGPT

#### Requirements

**Functional:** send a message in a conversation and receive a streamed response; conversation history; file and image inputs; multiple models; an API for developers with the same models; account, subscription, and usage limits.

**Non-functional:** time to first token low enough to feel responsive (a second or two, not ten); tokens streamed steadily thereafter; very high availability for a product used daily by hundreds of millions; cost per token low enough to be viable, which makes GPU utilisation a first-class requirement.

#### Back of the envelope (assumptions, not OpenAI's figures)

OpenAI's January 2026 engineering post refers to 800 million ChatGPT users. Everything else below is an assumption for illustration, using Chapters 75 to 79:

```
ASSUMPTIONS
  Messages per day                          2 B
  Average output tokens per message         500
  Average input tokens (history + prompt)   3,000

TOKENS
  Output tokens per day                     1 x 10^12
  Average output rate                       about 11.6 M tokens/s
  Peak (2x)                                 about 23 M tokens/s

KV CACHE, for an OPEN model of known shape (Llama 2 70B: 80 layers,
  8 key-value heads with grouped-query attention, head dimension 128, fp16)
  Per token: 2 (K and V) x 80 x 8 x 128 x 2 bytes  = 327,680 B, about 320 KB
  One 4,000-token conversation                       about 1.3 GB
  Eight 80 GB GPUs = 640 GB; weights about 140 GB;
    remaining about 450 GB / 1.3 GB              about 350 concurrent sequences

DECODE SPEED (memory-bandwidth bound, ideal upper bound)
  Each decode step reads all weights once:  140 GB
  Eight GPUs at about 3.35 TB/s each:       about 27 TB/s
  Step time                                 about 5 ms -> about 190 steps/s
  Batch of 1:   about 190 tokens/s for the whole node
  Batch of 64:  about 12,000 tokens/s for the SAME step cost
```

**The second calculation is the economics of the whole system.** A decode step costs roughly the same whether it serves one sequence or sixty-four, because the dominant cost is reading the weights from memory. **Batching many conversations into each step is what makes serving affordable**, and the KV cache, which grows with every token of every conversation, is what limits how large the batch can be. Frontier models are larger than this example and their shapes are not published, but the shape of the trade-off is the same.

#### What OpenAI has published about the architecture

- **Cloud and orchestration.** OpenAI has said it runs on Microsoft Azure, and has since announced capacity agreements with other providers. Its 2021 post "Scaling Kubernetes to 7,500 nodes" describes very large Kubernetes clusters for research workloads, and the December 2024 write-up confirms that production services run on many Kubernetes clusters.
- **The API contract.** The public API documentation describes streaming responses delivered as server-sent events (Chapter 74), rate limits expressed in both requests per minute and tokens per minute, organised into usage tiers, a Batch API that completes requests within a 24-hour window at a lower price, and automatic prompt caching that discounts repeated prompt prefixes.
- **Prompt cache routing.** OpenAI's prompt caching documentation describes routing requests by a hash of the prompt's initial prefix, so that requests sharing a prefix tend to reach machines that recently processed it. That is cache affinity by consistent hashing (Chapter 50).
- **The database layer**, described in detail in the January 2026 post and summarised below.
- **Incidents**, through public status-page write-ups.

**Not published:** how models are partitioned across GPUs, the serving engine, batching and scheduling policy, how requests are routed between models and regions, GPU fleet size, and how conversation context is assembled server-side. The next subsection describes techniques the industry has published for these problems, not OpenAI's implementation.

#### The inference problem (industry techniques)

```
PREFILL      process the whole prompt at once. Compute-bound, parallel,
             fast per token. Determines time to first token.
DECODE       generate one token at a time, each depending on the last.
             Memory-bandwidth-bound. Determines tokens per second.
KV CACHE     keys and values for every previous token, kept on the GPU
             so decode does not recompute them. Grows per token.
```

| Technique | Published in | Problem it solves |
|---|---|---|
| Continuous (iteration-level) batching | Orca, OSDI 2022 | Requests join and leave the batch at every step, so a long response does not hold a batch hostage |
| Paged KV cache | vLLM / PagedAttention, SOSP 2023 | Allocates KV memory in blocks like virtual memory pages, removing fragmentation and allowing shared prefixes |
| Prefix caching | vLLM and others | Reuse KV for an identical prompt prefix, such as a long system prompt |
| Speculative decoding | Leviathan et al., 2023 | A small model drafts several tokens; the large model verifies them in one step |
| Prefill and decode disaggregation | DistServe (OSDI 2024), Splitwise (ISCA 2024) | Run the two phases on separate GPU pools so long prompts do not stall streaming |
| Quantisation | Many | Smaller weights: less memory to read per step, more room for KV cache |

**Prefix-affinity routing ties these together.** If a request lands on a machine that already holds the KV cache for its prefix, prefill for that part is skipped. Routing by a hash of the prefix makes that likely; bounded-load consistent hashing stops one popular prefix from overloading a single machine.

```java
public class PrefixAffinityRouter {

    private final ConsistentHashRing<ModelReplica> ring;     // Chapter 50
    private final double maxLoadFactor = 1.25;               // bounded loads

    /** Route by the first N tokens so shared prefixes reuse cached KV state. */
    public ModelReplica route(List<Integer> promptTokens) {
        int prefixLen = Math.min(promptTokens.size(), 256);
        long key = mix64(promptTokens.subList(0, prefixLen).hashCode());

        double averageLoad = ring.averageInFlight();
        // Walk the ring from the key's position: take the first replica that
        // is not overloaded, so one hot prefix cannot melt a single replica.
        for (ModelReplica r : ring.walkFrom(key)) {
            if (r.isHealthy() && r.inFlight() < averageLoad * maxLoadFactor + 1) return r;
        }
        throw new NoCapacityException("all replicas above bounded load");
    }

    /** SplitMix64 finaliser: spreads list hash codes evenly around the ring. */
    private static long mix64(long z) {
        z = (z ^ (z >>> 30)) * 0xbf58476d1ce4e5b9L;
        z = (z ^ (z >>> 27)) * 0x94d049bb133111ebL;
        return z ^ (z >>> 31);
    }
}
```

#### Streaming, and limiting by tokens

**A streamed response is a long-lived HTTP response that emits events as tokens are produced** (Chapter 74). Two design points matter: the limiter must charge in tokens rather than requests, and the system must decide what happens to a response when the client disconnects.

```java
@RestController
public class ChatStreamController {

    private final TokenBucketLimiter tokenLimiter;   // Chapter 62, cost = tokens
    private final Tokenizer tokenizer;
    private final InferenceClient inference;
    private final ConversationStore conversations;

    @PostMapping(value = "/v1/conversations/{id}/messages",
                 produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public Flux<ServerSentEvent<String>> send(@PathVariable String id,
                                              @RequestBody UserMessage msg,
                                              Principal user) {
        // Charge the worst case up front: prompt plus maximum output.
        int reserved = tokenizer.count(msg.text()) + msg.maxOutputTokens();
        if (!tokenLimiter.tryConsume(user.getName(), reserved)) {
            return Flux.error(new ResponseStatusException(HttpStatus.TOO_MANY_REQUESTS));
        }

        StringBuilder full = new StringBuilder();
        AtomicInteger produced = new AtomicInteger();

        return conversations.appendUserMessage(id, msg)
                .thenMany(inference.stream(id, msg))                 // Flux<Token>
                .doOnNext(t -> { full.append(t.text()); produced.incrementAndGet(); })
                .map(t -> ServerSentEvent.builder(t.text()).event("delta").build())
                .concatWith(Flux.just(ServerSentEvent.builder("").event("done").build()))
                // Persist whatever was generated, even if the client went away,
                // and refund the tokens that were reserved but never produced.
                .doFinally(signal -> {
                    conversations.appendAssistantMessage(id, full.toString(), signal);
                    int unused = msg.maxOutputTokens() - produced.get();
                    if (unused > 0) tokenLimiter.refund(user.getName(), unused);
                });
    }
}
```

**Cancelling generation when the client disconnects is a cost decision.** Continuing wastes GPU time on tokens nobody reads; stopping means a user who refreshes loses the response. Either is defensible, and the choice should be explicit.

#### The database layer, as OpenAI published it

OpenAI's January 2026 post, "Scaling PostgreSQL to power 800 million ChatGPT users", is the most detailed public account of any part of ChatGPT's backend. Its main points:

```
TOPOLOGY
  One primary: Azure Database for PostgreSQL flexible server, in HA mode
    with a hot standby.
  Nearly 50 read replicas across multiple regions, several per region.
  Not sharded. Write-heavy, shardable workloads moved to sharded systems
    such as Azure Cosmos DB. NO NEW TABLES in the PostgreSQL deployment.
  Load grew more than 10x in a year; reported p99 client latency in the
    low double-digit milliseconds.

CONNECTIONS
  Azure's limit: 5,000 connections per instance.
  PgBouncer in transaction or statement pooling mode; one Kubernetes
    deployment of PgBouncer pods per replica, co-located by region.
  Average connection time fell from 50 ms to 5 ms in their benchmarks.

PROTECTING THE PRIMARY
  Reads go to replicas wherever possible; reads inside write transactions
    stay on the primary.
  Redundant writes removed, lazy writes where possible, backfills rate-limited
    (some take more than a week).
  High- and low-priority traffic on separate instances.

QUERIES AND SCHEMA
  A 12-table join was linked to past high-severity incidents; avoid
    multi-way joins, move join logic to the application, review ORM SQL.
  idle_in_transaction_session_timeout so idle transactions cannot block
    autovacuum.
  Only lightweight schema changes that do not rewrite a table; a strict
    5-second timeout on schema changes; indexes created and dropped
    CONCURRENTLY.

OVERLOAD
  The recurring pattern: an upstream problem (cache failure, expensive join,
    write storm from a launch) spikes database load, and retries make it worse.
  Rate limiting at application, pooler, proxy, and query layers.
  The ORM can block specific query digests during a surge.
  Cache leasing: on a miss, ONE reader repopulates; others wait.
  One SEV-0 PostgreSQL incident in 12 months, during the ImageGen launch,
    when write traffic rose more than 10x as over 100 million users signed
    up in a week.

NEXT
  Cascading replication with Azure, so intermediate replicas relay WAL and
    the primary is not the bottleneck for more than 100 replicas.
```

**Two of these deserve code, because they generalise.** The first is the cache lease, which is Chapter 34's stampede protection:

```java
public class LeasedCache {

    private final StringRedisTemplate redis;
    private final ProfileRepository replicaRepository;     // reads from a replica

    public Optional<UserProfile> get(String userId) throws InterruptedException {
        String key = "profile:" + userId;
        String cached = redis.opsForValue().get(key);
        if (cached != null) return Optional.of(UserProfile.decode(cached));

        // Only the lease holder goes to the database for this key.
        Boolean leader = redis.opsForValue()
                .setIfAbsent("lease:" + key, "1", Duration.ofSeconds(5));
        if (Boolean.TRUE.equals(leader)) {
            try {
                UserProfile p = replicaRepository.load(userId);
                redis.opsForValue().set(key, p.encode(), Duration.ofMinutes(10));
                return Optional.of(p);
            } finally {
                redis.delete("lease:" + key);
            }
        }

        // Everyone else waits briefly for the leader's result instead of
        // stampeding the database when the hit rate collapses.
        for (int i = 0; i < 10; i++) {
            Thread.sleep(50);
            cached = redis.opsForValue().get(key);
            if (cached != null) return Optional.of(UserProfile.decode(cached));
        }
        return Optional.empty();     // caller degrades rather than querying
    }
}
```

The second is the schema-change rule. **A DDL statement waiting for a lock blocks every query that arrives after it**, so an `ALTER TABLE` stuck behind one long transaction can stall a whole table. A short lock timeout makes the migration fail fast instead:

```sql
-- Fail the migration rather than queue every query behind it.
SET lock_timeout = '5s';
ALTER TABLE conversations ADD COLUMN archived_at timestamptz;   -- no table rewrite

-- Never take a long exclusive lock to build an index.
CREATE INDEX CONCURRENTLY idx_conversations_archived ON conversations (archived_at);

-- Idle transactions hold back vacuum and bloat every table they touch.
ALTER SYSTEM SET idle_in_transaction_session_timeout = '60s';
```

**The headline lesson is how far one primary goes** when reads are offloaded, writes are disciplined, and new write-heavy workloads go elsewhere by policy. It is the opposite of sharding early (Chapter 42), and it works because the team treats the primary's write capacity as the scarcest resource in the company.

#### Failures OpenAI has published

**March 2023.** OpenAI took ChatGPT offline after some users could see the titles of other users' conversations. Its write-up traced the cause to a bug in the open-source Redis client library: a request cancelled at the wrong moment left a connection in a corrupted state, so the next request on that connection could receive data meant for someone else. OpenAI reported that payment-related information for about 1.2% of ChatGPT Plus subscribers active during a nine-hour window may have been visible to other users. **The lesson is that a cache connection is shared state**, and a cancellation path that is never tested under load is part of the security boundary.

**December 2024**, from Section 129.1. OpenAI's write-up described a telemetry service rolled out to all clusters whose configuration caused resource-intensive Kubernetes API operations on a very large number of nodes. It had been tested in staging, where the cluster was small enough for the load to be harmless. DNS caching delayed the impact, which let the rollout proceed further before the failure became visible, and remediation was slow because fixing the clusters needed the Kubernetes API that was overloaded. Remediations OpenAI listed included phased rollouts with better monitoring, keeping the data plane able to run without the control plane, and break-glass access to the API servers under load. **The lesson is Chapter 64's observability paradox: the monitoring system is a production workload, and its load scales with the thing it watches.**

### 129.5.3 Study B: Meta's serverless platform, XFaaS

#### What was published, and the numbers

The SOSP 2023 paper *XFaaS: Hyperscale and Low Cost Serverless Functions at Meta* describes the platform in detail. Figures it reports:

```
Function calls                   trillions per day
Servers                          more than 100,000, in tens of datacentre regions
Growth                           about 50x over five years
Daily average CPU utilisation    66%
Peak-to-trough ratio of load     as high as 4.3
  (the paper cites about 2 for Azure Functions)
Runtimes                         PHP, Python, Erlang, Haskell, C++
Completion deadlines             from seconds to 24 hours
Users                            thousands of teams, nearly every common trigger type
```

**The paper's framing is cost, not developer experience.** In a private cloud, every idle server is Meta's money, so the design goal is high utilisation despite spiky load, without cold starts, and without overloading the services functions call.

#### The architecture

```
client
  |  submit call (function, args, criticality, start time, deadline)
  v
SUBMITTER          rate limiting via a Central Rate Limiter; batches calls;
  |                large arguments stored separately; a separate submitter
  |                pool for known spiky clients
  v
QUEUELB            routes to a DurableQ, per routing policy from the
  |                Configuration Management System
  v
DURABLEQ           sharded, highly available database of pending calls,
  |                one queue per function, ordered by start time;
  |                AT-LEAST-ONCE: a call is re-offered if not ACKed
  v
SCHEDULER          pulls due calls into per-function FuncBuffers;
  |                orders by criticality, then deadline, then quota;
  |                moves runnable calls to the RunQ
  v
WORKERLB           picks a worker within the function's locality group
  v
WORKERS            language runtime always running; many functions per process

control loops:
  Global Traffic Conductor   computes a cross-region traffic matrix: which
                             fraction of each region's DurableQs every other
                             region's schedulers should pull from
  Utilization Controller     scales opportunistic functions up or down to hold
                             worker utilisation near a target
  Locality Optimizer         assigns functions and workers to locality groups
```

**Only the DurableQ is stateful and sharded; the submitter, QueueLB, scheduler, and WorkerLB are stateless.** That is Chapter 23's discipline applied to a scheduler: durable state in one place, everything else replaceable.

#### Cold starts: approximating a universal worker

The paper's goal is a **universal worker**: any worker can run any function instantly. It gets close with four techniques:

```
1. Code is pushed ahead of time to local SSD on every server for that language,
   and the runtime is always running. No container start, no download.
2. Many functions run concurrently in one process, which a private cloud's
   trust level permits; isolation is by quotas and an information-flow model.
3. Cooperative JIT: one server profiles a new code version and shares the
   profile, so others can compile it ahead of time.
4. Locality groups: each worker only runs a subset of functions, so its JIT
   code cache and memory hold what it actually needs. The Locality Optimizer
   moves functions and workers between groups as load changes.
```

**Locality groups are the interesting compromise.** A truly universal worker would need every function's compiled code and data in memory, which does not fit. Pure per-function workers bring cold starts back. Partitioning into groups gives each worker a small, stable working set while keeping enough workers per group that any one of them can take the call.

#### Load: time-shifting, quotas, and cross-region dispatch

**XFaaS is deliberately provisioned below peak demand.** It survives peaks by not running everything at once:

- **Each function has a criticality and a deadline.** When capacity runs short, delay-tolerant functions are deferred to off-peak hours; if that is not enough, low-criticality functions are deferred too.
- **Quotas are in CPU cycles per second**, converted to a requests-per-second limit using the function's average cost, enforced globally through the Central Rate Limiter.
- **Opportunistic quota** lets a team run work with a 24-hour execution target at a rate scaled by current utilisation, down to zero when workers are busy. The Utilization Controller sets the scale factor.
- **Callers can schedule a future start time,** spreading predictable load.
- **The Global Traffic Conductor shifts load between regions,** because capacity is unevenly distributed across Meta's regions.

```java
public class XfaasStyleScheduler {

    public enum Criticality { HIGH, MEDIUM, LOW }          // ordinal order = priority

    public record Call(String function, Criticality criticality, Instant deadline,
                       boolean opportunistic) {}

    // FuncBuffer semantics: highest criticality first, then earliest deadline.
    private final PriorityQueue<Call> buffer = new PriorityQueue<>(
            Comparator.comparing(Call::criticality).thenComparing(Call::deadline));

    private final GlobalRateLimiter rateLimiter;            // quota as RPS, global
    private final UtilizationFactor utilization;            // 0.0 .. n, from the controller

    public void offer(Call c) { buffer.add(c); }

    /** Move calls to the run queue while capacity allows. */
    public List<Call> drain(int freeSlots) {
        List<Call> runnable = new ArrayList<>();
        List<Call> deferred = new ArrayList<>();
        while (runnable.size() < freeSlots && !buffer.isEmpty()) {
            Call c = buffer.poll();
            double rpsScale = c.opportunistic() ? utilization.current() : 1.0;
            if (rpsScale > 0 && rateLimiter.tryAcquire(c.function(), rpsScale)) {
                runnable.add(c);
            } else {
                deferred.add(c);          // stays pending: time-shifted, not dropped
            }
        }
        buffer.addAll(deferred);
        return runnable;
    }
}
```

**This is Chapter 62's priority shedding, with one difference that changes everything: the shed work is not rejected, it is postponed.** Because calls are durable in the DurableQ, deferring them costs nothing but time, and most of Meta's function load, the paper notes, is not latency-sensitive. That is what turns a 4.3x peak-to-trough ratio into a much flatter executed load and a 66% average utilisation.

#### Protecting downstream services

The TAO incident in Section 129.1 is the paper's own motivation for this mechanism. **A platform that runs other people's code at scale can overload any service that code calls**, and no single function owner sees the aggregate.

```
1. BACK-PRESSURE + AIMD
   A downstream service throws a back-pressure exception when overloaded.
   If a function's back-pressure exceeds the threshold the downstream owner
   set, its RPS limit is multiplied by a factor (multiplicative decrease).
   While free of back-pressure, the limit grows by a constant (additive
   increase). The paper reports a threshold of 5,000 exceptions per minute
   for two of the largest downstream services, unchanged for two years.

2. CONCURRENCY LIMIT
   RPS x execution time = concurrent instances. A slow function at a modest
   rate can still hold thousands of connections open. A per-function cap is
   the safety net for downstream services that never throw back-pressure.

3. SLOW START
   Above 100 calls per one-minute window, a function's rate may grow by at
   most 20% per window, giving downstream caches and autoscalers time.
```

```java
public class DownstreamAwareRateController {

    private final double quotaRps;                 // ceiling from the function's quota
    private final double floorRps;
    private final double additiveStep;             // alpha
    private final double decreaseFactor;           // beta, e.g. 0.5
    private final long backpressureThreshold;      // per window, set by downstream owner
    private double limitRps;

    public DownstreamAwareRateController(double quotaRps, double floorRps, double additiveStep,
                                         double decreaseFactor, long backpressureThreshold) {
        this.quotaRps = quotaRps; this.floorRps = floorRps; this.additiveStep = additiveStep;
        this.decreaseFactor = decreaseFactor; this.backpressureThreshold = backpressureThreshold;
        this.limitRps = floorRps;
    }

    /** Called once per one-minute window with what happened in it. */
    public synchronized double onWindow(long backpressureExceptions, long callsInWindow) {
        double observedRps = callsInWindow / 60.0;
        if (backpressureExceptions > backpressureThreshold) {
            limitRps = Math.max(floorRps, limitRps * decreaseFactor);     // back off hard
        } else {
            double next = Math.min(quotaRps, limitRps + additiveStep);    // probe gently
            // Slow start: once a function is busy, its rate may grow
            // at most 20% above what it actually ran in the last window.
            if (callsInWindow > 100) next = Math.min(next, Math.max(limitRps, observedRps * 1.20));
            limitRps = next;
        }
        return limitRps;
    }
}
```

**AIMD is TCP's congestion control applied to function calls**, and it inherits TCP's virtue: no participant needs to know the downstream's capacity. The downstream signals distress, everyone backs off sharply, and capacity is rediscovered gradually. **The paper also describes a later incident where this mechanism slowed function execution against an overloaded cache in front of TAO**, containing a problem of the same shape as the one that had previously taken a day to resolve.

#### What is not published

The paper describes architecture, policies, and evaluation, not every parameter. The AIMD factors other than the threshold, the Global Traffic Conductor's exact optimisation, how the information-flow isolation is implemented, and current numbers after 2023 are not given. The code above reproduces the published behaviour, not Meta's implementation.

### 129.5.4 Study C: Cloudflare's PostgreSQL

#### What was published

Cloudflare's PostgreSQL has been described in a 2022 blog post on performance isolation, a 2020 incident post-mortem, an open-sourcing announcement for its PgBouncer fork, a HAProxyConf 2022 talk, and a QCon San Francisco 2023 talk summarised by InfoQ in 2024. From those:

```
DEPLOYMENT
  Bare metal, not containerised, not a managed service.
  Backs control-plane and configuration data for products such as the
    DNS resolver, firewall, and DDoS protection (OLTP workloads).
  Over 50 TB across clusters; the busiest cluster peaks above
    55 million row operations per second (QCon 2023).
  About 5% of commodity servers faulty at any given time.

HIGH AVAILABILITY
  Stolon cluster manager (keepers, sentinels, proxies) with etcd for
    leader election and configuration (Raft).
  Within a data centre: a primary, a synchronous replica, and several
    asynchronous replicas.
  Multi-region: began active-standby (primary region Portland, standby
    Luxembourg); expanded in a hub-and-spoke model with streaming replication.
  Replication lag objective: 60 seconds.

CONNECTIONS AND ROUTING
  Clients -> PgBouncer (pooling, per-tenant limits) -> HAProxy (layer 4,
    primary and replicas) -> PostgreSQL.
  Multiple single-threaded PgBouncer processes share a port with SO_REUSEPORT.

RESYNCHRONISATION
  pg_rewind patched to copy only what changed since the divergence point:
    data transfer cut to about 5% of 1.5 TB, replica rebuild from over
    two hours to about five minutes.
```

**Not published:** the current number of clusters and nodes, the exact Stolon configuration, tenant counts, and how the multi-region topology looks today. Secondary write-ups quote cluster counts that do not appear in Cloudflare's own posts, so they are not repeated here.

#### Multi-tenancy and the noisy neighbour

Each backend service is a tenant of a shared cluster. **Tenants contend for CPU, memory, disk I/O, server connections, and locks**, and Cloudflare's 2022 post describes two recurring problems: bursts of transactions from one tenant starving the others of throughput, and long or expensive queries, such as table scans for ETL or long-held locks, raising everyone's latency and occupying connections in PgBouncer.

**The earlier remedy was manual:** find the tenant in `pg_stat_activity`, then `ALTER USER ... WITH CONNECTION LIMIT`. It was slow during incidents, and a new limit did not terminate the tenant's existing connections.

**The fork of PgBouncer added per-user and per-pool limits that can be changed at runtime and that throttle and kill existing connections**, contributed upstream. The shape of the configuration:

```ini
; Illustrative PgBouncer configuration in the style Cloudflare describes:
; pooling in front of HAProxy, per-tenant limits, multiple processes on one port.
[databases]
dns_records = host=127.0.0.1 port=5433 dbname=dns_records pool_size=80
firewall    = host=127.0.0.1 port=5433 dbname=firewall    pool_size=60

[users]
; A batch tenant that once starved everyone gets a small, hard ceiling.
etl_reporting = max_user_connections=10 pool_mode=transaction

[pgbouncer]
listen_port        = 6432
pool_mode          = transaction
max_client_conn    = 20000
default_pool_size  = 40
so_reuseport       = 1          ; several single-threaded processes, one port
server_idle_timeout = 60
```

**Static limits are a guess, and the post proposes adaptive ones** as future work: an adaptation of the TCP Vegas congestion avoidance algorithm that gives each tenant a small pool, grows it while transaction round-trip time stays stable, and shrinks it as latency rises, so throttling starts before latency degrades. The post notes the risk that one misbehaving tenant could cause all tenants to be throttled, so it would only apply to tenants whose CPU use correlates with latency. Netflix's open-source concurrency-limits library uses the same family of algorithm for service calls.

```java
/** A Vegas-style concurrency limit per tenant: illustration of the proposed approach. */
public class VegasTenantLimiter {

    private final int minLimit = 2, maxLimit = 200;
    private final int alpha = 3, beta = 6;           // queue-size thresholds
    private volatile int limit = 4;
    private volatile double minRttMs = Double.MAX_VALUE;

    /** Called with each completed transaction's round-trip time. */
    public synchronized void onSample(double rttMs) {
        minRttMs = Math.min(minRttMs, rttMs);
        // Estimated requests queued in the database on this tenant's behalf:
        // if RTT is above the uncongested minimum, the excess is queueing.
        double queued = limit * (1.0 - minRttMs / rttMs);
        if (queued < alpha)      limit = Math.min(maxLimit, limit + 1);  // room to grow
        else if (queued > beta)  limit = Math.max(minLimit, limit - 1);  // back off
    }

    public int currentLimit() { return limit; }
}
```

**The deeper point is that a database connection limit is Chapter 62's concurrency limit**, and it protects the resource that actually exhausts. A tenant's request rate can be modest while its slow queries hold every connection; limiting concurrency per tenant addresses that directly.

#### The 2020 incident, and what HA did to it

Cloudflare's post-mortem, "A Byzantine failure in the real world", walks through Section 129.1's incident:

```
14:43  a switch in one rack partially fails: some protocols up, data plane
       not forwarding everything. It recovers six minutes later.
14:44  one etcd node can reach some peers but not the leader reliably.
       Elections tie repeatedly; no leader; etcd is effectively read-only.
14:45  the cluster manager cannot confirm the primary's health and
       promotes a synchronous replica. No data loss.
       A defect then requires every replica to be rebuilt.
       The authentication database's primary loses the replica that
       carried its read load, and overloads.
...    load shedding (certificate pushes, email), read traffic moved to
       the secondary data centre; API success as low as 75%,
       dashboard up to 80x slower.
21:20  first rebuilt replica online; recovery follows.
```

**The lessons Cloudflare drew are the useful part.** Every system had redundancy, and none failed completely: each entered a degraded state that its designers had not modelled. For at least one database, automatic promotion was judged a cure worse than the disease, and the promotion trigger was made less hasty. Rebuilding replicas after promotion was a known gap being fixed. And the post notes that a simple consensus protocol with a rare known failure mode can be safer than a complex one that is hard to implement correctly. **The patched pg_rewind described in the 2023 talk is exactly the fix for the slowest step in this timeline**: resynchronising replicas in minutes rather than hours.

Cloudflare later published a post-mortem on a November 2023 control-plane and analytics outage after a power failure at one of its Portland-area data centres, describing services that had not been fully set up to fail over to its other facilities and the programme of work that followed. **Both incidents make the same point from different directions: high availability is a property you test under realistic partial failure, not one you configure.**

### 129.5.5 What the three studies share

| Theme | ChatGPT | XFaaS | Cloudflare |
|---|---|---|---|
| Protect the layer below | Token limits, query blocking, cache leases | AIMD back-pressure, concurrency caps, slow start | Per-tenant pool limits, proposed Vegas limits |
| Defer what can wait | Batch API with a 24-hour window | Time-shifting to off-peak, opportunistic quota | Rate-limited backfills, ETL tenants throttled |
| One writer lasts longer than expected | Single PostgreSQL primary, about 50 replicas | DurableQ is the only sharded state | Single primary per cluster, sync replica |
| Control planes are hidden dependencies | Kubernetes API and DNS (Dec 2024) | Central Rate Limiter, Configuration Management | etcd and the cluster manager (2020) |
| Degraded beats binary | Serve from replicas when the primary struggles | Defer rather than fail | Shed features, move reads to another region |

**Deferral is the least appreciated of these.** OpenAI's Batch API and XFaaS's opportunistic quota are the same idea from opposite sides of the market: a lower price or a guaranteed allocation in exchange for a deadline of hours rather than seconds. Work that can wait flattens the peak, and the peak is what determines how much hardware you buy.

## 129.6 Architecture Diagram

**Study A: ChatGPT (published parts solid, industry assumptions marked).**

```mermaid
graph TB
    U[Clients: web, apps, API] --> GW[API and app services<br/>on Kubernetes, Azure]
    GW --> RL[Rate limits<br/>requests AND tokens per minute]
    GW --> C[(Cache layer<br/>leases on miss)]
    GW --> PB[PgBouncer per replica]
    PB --> PR[(PostgreSQL primary<br/>HA standby)]
    PB --> RR[(Nearly 50 read replicas<br/>multi-region)]
    GW --> SH[(Sharded stores<br/>e.g. Cosmos DB<br/>write-heavy workloads)]
    GW --> RT[Inference routing<br/>prefix-hash affinity<br/>UNPUBLISHED DETAILS]
    RT --> INF[GPU inference fleet<br/>batching, KV cache<br/>UNPUBLISHED DETAILS]
    INF -->|tokens| GW
    GW -->|SSE stream| U
```

```
 clients --> API / app services (Kubernetes on Azure)  ==SSE==> clients
                |
                +-- rate limits: requests/min AND tokens/min (published)
                +-- cache layer, leased repopulation on miss (published)
                +-- PgBouncer --> PostgreSQL primary (+ HA standby)
                |             --> ~50 read replicas, multi-region (published)
                +-- sharded stores for write-heavy workloads (published)
                +-- inference routing, prefix-hash affinity (prefix caching
                |   routing published; the rest UNPUBLISHED)
                v
            GPU inference fleet: continuous batching, paged KV cache,
            prefix reuse (INDUSTRY techniques, not confirmed for OpenAI)
```

**Study B: XFaaS.**

```mermaid
graph LR
    CL[Callers] --> SUB[Submitter<br/>Central Rate Limiter]
    SUB --> QLB[QueueLB]
    QLB --> DQ[(DurableQ<br/>sharded, at-least-once)]
    DQ --> SCH[Scheduler<br/>FuncBuffer: criticality,<br/>deadline, quota]
    SCH --> RQ[RunQ]
    RQ --> WLB[WorkerLB<br/>locality groups]
    WLB --> W[Workers<br/>runtime always up,<br/>many functions per process]
    W --> DS[Downstream services<br/>e.g. TAO]
    DS -.->|back-pressure| SCH
    GTC[Global Traffic Conductor] -.->|cross-region matrix| SCH
    UC[Utilization Controller] -.->|opportunistic scale| SCH
```

```
 callers -> SUBMITTER -> QUEUELB -> DURABLEQ (the only sharded, stateful part)
                                         |  at-least-once, ordered by start time
                                         v
                                   SCHEDULER  FuncBuffers: criticality > deadline > quota
                                         |    defers delay-tolerant work (time-shift)
                                         v
                                   RUNQ -> WORKERLB -> WORKERS (locality groups)
                                                          |
                                                          v
                                              downstream services (TAO, caches)
                                                          |
                     back-pressure exceptions  <----------+
                     -> AIMD on the function's RPS limit, concurrency cap, slow start

 control loops: Global Traffic Conductor (cross-region pulls),
                Utilization Controller (opportunistic quota scale)
```

**Study C: Cloudflare PostgreSQL.**

```mermaid
graph TB
    S[Tenant services<br/>DNS, firewall, DDoS, API] --> PGB[PgBouncer fork<br/>per-user and per-pool limits<br/>SO_REUSEPORT processes]
    PGB --> HA[HAProxy<br/>layer 4]
    HA --> P[(Primary)]
    HA --> SR[(Synchronous replica)]
    HA --> AR[(Async replicas)]
    P --> SR
    P --> AR
    ST[Stolon keepers, sentinels, proxies] -.-> P
    ET[(etcd<br/>Raft: leader election)] -.-> ST
    P ==>|streaming replication| R2[(Standby region)]
```

```
 tenant services
       |
   PGBOUNCER (Cloudflare fork): pooling, per-user / per-pool limits,
       |                        runtime changes, kills existing connections
       v
   HAPROXY (layer 4): primary for writes, replicas for reads
       |
   +---------+------------------+------------------+
   | PRIMARY | SYNC REPLICA     | ASYNC REPLICAS   |   one data centre
   +---------+------------------+------------------+
       |  managed by STOLON, leader election in ETCD (Raft)
       |
       ===> streaming replication ===> standby region(s), hub and spoke

  2020: partial switch failure -> etcd cannot elect -> promotion -> replicas
        rebuilt -> auth primary overloaded. Fix: patched pg_rewind,
        less hasty promotion, model DEGRADED states, not just failures.
```

## 129.7 Request Flow

**A ChatGPT-style message** (published behaviour plus industry assumptions for inference):

```mermaid
sequenceDiagram
    participant C as Client
    participant A as App service
    participant L as Token limiter
    participant D as PostgreSQL via PgBouncer
    participant R as Inference router
    participant G as GPU replica

    C->>A: POST message (stream)
    A->>L: reserve prompt + max output tokens
    L-->>A: allowed
    A->>D: append user message (primary)
    A->>R: route by prefix hash
    R->>G: request, joins the running batch
    G->>G: prefill (reuse cached prefix KV if present)
    loop each decode step
        G-->>A: token
        A-->>C: SSE delta
    end
    A->>D: append assistant message
    A->>L: refund unused reserved tokens
    A-->>C: SSE done
```

**An XFaaS function call under back-pressure:**

```mermaid
sequenceDiagram
    participant Caller
    participant Sub as Submitter
    participant Q as DurableQ
    participant S as Scheduler
    participant W as Worker
    participant T as Downstream (TAO)

    Caller->>Sub: call f(args), criticality LOW, deadline 24 h
    Sub->>Q: persist (at-least-once)
    S->>Q: pull due calls
    S->>S: FuncBuffer: criticality, deadline, quota
    S->>W: dispatch via RunQ and WorkerLB
    W->>T: query
    T-->>W: back-pressure exception
    W-->>S: report back-pressure
    S->>S: exceptions above threshold: RPS limit x beta
    Note over S,Q: remaining calls for f wait in DurableQ: deferred, not dropped
    S->>Q: ACK completed calls only
```

**A Cloudflare tenant query, and throttling a noisy neighbour:**

```mermaid
sequenceDiagram
    participant T as Tenant service
    participant B as PgBouncer
    participant H as HAProxy
    participant P as Primary
    participant O as Operator or automation

    T->>B: BEGIN; UPDATE ...; COMMIT
    B->>H: server connection from tenant's pool
    H->>P: forward
    P-->>T: committed (sync replica acknowledged)
    Note over T,P: ETL tenant starts long scans, latency rises for all
    O->>B: lower etl_reporting pool size at runtime
    B->>B: throttle and close excess ETL connections
    Note over B,P: other tenants' latency recovers
```

1. **Every request is charged in the unit of cost that matters:** tokens, CPU quota, or database connections.
2. **Durable queues turn overload into delay** instead of failure.
3. **Back-pressure flows upstream** and the platform, not the function author, responds to it.
4. **Limits can be changed at runtime** and take effect on existing work, which is what makes them useful during an incident.

## 129.8 Internal Components

| Study | Component | Role | Failure mode | Guard |
|---|---|---|---|---|
| A | Token limiter | Charge by tokens, not requests | Request counts let long prompts dominate | Reserve worst case, refund unused |
| A | Inference router | Place requests on GPU replicas | Prefix cache misses; hot replicas | Prefix-hash affinity with bounded loads |
| A | GPU replica | Batch prefill and decode | KV cache exhaustion | Continuous batching, paged KV, admission control |
| A | Cache with leases | Absorb reads | Hit-rate collapse stampedes the database | One repopulator per key |
| A | PostgreSQL primary | All writes | Write storms during launches | New workloads to sharded stores; rate-limited backfills |
| A | Telemetry agents | Observe clusters | Load scales with cluster size; overloads control plane | Phased rollout, load-tested at production scale |
| B | Submitter | Admit calls | Spiky clients | Central Rate Limiter, separate spiky pool |
| B | DurableQ | Persist pending calls | Loss or duplicates | Sharded HA database, at-least-once with ACK |
| B | Scheduler | Order and pace execution | Everything runs at peak | Criticality, deadlines, quotas, time-shifting |
| B | Locality groups | Warm workers | Cold starts or memory blow-up | Function subsets per worker group |
| B | Back-pressure control | Protect downstreams | Functions overload TAO | AIMD, concurrency caps, slow start |
| C | PgBouncer fork | Pool and isolate tenants | Noisy neighbour, connection exhaustion | Per-user and per-pool limits at runtime |
| C | HAProxy | Route to primary or replicas | Writes to a non-primary | Primary-aware routing from the cluster manager |
| C | Stolon and etcd | Election and failover | Partial network failure, no leader | Tested degraded modes; less hasty promotion |
| C | pg_rewind (patched) | Resynchronise replicas | Hours to rebuild after failover | Copy only changes since divergence |

## 129.9 Production Example

**This chapter is itself three production examples,** so this section places them among comparable published work.

**Figma's databases team** published in 2024 how it scaled PostgreSQL, first by vertical scaling and moving tables onto separate databases, then by building horizontal sharding on top of PostgreSQL when single-primary growth ran out. Read alongside OpenAI's post, it shows the two ends of the same road: OpenAI keeps one primary and moves new write-heavy workloads to other systems by policy; Figma shards PostgreSQL itself.

**AWS Lambda's Firecracker** (NSDI 2020) is the public-cloud counterpart to XFaaS. Lambda must isolate mutually untrusting customers, so it runs each function in a lightweight virtual machine and invests heavily in making those start quickly. XFaaS, inside one company's trust boundary, runs many functions in one process instead. **The difference in trust model explains most of the difference in design.**

**vLLM and Hugging Face Text Generation Inference** are open-source serving engines that implement continuous batching, paged KV caches, and prefix caching. They are the most accessible way to see Study A's industry techniques in working code, and their documentation and benchmarks are the basis for most public reasoning about LLM serving cost.

**Netflix's concurrency-limits library** implements Vegas-style and gradient-based adaptive concurrency limits for service calls, the same idea Cloudflare proposed for database tenants, and its accompanying blog posts explain why adaptive limits outperform static ones under changing latency.

## 129.10 Advantages

- **Batching GPU work** multiplies throughput for nearly the same per-step cost.
- **A single PostgreSQL primary with many replicas** keeps strong consistency for writes and simple operations for longer than intuition suggests.
- **Time-shifting** lets XFaaS run at high utilisation without failing at peak.
- **AIMD back-pressure** protects downstream services without knowing their capacity.
- **Universal-worker approximations** remove cold starts in a trusted environment.
- **Per-tenant concurrency limits** contain noisy neighbours at the resource that exhausts.
- **Automated HA with synchronous replicas** fails over without data loss.

## 129.11 Limitations

- **Much of ChatGPT's serving stack is unpublished,** so designs inspired by it rest on industry techniques, not confirmed practice.
- **A single primary eventually limits writes,** which is why OpenAI forbids new tables on it.
- **Time-shifting only works for delay-tolerant work,** and depends on teams labelling it honestly.
- **Running many functions per process** depends on a level of trust only a private cloud has.
- **AIMD reacts after distress,** so the first overload still happens.
- **Static tenant limits are guesses;** adaptive ones risk throttling everyone for one tenant's behaviour.
- **Automated failover can deepen partial failures,** as Cloudflare's 2020 incident showed.
- **Control planes remain hidden single points of failure** in all three.

## 129.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Larger GPU batches | Lower cost per token | Higher per-token latency; KV memory pressure | GPUs idle most of each step |
| Prefix-affinity routing | KV cache reuse | Uneven load without bounds | Every request pays full prefill |
| Single primary, many replicas | Simple, strongly consistent writes | Write ceiling; replica lag | Sharding complexity from day one |
| Policy: no new tables on the primary | Protects the scarcest resource | New features need other stores | Write load grows until it breaks |
| Provision below peak plus time-shifting | High utilisation, lower hardware cost | Deferred work runs hours later | Pay for peak capacity all day |
| Many functions per process | No cold starts, less memory | Weaker isolation | Cold starts and per-function overhead |
| AIMD back-pressure | Protects unknown-capacity downstreams | Oscillation; reacts after distress | Platform overloads its dependencies |
| Per-tenant pool limits | Noisy neighbours contained | Tenants throttled during legitimate bursts | One tenant's ETL slows everyone |
| Automatic promotion | Fast recovery from clean failures | Can amplify partial failures | Slow manual recovery from clean failures |

The trade at the centre of all three: **each system spends complexity on protecting a scarce resource from its own success**: GPU memory from too many conversations, Meta's fleet and downstream services from too many functions, and a PostgreSQL primary from too many tenants. The incidents in Section 129.1 are what happened where that protection was missing or misbehaved.

## 129.13 Common Mistakes

- **Rate limiting LLM traffic by request count** when cost varies by tokens.
- **Assuming LLM requests are stateless,** ignoring KV cache residency and prefix reuse.
- **Running GPUs at batch size one** and concluding that serving is unaffordable.
- **Sharding PostgreSQL before exhausting read replicas, query discipline, and workload isolation.**
- **Letting new features add write-heavy tables** to the one primary that cannot scale writes.
- **Schema changes without a lock timeout,** stalling every query behind a waiting `ALTER`.
- **Caches without stampede protection,** so a hit-rate drop becomes a database outage.
- **Treating telemetry and control-plane agents as harmless,** and rolling them out everywhere at once.
- **Testing at staging scale** for load that scales with cluster size.
- **Serverless platforms that run every call as soon as it arrives,** buying hardware for the peak.
- **No downstream protection** in a platform that runs other teams' code.
- **Static, manual tenant limits** that cannot be applied fast during an incident.
- **Trusting automatic failover** without testing partial and degraded failures.
- **Repeating unverified figures** about other companies' systems as fact.

## 129.14 Interview Questions

1. Why is batching central to LLM serving cost? What limits batch size?
2. How would you rate-limit an LLM API fairly? Why not by requests?
3. What is prefix caching, and how should requests be routed to benefit from it?
4. How far can a single PostgreSQL primary scale, and what disciplines extend it?
5. How do you prevent a cache hit-rate collapse from taking down the database?
6. How does XFaaS achieve high utilisation with spiky load?
7. How would you stop a serverless platform from overloading the services its functions call?
8. Why can XFaaS run many functions in one process when public clouds cannot?
9. How do you isolate tenants sharing one PostgreSQL cluster?
10. How can automatic failover make an incident worse?
11. A monitoring agent took down production. How, and how do you prevent it?
12. What do deferral mechanisms such as batch APIs and time-shifting buy you?

## 129.15 Production Best Practices

- **Charge and limit in the unit of real cost:** tokens, CPU quota, or connections.
- **Batch GPU work continuously** and manage KV cache memory as the limiting resource.
- **Route for cache affinity with bounded load.**
- **Offload reads to replicas, keep writes disciplined,** and send new write-heavy workloads elsewhere by policy.
- **Protect caches with leases** so only one reader repopulates a missing key.
- **Set lock timeouts on schema changes** and build indexes concurrently.
- **Kill idle transactions** so vacuum can do its work.
- **Make overload durable delay, not failure,** wherever work can wait.
- **Give every call a criticality and a deadline,** and enforce them in the scheduler.
- **Let downstream services push back,** and respond with AIMD, concurrency caps, and slow start.
- **Apply per-tenant concurrency limits** that can change at runtime and affect existing connections.
- **Roll out control-plane and telemetry changes in phases,** load-tested at production cluster sizes.
- **Test degraded and partial failures,** not only clean crashes, and tune automatic remediation accordingly.
- **Cite what is published, and label what is assumed.**

## 129.16 Summary

Three published incidents open this chapter, and none was caused by the component that usually gets the attention. ChatGPT went down for over four hours because a telemetry service overloaded Kubernetes API servers that service discovery quietly depended on. A Meta serverless function overloaded the TAO graph database at peak, and the cascade took a day to resolve. A six-minute partial switch failure at Cloudflare stalled etcd's leader election, triggered a PostgreSQL promotion that forced replica rebuilds, and overloaded an authentication primary for more than six hours. **In each case a control mechanism, or the absence of one, turned pressure into failure.**

**ChatGPT's published architecture is mostly its data layer and its API contract.** OpenAI runs its core data on a single Azure PostgreSQL primary with nearly fifty read replicas, protected by PgBouncer, cache leases, rate limits at every layer, a ban on new tables, five-second schema-change timeouts, and the migration of write-heavy workloads to sharded systems. Its API documents streaming over server-sent events, limits in tokens as well as requests, a 24-hour Batch API, and prompt caching routed by prefix hash. Its model serving internals are unpublished; the industry techniques that address the same problem, continuous batching, paged KV caches, prefix reuse, speculative decoding, and disaggregated prefill, all follow from one calculation: a decode step costs about the same for one sequence as for sixty-four, so batching is the economics, and KV cache memory is the limit.

**Meta's XFaaS is published in full** and runs trillions of calls a day on more than a hundred thousand servers at a 66% average CPU utilisation, despite a peak-to-trough ratio as high as 4.3. It gets there by provisioning below peak and deferring delay-tolerant and low-criticality work, by approximating a universal worker with pre-deployed code, shared JIT profiles, many functions per process, and locality groups, and by moving load between regions. After functions overloaded TAO, it added AIMD back-pressure, concurrency limits, and slow start, so the platform rather than each function owner protects downstream services.

**Cloudflare's PostgreSQL** runs on bare metal with Stolon and etcd managing failover across a primary, a synchronous replica, and asynchronous replicas, behind PgBouncer and HAProxy. Its fork of PgBouncer added per-tenant limits that can be changed at runtime and terminate existing connections, with an adaptive, Vegas-style limit proposed next. Its 2020 post-mortem is a lesson in degraded states: every component was redundant, none failed outright, and automatic promotion deepened the incident, which led to less hasty promotion and a patched pg_rewind that rebuilds replicas in minutes rather than hours. **Across all three, the durable lessons are the same: limit in the unit of real cost, let work that can wait wait, let lower layers push back, and test the system in the partial failures it will actually meet.**

## 129.17 Quick Revision Notes

- **Section 129.1's three incidents were control-plane or protection failures,** not core component failures.
- **LLM serving:** prefill (compute-bound) and decode (memory-bound). **Batching is the economics; KV cache limits the batch.**
- **KV per token** = 2 x layers x KV heads x head dim x bytes. About 320 KB for a Llama 2 70B shape.
- **Published OpenAI API facts:** SSE streaming, RPM and TPM limits, 24-hour Batch API, prompt caching routed by prefix hash.
- **OpenAI PostgreSQL:** one primary, nearly 50 replicas, PgBouncer, no new tables, 5-second schema timeouts, cache leases, workload isolation, sharded stores for write-heavy data.
- **XFaaS:** trillions of calls per day, 100,000+ servers, **66% CPU utilisation, 4.3x peak-to-trough.**
- **XFaaS pipeline:** Submitter, QueueLB, DurableQ (only stateful part), Scheduler, RunQ, WorkerLB, Workers.
- **Time-shifting:** criticality plus deadline; defer, do not drop. Opportunistic quota scales with utilisation.
- **Downstream protection:** AIMD on RPS from back-pressure, concurrency cap, slow start (20% per minute above 100 calls).
- **Universal worker approximation:** pre-pushed code, always-on runtime, cooperative JIT, locality groups.
- **Cloudflare:** bare metal, Stolon plus etcd, primary plus sync plus async replicas, PgBouncer then HAProxy.
- **PgBouncer fork:** per-user and per-pool limits at runtime that kill existing connections. **Vegas-style adaptive limits proposed.**
- **2020 incident:** partial switch failure, etcd no leader, promotion, replica rebuilds; 75% API success, 80x slower dashboard, 6 h 33 min.
- **Deferral (Batch API, time-shifting) flattens the peak that sets hardware cost.**

## 129.18 Mini Quiz

1. Why does a larger batch lower the cost per token in LLM decoding, and what stops you increasing it forever?
2. Why does OpenAI forbid new tables on its main PostgreSQL deployment?
3. How does a cache lease prevent a database overload when the hit rate collapses?
4. XFaaS is provisioned below its peak demand. Why does it not fail at peak?
5. Why is AIMD a good fit for protecting downstream services from functions?
6. Why did automatic promotion make Cloudflare's 2020 incident worse rather than better?
7. Why did a telemetry rollout pass staging and fail in production?

**Answers**

1. Because decoding is limited by memory bandwidth: each step must read every model weight from GPU memory, and that cost is nearly the same whether the step produces one token for one conversation or one token each for sixty-four. In the chapter's example, a step takes about five milliseconds either way, so going from one sequence to sixty-four multiplies tokens per second by roughly sixty-four for the same hardware. The limit is the KV cache: each sequence in the batch keeps keys and values for all its previous tokens on the GPU, about 1.3 GB for a 4,000-token conversation in the example, so the memory left after the weights bounds how many sequences fit. Larger batches also raise per-token latency once the step becomes compute-bound, which is a user-experience cost.

2. Because the single primary's write capacity is the scarcest resource in the deployment and cannot be scaled out. Read load can be moved to replicas, nearly fifty of them, but every write still goes to one machine, and PostgreSQL's MVCC design makes writes relatively expensive through row copying, index maintenance, and vacuum. Each new table is a new source of writes that would compete with existing critical traffic, so the policy sends new workloads to sharded systems by default. It is a way of keeping the primary's load growing only from existing features, which buys time without the large cost of sharding the existing data.

3. When many requests miss the same key at once, a naive cache lets every one of them query the database, so a sudden drop in hit rate becomes a sudden multiplication of database load, which is the overload pattern OpenAI's post describes. With a lease, the first request to miss acquires a short-lived lock for that key and is the only one to query the database and repopulate the cache. The others wait briefly and read the repopulated value. The database sees one query per missing key rather than one per request, and if the leader fails, the lease expires and another request takes over.

4. Because it does not try to run every call when it arrives. Calls are durable in the DurableQ, and each has a criticality and a deadline that can be as long as 24 hours. When capacity runs short, the scheduler defers delay-tolerant calls to off-peak hours and, if needed, low-criticality ones, while opportunistic quota is scaled down toward zero. It also shifts load across regions and lets callers schedule future start times. The executed load is therefore much flatter than the received load, so hardware sized for the executed curve suffices, which is how the platform reaches a 66% average utilisation with a peak-to-trough ratio of up to 4.3.

5. Because the platform cannot know each downstream service's capacity, which also changes with time of day, cache state, and other traffic. AIMD needs only a distress signal: when back-pressure exceptions exceed the threshold the downstream owner chose, the function's rate limit is cut multiplicatively, which relieves the service quickly, and when there is no distress the limit grows additively, which probes for capacity slowly. It is the same reason TCP's congestion control works without knowing link capacities. Combined with a concurrency cap for services that never signal back-pressure and slow start for services that need warm-up time, it turns the platform from an amplifier of overload into a regulator.

6. Because the failure was partial, not total. The primary was not actually down; the cluster manager could not confirm its health because etcd had lost its leader during a brief, partial network failure. Promotion succeeded without data loss, but a defect meant every replica then had to be rebuilt, which took hours, and the authentication database's primary lost the replica that normally carried its read load and overloaded. A system tuned to recover quickly from clean failures took a drastic, slow-to-reverse action in response to a six-minute degradation. Cloudflare's conclusion was that for at least one database the cure was worse than the disease, and that promotion should not be triggered so quickly.

7. Because the load it generated scaled with the size of the cluster it ran in. In a small staging cluster, every node making expensive Kubernetes API requests was harmless; in large production clusters, the same per-node behaviour multiplied across a very large number of nodes overwhelmed the API servers. DNS caching then hid the problem for a while, so the rollout proceeded further before the failure became visible. The general lesson is that any agent deployed to every node is load on whatever it talks to, proportional to fleet size, so it must be load-tested at production scale and rolled out in phases with monitoring of the control plane itself.

## 129.19 Hands-on Exercise

**Part 1: measure batching.** Run an open model with vLLM on a single GPU. Measure tokens per second at batch sizes 1, 8, 32, and 64, and plot cost per token. Then raise context length until requests are rejected and relate it to the KV cache formula.

**Part 2: prefix affinity.** Put three vLLM replicas behind the `PrefixAffinityRouter`, send traffic sharing a long system prompt, and measure time to first token with random routing and with affinity routing.

**Part 3: token-based limits.** Implement the streaming controller with a token bucket charged in tokens. Show a client sending few, very long prompts being limited correctly while a request-count limiter would have let it through.

**Part 4: cache stampede.** Put a cache in front of PostgreSQL, flush it under load, and measure database queries per second with and without `LeasedCache`.

**Part 5: lock queues.** Start a long transaction, then run an `ALTER TABLE` without a lock timeout and watch new queries queue behind it. Repeat with `lock_timeout = '5s'`.

**Part 6: time-shifting.** Build a scheduler with criticality and deadlines over a durable queue. Feed it a load with a 4x daily peak and capacity at 50% of peak. Measure how many calls miss their deadlines with and without deferral.

**Part 7: AIMD back-pressure.** Implement `DownstreamAwareRateController` against a downstream service whose capacity drops halfway through the test. Compare error rates against a fixed rate limit.

**Part 8: noisy neighbour.** Run two tenants through PgBouncer against one PostgreSQL instance; let one run large scans. Measure the other's latency, then apply a per-user connection limit at runtime and measure again. Finally, implement `VegasTenantLimiter` in front of the pool and compare.

## 129.20 Further Reading

- OpenAI, "Scaling PostgreSQL to power 800 million ChatGPT users", Bohan Zhang, January 2026.
- OpenAI status page write-up of the 11 December 2024 incident, and OpenAI's March 2023 post on the ChatGPT outage and Redis client bug.
- OpenAI, "Scaling Kubernetes to 7,500 nodes", 2021; OpenAI API documentation on streaming, rate limits, the Batch API, and prompt caching.
- *Orca: A Distributed Serving System for Transformer-Based Generative Models*, OSDI 2022.
- *Efficient Memory Management for Large Language Model Serving with PagedAttention*, Kwon et al., SOSP 2023 (vLLM).
- *Fast Inference from Transformers via Speculative Decoding*, Leviathan, Kalman, and Matias, ICML 2023.
- *DistServe*, OSDI 2024, and *Splitwise*, ISCA 2024, on disaggregating prefill and decode.
- *XFaaS: Hyperscale and Low Cost Serverless Functions at Meta*, Sahraei et al., SOSP 2023.
- *TAO: Facebook's Distributed Data Store for the Social Graph*, USENIX ATC 2013, for the downstream service in Study B.
- *Firecracker: Lightweight Virtualization for Serverless Applications*, Agache et al., NSDI 2020.
- Cloudflare blog, "Performance isolation in a multi-tenant database environment", 2022, and "Open sourcing our fork of PgBouncer".
- Cloudflare blog, "A Byzantine failure in the real world", 2020, and its November 2023 control plane and analytics outage post-mortem.
- InfoQ's 2024 article by Vignesh Ravichandran and Justin Kwan on Cloudflare's distributed PostgreSQL, based on their QCon San Francisco 2023 talk.
- Figma engineering blog on horizontally sharding PostgreSQL, 2024; Netflix's concurrency-limits library and blog posts.
- Chapter 8 of this book for admission control, Chapter 34 for cache stampedes, Chapter 44 for leader-follower replication, Chapter 47 for read replicas, Chapter 48 for failover, Chapter 51 for consensus-based leader election, Chapter 62 for cost-based and concurrency limits, Chapter 64 for observability, and Chapter 74 for server-sent events.

---

**Next chapter: Chapter 130, Data Layer Comparisons.** Part 6 begins: the consolidated decision tables for the data layer, SQL against NoSQL, Redis against Memcached, strong against eventual consistency, and leader-follower against leaderless replication, each distilled from the chapters where the comparison was first made.
