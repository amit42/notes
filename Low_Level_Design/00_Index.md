# Low-Level Design — A Refined Study Tome

## What this tome covers

Low-level design (LLD) is the discipline of translating a fuzzy problem statement into **classes, interfaces, attributes, methods, and relationships** that other engineers can read, change, and extend. It sits between *high-level / system design* (which sketches services, queues, databases, scaling) and *implementation* (which writes the actual code).

In an LLD interview, the expectation is:

- Listen to a one-paragraph problem ("design a parking lot").
- Tease out requirements through clarifying questions.
- Identify actors, use cases, and core entities.
- Sketch a class diagram and explain the relationships.
- Walk through one or two key interactions (sequence or activity).
- Show how SOLID and a couple of design patterns shape the structure.
- Optionally hand-roll a class skeleton in Java/Python/C++.

That is exactly what this tome trains.

## Reading paths

### Cover to cover (recommended for interview prep)

1. [01 Principles](./01_Principles/01-solid.md) — the through-line: SOLID, DRY, KISS, YAGNI, coupling, cohesion. Internalise these first.
2. [02 Design Patterns](./02_Design_Patterns/00_Index.md) — the named solutions that embody those principles: the 23 GoF patterns (creational, structural, behavioral). Learn the vocabulary before the case studies invoke it.
3. [03 OOD Process](./03_OOD_Process/01-the-design-loop.md) — the disciplined method: requirements → use cases → classes → interactions.
4. [04 UML and Diagrams](./04_UML_and_Diagrams/01-class-diagrams.md) — class, sequence, activity, state diagrams, all in ASCII. Learn to draw these without tooling.
5. [05 Case Studies — Domain Modeling](./05_Case_Studies_Domain_Modeling/01-library-management.md) — Library, Parking Lot, Hotel, Movie Booking, Restaurant, Elevator, Amazon.
6. [06 Case Studies — Concurrent / Stateful Systems](./06_Case_Studies_Concurrent_Systems/01-atm.md) — ATM, Stack Overflow, Cricinfo, Facebook.
7. [07 Case Studies — Games](./07_Case_Studies_Games/01-chess.md) — Chess, Blackjack, Online Stock Brokerage.
8. [08 LLD Interview Approach](./08_LLD_Interview_Approach/01-the-interview-loop.md) — a checklist and example walk-through.

### As a desk reference

Each case study is self-contained: requirements, actors and use cases, class diagram (ASCII), key interaction, code skeleton. Jump straight to the one you need.

### For day-to-day work

Read [01 Principles](./01_Principles/01-solid.md) and [03 OOD Process](./03_OOD_Process/01-the-design-loop.md). Skim the case studies for vocabulary ("ah, that's a `BookLending` / `Reservation` split"). Skip the interview chapter.

## How this tome relates to the others

LLD draws on material from two sibling books in this collection — and assumes you have at least skimmed them:

| Topic | Tome | Why |
|---|---|---|
| Classes, inheritance, polymorphism, RAII | [Cpp/03_OOP](../Cpp/03_OOP/01-classes-and-access.md) | LLD assumes OOP fluency |
| Services, scaling, distributed systems | [Backend](../Backend/00_Index.md) | Sister discipline; LLD is one zoom level deeper |

The 23 GoF patterns now live inside this tome as [02 Design Patterns](./02_Design_Patterns/00_Index.md). When a case study says "use a Strategy" or "this is the State pattern", that chapter has the depth treatment; the case studies focus on **when to reach for the pattern in a real design**, not on re-deriving each one.

## What "good" looks like in an LLD interview

A senior engineer scoring an LLD interview is checking four boxes:

1. **Did you clarify before designing?** Strong candidates don't dive in. They ask: "Is this multi-tenant? Are there concurrency requirements? Read-heavy or write-heavy? Do we own user accounts?"
2. **Did you pick the right entities?** Too few classes is hand-wavy; too many is over-engineered. The interviewer wants you to demonstrate judgement about cohesion.
3. **Did your design accommodate the obvious next change?** "How would you add electric-vehicle charging?" should be answered by pointing to your `ParkingSpot` hierarchy, not by redesigning.
4. **Did you talk through trade-offs?** "I made `Account` a base class instead of using composition because there's no orthogonal axis of variation here — it's a closed set of roles."

The case studies in this tome are training reps for that exact conversation.

## A note on diagrams

UML is the lingua franca of OOD. Real interviewers expect to see:

- **Class diagrams** (boxes with attributes/methods, lines for inheritance/aggregation/composition).
- **Sequence diagrams** (lifelines and message arrows, for showing one flow).
- **Activity diagrams** (flow-chart-like decisions and actions).
- Less often: **state diagrams** (object state transitions) and **use-case diagrams** (actors and goals).

This tome renders every diagram in **ASCII**. That is deliberate — UML drawing tools are not at hand in an interview, and you should be comfortable producing legible diagrams on a whiteboard or shared text editor. The ASCII notation we use is documented in [04_UML_and_Diagrams](./04_UML_and_Diagrams/01-class-diagrams.md).

## What this tome is and isn't

It is:
- A focused study guide for LLD interviews and OOD practice.
- Opinionated about which patterns and structures are still useful in 2026.
- Self-contained for the case studies it covers.

It isn't:
- A treatise on every possible OOD problem.
- Implementation-language-specific. We use Java-style pseudo-syntax because the source courses do, but the design ideas translate to Python, C++, Go, or Kotlin.
- A high-level / system-design textbook. For service-decomposition, replication, and queues see the [Backend](../Backend/00_Index.md) tome.

## Chapter map

```
01_Principles/
  01-solid.md
  02-dry-kiss-yagni.md
  03-cohesion-coupling-composition.md

02_Design_Patterns/
  00_Index.md
  01-introduction-and-principles.md
  02-creational-patterns.md
  03-structural-patterns.md
  04-behavioral-patterns.md

03_OOD_Process/
  01-the-design-loop.md
  02-gathering-requirements.md
  03-identifying-classes-and-relationships.md
  04-patterns-in-practice.md

04_UML_and_Diagrams/
  01-class-diagrams.md
  02-sequence-diagrams.md
  03-activity-and-state-diagrams.md
  04-use-case-diagrams.md

05_Case_Studies_Domain_Modeling/
  01-library-management.md
  02-parking-lot.md
  03-hotel-management.md
  04-movie-ticket-booking.md
  05-restaurant-management.md
  06-elevator-system.md
  07-amazon-online-shopping.md

06_Case_Studies_Concurrent_Systems/
  01-atm.md
  02-stack-overflow.md
  03-cricinfo.md
  04-facebook-social-network.md

07_Case_Studies_Games/
  01-chess.md
  02-blackjack.md
  03-online-stock-brokerage.md

08_LLD_Interview_Approach/
  01-the-interview-loop.md
  02-worked-walkthrough.md

_AUDIT.md
```

