# 5.4 — Migrations and Schema Evolution

> Schemas change. Code ships every day; data lives for years. **Migrations** are how you change the schema safely while the application is running, without losing data, without downtime, and without breaking the running version of the code.

## What a migration is

A migration is a **versioned, reproducible change** to the database schema (and sometimes the data). The canonical pattern:

- Each migration has a unique ID (timestamp or sequence number).
- Each migration is a script (SQL, JS, or DSL) that applies the change.
- A `migrations` table in the DB tracks which migrations have been applied.
- Running migrations applies any unapplied ones in order.

Tools that implement this pattern:

| Language | Tool |
|---|---|
| Any | Flyway, Liquibase, Sqitch |
| Node.js | Knex, TypeORM, Prisma Migrate |
| Python | Alembic (SQLAlchemy), Django Migrations |
| Ruby | Rails ActiveRecord migrations |
| Go | golang-migrate, atlas |
| MongoDB | mongoose-migrate, custom scripts |

Pick one and use it consistently. The biggest mistake is *not having* a migration tool — running ad-hoc `ALTER TABLE` statements in production by hand inevitably leads to drift between environments.

## A migration in practice

A migration file might look like (Flyway-style):

```sql
-- V20260524_001__add_email_to_users.sql
ALTER TABLE Users ADD COLUMN Email VARCHAR(255);
CREATE INDEX idx_users_email ON Users(Email);
```

Run `flyway migrate` and Flyway applies any new migrations to the database, records them in the migrations table.

For MongoDB (no DDL, just code):

```js
// migrations/20260524_001_add_email_to_users.js
module.exports.up = async (db) => {
  await db.collection('users').updateMany({ email: { $exists: false } }, { $set: { email: '' } });
  await db.collection('users').createIndex({ email: 1 });
};
```

## The four laws of safe migrations

These apply equally to SQL and NoSQL:

### 1. Migrations must be backward compatible during deploy

You can't atomically deploy code and schema together. There's always a window where:

- New schema + old code is running.
- New schema + new code is running.
- (Briefly during rollback) Old schema + new code is running.

Every migration must work with *both* the old and new versions of the code.

### 2. Migrations must be reversible (or recoverable)

For every `UP` migration, you should know how to recover if it goes wrong:

- **Reversible** — a `DOWN` migration that exactly inverts the `UP`.
- **Forward-only with backup** — accept that you can't undo, but you have a recent backup to restore from.

In practice, complex migrations rarely have a true `DOWN` (you can't easily un-mangle data). Forward-only + backups is the realistic pattern for production.

### 3. Migrations should be small

A migration that does 17 things is hard to review, hard to test, and catastrophic when it fails halfway. Each migration should do **one logical thing**.

### 4. Migrations should be tested before production

Run them against:
- Local dev environment.
- Staging with production-shaped data (sanitized).
- A clone of production if the migration touches lots of rows.

The number of "this took 5 minutes in staging and 8 hours in production" stories is endless.

## Expand-contract — the safe rename pattern

Renaming a column looks innocent. It is not.

Naive:

```sql
ALTER TABLE Users RENAME COLUMN UserName TO Name;
```

If you ship this and *then* the code change, every request to the old code crashes during the window where the new schema is live and the old code is still serving.

The safe pattern is **expand-contract** (sometimes called parallel-change):

```sql
Step 1 (Expand):
  ALTER TABLE Users ADD COLUMN Name VARCHAR(100);
  UPDATE Users SET Name = UserName;
  -- Both columns now exist with the same data.

Step 2 (Migrate writes):
  Deploy code that writes to BOTH UserName and Name on update.
  -- New writes go to both; old data stays in sync.

Step 3 (Migrate reads):
  Deploy code that reads ONLY from Name.
  -- Old code still works because UserName still exists.

Step 4 (Contract):
  ALTER TABLE Users DROP COLUMN UserName;
  -- Now safe — no code reads or writes UserName.
```

Four steps spanning multiple deploys. Tedious. The alternative is downtime.

The same pattern applies to:
- Column type changes (add new column, migrate, switch reads, drop old).
- Table renames (create new table, dual-write, switch reads, drop old).
- Splitting one column into two.

## Adding a column — the small case

The safest version of adding a column:

```sql
ALTER TABLE Users ADD COLUMN Email VARCHAR(255) NULL;
```

`NULL` (i.e., NOT NULL not enforced) means existing rows don't need a value yet. Add `DEFAULT` if you want a fallback. **Avoid `NOT NULL` without a `DEFAULT` on a populated table** — it forces rewriting every row.

After backfilling the data, *then* you can add the constraint:

```sql
-- Backfill
UPDATE Users SET Email = 'unknown@example.com' WHERE Email IS NULL;

-- Now make it NOT NULL
ALTER TABLE Users MODIFY COLUMN Email VARCHAR(255) NOT NULL;
```

This is two migrations, often shipped in two deploys.

## Long-running migrations — chunking

A migration like `UPDATE Users SET ... WHERE ...` on a 100M-row table can lock the table for hours. Solutions:

### Chunk the update

```sql
DELIMITER //

CREATE PROCEDURE BatchUpdate()
BEGIN
  REPEAT
    UPDATE Users SET Field = 'X' WHERE Field IS NULL LIMIT 10000;
  UNTIL ROW_COUNT() = 0 END REPEAT;
END //
```

Each chunk is a small transaction. The table stays mostly available.

### Use online schema change tools

For large schema changes that would lock tables for hours, dedicated tools shadow the change:

- **gh-ost** (GitHub) — adds columns, indexes, etc. by building a shadow table and incrementally syncing.
- **pt-online-schema-change** (Percona Toolkit) — similar idea.

These tools work for MySQL. PostgreSQL has fewer "online" constraints natively (many DDL is online by default).

## Schema versioning in document stores

MongoDB doesn't have ALTER TABLE — schema lives in your documents.

### Approach 1: lazy migration

Each document has a `schemaVersion` field. When the application reads a document, if the version is old, it transforms it in memory (and optionally writes back).

```js
function readUser(doc) {
  if (doc.schemaVersion === 1) {
    doc = migrateUserV1ToV2(doc);
  }
  return doc;
}
```

Pros: no big-bang migration; old documents migrate as they're accessed.
Cons: code carries every migration forever. Old documents never accessed never migrate.

### Approach 2: bulk migration script

Run a one-time migration script:

```js
db.users.find({ schemaVersion: { $lt: 2 } }).forEach(doc => {
  // transform doc
  db.users.replaceOne({ _id: doc._id }, { ...transformed, schemaVersion: 2 });
});
```

Pros: one well-defined state once it completes.
Cons: needs careful chunking on large collections; affects production performance.

Most teams use both — lazy for fields, bulk for big shape changes.

## Migrating across data stores

The hardest case: moving from one store to another (Postgres → MongoDB, or vice versa).

The canonical pattern is **dual writes + backfill + cutover**:

```
1. Dual-write phase:
   App writes to both old and new stores.
   Reads still come from old store.

2. Backfill phase:
   Migrate existing data from old to new.
   Validate equivalence.

3. Cutover:
   Switch reads to new store.
   Keep writing to both for a while as safety net.

4. Sunset:
   Stop writing to old store.
   Decommission old store.
```

This is months of work, not days. Plan accordingly.

## A few honest cautions

- **Never run migrations in production without a backup of the affected tables.** Even a "trivial" migration can have unexpected side effects on a real production load.
- **Time the migration in staging first** with production-shaped data. If it took 20 minutes in staging, it might take 4 hours in production due to load.
- **Avoid long-running locking DDL during peak traffic.** Schedule it for low-traffic windows.
- **Always read the migration plan in code review.** "Add column NOT NULL DEFAULT X to a 10M-row table" might mean a multi-hour table rewrite that locks writes.

## Summary

Database migrations are the unglamorous middle of every successful product. The discipline is small:

- One tool to run them.
- One migration per logical change.
- Backward-compatible always.
- Tested in staging.
- Reversible (or recoverable) by design.
- Chunked when large.

Get this right, and schema evolution becomes a non-event. Get it wrong, and you'll spend an evening explaining to your team why no one can place an order.

That concludes the database book. Up next: the master index — a tour of the entire collection plus a quick-reference cheat sheet.
