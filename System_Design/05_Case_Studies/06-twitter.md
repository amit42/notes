# 5.6 — Twitter

> Public broadcast at scale. Each user has a timeline composed of tweets from people they follow. 1 B users, ~100 M tweets/day, ~28 B feed-views/day. The case study for **timeline generation**, the **celebrity problem**, and **embedding time in IDs for partition-friendly ordering**.

## Requirements

**Functional**:
- Post tweets (text + optional media).
- Follow users.
- Favourite tweets.
- View timeline: top tweets from followed users.

**Non-functional**:
- High availability.
- 200 ms latency for timeline.
- Eventual consistency is OK (a few-second delay before seeing a tweet is fine).

**Out of scope** (mention): DMs, lists, ads, trends, search (separate case study).

## Estimation

- 1 B total users; 200 M DAU.
- 100 M tweets/day → ~1150/s avg, ~3K/s peak.
- 28 B timeline-views/day → ~325K/s avg, ~1M/s peak (massive read-heavy).
- Each user follows ~200 on average; some celebrities followed by ~100M.
- Tweet text: 280 chars × 2 bytes + 30 bytes metadata = ~600 bytes.
- Daily storage of tweets: ~60 GB/day; 30 GB without media.
- Media (every 5th tweet has a photo, every 10th a video):
  - Photos: 200 KB × 20 M/day = 4 TB/day.
  - Videos: 2 MB × 10 M/day = 20 TB/day.
  - Total media: 24 TB/day.

The system is **read-heavy** (100:1). All the design work goes into making reads fast.

## API

```
POST /tweets              { text, media_ids?, location? }
GET /timeline             ?since=, count=
GET /users/:id/tweets
POST /users/:id/follow
POST /tweets/:id/favorite
```

## Data model

```
User:       user_id, name, ...
Tweet:      tweet_id, user_id, text, media_ids, created_at, location
Follow:     follower_id, followee_id, since
Favorite:   user_id, tweet_id, ts
```

Sharding by tweet_id (with embedded time) is the canonical choice — see below.

## Tweet ID design

Snowflake-style. 64-bit:

```
[ 41 bits epoch_seconds ][ 23 bits sequence ]
```

41 bits of seconds = ~50 years. 23 bits = 8M sequences per second; well above the 1150 tweets/s baseline.

Two generator services for fault tolerance: one emits even-suffixed IDs, one odd-suffixed (auto_increment_offset 1/2 with auto_increment_increment 2).

Properties:
- Globally unique without coordination.
- Sortable by time (first 41 bits).
- Tells you the shard: `hash(tweet_id) % N`.

## Sharding strategies — the canonical comparison

The Twitter case study walks through three:

### Shard by user_id

- All tweets by user X on one shard.
- Pro: "show me X's profile" is one shard.
- Con: hot users (Beyonce: 100M+ followers and own millions of tweets) overwhelm their shard.

### Shard by tweet_id

- Each tweet hashed onto a shard.
- Pro: even spread; no hot user-shards.
- Con: timeline read requires scatter-gather over many shards.

### Shard by tweet creation time

- All tweets from the last hour on one shard.
- Pro: timeline reads are local (newer = one shard).
- Con: writes hammer the current shard; older shards idle.

### The hybrid: shard by tweet_id with embedded timestamp

- ID itself encodes creation time → range queries by time hit a subset of shards.
- Hash distributes writes.
- Reads can use the timestamp prefix to narrow scope.

This is the actual choice. Use Snowflake-style IDs and hash on the full ID.

## Timeline generation

The hardest problem. Reading "give me my latest 100 tweets across 200 followees" naively requires querying 200 users' tweets and merging — slow at scale.

### Pure pull (fanout-on-read)

For each request:

1. Get my list of followees.
2. Query each followee's latest tweets.
3. Merge, sort, return top 100.

For 200 followees: 200 DB queries + sort. At 1 M requests/s peak: impossible. Pull-only doesn't work at Twitter scale.

### Pure push (fanout-on-write)

When user X tweets:

1. Look up X's followers.
2. For each follower, append the tweet_id to their timeline cache.

Read = one cache lookup. Fast.

Cost: celebrity tweets fan out to millions of follower timelines, each a write to the cache.

### Hybrid

The real Twitter solution:

- **Regular users** (followers < ~1K): **push** the tweet_id into each follower's timeline cache.
- **Celebrities** (followers > ~1K, configurable): **pull** at read time — the reader's request merges in celebrities' tweets.

When a regular user opens Twitter:

1. Read their pre-computed timeline cache (covers regular followees).
2. Merge in fresh tweets from celebrity followees (small list of celebrities × 20 tweets each = a few hundred IDs to merge).
3. Sort by time / rank; return top.

The split point ("how many followers makes you a celebrity?") is a tuning knob — the lower, the cheaper writes; the higher, the cheaper reads. Twitter has used ~5K-10K as the boundary.

### Timeline cache

Per-user:

```
Redis sorted set: timeline:user:42
  score: tweet_id (sortable as creation time)
  member: tweet_id
```

Capped at ~800 entries (most users never scroll past page ~40). LRU when memory tight.

Total cache: 200M active users × 800 IDs × 12 bytes ≈ 2 TB. Distributed across many Redis nodes.

## Read flow (regular user)

```
1. GET /timeline.
2. Look up user's timeline cache (Redis).
3. Fetch tweet bodies for the top 20 IDs (cache or DB).
4. For celebrity followees, fetch fresh tweets since user's last load.
5. Merge + rank + return.
```

p99 latency target: 200 ms.

## Write flow

```
1. POST /tweets.
2. App gets a tweet_id (snowflake generator).
3. App writes tweet to DB (shard by hash(tweet_id)).
4. App publishes "new tweet" event to Kafka.
5. Fanout workers consume; for each regular follower, push to their timeline cache.
6. Indexing workers update search index ([5.10](./10-twitter-search.md)).
7. Analytics workers count things.
```

## Storage

- **Tweets**: Cassandra or DynamoDB; sharded by tweet_id.
- **Follows**: Wide-row in Cassandra — `key=user_id; columns=followee_ids`. And the reverse index too.
- **Favorites**: same pattern.
- **Timeline cache**: Redis cluster (memory-intensive).
- **Media**: object storage + CDN.
- **Search index**: Elasticsearch / proprietary inverted index.

## Caching

Multiple layers:

- **Timeline cache** (Redis sorted set per user).
- **Tweet cache** — recent tweets in Redis; 3-day window. ~30 GB/day × 3 = 90 GB. Replicate for read scaling.
- **CDN** for media; for popular profiles' "show user X's tweets" responses.

## Hot tweets / viral

A tweet by a popular user might get 100M views in an hour. With the cache architecture:

- 3-day Redis cache covers it.
- CDN can also cache the JSON response (signed with shortened TTL).
- For extreme cases (Super Bowl tweet), replicate the cache entry across all Redis nodes.

## Replication and fault tolerance

Each DB shard has 2+ followers for read scaling and failover. Writes go to primary; reads from any.

For multi-region: typically async cross-region replication; users see slightly different state in different regions during catch-up.

## Trending topics

Separate pipeline: count hashtag / phrase frequency over the last N seconds in a sliding window; rank by velocity + magnitude. Streaming computation (Flink, Kafka Streams).

## Replies, retweets, threads

- **Reply**: a Tweet with `in_reply_to_tweet_id`. Stored as a regular tweet.
- **Retweet**: a Tweet with `retweeted_tweet_id` (and no own text, or with own quoted text). Content of original is by reference.
- **Thread**: chained `in_reply_to` to the same author.

Reading "give me a thread" = recursive walk by `in_reply_to`. Cache the result.

## What to deep-dive

- **Hybrid push/pull timeline** — the signature explanation.
- **Snowflake ID design** with timestamp embedding.
- **Hot users / celebrities** — pull-side handling.
- **Cache architecture** — timeline + tweet cache + 3-day window.
- **Fanout pipeline** — Kafka → workers.

## Common pitfalls

- **Pure push** at Twitter scale: celebrity-tweet → 100M writes per post.
- **Pure pull**: 200-followee scatter-gather per timeline read = no chance.
- **Shard by user_id alone** without considering hot user.
- **No timeline cache** — every read computes from scratch.
- **Synchronous fanout** — `POST /tweet` blocks until all fanouts done.

## Summary

| Decision | Choice |
|---|---|
| Tweet ID | 64-bit snowflake; timestamp prefix |
| Shard | By tweet_id (with embedded time) |
| Follow store | Cassandra wide-row both directions |
| Timeline | Hybrid push (regulars) + pull (celebrities) |
| Timeline cache | Redis sorted set per user, ~800 IDs |
| Tweet cache | Recent 3-day Redis |
| Media | S3 + CDN |
| Fanout | Async via Kafka |
| Search | Inverted index (Elasticsearch / proprietary) |

Twitter is the canonical large-scale read-heavy social product. **Master the hybrid timeline approach**; it's the answer to every "design a news feed" question with small variations (Facebook's Newsfeed, Instagram's Feed, TikTok's For You).

Next: YouTube / Netflix — video at scale.
