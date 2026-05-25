# 3.3 — Activity and State Diagrams in ASCII

> Where sequence diagrams answer "who calls whom", activity diagrams answer "what happens next" and state diagrams answer "how does this object change over its lifetime". Both are control-flow diagrams, useful when the *logic* of a use case (or the lifecycle of an entity) is more interesting than the object collaboration.

## Activity diagrams

An activity diagram is a flow-chart at the design level. It captures:

- **Actions** (what the system does at each step).
- **Decisions** (branches based on conditions).
- **Merges** (paths joining back).
- **Forks and joins** (parallel work).

It does **not** show which object is doing the work — for that, use a sequence diagram. Activity is *what*; sequence is *who*.

### Building blocks

| Element | UML | ASCII |
|---|---|---|
| Start | filled circle | `●` or `(start)` |
| End | bullseye | `◎` or `(end)` |
| Action | rounded rectangle | `[ Action ]` |
| Decision | diamond | `<? condition ?>` or `◇` |
| Merge | diamond | `◆` |
| Fork / Join | thick bar | `═══` |
| Flow | arrow | `─►` or `▼` |

### A minimal example — making a parking payment

```
      ●
      │
      ▼
  [ Insert ticket ]
      │
      ▼
  [ Read ticket data ]
      │
      ▼
      ◇  is ticket valid?
     / \
    Y   N
    │   └────►[ Show error ]
    │              │
    ▼              ▼
[ Show fee ]      ◎
    │
    ▼
[ Customer pays ]
    │
    ▼
  ◇ payment ok?
  / \
 Y   N
 │   └─►[ Decline, retry ]
 │
 ▼
[ Mark ticket PAID ]
    │
    ▼
[ Print receipt ]
    │
    ▼
    ◎
```

Reading top to bottom, the diagram makes the full flow explicit, including both error paths.

### Decisions with multiple branches

For a multi-way switch (e.g., payment method):

```
   ◇ payment method?
   / | \
  cash credit coupon
   │   │     │
   ▼   ▼     ▼
[cash][cred][coup]
   │   │     │
   ▼   ▼     ▼
   └───┴─────┘
       │
       ▼  (merge)
```

The trailing merge re-converges the flows.

### Forks and joins — parallel actions

If two activities happen concurrently (e.g., dispatch email *and* update database), use a fork bar:

```
   ═══════════════════ fork
   │                 │
   ▼                 ▼
[ Send email ]   [ Update DB ]
   │                 │
   ═══════════════════ join
   │
   ▼
[ Acknowledge user ]
```

Both arms must complete before the join releases the next action.

### A worked example — book renewal (library)

```
        ●
        │
        ▼
   [ Member requests renewal ]
        │
        ▼
   <? has overdue fines ?>
       / \
      Y   N
      │   │
      ▼   │
[ Reject: pay fines first ]
      │   │
      ▼   │
      ◎   │
          ▼
   <? someone else has reserved? >
       / \
      Y   N
      │   │
      ▼   │
[ Reject: reserved by other ]
      │   │
      ▼   │
      ◎   │
          ▼
   [ Extend due date ]
          │
          ▼
   [ Send confirmation ]
          │
          ▼
          ◎
```

The diagram visually surfaces two preconditions for renewal (no fines; not reserved by another). In the interview you can verbally tie each branch to a requirement R-number, demonstrating that your design covers the business rules.

## State diagrams

A **state diagram** (sometimes "state machine diagram") captures the lifecycle of a single object: its possible states and the transitions between them.

State diagrams are essential whenever an object's behaviour depends on its state — bookings, orders, games, accounts — which is exactly where the [State pattern](../../Software_Design_Patterns/04-behavioral-patterns.md) earns its keep.

### Building blocks

| Element | UML | ASCII |
|---|---|---|
| Initial pseudostate | filled circle | `●` |
| Final pseudostate | bullseye | `◎` |
| State | rounded rectangle | `( State )` |
| Transition | arrow with trigger | `─trigger─►` |
| Guard condition | `[expr]` on transition | `[expr]` |
| Action on transition | `/action` | `/action` |

### A minimal state diagram — Booking lifecycle

```
                  ●
                  │
                  ▼
            ( REQUESTED )
                  │
       hold-seats │
                  ▼
            (  PENDING  )
              │      │
       pay    │      │ timeout / no-pay
              ▼      ▼
       ( CONFIRMED ) ( ABANDONED ) ──► ◎
              │
       checkin│   cancel before 24h /refund
              │◄─────────────┐
              ▼              │
        ( CHECKED_IN )       │
              │              │
       checkout              │
              ▼              │
       ( CHECKED_OUT )       │
              │              │
              ▼              ▼
              ◎          ( CANCELLED ) ──► ◎
```

This makes the full lifecycle of a hotel booking explicit. The diagram lets you ask:

- Can a `CONFIRMED` booking be cancelled? Yes (refund policy kicks in).
- Can a `CHECKED_IN` booking be cancelled? No — the transition isn't drawn.
- What happens on timeout? Move to `ABANDONED`.

Each missing transition is a *deliberate* choice; the diagram defends them.

### Worked example — Order in stock brokerage

```
              ●
              │
              ▼
         ( OPEN )
        │   │   │
   fill │   │   │ cancel
   partial  │   │
        ▼   ▼   ▼
( PARTIALLY ( FILLED ) ( CANCELLED ) ─► ◎
   _FILLED )
        │
   fully filled
        ▼
   ( FILLED ) ──► ◎
```

A market order may go straight to `FILLED`. A limit order may sit `OPEN` for hours, become `PARTIALLY_FILLED`, eventually fully `FILLED` or `CANCELLED`. The state diagram captures all three trajectories.

### Worked example — Chess game

```
              ●
              │
              ▼
          ( ACTIVE )
       /    │    │    \
   white  black  any  player
   win    win   draw   resigns
    │      │     │      │
    ▼      ▼     ▼      ▼
( WHITE  ( BLACK ( STALE  ( RESIG-
  _WIN )   _WIN )  MATE )    NATION )
    │      │      │         │
    └──────┴──────┴─────────┘
              │
              ▼
              ◎
```

Trivially shows the game's terminal states.

### Transitions with guards and actions

A more elaborate transition includes a guard (precondition) and an action (side effect):

```
   ( PENDING ) ── pay [amount >= total] /sendReceipt ──► ( CONFIRMED )
```

Reads: when `pay` triggers, *if* amount covers the total, transition to `CONFIRMED` and send a receipt as a side effect.

## When to use which diagram

| Question | Diagram |
|---|---|
| "What do the classes look like?" | Class |
| "Who calls whom in order X?" | Sequence |
| "What's the procedure for X?" | Activity |
| "What states can this object be in?" | State |
| "Who can do what?" | Use Case |

In an interview, prioritise class + one sequence/activity. State diagrams come out for booking, order, account, or game lifecycles — anywhere a status enum has more than three values and non-trivial transitions.

## Practical drawing tips

- **One diagram per use case (activity) or per entity (state).**
- **Show error paths.** A diagram that only shows the happy path is suspect.
- **Label every transition.** A blank arrow doesn't say what triggers the move.
- **Don't draw too many states.** A diagram with 20 boxes is too detailed. Roll up sub-states if needed.
- **Decisions are diamonds; actions are rectangles.** Mixing shapes confuses readers.

## Activity vs. sequence — when to pick which

Sometimes you can express the same flow either way. Heuristic:

- **If the design point is which object holds responsibility for each step** — sequence diagram.
- **If the design point is which decisions/branches the process makes** — activity diagram.

Booking a hotel room: the *flow* (search → select → enter dates → pay → confirm) is an activity story. *Once you start drilling into "Search calls Repository, Repository queries DB, Result returned to UI"* — that's a sequence story.

In real interviews, candidates often skip activity diagrams in favour of sequence. That's fine — pick the one you're most fluent with. The point is to *validate the design*, not to render every diagram type.

## Common pitfalls

- **Activity diagram with no end node.** Always have at least one `◎`. A flow that has no termination implies the process never ends.
- **State diagram without an initial pseudostate.** Where does the object start?
- **Forks without joins.** Parallel branches that never re-converge mean dangling threads of execution. Probably a modelling error.
- **States that overlap.** "ACTIVE_AND_PENDING" is two states masquerading as one. Split.
- **Unguarded transitions.** A transition with no trigger means it happens spontaneously — almost never what you want.

## Summary

| Diagram | Purpose | Key elements |
|---|---|---|
| **Activity** | Flow of a process | Actions, decisions, forks, joins |
| **State** | Lifecycle of an object | States, transitions, guards |

Activity diagrams answer "how does this work?"; state diagrams answer "how does this object evolve?". Both pair beautifully with class diagrams to give a complete design picture.

Next: [Use Case Diagrams](./04-use-case-diagrams.md) — the actor-centric view.
