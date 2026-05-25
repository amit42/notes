# Databases — A Refined Study Book

## Reading paths

Three ways to use this book depending on what you need:

### Cover-to-cover (foundation up)

Read in chapter order. Each chapter builds on the previous. ~1-2 hours per chapter.

### "I need SQL fast"

Jump to **chapter 3** for SQL. Optionally skim **§1.5** for the SQL-vs-NoSQL framing first.

### "I need to make a database decision"

**§1.5** (relational vs non-relational) → **§5.1** (when to use which) → **§5.2** (modeling tradeoffs).

### "Something is slow"

**§5.3** (performance tuning) → **§3.14** (transactions, isolation, EXPLAIN) → **§3.15** (indexes) or **§4.4** (MongoDB indexes).

---

## Chapter 1 — Foundations

The history, the vocabulary, the architecture, the SQL-vs-NoSQL framing.

- [1.1 — History and Rise of Databases](./01_Foundations/01-history-and-rise-of-databases.md) — *The five problems that killed file-based systems.*
- [1.2 — What Is a Database? What Is a DBMS?](./01_Foundations/02-what-is-a-database-dbms.md) — *Definitions, the four jobs of a DBMS.*
- [1.3 — Data Models, Schemas, and Instances](./01_Foundations/03-data-models-and-schemas.md) — *Conceptual, logical, physical models. Schema vs instance.*
- [1.4 — The Three-Schema Architecture & Data Independence](./01_Foundations/04-three-schema-architecture.md) — *External, conceptual, internal layers. Why this enables clean abstraction.*
- [1.5 — Relational vs Non-Relational (SQL vs NoSQL)](./01_Foundations/05-relational-vs-nonrelational.md) — *The historical context, what NoSQL fixed, polyglot persistence.*

## Chapter 2 — Relational Design

ER modeling, the relational model, integrity, FDs, normalization.

- [2.1 — The Entity-Relationship (ER) Model](./02_Relational_Design/01-er-model.md) — *The vocabulary you use before SQL.*
- [2.2 — Attributes and Keys](./02_Relational_Design/02-attributes-and-keys.md) — *Attribute types and the six kinds of keys.*
- [2.3 — Relationships, Cardinality, Participation](./02_Relational_Design/03-relationships-and-cardinality.md) — *1:1, 1:N, M:N; total vs partial. ER → SQL cheat-sheet.*
- [2.4 — The Relational Model](./02_Relational_Design/04-relational-model.md) — *Codd's model, six table properties, NULL.*
- [2.5 — Integrity Rules and Constraints](./02_Relational_Design/05-integrity-rules-and-constraints.md) — *Domain, key, entity, referential, CHECK.*
- [2.6 — Functional Dependencies](./02_Relational_Design/06-functional-dependencies.md) — *Armstrong's axioms. Spotting partial and transitive dependencies.*
- [2.7 — Normalization: 1NF, 2NF, 3NF, BCNF](./02_Relational_Design/07-normalization.md) — *Each NF, what it fixes, when to stop.*

## Chapter 3 — SQL

The whole working SQL surface, end-to-end.

- [3.1 — SQL Overview & MySQL Architecture](./03_SQL/01-sql-overview.md) — *History, the three architectural layers, the five DML/DDL/DQL categories.*
- [3.2 — DDL: CREATE, ALTER, DROP](./03_SQL/02-ddl-create-alter-drop.md) — *Building and evolving schema objects.*
- [3.3 — Data Types & Constraints](./03_SQL/03-data-types-and-constraints.md) — *Numeric, date/time, string, JSON. PK/FK/UNIQUE/CHECK.*
- [3.4 — DML: INSERT, UPDATE, DELETE](./03_SQL/04-dml-insert-update-delete.md) — *Three forms of INSERT. UPDATE / DELETE safely. TRUNCATE vs DELETE.*
- [3.5 — SELECT and WHERE](./03_SQL/05-select-and-where.md) — *Projection, filtering, the logical execution order.*
- [3.6 — Pattern Matching, LIKE, Set Operators](./03_SQL/06-pattern-matching-and-set-operators.md) — *LIKE, REGEXP, UNION/INTERSECT/EXCEPT.*
- [3.7 — ORDER BY, LIMIT, OFFSET](./03_SQL/07-order-by-limit-distinct.md) — *Sorting, paging, DISTINCT.*
- [3.8 — Aggregates, GROUP BY, HAVING](./03_SQL/08-aggregates-and-group-by.md) — *COUNT/SUM/AVG/MIN/MAX. The cardinal rule of GROUP BY.*
- [3.9 — Joins](./03_SQL/09-joins.md) — *INNER, LEFT, RIGHT, FULL OUTER, CROSS, SELF, NATURAL.*
- [3.10 — Subqueries, CTEs, EXISTS](./03_SQL/10-subqueries-and-cte.md) — *Three flavors of subquery. WITH clauses. Recursive CTEs.*
- [3.11 — Views](./03_SQL/11-views.md) — *Saved queries that look like tables.*
- [3.12 — Stored Procedures and Functions](./03_SQL/12-stored-procedures-and-functions.md) — *When to use, when not to. Variables, control flow, cursors.*
- [3.13 — Triggers](./03_SQL/13-triggers.md) — *Power and danger. Audit logs and the six trigger types.*
- [3.14 — Transactions, ACID, Isolation Levels](./03_SQL/14-transactions-and-acid.md) — *ACID. Read phenomena. EXPLAIN. Locking and deadlocks.*
- [3.15 — Indexes and Foreign Keys](./03_SQL/15-indexes-and-foreign-keys.md) — *Single/compound/unique/fulltext indexes. FK cascade options.*

## Chapter 4 — MongoDB (NoSQL)

The most common document store, end-to-end.

- [4.1 — MongoDB Core Concepts](./04_NoSQL_MongoDB/01-mongodb-core-concepts.md) — *Documents, BSON, ObjectId, when MongoDB shines or hurts.*
- [4.2 — Collections, Documents, CRUD](./04_NoSQL_MongoDB/02-collections-documents-crud.md) — *insertOne, find with operators, updateOne with $set/$inc/$push, deleteOne.*
- [4.3 — Replica Sets and Sharding](./04_NoSQL_MongoDB/03-replication-and-sharding.md) — *HA via replica sets. Horizontal scale via sharding. Choosing a shard key.*
- [4.4 — Aggregation Pipelines and Indexing](./04_NoSQL_MongoDB/04-aggregation-and-indexing.md) — *$match, $group, $sort, $lookup. Index types and the leftmost-prefix rule.*
- [4.5 — MongoDB Atlas and Serverless](./04_NoSQL_MongoDB/05-mongodb-atlas-and-serverless.md) — *Why managed beats self-hosted for most teams.*
- [4.6 — The MEAN Stack (and modern alternatives)](./04_NoSQL_MongoDB/06-mean-stack-tutorial.md) — *Project layout, Mongoose, auth flow; 2026 alternatives (MERN, Next.js + Prisma + Postgres).*

## Chapter 5 — Cross-Cutting

Decisions that span both worlds.

- [5.1 — SQL vs NoSQL: When to Use Which](./05_Cross_Cutting/01-sql-vs-nosql-when-to-use.md) — *Seven dimensions. Decision tree. Polyglot persistence.*
- [5.2 — Data Modeling Tradeoffs](./05_Cross_Cutting/02-data-modeling-tradeoffs.md) — *Embed vs reference. The N+1 problem. Schema-on-read vs schema-on-write.*
- [5.3 — Performance Tuning Essentials](./05_Cross_Cutting/03-performance-tuning.md) — *Find slow query → explain → index → rewrite → schema. Hardware last.*
- [5.4 — Migrations and Schema Evolution](./05_Cross_Cutting/04-migrations-and-evolution.md) — *Expand-contract. The four laws of safe migrations. Cross-store migrations.*

---

## Cheat sheet — the entire book in 50 lines

### Foundations
- DBs replaced files because of redundancy, inconsistency, slow access, weak security, no concurrency.
- DBMS does four jobs: define, construct, manipulate, share.
- Three layers: external (user views), conceptual (logical schema), internal (storage). Insulation = data independence.
- SQL is structured/transactional/joined; NoSQL is flexible/distributed/document-shaped.

### Relational design
- ER model = entities (rectangles) + attributes (ovals) + relationships (diamonds).
- Weak entity = can't be uniquely identified without its owner. Double lines in diagrams.
- Six kinds of key: super, candidate, primary, alternate, composite, foreign.
- Four constraints: domain, key, entity, referential. Plus CHECK.
- FDs catch redundancy. Armstrong's three axioms: reflexivity, augmentation, transitivity.
- 1NF: atomic cells. 2NF: no partial dep on composite PK. 3NF: no transitive dep. BCNF: every determinant is a super key.

### SQL
- DDL: CREATE / ALTER / DROP. DML: INSERT / UPDATE / DELETE. DQL: SELECT. DCL: GRANT / REVOKE. TCL: COMMIT / ROLLBACK.
- Logical execution: FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT.
- Use `IS NULL` not `= NULL`. `NOT IN` with NULLs returns no rows — use `NOT EXISTS`.
- JOIN order: INNER for intersection. LEFT for "keep all from A." CROSS for Cartesian.
- Indexes follow the leftmost-prefix rule. Don't index every column.
- Default isolation: REPEATABLE READ (MySQL) or READ COMMITTED (Postgres). Wrap multi-statement ops in transactions.
- Use `EXPLAIN` whenever a query is slow.

### MongoDB
- Document = JSON-shaped record, stored as BSON.
- Collection = group of documents. No enforced schema by default.
- CRUD: insertOne, find with $eq/$gt/$in/$exists, updateOne with $set/$inc/$push, deleteOne.
- Replica set = HA. Sharding = horizontal scale. Almost always run both at scale.
- Choose a shard key with high cardinality and even write distribution.
- Aggregation: $match → $group → $sort → $lookup. Push $match early.
- Default to Atlas (managed) unless you have a reason to self-host.

### Cross-cutting
- For new systems: start with PostgreSQL. Add Redis for cache. Document store only when data is genuinely document-shaped.
- Embed in MongoDB when child is owned by parent, bounded in size, always read together. Reference otherwise.
- Schema-on-write (SQL) catches bad data at insert time. Schema-on-read (NoSQL) needs defensive readers.
- Performance order: find slow query → look at plan → fix index → rewrite query → schema change → hardware → cache → replicate → shard.
- Migrations: small, backward-compatible, tested in staging. Expand-contract for renames. Chunk long-running updates.

---

## What's in this book — by the numbers

| Chapter | Files | Topic |
|---|---:|---|
| 1. Foundations | 5 | Setting the stage |
| 2. Relational Design | 7 | ER + relational + normalization |
| 3. SQL | 15 | The complete SQL surface |
| 4. NoSQL / MongoDB | 5 | Document model + ops |
| 5. Cross-Cutting | 4 | Decisions + perf + migrations |
| **Total** | **36** | one unified book |

