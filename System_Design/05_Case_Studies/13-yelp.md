# 5.13 — Yelp / Nearby Friends

> Given my location, find places (or people) within R miles. The problem of **spatial indexing**: how to query by 2D coordinates efficiently across hundreds of millions of points. The classic answer is the **QuadTree**; alternatives include geohashing and R-trees.

## Requirements

**Functional**:
- Add / delete / update Places (lat, long, metadata).
- Given user location + radius → return all places within.
- Reviews and ratings (separate concern; storage-only).

**Non-functional**:
- Low-latency search.
- Read-heavy.

## Estimation

- 500M places.
- 100K QPS for search.
- 20% growth/year.
- Per-place: ~800 bytes (ID, name, lat, long, description, category).

Total: ~400 GB metadata; small compared to most. **Search latency, not storage, is the problem.**

## The naive SQL approach

```sql
SELECT * FROM places
WHERE lat BETWEEN x - r AND x + r
AND   lng BETWEEN y - r AND y + r
```

With indexes on lat and lng separately, the DB does an intersection of two ranges. For 500M places spread over the Earth, this returns millions of candidates per range; the intersection still huge. Slow.

A composite index doesn't help much — the two dimensions are independent.

## Grid approach

Divide the world into a regular grid (say 10-mile cells). Each place tagged with its `grid_id`.

```sql
SELECT * FROM places
WHERE grid_id IN (?, ?1, ?2, ..., ?8)  -- center + 8 neighbours
AND   lat BETWEEN ... AND lng BETWEEN ...
```

The IN clause shrinks the search dramatically — only places in 9 cells are candidates.

```
World ≈ 200M square miles; at 10-mile cells: 200M / 100 = 2M cells.
4 bytes per grid_id; each place gets one assigned at insert.
```

**Memory for index**: 2M cells × 4 bytes (grid_id) + 500M places × 8 bytes (place_id) = 4 GB. Fits in memory easily.

**Problem**: places are very unevenly distributed. Downtown San Francisco has 100K places per grid; the middle of the Pacific Ocean has zero. Querying a dense grid still returns many places.

## QuadTree — adaptive grids

A tree where each node represents a rectangular region. **A node with too many places splits into 4 quadrants.** Sparse regions stay as one big leaf; dense regions sub-divide.

```
                  (world)
                 /  |  |  \
              SW   SE NW   NE
              /\
            ... ...
              /│|\
             splits where dense
```

Each leaf holds up to ~500 places (the "max per leaf" parameter).

**Query**: descend from root to the leaf containing the user's location. Walk neighbour leaves until you have enough results or exhaust the radius.

### Construction

```
Insert place p:
  start at root
  while node has children:
      pick the child whose region contains p
      move to that child
  add p to the leaf
  if leaf has > MAX:
      split it into 4; redistribute places
```

### Query

```
Find nearby(user_lat, user_lng, radius):
  start at root
  descend to the leaf containing (user_lat, user_lng)
  collect places in that leaf within radius
  expand to neighbours (via parent or via a doubly-linked-list of leaves)
  continue until enough or radius exhausted
```

### Memory cost

For 500M places at 500-per-leaf max:
- ~1M leaves.
- ~333K internal nodes (1/3 ratio for quad tree).
- Each internal node: 4 pointers × 8 bytes = 32 bytes; total ~10 MB. Tiny.
- Per-place metadata (id + lat/long): 24 bytes × 500M = 12 GB.

Total: ~12 GB. Fits in memory on a single modern server.

## Geohashing — an alternative

A **geohash** encodes (lat, long) as a single string where nearby points share common prefixes:

```
San Francisco:   "9q8yyzz"
Berkeley:        "9q8zh"
Oakland:         "9q9pm"
```

Common prefix = nearby (mostly). With a 7-character geohash, precision is ~150 meters.

**Query** by geohash: find places whose geohash starts with the same prefix as the user's location (or neighbouring prefixes for edge cases at cell boundaries).

Pros:
- Single index on a string column (B-tree or trie).
- Easy to store in any DB.
- Used by Redis GEO commands.

Cons:
- **Edge cases** at cell boundaries — neighbours might have different prefixes.
- Less adaptive than QuadTree.

## Sharding

For 100K QPS or 500M places that don't fit on one server:

### Sharding by region

Divide world into regions (zip codes, lat-long blocks). Each shard = one region.

- Pro: queries hit one or few shards.
- Con: **hot regions** (downtown SF) overload that shard.

### Sharding by hash(place_id)

Random distribution; queries scatter-gather.

- Pro: even load.
- Con: every query queries every shard.

For Yelp, sharding by region is the natural choice if you can keep hot regions performant (replicate them).

## Data placement: master-slave per shard

Each shard has 1 master + 2 slaves for HA and read scaling. Master takes writes; reads load-balanced across replicas.

## Recovering a dead shard

If both master and slaves of one shard die, you must rebuild the QuadTree for that shard.

You can:
1. Iterate the global Place DB; find places in this shard's region; insert into a new QuadTree.

Or use a **reverse index** (QuadTree Index server): per-shard map of (place_id → shard). On rebuild, fetch from this map.

## Caching

For hot regions: cache the QuadTree results for popular (user_location, radius) queries.

Memcache. LRU eviction. Cache hit means skipping the QuadTree lookup entirely.

## Adding ranking

Beyond proximity, rank by popularity / rating. Store an "aggregate score" per place; sort top-K by score within radius.

For most "show top 10 nearby restaurants":
1. Query QuadTree for places within radius.
2. Filter by category (restaurants).
3. Sort by (score × distance-decay factor).
4. Return top 10.

This sort is small (hundreds of candidates) and fast.

## Updating popularity

Popularity changes (new reviews). But QuadTree doesn't need to re-balance for this — just update the score in place.

Schedule batch updates daily (off-peak).

## What to deep-dive

- **QuadTree structure** — adaptive grid; insert/split; query.
- **Geohashing** — alternative; mention as variant.
- **Sharding** — by region; hot regions; replication.
- **Reverse index** for shard rebuild.
- **Caching hot queries** — Memcache LRU.
- **Ranking** — proximity + popularity.

## Pitfalls

- **Pure SQL** — too slow at scale.
- **Fixed grid** — wastes resources in sparse regions; collapses in dense ones.
- **Sharding by random hash** — every query fans out.
- **No replica strategy for hot regions** — downtown shard overwhelmed.
- **Updating QuadTree on every popularity change** — write amplification.

## Summary

| Decision | Choice |
|---|---|
| Index | QuadTree (adaptive) or geohash (DB-friendly) |
| Sharding | By region; replicate hot regions |
| Per-shard structure | QuadTree in memory |
| Storage | DB for source-of-truth places; QuadTree for queries |
| Cache | Memcache for hot queries |
| Ranking | Distance + popularity (score) |
| Recovery | Reverse-index map for rebuild |

Yelp introduces spatial indexing. **QuadTree is the canonical answer** for static-or-slow-moving points; geohashing is the option when you want DB-native; R-trees are an alternative for region-search. The next problem, Uber, shows how the same skeleton handles **fast-moving** points.

Next: Uber.
