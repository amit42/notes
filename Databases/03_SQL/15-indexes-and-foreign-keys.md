# 3.15 — Indexes and Foreign Keys

> **Indexes** are the single biggest performance lever in SQL. They turn full-table scans into log-time lookups. **Foreign keys** are how the database enforces referential integrity across tables. Both are declared with DDL; both have real costs you should understand.

## Why indexes matter

Without an index, finding all actors with `Gender = 'Female'` means scanning every row — O(n). On a million rows that's a long read.

An index is a separate data structure (typically a **B-tree**) that maps `Gender` values to the row locations. Lookup is O(log n). The query is much faster — *if* the index exists.

Trade-off: indexes take **storage** and slow down **writes** (every INSERT/UPDATE/DELETE must update the indexes too).

Rule of thumb: **index columns you filter or join on; don't index columns you only project.**

## Creating an index

```sql
-- Single-column index
CREATE INDEX idx_gender ON Actors(Gender);

-- Or inline at table creation
CREATE TABLE Actors (
  ...
  INDEX idx_gender (Gender)
);
```

### Multi-column (composite) index

```sql
CREATE INDEX idx_gender_worth ON Actors(Gender, NetWorthInMillions);
```

This index supports queries that filter on:

- `Gender` alone — ✓
- `Gender AND NetWorthInMillions` — ✓
- `NetWorthInMillions` alone — ✗ (the index is sorted by Gender first; you can't skip the prefix)

This is the **leftmost-prefix rule**: a multi-column index can be used for any query whose `WHERE` matches a left prefix of the index columns.

Plan composite indexes carefully. Order matters.

### UNIQUE indexes

```sql
CREATE UNIQUE INDEX idx_email ON Users(Email);
```

Same data structure as an ordinary index, plus a uniqueness constraint enforced at write time. PRIMARY KEY is implicitly a unique index.

### FULLTEXT indexes

For free-text search across long text columns:

```sql
CREATE FULLTEXT INDEX idx_bio ON Actors(Biography);

SELECT * FROM Actors
WHERE MATCH(Biography) AGAINST('comedian' IN NATURAL LANGUAGE MODE);
```

Much faster than `LIKE '%comedian%'` for full-text patterns. Limited compared to dedicated search engines (Elasticsearch), but adequate for simpler needs.

## When indexes help

| Pattern | Index helps? |
|---|---|
| `WHERE col = value` | ✅ Yes |
| `WHERE col IN (v1, v2, ...)` | ✅ Yes |
| `WHERE col BETWEEN a AND b` | ✅ Yes |
| `WHERE col > value` | ✅ Yes |
| `WHERE col LIKE 'prefix%'` | ✅ Yes (leading wildcard would kill it) |
| `WHERE col LIKE '%suffix'` | ❌ No |
| `WHERE col LIKE '%middle%'` | ❌ No |
| `WHERE UPPER(col) = ...` | ❌ No (function on the column kills index use; create a functional index for this) |
| `ORDER BY col` | ✅ Yes — index can return rows pre-sorted |
| `GROUP BY col` | ✅ Yes — same reason |
| `JOIN ... ON a.x = b.y` | ✅ Yes (index on the join column) |

The function-on-column problem is a common gotcha:

```sql
-- ❌ Index on Email cannot be used
WHERE LOWER(Email) = 'alice@example.com';

-- ✅ Store lowercased or create a functional index
WHERE Email = 'alice@example.com';
```

## When indexes hurt

- **Write-heavy tables**: every INSERT updates every index. Tables with 10+ indexes can have slow writes.
- **Low cardinality**: an index on `Gender` (3 distinct values) helps less than an index on `Email` (millions of values).
- **Small tables**: a full scan of 100 rows is faster than walking an index.
- **Storage**: indexes can eat 20–50% of total database size.

## Inspecting indexes

```sql
SHOW INDEX FROM Actors;
-- shows index name, columns, cardinality, etc.

EXPLAIN SELECT FirstName FROM Actors WHERE Gender = 'Female';
-- 'key' column shows which index is used (if any)
```

If `EXPLAIN` says `type: ALL` and `key: NULL`, the query is doing a full scan. Either add an index, rewrite the query, or accept the scan.

## Dropping indexes

```sql
DROP INDEX idx_gender ON Actors;

-- or as part of ALTER TABLE
ALTER TABLE Actors DROP INDEX idx_gender;
```

If you've over-indexed (lots of unused indexes), each one is a write-time cost. Audit with the DBMS's "unused indexes" report (or query `information_schema`).

---

## Foreign keys

A foreign key declares: *this column references another table's primary key*. The DBMS enforces it.

```sql
CREATE TABLE Movies (
  Id      INT PRIMARY KEY,
  ActorId INT,
  Title   VARCHAR(200),
  FOREIGN KEY (ActorId) REFERENCES Actors(Id)
);
```

Now you cannot INSERT into Movies with an `ActorId` that doesn't exist in `Actors`. You cannot DELETE an Actor with rows in Movies (unless you specify cascade behaviour).

### Cascade behaviour

```sql
FOREIGN KEY (ActorId) REFERENCES Actors(Id)
  ON DELETE CASCADE      -- delete movies when actor is deleted
  ON UPDATE CASCADE      -- update FK if PK changes
```

Options:

| Option | On parent delete/update |
|---|---|
| `RESTRICT` (default) | Block the operation if any child rows exist. |
| `CASCADE` | Apply the same delete/update to child rows. |
| `SET NULL` | Set the FK to NULL in child rows. |
| `NO ACTION` | Same as RESTRICT in MySQL. |

Choose based on semantics:

- Line items of an order → CASCADE (line items can't exist without the order).
- Posts authored by a user → SET NULL (preserve posts when user is deleted, just disconnect).
- Orders by a customer → RESTRICT (never silently drop orders).

### Adding / dropping FKs after the fact

```sql
ALTER TABLE Movies
  ADD CONSTRAINT fk_actor
  FOREIGN KEY (ActorId) REFERENCES Actors(Id) ON DELETE RESTRICT;

ALTER TABLE Movies DROP FOREIGN KEY fk_actor;
```

Naming the constraint makes it easy to drop / alter later. Unnamed FKs get auto-generated names that are awkward to reference.

### Foreign keys and indexes

When you declare a foreign key in MySQL (InnoDB), it **automatically creates an index** on the FK column. That's important: a foreign key check is essentially a join, and joins need indexes to be fast.

You don't need to manually create an index for the FK column. But you *should* think about whether you need additional indexes for query patterns.

### Foreign keys at scale — the controversial topic

Some high-scale teams (especially in microservices architectures) **don't use foreign keys** because:

- They prevent simple horizontal sharding (the parent and child must be co-located).
- They lock more rows on write — contention.
- Migrations require careful sequencing.

Instead they enforce referential integrity in application code, accepting that the DB might briefly hold orphaned rows.

This is a valid trade-off for genuinely large scale. **For most applications, just use foreign keys** — the safety they provide outweighs the cost.

## A complete schema with indexes and FKs

```sql
CREATE TABLE Users (
  Id        BIGINT       NOT NULL AUTO_INCREMENT,
  Email     VARCHAR(255) NOT NULL,
  Name      VARCHAR(100) NOT NULL,
  CreatedAt TIMESTAMP    DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (Id),
  UNIQUE INDEX idx_email (Email)
);

CREATE TABLE Orders (
  Id         BIGINT          NOT NULL AUTO_INCREMENT,
  UserId     BIGINT          NOT NULL,
  Amount     DECIMAL(10, 2)  NOT NULL,
  Status     ENUM('pending','paid','shipped','delivered','cancelled')
                              NOT NULL DEFAULT 'pending',
  CreatedAt  TIMESTAMP        DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (Id),
  CONSTRAINT fk_orders_user FOREIGN KEY (UserId) REFERENCES Users(Id)
    ON DELETE RESTRICT,
  INDEX idx_user_created    (UserId, CreatedAt),   -- common access pattern
  INDEX idx_status_created  (Status, CreatedAt)     -- another access pattern
);
```

The indexes are chosen for the actual query patterns the application will run:
- `WHERE UserId = ? ORDER BY CreatedAt` → `idx_user_created`.
- `WHERE Status = 'pending' ORDER BY CreatedAt` → `idx_status_created`.

That's the discipline: **let the queries dictate the indexes**, not the other way around.

## The big picture — chapter 3 in 30 seconds

We've covered:

- **DDL** — CREATE / ALTER / DROP for databases, tables, indexes, views, FKs.
- **DML** — INSERT, UPDATE, DELETE with WHERE.
- **Query** — SELECT with WHERE, joins, subqueries, CTEs, aggregates, ordering.
- **Views** — saved SELECTs that look like tables.
- **Procedures, functions, triggers** — code stored in the database.
- **Transactions** — atomic units of work, ACID, isolation levels.
- **Indexes & FKs** — the schema-level performance and integrity tools.

That's most of practical SQL. Next chapter shifts gears entirely — to MongoDB and the document model.
