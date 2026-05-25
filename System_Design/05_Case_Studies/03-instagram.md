# 5.3 — Instagram

> A photo-sharing service: users upload, follow, see news feeds. Adds three patterns over Pastebin: **photo storage at scale**, **sharding strategy**, and **pre-computed news feeds**. The first comes back in every media product; the third is the engine of social timelines from Twitter to TikTok.

## Requirements

**Functional**:
- Upload, view, search photos.
- Follow other users.
- News feed: top photos from people you follow.

**Non-functional**:
- High availability.
- 200 ms latency for feed generation.
- Consistency can lag (it's fine if you don't see a friend's new photo for a few seconds).
- 100% reliable storage — never lose photos.

**Out of scope**: stories, reels, DMs, ads, comments.

## Estimation

- 500M users, 1M DAU.
- 2M new photos/day → ~23 photos/s; peak ~70/s.
- Avg photo: 200 KB → 400 GB/day → ~1.4 PB over 10 years (raw).
- With 3× replication: ~4.5 PB.
- Plus thumbnails (5 sizes × ~5 KB each) → +50 GB/day.
- Read:write ratio: 50:1 (users browse far more than they post).

## High-level architecture

```
                  [CDN] ─── thumbnails + popular photos
                    │
[Client] ─► [LB] ─► [App Servers]
                    │
   ┌────────────────┼──────────────────┬─────────────────┐
   ▼                ▼                  ▼                 ▼
[Upload Service] [Metadata DB]    [Object Storage]  [Cache (Redis)]
   │              (Cassandra)         (S3 etc.)
   ▼
[Transcoder / thumbnailer]
   │
[Async queue] ──► [Newsfeed Generator] ──► [Newsfeed Cache]
```

## API

```
POST /photos                       (multipart; uploads photo)
GET /users/:id/photos              (a user's photos)
GET /photos/:id                    (single photo)
GET /feed                          (logged-in user's news feed)
POST /users/:id/follow             (follow a user)
```

## Data model

```
User:        user_id PK, name, email, created_at
Photo:       photo_id PK, user_id, content_url, thumb_urls, created_at, location, caption
Follow:      follower_id, followee_id, since
NewsFeed:    user_id, [photo_ids ordered by ranking]  (in cache)
```

Choices:

- **User and Photo metadata**: Cassandra or Postgres. Cassandra fits at scale (5 PB total over the decade) because the data model is key-lookup + range-by-time.
- **Follow relation**: Cassandra with `(follower → [followees])` wide row, plus reverse `(followee → [followers])`. Denormalised both ways for query efficiency.
- **Photos**: object storage (S3).
- **Thumbnails**: object storage; cache aggressively in CDN.

## Read/write separation

A key Instagram-specific decision: **separate read and write servers**.

- Upload servers handle photo POSTs — slow (disk I/O, transcoding queue submission).
- Read servers handle GETs — fast, cached.

Reason: uploads can saturate a server's connections; if reads share the same servers, reads suffer. Splitting protects the read path.

## Photo upload flow

```
1. Client POSTs photo (or requests a pre-signed S3 URL and uploads directly).
2. Photo lands in S3 raw bucket.
3. App writes metadata row to Cassandra.
4. App publishes "new photo" event to Kafka.
5. Thumbnailer consumes event; generates 5 thumbnail sizes; writes to S3.
6. NewsFeed Generator consumes event; updates feeds of followers.
```

Direct-to-S3 upload (step 1 variant): client gets a pre-signed S3 URL; uploads bytes directly; tells your API "done." Saves bandwidth through your servers.

## Sharding strategy

The hardest decision. Two candidates:

### Shard by user_id

All of user_id 42's photos on the same shard. Reading a user's profile is one shard query.

Pros:
- User profile reads are fast.
- Each user's data is localised.

Cons:
- **Hot users**: a celebrity with 100M followers becomes a hot shard.
- **Uneven storage**: heavy users have more photos than average.
- If all of one user's photos can't fit on one shard, the locality benefit is lost.

### Shard by photo_id

Each photo goes to a hash-determined shard.

Pros:
- Spread of writes and reads.
- No celebrity hot shards.

Cons:
- Reading "all photos by user X" requires scatter-gather.

### The composite

Best practice: shard by photo_id, but **embed creation timestamp** in photo_id so queries can be efficient:

```
photo_id = (epoch_ms << 23) | sequence
```

Then:
- Hash(photo_id) % N → shard.
- Sorting photos by created_at is implicit (photo_id sorts by time).
- Time-range queries can target a subset of shards.

Use a Snowflake-style ID generator (2 servers, even/odd offsets) so IDs are globally unique without coordination.

## News feed generation

The most interesting part. Three approaches:

### Pull (fanout-on-load)

When a user opens the app: query each followee for their latest photos; merge; sort by ranking; return.

Pros: simple; only computed when needed.
Cons:
- **Slow**: 500 followees × 1 DB query = expensive.
- N+1 problem.
- Live data, but unusable at scale.

### Push (fanout-on-write)

When a user posts: write the photo_id to each follower's feed cache.

Pros: feed reads are instant (just read from cache).
Cons:
- **Celebrity problem**: a user with 10M followers triggers 10M cache writes per post.
- Storage: each follower's feed = ~500 photos × N followers; lots of duplication.
- Stale data in feeds.

### Hybrid (push for non-celebrities, pull for celebrities)

The production answer.

- Regular users (< 1K followers): push on write. Feed-cache updated for each follower.
- Celebrities (> 1K followers): pull on read. The follower's feed query includes "fetch latest from each celebrity I follow."

When user X reads their feed:
1. Read pre-computed feed cache (covers regular friends).
2. Merge in fresh photos from celebrities they follow.
3. Sort, rank, return top 20.

This is what Instagram, Twitter, Facebook all do (with variations).

### Feed cache structure

```
Redis: feed:user:42 = sorted set of photo_ids by score (ranking timestamp)
       Holds 500 latest entries; LRU/TTL on the key.
```

Storage per user: 500 photo_ids × 8 bytes = 4 KB. For 100M active users: 400 GB; multiple Redis nodes.

## Ranking

For a typical interview, "ranking" can be:

- **Recency-only**: newest first. Simplest; fine baseline.
- **Engagement-weighted**: photos with more likes scored higher.
- **ML-ranked**: a model predicts probability of click/like for each (user, photo) pair.

Instagram's real ranking is ML-driven. For interviews, mention recency as the default with engagement weighting as the next step.

## CDN and image delivery

Photos and thumbnails are served via CDN. Hot photos hit cache in every region. Origin S3 sees ~1% of total traffic.

For uploads: typically straight to a regional S3 endpoint; replication / multi-region copy happens async.

## Failure modes

- **One shard down**: photos on that shard return 404; user profile partial.
- **NewsFeed generator backlog**: feeds get stale; recent posts not showing up. Monitor lag.
- **Hot user**: regular sharding doesn't protect; need replicas of the celebrity's data, or read-from-S3-directly without shard hop.
- **S3 region outage**: replication to another region handles durability; serving from another region adds latency.

## What to deep-dive

Choose 1-2:

- **News feed generation**: pull vs push vs hybrid. Real architecture.
- **Sharding strategy** with photo_id embedding time.
- **Hot users / celebrities**: how the hybrid handles them.
- **Upload pipeline**: direct-to-S3, transcoding, fanout.
- **Cache strategy**: Redis sorted sets for feeds; CDN for content.

## Common pitfalls

- **Single feed strategy.** Pure push or pure pull doesn't scale.
- **Sharding by user without considering hot users.**
- **Storing photos in the DB.** Wrong size; wrong tool.
- **Synchronous fanout on write.** A user posts → blocks until 10K feeds updated. Use a queue.
- **No CDN.** Origin tipped over by image traffic.
- **No retry / dedup on the upload.** Network blip mid-upload → re-upload uploads the photo twice. Use idempotency keys.

## Summary

| Decision | Choice |
|---|---|
| Photo storage | S3 / object storage |
| Metadata | Cassandra (or Postgres if smaller) |
| Sharding | By photo_id (with embedded timestamp) |
| Read/write split | Yes — separate servers |
| Feed generation | Hybrid push (regular users) + pull (celebrities) |
| Feed cache | Redis sorted sets |
| Delivery | CDN |
| Upload | Direct-to-S3 via signed URL |
| ID generation | Snowflake-style, 64-bit, timestamp-embedded |

Instagram introduces the patterns you'll use for every social product. **Master the feed-generation trade-off and the photo-id-embedding-time trick**; both are signatures of senior system-design thinking.

Next: Dropbox — the file-sync system.
