# 3.7 — Data Ingestion and Pipelines

> **Data ingestion** is the process of moving data from many sources into a centralized system for processing. **Data pipelines** transform and route that data. Two dominant patterns: **batch** (process in chunks on a schedule) and **streaming** (process continuously as events arrive).

## Why this matters

Modern apps generate a flood of data:
- User events (clicks, page views, signups)
- Application logs
- Database changes
- IoT sensor readings
- Third-party API data

You want this data in a **central place** where it can be queried, analyzed, fed to ML models, used to detect anomalies, dashboards, etc. Ingestion + pipelines is how it gets there.

## Sources, sinks, transformations

```
                                Sinks
   Sources          Pipeline   ┌─────┐
   ┌────┐          ┌────────┐  │ Data │
   │ App│──events──▶│ Ingest │─▶│Lake │
   ├────┤          │   +    │  ├─────┤
   │ DB │──CDC────▶│Transform│─▶│ DW  │
   ├────┤          │   +    │  ├─────┤
   │ API│──poll───▶│  Route │─▶│Search│
   └────┘          └────────┘  └─────┘
```

- **Sources**: where data originates.
- **Pipeline**: where data is ingested, transformed, routed.
- **Sinks**: where the data ends up — data lake, data warehouse, search index, real-time dashboard, ML model store.

## Batch vs streaming

The fundamental choice.

### Batch processing

Data is collected, then processed in chunks at scheduled intervals.

```
   Every hour:
     1. Collect all events from the past hour
     2. Process them as one batch
     3. Write results to data warehouse
     4. Wait for next hour
```

Tools: **Apache Hadoop (MapReduce)**, **Apache Spark** (batch mode), **dbt**, scheduled SQL queries, AWS Glue.

✓ Simpler to reason about — bounded input.
✓ Higher throughput per CPU (no per-event overhead).
✓ Lower operational complexity.
✗ High latency — hours/days from event to result.
✗ Schema changes need to handle "what about in-flight batches?"

### Streaming processing

Data is processed continuously, **as it arrives**, one event at a time (or in micro-batches of a few ms / records).

```
   Always:
     receive event → process → update sink → next event
```

Tools: **Apache Kafka** (transport) + **Apache Flink** / **Kafka Streams** / **Apache Spark Streaming** / **Apache Beam** (processing).

✓ Low latency — seconds from event to result.
✓ Continuously up-to-date dashboards, fraud detection, etc.
✗ More complex — must handle out-of-order events, late arrivals, exactly-once.
✗ More operational overhead.
✗ Lower throughput per CPU.

### Pick by latency requirement

| Latency need | Pattern |
|---|---|
| < 1 second | Streaming |
| Seconds to minutes | Streaming or micro-batch |
| 5 min – hours | Batch (frequent) |
| Daily / weekly | Batch (infrequent) |

For many apps, **batch is the right answer**. Don't reach for streaming just because it sounds modern.

## Three different processing patterns

Three named patterns describe overall data system design:

### Lambda architecture

Both batch and streaming run **in parallel**:

```
         ┌── Batch layer (Spark) ── Historical, accurate ──┐
Source ──┤                                                 ├──▶ Combined view
         └── Speed layer (Flink) ── Recent, approximate ───┘
```

Batch is slow but accurate. Streaming is fast but approximate. You combine them.

Pros: handles "give me the precise total for last year **and** what's happened in the last 5 minutes."
Cons: maintains two pipelines doing similar work. Operational burden.

### Kappa architecture

Replace batch entirely with a streaming pipeline. The stream is the source of truth.

```
                                    ┌── Recent (last hour)
Event log (Kafka) ── Streaming ─────┤
                                    └── Historical (replay from start)
```

If you need to recompute history, **replay the event log** through the same streaming code.

Pros: one pipeline. Single source of truth.
Cons: requires durable event log (Kafka). Reprocessing can be slow.

### Modern data warehouse / ELT

Load raw data into a warehouse first; transform inside the warehouse.

```
   Sources ── Loaders ── Warehouse (Snowflake / BigQuery / Redshift)
                              ↓
                          SQL transformations (dbt)
                              ↓
                          BI dashboards, ML training
```

Pros: simple. The warehouse does the heavy lifting. SQL is approachable.
Cons: still mostly batch. Latency from load to insight is hours.

For analytical / BI workloads, this is now the default in most companies. **Streaming is reserved for things that genuinely can't wait** (fraud detection, real-time recommendations, monitoring).

## Data ingestion patterns

How does data move from source to pipeline?

### Push vs pull

| | Push | Pull |
|---|---|---|
| Who initiates | Source pushes to pipeline | Pipeline pulls from source |
| Examples | Webhooks, event SDK calls | Periodic API polling, CDC reading DB logs |
| Latency | Low (immediate) | Higher (polling interval) |
| Backpressure | Hard (source doesn't slow down) | Easy (pipeline controls rate) |

### Common ingest mechanisms

**Direct event ingest** — app emits events to a queue / log.
```python
# In application code
kafka_producer.send("user_events", {"event": "signup", "user_id": 42})
```

**Webhooks** — third party POSTs to your endpoint when something happens.
```
Stripe → POST /webhooks/stripe → ingest → queue
```

**Polling** — periodically ask a source for new data.
```python
while True:
    new_records = source_api.get_changes_since(last_checkpoint)
    process(new_records)
    last_checkpoint = max(r.timestamp for r in new_records)
    sleep(60)
```

**Change Data Capture (CDC)** — tail the source DB's transaction log; emit each change as an event.
```
MySQL binlog or PG WAL → Debezium → Kafka → consumers
```

CDC is increasingly popular because you get all DB changes without polling, with low latency, transparently to the app.

**File-based** — drop files (CSV, JSON, Parquet) into S3; pipeline picks them up.
```
S3 bucket → triggers Lambda / Glue → process → load to warehouse
```

Common for partner integrations.

## Data pipelines — the moving parts

A pipeline has at least three stages:

```
┌─────────┐    ┌─────────────┐    ┌─────────┐
│ Extract │ ──▶│ Transform   │ ──▶│  Load   │
└─────────┘    └─────────────┘    └─────────┘
        (or: ETL — extract, transform, load)
```

Modern variant: **ELT** — load first, transform later. Cheaper compute makes loading raw data fine; transformation happens in the warehouse where queries are fast.

### Extract

Get data from sources. Concerns:
- Don't overload source systems (rate limiting).
- Handle source failures gracefully (retry, backoff).
- Track what's been extracted (checkpoints).
- Handle schema changes.

### Transform

Apply cleaning, enrichment, validation:
- Parse / restructure (JSON → tabular).
- Drop / fix bad records (or send to DLQ).
- Enrich with related data (join lookup tables).
- Aggregate (sum events per hour).
- Filter (drop test events).

### Load

Write to sink. Concerns:
- Idempotency (don't insert duplicates on retry).
- Atomic batch loads (all-or-nothing).
- Schema evolution in the sink.

## The data lake / warehouse / lakehouse evolution

Where ingested data goes:

### Data warehouse (traditional)

Structured tables, optimized for SQL analytics. Schema-on-write.

Examples: Snowflake, BigQuery, Redshift, Synapse.

Use for: BI dashboards, SQL analytics, business reports.

### Data lake

Raw files in object storage (S3, GCS). Schema-on-read.

Examples: S3, GCS, Azure Data Lake.

Use for: anywhere — ML training, archival, exploration.

### Data lakehouse (newer hybrid)

Files in object storage + a table format (Delta, Iceberg, Hudi) that gives them ACID transactions, schema enforcement, time travel.

Examples: Databricks Lakehouse, Snowflake Iceberg tables.

Use for: trying to have both lake flexibility and warehouse rigor in one place. Increasingly the default for new data platforms.

## Practical concerns

### Schema evolution

Source schemas change. Apps add fields. Apps remove fields. Your pipeline must:
- Not crash on new fields.
- Not break consumers when fields disappear.
- Tracked schema versions (Avro / Protobuf / Schema Registry help).

### Late-arriving data

In streaming, events can arrive minutes or hours late. Pipelines must handle:
- **Out-of-order events** (event with timestamp older than what's been processed).
- **Watermarks** — "we believe everything older than time T has now arrived."
- **Re-processing windows** — adjust earlier aggregates if late data changes them.

### Backfilling

You realize the pipeline had a bug last week. You need to reprocess that week's data. The pipeline must:
- Support replay (read from event log starting at a past offset).
- Idempotently re-write to sinks (don't double-count).

### Cost management

Storing data in a warehouse is cheap; querying it is expensive. Watch:
- Bytes scanned per query (BigQuery, Snowflake).
- Compute warehouse uptime (Snowflake).
- S3 storage and egress costs.

## A practical recommendation

For a startup-to-mid-size product:

1. **Send events from the app to Kafka or SQS** (or a managed service like Segment if you don't want to operate Kafka).

2. **Use CDC** (Debezium or similar) to capture DB changes into Kafka. Now you have a unified event stream.

3. **Load events to a data warehouse** (BigQuery / Snowflake) via a tool like Fivetran or a simple consumer.

4. **Transform inside the warehouse** with **dbt**.

5. **Connect BI tools** (Mode, Looker, Metabase, Hex) to the warehouse.

6. **Add streaming pipelines only for use cases that genuinely need low latency** (fraud, real-time recs).

This stack handles a startup → mid-size company's analytics needs with minimal operational pain.

Next: event-driven architecture — when events become the spine of your system.
