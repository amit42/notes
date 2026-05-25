# 5.15 — Ticketmaster

> Online ticket booking. The interesting problem: **concurrency under contention**. Hundreds of thousands of users hit "buy" the moment a popular show goes on sale. The system must serialise access to each seat, enforce fairness, and handle the wait-for-payment workflow.

## Requirements

**Functional**:
- Browse cities → cinemas → movies → shows.
- See available seats; select multiple.
- Hold seats for 5 minutes during payment.
- If hold expires, return seats to pool; serve next user in queue.
- ACID for the actual purchase.
- Don't double-sell seats.
- FIFO fairness for waiting users.

**Non-functional**:
- High concurrency around popular show open-sale moments.
- Highly available.
- Secure (financial transactions).

## Estimation

- 3 B page views/month; 10 M tickets sold/month.
- 500 cities × 10 cinemas × 2000 seats × 2 shows/day → millions of seat-shows/day.
- Each booking record: ~50 bytes.
- 5-year storage: 3.6 TB.

The volumes aren't extreme; **the concurrency on hot shows is**.

## API

```
GET /shows?city=&date=
GET /shows/:id/seats
POST /reservations
  { show_id, seats: [seat_ids], session_id }
  → reservation_id, expires_at
POST /reservations/:id/pay
  { payment_token }
DELETE /reservations/:id
```

## Data model

```
City: id, name
Cinema: id, city_id, name
Hall: id, cinema_id, seats_count
Seat: id, hall_id, row, number, type
Show: id, hall_id, movie_id, start_time
ShowSeat: show_id, seat_id, status (free/reserved/booked), price
Booking: id, user_id, show_id, seat_ids, status, ts
```

The interesting table: `ShowSeat` — per-show, per-seat status. Updated heavily under contention.

## Architecture overview

```
[Client] ─► [LB] ─► [App Servers]
                       │
        ┌──────────────┼─────────────────┐
        ▼              ▼                 ▼
  [Bookings DB]   [Active Reserv.    [Waiting Users
   (RDBMS)         Service]           Service]
                    (in-memory)        (in-memory)
                       │
                  [Payment]  ◄── external
```

Two in-memory services drive the contention handling:

- **ActiveReservationsService** — tracks currently-held seats (not yet paid).
- **WaitingUsersService** — queues users waiting for a seat to become available.

## The booking workflow

```
1. User selects show + seats.
2. App tries to reserve seats:
   - If seats free: mark as RESERVED in DB; record in ActiveReservationsService.
   - If seats reserved by others: tell user "try other seats" or queue them.
3. User has 5 minutes to pay.
4. On payment success: mark as BOOKED; notify WaitingUsersService.
5. On payment timeout / cancel: mark as FREE; release back to pool;
   notify WaitingUsersService to serve next user.
```

## Concurrency control — the heart

Two users select the same seat simultaneously. Who wins?

### Use SERIALIZABLE transactions

```sql
BEGIN TRANSACTION;
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;

-- check seats are free
SELECT * FROM ShowSeat
WHERE show_id = ? AND seat_id IN (?, ?, ?) AND status = 'free'
FOR UPDATE;  -- row locks

-- if 3 rows returned (all 3 seats free), update
UPDATE ShowSeat
SET status = 'reserved', reserved_by = ?, expires_at = NOW() + INTERVAL '5 min'
WHERE show_id = ? AND seat_id IN (?, ?, ?) AND status = 'free';

INSERT INTO Booking ...;

COMMIT;
```

SERIALIZABLE gives strongest isolation. `SELECT ... FOR UPDATE` row-locks the rows being checked. Another transaction trying the same rows will block until commit.

This works at moderate concurrency. For mega-popular events ("Taylor Swift tour"), this serialisation becomes the bottleneck.

### High-contention optimisations

For hot shows:

- **Optimistic concurrency**: read seats; user tries to reserve; on conflict (someone else got there first), retry with different seats.
- **Pre-shard by seat ranges**: different DB connections handle different seat sections; reduces lock contention.
- **Virtual queue**: high-demand events use a waiting room (separate app server) that releases users into the booking flow at a controlled rate. Users see "you are number 5,372 in line"; this protects the booking system from overload.

## ActiveReservationsService

In-memory data structure tracking reservations not yet paid:

```
For each show_id:
  LinkedHashMap<reservation_id, (expires_at, seat_ids)>
  -- LinkedHashMap allows O(1) insertion + ordered iteration
  -- Head of list = oldest reservation (next to expire)
```

A background sweeper expires reservations:

```
periodically (every 1 s):
  for each show:
    while head_of_list.expires_at < now:
      remove reservation
      mark seats FREE in DB
      notify WaitingUsersService
```

The 5-second buffer between client-side timer and server-side expiration prevents the bug where the client thinks they have time, sends a payment, but the server has already expired.

## WaitingUsersService

For shows where seats are scarce: users wait. As reservations expire, the longest-waiting user gets served next.

```
For each show_id:
  LinkedHashMap<user_id, wait_start_ts>
  -- FIFO; head = longest-waiting
```

When seats free up:
- Pop the head.
- Long-poll response to that user with "seats available; choose now."

## Why the in-memory services

DB-only approach: every seat-status check is a DB query; every wait-queue insert/delete is a DB transaction. Under high contention, the DB is the bottleneck.

In-memory:
- Constant-time check / insert / delete.
- Background-sweep expirations efficiently.
- DB still holds the source-of-truth Booking table; in-memory state is for hot-path performance.

On service crash: rebuild from DB (status='reserved' rows; wait queue is lost — accept the loss).

## Sharding

By **show_id**, not movie_id. A popular movie has many shows; concentrating shows of one movie on one shard creates a hotspot.

Each show is independent (no joins across shows during booking). Cross-shard isolation is fine.

ActiveReservationsService and WaitingUsersService also sharded by show_id; each set of 3 servers (replicated) handles a range of shows via consistent hashing.

## Payment processing

External payment gateway (Stripe, etc.):
- Server initiates payment with token from client.
- On success → mark booked.
- On failure → release reservation.
- Idempotency keys on every payment to prevent double-charges (e.g., user clicks pay twice; retry; only one charge).

## Failure modes

- **App server dies mid-reservation**: DB has the reservation; the in-memory service rebuilds from DB on restart.
- **ActiveReservationsService dies**: 30-second blip; rebuild from DB; expirations run a bit late.
- **WaitingUsersService dies**: 30-second blip; waiting users see "service unavailable"; they reload and re-queue.
- **DB primary dies**: failover to standby; brief unavailability.
- **Payment gateway dies**: reservations hold for 5 minutes; users try again; eventually expire and release.
- **Network partition during pay**: idempotency key prevents double charge; user retries.

## Anti-abuse

- Limit 10 seats per user per show.
- Captcha at the entry of high-demand events.
- Per-IP rate limit on reservation attempts.

## What to deep-dive

- **Concurrency** — SERIALIZABLE + SELECT FOR UPDATE; trade-offs.
- **ActiveReservationsService** with linked HashMap; expiration sweep.
- **WaitingUsersService** FIFO; notification on availability.
- **Hot shows** — virtual queue / waiting room.
- **Idempotent payments** — Stripe pattern.

## Pitfalls

- **Reading seats, then writing without locks** — race condition; double-sell.
- **No expiration mechanism** — abandoned reservations hold seats forever.
- **DB-only checking** — slow under contention.
- **Forgetting payment idempotency** — double-charges on retry.
- **No virtual queue** — high-demand event overwhelms the system; everyone gets errors.
- **Sharding by movie_id** — popular movie = hot shard.

## Summary

| Decision | Choice |
|---|---|
| Isolation | SERIALIZABLE + SELECT FOR UPDATE for the seat check |
| Active reservations | In-memory LinkedHashMap per show; background sweep |
| Wait queue | In-memory FIFO per show |
| Sharding | By show_id |
| Hot events | Virtual queue / waiting room |
| Payment | External gateway; idempotency keys; status synced back |
| Fairness | FIFO from waiting queue when seats free |

Ticketmaster is the canonical **concurrency under contention** problem. The signature moves: **explicit locking with SERIALIZABLE + FOR UPDATE**, **in-memory hot-path data with DB as source-of-truth**, and **virtual queue for extreme demand**. Bring up all three.

That ends Chapter 5. Next: Chapter 6 — the patterns that recur across all of these.
