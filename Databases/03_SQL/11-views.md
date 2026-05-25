# 3.11 — Views

> A **view** is a saved SELECT that *looks like a table*. You query it just like a table; the DBMS re-runs the underlying SELECT each time. Views are how you give applications a stable interface over a changing schema, and how you enforce per-user data slicing.

## Creating a view

```sql
CREATE VIEW RichActors AS
SELECT FirstName, SecondName, NetWorthInMillions
FROM   Actors
WHERE  NetWorthInMillions > 200;
```

Now you can query it:

```sql
SELECT * FROM RichActors;
SELECT FirstName FROM RichActors WHERE SecondName = 'Hanks';
```

Each query runs the view's underlying SELECT, applies your additional filters, returns the result.

## Why views

### 1. Stable interface over a changing schema

The classic three-schema architecture in action. Suppose your `Actors` table evolves:

```sql
ALTER TABLE Actors ADD COLUMN MiddleName VARCHAR(20);
ALTER TABLE Actors ADD COLUMN PreferredPronouns VARCHAR(20);
```

If applications query the table directly, every `SELECT *` returns different columns. If applications query a view, they see the same shape regardless of what's been added.

### 2. Per-user data slicing

```sql
CREATE VIEW PublicActors AS
SELECT FirstName, SecondName, Gender
FROM   Actors;
-- doesn't expose NetWorthInMillions

GRANT SELECT ON PublicActors TO 'web_user';
REVOKE ALL ON Actors FROM 'web_user';
```

`web_user` can only see what the view exposes. Sensitive columns are hidden by design.

### 3. Encapsulating complex queries

```sql
CREATE VIEW ActorWithAssets AS
SELECT a.FirstName, a.SecondName, a.NetWorthInMillions,
       COUNT(d.Id)                AS AssetCount,
       GROUP_CONCAT(d.AssetType)  AS AssetTypes
FROM   Actors a
LEFT JOIN DigitalAssets d ON a.Id = d.ActorId
GROUP  BY a.Id, a.FirstName, a.SecondName, a.NetWorthInMillions;
```

Now the rest of the app can query a single view and ignore the join + aggregate plumbing.

## Updateable views

Some views are **updateable** — you can run `INSERT`/`UPDATE`/`DELETE` against them and the changes propagate to the base table.

Conditions for updatability (MySQL):

- The view must be derived from a **single base table** (no JOINs).
- No aggregates, DISTINCT, GROUP BY, HAVING, UNION.
- No window functions.
- No subqueries that reference the same table.

When these conditions hold:

```sql
CREATE VIEW RichActors AS
SELECT * FROM Actors WHERE NetWorthInMillions > 200;

-- These work, propagating to Actors
UPDATE RichActors SET NetWorthInMillions = 250 WHERE Id = 1;
DELETE FROM RichActors WHERE Id = 5;
INSERT INTO RichActors (FirstName, SecondName, NetWorthInMillions) VALUES ('X', 'Y', 300);
```

> **Gotcha**: you can INSERT a row into `RichActors` that **wouldn't satisfy the view's WHERE clause** (e.g., NetWorth=100). The row enters `Actors` but the view never shows it. To prevent this, add `WITH CHECK OPTION`:
>
> ```sql
> CREATE VIEW RichActors AS
> SELECT * FROM Actors WHERE NetWorthInMillions > 200
> WITH CHECK OPTION;
> -- INSERT with NetWorth=100 now errors
> ```

### LOCAL vs CASCADED CHECK OPTION

For views defined on top of other views, `CHECK OPTION` has two modes:

- `WITH LOCAL CHECK OPTION` — enforce only *this view's* WHERE clause.
- `WITH CASCADED CHECK OPTION` — enforce this view's WHERE *and* every underlying view's WHERE.

`CASCADED` is the default if you just write `WITH CHECK OPTION`.

## Managing views

```sql
-- List views in the current database
SHOW FULL TABLES WHERE Table_Type = 'VIEW';

-- See the view's definition
SHOW CREATE VIEW RichActors;

-- Modify or replace
CREATE OR REPLACE VIEW RichActors AS
SELECT FirstName, SecondName, NetWorthInMillions
FROM   Actors
WHERE  NetWorthInMillions > 300;       -- bumped threshold

-- Alter (similar but only changes the definition, not drops)
ALTER VIEW RichActors AS ...;

-- Rename (MySQL — uses RENAME TABLE)
RENAME TABLE RichActors TO TopActors;

-- Drop
DROP VIEW IF EXISTS RichActors;
```

## Materialized views — the cousin

A **view** runs its SELECT every time you query it — always up-to-date but no performance benefit.

A **materialized view** stores the result on disk and is refreshed on a schedule (or explicitly). Trades freshness for read speed.

> MySQL doesn't have native materialized views. You build them yourself with a real table plus a refresh job, or use an extension. PostgreSQL, Oracle, and SQL Server all have native support.

When to use materialized views:
- Expensive analytics queries.
- Read-heavy dashboards.
- Aggregations over large tables.

When to stick with regular views:
- Logic encapsulation (no perf benefit needed).
- Security slicing.
- Anywhere the underlying SELECT is fast.

## Don't overuse views

Views are powerful but they can become a problem:

- **Hidden complexity**: a view that joins 5 tables looks like a single read. Someone running `SELECT * FROM big_view WHERE x = 1` might generate a horrendous plan unaware.
- **Chained views** (views on views on views) make query plans hard to reason about and optimize.
- **Schema migrations** become harder when many views depend on a base table.

A rule of thumb: views are great for *encapsulating one layer of complexity*. Don't stack three layers deep. If your views start needing CTEs and window functions inside them, consider whether the application should be querying the base tables directly.

## Common patterns

```sql
-- 1. Hide sensitive columns
CREATE VIEW PublicOrders AS
SELECT Id, CustomerId, Amount, CreatedAt
FROM   Orders;
-- excludes InternalNotes, FraudFlag, etc.

-- 2. Pre-join common combinations
CREATE VIEW OrderWithCustomer AS
SELECT o.*, c.Name AS CustomerName, c.Email
FROM   Orders o
JOIN   Customers c ON o.CustomerId = c.Id;

-- 3. Active-only filter
CREATE VIEW ActiveUsers AS
SELECT * FROM Users WHERE Status = 'active' AND DeletedAt IS NULL;

-- 4. Computed summary
CREATE VIEW MonthlyRevenue AS
SELECT DATE_FORMAT(CreatedAt, '%Y-%m') AS Month,
       SUM(Amount)                      AS Revenue,
       COUNT(*)                         AS OrderCount
FROM   Orders
GROUP  BY DATE_FORMAT(CreatedAt, '%Y-%m');
```

Used judiciously, views simplify the application layer. Used carelessly, they create a maintenance liability. The trick is keeping each view simple and well-named.

Next: stored procedures and functions — moving logic into the database.
