# Chapter 119: Amazon E-commerce

## 119.1 Problem Statement

An online retailer with a respectable architecture (Spring Boot services, PostgreSQL per service, Redis, Kafka) announces a flash sale: **40,000 units of a new games console at 10:00 on a Thursday.** By 09:59, 1.8 million people are on the product page.

**3,100 units are oversold in the first ninety seconds.** The order service reads `available`, checks it is positive, and writes `available - 1`. Hundreds of concurrent checkouts read the same value, each decides there is stock, and each writes. The company now has 3,100 orders it cannot fulfil and 3,100 apologies to write.

**The emergency fix makes it worse.** The team changes the read to `SELECT ... FOR UPDATE`. Overselling stops, and every checkout for the console now queues on one row lock. Throughput for that SKU caps at around 400 orders per second, checkout p99 reaches 34 seconds, and because all checkouts share one connection pool, **the queued console orders exhaust it and checkout fails for every product on the site.**

**The product page p99 is 6 seconds.** It calls fourteen services synchronously to render: catalog, price, offers, inventory, reviews, Q and A, delivery estimate, recommendations, and more. Recommendations is slow under the load, and the page waits for it before showing a "Buy now" button.

**2,300 customers are authorised twice.** Calls to the payment provider time out at 5 seconds during the surge, the checkout service retries, and the first authorisation had in fact succeeded.

**Search shows the console as in stock for 20 minutes after it sold out,** because availability reaches the search index through the same nightly-tuned batch pipeline as product descriptions.

**And the cart database fails over during the peak.** For eleven minutes no one on the site can add anything to a cart, including the 98 percent of customers who were not buying the console.

**An e-commerce site is not one system. It is a read-heavy catalog that must render fast from dozens of owners' data, a cart that must always accept writes, an inventory counter that is the most contended row in the company, and a checkout that crosses inventory, payment, and fulfilment without a shared transaction.**

## 119.2 Why This Problem Exists

**A product page is an aggregation.** Title, images, price, seller offers, stock, delivery date, reviews, recommendations, and advertising each belong to a different team and a different service. The page's latency is the latency of its slowest required dependency, and its availability is the product of theirs.

**Inventory is a contended counter.** Most SKUs see a few orders a day. A handful see thousands per second during a launch or a sale, and all of those writes target the same logical value. Correctness (never sell what you do not have) and throughput pull in opposite directions on exactly those items.

**Checkout has no shared transaction.** Reserving stock, charging a card, and creating an order touch three systems, one of which (the payment network) is outside the company. Chapter 52 established that two-phase commit across them is not available, so the flow is a saga, with all of Chapter 59's obligations.

**The read-to-write ratio is extreme and uneven.** Catalog reads outnumber catalog writes by thousands to one, while inventory and orders are write-heavy during exactly the moments the catalog is busiest.

**Demand spikes are scheduled.** Sales, launches, and holidays produce traffic ten or more times normal, at a time announced in advance, concentrated on a few items. The system is tested hardest at its most predictable moment, and still fails if that moment is treated like an ordinary day.

**And different data tolerates different staleness.** A review count can be an hour old. A price must be what the customer is charged. Stock shown on a search page can lag seconds, not twenty minutes. Treating all data with one consistency model is wrong for most of it.

## 119.3 Real World Analogy

A large department store on the first day of a sale.

**The catalog is the shelves.** Every floor has its own copy of the product displays, and customers browse them without asking anyone. If the display for one item is out of date by an hour, nothing bad happens. **Reads are served from copies, close to the customer.**

**Your basket is yours.** Nobody needs permission to put something in a basket, and nobody locks the basket aisle when the stockroom phone is busy. If two baskets somehow merge, the store would rather you have both items in one basket than lose either. **The cart favours availability over exactness.**

**The stockroom has one count per item,** and it is the only number that cannot be wrong. On sale day, the store does not send every customer to the stockroom to argue over the last consoles. It prints numbered tickets for the 40,000 available, hands them out at the door, and anyone without a ticket is told, politely and early, that they are gone. **The contended counter is protected by admission in front of it.**

**The till is a sequence of separate steps.** The cashier sets the item aside, runs the card, prints the receipt, and sends the delivery slip to the warehouse. If the card is declined, the item goes back on the shelf. If the card reader hangs, the cashier does not swipe it again blindly; she checks whether the first attempt went through. **Checkout is a saga, and the payment step is idempotent.**

**And if the gift-wrapping counter closes, the store stays open.** The page shows the product and the "Buy" button even if recommendations are unavailable.

## 119.4 Simple Explanation

**Five subsystems, each with its own consistency and scaling profile:**

```
CATALOG + PRODUCT PAGE   read-heavy, cacheable, assembled from many services;
                         optional parts degrade, required parts must be fast

SEARCH                   derived index over catalog plus fast-changing
                         signals (price, availability) updated separately

CART                     always writable, per customer, small; availability
                         over consistency; merges rather than rejects

INVENTORY                the contended counter: conditional decrements,
                         reservations with expiry, admission for hot items

CHECKOUT + ORDERS        a saga: reserve, authorise, confirm, emit; every
                         step idempotent; payment captured later
```

**Consistency by data type:**

| Data | Staleness tolerated | Mechanism |
|---|---|---|
| Descriptions, images, reviews | Minutes to hours | Caches, CDN, read models |
| Price on the page | Seconds; **verified at checkout** | Cache with short TTL; checkout re-prices |
| Availability on search and page | Seconds | Fast-path availability stream |
| Cart contents | Merge on conflict | Highly available key-value store |
| **Inventory decrement** | **None** | **Atomic conditional update** |
| **Payment and order state** | **None** | **Idempotent saga steps, durable state** |

**The rule that prevents Section 119.1's worst failures:**

```
NEVER READ-CHECK-WRITE A SHARED COUNTER. Make the check and the write
one atomic operation, and put admission control in front of the hottest ones.

  WRONG   available = SELECT ...; if (available > 0) UPDATE ... SET available - 1
  WRONG   SELECT ... FOR UPDATE on a row every buyer of a launch needs
  RIGHT   UPDATE ... SET available = available - 1 WHERE available >= 1
  RIGHT   plus a token gate so only as many buyers as units reach that UPDATE
```

## 119.5 Technical Deep Dive

### 119.5.1 Requirements

**Functional requirements**

1. Customers browse categories, search, and view product detail pages with price, offers from one or more sellers, availability, and delivery estimate.
2. Customers add, update, and remove cart items, signed in or anonymous; the anonymous cart merges on sign-in.
3. Checkout selects address, delivery option, and payment method, shows a final price, and places an order.
4. Inventory is tracked per SKU per fulfilment centre; the site never promises stock it does not have, within a stated policy.
5. Orders move through placed, confirmed, shipped, delivered, cancelled, and returned, with notifications at each step.
6. Sellers list offers and update price and stock (marketplace).
7. Reviews, ratings, and recommendations appear on product pages.

**Non-functional requirements**

| Property | Target | Why |
|---|---|---|
| Product page | p99 under 300 ms server time | Conversion falls as pages slow |
| Search | p99 under 200 ms | First step of most sessions |
| Cart writes | **Always accepted**; 99.99 percent | A rejected add-to-cart is a lost sale |
| Checkout | p99 under 2 s excluding payment network | Abandonment |
| Overselling | Zero for reserved stock; bounded, policy-driven elsewhere | Section 119.1's 3,100 orders |
| Double charging | Zero | Trust, chargebacks, regulation |
| Availability in search | Under 10 s lag | Section 119.1's 20 minutes |
| Peak capacity | 10x normal for scheduled events | Sales and launches |
| Isolation | A hot SKU must not degrade other products | Section 119.1's site-wide checkout failure |

**Out of scope:** warehouse operations and logistics after the order is handed to fulfilment (the tracking platform elsewhere in this book covers shipments), the internals of the payment processor (Chapter 121), the search engine's ranking internals (Chapter 120), and advertising.

### 119.5.2 Back of the envelope

Assumptions for a large marketplace, using Chapters 75 to 79:

```
ASSUMPTIONS
  daily active customers              50,000,000
  page views per customer per day     20
  orders per day (normal)             5,000,000
  products (SKUs and offers)          500,000,000
  peak-to-average (normal day)        3x
  scheduled sale multiplier           10x on top of normal peak, for hours

PAGE VIEWS (Chapter 76)
  50M x 20                            = 1 billion views/day
  / 86,400                            = ~11,600 /s average
  x 3 peak                            = ~35,000 /s
  sale peak                           = ~350,000 /s at the front door

INTERNAL FAN-OUT
  ~30 service calls per product page
  35,000 x 30                         = ~1 million internal RPC/s on a normal peak
  -> tail latency of the fan-out, not any single service, sets page latency

ORDERS
  5M / 86,400                         = ~58 orders/s average
  x 3                                 = ~175 /s normal peak
  sale: 20x on orders                 = ~3,500 /s, a large share on a few SKUs

READ:WRITE RATIO, CATALOG
  1 billion reads/day vs ~ a few million catalog updates/day
                                      = ~ several hundred to one
  -> CQRS read models and aggressive caching (Chapter 57, Chapter 33)

CATALOG STORAGE (Chapter 77)
  500M x ~10 KB of structured data    = ~5 TB (excluding images)
  images: 500M x 8 images x ~5 variants x ~80 KB = ~1.6 PB in object storage

CACHE SIZING (Chapter 78)
  hot set: the 2 percent of products that receive most views
  10M x 10 KB                         = ~100 GB of rendered product data
  -> fits in a modest Redis or Memcached cluster

BANDWIDTH (Chapter 79)
  1B views x ~1.5 MB per page (mostly images) = ~1.5 PB/day
  -> overwhelmingly served by the CDN (Chapter 32)

ORDER STORAGE
  5M orders x ~5 KB with items and events = ~25 GB/day, ~9 TB/year
```

**Four conclusions.** The product page is a fan-out problem, so its design is about tail latency and degradation. Catalog data is overwhelmingly read, so it lives in read-optimised copies. Orders and inventory are a small fraction of traffic but carry all the correctness requirements. And on sale day the pressure concentrates on a handful of inventory rows, which is a different problem from general scale and needs its own mechanism.

### 119.5.3 APIs

```
GET  /v1/products/{productId}                    product page data (BFF aggregates)
GET  /v1/search?q=&filters=&cursor=              search results with availability
GET  /v1/cart                                    current cart
POST /v1/cart/items                              {"sku": .., "quantity": ..}
PATCH /v1/cart/items/{sku}                       change quantity
POST /v1/checkout/preview                        final price, taxes, delivery dates
POST /v1/orders                                  place order; Idempotency-Key required
GET  /v1/orders/{orderId}                        status
POST /v1/orders/{orderId}/cancel                 Idempotency-Key
```

```http
POST /v1/orders
Idempotency-Key: 3b8f1d2c-77aa-4b1e-9a6c-5c2a0de91f44
Content-Type: application/json

{"cart_version": 42,
 "preview_id": "pv_71c0",
 "shipping_address_id": "addr_9",
 "payment_method_id": "pm_18",
 "delivery_option": "STANDARD"}

202 Accepted
{"order_id": "o_5521f0",
 "state": "PENDING",
 "status_url": "/v1/orders/o_5521f0"}
```

**`preview_id` binds the order to the price the customer saw.** The preview is a server-side record of the cart, the prices, taxes, and promotions as computed at review time, with a short expiry, exactly like Chapter 117's locked quote. If any price changed since, the order is rejected with the new preview rather than charged silently at a different amount.

**`202 Accepted` with a status URL** is honest about what happens next: the order is accepted for processing, and the saga in Section 119.5.9 confirms it within a second or two in the normal case, while the client polls or receives a push.

### 119.5.4 Data model

**Each service owns its data** (Chapter 26), and nothing reads another service's tables.

**Catalog**, a document per product in a document or key-value store, keyed by product id, with a read model rendered for pages and a separate one for search:

```json
{
  "productId": "B0C9X1Y2Z3",
  "title": "Console X, 1 TB",
  "brand": "Acme",
  "category": ["electronics", "gaming", "consoles"],
  "attributes": {"storage": "1 TB", "colour": "black"},
  "variants": [{"sku": "SKU-CX-1TB-BLK", "attributes": {"colour": "black"}}],
  "images": ["img/B0C9X1Y2Z3/main.jpg"],
  "version": 18,
  "updatedAt": "2026-12-01T09:12:44Z"
}
```

**Offers and prices**, per seller per SKU, in a separate store because they change far more often than descriptions:

```sql
CREATE TABLE offers (
    sku            text        NOT NULL,
    seller_id      bigint      NOT NULL,
    price_minor    bigint      NOT NULL,
    currency       char(3)     NOT NULL,
    condition      text        NOT NULL,
    updated_at     timestamptz NOT NULL,
    PRIMARY KEY (sku, seller_id)
);
```

**Inventory**, per SKU per fulfilment centre, with reservations as their own rows so they can expire:

```sql
CREATE TABLE inventory (
    sku            text    NOT NULL,
    fc_id          int     NOT NULL,
    on_hand        int     NOT NULL CHECK (on_hand >= 0),
    reserved       int     NOT NULL CHECK (reserved >= 0),
    version        bigint  NOT NULL DEFAULT 0,
    PRIMARY KEY (sku, fc_id),
    CHECK (reserved <= on_hand)        -- the database refuses to oversell
);

CREATE TABLE reservations (
    reservation_id uuid        PRIMARY KEY,
    order_id       text        NOT NULL,
    sku            text        NOT NULL,
    fc_id          int         NOT NULL,
    quantity       int         NOT NULL,
    state          text        NOT NULL,    -- HELD, COMMITTED, RELEASED
    expires_at     timestamptz NOT NULL,
    UNIQUE (order_id, sku, fc_id)           -- idempotent per order line
);
```

**Orders**, sharded by customer id so "my orders" is a single-shard query:

```sql
CREATE TABLE orders (
    order_id        text        PRIMARY KEY,
    customer_id     bigint      NOT NULL,
    idempotency_key text        NOT NULL,
    state           text        NOT NULL,
    total_minor     bigint      NOT NULL,
    currency        char(3)     NOT NULL,
    preview_id      text        NOT NULL,
    created_at      timestamptz NOT NULL,
    updated_at      timestamptz NOT NULL,
    UNIQUE (customer_id, idempotency_key)
);

CREATE TABLE order_lines (
    order_id     text   NOT NULL REFERENCES orders,
    line_no      int    NOT NULL,
    sku          text   NOT NULL,
    seller_id    bigint NOT NULL,
    quantity     int    NOT NULL,
    unit_minor   bigint NOT NULL,
    PRIMARY KEY (order_id, line_no)
);

CREATE TABLE outbox (
    id           bigserial   PRIMARY KEY,
    aggregate_id text        NOT NULL,
    event_type   text        NOT NULL,
    payload      jsonb       NOT NULL,
    created_at   timestamptz NOT NULL DEFAULT now()
);
```

**Cart**, one item per customer (or anonymous session) in a highly available key-value store, holding a small list of lines with a version.

### 119.5.5 High level design

```
CLIENT --> CDN (images, static, some cached HTML)
   |
   +--> EDGE / WAITING ROOM (sale days) --> API GATEWAY
                                                |
          +-------------------+-----------------+-----------------+
          v                   v                 v                 v
   PRODUCT PAGE BFF      SEARCH SVC         CART SVC        CHECKOUT ORCHESTRATOR
   (parallel fan-out)    (search index)     (KV store)       (saga, durable state)
     |  catalog read model                                      |
     |  price/offers                                            +--> INVENTORY SVC (atomic reserve)
     |  availability (cached)                                   +--> PAYMENT SVC --> processor
     |  delivery promise                                        +--> ORDER SVC (orders DB, outbox)
     |  reviews, recs, ads (optional)                                      |
                                                                          v
                                       Kafka: order-events --> fulfilment, email, analytics,
                                                               search availability, recs
```

**The product page BFF** (backend for frontend) fans out in parallel with per-call deadlines and knows which components are required. **Search** reads a derived index fed by catalog changes and, separately and faster, by availability and price changes. **Cart** is its own highly available store. **Checkout** is an orchestrated saga (Chapter 59) over inventory, payment, and orders. **Everything after the order is placed** consumes events.

### 119.5.6 Deep dive: rendering the product page

**The page's latency is set by the tail of its fan-out.** If each of 30 independent calls has a 1 percent chance of exceeding 100 ms, the probability that at least one does is:

```
1 - 0.99^30  =  1 - 0.74  =  0.26

A quarter of all page views wait for at least one p99-slow call.
The page's p74 is the services' p99. Fan-out turns rare into common.
```

That is why Section 119.1's page had a 6 second p99 while every individual service looked healthy on its own dashboard.

**Four rules for the aggregator:**

- **Call everything in parallel** that does not depend on another call's result.
- **Give every call a deadline** derived from the page's budget, not a library default.
- **Classify components as required or optional.** Title, price, and the buy button are required; reviews, recommendations, Q and A, and ads are optional and are omitted or replaced when late.
- **Cache aggressively at each layer,** because most of the page is the same for every viewer of the same product.

```java
@Service
public class ProductPageAggregator {

    private static final Duration PAGE_BUDGET = Duration.ofMillis(250);

    public ProductPage render(String productId, CustomerContext ctx) {
        Instant deadline = Instant.now().plus(PAGE_BUDGET);

        // Required: the page is not useful without these.
        CompletableFuture<CatalogView> catalog = call(() -> catalogClient.view(productId), deadline);
        CompletableFuture<OfferView>   offer   = call(() -> offerClient.buyBox(productId, ctx), deadline);

        // Optional: shown if they arrive in time, otherwise omitted.
        CompletableFuture<Availability> avail  = optional(() -> availabilityClient.get(productId, ctx.postcode()),
                                                          Duration.ofMillis(80), Availability.unknown());
        CompletableFuture<DeliveryPromise> eta = optional(() -> deliveryClient.promise(productId, ctx),
                                                          Duration.ofMillis(120), DeliveryPromise.hidden());
        CompletableFuture<ReviewSummary> rev   = optional(() -> reviewClient.summary(productId),
                                                          Duration.ofMillis(100), ReviewSummary.hidden());
        CompletableFuture<List<Rec>> recs      = optional(() -> recsClient.similar(productId, ctx),
                                                          Duration.ofMillis(150), List.of());

        try {
            return new ProductPage(catalog.join(), offer.join(),
                                   avail.join(), eta.join(), rev.join(), recs.join());
        } catch (CompletionException e) {
            // A required component failed: the page cannot be rendered honestly.
            throw new PageUnavailableException(productId, e.getCause());
        }
    }

    private <T> CompletableFuture<T> optional(Supplier<T> s, Duration timeout, T fallback) {
        return CompletableFuture.supplyAsync(s, pool)
                .completeOnTimeout(fallback, timeout.toMillis(), TimeUnit.MILLISECONDS)
                .exceptionally(ex -> { metrics.counter("pdp.optional.failed").increment(); return fallback; });
    }

    private <T> CompletableFuture<T> call(Supplier<T> s, Instant deadline) {
        long ms = Math.max(1, Duration.between(Instant.now(), deadline).toMillis());
        return CompletableFuture.supplyAsync(s, pool).orTimeout(ms, TimeUnit.MILLISECONDS);
    }
}
```

**A note on fallbacks.** Amazon's Builders' Library argues against fallback paths that are rarely exercised, because untested code that only runs during an incident tends to fail during the incident. The distinction that reconciles this with the code above: **omitting an optional component is not a separate code path**, it is the same rendering with a section left out, exercised every time a call is slow. What to avoid is a different, rarely-run implementation of a required component (for example, "if the price service is down, read prices from a backup database"), which is better replaced by making the primary path more available.

**Caching the page's parts.** Product descriptions and images change rarely and are identical for all viewers, so they are cached in the BFF and at the CDN with event-driven invalidation (Chapter 34) when the catalog version changes. Price and availability change often and may vary by customer (location, membership), so they are cached for seconds, not hours, and the page shows them as of render time while checkout re-verifies them.

**The catalog read model.** Sellers and catalog teams write to a normalised source of truth; a projector consumes change events and builds a denormalised, page-shaped document per product in a key-value store, so a page read is one key lookup rather than a join across attributes, variants, and media (Chapter 57).

### 119.5.7 Deep dive: the cart

**The cart's dominant requirement is that adding to it never fails.** Amazon's Dynamo paper is built around exactly this: the shopping cart service must accept writes even during network partitions and server failures, because a rejected add-to-cart is a lost sale and an annoyed customer. Dynamo achieves it with a leaderless, quorum-replicated store (Chapter 46) that accepts writes on any available replica and reconciles concurrent versions afterwards.

**The consequence is conflicting versions,** which the application must merge. Two devices add items while partitioned; the store holds both versions, detected as concurrent with vector clocks, and the cart service merges them on read.

```java
public final class CartMerger {

    /**
     * Merge concurrent cart versions. Additions are unioned and quantities take
     * the maximum, so an item added on either device survives. A removal is a
     * tombstone with a timestamp, and wins only over additions older than it.
     * Without tombstones, a deleted item reappears after merge, which is the
     * anomaly the Dynamo paper describes.
     */
    public Cart merge(List<Cart> siblings) {
        Map<String, CartLine> lines = new HashMap<>();
        Map<String, Instant> removedAt = new HashMap<>();

        for (Cart c : siblings) {
            c.tombstones().forEach((sku, ts) -> removedAt.merge(sku, ts, (a, b) -> a.isAfter(b) ? a : b));
            for (CartLine l : c.lines()) {
                lines.merge(l.sku(), l, (a, b) -> new CartLine(a.sku(),
                        Math.max(a.quantity(), b.quantity()),
                        a.addedAt().isAfter(b.addedAt()) ? a.addedAt() : b.addedAt()));
            }
        }
        lines.values().removeIf(l -> {
            Instant r = removedAt.get(l.sku());
            return r != null && !l.addedAt().isAfter(r);
        });
        return new Cart(List.copyOf(lines.values()), removedAt);
    }
}
```

**Do you need a leaderless store for a cart?** Not necessarily. A key-value store with a single leader per key and fast automatic failover (DynamoDB, or a well-run Redis or relational cluster with replicas) gives conditional writes and no siblings, at the cost of a short window of unavailability on leader failure. The question to ask is how long Section 119.1's eleven-minute failover would be, and whether the cart service can buffer adds during it. **What is not acceptable is a cart in the same database as orders**, where an orders incident takes down add-to-cart for everyone.

**The cart is not a reservation.** Holding stock for every cart would lock up inventory in abandoned baskets. Price and availability shown in the cart are advisory, and checkout re-verifies both.

**Anonymous carts** are stored under a session id and merged into the customer's cart at sign-in using the same merge function.

### 119.5.8 Deep dive: inventory without overselling

**The baseline: atomic conditional updates.** The check and the decrement are one statement, so no interleaving of concurrent requests can take stock below zero:

```sql
-- Reserve q units at a fulfilment centre. Zero rows updated = not enough stock.
UPDATE inventory
   SET reserved = reserved + :q,
       version  = version + 1
 WHERE sku = :sku
   AND fc_id = :fc
   AND on_hand - reserved >= :q;
```

The `CHECK (reserved <= on_hand)` constraint in Section 119.5.4 backs it up: even a buggy code path cannot commit an oversell. This fixes Section 119.1's first failure and costs nothing for normal SKUs.

**Reservations with expiry.** Checkout reserves stock before charging the card, and the reservation becomes a sale only when the order is confirmed. If payment fails or the customer abandons, the reservation must return to stock, automatically:

```java
@Transactional
public ReservationResult reserve(String orderId, String sku, int fcId, int qty) {
    // Idempotent: the unique (order_id, sku, fc_id) means a retry finds the
    // existing reservation instead of reserving twice.
    Optional<Reservation> existing = reservations.find(orderId, sku, fcId);
    if (existing.isPresent()) return ReservationResult.of(existing.get());

    int updated = jdbc.update("""
        UPDATE inventory SET reserved = reserved + ?, version = version + 1
         WHERE sku = ? AND fc_id = ? AND on_hand - reserved >= ?
        """, qty, sku, fcId, qty);
    if (updated == 0) return ReservationResult.OUT_OF_STOCK;

    reservations.insert(new Reservation(UUID.randomUUID(), orderId, sku, fcId, qty,
            "HELD", Instant.now().plus(Duration.ofMinutes(10))));
    return ReservationResult.HELD;
}

// A sweeper releases expired HELD reservations. FOR UPDATE SKIP LOCKED lets
// several sweeper instances run without processing the same rows.
@Scheduled(fixedDelay = 5_000)
@Transactional
public void releaseExpired() {
    List<Reservation> expired = jdbc.query("""
        SELECT * FROM reservations
         WHERE state = 'HELD' AND expires_at < now()
         ORDER BY expires_at
         LIMIT 500
         FOR UPDATE SKIP LOCKED
        """, reservationMapper);
    for (Reservation r : expired) {
        jdbc.update("UPDATE inventory SET reserved = reserved - ? WHERE sku = ? AND fc_id = ?",
                    r.quantity(), r.sku(), r.fcId());
        jdbc.update("UPDATE reservations SET state = 'RELEASED' WHERE reservation_id = ?",
                    r.reservationId());
    }
}
```

**The hot SKU problem.** The conditional update is correct, but every buyer of the console still updates the same row, and a single row accepts writes one at a time. Section 119.1's `FOR UPDATE` made the queue explicit; the conditional update shortens each hold but does not remove the serialisation. **Three techniques, usually combined:**

**1. Split the counter.** Divide the 40,000 units into, say, 50 sub-buckets of 800 rows, and route each reservation to a random sub-bucket, trying another if it is empty. Fifty rows accept writes in parallel. The cost is that the last few units are scattered and a request may need several attempts near sell-out, so a final sweep consolidates remainders.

```
inventory_buckets (sku, fc_id, bucket_no, on_hand, reserved)

SKU-CX  fc 7  bucket 0   800 on hand
SKU-CX  fc 7  bucket 1   800 on hand
...
SKU-CX  fc 7  bucket 49  800 on hand

reserve: pick random bucket b; conditional UPDATE on (sku, fc, b);
         if 0 rows, try another bucket; after k misses, scan for any non-empty
```

**2. Gate admission in memory before the database.** Load the sale quantity into Redis as a counter and let a Lua script admit at most that many buyers to checkout. Requests that are refused never reach the inventory database at all. **The database still performs the authoritative conditional update**; Redis only ensures that roughly the right number of requests try.

```lua
-- KEYS[1] = sale:{SKU-CX}:tokens   KEYS[2] = sale:{SKU-CX}:holders
-- ARGV[1] = customer id            ARGV[2] = per-customer limit
-- One token per admitted buyer, enforced atomically, with a per-customer cap.
local held = tonumber(redis.call('HGET', KEYS[2], ARGV[1]) or '0')
if held >= tonumber(ARGV[2]) then return -1 end      -- purchase limit reached
local left = tonumber(redis.call('GET', KEYS[1]) or '0')
if left <= 0 then return 0 end                       -- sold out: reject cheaply
redis.call('DECR', KEYS[1])
redis.call('HINCRBY', KEYS[2], ARGV[1], 1)
return 1
```

A token that is not converted into an order (payment declined, timeout) is returned to the counter by the same saga compensation that releases the reservation. **Sold-out is detected in microseconds** and propagated to the product page and search immediately, so the 1.8 million viewers stop trying.

**3. Queue at the door.** For the largest launches, put a virtual waiting room in front of checkout for that SKU: customers receive a position and are admitted at the rate the checkout path can sustain (Chapter 62's leaky bucket, applied to humans). It converts an uncontrolled spike into a steady flow and makes the experience honest, which is better than a fast failure for most customers.

**And isolate it.** The hot SKU's checkouts run through a separate pool, or a separate cell, so that their queue cannot exhaust connections shared with every other product. That alone would have prevented Section 119.1's site-wide checkout outage.

**Not every SKU needs zero oversell.** For ordinary items with continuous replenishment, many retailers accept a small, bounded oversell risk (stock counts are approximate anyway, because items are damaged or misplaced in warehouses) and resolve it with a backorder or cancellation. Zero-oversell machinery is for scarce, high-demand stock where a cancelled order is a public failure.

### 119.5.9 Deep dive: checkout as a saga

**Placing an order crosses three services and an external payment network,** so it is an orchestrated saga with durable state (Chapter 59). The order of steps follows Chapter 59's rule: reversible steps first, irreversible last.

```
STEP                                   COMPENSATION
1. Validate preview (prices, promos)   none (read-only)
2. Create order PENDING                mark order CANCELLED
3. Reserve inventory per line          release reservation
4. Authorise payment                   void authorisation
5. Confirm order, commit reservations  (point of no return for the customer)
6. Emit OrderPlaced via outbox         none; downstream reacts
   later: capture payment on shipment; refund if returned
```

**Authorise now, capture later.** Card networks separate authorisation (the issuer holds the funds) from capture (the money moves). Authorising at order time and capturing when the item ships means a cancellation before shipment is a void, not a refund. Amazon's own customer help pages describe charging the payment method when the order ships, which is this pattern.

```java
@Component
public class CheckoutSaga {

    public void run(UUID sagaId) {
        CheckoutState s = sagas.load(sagaId);        // durable, survives restarts

        try {
            if (s.step() < 3) {
                for (OrderLine l : s.lines()) {
                    ReservationResult r = inventory.reserve(s.orderId(), l.sku(), l.fcId(), l.qty());
                    if (r == ReservationResult.OUT_OF_STOCK) { compensate(s, "OUT_OF_STOCK"); return; }
                }
                s = sagas.advance(sagaId, 3);
            }
            if (s.step() < 4) {
                // The idempotency key is derived from the order, so a retry after a
                // timeout returns the FIRST authorisation instead of creating a second.
                // That one line is the fix for Section 119.1's 2,300 double holds.
                AuthResult a = payments.authorise(s.paymentMethodId(), s.totalMinor(), s.currency(),
                                                  "order-" + s.orderId() + "-auth");
                if (!a.approved()) { compensate(s, "PAYMENT_DECLINED"); return; }
                s = sagas.advance(sagaId, 4, a.authorisationId());
            }
            if (s.step() < 5) {
                orders.confirm(s.orderId(), s.authorisationId());   // same txn writes the outbox row
                inventory.commitReservations(s.orderId());
                sagas.complete(sagaId);
            }
        } catch (TransientException e) {
            sagas.scheduleRetry(sagaId, backoffWithJitter(s.attempts()));   // Chapter 61
        }
    }

    private void compensate(CheckoutState s, String reason) {
        // Every compensation is idempotent and retried until it succeeds.
        if (s.authorisationId() != null) payments.voidAuthorisation(s.authorisationId());
        inventory.releaseReservations(s.orderId());
        saleGate.returnTokens(s.orderId());
        orders.cancel(s.orderId(), reason);
        sagas.fail(s.sagaId(), reason);
    }
}
```

**The unknown outcome.** When the call to the payment provider times out, the authorisation may or may not exist. Retrying with the same idempotency key is safe because the provider returns the original result (Chapter 121 covers how processors implement this); retrying without one is Section 119.1's double hold. If retries are exhausted with the outcome still unknown, the saga queries the provider by the idempotency key before deciding to compensate.

**The outbox.** `OrderPlaced` is written to the outbox table in the same transaction as the order's confirmation, and a relay publishes it to Kafka. Fulfilment, confirmation email, analytics, recommendations, and the search availability updater all consume it. **None of them can delay or fail the checkout**, and none can miss an order that committed.

**What the customer sees.** The client receives `202` and the order id immediately, then a confirmation within about a second in the normal case. If payment is declined, the order page shows it and offers another method; the reservation is held for the remaining expiry window so the customer does not lose the item while retrying.

### 119.5.10 Deep dive: search and availability freshness

**Search is a derived index** (Chapter 120): catalog changes flow through change data capture into Kafka, a pipeline enriches them (category paths, attributes, seller data), and an indexer writes documents. Rebuilding a product's full document is relatively expensive, so this path is tuned for throughput and can lag minutes.

**Availability and price must not share that path.** Section 119.1's twenty-minute lag came from treating "sold out" like a description change. A separate, small stream carries only `(sku, available, price)` changes and applies them as partial updates to the index, or keeps them out of the index entirely in a fast key-value store that the search service joins at query time for the top results.

```
catalog changes  --CDC--> enrich --> full document reindex      (minutes; throughput)
inventory/price  --------> availability stream --> partial update or query-time join
                                                    (seconds; freshness)
```

**The product page and the cart read the same availability service,** so the three surfaces agree within seconds, and checkout's conditional update remains the only authority.

### 119.5.11 Scaling

**Service per domain, data per service.** Catalog, offers, inventory, cart, orders, payments, and search scale independently, and each picks the store that fits: documents for catalog, a key-value store for carts, a relational store for orders and inventory, a search engine for search. Amazon's own move to service-oriented architecture in the early 2000s, and the two-pizza team model, are the organisational counterpart of this split.

**Cells and shuffle sharding.** Partition customers into cells, each a complete copy of the stateless tier with its own shards of the stateful tier, so a bad deploy or a poison request affects one cell. Shuffle sharding assigns each customer (or each seller, for seller-facing APIs) to a random small combination of workers, so a single abusive client can only exhaust its own combination, and the chance that two clients share the entire combination is tiny. Both are described in Amazon's Builders' Library and AWS's guidance on cell-based architecture.

**Pre-scale for scheduled peaks.** A sale at 10:00 is known weeks ahead. Capacity is added hours before, caches are warmed with the sale products, the sale gate's token counter is loaded, and autoscaling is a backstop rather than the plan (Chapter 75). Load tests at the expected peak, plus margin, run beforehand against production-like data.

**Shed load before it queues.** When a service is beyond capacity, reject excess requests immediately with a cheap error rather than queueing them until they time out; work completed after the client gave up is pure waste (Chapter 62, and the Builders' Library on load shedding). Priority applies: checkout and add-to-cart before recommendations and browsing history.

**Read paths scale with caches and replicas;** write paths scale by sharding. Orders shard by customer id. Inventory shards by SKU, with hot SKUs split into buckets. Carts are key-value by customer and scale horizontally without coordination.

### 119.5.12 Failure handling

| Failure | Effect | Handling |
|---|---|---|
| Recommendations slow | Page latency rises | Optional component with a short timeout; omitted from the page |
| Price service down | Cannot show or verify price | Required: page shows unavailable for purchase; never guess a price |
| Cart store leader fails | Adds fail during failover | Separate store from orders; fast failover; client retries adds idempotently |
| Inventory DB slow for one SKU | Checkout queue grows | Sale gate in Redis; bucketed counters; isolated pool or cell |
| Payment provider timeout | Unknown authorisation state | Retry with the same idempotency key; query by key before compensating |
| Payment provider down | Cannot authorise | Hold reservation; queue the saga for retry within the expiry; tell the customer honestly |
| Orchestrator crashes mid-saga | Saga paused | Durable saga state; another instance resumes from the last step |
| Reservation never released | Stock stuck as reserved | Expiry plus sweeper with `SKIP LOCKED` |
| Kafka consumer lag | Emails and fulfilment delayed | Orders already committed; consumers catch up; alert on lag |
| Search index lag | Stale descriptions | Availability on its own fast path; descriptions can lag |
| Region failure | Customers in region affected | Cells in multiple regions; static stability: capacity pre-provisioned so failover needs no new resources |

**Static stability** is the principle behind the last row: a system should keep working through a failure without needing to make changes, such as launching instances or updating configuration, because the control plane needed for those changes is often impaired by the same event. Capacity for losing an availability zone is provisioned in advance, not requested at the moment of loss.

## 119.6 Architecture Diagram

```mermaid
graph TB
    C[Customer] --> CDN[CDN<br/>images, static assets]
    C --> EDGE[Edge and waiting room<br/>sale-day admission]
    EDGE --> GW[API gateway<br/>auth, rate limits, cells]

    GW --> BFF[Product page BFF<br/>parallel fan-out, deadlines]
    BFF --> CAT[(Catalog read model<br/>page-shaped documents)]
    BFF --> OFF[Offers and price]
    BFF --> AV[Availability service]
    BFF --> DP[Delivery promise]
    BFF -.optional.-> REV[Reviews]
    BFF -.optional.-> REC[Recommendations]

    GW --> SRCH[Search service]
    SRCH --> IDX[(Search index)]
    SRCH --> AV

    GW --> CART[Cart service]
    CART --> CKV[(Cart KV store<br/>always writable)]

    GW --> CO[Checkout orchestrator<br/>durable saga state]
    CO --> GATE[(Sale gate<br/>Redis tokens)]
    CO --> INV[Inventory service]
    INV --> IDB[(Inventory DB<br/>conditional updates,<br/>bucketed hot SKUs)]
    CO --> PAY[Payment service]
    PAY --> PSP[External processor<br/>idempotency keys]
    CO --> ORD[Order service]
    ORD --> ODB[(Orders DB<br/>sharded by customer)]
    ODB -->|outbox| K[[Kafka: order-events]]

    K --> FUL[Fulfilment]
    K --> NOT[Notifications]
    K --> ANA[Analytics]
    K --> AV
    IDB -->|availability stream| AV
    AV -->|partial updates| IDX
```

```
 CUSTOMER --> CDN (images, static)
     |
     +--> EDGE + WAITING ROOM (sale days) --> API GATEWAY (cells, rate limits)
                                                  |
   +----------------------+-----------------------+------------------------+
   v                      v                       v                        v
 PRODUCT PAGE BFF      SEARCH SVC             CART SVC              CHECKOUT ORCHESTRATOR
 parallel, deadlines   index + fast           KV store,             durable saga state
   | required:         availability join      always writable          |
   |  catalog model         ^                 merge on conflict        +--> SALE GATE (Redis tokens)
   |  price/offers          |                                          +--> INVENTORY: conditional UPDATE
   | optional (omit         |                                          |     reservations w/ expiry,
   | when late):            |                                          |     bucketed hot SKUs
   |  reviews, recs,        |                                          +--> PAYMENT: authorise w/ idem key
   |  delivery, Q&A         |                                          +--> ORDERS DB (by customer) + OUTBOX
   v                        |                                                          |
 AVAILABILITY SVC <---------+------- availability stream <-- INVENTORY DB              v
                                                                         Kafka order-events
                                                                          |   |    |     |
                                                                 fulfilment email analytics availability

   ISOLATION: the hot SKU's checkout runs in its own pool or cell, so its
   queue cannot exhaust connections that every other product shares.
```

## 119.7 Request Flow

```mermaid
sequenceDiagram
    participant C as Customer
    participant CO as Checkout orchestrator
    participant G as Sale gate
    participant I as Inventory
    participant P as Payment
    participant X as Processor
    participant O as Orders
    participant K as Kafka

    C->>CO: POST /orders (preview_id, Idempotency-Key)
    CO->>O: create order PENDING (unique customer, key)
    CO-->>C: 202 order o_5521f0 PENDING
    CO->>G: take token for SKU-CX
    G-->>CO: admitted
    CO->>I: reserve 1 x SKU-CX (bucket 17)
    I-->>CO: HELD, expires in 10 min
    CO->>P: authorise, key order-o_5521f0-auth
    P->>X: authorise (idempotency key)
    X--xP: timeout
    P->>X: retry, same key
    X-->>P: approved (the original authorisation)
    P-->>CO: approved auth_77
    CO->>O: confirm order, write outbox row
    CO->>I: commit reservation
    O->>K: OrderPlaced
    K--)C: confirmation email
    K--)I: availability updated for search and page
    Note over CO,X: on decline: void auth, release reservation,<br/>return token, cancel order. All idempotent.
```

1. **The order is created first, idempotently,** so a double-clicked "Place order" produces one order.
2. **The sale gate admits only as many buyers as there are units,** so the inventory database sees the right number of attempts.
3. **The reservation is a conditional update with an expiry,** so stock cannot go negative and cannot be stranded.
4. **Payment authorisation carries an idempotency key derived from the order,** so a retry after a timeout returns the original result.
5. **Confirmation and the outbox row commit together,** so every confirmed order produces exactly one event.
6. **Everything downstream is asynchronous,** and nothing downstream can fail the checkout.

## 119.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| CDN | Images and static assets | Origin overload on cache miss storms | Long TTLs, versioned URLs, origin shield |
| Product page BFF | Fan-out and assembly | Slowest dependency sets page latency | Parallel calls, deadlines, optional components omitted |
| Catalog read model | Page-shaped product data | Joins at read time | Denormalised projection from change events |
| Availability service | Fast stock signal for page and search | Shares slow batch path with descriptions | Separate stream and partial updates |
| Cart store | Always-writable baskets | Shared with orders; failover blocks adds | Separate highly available store; merge on conflict |
| Cart merger | Reconciles concurrent versions | Deleted items reappear | Timestamped tombstones |
| Sale gate | Admission for hot SKUs | Tokens leaked by failed checkouts | Returned by saga compensation; reconciled at sale end |
| Inventory service | Authoritative stock | Read-check-write oversell; hot row | Conditional update, CHECK constraint, bucketed counters |
| Reservation sweeper | Releases expired holds | Stock stuck as reserved | Expiry, `SKIP LOCKED`, alert on backlog |
| Checkout orchestrator | Drives the saga | Lost on crash; duplicate steps | Durable state, idempotent steps, retries with jitter |
| Payment service | Authorise, void, capture | Double authorisation on retry | Idempotency key derived from order |
| Order service | Order state and outbox | Event lost or duplicated | Transactional outbox; consumers idempotent |
| Waiting room | Paces launch-day buyers | Unbounded spike at checkout | Admission at sustainable rate |

## 119.9 Production Example

**The product page as a service aggregation.** In a 2006 ACM Queue interview, Werner Vogels described how rendering an Amazon page calls more than a hundred services, a consequence of Amazon's move from a monolithic application to a service-oriented architecture with small teams owning services end to end. Section 119.5.6's fan-out, deadlines, and degradation are the techniques that make such a page fast.

**The Dynamo shopping cart.** The 2007 Dynamo paper by DeCandia and colleagues uses the shopping cart as its motivating example: "add to cart" must never be rejected, so Dynamo is an always-writable, leaderless key-value store using consistent hashing (Chapter 50), sloppy quorums, hinted handoff, and vector clocks. The paper is candid that its merge can cause deleted items to reappear, which is the anomaly Section 119.5.7's tombstones address. DynamoDB, the later managed service, took a different design with a leader per partition, and the paper's ideas also shaped Cassandra and Riak.

**Recommendations.** Linden, Smith, and York's 2003 paper "Amazon.com Recommendations: Item-to-Item Collaborative Filtering" describes computing similar-items tables offline, so that recommendations at request time are a fast lookup. It is the reason a recommendations component can be optional and cheap on the page: the expensive work happened before the request.

**The Amazon Builders' Library** publishes the operational practices this chapter leans on: timeouts, retries, and backoff with jitter; using load shedding to avoid overload; workload isolation with shuffle sharding; static stability using Availability Zones; and avoiding fallback in distributed systems. AWS's guidance on cell-based architecture covers the blast-radius argument in Section 119.5.11.

**Flash sales elsewhere.** Shopify has written about its pods architecture, which isolates groups of shops onto separate database shards and infrastructure so one merchant's flash sale cannot degrade others, and about using scriptable load balancers to throttle and queue buyers at checkout during flash sales. That is Section 119.5.8's isolation and waiting room in production at a platform where large flash sales are routine.

## 119.10 Advantages

- **Per-domain services and stores** let catalog, cart, inventory, and orders each use the right consistency and scale independently.
- **Parallel fan-out with deadlines and optional components** keeps page latency bounded by the budget, not by the slowest service.
- **CQRS read models and caches** serve hundreds of reads per write cheaply.
- **An always-writable cart** never loses a sale to an infrastructure fault.
- **Atomic conditional updates and database constraints** make overselling impossible for reserved stock.
- **Sale gates, bucketed counters, and waiting rooms** turn a contended row into a parallel, paced flow.
- **An idempotent, durable checkout saga** survives timeouts, crashes, and retries without double charging.
- **Authorise-then-capture** makes most cancellations voids rather than refunds.
- **Outbox-driven events** decouple fulfilment, email, and analytics from checkout.
- **Cells, shuffle sharding, and static stability** bound the blast radius of failures and bad deploys.

## 119.11 Limitations

- **Eventual consistency is visible** in places: a price or stock level shown on a page can differ from checkout's answer.
- **Optional components disappear under load,** which can hide revenue-generating features exactly when traffic is highest.
- **Cart merges are imperfect,** and conflict resolution is a product decision with edge cases.
- **Bucketed counters complicate sell-out,** with scattered remainders and retries near zero.
- **Reservations lock stock** for abandoned checkouts until they expire.
- **Sagas expose intermediate states** (pending orders, held authorisations) that customers and support staff can see.
- **Many services mean many failure modes,** and the operational cost of observability, tracing, and on-call scales with them (Chapters 64 and 65).
- **Pre-scaling for scheduled events** costs money for capacity that is idle most of the year.

## 119.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Parallel fan-out with deadlines | Bounded page latency | Optional content sometimes missing | Page waits for its slowest service |
| Catalog read model | One-lookup page reads | Projection lag; extra storage | Joins on every page view |
| Always-writable cart | No lost adds | Conflicting versions to merge | Adds fail during failovers |
| Single-leader cart store | No siblings, simpler code | Brief unavailability on failover | Merge logic and tombstones needed |
| Conditional decrement | No oversell, no lock held across logic | Hot rows still serialise | Read-check-write oversells |
| Bucketed counters | Parallel writes on hot SKUs | Fragmented remainders at sell-out | One row caps throughput |
| Redis sale gate | Cheap early rejection | Another component; token reconciliation | Database absorbs every doomed attempt |
| Waiting room | Paced, honest admission | Customers wait in a queue | Uncontrolled spikes at checkout |
| Reservations with expiry | Stock held during payment | Abandoned holds until expiry | Item sold out from under a paying customer |
| Orchestrated saga | Explicit flow and compensation | Orchestrator to build and operate | Emergent, hard-to-debug choreography |
| Authorise then capture | Cancellations are voids | Authorisations can expire before shipment | Refunds for every pre-shipment cancel |
| Separate availability stream | Seconds-fresh stock in search | Two pipelines to run | Sold-out items shown for minutes |

The trade at the centre: **decide, per piece of data, what it costs to be wrong, and spend consistency only where that cost is high.** A stale review count costs nothing, so it is cached for hours. A stale cart costs a merge, so the cart favours availability. A stale stock count at checkout costs a public oversell and a stale payment state costs a double charge, so those paths are atomic, idempotent, and durable, and they are kept small so that their cost does not spread to the rest of the site.

## 119.13 Common Mistakes

- **Read-check-write on inventory,** overselling under concurrency.
- **`SELECT ... FOR UPDATE` on a hot SKU** in a connection pool shared with every other product.
- **Calling page dependencies sequentially,** or without per-call deadlines.
- **Treating every page component as required.**
- **Untested fallback implementations** of required components that only run during incidents.
- **Cart in the same database as orders.**
- **Merging carts without tombstones,** so deleted items return.
- **Reserving stock at add-to-cart,** locking inventory in abandoned baskets.
- **Reservations without expiry.**
- **Retrying payment without an idempotency key,** double authorising on timeout.
- **Compensating on an unknown payment outcome** without first querying the provider.
- **Charging at order time** for goods that ship days later.
- **Availability on the same slow pipeline as descriptions.**
- **Publishing events outside the order transaction,** losing or inventing orders downstream.
- **Relying on autoscaling for a sale announced weeks ahead.**

## 119.14 Interview Questions

1. Estimate page views, internal fan-out, and order rate for a large retailer, normal and on a sale day.
2. A product page depends on 30 services. Why is its p99 so much worse than any of theirs, and how do you fix it?
3. How would you design the cart for maximum availability? What anomalies must you handle?
4. Show how overselling happens with read-check-write, and fix it.
5. 40,000 units, 1.8 million buyers at 10:00. Design the inventory path.
6. Walk through checkout as a saga. What are the compensations, and in what order?
7. The payment call times out. What do you do?
8. Why authorise at order and capture at shipment?
9. How do you keep "sold out" consistent across the product page, search, and checkout?
10. How do you stop one hot product from taking down checkout for every product?
11. What is static stability, and why does it matter for regional failover?
12. Where would you accept a bounded oversell, and where never?

## 119.15 Production Best Practices

- **Give each domain its own service and store,** chosen for that domain's consistency needs.
- **Fan out in parallel with deadlines,** and mark components required or optional.
- **Serve the catalog from denormalised read models** and cache with event-driven invalidation.
- **Keep the cart in its own highly available store,** and merge with tombstones if it is leaderless.
- **Never read-check-write inventory;** use conditional updates backed by CHECK constraints.
- **Reserve at checkout with an expiry,** and release with a sweeper.
- **For hot SKUs, combine bucketed counters, an in-memory sale gate, and a waiting room.**
- **Isolate hot-SKU checkout** in its own pool or cell.
- **Run checkout as an orchestrated saga** with durable state and idempotent steps and compensations.
- **Derive payment idempotency keys from the order,** and query by key before compensating an unknown outcome.
- **Authorise at order, capture at shipment.**
- **Publish order events through a transactional outbox.**
- **Put availability and price on a fast path** separate from catalog indexing.
- **Pre-scale, pre-warm, and load test** before scheduled peaks.
- **Shed load early by priority,** and design for static stability across zones and regions.

## 119.16 Summary

An e-commerce site looks like a catalog with a checkout, and Section 119.1 shows how that view fails on a sale morning: read-check-write inventory oversold 3,100 consoles, the lock that stopped it serialised every buyer on one row and exhausted a connection pool shared with the whole site, the product page waited on its slowest dependency, retried payment calls authorised customers twice, search showed a sold-out item for twenty minutes, and a cart database failover stopped every customer from adding anything.

**The product page is a fan-out problem.** With thirty dependencies, a quarter of page views hit at least one call at its p99, so the page's tail is the services' tail multiplied. Parallel calls, per-call deadlines from a page budget, a clear split between required and optional components, and page-shaped read models with layered caching bound the latency to the budget. Omitting an optional component is not a risky fallback path; inventing alternate implementations of required ones is.

**The cart chooses availability.** Dynamo was designed around the requirement that adding to a cart never fails, accepting conflicting versions and merging them, with the known risk that deleted items reappear unless removals are tracked. A single-leader store with fast failover is a valid alternative; sharing a database with orders is not.

**Inventory is the most contended data in the company, and only on a few items.** Atomic conditional updates and database constraints make overselling impossible, reservations with expiry hold stock while payment happens, and for hot SKUs the serialisation on one row is broken by splitting the counter into buckets, admitting only as many buyers as units through an in-memory gate, pacing humans through a waiting room, and isolating that traffic so its queue cannot exhaust anything shared.

**Checkout is a saga.** Order creation, reservation, authorisation, and confirmation each run as idempotent steps with durable state and compensations, ordered so reversible steps come first. Payment idempotency keys derived from the order make timeouts safe, authorise-then-capture makes most cancellations voids, and the transactional outbox guarantees that every confirmed order produces exactly one event for fulfilment, email, and the fast availability stream that keeps search and product pages honest within seconds. The whole design is one principle applied repeatedly: spend consistency where being wrong is expensive, and nowhere else.

## 119.17 Quick Revision Notes

- **Five subsystems:** catalog/page, search, cart, inventory, checkout/orders.
- **Estimate:** ~35k page views/s normal peak, **~1M internal RPC/s** from fan-out, orders ~175/s normal, thousands/s on sale day concentrated on few SKUs.
- **Fan-out tail:** `1 - 0.99^30 = 26%` of pages hit a p99-slow call. **Parallel, deadlines, required vs optional.**
- **Catalog = CQRS read model** + caches + CDN.
- **Cart = always writable;** leaderless needs **merge with tombstones** (Dynamo); never share a DB with orders.
- **Never read-check-write inventory.** `UPDATE ... WHERE on_hand - reserved >= q` plus a **CHECK constraint**.
- **Reservations with expiry** + sweeper (`SKIP LOCKED`).
- **Hot SKU:** bucketed counters, **Redis sale gate**, waiting room, **isolated pool or cell**.
- **Checkout = orchestrated saga;** reversible first; compensations idempotent.
- **Payment idempotency key from the order;** query by key on unknown outcome.
- **Authorise at order, capture at shipment.**
- **Outbox** for order events.
- **Availability on a fast stream,** separate from catalog reindexing.
- **Cells, shuffle sharding, load shedding, static stability, pre-scaling.**

## 119.18 Mini Quiz

1. Each of 30 page dependencies exceeds 100 ms 1 percent of the time. What fraction of page views wait for at least one slow call, and what does that imply?
2. Why does `SELECT ... FOR UPDATE` stop overselling but make Section 119.1 worse?
3. What does the Dynamo paper say can go wrong with cart merges, and how do you prevent it?
4. Why does the Redis sale gate not replace the database's conditional update?
5. The payment call times out after authorisation may have succeeded. What does the checkout saga do?
6. Why authorise at order time but capture at shipment?
7. Why does availability need its own path into search?

**Answers**

1. About 26 percent, because the probability that all thirty calls are fast is 0.99 to the power of thirty, roughly 0.74. A quarter of all page views therefore wait on at least one call at that service's p99, which means the page's p74 is roughly the services' p99, and the page's p99 is far worse than any individual service's. Each team sees a healthy dashboard while the page is slow. The implication is that the page must not wait for every dependency: calls run in parallel with deadlines derived from a page budget, and components that are not essential to buying (reviews, recommendations, Q and A) are omitted when they miss their deadline, so the page's tail is set by the budget rather than by the slowest of thirty services.

2. It stops overselling because each transaction locks the row, reads the true current value, and decrements before releasing, so no two buyers can decide on the same stale value. But it serialises every buyer of that SKU on a single row lock held for the whole transaction, including any application work between the read and the write, so throughput for the product is capped at however many short transactions one row can process per second. Waiting transactions each hold a database connection, and because the pool is shared with every other checkout, the queue for one console exhausts it and checkout fails for every product. The fix keeps correctness while shortening and spreading the contention: a single conditional update rather than read-then-write, counters split into buckets, an admission gate so only as many buyers as units attempt it, and an isolated pool so the queue cannot spread.

3. The paper notes that because concurrent versions are reconciled by merging, an item removed in one version can reappear after the merge if the other version still contains it, since a union of additions cannot tell "never added" from "added then removed". The prevention is to record removals as tombstones with timestamps, and in the merge, drop any item whose latest removal is newer than its latest addition. Additions are unioned and quantities take the maximum, so an item added on either device survives, while a deliberate removal also survives. The tombstones themselves are garbage-collected once all versions that could conflict with them have been merged.

4. Because Redis is an admission filter, not the system of record. Its counter can drift from real stock: tokens can be taken by checkouts that later fail, a Redis failover can lose recent decrements, warehouse stock counts can be corrected, and units can be held in other channels. If Redis were the only check, any of these could produce an oversell or stranded stock with nothing to catch it. Its job is to make sure roughly the right number of buyers reach the inventory database, rejecting the 1.8 million who will not get a unit in microseconds and without touching the database. The database's conditional update and CHECK constraint remain the authority on whether a specific reservation succeeds.

5. It retries with the same idempotency key, which is derived from the order id, so if the first authorisation succeeded the processor returns that same authorisation rather than creating a second. If retries are exhausted and the outcome is still unknown, the saga queries the processor using the idempotency key to learn whether an authorisation exists before deciding anything. Only if the processor confirms there is no authorisation, or reports a decline, does the saga compensate by releasing the reservation, returning the sale token, and cancelling the order. Compensating on an unknown outcome risks cancelling an order for which the customer's funds are held, and retrying without the key is exactly how Section 119.1 authorised 2,300 customers twice.

6. Because the two steps answer different questions at different times. Authorisation at order time confirms the customer can pay and has the issuer hold the funds, which is what checkout needs to confirm the order. Capture moves the money, and doing it when the item ships means the customer is not charged for something that has not left the warehouse. Cancellations and out-of-stock discoveries before shipment then become voids of the authorisation, which are cheaper and faster than refunds and do not show the customer a charge and a reversal. The cost is that authorisations expire after a period set by the card network, so items that ship much later need re-authorisation, which the order service must handle.

7. Because availability changes on a very different timescale from product content, and on the timescale that matters to customers. Full product documents are built through enrichment and reindexing pipelines tuned for throughput, where a lag of minutes is acceptable for a description or an image. If "sold out" travels the same path, search keeps showing the item as available long after the inventory reached zero, customers click through to a page that says otherwise, and on sale day that is millions of wasted visits. A separate small stream carrying only availability and price changes, applied as partial updates or joined at query time, keeps search within seconds of the inventory service, while checkout's conditional update remains the final authority.

## 119.19 Hands-on Exercise

**Part 1: oversell.** Implement read-check-write inventory on PostgreSQL with 1,000 units. Run 5,000 concurrent buyers and count orders accepted. Replace it with the conditional update and CHECK constraint and confirm exactly 1,000.

**Part 2: the hot row.** Run the conditional-update version with 50,000 concurrent buyers against one row and measure throughput and p99. Split the stock into 50 buckets and measure again. Then put the Redis sale gate in front and measure database load.

**Part 3: shared pools.** Run a second, ordinary product's checkout concurrently with Part 2's load through a shared connection pool and observe its failures. Move the hot SKU to its own pool and repeat.

**Part 4: fan-out tail.** Build a product page aggregator with 30 mock dependencies, each with a 1 percent chance of a 500 ms delay. Measure page p50, p99 sequentially, in parallel without deadlines, and in parallel with deadlines and optional components.

**Part 5: cart merges.** Simulate two devices editing one cart during a partition, including a removal on one and an addition on the other. Merge without tombstones and observe the deleted item return; add tombstones and repeat.

**Part 6: the payment timeout.** Build a mock processor that sometimes authorises and then times out. Run checkout with retries but no idempotency key, count double authorisations, then add the order-derived key and confirm zero.

**Part 7: crash the saga.** Kill the orchestrator after reservation and before authorisation, and after authorisation and before confirmation. Confirm another instance resumes from durable state and every order ends confirmed or fully compensated.

**Part 8: freshness.** Build a search index fed by a slow batch pipeline. Sell out an item and measure how long search shows it as available. Add a separate availability stream with partial updates and measure again.

## 119.20 Further Reading

- G. DeCandia et al., "Dynamo: Amazon's Highly Available Key-value Store", SOSP 2007, for the shopping cart's availability requirements and merge semantics.
- Jim Gray, "A Conversation with Werner Vogels", ACM Queue, 2006, on Amazon's service-oriented architecture and page rendering across many services.
- G. Linden, B. Smith, J. York, "Amazon.com Recommendations: Item-to-Item Collaborative Filtering", IEEE Internet Computing, 2003.
- The Amazon Builders' Library: "Timeouts, retries, and backoff with jitter", "Using load shedding to avoid overload", "Workload isolation using shuffle-sharding", "Static stability using Availability Zones", and "Avoiding fallback in distributed systems".
- AWS Well-Architected guidance, "Reducing the Scope of Impact with Cell-Based Architecture".
- Shopify Engineering, "A Pods Architecture to Allow Shopify to Scale" and "Surviving Flashes of High-Write Traffic Using Scriptable Load Balancers".
- Jeffrey Dean and Luiz André Barroso, "The Tail at Scale", Communications of the ACM, 2013, for fan-out tail latency.
- Chris Richardson, *Microservices Patterns*, on sagas and the transactional outbox.
- Chapters in this book: 20 (Idempotency), 26 (Microservices), 32 (CDN), 33 and 34 (Caching and Invalidation), 46 (Leaderless Databases), 52 (Distributed Transactions), 56 (Event Driven Architecture), 57 (CQRS), 59 (Saga Pattern), 60 (Circuit Breaker), 61 (Retry Patterns), 62 (Rate Limiting), 75 to 79 (estimation), 120 (Search Engine), 121 (Payment Gateway and the Stripe Flow), and 124 (Ticket Booking, for another contended-inventory problem).

---

**Next chapter: Chapter 120, Search Engine.** How a query becomes a ranked list in milliseconds: crawling, building an inverted index, sharding it by document and by term, ranking with relevance and signals, and keeping the index fresh as the corpus changes.
