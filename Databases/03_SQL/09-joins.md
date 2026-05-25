# 3.9 — Joins

> Joins combine rows from two tables based on a relationship between them. The four most useful are **INNER**, **LEFT**, **RIGHT**, and **CROSS** (Cartesian). Self-join and natural join are minor variations.

## Setup — two tables

We'll use `Actors` and a `DigitalAssets` table:

```sql
CREATE TABLE DigitalAssets (
  Id            INT AUTO_INCREMENT PRIMARY KEY,
  ActorId       INT,
  AssetType     ENUM('Twitter', 'Facebook', 'Instagram', 'Pinterest', 'Website'),
  LastUpdatedOn DATETIME,
  URL           VARCHAR(255),
  FOREIGN KEY (ActorId) REFERENCES Actors(Id)
);
```

Each actor can have many digital assets (Twitter, Instagram, etc.). Some actors have several. Some have none.

## INNER JOIN — matching rows only

```sql
SELECT FirstName, SecondName, AssetType, URL
FROM   Actors
INNER JOIN DigitalAssets ON Actors.Id = DigitalAssets.ActorId;
```

Returns only rows where `Actors.Id` matches `DigitalAssets.ActorId`. Actors with no digital assets are **excluded**. Digital assets with no actor are **excluded**.

Conceptually: the **intersection** based on the join key.

### USING shorthand

If the join column has the **same name** in both tables:

```sql
SELECT FirstName, AssetType, URL
FROM   Actors
INNER JOIN DigitalAssets USING (Id);
```

Only works when both columns are named `Id`. Auto-disambiguates — you can just refer to `Id` in the result, no qualification needed.

### Old-style implicit join (WHERE-based)

```sql
SELECT FirstName, AssetType, URL
FROM   Actors, DigitalAssets
WHERE  Actors.Id = DigitalAssets.ActorId;
```

Functionally identical to INNER JOIN. **Avoid for new code** — the explicit `INNER JOIN` syntax is clearer, especially with multiple joins, and impossible to accidentally turn into a cross join by forgetting the WHERE condition.

## LEFT JOIN (LEFT OUTER JOIN) — keep all from the left

```sql
SELECT FirstName, SecondName, AssetType, URL
FROM   Actors
LEFT JOIN DigitalAssets ON Actors.Id = DigitalAssets.ActorId;
```

Returns every row from `Actors`. For actors with no matching `DigitalAssets`, the asset columns are `NULL`.

Diagrammatically:

```
Actors        DigitalAssets
┌─────┐       ┌─────────────┐
│  1  │ ────▶ │ asset of #1 │
│  2  │  ╲    │ asset of #1 │
│  3  │   ╲──▶│ asset of #3 │
│  4  │   X   │ asset of #5 │   ← unmatched in DigitalAssets (lost in LEFT JOIN)
└─────┘       └─────────────┘

LEFT JOIN result:
  (1, asset of #1)
  (1, asset of #1)
  (2, NULL)          ← actor with no asset
  (3, asset of #3)
  (4, NULL)
```

### Use case — "find actors with no digital presence"

```sql
SELECT FirstName, SecondName
FROM   Actors
LEFT JOIN DigitalAssets ON Actors.Id = DigitalAssets.ActorId
WHERE  DigitalAssets.Id IS NULL;
```

The `WHERE ... IS NULL` after a LEFT JOIN is the canonical "find rows in A without a match in B" pattern.

## RIGHT JOIN (RIGHT OUTER JOIN) — keep all from the right

```sql
SELECT FirstName, AssetType, URL
FROM   Actors
RIGHT JOIN DigitalAssets ON Actors.Id = DigitalAssets.ActorId;
```

Returns every row from `DigitalAssets`. For assets with no matching actor, the actor columns are NULL.

**Identical in semantics to flipping the tables in a LEFT JOIN:**

```sql
-- Same result
SELECT FirstName, AssetType, URL
FROM   DigitalAssets
LEFT JOIN Actors ON Actors.Id = DigitalAssets.ActorId;
```

Most teams use only `LEFT JOIN` and put the "kept" table on the left. `RIGHT JOIN` is rare in production code.

## FULL OUTER JOIN — keep both sides

```sql
SELECT ...
FROM Actors
FULL OUTER JOIN DigitalAssets ON ...
```

Returns every row from both tables, with NULLs where there's no match.

> **MySQL note**: doesn't support `FULL OUTER JOIN` directly. Emulate it with a UNION of LEFT and RIGHT joins:
>
> ```sql
> SELECT ... FROM A LEFT JOIN B ON ...
> UNION
> SELECT ... FROM A RIGHT JOIN B ON ...
> ```

## CROSS JOIN — Cartesian product

```sql
SELECT FirstName, AssetType
FROM   Actors
CROSS JOIN DigitalAssets;
```

Returns every pairing of every actor with every asset — `n × m` rows. No join condition. Rarely useful directly, but it's the conceptual basis for the others: `INNER JOIN` is `CROSS JOIN` filtered by the ON condition.

You can also write a cross join with implicit syntax:

```sql
SELECT * FROM Actors, DigitalAssets;
```

— and this is exactly why the implicit syntax is dangerous. Forget the `WHERE` clause and you have a cross join across millions of rows.

## SELF JOIN — joining a table to itself

When a single table has a relationship with itself (e.g., employee → supervisor):

```sql
SELECT e.Name AS Employee, s.Name AS Supervisor
FROM   Employee e
INNER JOIN Employee s ON e.SupervisorId = s.Id;
```

The same table appears twice with different aliases — required because column names would otherwise collide.

Other use cases:
- Hierarchies (manager → employees).
- Comparing rows within the same table ("find duplicates by email").
- Time-series ("compare each row to the previous one").

## NATURAL JOIN — joining on same-named columns

```sql
SELECT FirstName, AssetType
FROM   Actors
NATURAL JOIN DigitalAssets;
```

Joins on **every column with the same name** in both tables. Implicit. Saves typing — but **avoid in production**:

- A new column added to either table can silently change query meaning.
- Different columns with the same name (e.g., `CreatedAt`) accidentally become join keys.
- Other developers reading the query can't see the join condition.

`INNER JOIN ... USING (col)` is the safer middle ground.

## Multiple joins — chain them

```sql
SELECT a.FirstName, m.Title, r.RoleName
FROM   Actors    a
INNER JOIN Roles     r ON r.ActorId   = a.Id
INNER JOIN Movies    m ON m.Id        = r.MovieId
WHERE  m.Year = 2020
ORDER  BY a.FirstName;
```

Joins compose left-to-right. The DBMS optimizer may rearrange them for performance — but the *semantics* are what you wrote.

## Common gotchas

### Forgetting the join condition → Cartesian explosion

```sql
SELECT * FROM A INNER JOIN B;
-- ⚠️ Equivalent to CROSS JOIN. n × m rows.
```

Always specify `ON` for non-natural joins.

### LEFT JOIN with WHERE accidentally filtering out NULLs

```sql
-- ⚠️ This is effectively an INNER JOIN
SELECT * FROM A
LEFT JOIN B ON A.id = B.aid
WHERE B.col = 'x';   -- excludes rows where B is NULL
```

If you want actors with assets *of type 'x'* OR no assets at all, move the condition into the ON clause:

```sql
SELECT * FROM A
LEFT JOIN B ON A.id = B.aid AND B.col = 'x';
```

The position of the condition (`ON` vs `WHERE`) changes the result of outer joins. Always think carefully.

## Quick decision tree

```
Want only matching rows from both sides?              → INNER JOIN
Want everything from A, matching from B?              → LEFT JOIN
Want everything from B, matching from A?              → RIGHT JOIN (or LEFT JOIN with tables flipped)
Want everything from both, with NULLs where no match? → FULL OUTER JOIN (or UNION of LEFT and RIGHT)
Want every pairing of A × B?                          → CROSS JOIN
Joining a table to itself?                            → SELF JOIN with aliases
```

Joins are the part of SQL that pays off the most for getting right. Practice them on a real schema.

Next: subqueries, CTEs, and correlated queries.
