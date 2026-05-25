# 2.2 — Attributes and Keys

> Attributes describe entities. Keys uniquely identify entities. Both come in flavours that matter when you translate the ER diagram into SQL tables.

## Attributes — four flavours

Each attribute has a name, belongs to an entity, and takes values from a domain (its allowed range — e.g. an age is a non-negative integer).

### Simple (atomic)

Indivisible single-valued attributes. The most common kind.

- `Name = "John"`
- `Age = 23`

In ER notation: an oval with the attribute name.

### Composite

Built up from simpler sub-attributes that themselves have meaning.

- `Address = (House_No, Street, Suburb)`
- `Full_Name = (First, Middle, Last)`

In ER notation: an oval with sub-ovals attached.

The decision to keep an attribute composite vs. break it out depends on how you'll query it. If you need to filter by street, break out `Street`. If you only ever display the whole address, leave it composite.

### Multivalued

A single entity can hold multiple values for this attribute.

- `Degrees = {BSc, MSc, PhD}`
- `Phone_Numbers = {"555-1234", "555-5678"}`

In ER notation: an oval with **double outlines**.

Multivalued attributes don't translate directly to relational tables — every relational table cell is atomic. In SQL you handle this by creating a separate table joined by foreign key.

### Derived

Calculated from other attributes. Not stored, computed on demand.

- `Age` derived from `Birth_Date` (and today's date)
- `Total_Order_Value` derived from `quantity × unit_price` across line items

In ER notation: an oval with **dotted outlines**.

In SQL, derived attributes become *computed columns* or simply queries / views.

## Keys — the uniqueness story

A key is one or more attributes whose values **distinguish each entity from every other**. There are six terms you'll see in the literature, mostly drawing tighter and tighter circles around the same idea.

### Super key

*Any* set of attributes that uniquely identifies a tuple. Could include redundant attributes.

In a `STUDENT(Std_Id, Name, Phone)` table:
- `Std_Id` ✓
- `Phone` ✓ (assuming unique)
- `(Std_Id, Name)` ✓
- `(Std_Id, Name, Phone)` ✓

All four are super keys — each uniquely identifies students.

### Candidate key

The **minimal** super keys — you can't remove any attribute and still preserve uniqueness.

In the example: `Std_Id` and `Phone` are candidate keys. `(Std_Id, Name)` is not — drop `Name`, you still have uniqueness.

A relation can have multiple candidate keys.

### Primary key

The **one** candidate key the designer picks as the canonical identifier. It's underlined in ER diagrams.

There can be many candidate keys but only **one** primary key per relation.

Rules:
- Cannot be `NULL`.
- Must be unique.
- Should be **stable** (values don't change over the entity's lifetime).

If `Std_Id` and `Phone` are both candidate, you'd typically pick `Std_Id` — phone numbers can change, IDs typically don't.

### Composite key

A key made of two or more attributes — neither alone uniquely identifies, but their combination does.

Example: a `MARKS(Std_Id, Subject_Id, Marks)` table. Neither `Std_Id` nor `Subject_Id` alone identifies a row, but `(Std_Id, Subject_Id)` does.

### Alternate key

Every candidate key *except* the chosen primary. In the example, if `Std_Id` is primary, then `Phone` is the alternate key.

Useful when you want to enforce a second uniqueness constraint (e.g. `UNIQUE(Phone)` in SQL).

### Foreign key

A column (or set of columns) in one relation that *references* the primary key of another. This is how relationships are encoded in the relational model.

In a `COURSE(Std_Id, Course_No, Course_Name)` table, `Std_Id` is a foreign key pointing at `STUDENT.Std_Id`.

Foreign-key rules differ from primary-key rules:

| Rule | Primary key | Foreign key |
|---|---|---|
| Unique | ✅ Must be | ❌ Can have duplicates (many students can take one course) |
| NULL | ❌ Never | ✅ Allowed (e.g. orphan record before assignment) |
| References another row | n/a | ✅ Must match a real PK in the referenced relation (or be NULL) |

The third rule is **referential integrity** — covered in §2.5.

## Key constraints quick reference

| You want to say… | Use… |
|---|---|
| This column uniquely identifies rows | PRIMARY KEY |
| This other column is *also* unique, but not the canonical id | UNIQUE (≈ alternate key) |
| This column points at another table's PK | FOREIGN KEY |
| This combination of columns is unique together | PRIMARY KEY (a, b) or UNIQUE (a, b) |

In SQL these constraints are declared at table-creation time. When the design ER → SQL translation is clean, you can read the keys off the ER diagram and the SQL writes itself.

Next: how attributes and keys live inside relationships.
