# 4.5 — Sagas and Distributed Transactions

> When a business operation spans multiple services, you can't use a single database transaction. The **saga pattern** is the canonical solution: a sequence of local transactions, each in one service, with **compensating transactions** to undo on failure.

## The problem

In a monolith, a transfer:

```sql
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;
```

In microservices, the two accounts live in different services with different databases. You can't `BEGIN` across them.

Naive approaches fail:

- **Two-phase commit (2PC)**: prepare, then commit across all services. Works in theory; in practice it locks resources for long periods, doesn't scale, and is rarely supported across heterogeneous datastores.
- **Distributed locks**: prone to deadlocks, slow, complex.

## The saga pattern

Break the business operation into a **sequence of local transactions**. Each service performs its own local transaction independently. On failure, run **compensating transactions** to undo prior steps.

```
Place order:
  1. Order Service:    create order (local txn)        ───┐
  2. Payment Service:  charge card (local txn)         ───┤
  3. Inventory Service: reserve stock (local txn)      ───┤
  4. Shipping Service: schedule shipment (local txn)   ──▶│
                                                          │
  If step 4 fails:                                        │
     run compensating txns: ←─────────────────────────────┘
       cancel order, refund payment, release inventory
```

Each forward step has a corresponding "undo" step. Sagas don't roll back — they **compensate**.

## Two saga implementations

### Choreography — services react to events

Each service publishes events; others consume and react. No central coordinator.

```
Order Service: create order, publish OrderCreated
   ↓
Payment Service: hears OrderCreated, charges card, publishes PaymentSucceeded (or PaymentFailed)
   ↓
Inventory Service: hears PaymentSucceeded, reserves stock, publishes InventoryReserved
   ↓
Shipping Service: hears InventoryReserved, schedules shipment, publishes ShipmentScheduled
```

If something fails (PaymentFailed), services down the chain react by emitting compensating events (CancelOrder).

**Pros**:
- Loose coupling.
- No single point of failure.
- Each service is autonomous.

**Cons**:
- Hard to see the workflow as a whole.
- Debugging requires tracing across many services.
- Adding/changing steps requires changes in multiple services.

### Orchestration — central coordinator

A dedicated **orchestrator service** explicitly calls each step.

```
Orchestrator:
  call Order Service (create) → got OrderCreated
  call Payment Service (charge) → got PaymentSucceeded
  call Inventory Service (reserve) → got InventoryReserved
  call Shipping Service (schedule) → got ShipmentScheduled
  return success
  
On failure at any step:
  call compensating endpoints in reverse order
```

The orchestrator holds the workflow logic.

**Pros**:
- Workflow is in one place; easier to understand and modify.
- Easier monitoring and debugging.
- Easier to retry / resume.

**Cons**:
- Orchestrator is a single point of failure (mitigate with HA).
- Couples services to the orchestrator's API.
- More work for the orchestrator team.

Use orchestration for complex workflows; choreography for simple flows.

## Workflow engines

Hand-rolling orchestrators gets old. **Workflow engines** are infrastructure that runs sagas reliably:

| Engine | Description |
|---|---|
| **Temporal** | Open-source, modern, language-SDK-friendly |
| **Cadence** | Uber's original (Temporal is its successor) |
| **AWS Step Functions** | Managed, state-machine-based |
| **Apache Airflow** | Originally for batch data, now also workflows |
| **Camunda** | BPMN-based, enterprise-grade |
| **Netflix Conductor** | Open-source |

These give you:
- Durable workflow state (survives crashes).
- Automatic retries with backoff.
- Visibility (dashboards showing workflow state).
- Versioning of workflow definitions.
- Long-running flows (months or years).

If your saga has more than 3-4 steps or runs for non-trivial duration, **use a workflow engine**. Don't hand-roll persistence and retry logic.

## Designing compensations

Each forward step needs a matching **compensating** step.

| Forward step | Compensation |
|---|---|
| Create order | Cancel order |
| Charge card | Refund |
| Reserve inventory | Release reservation |
| Send email | (Can't unsend — accept; log it) |
| Allocate database row | Mark inactive |

Compensations should be **idempotent** — running them twice should be safe.

Some operations can't be compensated (sent emails, real-world actions). For those, design carefully:
- Do them **last** in the saga (after all reversible steps).
- Or use **pre-confirmation**: charge a hold on the card before doing irreversible things.

## Common saga gotchas

### 1. Saga is not ACID

Sagas trade atomicity for availability. **Intermediate states are visible**. Between "order created" and "payment charged," readers might see the order without payment.

Design the UI / consumers to handle these in-progress states gracefully.

### 2. Compensation is not undo

Compensating an "email sent" doesn't make the email un-arrive. Compensating "row created in DB" might leave audit traces. Real-world systems track this:

> "Saga rolled back at step 3. State: order #42 is in CANCELLED status; payment refunded; inventory released."

### 3. Failure modes are numerous

- Step succeeds but ACK lost → may be retried, must be idempotent.
- Compensating step fails → need retry with backoff.
- Multiple workflows interleave → must handle concurrent state changes.

Workflow engines handle most of this. Hand-rolling is error-prone.

### 4. Saga state must be durable

If the orchestrator (or all parties in choreography) crash mid-saga, the state must be recoverable. Persist saga state to a database or use a workflow engine that handles this.

### 5. Timeouts

A step might take forever. Set timeouts. On timeout, trigger compensation.

## Outbox pattern — the foundation

Most sagas rely on the **outbox pattern** to atomically write business data + publish events.

```python
def create_order(order):
    with db.transaction():
        db.insert(order)
        db.insert_outbox_event("OrderCreated", order)
    # outside transaction:
    # a separate process polls outbox, publishes to Kafka
```

This ensures: if the DB has the order, the event will eventually be published. No lost events.

The outbox table is processed by a separate dispatcher that publishes events and marks them as published.

## Two-phase commit — and why nobody uses it

For completeness: 2PC is the academic approach to distributed transactions.

```
Phase 1: coordinator asks all participants to "prepare"
Phase 2: if all said yes → coordinator says "commit"
         if any said no  → coordinator says "abort"
```

Problems:
- Coordinator failure during phase 2 leaves participants in limbo.
- Locks held throughout the protocol → low throughput.
- Few datastores support it (especially across vendors).
- Cross-region 2PC is unworkable due to latency.

Almost no modern microservices system uses 2PC. Sagas are the practical answer.

## When sagas are the right answer

- Operation spans multiple services owning different data.
- You need eventual consistency, not immediate.
- The business operation can be modeled as discrete steps.

## When sagas are overkill

- Operation fits in one service. Use a normal DB transaction.
- Operation is read-only. No transaction needed.
- Operation crosses services but you can restructure to avoid it (sometimes the right fix is "this should be one service").

## Summary

| Question | Answer |
|---|---|
| How do I do a transaction across services? | Saga |
| Choreography or orchestration? | Choreography for simple, orchestration for complex |
| How do I undo? | Compensating transactions, must be idempotent |
| Where do I store saga state? | Workflow engine (Temporal, Step Functions, etc.) |
| What about 2PC? | Don't. |
| What's the outbox pattern? | Atomic DB-write + event-publish, by writing both inside one DB transaction |

Sagas are the unglamorous but essential pattern for microservices that have any meaningful business workflow. Get them right and your system survives the failures that distributed systems inevitably encounter.

Next: service discovery and routing — how services find each other.
