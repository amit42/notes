# 2.4 — Replication and Redundancy

> Replication keeps multiple copies of data, both for fault tolerance and for read scaling. It's the engine behind nearly every "highly available" claim, and the source of nearly every "stale data" surprise. This chapter covers the three main replication topologies, how they handle failover, and the trade-offs you must make about replica lag.

## Why replicate

Two distinct reasons people lump together:

1. **Availability / durability** — if one copy dies, another survives. Single-AZ blast survives an AZ outage; multi-region survives a regional outage.
2. **Read scaling** — multiple read-only replicas absorb read traffic that a single primary couldn't handle.

These are different requirements with different replication settings:
- Availability needs **synchronous-enough** replication (a write isn't durable until N copies have it).
- Read scaling tolerates **asynchronous** replication (cheap; replicas catch up later; staleness is OK).

You can have both. You can't have both cheaply.

## The three topologies

### Single-leader (primary-replica)

```
Writes ─► Primary ─► (replication) ─► Replica 1
                                    ─► Replica 2
                                    ─► Replica 3
Reads ─► any (or routed to primary for strong consistency)
```

- **One primary** accepts all writes.
- **Followers** apply the primary's changes; serve reads.
- On primary failure, a follower is promoted.

Used by: Postgres, MySQL, MongoDB (default), Redis Sentinel, many SQL setups in production.

Strengths: simple, transactionally consistent on primary, well-understood.
Weaknesses: primary is a bottleneck for writes; failover has a gap; followers lag.

### Multi-leader (multi-primary)

```
Writes ─► Primary A ◄──► Primary B ◄──► Primary C
              ▲            ▲              ▲
              └── conflict resolution ────┘
```

- **Multiple primaries** accept writes; each replicates to others.
- Conflict resolution is required (LWW, CRDTs, application logic).

Used by: multi-region active-active deployments, CRDTs, some MySQL/MariaDB clusters with care.

Strengths: writes available in every region; low write latency from any region.
Weaknesses: conflicts. Always conflicts. Even with timestamps, application semantics may need merging.

### Leaderless

```
Clients ─► any node accepts both reads and writes
        ─► node replicates to N peers
        ─► reads quorum from W of N
```

- **Any node accepts a write**; it propagates to N replicas.
- **Reads** query a quorum (R nodes) and merge.
- Strong reads need R + W > N.

Used by: Dynamo, Cassandra, Riak.

Strengths: no leader to fail; high availability; tuned consistency per-query.
Weaknesses: read-repair and anti-entropy add complexity; conflict resolution at read time.

## Synchronous vs asynchronous replication

| Mode | Write returns when | Pros | Cons |
|---|---|---|---|
| **Synchronous** | After all replicas commit | Zero data loss if primary fails | Slow writes; primary blocks on slow follower |
| **Async** | After primary commits | Fast writes | Data loss possible if primary fails before propagation |
| **Semi-sync** | After ≥1 replica commits | Bounded data loss with reasonable latency | More complex |

**Default**: semi-synchronous. The standard real-world setup is "ack the write once the primary and one replica have it." Postgres calls this synchronous_commit; MySQL calls this semi-sync replication.

Tune higher (commit waits for 2+ replicas) for stronger durability; tune lower (async-only) for higher write throughput when you can tolerate occasional data loss.

## Replica lag — the silent killer

Async replicas lag the primary. Typically 1-100 ms, but on heavy writes can grow to seconds or minutes. Implications:

- **Read-after-write inconsistency**: user posts; reads from replica; doesn't see their post.
- **Monotonic-reads violation**: replica A then replica B → user sees the world go backwards in time.
- **Cross-table dependencies**: row in table A references row in table B; B's row hasn't replicated yet.

Mitigations:

- **Read your writes**: route this user's reads to primary for a window after a write; or include a version token and force the replica to catch up.
- **Sticky-replica**: all of a user's reads in a session go to the same replica.
- **Tunable consistency**: explicit "give me a primary read" or "I'll accept N-second-stale data" per query (DynamoDB, Cassandra).

In Cassandra, R + W > N solves this at the cluster level: any quorum read sees any committed write.

## Failover

When the primary dies, you need to promote a replica. The mechanics:

1. **Detect** failure (heartbeat timeout; usually 5-30 s).
2. **Decide** which replica becomes primary (lowest lag, or pre-configured priority).
3. **Promote** the replica; redirect clients.
4. **Catch up** the old primary when it returns (now as a replica).

Things that go wrong:

- **Split-brain**: old primary thinks it's still primary; new primary is also primary. Writes diverge.
  - Mitigation: STONITH ("Shoot The Other Node In The Head") — fencing tokens.
- **Data loss**: writes acked by old primary but not replicated when it failed are lost.
  - Mitigation: synchronous replication; bounded by `synchronous_commit`.
- **Failover takes too long**: 5 minutes of write outage.
  - Mitigation: automated tooling (Patroni for Postgres, Orchestrator for MySQL).
- **Inconsistent cutover**: clients still write to old primary; reads go to new. Use clear leadership tokens.

**Default**: use the managed-database failover from your cloud provider (RDS, Cloud SQL, Aurora). Self-hosted failover is a project that takes 6 months and never works as well as you hope.

## Quorums in leaderless systems

In Dynamo / Cassandra:

- **N** = replication factor (e.g., 3).
- **W** = number of replicas that must acknowledge a write.
- **R** = number of replicas that must respond to a read.

```
R + W > N  →  strong read (you'll see any committed write)
W = 1, R = N → fast write, slow strong read
W = N, R = 1 → slow write, fast strong read
W = 1, R = 1 → fast everything, eventual consistency
W = quorum, R = quorum → balanced; the default
```

Common picks:
- **W=ALL, R=ONE** — for read-heavy data where stale-read is unacceptable.
- **W=QUORUM, R=QUORUM** — default; balanced.
- **W=ONE, R=ONE** — analytics, telemetry; cheap; eventual.

Each replica that fails affects W differently than R: if W=3 and one replica is down, writes block; if you also have W=QUORUM=2, writes continue.

## Cross-region replication

Once you replicate across continents:

- **Latency** explodes. A round-trip to another continent is 100-200 ms. Synchronous writes across regions are impractical for user-facing services.
- **Async by default** between regions. Each region has a primary; writes propagate eventually.
- **Tier-1 services** (Spanner, CockroachDB) use TrueTime / HLC + Paxos / Raft to get cross-region strong consistency at the cost of latency.

Most consumer products run a **regional primary with async replication to other regions** — region A serves users near it; reads in region B may be 100 ms stale; only write-heavy users see the difference.

## Replication for fault domains

When placing replicas, think about *fault domains* — what fails together:

```
worst:    all 3 replicas on the same rack
OK:       3 replicas spread across racks in one DC
good:     3 replicas across availability zones in one region
best:     3 replicas across regions (durability) + 3 within region (latency)
```

A "3-replica" Cassandra cluster across a single AZ loses everything when the AZ fails. Spread.

## Replication topology in real systems

| System | Topology | Sync mode | Failover |
|---|---|---|---|
| **Postgres** | Single-leader | Sync / semi-sync / async | Patroni / cloud-managed |
| **MySQL** | Single-leader (Group Replication for multi) | Semi-sync default | Orchestrator / MHA / cloud-managed |
| **MongoDB** | Single-leader (replica set) | Configurable; semi-sync default | Built-in elections |
| **Cassandra** | Leaderless | Tunable per request | None needed; just removes node |
| **DynamoDB** | Leaderless (managed) | AWS-managed | Transparent |
| **Redis Sentinel** | Single-leader | Async only | Sentinel-managed |
| **Redis Cluster** | Leaderless + sharding | Async | Built-in |
| **Kafka** | Per-partition leader | Configurable acks; ISR-based | Controller-managed |
| **Spanner** | Per-shard Paxos group | Sync within Paxos group | Transparent |
| **HDFS** | Single NameNode (now HA pair) | Sync log | ZK-based HA |
| **GFS** | Single master, chunkservers replicate data | Sync at write time | Master re-election |

## When *not* to replicate

- **Ephemeral data** — caches, session stores you can rebuild. Replication adds latency and cost; the data is already designed to disappear.
- **Read-only data** — replicate to a static hosting target (CDN) instead of a live replica.
- **Single-tenant low-stakes apps** — backups + restore are cheaper than a HA setup.
- **Anywhere your durability budget exceeds your operational competence**. A complex HA setup that nobody understands fails more often than a simple single-node + nightly backup. Buy what you can operate.

## Common pitfalls

- **Confusing replication with backups.** A replica is corrupted is also a backup that's corrupted. Take real snapshots.
- **Not testing failover.** Failover that's never been triggered will fail when triggered.
- **Reading from replicas without thinking about lag.** Causes intermittent "where did my post go?" bugs.
- **Cross-region sync writes.** 150 ms write latency turns into 500 ms with retries; users see a slow site.
- **Forgetting to monitor replica lag.** A replica 30 minutes behind is a different system; you'll be surprised.
- **Asymmetric replicas.** Smaller-spec replicas can't keep up under primary load.
- **Two primaries with no conflict resolution.** Multi-leader without thinking through conflicts = lost data.

## Summary

| Question | Default |
|---|---|
| Topology? | Single-leader with N async followers |
| Sync mode? | Semi-sync (primary + 1 follower commit) |
| Failover? | Managed by your DB provider; automated tooling if self-hosted |
| Replica reads? | Yes for scale; "read-your-writes" routed to primary |
| Quorum? | W=QUORUM, R=QUORUM for leaderless |
| Cross-region? | Async between regions; sync within |
| Backups? | Distinct from replicas; always |

Replication buys you availability, durability, and read scaling — at the cost of latency, complexity, and "why is this stale?" debugging. **Treat replica lag as a first-class concern**: monitor it, alert on it, route around it.

See [3.2 Consensus and Leader Election](../03_Distributed_Systems_Theory/02-consensus-and-leader-election.md) for how strongly-consistent replication works under the hood.

Next: indexes — how databases find the row you need.
