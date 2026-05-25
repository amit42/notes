# 3.14 — Transactions, ACID, and Isolation Levels

> A **transaction** is a unit of work that either fully succeeds or fully fails. The four properties — **A**tomicity, **C**onsistency, **I**solation, **D**urability — are what make a relational database safe for things that genuinely matter (money, inventory, identity). The **isolation level** is the dial you turn to trade safety for throughput.

## Why transactions exist — the canonical example

Transferring $100 from Alice to Bob:

```sql
UPDATE Accounts SET Balance = Balance - 100 WHERE Holder = 'Alice';
UPDATE Accounts SET Balance = Balance + 100 WHERE Holder = 'Bob';
```

If the second statement fails (power loss, network glitch, app crash), Alice has lost $100 and Bob has gained nothing. The money has *vanished*.

The fix:

```sql
START TRANSACTION;
UPDATE Accounts SET Balance = Balance - 100 WHERE Holder = 'Alice';
UPDATE Accounts SET Balance = Balance + 100 WHERE Holder = 'Bob';
COMMIT;
```

Now if anything between START TRANSACTION and COMMIT fails, the DBMS rolls back. Neither change happened. Either both succeed or both are erased.

## ACID — the four properties

### A — Atomicity

A transaction is **all or nothing**. Either every statement commits or none of them do. There's no halfway state.

If statement 3 of 5 errors, statements 1 and 2 are rolled back. The database returns to exactly the state before START TRANSACTION.

### C — Consistency

Every transaction takes the database from one **valid** state to another. Constraints (PK, FK, CHECK) are respected; any transaction that would violate one is rolled back entirely.

Note: "consistency" here is about *constraint enforcement*, not the distributed-systems definition (CAP theorem). They're different uses of the same word.

### I — Isolation

Concurrent transactions don't see each other's intermediate state. From transaction A's perspective, it has the database to itself.

Reality is more nuanced — isolation comes in levels (below), and *strict* isolation hurts throughput. The trade-off is the heart of database concurrency.

### D — Durability

Once a transaction COMMITs, it survives crashes, power loss, etc. The DBMS guarantees the change is persisted to non-volatile storage before reporting success.

Mechanically: write-ahead logs (WAL), fsync, replication. The cost: every commit incurs a disk write — which is why high-throughput systems batch commits or trade durability for speed.

## Transaction commands

```sql
START TRANSACTION;            -- or BEGIN
-- ... statements ...
COMMIT;                       -- persist changes
-- or
ROLLBACK;                     -- discard changes
```

### Auto-commit

By default in MySQL, each statement is its own transaction (auto-commit mode). `START TRANSACTION` temporarily disables this until COMMIT or ROLLBACK.

```sql
SET autocommit = 0;          -- turn off auto-commit for the session
-- now every statement is part of an implicit transaction
-- you must COMMIT explicitly
```

### Savepoints — partial rollbacks

```sql
START TRANSACTION;
INSERT INTO A ...;

SAVEPOINT before_update;
UPDATE B ...;
-- something goes wrong:
ROLLBACK TO SAVEPOINT before_update;     -- undo just the UPDATE B
-- A's INSERT still stands

COMMIT;
```

Useful for long transactions with multiple stages — you can recover from a partial failure without losing earlier work.

## Read phenomena and isolation levels

When multiple transactions run concurrently, they can interfere in three classic ways:

| Phenomenon | Description |
|---|---|
| **Dirty read** | T1 reads a row T2 modified but hasn't committed yet. T2 then rolls back — T1 saw data that "never existed." |
| **Non-repeatable read** | T1 reads a row, T2 modifies and commits it, T1 reads the same row again and sees different values. |
| **Phantom read** | T1 runs a query, T2 inserts a new row matching that query, T1 reruns and sees the new row. |

The SQL standard defines four isolation levels, each blocking more phenomena:

| Level | Dirty | Non-repeatable | Phantom |
|---|---|---|---|
| **READ UNCOMMITTED** | possible | possible | possible |
| **READ COMMITTED** | prevented | possible | possible |
| **REPEATABLE READ** | prevented | prevented | possible (mostly) |
| **SERIALIZABLE** | prevented | prevented | prevented |

```sql
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
START TRANSACTION;
-- ...
COMMIT;
```

### Defaults

| DBMS | Default |
|---|---|
| **MySQL (InnoDB)** | REPEATABLE READ |
| **PostgreSQL** | READ COMMITTED |
| **SQL Server** | READ COMMITTED |
| **Oracle** | READ COMMITTED |

InnoDB's REPEATABLE READ also prevents most phantom reads via gap-locking — stricter than the standard requires.

### Choosing a level

| Need | Level |
|---|---|
| Default — most apps | READ COMMITTED |
| Reading the same row(s) several times in the transaction and needing consistent values | REPEATABLE READ |
| Hard correctness — financial settlements, inventory deductions | SERIALIZABLE (with retry logic) |
| Reporting / analytics — OK with slight inconsistency for speed | READ UNCOMMITTED (rare) |

Higher levels = more locking = more contention = worse throughput.

## Locking

Behind the scenes, the DBMS uses **locks** to enforce isolation:

- **Shared (S) lock** — taken on read. Other transactions can also S-lock the same row.
- **Exclusive (X) lock** — taken on write. Blocks everyone else.

InnoDB does **row-level locking** by default — fine-grained, allows high concurrency. Other engines (MyISAM) use table-level locks — much worse for concurrent writes.

### Explicit locking

```sql
SELECT * FROM Accounts WHERE Holder = 'Alice' FOR UPDATE;
-- row is X-locked until COMMIT
```

Useful when you're going to update the row based on what you just read, and you want to prevent other transactions from reading it in the meantime.

`FOR SHARE` takes an S-lock — others can read but not write.

### Deadlocks

If T1 holds row A and waits for row B, while T2 holds B and waits for A — both wait forever. The DBMS detects this and kills one (the victim) with an error. **Your application code should handle this by retrying**:

```python
for attempt in range(3):
    try:
        run_transaction()
        break
    except DeadlockError:
        continue
```

Reducing deadlock frequency:
- Always lock rows in a consistent order across all transactions.
- Keep transactions short.
- Use row-level locking (which InnoDB does by default).

## EXPLAIN — see what the DBMS will do

```sql
EXPLAIN SELECT FirstName FROM Actors WHERE NetWorthInMillions > 100;
```

Output: a row per "step" of the execution plan, showing:

| Column | Meaning |
|---|---|
| `type` | Access method — `ALL` (full scan), `range`, `ref`, `eq_ref`, `const` (best to worst, roughly bottom-to-top). |
| `key` | Which index is being used. |
| `rows` | Estimated rows examined. |
| `Extra` | Other notes — `Using where`, `Using filesort`, `Using temporary` (last two often signal trouble). |

```sql
mysql> EXPLAIN SELECT * FROM Actors WHERE Gender = 'Female';
+----+-------------+--------+------+-------+------+----------+-------------+
| id | select_type | table  | type | key   | rows | filtered | Extra       |
+----+-------------+--------+------+-------+------+----------+-------------+
|  1 | SIMPLE      | Actors | ALL  | NULL  |   21 |    20.00 | Using where |
+----+-------------+--------+------+-------+------+----------+-------------+
```

This says: full table scan (`type=ALL`), no index used (`key=NULL`), 21 rows examined. Fine for 21 rows; bad if Actors had 21 million.

After adding an index on Gender:

```sql
CREATE INDEX idx_gender ON Actors(Gender);

EXPLAIN SELECT * FROM Actors WHERE Gender = 'Female';
+----+-------------+--------+------+------------+------+----------+-------+
| id | select_type | table  | type | key        | rows | filtered | Extra |
+----+-------------+--------+------+------------+------+----------+-------+
|  1 | SIMPLE      | Actors | ref  | idx_gender |   11 |   100.00 | Using where |
+----+-------------+--------+------+------------+------+----------+-------+
```

`type=ref` and `rows=11` — much better.

`EXPLAIN ANALYZE` (or `EXPLAIN FORMAT=JSON`) gives even more detail. Reach for these whenever a query is slow.

## A complete pattern

```sql
START TRANSACTION;

-- Check current state
SELECT Balance INTO @balance FROM Accounts WHERE Holder = 'Alice' FOR UPDATE;
IF @balance < 100 THEN
  ROLLBACK;
  SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Insufficient funds';
END IF;

-- Make the change
UPDATE Accounts SET Balance = Balance - 100 WHERE Holder = 'Alice';
UPDATE Accounts SET Balance = Balance + 100 WHERE Holder = 'Bob';

-- Log it
INSERT INTO Transfers (FromHolder, ToHolder, Amount) VALUES ('Alice', 'Bob', 100);

COMMIT;
```

The `FOR UPDATE` locks Alice's row so no one else can read-and-decide-to-withdraw the same balance simultaneously. Either all four statements commit or none do. Even under load, the invariant `total money is conserved` holds.

That's what transactions buy you. It's why relational databases haven't died.

Next: indexes — the single biggest performance lever in SQL.
