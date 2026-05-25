# 5.8 — Hexagonal Lambda (Ports and Adapters)

> A naive Lambda handler that talks directly to S3, DynamoDB, and SNS is fast to write and miserable to test. **Hexagonal architecture** — also called Ports and Adapters — pushes business logic into a core that knows nothing about AWS, and confines the AWS-specific bits to thin "adapters" at the edges. The handler becomes an entry point that wires components together. The result: testable, replaceable, and easier to understand under load.

## Why this matters for Lambda specifically

A Lambda function is an unusual unit of code:

- It's **triggered by infrastructure** — API Gateway, S3 events, SQS messages, EventBridge schedules.
- It **calls infrastructure** — almost every interesting function reaches out to DynamoDB, SES, another Lambda, or a third-party API.
- It runs in an environment you can't easily reproduce locally — environment variables, IAM, the `context` object.

If your business logic lives inside the handler, you cannot exercise it without standing up real (or mocked) AWS infrastructure. Cold-start hassles, slow integration tests, brittle mocks, IAM permission gymnastics — all because the rules of the domain were tangled with the plumbing.

Hexagonal architecture, first described by Alistair Cockburn in 2005, separates the two. The **core** has no knowledge of the outside world; it exposes **ports** (interfaces) for everything it needs. **Adapters** implement those ports against real infrastructure. The Lambda handler becomes the *wiring* — it instantiates adapters, hands them to the core, and translates between the Lambda event/response and the core's domain types.

## The three parts

```
                    ┌──────────────────────────────────────┐
                    │           Lambda handler             │
                    │  (entry point: parse event,          │
                    │   build adapters, call core,         │
                    │   format response)                   │
                    └─────────────────┬────────────────────┘
                                      │ wires
                                      ▼
   ┌────────────────────┐    ┌────────────────────┐   ┌────────────────────┐
   │  Concrete Adapter  │◄───┤    Business Core   ├──►│  Concrete Adapter  │
   │   (S3, DynamoDB,   │    │   (no AWS imports) │   │  (SNS, SES, HTTP)  │
   │     HTTP, etc.)    │    │                    │   │                    │
   └────────────────────┘    │  uses Port         │   └────────────────────┘
                             │  interfaces only   │
                             └────────────────────┘
```

1. **The core (request processor).** A pure class with one entry method. Inputs are domain types. Outputs are domain types. Errors are domain exceptions. It depends only on *port interfaces* — no AWS SDK, no environment variables, no `context`.
2. **Adapters.** One per integration (one for S3, one for DynamoDB, one for SES, etc.). Each implements a port interface. Adapters carry their own configuration via constructor arguments — they don't read `process.env` themselves.
3. **The handler.** The thin entry point. It reads environment variables, instantiates adapters, builds the core, parses the Lambda event into domain types, calls the core, and formats the result for Lambda.

## Concrete example — a payment-processing Lambda

Suppose a Lambda receives a webhook from a payment provider, persists the transaction, charges a fee, and sends a receipt email. The naive version:

```javascript
// naive-handler.js — DON'T do this
const aws = require('aws-sdk');
const dynamo = new aws.DynamoDB.DocumentClient();
const ses = new aws.SES();

exports.handler = async (event) => {
  const body = JSON.parse(event.body);
  if (body.amount <= 0) return { statusCode: 400 };
  const fee = body.amount * 0.029 + 0.30;
  const txn = { id: body.id, amount: body.amount, fee, ts: Date.now() };
  await dynamo.put({ TableName: process.env.TABLE, Item: txn }).promise();
  await ses.sendEmail({ /* ... */ }).promise();
  return { statusCode: 200, body: JSON.stringify(txn) };
};
```

To test this, you mock the AWS SDK, fight `process.env`, and any change to the fee calculation requires running the whole stack. Now the hexagonal version:

```javascript
// core/payment-processor.js  — no AWS imports
class PaymentProcessor {
  constructor({ transactionRepo, mailer, clock }) {
    this.transactionRepo = transactionRepo;
    this.mailer = mailer;
    this.clock = clock;
  }

  async process(request) {
    if (!request.amount || request.amount <= 0) {
      throw new InvalidAmount(request.amount);
    }
    const fee = this._calculateFee(request.amount);
    const txn = {
      id: request.id,
      amount: request.amount,
      fee,
      ts: this.clock.now(),
    };
    await this.transactionRepo.save(txn);
    await this.mailer.sendReceipt(request.customerEmail, txn);
    return txn;
  }

  _calculateFee(amount) { return amount * 0.029 + 0.30; }
}
class InvalidAmount extends Error {}
module.exports = { PaymentProcessor, InvalidAmount };
```

```javascript
// adapters/dynamo-transaction-repo.js
const aws = require('aws-sdk');
class DynamoTransactionRepo {
  constructor({ tableName, client = new aws.DynamoDB.DocumentClient() }) {
    this.tableName = tableName;
    this.client = client;
  }
  async save(txn) {
    await this.client.put({ TableName: this.tableName, Item: txn }).promise();
  }
}
module.exports = DynamoTransactionRepo;
```

```javascript
// adapters/ses-mailer.js
const aws = require('aws-sdk');
class SesMailer {
  constructor({ sender, client = new aws.SES() }) {
    this.sender = sender;
    this.client = client;
  }
  async sendReceipt(to, txn) {
    await this.client.sendEmail({
      Source: this.sender,
      Destination: { ToAddresses: [to] },
      Message: {
        Subject: { Data: `Receipt for ${txn.id}` },
        Body: { Text: { Data: `Amount: ${txn.amount}, Fee: ${txn.fee}` } },
      },
    }).promise();
  }
}
module.exports = SesMailer;
```

```javascript
// handler.js — the wiring
const { PaymentProcessor, InvalidAmount } = require('./core/payment-processor');
const DynamoTransactionRepo = require('./adapters/dynamo-transaction-repo');
const SesMailer = require('./adapters/ses-mailer');

const processor = new PaymentProcessor({
  transactionRepo: new DynamoTransactionRepo({ tableName: process.env.TABLE }),
  mailer: new SesMailer({ sender: process.env.SENDER }),
  clock: { now: () => Date.now() },
});

exports.handler = async (event) => {
  try {
    const body = JSON.parse(event.body);
    const txn = await processor.process(body);
    return { statusCode: 200, body: JSON.stringify(txn) };
  } catch (e) {
    if (e instanceof InvalidAmount) return { statusCode: 400, body: e.message };
    throw e;
  }
};
```

Note the structure: the handler is dumb glue. The core has no imports of `aws-sdk`. Each adapter is independently swappable.

## Why this lets you test without AWS

Unit tests for `PaymentProcessor` instantiate it with **fake adapters** — plain objects implementing the port methods:

```javascript
test('processes a valid payment', async () => {
  const saved = [];
  const sent = [];
  const processor = new PaymentProcessor({
    transactionRepo: { save: async t => saved.push(t) },
    mailer:          { sendReceipt: async (to, t) => sent.push({to, t}) },
    clock:           { now: () => 1_700_000_000_000 },
  });

  const txn = await processor.process({ id: 'p1', amount: 100, customerEmail: 'a@b.c' });

  expect(txn.fee).toBeCloseTo(3.20, 2);
  expect(saved).toHaveLength(1);
  expect(sent[0].to).toBe('a@b.c');
});

test('rejects non-positive amounts', async () => {
  const processor = new PaymentProcessor({
    transactionRepo: { save: jest.fn() },
    mailer:          { sendReceipt: jest.fn() },
    clock:           { now: () => 0 },
  });
  await expect(processor.process({ amount: 0 })).rejects.toThrow(InvalidAmount);
});
```

Hundreds of these run in seconds, in any IDE, with no AWS calls, no IAM, no environment, no SAM Local. Coverage of the *business* rules is high.

Integration tests then verify the adapters against the *real* services — usually one happy-path test per adapter that creates a temporary table / sends a real email to a sink address. These are slow but few.

The handler typically gets one smoke test post-deploy: invoke it with a sample event, check the response status code.

## Test pyramid for hexagonal Lambda

```
                /\
               /  \   1-3 smoke tests against deployed Lambda
              /    \
             /------\  ~5-15 integration tests per adapter, against real AWS
            /        \
           /----------\
          /            \   ~50-500 unit tests for the core, in milliseconds
         /              \
        /----------------\
```

Inverted pyramid (lots of slow tests, few fast ones) is the symptom of a non-hexagonal codebase.

## When this is overkill

For a 20-line `S3 → resize image → S3` function with no business logic worth testing, hexagonal is overhead. Use it when:

- The function has **branching domain logic** worth covering — fees, validation, eligibility, rate limiting.
- You'll **change adapters** over time — start with DynamoDB, migrate to Aurora; start with SES, migrate to SendGrid.
- Multiple Lambdas share the same logic — extract the core into a shared module and reuse it.

For pure plumbing (S3 → SNS, DynamoDB Stream → another DynamoDB), the naive style is fine.

## Patterns that compose with hexagonal

- **Functional core, imperative shell.** Same idea, different vocabulary — pure functions in the core, side effects at the edge.
- **Domain-driven design.** Ports map naturally to *repositories* and *services* in DDD vocabulary. Adapters live in the *infrastructure layer*.
- **Dependency injection.** Constructors take dependencies; no global state. Easy to wire frameworks like InversifyJS or Awilix, though plain constructors usually suffice.
- **The 12-factor app.** Adapters consume configuration through constructor arguments, never directly from `process.env`. The handler reads env vars *once* at module-load.

## Cross-references

- **Architecture styles** — once another agent lands the chapter, see [`../../Backend/03_Architecture_Scalability/10-architecture-styles.md`](../../Backend/03_Architecture_Scalability/10-architecture-styles.md) for the broader picture of hexagonal vs layered vs onion architectures.
- **Lambda anatomy and constraints:** [§5.2 — Lambda Anatomy](./02-lambda-anatomy.md).
- **Publishing the result:** [§5.7 — Publishing and Distribution](./07-publishing-and-distribution.md).
- **LLD principles that this builds on:** [`../../Low_Level_Design/01_Principles/01-solid.md`](../../Low_Level_Design/01_Principles/01-solid.md) — the Dependency Inversion Principle is the engine of hexagonal architecture.

## Pitfalls

- **Leaky abstractions.** A `TransactionRepo.save(txn)` that returns `DynamoDB.PutItemOutput` is broken — the core now knows about DynamoDB. Return domain types or `void`.
- **Over-abstraction.** Six layers of ports for a 30-line function is line-noise. Apply judgement; the core should be where the *complexity is*.
- **Hidden globals.** Adapters reading `process.env` in their constructor make tests harder. Pass config explicitly.
- **Adapters with logic.** Adapters should be dumb translation layers. If a `MailerAdapter` decides *when* to send mail, that's business logic — move it to the core.
- **One giant port.** A `MagicPort` with twelve methods becomes a god interface. Split by responsibility.

Hexagonal Lambda is the difference between "I tested this once" and "I have 200 fast tests and I refactor without fear." For any Lambda with real domain logic, it's the right shape.

Next: [§5.9 — S3 Presigned Upload](./09-s3-presigned-upload.md).
