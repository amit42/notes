# 3.12 — Stored Procedures, Functions, and Variables

> **Stored procedures** are named blocks of SQL stored in the database. You call them by name with parameters. They're how you encapsulate multi-statement logic that should always be the same. **Stored functions** are similar but return a value and can be used in SELECT.

## When to use database-side code

The honest answer: **rarely** for new applications. Most modern stacks keep business logic in application code where it can be version-controlled, tested, and deployed atomically with the rest of the codebase.

Stored procedures and functions still make sense for:

- **Complex multi-statement operations** that must be atomic and shouldn't suffer network round-trip latency.
- **Encapsulating data-access logic** for legacy systems with many client applications.
- **Restricting what users can do** — grant EXECUTE on procs without granting raw table access.
- **Performance-critical paths** where moving logic into the DB beats the network cost.

Use them when they earn their keep. Don't make them the default home for logic.

## Stored procedure — basic syntax

```sql
DELIMITER //

CREATE PROCEDURE GetActorsByGender(IN p_gender VARCHAR(20))
BEGIN
  SELECT FirstName, SecondName, NetWorthInMillions
  FROM   Actors
  WHERE  Gender = p_gender;
END //

DELIMITER ;

-- Call it
CALL GetActorsByGender('Female');
```

Why `DELIMITER //` is needed: the procedure body contains semicolons. We temporarily change the statement terminator to `//`, define the procedure, then change it back.

### Parameter modes

| Mode | Direction |
|---|---|
| `IN` | Input only (default). |
| `OUT` | Output only — value set inside, returned. |
| `INOUT` | Both. |

```sql
CREATE PROCEDURE CountByGender(
  IN  p_gender VARCHAR(20),
  OUT p_count  INT
)
BEGIN
  SELECT COUNT(*) INTO p_count
  FROM   Actors
  WHERE  Gender = p_gender;
END //

-- Call with an output variable
CALL CountByGender('Female', @female_count);
SELECT @female_count;   -- → 11
```

## Variables

### Session variables (user-defined)

Prefixed with `@`, persist for your session:

```sql
SET @max_age = 50;
SELECT * FROM Actors WHERE YEAR(NOW()) - YEAR(DoB) > @max_age;
```

### Local variables (inside procedures)

Declared with `DECLARE` — must come at the top of the BEGIN block:

```sql
CREATE PROCEDURE Stats()
BEGIN
  DECLARE v_total INT DEFAULT 0;
  DECLARE v_avg   DECIMAL(10,2);

  SELECT COUNT(*), AVG(NetWorthInMillions)
  INTO   v_total, v_avg
  FROM   Actors;

  SELECT v_total AS Total, v_avg AS Average;
END //
```

## Control flow

### IF / ELSEIF / ELSE

```sql
IF v_count > 100 THEN
  SELECT 'High';
ELSEIF v_count > 10 THEN
  SELECT 'Medium';
ELSE
  SELECT 'Low';
END IF;
```

### CASE (statement form)

```sql
CASE v_grade
  WHEN 'A' THEN SET v_message = 'Excellent';
  WHEN 'B' THEN SET v_message = 'Good';
  ELSE          SET v_message = 'Needs work';
END CASE;
```

### Loops

```sql
DECLARE i INT DEFAULT 0;
my_loop: WHILE i < 10 DO
  SET i = i + 1;
END WHILE my_loop;

-- Or REPEAT ... UNTIL
REPEAT
  SET i = i + 1;
UNTIL i >= 10 END REPEAT;

-- Or generic LOOP with LEAVE
SET i = 0;
loop_label: LOOP
  IF i >= 10 THEN LEAVE loop_label; END IF;
  SET i = i + 1;
END LOOP loop_label;
```

## Stored functions

A function returns **a single value** and can be used in any expression context — including SELECT lists and WHERE clauses.

```sql
DELIMITER //

CREATE FUNCTION ActorAge(p_actor_id INT) RETURNS INT
DETERMINISTIC
BEGIN
  DECLARE v_age INT;
  SELECT YEAR(NOW()) - YEAR(DoB) INTO v_age
  FROM   Actors WHERE Id = p_actor_id;
  RETURN v_age;
END //

DELIMITER ;

-- Use in a SELECT
SELECT FirstName, ActorAge(Id) AS Age FROM Actors;
```

The `DETERMINISTIC` keyword tells MySQL the function always returns the same output for the same input — needed for performance and replication.

## Cursors — row-by-row processing

When you genuinely need to iterate over rows (rare — usually a set-based query is better):

```sql
CREATE PROCEDURE BumpAllNetWorth()
BEGIN
  DECLARE done INT DEFAULT FALSE;
  DECLARE v_id INT;
  DECLARE v_worth DECIMAL(10,2);

  DECLARE cur CURSOR FOR SELECT Id, NetWorthInMillions FROM Actors;
  DECLARE CONTINUE HANDLER FOR NOT FOUND SET done = TRUE;

  OPEN cur;

  read_loop: LOOP
    FETCH cur INTO v_id, v_worth;
    IF done THEN LEAVE read_loop; END IF;

    UPDATE Actors SET NetWorthInMillions = v_worth * 1.10 WHERE Id = v_id;
  END LOOP;

  CLOSE cur;
END //
```

For this specific example, a single `UPDATE Actors SET NetWorthInMillions = NetWorthInMillions * 1.10` would be massively faster. **Always check if a set-based query can replace your cursor first.**

## Error handling

```sql
DECLARE EXIT HANDLER FOR SQLEXCEPTION
BEGIN
  -- log, rollback, etc.
  ROLLBACK;
  RESIGNAL;
END;
```

The handler runs if any statement raises an exception. `RESIGNAL` re-throws so the caller knows.

You can also raise custom errors:

```sql
SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Net worth must be positive';
```

## Managing procedures and functions

```sql
SHOW PROCEDURE STATUS WHERE Db = 'MovieIndustry';
SHOW FUNCTION  STATUS WHERE Db = 'MovieIndustry';

SHOW CREATE PROCEDURE GetActorsByGender;
SHOW CREATE FUNCTION  ActorAge;

DROP PROCEDURE IF EXISTS GetActorsByGender;
DROP FUNCTION  IF EXISTS ActorAge;

-- ALTER PROCEDURE / ALTER FUNCTION exist but can only change
-- attributes (DETERMINISTIC, SQL SECURITY, COMMENT) — not the body.
-- To change the body, DROP + CREATE.
```

## A few honest cautions

1. **Stored procs aren't a substitute for transactions.** Wrap multi-statement operations in `START TRANSACTION` / `COMMIT` whether they're in a proc or not.
2. **Debugging is hard.** No `printf`, limited tooling. Many teams stop using stored procs once they grow past 50 lines.
3. **Version control is hard.** Procs live in the DB, not in your repo, unless you carefully manage migrations. Tooling like Flyway, Liquibase, or Sqitch helps.
4. **Portability is poor.** MySQL procedural syntax differs significantly from PostgreSQL (PL/pgSQL), Oracle (PL/SQL), and SQL Server (T-SQL). Migrating is painful.

Use stored procedures intentionally. When you do use them, treat them as production code: tested, version-controlled, reviewed.

Next: triggers — code that runs automatically on DML events.
