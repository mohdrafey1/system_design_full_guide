# Chapter 68: Transport Security and Encryption

## 68.1 Problem Statement

At 02:14 on a Sunday, the TLS certificate on the tracking platform's public API expires.

**Every HTTPS handshake fails.** The public tracking API, the customer portal, the partner integrations from Chapter 67, and the mobile apps all stop at once. The certificate was renewed by hand once a year by an engineer who left eight months ago, and the expiry reminder went to his deactivated mailbox. **The outage lasts six hours and forty minutes,** most of it spent finding who had access to the certificate authority account.

Renewal does not end it. **The Android app pinned the old leaf certificate's public key,** so app versions released over the past two years reject the new certificate. **About 38 percent of mobile users stay broken for three days,** until an emergency release clears store review and enough users update.

The post-incident security review finds three more problems.

**Inside the VPC, services talk plain HTTP,** on the reasoning that the network is private. A compromised third-party log-shipping agent on a shared Kubernetes node captured traffic on that node for five weeks, including the bearer tokens from Chapter 67 and database passwords fetched from a configuration service at startup.

**Nightly PostgreSQL backups are encrypted** before upload to object storage, and **the encryption key is stored in a file in the same bucket,** so anyone who can read the backups can decrypt them.

**And the load balancer still accepts TLS 1.0 and CBC cipher suites,** which fails the PCI DSS audit the sales team needs for a payments customer.

**Encryption is the easy part. The failures are almost never in the mathematics: they are in keys, certificates, lifetimes, and the assumption that some network or some disk does not need it. Transport security is an operational discipline built on top of a small set of primitives, and every one of Section 68.1's failures was operational.**

## 68.2 Why This Problem Exists

**Every network is hostile, including your own.** Traffic crosses switches, hypervisors, shared nodes, sidecars, and cloud provider infrastructure. "Private network" describes routing, not trust. A single compromised process anywhere on the path sees everything that is not encrypted.

**Encryption alone is not enough; you must know who you are talking to.** Encrypting a connection to an attacker protects nothing. The hard part of TLS is not scrambling bytes, it is authenticating the other end, which requires certificates, which require a chain of trust, which requires operational care.

**Keys are data with a lifecycle.** They must be generated, stored, distributed, rotated, revoked, and destroyed, and each step is a place to fail. Encryption that stores the key beside the ciphertext is a lock with the key taped to it.

**Certificates expire on purpose,** because a stolen key with an unlimited certificate is unlimited impersonation. Expiry is a security feature that becomes an outage the moment renewal depends on a person remembering.

**And cryptographic protocols age.** TLS 1.0 and 1.1, RC4, CBC-mode suites with MAC-then-encrypt, SHA-1 signatures, and static RSA key exchange were all considered secure once. Configurations written five years ago silently accumulate known weaknesses unless someone revisits them.

## 68.3 Real World Analogy

Sending valuable documents by courier.

**Symmetric encryption is a lockbox with one key.** Fast, simple, strong. The problem is getting a copy of the key to the recipient without the courier copying it.

**Asymmetric encryption is a padlock you hand out open.** Anyone can snap your padlock shut on a box, and only you have the key to open it. You can mail the open padlock to anyone, which solves the key distribution problem, but padlocks are slow and heavy, so you use one to send the lockbox key once, then use the lockbox for everything else. **That is exactly what TLS does.**

**A certificate is an ID card for the padlock.** Anyone can make a padlock and claim it belongs to the bank. The certificate is a trusted authority's signed statement that this padlock belongs to `api.tracking.example.com`. **The certificate authority is the passport office,** and your browser trusts a short list of passport offices.

**Mutual TLS is both sides showing ID** before talking, which is how two services inside the system know each other.

**Envelope encryption is a bank's safe deposit system.** Each box has its own key (the data key). The box keys are kept in the bank's vault, locked with the vault's master key, which never leaves the vault. To open a box, the bank fetches its key from the vault. Steal a box and you have a locked box. Steal a box key and you have one box. **The master key never leaves the vault, which is what a KMS is.**

## 68.4 Simple Explanation

**Cryptography gives four guarantees, and each primitive provides specific ones:**

```
CONFIDENTIALITY   nobody else can read it            encryption
INTEGRITY         nobody changed it                  MAC, AEAD, signature
AUTHENTICITY      it came from who it claims         MAC (shared key), signature (public key)
NON-REPUDIATION   the sender cannot deny sending it  signature only
```

**The primitives, and what to use today:**

| Primitive | Purpose | Use | Avoid |
|---|---|---|---|
| Symmetric AEAD | Encrypt and authenticate bulk data | **AES-256-GCM**, ChaCha20-Poly1305 | AES-ECB, AES-CBC without a MAC |
| Key agreement | Two parties derive a shared secret | **ECDHE (X25519, P-256)**, hybrid post-quantum | Static RSA key transport |
| Signature | Prove who produced data | **Ed25519, ECDSA P-256**, RSA-PSS 3072 | RSA under 2048 bits, SHA-1 |
| Hash | Fingerprint, integrity | **SHA-256**, SHA-384, SHA-3 | MD5, SHA-1 |
| MAC | Integrity with a shared key | **HMAC-SHA256** | Home-made `hash(key + message)` |
| Password hash | Slow guessing (Chapter 66) | **Argon2id**, bcrypt | Any fast hash |
| Random | Keys, nonces, tokens | **`SecureRandom`**, OS CSPRNG | `java.util.Random`, timestamps |

**TLS combines them:**

```
1. ECDHE key agreement        -> a fresh shared secret per connection (forward secrecy)
2. Certificate + signature    -> proof the server holds the key for this hostname
3. AEAD with derived keys     -> every record encrypted and authenticated

HTTPS = HTTP inside TLS.  mTLS = TLS where the client ALSO presents a certificate.
```

**And for data at rest, the core rule:**

```
THE KEY MUST NOT LIVE WITH THE DATA.

Encrypt data with a DATA KEY. Encrypt the data key with a MASTER KEY held in a KMS.
Store the encrypted data key next to the data. The master key never leaves the KMS.
That is envelope encryption, and it is how every cloud storage service does it.
```

## 68.5 Technical Deep Dive

### 68.5.1 Symmetric encryption done correctly

**Use an AEAD mode.** Authenticated encryption with associated data encrypts the plaintext and produces a tag that detects any modification of the ciphertext, the nonce, or the associated data. Encryption without authentication lets an attacker flip bits in the ciphertext and flip the same bits in the plaintext, and CBC padding oracles turned that into full decryption in several famous attacks.

```java
public final class AesGcm {
    private static final int NONCE_BYTES = 12;     // 96-bit nonce: GCM's standard size
    private static final int TAG_BITS = 128;
    private static final SecureRandom RANDOM = new SecureRandom();

    // Output: nonce || ciphertext || tag. The nonce is not secret,
    // but it must NEVER repeat under the same key.
    public static byte[] encrypt(SecretKey key, byte[] plaintext, byte[] aad)
            throws GeneralSecurityException {
        byte[] nonce = new byte[NONCE_BYTES];
        RANDOM.nextBytes(nonce);
        Cipher cipher = Cipher.getInstance("AES/GCM/NoPadding");
        cipher.init(Cipher.ENCRYPT_MODE, key, new GCMParameterSpec(TAG_BITS, nonce));
        cipher.updateAAD(aad);                     // bound to context, e.g. "consignee:7c1e"
        byte[] ct = cipher.doFinal(plaintext);
        return ByteBuffer.allocate(NONCE_BYTES + ct.length).put(nonce).put(ct).array();
    }

    public static byte[] decrypt(SecretKey key, byte[] blob, byte[] aad)
            throws GeneralSecurityException {
        Cipher cipher = Cipher.getInstance("AES/GCM/NoPadding");
        cipher.init(Cipher.DECRYPT_MODE, key,
                new GCMParameterSpec(TAG_BITS, blob, 0, NONCE_BYTES));
        cipher.updateAAD(aad);
        // Throws AEADBadTagException if a single bit of nonce, ciphertext,
        // tag, or AAD differs. Tampering is detected, never silently decrypted.
        return cipher.doFinal(blob, NONCE_BYTES, blob.length - NONCE_BYTES);
    }
}
```

**Two rules that matter more than the algorithm choice:**

```
NONCE REUSE IS CATASTROPHIC IN GCM.
  Two messages under the same key and nonce leak the XOR of their plaintexts
  and let an attacker forge tags. Random 96-bit nonces are safe for roughly
  2^32 messages per key; beyond that, rotate the key or use a nonce-misuse
  resistant mode (AES-GCM-SIV).

ASSOCIATED DATA BINDS CIPHERTEXT TO ITS CONTEXT.
  Without AAD, an attacker with database write access can copy customer A's
  encrypted phone number into customer B's row, and it decrypts fine.
  With the row's ID as AAD, the swap fails authentication.
```

**Do not write cryptographic code from primitives unless you must.** Libraries such as Google Tink wrap these decisions (algorithm, nonce handling, key rotation, encoding) behind an interface that is hard to misuse. The snippet above is for understanding; Tink's `Aead` is what production code should call.

### 68.5.2 Key agreement and forward secrecy

**Symmetric encryption needs both sides to hold the same key, and they have never met.** Diffie-Hellman key agreement solves this: each side generates a private value, sends a public value, and combines its private value with the other's public value. Both arrive at the same shared secret, and an eavesdropper who saw both public values cannot compute it.

```
client: private a, public A = a*G         server: private b, public B = b*G
           sends A  ------------------------>
           <------------------------  sends B
client computes a*B = ab*G                server computes b*A = ab*G
                   both hold the same secret; the wire only carried A and B
```

**Ephemeral keys give forward secrecy.** In TLS 1.3, the client and server generate fresh key agreement pairs for every handshake (the E in ECDHE) and discard them afterwards. **If the server's long-term private key is stolen next year, recorded traffic from today still cannot be decrypted,** because the long-term key was only used to sign the handshake, never to derive the session key.

**TLS 1.2's RSA key exchange lacked this.** The client encrypted the session secret with the server's RSA public key, so anyone who recorded traffic and later obtained the private key could decrypt all of it. **TLS 1.3 removed RSA key exchange entirely** for this reason.

**The same "record now, decrypt later" threat drives post-quantum migration.** A large enough quantum computer would break ECDH, so traffic recorded today could be decrypted in future. Browsers and large providers including Chrome and Cloudflare have deployed **hybrid key agreement** that combines X25519 with ML-KEM (the NIST-standardised Kyber), secure if either component holds. For most teams this arrives through TLS library and load balancer upgrades rather than application code.

### 68.5.3 The TLS 1.3 handshake

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server

    C->>S: ClientHello: versions, cipher suites, key_share (X25519 public), SNI, ALPN
    Note over S: picks suite, generates its key share,<br/>derives handshake keys from ECDHE
    S->>C: ServerHello: chosen suite, key_share
    Note over C,S: everything below is ENCRYPTED
    S->>C: EncryptedExtensions (ALPN result: h2)
    S->>C: Certificate (chain for api.tracking.example.com)
    S->>C: CertificateVerify (signature over the handshake transcript)
    S->>C: Finished (MAC over the transcript)
    Note over C: validate chain, hostname, expiry;<br/>verify signature with the cert's public key
    C->>S: Finished
    C->>S: HTTP request (application data)
```

```
  CLIENT                                               SERVER
    | ClientHello                                        |
    |   supported versions, suites, key_share,           |
    |   SNI = api.tracking.example.com, ALPN = h2, http/1.1
    |--------------------------------------------------->|
    |                                    ServerHello     |  ECDHE complete:
    |                                    key_share       |  handshake keys derived
    |<---------------------------------------------------|
    |  { EncryptedExtensions }                           |  { } = encrypted
    |  { Certificate }          chain proving the name   |
    |  { CertificateVerify }    signature over transcript|  proves possession of
    |  { Finished }                                      |  the private key
    |<---------------------------------------------------|
    |  validate chain -> trusted root, hostname in SAN,  |
    |  not expired; verify CertificateVerify             |
    |  { Finished } { GET /api/shipments ... }           |
    |--------------------------------------------------->|
    ONE round trip before the first request (TLS 1.2 needed two)
```

**What each message proves:**

```
key_share          fresh ECDHE: confidentiality and forward secrecy
Certificate        a CA vouches that this public key belongs to this hostname
CertificateVerify  the server holds the matching PRIVATE key, right now
                   (signing the transcript stops replay of someone else's handshake)
Finished           neither side's view of the handshake was tampered with
```

**TLS 1.3 is faster and simpler than 1.2:**

| | TLS 1.2 | TLS 1.3 |
|---|---|---|
| Round trips before data | 2 | **1** (0 on resumption with 0-RTT) |
| Key exchange | RSA or (EC)DHE | **(EC)DHE only:** forward secrecy always |
| Cipher suites | Dozens, many weak | **Five defined; three common:** AES-128-GCM, AES-256-GCM, ChaCha20-Poly1305 |
| Certificate visible on the wire | Yes | **No,** encrypted after ServerHello |
| Removed | | RSA key exchange, CBC, RC4, SHA-1, compression, renegotiation |

**The latency matters.** On a mobile connection with 150 milliseconds of round trip time, dropping one round trip saves 150 milliseconds on every new connection, which is why Chapter 7's connection reuse and TLS 1.3 together matter so much for mobile clients.

**0-RTT resumption sends the first request with the resumption message,** saving another round trip, but that early data **can be replayed** by an attacker who captured it. Only accept 0-RTT for idempotent requests (Chapter 20): a `GET /tracking/{code}` is fine, a `POST /bookings` is not. Most load balancers and CDNs let you restrict 0-RTT to safe methods.

**SNI** tells the server which hostname the client wants before encryption starts, so one IP can serve many certificates. It is sent in clear text in the ClientHello, and **Encrypted Client Hello (ECH)** is the extension that hides it.

### 68.5.4 Certificates, chains, and the trust problem

**A certificate binds a public key to a name, signed by an issuer.**

```
Subject:          CN=api.tracking.example.com
Subject Alt Names: api.tracking.example.com, track.example.com   <- what is actually checked
Issuer:           Intermediate CA R11
Validity:         2026-11-02 to 2027-01-31
Public key:       EC P-256 ...
Extensions:       keyUsage=digitalSignature, extendedKeyUsage=serverAuth
Signature:        by the intermediate's private key
```

**Validation is a chain walk:**

```
  leaf: api.tracking.example.com     signed by -> intermediate
  intermediate CA                    signed by -> root
  root CA                            in the client's TRUST STORE (shipped with the OS/browser)

The client checks, for every link:
  signature valid with the issuer's public key
  within validity period
  constraints (CA flag, key usage, name constraints)
and for the leaf:
  the hostname matches a Subject Alternative Name
  revocation status, where the client checks it
```

**The server must send the intermediate,** because clients do not reliably fetch missing ones. A chain that works in a desktop browser (which may have cached the intermediate) and fails on Android and in Java clients is a classic misconfiguration.

**Revocation is the weakest part of the system.** CRLs are large lists clients rarely download; OCSP queries leak browsing activity to the CA and add latency, so browsers soft-fail when the responder is unreachable, which an attacker can arrange. OCSP stapling (the server attaches a recent signed OCSP response) helps. **The industry's real answer is short certificate lifetimes:** a certificate that expires in weeks needs no revocation to bound a key compromise. Let's Encrypt issues 90-day certificates and has moved away from OCSP towards short-lived certificates and CRLs, and the CA/Browser Forum has voted to phase the maximum lifetime of public TLS certificates down to 47 days by 2029.

**Short lifetimes make Section 68.1's manual renewal impossible,** which is the point. **Automate issuance and renewal with ACME:**

```yaml
# cert-manager on Kubernetes: renew 30 days before expiry, automatically,
# using the ACME protocol against Let's Encrypt.
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: api-tracking-tls
  namespace: edge
spec:
  secretName: api-tracking-tls
  dnsNames:
    - api.tracking.example.com
  privateKey:
    algorithm: ECDSA
    size: 256
    rotationPolicy: Always        # a fresh private key on every renewal
  renewBefore: 720h               # 30 days
  issuerRef:
    name: letsencrypt-prod
    kind: ClusterIssuer
```

**And monitor expiry independently of the renewal system:** an external probe that alerts when any served certificate has fewer than 14 days left catches the case where automation itself has silently broken.

**Certificate Transparency** requires publicly trusted CAs to log every certificate they issue to append-only public logs, and browsers reject certificates without proof of logging. Monitoring CT logs for your domains reveals certificates you did not request, which is how mis-issuance is caught.

**Certificate pinning,** Section 68.1's three-day outage, hard-codes which key a client will accept. It defends against a compromised or coerced CA, and it converts every key rotation into a client release. **If you pin at all, pin to a CA or intermediate key plus at least one backup key that is not yet in use, never to the leaf, and give the pin an expiry** so old app versions fail open to normal validation rather than failing closed:

```xml
<!-- Android network security config: pins with an expiration date. -->
<network-security-config>
  <domain-config>
    <domain includeSubdomains="true">api.tracking.example.com</domain>
    <pin-set expiration="2027-06-30">
      <pin digest="SHA-256">YLh1dUR9y6Kja30RrAn7JKnbQG/uEtLMkBgFF2Fuihg=</pin>  <!-- intermediate -->
      <pin digest="SHA-256">sRHdihwgkaib1P1gxX8HFszlD+7/gTfNvuAybgLPNis=</pin>  <!-- backup key -->
    </pin-set>
  </domain-config>
</network-security-config>
```

**For most applications, the better choice is not to pin,** and to rely on CT monitoring instead.

### 68.5.5 HTTPS in production

**Where TLS terminates is an architectural decision:**

| Pattern | Encrypted to | Pros | Cons |
|---|---|---|---|
| Terminate at CDN / LB, plain HTTP inside | The edge | Simple; edge does the CPU work | **Section 68.1's sniffable internal network** |
| **Terminate at edge, re-encrypt to services** | Every hop | Edge can inspect and route; nothing in clear | Two TLS sessions; internal certificates to manage |
| Passthrough (TCP) to the service | The service | End to end; edge never sees plaintext | Edge cannot route on HTTP or apply a WAF |
| Mesh mTLS inside (Chapter 27) | Every hop, with identity | Automatic, identity-aware | Mesh complexity |

**The modern default is to encrypt every hop,** with the edge terminating public TLS and the mesh or service providing TLS internally. Google's BeyondCorp work (Chapter 66) and zero-trust architecture generally rest on this: **network position grants nothing.**

**Spring Boot's SSL bundles** configure TLS for the embedded server from PEM files that cert-manager or a secrets agent rotates:

```yaml
spring:
  ssl:
    bundle:
      pem:
        server:
          reload-on-update: true                  # pick up renewed certificates without restart
          keystore:
            certificate: file:/etc/tls/tls.crt    # leaf + intermediate
            private-key: file:/etc/tls/tls.key
          options:
            enabled-protocols: TLSv1.3,TLSv1.2    # nothing older
server:
  port: 8443
  ssl:
    bundle: server
  http2:
    enabled: true                                 # negotiated via ALPN
```

**`reload-on-update` matters** because a certificate rotated on disk that the process never reloads is an expiry outage on a delay.

**Force HTTPS for browsers with HSTS:**

```http
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
```

**HSTS tells the browser never to connect over plain HTTP to this domain** for a year, which defeats SSL stripping, where an attacker on public Wi-Fi intercepts the initial `http://` request before the redirect. Submitting the domain to the browser preload list protects even the very first visit. Make sure every subdomain serves HTTPS before adding `includeSubDomains`, because the commitment is hard to reverse.

**A sane edge configuration in one place:**

```
protocols         TLS 1.3 and 1.2 only
TLS 1.2 suites    ECDHE with AES-GCM or ChaCha20-Poly1305 only (no CBC, no RSA kx)
certificates      ECDSA P-256, with an RSA certificate alongside only if old clients need it
OCSP stapling     on
HSTS              on, with preload once all subdomains are HTTPS
0-RTT             off, or restricted to safe methods
session tickets   rotated keys
```

### 68.5.6 Mutual TLS and workload identity

**In ordinary TLS only the server proves its identity.** In mTLS, the server sends a `CertificateRequest`, and the client presents its own certificate and signs the handshake transcript, so both ends are authenticated before a single byte of application data flows.

**Inside a microservice system, mTLS gives every service a cryptographic identity,** replacing "the request came from inside the network" with "the request came from the booking service". SPIFFE standardises that identity as a URI in the certificate's SAN:

```
spiffe://tracking.example.com/ns/prod/sa/booking-service
         |                    |
         trust domain         workload: namespace + service account
```

**The certificates (SVIDs) are short lived,** typically an hour or a day, issued and rotated automatically by the mesh control plane or SPIRE, so there are no long-lived service keys to leak or forget to renew. This is what Chapter 27's mesh does without application changes.

**Without a mesh, Spring Boot does it directly:**

```yaml
spring:
  ssl:
    bundle:
      pem:
        mtls:
          reload-on-update: true
          keystore:
            certificate: file:/var/run/secrets/svid/svid.pem
            private-key: file:/var/run/secrets/svid/svid_key.pem
          truststore:
            certificate: file:/var/run/secrets/svid/bundle.pem   # internal CA only
server:
  ssl:
    bundle: mtls
    client-auth: need                # handshake fails without a valid client certificate
```

```java
// Authentication is done by the handshake. AUTHORIZATION is still yours:
// a valid certificate proves WHO is calling, not that it may call THIS endpoint.
@Component
public class CallerIdentityFilter extends OncePerRequestFilter {
    private static final Set<String> ALLOWED = Set.of(
        "spiffe://tracking.example.com/ns/prod/sa/booking-service",
        "spiffe://tracking.example.com/ns/prod/sa/billing-service");

    @Override
    protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res,
                                    FilterChain chain) throws ServletException, IOException {
        X509Certificate[] certs =
            (X509Certificate[]) req.getAttribute("jakarta.servlet.request.X509Certificate");
        // SpiffeIds.fromSan: a small helper returning the spiffe:// URI SAN, or null.
        String spiffeId = certs == null ? null : SpiffeIds.fromSan(certs[0]);
        if (spiffeId == null || !ALLOWED.contains(spiffeId)) {
            res.sendError(HttpServletResponse.SC_FORBIDDEN);
            return;
        }
        chain.doFilter(req, res);
    }
}
```

**Two identities still travel together,** as Chapter 66 explained: mTLS proves which service is calling, and a token or signed assertion carries which user the call is for.

### 68.5.7 Encryption at rest: what each layer actually protects

**"Encrypted at rest" can mean three very different things,** and the threat model decides which you need:

| Layer | Encrypts | Protects against | Does NOT protect against |
|---|---|---|---|
| Disk / volume (EBS, LUKS) | Blocks on the device | Stolen disks, decommissioned hardware | Anyone with database or OS access |
| Database / storage service (TDE, S3 SSE) | Files the engine writes | Stolen files, snapshots copied elsewhere | Anyone who can run a query |
| **Application / field level** | Specific values before they reach the DB | **DB admins, SQL injection, leaked backups and replicas** | A compromised application with key access |

**Disk and storage encryption are close to free and should always be on,** but notice the right-hand column: they are transparent to anyone authorised at the layer above, so they do nothing against Section 68.1's backup leak or Chapter 66's SQL injection. **Field-level encryption is what protects the most sensitive columns** (consignee phone numbers, identity documents, bank details) from people and systems that can read the database.

**The cost of field-level encryption is that the database can no longer see the value.** You cannot index, search, or sort ciphertext. Two common workarounds:

```
BLIND INDEX       store HMAC(index_key, normalise(phone)) in a separate column.
                  Exact-match lookup works; the HMAC reveals nothing without the key.
                  Equal values produce equal HMACs, so frequency is visible.

DETERMINISTIC     same plaintext -> same ciphertext (e.g. AES-SIV).
ENCRYPTION        Equality queries work directly. Same frequency leak; never use
                  for low-cardinality values like status or country.
```

### 68.5.8 KMS and envelope encryption

**Section 68.1's backup key sat next to the backups.** Envelope encryption fixes that structurally:

```mermaid
graph LR
    subgraph KMS[KMS / HSM: master key NEVER leaves]
        KEK[Key encryption key<br/>alias/tracking-pii]
    end
    APP[Application] -->|1. GenerateDataKey| KEK
    KEK -->|2. plaintext DEK + encrypted DEK| APP
    APP -->|3. AES-GCM with plaintext DEK,<br/>then discard it| CT[Ciphertext]
    CT --> STORE[(Store: ciphertext<br/>+ ENCRYPTED DEK)]
    APP -.->|to read: Decrypt encrypted DEK<br/>IAM-checked, audited| KEK
```

```
  ENCRYPT                                    DECRYPT
  1. ask KMS: GenerateDataKey                1. read ciphertext + encrypted DEK
     <- plaintext DEK, encrypted DEK         2. ask KMS: Decrypt(encrypted DEK)
  2. encrypt data locally with DEK              (IAM checked, logged in the audit trail)
  3. wipe plaintext DEK from memory          3. decrypt data locally with DEK
  4. store ciphertext + encrypted DEK        4. wipe DEK

  The master key (KEK) never leaves the KMS. Bulk data never goes TO the KMS.
  Stealing the store yields ciphertext and keys that only the KMS can unwrap.
```

**Why two layers of keys instead of encrypting everything with the KMS key directly:** KMS calls are network round trips with request limits and per-request cost, and KMS APIs accept only small payloads. Envelope encryption sends 32 bytes to the KMS, not 40 gigabytes, and the bulk work happens locally at memory speed.

```java
@Service
public class EnvelopeEncryptor {
    private final KmsClient kms;
    private static final String KEK = "alias/tracking-pii";

    public EncryptedValue encrypt(byte[] plaintext, String customerId, String recordId)
            throws GeneralSecurityException {
        // Encryption context: non-secret, logged by KMS, and REQUIRED to decrypt.
        // A DEK generated for one customer cannot be unwrapped as another's.
        Map<String, String> context = Map.of("customer_id", customerId, "purpose", "consignee-pii");

        GenerateDataKeyResponse dk = kms.generateDataKey(GenerateDataKeyRequest.builder()
                .keyId(KEK)
                .keySpec(DataKeySpec.AES_256)
                .encryptionContext(context)
                .build());

        byte[] dekBytes = dk.plaintext().asByteArray();
        try {
            SecretKey dek = new SecretKeySpec(dekBytes, "AES");
            byte[] ct = AesGcm.encrypt(dek, plaintext, recordId.getBytes(StandardCharsets.UTF_8));
            return new EncryptedValue(ct, dk.ciphertextBlob().asByteArray(), context);
        } finally {
            Arrays.fill(dekBytes, (byte) 0);       // do not leave the key lying in the heap
        }
    }

    public byte[] decrypt(EncryptedValue v, String recordId) throws GeneralSecurityException {
        DecryptResponse r = kms.decrypt(DecryptRequest.builder()
                .ciphertextBlob(SdkBytes.fromByteArray(v.encryptedDek()))
                .encryptionContext(v.context())
                .build());
        byte[] dekBytes = r.plaintext().asByteArray();
        try {
            return AesGcm.decrypt(new SecretKeySpec(dekBytes, "AES"), v.ciphertext(),
                                  recordId.getBytes(StandardCharsets.UTF_8));
        } finally {
            Arrays.fill(dekBytes, (byte) 0);
        }
    }
}
```

**A KMS call per record is too many** for a high-volume table. Production systems cache DEKs for a bounded time and number of uses (the AWS Encryption SDK's data key caching does this), or use one DEK per customer or per backup file. S3's Bucket Keys apply the same idea inside the storage service, deriving per-object keys from a bucket-level key to reduce KMS calls substantially.

**What envelope encryption makes possible:**

```
ROTATION         rotating the KEK in KMS does not require re-encrypting data:
                 KMS keeps old key versions to unwrap old DEKs, and new DEKs
                 use the new version. Rotate DEKs by re-encrypting gradually.

ACCESS CONTROL   who can call Decrypt on which key is an IAM policy, separate
                 from who can read the database or the bucket. Two keys to the
                 kingdom instead of one.

AUDIT            every Decrypt is logged. A support engineer reading 40,000
                 consignee records in an hour is visible.

CRYPTO-SHREDDING one DEK per customer; delete the DEK and every copy of that
                 customer's data, in every backup and replica, is unreadable.
                 The practical way to honour erasure requests across backups.

BLAST RADIUS     backups encrypted under a KEK in a SEPARATE account, so
                 compromising production does not also yield backup access.
```

**Secrets are the same problem in a different shape.** Database passwords fetched in clear over the network (Section 68.1) and stored in environment variables are keys living with the data. A secrets manager such as HashiCorp Vault or a cloud secrets service, fetched over TLS with the workload's identity, is the baseline; **dynamic credentials** (Vault generating a unique, short-lived database user per instance) are better, because there is no long-lived password to steal at all.

## 68.6 Architecture Diagram

```mermaid
graph TB
    C[Clients] -->|TLS 1.3 / 1.2 only<br/>HSTS preload<br/>ECDSA cert, auto-renewed| E[Edge / LB<br/>terminates public TLS]
    ACME[cert-manager / ACME<br/>renew at 30 days left] -.-> E
    MON[External expiry probe<br/>alert at 14 days] -.-> E
    CT[CT log monitor<br/>unexpected certs] -.-> E

    E -->|re-encrypted| GW[Gateway]
    GW -->|mTLS<br/>SPIFFE identity| S1[Booking service]
    S1 -->|mTLS| S2[Shipment service]
    CA[Mesh CA / SPIRE<br/>SVIDs rotated hourly] -.-> S1
    CA -.-> S2

    S2 -->|TLS| DB[(PostgreSQL<br/>volume encryption<br/>+ field-level encryption)]
    S2 -->|GenerateDataKey / Decrypt| KMS[KMS<br/>KEK never leaves<br/>every Decrypt audited]
    S2 -->|workload identity| V[Secrets manager<br/>dynamic DB credentials]
    DB --> BK[(Backups<br/>encrypted under a KEK<br/>in a SEPARATE account)]
```

```
  clients
    |  TLS 1.3/1.2 only, HSTS, ECDSA cert
    v
  EDGE / LB ----- cert-manager (ACME): renews 30 days before expiry, automatically
    |             external probe: alert at 14 days left (catches broken automation)
    |             CT monitor: alert on certificates you did not request
    |  re-encrypted (no plaintext hop, ever)
    v
  GATEWAY
    |  mTLS: both sides present certificates
    v
  BOOKING SVC  --mTLS-->  SHIPMENT SVC        identities: spiffe://tracking.example.com/...
       ^                       ^              SVIDs rotated hourly by mesh CA / SPIRE
       |                       |
       +---- mesh CA ----------+
                               |
              +----------------+-----------------+
              | TLS                              | GenerateDataKey / Decrypt
              v                                  v
        POSTGRESQL                             KMS: KEK never leaves; every Decrypt audited
          volume encryption (stolen disks)
          FIELD-level encryption (DB admins, SQLi, leaked backups)
              |
              v
        BACKUPS: encrypted, KEK in a SEPARATE account
        (the key never lives with the data)
```

## 68.7 Request Flow

```mermaid
sequenceDiagram
    participant M as Mobile app
    participant E as Edge
    participant B as Booking service
    participant S as Shipment service
    participant K as KMS
    participant D as PostgreSQL

    M->>E: ClientHello (TLS 1.3, X25519 key share, SNI)
    E-->>M: ServerHello, {Certificate, CertificateVerify, Finished}
    M->>M: chain to trusted root, SAN matches, not expired
    M->>E: {Finished} {POST /bookings, Bearer token}
    E->>B: re-encrypted TLS
    B->>S: mTLS: B presents spiffe://.../booking-service
    S->>S: client cert valid? identity allowed for this endpoint?
    S->>K: GenerateDataKey (context: customer_id)
    K-->>S: plaintext DEK + encrypted DEK
    S->>S: AES-GCM encrypt consignee phone (AAD = record ID), wipe DEK
    S->>D: INSERT ciphertext + encrypted DEK (over TLS)
    D-->>S: ok
    S-->>B: 201
    B-->>E: 201
    E-->>M: 201

    Note over S,K: later, a support read of the record
    S->>D: SELECT ciphertext, encrypted DEK
    S->>K: Decrypt(encrypted DEK, context)
    K-->>S: DEK (IAM checked, logged)
    S->>S: decrypt, wipe DEK
```

1. **One round trip establishes a forward-secret, authenticated channel** with TLS 1.3.
2. **The client validates the chain, hostname, and expiry** before sending the token.
3. **Every internal hop is encrypted,** and mTLS gives the receiving service a verified caller identity to authorise.
4. **Sensitive fields are encrypted in the application** with a data key from the KMS, bound to the record by AAD.
5. **Reading them requires a KMS call** that is separately authorised and audited, so database access alone is not enough.

## 68.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Public certificate | Proves the edge's identity | Expires; renewal was manual | ACME automation, external expiry probe |
| Chain configuration | Lets clients reach a root | Missing intermediate | Serve full chain; test with multiple clients |
| Protocol and suites | Defines the cryptography | TLS 1.0, CBC, RSA key exchange | TLS 1.3 and 1.2 with AEAD and ECDHE only |
| Client pinning | Restricts accepted keys | Leaf pinned, rotation breaks apps | Do not pin, or pin CA plus backup with expiry |
| HSTS | Forces HTTPS | Absent; SSL stripping on first request | HSTS with preload |
| 0-RTT | Saves a round trip | Replayed non-idempotent request | Off, or safe methods only |
| Internal transport | Service to service | Plain HTTP inside the VPC | mTLS everywhere, usually via mesh |
| Workload identity | Who a service is | Long-lived shared service keys | SPIFFE SVIDs, short-lived, auto-rotated |
| Field encryption | Protects sensitive columns | Key stored with data | Envelope encryption via KMS |
| KMS key | Wraps data keys | Over-broad Decrypt permission | Narrow IAM, encryption context, audit alerts |
| Backups | Recovery copies | Key in the same bucket or account | KEK in a separate account |
| Secrets | Credentials for dependencies | Static passwords in env vars | Secrets manager, dynamic credentials |

## 68.9 Production Example

**Let's Encrypt** made free, automated certificates normal, and its ACME protocol (now RFC 8555) is what cert-manager and most load balancers use. It is also a cautionary tale about trust stores: when its older cross-signed root, DST Root CA X3, expired in September 2021, devices with outdated trust stores that had not received the newer ISRG Root X1 began failing connections, which is Section 68.5.4's chain walk ending somewhere the client no longer trusts.

**Expired certificates are a recurring cause of large outages.** Microsoft Teams was unavailable for hours in February 2020 because an authentication certificate expired, and in December 2018 an expired certificate in Ericsson software disrupted mobile data for millions of O2 and SoftBank customers. Neither failure involved any cryptographic weakness, which is Section 68.1's lesson exactly.

**Cloudflare** has published extensively on running TLS at the edge, including Keyless SSL, which lets a customer keep its private key on its own servers while Cloudflare terminates TLS (the edge sends the signing operation back to the key holder), and its early, large-scale deployment of TLS 1.3 and hybrid post-quantum key agreement.

**Google's ALTS whitepaper** describes Application Layer Transport Security, which mutually authenticates and encrypts RPCs between services inside Google's production network using service identities rather than hostnames or IP addresses. It is a published, large-scale example of Section 68.5.6's principle that internal traffic is authenticated and encrypted by default.

**Netflix open sourced Lemur,** a certificate management tool built to track, issue, and rotate certificates across a large estate, created because manual tracking of thousands of certificates was not sustainable.

**AWS KMS and Google Cloud KMS** both document envelope encryption as their recommended pattern, and the storage services on each platform implement Section 68.5.8 internally for server-side encryption.

## 68.10 Advantages

- **TLS 1.3 gives confidentiality, integrity, and server authentication in one round trip,** with forward secrecy always on.
- **Certificates and automated renewal** make identity verifiable without prior contact.
- **mTLS gives every service a cryptographic identity,** so network position grants nothing.
- **AEAD encryption detects tampering,** and AAD binds ciphertext to its context.
- **Envelope encryption keeps master keys inside the KMS,** separates data access from key access, and makes every decryption auditable.
- **Crypto-shredding** makes deletion across backups achievable.
- **Short-lived certificates and credentials** reduce the value of anything stolen.

## 68.11 Limitations

- **Certificates expire,** and automation can fail silently.
- **Revocation does not work reliably** for publicly trusted certificates; short lifetimes are the real mitigation.
- **TLS adds CPU and a round trip,** noticeable on high-latency mobile links and very high connection rates.
- **Terminating TLS at the edge** means the edge sees plaintext, so it must be trusted.
- **Field-level encryption blocks database search and indexing** on those columns.
- **KMS adds latency, cost, and a dependency** to every decryption that is not cached.
- **Encryption at rest does nothing against an attacker with application-level access,** which is where most breaches happen.
- **Cryptography ages,** and configurations need periodic review.

## 68.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| TLS on every hop | No sniffable traffic anywhere | Certificates and CPU internally | One compromised node reads everything |
| TLS 1.3 only | Simplest, fastest, strongest | Very old clients cannot connect | Weak suites remain negotiable |
| 0-RTT | One fewer round trip on resumption | Replay risk | Slower resumed connections |
| Short certificate lifetimes | Compromise bounded without revocation | Must be automated | Stolen keys valid for a year |
| Certificate pinning | Resists CA compromise | Rotation breaks clients | Rely on CT monitoring and the CA system |
| mTLS via mesh | Identity and encryption with no code | Mesh complexity (Chapter 27) | Hand-built TLS per service, or none |
| Field-level encryption | Protects against DB-level access | No search; key management | DB admins and SQLi see sensitive data |
| Envelope encryption | Master key never leaves KMS | KMS calls; DEK caching design | Keys stored near data |
| DEK caching | Fewer KMS calls | Keys in memory longer | KMS latency and cost per record |
| Separate backup account | Backups survive production compromise | Cross-account operations | One breach takes backups too |

The trade at the centre: **encryption itself is cheap; key management is where the cost and the risk live.** Every decision in this chapter is about where keys are, who can use them, how long they live, and what happens when one expires or leaks.

## 68.13 Common Mistakes

- **Manual certificate renewal** owned by a person, with no independent expiry monitoring.
- **Missing intermediate certificates** in the served chain.
- **Pinning the leaf certificate** in mobile apps.
- **Plain HTTP inside the VPC** because the network is private.
- **TLS 1.0, 1.1, CBC suites, or RSA key exchange** still enabled.
- **Accepting 0-RTT for non-idempotent requests.**
- **Disabling certificate validation** in internal clients "temporarily".
- **ECB mode, unauthenticated CBC, home-made cryptography,** or GCM nonces reused after a counter resets.
- **Encryption keys stored beside the data,** in the same bucket, database, or repository.
- **Assuming disk encryption protects against database access.**
- **Long-lived database passwords in environment variables,** and no plan for key rotation or compromise.
- **Processes that never reload rotated certificates.**

## 68.14 Interview Questions

1. Walk through the TLS 1.3 handshake. What does each message prove?
2. What is forward secrecy, and why did TLS 1.3 remove RSA key exchange?
3. How does a client decide to trust a server's certificate?
4. Why does certificate revocation work poorly, and what is the industry doing instead?
5. Should a mobile app pin certificates? If so, how?
6. Where should TLS terminate in a microservice architecture?
7. What does mTLS add, and what does it not do?
8. What is the risk of 0-RTT, and how do you contain it?
9. Disk encryption, database encryption, field-level encryption: what does each protect against?
10. Explain envelope encryption and why it is used instead of encrypting directly with the KMS key.
11. How would you make a customer's data unrecoverable across all backups?
12. Why is nonce reuse catastrophic in AES-GCM?

## 68.15 Production Best Practices

- **Encrypt every hop,** public and internal. Network position grants nothing.
- **Allow TLS 1.3 and 1.2 only,** with ECDHE and AEAD suites; review configuration yearly.
- **Automate certificate renewal with ACME,** and monitor expiry independently, alerting at 14 days.
- **Serve the full chain** and test with Java, Android, iOS, and browser clients.
- **Enable HSTS with preload** once every subdomain serves HTTPS.
- **Avoid pinning** (or pin a CA plus a backup key, with an expiry), and monitor Certificate Transparency logs.
- **Use mTLS with short-lived workload identities** between services, usually via a mesh.
- **Authorise on the verified identity,** not just on a successful handshake.
- **Restrict 0-RTT to idempotent requests,** or disable it.
- **Use AEAD (AES-GCM, ChaCha20-Poly1305) through a misuse-resistant library** such as Tink.
- **Use envelope encryption with a KMS,** never store keys beside data, and bind ciphertext to its record with AAD or encryption context.
- **Encrypt the most sensitive fields at the application layer;** keep disk and storage encryption on everywhere.
- **Encrypt backups under keys in a separate account.**
- **Replace static secrets with a secrets manager and dynamic credentials.**
- **Reload certificates and secrets without restarts.**

## 68.16 Summary

Every failure in Section 68.1 was operational. The certificate expired because renewal depended on one person; the mobile apps broke for three days because they pinned a key that had to change; internal traffic was readable because a private network was mistaken for a trusted one; backups were exposed because the key was stored beside them; and an audit failed because a five-year-old configuration still offered protocols the industry had abandoned. None of it involved breaking any cryptography.

**The primitives are few and well understood.** Symmetric AEAD encryption such as AES-GCM protects bulk data and detects tampering, provided nonces never repeat under a key and associated data binds each ciphertext to its context. Ephemeral elliptic curve Diffie-Hellman lets two parties who have never met derive a shared secret over a public network, and because the keys are discarded after each session, a server key stolen later cannot decrypt traffic recorded earlier. Signatures prove who produced data. TLS 1.3 combines these into a one round trip handshake: key shares establish the secret, the certificate and CertificateVerify prove the server holds the key for the requested name, and Finished confirms the handshake was not tampered with. TLS 1.3 removed RSA key exchange, CBC, and every other option that had become a liability, and its 0-RTT resumption must be limited to idempotent requests because early data can be replayed.

**Trust comes from certificates, and certificates are an operational system.** A client walks the chain from the server's leaf through the intermediate to a root in its trust store, checking signatures, validity, and that the hostname appears in the Subject Alternative Names. Revocation barely works for public certificates, so the industry's answer is short lifetimes, which only function with automated ACME renewal and independent expiry monitoring. Pinning trades protection against a rogue CA for an outage at every rotation, and most applications should not do it. Inside the system, mutual TLS with short-lived SPIFFE identities, usually issued by a mesh, gives every service a cryptographic identity, so a request is trusted because of who sent it rather than where it came from, and services still authorise on that identity.

**At rest, the rule is that the key never lives with the data.** Disk and storage encryption protect against stolen hardware and copied files, and nothing else; field-level encryption in the application protects sensitive columns from database administrators, SQL injection, and leaked backups. Envelope encryption makes this practical: data is encrypted locally with a data key, the data key is wrapped by a master key that never leaves the KMS, and every unwrap is authorised and audited separately from access to the data itself. That separation enables key rotation without re-encryption, cross-account protection for backups, and crypto-shredding, where deleting one customer's data key makes their data unreadable in every copy that exists. Secrets follow the same principle, moving from static passwords in configuration to dynamic, short-lived credentials fetched with the workload's own identity.

## 68.17 Quick Revision Notes

- **Four guarantees:** confidentiality (encryption), integrity (MAC/AEAD), authenticity (MAC or signature), non-repudiation (signature only).
- **Use:** AES-256-GCM or ChaCha20-Poly1305, X25519/P-256 ECDHE, Ed25519/ECDSA, SHA-256, HMAC-SHA256, `SecureRandom`.
- **Never reuse a GCM nonce under the same key.** Use AAD to bind ciphertext to context.
- **Forward secrecy = ephemeral key exchange.** TLS 1.3 removed RSA key exchange.
- **TLS 1.3: one round trip.** key_share, Certificate, CertificateVerify, Finished. Certificate encrypted.
- **0-RTT can be replayed:** idempotent requests only.
- **Validation:** chain to a trusted root, signatures, validity, **hostname in SAN**. Serve the intermediate.
- **Revocation is weak; short lifetimes are the answer.** Public cert lifetimes heading to 47 days.
- **Automate with ACME. Monitor expiry independently.**
- **Do not pin the leaf.** Pin CA plus backup with an expiry, or do not pin.
- **HSTS with preload** defeats SSL stripping.
- **Encrypt every hop. mTLS + SPIFFE IDs + short-lived SVIDs** for services. Still authorise.
- **At rest:** disk (stolen hardware), TDE/SSE (copied files), **field-level (DB access, SQLi, backups)**.
- **Envelope encryption:** DEK encrypts data, KEK in KMS wraps DEK, store encrypted DEK with data.
- **Crypto-shredding:** per-customer DEK, delete it to erase everywhere.
- **Backups:** KEK in a separate account. **The key never lives with the data.**

## 68.18 Mini Quiz

1. An attacker records encrypted traffic today and steals the server's private key next year. Can they decrypt it under TLS 1.3? Under TLS 1.2 with RSA key exchange?
2. Why does a client check the CertificateVerify message and not just the certificate?
3. Why does revocation work poorly, and why do short certificate lifetimes help?
4. The database volume is encrypted. Does that protect consignee phone numbers from a SQL injection?
5. Why use envelope encryption instead of sending every record to the KMS?
6. What does mTLS prove, and what must the receiving service still do?
7. Why is 0-RTT data dangerous for `POST /bookings`?

**Answers**

1. Under TLS 1.3, no. Every TLS 1.3 handshake uses ephemeral Diffie-Hellman: both sides generate fresh key pairs, derive the session keys, and discard the private values. The server's long-term private key is used only to sign the handshake transcript, proving identity, and never participates in deriving the session secret, so stealing it later reveals nothing about past sessions. Under TLS 1.2 with RSA key exchange, yes: the client encrypted the premaster secret with the server's RSA public key, so the recorded handshake contains that secret encrypted under a key the attacker now holds, and every recorded session can be decrypted. This is exactly why TLS 1.3 removed RSA key exchange.

2. Because a certificate is public. Anyone can download the tracking platform's certificate and send it in a handshake, so presenting a certificate proves nothing about who you are. CertificateVerify is a signature over the handshake transcript made with the private key matching the certificate's public key, and the transcript includes fresh random values and key shares from this specific connection. Only the holder of the private key can produce it, and it cannot be replayed from another connection. The certificate says which key belongs to the name; CertificateVerify proves the server holds that key now.

3. Clients rarely check revocation reliably. Certificate revocation lists are large and infrequently downloaded, and OCSP requires a live query to the certificate authority, which adds latency, leaks which sites a user visits, and is usually treated as soft-fail, meaning that if the responder cannot be reached the certificate is accepted. An attacker who can intercept traffic can often block the OCSP request as well. Short lifetimes sidestep the whole problem: if a certificate is valid for only weeks, a stolen key is usable only until expiry, with no client needing to check anything. That is why public lifetimes are shrinking, and why shrinking lifetimes make automated renewal mandatory.

4. No. Volume encryption protects data on the physical or virtual disk from someone who obtains the disk, a snapshot, or the underlying storage outside the database. The database engine decrypts transparently as it reads blocks, so any query that the database executes, including one injected by an attacker through the application, returns plaintext. Protecting the phone numbers from SQL injection, database administrators, or a leaked logical backup requires field-level encryption in the application, where the database only ever stores ciphertext and decryption requires a separately authorised call to the KMS.

5. Because the KMS is a remote, rate-limited, metered service designed to protect small keys, not to process bulk data. Sending every record would add a network round trip to every read and write, hit request quotas at scale, cost money per call, and run into the small maximum payload size that KMS encryption APIs accept. Envelope encryption sends only a 32-byte data key to the KMS to be wrapped or unwrapped, and does the bulk encryption locally at memory speed. It also preserves the important property: the master key never leaves the KMS, so stealing the stored data and stored wrapped keys yields nothing usable without permission to call the KMS.

6. It proves that the client holds the private key for a certificate issued by a CA the server trusts, so the server knows the caller's identity, for example that it is the booking service in production. It does not decide whether that identity may call this particular endpoint or act on this particular data. The receiving service must still authorise: check that the SPIFFE ID is one permitted for this operation, and apply object-level authorization using the end user's identity carried alongside, as Chapter 66 describes. A successful handshake is authentication, and treating it as authorization means any compromised service with a valid certificate can call anything.

7. Because 0-RTT data is sent before the handshake completes, using keys from a previous session, and the server has no fresh value from this connection to prove it is not a copy. An attacker who captured the early data can resend it to the server, possibly many times, and each copy may be processed. For a read such as fetching a tracking status, replay is harmless. For a booking creation it could create duplicate bookings or charges. The safe approach is to accept 0-RTT only for idempotent methods, or to require an idempotency key (Chapter 20) on any state-changing request, and most edge platforms let you restrict early data accordingly.

## 68.19 Hands-on Exercise

**Part 1: watch a handshake.** Run `openssl s_client -connect api.example.com:443 -tls1_3 -servername api.example.com` against a public site and identify the negotiated suite, the key exchange group, and the certificate chain. Capture the same handshake in Wireshark and confirm the certificate is not visible on the wire.

**Part 2: break the chain.** Configure a local server with only the leaf certificate. Connect with `curl`, a Java client, and a browser, and note which succeed and why. Add the intermediate and repeat.

**Part 3: automate renewal.** Install cert-manager in a local Kubernetes cluster with a self-signed or staging ACME issuer, issue a certificate with a short lifetime, and watch it renew. Confirm Spring Boot's `reload-on-update` picks it up without a restart.

**Part 4: build an expiry monitor.** Write a small Java job that connects to a list of hosts, reads the leaf certificate's `notAfter`, and alerts below 14 days. Point it at a deliberately short-lived certificate.

**Part 5: mutual TLS.** Create a small internal CA, issue certificates with SPIFFE IDs in the SAN for two services, configure `client-auth: need`, and implement Section 68.5.6's identity filter. Confirm a third service with a valid certificate but an unlisted identity is rejected.

**Part 6: misuse GCM.** Encrypt two messages with the same key and nonce, XOR the ciphertexts, and recover the XOR of the plaintexts. Then add AAD to Section 68.5.1's code and show that swapping a ciphertext between two records fails decryption.

**Part 7: envelope encryption.** Use LocalStack or a real KMS to implement Section 68.5.8. Encrypt a consignee table, then delete one customer's DEK and confirm their records are unrecoverable while others remain readable.

**Part 8: audit a configuration.** Scan your edge with `testssl.sh` or SSL Labs. Remove TLS 1.0, 1.1, and CBC suites, enable HSTS, and rescan.

## 68.20 Further Reading

- RFC 8446, The Transport Layer Security (TLS) Protocol Version 1.3.
- RFC 5280 (X.509 certificate and CRL profile), RFC 6962 (Certificate Transparency), RFC 8555 (ACME), RFC 6797 (HSTS).
- Ivan Ristić, *Bulletproof TLS and PKI*.
- Jean-Philippe Aumasson, *Serious Cryptography*, for the primitives without the mathematics overload.
- Ferguson, Schneier and Kohno, *Cryptography Engineering*.
- NIST SP 800-57 (key management) and SP 800-38D (GCM mode).
- Mozilla's Server Side TLS guidelines and configuration generator.
- The SPIFFE specification and SPIRE documentation.
- Google Cloud's Application Layer Transport Security (ALTS) whitepaper.
- Cloudflare's blog posts on Keyless SSL, TLS 1.3, and post-quantum key agreement.
- AWS KMS documentation on envelope encryption and encryption context; the AWS Encryption SDK's data key caching.
- Google Tink documentation.
- Netflix's Lemur project.
- Chapter 27 for mesh-provided mTLS, Chapter 28 for TLS termination at the gateway, Chapter 66 for password hashing and workload versus user identity, Chapter 67 for the tokens that ride inside TLS, Chapter 20 for idempotency and 0-RTT, and Chapter 72 for how TLS fits into HTTP/2 and HTTP/3.

---

**Next chapter: Chapter 69, REST.** With identity and transport secured, the next chapters turn to the shape of the conversation itself: what REST actually constrains, how resources and verbs map onto a real API like the public tracking API, and the versioning, pagination, and error design decisions that decide whether clients can live with it for years.
