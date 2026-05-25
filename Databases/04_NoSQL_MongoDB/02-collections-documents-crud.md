# 4.2 — Collections, Documents, and CRUD

> The MongoDB query API is small but expressive. Four verbs cover most of what you'll write: **insert**, **find**, **update**, **delete**. Filters are themselves JSON-shaped objects, which makes the query language feel natural.

## Collections — the rough equivalent of tables

Create one explicitly or implicitly:

```js
// Explicit
db.createCollection("users")

// Implicit — first insert into a non-existent collection creates it
db.users.insertOne({ name: "Alice" })
```

Drop:

```js
db.users.drop()
```

List:

```js
show collections
```

Collections don't enforce a schema by default. Any document can go into any collection. You'll find this freeing or terrifying depending on your background.

For controlled environments, MongoDB has **schema validation** — JSON-Schema-like rules attached to a collection:

```js
db.createCollection("users", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["name", "email"],
      properties: {
        name:  { bsonType: "string" },
        email: { bsonType: "string", pattern: "^.+@.+$" },
        age:   { bsonType: "int", minimum: 0, maximum: 150 }
      }
    }
  }
})
```

Now inserts that don't match the schema are rejected. This is a knob — slide it from "no schema" to "strict" based on the criticality of the data.

## Create — insertOne / insertMany

```js
// One document
db.users.insertOne({
  name: "Alice", age: 30, role: "engineer"
})

// Many at once
db.users.insertMany([
  { name: "Bob",     age: 25 },
  { name: "Charlie", age: 35, role: "manager" },
  { name: "Dana",    age: 28, role: "engineer", skills: ["python", "rust"] }
])
```

Notice the three documents above have different fields. That's normal.

Returns:

```js
{
  acknowledged: true,
  insertedId: ObjectId("...")        // or insertedIds for insertMany
}
```

## Read — find

```js
// All documents
db.users.find()

// With a filter
db.users.find({ role: "engineer" })

// Pretty print
db.users.find().pretty()

// Get a single document
db.users.findOne({ name: "Alice" })

// Project specific fields (like SELECT columns)
db.users.find({ role: "engineer" }, { name: 1, age: 1, _id: 0 })
//                                  └── 1 = include, 0 = exclude
```

### Query operators

Comparisons:

```js
db.users.find({ age: { $eq:  30 } })        // age == 30 (also just { age: 30 })
db.users.find({ age: { $ne:  30 } })        // age != 30
db.users.find({ age: { $gt:  25 } })        // age > 25
db.users.find({ age: { $gte: 25 } })        // age >= 25
db.users.find({ age: { $lt:  35 } })        // age < 35
db.users.find({ age: { $lte: 35 } })        // age <= 35
db.users.find({ age: { $in:  [25, 30, 35] } })   // age IN (...)
db.users.find({ age: { $nin: [25, 30] } })       // age NOT IN (...)
```

Logical:

```js
// AND is implicit when fields appear together
db.users.find({ age: { $gt: 25 }, role: "engineer" })

// Explicit operators
db.users.find({ $and: [ { age: { $gt: 25 } }, { role: "engineer" } ] })
db.users.find({ $or:  [ { role: "engineer" }, { role: "manager"  } ] })
db.users.find({ $not: { age: { $gt: 100 } } })
db.users.find({ $nor: [ { role: "engineer" }, { age: { $lt: 18 } } ] })
```

Existence and type:

```js
db.users.find({ phone: { $exists: true } })   // documents that have a phone field
db.users.find({ age:   { $type: "int" } })    // documents where age is int
```

Array operators:

```js
db.users.find({ skills: "python" })           // any element equals "python"
db.users.find({ skills: { $all: ["python", "rust"] } })
db.users.find({ skills: { $size: 2 } })       // arrays of exactly length 2
db.users.find({ "skills.0": "python" })       // first element is "python"
```

### Sorting, limiting, paging

```js
db.users.find().sort({ age: -1 })             // descending (1 = ascending)
db.users.find().sort({ role: 1, age: -1 })    // multi-field

db.users.find().limit(10)
db.users.find().skip(20).limit(10)            // page 3, page size 10
```

### count, distinct

```js
db.users.countDocuments({ role: "engineer" })
db.users.distinct("role")                     // ["engineer", "manager", ...]
```

## Update — updateOne / updateMany

The filter selects documents; the update spec describes what to change. Updates use **operators** — no naked replacement unless you really mean it.

```js
// $set — set one or more fields
db.users.updateOne(
  { name: "Alice" },
  { $set: { age: 31, lastLogin: new Date() } }
)

// $inc — increment a numeric field
db.users.updateOne({ name: "Alice" }, { $inc: { loginCount: 1 } })

// $unset — remove a field
db.users.updateOne({ name: "Alice" }, { $unset: { temporaryFlag: "" } })

// $push — append to an array
db.users.updateOne({ name: "Alice" }, { $push: { skills: "go" } })

// $pull — remove matching items from an array
db.users.updateOne({ name: "Alice" }, { $pull: { skills: "python" } })

// $addToSet — push only if not already present
db.users.updateOne({ name: "Alice" }, { $addToSet: { skills: "go" } })

// updateMany — apply to all matches
db.users.updateMany(
  { role: "engineer" },
  { $set: { department: "Engineering" } }
)
```

### Upsert

```js
db.users.updateOne(
  { name: "Eve" },
  { $set: { role: "designer" } },
  { upsert: true }     // if Eve doesn't exist, insert her
)
```

### replaceOne — full document replacement

If you really do want to replace the whole document (preserving `_id`):

```js
db.users.replaceOne(
  { name: "Alice" },
  { name: "Alice", age: 32, role: "lead engineer" }   // no $set — this is the new doc
)
```

Use sparingly. `$set` is almost always what you want.

## Delete — deleteOne / deleteMany

```js
db.users.deleteOne({ name: "Alice" })                  // delete one match
db.users.deleteMany({ role: "intern" })                // delete all matches
db.users.deleteMany({})                                // ⚠️ delete everything
```

Note `deleteMany({})` is the equivalent of `TRUNCATE TABLE` — empties the collection.

## Atomicity guarantees

By default, **a single document update is atomic**. The `$set` / `$inc` / `$push` operators are applied transactionally to one document.

Multi-document atomicity requires explicit transactions (since MongoDB 4.0):

```js
const session = db.getMongo().startSession();
session.startTransaction();
try {
  db.accounts.updateOne({ name: "Alice" }, { $inc: { balance: -100 } }, { session });
  db.accounts.updateOne({ name: "Bob"   }, { $inc: { balance:  100 } }, { session });
  session.commitTransaction();
} catch (e) {
  session.abortTransaction();
  throw e;
}
session.endSession();
```

Transactions are available, but they're more expensive in MongoDB than in PostgreSQL. The design recommendation: model your data so that **transactions usually aren't needed** — put related data in one document. When you do need them, they're there.

## Indexes

Create on a single field:

```js
db.users.createIndex({ email: 1 })          // 1 = ascending
db.users.createIndex({ email: 1 }, { unique: true })
```

Compound index:

```js
db.users.createIndex({ role: 1, age: -1 })
```

Same leftmost-prefix rule as SQL — this index supports `find({role: ...})` and `find({role: ..., age: ...})` but not `find({age: ...})` alone.

Special index types:

| Type | Purpose |
|---|---|
| `2dsphere` | Geospatial queries (GeoJSON points) |
| `text` | Full-text search |
| `hashed` | Even distribution for sharding |
| TTL | Auto-delete documents after a duration (`{ expireAfterSeconds: N }`) |

List indexes:

```js
db.users.getIndexes()
```

Drop:

```js
db.users.dropIndex("email_1")
```

## What "find" returns — cursors

`find()` returns a **cursor** — a lazy iterator over results. The DB doesn't materialize all matching documents upfront.

```js
const cur = db.users.find({ role: "engineer" });
while (cur.hasNext()) {
  const u = cur.next();
  printjson(u);
}
```

In the shell, you get a peek (first 20 by default) and can type `it` to iterate further. In drivers, you typically use `.toArray()`, `.forEach()`, or async iteration.

This is the document-store equivalent of the relational-world `SELECT` — but instead of "result set of rows", you get "result cursor of documents." Same idea, slightly different ergonomics.

Up next: replica sets — how MongoDB stays available across server failures.
