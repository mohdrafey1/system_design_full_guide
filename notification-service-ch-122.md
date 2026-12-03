# Chapter 122: Notification Service

## 122.1 Problem Statement

A consumer company with 150 million users runs a shared notification service. Forty internal teams use it: identity sends login codes, orders sends confirmations, delivery sends "your driver is outside", social sends likes and comments, and marketing sends campaigns. Version one is a single queue, a pool of workers, and direct calls to Apple's push service, Firebase, an SMS provider, and an email provider.

**At 10:00 one Monday, marketing launches a campaign to 30 million users.** Thirty million messages enter the same queue as everything else. A login code requested at 10:02 sits behind them. **Median one-time password latency goes from 3 seconds to 22 minutes.** The codes expire after five minutes, so they arrive dead. In that hour, 41,000 users fail to log in, and the support queue fills with people locked out of their accounts.

**At 10:40 a worker pod is killed for exceeding its memory limit.** It had sent a batch of SMS to the provider but not yet committed its queue offsets. The batch is redelivered to another worker, which sends it again. Then that worker is killed too. **About 120,000 users receive the same SMS two or three times,** and each copy is billed.

**The campaign reaches 260,000 users who had opted out of marketing.** The campaign tool built its audience from the user table and called the providers through a "bulk" path that skipped the preference check. In several countries that is not just rude; it is a regulatory violation.

**It was scheduled for 10:00 New York time and sent to everyone at once.** 2.1 million users in Asia Pacific were woken between midnight and 3 a.m. by a discount code.

**18% of the push sends go to tokens that no longer exist.** Apple and Google had been answering "this device is unregistered" for months. Nobody read the responses, so the service kept sending to dead tokens, wasting a fifth of its capacity and inflating delivery metrics with sends that went nowhere.

**And the following week, the SMS provider has a 40-minute outage.** There is no second provider. For forty minutes, nobody can log in by SMS code at all.

**A notification service looks like "call the provider's API". It is actually a priority-aware, preference-aware, deduplicating delivery pipeline in front of several third-party systems that are rate-limited, unreliable, and impossible to undo: once a message reaches a phone, there is no rollback.**

## 122.2 Why This Problem Exists

**Notifications fan out.** One event ("a celebrity posted") becomes millions of messages, and one message becomes several channels. A single producer can generate load larger than everything else combined, in seconds.

**Criticality varies by orders of magnitude on the same infrastructure.** A login code that arrives late is a broken product; a marketing message that arrives an hour late is fine. Put them in one queue and the cheap messages delay the critical ones, which is head-of-line blocking (Chapter 72's problem, in a queue instead of a connection).

**The last hop belongs to someone else.** Apple, Google, SMS aggregators, and email providers each have rate limits, error codes, authentication schemes, and outages. The service can only control how it calls them and how it reacts to what they say.

**At-least-once delivery means duplicates, and duplicates are visible.** Chapter 20's duplicates are normally absorbed by an idempotent database write. A notification's side effect is a buzz in someone's pocket. It cannot be deduplicated after the fact, so deduplication has to happen before the send.

**Consent is a legal requirement, not a feature.** Marketing email and SMS are regulated in most jurisdictions (CAN-SPAM and TCPA in the United States, GDPR and ePrivacy rules in Europe, and others), and inbox providers now enforce their own rules on bulk senders. A path that bypasses the preference check is a compliance incident waiting to happen.

**And attention is finite.** Every unwanted notification makes the user more likely to disable notifications entirely, and then the critical ones stop arriving too. Sending less is often the most valuable thing the system can do.

## 122.3 Real World Analogy

**A large postal sorting office.**

**Express and bulk mail travel on separate belts.** A passport renewal is never stuck behind a truckload of supermarket flyers, because they never share a conveyor. The bulk belt runs as fast as the van fleet allows; the express belt always has a reserved van.

**Every item has a tracking number,** and the sorting office checks it before dispatch. If the same item is scanned twice because a bag was re-sorted after a conveyor jam, the second scan finds it already dispatched and the item is not sent again.

**The office keeps a do-not-deliver list.** People who asked not to receive unaddressed advertising do not get it, whichever department printed the flyers. The check happens in the sorting office, not in each department, because one department will always forget.

**Mail is not delivered at 3 a.m.** Local offices deliver during local daytime. A national campaign posted at 10 a.m. in the capital reaches each region during that region's morning.

**Returned mail updates the address book.** "No such addressee" stamped on an envelope removes that address, so the office stops paying to send letters into a void.

**And there are several courier companies.** When one has a strike, express mail goes by another, because "the courier was down" is not an acceptable reason for a passport not to arrive.

## 122.4 Simple Explanation

**The pipeline, in order:**

```
producer (any team)
   |  "send template order_shipped to user 42, priority TRANSACTIONAL"
   v
INTAKE        validate, authenticate the caller, idempotency key -> notification id
   |
ROUTE         by PRIORITY into separate queues:  CRITICAL | TRANSACTIONAL | BULK
   |
POLICY        consent, channel preferences, quiet hours, frequency caps, expiry
   |
RENDER        template + locale + user data -> per-channel payload
   |
CHANNEL QUEUES   push | SMS | email | in-app
   |
DELIVER       dedupe claim -> provider call -> classify response
   |
FEEDBACK      receipts, bounces, dead tokens -> update status, suppress, clean up
```

**Three priority classes, kept apart from intake to provider:**

| Class | Examples | Latency target | If late |
|---|---|---|---|
| **CRITICAL** | Login codes, security alerts, fraud checks | Seconds | **Useless or harmful**; expire and drop |
| **TRANSACTIONAL** | Order confirmed, driver arriving, message received | Under a minute | Degraded experience |
| **BULK** | Marketing, digests, recommendations | Minutes to hours | Usually fine; may skip entirely |

**And the one rule Section 122.1 broke four times: every message, from every team, goes through the same policy step.** There is no "bulk path" that skips consent, quiet hours, or deduplication.

## 122.5 Technical Deep Dive

### 122.5.1 Requirements

**Functional requirements** (Chapter 5):

- Accept send requests from internal services, addressed to a user (not to a device or address), with a template and data.
- Deliver over push (iOS and Android), SMS, email, and in-app (an inbox plus real-time display when the app is open).
- Choose channels per message from the template's defaults and the user's preferences.
- Support scheduled sends and campaigns to audiences of tens of millions, delivered in each user's local time.
- Enforce consent, opt-outs, quiet hours, and frequency caps.
- Track each message's status (accepted, sent, delivered, opened, failed) and expose it by API.
- Process provider feedback: invalid tokens, bounces, complaints, delivery receipts.

**Non-functional requirements** (Chapter 6):

| Property | Target | Why |
|---|---|---|
| Critical latency | **p99 under 5 s** from request to provider accept, **under all load** | Login codes must work during a campaign |
| Transactional latency | p99 under 30 s | "Driver arriving" is useless late |
| Bulk throughput | **30 million messages in under an hour** | Campaign size, within provider limits |
| Duplicates | **None for critical and transactional** under normal operation; rare and bounded otherwise | Each duplicate is user-visible and may be billed |
| Consent | **Zero sends that violate opt-out** | Legal exposure |
| Availability | 99.99% for intake of critical messages | Login depends on it |
| Durability | An accepted transactional message is never silently lost | Producers fire and forget |

**Exactly-once delivery to a phone is impossible** (Chapter 11): if a provider call times out, the message may or may not have been delivered, and retrying risks a duplicate while not retrying risks a loss. The design picks a side per priority class (Section 122.5.7).

### 122.5.2 Back of the envelope

Using Chapters 75 to 79.

**Volume:**

```
Users:                         150 million, ~60 million daily active
Devices with push tokens:      ~1.6 per user -> ~240 million tokens

Messages per day by channel:
  push                         480 million
  in-app                        60 million
  email                         50 million
  SMS                           10 million (expensive; mostly codes and alerts)
  total                        ~600 million

Average rate:                  600M / 86,400 = ~7,000/s
```

**The peak is a campaign, not the average:**

```
Campaign:                      30 million push in 20 minutes
                               30M / 1,200 s = 25,000/s
Plus baseline traffic:         ~10,000/s at a busy hour
Design target:                 ~50,000/s through the pipeline

Critical traffic in the same hour: ~300/s of login codes
That 300/s is what Section 122.1 delayed by 22 minutes.
```

**Storage (Chapter 77):**

```
Notification log:              ~500 bytes per message per channel
                               600M x 500 B = 300 GB/day
Hot retention 90 days:         ~27 TB -> wide-column store, partitioned by user

Device tokens:                 240M x ~300 B = ~72 GB
Preferences:                   150M x ~500 B = ~75 GB
Both read on every send -> cached (Chapter 33)

Deduplication keys:            600M/day, 24 h retention, ~100 B each
                               = ~60 GB in a Redis cluster (Chapter 35)
```

**Bandwidth (Chapter 79):** push payloads are small (Apple and Google cap ordinary push payloads at 4 KB). At 50,000 messages per second and about 1 KB each, outbound traffic is about 50 MB/s. **Bandwidth is not the constraint. Provider rate limits, per-user policy checks, and isolation between priorities are.**

**Provider budgets:** push providers accept very high throughput over persistent HTTP/2 connections but enforce per-project quotas and per-device rate limits. SMS throughput is limited per sending number and route, often to single-digit messages per second for an ordinary long code, so high SMS volume needs short codes, many sender numbers, or several providers. **Every provider budget must be shared deliberately between priority classes,** or bulk traffic will consume all of it.

### 122.5.3 APIs

**Send, addressed to a user, never to a device:**

```http
POST /v1/notifications
Authorization: Bearer <service token>
Idempotency-Key: order-8812-shipped
Content-Type: application/json
```

```json
{
  "user_id": "u_42",
  "template": "order_shipped",
  "priority": "TRANSACTIONAL",
  "channels": ["push", "in_app"],
  "data": { "order_id": "8812", "carrier": "DHL", "eta": "2026-12-05" },
  "expires_in_seconds": 86400,
  "collapse_key": "order-8812-status"
}
```

```json
{ "notification_id": "ntf_7Hq2", "status": "ACCEPTED" }
```

**`Idempotency-Key`** makes producer retries safe (Chapter 20): the same key returns the same `notification_id` and enqueues nothing new. **`expires_in_seconds`** lets the pipeline drop a message that can no longer be useful, which is what should have happened to Section 122.1's dead login codes. **`collapse_key`** tells providers and the inbox that a newer message replaces an older one ("order shipped" replaces "order packed" on the lock screen rather than stacking).

**Campaigns are a separate API**, because they are a different workload:

```json
POST /v1/campaigns
{
  "template": "winter_sale",
  "audience": { "segment_id": "seg_active_90d_eu" },
  "channels": ["push", "email"],
  "send_at": { "local_time": "10:00", "window_minutes": 120 },
  "max_rate_per_second": 15000
}
```

**`local_time` means 10:00 in each recipient's time zone,** not the operator's. **`max_rate_per_second`** paces the campaign so it never consumes the whole provider budget.

**Preferences and status:**

```
GET  /v1/users/{id}/preferences
PUT  /v1/users/{id}/preferences     { "marketing": {"push": false, "email": true},
                                      "quiet_hours": {"start": "22:00", "end": "08:00"} }
GET  /v1/notifications/{id}          status per channel, with provider response
```

### 122.5.4 Data model

**Notification log**, in a wide-column store (Chapter 38) because the access pattern is "this user's recent notifications" and the write rate is high:

```sql
-- Cassandra CQL
CREATE TABLE notifications_by_user (
    user_id          text,
    created_at       timeuuid,
    notification_id  text,
    template         text,
    priority         text,
    channel          text,
    status           text,      -- ACCEPTED, SUPPRESSED, SENT, DELIVERED, OPENED, FAILED
    status_reason    text,      -- quiet_hours, opted_out, token_invalid, provider_error ...
    provider_msg_id  text,
    PRIMARY KEY ((user_id), created_at, notification_id, channel)
) WITH CLUSTERING ORDER BY (created_at DESC)
  AND default_time_to_live = 7776000;   -- 90 days
```

**Device tokens**, read on every push and cleaned up by feedback:

```sql
CREATE TABLE device_tokens (
    token            TEXT PRIMARY KEY,
    user_id          BIGINT NOT NULL,
    platform         TEXT NOT NULL,         -- ios | android | web
    app_version      TEXT,
    locale           TEXT,
    time_zone        TEXT,                  -- e.g. 'Asia/Singapore', from the device
    last_seen_at     TIMESTAMPTZ NOT NULL,
    invalidated_at   TIMESTAMPTZ            -- set when a provider says it is dead
);
CREATE INDEX ON device_tokens (user_id) WHERE invalidated_at IS NULL;
```

**Preferences and consent**, with consent recorded as evidence, not just a flag:

```sql
CREATE TABLE notification_preferences (
    user_id          BIGINT NOT NULL,
    category         TEXT NOT NULL,         -- security, orders, social, marketing
    channel          TEXT NOT NULL,         -- push, sms, email, in_app
    enabled          BOOLEAN NOT NULL,
    source           TEXT NOT NULL,         -- settings_screen, unsubscribe_link, signup
    updated_at       TIMESTAMPTZ NOT NULL,
    PRIMARY KEY (user_id, category, channel)
);

CREATE TABLE suppression_list (              -- global: hard bounces, complaints, STOP replies
    channel          TEXT NOT NULL,
    address          TEXT NOT NULL,         -- email address or phone number, normalised
    reason           TEXT NOT NULL,
    created_at       TIMESTAMPTZ NOT NULL,
    PRIMARY KEY (channel, address)
);
```

**Templates** are versioned per locale and channel, and every message records the template version it rendered, so "what exactly did we send this user" is always answerable.

### 122.5.5 High level design

```mermaid
graph TB
    P[Producer services] --> API[Intake API<br/>auth, validation,<br/>idempotency]
    CAM[Campaign service<br/>audience, pacing,<br/>local time] --> API
    API --> TC[critical topic]
    API --> TT[transactional topic]
    API --> TB[bulk topic]
    TC --> PC[Policy + render<br/>critical pool]
    TT --> PT[Policy + render<br/>transactional pool]
    TB --> PB[Policy + render<br/>bulk pool]
    PREF[(Preferences,<br/>suppression, caps)] --- PC
    PREF --- PT
    PREF --- PB
    PC --> CQ[Channel queues<br/>per channel per priority]
    PT --> CQ
    PB --> CQ
    CQ --> PUSH[Push workers] --> APNS[APNs] 
    PUSH --> FCM[FCM]
    CQ --> SMS[SMS workers] --> S1[SMS provider A]
    SMS --> S2[SMS provider B]
    CQ --> EM[Email workers] --> ESP[Email provider]
    CQ --> INAPP[In-app writer] --> INBOX[(Inbox)]
    INAPP --> WS[WebSocket gateway]
    DEDUPE[(Redis: dedupe claims,<br/>frequency counters)] --- PUSH
    DEDUPE --- SMS
    DEDUPE --- EM
    APNS -.410 unregistered.-> FB[Feedback processor]
    FCM -.UNREGISTERED.-> FB
    S1 -.receipts.-> FB
    ESP -.bounces, complaints.-> FB
    FB --> TOK[(Device tokens)]
    FB --> PREF
    FB --> LOG[(Notification log)]
```

```
 producers ---+                                    campaign service (segment, pacing, local time)
              v                                                 |
         INTAKE API (auth, validate, idempotency key -> notification id)
              |
   +----------+-------------+---------------------+
   v                        v                     v
 CRITICAL topic      TRANSACTIONAL topic      BULK topic          <- never shared
   |                        |                     |
 policy+render pool   policy+render pool     policy+render pool   <- separate workers
   |   consent, preferences, quiet hours, frequency cap, expiry, render template
   v
 CHANNEL QUEUES, per channel AND per priority
   |            |              |               |
 PUSH         SMS            EMAIL           IN-APP
 workers      workers        workers         writer -> inbox + WebSocket if online
   |   dedupe claim in Redis BEFORE every send
   v            v              v
 APNs, FCM   provider A/B   email provider    <- provider budgets reserved per priority
   |            |              |
   +--- responses, receipts, bounces, complaints ---> FEEDBACK PROCESSOR
                                                     |-> invalidate dead tokens
                                                     |-> suppression list
                                                     |-> notification log (status)
```

**Kafka (Chapter 53) carries the topics,** with a separate topic and consumer group per priority, and each consumer group running on its own pool of workers. **Isolation is physical,** not a priority field inside a shared queue: a field tells a worker what to do with a message once it reaches it, and the whole problem in Section 122.1 was that the critical message never reached a worker.

### 122.5.6 Deep dive 1: priority isolation

Section 122.1's first failure: thirty million marketing messages in front of a login code.

**Isolation has to hold at every stage**, because the bottleneck moves to wherever it is missing:

| Stage | Shared (Section 122.1) | Isolated |
|---|---|---|
| Queue | One topic | **One topic per priority** |
| Workers | One pool | **One consumer group and pool per priority**, sized independently |
| Policy lookups | Shared cache and database | Shared, but critical requests use a separate connection pool with reserved capacity |
| Provider connections | One client | **Separate clients and connection pools per priority** |
| Provider rate budget | First come, first served | **Budget reserved for critical**, bulk gets the remainder |

```yaml
# Topic and consumer layout. Partition counts and pool sizes differ by class.
notifications:
  topics:
    critical:       { name: ntf.critical,      partitions: 24,  retention_ms: 3600000 }
    transactional:  { name: ntf.transactional, partitions: 96,  retention_ms: 86400000 }
    bulk:           { name: ntf.bulk,          partitions: 192, retention_ms: 259200000 }
  consumers:
    critical:       { group: ntf-critical,      concurrency: 48,  max_poll_records: 50 }
    transactional:  { group: ntf-transactional, concurrency: 96,  max_poll_records: 200 }
    bulk:           { group: ntf-bulk,          concurrency: 192, max_poll_records: 500 }
  provider_budget_per_second:          # shares of each provider's limit
    sms_provider_a:  { critical: 200, transactional: 100, bulk: 50 }
    fcm:             { critical: 2000, transactional: 10000, bulk: 30000 }
```

```java
@Component
public class PriorityConsumers {

    private final NotificationPipeline pipeline;

    public PriorityConsumers(NotificationPipeline pipeline) { this.pipeline = pipeline; }

    // Three listeners, three consumer groups, three container factories with their own
    // thread pools. A backlog in bulk cannot occupy a single critical thread.
    @KafkaListener(topics = "ntf.critical", groupId = "ntf-critical",
                   containerFactory = "criticalFactory")
    public void critical(NotificationRequest r, Acknowledgment ack) {
        pipeline.process(r, Priority.CRITICAL);
        ack.acknowledge();
    }

    @KafkaListener(topics = "ntf.transactional", groupId = "ntf-transactional",
                   containerFactory = "transactionalFactory")
    public void transactional(NotificationRequest r, Acknowledgment ack) {
        pipeline.process(r, Priority.TRANSACTIONAL);
        ack.acknowledge();
    }

    @KafkaListener(topics = "ntf.bulk", groupId = "ntf-bulk",
                   containerFactory = "bulkFactory")
    public void bulk(NotificationRequest r, Acknowledgment ack) {
        pipeline.process(r, Priority.BULK);
        ack.acknowledge();
    }
}
```

**Provider budgets are enforced with token buckets** (Chapter 62), one per provider per priority. A bulk worker that finds its bucket empty waits; it never borrows from critical. Critical may borrow unused bulk budget, never the reverse.

**Expiry turns a backlog into a decision.** Every message carries an expiry, defaulting by class (a login code: five minutes; "driver arriving": ten; marketing: the campaign window). A worker that dequeues an expired message drops it with status `EXPIRED` instead of sending something useless or confusing. Even with perfect isolation, a provider outage creates backlogs, and sending a stale login code after the outage is worse than not sending it.

**Within bulk, pacing matters as much as isolation.** A campaign that dumps thirty million messages into the bulk topic in one second creates a backlog that lasts as long as the provider budget takes to drain it, during which every other bulk producer waits. The campaign service releases batches at its configured `max_rate_per_second` (Section 122.5.9), so the bulk topic carries a steady stream rather than a wall.

### 122.5.7 Deep dive 2: duplicates and delivery semantics

Section 122.1's second failure: a worker killed between sending and committing.

**Kafka consumers are at-least-once** (Chapter 53): offsets are committed after processing, so a crash before the commit redelivers the batch. Without a check before the send, every redelivery is a duplicate notification.

**The fix is a claim before the send, keyed by notification and channel**, the same atomic-claim structure as Chapter 20:

```java
@Component
public class DeliveryGuard {

    private final StringRedisTemplate redis;

    public DeliveryGuard(StringRedisTemplate redis) { this.redis = redis; }

    public enum Claim { CLAIMED, ALREADY_SENT, IN_FLIGHT }

    /** Atomic claim. Only one worker, ever, gets CLAIMED for (notification, channel, device). */
    public Claim claim(String notificationId, String channel, String target) {
        String key = "ntf:sent:" + notificationId + ":" + channel + ":" + target;
        Boolean won = redis.opsForValue().setIfAbsent(key, "SENDING", Duration.ofHours(24));
        if (Boolean.TRUE.equals(won)) return Claim.CLAIMED;
        String state = redis.opsForValue().get(key);
        return "SENT".equals(state) ? Claim.ALREADY_SENT : Claim.IN_FLIGHT;
    }

    public void markSent(String notificationId, String channel, String target) {
        redis.opsForValue().set("ntf:sent:" + notificationId + ":" + channel + ":" + target,
                "SENT", Duration.ofHours(24));
    }

    /** Release a claim when the send definitely did not happen, so a retry may try again. */
    public void release(String notificationId, String channel, String target) {
        redis.delete("ntf:sent:" + notificationId + ":" + channel + ":" + target);
    }
}
```

**That closes most of the window, but not all of it.** If a worker claims, sends, and crashes before `markSent`, the claim stays in `SENDING`. The redelivered message finds `IN_FLIGHT` and must decide, without knowing whether the provider accepted the first send. **This is the one place where the design has to choose between at-most-once and at-least-once, and the right answer differs by class:**

| Class | On an `IN_FLIGHT` claim older than its lease | Why |
|---|---|---|
| **CRITICAL** | **Send again** (at-least-once) | Two login codes are mildly annoying; zero means the user cannot log in |
| **TRANSACTIONAL** | Send again if the provider gives no way to check; otherwise check first | A missed "driver is outside" costs more than a duplicate |
| **BULK** | **Drop** (at-most-once) | A lost marketing message costs nothing; a duplicate one costs trust and money |

**Section 122.1's 120,000 duplicate SMS were bulk messages,** and at-most-once for bulk would have sent each exactly once or not at all, with the "not at all" limited to the handful in flight at the moment each pod died.

**Providers help where they can.** APNs and FCM both support collapse identifiers (`apns-collapse-id`, FCM's `collapse_key`), so if the same logical notification is sent twice with the same collapse identifier, a device that has not yet displayed the first shows only the latest. It is not a guarantee, but it reduces the visible effect of a duplicate push. Many SMS and email providers accept a client reference or idempotency token on their send API, and where one exists, the notification id belongs in it, exactly as Chapter 121 passed its attempt reference to the acquirer.

**Batching reduces the window further.** Committing Kafka offsets after every small batch, rather than after very large ones, bounds how much can be redelivered after a crash. And the memory limit that killed Section 122.1's pods was itself caused by batches too large to process within their memory budget.

### 122.5.8 Deep dive 3: policy, preferences, and not annoying people

Section 122.1's third and fourth failures: the bypassed opt-out and the 3 a.m. campaign.

**The policy engine is one function that every message passes through.** It decides per message and per channel: send now, defer until a time, or suppress with a reason.

```java
@Component
public class PolicyEngine {

    private final PreferenceService prefs;
    private final SuppressionService suppression;
    private final FrequencyCap caps;
    private final Clock clock;

    public PolicyEngine(PreferenceService prefs, SuppressionService suppression,
                        FrequencyCap caps, Clock clock) {
        this.prefs = prefs; this.suppression = suppression; this.caps = caps; this.clock = clock;
    }

    public Decision decide(Message m, Channel channel, Recipient r) {
        Instant now = clock.instant();

        if (m.expiresAt().isBefore(now)) {
            return Decision.suppress("expired");
        }
        // Security messages ignore marketing preferences and quiet hours, but
        // still respect hard suppression (a number that replied STOP to SMS).
        if (suppression.isSuppressed(channel, r.addressFor(channel))) {
            return Decision.suppress("suppressed:" + channel);
        }
        if (m.category() != Category.SECURITY && !prefs.allows(r.userId(), m.category(), channel)) {
            return Decision.suppress("opted_out");
        }
        if (m.priority() == Priority.BULK) {
            ZonedDateTime local = now.atZone(r.timeZone());
            if (r.quietHours().contains(local.toLocalTime())) {
                ZonedDateTime resume = r.quietHours().nextEnd(local);
                if (resume.toInstant().isAfter(m.expiresAt())) {
                    return Decision.suppress("quiet_hours_until_expiry");
                }
                return Decision.deferUntil(resume.toInstant());
            }
            if (!caps.tryConsume(r.userId(), channel, m.category())) {
                return Decision.suppress("frequency_cap");
            }
        }
        return Decision.sendNow();
    }
}

/** Quiet hours may cross midnight, e.g. 22:00 to 08:00. */
public record QuietHours(LocalTime start, LocalTime end) {
    public boolean contains(LocalTime t) {
        return start.isBefore(end)
                ? !t.isBefore(start) && t.isBefore(end)
                : !t.isBefore(start) || t.isBefore(end);
    }
    public ZonedDateTime nextEnd(ZonedDateTime local) {
        ZonedDateTime candidate = local.with(end);
        return candidate.isAfter(local) ? candidate : candidate.plusDays(1);
    }
}
```

**Four things in that code deserve attention.**

**The category decides which rules apply, and it is set by the template, not the caller.** A team cannot mark a promotion as `SECURITY` to skip opt-outs, because the template's category is reviewed when the template is created. That is how the "bulk path" bypass in Section 122.1 is made structurally impossible rather than forbidden by convention.

**The time zone is the recipient's,** taken from the device (which knows it) and falling back to the account's region. `ZoneId` handles daylight saving transitions; a fixed UTC offset does not.

**Quiet hours defer rather than drop,** unless deferring would push past the message's expiry.

**Frequency caps are per user, per channel, per category,** implemented with Chapter 62's sliding window counter in Redis: for example, at most three marketing pushes per user per day. LinkedIn's published work on its notification platform (Air Traffic Controller) goes further: it decides centrally, per member, whether a given notification is worth sending at all, aggregates related ones into one, and treats total volume per member as a budget. The insight is that every team's notification is individually reasonable and the sum is not, so the decision has to be made in one place that sees the sum.

**Aggregation is a form of policy.** Fifty likes in ten minutes become one push ("Sam and 49 others liked your photo") through a short buffering window keyed by user and type: the first event starts a timer, later events update the count, and one message is sent when the timer fires. This trades a little latency for a great deal less noise.

**Consent is stored with its source and time,** because "why did this user receive this?" must be answerable for regulators. Unsubscribe links and SMS "STOP" replies write to the suppression list directly, and the email provider's complaint feedback does too.

**Preferences are read on every message,** at up to 50,000 per second, so they are cached (Chapter 33) with explicit invalidation on change (Chapter 34). **An opt-out must take effect within seconds,** so a long TTL alone is not acceptable: the preference service publishes a change event and policy workers evict that user's cached entry.

### 122.5.9 Deep dive 4: campaigns at scale

**A campaign is a fan-out job, not a send request.** The campaign service turns "segment `seg_active_90d_eu`, 10:00 local time" into a paced stream of individual messages.

```
1. SNAPSHOT the audience at launch: the segment query runs against an analytics
   store and writes user ids to a file or table. The audience is fixed, so a
   restart does not change who receives the campaign.

2. BUCKET by time zone. Each bucket has its own send time:
   10:00 Asia/Singapore, 10:00 Europe/Berlin, 10:00 America/New_York ...

3. CHUNK each bucket into batches of ~1,000 users. Each chunk is a durable
   work item with an id: (campaign, bucket, chunk_no).

4. RELEASE chunks at the paced rate when their bucket's send time arrives.
   A chunk expands into 1,000 individual messages on the bulk topic, each
   with notification id = campaign_id + user_id, so re-expanding a chunk
   after a crash produces the SAME ids and the delivery guard drops the copies.

5. CHECK the campaign's state before every chunk. A kill switch flips it to
   CANCELLED and the next chunk is not released.
```

```java
@Component
public class CampaignPacer {

    private final CampaignRepository campaigns;
    private final ChunkRepository chunks;
    private final KafkaTemplate<String, NotificationRequest> kafka;
    private final RateLimiter limiter;   // chunks per second derived from max_rate_per_second
    private final Clock clock;

    public CampaignPacer(CampaignRepository campaigns, ChunkRepository chunks,
                         KafkaTemplate<String, NotificationRequest> kafka,
                         RateLimiter limiter, Clock clock) {
        this.campaigns = campaigns; this.chunks = chunks; this.kafka = kafka;
        this.limiter = limiter; this.clock = clock;
    }

    @Scheduled(fixedDelay = 1_000)
    public void releaseDueChunks() {
        for (Chunk chunk : chunks.dueAndUnreleased(clock.instant(), 200)) {
            Campaign c = campaigns.get(chunk.campaignId());
            if (c.state() != CampaignState.RUNNING) {
                continue;                                         // paused or killed
            }
            if (!limiter.tryAcquire()) {
                return;                                           // paced: try next tick
            }
            if (!chunks.markReleasing(chunk.id())) {
                continue;                                         // another pacer took it
            }
            for (long userId : chunk.userIds()) {
                String notificationId = c.id() + ":" + userId;  // deterministic
                kafka.send("ntf.bulk", String.valueOf(userId),
                        NotificationRequest.fromCampaign(c, userId, notificationId));
            }
            kafka.flush();
            chunks.markReleased(chunk.id());
        }
    }
}
```

**The deterministic notification id is what makes the job restartable.** If the pacer crashes halfway through a chunk, the chunk is released again, every message gets the same id it had the first time, and the delivery guard suppresses the ones already sent.

**The kill switch is not optional.** A campaign with a wrong link, a broken template, or the wrong audience must be stoppable within seconds. Because messages are released in paced chunks rather than all at once, stopping the pacer stops the campaign; the few messages already in the bulk topic drain, and workers can also check campaign state before sending for a faster stop.

**Keying Kafka messages by user id** keeps all of a user's messages on one partition, so per-user frequency caps and aggregation see that user's messages in order.

### 122.5.10 Deep dive 5: the channels

**Each channel has its own protocol, limits, and feedback, and the worker for each must speak it exactly.**

**Push to iOS: Apple Push Notification service (APNs).** An HTTP/2 connection to Apple, many requests multiplexed over it, authenticated either with a certificate or with a JWT signed by the developer's key. Apple's documentation asks that the token be refreshed no more often than every 20 minutes and no less often than every 60. Each request names the device token in the path and carries headers that matter: `apns-push-type`, `apns-priority` (10 for immediate, 5 for power-considerate delivery), `apns-expiration`, and `apns-collapse-id`.

**Push to Android: Firebase Cloud Messaging (FCM)** HTTP v1 API, authenticated with short-lived OAuth2 access tokens (Chapter 67), one message per request, with Android priority (`high` or `normal`), a TTL, and a collapse key.

**The responses are the important part,** and Section 122.1 ignored them:

```java
public SendOutcome classifyApns(int status, String reason) {
    return switch (status) {
        case 200 -> SendOutcome.ACCEPTED;
        case 410 -> SendOutcome.TOKEN_DEAD;              // "Unregistered": app removed
        case 400 -> "BadDeviceToken".equals(reason)
                        ? SendOutcome.TOKEN_DEAD          // wrong environment or garbage
                        : SendOutcome.PERMANENT_ERROR;    // our payload is wrong: fix, don't retry
        case 403 -> SendOutcome.AUTH_ERROR;              // provider token expired or invalid
        case 429 -> SendOutcome.RETRY_LATER;             // too many requests for this device
        case 500, 503 -> SendOutcome.RETRY_LATER;        // Apple's side: back off and retry
        default -> SendOutcome.PERMANENT_ERROR;
    };
}

public SendOutcome classifyFcm(int status, String errorCode) {
    return switch (errorCode == null ? "" : errorCode) {
        case "" -> status == 200 ? SendOutcome.ACCEPTED : SendOutcome.RETRY_LATER;
        case "UNREGISTERED" -> SendOutcome.TOKEN_DEAD;
        case "INVALID_ARGUMENT" -> SendOutcome.PERMANENT_ERROR;
        case "QUOTA_EXCEEDED", "UNAVAILABLE", "INTERNAL" -> SendOutcome.RETRY_LATER;
        case "SENDER_ID_MISMATCH" -> SendOutcome.TOKEN_DEAD;   // token belongs to another project
        default -> SendOutcome.PERMANENT_ERROR;
    };
}
```

**`TOKEN_DEAD` immediately invalidates the token** in `device_tokens`, so the next send for that user skips it. That single branch would have recovered Section 122.1's wasted 18%. A periodic job also expires tokens not refreshed by the app for a long period, because apps re-register their token on launch and a token silent for months usually belongs to a device that is gone.

**`RETRY_LATER` retries with exponential backoff and jitter** (Chapter 61), honouring `Retry-After` where present, and only until the message's expiry. **`PERMANENT_ERROR` does not retry,** because retrying a malformed payload a thousand times is a thousand failures.

**SMS** goes through aggregators that connect to mobile carriers. Throughput is limited per sender identity, rules differ by country (registered sender IDs, content restrictions, permitted hours), delivery receipts arrive asynchronously by callback, and every message costs money. **Two providers are mandatory for critical SMS**, with a circuit breaker per provider (Chapter 60):

```java
public SendResult sendSms(SmsMessage msg) {
    for (SmsProvider provider : routing.providersFor(msg.countryCode(), msg.priority())) {
        CircuitBreaker breaker = breakers.circuitBreaker(provider.name());
        if (!breaker.tryAcquirePermission()) {
            continue;                                      // open: skip straight to the next
        }
        long start = System.nanoTime();
        try {
            SendResult r = provider.send(msg, msg.notificationId());   // provider idempotency ref
            breaker.onSuccess(System.nanoTime() - start, TimeUnit.NANOSECONDS);
            return r;
        } catch (ProviderTimeoutException e) {
            breaker.onError(System.nanoTime() - start, TimeUnit.NANOSECONDS, e);
            // Outcome unknown. For a login code, trying the next provider is right:
            // a duplicate code is acceptable, no code is not. For bulk, stop here.
            if (msg.priority() != Priority.CRITICAL) {
                return SendResult.unknown(provider.name());
            }
        } catch (ProviderRejectedException e) {
            breaker.onError(System.nanoTime() - start, TimeUnit.NANOSECONDS, e);
            // Definitely not sent: safe to fail over for any priority.
        }
    }
    return SendResult.failed("all_providers_unavailable");
}
```

**Note the asymmetry with Chapter 121.** A payment gateway must never fail an unknown-outcome attempt over to a second acquirer, because a duplicate is a double charge. A notification service may fail an unknown-outcome login code over to a second SMS provider, because a duplicate code is harmless and a missing one locks the user out. **The same structural question has opposite answers, because the cost of a duplicate is different.** And for login codes specifically, a fallback channel (a push to an already-trusted device, a voice call) is often better still.

**Email** goes through an email service provider, and its feedback is bounces and complaints. **Hard bounces and spam complaints go to the suppression list immediately;** continuing to send to them damages the sender's reputation with inbox providers, and then legitimate email starts landing in spam for everyone. Since 2024, Google and Yahoo require bulk senders to authenticate with SPF, DKIM, and DMARC, to support one-click unsubscribe (the `List-Unsubscribe-Post` header from RFC 8058), and to keep reported spam rates low (Google's guidance is below 0.3%). Transactional and marketing mail are usually sent from separate subdomains or IP pools, so a marketing complaint spike cannot hurt password-reset deliverability: priority isolation again, at the reputation layer.

**In-app** is the one channel the platform fully controls. Every in-app notification is written to the user's inbox (the notification log doubles as the inbox store). If the user is online, the in-app writer also pushes it to the user's open connection through the WebSocket gateway (Chapter 73), found via a presence lookup of which gateway node holds that user's connection. If not, the app fetches the inbox when it next opens. Push and in-app together mean a message reaches the user whether the app is open or closed, and the in-app copy marks the push as read so the badge count stays correct.

### 122.5.11 Status, tracking, and feedback

**Every message has a lifecycle, recorded per channel:**

```
ACCEPTED -> (SUPPRESSED | DEFERRED | EXPIRED) or
ACCEPTED -> SENT (provider accepted) -> DELIVERED (receipt, where the channel offers one)
                                     -> OPENED / CLICKED (tracked)
                                     -> FAILED (permanent error, dead token, bounce)
```

**"Sent" and "delivered" are different, and dashboards must not conflate them.** APNs and FCM accepting a message means the provider will try; it says nothing about whether the device was reachable. SMS delivery receipts and email bounces arrive minutes to days later. Section 122.1's inflated delivery metric counted provider acceptance of messages to dead tokens.

**Feedback flows back through Kafka** into the feedback processor, which updates the notification log, invalidates tokens, writes suppressions, and feeds analytics. Opens and clicks come from the apps and from tracked links. **Per-template metrics** (send rate, suppression rate by reason, failure rate by provider and error, open rate) are how teams find a broken template or a provider degradation before users report it (Chapter 64).

### 122.5.12 Scaling

| Component | How it scales |
|---|---|
| Intake API | Stateless (Chapter 23), horizontally behind a load balancer |
| Topics | Partitioned by user id; partitions per priority sized to that class's throughput |
| Policy and render workers | Horizontal per consumer group; bounded by preference cache hit rate |
| Preferences | Sharded store plus cache; change events for invalidation |
| Delivery workers | Horizontal per channel, but **bounded by provider budgets**, not by CPU |
| Dedupe and caps | Redis cluster sharded by key (Chapter 35); 24 h TTLs keep it bounded |
| Notification log | Wide-column store partitioned by user; TTL for retention |
| Provider capacity | Multiple APNs and FCM connections; multiple SMS providers and sender numbers; separate email IP pools |

**The ceiling is the providers.** Adding workers beyond what provider budgets allow only builds a larger backlog. The capacity plan for a campaign is therefore a provider plan: how many messages per second each provider accepts, how much of that is reserved for critical traffic, and how long the campaign takes at the remainder.

### 122.5.13 Failure handling

| Failure | Effect without design | Handling |
|---|---|---|
| Campaign floods the pipeline | Critical messages delayed for minutes | Separate topics, pools, connections, and budgets per priority; paced campaigns |
| Worker crash after send | Duplicate notifications | Claim before send; at-least-once for critical, at-most-once for bulk |
| SMS provider outage | Nobody can log in | Second provider behind breakers; alternate channel for codes |
| Push provider errors | Retry storms | Classify responses; back off on retryable; never retry permanent errors |
| Dead tokens | Wasted capacity, false metrics | Invalidate on 410 and `UNREGISTERED`; expire silent tokens |
| Preference service down | Either send to opted-out users or send nothing | Fail closed for marketing (suppress), fail open for security messages |
| Redis (dedupe) down | Duplicate risk | Critical continues (at-least-once accepted); bulk pauses until it returns |
| Bad template or wrong audience | Millions of wrong messages | Template preview and test sends; kill switch; paced release |
| Backlog after an outage | Stale messages sent late | Expiry per message; drop rather than send stale |
| Producer retries | Duplicate requests | Idempotency key at intake |

**The preference-service row is a deliberate asymmetry.** When the system cannot check whether a user opted out, sending marketing risks a legal violation, so marketing is suppressed or deferred. A security alert is sent anyway, because security messages ignore marketing opt-outs by design and failing to warn a user about a suspicious login is worse.

## 122.6 Architecture Diagram

```mermaid
graph TB
    PROD[Producers] --> IN[Intake: auth, validate,<br/>IDEMPOTENCY KEY]
    CAMP[Campaigns: snapshot audience,<br/>bucket by TIME ZONE,<br/>paced chunks, KILL SWITCH] --> IN
    IN --> Q1[critical topic]
    IN --> Q2[transactional topic]
    IN --> Q3[bulk topic]
    Q1 --> W1[critical pool]
    Q2 --> W2[transactional pool]
    Q3 --> W3[bulk pool]
    W1 --> POL{Policy: expiry, suppression,<br/>consent, QUIET HOURS,<br/>FREQUENCY CAP, aggregation}
    W2 --> POL
    W3 --> POL
    POL --> RENDER[Render template<br/>locale, channel]
    RENDER --> GUARD[Delivery guard<br/>claim BEFORE send]
    GUARD --> PB[Provider budgets<br/>reserved for critical]
    PB --> APNS[APNs] 
    PB --> FCM[FCM]
    PB --> SMSA[SMS A]
    PB --> SMSB[SMS B]
    PB --> MAIL[Email: separate<br/>transactional and<br/>marketing pools]
    POL --> INBOX[(In-app inbox)] --> WS[WebSocket if online]
    APNS -.-> FBK[Feedback: dead tokens,<br/>bounces, complaints, receipts]
    FCM -.-> FBK
    SMSA -.-> FBK
    MAIL -.-> FBK
    FBK --> STORE[(Tokens, suppression,<br/>notification log)]
```

```
 producers ------------------+          campaigns: snapshot -> bucket by TIME ZONE
                             |                     -> paced chunks -> KILL SWITCH
                             v                               |
              INTAKE (auth, validate, idempotency key) <-----+
                             |
         +-------------------+--------------------+
         v                   v                    v
    critical topic   transactional topic     bulk topic
    critical pool    transactional pool      bulk pool        <- physically separate
         |                   |                    |
         +---------> POLICY: expiry, suppression, consent,
                     quiet hours (recipient's zone), frequency cap, aggregation
                             |
                     RENDER (template version, locale, channel)
                             |
                     DELIVERY GUARD: claim (notification, channel, device) BEFORE send
                             |      critical: at-least-once   bulk: at-most-once
                     PROVIDER BUDGETS (token buckets, critical reserved)
         +----------+--------+---------+-------------+
       APNs        FCM     SMS A     SMS B        email (txn pool | marketing pool)
         |          |        |         |             |
         +----------+--- FEEDBACK: 410/UNREGISTERED -> invalidate token
                             bounces, complaints, STOP -> suppression list
                             receipts -> notification log (SENT vs DELIVERED)

 in-app: inbox write always; WebSocket push if the user is online
```

## 122.7 Request Flow

A login code requested while a campaign is running, and a campaign message deferred by quiet hours.

```mermaid
sequenceDiagram
    participant ID as Identity service
    participant IN as Intake
    participant K as Kafka
    participant W as Critical worker
    participant P as Policy
    participant G as Delivery guard
    participant S1 as SMS provider A
    participant S2 as SMS provider B
    participant B as Bulk worker

    Note over K,B: campaign: 25,000/s flowing through the BULK topic and pool
    ID->>IN: send otp_login to u_42, CRITICAL, key login-u42-7781
    IN->>K: ntf.critical (ntf_9a)
    IN-->>ID: ACCEPTED
    K->>W: ntf_9a (critical pool: no backlog)
    W->>P: decide(ntf_9a, sms)
    P-->>W: send now (security ignores quiet hours)
    W->>G: claim(ntf_9a, sms, +4477...)
    G-->>W: CLAIMED
    W->>S1: send
    S1--xW: timeout (breaker records failure)
    Note over W: CRITICAL + unknown outcome: fail over
    W->>S2: send (same notification id as reference)
    S2-->>W: accepted
    W->>G: mark SENT
    Note over ID,S2: total ~2 s, unaffected by the campaign

    K->>B: winter_sale for u_77 (Asia/Singapore, 02:10 local)
    B->>P: decide
    P-->>B: DEFER until 08:00 local (quiet hours)
```

1. **The login code enters the critical topic,** which the campaign never touches.
2. **A dedicated pool consumes it immediately,** regardless of the bulk backlog.
3. **Policy lets security messages through** opt-outs and quiet hours, but not hard suppression.
4. **The delivery guard claims before sending,** so a redelivery cannot send it twice without a decision.
5. **An unknown outcome on a critical message fails over to the second provider,** because a duplicate code is acceptable and a missing one is not.
6. **The campaign message for a user at 2 a.m. local time is deferred to 8 a.m.,** not sent.

## 122.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Intake API | Accept and identify requests | Producer retries create duplicates | Idempotency key -> stable notification id |
| Priority topics | Isolate classes | Bulk delays critical (head-of-line) | One topic and consumer group per class |
| Worker pools | Process each class | Shared threads exhausted by bulk | Separate pools, sized per class |
| Provider budgets | Share provider limits | Bulk consumes the whole limit | Token bucket per provider per class; critical reserved |
| Expiry | Drop stale messages | Dead login codes sent late | Per-message expiry checked before send |
| Policy engine | Consent, quiet hours, caps | Bypass path; wrong time zone | Single mandatory step; template-defined category; recipient's `ZoneId` |
| Preference cache | Fast policy lookups | Opt-out ignored for hours | Change events invalidate cached entries |
| Delivery guard | Prevent duplicate sends | Redelivery after crash | Atomic claim per notification, channel, device |
| Campaign pacer | Fan out audiences | Wall of messages; unstoppable campaign | Snapshot, time-zone buckets, paced chunks, kill switch |
| Push workers | APNs and FCM | Dead tokens retried forever | Classify responses; invalidate on 410 and `UNREGISTERED` |
| SMS workers | Carrier delivery | Single provider outage | Two providers, breakers, failover rules per class |
| Email workers | Inbox delivery | Reputation damage | Suppress bounces and complaints; separate pools; one-click unsubscribe |
| In-app writer | Inbox and live display | Badge counts out of sync | Inbox as source of truth; read state shared with push |
| Feedback processor | Close the loop | Metrics count sends as deliveries | Separate SENT and DELIVERED; per-template dashboards |

## 122.9 Production Example

**Netflix's Rapid Event Notification System (RENO)**, described on the Netflix Tech Blog in 2022, is a close match to Section 122.5.6. It handles events that must reach Netflix applications on many device types, uses separate queues segmented by priority so that high-priority events are not delayed by lower-priority ones, and combines pushing to always-connected devices with letting other devices pull on their next contact. It is a public example of isolation being built into the queue topology rather than expressed as a field.

**LinkedIn's Air Traffic Controller (ATC)**, described on the LinkedIn Engineering blog, is the reference for Section 122.5.8's central decision-making. Rather than letting each product team decide when to notify a member, ATC sits between all producers and all channels and decides, per member, whether to send, when, through which channel, and whether to aggregate, with explicit limits on volume. The problem it was built to solve is exactly the one where every individual notification is reasonable and the total is not.

**Uber's real-time push platform (RAMEN)**, described on the Uber Engineering blog, covers the in-app side of Section 122.5.10: keeping a persistent connection to the app so messages arrive immediately when it is open, with delivery acknowledgements and retries, and Uber later wrote about moving it to gRPC bidirectional streaming. It shows how much engineering sits behind "show it in the app if they are online".

**Apple's and Google's own documentation** for APNs and FCM is the authoritative source for Section 122.5.10's headers, authentication, payload limits, and error codes, and both explicitly instruct senders to stop sending to tokens reported as unregistered. **Google's and Yahoo's 2024 bulk sender requirements** are the current rules for marketing email at scale.

## 122.10 Advantages

- **Critical messages are delivered on time regardless of other traffic,** because isolation extends from queue to provider budget.
- **One policy step enforces consent, quiet hours, and frequency caps for every team,** so compliance does not depend on every producer remembering.
- **Duplicates are prevented before the send,** with the delivery semantics chosen per class.
- **Campaigns are paced, time-zone aware, restartable, and stoppable.**
- **Provider feedback keeps the system clean:** dead tokens and bad addresses stop costing capacity and reputation.
- **Multiple providers per channel turn provider outages into failovers.**
- **Producers address users, not devices,** and the platform handles channels, tokens, and preferences once.

## 122.11 Limitations

- **Exactly-once delivery is impossible;** the design chooses where to accept duplicates and where to accept loss.
- **Provider limits cap throughput** no matter how many workers are added.
- **Delivery confirmation is weak:** push providers report acceptance, not display, and receipts are channel dependent and delayed.
- **The policy step adds latency and a dependency** to every message.
- **Quiet hours and time zones depend on knowing where the user is,** which is sometimes wrong.
- **Aggregation and deferral trade freshness for less noise.**
- **Multiple providers multiply integration and testing work,** and their semantics differ.
- **Regulation varies by country and changes,** so policy is never finished.

## 122.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Separate topics and pools per priority | Critical latency independent of bulk | More infrastructure to size and run | Campaigns delay login codes |
| Reserved provider budget for critical | Critical always has capacity | Bulk slower at peak | Bulk consumes the provider limit |
| Per-message expiry | No stale messages | Some messages dropped after outages | Dead codes and outdated alerts arrive late |
| Claim before send | Redeliveries do not duplicate | A Redis dependency and lookup per send | Every consumer crash duplicates a batch |
| At-least-once for critical | Codes always arrive | Occasional duplicate code | Users locked out after a crash |
| At-most-once for bulk | No duplicate marketing | Occasional lost marketing message | Duplicates billed and resented |
| Central policy engine | Consistent consent and caps | A shared dependency on the hot path | Each team bypasses or reimplements rules |
| Quiet hours in local time | Users not woken | Deferred delivery; time zone data required | 3 a.m. discount codes |
| Frequency caps and aggregation | Users keep notifications enabled | Some messages never sent | Users disable notifications entirely |
| Second SMS provider | Survives provider outages | Cost, integration, routing logic | Login fails during an outage |
| Paced campaigns | Steady load; stoppable | Campaigns take longer | A wall of messages and no way to stop it |

The trade at the centre: **you send fewer messages, later, and occasionally twice or not at all, in exchange for the messages that matter arriving promptly and the user still being willing to receive them.** A notification system optimised for volume trains its users to switch it off.

## 122.13 Common Mistakes

- **One queue for all priorities,** so a campaign delays login codes.
- **A priority field in a shared queue** instead of physical isolation.
- **A bulk path that skips the policy check.**
- **Scheduling campaigns in the server's time zone.**
- **No expiry,** so outages end with a burst of stale messages.
- **Committing offsets after sending without a claim,** so every crash duplicates a batch.
- **The same delivery semantics for login codes and marketing.**
- **Ignoring provider responses,** sending forever to dead tokens and bounced addresses.
- **Retrying permanent errors.**
- **One SMS provider for login codes.**
- **Counting provider acceptance as delivery.**
- **Sending marketing and transactional email from the same domain and IPs.**
- **Long preference cache TTLs,** so opt-outs take hours to apply.
- **Unstoppable campaigns,** with no kill switch and no pacing.
- **Addressing devices instead of users,** pushing token management onto every producer.

## 122.14 Interview Questions

1. Design a notification service for 150 million users across push, SMS, email, and in-app. Where are the bottlenecks?
2. A marketing campaign delays login codes. How do you prevent it, at every layer?
3. How do you avoid sending the same notification twice when workers crash?
4. Should a login code be delivered at-least-once or at-most-once? A marketing message?
5. How do you send a campaign at 10:00 local time to users in every time zone?
6. How would you stop a campaign that is sending the wrong message to 30 million users?
7. What do you do when APNs returns 410 for a token?
8. The SMS provider times out on a login code. Do you try another provider? Would you make the same choice for a payment?
9. How do you enforce opt-outs within seconds when preferences are cached?
10. How do you stop the platform from overwhelming users with notifications from forty teams?
11. What is the difference between sent and delivered, and why does it matter?
12. Estimate the throughput needed for a 30 million user campaign in 20 minutes, and say what actually limits it.

## 122.15 Production Best Practices

- **Address users, not devices;** let the platform resolve channels and tokens.
- **Require an idempotency key at intake** and derive a stable notification id from it.
- **Isolate priorities physically:** separate topics, consumer groups, worker pools, provider connections, and provider budgets.
- **Reserve provider capacity for critical traffic;** let critical borrow from bulk, never the reverse.
- **Give every message an expiry** and drop expired messages rather than sending them.
- **Route every message through one policy engine,** with categories fixed by the template.
- **Evaluate quiet hours in the recipient's time zone** with full time zone rules.
- **Cap frequency per user, channel, and category,** and aggregate bursts of similar events.
- **Claim before sending;** choose at-least-once for critical and at-most-once for bulk explicitly.
- **Pass the notification id to providers** as a reference or collapse identifier where supported.
- **Classify every provider response;** invalidate dead tokens, suppress bounces and complaints, never retry permanent errors.
- **Run two providers for critical SMS** behind circuit breakers, with an alternate channel for codes.
- **Separate transactional and marketing email** by subdomain and IP pool; authenticate with SPF, DKIM, DMARC; support one-click unsubscribe.
- **Snapshot campaign audiences, bucket by time zone, release paced chunks with deterministic ids,** and keep a kill switch.
- **Track SENT and DELIVERED separately** and monitor per template and per provider.

## 122.16 Summary

A notification service sits between dozens of producing teams and a handful of third-party providers, and its job is to deliver the right message, on the right channel, at the right time, exactly once where possible, and not at all where the user has said no. Section 122.1's version one delayed login codes by twenty-two minutes behind a marketing campaign, sent 120,000 SMS two or three times after worker crashes, messaged 260,000 users who had opted out, woke two million people at night, wasted a fifth of its push capacity on dead tokens, and stopped all SMS logins during a provider outage.

**Priority isolation must be physical and must extend all the way to the provider.** Critical, transactional, and bulk messages travel on separate topics, are processed by separate worker pools over separate provider connections, and draw on separate shares of each provider's rate budget, with critical traffic reserved capacity it can always use. Every message carries an expiry so that after an outage, stale messages are dropped rather than sent. Campaigns enter the bulk class at a paced rate rather than as a wall.

**Duplicates are prevented before the send,** because a notification cannot be taken back. An atomic claim per notification, channel, and device means a redelivered message finds the claim and does not send blindly. Where a crash leaves the outcome unknown, the system decides per class: login codes are retried and may arrive twice, because a missing code locks the user out, while marketing is dropped, because a lost promotion costs nothing and a duplicate costs money and goodwill. The same reasoning lets a critical SMS fail over to a second provider after a timeout, which is the opposite of what a payment gateway must do, because the cost of a duplicate is different.

**Every message passes through one policy engine,** which checks expiry, hard suppression, consent, quiet hours in the recipient's own time zone, and frequency caps, with the message's category fixed by its reviewed template so no team can bypass the rules. Preferences are cached but invalidated by change events so opt-outs apply within seconds. Aggregation and caps reflect a principle that LinkedIn's notification platform made explicit: each team's notification is reasonable on its own, and only a central decision can see that the sum is not.

**Finally, the channels are only as good as the feedback the system reads from them.** Dead push tokens are invalidated the moment APNs or FCM reports them, bounces and complaints go to a suppression list, sent and delivered are tracked separately, and critical SMS runs on two providers behind circuit breakers. Campaigns are snapshotted, bucketed by time zone, released in paced chunks with deterministic ids so they can be restarted safely, and kept behind a kill switch, because the one certainty about a thirty-million-user send is that eventually one will go out wrong.

## 122.17 Quick Revision Notes

- **Address users, not devices.** Idempotency key at intake -> stable notification id.
- **Three classes:** CRITICAL (seconds; useless late), TRANSACTIONAL (under a minute), BULK (minutes to hours).
- **Isolation is physical:** topics, consumer groups, pools, provider connections, **provider budgets**. Critical reserved.
- **Every message has an EXPIRY.** Drop stale messages; never send a dead login code.
- **One policy engine for everyone:** expiry, suppression, consent, **quiet hours in the recipient's `ZoneId`**, frequency caps, aggregation.
- **Category comes from the template,** so no team can bypass consent.
- **Opt-outs apply in seconds:** cache plus change-event invalidation.
- **Claim before send** (`SET NX` per notification, channel, device).
- **Unknown outcome: CRITICAL -> at-least-once; BULK -> at-most-once.**
- **Critical SMS: two providers, breakers, failover even on timeout** (opposite of payments, because duplicates are cheap here).
- **APNs 410 / FCM `UNREGISTERED` -> invalidate the token immediately.** Never retry permanent errors.
- **Campaigns:** snapshot audience, bucket by time zone, paced chunks, **deterministic ids**, **kill switch**.
- **Email:** suppress bounces and complaints, separate transactional and marketing pools, SPF/DKIM/DMARC, one-click unsubscribe.
- **SENT is not DELIVERED.**
- **Throughput ceiling = provider limits,** not worker count.

## 122.18 Mini Quiz

1. Why does a `priority` field inside a single shared queue not fix Section 122.1's delayed login codes?
2. A worker sends a batch and crashes before committing its offsets. What happens without a delivery guard, and what does the guard change?
3. Why should a login code and a marketing message make opposite choices when a send's outcome is unknown?
4. A campaign is scheduled for 10:00 and users span every time zone. How should it be delivered?
5. Why must APNs 410 responses be acted on immediately?
6. A critical SMS times out at provider A. Why is failing over to provider B right here, when Chapter 121 forbids the equivalent for payments?
7. Thirty million campaign messages go out with a broken link. What in the design limits the damage?

**Answers**

1. Because the critical message has to reach a worker before anyone can look at its priority field, and in a single queue it is behind thirty million bulk messages that are consumed in order. A priority field can change what a worker does with a message once it is dequeued, but it cannot make the message jump the queue, so the login code still waits for the backlog to drain. Queues that support priority internally help only partly, because the workers and the provider connections downstream remain shared and saturated by bulk. The fix is physical isolation: a separate topic, a separate consumer group and worker pool, separate provider connections, and a reserved share of each provider's rate limit, so critical traffic never shares a resource with a campaign anywhere along the path.

2. Without a guard, the uncommitted batch is redelivered to another worker, which sends every message in it again, and if that worker also crashes the batch is sent a third time; this is Section 122.1's 120,000 duplicate SMS. The guard makes each send conditional on an atomic claim keyed by notification, channel, and device. On redelivery, messages whose claims are marked `SENT` are skipped outright, and only those whose claims are still `SENDING`, the few in flight at the moment of the crash, are ambiguous. That turns a whole batch of certain duplicates into a handful of messages that need an explicit decision, made per priority class.

3. Because the costs of the two possible mistakes are reversed. For a login code, a duplicate means the user receives two codes and uses one, a minor annoyance, while a lost code means the user cannot log in at all, so the right policy is at-least-once: when in doubt, send again. For a marketing message, a lost message costs essentially nothing, while a duplicate annoys the user, costs money on paid channels, and makes them more likely to opt out, so the right policy is at-most-once: when in doubt, do not send. Exactly-once is not available, because a timed-out provider call genuinely might or might not have delivered, so the system must choose which error to risk, and the answer depends on the message.

4. In each recipient's local time, which means the campaign service snapshots the audience, groups users into buckets by time zone, and releases each bucket's chunks when it is 10:00 in that zone, so the campaign rolls around the world over a day rather than going out at one instant. Each user's time zone should come from their device where possible, falling back to account data, and be handled with full time zone rules so daylight saving transitions are correct. Quiet hours in the policy engine provide a second layer: a user whose time zone was wrong, or who has set narrower hours, has the message deferred to the end of their quiet period rather than delivered in the middle of the night.

5. Because a 410 means Apple has determined the token is no longer valid for the app, typically because the app was removed from the device, and every further send to it is wasted. Left unhandled, dead tokens accumulate as users change phones and uninstall apps, until a significant fraction of push capacity, 18% in Section 122.1, goes to devices that do not exist, while metrics that count provider acceptance overstate reach. Apple's documentation tells senders to stop sending to such tokens. Invalidating the token on the response, combined with expiring tokens that the app has not re-registered for a long time, keeps the token table accurate and the capacity spent on real devices.

6. Because the cost of the possible duplicate is what decides it. If provider A did deliver the code and provider B delivers another, the user receives two login codes, which is harmless; if provider A did not deliver and the system does not fail over, the user cannot log in, which is a real failure. So for a critical code, failing over on an unknown outcome is right. In a payment gateway, a duplicate authorisation charges or holds the customer's money twice, which is far worse than a short delay while the original's outcome is established by inquiry, so an unknown attempt must stay with its original acquirer. The structural question, whether to retry elsewhere when you do not know if the first attempt worked, is the same; the answer flips because the price of a duplicate flips.

7. Several layers. Templates are previewed and test-sent before a campaign can launch, which catches many broken links before any user sees them. The campaign is released in paced chunks rather than all at once, so when the first reports arrive only a fraction of the audience has been reached, and the kill switch stops further chunks from being released within seconds, while workers checking campaign state before sending stop much of what is already queued. Bucketing by time zone means most of the world has not yet reached its send time. And because chunks carry deterministic notification ids, a corrected campaign can be sent to exactly the users who received the broken one without duplicating it to anyone else.

## 122.19 Hands-on Exercise

**Part 1: reproduce head-of-line blocking.** Build a single Kafka topic with one consumer group and a simulated provider that accepts 1,000 messages per second. Enqueue 100,000 bulk messages, then one critical message, and measure its latency.

**Part 2: isolate.** Split into three topics, three consumer groups, and three provider token buckets with a reserved critical share. Repeat Part 1 and confirm critical latency is unaffected by the bulk backlog.

**Part 3: duplicate on crash.** Make a consumer that sends a batch and is killed before committing. Count duplicates. Add the delivery guard and repeat, then implement the per-class decision for `IN_FLIGHT` claims and confirm critical messages are re-sent and bulk messages are dropped.

**Part 4: quiet hours.** Implement the policy engine with `ZoneId` quiet hours that cross midnight. Test with users in Asia/Kolkata, Europe/London, and America/Los_Angeles, including a date on which daylight saving changes.

**Part 5: frequency caps and aggregation.** Add a sliding window cap of three marketing messages per user per day. Then aggregate likes within a 60-second window into one message and confirm the count is correct.

**Part 6: dead tokens.** Build a fake APNs that returns 410 for a configurable fraction of tokens. Run sends with and without response handling for a simulated month of daily campaigns, and compare wasted sends.

**Part 7: provider failover.** Put two fake SMS providers behind Resilience4j circuit breakers. Make provider A time out, and confirm critical messages fail over while bulk messages report unknown. Then make provider A reject definitively and confirm both fail over.

**Part 8: run a campaign.** Implement the pacer with time-zone buckets, chunked release, deterministic ids, and a kill switch. Launch to a synthetic audience of one million users, kill it halfway, restart it, and confirm no user receives the message twice.

## 122.20 Further Reading

- Netflix Tech Blog, "Rapid Event Notification System at Netflix", for priority-segmented queues and hybrid push and pull.
- LinkedIn Engineering, posts on Air Traffic Controller and member-first notifications, for central volume and relevance decisions.
- Uber Engineering, "Uber's Real-Time Push Platform" and its follow-up on moving to gRPC, for in-app delivery over persistent connections.
- Apple Developer Documentation, "Sending notification requests to APNs" and "Handling notification responses from APNs".
- Firebase Documentation, FCM HTTP v1 API reference and error codes, and guidance on managing registration tokens.
- Google's email sender guidelines and Yahoo's sender requirements (2024), and RFC 8058 on one-click unsubscribe.
- Kafka documentation on consumer groups, offset commits, and delivery semantics.
- Chapter 20 for idempotency, Chapter 53 for Kafka, Chapter 55 for pub/sub fan-out, Chapter 60 for circuit breakers, Chapter 61 for retries, Chapter 62 for token buckets and sliding windows, Chapter 73 for WebSockets, Chapter 105 for the news feed fan-out these notifications often accompany, and Chapter 121 for the opposite answer to the failover question.

---

**Next chapter: Chapter 123, Distributed Cache.** The component that nearly every case study so far has leaned on, designed from the inside: how keys are placed across nodes, how replicas and hot keys are handled, and what happens to the systems above it when a cache node disappears.
