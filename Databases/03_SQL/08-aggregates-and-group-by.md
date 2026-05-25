# 3.8 — Aggregates, GROUP BY, and HAVING

> Aggregates collapse many rows into one. `GROUP BY` slices the table into buckets first; the aggregate then runs once per bucket. `HAVING` filters the buckets after aggregation. These three concepts together are how SQL answers "how many / sum of / average of" questions.

## The five core aggregate functions

| Function | What it returns |
|---|---|
| `COUNT(*)` | Number of rows |
| `COUNT(col)` | Number of non-NULL values in col |
| `COUNT(DISTINCT col)` | Number of distinct non-NULL values |
| `SUM(col)` | Sum of all non-NULL values |
| `AVG(col)` | Mean of all non-NULL values |
| `MIN(col)` | Smallest non-NULL value |
| `MAX(col)` | Largest non-NULL value |

NULL handling is uniform: aggregates **ignore NULL** (except `COUNT(*)` which counts every row regardless).

### Examples — without GROUP BY

When you use an aggregate without GROUP BY, the entire table is one group:

```sql
SELECT COUNT(*) FROM Actors;
-- 21

SELECT COUNT(DISTINCT MaritalStatus) FROM Actors;
-- 3

SELECT SUM(NetWorthInMillions) FROM Actors;
-- 3850

SELECT AVG(NetWorthInMillions) FROM Actors;
-- 183.33

SELECT MIN(DoB), MAX(DoB) FROM Actors;
-- 1942-10-11 | 1997-08-10
```

The result is a single row.

## GROUP BY — bucketing rows

```sql
SELECT Gender, COUNT(*) AS HowMany
FROM   Actors
GROUP  BY Gender;
```

Output:

| Gender | HowMany |
|---|---|
| Female | 11 |
| Male | 9 |
| Transgender | 1 |

The DBMS:
1. Reads all rows.
2. Buckets them by `Gender`.
3. Runs `COUNT(*)` per bucket.
4. Returns one row per bucket.

### Grouping by multiple columns

```sql
SELECT Gender, MaritalStatus, COUNT(*) AS HowMany
FROM   Actors
GROUP  BY Gender, MaritalStatus;
```

Now bucketing is by every distinct `(Gender, MaritalStatus)` pair.

### The cardinal rule of GROUP BY

> Every column in `SELECT` must either appear in `GROUP BY` or be inside an aggregate function.

```sql
-- ✅ Legal — Gender is in GROUP BY, COUNT is an aggregate
SELECT Gender, COUNT(*) FROM Actors GROUP BY Gender;

-- ❌ Illegal in strict mode — FirstName is neither grouped nor aggregated
SELECT Gender, FirstName, COUNT(*) FROM Actors GROUP BY Gender;
```

If you want a representative non-grouped value, use an aggregate: `MIN(FirstName)`, `MAX(FirstName)`, or `GROUP_CONCAT(FirstName)`.

> **MySQL caveat**: MySQL's default `ONLY_FULL_GROUP_BY` mode in 5.7+ enforces this strictly. Earlier MySQL would silently pick *some* value, which led to bizarre bugs. Always run with strict mode on.

## HAVING — filter the buckets

`WHERE` filters rows *before* grouping. `HAVING` filters buckets *after* grouping.

```sql
-- Genders with more than 5 actors
SELECT Gender, COUNT(*) AS HowMany
FROM   Actors
GROUP  BY Gender
HAVING COUNT(*) > 5;
```

You **cannot** use aggregates in WHERE — they don't exist yet:

```sql
-- ❌ Error
SELECT Gender FROM Actors WHERE COUNT(*) > 5 GROUP BY Gender;

-- ✅ Correct
SELECT Gender FROM Actors GROUP BY Gender HAVING COUNT(*) > 5;
```

WHERE limits which rows go into the buckets; HAVING limits which buckets come out.

## Execution order — putting it together

This is the **logical execution order** the DBMS uses:

```
1. FROM     — pick the source table(s)
2. WHERE    — filter rows
3. GROUP BY — bucket the surviving rows
4. HAVING   — filter the buckets
5. SELECT   — project columns (+ compute aggregates)
6. ORDER BY — sort the result
7. LIMIT    — cap the result
```

Knowing this saves you from a hundred confusing error messages.

### Worked example — combining all clauses

> Find the average net worth per gender, but only for genders that have at least 3 actors. Show the richest gender first.

```sql
SELECT Gender,
       COUNT(*)              AS HowMany,
       AVG(NetWorthInMillions) AS AvgWorth
FROM   Actors
WHERE  DoB > '1950-01-01'      -- 2: filter
GROUP  BY Gender                -- 3: bucket
HAVING COUNT(*) >= 3            -- 4: filter buckets
ORDER  BY AvgWorth DESC         -- 6: sort
LIMIT  10;                      -- 7: cap
```

Reading it like the DBMS does — actors → born after 1950 → bucketed by gender → only buckets with ≥3 → project columns + averages → sort → top 10.

## Aggregate functions in detail

### COUNT — the subtle distinctions

```sql
COUNT(*)              -- counts all rows including NULLs
COUNT(col)            -- counts only rows where col is NOT NULL
COUNT(DISTINCT col)   -- counts distinct non-NULL values
COUNT(1)              -- identical to COUNT(*); just a convention
```

`COUNT(*)` is the canonical "how many rows". Use it.

### SUM and AVG over a filtered subset

You can use `CASE` to aggregate conditionally:

```sql
SELECT
  Gender,
  COUNT(*)                                                  AS Total,
  COUNT(CASE WHEN NetWorthInMillions > 100 THEN 1 END)     AS HighWorthCount,
  SUM(CASE WHEN MaritalStatus = 'Married' THEN NetWorthInMillions
           ELSE 0 END)                                       AS MarriedSum
FROM Actors
GROUP BY Gender;
```

This is the SQL equivalent of `WHERE`-inside-aggregate. Modern SQL also offers `FILTER (WHERE …)`:

```sql
COUNT(*) FILTER (WHERE NetWorthInMillions > 100)
```

PostgreSQL supports it; MySQL does not (use CASE).

### GROUP_CONCAT — string aggregation

```sql
SELECT Gender, GROUP_CONCAT(FirstName ORDER BY FirstName) AS Names
FROM   Actors
GROUP  BY Gender;
```

Output:

| Gender | Names |
|---|---|
| Female | Angelina,Jennifer,Kim,Kylie,Natalie |
| Male | Brad,Johnny,Robert,Shahrukh,Tom |

Standard-SQL name is `STRING_AGG`. MySQL uses `GROUP_CONCAT`, PostgreSQL has both. Useful for collapsing a group into a single delimited string — but watch out for the default 1024-character length limit in MySQL (configurable).

## Quick reference

```sql
-- "How many ___ ?" → COUNT(*) GROUP BY ___
SELECT col, COUNT(*) FROM t GROUP BY col;

-- "How many distinct ___ ?" → COUNT(DISTINCT ___)
SELECT COUNT(DISTINCT col) FROM t;

-- "Average ___ per ___ ?" → AVG GROUP BY
SELECT cat, AVG(amount) FROM t GROUP BY cat;

-- "Top N ___ by ___" → ORDER BY DESC LIMIT N
SELECT * FROM t ORDER BY amount DESC LIMIT N;

-- "Categories with at least N ___ ?" → GROUP BY ... HAVING COUNT(*) >= N
SELECT cat, COUNT(*) FROM t GROUP BY cat HAVING COUNT(*) >= N;
```

These five patterns cover ~80% of analytical queries.

Next: joins — combining data across tables.
