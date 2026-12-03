# Chapter 77: Storage and Database Sizing

## 77.1 Problem Statement

When the tracking platform moved scan events into PostgreSQL, the sizing was done in a design review and fitted on one line:

```
5,000,000 events/day x 200 bytes = 1 GB/day = 365 GB/year. A 2 TB volume lasts 5.5 years.
```

**The volume filled in month 13.**

At 03:10, during the night sort, the primary could no longer write its write-ahead log and shut down. The on-call engineer promoted a replica. **Failover bought nothing: the replica's volume was the same size and 99.6 percent full,** because a replica is a copy. Scan ingestion stopped for 2 hours and 40 minutes. Kafka's seven-day retention held every scan (Chapter 53), so nothing was lost, but every tracking page showed positions three hours old during the morning delivery run.

**Three errors, each one ordinary:**

**A scan event was 200 bytes on paper and 600 on disk.** Row headers, alignment, page fill, four indexes, and an update to every row after enrichment tripled it. The first day's growth was 3 GB, not 1.

**Volume doubled during the year,** exactly as Chapter 6's spec sheet said it would: 5 million events a day became 10 million. The estimate used day one's rate for every day.

**The volume was not only scan events.** Shipments, write-ahead log, and temporary files took 300 GB. And the last 150 GB went in a week, because an analytics replica had been switched off without dropping its replication slot, so the primary kept every byte of log for a consumer that no longer existed.

**And the estimate silenced the alarm.** A disk alert at 80 percent fired five weeks before the outage. The ticket was deprioritised, because the design document said the disk would last five years.

**Storage estimates fail by a constant factor, then by a growth factor, then by everything else on the same disk.** Each is predictable, and this chapter predicts them.

## 77.2 Why This Problem Exists

**Logical size is not physical size.** The bytes in your columns are the smallest part of what a database stores. Every row carries a header, every value is aligned, pages are never completely full, every index stores the key again plus a pointer, and an update in PostgreSQL writes a whole new row version.

**Growth compounds over the retention window.** A table retained for years accumulates at the rate of each day it covers, and the later days are larger. Using today's rate for the whole window underestimates by the average growth multiplier.

**Data has copies.** Replicas, backups, write-ahead log archives, Kafka replication, cross-region disaster recovery: each is a full or partial copy, and each is sized by someone, or nobody.

**The biggest consumers are not in the database.** Photos, logs, and traces routinely exceed the database by an order of magnitude and are sized last, if at all.

**Disks fill gradually and fail suddenly.** Nothing degrades at 70 or 90 percent. At 100 percent the database stops, and every replica of it is in the same state.

**And the size of the data is only one of four limits.** Write rate, the input/output pattern of reads, and the time to restore all decide whether one database is enough, and they are often reached before disk space is.

## 77.3 Real World Analogy

A household moving into a storage unit.

They measure the furniture: a sofa, a bed, a table, twenty boxes. It adds up to 10 cubic metres, so they rent a 12 cubic metre unit.

It does not fit. **Furniture does not pack like water.** There are gaps between irregular shapes, the sofa cannot go on its end, there must be a walkway to reach the back, and boxes are only ever two-thirds full. That is row overhead and page fill.

**They also forgot the index.** Every box is labelled, and they keep a notebook listing what is in each box and where it is, three notebooks in fact: by room, by owner, and by season. Each notebook takes a shelf.

**Next year they have more stuff.** They are still buying things, and the unit was sized for the day they moved.

**And there is a second unit** across town holding duplicates of the important things in case of fire, sized identically, which fills at exactly the same rate.

The storage unit company does not care about the 10 cubic metres. It cares about the volume your things actually occupy, plus the walkway, plus next year, times the number of units.

## 77.4 Simple Explanation

**Storage sizing is one formula, applied honestly:**

```
storage = records per day
        x bytes per record ON DISK        (not logical: x2 to x4)
        x days retained
        x average growth over the window  (not today's rate)
        x copies                          (replicas, backups, DR)
        / safe fill level                 (disks at most ~70 to 80% full)
```

**The multipliers people forget, and their typical size:**

```
ON-DISK OVERHEAD    row headers, alignment, page fill        x1.2 to x1.5
INDEXES             each one stores the key again            +20 to +100%
UPDATES / BLOAT     PostgreSQL writes new row versions       x1.2 to x2
GROWTH              average over a 3-year window at 2x then  x2.4 vs year one
                    40% a year
COPIES              primary + replicas + backups + DR        x3 to x6
FILL LEVEL          act at 70 to 80% full                    x1.3 to x1.4
```

**Rule of thumb:** a relational row with a few indexes occupies **two to four times** its logical size. Measure your own once, early, and use the measured figure from then on.

**And database sizing asks four questions, not one:**

```
1. Does the data fit?                  bytes, with headroom
2. Can one node take the write rate?   writes per second at peak
3. Can storage serve the reads?        IOPS from the ACCESS PATTERN, not the bytes
4. Can it be restored in time?         size / restore throughput vs the RTO
```

## 77.5 Technical Deep Dive

### 77.5.1 The tracking platform's data, by type

Before sizing anything, list every kind of data and where it lives. Storage problems usually come from the rows nobody listed.

| Data | Volume today | Lives in | Retention |
|---|---|---|---|
| Shipments | 250,000 / day | PostgreSQL | 13 months hot, then archive |
| Scan events | 5,000,000 / day | PostgreSQL, Kafka | 13 months hot, 7 years archived (Chapter 6) |
| Proof-of-delivery photos | 200,000 / day | Object storage | 13 months |
| Tracking cache | 4,000,000 active | Redis (Chapter 78) | Memory only |
| Scan event stream | 5,000,000 / day | Kafka | 7 days |
| Access and application logs | 260,000,000 requests / day | Log cluster, then object storage | 14 days searchable, 1 year archived |
| Traces | 1% of requests, all errors | Tracing backend | 7 days |
| Backups and WAL archive | Derived | Object storage | 30 days |

### 77.5.2 Worked example: bytes per row from the schema

Start with the logical size, column by column.

```sql
CREATE TABLE scan_events (
    id            bigint       NOT NULL,   --  8
    shipment_id   bigint       NOT NULL,   --  8
    scanned_at    timestamptz  NOT NULL,   --  8
    received_at   timestamptz  NOT NULL,   --  8
    latitude      float8,                  --  8
    longitude     float8,                  --  8
    device_id     uuid         NOT NULL,   -- 16
    warehouse_id  integer      NOT NULL,   --  4
    event_type    smallint     NOT NULL,   --  2
    status        smallint     NOT NULL,   --  2   enrichment state
    payload       jsonb                    -- ~124 average, with its header
) PARTITION BY RANGE (scanned_at);
--                                            -----
--                                    logical ~196 bytes, "about 200"
```

**Column order matters for alignment.** PostgreSQL aligns 8-byte types to 8-byte boundaries, so a `smallint` placed between two `bigint` columns wastes 6 bytes of padding. Fixed-width 8-byte columns first, then 4, then 2, then variable-length ones, is free space saved on every row.

**Then the row on a heap page:**

```
tuple header               23 bytes, padded to 24
data                      ~196 bytes
alignment padding          to a multiple of 8         -> 224 bytes
line pointer in the page    4 bytes                    -> 228 bytes
page: 8,192 bytes, 24-byte header, 35 rows fit         -> ~234 bytes per row
```

**Then every index stores the key again:**

```
B-tree entry = 8-byte index tuple header + key (aligned) + 4-byte line pointer
pages are ~90% full for sequential keys, ~70% for random keys

primary key (id)                  8+8+4   = 20 B   sequential  -> ~23 B
(shipment_id, scanned_at)         8+16+4  = 28 B   random      -> ~40 B
(warehouse_id, scanned_at)        8+16+4  = 28 B   random      -> ~40 B
(device_id, scanned_at)           8+24+4  = 36 B   random      -> ~51 B
                                                               --------
                                                    indexes    ~154 B
```

**So before anything goes wrong:**

```
heap      ~234 B
indexes   ~154 B
total     ~388 B per row     = 2x the logical 196
```

### 77.5.3 Updates, bloat, and measuring the truth

**In PostgreSQL an UPDATE writes a new version of the row,** and the old version stays until vacuum reclaims it (Chapter 37). If the new version fits on the same page and no indexed column changed, it is a heap-only tuple update and the indexes are untouched. Otherwise the new version goes to another page and every index gets a new entry.

The enrichment worker set `status` on every scan event shortly after insert. With pages packed full (the default fill factor of 100), no update could stay on its page:

```
every row written twice                      heap grows ~60% in steady state
every index gets a second entry per row      indexes grow ~40%
vacuum frees the space for reuse,            the table never shrinks back
  but only after it has been used

heap      234 x 1.6  = ~375 B
indexes   154 x 1.4  = ~215 B
total                  ~590 B   -> "about 600 bytes", 3x the logical size
```

**The fix is to stop updating an append-only table.** Write the enrichment result into its own table, or into the event before insert. If an update is unavoidable, leave room for it on the page:

```sql
-- Leave 10% of each page free so updates of non-indexed columns
-- stay on the page and skip the indexes (heap-only tuple updates).
ALTER TABLE shipments SET (fillfactor = 90);
```

**Measure, do not compute, once real data exists.** The figure that goes into every later estimate is the measured one.

```sql
-- Average logical row size, from a sample
SELECT avg(pg_column_size(s.*)) AS logical_bytes
FROM scan_events s TABLESAMPLE SYSTEM (0.1);

-- Physical bytes per row, heap and indexes, across all partitions
SELECT sum(pg_relation_size(p.relid))                         AS heap_bytes,
       sum(pg_indexes_size(p.relid))                          AS index_bytes,
       sum(pg_total_relation_size(p.relid))
         / NULLIF(sum(c.reltuples), 0)                        AS bytes_per_row
FROM pg_partition_tree('scan_events') p
JOIN pg_class c ON c.oid = p.relid
WHERE p.isleaf;

-- Dead tuples awaiting vacuum: a rising number is bloat in progress
SELECT relname, n_live_tup, n_dead_tup, last_autovacuum
FROM pg_stat_user_tables
WHERE relname LIKE 'scan_events%'
ORDER BY n_dead_tup DESC;
```

**The same exercise for shipments,** a wider, frequently updated row:

```
logical row (addresses, references, dimensions, status, ETA)   ~1.2 KB
heap at fillfactor 90                                          ~1.6 KB
indexes (id, tracking_code unique, customer+created, status)   ~0.2 KB
update churn (status, ETA and timestamps change ~20 times)     x1.3
measured                                                       ~2.4 KB per shipment
```

**The tracking platform's measured figures, used for the rest of Part 2:**

```
scan_events   ~600 B per event on disk     5,000,000 / day  = 3.0 GB / day
shipments     ~2.4 KB per shipment         250,000 / day    = 0.6 GB / day
                                                               ------------
                                                               3.6 GB / day today
```

### 77.5.4 Growth over the retention window

**Using today's daily rate for every day of the window is the commonest growth error.** The tracking platform's base-case growth from Chapter 75 is 2x in year one, then 40 percent a year:

```
            starts at   ends at    average over the year
year 1      1.0x        2.0x       ~1.5x
year 2      2.0x        2.8x       ~2.4x
year 3      2.8x        3.9x       ~3.4x
                                   -----
3 years                            ~7.3 "years at today's rate"
```

(Taking the midpoint of each year is accurate to a few percent for growth this smooth. The exact average of exponential growth from `a` to `b` is `(b - a) / ln(b / a)`, which gives 7.15 here. The difference never changes a decision.)

**Section 77.1 redone with all three corrections:**

```
DAY ONE      3 GB / day of scan events (not 1)
GROWTH       doubles over the year: total after T days
             = 3 GB x 365 / ln 2 x (2^(T/365) - 1)
OTHERS       300 GB of shipments, WAL, temp files

2 TB full when  1,580 x (2^(T/365) - 1) + 300 = 2,000
                2^(T/365) = 2.08   ->  T = ~385 days      MONTH 13
```

**Three years, if nothing were ever archived:**

```
scan_events   3.0 GB x 365 x 7.3  = ~8.0 TB
shipments     0.6 GB x 365 x 7.3  = ~1.6 TB
```

### 77.5.5 Hot, warm, and cold: partitioning and archival

**Not all data needs to be in the database.** Tracking reads touch the last 16 days. Customer history queries reach back a year. Compliance needs seven years of scan events, read perhaps a few times a year.

```
HOT    PostgreSQL, indexed, on SSD          last 13 months
COLD   Parquet files in object storage      13 months to 7 years
       queried by an engine that reads Parquet directly when needed
```

**Partition by time so retention is a metadata operation.** Deleting 150 million rows a month with `DELETE` writes 150 million row versions to the log, bloats every index, and takes hours. Detaching and dropping a partition takes milliseconds.

```sql
CREATE TABLE scan_events_2026_12 PARTITION OF scan_events
    FOR VALUES FROM ('2026-12-01') TO ('2027-01-01');

-- Retention, after the partition has been exported to Parquet:
ALTER TABLE scan_events DETACH PARTITION scan_events_2025_11 CONCURRENTLY;
DROP TABLE scan_events_2025_11;
```

```java
// Partition maintenance as a scheduled job: create ahead, archive behind.
// pg_partman does the same; the point is that retention is automatic.
@Component
@RequiredArgsConstructor
public class ScanEventPartitionJob {

    private final JdbcTemplate jdbc;
    private final ParquetArchiver archiver;      // copies a partition to object storage
    private static final int HOT_MONTHS = 13;

    @Scheduled(cron = "0 0 4 * * *")           // daily, after the night sort
    public void maintain() {
        YearMonth now = YearMonth.now(ZoneOffset.UTC);

        // Always have the next two months ready, so inserts never fail.
        for (int i = 1; i <= 2; i++) createIfMissing(now.plusMonths(i));

        YearMonth expired = now.minusMonths(HOT_MONTHS);
        String name = partitionName(expired);
        if (!exists(name)) return;

        // Archive first, verify the row count, and only then drop.
        long rows = jdbc.queryForObject("SELECT count(*) FROM " + name, Long.class);
        long archived = archiver.export(name, "s3://tracking-archive/scan_events/" + expired);
        if (archived != rows) throw new IllegalStateException(
                "Archive of " + name + " has " + archived + " rows, table has " + rows);

        jdbc.execute("ALTER TABLE scan_events DETACH PARTITION " + name + " CONCURRENTLY");
        jdbc.execute("DROP TABLE " + name);
    }

    private void createIfMissing(YearMonth m) {
        jdbc.execute("CREATE TABLE IF NOT EXISTS " + partitionName(m) +
            " PARTITION OF scan_events FOR VALUES FROM ('" + m.atDay(1) +
            "') TO ('" + m.plusMonths(1).atDay(1) + "')");
    }

    private boolean exists(String name) {
        return Boolean.TRUE.equals(jdbc.queryForObject(
            "SELECT to_regclass(?) IS NOT NULL", Boolean.class, name));
    }

    private static String partitionName(YearMonth m) {
        return "scan_events_%d_%02d".formatted(m.getYear(), m.getMonthValue());
    }
}
```

**Cold data is dramatically smaller.** Parquet stores columns together, so timestamps compress as deltas, repeated warehouse and device ids as dictionaries, and the JSON payload with general-purpose compression.

```
PostgreSQL, hot           ~600 B per event
Parquet, compressed        ~40 B per event          ~15x smaller

Seven years of archive, at an average of ~4x today's rate:
   5 M x 4 x 365 x 7 x 40 B    = ~2 TB
```

**The entire seven-year archive is about the size of six months of the live table at year-three rates.**

**The hot database at the end of year three:**

```
last 13 months, average growth ~3.4x over that window

scan_events   395 days x 3.4 x 3.0 GB   = ~4.0 TB
shipments     395 days x 3.4 x 0.6 GB   = ~0.8 TB
                                           ------
data and indexes                           ~4.8 TB
/ 0.7 safe fill (vacuum, temp files, WAL)  ~6.9 TB volume per database node
```

### 77.5.6 Copies

**Every copy is a full multiple of the data it copies,** and Section 77.1's failover showed the consequence: copies fill together.

| Copy | Multiplier | Tracking platform, year 1 |
|---|---|---|
| Primary | 1x hot data | ~1.5 TB data, ~2.2 TB volume |
| Read replicas | 1x each | 2 normally, up to 5 in peak season (Chapter 75): 5 x 2.2 TB |
| Base backups | 4 weekly, compressed ~3x | 4 x 0.5 TB = 2 TB in object storage |
| WAL archive | ~10 GB/day, 30 days, compressed ~2x | ~150 GB |
| Kafka scan-events | 2.5 GB/day x 7 days x replication factor 3 | ~53 GB, ~200 GB by year 3 |
| Cross-region DR replica | 1x hot data | another 2.2 TB volume |

**Read replicas multiply storage as well as compute.** Adding three replicas for peak season adds three full volumes, which Chapter 75's plan has to pay for.

**Write-ahead log is larger than the data written.** Each change is logged, the first change to a page after a checkpoint logs the whole 8 KB page, and every index change is logged too. Two to three times the logical bytes written is common. A replication slot whose consumer has disappeared makes the primary keep all of it, forever:

```sql
-- Slots retaining WAL. An inactive slot with growing retained bytes
-- is Section 77.1's last 150 GB. Alert on it.
SELECT slot_name, active,
       pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)) AS retained
FROM pg_replication_slots
ORDER BY pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn) DESC;
```

PostgreSQL 13 and later can cap this with `max_slot_wal_keep_size`, which invalidates a slot rather than letting it fill the disk.

### 77.5.7 Blobs: proof-of-delivery photos

**Large binary objects do not belong in the database.** They inflate backups, replicas, and restore times, and object storage is far cheaper per gigabyte and replicates internally.

```
Deliveries with a photo:     200,000 / day
Photo, resized on device:    ~200 KB          (camera original ~4 MB)
Thumbnail:                   ~20 KB
Per day:                     200,000 x 220 KB         = ~44 GB / day
Retention 13 months, average growth ~3.4x by year 3:
                             44 GB x 395 x 3.4        = ~59 TB
```

**Photos are the largest dataset on the platform by an order of magnitude,** larger than the hot database, the archive, and the cache together. The database stores only the object key and a checksum.

**Two decisions made outside the server dominate this number.** Resizing on the driver's device from 4 MB to 200 KB is a 20x reduction: without it, 59 TB would be about 1.2 PB, and the uplink cost appears in Chapter 79. And the retention period is a business decision; 13 months instead of 7 years is a 6x difference.

**Use lifecycle rules for tiering.** Photos are viewed in the first days after delivery and almost never afterwards, so moving them to an infrequent-access tier after 30 days lowers the cost of the remaining twelve months substantially, at the price of a per-retrieval fee that the access pattern makes negligible.

### 77.5.8 Observability data: usually bigger than the database

```
ACCESS LOGS       260 M requests x ~500 B            = 130 GB / day raw
APPLICATION LOGS  ~4 lines per request x ~250 B      = 260 GB / day raw
                                                       -------------
                                                       390 GB / day raw

Searchable cluster, 14 days, index overhead x1.1, one replica x2:
   390 GB x 14 x 1.1 x 2                             = ~12 TB
Archive, compressed ~10x, kept 1 year (Chapter 6):
   39 GB x 365                                       = ~14 TB

TRACES            1% sampled + all errors: ~2.6 M traces x ~10 spans
                  x ~500 B                           = ~13 GB / day, 7 days = ~90 GB
METRICS           ~120,000 series, a sample per 15 s, ~1.5 B per sample
                                                     = ~1 GB / day
```

**The searchable logs are eight times the size of the hot database at year one.** That is normal, and it is why log volume deserves the same estimate as the database. The cheapest log line is the one not written: logging at debug level in production, or logging full request bodies, can multiply the 260 GB line several times over.

**Metrics stay small until a label has unbounded values.** A label holding the tracking code turns 120,000 series into tens of millions, which is a storage and memory failure for the metrics system rather than a slightly larger dashboard (Chapter 64).

### 77.5.9 Will one database do? The four tests

**Test 1: does it fit?** 4.8 TB of hot data at year three, on a volume of about 7 TB. Single volumes far larger than that are available. **Passes.**

**Test 2: can one primary take the write rate?**

```
night peak today              ~300 logical writes/s (3 statements each)
year 3 normal                 300 x 3.9         = ~1,200 /s
year 3 peak season            1,200 x 2.4       = ~2,800 /s
measured primary ceiling      ~4,000 /s, plan at 70% = 2,800 /s
```

**At the limit in year three's peak season.** This, not disk space, is what eventually forces sharding (Chapter 42), and Chapter 75's trigger-point rule says the project must start well before.

**Test 3: can storage serve the reads?** The access pattern, not the byte count, sets the input/output rate. Scan events are inserted in time order, so one shipment's 20 events are scattered across about 20 different heap pages. A cache miss that reads them from disk costs about 20 random reads:

```
1,200 misses/s at peak x ~20 random page reads = ~24,000 reads/s from storage
```

A general-purpose cloud SSD volume provides a few thousand operations per second by default. **This only works if the recent partitions and their indexes are in memory,** which is Chapter 78's database-memory calculation, or if the read path uses a per-shipment read model that stores the events together.

**Test 4: can it be restored in time?**

```
4.8 TB / ~250 MB/s restore throughput      = ~5.3 hours, plus WAL replay
```

If losing a node must not leave the platform with one fewer replica for more than two hours, a 4.8 TB node fails that requirement no matter how large a volume can be. **Restore time is often the real limit on how big a single database should get**, and it argues for archiving aggressively and keeping the hot set small.

### 77.5.10 The storage sheet

**The tracking platform, end of year three, base case:**

| Data | Where | Size | Copies | Total |
|---|---|---|---|---|
| Hot database (13 months) | PostgreSQL | ~4.8 TB data, ~6.9 TB volume | 1 primary + 2 to 5 replicas + DR | ~28 to 48 TB of block storage |
| Scan event archive (7 years) | Object storage, Parquet | ~2 TB at 7 years | Provider-managed | ~2 TB |
| Proof-of-delivery photos | Object storage | ~59 TB | Provider-managed | ~59 TB |
| Logs, searchable (14 days) | Log cluster | ~12 TB today, ~40 TB at year 3 | Included | ~40 TB |
| Logs, archived (1 year) | Object storage | ~14 TB today, ~45 TB at year 3 | Provider-managed | ~45 TB |
| Backups and WAL | Object storage | ~2 TB today, ~7 TB at year 3 | Provider-managed | ~7 TB |
| Kafka | Broker disks | ~70 GB x 3 | RF 3 included | ~0.2 TB |
| Redis | Memory | Chapter 78 | | |

**Read the table from the bottom up and the database is not the storage story.** Photos and logs together are over a hundred terabytes; the database and its copies are tens. The design decisions with the most leverage are photo resizing, photo retention, log levels, and how long logs stay searchable.

## 77.6 Architecture Diagram

```mermaid
graph TB
    W[Writes<br/>5M scans + 250k shipments/day today] --> PG[(PostgreSQL primary<br/>3.6 GB/day measured<br/>600 B per scan, 2.4 KB per shipment<br/>partitioned by month)]
    PG --> RR[(Read replicas<br/>2 to 5 FULL copies<br/>fill at the same rate)]
    PG --> WAL[WAL archive<br/>~10 GB/day, 30 days]
    PG --> BK[Base backups<br/>weekly, 4 kept]
    PG -->|partitions older than 13 months| AR[Parquet archive<br/>~40 B per event<br/>7 years = ~2 TB]
    D[Driver app<br/>resize 4 MB to 200 KB] --> OBJ[Object storage<br/>photos 44 GB/day<br/>~59 TB at year 3]
    API[API fleet] --> LOG[Logs<br/>390 GB/day raw<br/>12 TB searchable]
    LOG --> LA[Log archive<br/>compressed 10x, 1 year]
    SLOT[Abandoned replication slot<br/>retains WAL forever] -.->|fills the primary's disk| PG
```

```
  WRITES  5M scans + 250k shipments / day (today)
     |
  POSTGRESQL PRIMARY   600 B per scan event, 2.4 KB per shipment ON DISK
     |                 = 3.6 GB/day today; partitioned by month
     |                 volume sized for 13 months x growth / 0.7 fill
     |
     +--> READ REPLICAS     full copies, same size, fill TOGETHER
     |                      (Section 77.1: failover bought nothing)
     +--> WAL ARCHIVE       2 to 3x the bytes written; watch replication slots
     +--> BASE BACKUPS      weekly, compressed
     +--> ARCHIVE           partitions > 13 months -> Parquet, ~40 B/event
                            seven years = ~2 TB (about 6 months hot)

  DRIVER APP  resize 4 MB -> 200 KB on device (20x)
     +--> OBJECT STORAGE   photos 44 GB/day, ~59 TB at year 3: THE LARGEST DATASET

  API FLEET
     +--> LOGS             390 GB/day raw; 14 days searchable = ~12 TB today
                           (8x the hot database)
```

## 77.7 Request Flow

The life of one scan event's bytes, from insert to archive.

```mermaid
sequenceDiagram
    participant S as Scanner
    participant K as Kafka (RF 3, 7 days)
    participant PG as Primary
    participant R as Replicas
    participant W as WAL archive
    participant A as Parquet archive

    S->>K: scan event, ~500 B message
    Note over K: stored 3 times for 7 days
    K->>PG: INSERT, ~196 B logical
    Note over PG: heap ~234 B + 4 indexes ~154 B = ~388 B
    PG->>W: WAL record, plus a full page image after each checkpoint
    PG->>R: streamed WAL: each replica stores the row again
    K->>PG: enrichment UPDATE of status
    Note over PG: new row version on another page:<br/>heap and all 4 indexes grow: ~600 B in total
    Note over PG,A: 13 months later
    PG->>A: partition exported, row count verified
    Note over A: ~40 B per event, kept 7 years
    PG->>PG: DETACH and DROP partition (milliseconds, no bloat)
```

1. **One event is stored many times:** three Kafka replicas, the primary, every read replica, the log archive, the backups, and finally the archive.
2. **The on-disk row is twice the logical row** before any update, because of headers, alignment, page fill, and indexes.
3. **The update made it three times,** by writing a second version and second index entries.
4. **Time partitioning makes retention free,** where a bulk delete would have been the most expensive operation of the month.
5. **The archive form is fifteen times smaller** than the hot form, so moving data out is as much a storage decision as a cost one.

## 77.8 Internal Components

| Component | Role | Failure mode | Guard |
|---|---|---|---|
| Logical row size | Starting point | Used as the on-disk size | Multiply by measured overhead |
| Row overhead and alignment | Header, padding, page fill | Ignored | Order columns by width; measure |
| Indexes | Fast reads | Added freely; each is a full extra structure | Index only what is queried; size each |
| Updates and bloat | Row versions | Every row updated once, tripling size | Append-only tables; fill factor for updates |
| Growth over retention | Accumulation | Today's rate for every day | Average multiplier over the window |
| Partitioning | Cheap retention | Bulk DELETE of millions of rows | Time partitions; detach and drop |
| Archive | Cold, compressed data | Kept hot forever | Parquet in object storage after the hot window |
| Replicas | Read scale, failover | Fill together with the primary | Size every copy; alert on all |
| WAL and slots | Durability, replication | Abandoned slot retains WAL forever | Monitor retained bytes; cap slot WAL |
| Blobs | Photos and documents | Stored in the database | Object storage; key and checksum in the row |
| Logs and traces | Observability | Unsized, larger than everything else | Estimate them like data; control levels |
| Fill threshold | Headroom | Alert ignored because the estimate said years | Alert on the trend: days until full |

## 77.9 Production Example

**Discord's engineering blog** described in 2017 how it stores messages in Cassandra, partitioned by channel and a fixed time bucket so that no single partition grows without bound, and in 2023 how it migrated trillions of messages to ScyllaDB. The time bucket is the same idea as Section 77.5.5's monthly partitions: bound the size of the unit you manage, so that growth adds units rather than enlarging one.

**Uber's 2016 post on moving from PostgreSQL to MySQL** described PostgreSQL's write amplification in detail: an update writes a new row version and, unless it is a heap-only update, new entries in every index, all of which are written to the log and shipped to replicas. Whatever you think of the migration, the post is an unusually clear account of why updates inflate storage, log volume, and replication bandwidth, which is Section 77.5.3's mechanism at scale.

**Meta's f4 paper** (OSDI 2014) addressed the copies multiplier for photos directly. Its earlier Haystack system kept an effective replication factor of 3.6 for every blob; f4 stores "warm" blobs, which are read far less often than new ones, using erasure coding at an effective replication factor of 2.8, or 2.1 with cross-region XOR coding. It is the same observation as Section 77.5.7, that photos are read heavily when new and rarely afterwards, turned into a storage tier.

**Object storage lifecycle policies** from all major cloud providers implement tiering by age as configuration: objects move to cheaper, slower classes after a set number of days and are deleted at the end of retention. The design work is in choosing the thresholds from the access pattern, which is why the estimate in Section 77.5.7 asks when photos are viewed, not only how many there are.

## 77.10 Advantages

- **Disks are sized for what is actually stored,** not what the schema suggests.
- **Growth is planned over the whole retention window,** so volumes do not fill early.
- **Copies are sized together,** so a failover has somewhere to go.
- **The biggest consumers surface,** which are usually photos and logs rather than the database.
- **Partitioning makes retention cheap** and keeps the hot set small.
- **Archival shrinks old data dramatically** while keeping it queryable.
- **The four database tests** reveal the real limit, often write rate or restore time rather than size.

## 77.11 Limitations

- **Overhead varies by engine, schema, and workload,** so computed figures are approximate until measured.
- **Bloat depends on vacuum behaviour** and can change with load.
- **Compression ratios depend on the data,** and archive estimates can be off by 2x.
- **Retention is often set by law or contract,** not by engineering preference.
- **Partitioning adds operational work** and constrains unique keys and some queries.
- **Archived data is slower and costlier to query,** which matters when an investigation needs it.
- **Log volume changes with every release** that adds a log line.

## 77.12 Trade-offs

| Choice | Gain | Cost | Remove it and |
|---|---|---|---|
| More indexes | Faster queries | Storage and write cost per index | Slow or impossible queries |
| Append-only tables | Smallest, simplest storage | Corrections need new rows | Update churn and bloat |
| Fill factor below 100 | Updates stay on-page, indexes untouched | Larger heap on day one | Every update bloats indexes |
| Short hot window | Smaller database, faster restores | Older data is slower to reach | Large, slow-to-restore database |
| Columnar archive | ~15x smaller, cheap | Query engine needed; slower access | Old data stays hot and expensive |
| Many replicas | Read capacity, failover options | A full storage copy each | Fewer copies to serve reads |
| Photos resized on device | 20x less storage and bandwidth | Lower resolution | Petabytes of originals |
| Long log searchability | Easier investigations | Searchable storage is costly | Older logs need archive queries |
| Erasure coding for cold blobs | Lower replication overhead | Reconstruction cost on failure | Full replicas of rarely read data |

The trade at the centre: **every byte you keep hot buys speed for the queries that need it, and costs storage, backup time, and restore time for every copy.** Most data is hot for days and kept for years, so the right design keeps the hot window short and the cold form compact.

## 77.13 Common Mistakes

- **Sizing from logical row size,** forgetting headers, alignment, page fill, and indexes.
- **Using today's daily rate** for the whole retention window.
- **Forgetting other occupants** of the same volume: WAL, temp files, other tables.
- **Updating every row of an append-only table,** doubling it.
- **Bulk `DELETE` for retention** instead of dropping partitions.
- **Sizing the primary and forgetting the replicas,** which fill at the same rate.
- **Abandoned replication slots** retaining WAL until the disk fills.
- **Storing blobs in the database,** inflating backups and restores.
- **Not estimating logs,** which are often the largest dataset.
- **High-cardinality metric labels,** such as a tracking code.
- **Ignoring restore time** when deciding how big a node may grow.
- **Ignoring the disk alert** because a design document said it would last for years.
- **Unordered columns** wasting padding on every row.

## 77.14 Interview Questions

1. Walk through sizing a table from its schema. What multiplies the logical size?
2. Why does an UPDATE increase the storage of a PostgreSQL table?
3. How do you account for growth over a three-year retention window?
4. Why should retention use partitions rather than DELETE?
5. Where should images live, and what stays in the database?
6. A replica is promoted after the primary's disk fills. Why might that not help?
7. Which datasets usually exceed the database in size?
8. What limits other than disk space decide whether one database is enough?
9. How would you estimate the size of a seven-year archive?
10. How do you detect bloat, and how do you prevent it?

## 77.15 Production Best Practices

- **Measure bytes per row on real data early,** and use the measured number in every later estimate.
- **Order columns by width** to avoid alignment padding.
- **Keep event tables append-only;** put mutable state elsewhere.
- **Set a fill factor** on tables that are updated, so updates stay on the page.
- **Partition time-series tables by time** and retain by dropping partitions.
- **Archive to a compressed columnar format** after the hot window, verifying row counts before dropping.
- **Size every copy,** and alert on every copy's disk, not just the primary's.
- **Monitor replication slots** and cap retained WAL.
- **Store blobs in object storage** with lifecycle tiering; keep only keys and checksums in rows.
- **Estimate logs, traces, and metrics** as carefully as the database, and control log levels.
- **Alert on days until full,** computed from the growth trend, not only on percent full.
- **Include restore time** in deciding how big a single database may grow.
- **Revisit the storage sheet quarterly** against measured growth.

## 77.16 Summary

Section 77.1's estimate, 5 million events a day at 200 bytes for a total of 1 GB a day, predicted that a 2 TB volume would last five and a half years. It filled in thirteen months, because three ordinary multipliers were missing. A scan event occupied about 600 bytes on disk rather than 200; daily volume doubled over the year; and the volume also held other tables, the write-ahead log, and, at the end, a week of log retained for a replication slot nobody was using. The replica had the same disk at the same fill, so failover bought nothing, and the alert that fired five weeks early was ignored because the estimate said there was no hurry.

**The on-disk size of a row is two to four times its logical size.** For the scan event, the row header, alignment, and page fill took 196 logical bytes to about 234 on the heap, four B-tree indexes added about 154 more, and an update to every row after enrichment, unable to stay on a full page, created a second row version and a second entry in every index, giving about 600 bytes. Ordering columns by width, keeping event tables append-only, and leaving page space on tables that must be updated all reduce it, and measuring with `pg_total_relation_size` replaces the estimate as soon as real data exists.

**Growth must be averaged over the retention window,** not taken at today's rate. With growth of 2x in the first year and 40 percent a year after, three years hold about 7.3 years' worth of today's volume. **Copies multiply all of it:** every read replica is a full copy that fills at the same rate, backups and log archives add more, and Kafka stores each message three times.

**Data has temperature, and the design should follow it.** Tracking reads touch sixteen days; compliance needs seven years. Partitioning scan events by month makes retention a metadata operation, and exporting old partitions to compressed Parquet shrinks each event from 600 bytes to about 40, so seven years of archive occupies about as much as six months of the live table.

Finally, **the database is usually not the largest dataset.** Proof-of-delivery photos reach about 59 TB by year three even after resizing on the device, and searchable logs are already eight times the size of the hot database. Deciding whether one database is enough also depends on more than bytes: the write rate reaches the primary's limit in year three's peak season, the scattered layout of events makes cache misses cost twenty random reads each, and a 4.8 TB node takes over five hours to restore. Those limits, not disk capacity, are what force the next architectural step.

## 77.17 Quick Revision Notes

- **storage = records/day x on-disk bytes x days x average growth x copies / safe fill.**
- **On disk = 2 to 4x logical.** Scan event: 196 logical, ~388 with indexes, ~600 with update churn.
- **PostgreSQL row:** 24-byte header, 8-byte alignment, 4-byte line pointer, 8 KB pages.
- **Each B-tree index** stores key + ~12 bytes per row, at 70 to 90% page fill.
- **UPDATE writes a new row version;** off-page updates add entries to every index.
- **Append-only event tables.** Fill factor < 100 for updated tables.
- **Growth:** 2x then 40%/yr gives ~7.3 years of today's volume over 3 years.
- **Partition by time;** retention = DETACH + DROP, never bulk DELETE.
- **Parquet archive ~40 B/event,** ~15x smaller than hot rows.
- **Replicas are full copies** and fill together. Watch replication slots.
- **Blobs in object storage.** Photos (~59 TB at year 3) are the largest dataset.
- **Logs are bigger than the database** (~12 TB searchable vs ~1.5 TB hot DB at year 1).
- **Four database tests:** fits? write rate? IOPS from the access pattern? restore time?
- **Running numbers:** 3.0 GB/day scans + 0.6 GB/day shipments today; ~4.8 TB hot at year 3.

## 77.18 Mini Quiz

1. A row has 150 logical bytes and three indexes on 8-byte keys. Roughly how much disk does it use in PostgreSQL?
2. Why did promoting a replica not solve Section 77.1's full disk?
3. A table grows 2x in year one and 40 percent in each of the next two years. How many "years at today's rate" does a three-year retention hold?
4. Why is dropping a partition better than deleting the rows it contains?
5. The tracking database is 4.8 TB. What could stop it being a single node, if disks of 64 TB exist?
6. Why do photos belong in object storage rather than the database?
7. What made the scan events table three times its logical size rather than two?

**Answers**

1. Roughly 270 bytes before any updates, nearly twice the logical size, and 350 to 430 if every row is updated once. The heap row is about 150 bytes of data plus a 24-byte header, padded to a multiple of 8, plus a 4-byte line pointer, so about 180, and page fill takes it to roughly 190. Each index entry is an 8-byte index tuple header, the 8-byte key, and a 4-byte line pointer, about 20 bytes, which at 70 to 90 percent page fill becomes 23 to 29 bytes; three of them add roughly 75 to 85. That gives about 270 bytes before any updates. If rows are updated after insert and the update cannot stay on the page, add 30 to 60 percent. The exact figure is less important than the habit: a row with indexes is never its logical size, and measuring one real table settles the multiplier.

2. Because a replica is a copy of the primary's data, stored on a volume of the same size, receiving the same writes. When the primary's disk was full, the replica's disk was at the same fill, 99.6 percent, because it had received every byte the primary had. Promotion moved the writes onto a disk with almost no free space, which bought minutes rather than hours. Failover protects against a node failing independently; it cannot protect against a condition that every copy shares by construction, such as running out of space or a bad write that replicates everywhere. Storage alerts and capacity must therefore be planned for every copy together.

3. About 7.3. The average multiplier in year one, rising from 1x to 2x, is about 1.5. Year two rises from 2x to 2.8x, averaging about 2.4. Year three rises from 2.8x to about 3.9x, averaging about 3.4. Summing gives 7.3 years of storage at today's daily rate, rather than the 3 years a naive estimate would use. Using exact exponential averages gives 7.15, a difference that never changes a decision. Most of the data is written in the later years, so the last year alone holds almost half the total, which is why using today's rate underestimates so badly.

4. A DELETE of millions of rows writes a new state for every row to the write-ahead log, leaves dead row versions in the heap and dead entries in every index for vacuum to clean up, generates replication traffic for every replica, and can run for hours while competing with production writes. The space is reusable afterwards but the files do not shrink. Detaching and dropping a partition is a metadata change: it removes whole files, completes in milliseconds, generates almost no log, and leaves no bloat. Time partitioning also keeps the active partitions small, which helps vacuum and keeps the recent indexes in memory.

5. Several things other than disk space. The write rate: the primary's measured ceiling is about 4,000 logical writes per second, and year three's peak season reaches about 2,800, the planning limit at 70 percent. The input/output rate on misses: because events for one shipment are scattered across pages, each miss costs around 20 random reads, so the hot partitions must fit in memory, which a larger dataset makes harder. And restore time: at around 250 MB per second, restoring 4.8 TB takes over five hours, which may violate the recovery target for rebuilding a replica or recovering from a corruption. Any of these can force partitioning, archiving, or sharding before disk capacity does.

6. Because they are large, write-once, and read rarely after the first days, which is exactly what object storage is built for and what a relational database handles worst. In the database, 59 TB of photos would be copied to every replica, included in every backup, shipped through the write-ahead log, and restored with every recovery, turning a 5-hour restore into days. Object storage replicates internally for durability, costs far less per gigabyte, scales without capacity planning, supports lifecycle tiering by age, and serves downloads through a CDN. The database keeps the object key and a checksum, which is all the relational queries need.

7. The update after enrichment. The heap row plus four indexes came to about 388 bytes, twice the logical size. Then every row's `status` column was updated once. With pages packed full, no new version could fit on its original page, so each update wrote a new row version elsewhere and a new entry in every index, even though no indexed column had changed. Vacuum later freed the old versions for reuse, but in steady state the heap ran about 60 percent larger and the indexes about 40 percent larger, giving about 600 bytes. Keeping the table append-only, or leaving free space on each page with a lower fill factor so heap-only updates are possible, removes most of that.

## 77.19 Hands-on Exercise

**Part 1: compute a row.** Take one table you own. Compute its logical row size from the schema, then its heap size with header, alignment, and page fill, then each index's size.

**Part 2: measure it.** Load a million realistic rows. Measure `pg_column_size`, `pg_relation_size`, and `pg_indexes_size`. Compare with Part 1 and explain any gap above 20 percent.

**Part 3: reorder columns.** Reorder the columns by width, reload, and measure the change in heap size.

**Part 4: cause bloat.** Update one non-indexed column on every row with fill factor 100, then measure heap and index sizes and dead tuples. Repeat with fill factor 90 and compare.

**Part 5: partition and drop.** Partition the table by month. Time a bulk `DELETE` of one month against `DETACH` and `DROP` of the equivalent partition, and compare the WAL generated by each.

**Part 6: archive.** Export one partition to Parquet with compression. Compare bytes per row with the PostgreSQL figure.

**Part 7: abandon a slot.** Create a logical replication slot, disconnect its consumer, generate writes, and watch retained WAL grow. Then configure `max_slot_wal_keep_size` and repeat.

**Part 8: build the storage sheet.** For your system, list every dataset including logs, traces, blobs, and backups. Size each over three years with growth and copies, and identify the largest three.

## 77.20 Further Reading

- The PostgreSQL documentation chapters on database page layout and on TOAST, for the exact row and page structure.
- The PostgreSQL documentation on table partitioning and on `max_slot_wal_keep_size`.
- Discord engineering blog: "How Discord Stores Billions of Messages" (2017) and "How Discord Stores Trillions of Messages" (2023).
- Uber engineering blog: "Why Uber Engineering Switched from Postgres to MySQL" (2016), for write amplification and replication volume.
- Muralidhar et al., "f4: Facebook's Warm BLOB Storage System," OSDI 2014.
- The Apache Parquet documentation on encodings and compression.
- Chapter 12 for durability, Chapter 37 for MVCC and vacuum, Chapter 42 for sharding, Chapter 43 for partitioning, Chapter 47 for read replicas, Chapter 64 for metrics cardinality, Chapter 75 for the growth model, and Chapter 78 for the memory needed to keep the hot set fast.

---

**Next chapter: Chapter 78, Memory, Cache Sizing, and CPU.** Why a 1.2 KB cache entry occupies nearly 3 KB in a Java heap, how to size Redis from the working set and what happens to the hit ratio when it outgrows memory, and how to turn milliseconds of CPU per request into the number of instances you run.
