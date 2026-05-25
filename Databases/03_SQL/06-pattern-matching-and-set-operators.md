# 3.6 — Pattern Matching, LIKE, and Set Operators

> `LIKE` for wildcard matching, `REGEXP` for full regular expressions, and the set operators `UNION` / `INTERSECT` / `EXCEPT` for combining results from multiple queries.

## LIKE — wildcard pattern matching

`LIKE` checks if a string matches a pattern. Two wildcards:

| Wildcard | Matches |
|---|---|
| `%` | Zero or more characters |
| `_` | Exactly one character |

### Examples

```sql
-- Names starting with 'J'
WHERE FirstName LIKE 'J%';

-- Names ending in 'son'
WHERE SecondName LIKE '%son';

-- Names containing 'ann' anywhere
WHERE FirstName LIKE '%ann%';

-- Exactly four letters
WHERE FirstName LIKE '____';

-- Starts with 'A', then any single char, then 'aron'
WHERE FirstName LIKE 'A_aron';

-- Case-sensitive (depends on collation)
WHERE FirstName LIKE 'j%';   -- matches both 'John' and 'james' in default MySQL collation
```

### Escaping wildcards

If you need to match a literal `%` or `_`:

```sql
-- Find rows containing literal '%'
WHERE Comment LIKE '%\\%%';   -- escape with backslash

-- Custom escape character
WHERE Comment LIKE '%!%%' ESCAPE '!';
```

### NOT LIKE

```sql
WHERE FirstName NOT LIKE 'J%';
```

### Performance

`LIKE 'prefix%'` can use an index. `LIKE '%suffix'` and `LIKE '%middle%'` **cannot** — they force a full scan. If you do leading-wildcard matches frequently, you need full-text search (`FULLTEXT` indexes in MySQL, or external tools like Elasticsearch).

## REGEXP — regular-expression matching

```sql
-- Names containing only letters
WHERE FirstName REGEXP '^[A-Za-z]+$';

-- Names ending with vowel + 'n'
WHERE FirstName REGEXP '[aeiou]n$';

-- Emails
WHERE Email REGEXP '^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\\.[a-zA-Z]{2,}$';
```

Standard regex syntax. Powerful but slow — always full-scan, no index usage. Use sparingly.

`RLIKE` is a MySQL synonym for `REGEXP`.

## Set operators — UNION, INTERSECT, EXCEPT

Set operators take two `SELECT` queries that produce **compatible** result sets and combine them.

### Compatibility rule

The two SELECTs must produce:
- **Same number of columns.**
- **Compatible data types** in each position.

The output uses the column names from the *first* SELECT.

### UNION — combine, drop duplicates

```sql
SELECT FirstName FROM Actors
UNION
SELECT URL       FROM DigitalAssets;
```

Returns all distinct first names + all distinct URLs in a single column. Duplicates are removed (UNION acts like DISTINCT on the combined set).

### UNION ALL — combine, keep duplicates

```sql
SELECT MaritalStatus FROM Actors
UNION ALL
SELECT Gender        FROM Actors;
```

Same as `UNION` but keeps every row including duplicates. Much faster — no dedup step. Use it when you know duplicates can't or shouldn't be removed.

### Worked example — top & bottom net worth

Find the top 2 richest actors and the bottom 2:

```sql
(SELECT CONCAT(FirstName, ' ', SecondName) AS "Actor Name"
 FROM   Actors
 ORDER  BY NetWorthInMillions DESC
 LIMIT  2)
UNION
(SELECT CONCAT(FirstName, ' ', SecondName) AS "ThisAliasIsIgnored"
 FROM   Actors
 ORDER  BY NetWorthInMillions ASC
 LIMIT  2);
```

Notes:

- Each SELECT is parenthesized — required when using `ORDER BY` or `LIMIT` inside UNION subqueries.
- The column name from the *second* SELECT is ignored. The output uses `"Actor Name"`.

### Common gotchas

**Different column counts** → error:

```sql
SELECT FirstName, Id FROM Actors
UNION
SELECT FirstName     FROM Actors;
-- ERROR: The used SELECT statements have a different number of columns
```

Fix by padding the shorter one:

```sql
SELECT FirstName, Id   FROM Actors
UNION
SELECT FirstName, NULL FROM Actors;
```

**ORDER BY in inner queries without LIMIT is often ignored** — UNION applies its own ordering. If you need an outer order, do it at the top level:

```sql
(SELECT FirstName FROM Actors)
UNION
(SELECT FirstName FROM DigitalActors)
ORDER BY 1;   -- final ordering applies to combined set
```

### INTERSECT — only rows in both

```sql
SELECT FirstName FROM Actors
INTERSECT
SELECT FirstName FROM Singers;
```

Returns names that appear in *both* tables.

> **Note**: MySQL didn't support `INTERSECT` until version 8.0.31. In older MySQL you simulate it with `INNER JOIN` or `EXISTS`. PostgreSQL, SQL Server, and Oracle all support `INTERSECT` natively.

### EXCEPT / MINUS — rows only in first

```sql
SELECT FirstName FROM Actors
EXCEPT
SELECT FirstName FROM Singers;
```

Returns names that are in `Actors` but NOT in `Singers`. Oracle calls this `MINUS`; SQL Server, PostgreSQL, and modern MySQL call it `EXCEPT`.

Simulate it in older MySQL with `LEFT JOIN ... WHERE IS NULL` or `NOT EXISTS`.

## Choosing between LIKE, REGEXP, and full-text search

| Need | Tool |
|---|---|
| Simple prefix match (`'Alex%'`) | `LIKE` — uses index |
| Containing or suffix (`'%alex%'`) | `LIKE` — full scan |
| Complex pattern (anchors, classes, quantifiers) | `REGEXP` — full scan |
| Free-text search across long text | `FULLTEXT` index + `MATCH ... AGAINST` |
| Cross-document scoring, ranking, fuzzy | External search engine (Elasticsearch, etc.) |

The general principle: do the cheapest thing that gets you the right answer. Reach for `LIKE` first, `REGEXP` only if you really need regex semantics, and full-text search when scanning every row would be too slow.

Next: ordering, paging, and DISTINCT — controlling the shape of the result set.
