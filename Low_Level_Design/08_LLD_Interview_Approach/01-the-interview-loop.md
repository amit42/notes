# 7.1 — The LLD Interview Loop

> The case studies in chapters 4-6 are the *content*. This chapter is about the *meta* — how to actually run a 45-minute LLD interview without panic, without burning time, and without burying the interviewer in detail. It's a checklist plus a few habits.

## The four phases

A typical LLD interview is a 45-minute conversation. Roughly:

| Phase | Time | What you do |
|---|---|---|
| **Clarify** | 0-7 min | Ask questions; produce a numbered requirements list |
| **Sketch** | 7-25 min | Draw the class diagram; identify key methods and relationships |
| **Walk through** | 25-35 min | Pick one or two use cases; sequence/activity diagram |
| **Extend & discuss** | 35-45 min | Discuss patterns, trade-offs, extensions; optional code skeleton |

You don't have to be religious about the timing; some interviewers want code, others don't. But mentally allocating budgets prevents the most common failure: spending 25 minutes on requirements and running out of time for the actual design.

## Phase 1 — Clarify (5-8 minutes)

### Your goal

Convert the one-line problem into a numbered R1..Rn list. Confirm it with the interviewer before moving on.

### The checklist

(From [Gathering Requirements](../03_OOD_Process/02-gathering-requirements.md).)

- Scope (single instance vs. multi-tenant; online vs. offline).
- Actors (human roles + the System actor).
- Core entities (the domain nouns).
- Operations (top user actions).
- Limits (caps, time-bounds, grace periods).
- Search and reporting.
- Non-functional (concurrency, audit, security, notifications).
- Integration (payment, email, third-party).

### Habits

- **Don't dive into design while asking questions.** Listen, write, confirm.
- **Time-box yourself.** After ~7 minutes, say "I think I have enough; let me start designing — please correct me if any of these are wrong."
- **Mirror the requirements back.** "So we have ten requirements: R1 multi-floor parking, R2 multiple entry/exit, R3 spot types... R10 admin can edit pricing. Anything I missed?"

## Phase 2 — Sketch (15-20 minutes)

### Your goal

Produce a class diagram that satisfies every requirement and has clear relationships.

### Method

1. **List candidate classes** — circle the nouns from your requirements. Cut to 8-15 entities.
2. **Decide abstraction kind** for each — concrete, abstract base, interface.
3. **Wire relationships** — association, aggregation, composition, inheritance.
4. **Add multiplicities** — 1, *, 0..1, m..n.
5. **List key methods** — the verbs from your requirements.
6. **Identify enums** — closed sets like status fields.

Think out loud the whole time. The interviewer is grading *how you think*, not just the final diagram.

### Habits

- **Start with the central entity** (Library, ParkingLot, Hotel). Build outward.
- **Don't get lost in attributes.** "Book has ISBN, title, author, subject, publishDate" is enough; you don't need every field.
- **Skip getters/setters in the diagram.** Universally assumed.
- **Use sticky enums.** Status, type, kind — they're all enum candidates. Pull them out into a side panel on your diagram.

### Common interviewer pushbacks

- **"What if we add X?"** — You should be able to answer by pointing to where the extension goes. If you can't, your abstraction boundaries are wrong.
- **"Why two classes?"** — Be ready to defend `Book` vs. `BookItem`, `CinemaHallSeat` vs. `ShowSeat`. The split has a reason.
- **"Could this be simpler?"** — Sometimes a yes-and-here's-why-it-isn't is right; sometimes the interviewer is hinting at over-engineering. Read the room.

## Phase 3 — Walk through (8-10 minutes)

### Your goal

Validate the class diagram by tracing one or two key use cases as sequence or activity diagrams.

### Which use case?

- **Pick the most central interaction.** "Borrow a book", "place an order", "make a move".
- **Optionally pick one edge case.** "Cancel a booking with refund", "moderator closes a question".

### Method

For each, draw lifelines for the participating classes and message arrows for the calls. See [Sequence Diagrams](../04_UML_and_Diagrams/02-sequence-diagrams.md).

### Habits

- **Show only architecturally interesting calls.** Skip pure getters; show what's load-bearing.
- **Surface missing methods.** "Ah, I need `Booking.cancel()` — let me add that to the class diagram." This is *exactly* the kind of self-correction interviewers reward.
- **Annotate where errors / timeouts go.** "If payment fails, I'd release the seat hold here."

## Phase 4 — Extend and discuss (5-10 minutes)

### Your goal

Show judgement: what patterns apply, what could be different, what the next change would look like.

### Topics to volunteer

- **Patterns.** "Booking lifecycle is a small State machine; I'd use an enum + transition methods in code." (See [Patterns in Practice](../03_OOD_Process/04-patterns-in-practice.md).)
- **Trade-offs you considered.** "I split `Book` and `BookItem` because their lifecycles differ; one is bibliographic, one is physical."
- **Extension points.** "If we wanted to add e-books, I'd subclass `BookItem` into `EBookItem` with a different return flow — no other class would change."
- **Things you deliberately omitted.** "I haven't modelled multi-branch libraries; that would require a `Branch` class that owns racks."

### Habits

- **Don't bury the lead.** If you're proud of a design choice, say so explicitly: "I want to highlight that the design honours OCP for vehicle types — adding electric was a one-class change."
- **Acknowledge uncertainty.** "I'd want to discuss with the team whether `Account` should be inheritance or composition; the trade-off is..."
- **Accept feedback gracefully.** If the interviewer says "I'd flatten this", don't argue defensively. Ask why; learn.

## Anti-patterns: what *not* to do

From the source courses and from years of interview feedback:

- **Don't start coding before designing.** "Let me just write some Java" — instant red flag.
- **Don't go silent.** If you're stuck for 30 seconds, narrate: "I'm trying to decide whether `Fine` should be a class or a field; my instinct is class because it has lifecycle..."
- **Don't fabricate.** If you don't know what a pattern does, don't name it. "I think this would be Strategy; can you remind me?" is fine; "I'd use the Memento here" when you don't know what Memento is, is fatal.
- **Don't get lost in language detail.** Don't argue Java vs. Python vs. C++; pick one and move on.
- **Don't add patterns gratuitously.** Naming six patterns in a 45-minute interview suggests you're listing, not designing.
- **Don't skip the System actor.** Notifications and scheduled jobs need an actor — easy points lost.

## What the interviewer is watching for

A senior engineer is checking four boxes:

1. **Clarification.** Did you ask good questions? Or did you charge ahead?
2. **Decomposition.** Are your classes well-chosen? Do they have clear responsibilities?
3. **Trade-offs.** Did you articulate why you made specific choices? Can you defend or revise them?
4. **Communication.** Did you think out loud? Were you collaborative or defensive?

Notice that *getting the right answer* is not on the list. There's no "right answer" — there are reasonable designs and unreasonable ones. The interviewer is grading process, not output.

## Recovering from a stuck moment

You will get stuck. Habits for getting un-stuck:

- **Re-read the requirements.** Often the missing piece is in R6.
- **Walk through a concrete scenario.** "Member Bob wants to borrow Book X — what happens?" The concrete case usually unblocks the abstract design.
- **Ask the interviewer for a nudge.** "I'm torn between two options; can you tell me which constraint matters more here?" They're not your enemy; they want you to succeed.
- **Take 30 seconds of silence.** If you've been talking for 10 minutes straight, the interviewer is fine with a deliberate pause.

## Pre-interview prep (the 3-month version)

If you have weeks-to-months to prepare:

- **Read this tome cover to cover.** Internalise the principles and process.
- **Read the [Software Design Patterns](../02_Design_Patterns/00_Index.md) tome.** Especially the eight highest-frequency patterns from [Patterns in Practice](../03_OOD_Process/04-patterns-in-practice.md).
- **Practice all 12 case studies** in chapters 4-6. Don't just read; actually draw the diagrams. Pause partway through each and try to complete it on your own.
- **Mock with a friend.** Or record yourself talking through a problem; play it back and critique.
- **Pick two languages and stay fluent.** Most candidates use Java; Python is also accepted. Don't switch mid-interview.

## Pre-interview prep (the night-before version)

If the interview is tomorrow:

- **Re-read this chapter and [The Design Loop](../03_OOD_Process/01-the-design-loop.md).**
- **Review the [eight common patterns](../03_OOD_Process/04-patterns-in-practice.md).** Know the trigger phrases that suggest each one.
- **Skim three case studies in the same family as expected questions** (e.g., if you expect a booking-style question, skim Library, Hotel, Movie).
- **Sleep.** Tired candidates make worse calls than rested ones.

## A worked walkthrough

The next chapter, [Worked Walkthrough](./02-worked-walkthrough.md), goes through one complete interview problem from "design a meeting scheduler" to a complete class diagram, sequence diagram, and pattern discussion — exactly how an actual interview would unfold.

## Summary

| Phase | Time | Output |
|---|---|---|
| Clarify | 5-8 min | R1..Rn list |
| Sketch | 15-20 min | Class diagram |
| Walk through | 8-10 min | One sequence/activity diagram |
| Extend & discuss | 5-10 min | Pattern callouts, trade-offs, extensions |

Habits that pay off:

- Think out loud.
- Time-box yourself.
- Mirror requirements back to confirm.
- Surface missing methods during walkthrough.
- Acknowledge uncertainty.
- Volunteer patterns + trade-offs explicitly.

Next: [Worked Walkthrough](./02-worked-walkthrough.md) — an end-to-end interview transcript.
