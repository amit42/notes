# 1.2 — What Is a Database? What Is a DBMS?

> **Database** = a logically coherent collection of data with inherent meaning, designed for a specific purpose. **DBMS** = the software layer that lets users define, build, manipulate, and share that database. **Database system** = the database + the DBMS together.

## Database — three defining properties

Not every pile of data is a database. To qualify:

1. **It represents a mini-world.** The database mirrors some slice of reality — the universe of discourse (UoD). Changes in the real world should propagate into the database; otherwise it grows stale.
2. **It has inherent meaning.** A random list of names isn't a database. A list of names *with their addresses and phone numbers* is — the structure imposes meaning ("address book").
3. **It has an intended audience.** Designed, built, and populated for *someone*'s use. The university registrar needs GPA + dean's-list logic; that's why those fields exist.

## What a DBMS provides — the four jobs

A DBMS is a system program that bridges application code and stored data. Its responsibilities split into four buckets:

| Job | What it does |
|---|---|
| **Define** | Specify data types, structures, constraints. The schema layer. |
| **Construct** | Persist the data onto storage devices it controls. The storage layer. |
| **Manipulate** | Accept queries, perform inserts/updates/deletes, return results. The query and DML layer. |
| **Share** | Allow multiple users and programs to access concurrently and safely. The concurrency + access-control layer. |

Examples of DBMS software: MySQL, PostgreSQL, Oracle, SQL Server, MongoDB, DynamoDB, Cassandra. They differ in *how* they implement these four jobs, but the four jobs are common to all of them.

## How the pieces fit together

```
  ┌─────────────────────┐
  │  Application code   │  ← talks to DBMS via a driver / API
  └──────────┬──────────┘
             │
             │ queries (SQL, MQL, etc.)
             ▼
  ┌─────────────────────┐
  │       DBMS          │  ← parses, plans, executes, returns
  │  • query processor  │
  │  • storage manager  │
  │  • txn manager      │
  │  • access control   │
  └──────────┬──────────┘
             │
             ▼
  ┌─────────────────────┐
  │  Database (on disk) │  ← the actual bytes
  └─────────────────────┘
```

The application **never touches the storage directly**. Every read or write goes through the DBMS — which is what lets the DBMS enforce schema, transactions, concurrency, and security.

## A worked example — the bank

Different departments of a bank share one database:

- The **accounting** department wants outstanding-account totals.
- The **personnel** department wants employee compensation records.
- The **branch operations** team wants transaction logs.

Each department's application sends a query to the DBMS. The DBMS:

1. Parses the query.
2. Checks the user's permissions.
3. Reads the data from storage.
4. Returns it through the application program.

The end user only sees their app. They have no idea that two other departments are querying the same database at the same instant — that's the DBMS's job to handle.

## A few terms you'll hear constantly

| Term | What it means |
|---|---|
| **Database** | The stored data itself. |
| **DBMS** | The software that manages it. |
| **Database system** | DBMS + database together. |
| **Query** | A request for data, expressed in the DBMS's query language. |
| **Application program** | Software that sends queries to the DBMS on behalf of users. |
| **Schema** | The structure / design of the database (more in §1.3). |
| **Instance** | The current contents of the database at a point in time. |

Up next: data models and schemas — how the structure of a database is described.
