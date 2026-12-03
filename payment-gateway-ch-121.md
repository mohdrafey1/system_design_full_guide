# Chapter 121: Payment Gateway and the Stripe Flow

## 121.1 Problem Statement

A payment gateway serves three thousand online merchants and processes about two million card payments a day. It sits where Stripe, Adyen, and Braintree sit: merchants call its API, and it talks to acquiring banks, which talk to the card networks, which talk to the customer's bank. Version one was built quickly and worked well, until the Friday after Thanksgiving.

**About 8,000 customers are charged twice.** Mobile checkouts on congested networks time out at the client after ten seconds, while the gateway's call to the acquirer completes successfully a second later. The app shows "payment failed, try again". The customer taps again, the app sends a new request, and the gateway, seeing a new request, charges again. **0.4% of two million is eight thousand double charges in one day,** each one a support ticket and many of them a dispute.

**About 1,200 customers have money held for orders that "failed".** The gateway's call to an acquirer times out after thirty seconds, so it marks the payment failed and tells the merchant. The issuer had in fact approved it. The customer's available balance drops by the order amount for a week, and many of them, told it failed, pay again.

**3,400 captures are submitted twice.** A nightly batch job that captures authorised payments crashes halfway through, and an operator reruns it from the start.

**At month end, merchant balances disagree with the bank by $41,700.** Each merchant's balance is a single column, updated in place on every charge, refund, and fee. Some updates were applied twice and some lost in a race. Nobody can say which transactions caused the gap, because the history that would explain it was overwritten one `UPDATE` at a time.

**And 18,000 paid orders are never shipped.** One large merchant's webhook endpoint was down for six hours. The gateway retried three times over five minutes, then gave up. The money was taken; the merchant never heard about it.

**Every one of these is the same lesson in a different place: in payments, "I don't know what happened" is a normal outcome, not an exception, and the system must be designed so that every unknown is eventually resolved to exactly one truth, recorded permanently, and told to everyone who needs to know.**

## 121.2 Why This Problem Exists

**Money moves through systems you do not control.** A single card payment crosses the merchant's server, the gateway, an acquirer, a card network, and the issuing bank. Each has its own timeouts, its own retries, and its own outages. A timeout anywhere in that chain means the outcome is unknown, not that it failed. This is Chapter 11's lost acknowledgement with real money attached.

**Retries are guaranteed, and so are duplicates.** Clients retry because networks fail; batch jobs are rerun because machines crash. Without idempotency (Chapter 20), every retry is a potential second charge.

**Card payments happen in phases, days apart.** Authorisation reserves funds in seconds. Capture claims them later, sometimes days later. Clearing and settlement move actual money in batches, a day or more after that. A payment is therefore a long-running state machine, not a request, and every phase can fail independently.

**Money must be conserved.** A cent cannot appear or vanish. Mutable balance columns make that unverifiable, because the evidence is destroyed on every update. Accountants solved this five hundred years ago with double-entry bookkeeping, and software that ignores it rediscovers why.

**The merchant learns asynchronously.** Many outcomes (a delayed bank debit, a 3D Secure challenge, a dispute filed weeks later) arrive long after the API call returned. The only way to tell the merchant is to call them, and their endpoint is a system you control even less than the acquirer.

**And regulation shapes the architecture.** PCI DSS governs any system that stores, processes, or transmits card numbers. Every service that touches a raw card number is in audit scope, so the design works hard to make that set of services as small as possible.

## 121.3 Real World Analogy

**Checking into a hotel.** The receptionist takes your card and places a hold for the room plus incidentals. Nothing has been charged; your bank has simply set aside that amount. That is **authorisation**.

At checkout, the hotel charges the actual amount: perhaps less than the hold, because you never touched the minibar. That is **capture**, and capturing less than was authorised is normal. If you cancel before checkout, the hold is released: that is a **void**, and it is cheaper and cleaner than charging you and refunding.

A few days later the charge appears on your statement and the hotel's bank account receives the money, minus the card fees. That is **clearing and settlement**, and it happens in a nightly batch, not at the moment of checkout.

**The hotel's accountant keeps a double-entry ledger.** Every movement is recorded as money leaving one account and arriving at another, the two always equal, and nothing is ever erased: a mistake is corrected by a new, reversing entry. At month end she compares her ledger against the bank statement line by line. That is **reconciliation**, and it is how she finds the one charge the night porter entered twice.

**And the folio number on your bill** is the idempotency key. When you ask at the desk "did my payment go through?", they look up the folio, not your face. Two requests about the same folio are the same request.

## 121.4 Simple Explanation

**Six parties take part in a card payment:**

```
CUSTOMER  ->  MERCHANT  ->  GATEWAY (us)  ->  ACQUIRER  ->  CARD NETWORK  ->  ISSUER
(cardholder)  (the shop)    (Stripe-like)     (merchant's   (Visa,          (customer's
                                              bank or        Mastercard)     bank)
                                              processor)
```

**And five phases, at very different speeds:**

```
TOKENISE    card number -> token, in the browser, never touching the merchant   ms
AUTHORISE   issuer approves and HOLDS the funds                                  ~1 s
CAPTURE     merchant claims the held funds (now, or later, or partially)         ms to days
SETTLE      networks clear the day's captures; money moves between banks         1 to 3 days
PAY OUT     gateway sends the merchant its balance, minus fees                   on a schedule
```

**The system makes four promises, and every component exists to keep one of them:**

| Promise | Mechanism | Section 121.1 failure it prevents |
|---|---|---|
| **Never charge twice** | Idempotency keys, end to end, including to the acquirer | 8,000 double charges, 3,400 double captures |
| **Never lose a cent** | Immutable double-entry ledger | The $41,700 month-end gap |
| **Never leave an outcome unknown** | Explicit state machine, status inquiry, reconciliation | 1,200 "failed" payments that succeeded |
| **Always tell the merchant** | Transactional outbox, signed webhooks, retries for days | 18,000 unshipped orders |

## 121.5 Technical Deep Dive

### 121.5.1 Requirements

**Functional requirements** (Chapter 5):

- Merchants create a payment for an amount and currency, and confirm it with a payment method collected on the customer's device.
- Support card payments with authorise-and-capture (immediate or delayed, full or partial), voids, and full or partial refunds.
- Support Strong Customer Authentication (3D Secure) when the issuer or regulation requires it.
- Record every money movement in a ledger; compute merchant balances and pay them out on a schedule.
- Notify merchants of every state change via webhooks; let them query any object's current state.
- Handle disputes (chargebacks) raised by issuers.
- Reconcile internal records against acquirer settlement reports and bank statements daily.

**Non-functional requirements** (Chapter 6):

| Property | Target | Why |
|---|---|---|
| Correctness | **Zero double charges; ledger always balances** | Money errors are not bugs, they are incidents |
| Durability | **RPO = 0 for committed payment state and ledger** | A lost capture record is lost money (Chapter 12) |
| Availability | **99.99%** for the payment API | Every minute of downtime is lost sales for every merchant |
| Latency | Gateway overhead **p99 under 200 ms**, excluding the acquirer round trip | The acquirer and issuer add 300 ms to several seconds on their own |
| Consistency | **Strong** for payment state and ledger (Chapter 19) | Two readers must never see different answers to "was this captured?" |
| Security | PCI DSS compliance; minimal scope | Card data is regulated and a breach ends the business |
| Auditability | Every change attributable and permanent; retained for years | Regulators, auditors, and disputes require it |

**This is a CP system in Chapter 14's terms.** Under a partition, the gateway refuses to process a payment rather than risk recording it inconsistently. The opposite choice, accepting writes on both sides and reconciling later, is exactly what produces double spends.

### 121.5.2 Back of the envelope

Using Chapters 75 to 79. The design target is ten times Section 121.1's volume, so the architecture has headroom.

**Traffic:**

```
Payments per day:                20 million
Average payment TPS:             20M / 86,400 = ~230
Peak (Black Friday, ~10x avg):   ~2,300, design for 5,000

API calls per payment:           ~5 (create, confirm, capture, retrieve x2)
API QPS at peak:                 5,000 x 5 = 25,000

Acquirer calls per payment:      ~2 (authorise, capture), plus refunds and voids
Acquirer calls at peak:          ~10,000/s, spread across several acquirers
```

**Ledger writes:**

```
Ledger entries per payment:      ~6 (capture: 3, settlement and payout share: ~3)
Entries per day:                 120 million
At peak:                         ~30,000 entries/s

Each entry ~200 bytes -> 24 GB/day of ledger, ~9 TB/year
```

**Storage, all objects:**

```
Payment intent + attempts        ~3 KB
Ledger entries                   ~1.2 KB
Events (~3 per payment)          ~6 KB
Idempotency record (24 h)        ~2 KB, then deleted
                                 --------
~12 KB per payment x 20M = ~240 GB/day = ~90 TB/year

Financial records are retained for years (seven is a common rule),
so the design needs hot storage for recent months and a cheaper,
still-queryable archive for the rest.
```

**Webhooks:**

```
Events per payment:              ~3 (created, succeeded, captured, ...)
Endpoints per merchant:          ~1.2 on average
Deliveries per day:              20M x 3 x 1.2 = 72 million
Average:                         ~830/s, peak ~8,000/s
A merchant endpoint that is down accumulates a backlog for hours.
```

**What the numbers say:** payment volume is modest for a database; **the difficulty is not throughput but correctness under failure.** A few thousand transactions per second fit comfortably in a sharded relational database with synchronous replication, which is what the correctness requirements demand anyway.

### 121.5.3 The Stripe flow, and the API

Stripe's PaymentIntents API is the clearest public model of a modern card flow, and this design follows its shape.

**Step 1: the merchant's server creates an intent.** The amount is decided server-side, never by the browser.

```http
POST /v1/payment_intents
Authorization: Bearer sk_live_...
Idempotency-Key: order_8812_create
Content-Type: application/x-www-form-urlencoded

amount=10000&currency=usd&capture_method=manual&metadata[order_id]=8812
```

```json
{
  "id": "pi_3Px9",
  "object": "payment_intent",
  "amount": 10000,
  "currency": "usd",
  "status": "requires_payment_method",
  "capture_method": "manual",
  "client_secret": "pi_3Px9_secret_Zk2..."
}
```

**Amounts are integers in the currency's minor unit.** 10000 is $100.00. Floating point never touches money, because 0.1 + 0.2 is not 0.3 in binary, and a payment system that loses a fraction of a cent per transaction loses real money at scale. Currencies differ in exponent (the yen has none, some dinars have three), so the exponent is looked up per currency, never assumed to be two.

**Step 2: the browser collects the card and confirms, using the `client_secret`.** The card number goes from the customer's browser, via the gateway's hosted fields or script, straight to the gateway. It never touches the merchant's server, which is what keeps the merchant almost entirely out of PCI scope.

**Step 3: authorisation, and possibly authentication.** If the issuer requires 3D Secure, the intent moves to `requires_action` and the browser shows the bank's challenge. Once passed, the gateway sends the authorisation to the acquirer.

**Step 4: capture.** With `capture_method=manual`, the intent waits in `requires_capture` until the merchant captures, for example when the order ships:

```http
POST /v1/payment_intents/pi_3Px9/capture
Idempotency-Key: order_8812_capture
amount_to_capture=8500
```

**Step 5: webhooks** tell the merchant's server about every transition, and **the merchant fulfils on the webhook, not on the browser redirect**, because the customer may close the tab before the redirect happens.

**The state machine** (these are the published PaymentIntent statuses):

```mermaid
stateDiagram-v2
    [*] --> requires_payment_method
    requires_payment_method --> requires_confirmation: payment method attached
    requires_confirmation --> requires_action: 3DS needed
    requires_confirmation --> processing: sent to acquirer
    requires_action --> processing: customer authenticated
    requires_action --> requires_payment_method: authentication failed
    processing --> requires_capture: authorised (manual capture)
    processing --> succeeded: authorised and captured
    processing --> requires_payment_method: declined
    requires_capture --> succeeded: captured
    requires_capture --> canceled: voided or authorisation expired
    requires_payment_method --> canceled
    succeeded --> [*]
    canceled --> [*]
```

```
requires_payment_method --attach--> requires_confirmation
        ^                                   |
        | declined / 3DS failed             +--> requires_action --(3DS ok)--+
        |                                   |                                |
        +------------------------------ processing <-------------------------+
                                            |
                          +-----------------+-----------------+
                          | automatic capture                 | manual capture
                          v                                   v
                      succeeded  <------ capture ------  requires_capture
                                                              |
                                                  void / auth expiry
                                                              v
                                                          canceled
```

**`processing` is where unknowns live.** A payment whose acquirer call timed out stays in `processing` until the truth is established. It is never moved to `requires_payment_method` (failed) on a timeout, which is Section 121.1's 1,200-customer mistake.

**The state machine is enforced in the database, not only in code.** Every transition is a conditional update that names the state it expects to leave:

```java
public enum PaymentStatus {
    REQUIRES_PAYMENT_METHOD, REQUIRES_CONFIRMATION, REQUIRES_ACTION,
    PROCESSING, REQUIRES_CAPTURE, SUCCEEDED, CANCELED;

    private static final Map<PaymentStatus, Set<PaymentStatus>> ALLOWED = Map.of(
        REQUIRES_PAYMENT_METHOD, EnumSet.of(REQUIRES_CONFIRMATION, CANCELED),
        REQUIRES_CONFIRMATION,   EnumSet.of(REQUIRES_ACTION, PROCESSING, CANCELED),
        REQUIRES_ACTION,         EnumSet.of(PROCESSING, REQUIRES_PAYMENT_METHOD, CANCELED),
        PROCESSING,              EnumSet.of(REQUIRES_CAPTURE, SUCCEEDED, REQUIRES_PAYMENT_METHOD),
        REQUIRES_CAPTURE,        EnumSet.of(SUCCEEDED, CANCELED),
        SUCCEEDED,               EnumSet.noneOf(PaymentStatus.class),
        CANCELED,                EnumSet.noneOf(PaymentStatus.class));

    public boolean canMoveTo(PaymentStatus next) {
        return ALLOWED.get(this).contains(next);
    }
}

@Repository
public class PaymentIntentRepository {
    private final JdbcTemplate jdbc;

    public PaymentIntentRepository(JdbcTemplate jdbc) { this.jdbc = jdbc; }

    /** Compare-and-set: succeeds only if the row is still in the expected state. */
    public boolean transition(String id, PaymentStatus from, PaymentStatus to) {
        if (!from.canMoveTo(to)) {
            throw new IllegalStateException(from + " -> " + to + " is not a legal transition");
        }
        int rows = jdbc.update("""
            UPDATE payment_intents
               SET status = ?, version = version + 1, updated_at = now()
             WHERE id = ? AND status = ?
            """, to.name(), id, from.name());
        return rows == 1;   // 0 means someone else moved it first: re-read, do not proceed
    }
}
```

**The `WHERE status = ?` is what makes Section 121.1's double capture impossible.** The rerun batch job's second capture finds the intent already `SUCCEEDED`, the update matches zero rows, and the job moves on without calling the acquirer.

### 121.5.4 Data model

```sql
CREATE TABLE payment_intents (
    id                 TEXT PRIMARY KEY,               -- pi_...
    merchant_id        BIGINT NOT NULL,
    amount_minor       BIGINT NOT NULL CHECK (amount_minor > 0),
    amount_captured    BIGINT NOT NULL DEFAULT 0,
    currency           CHAR(3) NOT NULL,
    status             TEXT NOT NULL,
    capture_method     TEXT NOT NULL,                  -- automatic | manual
    payment_method_id  TEXT,                           -- token, never a card number
    version            BIGINT NOT NULL DEFAULT 0,
    created_at         TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at         TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- One row per call to an acquirer. The id is OUR reference, sent to the
-- acquirer, so a retry of the same attempt is recognised on their side too.
CREATE TABLE payment_attempts (
    id                 TEXT PRIMARY KEY,               -- att_..., sent as merchant reference
    intent_id          TEXT NOT NULL REFERENCES payment_intents(id),
    kind               TEXT NOT NULL,                  -- authorize | capture | void | refund
    acquirer           TEXT NOT NULL,
    amount_minor       BIGINT NOT NULL,
    outcome            TEXT NOT NULL,                  -- pending | approved | declined | unknown
    acquirer_ref       TEXT,                           -- their id, once known
    decline_code       TEXT,
    created_at         TIMESTAMPTZ NOT NULL DEFAULT now(),
    resolved_at        TIMESTAMPTZ
);

CREATE TABLE idempotency_keys (
    merchant_id        BIGINT NOT NULL,
    key                TEXT NOT NULL,
    request_fingerprint TEXT NOT NULL,                 -- hash of method + path + params
    recovery_point     TEXT NOT NULL,                  -- started | attempt_created | finished
    locked_until       TIMESTAMPTZ,
    response_code      INT,
    response_body      JSONB,
    created_at         TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (merchant_id, key)
);

-- Transactional outbox (Chapter 52): written in the SAME transaction
-- as the state change it describes.
CREATE TABLE events (
    id                 TEXT PRIMARY KEY,               -- evt_...
    merchant_id        BIGINT NOT NULL,
    type               TEXT NOT NULL,                  -- payment_intent.succeeded, ...
    object_id          TEXT NOT NULL,
    payload            JSONB NOT NULL,
    created_at         TIMESTAMPTZ NOT NULL DEFAULT now(),
    dispatched         BOOLEAN NOT NULL DEFAULT false
);
```

The ledger tables are in Section 121.5.7.

**Sharding** (Chapter 42): every table above is keyed by merchant, so a merchant's intents, attempts, keys, and events live on one shard and every transaction in this section is single-shard. That is deliberate. Cross-shard transactions (Chapter 52) are what the design avoids.

### 121.5.5 High level design

```mermaid
graph TB
    B[Customer browser<br/>hosted card fields] -->|card number| V[Card vault<br/>PCI zone, HSM]
    V -->|token pm_...| B
    M[Merchant server] -->|API + Idempotency-Key| GW[API gateway<br/>auth, rate limits]
    B -->|confirm with client_secret| GW
    GW --> PS[Payment service<br/>state machine, idempotency]
    PS --> DB[(Payments DB<br/>sharded by merchant,<br/>sync replication)]
    PS --> RISK[Risk scoring]
    PS --> RT[Acquirer router<br/>circuit breakers]
    RT --> A1[Acquirer A]
    RT --> A2[Acquirer B]
    RT -.detokenise.-> V
    PS --> LED[Ledger service]
    LED --> LDB[(Ledger DB<br/>append-only)]
    DB --> OB[Outbox relay]
    OB --> K[Kafka]
    K --> WH[Webhook dispatcher<br/>signed, retries for days]
    WH --> M
    K --> AN[Analytics, search]
    SF[Acquirer settlement files] --> REC[Reconciliation]
    LDB --> REC
    BANK[Bank statements] --> REC
    REC --> BRK[Breaks queue<br/>ops review]
    LED --> PO[Payouts]
```

```
 browser --card number--> CARD VAULT (PCI zone, HSM) --token--> browser
 browser / merchant server --API + Idempotency-Key--> API gateway (auth, rate limit)
                                                          |
                                                   PAYMENT SERVICE
                                     state machine (CAS updates), idempotency keys
                                        |            |              |
                                    risk score   payments DB    LEDGER SERVICE
                                                 (by merchant,   append-only,
                                                  sync replica)  double-entry
                                        |            |
                                 ACQUIRER ROUTER     | outbox rows in the SAME txn
                              (breaker per acquirer) v
                                 /         \      outbox relay -> Kafka
                          acquirer A   acquirer B          |          \
                          (detokenise via vault)   WEBHOOK DISPATCHER  analytics
                                                   HMAC-signed, retries ~3 days
                                                           |
                                                     merchant server

 nightly:  acquirer settlement files + bank statements + ledger --> RECONCILIATION
                                                                       |
                                                          breaks queue -> ops
```

**The card vault is the only component that sees card numbers.** Everything else handles tokens. The router asks the vault to forward the detokenised card to the acquirer, so even the payment service is outside the narrowest PCI boundary. Shrinking that boundary shrinks the audit, the attack surface, and the number of engineers with access to regulated data.

### 121.5.6 Deep dive 1: idempotency, end to end

Section 121.1's first three failures. Chapter 20 established the protocol: atomic claim, request fingerprint, stored response, in-progress state. A payment adds a problem Chapter 20 only touched: **the work in the middle is a call to a foreign system that cannot be rolled back.**

**So the request is split into atomic phases with recovery points**, the technique Stripe's Brandur Leach described for Postgres. Each phase is one local transaction; the foreign call sits between phases; and a retry resumes from the last recorded point instead of starting again.

```
PHASE 1 (txn)   claim key: INSERT ... ON CONFLICT
                 finished?            -> return stored response
                 locked by another?   -> 409, Retry-After
                 fingerprint differs? -> 422
                 recovery_point = started

PHASE 2 (txn)   create payment_attempt with OUR reference att_123, outcome=pending
                 intent -> processing
                 recovery_point = attempt_created

FOREIGN CALL    acquirer.authorize(reference = att_123, ...)
                 approved | declined | UNKNOWN (timeout, 5xx, connection reset)

PHASE 3 (txn)   record outcome on att_123, transition intent,
                 write outbox event, store response,
                 recovery_point = finished
```

```java
@Service
public class ConfirmPaymentService {

    private final IdempotencyStore keys;
    private final PaymentStore store;
    private final AcquirerRouter acquirers;
    private final TransactionTemplate tx;

    public ConfirmPaymentService(IdempotencyStore keys, PaymentStore store,
                                 AcquirerRouter acquirers, TransactionTemplate tx) {
        this.keys = keys; this.store = store; this.acquirers = acquirers; this.tx = tx;
    }

    public ApiResponse confirm(long merchantId, String key, ConfirmRequest req) {
        String fingerprint = Fingerprints.of("POST", "/confirm", req);

        // PHASE 1: claim, or replay, or reject.
        IdempotencyRecord rec = tx.execute(s -> keys.claim(merchantId, key, fingerprint,
                Duration.ofSeconds(60)));
        switch (rec.outcome()) {
            case REPLAY:            return rec.storedResponse();
            case FINGERPRINT_MISMATCH: return ApiResponse.unprocessable("idempotency_key_reused");
            case LOCKED_BY_OTHER:   return ApiResponse.conflict(Duration.ofSeconds(2));
            case CLAIMED:           break;
        }

        // PHASE 2: create the attempt BEFORE calling out, unless a previous
        // run already did. The attempt id is the reference the acquirer sees.
        PaymentAttempt attempt = rec.recoveryPoint() == RecoveryPoint.STARTED
                ? tx.execute(s -> {
                      PaymentAttempt a = store.createAuthorizeAttempt(req.intentId());
                      store.transition(req.intentId(),
                              PaymentStatus.REQUIRES_CONFIRMATION, PaymentStatus.PROCESSING);
                      keys.advance(merchantId, key, RecoveryPoint.ATTEMPT_CREATED);
                      return a;
                  })
                : store.attemptFor(req.intentId());     // resume: reuse, never re-create

        // FOREIGN CALL: same reference on every retry, so the acquirer dedupes too.
        AcquirerResult result = acquirers.authorize(attempt.id(), attempt.amountMinor(),
                req.paymentMethodToken(), attempt.currency());

        // PHASE 3: record whatever we learned, including "we do not know".
        return tx.execute(s -> {
            store.recordOutcome(attempt.id(), result);
            PaymentStatus next = switch (result.outcome()) {
                case APPROVED -> req.manualCapture() ? PaymentStatus.REQUIRES_CAPTURE
                                                     : PaymentStatus.SUCCEEDED;
                case DECLINED -> PaymentStatus.REQUIRES_PAYMENT_METHOD;
                case UNKNOWN  -> PaymentStatus.PROCESSING;   // stays; resolver takes over
            };
            if (next != PaymentStatus.PROCESSING) {
                store.transition(req.intentId(), PaymentStatus.PROCESSING, next);
                store.appendEvent(merchantId, "payment_intent." + next.name().toLowerCase(),
                        req.intentId());
            } else {
                store.scheduleInquiry(attempt.id(), Duration.ofSeconds(30));
            }
            ApiResponse response = ApiResponse.ok(store.intentView(req.intentId()));
            keys.finish(merchantId, key, response);
            return response;
        });
    }
}
```

The `claim` method in the store is Chapter 20's atomic insert, extended with a lock lease so a crashed request can be resumed by its retry:

```sql
-- Claim or take over an expired lock, in one statement.
INSERT INTO idempotency_keys (merchant_id, key, request_fingerprint,
                              recovery_point, locked_until)
VALUES (:merchant, :key, :fp, 'started', now() + interval '60 seconds')
ON CONFLICT (merchant_id, key) DO UPDATE
   SET locked_until = now() + interval '60 seconds'
 WHERE idempotency_keys.recovery_point <> 'finished'
   AND idempotency_keys.request_fingerprint = :fp
   AND (idempotency_keys.locked_until IS NULL
        OR idempotency_keys.locked_until < now())
RETURNING recovery_point, response_code, response_body;
-- No row returned: either finished (replay the stored response),
-- locked by a live request (409), or a different fingerprint (422).
-- A follow-up SELECT distinguishes the three.
```

**Three details decide whether this works.**

**The client must reuse the key.** Section 121.1's mobile app generated a new request on "try again". The key has to be created when the customer starts checkout and reused for every retry of that checkout. Stripe's client libraries generate and reuse a key automatically for retried requests for this reason.

**The reference sent to the acquirer is the attempt id, created before the call.** If the gateway crashes after calling the acquirer and before recording the result, the retry resumes at `attempt_created`, reuses `att_123`, and the acquirer, which deduplicates on the merchant reference, returns the original result instead of authorising again. Idempotency must be end to end; a key that stops at your own API boundary protects nothing beyond it.

**`UNKNOWN` is a first-class outcome.** A timeout produces neither success nor failure. The intent stays in `processing`, the API tells the merchant so honestly, and a resolver asks the acquirer what happened:

```java
@Scheduled(fixedDelay = 10_000)
public void resolveUnknownAttempts() {
    for (PaymentAttempt a : store.attemptsDueForInquiry(500)) {
        InquiryResult r = acquirers.inquire(a.acquirer(), a.id());   // by OUR reference
        switch (r.state()) {
            case FOUND_APPROVED -> completeApproved(a, r);
            case FOUND_DECLINED -> completeDeclined(a, r);
            case NOT_FOUND      -> {
                // The authorisation never reached the acquirer. Only now is it safe
                // to treat it as failed, and only after the acquirer's own dedupe
                // window has passed, so a late-arriving request cannot still land.
                if (a.createdAt().isBefore(clock.instant().minus(Duration.ofMinutes(15)))) {
                    completeDeclined(a, r);
                } else {
                    store.scheduleInquiry(a.id(), Duration.ofMinutes(1));
                }
            }
            case UNAVAILABLE    -> store.scheduleInquiry(a.id(), backoff(a.inquiryCount()));
        }
    }
}
```

**And if an approved authorisation can never be matched to an order** (the merchant cancelled meanwhile, or the customer already paid again), the correct action is an automatic **void**, so the hold is released in minutes instead of expiring a week later. Section 121.1's 1,200 customers needed exactly that.

**Retention:** Stripe documents that idempotency keys may be pruned once they are at least 24 hours old. That window is set by how long a client might plausibly retry the same request, and it is separate from how long the *attempt references* must be remembered, which is as long as the acquirer might report on them: effectively forever, because they are part of the payment record.

### 121.5.7 Deep dive 2: the ledger

Section 121.1's fourth failure: a mutable balance column, updated in place, with no history.

**A double-entry ledger records every movement as a transaction made of entries that sum to zero.** Money is never created or destroyed inside the system; it moves between accounts. Balances are not stored as truth; they are derived by summing entries.

**Accounts are typed, and every party's money has its own account:**

```
ASSETS (what we hold or are owed)
  acquirer_receivable:<acquirer>     captured, not yet settled to us
  cash:<bank_account>                money in our bank accounts
LIABILITIES (what we owe)
  merchant_pending:<merchant>        captured for the merchant, not yet available
  merchant_available:<merchant>      ready to pay out
REVENUE / EXPENSE
  fee_revenue                        our fees
  processing_cost:<acquirer>         interchange and scheme fees we pay
```

**A $100.00 capture, with a fee of $3.20** (a typical published card rate of 2.9% plus 30 cents). Debits are positive, credits negative; each transaction sums to zero:

```
txn: capture pi_3Px9
  acquirer_receivable:acqA     +10000    we are owed $100 by the acquirer
  merchant_pending:m_42         -9680    we owe the merchant $96.80
  fee_revenue                    -320    we earned $3.20
                               ------
                                    0

txn: settlement from acquirer A (two days later)
  cash:operating                +9820    the acquirer paid us, net of their costs
  processing_cost:acqA           +180    what the card networks and issuer kept
  acquirer_receivable:acqA     -10000    no longer owed
                               ------
                                    0

txn: funds become available to the merchant
  merchant_pending:m_42         +9680
  merchant_available:m_42       -9680

txn: payout to the merchant's bank
  merchant_available:m_42       +9680
  cash:operating                -9680

txn: partial refund of $20.00 (fee not returned, as a policy choice)
  merchant_available:m_42       +2000    the merchant bears the refund
  acquirer_receivable:acqA      -2000    the acquirer will net it from settlement
```

**Nothing is ever updated or deleted.** A mistake is corrected by a new transaction that reverses it, so the history of the mistake and its correction are both visible. That is what would have explained Section 121.1's $41,700: every entry would still exist, with the request that caused it.

```sql
CREATE TABLE ledger_accounts (
    id            BIGSERIAL PRIMARY KEY,
    code          TEXT NOT NULL UNIQUE,          -- 'merchant_pending:m_42'
    type          TEXT NOT NULL,                 -- asset | liability | revenue | expense
    currency      CHAR(3) NOT NULL
);

CREATE TABLE ledger_transactions (
    id            UUID PRIMARY KEY,
    kind          TEXT NOT NULL,                 -- capture | settlement | payout | refund ...
    source_ref    TEXT NOT NULL,                 -- the attempt or settlement line that caused it
    idempotency   TEXT NOT NULL UNIQUE,          -- e.g. 'capture:att_456': posted at most once
    posted_at     TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE ledger_entries (
    id            BIGSERIAL PRIMARY KEY,
    txn_id        UUID NOT NULL REFERENCES ledger_transactions(id),
    account_id    BIGINT NOT NULL REFERENCES ledger_accounts(id),
    amount_minor  BIGINT NOT NULL CHECK (amount_minor <> 0),
    currency      CHAR(3) NOT NULL
);

-- The ledger's one invariant, enforced by the database at commit time.
CREATE FUNCTION check_txn_balanced() RETURNS trigger AS $$
BEGIN
    IF (SELECT COALESCE(SUM(amount_minor), 0)
          FROM ledger_entries
         WHERE txn_id = NEW.txn_id AND currency = NEW.currency) <> 0 THEN
        RAISE EXCEPTION 'ledger transaction % does not balance in %',
                        NEW.txn_id, NEW.currency;
    END IF;
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE CONSTRAINT TRIGGER ledger_balanced
    AFTER INSERT ON ledger_entries
    DEFERRABLE INITIALLY DEFERRED
    FOR EACH ROW EXECUTE FUNCTION check_txn_balanced();

-- Append-only: the application role may insert and select, nothing else.
REVOKE UPDATE, DELETE ON ledger_entries, ledger_transactions FROM payments_app;
```

**The trigger is deferred to commit** because a transaction's entries are inserted one at a time, and it only balances once all of them are present. **The unique `idempotency` column** is what makes posting safe to retry: Section 121.1's rerun capture job would have hit a unique violation on `capture:att_456` and posted nothing twice.

```java
@Service
public class LedgerService {

    private final JdbcTemplate jdbc;

    public LedgerService(JdbcTemplate jdbc) { this.jdbc = jdbc; }

    public record Entry(String accountCode, long amountMinor) {}

    /** Posts a balanced transaction exactly once. Returns false if already posted. */
    @Transactional
    public boolean post(String kind, String sourceRef, String idempotency,
                        String currency, List<Entry> entries) {
        long sum = entries.stream().mapToLong(Entry::amountMinor).sum();
        if (sum != 0) {
            throw new IllegalArgumentException("unbalanced: " + sum);   // fail before the DB does
        }
        UUID txnId = UUID.randomUUID();
        int inserted = jdbc.update("""
            INSERT INTO ledger_transactions (id, kind, source_ref, idempotency)
            VALUES (?, ?, ?, ?)
            ON CONFLICT (idempotency) DO NOTHING
            """, txnId, kind, sourceRef, idempotency);
        if (inserted == 0) {
            return false;                                // already posted: safe no-op
        }
        for (Entry e : entries) {
            jdbc.update("""
                INSERT INTO ledger_entries (txn_id, account_id, amount_minor, currency)
                SELECT ?, id, ?, ? FROM ledger_accounts WHERE code = ? AND currency = ?
                """, txnId, e.amountMinor(), currency, e.accountCode(), currency);
        }
        return true;
    }
}
```

**Balances are derived, and cached as snapshots.** Summing every entry since the beginning of time on each balance read is too slow, so a balance snapshot per account is maintained (either updated in the same transaction as the entries, or computed incrementally from a high-water mark of entry ids) and verified continuously against the sum. **A snapshot that disagrees with the sum of its entries is an alert, never a silent correction.**

**Hot accounts are the ledger's scaling problem.** Every capture across every merchant credits `fee_revenue`. If its balance snapshot is updated per transaction, every payment in the system contends for one row lock, and throughput collapses to the rate at which one row can be updated. The standard fixes: **split the hot account into N sub-accounts** (`fee_revenue:0` to `fee_revenue:63`, chosen by hash) whose sum is the real balance, or **do not maintain a live snapshot for system accounts at all** and compute them periodically. Merchant accounts are naturally spread out; system accounts are where the contention lives.

**Ledger and payment state live on the same shard where possible,** so a capture's state transition, its ledger posting, and its outbox event commit in one local ACID transaction (Chapter 16). That single fact eliminates most of the distributed transaction problems in Chapter 52 from the payment path.

### 121.5.8 Deep dive 3: authorisation, capture, and settlement

**Authorisation is a hold, and holds expire.** Issuers release uncaptured authorisations after a period that depends on the card network and the transaction type; Stripe's default for most online card payments is seven days. A merchant that authorises at order time and captures at shipment must capture before the hold expires, or the capture fails and the payment must be retried, possibly as a new authorisation the customer has to approve.

**The capture choices:**

| Operation | When | Cost and effect |
|---|---|---|
| **Automatic capture** | Digital goods, immediate fulfilment | One step; simplest |
| **Manual capture** | Ship-later goods, hotels, car hire | Two steps; capture within the hold window |
| **Partial capture** | Some items out of stock | Capture less; the remainder is released |
| **Incremental authorisation** | A bar tab or hotel stay grows | Increase the hold, where the network and issuer support it |
| **Void** | Cancelled before capture | Releases the hold; no money moved; cheapest |
| **Refund** | Cancelled after capture | Money moves back; takes days; fees may not be returned |

**Prefer void over refund whenever the payment is not yet captured.** A refund on a captured payment moves money twice and shows the customer two lines on their statement; a void makes the hold disappear.

**Settlement is a batch process the gateway does not control.** Acquirers submit the day's captures to the networks; the networks clear them and calculate what every bank owes every other bank; money moves a day or more later. The acquirer then sends the gateway a settlement report and a net amount. The gateway's ledger records the receivable at capture and clears it when the settlement arrives, which is why `acquirer_receivable` exists.

**Strong Customer Authentication (3D Secure 2)** is required for many card payments in Europe under PSD2 and used selectively elsewhere. The issuer may approve frictionlessly based on risk data or demand a challenge (a banking-app confirmation, a one-time code). It is why `requires_action` exists, and why the confirmation flow must be resumable: the customer leaves the page to authenticate and returns.

**Acquirer routing.** A gateway with several acquirers routes each authorisation by card network, currency, region, cost, and recent approval rate. Two rules matter for correctness:

```
1. A retry of the SAME attempt goes to the SAME acquirer with the SAME reference.
   Sending an unknown-outcome attempt to a different acquirer is how
   you authorise twice.

2. Failover to another acquirer is a NEW attempt, allowed only when the
   first attempt's outcome is KNOWN to be "not authorised", such as a
   connection refused before any bytes were sent, or a definite decline
   for a reason the other acquirer might not share.
```

**Each acquirer sits behind its own circuit breaker** (Chapter 60), with timeouts tuned to its latency profile and a concurrency limit (Chapter 62) so one slow acquirer cannot exhaust the payment service's threads.

**PCI DSS scope reduction** is an architectural decision, not a compliance chore:

```
browser  --card number-->  hosted fields (served by the gateway, in an iframe)
                               |
                          CARD VAULT: encrypts the number with keys held in an HSM,
                          returns token pm_abc
                               |
merchant and payment service see ONLY pm_abc
                               |
router asks the vault to forward the real number to the acquirer over TLS
(Chapter 68); the number exists in plaintext only inside the vault boundary
```

**The merchant never sees a card number**, which keeps it in the lightest PCI self-assessment category, and inside the gateway only the vault and its forwarding proxy are in the strictest scope.

### 121.5.9 Deep dive 4: webhooks

Section 121.1's fifth failure: three retries in five minutes, then silence.

**Events are written by the transactional outbox** (Chapter 52): the `events` row is inserted in the same transaction as the state change it describes. A relay publishes committed events to Kafka (Chapter 53), and a dispatcher delivers them to each subscribed endpoint. There is no window in which the payment succeeded but the event was lost, and no event is published for a transaction that rolled back.

**Delivery is at-least-once, with retries measured in days.** Stripe documents that in live mode it retries undelivered events for up to three days with exponential backoff. A schedule in that spirit:

```
attempt 1   immediately
attempt 2   +1 min
attempt 3   +5 min
attempt 4   +30 min
attempt 5   +2 h
attempt 6+  every ~6 h with jitter, until ~72 h have passed
then        mark failed, alert the merchant, keep the event retrievable via API
```

**Six hours of downtime, Section 121.1's case, is then a delay, not a loss.** The merchant's endpoint recovers and receives the backlog. A dashboard showing failing endpoints, and an email to the merchant when deliveries start failing, turn a silent loss into an operational event the merchant can act on.

**Every delivery is signed**, so the merchant can verify it came from the gateway and was not replayed. The scheme Stripe documents: an HMAC-SHA256 over the timestamp and the raw body, with the timestamp included in the header so old deliveries can be rejected.

```java
public final class WebhookSigner {

    public static String header(String secret, long unixSeconds, String rawBody) {
        return "t=" + unixSeconds + ",v1=" + hmacHex(secret, unixSeconds + "." + rawBody);
    }

    /** Merchant side. Reject if the signature is wrong OR the timestamp is too old. */
    public static boolean verify(String secret, String header, String rawBody,
                                 long nowSeconds, long toleranceSeconds) {
        long t = -1;
        List<String> signatures = new ArrayList<>();
        for (String part : header.split(",")) {
            String[] kv = part.split("=", 2);
            if (kv.length != 2) continue;
            if (kv[0].equals("t")) t = Long.parseLong(kv[1]);
            if (kv[0].equals("v1")) signatures.add(kv[1]);
        }
        if (t < 0 || Math.abs(nowSeconds - t) > toleranceSeconds) {
            return false;                                     // replayed or very late
        }
        byte[] expected = hmacHex(secret, t + "." + rawBody).getBytes(StandardCharsets.UTF_8);
        for (String sig : signatures) {                       // several during secret rotation
            if (MessageDigest.isEqual(expected, sig.getBytes(StandardCharsets.UTF_8))) {
                return true;                                  // constant-time comparison
            }
        }
        return false;
    }

    private static String hmacHex(String secret, String data) {
        try {
            Mac mac = Mac.getInstance("HmacSHA256");
            mac.init(new SecretKeySpec(secret.getBytes(StandardCharsets.UTF_8), "HmacSHA256"));
            return HexFormat.of().formatHex(mac.doFinal(data.getBytes(StandardCharsets.UTF_8)));
        } catch (GeneralSecurityException e) {
            throw new IllegalStateException(e);
        }
    }
}
```

**Three details matter.** The signature is over the **raw body bytes**, so a merchant framework that parses and re-serialises the JSON before verifying will fail every time. The comparison is **constant time**, so an attacker cannot learn the signature byte by byte from response timing. And **multiple `v1` signatures are allowed**, so a merchant can rotate secrets without a window of failed deliveries.

**The contract the gateway publishes to merchants, which is as important as the delivery system:**

- **Return 2xx quickly and process asynchronously.** A handler that does fulfilment inline times out and causes redelivery.
- **Deduplicate on the event id.** At-least-once means duplicates (Chapter 20).
- **Do not rely on ordering.** `payment_intent.succeeded` can arrive before `payment_intent.created`. Treat an event as a prompt and fetch the object's current state from the API when order matters.
- **Fulfil on the webhook, not on the browser redirect.**

### 121.5.10 Deep dive 5: reconciliation

**Reconciliation is how the gateway discovers what everything above missed.** Idempotency, state machines, and ledgers reduce errors; they do not prove there are none. Acquirers have bugs, files arrive late, banks reverse transfers, and somebody always eventually runs a script against production.

**Three sources are compared every day:**

```
1. INTERNAL LEDGER      what we believe we captured, refunded, and are owed
2. ACQUIRER SETTLEMENT  what the acquirer says it settled, line by line, with fees
3. BANK STATEMENT       what actually arrived in our bank account
```

```sql
-- Line-level match of our captures against the acquirer's settlement report.
-- The join key is OUR attempt reference, which we sent to the acquirer.
SELECT COALESCE(i.attempt_id, s.merchant_reference)        AS reference,
       i.amount_minor                                     AS ours,
       s.gross_amount_minor                               AS theirs,
       CASE
         WHEN s.merchant_reference IS NULL THEN 'MISSING_AT_ACQUIRER'
         WHEN i.attempt_id IS NULL         THEN 'MISSING_INTERNALLY'
         WHEN i.amount_minor <> s.gross_amount_minor THEN 'AMOUNT_MISMATCH'
         WHEN i.currency <> s.currency     THEN 'CURRENCY_MISMATCH'
         ELSE 'MATCHED'
       END                                                AS result
  FROM (SELECT attempt_id, amount_minor, currency
          FROM internal_captures
         WHERE acquirer = 'acqA' AND capture_date = DATE '2026-11-27') i
  FULL OUTER JOIN
       (SELECT merchant_reference, gross_amount_minor, currency
          FROM settlement_lines
         WHERE acquirer = 'acqA' AND batch_date = DATE '2026-11-27') s
    ON i.attempt_id = s.merchant_reference;
```

**Mismatches are "breaks", and every one is a ticket with an owner.**

| Break | Common cause | Resolution |
|---|---|---|
| Missing at acquirer | Capture sent but not received; or settles in tomorrow's batch | Wait one cycle; then inquire and resubmit with the same reference |
| Missing internally | Our record lost, or the acquirer captured something we did not ask for | Investigate urgently; possible unauthorised capture or a recording bug |
| Duplicate at acquirer | A capture submitted twice (Section 121.1's rerun) | Refund the duplicate; fix the idempotency gap |
| Amount mismatch | Currency conversion, partial capture recorded wrongly | Correct with a reversing ledger entry |
| Fee mismatch | Interchange different from expected | Post the difference to processing cost; review the rate model |

**Known patterns are auto-resolved** (a capture that appears in the next day's batch matches itself the following day); the rest go to an operations queue. **The break rate itself is a key health metric:** a sudden rise means something upstream changed, often before any customer notices.

**Internal invariants are reconciled too,** continuously: every ledger transaction balances (enforced), every succeeded intent has exactly one capture posting, every balance snapshot equals the sum of its entries, and the sum of all merchant liabilities never exceeds the assets backing them.

### 121.5.11 Scaling

| Dimension | Approach |
|---|---|
| Payment state | Shard by merchant (Chapter 42); each shard a leader with synchronous replicas (Chapter 44) |
| Very large merchants | Sub-shard by merchant plus intent id hash; their ledger accounts split like hot accounts |
| Idempotency keys | Same shard as the merchant's payments, so the claim is in the same local transaction |
| Ledger | Same shard as the payment where possible; hot system accounts split into sub-accounts |
| Reads (dashboards, search, exports) | Kafka-fed read models (Chapter 57), never the primary |
| Webhooks | Dispatcher partitioned by endpoint, with per-endpoint concurrency limits so one slow merchant cannot starve others |
| Acquirer capacity | Multiple acquirers, routing, per-acquirer breakers and concurrency limits |
| Archive | Older records moved to cheaper storage, still queryable for disputes and audits |

**The payment path is deliberately not eventually consistent anywhere.** Read models for dashboards may lag; the state that decides whether to call an acquirer may not.

### 121.5.12 Failure handling

| Failure | Wrong response | Right response |
|---|---|---|
| Acquirer times out | Mark failed, let the customer pay again | Stay `processing`, inquire by our reference, void if unmatched |
| Client times out and retries | Treat as a new payment | Same idempotency key replays or resumes |
| Gateway crashes mid-request | Start again on retry | Resume from the recovery point, reuse the attempt reference |
| Batch job crashes and is rerun | Capture everything again | CAS state transitions plus ledger idempotency make reruns no-ops |
| Acquirer outage | Retry harder | Breaker opens; new attempts route to a secondary; unknown attempts stay with the original |
| Primary database fails | Promote an asynchronous replica and lose recent commits | Synchronous replication, RPO 0 (Chapter 48) |
| Merchant endpoint down | Drop the event | Retry with backoff for days; alert the merchant; keep events retrievable |
| Region fails | Accept writes in both regions | Fail over the shard leader; refuse writes during the switch (CP) |
| Reconciliation break | Adjust the balance to match | Reversing entry with a reason and a ticket |

## 121.6 Architecture Diagram

```mermaid
graph TB
    subgraph Client side
        BR[Browser: hosted card fields] -->|card number| VAULT
        MS[Merchant server]
    end
    subgraph PCI zone
        VAULT[Card vault + HSM<br/>tokenise, detokenise, forward]
    end
    MS -->|Idempotency-Key| API[API gateway: auth, rate limit]
    BR -->|confirm, client_secret| API
    API --> PAY[Payment service<br/>phases + recovery points<br/>CAS state machine]
    PAY --> SH[(Shard by merchant:<br/>intents, attempts, keys,<br/>LEDGER, OUTBOX<br/>one local transaction)]
    PAY --> ROUTE[Acquirer router<br/>same attempt, same acquirer<br/>breaker per acquirer]
    ROUTE --> ACQ1[Acquirer A] --> NET[Card networks] --> ISS[Issuers]
    ROUTE --> ACQ2[Acquirer B]
    ROUTE -.forward card.-> VAULT
    RES[Unknown-outcome resolver<br/>inquire by OUR reference] --> ROUTE
    SH --> RELAY[Outbox relay] --> KAF[Kafka]
    KAF --> DISP[Webhook dispatcher<br/>HMAC signed, retries 3 days]
    DISP --> MS
    KAF --> RM[Read models: dashboards]
    SETT[Settlement files] --> REC[Reconciliation]
    BANKS[Bank statements] --> REC
    SH --> REC
    REC --> OPS[Breaks queue]
```

```
                    browser --card--> [ PCI ZONE: vault + HSM ] --token--> browser
                                               ^ forward card to acquirer
 merchant / browser                            |
   --Idempotency-Key-->  API gateway  -->  PAYMENT SERVICE  -->  ACQUIRER ROUTER --> acquirer A/B
                                           phases, recovery      same attempt -> same acquirer
                                           points, CAS states    breaker per acquirer
                                                |                       ^
                         +----------------------+                       |
                         v                                     RESOLVER: unknown outcomes,
          SHARD (by merchant), ONE local transaction:          inquire by OUR reference,
            intent + attempt + idempotency key                 void if unmatched
            + LEDGER entries (sum to zero, append-only)
            + OUTBOX event
                         |
                   outbox relay -> Kafka -> WEBHOOK DISPATCHER -> merchant
                                    |       (HMAC, t=..., v1=..., retries ~3 days)
                                    +-> read models (dashboards, search)

 daily:  ledger  vs  acquirer settlement  vs  bank statement  -> RECONCILIATION -> breaks queue
```

## 121.7 Request Flow

The full lifecycle of one manual-capture payment, including a timeout.

```mermaid
sequenceDiagram
    participant MS as Merchant server
    participant BR as Browser
    participant G as Gateway
    participant DB as Shard DB
    participant A as Acquirer
    participant W as Webhook dispatcher

    MS->>G: create intent, $100, manual capture, key K1
    G->>DB: insert intent + key K1 (one txn)
    G-->>MS: pi_1, client_secret
    BR->>G: card via hosted fields
    G-->>BR: token pm_1
    BR->>G: confirm pi_1 with pm_1, key K2
    G->>DB: claim K2; create att_1; intent -> processing
    G->>A: authorize(ref att_1)
    A--xG: timeout
    G->>DB: att_1 unknown; schedule inquiry
    G-->>BR: status processing
    Note over G,A: resolver, 30 s later
    G->>A: inquire(att_1)
    A-->>G: approved, auth code 0451
    G->>DB: att_1 approved; intent -> requires_capture; outbox event (one txn)
    W->>MS: payment_intent.amount_capturable_updated (signed)
    MS->>G: capture pi_1, $85, key K3
    G->>DB: CAS requires_capture -> succeeded; att_2 created
    G->>A: capture(ref att_2, $85)
    A-->>G: ok
    G->>DB: ledger: receivable +8500, merchant -8223, fees -277; outbox (one txn)
    W->>MS: payment_intent.succeeded (signed)
    Note over MS: fulfil on the webhook, dedupe on event id
```

1. **The intent is created server-side with an idempotency key,** so the amount is trusted and the creation is retry-safe.
2. **The card goes from the browser to the vault,** and only a token travels further.
3. **The attempt and its reference are recorded before the acquirer is called,** so a crash or retry reuses the same reference.
4. **A timeout leaves the payment `processing`,** and the resolver establishes the truth by inquiry rather than guessing.
5. **Capture is a compare-and-set transition** and posts a balanced, idempotent ledger transaction in the same local transaction as the state change and the outbox event.
6. **The merchant learns through signed webhooks** and fulfils on them.

## 121.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Idempotency store | Make API retries safe | New key per retry; check-then-act race | Client-held key; atomic claim; stored response |
| Recovery points | Resume interrupted requests | Restarting from scratch after a crash | Phases as local transactions; resume from last point |
| Attempt reference | Make acquirer calls safe to retry | New reference per retry, double authorisation | Created before the call; reused on every retry |
| State machine | Legal transitions only | Double capture; failed after success | Conditional updates naming the expected state |
| Unknown resolver | Turn timeouts into truth | Timeouts treated as failures | Inquiry by reference; auto-void unmatched holds |
| Ledger | Conserve money | Mutable balances; lost or doubled updates | Append-only, double-entry, balanced at commit |
| Ledger idempotency | Post each movement once | Reruns post twice | Unique posting key per source event |
| Hot accounts | Fee and system accounts | Lock contention on every payment | Sub-accounts or periodic balances |
| Card vault | Hold card numbers | Broad PCI scope; breach | Tokenisation, HSM keys, minimal access |
| Acquirer router | Choose and protect acquirers | Unknown attempt resent elsewhere | Same attempt, same acquirer; breakers; concurrency limits |
| Outbox | Never lose an event | State changed, event lost | Event written in the same transaction |
| Webhook dispatcher | Tell merchants | Gives up in minutes; unsigned | Retries for days; HMAC with timestamp |
| Reconciliation | Find what everything else missed | Breaks unnoticed until month end | Daily three-way match; break queue with owners |

## 121.9 Production Example

**Stripe** has written publicly about the core of this chapter. Its engineering post "Designing robust and predictable APIs with idempotency" explains why every mutating request accepts an `Idempotency-Key`, how clients should retry with exponential backoff and jitter, and why the key must be generated before the first attempt. Brandur Leach's follow-up, "Implementing Stripe-like Idempotency Keys in Postgres", is the source of Section 121.5.6's atomic phases and recovery points. Stripe's API documentation describes the PaymentIntent statuses used in Section 121.5.3, manual capture and its authorisation window, webhook signatures with a timestamp and `v1` HMAC-SHA256, and delivery retries for up to three days.

**Airbnb** described in "Avoiding Double Payments in a Distributed Payments System" (2019) how it built Orpheus, an idempotency library that splits each request into pre-RPC, RPC, and post-RPC phases, with database commits only in the local phases and the remote call isolated between them. It is the same structure as Section 121.5.6, arrived at independently, which is good evidence that the structure is forced by the problem.

**Shopify's** "10 Tips for Building Resilient Payment Systems" covers the operational side: tight timeouts on every external call, circuit breakers per provider, idempotency keys on every payment operation, and reconciliation as the backstop. It reads as a checklist for Section 121.5.12.

**Uber** has published on its payments platform and on LedgerStore, its storage for immutable ledger data at very large scale, which illustrates Section 121.5.7's immutability and verification requirements under extreme volume.

**Double-entry bookkeeping** itself is the oldest production example in this book: Luca Pacioli described it in 1494, and every bank ledger since works on the same invariant.

## 121.10 Advantages

- **Retries are safe everywhere,** from the customer's phone to the acquirer, so the network's unreliability does not become the customer's double charge.
- **Unknown outcomes are resolved, not guessed,** so holds are released and payments are not repeated.
- **The ledger makes every cent explainable,** because every movement is a permanent, balanced record with a cause.
- **Reruns of jobs and replays of events are harmless** because state transitions and postings are idempotent.
- **Merchants are told reliably,** even through hours of their own downtime.
- **PCI scope is small,** limited to the vault, which reduces risk and audit cost.
- **Reconciliation catches errors from systems you do not control,** before they become month-end surprises.

## 121.11 Limitations

- **Strong consistency costs availability:** during a shard failover, payments for those merchants are refused.
- **Acquirer behaviour varies:** inquiry APIs, reference handling, and settlement formats differ, and each integration must be built and tested separately.
- **Unknown outcomes cannot always be resolved quickly;** some take minutes or hours, and the merchant must handle `processing`.
- **Settlement takes days,** so balances and payouts lag captures, and the ledger must model money in transit.
- **Hot accounts limit throughput** unless split, adding complexity to every balance query.
- **Webhooks are at-least-once and unordered,** pushing deduplication and ordering logic onto every merchant.
- **Reconciliation finds problems after the fact;** it limits damage rather than preventing it.
- **Regulation and record retention** make data deletion and schema changes slow and deliberate.

## 121.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Strong consistency (CP) | No double spends, one truth | Refuse writes during failover | Reconcile conflicting money records after the fact |
| Idempotency keys with stored responses | Safe retries, same answer | Storage and a lookup on every write | Every timeout risks a double charge |
| Recovery points | Crash-safe resumption | More states to design and test | Retries after a crash repeat the foreign call |
| `processing` for unknowns | Honest state; no repeat payments | Merchants must handle an extra state | Timeouts mislabelled as failures |
| Double-entry, append-only ledger | Every cent explainable; auditable | More writes; derived balances | Mutable balances that cannot be audited |
| Hot account splitting | Throughput on system accounts | Balance is a sum across sub-accounts | One row lock serialises all payments |
| Manual capture | Charge only what ships | Hold expiry; two calls | Refunds for every cancelled or partial order |
| Transactional outbox | No lost events | A relay process and extra rows | State changes with no notification |
| Webhook retries for days | Merchant downtime survivable | Backlogs; delivery infrastructure | Events silently lost after minutes |
| Tokenisation and vault | Small PCI scope | A separate, highly secured system | Every service in audit scope |
| Daily reconciliation | Errors found within a day | An operations team and tooling | Errors found at month end, or by auditors |

The trade at the centre: **you give up some availability and a great deal of simplicity in exchange for being able to say, for every cent, where it is and why.** A payment system that is fast and available but cannot answer that question is not a payment system; it is a liability waiting to be measured.

## 121.13 Common Mistakes

- **Floating point for money,** or assuming every currency has two decimal places.
- **A new idempotency key per retry,** usually generated inside the retry loop.
- **Treating a timeout as a failure,** then letting the customer pay again.
- **Generating a new acquirer reference on retry,** so the acquirer cannot deduplicate.
- **Failing over an unknown-outcome attempt to a second acquirer.**
- **Mutable balance columns** as the source of truth.
- **Updating or deleting ledger entries** instead of posting reversals.
- **One hot `fee_revenue` row** updated by every payment.
- **Publishing events outside the database transaction,** losing them on a crash.
- **Retrying webhooks for minutes** instead of days.
- **Unsigned webhooks,** or verifying the signature over re-serialised JSON.
- **Fulfilling on the browser redirect** instead of the webhook.
- **Card numbers reaching the merchant's servers or the gateway's general services.**
- **No reconciliation until month end.**

## 121.14 Interview Questions

1. Walk through a card payment from the checkout button to money in the merchant's bank account. Which steps are synchronous?
2. A client times out and retries. How do you guarantee the customer is charged once?
3. Your call to the acquirer times out. What state is the payment in, and what do you do next?
4. Why use authorise and capture rather than charging immediately?
5. Design the ledger. How do you guarantee it always balances, and how do you correct a mistake?
6. Every payment credits the same fee account. What goes wrong at scale, and how do you fix it?
7. How do you guarantee a merchant learns about a successful payment even if their server is down for six hours?
8. How does a merchant verify a webhook really came from you, and that it is not a replay?
9. When is it safe to fail over a payment to a second acquirer?
10. What is reconciliation, and what kinds of breaks would you expect to find?
11. Is this system AP or CP? Defend the choice.
12. How do you minimise PCI scope?

## 121.15 Production Best Practices

- **Represent money as integer minor units with a currency;** look up the exponent per currency.
- **Require an idempotency key on every mutating request,** generated by the client before the first attempt, bound to a request fingerprint, with stored responses.
- **Split requests into local transactional phases with recovery points;** keep foreign calls between them.
- **Create the acquirer reference before calling,** and reuse it on every retry.
- **Model unknown outcomes explicitly,** resolve them by inquiry, and void unmatched authorisations.
- **Enforce the state machine with conditional updates** in the database.
- **Use an append-only, double-entry ledger,** balanced at commit, with an idempotency key per posting.
- **Split hot system accounts** and verify balance snapshots against entry sums continuously.
- **Keep payment state, ledger postings, and outbox events in one local transaction** on one shard.
- **Deliver webhooks from a transactional outbox,** signed with a timestamped HMAC, retried with backoff for days.
- **Publish a webhook contract:** respond fast, dedupe by event id, do not rely on ordering, fulfil on the webhook.
- **Tokenise in the browser and confine card numbers to a vault** with HSM-held keys.
- **Put each acquirer behind a breaker and a concurrency limit;** fail over only attempts known not to have been authorised.
- **Reconcile daily against settlement files and bank statements;** track the break rate as a health metric.
- **Use synchronous replication for payment and ledger shards;** prefer refusing writes to losing them.

## 121.16 Summary

A payment gateway sits between merchants and a chain of banks and card networks it does not control. Section 121.1's version one charged eight thousand customers twice when mobile clients retried, left twelve hundred customers with holds for payments it had declared failed, captured thousands of payments twice when a batch job was rerun, lost $41,700 in a balance column nobody could audit, and abandoned eighteen thousand paid orders after a merchant's endpoint was down for an afternoon. Each failure came from treating an unknown outcome as if it were known.

**The flow has five phases at very different speeds.** The card is tokenised in the browser so only the vault ever sees it. Authorisation asks the issuer to hold funds and takes about a second. Capture claims them, immediately or days later, in full or in part, and a void releases a hold that will not be captured. Clearing and settlement move real money in batches over the following days, and payouts send the merchant its balance minus fees. Stripe's PaymentIntent statuses model this as an explicit state machine, and the gateway enforces it with conditional database updates, so a rerun job's second capture changes nothing.

**Idempotency must be end to end.** The client generates a key before the first attempt and reuses it. The gateway claims the key atomically, stores the response, and splits the request into local transactional phases with recovery points around the foreign call, so a crash resumes rather than restarts. The reference sent to the acquirer is created before the call and reused on every retry, so the acquirer deduplicates too. A timeout is recorded as unknown, the payment stays `processing`, and a resolver establishes the truth by inquiry, voiding authorisations that cannot be matched to an order.

**Money is recorded in an append-only double-entry ledger.** Every movement is a transaction of entries that sum to zero, enforced by the database at commit, posted exactly once through a unique key, and never updated or deleted: mistakes are corrected by reversing entries. Balances are derived and verified, not stored as truth, and hot system accounts are split so they do not serialise the entire system. Keeping payment state, ledger postings, and outbox events on the same shard lets one local ACID transaction cover all three.

**Merchants are told through a transactional outbox and signed webhooks** retried with backoff for days, so their downtime becomes a delay rather than a loss, and the published contract makes them deduplicate, ignore ordering, and fulfil on the webhook. **Finally, reconciliation** compares the ledger against acquirer settlement files and bank statements every day, turning every discrepancy into a ticket with an owner. It is the mechanism that catches what all the others miss, and in a system that moves other people's money, something always gets missed.

## 121.17 Quick Revision Notes

- **Parties:** customer, merchant, gateway, acquirer, card network, issuer.
- **Phases:** tokenise -> authorise (hold) -> capture -> clear and settle (days) -> payout.
- **Money = integer minor units + currency.** Never floating point; exponent varies by currency.
- **PaymentIntent statuses:** requires_payment_method, requires_confirmation, requires_action, **processing**, requires_capture, succeeded, canceled.
- **State transitions are CAS updates:** `WHERE status = expected`.
- **Idempotency end to end:** client key reused across retries; atomic claim; stored response; **recovery points**; **acquirer reference created before the call and reused.**
- **Timeout = UNKNOWN, not failed.** Stay `processing`, inquire by reference, void unmatched holds.
- **Fail over to another acquirer only if the first attempt is known not authorised.**
- **Ledger:** double-entry, entries sum to zero per transaction, **append-only**, reversals not edits, unique posting key, balances derived.
- **Hot accounts:** split into sub-accounts.
- **One local transaction:** state + ledger + outbox on the merchant's shard.
- **Void before capture; refund after.** Holds expire (Stripe default: 7 days for most online cards).
- **Webhooks:** outbox, at-least-once, **HMAC-SHA256 over `t.body`**, timestamp tolerance, retries ~3 days, unordered; consumers dedupe on event id.
- **Reconciliation:** ledger vs settlement file vs bank statement, daily; breaks queue; break rate is a health metric.
- **CP:** refuse writes rather than record money inconsistently. Sync replication, RPO 0.
- **PCI:** tokenise in the browser; card numbers only in the vault.

## 121.18 Mini Quiz

1. A mobile app times out after ten seconds and retries with a fresh request. What goes wrong, and what are the two halves of the fix?
2. The acquirer call times out after thirty seconds. Why is marking the payment failed wrong, and what should happen?
3. Why must the reference sent to the acquirer be created and stored before the call?
4. Why is a mutable `balance` column the wrong source of truth?
5. Every capture credits `fee_revenue`. Why does throughput collapse, and how do you fix it?
6. A merchant's webhook endpoint is down for six hours. What should the gateway do, and what should the merchant do when it comes back?
7. A batch capture job crashes halfway and is rerun from the start. Which mechanisms make that harmless?

**Answers**

1. The gateway sees two different requests and charges twice, because nothing connects the retry to the original. The first half of the fix is on the client: generate an idempotency key when the customer starts the checkout and reuse it on every retry of that checkout, rather than generating one per request. The second half is on the server: atomically claim the key, bind it to a fingerprint of the request, and store the response, so a retry either replays the stored result, waits for an in-progress original, or resumes from a recovery point after a crash. Either half alone fails: a server that supports keys cannot help a client that changes them, and a stable key is useless to a server that only checks it non-atomically.

2. Because a timeout says nothing about the outcome. The request may never have reached the acquirer, or the issuer may have approved it and the reply was lost. Marking it failed tells the merchant and customer to try again, which leaves the original hold in place and can produce a second charge, which is exactly Section 121.1's twelve hundred customers. The payment should stay in `processing`, the attempt should be recorded as unknown, and a resolver should ask the acquirer about it by the gateway's own reference. If it was approved, the payment proceeds or, if no longer wanted, is voided so the hold is released; if the acquirer confirms it never arrived, and its deduplication window has passed, it can then be treated as failed.

3. Because the reference is what lets the acquirer recognise a retry. If the gateway calls the acquirer and then crashes before recording anything, a retry that invents a new reference looks to the acquirer like a brand-new authorisation, and the customer is authorised twice. Creating the attempt row with its reference in a committed local transaction before the call means that any retry, whether from the client, from recovery after a crash, or from the inquiry resolver, uses the same reference, and the acquirer returns the original result. It also gives reconciliation a join key: the acquirer's settlement file lists the same reference, so every line can be matched to exactly one internal attempt.

4. Because every update destroys the evidence of what came before. Concurrent read-modify-write updates can lose increments, retried jobs can apply the same change twice, and afterwards there is only the current number, with no record of which operations produced it. When it disagrees with the bank, as in Section 121.1, there is nothing to investigate. A double-entry ledger stores every movement as an immutable, balanced transaction with a cause, so the balance is a sum that can be recomputed and verified, double postings are prevented by a unique posting key, and any discrepancy can be traced to the specific entries responsible.

5. Because if the balance snapshot for that account is updated in the same transaction as every capture, every payment in the entire system must take the same row lock, and they execute one at a time no matter how many shards or machines exist. Throughput becomes the rate at which one row can be updated and committed. The fix is to split the account into many sub-accounts, choosing one by hash for each posting, so contention is divided across them and the true balance is their sum; or to stop maintaining a live snapshot for system accounts and compute their balances periodically from the entries. Merchant accounts rarely have this problem because their activity is already spread across many accounts.

6. The gateway should keep retrying with exponential backoff and jitter over a long window, on the order of days, rather than giving up after a few minutes, so six hours of downtime becomes a delay, not a loss. It should also surface the failures, through a dashboard and an alert to the merchant, and keep every event retrievable through the API so nothing depends on delivery alone. When the endpoint recovers and the backlog arrives, the merchant must acknowledge each delivery quickly and process it asynchronously, deduplicate on the event id because some events will arrive more than once, and not assume the events arrive in order, fetching the current object state from the API where order matters.

7. Three mechanisms, at three layers. The capture is a compare-and-set state transition from `requires_capture` to `succeeded`, so for every payment the first run already captured, the rerun's update matches zero rows and the job skips the acquirer call entirely. Where a crash happened between the acquirer call and the state change, the capture attempt's reference was already recorded, so the retry reuses it and the acquirer deduplicates. And the ledger posting for each capture carries a unique idempotency key derived from the attempt, so even if a posting were attempted twice, the second insert conflicts and posts nothing. Reconciliation then confirms, the next day, that each capture appears exactly once in the acquirer's settlement file.

## 121.19 Hands-on Exercise

**Part 1: reproduce the double charge.** Build a minimal payment endpoint that calls a fake acquirer with a configurable delay. Give the client a ten-second timeout and the acquirer an eleven-second delay, and have the client retry with a new request. Count the charges.

**Part 2: add idempotency.** Implement the idempotency table and atomic claim from Section 121.5.6. Fire two identical requests 20 ms apart, then the same key with a different amount, and confirm one charge, one replay, and one 422.

**Part 3: crash in the middle.** Kill the service after the acquirer call and before Phase 3. Retry and confirm it resumes at `attempt_created`, reuses the same reference, and the fake acquirer (which dedupes by reference) does not authorise twice.

**Part 4: resolve unknowns.** Make the fake acquirer time out on 5% of calls while still approving them. Implement the resolver and confirm every payment ends in exactly one terminal or `requires_capture` state, with no customer charged twice.

**Part 5: build the ledger.** Create the ledger schema with the deferred balancing trigger. Post captures, settlements, payouts, and refunds. Try to post an unbalanced transaction and confirm the commit fails. Try to post the same capture twice and confirm the second is a no-op.

**Part 6: find the hot account.** Load test captures at 2,000 per second with a live `fee_revenue` balance row. Measure throughput and lock waits. Split it into 32 sub-accounts and measure again.

**Part 7: survive a dead endpoint.** Build the outbox, relay, and webhook dispatcher with HMAC signing and backoff. Take the receiving endpoint down for an hour of simulated time, bring it back, and confirm every event arrives, some more than once. Write a receiver that verifies signatures over the raw body and dedupes on event id.

**Part 8: reconcile.** Generate a fake settlement file from your captures, then introduce a missing line, a duplicate, and an amount mismatch. Run the reconciliation query and confirm each break is classified correctly.

## 121.20 Further Reading

- Stripe Engineering, "Designing robust and predictable APIs with idempotency".
- Brandur Leach, "Implementing Stripe-like Idempotency Keys in Postgres", for atomic phases and recovery points.
- Stripe API documentation: PaymentIntents and their statuses, placing a hold on a payment method, idempotent requests, and webhook signatures and retries.
- Airbnb Engineering, "Avoiding Double Payments in a Distributed Payments System", for Orpheus.
- Shopify Engineering, "10 Tips for Building Resilient Payment Systems".
- Uber Engineering's posts on its payments platform and LedgerStore.
- Martin Kleppmann, *Designing Data-Intensive Applications*, chapters on transactions and on the trouble with distributed systems.
- The PCI Security Standards Council's PCI DSS documentation, for what scope means and how tokenisation reduces it.
- EMVCo's 3-D Secure specification overview, for how issuer authentication works.
- Chapter 20 for idempotency, Chapter 16 for ACID, Chapter 19 for strong consistency, Chapter 52 for the outbox and distributed transactions, Chapter 59 for sagas, Chapter 60 for circuit breakers, Chapter 61 for retries, Chapter 68 for TLS, and Chapter 119 for the e-commerce checkout that calls this gateway.

---

**Next chapter: Chapter 122, Notification Service.** The webhook dispatcher generalised to every channel: how to send billions of push, email, and SMS messages without delaying the one-time password behind a marketing campaign, sending the same message three times, or waking users at three in the morning.
