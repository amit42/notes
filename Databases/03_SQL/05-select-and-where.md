# 3.5 — SELECT and WHERE

> SELECT is the workhorse of SQL — every read goes through it. The base form is `SELECT columns FROM table WHERE condition`. Everything else (joins, aggregates, ordering, paging) layers on top.

## The basic form

```sql
SELECT FirstName, SecondName, NetWorthInMillions
FROM   Actors
WHERE  Gender = 'Female';
```

Three clauses:

| Clause | Purpose |
|---|---|
| `SELECT` | Which columns to return |
| `FROM` | Which table(s) to read from |
| `WHERE` | Which rows to include |

## Selecting columns

### All columns

```sql
SELECT * FROM Actors;
```

The `*` returns every column. Easy in interactive querying, but **avoid in production code** — schema changes silently change what your application receives.

### Specific columns

```sql
SELECT FirstName, SecondName FROM Actors;
```

Faster, more readable, and resilient to schema changes.

### Column aliases

```sql
SELECT FirstName AS first, NetWorthInMillions AS worth
FROM   Actors;
```

The `AS` keyword renames a column in the output. Handy for cleaner column names in reports, or for distinguishing same-named columns in joins.

### Expressions in SELECT

```sql
SELECT CONCAT(FirstName, ' ', SecondName) AS FullName,
       YEAR(NOW()) - YEAR(DoB)            AS Age,
       NetWorthInMillions * 1000000       AS NetWorthDollars
FROM   Actors;
```

Anything that resolves to a value can appear in SELECT: column refs, arithmetic, function calls, conditional expressions.

### DISTINCT — deduplicate

```sql
SELECT DISTINCT MaritalStatus FROM Actors;
```

Removes duplicate rows from the result. Returns each unique value of `MaritalStatus` exactly once.

`DISTINCT` works on the *whole* row of selected columns:

```sql
SELECT DISTINCT Gender, MaritalStatus FROM Actors;
-- → distinct (Gender, MaritalStatus) pairs
```

## The WHERE clause — filtering rows

Without `WHERE`, you get every row. With `WHERE`, you get only rows where the condition is true.

```sql
SELECT FirstName, SecondName
FROM   Actors
WHERE  NetWorthInMillions > 100;
```

### Comparison operators

| Operator | Meaning |
|---|---|
| `=` | Equal |
| `<>` or `!=` | Not equal |
| `<`, `<=`, `>`, `>=` | Standard inequalities |
| `BETWEEN x AND y` | Inclusive range |
| `IN (v1, v2, ...)` | Match any of the values |
| `LIKE` | Pattern match (see §3.6) |
| `IS NULL`, `IS NOT NULL` | NULL test |

### Multiple conditions

Combine with `AND`, `OR`, `NOT`. Use parentheses for precedence:

```sql
SELECT FirstName
FROM   Actors
WHERE  NetWorthInMillions > 100
  AND  Gender = 'Female';

-- with parentheses for clarity
WHERE  (Gender = 'Female' AND MaritalStatus = 'Single')
   OR  (Gender = 'Male'   AND NetWorthInMillions > 500);
```

`AND` binds tighter than `OR`. When in doubt, parenthesize.

### NULL is special

```sql
-- Wrong — never returns rows even if DoB is NULL
WHERE DoB = NULL;

-- Right
WHERE DoB IS NULL;
WHERE DoB IS NOT NULL;
```

`NULL` is not a value — it's the absence of one. Comparing to it with `=` always yields `UNKNOWN`, which is treated like FALSE for filtering.

### BETWEEN — inclusive range

```sql
WHERE NetWorthInMillions BETWEEN 100 AND 500;
-- equivalent to:
WHERE NetWorthInMillions >= 100 AND NetWorthInMillions <= 500;
```

`NOT BETWEEN` works as expected.

### IN — match any in a set

```sql
WHERE Country IN ('US', 'UK', 'India');
-- equivalent to:
WHERE Country = 'US' OR Country = 'UK' OR Country = 'India';
```

`NOT IN` works as expected — but be careful with NULLs in the list:

```sql
WHERE Country NOT IN ('US', 'UK', NULL);  -- ⚠️ Always FALSE because of NULL
```

This is one of the trickiest NULL gotchas. Strip NULLs from the IN list before applying NOT.

## The order SQL actually executes

When you read SQL top to bottom, it looks like:

```sql
SELECT   ...        -- 1
FROM     ...        -- 2
WHERE    ...        -- 3
```

But the DBMS executes it in this order:

```
1. FROM   ← identify the source table(s)
2. WHERE  ← filter rows
3. SELECT ← project columns and compute expressions
```

This matters because:

- You **can** use column expressions in `WHERE` from the FROM tables.
- You **cannot** use SELECT-clause aliases in `WHERE` (alias doesn't exist yet at WHERE time):

```sql
-- ⚠️ Error in most DBMSs
SELECT YEAR(NOW()) - YEAR(DoB) AS Age
FROM   Actors
WHERE  Age > 40;          -- Age alias doesn't exist yet

-- ✅ Correct
SELECT YEAR(NOW()) - YEAR(DoB) AS Age
FROM   Actors
WHERE  YEAR(NOW()) - YEAR(DoB) > 40;
```

`ORDER BY` (covered later) is the one place aliases *do* work, because by that point projection is done.

## Worked examples — Actors database

```sql
-- All actresses
SELECT * FROM Actors WHERE Gender = 'Female';

-- Specific names and net worth
SELECT FirstName, SecondName, NetWorthInMillions
FROM   Actors
WHERE  NetWorthInMillions > 200;

-- Date filter
SELECT FirstName
FROM   Actors
WHERE  DoB BETWEEN '1960-01-01' AND '1980-12-31';

-- Combined
SELECT FirstName, SecondName, NetWorthInMillions
FROM   Actors
WHERE  Gender = 'Female'
  AND  MaritalStatus IN ('Single', 'Divorced')
  AND  NetWorthInMillions > 100;
```

Read each query: "give me these columns, from this table, where these conditions hold."

Next: the special operators — `LIKE`, pattern matching, fuzzy text search.
