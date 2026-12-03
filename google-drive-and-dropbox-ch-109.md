# Chapter 109: Google Drive and Dropbox

## 109.1 Problem Statement

A file sync product has 30 million users and a desktop client that keeps a folder identical on every device a user owns. It worked well in beta, with a few thousand users storing documents. At scale, five things go wrong.

**A video editor saves a 1.5 GB project file in which a few kilobytes changed, and the client uploads all 1.5 GB.** On a 20 Mbps uplink that takes ten minutes. She saves every five minutes, so her uplink is saturated all day and her household's video calls break up.

**Twelve million desktop clients ask the server "has anything changed?" every 30 seconds.** That is 400,000 requests per second, and 99.7 percent of them return "no". The metadata database runs at 80 percent CPU serving answers that carry no information.

**Two colleagues edit the shared budget spreadsheet offline on the same train.** Both reconnect at the station. The second upload overwrites the first, and three hours of one person's work disappears without any message to either of them. The support ticket arrives a week later, after the version history that could have recovered it has been pruned.

**An administrator renames a top-level shared folder containing 240,000 files.** The metadata store keys every file by its full path, so the rename rewrites 240,000 rows in one transaction. It holds locks for nine minutes, and during that time every member's client sees a folder that is half renamed.

**And 38 percent of the stored bytes are duplicates:** the same installers, the same PDFs, the same photos saved into three folders, and fifty nearly identical versions of every large file, each stored in full.

**File sync looks like upload and download. It is a replication problem in which every device is a replica, any replica can be offline for days and accept writes while it is, and the system must converge without ever losing a user's work.**

## 109.2 Why This Problem Exists

**Files are large and edits are small.** Most saves change a small fraction of a file, but the file system reports only "this file changed". Without a way to find which bytes changed, every save costs the whole file.

**Change notification has an asymmetry.** Changes are rare per client and clients are many, so asking repeatedly is almost entirely wasted work. The server knows when something changes; the client does not.

**Offline editing makes concurrent writes normal, not exceptional.** A laptop on a plane is a replica partitioned from the rest of the system (Chapter 14), accepting writes. When it reconnects, the system has exactly the multi-leader conflict problem of Chapter 45, with a human's work at stake in every conflict.

**Paths are not identity.** A path describes where a file is now. Using it as the key means every rename or move of a folder changes the key of everything beneath it.

**And content repeats.** Across millions of users and many versions per file, the same bytes are stored again and again. A system that stores files as opaque blobs cannot notice.

## 109.3 Real World Analogy

A family keeping one recipe binder in sync across three kitchens: their own, the grandparents', and the holiday cottage.

**Copying the whole binder after every change** is Section 109.1's 1.5 GB upload. Instead the family numbers the pages, and after a change they post only the pages that changed. **That is chunking.** If they number pages by where a recipe falls in the binder, inserting one new recipe at the front renumbers every page and the whole binder looks changed. **If they mark page breaks at the start of each recipe instead,** inserting one recipe changes only the pages around it. That is the difference between fixed-size chunking and content-defined chunking.

**The family keeps a logbook:** "entry 41: Grandma added the plum cake; entry 42: renamed 'Soups' to 'Winter Soups'". Each kitchen remembers the last entry it has read. **That is the journal and the cursor.** A kitchen that has been closed all winter reads from entry 17 onward and is up to date, without comparing every page.

**Phoning each kitchen every half hour to ask "anything new?"** is polling. **Having the logbook keeper call when there is a new entry** is push notification, and it does not matter if a call is missed, because the next call or a visit to the logbook catches everything up.

**Two people annotating the same recipe while snowed in at different houses** is a conflict. The family does not pick one at random and burn the other. **They keep both copies, labelled with who made them,** and someone decides later. That is the conflicted copy.

**And the binder's "Soups" section is identified by a tab, not by the words written on it.** Renaming the tab to "Winter Soups" does not require rewriting every page. That is identifying files by ID rather than path.

## 109.4 Simple Explanation

**A sync service splits files into chunks identified by their content hash, stores each unique chunk once, records each file version as a list of chunk hashes in a metadata journal, and tells clients when the journal changes so they can fetch only what they lack.**

Four ideas carry the whole design:

```
1. CHUNKS BY CONTENT HASH
   file -> chunks (content-defined boundaries) -> SHA-256 of each
   a file version = ordered list of chunk hashes
   upload = send only the chunks the server does not have

2. METADATA JOURNAL
   every change in a namespace gets the next journal number
   a client's position = a cursor (namespace, journal number)
   "what changed since my cursor?" is one indexed range scan

3. NOTIFICATIONS ARE HINTS
   a long poll or socket says "something changed"
   the journal says what; a missed hint costs latency, not data

4. CONFLICTS KEEP BOTH
   every commit names the revision it was based on
   if that is no longer current, the server keeps BOTH versions
   and the second becomes "Name (Aisha's conflicted copy).ext"
```

**Each idea fixes one of Section 109.1's failures:**

| Failure | Fix |
|---|---|
| 1.5 GB upload for a small edit | Content-defined chunks; upload only new chunks |
| 400,000 polling requests per second | Long poll on a notification tier, cursor-based catch up |
| Silent overwrite of offline work | Optimistic concurrency on revision; conflicted copy |
| 240,000-row rename | Files identified by ID; a rename is one row |
| 38 percent duplicate bytes | Content-addressed chunks stored once |

## 109.5 Technical Deep Dive

### 109.5.1 Requirements

**Functional requirements**

- Upload, download, and delete files and folders of any size (up to tens of GB per file).
- Keep a folder in sync across a user's devices: desktop, mobile, web.
- Work offline and reconcile on reconnect.
- Share folders with other users and teams; changes propagate to all members.
- Keep version history and restore deleted files for a retention period.
- Never lose a user's edit silently. A conflict must produce a visible result.

**Non-functional requirements** (Chapter 6)

| Property | Target | Notes |
|---|---|---|
| **Durability** | 11 nines for committed file content | A lost file is the one unforgivable failure (Chapter 12) |
| **Metadata consistency** | Strongly consistent per namespace | Two clients must agree on the order of changes |
| **Convergence** | All online devices converge within seconds of a change | Eventual, with a short bound (Chapter 18) |
| **Bandwidth efficiency** | Upload proportional to changed bytes | The client's uplink is the scarcest resource |
| **Availability** | 99.9 percent for sync, higher for downloads | Clients work offline, so brief sync outages are tolerable |
| **Notification latency** | Under 5 seconds p95 | Users notice when a file saved on one machine is missing on another |

**Note the split.** File content needs extreme durability but can be eventually visible; metadata needs strong ordering within a namespace but is small. That split decides the architecture: **a block store optimised for durability and cost, and a metadata store optimised for transactional ordering.**

### 109.5.2 Back of the envelope estimates

Using Chapters 75 to 79. 50 million registered users, 15 million daily active, 12 million desktop clients connected at peak.

**Storage (Chapter 77):**

```
average stored per user          15 GB
logical total                    50 M x 15 GB         = 750 PB
dedup (versions, copies, common files) saves ~25%     -> ~560 PB unique
erasure coded at 1.4x (Chapter 110)                   -> ~790 PB raw
```

**Metadata:**

```
average files per user           3,000
file nodes                       50 M x 3,000         = 150 billion
bytes per node row + indexes     ~800 bytes
node metadata                    150 B x 800 B        = ~120 TB
versions kept (avg 3 per file)   + block lists        -> several hundred TB

-> far beyond one database: shard by namespace (Chapter 42)
```

**Chunk index:**

```
average chunk size               4 MB (content-defined, Section 109.5.6)
unique chunks                    ~560 PB / 4 MB       = ~140 billion
  (small files are one chunk each, so the real count is higher)
index entry: hash (32 B) + location + size + refs     ~80 bytes
chunk index                      ~140 B x 80 B        = ~11 TB
```

**Write rate (Chapter 76):**

```
file changes per DAU per day     30
commits per day                  15 M x 30            = 450 M
average                          450 M / 86,400       = ~5,200 per second
peak (3x, working hours overlap)                      = ~15,600 per second
```

**Upload bandwidth (Chapter 79):**

```
new bytes per commit after chunking and dedup   ~1 MB average
daily upload                     450 M x 1 MB        = 450 TB per day
average                          450 TB x 8 / 86,400 = ~42 Gbps
peak                                                  = ~125 Gbps

without chunking, average bytes per commit ~ the full file size
(~25 MB average for changed files) -> ~25x more, ~1 Tbps at peak
```

**Notification connections:**

```
12 M concurrent long polls or sockets
~50,000 per notification server (memory for buffers, conservative)
-> ~240 servers, plus headroom for a zone failure

polling instead, every 30 s: 12 M / 30 = 400,000 requests/s to metadata
long poll, re-armed every 90 s: 12 M / 90 = 133,000/s to a cheap tier,
  and ZERO metadata reads unless something actually changed
```

**The numbers say where the hard parts are.** Storage is large but conventional (Chapter 110). The metadata store is the hard part: 150 billion rows, 15,000 strongly ordered commits per second, and range scans for every client catching up.

### 109.5.3 APIs

Seven endpoints carry the sync protocol.

```
POST /v1/blocks/check          which of these hashes does the server lack?
PUT  /v1/blocks/{sha256}       upload one chunk (idempotent by hash)
GET  /v1/blocks/{sha256}       download one chunk
POST /v1/files/commit          create or update a file from a list of hashes
POST /v1/files/move            move or rename by node ID
GET  /v1/changes?cursor=...    journal entries after a cursor
GET  /v1/changes/wait?cursor=  long poll: returns when something changes
```

**A commit names its base revision.** That single field is what makes conflicts detectable:

```http
POST /v1/files/commit
Idempotency-Key: 4c1e9b7a-...-device42-op981
Content-Type: application/json

{
  "nsId": 88231,
  "nodeId": 5501273,
  "parentRev": 14,
  "size": 1610612736,
  "blocks": [
    "9f86d081884c7d65...", "60303ae22b998861...", "fd61a03af4f77d87...",
    "a4e624d686e03ed2...", "2c26b46b68ffc68f..."
  ],
  "clientModifiedAt": "2026-12-03T09:41:07Z"
}
```

Three possible responses:

```json
{ "status": "need_blocks", "missing": ["fd61a03af4f77d87..."] }
```
```json
{ "status": "committed", "nodeId": 5501273, "rev": 15, "journalId": 1048213 }
```
```json
{ "status": "conflict", "currentRev": 15,
  "conflictCopy": { "nodeId": 5501901, "name": "Budget (Aisha's conflicted copy 2026-12-03).xlsx" } }
```

**The commit is idempotent by key** (Chapter 20). A client that loses the response and retries gets the same result rather than a second version or a spurious conflict against its own first attempt.

### 109.5.4 Data model

**The organising unit is the namespace:** a user's private root, or a shared folder. Every namespace has its own journal, and **everything in a namespace lives on one metadata shard,** so a commit is a single-shard transaction.

```sql
CREATE TABLE namespace (
    ns_id            BIGINT PRIMARY KEY,
    kind             TEXT NOT NULL CHECK (kind IN ('USER_ROOT', 'SHARED')),
    owner_id         BIGINT NOT NULL,
    next_journal_id  BIGINT NOT NULL DEFAULT 1     -- the per-namespace sequence
);

-- Files and folders are identified by node_id. The path is NOT stored;
-- it is derived by walking parent_id. A rename or move touches one row.
CREATE TABLE file_node (
    ns_id        BIGINT NOT NULL,
    node_id      BIGINT NOT NULL,
    parent_id    BIGINT,                           -- NULL for the namespace root
    name         TEXT   NOT NULL,
    is_dir       BOOLEAN NOT NULL,
    rev          BIGINT NOT NULL,                  -- increments on every change
    size         BIGINT,
    deleted      BOOLEAN NOT NULL DEFAULT false,
    PRIMARY KEY (ns_id, node_id)
);

-- One live name per folder, compared case-insensitively, because macOS
-- and Windows clients cannot hold "Budget.xlsx" and "budget.xlsx" side by side.
CREATE UNIQUE INDEX uq_live_name
    ON file_node (ns_id, parent_id, lower(name)) WHERE NOT deleted;

CREATE TABLE file_version (
    ns_id        BIGINT NOT NULL,
    node_id      BIGINT NOT NULL,
    rev          BIGINT NOT NULL,
    size         BIGINT NOT NULL,
    blocks       BYTEA[] NOT NULL,                 -- ordered SHA-256 hashes
    device_id    BIGINT NOT NULL,
    created_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (ns_id, node_id, rev)
);

-- The journal: the ordered log every client follows.
CREATE TABLE journal (
    ns_id        BIGINT NOT NULL,
    journal_id   BIGINT NOT NULL,
    node_id      BIGINT NOT NULL,
    op           TEXT   NOT NULL,                  -- CREATE, UPDATE, MOVE, DELETE
    rev          BIGINT NOT NULL,
    PRIMARY KEY (ns_id, journal_id)
);

-- Which namespaces a user sees, and where they are mounted.
CREATE TABLE mount (
    user_id      BIGINT NOT NULL,
    ns_id        BIGINT NOT NULL,
    mount_node   BIGINT,                           -- folder in the user's root
    PRIMARY KEY (user_id, ns_id)
);
```

**The chunk index is a separate store,** keyed by hash, because it is global rather than per namespace and its access pattern is a point lookup:

```
chunk_index:  sha256 -> { size, storage_location, created_at }
              sharded by hash (uniformly distributed by construction)
```

**A client's cursor is a vector,** one journal position per mounted namespace:

```
cursor = { 88231: 1048213, 90112: 77, 90544: 3120 }
encoded as an opaque base64 token so the format can change
```

### 109.5.5 High level design

```
DESKTOP CLIENT
  watcher -> debounce -> chunk + hash -> local DB (three trees)
     |                                       |
  upload queue                         download queue
     |                                       ^
     v                                       |
EDGE: API gateway (auth, rate limits, Chapter 28)
     |                 |                         |
 block service    metadata service         notification service
 (chunks by hash) (commit, move, changes)  (long polls, sockets)
     |                 |                         ^
 block store      sharded metadata DB  --->  change events (Kafka)
 (Chapter 110)    (per-namespace journal)
```

**The control path and the data path are separate.** Chunks flow between clients and the block service, which never needs to understand files. Metadata flows through the metadata service, which never touches file bytes. **This separation is the same one GFS made between master and chunkservers (Chapter 110),** and for the same reason: the two paths have entirely different scaling properties. Chunk traffic is measured in terabits and needs no coordination; metadata traffic is small and needs strict ordering.

### 109.5.6 Deep dive 1: chunking and deduplication

**Why not upload the whole file?** Section 109.1's 1.5 GB save. **Why not diff the old and new file?** The server would need the old file in full, and the client would need to read both, which is the same cost in a different place. **The answer is to describe a file as a list of chunks, each named by its hash,** so that "what changed" becomes "which hashes are new".

**Fixed-size chunks fail on insertion.** Split a file every 4 MB and insert one byte at the start: every boundary shifts by one byte, every chunk's content changes, every hash changes, and the whole file uploads again.

```
fixed 4 MB chunks:

before:  [AAAA][BBBB][CCCC][DDDD]
insert X at the front:
after:   [XAAA][ABBB][BCCC][CDDD][D]    <- every chunk is new

content-defined chunks (boundary where the content says so):

before:  [AAAA|BB][BBCC|CC][DDDD]
after:   [XAAAA|BB][BBCC|CC][DDDD]      <- only the first chunk is new
```

**Content-defined chunking (CDC)** places a boundary wherever a rolling hash of the last few dozen bytes matches a pattern. Because the decision depends only on nearby content, an insertion changes only the chunk it lands in; every later boundary is found again at the same content. The idea comes from LBFS (Muthitacharoen, Chen, and Mazieres, SOSP 2001), which used Rabin fingerprints. **Gear-based hashing, as in FastCDC (USENIX ATC 2016), is much faster** and is what modern implementations use.

```java
// Content-defined chunking with a gear hash. A boundary falls where the top
// `bits` bits of the rolling hash are zero, which happens on average every
// 2^bits bytes after the minimum. Because each step shifts the hash left by
// one, a byte's influence is gone after 64 steps: the boundary decision
// depends only on the last 64 bytes, which is what makes it content-defined.
public final class GearChunker {

    // The table must be identical on every client and server, forever:
    // a different table means different boundaries and no deduplication.
    private static final long[] GEAR = new long[256];
    static {
        SplittableRandom rnd = new SplittableRandom(0x5EEDC0DE2026L);
        for (int i = 0; i < 256; i++) GEAR[i] = rnd.nextLong();
    }

    private final int minSize;
    private final int maxSize;
    private final long mask;

    /** avgSize must be a power of two; expected chunk length is about minSize + avgSize. */
    public GearChunker(int minSize, int avgSize, int maxSize) {
        if (Integer.bitCount(avgSize) != 1) throw new IllegalArgumentException("avgSize must be a power of two");
        int bits = Integer.numberOfTrailingZeros(avgSize);
        this.minSize = minSize;
        this.maxSize = maxSize;
        this.mask = -1L << (64 - bits);                      // the top `bits` bits
    }

    public List<ChunkRef> chunk(Path file) throws IOException {
        List<ChunkRef> chunks = new ArrayList<>();
        MessageDigest sha = Sha256.newDigest();
        try (InputStream in = new BufferedInputStream(Files.newInputStream(file), 1 << 20)) {
            long offset = 0, hash = 0;
            int length = 0, b;
            while ((b = in.read()) != -1) {
                sha.update((byte) b);
                length++;
                hash = (hash << 1) + GEAR[b];
                boolean boundary = (length >= minSize && (hash & mask) == 0) || length >= maxSize;
                if (boundary) {
                    chunks.add(new ChunkRef(sha.digest(), offset, length));   // digest() resets sha
                    offset += length;
                    length = 0;
                    hash = 0;
                }
            }
            if (length > 0) chunks.add(new ChunkRef(sha.digest(), offset, length));
        }
        return chunks;
    }

    public record ChunkRef(byte[] sha256, long offset, int length) {}
}
```

`Sha256.newDigest()` is a one-line helper around `MessageDigest.getInstance("SHA-256")` that converts the checked exception. **Production chunkers process whole buffers rather than one byte at a time, and skip hashing the first `minSize` bytes of each chunk entirely** (FastCDC's cut-point skipping), since no boundary can fall there; the logic is the same.

**Choosing the chunk size is a trade:**

| Smaller chunks (64 KB to 1 MB) | Larger chunks (4 to 16 MB) |
|---|---|
| Finer deduplication, smaller uploads per edit | Less deduplication within edited files |
| Many more index entries and metadata per file | Fewer index entries; block lists stay short |
| More requests per file | Fewer, larger requests; better throughput |

**Dropbox has described using 4 MB blocks.** With CDC at an average of about 4 MB, Section 109.1's 1.5 GB file becomes roughly 375 chunks, a small edit changes one or two, and the save uploads about 4 to 8 MB instead of 1.5 GB: **a reduction of two orders of magnitude.** For the cases where even a 4 MB chunk is too much, such as a large database file with scattered tiny changes, an rsync-style delta of the changed chunk against its previous version (rolling checksum plus strong hash, from Tridgell and Mackerras's rsync algorithm) can shrink the upload further.

**Deduplication falls out for free.** Because chunks are named by their content, two identical chunks anywhere have the same name, and the block store holds one copy. Versions of the same file share every unchanged chunk. The same installer saved by a million users is stored once.

**But cross-user deduplication has a security edge.** If the server says "I already have that chunk, no need to upload" to anyone who presents its hash, then:

- **Possession is proven by a hash alone.** A user who learns a file's chunk hashes can add the file to their account without ever having the bytes. In 2011 an open-source tool demonstrated exactly this against Dropbox's protocol, and Dropbox changed the protocol in response.
- **The response leaks information.** Whether an upload is skipped reveals whether anyone in the system already stores that exact file, which is a side channel for confirming that a specific document exists.

**The safe design scopes the skip-upload decision to the user's own namespaces,** while still deduplicating storage globally on the server side after the bytes arrive. Bandwidth savings come from the user's own history, which is where nearly all of them are anyway (versions of their own files); storage savings stay global.

```java
// The skip-upload check: only chunks this USER can already read count as
// present. Global storage dedup happens later, invisibly, in the block store.
public List<byte[]> missingFor(UserPrincipal user, List<byte[]> hashes) {
    Set<ByteBuffer> owned = userChunkIndex.presentAmong(user.id(), hashes);
    return hashes.stream()
            .filter(h -> !owned.contains(ByteBuffer.wrap(h)))
            .distinct()
            .toList();
}
```

### 109.5.7 Deep dive 2: the upload and commit protocol

```
1. client chunks the file and hashes each chunk
2. POST /files/commit with the block list and parentRev
3. server: any blocks missing for this user?  -> need_blocks [h3, h7]
4. client: PUT /blocks/h3, PUT /blocks/h7     (parallel, retryable)
5. client: POST /files/commit again           -> committed rev 15
```

**Three properties make this robust.**

**Chunk uploads are idempotent by construction.** The URL is the content hash, so uploading the same chunk twice stores it once, and the server verifies the hash of what it received before acknowledging. **An interrupted upload resumes by asking again which chunks are missing;** nothing is lost and nothing is duplicated. A 20 GB file over a flaky connection completes eventually, chunk by chunk.

**Chunks are durable before metadata references them.** The commit only succeeds when every referenced chunk exists, so there is never a moment when a client can see a file version whose bytes are not stored. **The order is data first, then the pointer to it,** which is the same rule every storage system in Chapter 110 follows.

**The commit is one transaction on one shard.** It checks the base revision, updates the node, inserts the version, and appends the journal entry, all or nothing.

```java
@RestController
@RequestMapping("/v1/files")
public class CommitController {

    private final ChunkPresence chunks;
    private final CommitService commits;

    @PostMapping("/commit")
    public ResponseEntity<CommitResponse> commit(@AuthenticationPrincipal UserPrincipal user,
                                                 @RequestHeader("Idempotency-Key") String idempotencyKey,
                                                 @RequestBody CommitRequest req) {
        List<byte[]> missing = chunks.missingFor(user, req.blocks());
        if (!missing.isEmpty()) {
            return ResponseEntity.ok(CommitResponse.needBlocks(missing));
        }
        CommitResponse result = commits.commit(user, req, idempotencyKey);
        return result.isConflict()
                ? ResponseEntity.status(HttpStatus.CONFLICT).body(result)
                : ResponseEntity.ok(result);
    }
}
```

```java
@Service
public class CommitService {

    private final JdbcTemplate jdbc;            // routed to the namespace's shard
    private final IdempotencyStore idempotency;
    private final ConflictNamer namer;
    private final ChangeEvents events;          // Kafka producer, Section 109.5.8

    @Transactional
    public CommitResponse commit(UserPrincipal user, CommitRequest req, String key) {
        Optional<CommitResponse> earlier = idempotency.find(req.nsId(), key);
        if (earlier.isPresent()) return earlier.get();

        // Optimistic concurrency (Chapter 16): succeed only if nobody else
        // committed since the revision this client started from.
        int updated = jdbc.update("""
                UPDATE file_node
                   SET rev = rev + 1, size = ?
                 WHERE ns_id = ? AND node_id = ? AND rev = ? AND NOT deleted
                """, req.size(), req.nsId(), req.nodeId(), req.parentRev());

        CommitResponse response;
        if (updated == 1) {
            long rev = req.parentRev() + 1;
            insertVersion(req.nsId(), req.nodeId(), rev, req, user.deviceId());
            long journalId = appendJournal(req.nsId(), req.nodeId(), "UPDATE", rev);
            response = CommitResponse.committed(req.nodeId(), rev, journalId);
        } else {
            // Someone else won. Never overwrite: keep this version as a sibling.
            response = createConflictCopy(user, req);
        }

        idempotency.save(req.nsId(), key, response);
        events.afterCommit(req.nsId());          // published only if the transaction commits
        return response;
    }

    private long appendJournal(long nsId, long nodeId, String op, long rev) {
        // Row lock on the namespace serialises journal allocation: the journal
        // is gap-free and totally ordered within a namespace.
        Long journalId = jdbc.queryForObject("""
                UPDATE namespace SET next_journal_id = next_journal_id + 1
                 WHERE ns_id = ?
             RETURNING next_journal_id - 1
                """, Long.class, nsId);
        jdbc.update("INSERT INTO journal (ns_id, journal_id, node_id, op, rev) VALUES (?, ?, ?, ?, ?)",
                nsId, journalId, nodeId, op, rev);
        return journalId;
    }

    private CommitResponse createConflictCopy(UserPrincipal user, CommitRequest req) {
        FileNode original = loadNode(req.nsId(), req.nodeId());
        String name = namer.conflictedCopyName(original.name(), user.displayName(), LocalDate.now());
        long newNodeId = insertNode(req.nsId(), original.parentId(), name, req.size());
        insertVersion(req.nsId(), newNodeId, 1, req, user.deviceId());
        appendJournal(req.nsId(), newNodeId, "CREATE", 1);
        return CommitResponse.conflict(original.rev(), newNodeId, name);
    }

    // insertVersion, insertNode, loadNode: plain INSERT/SELECT statements, omitted.
}
```

**`events.afterCommit` must fire only after the transaction commits,** or a client may be told about a change it then cannot see. In Spring that is a `TransactionSynchronization.afterCommit` callback or a `@TransactionalEventListener(phase = AFTER_COMMIT)`. If the event is lost because the process dies between commit and publish, nothing breaks: the journal is the truth and the next notification or poll catches the client up (Section 109.5.8). For a stronger guarantee, an outbox table (Chapter 52) publishes from the database itself.

### 109.5.8 Deep dive 3: the journal, cursors, and notifications

**The journal makes "what changed since I last looked?" cheap.** It is a range scan on the primary key:

```sql
SELECT j.journal_id, j.op, n.node_id, n.parent_id, n.name, n.is_dir,
       n.rev, n.size, n.deleted
  FROM journal j
  JOIN file_node n ON n.ns_id = j.ns_id AND n.node_id = j.node_id
 WHERE j.ns_id = :nsId
   AND j.journal_id > :cursorPosition
 ORDER BY j.journal_id
 LIMIT 1000;
```

**It returns the node's current state, not the historical change.** If a file changed five times while the client was offline, the client needs the latest version, not five intermediate ones. The client applies the entries in order, advances its cursor to the last journal ID, and repeats until the response is shorter than the limit.

**Old journal entries can be compacted.** Once every entry for a node except the latest is older than, say, 30 days, the earlier ones can go. A client whose cursor is older than the compaction horizon gets a `reset` response and performs a full listing of the namespace, comparing it with its own state. That path is slow and rare, and it is also the recovery path for a corrupted client database.

**Notifications should carry no data.** The notification tier only tells a client "something changed in a namespace you follow"; the client then calls `/changes` with its cursor.

```
WHY HINTS, NOT DATA:

  the journal is ordered, durable, and complete
  notifications are fast, best effort, and may be lost

  a lost notification -> the client learns later (next hint or re-arm)
  a duplicated one    -> one extra /changes call returning nothing new
  out of order        -> irrelevant; /changes reads the journal in order

so the notification tier can be stateless, lossy, and horizontally
scaled, and correctness lives entirely in the journal.
```

**Long polling** is the simplest notification transport that works through every proxy and firewall: the client asks "wait until something changes after this cursor", the server holds the request open for up to about 90 seconds, and returns early if a change arrives. WebSockets (Chapter 73) work too and save the re-arm request; long polling is the more robust default for desktop clients on corporate networks. **Mobile clients use platform push notifications instead,** because a phone cannot hold a socket open in the background.

```java
@RestController
@RequestMapping("/v1/changes")
public class ChangeWaitController {

    private static final long TIMEOUT_MS = 90_000;
    private final NamespaceHub hub;            // in-memory subscriptions, fed from Kafka
    private final JournalHeads heads;          // latest journal_id per namespace (cached)

    @GetMapping("/wait")
    public DeferredResult<WaitResponse> waitForChanges(@AuthenticationPrincipal UserPrincipal user,
                                                       @RequestParam String cursor) {
        Cursor c = Cursor.decode(cursor, user);
        DeferredResult<WaitResponse> result =
                new DeferredResult<>(TIMEOUT_MS, WaitResponse.noChanges(jitteredBackoffSeconds()));

        // Subscribe FIRST, then check. Checking first leaves a window in which
        // a change lands after the check but before the subscription, and this
        // client would sleep through it for the full 90 seconds.
        Subscription sub = hub.subscribe(c.namespaceIds(),
                () -> result.setResult(WaitResponse.changed()));
        result.onCompletion(sub::cancel);

        if (heads.anyAhead(c)) {
            result.setResult(WaitResponse.changed());
        }
        return result;
    }

    private int jitteredBackoffSeconds() {
        return ThreadLocalRandom.current().nextInt(0, 5);   // spreads re-arms after a mass timeout
    }
}
```

**`DeferredResult` releases the servlet thread while the request waits,** so one server holds tens of thousands of open polls on a small thread pool. A reactive stack (WebFlux on Netty) does the same with even less memory per connection.

**Fan-out for shared folders.** A commit in a namespace with 5,000 members produces one event on Kafka keyed by `ns_id`; every notification server consumes it and wakes the local subscribers of that namespace. **The fan-out happens in memory on the notification tier, not as 5,000 messages,** which is Chapter 55's topic-based pub/sub applied directly.

**The arithmetic from Section 109.5.2 is now real:** 12 million clients hold long polls on about 240 notification servers, and the metadata database sees reads only when something changed, instead of 400,000 empty polls per second.

**IDs, not paths, fix the rename.** Because `file_node` is keyed by `node_id` and stores only `parent_id` and `name`, renaming a folder of 240,000 files is one `UPDATE` and one journal entry. Each client applies it locally as one directory rename. **Google Drive's API is built this way:** files are identified by ID, a folder is a file with a particular MIME type, and the Changes API returns changes after a page token, which is exactly a cursor. In 2020 Drive moved to a single-parent model, replacing multiple parents with shortcuts, which keeps the tree a tree and makes paths unambiguous.

### 109.5.9 Deep dive 4: conflict resolution

**A conflict is two changes to the same thing, neither of which saw the other.** Section 109.1's budget spreadsheet: both colleagues started from revision 14, both committed with `parentRev: 14`. The first got revision 15; the second's update matched zero rows and produced a conflicted copy.

**The governing rule: never discard a user's bytes.** Automatic merging is impossible for arbitrary binary files, and choosing a winner by timestamp (last writer wins, Chapter 45) silently destroys work, with the added insult that client clocks are wrong often enough that "last" is not even meaningful. **Keeping both and letting a human decide is always correct, if occasionally inconvenient.**

**The conflict cases a real client handles:**

| Device A | Device B | Resolution |
|---|---|---|
| Edit file | Edit file | Second commit becomes "Name (B's conflicted copy date).ext" |
| Edit file | Delete file | **Edit wins**: the file is restored with A's content. Deleting an edit loses work; restoring a deleted file loses nothing |
| Delete file | Delete file | No conflict; both agree |
| Rename to X | Rename to Y | First committed wins; the second is re-applied as a rename of the already renamed node, so the later one usually wins |
| Move folder P into Q | Move folder Q into P | **The second must be rejected,** or the tree contains a cycle and both folders vanish from the root |
| Create "Report.pdf" | Create "report.pdf" in the same folder | Name collision under case-insensitive comparison: rename the second, e.g. "report (1).pdf" |
| Edit file inside folder F | Delete folder F | Folder is restored to hold the edited file, or the file is moved to a recovery location |
| Edit file offline for a week | Share removed meanwhile | Commit rejected for permission; client keeps the file locally and reports it |

**The cycle check** belongs in the move operation on the server, inside the same transaction:

```sql
-- Moving node :moving under :newParent creates a cycle if :moving is an
-- ancestor of :newParent (or is :newParent itself).
WITH RECURSIVE ancestors AS (
    SELECT node_id, parent_id FROM file_node
     WHERE ns_id = :nsId AND node_id = :newParent
    UNION ALL
    SELECT f.node_id, f.parent_id
      FROM file_node f JOIN ancestors a ON f.node_id = a.parent_id
     WHERE f.ns_id = :nsId
)
SELECT EXISTS (SELECT 1 FROM ancestors WHERE node_id = :moving) AS would_cycle;
```

**On the client, the hard part is knowing what changed.** A desktop client sees two trees: the local file system and the server's view. Suppose a file exists locally and not on the server. Was it created locally (upload it) or deleted on the server (delete it locally)? **With only two trees, the question has no answer.**

**Dropbox's rewritten sync engine, Nucleus, keeps three trees,** as Dropbox's engineering blog described in 2020:

```
REMOTE tree   the server's latest state, as known from the journal
LOCAL tree    the file system's current state, as observed
SYNCED tree   the last state both sides agreed on: the MERGE BASE

for each path/node:
  local == synced, remote != synced  -> remote changed: apply it locally
  remote == synced, local != synced  -> local changed: upload it
  both != synced, and local != remote -> CONFLICT
  both != synced, and local == remote -> both made the same change: no-op
```

**The synced tree is the merge base of a three-way merge,** exactly as in Git. It is what turns "these differ" into "this side changed", and without it a sync engine has to guess, which is how deleted files come back and new files get deleted.

**For collaborative documents, conflicts are avoided rather than resolved.** Google Docs, Sheets, and Slides are not synced as files at all; edits are operations merged in real time on a server with operational transformation, which Chapter 126 covers. The file sync design in this chapter is for opaque files, where the system cannot understand the content and must therefore never pretend to merge it.

### 109.5.10 The desktop client

**The client is most of the engineering.** The server is a fairly conventional set of services; the client must run on three operating systems with different file system semantics, survive crashes and sleep, and never corrupt or lose a user's files.

```
WATCHER      FSEvents (macOS), inotify (Linux), ReadDirectoryChangesW (Windows)
             events are hints: they can be dropped or coalesced, so a
             periodic rescan confirms the local tree

DEBOUNCER    an editor saving a file may write it five times in a second;
             wait until it is quiet (e.g. 2 s) and the file is not locked

HASHER       chunk + SHA-256 (Section 109.5.6); cache hashes by
             (inode, size, mtime) so unchanged files are never rehashed

LOCAL DB     SQLite: the three trees, chunk cache, upload/download queues,
             cursor. Written transactionally; the client's own durability

UPLOADER     need_blocks -> parallel chunk PUTs -> commit; resumable
DOWNLOADER   fetch missing chunks (from local chunk cache first, then LAN
             peers, then server) -> assemble in a temp file in the same
             folder -> fsync -> atomic rename over the target
```

**The atomic rename matters.** Writing directly into the user's file means a crash or a full disk mid-download leaves a corrupted file that the watcher then dutifully uploads, destroying the good copy everywhere. **Assemble beside the target, verify the hash, then rename,** so the file is either the old version or the new one and never a mixture.

```java
// Applying a downloaded version safely. The rename is atomic on the same
// volume, so readers (and the watcher) never see a partially written file.
public void materialise(Path target, List<byte[]> blocks, byte[] expectedFileHash) throws IOException {
    Path temp = target.resolveSibling("." + target.getFileName() + ".sync-" + UUID.randomUUID());
    MessageDigest whole = Sha256.newDigest();
    try (FileChannel out = FileChannel.open(temp, StandardOpenOption.CREATE_NEW, StandardOpenOption.WRITE)) {
        for (byte[] hash : blocks) {
            ByteBuffer chunk = chunkCache.read(hash);       // verified against its hash on read
            whole.update(chunk.duplicate());
            while (chunk.hasRemaining()) out.write(chunk);
        }
        out.force(true);                                    // durable before it becomes visible
    }
    if (!MessageDigest.isEqual(whole.digest(), expectedFileHash)) {
        Files.deleteIfExists(temp);
        throw new IntegrityException("assembled file does not match " + target);
    }
    echoSuppressor.expect(target);                          // do not re-upload our own write
    Files.move(temp, target, StandardCopyOption.ATOMIC_MOVE, StandardCopyOption.REPLACE_EXISTING);
}
```

**Echo suppression** is the other subtle piece: the watcher sees the client's own download as a local change, and without suppression the client would upload what it just downloaded. Comparing against the synced tree handles this naturally, because after the download local equals synced.

**On-demand files.** Users with 2 TB in the cloud and a 256 GB laptop cannot sync everything. Modern clients (Dropbox, OneDrive Files On-Demand, Google Drive for desktop) show every file as a placeholder and fetch content when it is opened, using operating system hooks for cloud files. **Metadata syncs fully; content syncs lazily.** This changes the client from a replica of content into a replica of metadata with a content cache, and it makes the chunk download path latency-sensitive in a way it never was before.

**LAN sync.** Two devices in the same office both need the same new 2 GB file. Dropbox's LAN sync lets the second device fetch chunks from the first over the local network, discovered by broadcast, verified by hash so no trust in the peer is needed. **Content addressing is what makes peer fetching safe:** any source is acceptable if the bytes hash correctly.

### 109.5.11 Scaling and failure handling

**Metadata scales by sharding on namespace (Chapter 42).** Every commit, journal append, and changes query touches one namespace, so each is a single-shard operation. A user's root and their shared folders may live on different shards; the cursor vector and per-namespace queries mean nothing ever needs a cross-shard transaction.

**The hot spot is the giant shared namespace.** A company-wide team folder with 50,000 members and constant edits serialises every commit on one journal row lock. Mitigations, in order of preference: split large team spaces into multiple namespaces (one per department folder), so each has its own journal; batch journal allocation within a transaction; and give the largest namespaces dedicated shards. **The per-namespace total order is a deliberate cost,** paid because clients need a single ordered log to follow (Chapter 19).

**The chunk index scales trivially** because hashes are uniformly distributed (Chapter 50). **The block store is Chapter 110's object store,** erasure-coded across zones. Dropbox has described moving the bulk of its file content off Amazon S3 into its own exabyte-scale storage system, Magic Pocket, in 2016, a decision that only pays off at that scale.

**Garbage collection of chunks.** A chunk may be referenced by many versions across many namespaces. Reference counting across shards is fragile (a lost decrement leaks storage; a lost increment deletes live data, which is catastrophic). **The safer pattern is mark and sweep with a grace period:** periodically mark every chunk referenced by any retained version, and delete only chunks unmarked for longer than the longest possible in-flight upload (for example 7 days), so a chunk uploaded just before its commit is never collected.

**Failure handling:**

| Failure | Effect | Handling |
|---|---|---|
| Upload interrupted | Some chunks stored, no commit | Resume: ask which are missing; orphans collected by GC after grace period |
| Commit response lost | Client unsure if committed | Retry with the same idempotency key, same result |
| Notification server dies | Its clients' long polls drop | Clients reconnect elsewhere and call `/changes` with their cursor; nothing missed |
| Kafka event lost | Some clients not woken | Long poll timeout re-arms and checks journal heads; latency only |
| Metadata shard fails over (Chapter 48) | Brief commit unavailability | Clients queue locally and retry; offline-first design absorbs it |
| Client crashes mid-download | Partial temp file | Temp file discarded on restart; target untouched |
| Client database corrupted | Client state unknown | Rebuild: rehash local files, full listing from server, treat differences cautiously (conflicted copies, never deletes) |
| Client clock wrong | Misleading modification times | Ordering uses server revisions and journal IDs only; client time is display data |
| Chunk corrupted on disk | Bad bytes served | Hash verified on read by server and client; repair from redundancy (Chapter 110) |
| Region outage | Block or metadata unavailable | Block store replicated across zones; metadata leader failover; clients continue offline |

**The offline-first design is itself the biggest availability feature.** Because every client is a full replica of the metadata it needs and holds the content it uses, a sync outage of several minutes is invisible to most users: they keep working, and the client catches up when the service returns.

## 109.6 Architecture Diagram

```mermaid
graph TB
    subgraph Desktop client
        W[Watcher<br/>FSEvents, inotify,<br/>ReadDirectoryChangesW] --> D[Debounce]
        D --> H[Chunker + hasher<br/>content-defined, SHA-256]
        H --> DB[(Local DB:<br/>remote, local, SYNCED trees<br/>cursor, queues)]
        DB --> UQ[Upload queue]
        DQ[Download queue] --> DB
    end

    UQ --> GW[API gateway]
    DQ --> GW
    GW --> BS[Block service<br/>PUT/GET by hash]
    GW --> MS[Metadata service<br/>commit, move, changes]
    GW --> NS[Notification service<br/>long polls, sockets]

    BS --> CI[(Chunk index<br/>sharded by hash)]
    BS --> STORE[(Block store<br/>erasure coded, Ch 110)]
    MS --> MDB[(Metadata DB<br/>sharded by namespace<br/>nodes, versions, JOURNAL)]
    MS -->|after commit| K[Kafka: change events<br/>keyed by namespace]
    K --> NS
    NS -.->|hint: something changed| W2[Client calls /changes<br/>with its cursor]
    MDB --> GC[Chunk GC<br/>mark and sweep,<br/>7-day grace]
    GC --> STORE
```

```
 DESKTOP CLIENT
   watcher -> debounce -> chunk + hash -> local DB (remote / local / SYNCED trees, cursor)
                                            |                         ^
                                       upload queue             download queue
                                            |                         |
 =========================== API gateway (auth, rate limits) ==================
        |                           |                              |
   BLOCK SERVICE              METADATA SERVICE              NOTIFICATION SERVICE
   PUT/GET /blocks/{sha}      commit (parentRev check),     12 M long polls,
   idempotent by hash         move (cycle check),           ~240 servers,
        |                     changes after cursor          stateless, lossy-safe
   chunk index                       |                              ^
   (sharded by hash)          metadata DB                           |
        |                     sharded by NAMESPACE            Kafka: change events
   block store                one journal per namespace  ---->  keyed by namespace
   (erasure coded,            (gap-free, ordered)              (published after commit)
    Chapter 110)                     |
        ^                     chunk GC: mark and sweep, 7-day grace
        |____________________________|

   DATA path (chunks): terabits, no coordination
   CONTROL path (metadata): small, strictly ordered per namespace
   Notifications are HINTS; the JOURNAL is the truth
```

## 109.7 Request Flow

The video editor saves her project file on her desktop; her laptop picks it up.

```mermaid
sequenceDiagram
    participant D as Desktop client
    participant M as Metadata service
    participant B as Block service
    participant K as Kafka
    participant N as Notification service
    participant L as Laptop client

    L->>N: GET /changes/wait?cursor=... (held open)
    Note over D: save detected, debounced 2 s
    D->>D: chunk 1.5 GB -> 375 hashes, 2 differ from synced version
    D->>M: POST /files/commit (blocks, parentRev 14)
    M-->>D: need_blocks [h211, h212]
    D->>B: PUT /blocks/h211, PUT /blocks/h212 (8 MB total)
    B-->>D: stored, hash verified
    D->>M: POST /files/commit (same idempotency key)
    M->>M: UPDATE ... WHERE rev = 14 -> rev 15, append journal 1048213
    M-->>D: committed rev 15
    M->>K: change event (ns 88231), after commit
    K->>N: event
    N-->>L: changed
    L->>M: GET /changes?cursor=...
    M-->>L: node 5501273, rev 15, block list
    L->>L: 373 blocks already in local chunk cache
    L->>B: GET /blocks/h211, GET /blocks/h212
    L->>L: assemble temp file, verify, fsync, atomic rename
    L->>N: GET /changes/wait?cursor=(advanced)
```

1. **Only changed chunks travel:** 8 MB instead of 1.5 GB, because content-defined boundaries survived the edit.
2. **The first commit asks for what is missing;** the second, with the same idempotency key, succeeds.
3. **The commit checks the base revision,** so a concurrent edit would have produced a conflicted copy instead of an overwrite.
4. **The notification carries no data,** only a nudge; the laptop reads the journal from its cursor.
5. **The laptop reuses 373 chunks it already holds** and downloads two.
6. **The file is replaced atomically,** so the editor never opens a half-written project.

## 109.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Chunker | Splits files into chunks | Fixed-size boundaries shift on insertion | Content-defined chunking with a fixed gear table |
| Chunk index | Which chunks exist | Cross-user "already have it" leaks and grants access | Skip-upload scoped to the user; global dedup server-side |
| Block service | Stores and serves chunks | Stores corrupted bytes | Verify hash on write and on read |
| Commit | Creates file versions | Overwrites a concurrent edit | `parentRev` check; conflicted copy |
| Idempotency store | Deduplicates retries | Retry creates a second version or false conflict | Key per client operation, stored with the result |
| Journal | Ordered change log per namespace | Gaps or reordering confuse clients | Allocated under row lock in the commit transaction |
| Changes API | Catch up from a cursor | Cursor older than compaction | `reset` and full listing |
| Notification tier | Wakes clients | Treated as reliable, so lost events lose changes | Hints only; journal is the truth |
| Node model | File identity | Path keys make renames O(n) | ID keys, parent pointers |
| Move | Renames and moves | Concurrent moves create cycles | Ancestor check in the transaction |
| Client three trees | Decide what changed | Two trees cannot tell create from delete | Synced tree as merge base |
| Client materialiser | Writes downloaded files | Partial writes corrupt files | Temp file, verify, fsync, atomic rename |
| Chunk GC | Reclaims storage | Deletes a chunk an upload is about to commit | Mark and sweep with a grace period |

## 109.9 Production Example

**Dropbox** has published more about this design than anyone. Its engineers described the early architecture (metadata servers, block servers, and notification servers using long polling) in talks such as "How We've Scaled Dropbox" (2012). The independent measurement study "Inside Dropbox: Understanding Personal Cloud Storage Services" (Drago and colleagues, IMC 2012) observed its 4 MB chunks, deduplication, and the separation of control and storage traffic. In 2016 Dropbox described **Magic Pocket**, the exabyte-scale block storage system it built to move file content off Amazon S3, and **Edgestore**, its metadata store. In 2020 it described **Nucleus**, the rewrite of the desktop sync engine around the three trees (remote, local, synced) in Section 109.5.9, written in Rust with a strong emphasis on testing through randomised simulation.

**Google Drive** exposes its model through its public API: files and folders identified by ID, a Changes API that returns changes after a start page token (a cursor), and push notification channels (`changes.watch`) that deliver a hint to a webhook. Its 2020 move to a single-parent model, with shortcuts replacing multiple parents, simplified exactly the tree semantics that cause sync conflicts. Google's native document formats are not synced as files; they are edited collaboratively on the server (Chapter 126).

**Microsoft OneDrive** announced differential sync for all file types, so only changed parts of a file upload, and its Files On-Demand feature uses Windows cloud file APIs for placeholders, as in Section 109.5.10.

**The research lineage** is public: **LBFS** (SOSP 2001) introduced content-defined chunking for a low-bandwidth file system; **rsync** (Tridgell and Mackerras, 1996) introduced the rolling-checksum delta algorithm; **FastCDC** (USENIX ATC 2016) made gear-based chunking fast enough for routine use.

## 109.10 Advantages

- **Upload cost proportional to the change,** not the file, through content-defined chunks.
- **Deduplication without extra machinery:** content addressing stores each unique chunk once.
- **Resumable, idempotent transfers,** because chunks are named by their hash.
- **Cheap catch-up:** a cursor and a range scan instead of tree comparison.
- **Scalable notifications:** a stateless hint tier, with correctness in the journal.
- **O(1) renames and moves** with ID-based nodes.
- **No silent data loss:** conflicts produce visible copies.
- **Offline-first clients** make server outages largely invisible.

## 109.11 Limitations

- **Conflicted copies push work onto users,** who must merge by hand.
- **Opaque files cannot be merged automatically;** only native collaborative formats can.
- **Per-namespace ordering creates hot spots** for very large shared folders.
- **Cross-user deduplication conflicts with privacy and security,** so bandwidth savings are limited to a user's own data.
- **Small chunks mean large metadata;** large chunks mean larger uploads per edit.
- **The client is complex:** three operating systems, unreliable file system events, locked files, case sensitivity, and crash safety.
- **Client-side encryption with per-user keys defeats server-side dedup,** unless convergent encryption is used, which has its own leaks.
- **Garbage collection of shared chunks is delicate,** and an error deletes live data.

## 109.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Content-defined chunking | Insertions change one chunk | CPU for rolling hash | Every insertion reuploads the file |
| 4 MB average chunks | Short block lists, efficient transfer | Small edits upload a whole chunk | Smaller uploads, much larger metadata |
| Global storage dedup | Large storage savings | GC complexity, shared-chunk risk | Duplicate bytes stored repeatedly |
| Per-user skip-upload | No hash-only possession, no existence leak | Uploads bytes the server already has | Security and privacy holes |
| Per-namespace journal | Simple ordered catch-up | Serialised commits per namespace | Clients cannot follow a consistent log |
| Notifications as hints | Stateless, lossy-safe tier | One extra call per change | Notification loss becomes data loss |
| Long polling | Works through any proxy | Re-arm traffic, held connections | Polling at 400,000 requests per second |
| ID-based nodes | O(1) rename and move | Path resolution by walking parents | Renames rewrite every descendant |
| Conflicted copies | Nothing is ever lost | Users merge manually | Silent overwrites |
| Three-tree client | Correct create versus delete decisions | More local state | Deleted files return, new files vanish |
| On-demand files | Huge accounts on small disks | Opening a file needs the network | Every byte on every device |

The trade at the centre: **the system gives up automatic resolution in exchange for never losing data.** It could always pick a winner and keep users from seeing conflicts. It chooses instead to keep both versions and admit the conflict, because an occasional "conflicted copy" file is an inconvenience, and a silently lost afternoon of work is the end of the user's trust.

## 109.13 Common Mistakes

- **Uploading whole files on every change.**
- **Fixed-size chunking,** which works until someone inserts a byte near the start.
- **Using a different gear table or chunk parameters across client versions,** breaking deduplication against everything already stored.
- **Answering "already have it" across users by hash alone.**
- **Polling for changes** from millions of clients.
- **Putting change data in notifications** and treating them as reliable.
- **Publishing change events before the transaction commits.**
- **Keying files by path,** so a folder rename rewrites everything beneath it.
- **Last writer wins by client timestamp,** silently destroying concurrent edits.
- **Edit versus delete resolved as delete.**
- **No cycle check on move.**
- **A two-tree client** that cannot distinguish a local create from a remote delete.
- **Writing downloads directly into the target file.**
- **Reference-counted chunk deletion without a grace period.**
- **Ignoring case-insensitive file systems** when Linux clients create names that differ only in case.

## 109.14 Interview Questions

1. Why is content-defined chunking better than fixed-size chunking for sync? Show an example.
2. How would you design the upload protocol so it is resumable and idempotent?
3. Why might cross-user deduplication be a security problem, and how do you keep its benefits?
4. How does a client find out what changed since it was last online?
5. Why should notifications carry no data?
6. Estimate the cost of polling versus long polling for 12 million clients.
7. Two devices edit the same file offline. Walk through exactly what happens on reconnect.
8. Why does a sync client need three trees rather than two?
9. How do you make a folder rename cheap?
10. How do you shard the metadata, and where are the hot spots?
11. How do you garbage-collect chunks safely when they are shared across users and versions?
12. How would you support on-demand files on a laptop with a small disk?

## 109.15 Production Best Practices

- **Chunk with content-defined boundaries** and freeze the chunking parameters as a protocol constant.
- **Name chunks by SHA-256, verify on write and read,** and make chunk uploads idempotent by hash.
- **Commit metadata only after every referenced chunk is durable.**
- **Scope skip-upload decisions to the user's own data;** deduplicate storage globally on the server.
- **Require a base revision on every commit** and turn mismatches into conflicted copies.
- **Make commits idempotent** with a client-generated key per operation.
- **Keep one gap-free journal per namespace** and hand clients opaque cursors.
- **Treat notifications as hints,** publish them after commit, and subscribe before checking.
- **Identify nodes by ID,** with parent pointers and a case-insensitive uniqueness rule per folder.
- **Check for cycles on every move.**
- **Build the client around three trees** and a transactional local database.
- **Write downloads to a temp file, verify, fsync, and rename atomically.**
- **Collect chunks by mark and sweep with a grace period** longer than any upload can take.
- **Shard metadata by namespace** and split giant shared spaces.
- **Test the client with randomised simulation** of crashes, reorderings, and concurrent edits.

## 109.16 Summary

Google Drive and Dropbox solve the same problem, and Section 109.1 shows its shape: a whole-file upload for a tiny edit, 400,000 polling requests per second that almost never find anything, a silent overwrite of offline work, a folder rename that rewrote 240,000 rows, and a store full of duplicate bytes. Each failure came from treating sync as upload and download, when it is really replication across devices that go offline, accept writes while they are, and must converge without losing anything.

**Content-defined chunking makes upload cost proportional to the change.** A rolling gear hash picks boundaries from the content itself, so an insertion changes only the chunk it falls in, and every later boundary is found again. Chunks are named by their SHA-256 hash, which makes uploads resumable and idempotent and makes deduplication automatic: identical chunks have identical names, and versions share every unchanged chunk. The upload protocol sends a block list, uploads only the chunks the server lacks, and commits only when all of them are durable. Cross-user deduplication needs care, because answering "already stored" by hash alone lets anyone who knows a hash claim the file and reveals what others store, so the skip-upload decision is scoped to the user and global deduplication happens invisibly on the server.

**Metadata is organised into namespaces, each with a gap-free journal,** sharded so every commit and every catch-up query touches one shard. A client's position is a cursor per namespace, and catching up is a range scan on the journal. Notifications are hints carried by long polls on a stateless tier fed from Kafka, and because the journal is the truth, a lost or duplicated notification costs latency, never data. Identifying files by ID with parent pointers makes renames and moves single-row updates.

**Conflicts are detected with a base revision on every commit and resolved by keeping both versions.** Opaque files cannot be merged and client clocks cannot be trusted to order writes, so last writer wins is wrong; the second writer's version becomes a conflicted copy, edits beat deletes, and moves are checked for cycles. On the client, a three-tree model keeps the last synced state as a merge base, which is what distinguishes "I created this" from "they deleted this". Downloads are written beside the target and renamed atomically, so a crash never leaves a corrupted file to be uploaded everywhere.

The result is a system whose content store is optimised for durability and cost (Chapter 110), whose metadata store is optimised for ordering, and whose clients are full replicas that keep working through outages. **It gives up automatic conflict resolution in exchange for never losing a user's work,** and that is the right trade for a product whose entire value is that the files are always there.

## 109.17 Quick Revision Notes

- **Sync = replication** across devices that go offline and accept writes.
- **Content-defined chunking:** boundaries from a rolling hash; insertions change one chunk. **Fixed-size chunking shifts every boundary.**
- **Chunk name = SHA-256** -> idempotent, resumable uploads and automatic dedup.
- **Protocol:** commit with block list -> `need_blocks` -> PUT missing -> commit again.
- **Data before pointer:** chunks durable before metadata references them.
- **Skip-upload scoped per user;** global dedup only server-side. Hash-only possession is a vulnerability.
- **Namespace = unit of sharing, sharding, and journal ordering.**
- **Cursor per namespace;** catch-up = range scan after cursor.
- **Notifications are HINTS. The journal is the truth.** Publish after commit; subscribe before checking.
- **Long polling:** 12 M clients on ~240 servers instead of 400,000 polls/s on the database.
- **IDs, not paths:** rename = one row.
- **Every commit carries `parentRev`;** mismatch -> conflicted copy, never overwrite.
- **Edit beats delete. Check moves for cycles. Names unique case-insensitively.**
- **Three trees:** remote, local, **synced (merge base)**.
- **Downloads: temp file, verify, fsync, atomic rename.**
- **Chunk GC: mark and sweep with a grace period.**

## 109.18 Mini Quiz

1. A one-byte insertion at the start of a 1 GB file. How much uploads with fixed 4 MB chunks, and with content-defined chunks?
2. Why must the chunking parameters and gear table never change between client versions?
3. Why is "I already have this chunk" dangerous to say to any user who presents a hash?
4. A notification server crashes and loses every pending event. What do clients miss?
5. Two laptops edit the same file offline, both starting from revision 14. What happens when each reconnects?
6. Why can a sync client with only a local tree and a remote tree not decide what to do with a file that exists locally but not remotely?
7. Why should chunk garbage collection use a grace period?

**Answers**

1. With fixed 4 MB chunks, the insertion shifts every subsequent byte by one, so every chunk boundary now falls on different content, every chunk's hash changes, and the entire 1 GB (about 256 chunks) uploads again. With content-defined chunking, boundaries are chosen where a rolling hash of the preceding 64 bytes matches a pattern, so the decision depends only on nearby content. The inserted byte changes the content of the first chunk, and possibly where its boundary falls, but once the rolling window has moved past the insertion the same boundaries are found at the same content as before. Only the first chunk, around 4 MB, is new, so the upload shrinks by a factor of roughly 250.

2. Because deduplication depends on identical content producing identical chunks with identical hashes. If a new client version uses a different gear table, a different minimum or average size, or a different hash function, it places boundaries differently, so every file it chunks produces hashes the server has never seen. Every unchanged file would look entirely new and be uploaded again, every version would share nothing with its predecessors, and storage deduplication against the existing data would collapse. The chunking algorithm and its parameters are therefore part of the wire protocol and must be treated as a permanent constant, or changed only with a deliberate migration that rechunks data.

3. Because it treats knowledge of a hash as proof of possession of the bytes. A user who obtains the chunk hashes of a file, from a leaked list or a shared manifest, could commit those hashes, have the server skip the upload, and then download the file, gaining access to content they never had. It also creates a side channel: whether an upload is skipped reveals whether anyone in the system already stores that exact file, which can confirm the existence of a specific document. Scoping the skip-upload check to chunks the user can already read removes both problems, while the block store can still deduplicate the uploaded bytes globally on the server side, so storage savings are kept and only some bandwidth savings are lost.

4. Nothing permanent. Notifications only tell clients that something changed; they carry no change data. Clients whose long polls were on the crashed server see their connections drop, reconnect to another server, and immediately call the changes endpoint with their cursor, or their long poll checks the journal heads on arrival and returns at once. Clients that simply missed an event discover the change when their long poll times out and re-arms, because the re-arm compares their cursor with the latest journal position. The journal is durable and ordered, so the worst outcome is that some changes arrive tens of seconds later than they otherwise would.

5. The first to reconnect commits with a parent revision of 14, which matches the current revision, so the update succeeds, the file becomes revision 15, and a journal entry is appended. The second commits with a parent revision of 14 as well, but the conditional update now matches zero rows because the current revision is 15. The server does not overwrite. It creates a sibling file named as a conflicted copy, with the second laptop's content, and journals its creation. Both laptops then receive both entries through the journal: each has the original file at revision 15 and the conflicted copy beside it. No work is lost, and a person decides how to merge the two.

6. Because the two possible histories look identical from those two trees alone. If the user created the file locally while offline, the correct action is to upload it; if the file existed on both sides and someone deleted it on the server, the correct action is to delete it locally. In both cases the file is present locally and absent remotely. The missing information is what both sides last agreed on. A third tree, the synced tree, records that merge base: if the file is absent from it, the file is new locally and should upload; if it is present in it, the file was deleted remotely and the deletion should be applied. This is the same reason Git needs a merge base for a three-way merge.

7. Because the upload protocol stores chunks before the commit that references them. Between a chunk upload and its commit, which can be minutes for a large file or days for a client that went offline mid-upload, the chunk is referenced by no version, and a collector that deleted every unreferenced chunk would delete it. The commit would then fail, or worse, if the existence check raced with deletion, commit a version whose bytes are gone. Collecting only chunks that have been unreferenced for longer than any upload can plausibly take, such as seven days, makes that window safe, at the cost of holding some orphaned chunks a little longer. Mark and sweep is preferred over reference counting because a missed increment in a reference count deletes live data, which is the one outcome the system can never allow.

## 109.19 Hands-on Exercise

**Part 1: fixed versus content-defined chunking.** Implement fixed 1 MB chunking and Section 109.5.6's gear chunker with a 256 KB minimum and 1 MB average. Take a 200 MB file, insert 10 bytes at offset 1,000, and count how many chunk hashes change under each.

**Part 2: dedup ratio.** Chunk ten successive versions of a large document or a set of VM images. Measure total bytes versus unique chunk bytes for average chunk sizes of 64 KB, 1 MB, and 4 MB, and plot the dedup ratio against metadata size.

**Part 3: the commit protocol.** Build the `need_blocks` and commit endpoints in Spring Boot over PostgreSQL. Kill the client mid-upload and confirm a restart uploads only the missing chunks and that a retried commit with the same idempotency key returns the same result.

**Part 4: force a conflict.** Run two clients against the same file, disconnect both, edit both, reconnect. Confirm the second produces a conflicted copy and nothing is lost. Then switch to last writer wins and observe the lost edit.

**Part 5: polling versus long polling.** Simulate 100,000 clients polling every 30 seconds and measure database queries per second. Replace with `DeferredResult` long polls fed by a Kafka topic and measure again.

**Part 6: the race.** Implement the long poll checking the journal before subscribing. Inject a delay between the two steps and commit during it; observe the client sleeping through the change. Swap the order and confirm it no longer happens.

**Part 7: rename at scale.** Load 240,000 file rows in a path-keyed schema and an ID-keyed schema. Rename the top folder in each and compare duration and lock time.

**Part 8: three trees.** Write a reconciliation function that, given remote, local, and synced trees, outputs upload, download, delete, and conflict actions. Test it against every case in Section 109.5.9's conflict table.

## 109.20 Further Reading

- Dropbox Tech Blog: "Rewriting the heart of our sync engine" and the follow-up posts on Nucleus testing (2020); "Inside the Magic Pocket" (2016); the Edgestore posts (2016).
- Idilio Drago et al., "Inside Dropbox: Understanding Personal Cloud Storage Services", IMC 2012.
- Athicha Muthitacharoen, Benjie Chen, David Mazieres, "A Low-bandwidth Network File System", SOSP 2001 (LBFS, content-defined chunking).
- Wen Xia et al., "FastCDC: a Fast and Efficient Content-Defined Chunking Approach for Data Deduplication", USENIX ATC 2016.
- Andrew Tridgell and Paul Mackerras, "The rsync algorithm", technical report, 1996.
- Google Drive API documentation: files, the Changes API with page tokens, and push notifications; and Google's 2020 announcement of the single-parent model and shortcuts.
- Microsoft OneDrive documentation on differential sync and Files On-Demand.
- *Designing Data-Intensive Applications*, Martin Kleppmann, chapter 5 on multi-leader replication and conflict handling.
- Chapter 45 of this book for multi-leader replication and conflicts, Chapter 20 for idempotency, Chapter 42 for sharding, Chapter 55 for pub/sub fan-out, Chapter 73 for WebSockets, Chapter 110 for the block store underneath, and Chapter 126 for real-time collaborative editing.

---

**Next chapter: Chapter 110, Distributed File Storage.** The storage layer under Drive, Dropbox, and every video platform: how GFS, HDFS, and S3-style object stores split metadata from data, place replicas across failure domains, and use erasure coding to reach eleven nines of durability at a fraction of the cost of copying everything three times.
