# 4.4 — Kafka and Event-Based Communication

> **Apache Kafka** is the dominant platform for event-driven microservices communication. It's a **durable, replayable, horizontally scalable distributed log** that combines the strengths of a message queue and a database. Most large microservices architectures use Kafka (or a similar log: Pulsar, Kinesis) as the event bus.

## Why Kafka, not a regular queue

Traditional queues (RabbitMQ, SQS) deliver messages and then forget them. Once consumed, the message is gone. This works for work-queue patterns but limits:

- Can't replay history.
- Can't add new consumers retroactively.
- No audit trail.

Kafka is a **log**, not a queue. Messages stay around (configurable retention — hours to forever). Multiple consumers can read independently. New consumers can replay history.

## Core concepts

| Concept | Meaning |
|---|---|
| **Topic** | A named log (think "topic = table") |
| **Partition** | A subdivision of a topic. Each is an ordered, immutable sequence. |
| **Producer** | Writes records to topics |
| **Consumer** | Reads records from topics |
| **Consumer group** | Group of consumers cooperatively reading a topic |
| **Broker** | A Kafka server (you run a cluster of 3+) |
| **Offset** | A consumer's position in a partition |
| **Replication** | Each partition replicated across brokers for HA |

## Topics and partitions

A topic is split into N partitions. Each partition is an ordered log.

```
Topic "orders":
  Partition 0:  [m1][m2][m3][m4][m5]...
  Partition 1:  [m1][m2][m3][m4][m5]...
  Partition 2:  [m1][m2][m3][m4][m5]...
```

Producers send each message to *one* partition. The partition is chosen by:
- **Key hashing** (default): messages with the same key always go to the same partition.
- **Round-robin**: if no key, spread evenly.
- **Custom partitioner**: caller-defined logic.

Ordering is **guaranteed within a partition**, not across partitions.

## Producers — writing events

A producer sends records to a topic. Each record has:
- **Key** (optional) — used for partitioning and log compaction.
- **Value** — the event payload (JSON, Avro, Protobuf).
- **Headers** (optional) — metadata.

```java
// Java-ish pseudocode
producer.send(new ProducerRecord<>("orders", orderId, orderJson));
```

Throughput tuning:
- **Batching**: many records sent in one network call.
- **Compression**: snappy / lz4 / zstd.
- **Acks** setting controls durability:
  - `acks=0`: don't wait, fire and forget. Fastest, can lose data.
  - `acks=1`: wait for leader to write. Reasonable.
  - `acks=all`: wait for all in-sync replicas. Safest, slowest.

For most production: `acks=all` with `enable.idempotence=true` for exactly-once write semantics.

## Consumers — reading events

A consumer subscribes to topics and reads messages.

```java
// Java-ish pseudocode
consumer.subscribe(List.of("orders"));
while (true) {
  ConsumerRecords records = consumer.poll(Duration.ofMillis(100));
  for (record : records) {
    processOrder(record.value());
  }
  consumer.commitSync();   // advances offset
}
```

The consumer **commits offsets** to record how far it's read. If it crashes and restarts, it resumes from the last committed offset.

## Consumer groups — scaling consumption

Multiple consumers in the **same group** split partitions among themselves.

```
Topic "orders" — 6 partitions

Consumer group "billing":
  Consumer 1 → partitions 0, 1
  Consumer 2 → partitions 2, 3
  Consumer 3 → partitions 4, 5
```

Each partition is consumed by **exactly one consumer per group**. Add more consumers (up to the number of partitions) to scale processing.

Different consumer groups read independently. The "billing" group and the "analytics" group both get every message, in parallel:

```
Topic "orders":
  → Consumer group "billing"     (each msg → one billing consumer)
  → Consumer group "analytics"   (each msg → one analytics consumer)
  → Consumer group "fraud"       (each msg → one fraud consumer)
```

This is how Kafka does both **work distribution** (within a group) and **fan-out** (across groups) at once.

## Replication and reliability

Each partition has:
- One **leader** broker (handles all reads/writes).
- Multiple **followers** that replicate from the leader.

A producer writes to the leader; the leader replicates to followers. With `acks=all`, the write is acknowledged only after all in-sync replicas have it.

If the leader dies, a follower with the latest data is elected as new leader. Transparent to producers and consumers.

Typical setup: **replication factor of 3** (each partition exists on 3 brokers).

## Retention

Kafka keeps messages for a configurable period:

- **Time-based**: `retention.ms = 604800000` (7 days).
- **Size-based**: `retention.bytes = 100GB`.
- **Forever**: log compaction (see below).

After retention expires, old segments are deleted from disk.

## Log compaction

For topics where you only care about the **latest value per key** (e.g., user profiles): enable **log compaction**.

Kafka retains the most recent value per key indefinitely; older values for the same key are eventually purged.

```
Before compaction:
  user_42 → {"name": "Alice"}
  user_99 → {"name": "Bob"}
  user_42 → {"name": "Alice Smith"}  (updated)
  user_42 → {"name": "Alice S"}      (updated again)

After compaction (eventually):
  user_99 → {"name": "Bob"}
  user_42 → {"name": "Alice S"}
```

This makes the topic effectively a key-value store with an event-log API.

## Schemas and the Schema Registry

Without schema control, producers can break consumers. Solution: a **schema registry** (Confluent Schema Registry, AWS Glue Schema Registry).

- Producers register schemas; messages reference them by ID.
- Consumers fetch schemas and decode.
- Schema evolution is enforced (e.g., new optional fields OK; removing required fields rejected).

Common schema formats:
- **Avro** — compact binary, schema-evolving, widely supported.
- **Protobuf** — Google's serialization; popular with gRPC.
- **JSON Schema** — human-readable but verbose.

For internal microservices: **Avro + Schema Registry** is the production-grade pattern. JSON is fine for prototypes.

## Common Kafka patterns in microservices

### Domain events

Each service publishes events on its bounded context's state changes:

```
order-service → "orders" topic:
  OrderPlaced { id, user_id, total, items, ... }
  OrderCancelled { id, reason, ... }
  OrderShipped { id, tracking, ... }
```

Other services subscribe to `orders` topic and react.

### CDC (Change Data Capture)

Use Debezium or similar to capture every DB change as an event. Tail MySQL's binlog or Postgres's WAL → publish to Kafka.

Result: every DB change is a Kafka event. Other services can react without the source service knowing.

### Event sourcing

The Kafka log itself is the source of truth. Service state is reconstructed by replaying events from the start (or a snapshot).

Powerful but complex. Use when you genuinely need full history and replay.

### Stream processing

For real-time analytics or transformations: use Kafka Streams or Apache Flink to consume topics, transform them, and produce derived topics.

```
"orders" topic → Flink job (compute hourly revenue) → "revenue-hourly" topic
```

## Operational concerns

### Cluster sizing

For a typical mid-sized application:
- 3-5 brokers.
- 32GB+ RAM per broker (much used for OS page cache).
- SSDs for log storage.
- Sufficient disk space for retention × throughput.

### Partition count

- More partitions = more parallelism.
- But also: more open file handles, more metadata, slower failover.
- Start with 6-12 partitions per topic; scale as needed.

### Throughput

Modern Kafka: **millions of messages per second** per cluster on commodity hardware.

### Run it yourself or managed?

Self-hosted Kafka is non-trivial — Zookeeper / KRaft, broker monitoring, rebalancing, schema registry, observability. Managed offerings (Confluent Cloud, AWS MSK, Azure Event Hubs) shift most operational burden.

For most teams in 2026: **start with managed**. Move to self-hosted only if scale or cost demands it.

## When NOT to use Kafka

- **Small projects** (< 100K msg/day) — overkill. Use SQS, RabbitMQ, or even a DB-backed queue.
- **Strong cross-topic transactional semantics** — Kafka has transactions but they're complex.
- **Request/reply semantics** — Kafka isn't an RPC system. Use gRPC for that.
- **You don't have ops capacity** — Kafka rewards operational maturity.

## The summary

| Question | Answer |
|---|---|
| What is Kafka? | A distributed, durable, replayable log |
| When use Kafka over RabbitMQ/SQS? | When you need durable events, replay, or massive scale |
| Ordering guarantees? | Within a partition |
| Scaling consumption? | Add consumers to a group, up to partition count |
| Schema management? | Schema Registry + Avro/Protobuf |
| Self-host or managed? | Managed for most teams |

Kafka changed how distributed systems communicate. Master it and many event-driven patterns become natural.

Next: sagas — distributed transactions across microservices.
