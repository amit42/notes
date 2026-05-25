# 3.2 — DDL: CREATE, ALTER, DROP

> Data Definition Language — the part of SQL that creates and modifies schema objects. `CREATE` to make things, `ALTER` to change them, `DROP` to remove them. `TRUNCATE` is a fourth verb you'll see for clearing a table.

## CREATE DATABASE

```sql
CREATE DATABASE MovieIndustry;
```

Creates an empty database. Behind the scenes, MySQL creates a physical directory of the same name and writes a `db.opt` file recording defaults (character set, collation):

```
default-character-set=latin1
default-collation=latin1_swedish_ci
```

### IF NOT EXISTS — idempotency

```sql
CREATE DATABASE IF NOT EXISTS MovieIndustry;
```

Won't error if it already exists — just issues a warning. Essential for **scripts** you re-run.

### Case sensitivity

- **Linux / Mac** — database names are case-sensitive (`MovieIndustry ≠ movieindustry`).
- **Windows** — case-insensitive.

For portability: pick a convention (UpperCamelCase or snake_case) and stick to it.

### USE — switching context

```sql
USE MovieIndustry;
```

Sets the current database for the session. Subsequent queries target this database.

## CREATE TABLE

The core DDL. General syntax:

```sql
CREATE TABLE tableName (
  col1 <dataType> <constraints>,
  col2 <dataType> <constraints>,
  ...
  <primary key, indexes, foreign key constraints>
);
```

Worked example:

```sql
CREATE TABLE Actors (
  Id                 INT AUTO_INCREMENT,
  FirstName          VARCHAR(20)  NOT NULL,
  SecondName         VARCHAR(20)  NOT NULL,
  DoB                DATE,
  Gender             ENUM('Male', 'Female', 'Transgender'),
  MaritalStatus      ENUM('Married', 'Divorced', 'Single')
                       DEFAULT 'Single',
  NetWorthInMillions DECIMAL(8,2),
  PRIMARY KEY (Id)
);
```

Each column definition follows:

```
column_name  column_type  [NOT NULL | NULL]  [DEFAULT value]  [other constraints]
```

> Column names are **case-insensitive** in MySQL and portable across all OSs (unlike database names).

## Inspecting what you've created

```sql
SHOW DATABASES;     -- list databases
SHOW TABLES;        -- list tables in current DB
DESCRIBE Actors;    -- or DESC Actors;  show column structure
SHOW COLUMNS FROM Actors;
SHOW CREATE DATABASE MovieIndustry;  -- show the CREATE statement
SHOW CREATE TABLE Actors;
```

`DESCRIBE` is the day-to-day tool. It shows column names, types, null permission, default values, and key info:

```
+--------------------+--------------+------+-----+---------+----------------+
| Field              | Type         | Null | Key | Default | Extra          |
+--------------------+--------------+------+-----+---------+----------------+
| Id                 | int(11)      | NO   | PRI | NULL    | auto_increment |
| FirstName          | varchar(20)  | NO   |     | NULL    |                |
| SecondName         | varchar(20)  | NO   |     | NULL    |                |
| DoB                | date         | YES  |     | NULL    |                |
| ...                                                                       |
+--------------------+--------------+------+-----+---------+----------------+
```

## TEMPORARY TABLE

```sql
CREATE TEMPORARY TABLE TempActors (
  Id INT,
  Name VARCHAR(50)
);
```

Lives only for the current session. Auto-dropped on disconnect. Useful for staging data during a multi-step operation.

## ALTER — modify existing tables

`ALTER` is for schema evolution after creation.

### Add a column

```sql
ALTER TABLE Actors ADD COLUMN Address VARCHAR(200);
```

By default the column is added at the end. To position it:

```sql
ALTER TABLE Actors ADD COLUMN MiddleName VARCHAR(20) AFTER FirstName;
ALTER TABLE Actors ADD COLUMN UserId INT FIRST;
```

### Drop a column

```sql
ALTER TABLE Actors DROP COLUMN Address;
```

### Modify a column's type

```sql
ALTER TABLE Actors MODIFY COLUMN FirstName VARCHAR(50) NOT NULL;
```

### Rename a column

```sql
ALTER TABLE Actors CHANGE COLUMN SecondName LastName VARCHAR(20) NOT NULL;
```

(`CHANGE` requires the new column type even if you're just renaming.)

### Rename a table

```sql
ALTER TABLE Actors RENAME TO Performers;
-- or
RENAME TABLE Actors TO Performers;
```

### Add a primary key after the fact

```sql
ALTER TABLE Actors ADD PRIMARY KEY (Id);
```

### Add / drop indexes

```sql
ALTER TABLE Actors ADD INDEX idx_name (SecondName, FirstName);
ALTER TABLE Actors DROP INDEX idx_name;
```

## DROP — remove schema objects

### Drop a table

```sql
DROP TABLE Actors;
```

Removes the table **and all its data**. Cannot be undone. Use `IF EXISTS` for idempotent scripts:

```sql
DROP TABLE IF EXISTS Actors;
```

### Drop a database

```sql
DROP DATABASE MovieIndustry;
```

Drops the database and **every table, index, and view** inside it. Be sure.

## TRUNCATE — empty a table fast

```sql
TRUNCATE TABLE Actors;
```

Removes all rows from a table but keeps the table structure. Differences from `DELETE FROM Actors`:

| Aspect | TRUNCATE | DELETE |
|---|---|---|
| Speed | Fast (drops and recreates table) | Slow (deletes row by row) |
| Auto-increment | Resets to 1 | Preserves counter |
| Transactional | Mostly no (depends on engine) | Yes — can roll back |
| Triggers | No | Yes — fires DELETE triggers |
| FKs | Won't work if referenced | Works if no constraint violation |

Rule of thumb: `TRUNCATE` for "clear this table fast and reset everything", `DELETE FROM` for "delete some/all rows transactionally with triggers".

## Order of operations — typical workflow

```sql
-- Build the schema
CREATE DATABASE app;
USE app;
CREATE TABLE Users (Id INT PRIMARY KEY, Name VARCHAR(50));

-- Evolve the schema (migrations)
ALTER TABLE Users ADD COLUMN Email VARCHAR(100);
ALTER TABLE Users ADD INDEX idx_email (Email);

-- Tear down
DROP TABLE Users;
DROP DATABASE app;
```

In production you don't drop databases — you migrate them. But all the DDL above is what migration tools generate under the hood.

Next: data types and constraints — the building blocks of column definitions.
