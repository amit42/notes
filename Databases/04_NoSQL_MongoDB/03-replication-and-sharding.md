# 4.3 — Replica Sets and Sharding

> Two distinct features. **Replica sets** give you **availability and durability** by keeping multiple copies of the same data. **Sharding** gives you **horizontal scalability** by splitting data across multiple machines. Most production clusters use both.

## Replica sets — primary + secondaries

A **replica set** is a group of MongoDB nodes maintaining identical copies of the same data.

```
                ┌───────────┐
   Writes ────▶ │  PRIMARY  │ ◀── Reads (by default)
                └─────┬─────┘
                      │ replication
                      ▼
        ┌─────────────────────────────┐
        ▼                             ▼
  ┌───────────┐               ┌───────────┐
  │ SECONDARY │               │ SECONDARY │
  └───────────┘               └───────────┘
```

- Exactly **one primary** at a time accepts writes.
- **Secondaries** replicate the primary's writes asynchronously.
- If the primary fails, the secondaries hold an election and one becomes the new primary.

This is the core MongoDB availability story.

## Why use replica sets

1. **High availability** — automatic failover when a node goes down.
2. **Data durability** — multiple copies, so a single disk failure doesn't lose data.
3. **Read scaling** — you can route reads to secondaries (with the trade-off of slightly stale data).
4. **Disaster recovery** — geographically distributed replicas survive datacenter outages.

## Setting one up

Start three `mongod` processes on different ports, all telling them they're in the same replica set:

```bash
mongod --dbpath /data/db0 --replSet "rs0" --port 27017
mongod --dbpath /data/db1 --replSet "rs0" --port 27018
mongod --dbpath /data/db2 --replSet "rs0" --port 27019
```

Connect with the shell and initialize:

```js
mongo --port 27017

rs.initiate({
  _id: "rs0",
  members: [
    { _id: 0, host: "localhost:27017" }
  ]
})

// Add the others
rs.add("localhost:27018")
rs.add("localhost:27019")
```

Check status:

```js
rs.status()                       // detailed health of all members
db.isMaster()                     // which node is primary right now
```

After `rs.add(...)`, you'll see member states transition through `STARTUP → RECOVERING → SECONDARY → PRIMARY` as appropriate.

## What happens when a node dies

### Primary dies

1. Secondaries detect heartbeat loss.
2. They hold an election.
3. Whichever secondary has the most recent data and gets a majority vote becomes the new primary.
4. Writes resume.

Typical downtime: **a few seconds** (election timeout).

### Secondary dies

1. Primary keeps accepting writes.
2. The dead secondary stops receiving them.
3. When it comes back up, it catches up from the primary's oplog (operation log).
4. No data loss, no downtime visible to clients.

## Durability — what survives a crash

When a write returns success, MongoDB has applied it to the primary's in-memory state and (depending on **write concern**) some number of nodes.

**Write concern** is the dial — you specify how durable each write must be:

| Write concern | Meaning |
|---|---|
| `w: 1` (default) | Acknowledge after primary applies it. Fast. Can be lost in a failover. |
| `w: 2` | Acknowledge after primary + 1 secondary. |
| `w: "majority"` | Acknowledge after majority of voting members. **Strongest durability for everyday use.** |
| `j: true` | Wait for the write to be written to the on-disk journal before acking. |

Example:

```js
db.users.insertOne(
  { name: "Alice" },
  { writeConcern: { w: "majority", j: true } }
)
```

For anything important (financial records, user identity), use `w: "majority"`.

## Read preferences

By default, all reads go to the primary. You can override per-operation:

```js
db.users.find().readPref("secondary")
```

| Preference | Behavior |
|---|---|
| `primary` (default) | Reads always from primary. Strongest consistency. |
| `primaryPreferred` | Primary if available, else any secondary. |
| `secondary` | Reads from a secondary. |
| `secondaryPreferred` | Secondary if available, else primary. |
| `nearest` | Lowest-latency available node. |

Reading from a secondary can be **slightly stale** (replication lag). Don't use it for "read your own writes" semantics. Do use it for analytics or read-heavy workloads where staleness is OK.

---

## Sharding — horizontal scaling

A replica set is one logical database. It has a **single primary**, which is the write bottleneck. When write volume exceeds what one primary can handle, you reach for **sharding** — splitting the data across multiple replica sets.

```
                CLIENT APPLICATION
                       │
                       │
                       ▼
                ┌─────────────┐
                │   mongos    │ ← router
                │  (router)   │
                └──────┬──────┘
       ┌───────────────┼───────────────┐
       ▼               ▼               ▼
  ┌─────────┐    ┌─────────┐    ┌─────────┐
  │ SHARD 1 │    │ SHARD 2 │    │ SHARD 3 │
  │ (RS)    │    │ (RS)    │    │ (RS)    │
  └─────────┘    └─────────┘    └─────────┘

  + Config servers (another replica set tracking
    which shard holds which key range)
```

### The three pieces

| Piece | Role |
|---|---|
| **Shards** | Replica sets, each holding a slice of the data |
| **mongos** | Stateless router. The client talks to mongos; mongos figures out which shard to query |
| **Config servers** | A replica set that stores **metadata** — which shard owns which key ranges |

### How data gets distributed — shard keys

You shard on a **collection**, not the whole database. When sharding a collection, you pick a **shard key** — one or more fields whose values determine which shard a document lives on.

```js
sh.shardCollection("blog.users", { user_id: "hashed" })
```

Two strategies:

| Strategy | What it does | When to use |
|---|---|---|
| **Ranged** | Sort by key, split into contiguous ranges per shard | Good when you query by ranges |
| **Hashed** | Hash the key, distribute evenly | Good for write distribution when keys are monotonically increasing (timestamps, autoincrement IDs) |

### Choosing a shard key — the most consequential design decision

A bad shard key creates hot spots:

- **Timestamp** as shard key → all writes go to the "newest" shard. Hot spot.
- **User ID** with low cardinality → some shards much bigger than others.
- **Random UUIDs** → great distribution but kills any locality benefits.

A good shard key:
- **High cardinality** — enough distinct values.
- **Distributes writes evenly** — no monotonic patterns.
- **Aligns with query patterns** — most queries can be routed to one shard via the key.

You can't change a shard key after the fact (well, you can since 4.4, but it's painful). Choose carefully.

## When to shard

Only when you actually need to. **Replica sets handle a *lot* of load** — typically tens of thousands of writes/sec on commodity hardware. Reach for sharding when:

- A single replica set's primary saturates.
- Data exceeds what a single node's disk can hold.
- You need geographically-distributed write capacity.

Sharding adds significant operational complexity. Avoid it as long as you can.

## Replica sets + sharding together

A production-grade cluster is **both**:
- 2–5 shards (replica sets) for write parallelism.
- Each shard has 3 nodes for HA.
- 3 config servers (replica set).
- 2+ mongos routers.

Adds up to 12–24 nodes for a serious deployment. That's why most teams reach for managed offerings like **MongoDB Atlas** — the next chapter.

## The bigger picture

```
Replica sets answer:   "How do I stay up when a server fails?"
Sharding answers:      "How do I scale writes beyond one server?"
Atlas answers:         "How do I avoid running all this myself?"
```

Up next: aggregation pipelines and indexing in detail, then MongoDB Atlas.
