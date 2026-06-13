# 2.2 — Gathering Requirements

> Half of an LLD interview is failed before any class is drawn — it's failed in the first five minutes when the candidate dives into design without knowing what they're building. This chapter is a checklist for converting "design X" into a numbered list of crisp requirements.

## Why requirements come first

Two reasons.

**One:** the problem statement is intentionally under-specified. "Design a parking lot" can mean a single-floor structure with cash payment or a multi-tenant SaaS for stadium operators. Without clarification, you'll burn 20 minutes designing the wrong thing.

**Two:** interviewers explicitly grade requirement-gathering. The signal they're looking for: *does this candidate know what to ask?* A senior engineer joining a new project, with no context, must ask the right questions of stakeholders. Your interviewer is play-acting a confused product manager and watching how you draw out the spec.

The deliverable for this step is a **numbered list of requirements** ("R1: every book has a unique ID", "R2: members can borrow up to 5 books"). This list becomes a contract for the rest of the design.

## A taxonomy of clarifying questions

Below is a portable checklist. In an interview you won't ask all of them; pick the ones that *change* the design.

### Scope

- **Single instance or multi-tenant?** Are we designing one parking lot or a platform for many?
- **Online or offline?** Is this a desktop app, a SaaS, or an embedded system?
- **Read-heavy or write-heavy?** Influences caching and indexing choices.
- **What's explicitly out of scope?** "I don't want you to design the payment processor itself, just the integration."

### Actors

- **Who are the human users?** Customers, employees, admins, integrations?
- **Are there non-human actors?** System (cron, scheduler), external services, hardware sensors?
- **What can each role do?** Sometimes a question like "can a member also be an admin?" exposes orthogonal vs. hierarchical role models.

### Domain entities

- **What are the core "things" in this domain?** A library has Books, Members, Loans. A chess game has Pieces, Boards, Moves.
- **What variations exist?** "Are there different book formats — physical, audio, ebook?"
- **Identity and uniqueness?** "Does every book have an ISBN? Is barcode the per-copy identifier?"
- **Lifecycle?** "When a member is suspended, do their existing loans stay active?"

### Operations / use cases

- **What are the top user actions?** Borrow, return, reserve, renew — those four cover 80% of a library's behaviour.
- **Are there bulk operations?** "Can a librarian return all overdue books at once?"
- **Edits, deletes, archives?** Soft delete vs. hard delete is a design choice with downstream impact.

### Limits and policies

- **Caps and rate-limits.** "How many books can one member borrow?" — this often becomes a constant.
- **Time bounds.** "How long can a book be held?"
- **Grace periods, escalation thresholds.** "When does an overdue book trigger a fine?"

### Search and reporting

- **What can be searched, and by what?** Title, author, subject, publication date — each is potentially an index.
- **What reports does the system produce?** Periodic, on-demand, real-time?

### Non-functional requirements

- **Concurrency.** Multiple users editing the same record — first-write-wins, optimistic locking, pessimistic?
- **Consistency.** Strong vs. eventual? Often "strong" for booking systems, "eventual" for social feeds.
- **Latency.** Is this user-facing (sub-second) or batch (overnight)?
- **Audit / log.** Must every action be retained for compliance?
- **Notifications.** Sync (block until sent) or async (queue)?
- **Localisation, accessibility, internationalisation.**
- **Security.** PCI for payments? PII handling for users? GDPR for EU customers?

### Integration

- **External systems.** Payment processors, identity providers, email/SMS, third-party feeds.
- **APIs.** Is the system serving a UI, a public API, or both?

## How to ask

Three habits separate strong candidates from weak ones:

**1. Ask before assuming.** Don't say "I'm going to assume credit card payment only." Say "Should the system support multiple payment methods, or just credit card for v1?"

**2. Constrain the scope.** When the interviewer waves a question off ("don't worry about that"), explicitly note that you're scoping it out. "Okay, so we'll treat external authentication as a black box."

**3. Time-box your questions.** Don't grill the interviewer for 15 minutes. Move on after 5-8.

## A worked example — parking lot

The problem: *"Design a parking lot."*

A junior engineer's mistake: immediately listing classes. `ParkingLot`, `Car`, `Spot`, `Ticket`...

A senior engineer's first move: clarifying questions.

```
- Is this single-floor or multi-floor?
- How many entry/exit points?
- Are vehicle types restricted to cars, or include motorcycles, trucks?
- How is payment handled — cash, credit card, both?
- Is there a notion of "reserved" spots (e.g., handicapped)?
- Are electric vehicles supported, and do they need charging infrastructure?
- Is the pricing flat or time-based? Different by vehicle?
- Is there an attendant, or fully automated?
- Does the system show real-time availability anywhere?
- Are there multiple parking lots to manage from one system?
```

After clarifying, the requirements you arrive at might be:

> **R1.** The parking lot has multiple floors.
>
> **R2.** Multiple entry and exit points exist.
>
> **R3.** Each floor has multiple parking spots of types: handicapped, compact, large, motorcycle, electric.
>
> **R4.** Vehicle types supported: car, truck, van, motorcycle. Electric vehicles park at electric spots and may charge.
>
> **R5.** Customers receive a ticket on entry and pay on exit (or at info portal on each floor).
>
> **R6.** Payment: cash or credit card.
>
> **R7.** Pricing: per-hour, tiered (e.g., $4 first hour, $3.50 next two, $2.50 thereafter).
>
> **R8.** A display board on each floor shows free spots per type.
>
> **R9.** System rejects entry if the lot is full; displays "FULL" on the entrance.
>
> **R10.** Per-floor and per-spot-type counts must update in real time.

That list is now a contract. Every class and method in the design will be traceable back to one or more R-numbers, and the interviewer can challenge any single one ("how would R6 evolve if we added Apple Pay?") without ambiguity.

## A worked example — Stack Overflow

The problem: *"Design Stack Overflow."* Very different domain; same checklist.

After clarifying:

> **R1.** Anonymous guests can search and view questions.
>
> **R2.** Members (logged-in users) can ask questions, answer, comment.
>
> **R3.** Questions, answers, comments support upvotes and downvotes.
>
> **R4.** Members earn reputation points: +10 for an upvoted answer, +5 for an upvoted question.
>
> **R5.** Members earn badges for milestones (e.g., "great question").
>
> **R6.** Questions can carry tags; tags drive search.
>
> **R7.** Questions can have bounties (a member spends reputation to attract attention).
>
> **R8.** Members can flag content for moderator attention.
>
> **R9.** Moderators can close, delete, or restore questions.
>
> **R10.** The system identifies most-used tags.

Notice these requirements omit a lot of real-world Stack Overflow features — chat, user profiles, edit history. That's intentional. **Always cut scope first.** The interviewer can later say "now let's add edit history" and you can extend the design rather than starting over.

## Distinguishing functional from non-functional

A useful sub-divide of the requirement list:

- **Functional.** What the system does. "Members can borrow up to 5 books."
- **Non-functional.** How well it does it. "Search results return in under 200ms."

In a 45-minute LLD interview, you'll mostly produce functional requirements. But if you spot a non-functional one ("the parking lot must update its display in real time"), call it out — it shapes the design (event-driven? polling?).

## Negotiating the scope down

A common interview moment: the interviewer hints that you've taken on too much. "Hmm, this is getting big. What would you defer?" That's a positive signal — the interviewer wants to see *judgement*, not omniscience.

Useful moves:

- "I'll defer the notification subsystem to phase 2; assume a single `Notifier` interface for now."
- "Let's not model the full payment processor — I'll have a `PaymentProcessor` that returns success/failure."
- "Reporting will be a separate concern — I'll just emit events that a future reporting subsystem can consume."

Each "defer" is itself a design statement: you're declaring a seam. Defending those seams is one of the things the interviewer is grading.

## Common pitfalls

- **Designing in your head while the interviewer talks.** You'll miss requirements. Listen first.
- **Skipping the System actor.** "Send overdue notifications" is initiated by the system, not a user.
- **Forgetting cancellations and refunds.** Most happy-path requirements have a sad-path twin. Cancelling a booking, refunding a payment, undoing a vote.
- **Premature concurrency talk.** Concurrency only matters at certain inflection points (booking the same seat, voting twice). Don't open the topic if it's irrelevant.

## Summary

| Category | What to ask |
|---|---|
| Scope | Single vs. multi-tenant, online vs. offline, in/out-of-scope |
| Actors | Who uses it; include System |
| Entities | Core nouns and their variations |
| Operations | Top user actions, bulk ops, lifecycle |
| Limits | Caps, time bounds, grace periods |
| Search | What's indexed, by what fields |
| Non-functional | Concurrency, latency, audit, notifications, compliance |
| Integration | Payment, auth, email, third-party feeds |

Deliverable: a numbered R1..Rn list, time-boxed to 5-8 minutes.

Next: [Identifying Classes and Relationships](./03-identifying-classes-and-relationships.md) — turning the R-list into a class diagram.
