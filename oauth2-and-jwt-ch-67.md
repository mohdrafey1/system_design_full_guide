# Chapter 67: OAuth2 and JWT

## 67.1 Problem Statement

The tracking platform wants an ecosystem. E-commerce plugins should be able to read a merchant's shipments and create bookings on the merchant's behalf, so that a shop owner never has to copy tracking codes by hand.

**The first version asks merchants to type their portal password into the plugin.** Within a year, 212 plugins hold merchant passwords. One plugin vendor is breached and **9,000 merchant passwords** leak, each with full access to the merchant's account, including billing and user management. Merchants cannot revoke one plugin's access without changing their password, which breaks every other plugin.

So the team builds OAuth2, and issues JWTs as access tokens. Six months later, a second incident review lists four new failures.

**Redirect URIs are matched by prefix.** A registered `https://shopplug.example.com` also matches `https://shopplug.example.com.attacker.net/cb`, so an attacker crafts a login link that sends a merchant's authorization code to their own server, and exchanges it for a token.

**Access tokens are JWTs valid for 30 days.** A plugin vendor logs full request URLs, including tokens passed as query parameters, to a third-party log service, which is compromised. **9,400 tokens leak, and every one stays valid for weeks,** because the resource servers verify signatures locally and there is no way to revoke a JWT.

**One service accepts a token signed with HS256 using the platform's RSA public key as the HMAC secret.** The public key is published at the JWKS endpoint, so anyone can mint a token that this service accepts as genuine. This is the algorithm confusion attack, publicly documented since 2015.

**And the JWT payload contains the merchant's email and phone number,** readable by anyone who sees the token, because a JWT is signed, not encrypted, and base64 is an encoding, not a cipher.

**OAuth2 is a protocol for delegating limited access without sharing passwords. JWT is a token format whose signature proves who issued it. Neither is secure by default: the protocol is safe only with exact redirect matching, PKCE, and short-lived tokens, and the format is safe only when the verifier fixes the algorithm and checks every claim.**

## 67.2 Why This Problem Exists

**Delegation used to mean sharing passwords.** A third party that holds your password has all of your access, forever, and cannot be revoked individually. OAuth exists to replace that with a scoped, revocable, per-application grant.

**Browsers are a hostile transport.** The authorization dance happens through redirects in a user's browser, where URLs are logged, leaked through `Referer` headers, intercepted by malicious apps registered for the same URL scheme, and manipulated by attackers. Most OAuth vulnerabilities are about getting a code or token to the wrong place.

**Stateless verification is the whole appeal of JWTs and also their central weakness.** A resource server that checks a signature without asking anyone can scale without a shared store, and for exactly the same reason cannot learn that a token was revoked.

**Token formats are flexible on purpose, and flexibility is attack surface.** A JWT header names its own algorithm. A verifier that believes the token about how to verify the token has handed the decision to the attacker.

**And the specifications are a family, not a document.** OAuth2 is RFC 6749 plus PKCE, plus token introspection, plus revocation, plus a security best current practice, plus OpenID Connect on top. Teams implement the first document and miss the ones that fixed it.

## 67.3 Real World Analogy

A hotel, a guest, and a cleaning company.

**Sharing your password** is giving the cleaning company your passport and your credit card so they can ask reception for a key. They can now do anything you can, and the only way to stop them is to get a new passport.

**OAuth** is reception giving the cleaner a key card for your room only, valid from ten until noon, after you confirm at the desk that you want them to have it. The cleaner never sees your passport. Reception can cancel that card without touching yours. **You (resource owner) approve; reception (authorization server) issues; the cleaner (client) carries; the door (resource server) checks.**

**The authorization code is a claim ticket,** not the key itself. Reception hands you a ticket, you pass it to the cleaner, and the cleaner exchanges it at the desk for the key card while showing their company ID. A ticket intercepted on the way is worthless without the company ID. **PKCE is the cleaner whispering a secret phrase to reception at the start and having to repeat it to collect the card,** so even a stolen ticket from a cleaner with no company ID cannot be redeemed by someone else.

**A JWT is a key card with your room number and expiry printed on it and a tamper-proof hologram.** Any door can check the hologram and the printed details without calling reception, which is fast. But if you report the card stolen, the doors do not know, because they never call reception. The only protection is that the card expires soon. **And the printed details are visible to anyone who picks up the card,** so you do not print the guest's phone number on it.

## 67.4 Simple Explanation

**OAuth2 lets a user grant an application limited access to their data on another service, without giving the application their password.**

**Four roles:**

```
RESOURCE OWNER        the merchant, who owns the shipments
CLIENT                the plugin that wants access
AUTHORIZATION SERVER  issues tokens after the owner consents (auth.tracking...)
RESOURCE SERVER       the API that holds the data and checks tokens (api.tracking...)
```

**Grants, which are ways of obtaining a token:**

| Grant | Who uses it | Status |
|---|---|---|
| **Authorization code + PKCE** | Any app acting for a user: web, mobile, SPA | **The default for user delegation** |
| **Client credentials** | A service acting as itself, no user | The default for machine to machine |
| **Device authorization** | TVs, CLIs, devices without a browser | For input-constrained devices |
| **Refresh token** | Any client renewing an expired access token | Used alongside the above |
| Implicit | Old SPAs | **Removed** in OAuth 2.1: token in the URL |
| Resource owner password | Legacy first-party apps | **Removed** in OAuth 2.1: the client sees the password |

**Three kinds of token:**

```
ACCESS TOKEN    presented to the API. Short lived (5 to 15 minutes). Has scopes.
REFRESH TOKEN   presented ONLY to the authorization server to get a new access token.
                Longer lived, rotated on use, revocable.
ID TOKEN        OpenID Connect. Tells the CLIENT who logged in. Never sent to an API.
```

**And JWT, the format access tokens and ID tokens commonly use:**

```
eyJhbGciOiJFUzI1NiIsImtpZCI6IjIwMjYtMTEtYSJ9 . eyJzdWIiOiJtZXJjaGFudDo0MSIs... . MEUCIQ...
|_________________________________________|   |__________________________|   |_______|
 HEADER: algorithm, key ID                     PAYLOAD: claims                 SIGNATURE
 base64url JSON                                base64url JSON (NOT encrypted)  over header.payload
```

**The one-line summary:** **OAuth2 decides who gets a token and for what. JWT is one way to write the token down. OIDC adds "and here is who the user is".**

## 67.5 Technical Deep Dive

### 67.5.1 The authorization code flow with PKCE

This is the flow Section 67.1's plugins should have used from the start. Every step exists to defeat a specific attack.

**Step 1: the client builds a PKCE pair and a state value.**

```java
public record PkcePair(String verifier, String challenge) {

    private static final SecureRandom RANDOM = new SecureRandom();

    public static PkcePair generate() {
        byte[] bytes = new byte[32];
        RANDOM.nextBytes(bytes);
        // 43 characters of base64url: within RFC 7636's 43 to 128 character range.
        String verifier = Base64.getUrlEncoder().withoutPadding().encodeToString(bytes);
        try {
            byte[] digest = MessageDigest.getInstance("SHA-256")
                    .digest(verifier.getBytes(StandardCharsets.US_ASCII));
            String challenge = Base64.getUrlEncoder().withoutPadding().encodeToString(digest);
            return new PkcePair(verifier, challenge);
        } catch (NoSuchAlgorithmException e) {
            throw new IllegalStateException(e);
        }
    }
}
```

**Step 2: redirect the user's browser to the authorization server.**

```http
GET /authorize?response_type=code
    &client_id=shopplug
    &redirect_uri=https%3A%2F%2Fshopplug.example.com%2Foauth%2Fcallback
    &scope=shipments%3Aread%20bookings%3Awrite
    &state=Zk2v8QpL3x
    &code_challenge=E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM
    &code_challenge_method=S256 HTTP/1.1
Host: auth.tracking.example.com
```

**Step 3: the user logs in (Chapter 66) and consents** to "ShopPlug wants to read your shipments and create bookings". The authorization server records the grant.

**Step 4: the browser is redirected back with a short-lived, single-use code.**

```http
HTTP/1.1 302 Found
Location: https://shopplug.example.com/oauth/callback?code=SplxlOBeZQQYbYS6WxSbIA&state=Zk2v8QpL3x
```

**Step 5: the client's backend exchanges the code, proving it is the same party that started the flow.**

```http
POST /token HTTP/1.1
Host: auth.tracking.example.com
Authorization: Basic c2hvcHBsdWc6c2VjcmV0   (confidential clients authenticate)
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code
&code=SplxlOBeZQQYbYS6WxSbIA
&redirect_uri=https%3A%2F%2Fshopplug.example.com%2Foauth%2Fcallback
&code_verifier=dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk
```

```json
{
  "access_token": "eyJhbGciOiJFUzI1NiIsInR5cCI6ImF0K2p3dCIsImtpZCI6IjIwMjYtMTEtYSJ9...",
  "token_type": "Bearer",
  "expires_in": 600,
  "refresh_token": "rt_8KxQ0f2vJ7hT...",
  "scope": "shipments:read bookings:write"
}
```

**What each defence stops:**

```
EXACT redirect_uri match      Section 67.1's prefix bug: code sent to an attacker's host.
                              String equality against the registered value. No prefixes,
                              no wildcards, no "starts with".
state                         CSRF on the callback: an attacker cannot make a victim's
                              browser complete a flow the attacker started.
PKCE (code_verifier)          A stolen code is useless without the verifier, which never
                              left the client. Essential for mobile apps and SPAs, which
                              cannot keep a client secret. OAuth 2.1 requires it for all.
code: single use, ~60 s       A replayed code fails; if a code is used twice, revoke
                              every token issued from it.
code -> token via BACK channel  The token never appears in a browser URL, history, or log.
```

**Why the implicit flow was removed:** it returned the access token directly in the redirect URL fragment, so the token passed through browser history and could be read by any script on the page. PKCE gives SPAs and mobile apps the code flow without needing a secret, so the implicit flow has no remaining purpose.

### 67.5.2 The other grants

**Client credentials** is OAuth with no user: a service authenticates as itself and receives a token for its own permissions.

```http
POST /token HTTP/1.1
Content-Type: application/x-www-form-urlencoded
Authorization: Basic <billing-svc credentials>

grant_type=client_credentials&scope=shipments:read
```

The tracking platform's billing job uses this to read shipment volumes for invoicing. **Prefer mTLS or a signed JWT assertion (`private_key_jwt`) over a shared client secret** for authenticating the client, because then there is no reusable secret to leak.

**Device authorization (RFC 8628)** handles a warehouse handheld scanner or a CLI with no convenient browser. The device shows a short code and a URL; the user enters the code on their phone, logs in, and approves; the device polls the token endpoint until approval arrives.

**Token exchange (RFC 8693)** lets a service swap one token for another, for example exchanging a user's access token for a narrower token to call a downstream service, carrying the user's identity without forwarding the original credential. It is the standard answer to Chapter 66's confused deputy problem when tokens cross service boundaries.

**The password grant** let a client collect the user's password and exchange it for a token. It trains users to type passwords into applications, cannot support MFA or federated login cleanly, and is removed in OAuth 2.1.

### 67.5.3 OpenID Connect: authentication on top of delegation

**OAuth2 is about access, not identity.** An access token says "the bearer may read shipments"; it does not, by specification, tell the client who the user is. Using it as proof of login was a common and exploitable mistake: a malicious app could obtain a token for its own users and replay it into another app that treated "has a valid token" as "is this user".

**OpenID Connect adds an ID token,** a JWT issued to the client that says who authenticated, when, and how:

```json
{
  "iss": "https://auth.tracking.example.com",
  "sub": "user:41",
  "aud": "shopplug",
  "exp": 1796303400,
  "iat": 1796303100,
  "auth_time": 1796303080,
  "nonce": "n-0S6_WzA2Mj",
  "amr": ["pwd", "otp"],
  "email": "ops@acme.example"
}
```

**The client must check that `aud` is its own client ID and `nonce` matches the value it sent,** which binds this ID token to this login attempt. `amr` tells the client which factors were used, so it can demand step-up authentication for sensitive actions.

**OIDC also standardises discovery.** `https://auth.tracking.example.com/.well-known/openid-configuration` publishes the endpoints, supported algorithms, and the `jwks_uri` where public signing keys live, so a resource server configures itself from the issuer URL alone.

```
ID TOKEN      audience = the client.   "Who logged in."      Client reads it.
ACCESS TOKEN audience = the API.      "What may be done."   API reads it.

Sending an ID token to an API as a bearer token is wrong: its audience is the
client, so a correctly built API rejects it, and a badly built one accepts a
token minted for a different purpose.
```

### 67.5.4 JWT structure and claims

A JWT (RFC 7519) as signed in practice is a JWS: three base64url segments joined by dots.

```json
// Header
{ "alg": "ES256", "typ": "at+jwt", "kid": "2026-11-a" }

// Payload (an RFC 9068 access token)
{
  "iss": "https://auth.tracking.example.com",
  "sub": "user:41",
  "aud": "https://api.tracking.example.com",
  "client_id": "shopplug",
  "scope": "shipments:read bookings:write",
  "exp": 1796303700,
  "iat": 1796303100,
  "jti": "a3f1c9e0-8b2d-4e7a-9f15-6c0d2b8e4a17",
  "customer_id": "acme"
}
```

| Claim | Meaning | Why it must be checked |
|---|---|---|
| `iss` | Who issued it | A token from another issuer, even validly signed, is not yours to trust |
| `aud` | Who it is for | A token for the billing API must not work at the shipments API |
| `exp` | Expiry | The only revocation a pure JWT has |
| `nbf`, `iat` | Not before, issued at | Reject tokens from the future beyond clock skew |
| `sub` | The principal | Who the token is about |
| `scope` | Granted permissions | Coarse authorization at the API |
| `jti` | Unique ID | Enables denylists and replay detection |
| `kid` (header) | Which key signed it | Lets verifiers pick the key during rotation |

**A JWT is readable by anyone who holds it.** Base64url decoding needs no key. Section 67.1's email and phone number were exposed to every log, proxy, and browser extension that saw the token. **Put identifiers in tokens, not personal data.** If the payload genuinely must be confidential, JWE encrypts it, at the cost of every verifier needing a decryption key, which usually means an opaque token is simpler.

**Tokens also grow.** Every claim travels on every request; a JWT carrying a list of 300 permissions is several kilobytes in every header and can exceed proxy header limits. Put a role or scope in the token and resolve fine-grained permissions at the resource server.

### 67.5.5 Signing algorithms and key rotation

| Algorithm | Type | Verifier needs | Use when |
|---|---|---|---|
| HS256 | HMAC with a shared secret | **The same secret that signs** | One service issues and verifies its own tokens |
| RS256 | RSA signature | Public key | Broad compatibility; larger tokens and keys |
| **ES256** | ECDSA P-256 | Public key | **Good default:** small signatures, widely supported |
| EdDSA (Ed25519) | Edwards curve signature | Public key | Fast and robust; check library support |

**With HMAC, every verifier can also forge,** because verifying and signing use the same secret. Distributing that secret to forty services means forty places it can leak, each of which then mints tokens for any user. **Asymmetric algorithms let any number of services verify while only the authorization server can sign,** which is why ES256 or RS256 is the default for tokens consumed by many services.

**Two classic attacks, both caused by trusting the token's header:**

```
alg: none        The token claims to be unsigned. Libraries that honoured this
                 accepted any payload with an empty signature.

alg confusion    The server expects RS256 and has an RSA PUBLIC key. The attacker
                 sends alg: HS256 and signs with the public key bytes as the HMAC
                 secret. A library that picks the algorithm from the header
                 "verifies" HMAC with that same public key, and the forgery passes.
                 This was Section 67.1's third failure.

FIX: the verifier decides the algorithm. Pin it in configuration, per key.
     Never let the token choose.
```

**Key rotation uses `kid` and a JWKS endpoint.** The authorization server publishes its current public keys:

```json
{
  "keys": [
    { "kty": "EC", "crv": "P-256", "kid": "2026-11-a", "use": "sig", "alg": "ES256",
      "x": "f83OJ3D2xF1Bg8vub9tLe1gHMzV76e8Tus9uPHvRVEU",
      "y": "x_FEzRu9m36HLN_tue659LNpXW6pCyStikYjKIWI5a0" },
    { "kty": "EC", "crv": "P-256", "kid": "2026-08-b", "use": "sig", "alg": "ES256",
      "x": "...", "y": "..." }
  ]
}
```

```
ROTATION
  t0   publish the NEW public key in JWKS; keep signing with the old one
  t1   (after verifiers' JWKS cache TTL has passed) start signing with the new key
  t2   (after the longest token lifetime has passed) remove the old public key

Verifiers cache the JWKS and refetch when they see an unknown kid, with a
rate limit on refetches, so a flood of tokens with random kids cannot turn
into a flood of JWKS requests.
```

**This is Chapter 28's fail-static principle applied to tokens:** verifiers keep working on cached keys if the authorization server is briefly unreachable.

### 67.5.6 Validating a token in Spring Boot

**Validation is a checklist, and skipping any item is a vulnerability:**

```
1. Parse; reject anything that is not exactly three segments (or the expected JWE form).
2. Algorithm: must equal the configured algorithm. Ignore the header's preference.
3. Key: select by kid from the cached JWKS of the EXPECTED issuer.
4. Signature: verify.
5. iss: equals the expected issuer exactly.
6. aud: contains THIS API's identifier.
7. exp / nbf / iat: within bounds, with small clock skew (30 to 60 seconds).
8. typ: at+jwt for access tokens, so an ID token cannot be used as one.
9. Then, and only then, read sub and scope and run authorization (Chapter 66).
```

Spring Security's resource server does most of this from configuration:

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://auth.tracking.example.com   # discovery, iss check, JWKS
          audiences: https://api.tracking.example.com      # aud check
          jws-algorithms: ES256                            # pinned algorithm
```

Or explicitly, which makes each check visible in code review:

```java
@Configuration
@EnableWebSecurity
public class ResourceServerConfig {

    private static final String ISSUER = "https://auth.tracking.example.com";
    private static final String AUDIENCE = "https://api.tracking.example.com";

    @Bean
    JwtDecoder jwtDecoder() {
        NimbusJwtDecoder decoder = NimbusJwtDecoder
                .withJwkSetUri(ISSUER + "/.well-known/jwks.json")
                .jwsAlgorithm(SignatureAlgorithm.ES256)          // the server decides
                .build();

        OAuth2TokenValidator<Jwt> audience = new JwtClaimValidator<List<String>>(
                JwtClaimNames.AUD, aud -> aud != null && aud.contains(AUDIENCE));

        decoder.setJwtValidator(new DelegatingOAuth2TokenValidator<>(
                JwtValidators.createDefaultWithIssuer(ISSUER),   // iss, exp, nbf with skew
                audience));
        return decoder;
    }

    @Bean
    SecurityFilterChain api(HttpSecurity http) throws Exception {
        http.authorizeHttpRequests(auth -> auth
                .requestMatchers(HttpMethod.GET, "/api/shipments/**")
                    .hasAuthority("SCOPE_shipments:read")
                .requestMatchers(HttpMethod.POST, "/api/bookings/**")
                    .hasAuthority("SCOPE_bookings:write")
                .anyRequest().authenticated())
            .oauth2ResourceServer(o -> o.jwt(Customizer.withDefaults()))
            .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS));
        return http.build();
    }
}
```

**Scopes are coarse authorization, not object authorization.** `SCOPE_shipments:read` means this token may read shipments; Chapter 66's object-level check still decides whether it may read shipment 88413, using `sub` or `customer_id` from the token.

### 67.5.7 Lifetimes, refresh tokens, and revocation

Section 67.1's 30-day tokens could not be revoked. **The fundamental trade is that a JWT verified without a lookup cannot be revoked without a lookup.** Every revocation strategy adds some state back:

| Strategy | Revocation delay | Cost per request | Notes |
|---|---|---|---|
| **Short access tokens (5 to 15 min)** | Up to the TTL | None | The baseline; always do this |
| Denylist of `jti` in Redis | Immediate | One cache lookup | Entries expire at the token's `exp`, so the list stays small |
| Per-user token version | Immediate for all of a user's tokens | One cache lookup | Token carries `ver`; bump the user's version to kill all |
| **Opaque token + introspection (RFC 7662)** | Immediate | A call to the auth server, cacheable | The token is a random reference; the server holds the truth |
| Phantom token | Immediate at the edge | Gateway introspects, forwards a JWT inward | Opaque outside, JWT inside |

**Short-lived access tokens need refresh tokens,** so users are not asked to log in every ten minutes. The refresh token is long lived, but it is presented only to the authorization server, which checks its state on every use. **That is where revocation actually happens.**

**Refresh token rotation with reuse detection** turns a stolen refresh token into a detectable event:

```java
@Transactional
public TokenResponse refresh(String presented, String clientId) {
    // SELECT ... FOR UPDATE: two concurrent refreshes of the same token serialise.
    RefreshToken rt = repo.findByHashForUpdate(sha256(presented))
            .orElseThrow(() -> new InvalidGrantException("unknown refresh token"));

    if (!rt.clientId().equals(clientId)) {
        throw new InvalidGrantException("client mismatch");
    }
    if (rt.isUsed()) {
        // This token was already exchanged once. Either the legitimate client
        // or an attacker holds a copy, and we cannot tell which. Revoke the
        // whole family, forcing the real user to log in again.
        repo.revokeFamily(rt.familyId());
        audit.refreshTokenReuse(rt.subject(), rt.familyId());
        throw new InvalidGrantException("refresh token reuse");
    }
    if (rt.isRevoked() || rt.isExpired(clock.instant())) {
        throw new InvalidGrantException("expired or revoked");
    }

    rt.markUsed();
    String next = opaqueTokens.generate();                       // 256 random bits
    repo.save(RefreshToken.successor(rt, sha256(next), clock.instant()));
    return new TokenResponse(accessTokens.issue(rt.subject(), rt.scopes()), next);
}
```

**Every refresh returns a new refresh token and invalidates the old one.** If an attacker steals a refresh token and uses it, the legitimate client's next refresh presents a used token, and the whole family dies. Whoever was using it is cut off within one access token lifetime. Store refresh tokens hashed, for the same reason as Chapter 66's API keys.

**Revocation flows the tracking platform needs, and how each is served:**

```
merchant uninstalls ShopPlug      revoke the grant -> its refresh token families die;
                                  access tokens expire within 10 minutes
user's password reset             bump the user's token version -> immediate everywhere
leaked access tokens (67.1)       short TTL bounds the damage; jti denylist if urgent
compromised signing key           remove the kid from JWKS -> every token it signed fails
```

### 67.5.8 Where tokens live, and binding them to the client

**A bearer token works for whoever holds it,** like cash. Two complementary defences: keep it where attackers cannot reach, and make it useless to anyone except its owner.

**In browsers, the safest pattern is not to give the SPA a token at all.** A **backend for frontend (BFF)** runs the OAuth flow server side as a confidential client, keeps tokens in its own session store, and gives the browser only an HttpOnly session cookie (Chapter 66). The browser calls the BFF, the BFF attaches the access token.

| Storage | XSS can steal it | CSRF risk | Verdict |
|---|---|---|---|
| `localStorage` | **Yes** | No | Avoid for long-lived tokens |
| JavaScript memory | Yes, while the page is open | No | Acceptable for short-lived tokens |
| **HttpOnly cookie via a BFF** | **No** | Mitigated by SameSite | **Recommended** |

**On mobile,** tokens live in the platform keystore (Keychain, Android Keystore), and the authorization request goes through the system browser rather than an embedded web view, so the app never sees the user's password. Google blocked OAuth sign-in through embedded web views for this reason.

**Sender-constrained tokens** make a stolen token useless:

```
mTLS-bound (RFC 8705)   the token contains a hash of the client's certificate;
                        the API checks the presenting TLS client certificate matches.
                        Natural for service-to-service and B2B partners.

DPoP (RFC 9449)         the client holds a key pair; each request carries a fresh
                        signed proof (method, URL, time, nonce) and the token is
                        bound to the public key. Works for SPAs and mobile apps.
```

**With either, Section 67.1's leaked logs would have yielded 9,400 tokens that nobody else could use,** because each required a private key that never left the plugin's servers.

## 67.6 Architecture Diagram

```mermaid
graph TB
    U[Merchant's browser] -->|1. redirect: /authorize<br/>code_challenge, state| AS[Authorization server<br/>login + MFA + consent<br/>EXACT redirect match]
    AS -->|2. code, state<br/>single use, 60 s| U
    U -->|3. code| C[ShopPlug backend<br/>confidential client<br/>BFF: tokens never in browser]
    C -->|4. code + code_verifier<br/>+ client auth| AS
    AS -->|5. access JWT 10 min<br/>+ refresh token rotated| C
    AS --> RT[(Refresh token store<br/>hashed, families,<br/>reuse detection)]
    AS --> JW[JWKS endpoint<br/>public keys by kid]

    C -->|6. Bearer access token| GW[API gateway]
    GW -->|verify: pinned ES256,<br/>iss, aud, exp, typ| JW
    GW --> DL[(Redis: jti denylist,<br/>user token versions)]
    GW -->|verified identity<br/>token stripped| API[Shipment service<br/>scope check + OBJECT check<br/>Chapter 66]
```

```
  MERCHANT BROWSER          SHOPPLUG BACKEND (client)        AUTHORIZATION SERVER
       |                          |                                 |
       |  1. /authorize?code_challenge=..&state=..  --------------->| login + MFA + consent
       |<------------------------------ 2. 302 callback?code=..&state=..
       |  3. code ------------------->|                             |
       |                              |  4. POST /token code +      |
       |                              |     code_verifier + client  |
       |                              |     auth  ----------------->|
       |                              |<-- 5. access JWT (10 min)   |
       |                              |       + refresh (rotating)  |
       |                              |                             +-- JWKS (public keys, kid)
       |                              |                             +-- refresh store (hashed,
       |                              |                                  families, reuse detect)
       |                              |  6. Authorization: Bearer <JWT>
       |                              v
       |                         API GATEWAY
       |                           verify locally: alg PINNED, kid -> cached JWKS,
       |                           iss, aud, exp/nbf, typ = at+jwt
       |                           denylist / token version in Redis (if needed)
       |                              |
       |                              v
       |                         SHIPMENT SERVICE: scope check, then OBJECT check

  Token never in a browser URL.  Code useless without the verifier.
  Access tokens short; refresh tokens rotate; revocation happens at refresh.
```

## 67.7 Request Flow

```mermaid
sequenceDiagram
    participant B as Browser
    participant C as ShopPlug backend
    participant A as Authorization server
    participant G as Gateway
    participant S as Shipment service

    B->>C: "Connect to Tracking"
    C->>C: generate verifier, challenge, state
    C-->>B: 302 to /authorize (challenge, state)
    B->>A: GET /authorize
    A->>B: login, MFA, consent screen
    B->>A: approve
    A-->>B: 302 to exact redirect_uri ?code&state
    B->>C: callback with code, state
    C->>C: state matches session?
    C->>A: POST /token (code, verifier, client auth)
    A->>A: hash(verifier) == challenge? code unused?
    A-->>C: access JWT (10 min), refresh token

    C->>G: GET /api/shipments (Bearer JWT)
    G->>G: alg pinned, kid from cached JWKS, iss, aud, exp
    G->>S: verified identity, scopes
    S->>S: scope ok, shipment owned by caller?
    S-->>C: 200

    Note over C,A: 10 minutes later
    C->>A: POST /token grant_type=refresh_token (rt1)
    A->>A: rt1 unused: mark used, issue rt2
    A-->>C: new access JWT + rt2

    Note over A: attacker replays stolen rt1
    A->>A: rt1 already used: REVOKE FAMILY
    A-->>C: next refresh with rt2 fails, user re-consents
```

1. **The client creates the PKCE verifier and state before anything leaves it,** so neither a stolen code nor a forged callback is useful.
2. **The code returns only to the exact registered URI,** and becomes a token only over the back channel with the verifier.
3. **The gateway verifies locally,** with the algorithm pinned and every claim checked, and calls nobody on the hot path.
4. **The service applies scopes and then object-level authorization,** because a valid token is not permission for every object.
5. **Access tokens expire in minutes; refresh tokens rotate,** and a reused refresh token kills its whole family.

## 67.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Client registration | Records redirect URIs, client type | Prefix or wildcard matching | Exact string match; HTTPS only |
| Authorization endpoint | Login and consent | Code delivered to the wrong place | Exact redirect, state, PKCE required |
| Token endpoint | Exchanges codes and refresh tokens | Code replay; secret leakage | Single-use codes; `private_key_jwt` or mTLS client auth |
| Signing keys | Sign tokens | One long-lived key, never rotated | KMS or HSM held; `kid`; scheduled rotation |
| JWKS endpoint | Publishes public keys | Unknown `kid` floods refetches | Cached, rate-limited refetch |
| Verifier | Checks tokens | Trusts `alg` from the header | Pinned algorithm; full claim checklist |
| Access token | Authorizes API calls | Long-lived, leaked, unrevocable | 5 to 15 minutes; sender-constrained |
| Refresh token | Renews access | Stolen and silently reused | Rotation, reuse detection, hashed storage |
| Revocation state | Kills tokens early | Absent | `jti` denylist or token version in Redis |
| Token payload | Carries claims | Personal data exposed | Identifiers only; JWE or opaque if confidential |
| Browser storage | Holds tokens | `localStorage` read by XSS | BFF with HttpOnly cookie |

## 67.9 Production Example

**Netflix's edge authentication** is a published example of Section 67.5.7's phantom token idea at very large scale. Netflix's tech blog describes moving token processing to the edge gateway, which validates the many kinds of external tokens and cookies devices present, then forwards a uniform internal identity structure they call a Passport to services behind it. Internal services no longer parse external tokens at all, which removed a large amount of duplicated and inconsistent security code.

**GitHub Apps** use short-lived installation access tokens that expire after one hour, minted on demand by an app that authenticates with a signed JWT from its private key. This is client credentials in spirit with the Section 67.5.2 advice applied: no long-lived shared secret, and every access token short. GitHub's fine-grained personal access tokens add per-repository scoping and mandatory expiry.

**Google's OAuth platform** blocked sign-in through embedded web views and deprecated the out-of-band copy and paste flow, both to ensure users enter credentials only in a real browser where the URL is visible, which is Section 67.5.8's mobile guidance enforced at a platform level.

**Auth0 and Okta** both document refresh token rotation with automatic reuse detection as described in Section 67.5.7, and the IETF's OAuth 2.0 Security Best Current Practice (RFC 9700) recommends sender-constrained or rotating refresh tokens for public clients.

**The 2015 disclosure of critical vulnerabilities in JSON Web Token libraries**, published by Auth0, documented both the `alg: none` and the RSA to HMAC confusion attacks across several popular libraries. It is why every modern JWT library requires the caller to specify accepted algorithms.

## 67.10 Advantages

- **Users never give their password to third parties,** and each application's access is scoped and individually revocable.
- **PKCE makes the code flow safe for apps that cannot hold a secret,** including SPAs and mobile apps.
- **Signed JWTs are verified locally,** so resource servers scale without a shared session store on the hot path.
- **Asymmetric signing** lets many services verify while only one can issue.
- **OIDC standardises login and discovery,** so integrations configure themselves from an issuer URL.
- **Short access tokens with rotating refresh tokens** bound the damage of a leak and make theft detectable.
- **Sender-constrained tokens** make a stolen token worthless.

## 67.11 Limitations

- **A self-contained token cannot be revoked without reintroducing state.**
- **The specification family is large,** and implementing only RFC 6749 leaves known holes.
- **Bearer tokens work for whoever holds them** unless sender-constrained.
- **JWT payloads are visible** to everyone who handles the token.
- **Tokens grow with claims** and travel on every request.
- **The authorization server is critical infrastructure:** its outage stops logins and refreshes.
- **Key management is real work:** rotation, distribution, and compromise response.
- **Consent screens are only as good as users' attention,** and over-broad scopes get approved anyway.

## 67.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| OAuth2 delegation | No shared passwords; per-app revocation | Protocol and infrastructure complexity | Third parties hold user passwords |
| PKCE | Stolen codes are useless | A few lines of client code | Code interception attacks work |
| JWT access tokens | Local verification, no lookup | Revocation needs extra state | A lookup or introspection per request |
| Opaque tokens + introspection | Immediate revocation; private payload | Auth server on the request path (cached) | Leaked tokens live until expiry |
| Asymmetric signing | Verifiers cannot forge | Larger tokens; key distribution | Every verifier is a forger |
| Short access token TTL | Leaks expire quickly | More refresh traffic | Leaked tokens valid for weeks |
| Refresh rotation | Theft detected on reuse | Stateful refresh store; race handling | A stolen refresh token works silently |
| BFF for browsers | Tokens never reach JavaScript | A server component to run | XSS steals tokens |
| Sender-constrained tokens | Stolen tokens are useless | Key management in clients | Any holder can use any token |

The trade at the centre: **stateless verification buys scale by giving up the ability to change your mind.** Every production design buys some of that ability back, with short lifetimes as the baseline and a small amount of state (refresh checks, a denylist, or introspection at the edge) where revocation has to be fast.

## 67.13 Common Mistakes

- **Collecting user passwords for third-party access,** the problem OAuth was created to end.
- **Prefix or wildcard redirect URI matching.**
- **No `state`, or no PKCE,** particularly in mobile and single-page apps.
- **The implicit flow** in new applications.
- **Tokens in URLs,** where they reach logs, history, and `Referer` headers.
- **Access tokens valid for days or weeks.**
- **Letting the token header choose the algorithm,** enabling `alg: none` and HMAC confusion.
- **HS256 with a secret shared across many services.**
- **Skipping `aud` or `iss` checks,** so a token for one API works at another.
- **Using the ID token as an API access token,** or the access token as proof of login.
- **Personal data in JWT payloads.**
- **Refresh tokens that never rotate,** stored in plaintext.
- **Long-lived tokens in `localStorage`.**
- **No plan for signing key compromise or rotation.**
- **Treating a valid token with the right scope as permission for every object.**

## 67.14 Interview Questions

1. Walk through the authorization code flow with PKCE. What does each parameter defend against?
2. Why were the implicit and password grants removed in OAuth 2.1?
3. What is the difference between an ID token and an access token?
4. How would you revoke a JWT? What does each option cost?
5. HS256 or RS256 or ES256 for tokens verified by forty services? Why?
6. Explain the algorithm confusion attack and how to prevent it.
7. How does refresh token rotation detect theft?
8. Where should a single-page app keep its tokens?
9. What are sender-constrained tokens, and when would you use DPoP versus mTLS binding?
10. How do you rotate signing keys without invalidating live tokens?
11. Design machine to machine authentication between internal services using OAuth.
12. What must a resource server check before trusting a JWT?

## 67.15 Production Best Practices

- **Use authorization code with PKCE for every user-facing client,** including confidential ones.
- **Match redirect URIs exactly,** and require HTTPS.
- **Never put tokens in URLs.**
- **Use asymmetric signing (ES256 or RS256),** with keys in a KMS or HSM and `kid`-based rotation.
- **Pin accepted algorithms in the verifier** and check `iss`, `aud`, `exp`, `nbf`, and `typ` on every token.
- **Keep access tokens to 5 to 15 minutes;** rotate refresh tokens with reuse detection.
- **Store refresh tokens hashed,** and revoke grants when users disconnect apps.
- **Keep a revocation mechanism for emergencies:** a `jti` denylist or per-user token version.
- **Put identifiers, not personal data, in token payloads.**
- **Use a BFF for browser apps;** system browser and platform keystore for mobile.
- **Sender-constrain tokens** for partners and high-value APIs.
- **Use OIDC for login,** validating `aud` and `nonce` on ID tokens.
- **Authenticate confidential clients with `private_key_jwt` or mTLS** rather than shared secrets.
- **Validate at the edge and forward a verified identity inward,** stripping the external token.
- **Follow the OAuth 2.0 Security Best Current Practice (RFC 9700),** not RFC 6749 alone.

## 67.16 Summary

OAuth2 is a delegation protocol: it lets a user grant an application limited, revocable access to their data on another service without handing over their password. Section 67.1's plugins collected merchant passwords, so a single vendor breach exposed nine thousand accounts with full access, and no merchant could cut off one plugin without breaking every other. OAuth replaces the password with a per-application grant that has scopes, an expiry, and an off switch.

**The authorization code flow with PKCE is the default for any application acting on a user's behalf,** and its parameters each defeat a specific attack. Exact redirect URI matching stops the code being delivered to an attacker's host, which Section 67.1's prefix matching allowed. The `state` parameter stops forged callbacks. PKCE makes an intercepted code useless, because redeeming it requires a verifier that never left the client, which is what makes the flow safe for mobile apps and single-page apps that cannot keep a secret. The code is exchanged for tokens over a back channel, so tokens never appear in browser URLs. Client credentials covers services acting as themselves, the device flow covers devices without browsers, and the implicit and password grants are removed in OAuth 2.1 because both exposed what the protocol exists to protect. OpenID Connect adds an ID token that tells the client who logged in, which the access token was never meant to do.

**A JWT is a signed set of claims that any holder can read and any verifier with the key can check without calling anyone.** That local verification is why JWTs scale, and the verifier must do it properly: pin the algorithm rather than trusting the header, which defeats both `alg: none` and the RSA to HMAC confusion that let Section 67.1's attacker mint tokens from a public key; and check issuer, audience, expiry, and token type before reading anything else. Asymmetric signing means forty services can verify while only the authorization server can sign. Payloads are encoded, not encrypted, so they carry identifiers and never personal data.

**The price of stateless verification is that a JWT cannot be revoked without adding state back.** The baseline answer is short access tokens, five to fifteen minutes, paired with refresh tokens that are checked on every use, rotated each time, and revoked as a family if one is ever replayed. A `jti` denylist or per-user token version handles emergencies, and opaque tokens with introspection suit cases where revocation must always be immediate. Finally, keep tokens where attackers cannot reach them, behind a backend for frontend in browsers and in the platform keystore on mobile, and bind them to the client with DPoP or mTLS, so that the next leaked log file contains tokens nobody else can use.

## 67.17 Quick Revision Notes

- **OAuth2 = delegated authorization. OIDC = authentication on top. JWT = a token format.**
- **Roles:** resource owner, client, authorization server, resource server.
- **Default grant: authorization code + PKCE.** Client credentials for machines. Device flow for TVs and CLIs.
- **Removed in OAuth 2.1:** implicit (token in URL), password grant (client sees password).
- **Exact redirect URI match. `state` against CSRF. PKCE against code theft.**
- **ID token: aud = client, "who logged in". Access token: aud = API, "what may be done".** Never swap them.
- **JWT = header.payload.signature, base64url. Readable by anyone. Identifiers, not PII.**
- **Pin the algorithm. Never trust `alg` from the header** (`none`, HMAC confusion).
- **Check iss, aud, exp, nbf, typ** before reading claims.
- **ES256/RS256 for many verifiers;** HS256 makes every verifier a forger.
- **Rotate keys via `kid` and JWKS:** publish, then sign, then retire after max token lifetime.
- **Access token 5 to 15 min. Refresh token rotated, reuse kills the family, stored hashed.**
- **Revocation:** short TTL, `jti` denylist, token version, or opaque + introspection.
- **Browsers: BFF + HttpOnly cookie,** not `localStorage`.
- **Sender-constrained: DPoP (RFC 9449) or mTLS-bound (RFC 8705).**
- **Scopes are coarse.** Object-level authorization (Chapter 66) still applies.

## 67.18 Mini Quiz

1. An attacker intercepts an authorization code from a mobile app using PKCE. Why can they not use it?
2. Why can a JWT not be revoked, and what is the standard mitigation?
3. A service is configured with an RSA public key and accepts an HS256 token. What has gone wrong?
4. Why is HS256 a poor choice when forty services verify tokens?
5. What does refresh token reuse detection achieve, and what does it cost the legitimate user?
6. Why should an API reject an ID token presented as a bearer token?
7. A JWT payload contains a user's email address. What is the problem?

**Answers**

1. Because exchanging a code for tokens requires the code verifier, and the verifier never left the app. At the start of the flow the app generated a random verifier, sent only its SHA-256 hash (the code challenge) to the authorization server, and kept the verifier in memory. The token endpoint hashes whatever verifier is presented and compares it to the stored challenge. An attacker who intercepted the code, for example through a malicious app registered for the same custom URL scheme, has the code but not the verifier, and cannot derive the verifier from the challenge because the hash is one-way. This is exactly why PKCE makes the code flow safe for public clients that have no client secret to authenticate with.

2. Because a resource server verifies a JWT using only its signature and its claims, without asking anyone whether it is still valid. That is the property that makes it scale, and it is also why nothing that happens after issuance, such as a logout, a password reset, or a leak, is visible to the verifier. The standard mitigation is to make access tokens short lived, typically five to fifteen minutes, so that a leaked token has a small window, and to pair them with refresh tokens that are checked against server-side state every time they are used, which is where real revocation happens. For immediate revocation in emergencies, add a small amount of state back: a Redis denylist of token IDs that expires entries at each token's expiry time, or a per-user token version that the verifier compares against.

3. The verifier allowed the token to choose the algorithm. When the header said HS256, the library treated the configured key material as an HMAC secret, and that key material was the RSA public key, which is published at the JWKS endpoint for anyone to download. An attacker can therefore compute a valid HMAC over any payload they like using the public key bytes, and the service accepts it as genuine. The fix is for the verifier to decide the algorithm from its own configuration, bound to the key, and to reject any token whose header disagrees. Modern libraries require the accepted algorithms to be specified for this reason.

4. Because HMAC uses the same secret to sign and to verify, so every service that can verify a token can also create one. Distributing that secret to forty services means forty deployments, configuration stores, and memory images where it can leak, and a leak from any one lets an attacker mint tokens for any user with any scopes, across all forty. With an asymmetric algorithm such as ES256 or RS256, the private key stays with the authorization server, ideally inside a KMS or HSM, and the services receive only public keys, which cannot be used to sign. A compromised service then exposes nothing that allows forgery.

5. It makes refresh token theft detectable and self-limiting. Every refresh returns a new refresh token and marks the old one used. If an attacker steals a refresh token and uses it, either the attacker or the legitimate client will eventually present a token that has already been used, and the server cannot tell which party is legitimate, so it revokes every token descended from the original grant. The attacker loses access within one access token lifetime. The cost to the legitimate user is that they must log in again, and a client with a race condition, such as two tabs refreshing simultaneously, can trigger a false positive, which is why implementations serialise refreshes per token and sometimes allow a very short grace period.

6. Because the ID token's audience is the client application, not the API, and it was issued for a different purpose: telling the client who logged in. A correctly implemented API checks that the audience claim contains its own identifier and that the token type is an access token, and rejects anything else. Accepting ID tokens means any token minted for any client of the same issuer becomes a credential for your API, regardless of what scopes or consent were involved, which breaks the delegation model entirely. The two token types are deliberately separate so that each is valid only where it was meant to be used.

7. Anyone who handles the token can read it. A JWT is signed so that it cannot be modified, but the header and payload are only base64url encoded, which anyone can decode without a key. Tokens pass through browsers, mobile devices, proxies, gateways, log pipelines, error trackers, and support tickets, and every one of those places now holds the user's email address. That is a privacy exposure and in many jurisdictions a compliance issue. Tokens should carry stable identifiers such as a subject ID, and services that need the email should look it up. If confidential claims are truly required in the token, JWE encryption or an opaque reference token are the alternatives.

## 67.19 Hands-on Exercise

**Part 1: run an authorization server.** Stand up Spring Authorization Server or Keycloak with one confidential client and one public client. Complete the authorization code flow with PKCE by hand with `curl` and a browser, inspecting every redirect.

**Part 2: break redirect matching.** Configure prefix matching, construct a malicious redirect URI, and capture a code. Switch to exact matching and confirm the attack fails at the authorization endpoint.

**Part 3: steal a code without PKCE.** Intercept a code for a public client with PKCE disabled and redeem it. Enable PKCE and confirm redemption fails without the verifier.

**Part 4: build a resource server.** Implement Section 67.5.6's configuration. Write tests that reject expired tokens, tokens for the wrong audience, tokens from a different issuer, ID tokens, and tokens with `alg: none` or HS256.

**Part 5: forge a token.** Write a deliberately naive verifier that reads `alg` from the header. Forge an HS256 token using the published RSA public key and watch it pass. Then pin the algorithm.

**Part 6: implement revocation.** Add a `jti` denylist in Redis with per-entry TTL equal to the token's remaining life. Measure the latency it adds per request.

**Part 7: refresh rotation.** Implement Section 67.5.7's refresh logic. Replay an old refresh token and confirm the whole family is revoked. Then fire two concurrent refreshes and confirm the row lock serialises them.

**Part 8: rotate keys.** Add a second key to the JWKS, switch signing to it, and confirm tokens signed by both keys verify until the old key is removed.

## 67.20 Further Reading

- RFC 6749, The OAuth 2.0 Authorization Framework, and RFC 6750, Bearer Token Usage.
- RFC 7636, Proof Key for Code Exchange (PKCE).
- RFC 9700, OAuth 2.0 Security Best Current Practice, and the OAuth 2.1 draft.
- RFC 7519 (JWT), RFC 7515 (JWS), RFC 7517 (JWK), RFC 8725 (JWT Best Current Practices), and RFC 9068 (JWT profile for access tokens).
- RFC 7662 (Token Introspection), RFC 7009 (Token Revocation), RFC 8693 (Token Exchange), RFC 8628 (Device Authorization Grant).
- RFC 9449 (DPoP) and RFC 8705 (mutual TLS client authentication and certificate-bound tokens).
- OpenID Connect Core 1.0 and OpenID Connect Discovery 1.0.
- Netflix Technology Blog, "Edge Authentication and Token-Agnostic Identity Propagation".
- Auth0's 2015 post "Critical vulnerabilities in JSON Web Token libraries".
- Aaron Parecki, *OAuth 2.0 Simplified*.
- Spring Security reference documentation for OAuth2 Resource Server and Spring Authorization Server.
- Chapter 66 for authentication, sessions, and object-level authorization, Chapter 28 for validating tokens at the gateway and failing static on cached keys, Chapter 27 for service identity inside the mesh, and Chapter 68 for the TLS and key management underneath every token.

---

**Next chapter: Chapter 68, Transport Security and Encryption.** Every token in this chapter is a bearer secret that is only as safe as the channel carrying it. The next chapter builds that channel: the cryptographic primitives, the TLS 1.3 handshake, certificates and the trust chain behind them, mutual TLS between services, and how data stays encrypted once it is stored.
