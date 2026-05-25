# 5.3 — Performance Tuning Essentials

> Performance work follows a discipline: **measure, hypothesize, change, measure again**. The same discipline applies to SQL and NoSQL, even though the specific levers differ. This chapter is a survival guide to the most common levers, in roughly the order you should reach for them.

## The order of operations

When a database is slow, work through these in order. Each is cheaper than the next.

1. **Find the actual slow query.** Don't guess.
2. **Look at the query plan.** Is it using an index?
3. **Add or fix indexes.** ~80% of perf problems live here.
4. **Rewrite the query.** Subquery → CTE, scan → seek, join order.
5. **Schema changes.** Denormalize a hot read, partition a hot table.
6. **Hardware / config.** More RAM, more IOPS, larger caches.
7. **Caching layer in front.** Redis, application-level memoization.
8. **Replication / read scaling.** Read replicas for read-heavy workloads.
9. **Sharding / horizontal scaling.** Only when 1-8 won't suffice.

The further down the list, the more expensive and disruptive. The fix is usually higher up than people expect.

## 1. Finding the slow query

### SQL — slow query log

Most DBMSs log queries that exceed a threshold:

```sql
-- MySQL
SET GLOBAL slow_query_log = 'ON';
SET GLOBAL long_query_time = 1;   -- log queries over 1 second
```

PostgreSQL has `auto_explain` and `pg_stat_statements`. SQL Server has Query Store. Use them.

Beyond the slow log, application-level instrumentation (APM, distributed tracing) tells you which queries are *aggregate* problems even if individually fast.

### MongoDB — slow ops + profiler

```js
db.setProfilingLevel(1, { slowms: 50 })   // log ops > 50ms
db.system.profile.find().sort({ ts: -1 }).limit(20)
```

Atlas's Performance Advisor and Real-time Monitoring make this a UI experience.

## 2. The query plan — what the DB will do

### SQL EXPLAIN

```sql
EXPLAIN SELECT * FROM Orders WHERE UserId = 42 ORDER BY CreatedAt DESC;
```

Output columns (MySQL):

| Column | Why it matters |
|---|---|
| `type` | Access method. `ALL` = full scan (bad). `range`/`ref`/`eq_ref`/`const` = index in use. |
| `key` | Which index is actually being used. `NULL` = none. |
| `rows` | Estimated rows examined. Compare to rows returned — large ratio = wasted work. |
| `Extra` | `Using filesort` = sorting without an index. `Using temporary` = materializing intermediate results. Both are red flags. |

`EXPLAIN ANALYZE` (Postgres, MySQL 8.0+) actually runs the query and shows real timings.

### MongoDB explain()

```js
db.orders.find({ userId: 42 }).sort({ createdAt: -1 }).explain("executionStats")
```

Look at `winningPlan.stage`:

- `IXSCAN` (index scan) — using an index.
- `COLLSCAN` (collection scan) — scanning every document.
- `SORT` stage — if it appears, MongoDB sorted in memory; consider adding the sort field to an index.

Also check `executionStats.totalDocsExamined` vs `nReturned`. A large ratio means the index isn't selective enough.

## 3. Indexes — the biggest lever

If a query is slow and the plan says "full scan", add an index.

### Rules of thumb

- **Index columns in WHERE, JOIN, and ORDER BY** — those are the operations that benefit.
- **Match column order to query patterns** — leftmost-prefix rule (covered in §3.15, §4.4).
- **Don't index every column** — each index has a write-time cost.
- **Cover queries when possible** — a "covering index" includes every column the query needs, so the DB never reads the actual table.

### Covering index example

```sql
-- Query
SELECT UserId, OrderDate FROM Orders WHERE UserId = 42 ORDER BY OrderDate DESC;

-- Without an index → full scan.
-- With INDEX(UserId, OrderDate) → index seek + already in sorted order.
-- This index "covers" the query — no table access needed.
```

### Bad signs to watch for

- `LIKE '%suffix'` — leading wildcard, can't use index.
- `WHERE LOWER(email) = ...` — function on indexed column kills index use. Use computed index instead.
- Implicit type conversion (`WHERE int_col = '5'`) — sometimes the DB can't use the index.
- Negation (`<>`, `NOT IN`) — often forces a scan.

### Identifying unused / duplicate indexes

```sql
-- MySQL
SELECT * FROM sys.schema_unused_indexes;

-- PostgreSQL
SELECT indexrelid::regclass AS index, relid::regclass AS table, idx_scan
FROM pg_stat_user_indexes
WHERE idx_scan = 0;
```

Drop unused indexes — they cost write time and disk space for no benefit.

## 4. Query rewriting

Sometimes the query itself is the problem. Common rewrites:

### Replace correlated subquery with join

```sql
-- Slow — correlated subquery runs once per outer row
SELECT * FROM Actors a
WHERE NetWorth > (SELECT AVG(NetWorth) FROM Actors WHERE Gender = a.Gender);

-- Faster — compute once, join
WITH GenderAvg AS (
  SELECT Gender, AVG(NetWorth) AS Avg FROM Actors GROUP BY Gender
)
SELECT a.* FROM Actors a JOIN GenderAvg g ON a.Gender = g.Gender
WHERE  a.NetWorth > g.Avg;
```

### Use EXISTS instead of IN (with NULL-bearing subquery)

```sql
-- Risky — if subquery returns NULL, NOT IN returns no rows
WHERE userId NOT IN (SELECT userId FROM banned);

-- Safer
WHERE NOT EXISTS (SELECT 1 FROM banned b WHERE b.userId = users.id);
```

### Replace pagination OFFSET with keyset

```sql
-- Slow on deep pages — DB scans + discards
SELECT * FROM Orders ORDER BY Id LIMIT 20 OFFSET 100000;

-- Fast — keyset (cursor) pagination
SELECT * FROM Orders WHERE Id > :last_seen_id ORDER BY Id LIMIT 20;
```

### MongoDB — push filters earlier

```js
// Slow — $sort on full collection, then $match
db.users.aggregate([
  { $sort: { createdAt: -1 } },
  { $match: { active: true } }
])

// Fast — filter first
db.users.aggregate([
  { $match: { active: true } },
  { $sort: { createdAt: -1 } }
])
```

`$match` before `$sort` and `$group` is almost always faster.

## 5. Schema changes

When indexing and query rewriting hit their limits:

### Denormalize a hot read path

If the same join happens millions of times, store the result.

```sql
-- Add author_name to Posts so we don't always join Users
ALTER TABLE Posts ADD COLUMN AuthorName VARCHAR(100);
UPDATE Posts SET AuthorName = (SELECT Name FROM Users WHERE Id = Posts.UserId);
-- Add a trigger or app logic to keep it in sync
```

Tradeoff: read goes from 2 tables to 1. Updates of `Users.Name` now have to also update `Posts.AuthorName`. Worth it if reads vastly outnumber writes.

### Partitioning

Split a huge table into smaller physical partitions, usually by date:

```sql
CREATE TABLE Orders (
  ...
) PARTITION BY RANGE (YEAR(CreatedAt)) (
  PARTITION p_2023 VALUES LESS THAN (2024),
  PARTITION p_2024 VALUES LESS THAN (2025),
  PARTITION p_current VALUES LESS THAN MAXVALUE
);
```

Queries that filter on the partition key (date) only scan the relevant partition. Old data can be dropped by dropping a partition.

### Materialized views (Postgres) / scheduled aggregations

For expensive aggregations that are queried often but updated rarely, pre-compute:

```sql
CREATE MATERIALIZED VIEW DailySales AS
SELECT DATE(CreatedAt) AS Day, SUM(Amount) AS Total
FROM Orders
GROUP BY DATE(CreatedAt);

REFRESH MATERIALIZED VIEW DailySales;
```

## 6. Hardware and configuration

Sometimes the issue is genuinely resources:

- **More RAM** → larger cache hit rates. The single most impactful upgrade.
- **Faster disks** → NVMe SSDs over SATA. Order-of-magnitude difference for write-heavy workloads.
- **More cores** → helps with parallel queries (Postgres, columnar engines).
- **Tune cache sizes** — InnoDB buffer pool (MySQL), shared_buffers (Postgres), wiredTigerCacheSize (MongoDB).

A surprisingly common production issue: the default `innodb_buffer_pool_size` of 128MB on a server with 64GB of RAM. Set it to ~70% of available memory.

## 7. Caching

If reads are bottlenecked, put a cache in front:

- **Application-level cache** (in-process) — fastest, but per-instance.
- **Redis / Memcached** — shared cache across application instances.
- **CDN** — for read-heavy, slow-changing data exposed via HTTP.

The cost: cache invalidation. Pick a strategy:
- TTL — easiest, accept some staleness.
- Cache-aside — application invalidates explicitly on write.
- Write-through — write to cache + DB synchronously.
- Read-through — cache fetches from DB on miss.

## 8. Read replicas

For read-heavy workloads, route some reads to replicas:

- **MySQL** — primary-replica replication, route reads to replicas.
- **PostgreSQL** — streaming replication, read replicas.
- **MongoDB** — read from secondaries (with awareness of replication lag).

Implications:
- Replicas can be slightly stale (replication lag — usually milliseconds).
- Don't use replicas for "read your own writes."

## 9. Sharding

The last resort. Discussed for MongoDB in §4.3.

For SQL: sharding usually means manual application-level partitioning by some key (user_id, tenant_id). It's surgical work. Most teams should exhaust 1-8 first.

## The discipline

Performance work is not "make it faster." It's:

1. **Define what fast enough means.** "P95 latency under 100ms" is measurable. "Make it faster" isn't.
2. **Measure.** Don't optimize before you have data.
3. **Identify the actual bottleneck.** Is it the database, the network, the application code?
4. **Form a hypothesis.** "If I add this index, the slow query should drop from 800ms to 5ms."
5. **Make one change.** Then measure.
6. **Repeat.**

The mistake to avoid: making three changes at once, observing a 10x speedup, and not knowing which change did it. Always one variable at a time.

Next: migrations and schema evolution — how to change the database safely.
