# 2.1 — The Entity-Relationship (ER) Model

> The ER model is the language used to design databases **before** you commit to SQL. It's high-level and abstract: you talk about *things* (entities) and *connections between things* (relationships). The ER diagram is the artefact that comes out of this thinking and that you then translate into tables.

## Why ER first, SQL second

You *could* go straight from a list of requirements to `CREATE TABLE` statements. People do it. The result is usually a mess — tables that don't quite reflect the domain, missing relationships, repeated data.

ER modeling separates two concerns:

1. **What is the domain?** What things exist? How do they relate?
2. **How do we encode that?** Tables, columns, foreign keys.

Get the first right and the second mostly falls out. Skip the first and you'll be rewriting your schema for years.

## The three core concepts

| Concept | What it represents | ER notation |
|---|---|---|
| **Entity** | A real-world thing with independent existence. | Rectangle |
| **Attribute** | A property of an entity. | Oval |
| **Relationship** | An association between entities. | Diamond |

That's it. Everything else is decoration on these three.

## Entities, entity sets, entity types

Three terms that sound similar but mean different things:

- **Entity** — one specific real-world thing. *"This employee, John, who is 23 and works in marketing."*
- **Entity type** — a category of entities with the same attributes. *"EMPLOYEE — has a name, an age, a department."*
- **Entity set** — the collection of all current entities of a type. *"All 247 employees currently at the company."*

In ER diagrams, the **entity type** is drawn — a rectangle labelled `EMPLOYEE`. The set is implied (every entity of that type, *now*).

Entities can be:

- **Physical**: a car, a building, a student.
- **Conceptual**: a course, a job, a reservation, a transaction.

If you can name it and reason about it independently of other things, it's an entity.

## Strong vs. weak entities

**Strong entity** — has its own unique identifier (a key attribute) that distinguishes any one instance from any other. Most entities you'll model are strong.

**Weak entity** — *cannot be uniquely identified by its own attributes alone*. It needs the key of another entity (its *owner*) to be identifiable.

Classic example: a `DEPENDENT` of an employee. Two employees might both have a dependent named "Sam, born 2010". To identify a specific dependent you need *both* the dependent's name *and* which employee owns them.

Characteristics of a weak entity:

1. **No key of its own** — only a *partial key* (unique among siblings under the same owner).
2. **Total participation** in its identifying relationship — a weak entity literally cannot exist without its owner.
3. **Drawn with double-lined boxes** in ER diagrams; the identifying relationship is also drawn with double diamonds.

When in doubt: if you can imagine the entity existing without anything else, it's strong. If its existence is bound to another entity (and the relationship is part of its identity), it's weak.

## A worked example — the COMPANY database

A simple but rich enough domain to demonstrate every concept in this chapter.

**Requirements:**

- Several **departments**. Each has a unique number, a name, a location, and a managing employee.
- A department controls several **projects**. Each project has a unique name, unique number, and budget.
- Each **employee** has a name, ID number, address, salary, birthdate. They're assigned to one department and can work on several projects. We need their start date *per project*. We also know their direct supervisor.
- We track **dependents** of each employee — name, birth date, relationship to the employee.

Entities: `EMPLOYEE`, `DEPARTMENT`, `PROJECT`, `DEPENDENT`.

Of those, `DEPENDENT` is **weak** — its existence depends on the employee that owns it.

Relationships:
- `WORKS_FOR` (EMPLOYEE → DEPARTMENT) — many employees, one department.
- `MANAGES` (EMPLOYEE → DEPARTMENT) — one manager per department.
- `CONTROLS` (DEPARTMENT → PROJECT) — one department, many projects.
- `WORKS_ON` (EMPLOYEE → PROJECT) — many-to-many, with `Start_Date` as a relationship attribute.
- `SUPERVISES` (EMPLOYEE → EMPLOYEE) — recursive ("unary") relationship.
- `DEPENDS_ON` (DEPENDENT → EMPLOYEE) — identifying relationship for the weak entity.

This domain reappears throughout the next chapters as the running example.

## The design process — what you actually do

1. **Read the requirements carefully** — typically 1–2 pages of prose.
2. **Underline the nouns** — these are entity candidates.
3. **Underline the verbs / verb-phrases** — these are relationship candidates.
4. **For each candidate noun, ask: is this independent? Does it have a unique identifier?** If yes → strong entity. If it depends on another → weak entity. If it's just a property of another → it's an attribute, not an entity.
5. **For each candidate relationship, ask: what's the cardinality? Is participation total or partial?** (Covered in §2.3.)
6. **Draw the diagram.** Even rough boxes-and-arrows on paper.
7. **Walk through every requirement** and check the diagram captures it.

The next sections cover the building blocks in detail: attributes (§2.2), relationships and cardinality (§2.3). Once those are clear, the diagram practically writes itself.
