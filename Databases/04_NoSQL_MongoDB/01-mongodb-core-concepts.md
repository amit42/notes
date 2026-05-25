# 4.1 — MongoDB Core Concepts

> MongoDB is the most widely-used document database. Data is stored as **BSON** (Binary JSON) documents inside **collections** inside **databases**. The data model is schemaless — every document in a collection can have a different shape — which fits naturally with how application code models domain objects.

## The hierarchy

```
MongoDB instance
  └── Database              (e.g. "blog")
       └── Collection       (e.g. "users")
            └── Document    (one BSON object, often called a record)
                 └── Fields (key-value pairs, including nested)
```

Compared to relational:

| Relational | MongoDB |
|---|---|
| Database | Database |
| Table | Collection |
| Row | Document |
| Column | Field |
| Primary key | `_id` (auto-generated ObjectId by default) |
| Joins | Embedded documents, or `$lookup` aggregation stage |
| Schema enforced at DBMS | Schema enforced by application (or via Schema Validation) |

## Documents — the building block

A document is a self-contained JSON-shaped record. Example for a `users` collection:

```json
{
  "_id":   ObjectId("59ce6b34f48f171624840be5"),
  "name":  "Nikola",
  "blog":  "rubikscode.net",
  "age":   30,
  "location": "Beograd",
  "interests": ["coding", "writing"],
  "address": {
    "city":  "Belgrade",
    "country": "Serbia"
  }
}
```

What this is *not* doing — that a relational database would force:

- **No fixed columns.** Different users can have different fields.
- **No flat structure.** `interests` is an array. `address` is a nested object.
- **No separate join.** All the data about this user is in one document.

This is the **document model** — each document carries everything it needs.

## BSON — the storage format

The "B" in BSON stands for Binary. It's MongoDB's wire and storage format — binary-encoded JSON with extra types:

| BSON type | What it represents |
|---|---|
| `String` | UTF-8 text |
| `Int32`, `Int64`, `Double`, `Decimal128` | Numeric types |
| `Boolean` | true/false |
| `Date` | UTC date and time |
| `ObjectId` | Unique 12-byte identifier — MongoDB's default `_id` |
| `Array` | Ordered list of values (any type) |
| `Object`/`EmbeddedDocument` | Nested document |
| `Null`, `Undefined` | Absence of value |
| `Binary` | Arbitrary bytes |

JSON doesn't natively support binary, dates, or precise integers/decimals. BSON adds them.

## The `_id` field

Every MongoDB document has a unique `_id` field. If you don't supply one, MongoDB auto-generates an **ObjectId** — a 12-byte value that encodes:

```
0..3   timestamp (seconds since epoch)
4..8   random per-process value
9..11  incrementing counter
```

This makes ObjectIds:
- **Unique** across machines and processes.
- **Roughly sortable** by creation time.
- **Computable client-side** without round-tripping to the DB.

You can also use your own `_id` — any unique value of any type:

```js
db.users.insert({ _id: "alice", name: "Alice" });
```

But ObjectId is the default for a reason. Use it unless you have a specific reason not to.

## The shell — talking to MongoDB

The MongoDB shell (`mongo` legacy; `mongosh` modern) is a JavaScript REPL. Commands look like:

```js
// Switch to a database (creates it on first write)
use blog

// Create a collection (optional — implicit on first insert)
db.createCollection("users")

// Insert a document
db.users.insertOne({
  name: "Nikola",
  blog: "rubikscode.net",
  age:  30,
  location: "Beograd",
  numberofArticles: 10,
  company: "Vega IT"
})

// Read
db.users.find()
db.users.find().pretty()                                  // formatted output
db.users.find({ age: { $gt: 25 } })                       // with filter

// Update
db.users.updateOne({ name: "Nikola" }, { $set: { age: 31 } })

// Delete
db.users.deleteOne({ name: "Nikola" })

// Stats
show dbs                       // list all databases
show collections               // list collections in current DB
db.users.countDocuments()      // row count
db.users.stats()               // collection storage stats
```

The shell is JS, so you have full control flow available — variables, loops, functions:

```js
const richUsers = db.users.find({ income: { $gt: 100000 } }).toArray();
for (const u of richUsers) {
  print(`${u.name}: ${u.income}`);
}
```

## When MongoDB shines

| Use case | Why MongoDB fits |
|---|---|
| **Variable schema** | App data evolves rapidly; documents can differ without migrations |
| **Nested data** | Order with line items, post with comments — one document holds everything |
| **High read concurrency at scale** | Built for horizontal scaling via sharding |
| **Geographic data** | First-class geo types and indexes |
| **JSON-first stacks** | Direct compatibility with JS, Python dicts, Go structs |

## When MongoDB hurts

| Use case | Why relational is usually better |
|---|---|
| **Heavy multi-entity transactions** | MongoDB supports multi-doc ACID since 4.0 but cost is higher; RDBMSs are built for it |
| **Complex ad-hoc queries** | Joins, multi-table aggregates — relational still wins |
| **Strict schema enforcement** | RDBMS is built around this; MongoDB requires application discipline or schema validators |
| **Strong relational integrity** | Foreign keys, cascades, referential integrity — out of the box in RDBMS |

The right answer is rarely "MongoDB instead of Postgres" — it's "MongoDB *for some parts* alongside Postgres for others." See chapter 5 for cross-cutting decisions.

## Next

Up next: collections, documents, CRUD operations, and the query language in more detail.
