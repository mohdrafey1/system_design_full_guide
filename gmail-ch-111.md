# Chapter 111: Gmail

## 111.1 Problem Statement

A webmail provider serves 6 million users. The design is the one that worked at 200,000: an open-source mail transfer agent (MTA) accepts SMTP, a delivery script inserts each message into a `messages` table in one PostgreSQL cluster, bodies and attachments are stored inline as `bytea`, and the web client runs `SELECT ... WHERE user_id = ? AND folder = 'INBOX' ORDER BY received_at DESC LIMIT 50`.

**In one quarter it fails five times, and each failure is a different system.**

**Storage.** The database reaches 41 TB. A full backup takes 31 hours, so backups overlap. A replica rebuild after a disk failure takes four days, during which the cluster runs without redundancy.

**Fan-out.** A customer's HR department sends a 12 MB PDF to an 80,000-person distribution list. The delivery script writes 80,000 copies: **960 GB in 22 minutes.** Replication lag reaches 45 minutes, and every user's inbox shows mail from three quarters of an hour ago.

**Search.** Searching for "invoice" runs `body ILIKE '%invoice%'` over a user's 140,000 messages and takes 26 seconds. At 9 a.m., 3,000 concurrent searches pin the database CPU at 100 percent, **and inbox loads for every user go from 80 milliseconds to 9 seconds.**

**Reputation.** One account is phished. The attacker sends 1.4 million spam messages in two hours from the provider's shared outbound IP addresses. The IPs land on a public blocklist, **and for three days about 40 percent of every user's legitimate outbound mail is rejected or filed as junk by the large receiving providers.**

**Durability, the quiet one.** During a database failover, the MTA kept answering `250 OK` to sending servers because it acknowledged after writing to a local disk queue that lived on the failed host. **About 11,000 messages accepted in a 90-second window are gone, and every sender believes they were delivered.**

**Email looks like CRUD on a messages table. It is five systems behind one protocol: a durable inbound pipeline that faces an adversarial internet, a per-user storage system that grows forever, a per-user search engine, a sync protocol for many devices, and an outbound sender whose reputation is shared by every user.** This chapter designs each of them.

## 111.2 Why This Problem Exists

**SMTP is store-and-forward, and `250 OK` is a legal promise.** Once a receiving server accepts a message, the sending server deletes its copy. If the receiver loses it, nobody has it. Every other durability decision in this chapter follows from that reply code.

**The inbound side is adversarial.** A large share of SMTP connections to any public mail server carry spam, phishing, or malware. The system spends much of its capacity saying no, and the cheaper it says no, the more capacity remains for real mail. This is Chapter 62's lesson with an attacker on the other side.

**Mailboxes only grow.** People rarely delete email. Storage per user rises every year, the oldest data is almost never read, and the newest data is read constantly. That is a tiering problem disguised as a database problem.

**Access is almost entirely per user.** Nobody queries across mailboxes. Listing, reading, searching, and syncing all happen inside one user's data, **which makes the user the natural partition key (Chapter 42) and makes global indexes unnecessary.**

**One message can have many recipients,** so a single inbound event can become tens of thousands of writes unless shared content is stored once.

**And outbound reputation is a commons.** Receiving providers judge mail partly by the sending IP and domain. One abusive account degrades delivery for everyone who shares those addresses.

## 111.3 Real World Analogy

A large post office with a private box for every resident.

**The loading dock** is the inbound MTA. Trucks (sending servers) arrive and hand over sacks. The dock clerk signs for a sack only after it is locked in the vault, because once the driver has a signature he throws away his copy of the manifest. **Signing before the vault is Section 111.1's quiet failure.**

**The screening desk** inspects sacks before sorting. Obvious junk from known bad senders is turned away at the dock without being opened. The rest is opened and examined.

**The newsletter problem.** A company mails the same thick brochure to 80,000 residents. A naive clerk photocopies it 80,000 times and stuffs every box. A smart clerk puts **one copy in the archive room and a slip in each box saying "brochure 7731, archive shelf 4".** That is single-instance storage.

**Every box has its own card index,** maintained by a librarian assigned to a group of boxes. When a resident asks "find every letter mentioning invoice", the librarian searches one small index, not every letter in the building. **That is per-user search.**

**Each resident has several keys** (phone, laptop, tablet). The box keeps a numbered logbook: "entry 51,204: letter added; entry 51,205: letter moved to archive". A key that last looked at entry 51,100 asks for everything since then. **That is the history log that drives sync.**

**Outgoing mail carries the post office's postmark.** If one resident posts a million fraudulent letters, other towns start refusing anything with that postmark. **So the post office meters each resident's outgoing volume and uses separate postmarks for different kinds of sender.**

## 111.4 Simple Explanation

**Five subsystems, each with its own hard problem:**

```
INBOUND      accept SMTP, authenticate, filter spam, durably store
             HARD PART: never lose a message after saying 250

STORAGE      per-user mailboxes, shared blobs, labels, threads
             HARD PART: exabytes, mostly cold, with fan-out on delivery

SEARCH       per-user inverted index, updated on delivery
             HARD PART: cheap queries on a single user's data

SYNC         web, mobile, IMAP clients converge on the same state
             HARD PART: deltas, not full reloads, across many devices

OUTBOUND     queue, sign, deliver to other providers, retry for days
             HARD PART: one abuser must not poison everyone's reputation
```

**The ideas that make it work:**

```
PARTITION BY USER         every read and write touches one user's data
MESSAGES ARE IMMUTABLE    the body never changes once delivered
LABELS ARE MUTABLE        read, starred, archived, trash: small metadata edits
CONTENT IS SHARED         bodies and attachments stored once, by hash
EVERY CHANGE IS LOGGED    a per-user history id drives device sync
ACK ONLY WHEN DURABLE     250 OK after a replicated write, never before
```

**The single most useful mental model:** a mailbox is a small, append-mostly database per user, of which there are over a billion. Design for one mailbox, then make the per-mailbox design cheap enough to run a billion times.

## 111.5 Technical Deep Dive

### 111.5.1 Requirements

**Functional:**

| Requirement | Notes |
|---|---|
| Receive mail from the internet | SMTP on port 25, from any server in the world |
| Send mail to the internet | Submission from clients, delivery to other providers with retries |
| List and read | Inbox and any label, newest first, grouped into conversations |
| Labels | A message can carry many labels; Inbox, Sent, Trash, Spam are labels too |
| Threads | Replies grouped into one conversation |
| Search | Full text plus operators: `from:`, `has:attachment`, `before:`, `label:` |
| Attachments | Up to 25 MB per message; larger files linked from storage (Chapter 109) |
| Spam and phishing filtering | Before delivery, with per-user feedback ("report spam") |
| Multi-device sync | Web, Android, iOS, IMAP clients, third-party apps via an API |
| Push | New mail appears on a phone within seconds |

**Non-functional:**

| Property | Target | Why |
|---|---|---|
| Durability | No accepted message is ever lost | `250 OK` is a promise (Chapter 12) |
| Availability | 99.9 percent or better for reading | Users treat email as infrastructure |
| Inbound availability | Can be lower | SMTP senders retry for days, so an inbound outage delays mail rather than losing it |
| Inbox latency | p99 under 200 ms | The page users open dozens of times a day |
| Search latency | p99 under 1 s | Interactive |
| Delivery latency | Seconds from SMTP accept to visible in inbox | Users notice minutes |
| Consistency | Read-your-writes per user | Archive a message, it must not reappear on refresh |

**Notice the asymmetry in the availability row.** SMTP was designed for unreliable networks, so a sending server that cannot reach you queues the message and retries. **Inbound can afford to fail closed with a temporary error; it cannot afford to fail open by acknowledging what it has not stored.** This is the opposite of most systems, and it simplifies the design considerably.

### 111.5.2 Back of the envelope

Using the methods of Chapters 75 to 79, with round assumptions rather than any provider's real figures:

```
USERS
  Accounts                        1.5 billion
  Daily active users              600 million

INBOUND MAIL (after spam is rejected)
  Messages delivered per account  30 per day (newsletters dominate)
  Delivered copies per day        1.5B x 30          = 45 billion
  Average rate                    45B / 86,400       ~ 520,000 per second
  Peak (3x)                                          ~ 1.6 million per second
  Rejected spam attempts          comparable to or larger than delivered mail,
                                  mostly rejected at connection time

OUTBOUND MAIL
  Sent per DAU                    5 per day
  Sent per day                    600M x 5           = 3 billion
  Average rate                                       ~ 35,000 per second

STORAGE
  Mean message size               50 KB (median is a few KB; attachments
                                  dominate the mean)
  Raw new data per day            45B x 50 KB        ~ 2.25 PB per day
  After compression (~2x on text) and partial dedupe ~ 1.2 PB per day
  Erasure coded at 1.5x overhead  (Chapter 110)      ~ 1.8 PB per day
  Per year                                           ~ 650 PB per year
  Metadata per message            ~1 KB (ids, labels, headers digest, snippet)
  Metadata per day                45B x 1 KB         ~ 45 TB per day

READS
  Inbox or label loads            600M x 15 per day  = 9 billion  ~ 105,000/s
  Message opens                   600M x 20 per day  = 12 billion ~ 140,000/s
  Sync requests (push-triggered)  roughly one per delivered message for users
                                  with a mobile device ~ 200,000/s

BANDWIDTH (Chapter 79)
  Inbound raw                     2.25 PB / 86,400 s ~ 26 GB/s ~ 210 Gbit/s average
```

**What the numbers say:**

1. **Storage is the dominant cost, not compute.** Hundreds of petabytes a year means tiering and erasure coding are requirements, not optimisations.
2. **Writes and reads are comparable in rate.** Unlike a social feed (Chapter 105), email is not overwhelmingly read-heavy: every delivered message is a write to a mailbox, an index, and a history log.
3. **Metadata is small enough for fast storage, bodies are not.** Split them: metadata on SSD-backed tablets, bodies in a blob store with hot and cold tiers.
4. **Per-user data is small even when the total is enormous.** An average mailbox of a few gigabytes, with a metadata footprint in the tens of megabytes, fits comfortably on one partition. That is why per-user partitioning works.

### 111.5.3 APIs

**Two kinds of interface.** The protocol interfaces (SMTP for inbound and submission, IMAP for legacy clients) are fixed by RFCs. The application API is yours to design, and the published Gmail API is a good model: REST resources for messages, threads, labels, and a history endpoint for incremental sync.

```http
GET  /v1/users/me/messages?labelIds=INBOX&maxResults=50&pageToken=...
GET  /v1/users/me/messages/{id}?format=metadata|full|raw
GET  /v1/users/me/threads/{threadId}
POST /v1/users/me/messages/{id}/modify      {"addLabelIds":[...], "removeLabelIds":[...]}
POST /v1/users/me/messages/send             {"raw": "<base64url RFC 5322 message>"}
GET  /v1/users/me/messages?q=from:billing@example.com has:attachment newer_than:30d
GET  /v1/users/me/history?startHistoryId=51100&historyTypes=messageAdded
POST /v1/users/me/watch                     {"topicName": "...", "labelIds": ["INBOX"]}
```

**The history response is the sync contract:**

```json
{
  "history": [
    { "id": "51204",
      "messagesAdded": [ { "message": { "id": "18c2f0a1", "threadId": "18c2f0a1",
                                        "labelIds": ["INBOX", "UNREAD"] } } ] },
    { "id": "51205",
      "labelsRemoved": [ { "message": { "id": "18c1e977" }, "labelIds": ["INBOX"] } ] }
  ],
  "historyId": "51205"
}
```

**Three design points worth copying:**

- **Archive is a label change,** not a move. `modify` with `removeLabelIds: ["INBOX"]` archives; adding `TRASH` deletes. One mutable field, not a folder hierarchy.
- **Pagination by opaque token,** never by offset (Chapter 69). A user with 300,000 messages scrolling deep into All Mail must not cause an `OFFSET 290000` scan.
- **History ids are monotonic per user, and history is retained for a bounded period.** The published Gmail API returns an error when `startHistoryId` is too old, and the client must then do a full sync. **That is the correct contract: unbounded change logs are unaffordable, so the API makes "you fell too far behind" an explicit, handled state.**

### 111.5.4 Data model

**Separate the four kinds of data by how they change and how big they are:**

| Data | Size per message | Mutability | Store |
|---|---|---|---|
| Message metadata (ids, thread, labels, snippet, header digest) | ~1 KB | Labels change often | Partitioned wide-column or relational store, SSD |
| Body and attachments | 5 KB to 25 MB | Immutable | Content-addressed blob store, tiered |
| Search index | 30 to 50 percent of text | Append, with deletes | Per-user inverted index |
| History log | ~50 bytes per change | Append only, expires | Same partition as metadata |

**One way to express the metadata**, using Spanner-style interleaved tables so that every row for a user is stored together on the same split:

```sql
CREATE TABLE Mailboxes (
  UserId       INT64 NOT NULL,
  HistoryId    INT64 NOT NULL,          -- last assigned change number
  UsedBytes    INT64 NOT NULL,
  QuotaBytes   INT64 NOT NULL,
) PRIMARY KEY (UserId);

CREATE TABLE Messages (
  UserId        INT64 NOT NULL,
  MessageId     INT64 NOT NULL,         -- unique within the user
  ThreadId      INT64 NOT NULL,
  InternalDate  TIMESTAMP NOT NULL,     -- when WE received it
  SpoolRef      STRING(64) NOT NULL,    -- idempotency key for redelivery
  BodyRef       STRING(64) NOT NULL,    -- SHA-256 of the stored body
  SizeBytes     INT64 NOT NULL,
  Snippet       STRING(200),
  HeaderDigest  BYTES(MAX),             -- From, To, Subject, Message-ID, References
  LabelIds      ARRAY<STRING(64)>,
) PRIMARY KEY (UserId, MessageId),
  INTERLEAVE IN PARENT Mailboxes ON DELETE CASCADE;

-- A label listing is the hottest read. Store it as its own sorted rows,
-- so "INBOX, newest 50" is one short range scan inside one user.
CREATE TABLE LabelIndex (
  UserId        INT64 NOT NULL,
  LabelId       STRING(64) NOT NULL,
  InternalDate  TIMESTAMP NOT NULL,
  MessageId     INT64 NOT NULL,
) PRIMARY KEY (UserId, LabelId, InternalDate DESC, MessageId),
  INTERLEAVE IN PARENT Mailboxes ON DELETE CASCADE;

CREATE TABLE History (
  UserId        INT64 NOT NULL,
  HistoryId     INT64 NOT NULL,
  ChangeType    STRING(32) NOT NULL,    -- MESSAGE_ADDED, LABEL_ADDED, ...
  MessageId     INT64 NOT NULL,
  LabelIds      ARRAY<STRING(64)>,
  ExpiresAt     TIMESTAMP NOT NULL,
) PRIMARY KEY (UserId, HistoryId),
  INTERLEAVE IN PARENT Mailboxes ON DELETE CASCADE;

CREATE UNIQUE INDEX MessagesBySpoolRef ON Messages (UserId, SpoolRef);
```

**The equivalent in a Bigtable-style store** is a single row key prefix:

```
row key                                       columns
u:000184467:m:18c2f0a1                        meta:thread, meta:labels, meta:body_ref ...
u:000184467:l:INBOX:<inverted ts>:18c2f0a1    (empty: the key is the index)
u:000184467:h:0000051204                      change record
```

**Why this shape:**

- **Every query starts with `UserId`,** so every read is a range scan on one partition and no query ever fans out across the cluster. This is Chapter 42's shard key decision made once and never revisited.
- **`LabelIndex` is a denormalised secondary index** you maintain yourself, in the same transaction as the label change. Reading an inbox is "seek to `(user, INBOX)`, read 50 rows", which is milliseconds regardless of mailbox size. Section 111.1's `ORDER BY received_at` against a 140,000-row user was the same query without the index.
- **Large users split naturally.** A key-range store (Bigtable, Spanner, HBase) splits a partition when it grows, so a shared support mailbox with ten million messages spans several splits without any special handling. A hash-sharded store would have to treat it as a hot shard (Chapter 42).
- **Bodies are referenced by content hash,** so the same attachment delivered to 80,000 users is stored once and referenced 80,000 times.

**Threads.** A thread is a `ThreadId` shared by related messages, assigned at delivery by matching the `In-Reply-To` and `References` headers against the user's recent messages, with subject normalisation as a fallback. Jamie Zawinski's threading algorithm is the classic description. **Threading is per user**, because two recipients of the same email may have different histories with it.

### 111.5.5 Hard part 1: accepting mail without ever losing it

**The inbound pipeline, in the order a message meets it:**

```
1. TCP connect          IP reputation lookup, connection rate limit per IP
                        -> most spam is refused HERE, before any bytes of content
2. EHLO / STARTTLS      TLS (Chapter 68); MTA-STS policy for senders that require it
3. MAIL FROM / RCPT TO  does the recipient exist? per-recipient rate limits
                        -> unknown recipients rejected with 550, cheaply
4. DATA                 receive the message (size limit enforced while streaming)
5. Authenticate         SPF (RFC 7208), DKIM (RFC 6376), DMARC (RFC 7489)
6. Durable spool        replicated write across zones
7. 250 OK               ONLY NOW is the message our responsibility
8. Async: parse, classify spam, deliver to each recipient's mailbox, index, push
```

**The order matters for cost.** Rejecting at step 1 costs a lookup and a TCP reset. Rejecting at step 8 costs receiving, storing, parsing, and running a classifier. **Push as much rejection as possible to the left,** which is Section 62.5.6's "the earlier a request is rejected, the cheaper it is" applied to SMTP.

**The acknowledgement rule, in code:**

```java
@Component
public class InboundDataHandler {

    private final DurableSpool spool;           // replicated across three zones
    private final MeterRegistry metrics;

    public InboundDataHandler(DurableSpool spool, MeterRegistry metrics) {
        this.spool = spool;
        this.metrics = metrics;
    }

    /**
     * Called when the sender has transmitted the full message and is
     * waiting for our reply to DATA. Whatever we return is a promise:
     * 250 means "this message is now my responsibility, delete yours".
     */
    public SmtpReply onData(SmtpEnvelope envelope, byte[] raw) {
        String spoolRef = sha256Hex(envelope.sessionId(), raw);
        try {
            // Returns only after two of three zones have the bytes on disk.
            spool.writeQuorum(spoolRef, envelope, raw, Duration.ofSeconds(5));
        } catch (SpoolUnavailableException | TimeoutException e) {
            metrics.counter("smtp.inbound.tempfail").increment();
            // 451 is a TEMPORARY failure. The sender keeps the message and
            // retries later, typically for several days. Nothing is lost;
            // delivery is merely delayed. This is the safe failure.
            return SmtpReply.of(451, "4.3.0 Temporary local problem, try again later");
        }
        metrics.counter("smtp.inbound.accepted").increment();
        return SmtpReply.of(250, "2.0.0 OK " + spoolRef);
    }

    private static String sha256Hex(String sessionId, byte[] raw) {
        try {
            MessageDigest d = MessageDigest.getInstance("SHA-256");
            d.update(sessionId.getBytes(StandardCharsets.UTF_8));
            d.update(raw);
            return HexFormat.of().formatHex(d.digest());
        } catch (NoSuchAlgorithmException e) {
            throw new IllegalStateException(e);
        }
    }
}
```

**This is the whole fix for Section 111.1's lost 11,000 messages.** The old MTA acknowledged after a local disk write on a host that then died. **A durable acknowledgement means a replicated one** (Chapter 12): the bytes must survive the loss of the machine that received them before you say 250.

**Duplicates are the price, and they are cheap to handle.** If the connection drops after the spool write but before the sender reads `250`, the sender retries and you receive the message twice. SMTP is at-least-once by design. **Delivery is made idempotent on `(UserId, SpoolRef)` and on the `Message-ID` header within a short window**, so the second copy is detected and dropped (Chapter 20).

**Spam filtering in layers:**

| Layer | Signal | Cost | Catches |
|---|---|---|---|
| Connection | IP reputation, rate per IP, reverse DNS | Microseconds | Botnets, known bad senders |
| Envelope | Recipient validity, sender domain age, SPF | Milliseconds | Directory harvesting, forged envelopes |
| Authentication | DKIM signature, DMARC policy alignment | Milliseconds | Spoofed domains, phishing that impersonates brands |
| Content | ML classifier on headers, body, URLs, attachments | Tens of milliseconds | Content spam, phishing pages, malware |
| User feedback | "Report spam", "Not spam", per-user filters | Asynchronous | Retrains models and personal rules |

**The classifier's output is a label, not a deletion.** Spam is delivered to the `SPAM` label so a false positive is recoverable. **Only the cheap early layers reject outright,** because rejecting at SMTP time is final and a misclassified invoice that was rejected is a lost invoice.

### 111.5.6 Hard part 2: storage, fan-out, and exabytes

**Delivery is where fan-out happens.** One accepted message with 80,000 local recipients becomes 80,000 mailbox writes. Those writes are small if the content is stored once.

```java
@Service
public class DeliveryWorker {

    private final BlobStore blobs;
    private final MessageParser parser;
    private final SpamClassifier spam;
    private final MailboxService mailboxes;

    public DeliveryWorker(BlobStore blobs, MessageParser parser,
                          SpamClassifier spam, MailboxService mailboxes) {
        this.blobs = blobs;
        this.parser = parser;
        this.spam = spam;
        this.mailboxes = mailboxes;
    }

    @KafkaListener(topics = "inbound.accepted", groupId = "delivery")
    public void deliver(AcceptedMessage accepted) {
        ParsedMessage msg = parser.parse(blobs.readSpool(accepted.spoolRef()));

        // Content is stored ONCE, keyed by its own hash. The 12 MB PDF sent
        // to 80,000 people costs 12 MB, not 960 GB.
        String bodyRef = blobs.putIfAbsent(msg.bodySha256(), msg.body());
        List<String> attachmentRefs = msg.attachments().stream()
                .map(a -> blobs.putIfAbsent(a.sha256(), a.bytes()))
                .toList();

        for (UserId rcpt : accepted.localRecipients()) {
            Verdict verdict = spam.classify(msg, rcpt);     // per user: personal filters
            mailboxes.deliver(rcpt, msg, bodyRef, attachmentRefs,
                              verdict.labels(), accepted.spoolRef());
        }
    }
}
```

```java
@Service
public class MailboxService {

    private final MessageRepository messages;
    private final LabelIndexRepository labelIndex;
    private final MailboxRepository mailboxRepo;
    private final OutboxRepository outbox;
    private final ThreadingService threading;

    // constructor injection omitted for brevity

    /**
     * One transaction, one user, one partition. No cross-user locking,
     * so 80,000 deliveries proceed in parallel across 80,000 partitions.
     */
    @Transactional
    public void deliver(UserId user, ParsedMessage msg, String bodyRef,
                        List<String> attachmentRefs, Set<String> labels,
                        String spoolRef) {
        // Idempotency: a crash after commit but before the Kafka offset was
        // committed redelivers this record. The second attempt is a no-op.
        if (messages.existsByUserIdAndSpoolRef(user, spoolRef)) {
            return;
        }

        Mailbox box = mailboxRepo.lockForUpdate(user);      // this user's row only
        long historyId = box.nextHistoryId();
        long threadId = threading.assign(user, msg.messageIdHeader(),
                                         msg.inReplyTo(), msg.references(),
                                         msg.normalisedSubject());

        Message m = Message.delivered(user, threadId, msg, bodyRef,
                                      attachmentRefs, labels, spoolRef);
        messages.save(m);
        labels.forEach(l -> labelIndex.save(new LabelIndexRow(user, l,
                                            m.internalDate(), m.id())));
        box.addUsedBytes(m.sizeBytes());
        box.appendHistory(historyId, ChangeType.MESSAGE_ADDED, m.id(), labels);

        // Transactional outbox (Chapter 52): the indexer and the push
        // service learn about this message if and only if it committed.
        outbox.save(new MessageAddedEvent(user, m.id(), threadId, labels, historyId));
    }
}
```

**Single-instance storage has a catch worth knowing.** Mass mail is rarely byte-identical: newsletters embed per-recipient tracking links and unsubscribe tokens, so the bodies differ and their hashes differ. **Deduplication works well for attachments and for genuinely identical internal mail, and poorly for marketing mail.** Estimate dedupe savings from your own traffic before counting on them.

**Deleting shared content is reference counting,** and reference counting at this scale is done lazily: a periodic job finds blobs with no live references and deletes them after a grace period. **Never decrement and delete synchronously,** because a race between a delete and a concurrent delivery referencing the same hash loses data.

**Tiering by age, because access is by age:**

```
HOT    last ~30 days      replicated, SSD-backed, in-region       most reads
WARM   ~30 days to ~1 yr  erasure coded, HDD                      occasional reads
COLD   older              erasure coded, dense HDD, fewer copies  rare reads, higher latency
```

**Metadata never tiers down.** Labels, snippets, and the label index stay on fast storage for the whole mailbox, so listing ten-year-old mail is as fast as listing today's. Only opening the body of an old message pays the cold-tier latency, and users tolerate a few hundred milliseconds there.

**Erasure coding** (Chapter 110) stores a blob as, for example, 6 data fragments and 3 parity fragments across 9 machines, surviving any 3 failures at 1.5x overhead instead of the 3x of triple replication. **At hundreds of petabytes a year, the difference between 1.5x and 3x is the single largest line in the infrastructure budget.**

### 111.5.7 Hard part 3: search inside one mailbox

**Section 111.1's `ILIKE` scan failed because it read every byte of every message.** An inverted index maps each term to the list of messages containing it, so a query reads only the postings for its terms.

**The key design decision is how to partition the index.** There are two choices, and the access pattern decides between them:

| Partitioning | A query touches | Good for | Bad for |
|---|---|---|---|
| **By term** (global index) | Few shards, but every user's postings for that term | Web search across all documents (Chapter 120) | Mail: every query reads postings for a billion users and filters to one |
| **By user** (document partitioned, routed by user) | **Exactly one shard** | Mail: every query is scoped to one user | Cross-user queries, which mail never needs |

**Mail search partitions by user, always.** Each user's index is small (a few megabytes to a few hundred), lives on one shard, and is queried alone. A query costs the same whether the system has a million users or a billion.

**With Elasticsearch-style routing,** the user id is the routing key, so both indexing and querying go to one shard:

```json
GET /mail-index-0042/_search?routing=184467
{
  "query": {
    "bool": {
      "filter": [
        { "term":  { "user_id": 184467 } },
        { "term":  { "from_addr": "billing@example.com" } },
        { "term":  { "has_attachment": true } },
        { "range": { "internal_date": { "gte": "now-30d" } } }
      ],
      "must": [
        { "match": { "body": "invoice" } }
      ]
    }
  },
  "sort": [ { "internal_date": "desc" } ],
  "size": 50,
  "_source": false
}
```

**The query returns message ids only** (`_source: false`); the client then fetches metadata from the mailbox store. The index answers "which messages", and the source of truth answers "what are they now". **That keeps labels, which change constantly, out of the index's hot path,** apart from the few (such as `label:`) that are indexed and updated asynchronously.

**Search operators map to fields**, which is why they are fast:

```
from:alice@x.com      -> term filter on from_addr
has:attachment        -> boolean field
newer_than:30d        -> range on internal_date
label:receipts        -> term on label_ids (updated from history events)
"quarterly report"    -> phrase query on body and subject
```

**Indexing is asynchronous,** consuming `MessageAdded` events from the outbox. A message is searchable a second or two after it appears in the inbox, which users never notice. **Indexing synchronously in the delivery transaction would couple delivery availability to search availability,** and a search outage would then stop mail.

**Attachments are indexed by extracting text** (PDF, Office documents) in a separate, rate-limited pipeline, because extraction is expensive and occasionally pathological. A malicious 25 MB PDF that takes a minute to parse must not stall delivery.

### 111.5.8 Sync and push across devices

**The problem.** A user has a phone, a laptop browser, a tablet, and an IMAP client in a desktop app. Each holds a local copy of part of the mailbox. When a message arrives or a label changes on any device, all of them must converge, without each one reloading 300,000 messages.

**The per-user history id is the answer.** Every change to a mailbox increments it, inside the same transaction as the change (Section 111.5.6). A device remembers the last history id it has seen and asks for everything after it.

```java
@RestController
@RequestMapping("/v1/users/me")
public class HistoryController {

    private final HistoryRepository history;
    private final MailboxRepository mailboxes;

    public HistoryController(HistoryRepository history, MailboxRepository mailboxes) {
        this.history = history;
        this.mailboxes = mailboxes;
    }

    @GetMapping("/history")
    public ResponseEntity<HistoryPage> since(@AuthenticationPrincipal MailUser user,
                                             @RequestParam long startHistoryId,
                                             @RequestParam(defaultValue = "500") int maxResults) {
        long oldestRetained = history.oldestRetainedId(user.id());
        if (startHistoryId < oldestRetained) {
            // The device has been offline longer than history is kept.
            // Make that an explicit state: the client must do a full sync.
            return ResponseEntity.status(HttpStatus.NOT_FOUND)
                    .body(HistoryPage.fullSyncRequired());
        }
        List<HistoryRecord> changes =
                history.findAfter(user.id(), startHistoryId, maxResults + 1);
        boolean more = changes.size() > maxResults;
        List<HistoryRecord> page = more ? changes.subList(0, maxResults) : changes;
        long latest = page.isEmpty()
                ? mailboxes.currentHistoryId(user.id())
                : page.get(page.size() - 1).historyId();
        return ResponseEntity.ok(new HistoryPage(page, latest, more));
    }
}
```

**Push tells devices when to ask, not what changed.** The push payload carries only "mailbox changed, history id 51205". The device then calls `history`. Keeping the payload tiny makes push cheap, avoids putting message content through a third-party push service, and means a lost push is harmless: the next push, or the next app open, catches up from the history id.

| Client | Mechanism |
|---|---|
| Android, iOS | Mobile push service (FCM, APNs) carrying a history id; app calls the history API |
| Web | A long-lived connection (Chapter 73 or 74) from the open tab, or polling when backgrounded |
| IMAP | `IDLE` command holds a connection open; server sends `EXISTS` and `EXPUNGE` updates |
| Third-party apps | Gmail API `watch`: change notifications published to a Pub/Sub topic the app owns |

**IMAP is the awkward one.** IMAP has folders, not labels, so a labels-based mailbox exposes each label as a folder and the same message appears in several of them. IMAP also numbers messages with per-folder UIDs, which the server must maintain as a mapping. **Supporting a 1990s protocol over a modern data model is a permanent translation layer,** and it is worth isolating it in its own service rather than letting folder semantics leak into the core store.

### 111.5.9 Outbound: delivering to the rest of the internet

**Sending is a queue with a very long tail.** Most outbound mail is delivered in seconds. Some receiving servers are slow, greylist first attempts, or are down for hours.

```
submit (API or SMTP submission, authenticated)
  -> per-account rate limit and abuse checks         (Chapter 62)
  -> write to the user's Sent label                    (user sees it immediately)
  -> enqueue for delivery, durably
  -> DKIM-sign with the domain's private key
  -> resolve recipient MX, connect, deliver
       2xx -> done
       4xx -> retry with backoff                       (Chapter 61)
       5xx -> permanent failure: bounce to sender
  -> after ~5 days of 4xx -> give up, bounce to sender
```

**Retry for days, not minutes.** RFC 5321 recommends continuing to retry for at least four to five days. A backoff schedule of minutes, then tens of minutes, then hours, with jitter, keeps load on a struggling receiver low while still delivering when it recovers.

**Reputation isolation is the hard part.** Section 111.1's provider let one phished account blocklist everyone. The defences:

- **Per-account sending limits,** low for new accounts and raised with good history. Consumer webmail providers publish daily sending limits for exactly this reason.
- **Velocity and content checks on outbound,** the same classifier as inbound pointed the other way. An account that suddenly sends thousands of messages with links to a newly registered domain is suspended before the thousandth message, not after the millionth.
- **Segregated IP pools:** established consumer accounts, new accounts, and bulk or transactional senders send from different addresses, so damage to one pool does not spread.
- **Authentication on everything:** SPF records listing your sending IPs, DKIM signatures on every message, and a DMARC policy for your domains. Since 2024, the large mailbox providers have required this of bulk senders, along with one-click unsubscribe (RFC 8058) and a low reported spam rate.

### 111.5.10 Scaling and failure handling

**Scaling** follows from per-user partitioning: add partitions, and the store rebalances key ranges. Every component except the blob store and outbound queues is sharded by user, and those two are sharded by content hash and by destination domain respectively.

| Failure | Effect | Handling |
|---|---|---|
| Spool zone lost | Messages in flight on that zone | Quorum write: two other zones hold every acknowledged message |
| Whole inbound region down | No new mail accepted there | MX records list several regions; senders try the next MX, then retry for days |
| Mailbox partition unavailable | That user's reads and deliveries fail | Deliveries stay queued in Kafka and are retried; reads fail over to a replica |
| Search cluster down | Search fails | Inbox, reading, and delivery are unaffected: indexing is asynchronous and catches up from the event log |
| Push service down | Phones show new mail late | Apps catch up from the history id on open; nothing is lost |
| Blob tier slow | Opening old mail is slow | Metadata and snippets still render; body loads lazily |
| Bad software release corrupts mailboxes | Replication faithfully copies the corruption | **Offline, versioned backups** outside the replication path (Section 111.9) |
| Outbound IP blocklisted | Mail to some providers rejected | Pool isolation limits the blast radius; shift traffic to a clean pool, fix the cause, request delisting |

**The last-but-one row is the one most designs miss.** Replication protects against hardware loss. **It does not protect against a bug that writes bad data,** because the bad write is replicated to every copy within seconds. Durability against software faults requires backups that a bad release cannot reach.

## 111.6 Architecture Diagram

```mermaid
graph TB
    subgraph Internet
        S[Sending mail servers]
        R[Receiving mail servers]
    end
    subgraph Clients
        W[Web]
        M[Mobile apps]
        I[IMAP clients]
    end

    S -->|SMTP :25| MX[Inbound MTA fleet<br/>IP reputation, rate limits<br/>SPF / DKIM / DMARC]
    MX -->|quorum write<br/>THEN 250 OK| SP[(Durable spool<br/>3 zones)]
    SP --> K[(Kafka: inbound.accepted)]
    K --> DW[Delivery workers<br/>parse, spam classify,<br/>thread, fan out per recipient]
    DW -->|store once by hash| BS[(Blob store<br/>hot / warm / cold<br/>erasure coded)]
    DW -->|one txn per user| MS[(Mailbox store<br/>partitioned by UserId<br/>messages, labels, history)]
    MS -->|outbox| EV[(Kafka: mailbox.events)]
    EV --> IX[Indexer] --> SI[(Search index<br/>routed by UserId)]
    EV --> PS[Push service] --> M
    EV --> WS[Web push connections] --> W

    W --> API[Mail API<br/>list, get, modify,<br/>search, history, send]
    M --> API
    I --> IG[IMAP gateway<br/>labels to folders]
    IG --> MS
    API --> MS
    API --> SI
    API --> BS

    API -->|send| OQ[(Outbound queue)]
    OQ --> OB[Outbound MTA<br/>DKIM sign, IP pools,<br/>retry up to ~5 days]
    OB -->|SMTP| R
```

```
  SENDING SERVERS                                   CLIENTS: web, mobile, IMAP
        |                                                 |            |
        | SMTP                                            |            | IMAP
        v                                                 v            v
  INBOUND MTA  -- reject cheaply: IP rep, rate,      MAIL API      IMAP GATEWAY
        |          unknown recipient, SPF/DKIM         |   |   |   (labels -> folders)
        | quorum write to 3 zones                      |   |   |        |
        v                                              |   |   |        |
  DURABLE SPOOL  -> only now: 250 OK                   |   |   |        |
        |                                              |   |   |        |
        v                                              |   |   |        |
  KAFKA inbound.accepted                               |   |   |        |
        |                                              |   |   |        |
        v                                              |   |   |        |
  DELIVERY WORKERS: parse, classify, thread            |   |   |        |
        |                 \                            |   |   |        |
        | metadata,        \ body + attachments        |   |   |        |
        | one txn per user  v (once, by SHA-256)        |   |   |        |
        v              BLOB STORE <--------------------+   |   |        |
  MAILBOX STORE  <-----------------------------------------+---|--------+
  (partitioned by UserId: messages, label index, history)      |
        | transactional outbox                                  |
        v                                                       |
  KAFKA mailbox.events --> INDEXER --> SEARCH INDEX <-----------+
        |                               (routed by UserId: one shard per query)
        +--> PUSH SERVICE --> "history id 51205" --> device calls /history
  
  OUTBOUND: API send -> rate limit -> queue -> DKIM sign -> IP pool -> MX
            4xx -> retry with backoff for ~5 days; 5xx -> bounce
```

## 111.7 Request Flow

**Flow 1: a message arrives and appears on a phone.**

```mermaid
sequenceDiagram
    participant S as Sending server
    participant MX as Inbound MTA
    participant SP as Spool (3 zones)
    participant K as Kafka
    participant D as Delivery worker
    participant MB as Mailbox store
    participant P as Push service
    participant Ph as Phone

    S->>MX: EHLO, STARTTLS, MAIL FROM, RCPT TO
    MX->>MX: IP reputation, recipient exists, rate limits
    S->>MX: DATA (message bytes)
    MX->>MX: SPF, DKIM, DMARC
    MX->>SP: write, wait for 2 of 3 zones
    SP-->>MX: durable
    MX-->>S: 250 OK
    Note over S,MX: the sender deletes its copy now
    SP->>K: inbound.accepted
    K->>D: consume
    D->>D: parse, spam classify, assign thread
    D->>MB: one transaction: message, label index, history 51205, outbox
    MB-->>P: MessageAdded (via outbox relay)
    P->>Ph: push: mailbox changed, history 51205
    Ph->>MB: GET /history?startHistoryId=51204
    MB-->>Ph: messagesAdded [18c2f0a1]
    Ph->>MB: GET /messages/18c2f0a1?format=metadata
```

**Flow 2: opening the inbox and archiving a message.**

```mermaid
sequenceDiagram
    participant C as Web client
    participant A as Mail API
    participant MB as Mailbox store
    participant B as Blob store

    C->>A: GET /messages?labelIds=INBOX&maxResults=50
    A->>MB: range scan LabelIndex(user, INBOX) newest 50
    MB-->>A: 50 message ids + metadata, snippets
    A-->>C: list (no bodies)
    C->>A: GET /messages/18c2f0a1?format=full
    A->>MB: metadata (BodyRef)
    A->>B: read body by hash
    B-->>A: body
    A-->>C: message
    C->>A: POST /messages/18c2f0a1/modify removeLabelIds=[INBOX]
    A->>MB: txn: update labels, delete LabelIndex row, history 51206
    A-->>C: 200
    Note over MB: other devices learn of 51206 via push and /history
```

1. **`250 OK` is sent only after a replicated write,** so no failure after that point can lose the message.
2. **Everything after acknowledgement is asynchronous and retryable,** driven from Kafka, and idempotent on `SpoolRef`.
3. **Each recipient's delivery is one transaction in one partition,** so fan-out parallelises perfectly.
4. **The inbox is a range scan on a maintained index,** independent of mailbox size, and returns no bodies.
5. **Every change advances the history id,** and devices sync by asking for changes since the last id they saw.

## 111.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Inbound MTA | Accept SMTP, reject cheaply | Accepts before durable, loses mail | Quorum spool write before `250` |
| Connection filter | IP reputation, rate limits | Expensive rejection, overloaded by botnets | Reject before `DATA`; per-IP limits |
| Authentication checks | SPF, DKIM, DMARC | Spoofed brand mail delivered | Enforce DMARC policy; weight in classifier |
| Durable spool | Holds accepted mail until delivered | Single-host disk | Replicated across zones |
| Delivery workers | Parse, classify, thread, fan out | Duplicate delivery on redelivery | Idempotent on `(UserId, SpoolRef)` |
| Spam classifier | Route to `SPAM` label | False positives lose real mail | Label rather than reject; user feedback loop |
| Blob store | Bodies and attachments | Duplicate content, unbounded cost | Content addressing, tiering, erasure coding |
| Mailbox store | Metadata, labels, threads, history | Cross-user queries, hot users | Partition by `UserId`; key-range splits |
| Label index | Fast listing per label | Sort at read time over whole mailbox | Maintained in the same transaction as labels |
| History log | Device sync | Unbounded growth | Bounded retention plus explicit full-sync state |
| Search index | Per-user full text | Global term partitioning, synchronous indexing | Route by user; index asynchronously |
| Push service | Wake devices | Content leakage, lost pushes | Payload is a history id only |
| IMAP gateway | Legacy protocol | Folder semantics leak into the core | Isolated translation layer |
| Outbound MTA | Deliver to other providers | Shared reputation poisoned | Per-account limits, IP pools, DKIM, velocity checks |
| Backups | Recovery from software faults | Replication copies the corruption | Offline versioned backups outside replication |

## 111.9 Production Example

**Gmail launched in 2004 with 1 GB of storage per user** at a time when competing webmail offered a few megabytes. That figure only made sense because Google's storage stack (GFS and later Bigtable, both described in published papers) made per-gigabyte cost low enough to give storage away. **The product decision was downstream of the infrastructure decision,** and that relationship is the core of Section 111.5.6.

**In February 2011, a storage software bug deleted mail from a small fraction of Gmail accounts** (Google said roughly 0.02 percent). Google's public post-incident write-up explained that the bug affected several copies of the data, because replicas are updated together, and that **mail was restored from tape backups** kept outside the live replication system. It is the clearest published example of Section 111.5.10's lesson: replication protects against hardware failure, and only independent backups protect against software that writes the wrong thing everywhere at once.

**The Gmail API's sync model** (message, thread, and label resources; a per-mailbox `historyId`; `history.list` returning changes since a given id; an error that tells the client to perform a full sync when the id is too old; and `watch` publishing change notifications to a Cloud Pub/Sub topic) is publicly documented and is the design shown in Sections 111.5.3 and 111.5.8. **Labels instead of folders,** with Inbox, Sent, Spam, and Trash as ordinary system labels, is also visible in the API.

**Google has written that Gmail's machine learning models block more than 99.9 percent of spam, phishing, and malware** from reaching inboxes, and has described adding TensorFlow-based classifiers on top of rule-based and earlier ML filters. The layered approach in Section 111.5.5 matches that public description at the level of shape, not detail.

**In 2024, Google and Yahoo both began requiring bulk senders to authenticate with SPF and DKIM, publish a DMARC policy, support one-click unsubscribe, and keep reported spam rates low.** This is Section 111.5.9 enforced from the receiving side, and it shows that outbound reputation is a shared, policed resource across the whole email ecosystem.

**JMAP (RFCs 8620 and 8621),** developed with significant input from Fastmail, is an open protocol that replaces IMAP's per-folder, connection-oriented model with a JSON API built around state strings and change queries. It is the standardised form of the history-id sync in Section 111.5.8, and worth reading as the design a modern mail system would choose if IMAP did not exist.

## 111.10 Advantages

- **Partitioning by user makes every operation single-partition,** so cost per operation does not grow with total users.
- **Acknowledging only after a replicated write** makes the durability promise of `250 OK` real.
- **SMTP's retry semantics let inbound fail safely,** so inbound outages delay rather than lose mail.
- **Content addressing stores shared attachments once,** turning mailing-list fan-out into small metadata writes.
- **Immutable bodies and mutable labels** keep the frequently changing data small and the large data write-once.
- **Per-user search indexes** keep every query on one shard.
- **History ids make multi-device sync incremental** and make a lost push harmless.
- **Tiering by age** matches storage cost to the real access pattern.

## 111.11 Limitations

- **Cross-user queries are expensive by design,** so features like organisation-wide e-discovery need a separate pipeline.
- **Deduplication saves less than expected** for personalised bulk mail.
- **Reference-counted blob deletion is slow and must be lazy,** so freed storage lags user deletes.
- **IMAP's folder model maps poorly onto labels,** and the translation layer is permanent.
- **Asynchronous indexing means a just-delivered message is briefly unsearchable.**
- **Spam classification is probabilistic,** so false positives and negatives never reach zero.
- **Outbound deliverability depends on other providers' judgement,** which you can influence but not control.
- **Very large single mailboxes** (shared support inboxes) stress per-user assumptions, such as a single history sequence per user.

## 111.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Partition by user | Single-partition reads and writes | Cross-user features need separate systems | Every query fans out across the cluster |
| Ack after quorum write | No accepted mail lost | Higher SMTP latency; occasional `451` | Mail silently lost on host failure |
| Label instead of reject for spam | False positives recoverable | Spam stored and indexed | Misclassified real mail is gone for good |
| Content-addressed blobs | Shared content stored once | Lazy reference-counted deletion | Mailing lists multiply storage by recipient count |
| Separate label index | Inbox in milliseconds at any mailbox size | Extra writes per label change | Sorting the whole mailbox at read time |
| Per-user search index | One-shard queries | No global term statistics | Every query reads every user's postings |
| Asynchronous indexing | Search outage does not stop mail | Brief window before a message is searchable | Delivery depends on search availability |
| Bounded history retention | Bounded storage for sync | Long-offline devices must full sync | Unbounded change log per user |
| Erasure coding for warm and cold | Roughly half the storage of replication | Slower reads and repairs | Storage cost doubles |
| IP pool segregation | One abuser cannot blocklist everyone | More IPs and routing logic | Section 111.1's three-day deliverability outage |

The trade at the centre: **email gives you a protocol that tolerates delay but not loss.** Spend latency freely to buy durability on the inbound path, and spend asynchrony freely everywhere after the acknowledgement, because users notice a lost message forever and a two-second delay never.

## 111.13 Common Mistakes

- **Acknowledging SMTP before the message is durably replicated,** the quiet failure of Section 111.1.
- **Storing bodies and attachments in the metadata database,** so the database grows with content rather than with messages.
- **Copying shared content per recipient,** multiplying storage by list size.
- **Sorting a user's whole mailbox at read time** instead of maintaining a per-label index.
- **A global, term-partitioned search index for mail,** so every query touches every shard.
- **Synchronous indexing in the delivery path,** coupling mail delivery to search uptime.
- **Rejecting at SMTP time on content-classifier verdicts,** so false positives are unrecoverable.
- **Putting message content in push payloads** instead of a history id.
- **Unbounded history logs,** or bounded ones without an explicit full-sync path.
- **Shared outbound IPs for all accounts with no per-account limits.**
- **Synchronous reference-count deletion of shared blobs,** racing with new deliveries.
- **Treating replication as backup.**

## 111.14 Interview Questions

1. Walk through what happens between a remote server connecting on port 25 and the message appearing on a user's phone.
2. When exactly may an SMTP server reply `250 OK`, and why?
3. How do you avoid storing a 12 MB attachment 80,000 times when it is sent to a large list?
4. How would you partition the mailbox store, and what queries become hard as a result?
5. Design search for a mail system. Why partition by user rather than by term?
6. How do multiple devices stay in sync without reloading the mailbox?
7. Where in the inbound pipeline should spam be rejected, and where should it only be labelled?
8. One account is compromised and starts sending spam. What stops it from damaging every user's deliverability?
9. Estimate the storage the system adds per year. Which design choices change that number most?
10. Replication is synchronous across three zones. Is the data safe? Against what?
11. How would you implement labels so that "Inbox, newest 50" is fast for a user with a million messages?

## 111.15 Production Best Practices

- **Acknowledge inbound mail only after a replicated write,** and return `4xx` on any doubt.
- **Reject as early in the SMTP conversation as possible,** and label rather than reject on content verdicts.
- **Partition everything by user,** and use a key-range store so large users split naturally.
- **Store bodies and attachments by content hash,** separate from metadata.
- **Maintain per-label indexes transactionally** with label changes.
- **Assign a per-user history id in the same transaction as every change,** and retain history for a bounded, documented period.
- **Push history ids, not content.**
- **Index asynchronously from an outbox,** with attachment extraction in an isolated, rate-limited pipeline.
- **Tier blobs by age and erasure code the cold tiers;** keep metadata hot.
- **Enforce per-account sending limits, outbound content checks, and IP pool segregation.**
- **Sign everything with DKIM and publish SPF and DMARC** for every domain you send from.
- **Keep offline, versioned backups** that a bad release cannot overwrite.
- **Monitor the `4xx` rate on inbound,** delivery lag from accept to visible, outbound bounce and complaint rates per pool, and spam false-positive reports.

## 111.16 Summary

An email service looks like a table of messages and is in fact five systems behind one protocol. Section 111.1's provider ran all five inside one PostgreSQL cluster and an MTA, and each failed differently: storage that could not be backed up, a mailing list that wrote 960 GB in twenty minutes, a search that took the inbox down for everyone, a phished account that blocklisted every user's outbound mail, and a failover that lost eleven thousand messages the senders believed were delivered.

**Inbound is governed by one rule: `250 OK` is a promise.** The sender deletes its copy when it hears it, so the message must already survive the loss of the machine that received it. The right implementation is a quorum write to a spool spread across zones before replying, and a temporary `4xx` reply on any doubt. SMTP senders retry for days, which makes this design forgiving: an inbound outage delays mail but never loses it, as long as nothing is acknowledged early. Rejection belongs as early as possible in the conversation, at the connection and envelope stages where it is cheap, while content-based spam verdicts become a label so that false positives remain recoverable.

**Storage is governed by the access pattern: everything is per user, bodies never change, and labels change constantly.** Partitioning by user makes every operation a single-partition operation, so a billion mailboxes cost a billion times one mailbox rather than something worse. Bodies and attachments go to a content-addressed blob store, which turns mailing-list fan-out into small metadata writes and makes the tiering and erasure coding that dominate the storage budget possible. A label index maintained in the same transaction as label changes makes the inbox a short range scan at any mailbox size.

**Search and sync both follow from the same per-user shape.** Search partitions the index by user rather than by term, so every query touches exactly one shard, and indexing runs asynchronously so that a search outage never stops mail. Sync is driven by a per-user history id assigned in the same transaction as every change: devices ask for changes since the last id they saw, push notifications carry only that id, and a device that has been offline longer than history is retained gets an explicit instruction to resynchronise.

Outbound mail is a queue with a long tail and a shared reputation. Retries run for days with backoff, every message is signed, and the defining defence is isolation: per-account limits, outbound content checks, and separate IP pools so that one compromised account cannot poison delivery for everyone. **And behind all of it sits the lesson from Gmail's own 2011 incident: replication protects against losing machines, and only independent backups protect against software that corrupts every replica at once.**

## 111.17 Quick Revision Notes

- **Five subsystems:** inbound, storage, search, sync, outbound.
- **`250 OK` only after a replicated (quorum) write.** On doubt, `451`: the sender retries for days.
- **Inbound can fail closed safely; it must never acknowledge early.**
- **Reject cheaply and early** (IP, rate, recipient, SPF); **label spam** on content verdicts rather than rejecting.
- **Partition by UserId.** Key-range store so large mailboxes split.
- **Metadata separate from blobs.** Bodies and attachments stored once by SHA-256.
- **Dedupe helps attachments, not personalised newsletters.**
- **Labels, not folders.** Archive = remove `INBOX` label.
- **Label index maintained in the same transaction** makes the inbox a range scan.
- **Search partitioned by user, routed to one shard;** indexed asynchronously from an outbox.
- **History id per user** drives sync; push carries only the id; too-old id means full sync.
- **Tier by age; erasure code warm and cold;** metadata stays hot.
- **Outbound:** per-account limits, IP pools, DKIM/SPF/DMARC, retry about five days.
- **Replication is not backup.**

## 111.18 Mini Quiz

1. Why is it acceptable for the inbound SMTP tier to be less available than the read path?
2. A message arrives with 80,000 local recipients and a 12 MB attachment. What gets written, and how much?
3. Why partition the search index by user rather than by term?
4. A phone has been offline for six weeks and history is retained for four. What happens when it reconnects?
5. Why should a content-based spam verdict usually label the message rather than reject it at SMTP time?
6. Three synchronous replicas in three zones hold every mailbox. What can still destroy mail?
7. Why does push carry a history id rather than the new message?

**Answers**

1. Because SMTP is store-and-forward with retries built in. A sending server that cannot connect, or that receives a temporary `4xx` reply, keeps the message in its own queue and retries on a backoff schedule, and RFC 5321 recommends continuing for at least four to five days. An inbound outage therefore delays mail without losing it, provided the receiver never acknowledges a message it has not durably stored. The read path has no such safety net: a user who cannot open their inbox is simply failed. The asymmetry lets you choose the conservative option on inbound, replying `451` whenever the spool quorum is in doubt, at almost no cost to users, which is the opposite of most request paths where failing closed is expensive.

2. One accepted message in the spool, one copy of the body and one copy of the attachment in the blob store (keyed by their SHA-256 hashes), and then 80,000 small metadata transactions, one per recipient mailbox, each writing a message row of about a kilobyte, a label index row, a history record, and an outbox event. That is roughly 12 MB of content plus on the order of 100 to 200 MB of metadata and index rows in total, against 960 GB if the attachment were copied per recipient. Because each transaction touches only one user's partition, the 80,000 deliveries run in parallel across the cluster with no shared lock, and because delivery is idempotent on the spool reference, a worker crash part-way through simply redelivers the remaining recipients without duplicating the ones already done.

3. Because every mail search is scoped to a single user. A term-partitioned index puts all postings for "invoice" in one place, which is efficient for web search where a query wants matches across all documents, but for mail it means reading the postings for every user who has ever received that word and discarding all but one user's entries. A user-partitioned index routed by user id places each user's entire index on one shard, so a query touches exactly one small index and its cost is independent of the total number of users. The loss is global term statistics for relevance scoring, which matters little because mail search is ordered primarily by date and filtered by structured operators.

4. The phone asks for history since its last known id, the server sees that id is older than the oldest retained history record, and it returns an explicit "full sync required" response (the published Gmail API returns an error status for exactly this case). The client then discards its local change cursor, fetches the current list of message ids for the labels it caches, reconciles them against its local store, and records the current history id as its new starting point. Making this an explicit, documented state is the important part: an unbounded history log would be unaffordable, and a bounded one that silently returned a partial delta would leave the device permanently inconsistent.

5. Because rejection at SMTP time is final from your side: the sender receives a permanent failure, may or may not bounce it to a human, and the message never exists in your system. Content classifiers are probabilistic, so some legitimate mail, an invoice from a small company with a new domain, for example, will be misclassified. Delivering it to the `SPAM` label keeps that error recoverable, lets the user mark it "Not spam" which in turn retrains the model, and costs only storage for messages that are mostly deleted automatically after a retention period. The cheap, high-confidence signals, such as a known botnet IP or an unknown recipient, are the ones that should reject outright, early in the conversation.

6. Anything that writes wrong data through the normal write path. A software bug in a new release, an operator running a mistaken bulk operation, or a corrupted migration is replicated to all three zones within seconds, exactly as a correct write would be, so synchronous replication faithfully preserves the damage. Replication protects against losing hardware, a disk, a host, or a zone, and nothing else. Protection against software faults needs backups that are taken independently, versioned, and stored where the live system cannot overwrite them, which is how Gmail restored mail in its 2011 incident.

7. Because the history id is all the device needs to fetch exactly the right changes, and everything else is a liability in the payload. Mobile push goes through third-party services (FCM, APNs) with payload size limits, so keeping message content out of it is both a privacy property and a size constraint. A history id also makes push idempotent and loss-tolerant: if a push is dropped or arrives out of order, the next one, or simply the next app open, fetches all changes since the device's last seen id. A push that carried the message itself would need its own ordering and delivery guarantees, duplicating what the history log already provides.

## 111.19 Hands-on Exercise

**Part 1: lose a message.** Write a minimal SMTP receiver (Apache James, SubEthaSMTP, or a few hundred lines of Netty) that replies `250` after writing to a local file. Send 10,000 messages with a load tool and kill the process mid-run. Count how many acknowledged messages are missing. Then change it to write to a three-node replicated store (Kafka with `acks=all` and `min.insync.replicas=2` is enough) before replying, repeat, and confirm the count is zero.

**Part 2: make delivery idempotent.** Make the delivery worker crash randomly after committing a mailbox transaction but before committing its Kafka offset. Without the `(UserId, SpoolRef)` uniqueness check, count duplicates; with it, confirm there are none.

**Part 3: fan-out with and without content addressing.** Deliver one message with a 10 MB attachment to 10,000 local users, first copying the attachment per user and then storing it once by hash. Compare bytes written, time taken, and replication lag on the metadata store.

**Part 4: the inbox query.** Load one user with 500,000 messages. Time "Inbox, newest 50" using `ORDER BY ... LIMIT` without an index, with a composite index on `(user_id, label, received_at DESC)`, and with a separately maintained label index table. Then archive a message and confirm the label index is updated in the same transaction.

**Part 5: per-user search.** Index 1,000 users' mail into an Elasticsearch cluster of four shards, once with default routing and once with `routing=user_id`. Run the same search for one user and compare the number of shards queried and the latency under concurrent load.

**Part 6: history-based sync.** Implement the `/history` endpoint with a retention window of 1,000 changes. Write a client that syncs incrementally, then take it offline long enough to fall outside the window and confirm it receives the full-sync response and recovers correctly.

**Part 7: outbound reputation.** Simulate 100 accounts sending normal mail and one compromised account sending 50,000 messages an hour. Add a per-account rate limit with a low default for new accounts and a velocity check, and measure how many messages the bad account sends before it is suspended.

**Part 8: replication is not backup.** Introduce a "bug" that clears the labels of every message for a set of users, and watch it replicate. Restore those users from a nightly snapshot plus the history log, and measure how much recent change you can recover.

## 111.20 Further Reading

- RFC 5321 (SMTP) and RFC 5322 (Internet Message Format), especially the sections on reply codes and retry behaviour.
- RFC 7208 (SPF), RFC 6376 (DKIM), RFC 7489 (DMARC), and RFC 8461 (MTA-STS), for inbound authentication and outbound deliverability.
- RFC 3501 and RFC 9051 (IMAP), and RFC 8620 and RFC 8621 (JMAP), for the old and new sync protocols.
- The Gmail API reference, especially the guides on synchronisation (`history.list`) and push notifications (`watch` with Cloud Pub/Sub).
- Google's 2011 Gmail blog posts on the storage bug and the restoration from tape backups.
- Google's Gmail sender guidelines and the 2024 bulk sender requirements.
- *Bigtable: A Distributed Storage System for Structured Data* (Chang et al., OSDI 2006) and *Spanner: Google's Globally-Distributed Database* (Corbett et al., OSDI 2012), for the storage model behind per-user partitioning.
- Jamie Zawinski's "message threading" description, for the classic threading algorithm.
- Chapter 12 (Durability), Chapter 20 (Idempotency), Chapter 42 (Sharding), Chapter 52 (the outbox pattern), Chapter 53 (Kafka), Chapter 61 (Retry Patterns), Chapter 62 (Rate Limiting), Chapters 75 to 79 (estimation), Chapter 109 (Google Drive and Dropbox, for large attachments), Chapter 110 (Distributed File Storage, for erasure coding), and Chapter 120 (Search Engine, for the term-partitioned alternative).

---

**Next chapter: Chapter 112, Slack.** Real-time team messaging, where every message must reach every online member of a channel within a fraction of a second: persistent connections at scale, channel-based fan-out through stateful servers, and why a Monday morning reconnect can be harder than a day of normal traffic.
