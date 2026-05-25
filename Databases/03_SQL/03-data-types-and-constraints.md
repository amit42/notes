# 3.3 — Data Types & Constraints

> Data types define **what kind of value** a column holds. Constraints define **what values are valid**. Both are declared at table-creation time and enforced by the DBMS on every write.

## Data type categories

MySQL data types fall into five buckets:

| Category | Examples |
|---|---|
| **Numeric** | `INT`, `BIGINT`, `TINYINT`, `DECIMAL`, `FLOAT`, `DOUBLE` |
| **Date & Time** | `DATE`, `TIME`, `DATETIME`, `TIMESTAMP`, `YEAR` |
| **String** | `VARCHAR`, `CHAR`, `TEXT`, `ENUM`, `SET`, `BLOB` |
| **JSON** | `JSON` |
| **Spatial** | `GEOMETRY`, `POINT`, `LINESTRING`, `POLYGON` |

You won't use spatial in most apps. The other four cover ~99% of columns.

## Numeric types — choosing wisely

| Type | Storage | Range (signed) | Use for |
|---|---|---|---|
| `TINYINT` | 1 byte | -128 to 127 | Booleans, small flags |
| `SMALLINT` | 2 bytes | -32K to 32K | Small counters |
| `MEDIUMINT` | 3 bytes | -8M to 8M | Medium counters |
| `INT` | 4 bytes | -2.1B to 2.1B | **The default integer** |
| `BIGINT` | 8 bytes | -9.2 × 10^18 | Large IDs, timestamps in ms |
| `DECIMAL(p, s)` | varies | exact precision | **Money, prices** — never use FLOAT for money |
| `FLOAT` | 4 bytes | ~7 sig digits | Approximate measurements |
| `DOUBLE` | 8 bytes | ~15 sig digits | Approximate measurements |

> **Critical**: use `DECIMAL` (or `NUMERIC`) for currency. `FLOAT`/`DOUBLE` are binary approximations and can lose pennies. `DECIMAL(10,2)` means up to 10 digits total, 2 after the decimal point.

## Date & time types

| Type | Storage | Format | Range |
|---|---|---|---|
| `DATE` | 3 bytes | `YYYY-MM-DD` | 1000-01-01 to 9999-12-31 |
| `TIME` | 3 bytes | `HH:MM:SS` | -838:59:59 to 838:59:59 |
| `DATETIME` | 8 bytes | `YYYY-MM-DD HH:MM:SS` | 1000-01-01 to 9999-12-31 |
| `TIMESTAMP` | 4 bytes | `YYYY-MM-DD HH:MM:SS` | 1970-01-01 to 2038-01-19 (UTC) |
| `YEAR` | 1 byte | `YYYY` | 1901 to 2155 |

`TIMESTAMP` vs `DATETIME`:

- `TIMESTAMP` is stored as UTC and converted to/from the session timezone on read/write. Use it when you want timezone-aware timestamps.
- `DATETIME` stores exactly what you give it, no timezone handling. Use it for civil time / wall clock time where TZ shouldn't shift the value.
- `TIMESTAMP`'s 2038 limit will become a problem eventually — **prefer `DATETIME` for new schemas**, store timezone separately if needed.

## String types

| Type | Storage | Max length | Use for |
|---|---|---|---|
| `CHAR(n)` | n bytes (padded) | 255 | Fixed-length codes (country code = 2 chars) |
| `VARCHAR(n)` | length + 1-2 bytes | 65,535 | **The default for variable-length strings** |
| `TINYTEXT` | length + 1 byte | 255 | Same as VARCHAR(255), rarely used |
| `TEXT` | length + 2 bytes | 65,535 | Long text where you don't know the length |
| `MEDIUMTEXT` | length + 3 bytes | 16M | Articles, large notes |
| `LONGTEXT` | length + 4 bytes | 4G | Very large content |
| `BLOB`/`MEDIUMBLOB`/`LONGBLOB` | various | various | Binary data — but prefer object storage for files |
| `ENUM('a', 'b', 'c')` | 1-2 bytes | 65k values max | Small fixed set of strings |
| `SET('a', 'b', 'c')` | 1-8 bytes | 64 values max | Multi-select small fixed set |

### CHAR vs VARCHAR

- `CHAR(20)` always uses 20 bytes, padding with spaces.
- `VARCHAR(20)` uses only the actual length + a small overhead.

Use `CHAR` for genuinely fixed-length data (postal codes, country codes). Use `VARCHAR` for everything else.

### ENUM trade-offs

```sql
Gender ENUM('Male', 'Female', 'Transgender', 'Other')
```

Saves storage (1-2 bytes instead of the string), enforces the value set at the DB layer.

Downsides: adding a new value requires `ALTER TABLE` (slow on big tables). Many teams prefer `VARCHAR` with a `CHECK` constraint or a lookup table for flexibility.

## Common column constraints

Constraints are declared inline with the column or as separate clauses:

```sql
CREATE TABLE Users (
  Id        INT          NOT NULL AUTO_INCREMENT,
  Email     VARCHAR(255) NOT NULL UNIQUE,
  Name      VARCHAR(100) NOT NULL,
  Age       INT          CHECK (Age >= 0 AND Age < 150),
  Status    VARCHAR(20)  DEFAULT 'active',
  CreatedAt TIMESTAMP    DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (Id)
);
```

| Constraint | What it does |
|---|---|
| `NOT NULL` | Column cannot be NULL. |
| `UNIQUE` | All values must be distinct (NULLs are usually OK). |
| `PRIMARY KEY` | NOT NULL + UNIQUE. One per table. |
| `FOREIGN KEY (col) REFERENCES other(col)` | Must reference an existing row in `other` (or be NULL). |
| `DEFAULT value` | Used when no value provided on INSERT. |
| `CHECK (condition)` | Custom predicate. The row is rejected if condition is false. |
| `AUTO_INCREMENT` | DBMS auto-fills with next value on INSERT. Use with PRIMARY KEY. |

## Foreign key syntax

Inline (MySQL accepts but ignores the inline syntax for FKs — you must use the table-level form):

```sql
CREATE TABLE Orders (
  Id       INT PRIMARY KEY,
  UserId   INT NOT NULL,
  Amount   DECIMAL(10,2),
  FOREIGN KEY (UserId) REFERENCES Users(Id)
    ON DELETE CASCADE
    ON UPDATE RESTRICT
);
```

`ON DELETE` and `ON UPDATE` options:

- `RESTRICT` (default) — block the delete/update if any referencing rows exist.
- `CASCADE` — propagate the delete/update to referencing rows.
- `SET NULL` — set the FK to NULL in referencing rows.
- `NO ACTION` — same as RESTRICT in MySQL.

Pick based on semantics:
- Order line items → `CASCADE` (can't exist without order).
- User → orders → `RESTRICT` (don't lose orders silently).
- Optional foreign key → `SET NULL` (assignment becomes unassigned).

## CHECK constraints — beyond simple types

```sql
CHECK (Salary > 0)
CHECK (Status IN ('active', 'inactive', 'banned'))
CHECK (StartDate < EndDate)
CHECK (Email REGEXP '^[A-Za-z0-9._]+@[A-Za-z0-9.-]+$')
```

> Note: MySQL only began *enforcing* CHECK constraints in 8.0.16. Earlier versions parsed them but ignored them. PostgreSQL has always enforced them. Always test on your actual version.

## A worked schema

A small but realistic example combining everything:

```sql
CREATE TABLE Users (
  Id        BIGINT       NOT NULL AUTO_INCREMENT,
  Email     VARCHAR(255) NOT NULL UNIQUE,
  Name      VARCHAR(100) NOT NULL,
  Age       INT          CHECK (Age >= 0 AND Age < 150),
  Status    ENUM('active', 'inactive', 'banned') DEFAULT 'active',
  CreatedAt TIMESTAMP    DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (Id),
  INDEX idx_email (Email)
);

CREATE TABLE Orders (
  Id        BIGINT          NOT NULL AUTO_INCREMENT,
  UserId    BIGINT          NOT NULL,
  Amount    DECIMAL(10, 2)  NOT NULL CHECK (Amount > 0),
  Currency  CHAR(3)         NOT NULL DEFAULT 'USD',
  CreatedAt TIMESTAMP       DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (Id),
  FOREIGN KEY (UserId) REFERENCES Users(Id) ON DELETE RESTRICT,
  INDEX idx_user (UserId, CreatedAt)
);
```

Every column has the right type, the right nullability, the right constraints, and joins are explicit via FKs.

Now we can put data into these tables — next chapter.
