# 4.3 — Integration Patterns: Sync vs Async

> Services need to talk. The two big choices: **synchronous** (request/response — REST, gRPC) and **asynchronous** (events/messages via a queue or log). Each has its place; modern systems use both.

## Synchronous communication

The classical pattern. Service A calls Service B, waits for response, continues.

```
A ──── HTTP POST /orders ────▶ B
A ◀──── 201 Created ────       B
```

### When sync is right

- **Request really needs a result** to proceed (user-facing flows).
- **Latency-sensitive** interactions where queueing would slow things.
- **Strong consistency** required in the immediate transaction.
- Simple to reason about.

### Protocols

| Protocol | Best for | Trade-off |
|---|---|---|
| **REST** | Public APIs, polyglot teams | Text-based, verbose |
| **gRPC** | Internal high-throughput services | Binary, type-safe; less browser-friendly |
| **GraphQL** | Frontend-to-backend, flexible queries | Server complexity |
| **SOAP** | Enterprise legacy | Heavy; mostly historical |

For internal microservice-to-microservice: **gRPC** for performance, **REST** for simplicity.

For frontend-to-backend: **REST** or **GraphQL**.

### Costs

- **Coupling**: caller must know where the callee is and that it's up.
- **Cascade failures**: if B is down, A blocks. If A's clients then block too, the whole system locks up.
- **Latency adds up**: each hop is a round-trip.

## Asynchronous communication

Service A publishes an event/message. Anyone interested consumes it.

```
A ──── publishes "OrderPlaced" ────▶ Queue/Topic
                                        │
                                        ├──▶ B (charges card)
                                        └──▶ C (updates inventory)
```

### When async is right

- **Multiple things must happen** in reaction to one trigger (fan-out).
- **The trigger doesn't need a response** for itself to complete.
- **Loose coupling** — A doesn't know who consumes events.
- **Resilience** — if a consumer is down, messages queue up; nothing else breaks.

### Implementations

- **Message queues** (RabbitMQ, SQS) — work-queue style.
- **Event logs** (Kafka, Kinesis) — durable, replayable.
- **Pub/sub services** (Google Pub/Sub, Redis Pub/Sub) — fan-out.

For most microservices fanning out domain events: **Kafka** is the default.

### Costs

- **Eventual consistency**: consumers update later, not synchronously.
- **Operational complexity**: must run and monitor the messaging infrastructure.
- **Debugging is harder**: a request spans services in unclear order.
- **Schema evolution**: event schemas must be versioned carefully.

## The reasonable default architecture

A mature microservices system uses **both**:

```
Synchronous (request/response):
  - User-facing API gateway → services (need immediate answer)
  - Read-only queries between services (latency-sensitive)
  - Auth checks (must complete before request continues)

Asynchronous (events):
  - State-change notifications (someone made an order → many reactions)
  - Eventual consistency between services
  - Background work (emails, image processing, analytics)
  - Audit logging
```

## The integration patterns you'll see

### API Gateway

A single entry point in front of many services:

```
   Client ──▶ API Gateway ──┬──▶ Service A
                            ├──▶ Service B
                            └──▶ Service C
```

The gateway handles:
- Authentication / authorization
- Rate limiting
- Request routing
- Response aggregation (sometimes)
- Logging, metrics

Examples: Kong, AWS API Gateway, Zuul, Envoy, Traefik.

### Backend-for-Frontend (BFF)

A specialized backend per frontend client:

```
   Web client    ── BFF (web) ──┬──▶ Service A
   Mobile client ── BFF (mobile) ─┤
   Partner API   ── BFF (partner) ─┴──▶ Service B, C, ...
```

Each BFF tailors data shape and bandwidth for its specific consumer. Frees backend services to expose a clean API; lets each client team optimize independently.

### Event-carried state transfer

When publishing events, include enough data that subscribers don't need to call back:

```json
{
  "type": "OrderPlaced",
  "order_id": 42,
  "user_id": 100,
  "total": 99.50,
  "items": [...],
  "currency": "USD",
  "placed_at": "..."
}
```

Subscribers can act without calling the Order Service for details.

### Outbox pattern

Atomically: write to your DB + write to your event log.

The naive approach has a race: you write to the DB, then publish to Kafka — but what if the Kafka publish fails? Your DB has the new state but no event was published.

Outbox solution:

1. Inside the same DB transaction, write both the business data **and** an event row in an `outbox` table.
2. A separate process polls the outbox table and publishes events to Kafka, then marks them as published.

This guarantees: if the data is in the DB, the event will eventually be published.

### Saga

Long-running business transaction across multiple services. Each step is local to one service; failures trigger compensating actions in the others.

(Chapter 4.7 covers sagas in detail.)

### Choreography vs orchestration

Two ways to coordinate multi-service workflows:

| Style | How it works |
|---|---|
| **Choreography** | Each service reacts to events; no central coordinator. |
| **Orchestration** | A central orchestrator calls each service in order. |

Choreography is more decoupled but harder to reason about (where does the workflow live?). Orchestration is centralized but easier to monitor and modify.

For short flows: choreography.
For complex flows with many branches: orchestration (use a workflow engine like Temporal, Cadence, or Step Functions).

## Communication anti-patterns

### Shared database

Two services share a DB. The DB schema is the coupling. **Don't.**

### Distributed monolith

Services call each other synchronously in long chains. One service failing cascades everywhere. You have all the cost of microservices, none of the benefits.

### "Chatty" services

Service A makes 50 calls to Service B to render one user request. Each is a network round-trip. Slow.

Fix: batch APIs, or rethink the boundary (these probably should be one service).

### Over-using HTTP for internal calls

Internal traffic doesn't need HTTP's overhead. gRPC is much faster for service-to-service.

## Cost of integration

Every integration has cost:

- **Latency**: each network call adds 1-10ms.
- **Failure modes**: each call can fail. You need timeouts and retries.
- **Coupling**: caller depends on callee's contract.

Minimize integrations. Embed the data you need (event-carried state transfer). Reduce chains (don't make A → B → C if you can do A → B and B → C in parallel).

## Summary table

| Need | Use |
|---|---|
| User-facing operation that needs an immediate answer | Synchronous (REST / gRPC) |
| Internal high-throughput, type-safe | gRPC |
| Multiple downstream actions on one trigger | Event published to Kafka / queue |
| Background work | Queue (SQS, RabbitMQ) |
| Long-running multi-step workflow | Saga (orchestrated or choreographed) |
| Audit / change-feed for analytics | Event stream (Kafka) |
| Cross-DB state propagation | CDC → event stream |

Get this mix right and your microservices system feels coherent. Get it wrong and you have either a brittle synchronous mess or an unintelligible async sprawl.

Next: messaging with Kafka — the practical default for inter-service events.
