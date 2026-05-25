# 2.4 — The Relational Model

> Introduced by E.F. Codd in 1970, the relational model became dominant by being **simple, mathematical, and general**. Everything is a relation (a table). Every row is a tuple. Every operation produces new relations. It's the foundation of SQL.

## The core idea

The relational model represents the database as a **collection of relations**. A relation is a table of values. Every row in the table is a related set of values that describes one real-world entity or relationship.

Why this won over the hierarchical and network models that preceded it:

- **Simple to reason about** — tables of rows × columns are immediately familiar.
- **Mathematically grounded** — relational algebra gives you a closed, composable set of operations.
- **Declarative query language** — SQL says *what* you want, not *how* to compute it.
- **Independence** — the model says nothing about how data is physically stored, so storage engines can change freely.

Modern relational DBMSs: Oracle, MS SQL Server, MySQL, PostgreSQL, SQLite, MariaDB, IBM DB2.

## Vocabulary — speaking precisely about relations

The same concepts have multiple names depending on whether you're speaking informally or in relational-algebra terms:

| Informal | Relational term | SQL term |
|---|---|---|
| Table | Relation | Table |
| Row | Tuple | Row |
| Column | Attribute | Column |
| Number of rows | Cardinality | Row count |
| Number of columns | Degree | Column count |
| Set of allowed values | Domain | Data type |
| State of the table now | Relation instance | Current contents |

The relational-algebra terms (tuple, attribute, relation) appear in textbooks. The SQL terms (row, column, table) appear in production code. They mean the same things.

## A concrete example

`STUDENT` relation:

| Roll_No | Name | Address | Phone | Age |
|---|---|---|---|---|
| 1 | John Smith | 777 Brockton Ave, Abington MA | (817)376-9932 | 23 |
| 2 | Robert Simpson | 250 Hartford Ave, Bellingham MA | (817)839-8097 | 18 |
| 3 | Billy Butcher | 591 Memorial Dr, Chicopee MA | (817)373-9086 | 20 |
| 4 | Alice Gold | 121 Worcester Rd, Framingham MA | NULL | 21 |

Now we can use the vocabulary precisely:

- **Relation name**: STUDENT
- **Attributes**: Roll_No, Name, Address, Phone, Age (5 of them → *degree = 5*)
- **Tuples**: 4 rows above (*cardinality = 4*)
- **Relation schema**: `STUDENT(Roll_No, Name, Address, Phone, Age)`
- **Domain of Age**: positive integers, perhaps 17–27 for a typical university
- **NULL value**: Alice Gold's `Phone` is unknown — `NULL` is the placeholder

## The six properties of a (relational) table

A relation isn't *just* any table — it must satisfy six properties. If a table you draw doesn't satisfy them, it's not a relation.

### 1. Each row is unique

No two rows are byte-for-byte identical. There must exist some column (or set of columns) — the primary key — whose values distinguish every row.

> Consequence: you can't have duplicate tuples in a true relation. SQL is slightly more permissive (a table without a primary key *can* have duplicates), but well-designed schemas don't allow this.

### 2. Values are atomic

Every cell holds an indivisible single value. No lists, no nested structures, no JSON blobs (in a *strict* relational sense).

> This is the constraint that fails when you try to put `phones = ["555-1", "555-2"]` in one cell. You're supposed to use a separate `Phone` table joined by foreign key.
>
> Modern SQL has bent this — PostgreSQL has JSON columns, arrays, etc. Useful, but not strict-relational.

### 3. Column values are of the same kind (same domain)

Every value in the `Age` column is an integer. Every value in `Name` is a string. The column has a single data type.

> This is what makes type-safe SQL possible. The DBMS can validate inserts and updates against the column's domain at write time.

### 4. Column order is insignificant

`STUDENT(Roll_No, Name, Age)` and `STUDENT(Age, Name, Roll_No)` describe the same relation. Columns are referenced by name, not position.

> Consequence: rearranging columns in an ALTER TABLE is a logical no-op for the relational model (though the storage engine might care about physical layout).

### 5. Row order is insignificant

Tuples are an *unordered* set. The "order" in which they appear in a SELECT result is undefined unless you ORDER BY.

> This is why `SELECT * FROM table` can return rows in different orders on different runs — and why you cannot rely on insertion order for queries.

### 6. Each column has a unique name

Within a single relation, no two columns share a name. (Across different relations, names can repeat — `EMPLOYEE.Name` and `DEPARTMENT.Name` are fine.)

> This is why qualified column references (`STUDENT.Name`) become necessary in joins — to disambiguate.

## The relation schema itself

`STUDENT(Roll_No, Name, Address, Phone, Age)` — this whole expression is the **relation schema**. It says:

- The relation is named `STUDENT`.
- It has these five attributes.
- (Typically also: the primary key is underlined: `STUDENT(Roll_No, Name, Address, Phone, Age)`.)

A **relational database schema** is a *set* of relation schemas plus the integrity constraints that span them.

For the COMPANY database:

```
COMPANY = {
  EMPLOYEE(Name, Ssn, Bdate, Address, Salary, Super_Ssn, Dept_Num)
  DEPARTMENT(D_Name, D_No, Manager_Ssn)
  DEPT_LOCATIONS(D_No, D_Location)
  PROJECT(P_Name, P_Num, D_Num)
  DEPENDENT(Essn, Dep_Name, Relationship)
}
```

Plus the foreign-key constraints linking them. That's a database schema.

## NULL — the awkward special value

A `NULL` represents "value not known", "value not applicable", or "value missing". It's *not* zero. It's *not* an empty string. It's its own thing.

Consequences:

- `NULL = NULL` is **not** true (it's "unknown"). Use `IS NULL` instead.
- Most arithmetic with NULL returns NULL: `5 + NULL = NULL`.
- Aggregate functions like `COUNT`, `SUM`, `AVG` typically skip NULLs.

`NULL` is the most error-prone concept in SQL. If your code does the wrong thing on NULL data, it usually does so silently. Worth treating NULLs explicitly in every query.

## Why this model wins

The relational model's design discipline — atomic values, set semantics, declarative queries, mathematical grounding — gives you three things that no pre-relational model offered:

1. **Optimizer freedom**: because queries are declarative and operations are composable, the DBMS can rewrite, reorder, and parallelize them aggressively.
2. **Schema evolution**: because the model strictly separates logical from physical, you can change storage without changing applications.
3. **Closed semantics**: every operation produces a relation, so operations chain cleanly.

These are why SQL has outlived every "SQL killer" predicted since 1995.

Next: integrity rules and constraints — how the database enforces correctness on top of the relational model.
