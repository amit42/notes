# 4.7 — Amazon Online Shopping

> The biggest domain case study in this tome. E-commerce stretches OO design across five sub-domains — **catalog**, **cart**, **checkout / order**, **payment**, and **shipping** — all glued together by **inventory** and **notification**. The interview play is to enumerate those sub-domains aloud, then go deep on one (usually checkout) while keeping the others sketched. Strategy on payment, concurrency on inventory, and a state machine on order are the load-bearing decisions.

## Problem statement

Design the core of an **online shopping system** like Amazon: customers browse a catalog, add to cart, check out, pay, and have orders shipped. Sellers list products. Admins curate the catalog.

## Requirements

> **R1.** Two customer types: **guest** (search only) and **authenticated** (browse, buy, sell, review).
>
> **R2.** Authenticated users can manage a **cart** — add, remove, modify quantities.
>
> **R3.** Products have **multiple reviews and ratings** from multiple buyers.
>
> **R4.** Checkout collects a **shipping address** at order time.
>
> **R5.** Payment supports **credit card**, **bank transfer**, **cash on delivery**, **wallet credit**.
>
> **R6.** An order can be **cancelled while unshipped**; once shipped it can only be returned.
>
> **R7.** **Notifications** fire on order status changes (placed, shipped, out-for-delivery, delivered, cancelled).
>
> **R8.** **Shipment tracking** exposes current location and ETA.
>
> **R9.** **Admins** add/edit categories, block users, moderate reviews.
>
> **R10.** **Inventory** is finite — two carts cannot promise the same physical unit. Race conditions must be impossible.

Actors: **Guest**, **Member** (buyer + seller), **Admin**, **System** (notifications, scheduled jobs, payment gateway callbacks).

## Actors and use cases

```
              ┌──────────── Amazon Shopping ────────────┐
              │                                          │
 Guest    ──►│ ( search by name / category )            │
       ────►│ ( view product detail )                  │
              │                                          │
 Member   ──►│ ( all Guest use cases )                  │
       ────►│ ( manage cart )                          │
       ────►│ ( place order )                          │
       ────►│ ( make payment )                         │
       ────►│ ( cancel order while unshipped )         │
       ────►│ ( track shipment )                       │
       ────►│ ( leave review and rating )              │
       ────►│ ( list product for sale )                │
              │                                          │
 Admin    ──►│ ( add / edit / remove category )         │
       ────►│ ( block user )                           │
              │                                          │
 System   ──►│ ( send notifications )                   │
       ────►│ ( accept payment-gateway callback )      │
       ────►│ ( decrement inventory on checkout )      │
              └──────────────────────────────────────────┘
```

## Identifying classes

Five clean sub-domains. Keeping them at arm's length pays off the moment requirements change.

**Catalog:**

- **Product** — sku, title, description, price, seller, category, images.
- **ProductCategory** — name, parent (tree). Many-to-many with `Product`.
- **ProductReview** — buyer, rating, body, timestamp.
- **Catalog** — search index over products.

**Cart:**

- **ShoppingCart** — owned by a `Member`; holds `CartItem`s.
- **CartItem** — `Product`, `quantity`, `unitPrice` (snapshotted to avoid the "price-changed-mid-checkout" surprise).

**Order / Checkout:**

- **Order** — header. Status (`PLACED`, `PAID`, `PACKED`, `SHIPPED`, `DELIVERED`, `CANCELLED`, `RETURNED`).
- **OrderLine** — `Product`, `quantity`, `unitPrice`, `lineTotal`.
- **OrderLog** — append-only event trail (status, timestamp, actor).
- **ShippingAddress** — value object on the order (snapshot, not a live reference).

**Payment:**

- **Payment** — abstract base. `CreditCardPayment`, `BankTransferPayment`, `CashOnDeliveryPayment`, `WalletPayment`.
- **PaymentStrategy** — interface used by `Order.pay()`.
- **PaymentReceipt** — confirmation, immutable.

**Shipping / Inventory:**

- **Inventory** — sku → stock count. Holds a lock per sku.
- **Shipment** — links one or more `OrderLine`s to a tracking record.
- **TrackingEvent** — append-only location/ETA update.

**People & system:**

- **Account** — base; `Guest`, `Member`, `Admin`.
- **Seller** — mixin or role on `Member` (a member can both buy and sell).
- **Notifier**, **Notification** — out-of-band messaging.

Two modelling questions worth defending in the interview:

1. **Why snapshot price and address into `OrderLine` / `Order`?** Because a `Product`'s price can change tomorrow and a `Member`'s default address can be edited. The order is a contract; it must be immune to upstream edits.
2. **Why `OrderLog` instead of mutating `Order.status` directly?** You'll be asked "when did this order ship?" The answer must come from data, not from inference. Append-only logs solve that.

Enums:

```
enum OrderStatus      { PLACED, PAID, PACKED, SHIPPED, DELIVERED,
                        CANCELLED, RETURNED }
enum PaymentStatus    { PENDING, SUCCESS, FAILED, REFUNDED }
enum AccountStatus    { ACTIVE, BLOCKED, CLOSED }
```

## Class diagram (ASCII)

```
                    ┌─────────────┐
                    │   Account   │
                    └──────┬──────┘
                           │
            ┌──────────────┼─────────────────┐
            ▼              ▼                 ▼
        Guest           Member             Admin
                          │ 1
                          │ ◇ has
            ┌─────────────┼──────────────┐
            ▼ 1           ▼ *            ▼ *
       ShoppingCart    Order          ProductReview
            │ *           │ 1
            │ ◆ items     │ ◆ lines
            ▼             ▼ 1..*
        CartItem      OrderLine ───► Product ◄── ProductCategory
                                       │ *           (tree)
                                       │
                                       ▼ *
                                  Inventory (sku → stock)

                          ┌─────────────┐
                          │   Payment   │  ◁── CreditCard, BankTransfer,
                          └──────┬──────┘      COD, Wallet
                                 │ uses
                                 ▼
                          PaymentStrategy  (Strategy)

         Order ── 1 ── Shipment ── * ── TrackingEvent
         Order ── * ── OrderLog (append-only)
```

Key relationships:

- `Order` *aggregates* 1..N `OrderLine`s — composition: order owns its lines.
- `OrderLine` *references* a `Product` but holds its own `unitPrice` snapshot.
- `Member` *aggregates* one `ShoppingCart` and many `Order`s.
- `Payment` uses a `PaymentStrategy` — the runtime-selectable method.
- `Inventory` is global and concurrent — see [§ Concurrency on inventory](#concurrency-on-inventory).

## Strategy pattern for payment

This is the *textbook* application of Strategy. Each payment method has different prerequisites and a different gateway, but `Order` needs to call exactly one method to pay.

```java
public interface PaymentStrategy {
    PaymentReceipt charge(Money amount, Payer payer);
}

public class CreditCardStrategy implements PaymentStrategy {
    private final CardGateway gateway;          // injected adapter
    @Override
    public PaymentReceipt charge(Money amount, Payer payer) {
        CardToken token = payer.cardToken();
        return gateway.authorize(token, amount).capture();
    }
}

public class CashOnDeliveryStrategy implements PaymentStrategy {
    @Override
    public PaymentReceipt charge(Money amount, Payer payer) {
        // no charge now; collect on delivery
        return PaymentReceipt.deferred(amount, payer);
    }
}

public class WalletStrategy implements PaymentStrategy {
    private final Wallets wallets;
    @Override
    public PaymentReceipt charge(Money amount, Payer payer) {
        if (!wallets.debit(payer, amount)) throw new InsufficientFunds();
        return PaymentReceipt.captured(amount, payer);
    }
}

public class Order {
    private PaymentStrategy strategy;
    public void selectPayment(PaymentStrategy s) { this.strategy = s; }
    public void pay() {
        PaymentReceipt r = strategy.charge(this.total(), this.member);
        this.appendLog(OrderEvent.PAID, r);
        this.status = OrderStatus.PAID;
    }
}
```

Why this and not subclassing `Order`? Because `Order` is one concept; the payment is a *behaviour applied to* an order. Conflating them creates `CreditCardOrder` vs `CodOrder` — an explosion the moment "split payments" is requested.

For UPI / Apple Pay / BNPL — just add a new strategy. Order code unchanged.

## Concurrency on inventory

Inventory is the most adversarial part of the system. The classic bug: two customers add the **last unit** to their carts; both proceed to checkout; both pay. The seller now owes one of them.

Three correctness levels — pick consciously:

1. **Available-to-promise check at add-to-cart (weak).** Show the user "1 left" optimistically. Allow the race. Cancel the loser at checkout with apology + refund. Practical for low-stakes goods; UX cost is high for hot items.

2. **Soft reservation with TTL (medium, common).** When the user starts checkout, decrement an in-flight reservation counter that expires in 10 minutes. If they pay, convert reservation to a permanent decrement. If they abandon, the counter rolls back. Race only exists in the milliseconds between *check* and *reserve* — handle with a row-level lock or `compare-and-set`.

3. **Hard lock at add-to-cart (strong, rare).** Reserve at cart-add. Best for B2B / wholesale; terrible for retail (cart abandonment rates near 70%).

Code sketch for the medium option:

```java
public class Inventory {
    private final Map<Sku, AtomicInteger> stock = new ConcurrentHashMap<>();
    private final Map<Sku, AtomicInteger> reserved = new ConcurrentHashMap<>();

    /** Returns true iff a reservation was created. Non-blocking. */
    public boolean tryReserve(Sku sku, int qty) {
        AtomicInteger s = stock.get(sku);
        AtomicInteger r = reserved.get(sku);
        while (true) {
            int sCur = s.get();
            int rCur = r.get();
            if (sCur - rCur < qty) return false;            // not available
            if (r.compareAndSet(rCur, rCur + qty)) return true;
            // CAS lost, retry
        }
    }

    public void confirm(Sku sku, int qty) {
        stock.get(sku).addAndGet(-qty);
        reserved.get(sku).addAndGet(-qty);
    }

    public void release(Sku sku, int qty) {
        reserved.get(sku).addAndGet(-qty);
    }
}
```

In production, **don't** roll this in memory. Use the database's `UPDATE inventory SET stock = stock - ?, reserved = reserved + ? WHERE sku = ? AND stock - reserved >= ?` — a single-statement conditional update is the right primitive. If you need cross-region availability, that's a system-design concern; see the [Backend tome](../../Backend/00_Index.md) on eventual consistency and saga patterns.

## Key sequence — placing an order

```
 Member    Cart    Order    Inventory    PaymentStrategy    Notifier
   │ checkout                  │              │              │
   │────────►│                 │              │              │
   │         │ buildOrder()    │              │              │
   │         │────────────────►│              │              │
   │         │                 │ reserve(*)   │              │
   │         │                 │─────────────►│              │
   │         │                 │◄─── ok ──────│              │
   │         │                 │              │              │
   │ selectPayment(WALLET)     │              │              │
   │──────────────────────────►│              │              │
   │ pay()                     │              │              │
   │──────────────────────────►│  charge(total, member)      │
   │                           │─────────────────────────────►│
   │                           │◄──────── receipt ────────────│
   │                           │ confirm(*)   │              │
   │                           │─────────────►│              │
   │                           │ status = PAID                │
   │                           │ appendLog(PAID)              │
   │                           │ notify(member, PAID)         │
   │                           │─────────────────────────────────────►│
   │◄────── orderId ───────────│              │              │       │
```

The interaction surfaces three rules:

- **Reservation happens before payment.** Reverse this and you can charge a customer for nothing.
- **Payment and confirm are atomic from the user's perspective**, but **not in implementation** — that's where saga / two-phase / outbox patterns enter.
- **Notification fires on log append**, not as a side effect of `status = X`. Decouple events from state writes.

## State diagram — Order

```
        ●
        │
        ▼
   ( PLACED ) ── pay-failed ─► ( CANCELLED ) ──► ◎
        │
        │ pay-succeeded
        ▼
    ( PAID ) ── seller-cancels ─► ( CANCELLED )
        │
        │ packed
        ▼
   ( PACKED )
        │ shipped
        ▼
  ( SHIPPED ) ── lost ─► ( REFUNDED ) ──► ◎
        │
        │ delivered
        ▼
 ( DELIVERED )
        │ return-requested
        ▼
  ( RETURNED ) ──► ◎
```

Notes:

- `CANCELLED` is reachable from `PLACED` and `PAID` only — never from `SHIPPED`. Enforce this in `Order.cancel()`.
- `RETURNED` is a separate terminal state; refund accounting differs from cancel.

## Design pattern callouts

- **Strategy.** Payment — covered above. The single most-cited pattern in this case study.
- **State.** `Order.status` graph. Use a `State` object hierarchy if status-specific behaviour grows; an enum + switch is fine to start.
- **Observer.** `OrderLog` append triggers notifications; `Notifier` subscribes.
- **Factory.** `OrderFactory.fromCart(cart, address)` — building an order from a cart is non-trivial (snapshot prices, allocate lines).
- **Composite.** `ProductCategory` tree.
- **Singleton (cautious).** `Catalog`, `Inventory` are naturally global; inject them, don't hard-Singleton.

## Common pitfalls

- **No price snapshot.** Storing only `productId` on `OrderLine` lets a seller edit the price after the order is placed. Always snapshot.
- **Mutating order status with no event log.** Auditability dies. Use `OrderLog`.
- **Inventory check separate from inventory decrement.** Classic time-of-check-to-time-of-use bug. Use a single conditional update.
- **Subclassing `Order` per payment method.** Wrong axis of variation. Use Strategy.
- **Address as a foreign-key reference.** A user changing their default address shouldn't retroactively re-route a placed order. Snapshot the address into the order.
- **Notifications hard-coded into `Order`.** Couples a domain entity to side effects. Use an observer or domain-event channel.

## Extension exercises

- **Coupons and discounts.** Add a `Discount` strategy on `OrderLine` and `Order` totals. Strategy fits again.
- **Multi-seller cart.** A cart with items from different sellers becomes multiple `Shipment`s on one `Order`. Where does that split happen — at checkout or at fulfilment?
- **Split payment.** Half wallet, half card. The current `PaymentStrategy` is single-method; turn `Order.pay()` into a list of `PaymentInstruction`s.
- **Subscriptions.** Recurring orders. Becomes its own root entity (`Subscription`) generating `Order`s on a schedule.

## Summary

| Concept | Choice |
|---|---|
| Cart vs Order | `ShoppingCart` (mutable) → snapshot → `Order` (immutable header + lines) |
| Price | Snapshot on `OrderLine.unitPrice` |
| Address | Snapshot value on `Order` |
| Status | Enum + append-only `OrderLog` for audit |
| Payment | `PaymentStrategy` interface, one impl per method |
| Inventory | Reserve-then-confirm with CAS or DB conditional update |
| Patterns | Strategy (payment), State (order), Observer (notification), Composite (category tree), Factory (order creation) |

E-commerce is intentionally the messiest case study in this tome. If you can navigate Amazon, the others are exercises in pattern application.

Next: [Restaurant Management](./05-restaurant-management.md) for a different operational domain, or jump to [Concurrent Systems](../06_Case_Studies_Concurrent_Systems/01-atm.md) for ATM, Stack Overflow, Cricinfo, and Facebook.
