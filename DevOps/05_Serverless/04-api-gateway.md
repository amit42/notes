# 5.4 — API Gateway and HTTP Lambdas

> Lambda alone doesn't speak HTTP. You need a fronting service. **API Gateway** is AWS's full-featured one; **ALB** is the simpler alternative; **Lambda Function URLs** are the cheapest option. Pick the one whose feature set you actually need.

## The three options

| | API Gateway (REST) | API Gateway (HTTP) | ALB → Lambda | Lambda Function URL |
|---|---|---|---|---|
| Routing | Path, method, host | Path, method | Path, host, headers | Single URL |
| Auth | IAM, Cognito, custom | JWT, IAM | OIDC, Cognito | IAM (or none) |
| Throttling | Built-in | Built-in | LB-level | None |
| Caching | Yes | No | Limited | No |
| WebSockets | Yes | Yes (limited) | No | No |
| Cost (1M req) | $3.50 | $1.00 | included w/ ALB | included w/ Lambda |
| Use | Heavy / regulated APIs | Most HTTP APIs | Mixed Lambda + ECS | Single function endpoint |

For a new serverless API:

- **API Gateway HTTP API** is the default.
- **REST API** if you need its specific features (request validation, caching, transformations, WebSocket).
- **ALB → Lambda** if you have ECS/EC2 services on the same ALB.
- **Function URL** for trivial single-function endpoints.

## API Gateway HTTP API

The modern, cheap, fast variant. Most workloads should start here.

### A SAM definition

```yaml
OrdersApi:
  Type: AWS::Serverless::HttpApi
  Properties:
    StageName: prod
    CorsConfiguration:
      AllowOrigins: ["https://example.com"]
      AllowMethods: ["GET", "POST"]
      AllowHeaders: ["Content-Type", "Authorization"]
    Auth:
      DefaultAuthorizer: CognitoAuth
      Authorizers:
        CognitoAuth:
          JwtConfiguration:
            audience: [!Ref UserPoolClient]
            issuer: !Sub https://cognito-idp.${AWS::Region}.amazonaws.com/${UserPool}
          IdentitySource: $request.header.Authorization

GetOrderFn:
  Type: AWS::Serverless::Function
  Properties:
    Handler: app.get_order
    Events:
      ApiEvent:
        Type: HttpApi
        Properties:
          ApiId: !Ref OrdersApi
          Path: /orders/{id}
          Method: GET
```

Lambda gets an event like:

```json
{
  "version": "2.0",
  "routeKey": "GET /orders/{id}",
  "rawPath": "/orders/abc",
  "pathParameters": {"id": "abc"},
  "queryStringParameters": {"limit": "10"},
  "headers": {...},
  "requestContext": {...},
  "isBase64Encoded": false,
  "body": null
}
```

Return:

```python
def get_order(event, context):
    order_id = event["pathParameters"]["id"]
    order = lookup_order(order_id)
    return {
        "statusCode": 200,
        "headers": {"Content-Type": "application/json"},
        "body": json.dumps(order),
    }
```

That's the whole HTTP-Lambda dance.

## API Gateway REST API

Older, full-featured. Use when you need:

- **Request/response transformations** — VTL templates rewrite payloads.
- **Built-in caching** — at the gateway, before Lambda.
- **API keys + usage plans** — rate limit by customer.
- **WebSockets** — bidirectional connection abstraction.
- **Resource policies** — fine-grained IAM.

For most CRUD APIs, HTTP API is enough and 3.5x cheaper.

## CORS

The dreaded thing.

```yaml
CorsConfiguration:
  AllowOrigins: ["https://example.com", "https://staging.example.com"]
  AllowMethods: ["GET", "POST", "PUT", "DELETE", "OPTIONS"]
  AllowHeaders: ["Content-Type", "Authorization"]
  ExposeHeaders: ["X-Request-ID"]
  AllowCredentials: false
  MaxAge: 600
```

API Gateway can handle CORS preflight (OPTIONS) automatically when configured. Without it, OPTIONS requests fall to Lambda — annoying boilerplate.

Cross-origin pain debugging: open browser devtools, inspect the preflight, match exactly what the server returns.

## Authentication patterns

### JWT (Cognito or external IdP)

Most common. API Gateway validates the JWT before invoking Lambda; Lambda gets the claims.

```yaml
Auth:
  DefaultAuthorizer: JwtAuth
  Authorizers:
    JwtAuth:
      JwtConfiguration:
        audience: [my-app]
        issuer: https://example.auth0.com/
```

Lambda receives claims in `event["requestContext"]["authorizer"]["jwt"]["claims"]`.

### IAM (SigV4)

API Gateway uses AWS sig-v4 auth — clients sign requests with AWS credentials. Good for inter-service AWS APIs.

### API keys

Simple key-in-header. Pair with usage plans for rate limiting.

### Lambda authorizer

A custom Lambda decides yes/no on each request. Most flexible; adds latency (extra Lambda invocation per request unless cached).

## Throttling and rate limits

API Gateway has account-level and method-level throttling:

```yaml
Stage:
  Properties:
    ThrottleSettings:
      RateLimit: 1000
      BurstLimit: 2000
```

Per-route via usage plans (REST API only) or per-route throttle (HTTP API).

**Always set throttling.** Without it, a runaway client (or a malicious one) can blow your Lambda concurrency and bill.

## Custom domains and TLS

```yaml
DomainName:
  Type: AWS::ApiGatewayV2::DomainName
  Properties:
    DomainName: api.example.com
    DomainNameConfigurations:
      - CertificateArn: !Ref Certificate
        EndpointType: REGIONAL
```

Plus a Route 53 record pointing at the API Gateway. ACM provides the TLS cert (free for public certs).

## CloudFront in front of API Gateway

For:

- Reduced cold start impact via edge presence.
- WAF protection.
- Static + dynamic content under same domain.
- Custom error pages.

```
   user ──▶ CloudFront ──▶ API Gateway ──▶ Lambda
            │
            └──▶ S3 (static assets)
```

Most production serverless apps front API Gateway with CloudFront.

## Lambda Function URL

Each Lambda can have its own HTTPS endpoint:

```yaml
HelloFunction:
  Type: AWS::Serverless::Function
  Properties:
    FunctionUrlConfig:
      AuthType: NONE       # or AWS_IAM
      Cors:
        AllowOrigins: ["*"]
```

Pros:

- Zero extra cost beyond Lambda.
- No API Gateway to manage.
- Simplest possible setup.

Cons:

- No routing — one URL → one function.
- Auth is only IAM or none.
- No throttling per route.

For prototypes / internal tools / webhook receivers: Function URLs are great.

## ALB → Lambda

If you have an ALB already (for ECS / EC2 tasks), you can route paths to Lambda:

```yaml
TargetGroup:
  Type: AWS::ElasticLoadBalancingV2::TargetGroup
  Properties:
    TargetType: lambda
    Targets:
      - Id: !GetAtt MyFunction.Arn
```

Pros:

- Mixed ECS + Lambda backends on one ALB.
- No API Gateway cost.
- Predictable latency (no Gateway hop).

Cons:

- Less feature-rich than API Gateway (no built-in JWT, no caching, no WebSocket).
- Lambda payload limit is 1 MB (vs 6 MB for API Gateway).

For HTTP traffic with mixed backends, ALB → Lambda is solid.

## Common patterns

### A serverless API

```
   CloudFront
       │
       ▼
   API Gateway (HTTP) ── JWT auth
       │
       ├─ GET  /orders/{id}   →  GetOrderFn  ──▶ DynamoDB
       ├─ POST /orders         →  CreateOrderFn  ──▶ DynamoDB + EventBridge
       └─ GET  /orders         →  ListOrdersFn  ──▶ DynamoDB
```

Stateless functions, JWT auth at the edge, DynamoDB as data, events to EventBridge for downstream.

### A webhook receiver

```
   GitHub webhook → Lambda Function URL → SQS → Lambda processor
```

GitHub posts to the Function URL; Lambda validates signature, queues the event, returns 200 fast. A separate Lambda processes from SQS at its own pace.

### A signed-upload pattern

```
   1. Client POSTs to /upload-url → Lambda generates a signed S3 PUT URL
   2. Client PUTs file directly to S3
   3. S3 ObjectCreated event → Lambda processes the file
```

Avoid sending file bytes through API Gateway (small limits, more cost).

## Payload size limits

| Service | Sync payload | Async payload |
|---|---|---|
| API Gateway REST | 10 MB | — |
| API Gateway HTTP | 10 MB | — |
| ALB → Lambda | 1 MB | — |
| Lambda Function URL | 6 MB | — |
| Lambda sync invoke | 6 MB | — |
| Lambda async invoke | — | 256 KB |

For larger transfers, use S3 signed URLs.

## Latency considerations

```
   API Gateway (HTTP) overhead: ~5-15ms
   API Gateway (REST)  overhead: ~10-30ms
   ALB                 overhead: ~5-15ms
   Function URL        overhead: ~5-10ms
```

Plus Lambda cold start (if applicable). For low-latency APIs, provisioned concurrency + Function URL or ALB is the leanest.

## Observability

- **API Gateway access logs** — enable, send to CloudWatch Logs / S3.
- **X-Ray tracing** — distributed tracing across API Gateway → Lambda → downstream.
- **CloudWatch metrics** — Count, Latency, 4XX/5XX per route.

Default alerting set:

- 5xx rate > 1% (5 min).
- p99 latency > Xms (5 min).
- 4xx rate > 10% (might be misconfigured client or attack).

## Common pitfalls

- **No throttling.** Bill bombs.
- **CORS misconfigured.** Frontend devs lose hours.
- **API Gateway timeout < Lambda timeout.** Gateway returns 504 while Lambda runs and bills.
- **Verbose access logs.** CloudWatch bill explodes.
- **Public APIs with no auth.** Scraped, abused.
- **Synchronous calls from API Gateway to Lambda when async would do.** Caller waits unnecessarily.
- **One Function URL per route.** Doesn't compose well; use API Gateway for many routes.
- **Lambda exceeding 6 MB response.** Truncated. Use S3 redirects for large payloads.

## Summary

| When | Use |
|---|---|
| Most HTTP APIs | API Gateway HTTP API |
| Need caching, transformation, WebSocket | API Gateway REST API |
| Mixed ECS + Lambda | ALB → Lambda |
| Trivial single endpoint, webhook receiver | Lambda Function URL |
| Public API at scale | + CloudFront on top |

Defaults: HTTP API for new builds; Function URLs for one-offs; ALB integration if you have one already.

Next: [5.5 Event-Driven Patterns](./05-event-driven-patterns.md).
