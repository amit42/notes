# 2.3 — Relationships, Cardinality, and Participation

> A relationship is an association between entities. The two constraints that make a relationship precise are **cardinality** (how many on each side) and **participation** (must they participate, or is it optional).

## Relationship — the simple case

> *"Employee John WORKS_ON Project NetLife."*

Three pieces:

- An **entity** (`Employee`)
- A **relationship type** (`WORKS_ON`)
- Another **entity** (`Project`)

In an ER diagram, the relationship is a **diamond** with lines connecting it to the participating entities.

Like entities, relationships have:

- **Relationship type** — the named pattern (e.g. `WORKS_ON`).
- **Relationship set** — all current instances of that relationship (e.g. all currently-active employee-project pairings).

## Degree — how many entity types are involved

| Degree | Name | Example |
|---|---|---|
| 1 | **Unary** (recursive) | `EMPLOYEE SUPERVISES EMPLOYEE` — same entity type, in two roles |
| 2 | **Binary** | `EMPLOYEE WORKS_ON PROJECT` — by far the most common |
| 3 | **Ternary** | `SUPPLIER SUPPLIES PART for PROJECT` — three entities all involved in one fact |

Degree-4 and higher exist but are rare. Most domains express themselves cleanly with binary relationships, sometimes with one or two ternaries.

### Unary in detail

A single entity type participates twice in the same relationship, in two roles. The classic example:

`EMPLOYEE` participates in `SUPERVISES` as both *supervisor* and *supervisee*. One row of the relationship says "employee A supervises employee B" — both rows are EMPLOYEEs.

In ER diagrams, the two lines from the entity to the diamond are labelled with the role names (`supervisor`, `supervisee`) to disambiguate.

## Cardinality — how many on each side

For a binary relationship between entity sets A and B, three flavours:

### One-to-one (1:1)

Each entity in A relates to **at most one** entity in B, and vice versa.

> An EMPLOYEE *manages* a DEPARTMENT — but each department has at most one manager, and each employee manages at most one department.

| Side | Constraint |
|---|---|
| Each EMPLOYEE | ≤ 1 DEPARTMENT |
| Each DEPARTMENT | ≤ 1 EMPLOYEE |

ER diagram: `1` labelled on both sides of the diamond.

### One-to-many (1:N)

Each entity in A relates to **many** entities in B, but each B relates to **at most one** A.

> A DEPARTMENT *has* many EMPLOYEEs — but each employee works in only one department.

| Side | Constraint |
|---|---|
| Each DEPARTMENT | many EMPLOYEEs |
| Each EMPLOYEE | ≤ 1 DEPARTMENT |

ER diagram: `1` on the DEPARTMENT side, `N` on the EMPLOYEE side.

### Many-to-many (M:N)

Each entity in A relates to **many** entities in B, and vice versa.

> An EMPLOYEE *works on* many PROJECTs, and each PROJECT has many EMPLOYEEs.

| Side | Constraint |
|---|---|
| Each EMPLOYEE | many PROJECTs |
| Each PROJECT | many EMPLOYEEs |

ER diagram: `M` and `N` on the two sides.

## Participation — must they show up?

Cardinality answers "how many?". Participation answers "must they participate at all?"

### Total (mandatory)

Every entity of this type **must** participate in at least one relationship instance.

> Every PROJECT must have at least one EMPLOYEE working on it. A project with zero employees doesn't make sense.

ER notation: **double line** from the entity to the relationship diamond.

### Partial (optional)

Entities of this type **may or may not** participate.

> An EMPLOYEE may or may not be working on a project right now. Some employees are between assignments.

ER notation: **single line** from the entity to the relationship diamond.

### Combining them

Participation is set *per side*. For a single relationship:

- `EMPLOYEE — WORKS_ON — PROJECT`
- EMPLOYEE side: **partial** (an employee can be without projects).
- PROJECT side: **total** (a project always has at least one employee).

This nuance — independent per side — is what makes ER expressive enough to capture real business rules.

## Relationship attributes

Relationships themselves can have attributes — properties that belong to the *relationship*, not to either participating entity.

Classic example: `Start_Date` on `WORKS_ON`. The date an employee started on a *specific* project. It doesn't belong on EMPLOYEE (employee can have multiple projects, each with a different start date) and it doesn't belong on PROJECT (each project has many employees, each starting on a different date).

### When can a relationship attribute be moved?

Sometimes you *can* migrate the attribute to one of the participating entities — which is cleaner because relationships with their own attributes complicate the SQL translation.

| Cardinality | Move attribute to… |
|---|---|
| 1:1 | Either side works |
| 1:N | The "many" side (`Start_Date` on `EMPLOYEE`, since each employee has exactly one department they joined) |
| M:N | **Cannot move it** — must stay on the relationship |

So `Start_Date` for `WORKS_ON` (M:N) genuinely has to live on the relationship. In SQL, this becomes a column on the *junction table* that implements the M:N relationship.

## ER → SQL translation cheat-sheet

You'll see the full mechanics in chapter 3, but here's the headline:

| ER | SQL |
|---|---|
| Strong entity | One table, primary key = the entity's key attribute |
| Weak entity | One table, composite primary key = (owner PK, partial key), with FK to owner |
| Multivalued attribute | A separate table joined by FK |
| 1:1 relationship | Foreign key on either side (usually the side with total participation) |
| 1:N relationship | Foreign key on the "many" side |
| M:N relationship | A junction table with FKs to both sides, plus any relationship attributes |
| Relationship attributes | Columns on the relevant table — junction table for M:N |

Once you have the ER diagram right, the SQL is almost mechanical. The hard part is *getting the diagram right*.
