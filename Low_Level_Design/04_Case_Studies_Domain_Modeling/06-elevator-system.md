# 4.6 — Elevator System

> The elevator is the canonical embedded-software case study. Unlike a library or hotel, the problem is not "store and retrieve entities" — it's **scheduling**. Multiple cars, two button surfaces (hall and car), real-time dispatch, and a fairly strict state machine per elevator. Master this and you'll have a vocabulary for any control system: lifts, dishwashers, parking-garage gates, robot fleets.

## Problem statement

Design the **control system** for a building with several elevator cars: dispatch cars to floors, track car state, expose the right buttons, and pick the *right* car for each hall call.

## Requirements

> **R1.** A building has multiple floors (cap at 15) and multiple elevators (cap at 3).
>
> **R2.** Every car can move to every floor.
>
> **R3.** A car is in exactly one of: `IDLE`, `MOVING_UP`, `MOVING_DOWN`. Doors only open when `IDLE`.
>
> **R4.** Each floor has a **hall panel** with `UP` and `DOWN` buttons (no `UP` on the top floor; no `DOWN` on the ground floor).
>
> **R5.** Each car has a **car panel** with one button per floor, plus `OPEN_DOOR` / `CLOSE_DOOR` / `EMERGENCY`.
>
> **R6.** Both panels display the current floor and direction.
>
> **R7.** Capacity: max 8 passengers or 680 kg per car. Overload sensor refuses to close the door.
>
> **R8.** The dispatcher picks the **most appropriate** car for each hall call (defined by a swappable scheduling policy).
>
> **R9.** Car calls (inside the elevator) are honoured in the direction the car is already moving — the canonical lift-scheduling heuristic.

Two actors of interest: **Passenger** (presses hall and car buttons) and **System** (the dispatcher / car state machines that run continuously).

## Actors and use cases

```
              ┌────────── Elevator Control ──────────┐
              │                                      │
 Passenger ─►│ ( call elevator from floor )         │
       ────►│ ( select destination inside car )    │
       ────►│ ( open / close door )                │
       ────►│ ( press emergency )                  │
              │                                      │
 System ───►│ ( dispatch car for hall call )       │
       ────►│ ( move car between floors )          │
       ────►│ ( open / close door at stop )        │
       ────►│ ( monitor weight / overload )        │
              └──────────────────────────────────────┘
```

## Identifying classes

The domain has two **physical** hierarchies (buttons, panels) and one **logical** hierarchy (the scheduling brain). Keep them separate.

**Hardware-ish:**

- **Button** — abstract. `HallButton` (with `direction` and `sourceFloor`), `ElevatorButton` (with `destinationFloor`).
- **Panel** — abstract. `HallPanel` (one per floor), `ElevatorPanel` (one per car).
- **Display** — current floor + direction. One on each panel.
- **Door** — `OPEN` / `CLOSED`. Refuses to close on overload.
- **WeightSensor**, **FloorSensor** — feedback inputs.
- **Floor** — number, hall panel, hall displays per car.

**Cars and brain:**

- **ElevatorCar** — the moving thing. Has a `Door`, `ElevatorPanel`, current floor, current direction, list of pending stops.
- **Building** — composes floors and cars.
- **ElevatorSystem** — the dispatcher; owns the building and the scheduling strategy.
- **SchedulingStrategy** — interface; concrete: `FCFS`, `SSTF`, `SCAN`, `LOOK`, `DestinationDispatch`. See [§ Scheduling algorithms](#scheduling-algorithms).

Why split `ElevatorCar` from `ElevatorSystem`? A car only knows its own state and its own pending stops. The **dispatcher** is global — it sees all cars, all hall calls, and chooses. If you merge them, the dispatcher's logic ends up duplicated on every car. Worse, changing the scheduling policy means surgery on `ElevatorCar`.

Why a separate `HallButton` vs `ElevatorButton`? Different state (`direction` is on hall, `destinationFloor` is on car), different consumers (`HallPanel.press()` enqueues a hall call; `ElevatorPanel.press()` enqueues a car call directly into the car's stop list).

Enums:

```
enum ElevatorState { IDLE, MOVING_UP, MOVING_DOWN, MAINTENANCE, EMERGENCY }
enum Direction     { UP, DOWN }
enum DoorState     { OPEN, CLOSED }
```

## Class diagram (ASCII)

```
                        ┌────────────────────┐
                        │   ElevatorSystem   │
                        │────────────────────│
                        │ building           │
                        │ strategy: Strat    │
                        │────────────────────│
                        │ submitHallCall(c)  │
                        │ tick()             │   ◄── runs on a clock
                        └─────────┬──────────┘
                                  │ 1
                                  ▼
                        ┌────────────────────┐
                        │      Building      │
                        │────────────────────│
                        │ name, address      │
                        │────────────────────│
                        │ addFloor / addCar  │
                        └──────┬──────┬──────┘
                         ◆ 1..*│      │ ◆ 1..3
                               ▼      ▼
                        ┌──────────┐ ┌────────────────────┐
                        │  Floor   │ │   ElevatorCar      │
                        │──────────│ │────────────────────│
                        │ number   │ │ id                 │
                        │ panel    │ │ currentFloor       │
                        └────┬─────┘ │ direction          │
                             │ 1     │ state              │
                             ▼ 1     │ stops: SortedSet   │
                        ┌──────────┐ │────────────────────│
                        │HallPanel │ │ move(), stop()     │
                        └────┬─────┘ │ openDoor(), close()│
                             │       └───────┬────────────┘
                             ▼               │ 1   1
                       (HallButton)          ▼   ▼
                                       (Door) (ElevatorPanel)
                                                   │ *
                                                   ▼
                                            (ElevatorButton)

                  Button◁── HallButton, ElevatorButton
                  Panel ◁── HallPanel,  ElevatorPanel
              Strategy ◁── FCFS, SSTF, SCAN, LOOK, DestinationDispatch
```

Key relationships:

- `ElevatorSystem` *composes* `Building` and *holds-a* `SchedulingStrategy` (Strategy pattern, plug-replaceable at runtime).
- `Building` composes 1..N `Floor`s and 1..3 `ElevatorCar`s.
- `ElevatorCar` composes its `Door` and `ElevatorPanel`.
- `ElevatorCar.stops` is a **sorted set** — the canonical implementation of a LOOK queue (see § Scheduling).

## Scheduling algorithms

This is the dimension where the elevator problem stands apart. The dispatcher's `selectCar(hallCall)` and each car's `nextStop()` are not the same algorithm — they're layered:

| Algorithm | Mechanism | Pros | Cons |
|---|---|---|---|
| **FCFS** | Honour calls in arrival order. | Trivial. | Disastrous for throughput; cars whip up and down. |
| **SSTF** | Pick the call closest to current position. | Lower travel. | **Starvation**: a far-away call may wait forever. |
| **SCAN ("elevator algorithm")** | Travel in one direction, service every call along the way, then reverse and do the same. | Bounded wait. | Wastes travel past the last stop to the extreme. |
| **LOOK** | SCAN but reverse *as soon as* there are no more requests in the current direction. | Practical default for a single car. | Still doesn't handle multi-car coordination. |
| **Destination dispatch** | Passenger enters destination **outside** the car (lobby kiosk). Dispatcher groups passengers heading to similar floors into the same car. | Best throughput, especially in tall buildings. | Requires hall-panel redesign; UX shift. |

Most real systems run **LOOK per car** + a **smart dispatcher** at the building level that picks which car gets each hall call. A good heuristic for the dispatcher: minimise the **estimated time to arrive (ETA)** for the new call, including the time each candidate car would take to finish its current stops.

The `SchedulingStrategy` interface captures the **dispatcher** choice; the `nextStop()` logic on `ElevatorCar` captures the **per-car** choice (LOOK by default).

## Key sequence — passenger goes from floor 1 to floor 7

```
 Passenger    HallPanel    ElevatorSystem   Strategy    Car_A   Car_B
   │ press UP │            │                │            │       │
   │─────────►│            │                │            │       │
   │          │ submitHallCall(floor=1, UP) │            │       │
   │          │───────────────────────────►│            │       │
   │          │            │ selectCar(call)│            │       │
   │          │            │───────────────►│            │       │
   │          │            │                │ inspect A,B│       │
   │          │            │                │───────────►│       │
   │          │            │                │ ETA_A=12s            │
   │          │            │                │      ETA_B=4s│       │
   │          │            │                │◄───────────┤       │
   │          │            │ Car_B chosen   │            │       │
   │          │            │◄───────────────│            │       │
   │          │            │ enqueueStop(1, UP)         │       │
   │          │            │────────────────────────────────────►│
   │ enter Car_B (door opens at 1)                              │
   │                                                            │
   │ press button "7" on panel                                  │
   │───────────────────────────────────────────────────────────►│
   │            (Car_B inserts 7 into its sorted stops set)     │
   │            (LOOK keeps moving UP, stops at 7)              │
   │ door opens at 7, passenger exits                           │
```

The interaction surfaces the right boundaries:

- **Dispatch** is one decision, made once per hall call by `ElevatorSystem`.
- **Per-car path planning** is continuous, made by the car as it consumes its stops.

## State diagram — a single ElevatorCar

```
                ●
                │
                ▼
            ( IDLE )◄────────────────────────┐
              │  ▲                            │
   newStop /  │  │ allStopsDone               │
   moveUp     │  │                            │
              ▼  │                            │
        ( MOVING_UP ) ──reverse──► ( MOVING_DOWN )
              │                            │
              │ reachedStop                 │ reachedStop
              ▼                            ▼
          ( STOPPED_AT_FLOOR )◄────────────┘
              │
              │ doorOpen → unload → doorClose
              ▼
          (back to IDLE or MOVING_*)
              │
              │  emergencyPressed | overload
              ▼
          ( EMERGENCY )──reset──► IDLE
```

Notes:

- **Door opens only in `IDLE`** (or strictly, in `STOPPED_AT_FLOOR`, an instantaneous sub-state). Trying to open mid-travel is rejected at the `Door` level.
- **Reversal** happens when LOOK sees no pending stops in the current direction.
- **Emergency** is a sink that requires an operator reset. Don't model auto-recovery — it's a safety hazard.

## Design pattern callouts

- **Strategy.** `SchedulingStrategy` is the textbook case for Strategy. Hot-swap FCFS for LOOK for DestinationDispatch without touching `ElevatorSystem`.
- **State.** `ElevatorState` is small enough to live as an enum + switch, but if state-specific behaviour grows (different sounds, different display colour per state) escalate to a `State` class hierarchy.
- **Observer.** Hall panels and per-floor car displays observe each car's state to update their indicators. Decouples display refresh from car logic.
- **Singleton (cautious).** `ElevatorSystem` is naturally one per building, but resist hard-coding it as a Singleton — pass it in. Tests want multiple instances.
- **Command (optional).** Each hall call / car call can be a `Request` command object placed on a queue. Useful for replay / logging / undo (cancel a hall call from the panel).

## Code skeleton (Java-flavoured pseudo)

```java
public abstract class Button {
    protected boolean pressed;
    public void press()       { pressed = true; }
    public boolean isPressed(){ return pressed; }
}

public class HallButton extends Button {
    private final int sourceFloor;
    private final Direction direction;
    public HallButton(int floor, Direction d) { sourceFloor = floor; direction = d; }
}

public class ElevatorButton extends Button {
    private final int destinationFloor;
    public ElevatorButton(int floor) { destinationFloor = floor; }
}

public class ElevatorCar {
    private final int id;
    private int currentFloor = 0;
    private Direction direction = Direction.UP;     // last travel direction
    private ElevatorState state = ElevatorState.IDLE;
    private final NavigableSet<Integer> upStops   = new TreeSet<>();
    private final NavigableSet<Integer> downStops = new TreeSet<>(Comparator.reverseOrder());
    private final Door door = new Door();

    /** Called by the dispatcher and by the in-car panel. */
    public void enqueueStop(int floor) {
        if (floor > currentFloor) upStops.add(floor);
        else if (floor < currentFloor) downStops.add(floor);
        // else: already here, no-op
    }

    /** LOOK: move in current direction; reverse when no stops remain that way. */
    public void tick() {
        NavigableSet<Integer> active = (direction == Direction.UP) ? upStops : downStops;
        if (active.isEmpty()) {
            // try the other direction
            direction = (direction == Direction.UP) ? Direction.DOWN : Direction.UP;
            active = (direction == Direction.UP) ? upStops : downStops;
            if (active.isEmpty()) { state = ElevatorState.IDLE; return; }
        }
        state = (direction == Direction.UP) ? ElevatorState.MOVING_UP : ElevatorState.MOVING_DOWN;
        int next = active.first();
        currentFloor += (direction == Direction.UP) ? 1 : -1;
        if (currentFloor == next) {
            active.remove(next);
            door.open();
            // ... wait for passengers, then door.close()
        }
    }

    /** ETA used by the dispatcher when comparing candidate cars. */
    public int estimateArrival(int floor, Direction wanted) {
        // simplified: travel time + scheduled-stops time
        return Math.abs(currentFloor - floor) + (upStops.size() + downStops.size()) * 3;
    }
}

public interface SchedulingStrategy {
    ElevatorCar select(List<ElevatorCar> cars, HallCall call);
}

public class LookDispatch implements SchedulingStrategy {
    @Override
    public ElevatorCar select(List<ElevatorCar> cars, HallCall call) {
        return cars.stream()
                   .min(Comparator.comparingInt(c -> c.estimateArrival(call.floor, call.direction)))
                   .orElseThrow();
    }
}

public class ElevatorSystem {
    private final Building building;
    private SchedulingStrategy strategy;

    public void submitHallCall(HallCall call) {
        ElevatorCar chosen = strategy.select(building.cars(), call);
        chosen.enqueueStop(call.floor);
    }
}
```

## Common pitfalls

- **One car, many cars.** Candidates design one car correctly and stop. The dispatcher is half the problem — push back if asked to "design an elevator" and clarify whether it's one or many. Always assume many.
- **Forgetting the two button surfaces.** Hall buttons (outside, with direction) vs car buttons (inside, with destination). They have different state and live on different panels.
- **Door state on the car.** Make `Door` its own object so the overload-refusal logic lives in one place. Putting `doorOpen: bool` on `ElevatorCar` ends up scattering safety checks.
- **Hardcoding the scheduling policy.** Inject a `SchedulingStrategy`. This is the *one* interview where Strategy is the right answer the first time you reach for it.
- **No tick / clock model.** Real elevators run on a control loop. If your design has no clear `tick()` entry point you'll struggle to explain how the car moves.
- **Treating LOOK as the dispatcher.** LOOK is per-car. The dispatcher's job is choosing *which* car; that's a separate algorithm.

## Extension exercises

Push the design further without restructuring the core:

- **Express elevators** that only serve floors 1, 10–15. Add an `eligibleFloors` set to `ElevatorCar` and filter at `submitHallCall`.
- **VIP / freight mode** that drains the car of pending stops and routes it directly. Add a `priorityCall` channel and a flushing strategy.
- **Destination dispatch** where the passenger's destination is captured at the hall panel. Replace `HallButton` with `HallDestinationPanel`; the dispatcher now groups passengers by destination *before* assigning a car.
- **Power saving** — at low traffic, send the car to a "home floor" (the lobby) when idle. Strategy is the natural extension point.

If those changes are additive — new classes and strategies, not edits to existing ones — your design respects OCP.

## Summary

| Concept | Choice |
|---|---|
| Buttons | `HallButton` (direction, floor) vs `ElevatorButton` (destination) |
| Panels | `HallPanel` (per floor) vs `ElevatorPanel` (per car) |
| Car state | `IDLE` / `MOVING_UP` / `MOVING_DOWN` / `EMERGENCY` |
| Per-car path planning | LOOK over a pair of `NavigableSet<Integer>` |
| Dispatcher | `SchedulingStrategy` (FCFS, SSTF, SCAN, LOOK, Destination) |
| Patterns | Strategy (dispatch), State (per-car), Observer (displays), Command (calls) |

The elevator is the right case study after you've done the library and the parking lot. It moves you from *modelling things* to *modelling control loops*, which is most real-world systems.

Next: [Amazon Online Shopping](./07-amazon-online-shopping.md).
