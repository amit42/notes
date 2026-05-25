# 4.1 — Microservices Overview

> A **microservices architecture** structures an application as a collection of small, independently-deployable services, each owning one business capability, communicating via well-defined APIs (HTTP, gRPC, messaging). Pioneered at companies like Netflix and Amazon to enable rapid, independent team work at massive scale.

## What microservices actually are

The canonical definition (from microservices.io):

> Microservices — also known as the microservice architecture — is an architectural style that structures an application as a collection of services that are:
>
> - **Highly maintainable and testable**
> - **Loosely coupled**
> - **Independently deployable**
> - **Organized around business capabilities**
>
> The microservice architecture enables the continuous delivery/deployment of large, complex applications. It also enables an organization to evolve its technology stack.

Two essentials in that definition:

1. **Loosely coupled** — services don't share databases, don't import each other's code, can be developed and deployed independently.
2. **Organized around business capabilities** — one service handles "Orders," another "Payments," another "Shipping." Not "the database service" or "the API service" — those are tech-organized, which leads to coupling.

## Why companies adopt microservices

The pattern emerged from real problems at large companies. Concrete pressures that justify it:

### 1. Team scale

Once you have 30+ engineers working on one codebase, merge conflicts, regression test times, and release coordination start to dominate. Splitting along bounded contexts lets each team own a service end-to-end.

### 2. Independent release cycles

In a monolith, every team's changes ship together. If your team is ready to ship, but team B isn't, you wait. With microservices, each team ships when ready.

### 3. Independent scaling

The image-processing service might need 50× the CPU of the user-profile service. In a monolith, you scale everything together. With microservices, you scale just what needs it.

### 4. Technology diversity

ML team wants Python; payments team wants Java; real-time team wants Go. With microservices, each team picks the stack that fits its problem.

### 5. Failure isolation

A bug in one service doesn't crash all of them. Graceful degradation becomes possible.

## What you actually get and lose

| You gain | You lose |
|---|---|
| Independent deployment | In-process function call latency |
| Independent scaling | ACID transactions across the whole system |
| Tech-stack flexibility | Simple debugging — now it's distributed |
| Failure isolation | Operational simplicity |
| Team autonomy | A single codebase to reason about |
| Bounded context per team | Single source of truth |

It's a trade — flexibility for complexity. Make sure your situation is in the column that benefits from flexibility.

## Microservices vs SOA — what's different

Microservices grew out of Service-Oriented Architecture (SOA) from the 2000s. Key differences:

| Aspect | SOA | Microservices |
|---|---|---|
| Service size | Often coarse — a service might handle a whole module | Fine-grained — one service per capability |
| Communication | Heavy: SOAP, ESBs (Enterprise Service Buses) | Light: REST/gRPC/messaging, no central bus |
| Standardization | Enterprise-wide | Per-service teams decide |
| Data | Often shared databases | Each service owns its data |
| Coordination | Centrally governed | Decentralized |

Microservices are SOA's lighter, more practical successor.

## Self-Contained Systems (SCS) — a related pattern

A pattern sometimes used alongside microservices. An **SCS** is a fully autonomous system that includes:

- Its own UI (or part of one).
- Its own backend.
- Its own database.
- Communicates with other SCSs primarily via async messaging.

An SCS is bigger than a typical microservice. Each is essentially a "vertical slice" of a domain, end-to-end.

Compared to microservices:
- SCSs are usually larger (a whole bounded context).
- SCSs include UI; microservices typically don't.
- SCSs minimize synchronous calls between systems.

In practice, "microservices" and "SCS" are points on the same spectrum — both promote loose coupling and bounded contexts. SCS is what you get when you make the contexts a bit larger.

## What microservices give you that's hard

The promises come with costs that catch teams off guard:

### Network is not a function call

In-process calls take microseconds. Network calls take milliseconds. A request that was 1ms in a monolith might be 50ms in microservices because it traverses 5 services.

### No more ACID

You can't `BEGIN TRANSACTION` across services. Patterns to handle this:
- **Sagas** (chapter 4.7)
- **Eventual consistency** with outbox pattern
- **Idempotent operations** designed to be retried

### Distributed debugging

A single user request now spans many services. To debug "why is checkout slow?" you need:
- Distributed tracing (Jaeger, Zipkin, OpenTelemetry).
- Structured logging with correlation IDs.
- Per-service dashboards.

### Service discovery

Service A wants to call Service B. How does A find B's address? In a monolith, it's a method call. With microservices, you need a discovery mechanism (Eureka, Consul, K8s DNS — chapter 4.8).

### Schema evolution

Each service has its own API and data schema. When you change them, all consumers must adapt. Multiply this by N services that talk to each other.

### Polyglot persistence

Different services may use different databases. You now operate Postgres + MongoDB + Redis + Elasticsearch + Kafka. Each is its own operational concern.

## When microservices are worth it

The "yes, do it" signs:

- **Team size**: 30+ engineers across multiple product areas.
- **Different scaling needs**: parts of the app are CPU-bound, parts are I/O-bound, parts are user-facing.
- **Different SLAs**: payments need 99.99%; recommendations can be 99%.
- **Multiple deploy cadences**: some teams want continuous deploy; others want monthly.
- **Strong domain boundaries**: orders, payments, shipping, recommendations are clearly distinct.

If you check most of these, microservices probably help.

## When microservices are a mistake

The "don't do it" signs:

- **Small team** (< 10 engineers). The coordination cost dominates.
- **Unclear domain boundaries**. You'll split wrong and pay to re-merge.
- **No DevOps maturity**. K8s, observability, CI/CD must be solid first.
- **Strong cross-cutting transactional needs**. ACID across services is brutal.
- **"Because it's modern"**. Bad reason. Build product, not infra resumes.

The pattern Reddit and many others famously used: **start with a monolith. Stay there as long as you can. Extract services only when the pain forces you.**

## The 12-chapter map of this section

The rest of chapter 4 covers:

- **4.2** Domain-driven design and bounded contexts — how to find the right service boundaries.
- **4.3** Strategic design patterns — published language, anti-corruption layer, etc.
- **4.4** Frontend options for microservices (ROCA, micro-frontends).
- **4.5** Integration patterns — synchronous (HTTP/gRPC) vs async (events/queues).
- **4.6** Event-driven messaging with Kafka.
- **4.7** Sagas — distributed transactions and consistency.
- **4.8** Service discovery and routing — Eureka, Zuul, Consul.
- **4.9** Resilience patterns — circuit breakers, bulkheads, timeouts (Hystrix).
- **4.10** Orchestration with Kubernetes.
- **4.11** PaaS and serverless.
- **4.12** Migrating from a monolith — Strangler Fig pattern.

Each is its own chapter because each is a meaningful topic. Microservices is a *system* of patterns; you need most of them to make the whole work.

Next: domain-driven design — the discipline of finding the right service boundaries.
