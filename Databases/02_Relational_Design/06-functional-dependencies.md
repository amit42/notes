# 2.6 — Functional Dependencies

> A **functional dependency** is the formal way of saying "knowing X tells you Y". The theory is small (three axioms cover it) but it's the foundation that normalization is built on.

## The definition

For a relation R with attributes X and Y:

> **X → Y** means: for any two tuples that agree on X, they must also agree on Y.

In other words, the value of X **functionally determines** the value of Y. If you know the value of X, you can look up the unique Y.

Notation:
- X is called the **determinant** (left side).
- Y is called the **dependent** (right side).

## A concrete example

`STUDENT(Student_Id, Name, Age)`:

| Student_Id | Name | Age |
|---|---|---|
| 1 | Spencer | 22 |
| 2 | Tony | 20 |
| 3 | Mark | 23 |
| 4 | Elyse | 21 |

`Student_Id` is the primary key — unique for each student. So:

- **Student_Id → Name** (knowing the ID, you know the name)
- **Student_Id → Age** (knowing the ID, you know the age)

You could also write these together as **Student_Id → {Name, Age}**.

## Why we care

Functional dependencies are how we **detect bad schema design**.

A well-designed relation has each non-key attribute fully dependent on the primary key — and nothing else. When other dependencies sneak in, you get **redundancy** and **anomalies**:

- **Insertion anomaly** — you can't insert a fact because you don't have the unrelated information needed to fill the row.
- **Update anomaly** — to change one fact, you have to update many rows. Miss one and the data is inconsistent.
- **Deletion anomaly** — deleting one fact accidentally deletes another unrelated one.

Normalization (next section) is the process of *finding* the bad FDs and *splitting* relations to eliminate them.

## Armstrong's Axioms — the three primary rules

Devised by William W. Armstrong in 1974, these three rules let you derive *all* functional dependencies that follow from a given set. Notation: `XY` means the union of attribute sets X and Y.

### 1. Reflexivity

> If **Y ⊆ X**, then **X → Y**.

If Y is a subset of X, then X obviously determines Y — because Y *is part of* X.

Example: `Address` is composed of `(House_No, Street, State)`. Therefore `Address → House_No` (knowing the address, you know the house number, because the house number is part of the address).

### 2. Augmentation (and partial dependency)

> If **X → Y**, then **XZ → YZ** for any attribute set Z.

If X determines Y, then adding the same extra attribute Z to both sides preserves the determination.

In practice, this axiom is used to talk about **partial dependencies** — a problem in schema design where a non-key attribute depends on only *part* of a composite primary key, not the whole thing.

Example (bad schema):

| Std_Id | Course_Id | Name | Address | Age | Grade | Date_Completed |
|---|---|---|---|---|---|---|
| 1 | CS-100 | Bob | 777 Brockton, Abington MA | 22 | A- | 2019-10-09 |
| 1 | PHY-101 | Bob | 777 Brockton, Abington MA | 22 | C- | 2019-10-10 |
| 2 | CS-100 | Jack | 19 Memorial, Avon MA | 30 | B+ | 2019-10-12 |

Primary key is `(Std_Id, Course_Id)` — but `Name`, `Address`, `Age` only depend on `Std_Id`, not on the whole key. That's a partial dependency.

Consequence: Bob's name and address are stored multiple times. If Bob moves, you have to update every row. Miss one and Bob has two different addresses in the database.

**Fix**: split the relation. (We'll see this formalised as **2NF** in the next chapter.)

### 3. Transitivity (and transitive dependency)

> If **X → Y** and **Y → Z**, then **X → Z**.

Determination chains together. If X uniquely determines Y, and Y uniquely determines Z, then knowing X gets you Z indirectly.

In practice, this axiom is used to talk about **transitive dependencies** — a problem where a non-key attribute depends on another non-key attribute, rather than directly on the primary key.

Example (bad schema):

| Std_Id | Std_Name | Address | Age | Prog_Id | Prog_Name |
|---|---|---|---|---|---|
| 1 | Bob | 777 Brockton | 22 | CS-200 | Intro to Programming |
| 1 | Bob | 777 Brockton | 22 | PHY-100 | Modern Physics |
| 2 | Jack | 19 Memorial | 20 | CS-300 | Advanced Programming |

PK is `(Std_Id, Prog_Id)`. But `Prog_Name` depends on `Prog_Id` (a non-key attribute), not on the primary key. So we have:

```
(Std_Id, Prog_Id) → Prog_Id → Prog_Name
```

That's a transitive dependency. Consequence: `Prog_Name = "Intro to Programming"` appears in every row for every student in that program. Change the program's name and you have to update many rows.

**Fix**: split the relation. (Formalised as **3NF**.)

## Three additional derived rules (handy in practice)

These follow from the axioms but are useful as shortcuts:

| Rule | Statement |
|---|---|
| **Union** | If X → Y and X → Z, then X → YZ |
| **Decomposition** | If X → YZ, then X → Y and X → Z |
| **Pseudotransitivity** | If X → Y and WY → Z, then WX → Z |

## Dependency diagrams

A **dependency diagram** maps every FD in a non-normalized table, with arrows showing which attribute determines which. It's the visual tool for spotting partial and transitive dependencies before normalizing.

Example: `EMPLOYEE_PROJECT(Emp_No, Emp_Name, Project_No, Proj_Name, Dept_No, Dept_Name)`

Arrows:

```
PK = (Emp_No, Project_No)

(Emp_No, Project_No) → Emp_Name        ← partial: only depends on Emp_No
(Emp_No, Project_No) → Project_No → Proj_Name ← partial: only depends on Project_No
(Emp_No, Project_No) → Emp_No → Dept_No → Dept_Name ← partial AND transitive
```

You'd read this and immediately decompose:

```
EMPLOYEE(Emp_No, Emp_Name, Dept_No)
DEPARTMENT(Dept_No, Dept_Name)
PROJECT(Project_No, Proj_Name)
EMPLOYEE_PROJECT(Emp_No, Project_No)
```

— four relations, no partial or transitive dependencies. Each fact lives in one place.

## The workflow

1. **List every functional dependency** you can identify in the relation.
2. **Identify primary key candidates** — these are the *full determinants*.
3. **Spot partial dependencies** — non-prime attributes that depend on only part of a composite PK. (Apply 2NF.)
4. **Spot transitive dependencies** — non-prime attributes that depend on other non-prime attributes. (Apply 3NF.)
5. **Decompose** as needed.

The next section turns this into a procedure: the normal forms.
