# Chapter 126: Google Docs: Real-time Collaboration

## 126.1 Problem Statement

A team builds a shared-notes product called Inkpad. Documents are written by several people at once: meeting notes, incident timelines, planning documents. The first version takes a weekend.

**Version 1 autosaves the whole document every two seconds with `PUT /docs/{id}`, and the last write wins.**

In a six-person planning meeting, everyone types into the same document. Every save replaces the stored document with the saver's copy, which does not contain what the other five typed in the last two seconds. **Telemetry shows that in documents with two or more simultaneous editors, 23% of saves overwrite text the saver never saw.** Support receives 1,900 tickets in the first month about paragraphs that "vanished".

**Version 2 sends individual edits instead:** `insert "x" at position 41`, `delete at position 17`, broadcast through Redis pub/sub and applied by every client as they arrive. Nothing is overwritten any more. Instead, documents silently diverge.

```
Document: "ship arrived"        (both users see this)

Alice inserts "ment" at 4  ->  Alice sees "shipment arrived"
Bob   deletes position 5 ("a" of "arrived")  ->  Bob sees "ship rrived"

Each applies the other's edit as received:
  Alice applies delete(5) to "shipment arrived" -> "shipmnt arrived"
  Bob   applies insert(4, "ment") to "ship rrived" -> "shipment rrived"

Alice: "shipmnt arrived"     Bob: "shipment rrived"     Server: either, or neither
```

**0.8% of collaborative sessions end with replicas that differ,** and nobody notices until someone refreshes and the document changes in front of them. The server's copy matches neither user's screen.

**Version 3 locks the paragraph** being edited, so only one person can type in it at a time. Divergence stops. But every keystroke now needs a lock round trip, and an editor in Sydney working against a server in Virginia waits about 200 milliseconds per keystroke. Typing feels like using a remote desktop over a bad connection, and two people who both want to fix a typo in the same paragraph fight over the lock.

**Real-time collaboration has three requirements that pull against each other: every keystroke must appear locally with zero latency, every replica must converge to the same document, and each user's intent must survive concurrent edits.** Locks give up the first, naive operations give up the second, and last-write-wins gives up the third. This chapter is about the two families of algorithms that achieve all three, Operational Transformation and CRDTs, and the system around them.

## 126.2 Why This Problem Exists

**Latency makes local-first editing mandatory.** A keystroke that waits for a server round trip feels broken above roughly 50 to 100 milliseconds, and cross-continent round trips are 150 to 300 milliseconds. So every client must apply its own edits immediately, before anyone else knows about them. That is optimistic replication (Chapter 45), and it means replicas are briefly different by design.

**Positions are relative to a state, not absolute.** "Insert at position 4" means position 4 in the document as the sender saw it. Once another edit has been applied, position 4 refers to a different character. Every index-based operation carries an implicit "as of this version" that naive systems throw away.

**Concurrent edits commute only by accident.** Applying A then B gives the same result as B then A only when the edits touch unrelated regions in ways that do not shift each other. Most real concurrent edits do shift each other, so order matters, and different clients see different orders.

**Text has no natural merge function.** A counter can be merged by addition and a set by union (Chapter 18). A sequence of characters with insertions and deletions needs a merge that preserves order, preserves each user's intent, and produces the same answer everywhere. That is a much harder object, and it is why this problem has its own literature going back to 1989.

**And users can tell.** A shopping cart that briefly shows a stale count is tolerable. A document where your sentence comes back mangled is not, so the correctness bar is higher than for almost any other eventually consistent data.

## 126.3 Real World Analogy

Two editors are correcting the same printed manuscript over the phone, each with their own copy.

**Naive edits:** Alice says "insert a paragraph after line 12". At the same moment Bob says "delete line 15". Alice inserted five lines, so Bob's line 15 is now Alice's line 20. If Alice deletes line 15 as instructed, she deletes the wrong line. That is Section 126.1's version 2.

**Operational Transformation is an interpreter in the middle.** Every instruction goes through one person, the copy editor, who keeps the master copy and a list of every change in order. When Bob's "delete line 15" arrives, the copy editor knows Bob had not yet seen Alice's five-line insertion, so she rewrites it as "delete line 20" before passing it on. **Instructions are rewritten against everything the sender had not seen.**

**A CRDT gives every line a permanent name instead of a number.** Instead of "line 15", Bob says "delete the line Carol wrote at 10:04". Insertions say "put this after the line Bob wrote at 9:58". Names never shift when other lines are inserted, so no interpreter is needed, and the two copies can even be reconciled by post at the end of the week. **The cost is that every line carries its name forever, including lines that were deleted.**

**And locking is a talking stick:** whoever holds it may edit. Correct, slow, and maddening in a meeting.

## 126.4 Simple Explanation

**A collaborative editor turns every edit into an operation, applies it locally at once, and sends it to everyone else, using an algorithm that guarantees all replicas end up identical.**

```
OPERATIONAL TRANSFORMATION (OT)
  operations use positions:      insert("x", at 41), delete(at 17)
  a concurrent operation is TRANSFORMED against the ones it missed
  a central server usually orders everything for a document
  used by: Google Docs, and most editors descended from Jupiter and Wave

CRDT (Conflict-free Replicated Data Type)
  every character has a unique, permanent ID
  operations use IDs:            insert("x", after id c7@alice), delete(id b3@bob)
  operations commute by construction, in any order, with no server
  used by: Yjs, Automerge, and many local-first and peer-to-peer editors
```

**The three properties both must provide:**

```
CONVERGENCE        all replicas that have seen the same ops show the same text
INTENTION          an edit's effect is what its author meant, even after others
CAUSALITY          an edit is never applied before an edit it depends on
```

**Choosing between them:**

| Situation | Better fit |
|---|---|
| Always-online editing with a central server | **OT**, or a server-sequenced CRDT |
| Long offline periods, then merge | **CRDT** |
| Peer-to-peer, no server at all | **CRDT** |
| Memory-constrained clients, very large documents | **OT** (no per-character metadata) |
| Structured data: objects with properties, not text | Server-authoritative last-writer-wins per property, as Figma does |

**And the design point that Section 126.1 missed in every version:** the fix is not a better lock or a faster broadcast. **Each operation must carry the state it was made against**, a revision number for OT or a set of character IDs for a CRDT, so that it can be reinterpreted correctly wherever it lands.

## 126.5 Technical Deep Dive

### 126.5.1 Requirements

**Functional requirements** (Chapter 5):

- Create, open, rename, share, and delete documents.
- Multiple users edit the same document simultaneously, each seeing the others' edits within a second.
- Rich text: bold, italic, headings, lists, links, tables, images.
- Live presence: who is in the document, and each person's cursor and selection.
- Comments anchored to ranges of text, surviving later edits around them.
- Revision history: view and restore earlier versions, attributed to authors.
- Offline editing for a period, merged on reconnect.
- Sharing with roles: owner, editor, commenter, viewer.

**Non-functional requirements** (Chapter 6):

| Property | Target | Why |
|---|---|---|
| Local edit latency | **0 ms (applied before any network call)** | Anything else feels broken |
| Remote edit visibility | p99 under 500 ms in region, under 1 s globally | Collaboration feels live |
| Convergence | **100%**, verified continuously | A diverged document is data loss users can see |
| Durability | An acknowledged edit is never lost | Chapter 12 |
| Availability | 99.99% for editing | Documents are work in progress |
| Concurrent editors per document | Up to about 100 active editors, many more viewers | Google publishes a similar limit for its editors |

### 126.5.2 Back of the envelope

Using the methods of Chapters 75 to 79. Assumptions for Inkpad at scale, stated so they can be challenged:

```
Daily active users                         50 M
Documents in storage                        2 B
Peak concurrently open editing sessions     6 M connections (5 M documents)
Fraction actively typing at peak           20%  -> 1.2 M typists

OPERATIONS
  Typing speed                             about 5 characters per second
  Client batching: one op in flight, the rest composed locally
  Messages sent per active typist          about 3 per second
  Peak inbound ops                         1.2 M x 3 = 3.6 M ops/s
  Acks back to senders                     3.6 M msg/s
  Broadcasts (most docs have one editor;
    average 0.5 other connected editors)   about 1.8 M msg/s
  Cursor presence, throttled to 4/s,
    only when collaborators are present    about 1 M msg/s

BANDWIDTH (Chapter 79)
  Inbound op message about 300 bytes with framing
  3.6 M x 300 B = 1.1 GB/s, about 9 Gbps inbound at peak. Modest.

OP LOG STORAGE (Chapter 77)
  Daily average about one third of peak    1.2 M ops/s
  Ops per day                              about 1.0 x 10^11
  At about 120 bytes per stored op         about 12.5 TB per day
  Kept at keystroke granularity for 30 days  about 375 TB
  -> fine-grained history MUST be compacted into coarser revisions

SNAPSHOTS
  2 B documents x 40 KB average            80 TB, about 240 TB with 3 replicas

CONNECTIONS
  6 M WebSockets / 50 K per gateway node   120 nodes, about 200 with headroom

COLLABORATION SERVERS (Chapter 78)
  In-memory session per open document:
    text 40 KB + recent op history 100 KB + overhead  about 200 KB
  5 M x 200 KB                             about 1 TB of RAM fleet-wide
  CPU: transform + validate + durable append, about 40 K ops/s per server
  3.6 M / 40 K                             90 servers, about 180 with headroom
```

**Two conclusions drive the design.** First, **the hot path is millions of small writes per second, each of which must be durable before it is acknowledged**, so the op log store and its batching matter more than the transform algorithm's CPU cost. Second, **per-keystroke history is too large to keep forever**, so the system needs snapshots and compaction from day one, not as a later optimisation.

### 126.5.3 APIs

Document management is ordinary REST (Chapter 69). Editing is a bidirectional stream over WebSockets (Chapter 73), because the server pushes other people's edits continuously.

```http
POST   /v1/docs                      create, returns docId
GET    /v1/docs/{docId}              metadata, ACL check, latest snapshot + rev
GET    /v1/docs/{docId}/ops?from=1042   ops after a revision (catch-up)
GET    /v1/docs/{docId}/revisions    coarse revision history
POST   /v1/docs/{docId}/restore      { "rev": 880 }, itself a new op
PUT    /v1/docs/{docId}/acl          sharing
GET    /v1/docs/{docId}/connect      WebSocket upgrade for the edit session
```

**The edit protocol.** Operations use the retain/insert/delete form, which describes a change as a walk across the whole document. It is the representation used by Google Wave's published OT and by the open-source Quill editor's Delta format, and it makes a batch of keystrokes a single operation.

```json
// Client to server: one operation, made against revision 1042
{ "type": "op", "docId": "d_8f21", "clientId": "c_41a", "seq": 17,
  "baseRev": 1042,
  "op": [ {"retain": 12},
          {"insert": "urgent ", "attributes": {"bold": true}},
          {"delete": 3} ] }

// Server to sender: accepted, became revision 1045
{ "type": "ack", "seq": 17, "rev": 1045 }

// Server to every other client: the operation as transformed by the server
{ "type": "remote", "rev": 1045, "clientId": "c_41a", "authorId": "u_77",
  "op": [ {"retain": 14}, {"insert": "urgent ", "attributes": {"bold": true}},
          {"delete": 3} ] }

// Presence, ephemeral, never stored
{ "type": "cursor", "clientId": "c_41a", "rev": 1045, "anchor": 21, "head": 21 }

// Periodic integrity check from the client
{ "type": "checksum", "rev": 1045, "sha256": "9c1e..." }
```

**`clientId` plus `seq` makes every operation idempotent** (Chapter 20): after a reconnect, the client resends anything not yet acknowledged, and the server recognises duplicates rather than applying them twice.

### 126.5.4 Data model

```sql
CREATE TABLE documents (
    doc_id          TEXT PRIMARY KEY,
    owner_id        TEXT NOT NULL,
    title           TEXT NOT NULL,
    latest_rev      BIGINT NOT NULL DEFAULT 0,
    snapshot_rev    BIGINT NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE doc_acl (
    doc_id     TEXT NOT NULL REFERENCES documents,
    principal  TEXT NOT NULL,              -- user, group, or "anyone-with-link"
    role       TEXT NOT NULL,              -- owner | editor | commenter | viewer
    PRIMARY KEY (doc_id, principal)
);

-- The op log: the source of truth. A document is its ops, replayed.
CREATE TABLE doc_ops (
    doc_id      TEXT   NOT NULL,
    rev         BIGINT NOT NULL,           -- dense: 1, 2, 3, ... per document
    client_id   TEXT   NOT NULL,
    client_seq  BIGINT NOT NULL,
    author_id   TEXT   NOT NULL,
    op          BYTEA  NOT NULL,           -- encoded retain/insert/delete
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (doc_id, rev),             -- the fence: one op per revision
    UNIQUE (doc_id, client_id, client_seq) -- the dedup key
);

CREATE TABLE doc_snapshots (
    doc_id       TEXT   NOT NULL,
    rev          BIGINT NOT NULL,
    storage_key  TEXT   NOT NULL,          -- object storage path
    PRIMARY KEY (doc_id, rev)
);

CREATE TABLE comments (
    comment_id   TEXT PRIMARY KEY,
    doc_id       TEXT NOT NULL,
    anchor_rev   BIGINT NOT NULL,          -- the range is defined at this rev,
    anchor_start INT NOT NULL,             -- and transformed forward on read
    anchor_end   INT NOT NULL,
    author_id    TEXT NOT NULL,
    body         TEXT NOT NULL,
    resolved     BOOLEAN NOT NULL DEFAULT false
);
```

**The SQL is the schema, not the storage engine.** At 3.6 million appends per second, `doc_ops` lives in a store partitioned by `doc_id` with ordered keys within a partition: Bigtable, Spanner, Cassandra, or sharded PostgreSQL (Chapters 42 and 43). What matters is that each document's ops are contiguous and that the `(doc_id, rev)` insert is conditional. **That conditional insert is what makes the design safe**, as Section 126.5.8 shows.

### 126.5.5 High level design

```
clients (editor in browser or app)
   |  WebSocket
   v
WebSocket gateways        terminate connections, authenticate, route by docId
   |
   v
collaboration servers     ONE owner per open document (lease-based)
   |  per document:         in-memory text, recent history, connected clients
   |                        assigns revisions, transforms, broadcasts
   |
   +--> op log store        durable append, conditional on (doc_id, rev)
   +--> snapshot store      object storage, a snapshot every N ops
   +--> metadata DB         documents, ACL, comments
   +--> change stream       Kafka (Chapter 53): search indexing, revision
                            compaction, notifications for mentions
```

**The central decision: every open document has exactly one owning server that orders its operations.** Not one server for everything, and not every server for every document. A per-document sequencer gives a total order per document, which is all OT needs and which makes convergence easy to reason about, while documents spread across the fleet by consistent hashing (Chapter 50). There is no cross-document ordering requirement, so the problem partitions perfectly.

### 126.5.6 Deep dive 1: Operational Transformation

**The core function.** `transform(a, b)` takes two operations made concurrently against the same state and returns `a'`: the operation `a` rewritten so that it can be applied after `b` and still do what its author meant.

```
           S  (both clients at the same state)
          / \
       a /   \ b
        /     \
     S.a       S.b
        \     /
     b'  \   /  a'          b' = transform(b, a)
          \ /               a' = transform(a, b)
     S.a.b' == S.b.a'       <- convergence property TP1
```

**The rules for plain text**, shown with single-operation primitives so every case is visible. Production code applies the same rules component by component over the retain/insert/delete form.

```java
public sealed interface TextOp permits Insert, Delete, NoOp {}

/** Insert text at a position. siteId breaks ties deterministically. */
public record Insert(int pos, String text, String siteId) implements TextOp {}

/** Delete the single character at a position. */
public record Delete(int pos, String siteId) implements TextOp {}

public record NoOp() implements TextOp {}

public final class Transform {

    /**
     * Returns a', which is 'a' rewritten to apply AFTER 'b',
     * where a and b were both made against the same document state.
     */
    public static TextOp transform(TextOp a, TextOp b) {
        return switch (a) {
            case NoOp n -> n;

            case Insert ia -> switch (b) {
                case NoOp n -> ia;
                // Two inserts at the same position: both sides must agree
                // which goes first, or the replicas diverge. Compare site IDs.
                case Insert ib -> (ia.pos() < ib.pos()
                        || (ia.pos() == ib.pos() && ia.siteId().compareTo(ib.siteId()) < 0))
                        ? ia
                        : new Insert(ia.pos() + ib.text().length(), ia.text(), ia.siteId());
                // A deletion before us shifts us left by one.
                case Delete db -> ia.pos() <= db.pos()
                        ? ia
                        : new Insert(ia.pos() - 1, ia.text(), ia.siteId());
            };

            case Delete da -> switch (b) {
                case NoOp n -> da;
                // Text inserted at or before our character shifts it right.
                case Insert ib -> ib.pos() <= da.pos()
                        ? new Delete(da.pos() + ib.text().length(), da.siteId())
                        : da;
                case Delete db -> {
                    if (db.pos() < da.pos()) yield new Delete(da.pos() - 1, da.siteId());
                    if (db.pos() > da.pos()) yield da;
                    yield new NoOp();   // both deleted the same character: do it once
                }
            };
        };
    }
}
```

**Run Section 126.1's failure through it.** Alice's `Insert(4, "ment")` and Bob's `Delete(5)` were both made against `"ship arrived"`. Bob's delete, transformed against Alice's insert, becomes `Delete(9)` because four characters were inserted before position 5. Alice's insert, transformed against Bob's delete, stays at 4. Both sides now produce `"shipment rrived"`, which is what Bob meant: he deleted the "a" of "arrived", and Alice added "ment" to "ship".

**Why a central server.** OT between arbitrary peers needs a second property, TP2: transforming an operation against two concurrent operations in either order must give the same result. Most published transform functions that claimed TP2 were later shown to violate it, which is a large part of OT's reputation for subtlety. **The Jupiter system (Nichols et al., 1995) sidestepped TP2 entirely by putting a server in the middle**: the server imposes one order, and each client only ever transforms against a single linear history. Google Wave's OT was based on Jupiter, and Google has described Docs as using OT with the server keeping a single revision history per document. That shape is what this design uses.

**The server side** is short, because the server only transforms an incoming operation against the operations committed since the client's base revision:

```java
public class DocumentSession {

    private final String docId;
    private final StringBuilder text;
    private final List<TextOp> history;          // history.get(r) produced rev r + 1
    private final OpLog opLog;
    private final Broadcaster broadcaster;

    public synchronized Ack receive(ClientOp msg) {
        // Idempotency: a resend after reconnect returns the original result.
        Optional<Long> existing = opLog.findRev(docId, msg.clientId(), msg.seq());
        if (existing.isPresent()) return new Ack(msg.seq(), existing.get());

        long head = history.size();
        if (msg.baseRev() > head) {
            throw new ProtocolException("client claims a revision the server never issued");
        }

        // Rewrite the op against everything the client had not seen.
        TextOp op = msg.op();
        for (int r = (int) msg.baseRev(); r < head; r++) {
            op = Transform.transform(op, history.get(r));
        }

        long rev = head + 1;
        // Durable BEFORE acknowledging. The conditional insert on
        // (doc_id, rev) fails if another server also thinks it owns
        // this document, which is the fence (Section 126.5.8).
        opLog.appendIfAbsent(docId, rev, msg.clientId(), msg.seq(), msg.authorId(), op);

        apply(op);
        history.add(op);
        broadcaster.toOthers(docId, msg.clientId(), new Remote(rev, msg.clientId(), op));
        return new Ack(msg.seq(), rev);
    }

    private void apply(TextOp op) {
        switch (op) {
            case Insert i -> text.insert(i.pos(), i.text());
            case Delete d -> text.deleteCharAt(d.pos());
            case NoOp n   -> { }
        }
    }
}
```

**The client side is the subtle half.** The client applies its own edits immediately, so its state runs ahead of the server's. The Jupiter and Wave protocol keeps this manageable with a rule: **at most one operation in flight; everything typed while waiting is composed into a single buffered operation.**

```
CLIENT STATES
  SYNCHRONIZED        nothing outstanding
  AWAITING_ACK        one op in flight
  AWAITING_WITH_BUFFER  one op in flight + one composed buffer

When a REMOTE op arrives while ops are outstanding:
  inflight' = transform(inflight, remote)
  remote'   = transform(remote, inflight)
  buffer'   = transform(buffer, remote')
  remote''  = transform(remote', buffer)
  apply remote'' to the editor          <- what the user actually sees

When the ACK arrives:
  baseRev = ack.rev
  send buffer (if any) as the new inflight, made against baseRev
```

```java
public class ClientSync {
    private long baseRev;
    private TextOp inflight;     // null when synchronized
    private TextOp buffer;       // composed local ops typed during the wait

    public void onLocalEdit(TextOp op) {
        editor.apply(op);                       // zero-latency local echo
        if (inflight == null) { inflight = op; send(op, baseRev); }
        else buffer = (buffer == null) ? op : Compose.compose(buffer, op);
    }

    public void onRemote(Remote r) {
        TextOp remote = r.op();
        if (inflight != null) {
            TextOp newInflight = Transform.transform(inflight, remote);
            remote = Transform.transform(remote, inflight);
            inflight = newInflight;
        }
        if (buffer != null) {
            TextOp newBuffer = Transform.transform(buffer, remote);
            remote = Transform.transform(remote, buffer);
            buffer = newBuffer;
        }
        editor.apply(remote);
        baseRev = r.rev();
    }

    public void onAck(Ack ack) {
        baseRev = ack.rev();
        inflight = buffer;
        buffer = null;
        if (inflight != null) send(inflight, baseRev);
    }
}
```

**The one-in-flight rule is what keeps OT tractable.** The server only ever needs to transform an operation against a linear history, and the client only ever holds two outstanding operations, regardless of how fast the user types or how slow the network is. It also batches naturally: on a slow link, more keystrokes compose into each buffered operation, so message count falls as latency rises.

**Rich text** extends the same idea. Formatting is an attribute on retained or inserted spans, so "make characters 10 to 20 bold" is `retain 10, retain 10 {bold: true}`. Two users applying conflicting attributes to the same span need a deterministic rule, typically server order wins per attribute. **Tables, lists, and embedded objects are where OT implementations grow large**, because each new structure needs transform rules against every other.

### 126.5.7 Deep dive 2: CRDTs, and how to choose

**A sequence CRDT removes positions entirely.** Each character gets an identifier that is unique and never changes, and operations refer to identifiers. An insert says "after character X"; a delete says "character Y". Because identifiers never shift, operations do not need transforming, and they can be applied in any order consistent with causality.

The simplest widely studied design is RGA, the Replicated Growable Array (Roh et al., 2011):

```java
/** A Lamport-style identifier: unique, totally ordered across sites. */
public record CharId(long counter, String site) implements Comparable<CharId> {
    public int compareTo(CharId o) {
        int c = Long.compare(counter, o.counter);
        return c != 0 ? c : site.compareTo(o.site);
    }
}

public record InsertOp(CharId id, CharId origin, char value) {}   // origin null = start
public record DeleteOp(CharId id) {}

public class Rga {

    private static final class Node {
        final CharId id; final char value; boolean deleted;
        Node(CharId id, char value) { this.id = id; this.value = value; }
    }

    private final List<Node> nodes = new ArrayList<>();   // document order, with tombstones
    private final String site;
    private long clock;

    public Rga(String site) { this.site = site; }

    public InsertOp localInsert(int visibleIndex, char c) {
        CharId origin = visibleIndex == 0 ? null : visibleNode(visibleIndex - 1).id;
        InsertOp op = new InsertOp(new CharId(++clock, site), origin, c);
        applyInsert(op);
        return op;                                        // broadcast to peers
    }

    public void applyInsert(InsertOp op) {
        clock = Math.max(clock, op.id().counter());
        int i = op.origin() == null ? 0 : indexOf(op.origin()) + 1;
        // Concurrent inserts after the same origin: the larger ID goes first.
        // Everything inserted after a larger sibling also has a larger ID,
        // so this skips whole subtrees and every replica stops at the same place.
        while (i < nodes.size() && nodes.get(i).id.compareTo(op.id()) > 0) i++;
        nodes.add(i, new Node(op.id(), op.value()));
    }

    public DeleteOp localDelete(int visibleIndex) {
        DeleteOp op = new DeleteOp(visibleNode(visibleIndex).id);
        applyDelete(op);
        return op;
    }

    public void applyDelete(DeleteOp op) {
        nodes.get(indexOf(op.id())).deleted = true;       // a tombstone, never removed here
    }

    public String text() {
        StringBuilder sb = new StringBuilder();
        for (Node n : nodes) if (!n.deleted) sb.append(n.value);
        return sb.toString();
    }

    private Node visibleNode(int k) {
        for (Node n : nodes) if (!n.deleted && k-- == 0) return n;
        throw new IndexOutOfBoundsException();
    }

    private int indexOf(CharId id) {
        for (int i = 0; i < nodes.size(); i++) if (nodes.get(i).id.equals(id)) return i;
        throw new IllegalStateException("causal dependency missing: " + id);
    }
}
```

**Three costs come with the convenience.**

```
1. METADATA        every character carries an ID: naively 16+ bytes per
                   1-byte character. Yjs and Automerge compress runs of
                   consecutive characters typed by one user into one entry,
                   which brings typical overhead down dramatically.

2. TOMBSTONES      deleted characters must stay, because a concurrent insert
                   may still reference them as its origin. They can only be
                   removed once every replica has seen the delete, which
                   needs knowledge of all replicas: easy with a server,
                   hard peer to peer.

3. INTERLEAVING    two users typing different words at the same spot can
                   produce interleaved characters in some algorithms.
                   Kleppmann et al. documented this anomaly (2019), and
                   newer designs such as Fugue (2023) avoid it.
```

**`indexOf` is linear** in this sketch; real implementations keep a tree or a run-length encoded list indexed by ID, because a 100,000-character document with a long history makes linear scans the bottleneck.

**The comparison that matters:**

| Concern | OT with a central server | Sequence CRDT |
|---|---|---|
| Server required | Yes, to order operations | No; useful for relay and storage |
| Offline for days, then merge | Painful: transform cost grows with both sides' history | **Natural**: merge is the normal operation |
| Memory per character | **None beyond the text** | IDs plus tombstones, compressed |
| Correctness risk | Transform functions for every pair of op types | Merge proven once per data type |
| Intent on structured content | Custom rules per structure | Custom CRDT per structure |
| History and attribution | **Ordered op log is the history** | Available, but ordering is partial |
| Peer to peer | Impractical | **Natural** |

**The practical conclusion:** with an always-online client and a server that already exists for authentication, storage, and access control, OT with a central sequencer is a well-understood, memory-efficient choice, and it is what Google Docs has described using. If offline editing for long periods or peer-to-peer sync is a core requirement, a CRDT avoids the hardest part of OT. **And many modern systems are hybrids**: a server assigns a total order, and clients merge with CRDT-like rules against that order, which gets the CRDT's simple merge and OT's single history.

### 126.5.8 Deep dive 3: One owner per document, and the fence

**Every open document must have exactly one sequencer.** If two servers each accept operations for the same document, each assigns revision 1046 to a different operation, each broadcasts to its own clients, and the document forks. That is split brain (Chapter 48), and it is the worst failure this system can have, because it is silent.

**Assignment.** A coordination service (ZooKeeper or etcd, Chapter 51) holds a lease per open document. The gateway hashes `docId` to find the candidate owner, and that server acquires the lease before loading the document.

```
open document d_8f21
  gateway: consistent hash(d_8f21) -> collab-17
  collab-17: acquire lease /docs/d_8f21 (TTL 10 s, renewed every 3 s)
  collab-17: load latest snapshot (rev 1000) + ops 1001..1044 from the log
  collab-17: serve. All gateways route d_8f21 here while the lease holds.
```

**Leases alone are not enough**, because a server can pause (a long garbage collection, a VM migration) past its lease expiry and resume believing it still owns the document. Chapter 51's answer is a fencing token, and **this design gets one for free from the op log**: the append is conditional on `(doc_id, rev)` not existing.

```
collab-17 pauses for 15 s holding d_8f21 at rev 1044.
Lease expires. collab-40 acquires it, loads rev 1044, accepts an op as rev 1045.
collab-17 resumes, accepts an op, tries to append rev 1045.
  -> PRIMARY KEY conflict on (d_8f21, 1045)
  -> collab-17 knows it has lost ownership: it drops the session,
     tells its clients to reconnect, and acknowledges nothing.
```

```java
public void appendIfAbsent(String docId, long rev, String clientId, long seq,
                           String authorId, TextOp op) {
    int inserted = jdbc.update("""
        INSERT INTO doc_ops (doc_id, rev, client_id, client_seq, author_id, op)
        VALUES (?, ?, ?, ?, ?, ?)
        ON CONFLICT (doc_id, rev) DO NOTHING
        """, docId, rev, clientId, seq, authorId, codec.encode(op));
    if (inserted == 0) {
        // Someone else wrote this revision. We are not the owner any more.
        throw new OwnershipLostException(docId, rev);
    }
}
```

**Because revisions are dense and the append is conditional, the log itself guarantees a single history,** no matter what the leases, gateways, or clocks believe. Every other mechanism only has to be usually right.

**Hot documents.** A company all-hands document might have 3,000 people open at once. The per-document sequencer is a single thread of ordering, and broadcasting every keystroke to 3,000 sockets from one server is the bottleneck, not the transform.

```
editors (up to about 100)  -> connect to the owning collab server, full protocol
viewers (everyone else)    -> read-only fan-out tier:
                              subscribe to the document's op stream,
                              receive ops batched every 250 to 500 ms,
                              no presence broadcast for each viewer
```

**This is why products cap simultaneous editors.** Google's published help for its editors describes a limit of around one hundred people editing at once, with additional users able to view. The cap is not arbitrary: it bounds the per-document fan-out and presence traffic that a single sequencer must carry.

### 126.5.9 Presence, cursors, and comments

**Presence is ephemeral and must never enter the op log.** A cursor position is useful for a few seconds and worthless afterward, and storing it would multiply log volume several times over. It lives in the owning server's memory and is broadcast, throttled to a few updates per second, only to clients in the same document.

**But cursor positions are positions,** so they shift exactly like operations. A remote cursor at index 40 must move to 45 when someone inserts five characters before it. Clients transform remote cursors against every operation they apply, using the same insert rules as Section 126.5.6, and every cursor message carries the revision it was computed against.

**Comments are anchored ranges that must survive edits.** Storing `start=120, end=145` breaks as soon as anyone types above the comment. Two published approaches:

```
OT systems:    store the anchor with its revision; transform it forward
               through every later op when the document is opened, and
               periodically rewrite the stored anchor to a recent rev.

CRDT systems:  anchor to character IDs. "From c7@alice to d2@bob" never
               needs transforming; if both ends are deleted, the comment
               is orphaned and shown as detached.
```

### 126.5.10 Persistence, snapshots, and history

**The op log is the source of truth, and the document is a cache of it** (the event sourcing shape of Chapter 58). Loading a document by replaying a million operations would take seconds, so the owning server writes a snapshot periodically.

```
snapshot every 500 ops, or every 60 s of activity, whichever is first
open = load snapshot at rev S + replay ops S+1..head   (bounded: under 500)
```

**Compaction is required by the arithmetic of Section 126.5.2.** Keystroke-level ops are kept for a recent window, say 30 days, for fine-grained history and debugging. After that, consecutive operations by the same author within an editing session are composed into one, which is the coarse revision a user sees in "version history". OT's `compose` function, the same one the client uses to build its buffer, does the work.

**Restore is a new operation, never a rewrite.** Restoring revision 880 computes the operation that turns the current document into revision 880's content and commits it as revision 2,311. History stays append-only, other clients receive it like any edit, and the restore itself can be undone.

**Undo is per user, not global.** Pressing undo must revert my last change, not Bob's, even if Bob has typed since. The client keeps the inverse of each of its own operations and transforms that inverse against every later remote operation, so that undoing still targets the right characters.

### 126.5.11 Scaling

| Pressure | Mechanism | Chapter |
|---|---|---|
| Millions of connections | Stateless WebSocket gateways, horizontally scaled | 21, 73 |
| Ordering per document | One owner per open document, consistent hashing plus leases | 50, 51 |
| Op log write volume | Store partitioned by `doc_id`; group commit of ops arriving within a few ms for the same document | 42, 43 |
| Document load latency | Snapshots in object storage, cached near collab servers | 33 |
| Hot documents | Editor cap; read-only fan-out tier for viewers with batched ops | 55 |
| Global users | Owner placed in the region of the first editor; edits from other regions pay the round trip only for remote visibility, never for local echo | 45 |
| Derived data | Change stream to Kafka for search indexing, notifications, compaction | 53, 56 |

**Placement matters more than raw capacity for latency.** If a document's owner is in Virginia and every editor is in Sydney, every remote edit takes two trans-Pacific crossings. Placing the owner where the first editor opens it, and migrating it when the population of editors shifts, keeps most documents' editors close to their sequencer. Local echo is unaffected either way, which is the property that makes this tolerable at all.

### 126.5.12 Failure handling

| Failure | What happens | Recovery |
|---|---|---|
| Collab server crashes | Lease expires in about 10 s; clients see "reconnecting" | New owner loads snapshot plus log tail; clients reconnect, resend un-acked op with the same `(clientId, seq)`; duplicates deduplicated |
| Server paused past its lease | Stale owner tries to append | Conditional insert on `(doc_id, rev)` fails; stale owner drops the session |
| Op log store unavailable | Server cannot make ops durable | **Stop acknowledging**; clients keep editing locally and buffering; UI shows "saving"; never ack a non-durable op |
| Gateway crashes | Its clients disconnect | Reconnect through another gateway; catch up with `ops?from=baseRev` |
| Client offline for an hour | Large local buffer, large server history | On reconnect, transform the composed buffer against all missed ops; if the gap exceeds a threshold, fetch the snapshot and rebase |
| Transform bug causes divergence | Replicas differ silently | **Checksums**: clients periodically send a hash of their text at a revision; a mismatch forces a reload from the server's copy and pages the team |
| Poison operation crashes the server on apply | Every new owner crashes in turn | Validate ops before append; quarantine a document whose load fails repeatedly; serve it read-only |

**The checksum row deserves emphasis.** A transform function with a bug in one rare case causes divergence that no error ever reports, because every replica believes it applied operations correctly. **Comparing hashes of the document at the same revision is the only way to find out**, and production collaborative editors treat a checksum mismatch rate above zero as an incident.

## 126.6 Architecture Diagram

```mermaid
graph TB
    C1[Editor client A<br/>local echo, 1 op in flight] -->|WebSocket| GW[WebSocket gateways<br/>auth, route by docId]
    C2[Editor client B] -->|WebSocket| GW
    V[Viewers, thousands] -->|WebSocket| FO[Read-only fan-out tier<br/>batched ops]

    GW -->|consistent hash docId| CS[Collaboration server<br/>ONE owner per document<br/>transform, assign rev, broadcast]
    CO[(Coordination service<br/>lease per document)] -.-> CS

    CS -->|append IF ABSENT doc_id, rev<br/>THE FENCE| OL[(Op log<br/>partitioned by doc_id)]
    CS --> SS[(Snapshot store<br/>every 500 ops)]
    CS --> MD[(Metadata DB<br/>docs, ACL, comments)]
    CS --> FO

    OL --> K[Kafka change stream]
    K --> SI[Search indexer]
    K --> CP[History compaction]
    K --> NT[Mention notifications]
```

```
 editor A        editor B                 viewers (thousands)
    | local echo first, then send            |
    |  WebSocket                              v
    v                                 READ-ONLY FAN-OUT
 WEBSOCKET GATEWAYS  (stateless)      ops batched every 250-500 ms
    |  route by consistent hash(docId)        ^
    v                                         |
 COLLABORATION SERVER  (one OWNER per open document, via lease)
    |  transform op against ops since its baseRev
    |  assign rev = head + 1
    |  append to op log IF (doc_id, rev) ABSENT   <- the fence
    |  then ack sender, broadcast to others
    |
    +--> OP LOG          source of truth, partitioned by doc_id
    +--> SNAPSHOTS       every 500 ops: open = snapshot + short replay
    +--> METADATA DB     documents, ACL, comments
    +--> KAFKA           search index, history compaction, notifications

  presence (cursors): owner's memory only, throttled, NEVER in the log
  checksums: clients hash text at a rev; mismatch -> reload + page
```

## 126.7 Request Flow

```mermaid
sequenceDiagram
    participant A as Alice (client)
    participant S as Collab server (owner)
    participant L as Op log
    participant B as Bob (client)

    Note over A,B: both at rev 10, text "ship arrived"
    A->>A: type "ment" at 4, apply locally at once
    B->>B: delete pos 5, apply locally at once
    A->>S: op Insert(4,"ment"), baseRev 10, seq 3
    B->>S: op Delete(5), baseRev 10, seq 8
    S->>S: Alice's op: nothing since rev 10, unchanged
    S->>L: append (doc, 11) Insert(4,"ment")
    L-->>S: ok
    S-->>A: ack seq 3, rev 11
    S-->>B: remote rev 11 Insert(4,"ment")
    B->>B: transform against in-flight Delete(5), apply Insert(4,"ment")
    S->>S: Bob's op: transform Delete(5) against rev 11 -> Delete(9)
    S->>L: append (doc, 12) Delete(9)
    L-->>S: ok
    S-->>B: ack seq 8, rev 12
    S-->>A: remote rev 12 Delete(9)
    A->>A: apply Delete(9)
    Note over A,B: both show "shipment rrived" at rev 12
```

1. **Each client applies its own edit immediately,** so typing never waits on the network.
2. **Every operation carries the revision it was made against,** which is what makes rewriting possible.
3. **The server orders operations for the document** and transforms each against everything its author had not seen.
4. **The operation is durable before it is acknowledged or broadcast.** An edit someone else saw cannot later disappear.
5. **Clients transform incoming operations against their own unacknowledged ones,** so both sides arrive at the same text.

## 126.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Client sync engine | Local echo, one op in flight, buffer, transform remote ops | Sends ops without a base revision | Every op carries `baseRev`; one in flight |
| WebSocket gateway | Connection termination and routing | Routes a document to two servers | Routing advisory only; the log is the fence |
| Collaboration server | Per-document sequencer and transformer | Split brain after a pause | Lease plus conditional append on `(doc_id, rev)` |
| Transform functions | Rewrite concurrent ops | A rare case diverges silently | Property tests for TP1; production checksums |
| Op log | Durable ordered history | Acknowledging before durable | Ack only after the append commits |
| Dedup key | `(clientId, seq)` | Resent ops applied twice | Unique constraint, return original rev |
| Snapshots | Bounded load time | Replay of a million ops on open | Snapshot every N ops |
| Compaction | Bound history storage | Keystroke log kept forever | Compose ops older than the window into revisions |
| Presence | Cursors and selections | Stored in the log, multiplying volume | Memory only, throttled |
| Fan-out tier | Viewers of hot documents | Sequencer saturated by broadcast | Separate tier, batched delivery, editor cap |
| Checksums | Detect divergence | Divergence goes unnoticed | Periodic hash at a revision, alert on mismatch |

## 126.9 Production Example

**Google Docs** is the reference system for this chapter. Google described the rewrite that produced the modern Docs editor in a 2010 series of Google Drive blog posts, explaining that the editor uses operational transformation, that every change is stored as an operation in a revision history, and that the server merges concurrent changes so collaborators converge. **Google Wave's published OT whitepaper**, from the same period and the same lineage, describes the client-server protocol in Section 126.5.6, including the one-operation-in-flight rule, and credits the Jupiter collaboration system from Xerox PARC as its basis.

**Figma took a deliberately different path** and published why. Its 2019 engineering post on multiplayer explains that a design file is a tree of objects with properties rather than a text sequence, that OT was judged too complex for their needs, and that they built a server-authoritative system inspired by CRDTs: the server is the single authority, conflicts are resolved last-writer-wins per property per object, and the order of children is maintained with fractional indexing so concurrent reorders do not require transformation. **It is the clearest published example of matching the merge strategy to the shape of the data.**

**Microsoft's Fluid Framework**, which underlies Loop components, is publicly documented as a hybrid. An ordering service assigns a global sequence number to every operation and broadcasts it, and clients merge locally using distributed data structures that resolve against that sequence. The server never transforms anything, which keeps it thin, while clients get a single total order.

**Yjs and Automerge** are open-source CRDT libraries with published papers and benchmarks, used by many collaborative products for text and structured data, and they are the practical starting point for anyone building on CRDTs today. Their work on compressing per-character metadata is what made sequence CRDTs practical for large documents.

## 126.10 Advantages

- **Zero-latency local editing,** regardless of network distance.
- **Guaranteed convergence,** without locks or conflict prompts.
- **Intent preservation,** so concurrent edits combine the way people expect.
- **A complete, ordered history** falls out of the op log for free.
- **Per-document partitioning** means the system scales horizontally with no cross-document coordination.
- **The conditional append makes split brain impossible** to commit, even when leases fail.
- **CRDTs add offline and peer-to-peer editing** where those are required.

## 126.11 Limitations

- **OT transform functions are hard to get right,** and bugs cause silent divergence.
- **Every new structure** (tables, lists, drawings) needs new transform or merge rules.
- **CRDTs carry per-character metadata and tombstones,** which compression mitigates but does not remove.
- **A single sequencer per document caps concurrency** within one document.
- **Long offline periods are expensive under OT,** since transformation cost grows with both histories.
- **Convergence is not correctness of meaning:** two people fixing the same typo differently both succeed, and the result can read badly.
- **Keystroke-level history is very large** and must be compacted.

## 126.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Optimistic local apply | Zero-latency typing | Replicas briefly differ; needs OT or CRDT | Every keystroke waits a round trip |
| OT with central server | Small memory; ordered history; avoids TP2 | Server required; transform rules per op type | Need a CRDT or peer-to-peer OT, which is harder |
| Sequence CRDT | Offline and peer-to-peer merges | Metadata, tombstones, possible interleaving | Long offline merges become painful |
| One owner per document | Simple total order | Hot documents bottleneck | Split brain and forked documents |
| Conditional append fence | Single history guaranteed | One conditional write per op | Rely on leases alone, and pauses fork documents |
| Ack after durable append | Acknowledged edits never lost | A few ms added to remote visibility | Edits seen by others can disappear |
| Snapshots and compaction | Fast loads, bounded storage | Fine-grained history expires | Loads replay millions of ops; storage grows without bound |
| Editor cap and viewer tier | Sequencer protected | Large audiences cannot all edit | One popular document saturates a server |

The trade at the centre: **you accept that replicas disagree for a few hundred milliseconds in exchange for typing that never waits.** Everything else in the design, the transforms, the sequencer, the fence, and the checksums, exists to make sure that brief disagreement always resolves to one document.

## 126.13 Common Mistakes

- **Sending whole documents** and letting the last write win.
- **Sending positional operations without the revision they were made against.**
- **Broadcasting operations peer to peer and applying them in arrival order.**
- **Locking paragraphs for each keystroke,** trading divergence for unusable latency.
- **Acknowledging an operation before it is durable.**
- **Trusting leases alone** for document ownership, without a fence in the storage layer.
- **Inconsistent tie-breaking** for concurrent inserts at the same position.
- **Storing cursor positions in the op log.**
- **Anchoring comments to absolute offsets.**
- **Keeping keystroke-level history forever** without snapshots or compaction.
- **No divergence detection,** so transform bugs are invisible.
- **Implementing peer-to-peer OT** and discovering TP2 the hard way.
- **Choosing a CRDT for an always-online product** without budgeting for its memory and tombstone cost, or OT for an offline-first one.

## 126.14 Interview Questions

1. Why does last-write-wins fail for collaborative editing, and why do naive positional operations also fail?
2. Explain operational transformation with an example of an insert and a delete.
3. What is TP1, what is TP2, and why does a central server let OT avoid TP2?
4. How does a client handle remote operations while its own operation is unacknowledged?
5. How does a sequence CRDT avoid transformation? What does it cost?
6. When would you choose a CRDT over OT, and when the reverse?
7. How do you guarantee one sequencer per document, including during a garbage collection pause?
8. How would you support a document with three thousand simultaneous viewers?
9. How are cursors and comments kept correct as text changes around them?
10. How do you detect that two replicas have diverged?
11. Estimate the op log storage per day and explain what you would do about it.
12. How does undo work when several people are editing?

## 126.15 Production Best Practices

- **Apply local edits immediately;** never block typing on the network.
- **Attach the base revision to every operation,** and the client and sequence number for idempotency.
- **Order each document's operations on exactly one server,** placed near its editors.
- **Fence ownership in the storage layer** with a conditional append on `(doc_id, rev)`.
- **Make operations durable before acknowledging or broadcasting them.**
- **Keep one operation in flight per client** and compose the rest.
- **Property-test transform functions** for convergence across randomised concurrent operations.
- **Checksum replicas in production** and treat any mismatch as an incident.
- **Keep presence ephemeral,** throttled, and out of the log.
- **Snapshot every few hundred operations** and compact old history into revisions.
- **Cap simultaneous editors** and serve large audiences from a read-only tier.
- **Choose OT or CRDT from the offline requirement,** not from fashion.
- **Validate operations before appending** so a malformed op cannot crash every future owner.

## 126.16 Summary

Real-time collaborative editing has to satisfy three requirements at once: every keystroke appears locally with no delay, every replica converges to the same document, and every user's intent survives concurrent edits. Section 126.1 shows each naive approach dropping one of them. Saving whole documents with last-write-wins destroyed a quarter of concurrent saves. Sending positional edits and applying them as received made replicas diverge, because "position 5" means a different character once someone else has inserted text. Locking paragraphs fixed divergence and made typing wait 200 milliseconds per keystroke.

**The underlying problem is that positions are relative to a state, so every operation must carry the state it was made against.** Operational Transformation uses that state to rewrite an operation against every concurrent operation its author had not seen: an insert of four characters before a deletion shifts the deletion four places right. OT between arbitrary peers needs a second convergence property that has proven extremely hard to satisfy, so production systems in the Jupiter lineage, including Google Wave and Google Docs, put a server in the middle that imposes one order per document. The client keeps at most one operation in flight and composes everything typed while waiting, which keeps both the server's and the client's work linear and naturally batches on slow links.

**CRDTs remove positions entirely** by giving every character a permanent unique identifier, so operations commute and can be applied in any causal order without a server. That makes offline and peer-to-peer editing natural, at the cost of per-character metadata, tombstones that can only be collected once all replicas have seen a delete, and algorithm-specific anomalies such as interleaving. With an always-online product and a server that already exists, OT is a well-understood and memory-efficient choice; with long offline periods or no server, a CRDT avoids OT's hardest problems; and many current systems, Figma and Microsoft Fluid among them, are hybrids that use a server for ordering and CRDT-like rules for merging.

The system around the algorithm matters as much as the algorithm. **Each open document has exactly one owning server, and the op log's conditional append on document and revision makes a forked history impossible to commit**, even when a server pauses past its lease. Operations are durable before they are acknowledged. Presence is ephemeral and never logged. Snapshots bound load time and compaction bounds storage, which the arithmetic says is required, not optional. Hot documents need an editor cap and a read-only fan-out tier. And because a transform bug produces divergence that no replica ever reports, clients periodically checksum their text at a known revision, which is the only way to learn that convergence has failed.

## 126.17 Quick Revision Notes

- **Three requirements:** zero-latency local edits, convergence, intent preservation.
- **Positions are relative to a state.** Every op carries its base revision (OT) or character IDs (CRDT).
- **OT:** `transform(a, b)` rewrites a to apply after b. **TP1** = both orders converge.
- **Central server avoids TP2.** Jupiter, then Wave, then Docs.
- **Client: one op in flight, compose the rest.** Transform remote ops against in-flight and buffer.
- **Tie-break same-position inserts deterministically** (site ID), or replicas diverge.
- **CRDT:** unique permanent IDs, ops commute; costs metadata, tombstones, possible interleaving.
- **OT for online with a server; CRDT for offline or peer to peer; hybrids are common.**
- **One owner per document** via lease; **fence with conditional append on `(doc_id, rev)`.**
- **Durable before ack.** Idempotent resend via `(clientId, seq)`.
- **Presence is ephemeral,** never in the log. Cursors and comments are transformed like ops.
- **Snapshots every N ops; compact keystroke history** into revisions.
- **Hot documents:** editor cap plus read-only fan-out tier.
- **Checksums detect silent divergence.**

## 126.18 Mini Quiz

1. Alice inserts three characters at position 2 while Bob deletes the character at position 6, both from the same state. What does Bob's delete become on Alice's side, and why?
2. Why does OT with a central server not need TP2?
3. Why does the client keep only one operation in flight?
4. Why can a CRDT not simply remove a deleted character?
5. A collab server pauses for 15 seconds and its lease expires. What prevents a forked document?
6. Why must cursor positions carry a revision?
7. How would you notice that a transform function has a bug?

**Answers**

1. It becomes a delete at position 9. Alice's insertion of three characters at position 2 lies before Bob's target at position 6, so in Alice's document every character from position 2 onward has moved three places to the right, and the character Bob meant to delete is now at 9. Applying the delete at 6 unchanged would remove a different character, which is exactly Section 126.1's divergence. Alice's insert, transformed against Bob's delete, stays at 2 because the deletion happens after it. Both replicas then contain Alice's characters and lack the character Bob intended to remove, which is both convergence and intent preservation.

2. Because TP2 only matters when an operation can be transformed against the same set of concurrent operations in different orders on different sites, which happens when peers exchange operations directly and each sees them in its own order. With a central server, there is one authoritative order per document. The server transforms each incoming operation against a single linear sequence of committed operations, and each client transforms incoming server operations against its own small number of unacknowledged operations, so no site ever needs two different transformation paths to agree. Jupiter introduced this structure precisely because transformation functions satisfying TP2 had proven so hard to build correctly.

3. Because it keeps the transformation problem linear and bounded. If a client sent every keystroke without waiting, the server would have to transform each against a growing set of concurrent operations from the same client that it might or might not have received, and the client would need to track and transform many outstanding operations against every incoming one. With one in flight and everything else composed into a buffer, the client holds at most two outstanding operations and the server's base revision for each operation is unambiguous. It also batches automatically: on a slow connection more keystrokes accumulate in the buffer, so the message rate drops exactly when the network is worst.

4. Because another replica may concurrently insert a character whose origin is the deleted one, meaning "insert after character X", and that insert may arrive after the delete. If X were gone, the replica could not place the new character, or would place it differently from replicas that still had X, and convergence would fail. The deleted character therefore stays as a tombstone, invisible but addressable. It can only be removed once it is certain that every replica has seen the delete and no operation referencing it can still arrive, which is straightforward when a server tracks all replicas and genuinely difficult in a peer-to-peer setting.

5. The conditional append in the op log. The new owner loads the document and commits its next operation as the next revision. When the paused server resumes and tries to append its own operation at that same revision, the insert fails because `(doc_id, rev)` already exists. That failure tells it it has lost ownership, so it drops the session, acknowledges nothing, and tells its clients to reconnect. The lease is only an optimisation for routing; the storage layer is the fence, which is Chapter 51's fencing token principle with the revision number playing the role of the token.

6. Because a cursor position is an index into a specific version of the text, exactly like an operation. If Bob's cursor is reported at 40 against revision 1,045 and Alice's client has already applied revision 1,046, which inserted five characters at position 10, the correct position is 45. Without the revision, Alice's client cannot tell whether the cursor was computed before or after that insert, so cursors visibly jump to the wrong place in busy documents. With it, the receiving client transforms the cursor forward through the operations it has applied since that revision, using the same rules as for inserts.

7. Through checksums, because nothing else will tell you. A transform bug does not throw an error: each replica applies operations successfully and believes it is correct, and the replicas simply hold different text. Clients periodically send a hash of their document at a known revision, and the server compares it with the hash of its own copy at that revision. Any mismatch means divergence, so the client reloads from the server's copy and the event is reported. In testing, the complement is property-based testing that generates random concurrent operations, applies them in both orders, and asserts identical results, which finds most transform bugs before production.

## 126.19 Hands-on Exercise

**Part 1: reproduce the divergence.** Build two clients that broadcast positional operations through Redis pub/sub and apply them as received. Generate random concurrent inserts and deletes and measure how often the final texts differ.

**Part 2: implement transform.** Implement the `Transform` class from Section 126.5.6. Write a property test that generates two random concurrent operations against a random string, applies them in both orders with transformation, and asserts the results are equal. Break the tie-breaking rule deliberately and watch the test fail.

**Part 3: build the sequencer.** Implement `DocumentSession` with an in-memory history and the client state machine with one operation in flight. Add artificial latency of 300 milliseconds and confirm both clients converge while typing continuously.

**Part 4: add the fence.** Back the op log with PostgreSQL using the `doc_ops` table. Start two sequencers for the same document and confirm the second one's appends fail and it steps down rather than forking the document.

**Part 5: kill the owner.** Crash the sequencer mid-session. Bring up a new owner from snapshot plus log, reconnect the clients, resend unacknowledged operations, and confirm none is applied twice.

**Part 6: implement RGA.** Implement the `Rga` class, exchange operations between three replicas with random delays (respecting causality), and confirm convergence. Measure memory per visible character after a long session with many deletions.

**Part 7: detect divergence.** Add periodic checksums, then introduce a subtle transform bug. Confirm the checksum mismatch catches it within seconds.

**Part 8: hot document.** Connect 2,000 simulated viewers to one document and measure the sequencer's CPU. Move viewers to a fan-out tier with 300 millisecond batching and measure again.

## 126.20 Further Reading

- *Concurrency Control in Groupware Systems*, Ellis and Gibbs, SIGMOD 1989. The paper that introduced operational transformation.
- *High-Latency, Low-Bandwidth Windowing in the Jupiter Collaboration System*, Nichols, Curtis, Dixon, and Lamping, UIST 1995. The client-server OT protocol that Wave and Docs descend from.
- Google Wave Operational Transformation whitepaper, Wang and Mah, 2010.
- Google Drive blog, "What's different about the new Google Docs" series, 2010, on making collaboration fast with OT.
- *A Comprehensive Study of Convergent and Commutative Replicated Data Types*, Shapiro, Preguica, Baquero, and Zawirski, 2011.
- *Replicated Abstract Data Types: Building Blocks for Collaborative Applications*, Roh, Jeon, Kim, and Lee, 2011, introducing RGA.
- *Interleaving Anomalies in Collaborative Text Editors*, Kleppmann, Gomes, Mulligan, and Beresford, PaPoC 2019.
- *The Art of the Fugue: Minimizing Interleaving in Collaborative Text Editing*, Weidner and Kleppmann, 2023.
- Figma engineering blog, "How Figma's multiplayer technology works", Evan Wallace, 2019.
- Yjs and Automerge documentation, and the Microsoft Fluid Framework documentation on the ordering service.
- Chapter 18 of this book for convergence and CRDT fundamentals, Chapter 45 for multi-leader replication and conflict resolution, Chapter 51 for leases and fencing tokens, Chapter 58 for the op log as event sourcing, Chapter 73 for WebSockets, and Chapter 109 for file sync, the coarse-grained relative of this problem.

---

**Next chapter: Chapter 127, Zoom.** Real-time video for meetings of two to a thousand people: why peer-to-peer meshes collapse past a handful of participants, how SFUs and MCUs differ in where they spend bandwidth and CPU, and how WebRTC, simulcast, and congestion control keep a call alive on a bad network.
