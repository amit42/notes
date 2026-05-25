# 1.5 — Relational vs. Non-Relational (SQL vs. NoSQL)

> Relational databases dominated 1980–2010 by giving you structure + transactions + a powerful query language. NoSQL emerged around 2009 to fix two specific pain points: the **impedance mismatch** between in-memory objects and tables, and **horizontal scale** for web-era data sizes. Neither replaces the other — modern systems use *both*. This is the **polyglot persistence** view.

## Data isn't always tabular

Before the question "SQL or NoSQL?", a more fundamental one: **what shape is your data?**

| Category | Definition | Examples |
|---|---|---|
| **Structured** | Strict schema. Every record has the same fields with the same types. Fits cleanly into rows × columns. | Bank transactions, employee records, orders, product catalogues (mostly). |
| **Unstructured** | No predefined schema. Just bytes. | Raw video, audio, free-text blog posts, image pixels. |
| **Semi-structured** | Has some structure (tags, fields), but it's flexible and not enforced. | JSON, XML, log files, social-media posts with metadata. |

In practice the line between "unstructured" and "semi-structured" is fuzzy — nearly every modern data source has *some* metadata. The useful split is **rigorous schema** (relational territory) vs. **flexible schema** (NoSQL territory).

## Why relational dominated for 40 years

Relational databases (Oracle, MySQL, PostgreSQL, SQL Server) won the 1980s–2000s for four reasons:

1. **Natural modeling.** Real-world entities map cleanly to tables. Relationships between tables map to the relationships between entities.
2. **Strong consistency.** Once you've committed a change, every reader sees it. Multiple apps can share a database without coordinating among themselves.
3. **Transactions.** Multi-statement atomic units that either fully commit or fully roll back. Critical for finance and any domain where partial updates would be catastrophic.
4. **SQL.** A declarative, expressive query language that became universal. You learn it once and it works on every major RDBMS.

Together: **consistency, integration, expressiveness, stability**. That bundle was enough to make relational the default for nearly every enterprise system.

## What broke around 2008

Two things stressed the relational model:

### 1. The impedance mismatch

In application code, data lives as **object graphs** — nested structures, lists of references, polymorphic types. In a relational database, data lives as **flat tables joined by keys**. Every read and write requires translating between the two shapes.

```
  Application memory          Relational database
  ──────────────────          ───────────────────
  Order {                     orders     table
    id, customer,             order_lines table
    [LineItem, ...]    ←→     line_items table
    Address {...}             addresses  table
  }
```

The translation layer — usually called an **ORM** — is non-trivial. It adds latency, complexity, and bugs. Worse, it couples application changes to database changes: alter an object → also alter mapping config → also possibly alter tables.

### 2. Web-scale horizontal scaling

Relational databases were designed for **vertical scaling** — one big machine getting bigger. Web-era data sizes pushed past what a single machine could hold, so the only path was **horizontal scaling** — many machines collaborating.

Replication in relational databases is expensive because writes must propagate to all replicas while preserving strong consistency. When you have hundreds of nodes, that synchronisation cost dominates everything.

## The NoSQL response — five flavours

NoSQL (term coined as a Twitter hashtag for a 2009 meet-up; sometimes parsed as "Not Only SQL") isn't one thing. It's a category of databases that **traded some relational guarantees for flexibility or scale**.

Five sub-flavours:

| Type | Structure | Example | Best for |
|---|---|---|---|
| **Key-Value** | Single-key lookup, like an on-disk dictionary | Redis, DynamoDB | Caching, session stores, rate limiters |
| **Document** | Self-describing nested records (usually JSON-like) | MongoDB, Couchbase | App data where the object graph maps naturally to one record |
| **Column-family** | Tables, but data stored column-by-column instead of row-by-row | Cassandra, HBase | Analytics, time-series, sparse data |
| **Graph** | Nodes + edges with properties | Neo4j, AllegroGraph | Social networks, recommendation engines, fraud rings |
| **Multi-model** | Multiple of the above behind one engine | ArangoDB, CosmosDB | When you want one operational system across model types |

## What NoSQL sacrificed

You don't get the flexibility and scale for free. NoSQL databases typically gave up some of:

| Gave up | Implication |
|---|---|
| **Expressive query language** | Often more limited than SQL, or proprietary (CQL, MQL, N1QL). |
| **Secondary indexes** | Some only index the primary key by default. Performance can fall off a cliff on other access paths. |
| **Transactional guarantees** | Often eventual consistency, sometimes per-document atomicity only. |
| **Strong consistency** | Often "eventually consistent" — readers may see stale data briefly. |

The trade is intentional. NoSQL designers thought: *we can give up some of this if it means we can scale horizontally and write more flexible apps*. Whether that trade is right depends entirely on your workload.

## Modern view — polyglot persistence

The honest 2026 view: **use the right tool for each part of the system**.

A single application might use:

- **PostgreSQL** for the financial subsystem (need ACID, strong consistency, joins).
- **MongoDB** for the product catalog (variable schema, nested data, lots of reads).
- **Redis** for caching and session storage (need sub-millisecond reads).
- **Cassandra** for analytics or activity logs (write-heavy, horizontally scaled).
- **Elasticsearch** for full-text search (specialised query model).
- **Neo4j** for recommendation graph (relationship traversal at scale).

This is **polyglot persistence**, named by Martin Fowler. It's not a fad — it's the modern norm for non-trivial systems.

The cost: increased operational complexity (multiple systems to monitor, back up, secure) and the absence of a clean cross-store consistency mechanism. You manage cross-store consistency at the application level (sagas, event sourcing, CDC pipelines).

## How to choose

A rough decision tree:

```
Need ACID transactions across many entities?
├── Yes → Relational (Postgres, MySQL)
└── No
    ├── Workload is heavy reads of nested data with variable schema?
    │   └── Document (MongoDB)
    ├── Workload is single-key lookups at high throughput?
    │   └── Key-value (Redis, DynamoDB)
    ├── Workload is wide rows with sparse columns / time series?
    │   └── Column-family (Cassandra)
    ├── Data is a graph and you query traversals?
    │   └── Graph (Neo4j)
    └── Workload is full-text search?
        └── Search engine (Elasticsearch)
```

When in doubt: **start with a relational database**. It's the most general-purpose tool, and you can always specialise later if profiling shows you need to.

The rest of this book splits along the same line. Chapters 2–3 cover the relational world in depth (design, SQL). Chapter 4 covers MongoDB as the representative document store. Chapter 5 returns to cross-cutting decisions: when to use which, how to model in each, how they compare on specific tradeoffs.
