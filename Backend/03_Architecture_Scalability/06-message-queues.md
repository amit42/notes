# 3.6 — Message Queues

> A **message queue** is a buffer between a producer (creating work) and a consumer (doing work). Decouples the two — producer doesn't wait for consumer; consumer takes work at its own pace. Foundation for async architectures, background jobs, event-driven systems, and reliable cross-service communication.

## The core idea

Without a queue:
```
Producer ──── direct call ────▶ Consumer
   ↑                                ↓
   └─── waits for response ─────────┘
```

The producer blocks while the consumer works. If the consumer is slow, the producer is slow. If the consumer crashes, the work is lost.

With a queue:
```
Producer ──▶ [Queue] ──▶ Consumer
```

The producer drops work in the queue and moves on. The consumer pulls work when ready. They are **decoupled in time** (async) and **decoupled in scale** (each can have its own number of replicas).

## Why use a queue

Common use cases:

1. **Background jobs**: send email, resize an image, generate a PDF. Don't make the user wait.

2. **Smooth out spikes**: a burst of 10× normal traffic can be absorbed by the queue without overwhelming consumers.

3. **Reliable inter-service communication**: even if the consumer is down, the message persists in the queue until it can be processed.

4. **Fan-out**: one message → many consumers (notifications service, analytics service, etc).

5. **Decoupling deploys**: producer and consumer can be deployed independently.

## Two messaging models

### Point-to-point (work queue)

Each message is delivered to **exactly one** consumer. If multiple consumers are subscribed, they each get a portion.

```
                ┌── Consumer A
Producer ── Queue ── Consumer B   (each message goes to one of them)
                └── Consumer C
```

Use for: work distribution, parallel processing.

Examples: Amazon SQS, RabbitMQ work queues, Redis lists.

### Publish-subscribe (pub-sub / topic / event bus)

Each message is delivered to **all** subscribers. One-to-many.

```
                ┌── Consumer A  (gets all msgs)
Producer ── Topic ── Consumer B  (gets all msgs)
                └── Consumer C   (gets all msgs)
```

Use for: notifications, event broadcasting, multiple parallel reactions to the same event.

Examples: Apache Kafka, Redis pub/sub, Google Pub/Sub, AWS SNS.

In Kafka, both models coexist — each consumer group gets all messages; consumers within a group split the work.

## Common message brokers

| Broker | Style | Strengths |
|---|---|---|
| **Kafka** | Log + pub-sub | High throughput, durable log, replayable; *the* default for event streaming |
| **RabbitMQ** | Smart broker | Flexible routing (topic, fanout, direct exchanges); good for traditional queueing |
| **AWS SQS** | Managed point-to-point | Simple, scales infinitely, no ops |
| **AWS SNS** | Managed pub-sub | Combines with SQS for fan-out |
| **Redis Streams** | Lightweight log | If you already have Redis |
| **NATS** | Cloud-native messaging | Low-latency, modern protocol |
| **Google Pub/Sub** | Managed | GCP's standard |

For most new projects: **Kafka** for event streaming, **SQS** for simple work queues, **RabbitMQ** for complex routing. Use what your cloud offers when possible.

## Kafka — the event log model

Kafka deserves a closer look because it's become the de-facto standard for streaming systems.

### Key concepts

| Term | Meaning |
|---|---|
| **Topic** | A named log (like a "subject") |
| **Partition** | A subdivision of a topic. Each partition is an ordered log. |
| **Producer** | Writes to topics |
| **Consumer** | Reads from topics |
| **Consumer group** | A group of consumers cooperatively reading a topic. Each partition is read by exactly one consumer in the group. |
| **Offset** | A consumer's position in the log (which messages it has read) |
| **Broker** | A Kafka server |
| **Cluster** | Multiple brokers (3+ for production) |

### How it works

```
Topic "orders" — 3 partitions
Partition 0: [m1][m2][m3][m4][m5] ...
Partition 1: [m1][m2][m3][m4][m5] ...
Partition 2: [m1][m2][m3][m4][m5] ...

Producer hashes message key → picks partition → appends.

Consumer group "billing":
  Consumer 0 → reads Partition 0
  Consumer 1 → reads Partition 1
  Consumer 2 → reads Partition 2

Consumer group "analytics":
  Consumer 0 → reads partitions 0, 1
  Consumer 1 → reads partition 2

Both consumer groups get ALL messages, just in parallel.
```

### Why Kafka won

- **Durable log** — messages are persisted to disk and replicated across brokers. Consumers can replay from any point.
- **High throughput** — millions of messages per second on commodity hardware.
- **Scalable horizontally** — add partitions to scale, add brokers to scale.
- **Ordered within a partition** — messages with the same key always go to the same partition, so order is preserved.
- **Multiple consumer groups** — different services can independently consume the same event stream.

Trade-offs:
- Operational complexity (running Kafka is non-trivial — though managed offerings like Confluent Cloud and MSK help).
- Eventual consistency (cross-partition ordering is not preserved).

## Delivery semantics

Three flavors:

| Semantic | What it guarantees |
|---|---|
| **At most once** | Messages might be lost, never duplicated |
| **At least once** | Messages might be duplicated, never lost |
| **Exactly once** | Each message processed exactly once |

**At least once** is the typical default — losing messages is usually unacceptable. The consumer must be **idempotent** to handle duplicates.

**Exactly once** is harder than it looks — typically requires transactional support across producer + broker + consumer, with idempotency keys.

### Idempotency — the consumer's job

If a message might be delivered twice, the consumer must produce the same result whether it processes the message once or twice.

```python
def handle_order_created(msg):
    order_id = msg.order_id
    if db.order_exists(order_id):
        return  # already processed
    db.create_order(msg)
```

Common patterns:
- **Use the message's unique ID** as a deduplication key.
- **UPSERT** instead of INSERT (idempotent by definition).
- **Idempotency keys** stored in a "processed messages" table.

## Acknowledgment

How does the queue know a message has been processed?

```
Consumer fetches message → does work → ACKs to broker → broker deletes/marks processed
                                  ↑
                          (if consumer crashes before ACK,
                           broker redelivers the message)
```

Without ACK, the broker would have to assume "consumer got it, delete." Then if the consumer crashed mid-processing, the message would be lost.

Most queues let the consumer choose when to ACK:

- **ACK before processing** → fast, but you lose messages on crash.
- **ACK after processing** → safe, but might double-process if crash *during* ACK.

Default to **ACK after**, design consumers to be idempotent.

## Dead-letter queues

What if a message can't be processed (malformed, code bug)? The consumer keeps retrying, fails every time, and blocks the queue.

A **dead-letter queue (DLQ)** is a separate queue for messages that have failed too many times. The main queue moves on; the DLQ holds bad messages for human inspection.

```
Main queue ── consumer ── if fails N times → DLQ
                           else → ACK and move on
```

Always set up a DLQ. Always alert on DLQ depth > 0.

## Backpressure and consumer scaling

If producers add to the queue faster than consumers process, the queue grows unboundedly. Eventually:
- Memory / disk fills up.
- Latency from produce-to-consume grows.

Defenses:
1. **Scale up consumers** when queue depth grows (auto-scaling).
2. **Apply backpressure** — slow down or reject producers when the queue is too full.
3. **Drop low-priority messages** if the system is saturated.

Monitor:
- **Queue depth** (number of unprocessed messages).
- **Consumer lag** (Kafka: how far behind consumers are).
- **Processing rate** (messages/sec per consumer).
- **Failure rate** (messages going to DLQ).

## Patterns

### Async task queue

Web request → enqueue task → return immediately to user. Background worker eventually processes.

```python
@app.post("/upload-image")
def upload_image(file):
    image_id = store_in_s3(file)
    queue.enqueue("resize_image", {"image_id": image_id})
    return {"status": "queued", "image_id": image_id}
```

### Saga / event-driven workflow

A business process spans multiple services. Each step publishes an event; the next service consumes it.

```
Order Service → publishes "OrderCreated" → Payment Service consumes,
charges card → publishes "PaymentSucceeded" → Shipping Service consumes,
prepares shipment → publishes "ShipmentReady" ...
```

Each step is independent. If shipping is down, the events queue up; when it comes back, it catches up.

### Fan-out

One event → many subscribers, each doing its own thing.

```
"UserSignedUp" event:
  → Welcome email service
  → Analytics service
  → CRM sync service
  → Welcome bonus credit service
```

Decoupled — the signup service doesn't know who's listening.

### Event sourcing

Instead of storing the *current state* of an entity, store the **history of events** that produced it. Replay events to reconstruct state.

```
account_balance = 0
events: [Deposited(100), Withdrew(20), Deposited(50)]
→ replay → 0 + 100 - 20 + 50 = 130
```

Powerful for audit, debugging, and time-travel. Complex to operate. Use intentionally.

## When NOT to use a queue

- **Strong consistency requirements**: cross-queue operations are eventually consistent at best.
- **Low-latency synchronous responses**: queues add latency. If you need < 10ms, direct calls + caching beat queues.
- **Simple CRUD apps**: just use direct calls; queues are overkill.

## A reasonable default architecture

For a mid-sized SaaS:

```
                    Web servers
                        │
                        ├──> Sync calls to other services
                        │
                        └──> Kafka (or SQS)
                              │
                              ├──> Email worker pool
                              ├──> Analytics consumer
                              ├──> Search index updater
                              └──> Audit log writer
```

Sync calls for things that need an immediate answer. Async via queue for everything else — emails, image processing, notifications, analytics, search updates, audit logs.

Next: data ingestion and pipelines — the larger story for ingesting and processing data at scale.
