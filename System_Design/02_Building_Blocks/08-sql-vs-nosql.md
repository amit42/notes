# 2.8 — SQL vs NoSQL

> The longest-running debate in databases. The honest answer in 2026: use SQL by default, reach for NoSQL when SQL's shape or scale doesn't fit. This chapter cuts through the marketing and gives a decision matrix, the four NoSQL flavours, and the polyglot-persistence pattern most large systems converge on.

## The two families, briefly

### SQL (relational)

- Rows in tables; columns are typed and schema-bound.
- ACID transactions; strong consistency by default.
- SQL as the query language; joins, aggregates, subqueries.
- Vertical scaling primarily; horizontal scaling is a project.
- Examples: Postgres, MySQL, SQL Server, Oracle, SQLite.

### NoSQL (non-relational)

Umbrella term for everything else. The four major flavours are below.

- Flexible / schema-less.
- Often eventually consistent (tunable).
- No standard query language; each system has its own.
- Horizontal scaling is a first-class feature.

## The four NoSQL flavours

### Key-value stores

The simplest model: `key → value`. The value is an opaque blob (or simple type).

- **Use for**: caches, session storage, simple lookups, leaderboards (Redis sorted sets).
- **Examples**: Redis, Memcached, DynamoDB (in key-value mode), Riak.

```
"session:abc"  →  {user: 42, expires: ...}
"counter:posts:42"  →  1052
```

### Document stores

`key → JSON-like document`. Documents can be queried by fields inside.

- **Use for**: nested data with variable schema (product catalogs, user profiles, content blobs).
- **Examples**: MongoDB, Couchbase, AWS DocumentDB, Firestore.

```
{ _id: 42,
  name: "Alice",
  address: { city: "Mumbai", zip: "400001" },
  tags: ["premium", "early-adopter"] }
```

Modern Postgres with JSONB columns gives you a strong-consistency document store without a separate system — *the default I'd reach for in 2026*.

### Wide-column / column-family

Rows have a key; columns can vary per row; columns are grouped into families. Optimised for distributed sequential reads and very large datasets.

- **Use for**: time-series, event logs, very wide tables, write-heavy workloads.
- **Examples**: Cassandra, Bigtable, HBase, ScyllaDB.

```
Row key: user_42
  cf_profile: name=Alice, email=...
  cf_activity:
      ts=2026-05-01: login
      ts=2026-05-02: post_created
      ts=2026-05-03: comment_added
```

Cassandra's data model is *driven by the query*: design your tables for how you'll read, denormalize aggressively. Joins are not supported.

### Graph

`nodes + edges + properties on both`. Optimised for traversal.

- **Use for**: social graphs, recommendation engines, fraud detection, knowledge graphs.
- **Examples**: Neo4j, Amazon Neptune, JanusGraph, ArangoDB (multi-model).

Graphs let you answer "friends-of-friends-of-friends with 2-hop in common" with one query. SQL can do it with recursive CTEs but at 100× the cost for deep traversals.

## The honest decision matrix

| Dimension | SQL wins when | NoSQL wins when |
|---|---|---|
| Data shape | Rows and columns are stable | Schema varies per record / nested |
| Joins | Frequent across tables | Rare; data is denormalized |
| Transactions | Multi-row ACID is required (money, inventory) | Single-row atomic is enough |
| Consistency | Strong by default needed | Eventual is acceptable |
| Scale | Up to ~10 TB and 100 K writes/s | Beyond, especially write-heavy |
| Schema evolution | Rare; well-thought-out | Fast iteration; fields come and go |
| Query patterns | Ad-hoc, BI, analytics | Known up front; few patterns |
| Operational maturity | Industry-standard tooling | Newer; less battle-tested in some flavours |

## Default in 2026

**Start with Postgres**. It does:

- Strong consistency, ACID transactions.
- JSONB for document-like data with indexing (GIN).
- Arrays, full-text search (GIN), vector search (pgvector).
- PostGIS for geo.
- Trigger functions, materialised views, partitioning.
- Replication, streaming, logical replication for CDC.
- Battle-tested operations, vast tooling.

Postgres alone covers ~80% of products under 5 TB and 50 K writes/s. **Add NoSQL when Postgres doesn't fit a specific workload**, not because the design doc said "modern stack."

When to add a NoSQL beside Postgres:

| Add this | When |
|---|---|
| **Redis** | You need a cache or session store (~always) |
| **Cassandra / DynamoDB** | You exceed ~50 K writes/s on a single table |
| **Elasticsearch** | You need full-text search / log search at scale |
| **MongoDB** | Heavily nested schemas that change weekly |
| **Neo4j** | Graph traversals are your core query |
| **InfluxDB / TimescaleDB / ClickHouse** | Time-series or analytics workload |
| **Pinecone / pgvector / Weaviate** | Embedding search for ML |
| **S3 / object storage** | Anything > 1 MB per blob |

## Polyglot persistence

Most large systems converge on **multiple databases, each for what it's best at**:

```
Service A ─► Postgres  (transactional state)
         ─► Redis      (cache, sessions)
         ─► Elasticsearch (search index)
         ─► S3         (user uploads)
         ─► Cassandra  (event log, time-series)
         ─► Kafka      (events between services)
```

The cost: more operational surfaces, more data-consistency reasoning ("the Postgres has the truth; Elasticsearch is async; treat search results as 5-min stale").

The benefit: each workload runs on a system tuned for it.

## ACID vs BASE

Old framing: SQL is **ACID** (Atomic, Consistent, Isolated, Durable). NoSQL is **BASE** (Basically Available, Soft state, Eventually consistent).

This framing is dated. Many NoSQL systems offer tunable consistency (DynamoDB strong reads, MongoDB write concerns, Cassandra QUORUM). Many SQL systems run replicas async (stale reads). The dichotomy isn't binary.

What's true:
- SQL gives you ACID **by default**. You opt out (read replicas, weaker isolation) for performance.
- NoSQL gives you BASE **by default**. You opt in (strong reads, transactions) for correctness.

## Schema flexibility — myth vs reality

NoSQL is sold as "schemaless." In practice:

- Code still expects fields. A document without `user_id` breaks the consumer.
- "Schema-on-read" pushes the schema into application code rather than the DB.
- Schema migrations are often **harder** in NoSQL because there's no DDL to run; you migrate by rewriting documents.

Postgres with JSONB gives you schema flexibility *and* the option to enforce schema (CHECK constraints on JSON paths). Best of both.

## Real numbers: when SQL hits a wall

A single Postgres on 2026 hardware (4 vCPU, 16 GB RAM, gp3 SSD):
- ~30 K simple reads/s, ~5 K simple writes/s.
- ~1 TB easily; ~10 TB with care; ~50 TB is heroic.
- ~1 000 concurrent connections (use PgBouncer; the real number is much higher with pooling).

A big managed Postgres (Aurora, AlloyDB) handles much more — millions of reads/s with read replicas, ~100 K writes/s on the primary, multi-TB+.

**Cassandra cluster** of 10 nodes:
- ~100 K writes/s sustained; 100s of K reads/s.
- Petabytes if you have the hardware.

**DynamoDB**:
- Auto-scaling; ~unbounded throughput.
- ~1 ms p99 reads/writes.
- Costs scale linearly with capacity.

Numbers vary wildly by workload — benchmark your own.

## Common pitfalls

- **"NoSQL because it's web-scale."** Most workloads aren't web-scale. Use the simpler thing.
- **"SQL because that's what I know."** Some workloads truly are write-heavy time-series or unbounded-graph; SQL is wrong for them.
- **Treating MongoDB as a Postgres with JSON.** It has different consistency semantics, different index ergonomics, different failure modes.
- **Joining across services / shards in application code.** N+1 queries; latency stacks.
- **Picking based on the wrong column count.** "I have a wide table → wide-column store!" Not the reason. The reason is the access pattern (write-heavy, range-scans by row key) and scale.
- **Eventually-consistent reads in places where users notice.** "Why don't I see the post I just made?"
- **Migration cost.** Switching DB is a 6-12 month project at meaningful scale. Choose carefully the first time.

## Summary

| Choice | When |
|---|---|
| **Postgres** | Default. Until you have a specific reason not to. |
| **Redis** | Caching, sessions, rate-limit state, real-time leaderboards |
| **Cassandra / DynamoDB** | Write-heavy, partition-friendly, eventual-consistent OK |
| **MongoDB** | Variable nested document with strong schema-flex needs |
| **Elasticsearch** | Search and log analytics |
| **TimescaleDB / ClickHouse** | Time-series and analytics |
| **Neo4j** | Graph queries are central |
| **S3 / blob store** | Files, anything > 1 MB |
| **Object cache + DB** | The 2026 default web stack |

Don't pick on hype. Pick on **read/write ratio, query patterns, scale, consistency needs, and operational competence**. Start with Postgres + Redis + S3 + Kafka. Add the rest only when a specific workload requires it.

Next: real-time push — long-polling, WebSockets, SSE.
