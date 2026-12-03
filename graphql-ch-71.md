# Chapter 71: GraphQL

## 71.1 Problem Statement

The tracking platform's mobile app has a home screen called "My shipments". For each of the customer's twenty most recent shipments it shows the tracking code, status, the latest scan, the ETA, and the warehouse city. The REST API from Chapter 69 serves it faithfully.

**Rendering the screen takes 61 requests.** One `GET /v1/shipments?limit=20`, then for each shipment `GET /v1/shipments/{id}/events?limit=1`, `GET /v1/etas/{id}`, and `GET /v1/warehouses/{warehouseId}`. On a mobile network with 150 milliseconds of round-trip time, even with parallelism the screen's p50 is 3.1 seconds.

**It downloads 84 KB to display 9 KB.** Each shipment representation carries forty fields because it was designed for every client at once. The screen uses six.

**The web team wants a different screen with different fields,** so the backend team adds `GET /v1/mobile/home-screen`, a bespoke endpoint. Within a year there are fourteen of these, each owned by nobody, each a copy of the same joins with different fields.

The platform adopts GraphQL. The client sends one query naming exactly the fields it wants, and the home screen arrives in one round trip, 9 KB, in 600 milliseconds. Then the incidents start.

**One query produced 1,251 database queries.** The home screen query for fifty shipments resolved each shipment's warehouse, latest event, ETA, and carrier one at a time. Database CPU on the shipment cluster tripled in a day.

**A partner's script took down the API for forty minutes.** It nested `warehouse { shipments(first: 100) { warehouse { shipments(first: 100) { ... } } } }` five levels deep, a query that could in principle return ten billion objects. It was syntactically valid, and the server tried.

**The CDN hit rate for public tracking fell from 94 percent to zero,** because every request became `POST /graphql` with the query in the body, and no CDN caches that.

**And dashboards showed 99.98 percent success during an incident in which 9 percent of responses contained errors.** GraphQL returns `200 OK` with an `errors` array, and the monitoring counted status codes.

**GraphQL moves the decision about what to fetch from the server to the client. That solves over-fetching and under-fetching, and it hands every client the ability to ask for something expensive.**

## 71.2 Why This Problem Exists

**Different screens need different shapes of the same data,** and a REST resource has exactly one shape. Either it carries every field any client might want (over-fetching) or clients make several calls and assemble the result themselves (under-fetching). Both get worse as clients multiply.

**Round trips dominate mobile latency.** Chapter 7's arithmetic: on a high-latency network the number of sequential round trips matters more than bytes or server time, and a screen that needs dependent calls (list first, then details per item) pays at least two round trips however much parallelism the client uses.

**Bespoke endpoints solve it by moving the client's needs onto the server team.** That is the backend-for-frontend pattern from Chapter 28, and it works, but each new screen becomes a server change, a deploy, and an endpoint to maintain forever.

**Letting the client choose the shape means the server no longer knows the cost of a request in advance.** A REST endpoint has a bounded, known cost per call. A GraphQL query's cost depends on what it asks for, and a nested query can be exponentially expensive.

**And GraphQL reuses HTTP as a transport rather than as a protocol,** exactly the move Chapter 69 warned about, so the caching and error semantics HTTP provided must be rebuilt at the GraphQL layer.

## 71.3 Real World Analogy

Two ways of eating out.

**A set menu is REST.** The kitchen decides what each dish contains. Ordering is fast and predictable, the kitchen can prepare popular dishes in advance (caching), and the cost of each dish is known. But if you want the fish from dish 3 and the salad from dish 7, you order both dishes and leave most of each, and if you want five things you place five orders and wait for each.

**Ordering from a written list of ingredients is GraphQL.** The restaurant publishes everything it has, with exactly how each item can be combined (the schema). You write one order naming precisely what you want on one plate, and it arrives in one trip. Nothing is wasted.

**But the kitchen now has new problems.** If the order says "for each guest, bring the dish of every other guest, and for each of those, the dish of every other guest", a valid order can occupy the kitchen all night: that is the nested query. If the cook fetches each ingredient from the store room one at a time instead of gathering the whole order's needs in one trip, the store room becomes the bottleneck: that is N+1, and the fix is a runner who collects every request for a moment and makes one trip (DataLoader). And because every plate is different, nothing can be prepared in advance unless the restaurant agrees to accept only orders from a known list, which is persisted queries.

## 71.4 Simple Explanation

**GraphQL is a query language and runtime for APIs: the server publishes a typed schema of everything it can return, and each client sends a query describing exactly the fields it needs, receiving a response of exactly that shape, usually in one request.**

The home screen from Section 71.1, as one query:

```graphql
query HomeScreen {
  myShipments(first: 20) {
    edges {
      node {
        trackingCode
        status
        latestEvent { location at }
        eta { minutes }
        warehouse { city }
      }
    }
  }
}
```

```json
{
  "data": {
    "myShipments": {
      "edges": [
        { "node": { "trackingCode": "TRK9F31", "status": "IN_TRANSIT",
                    "latestEvent": { "location": "Pune hub", "at": "2026-12-03T08:14:00Z" },
                    "eta": { "minutes": 95 },
                    "warehouse": { "city": "Mumbai" } } }
      ]
    }
  }
}
```

**The response mirrors the query.** Sixty-one requests become one, and 84 KB becomes 9 KB.

**Three operation types:**

```
query         read; fields may execute in parallel
mutation      write; top-level fields execute in order
subscription  a stream of results, usually over WebSockets (Chapter 73)
```

**What changes compared with REST:**

| REST | GraphQL |
|---|---|
| Many endpoints, one shape each | **One endpoint, any shape the schema allows** |
| Server decides the fields | **Client decides the fields** |
| Cost per request known in advance | **Cost depends on the query: must be analysed** |
| HTTP caching works out of the box | **POST bodies: HTTP caching mostly lost** |
| Status codes signal errors | **`200` with an `errors` array, partial data** |
| Versioned by URL or date | **Evolved continuously: add fields, deprecate old ones** |
| Contract in OpenAPI (optional) | **Contract is the schema (mandatory, introspectable)** |

**Read the right-hand column as a list of things you must now build deliberately.** The rest of the chapter is those things.

## 71.5 Technical Deep Dive

### 71.5.1 The schema

**The schema is the contract,** written in the GraphQL Schema Definition Language (SDL):

```graphql
type Query {
  shipment(trackingCode: ID!): Shipment
  myShipments(first: Int = 20, after: String, status: ShipmentStatus): ShipmentConnection!
}

type Mutation {
  createBooking(input: CreateBookingInput!): CreateBookingResult!
}

type Subscription {
  trackingEvents(trackingCode: ID!): TrackingEvent!
}

type Shipment {
  id: ID!
  trackingCode: String!
  status: ShipmentStatus!
  latestEvent: TrackingEvent
  events(first: Int = 10): [TrackingEvent!]!
  eta: Eta                       # nullable: comes from another service
  warehouse: Warehouse!
  declaredValue: Money @deprecated(reason: "Use insurance.declaredValue")
}

type Warehouse {
  id: ID!
  city: String!
  shipments(first: Int = 20, after: String): ShipmentConnection!
}

type TrackingEvent { location: String!, status: ShipmentStatus!, at: DateTime! }
type Eta { minutes: Int!, confidence: Float! }

# Relay-style cursor pagination (Chapter 69's keyset cursors, standardised)
type ShipmentConnection { edges: [ShipmentEdge!]!, pageInfo: PageInfo! }
type ShipmentEdge { cursor: String!, node: Shipment! }
type PageInfo { hasNextPage: Boolean!, endCursor: String }

enum ShipmentStatus { CREATED IN_TRANSIT OUT_FOR_DELIVERY DELIVERED }

input CreateBookingInput {
  idempotencyKey: ID!
  origin: ID!
  destinationPostcode: String!
  weightKg: Float!
}

union CreateBookingResult = BookingCreated | ValidationFailed | SlotUnavailable
type BookingCreated { shipment: Shipment! }
type ValidationFailed { field: String!, message: String! }
type SlotUnavailable { nextAvailable: DateTime! }

scalar DateTime
type Money { amountMinor: Int!, currency: String! }
```

**Three schema decisions matter more than the rest.**

**Nullability is an availability decision, not a type detail.** `!` means "never null". If a non-null field fails to resolve, the null propagates up to the nearest nullable parent, so an error in a non-null `eta` inside a list of non-null shipments would blank the entire list. `eta` is nullable because it depends on another service that can fail; a missing ETA should cost one field, not the screen.

**Lists are paginated connections, never bare unbounded lists,** because `Warehouse.shipments` might have two million entries and a client will eventually ask for all of them.

**Evolution is additive with deprecation, not versioning.** Clients select fields explicitly, so adding a field affects nobody, and `@deprecated` marks a field for removal while usage is measured per client. GraphQL APIs typically have no `/v2`; Chapter 69's tolerant-reader rule is built into the query model.

### 71.5.2 Execution: resolvers

**A GraphQL server executes a query in three steps: parse, validate against the schema, execute.** Execution walks the query tree and calls a resolver for each field. A field without a custom resolver reads the property of the same name from its parent object.

```
myShipments(first: 20)           -> 1 resolver call, returns 20 shipments
  each shipment:
    trackingCode, status         -> property reads, free
    latestEvent                  -> resolver, called 20 times
    eta                          -> resolver, called 20 times
    warehouse                    -> resolver, called 20 times
```

In Spring for GraphQL, resolvers are annotated controller methods:

```java
@Controller
public class ShipmentGraphController {

    private final ShipmentRepository shipments;
    private final WarehouseRepository warehouseRepository;

    public ShipmentGraphController(ShipmentRepository shipments,
                                   WarehouseRepository warehouseRepository) {
        this.shipments = shipments;
        this.warehouseRepository = warehouseRepository;
    }

    @QueryMapping
    public Optional<Shipment> shipment(@Argument String trackingCode) {
        return shipments.findByTrackingCode(trackingCode);
    }

    @QueryMapping
    public ShipmentConnection myShipments(@Argument int first, @Argument String after,
                                          @AuthenticationPrincipal Customer customer) {
        int limit = Math.min(first, 100);               // server-side cap, always
        return shipments.pageForCustomer(customer.id(), PageCursor.decodeOrNull(after), limit);
    }

    // NAIVE: called once per shipment. This is Section 71.1's 1,251 queries.
    @SchemaMapping(typeName = "Shipment", field = "warehouse")
    public Warehouse warehouseNaive(Shipment shipment) {
        return warehouseRepository.findById(shipment.warehouseId()).orElseThrow();
    }
}
```

**The resolver model is what makes GraphQL flexible,** because any field can be backed by any source, a database, another service over gRPC (Chapter 70), or a cache. **It is also what makes it slow by default,** because each resolver runs in isolation, unaware that nineteen siblings are about to make the same kind of call.

### 71.5.3 The N+1 problem and DataLoader

```
QUERY: 50 shipments, each with warehouse, latestEvent, eta, carrier,
       and 20 of those also expand events(first: 10) { carrier }

  1     SELECT shipments ... LIMIT 50
  50    SELECT warehouse WHERE id = ?          (one per shipment)
  50    SELECT latest event WHERE shipment = ?
  50    ETA gRPC calls
  50    SELECT carrier WHERE id = ?
  50    SELECT events WHERE shipment = ? LIMIT 10   (one per shipment)
  1,000 SELECT carrier WHERE id = ?            (one per event)
  ----
  1,251 round trips for one screen
```

**The fix is batching: collect every key requested at one level of the tree, then load them all in one call.** That is the DataLoader pattern, originally from Facebook, implemented in graphql-java as `java-dataloader`. Spring for GraphQL exposes it directly as `@BatchMapping`:

```java
@Controller
public class ShipmentBatchResolvers {

    private final WarehouseRepository warehouses;
    private final TrackingEventRepository events;
    private final EtaClient etaClient;

    public ShipmentBatchResolvers(WarehouseRepository warehouses,
                                  TrackingEventRepository events, EtaClient etaClient) {
        this.warehouses = warehouses;
        this.events = events;
        this.etaClient = etaClient;
    }

    // Called ONCE with all 50 shipments at this level of the query.
    @BatchMapping
    public Map<Shipment, Warehouse> warehouse(List<Shipment> shipments) {
        Set<Long> ids = shipments.stream().map(Shipment::warehouseId).collect(toSet());
        Map<Long, Warehouse> byId = warehouses.findAllById(ids).stream()
                .collect(toMap(Warehouse::id, w -> w));
        Map<Shipment, Warehouse> result = new LinkedHashMap<>();
        for (Shipment s : shipments) {
            result.put(s, byId.get(s.warehouseId()));
        }
        return result;
    }

    // One SQL query for the latest event of every shipment in the batch.
    @BatchMapping
    public Map<Shipment, TrackingEvent> latestEvent(List<Shipment> shipments) {
        List<Long> ids = shipments.stream().map(Shipment::id).toList();
        Map<Long, TrackingEvent> latest = events.findLatestForShipments(ids);
        Map<Shipment, TrackingEvent> result = new LinkedHashMap<>();
        for (Shipment s : shipments) {
            result.put(s, latest.get(s.id()));          // null allowed: field is nullable
        }
        return result;
    }

    // One batched gRPC call instead of fifty (Chapter 70).
    @BatchMapping
    public Mono<Map<Shipment, Eta>> eta(List<Shipment> shipments) {
        return etaClient.estimateBatch(shipments.stream().map(Shipment::trackingCode).toList())
                .map(byCode -> {
                    Map<Shipment, Eta> result = new LinkedHashMap<>();
                    for (Shipment s : shipments) {
                        result.put(s, byCode.get(s.trackingCode()));
                    }
                    return result;
                })
                .onErrorReturn(Map.of());               // ETA down: fields null, screen survives
    }
}
```

```sql
-- findLatestForShipments: one query for the whole batch.
SELECT DISTINCT ON (shipment_id) shipment_id, location, status, occurred_at
  FROM tracking_events
 WHERE shipment_id = ANY(:ids)
 ORDER BY shipment_id, occurred_at DESC;
```

```
AFTER BATCHING:
  1  shipments
  1  warehouses       WHERE id = ANY(...)
  1  latest events    DISTINCT ON
  1  ETA batch call
  1  events           for 20 shipments
  1  carriers         for every carrier id at both levels, de-duplicated
  --
  6  round trips, independent of page size
```

**DataLoader also de-duplicates and caches within one request,** so fifty shipments from three warehouses load three warehouses, not fifty. **That cache is per request, deliberately:** a cross-request cache is Chapter 33's problem, with Chapter 34's invalidation, and mixing the two causes one user's data to leak into another's response.

**The rule:** any resolver that does I/O and can appear inside a list must be batched. Treat an unbatched resolver on a list element as a bug, and catch it in tests by asserting the query count for a representative query.

### 71.5.4 Protecting the server from the client

Section 71.1's partner query was valid against the schema. **Validation tells you a query is well-formed, not that it is affordable.** Four defences, in increasing strength.

**1. Depth limits** reject queries nested beyond a fixed depth. Crude, and they stop the cyclic `warehouse -> shipments -> warehouse` attack.

**2. Pagination caps** on every connection: `first` is required or defaulted, and capped server-side (100 here). Without them the remaining defences cannot estimate anything.

**3. Cost analysis** computes a query's cost before executing it, multiplying by page sizes, and rejects or charges it. This is the GraphQL form of Chapter 62's cost-based rate limiting.

```
myShipments(first: 50)                       50
  warehouse                                  50 x 1  = 50
  events(first: 10)                          50 x 10 = 500
    carrier                                  500 x 1 = 500
                                             ------------
                                             cost  1,100

Section 71.1's attack:
  warehouse { shipments(first:100) { warehouse { shipments(first:100) ... } } }
  5 levels  -> 100^5 = 10,000,000,000           REJECTED before execution
```

```java
@Configuration
public class GraphQlProtectionConfig {

    @Bean
    public Instrumentation maxDepth() {
        return new MaxQueryDepthInstrumentation(8);
    }

    // Each field costs 1 plus its children, multiplied by the page size requested.
    @Bean
    public Instrumentation maxComplexity() {
        return new MaxQueryComplexityInstrumentation(2_000, (env, childComplexity) -> {
            Object first = env.getArguments().get("first");
            int pageSize = first instanceof Integer n ? Math.min(n, 100) : 1;
            return pageSize * (1 + childComplexity);
        });
    }
}
```

**Charge the cost against a budget, not only a per-query ceiling.** A client sending ten thousand queries of cost 1,900 each stays under a per-query limit and still saturates the service. GitHub and Shopify both publish their models: each query's computed cost is deducted from a per-client points budget that refills over time, and the remaining budget is returned with each response so clients can pace themselves (Section 71.9).

**4. Trusted documents (persisted query allowlists)** are the strongest defence for first-party clients. At build time the mobile and web apps' queries are extracted, hashed, and registered with the server. At runtime the client sends only the hash, and the server executes only registered queries:

```json
{ "documentId": "sha256:9f31c0...e2", "variables": { "first": 20 } }
```

**An allowlist removes arbitrary queries from the attack surface entirely.** The trade is that only clients you build get this mode; a public GraphQL API for partners must accept arbitrary queries and rely on defences 1 to 3, plus timeouts on execution.

**And always set an execution timeout and a resolver-level deadline,** so that a query that slips past cost analysis still cannot hold a thread for minutes. Chapter 70's deadline propagation applies to every gRPC call a resolver makes.

### 71.5.5 Caching without HTTP caching

**Every query is a `POST` to one URL,** so the CDN, the browser cache, and `ETag` revalidation from Chapter 69 see nothing they can reuse. Section 71.1's 94 percent hit rate became zero. Caching moves to three other places.

**At the edge: persisted queries over `GET`.** Once a query is identified by a hash, it fits in a URL, and a URL is cacheable:

```
GET /graphql?documentId=sha256:4ac1...&variables={"code":"TRK9F31"}
Cache-Control: public, max-age=30

The same hash + variables -> the same URL -> a CDN hit.
```

**Apollo's Automatic Persisted Queries** do this without a build step: the client first sends only the hash; if the server does not recognise it, it replies `PersistedQueryNotFound` and the client resends with the full query, after which the hash is known. **The public tracking lookup returns to the CDN** this way, with a short `max-age` exactly as in Chapter 69.

**On the server: resolver-level caching,** keyed by entity rather than by query, because a thousand differently shaped queries all read the same warehouse. A Redis cache behind the warehouse batch loader (Chapter 35) serves every query shape at once.

**On the client: a normalised cache.** Apollo Client and Relay store each object once, keyed by `__typename` and `id`, so a shipment fetched by the home screen and the detail screen is one cache entry, and a mutation that returns the updated shipment refreshes every screen showing it. **This is why every type should expose a stable `id`:** the client cache depends on it.

**What you cannot easily do is cache whole responses at the server.** The response depends on the exact selection set, the variables, and the caller's permissions, so the key space is effectively unbounded and permission mistakes leak data. Cache entities, not responses.

### 71.5.6 Errors and partial results

A GraphQL response can contain data and errors at the same time:

```json
{
  "data": {
    "myShipments": {
      "edges": [
        { "node": { "trackingCode": "TRK9F31", "eta": null, "warehouse": { "city": "Mumbai" } } }
      ]
    }
  },
  "errors": [
    {
      "message": "ETA service unavailable",
      "path": ["myShipments", "edges", 0, "node", "eta"],
      "extensions": { "classification": "UNAVAILABLE" }
    }
  ]
}
```

**Partial success is a feature:** one failing service costs one field, which is exactly why `eta` was made nullable in Section 71.5.1. **It is also why status-code monitoring is blind.** Most GraphQL servers return `200` for any response that executed, so the error rate lives inside the body. Section 71.1's 9 percent errors behind 99.98 percent "success" is the predictable result. Count `errors` entries per operation name and per error classification, and alert on those.

**Distinguish two kinds of failure, because they deserve different mechanisms:**

```
SYSTEM ERRORS   the ETA service is down, a timeout, a bug
                -> the errors array, nullable fields, metrics and alerts

DOMAIN OUTCOMES "slot unavailable", "postcode invalid"
                -> part of the SCHEMA, as union result types
                   the client is forced to handle each case by type
```

```java
@MutationMapping
public CreateBookingResult createBooking(@Argument CreateBookingInput input) {
    // Idempotency key in the input: mutations are POSTs in disguise (Chapter 20).
    return bookings.create(input);   // returns BookingCreated, ValidationFailed,
                                     // or SlotUnavailable; Spring for GraphQL maps
                                     // each Java class to the union member of the same name
}
```

```graphql
mutation {
  createBooking(input: { idempotencyKey: "6c1e0a3e", origin: "WH-7",
                         destinationPostcode: "411001", weightKg: 2.4 }) {
    __typename
    ... on BookingCreated  { shipment { trackingCode } }
    ... on SlotUnavailable { nextAvailable }
    ... on ValidationFailed { field message }
  }
}
```

**Errors-as-data makes expected outcomes typed and discoverable** in the schema, rather than strings in `errors` that clients parse by message text. The GraphQL over HTTP specification work also defines a `application/graphql-response+json` media type under which request-level failures (unparseable or invalid queries) use 4xx status codes, which restores some of HTTP's semantics at the transport layer.

### 71.5.7 Mutations, subscriptions, and authorization

**Mutations are not idempotent by nature,** any more than `POST` is. A mutation retried after a network failure creates a second booking unless it carries an idempotency key, which is why `idempotencyKey` is a required field of `CreateBookingInput`. Chapter 20's protocol applies unchanged.

**Subscriptions push results to clients,** typically over a WebSocket using the `graphql-transport-ws` protocol:

```java
@SubscriptionMapping
public Flux<TrackingEvent> trackingEvents(@Argument String trackingCode) {
    // Backed by Kafka (Chapter 53) through a per-instance fan-out;
    // each subscriber receives only events for its tracking code.
    return trackingEventStream.forTrackingCode(trackingCode);
}
```

**They inherit every WebSocket concern of Chapter 73:** long-lived connections, sticky state, reconnection, and fan-out across instances. Many teams use subscriptions sparingly and prefer polling a cheap query, or Server-Sent Events (Chapter 74), for low-frequency updates.

**Authorization belongs in the domain layer, not the resolver.** The same `Shipment` can be reached through `shipment(trackingCode:)`, through `myShipments`, and through `warehouse { shipments }`. An ownership check written only in the top-level resolver is bypassed by the nested path, which is a classic GraphQL data leak. Check access where the data is loaded, in the service or repository the resolvers call, so every path through the graph passes the same check (Chapter 66).

**Introspection lets any client download the whole schema.** It powers tooling and is how a public API is meant to be explored; for a private first-party API it is often disabled in production, alongside trusted documents, so the schema is not handed to an attacker as a map.

### 71.5.8 One graph, many services: federation

**A single GraphQL server in front of nine services becomes Chapter 28's overgrown gateway:** one team owns a schema that every other team needs to change. Federation splits it.

```
SUBGRAPHS (each owned by a service team)
  shipment subgraph:   type Shipment @key(fields: "id") { id trackingCode status }
  eta subgraph:        type Shipment @key(fields: "id") { id eta: Eta }
  warehouse subgraph:  type Warehouse @key(fields: "id") { id city }

ROUTER
  composes the subgraphs into one SUPERGRAPH schema
  plans each query: which subgraph resolves which field
  calls subgraphs (in parallel where possible), merges the result
```

```mermaid
graph LR
    C[Clients] --> R[Router<br/>supergraph schema<br/>query planning]
    R --> S1[Shipment subgraph<br/>Spring Boot]
    R --> S2[ETA subgraph]
    R --> S3[Warehouse subgraph]
    S1 --> D1[(PostgreSQL)]
    S2 --> D2[(Redis)]
    S3 --> D3[(PostgreSQL)]
```

**Each team owns its types and fields and deploys independently,** while clients still see one graph. The cost is a router to operate, a composition step that must run in CI so that one team's change cannot break the supergraph, and query plans that can turn one client query into several sequential subgraph calls, which brings Chapter 7's fan-out latency back. Netflix's published account of moving to federation (Section 71.9) is the standard reference.

## 71.6 Architecture Diagram

```mermaid
graph TB
    M[Mobile app<br/>trusted documents<br/>normalised client cache] --> CDN[CDN<br/>caches GET persisted queries<br/>public tracking: max-age=30]
    W[Web app] --> CDN
    P[Partners<br/>arbitrary queries] --> CDN
    CDN --> GQL[GraphQL server / router<br/>parse, validate<br/>depth + cost limits<br/>points budget per client]
    GQL --> RES[Resolvers<br/>BatchMapping / DataLoader<br/>per-request batching]
    RES --> SH[Shipment service<br/>authorization here]
    RES -->|gRPC batch| ETA[ETA service]
    RES --> RC[(Redis<br/>entity cache)]
    SH --> DB[(PostgreSQL)]
    GQL --> MON[Metrics on errors array<br/>per operation name]
```

```
  mobile (trusted documents)   web   partners (arbitrary queries)
          \                     |      /
   CDN    GET /graphql?documentId=... cached (public data, short max-age)
          POST bodies pass through uncached
            |
   GRAPHQL SERVER / ROUTER
            |  parse -> validate against schema
            |  depth limit (8), cost analysis (pageSize x children)
            |  points budget per client, refilled over time
            |  execution timeout
            |  first-party: execute only registered document hashes
            v
   RESOLVERS   @BatchMapping: one load per field per LEVEL, not per item
            |  per-request DataLoader cache (never shared across requests)
            |-- shipment service   <- authorization enforced HERE, on every path
            |-- ETA service        <- one batched gRPC call, nullable on failure
            |-- Redis              <- entity cache, keyed by type + id
            v
   PostgreSQL

   MONITORING counts the `errors` array per operation, not HTTP status
```

## 71.7 Request Flow

```mermaid
sequenceDiagram
    participant C as Mobile app
    participant E as CDN
    participant G as GraphQL server
    participant L as DataLoader
    participant S as Shipment DB
    participant T as ETA service

    C->>E: GET /graphql?documentId=sha256:9f31 (HomeScreen)
    E->>G: miss (per-user data, not cached at edge)
    G->>G: known hash, validate, cost 140 of 2,000
    G->>S: SELECT 20 shipments
    S-->>G: 20 rows
    Note over G,L: 20 x warehouse, 20 x latestEvent, 20 x eta<br/>are queued, not executed
    L->>S: warehouses WHERE id = ANY(3 ids)
    L->>S: latest events DISTINCT ON (20 ids)
    L->>T: estimateBatch(20 codes)
    T--xL: UNAVAILABLE
    L-->>G: warehouses, events, eta = null
    G-->>C: 200 {data: ..., eta null, errors: [path ...eta]}
    Note over C,G: one round trip, 4 backend calls,<br/>screen renders without ETAs
    G->>G: record error UNAVAILABLE for operation HomeScreen
```

1. **The client sends a registered document hash,** so the server executes a known query whose cost it has already accepted.
2. **Cost is computed before execution,** and the query is charged against the client's budget.
3. **Resolvers at the same level are batched,** so twenty items cost one load per field, not twenty.
4. **A failing dependency nulls one nullable field** and adds an entry to `errors`; the rest of the screen renders.
5. **Monitoring records the error by operation name,** because the HTTP status is `200`.

## 71.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Schema (SDL) | The contract and type system | Non-null fields on fallible data blank whole lists | Nullable fields where dependencies can fail |
| Parser and validator | Rejects malformed queries | Valid but ruinously expensive queries pass | Depth and cost analysis after validation |
| Resolvers | Fetch each field | One I/O call per item: N+1 | `@BatchMapping` / DataLoader for any list field |
| DataLoader cache | De-duplicates within a request | Shared across requests, leaking data | Per-request only |
| Connections | Paginated lists | Unbounded lists | `first` required or defaulted, capped |
| Cost analysis | Bounds work per query | Absent, so one query takes down the API | Reject above a ceiling; charge a budget |
| Trusted documents | Allowlist for first-party clients | Arbitrary queries from anyone | Hash registry; reject unknown in production |
| Persisted queries over `GET` | Restores CDN caching | Everything `POST`, zero hit rate | Hash in URL, `Cache-Control` on public data |
| Normalised client cache | Consistent data across screens | Types without stable ids | `id` on every type |
| Errors array | Partial failure reporting | Invisible to status-code monitoring | Metrics on `errors` per operation |
| Union result types | Typed domain outcomes | Outcomes as error strings | `Result = Success \| FailureA \| FailureB` |
| Authorization | Access control | Checked only in top-level resolvers | Enforced in the domain layer, every path |
| Federation router | One graph across teams | Composition breaks; sequential plans | Composition checks in CI; watch query plans |

## 71.9 Production Example

**Facebook** created GraphQL in 2012 for its native mobile apps, for exactly Section 71.1's reason: the news feed needed nested, differently shaped data on high-latency mobile networks, and REST endpoints either over-fetched or needed many round trips. It was open-sourced in 2015, and the DataLoader pattern and the Relay client, with its connection-based pagination and normalised cache, came from the same work. Facebook's Relay also popularised persisted queries, sending only an identifier for queries compiled at build time.

**GitHub's public API v4 is GraphQL,** and its published rate limiting is the clearest example of Section 71.5.4: before execution, the server calculates how many nodes a query could return from its `first` and `last` arguments, converts that into a point cost, and deducts it from an hourly points budget. Queries must supply pagination arguments on connections, and a query exceeding a node limit is rejected outright. The `rateLimit` field lets a client ask what a query will cost.

**Shopify's Admin GraphQL API** publishes a calculated query cost model: each field carries a cost, connections multiply by the requested page size, mutations cost more than reads, and the requested and actual costs plus the remaining bucket are returned in the response `extensions`. The bucket refills at a fixed rate, which is Chapter 62's leaky bucket applied to query cost.

**Netflix** published how it moved from a single monolithic GraphQL API to a federated graph, in which domain teams own subgraphs and a gateway composes them, which is Section 71.5.8. Netflix also open-sourced its DGS framework for building GraphQL services in Spring Boot, and it now builds on Spring for GraphQL, the framework used in this chapter's examples.

**Apollo** documents Automatic Persisted Queries and `GET` requests for CDN caching, which is the standard mechanism for Section 71.5.5's edge caching, and its federation specification is the most widely used implementation of the router model.

## 71.10 Advantages

- **Clients fetch exactly what they need,** ending over-fetching.
- **One round trip for nested data,** ending under-fetching and waterfalls of dependent calls.
- **A strongly typed, introspectable schema** that drives tooling, validation, and generated client code.
- **Clients evolve without server changes** for new combinations of existing fields.
- **Additive evolution with deprecation** instead of versioned endpoints.
- **Partial results** let one failing dependency cost one field rather than the whole response.
- **Typed domain outcomes** through union result types.
- **Federation lets many teams own one graph.**

## 71.11 Limitations

- **Query cost is unknown until analysed,** so the server must defend itself explicitly.
- **N+1 by default;** batching is mandatory engineering, not an optimisation.
- **HTTP caching is mostly lost** without persisted queries over `GET`.
- **Errors arrive with `200`,** so standard monitoring and client libraries need adapting.
- **Authorization is easy to get wrong** because data is reachable through many paths.
- **More server complexity** than a REST endpoint: a runtime, a schema, cost rules, loaders.
- **Subscriptions carry all of WebSockets' operational cost.**
- **File uploads, binary data, and simple CRUD** are awkward or overkill.
- **Rate limiting by request count is meaningless;** it must be cost-based.

## 71.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| GraphQL over REST | Client-shaped responses, one round trip | Cost analysis, batching, caching rebuilt | Over-fetching, waterfalls, bespoke endpoints |
| Nullable fields for fallible data | Partial results survive failures | Clients handle nulls | One failure blanks the screen |
| DataLoader batching | Queries per level, not per item | Async resolver code; batch endpoints needed | N+1: thousands of queries per request |
| Cost analysis and budgets | Bounded work per client | A cost model to define and publish | One valid query takes down the API |
| Trusted documents | No arbitrary queries; small requests | Build step; first-party clients only | The full schema is an attack surface |
| Persisted queries over `GET` | CDN caching returns | Hash registry, URL length limits | Zero edge hit rate |
| Entity caching, not response caching | Shared across query shapes | Per-type invalidation | Unbounded key space and permission leaks |
| Errors as union types | Typed, discoverable outcomes | Larger schema | Clients parse error strings |
| Federation | Team ownership of one graph | Router, composition, query plans | One team owns everyone's schema |

The trade at the centre: **you give clients the power to shape the response, and in exchange you take on responsibility for every query they could write.** For many varied clients on slow networks that is a good trade. For one client calling simple CRUD, it is cost without benefit.

## 71.13 Common Mistakes

- **Unbatched resolvers on list fields,** producing N+1 queries.
- **No depth, pagination, or cost limits,** so a valid query is a denial of service.
- **Rate limiting by request count** when request cost varies by orders of magnitude.
- **Unbounded list fields** instead of connections with capped `first`.
- **Non-null fields that depend on fallible services,** blanking whole responses.
- **Monitoring HTTP status codes** and missing every GraphQL error.
- **Authorization only in top-level resolvers,** bypassed through nested paths.
- **Sharing the DataLoader cache across requests.**
- **Caching whole responses** keyed by query text, leaking data across permissions.
- **Mutations without idempotency keys.**
- **Expected outcomes as error strings** instead of typed results.
- **Types without stable `id`s,** breaking client normalised caches.
- **Using GraphQL as a thin pass-through to database tables,** exposing storage shape as the API.
- **Adopting it for service-to-service calls** where gRPC fits better.

## 71.14 Interview Questions

1. What problems does GraphQL solve compared with REST, and what new ones does it introduce?
2. Explain the N+1 problem in GraphQL and how DataLoader solves it.
3. How do you stop a client from sending a query that takes down the server?
4. How would you rate limit a GraphQL API?
5. How do you get CDN caching back with GraphQL?
6. How should errors be represented? When do you use the `errors` array versus union types?
7. Why does nullability matter for availability?
8. Where should authorization be enforced in a GraphQL server, and why?
9. What is federation, and when do you need it?
10. When would you choose REST or gRPC over GraphQL?
11. How do you evolve a GraphQL schema without versions?

## 71.15 Production Best Practices

- **Design the schema around client use cases,** not database tables.
- **Make fields from fallible dependencies nullable.**
- **Use connections for every list,** with `first` defaulted and capped on the server.
- **Batch every I/O resolver that can appear under a list,** and test query counts.
- **Keep DataLoader caches per request.**
- **Enforce depth limits, cost analysis, and execution timeouts.**
- **Rate limit by computed cost against a refilling budget,** and return the remaining budget.
- **Use trusted documents for first-party clients;** disable arbitrary queries for them in production.
- **Serve cacheable public queries as persisted queries over `GET`** with `Cache-Control`.
- **Cache entities, not responses.**
- **Monitor the `errors` array** by operation name and classification.
- **Model expected outcomes as union result types.**
- **Require idempotency keys in mutation inputs** that create or move money.
- **Enforce authorization in the domain layer,** reachable by every path.
- **Deprecate fields and measure their usage** before removing them.
- **Run schema composition and breaking-change checks in CI.**

## 71.16 Summary

GraphQL is a query language and runtime in which the server publishes a typed schema and each client asks for exactly the fields it needs, receiving a response of the same shape in one round trip. It answers two costs of REST that grow with the number of clients: over-fetching, where a fixed representation carries forty fields to a screen that uses six, and under-fetching, where a screen needs sixty-one dependent requests. Section 71.1's home screen went from 61 requests and 84 KB to one request and 9 KB, and the fourteen bespoke endpoints stopped multiplying.

**The flexibility moves cost from the server's control to the client's choice,** and three of Section 71.1's incidents follow from that. Resolvers run per field, so a list of fifty shipments with four related fields each makes hundreds of separate loads unless resolvers are batched: DataLoader, exposed in Spring for GraphQL as `@BatchMapping`, collects every key at one level of the tree and loads them in one call, turning 1,251 round trips into six. A schema-valid query can be exponentially expensive, so the server needs depth limits, mandatory capped pagination, cost analysis before execution, and a per-client points budget, which is how GitHub and Shopify publish their limits. For first-party clients the strongest defence is trusted documents: the server executes only queries registered at build time.

**GraphQL uses HTTP as a transport, so HTTP's semantics must be rebuilt.** Every query is a `POST` to one URL, which ends CDN caching until persisted queries put a hash in a `GET` URL that a CDN can cache. Server-side caching works per entity rather than per response, because response keys are unbounded and permission-dependent, and client caches normalise by type and `id`. Errors arrive inside a `200` response alongside partial data, which is a genuine availability feature when fields from fallible dependencies are nullable, and a monitoring blind spot until the `errors` array is counted by operation. Expected domain outcomes belong in the schema as union result types rather than error strings.

**Mutations are still non-idempotent writes,** so they need Chapter 20's keys; authorization must live in the domain layer because the same object is reachable through many paths; and subscriptions bring all of Chapter 73's WebSocket concerns. When one GraphQL server fronting many teams becomes a bottleneck of ownership, federation splits the schema into subgraphs that a router composes, at the cost of a router, composition checks, and query plans that can reintroduce fan-out latency.

The placement rule that Chapters 69 to 71 arrive at together: **REST for public resource APIs where HTTP caching and universality matter, gRPC between your own services where speed, contracts, and deadlines matter, and GraphQL at the edge for varied clients that need differently shaped views of the same graph.** Chapter 131 lays the comparison out as tables.

## 71.17 Quick Revision Notes

- **GraphQL = typed schema + client-chosen fields + one endpoint.** Query, mutation, subscription.
- **Solves over-fetching and under-fetching;** one round trip for nested data.
- **Resolvers per field -> N+1 by default.** Batch with **DataLoader / `@BatchMapping`**: one load per field per level.
- **DataLoader cache is PER REQUEST.**
- **Defend the server:** depth limit, capped `first` on connections, **cost analysis before execution**, timeouts.
- **Rate limit by COST against a refilling budget** (GitHub points, Shopify calculated cost).
- **Trusted documents** (persisted query allowlist) for first-party clients.
- **HTTP caching lost -> persisted queries over `GET`** for the CDN; entity caching on the server; normalised cache on the client.
- **`200` with `errors` + partial `data`.** Monitor the errors array, not status codes.
- **Nullable fields for fallible dependencies;** non-null errors bubble up to the nearest nullable parent.
- **Domain outcomes as union result types.**
- **Mutations need idempotency keys. Authorization in the domain layer, not resolvers.**
- **Federation:** subgraphs per team, a router composes and plans.
- **REST outside for resources, gRPC inside, GraphQL for varied client views.**

## 71.18 Mini Quiz

1. A query for fifty shipments with their warehouses makes fifty-one database queries. Why, and what is the fix?
2. Why must the DataLoader cache be scoped to a single request?
3. A query passes schema validation and still takes down the API. How is that possible, and what defences stop it?
4. Why does GraphQL lose CDN caching, and how do you get it back?
5. The ETA service fails during a home-screen query. With good schema design, what does the client receive?
6. Why can authorization checks in top-level resolvers leak data?
7. Your dashboard shows 99.98 percent success during an incident. What is wrong with the measurement?

**Answers**

1. Because resolvers execute per field per object, in isolation. The `myShipments` resolver makes one query for the fifty shipments, and then the `warehouse` resolver is invoked fifty times, once for each shipment, each issuing its own `SELECT ... WHERE id = ?`, with no knowledge that forty-nine siblings are doing the same. The fix is batching: a DataLoader collects every warehouse id requested at that level of the query, then issues one `WHERE id = ANY(...)` query and distributes the results back to each shipment. In Spring for GraphQL, declaring the resolver as a `@BatchMapping` that receives the list of shipments and returns a map does exactly this. The number of queries then depends on the depth of the query, not on the number of items.

2. Because the cache holds data loaded under one caller's identity and permissions, for one moment in time. Within a request, it de-duplicates safely: fifty shipments from three warehouses load three warehouses, and every reference sees the same consistent value. Shared across requests, it would serve one customer's data to another whose permissions differ, and it would serve stale data indefinitely, since nothing invalidates it. Cross-request caching is a separate concern with its own keys, expiry, and invalidation (Chapters 33 and 34), and it belongs behind the loader at the entity level, not in the loader itself.

3. Validation checks that a query is well-formed and refers only to fields and arguments that exist, not that it is affordable. A query that nests `warehouse { shipments(first: 100) { warehouse { shipments(first: 100) ... } } }` five levels deep is perfectly valid and can request ten billion objects, because each level multiplies by the page size. The defences are a depth limit, which stops cyclic nesting cheaply; mandatory, server-capped pagination on every list; cost analysis that computes the potential size of the result before execution and rejects anything above a ceiling; a per-client budget that the cost is charged against, so many moderately expensive queries are bounded too; execution timeouts; and, for first-party clients, trusted documents so that only pre-registered queries run at all.

4. Because GraphQL sends every query as a `POST` with the query in the body to a single URL, and CDNs and browser caches key on method and URL and do not cache `POST` responses. Every request therefore looks unique and uncacheable. The fix is persisted queries: the query is registered and identified by a hash, so a request can be a `GET` with the hash and variables in the URL. Identical hash and variables produce an identical URL, which a CDN can cache under ordinary `Cache-Control` rules, exactly like a REST endpoint. Apollo's Automatic Persisted Queries register hashes on first use, and trusted documents register them at build time. This only suits public or shared data; per-user responses still bypass the edge.

5. A `200` response whose `data` contains every shipment with its tracking code, status, latest event, and warehouse, with `eta` set to `null` on each, plus an `errors` array with entries whose `path` points to each `eta` field and whose `extensions` classify the error as unavailable. The screen renders without ETAs instead of failing. That outcome depends on `eta` being declared nullable; if it were `Eta!`, the null would propagate up to the nearest nullable ancestor, potentially the entire `myShipments` field, and one failed dependency would blank the whole screen. Nullability in the schema is an availability decision.

6. Because in a graph the same object is reachable through many paths. A check placed in the `shipment(trackingCode:)` resolver that verifies the caller owns the shipment protects that entry point only. The same shipment can be reached through `warehouse(id:) { shipments { ... } }` or through a related object's field, and those resolvers load shipments without passing through the check, so a caller can read shipments they do not own by approaching from another direction. Enforcing authorization in the domain or data-access layer, which every resolver calls, means every path passes the same check.

7. It counts HTTP status codes, and GraphQL servers return `200` for any request that executed, including those where some or all fields failed and the failures are listed in the `errors` array. A response with partial data and errors is a success to the load balancer and the monitoring that reads its logs. The 9 percent of responses with errors were therefore invisible. The fix is to instrument the GraphQL layer itself: record each operation by name, count responses containing errors and the error classifications within them, measure latency per operation, and alert on those. Under the `application/graphql-response+json` media type, request-level failures also use 4xx codes, which helps, but field-level errors will always live in the body.

## 71.19 Hands-on Exercise

**Part 1: count the round trips.** Build the home screen twice: once against REST endpoints, once as a single GraphQL query in Spring for GraphQL. Measure requests, bytes, and latency with 150 milliseconds of injected network delay.

**Part 2: find the N+1.** Implement `warehouse`, `latestEvent`, and `events { carrier }` with `@SchemaMapping`. Enable SQL logging and count queries for fifty shipments. Convert each to `@BatchMapping`, count again, and write a test that fails if the query count exceeds ten.

**Part 3: take down your own server.** Add `Warehouse.shipments` and send a five-level cyclic query. Observe CPU and memory. Add `MaxQueryDepthInstrumentation` and the complexity instrumentation from Section 71.5.4 and confirm the query is rejected before execution.

**Part 4: cost-based rate limiting.** Compute each query's cost and deduct it from a per-client token bucket in Redis (Chapter 62). Return the remaining budget in `extensions`. Show that a client sending many moderately expensive queries is throttled while a client sending cheap ones is not.

**Part 5: restore CDN caching.** Implement persisted queries over `GET` for the public tracking lookup with `Cache-Control: public, max-age=30`. Put a caching proxy in front and measure the hit rate before and after.

**Part 6: partial failure.** Make the ETA service fail. With `eta: Eta!`, observe what the client receives. Change it to nullable and compare. Then add metrics on the `errors` array and confirm the dashboard reflects the failure while HTTP status stays `200`.

**Part 7: an authorization leak.** Put an ownership check only in the `shipment` query resolver, then read another customer's shipment through `warehouse { shipments }`. Move the check into the service layer and confirm both paths are protected.

## 71.20 Further Reading

- The GraphQL specification and the official documentation at graphql.org, including the best-practices pages on pagination, authorization, and caching.
- The GraphQL over HTTP specification draft, for media types and status codes.
- The DataLoader project README (graphql/dataloader), which explains batching and per-request caching in a page.
- Spring for GraphQL reference documentation, especially `@BatchMapping`, instrumentation, and subscriptions.
- GitHub's GraphQL API documentation on rate limits and node limits.
- Shopify's documentation on GraphQL Admin API rate limits and calculated query cost.
- Netflix's technology blog posts on GraphQL federation and the open-source DGS framework.
- Apollo's documentation on Automatic Persisted Queries, CDN caching, and the federation specification.
- *Production Ready GraphQL*, Marc-André Giroux, for schema design, performance, and security in depth.
- Relay's documentation on the cursor connections specification.
- Chapter 7 of this book for round-trip latency, Chapter 20 for idempotency, Chapter 28 for backend-for-frontend gateways, Chapters 33 to 35 for caching, Chapter 62 for cost-based rate limiting, Chapter 66 for authorization, Chapter 69 for REST, Chapter 70 for gRPC, Chapter 73 for WebSockets, and Chapter 131 for the REST versus GraphQL comparison.

---

**Next chapter: Chapter 72, The HTTP Protocol Family.** The transport underneath all three of these API styles: how HTTP/1.1, HTTP/2, and HTTP/3 each attacked head-of-line blocking, at two different layers, and what each version changes about connections, latency, and load balancing.
