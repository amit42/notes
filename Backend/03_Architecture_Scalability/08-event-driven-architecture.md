# 3.8 — Event-Driven Architecture

> An **event-driven architecture (EDA)** is a system style where components communicate by **publishing and consuming events** instead of calling each other directly. The decoupling buys flexibility — new consumers can subscribe without changes to producers. The cost — eventual consistency and harder debugging — is real but often worth paying.

## The core idea

Two styles of communication:

### Request-driven (RPC, REST)

```
   Service A ──(call: pleaseDoX)──▶ Service B
   Service A ◀── result ──         Service B
```

Service A explicitly calls Service B. A knows about B. A waits for the result.

### Event-driven

```
   Service A ──(publish: "X happened")──▶ Event bus
                                            │
                                            ▼
                                       (subscribers)
                                         B, C, D ...
```

Service A publishes a fact: "X happened." It doesn't know or care who's listening. Anyone interested subscribes to the event.

## Why event-driven

When something happens in your system, multiple things often need to react:

> User signs up:
> - Send welcome email
> - Add to CRM
> - Award welcome bonus
> - Update analytics
> - Trigger fraud check

**Request-driven** approach: signup service calls each of 5 other services. Tightly coupled. Adding a 6th means modifying the signup service.

**Event-driven** approach: signup service emits `UserSignedUp`. Each other service subscribes. Adding a 6th doesn't touch signup at all.

## Benefits

| ✓ | Why |
|---|---|
| **Loose coupling** | Producers don't know about consumers |
| **Independent evolution** | New consumers added without changing producers |
| **Asynchronous** | Producer doesn't wait for consumers to finish |
| **Multi-consumer fanout** | Many services can react to the same event |
| **Auditability** | The event log is a full history of what happened |
| **Replay-ability** | Reprocess events to fix bugs or build new features |

## Costs

| ✗ | Why |
|---|---|
| **Eventual consistency** | Consumers update later, not synchronously |
| **Harder debugging** | A request spans services in unclear order |
| **Schema management** | Event schemas must be versioned carefully |
| **Failure modes** | A consumer failing silently can cause downstream issues |
| **Operational complexity** | Need a robust event bus / queue infrastructure |

## Events vs commands

A subtle but important distinction:

| Concept | What it expresses |
|---|---|
| **Event** | A fact: "X happened." Past tense. Already true. |
| **Command** | A request: "Please do Y." Imperative. May be rejected. |

**Events**: `UserSignedUp`, `OrderPlaced`, `PaymentReceived`.
**Commands**: `SendEmail`, `ChargeCard`, `CreateInvoice`.

In a pure event-driven system, you communicate via events only. Commands sneak in when the abstraction breaks down — and that's fine, just be deliberate about it.

## Event types

### Domain events

Business-meaningful facts. The kind you'd write in user-facing changelogs.

```
OrderPlaced
PaymentReceived
ShipmentDispatched
EmailDelivered
```

### Change events / change data capture (CDC)

"Field X in row Y of table Z changed from A to B." Lower-level, machine-readable, useful for downstream syncing.

```
UserTable.row(42).email changed from "old@example.com" to "new@example.com"
```

CDC is common for keeping search indexes, caches, and analytics warehouses in sync with the source database — without coupling app code to those consumers.

### Integration events

Cross-team or cross-system events at a defined boundary.

```
PartnerPaymentNotificationReceived
ThirdPartyShipmentUpdated
```

## Common patterns

### Notification — fire and forget

```
ServiceA ──▶ "UserSignedUp"
                │
                ├──▶ EmailService (sends welcome)
                ├──▶ AnalyticsService (counts)
                └──▶ CRMService (creates record)
```

Each consumer independently does its thing. ServiceA moves on.

### Event-carried state transfer

The event includes enough data that subscribers don't need to call back for details.

```
UserSignedUp:
  user_id: 42
  email: "user@example.com"
  signup_date: ...
  referrer: "google"
```

vs. a thin event:

```
UserSignedUp:
  user_id: 42
  (consumers must call UserService.getUser(42) for details)
```

Event-carried state transfer reduces back-calls and dependencies. Trade-off: events get bigger.

### Saga pattern — long-running workflows

A business process spans many services. Each step is an event; the next service consumes it and may publish the next event.

```
PlaceOrder
   ↓ (Order Service publishes OrderPlaced)
Charge Card
   ↓ (Payment Service publishes PaymentSucceeded — or PaymentFailed)
Reserve Inventory
   ↓ (Inventory Service publishes InventoryReserved)
Ship Order
   ↓ (Shipping Service publishes ShipmentDispatched)
Notify User
```

Each step is reactive. Failure at any step can trigger a **compensating event** to undo earlier steps.

### Event sourcing

Store the **history of events** as the canonical record. Current state is derived by replaying events.

```
Account 42 events:
  AccountOpened           → balance = 0
  Deposited(100)          → balance = 100
  Withdrew(20)            → balance = 80
  Deposited(50)           → balance = 130
```

Powerful for:
- Audit trail (full history is the source of truth).
- Debugging (replay to reconstruct past states).
- Time travel (what did the system look like yesterday?).
- New consumers (replay history to populate a new view).

Costs:
- Schema migration is complex (old events don't disappear).
- Performance: replaying many events to compute current state is slow → must build snapshots.
- Conceptually different from CRUD; harder for new devs.

### CQRS — Command Query Responsibility Segregation

Separate the **write model** (events going in) from the **read model** (views queried by clients).

```
Writes:  Commands → events → event store
                                 │
Reads:                           ▼
                          Projections / views ← optimized for reading
                          (e.g., a SQL DB or search index)
```

Each read model is a materialized projection of the events. You can have multiple — a high-perf cache, a SQL warehouse, an Elasticsearch index — all derived from the same event stream.

CQRS pairs naturally with event sourcing but doesn't require it.

## Data replication and bounded contexts

In microservices (chapter 4), each service owns its own data. But sometimes service B needs data from service A.

Three approaches:

1. **B calls A's API** every time it needs the data. Coupling. Latency. A becomes a SPOF.

2. **B subscribes to A's events** and maintains its own copy of the relevant data. Eventually consistent. B is autonomous.

3. **Shared database**. Tight coupling at the worst layer; usually a bad idea.

Option 2 is the event-driven answer. Each service publishes events about its domain; other services that need that data subscribe and keep a **local read-only copy**.

The trade-off: B's copy is **eventually consistent** with A's source-of-truth. If a customer updates their email in service A and service B's local copy hasn't caught up yet, B might briefly act on the old email.

## Inconsistencies and CAP

Distributed systems run into the **CAP theorem** — you can have at most 2 of (Consistency, Availability, Partition tolerance).

Network partitions are inevitable. So practical systems choose between:

- **CP** (Consistency + Partition tolerance): refuse to serve when nodes can't communicate. Examples: traditional databases under strong consistency, ZooKeeper, etcd.
- **AP** (Availability + Partition tolerance): keep serving, accept temporary inconsistency. Most event-driven systems.

For event-driven architectures: **expect eventual consistency**. Design UI / UX to tolerate brief staleness. Use idempotent operations. Use versioning and conflict resolution where two services might update the same logical entity.

## Practical event design

When designing events:

### Use names that are facts, in past tense

✅ `OrderPlaced`, `PaymentSucceeded`
❌ `CreateOrder`, `ProcessPayment`

### Include enough state that consumers don't need to call back

✅ `OrderPlaced { order_id, user_id, total, items_count, currency, placed_at }`
❌ `OrderPlaced { order_id }` (forces every consumer to call OrderService)

### Include a unique event ID and a timestamp

For deduplication and ordering:

```json
{
  "event_id": "evt-abc123",
  "type": "OrderPlaced",
  "timestamp": "2026-05-24T15:30:00Z",
  "payload": { ... }
}
```

### Version your event schemas

```json
{
  "event_id": "...",
  "type": "OrderPlaced",
  "schema_version": "v2",
  ...
}
```

Schema evolution is the second-hardest problem in event-driven systems (after consistency). Use a **schema registry** (Confluent Schema Registry, AWS Glue Schema Registry) and tools like Avro or Protobuf that support schema evolution natively.

## When NOT to use EDA

- **Synchronous user-facing operations** where you need an immediate answer.
- **Simple CRUD apps** with one team.
- **When strong consistency is mandatory** for the whole flow.
- **When the operational cost of an event bus** exceeds the design benefit.

Event-driven is a *tool*, not a default. Use it where the decoupling, async-ness, and replay-ability earn their keep.

## The honest summary

EDA is fantastic when:
- You have multiple services that need to react to the same things.
- Loose coupling matters more than synchronous consistency.
- You can tolerate eventual consistency.
- You have the infrastructure (Kafka, observability, schema management) in place.

EDA hurts when:
- You bolt it onto a system that wasn't designed for it.
- Your team can't yet reason about distributed systems.
- Strong consistency is a hard requirement.
- The operational complexity overwhelms the team.

Many successful systems are a hybrid — synchronous calls for the request path; events for downstream reactions. Pick the right tool per situation.

Next: CAP and consistency models — the theoretical foundation behind these trade-offs.
