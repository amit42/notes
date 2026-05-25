# 2.7 — Normalization: 1NF, 2NF, 3NF, BCNF

> **Normalization** is the process of restructuring tables to eliminate redundancy and update anomalies. The result of each successive normal form is a *more decomposed* schema. Most production schemas target **3NF**; rare cases push to **BCNF**. Going further (4NF, 5NF) is usually theoretical.

## Why normalize

Normalization solves three concrete problems that plague un-normalized schemas:

| Anomaly | What goes wrong |
|---|---|
| **Insert anomaly** | Can't insert a fact because you don't have unrelated info needed for the row. |
| **Update anomaly** | Changing one fact requires updating many rows. Miss one → inconsistent data. |
| **Delete anomaly** | Deleting one fact accidentally deletes other unrelated facts. |

Every higher normal form eliminates a specific class of anomaly. Move up the ladder and your schema gets cleaner.

There are six normal forms in the theory, but in practice the four below cover ~99% of design decisions:

| NF | Adds | Removes |
|---|---|---|
| **1NF** | Each cell is atomic; no repeating groups | Multi-valued attributes |
| **2NF** | 1NF + no partial dependencies on composite PK | Redundant data tied to PK parts |
| **3NF** | 2NF + no transitive dependencies | Redundant data between non-key columns |
| **BCNF** | Stricter 3NF — every determinant is a super key | Edge cases not caught by 3NF |

## 1NF — First Normal Form

> **Rule:** Every cell holds a single atomic value. No multi-valued attributes. No repeating groups.

### Bad — violates 1NF

`STUDENT`:

| Roll_No | Name | Course |
|---|---|---|
| 101 | Michael | Databases, Operating Systems |
| 102 | Huber | Computer Networks, Data Structures |

The `Course` cell holds multiple values — not atomic.

### Fix — 1NF

| Roll_No | Name | Course |
|---|---|---|
| 101 | Michael | Databases |
| 101 | Michael | Operating Systems |
| 102 | Huber | Computer Networks |
| 102 | Huber | Data Structures |

Each cell now holds one value. The composite `(Roll_No, Course)` becomes the new primary key.

The data redundancy is obvious — Michael's name is stored twice now. That's what 2NF will fix.

## 2NF — Second Normal Form

> **Rule:** The relation is in 1NF, *and* no non-prime attribute is partially dependent on the primary key (i.e., depends only on part of a composite key).

A **non-prime attribute** is one that isn't part of any candidate key. A **partial dependency** exists when a non-prime attribute depends on only part of a composite primary key.

### Bad — violates 2NF

`STUDENT`:

| Stud_Id | Course_Id | Course_Fee |
|---|---|---|
| 1 | C1 | 1000 |
| 2 | C2 | 1500 |
| 1 | C4 | 2000 |
| 4 | C3 | 1000 |
| 4 | C1 | 1000 |

PK = `(Stud_Id, Course_Id)`. But `Course_Fee` depends only on `Course_Id`, not on `Stud_Id`. That's a partial dependency.

**Symptom**: every student enrolled in `C1` stores `Course_Fee = 1000`. If C1's fee changes, you must update many rows.

### Fix — split into two tables

```
STUDENT_COURSE(Stud_Id, Course_Id)   ← junction table
COURSE(Course_Id, Course_Fee)        ← course details
```

| Stud_Id | Course_Id |
|---|---|
| 1 | C1 |
| 2 | C2 |
| 1 | C4 |
| 4 | C3 |
| 4 | C1 |

| Course_Id | Course_Fee |
|---|---|
| C1 | 1000 |
| C2 | 1500 |
| C3 | 1000 |
| C4 | 2000 |

Now `Course_Fee` is stored exactly once per course. Change C1's fee and you update one row.

### Worked exercise — partial dependency cleanup

Starting table — `CUSTOMER_ORDER`:

| Cust_Id | Cust_Name | Order_Id | Order_Detail | Order_Category |
|---|---|---|---|---|
| 1 | Jack | 34 | Shampoo | Hygiene |
| 2 | Bruce | 22 | TV | Electronics |
| 2 | Bruce | 62 | Glasses | Clothing |
| 3 | Amanda | 84 | Shirts | Clothing |

PK = `(Cust_Id, Order_Id)`. Partial dependencies:

- `Cust_Name` depends only on `Cust_Id` → split out a `CUSTOMER` table.
- `Order_Detail`, `Order_Category` depend only on `Order_Id` → split out an `ORDERS` table.

Result — three tables in 2NF:

```
CUSTOMER(Cust_Id, Cust_Name)
ORDERS(Order_Id, Order_Detail, Order_Category)
CUSTOMER_ORDER(Cust_Id, Order_Id)   ← junction
```

## 3NF — Third Normal Form

> **Rule:** The relation is in 2NF, *and* no non-prime attribute is transitively dependent on the primary key (i.e., depends on another non-prime attribute).

A **transitive dependency**: `PK → non-key₁ → non-key₂`. The second non-key attribute really depends on the first, not on the PK.

### Bad — violates 3NF

`SCORE`:

| Std_Id | Subject_Id | Marks | Exam_Type | Total_Marks |
|---|---|---|---|---|
| 1 | CS-100 | 50 | Final | 100 |
| 2 | CS-100 | 70 | Final | 100 |
| 1 | Math-101 | 30 | Mid-term | 30 |
| 1 | PHY-100 | 10 | Practical | 30 |
| 3 | PHY-120 | 40 | Mid-term | 50 |

PK = `(Std_Id, Subject_Id)`. No partial dependencies — `Exam_Type` and `Total_Marks` depend on the whole key.

But `Total_Marks` depends on `Exam_Type` (a non-key attribute), not on the PK. A practical exam is worth 30 marks regardless of student. A final is worth 100 regardless of student. That's a transitive dependency.

**Symptom**: `Total_Marks = 100` is stored once per row where `Exam_Type = Final`. If the school changes "Final" from 100 marks to 120 marks, you must update many rows.

### Fix — extract the transitive dependency

```
EXAM(Exam_Id, Exam_Type, Total_Marks)
SCORE(Std_Id, Subject_Id, Marks, Exam_Id)
```

| Exam_Id | Exam_Type | Total_Marks |
|---|---|---|
| 1 | Final | 100 |
| 2 | Mid-term | 50 |
| 3 | Practical | 30 |

| Std_Id | Subject_Id | Marks | Exam_Id |
|---|---|---|---|
| 1 | CS-100 | 50 | 1 |
| 2 | CS-100 | 70 | 1 |
| 1 | Math-101 | 30 | 2 |
| 1 | PHY-100 | 10 | 3 |

Now changing a final's total marks updates one row.

### Worked exercise — address normalization

`CUSTOMER`:

| Cust_Id | Cust_Name | DOB | Street | City | State | Zip |
|---|---|---|---|---|---|---|
| 1 | Jack | 1996-01-13 | 777 Brockton | Abington | MA | 2351 |
| 2 | Bruce | 1995-09-22 | 3018 East Ave | Central Sq | NY | 13036 |

PK = `Cust_Id`. In 2NF — no composite key, no partial dependencies.

But `Street`, `City`, `State` all functionally depend on `Zip` (a non-key). Transitive dependency.

Fix:

```
ZIP_CODE(Zip, Street, City, State)
CUSTOMER(Cust_Id, Cust_Name, DOB, Zip)
```

Now the address details live in one place, joined to customer via `Zip`.

> **Note**: in real US addresses, `Zip → State` and `Zip → City` are fairly clean, but `Zip → Street` is *not* (multiple streets share zips). Real-world FDs need actual domain knowledge. The example is illustrative; production address normalization is more nuanced.

## BCNF — Boyce-Codd Normal Form

> **Rule:** The relation is in 3NF, *and* for every functional dependency `X → Y` in the relation, X is a super key.

Equivalent statement: there are no dependencies *from* a non-prime attribute to a prime attribute.

BCNF catches a small but real class of design flaws that 3NF misses — when a non-key column determines part of a composite key.

### Bad — in 3NF but violates BCNF

`ENROLMENT`:

| Std_Id | Subject | Professor |
|---|---|---|
| 101 | CS-100 | Eddie Jessup |
| 101 | MATH-101 | Charles Kingsfield |
| 102 | CS-100 | Robert Langdon |
| 102 | CHEM-101 | John Keating |
| 103 | CS-100 | Eddie Jessup |

Business rules:
- One student can enrol in multiple subjects.
- One professor teaches only one subject.
- One subject can have multiple professors.

PK = `(Std_Id, Subject)`. No partial dependencies (everything depends on the whole key). No transitive dependencies among non-prime attributes. So this is in 3NF.

But there's a hidden FD: **`Professor → Subject`**. Knowing the professor tells you the subject. Here `Professor` is a non-prime attribute determining `Subject`, which *is* a prime attribute. That breaks BCNF.

**Symptom**: if Eddie Jessup teaches CS-100, the pairing `(Eddie Jessup, CS-100)` is stored in every row he appears in. If we want to record that Eddie now teaches a new subject — we can't, until we have a student to enrol in it.

### Fix

```
PROFESSOR(Professor_Id, Professor, Subject)
STUDENT_PROFESSOR(Std_Id, Professor_Id)
```

| Professor_Id | Professor | Subject |
|---|---|---|
| 1 | Eddie Jessup | CS-100 |
| 2 | Charles Kingsfield | MATH-101 |
| 3 | Robert Langdon | CS-100 |
| 4 | John Keating | CHEM-101 |

| Std_Id | Professor_Id |
|---|---|
| 101 | 1 |
| 101 | 2 |
| 102 | 3 |
| 102 | 4 |
| 103 | 1 |

Now `Professor_Id → (Professor, Subject)`, both non-prime. No BCNF violation.

## When to stop normalizing

The naive answer: "go to the highest normal form that doesn't decompose the schema into uselessness."

The practical answer:

- **Always 3NF** — it's the default target for any production schema.
- **BCNF** — go here when you spot the specific BCNF-violating pattern (a non-key attribute determining part of a key).
- **4NF / 5NF** — only consider these if you've spotted *multi-valued dependencies* (4NF) or *join dependencies* (5NF), which are rare in practice.

### Denormalization is also OK

Once you've normalized, sometimes you'll *deliberately* denormalize for performance — duplicate a column to avoid a join, store a derived total, etc. **This is fine.** The discipline is:

1. Normalize first.
2. Measure where performance hurts.
3. Denormalize *intentionally* where the cost of redundancy is less than the cost of joins.

A denormalized schema designed *intentionally* from a normalized baseline is very different from a never-normalized schema. The first knows what invariants it's broken and why; the second is just chaos.

## Summary table

| NF | Test | Fix |
|---|---|---|
| 1NF | Are all cells atomic? | Break multi-valued cells into separate rows |
| 2NF | Are there non-prime attributes that depend on only part of a composite PK? | Split off into a new table keyed on that PK-subset |
| 3NF | Are there non-prime attributes that depend on other non-prime attributes? | Split off the transitive part |
| BCNF | For every FD `X → Y`, is X a super key? | Decompose so all determinants are super keys |

Now we leave design behind and head into SQL — turning these normalized schemas into something we can actually query.
