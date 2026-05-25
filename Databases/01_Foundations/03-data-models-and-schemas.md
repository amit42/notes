# 1.3 — Data Models, Schemas, and Instances

> A **data model** is the *vocabulary* you use to describe data. A **schema** is the structure of one specific database expressed in that vocabulary. An **instance** is the actual data living in that schema at a moment in time.

## Three levels of data model

Data models fall into three buckets, from "close to how humans think" to "close to how disks store bytes":

### 1. High-level conceptual models

Describe data the way people naturally do — *things*, *properties*, *relationships*. Not concerned with how it's physically stored.

**The dominant one: Entity-Relationship (ER) model.**
- *Entity*: a real-world thing (an employee, a product, a course).
- *Attributes*: properties of that entity (name, salary, age).
- *Relationship*: an association between entities (an employee *works on* a project).

ER is what database designers use during the design phase — see chapter 2 for the full treatment.

### 2. Record-based logical models

Close to how data is structured *inside* a DBMS, but still abstract enough to reason about. Three historical ones:

| Model | Structure | Status |
|---|---|---|
| **Hierarchical** | Tree. Each record has one parent. | Legacy (IMS, mainframes). |
| **Network** | Generalized graph. Records can have many parents. | Legacy (CODASYL). |
| **Relational** | Tables (rows × columns) with explicit relationships via keys. | **Dominant**. |

The relational model is what powers MySQL, PostgreSQL, Oracle, SQL Server, SQLite, and every "SQL database" you'll meet. It's covered in depth in chapter 2.

### 3. Physical data models

Describe how data is *actually* stored on disk: block layout, page sizes, index structures (B-trees, hash tables), access paths. This is what the storage engine of a DBMS deals with — usually invisible to application developers.

## Schema vs. instance — the critical distinction

**Schema**: the *design* of the database. Table names, columns, data types, constraints, indexes, relationships. Defined once, then evolved deliberately.

**Instance**: the *contents* at a point in time. Changes every time someone inserts, updates, or deletes a row.

The schema for a `Student` table might say:

```
Student(
  ID         INTEGER  PRIMARY KEY,
  First_Name VARCHAR(50),
  Last_Name  VARCHAR(50),
  Class      VARCHAR(20),
  Major      VARCHAR(50)
)
```

The instance is the actual rows:

| ID | First_Name | Last_Name | Class | Major |
|---|---|---|---|---|
| 1001 | Bob | Dylan | Junior | Maths |
| 1002 | Ceaser | Zappelli | Freshman | Economics |
| 1003 | Antony | Rodgers | Senior | Psychology |

Insert another student and you have a *new instance* of the same schema. The schema didn't change; the data did.

## Schema evolution

Sometimes the schema itself needs to change — you add a column, drop a table, alter a data type. This is **schema evolution** (also called schema modification or schema migration).

Schema evolution is rare relative to data changes but expensive when it happens — it requires:

- Migrating existing data into the new shape.
- Updating any applications that depend on the old schema.
- Often, downtime or careful rolling deploys.

A well-designed schema minimises how often you have to do this.

## Classifying DBMSs

DBMSs can be sorted along three axes:

| Axis | Options |
|---|---|
| **Data model** | Relational (MySQL, PostgreSQL, Oracle) · Hierarchical / Network (legacy) · Object-oriented (O2, ObjectStore — niche) · Document (MongoDB) · Key-value (Redis, DynamoDB) · Graph (Neo4j) · Wide-column (Cassandra) |
| **Number of users** | Single-user (SQLite, sometimes) · Multi-user (almost everything else) |
| **Distribution** | Centralized (one node) · Distributed homogeneous (same DBMS on all nodes) · Distributed heterogeneous (different DBMSs federated together) |

In modern practice, most production systems are **distributed, multi-user, and relational or document-based**.

Up next: the three-schema architecture — how databases keep applications insulated from how data is physically stored.
