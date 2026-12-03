# Chapter 69: REST

## 69.1 Problem Statement

The tracking platform's public API was built in a hurry four years ago. It has 310 customer integrations, and it was described internally as "a REST API" because it uses HTTP and JSON. In one quarter it produced five incidents, each traceable to a single design decision.

**3,100 duplicate shipments in one week.** Shipments are created with `POST /createShipment`. A network change raised the p99 latency of that endpoint from 300 milliseconds to 2.5 seconds, customers' HTTP clients timed out at 2 seconds and retried, and every retry created a new shipment because nothing told the server that the second request was the first one again. Each duplicate produced a real pickup booking and a real courier visit.

**140 integrations broke on a Tuesday.** A developer renamed `estimatedDelivery` to `eta` in the response of `GET /getShipment?id=...`, reasoning that the mobile app was the only consumer. It was not. There was no versioning, no deprecation policy, and no list of who used what.

**Errors were cached at the CDN for ten minutes.** Every error returned `200 OK` with `{"success": false, "error": "..."}` in the body. During a 90-second database failover the CDN cached those 200 responses for public tracking lookups, so customers saw "shipment not found" for ten minutes after the database recovered. The same convention meant customers' retry logic, which keys on status codes, never fired.

**The listing endpoint took nine seconds.** `GET /listShipments?page=4000&size=50` used `OFFSET 199950`, so PostgreSQL read and discarded two hundred thousand rows per request. Because rows were inserted continuously, customers paging through also saw duplicates and skipped records, and a reconciliation job double-billed 0.4 percent of shipments.

**And the public tracking page cost 22,000 origin requests per second** at peak, because `GET /track/{code}` sent `Cache-Control: no-store` on every response. Most tracking codes change state a handful of times in their life, and the platform recomputed the same answer millions of times a day.

None of these were bugs in the usual sense. **Each was a property that HTTP already provides, given away by an API that used HTTP as a tunnel rather than as a protocol.** REST is the discipline of not giving those properties away.

## 69.2 Why This Problem Exists

**The clients are not yours.** A public API is consumed by code you never see, written by teams you never meet, upgraded on schedules you do not control. Every response shape you publish becomes a contract the moment one integration parses it, and you cannot coordinate a change with three hundred strangers.

**The network between you and them is full of software that reads HTTP.** Browsers, CDNs, proxies, gateways, and client libraries all interpret methods, status codes, and caching headers. When an API follows HTTP's semantics, every one of those intermediaries helps it: caches cache, retries retry safely, monitors count errors. When it does not, they actively hurt it, which is the cached 200 error in Section 69.1.

**The network is unreliable,** so a client that sent a request and got no answer does not know whether it happened. Chapter 20's problem arrives in every API that creates things, and the method you choose determines whether retrying is safe.

**The easiest design is a remote procedure call,** because it maps one-to-one onto a function in the codebase: `createShipment`, `getShipment`, `listShipments`. It works perfectly for the first client and accumulates every problem above as the client count grows, because procedure names carry no shared meaning that intermediaries or other developers can rely on.

**And evolution is the normal state of an API, not the exception.** Fields are added every month. An API that has no rules for change will be changed anyway, by whoever needs a field, in whatever way is quickest.

## 69.3 Real World Analogy

A large public library with a standard catalogue.

**Every item has an address.** A call number identifies one book, and the same call number means the same book to every librarian, every visitor, and every other library. That is a resource identifier, a URI.

**There is a small, fixed set of actions, and every desk honours the same meaning for each.** You may look at an item, which changes nothing, so anyone may do it as often as they like and the reading room can keep a photocopy of popular pages to save trips to the stacks. You may return an item, which leaves the library in the same state however many times you hand back the same book. You may request a new acquisition, which is different: submit the form twice and the library may buy two copies, unless the form carries a reference number. Those are `GET`, `PUT`, and `POST`, and the photocopy is a cache.

**The desk does not remember you between visits.** Each request carries your library card, so any librarian at any desk can serve you. That is statelessness, and it is why the library can open more desks at busy times.

**Answers come in standard forms.** "On the shelf", "on loan, back Thursday", "no such item", "you are not allowed in the archive", "come back later, we are closed for stocktaking". A visitor who has never been to this library understands every one of them. That is status codes.

**And when the catalogue is reorganised, old call numbers keep working** for a published period, with a slip telling you the new number. Libraries that renumber overnight lose their visitors. That is versioning and deprecation, and it is Section 69.1's broken Tuesday.

## 69.4 Simple Explanation

**REST is an architectural style for networked APIs in which clients manipulate resources, identified by URIs, through a small uniform set of methods whose meaning is shared by every participant, including the intermediaries in between.**

Roy Fielding defined it in his 2000 dissertation as a set of constraints. Each one buys a property:

```
CONSTRAINT            WHAT IT BUYS
client-server         client and server evolve independently
stateless             any instance can serve any request -> horizontal scaling
cacheable             responses declare whether they may be reused -> CDNs work
uniform interface     same methods, same status codes, everywhere
                      -> intermediaries understand traffic they have never seen
layered system        gateways, proxies, CDNs can be inserted transparently
code on demand        (optional) server may send code to run on the client
```

**The uniform interface is the one that matters most in practice,** and HTTP gives it to you if you use it as designed:

| Method | Meaning | Safe (no side effects) | Idempotent (repeat = same effect) | Cacheable |
|---|---|---|---|---|
| `GET` | Read a representation | **Yes** | **Yes** | **Yes** |
| `HEAD` | `GET` without the body | Yes | Yes | Yes |
| `PUT` | Replace the resource with this representation | No | **Yes** | No |
| `DELETE` | Remove the resource | No | **Yes** | No |
| `POST` | Process this, usually create a subordinate resource | No | **No** | Rarely |
| `PATCH` | Apply a partial modification | No | Not guaranteed | No |

**Read that table as a set of promises to everyone between you and the client.** A CDN may cache a `GET` because it is safe. A client library may retry a `PUT` or a `DELETE` after a timeout because they are idempotent. Nobody may blindly retry a `POST`, which is why Section 69.1's duplicates happened, and why `POST` endpoints that create things need Chapter 20's idempotency key.

**Status code classes are the other half of the shared vocabulary:**

```
2xx  it worked                 200 OK, 201 Created, 202 Accepted, 204 No Content
3xx  look elsewhere / unchanged  301, 304 Not Modified
4xx  YOUR request is wrong     400, 401, 403, 404, 409, 412, 422, 429
     -> do not retry unchanged (except 429 after Retry-After)
5xx  WE failed                 500, 502, 503, 504
     -> retry with backoff if the method is idempotent
```

**Rewritten, Section 69.1's API looks like this:**

```
POST   /v1/shipments                         create (Idempotency-Key required)
GET    /v1/shipments/{id}                    read (ETag, conditional GET)
PATCH  /v1/shipments/{id}                    partial update (If-Match required)
GET    /v1/shipments?status=IN_TRANSIT&cursor=...&limit=50
POST   /v1/shipments/{id}/cancellations      an action, modelled as a resource
GET    /v1/track/{code}                      public, Cache-Control: max-age=30
```

Every line fixes one of the five incidents. The rest of the chapter is why.

## 69.5 Technical Deep Dive

### 69.5.1 Resources, not procedures

**A resource is anything important enough to be named**: a shipment, a booking, a warehouse, a tracking event, a cancellation request. The URI names the thing; the method says what you are doing to it.

```
RPC STYLE (Section 69.1)          RESOURCE STYLE
POST /createShipment              POST   /shipments
GET  /getShipment?id=42           GET    /shipments/42
POST /updateShipmentAddress       PATCH  /shipments/42
POST /cancelShipment?id=42        POST   /shipments/42/cancellations
GET  /listShipmentsForWarehouse   GET    /warehouses/7/shipments
POST /deleteShipment?id=42        DELETE /shipments/42
```

**The difference is not cosmetic.** In the RPC column, every endpoint is a `POST` or a `GET` whose semantics live only in its name, so no proxy, cache, or client library can reason about it. In the resource column, the method carries the semantics, and the URI hierarchy shows relationships.

**Actions that are not CRUD become resources too.** Cancelling a shipment is not deleting it: the shipment still exists, with a cancellation that has its own reason, timestamp, and possibly a refund. Modelling it as `POST /shipments/42/cancellations` creates a cancellation resource you can later `GET`. Google's API design guide offers an alternative for actions that genuinely do not produce a resource: a custom method such as `POST /v1/shipments/42:cancel`. **Either is defensible; inventing a new verb in every path segment is not.**

Rules that hold up in practice:

```
plural nouns for collections          /shipments, not /shipment
ids in the path, filters in the query /shipments/42 vs /shipments?status=...
nest at most one level                /warehouses/7/shipments is fine,
                                      /customers/3/warehouses/7/shipments/42/events is not
                                      (the shipment has its own canonical URI)
no verbs in paths                     except Google-style :customMethod, used sparingly
lowercase, hyphenated                 /tracking-events
```

In Spring Boot:

```java
@RestController
@RequestMapping("/v1/shipments")
public class ShipmentController {

    private final ShipmentService shipments;

    public ShipmentController(ShipmentService shipments) {
        this.shipments = shipments;
    }

    @PostMapping
    public ResponseEntity<ShipmentView> create(
            @RequestHeader("Idempotency-Key") String idempotencyKey,
            @Valid @RequestBody CreateShipmentRequest body) {
        IdempotentResult<ShipmentView> result = shipments.create(idempotencyKey, body);
        ShipmentView created = result.value();
        // 201 with Location: the new resource has an address, and the client is told it.
        return ResponseEntity
                .created(URI.create("/v1/shipments/" + created.id()))
                .eTag(etagOf(created.version()))
                .body(created);
    }

    @GetMapping("/{id}")
    public ResponseEntity<ShipmentView> get(@PathVariable long id, WebRequest request) {
        ShipmentView s = shipments.find(id)
                .orElseThrow(() -> new ShipmentNotFoundException(id));
        String etag = etagOf(s.version());
        // If the client's If-None-Match matches, Spring sets 304 and we send no body.
        if (request.checkNotModified(etag)) {
            return null;
        }
        return ResponseEntity.ok()
                .eTag(etag)
                .cacheControl(CacheControl.noCache().cachePrivate())   // per-customer: revalidate
                .body(s);
    }

    @PostMapping("/{id}/cancellations")
    public ResponseEntity<CancellationView> cancel(
            @PathVariable long id,
            @RequestHeader("Idempotency-Key") String idempotencyKey,
            @Valid @RequestBody CancelRequest body) {
        CancellationView c = shipments.cancel(id, idempotencyKey, body.reason());
        return ResponseEntity
                .created(URI.create("/v1/shipments/" + id + "/cancellations/" + c.id()))
                .body(c);
    }

    private static String etagOf(long version) {
        return "\"v" + version + "\"";
    }
}
```

**A representation is not the database row.** `ShipmentView` is a deliberate public shape, separate from the JPA entity, so that renaming a column never renames a field in 310 integrations. Section 69.1's Tuesday happened because the response was the entity serialised directly.

### 69.5.2 Methods, idempotency, and retries

**The method you choose decides what happens when the network fails,** which it will.

```
Client sends PUT /shipments/42 {address: ...}, times out.
  Did it happen? Unknown.
  Retry it: if it happened, the second PUT sets the same address again.
  End state identical. SAFE.

Client sends POST /shipments {...}, times out.
  Did it happen? Unknown.
  Retry it: if it happened, a SECOND shipment now exists.
  End state different. UNSAFE without an idempotency key.
```

**`PUT` versus `PATCH`** is a frequent point of confusion:

```
PUT   /shipments/42    body = the COMPLETE new representation
                       missing fields are set to defaults or null
                       idempotent by definition

PATCH /shipments/42    body = a description of CHANGES
                       JSON Merge Patch (RFC 7396): send only changed fields,
                         null means "remove"
                       JSON Patch (RFC 6902): a list of operations,
                         [{"op":"replace","path":"/address/city","value":"Pune"}]
                       idempotent if the patch is "set X to Y",
                       NOT idempotent if it is "append to list" or "increment"
```

**In practice, `PATCH` with JSON Merge Patch is the right default for updates,** because clients rarely hold the complete representation and a `PUT` with a stale copy silently reverts other people's changes. That lost update is fixed with conditional requests in Section 69.5.4.

**For `POST`, require an `Idempotency-Key` header.** The full protocol is Chapter 20's; at the API surface it looks like this:

```http
POST /v1/shipments HTTP/1.1
Idempotency-Key: 6c1e0a3e-4f7b-4c1e-9d0a-2b8f5e3a9c11
Content-Type: application/json

{"origin":"WH-7","destination":{"city":"Pune","postcode":"411001"},"weightKg":2.4}
```

```
first request    -> 201 Created, response stored against the key
retry, same key  -> 201 Created, SAME body, SAME shipment id (replayed)
same key, different body -> 422, the key is bound to the first request
original still running   -> 409 with Retry-After
```

**Section 69.1's 3,100 duplicates required one header.** Stripe has required this pattern for every mutating `POST` for years, and the IETF has a draft standardising the `Idempotency-Key` header field.

### 69.5.3 Status codes and errors

**The status code is for machines; the body is for humans and for the machine's next decision.** Section 69.1's `200 {"success": false}` broke three things at once: the CDN cached it, client retry logic ignored it, and every dashboard counting 5xx showed zero errors during the outage.

The codes worth knowing precisely:

| Code | Use it when | Client should |
|---|---|---|
| `200 OK` | Success with a body | Use the body |
| `201 Created` | A resource was created; send `Location` | Store the new URI |
| `202 Accepted` | Accepted for asynchronous processing | Poll the status resource |
| `204 No Content` | Success, nothing to return | Nothing |
| `304 Not Modified` | Conditional `GET`, client's copy is current | Use its cached copy |
| `400 Bad Request` | Malformed syntax, unparseable JSON | Fix the request |
| `401 Unauthorized` | No valid credentials (really "unauthenticated") | Authenticate |
| `403 Forbidden` | Authenticated, not permitted | Stop |
| `404 Not Found` | No such resource (or hidden for privacy) | Stop |
| `409 Conflict` | State conflict, such as cancelling a delivered shipment | Re-read, decide |
| `412 Precondition Failed` | `If-Match` did not match: someone else changed it | Re-read, merge, retry |
| `422 Unprocessable Content` | Well-formed but semantically invalid | Fix the field |
| `428 Precondition Required` | Server requires `If-Match` and none was sent | Send one |
| `429 Too Many Requests` | Rate limited (Chapter 62) | Wait `Retry-After` |
| `500 Internal Server Error` | A bug | Retry idempotent calls with backoff |
| `503 Service Unavailable` | Overloaded or in maintenance | Wait `Retry-After` |

**The error body should be a standard shape, not one invented per endpoint.** RFC 9457, Problem Details for HTTP APIs, defines it, and Spring Framework 6 supports it natively:

```java
@RestControllerAdvice
public class ApiErrorHandler {

    @ExceptionHandler(InvalidStateTransitionException.class)
    public ProblemDetail conflict(InvalidStateTransitionException e) {
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(
                HttpStatus.CONFLICT,
                "Cannot cancel a shipment in state " + e.currentState() + ".");
        pd.setType(URI.create("https://api.tracking.example/problems/invalid-state"));
        pd.setTitle("Invalid state transition");
        // Extension members: machine-readable facts the client can act on.
        pd.setProperty("currentState", e.currentState().name());
        pd.setProperty("allowedActions", e.allowedActions());
        return pd;
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ProblemDetail invalid(MethodArgumentNotValidException e) {
        ProblemDetail pd = ProblemDetail.forStatus(HttpStatus.UNPROCESSABLE_ENTITY);
        pd.setType(URI.create("https://api.tracking.example/problems/validation"));
        pd.setTitle("Request validation failed");
        pd.setProperty("errors", e.getBindingResult().getFieldErrors().stream()
                .map(f -> Map.of("field", f.getField(), "message",
                        String.valueOf(f.getDefaultMessage())))
                .toList());
        return pd;
    }
}
```

```http
HTTP/1.1 409 Conflict
Content-Type: application/problem+json

{
  "type": "https://api.tracking.example/problems/invalid-state",
  "title": "Invalid state transition",
  "status": 409,
  "detail": "Cannot cancel a shipment in state DELIVERED.",
  "instance": "/v1/shipments/42/cancellations",
  "currentState": "DELIVERED",
  "allowedActions": ["RETURN"]
}
```

**`type` is the stable identifier clients branch on,** not `detail`, which is prose and may change. And **never leak stack traces or SQL in `detail`**: that is an information disclosure finding in every security review (Chapter 66).

### 69.5.4 Caching and conditional requests

Section 69.1's last incident: 22,000 origin requests per second for answers that rarely change. HTTP has two mechanisms for this and they solve different problems.

**Freshness: `Cache-Control` says how long a response may be reused without asking.**

```
Cache-Control: public, max-age=30, stale-while-revalidate=60
  public                   shared caches (CDN) may store it
  max-age=30               reuse for 30 s without contacting the origin
  stale-while-revalidate   serve stale for 60 s more while refreshing in background

Cache-Control: private, no-cache
  private                  only the end client may store it (per-user data)
  no-cache                 may store, but MUST revalidate before each use

Cache-Control: no-store
  never store anywhere     (credentials, payment data)
```

**The public tracking endpoint is a textbook case for a short `max-age` at the CDN.** A tracking code's state changes a few times over days; a thirty-second staleness window is invisible to a person refreshing a page and removes almost all origin load for popular codes. Chapter 32 covers the CDN side and Chapter 34 the invalidation side.

**Validation: `ETag` lets a client ask "has it changed?" and get a tiny answer if not.**

```
GET /v1/shipments/42
  <- 200, ETag: "v17", body (2 KB)

GET /v1/shipments/42
If-None-Match: "v17"
  <- 304 Not Modified, no body       (nothing changed: tens of bytes)
  <- 200, ETag: "v18", new body      (it changed)
```

**Derive the ETag from a version column, not from hashing the response body.** Spring's `ShallowEtagHeaderFilter` hashes the body, which saves bandwidth but not work: the server still loads the shipment, serialises it, and hashes it before discovering the client already had it. A version number lets the server answer 304 from a cheap lookup, or even from Redis, without building the response at all.

**The same header pair prevents lost updates.** Two dispatchers load shipment 42 at version 17. Both edit the address. Without coordination, the second write silently overwrites the first. With `If-Match`:

```http
PATCH /v1/shipments/42 HTTP/1.1
If-Match: "v17"
Content-Type: application/merge-patch+json

{"destination": {"postcode": "411002"}}
```

```java
@PatchMapping(path = "/{id}", consumes = "application/merge-patch+json")
public ResponseEntity<ShipmentView> patch(
        @PathVariable long id,
        @RequestHeader(value = "If-Match", required = false) String ifMatch,
        @RequestBody JsonNode mergePatch) {
    if (ifMatch == null) {
        // 428: we refuse unconditional writes to a contended resource.
        throw new PreconditionRequiredException();
    }
    long expectedVersion = parseVersion(ifMatch);           // "v17" -> 17
    ShipmentView updated = shipments.applyMergePatch(id, expectedVersion, mergePatch);
    return ResponseEntity.ok().eTag("\"v" + updated.version() + "\"").body(updated);
}
```

```sql
-- Inside applyMergePatch: optimistic concurrency, enforced by the database.
UPDATE shipments
   SET destination_postcode = :postcode,
       version = version + 1,
       updated_at = now()
 WHERE id = :id
   AND version = :expectedVersion;
-- 1 row  -> success, new version 18
-- 0 rows -> someone else wrote first: respond 412 Precondition Failed
```

**This is Chapter 37's optimistic locking, exposed through HTTP**, so the conflict is detected across the network rather than only inside one transaction. The second dispatcher gets 412, re-reads version 18, and sees the first dispatcher's change before deciding what to do.

### 69.5.5 Pagination

**Offset pagination is the obvious design and it fails twice**, which is Section 69.1's nine-second query and its double billing.

```
GET /shipments?page=4000&size=50
  -> SELECT ... ORDER BY created_at DESC OFFSET 199950 LIMIT 50

COST:        the database reads and discards 199,950 rows. Linear in depth.
CORRECTNESS: a row inserted at the top while the client pages
             shifts every later row down by one.
             The client sees one row twice. A deleted row makes it skip one.
```

**Cursor (keyset) pagination fixes both**, by remembering where the last page ended rather than how many rows came before it:

```sql
-- Composite index makes this a seek, not a scan (Chapter 39).
CREATE INDEX idx_shipments_customer_created
    ON shipments (customer_id, created_at DESC, id DESC);

-- First page
SELECT id, tracking_code, status, created_at
  FROM shipments
 WHERE customer_id = :customerId
 ORDER BY created_at DESC, id DESC
 LIMIT 51;            -- one extra row tells us whether a next page exists

-- Next page: continue strictly after the last row seen.
SELECT id, tracking_code, status, created_at
  FROM shipments
 WHERE customer_id = :customerId
   AND (created_at, id) < (:lastCreatedAt, :lastId)
 ORDER BY created_at DESC, id DESC
 LIMIT 51;
```

**The `id` tie-breaker is not optional.** Two shipments created in the same millisecond would otherwise straddle a page boundary and one would be lost.

**The cursor must be opaque**, so clients cannot construct one and you can change its contents later:

```java
public record PageCursor(Instant createdAt, long id) {
    public String encode() {
        String raw = createdAt.toEpochMilli() + ":" + id;
        return Base64.getUrlEncoder().withoutPadding()
                .encodeToString(raw.getBytes(StandardCharsets.UTF_8));
    }
}
```

```json
{
  "data": [ { "id": 9817, "trackingCode": "TRK9F31", "status": "IN_TRANSIT" } ],
  "nextCursor": "MTczMzIyNTYwMDAwMDo5ODE3",
  "hasMore": true
}
```

**What you give up:** jumping to page 4,000 directly, and an exact total count. Both are almost always things nobody needs. A total count over a large filtered set is itself an expensive query, and an approximate count, or none, serves the user interface just as well. **Cap `limit` on the server** (for example at 100), or one client asking for `limit=1000000` reproduces the nine-second query by other means.

### 69.5.6 Versioning and evolution

**Most changes should not need a new version, because most changes can be made compatible.**

```
COMPATIBLE (ship any time)              BREAKING (needs a version)
add a response field                     remove or rename a field
add an optional request field            change a field's type or meaning
add a new endpoint                       make an optional field required
add a new enum value*                    change a status code for a case
relax a validation rule                  tighten validation
                                         change default behaviour

* only if clients were told to tolerate unknown values
```

**The rule that makes the left column safe is the tolerant reader:** clients must ignore fields they do not recognise and handle enum values they have not seen. Publish it in the API documentation, and build your own SDKs that way (`FAIL_ON_UNKNOWN_PROPERTIES` off in Jackson, an `UNKNOWN` enum fallback), because the producer cannot add a field safely if a consumer crashes on it.

**When a breaking change is unavoidable, there are three common ways to version:**

| Scheme | Example | Strength | Weakness |
|---|---|---|---|
| **URI path** | `/v1/shipments`, `/v2/shipments` | Obvious, cacheable, easy to route at the gateway | Coarse: everything moves at once |
| Header or media type | `Accept: application/vnd.tracking.v2+json` | URI stays stable | Invisible in logs and browsers; easy to forget |
| **Date-based, per account** | `Api-Version: 2026-06-01`, pinned at signup | Fine-grained; each change is its own version | Server must transform responses per version |

**URI major versions are the pragmatic default** for most teams. Stripe's date-based scheme, described in Section 69.9, is the most sophisticated published design and fits an API with thousands of integrators and frequent small changes.

**And retiring a version is a process, not a deploy:**

```
1. Announce with a date, months ahead.
2. Mark responses:   Deprecation: @1767225600          (RFC 9745)
                     Sunset: Thu, 01 Jul 2027 00:00:00 GMT  (RFC 8594)
                     Link: <https://docs.../migrate-v2>; rel="deprecation"
3. Measure usage per API key on the old version.
4. Contact the remaining callers directly.
5. Brownouts: return 410 Gone for short scheduled windows, so
   forgotten integrations fail loudly while someone is watching.
6. Remove.
```

**Section 69.1's Tuesday needed step 3 most of all.** Nobody knew who called the endpoint because nobody measured usage per client. Per-key, per-endpoint, per-version request counts are the only reliable way to know whether a change is safe.

### 69.5.7 Long-running operations and bulk work

**HTTP requests should finish in seconds.** Some operations do not: importing ten thousand shipments, generating a monthly manifest. Holding a connection open for minutes fails at every proxy timeout between client and server. The REST answer is to make the operation itself a resource:

```
POST /v1/shipment-imports           (body: file reference or rows)
  <- 202 Accepted
     Location: /v1/shipment-imports/imp_81
     {"id": "imp_81", "status": "PENDING"}

GET /v1/shipment-imports/imp_81
  <- 200 {"status": "RUNNING", "processed": 4200, "total": 10000}

GET /v1/shipment-imports/imp_81
  <- 200 {"status": "COMPLETED", "succeeded": 9987, "failed": 13,
          "errorsUrl": "/v1/shipment-imports/imp_81/errors"}
```

**The import is a first-class resource,** so it survives client disconnects, can be polled by anyone with permission, and records per-row failures rather than failing the whole batch. Pair it with a webhook for clients that would rather be told than poll. Chapter 56 covers the event side.

### 69.5.8 HATEOAS and the Richardson maturity model

**Leonard Richardson's maturity model** grades APIs by how much of HTTP they use:

```
LEVEL 0  one URI, one method, everything in the body   (SOAP, Section 69.1 in places)
LEVEL 1  many URIs, one per resource                   (but still all POST)
LEVEL 2  resources + HTTP methods + status codes       <- most good "REST" APIs
LEVEL 3  hypermedia: responses contain links to the next valid actions
```

**Level 3, Hypermedia as the Engine of Application State,** is what Fielding actually requires for an API to be called RESTful:

```json
{ "id": 42, "status": "IN_TRANSIT",
  "_links": { "self":   { "href": "/v1/shipments/42" },
              "cancel": { "href": "/v1/shipments/42/cancellations", "method": "POST" } } }
```

**The honest assessment:** the idea is sound (the server tells the client which transitions are valid, so `cancel` simply disappears once the shipment is delivered) and in practice few public APIs go all the way, because most clients are written against documentation and hard-code URIs anyway. **Level 2 done carefully, with an OpenAPI description, is what most production APIs mean by REST**, and it captures nearly all the operational benefits in this chapter. Links for pagination (`next`) and for related resources are worth including even when you stop short of full hypermedia.

**And the contract should be a file, not a wiki page.** An OpenAPI document checked into the repository, validated in CI, and diffed for breaking changes on every pull request is what catches Section 69.1's renamed field before it ships.

## 69.6 Architecture Diagram

```mermaid
graph TB
    C[Customer integrations<br/>mobile app, browser] --> CDN[CDN<br/>caches GET /track/code<br/>max-age=30, honours ETag]
    CDN --> GW[API gateway<br/>auth, rate limits Ch 62<br/>routes /v1 and /v2<br/>usage per key per version]
    GW --> API[Shipment API, Spring Boot<br/>resource controllers<br/>ProblemDetail errors<br/>If-Match on writes]
    API --> IK[(Redis<br/>idempotency keys<br/>ETag versions)]
    API --> DB[(PostgreSQL<br/>version column<br/>keyset indexes)]
    API --> Q[Kafka<br/>long-running imports,<br/>webhooks]
    OAS[OpenAPI contract in repo<br/>breaking-change diff in CI] -.-> API
```

```
  clients (310 integrations, mobile, browsers)
     |
   CDN            GET /v1/track/{code}: Cache-Control public, max-age=30
     |            conditional revalidation with ETag -> 304 most of the time
     |            errors are 5xx/4xx, so they are NOT cached as success
   API GATEWAY    authentication, rate limits (Ch 62)
     |            routes /v1 and /v2 to the right handlers
     |            counts requests per key, per endpoint, per version
     |            -> you know who breaks before you break them
   SHIPMENT API   resource controllers (nouns + methods)
     |            POST requires Idempotency-Key -> Redis
     |            PATCH requires If-Match -> version check in SQL
     |            errors as application/problem+json
     |            long jobs -> 202 + status resource -> Kafka workers
     v
   PostgreSQL     version column (ETag, optimistic locking)
                  (customer_id, created_at, id) index (keyset pages)

   OpenAPI contract in the repo, diffed in CI for breaking changes
```

## 69.7 Request Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant G as Gateway
    participant A as Shipment API
    participant R as Redis
    participant D as PostgreSQL

    C->>G: POST /v1/shipments, Idempotency-Key K
    G->>A: forward
    A->>R: SET K IN_PROGRESS NX
    A->>D: INSERT shipment (version 1)
    A->>R: store response for K
    A--xC: 201 lost in transit (timeout)
    C->>G: retry POST, same K
    G->>A: forward
    A->>R: GET K -> COMPLETED
    A-->>C: 201, SAME shipment id (replayed)

    C->>A: GET /v1/shipments/42
    A-->>C: 200, ETag "v1"
    C->>A: GET /v1/shipments/42, If-None-Match "v1"
    A-->>C: 304 Not Modified (no body)

    C->>A: PATCH /v1/shipments/42, If-Match "v1"
    A->>D: UPDATE ... WHERE version = 1
    D-->>A: 1 row
    A-->>C: 200, ETag "v2"
    Note over C,D: a second dispatcher still holds v1
    C->>A: PATCH /v1/shipments/42, If-Match "v1"
    A->>D: UPDATE ... WHERE version = 1
    D-->>A: 0 rows
    A-->>C: 412 Precondition Failed (problem+json)
```

1. **A `POST` carries an idempotency key,** so the retry after a lost response returns the original shipment instead of creating a second.
2. **The `201` carries `Location`,** so the client learns the new resource's address without guessing.
3. **A repeat `GET` is conditional,** and an unchanged resource costs a `304` with no body.
4. **A write carries `If-Match`,** and the database enforces it with a version predicate.
5. **The stale writer gets `412`,** re-reads, and sees the other change rather than silently overwriting it.

## 69.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Resource model | Names the things clients act on | Verbs in URIs; procedure names with no shared meaning | Nouns, methods carry semantics |
| Representation (DTO) | The public shape of a resource | Entity serialised directly, so a column rename breaks clients | Separate view classes; contract tests |
| Method semantics | Safe and idempotent promises | `GET` with side effects; `POST` for updates | Follow RFC 9110 meanings |
| Idempotency keys | Safe retry of `POST` | Absent, so timeouts create duplicates | Required header, stored responses (Ch 20) |
| Status codes | Machine-readable outcome | `200` for errors, so caches and retries misbehave | Correct codes; 4xx vs 5xx discipline |
| Problem Details | Machine-readable error body | Ad hoc shapes per endpoint; leaked stack traces | RFC 9457, stable `type` URIs |
| `Cache-Control` | Freshness for intermediaries | `no-store` everywhere, or caching per-user data publicly | Per endpoint, `public` only for shared data |
| `ETag` and conditional requests | Revalidation and lost-update prevention | Body-hash ETags that save no work; writes without `If-Match` | Version-based ETags; 428 for missing `If-Match` |
| Pagination | Bounded result sets | Deep `OFFSET`, duplicates and skips | Keyset cursors, server-capped `limit` |
| Versioning | Controlled breaking change | Silent breaking changes | Additive by default; versions for breaks |
| Deprecation process | Retiring old behaviour | Unknown callers, sudden removal | Usage per key, `Sunset` header, brownouts |
| OpenAPI contract | Single source of truth | Documentation drifts from code | Generated or validated in CI, diffed |

## 69.9 Production Example

**Stripe's API** is the most frequently cited example of REST done carefully, and two of its published design decisions map directly onto this chapter. First, idempotency keys on every mutating `POST`, with the stored response replayed on retry, which is Section 69.5.2. Second, date-based versioning: each account is pinned to the API version current when it first made a request, a `Stripe-Version` header can override it per request, and internally the newest code produces the newest response shape while a chain of version change modules transforms it backwards for older versions. Stripe's engineering post on API versioning describes this design, and its point is that breaking changes become cheap to ship because no existing integration ever sees one unless it opts in.

**GitHub's REST API** shows conditional requests used as a rate-limit incentive: its documentation states that a conditional request answered with `304 Not Modified` does not count against the primary rate limit when the request is authorised. Clients are rewarded for sending `If-None-Match`, which reduces GitHub's load and the client's quota use at the same time. GitHub also uses `Link` headers for pagination, so clients follow `rel="next"` rather than computing page numbers.

**Google's API Improvement Proposals (AIPs)** codify resource-oriented design across Google Cloud: standard methods (`List`, `Get`, `Create`, `Update`, `Delete`) mapped onto HTTP methods, custom methods with the `:verb` suffix for actions that are not CRUD, opaque `page_token` pagination, and field masks for partial updates. It is the most complete published style guide, and it is notable that Google designs these resource-oriented APIs in protobuf and serves them over both gRPC and REST, which is Chapter 70's transcoding.

**Zalando's RESTful API guidelines and Microsoft's REST API guidelines** are both public, and both converge on the same rules: problem details for errors, cursor pagination, additive evolution with tolerant readers, and explicit compatibility promises. When independent organisations arrive at the same rules, the rules are probably load-bearing.

## 69.10 Advantages

- **Intermediaries understand it.** CDNs cache, proxies route, client libraries retry, and monitors count errors, without knowing anything about your domain.
- **Statelessness scales horizontally,** because any instance can serve any request (Chapter 23).
- **HTTP caching is free leverage,** from browser caches to CDNs to `304` revalidation.
- **Universally accessible:** every language, every platform, `curl`, and a browser can call it.
- **Human-readable and debuggable,** with text payloads and standard tools.
- **Mature tooling:** OpenAPI, code generators, gateways, mock servers, contract testers.
- **Loose coupling through resources,** so clients depend on nouns and semantics rather than internal procedures.

## 69.11 Limitations

- **Over-fetching and under-fetching.** A fixed representation returns fields a client does not need, and a screen needing five resources makes five round trips (Chapter 71's motivation).
- **Text JSON is verbose and slow to parse** compared with binary encodings (Chapter 70's motivation).
- **No standard for streaming** beyond what HTTP offers; server push needs Chapters 73 and 74.
- **No enforced schema.** Without OpenAPI discipline, the contract lives in documentation that drifts.
- **Not every operation is a resource,** and forcing actions into nouns sometimes produces awkward designs.
- **HTTP/1.1 connection costs** matter for chatty service-to-service calls (Chapter 72).
- **"REST" is used loosely,** so the word alone guarantees almost nothing about an API's quality.

## 69.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Resource-oriented URIs | Shared semantics; intermediaries help | Some actions modelled awkwardly | Procedure names nobody else can reason about |
| Idempotency keys on `POST` | Safe retries | Key storage and the protocol (Ch 20) | Timeouts create duplicates |
| Correct status codes | Caches, retries, and monitoring behave | Discipline on every endpoint | Errors cached as success; silent outages |
| `ETag` from a version column | Cheap 304s and lost-update protection | A version column, `If-Match` handling | Full responses every time; silent overwrites |
| Public `max-age` | Origin load drops by orders of magnitude | Bounded staleness | Every read reaches the origin |
| Cursor pagination | Constant cost, stable under inserts | No random page access, no exact totals | Linear cost and duplicated or skipped rows |
| Additive evolution only | No breaking changes most of the time | Fields accumulate; old ones linger | Every change is a coordination exercise |
| URI major versions | Simple routing and visibility | Coarse; two codebases for a while | Breaking changes hit everyone at once |
| Date-based versions | Fine-grained, opt-in changes | Transformation layer to maintain | Coarse major versions |
| Full HATEOAS | Clients discover valid transitions | Payload size, client complexity | Clients hard-code URIs and rules |

The trade at the centre: **you accept HTTP's constraints in exchange for everything HTTP's ecosystem will then do for you.** Use HTTP as a tunnel, and you get none of the caching, retry safety, or observability, and must rebuild each badly.

## 69.13 Common Mistakes

- **Verbs in URIs** and `POST` for everything, which discards the uniform interface.
- **`200 OK` with an error in the body,** so caches store failures and retries never fire.
- **`GET` with side effects,** which crawlers, prefetchers, and caches will trigger.
- **No idempotency key on creating `POST` endpoints.**
- **Serialising entities directly,** so a database refactor is an API break.
- **Breaking changes without a version,** and versions without usage measurement.
- **Offset pagination over large or changing collections.**
- **Unbounded `limit`.**
- **`Cache-Control: no-store` by default** on public, rarely changing data.
- **`Cache-Control: public` on per-user data,** which leaks one customer's data to another through the CDN.
- **Body-hash ETags** that save bandwidth but no server work.
- **Unconditional writes to contended resources,** losing concurrent updates.
- **Inconsistent error formats** across endpoints.
- **Long synchronous operations** that time out at a proxy instead of returning `202`.
- **401 and 403 confused,** so clients reauthenticate when they should stop.

## 69.14 Interview Questions

1. What makes an API RESTful? Which constraints matter most in practice?
2. Which HTTP methods are safe and which are idempotent, and why does it matter?
3. How do you make resource creation safe to retry?
4. `PUT` versus `PATCH`: when would you use each?
5. Why is returning `200` with an error body harmful?
6. How do `ETag` and `If-None-Match` reduce load? How do `ETag` and `If-Match` prevent lost updates?
7. Why does offset pagination break, and how does cursor pagination fix it?
8. How would you version a public API? How do you retire a version?
9. Which changes are backward compatible?
10. How would you design an endpoint for an operation that takes ten minutes?
11. What is HATEOAS, and do most production APIs use it?
12. How do you model an action like "cancel" in a resource-oriented API?

## 69.15 Production Best Practices

- **Model nouns, let methods carry the semantics,** and keep nesting to one level.
- **Require `Idempotency-Key` on every creating or money-moving `POST`.**
- **Return correct status codes,** with errors as RFC 9457 problem details and stable `type` URIs.
- **Separate public representations from persistence entities.**
- **Set `Cache-Control` deliberately per endpoint:** `public, max-age` for shared data, `private` for per-user data, `no-store` for secrets.
- **Use version-based ETags,** support `If-None-Match`, and require `If-Match` on contended writes.
- **Paginate with opaque keyset cursors** and cap `limit` on the server.
- **Evolve additively,** publish a tolerant-reader rule, and version only for genuine breaks.
- **Measure usage per key, per endpoint, per version** before changing or retiring anything.
- **Deprecate with dates, `Sunset` headers, direct contact, and brownouts.**
- **Return `202` with a status resource** for anything that may exceed a few seconds.
- **Keep the OpenAPI contract in the repository** and diff it for breaking changes in CI.
- **Never put credentials or personal data in URIs,** because URIs are logged everywhere.

## 69.16 Summary

REST is an architectural style in which clients act on named resources through a small uniform set of methods whose meanings are shared by every participant, including the browsers, CDNs, proxies, gateways, and client libraries in between. Section 69.1's API used HTTP and JSON and was not RESTful in any way that mattered, and each of its five incidents was a property HTTP already provides, given away by treating HTTP as a tunnel for remote procedure calls.

**The method table is a set of promises.** `GET` is safe, so caches may store it and crawlers may follow it. `PUT` and `DELETE` are idempotent, so a client may retry them after a timeout without changing the outcome. `POST` is neither, so creating a resource needs an idempotency key, the client-generated identifier from Chapter 20 that turns Section 69.1's 3,100 duplicate shipments into 3,100 replays of the original response. Status codes are the other half of the shared vocabulary: returning `200` with an error body caused the CDN to cache an outage for ten minutes, stopped client retries from firing, and hid the errors from every dashboard. Errors belong in 4xx and 5xx with a standard RFC 9457 body.

**Caching and concurrency come from the same two headers.** `Cache-Control` tells intermediaries how long a response stays fresh, and a thirty-second `max-age` on public tracking lookups removes most of Section 69.1's 22,000 origin requests per second. `ETag` identifies a version: with `If-None-Match` an unchanged resource costs a bodiless `304`, and with `If-Match` a write succeeds only against the version the client read, which is optimistic locking across the network and the end of silent lost updates. Deriving the ETag from a version column, not a body hash, is what makes the `304` cheap for the server as well as the network.

**Collections and change need their own discipline.** Offset pagination costs time proportional to depth and duplicates or skips rows when data changes underneath; keyset cursors are constant cost and stable, at the price of random page access. Most changes can be made additive if clients are told to tolerate unknown fields, so versions are reserved for genuine breaks, and retiring one is a process: announce, mark responses with `Sunset`, measure usage per key, contact the remaining callers, and run brownouts before removing anything. Section 69.1's renamed field would have been caught by a breaking-change check on an OpenAPI contract and by knowing who called the endpoint.

REST's limits are real: fixed representations over-fetch and under-fetch, JSON is verbose, and there is no native streaming. Those are the problems Chapters 70 and 71 address, and the next two chapters are best read as answers to specific REST costs rather than as replacements for it.

## 69.17 Quick Revision Notes

- **REST = resources + uniform interface + statelessness + cacheability + layering.** The uniform interface is the one that pays most.
- **Safe:** `GET`, `HEAD`. **Idempotent:** `GET`, `HEAD`, `PUT`, `DELETE`. **Neither:** `POST`. `PATCH` depends on the patch.
- **`POST` that creates or moves money -> `Idempotency-Key`,** responses stored and replayed (Ch 20).
- **Nouns in URIs; methods carry meaning;** actions as sub-resources or `:customMethod`.
- **Never `200` for errors.** 4xx = client fix, do not retry unchanged. 5xx = retry idempotent calls with backoff.
- **Errors as RFC 9457 `application/problem+json`;** clients branch on `type`.
- **`Cache-Control`:** `public, max-age` for shared data; `private` for per-user; `no-store` for secrets.
- **ETag from a version column.** `If-None-Match` -> `304`. `If-Match` -> `412` on conflict. `428` when it is missing.
- **Keyset cursors, not offsets.** Tie-breaker on `id`, opaque token, capped `limit`.
- **Evolve additively; tolerant readers.** Version only for breaking changes.
- **Retire with `Sunset`, usage per key, and brownouts.**
- **Long operations: `202 Accepted` + status resource.**
- **Most production "REST" is Richardson level 2.** Level 3 (HATEOAS) is rare.

## 69.18 Mini Quiz

1. A client times out on `POST /v1/shipments` and retries. What decides whether a second shipment is created, and what should the server do?
2. Why did returning `200` with an error body make the outage in Section 69.1 last longer?
3. What is the difference between `ETag` with `If-None-Match` and `ETag` with `If-Match`?
4. Why is a version-based ETag better than a hash of the response body?
5. A client pages through shipments with `OFFSET` while new shipments are created. What goes wrong, and why does a keyset cursor not have the problem?
6. You want to rename a response field. What is the safe sequence?
7. An operation takes four minutes. Why not just keep the request open, and what should you do instead?

**Answers**

1. Whether the server can recognise the retry as the same logical operation. `POST` is not idempotent by definition, so without extra information the server sees two independent creation requests and performs both. The fix is a client-generated `Idempotency-Key` sent with the first attempt and reused on every retry: the server atomically claims the key on the first request, stores the response when the operation completes, and on a retry with the same key returns the stored `201` with the same shipment id instead of executing again. A retry with the same key but a different body is rejected with `422`, and a retry that arrives while the original is still running gets `409` with `Retry-After`, which is Chapter 20's three-state protocol.

2. Because every component between the server and the client relies on the status code to classify a response, and a `200` told all of them that the request had succeeded. The CDN, seeing a successful response to a cacheable `GET`, stored "shipment not found" and served it for its full freshness lifetime after the database recovered. Client retry logic, which triggers on 5xx or network errors, did not fire, so customers saw failures rather than transparent recovery. And monitoring that counts 5xx rates showed a healthy service throughout, so the outage was detected by customer complaints rather than alerts. A `503` would have been uncached by default, retried by clients, and visible on every dashboard.

3. Both compare the client's known version with the current one, and they answer opposite questions. `If-None-Match` on a `GET` asks "send me the resource only if it has changed": if the ETag still matches, the server returns `304 Not Modified` with no body, saving bandwidth and, with a cheap ETag, server work. `If-Match` on a write asks "apply my change only if nobody else has changed it since I read it": if the ETag no longer matches, the server returns `412 Precondition Failed` and applies nothing. The first is a caching mechanism, the second is optimistic concurrency control that prevents lost updates between clients that never see each other.

4. Because a body hash can only be computed after the server has done all the work of building the response. With `ShallowEtagHeaderFilter`, the server loads the shipment, serialises it, hashes the bytes, and only then discovers that the client's copy is current; the `304` saves bandwidth but none of the database or CPU cost. A version column, incremented on every write, is known from a single cheap lookup or a cached value, so the server can answer `304` before loading or serialising anything. The same version number also serves as the optimistic locking token for `If-Match`, so one column provides both caching and concurrency control.

5. Offset pagination identifies a page by how many rows precede it, and that count changes whenever rows are inserted or deleted ahead of the client's position. A shipment created at the top of a newest-first list shifts every row down by one, so the first row of the next page is the last row of the page already seen, and the client processes it twice; a deletion shifts rows up and one is skipped. Deep offsets are also slow because the database must read and discard every preceding row. A keyset cursor identifies a page by the last row seen, `(created_at, id)`, and asks for rows strictly after it, which an index answers with a seek regardless of depth. Inserts elsewhere in the ordering do not change which rows come after a given key, so nothing is duplicated or skipped.

6. Add, migrate, then remove, and never rename in place. First add the new field alongside the old one, both populated, which is a compatible change. Mark the old field deprecated in the OpenAPI contract and documentation, and announce a removal date. Measure which API keys still read the old field, which requires either per-version usage data or a new API version in which only the new name exists. Contact the remaining consumers. Only once usage has fallen to zero, or the announced date has passed after brownouts, remove the old field, and if it is a public API do so in a new major or dated version so that integrations pinned to the old one keep working.

7. Because every hop between client and server has its own timeout, and a four-minute request will be cut off by a load balancer, a proxy, a gateway, or a mobile network long before it finishes, leaving the client unsure whether the work happened. A held connection also consumes a server thread for four minutes and cannot survive a deploy or a client disconnect. Instead, return `202 Accepted` immediately with a `Location` header pointing at a status resource for the operation, process the work asynchronously, and let the client poll that resource or receive a webhook on completion. The operation becomes a durable, addressable resource that records progress and per-item failures independent of any connection.

## 69.19 Hands-on Exercise

**Part 1: reproduce the duplicates.** Build `POST /v1/shipments` without an idempotency key. Add an artificial 3-second delay and call it from a client with a 2-second timeout and three retries. Count the shipments created. Add the `Idempotency-Key` protocol from Chapter 20 and repeat.

**Part 2: cache an outage.** Put a caching proxy (Nginx or Varnish) in front of a `GET` endpoint that returns `200 {"success": false}` on failure with `Cache-Control: max-age=600`. Simulate a database failure, then restore it, and observe how long the proxy serves the error. Change the error to a `503` with a problem details body and repeat.

**Part 3: conditional requests.** Add a `version` column and version-based ETags to `GET /v1/shipments/{id}`. Measure response bytes and server CPU for 10,000 repeated reads with and without `If-None-Match`. Then compare against `ShallowEtagHeaderFilter` and explain the CPU difference.

**Part 4: lost updates.** Write two clients that read the same shipment, wait, and `PATCH` different fields. Without `If-Match`, show one change is lost. Add `If-Match` with the SQL version predicate and confirm the second client receives `412`.

**Part 5: break offset pagination.** Load one million shipments. Measure latency for `OFFSET` at pages 1, 1,000, and 10,000. While a client pages through, insert rows continuously, and count duplicates and skips. Implement keyset pagination with the composite index and repeat both measurements.

**Part 6: an evolution check.** Write an OpenAPI document for the shipment API. Use a breaking-change detection tool (such as openapi-diff or oasdiff) in a CI step, then attempt Section 69.1's field rename and confirm the build fails.

**Part 7: a long-running import.** Implement `POST /v1/shipment-imports` returning `202` with a status resource, processed by a background worker. Kill the client mid-import and confirm the import completes and its status remains readable.

## 69.20 Further Reading

- *Architectural Styles and the Design of Network-based Software Architectures*, Roy Fielding, 2000, chapter 5. The original definition of REST and its constraints.
- RFC 9110, *HTTP Semantics*. The authoritative definitions of methods, status codes, conditional requests, and safety and idempotency.
- RFC 9111, *HTTP Caching*, for `Cache-Control`, freshness, and validation.
- RFC 9457, *Problem Details for HTTP APIs*; RFC 7396, *JSON Merge Patch*; RFC 5789, *PATCH Method for HTTP*; RFC 8594, *The Sunset HTTP Header Field*.
- Google's API Improvement Proposals (aip.dev), especially the resource-oriented design, standard methods, custom methods, and pagination AIPs.
- Stripe's engineering post on API versioning and their documentation on idempotent requests.
- GitHub's REST API documentation on conditional requests, pagination, and rate limits.
- Zalando's RESTful API and Event Guidelines, and Microsoft's REST API Guidelines, both public on GitHub.
- *REST in Practice*, Webber, Parastatidis, and Robinson, for hypermedia and conditional requests in depth.
- Martin Fowler's article on the Richardson Maturity Model.
- Chapter 20 of this book for idempotency, Chapter 28 for the API gateway, Chapters 32 to 34 for CDNs, caching, and invalidation, Chapter 39 for the indexes behind keyset pagination, Chapter 62 for rate limiting, Chapter 98 for API design in an interview, and Chapter 131 for the REST versus gRPC and REST versus GraphQL comparison tables.

---

**Next chapter: Chapter 70, gRPC.** What changes when both ends of the call are your own services: a schema compiled into both sides, a binary encoding, multiplexed HTTP/2 streams, and deadlines that propagate, along with the load balancing trap that catches nearly every team on their first deployment.
