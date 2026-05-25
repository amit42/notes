# 4.7 — Application Integration: SQS, SNS, EventBridge, Kinesis

> Microservices need a way to talk asynchronously. AWS offers a family of services for this — **SQS** (queue), **SNS** (topic), **EventBridge** (event bus), **Kinesis** (stream), **Step Functions** (workflow). Each fits a specific pattern; picking the right one is half the architectural battle.

## The decision matrix

| Service | Pattern | Use when |
|---|---|---|
| **SQS** | Point-to-point queue | Decouple producer from consumer; durable, unordered (or FIFO) work. |
| **SNS** | Pub/sub topic | One event → many subscribers. |
| **EventBridge** | Event bus + routing | Many sources → routed by content to many targets. |
| **Kinesis Data Streams** | Ordered, replayable stream | High-throughput, time-ordered records; multiple consumers; replay. |
| **Step Functions** | Workflow / state machine | Orchestrate multiple Lambdas / services with branches, retries, parallel. |
| **MQ** | Managed ActiveMQ / RabbitMQ | Legacy lift-and-shift with JMS / AMQP / STOMP. |

Cross-link: `../Backend/03_Architecture_Scalability/06-message-queues.md` covers the general queue concepts; this chapter focuses on the AWS-specific picks.

## SQS — Simple Queue Service

A managed point-to-point queue.

```
   Producer ──▶ [SQS queue] ──▶ Consumer (1 of N)
                              ──▶ (each message goes to one)
```

Two flavors:

| | Standard | FIFO |
|---|---|---|
| Ordering | Best-effort, can be out-of-order | Strict ordering within message group |
| Delivery | At-least-once (occasional dupes) | Exactly-once |
| Throughput | Unlimited (effectively) | 3,000 msg/s (with batching) or 300 msg/s (without) |
| Use | Most cases | Order-sensitive / dedup-critical |

### Mental model

- Messages are immutable JSON (or strings up to 256 KB).
- Producer `SendMessage`; consumer `ReceiveMessage` + `DeleteMessage`.
- Once received, a message is "in-flight" (invisible to other consumers) for `VisibilityTimeout`.
- If not deleted within visibility timeout, the message reappears — retry semantics.

### Visibility timeout

Critical. If processing takes 30s but visibility timeout is 10s, the message is re-delivered while the first consumer is still working — duplicate processing.

Set timeout > worst-case processing time + buffer. For long jobs, extend the timeout from within the consumer (`ChangeMessageVisibility`).

### Dead Letter Queues (DLQ)

After N failed deliveries (`maxReceiveCount`), move the message to a DLQ. Don't lose it; investigate it.

```yaml
RedrivePolicy:
  deadLetterTargetArn: arn:aws:sqs:...:my-dlq
  maxReceiveCount: 5
```

**Always set a DLQ in production.** Watch DLQ depth as an alert.

### Idempotency

At-least-once delivery means consumers see duplicates. Make handlers idempotent:

- Use the message's unique ID to dedupe.
- Use the database to enforce uniqueness.
- Make operations naturally idempotent (set, not increment).

### Cost

- $0.40 / million requests after free tier.
- Cheap. A million messages/day = $12/month.

## SNS — Simple Notification Service

A managed pub/sub topic.

```
   Producer ──▶ [SNS topic] ──▶ Subscriber 1 (SQS queue)
                              ──▶ Subscriber 2 (Lambda function)
                              ──▶ Subscriber 3 (HTTP endpoint)
                              ──▶ Subscriber 4 (Email)
                              ──▶ Subscriber 5 (SMS)
                              ──▶ ...
```

One message → many subscribers, each gets a copy.

Supported subscription types:

- SQS queues (most common).
- Lambda functions.
- HTTP/HTTPS endpoints (with retries).
- Email / SMS / mobile push.
- Firehose / Kinesis Data Streams.

### SNS + SQS = pub/sub with durability

Common pattern:

```
   Producer ──▶ SNS topic ──▶ SQS queue (order processor)
                          ──▶ SQS queue (audit log)
                          ──▶ SQS queue (notification sender)
```

Each subscriber gets its own queue — independent consumption, independent retry, independent DLQ.

### Message filtering

SNS supports attribute-based filtering — subscribers only receive matching messages.

```yaml
FilterPolicy:
  event_type: ["order.created"]
  region: ["us-east", "eu-west"]
```

### FIFO topics

SNS now supports FIFO topics paired with FIFO SQS queues for ordered fan-out.

### Cost

- $0.50 / million publishes.
- Plus the cost of subscriber delivery (SQS, Lambda invocations, etc).

## EventBridge — managed event bus

The modern evolution of SNS, with content-based routing and SaaS integrations.

```
   Many sources ──▶ EventBridge bus ──▶ Rule 1 (filter) ──▶ Target 1
                                    ──▶ Rule 2 (filter) ──▶ Target 2
                                    ──▶ ...
```

Sources:

- AWS services (S3 events, EC2 state changes, RDS, ...).
- Your apps (custom events).
- SaaS partners (Stripe, Datadog, Zendesk, ...).

Targets:

- Lambda, ECS task, Step Functions, SQS, SNS, Kinesis, API destination (HTTP), and more.

### Event pattern matching

```json
{
  "source": ["myapp.orders"],
  "detail-type": ["OrderCreated"],
  "detail": {
    "amount": [{ "numeric": [">", 100] }],
    "region": ["us-east", "eu-west"]
  }
}
```

Sophisticated matching at the bus, not at the consumer.

### Schema registry

EventBridge has a schema registry — auto-discover event shapes; generate code bindings.

### When EventBridge over SNS

- Multiple sources / event types in one place.
- Need content-based routing.
- SaaS integrations.
- Mixed AWS and custom events.

When SNS is enough:

- One event type, simple fan-out, mature setup.

### Cost

- $1 / million custom events. Higher than SNS but with more features.

## Kinesis — streaming

For high-throughput, ordered, replayable streams of records.

### Kinesis variants

- **Kinesis Data Streams (KDS)** — the foundational streaming service. You manage shards or use on-demand. Multiple consumers; rewind; replay.
- **Kinesis Data Firehose** — managed delivery to S3, Redshift, OpenSearch, etc. No coding.
- **Kinesis Data Analytics** — Apache Flink-based stream processing.
- **MSK (Managed Kafka)** — managed Apache Kafka. Use when you specifically want Kafka.

### Streams vs queues

| | SQS | Kinesis |
|---|---|---|
| Ordering | FIFO mode only | Per-shard ordered |
| Replay | No (deleted after consumption) | Yes (24h - 365d retention) |
| Consumers | One per message | Many can read same data |
| Throughput | High | Very high |
| Use | Decouple work | Event streaming, analytics |

For order processing pipelines, choose SQS. For audit trails, real-time analytics, event sourcing, choose Kinesis (or Kafka).

### Shards

Kinesis Data Streams partitions data into shards. Each shard supports 1 MB/s in, 2 MB/s out, 1000 records/s in. Scale by adding shards.

On-demand mode (newer) eliminates shard management — scales automatically.

### Cost

- Provisioned: ~$0.015/shard-hour.
- On-demand: pay per byte ingested + retrieved.

## Step Functions — workflow orchestration

For coordinating multiple services / Lambdas with logic.

```
   ┌─────────┐   success  ┌─────────────┐
   │ Charge  │ ─────────▶ │ Send Email  │
   │ Card    │            └─────────────┘
   └────┬────┘
        │ failure
        ▼
   ┌─────────────┐
   │ Refund      │
   └─────────────┘
```

State machine defined in Amazon States Language (JSON). States are tasks (Lambda invocation, ECS run, etc), choices (branches), parallel (concurrent), Wait, Map (iterate over list), Catch (error handling).

### Standard vs Express

- **Standard Workflows:** durable, 1-year max, ~25k state transitions per pricing tier, $0.025/1k transitions.
- **Express Workflows:** in-memory, 5-min max, much higher throughput, much cheaper.

Express for synchronous request flows; Standard for long-running orchestration.

### When Step Functions is right

- Multi-step business processes (payments, signups, ETL).
- Sagas across services (success/compensation).
- Error handling with retries / branches.
- Replaces a hand-written orchestrator.

### When it's wrong

- Simple single-event triggers (use Lambda directly).
- High-frequency / low-latency (use a workflow engine like Temporal).
- Vendor lock-in concern.

## Picking the right service — decision tree

```
   Decouple producer from consumer; durable work queue
      └─▶ SQS

   One event → many subscribers
      └─▶ SNS (or EventBridge)

   Many sources, routing logic, SaaS integration
      └─▶ EventBridge

   High-throughput, ordered, replayable stream
      └─▶ Kinesis Data Streams (or MSK if Kafka)

   Stream to S3 / Redshift / OpenSearch
      └─▶ Kinesis Data Firehose

   Multi-step workflow with branches/retries
      └─▶ Step Functions

   Legacy app needing JMS/AMQP/STOMP
      └─▶ Amazon MQ
```

## A realistic event-driven architecture

```
                          ┌──────────────┐
                          │   Web App    │
                          └──────┬───────┘
                                 │ POST /order
                                 ▼
                          ┌──────────────┐
                          │  ALB / API GW│
                          └──────┬───────┘
                                 │
                                 ▼
                          ┌──────────────┐
                          │ Order Lambda │
                          └──────┬───────┘
                                 │
                          ┌──────▼──────────┐
                          │  EventBridge    │  publishes "OrderCreated"
                          └──┬───┬───┬──────┘
                             │   │   │
              ┌──────────────┘   │   └────────────┐
              ▼                  ▼                ▼
        ┌─────────┐         ┌─────────┐      ┌──────────┐
        │ Email   │         │ Inventory│     │ Analytics│
        │ Lambda  │         │ SQS      │     │ Kinesis  │
        └─────────┘         └────┬─────┘     └────┬─────┘
                                 ▼                 ▼
                          ┌──────────┐      ┌──────────┐
                          │ Worker   │      │ Firehose │
                          │ ECS task │      │ → S3     │
                          └──────────┘      └──────────┘
```

Each service handles one concern. EventBridge routes; SQS provides durable decoupling for slower consumers; Kinesis provides the analytics stream; S3 stores the historical record.

## Common pitfalls

- **SQS without DLQ.** Bad messages loop forever (or get dropped).
- **Visibility timeout < processing time.** Duplicate processing.
- **Not making consumers idempotent.** At-least-once means duplicates.
- **SNS direct to many Lambdas.** Each Lambda failure handled separately; no central DLQ. Use SNS → SQS → Lambda for durability.
- **Kinesis when SQS suffices.** Cheaper and simpler.
- **EventBridge with no schema discipline.** Schema drift breaks consumers.
- **Step Functions for simple flows.** Overkill; use one Lambda.

## Summary

| Service | Pattern | Sweet spot |
|---|---|---|
| **SQS** | Queue | Decouple work, retry, DLQ. |
| **SNS** | Pub/sub topic | One → many, simple. |
| **EventBridge** | Event bus + routing | Modern default for event-driven. |
| **Kinesis** | Stream | High-throughput, ordered, replayable. |
| **Firehose** | Stream → destination | S3 / Redshift delivery, no code. |
| **Step Functions** | Workflow | Multi-step orchestration with branches. |
| **MQ** | JMS/AMQP | Legacy migration. |

Default modern stack: **EventBridge for events; SQS for work queues; Step Functions for workflows; Kinesis for high-throughput streams.**

Next: [4.8 The Good Parts — Opinionated AWS Defaults](./08-good-parts.md).
