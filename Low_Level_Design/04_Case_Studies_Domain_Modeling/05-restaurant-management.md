# 4.5 — Restaurant Management System

> The restaurant is a perfect showcase for the **Composite pattern**: menus contain sections, sections contain items, items can be combined into meals, meals into orders. It also demonstrates clean separation of concerns between front-of-house (reservations, seating) and back-of-house (kitchen, order fulfilment).

## Problem statement

Design a **restaurant management system** supporting menu structure, table reservations, order taking, kitchen workflow, and bill payment.

## Requirements

> **R1.** Restaurant has multiple branches; each branch has its own employees and menu.
>
> **R2.** Menu contains menu sections; each section contains menu items.
>
> **R3.** Waiter creates an order for a table, adding meals per seat.
>
> **R4.** Each meal can have multiple meal items, each corresponding to a menu item.
>
> **R5.** System knows currently-available tables for walk-in seating.
>
> **R6.** Reservations supported; receptionist searches by date/time.
>
> **R7.** Customers can cancel reservations.
>
> **R8.** Notifications when reservation approaches.
>
> **R9.** Bills paid by credit card, check, or cash.
>
> **R10.** Each branch can have multiple table layouts.

## Actors and use cases

```
            ┌──────────── Restaurant Management ────────────┐
            │                                                │
 Customer ─►│ ( make reservation )                           │
     ──────►│ ( cancel reservation )                         │
     ──────►│ ( place order  )                              │
     ──────►│ ( pay bill )                                  │
            │                                                │
 Recept ───►│ ( search tables )                              │
     ──────►│ ( create/cancel reservation )                  │
     ──────►│ ( check-in customer )                         │
            │                                                │
 Waiter ───►│ ( place order  )                              │
     ──────►│ ( update order )                              │
            │                                                │
 Chef ─────►│ ( view orders )                                │
     ──────►│ ( mark order ready )                          │
            │                                                │
 Cashier ──►│ ( generate bill )                              │
     ──────►│ ( accept payment )                            │
            │                                                │
 Manager ──►│ ( hire/dismiss )                              │
     ──────►│ ( modify menu )                               │
            │                                                │
 System ───►│ ( send notifications )                        │
            └────────────────────────────────────────────────┘
```

## Identifying classes

- **Restaurant** — top-level entity, owns branches.
- **Branch** — a physical restaurant location.
- **Menu** — the branch's menu.
- **MenuSection** — a section (Appetizers, Mains, Desserts).
- **MenuItem** — an individual dish.
- **Table** — a physical table.
- **TableSeat** — a seat at a table.
- **Reservation** — a table reservation.
- **Order** — an order placed for a table.
- **Meal** — one diner's meal (associated with a seat).
- **MealItem** — a single item in a meal (chosen from `MenuItem`).
- **Bill** — final invoice.
- **BillItem** — line on the bill.
- **Payment**, **Account**, **Notification**.

Notice the Composite-like nesting: **Menu → MenuSection → MenuItem**, and **Order → Meal → MealItem**. The first is a structural composite (the menu is a tree). The second is an aggregation hierarchy (one order has many meals, each with many items).

Why split Order from Meal? An order applies to the table; a meal applies to a seat. Two diners sharing a table can have separate meals — useful for split bills.

Enums:

```
enum ReservationStatus { REQUESTED, PENDING, CONFIRMED, CHECKED_IN, CANCELED }
enum SeatType          { REGULAR, KID, ACCESSIBLE }
enum OrderStatus       { RECEIVED, PREPARING, COMPLETED, CANCELED }
enum TableStatus       { FREE, RESERVED, OCCUPIED }
enum PaymentStatus     { UNPAID, PENDING, COMPLETED, DECLINED, REFUNDED }
```

## Class diagram (ASCII)

```
   ┌────────────┐ 1   1..*   ┌──────────────┐ 1     1    ┌──────────┐
   │ Restaurant │◆───────────│   Branch     │◆───────────│  Menu    │
   └────────────┘            │──────────────│            │──────────│
                             │ address      │            └────┬─────┘
                             │ employees    │                 │ 1
                             └──┬───────────┘                 │ ◆
                                │ 1                           ▼ *
                                │ ◆                    ┌─────────────────┐
                                ▼ *                    │  MenuSection    │
                          ┌──────────┐                 │─────────────────│
                          │  Table   │                 │ title           │
                          │──────────│                 └────┬────────────┘
                          │ number   │                      │ 1
                          │ status   │                      │ ◆
                          │ capacity │                      ▼ *
                          │──────────│              ┌─────────────────┐
                          │ isFree() │              │   MenuItem      │
                          └────┬─────┘              │─────────────────│
                               │ 1                  │ title, price    │
                               │ ◆                  │ description     │
                               ▼ *                  └─────────────────┘
                          ┌─────────────┐
                          │ TableSeat   │
                          │─────────────│
                          │ number, type│
                          └─────────────┘

   ┌────────────┐
   │Reservation │
   │────────────│
   │ time       │
   │ partySize  │
   │ status     │
   │ table      │
   │ customer   │
   └────────────┘

   ┌──────────────┐ 1      *   ┌────────────┐  1   *    ┌──────────────┐
   │    Order     │◆───────────│   Meal     │◆──────────│  MealItem    │
   │──────────────│            │────────────│           │──────────────│
   │ id           │            │ seat       │           │ menuItem     │
   │ status       │            │            │           │ quantity     │
   │ creation     │            └────────────┘           │ specialReqs  │
   │──────────────│                                     └──────────────┘
   │ addMeal()    │
   │ getTotal()   │
   └──┬───────────┘
      │ 1                                  1   1
      │ for                                ◆──►  Bill
      ▼ 1
      Table

   Account ◁── Customer, Receptionist, Waiter, Chef, Cashier, Manager
```

## Key sequence — placing an order

```
   Waiter      Order        Meal       MealItem      MenuItem      Kitchen
   │ newOrder(table)│        │           │             │             │
   │──────────────►│         │           │             │             │
   │               │         │           │             │             │
   │ addMeal(seat) │         │           │             │             │
   │──────────────►│         │           │             │             │
   │               │ create()│           │             │             │
   │               │────────►│           │             │             │
   │               │◄── meal │           │             │             │
   │               │         │           │             │             │
   │ addItem(meal, menuItem, qty)        │             │             │
   │─────────────────────────►│          │             │             │
   │                          │ create() │             │             │
   │                          │─────────►│             │             │
   │                          │          │ priceLookup │             │
   │                          │          │────────────►│             │
   │                          │          │◄── price ───│             │
   │                          │◄── item ─│             │             │
   │                          │          │             │             │
   │ submit()       │         │          │             │             │
   │──────────────►│          │          │             │             │
   │               │ status=RECEIVED     │             │             │
   │               │ pushToKitchen()                   │             │
   │               │ ─────────────────────────────────────────────►│
   │◄── ok ───     │          │          │             │             │
```

## Activity diagram — making a reservation

```
      ●
      │
      ▼
[ Customer picks date/time/party ]
      │
      ▼
[ Receptionist searches free tables ]
      │
      ▼
   ◇ any available?
   /        \
  Y          N
  │          └─► [ Suggest alternative time ] ──► ◎
  ▼
[ Pick table ]
      │
      ▼
[ Create Reservation (PENDING) ]
      │
      ▼
   ◇ requires deposit?
   /        \
  Y          N
  │          │
  ▼          │
[Charge deposit]
  │          │
  ▼          │
  ◇ ok?      │
  / \        │
 Y   N       │
 │   └─►[ Cancel, refund ]──► ◎
 ▼          ▼
[ Mark CONFIRMED ] [ Mark CONFIRMED ]
        │
        ▼
[ Schedule reminder ]
        │
        ▼
        ◎
```

## Design pattern callouts

- **Composite (sort of).** Menu structure (Menu → Section → Item) is a tree-shaped aggregation. In the classical Composite pattern, both leaves and composites implement the same interface; here, `MenuItem` doesn't implement the same interface as `MenuSection`. A "true Composite" would let you do `section.add(item_or_subsection)`, useful for arbitrarily nested menus. For most restaurants, two-level is enough.
- **Aggregate root.** `Order` is the aggregate root for the dining experience; meals and items belong to it.
- **Strategy.** `Payment` for cash/card/check.
- **Observer.** Kitchen observes new orders.
- **State.** `Order` lifecycle (RECEIVED → PREPARING → COMPLETED).

## Code skeleton

```java
public class Branch {
    private String name;
    private Address address;
    private Menu menu;
    private List<Table> tables;
    private List<Account> employees;
}

public class Menu {
    private String title;
    private List<MenuSection> sections;
}

public class MenuSection {
    private String title;
    private List<MenuItem> items;
}

public class MenuItem {
    private String title;
    private String description;
    private double price;
}

public class Table {
    private int number;
    private TableStatus status;
    private int capacity;
    private List<TableSeat> seats;

    public boolean isFree() { return status == TableStatus.FREE; }
    public void reserve()   { status = TableStatus.RESERVED; }
    public void occupy()    { status = TableStatus.OCCUPIED; }
    public void release()   { status = TableStatus.FREE; }
}

public class Order {
    private String id;
    private OrderStatus status;
    private LocalDateTime creationTime;
    private Table table;
    private List<Meal> meals = new ArrayList<>();
    private Bill bill;

    public void addMeal(TableSeat seat) {
        meals.add(new Meal(seat));
    }

    public double getTotal() {
        return meals.stream()
            .flatMap(m -> m.getItems().stream())
            .mapToDouble(mi -> mi.getMenuItem().getPrice() * mi.getQuantity())
            .sum();
    }

    public Bill generateBill() {
        bill = Bill.from(this);
        return bill;
    }
}

public class Meal {
    private TableSeat seat;
    private List<MealItem> items = new ArrayList<>();
}

public class MealItem {
    private MenuItem menuItem;
    private int quantity;
    private String specialRequests;
}
```

## Common pitfalls

- **Flattening the menu.** A `List<MenuItem>` field on `Branch` works but loses sections; bad for UI presentation.
- **Order without Meal.** Without per-seat meals, you can't split a bill or know who ordered what.
- **`MealItem` holding price.** Price belongs on `MenuItem` (the catalogue). If specials override, model that explicitly.
- **Coupling kitchen workflow.** The order-status-machine (RECEIVED → PREPARING → COMPLETED) is owned by the order, not the kitchen. The kitchen *transitions* it but doesn't *own* it.
- **No table-status updates.** When an order goes COMPLETED, who marks the table FREE? Define explicitly.

## Extension exercises

- **Online ordering.** Add `OnlineOrder` subclass with delivery address and no table.
- **Specials / time-limited items.** A `MenuItem` with a validity range.
- **Loyalty program.** A `LoyaltyAccount` that earns points per dollar; apply discounts at billing time.

## Summary

| Concept | Choice |
|---|---|
| Menu structure | Menu → MenuSection → MenuItem (2-level Composite) |
| Order structure | Order → Meal → MealItem (aggregate root) |
| Table state | `TableStatus` enum |
| Order workflow | `OrderStatus` enum + transition methods |
| Patterns | Composite-like, State, Strategy (payment), Observer (kitchen) |

Next: [Case Studies — Concurrent / Stateful Systems](../05_Case_Studies_Concurrent_Systems/01-atm.md).
