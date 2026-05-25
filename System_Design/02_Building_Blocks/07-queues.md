# 2.7 — Message Queues

> A message queue is the asynchronous backbone of every non-trivial system. The Backend tome's [3.6 Message Queues](../../Backend/03_Architecture_Scalability/06-message-queues.md) covers fundamentals; this chapter focuses on the **Kafka deep-dive** (because it's the 2026 default for event streams) and the system-design implications: delivery semantics, ordering, fan-out, and DLQs.

## What a queue gives you

Four orthogonal benefits:

1. **Decoupling**: producer doesn't know who consumes; consumer doesn't know who produced. Either can be replaced.
2. **Buffering**: producer is bursty; consumer is steady. The queue absorbs the spike.
3. **Async work**: the producer doesn't wait for the consumer. Sub-100ms request → background worker takes minutes.
4. **Reliability**: the queue persists messages so consumer crashes don't lose work.

A queue is the right answer whenever you find yourself writing "fire and forget" code or worrying about a slow downstream service taking out the user's request.

## Two queue paradigms

### Point-to-point (work queue)

```
Producer ─► [Queue] ─► Consumer 1
                    ─► Consumer 2  (one of them processes each message)
                    ─► Consumer 3
```

- Each message is delivered to **exactly one consumer**.
- Multiple consumers parallelise work.
- Classic for background-task patterns.

Examples: SQS, RabbitMQ work-queue, Celery.

### Publish-subscribe (event stream)

```
Publisher ─► [Topic] ─► Subscriber A (reads all)
                    ─► Subscriber B (reads all)
                    ─► Subscriber C (reads all)
```

- Each message is delivered to **every subscriber**.
- New subscribers can join and read the topic's history.
- Classic for event-driven architectures.

Examples: Kafka, Google Pub/Sub, AWS SNS+SQS pattern.

Many modern systems (Kafka, Pulsar) blur the line: a topic has multiple consumer groups; within a group, each message goes to one consumer; across groups, every group sees every message. You get both paradigms from one tool.

## Kafka — the 2026 default for event streams

Apache Kafka is a distributed, partitioned, replicated **commit log**. The mental model:

- A **topic** is an append-only log of messages.
- Each topic is split into **partitions** (the unit of parallelism).
- Each partition is **replicated** across brokers (for HA).
- Producers append; consumers read at their own pace.
- Old messages are kept for a configurable retention (hours, days, forever).

```
Topic "orders" with 3 partitions:

Partition 0: [m1, m4, m7, m10, ...]  →  consumer A1
Partition 1: [m2, m5, m8, m11, ...]  →  consumer A2
Partition 2: [m3, m6, m9, m12, ...]  →  consumer A3

(3 consumers in group "A" read in parallel; ordering is per-partition only.)
```

### Why Kafka won

- **Throughput**: millions of messages per second per broker (sequential disk + page cache).
- **Durability**: messages on disk, replicated; opt-in to fsync for stronger guarantees.
- **Replay**: consumers can rewind. Add a new service later; it can process all of last month's events.
- **Decoupling**: the log is the source of truth. Producers and consumers evolve independently.
- **Streaming**: feeds Kafka Streams, Flink, ksqlDB for real-time processing.

### Anatomy

- **Broker** — one Kafka server (process). A Kafka cluster is 3+ brokers.
- **Topic** — named log.
- **Partition** — shard of a topic. Each partition is owned by one **leader** broker; **followers** replicate.
- **Producer** — writes messages to a topic. Picks the partition (by key hash, round-robin, or custom).
- **Consumer** — reads from one or more partitions. Tracks offset.
- **Consumer group** — multiple consumers cooperating; each partition assigned to one consumer in the group.
- **Offset** — the position in a partition; advances as a consumer commits progress.
- **ZooKeeper / KRaft** — coordination plane. Modern Kafka (3.0+) uses KRaft (Raft-based, no ZK).

### Ordering guarantees

- **Within a partition**: strict order. Messages M1 then M2 are read in that order.
- **Across partitions**: no order. M1 in partition 0 and M2 in partition 1 may be consumed in any order.

If you need ordering for a set of related messages (all events for one user), **key them by user_id** so they hash to the same partition.

### Delivery semantics

Three options, by config:

- **At-most-once**: producer doesn't retry; consumer commits before processing. Fast; messages may be lost.
- **At-least-once**: producer retries; consumer commits after processing. No loss; duplicates possible. **The default and the common case.**
- **Exactly-once**: idempotent producer + transactional commit (Kafka transactions). Slower; complex; usable for many critical streams.

Most systems pick **at-least-once and design the consumer to be idempotent** (de-dupe by a message ID, use idempotent DB upserts). This is the system-design answer.

### Replication

Each partition has a leader and N followers. **In-sync replicas (ISR)** are followers caught up to the leader. The `acks` setting controls write durability:

- `acks=0`: fire and forget. Fastest; data-loss possible.
- `acks=1`: leader confirms write. Some data loss if leader dies.
- `acks=all`: every in-sync replica confirms. No data loss as long as ≥1 ISR survives.

Default for critical streams: `acks=all` + `min.insync.replicas=2`.

### Consumer groups & rebalancing

When consumers join or leave a group, partitions are reassigned. During rebalance, consumption pauses. Tune `session.timeout.ms` to balance failure detection vs spurious rebalances.

## When *not* Kafka

Kafka is overkill if you only need:

- **Simple task queue** (background jobs, email sending) → RabbitMQ, SQS, Sidekiq, Celery.
- **Few KB/s of small messages** → SQS, Redis Streams.
- **Cron-like scheduled tasks** → cron, Airflow, Temporal.
- **Database-coupled events** → outbox pattern + Postgres LISTEN/NOTIFY for small scale.

| Need | Default tool |
|---|---|
| High-throughput event streaming | Kafka |
| Managed Kafka | Confluent Cloud, AWS MSK, Aiven |
| Cloud-managed pub/sub | Google Pub/Sub, AWS SNS+SQS |
| Work queue, durable | RabbitMQ, AWS SQS |
| Work queue, simple, in-process | Redis Streams, Sidekiq (Ruby), Celery (Python) |
| Streaming with tight Kafka compat | Redpanda (single-binary), Pulsar |
| Lightweight, embedded | NATS JetStream |

## Dead-letter queues

When a message can't be processed (parse error, downstream unavailable, idempotency violation), don't keep retrying it forever. Push it to a **dead-letter queue (DLQ)**:

```
[Queue] ─► [Consumer] ─attempt 1 failed
                     ─attempt 2 failed
                     ─attempt N failed (max retries reached)
                     ─► [DLQ] for human inspection
```

A DLQ:
- Prevents poison messages from blocking the main queue.
- Gives operators visibility into systemic failures.
- Lets you replay messages after the bug is fixed.

**Always have a DLQ**. Even a `dead_letter` Postgres table is enough.

## Outbox pattern

Atomically writing to DB **and** publishing to Kafka is hard. Use the **transactional outbox**:

```
[Service] writes:
  - the business row
  - a row into the outbox table
  (one DB transaction; atomic)

[Outbox poller / CDC] reads new outbox rows and publishes to Kafka.
```

This guarantees that if the DB transaction commits, the event eventually reaches Kafka — and if the transaction rolls back, no event escapes. See the [Backend tome's 4.3 Integration Patterns](../../Backend/04_Microservices/03-integration-patterns.md) for more depth.

Most modern stacks use **change-data-capture (CDC)** — Debezium reads the Postgres WAL and publishes inserts/updates as Kafka events — turning your database itself into the outbox.

## Backpressure and consumer lag

If consumers can't keep up:

- **Kafka**: lag grows; messages remain in the log. No memory pressure on the broker; you can throw more consumers at it.
- **RabbitMQ**: queue fills; eventually OOMs the broker. Tune `x-max-length`, set up DLQ for overflow.
- **SQS**: SQS handles backpressure transparently; messages stay queued.

**Monitor consumer lag** as your most important streaming metric. Lag rising = something is broken.

## Fan-out patterns

When one event needs to reach many consumers:

- **Kafka consumer groups**: each group reads independently. Add new groups as you add services.
- **SNS → multiple SQS queues**: SNS fans out; each subscriber has its own queue.
- **Pub-sub with subscriptions**: GCP Pub/Sub creates a subscription per consumer.

For the Twitter case study, the same "user tweeted" event drives: news-feed pre-generation, search indexing, analytics, notification, anti-spam. Five consumer groups, one Kafka topic.

## Message size

- **Kafka**: comfortable up to ~1 MB per message; larger via separate blob storage + reference.
- **RabbitMQ**: up to 128 MB but slows down significantly past 64 KB.
- **SQS**: 256 KB max per message; use S3 for larger.

**Never put binary blobs in messages.** Put the blob in object storage (S3); put the *URL* in the message.

## Common pitfalls

- **No DLQ.** Poison messages block the queue indefinitely.
- **At-least-once consumers that aren't idempotent.** Duplicate emails, double-charges.
- **Hot partitions.** Keyed by something low-cardinality; one partition does all the work.
- **Cross-partition ordering assumed.** Reading "all" events of a user from a topic returns them in *some* order if user_id is the partition key, but events on different keys interleave.
- **Forgotten retention.** Kafka with 7-day retention loses data if you don't process it; long-term storage needs separate strategy.
- **Single consumer thread.** Maxes one partition at a time; add concurrency.
- **Logs spammed with consumer rebalances.** `session.timeout.ms` tuned wrong; consumers churn.
- **No monitoring of lag.** You think it's working until you find the queue 6 days behind.

## A canonical pattern: sync request, async processing

```
1. Client POSTs request.
2. API server validates, writes event to Kafka.
3. API server returns 202 Accepted + a job ID.
4. Background workers process the event.
5. Client polls or waits for a webhook on the job ID.
```

This pattern keeps user-facing latency low and offloads expensive work. Use for: image processing, ML inference, email sending, report generation, anything > 500 ms.

## Summary

| Question | Default |
|---|---|
| Event streaming? | Kafka |
| Work queue? | SQS / RabbitMQ |
| Cloud managed? | AWS MSK, GCP Pub/Sub, Confluent Cloud |
| Delivery? | At-least-once + idempotent consumers |
| Ordering? | Per-partition; key by entity ID |
| Durability? | acks=all, min.insync.replicas≥2 |
| DLQ? | Always |
| Outbox? | Use it when atomic DB+event publish matters |
| Monitor? | Consumer lag, DLQ size |

Queues turn a synchronous brittle system into an asynchronous resilient one. The 2026 default is Kafka for event streams + SQS for work queues + transactional outbox / CDC for DB-event integration. Get the delivery semantics and idempotency right and the rest is configuration.

Next: SQL vs NoSQL — the database choice that anchors every system.
