# 5.4 — Facebook (Social Network)

> The largest-domain case study in the tome. A social network exercises **graph modelling** (the friend graph), **newsfeed generation** (the famous push-vs-pull tradeoff), **content polymorphism** (post, photo, video, link, share), **interaction modelling** (likes, comments, reactions), and **privacy / scope** controls. Most LLD interviews on social networks fail because the candidate jumps straight to "Post has many Comments" without grounding the friend graph or the feed-fanout decision. Don't.

## Problem statement

Design a social network like Facebook where users connect with friends, post content, react and comment, and consume a personalised newsfeed.

## Requirements

> **R1.** Each user has a **profile** (name, email, dob, places lived, work, education).
>
> **R2.** Users can send **friend requests**, accept or reject them. Friendship is **mutual** (undirected) — unlike Twitter, which is directed.
>
> **R3.** Users can **post** text, photos, videos, and links. Posts have **privacy scope**: public, friends, friends-of-friends, only-me.
>
> **R4.** Other users can **like / react** and **comment** on posts they can see.
>
> **R5.** A **newsfeed** shows recent posts from a user's friends, ordered by recency / relevance.
>
> **R6.** Users can **message** each other (1:1 and group chat).
>
> **R7.** **Notifications** fire on friend request, like, comment, mention, message.
>
> **R8.** Users can **search** for other users by name.
>
> **R9.** Users can **block** another user — they cannot see each other.
>
> **R10.** A user can deactivate or delete their account.

Actors: **User**, **System** (feed generator, notification dispatcher, search indexer).

## Actors and use cases

```
              ┌──────────── Social Network ────────────┐
              │                                         │
 User    ───►│ ( view profile )                        │
       ────►│ ( send / accept friend request )        │
       ────►│ ( block / unblock user )                │
       ────►│ ( post content )                        │
       ────►│ ( like / react / comment )              │
       ────►│ ( view newsfeed )                       │
       ────►│ ( send message )                        │
       ────►│ ( search users )                        │
              │                                         │
 System ───►│ ( generate / refresh newsfeed )         │
       ────►│ ( dispatch notification )               │
       ────►│ ( index user for search )               │
              └─────────────────────────────────────────┘
```

## Identifying classes

Three sub-domains, kept separate:

**People and graph:**

- **User** — id, profile fields, status.
- **Profile** — value bag for biography fields.
- **FriendGraph** — the global friend relation. Adjacency representation; see [§ Friend graph](#friend-graph-modelling).
- **Block** — directed; if `A` blocks `B`, both directions of visibility are cut.
- **FriendRequest** — pending invite (`from`, `to`, status, requestedAt).

**Content:**

- **Post** — abstract. `TextPost`, `PhotoPost`, `VideoPost`, `LinkPost`, `Share` (a wrapper over another post).
- **Comment** — author, body, timestamp, attached to a `Post`.
- **Reaction** — author, type (`LIKE`, `LOVE`, `WOW`, `SAD`, `ANGRY`), timestamp; one per (user, post).
- **PrivacyScope** — value: `PUBLIC` / `FRIENDS` / `FRIENDS_OF_FRIENDS` / `ONLY_ME` / `CUSTOM(list)`.

**Feed and messaging:**

- **Newsfeed** — a per-user materialised list of recent visible posts.
- **FeedGenerator** — abstract; concrete: `PushFanoutGenerator`, `PullFanoutGenerator`, `HybridGenerator`. See [§ Feed generation](#newsfeed-generation).
- **Message**, **ChatThread** — 1:1 or group messaging.

**System:**

- **Notification** — outbound message envelope.
- **Notifier**, with channel implementations.
- **SearchIndex** — name-prefix index over users.

Two modelling questions:

1. **Should `Post` and `Comment` share a base?** Both have author, body, timestamp, reactions. Yes — extract an abstract `Content`. But `Comment` doesn't have its own privacy scope (inherits from the parent post) and can't be shared independently. So the inheritance is *narrow* — author / body / timestamp / reactions only.
2. **`Share` — is it a `Post` subtype or a relation?** Pragmatically a `SharePost` that wraps a `Post` reference plus optional commentary. Trying to model it as a many-to-many edge loses the user's added commentary.

Enums:

```
enum FriendRequestStatus { PENDING, ACCEPTED, REJECTED, EXPIRED }
enum ReactionType        { LIKE, LOVE, WOW, SAD, ANGRY }
enum PrivacyScope        { PUBLIC, FRIENDS, FRIENDS_OF_FRIENDS, ONLY_ME, CUSTOM }
enum AccountStatus       { ACTIVE, DEACTIVATED, BLOCKED, DELETED }
```

## Friend graph modelling

Friendship is **undirected** (unlike Twitter "follow", which is directed). Adjacency list is the natural representation:

```java
public class FriendGraph {
    // userId → set of friend userIds. Concurrent for safety.
    private final Map<UserId, Set<UserId>> adjacency = new ConcurrentHashMap<>();

    public void connect(UserId a, UserId b) {
        if (a.equals(b)) return;                                   // no self-friend
        adjacency.computeIfAbsent(a, k -> ConcurrentHashMap.newKeySet()).add(b);
        adjacency.computeIfAbsent(b, k -> ConcurrentHashMap.newKeySet()).add(a);
    }

    public void disconnect(UserId a, UserId b) {
        Optional.ofNullable(adjacency.get(a)).ifPresent(s -> s.remove(b));
        Optional.ofNullable(adjacency.get(b)).ifPresent(s -> s.remove(a));
    }

    public Set<UserId> friendsOf(UserId u) {
        return adjacency.getOrDefault(u, Set.of());
    }

    /** BFS to depth N; useful for "people you may know" and FoF visibility. */
    public Set<UserId> withinDistance(UserId u, int n) {
        Set<UserId> visited = new HashSet<>(); visited.add(u);
        Queue<UserId> frontier = new ArrayDeque<>(); frontier.add(u);
        for (int d = 0; d < n && !frontier.isEmpty(); d++) {
            int level = frontier.size();
            for (int i = 0; i < level; i++) {
                UserId cur = frontier.poll();
                for (UserId nb : friendsOf(cur)) {
                    if (visited.add(nb)) frontier.add(nb);
                }
            }
        }
        visited.remove(u);
        return visited;
    }
}
```

Notes:

- **Adjacency set, not list.** Friendship has no duplicates and no order.
- **Both sides updated atomically.** If you store only one side and infer the other, eventual-consistency bugs follow.
- **At scale, this isn't in memory.** Real Facebook uses TAO — a graph store on top of MySQL + caches. For LLD interview purposes, in-memory adjacency is the right level. For scale design, see the [Backend tome](../../Backend/00_Index.md) on graph storage.

## Newsfeed generation

**The classic question.** Three approaches; each candidate should be ready to state them and pick one based on assumed read/write ratios.

### Push (fanout-on-write)

When user A posts, write a copy of the post id into every friend's feed-table. Read is a trivial `SELECT * FROM feed WHERE user_id = ? ORDER BY ts DESC LIMIT 50`.

- **Pros:** Read is one query. Latency stable.
- **Cons:** A celebrity with 10M followers writes 10M rows per post. Writes dominate. Storage explodes.

### Pull (fanout-on-read)

When user B opens their feed, query each friend's recent posts and merge. No materialised feed table.

- **Pros:** No write amplification. Storage cheap.
- **Cons:** Read is expensive — `O(F * postsPerFriend)`. Worse for users with many friends.

### Hybrid (the actual production choice)

Push for normal users; pull for celebrities. The cutoff is a follower-count threshold.

- **Pros:** Best of both worlds.
- **Cons:** Two code paths to maintain; consistency window at the boundary.

Cross-link: this trade-off appears verbatim in the [System Design tome](../../Backend/03_Architecture_Scalability/01-monolith-vs-microservices.md) under newsfeed fanout. There it's framed as a system-design decision; here it's framed as a Strategy choice.

```java
public interface FeedGenerator {
    List<PostId> generate(UserId viewer, int limit);
}

public class PushFanoutGenerator implements FeedGenerator {
    private final FeedStore feeds;  // pre-materialised per-user list
    @Override
    public List<PostId> generate(UserId viewer, int limit) {
        return feeds.recent(viewer, limit);
    }
}

public class PullFanoutGenerator implements FeedGenerator {
    private final FriendGraph graph;
    private final PostStore posts;
    @Override
    public List<PostId> generate(UserId viewer, int limit) {
        return graph.friendsOf(viewer).stream()
            .flatMap(f -> posts.recent(f, limit).stream())
            .sorted(Comparator.comparing(PostMeta::ts).reversed())
            .limit(limit)
            .map(PostMeta::id)
            .toList();
    }
}

public class HybridGenerator implements FeedGenerator {
    private static final int CELEBRITY_THRESHOLD = 100_000;
    private final FeedStore feeds;
    private final FriendGraph graph;
    private final UserDirectory users;
    private final PostStore posts;

    @Override
    public List<PostId> generate(UserId viewer, int limit) {
        // 1. Pre-fanned-out posts from normal friends.
        List<PostMeta> base = feeds.recentMeta(viewer, limit);
        // 2. Live-pull from celebrity friends.
        graph.friendsOf(viewer).stream()
             .filter(f -> users.get(f).followerCount() >= CELEBRITY_THRESHOLD)
             .flatMap(f -> posts.recent(f, limit).stream())
             .forEach(base::add);
        return base.stream()
                   .sorted(Comparator.comparing(PostMeta::ts).reversed())
                   .limit(limit)
                   .map(PostMeta::id)
                   .toList();
    }
}
```

## Privacy and visibility

Visibility is a **filter applied at read time** between the candidate post set and the viewer. Even if the feed generator pushes a post into your feed, the privacy check still runs on render — because privacy scope can change after publish.

```java
public class Visibility {
    public static boolean canSee(User viewer, Post post, FriendGraph g) {
        // Author blocked viewer (or vice-versa) → false.
        if (g.isBlocked(post.author(), viewer.id())) return false;
        switch (post.scope()) {
            case PUBLIC:               return true;
            case ONLY_ME:              return viewer.id().equals(post.author());
            case FRIENDS:              return g.friendsOf(post.author()).contains(viewer.id())
                                              || viewer.id().equals(post.author());
            case FRIENDS_OF_FRIENDS:   return g.withinDistance(post.author(), 2).contains(viewer.id());
            case CUSTOM:               return post.customAudience().contains(viewer.id());
            default:                   return false;
        }
    }
}
```

Block is its own concept — symmetric one-way cut. If A blocks B, neither sees the other's posts, neither can search the other, and any existing friendship is severed.

## Class diagram (ASCII)

```
                   ┌────────────────┐
                   │     User       │
                   │────────────────│
                   │ id, profile    │
                   │ status         │
                   └────┬────────┬──┘
                        │ 1      │ 1
                ◆ 0..*  │        │  ◆ 0..*
                        ▼        ▼
                  ┌──────────┐  ┌──────────┐
                  │   Post   │  │ChatThread│
                  │──────────│  │──────────│
                  │ id       │  │ members  │
                  │ author   │  │──────────│
                  │ body     │  │ messages │
                  │ scope    │  └────┬─────┘
                  │ ts       │       │ *
                  └────┬─────┘       ▼
              ◆ items │              Message
                  ▼ *
              ┌──────────┐  ┌────────────┐
              │ Comment  │  │  Reaction  │
              └──────────┘  └────────────┘

           FriendGraph (global)  ──── adjacency over Users
           Newsfeed   (per user) ──── built by FeedGenerator
           FeedGenerator ◁── PushFanout, PullFanout, Hybrid (Strategy)

           Post ◁── TextPost, PhotoPost, VideoPost, LinkPost, SharePost
```

## Key sequence — user posts; friends see it

```
 Alice    Post    FriendGraph    FeedStore    Notifier    Bob's app
   │ create(text, FRIENDS)
   │────────►│
   │         │ (persist post)
   │         │
   │         │ friendsOf(Alice)
   │         │────────────────►│
   │         │◄── [Bob, Carol, Dan] ──────
   │         │
   │         │ (push mode) appendToFeed(Bob, postId)
   │         │────────────────────────────►│
   │         │   ... and Carol, Dan ────────►│
   │         │
   │         │ notify(Bob, "Alice posted")  │
   │         │──────────────────────────────────────►│
   │
                                                            │ openFeed()
                                                            │────────►│ FeedStore.recent(Bob, 50)
                                                            │◄── [postIds, including Alice's] ──
                                                            │
                                                            │ for each post, Visibility.canSee()
                                                            │
                                                            │ render allowed posts
```

The interaction shows where the Strategy choice lives: the `(push mode)` step is the swap-out point. In pull mode, the post just persists; the work happens at `openFeed()`.

## State diagram — FriendRequest

```
        ●
        │
        ▼
   ( PENDING ) ── reject ──► ( REJECTED ) ──► ◎
        │
        │ accept
        ▼
   ( ACCEPTED ) ──► (graph edge added) ──► ◎
        │
        │ timeout (30d)
        ▼
   ( EXPIRED ) ──► ◎
```

## Design pattern callouts

- **Strategy.** `FeedGenerator` is the load-bearing strategy. Hybrid is the real-world choice; push and pull are the two endpoints.
- **Observer.** Notifications subscribe to "post created", "comment added", "request received" events.
- **Composite.** `SharePost` wrapping another `Post`.
- **Visitor / Polymorphism.** Rendering different `Post` subtypes — let each subtype expose its own render contract.
- **Iterator.** Walking the feed lazily, especially under pull-fanout.
- **State.** `FriendRequest`'s lifecycle.

## Common pitfalls

- **Directed-graph thinking.** Confusing Facebook (undirected friendship) with Twitter (directed follow). Different storage, different fanout properties.
- **Skipping privacy at render time.** Pushing a post to a feed-table doesn't make it visible — scope can change. Re-check on read.
- **One feed-generator strategy.** Candidates lock into push fanout because it's the simplest. State all three; pick hybrid; justify with "celebrities exist".
- **Mutating `Friendship` as if it has a class.** Friendship is an *edge* in the graph, not a long-lived object. `FriendRequest` is the object; the edge it produces is just a graph membership.
- **Block as "soft unfriend".** Block is symmetric *and* prevents future visibility from either side. Unfriend is symmetric but allows search and public posts.
- **No mention of TAO / graph store at scale.** If asked about scale, acknowledge in-memory adjacency doesn't work at 3B users. Cross-link to system design.

## Extension exercises

- **Groups / pages.** A `Group` is a many-to-many subgraph with its own privacy scope. Does it share the `FriendGraph`, or is it a separate graph?
- **People-you-may-know.** BFS depth 2 with a ranking signal (mutual count). Already supported by `FriendGraph.withinDistance`.
- **Reactions evolution.** Likes started as boolean; now five reactions; tomorrow custom emoji. Keep `Reaction` as an entity, not a counter.
- **Stories / ephemeral posts.** Posts with a TTL. New subtype + a background sweeper job.
- **Mentions and tagging.** Add a `Mention` entity (`post`, `mentioned user`). Triggers a notification for the mentioned user *even if they can't otherwise see the post* — gives them a chance to react.

## Summary

| Concept | Choice |
|---|---|
| Friend graph | Undirected adjacency-set; mutual update on connect/disconnect |
| Block | Symmetric edge cut; checked at every visibility decision |
| Post types | Abstract `Post` with `Text/Photo/Video/Link/Share` subtypes |
| Reactions | Entity, not counter; one per (user, post) |
| Newsfeed | `FeedGenerator` strategy: push / pull / hybrid |
| Privacy | Scope on post + per-read `Visibility.canSee()` filter |
| Patterns | Strategy (feed), Observer (notification), Composite (share), State (friend request) |

If the [Stack Overflow](./02-stack-overflow.md) case study taught content modelling, Facebook teaches **graph plus content plus a hard scaling decision**. The feed-fanout discussion is what distinguishes a routine answer from a memorable one.

For system-level depth on social-graph storage and feed scaling, cross-read the [Backend tome](../../Backend/00_Index.md) — they're the same problem at different zoom levels.

Next: [Games](../07_Case_Studies_Games/01-chess.md) for Chess and Blackjack, or revisit [Cricinfo](./03-cricinfo.md) for another large-domain content problem.
