# 3.9 — CAP Theorem and Consistency Models

> The **CAP theorem** says: in a distributed system you can have at most **two of three** — Consistency, Availability, Partition tolerance. Since partitions are inevitable in any real network, the practical choice is **C vs A**. Understanding the spectrum between strict serializability and eventual consistency is foundational for distributed-system design.

## The CAP theorem

Coined by Eric Brewer in 2000, formalized by Gilbert and Lynch in 2002.

For a distributed system, you can have at most two of:

- **C — Consistency**: every read sees the most recent write (linearizable).
- **A — Availability**: every request gets a response (success or failure, not silence).
- **P — Partition tolerance**: the system continues working despite network failures between nodes.

Why you can have only two: when a partition splits the network, you can't both serve every request (A) and keep all nodes consistent (C). You must choose.

### Partitions are not optional

In any real-world distributed system:
- Networks fail occasionally.
- Packets get lost or delayed.
- Routers reboot.

You cannot opt out of partition tolerance. So the practical choice is **CP** or **AP**.

## CP vs AP — the trade-off

### CP systems (Consistency + Partition tolerance)

During a partition, **refuse to serve** rather than serve potentially stale data.

Examples:
- Traditional relational databases (Postgres, MySQL) in synchronous replication mode.
- ZooKeeper, etcd, Consul (used as coordination services).
- HBase, MongoDB (configurable, but default leans CP for strong consistency).

When good: ledgers, inventory deductions, anything where stale or conflicting data is dangerous.

### AP systems (Availability + Partition tolerance)

During a partition, **keep serving with whatever data you have**, accepting potential inconsistency.

Examples:
- Cassandra, DynamoDB (configurable, but typically AP).
- Most NoSQL stores in their default config.
- Many event-driven systems.
- Most caches.

When good: high-availability use cases where occasional stale data is OK — social media feeds, product catalogs, recommendation engines.

## The full consistency spectrum

CAP simplifies. In reality, "consistency" is a spectrum:

```
Strong ◀───────────────────────────────────▶ Weak
(slower, less available)        (faster, more available)
```

From strongest to weakest:

### 1. Linearizability (strict serializability)

The strongest single-key consistency. Every operation appears to happen at a single instant between its start and end. Once a write completes, every subsequent read sees it.

Cost: massive coordination overhead. Hard to scale.

Use: financial accounts, inventory counts, primary keys.

### 2. Sequential consistency

All operations appear to happen in some global order, the same order on every node — but not necessarily wall-clock order.

### 3. Causal consistency

If operation B causally depends on operation A (e.g., a reply to a message), every node sees A before B. Concurrent operations may be seen in any order.

Used in: collaborative editing, social media reply chains.

### 4. Read-your-writes consistency

If you write something, your own subsequent reads see it. Other people might not yet.

Important for UX: a user who edits their profile expects to see the change immediately on refresh.

### 5. Monotonic reads

Once you've seen a value, you never see an earlier value. (You might see successive values from different replicas, but not go backwards in time.)

### 6. Monotonic writes

Your writes are applied in the order you issued them.

### 7. Eventual consistency

If no new writes are made, eventually all replicas converge to the same value. No guarantees about when.

Use: caches, search indexes, social feeds.

### 8. Weak consistency

No guarantees at all. Reads might return anything.

Use: very transient state, performance counters where staleness is fine.

Most systems offer **several configurable levels** so different operations can use different consistency models.

## Strong vs eventual consistency in practice

The two endpoints of the spectrum most people interact with:

### Strong consistency

Every read sees the latest write. Writes are visible immediately.

Implementation:
- Synchronous replication: write must be acknowledged by a majority of replicas before returning.
- Distributed consensus algorithms: Paxos, Raft.

Costs:
- Higher latency (must wait for replicas).
- Lower availability (a partition stops writes).

### Eventual consistency

Writes propagate to other replicas asynchronously. For a brief window, replicas disagree.

Implementation:
- Async replication.
- Conflict-free replicated data types (CRDTs) for conflict resolution.
- Last-writer-wins for simple cases.

Benefits:
- Low latency (write returns after one replica acknowledges).
- High availability (any replica can serve writes).

Costs:
- Possible read-after-write inconsistency.
- Conflicts when multiple replicas accept updates to the same record.

## The PACELC extension

CAP only considers what happens during a partition. **PACELC** extends it:

> When there is a Partition, choose between A and C. Else (when the network is healthy), choose between Latency and Consistency.

| System | P-Choice | E-Choice |
|---|---|---|
| Spanner | C | C (sacrifice latency for consistency) |
| DynamoDB | A | L (sacrifice consistency for low latency) |
| Cassandra | A | L |
| PostgreSQL | C | C |

PACELC captures the additional truth that even *without* partitions, you trade between consistency and latency.

## How real systems pick

| System | Choice | Notes |
|---|---|---|
| **Postgres, MySQL** | CP (default sync replication) | Strong consistency, may stall on partition |
| **DynamoDB** | AP by default, configurable for strong reads | Eventual reads default; strong reads cost 2× capacity |
| **MongoDB** | CP (modern defaults) | Configurable per query via read concern |
| **Cassandra** | AP | Configurable consistency level per query (ONE, QUORUM, ALL) |
| **Redis** | CP for master; AP for replicas | Master is the source; replicas eventual |
| **Etcd / ZooKeeper** | CP | Used to coordinate other systems; correctness essential |
| **DNS** | AP | Eventual consistency; updates propagate via TTL |
| **Git** | AP | Each clone is its own replica; merge conflicts resolve |

Most modern systems give you **knobs** to choose per operation:

- **Strong reads** when you need them (cost: slow).
- **Eventual reads** by default (cheap).

## Design implications

### Strong consistency where it matters

For anything money-related, inventory, identity, security — use a CP store and accept the cost.

```sql
-- Strong consistency around transfers
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE user_id = 1;
UPDATE accounts SET balance = balance + 100 WHERE user_id = 2;
COMMIT;
```

### Eventual elsewhere

For feeds, catalogs, recommendations, search results — eventual consistency is usually fine, and the latency / availability win is huge.

### Read-your-writes specifically

Even on eventually-consistent systems, "I just edited my profile and refreshed and don't see my change" is a terrible UX bug. Common fixes:

- After a write, read from the **primary** for a brief window (e.g., next 5 minutes).
- Track "this user wrote at timestamp T" and only read from replicas where `replica_t >= T`.
- Show the user the value they just sent, optimistically, until confirmed.

### Conflict resolution

When two replicas accept conflicting updates:

- **Last-writer-wins** (LWW): keep the most recent timestamp. Loses one of the writes. Common, simple, sometimes wrong.
- **Vector clocks**: track causality; let the application decide on conflicts.
- **CRDTs**: data types that merge cleanly (sets, counters, registers). No conflicts possible.

For collaborative apps (Figma, Google Docs), CRDTs are the modern answer.

## CAP misuse — common confusions

### "We pick CP because we want strong consistency."

Strong consistency *within a region* is achievable with synchronous replication and is much cheaper than full CAP-respecting CP. Many "CP" systems are CP within a region, AP across regions.

### "We're CAP-safe because we don't have partitions."

You have partitions. They might just be rare, brief, or below your detection threshold. Design for them.

### "We're AP so we don't need transactions."

Single-key operations might be eventually consistent, but you can still need atomic multi-key writes within a region or across services (via outbox patterns, sagas).

### "CAP is solved by [my favorite database]."

No. CAP is a theorem; physics. Vendors can make smart choices but can't eliminate the trade-off.

## Where this leads

The high-level lesson:

1. **Default to strong consistency** when it's cheap (small, single-region systems).
2. **Move to eventual consistency** when scale or availability demands it.
3. **Pick per-operation** — different operations in the same system may need different models.
4. **Be explicit** — write down which operations need what.

This concludes the Architecture & Scalability chapter. The patterns here — caching, queues, replication, consistency choices — are what shape modern backend systems. The microservices chapter applies them.

Next chapter: Microservices.
