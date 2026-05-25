# 1.4 — The Three-Schema Architecture & Data Independence

> The DBMS separates **what the user sees** from **how the database is structured** from **how it's stored on disk**. Three schemas, three layers of insulation. The point: change one layer without breaking the others.

## The three layers

```
  ┌───────────────────────────────┐
  │  External schema(s)           │  ← what the user / app sees
  │  (views, role-specific data)  │     "Sales sees sales data"
  └───────────────┬───────────────┘
                  │
  ┌───────────────▼───────────────┐
  │  Conceptual schema            │  ← the full logical structure
  │  (tables, columns, FKs)       │     "These are all the entities"
  └───────────────┬───────────────┘
                  │
  ┌───────────────▼───────────────┐
  │  Internal schema              │  ← how it's stored physically
  │  (files, pages, indexes)      │     "B-tree on column X, sorted by Y"
  └───────────────────────────────┘
```

### 1. External schema — the user view

What an individual user or application sees. A "view" of the database tailored to that user's role. Hides everything else.

A salesperson's external schema might only expose `Customer`, `Order`, `Product` — never `Payroll`. Multiple external schemas exist over the same database, one per user role.

### 2. Conceptual schema — the logical model

The full design of the database — every table, every column, every constraint, every relationship. **Defined once** (per database) and shared.

This is what most database developers actually work with — it's the relational schema, the ER diagram, the SQL `CREATE TABLE` statements.

### 3. Internal schema — the physical model

How the conceptual schema is realised on storage. Page sizes, block layouts, index structures (B-trees, hash indexes, bitmap indexes), data file organization. This is the storage engine's territory.

## Worked analogy — visiting a website

| Three-schema layer | Web analogue |
|---|---|
| External | The web page in your browser. You see what's rendered for you. |
| Conceptual | The application server. It knows the full data model and decides what to send you. |
| Internal | The database on disk. The actual bytes in the actual files. |

You never touch the database directly. You never even touch the application server directly — you talk to it via HTTP. Layers of abstraction.

## Why three schemas? Data independence.

The whole point of separating these layers is **data independence** — the ability to change one layer without forcing changes in another. Two flavours:

### Logical data independence

Change the **conceptual schema** without changing **external schemas** (and therefore without rewriting applications).

Examples:
- Add a new column → existing views unaffected.
- Add a new table → unrelated views unaffected.
- Reorganize relationships → if views still resolve to the same projections, applications keep working.

**Hard to achieve** in practice, because applications often depend on column ordering, exact column names, or specific relationships. But it's the *goal*.

### Physical data independence

Change the **internal schema** without changing the **conceptual schema**.

Examples:
- Add an index → query results are the same, queries just run faster.
- Move from row-store to column-store → SQL still works.
- Change page sizes → invisible.
- Migrate to SSD → invisible.

**Mostly achieved** in practice. Storage engines change all the time without rewriting applications.

## How well does this work in reality?

| Flavour | Theory | Reality |
|---|---|---|
| Physical independence | Should work invisibly | ✅ Mostly does |
| Logical independence | Should work invisibly | ⚠️ Works partially. Apps often break on schema changes because they hard-code assumptions. |

The lesson: **physical independence is largely free**; logical independence has to be *designed in* — through stable APIs, careful view contracts, and forward-compatible schema changes.

## The architecture as a design discipline

The three-schema architecture isn't just a description of what DBMSs *do*. It's a discipline for designing data systems:

- **Don't let applications query the physical storage.** Always go through the conceptual schema (tables, views).
- **Don't let applications depend on the full conceptual schema.** Expose minimal external schemas (views) so applications break less when the conceptual schema evolves.
- **Refactor the internal schema freely** to optimize performance — applications shouldn't care.

These principles are why microservices that own their own databases can evolve independently — they exposed a stable external schema (the API), kept their conceptual schema private, and refactored the internal schema as needed.

Up next: relational vs. non-relational — the choice that defines most of modern database architecture.
