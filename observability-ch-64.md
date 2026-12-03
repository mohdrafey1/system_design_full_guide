# Chapter 64: Observability

## 64.1 Problem Statement

At 19:40 on a Friday, p99 latency on the tracking platform's public tracking API rises from 180 milliseconds to 4.2 seconds. Nobody inside the company notices.

**The dashboard shows average latency, and the average barely moves.** It goes from 95 to 210 milliseconds, because 97 percent of requests are still fast. The slow 3 percent belong almost entirely to the largest retail customer, whose shoppers are refreshing tracking pages on the busiest night of the quarter.

**The alerts that exist are muted.** There are 140 CPU and memory alerts a week, almost none of which correspond to a user-visible problem, so the on-call engineer has filtered them into a folder. One of them did fire at 19:44. Nobody read it.

**Detection takes 47 minutes,** and it comes from the customer's support team, by phone.

Diagnosis takes three more hours, and every tool fails in a different way:

**The logs are unstructured text, 2.1 TB a day, with no request id.** Finding the slow requests means grepping six services' logs for timestamps and guessing which lines belong together.

**A metric had been added that week with the tracking code as a label.** Each of the 40 million active tracking codes created new time series. During the incident, a burst of lookups pushes the metrics server past its memory limit, it is OOM-killed and restarts in a loop, **and the metrics go dark in the middle of the incident they were supposed to explain.**

**When a cause is finally found,** a connection pool to a read replica that became saturated after a replica was removed for maintenance, it turns out the pool's wait time was never measured. The data that would have pointed straight at it in two minutes did not exist.

**Observability is not a set of dashboards. It is the ability to ask a new question about production and get an answer before the incident is over, and every part of that ability (what you record, how you aggregate it, what it costs, and what wakes someone up) has to be designed.**

## 64.2 Why This Problem Exists

**Production is the only environment that matters, and you cannot attach a debugger to it.** Everything you will ever know about a past request is what the system chose to record while serving it.

**Averages hide the users who are suffering.** Latency distributions are long-tailed (Chapter 7), and the mean is dominated by the fast majority. The people having a bad time live in the p99 and beyond, which an average cannot show.

**Every signal has a cost that grows with detail.** Recording every request in full is the most useful option and the most expensive. Aggregating into counters is cheap and loses the individual request. Every observability design is a decision about where on that line each question sits.

**Cardinality multiplies.** A metric's cost is the number of distinct label combinations, which is a product, not a sum. One unbounded label turns a cheap metric into an unbounded one.

**Alerts are written once and fire forever.** An alert on a cause ("CPU above 80 percent") fires whenever the cause occurs, whether or not users are affected, so noisy alerts accumulate until people stop reading any of them.

**And distributed systems scatter evidence.** One user request touches six services, and without a shared identifier its story is spread across six log streams with no way to reassemble it (Chapter 26).

## 64.3 Real World Analogy

A hospital patient.

**Metrics are the bedside monitor:** heart rate, blood pressure, oxygen saturation, sampled continuously, cheap to record, shown as numbers and trends. They tell you something is wrong quickly. They do not tell you why.

**Logs are the nurse's notes:** discrete events with detail. "14:20, patient reports chest pain, administered medication X." Rich, specific, and expensive to write and read, so only the significant events go in.

**Traces are the patient's journey through the hospital:** admitted at A&E, sent to radiology, waited two hours for a scan, then to cardiology. Each department may have done its job quickly, and the journey still took six hours because of the waits between them.

**The SLO is the hospital's promise:** "95 percent of A&E patients seen within four hours." It is defined from the patient's point of view, not the staff's.

**A good alert is the monitor's alarm when oxygen saturation drops,** a symptom that matters to the patient. A bad alert is an alarm every time a nurse is busy. **After a week of the second kind, nobody responds to either.**

**And cardinality** is a monitor that records a separate graph for every visitor who enters the room. The data is technically more detailed, and the monitor runs out of memory in an afternoon.

## 64.4 Simple Explanation

**Observability is the ability to understand the internal state of a system from the signals it emits.** Monitoring answers questions you thought of in advance ("is error rate above 1 percent?"). Observability is having data rich enough to answer the ones you did not ("why are only this customer's requests slow, only in one region, only since 19:40?").

**Three signals, each answering a different question:**

```
METRICS   "Is something wrong, and how much?"
          numbers aggregated over time; cheap; fixed dimensions
          alerting, dashboards, trends, SLOs

LOGS      "What exactly happened in this event?"
          one record per event, rich detail; expensive at volume
          debugging specific failures, audit

TRACES    "Where did the time go in this request, across services?"
          one tree of timed spans per request; sampled
          latency breakdown, dependency analysis (Chapter 65)
```

**How they fit together during an incident:**

```
1. An SLO burn-rate ALERT fires           (metrics)
2. The dashboard shows which endpoint and
   which customer                         (metrics, broken down by labels)
3. An exemplar on the latency graph links
   to a slow request                      (metrics -> traces)
4. The trace shows 3.9 s waiting for a
   database connection in shipment-svc    (traces)
5. That span's trace id finds the log
   lines: "pool exhausted, 64/64 active"  (traces -> logs)
```

**The glue is a shared identifier.** A trace id in every log line and attached to latency metrics as an exemplar is what lets you move from "something is wrong" to "this is why" in minutes instead of hours.

**And the two numbers that drive everything else:**

```
SLI   a measurement of user experience
      "proportion of tracking requests that succeed in under 300 ms"

SLO   a target for the SLI over a window
      "99 percent, measured over 30 days"

Error budget = 1 - SLO = the amount of failure you can afford.
Alerts fire when the budget is being spent too fast.
```

## 64.5 Technical Deep Dive

### 64.5.1 The three signals and what each costs

| | Metrics | Logs | Traces |
|---|---|---|---|
| Unit | A number per series per interval | A record per event | A span per operation, grouped per request |
| Cost driver | **Number of series (cardinality)** | **Volume (bytes per day)** | **Spans per second x sampling rate** |
| Cost per request | Near zero (increments a counter) | Proportional to lines written | Proportional to spans, if sampled |
| Retention | Months to years, cheaply | Days to weeks | Days |
| Strength | Alerting, trends, SLOs | Exact detail of one event | Latency across service boundaries |
| Blind spot | Individual requests | Aggregates, causality across services | Unsampled requests |

**The practical division:** metrics tell you that something is wrong and roughly where, traces tell you which hop is slow, and logs tell you exactly what that hop was doing. **Alert on metrics. Investigate with traces and logs.**

A fourth signal, **continuous profiling** (sampled CPU and allocation stacks from production processes), is increasingly common and answers a question none of the three can: which code is consuming the CPU. OpenTelemetry is adding profiles as a fourth signal type for this reason.

### 64.5.2 Metrics: types, percentiles, and what to measure

**Four metric types:**

| Type | Meaning | Example | Query with |
|---|---|---|---|
| **Counter** | Only goes up (resets on restart) | Requests served, errors | `rate()`, never the raw value |
| **Gauge** | Goes up and down | Pool connections in use, queue depth | Raw value, `max`, `avg` |
| **Histogram** | Counts of observations in buckets | Request duration | `histogram_quantile()` |
| **Summary** | Quantiles computed in the client | Request duration | Raw quantile, **cannot aggregate** |

**Percentiles do not aggregate.** If one instance has p99 of 100 milliseconds and another has 900, the p99 across both is not 500, and no arithmetic on the two numbers can produce the right answer. A summary computes quantiles inside each instance and is therefore useless for a fleet-wide p99. **A histogram exports bucket counts, which do add across instances,** so the fleet-wide quantile is computed after summing:

```promql
# Fleet-wide p99 for the tracking endpoint, over 5 minutes.
# Sum the bucket RATES across instances first, then take the quantile.
histogram_quantile(
  0.99,
  sum by (le) (
    rate(http_server_requests_seconds_bucket{uri="/v1/track/{code}"}[5m])
  )
)
```

The answer is an estimate whose accuracy depends on the bucket boundaries, which is why buckets should be placed densely around the thresholds you care about. Native or exponential histograms (supported by Prometheus and OpenTelemetry) choose buckets automatically with bounded relative error and are the better default where available.

**In Spring Boot, Micrometer does this with configuration:**

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health, prometheus
  metrics:
    distribution:
      percentiles-histogram:
        http.server.requests: true          # export buckets, not client quantiles
      slo:
        http.server.requests: 100ms, 300ms, 1s   # exact buckets at the SLO thresholds
    tags:
      service: tracking-api
      region: ${REGION}
```

**And custom metrics where the framework cannot see:** the connection pool wait that Section 64.1 never measured, and the business outcomes that matter:

```java
@Component
public class TrackingLookupMetrics {

    private final Timer cacheHit;
    private final Timer cacheMiss;
    private final Counter notFound;

    public TrackingLookupMetrics(MeterRegistry registry) {
        // Bounded labels only: "source" has two values, never the tracking code.
        this.cacheHit = Timer.builder("tracking.lookup")
                .tag("source", "cache")
                .publishPercentileHistogram()
                .serviceLevelObjectives(Duration.ofMillis(50), Duration.ofMillis(300))
                .register(registry);
        this.cacheMiss = Timer.builder("tracking.lookup")
                .tag("source", "database")
                .publishPercentileHistogram()
                .serviceLevelObjectives(Duration.ofMillis(50), Duration.ofMillis(300))
                .register(registry);
        this.notFound = Counter.builder("tracking.lookup.not_found")
                .register(registry);
    }

    public <T> T recordCacheHit(Supplier<T> lookup)  { return cacheHit.record(lookup); }
    public <T> T recordCacheMiss(Supplier<T> lookup) { return cacheMiss.record(lookup); }
    public void notFound() { notFound.increment(); }
}
```

HikariCP publishes `hikaricp_connections_pending` and `hikaricp_connections_acquire_seconds` through Micrometer automatically when both are on the classpath. **Section 64.1's root cause was one graph away, and nobody had put it on a dashboard.** Chapter 7 identified time in queue and pool wait as the two largest unmeasured tail contributors; they are the first custom panels to add.

**What to measure, using three established methods:**

```
RED, for every request-driven service (Tom Wilkie):
  Rate       requests per second
  Errors     failed requests per second
  Duration   latency distribution (histogram)

USE, for every resource (Brendan Gregg):
  Utilisation   fraction of time busy
  Saturation    work queued, waiting (pool pending, run queue, disk queue)
  Errors        error events

THE FOUR GOLDEN SIGNALS (Google SRE book):
  latency, traffic, errors, saturation
```

**RED for services and USE for resources** covers almost everything. Saturation is the one most often missing, and it is the one that predicts failure, because a resource can be at 70 percent utilisation with a queue growing behind it.

### 64.5.3 Cardinality

**A metric's cost is the number of time series it creates,** and that number is the product of the distinct values of every label:

```
http_server_requests_seconds (histogram)

  uri       ~40 route templates
  method    ~3 per route in practice
  status    ~5 per route in practice
  instance  60
  ---------------------------------------
  observed combinations   ~ 40 x 3 x 5 x 60 = 36,000 (upper bound; fewer occur)
  series per combination  ~ 30 (buckets + _count + _sum)
  total                   ~ several hundred thousand series. Manageable.

Section 64.1's addition:

  tracking_code   40,000,000 active, more created every hour
  ---------------------------------------
  every new code creates new series; the total is unbounded.
  Each active series costs memory in the time-series database
  (on the order of kilobytes), so millions of them exhaust it.
```

**The rule: labels must have a small, bounded set of values known in advance.** Route templates, not raw paths (`/v1/track/{code}`, not `/v1/track/TRK8812734`). Status class or code, not error messages. Customer tier, not customer id, unless the number of customers is small and fixed. Spring's `uri` tag uses the route template for exactly this reason, and a request that matches no route is tagged `UNKNOWN` rather than with its path, so a scanner hitting random URLs cannot explode the series count.

**High-cardinality questions are legitimate, and metrics are the wrong tool for them.** "Which tracking codes are slow?" is a reasonable question. Answer it with traces or structured logs, which store a record per event and are priced by volume, not by the number of distinct values. That is the argument behind wide-event systems such as Honeycomb and Meta's Scuba: store rich events with many high-cardinality fields, and aggregate at query time.

**Guard it mechanically, because reviews miss it:**

```yaml
# Prometheus scrape config: refuse a target that suddenly exports too
# many series, rather than letting it take the server down.
scrape_configs:
  - job_name: tracking-api
    sample_limit: 50000           # whole scrape fails if exceeded; alert on it
    label_limit: 30
    label_value_length_limit: 200
```

```java
// Micrometer: cap the distinct values of the uri tag for one meter.
// Beyond 200, new values are denied rather than creating new series.
@Bean
public MeterFilter uriCardinalityGuard() {
    return MeterFilter.maximumAllowableTags(
            "http.server.requests", "uri", 200, MeterFilter.deny());
}
```

### 64.5.4 Logs

**Structured logs are queryable; text logs are only searchable.** A JSON record with named fields can be filtered by `customer_tier = "enterprise" AND duration_ms > 1000`. A text line can only be grepped.

```json
{
  "@timestamp": "2026-11-27T19:43:12.481Z",
  "level": "WARN",
  "service": "shipment-svc",
  "version": "2026.11.27-2",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "span_id": "00f067aa0ba902b7",
  "message": "connection acquire slow",
  "pool": "replica-read",
  "wait_ms": 3870,
  "active": 64,
  "max": 64,
  "pending": 212
}
```

Spring Boot 3.4 and later can emit this directly, and Micrometer Tracing puts the current trace and span ids into the MDC so every log line carries them:

```yaml
logging:
  structured:
    format:
      console: ecs        # Elastic Common Schema; logstash and gelf also supported
```

```java
// Add request-scoped business context once, and every log line in the
// request carries it. Remove it at the end, or it leaks into the next
// request on the same thread.
@Component
public class RequestContextFilter extends OncePerRequestFilter {
    @Override
    protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res,
                                    FilterChain chain) throws ServletException, IOException {
        String tier = req.getHeader("X-Customer-Tier");
        try {
            MDC.put("customer_tier", tier != null ? tier : "unknown");
            chain.doFilter(req, res);
        } finally {
            MDC.remove("customer_tier");
        }
    }
}
```

**What to log and what not to:**

| Log | Do not log |
|---|---|
| Errors with context (ids, inputs that matter, the decision taken) | Every successful request at INFO in a high-volume path |
| State changes (shipment booked, payment captured) | Personal data: names, addresses, phone numbers, tokens |
| Slow operations above a threshold | Full request and response bodies by default |
| Retries, fallbacks, circuit breaker transitions | The same error once per retry in a tight loop |
| Start-up configuration (without secrets) | Stack traces for expected business outcomes |

**Log volume is a cost, and the hot path is where it comes from.** Section 64.1's 2.1 TB a day was mostly one INFO line per tracking lookup. The usual remedies are to keep per-request detail in traces (which are sampled) rather than logs, to log successes at DEBUG, and to sample repetitive lines. Never sample errors.

**Personal data in logs is a compliance problem,** not just a cost. Logs are copied to more systems, retained by more teams, and access-controlled more loosely than the primary database. Redact at the source, because once a phone number is in a log index, deleting it everywhere it was replicated is a project.

### 64.5.5 SLIs, SLOs, and error budgets

**An SLI measures what the user experiences, as a ratio of good events to valid events:**

```
Availability SLI = successful tracking requests / valid tracking requests
Latency SLI      = tracking requests served in < 300 ms / valid tracking requests

"valid" excludes requests the user caused to fail: 4xx for malformed
codes, rate-limited requests (Chapter 62), health checks.
```

**Measure as close to the user as possible.** A server-side metric does not see requests that never reached the server because the load balancer or DNS failed. Load balancer logs are better, and synthetic probes from outside the network catch what both miss.

**The SLO is a target over a window, and it implies a budget:**

```
Tracking API SLO: 99.9% availability over a rolling 30 days.

Error budget = 0.1% of requests.
Average load  ~ 4,000 requests/s
30 days       ~ 4,000 x 86,400 x 30 ~ 10.4 billion requests
Budget        ~ 10.4 million failed requests per 30 days

In time terms, a total outage consumes the whole budget in:
  0.001 x 30 days = 43.2 minutes
```

**The budget is the useful part.** While budget remains, the team ships features and takes risks. When it is exhausted, releases slow and reliability work takes priority. It turns "how reliable should we be?" from an argument into a policy, which is the central idea of Google's SRE practice.

**An SLO should be lower than what you can achieve, not higher.** 100 percent is the wrong target for everything: it cannot be met, it forbids all change, and the user's own network is less reliable than that anyway. Choose the level below which users notice and complain, and set the SLO there.

**Recording rules make the SLI cheap to evaluate repeatedly:**

```yaml
groups:
  - name: tracking-api-sli
    rules:
      - record: sli:tracking_requests:error_ratio_rate5m
        expr: |
          sum(rate(http_server_requests_seconds_count{service="tracking-api",status=~"5.."}[5m]))
          /
          sum(rate(http_server_requests_seconds_count{service="tracking-api"}[5m]))
      - record: sli:tracking_requests:error_ratio_rate1h
        expr: |
          sum(rate(http_server_requests_seconds_count{service="tracking-api",status=~"5.."}[1h]))
          /
          sum(rate(http_server_requests_seconds_count{service="tracking-api"}[1h]))
      # ...and the same for 30m, 6h, 3d, used by the burn-rate alerts below.
```

### 64.5.6 Alerting

**Page on symptoms, not causes.** A symptom is something a user experiences: errors, latency, data not updating. A cause is something that might produce a symptom: CPU, memory, disk, a pod restarting. Causes belong on dashboards and in tickets. **Only symptoms wake people up,** because only symptoms are reliably worth waking up for. Section 64.1's 140 weekly CPU alerts were causes, and they trained the team to ignore alerts.

**Threshold alerts on the error ratio have a dilemma.** A threshold low enough to catch a slow burn fires on every brief blip. A threshold high enough to ignore blips misses a slow burn that consumes the month's budget over a week. **Burn-rate alerting** resolves it by alerting on how fast the error budget is being consumed:

```
burn rate = observed error ratio / (1 - SLO)

burn rate 1   -> exactly exhausts the budget at the end of the window
burn rate 14.4 over 1 hour -> consumes 2% of a 30-day budget in that hour
                              (14.4 x 1 h / 720 h = 2%)

The multi-window, multi-burn-rate scheme from Google's SRE Workbook:

  severity   burn rate   long window   short window   budget consumed
  page       14.4        1 h           5 min          2%
  page       6           6 h           30 min         5%
  ticket     1           3 days        6 h            10%

The short window makes the alert STOP firing soon after the problem
is fixed, instead of staying red for the rest of the long window.
```

```yaml
groups:
  - name: tracking-api-slo-alerts
    rules:
      - alert: TrackingApiErrorBudgetFastBurn
        expr: |
          sli:tracking_requests:error_ratio_rate1h > (14.4 * 0.001)
          and
          sli:tracking_requests:error_ratio_rate5m > (14.4 * 0.001)
        labels:
          severity: page
        annotations:
          summary: "Tracking API burning error budget 14x faster than sustainable"
          runbook: "https://runbooks.internal/tracking-api/error-budget-burn"
          dashboard: "https://grafana.internal/d/tracking-api-overview"
```

**The same scheme applies to the latency SLI, and the scope of the SLO decides whether it fires.** In Section 64.1, the proportion of all requests slower than 300 milliseconds rose from under 1 percent to 3 percent: a burn rate of about 3 against a 99 percent latency SLO, which would only have opened a ticket. But the slow requests belonged almost entirely to one enterprise customer. Tracked per customer tier, the enterprise tier's slow proportion was around 20 percent, a burn rate of 20, which pages within minutes. **A fleet-wide SLO can dilute a severe problem for one important segment into a mild one,** which is why SLOs for distinct customer tiers or critical endpoints are tracked separately.

**Every page needs a runbook link and must be actionable.** If the response to an alert is "look at it and do nothing", delete the alert or downgrade it to a ticket. Track pages per on-call shift; Google's SRE book suggests that more than two incidents per shift leaves too little time to handle each one properly, and a sustained rate above that is itself a problem to fix.

### 64.5.7 Dashboards and correlation

**Dashboards are for diagnosis, in a fixed order:**

```
1. SERVICE OVERVIEW (one per service, same layout everywhere)
     SLO status and remaining error budget
     RED: rate, errors, p50 / p95 / p99 latency
     broken down by endpoint and by customer tier

2. DEPENDENCIES
     latency and errors of every outbound call (DB, cache, other services)
     pool saturation: connections active / pending / acquire time

3. RESOURCES (USE)
     CPU, memory, GC pauses, threads, queue depths

4. RECENT CHANGES
     deploys, config changes, feature flags, as annotations on every graph
```

**Deploy annotations solve a large share of incidents on their own,** because the most common cause of a production change in behaviour is a production change. A latency step that lines up exactly with a deploy marker needs no further investigation to choose the first action: roll back.

**Exemplars connect metrics to traces.** An exemplar is a trace id attached to a specific histogram bucket observation. On a latency graph, the dots in the p99 band are clickable and open the actual slow request's trace. Micrometer and Prometheus support exemplars when tracing is enabled, and it is the single most effective shortcut from "the p99 is bad" to "this is why".

### 64.5.8 The telemetry pipeline

**Telemetry has to survive the incidents it describes,** which Section 64.1's metrics server did not.

```
  services (OTel SDK / Micrometer)
     |  OTLP or Prometheus scrape
     v
  collector agents (per node)     batch, retry, add metadata, drop junk
     |
     v
  collector gateways              tail sampling (Chapter 65), routing, redaction
     |
     +--> metrics store   (Prometheus / Mimir / Thanos / M3)
     +--> log store       (Loki / Elasticsearch / ClickHouse)
     +--> trace store     (Tempo / Jaeger)
```

| Concern | Practice |
|---|---|
| **Isolation** | Run the monitoring system separately from what it monitors, so a production outage does not take it down |
| **Meta-monitoring** | Something independent watches the watchers: a heartbeat alert that fires if alerts stop flowing |
| **Back-pressure** | Collectors drop telemetry rather than block the application; the service's requests matter more than its logs |
| **Limits** | Per-tenant series limits, ingestion rate limits, scrape sample limits |
| **Retention tiers** | Full-resolution metrics for weeks, downsampled for a year; logs for days, archives cheaper |
| **Vendor neutrality** | Instrument with OpenTelemetry so the backend can change without reinstrumenting |

**Pull versus push** for metrics is less important than it is made to seem. Prometheus pulls, which makes "is the target up?" a free signal and keeps the server in control of load. Push (OTLP) suits short-lived jobs and serverless functions that may not exist long enough to be scraped. Most real estates use both.

## 64.6 Architecture Diagram

```mermaid
graph TB
    subgraph Services
        S1[tracking-api<br/>Micrometer + OTel SDK<br/>RED metrics, histograms<br/>JSON logs with trace_id]
        S2[shipment-svc<br/>+ pool saturation metrics]
    end

    S1 --> A[Collector agent per node<br/>batch, retry, drop on pressure]
    S2 --> A
    A --> G[Collector gateway<br/>redaction, tail sampling, routing]

    G --> M[(Metrics store<br/>series limits enforced<br/>recording rules for SLIs)]
    G --> L[(Log store<br/>structured, short retention)]
    G --> T[(Trace store<br/>sampled)]

    M --> AL[Burn-rate alerts<br/>SYMPTOMS only<br/>page -> runbook]
    M --> D[Dashboards<br/>SLO -> RED -> deps -> USE<br/>deploy annotations]
    D -.exemplar.-> T
    T -.trace_id.-> L

    MM[Meta-monitoring<br/>independent heartbeat] -.-> AL
```

```
   tracking-api, shipment-svc, ...
     metrics: RED + USE, histograms, BOUNDED labels only
     logs:    JSON, trace_id + span_id on every line, no PII
     traces:  OTel spans (Chapter 65)
          |
   COLLECTOR AGENT (per node)   batch, retry, drop under pressure
          |
   COLLECTOR GATEWAY            redact, tail-sample, route
          |
     +----+----------------+------------------+
     v                     v                  v
  METRICS STORE         LOG STORE          TRACE STORE
  series limits         short retention    sampled
  SLI recording rules
     |
     +--> BURN-RATE ALERTS (symptoms) --> page + runbook
     +--> DASHBOARDS: SLO -> RED -> dependencies -> USE
            |                        deploy annotations on every graph
            +-- exemplar --> trace --trace_id--> log lines

   META-MONITORING: independent, alerts if the alerts stop
```

## 64.7 Request Flow

How Section 64.1's incident unfolds with the system designed properly:

```mermaid
sequenceDiagram
    participant U as Shoppers
    participant API as tracking-api
    participant M as Metrics store
    participant AL as Alerting
    participant E as On-call engineer
    participant T as Trace store
    participant L as Log store

    U->>API: tracking lookups, 3% now slow
    API->>M: histogram buckets, SLI recording rules
    M->>AL: enterprise-tier latency SLI burn rate > 14.4 (1 h and 5 min)
    AL->>E: PAGE at 19:46 with runbook and dashboard link
    E->>M: overview: p99 4.2 s on /v1/track/{code}, enterprise tier only
    E->>M: dependency panel: replica-read pool pending = 212
    E->>T: click exemplar in the p99 band
    T-->>E: trace: 3.9 s in "acquire connection" in shipment-svc
    E->>L: search trace_id
    L-->>E: "connection acquire slow, active 64/64, pending 212"
    E->>E: change annotation: replica removed at 19:38
    Note over E: restore the replica, raise pool size<br/>detected in 6 min, diagnosed in 15
```

1. **The SLI is computed continuously from histograms,** so the latency regression is measured, not averaged away.
2. **The burn-rate alert pages within minutes** because a symptom users feel is degrading fast.
3. **The overview breaks down by endpoint and customer tier,** using bounded labels, so the scope is visible immediately.
4. **The dependency panel shows pool saturation,** the metric Section 64.1 never had.
5. **An exemplar links the graph to a slow trace,** and the trace id links to the exact log lines.
6. **A change annotation shows what changed,** which often supplies the cause directly.

## 64.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Metrics instrumentation | Counts and times every request | Averages only; no histograms | Histograms with buckets at SLO thresholds |
| Labels | Dimensions for breakdown | Unbounded values explode series | Bounded labels; sample and tag limits |
| Saturation metrics | Show queues and pools filling | Not measured, so causes are invisible | Pool pending, queue depth, acquire time |
| Structured logs | Event detail | Unstructured text, no request id | JSON with trace and span ids in MDC |
| Log volume | Cost control | One line per request in the hot path | Detail in traces; DEBUG for success; sample |
| Redaction | Keeps PII out | Personal data in every index | Redact at source and in the collector |
| SLIs | Measure user experience | Measured from the wrong place | As close to the user as possible |
| SLOs and budgets | Turn reliability into policy | Set at 100% or never reviewed | Below achievable; reviewed quarterly |
| Alerts | Wake someone when it matters | Cause-based noise; ignored | Burn-rate alerts on symptoms, with runbooks |
| Dashboards | Guide diagnosis | Hundreds of panels, no order | SLO, RED, dependencies, USE; annotations |
| Exemplars | Link metrics to traces | Absent, so the slow request cannot be found | Enable with tracing |
| Pipeline | Moves telemetry | Fails with production | Isolated, back-pressured, meta-monitored |

## 64.9 Production Example

**Google's SRE book and SRE Workbook** are the source of most of this chapter's practice: the four golden signals, the principle of alerting on symptoms rather than causes, SLOs and error budgets as the mechanism that balances reliability against release velocity, and the multi-window, multi-burn-rate alerting scheme in Section 64.5.6, which the Workbook derives step by step by showing why each simpler alert is either too noisy or too slow.

**Prometheus**, originally built at SoundCloud and modelled on Google's internal Borgmon, established the label-based metrics model most systems now use, and its documentation is blunt about the cost: every unique combination of labels is a new time series, and labels must not be used for unbounded values such as user ids. The large-scale stores built on the same model, such as Uber's M3, Grafana Mimir, and Thanos, exist largely to make long retention and high series counts affordable, and all of them enforce per-tenant limits because one careless label otherwise takes the whole system down.

**Honeycomb**, whose founders popularised the modern use of "observability" in software, argues the opposite emphasis: store wide structured events with many high-cardinality fields, and compute aggregates at query time, so that questions like "which customer, which build, which endpoint" can be asked without having been anticipated. **Meta's Scuba** paper describes the same idea at large scale: an in-memory store of sampled events queried interactively, used for exactly the kind of exploratory debugging that pre-aggregated metrics cannot support.

**Brendan Gregg's USE method** and Tom Wilkie's **RED method** are the two widely used checklists of what to measure, for resources and for request-driven services respectively, and together they are a good starting point for any service's first dashboard.

**OpenTelemetry**, a CNCF project formed from the merger of OpenTracing and OpenCensus, is now the standard instrumentation layer for all three signals: one SDK and wire protocol (OTLP), a vendor-neutral collector, and shared semantic conventions for attribute names, so instrumentation is written once and the backend can be chosen and changed independently.

## 64.10 Advantages

- **Problems are detected from the user's point of view,** before customers report them.
- **SLOs and error budgets turn reliability into a policy** rather than an argument.
- **Burn-rate alerts are both fast and quiet,** paging on fast burns and ticketing slow ones.
- **Histograms give correct fleet-wide percentiles,** which averages and summaries cannot.
- **Correlated signals** (exemplars, trace ids in logs) shorten diagnosis from hours to minutes.
- **Saturation metrics predict failure** before it reaches users.
- **Vendor-neutral instrumentation** keeps the backend choice open.

## 64.11 Limitations

- **Every signal costs money,** and the most useful detail is the most expensive.
- **Cardinality limits what metrics can answer;** high-cardinality questions need events.
- **Sampling loses data;** an unsampled request cannot be examined afterwards.
- **SLIs measured server-side miss failures before the server.**
- **Histograms are approximate,** with accuracy set by bucket placement.
- **Instrumentation must be added before the incident;** no tool can show data that was never recorded.
- **The telemetry pipeline is itself a distributed system** that can fail, lag, or drop data.
- **Dashboards decay** as services change, and nobody owns their upkeep.

## 64.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Metrics | Cheap, long retention, alertable | Fixed dimensions; no individual requests | No trends, no SLOs, no alerts |
| Structured logs | Queryable detail per event | Volume and storage cost | Grep across text files |
| Traces | Latency across services | Sampling, propagation work | Guessing which hop is slow |
| Histograms over summaries | Aggregatable percentiles | Approximation; more series | Fleet percentiles impossible |
| High-cardinality labels | Fine breakdowns | Unbounded series, monitoring outages | Use events for those questions |
| Symptom alerts | Every page matters | Causes found after paging, not before | Alert fatigue and ignored pages |
| Burn-rate alerts | Fast and quiet together | More rules; SLOs must exist first | Choose between noisy and slow |
| Strict SLO | High reliability | Slower releases; expensive | Looser SLO, faster change |
| Long retention | Historical analysis | Storage cost | Downsample, or lose history |
| Separate monitoring stack | Survives production outages | Another system to run | Blind during the worst incidents |

The trade at the centre: **you pay continuously, in money and engineering time, for data you hope never to need, because during an incident the only data available is what you decided to record beforehand.** The skill is choosing what to record so that the cost stays bounded and the questions that matter remain answerable.

## 64.13 Common Mistakes

- **Dashboards built on averages,** which hide the slowest users entirely.
- **Averaging percentiles across instances** or time windows.
- **Unbounded label values:** user ids, tracking codes, raw URLs, error messages.
- **Alerting on causes** (CPU, memory) instead of symptoms, until every alert is ignored.
- **Pages without runbooks,** or pages that require no action.
- **Unstructured logs with no request or trace id.**
- **Logging every request at INFO** in a high-volume path.
- **Personal data in logs.**
- **No saturation metrics:** pools, queues, and thread usage unmeasured.
- **SLO set at 100 percent,** or set and then never used to make a decision.
- **Monitoring running on the same infrastructure** it monitors.
- **No deploy annotations,** so the most common cause of change is invisible on every graph.
- **Instrumentation postponed until after launch,** which means until after the first incident.

## 64.14 Interview Questions

1. What is the difference between monitoring and observability?
2. What does each of metrics, logs, and traces answer, and what does each cost?
3. Why can percentiles not be averaged, and how do histograms solve it?
4. What is cardinality, and how can one label take down a metrics system?
5. Define SLI, SLO, and error budget. How would you choose an SLO for a public API?
6. Why alert on symptoms rather than causes?
7. Explain burn-rate alerting. Why two windows?
8. A p99 is bad. Walk through how you find the cause.
9. What should and should not be logged?
10. How do you keep the observability pipeline from failing during an incident?
11. Where should an availability SLI be measured, and why?

## 64.15 Production Best Practices

- **Define SLIs and SLOs for every user-facing service,** measured as close to the user as possible.
- **Alert only on SLO burn rate for pages,** using multiple windows; everything else is a ticket or a dashboard.
- **Attach a runbook and a dashboard link to every page.**
- **Use histograms, never summaries,** for latency, with buckets at SLO thresholds.
- **Instrument RED for every service and USE for every resource,** including pool and queue saturation.
- **Keep labels bounded,** and enforce series limits in the client and the server.
- **Emit structured JSON logs with trace and span ids** on every line.
- **Keep per-request detail in sampled traces,** not in INFO logs on the hot path.
- **Redact personal data at the source.**
- **Annotate every graph with deploys and configuration changes.**
- **Enable exemplars** to link latency graphs to traces.
- **Run monitoring on separate infrastructure** and meta-monitor it.
- **Instrument with OpenTelemetry** for vendor neutrality.
- **Review alerts and SLOs regularly,** deleting alerts that nobody acted on.

## 64.16 Summary

Observability is the ability to ask a new question about a running system and get the answer from the data it already emits, and Section 64.1 shows what happens without it: a latency regression affecting the largest customer on its busiest night went unnoticed for 47 minutes and took three hours to diagnose, because every tool was designed in a way that hid the problem. The data needed was either averaged away, never recorded, buried in unstructured text, or lost when the metrics server itself fell over.

**Three signals, each with a different cost model and a different purpose.** Metrics are cheap aggregates with fixed dimensions, priced by the number of time series, and they are what alerts and SLOs are built on. Logs are records of individual events, priced by volume, and they hold the exact detail of what one operation did. Traces follow one request across services and show where its time went, and they are sampled. The practical rule is to alert on metrics and investigate with traces and logs, and to connect all three with a shared trace id, through exemplars on latency graphs and trace ids on every log line, so that moving from "something is wrong" to "this is why" takes minutes.

**Two metric design rules prevent most of Section 64.1.** Latency must be recorded as histograms rather than averages or client-side percentiles, because averages hide the users who are suffering and percentiles cannot be combined across instances, while histogram buckets can be summed and the percentile computed afterwards. And labels must have a small, bounded set of values, because a metric's cost is the product of its labels' distinct values: one label carrying the tracking code created a new series for every one of forty million codes and took the monitoring system down mid-incident. High-cardinality questions are legitimate, and they belong in events, logs, and traces, which are priced by volume rather than by distinct values.

**What wakes people up determines whether any of it gets used.** SLIs measure user experience as a ratio of good events to valid events, SLOs set a target below perfection, and the error budget that results turns reliability into a policy for how much risk the team may take. Alerts should fire on symptoms that users feel, not on causes such as CPU, and the multi-window burn-rate scheme pages on fast budget consumption while ticketing slow burns, which makes alerts both fast and rare. The 140 weekly cause-based alerts in Section 64.1 did not merely fail to help; they trained the team to ignore the one alert that mattered. Finally, the telemetry pipeline must be isolated from what it monitors and watched by something independent, because the incident you most need to see is the one most likely to take a shared monitoring stack down with it.

## 64.17 Quick Revision Notes

- **Monitoring:** known questions. **Observability:** answering new questions from existing data.
- **Metrics** (cheap, cardinality-priced, alerting), **logs** (detail, volume-priced), **traces** (latency across services, sampled).
- **Alert on metrics; investigate with traces and logs.** Link them with the trace id.
- **Averages hide the tail.** Use percentiles from **histograms**.
- **Percentiles do not aggregate;** histogram buckets do.
- **Series = product of label values.** Labels must be BOUNDED. No ids, codes, raw paths.
- **RED** for services, **USE** for resources. **Saturation** is the predictive one.
- **Structured JSON logs with trace_id and span_id.** No PII. Detail in traces, not INFO logs.
- **SLI** = good / valid events. **SLO** = target over a window. **Budget** = 1 minus SLO.
- 99.9% over 30 days = **43.2 minutes** of total outage.
- **Page on symptoms, never causes.** Every page has a runbook.
- **Burn rate** = error ratio / (1 minus SLO). 14.4 over 1 h (and 5 min) = page; 6 over 6 h = page; 1 over 3 d = ticket.
- **Exemplars** link a latency graph to the slow trace.
- **Deploy annotations** on every graph.
- **Monitoring must survive the outage:** isolate it, limit it, meta-monitor it.

## 64.18 Mini Quiz

1. Why did the average latency barely change while the p99 rose twentyfold?
2. Two instances report p99 of 100 ms and 900 ms with equal traffic. What is the fleet p99?
3. Why did adding the tracking code as a label take down the metrics server?
4. What is the error budget for a 99.9 percent monthly availability SLO, and what is it for?
5. Why should a page never fire on CPU usage alone?
6. Why does a burn-rate alert use both a long and a short window?
7. A customer says "my requests were slow around 19:45". How do you find out why?

**Answers**

1. Because the mean is dominated by the majority, and 97 percent of requests stayed fast. If 97 percent take around 90 milliseconds and 3 percent take around 4 seconds, the mean is roughly 0.97 times 90 plus 0.03 times 4,000, about 210 milliseconds: a change that looks modest on a graph. The p99, by contrast, is the latency of the slowest one percent, which now sits squarely inside the slow 3 percent, so it jumped from 180 milliseconds to over 4 seconds. Users experience individual requests, not the mean, and the largest customer's shoppers were experiencing the tail. Any latency dashboard or alert built on averages will hide exactly this class of incident.

2. It cannot be determined from those two numbers, and in particular it is not 500 milliseconds. The fleet p99 is the latency below which 99 percent of all requests from both instances fall, which depends on the full shape of both distributions. If the second instance's slow requests are concentrated in its last few percent, the fleet p99 might be well below 900; if most of its requests are slow, it might be close to 900. Summaries, which compute quantiles inside each instance, therefore cannot produce a fleet-wide percentile. Histograms export counts per latency bucket, and counts do add, so the buckets from both instances are summed and the quantile is computed from the combined distribution, which is what `histogram_quantile` over `sum by (le)` does.

3. Because every distinct combination of label values is a separate time series, and the tracking code has tens of millions of values with new ones created continuously. The metric's series count went from a few thousand to an unbounded number, each series held in memory by the time-series database, and a burst of lookups for many different codes during the incident created new series faster than memory allowed. The server was killed for running out of memory, restarted, and was killed again as the series returned. The rule that prevents it is that labels hold only bounded, known sets of values, enforced by sample limits at scrape time and tag limits in the client, and per-code questions are answered from traces or logs instead.

4. It is 0.1 percent of valid requests over the 30 days, which at 4,000 requests per second is about 10 million failed requests, or 43.2 minutes if expressed as a total outage. Its purpose is to turn reliability into a decision rule. While budget remains, the team is free to release, experiment, and take risks, because the SLO is still being met. When the budget is spent, releases slow or stop and reliability work takes priority until it recovers. That replaces an open-ended argument between shipping features and preventing incidents with an agreed number, and it also tells you how fast you can afford to fail, which is what burn-rate alerts measure.

5. Because high CPU is a possible cause of user impact, not user impact itself, and it occurs constantly without any user noticing: a batch job, a garbage collection cycle, a traffic peak the system handles fine. An alert on it fires frequently with nothing to do, which trains engineers to ignore alerts, and that is exactly what happened in Section 64.1 when a relevant alert went unread among 140 irrelevant ones. Conversely, users can be badly affected with CPU perfectly normal, as they were in that incident, where the problem was a saturated connection pool. Paging on symptoms that users feel, such as error rate and latency against the SLO, means every page matters, and cause metrics stay on dashboards where they help diagnosis.

6. The long window gives significance and the short window gives responsiveness on both ends. A burn rate of 14.4 sustained over an hour is a real problem that has already consumed 2 percent of the month's budget, so requiring the long window prevents a few seconds of errors from paging. But a long window alone has two flaws: it is slow to notice the start of a problem, and it keeps firing for up to an hour after the problem is fixed, because the bad minutes are still inside it. Requiring the short window to exceed the same threshold as well means the alert only fires while the burn is still happening, and resolves within minutes of the fix.

7. Start from metrics to confirm and scope it: the latency histogram for that customer's tier and endpoints around 19:45 shows whether their requests were slow and how many. Then use an exemplar in the slow band, or search the trace store for that customer's requests in that window with high duration, to get a representative trace. The trace shows which service and which operation consumed the time. Its trace id finds the log lines from that operation, which carry the specific detail, such as a pool reporting all connections in use. Finally, check the change annotations for what changed shortly before 19:45. This path only works if histograms, bounded customer-tier labels, sampled traces with slow requests retained, and trace ids in logs were all in place beforehand.

## 64.19 Hands-on Exercise

**Part 1: watch the average lie.** Run a Spring Boot service with a load generator where 3 percent of requests sleep for 4 seconds. Graph the mean and the p99 from histograms. Compare.

**Part 2: break percentiles.** Run two instances with different latency distributions. Compute the average of their p99s and the true p99 from summed histogram buckets, and compare both with the exact value computed from raw request logs.

**Part 3: explode cardinality.** Add a label with a random UUID per request to a counter and watch the series count and the Prometheus server's memory. Then add `sample_limit` and a Micrometer `MeterFilter` and confirm both contain it.

**Part 4: structure the logs.** Switch to structured JSON with trace and span ids. Find all log lines for one slow request using only its trace id.

**Part 5: define an SLO.** Write availability and latency SLIs as recording rules, and compute the error budget remaining for a week of simulated traffic.

**Part 6: build burn-rate alerts.** Implement the three-tier scheme. Inject a 2 percent error rate for ten minutes, then 0.2 percent for six hours, and confirm which alerts fire and when they resolve.

**Part 7: find the pool.** Reproduce Section 64.1: a slow dependency exhausts a HikariCP pool. Find the cause first with only CPU and memory graphs, then with pool pending and acquire-time metrics, and time both.

## 64.20 Further Reading

- Beyer et al., *Site Reliability Engineering*, Google, chapters on monitoring distributed systems, service level objectives, and practical alerting.
- *The Site Reliability Workbook*, Google, chapters on implementing SLOs and alerting on SLOs, for the burn-rate derivation.
- Prometheus documentation on metric types, histograms and summaries, naming, and label cardinality.
- Brendan Gregg, "The USE Method", and Tom Wilkie's talks and posts on the RED method.
- Charity Majors, Liz Fong-Jones and George Miranda, *Observability Engineering*, O'Reilly, for the wide-events approach.
- Abraham et al., "Scuba: Diving into Data at Facebook", VLDB 2013.
- OpenTelemetry documentation on signals, the Collector, and semantic conventions.
- Micrometer and Spring Boot Actuator documentation on histograms, SLO buckets, exemplars, and structured logging.
- Chapter 7 of this book for latency distributions and tail contributors, Chapter 6 for observability as a non-functional requirement, Chapter 30 for per-backend metrics, Chapter 65 for distributed tracing, and Chapter 62 for monitoring rejection rates.

---

**Next chapter: Chapter 65, Distributed Tracing.** The signal that follows one request across every service it touches: how trace context crosses process boundaries and asynchronous hops, why the W3C `traceparent` header matters, and how sampling decides which requests you will be able to examine after the fact.
