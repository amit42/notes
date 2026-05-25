# 5.1 — SQL vs NoSQL: When to Use Which

> "Which database should we use?" is one of the most consequential early decisions in any system. The honest answer is rarely "SQL" or "NoSQL" — it's almost always "both, for different parts." This chapter is a decision framework, not a verdict.

## The seven dimensions that matter

When choosing a data store, evaluate against these dimensions in order:

| Dimension | Question | SQL leans | NoSQL leans |
|---|---|---|---|
| **Schema stability** | How often does the data model change? | Stable, slow-evolving | Rapidly evolving |
| **Relationship complexity** | Many cross-entity relationships? | Yes — joins | No / few — denormalize |
| **Transaction needs** | Need ACID across multiple records? | Yes | Often no |
| **Query flexibility** | Many ad-hoc query patterns? | Yes | Often no — design queries upfront |
| **Scale axis** | Vertical or horizontal? | Vertical first | Horizontal first |
| **Consistency** | Strong consistency required? | Yes | Often eventual |
| **Object/data shape** | Tabular or nested/document? | Tabular | Nested / variable |

A real system has different answers per subsystem. The financial subsystem leans hard SQL. The product catalog leans document. The session cache leans key-value. **Pick per workload, not per company.**

## Decision tree

```
Start

├── Need ACID transactions across many entities?
│   ├── YES → SQL (PostgreSQL, MySQL, SQL Server)
│   └── NO ↓
│
├── Is your data deeply nested or variable per record?
│   ├── YES → Document store (MongoDB, Couchbase)
│   └── NO ↓
│
├── Is your access pattern dominated by single-key lookups at very high throughput?
│   ├── YES → Key-value (Redis, DynamoDB)
│   └── NO ↓
│
├── Are you storing time-series or wide rows with sparse columns?
│   ├── YES → Column-family (Cassandra, ClickHouse)
│   └── NO ↓
│
├── Is your data a graph and do you query traversals?
│   ├── YES → Graph (Neo4j)
│   └── NO ↓
│
├── Is your dominant pattern full-text search?
│   ├── YES → Search engine (Elasticsearch)
│   └── NO ↓
│
└── Default → SQL (PostgreSQL is a fantastic default)
```

When in doubt, **start with PostgreSQL**. It's the most general-purpose tool, the most popular, the easiest to hire for, and it has document, JSON, and full-text features good enough to delay specialization.

## SQL — the case for staying

The strengths of SQL that NoSQL has had trouble matching:

### 1. ACID transactions across multiple entities

```sql
START TRANSACTION;
INSERT INTO Orders ...;
UPDATE Inventory SET Stock = Stock - 1 WHERE ProductId = 42;
INSERT INTO OrderLines ...;
COMMIT;
```

All-or-nothing semantics across multiple tables. MongoDB added multi-document transactions in 4.0 but the design cost is higher.

### 2. Expressive ad-hoc queries

```sql
-- Find products bought by users who also bought product X
SELECT DISTINCT p.*
FROM   Products p
JOIN   OrderItems oi ON oi.ProductId = p.Id
JOIN   Orders o      ON o.Id        = oi.OrderId
WHERE  o.UserId IN (SELECT UserId FROM OrderItems WHERE ProductId = 'X');
```

Writing this in MongoDB requires a multi-stage aggregation that's harder to compose ad-hoc. SQL was *designed* for these queries.

### 3. Schema discipline

Schema as code, enforced at the DB layer, visible in every migration. Cost: schema changes require migrations. Benefit: data is always shaped exactly how you expect.

### 4. Tooling and ecosystem

50 years of tooling. Every BI tool reads SQL. Every framework has an ORM for SQL. Every engineer has worked with it.

## NoSQL — the case for switching

The reasons to choose a NoSQL store:

### 1. The data is genuinely document-shaped

Real example: a product catalog. Each product has different attributes (a TV has resolution; a couch has fabric type; a book has ISBN). In SQL you end up with either:

- A wide table with hundreds of mostly-NULL columns.
- A `Product` table joined to a `ProductAttributes` (key-value) table — performant but awkward.
- A JSON column — works in modern Postgres, but you've reinvented half of MongoDB.

MongoDB just stores each product as a different-shaped document. No schema gymnastics.

### 2. Horizontal scaling without surgery

Sharding a relational database is *possible* but invasive — you have to redesign your queries, manage cross-shard joins manually, sometimes give up ACID. MongoDB and Cassandra ship sharding as a first-class feature.

If you genuinely have write volumes that exceed what one machine can handle, NoSQL is much easier.

### 3. Schema evolution at app speed

In a fast-moving startup, the data model changes every week. With SQL, every change is a migration. With MongoDB, you add a new field to the documents you write and old documents simply don't have it. The application learns to handle both shapes.

This is **either** a great trade or a maintenance nightmare, depending on team discipline.

### 4. Specific workload fits

- **Caching** → Redis (in-memory, sub-ms latency).
- **Activity feeds / event logs** → Cassandra or Kafka.
- **Time series** → InfluxDB, TimescaleDB, ClickHouse.
- **Vector embeddings** → Pinecone, Weaviate, pgvector.
- **Graph traversals** → Neo4j.

For these, the right specialized tool beats general-purpose SQL by 10-100x. Don't force everything into Postgres if a dedicated store is dramatically better.

## Polyglot persistence — the realistic answer

Modern systems use multiple data stores, each for its strengths:

```
                          ┌─────────────────────────────────────┐
       Web traffic        │            Application              │
                          └──┬───────────┬──────────┬───────────┘
                             │           │          │
              ┌──────────────┴──┐      ┌─┴──┐    ┌──┴─────────────┐
              │  PostgreSQL     │      │ Redis  │  MongoDB       │
              │ (orders, users, │      │ (cache,│  (product       │
              │  payments)      │      │  sessions)│ catalog)      │
              └─────────────────┘      └────┘    └────────────────┘
                                                          │
                                          ┌───────────────┴───┐
                                          │   Elasticsearch    │
                                          │   (search index)   │
                                          └───────────────────┘
```

This is **polyglot persistence** (Martin Fowler's term). It's not a fad; it's the modern norm.

The cost: more operational complexity (multiple stores to monitor, back up, secure). And no native cross-store transactions — you handle cross-store consistency at the application level with **outbox patterns**, **sagas**, or **change-data-capture (CDC) pipelines**.

## A practical heuristic

Three subsystems, three different data stores:

1. **Business-of-record** (orders, payments, users, authn) → **SQL**.
   - You'll later thank yourself for ACID and schema discipline here.

2. **High-volume cache / session / rate limiter** → **Redis**.
   - Sub-ms reads, expiry, atomic counters.

3. **Search / analytics / variable-schema content** → **MongoDB or Elasticsearch**, as fits the access pattern.

For most companies, this triple covers ~90% of needs and is operationally manageable.

## The big mistakes

Common anti-patterns:

### "We started with MongoDB because relational is old-fashioned"

A team that doesn't actually need the document model picks MongoDB, then spends years building transactional patterns into the application that Postgres provides for free. Migration to Postgres becomes a multi-year project.

### "We added five new databases because each had a feature we needed"

A team that picks the perfect tool for every job ends up running 8 different stateful systems with no one fully understanding any of them. Reliability tanks.

### "We treated Postgres as a NoSQL store via JSONB"

It works! Postgres has fantastic JSON. But if every column is JSONB, you've sacrificed the schema discipline that was the whole point of choosing Postgres.

The right move: **start with as few stores as you can**, add specialization only when concrete bottlenecks justify it.

## Summary

| If you're starting a new system | Start with PostgreSQL. Add Redis when you need a cache. Add a document store *only* when the data is genuinely document-shaped or scale forces you. |
| If you're scaling an existing SQL system | Tune indexes, add read replicas, partition tables. Sharding NoSQL only if vertical + horizontal Postgres won't suffice. |
| If you're rebuilding | Map subsystems to data stores. Be honest about which subsystems genuinely benefit from non-relational. |

The lesson of the last 15 years: **NoSQL didn't replace SQL**. It carved out specific niches where the relational model was a bad fit, and SQL absorbed many NoSQL features (JSON, full-text, partitioning) in the meantime. Modern data architecture uses both deliberately.

Next: data modeling tradeoffs — how the choice of database shapes how you design your data.
