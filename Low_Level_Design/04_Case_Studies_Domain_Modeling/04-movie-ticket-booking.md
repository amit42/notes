# 4.4 — Movie Ticket Booking System

> An online ticketing system that surfaces *seat-level concurrency* — the moment one customer is selecting seats, another customer trying to select the same seat must be blocked. This is the case study that forces an honest answer to "how do you prevent double-booking?" in an OO design.

## Problem statement

Design an **online movie ticket booking** system supporting search, seat selection, payment, and cancellation across multiple cinemas in multiple cities.

## Requirements

> **R1.** List cinemas by city.
>
> **R2.** Each cinema has multiple halls; each hall hosts one show at a time.
>
> **R3.** Each movie has many shows.
>
> **R4.** Search by title, language, genre, release date, city.
>
> **R5.** Selecting a movie shows cinemas and their available shows.
>
> **R6.** Customer selects a show, sees the hall's seat map, selects seats.
>
> **R7.** Customer distinguishes available from booked seats.
>
> **R8.** Notifications for new movies, booking confirmation, cancellation.
>
> **R9.** Payment: credit card or cash.
>
> **R10.** **No two customers can reserve the same seat** (concurrency invariant).
>
> **R11.** Discount coupons can be applied to payment.

## Actors and use cases

```
            ┌──────────── Movie Booking ──────────────┐
            │                                         │
 Guest ────►│ ( search movies )                       │
            │                                         │
 Customer ─►│ ( search movies )                       │
     ──────►│ ( create booking )                      │
     ──────►│ ( view booking )                        │
     ──────►│ ( cancel booking )                      │
     ──────►│ ( apply coupon )                        │
     ──────►│ ( make payment )                        │
            │                                         │
 FrontDesk►│ ( create booking )  (on customer behalf) │
     ──────►│ ( cancel booking )                      │
            │                                         │
 Admin ────►│ ( add/remove movie/show )               │
     ──────►│ ( block/unblock account )               │
            │                                         │
 System ───►│ ( send notification )                   │
     ──────►│ ( release expired holds )               │
            └─────────────────────────────────────────┘
```

## Identifying classes

- **City** — top-level region.
- **Cinema** — a physical location.
- **CinemaHall** — one screen, with seats.
- **CinemaHallSeat** — a seat in the hall (row, number, type).
- **Movie** — a title.
- **Show** — a specific screening: movie + hall + time.
- **ShowSeat** — a seat **for one show** (separate from `CinemaHallSeat`).
- **Booking** — a customer's reservation.
- **Payment** — payment record.
- **Coupon** — discount code.
- **Account**, **Customer**, **FrontDeskOfficer**, **Admin**, **Guest**.
- **Notification** — notifications.

The critical modelling decision: **`CinemaHallSeat` vs. `ShowSeat`**.

A `CinemaHallSeat` is a physical chair (row A, seat 7) that's stable for the hall's lifetime. A `ShowSeat` is the *bookable instance* of that chair for one specific show — it has a `status` (AVAILABLE / RESERVED / BOOKED) and ties to one `Booking`. Without this split, you couldn't track *per-show* state without race conditions across shows.

Enums:

```
enum SeatType      { REGULAR, PREMIUM, ACCESSIBLE, EMERGENCY_EXIT }
enum SeatStatus    { AVAILABLE, RESERVED, BOOKED }
enum BookingStatus { REQUESTED, PENDING, CONFIRMED, CANCELED, ABANDONED }
enum PaymentStatus { UNPAID, PENDING, COMPLETED, DECLINED, REFUNDED }
```

## Class diagram (ASCII)

```
   ┌──────┐  1   *   ┌──────────┐  1   *   ┌──────────────┐
   │ City │──────────│ Cinema   │──────────│ CinemaHall   │
   └──────┘          └──────────┘          │──────────────│
                                            │ name         │
                                            │ totalSeats   │
                                            └──┬───────────┘
                                               │ 1
                                               │ ◆ owns
                                               ▼ *
                                       ┌───────────────────┐
                                       │ CinemaHallSeat    │
                                       │───────────────────│
                                       │ row, number       │
                                       │ type              │
                                       └───────────────────┘

   ┌──────────┐ 1   *  ┌────────────┐  *   1   ┌──────────────┐
   │ Movie    │────────│   Show     │──────────│ CinemaHall   │
   │──────────│        │────────────│          └──────────────┘
   │ title    │        │ startTime  │
   │ genre    │        │ endTime    │
   │ duration │        └─────┬──────┘
   │ city     │              │ 1
   └──────────┘              │ ◆ owns
                             ▼ *
                       ┌───────────────────┐
                       │     ShowSeat      │
                       │───────────────────│
                       │ status            │
                       │ price             │
                       │───────────────────│
                       │ seat: HallSeat    │
                       └─────────┬─────────┘
                                 │ 1
                                 │ booked by
                                 ▼ 0..1
                       ┌────────────────────┐
                       │      Booking       │
                       │────────────────────│
                       │ id                 │
                       │ numSeats           │
                       │ status             │
                       │ createdAt          │
                       │────────────────────│
                       │ confirm()          │
                       │ cancel()           │
                       └────┬───────────────┘
                            │
                            │ ◇ uses
                            ▼ 0..1
                       ┌──────────────┐
                       │   Payment    │
                       │──────────────│
                       │ amount       │
                       │ status       │
                       └──────────────┘

   Account ◁── Customer, FrontDeskOfficer, Admin, Guest
```

## Key sequence — booking with concurrency

```
   Customer    BookingSvc    Show       ShowSeat        Payment    Notifier
   │ select(seats)│         │             │             │           │
   │────────────►│          │             │             │           │
   │             │ load(show)│            │             │           │
   │             │──────────►│            │             │           │
   │             │ reserve(seats)         │             │           │
   │             │ ─────────────────────►│             │           │
   │             │             status?    │             │           │
   │             │             ──┐        │             │           │
   │             │             ◄─┘ all AVAILABLE        │           │
   │             │             status = RESERVED        │           │
   │             │ ◄── hold(seats) ────                  │           │
   │             │ create Booking PENDING                │           │
   │             │ start 5-min timer                     │           │
   │             │                                       │           │
   │ payment     │                                       │           │
   │────────────►│                                       │           │
   │             │ charge(amount)                       │           │
   │             │ ────────────────────────────────────►│           │
   │             │ ◄── success ────                                   │
   │             │ status = CONFIRMED                                 │
   │             │ ShowSeat.status = BOOKED                           │
   │             │ ────────────────────► ShowSeat                     │
   │             │ notify(customer)                                   │
   │             │ ────────────────────────────────────────────────►│
   │◄── booking ─                                                     │
```

The crucial detail in the sequence: between "select seats" and "complete payment", the seats must be **held** (status = RESERVED) so no other customer can grab them. A timeout (5 minutes is common) releases the hold if payment doesn't complete — handled by the System actor releasing expired holds.

Concurrency mechanism (production):

- **Database-level row lock** on `ShowSeat` when reserving.
- **Optimistic locking** with a version field — increment version on status change, retry on conflict.
- **Distributed lock** (Redis) if the booking service is multi-instance.

In the OO model we declare the invariant and the timeout; the implementation is a database/framework concern.

## State diagram — ShowSeat

```
        ●
        │
        ▼
   ( AVAILABLE )
       │
       │ reserve()
       ▼
   ( RESERVED ) ────────────────► ( AVAILABLE ) [on timeout / cancel]
       │
       │ confirmBooking()
       ▼
   ( BOOKED )
       │
       │ cancel() within policy / refund
       ▼
   ( AVAILABLE )
```

## Activity diagram — making a booking

```
      ●
      │
      ▼
[ Customer searches movies ]
      │
      ▼
[ Selects movie ]
      │
      ▼
[ Sees list of shows ]
      │
      ▼
[ Selects show ]
      │
      ▼
[ Sees seat map ]
      │
      ▼
[ Selects N seats ]
      │
      ▼
   ◇ seats still available?
   /            \
  Y              N
  │              └────►[ Show error, refresh map ] ──► (back to seat map)
  ▼
[ Reserve seats; start 5-min hold ]
      │
      ▼
[ Apply coupon (optional) ]
      │
      ▼
   ◇ payment method?
   /        \
 card        cash
  │            │
  ▼            ▼
[card flow] [cash flow]
  │            │
  ▼            ▼
   ◇ success?
   /        \
  Y          N
  │          └────►[ Release hold ] ──► ◎
  ▼
[ Confirm booking, mark seats BOOKED ]
      │
      ▼
[ Send confirmation notification ]
      │
      ▼
      ◎
```

## Design pattern callouts

- **Strategy.** `Payment` accepts multiple methods (Credit, Cash) as strategies. `Coupon` could be a strategy applied to compute discount.
- **State.** `ShowSeat` and `Booking` both have non-trivial state machines. Use enum + transition methods for interview, full State pattern for production.
- **Observer.** Notifications listen for booking-state transitions.
- **Factory.** Coupon validation produces a `Discount` object (percentage, flat, BOGO) — Factory by coupon type.
- **Singleton.** A shared `MovieCatalog` or `CinemaDirectory`.

## Code skeleton

```java
public class Show {
    private String id;
    private Movie movie;
    private CinemaHall hall;
    private LocalDateTime startTime;
    private LocalDateTime endTime;
    private List<ShowSeat> seats;

    public List<ShowSeat> availableSeats() {
        return seats.stream()
            .filter(s -> s.getStatus() == SeatStatus.AVAILABLE)
            .toList();
    }
}

public class ShowSeat {
    private CinemaHallSeat physicalSeat;
    private SeatStatus status;
    private double price;
    private Booking booking;

    public synchronized boolean reserve(Booking b) {
        if (status != SeatStatus.AVAILABLE) return false;
        status = SeatStatus.RESERVED;
        booking = b;
        return true;
    }

    public synchronized boolean confirm() {
        if (status != SeatStatus.RESERVED) return false;
        status = SeatStatus.BOOKED;
        return true;
    }

    public synchronized void release() {
        status = SeatStatus.AVAILABLE;
        booking = null;
    }
}

public class Booking {
    private String id;
    private int numSeats;
    private BookingStatus status;
    private Instant createdAt;
    private Customer customer;
    private Show show;
    private List<ShowSeat> seats;
    private Payment payment;
    private Coupon coupon;

    public boolean confirm() {
        if (status != BookingStatus.PENDING) return false;
        seats.forEach(ShowSeat::confirm);
        status = BookingStatus.CONFIRMED;
        return true;
    }

    public boolean cancel() {
        if (status == BookingStatus.CANCELED) return false;
        seats.forEach(ShowSeat::release);
        status = BookingStatus.CANCELED;
        return true;
    }

    public double computeTotal() {
        double subtotal = seats.stream().mapToDouble(ShowSeat::getPrice).sum();
        return coupon != null ? coupon.apply(subtotal) : subtotal;
    }
}

public abstract class Payment {
    protected double amount;
    protected PaymentStatus status;
    public abstract boolean charge();
}

public class CreditCardPayment extends Payment { ... }
public class CashPayment       extends Payment { ... }
```

## Common pitfalls

- **Sharing CinemaHallSeat across shows.** The seat's status is per-show. Without `ShowSeat`, you can't independently mark seat A7 booked for the 7pm show but available for the 9pm show.
- **No reservation timeout.** Without a hold timer, abandoned bookings lock seats forever.
- **Computing total in the controller.** Pull totals onto `Booking.computeTotal()`; centralised, testable.
- **Forgetting refund policy.** Cancel always refunds? Only within X hours? Pull into a policy.
- **Coupons as primitives.** A `String couponCode` field with logic scattered everywhere is fragile. A `Coupon` value object with `apply(subtotal)` is cleaner.

## Extension exercises

- **Group bookings.** A user books 8 seats; if 6 are available together, split into two adjacent pairs? Or refuse?
- **Show pricing per seat-type.** Premium seats cost more than regular. `ShowSeat.price` accommodates this if you set it per row/type.
- **Multi-screen recommendation.** Show "alternate showtimes" if a seat is unavailable.

## Summary

| Concept | Choice |
|---|---|
| Seat per show | `ShowSeat` distinct from `CinemaHallSeat` |
| Concurrency | `ShowSeat.reserve()` synchronised + timeout |
| Booking states | `BookingStatus` enum + transition methods |
| Coupon | Value object with `apply(subtotal)` |
| Patterns | State, Strategy, Observer |

Next: [Restaurant Management](./05-restaurant-management.md).
