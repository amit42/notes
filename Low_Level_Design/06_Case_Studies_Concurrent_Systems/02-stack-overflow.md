# 5.2 — Stack Overflow

> Stack Overflow exercises **content modelling, role hierarchies, voting, reputation, badges, and notifications** — a richer social-system domain than the operational systems in chapter 5. The case study shines a light on the **Observer pattern** (badge awards), the role hierarchy (Guest → Member → Moderator → Admin), and how to model many-to-many relationships between content and metadata (tags, votes, flags).

## Problem statement

Design a **Q&A community** where users ask questions, others answer, votes drive a reputation system, and moderators curate.

## Requirements

> **R1.** Guests can search and view questions; they cannot post or vote.
>
> **R2.** Members can post questions, answer, comment.
>
> **R3.** Members can upvote / downvote questions, answers, comments.
>
> **R4.** Reputation: +10 for upvoted answer, +5 for upvoted question, -2 for downvotes (illustrative).
>
> **R5.** Badges awarded for milestones (e.g., first answer, 100 upvotes).
>
> **R6.** Tags categorise questions; members search by tag.
>
> **R7.** Bounties: a member spends reputation to draw attention to a question.
>
> **R8.** Flagging: members flag content for moderator review.
>
> **R9.** Moderators can close, delete, restore questions.
>
> **R10.** Identify most-used tags daily / weekly.

## Actors and use cases

```
              ┌─────────── Stack Overflow ────────────┐
              │                                        │
 Guest    ──►│ ( search questions )                   │
       ────►│ ( view question )                     │
              │                                        │
 Member   ──►│ ( all Guest use cases )                │
       ────►│ ( ask question )                       │
       ────►│ ( answer question )                    │
       ────►│ ( comment )                            │
       ────►│ ( vote )                               │
       ────►│ ( flag )                               │
       ────►│ ( add bounty )                         │
              │                                        │
 Mod      ──►│ ( all Member use cases )               │
       ────►│ ( close question )                     │
       ────►│ ( delete / restore question )          │
              │                                        │
 Admin    ──►│ ( block/unblock user )                 │
              │                                        │
 System   ──►│ ( send notifications )                 │
       ────►│ ( award badges )                       │
       ────►│ ( aggregate tag stats )                │
              └────────────────────────────────────────┘
```

## Identifying classes

Content hierarchy:

- **Question** — the root post.
- **Answer** — attached to a question.
- **Comment** — attached to a question or answer.
- **Tag** — category, many-to-many with questions.

Metadata:

- **Vote** — many-to-one to user and content.
- **Flag** — many-to-one to user and content.
- **Bounty** — attached to a question; consumes user reputation.
- **Badge** — milestone awarded to a member.

People:

- **Account** — base.
- **Guest**, **Member**, **Moderator**, **Admin** — roles.

System:

- **Notification** — outbound message.
- **SearchIndex** — efficient lookup.

The interesting modelling question: **shared post abstraction?** Question, Answer, and Comment all have content text, voting, flagging, and an author. Do they share a base class `Post`?

Pros: common code (voting, flagging) lives in one place.
Cons: comments don't have all the same features (no answers attach to comments).

In practice, **yes** — extract `Post` as an abstract base with `Question`, `Answer`, `Comment` as subclasses, and let `Question` have answers that `Answer` and `Comment` don't.

Enums:

```
enum QuestionStatus { OPEN, CLOSED, ON_HOLD, DELETED }
enum ClosingRemark  { DUPLICATE, OFF_TOPIC, TOO_BROAD, NOT_CONSTRUCTIVE,
                      PRIMARILY_OPINION_BASED }
enum AccountStatus  { ACTIVE, CLOSED, BLOCKED, BLACKLISTED }
```

## Class diagram (ASCII)

```
   ┌──────────────┐
   │   Account    │
   │──────────────│
   │ id, name     │
   │ status       │
   │ reputation   │
   └──────┬───────┘
          │
   ┌──────┼──────┬───────────┐
   │      │      │           │
 Guest  Member Moderator   Admin

         │ Member 1
         │ posts
         ▼ *
   ┌─────────────────┐
   │      Post       │ «abstract»
   │─────────────────│
   │ id, text        │
   │ createdAt       │
   │ author          │
   │ viewCount       │
   │ voteCount       │
   │ flagCount       │
   └────┬────────────┘
        │
        ├──▷ Question  (title, status, closingRemark, bounty, tags, answers)
        ├──▷ Answer    (parentQuestion, acceptedFlag)
        └──▷ Comment   (parent (Question or Answer))

   ┌──────────┐      *    *     ┌──────────┐
   │ Question │─────────────────│   Tag    │
   └─────┬────┘                  │──────────│
         │ 1                     │ name     │
         │ has 0..1              │ desc     │
         ▼                       │ stats    │
   ┌──────────┐                  └──────────┘
   │ Bounty   │
   │──────────│
   │ amount   │
   │ expiry   │
   └──────────┘

   ┌─────────────┐
   │   Vote      │     ┌─────────────┐
   │─────────────│     │    Flag     │
   │ author      │     │─────────────│
   │ post        │     │ author      │
   │ direction   │     │ post        │
   └─────────────┘     │ reason      │
                       └─────────────┘

   ┌──────────┐
   │  Badge   │
   │──────────│
   │ name     │
   │ desc     │
   └──────────┘
```

## Reputation flow (observer-style)

Each vote on a `Post` triggers a reputation update for the author:

```
Member votes ─► Vote created
              │
              └─► VoteObserver listens
                    │
                    ├─► author.reputation += rep_change
                    │
                    └─► BadgeEvaluator checks thresholds
                          │
                          └─► if threshold crossed, award Badge
                                │
                                └─► Notifier sends notification
```

The chain:

- `Question.upvote(member)` creates a `Vote`.
- `Vote` creation publishes an event.
- `ReputationListener` updates the author's reputation.
- `BadgeAwarder` checks if the author now qualifies for a new badge.
- `Notifier` informs the author.

Each listener is independent — they observe the vote event and react. This is the **Observer pattern** in production form.

## Key sequence — answering a question and earning reputation

```
   Member       Question     Answer      Vote     Author    BadgeAwarder    Notifier
   │ addAnswer(content)
   │────────────►│           │           │         │          │              │
   │             │ create(content, this, member)
   │             │──────────►│           │         │          │              │
   │             │           │           │         │          │              │
   │◄── answer ──│           │           │         │          │              │
   │
   .   (later, someone else upvotes)
   │
   OtherMember  Answer
   │ upvote()    │
   │────────────►│
   │             │ create Vote(+1, this, otherMember)
   │             │──────────────────────►│           │
   │             │                       │           │ +10 reputation
   │             │                       │           │──────►│
   │             │                       │           │       │ check thresholds
   │             │                       │           │       │──┐
   │             │                       │           │       │◄─┘ "Great Answer" achieved
   │             │                       │           │       │ award badge
   │             │                       │           │       │────────►│
   │             │                       │           │       │         │ notify(member)
   │             │                       │           │       │         │────────►│
```

## State diagram — Question lifecycle

```
              ●
              │
              ▼
         (  OPEN  )
            │ │ │
            │ │ │
            │ │ └─ flagged-and-closed-by-mod ─► ( CLOSED )
            │ │
            │ └── voted-to-delete ──► ( ON_HOLD )
            │                            │
            │                            ├─ restored ──► ( OPEN )
            │                            └─ confirmed-delete ──► ( DELETED ) ──► ◎
            │
            └── owner-deletes ──► ( DELETED ) ──► ◎
```

## Design pattern callouts

- **Observer.** Vote creation publishes events; reputation update, badge award, and notification are independent observers. This is the highest-value pattern in this design.
- **Strategy.** Notification channels (email, in-app, push) are strategies.
- **State (light).** `Question.status` enum with transition methods.
- **Composite (sort of).** Comments can attach to questions or answers — a polymorphic parent reference.
- **Factory.** Producing the right `Notification` subclass per channel.

## Code skeleton

```java
public abstract class Post {
    protected String id;
    protected String text;
    protected Instant createdAt;
    protected Member author;
    protected int viewCount;
    protected int voteCount;
    protected int flagCount;
    protected List<Comment> comments = new ArrayList<>();

    public synchronized void vote(Member voter, VoteDirection dir) {
        // de-dupe: voter can vote only once
        Vote v = new Vote(voter, this, dir);
        voteCount += dir.delta();
        EventBus.publish(new VoteEvent(v));
    }

    public synchronized void flag(Member flagger, FlagReason reason) {
        new Flag(flagger, this, reason);
        flagCount++;
    }
}

public class Question extends Post {
    private String title;
    private QuestionStatus status;
    private ClosingRemark closingRemark;
    private Bounty bounty;
    private Set<Tag> tags;
    private List<Answer> answers = new ArrayList<>();

    public Answer answer(Member member, String content) {
        Answer a = new Answer(content, this, member);
        answers.add(a);
        return a;
    }

    public void close(Moderator mod, ClosingRemark remark) {
        this.status = QuestionStatus.CLOSED;
        this.closingRemark = remark;
    }
}

public class ReputationListener {
    @Subscribe
    public void onVote(VoteEvent e) {
        Vote v = e.vote();
        int delta = v.direction() == VoteDirection.UP ?
            (v.post() instanceof Answer ? +10 : +5) : -2;
        v.post().getAuthor().addReputation(delta);
        EventBus.publish(new ReputationChangeEvent(v.post().getAuthor()));
    }
}

public class BadgeAwarder {
    @Subscribe
    public void onReputationChange(ReputationChangeEvent e) {
        Member m = e.member();
        for (Badge candidate : Badge.allBadges()) {
            if (candidate.qualified(m) && !m.hasBadge(candidate)) {
                m.award(candidate);
                EventBus.publish(new BadgeAwardedEvent(m, candidate));
            }
        }
    }
}
```

## Common pitfalls

- **One class per post type with copy-pasted vote/flag code.** Extract `Post` base.
- **Reputation embedded in vote logic.** Decouple: vote produces event, reputation listener reacts.
- **Synchronous notifications.** Notifications should be async; otherwise voting blocks on email delivery.
- **Vote without de-duplication.** A user can't vote twice on the same post. Enforce at the model level.
- **Bounty without ledger.** Spending reputation on a bounty must be auditable.
- **Forgetting moderator role.** Privileges are critical — model them via inheritance or a permission set.

## Extension exercises

- **Edit history.** Posts can be edited; track who edited what and when.
- **Duplicate questions.** A question can be marked as a duplicate of another (closing remark).
- **Tag synonyms and tag pages.** A tag has alias names; navigation pages aggregate.

## Summary

| Concept | Choice |
|---|---|
| Post hierarchy | `Post` abstract base + `Question`, `Answer`, `Comment` |
| Reputation flow | Event bus + observers |
| Roles | `Account` base + role classes (or composition) |
| Voting | Synchronised, de-duplicated |
| Patterns | Observer, Strategy, State (light), Factory |

Next: [Cricinfo](./03-cricinfo.md).
