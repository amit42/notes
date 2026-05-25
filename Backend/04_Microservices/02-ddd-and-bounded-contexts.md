# 4.2 — Domain-Driven Design and Bounded Contexts

> **Domain-Driven Design (DDD)** is a methodology for modeling complex software around the business domain. **Bounded contexts** are the discipline of finding the right boundaries between subsystems. For microservices, the bounded context is roughly the natural unit of service — get this wrong, and you'll either build a distributed monolith or a swarm of chatty services.

## What DDD is

Coined by Eric Evans in 2003. DDD says: build software that **closely mirrors the business domain**. Use the **same language** as domain experts (the "ubiquitous language"). Don't let technical concerns warp the domain model.

Core artifacts:

- **Ubiquitous language**: vocabulary shared by domain experts and developers.
- **Domain model**: code structures that map directly to domain concepts.
- **Bounded contexts**: subdomains, each with its own model.

DDD is most useful in **complex domains** — finance, healthcare, insurance, logistics. For CRUD apps, it's overkill.

## Why bounded contexts matter for microservices

A microservice should encapsulate one **bounded context**. The boundary is where the model changes meaning.

Example: in an e-commerce company, a "customer" might mean different things to different teams:

- **Marketing**: someone you've sent emails to (might never have purchased).
- **Sales**: a lead or active account.
- **Billing**: someone with payment methods on file.
- **Shipping**: someone with a delivery address.

Each is a **different model** of the customer. Forcing all four into one "Customer" service creates a fragile super-class with conflicting concerns. Splitting along bounded contexts gives each team their own model, optimized for their needs.

## Strategic design — finding boundaries

Two activities:

### 1. Identify subdomains

Different parts of the business have different importance:

- **Core domain**: what differentiates your company. Invest heavily here.
- **Supporting subdomain**: needed but not differentiating. Build adequately.
- **Generic subdomain**: same as everyone else. Buy or use open source.

For a SaaS analytics product:
- Core: the analytics engine itself.
- Supporting: billing, user management.
- Generic: authentication, monitoring.

This map tells you where to put engineering effort.

### 2. Define bounded contexts

For each subdomain, define a bounded context. Document:

- **Scope**: what's in, what's out.
- **Ubiquitous language**: key terms and their meaning within this context.
- **Boundaries**: how it interacts with other contexts (events, APIs).

Often you'll discover that one "domain" maps to multiple bounded contexts. That's fine — each context becomes a candidate service.

## Context map — how contexts relate

A **context map** shows the relationships between bounded contexts:

```
┌────────────┐     publishes      ┌──────────────┐
│ Orders     │ ─── events ──────▶ │  Shipping    │
└────────────┘                    └──────────────┘
       │                                 │
       │ uses                            │ uses
       ▼                                 ▼
┌────────────┐                    ┌──────────────┐
│  Payments  │                    │  Carrier     │
└────────────┘                    │  Integration │
                                  └──────────────┘
```

Relationship patterns:

| Pattern | Meaning |
|---|---|
| **Partnership** | Two contexts owned by teams that cooperate closely |
| **Shared kernel** | Both contexts share some core code/model. High coupling. |
| **Customer/Supplier** | Downstream context depends on upstream; upstream prioritizes downstream's needs |
| **Conformist** | Downstream conforms to upstream's model (no negotiating power) |
| **Anti-corruption layer (ACL)** | Downstream translates upstream's model into its own — defends against bad shapes |
| **Open Host Service** | Upstream publishes a well-defined API for many downstreams |
| **Published Language** | A formal cross-context protocol (often an event schema) |
| **Separate Ways** | Two contexts with no integration |

When you draw your context map, the relationships predict where coupling pain will appear.

## Anti-corruption layer — defending your model

When you must integrate with a system whose model conflicts with yours (a legacy system, a third-party API, a sloppy internal service), an **anti-corruption layer** wraps the external interaction in a translation layer:

```
   Your service          ACL            External system
   ───────────       ───────────       ───────────────
   uses your        translates        uses their
   model            both ways         model
```

The ACL is the *only* code that knows both models. Everywhere else, your code uses your clean domain model.

## Picking service boundaries — heuristics

When breaking up a monolith or starting fresh, ask:

### 1. Is this a single team's responsibility?

If two teams are constantly editing the same code, that's a service boundary. Conway's Law: software structure mirrors team structure. Lean into it.

### 2. Does this group of features change together?

If features always ship as a unit, keep them in one service. If they ship independently, split them.

### 3. Does this group of data live together?

Tightly coupled data (orders + order_lines + order_payments) should live in one service. Loosely coupled data (orders vs customer profiles) can be separate.

### 4. Do these features have the same SLA / scaling needs?

The recommendations system needs to handle 100× the traffic of the billing system but can tolerate higher error rates. Different SLAs → likely different services.

### 5. Is this its own bounded context?

The DDD answer: where the model changes, draw a boundary.

## A worked example: e-commerce

A typical e-commerce platform might split into:

| Context | Responsibility | Owns data |
|---|---|---|
| **Catalog** | Products, categories, descriptions | Products DB |
| **Inventory** | Stock levels, reservations | Inventory DB |
| **Orders** | Order placement, status | Orders DB |
| **Payments** | Charge, refund, payment methods | Payments DB |
| **Shipping** | Carrier integration, tracking | Shipments DB |
| **Cart** | Active shopping carts | Carts cache |
| **Search** | Product search, filters | Search index |
| **Recommendations** | Personalized suggestions | Recs DB |
| **Reviews** | Product reviews, ratings | Reviews DB |
| **Customer** | Profile, addresses, preferences | Customers DB |
| **Marketing** | Campaigns, promotions | Marketing DB |

Each is a candidate microservice. Some can be merged (small bounded contexts that are tightly coupled). Some can be split further.

## Common bounded-context mistakes

### 1. Too many services too soon

You break a 5-person team's monolith into 12 services. The team now has more services than engineers. Each engineer touches 3 services per feature. Nobody owns anything end-to-end. Disaster.

Rule of thumb: **one team owns 1-3 services**. If you have more services than people, you've over-decomposed.

### 2. Splitting by technical layer instead of domain

The "API service," "database service," and "UI service" aren't real bounded contexts — they're tech layers. Every business feature has to touch all three. Coupling everywhere.

Microservices should be **vertical slices** of business capability, not horizontal layers.

### 3. Shared databases between services

You split into two services that both talk to the same database. The DB schema is the coupling point. You haven't actually decoupled — you've just added network calls.

**Each service owns its own data.** Period.

### 4. Distributed monolith

Many services, but they're so tightly coupled they must be deployed together. Every change cascades. You have all the cost of microservices, none of the benefits.

Signs:
- "We can't deploy service X without also deploying Y and Z."
- "All services use the same DB."
- "Service A imports library from service B's repo."

If you see these, you have a distributed monolith. Fix by re-establishing real boundaries.

## When DDD is overkill

DDD is heavy. It's worth the effort when:

- The domain is genuinely complex.
- Multiple teams will work on it for years.
- Getting the model wrong is expensive.

For a side project, a CRUD app, or a simple startup product: skip the formal DDD process. Just keep your code organized and follow good engineering practices. Reach for DDD when complexity demands it.

## Summary

| Question | Answer |
|---|---|
| What's a microservice's natural boundary? | A bounded context. |
| How do I find bounded contexts? | Where the domain language changes meaning. |
| Should two services share a database? | No. |
| Two teams editing the same service? | One should own it; the other consumes. |
| Service mostly does CRUD with no domain logic? | Probably part of a larger context. Merge. |
| Service has its own UI, its own DB, its own deploy? | That's an SCS or a well-cut microservice. |

Get the boundaries right and microservices pay off. Get them wrong and they make things worse than a monolith ever could. **Boundaries first; tech later.**

Next: strategic design patterns — published language, anti-corruption layer, the named relationships you'll use.
