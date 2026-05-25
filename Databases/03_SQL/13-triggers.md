# 3.13 — Triggers

> A **trigger** is a stored procedure that runs **automatically** in response to an INSERT, UPDATE, or DELETE on a specific table. Useful for audit logs and enforcing invariants the schema can't easily express — but easy to abuse, hard to debug, and a frequent source of "where the hell did this side-effect come from?" mysteries.

## What a trigger is

```sql
DELIMITER //

CREATE TRIGGER trg_actors_audit_insert
AFTER INSERT ON Actors
FOR EACH ROW
BEGIN
  INSERT INTO ActorsAudit (ActorId, ChangeType, ChangedAt)
  VALUES (NEW.Id, 'INSERT', NOW());
END //

DELIMITER ;
```

Now every `INSERT` into `Actors` automatically inserts a row into `ActorsAudit`. The application doesn't know it happened. The trigger does it.

## Anatomy

```
CREATE TRIGGER  trigger_name
{BEFORE | AFTER} {INSERT | UPDATE | DELETE} ON table_name
FOR EACH ROW
BEGIN
  -- body referring to NEW and/or OLD
END
```

| Part | Choices | Meaning |
|---|---|---|
| Timing | `BEFORE` / `AFTER` | Fire before or after the row change. |
| Event | `INSERT` / `UPDATE` / `DELETE` | Which DML triggers it. |
| Granularity | `FOR EACH ROW` | Fires once per row affected. (Statement-level triggers don't exist in MySQL.) |

### NEW and OLD

Inside the trigger body, you have access to the rows being changed:

| Event | NEW | OLD |
|---|---|---|
| INSERT | The row being inserted | (not available) |
| UPDATE | The new values | The old values |
| DELETE | (not available) | The row being deleted |

You can `SET NEW.col = expression` in a `BEFORE INSERT` or `BEFORE UPDATE` trigger to modify the row before it's stored:

```sql
CREATE TRIGGER trg_actors_normalize
BEFORE INSERT ON Actors
FOR EACH ROW
SET NEW.FirstName = TRIM(NEW.FirstName);
```

> `AFTER` triggers can read but not modify NEW.

## The six trigger types

| | INSERT | UPDATE | DELETE |
|---|---|---|---|
| **BEFORE** | Validate / normalize incoming row | Validate / normalize change | Cascade or audit before delete |
| **AFTER** | Audit, cascade write | Audit, cascade write | Audit deletion |

Each table can have one trigger per (timing, event) combination — six maximum.

## Multiple triggers — order

If multiple triggers exist for the same (timing, event), MySQL fires them in **creation order** by default. Override with `PRECEDES` or `FOLLOWS`:

```sql
CREATE TRIGGER trg_b
BEFORE INSERT ON Actors
FOR EACH ROW FOLLOWS trg_a       -- fires after trg_a
BEGIN ... END;
```

## Worked example — audit log

```sql
CREATE TABLE ActorsAudit (
  Id          INT PRIMARY KEY AUTO_INCREMENT,
  ActorId     INT,
  ChangeType  ENUM('INSERT', 'UPDATE', 'DELETE'),
  OldData     JSON,
  NewData     JSON,
  ChangedAt   DATETIME DEFAULT CURRENT_TIMESTAMP,
  ChangedBy   VARCHAR(50)
);

DELIMITER //

CREATE TRIGGER trg_actors_audit_insert
AFTER INSERT ON Actors
FOR EACH ROW
BEGIN
  INSERT INTO ActorsAudit (ActorId, ChangeType, NewData, ChangedBy)
  VALUES (NEW.Id, 'INSERT', JSON_OBJECT('first', NEW.FirstName, 'worth', NEW.NetWorthInMillions), USER());
END //

CREATE TRIGGER trg_actors_audit_update
AFTER UPDATE ON Actors
FOR EACH ROW
BEGIN
  INSERT INTO ActorsAudit (ActorId, ChangeType, OldData, NewData, ChangedBy)
  VALUES (NEW.Id, 'UPDATE',
          JSON_OBJECT('first', OLD.FirstName, 'worth', OLD.NetWorthInMillions),
          JSON_OBJECT('first', NEW.FirstName, 'worth', NEW.NetWorthInMillions),
          USER());
END //

CREATE TRIGGER trg_actors_audit_delete
AFTER DELETE ON Actors
FOR EACH ROW
BEGIN
  INSERT INTO ActorsAudit (ActorId, ChangeType, OldData, ChangedBy)
  VALUES (OLD.Id, 'DELETE', JSON_OBJECT('first', OLD.FirstName, 'worth', OLD.NetWorthInMillions), USER());
END //

DELIMITER ;
```

Now every change to `Actors` is automatically logged with old/new values and which user did it.

## Worked example — enforce an invariant

Suppose you want to forbid negative net worth at the DB layer:

```sql
CREATE TRIGGER trg_actors_validate_worth
BEFORE INSERT ON Actors
FOR EACH ROW
BEGIN
  IF NEW.NetWorthInMillions < 0 THEN
    SIGNAL SQLSTATE '45000'
      SET MESSAGE_TEXT = 'NetWorthInMillions cannot be negative';
  END IF;
END;
```

(A `CHECK` constraint is usually cleaner for simple invariants — but triggers can express constraints involving multiple tables, which CHECK can't.)

## Managing triggers

```sql
-- List triggers
SHOW TRIGGERS;
SHOW TRIGGERS FROM MovieIndustry LIKE 'Actors';

-- View definition
SHOW CREATE TRIGGER trg_actors_audit_insert;

-- Drop
DROP TRIGGER IF EXISTS trg_actors_audit_insert;
```

## The dark side of triggers

Triggers are notorious for causing maintenance pain. Real problems people hit:

### 1. Invisible side-effects

A junior engineer writes `INSERT INTO Actors ...` and is surprised to find rows appearing in `ActorsAudit`, emails being queued, downstream systems being notified. The DML statement does much more than it looks like.

### 2. Hard to debug

A failed INSERT might be failing inside a trigger 3 levels deep that the developer didn't even know existed.

### 3. Performance landmines

A trigger that does a SELECT against a large table makes every INSERT slow. People rarely benchmark trigger overhead until the database is on fire.

### 4. Recursive triggers

A trigger on table A that writes to table B → triggers on B that write to A → infinite loop or stack overflow.

### 5. Replication and migration headaches

Triggers don't always play nicely with logical replication, ETL tools, or schema migration tooling. The trigger fires once on the source AND on each replica — sometimes you want that, sometimes you don't.

## Recommended discipline

When you do use triggers:

1. **Document them prominently** — at the top of the table's design notes, in code review checklists, in the schema migration history.
2. **Keep them tiny and obvious** — audit log, simple normalization. Anything beyond that, move to application code or a stored proc the application explicitly calls.
3. **Never let one trigger write to a table that has another trigger** — that's how you get recursive blow-ups.
4. **Test them under load** — measure the overhead per DML.

The 80/20 view: **most triggers should be replaced by either CHECK constraints, foreign keys, or application code**. The remaining 20% — audit logs, normalization on write — is genuinely where triggers shine.

Next: transactions, isolation, and the EXPLAIN command.
