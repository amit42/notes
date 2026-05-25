# 3.1 — Class Diagrams in ASCII

> The class diagram is the centrepiece of an LLD interview. This chapter teaches the ASCII conventions used throughout the tome, why each visual choice matters, and how to draw a class diagram on a whiteboard without losing your interviewer in detail.

## What a class diagram shows

A class diagram is a static snapshot of a system's structure. It tells the reader:

- **Which classes exist.**
- **What each class knows** (attributes) and **does** (methods).
- **How classes connect** (associations, inheritance, etc.).
- **How many of each** (multiplicities).

It does *not* show order of operations, time, or runtime state — those are the job of sequence and state diagrams, covered in subsequent chapters.

## The basic box

A class in UML is drawn as a three-section rectangle: name, attributes, methods.

```
┌─────────────────────────────┐
│         Book                │   ← name
├─────────────────────────────┤
│ - isbn : String             │   ← attributes
│ - title : String            │
│ - subject : String          │
│ - publishDate : LocalDate   │
├─────────────────────────────┤
│ + getIsbn() : String        │   ← methods
│ + getTitle() : String       │
└─────────────────────────────┘
```

Conventions:

- **`-` private, `+` public, `#` protected, `~` package.**
- Attributes: `name : Type`.
- Methods: `name(params) : ReturnType`.
- In tight ASCII you can drop the type for terseness; on a whiteboard, write enough to be unambiguous.

For interview pacing, abbreviate ruthlessly:

```
┌────────────────┐
│     Book       │
├────────────────┤
│ isbn           │
│ title          │
│ subject        │
│ publishDate    │
├────────────────┤
│ getIsbn()      │
│ getTitle()     │
└────────────────┘
```

Skip `private` markers; skip getters/setters unless they're load-bearing. Aim for *legible*, not *exhaustive*.

## Abstract classes and interfaces

UML distinguishes them stereotypically:

```
┌─────────────────────────┐     ┌──────────────────────┐
│  «abstract» Vehicle     │     │  «interface» Notifier│
├─────────────────────────┤     ├──────────────────────┤
│ - licensePlate          │     │                      │
├─────────────────────────┤     ├──────────────────────┤
│ + abstract enter()      │     │ + send(msg: String)  │
└─────────────────────────┘     └──────────────────────┘
```

The `«abstract»` and `«interface»` stereotypes are conventional. Italicising the name was historical UML; in ASCII we use the stereotype text.

Abstract method names in italics in classical UML; in ASCII we mark them with `abstract` or leave a body-less signature.

## Relationships

The six relationships and their ASCII renderings:

### Association — "uses"

```
┌────────┐         ┌────────┐
│ Driver │─────────│  Car   │
└────────┘         └────────┘
```

Driver uses a Car; both have independent lifetimes. Add multiplicities:

```
┌────────┐  1     0..*   ┌─────────┐
│ Library│───────────────│  Member │
└────────┘               └─────────┘
```

A library has zero or more members; a member belongs to one library.

### Aggregation — "has-a, shared"

A hollow diamond on the **whole** end:

```
┌────────┐  1      *    ┌─────────┐
│  Team  │◇─────────────│  Player │
└────────┘              └─────────┘
```

The team is the *whole*; players are the *parts*; players outlive the team if it disbands.

### Composition — "owns, exclusive"

A filled diamond on the whole end:

```
┌─────────┐ 1     *  ┌────────────┐
│  Order  │◆─────────│ OrderItem  │
└─────────┘          └────────────┘
```

The order owns its items; if the order is deleted, the items are deleted with it.

### Inheritance — "is-a"

A hollow triangle on the parent end:

```
       ┌─────────┐
       │ Account │
       └────▲────┘
            │
   ┌────────┼────────┐
   │        │        │
┌──┴───┐ ┌──┴───┐ ┌──┴────┐
│Member│ │Admin │ │Guest  │
└──────┘ └──────┘ └───────┘
```

In looser ASCII you can use `─▷`:

```
Member ──▷ Account
Admin  ──▷ Account
Guest  ──▷ Account
```

### Realization — "implements"

A hollow triangle with a dashed line:

```
EmailNotifier ┄┄▷ Notifier
SmsNotifier   ┄┄▷ Notifier
```

### Dependency — "transient use"

A dashed arrow:

```
OrderService ┄┄▶ OrderRepository
```

`OrderService` uses `OrderRepository` but doesn't hold a long-lived reference. Often used for things passed as parameters.

## Multiplicities — the secret weapon

Most LLD candidates draw classes and edges but forget multiplicities. Multiplicities encode business rules. Mark them.

| Notation | Meaning |
|---|---|
| `1` | exactly one |
| `0..1` | zero or one (optional) |
| `*` or `0..*` | any number |
| `1..*` | one or more |
| `n` | exact count, e.g. `8` for chess pieces |
| `m..n` | range, e.g. `0..5` |

Example:

```
Member  1 ──── 0..5  BookLending
```

Reads: a member has between zero and five active loans; each loan belongs to exactly one member. This is the borrowing cap encoded in the diagram.

## A full ASCII class diagram — Library Management (excerpt)

Bringing the pieces together:

```
                    ┌──────────────────┐
                    │     Library      │
                    │──────────────────│
                    │ name             │
                    │ address          │
                    │──────────────────│
                    │ addMember()      │
                    │ removeMember()   │
                    └─────┬────────────┘
                          │ 1
                          │
        ┌─────────────────┼──────────────────────┐
        │ ◆ owns          │ ◇ has                │ ◇ has
        ▼ *               ▼ *                    ▼ *
   ┌──────────┐      ┌────────────┐         ┌──────────────┐
   │  Rack    │      │  Catalog   │         │   Member     │
   └──────────┘      └─────┬──────┘         │──────────────│
                           │                │ id           │
                           │ contains       │ name         │
                           ▼ *              │ status       │
                     ┌────────────┐         │──────────────│
                     │   Book     │         │ checkout()   │
                     │────────────│         │ return()     │
                     │ isbn       │         │ reserve()    │
                     │ title      │         └─────┬────────┘
                     │ author     │               │ 1
                     │ subject    │               │
                     │────────────│               │ 0..5
                     │ getIsbn()  │               ▼
                     └─────┬──────┘         ┌──────────────┐
                           │ 1              │ BookLending  │
                           │                │──────────────│
                           ▼ *              │ issueDate    │
                     ┌────────────┐  1   *  │ dueDate      │
                     │ BookItem   │─────────│ returnDate   │
                     │────────────│         │ fine         │
                     │ barcode    │         └──────────────┘
                     │ status     │
                     │ rackNumber │
                     └────────────┘
   ┌────────┐
   │ Person │◁─── Member, Librarian extend Person
   └────────┘
```

Reading it:

- `Library` *composes* zero-or-more `Rack`s and `Catalog`s (filled diamond ◆).
- `Library` *aggregates* zero-or-more `Member`s (hollow diamond ◇).
- `Catalog` contains `Book`s; each `Book` has many `BookItem`s.
- A `Member` has up to five active `BookLending`s.

The diagram alone tells the reader most of the design without a paragraph of prose.

## Practical drawing tips

1. **Center the most important class.** Often the root entity — `Library`, `Hotel`, `ParkingLot`. Place it visually in the middle so everything radiates outward.

2. **Group by domain.** People-related classes near each other; financial-related classes near each other. Avoid spaghetti by grouping.

3. **Inheritance vertical, composition horizontal.** Conventional but useful — inheritance arrows pointing up keeps the visual hierarchy obvious.

4. **Avoid crossing lines.** If your diagram has too many crossing edges, *split it*. Show "core entities" in one diagram, "people / roles" in another.

5. **Show only what's load-bearing.** A class diagram with twenty boxes and one-line methods on each is over-engineered for an interview. Show the half-dozen central classes, and let the rest be implied.

6. **Label multiplicities.** Even rough `1` and `*` markers add information.

7. **Annotate patterns inline.** Mark `«strategy»`, `«singleton»`, `«factory»` next to the class name when relevant.

## When to use multiple class diagrams

For complex systems (Stack Overflow, Facebook), one diagram is too dense. Split into:

- **Core domain.** The central entities (Question, Answer, Comment, Tag).
- **Users and roles.** Account hierarchies, permissions.
- **Notifications and side-effects.** Observers, channels, badge logic.

Each sub-diagram is digestible; the interviewer can ask "show me how they connect" and you can sketch a coarser overview.

## Common pitfalls

- **Missing relationships.** Drawing five boxes with no edges between them — the relationships are the whole point.
- **Wrong arrowhead direction.** Inheritance arrow points to the parent (open triangle on parent end). A surprising number of candidates get this backward.
- **Composition vs. aggregation confusion.** They're different — composition is exclusive ownership; aggregation is shared. When in doubt, association (plain line) is safer than guessing.
- **Tiny labels.** If your interviewer can't read it on Zoom or a whiteboard, it doesn't exist.
- **Conflating "uses" with "has".** A method that takes a parameter is a dependency (dashed); a field holding a reference is an association (solid).

## Summary

| Element | ASCII |
|---|---|
| Class | `┌──┐ name ├──┤ attrs ├──┤ methods └──┘` |
| Abstract / Interface | `«abstract»`, `«interface»` stereotypes |
| Association | solid line |
| Aggregation | hollow diamond `◇` on whole end |
| Composition | filled diamond `◆` on whole end |
| Inheritance | hollow triangle `▷` toward parent |
| Realization | dashed line + triangle `┄┄▷` |
| Dependency | dashed arrow `┄┄▶` |
| Multiplicity | numbers/ranges at line ends |

Next: [Sequence Diagrams](./02-sequence-diagrams.md) — showing how objects talk to each other over time.
