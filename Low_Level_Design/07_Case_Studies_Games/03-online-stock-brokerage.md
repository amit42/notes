# 6.3 — Online Stock Brokerage System

> The brokerage system is the case study where **order types**, **watchlists**, and **external system integration** dominate. Different order types (market, limit, stop loss, stop limit) have distinct behaviour at submission and at execution — a hierarchy. Multiple users observe the same stocks via watchlists — the Observer pattern. And the system talks to a real external `StockExchange` — a place where the Singleton pattern earns its keep.

## Problem statement

Design an **online stock brokerage** where users buy and sell stocks, place orders of various types, and track holdings.

## Requirements

> **R1.** Members buy and sell stocks.
>
> **R2.** Each member has multiple watchlists; each watchlist contains multiple stock quotes.
>
> **R3.** Order types: market, limit, stop loss, stop limit.
>
> **R4.** Members have multiple "lots" of the same stock (buys at different times = different cost bases).
>
> **R5.** Reports: quarterly statements, annual tax statements.
>
> **R6.** Members deposit and withdraw money via check, wire, or electronic bank transfer.
>
> **R7.** Notifications when orders execute.

## Actors and use cases

```
              ┌──────── Stock Brokerage ────────┐
              │                                  │
 Member  ──►│ ( search stock )                  │
       ────►│ ( add to watchlist )              │
       ────►│ ( place buy / sell order )        │
       ────►│ ( cancel order )                  │
       ────►│ ( deposit / withdraw funds )      │
       ────►│ ( view portfolio )                │
       ────►│ ( view statements )               │
              │                                  │
 Admin   ──►│ ( block / unblock member )        │
              │                                  │
 System  ──►│ ( fetch stock prices )            │
       ────►│ ( execute orders )                │
       ────►│ ( send notifications )            │
              └──────────────────────────────────┘
```

## Identifying classes

External:

- **StockExchange** — the market; one (Singleton).
- **Stock** — symbol, current price.
- **StockInventory** — local mirror of the exchange's stocks.

Account / member:

- **Account** — base.
- **Member**, **Admin** — roles.

Portfolio:

- **StockPosition** — all of a member's stocks.
- **StockLot** — a particular buy with its cost basis.
- **Watchlist** — observed stocks.

Orders:

- **Order** — abstract.
- **MarketOrder**, **LimitOrder**, **StopLossOrder**, **StopLimitOrder** — concrete.
- **OrderPart** — a partial fill (an order may execute in pieces).

Money movement:

- **MoneyTransfer** — abstract: **Deposit**, **Withdraw**.
- **TransferMethod** — Check, Wire, Electronic.

Reports / notifications:

- **Statement** — periodic summary.
- **Notification** — alerts.

Enums:

```
enum OrderStatus      { OPEN, FILLED, PARTIALLY_FILLED, CANCELLED }
enum ReturnStatus     { SUCCESS, FAIL, INSUFFICIENT_FUNDS, INSUFFICIENT_QUANTITY }
enum TimeEnforcement  { GOOD_TILL_CANCELLED, FILL_OR_KILL, IMMEDIATE_OR_CANCEL,
                        ON_THE_OPEN, ON_THE_CLOSE }
enum AccountStatus    { ACTIVE, CLOSED, BLACKLISTED }
```

## Class diagram (ASCII)

```
   ┌──────────────────┐
   │  StockExchange   │ «singleton»
   │──────────────────│
   │ placeOrder(o)    │
   │ fetchQuotes()    │
   └────────┬─────────┘
            │ used by
            ▼
   ┌──────────────────┐ 1   *    ┌──────────────┐
   │ StockInventory   │──────────│    Stock     │
   └──────────────────┘          │──────────────│
                                 │ symbol       │
                                 │ price        │
                                 └──────────────┘

   ┌──────────────┐ 1   *   ┌──────────────┐
   │   Account    │◇────────│  Watchlist   │
   │──────────────│         └──────┬───────┘
   │ funds        │                │ *
   │──────────────│                ▼
   │ deposit()    │           ┌────────┐
   │ withdraw()   │           │ Stock  │
   └──┬───────────┘           └────────┘
      │ 1
      │ ◇ has
      ▼ 1
   ┌──────────────────┐
   │ StockPosition    │
   │──────────────────│
   │ totalQty         │
   └──┬───────────────┘
      │ 1
      │ ◆ owns
      ▼ *
   ┌──────────────────┐
   │   StockLot       │
   │──────────────────│
   │ quantity         │
   │ purchaseDate     │
   │ purchasePrice    │
   └──────────────────┘

   ┌──────────────────┐
   │      Order       │ «abstract»
   │──────────────────│
   │ orderNumber      │
   │ stock            │
   │ quantity         │
   │ side (BUY/SELL)  │
   │ status           │
   │ timeEnforcement  │
   │──────────────────│
   │ submit()         │
   │ cancel()         │
   └──┬───────────────┘
      │
      ├──▷ MarketOrder
      ├──▷ LimitOrder      (limitPrice)
      ├──▷ StopLossOrder   (stopPrice)
      └──▷ StopLimitOrder  (stopPrice, limitPrice)

   ┌──────────────┐
   │  OrderPart   │
   │──────────────│
   │ qty, price   │
   │ executedAt   │
   └──────────────┘   (1 Order has many OrderParts on partial fills)

   ┌──────────────┐
   │MoneyTransfer │ «abstract»
   └────┬─────────┘
        ├──▷ Deposit (CheckDeposit, WireDeposit, ElectronicDeposit)
        └──▷ Withdraw (similar)
```

## Order types — the heart of the design

Four order types, four different behaviours at submission and execution:

- **Market Order.** Execute immediately at current market price. The simplest.
- **Limit Order.** Execute only if price reaches the specified `limitPrice` (or better).
- **Stop Loss Order.** Trigger as a market order when the stock reaches a `stopPrice` (typically used to limit losses).
- **Stop Limit Order.** When `stopPrice` is hit, becomes a limit order with `limitPrice`.

Each is naturally a subclass:

```java
abstract class Order {
    String symbol;
    int quantity;
    Side side;
    OrderStatus status;
    TimeEnforcement timeRule;
    List<OrderPart> parts = new ArrayList<>();

    abstract boolean canExecuteAt(double marketPrice);
}

class MarketOrder extends Order {
    boolean canExecuteAt(double p) { return true; }
}

class LimitOrder extends Order {
    double limitPrice;
    boolean canExecuteAt(double p) {
        return side == Side.BUY ? p <= limitPrice : p >= limitPrice;
    }
}

class StopLossOrder extends Order {
    double stopPrice;
    boolean triggered;
    boolean canExecuteAt(double p) {
        if (!triggered) {
            triggered = (side == Side.SELL ? p <= stopPrice : p >= stopPrice);
        }
        return triggered;  // once triggered, behaves like a market order
    }
}

class StopLimitOrder extends Order {
    double stopPrice;
    double limitPrice;
    boolean triggered;
    boolean canExecuteAt(double p) {
        if (!triggered) {
            triggered = (side == Side.SELL ? p <= stopPrice : p >= stopPrice);
        }
        if (!triggered) return false;
        return side == Side.BUY ? p <= limitPrice : p >= limitPrice;
    }
}
```

This is **inheritance + polymorphism** at its best. Adding a new order type (trailing stop, iceberg) means a new subclass; no existing class needs to change.

## Key sequence — placing a buy order

```
   Member    BrokerSvc      Account     Order      Exchange    Notifier
   │ buy(symbol, qty, type)
   │─────────►│             │           │           │           │
   │          │ check funds │           │           │           │
   │          │────────────►│           │           │           │
   │          │◄── ok ──────              │           │           │
   │          │ create Order(symbol, qty, type)      │           │
   │          │────────────────────────►│           │           │
   │          │ submit()                  │           │           │
   │          │ ─────────────────────────►│           │           │
   │          │                          │ placeOrder(this)
   │          │                          │ ────────►│           │
   │          │                          │           │           │
   │          │                          │ (later) executionEvent │
   │          │                          │◄──────────│           │
   │          │                          │ status=FILLED         │
   │          │                          │ addOrderPart(qty, px) │
   │          │                          │                       │
   │          │                          │ notifyMember()        │
   │          │                          │ ────────────────────►│
   │◄── status updates via push ─        │                       │
```

## Watchlist observer

A watchlist is a list of stocks a member follows. When the stock price changes, the watchlist should be updated:

```
   StockExchange ── publishes ──► StockInventory
                                        │
                                        │ price updates
                                        ▼
                                  Stock.notifyObservers()
                                        │
                                        ▼
                                  Watchlist.onPriceChange()
                                        │
                                        ▼
                                  Notifier.alert(member)  (if alert threshold)
```

## Design pattern callouts

- **Singleton.** `StockExchange` is the canonical Singleton — there's exactly one market connection, and many parts of the system route through it. The course materials use this pattern explicitly. In production, dependency injection of a single instance is preferred, but the *conceptual* pattern is the same.
- **Strategy / inheritance.** Order types via subclassing.
- **Observer.** Watchlists observe Stock; Notifier observes Order; StockInventory observes StockExchange.
- **Command (light).** Orders are command-like — `submit()`, `cancel()`. The exchange holds a queue of commands.
- **State.** Order status enum (`OPEN → PARTIALLY_FILLED → FILLED` / `CANCELLED`).

## Code skeleton

```java
public class StockExchange {
    private static StockExchange instance;
    private StockExchange() { }
    public static synchronized StockExchange getInstance() {
        if (instance == null) instance = new StockExchange();
        return instance;
    }

    public boolean placeOrder(Order o) {
        return submitOrder(o);
    }
    private boolean submitOrder(Order o) { /* talk to broker */ return true; }
}

public class Member extends Account {
    private List<Watchlist> watchlists = new ArrayList<>();
    private StockPosition position;
    private double availableFunds;

    public ReturnStatus placeBuyOrder(String symbol, int qty, Order order) {
        if (availableFunds < order.estimateCost()) {
            return ReturnStatus.INSUFFICIENT_FUNDS;
        }
        order.attachAccount(this);
        StockExchange.getInstance().placeOrder(order);
        return ReturnStatus.SUCCESS;
    }
}

public class StockPosition {
    private Map<String, List<StockLot>> lotsBySymbol = new HashMap<>();

    public void buy(String symbol, int qty, double price) {
        lotsBySymbol
            .computeIfAbsent(symbol, k -> new ArrayList<>())
            .add(new StockLot(qty, price, LocalDate.now()));
    }

    public int totalShares(String symbol) {
        return lotsBySymbol.getOrDefault(symbol, List.of())
            .stream().mapToInt(StockLot::quantity).sum();
    }
}

public class Watchlist {
    private String name;
    private List<Stock> stocks = new ArrayList<>();
    private List<PriceAlert> alerts = new ArrayList<>();

    public void add(Stock s) {
        stocks.add(s);
        s.subscribe(this::onPriceChange);
    }

    private void onPriceChange(Stock s, double newPrice) {
        alerts.stream()
            .filter(a -> a.matches(s, newPrice))
            .forEach(PriceAlert::fire);
    }
}
```

## Common pitfalls

- **Hard-coding one order type.** Trying to make a single `Order` class with flags for limitPrice/stopPrice gets tangled fast.
- **Mutable `Stock.price` without observers.** Watchlists become stale.
- **Treating `StockExchange` as just an HTTP client.** It's a domain object — even if it delegates to HTTP, model it as a class so consumers depend on the abstraction.
- **Forgetting partial fills.** Real orders execute over many transactions; `OrderPart` makes this explicit.
- **No idempotency on order submission.** Resubmitting an order should not duplicate execution.

## Extension exercises

- **Margin trading.** A member can borrow against existing holdings; need a `MarginAccount` subclass with borrowing limits.
- **Conditional orders.** Order chains (one-cancels-other).
- **Tax-lot selection.** When selling, let the member choose which `StockLot` to sell from (FIFO, LIFO, highest-cost-basis).

## Summary

| Concept | Choice |
|---|---|
| External system | `StockExchange` modelled as a (Singleton) facade |
| Order types | Inheritance with polymorphic `canExecuteAt` |
| Holdings | `StockPosition` containing `StockLot`s |
| Live data | Observer pattern from Exchange to Watchlist |
| Partial fills | `OrderPart` collection per Order |
| Patterns | Singleton (cautious), Observer, Inheritance, State (light), Command (light) |

Next: [LLD Interview Approach](../08_LLD_Interview_Approach/01-the-interview-loop.md).
