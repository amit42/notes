# 4.3 — Hotel Management System

> The hotel is the first case study where the **booking lifecycle** dominates the design. State transitions (requested → confirmed → checked in → checked out), refund policies, and the interplay of housekeeping, room service, and front-desk operations exercise the State pattern and good aggregate-root modelling.

## Problem statement

Design a **hotel management system** that supports room booking, check-in/out, housekeeping, room service, and billing.

## Requirements

> **R1.** Multiple room types: standard, deluxe, family suite, business suite.
>
> **R2.** Guests search available rooms; the system shows pricing and availability by date range.
>
> **R3.** Guests book a room; the booking has check-in and check-out dates.
>
> **R4.** Cancellations allowed; full refund if cancelled more than 24 hours before check-in.
>
> **R5.** Notifications when check-in or check-out approaches.
>
> **R6.** Housekeeping logs track cleaning, maintenance, and inspection.
>
> **R7.** Guests can order room service and add amenities; charges go to the bill.
>
> **R8.** Payment: credit card, check, cash.
>
> **R9.** Receptionist can check guests in and out, modify bookings.
>
> **R10.** Manager hires/dismisses employees.

## Actors and use cases

```
            ┌─────────────── Hotel Management ───────────────┐
            │                                                 │
 Guest ────►│ ( search rooms )                                │
     ──────►│ ( book room )                                  │
     ──────►│ ( cancel booking )                             │
     ──────►│ ( request room service )                       │
     ──────►│ ( pay bill )                                   │
            │                                                 │
 Recept ───►│ ( check-in )                                    │
     ──────►│ ( check-out )                                  │
     ──────►│ ( add/edit room )                              │
            │                                                 │
 Manager ──►│ ( hire/dismiss employee )                       │
            │                                                 │
 House-    │                                                 │
   keeper ►│ ( update housekeeping log )                     │
            │                                                 │
 Server ───►│ ( record room service charge )                 │
            │                                                 │
 System ───►│ ( send notification )                          │
     ──────►│ ( accrue late fees )                           │
            └─────────────────────────────────────────────────┘
```

## Identifying classes

- **Hotel** — the top-level entity.
- **HotelLocation** — multiple branches/properties.
- **Room** — physical room; has number, style, price.
- **RoomBooking** — a reservation by a guest for date range.
- **RoomKey** — electronic key card (barcode, expiry).
- **RoomCharge** — items added to the bill (room service, amenities, taxes).
- **Invoice** — aggregates charges into a final bill.
- **Payment** — payment record.
- **RoomHouseKeeping** — log entry.
- **Account** — base; **Guest**, **Receptionist**, **Housekeeper**, **Server**, **Manager** as roles.
- **Notification** — message to the guest.

Enums:

```
enum RoomStyle    { STANDARD, DELUXE, FAMILY_SUITE, BUSINESS_SUITE }
enum RoomStatus   { AVAILABLE, RESERVED, OCCUPIED, BEING_SERVICED, NOT_AVAILABLE }
enum BookingStatus{ REQUESTED, PENDING, CONFIRMED, CHECKED_IN, CHECKED_OUT,
                    CANCELLED, ABANDONED }
enum PaymentStatus{ UNPAID, PENDING, COMPLETED, DECLINED, REFUNDED }
```

The `BookingStatus` enum has seven values — that's enough variation to consider the State pattern, but in practice most teams use an enum plus methods like `Booking.confirm()`, `Booking.cancel()`, `Booking.checkIn()` that enforce the legal transitions.

## Class diagram (ASCII)

```
                ┌──────────────────────────┐
                │         Hotel            │
                │──────────────────────────│
                │ name                     │
                └──────────┬───────────────┘
                           │ 1
                           │ ◆ owns
                           ▼ 1..*
                  ┌──────────────────┐
                  │ HotelLocation    │
                  │──────────────────│
                  │ address          │
                  └──────┬───────────┘
                         │ 1
                         │ ◆ owns
                         ▼ *
                  ┌──────────────────┐
                  │      Room        │
                  │──────────────────│
                  │ number           │
                  │ style            │
                  │ status           │
                  │ bookingPrice     │
                  │ isSmoking        │
                  │──────────────────│
                  │ isAvailable(d)   │
                  └────┬─────────┬───┘
                       │ 1       │ 1
                       │ has *   │ has *
                       ▼         ▼
              ┌──────────────┐  ┌────────────────────┐
              │ RoomKey      │  │ RoomHouseKeeping   │
              │──────────────│  │────────────────────│
              │ barcode      │  │ description        │
              │ isActive     │  │ startDate          │
              └──────────────┘  │ housekeeperId      │
                                └────────────────────┘

   ┌──────────────────┐    1   1..*   ┌────────────────────┐
   │   RoomBooking    │◆──────────────│    RoomCharge      │
   │──────────────────│               │────────────────────│
   │ reservationNo    │               │ description        │
   │ startDate        │               │ amount             │
   │ durationDays     │               └────────────────────┘
   │ status           │
   │ checkin/out      │     1    1
   │──────────────────│◆──────────────►  Invoice
   │ confirm()        │
   │ cancel()         │
   │ checkIn()        │     1    1
   │ checkOut()       │◇──────────────►  Guest
   └────┬─────────────┘
        │ 1
        │ on
        ▼ 1
        Room

   Account ◁── Guest, Receptionist, Housekeeper, Server, Manager
```

`RoomBooking` is the **aggregate root** for everything that happens during a stay: the room reference, the guest, the charges, the invoice. All operations on a stay go through this object.

## Key sequence — making a booking

```
   Guest      BookingSvc    Room        Booking      Notifier
   │ search(dates, style)   │           │            │
   │────────────►│          │           │            │
   │             │ findAvail(dates,style)│           │
   │             │─────────►│           │            │
   │             │◄── list ─│           │            │
   │◄── list ────│          │           │            │
   │ select(room)│          │           │            │
   │────────────►│          │           │            │
   │             │ create(guest, room, dates)        │
   │             │────────────────────►│             │
   │             │                     │ status=PENDING
   │             │ markReserved()      │             │
   │             │─────────►│          │             │
   │             │          │          │             │
   │  payment    │          │          │             │
   │────────────►│          │          │             │
   │             │ pay(amount)         │             │
   │             │ ────────────────────►│            │
   │             │◄── ok ──────────────│             │
   │             │                     │ status=CONFIRMED
   │             │ scheduleReminder(booking)         │
   │             │ ───────────────────────────────►│
   │◄── booking ─                                     │
```

## Key sequence — cancellation with refund logic

```
   Guest         BookingSvc      Booking       PaymentSvc       Notifier
   │ cancel(id)  │               │             │                │
   │────────────►│               │             │                │
   │             │ load(id)      │             │                │
   │             │──────────────►│             │                │
   │             │ now - checkin > 24h?        │                │
   │             │──┐            │             │                │
   │             │◄─┘  yes       │             │                │
   │             │               │             │                │
   │             │ refund(payment)             │                │
   │             │ ──────────────────────────►│                │
   │             │◄── ok ───                                     │
   │             │ status=CANCELLED            │                │
   │             │──────────────►│             │                │
   │             │ release room  │             │                │
   │             │──────────────►Room          │                │
   │             │ notify guest                                 │
   │             │ ─────────────────────────────────────────►│
   │◄── ok ──────                                                │
```

## State diagram — RoomBooking lifecycle

```
                 ●
                 │
                 ▼
            ( REQUESTED )
                 │
        funds-held │
                 ▼
            (  PENDING  )
                │     │
        pay     │     │ payment fails / timeout
                ▼     ▼
        ( CONFIRMED ) ( ABANDONED ) ──► ◎
                │
                │           cancel (>24h before checkin)
                ├──────────────────────────────────────┐
                │                                       │
        checkin │                                       │
                ▼                                       │
       ( CHECKED_IN )                                   │
                │                                       │
        checkout │                                      │
                ▼                                       ▼
       ( CHECKED_OUT )                          ( CANCELLED )
                │                                       │
                ▼                                       ▼
                ◎                                       ◎
```

## Design pattern callouts

- **State.** `RoomBooking` has enough states with branching behaviour to warrant State pattern in larger systems; in interview-scale code, an enum + transition methods suffice.
- **Strategy.** `Payment` accepts multiple methods (Cash, Credit, Check); each is a strategy.
- **Observer.** `Notifier` observes booking lifecycle transitions (confirmed, upcoming check-in, late check-out).
- **Singleton.** `Hotel` itself, conventionally; but DI is preferred.
- **Factory.** `Notification` factory to produce email/SMS/in-app variants.

## Code skeleton

```java
public class Room {
    private String number;
    private RoomStyle style;
    private RoomStatus status;
    private double bookingPrice;
    private List<RoomKey> keys;
    private List<RoomHouseKeeping> housekeepingLogs;

    public boolean isAvailable(LocalDate from, LocalDate to) {
        // Query bookings; check overlap
    }

    public void markReserved()   { status = RoomStatus.RESERVED; }
    public void markOccupied()   { status = RoomStatus.OCCUPIED; }
    public void markAvailable()  { status = RoomStatus.AVAILABLE; }
}

public class RoomBooking {
    private String reservationNo;
    private Date startDate;
    private int durationDays;
    private BookingStatus status;
    private Date checkin;
    private Date checkout;

    private Guest guest;
    private Room room;
    private List<RoomCharge> charges = new ArrayList<>();
    private Invoice invoice;

    public boolean confirm() {
        if (status != BookingStatus.PENDING) return false;
        status = BookingStatus.CONFIRMED;
        return true;
    }

    public boolean cancel() {
        if (status == BookingStatus.CHECKED_IN ||
            status == BookingStatus.CHECKED_OUT) return false;
        status = BookingStatus.CANCELLED;
        room.markAvailable();
        return true;
    }

    public boolean canFullRefund() {
        return ChronoUnit.HOURS.between(LocalDateTime.now(),
            startDate.toInstant()) > 24;
    }

    public void addCharge(RoomCharge c) { charges.add(c); }

    public Invoice generateInvoice() {
        invoice = new Invoice(charges);
        return invoice;
    }
}

public class RoomCharge {
    private String description;
    private double amount;
    private ChargeType type;  // ROOM, SERVICE, AMENITY, TAX
}
```

## Common pitfalls

- **Coupling Room to Booking.** `Room` should not have a `currentBooking` field that mutates with each stay; the relationship is `Booking → Room`, not back-pointing.
- **Computing the refund in two places.** The `canFullRefund` policy should live in one method (`Booking.canFullRefund()` or a `RefundPolicy` value), not duplicated in the cancellation flow and the report.
- **Hard-coding 24 hours.** Pull into a `BookingPolicy` constant or configurable value.
- **Forgetting housekeeping side-effects.** When check-out happens, the room goes from `OCCUPIED` to `BEING_SERVICED` until cleaned, not directly to `AVAILABLE`.
- **One-shot invoices.** A `Booking` may have charges added during the stay; the `Invoice` is generated *at the end*, not at booking time.

## Extension exercises

- **Group bookings.** A wedding party books 10 rooms; one `GroupBooking` aggregates many `RoomBooking`s with one payer.
- **Loyalty discounts.** A `LoyaltyPolicy` strategy applied to `RoomCharge` aggregation.
- **Overbooking.** Allow up to N% overbooking; reconciliation at check-in time.

## Summary

| Concept | Choice |
|---|---|
| Aggregate root | `RoomBooking` owns charges, invoice, room ref |
| Lifecycle | `BookingStatus` enum + transition methods (or State) |
| Refund policy | One method, one constant |
| Roles | `Account` base + role classes (or composition with `Role`) |
| Patterns | State (light), Strategy (payment), Observer (notifications) |

Next: [Movie Ticket Booking](./04-movie-ticket-booking.md).
