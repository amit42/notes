# 3.1 — SQL Overview & MySQL Architecture

> SQL is the de facto query language for relational databases. It's been an ANSI standard since 1986 — every RDBMS implements it with minor dialect differences. The DBMS architecture splits into three layers: **client → server → storage engine**.

## What SQL is

**SQL** — Structured Query Language. A declarative language for **storing, manipulating, and retrieving** data in relational databases.

It's the standard for every major RDBMS: MySQL, PostgreSQL, Oracle, SQL Server, MariaDB, SQLite. Each implementation has minor dialect differences (data types, function names, procedural syntax) but the core SQL surface is portable.

## A brief history

- **Early 1970s** — Developed at IBM as SEQUEL ("Structured English Query Language") to query their System R relational DB.
- **Renamed to SQL** because another company held the SEQUEL trademark.
- **Late 1970s** — Relational Software Inc. (now Oracle) shipped the first commercial implementation: Oracle V2.
- **1986** — ANSI standard.
- **1987** — ISO standard.
- **1992, 1999, 2003, 2006, 2008, 2011, 2016** — successive standard revisions adding features (joins, CTEs, window functions, JSON, etc.).

The ANSI/ISO standard is the *blueprint*. Each vendor implements it with vendor-specific extensions and minor syntax variations.

## Why SQL still wins

The reason SQL has outlived every predicted "SQL killer":

1. **Declarative.** You say *what* you want, not *how* to compute it. The optimizer figures out the plan.
2. **Composable.** Every operation returns a relation, so queries chain freely (subqueries, CTEs, views).
3. **Universal.** Once you know SQL, you can work with nearly every relational DB. The portability is real.
4. **Mature.** 50 years of tooling, optimization, indexing strategies, replication patterns, hardened drivers.

This course uses **MySQL** for examples — the most popular open-source RDBMS. Everything we cover transfers to PostgreSQL / SQL Server / Oracle with minor dialect adjustments.

## MySQL architecture — three layers

```
  ┌────────────────────────────────────────────────┐
  │  Application / Client Layer                    │
  │  • Connection handling                         │
  │  • Authentication & authorization              │
  │  • Drivers: JDBC, ODBC, .NET, PHP, Python, etc.│
  └─────────────────────┬──────────────────────────┘
                        │
  ┌─────────────────────▼──────────────────────────┐
  │  MySQL Server Layer (Relational Engine)        │
  │  • SQL parser                                  │
  │  • Query optimizer                             │
  │  • Caches & buffers                            │
  │  • Replication, backup, partitioning           │
  │  • Output: query execution plan                │
  └─────────────────────┬──────────────────────────┘
                        │
  ┌─────────────────────▼──────────────────────────┐
  │  Storage Engine Layer                          │
  │  • Reads/writes physical bytes                 │
  │  • Pluggable: InnoDB, MyISAM, Memory, Archive  │
  │  • Implements transactions, indexes, FKs       │
  └────────────────────────────────────────────────┘
```

### The Application / Client Layer

The interface to the outside world. Handles:

- **Connections** — accepting and pooling incoming connections.
- **Authentication** — verifying the user.
- **Authorization** — checking what they're allowed to do.
- **Security** — encryption, audit, etc.

Clients connect via drivers — JDBC for Java, psycopg2 for Python, mysql-connector for Node.js, etc.

### The MySQL Server Layer (a.k.a. the Relational Engine)

The brain. When a query arrives:

1. **Parse** it — is the SQL well-formed?
2. **Analyze** it — are the tables and columns real?
3. **Optimize** it — what's the cheapest way to execute this?
4. Output an **execution plan** for the storage engine.

This layer also handles caches, query rewriting, and other DBMS-level concerns.

### The Storage Engine Layer

The hands. Actually reads and writes bytes to disk. MySQL is unusual in being **pluggable** — you can pick a storage engine per table:

| Engine | Strengths | Trade-offs |
|---|---|---|
| **InnoDB** | Transactions, foreign keys, row-level locking. **Default since 5.5.** | Slightly more overhead than MyISAM. |
| **MyISAM** | Simple, fast for read-heavy single-user. | No transactions, no FKs, table-level locks. |
| **Memory** | In-RAM, very fast. | Lost on restart. Limited size. |
| **Archive** | High compression, append-only. | No update/delete, no indexes. |

For nearly all production tables, **use InnoDB**. The other engines exist for niche use cases.

PostgreSQL, by contrast, has a single integrated storage engine — no pluggability, but tightly optimised.

## What you'll do in SQL

SQL commands group into five categories:

| Category | Commands | What it does |
|---|---|---|
| **DDL** (Data Definition Language) | CREATE, ALTER, DROP, TRUNCATE | Defines schema — tables, indexes, views |
| **DML** (Data Manipulation Language) | INSERT, UPDATE, DELETE | Modifies the data in tables |
| **DQL** (Data Query Language) | SELECT | Retrieves data |
| **DCL** (Data Control Language) | GRANT, REVOKE | Controls access (permissions) |
| **TCL** (Transaction Control Language) | COMMIT, ROLLBACK, SAVEPOINT | Manages transactions |

Chapter 3 walks through DDL, DML, DQL, and TCL — they cover ~95% of what you'll write day-to-day.

## A first taste

By the end of chapter 3, you'll be writing queries like:

```sql
-- Create a database, switch to it, create a table
CREATE DATABASE MovieIndustry;
USE MovieIndustry;

CREATE TABLE Actors (
  Id                 INT AUTO_INCREMENT PRIMARY KEY,
  FirstName          VARCHAR(20) NOT NULL,
  SecondName         VARCHAR(20) NOT NULL,
  DoB                DATE,
  Gender             ENUM('Male', 'Female', 'Transgender'),
  MaritalStatus      ENUM('Married', 'Divorced', 'Single'),
  NetWorthInMillions DECIMAL(8,2)
);

-- Insert a few rows
INSERT INTO Actors (FirstName, SecondName, DoB, Gender, MaritalStatus, NetWorthInMillions)
VALUES ('Jennifer', 'Aniston', '1969-02-11', 'Female', 'Single', 320),
       ('Tom', 'Hanks',    '1956-07-09', 'Male',   'Married', 350);

-- Query
SELECT FirstName, SecondName, NetWorthInMillions
FROM   Actors
WHERE  NetWorthInMillions > 200
ORDER  BY NetWorthInMillions DESC;
```

Each piece — DDL, DML, SELECT — is covered in the chapters that follow.

Next: DDL — `CREATE`, `ALTER`, `DROP`.
