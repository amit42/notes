# 4.4 — Databases: RDS, Aurora, DynamoDB, ElastiCache

> AWS has a database for every workload — relational (RDS, Aurora), key-value at scale (DynamoDB), in-memory (ElastiCache), graph (Neptune), warehouse (Redshift), time-series (Timestream), document (DocumentDB), ledger (QLDB). For 95% of backend work, you need RDS, Aurora, DynamoDB, and ElastiCache. The rest you adopt only when warranted.

## The 4-service taxonomy

| Workload | Service |
|---|---|
| Relational (transactional) | **RDS** (or **Aurora**) |
| Key-value at scale | **DynamoDB** |
| Cache, sessions, pub/sub | **ElastiCache** (Redis or Memcached) |
| Analytics (warehouse) | Redshift / Athena (later) |

## RDS — Relational Database Service

Managed Postgres, MySQL, MariaDB, Oracle, SQL Server. AWS handles backups, patching, replicas, failover.

### Engine choice

Default: **Postgres** (PostgreSQL). Or MySQL if you've already standardized.

- Postgres: most feature-rich. JSON, full-text, geospatial, foreign data wrappers.
- MySQL: simpler, older, still excellent.
- Don't pick Oracle / SQL Server unless you must — license costs are massive.

### Instance classes

Same family naming as EC2 (`db.m6i.large`, `db.r6g.xlarge`). For DBs:

- **db.m** — general purpose (web app DBs).
- **db.r** — memory-optimized (large datasets, analytics).
- **db.t** — burstable (dev/test only; do NOT use in production at any scale).

Multi-AZ doubles the instance cost (sync replica in another AZ).

### Storage

- **gp3** — default; scalable IOPS.
- **io1 / io2** — provisioned IOPS for high-throughput DBs.
- Auto-scaling enabled by default — grows as you fill it.

### Multi-AZ

```
   ┌──────────────────────────────────────────────┐
   │  Primary (AZ-a)  ──sync replication──▶  Standby (AZ-b)│
   │     ▲                                                  │
   │     │ writes/reads                                     │
   └─────┴──────────────────────────────────────────────────┘
                                  │
                            ┌─────▼─────┐
                            │ App tier  │
                            └───────────┘
```

Sync replication; ~30-60s failover on primary failure (DNS switches to standby; clients reconnect).

**Always Multi-AZ for production.** It's a click; cost is 2x; HA is huge.

### Read replicas

```
   Primary  ──async replication──▶  Read replica 1
                                ──▶  Read replica 2
                                ──▶  Read replica 3 (in another region)
```

Up to 5-15 read replicas. Reads can be served by replicas; writes only by primary.

For read-heavy workloads, read replicas scale reads horizontally. Async means slight lag — reads from replicas may be stale by ms-seconds.

### Backups

- **Automated backups** (default): point-in-time recovery within retention window (default 7 days, max 35).
- **Manual snapshots**: keep indefinitely; useful for release branches.

PITR is RPO ~5 minutes. Combined with cross-region snapshot copy → DR.

### Pricing

Roughly 2-5x raw EC2 for the same instance class — paying for the managed layer.

Reserved Instances and Aurora Reserved Instances available; commit for steady-state DBs.

### When RDS is right

- New relational workload. Pick Postgres. Multi-AZ.
- Migrating an existing relational DB to AWS.
- Need standard relational features (joins, transactions, foreign keys).

### When RDS is wrong

- Web-scale at billions of requests/day (Aurora or DynamoDB).
- Need true multi-region active-active (DynamoDB Global Tables).
- Need sub-millisecond latency (DynamoDB or ElastiCache).

## Aurora — AWS's cloud-native RDBMS

Postgres/MySQL-compatible, but with a cloud-native storage layer. AWS describes Aurora as "5x faster than MySQL, 3x faster than Postgres." Reality: faster, scales reads to 15 replicas, scales storage to 128 TB automatically, fails over in <30s.

### Aurora architecture

```
   Writer Pod         Reader Pod 1       Reader Pod 2       ...
        │                  │                   │
        └──────────┬───────┴───────────────────┘
                   │
            ┌──────▼──────┐
            │  Aurora     │  ← shared storage layer
            │  storage    │  ← replicates 6 ways across 3 AZs
            │             │  ← auto-scales 10 GB to 128 TB
            └─────────────┘
```

Storage is decoupled from compute. Writer and readers share the same storage. Replication is *at the storage layer*, not at the database — much faster, no replica lag for committed writes.

### Aurora Serverless v2

Aurora auto-scaling capacity in milliseconds. Scale from 0.5 ACU (1 GB RAM) up to 128 ACU (256 GB RAM) automatically.

For dev/staging or unpredictable workloads, Aurora Serverless v2 is great. For production with steady load, fixed instance classes are often cheaper.

### Aurora Global Database

Cross-region replication with ~1s lag. Promote a region as primary for failover. Real multi-region DR for relational data.

### When Aurora over RDS

- Higher performance needs.
- More than 5 read replicas needed.
- Aurora Serverless for variable workload.
- Aurora Global Database for multi-region.
- Slightly higher cost than RDS, but better at scale.

For greenfield, **default to Aurora Postgres** if it's available in your region.

## DynamoDB — managed NoSQL key-value

A serverless, fully managed key-value (and document) database. The Good Parts course describes it as "a partitioned B-tree as a service." 11-nine durability; single-digit ms reads/writes; scales to millions of QPS.

### Data model

- **Table**.
- **Primary key**: either a **partition key** alone, or **partition key + sort key** (composite).
- Items have any number of attributes (no schema).
- Up to 400 KB per item.

```
   Table: Orders

   PartitionKey: customer_id  SortKey: order_id  Attributes:...
   1                          o-1001             total=42.0, items=[...]
   1                          o-1002             total=15.0, items=[...]
   2                          o-2001             total=99.0, items=[...]
```

`get(customer_id=1, order_id=o-1001)` is O(1).
`query(customer_id=1)` returns all orders for that customer, sorted by `order_id`.

### Capacity modes

- **On-demand** (default for new tables): pay per request. $1.25 / million writes, $0.25 / million reads. No capacity planning.
- **Provisioned**: pay for capacity reserved. Cheaper if you can predict; you handle scaling.

Start on-demand; move to provisioned only when usage is steady and the savings justify the management burden.

### Indexes

- **Local Secondary Index (LSI):** same partition key, different sort key. Strongly consistent. **Constrains items per partition key to 10 GB** — avoid.
- **Global Secondary Index (GSI):** independent partition + sort key. Eventually consistent. The right choice for secondary access patterns.

### Strengths

- Web-scale traffic handled trivially.
- Predictable single-digit-ms latency.
- Serverless: no instance management.
- Cross-region replication via **Global Tables**.

### Weaknesses

- No joins or rich queries. App-side aggregation.
- No SQL. Access patterns must be designed up-front.
- Storage cost higher than S3 ($0.25/GB vs $0.023/GB).
- "Hot partition" problem if access is skewed.
- Eventually consistent reads by default (strongly consistent costs 2x).

### When DynamoDB is right

- Predictable access patterns by primary key.
- Web-scale traffic.
- Single-table design (modern best practice).
- Mixed with Lambda — pay-per-use everything.

### When DynamoDB is wrong

- You need ad-hoc queries (no JOINs, no aggregations).
- Highly relational data (orders + customers + products + ...).
- Strong consistency for everything (RDS is more natural).
- Analytics / reporting (offload to Athena over S3).

Cross-link: chapter 4.8 has a deeper opinionated take from the Good Parts course.

## ElastiCache — managed Redis/Memcached

In-memory cache. Microsecond latency. Volatile (or persisted via snapshots; not a primary DB).

### Redis vs Memcached

| | Redis | Memcached |
|---|---|---|
| Data structures | Strings, lists, sets, sorted sets, hashes, streams, pub/sub | Just strings |
| Persistence | Optional snapshotting, AOF | None |
| Replication | Yes | No |
| Cluster mode | Yes | Yes |

**Default: Redis.** Memcached is fine for a pure cache; Redis can do more.

### ElastiCache offerings

- **ElastiCache for Redis** — managed Redis 6/7.
- **ElastiCache Serverless** — auto-scaling capacity; pay per use.

Use cases:

- **Cache** — application-level cache in front of an RDS/DynamoDB.
- **Session store** — sticky-less sessions for horizontal scaling.
- **Pub/sub** — light message bus.
- **Rate limiting** — atomic INCR with TTL.
- **Real-time leaderboards** — sorted sets.

### MemoryDB

A newer service: Redis-compatible, durable, multi-AZ. Use when you want Redis semantics as a primary store (not just a cache).

### Common patterns

- **Cache-aside:** app checks cache; misses → fetch from DB → store in cache.
- **Write-through:** app writes to cache; cache writes to DB.
- **Write-behind:** app writes to cache; cache writes to DB asynchronously.

Cache-aside is the default.

## Picking a database — a decision tree

```
   Relational, transactional, < 100k QPS?
      └─▶ Aurora Postgres (or RDS Postgres)

   Web-scale key-value, single-table access patterns?
      └─▶ DynamoDB

   Cache or session store?
      └─▶ ElastiCache Redis (or MemoryDB if durability needed)

   Analytics / warehouse?
      └─▶ Redshift, Athena over S3 (later)

   Graph (social, recommendations)?
      └─▶ Neptune (niche)

   Time series (metrics, IoT)?
      └─▶ Timestream

   Document?
      └─▶ DocumentDB (MongoDB-compatible, less mature; or use Postgres JSONB)
```

**The default starter stack: Aurora Postgres + ElastiCache Redis + S3.** For pure pay-per-use serverless: DynamoDB + Lambda.

## A typical app's data tier

```
   Reads ──▶ Redis (hot cache)
                │ miss
                ▼
            Aurora Postgres (primary store, Multi-AZ)
                │ async
                ▼
           Read replicas (analytics, reports)

   Async writes via SQS / Kinesis → Lambda → DynamoDB / S3
   Heavy analytics → ETL → Redshift / Athena
```

Mixed databases per workload is normal — "polyglot persistence." Don't try to force one database to do all the work.

## Operations notes

### Backups

- RDS / Aurora: automated daily snapshots + PITR. Configure retention.
- DynamoDB: PITR + on-demand backups.
- ElastiCache: snapshots to S3 (Redis).

**Test restores annually.** A backup you've never restored isn't a backup.

### Encryption

- RDS / Aurora: enable encryption at creation. Can't enable after.
- DynamoDB: encrypted by default.
- ElastiCache: optional in-transit (TLS) and at-rest encryption. Enable both.

### Networking

- Put DBs in private subnets. Never publicly accessible.
- Restrict security groups to app SG only.
- Use VPC endpoints for cross-VPC access.

### Migrations

- **AWS DMS** (Database Migration Service): one-time or ongoing replication between sources/targets.
- **Schema Conversion Tool**: cross-engine schema migration (e.g., Oracle → Postgres).

## Common pitfalls

- **Single-AZ RDS in production.** A node restart = downtime. Always Multi-AZ.
- **`t` instance for production DB.** Burst credits exhaust under load.
- **Public RDS endpoint.** Private subnet + SG only.
- **DynamoDB without thinking about access patterns.** "Just storing things" → expensive scans.
- **Caching without TTL.** Stale data forever.
- **No backup test.** Snapshots untested = no backup.
- **Read replicas as a silver bullet.** Replica lag matters; reads from replicas may be stale.

## Summary

| Service | Use |
|---|---|
| **Aurora Postgres / MySQL** | Default relational. |
| **RDS** | Same engines; simpler when Aurora isn't available. |
| **DynamoDB** | Web-scale key-value. Serverless. |
| **ElastiCache Redis** | Cache, sessions, pub/sub. |
| **MemoryDB** | Redis as durable primary. |
| **Redshift / Athena** | Analytics. |
| **Neptune / Timestream / DocumentDB / QLDB** | Niche. Use only when warranted. |

Default starter stack: **Aurora Postgres + ElastiCache Redis + S3**. Add DynamoDB for specific workloads.

Next: [4.5 Networking — VPC, Subnets, ALB, Route 53, CloudFront](./05-networking.md).
