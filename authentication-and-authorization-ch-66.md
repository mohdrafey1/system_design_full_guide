# Chapter 66: Authentication and Authorization

## 66.1 Problem Statement

The tracking platform has a customer portal, a mobile app, and a public API used by about four hundred partner organisations. Every endpoint requires a login or an API key. The security review last year marked authentication as "done".

Then a partner's engineer notices something odd while debugging. `GET /api/shipments/88412` returns one of their shipments. `GET /api/shipments/88413` returns a shipment belonging to a different company, with the consignee's name, phone number, and home address.

**Shipment IDs are sequential, and the endpoint checks that the caller is logged in, not that the shipment is theirs.** The access logs show that a scraper using a single valid customer account walked the ID space for nine days and downloaded **4.1 million shipment records**. Every one of those requests was authenticated. None of them was authorised.

The incident review keeps finding more.

**API keys are stored in plaintext** in an `api_keys` table that forty engineers can query. One key with full read and write access to every customer's data was committed to a public GitHub repository fourteen months ago. **It is still valid,** because keys have no expiry, no scope, and no last-used tracking, so nobody knew it existed.

**Passwords are hashed with unsalted SHA-256.** A credential stuffing wave sends **2 million login attempts in six hours from 40,000 IP addresses**, using username and password pairs leaked from unrelated sites. It succeeds against **3,100 accounts**, because users reuse passwords and the platform has no MFA. The per-IP rate limit from Chapter 62 never fires, because each IP sends about fifty attempts.

**And revoking a dismissed warehouse supervisor's access takes six hours,** because sessions are cached in memory on each of thirty instances and there is no way to invalidate them centrally.

**Authentication answers "who is this?" Authorization answers "may this caller do this action, to this object, right now?" The breach happened entirely at the second question, and the second question has to be asked on every request, for every object, by the code that knows what the object is.**

## 66.2 Why This Problem Exists

**Identity is a claim, and claims are cheap.** Anyone can type a username. Authentication exists to make the claim expensive to fake, and every credential type (password, key, token, certificate) is a different way of pricing that.

**Authorization is usually checked at the wrong granularity.** Frameworks make it easy to say "this endpoint requires a logged-in user" and hard to say "this user may read this shipment". The coarse check feels like security and catches nothing an attacker with an account cannot bypass. The OWASP API Security Top 10 ranks broken object-level authorization as the number one API risk for exactly this reason.

**Secrets leak, and systems are built as if they will not.** Keys end up in repositories, logs, screenshots, and CI variables. A credential system that cannot scope, expire, detect, and rotate a leaked secret turns every leak into permanent access.

**Users reuse passwords,** so the security of your login page depends on the security of every other site your users have ever signed up for. Billions of leaked credentials are freely available, and stuffing them into login forms is automated and cheap.

**And state is spread across a fleet.** Sessions, permission caches, and decision caches live on many instances, so "revoke this person's access now" is a distributed systems problem, not a database update.

## 66.3 Real World Analogy

An office building with a reception desk and locked rooms.

**Authentication is the reception desk.** You show a passport, the receptionist checks the photo against your face, and you get a visitor badge. The badge is the session: you do not show your passport at every door, you show the badge. A badge with no expiry, which works forever and cannot be cancelled, is Section 66.1's API key.

**Authorization is the lock on each door.** The badge says who you are; the door decides whether that person may enter this particular room. **The breach in Section 66.1 is a building where every door opens for any badge.** Reception worked perfectly. Every visitor could walk into every office.

The models of authorization map to how doors decide:

- **Role based:** the badge is colour coded. Blue badges open meeting rooms; red badges open the server room. Simple, and coarse.
- **Attribute based:** the door checks several things: your department, the time of day, whether the room is marked confidential. Flexible, and harder to reason about.
- **Relationship based:** the door to an office opens for the person who owns it and anyone they have invited. Permission follows relationships between people and things.

**MFA is the receptionist asking for your passport and a code sent to your phone,** because a stolen passport alone is no longer enough. **An API key is a contractor's access card,** issued for a specific job, which should open only the rooms the job needs and stop working when the contract ends.

## 66.4 Simple Explanation

**Authentication (AuthN) establishes who the caller is. Authorization (AuthZ) decides what that caller may do.** They are separate steps, done in that order, and both run on every request.

```
REQUEST ARRIVES
   |
AUTHENTICATE:  verify a credential -> a principal (user, service, key)
   |           failure -> 401 Unauthorized ("I do not know who you are")
   |
AUTHORIZE:     principal + action + resource + context -> allow / deny
   |           failure -> 403 Forbidden ("I know who you are; no")
   |                      or 404 when even existence must not leak
   v
HANDLER
```

**Credentials come in three kinds of factor:**

```
SOMETHING YOU KNOW     password, PIN               phishable, reusable
SOMETHING YOU HAVE     phone (TOTP), security key  stealable, but needs the device
SOMETHING YOU ARE      fingerprint, face           unlocks a device; never sent to you

MFA = two DIFFERENT kinds. Two passwords is not MFA.
```

**And four ways to decide authorization:**

| Model | Decision based on | Good for | Weakness |
|---|---|---|---|
| **ACL** | A list on each object of who may do what | Files, small systems | Hard to answer "what can Alice access?" |
| **RBAC** | Roles granted to users; permissions granted to roles | Staff and admin functions | Role explosion; cannot express "only their own" |
| **ABAC** | Attributes of subject, resource, action, context | Tenant isolation, regional rules | Policies become hard to audit |
| **ReBAC** | Relationships in a graph (owner, member, shared with) | Sharing, organisations, hierarchies | Needs a dedicated store at scale |

**The rule that would have prevented Section 66.1:**

```
EVERY READ AND WRITE OF AN OBJECT CHECKS THAT THIS PRINCIPAL
MAY ACCESS THIS OBJECT. NOT THE ENDPOINT. THE OBJECT.

"Is the user logged in?"           -> authentication. Necessary.
"May the user call this endpoint?" -> coarse authorization. Not enough.
"May the user read shipment 88413?"-> object-level authorization. Required.
```

## 66.5 Technical Deep Dive

### 66.5.1 Storing passwords so a leak is survivable

**Assume the user table will leak.** It happens through backups, SQL injection, a misconfigured replica, or an insider. The question is what an attacker can do with it.

```
PLAINTEXT              every password, instantly
SHA-256, unsalted      precomputed tables; identical passwords share a hash;
                       a GPU tries billions of guesses per second
SHA-256 + salt         no precomputation, but still billions per second
bcrypt / scrypt /      deliberately slow and (for scrypt and Argon2) memory hard:
Argon2id + salt        thousands of guesses per second per GPU, not billions
```

**A password hash must be slow on purpose.** A fast hash like SHA-256 is designed to be cheap, which is exactly wrong here: the legitimate server computes it once per login, the attacker computes it billions of times. A work factor that costs the server 100 milliseconds per login costs an attacker the same 100 milliseconds per guess. **Memory hardness** (Argon2id, scrypt) adds a second cost that GPUs and ASICs cannot parallelise cheaply.

**The salt is a per-user random value stored next to the hash.** It ensures identical passwords produce different hashes and makes precomputed tables useless. It is not secret. A **pepper** is a secret added to every hash and kept outside the database (in a KMS, Chapter 68), so a database leak alone is not enough to start guessing.

Spring Security makes the correct choice the easy one, and supports migrating from the wrong one:

```java
@Bean
public PasswordEncoder passwordEncoder() {
    Map<String, PasswordEncoder> encoders = new HashMap<>();
    // New and upgraded hashes: Argon2id. Stored as "{argon2}$argon2id$v=19$m=16384,t=2,p=1$..."
    encoders.put("argon2", Argon2PasswordEncoder.defaultsForSpringSecurity_v5_8());
    encoders.put("bcrypt", new BCryptPasswordEncoder(12));
    // Legacy: verify-only. Never used to encode new passwords.
    encoders.put("sha256-legacy", new LegacyWrappedSha256Encoder());
    return new DelegatingPasswordEncoder("argon2", encoders);
}
```

**`DelegatingPasswordEncoder` reads the `{id}` prefix to pick the verifier,** and combined with a `UserDetailsPasswordService`, Spring re-encodes a legacy hash with Argon2id on the next successful login. **Do not wait for logins to fix Section 66.1's table.** Users who never log in keep their weak hashes forever. Instead, wrap every existing hash immediately: store `argon2(sha256(password))`, verify by computing the inner SHA-256 first, and the whole table is protected the same day.

**Tune the work factor against your hardware,** targeting roughly 100 to 500 milliseconds per hash on a production instance, and remember that login now consumes real CPU. A login endpoint that hashes on every attempt is a denial of service target, which is one more reason the rate limits in Section 66.5.3 come before the hash.

### 66.5.2 Sessions: what the user carries after login

After a successful login, the server issues something the client presents on later requests. There are two families.

| | **Server-side session** | **Self-contained token** (Chapter 67) |
|---|---|---|
| Client holds | An opaque random ID in a cookie | A signed token with claims inside |
| Server holds | Session data in Redis or a database | Only the signing key |
| Validation | One store lookup per request | Signature check, no lookup |
| Revocation | Delete the record: **immediate** | Hard: wait for expiry or keep a denylist |
| Scales by | Sharing the session store | Nothing; any instance can verify |
| Best for | Browser apps on your own domain | APIs, mobile, service to service |

**For a browser talking to your own backend, a server-side session in an HttpOnly cookie is still the safest default,** because revocation is a delete and the token never touches JavaScript. Section 66.1's six-hour revocation came from sessions held in instance memory, which is Chapter 24's stateful-service problem. Moving them to a shared store fixes it:

```yaml
# With spring-session-data-redis on the classpath, Spring Boot stores
# HTTP sessions in Redis instead of the JVM's memory.
spring:
  session:
    timeout: 30m               # idle timeout
    redis:
      namespace: tracking:session
server:
  servlet:
    session:
      cookie:
        name: __Host-SID       # __Host- prefix: browser enforces Secure, Path=/, no Domain
        http-only: true        # JavaScript cannot read it, so XSS cannot steal it
        secure: true           # never sent over plain HTTP
        same-site: lax         # not sent on cross-site POSTs: blunts CSRF
```

**The cookie flags are not decoration.** `HttpOnly` stops script from reading the cookie, `Secure` stops it travelling unencrypted, and `SameSite` stops the browser attaching it to requests initiated by other sites, which removes most cross-site request forgery.

**Four session rules that each close a specific attack:**

```
1. NEW SESSION ID ON LOGIN       session fixation: an attacker who planted an ID
                                 before login must not inherit the logged-in session.
                                 Spring Security does this by default (changeSessionId).
2. IDLE TIMEOUT + ABSOLUTE LIMIT 30 minutes idle, 12 hours maximum regardless of
                                 activity, so a stolen session cannot live forever.
3. CENTRAL REVOCATION            "sign out everywhere" deletes every session for a
                                 principal. Spring Session's FindByIndexNameSessionRepository
                                 indexes sessions by username for exactly this.
4. RE-AUTHENTICATE FOR DANGER    changing email, password, MFA, or payout details
                                 requires the password or MFA again (step-up).
```

### 66.5.3 Stopping credential stuffing, and MFA

Section 66.1's stuffing attack used 40,000 IPs at fifty attempts each. **Per-IP limits alone cannot stop a distributed attack,** so layer the defences:

```
per IP               crude flood protection                   (Chapter 62)
per account          5 failures -> exponential delay, not a hard lock
                     (a hard lock lets an attacker lock out any user)
global failure rate  login failure ratio jumps from 3% to 60% -> attack in progress
breached passwords   reject passwords known to be leaked, at signup and login
device signals       new device + new country -> require MFA
MFA                  the defence that makes a correct password insufficient
```

**Checking breached passwords does not require sending the password anywhere.** The Have I Been Pwned range API uses k-anonymity: you send only the first five hex characters of the password's SHA-1 hash, receive every suffix sharing that prefix, and compare locally.

**MFA is the control that actually changes the outcome.** With a second factor, a correct stolen password is no longer enough. But the factors differ enormously in strength:

| Factor | How it works | Phishing resistant | Main weakness |
|---|---|---|---|
| SMS code | Code sent to a phone number | No | SIM swap, interception, relay phishing |
| **TOTP** (RFC 6238) | App derives a code from a shared secret and the time | No | A fake login page can relay the code in real time |
| Push approval | Tap "approve" in an app | No | Fatigue: attackers spam until the user taps |
| **WebAuthn / passkeys** | Device signs a challenge bound to the site's origin | **Yes** | Account recovery becomes the weak point |

**TOTP is a small amount of code,** which is worth seeing because it explains both its strength and its weakness:

```java
public final class Totp {
    private static final int STEP_SECONDS = 30;
    private static final int DIGITS_MOD = 1_000_000;    // 6 digits

    // HMAC the current 30-second counter with the shared secret,
    // then dynamically truncate the MAC to six digits (RFC 4226 / 6238).
    static int code(byte[] secret, long counter) throws GeneralSecurityException {
        Mac mac = Mac.getInstance("HmacSHA1");
        mac.init(new SecretKeySpec(secret, "HmacSHA1"));
        byte[] h = mac.doFinal(ByteBuffer.allocate(8).putLong(counter).array());
        int offset = h[h.length - 1] & 0x0f;
        int binary = ((h[offset] & 0x7f) << 24)
                   | ((h[offset + 1] & 0xff) << 16)
                   | ((h[offset + 2] & 0xff) << 8)
                   |  (h[offset + 3] & 0xff);
        return binary % DIGITS_MOD;
    }

    // Accept one step either side for clock drift, and refuse any counter
    // at or below the last one used, so a code cannot be replayed.
    static OptionalLong verify(byte[] secret, int submitted, long lastUsedCounter, Instant now)
            throws GeneralSecurityException {
        long current = now.getEpochSecond() / STEP_SECONDS;
        for (long c = current - 1; c <= current + 1; c++) {
            if (c > lastUsedCounter && code(secret, c) == submitted) {
                return OptionalLong.of(c);     // caller persists c as lastUsedCounter
            }
        }
        return OptionalLong.empty();
    }
}
```

**The code proves possession of the secret, and says nothing about which site the user typed it into.** That is why TOTP is phishable: a fake login page asks for the code and replays it to the real site within the thirty-second window. **WebAuthn closes this** because the browser includes the site's origin in what the authenticator signs, so a signature made for `tracking-login.example.net` is useless at `tracking.example.com`. This is why passkeys are the direction the industry is moving, and why Google reported that issuing security keys to its employees effectively eliminated successful phishing of their accounts.

**The weakest link moves to recovery.** If "lost my phone" resets MFA through an email link, the attacker targets the email. Recovery codes generated at enrolment, stored hashed like passwords, and a slower human-verified path for everything else, are the usual answer.

### 66.5.4 Authorization: checking the object, not the endpoint

Section 66.1's endpoint had the classic shape:

```java
// BROKEN: authenticated, not authorised. Any logged-in caller reads any shipment.
@GetMapping("/api/shipments/{id}")
public ShipmentView get(@PathVariable long id) {
    return ShipmentView.from(shipments.findById(id).orElseThrow(NotFoundException::new));
}
```

**The fix is to make the ownership check part of the lookup itself,** so it is impossible to fetch the object without it:

```java
@GetMapping("/api/shipments/{id}")
public ShipmentView get(@PathVariable UUID id,
                        @AuthenticationPrincipal CustomerPrincipal caller) {
    // The tenant is part of the query. There is no code path that
    // loads the shipment first and checks ownership afterwards.
    return shipments.findByIdAndCustomerId(id, caller.customerId())
            .map(ShipmentView::from)
            .orElseThrow(NotFoundException::new);   // 404, not 403
}
```

**Three details in that snippet matter.** The ID is a UUID, so the space cannot be walked by incrementing, though **unguessable IDs are defence in depth, not authorization**: IDs leak through URLs, emails, and logs. The query is scoped by tenant, so the check cannot be forgotten in one of twelve handlers. And a foreign shipment returns **404 rather than 403**, because a 403 confirms the shipment exists, which is itself information.

**When the rule is more than ownership,** put it in one named place rather than scattering conditions through handlers:

```java
@Component("shipmentAuthz")
public class ShipmentAuthorization {

    public boolean canView(Authentication auth, UUID shipmentId) {
        Principal p = (Principal) auth.getPrincipal();
        ShipmentOwnership s = ownership.lookup(shipmentId);   // small, cacheable projection
        if (s == null) return false;
        return s.customerId().equals(p.customerId())                        // the customer
            || (p.hasRole("WAREHOUSE_OPERATOR")
                && p.warehouseIds().contains(s.currentWarehouseId()))       // the handler
            || p.hasRole("SUPPORT_AGENT") && p.hasActiveTicketFor(s.customerId());
    }
}

@PreAuthorize("@shipmentAuthz.canView(authentication, #id)")
@GetMapping("/internal/shipments/{id}")
public ShipmentView getInternal(@PathVariable UUID id) { ... }
```

**Defence in depth at the database.** PostgreSQL row level security makes tenant isolation a property of the table, so a forgotten `WHERE` clause returns nothing instead of everything:

```sql
ALTER TABLE shipments ENABLE ROW LEVEL SECURITY;
ALTER TABLE shipments FORCE ROW LEVEL SECURITY;   -- applies to the table owner too

CREATE POLICY tenant_isolation ON shipments
    USING (customer_id = current_setting('app.customer_id')::uuid);

-- At the start of every transaction, from a connection-pool hook:
SET LOCAL app.customer_id = '6f1c0e2a-4a7b-4c1e-9d55-0b6a2f6c9e10';
```

**`SET LOCAL` scopes the setting to the transaction,** which matters with pooled connections: a plain `SET` would leak one tenant's context into the next request that borrows the connection. Superusers and roles with `BYPASSRLS` still bypass the policy, so the application must connect as an ordinary role.

**Each model breaks somewhere.** RBAC cannot say "only shipments of customers with an open support ticket" without inventing a role per customer, which is role explosion. ABAC rules accumulate until "who can access this shipment?" requires evaluating every policy against every subject. ReBAC expresses it naturally as a path (`shipment:88413 #owner org:acme`, `org:acme #member user:priya`) but needs a dedicated, consistent relationship store at scale. **Most real systems combine them:** RBAC for staff functions, ownership or ABAC for tenant isolation, and ReBAC when users share things with each other.

### 66.5.5 Policy engines and where decisions live

Once rules span services, the vocabulary from XACML is useful even if nobody uses XACML:

```
PEP  Policy Enforcement Point   where the request is stopped or allowed (your code)
PDP  Policy Decision Point      evaluates the policy and returns allow/deny
PIP  Policy Information Point   supplies attributes the policy needs (roles, ownership)
PAP  Policy Administration      where policies are written, reviewed, versioned
```

**Open Policy Agent** expresses policy as code in Rego, evaluated either as a sidecar, a library, or a central service:

```rego
package tracking.authz

import rego.v1

default allow := false

# Customers read their own shipments.
allow if {
    input.action == "shipment:read"
    input.resource.customer_id == input.subject.customer_id
}

# Warehouse operators update shipments currently in one of their warehouses.
allow if {
    input.action == "shipment:update_status"
    "warehouse_operator" in input.subject.roles
    input.resource.warehouse_id in input.subject.warehouse_ids
}
```

**Where the PDP runs is a latency and availability decision:**

| Placement | Latency per decision | Failure mode | Fits |
|---|---|---|---|
| Library in process | Microseconds | Policy updates need distribution | Hot paths, simple rules |
| Sidecar (OPA beside each service) | Sub-millisecond over localhost | Sidecar down means deny | Most microservice estates |
| Central decision service | A network round trip | Its outage is everyone's outage | Rich relationship queries |

**An authorization check must fail closed,** which is the opposite of Chapter 62's rate limiter. A rate limiter that cannot decide should allow traffic because its purpose is protecting capacity. An authorization service that cannot decide must deny, because its purpose is protecting data, and "allow when unsure" is the breach. That makes a central PDP a hard dependency, so it is engineered like one: replicated, close to callers, with cached decisions that have short lifetimes.

**Google's Zanzibar** is the published reference for ReBAC at scale. It stores relationship tuples such as `doc:readme#viewer@group:eng#member`, answers "does this user have this relation to this object" by walking the graph, and solves the **new enemy problem**: if Alice removes Bob from a folder and then adds a secret document to it, Bob must not see the document because a stale replica still had him as a member. Zanzibar returns a consistency token (a "zookie") with each content write, and later checks are evaluated at a snapshot at least that fresh. Open source systems such as SpiceDB and OpenFGA implement the same model.

### 66.5.6 API keys, designed so a leak is survivable

An API key is a long-lived credential for a program rather than a person. Section 66.1's keys failed in five ways: plaintext storage, no scope, no expiry, no detection, no rotation. **Each one has a specific fix:**

```
FORMAT     trk_live_3f9a2c71b04e8d55_<64 hex chars of secret>
           |        |                 |
           |        key ID (public)   secret (256 bits from SecureRandom)
           prefix: identifies the issuer and environment, so secret
           scanners can recognise a leaked key on sight

STORAGE    key_id, SHA-256(secret), customer_id, scopes, created_at,
           expires_at, last_used_at, revoked_at
           The plaintext is shown to the customer ONCE and never stored.

SCOPE      shipments:read, bookings:write ... least privilege per integration
EXPIRY     a maximum lifetime, with reminders before it ends
ROTATION   two keys may be active at once, so a customer swaps without downtime
```

```java
@Service
public class ApiKeyService {
    private static final String PREFIX = "trk_live_";
    private static final HexFormat HEX = HexFormat.of();
    private final SecureRandom random = new SecureRandom();

    public IssuedKey issue(UUID customerId, Set<String> scopes, Duration ttl) {
        byte[] id = new byte[8];
        byte[] secret = new byte[32];
        random.nextBytes(id);
        random.nextBytes(secret);
        String keyId = HEX.formatHex(id);                       // 16 chars, used for lookup
        String plaintext = PREFIX + keyId + "_" + HEX.formatHex(secret);

        repo.save(new ApiKeyRecord(keyId, sha256(secret), customerId, scopes,
                                   Instant.now().plus(ttl)));
        return new IssuedKey(plaintext);                         // displayed once, then gone
    }

    public Optional<ApiKeyPrincipal> authenticate(String presented) {
        if (presented == null || !presented.startsWith(PREFIX)
                || presented.length() != PREFIX.length() + 16 + 1 + 64) {
            return Optional.empty();
        }
        String keyId = presented.substring(PREFIX.length(), PREFIX.length() + 16);
        byte[] secret;
        try {
            secret = HEX.parseHex(presented.substring(PREFIX.length() + 17));
        } catch (IllegalArgumentException e) {
            return Optional.empty();
        }
        return repo.findActive(keyId)                            // not revoked, not expired
            .filter(r -> MessageDigest.isEqual(r.secretHash(), sha256(secret)))  // constant time
            .map(r -> { usage.recordLastUsed(keyId); return r.toPrincipal(); });
    }

    private static byte[] sha256(byte[] in) {
        try { return MessageDigest.getInstance("SHA-256").digest(in); }
        catch (NoSuchAlgorithmException e) { throw new IllegalStateException(e); }
    }
}
```

**Why SHA-256 here when Section 66.5.1 said never to use it for passwords?** Because the input is 256 bits of randomness, not a human-chosen word. Brute-forcing 2^256 possibilities is impossible regardless of hash speed, so a slow hash buys nothing and would add 100 milliseconds to every API call. **Slow hashing compensates for low-entropy input. A random key has no low entropy to compensate for.**

**The key ID makes lookup an index hit,** rather than hashing the presented key and scanning. `MessageDigest.isEqual` compares in constant time, so response timing does not reveal how many bytes matched. `recordLastUsed` should be batched or sampled, not a database write per request.

**The prefix is a detection mechanism.** GitHub's secret scanning partner programme lets issuers register a pattern; when a matching string is pushed to a public repository, the issuer is notified and can revoke it within minutes. GitHub adopted prefixed tokens (`ghp_`, `gho_` and others) with a checksum for its own tokens for the same reason, and Stripe's `sk_live_` and `sk_test_` prefixes make the key's power and environment obvious to anyone who sees one. **Section 66.1's leaked key would have been revoked fourteen months earlier.**

**When an API key is the wrong tool:** when a program acts on behalf of a user (use OAuth2, Chapter 67), when the caller is a browser (a key in JavaScript is public), or when the key would need to be short lived (that is a token, not a key).

### 66.5.7 Identity between services

**Inside the system, two identities travel with each request:** the service making the call, and the end user on whose behalf it is made. They answer different questions.

```
Service identity:  "Is this really the booking service?"   -> mTLS, SPIFFE ID (Chapter 68)
User identity:     "Which customer is this for?"           -> signed assertion or token
                                                              forwarded by the gateway
```

**The gateway authenticates the external credential once** and forwards a verified identity assertion inward, stripping the raw credential, as Chapter 28 described. Downstream services trust the assertion because the hop is authenticated by the mesh (Chapter 27).

**The confused deputy problem** is what happens when a service uses its own powerful identity to act on a user's request without checking the user's rights. The reporting service can read every customer's shipments, so if it accepts "generate a report for customer X" without verifying the caller belongs to X, any user can obtain any customer's data through it. **The fix is that authorization decisions use the end user's identity, even several hops deep,** and service identity only answers whether this service is allowed to make this kind of call at all.

## 66.6 Architecture Diagram

```mermaid
graph TB
    B[Browser / mobile] -->|password + MFA| IDS[Identity service<br/>Argon2id hashes<br/>TOTP / WebAuthn<br/>breached-password check]
    IDS -->|session cookie or token| B
    IDS --> SS[(Redis: sessions<br/>central revocation)]

    P[Partner integration] -->|API key trk_live_...| GW
    B -->|session / token| GW[API gateway<br/>AUTHENTICATE: who is this?<br/>pre-auth rate limit first]
    GW --> KS[(API key store<br/>SHA-256 of secret, scopes, expiry)]

    GW -->|verified identity assertion<br/>raw credential stripped| SVC[Shipment service<br/>AUTHORIZE: this object?<br/>PEP]
    SVC --> PDP[Policy engine OPA sidecar<br/>PDP, FAILS CLOSED]
    SVC --> DB[(PostgreSQL<br/>tenant-scoped queries<br/>+ row level security)]
    SVC -->|mTLS service identity<br/>+ end-user assertion| RPT[Reporting service<br/>re-checks USER rights:<br/>no confused deputy]
```

```
  browser / mobile                      partner integration
     | password + MFA                       | API key (prefixed, scoped, expiring)
     v                                      |
  IDENTITY SERVICE                          |
     Argon2id, TOTP/WebAuthn                |
     sessions in Redis (revocable)          |
     |                                      |
     +-------------> API GATEWAY <----------+
                       1. pre-auth rate limit (protects the expensive hash/verify)
                       2. AUTHENTICATE: credential -> principal       (401 on failure)
                       3. strip raw credential, forward identity assertion
                       |
                       v
                   SHIPMENT SERVICE  (PEP)
                       4. AUTHORIZE: principal + action + THIS OBJECT  (403/404)
                          via OPA sidecar (PDP) -> fails CLOSED
                       5. query scoped by tenant: WHERE customer_id = ?
                       |
                       v
                   POSTGRESQL with row level security
                       a forgotten WHERE returns nothing, not everything

  AuthN once at the edge.  AuthZ on every object, in the service that owns it.
```

## 66.7 Request Flow

```mermaid
sequenceDiagram
    participant U as User
    participant I as Identity service
    participant R as Redis sessions
    participant G as Gateway
    participant S as Shipment service
    participant O as OPA sidecar
    participant D as PostgreSQL

    U->>I: POST /login (email, password)
    I->>I: rate limits per IP and per account
    I->>I: Argon2id verify (~200 ms by design)
    I-->>U: 200, MFA required
    U->>I: POST /login/mfa (TOTP 482913)
    I->>I: verify code, counter > last used
    I->>R: create session, NEW session ID
    I-->>U: Set-Cookie __Host-SID (HttpOnly, Secure, SameSite)

    U->>G: GET /api/shipments/7c1e... (cookie)
    G->>R: look up session
    R-->>G: principal: user 41, customer acme
    G->>S: forward with identity assertion (no cookie)
    S->>O: may user 41 shipment:read 7c1e...?
    O-->>S: allow (customer matches)
    S->>D: SELECT ... WHERE id = ? AND customer_id = ?
    D-->>S: row
    S-->>U: 200 shipment

    U->>G: GET /api/shipments/9a40... (another tenant)
    G->>S: forward
    S->>D: SELECT ... WHERE id = ? AND customer_id = acme
    D-->>S: no rows
    S-->>U: 404 (existence not revealed)

    Note over I,R: admin revokes user 41
    I->>R: delete all sessions for user 41
    U->>G: next request
    G->>R: look up session
    R-->>G: not found
    G-->>U: 401
```

1. **Login is rate limited before the expensive hash,** so the hash cannot be used as a denial of service lever.
2. **The password alone produces no session.** MFA completes first, and the TOTP counter cannot be replayed.
3. **A fresh session ID is issued at login,** defeating fixation, in a cookie script cannot read.
4. **The gateway authenticates and strips the credential;** the service authorises against the specific object.
5. **The tenant is in the query,** so a foreign ID returns 404 rather than another customer's data.
6. **Revocation is a delete in the shared store,** effective on the very next request.

## 66.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Password store | Verifies knowledge factor | Fast or unsalted hash, so a leak reveals passwords | Argon2id or bcrypt, salted, tuned work factor, optional pepper |
| Login limiter | Slows guessing | Per-IP only, so distributed stuffing passes | Per IP, per account, global failure ratio |
| MFA | Second factor | SMS or TOTP phished in real time | WebAuthn where possible; hashed recovery codes |
| Session store | Holds post-login state | Instance memory, so revocation is impossible | Shared store, central delete, absolute timeout |
| Session cookie | Carries the session | Readable by script, sent cross-site | HttpOnly, Secure, SameSite, `__Host-` prefix |
| API key store | Program credentials | Plaintext, unscoped, immortal | Hash of secret, scopes, expiry, last used, prefix |
| Authenticator (gateway) | Credential to principal | Raw credential forwarded inward | Verify once, forward an assertion, strip credential |
| Enforcement point | Applies decisions | Checks endpoint, not object | Ownership in the query; one named check per resource |
| Decision point | Evaluates policy | Fails open when unavailable | Fail closed; replicated; short-lived decision cache |
| Database policy | Last line of defence | Forgotten WHERE returns all tenants | Row level security with `SET LOCAL` per transaction |
| Audit log | Records decisions | Absent, so a nine-day scrape goes unseen | Log denials and unusual read volume per principal |

## 66.9 Production Example

**Google's Zanzibar** (USENIX ATC 2019) is the reference design for Section 66.5.5. It serves authorization checks for services including Drive, YouTube, and Calendar from a single relationship-tuple store, with consistency tokens solving the new enemy problem and aggressive caching keeping checks fast. Its model is the basis of open source systems such as SpiceDB and OpenFGA.

**Google's BeyondCorp** papers describe moving away from the idea that being inside the corporate network grants access. Every request is authenticated and authorised based on user and device identity, regardless of network location, which is the principle behind Section 66.5.7: being inside the VPC is not an identity.

**GitHub's token format change** (2021) introduced identifiable prefixes and a checksum for personal access tokens and OAuth tokens, explicitly to make leaked tokens detectable by secret scanning with few false positives. Their secret scanning partner programme extends the same detection to other issuers' keys. **Stripe** separates publishable keys, secret keys, and restricted keys with limited permissions, with live and test environments visible in the key prefix itself.

**AWS IAM** is a widely used ABAC and RBAC hybrid with a precise, published evaluation order: everything is denied by default, an explicit allow grants, and **an explicit deny always wins** over any allow. That rule is worth copying, because it lets a security team add a guardrail that no individual allow can override.

**The OWASP API Security Top 10** lists broken object level authorization as the first risk, which is Section 66.1's breach exactly, and broken authentication as the second.

## 66.10 Advantages

- **Separating authentication from authorization** lets each be done once in the right place: identity at the edge, permission at the object.
- **Slow, salted password hashing** makes a database leak survivable rather than catastrophic.
- **MFA, especially WebAuthn,** makes a stolen password insufficient and defeats phishing.
- **Server-side sessions in a shared store** give immediate, central revocation.
- **Tenant scoping in queries plus row level security** makes cross-tenant leaks structurally hard.
- **Policy engines** put authorization rules in one reviewable, testable place.
- **Well-designed API keys** are detectable when leaked, limited in scope, and rotatable without downtime.

## 66.11 Limitations

- **Authorization cannot be centralised completely,** because only the owning service knows what an object is and who owns it.
- **Strong password hashing costs CPU** on every login and turns the login endpoint into a denial of service target.
- **MFA adds friction** and moves risk to account recovery.
- **Central sessions add a lookup per request** and a dependency on the session store.
- **ABAC and policy engines** can become hard to audit: "who can see this?" may require evaluating every rule.
- **ReBAC at scale needs a dedicated, consistent store,** which is a large system to run.
- **API keys are long-lived bearer secrets** and will eventually leak somewhere.

## 66.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Argon2id or bcrypt | Leaked hashes resist guessing | CPU per login | A leak reveals most passwords in hours |
| Server-side sessions | Immediate revocation | Store lookup per request | Revocation waits for token expiry |
| Self-contained tokens | No lookup; any instance verifies | Revocation is hard (Chapter 67) | A shared session store on the hot path |
| MFA required | Stolen passwords insufficient | Friction, support cost, recovery risk | Credential stuffing succeeds |
| WebAuthn over TOTP | Phishing resistant | Device and recovery complexity | Real-time relay phishing works |
| Object-level checks | Tenant isolation | A check per object, everywhere | Any account reads any data |
| Row level security | Safety net for forgotten filters | Connection context management, harder debugging | One missing WHERE leaks every tenant |
| Central PDP | One place for policy | Network hop; hard dependency | Rules duplicated and diverging across services |
| Fail closed authz | No access when unsure | PDP outage blocks requests | Outages become breaches |
| Scoped, expiring keys | Bounded blast radius | Customer rotation effort | One leak grants everything forever |

The trade at the centre: **every check you add costs latency and availability, and every check you skip is a path to someone else's data.** Authentication can be made cheap by doing it once at the edge. Authorization cannot be skipped per object, so the engineering goes into making the per-object check cheap, not into avoiding it.

## 66.13 Common Mistakes

- **Checking that the user is logged in and calling it authorization.** Section 66.1's whole breach.
- **Loading an object by ID and checking ownership afterwards,** in some handlers and not others, or treating unguessable IDs as access control.
- **Returning 403 for foreign objects,** confirming they exist.
- **Fast or unsalted password hashes,** or waiting for logins to upgrade legacy hashes.
- **Hard account lockout,** letting an attacker lock out any user by name.
- **Per-IP login limits only,** which distributed stuffing walks past.
- **SMS as the only second factor** for high-value accounts, or MFA that can be reset by email alone.
- **Sessions held in instance memory,** so revocation means restarting the fleet.
- **No new session ID at login,** permitting session fixation.
- **API keys in plaintext,** without prefix, scope, expiry, or last-used tracking.
- **API keys in browser or mobile code,** where they are public.
- **Authorization services that fail open.**
- **Services using their own identity to act on user requests** without checking the user's rights.
- **Forwarding the raw credential to every internal service.**

## 66.14 Interview Questions

1. What is the difference between authentication and authorization, and between 401 and 403?
2. How should passwords be stored, and why is SHA-256 wrong for them but acceptable for API keys?
3. Server-side sessions or self-contained tokens for a browser app? Justify it.
4. How do you defend a login page against credential stuffing from 40,000 IPs?
5. Why is TOTP phishable and WebAuthn not?
6. What is broken object level authorization, and how do you prevent it structurally?
7. Compare RBAC, ABAC, and ReBAC with an example where each is the right choice.
8. Should an authorization service fail open or closed? How does that differ from a rate limiter?
9. Design an API key system. What is stored, and how is a leaked key detected and revoked?
10. What is the confused deputy problem in microservices?
11. What is the new enemy problem, and how does Zanzibar solve it?
12. How do you revoke a user's access across thirty instances immediately?

## 66.15 Production Best Practices

- **Authenticate once at the edge; authorise every object in the service that owns it.**
- **Put the tenant or owner in the query,** so loading without the check is impossible.
- **Add row level security** as a safety net for multi-tenant tables.
- **Return 404 for objects the caller may not know exist.**
- **Hash passwords with Argon2id or bcrypt,** tuned to 100 to 500 milliseconds, and wrap legacy hashes immediately.
- **Check new passwords against breached password lists** using k-anonymity.
- **Rate limit logins per IP, per account, and on global failure ratio,** with delays rather than hard lockouts.
- **Offer WebAuthn and passkeys; require MFA for staff and high-value accounts.**
- **Use server-side sessions in a shared store** for browser apps, with HttpOnly, Secure, SameSite cookies.
- **Rotate the session ID at login** and enforce idle and absolute timeouts.
- **Issue API keys with a recognisable prefix, hashed storage, scopes, expiry, and last-used tracking;** register the prefix with secret scanning.
- **Make authorization fail closed,** and engineer the decision point for availability.
- **Keep policy in one reviewed place,** whether a policy engine or a named authorization component.
- **Propagate the end user's identity** through internal hops and authorise with it.
- **Log authorization denials and unusual per-principal read volume,** and alert on them.

## 66.16 Summary

Authentication establishes who a caller is; authorization decides what that caller may do, to which object, right now. Section 66.1's platform had authentication everywhere and object-level authorization nowhere, so a single valid customer account walked a sequential ID space and downloaded 4.1 million shipments belonging to other companies. Every request was logged in, and none was checked against the object it touched.

**Authorization belongs to the object, and therefore to the service that owns the object.** The gateway can verify identity and apply coarse rules, but only the shipment service knows who owns shipment 88413. The structural fix is to make ownership part of the lookup, `findByIdAndCustomerId` rather than `findById` followed by an `if`, so no handler can forget the check, with row level security underneath as a safety net and 404 rather than 403 so existence does not leak. When rules grow beyond ownership, they move into one named place: a dedicated authorization component, or a policy engine such as OPA, and for sharing and hierarchies a relationship-based system in the style of Google's Zanzibar. Whatever evaluates the decision must fail closed, because an authorization service that allows when unsure has turned its outage into a breach.

**Credentials must be designed on the assumption that they will leak.** Passwords are hashed with a deliberately slow, salted, memory-hard function such as Argon2id, so a stolen table yields thousands of guesses per second rather than billions, and legacy hashes are wrapped immediately rather than upgraded only at login. API keys are random, prefixed so scanners recognise them, stored only as a hash, scoped to what the integration needs, expiring, and tracked by last use, so a key leaked to a public repository is detected and revoked in minutes rather than discovered fourteen months later. SHA-256 is right for the key and wrong for the password because the key has 256 bits of entropy and the password does not.

**Passwords alone no longer establish identity,** because users reuse them and billions are public. Credential stuffing from tens of thousands of IPs passes per-IP limits, so defences layer per account, global failure ratio, breached password checks, and above all multi-factor authentication. Factors differ: SMS and TOTP can be relayed by a phishing page, while WebAuthn signs a challenge bound to the real site's origin and cannot. Sessions for browser apps live in a shared store behind a hardened cookie, which makes revocation a delete rather than six hours of waiting, and inside the system the end user's identity travels with every request so that no service becomes a confused deputy acting with its own power on someone else's behalf.

## 66.17 Quick Revision Notes

- **AuthN = who (401). AuthZ = may they, on this object (403, or 404 to hide existence).**
- **Check the OBJECT, not the endpoint.** Put the tenant in the query. BOLA is OWASP API risk number one.
- **Unguessable IDs are defence in depth, not authorization.**
- **Row level security** with `SET LOCAL` per transaction as a safety net.
- **Passwords: Argon2id or bcrypt, salted, 100 to 500 ms.** Optional pepper in a KMS. Wrap legacy hashes now.
- **API keys: SHA-256 is fine** (256 bits of entropy). Prefix, scopes, expiry, last used, show once.
- **Stuffing defence:** per IP, per account (delay, not lock), global failure ratio, breached password check, MFA.
- **MFA strength:** SMS weakest (SIM swap); TOTP and push are phishable (relay, fatigue); **WebAuthn is the only phishing-resistant one.**
- **Sessions:** shared store, new ID at login, idle plus absolute timeout, `HttpOnly; Secure; SameSite`.
- **RBAC** for staff roles, **ABAC** for contextual rules, **ReBAC** for sharing; most systems mix them.
- **AuthZ fails CLOSED** (rate limiters fail open).
- **PEP enforces, PDP decides, PIP supplies attributes.**
- **Confused deputy:** authorise with the END USER's identity, not the service's.
- **Explicit deny wins** (AWS IAM's rule, worth copying).

## 66.18 Mini Quiz

1. A request carries a valid session cookie and the user's role permits the endpoint. Is it authorised?
2. Why is a slow hash essential for passwords but unnecessary for 256-bit API keys?
3. Credential stuffing comes from 40,000 IPs at fifty attempts each. Why does a per-IP limit fail, and what works?
4. Why can a phishing page defeat TOTP but not WebAuthn?
5. Should a foreign shipment return 403 or 404?
6. Why must an authorization decision point fail closed when a rate limiter fails open?
7. What is a confused deputy, and how do you prevent one?

**Answers**

1. Not necessarily, and this is the exact gap Section 66.1 fell into. The cookie establishes who the caller is and the role check establishes that this kind of caller may use this kind of operation, but neither says anything about the specific object in the request. A customer role legitimately permits reading shipments, and the question that matters is whether it permits reading shipment 88413, which belongs to another company. Authorization is only complete when it has considered the principal, the action, the specific resource, and any relevant context. The structural way to guarantee this is to make the ownership condition part of the data access itself, so the query cannot return an object the caller does not own.

2. Because the cost of guessing depends on how many plausible inputs there are. Human passwords come from a small, predictable space: dictionary words, names, leaked passwords, and common patterns, so an attacker who can compute billions of SHA-256 hashes per second will recover most of a leaked table quickly. A slow, memory-hard function such as Argon2id cuts that to thousands per second and makes the attack uneconomic. An API key generated from 256 random bits has 2^256 possible values, and no hash speed makes that searchable, so slowing the hash adds nothing to security while adding a hundred milliseconds to every API request. Slow hashing is compensation for low entropy, and a random key has none to compensate for.

3. Because each IP stays far below any threshold that would not also block legitimate users behind shared addresses, such as offices and mobile carrier NAT. Fifty attempts from one address over six hours looks like a busy office. What works is layering signals that the attacker cannot spread out: a per-account limit with increasing delays, because every attempt against a given account counts no matter which IP sent it; a global login failure ratio, which jumps dramatically during an attack and can trigger stricter challenges for everyone; rejecting passwords that appear in breach corpuses, which removes most of what the attacker is trying; device and location signals that require extra verification; and multi-factor authentication, which makes a correct password insufficient on its own. MFA is the control that actually changes the outcome; the rest reduce volume.

4. A TOTP code proves that the user has the shared secret, but the code itself carries no information about which website asked for it. A phishing page that looks like the real login collects the password and then the six-digit code, and replays both to the real site within the thirty-second window, so the attacker logs in successfully. WebAuthn works differently: the browser passes the origin of the page into the data the authenticator signs, and the authenticator uses a key pair specific to the real site's domain. A signature produced on the phishing domain either cannot be produced at all, because no credential exists for that domain, or is bound to the wrong origin and is rejected by the real server. The binding to the origin is done by the browser, not the user, so the user cannot be tricked into bypassing it.

5. Usually 404. A 403 tells the caller that the shipment exists and that they are not allowed to see it, which leaks information: an attacker can enumerate which IDs are real, learn volume, and target valid objects. Returning 404 makes a foreign object indistinguishable from a non-existent one. Writing the query as a lookup by both ID and owner produces this naturally, because a foreign shipment simply returns no rows. 403 remains correct when the caller already knows the resource exists and the denial is about the action, for example a read-only user attempting to modify a shipment they can see.

6. Because they protect different things and fail in opposite directions. A rate limiter protects capacity, so if it cannot reach its shared store, allowing traffic risks some overload, while rejecting everything guarantees the outage the limiter was meant to prevent. An authorization decision protects data, so allowing a request when the decision is unknown risks disclosing another customer's information, which is a breach and is irreversible once it happens, whereas a denial is a temporary availability problem. The consequence is that an authorization decision point is a hard dependency and has to be engineered accordingly: deployed close to callers, often as a sidecar or library, replicated, with short-lived cached decisions so that brief outages do not block every request.

7. A confused deputy is a component that holds broad privileges and is tricked into using them on behalf of a caller who does not have them. A reporting service that can read every customer's shipments, and that generates a report for whichever customer ID the request names, will happily produce another company's report for any user who asks, because it checked only that the request came from a legitimate internal caller. The prevention is to carry the end user's identity through every internal hop as a verified assertion and make authorization decisions with that identity, so the reporting service checks that the user belongs to the customer named in the request. The service's own identity then answers only the narrower question of whether this service is allowed to call that endpoint at all.

## 66.19 Hands-on Exercise

**Part 1: reproduce the breach.** Build a Spring Boot endpoint `GET /shipments/{id}` that loads by ID. Create two customers, log in as one, and fetch the other's shipments by incrementing the ID.

**Part 2: fix it structurally.** Replace the lookup with `findByIdAndCustomerId`, switch IDs to UUIDs, and return 404 for foreign objects. Write a test that asserts every shipment endpoint returns 404 for a second tenant's data.

**Part 3: add row level security.** Enable RLS on the shipments table, set `app.customer_id` with `SET LOCAL` in a transaction hook, then deliberately remove the `WHERE` clause and confirm no foreign rows are returned. Then use plain `SET` and observe tenant context leaking through the connection pool.

**Part 4: crack your own hashes.** Hash 10,000 common passwords with unsalted SHA-256 and with Argon2id. Measure guesses per second against each with a simple loop. Then wrap the SHA-256 hashes in Argon2id and implement verification for the wrapped form.

**Part 5: implement TOTP.** Implement Section 66.5.3's TOTP, enrol it in an authenticator app via an `otpauth://` QR code, and verify codes, including replay rejection.

**Part 6: build API keys.** Implement Section 66.5.6's issuance and verification, including scopes and expiry. Write a regular expression that would let a secret scanner detect your keys, and test it against a file of random strings for false positives.

**Part 7: revoke centrally.** Store sessions with Spring Session in Redis across three instances. Implement "sign out everywhere" and confirm the next request on any instance returns 401.

**Part 8: externalise policy.** Run OPA as a sidecar with Section 66.5.5's policy. Call it from the service, then stop the sidecar and confirm requests are denied rather than allowed.

## 66.20 Further Reading

- OWASP API Security Top 10, especially API1 Broken Object Level Authorization and API2 Broken Authentication.
- OWASP Password Storage Cheat Sheet and Authentication Cheat Sheet.
- NIST Special Publication 800-63B, Digital Identity Guidelines: Authentication and Lifecycle Management.
- RFC 6238 (TOTP) and RFC 4226 (HOTP); the W3C Web Authentication (WebAuthn) specification.
- Pang et al., "Zanzibar: Google's Consistent, Global Authorization System", USENIX ATC 2019.
- Ward and Beyer, "BeyondCorp: A New Approach to Enterprise Security", ;login: 2014, and the follow-up papers.
- Open Policy Agent documentation and the Rego language reference.
- AWS IAM documentation on policy evaluation logic.
- GitHub's engineering post on their new authentication token formats, and the secret scanning partner programme documentation.
- Spring Security reference documentation on password storage, session management, and method security.
- Chapter 28 for the gateway's place in the authentication pipeline, Chapter 27 for service identity in the mesh, Chapter 24 for why sessions in instance memory fail, Chapter 62 for login rate limiting, Chapter 67 for OAuth2 and JWT, and Chapter 68 for TLS, mTLS, and key management.

---

**Next chapter: Chapter 67, OAuth2 and JWT.** How one application gets permission to act on a user's behalf without ever seeing their password, what a JWT actually guarantees, and why a signed token that cannot be revoked is both the best and the most dangerous property of stateless authentication.
