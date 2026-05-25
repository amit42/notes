# 4.2 — Parking Lot

> The most-asked OOD interview problem of all time. The parking lot exercises inheritance hierarchies (vehicle types, spot types), policy abstractions (pricing), and state management (spot occupancy). It's the test of whether you can model a simple physical system without over- or under-engineering.

## Problem statement

Design a **parking lot** that admits vehicles, tracks parking spots, issues tickets, and accepts payment.

## Requirements

After clarifying:

> **R1.** Multi-floor parking lot with multiple entry and exit points.
>
> **R2.** Each floor has many parking spots of types: **handicapped, compact, large, motorcycle, electric**.
>
> **R3.** Vehicle types: **car, truck, van, motorcycle**; electric cars also exist (use electric spots).
>
> **R4.** A customer takes a ticket at entry and pays at exit (or at a floor info portal).
>
> **R5.** Payment: cash or credit card.
>
> **R6.** Pricing is per-hour, tiered: $4 first hour, $3.50 hours 2-3, $2.50 thereafter.
>
> **R7.** Each floor has a display board showing the count of free spots by type.
>
> **R8.** When the lot is full, entry is blocked and the display shows "FULL".
>
> **R9.** Electric spots have a charging panel; customers can pay for charging.
>
> **R10.** An admin can add/remove floors and spots; can change pricing.

## Actors and use cases

```
            ┌────────────── Parking Lot ──────────────┐
            │                                          │
Customer ──►│ ( take ticket )                          │
     ──────►│ ( pay by cash )                         │
     ──────►│ ( pay by card )                         │
            │                                          │
Attendant──►│ ( take ticket on behalf )                │
     ──────►│ ( accept payment on behalf )            │
            │                                          │
Admin   ──►│ ( add/remove floor )                     │
     ──────►│ ( add/remove spot )                     │
     ──────►│ ( modify pricing )                      │
            │                                          │
System  ──►│ ( update display board )                 │
     ──────►│ ( block entry when full )               │
            └──────────────────────────────────────────┘
```

## Identifying classes

Domain entities:

- **ParkingLot** — the whole.
- **ParkingFloor** — one floor.
- **ParkingSpot** — abstract; subclasses for the five types.
- **Vehicle** — abstract; subclasses Car, Truck, Van, Motorcycle (electric is a car flag).
- **EntrancePanel**, **ExitPanel** — physical I/O at gates.
- **ParkingTicket** — issued on entry.
- **DisplayBoard** — per-floor availability sign.
- **CustomerInfoPortal** — per-floor self-service kiosk.
- **ParkingAttendantPortal** — operator interface.
- **ElectricPanel** — at electric spots; supports charging payment.
- **Payment** — a transaction; subclasses CashPayment, CreditCardPayment.
- **ParkingRate** — the pricing policy.
- **Account** — admin / attendant logins.

Critical design decision: **inherit `ParkingSpot`** by type, or **flag with an enum**?

The course materials go with subclassing — `HandicappedSpot`, `CompactSpot`, `LargeSpot`, `MotorcycleSpot`, `ElectricSpot` — because:

- The spot's *behaviour* differs (an `ElectricSpot` has a charging panel and accepts charging payment; others don't).
- The set of spot types is closed and stable enough that adding "VIP" later means one new subclass — OCP-friendly.

For `Vehicle`, the same logic applies: an electric car (or motorcycle) signals it wants an electric spot; the matching algorithm checks compatibility.

Enums and constants:

```
enum VehicleType      { CAR, TRUCK, ELECTRIC, VAN, MOTORBIKE }
enum ParkingSpotType  { HANDICAPPED, COMPACT, LARGE, MOTORBIKE, ELECTRIC }
enum ParkingTicketStatus { ACTIVE, PAID, LOST }
enum AccountStatus    { ACTIVE, BLOCKED, BANNED }
```

## Class diagram (ASCII)

```
                       ┌──────────────────────────┐
                       │       ParkingLot         │
                       │──────────────────────────│
                       │ name                     │
                       │ address                  │
                       │──────────────────────────│
                       │ addFloor()               │
                       │ getDisplay()             │
                       │ isFull()                 │
                       └────┬─────────────────────┘
                            │ 1
              ┌─────────────┼────────────────────┐
              │ ◆ owns      │ ◆ owns             │ ◇ uses
              ▼ 1..*        ▼ *                  ▼ 1
       ┌──────────────┐  ┌──────────────┐ ┌─────────────────┐
       │ ParkingFloor │  │ EntrancePanel│ │  ParkingRate    │
       │──────────────│  │ ExitPanel    │ │─────────────────│
       │ number       │  └──────────────┘ │ calculate(hours)│
       │──────────────│                   └─────────────────┘
       │ getAvailable │
       └────┬─────────┘
            │ 1
   ┌────────┼────────┐
   │ ◆      │ ◆      │ ◆
   ▼ *      ▼ 1      ▼ 1
┌──────────┐ ┌─────────────┐ ┌──────────────────────┐
│ParkingSpot│ │DisplayBoard │ │ CustomerInfoPortal   │
│«abstract» │ │             │ │                      │
│───────────│ │ refresh()   │ │ scanTicket()         │
│ id, free  │ └─────────────┘ │ pay()                │
│───────────│                  └──────────────────────┘
│canPark(v) │
└─────┬─────┘
      │
      ├──▷ HandicappedSpot
      ├──▷ CompactSpot
      ├──▷ LargeSpot
      ├──▷ MotorcycleSpot
      └──▷ ElectricSpot ◇── ElectricPanel

   ┌───────────┐
   │  Vehicle  │ «abstract»
   │───────────│
   │ license   │
   │───────────│
   │ assignTkt │
   └─────┬─────┘
         │
         ├──▷ Car
         ├──▷ Truck
         ├──▷ Van
         └──▷ Motorbike

   ┌────────────────┐
   │ ParkingTicket  │
   │────────────────│
   │ id             │
   │ issuedAt       │
   │ vehicle        │
   │ spot           │
   │ status         │
   │────────────────│
   │ markPaid()     │
   └────────────────┘

   ┌─────────┐
   │ Payment │ «abstract»
   └────┬────┘
        ├──▷ CashPayment
        └──▷ CreditCardPayment
```

## Key sequence — vehicle entering

```
   Customer    EntrancePanel    ParkingLot     Floor     Spot     DisplayBoard
   │ approach   │                │             │         │         │
   │───────────►│                │             │         │         │
   │            │ isFull()?      │             │         │         │
   │            │───────────────►│             │         │         │
   │            │◄── false ──    │             │         │         │
   │            │                │ findSpot(vehicleType) │         │
   │            │                │────────────►│         │         │
   │            │                │             │ allocate│         │
   │            │                │             │────────►│         │
   │            │                │             │◄── spot │         │
   │            │                │◄── spot ────│         │         │
   │            │ createTicket(vehicle, spot)            │         │
   │            │ ──────────────►│             │         │         │
   │            │                │ refresh() ────────────────────►│
   │            │◄── ticket ──── │             │         │         │
   │◄── ticket ─                                                    │
```

## Key sequence — vehicle paying and exiting

```
   Customer   ExitPanel    Ticket    ParkingRate   Payment   Spot     DisplayBoard
   │ insertTicket│         │         │             │         │
   │────────────►│         │         │             │         │
   │             │ getDuration()                   │         │
   │             │────────►│                       │         │
   │             │◄── 3h ──                         │         │
   │             │ calculate(3) │   │              │         │
   │             │──────────────────►│             │         │
   │             │◄── $11.00 ────────                         │
   │ paymentDetails│        │         │             │         │
   │────────────►│         │         │             │         │
   │             │ pay($11)│         │             │         │
   │             │ ──────────────────────────────►│         │
   │             │◄── success ───                              │
   │             │ markPaid()                                  │
   │             │────────►│                                   │
   │             │ release()│        │             │           │
   │             │──────────────────────────────────────────►│
   │             │ refresh()                                   │
   │             │──────────────────────────────────────────────►│
   │◄── exit ────                                                │
```

The pricing computation lives in `ParkingRate`, not in the panel — a strategy decoupled from the user-facing flow.

## Activity diagram — customer paying

```
      ●
      │
      ▼
[ Insert ticket at exit panel ]
      │
      ▼
[ Compute fee based on time and spot type ]
      │
      ▼
   ◇ amount > 0 ?
   /          \
  Y            N
  │            └────►[ Eject ticket, raise gate ] ──► ◎
  ▼
   ◇ payment method?
   /   |   \
 cash  card coupon
  │     │    │
  ▼     ▼    ▼
[cash][card][coup]
  │     │    │
  └─────┼────┘
        ▼
   ◇ payment ok?
   /          \
  Y            N
  │            └────►[ Decline, retry ]──┐
  ▼                                       │
[ Mark ticket PAID ]                      │
  │                                       │
  ▼                                       │
[ Free the spot ]                         │
  │                                       │
  ▼                                       │
[ Raise gate, print receipt ]             │
  │                                       │
  ▼                                       │
  ◎                                       │
  ▲                                       │
  └───────────────────────────────────────┘
```

## Design pattern callouts

- **Strategy.** `ParkingRate` is a strategy for pricing. If multiple pricing rules emerge (peak/off-peak, weekend), `ParkingRate` becomes an interface with concrete implementations.
- **Factory.** A `SpotAllocator` (or method on `ParkingFloor`) picks the right spot subclass for a vehicle — Factory-Method-style.
- **Singleton (cautious).** `ParkingLot` is conceptually unique, but DI is usually a cleaner choice.
- **Observer.** `DisplayBoard` observes changes in spot occupancy; when a spot's status flips, the display refreshes.
- **State (light).** `ParkingTicket` has `ACTIVE → PAID` (or `LOST`). Use an enum + transition methods; full State pattern is overkill.

## Code skeleton (Java-flavoured pseudo)

```java
public abstract class Vehicle {
    protected String licenseNumber;
    protected VehicleType type;
    protected ParkingTicket ticket;
    public abstract boolean canParkAt(ParkingSpot s);
}

public class Car extends Vehicle {
    public Car(String plate) { type = VehicleType.CAR; }
    public boolean canParkAt(ParkingSpot s) {
        return s instanceof CompactSpot || s instanceof LargeSpot;
    }
}

public abstract class ParkingSpot {
    protected int id;
    protected boolean free;
    protected Vehicle vehicle;
    public abstract boolean canPark(Vehicle v);
    public void assign(Vehicle v) { vehicle = v; free = false; }
    public void release()         { vehicle = null; free = true; }
}

public class CompactSpot extends ParkingSpot {
    public boolean canPark(Vehicle v) {
        return v.getType() == VehicleType.CAR;
    }
}

public class ElectricSpot extends ParkingSpot {
    private ElectricPanel panel;
    public boolean canPark(Vehicle v) {
        return v.getType() == VehicleType.ELECTRIC;
    }
}

public class ParkingTicket {
    private String id;
    private Instant issuedAt;
    private Instant paidAt;
    private Vehicle vehicle;
    private ParkingSpot spot;
    private TicketStatus status;
    private double amount;
}

public class ParkingRate {
    public double calculate(long hours) {
        if (hours <= 0) return 0;
        double total = 4.0;                       // first hour
        if (hours == 1) return total;
        total += 3.5 * Math.min(hours - 1, 2);    // hours 2-3
        if (hours <= 3) return total;
        total += 2.5 * (hours - 3);               // 4+
        return total;
    }
}

public class ParkingFloor {
    private int number;
    private List<ParkingSpot> spots;
    private DisplayBoard board;

    public ParkingSpot findFree(VehicleType vType) {
        return spots.stream()
            .filter(s -> s.isFree() && s.canPark(/* vehicle of vType */))
            .findFirst().orElse(null);
    }
}

public class ParkingLot {
    private String name;
    private Address address;
    private List<ParkingFloor> floors;
    private ParkingRate rate;
    private List<EntrancePanel> entrances;
    private List<ExitPanel> exits;

    public boolean isFull() {
        return floors.stream().allMatch(f -> f.freeCount() == 0);
    }
}
```

## Common pitfalls

- **Single `ParkingSpot` class with a type enum.** Loses behaviour differences (`ElectricSpot` has a panel; others don't). Subclasses are cleaner.
- **Mixing pricing into `ParkingTicket`.** Don't compute the fee on the ticket. Delegate to `ParkingRate`.
- **Forgetting "FULL" handling.** R8 must show up in the entry sequence; many candidates skip it.
- **No display-board observer.** The display becomes stale if it isn't notified of changes.
- **Hardcoding spot counts on `ParkingFloor`.** Make it a list; admins add/remove at runtime per R10.

## Extension exercises

- **Reservable spots.** Add a `ParkingReservation` entity (parallels `BookReservation`).
- **Dynamic pricing.** Replace `ParkingRate` with a `DynamicRate` strategy that considers day-of-week.
- **Multi-lot SaaS.** A central admin manages many parking lots, each as one `ParkingLot` instance.

## Summary

| Concept | Choice |
|---|---|
| Spot variants | Subclasses (`Compact`, `Large`, `Electric`, ...) |
| Vehicle variants | Subclasses (`Car`, `Truck`, ...) |
| Pricing | `ParkingRate` strategy |
| Display | Observer of spot state |
| Entry blocking | `ParkingLot.isFull()` check |
| Patterns | Strategy, Factory, Observer |

Next: [Hotel Management](./03-hotel-management.md).
