# 3.10 — Subqueries, CTEs, EXISTS, and Correlated Queries

> A **subquery** is a SELECT nested inside another statement. It can appear in SELECT, FROM, WHERE, or HAVING. A **CTE** (Common Table Expression) is a named subquery written at the top of the statement. **Correlated subqueries** reference the outer query's columns and run once per outer row.

## Three flavours of subquery

| Position | Returns | Example |
|---|---|---|
| **Scalar** | A single value | `WHERE col = (SELECT MAX(col) FROM ...)` |
| **Column** | A list of values | `WHERE col IN (SELECT col FROM ...)` |
| **Row / Table** | A set of rows | `FROM (SELECT ...) AS sub` |

### Scalar subquery

Returns exactly one value (one row, one column). Used where SQL expects a single value.

```sql
SELECT FirstName, NetWorthInMillions
FROM   Actors
WHERE  NetWorthInMillions = (SELECT MAX(NetWorthInMillions) FROM Actors);
```

> Find the richest actor(s). The inner query computes the max once; the outer query uses it as a literal.

If the inner query returns more than one row, you get an error.

### Column subquery — IN, NOT IN

Returns one column of values, suitable for `IN`:

```sql
SELECT FirstName
FROM   Actors
WHERE  Id IN (
  SELECT ActorId FROM DigitalAssets WHERE AssetType = 'Twitter'
);
```

> Find actors who have a Twitter presence.

### Row/table subquery — derived tables

Returns a full result set. Used in `FROM`:

```sql
SELECT category, AVG(rank)
FROM (
  SELECT Gender   AS category,
         RANK() OVER (ORDER BY NetWorthInMillions DESC) AS rank
  FROM   Actors
) AS ranked
GROUP BY category;
```

The subquery is treated as a virtual table. Must be aliased (here, `ranked`).

## CTEs — `WITH` clauses

A CTE is the same as a FROM-clause subquery, but written at the top and named — making complex queries readable:

```sql
WITH
  RichActors AS (
    SELECT * FROM Actors WHERE NetWorthInMillions > 300
  ),
  TheirAssets AS (
    SELECT a.*, d.URL
    FROM   RichActors a
    LEFT JOIN DigitalAssets d ON a.Id = d.ActorId
  )
SELECT * FROM TheirAssets WHERE URL IS NOT NULL;
```

Three benefits over nested subqueries:

1. **Readable** — top-to-bottom flow instead of inside-out.
2. **Reusable** — reference the same CTE multiple times in the main query.
3. **Recursive** — CTEs support recursion (e.g., walking a hierarchy):

```sql
WITH RECURSIVE OrgChart AS (
  SELECT Id, Name, ManagerId, 0 AS Level
  FROM   Employee
  WHERE  ManagerId IS NULL          -- base case: CEO
  UNION ALL
  SELECT e.Id, e.Name, e.ManagerId, oc.Level + 1
  FROM   Employee e
  JOIN   OrgChart oc ON e.ManagerId = oc.Id   -- recursive step
)
SELECT * FROM OrgChart ORDER BY Level, Name;
```

This produces the entire org chart in one query. Without recursive CTEs you'd need application code or a stored procedure.

> **MySQL note**: recursive CTEs supported from 8.0. Earlier versions require workarounds.

## EXISTS and NOT EXISTS

`EXISTS (subquery)` returns true if the subquery yields at least one row. False otherwise.

```sql
SELECT FirstName
FROM   Actors a
WHERE  EXISTS (SELECT 1 FROM DigitalAssets d WHERE d.ActorId = a.Id);
```

> Actors with at least one digital asset.

What does the subquery actually select? Doesn't matter — `EXISTS` only checks whether *any* row would be returned. Convention: `SELECT 1`.

### EXISTS vs IN

These two queries do the same thing:

```sql
-- EXISTS form
WHERE EXISTS (SELECT 1 FROM DigitalAssets d WHERE d.ActorId = a.Id);

-- IN form
WHERE a.Id IN (SELECT ActorId FROM DigitalAssets);
```

When to prefer each:

| Form | Strengths |
|---|---|
| `EXISTS` | Often faster — DBMS can stop scanning as soon as it finds the first match. Handles NULLs predictably. |
| `IN`     | Cleaner syntax for simple cases. |

### NOT EXISTS for "find without"

```sql
SELECT FirstName
FROM   Actors a
WHERE  NOT EXISTS (
  SELECT 1 FROM DigitalAssets d WHERE d.ActorId = a.Id
);
```

> Actors with NO digital assets.

This is usually safer than `NOT IN`, which has the famous NULL trap:

```sql
-- ⚠️ If DigitalAssets has any NULL ActorIds, this returns ZERO rows
WHERE a.Id NOT IN (SELECT ActorId FROM DigitalAssets);
```

`NOT EXISTS` doesn't fall over on NULLs. **Prefer it for negative existence checks.**

## Correlated subqueries

A **correlated subquery** references columns from the outer query. It re-runs for each outer row.

```sql
SELECT FirstName, NetWorthInMillions
FROM   Actors a
WHERE  NetWorthInMillions > (
  SELECT AVG(NetWorthInMillions)
  FROM   Actors
  WHERE  Gender = a.Gender                    -- ← correlation
);
```

> Find actors whose net worth is above the average **for their gender**.

For each actor in the outer query, the DBMS:
1. Plugs in `a.Gender` to the inner query.
2. Computes the average net worth for that gender.
3. Compares the actor's net worth to it.

Performance implication: a naive correlated subquery is O(n × m). With proper indexes the DBMS can sometimes rewrite it as a join — but not always. If you have a slow query that does this, often rewriting as a join + aggregate is faster:

```sql
-- Faster: compute gender averages once, then join
WITH GenderAvg AS (
  SELECT Gender, AVG(NetWorthInMillions) AS AvgWorth
  FROM   Actors
  GROUP  BY Gender
)
SELECT a.FirstName, a.NetWorthInMillions
FROM   Actors a
JOIN   GenderAvg g ON a.Gender = g.Gender
WHERE  a.NetWorthInMillions > g.AvgWorth;
```

## ANY, ALL — quantified subqueries

```sql
-- richer than ALL female actors → richer than the richest female
WHERE NetWorthInMillions > ALL (SELECT NetWorthInMillions FROM Actors WHERE Gender = 'Female');

-- richer than ANY female actor → richer than the poorest female
WHERE NetWorthInMillions > ANY (SELECT NetWorthInMillions FROM Actors WHERE Gender = 'Female');
```

Reads like English:

- `> ALL (...)` — greater than every value.
- `> ANY (...)` — greater than at least one value.
- `= ANY (...)` is equivalent to `IN (...)`.

In practice, scalar subqueries with `MAX`/`MIN` are usually clearer than `ALL`/`ANY`.

## When to use which

| Need | Tool |
|---|---|
| Reuse the same subquery multiple times | CTE |
| Recursive walks (hierarchy, graph traversal) | Recursive CTE |
| Existence / non-existence check | EXISTS / NOT EXISTS |
| Membership in a list | IN / NOT IN (careful with NULL) |
| "Compare each row to a per-group aggregate" | Correlated subquery, often rewriteable as CTE + JOIN |
| "Treat this query result as a table" | FROM-clause subquery or CTE |

For readability, CTEs win nearly every time over nested subqueries. Reach for them as the default once your query has more than one level of nesting.

Next: views — saved queries that look like tables.
