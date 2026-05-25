# 5.3 — Building Lambda Apps with SAM (and Friends)

> Writing a Lambda by hand in the console is fine for one function. For a real serverless app — multiple functions, API Gateway, DynamoDB, IAM roles — you need infrastructure as code. **AWS SAM** (Serverless Application Model) is the AWS-native IaC for serverless. Alternatives: CDK, Serverless Framework, Terraform.

## What SAM is

SAM is a CloudFormation extension. A SAM template is a CloudFormation template with `Transform: AWS::Serverless-2016-10-31` and some serverless-specific resource types (`AWS::Serverless::Function`, `AWS::Serverless::Api`).

The `sam` CLI:

- Validates the template.
- Builds your function code (installs deps, packages, optionally container image).
- Packages and uploads to S3.
- Deploys the stack via CloudFormation.
- Locally emulates Lambda and API Gateway for testing.

## A minimal SAM app

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31

Globals:
  Function:
    Timeout: 10
    MemorySize: 256
    Runtime: python3.12

Resources:
  HelloFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: src/
      Handler: app.lambda_handler
      Events:
        ApiEvent:
          Type: Api
          Properties:
            Path: /hello
            Method: get
```

Project layout:

```
   my-app/
   ├── template.yaml
   └── src/
       ├── app.py
       └── requirements.txt
```

Build and deploy:

```bash
sam build
sam deploy --guided   # first time, prompts for config
sam deploy             # subsequent
```

What SAM did:

1. Created an S3 bucket for artifacts.
2. Created a CloudFormation stack.
3. Inside the stack: a Lambda function, an API Gateway (REST or HTTP API), the IAM execution role, the log group.

A working HTTP-triggered Lambda in ~15 lines of YAML.

## The Lambda programming model in SAM

```yaml
HelloFunction:
  Type: AWS::Serverless::Function
  Properties:
    CodeUri: src/                  # build folder
    Handler: app.lambda_handler    # module.function
    Runtime: python3.12
    MemorySize: 512
    Timeout: 15
    Environment:
      Variables:
        TABLE_NAME: !Ref OrdersTable
    Policies:
      - DynamoDBCrudPolicy:
          TableName: !Ref OrdersTable
    Events:
      ApiGet:
        Type: Api
        Properties:
          Path: /orders/{id}
          Method: GET
      ApiPost:
        Type: Api
        Properties:
          Path: /orders
          Method: POST
```

A few key pieces:

- **Globals** — default settings for all functions.
- **Events** — define triggers inline.
- **Policies** — SAM's policy templates (DynamoDBCrudPolicy, S3ReadPolicy, etc) generate appropriate IAM. Reduces boilerplate.

## A multi-resource SAM app

```yaml
Resources:
  OrdersApi:
    Type: AWS::Serverless::HttpApi
    Properties:
      Auth:
        DefaultAuthorizer: CognitoAuth
        Authorizers:
          CognitoAuth:
            JwtConfiguration:
              audience: [!Ref UserPoolClient]
              issuer: !Sub https://cognito-idp.${AWS::Region}.amazonaws.com/${UserPool}
            IdentitySource: $request.header.Authorization

  OrdersTable:
    Type: AWS::DynamoDB::Table
    Properties:
      BillingMode: PAY_PER_REQUEST
      AttributeDefinitions:
        - AttributeName: pk
          AttributeType: S
        - AttributeName: sk
          AttributeType: S
      KeySchema:
        - AttributeName: pk
          KeyType: HASH
        - AttributeName: sk
          KeyType: RANGE

  CreateOrderFn:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: src/create_order/
      Handler: app.handler
      Policies:
        - DynamoDBCrudPolicy:
            TableName: !Ref OrdersTable
      Environment:
        Variables:
          TABLE_NAME: !Ref OrdersTable
      Events:
        CreateOrder:
          Type: HttpApi
          Properties:
            ApiId: !Ref OrdersApi
            Path: /orders
            Method: POST

  ProcessOrderFn:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: src/process_order/
      Handler: app.handler
      Policies:
        - DynamoDBStreamReadPolicy:
            TableName: !Ref OrdersTable
            StreamName: !Select [3, !Split ["/", !GetAtt OrdersTable.StreamArn]]
      Events:
        OrderStream:
          Type: DynamoDB
          Properties:
            Stream: !GetAtt OrdersTable.StreamArn
            StartingPosition: LATEST

Outputs:
  ApiUrl:
    Value: !Sub https://${OrdersApi}.execute-api.${AWS::Region}.amazonaws.com
```

This stack has an HTTP API, a DynamoDB table with a stream, two Lambda functions, IAM policies generated automatically, and outputs. A real serverless app in ~50 lines.

## Local development

```bash
sam local start-api          # local HTTP server at :3000
sam local invoke HelloFn -e events/test.json
sam local start-lambda       # local Lambda endpoint for SDK calls
```

Useful but limited:

- DynamoDB / SQS / S3 don't run locally (use LocalStack or a separate Docker container).
- Performance characteristics differ.
- Cold starts aren't representative.

Use it for "does my code work?", not "does my system behave like production?"

## Deploying

```bash
sam deploy --stack-name my-app-prod \
           --region us-east-1 \
           --capabilities CAPABILITY_IAM \
           --s3-bucket my-deploy-bucket
```

`--guided` writes settings to `samconfig.toml` for subsequent deploys.

For prod, deploy via CI:

```yaml
# .github/workflows/deploy.yml (sketch)
- run: sam build
- run: sam deploy --no-confirm-changeset --no-fail-on-empty-changeset
```

## SAM vs the alternatives

### CDK (Cloud Development Kit)

Real programming language, type-safe, more flexible.

```typescript
// CDK in TypeScript
new lambda.Function(this, 'HelloFn', {
  runtime: lambda.Runtime.PYTHON_3_12,
  handler: 'app.lambda_handler',
  code: lambda.Code.fromAsset('src'),
});

const api = new apigateway.RestApi(this, 'Api');
const hello = api.root.addResource('hello');
hello.addMethod('GET', new apigateway.LambdaIntegration(helloFn));
```

CDK compiles to CloudFormation. Pros: type checking, abstractions, IDE help. Cons: another DSL to learn.

**For new serverless apps in 2026, CDK is often the better default.** SAM is the most "AWS-canonical."

### Serverless Framework

Third-party, multi-cloud, mature.

```yaml
service: my-app
provider:
  name: aws
  runtime: python3.12

functions:
  hello:
    handler: app.lambda_handler
    events:
      - http:
          path: /hello
          method: GET
```

Simpler than CDK; less AWS-native than SAM. Plugin ecosystem is huge. Use if you want multi-cloud or the ecosystem.

### Terraform

For mixed serverless + traditional infrastructure, Terraform is mature.

```hcl
resource "aws_lambda_function" "hello" {
  function_name = "hello"
  runtime       = "python3.12"
  handler       = "app.lambda_handler"
  filename      = "build/hello.zip"
  source_code_hash = filebase64sha256("build/hello.zip")
  role          = aws_iam_role.lambda_role.arn
}
```

Terraform doesn't have first-class Lambda packaging (you build the zip yourself or use a module). Pros: multi-cloud, huge community. Cons: more verbose for pure serverless.

### Pulumi

Like CDK but multi-cloud, multi-language. Niche but solid.

## Picking a tool

| If... | Use... |
|---|---|
| Pure-AWS, Python/Node/Go shop | **SAM** or **CDK** |
| TypeScript-heavy team | **CDK** |
| Multi-cloud needed | **Serverless Framework** or **Pulumi** |
| Already on Terraform | **Terraform** with Lambda module |
| Want fastest local dev iteration | **SAM** (best local emulation) |

For most teams: CDK for new builds; SAM if you want the most-AWS-native experience.

## Deployment strategies (preview)

SAM and CDK both support advanced deploy patterns:

- **Aliases** — point production traffic at a specific version.
- **Gradual deployments** — shift traffic 10% at a time from old to new.
- **Canary** — small % to new version; promote or rollback.
- **CodeDeploy integration** — hooks before/after deployment.

```yaml
HelloFunction:
  Type: AWS::Serverless::Function
  Properties:
    AutoPublishAlias: live
    DeploymentPreference:
      Type: Linear10PercentEvery1Minute
      Alarms:
        - !Ref ErrorAlarm
      Hooks:
        PreTraffic: !Ref PreTrafficHookFn
        PostTraffic: !Ref PostTrafficHookFn
```

This shifts 10% of traffic every minute; auto-rollback if `ErrorAlarm` fires.

Cross-link: chapter 5.5 covers this in event-driven patterns.

## Project layout

A medium-sized SAM project:

```
   my-app/
   ├── template.yaml
   ├── samconfig.toml
   ├── functions/
   │   ├── create_order/
   │   │   ├── app.py
   │   │   └── requirements.txt
   │   ├── process_order/
   │   │   └── ...
   │   └── shared/
   │       └── (shared lib)
   ├── statemachines/
   │   └── order-workflow.asl.json
   ├── events/                   # test events
   │   └── ...
   ├── tests/
   │   └── ...
   ├── README.md
   └── .github/workflows/
       └── deploy.yml
```

For larger apps, split into multiple SAM stacks (each in its own template) or move to CDK with multiple Stack classes.

## Common pitfalls

- **One mega-template.** When it has 100 resources, things get slow. Split into stacks.
- **Hand-edited resources in the console.** Drift. Use IaC strictly.
- **Implicit API Gateway from inline Events.** SAM creates one per function unless you share `Api:` or `HttpApi:`.
- **Forgetting to set timeouts.** Default 3s; many handlers will time out.
- **No log retention.** CloudWatch Logs default to "never expire" — set retention via the template.
- **IAM `*` in `Policies`.** SAM has good policy templates; use them or write tight inline.
- **No alarms.** Lambda errors silently retried; you don't notice until users complain.

## A typical CI deploy

```yaml
name: Deploy
on:
  push:
    branches: [main]
jobs:
  deploy:
    runs-on: ubuntu-latest
    permissions:
      id-token: write
      contents: read
    steps:
      - uses: actions/checkout@v4
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::1234:role/github-deploy
          aws-region: us-east-1
      - uses: aws-actions/setup-sam@v2
      - run: sam build
      - run: sam deploy --no-confirm-changeset --no-fail-on-empty-changeset --stack-name my-app-prod
```

OIDC-based auth, no long-lived credentials.

## Summary

| Tool | Strength |
|---|---|
| **SAM** | AWS-native, best local emulation, CFN-flavored. |
| **CDK** | Type-safe IaC in real languages. Modern AWS default. |
| **Serverless Framework** | Multi-cloud, big plugin ecosystem. |
| **Terraform** | Multi-cloud, mature, broader infra. |
| **Pulumi** | Multi-cloud + real languages. |

Pick one; stay with it. Mixing is operational pain.

For SAM specifically: small templates per service; share via Globals; lean on policy templates; deploy via CI; alarms on errors / duration / throttles.

Next: [5.4 API Gateway and HTTP Lambdas](./04-api-gateway.md).
