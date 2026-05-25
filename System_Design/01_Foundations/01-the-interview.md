# 1.1 — The System Design Interview

> A system-design interview is an open-ended problem with no single right answer. You're being graded on **how you drive a structured conversation about an under-specified system** — not on whether your design matches the interviewer's. This chapter is the framework for driving that conversation. Even if you never interview again, the framework is how senior engineers actually think when starting a new project.

## Why the SDI is hard

Three things make most candidates underperform:

1. The problem is deliberately vague — and many candidates start solving before clarifying.
2. They have rarely built systems at the scale being discussed and don't know what to estimate.
3. They didn't prepare. Unlike coding interviews, there is no LeetCode for system design; you have to internalise the patterns.

The good news: there are about ten recurring patterns (cache, shard, fan-out, queue, inverted index, KGS, blob/metadata split, long-poll, replicate, bulkhead) that cover 80% of the surface area. Learn those, and learn the framework below, and you can hold your own on almost any prompt.

## The 7-step framework

This is the structure I use, adapted from the Grokking SDI step-by-step. Time-budget for a 45-minute interview is in parentheses.

```
1. Clarify requirements           (5 min)
2. Back-of-the-envelope estimate  (5 min)
3. Define system APIs             (5 min)
4. Sketch the data model          (5 min)
5. High-level design              (10 min)
6. Deep dive on 2-3 components    (10 min)
7. Identify bottlenecks & evolve  (5 min)
```

Each step builds on the previous. Skipping any one is the most common failure mode.

### Step 1 — Clarify requirements

Open-ended prompts are open-ended on purpose. Your first move is to ask questions and narrow the scope until you and the interviewer share the same picture. Three buckets:

**Functional requirements** — what does the system do?

For Twitter, that's: post tweets, follow users, favourite tweets, generate a timeline, possibly with images/video. Ask what's in scope and explicitly note what isn't (DMs, ads, trending, search — each could be a separate interview).

**Non-functional requirements** — how well must it do it?

Latency budget? (200 ms for a feed read is typical.) Availability target? (99.9% is one nine of room; 99.99% changes the architecture.) Consistency? (Twitter tolerates "a few seconds stale"; a bank does not.) Durability? ("Never lose a photo" vs "we can lose 5% of analytics events.")

**Scale** — how big?

DAU, peak QPS, storage growth, payload size. If the interviewer doesn't give numbers, propose plausible ones and get them to confirm: *"Let's assume 100M DAU, 1B total users, each user posts 2 tweets a day…"*

Write the bounded scope down. **Whatever you don't capture here will hurt you in step 5** when you start designing for unstated requirements.

### Step 2 — Back-of-the-envelope estimate

The arithmetic is what separates a "we'd use a database" answer from "we'd shard across ~200 Postgres instances." See [Chapter 1.4 Estimation](./04-estimation.md) for the cheat sheet.

Always estimate, in this order:

| Quantity | Why |
|---|---|
| QPS (peak + average) | Drives load-balancing, app-server count |
| Storage (per day + per year) | Drives sharding count, DB choice |
| Bandwidth (ingress + egress) | Drives CDN strategy and network tiering |
| Memory for cache | Drives cache server count |

Show the math out loud. If you say "500M users at 50 KB each gives 25 TB," that's a verifiable number that anchors every subsequent decision.

A useful trick: assume read:write ratios. For most consumer products, reads dominate writes 10× to 200×. Twitter is 100:1, YouTube is 200:1, TinyURL is 100:1. Knowing this tells you whether to over-provision the read path (replicas, cache, CDN) or the write path (queue, sharding, write-back).

### Step 3 — Define system APIs

Two or three method signatures. They force you to declare what enters and leaves the system, and to surface design questions you'd otherwise skip.

```
postTweet(api_key, user_id, text, media_ids[], location?)
generateTimeline(api_key, user_id, since_id, count)
markFavorite(user_id, tweet_id, timestamp)
```

Notice the implicit decisions: `api_key` says you'll authenticate at the edge; `media_ids[]` says media uploads happen on a separate endpoint (you don't post the bytes through this API); `since_id` says you'll paginate using IDs not offsets (because timeline lengths change). Each tiny choice is interview signal.

### Step 4 — Data model

Just sketch the major entities and how they relate. You're trying to:

- Surface relationships that will hurt at scale (many-to-many, hot rows).
- Decide where strong consistency matters (financials, ticketing) vs eventual is fine (likes, view counts).
- Bias whether you'll go SQL or NoSQL.

Don't list every column. Five entities, two relationships, types and approximate sizes is enough.

```
User       : user_id, name, email, created_at         (~70 B)
Tweet      : tweet_id, user_id, text, media_ids, created_at  (~300 B)
Follow     : follower_id, followee_id                 (8 B)
Favorite   : user_id, tweet_id, ts                    (16 B)
```

If you go NoSQL (Cassandra, DynamoDB), describe access patterns instead of relations: *"key tweet_id → tweet body; key user_id → list of tweet_ids in time order."*

### Step 5 — High-level design

Draw 5-8 boxes. Don't draw more. The point is to name the components and the arrows between them, not to commit to which gRPC library you'll use.

```
[Client] ──► [CDN] ──► [Load Balancer] ──► [API Servers]
                                              │  │  │
                                              ▼  ▼  ▼
                          [Cache (Redis)]  [Metadata DB]  [Blob Storage]
                                              │
                                              ▼
                                          [Async Queue] ─► [Workers]
```

Mention the obvious cross-cutting bits — load balancer, cache, CDN, observability — but don't dwell. The interviewer wants to see the *shape* of your system.

### Step 6 — Deep dive

The interviewer will pick 1-2 components and push. Common deep-dive prompts:

- **Sharding**: "How do you partition?" Answer with hash, range, or directory; explain rebalancing; mention consistent hashing.
- **Hot keys / hot users**: "What if Justin Bieber tweets?" Answer with celebrity fanout strategy, caching, or sharding-by-tweet-id.
- **Cache invalidation**: "How do you keep the cache fresh?" Answer with TTLs + explicit invalidate-on-write, mention stampedes.
- **Failure modes**: "What if Cassandra goes down?" Answer with the replication factor, the quorum, the failover behaviour.

This is where you signal seniority. Junior candidates explain the textbook; senior candidates explain *the trade-off they chose and why*.

### Step 7 — Bottlenecks and evolution

Close with: "If we 10× the load, what breaks first?" Walk through the system identifying the next constraint and how you'd address it. Examples:

- "At 10× write QPS, our primary DB tips over → we shard by user_id and introduce a write queue."
- "At 10× users, the timeline pre-generation gets expensive → we lazy-generate for inactive users and use LRU."
- "At 10× regions, cross-region latency hurts → multi-master with conflict resolution or regional partitioning."

Also call out single points of failure (KGS, the load balancer itself, the cache coordinator) and how you'd add redundancy.

## What graders actually grade

You'll get scored on five things, roughly:

1. **Problem framing.** Did you clarify? Did you scope?
2. **Quantitative reasoning.** Are your numbers right (within an order of magnitude)?
3. **Component choice.** Do you know what each piece is for, and what its alternatives are?
4. **Trade-off awareness.** Can you name what you're giving up?
5. **Communication.** Are you driving the conversation, or being pulled?

Notice "correct answer" isn't on the list. There is no single right answer. There are well-justified answers and unjustified ones.

## Common candidate failures

- **Jumping to the picture.** Drawing the architecture in minute 2 means you'll be re-drawing in minute 10. Always estimate first.
- **Listing technologies.** "We'll use Kafka, Spark, Cassandra, Redis, Elasticsearch…" — without saying *why* — is a smell. Pick the simplest thing that works and justify each addition.
- **Skipping the numbers.** "It'll be a lot of traffic" is not an estimate.
- **No hot-path analysis.** If your design treats every tweet equally, you'll fail when a celebrity tweets. Mention skew.
- **Hand-waving consistency.** Saying "we'll use eventual consistency" without saying *what stale means here* is hand-waving. If a user retweets and refreshes, do they see their retweet?
- **Ignoring failure.** What happens when a server dies? When the cache is empty? When the network partitions?
- **Over-engineering.** You don't need a multi-region active-active setup for TinyURL. Match complexity to requirements.

## A useful default toolkit

For the canonical "build a read-heavy social product" question, your default stack should be:

```
Client → CDN → LB (L7) → API servers (stateless, autoscaling)
        ↓
 Cache layer (Redis) ─── pre-warmed for hot reads
        ↓
 Primary DB (Postgres or Cassandra) ─── sharded by primary key
        ↓
 Blob store (S3 / equivalent) ─── for media
        ↓
 Async pipeline (Kafka → workers) ─── for fanout, analytics, search indexing
```

Memorise this. It's the answer to about half of interview prompts. The interview is then about *justifying* and *modifying* it.

## Summary

| Step | Time | Key output |
|---|---|---|
| 1. Clarify | 5 min | A bounded scope, FR + NFR list |
| 2. Estimate | 5 min | QPS, storage, bandwidth, cache size |
| 3. APIs | 5 min | 2-3 method signatures |
| 4. Data model | 5 min | 5 entities, relationships, sizes |
| 5. High-level | 10 min | 5-8 boxes diagram |
| 6. Deep-dive | 10 min | Trade-off-led explanation of 2 components |
| 7. Bottlenecks | 5 min | "What breaks at 10×" walkthrough |

Practice the framework on three problems before your interview: TinyURL (easy), Instagram (medium), Twitter (hard). After three, the muscle memory kicks in.

Next: the characteristics every distributed system trades off.
