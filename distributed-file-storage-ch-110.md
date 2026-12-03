# Chapter 110: Distributed File Storage

## 110.1 Problem Statement

A company's data platform stores 60 PB: application logs, user-uploaded photos, database backups, and the tables its analytics jobs scan every night. It runs on an HDFS-style cluster built five years ago: one metadata server, 400 storage nodes in 10 racks, three replicas of every block. Over one year it fails in four ways.

**The metadata server runs out of room to think.** The cluster holds 480 million files, most of them under 100 KB, plus their blocks and directories: about a billion objects, each held in the metadata server's memory at roughly 150 bytes. **That is 150 GB of heap,** and full garbage collection pauses now last over a minute. During each pause every read and every write in the cluster stops. A restart takes 50 minutes while the server reloads its image and waits for block reports from 400 nodes.

**A power distribution unit fails and rack 7 goes dark.** A custom ingestion client had bypassed rack-aware placement and chosen nodes at random. With 300 million blocks spread randomly over 10 racks, about 1 in 1,000 blocks has all three copies in any given rack: **roughly 300,000 blocks become unreadable for four hours.** Had the rack's disks been destroyed rather than unpowered, it would have been 300,000 lost blocks.

**A 16 TB disk fails, and re-replication copies its contents to one replacement disk at about 150 MB/s.** That takes 30 hours. During those 30 hours every block that lived on the failed disk is down to two copies. Once that year, two more disks holding copies of the same blocks fail inside the window, and **14 blocks are lost permanently,** including part of a quarterly financial backup.

**And the storage bill is three times the data.** 60 PB stored three times is 180 PB of raw disk, and 70 percent of it has not been read in 90 days.

**A distributed file system is not a big disk. It is a metadata service and a data service with different scaling laws, a placement policy that decides which failures you survive, and a redundancy scheme that decides what durability costs.**

## 110.2 Why This Problem Exists

**Disks fail constantly at scale.** Published fleet statistics put annual hard drive failure rates at around 1 to 2 percent. With ten thousand disks, that is a failure every few days, forever. Failure is not an incident; it is the steady state, and the system must repair itself faster than failures accumulate.

**Failures are correlated.** Disks share hosts, hosts share racks, racks share power and switches, and whole batches of disks share firmware. A redundancy scheme that assumes independent failures is wrong exactly when it matters.

**Metadata and data scale differently.** Data grows with bytes; metadata grows with the number of objects. A system that holds metadata on one machine is limited by object count long before it runs out of disk, and small files make that limit arrive early.

**Repair time is a durability parameter.** Data is lost only when enough failures overlap within the repair window. A design that repairs a disk onto one target disk makes the window as long as that disk's write bandwidth allows, which at 16 TB is more than a day.

**And replication is expensive.** Three copies tolerate two failures at 200 percent overhead. Erasure coding tolerates more failures at a fraction of the overhead, with costs of its own that the design must absorb.

## 110.3 Real World Analogy

A national library that never loses a book.

**The catalogue is separate from the shelves.** Readers consult the catalogue to learn where a book is, then fetch it from the shelf themselves. The catalogue clerks never carry books; the shelving staff never answer questions about what exists. **That is the separation of metadata and data,** and it is why the library can add shelving staff without adding clerks.

**One catalogue clerk for the whole country works until the collection grows.** Then the queue at the catalogue desk is the library's speed limit, and when the clerk takes a break, the whole library stops. That is the single metadata server.

**Three photocopies of every book, stored in different buildings,** is replication. If two copies are in the same building and it floods, both are gone. **Placing copies in different buildings, on different power grids,** is failure-domain-aware placement.

**When a shelf collapses, recopying all of its books on one photocopier** takes a month. **Asking a thousand branches to each recopy a few books** takes an afternoon. That is declustered repair.

**And instead of three full copies, the library can split each book into ten parts and add four "recovery" parts** computed from the ten, storing all fourteen in fourteen different buildings. Any ten of the fourteen are enough to reconstruct the book. **Four buildings can burn down and nothing is lost, and the library stores 1.4 books' worth of paper instead of three.** That is erasure coding. The catch: to rebuild one lost part, someone must collect ten others.

## 110.4 Simple Explanation

**A distributed file store splits data into large chunks, stores redundant copies or coded fragments of each chunk on many machines across separate failure domains, and keeps a separate, strongly consistent metadata service that maps names to chunks.**

Three families share that shape:

```
MASTER-BASED FILE SYSTEMS   GFS (2003), HDFS
  one metadata server holds the namespace in memory
  large blocks (64 MB GFS, 128 MB HDFS), 3 replicas
  built for huge sequential files and batch analytics
  limit: object count bounded by one machine's memory

OBJECT STORES               Amazon S3, Azure Blob, Google Cloud Storage, Ceph RGW
  flat namespace: bucket + key -> immutable object
  metadata sharded across many machines
  erasure coding for most data
  built for any size, any count, HTTP access

HASH-PLACED STORES          Ceph RADOS (CRUSH)
  placement COMPUTED from the object name and a cluster map
  no lookup table for data location at all
```

**The two redundancy schemes:**

| | 3-way replication | Reed-Solomon (10, 4) |
|---|---|---|
| Raw bytes per logical byte | 3.0 | 1.4 |
| Failures tolerated | 2 | 4 |
| Bytes read to repair one lost piece | 1 piece | 10 pieces |
| Read path | Read any copy | Read the data fragments (or decode if one is missing) |
| Small objects | Fine | Wasteful unless packed into large stripes |
| Typical use | Hot data, metadata, recently written data | Warm and cold bulk data |

**The design rules that fix Section 110.1:**

```
1. Metadata is SHARDED (or federated), not on one machine.
2. Small objects are PACKED into large extents; metadata counts extents.
3. Every piece of a chunk lives in a DIFFERENT failure domain.
4. Repair is DECLUSTERED: many sources, many targets, in parallel.
5. Bulk data is ERASURE CODED; replicate first, encode when sealed.
```

## 110.5 Technical Deep Dive

### 110.5.1 Requirements

The design target is an S3-style object store that also serves analytics workloads.

**Functional requirements**

- `PUT`, `GET`, `HEAD`, `DELETE` objects identified by bucket and key, from bytes to 5 TB.
- Range reads (`GET` with `Range`), so analytics engines read only the columns or row groups they need.
- Multipart upload, so large objects upload in parallel and resume after failure.
- `LIST` keys by prefix in lexicographic order, with pagination.
- Versioning and lifecycle rules (expire, or move to a colder storage class after N days).
- Presigned URLs for direct client upload and download.

**Non-functional requirements** (Chapter 6)

| Property | Target | Notes |
|---|---|---|
| **Durability** | 11 nines per object per year | Chapter 12; the defining promise |
| **Availability** | 99.99 percent for reads | Deliberately a weaker promise than durability |
| **Consistency** | Strong read-after-write for PUT, overwrite, DELETE, and LIST | Users and analytics engines should never see stale listings |
| **Throughput** | Aggregate read bandwidth of hundreds of Gbps | Analytics scans |
| **Latency** | First byte under 100 ms p99 for hot objects | Not a database; tens of milliseconds is normal |
| **Cost** | Raw bytes per logical byte well under 2 | The bill is disks and power |
| **Scale** | Tens of billions of objects, hundreds of PB | Object count, not just bytes |

**Durability and availability are different promises,** and a good design states both: an object may occasionally be unreadable for minutes during a failure, and it is essentially never lost.

### 110.5.2 Back of the envelope estimates

Chapters 75 to 79. 60 PB logical today, growing 2 PB per month.

**Disks (Chapter 77):**

```
disk size                         16 TB HDD
usable fill target                80% (room for repair and rebalancing)

3x replication:  60 PB x 3   = 180 PB raw / (16 TB x 0.8) = ~14,000 disks
RS(10,4):        60 PB x 1.4 =  84 PB raw / (16 TB x 0.8) =  ~6,600 disks

the erasure-coded cluster needs fewer than half the disks, hosts,
racks, power, and floor space
```

**Failures:**

```
annual failure rate ~1.5%
14,000 disks x 1.5% = ~210 disk failures per year = ~4 per week
 6,600 disks x 1.5% = ~100 disk failures per year = ~2 per week

plus host failures, rack power events, and planned maintenance,
which are more frequent than disk failures and correlated
```

**Repair is never idle.** Several disks are always being rebuilt, so repair bandwidth is a permanent line item, not an emergency reserve.

**Repair time, the number that killed 14 blocks in Section 110.1:**

```
rebuild 16 TB onto ONE replacement disk at 150 MB/s:
  16 TB / 150 MB/s = ~107,000 s = ~30 hours

DECLUSTERED: the failed disk's chunks are spread over ~1,000 other disks,
and each lost chunk is rebuilt onto a different target.
The limit becomes the cluster's repair network budget, say 200 Gbps = 25 GB/s:

  replication: read 16 TB             16 TB / 25 GB/s  = ~11 minutes
  RS(10,4):    read 10 x 16 TB = 160 TB      / 25 GB/s = ~1.8 hours
```

**Erasure coding trades disk count for repair traffic:** ten times more bytes read per repair. Section 110.5.9 shows how local reconstruction codes cut that back.

**Why repair time matters so much.** With RS(10,4), data is lost only if 5 of a stripe's 14 fragments are lost before repair completes. If `p` is the chance a given disk fails within the window, the chance for one stripe scales with `p` to the fifth power. **Halving the repair window reduces the probability of loss by a factor of 2^5 = 32.** With independent failures and a two-hour window, the arithmetic gives numbers so small they are meaningless; **the real threats are correlated failures** (a rack, a power feed, a firmware bug across a disk model, an operator deleting the wrong thing), which is why placement across failure domains matters more than the code parameters.

**Metadata (Chapter 77):**

```
objects                            20 billion (average 3 MB, heavily skewed:
                                   80% under 100 KB, most bytes in large objects)
metadata per object                ~1 KB (key, version, size, ETag, class,
                                   timestamps, pointer to its extents)
total                              20 B x 1 KB = ~20 TB
replicated 3x on SSD               ~60 TB

-> cannot live in one machine's memory: shard it (Chapter 42)
```

**Request rates (Chapter 76):**

```
GET   ~200,000 per second (analytics fan-out, photo serving)
PUT    ~50,000 per second (mostly small: logs, thumbnails)
LIST    ~5,000 per second (each returns up to 1,000 keys)
read bandwidth for nightly scans:  5 PB/day -> ~460 Gbps average
```

**Small objects dominate request counts; large objects dominate bytes.** The design must handle both: a metadata tier sized for tens of billions of entries and high request rates, and a data tier sized for bandwidth.

### 110.5.3 APIs

The S3 API has become the de facto standard, and most object stores implement it.

```
PUT    /{bucket}/{key}                         single request upload (S3: up to 5 GB)
GET    /{bucket}/{key}         Range: bytes=...  full or ranged read
HEAD   /{bucket}/{key}                         metadata only
DELETE /{bucket}/{key}                         delete (or add a delete marker if versioned)
GET    /{bucket}?list-type=2&prefix=logs/2026/12/&delimiter=/&continuation-token=...

multipart upload, for large objects:
POST   /{bucket}/{key}?uploads                 -> uploadId
PUT    /{bucket}/{key}?partNumber=7&uploadId=... -> ETag of part 7
POST   /{bucket}/{key}?uploadId=...              complete: ordered list of (part, ETag)
DELETE /{bucket}/{key}?uploadId=...              abort
```

In S3, parts are at least 5 MB (except the last), there can be up to 10,000 of them, and objects can reach 5 TB. **Multipart upload is the large-file equivalent of Chapter 109's chunked upload:** parts upload in parallel, any failed part is retried alone, and the object becomes visible atomically only when the complete request succeeds.

**Directories do not exist.** The namespace is flat: `logs/2026/12/03/app.log` is one key containing slashes. A `LIST` with `delimiter=/` groups keys by the next slash and returns "common prefixes", which clients display as folders. **The consequence: renaming a "folder" means copying and deleting every object under the prefix,** which is why analytics engines that commit by renaming a temporary directory perform badly on plain object stores, and why some services add a true hierarchical namespace (Azure Data Lake Storage Gen2, for example) where a directory rename is one atomic metadata operation, the same ID-versus-path lesson as Chapter 109.

### 110.5.4 Data model

**Three layers of mapping, each owned by a different component:**

```
1. NAME -> OBJECT       metadata service      (bucket, key, version) -> manifest
2. OBJECT -> EXTENTS    the manifest          ordered byte ranges in extents
3. EXTENT -> PLACES     placement map         extent -> fragments on (node, disk)
```

**Layer 1, the object metadata,** in a range-partitioned, consensus-replicated key-value store (Chapter 43), keyed so that keys sort lexicographically within a bucket and `LIST` is a range scan:

```
key:    (bucket_id, object_key, version_id DESC)
value:  {
          size: 734003200,
          etag: "9b2cf535f27731c974343645a3985328-14",
          storage_class: "STANDARD",
          created_at: "2026-12-03T09:41:07Z",
          delete_marker: false,
          manifest: [
            { extent: "ex_8f21a0", offset: 0,         length: 268435456 },
            { extent: "ex_8f21a1", offset: 0,         length: 268435456 },
            { extent: "ex_77c3e9", offset: 50331648,  length: 197132288 }
          ]
        }
```

**Layer 2, extents.** An extent is a large, append-only unit of storage, for example 1 GB. Large objects span several extents; **thousands of small objects are packed into one.** This is the fix for Section 110.1's metadata explosion: the placement layer tracks extents, not objects, so a billion small objects cost a million extent records, not a billion.

**Layer 3, the placement map,** owned by the extent manager:

```
extent ex_8f21a0:
  state:   SEALED
  scheme:  RS(10,4), cell size 1 MB
  fragments:
    0:  node s-0412, disk 7,  rack r03, crc 0x1f2e...
    1:  node s-1188, disk 2,  rack r11, crc 0x88a1...
    ...
    13: node s-0907, disk 11, rack r19, crc 0x4c0d...
```

**On the storage node, objects are needles in a haystack.** Facebook's Haystack (OSDI 2010) showed the pattern for small objects: append each object to a large volume file with a small header, keep an in-memory index from object ID to (offset, size), and serve any read with **one disk seek**, because no file system metadata lookup is needed per object.

```
extent file on disk (append-only):
  [header | needle(key, flags, size, data, crc) | needle(...) | ... | footer]

in-memory index on the storage node:
  needle key -> (offset, size)        ~20 bytes per needle
```

### 110.5.5 High level design

```
            clients (SDKs, analytics engines, browsers via presigned URLs)
                                     |
                          front-end fleet (stateless)
                   auth, request routing, multipart assembly,
                   streaming bytes to and from storage nodes
                     |                                   |
            METADATA SERVICE                       EXTENT MANAGER
  range-partitioned KV, Raft per range,      extent -> fragments placement,
  (bucket,key,version) -> manifest,          failure-domain rules, health,
  strongly consistent, LIST = range scan     repair and rebalancing queues
                     |                                   |
                     |                         STORAGE NODES (thousands)
                     |                         disks of append-only extents,
                     |                         needle index, checksums, scrubbers
                     |                                   |
                     +------------- background ---------+
                       erasure coder (seal -> encode), garbage collector,
                       lifecycle mover, scrubber, repair workers
```

**The control path and the data path are separate,** the rule GFS established in 2003. A client or front end asks the metadata service where an object is, then streams bytes directly to or from storage nodes. The metadata service never touches object bytes, so its capacity is measured in operations, not bandwidth.

**How the three families compare:**

| | GFS | HDFS | S3-style object store | Ceph RADOS |
|---|---|---|---|---|
| Metadata | Single master, in memory | NameNode, in memory; HA pair; federation | Sharded, replicated KV store | Cluster map only; placement computed |
| Unit | 64 MB chunk | 128 MB block | Extent, with many objects packed | Object, grouped in placement groups |
| Redundancy | 3 replicas | 3 replicas, or striped EC (Hadoop 3) | EC for bulk, replication for hot/new | Replication or EC per pool |
| Writes | Append-oriented, leases | Single writer, append | Immutable objects, whole-object PUT | Object writes via primary OSD |
| Object count limit | One machine's RAM | One NameNode's RAM per namespace | Effectively unbounded | Effectively unbounded |
| Built for | Batch processing at Google | Hadoop analytics | Everything over HTTP | General storage: block, file, object |

### 110.5.6 Deep dive 1: the metadata service

**GFS put all metadata on one master,** and the paper (Ghemawat, Gobioff, and Leung, SOSP 2003) is explicit about why: one machine with global knowledge makes placement and replication decisions simple, and keeping everything in memory makes operations fast. The master stored the namespace and the file-to-chunk mapping, persisted through an **operation log** replicated to other machines and compacted with **checkpoints.** It did not persist chunk locations at all: **it asked chunkservers what they held at startup and through heartbeats,** because the chunkservers are the authority on what is on their own disks, and a persisted copy would only drift.

**HDFS copied the design** and inherited its limits. The NameNode holds every file, directory, and block in memory, and a commonly cited rule of thumb from Cloudera is about 150 bytes per object. **That is Section 110.1's 150 GB heap:** a billion objects, mostly small files. HDFS's answers:

- **High availability:** an active and a standby NameNode share the edit log through a quorum of JournalNodes (the Quorum Journal Manager, a majority-write log in the style of Chapter 44), with ZooKeeper-based failover controllers and fencing so that only one NameNode can ever be active.
- **Federation:** several independent NameNodes, each owning a part of the namespace, sharing the same DataNodes. This multiplies metadata capacity, at the cost of a namespace split by mount points.
- **Fewer, bigger files:** compacting small files into container formats, which pushes the problem onto every application.

**Google replaced GFS with Colossus,** and Google has described publicly that Colossus stores its file system metadata in Bigtable, which removed the single-master limit by making metadata itself a scalable, sharded store. **That is the general answer:** metadata becomes a distributed database.

**An object store's metadata service** is a range-partitioned key-value store, with each range replicated by Raft or Paxos (Chapter 44's leader-follower replication with consensus):

```
range 1:  (b17, "") .. (b17, "logs/2026/06/")        leader on m-04, followers m-11, m-27
range 2:  (b17, "logs/2026/06/") .. (b17, "logs/2026/12/")
range 3:  (b17, "logs/2026/12/") .. (b17, "photos/")
...
ranges split when they grow large or hot, and move between machines
```

**Range partitioning, not hash partitioning, because `LIST` must return keys in order** (Chapter 43). A hash-partitioned store would turn every prefix listing into a scatter-gather across every shard.

**The cost of range partitioning is hot ranges.** Keys that sort together arrive together: a log pipeline writing `logs/2026/12/03/10-41-07-...` sends every write to the last range. The store must split ranges by load, not only by size, and move the halves apart. **AWS documents that S3 supports at least 3,500 PUT/COPY/POST/DELETE and 5,500 GET/HEAD requests per second per prefix, and scales by partitioning further as load grows,** which is the same mechanism described from the outside. Applications that need more spread their writes across several prefixes.

**Strong consistency lives here.** Because objects are immutable and every write creates a new version with a new manifest, **the metadata commit is the single moment at which a write becomes visible.** A reader either sees the old manifest or the new one. The hard part in practice is caching: a metadata cache in front of the store must never serve a stale manifest after a newer one is committed. Amazon S3 moved to strong read-after-write consistency for all operations in December 2020, and Werner Vogels's post "Diving Deep on S3 Consistency" describes how the work centred on making the metadata caching layer coherent with the underlying store.

### 110.5.7 Deep dive 2: the write path

**GFS's write path, for appends to shared files:**

```
1. client asks master: who holds the lease for chunk C?
2. master grants a LEASE to one replica (the primary), 60 s, renewable
3. client pushes data to ALL replicas, along a chain, pipelined:
     client -> nearest replica -> next -> next
   (each forwards as it receives, so the full link bandwidth is used once)
4. client sends the write request to the primary
5. primary assigns a serial number, applies, forwards the ORDER to secondaries
6. secondaries apply in that order and ack; primary replies to client
```

**Two ideas in it outlived GFS.** **Leases** let the master delegate ordering of a chunk's mutations to one replica for a bounded time, so the master is not on the write path (Chapter 51's lease with expiry). **Separating data flow from control flow** lets bytes travel along the network-efficient chain while the order of operations is decided by the primary.

GFS also offered **record append** with at-least-once semantics and a deliberately relaxed consistency model, in which a failed append could leave duplicates or padding that applications had to tolerate. That was right for Google's 2003 batch workloads, and it is a cautionary tale for general use: **later systems moved to single writers and immutable objects** because applications could not be trusted to handle the relaxed model correctly.

**An object store's write path is simpler because objects are immutable:**

```
1. front end receives PUT, streams bytes into an OPEN extent
   (open extents are 3-way replicated for fast, simple writes)
2. every replica appends, fsyncs, and acks with a checksum
3. front end commits metadata: (bucket, key, new version) -> manifest
   (one consensus write; THIS is the moment of visibility)
4. respond 200 with the ETag
5. later: the extent fills, is SEALED, and is erasure coded in the
   background; the replicas are deleted after the coded fragments verify
```

**Data first, then the pointer.** If the front end dies after step 2 and before step 3, the bytes are orphaned in an extent and no reader ever sees them; garbage collection reclaims them. If the order were reversed, a reader could follow a manifest to bytes that do not exist. **This ordering is what makes the system crash-safe without distributed transactions** (Chapter 52).

```java
@RestController
public class PutObjectController {

    private final ExtentWriter extents;        // appends to open, replicated extents
    private final MetadataClient metadata;     // consensus-backed KV
    private final VersionIds versionIds;

    @PutMapping("/{bucket}/{*key}")
    public ResponseEntity<Void> put(@PathVariable String bucket,
                                    @PathVariable String key,
                                    @RequestHeader("Content-Length") long length,
                                    HttpServletRequest request) throws IOException {
        String objectKey = key.startsWith("/") ? key.substring(1) : key;
        BucketInfo b = metadata.requireWritableBucket(bucket);

        // 1-2: stream into replicated extents. The writer splits across extents
        // when one fills, and returns only after every replica acknowledged
        // with a matching CRC. Bytes are never buffered whole in memory.
        MessageDigest md5 = Md5.newDigest();
        List<ExtentRange> manifest;
        try (InputStream body = new DigestInputStream(request.getInputStream(), md5)) {
            manifest = extents.append(b.placementPolicy(), body, length);
        }
        String etag = HexFormat.of().formatHex(md5.digest());

        // 3: the commit point. A new version never overwrites an old manifest
        // in place, so a concurrent reader sees one version or the other.
        String versionId = versionIds.next();
        metadata.commitVersion(b.id(), objectKey, versionId,
                new ObjectVersion(length, etag, b.defaultStorageClass(), manifest));

        return ResponseEntity.ok()
                .eTag("\"" + etag + "\"")
                .header("x-amz-version-id", versionId)
                .build();
    }
}
```

**Checksums are end to end.** The client can send a checksum header; the front end verifies the received bytes against it before committing; every storage node verifies what it wrote; every read verifies again. **A corruption anywhere is detected before it is served or before it is acknowledged,** which turns silent corruption into an ordinary repairable failure. GFS kept a 32-bit checksum per 64 KB block of each chunk for the same reason.

**Multipart completion** commits one manifest that concatenates the parts' extent ranges, so a 5 TB object becomes visible in one metadata write, and nothing is copied. **Deletion** writes a tombstone or delete marker; the bytes are reclaimed later by garbage collection, which, as in GFS's lazy deletion, makes deletes cheap and recoverable for a grace period.

### 110.5.8 Deep dive 3: placement and failure domains

**Placement decides which failures you survive.** Redundancy does nothing if the copies share a fate.

```
failure domains, from small to large:
  disk  <  host  <  rack (power, top-of-rack switch)  <  row / power feed
        <  data hall  <  availability zone  <  region
```

**HDFS's default rack-aware policy** for three replicas: the first replica on the writer's node (or a random node if the writer is outside the cluster), the second on a node in a different rack, and the third on a different node in the same rack as the second. **Two racks, not three,** a deliberate trade: rack failures are rarer than node failures, and writing two of the three copies within one rack saves cross-rack bandwidth on every write. Section 110.1's client bypassed it and paid with 300,000 unavailable blocks.

**For erasure coding, every fragment of a stripe goes to a distinct failure domain:**

```java
// Choose 14 disks for an RS(10,4) stripe: one per rack, weighted by free
// space, never two fragments sharing a rack, so a whole-rack failure costs
// each stripe at most one fragment.
@Component
public class StripePlacement {

    private final ClusterView cluster;      // racks, hosts, disks, health, free bytes

    public List<DiskRef> choose(int fragments) {
        List<Rack> racks = cluster.healthyRacksWithSpace();
        if (racks.size() < fragments) {
            throw new InsufficientFailureDomainsException(fragments, racks.size());
        }
        List<DiskRef> chosen = new ArrayList<>(fragments);
        List<Rack> candidates = new ArrayList<>(racks);
        ThreadLocalRandom rnd = ThreadLocalRandom.current();

        for (int i = 0; i < fragments; i++) {
            Rack rack = weightedPick(candidates, Rack::freeBytes, rnd);
            candidates.remove(rack);                            // one fragment per rack
            DiskRef disk = weightedPick(rack.healthyDisks(), DiskRef::freeBytes, rnd);
            chosen.add(disk);
        }
        return chosen;
    }

    private static <T> T weightedPick(List<T> items, ToLongFunction<T> weight, ThreadLocalRandom rnd) {
        long total = items.stream().mapToLong(weight).sum();
        long target = rnd.nextLong(total);
        for (T item : items) {
            target -= weight.applyAsLong(item);
            if (target < 0) return item;
        }
        return items.get(items.size() - 1);
    }
}
```

**Weighting by free space** keeps new disks from sitting empty while old ones fill. Randomness spreads each disk's fragments across many other disks, which is what makes repair declustered: **when a disk fails, its fragments' surviving peers are spread over the whole cluster, so the rebuild reads from hundreds of disks and writes to hundreds of others in parallel.** That turns Section 110.1's 30-hour rebuild into minutes or hours, bounded by network budget rather than one disk's write speed.

**But random placement has a subtle cost.** Cidon and colleagues (USENIX ATC 2013, "Copysets") observed that with random placement and enough chunks, **almost every combination of three nodes holds the only three copies of some chunk.** So any event that takes down three nodes at once, such as a datacenter-wide power cycle in which about 1 percent of nodes fail to come back, almost certainly loses some data. Restricting placement to a limited set of node groups ("copysets") makes such loss much rarer, at the cost of losing more data in the rare event it happens and of slower, less parallel repair. **Placement is a trade between the frequency and the size of loss events, and between both and repair speed.**

**Computed placement removes the lookup.** Ceph's CRUSH algorithm (Weil and colleagues, 2006) calculates where an object lives from its name and a compact description of the cluster's hierarchy and weights. Any client can compute the location without asking a metadata server, and when the cluster changes, only a proportional fraction of data moves, in the spirit of consistent hashing (Chapter 50). The trade: placement is only as good as the cluster map, and changes to the map trigger data movement that must be throttled.

**Across zones and regions:** an object store that promises to survive a zone loss must place fragments across zones, for example RS(10,4) with no more than four fragments in any zone across three or more zones, or replicate whole objects between zones. Cross-zone fragments put cross-zone bandwidth on every read and repair, which is why some designs erasure-code within a zone and replicate (or XOR) across zones instead (Section 110.5.9).

### 110.5.9 Deep dive 4: erasure coding

**The intuition, with the simplest code.** Store data blocks A and B, plus parity P = A XOR B. Lose any one of the three and the other two recover it: A = P XOR B. **One extra block protects two, at 50 percent overhead, tolerating one failure.** Reed-Solomon generalises this: `k` data fragments plus `m` parity fragments computed over a finite field, such that **any `k` of the `k + m` fragments reconstruct the data.**

| Scheme | Overhead | Failures tolerated | Fragments read to repair one |
|---|---|---|---|
| 3-way replication | 3.0x | 2 | 1 |
| RS(6, 3) | 1.5x | 3 | 6 |
| RS(10, 4) | 1.4x | 4 | 10 |
| RS(17, 3) | 1.18x | 3 | 17 |
| LRC(12, 2, 2) | 1.33x | 3 (any), many 4-failure patterns | **6** for a single data fragment |

**Encoding and repairing a stripe,** using Backblaze's open-source Java Reed-Solomon library:

```java
import com.backblaze.erasure.ReedSolomon;

public final class StripeCodec {

    private final int dataShards;
    private final int parityShards;
    private final ReedSolomon codec;

    public StripeCodec(int dataShards, int parityShards) {
        this.dataShards = dataShards;
        this.parityShards = parityShards;
        this.codec = ReedSolomon.create(dataShards, parityShards);
    }

    /** Split a sealed extent's bytes into k data shards, compute m parity shards. */
    public byte[][] encode(byte[] extent) {
        int shardSize = (extent.length + dataShards - 1) / dataShards;      // pad the last shard
        byte[][] shards = new byte[dataShards + parityShards][shardSize];
        for (int i = 0; i < dataShards; i++) {
            int from = i * shardSize;
            int len = Math.max(0, Math.min(shardSize, extent.length - from));
            System.arraycopy(extent, from, shards[i], 0, len);
        }
        codec.encodeParity(shards, 0, shardSize);
        return shards;                                                     // write each to a different rack
    }

    /** Rebuild missing shards in place. Needs any k present; throws otherwise. */
    public void repair(byte[][] shards, boolean[] present, int shardSize) {
        int available = 0;
        for (int i = 0; i < shards.length; i++) {
            if (present[i]) available++;
            else shards[i] = new byte[shardSize];                          // buffer to be filled
        }
        if (available < dataShards) {
            throw new DataLossException(available + " of " + shards.length + " shards; need " + dataShards);
        }
        codec.decodeMissing(shards, present, 0, shardSize);
    }
}
```

**Production systems encode in cells,** typically 1 MB at a time across the stripe, so encoding streams rather than holding a 1 GB extent in memory, and so a ranged read touches only the cells it needs.

**Four costs come with erasure coding, and each has a standard answer.**

**Cost 1: repair reads `k` fragments to rebuild one.** RS(10,4) repair moves ten times the bytes that replication does (Section 110.5.2's 1.8 hours versus 11 minutes). **Local Reconstruction Codes** answer this. Microsoft's Azure Storage (Huang and colleagues, USENIX ATC 2012) uses LRC(12,2,2): twelve data fragments in two local groups of six, each group with its own local parity, plus two global parities. **A single lost data fragment, by far the most common case, is rebuilt from the six others in its group, halving repair traffic,** while the global parities still protect against multiple failures. Facebook's "XORing Elephants" work (VLDB 2013) applied locally repairable codes to HDFS for the same reason.

**Cost 2: small objects.** A 4 KB object split ten ways is ten fragments of 400 bytes plus four parity fragments, each needing its own metadata and its own disk I/O. **The answer is packing:** small objects are appended to large extents (Section 110.5.4), and the extent is erasure coded as a whole, so the code always operates on large, efficient stripes.

**Cost 3: writes.** Encoding on the write path adds latency and requires all `k + m` targets to be reachable. **The answer is replicate first, encode later.** New data goes to an open extent with three replicas; when the extent is sealed, a background job encodes it and deletes the replicas once the fragments verify. Azure Storage seals extents and erasure-codes them lazily; Facebook's f4 moved BLOBs from Haystack's replicated hot tier to an erasure-coded warm tier once they cooled. HDFS's striped EC writes coded data directly and is best suited to large files.

**Cost 4: degraded reads.** If a data fragment is unavailable, reading that range requires fetching `k` other fragments and decoding, many times more I/O than a normal read. **Reads of the data fragments themselves need no decoding** (a systematic code), so the common case is fast, and degraded reads are a reason to repair promptly rather than to avoid erasure coding.

**Geographic redundancy without tripling.** Facebook's f4 (Muralidhar and colleagues, OSDI 2014) used RS(10,4) within a datacenter cell, 1.4x, and protected against losing a whole datacenter by **XORing a block from one datacenter with a block from a second and storing the result in a third,** for an effective replication factor of 2.1, compared with 3.6 for the replicated Haystack design it replaced for warm data. Backblaze's Vaults spread each file's 17 data and 3 parity shards across 20 storage pods. **Every large store makes a variant of the same choice:** code within a failure domain where bandwidth is cheap, and use a cheaper redundancy scheme between failure domains where bandwidth is expensive.

### 110.5.10 Integrity, scrubbing, and repair

**Durability is a background process, not a write-time property.** Every byte written is protected at that moment; whether it stays protected depends on what happens over the following years.

**Scrubbing:** every storage node continuously reads its extents and verifies checksums, at a rate that covers every byte every few weeks without hurting foreground traffic. **Latent sector errors and silent corruption are found by the scrubber, not by the unlucky reader who needed the data,** and the damaged fragment is rebuilt from the stripe's others before a second failure can coincide with it.

**Repair is prioritised by risk:**

```java
// The stripe that has lost the most fragments is the one closest to data loss.
// Repair it first. A stripe at k+m-1 can wait; a stripe at exactly k cannot.
public record RepairTask(String extentId, int fragmentsAlive, int dataShards) {

    public int marginLeft() { return fragmentsAlive - dataShards; }    // 0 = one more loss is fatal
}

@Component
public class RepairQueue {

    private final PriorityBlockingQueue<RepairTask> queue = new PriorityBlockingQueue<>(
            1024,
            Comparator.comparingInt(RepairTask::marginLeft));          // smallest margin first

    public void onFragmentLost(String extentId, int alive, int k) {
        queue.put(new RepairTask(extentId, alive, k));
    }

    public RepairTask next() throws InterruptedException {
        return queue.take();
    }
}
```

HDFS's block manager does the same for replicated blocks: a block with one remaining replica jumps the queue ahead of blocks with two.

**Repair is throttled, and the throttle is dynamic.** Unthrottled repair after a rack failure can saturate the network and hurt foreground latency; over-throttled repair lengthens the window for further losses. **Repair rate should rise as margin falls:** stripes at their last spare fragment get all the bandwidth they need.

**Do not repair what will come back.** A host that reboots is back in minutes; rebuilding its 200 TB in the meantime wastes enormous bandwidth. Systems wait a short, configurable period before declaring a node dead (HDFS waits roughly ten minutes by default before treating a DataNode as dead), and repair stripes whose margin has hit zero immediately regardless.

**Deletion and garbage collection.** Deleting an object removes its metadata; the bytes remain in a sealed extent alongside other live objects. **Compaction** rewrites extents whose live fraction has fallen below a threshold, copying live needles into new extents and freeing the old, the same log-structured cleaning as an LSM-tree (Chapter 38). Compaction is where deletes actually free space, and where erasure-coded storage pays for its density, since a rewritten extent must be re-encoded.

### 110.5.11 Scaling and failure handling

**Scale the tiers independently:**

| Tier | Scales with | How |
|---|---|---|
| Front ends | Request rate and bandwidth | Stateless; add instances behind load balancers (Chapter 30) |
| Metadata | Object count and operations per second | Split and move ranges; more Raft groups |
| Storage nodes | Bytes and disk I/O | Add racks; placement weights pull new data to empty disks |
| Background work | Failure rate and write rate | Separate worker fleets with throttles |

**Storage classes trade access cost for storage cost.** Hot data on replicated or wide-stripe EC with fast media; warm data on dense EC on large HDDs; cold archive on the densest media with restore latency of minutes to hours. **Lifecycle rules move data down automatically by age,** which addresses Section 110.1's 70 percent of unread data: moved to a cold tier, it costs a fraction as much.

**Hot objects.** A popular object can exceed what its fragments' disks can serve. Front ends cache hot objects in memory or on SSD, and a CDN (Chapter 32) in front of public objects removes the load entirely. **Erasure coding makes the hot-object problem slightly worse,** since each data fragment exists on one disk only, which is another reason hot data stays replicated.

**Failure handling:**

| Failure | Detection | Handling |
|---|---|---|
| Disk fails | I/O errors, missing heartbeat, scrubber | Mark fragments lost; declustered repair by margin |
| Host reboots | Missed heartbeats | Wait a grace period; repair immediately only at zero margin |
| Rack loses power | Many hosts silent at once | At most one fragment per stripe lost by placement; reads decode; repair throttled to protect the network |
| Silent corruption | Checksum mismatch on read or scrub | Serve from another fragment or decode; rebuild the bad fragment |
| Metadata range leader dies | Raft election timeout | New leader in seconds (Chapter 44); brief write unavailability for that range |
| Front end dies mid-PUT | Client sees connection drop | No metadata commit, so no visible object; client retries; orphans collected |
| Hot range | Range latency and QPS | Split by load and move halves to different machines |
| Zone outage | Zone health | Fragments across zones let reads decode from survivors; writes go to surviving zones |
| Firmware bug in one disk model | Correlated failures | Diversify models within each stripe's placement; stagger firmware rollouts |
| Operator error | Unexpected mass deletion | Versioning, delayed garbage collection, deletion protection on critical buckets |

**The last two rows are the real durability threats,** and no code parameter addresses them. Amazon has published on using lightweight formal methods to verify ShardStore, the storage node software in S3 (Bornholt and colleagues, SOSP 2021), precisely because a software bug is a correlated failure across every disk running that software.

## 110.6 Architecture Diagram

```mermaid
graph TB
    C[Clients: SDKs, analytics engines,<br/>presigned browser uploads] --> FE[Front-end fleet, stateless<br/>auth, routing, multipart,<br/>stream bytes]

    FE -->|name -> manifest| MD[Metadata service<br/>range-partitioned KV<br/>Raft per range<br/>LIST = range scan<br/>COMMIT = visibility point]
    FE -->|bytes| SN

    EM[Extent manager<br/>extent -> fragments<br/>failure-domain placement<br/>health, repair queues] --> SN

    subgraph Storage nodes across racks and zones
        SN[Append-only extents<br/>needle index in memory<br/>checksums per block]
    end

    subgraph Background
        EC[Erasure coder<br/>seal -> RS or LRC -> drop replicas]
        SC[Scrubber<br/>verify every byte every few weeks]
        RP[Repair workers<br/>smallest margin first<br/>declustered, throttled]
        GC[GC and compaction<br/>rewrite sparse extents]
        LC[Lifecycle mover<br/>hot -> warm -> cold]
    end

    EC --> SN
    SC --> SN
    RP --> SN
    GC --> SN
    LC --> MD
    EM --> RP
    SC --> EM
```

```
 clients (SDKs, analytics engines, presigned uploads)
     |
 FRONT ENDS (stateless): auth, routing, multipart assembly, byte streaming
     |                                   |
     | name -> manifest                  | bytes (data path, never via metadata)
     v                                   v
 METADATA SERVICE                    STORAGE NODES (thousands, many racks, 3+ zones)
  range-partitioned KV                 append-only extents (1 GB)
  Raft per range                       small objects PACKED as needles
  (bucket, key, version) -> manifest   in-memory needle index -> one seek per read
  LIST = ordered range scan            checksum per block
  commit = THE visibility point             ^
                                            |
 EXTENT MANAGER --------------------------->|
  extent -> 14 fragments, one per rack      |
  weighted by free space (declustered)      |
                                            |
 BACKGROUND -------------------------------+
  erasure coder:  open (3 replicas) -> sealed -> RS(10,4) or LRC -> drop replicas
  scrubber:       verify checksums continuously, find latent errors first
  repair:         smallest margin first, declustered, throttle rises as margin falls
  GC/compaction:  rewrite extents whose live fraction is low
  lifecycle:      hot -> warm -> cold by age

 RULES: data before pointer; one fragment per failure domain;
        repair fast and in parallel; durability is a background process
```

## 110.7 Request Flow

An analytics job uploads a 700 MB Parquet file, and another job reads one row group from it.

```mermaid
sequenceDiagram
    participant J as Writer job
    participant FE as Front end
    participant SN as Storage nodes
    participant MD as Metadata service
    participant R as Reader job

    J->>FE: POST ?uploads (multipart)
    FE-->>J: uploadId
    par parts 1..14 in parallel
        J->>FE: PUT part N (50 MB)
        FE->>SN: append to open extents (3 replicas, CRC)
        SN-->>FE: acked by all replicas
        FE-->>J: ETag N
    end
    J->>FE: POST complete (parts 1..14, ETags)
    FE->>MD: commit version: manifest = concatenated extent ranges
    MD-->>FE: committed (Raft majority)
    FE-->>J: 200, ETag
    Note over MD: from this instant every reader and every LIST sees the object

    R->>FE: GET Range: bytes=402653184-436207615
    FE->>MD: manifest for (bucket, key, latest)
    MD-->>FE: manifest
    FE->>SN: read the needed cells from data fragments
    SN-->>FE: bytes, CRC verified
    FE-->>R: 206 Partial Content

    Note over SN: days later: extent sealed, erasure coded RS(10,4),<br/>replicas deleted after fragments verify
    Note over SN: a disk holding fragment 3 fails
    SN->>SN: repair queue: stripe margin 3 -> rebuilt from 10 peers onto a new rack
```

1. **Parts upload in parallel and independently;** a failed part is retried alone.
2. **Bytes are durable on every replica before the commit,** and the commit is one consensus write.
3. **Visibility is atomic:** before the commit nothing is visible, after it everything is, including in `LIST`.
4. **A ranged read fetches only the cells it needs,** with checksums verified on the way.
5. **Encoding happens later,** off the write path, once the extent is sealed.
6. **Repair is background work ordered by risk,** invisible to readers unless a stripe reaches its last spare fragment.

## 110.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Front end | Auth, routing, streaming | Buffers whole objects, runs out of memory | Stream; never hold objects in memory |
| Metadata service | Names to manifests | Single machine's memory limits object count | Range-partitioned KV with consensus per range |
| Range partitioning | Ordered LIST | Sequential keys make one hot range | Split by load; spread prefixes |
| Metadata cache | Fast lookups | Stale manifest breaks read-after-write | Coherent cache, invalidated on commit |
| Extent | Packs objects | Small objects as separate units explode metadata | Pack into large append-only extents |
| Needle index | Object to offset | File system lookups per read | In-memory index, one seek per read |
| Placement | Where fragments go | Copies share a rack or power feed | One fragment per failure domain |
| Declustering | Spreads each disk's peers | Rebuild onto one disk takes days | Random weighted placement, parallel repair |
| Erasure coder | Storage efficiency | Encoding on the write path, small stripes | Replicate first, encode sealed extents |
| LRC | Cheaper repair | RS repair reads k fragments | Local groups with local parity |
| Scrubber | Finds latent errors | Corruption found only by a reader | Continuous verification |
| Repair queue | Restores redundancy | FIFO repair leaves at-risk stripes waiting | Priority by margin; dynamic throttle |
| GC and compaction | Reclaims space | Deleted bytes never freed, or live bytes freed | Mark live, rewrite sparse extents, grace period |
| Lifecycle | Cost control | Cold data on hot storage | Age-based transitions |

## 110.9 Production Example

**Google File System** (SOSP 2003) set the pattern: a single master holding metadata in memory with an operation log and checkpoints, chunkservers storing 64 MB chunks with three replicas, leases to order mutations, data pipelined along a chain of replicas separately from control messages, per-block checksums, and lazy garbage collection. Its successor, **Colossus**, which Google has described publicly, moved metadata into Bigtable to remove the single-master limit.

**HDFS** reimplemented GFS for Hadoop: a NameNode and DataNodes, 128 MB blocks by default, rack-aware placement, and later high availability through JournalNodes and ZooKeeper-based failover, federation for namespace scale, and in Hadoop 3, striped erasure coding with Reed-Solomon policies such as RS(6,3).

**Amazon S3** is the reference object store. AWS publicly documents its eleven nines durability design target, per-prefix request rates that scale by partitioning, multipart upload limits, and the December 2020 move to strong read-after-write consistency. Amazon's SOSP 2021 paper on ShardStore describes the storage node software and the lightweight formal methods used to validate it.

**Microsoft Azure Storage** (SOSP 2011) described a stream layer of append-only extents that are sealed and then erasure coded, and the USENIX ATC 2012 paper on Local Reconstruction Codes described the LRC(12,2,2) scheme that halves the repair cost of a single failure.

**Facebook's Haystack** (OSDI 2010) packed photos as needles in large volume files with an in-memory index, achieving one disk read per photo. **f4** (OSDI 2014) added a warm tier using RS(10,4) within a cell and XOR across datacenters, cutting the effective replication factor for warm BLOBs to 2.1.

**Ceph** (OSDI 2006) and its CRUSH placement algorithm compute data location from the object name and a cluster map, and are widely deployed as open-source block, file, and object storage.

**Backblaze** has published its Vault architecture, spreading 17 data and 3 parity shards across 20 storage pods, along with open-source Reed-Solomon code and years of public drive failure statistics.

## 110.10 Advantages

- **Separating metadata from data** lets each scale on its own axis.
- **Sharded metadata removes the object-count ceiling** that single-master designs hit.
- **Packing small objects into extents** makes billions of small objects affordable.
- **Failure-domain-aware placement** turns rack and zone failures into availability events, not data loss.
- **Declustered repair** shrinks repair windows from days to minutes or hours.
- **Erasure coding** tolerates more failures at less than half the cost of three-way replication.
- **Immutable objects with a single commit point** give strong consistency without distributed transactions.
- **Continuous scrubbing** finds corruption before it combines with another failure.

## 110.11 Limitations

- **Erasure coding multiplies repair traffic** and degraded-read cost.
- **Small objects remain costly** in metadata operations, even when packed.
- **Flat namespaces make directory renames expensive,** hurting rename-based commit protocols.
- **Range-partitioned metadata develops hot spots** under sequential keys.
- **Objects are immutable:** no in-place updates or appends in the S3 model.
- **First-byte latency is tens of milliseconds,** unsuitable as a database.
- **Correlated failures and software bugs** are not addressed by code parameters.
- **Compaction and re-encoding** add write amplification and background load.

## 110.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| Single in-memory master | Simple, fast, global decisions | Object count and availability limits | Sharded metadata, more complex |
| Sharded metadata | Unbounded object count | Distributed consensus, hot ranges | One machine's memory is the ceiling |
| Range partitioning | Ordered LIST by prefix | Hot ranges on sequential keys | LIST becomes scatter-gather |
| Large extents | Few metadata records, efficient EC | Compaction to reclaim deleted space | Metadata explodes with small objects |
| 3-way replication | Fast repair, simple reads | 3x raw storage | Lower cost, slower repair |
| RS(10,4) | 1.4x, tolerates 4 failures | 10x repair reads, degraded reads | 3x storage for 2-failure tolerance |
| LRC | Single-failure repair from a local group | Slightly more overhead than RS | Every repair reads k fragments |
| Replicate then encode | Fast writes, efficient storage later | Temporary 3x, background work | Encoding latency on every write |
| Declustered random placement | Fast parallel repair | Simultaneous failures likely lose something | Rebuild onto one disk for days |
| Copysets | Rare loss events | Larger loss when one occurs, slower repair | Frequent small loss events |
| Computed placement (CRUSH) | No location lookup | Data movement on map changes | A location table to store and query |
| Grace before repair | No wasted rebuilds for reboots | Longer exposure while waiting | Rebuilding hundreds of TB on every reboot |

The trade at the centre: **durability is bought with redundancy, and redundancy is bought either with bytes or with bandwidth.** Replication pays in bytes and repairs cheaply; erasure coding saves bytes and pays in repair bandwidth and complexity. Every large store ends up using both: replication where data is new or hot, erasure coding where it is sealed and cool.

## 110.13 Common Mistakes

- **Holding all metadata on one machine** and discovering the object-count limit in production.
- **Storing small files as individual units** of placement and metadata.
- **Placement that ignores racks and power feeds,** or clients that can bypass it.
- **Rebuilding a failed disk onto one replacement disk.**
- **Repairing in FIFO order** instead of by remaining margin.
- **Repairing immediately on every missed heartbeat,** flooding the network during a rolling reboot.
- **Erasure coding tiny objects** directly.
- **Encoding on the write path** for small or latency-sensitive writes.
- **Committing metadata before the data is durable.**
- **Trusting checksums only at write time,** with no scrubbing.
- **Assuming independent failures** when computing durability.
- **Sequential key names** on a range-partitioned store, creating a single hot range.
- **Using rename-based commits** on a flat object namespace.
- **No versioning or delayed deletion,** so one bad script destroys data that redundancy cannot bring back.

## 110.14 Interview Questions

1. Design an S3-like object store. What are the components and how does a PUT become visible?
2. Why separate metadata from data? What scales each?
3. What limits a GFS or HDFS-style single master, and how do newer systems remove the limit?
4. Why are small files a problem, and how do you store billions of them?
5. Compare three-way replication with RS(10,4) on overhead, fault tolerance, and repair cost.
6. What is a local reconstruction code and why would you use one?
7. How do you place replicas or fragments, and what failure domains matter?
8. A 16 TB disk fails. How long until redundancy is restored, and how do you make it faster?
9. How do you provide strong read-after-write consistency in an object store?
10. Why is `LIST` hard, and why does it push you towards range partitioning?
11. How do you protect against silent data corruption?
12. Which failures actually threaten eleven nines, and what do you do about them?

## 110.15 Production Best Practices

- **Separate the control path from the data path;** metadata never carries bytes.
- **Shard metadata** in a consensus-replicated, range-partitioned store, splitting ranges by load.
- **Pack small objects into large append-only extents** with an in-memory needle index.
- **Write data durably first, then commit metadata** as the single point of visibility.
- **Checksum end to end:** client, front end, storage node, every read, and continuous scrubbing.
- **Place one fragment per failure domain,** and make placement impossible for clients to bypass.
- **Decluster placement** so repair reads from and writes to many disks in parallel.
- **Prioritise repair by remaining margin** and raise the throttle as margin falls.
- **Wait a grace period before repairing a node that may return,** except for zero-margin stripes.
- **Replicate new and hot data; erasure-code sealed and cool data,** using LRC where repair traffic matters.
- **Code within a failure domain, use cheaper redundancy across them.**
- **Diversify disk models and stagger firmware and software rollouts** to break correlation.
- **Enable versioning and delayed deletion** for anything precious.
- **Move data to colder classes by lifecycle rules.**
- **Publish durability and availability as separate targets,** and measure both.

## 110.16 Summary

Distributed file storage is the layer under nearly every other case study, and Section 110.1 shows its four ways of failing: a single metadata server that ran out of memory holding a billion small objects, a rack failure that made 300,000 blocks unreadable because placement ignored racks, a 30-hour single-disk rebuild during which overlapping failures destroyed 14 blocks, and a bill three times the size of the data. None of these are rare events. At thousands of disks, failure is the steady state, and the design's job is to repair faster than failures accumulate, at a cost the business can carry.

**Metadata and data scale differently and must be separated.** GFS established the pattern of a metadata master and data servers with bytes flowing directly between clients and storage, and HDFS copied it along with its limit: every object in one machine's memory. Colossus moved metadata into Bigtable, and object stores keep it in range-partitioned, consensus-replicated key-value stores, which removes the object-count ceiling and keeps `LIST` an ordered range scan, at the cost of hot ranges that must be split by load. Packing small objects into large append-only extents, with an in-memory index on each storage node as in Haystack, keeps metadata and disk seeks proportional to extents rather than objects.

**Writes are made safe by order, not by distributed transactions.** Bytes are written durably to replicated open extents first, and the metadata commit, a single consensus write, is the instant an object becomes visible. Because objects are immutable and versions never overwrite manifests in place, readers see one version or the other, which is how S3 provides strong read-after-write consistency, provided its metadata caches stay coherent. Checksums at every hop and continuous scrubbing turn silent corruption into an ordinary repairable failure.

**Placement decides which failures are survivable.** Every replica or fragment of a stripe goes to a different failure domain, so a rack or zone loss costs each stripe at most one piece. Random weighted placement declusters repair, so a failed disk is rebuilt by hundreds of disks in parallel in minutes or hours rather than by one disk over a day, and shortening the repair window improves durability by a power of the number of failures tolerated. Random placement also makes simultaneous multi-node failures likely to lose something, which copysets trade against the size of each loss.

**Erasure coding is how storage reaches high durability at low cost.** RS(10,4) tolerates four failures at 1.4 times the data size, against two failures at three times for replication, and pays for it with ten times the repair reads, costlier degraded reads, and inefficiency for small objects. The standard answers are local reconstruction codes for cheaper single-failure repair, packing for small objects, replication for new and hot data with background encoding once extents are sealed, and cheaper XOR or replication across datacenters on top of coding within them, as Facebook's f4 did. **The failures that actually threaten eleven nines are correlated ones,** a firmware bug, a software defect, an operator's mistake, which is why diversity, staged rollouts, formal verification of storage software, versioning, and delayed deletion matter as much as any code parameter.

## 110.17 Quick Revision Notes

- **Separate metadata (control path) from data (data path).**
- **GFS:** single master in memory, op log + checkpoints, 64 MB chunks, 3 replicas, leases, chained data push, chunk locations from heartbeats.
- **HDFS:** NameNode/DataNodes, 128 MB blocks, rack-aware (2 racks for 3 replicas), HA via JournalNodes + ZooKeeper, federation, ~150 bytes per object in NameNode memory.
- **Small files kill single-master metadata.** Pack into extents; index needles in memory (Haystack).
- **Object store metadata:** range-partitioned KV, Raft per range, LIST = range scan, split hot ranges.
- **Write order: data durable first, then metadata commit = visibility point.**
- **Immutable objects + single commit point = strong read-after-write.** Caches must be coherent.
- **One fragment per failure domain.** Declustered placement = parallel repair.
- **Repair time matters:** loss probability ~ window^(m+1). Halve the window, RS(10,4) loss falls 32x.
- **3x replication:** 3.0x, 2 failures, repair reads 1. **RS(10,4):** 1.4x, 4 failures, repair reads 10.
- **LRC(12,2,2):** 1.33x, single repair reads 6 (Azure).
- **Replicate first, encode when sealed.**
- **f4:** RS(10,4) in cell + XOR across datacenters = 2.1x effective.
- **Scrub continuously; repair by margin; wait out reboots.**
- **Real threats are correlated:** firmware, software, operators. Versioning and delayed deletion.

## 110.18 Mini Quiz

1. Why did a cluster with plenty of free disk space become unusable because of 480 million small files?
2. With 300 million blocks placed randomly across 10 racks, about how many have all three replicas in one given rack, and what does rack-aware placement change?
3. Why is rebuilding a 16 TB disk onto a single replacement disk dangerous, and what is the alternative?
4. Compare three-way replication and RS(10,4) for a 1 PB dataset.
5. Why are erasure-coded systems written as "replicate first, encode later"?
6. How can an object store provide strong read-after-write consistency without distributed transactions?
7. A stripe has lost three fragments and another has lost one. Both are RS(10,4). Which do you repair first, and why?

**Answers**

1. Because the metadata server held every file, directory, and block as an in-memory object, at roughly 150 bytes each, so its capacity was bounded by object count, not bytes. Half a billion small files plus their blocks and directories came to about a billion objects and 150 GB of heap, and garbage collection pauses of over a minute froze every operation in the cluster, since all reads and writes begin with a metadata lookup. The disks were nowhere near full, because small files hold few bytes. The fixes are to pack small objects into large extents so the placement layer tracks far fewer units, and to move metadata into a sharded, distributed store so no single machine's memory bounds the object count.

2. The probability that three independently random replicas all land in one particular rack is (1/10) cubed, one in a thousand, so about 300,000 of 300 million blocks. Losing that rack makes all of them unreadable, and destroying it loses them permanently. HDFS's rack-aware policy puts the second replica on a different rack from the first and the third on the same rack as the second, so every block spans exactly two racks and no single rack failure can take all copies. For erasure-coded stripes, the stronger rule is one fragment per rack, so a rack failure costs each stripe at most one fragment out of fourteen.

3. Because the rebuild is limited by one disk's write bandwidth, about 30 hours at 150 MB/s, and for all that time every chunk that lived on the failed disk has reduced redundancy. Data is lost only if enough further failures land inside that window, so the window's length directly sets the risk, and for a code tolerating m failures the probability scales roughly with the window to the power m + 1. Declustered placement spreads each disk's chunk peers across hundreds of other disks, so the rebuild reads from many sources and writes to many targets in parallel. The limit becomes the cluster's repair network budget, cutting the window to minutes for replication or a couple of hours for RS(10,4), and shrinking the probability of overlapping failures enormously.

4. Three-way replication stores 3 PB raw and tolerates any two simultaneous losses; repairing a lost copy reads one other copy. RS(10,4) stores 1.4 PB raw and tolerates any four simultaneous losses of a stripe's fourteen fragments, so it is both cheaper by more than half and more fault tolerant. The costs are on the repair and read side: rebuilding one lost fragment reads ten others, so repair traffic is ten times higher; reading a range whose data fragment is unavailable requires fetching ten fragments and decoding; and small objects must be packed into large extents first or the per-fragment overhead dominates. Hot or recently written data is therefore usually replicated, and sealed bulk data erasure coded.

5. Because encoding on the write path has costs that hurt exactly where writes are most sensitive. A write would need all k + m targets reachable before acknowledging, would add encoding latency, and would operate on whatever size the write happened to be, which for small objects produces tiny, inefficient fragments. Writing first to an open extent with three replicas gives a fast, simple, durable acknowledgement. When the extent fills and is sealed, a background job encodes it as one large, efficient stripe, verifies the fragments, and deletes the replicas. The temporary 3x overhead applies only to the small fraction of data in open extents, while everything else gets the 1.4x cost. Azure Storage and Facebook's f4 both follow this pattern.

6. By making objects immutable and making a single metadata write the moment of visibility. A PUT writes its bytes to new storage locations, never overwriting existing data, and only after every byte is durable does it commit a new version in the metadata store with one consensus write. Before that commit no reader can find the new bytes; after it, every reader that consults the metadata store finds the new manifest. Since nothing is updated in place, a reader sees either the complete old version or the complete new one. LIST reads the same ordered metadata, so it is consistent too. The remaining difficulty is caches in front of the metadata store, which must be kept coherent so they never serve a manifest older than the latest commit.

7. The stripe that has lost three fragments. It has eleven of fourteen left and needs ten to reconstruct, so one more loss leaves it at exactly ten and a second more loss destroys it; its margin is one. The stripe that lost one fragment has thirteen left and a margin of three, so it can absorb three further losses before data is gone. Repair order should follow remaining margin, not arrival time, because the risk of data loss is concentrated almost entirely in stripes near their limit. The repair throttle should also rise for low-margin stripes, giving them bandwidth even at some cost to foreground traffic, while high-margin stripes can be repaired slowly or wait out a node that is likely to come back.

## 110.19 Hands-on Exercise

**Part 1: the small files ceiling.** Run a single-node HDFS (or MinIO in its single-node mode) and write 10 million 1 KB files. Measure NameNode heap or metadata memory as the count grows, then repeat with the same bytes packed into 10,000 larger files.

**Part 2: placement arithmetic.** Simulate 1 million blocks with three replicas over 400 nodes in 10 racks under random placement and under HDFS's rack-aware policy. Fail one rack and count unavailable blocks. Then fail three random nodes simultaneously and count lost blocks, under random placement and under a copyset scheme.

**Part 3: erasure coding.** Use Backblaze's JavaReedSolomon library to encode a 1 GB file as RS(10,4). Delete four random shards, reconstruct, and verify the SHA-256 matches. Delete five and confirm reconstruction fails.

**Part 4: repair cost.** For a simulated 16 TB disk failure, compute bytes read and estimated repair time under three-way replication, RS(10,4), and LRC(12,2,2), with a 25 GB/s repair budget. Plot loss probability against repair window for each.

**Part 5: an object store write path.** Build a minimal Spring Boot object store: streaming PUT into an append-only extent file with CRC32C per 64 KB block, metadata in PostgreSQL committed after fsync, and GET with Range. Kill the process between data write and metadata commit and confirm the object is not visible and the orphan is collected.

**Part 6: hot ranges.** Load keys named by timestamp into a range-partitioned store (CockroachDB or TiKV) and observe the hot range. Prefix keys with a short hash and observe the load spread, and note what it costs for prefix listing.

**Part 7: scrubbing.** Flip a random bit in an extent file. Confirm the read path detects it, serves from another replica or decodes, and that a scrubber finds a second corruption that nobody has read.

**Part 8: durability estimate.** For a 100 PB store on 20 TB disks with a 1.5 percent annual failure rate, compute disk count, weekly failure rate, and repair window under each scheme. Then add one correlated event per year that fails 2 percent of disks of one model at once, and evaluate which placement rules keep it from losing data.

## 110.20 Further Reading

- Sanjay Ghemawat, Howard Gobioff, Shun-Tak Leung, "The Google File System", SOSP 2003.
- Konstantin Shvachko et al., "The Hadoop Distributed File System", MSST 2010, and the Apache Hadoop documentation on HDFS high availability, federation, rack awareness, and erasure coding.
- Google Cloud blog, "A peek behind Colossus, Google's cluster-level file system" (2021).
- Brad Calder et al., "Windows Azure Storage: A Highly Available Cloud Storage Service with Strong Consistency", SOSP 2011.
- Cheng Huang et al., "Erasure Coding in Windows Azure Storage", USENIX ATC 2012 (Local Reconstruction Codes).
- Doug Beaver et al., "Finding a Needle in Haystack: Facebook's Photo Storage", OSDI 2010.
- Subramanian Muralidhar et al., "f4: Facebook's Warm BLOB Storage System", OSDI 2014.
- Maheswaran Sathiamoorthy et al., "XORing Elephants: Novel Erasure Codes for Big Data", VLDB 2013.
- Sage Weil et al., "Ceph: A Scalable, High-Performance Distributed File System", OSDI 2006, and "CRUSH: Controlled, Scalable, Decentralized Placement of Replicated Data", SC 2006.
- Asaf Cidon et al., "Copysets: Reducing the Frequency of Data Loss in Cloud Storage", USENIX ATC 2013.
- James Bornholt et al., "Using Lightweight Formal Methods to Validate a Key-Value Storage Node in Amazon S3", SOSP 2021.
- Werner Vogels, "Diving Deep on S3 Consistency" (All Things Distributed, 2021), and the Amazon S3 documentation on performance guidelines and multipart upload.
- Backblaze's Vault architecture posts, open-source JavaReedSolomon, and drive stats reports.
- Chapter 12 of this book for durability arithmetic, Chapters 41 to 44 for replication and partitioning, Chapter 50 for consistent hashing, Chapter 51 for leases, Chapter 109 for the sync service built on this store, and Chapter 123 for the distributed cache that often sits in front of it.

---

**Next chapter: Chapter 111, Gmail.** Email at planetary scale: how a mailbox store handles billions of small, append-mostly messages, why search is the core feature rather than an add-on, and how spam filtering and delivery guarantees shape the architecture.
