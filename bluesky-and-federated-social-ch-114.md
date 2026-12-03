# Chapter 114: Bluesky and Federated Social

## 114.1 Problem Statement

A team sets out to build a social network that no single company controls. Version one follows the obvious model: many independent servers, each hosting its own users, each pushing posts to the servers of its users' followers. It launches with 1,800 servers and 6 million accounts.

**A popular author with 1.2 million followers spread across 31,000 servers posts a link.** Her home server must now make 31,000 signed HTTP deliveries, one per remote server that hosts at least one follower. Its delivery queue, sized for a few hundred deliveries per post, takes **47 minutes** to drain. Followers on the last servers in the queue see the post nearly an hour late, and the replies they write arrive after the conversation has moved on.

**Then every receiving server fetches the link to build a preview card.** 31,000 servers request the same article within about ninety seconds. The small news site that published it receives the equivalent of a flood attack from a crowd of well-meaning servers and goes down.

**Two weeks later a mid-sized server with 280,000 accounts shuts down** because its volunteer administrator can no longer pay the hosting bill. Those users' identities were `@name@thatserver.example`. **The name, the followers, and every post disappear with the domain.** Users who had already migrated kept their followers through a redirect, but their posts stayed behind and are now gone.

**Meanwhile, the product feels broken in ways nobody can fix locally.** A reply thread shows 14 replies on one server and 211 on another, because each server sees only what was pushed to it. Like counts disagree. Search covers only the posts that happened to arrive at your server. There is no way to build a global "what is happening now" view, because no component ever sees everything.

**Every one of these failures has the same root: hosting, identity, and indexing were bundled into one box, the home server.** The server that stores your posts is also your name, your delivery engine, and your entire view of the network.

This chapter designs the alternative that Bluesky built on the AT Protocol, which unbundles those roles: **portable identity that is not a server's domain, signed data repositories hosted anywhere, a relay that aggregates every change into one stream, and application views that index the whole network the way a search engine indexes the web.** It then compares that design, honestly, with ActivityPub and Mastodon, because both are serious answers to the same problem and they make opposite trade-offs.

## 114.2 Why This Problem Exists

**A centralised social network solves every one of Section 114.1's problems by owning everything.** One company stores every post, assigns every identity, computes every timeline, and moderates every account. The cost is that the company is a single point of control: of policy, of algorithms, of whether your account exists tomorrow.

**Decentralising naively moves the hard parts rather than removing them.** If each server is fully independent, then delivery becomes a fan-out across servers, identity becomes tied to whoever runs the server, and global views become impossible because no node has global data.

**Identity is the deepest problem.** On the web and in email, your identity is a name inside someone else's namespace. If the namespace owner disappears or bans you, the identity goes with it. Portability requires an identifier that no host owns, plus a way to prove control of it.

**Social graphs are extremely skewed.** Most accounts have a few hundred followers and a handful have millions. Any design whose cost per post is proportional to follower count, or to the number of servers those followers live on, is fine for the median and catastrophic for the tail (Chapter 105's celebrity problem, now across organisational boundaries).

**And global features need global data.** Counts, search, threads, trending topics, and recommendation feeds all need to see the whole network. Either some component sees everything, or those features are approximate by construction.

**So the real design question is which of these roles to separate, which to make open to competition, and which to accept as large shared infrastructure.**

## 114.3 Real World Analogy

Two ways to run a postal and publishing system for a country.

**The ActivityPub model is email between post offices.** Each town has a post office that holds its residents' mail and their address. When a resident publishes a newsletter, the town's post office sends a copy to every other town that has a subscriber. A popular newsletter means thousands of deliveries per issue. If your town's post office closes, your address closes with it. Each post office sees only the mail that was sent to it, so there is no national library.

**The AT Protocol model is the web plus search engines.** Everyone publishes into a personal, tamper-evident notebook kept at any library they choose (the PDS). A newsroom wire service (the relay) watches every library and produces one continuous feed of every new page written anywhere. Search engines and newspapers (AppViews and feed generators) read that wire and build indexes, front pages, and counts. Your identity is a passport number issued independently of any library, so moving libraries means carrying your notebook to the new one and updating the passport registry.

**The notebook is signed on every page**, so a newspaper that receives a copy from the wire can verify that you wrote it without trusting the library or the wire service.

**The analogy also shows the cost.** The wire service and the big newspapers are large, expensive institutions. Anyone may start one, but few will, because indexing everything costs real money.

## 114.4 Simple Explanation

**Bluesky separates five roles that a traditional social server bundles together.**

```
ROLE               WHAT IT DOES                        WHO CAN RUN IT
identity (DID)     a permanent ID + where you live     a registry (did:plc) or your domain
PDS                hosts your signed data repository   anyone; you can move between them
relay              crawls all PDSes, emits a firehose  anyone, but it is expensive
AppView            indexes the firehose, serves views  anyone, but it is expensive
feeds / labelers   custom algorithms and moderation    anyone, cheaply
```

**The flow of a post, in one line each:**

```
1. You write a post. Your app sends it to YOUR PDS.
2. The PDS adds it to your repository and signs a new commit.
3. The relay, subscribed to your PDS, emits the commit on the firehose.
4. AppViews and feed generators consume the firehose and index the post.
5. Your followers' apps ask an AppView for their timeline, and the post is there.
```

**The key inversion compared with ActivityPub:**

```
ActivityPub:  the AUTHOR'S server PUSHES to every follower's server
              cost per post ~ number of servers with followers

AT Protocol:  the author's PDS publishes ONCE to the relay
              indexers PULL everything and compute views centrally
              cost per post ~ constant at the PDS, O(followers) inside the AppView
```

**Bluesky's own shorthand for this is "speech versus reach".** Your PDS guarantees your speech: your data exists, is signed, and is yours to move. AppViews, feeds, and labelers decide reach: who sees it, in which order, with which warnings. Separating them means you can change who decides your reach without losing your speech.

## 114.5 Technical Deep Dive

### 114.5.1 Requirements

**Functional requirements** (Chapter 5):

- Create an account with a human-readable handle that can be a domain name the user owns.
- Post short text with images, reply, quote, repost, like, follow, block, mute.
- A following timeline, threads, profiles, notifications, search.
- **Custom feeds:** any third party can publish an algorithmic feed that users subscribe to.
- **Composable moderation:** users subscribe to independent labelers whose labels hide, warn, or blur content.
- **Account portability:** a user can move to another host without losing handle, followers, or posts, even if the old host is hostile or gone.
- Anyone can consume the full public stream of activity.

**Non-functional requirements** (Chapter 6):

- **Timeline read latency** under 300 ms at p99 for the AppView.
- **Propagation:** a post visible to followers within a few seconds of creation, globally.
- **Verifiability:** any consumer can check that a record was authored by the account it claims, without trusting the relay or the PDS.
- **Availability:** a single PDS failing affects only its own users' ability to write; reads of already-indexed data continue.
- **Openness:** no protocol role is restricted to one operator; the cost of running a role is the only barrier.
- **Durability of user data** at the PDS, with the user able to export a complete copy at any time.

**Out of scope for the protocol:** direct messages. Bluesky's DMs launched as a centralised service rather than as public repository data, because public signed records are the wrong substrate for private messages.

### 114.5.2 Back of the envelope

Using Chapter 75's method, design for **40 million registered accounts and 10 million daily actives.** These are design inputs, not Bluesky's published numbers.

```
WRITES (records created per day)
  posts           10M DAU x 1.5     =  15M
  likes           10M DAU x 20      = 200M
  reposts         10M DAU x 2       =  20M
  follows/blocks  10M DAU x 1.5     =  15M
  total                             ~250M records/day

  average rate    250M / 86,400     ~ 2,900 events/s
  peak (3x)                         ~ 9,000 events/s on the firehose
```

```
FIREHOSE BANDWIDTH (per consumer)
  each commit event carries the record plus the changed MST nodes
  ~1.5 KB average on the wire
  9,000/s x 1.5 KB                  ~ 13.5 MB/s at peak per subscriber
  a relay with 200 subscribers      ~ 2.7 GB/s outbound
```

**That last line is why relays are expensive and why lightweight derived streams (Section 114.5.7) exist.**

```
TIMELINE FAN-OUT (inside one AppView)
  15M posts/day x 250 avg followers = 3.75B timeline inserts/day
  average                           ~ 43,000 inserts/s
  one post by a 2M-follower account = 2M inserts in a burst
```

```
READS
  10M DAU x 25 timeline loads       = 250M timeline reads/day
  average ~2,900/s, peak (4x)       ~ 12,000/s
  each read hydrates ~30 posts      ~ 360,000 post hydrations/s at peak
  read:write on posts               ~ hundreds to one (Chapter 76)
```

```
STORAGE
  records: 250M/day x ~400 B        ~ 100 GB/day of record data
  with MST and index overhead (x3)  ~ 300 GB/day across repos
  one year                          ~ 110 TB in repositories
  AppView indexes, denormalised     a multiple of that again
  blobs (images): 3M/day x 400 KB   ~ 1.2 TB/day, served via an image CDN
```

**The shape this reveals:** writes are modest and spread across many PDSes; the firehose is a single high-bandwidth stream; and all the heavy work, fan-out and hydration, is concentrated in the AppView. That is exactly where it is cheapest to do it, because one large indexer amortises the work that thirty-one thousand small servers each repeated in Section 114.1.

### 114.5.3 Identity: DIDs and handles

**The handle is for humans and can change. The DID is for machines and never changes.**

```
handle   alice.example.com           mutable, human-readable, a domain name
DID      did:plc:7iza6de2dwap2sbkpav7c6c6   permanent, the real account key
```

**Every record, follow, and block references the DID, never the handle.** That is what makes a handle change, or a host change, invisible to the social graph.

**A handle is verified in both directions:**

```
handle -> DID   DNS TXT record   _atproto.alice.example.com  "did=did:plc:7iza..."
                or HTTPS         https://alice.example.com/.well-known/atproto-did

DID -> handle   the DID document lists "at://alice.example.com" in alsoKnownAs

Both must agree. A handle claimed only by the DID document is not trusted,
because anyone can write anything in their own document.
```

**The DID document says where the account lives and which key signs its data:**

```json
{
  "id": "did:plc:7iza6de2dwap2sbkpav7c6c6",
  "alsoKnownAs": ["at://alice.example.com"],
  "verificationMethod": [{
    "id": "did:plc:7iza6de2dwap2sbkpav7c6c6#atproto",
    "type": "Multikey",
    "controller": "did:plc:7iza6de2dwap2sbkpav7c6c6",
    "publicKeyMultibase": "zQ3shXjHeiBuRCKmM36cuYnm7YEMzhGnCmCyW92sRJ9pribSF"
  }],
  "service": [{
    "id": "#atproto_pds",
    "type": "AtprotoPersonalDataServer",
    "serviceEndpoint": "https://pds.example.net"
  }]
}
```

**Two DID methods are supported.** `did:web` derives the document from a domain, which is simple but ties identity to that domain forever. `did:plc` is Bluesky's own method: the identifier is a hash of a signed genesis operation, and updates are signed operations submitted to a PLC directory.

**The PLC directory is a centralisation point, and the design limits what it can do.** Every operation is signed by one of the account's **rotation keys**, so the directory cannot forge an update; it can only accept, order, or withhold them. Rotation keys are ordered by priority, and a higher-priority key can override an operation made by a lower one within a recovery window (72 hours), which lets a user who holds their own rotation key recover from a hostile or compromised PDS that changed their document. The directory's operation log is public and auditable, and Bluesky has stated its intention to move the directory to an independent organisation.

**Resolving a handle in a service**, with caching because every hydration path needs it:

```java
@Service
public class IdentityResolver {

    private final DnsTxtLookup dns;
    private final WebClient http;
    private final DidDocumentClient didClient;   // plc.directory or did:web
    private final Cache<String, String> handleToDid =
            Caffeine.newBuilder().maximumSize(5_000_000)
                    .expireAfterWrite(Duration.ofHours(1)).build();

    public Optional<String> resolveHandle(String handle) {
        String cached = handleToDid.getIfPresent(handle);
        if (cached != null) return Optional.of(cached);

        // 1. DNS first: cheap, and it works without the user running a web server.
        Optional<String> did = dns.txt("_atproto." + handle).stream()
                .filter(v -> v.startsWith("did="))
                .map(v -> v.substring(4))
                .findFirst();

        // 2. Fall back to the well-known HTTPS path.
        if (did.isEmpty()) {
            did = http.get().uri("https://" + handle + "/.well-known/atproto-did")
                    .retrieve().bodyToMono(String.class)
                    .timeout(Duration.ofSeconds(3))
                    .onErrorResume(e -> Mono.empty())
                    .blockOptional().map(String::trim);
        }

        // 3. Bidirectional check: the DID document must claim this handle back.
        Optional<String> verified = did.filter(d ->
                didClient.resolve(d).alsoKnownAs().contains("at://" + handle));

        verified.ifPresent(d -> handleToDid.put(handle, d));
        return verified;
    }
}
```

**The bidirectional check is not optional.** Without it, anyone could publish a DID document claiming to be `nytimes.com`.

### 114.5.4 The data repository: signed, content-addressed, portable

**Each account's data is a repository: a key-value map from record path to record, organised as a Merkle Search Tree (MST) and signed at the root.**

```
record path:  <collection NSID>/<record key>
              app.bsky.feed.post/3l4gtnvbcqk2s
              app.bsky.feed.like/3l4gtqrx7nb2d
              app.bsky.graph.follow/3kz7mfqe5v22a

record URI:   at://did:plc:7iza6de2dwap2sbkpav7c6c6/app.bsky.feed.post/3l4gtnvbcqk2s
```

**Record keys are TIDs**: timestamp identifiers that encode microseconds since the epoch plus a clock identifier, in a sortable base32 form. Sorting keys sorts records by creation time, which makes the tree's layout favour recent writes.

**A record is a typed document defined by a Lexicon schema**, stored as DAG-CBOR and addressed by its content hash (CID):

```json
{
  "$type": "app.bsky.feed.post",
  "text": "Shipping the new timeline cache today.",
  "createdAt": "2026-11-28T09:14:03.120Z",
  "langs": ["en"],
  "reply": {
    "root":   { "uri": "at://did:plc:abc.../app.bsky.feed.post/3l4g...", "cid": "bafyreia..." },
    "parent": { "uri": "at://did:plc:def.../app.bsky.feed.post/3l4h...", "cid": "bafyreib..." }
  }
}
```

**A like is just another record in the liker's repository, pointing at the post's URI and CID:**

```json
{
  "$type": "app.bsky.feed.like",
  "subject": { "uri": "at://did:plc:7iza.../app.bsky.feed.post/3l4gtnvbcqk2s",
               "cid": "bafyreia..." },
  "createdAt": "2026-11-28T09:15:40.002Z"
}
```

**This is a crucial modelling choice: every user writes only to their own repository.** A like on your post lives in my repo, not yours. A follow of you lives in my repo. Nobody ever writes into someone else's data, so there are no cross-repository transactions, no write conflicts between users, and every repository has exactly one writer. Counts like "likes on this post" are therefore derived by an indexer, never stored at the source.

**Why a Merkle Search Tree:**

```
                    commit (signed)
                    { did, version: 3, rev: 3l4gtq..., data: <root CID>, sig }
                         |
                    MST root node
                   /      |       \
             node A     node B     node C        each node: sorted keys + child CIDs
            /    \        |        /    \
       records ...     records ...  records      leaves point at record CIDs

  Change one record -> only the nodes on its path change (log N of them).
  The signed root CID commits to the ENTIRE repository.
```

- **Tamper evidence:** the commit signature covers the root CID, which covers every node and record. A relay cannot alter a record without breaking the signature.
- **Deterministic shape:** an MST's structure depends only on its keys, not on insertion order, so two hosts holding the same records compute the same root. That makes diffs and verification cheap.
- **Efficient sync:** a commit event ships only the changed nodes (a few blocks), and a consumer that already has the previous state can apply and verify the diff.
- **Portability:** the entire repository exports as one CAR file (a content-addressed archive of blocks) that another PDS can import and verify.

**A repository is close to Chapter 58's event log turned into state with a cryptographic proof**: the commit history gives you ordered changes (`rev` is a TID that increases per commit), and the MST gives you current state that anyone can verify.

### 114.5.5 APIs: Lexicon and XRPC

**Every endpoint is a Lexicon method identified by an NSID and exposed over HTTP as XRPC**: queries are `GET`, procedures are `POST`, and subscriptions are WebSockets.

```http
POST /xrpc/com.atproto.repo.createRecord HTTP/1.1
Host: pds.example.net
Authorization: Bearer eyJhbGciOiJFUzI1NksiLCJ0eXAiOiJhdCtqd3QifQ...
Content-Type: application/json

{
  "repo": "did:plc:7iza6de2dwap2sbkpav7c6c6",
  "collection": "app.bsky.feed.post",
  "record": {
    "$type": "app.bsky.feed.post",
    "text": "Shipping the new timeline cache today.",
    "createdAt": "2026-11-28T09:14:03.120Z"
  }
}

HTTP/1.1 200 OK
{ "uri": "at://did:plc:7iza6de2dwap2sbkpav7c6c6/app.bsky.feed.post/3l4gtnvbcqk2s",
  "cid": "bafyreia...", "commit": { "cid": "bafyreic...", "rev": "3l4gtnvbdzk2s" } }
```

**The namespaces separate protocol from application:**

| Namespace | Purpose | Served by |
|---|---|---|
| `com.atproto.server.*` | Accounts, sessions | PDS |
| `com.atproto.repo.*` | Read and write records | PDS |
| `com.atproto.sync.*` | Repo export, firehose | PDS and relay |
| `com.atproto.identity.*` | Handle resolution | PDS, AppView |
| `app.bsky.feed.*`, `app.bsky.graph.*`, `app.bsky.actor.*` | Timelines, threads, profiles, graph | AppView |
| `app.bsky.feed.getFeedSkeleton` | Custom feed output | Feed generator |
| `com.atproto.label.*` | Moderation labels | Labeler |

**The client talks to its own PDS for everything, and the PDS proxies `app.bsky.*` reads to the AppView** with a short-lived service token signed by the user's account, so the AppView knows who is asking without holding the user's password. The `atproto-proxy` header lets a client direct a request to a specific service, such as a different AppView.

```http
GET /xrpc/app.bsky.feed.getTimeline?limit=30&cursor=1732785243000::bafyre... HTTP/1.1
Host: pds.example.net
Authorization: Bearer <session token>
atproto-accept-labelers: did:plc:ar7c4by46qjdydhdevvrndac;redact, did:plc:newsflagger...
```

**Lexicons are the contract that lets independent implementations interoperate.** Anyone can define a new namespace (`com.example.recipes.recipe`) and store records of that type in the same repositories, and apps beyond microblogging have done exactly that.

### 114.5.6 High level design

```mermaid
graph TB
    subgraph Users
        C1[Bluesky app]
        C2[Third-party client]
    end

    subgraph Hosting["Hosting (many operators)"]
        P1[PDS: Bluesky-hosted<br/>many shards]
        P2[PDS: self-hosted]
        P3[PDS: other provider]
    end

    ID[(PLC directory<br/>+ DNS / did:web)]

    subgraph Sync["Aggregation"]
        R[Relay<br/>crawls every PDS<br/>emits the FIREHOSE]
        J[Jetstream<br/>lightweight JSON stream]
    end

    subgraph Views["Views (anyone can run)"]
        AV[AppView<br/>indexes everything<br/>timelines, threads, counts]
        FG[Feed generators<br/>custom algorithms]
        LB[Labelers<br/>moderation services]
    end

    CDN[Image CDN]

    C1 --> P1
    C2 --> P2
    P1 -->|proxied app.bsky.* reads| AV
    P2 -->|proxied reads| AV
    P1 -.->|subscribeRepos| R
    P2 -.->|subscribeRepos| R
    P3 -.->|subscribeRepos| R
    R --> AV
    R --> J
    J --> FG
    R --> LB
    LB -->|labels| AV
    AV -->|getFeedSkeleton| FG
    AV -.->|resolve DIDs| ID
    R -.->|resolve DIDs, verify sigs| ID
    AV --> CDN
    CDN -.->|fetch blobs| P1
```

```
   clients ------------------> THEIR OWN PDS (writes, auth, blobs)
                                   |   \
                                   |    \  proxied reads (app.bsky.*)
                                   |     \-------------------------------+
                                   |                                     |
   PDS  PDS  PDS  ... (thousands)  |  com.atproto.sync.subscribeRepos    |
     \    |    /                   v                                     v
      \   |   /             +-------------+                       +-------------+
       +--+--+------------->|    RELAY    |---- firehose -------->|   APPVIEW   |
                            | crawl, verify|                      | index all   |
                            | sequence     |---> Jetstream ---+   | timelines   |
                            +-------------+                   |   | threads     |
                                   |                          |   | counts      |
                                   v                          v   +------+------+
                               LABELERS                FEED GENERATORS   |
                               (moderation)            (custom algos)    |
                                   |                          ^          |
                                   +-------- labels --------> |  <-------+
                                                       getFeedSkeleton

   IDENTITY: PLC directory / DNS, consulted by everyone to map DID -> PDS + key
```

**What each role must do, and what it must never be trusted for:**

| Role | Must | Must not be trusted to |
|---|---|---|
| PDS | Store and sign the repo, authenticate users, serve blobs | Index the network |
| Relay | Collect, verify, sequence, and rebroadcast | Alter content (signatures prevent it) |
| AppView | Index and serve views | Own the data (it can be rebuilt from the firehose) |
| Feed generator | Rank and select posts | Hydrate or moderate (the AppView does) |
| Labeler | Emit signed labels | Remove data (it can only annotate) |

**The AppView holds no authoritative data.** Everything it knows can be rebuilt by replaying the firehose or re-crawling repositories, which makes it a giant materialised view: Chapter 57's read model, at network scale.

### 114.5.7 Deep dive 1: the relay and the firehose

**The relay's job is to turn thousands of PDS event streams into one ordered stream that consumers can resume from any point.**

Each PDS exposes `com.atproto.sync.subscribeRepos`, a WebSocket stream of its own commits. The relay subscribes to every PDS it knows about (discovered via `requestCrawl` and by following identity events), verifies each commit's signature against the account's current signing key, assigns its own global sequence number, persists it, and rebroadcasts it.

**A commit event, simplified** (on the wire it is a DAG-CBOR header plus a DAG-CBOR body):

```
header:  { op: 1, t: "#commit" }
body:    {
  seq:    48213990211,                  relay-assigned, strictly increasing
  repo:   "did:plc:7iza6de2dwap2sbkpav7c6c6",
  rev:    "3l4gtnvbdzk2s",              this commit's revision (a TID)
  since:  "3l4gtk2aplc2s",              the previous revision
  commit: <CID of the signed commit>,
  ops:    [ { action: "create",
              path:   "app.bsky.feed.post/3l4gtnvbcqk2s",
              cid:    <record CID> } ],
  blocks: <CAR slice: commit + changed MST nodes + new record>,
  time:   "2026-11-28T09:14:03.402Z"
}

other event types:  #identity  (handle or DID document changed)
                    #account   (activated, deactivated, taken down)
                    #sync      (repo state reset; consumer should resync)
```

**The cursor is what makes the firehose usable.** A consumer stores the last `seq` it processed and reconnects with `?cursor=<seq>`, and the relay replays from there out of its retained window. This is Kafka's consumer offset (Chapter 53) on a WebSocket.

**A consumer must make processing idempotent and persist the cursor after the effects:**

```java
@Component
public class FirehoseConsumer implements WebSocket.Listener {

    private final FrameDecoder decoder;          // DAG-CBOR header + body
    private final RecordIndexer indexer;
    private final CursorStore cursors;           // row in PostgreSQL / Scylla
    private final CommitVerifier verifier;       // signature + MST proof
    private final AtomicLong lastSeq = new AtomicLong();
    private final ByteArrayOutputStream buffer = new ByteArrayOutputStream();

    public void start(HttpClient client) {
        long cursor = cursors.load("relay");
        URI uri = URI.create("wss://relay.example.net/xrpc/"
                + "com.atproto.sync.subscribeRepos?cursor=" + cursor);
        client.newWebSocketBuilder().buildAsync(uri, this).join();
    }

    @Override
    public CompletionStage<?> onBinary(WebSocket ws, ByteBuffer data, boolean last) {
        byte[] chunk = new byte[data.remaining()];
        data.get(chunk);
        buffer.writeBytes(chunk);
        if (!last) { ws.request(1); return null; }   // frame continues

        FirehoseEvent event = decoder.decode(buffer.toByteArray());
        buffer.reset();

        switch (event) {
            case CommitEvent c -> {
                // Verify before trusting: the relay is a pipe, not an authority.
                if (verifier.verify(c)) indexer.apply(c);   // idempotent upserts
                else metrics.counter("firehose.invalid_commit").increment();
            }
            case IdentityEvent i -> indexer.refreshIdentity(i.did());
            case AccountEvent a  -> indexer.setAccountStatus(a.did(), a.status());
            case SyncEvent s     -> indexer.scheduleResync(s.did());
            default -> { }
        }
        lastSeq.set(event.seq());
        ws.request(1);          // backpressure: ask for the next frame only now
        return null;
    }

    // Persist the cursor AFTER effects. A crash replays a few seconds of
    // events, which the idempotent indexer absorbs. Persisting BEFORE would
    // skip events on a crash, and those are silently lost forever.
    @Scheduled(fixedDelay = 1000)
    void checkpoint() { cursors.save("relay", lastSeq.get()); }
}
```

**At-least-once delivery plus idempotent processing equals effectively-once state** (Chapter 20). Every index write is keyed by the record URI, so applying the same create twice is a no-op, and applying a delete for a record that is already gone is a no-op.

**Gaps and resynchronisation.** A consumer may notice that an event's `since` does not match the `rev` it last saw for that repository, meaning it missed a commit (the relay's retention window passed, or the relay itself missed one). The fix is to fetch the full repository from the PDS with `com.atproto.sync.getRepo`, which returns a CAR file, verify it, and diff it against the index. **Every consumer needs this path, because a stream without a resync mechanism silently drifts forever.**

**The relay's own scaling problems:**

```
INBOUND:   thousands of WebSocket subscriptions to PDSes, most idle,
           a few very busy. One slow or malicious PDS must not stall others,
           so each upstream is read and rate-limited independently (Chapter 62).

ORDERING:  the global seq is assigned at the relay. Order WITHIN a repo is
           preserved (rev increases); order ACROSS repos is arrival order,
           which is all anyone needs, because repos never write to each other.

OUTBOUND:  N subscribers x full firehose bandwidth. Slow consumers are
           disconnected rather than buffered indefinitely; they resume by cursor.

STORAGE:   a retained window (hours to days) for replay, not the whole history.
```

**Early relays also stored a full mirror of every repository** so they could verify diffs against previous state. Later protocol revisions (Bluesky's "Sync v1.1" work) moved toward relays that verify commits using the proof material in each event and do not keep full repository copies, which cut the cost of running a relay substantially and made independent relays practical.

**Jetstream** is a companion service Bluesky built that consumes the firehose and re-emits it as plain JSON with optional filtering by collection or account, without the CAR blocks and signatures. It is far cheaper to consume, and it gives up verifiability, which is the right trade for a hobby feed generator and the wrong one for an AppView.

### 114.5.8 Deep dive 2: the AppView, timelines, and hydration

**The AppView turns raw records into the product.** It maintains denormalised indexes so that every screen is a small number of key lookups.

**A wide-column data model** (Bluesky has described moving its AppView from PostgreSQL to ScyllaDB as volume grew; the shapes below are illustrative, not their schema):

```sql
-- Post content, by URI. One partition per post.
CREATE TABLE posts (
    uri         text PRIMARY KEY,     -- at://did/app.bsky.feed.post/rkey
    author_did  text,
    cid         text,
    text        text,
    reply_root  text,
    reply_parent text,
    embed       blob,
    created_at  timestamp,
    indexed_at  timestamp
);

-- An author's posts, newest first: profile pages and fan-out source.
CREATE TABLE author_feed (
    author_did  text,
    rkey        text,                 -- TID, so it sorts by time
    uri         text,
    PRIMARY KEY ((author_did), rkey)
) WITH CLUSTERING ORDER BY (rkey DESC);

-- Follow edges in both directions. One write per direction (Chapter 42).
CREATE TABLE follows_by_actor   (actor text, subject text, uri text,
                                 PRIMARY KEY ((actor), subject));
CREATE TABLE followers_by_subject (subject text, actor text, uri text,
                                 PRIMARY KEY ((subject), actor));

-- Materialised home timeline. Bounded length, TTL'd.
CREATE TABLE timeline (
    owner_did   text,
    sort_at     timestamp,
    post_uri    text,
    reposted_by text,
    PRIMARY KEY ((owner_did), sort_at, post_uri)
) WITH CLUSTERING ORDER BY (sort_at DESC, post_uri ASC)
  AND default_time_to_live = 2592000;          -- 30 days

-- Like edges keyed by subject, and a counter maintained from them.
CREATE TABLE likes_by_subject (subject_uri text, actor text, like_uri text,
                               PRIMARY KEY ((subject_uri), actor));
CREATE TABLE post_counts (uri text PRIMARY KEY,
                          likes counter, reposts counter, replies counter);
```

**Indexing a like idempotently.** The counter must change exactly once per like, even if the event is replayed:

```java
@Service
public class LikeIndexer {

    private final CqlSession cql;
    private final PreparedStatement insertIfAbsent;
    private final PreparedStatement incrementLikes;

    public void onCreate(String likeUri, String actorDid, String subjectUri) {
        // Lightweight transaction: the edge is inserted only if absent.
        // A replayed event finds the edge present and changes nothing.
        ResultSet rs = cql.execute(insertIfAbsent.bind(subjectUri, actorDid, likeUri));
        if (rs.wasApplied()) {
            cql.execute(incrementLikes.bind(subjectUri));
        }
    }
}
```

**The lightweight transaction costs a Paxos round** (Chapter 46), which is expensive at 200 million likes a day. Two cheaper alternatives are common: deduplicate in the consumer using the repository `rev` (a replayed commit has a `rev` already seen for that repo), or treat counters as approximate and recount periodically from the edge table. **Counts on a social network are allowed to be slightly wrong for a few seconds; they must never drift permanently,** so a periodic reconciliation job from the edges is the real guarantee.

**Fan-out on write for the following timeline, with a deliberate cap.** Chapter 105 covers fan-out on write versus read in depth. The AT Protocol twist is that **the AppView sees every post from every account**, so it can choose either strategy centrally:

```java
@Service
public class TimelineFanout {

    private static final int HOT_ACCOUNT_FOLLOWERS = 200_000;
    private static final int MAX_FOLLOWS_FULL_DELIVERY = 5_000;

    public void onPostIndexed(Post post) {
        long followers = graph.followerCount(post.authorDid());

        // Hot authors are NOT fanned out. Their posts are merged in at read
        // time from author_feed, which costs one extra query per read and
        // saves millions of writes per post (Chapter 105's hybrid).
        if (followers > HOT_ACCOUNT_FOLLOWERS) return;

        graph.streamFollowers(post.authorDid(), 1_000).forEach(batch -> {
            List<BoundStatement> writes = new ArrayList<>(batch.size());
            for (Follower f : batch) {
                // Lossy delivery for accounts that follow enormous numbers of
                // people: they cannot read everything anyway, and delivering
                // every post to them dominates write volume.
                if (f.followsCount() > MAX_FOLLOWS_FULL_DELIVERY
                        && !sampledIn(f, post)) continue;
                writes.add(insertTimeline.bind(f.did(), post.createdAt(), post.uri(), null));
            }
            timelineWriter.executeUnlogged(writes);   // async, bounded concurrency
        });
    }

    private boolean sampledIn(Follower f, Post p) {
        double keep = (double) MAX_FOLLOWS_FULL_DELIVERY / f.followsCount();
        return Math.floorMod((f.did() + p.uri()).hashCode(), 10_000) < keep * 10_000;
    }
}
```

**The lossy branch is a real production idea:** Bluesky engineers have written about making timeline delivery deliberately lossy for accounts that follow very large numbers of users, because those few accounts generated a disproportionate share of fan-out writes and could never read their full timelines anyway. **It is a product decision disguised as an infrastructure one**, and it is the right kind: spend capacity where a human will see the result.

**Hydration is where read latency is won or lost.** A timeline is a list of post URIs. Turning it into a screen needs, per post: the post, its author's profile, counts, whether the viewer has liked or reposted it, the parent and root for replies, embedded quotes, and labels. Done naively that is ten queries per post and three hundred per page.

```java
public List<PostView> hydrate(List<String> uris, String viewerDid) {
    // Batch every lookup across the whole page, in parallel. Thirty posts
    // become seven batched queries, not three hundred sequential ones.
    var posts    = postStore.getMany(uris);
    var authors  = profileStore.getMany(distinct(posts, Post::authorDid));
    var counts   = countStore.getMany(uris);
    var viewer   = viewerState.getMany(viewerDid, uris);       // liked? reposted?
    var embeds   = postStore.getMany(quotedUris(posts));
    var labels   = labelStore.getMany(concat(uris, authorDids(posts)));
    var blocks   = graph.blockRelations(viewerDid, authorDids(posts));

    return posts.values().stream()
            .filter(p -> !blocks.hidesFrom(viewerDid, p.authorDid()))   // blocks are enforced HERE
            .map(p -> PostView.of(p, authors, counts, viewer, embeds, labels))
            .toList();
}
```

**Blocks are public records, and the AppView enforces them during hydration.** This is a weakness relative to a centralised network: a block is visible to anyone reading the firehose, and enforcement depends on every AppView implementing it.

**Threads are cheap here and expensive in ActivityPub.** Because the AppView indexed every reply from every repository, a thread view is one query on `reply_root`. On a Mastodon server, a thread contains only the replies that happened to be pushed to that server, which is Section 114.1's "14 replies here, 211 there".

### 114.5.9 Deep dive 3: custom feeds and composable moderation

**A feed generator is a service that returns a skeleton: an ordered list of post URIs.** The AppView does all the hydration, blocking, and labelling, so a feed generator can be a few hundred lines of code.

```java
@RestController
public class FeedSkeletonController {

    private final ScienceFeedIndex index;        // built from Jetstream
    private final ServiceAuthVerifier auth;      // verifies the AppView's JWT

    @GetMapping("/xrpc/app.bsky.feed.getFeedSkeleton")
    public FeedSkeleton skeleton(@RequestParam String feed,
                                 @RequestParam(defaultValue = "30") int limit,
                                 @RequestParam(required = false) String cursor,
                                 @RequestHeader(value = "Authorization", required = false) String authz) {
        // The requesting user's DID, for personalisation. Optional: many feeds
        // are the same for everyone and can be served from a cache.
        Optional<String> viewer = auth.viewerDid(authz);

        Page<IndexedPost> page = index.page(cursor, Math.min(limit, 100), viewer);
        return new FeedSkeleton(
                page.items().stream().map(p -> new SkeletonItem(p.uri())).toList(),
                page.nextCursor());          // opaque to the AppView
    }

    public record SkeletonItem(String post) {}
    public record FeedSkeleton(List<SkeletonItem> feed, String cursor) {}
}
```

**The feed is published as a record** (`app.bsky.feed.generator`) in its creator's repository, naming the service DID that serves it. Users "subscribe" by saving that record's URI in their preferences. **This is an algorithm marketplace with a ten-line contract**, and it is the protocol's clearest product advantage: Bluesky's default "Discover" feed and thousands of community feeds use the same interface.

**Composable moderation separates three things that a centralised network fuses:**

```
1. TAKEDOWN at the infrastructure layer
   A PDS or relay operator can stop hosting or relaying content that is
   illegal. This is the only layer that removes data.

2. LABELING by independent labelers
   A labeler emits signed labels: (source DID, subject URI or DID,
   label value, timestamp). It is a stream like the firehose
   (com.atproto.label.subscribeLabels). Bluesky's own moderation
   service is one labeler; anyone can run another.

3. CLIENT POLICY by the user
   The user chooses which labelers to subscribe to and what each
   label does: hide, warn, blur, or ignore. The client sends the
   chosen labelers in atproto-accept-labelers; the AppView attaches
   their labels to every view; the client applies the policy.
```

**This is Chapter 56's event-driven architecture applied to moderation:** labels are events about other events, and the decision about what to do with them is pushed to the edge, where the user's preferences live.

**The honest limitation:** labeling cannot hide a post from the firehose, and harassment can still be authored and indexed before a label arrives. Bluesky's answer is a strong default labeler plus account-level controls (blocks, reply restrictions, quote restrictions via `threadgate` and `postgate` records), not a pure marketplace.

### 114.5.10 Account migration

**Migration is the feature that justifies the whole design, and its correctness depends on the order of steps.**

```
1. Create an account on the NEW PDS, reusing the existing DID
   (the new PDS accepts it in a deactivated state).
2. Export the repo from the OLD PDS (com.atproto.sync.getRepo -> CAR)
   and import it on the new PDS. Verify the root signature.
3. Copy blobs (images) listed by com.atproto.sync.listBlobs.
4. Copy private preferences (saved feeds, muted words).
5. Update the DID document: new PDS endpoint, new signing key.
   For did:plc this is a PLC operation signed by a rotation key;
   the old PDS signs it after an email confirmation token.
6. Activate on the new PDS; deactivate on the old.
7. The relay sees an #identity event, re-resolves the DID,
   and starts crawling the new PDS. Consumers update their caches.
```

**Followers, likes, and replies do not move, because they never lived in your repository.** They are records in other people's repositories that reference your DID, and the DID did not change. That is why the whole social graph survives a move.

**And if the old PDS is gone or hostile**, a user who holds their own rotation key, plus a backup of their repo, can sign the PLC update themselves and restore from the backup. Without a backup, posts are lost but identity and graph survive, which is still strictly better than Section 114.1's outcome.

### 114.5.11 ActivityPub and Mastodon, the comparison

**ActivityPub is a W3C standard for server-to-server message passing.** Each actor has an `inbox` and an `outbox`; activities (`Create`, `Follow`, `Like`, `Announce`, `Undo`, `Delete`) are JSON-LD documents in the ActivityStreams 2.0 vocabulary, delivered by HTTP POST and signed with HTTP Signatures.

```json
{
  "@context": "https://www.w3.org/ns/activitystreams",
  "id": "https://social.example/users/alice/statuses/1131/activity",
  "type": "Create",
  "actor": "https://social.example/users/alice",
  "to": ["https://www.w3.org/ns/activitystreams#Public"],
  "cc": ["https://social.example/users/alice/followers"],
  "object": {
    "id": "https://social.example/users/alice/statuses/1131",
    "type": "Note",
    "content": "<p>Shipping the new timeline cache today.</p>",
    "attributedTo": "https://social.example/users/alice",
    "published": "2026-11-28T09:14:03Z"
  }
}
```

**Delivery is push, deduplicated per server via the shared inbox:**

```java
// Mastodon-style delivery, in Java: one POST per remote SERVER, not per
// follower, using each server's sharedInbox. Still O(servers) per post.
public void deliver(Activity activity, List<RemoteFollower> followers) {
    Map<URI, List<RemoteFollower>> byInbox = followers.stream()
            .collect(groupingBy(f -> f.sharedInbox().orElse(f.inbox())));

    byInbox.keySet().forEach(inbox ->
        deliveryQueue.enqueue(new Delivery(inbox, activity,
                RetryPolicy.exponential(Duration.ofMinutes(1), Duration.ofDays(3)))));
    // A dead server is retried for days. A post from a large account
    // creates tens of thousands of jobs, which is Section 114.1's queue.
}
```

**Identity is a URL on a server.** `@alice@social.example` is resolved through WebFinger to the actor URL `https://social.example/users/alice`. Moving servers uses a `Move` activity that redirects followers to a new actor, but the posts do not move, and if the old server vanishes without sending the `Move`, the identity and the graph go with it.

**The side-by-side:**

| Dimension | ActivityPub (Mastodon) | AT Protocol (Bluesky) |
|---|---|---|
| Model | Message passing, like email | Data publishing plus indexing, like the web |
| Distribution | Author's server pushes to follower servers | PDS publishes once; relay aggregates; views pull |
| Cost per post at origin | O(servers with followers) | O(1) |
| Identity | URL on a server (`@user@host`) | DID, with a domain handle on top |
| Portability | Followers redirect; posts stay behind | Full repo, graph, and identity move |
| Data integrity | Per-request HTTP signatures | Signed repository; any copy is verifiable |
| Global views | Not possible; each server sees its slice | Native; the AppView sees everything |
| Threads and counts | Partial per server | Complete |
| Moderation | Per server admins; defederation | Stackable labelers plus infrastructure takedowns |
| Cost to participate fully | Low: a small server is a full node | High for relay and AppView; low for PDS, feeds, labelers |
| Who must you trust | Your server admin | Your AppView and relay for reach; nobody for authenticity |
| Privacy | Followers-only and direct posts supported | All repo data public; DMs are a separate service |
| Community control | Strong: each server is a community with its own rules | Weaker at the server level; shifted to labelers and feeds |

**ActivityPub's strengths are real and this design does not have them.** A Mastodon server is a complete, self-sufficient community that can be run on a small machine; its moderators know their members; defederation lets a community refuse an entire hostile server. Small-world, community-scaled social networking is what ActivityPub does well, and its adoption by large services (Meta's Threads federates over ActivityPub) shows how general it is.

**AT Protocol's strength is the big-world experience** (global search, complete threads, accurate counts, algorithmic choice) without one company owning identity or data. **Its cost is that the indexing layer is expensive, so in practice it is concentrated**, and the decentralisation it offers is the credible ability to leave rather than a network of equal small peers. Bridges (such as Bridgy Fed) translate between the two networks, which tells you they are complements more than competitors.

### 114.5.12 Scaling and failure handling

**Scaling each role:**

```
PDS        shard by account. Bluesky runs many PDS instances behind an
           "entryway" that handles sign-up and login and routes each
           account to its PDS. A single-tenant self-hosted PDS is a
           small server with SQLite per repository.
RELAY      one ingest worker per upstream PDS; partitioned outbound
           fan-out; a bounded replay window on fast disks.
APPVIEW    partition every table by its lookup key (Chapter 42);
           separate ingest (firehose consumers) from serving; cache
           hot posts and profiles (Chapter 33); scale hydration
           horizontally because it is stateless.
FEEDS      stateless serving over a small private index; cache
           non-personalised feeds for seconds.
BLOBS      store at the PDS; serve through an image proxy + CDN
           (Chapter 32) that fetches once and resizes.
```

**Failure handling, role by role:**

| Failure | Effect | Handling |
|---|---|---|
| A PDS is down | Its users cannot write; nobody else is affected | Indexed data still served by AppViews; relay reconnects with backoff (Chapter 61) |
| A PDS is malicious, sends forged commits | None, if verified | Relay and consumers check signatures against the DID's key |
| A PDS floods the relay | Could starve other upstreams | Per-upstream rate limits and account limits (Chapter 62) |
| The relay is down | No new events reach views | Views serve stale data; consumers resume by cursor; other relays exist |
| A consumer falls behind the retention window | Missed events | Detect via `since`/`rev` mismatch; resync repo via `getRepo` |
| AppView index corrupted | Wrong views | Rebuild from firehose and repo backfill; the AppView is derived data |
| AppView shard overloaded by a viral post | Hot partition on counts | Cache counts; split counters; serve slightly stale counts |
| PLC directory unavailable | New resolutions fail | Cached DID documents keep working; resolution is cache-heavy by design |
| A user's PDS is hostile | User locked out | Rotation key override within the recovery window; migrate from backup |
| A labeler is wrong or malicious | Bad labels | Users unsubscribe; labels never delete data |

**The overarching property: every failure is contained to its role.** A PDS outage affects writes for its own users. An AppView outage affects reads for its clients, who can point at another AppView. And because the AppView is derived data, the worst failure there is a rebuild, not data loss.

## 114.6 Architecture Diagram

```mermaid
graph LR
    U[User app] -->|1. createRecord| P[PDS<br/>signed repo<br/>MST + commits]
    P -->|2. #commit on subscribeRepos| R[Relay<br/>verify, sequence,<br/>rebroadcast]
    ID[(DID registry<br/>PLC / did:web)] -.->|key + endpoint| R
    R -->|3. firehose, cursor| A[AppView ingest]
    A --> IDX[(Indexes<br/>posts, graph, timelines,<br/>counts, threads)]
    R --> JS[Jetstream JSON]
    JS --> F[Feed generator]
    R --> L[Labeler]
    L -->|signed labels| A
    U2[Follower app] -->|4. getTimeline via own PDS| P2[Follower's PDS]
    P2 -->|proxied, service JWT| AS[AppView serving]
    AS --> IDX
    AS -->|getFeedSkeleton| F
    AS -->|5. hydrated, labelled view| P2
```

```
 AUTHOR                                              FOLLOWER
   |                                                    ^
   | 1 createRecord                                     | 5 hydrated view
   v                                                    |
 [PDS] signs commit (MST root)                    [follower's PDS]
   |                                                    ^   | 4 getTimeline
   | 2 #commit (subscribeRepos)                         |   v   (proxied)
   v                                                    | [APPVIEW serving]
 [RELAY] verify sig via DID doc --> [PLC / DNS]         |    |   |    \
   |     assign global seq                              |    |   |     \ getFeedSkeleton
   | 3 firehose (resume by cursor)                      |    |   |      v
   +-------------------> [APPVIEW ingest] --> [INDEXES] <----+   |   [FEED GENERATOR]
   +--> [JETSTREAM json] ---------------------------------------------^
   +--> [LABELER] --- signed labels ---> attached to views ----+

 Writes: O(1) at the author's PDS.  Fan-out: inside the AppView only.
 Authenticity: verified from signatures, never from trust in the pipe.
```

## 114.7 Request Flow

```mermaid
sequenceDiagram
    participant A as Author app
    participant P as Author PDS
    participant R as Relay
    participant V as AppView
    participant F as Follower app
    participant FP as Follower PDS

    A->>P: POST createRecord (app.bsky.feed.post)
    P->>P: write record, update MST, sign commit (rev N)
    P-->>A: 200 {uri, cid, rev}
    P->>R: #commit seq=local, blocks, ops
    R->>R: verify signature with DID signing key
    R->>V: #commit seq=48213990211
    V->>V: index post (idempotent on URI)
    V->>V: fan out to followers' timelines (skip if hot author)
    Note over V: post is now readable, typically within a second or two

    F->>FP: GET getTimeline
    FP->>V: proxied with service JWT (viewer DID)
    V->>V: read timeline partition + merge hot authors
    V->>V: hydrate: posts, profiles, counts, viewer state, labels, blocks
    V-->>FP: 30 PostViews + cursor
    FP-->>F: timeline

    Note over V,R: AppView restarts
    V->>R: subscribeRepos?cursor=48213990100
    R-->>V: replay from 48213990100
    Note over V: replayed events are no-ops (idempotent writes)
```

1. **The author's app writes only to the author's PDS,** which commits and signs locally and returns immediately.
2. **The PDS publishes one event.** It never contacts followers or their servers.
3. **The relay verifies and sequences,** so every consumer sees one ordered stream with resumable cursors.
4. **The AppView does all fan-out internally,** choosing push for normal accounts and pull for hot ones.
5. **Reads go through the follower's own PDS,** which proxies to the AppView with the viewer's identity, and the AppView returns a fully hydrated, labelled, block-filtered view.
6. **Restarts replay from a cursor** and are absorbed by idempotent indexing.

## 114.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| DID | Permanent account identifier | Tied to a host (did:web on a lapsed domain) | did:plc with user-held rotation keys |
| Handle | Human-readable name | Spoofed by a DID doc claiming any domain | Bidirectional verification |
| PLC directory | Ordered log of DID operations | Withholding or misordering operations | Signed ops, public audit log, recovery window |
| Repository (MST) | Signed per-user record store | Tampering in transit | Root CID signed; consumers verify |
| PDS | Hosting, auth, blobs | Outage or hostility | Migration; backups; graph lives elsewhere |
| Relay | Aggregation into one stream | Slow consumers, hostile upstreams | Cursor replay, disconnect laggards, per-upstream limits |
| Firehose cursor | Resumable position | Saved before effects, losing events | Save after effects; idempotent indexing |
| Resync path | Repairs gaps | Absent, so the index drifts | `since`/`rev` check, `getRepo` backfill |
| AppView indexes | Every product view | Hot partitions; counter drift | Hybrid fan-out; periodic recount from edges |
| Hydration | Turns URIs into views | N+1 queries per page | Batch all lookups per page in parallel |
| Feed generator | Custom ranking | Slow or down | AppView timeout and error to the client; other feeds unaffected |
| Labeler | Moderation signals | Wrong labels | User-chosen subscriptions; labels annotate only |
| Image proxy + CDN | Blob delivery | Fetch stampede on PDS | Fetch once, cache at the edge |

## 114.9 Production Example

**Bluesky itself is the production example**, and its public engineering record covers most of this chapter. The protocol specification at atproto.com documents DIDs, repositories, the MST, Lexicon, XRPC, and the event stream. Bluesky runs its own users across many PDS instances behind an entryway service, which lets it scale hosting horizontally while still letting any user move to an independent PDS; federation with independent PDSes opened in 2024.

**The relay has been redesigned as the network grew.** Bluesky has published its work on reducing the cost of running a relay, including the protocol changes that allow a relay to verify commits without holding a full copy of every repository, and has encouraged independent relays. **Jetstream** was released as a cheaper, JSON-encoded consumer stream for developers who do not need verification.

**The AppView's storage migration** from PostgreSQL to a ScyllaDB-based design is a textbook instance of Chapter 38: a relational database served the early product well, and the dominant access patterns (partitioned timelines, edge lists, counters) fit a wide-column store better at scale. Bluesky engineers have also written publicly about timeline fan-out, including the deliberately lossy delivery for accounts that follow huge numbers of users.

**Rapid growth events tested the design.** Bluesky saw several sudden sign-up surges, most notably in late 2024, and the architecture's separation of roles is what let them scale ingestion, hosting, and serving independently.

**On the ActivityPub side, Mastodon** is the reference implementation: Ruby on Rails, PostgreSQL, Redis for home timelines, and Sidekiq queues for federated delivery with retries over days. Its documented behaviour (shared inbox delivery, `Move` for account migration, domain blocks for defederation) and its well-known link-preview stampede are the production basis for Section 114.1. **Meta's Threads** adopting ActivityPub federation shows the protocol is viable for a very large service, at least on the publishing side.

## 114.10 Advantages

- **Portable identity:** handle, DID, followers, and posts survive a change of host.
- **O(1) publishing cost at the origin,** independent of follower count.
- **Verifiable data:** any copy of a record can be checked against the author's key, so pipes need not be trusted.
- **Global views** (complete threads, accurate counts, network-wide search) are native.
- **Algorithmic choice:** anyone can publish a feed with a tiny API.
- **Composable moderation:** independent labelers, chosen by users.
- **Every AppView is rebuildable** from the firehose, so view-layer failures are recoverable.
- **Open schemas (Lexicon)** let new applications share the same identity and repositories.

## 114.11 Limitations

- **The relay and AppView are expensive,** so in practice few operators run them and the network depends on them.
- **All repository data is public,** including likes, follows, and blocks; private content needs separate systems.
- **Deletion is advisory beyond your PDS:** a delete event propagates, but consumers that already copied a record may keep it.
- **The PLC directory is a centralised component,** mitigated by signatures and audit, not eliminated.
- **Moderation reaches content after it is published,** and labels annotate rather than remove.
- **Community-level control is weaker** than on a Mastodon server with its own moderators and rules.
- **Protocol complexity is high:** DIDs, MSTs, CAR files, DAG-CBOR, and Lexicon are a lot for a new implementer.

## 114.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Separate PDS from AppView | O(1) publish; global views; portability | Expensive centralised indexing layer | Back to O(servers) push and partial views |
| DID instead of host URL | Identity survives host changes | A resolution step and a registry | Identity dies with the server |
| Signed MST repositories | Verifiable copies, efficient diffs, export | Implementation complexity | Must trust every relay and cache |
| Public firehose | Anyone can build on the full network | No privacy for repo data; bandwidth cost | Data locked inside one company |
| Fan-out on write in the AppView | Fast timeline reads | Write amplification; hot accounts | Expensive reads for every user |
| Lossy fan-out for huge followers | Large write savings | A few users miss some posts | Write volume dominated by a few accounts |
| Labelers instead of central moderation | User choice; independent policy | Harmful content exists before labels | One company decides for everyone |
| Feed generator skeletons | Trivial to build a feed | AppView must hydrate for all feeds | Every feed reimplements hydration |
| ActivityPub push model | Small servers are complete nodes; community control | O(servers) delivery; partial views; weak portability | Requires large shared indexers |

**The central trade:** ActivityPub makes every participant small and complete, and accepts that nobody sees the whole network. AT Protocol makes publishing cheap and global views complete, and accepts that seeing the whole network costs serious infrastructure, which few will pay for. **Neither removes the cost of global views; they choose who pays it and what happens when nobody does.**

## 114.13 Common Mistakes

- **Referencing handles instead of DIDs** in stored data, so a handle change breaks links.
- **Trusting a DID document's handle claim** without the DNS or HTTPS check in the other direction.
- **Trusting the relay** instead of verifying commit signatures against the DID's key.
- **Saving the firehose cursor before applying effects,** losing events on a crash.
- **Non-idempotent indexing,** so replays double-count likes and followers.
- **No resync path,** so a consumer that misses events drifts forever.
- **Storing counts at the source** instead of deriving them from edges in each user's own repo.
- **Fanning out every post on write,** including from accounts with millions of followers.
- **Per-post N+1 hydration,** turning a timeline into hundreds of queries.
- **Treating deletes as guaranteed erasure** across third-party consumers.
- **Building a feed generator that hydrates** instead of returning a skeleton.
- **Assuming ActivityPub is simply worse:** it is a different trade, and it wins for community-scale networks.

## 114.14 Interview Questions

1. Why does an ActivityPub server's cost per post grow with its followers' server count, and why does a PDS's not?
2. What is the difference between a handle and a DID, and why does every record reference the DID?
3. How is a handle verified, and what attack does the bidirectional check prevent?
4. Why is a like stored in the liker's repository rather than on the post?
5. What does the Merkle Search Tree give you that a plain key-value store would not?
6. How does a firehose consumer survive a crash without losing or double-counting events?
7. How do you detect and repair a gap in the firehose for one repository?
8. How would you build the following timeline in the AppView, and how do you treat accounts with millions of followers?
9. Why can a custom feed be a few hundred lines of code?
10. How does composable moderation work, and what can it not do?
11. Walk through account migration. Why do followers survive it?
12. What is centralised in this design, and how is the damage each central piece can do limited?
13. When would you choose ActivityPub over AT Protocol?

## 114.15 Production Best Practices

- **Key everything by DID and record URI;** treat handles as display data only.
- **Verify handles bidirectionally** and cache the result with a short TTL.
- **Verify every commit signature** at the first consumer that matters, never trusting the pipe.
- **Persist the firehose cursor after effects** and make every index write idempotent on the record URI.
- **Build the resync path on day one:** `since`/`rev` gap detection plus full-repo backfill.
- **Derive counts from edges** and reconcile them periodically; accept seconds of staleness, never permanent drift.
- **Use hybrid fan-out:** push for normal accounts, pull for hot ones, and consider sampling for accounts that follow huge numbers.
- **Batch hydration across the whole page** and run lookups in parallel.
- **Enforce blocks and labels in hydration,** so every feed and view inherits them.
- **Serve blobs through a fetch-once image proxy and CDN,** never letting viewers hit PDSes directly.
- **Rate-limit per upstream PDS at the relay** so one host cannot starve the rest.
- **Encourage users to hold a rotation key and a repo backup;** portability you cannot exercise when the host is gone is not portability.
- **Treat the AppView as rebuildable,** and rehearse a rebuild from the firehose before you need one.

## 114.16 Summary

Section 114.1's network failed because one box, the home server, was simultaneously the user's identity, the store of their posts, the engine delivering them to followers, and the only view of the network they would ever get. A popular post cost tens of thousands of deliveries and an hour of queueing; a closed server took hundreds of thousands of identities with it; and threads, counts, and search were partial everywhere because no component saw everything.

**The AT Protocol unbundles those roles.** Identity is a DID that no host owns, with a domain-name handle layered on top and verified in both directions. Each user's data lives in a signed repository, a Merkle Search Tree of typed records whose root commits to everything, so any copy can be verified without trusting where it came from. Every user writes only to their own repository: likes and follows are records in the liker's and follower's repos, which is why the graph survives when someone moves. A PDS hosts repositories and publishes each commit once; a relay aggregates every PDS into one sequenced, resumable firehose; and AppViews consume it to build every product view as a giant, rebuildable materialised index.

**The hard engineering lives in three places.** The firehose demands the discipline of any event stream: verify, process idempotently, save the cursor after effects, and have a resync path for gaps. The AppView carries all the fan-out and hydration, where Chapter 105's hybrid push and pull applies, hot accounts are merged at read time, accounts following enormous numbers may receive lossy delivery, and a timeline page is hydrated in a handful of batched queries rather than hundreds. And the open edges, feed generators that return skeletons and labelers that emit signed annotations, turn ranking and moderation into competitive markets with a very small interface.

**Compared with ActivityPub, the trade is clear.** Mastodon-style federation makes every server a complete, community-scaled node that costs little to run, at the price of O(servers) delivery, partial views, and identities that belong to a host. Bluesky's design makes publishing O(1) and global views complete, at the price of expensive indexing infrastructure that few will run and fully public data. **The practical decentralisation it offers is the credible ability to leave**, with your identity, graph, and posts intact, which is exactly what the users of Section 114.1's closed server did not have.

## 114.17 Quick Revision Notes

- **Roles:** DID (identity), PDS (hosting), relay (firehose), AppView (indexes), feed generators, labelers.
- **Handle = mutable domain name. DID = permanent ID.** Store DIDs, display handles.
- **Handle verification is bidirectional:** DNS TXT `_atproto.` or `/.well-known/atproto-did`, plus `alsoKnownAs` in the DID doc.
- **did:plc:** signed operations, rotation keys, a recovery window, a public audit log.
- **Repository = signed Merkle Search Tree** of records keyed `collection/TID`. Exportable as a CAR file.
- **Each user writes only their own repo.** Likes and follows live with the actor, so counts are derived.
- **Publishing is O(1) at the PDS;** fan-out happens once, inside the AppView.
- **Firehose:** `subscribeRepos`, global `seq`, resume with `cursor`. Verify signatures. Idempotent indexing. **Cursor saved after effects.**
- **Gaps:** detect with `since`/`rev`, repair with `getRepo`.
- **Timelines:** hybrid fan-out; hot authors pulled at read time; lossy delivery for mega-followers.
- **Hydration:** batch every lookup per page; enforce blocks and labels here.
- **Feeds return skeletons (URIs);** the AppView hydrates.
- **Moderation:** takedown at infrastructure, labels from chosen labelers, policy in the client.
- **ActivityPub:** push to inboxes, O(servers) per post, identity is a host URL, partial views, strong community control.

## 114.18 Mini Quiz

1. An account with 2 million followers on 40,000 servers posts. What does it cost the origin under ActivityPub and under AT Protocol?
2. Why does every stored record reference a DID rather than a handle?
3. Why are likes stored in the liker's repository?
4. A firehose consumer saves its cursor, then crashes before indexing the batch. What happens?
5. How does the AppView know it has missed an event for one repository?
6. Why can a relay not forge or alter a post?
7. A user's PDS disappears overnight. What survives?
8. When is ActivityPub the better choice?

**Answers**

1. Under ActivityPub, the origin server must deliver the activity to every remote server that hosts at least one follower, so with shared inboxes that is about forty thousand signed HTTP POSTs, each retried for days if the receiver is down, and every receiving server may then fetch link previews or media from the origin or a third party. Under AT Protocol, the author's PDS writes the record, signs one commit, and emits one event on its stream, which the relay picks up; the cost at the origin is constant. The fan-out still happens, two million timeline inserts, but it happens once inside the AppView, which can choose to skip it entirely for hot accounts and merge their posts at read time. The total work moves from many small servers to one large indexer, where it can be amortised and optimised.

2. Because handles are mutable and DIDs are not. A handle is a domain name, which a user may change for branding, lose when a domain lapses, or swap when moving to their own domain. If follows, likes, replies, and blocks referenced the handle, every handle change would break the social graph and every link to the user's content. The DID is the permanent account key, resolved to a current handle, PDS endpoint, and signing key through the DID document, so references remain valid across handle changes and host changes. This is the same principle as using a surrogate primary key rather than a natural key that might change.

3. Because the protocol's rule is that each account writes only to its own repository, which gives every repository exactly one writer, no cross-account transactions, and no write conflicts. If a like were stored on the post, the post author's PDS would have to accept writes from arbitrary other users, which breaks the single-signer model and the verifiability of the repository. Storing it with the liker also means the like moves with the liker and survives the post author's migration, since it references the post by URI. The consequence is that like counts are not stored anywhere authoritative; an indexer derives them by aggregating like records across all repositories, which is precisely the AppView's job.

4. The events in that batch are lost to that consumer, silently and permanently, because on restart it resumes from the saved cursor, which is past them. The relay will not resend them and nothing signals the gap except a later `since`/`rev` mismatch for affected repositories, if the consumer checks. The correct order is the reverse: apply effects first, then save the cursor. A crash then replays a few seconds of events that were already applied, and idempotent writes keyed by record URI make those replays harmless. This is the same at-least-once plus idempotency principle as a Kafka consumer committing offsets after processing.

5. Each commit event carries both the repository's new revision (`rev`) and the revision it was built on (`since`). The AppView records the last revision it indexed for every repository. If an incoming event's `since` does not equal the stored revision, at least one commit for that repository was missed, perhaps because the consumer was down longer than the relay's retention window or the relay itself missed an event. The repair is to fetch the full repository from its PDS with `getRepo`, verify the signed root, and reconcile the index against the repository's actual contents, adding missing records and removing deleted ones.

6. Because every commit is signed by the account's signing key, whose public half is in the DID document, and the signature covers the root CID of the Merkle Search Tree, which in turn commits to every node and record by hash. Altering a single byte of a post changes its CID, which changes the hashes up the tree to the root, which invalidates the signature. A consumer that resolves the DID and checks the signature detects the tampering. The relay can drop or delay events, which consumers handle with resync, but it cannot fabricate or modify content without detection.

7. The identity survives, because the DID is not owned by the PDS, and the social graph survives, because follows, likes, and replies referencing the user live in other people's repositories. If the user holds a rotation key, they can sign a PLC operation pointing their DID at a new PDS; if they had a repository backup, they import it and their posts return. Without a backup, the posts themselves are lost from the source, though AppViews may still hold indexed copies. Compared with Section 114.1's closed Mastodon server, where the identity and graph also disappeared, this is the core benefit of the design.

8. When the goal is community-scaled social networking where each community wants its own rules, moderators, and infrastructure, and where running a complete node on a small budget matters more than global views. A Mastodon server is self-sufficient: it needs no relay or global indexer, it supports followers-only and direct posts, and its administrators can defederate a hostile server outright. It is also the established standard with wide interoperability across services. The cost is accepted knowingly: partial threads and counts, delivery cost growing with followers' servers, and identities tied to hosts.

## 114.19 Hands-on Exercise

**Part 1: resolve identities.** Write a resolver that takes a handle, resolves it via DNS TXT and the well-known HTTPS path, fetches the DID document, and verifies the handle in both directions. Test it against a handle you control and against a DID document that falsely claims a domain.

**Part 2: consume the firehose.** Connect to a public relay's `subscribeRepos` (or Jetstream first, for simplicity), decode commit events, and count records per collection per minute. Persist the cursor after processing, kill the process mid-stream, and confirm it resumes without gaps.

**Part 3: verify a commit.** Using an AT Protocol library, verify the signature on received commits against the signing key in each DID document. Corrupt one record byte in a captured event and confirm verification fails.

**Part 4: build an idempotent indexer.** Index posts and likes into PostgreSQL or Cassandra keyed by URI. Replay the same hour of events twice and confirm like counts do not change on the second pass.

**Part 5: detect and repair a gap.** Track `rev` per repository, deliberately drop events for one account, detect the `since` mismatch, and repair by fetching the repository with `getRepo`.

**Part 6: write a feed generator.** Build a feed that selects posts matching a topic from Jetstream, serve `getFeedSkeleton` from Spring Boot, publish its generator record, and subscribe to it from a client.

**Part 7: simulate fan-out.** Generate a follower graph with a power-law distribution and compare write volume for pure fan-out on write, hybrid with a hot-author threshold, and hybrid plus lossy delivery for accounts following more than 5,000.

**Part 8: compare with ActivityPub.** Run two small Mastodon (or GoToSocial) instances, follow across them, and observe delivery jobs, shared inbox use, and what a thread looks like on each side when replies come from a third server.

## 114.20 Further Reading

- The AT Protocol specification at atproto.com: identity, DIDs and handles, repositories and the Merkle Search Tree, Lexicon, XRPC, the event stream, and the sync specification.
- Kleppmann, Frazee, Gold, Graber, Holmgren, Ivy, Johnson, Newbold, Volpert, *Bluesky and the AT Protocol: Usable Decentralized Social Media* (2024), the paper describing the architecture and its design rationale.
- The Bluesky engineering blog and developer documentation on relays, Jetstream, federation, custom feeds, and labelers (including the Ozone moderation tool).
- The DID PLC method specification, for rotation keys, operation signing, and the recovery window.
- W3C ActivityPub and ActivityStreams 2.0 recommendations; the Mastodon documentation on federation, WebFinger, HTTP Signatures, and account migration.
- Auvolat and Taïani, *Merkle Search Trees: Efficient State-Based CRDTs in Open Networks* (2019), the origin of the MST.
- Chapter 105 for fan-out on write versus read, Chapter 53 for consumer offsets, Chapter 20 for idempotency, Chapter 57 for read models, Chapter 38 and Chapter 42 for the storage choices, Chapter 62 for per-upstream rate limits, and Chapter 104 for the Instagram-style centralised design this chapter contrasts with.

---

**Next chapter: Chapter 115, Spotify.** Streaming a catalogue of over a hundred million tracks to hundreds of millions of listeners: how audio reaches the device in a few hundred milliseconds, why counting a play correctly is a financial problem, and how personalisation is computed offline and served in milliseconds.
