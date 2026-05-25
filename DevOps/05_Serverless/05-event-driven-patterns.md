# 5.5 — Event-Driven Patterns

> The real power of serverless is when Lambda is the consumer of events from other AWS services. S3 uploads, DynamoDB streams, SQS messages, EventBridge events, scheduled crons — all become triggers for code. This chapter covers the patterns that recur in production serverless systems.

## The mental shift

In a traditional app, you write request-handlers and call helpers. In serverless, you write event-handlers and emit events.

```
   Traditional:                      Event-driven:

   handle_request()                  on_order_created(event):
       result = svc_a()                   ...
       result2 = svc_b()                  emit("order.charged", ...)
       result3 = svc_c()
       return result3                on_order_charged(event):
                                          ...
                                          emit("email.queue", ...)

                                     on_email_queued(event):
                                          ...
```

The flow is a graph, not a stack. Each handler is small. Failure handling is per-edge (retries, DLQs). Throughput scales independently per stage.

## Pattern 1: S3 upload processing

```
   ┌─────────┐                   ┌──────────┐         ┌────────┐
   │ Client  │ ──signed URL──▶  │  S3      │ ──event─▶│ Lambda │
   └─────────┘                   └──────────┘         └───┬────┘
                                                          │
                                                          ▼
                                                    ┌──────────┐
                                                    │ DynamoDB │
                                                    └──────────┘
```

The pattern:

1. Client requests a signed upload URL from your API.
2. Client uploads directly to S3 (no proxying through Lambda).
3. S3 emits an `ObjectCreated` event.
4. Lambda reads the file, processes (resize, transcode, scan, index), writes metadata.

```yaml
ProcessUpload:
  Type: AWS::Serverless::Function
  Properties:
    Handler: app.process
    Events:
      S3Upload:
        Type: S3
        Properties:
          Bucket: !Ref UploadsBucket
          Events: s3:ObjectCreated:*
          Filter:
            S3Key:
              Rules:
                - Name: prefix
                  Value: uploads/
                - Name: suffix
                  Value: .jpg
```

S3 invokes Lambda asynchronously. If Lambda fails, S3 retries; eventually goes to DLQ.

### Avoid Lambda recursion

A common foot-gun:

```
   Lambda triggered by S3 upload   ──processes──▶  Writes back to same bucket
                                                       │
                                                       ▼
                                                  Triggers Lambda again
                                                  (infinite loop = bill bomb)
```

Filter by prefix/suffix to break the loop, or write outputs to a different bucket.

## Pattern 2: Queue-based work decoupling

```
   ┌───────┐  ┌──────┐  ┌────────┐
   │ Web   │ ▶│  SQS │ ▶│ Worker │
   │ API   │  └──────┘  │ Lambda │
   └───────┘             └────────┘
```

The API enqueues work and returns 202 immediately; a Lambda processes from the queue.

```yaml
WorkerFn:
  Type: AWS::Serverless::Function
  Properties:
    Handler: app.process
    Events:
      Queue:
        Type: SQS
        Properties:
          Queue: !GetAtt WorkQueue.Arn
          BatchSize: 10            # up to 10 messages per invocation
          MaximumBatchingWindowInSeconds: 5
```

Lambda receives a batch:

```python
def process(event, context):
    for record in event["Records"]:
        body = json.loads(record["body"])
        try:
            handle(body)
        except Exception:
            # Throw to make Lambda fail this record
            raise
```

### Partial batch responses

If 1 of 10 messages fails, you don't want all 10 retried. Use partial batch responses:

```python
def process(event, context):
    failed = []
    for record in event["Records"]:
        try:
            handle(json.loads(record["body"]))
        except Exception:
            failed.append({"itemIdentifier": record["messageId"]})
    return {"batchItemFailures": failed}
```

Enable in SAM:

```yaml
FunctionResponseTypes:
  - ReportBatchItemFailures
```

Only the failed messages are returned to the queue.

### Dead letter queues

```yaml
WorkQueue:
  Type: AWS::SQS::Queue
  Properties:
    RedrivePolicy:
      deadLetterTargetArn: !GetAtt DLQ.Arn
      maxReceiveCount: 5

DLQ:
  Type: AWS::SQS::Queue
  Properties:
    MessageRetentionPeriod: 1209600   # 14 days
```

Alarm on `ApproximateNumberOfMessagesVisible` for the DLQ.

## Pattern 3: Fan-out via SNS / EventBridge

```
                  ┌─▶ Lambda A
   Producer ──▶ SNS / EventBridge ──┼─▶ Lambda B
                  └─▶ Lambda C
```

Multiple consumers act on the same event.

Best practice: don't subscribe Lambda directly to SNS in production. Instead:

```
                  ┌─▶ SQS A ─▶ Lambda A
   Producer ──▶ SNS ──┼─▶ SQS B ─▶ Lambda B
                  └─▶ SQS C ─▶ Lambda C
```

Each consumer has its own queue with its own retry / DLQ. Failures in one don't affect others.

EventBridge is the modern equivalent with richer routing:

```yaml
OrderCreatedRule:
  Type: AWS::Events::Rule
  Properties:
    EventPattern:
      source: ["myapp.orders"]
      detail-type: ["OrderCreated"]
    Targets:
      - Arn: !GetAtt EmailQueue.Arn
        Id: EmailTarget
      - Arn: !GetAtt InventoryQueue.Arn
        Id: InventoryTarget
```

## Pattern 4: DynamoDB Streams

DynamoDB can emit change events to a stream; Lambda processes them.

```
   App writes to DynamoDB ──▶ DynamoDB Stream ──▶ Lambda
```

Use cases:

- **CDC** — replicate writes to OpenSearch for full-text search.
- **Aggregations** — maintain a separate aggregates table.
- **Audit log** — write every change to S3.
- **Outbox pattern** — atomic write-to-DB-plus-emit-event.

```yaml
Stream:
  Type: AWS::Serverless::Function
  Properties:
    Handler: app.process
    Events:
      DDBStream:
        Type: DynamoDB
        Properties:
          Stream: !GetAtt OrdersTable.StreamArn
          StartingPosition: LATEST
          BatchSize: 100
          MaximumBatchingWindowInSeconds: 5
```

DynamoDB Streams are ordered per partition key — within a stream, events from the same item arrive in order.

## Pattern 5: Step Functions for orchestration

For multi-step business processes, Step Functions is better than chained Lambdas.

```
   ┌─────────────┐
   │ Validate    │
   │ Lambda      │
   └─────┬───────┘
         │ ok
         ▼
   ┌─────────────┐    ┌─────────────┐
   │ Charge      │───▶│ Refund      │
   │ Lambda      │    │ Lambda      │
   └─────┬───────┘    └─────────────┘
         │ ok          (on later failure)
         ▼
   ┌─────────────┐
   │ Fulfill     │
   │ Lambda      │
   └─────────────┘
```

State machine in JSON (Amazon States Language):

```yaml
OrderStateMachine:
  Type: AWS::Serverless::StateMachine
  Properties:
    Definition:
      StartAt: Validate
      States:
        Validate:
          Type: Task
          Resource: !GetAtt ValidateFn.Arn
          Next: Charge
        Charge:
          Type: Task
          Resource: !GetAtt ChargeFn.Arn
          Catch:
            - ErrorEquals: ["States.ALL"]
              Next: NotifyFailure
          Next: Fulfill
        Fulfill:
          Type: Task
          Resource: !GetAtt FulfillFn.Arn
          End: true
        NotifyFailure:
          Type: Task
          Resource: !GetAtt NotifyFn.Arn
          End: true
```

Step Functions gives you:

- Built-in retry with backoff.
- Branches (`Choice`), parallel (`Parallel`), iteration (`Map`).
- Visible execution history (great for debugging).
- Long-running workflows (up to a year for Standard).

## Pattern 6: Scheduled (cron) workloads

EventBridge Scheduler (or older CloudWatch Events) triggers Lambdas on a schedule.

```yaml
NightlyReport:
  Type: AWS::Serverless::Function
  Properties:
    Handler: app.run_report
    Events:
      Schedule:
        Type: Schedule
        Properties:
          Schedule: cron(0 2 * * ? *)   # 2 AM UTC daily
```

Cron syntax: AWS-flavored, slightly different from Unix cron.

Use cases: nightly reports, periodic cleanups, polling external systems, certificate renewals.

## Versions and aliases

Lambda versions are immutable snapshots. Aliases point to a version.

```
   Lambda function "api"
   ├── $LATEST (mutable)
   ├── Version 1 (immutable, snapshot of $LATEST when published)
   ├── Version 2
   └── Version 3

   Alias "live" ──▶ Version 2
   Alias "next" ──▶ Version 3
```

You point production traffic at `live`. To deploy:

1. Update $LATEST, test.
2. Publish a new version.
3. Shift `live` alias to the new version.
4. (Optionally) traffic-shift gradually.

## Gradual deployments

SAM has built-in traffic shifting via CodeDeploy:

```yaml
GetOrderFn:
  Type: AWS::Serverless::Function
  Properties:
    AutoPublishAlias: live
    DeploymentPreference:
      Type: Linear10PercentEvery2Minutes    # or Canary10Percent5Minutes
      Alarms:
        - !Ref Error5xxAlarm
        - !Ref DurationP99Alarm
      Hooks:
        PreTraffic: !Ref PreTrafficValidator
        PostTraffic: !Ref PostTrafficValidator
```

Deployment process:

1. Publish new version.
2. Shift 10% of traffic; wait.
3. If alarms fire, auto-rollback.
4. Otherwise, shift the rest.

Pre/post-traffic hooks are Lambdas that gate the deployment — smoke tests.

## Idempotency

Async events are at-least-once. Make handlers idempotent:

```python
def process(event, context):
    for record in event["Records"]:
        msg_id = record["messageId"]
        
        # Already processed?
        if dedup_table.get_item(Key={"id": msg_id}):
            continue
        
        body = json.loads(record["body"])
        do_work(body)
        
        # Mark as processed
        dedup_table.put_item(Item={"id": msg_id, "ttl": now() + 86400})
```

Lambda Powertools has an `@idempotent` decorator that does this idiomatically.

## Common pitfalls

- **Lambda → Lambda chains 5 deep.** Cost adds up; debugging is hard. Use Step Functions.
- **No DLQ on async sources.** Failures vanish.
- **Re-processing not idempotent.** Duplicates cause real bugs.
- **Triggering Lambda from S3 to write S3 → infinite loop.** Filter; or write to different bucket.
- **Long event payloads.** Async payloads cap at 256 KB; pass S3 references for big data.
- **No alarm on DLQ depth.** A queue full of failures = silent outage.
- **Step Functions for trivial flows.** Single-Lambda is simpler.

## Summary

| Pattern | Use |
|---|---|
| S3 event → Lambda | File processing pipeline |
| SQS → Lambda | Async work, retry, DLQ |
| SNS / EventBridge → SQS → Lambda | Fan-out with durable per-consumer state |
| DynamoDB Stream → Lambda | CDC, search, aggregates, outbox |
| Step Functions | Multi-step workflows with branches/retries |
| Scheduled Lambda | Cron jobs |
| Versions + aliases | Gradual deployments, instant rollback |

Plus practices: partial batch responses, DLQs, idempotency, alarms.

Next: [5.6 When to Use Serverless (and When Not)](./06-when-not-to-use.md).
