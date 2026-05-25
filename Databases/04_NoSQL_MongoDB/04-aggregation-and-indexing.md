# 4.4 — Aggregation Pipelines and Indexing

> The **aggregation pipeline** is MongoDB's answer to GROUP BY + JOIN + complex transformation. You pass documents through a sequence of stages, each transforming the stream. Once you grok it, you can express most analytical queries that you'd write in SQL.

## The pipeline mental model

```
Input:    [doc1, doc2, doc3, ...]
            │
            ▼
   ┌────────────────┐
   │   $match       │  filter — like WHERE
   └────────┬───────┘
            ▼
   ┌────────────────┐
   │   $group       │  bucket + aggregate — like GROUP BY
   └────────┬───────┘
            ▼
   ┌────────────────┐
   │   $sort        │  sort — like ORDER BY
   └────────┬───────┘
            ▼
   ┌────────────────┐
   │   $limit       │  cap — like LIMIT
   └────────┬───────┘
            ▼
Output:   [agg1, agg2, ...]
```

Each stage takes documents in, produces documents out. The shape of "document" changes through the pipeline.

## A first example

> Count users per location, then return locations with more than 1 user, sorted by count descending.

```js
db.users.aggregate([
  { $group: { _id: "$location", count: { $sum: 1 } } },
  { $match: { count: { $gt: 1 } } },
  { $sort:  { count: -1 } }
])
```

SQL equivalent:

```sql
SELECT location, COUNT(*) AS count
FROM   users
GROUP  BY location
HAVING COUNT(*) > 1
ORDER  BY count DESC;
```

Two structural differences:
1. Each stage is its own object in an array — explicit pipeline.
2. The `_id` field of `$group` is the grouping key (here, `location`).

## The most useful stages

### `$match` — filter (like WHERE)

```js
{ $match: { age: { $gt: 25 }, role: "engineer" } }
```

Uses the same query operators as `find()` — `$eq`, `$gt`, `$in`, `$regex`, etc.

**Best practice**: put `$match` as early as possible in the pipeline so the rest of the stages operate on fewer documents.

### `$project` — shape the output (like SELECT)

```js
{
  $project: {
    name: 1,
    age:  1,
    fullName: { $concat: ["$firstName", " ", "$lastName"] },
    _id:  0
  }
}
```

`1` includes a field, `0` excludes. Expressions like `$concat`, `$add`, `$cond` can compute new fields.

### `$group` — bucket and aggregate (like GROUP BY)

```js
{
  $group: {
    _id:       "$category",            // grouping key
    total:     { $sum: "$amount" },    // SUM(amount)
    average:   { $avg: "$amount" },    // AVG(amount)
    maximum:   { $max: "$amount" },    // MAX(amount)
    count:     { $sum: 1 },            // COUNT(*)
    names:     { $push: "$name" }      // GROUP_CONCAT-ish — array of names
  }
}
```

For total counts across the whole collection, group by a constant:

```js
{ $group: { _id: null, total: { $sum: 1 } } }
```

### `$sort` (like ORDER BY)

```js
{ $sort: { count: -1, name: 1 } }      // -1 desc, 1 asc
```

### `$limit`, `$skip`

```js
{ $limit: 10 }
{ $skip:  20 }
```

### `$lookup` — joins between collections

```js
db.orders.aggregate([
  {
    $lookup: {
      from:         "users",
      localField:   "user_id",
      foreignField: "_id",
      as:           "user"
    }
  }
])
```

This adds a `user` field to each order document, containing an array of matching users (usually one).

`$lookup` is the document-store equivalent of `LEFT JOIN`. It's slower than relational joins (cross-collection access in the document model is expensive by design), so use sparingly — usually if you find yourself doing many `$lookup`s, the data should have been embedded.

### `$unwind` — flatten arrays

```js
// One doc per array element
{ $unwind: "$tags" }
```

Useful before grouping by an array element.

### `$out` and `$merge` — write results back

```js
{ $out: "monthlyReport" }                 // overwrite the target collection
{ $merge: { into: "monthlyReport" } }     // insert/update into the target
```

This is how you build materialized views in MongoDB — run an aggregation and persist the output.

## Worked example — top spenders per category

> Find the top 3 customers per product category by total spend.

```js
db.orders.aggregate([
  // Group by (category, customer) → total spend
  { $group: {
      _id:  { category: "$category", customer: "$customer_id" },
      total: { $sum: "$amount" }
  }},

  // Sort: highest spend first per category
  { $sort: { "_id.category": 1, total: -1 } },

  // Group by category, accumulate top 3
  { $group: {
      _id: "$_id.category",
      top: { $push: { customer: "$_id.customer", total: "$total" } }
  }},
  { $project: {
      category: "$_id",
      top: { $slice: ["$top", 3] },
      _id: 0
  }}
])
```

That's two `$group` stages in series — a pattern impossible in single-statement SQL without window functions.

---

## Indexes in MongoDB

The indexing story in MongoDB is largely the same as relational — B-trees mapped over field values, dramatically speeding up read queries that filter, sort, or join on indexed fields.

### Single-field index

```js
db.users.createIndex({ email: 1 })
// 1 = ascending, -1 = descending (doesn't matter for single fields)
```

### Compound index

```js
db.users.createIndex({ role: 1, age: -1 })
```

Same **leftmost-prefix** rule as relational. This index supports:

- `find({ role: "engineer" })` ✓
- `find({ role: "engineer", age: 30 })` ✓
- `find({ age: 30 })` ✗ (full scan)

Order matters in compound indexes — match your most common query patterns.

### Multikey index — for arrays

If you index a field that's an array, MongoDB automatically creates entries for each element.

```js
db.users.createIndex({ skills: 1 })

// Now this is fast:
db.users.find({ skills: "python" })
```

There's a limit of one array field per compound index (no Cartesian product).

### Text index — full-text search

```js
db.posts.createIndex({ title: "text", body: "text" })

db.posts.find({ $text: { $search: "MongoDB performance" } })
```

Useful for free-text search at moderate scale. Beyond that, reach for a dedicated search engine (Elasticsearch).

### Geospatial index — `2dsphere`

```js
db.places.createIndex({ location: "2dsphere" })

db.places.find({
  location: {
    $near: {
      $geometry: { type: "Point", coordinates: [40.7, -74] },
      $maxDistance: 1000   // meters
    }
  }
})
```

For radius searches, nearest-neighbor, point-in-polygon queries. MongoDB does geospatial natively — useful for mapping apps.

### TTL index — auto-expire documents

```js
db.sessions.createIndex(
  { lastActiveAt: 1 },
  { expireAfterSeconds: 3600 }   // delete after 1 hour
)
```

A background process removes documents older than the TTL. Useful for session storage, caches, log retention.

### Unique index

```js
db.users.createIndex({ email: 1 }, { unique: true })
```

Same as the SQL unique constraint. Inserts that would create a duplicate are rejected.

### Sparse and partial indexes

A **sparse index** only includes documents where the field exists:

```js
db.users.createIndex({ phone: 1 }, { sparse: true })
```

A **partial index** only includes documents matching a filter:

```js
db.users.createIndex(
  { email: 1 },
  { partialFilterExpression: { active: true } }
)
```

Saves space and write cost when only a subset of documents are queried by that field.

## Inspecting index usage

```js
db.users.find({ email: "alice@example.com" }).explain("executionStats")
```

Look at the `winningPlan.stage`:

- `IXSCAN` — using an index ✓
- `COLLSCAN` — full collection scan ✗ (probably means you need an index)

Similar to SQL's `EXPLAIN`. Reach for it whenever a query is slow.

## A few rules of thumb

1. **Index fields used in `$match`, `find` filters, and `$sort`** — these are the operations that benefit.
2. **Don't index every field** — each index slows down writes.
3. **Match index column order to query order** — compound indexes are leftmost-prefix.
4. **Watch for index size** — `db.users.stats()` shows how much storage indexes take.
5. **Drop unused indexes** — they have a write-time cost.

The shape of MongoDB performance is **mostly the same as relational**: pick indexes that match your access patterns; understand which queries use them; iterate.

Next: MongoDB Atlas — the managed cloud offering.
