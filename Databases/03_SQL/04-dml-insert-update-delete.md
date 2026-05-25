# 3.4 — DML: INSERT, UPDATE, DELETE

> Data Manipulation Language — the three verbs for changing data: **INSERT** adds rows, **UPDATE** changes existing rows, **DELETE** removes them. Each respects the constraints we covered in §3.3, so the DBMS will reject writes that would violate integrity.

## INSERT — add rows

Three forms, in increasing specificity:

### Form 1 — values for every column, in declared order

```sql
INSERT INTO Actors VALUES
  (1, 'Jennifer', 'Aniston', '1969-02-11', 'Female', 'Single', 320);
```

You must provide a value for every column. Brittle — if the schema changes, this breaks.

### Form 2 — values for specific columns (preferred)

```sql
INSERT INTO Actors (FirstName, SecondName, DoB, Gender, MaritalStatus, NetWorthInMillions)
VALUES ('Tom', 'Hanks', '1956-07-09', 'Male', 'Married', 350);
```

Robust to schema changes. Other columns get their DEFAULT (or `NULL`).

### Form 3 — multi-row insert

```sql
INSERT INTO Actors (FirstName, SecondName, DoB, Gender, MaritalStatus, NetWorthInMillions)
VALUES
  ('Jennifer', 'Aniston', '1969-02-11', 'Female', 'Single',  320),
  ('Tom',      'Hanks',   '1956-07-09', 'Male',   'Married', 350),
  ('Robert',   'Downey',  '1965-04-04', 'Male',   'Married', 300);
```

Much faster than three separate `INSERT` statements — fewer round-trips, often a single transaction.

### INSERT … SELECT — copy from another query

```sql
INSERT INTO ActorArchive (FirstName, SecondName, DoB)
SELECT FirstName, SecondName, DoB
FROM   Actors
WHERE  DoB < '1960-01-01';
```

Hugely useful for backfills, migrations, and partitioning operations.

### REPLACE — INSERT-or-overwrite

```sql
REPLACE INTO Actors (Id, FirstName, SecondName)
VALUES (1, 'Updated', 'Aniston');
```

If a row with the same primary key (or unique constraint) exists → delete it and insert the new one. If not → insert as new.

Differences from `INSERT`:

| | INSERT | REPLACE |
|---|---|---|
| PK collision | Errors out | Deletes the old row + inserts new |
| Triggers fired | INSERT only | DELETE + INSERT both fire |
| FK behavior | Standard | Cascades on the implicit DELETE |

> Use carefully. Often `INSERT ... ON DUPLICATE KEY UPDATE` is what you actually want — it updates in place without deleting:
>
> ```sql
> INSERT INTO Actors (Id, FirstName) VALUES (1, 'X')
> ON DUPLICATE KEY UPDATE FirstName = 'X';
> ```

## UPDATE — change existing rows

```sql
UPDATE Actors
SET    NetWorthInMillions = 400
WHERE  FirstName = 'Tom' AND SecondName = 'Hanks';
```

Two parts:
- `SET col = value` — what to change.
- `WHERE condition` — which rows to change.

### ⚠️ WHERE is not optional

```sql
UPDATE Actors SET NetWorthInMillions = 100;
```

This updates **every row in the table**. No undo. This is the #1 SQL mistake in production.

Mitigations:

- Always run a `SELECT` first with the same `WHERE`:
  ```sql
  SELECT * FROM Actors WHERE FirstName = 'Tom';
  ```
  Verify the row count looks right, *then* convert to `UPDATE`.
- Wrap in a transaction:
  ```sql
  START TRANSACTION;
  UPDATE Actors SET NetWorthInMillions = 100 WHERE Id = 1;
  -- check
  ROLLBACK;  -- or COMMIT
  ```
- Enable safe-update mode in your client (MySQL Workbench has this on by default — rejects UPDATEs without a key-based WHERE).

### Update multiple columns

```sql
UPDATE Actors
SET    NetWorthInMillions = NetWorthInMillions * 1.1,
       MaritalStatus      = 'Married'
WHERE  Id = 1;
```

### Update using values from other rows

```sql
UPDATE Actors a
JOIN   ActorAdjustments aa ON a.Id = aa.ActorId
SET    a.NetWorthInMillions = a.NetWorthInMillions + aa.Adjustment;
```

## DELETE — remove rows

```sql
DELETE FROM Actors
WHERE  Id = 5;
```

Same `WHERE` discipline as UPDATE — **always** include a WHERE unless you genuinely want to empty the table.

### TRUNCATE vs DELETE FROM (no WHERE)

| | DELETE FROM table | TRUNCATE table |
|---|---|---|
| Removes rows | ✅ | ✅ |
| Resets AUTO_INCREMENT | ❌ | ✅ |
| Transactional | ✅ (can ROLLBACK) | ⚠️ Usually not |
| Triggers fire | ✅ | ❌ |
| Speed | Slow on big tables | Fast (drops + recreates) |

### Multi-table DELETE

```sql
DELETE Actors, Movies
FROM   Actors
JOIN   Movies ON Actors.Id = Movies.ActorId
WHERE  Actors.Active = 0;
```

Deletes from both tables in one statement. Useful for cascading cleanup when you don't have a CASCADE foreign key.

## What can fail (and how)

DML respects all the constraints we set in §3.3. Each kind of write can fail differently:

| Constraint violated | Operation | Error |
|---|---|---|
| Domain (wrong type) | INSERT/UPDATE | `Incorrect value for column X` |
| Key (duplicate PK) | INSERT/UPDATE | `Duplicate entry 'X' for key 'PRIMARY'` |
| Entity (NULL in PK) | INSERT | `Column 'X' cannot be null` |
| Referential (missing FK target) | INSERT/UPDATE | `Cannot add or update child row: foreign key constraint fails` |
| Referential (deleting parent w/ children, RESTRICT) | DELETE | `Cannot delete parent row: foreign key constraint fails` |
| CHECK | INSERT/UPDATE | `Check constraint X is violated` |

When you get a constraint violation, the *entire statement* fails — no partial inserts.

## The big picture — atomicity

Every DML statement is atomic *as a single statement*. Either it fully succeeds or fully fails.

For multi-statement atomicity, wrap in a **transaction** (covered in §3.14):

```sql
START TRANSACTION;
INSERT INTO Orders (...) VALUES (...);
UPDATE Inventory SET Stock = Stock - 1 WHERE ProductId = 42;
COMMIT;  -- or ROLLBACK on failure
```

If anything between START and COMMIT fails, you ROLLBACK and neither change happens. This is the database's killer feature for correctness.

Next: the SELECT statement — querying data.
