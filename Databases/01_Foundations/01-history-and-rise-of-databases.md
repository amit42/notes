# 1.1 — History and Rise of Databases

> Before databases, applications kept their data in **flat files** owned by individual programs. The file-based approach buckled under five problems — and the database approach was the systematic answer to all five.

## The file-based world

In a file-based system, every application opens, reads, and writes its own private files. The university's accounts module had one file, the hostel office had another, the academic department a third. Each was designed by a different programmer, often years apart.

It worked. Then it didn't.

## The five problems that killed file-based systems

### 1. Data redundancy

The same fact gets stored in multiple places. A student's phone number sits in the accounts file, the hostel file, and the academics file. Each copy is independent.

**Cost**: storage waste, plus a fanout problem on every update.

### 2. Data inconsistency

Because each file is updated independently, the copies drift apart. The student's phone number is `555-1234` in the academics file and `555-5678` in accounts — both rows are "correct" relative to their last update, neither is *true*.

**Cost**: nobody can answer a basic question like "what is this student's phone number?" without ambiguity.

### 3. Difficult data access

Without indexes or a query language, every retrieval is a manual scan. Want to look up a hostel allotment number among 10,000 student records? Open the file, read sequentially, hope the index in your head is right.

**Cost**: ad-hoc questions become major programming exercises.

### 4. Security problems

Files are just files. If a student gains read access to a file containing marks, they can also write to it. There's no built-in access-control layer between the file and the user.

**Cost**: no defence-in-depth; the OS file-permission bit is the entire security model.

### 5. Difficult concurrent access

Most file APIs lock the whole file when one process opens it for write. If the accounts department is updating a student record, the hostel office has to wait until they're done — even though they need different fields.

**Cost**: serialised throughput, contention, and zero answer to "what if two updates land at the same time?"

## The database approach as the systematic fix

A database management system (DBMS) was the response — a single layer that:

| Problem | DBMS fix |
|---|---|
| Redundancy | Normalize: each fact stored in one canonical place |
| Inconsistency | Single source of truth + transactions |
| Difficult access | Query language (SQL) + indexes |
| Security | User accounts, roles, fine-grained privileges |
| Concurrency | Row-level locking, MVCC, isolation levels |

The shift from files to a DBMS isn't just an engineering convenience — it's a **shift in who owns the data**. In a file-based world, the *application* owns the data. In a DBMS world, the *organisation* owns the data, and applications are clients of it.

## Why this matters today

Even in 2026 with cloud data warehouses, document stores, vector DBs, and event logs — the **failure modes of file-based systems are still how broken data architectures fail**. Every time you see:

- The same customer name spelled three different ways across services
- A payment "succeeded" in one system and "pending" in another
- A team blocked from a report because someone else has the CSV open
- A leak because the file lived in a shared folder

…you're watching the file-based era happen again, in slow motion. The five problems are eternal; the database approach is the answer to all of them.

Up next: what a database actually *is*, and what a DBMS gives you on top.
