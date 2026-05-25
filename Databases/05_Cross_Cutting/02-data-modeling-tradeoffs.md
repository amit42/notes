# 5.2 — Data Modeling Tradeoffs Across Models

> Choosing between SQL and NoSQL also chooses how you'll model your data. Each model rewards different shapes. Understanding the rewards and penalties lets you make conscious tradeoffs rather than discovering them in production.

## The core tension — normalize vs. denormalize

In the relational world, the discipline is **normalization** — each fact stored exactly once, related facts joined at query time.

In the document world, the discipline is closer to **denormalization** — data clustered together in the shape your application reads it.

The same data, modeled both ways:

### Relational — normalized

```
Users(Id, Name, Email)
Posts(Id, UserId, Title, Body, CreatedAt)
Tags(Id, Name)
PostTags(PostId, TagId)
Comments(Id, PostId, UserId, Body, CreatedAt)
```

To render a post page: join 5 tables. The data is clean, consistent, and well-organized. The page costs 5 joins.

### Document — denormalized

```js
{
  _id: ObjectId,
  title: "...",
  body: "...",
  createdAt: ISODate,
  author: { id, name, email },         // embedded — author at write time
  tags:   ["mongodb", "design"],       // embedded — flat array
  comments: [
    { author: { id, name }, body, createdAt },
    ...
  ]
}
```

To render the page: one document fetch. The data is denormalized — `author.name` lives in every post by that author. If the author renames, every post needs updating.

Neither is wrong. Each is **optimal for a different workload**:

- High read-to-write ratio + complex shape → denormalize.
- Complex relationships + frequent updates → normalize.

## When to embed, when to reference

The fundamental modeling question for document stores: **embed sub-documents** or **reference them by ID**?

### Embed when

- The sub-document is "owned" by the parent (a comment belongs to a post).
- You always read them together.
- The sub-document doesn't grow unboundedly.
- The sub-document rarely changes after creation.

```js
// Embedded — comments inside the post
{
  _id: postId,
  title: "...",
  comments: [
    { author: "Alice", body: "Great post" },
    { author: "Bob",   body: "Nice work" }
  ]
}
```

Cost: ✓ one read. ✗ unbounded growth if a viral post gets 100k comments.

### Reference when

- The sub-document is large or grows unboundedly.
- Multiple parents reference the same sub-document.
- The sub-document is independently queried.
- You need updates that affect many parents.

```js
// Referenced — comments in a separate collection
db.posts.findOne({ _id: postId })
db.comments.find({ postId: postId }).sort({ createdAt: -1 }).limit(20)
```

Cost: ✗ two reads. ✓ comments can be queried independently; unlimited growth.

### The hybrid — extended reference

The pragmatic middle: embed enough to render most use cases, reference for the rare deep dive:

```js
// Post with the most recent 20 comments embedded
{
  _id: postId,
  title: "...",
  recentComments: [...],         // last 20
  commentCount: 247,
  // older comments live in `comments` collection
}
```

This is what Reddit, Discord, and similar systems do in practice.

## The N+1 problem and joins

### In SQL

The classic N+1 anti-pattern:

```python
# DON'T — N+1 queries
for post in db.execute("SELECT * FROM posts"):
    author = db.execute("SELECT * FROM users WHERE id = ?", post.user_id).first()
    print(author.name)

# DO — one query with a join
posts = db.execute("""
    SELECT p.*, u.name AS author_name
    FROM posts p JOIN users u ON p.user_id = u.id
""")
```

The relational model **encourages** joins. Use them; that's what they're for.

### In MongoDB

In the document model, embedding eliminates the join entirely:

```js
db.posts.find()    // each post already has author embedded
```

When the data is genuinely separate and needs joining, MongoDB has `$lookup`:

```js
db.posts.aggregate([
  { $lookup: { from: "users", localField: "userId", foreignField: "_id", as: "author" } }
])
```

But `$lookup` is slower than relational joins. **If you find yourself doing many `$lookup`s, the schema isn't taking advantage of the document model.**

## Modeling tradeoffs by data shape

### One-to-one

```
User ←→ Profile
```

- Relational: separate table, FK. Or merge into Users if always read together.
- Document: embed Profile inside User. Almost always.

### One-to-many (small bounded)

```
Order ←→ OrderLines (5-20 items typically)
```

- Relational: parent + child tables joined by FK.
- Document: embed OrderLines inside Order. Reads are one document.

### One-to-many (unbounded)

```
User ←→ Posts (could be thousands per user)
```

- Relational: parent + child tables. Easy.
- Document: reference Posts from User. Or embed only counts on User.

Embedding posts inside the user document would blow up the user document size.

### Many-to-many

```
Posts ←→ Tags (each post has multiple tags; each tag has multiple posts)
```

- Relational: junction table (`PostTags`).
- Document: embed the tags array in each post. Don't embed posts in the tag (would duplicate). Look up tags-with-counts via aggregation.

### Hierarchies (trees, graphs)

Manager → Direct reports → Direct reports of direct reports...

- Relational: adjacency list with self-referencing FK + recursive CTE. Or use materialized path / nested set models for complex tree queries.
- Document: embed tree fragments if small and bounded. Or reference parents.
- Graph DB: this is what they were designed for. Neo4j handles `n`-hop queries natively.

For deeply nested hierarchies, **consider a graph database** rather than forcing it into either model.

## Schema-on-read vs. schema-on-write

Relational databases are **schema-on-write** — you can't write data that doesn't fit the schema. Bad data is caught at insert time.

Document databases default to **schema-on-read** — you write whatever, the application has to handle whatever it finds.

This is a fundamental architectural difference. Schema-on-write puts the burden on the writer; schema-on-read puts it on the reader.

| Schema-on-write (SQL) | Schema-on-read (NoSQL) |
|---|---|
| Hard for writers to break invariants | Easy to write malformed data |
| Schema is authoritative source of truth | Schema is convention, easy to drift |
| Migrations are explicit and visible | Migrations are silent and ongoing |
| All consumers see the same shape | Each consumer needs to be defensive |

For systems with many independent consumers (microservices, BI tools), schema-on-write is much safer. For rapidly-evolving products with one main consumer, schema-on-read is OK.

MongoDB has been gradually adding schema-on-write features (collection validators, ts/numeric type enforcement). The line has blurred.

## Read patterns drive design

The single most important question when modeling: **how will this data be read?**

In SQL, the schema is mostly independent of read patterns — you normalize first, then add indexes for the queries you actually run.

In NoSQL, the schema **is** the read pattern. You design the document shape around the queries that matter. If a new query pattern appears later, you may have to restructure documents or add a different collection.

This is why the same data can have wildly different MongoDB schemas depending on the use case:

- "Show user's recent posts" → embed posts in user document (limited to recent 20).
- "Show post with comments" → embed comments in post document.
- "Show all posts on a tag" → reference posts from tag (or duplicate post snippets in tag docs).

If multiple patterns need to be fast, you sometimes **duplicate data** — same fact, in multiple shapes. This is normal in document modeling. The cost: write fan-out, update complexity. The benefit: O(1) reads.

## The bigger lesson

Data modeling is not a one-time activity. It's the result of continual conversation between:

- **The shape of the data.**
- **The shape of the queries.**
- **The shape of the workload (read-heavy? write-heavy?).**
- **The constraints of the chosen store.**

Whether you're in relational or document land, get into the habit of asking: *what will I read, and how often, and what's the access pattern?* Schema follows.

Next: performance tuning essentials — what to measure, what to fix.
