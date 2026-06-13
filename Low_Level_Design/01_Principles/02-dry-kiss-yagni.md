# 1.2 — DRY, KISS, YAGNI: Three Principles That Bound the Size of Your Design

> SOLID tells you *how* to structure code. DRY, KISS, and YAGNI tell you *how much* to write. They are the principles that prevent over-engineering — the single biggest failure mode of junior and mid-level engineers in OOD interviews and in real codebases.

## DRY — Don't Repeat Yourself

Coined in *The Pragmatic Programmer* (Hunt & Thomas, 1999), DRY says:

> Every piece of knowledge must have a single, unambiguous, authoritative representation within a system.

DRY is **not** "never type the same characters twice". It's about *knowledge duplication* — having two places that need to be edited together whenever a business rule changes.

### When DRY applies

```java
// Bad — the same business rule (overdue policy) lives in three places
class Fine {
    boolean isOverdue(Date due) {
        return new Date().after(addDays(due, 15));
    }
}
class Notification {
    void maybeRemind(Loan l) {
        if (new Date().after(addDays(l.dueDate, 15))) send(...);
    }
}
class Report {
    int countOverdue(List<Loan> loans) {
        return (int) loans.stream()
            .filter(l -> new Date().after(addDays(l.dueDate, 15)))
            .count();
    }
}
```

If the library extends the grace period from 15 days to 20, you must edit three files. Worse, you might forget one and ship a subtle inconsistency.

DRY fix:

```
class LoanPolicy {
    static final int GRACE_DAYS = 15;
    static boolean isOverdue(Date due) {
        return new Date().after(addDays(due, GRACE_DAYS));
    }
}
// Fine, Notification, Report all call LoanPolicy.isOverdue.
```

### When DRY does *not* apply

Two pieces of code may *look* identical but encode different concepts. Forcing them to share through a common abstraction couples concerns that should evolve independently. This is the **DRY trap** — also known as the "Wrong Abstraction" problem.

Example: two services both compute `price * quantity`. They look identical. But one is a checkout calculation (affected by promotions) and the other is a reporting aggregation (affected by FX conversion). Forcing them through `SharedTotal.compute()` couples concerns that will diverge.

Rule of thumb: **DRY across knowledge, not across coincidence.** Sandi Metz's restatement: "duplication is far cheaper than the wrong abstraction."

### DRY across layers

Knowledge can be duplicated across:

- **Code** — same business rule in two methods.
- **Schemas** — column name in DB, DTO, API contract, all hand-typed.
- **Comments** — comment says "returns sorted", code returns unsorted; one becomes a lie.
- **Tests vs. code** — magic constants in both that drift.

The cure: a single source of truth, then generate or reference from there. Codegen, shared schemas (Protobuf, OpenAPI), constants in one place.

## KISS — Keep It Simple, Stupid

KISS is the principle that simpler designs are better than clever ones. A design is "simple" if a reasonably experienced engineer can read it and understand what it does in one pass.

### What KISS rules out

- Generic frameworks built for "future extensibility" before any second concrete use exists.
- Configuration-driven systems where the config language is more complex than the alternative just-write-the-code.
- Inheritance hierarchies three levels deep where one would suffice.
- Premature use of design patterns. The Builder pattern is great for telescoping constructors with eight parameters; for a `Point(int x, int y)`, plain construction is fine.

### A worked example

A junior engineer wants to design a "fee calculator" for the parking lot. Their first design:

```java
interface FeeRule { double apply(Vehicle v, Duration d, Context c); }
class HourlyRule implements FeeRule { ... }
class WeekendRule implements FeeRule { ... }
class HolidayRule implements FeeRule { ... }
class FeeRuleEngine {
    List<FeeRule> rules;
    RulePolicy policy;
    AggregationStrategy aggregator;
    double calculate(Vehicle v, Duration d) { ... }
}
```

This is gorgeous if the parking lot eventually has dozens of pricing rules, holiday calendars, vehicle-class promotions, and corporate billing. But the requirement was "$4 first hour, $3.50 next two hours, $2.50 thereafter".

KISS-compliant:

```
class ParkingRate {
    double calculate(int hours) {
        if (hours <= 1) return 4 * hours;
        if (hours <= 3) return 4 + 3.5 * (hours - 1);
        return 4 + 3.5 * 2 + 2.5 * (hours - 3);
    }
}
```

When a real second pricing model arrives, refactor *then*. The smart engineer waits.

### When complexity is justified

KISS does **not** mean "always pick the simplest implementation". Some problems are inherently complex (concurrent state machines, distributed consensus, parsers). The principle is: **don't add complexity that isn't bought by a current requirement.** Complexity earned by real needs is fine.

## YAGNI — You Aren't Gonna Need It

YAGNI is XP's name for the discipline of *not building speculative features*. It originated in Extreme Programming and is, in spirit, KISS applied to feature scope rather than to code shape.

> Always implement things when you actually need them, never when you just foresee that you might need them. — Ron Jeffries

### The two YAGNI failure modes

**1. Speculative generality.** You write `User` with a `String userType` field so you can add roles later. You write `Notification` with a `String channel` so you can add Slack later. You introduce a plugin SPI so third parties can register. None of these have a current customer.

**2. Premature optimization.** You hand-roll a cache, a connection pool, an ORM, because "later we'll need this to scale". Until the scale arrives, the code is bigger, harder to read, and likely buggy.

Real cost: every line of unused code is a line that must be maintained, may have bugs, and confuses readers about *what actually matters*.

### YAGNI in interviews

OOD interviews actively reward YAGNI. If the requirement says "two account types — member and admin", produce two account classes. Don't introduce an `AccountTypeStrategy` "in case we add VIPs". The interviewer will ask: "How would we add VIP?" — *that's* when you walk them through the extension.

The pattern: **design now for the explicit requirements; defend extensibility by showing where the extension would go.**

### YAGNI's limits

YAGNI is not "ship the minimum viable hack". Some forward-thinking is genuinely cheap:

- Using an interface instead of a concrete type — cheap and keeps options open.
- Putting code behind a service boundary even if you only have one caller.
- Naming things well (good naming is "extensible documentation").

The bar is: *is this extra work, or am I just choosing a more flexible shape that costs nothing?* The latter is fine.

## How the three combine

The trio works as a feedback loop with SOLID:

```
SOLID         tells you how to shape the code that IS there
DRY           tells you when the same knowledge has migrated to two homes
KISS / YAGNI  tell you what NOT to add
```

A well-disciplined design:

1. Starts at the simplest implementation that meets requirements (YAGNI).
2. Splits responsibilities as the code grows (SRP).
3. Pulls duplicated knowledge into one place (DRY).
4. Stays readable at every step (KISS).
5. Becomes extensible only when an actual second variant arrives (OCP, gradually).

## Common pitfalls

- **DRY for syntactic similarity.** Two methods that look the same but encode different concepts should stay separate. Extract only when the abstraction is genuinely shared knowledge.
- **KISS as an excuse for sloppy code.** "Simple" doesn't mean "untested copy-paste". It means *intentionally* unembellished.
- **YAGNI used to skip non-functional requirements.** "We won't need security" — yes you will. Security, observability, error handling are not speculative; they are baseline.
- **All three weaponised.** "Your design is over-engineered" is sometimes the loudest objection from a reviewer who has no concrete alternative. Demand a specific simplification.

## Summary

| Principle | One-line |
|---|---|
| **DRY** | One authoritative source for each piece of knowledge |
| **KISS** | The simplest design that meets the actual requirements |
| **YAGNI** | Don't build features you don't currently need |

A useful interview ritual: after sketching a design, ask yourself, "what here am I building speculatively, and what's the smaller version of this?" Reduce, then defend the cuts.

Next: [Cohesion, Coupling, and Composition](./03-cohesion-coupling-composition.md) — the structural principles that shape OOD beyond SOLID.
