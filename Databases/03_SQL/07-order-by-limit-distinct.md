# 3.7 — ORDER BY, LIMIT, OFFSET

> Three clauses that shape the result set after filtering: **ORDER BY** sorts it, **LIMIT** caps the number of rows, **OFFSET** skips a prefix. Together they're the foundation of pagination.

## ORDER BY — sorting results

```sql
SELECT FirstName, NetWorthInMillions
FROM   Actors
ORDER  BY NetWorthInMillions DESC;
```

Defaults to `ASC` (ascending). Specify `DESC` for descending.

### Multiple columns

```sql
SELECT * FROM Actors
ORDER  BY Gender ASC, NetWorthInMillions DESC;
```

Sorts by `Gender` first; within rows of the same gender, sorts by net worth descending. Multi-column ordering is essentially lexicographic — the first column dominates, and ties are broken by the next.

### Sorting by alias

Unlike WHERE, ORDER BY *can* reference SELECT aliases:

```sql
SELECT FirstName,
       YEAR(NOW()) - YEAR(DoB) AS Age
FROM   Actors
ORDER  BY Age DESC;
```

This works because by the time ORDER BY runs, the SELECT projection has already happened.

### Sorting by column position

```sql
SELECT FirstName, NetWorthInMillions
FROM   Actors
ORDER  BY 2 DESC;   -- ordered by NetWorthInMillions (the 2nd selected column)
```

Concise but fragile — if you reorder the SELECT columns, this query silently changes meaning. Prefer named columns or aliases for production code.

### NULL handling

By default:
- `ASC` — NULLs sort first (smallest).
- `DESC` — NULLs sort last (largest).

To override:

```sql
-- PostgreSQL / Oracle / standard SQL
ORDER BY DoB DESC NULLS LAST;

-- MySQL (no NULLS LAST keyword)
ORDER BY DoB IS NULL, DoB DESC;
```

## LIMIT — cap the number of rows

```sql
SELECT FirstName, NetWorthInMillions
FROM   Actors
ORDER  BY NetWorthInMillions DESC
LIMIT  5;
```

Returns at most 5 rows. **Always combine with ORDER BY** if you care which rows you get — without ORDER BY, the rows returned are whichever the DBMS happens to pick first.

### OFFSET — skip rows

```sql
SELECT * FROM Actors
ORDER  BY NetWorthInMillions DESC
LIMIT  10 OFFSET 20;
```

Skips the first 20 rows, returns the next 10. The two-argument form is equivalent:

```sql
LIMIT 20, 10;   -- offset 20, limit 10  (MySQL-specific syntax)
```

The keyword form (`LIMIT 10 OFFSET 20`) is portable; the comma form is MySQL-specific.

### Pagination pattern

```sql
-- Page N of size 20, 0-indexed
SELECT * FROM Actors
ORDER  BY Id
LIMIT  20 OFFSET (N * 20);
```

⚠️ **Caveat**: OFFSET-based pagination becomes slow on deep pages because the DBMS still scans through the offset rows just to throw them away. For large datasets, prefer **keyset pagination**:

```sql
-- After seeing the last row with Id=100, get the next page:
SELECT * FROM Actors
WHERE  Id > 100
ORDER  BY Id
LIMIT  20;
```

This is O(log n) per page (using the index) instead of O(n).

## DISTINCT — deduplicate rows

```sql
SELECT DISTINCT MaritalStatus FROM Actors;
```

Returns each unique value of `MaritalStatus` exactly once. DISTINCT operates on the *combination* of selected columns:

```sql
SELECT DISTINCT Gender, MaritalStatus FROM Actors;
-- returns distinct (Gender, MaritalStatus) pairs
```

### DISTINCT vs GROUP BY

These two queries return the same result:

```sql
-- With DISTINCT
SELECT DISTINCT Gender FROM Actors;

-- With GROUP BY
SELECT Gender FROM Actors GROUP BY Gender;
```

The DBMS may optimize them differently, but functionally they're equivalent for projection-only queries.

`GROUP BY` is more general — it lets you compute aggregates per group (next chapter). `DISTINCT` is just the projection version.

### DISTINCT and aggregates

```sql
-- Count of unique actor genders
SELECT COUNT(DISTINCT Gender) FROM Actors;
```

`COUNT(DISTINCT col)` counts unique non-null values of `col`. The most common combination of DISTINCT with aggregates.

## A composite query

Pull together everything from §3.5–3.7:

```sql
SELECT FirstName,
       SecondName,
       NetWorthInMillions,
       YEAR(NOW()) - YEAR(DoB) AS Age
FROM   Actors
WHERE  Gender = 'Female'
  AND  NetWorthInMillions > 50
ORDER  BY NetWorthInMillions DESC
LIMIT  10;
```

Read top to bottom:

1. **FROM Actors** — start with the Actors table.
2. **WHERE** — keep only women with net worth above 50M.
3. **SELECT** — project these four columns (one computed).
4. **ORDER BY** — sort by net worth, richest first.
5. **LIMIT** — take the top 10.

By the time you write 10 queries like this without thinking about the order, the rest of SQL is mostly composing more clauses into this same skeleton.

Next: aggregates and grouping.
