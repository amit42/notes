# 3.1 — Monolith vs Microservices

> A **monolith** is one codebase, one deployment unit, one process. **Microservices** split that into many small, independently-deployable services. The choice shapes everything else — how you scale, how teams organize, how you debug. Modern wisdom: **start monolithic, split when forced to**.

## What each is

### Monolithic architecture

A single codebase containing all the application's layers — UI, business logic, data access — deployed as one unit.

```
┌────────────────────────────────────┐
│         Monolithic App             │
│                                    │
│  ┌──────────────────────────────┐  │
│  │     UI / Controllers         │  │
│  ├──────────────────────────────┤  │
│  │     Business / Services      │  │
│  ├──────────────────────────────┤  │
│  │     Data Access / ORM        │  │
│  └──────────────────────────────┘  │
└────────────────────────────────────┘
                │
                ▼
            Database
```

The layers exist inside the same process. Function calls between them are fast (in-process), but they're tightly coupled — a change in any layer can ripple through the others.

### Microservices architecture

The application is split into a collection of small, **independently-deployable** services. Each handles one business capability. They communicate over the network (HTTP, gRPC, messaging).

```
                    ┌─────────────┐
                    │   Browser   │
                    └─────┬───────┘
                          ▼
                   ┌──────────────┐
                   │ API Gateway  │
                   └──┬──┬──┬──┬──┘
              ┌───────┘  │  │  └─────────┐
              ▼          ▼  ▼            ▼
      ┌────────────┐ ┌─────────┐  ┌────────────┐
      │ User svc   │ │ Order   │  │ Payment    │
      │   ↓        │ │ svc ↓   │  │ svc ↓      │
      └────────────┘ └─────────┘  └────────────┘
       Users DB      Orders DB    Payments DB
```

Each service:
- Has its own codebase.
- Has its own database (typically).
- Deploys independently.
- Owns a specific business capability.

## Why monoliths get a bad rap (unfairly)

Monoliths are easy to dismiss as "old-fashioned" but they have **real advantages**:

| ✓ | What it means |
|---|---|
| **Simple to develop** | One codebase, one IDE setup, one debug session |
| **Simple to test** | All code in scope; in-process integration testing is straightforward |
| **Simple to deploy** | One artifact, one rollback |
| **Fast in-process calls** | No network round-trips for internal logic |
| **Transactional consistency** | Database transactions across the whole app are easy |

The drawbacks emerge **at scale** — codebase size, team size, deployment risk. For an early-stage startup or any app where the team can fit in one room, a well-structured monolith is often the right call.

## Where monoliths break down

| ✗ | What it means |
|---|---|
| **Slow deployment** | A one-line change forces redeploying everything |
| **Regression risk** | A change in layer A might break layer B unexpectedly |
| **Single point of failure** | A bug in any module can crash the whole app |
| **Tech-stack monoculture** | Hard to use heterogeneous languages within one codebase |
| **Scaling is all-or-nothing** | You can't scale just the part under load |
| **Team coordination overhead** | Multiple teams stepping on each other in one repo |

When these hit hard enough that productivity suffers, you start thinking about splitting.

## Why microservices

| ✓ | What it means |
|---|---|
| **Independent deployment** | Each service ships when ready; no coordination |
| **Independent scaling** | Add capacity only where needed |
| **Tech diversity** | Different services can be in different languages |
| **Team ownership** | One team owns one service end-to-end |
| **Smaller blast radius** | A bug in one service doesn't crash the others |
| **Easier replacement** | Rewriting one small service is feasible; rewriting a monolith is a project |

## The hidden costs of microservices

Microservices aren't free. The costs you take on:

| ✗ | What it means |
|---|---|
| **Network calls** | Every internal interaction is now an HTTP/gRPC call (slower, less reliable than in-process) |
| **Distributed transactions** | No more single DB transaction across services. Need sagas, eventual consistency, outbox patterns. |
| **Service discovery** | Services must find each other. Eureka, Consul, K8s DNS, etc. |
| **Deployment complexity** | Many small things to deploy vs one. K8s + CI/CD becomes mandatory. |
| **Observability is harder** | A request might touch 10 services. Distributed tracing becomes necessary. |
| **Operational overhead** | Each service is its own thing to monitor, secure, back up, alert on. |
| **Eventual consistency** | Data is spread across services. Strong consistency is hard to maintain. |
| **Cascading failures** | One slow service can take down many depending on retry / timeout config. |

You're trading **simplicity** for **flexibility**. Make sure you can afford the flexibility.

## The pragmatic comparison

| Aspect | Monolith | Microservices |
|---|---|---|
| Code complexity | Low to moderate | Each service simple; system complex |
| Deployment | Big bang | Independent |
| Team size to support | 1–20 | 30+ |
| Time to first product | Fast | Slow (lots of infra) |
| Performance for internal calls | Fastest (in-process) | Slower (network) |
| Failure isolation | Poor | Good |
| Tech flexibility | Single stack | Polyglot |
| Data consistency | Strong (single DB) | Eventual (distributed) |
| Observability tooling needed | Basic | Sophisticated |
| Onboarding new engineers | Easy (one repo) | Hard (many repos) |

## When to pick each

### Pick monolith when

- Early-stage product; requirements unstable.
- Small team (< 10 engineers).
- Single bounded business domain.
- Need to ship fast.
- Strong transactional requirements throughout the app.
- You don't yet have K8s/CI/observability infrastructure.

A modular monolith — with clear internal boundaries — can carry a startup for years.

### Pick microservices when

- Large team across multiple business domains.
- Each domain has different scaling characteristics.
- Different parts of the app need different tech stacks.
- Independent deployment is a competitive advantage.
- The monolith is already painful and the team understands the cost.

### Or: hybrid (the actual most common answer)

Modern teams often run a "core monolith" with a few **extracted services** for specific high-load or specialized needs (search, media processing, real-time features). Not pure either-or.

## The migration story

Most successful microservices systems started as monoliths. They were split when specific pressures forced it:

- "Our deploy times are 45 minutes" → extract a service.
- "The image-processing path is killing our main DB" → extract image processing.
- "The search team needs to ship 5x/day, the rest of us ship weekly" → extract search.

A common pattern: the **Strangler Fig** — incrementally route specific URLs/features to new services, leaving the legacy monolith handling the rest. Over years, the monolith shrinks. (Or it doesn't — some teams keep a core monolith forever.)

## The two anti-patterns to avoid

### 1. "We started with microservices because that's modern"

A small team that hasn't built a thing yet decides to use microservices from day 1. They spend 6 months on K8s + service mesh + observability before shipping a feature. Their data is fragmented across 12 services. Cross-service consistency is impossible. Mostly they spend their time wiring services together rather than building product. **Don't.**

### 2. "We have microservices but they share a database"

Multiple services connect to the same database. Now the database is the coupling point. Schema changes break multiple services. Data ownership is unclear. You have **distributed monolith** — all the cost of microservices, none of the benefits. The cardinal rule: **one service owns its own data, period**.

## The 80/20 rule

- 80% of apps: a well-built monolith is fine, possibly forever.
- 15% of apps: a monolith with 1-3 extracted services for specific reasons.
- 5% of apps: full microservices, justified by genuine organizational/scale needs.

If you can't articulate why your app is in the 5%, you're probably building yourself unnecessary pain.

Chapter 4 of this book covers microservices in depth — when you do go down that path, doing it well matters.

Next: scalability fundamentals.
