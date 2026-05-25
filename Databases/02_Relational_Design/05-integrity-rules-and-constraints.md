# 2.5 — Integrity Rules and Constraints

> Constraints are how the database enforces correctness at write time. There are four classical ones — domain, key, entity, and referential integrity — plus a fifth (general check constraints) for everything else. The DBMS rejects writes that would violate any of them.

## Why constraints matter

In the file-based world, applications validated their own data. Every application had to re-implement "is this a valid email?", "does this product exist?", "is this quantity positive?" If one application got it wrong, the database silently held invalid data.

In the relational world, the *database itself* enforces these rules. Set them once at table-creation time; every application that writes to the table is bound by them. **Validation moves from application code to the schema.** It's also faster — the DBMS checks them efficiently as part of the write path.

## The four classical constraints

### 1. Domain constraints

> Each attribute value must come from the attribute's allowed domain (data type).

If `Age INTEGER`, you can't insert "twenty-three". If `Email VARCHAR(255)`, you can't insert a 1000-char string. If you've defined a CHECK constraint `Age BETWEEN 0 AND 150`, you can't insert -5 or 999.

Example violation:

| Std_Id | Name | Age |
|---|---|---|
| 1 | Jack | 22 |
| 2 | Jill | 25 |
| 3 | Ahmed | 19 |
| 4 | Anderson | **A** ← violates domain (Age must be integer) |

The DBMS rejects this insert.

### 2. Key constraints

> The primary key value must be unique across all tuples in the relation.

Example violation:

| Std_Id (PK) | Name | Age |
|---|---|---|
| 1 | Jack | 22 |
| 2 | Jill | 25 |
| 3 | Ahmed | 19 |
| **1** | Anderson | 21 ← violates key (Std_Id=1 already exists) |

The DBMS rejects this insert.

### 3. Entity integrity

> The primary key cannot be NULL (in whole or in part).

If the PK is a composite, *every* part of it must be non-NULL — not just at least one.

Example violation:

| Std_Id (PK) | Name | Age |
|---|---|---|
| 1 | Jack | 22 |
| 2 | Jill | 25 |
| 3 | Ahmed | 19 |
| **NULL** | Anderson | 21 ← violates entity integrity |

The DBMS rejects this insert.

### 4. Referential integrity

> A foreign key must either match an existing primary key in the referenced relation, or be NULL.

This is the constraint that wires relations together.

Example: `STUDENT(Std_Id PK, Name, Dep_No FK → DEPARTMENT)`.

`DEPARTMENT`:

| Dep_No (PK) | Dep_Name |
|---|---|
| D1 | Physics |
| D4 | Biology |
| D5 | Computer Science |
| D7 | Electrical Engineering |

Violation case 1 — inserting a STUDENT with `Dep_No = D9` when D9 doesn't exist in DEPARTMENT:

| Std_Id | Name | Dep_No |
|---|---|---|
| 1 | Jack | D1 ✓ |
| 4 | Anderson | **D9** ← violates referential integrity (no D9 in DEPARTMENT) |

The DBMS rejects this insert.

Violation case 2 — deleting a DEPARTMENT row that is still referenced by STUDENT rows:

```sql
DELETE FROM DEPARTMENT WHERE Dep_No = 'D1';
```

If any student has `Dep_No = D1`, this delete would leave them pointing at nothing — referential integrity broken.

The DBMS handles this with one of three configurable actions:

| Action | What happens on referenced-row deletion |
|---|---|
| **RESTRICT** | Reject the delete. (Default in most DBMSs.) |
| **CASCADE** | Delete the referencing rows too — chained delete. |
| **SET NULL** | Set the foreign key in referencing rows to NULL. |

Choose based on domain semantics. Deleting an order should usually CASCADE its line items (line items can't exist without an order). Deleting a department should usually RESTRICT — you want to reassign students first.

## What insert / delete / update can violate

Different DML operations can trip different constraints:

| Operation | Domain | Key | Entity | Referential |
|---|:-:|:-:|:-:|:-:|
| **INSERT** | ✅ | ✅ | ✅ | ✅ |
| **UPDATE** | ✅ | ✅ | ✅ | ✅ |
| **DELETE** | ❌ | ❌ | ❌ | ✅ |

`DELETE` can only break **referential** integrity (by removing a row that other rows reference). Inserts and updates can break anything.

## Worked examples — insert operation

Using:

```
EMPLOYEE(Name, Ssn, Bdate, Salary, Super_Ssn, Dept_Num)
  PK: Ssn
  FK: Super_Ssn → EMPLOYEE.Ssn
  FK: Dept_Num → DEPARTMENT.D_No
```

### Valid insert

```
('James Willems', '334599005', '1970-01-29', 75000, '333445555', 3)
```

`Ssn` is unique, all values are correct type, `Super_Ssn` exists in EMPLOYEE, `Dept_Num=3` exists in DEPARTMENT. **Accepted.**

### Entity integrity violation

```
('Jack Dylan', NULL, '1960-06-15', 18000, NULL, 2)
```

`Ssn = NULL` — primary key can't be NULL. **Rejected.**

### Referential integrity violation

```
('Bruce Green', '906789014', '1960-10-02', 30000, '876543214', 5)
```

`Dept_Num = 5` but no D_No=5 exists in DEPARTMENT. **Rejected.**

## Worked examples — delete operation

### Valid delete

```sql
DELETE FROM EMPLOYEE WHERE Ssn = '666884444';
```

Nobody else references this employee. **Accepted.**

### Referential integrity violation

```sql
DELETE FROM DEPARTMENT WHERE D_No = 3;
```

Multiple EMPLOYEEs have `Dept_Num = 3`. **Rejected** under RESTRICT (default). With CASCADE, those employees would be deleted too — usually not what you want.

## Worked examples — update operation

### Valid update

```sql
UPDATE EMPLOYEE SET Salary = 45000 WHERE Ssn = '888665555';
```

Salary is in the right domain, no FK or PK involved. **Accepted.**

### Referential integrity violation

```sql
UPDATE EMPLOYEE SET Dept_Num = 5 WHERE Ssn = '888665555';
```

No DEPARTMENT with `D_No = 5`. **Rejected.**

### Key integrity violation

```sql
UPDATE EMPLOYEE SET Ssn = '987654321' WHERE Ssn = '888665555';
```

`Ssn = '987654321'` is already a primary key value for another employee. **Rejected.**

## Beyond the four — CHECK constraints

In addition to domain / key / entity / referential, modern SQL supports **CHECK constraints** for arbitrary boolean conditions:

```sql
CREATE TABLE EMPLOYEE (
  Ssn       CHAR(9) PRIMARY KEY,
  Name      VARCHAR(100) NOT NULL,
  Salary    DECIMAL(10,2),
  CONSTRAINT salary_positive CHECK (Salary > 0),
  CONSTRAINT salary_max      CHECK (Salary < 1000000)
);
```

CHECK constraints are how you enforce *business rules* beyond simple type / uniqueness — minimum prices, maximum quantities, valid status codes, derived invariants.

## The principle — push constraints down

The general engineering principle: **enforce constraints as close to the data as possible**. If a rule lives in the schema, the DBMS enforces it for every writer. If it lives in *one* application, the other applications can break it. If it lives only in your head, *every* application will eventually break it.

Schemas without constraints are write-only views into chaos.

Next: functional dependencies — the theory behind why some schemas are "well-designed" and others aren't.
