# Chapter 128: Apple AirTags

## 128.1 Problem Statement

The tracking platform loses 6% of its 40,000 reusable roll cages every year, at about $310 each. Cellular GPS trackers would cost $35 per cage plus a monthly fee, so the team builds something cheaper: a $4 Bluetooth beacon on every cage, and an update to the driver app on 9,000 handheld scanners. **When a driver's handheld hears a beacon, it uploads the beacon's ID and the handheld's own GPS position.** A crowd of devices that already exist becomes the tracking network.

It works. Cages are found. Then it goes wrong in four ways.

**The beacon broadcasts a fixed identifier, `CAGE-00412`, forever.** A competitor places $20 Bluetooth scanners near three depot gates and, within a month, maps which customers receive cages, how many, and on which days. A stable radio identifier is a tracking beacon for anyone who listens, not only for its owner.

**The server stores `(beacon_id, lat, lon, handheld_id, timestamp)` for every sighting.** Four months in, the table has 310 million rows. Because the app scans whenever the handheld is on, including off shift, **the table is a continuous location history of 9,000 drivers**, including where each one sleeps. The drivers' union files a complaint, and the data protection officer asks why the company holds it at all.

**A dispatcher uses the internal lookup tool to follow an ex-partner,** having stuck a spare beacon under her car. Every handheld that drives past reports her location to him.

**And the beacons die in seven weeks.** Advertising ten times a second on a coin cell does not last.

**Apple's Find My network solves the same problem at a vastly larger scale,** using hundreds of millions of Apple devices, by Apple's own description, as finders. Its design answers each failure above: the identifier rotates so passive listeners cannot follow an item, **every location report is encrypted on the finder's device to a key only the owner holds, so the server stores locations it cannot read and cannot attribute**, the finders remain anonymous, and the system has had to add explicit defences against exactly the stalking the dispatcher committed. This chapter designs that system.

## 128.2 Why This Problem Exists

**The item has no connectivity of its own.** A coin-cell tag has no GPS and no cellular radio, because either would drain the battery in days. It can only make itself heard over a short-range radio and hope something nearby with a connection passes the message on.

**The devices that pass the message on belong to strangers.** Each finder reveals its own location every time it reports an item's location, because the report is "the item is near me, and I am here". A naive design gives the operator every finder's movements, which is Section 128.1's second failure multiplied by a billion.

**Any stable identifier on the radio is a tracking handle.** Bluetooth advertisements are public: anyone with a receiver can hear them. If the advertisement says the same thing every day, anyone can follow the item, and therefore the person carrying it.

**A server that can see locations is a target.** Whoever holds a database of where every item and every finder has been will be breached, subpoenaed, or misused by an insider. The only data that cannot leak is data the server never had.

**And the privacy that protects owners also protects stalkers.** If no one but the owner can learn where an item is, then a tag planted on a victim tells only the stalker where the victim is. The system has to be private for owners and finders and detectable for people being tracked against their will, and those goals pull in opposite directions.

## 128.3 Real World Analogy

A lost dog wears a collar tag. Instead of a name and phone number, the tag shows a code that changes every few minutes, and only the owner knows the rule that generates the codes.

**Anyone who finds the dog** writes where they saw it on a card, seals the card in an envelope that can only be opened with the owner's key, writes the current code on the outside, and drops it in a public post box. They do not sign it.

**The post office** files envelopes by the code written on them. It cannot open them, does not know whose dog any code belongs to, and does not know who posted them.

**The owner** works out which codes the tag would have shown over the past week, asks the post office for envelopes with those codes, and opens them at home.

**A neighbour watching the street** sees a dog with code 7F3A this morning and 2C91 this afternoon, and cannot tell whether it is the same dog.

**And the problem with this arrangement:** if someone hides such a tag in your coat, nobody can tell you it is there, unless the tags are also built to make themselves noticed when they travel with someone who is not their owner. That is the anti-stalking half of the design.

## 128.4 Simple Explanation

**The tag broadcasts a public key that changes regularly. Passing devices encrypt their own location to that key and upload it, filed under a hash of the key. Only the owner can derive the keys, look up the reports, and decrypt them.**

```
ACCESSORY (the tag)      broadcasts P_i, a public key that rotates
                         knows how to derive P_i, never holds the private key

FINDER (any nearby       hears P_i, encrypts "I am at lat/lon" to P_i,
  Apple device)          uploads { hash(P_i), timestamp, ciphertext }
                         anonymously

SERVER                   stores ciphertext filed under hash(P_i)
                         cannot decrypt; does not know which item; does not
                         know which finder

OWNER                    derives P_i for each recent period, asks for
                         hash(P_i), decrypts with the private key d_i
```

**What each party learns:**

| Party | Learns | Does not learn |
|---|---|---|
| Passive listener | A key that changes regularly | Whether two keys are the same item |
| Finder | A key was nearby | Whose item it is, or anything about it |
| Server | Some opaque reports under some hashes | Locations, which item, which finder |
| Owner | Where the item was seen, and when | Who found it |

**And the design point that Section 128.1 missed in every case:** privacy is not a policy applied to data after it arrives. **It is the decision not to receive the data in readable form at all.** The finder encrypts before upload, so there is no plaintext for a breach, an insider, or a dispatcher to read.

## 128.5 Technical Deep Dive

### 128.5.1 Requirements

**Functional requirements** (Chapter 5):

- Owners see the most recent location of an item, with time and accuracy.
- Finders participate automatically, with no action or awareness required.
- Precise directional finding when the owner is nearby.
- Play a sound on the item.
- Lost mode: the item, when tapped with a phone, shows a message and contact route chosen by the owner.
- Share an item with family members.
- Alert people when an unknown tag appears to be travelling with them, and let them find and disable it.

**Non-functional requirements** (Chapter 6):

| Property | Target | Why |
|---|---|---|
| Location confidentiality | **Server cannot decrypt any report** | The server is the honeypot |
| Unlinkability | Observers cannot link broadcasts over time | Stable IDs enable tracking |
| Finder anonymity | Server cannot identify who reported | Finders did not opt into being tracked |
| Tag battery life | **About a year on a coin cell** | Apple states over a year for AirTag |
| Finder cost | Negligible battery and data | Finders get nothing in return |
| Freshness | Minutes in populated areas | Useful for finding things |
| Retention | Short: days, not months | Less to leak, less to subpoena |
| Abuse resistance | Detectable unwanted tracking; spam resistance | Safety, integrity |

### 128.5.2 Back of the envelope

Assumptions, stated so they can be challenged (Chapters 75 to 79):

```
Finder devices with the feature on          800 M
Items in "offline finding" mode at a time   150 M (tags plus offline devices)

TAG BATTERY (Chapter 78's thinking, applied to microamps)
  CR2032 capacity                           about 220 mAh
  One year                                  8,760 hours
  Average current budget                    220 / 8,760 = about 25 microamps
  GPS receiver while acquiring              tens of milliamps   -> impossible
  Cellular modem                            far more            -> impossible
  BLE advertisement about every 2 seconds:
    a few milliamps for a few milliseconds
    per event, averaged                     on the order of 10 microamps -> fits
  -> the tag can ONLY advertise. All intelligence lives elsewhere.

UPLOADS
  Reports per item per day (busy areas high, rural near zero)
    average                                 40
  150 M x 40                                6 B reports per day
  Average                                   about 70 K reports/s
  Peak (evening commute, cities)            about 200 K reports/s

STORAGE (Chapter 77)
  Per report: hash 32 B + timestamp 4 B + ephemeral key 57 B
    + ciphertext 10 B + tag 16 B + overhead  about 150 B
  6 B x 150 B                               900 GB per day
  Retained 7 days                           6.3 TB, about 19 TB with 3 replicas
  -> small. Storage is not the hard part.

OWNER LOOKUPS
  Rotation every 15 minutes                 96 keys per item per day
  Full 7-day lookup                         672 hashes per item
  30 M item lookups per day                 about 20 B hash lookups per day
  Incremental (only periods since the last fetch) cuts this by most of it.
```

**The numbers say this is not a big-data problem.** A few terabytes of opaque blobs and a few hundred thousand writes per second fit on a modest key-value cluster. **The hard parts are cryptographic and behavioural:** making reports unreadable and unlinkable, keeping the finders anonymous, resisting abuse of an anonymous upload endpoint, and detecting stalkers without undoing the privacy.

### 128.5.3 APIs

Two endpoints carry the system. Both handle only opaque data.

```http
POST /v1/reports                 finders upload, anonymously, in batches
POST /v1/reports/fetch           owners fetch reports for a list of key hashes
```

```json
// Finder upload: no user identity in body or headers.
// Device attestation proves "a genuine device" without saying which.
POST /v1/reports
X-Device-Attestation: <anonymous attestation token>
{ "reports": [
    { "keyHash":   "q3Zx...base64 SHA-256 of the advertised key...",
      "seenAt":    1764835200,
      "ephemeral": "BLeh...57-byte uncompressed P-224 point...",
      "payload":   "...10 bytes of AES-GCM ciphertext...",
      "tag":       "...16-byte GCM authentication tag..." } ] }

// Owner fetch: authenticated, because only the owner should be able to ask.
POST /v1/reports/fetch
Authorization: Bearer <owner session>
{ "keyHashes": ["q3Zx...", "Hn0p...", "..."], "since": 1764748800 }

-> { "results": [ { "keyHash": "q3Zx...", "reports": [ {...}, {...} ] } ] }
```

**Notice the asymmetry.** Uploads must be anonymous to protect finders, so they cannot be authenticated by account. Fetches are authenticated, which means the server can link a set of key hashes to the account asking for them, even though it still cannot decrypt anything. That is a deliberate trade, discussed in Section 128.12.

### 128.5.4 Data model

```sql
-- The only server-side data on the hot path: opaque reports, short-lived.
-- A wide-column store suits it: one partition per key hash, rows by time,
-- and expiry handled by the store itself (Cassandra syntax, Chapter 46).
CREATE TABLE reports (
    key_hash    blob,
    seen_at     timestamp,
    report_id   timeuuid,
    ephemeral   blob,          -- finder's one-time public key
    payload     blob,          -- encrypted lat, lon, accuracy, status
    gcm_tag     blob,
    PRIMARY KEY ((key_hash), seen_at, report_id)
) WITH CLUSTERING ORDER BY (seen_at DESC)
  AND default_time_to_live = 604800;     -- 7 days, then gone

-- Note what is NOT here: no finder ID, no account, no item ID, no IP,
-- and no plaintext location. Nothing in this table can be joined to a person.
```

**Owner-side secrets live only on the owner's devices.** The master private key and the ratchet secret are synchronised between the owner's own devices through an end-to-end encrypted keychain, which Apple's security documentation describes for Find My. The server never holds them.

**One linkage does exist outside the report store:** the pairing between an item's serial number and the owner's account, needed for ownership, sharing, and safety. Apple has stated publicly that an AirTag's serial number is paired with an Apple ID, which is what lets law enforcement identify the owner of a tag used for stalking. That record contains no locations.

### 128.5.5 High level design

```
TAG                       advertises P_i over BLE about every 2 s
  |                       rotates P_i every ~15 min (longer when separated)
  v
FINDER DEVICE             hears P_i; adds own GPS fix; encrypts to P_i;
  |                       batches; uploads anonymously when convenient
  v
UPLOAD EDGE               verifies anonymous device attestation; rate limits;
  |                       validates sizes; does NOT log identity or IP
  v
REPORT STORE              key_hash -> reports, 7-day TTL, sharded by hash
  ^
  |
OWNER DEVICE              derives P_i for recent periods; hashes; batch fetch;
                          decrypts with d_i; shows best recent location

SAFETY PATH (separate):   every phone watches for unknown tags travelling
                          with it; alerts locally; tags beep when long
                          separated from their owner
```

**The server's role is reduced to a dumb, short-lived, opaque mailbox.** All the intelligence, key derivation, encryption, decryption, choosing which report to show, and stalking detection, lives on devices. That is not a cost-saving decision. It is what makes the privacy claims true, because a server that does nothing interesting with the data has nothing interesting to leak.

### 128.5.6 Deep dive 1: Rotating keys

**The obvious design is a fresh random key pair per period**, but then the tag would need to share every future private key with the owner in advance, or the owner would need to store a year of keys. Apple's published scheme instead derives every period's key from two secrets established at pairing.

As Apple's Platform Security guide describes it:

```
At pairing, the owner's device creates:
  a P-224 elliptic curve key pair   {d, P}       d = private, P = d x G
  a 256-bit secret                   SK_0

For each period i:
  SK_i         = KDF(SK_(i-1), "update")          a one-way ratchet
  (u_i, v_i)   = KDF(SK_i, "diversify")           two scalars
  P_i          = u_i x P + v_i x G                the public key broadcast
  d_i          = u_i x d + v_i   (mod n)          the matching private key

Check: d_i x G = u_i x (d x G) + v_i x G = u_i x P + v_i x G = P_i
```

**Two properties fall out of this construction:**

- **The accessory can compute every `P_i` from `P` and `SK_i` alone.** It never needs the master private key `d`. A tag that is stolen and taken apart cannot decrypt anything.
- **Without `SK`, successive `P_i` look unrelated.** A listener cannot tell that two broadcasts came from the same item.

```java
// Illustrative implementation of the published structure, using Bouncy Castle
// (the JDK's built-in provider no longer supports P-224).
public final class RotatingKeys {

    private static final X9ECParameters CURVE = SECNamedCurves.getByName("secp224r1");
    private static final BigInteger N = CURVE.getN();

    /** SK_i = KDF(SK_(i-1), "update"). One-way: SK_i reveals nothing about SK_(i-1). */
    public static byte[] nextSecret(byte[] previous) throws GeneralSecurityException {
        return Kdf.x963(previous, "update".getBytes(StandardCharsets.US_ASCII), 32);
    }

    /** (u_i, v_i) = KDF(SK_i, "diversify"), mapped into [1, n-1]. */
    private static BigInteger[] diversify(byte[] sk) throws GeneralSecurityException {
        byte[] uv = Kdf.x963(sk, "diversify".getBytes(StandardCharsets.US_ASCII), 72);
        BigInteger nMinusOne = N.subtract(BigInteger.ONE);
        BigInteger u = new BigInteger(1, Arrays.copyOfRange(uv, 0, 36)).mod(nMinusOne).add(BigInteger.ONE);
        BigInteger v = new BigInteger(1, Arrays.copyOfRange(uv, 36, 72)).mod(nMinusOne).add(BigInteger.ONE);
        return new BigInteger[] {u, v};
    }

    /** Accessory side: needs P and SK_i only. */
    public static ECPoint publicKeyAt(ECPoint masterPublic, byte[] sk) throws GeneralSecurityException {
        BigInteger[] uv = diversify(sk);
        return masterPublic.multiply(uv[0]).add(CURVE.getG().multiply(uv[1])).normalize();
    }

    /** Owner side: d_i = u_i * d + v_i (mod n). */
    public static BigInteger privateKeyAt(BigInteger masterPrivate, byte[] sk) throws GeneralSecurityException {
        BigInteger[] uv = diversify(sk);
        return uv[0].multiply(masterPrivate).add(uv[1]).mod(N);
    }
}

final class Kdf {
    /** ANSI X9.63 KDF with SHA-256: Hash(Z || counter || sharedInfo), concatenated. */
    static byte[] x963(byte[] z, byte[] sharedInfo, int length) throws GeneralSecurityException {
        MessageDigest sha = MessageDigest.getInstance("SHA-256");
        ByteArrayOutputStream out = new ByteArrayOutputStream();
        for (int counter = 1; out.size() < length; counter++) {
            sha.reset();
            sha.update(z);
            sha.update(ByteBuffer.allocate(4).putInt(counter).array());
            sha.update(sharedInfo);
            out.writeBytes(sha.digest());
        }
        return Arrays.copyOf(out.toByteArray(), length);
    }
}
```

**Why P-224 and not a stronger curve?** Size. Apple's guide notes that P-224 keys are small enough to fit in a single Bluetooth advertisement. Independent researchers who reverse-engineered the protocol (the OpenHaystack project, PETS 2021) found the 28-byte key split between the Bluetooth device address and the manufacturer-specific data of a legacy advertisement. **The radio address is derived from the key, so it rotates with the key.** If it did not, the address itself would be the stable identifier, and rotating the key would protect nothing.

**How often to rotate is a safety decision, not only a privacy one.** Apple's guide states that the public key is replaced approximately every 15 minutes. Researchers have observed that an AirTag separated from its owner for an extended period switches to a much longer rotation, about once a day. The longer interval makes the tag easier to recognise as the same tag across hours, which is exactly what anti-stalking detection on other people's phones needs (Section 128.5.9). **Short rotation protects owners from being tracked; longer rotation protects victims from undetected tags.** The design picks different points depending on whether the owner is nearby.

### 128.5.7 Deep dive 2: The finder encrypts, the server files

When a finder hears an advertisement, it builds a report on the device and encrypts it so that only the holder of `d_i` can read it. The published Apple description says finders encrypt their location to the broadcast public key; the OpenHaystack research documented the concrete construction as ECIES: an ephemeral P-224 key, ECDH, an X9.63 key derivation, and AES-GCM.

```java
public final class FinderReporter {

    private static final X9ECParameters CURVE = SECNamedCurves.getByName("secp224r1");
    private final SecureRandom rng = new SecureRandom();

    /** Encrypt "I saw this key here" so only the owner of the key can read it. */
    public EncryptedReport encrypt(ECPoint advertisedKey, Location here) throws GeneralSecurityException {
        // 1. A one-time key pair for this report only.
        BigInteger e = BigIntegers.createRandomInRange(BigInteger.ONE,
                CURVE.getN().subtract(BigInteger.ONE), rng);
        ECPoint ephemeralPublic = CURVE.getG().multiply(e).normalize();

        // 2. ECDH: shared secret only the owner (holding d_i) can recompute.
        byte[] shared = advertisedKey.multiply(e).normalize().getAffineXCoord().getEncoded();
        byte[] ephemeralBytes = ephemeralPublic.getEncoded(false);       // 57 bytes

        // 3. Derive an AES key and IV from the secret and the ephemeral key.
        byte[] keyAndIv = Kdf.x963(shared, ephemeralBytes, 32);
        SecretKeySpec aesKey = new SecretKeySpec(keyAndIv, 0, 16, "AES");
        byte[] iv = Arrays.copyOfRange(keyAndIv, 16, 32);

        // 4. Encrypt lat, lon, accuracy, status. GCM authenticates it too.
        Cipher gcm = Cipher.getInstance("AES/GCM/NoPadding");
        gcm.init(Cipher.ENCRYPT_MODE, aesKey, new GCMParameterSpec(128, iv));
        byte[] sealed = gcm.doFinal(here.encode());                    // ciphertext + 16-byte tag

        // 5. File it under a hash of the key, not the key itself.
        byte[] keyHash = MessageDigest.getInstance("SHA-256")
                .digest(advertisedKey.getAffineXCoord().getEncoded());

        return new EncryptedReport(keyHash, Instant.now(), ephemeralBytes, sealed);
    }
}
```

**Each design choice closes a specific hole:**

| Choice | Closes |
|---|---|
| Encrypt on the finder | Server, insiders, and breaches never see plaintext |
| Fresh ephemeral key per report | Two reports from the same finder cannot be linked by key |
| File under `SHA-256(P_i)`, not `P_i` | The server cannot encrypt fake reports to keys it only knows by hash, and anyone who later sees the store cannot match entries to keys they heard over the air without hashing them |
| No identity in the upload | The server cannot build a finder's movement history |
| Short retention | Less exposure if anything else goes wrong |

**Finder behaviour matters as much as the cryptography.** Uploads are batched and sent when convenient, which both saves battery and blurs timing. Finders throttle how often they report the same key, so a tag sitting next to a phone overnight does not generate thousands of reports. And a device does not report its owner's own items, since the owner already knows where they are.

**Apple states that finder uploads contain no authentication information in their contents or headers and that it does not log information that would reveal the finder's identity.** Network-level metadata such as source addresses is still visible to any server in principle, so this is a combination of protocol design and operational policy. A stricter design would route uploads through an oblivious relay operated by a separate party, so the party that sees addresses never sees reports and vice versa.

### 128.5.8 Deep dive 3: Owner retrieval

The owner's device does all the work the server cannot.

```java
public class OwnerLocator {

    private final ReportClient client;
    private final ItemKeys keys;               // d, P, SK_0 from the encrypted keychain

    public Optional<DecryptedReport> latest(Item item, Instant since) throws GeneralSecurityException {
        // 1. Which periods to ask about. Include a margin on both sides,
        //    because the tag's clock drifts and periods are counted on the tag.
        List<Period> periods = PeriodMath.between(since.minus(Duration.ofMinutes(30)),
                                                  Instant.now().plus(Duration.ofMinutes(30)),
                                                  item.rotationInterval());

        // 2. Derive each period's key pair; index them by hash.
        Map<ByteBuffer, BigInteger> privateByHash = new HashMap<>();
        for (Period p : periods) {
            byte[] sk = keys.secretAt(item, p.index());           // ratchet forward, cached
            ECPoint pub = RotatingKeys.publicKeyAt(keys.masterPublic(item), sk);
            BigInteger priv = RotatingKeys.privateKeyAt(keys.masterPrivate(item), sk);
            privateByHash.put(ByteBuffer.wrap(sha256(pub.getAffineXCoord().getEncoded())), priv);
        }

        // 3. One batched request for all hashes.
        List<EncryptedReport> reports = client.fetch(privateByHash.keySet(), since);

        // 4. Decrypt locally; discard anything that fails authentication.
        return reports.stream()
                .map(r -> Ecies.tryDecrypt(r, privateByHash.get(ByteBuffer.wrap(r.keyHash()))))
                .flatMap(Optional::stream)
                .max(Comparator.comparing(DecryptedReport::seenAt)
                        .thenComparing(DecryptedReport::accuracyMeters, Comparator.reverseOrder()));
    }
}
```

**Three practical details:**

- **Clock drift.** The tag counts periods with its own clock, which drifts. The owner queries a window of periods around the expected index, and the tag's clock is corrected whenever it is near an owner device.
- **Incremental fetches.** Asking for all 672 hashes of the last week on every refresh is wasteful. The owner remembers the last period it fetched and asks only for newer periods, plus a small overlap.
- **Choosing what to show.** Several finders may report the same period. The owner device picks the most recent report and, among near-simultaneous ones, the most accurate. It can also discard reports that are implausible given the others, which matters for Section 128.5.10's spoofing problem.

**Nearby, the network is not needed at all.** When the owner is within Bluetooth range, the device connects directly to play a sound. AirTag adds Precision Finding using ultra-wideband radio, which gives distance and direction from time-of-flight measurements rather than signal strength. Lost mode uses NFC: tapping the tag with any phone opens a page with the owner's message. None of these touch the report store.

### 128.5.9 Deep dive 4: Unwanted tracking

**Everything above makes a planted tag invisible to its victim**, which is Section 128.1's dispatcher with better cryptography. After AirTag launched, this became the most publicly discussed issue with the product, and the mitigations Apple and others have published form the other half of the design.

**Mitigations Apple has described publicly:**

```
1. A tag separated from its owner for a while plays a sound.
   Apple shortened this in 2021 from three days to a randomised
   period of roughly 8 to 24 hours.

2. iPhones alert their user when an unknown tag separated from its
   owner appears to be moving with them, and let them play its sound
   and, on supported devices, find it precisely.

3. Tapping a found tag with NFC shows its serial number and partially
   masked owner contact details, plus instructions for disabling it
   by removing the battery.

4. The tag's serial number is paired with the owner's account, so
   law enforcement can identify the owner through legal process.

5. Detection on Android: Apple released a Tracker Detect app in 2021.
   Apple and Google then co-authored an industry specification,
   "Detecting Unwanted Location Trackers", submitted to the IETF,
   and both platforms shipped cross-platform alerts in 2024.
```

**How on-device detection works, in principle.** A phone hears advertisements constantly. It looks for a single identifier from a tag that is separated from its owner, seen repeatedly, at several distinct places, over a meaningful stretch of time, while the phone's own user is moving.

```java
public class UnwantedTrackingDetector {

    public record Sighting(Instant at, double lat, double lon) {}
    public record Alert(String identifier, List<Sighting> trail) {}

    private static final Duration WINDOW        = Duration.ofHours(24);
    private static final Duration MIN_SPAN      = Duration.ofMinutes(30);
    private static final int      MIN_PLACES    = 3;
    private static final double   PLACE_RADIUS_M = 500;

    private final Map<String, List<Sighting>> trails = new HashMap<>();
    private final Set<String> knownOrShared;   // the user's own and shared items

    public UnwantedTrackingDetector(Set<String> knownOrShared) {
        this.knownOrShared = knownOrShared;
    }

    public Optional<Alert> onAdvertisement(String identifier, boolean separatedFromOwner, Sighting s) {
        // A tag near its owner is someone travelling with their own keys, not a threat.
        if (!separatedFromOwner || knownOrShared.contains(identifier)) return Optional.empty();

        List<Sighting> trail = trails.computeIfAbsent(identifier, k -> new ArrayList<>());
        trail.add(s);
        trail.removeIf(x -> x.at().isBefore(s.at().minus(WINDOW)));

        boolean longEnough = Duration.between(trail.get(0).at(), s.at()).compareTo(MIN_SPAN) >= 0;
        boolean travelled  = distinctPlaces(trail) >= MIN_PLACES;
        return (longEnough && travelled) ? Optional.of(new Alert(identifier, List.copyOf(trail)))
                                         : Optional.empty();
    }

    private int distinctPlaces(List<Sighting> trail) {
        List<Sighting> places = new ArrayList<>();
        for (Sighting s : trail) {
            boolean isNew = places.stream().noneMatch(p -> Geo.metersBetween(p, s) < PLACE_RADIUS_M);
            if (isNew) places.add(s);
        }
        return places.size();
    }
}
```

**Two things this code shows.** First, **detection depends on the identifier staying the same long enough to be recognised**, which is why a separated tag rotates far less often than a tag with its owner. Second, **the thresholds are a trade between false alarms and late alarms**: a tag in a stranger's bag on the same train for twenty minutes should not alert anyone, and a tag in a victim's car for a day must. The illustrative values above are not Apple's; they show the shape of the decision.

**And this is why detection runs on the victim's device, not the server.** The server, by design, cannot see who is near what. Only the potential victim's phone sees the same unknown tag over and over, and it can decide locally without telling anyone where its user has been.

### 128.5.10 Deep dive 5: Abuse of an anonymous system

**Anonymous uploads invite spam.** If anyone can upload anything, the store can be flooded, and since the server cannot read reports it cannot filter by content. Defences have to work without identity:

| Threat | Defence |
|---|---|
| Flooding the upload endpoint | Anonymous device attestation (proves genuine hardware, carries no identity); rate limits per attestation token; size validation |
| Fake locations for a known key | Anyone who hears `P_i` can encrypt a false location to it. Owners prefer consistent reports from several finders, discard implausible jumps, and weight by accuracy |
| Using the network to relay arbitrary data | Researchers have shown that unofficial devices can broadcast crafted keys and use the network as a low-bandwidth data channel. Rate limits and attestation bound it; it cannot be eliminated without identifying finders |
| Owner-side correlation by the server | Fetches are authenticated, so the server sees which account asks for which hashes. Mitigations: fetch over a relay, add dummy hashes, keep retention short |
| Cloned or counterfeit tags | Accessory authentication during pairing and in the safety protocol, so detection can identify genuine trackers |

**Privacy-preserving tokens** are the general tool for "prove you are allowed without saying who you are". Apple's Private Access Tokens, built on the IETF Privacy Pass standard, are one deployed example in its ecosystem; whether and how Find My uploads use any particular attestation mechanism is not something Apple has documented in detail, so treat the table as the design space rather than a description of Apple's servers.

### 128.5.11 Scaling and failure handling

**The report store scales easily because the keys are uniformly random by construction.** `SHA-256` of a random public key is a perfect shard key (Chapter 42): no hot spots, no rebalancing surprises, consistent hashing (Chapter 50) across nodes, and the TTL removes old data without any deletion jobs. Writes are append-only and idempotent if each report carries a unique ID (Chapter 20). Reads are batched multi-gets across partitions.

| Failure | Effect | Handling |
|---|---|---|
| Upload endpoint unavailable | Finders cannot submit | Finders buffer reports and retry later; reports arrive late but still useful |
| Store node loss | Some partitions unavailable | Replication factor 3, quorum reads (Chapter 46) |
| Region outage | Uploads and fetches in that region fail | Anycast or DNS steering to other regions; reports are tiny and replicate globally |
| Tag clock drift | Owner queries wrong periods | Query a window around the expected period; resynchronise when near an owner device |
| Owner loses every device | Secrets needed to derive keys are gone | Recovered from the end-to-end encrypted keychain with the account's recovery path; if that is also lost, the item is unfindable, by design |
| Tag in an empty area | No finders, no reports | Last known location remains; nothing can be done without finders |
| Tag battery dies | Silence | Owner device warns of low battery in advance |
| Report flood against one key | Owner's fetch returns huge volumes | Cap reports per key per period on ingest |

**Notice what is absent from the failure table: a breach.** A full copy of the report store gives an attacker billions of encrypted blobs filed under hashes of keys they do not have. That is the outcome Section 128.1's design could never reach, however carefully it guarded its database.

## 128.6 Architecture Diagram

```mermaid
graph TB
    T[Tag<br/>advertises P_i about every 2 s<br/>rotates P_i, never holds d]
    F[Finder device<br/>stranger's phone]
    T -.->|BLE advertisement| F
    F -->|encrypt own location to P_i<br/>ECIES, ephemeral key| F
    F -->|anonymous batch upload<br/>hash P_i, ciphertext| UE[Upload edge<br/>anonymous attestation<br/>rate limits<br/>no identity logged]
    UE --> RS[(Report store<br/>key_hash -> reports<br/>7-day TTL<br/>sharded by hash)]
    O[Owner device<br/>holds d and SK in<br/>E2E keychain] -->|derive P_i, hash,<br/>batch fetch| FE[Fetch API<br/>authenticated]
    FE --> RS
    RS -->|ciphertext only| O
    O -->|decrypt with d_i| O

    V[Any phone nearby] -.->|hears unknown separated tag<br/>at several places over time| AL[Local alert:<br/>play sound, find it,<br/>disable it]
```

```
  TAG  -- BLE, P_i (rotates; radio address rotates with it) -->  FINDER (stranger)
                                                                    |
                    encrypt {lat, lon, accuracy} to P_i (ECIES)    |
                    file under SHA-256(P_i)                         |
                    no identity in body or headers                  v
                                                             UPLOAD EDGE
                                                  anonymous attestation, rate limits
                                                                    |
                                                                    v
                                                  REPORT STORE  key_hash -> [opaque]
                                                  7-day TTL, uniformly sharded
                                                                    ^
                                     authenticated batch fetch      |
  OWNER  -- derive P_i for each period, hash them ------------------+
         <- ciphertext only
         decrypt locally with d_i = u_i*d + v_i, show the best recent report

  SERVER LEARNS: opaque blobs under random-looking hashes. Not where, not
                 which item, not which finder.

  SAFETY: every phone watches for an unknown tag, separated from its owner,
          seen at 3+ places over time -> local alert. Separated tags rotate
          slowly and beep after 8 to 24 hours.
```

## 128.7 Request Flow

```mermaid
sequenceDiagram
    participant T as Tag
    participant F as Finder (stranger)
    participant U as Upload edge
    participant S as Report store
    participant O as Owner device

    T-->>F: BLE advertisement: P_i
    F->>F: GPS fix, ephemeral key e, ECDH with P_i
    F->>F: AES-GCM encrypt location, hash P_i
    F->>U: batch upload (no identity), attestation token
    U->>U: verify attestation, rate limit, validate sizes
    U->>S: write under SHA-256(P_i), TTL 7 days
    Note over U,S: server holds ciphertext it cannot read
    O->>O: derive P_i for recent periods from P and SK
    O->>O: hash each P_i
    O->>S: fetch reports for these hashes since last fetch
    S-->>O: encrypted reports
    O->>O: derive d_i, ECDH with ephemeral key, decrypt
    O->>O: choose most recent, most accurate report
    Note over O: owner sees the location; nobody else ever did
```

1. **The tag only advertises.** It has no network, no GPS, and no private key.
2. **The finder encrypts on its own device** before anything leaves it, using a fresh key per report.
3. **The upload carries no identity,** and the server files it under a hash it cannot reverse.
4. **The owner derives which hashes to ask for,** because only the owner holds the ratchet secret.
5. **Decryption happens only on the owner's device,** so plaintext locations exist only at the two ends.

## 128.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Key ratchet | Derive per-period keys | Stable identifiers | KDF ratchet; radio address derived from key |
| Accessory firmware | Advertise, rotate, beep when separated | Battery drain | Advertise only; no GPS or cellular |
| Finder reporter | Encrypt and upload | Plaintext uploads; finder identifiable | Encrypt on device; no identity; batching |
| ECIES | Confidentiality and integrity | Key reuse links reports | Fresh ephemeral key per report; GCM tag |
| Upload edge | Accept anonymous reports | Spam and floods | Anonymous attestation; rate limits; size checks |
| Report store | Opaque mailbox | Retains too long | 7-day TTL; no joinable fields |
| Fetch API | Owner retrieval | Server correlates owner to hashes | Authentication only; relay and retention limits |
| Owner locator | Derive, fetch, decrypt, choose | Clock drift misses reports | Query a window of periods |
| Keychain sync | Owner secrets across devices | Secrets on the server | End-to-end encrypted keychain |
| Anti-stalking detector | Alert potential victims | Too many false alarms, or too late | Separated status, place and time thresholds |
| Separated-tag sound | Make planted tags audible | Silent for days | Randomised 8 to 24 hour trigger |
| Serial pairing record | Accountability | Anonymous abuse | Serial linked to account; legal process |

## 128.9 Production Example

**Apple's Find My network** is the reference design for this chapter, and Apple's Platform Security guide is the authoritative public description of its cryptography: the P-224 key pair and 256-bit secret generated on the owner's device, the KDF ratchet with the "update" and "diversify" labels, the per-period derived keys, the roughly fifteen-minute rotation, encryption by finders to the broadcast key, and the statement that finder traffic carries no authentication information and that Apple keeps nothing that would correlate finder and owner. **AirTag**, launched in 2021, applies the same network to a coin-cell accessory, adding ultra-wideband Precision Finding and NFC lost mode. Apple opened the network to third-party accessories through its Find My network accessory programme.

**The OpenHaystack research** (Heinrich, Stute, Kornhuber, and Hollick, PETS 2021) reverse-engineered the system and largely confirmed Apple's description, documenting the ECIES construction, the advertisement format with the key split across the Bluetooth address and payload, the hashed key index, and seven-day report retention. It also found an implementation flaw that allowed a malicious macOS application to access recent location history, which Apple fixed, and it released tooling showing that custom devices could use the network, the origin of the relaying concern in Section 128.5.10.

**Apple's February 2022 statement "An update on AirTag and unwanted tracking"** described the safety measures in Section 128.5.9, including the serial number pairing with an Apple ID and work with law enforcement. The same research group published **AirGuard**, an Android app that detects trackers, and its evaluation influenced the discussion that led to **Apple and Google's joint "Detecting Unwanted Location Trackers" specification**, submitted to the IETF, with cross-platform alerts shipping on both iOS and Android in 2024.

**Google's Find My Device network**, launched in 2024 for Android devices, is a useful comparison. Google's published description also uses end-to-end encrypted location reports, and by default it reports items only in busier areas where several devices see them, aggregating to reduce the risk of revealing a single finder's location or enabling tracking in sparse places. It is the same design family with a different point on the privacy and coverage trade-off.

## 128.10 Advantages

- **Coverage without infrastructure:** every participating device is a receiver.
- **The server cannot read locations,** so breaches and insiders expose nothing useful.
- **Finders are anonymous** and pay almost nothing in battery or data.
- **Passive observers cannot link broadcasts** over time.
- **Tiny storage and simple scaling,** with uniformly random shard keys and TTL expiry.
- **A year of battery from a coin cell,** because the tag only advertises.
- **The tag never holds the private key,** so physical compromise reveals nothing.

## 128.11 Limitations

- **Coverage depends on finder density;** rural areas may produce no reports for days.
- **Privacy for owners makes planted tags harder to detect,** requiring explicit safety mechanisms.
- **Anyone who hears a key can submit false locations** to it.
- **Fetches are authenticated,** so the server can associate hashes with an account.
- **Anonymous uploads are harder to protect from spam.**
- **Losing every owner device and the keychain** makes items unfindable.
- **Safety detection has inherent false positives and delays.**
- **Network metadata** such as source addresses is protected by policy, not by protocol, unless a relay is added.

## 128.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Encrypt on the finder | Server cannot read locations | No server-side analytics or filtering on content | The store is a location honeypot |
| Rotating keys | Unlinkable broadcasts | Owner must derive and query many keys | Anyone can follow any item |
| Short rotation near owner | Owner privacy | Harder anti-stalking detection | Owners trackable by passers-by |
| Long rotation when separated | Victims' phones can recognise the tag | Separated tags more linkable | Planted tags undetectable |
| Anonymous uploads | Finder privacy | Spam resistance harder | Server holds every finder's movements |
| Authenticated fetches | Only owners query | Server links hashes to account | Anyone could enumerate and probe |
| 7-day retention | Less to leak or subpoena | Older history unavailable | Unbounded exposure |
| Aggregation threshold (Google's default) | Protects finders in sparse areas | Less coverage | Single finders revealed in quiet places |
| Separated-tag sound | Planted tags audible | Annoyance for genuinely lost items | Silent stalking |

The trade at the centre: **the system gives up the ability to know anything about the data it stores, in exchange for being unable to leak it.** Every capability that a conventional design would put on the server, filtering, correlation, analytics, abuse detection, has to be rebuilt on devices or given up, and the anti-stalking problem is the place where that cost is most visible.

## 128.13 Common Mistakes

- **Broadcasting a stable identifier,** in the payload or in the radio address.
- **Uploading plaintext locations** and promising to protect them by policy.
- **Recording finder identities** alongside reports.
- **Indexing reports by the raw public key** instead of a hash.
- **Reusing the finder's encryption key across reports,** making them linkable.
- **Putting the master private key on the accessory.**
- **Retaining reports for months** without a reason.
- **Ignoring stalking** until after launch.
- **Detecting unwanted tracking on the server,** which requires exactly the data the design avoids.
- **Trusting single reports** without plausibility checks against spoofing.
- **Polling all keys for the whole retention window** on every refresh.
- **Ignoring tag clock drift,** so owners query the wrong periods.
- **Adding GPS or cellular to the tag** and wondering where the battery went.

## 128.14 Interview Questions

1. Design a system to locate items that have no GPS or internet connection.
2. How can strangers' phones report an item's location without the server learning it?
3. Why must the broadcast identifier rotate, and what else must rotate with it?
4. How does the owner find reports for their item if the server does not know which reports belong to it?
5. Why is the report store indexed by a hash of the key rather than the key?
6. How do you keep finders anonymous, and what does that cost you?
7. How do you prevent the system being used to stalk someone?
8. Why does anti-stalking detection run on the potential victim's phone?
9. What can an attacker do with a full copy of the report store?
10. Estimate the storage and write rate. What is actually hard about this system?
11. How would you defend an anonymous upload endpoint against spam?
12. Compare this design with one that aggregates reports from several finders before revealing a location.

## 128.15 Production Best Practices

- **Encrypt on the finder's device;** the server should only ever see ciphertext.
- **Derive per-period keys from a ratchet** so owners need no key storage and accessories never hold the private key.
- **Rotate the radio address with the key.**
- **Use a fresh ephemeral key per report** and authenticated encryption.
- **Index by a hash of the key,** and keep no joinable fields beside it.
- **Retain reports for days, not months,** using store-level TTLs.
- **Carry no identity in uploads,** and route through a separate relay if possible.
- **Protect uploads with anonymous attestation and rate limits,** not accounts.
- **Fetch incrementally** with a window that tolerates clock drift.
- **Design anti-stalking from day one:** separated-tag sounds, on-device detection, cross-platform standards.
- **Pair serial numbers with owners** for accountability, outside the location data.
- **Treat every server-side capability as a privacy cost** to be justified.

## 128.16 Summary

A lost-item network has to locate things that have no connectivity and no GPS by using devices that belong to strangers, and Section 128.1 shows how a straightforward version fails. A fixed beacon identifier let anyone with a scanner follow the cages. A table of sightings recorded the movements of every driver whose handheld did the finding. An internal lookup tool turned the network into a stalking device. And frequent advertising flattened the battery in weeks. **Each failure came from the same source: data that should never have existed in readable, linkable form.**

**Apple's Find My design removes that data rather than guarding it.** The owner's device creates a P-224 key pair and a secret at pairing, and both sides derive a fresh key for each period with a one-way ratchet, so the tag can compute the public key it broadcasts without ever holding a private key, and passive listeners cannot link one period's broadcast to the next. Because the radio address is derived from the key, it rotates too. A finder that hears the key encrypts its own location to it with a one-time key and authenticated encryption, files the report under a hash of the key, and uploads it without identity. The server stores opaque blobs for seven days. Only the owner can compute which hashes to ask for and decrypt what comes back.

**The arithmetic shows that the scale is modest:** a few hundred thousand writes per second and a few terabytes of short-lived reports, sharded perfectly because the keys are random by construction. The difficulty lies elsewhere. Anonymous uploads have to resist spam without identifying anyone, anyone who hears a key can encrypt a false location to it, authenticated fetches let the server associate hashes with an account, and the tag's battery budget of about twenty-five microamps means all intelligence must live on phones.

**The hardest problem is that privacy for owners is also privacy for stalkers.** A tag planted on a victim reports only to the person who planted it. The published mitigations work with the design rather than against it: a separated tag rotates its key slowly enough to be recognised, beeps after a randomised period, and is detected by the victim's own phone, which sees the same unknown tag at several places over time and alerts locally without telling any server where its user has been. Apple and Google's joint specification extends that detection across platforms. The lesson for any privacy-preserving system is that every capability removed from the server, including abuse detection, has to be rebuilt on devices or deliberately given up.

## 128.17 Quick Revision Notes

- **Tag only advertises.** About 25 microamps budget for a year on a coin cell: no GPS, no cellular.
- **Keys:** P-224 `{d, P}` + secret `SK_0`. `SK_i = KDF(SK_(i-1), "update")`; `(u_i, v_i) = KDF(SK_i, "diversify")`.
- **`P_i = u_i P + v_i G`; `d_i = u_i d + v_i`.** Tag needs P and SK only, never d.
- **Rotate about every 15 minutes** near the owner; **slower when separated** so victims can detect it.
- **Radio address rotates with the key.**
- **Finder: ECIES** (ephemeral key, ECDH, X9.63 KDF, AES-GCM), **file under SHA-256(P_i)**, no identity.
- **Server: opaque mailbox, 7-day TTL,** sharded by a uniformly random hash.
- **Owner: derive, hash, batch fetch, decrypt locally,** with a window for clock drift.
- **Store is small;** the hard parts are crypto, anonymity, abuse, and stalking.
- **Anti-stalking on the victim's device:** unknown, separated, seen at 3+ places over time.
- **Separated tag beeps** after a randomised 8 to 24 hours; NFC shows serial; serial paired to account.
- **Spoofing:** anyone who hears a key can fake a report; owners check plausibility.
- **Google's variant aggregates** across several finders by default.

## 128.18 Mini Quiz

1. Why can the tag compute the key it broadcasts without holding the owner's private key?
2. Why must the Bluetooth address rotate along with the public key?
3. What does a complete copy of the report store give an attacker?
4. Why are reports filed under a hash of the public key?
5. Why does a separated tag rotate its key less often?
6. Why is the finder's encryption key different for every report?
7. Why can the server not perform anti-stalking detection?

**Answers**

1. Because the per-period public key is computed from public information and the ratchet secret alone: `P_i = u_i x P + v_i x G`, where `u_i` and `v_i` come from the secret and `P` is the master public key. Computing the matching private key `d_i = u_i x d + v_i` requires the master private key `d`, which stays on the owner's devices. Elliptic curve arithmetic lets you combine public points and known scalars without knowing the private scalar behind `P`, so the tag can produce every public key it needs while being unable to decrypt anything, and a stolen tag reveals no locations.

2. Because a Bluetooth advertisement is sent from a device address that any listener can read alongside the payload. If the payload's key rotated every fifteen minutes but the address stayed the same, a listener would ignore the key and track the address instead, and the rotation would accomplish nothing. Deriving the address from the current key, as researchers found the protocol does, makes both change together, so nothing in the broadcast is stable across periods.

3. Very little: billions of encrypted reports filed under SHA-256 hashes of public keys. Without a key's private counterpart the reports cannot be decrypted, and without knowing the public keys the attacker cannot even tell which entries relate to which item, or whether two entries relate to the same item across periods. There are no finder identities, account IDs, or plaintext locations to extract. Someone who has recorded a key over the air could hash it and find the matching entries, but they still could not read them. This is the outcome the design is built for: the data that would hurt people was never stored in readable form.

4. So that the store does not contain the keys themselves. If the raw public key were the index, anyone with access to the store could encrypt a fabricated report to any key in it, and could match stored entries against keys heard over the air without any extra step. Hashing means the server holds only an opaque index, and the owner, who can derive the keys, can compute the hashes to ask for. It is a small change that removes the server's ability to act on the keys while costing the owner one hash per period.

5. Because anti-stalking detection depends on a potential victim's phone recognising that the same unknown tag has been near it at several places over time. If a planted tag changed its identifier every fifteen minutes, every sighting would look like a different tag and no pattern would ever form. When a tag is with its owner, fast rotation protects the owner from being followed by passers-by. When it has been away from its owner for a long time, a slower rotation keeps its identifier stable enough to be correlated, which deliberately trades some linkability of lost items for the ability to detect planted ones.

6. So that reports cannot be linked to each other or to the finder. If a finder used the same key pair for every report, its public key would appear in every report it ever uploaded, turning that key into a pseudonymous identifier the server could use to reconstruct the finder's movements from the reports' times and target keys. A fresh ephemeral key per report makes each report independent. It also means that compromising one report's key, however unlikely, reveals nothing about any other report.

7. Because the server, by design, does not know where anything is or who is near what. Detecting that an unknown tag is travelling with a person requires knowing that person's locations over time and which tags were near them at each one, which is precisely the data the system refuses to collect. The potential victim's own phone already has both: it hears the advertisements and knows where it is. Running detection there means the decision is made with full information, and the information never leaves the device.

## 128.19 Hands-on Exercise

**Part 1: build the naive version.** Simulate beacons with static IDs and finders that upload plaintext sightings with their own IDs. Show how many finders' home locations you can infer from a day of data.

**Part 2: implement the ratchet.** Implement `RotatingKeys` with Bouncy Castle. Generate a week of public keys and confirm that `d_i x G = P_i` for each period, and that keys from consecutive periods share no visible structure.

**Part 3: encrypt and decrypt reports.** Implement `FinderReporter` and the matching owner-side decryption. Confirm that a tampered ciphertext fails GCM authentication and is discarded.

**Part 4: run the mailbox.** Create the `reports` table in Cassandra with a 7-day TTL. Write a Spring Boot upload endpoint that validates sizes and stores reports without logging any request metadata. Write the batched fetch endpoint.

**Part 5: owner retrieval with drift.** Simulate a tag clock that drifts by several minutes per day. Show the owner missing reports with an exact period query, then fix it with a window.

**Part 6: spoofing.** As an attacker who has heard a key, upload a false location. Implement owner-side plausibility filtering that rejects it when genuine reports disagree.

**Part 7: detect a planted tag.** Implement `UnwantedTrackingDetector`. Simulate a commuter who sits next to a stranger's tag on a train for 20 minutes, and a victim with a tag in their car for a day. Tune thresholds so the first never alerts and the second always does.

**Part 8: estimate.** Recompute Section 128.5.2 for 2 billion finders and 500 million items, with 15-minute rotation and 3-day retention. Decide whether anything in the architecture has to change.

## 128.20 Further Reading

- *Apple Platform Security*, the Find My section, for the authoritative description of the key derivation, rotation, and finder encryption.
- *Who Can Find My Devices? Security and Privacy of Apple's Crowd-Sourced Bluetooth Location Tracking System*, Heinrich, Stute, Kornhuber, and Hollick, PETS 2021 (the OpenHaystack paper).
- Apple Newsroom, "An update on AirTag and unwanted tracking", February 2022.
- *Detecting Unwanted Location Trackers*, the IETF draft co-authored by Apple and Google.
- AirGuard publications by the same research group on tracker detection on Android.
- Google's published description of the Find My Device network and its end-to-end encryption and aggregation design.
- SEC 2 (recommended elliptic curve parameters) and ANSI X9.63, for the curve and KDF.
- RFC 9576 and RFC 9578 (Privacy Pass architecture and issuance), for anonymous authorisation tokens.
- Chapter 12 of this book on durability and retention, Chapter 20 for idempotent writes, Chapter 42 for shard key choice, Chapter 46 for wide-column stores with TTLs, Chapter 62 for rate limiting, and Chapter 68 for the encryption primitives used here.

---

**Next chapter: Chapter 129, ChatGPT Architecture, Meta Serverless, and Cloudflare PostgreSQL Scaling.** Three modern systems in one chapter, each a self-contained study drawn only from what their builders have published: serving large language models to hundreds of millions of users, running trillions of function calls a day on Meta's private serverless platform, and keeping PostgreSQL highly available and fair across tenants at Cloudflare.
