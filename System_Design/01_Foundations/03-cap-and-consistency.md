# 1.3 — CAP, PACELC, and Consistency Models

> CAP is the most-quoted and least-understood theorem in distributed systems. This chapter states it precisely, then moves on to PACELC (the more useful real-world frame) and the **consistency spectrum** — because "consistent" is not a binary property. The Backend tome's [3.9 CAP and Consistency](../../Backend/03_Architecture_Scalability/09-cap-and-consistency.md) goes deeper on the theorem itself; this chapter is the system-design-lens take.

## CAP, stated precisely

In a distributed system that experiences a network partition, you can offer at most **two** of:

- **Consistency** — every read sees the most recent write (or an error). Specifically: **linearizability** (a strong single-copy illusion).
- **Availability** — every request gets a non-error response.
- **Partition tolerance** — the system keeps working despite network partitions between nodes.

The catch is that partitions are not optional in a multi-machine system over a real network — they *will* happen. So in practice, CAP says: **during a partition, choose C or A**. When the network is healthy, you don't have to choose. CAP describes the failure-mode trade-off only.

### What "consistent" means in CAP

CAP's C is **linearizability** — the strictest single-object consistency model. Every operation appears to take effect atomically at some instant between its invocation and response, and operations are totally ordered.

This is stronger than:
- **Sequential consistency** (operations from each process happen in order, but no real-time guarantee).
- **Causal consistency** (cause-effect pairs are seen in order).
- **Eventual consistency** (replicas converge if no new writes).

People casually use "consistent" to mean any of these. **Be specific when you say it.**

### What "available" means in CAP

CAP's A is *every node* returns a successful response. A more useful notion in practice is "every *user-facing endpoint* returns a successful response," which lets you partition off some nodes and keep going.

## PACELC — the framing that's actually useful

Daniel Abadi extended CAP to PACELC:

- **If P** (network partition) — choose **A**vailability or **C**onsistency.
- **Else** (normal operation) — choose **L**atency or **C**onsistency.

The second clause is the one you face every day. **In normal operation, strongly-consistent reads cost latency** — they require coordination across replicas to confirm the read is fresh. Weak consistency lets each replica serve reads alone, which is much faster.

Classified examples:

| System | Failure mode | Daily mode |
|---|---|---|
| Dynamo / Cassandra (default) | PA (available under partition) | EL (low latency, weak consistency) |
| BigTable / HBase | PC (consistent under partition; tablet unavailable) | EC (consistent, higher latency) |
| MongoDB (default) | PA → tunable to PC | EL → tunable to EC |
| Spanner | PC | EC (consistent, accepts some latency) |
| MySQL with sync replication | PC | EC |
| MySQL with async replication | PA (writes accepted; reads stale) | EL |

The PACELC label tells you what to expect under both conditions.

## The consistency spectrum

Forget "consistent or not." Real systems sit on a spectrum:

```
STRONGER ←──────────────────────────────────────────── WEAKER

linearizable ▶ sequential ▶ causal ▶ read-your-writes ▶ monotonic-reads ▶ eventual
```

Pick the weakest model your application can tolerate. Each step toward "weaker" buys latency and availability.

### Linearizable

Single-copy illusion: writes appear instantaneous; every read sees the most recent committed write. **Use for**: payment ledgers, inventory counters that must never oversell, locks, leader-election.

### Sequential

All clients see operations in the same order, but that order needn't match real time. **Used by**: many traditional RDBMS replication setups.

### Causal

If write A causally precedes write B (e.g., A is a comment on B), every client sees A before B. Concurrent writes can be seen in any order. **Used by**: comment threads, social-graph updates where conversation order matters but global order doesn't.

### Read-your-writes

A user sees their own writes immediately, even if other users see them later. **Used by**: profile-edit pages, after-post timeline reads (you should always see your own tweet).

Implementation: route a user's reads to the same replica as their writes for some sticky window, or include a version token in the client.

### Monotonic reads

Once you've seen version N, you never see anything older. Useful with replica failover: prevents "going backwards in time" from a user perspective.

### Eventual

If writes stop, all replicas converge eventually. No guarantees mid-flight. **Used by**: like counts, view counts, DNS, S3 list-after-write.

### Bounded staleness

A weakening of linearizable: reads might be slightly stale, but not by more than X seconds or X writes. **Used by**: replicated read scaling in many SQL systems.

## Picking a consistency model in design

For each data type in your system, ask: *"What's the worst that happens if a read returns 10-second-old data?"*

- For a like count? Nothing.
- For an inventory count? You sell what doesn't exist.
- For a user profile? Slight UX confusion.
- For a financial balance? Lawsuit.

A useful pattern: **polyglot consistency** — different data types use different models, even within the same product.

- Accounts and balances → linearizable (Postgres or Spanner).
- Posts, comments → causal (Cassandra with quorum).
- Likes, views → eventual (Cassandra with default consistency).
- Search index → eventual + bounded staleness (Elasticsearch).

## Practical strong-consistency mechanisms

When you need linearizability, the implementations are:

- **Single leader + synchronous replication** — writes go to the leader, which propagates to followers before acking. Strong but slow; followers can fall behind.
- **Consensus protocols (Paxos / Raft / ZAB)** — quorum-based agreement on each operation. Used inside coordination services (Chubby, ZooKeeper, etcd) and consistent stores (Spanner, CockroachDB).
- **Quorum reads + writes** in leaderless systems — R + W > N gives the strong-read guarantee in a Dynamo-style cluster.
- **Distributed locks** (Chubby, ZooKeeper) for mutual exclusion — used carefully because lock timeouts can lead to split-brain.

Each of these adds latency. None scale to global span without sacrificing latency, which is why Spanner uses GPS+atomic clocks (TrueTime) to bound it.

## Practical eventual-consistency mechanisms

- **Async replication** — leader writes return when local commit is done; followers catch up asynchronously.
- **Last-write-wins (LWW)** — concurrent writes resolved by timestamp.
- **Vector clocks** — track causality; preserve concurrent versions for client-side merge.
- **CRDTs (Conflict-free Replicated Data Types)** — mathematically guaranteed convergence for specific operations (counters, sets, etc.).
- **Read repair + anti-entropy** — readers notice divergence and trigger repair; background processes (gossip, Merkle trees) heal slowly.

## Common pitfalls

- **"Eventual is fine"** without saying *how eventual*. 10 seconds? 10 minutes? Users wait differently.
- **Treating CAP as a choice you make at design time.** It's a choice you make during a partition — and partitions are rare. PACELC is more relevant most days.
- **Believing replicas are "in sync."** With async replication, they're always lagging; the question is by how much.
- **Conflating consistency with isolation.** Database isolation (read-committed, repeatable-read, serializable) is *within* a transaction; consistency is *across* nodes and *across* time. Don't say "we use serializable consistency."
- **Using strong consistency everywhere.** It's expensive. Use it only where business correctness demands it.
- **Believing your single-region Postgres has linearizability across reads.** Read replicas serve stale data; default reader-from-replica setups are eventual.

## What real systems pick

A spot-check of what defaults are in 2026:

| System | Default | Tunable to |
|---|---|---|
| Postgres (primary) | Linearizable for primary reads | n/a |
| Postgres (read replica) | Eventual / bounded staleness | sync replication = linearizable |
| MySQL (primary) | Linearizable | n/a |
| Cassandra | Eventual (CL=ONE) | LOCAL_QUORUM, QUORUM, EACH_QUORUM, ALL |
| DynamoDB | Eventual reads (default) | Strongly consistent reads (2× the cost) |
| MongoDB (default) | Linearizable in single replica set | n/a; sharded has tunable read concern |
| Redis (single instance) | Linearizable (no replicas to disagree) | n/a |
| Redis Cluster | Eventual under partition | n/a |
| Spanner | Linearizable globally | n/a (uses TrueTime) |
| CockroachDB | Linearizable | n/a (uses HLC + Raft) |
| Kafka | At-least-once → exactly-once with config | configurable per producer |
| S3 | Strong read-after-write (since 2020) | n/a |

## Summary

| Concept | One-liner |
|---|---|
| CAP | Under partition: pick C or A |
| PACELC | Under partition pick C or A; otherwise pick C or L |
| Linearizability | Single-copy illusion + real-time order |
| Eventual consistency | Replicas converge if writes stop |
| Quorum read/write | R + W > N → strong reads in leaderless |
| Default picks | Strong for money & inventory; eventual for likes & counts |

CAP is a useful trivia answer. PACELC is the daily lens. The real skill is **knowing the consistency model your data type demands** and picking the cheapest mechanism that delivers it.

See [Section 3.2 Consensus and Leader Election](../03_Distributed_Systems_Theory/02-consensus-and-leader-election.md) for the algorithms, and [Section 3.3 Time and Clocks](../03_Distributed_Systems_Theory/03-time-and-clocks.md) for how systems track ordering without a global clock.

Next: estimation — the arithmetic of system design.
