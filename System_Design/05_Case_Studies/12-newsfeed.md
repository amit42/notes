# 5.12 — Facebook Newsfeed

> A user's feed = posts from friends, pages, groups they follow. Same underlying pattern as Twitter's timeline, but with **richer content types** (posts, photos, videos, link previews), **more diverse sources** (friends, pages, groups), and **heavy personalisation via ranking**.

Much of the architecture mirrors [5.6 Twitter](./06-twitter.md). This chapter highlights the differences and goes deeper on the fanout decision and ranking.

## Requirements

**Functional**:
- Show posts from friends, pages, groups.
- Mix of text, images, videos.
- Support appending new posts in real-time (or near-real-time).

**Non-functional**:
- Feed generation < 2 s end-to-end.
- New post visible to followers within 5 s.

## Estimation

- 300M DAU; each fetches feed ~5×/day → 1.5B feed reads/day → ~17K/s avg.
- Avg user: 300 friends + 200 pages followed.
- 500 posts stored per user in memory; 1 KB each → 500 KB/user.
- 100M cached → 50 TB across Redis cluster (each shard 100GB → 500 shards).

## API

```
GET /feed                ?since=, count=, max_id=
POST /posts              { text, media_ids?, ... }
POST /users/:id/follow
```

## Components

```
[Feed Reader Service]  ──reads──► [Feed Cache (Redis)]
                                        │
[Feed Generator]      ←──events──── [Kafka topic]
                                        │
[Post Service] ──writes post────────► [Posts DB]
                                        │
                                        ▼
                                  (publishes "new post" event to Kafka)
```

## The push / pull / hybrid (again)

Same trade-off as [5.6 Twitter](./06-twitter.md):

- **Push (fanout-on-write)**: when X posts, write X's post to each friend's feed cache. Read = single cache lookup.
- **Pull (fanout-on-load)**: when Y opens the feed, query each of Y's followees for recent posts; merge.
- **Hybrid**: push for regular users; pull for high-fanout sources (huge pages, celebrity friends).

Facebook's split point is different from Twitter's — friends are bidirectional and bounded (a few thousand), while pages have unbounded followers. So the hybrid maps more to:

- **Friends**: push.
- **Followed pages with > N followers**: pull (or partial push).
- **Hybrid threshold**: tunable.

## Feed structure

```
Redis sorted set: feed:user:42
  member: post_id
  score: ranking_score (or timestamp)

Capped at 500 entries; LRU when memory tight.
```

A `struct` more like:

```
feed:user:42 = {
  post_ids: LinkedHashMap<post_id, FeedItem>,
  last_generated: timestamp
}
```

LinkedHashMap allows iteration in insertion order (for pagination) plus O(1) lookup by post_id (for invalidation).

## Pre-generated vs on-demand

For active users: pre-generate; serve from cache.
For inactive users: don't keep a feed cache; generate on-demand if/when they return.

LRU eviction of feed caches: a user who hasn't logged in for 60 days drops out of cache. If they return, regenerate on first request (slow first load, then cached).

## Ranking

For interview purposes, factors to mention:

1. **Recency** (newer = higher).
2. **Engagement** (likes, comments, shares).
3. **Source signal**: closer friends ranked higher than distant acquaintances.
4. **Type preference**: video weighted higher if user watches lots of video.
5. **ML personalisation**: predicted probability the user engages with this post.

The simplest baseline: weighted score = recency × engagement × source-affinity. Production uses deep-learning models.

## Live updates

When new posts arrive while the user has the feed open:

- Show "5 new posts" badge; user clicks to refresh.
- Don't auto-insert (jarring scroll).

Mechanism: when user's feed is generated, return its last `max_id`. Client polls / SSE for newer.

## Sharding

- **Posts**: by post_id (with embedded timestamp). Same as Twitter.
- **Follow / friend relations**: Cassandra wide-row both directions.
- **Feed cache**: by user_id; user's feed always on one shard.
- **Search index**: separate; sharded by document.

## What's different from Twitter

- **Bidirectional friendship** (vs Twitter's asymmetric follows). Smaller fanout; both push and pull less.
- **Pages and groups**: high fanout from one source; treat like celebrities.
- **Richer content**: link previews, polls, events. Each post is bigger; cache holds fewer entries per user.
- **Privacy controls**: post visible to only some friends. Fanout includes only those who can see.

The privacy check on every read is a non-trivial cost — must filter the feed by "can user X see post Y?" Pre-compute the answer where possible.

## What to deep-dive

- **Hybrid fanout** — push/pull/threshold.
- **Ranking** — features + ML.
- **Pre-generation strategy** — active vs inactive users.
- **Privacy filtering** — per-post visibility lists.
- **Cache invalidation** — what happens when a post is deleted or edited?

## Pitfalls

- **Pure push** — celebrity / huge-page fanout explodes.
- **Pure pull** — 500-source scatter-gather every read.
- **No ranking budget** — feed becomes "newest first" which sucks for engagement.
- **Pre-generating feeds for everyone** including inactive users — waste storage.
- **Forgetting privacy filtering** — leak posts to non-friends.

## Summary

| Decision | Choice |
|---|---|
| Fanout | Hybrid push (friends) + pull (high-fanout pages) |
| Feed cache | Redis sorted set per active user |
| Pre-generation | Active users only; on-demand for inactive |
| Ranking | Multi-feature (recency × engagement × affinity); ML |
| Posts storage | Sharded by post_id with embedded time |
| Privacy | Visibility list per post; filter on read |

Newsfeed and Twitter share the skeleton. The interview signal: **distinguish the fanout strategy by source type** (friends vs pages), and **mention ranking explicitly** — recency-only is the rookie answer.

Next: Yelp / Nearby — spatial indexing.
