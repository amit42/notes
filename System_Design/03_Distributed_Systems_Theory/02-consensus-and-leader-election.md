# 3.2 — Consensus, Quorum, and Leader Election

> Consensus is how a set of distributed nodes agree on a single value even when some of them fail or messages are dropped. It's the bedrock under every system that claims "strong consistency at scale" — Spanner, etcd, ZooKeeper, Kafka's controller, every distributed lock. This chapter sketches Paxos and Raft at the level you need for system design, then covers quorums and the practical role of coordination services like Chubby / ZooKeeper / etcd.

## Why this is hard

The FLP impossibility result (Fischer, Lynch, Paterson, 1985) proved that *no consensus algorithm can guarantee progress in a fully asynchronous network with even one faulty process*. In practice this means: every real consensus algorithm makes assumptions (synchronous-enough network, eventually-stable leader, partial synchrony) and may fail to make progress during pathological conditions.

You don't reinvent consensus. You **use a service that implements it**.

## The consensus problem, stated

A set of N nodes wants to agree on a value (or a sequence of values). Each node may propose a value. The protocol guarantees:

- **Agreement**: all non-faulty nodes decide on the same value.
- **Validity**: the decided value was proposed by some node.
- **Termination**: every non-faulty node eventually decides.

Real algorithms (Paxos, Raft, Multi-Paxos, ZAB) provide these guarantees under failure assumptions (typically: less than half the nodes fail, network is reliable enough, etc.).

## Quorums — the cheap form of consensus

Before diving into Paxos, the simple primitive: **quorum**.

A **quorum** is the minimum number of nodes that must agree for an operation to succeed. The magic is in the math: if any two quorums must overlap by at least one node, you have safety.

For N nodes, **majority quorum = ⌊N/2⌋ + 1**:

- N = 3 → quorum 2.
- N = 5 → quorum 3.
- N = 7 → quorum 4.

This is why consensus clusters always have **odd** node counts — you tolerate ⌊N/2⌋ failures.

In Dynamo-style systems:
- **R + W > N** guarantees overlap between read and write quorums → strong read for already-committed writes.
- **W > N/2** prevents split-brain writes.

Quorum gives you a lot of safety without the full machinery of Paxos. It's the basis for Dynamo, Cassandra, leaderless replication.

## Paxos — the canonical algorithm

Leslie Lamport, 1989. Paxos is notoriously hard to understand from the original paper. The intuition:

```
Roles:
- Proposer: wants to get a value chosen.
- Acceptor: votes on proposals.
- Learner: learns the chosen value.
(In practice, every node plays all three roles.)

Two-phase protocol:
1. Prepare phase
   Proposer picks a number n, sends Prepare(n) to a quorum of acceptors.
   Each acceptor replies "OK" if it hasn't seen a higher n, else rejects.

2. Accept phase
   If a quorum replied OK, proposer picks a value (its own, or any previously-promised one),
   sends Accept(n, value) to acceptors.
   Acceptors that haven't promised higher n acknowledge.
   When a quorum acks, the value is chosen.
```

That's "Basic Paxos" — one value. For real systems, you want a **sequence** of values (a log of operations). That's **Multi-Paxos**: stabilise a leader who proposes for a long run of consecutive slots.

Practical implementations include Google's Chubby (Multi-Paxos), MongoDB (older versions used a Paxos variant), and various academic libraries. Most teams use a higher-level coordination service rather than implementing Paxos directly.

## Raft — Paxos for humans

Raft (Ongaro & Ousterhout, 2014) is logically equivalent to Paxos but designed for understandability. The mental model:

```
Three roles at any moment:
- Leader: one node accepts client writes; proposes log entries.
- Follower: passively accepts entries from leader.
- Candidate: trying to become leader during an election.

Three sub-problems:
1. Leader election (start, leader-failure)
2. Log replication (leader → followers; majority commit)
3. Safety (log entries can't be lost or reordered)
```

### Leader election

Followers run a randomised timer. If no heartbeat from leader, become candidate; ask for votes. Receive majority → become leader. Send heartbeats to followers to maintain leadership.

Term number prevents stale leaders: each election bumps the term; old leaders that come back see they're outdated and step down.

### Log replication

Leader appends entries to its log; sends to followers. Once a majority has the entry, it's **committed**. Leader tells followers; followers apply to their state machine.

If followers are behind, leader sends earlier entries until they catch up.

### Why Raft for system design

- **etcd** (the Kubernetes data store) uses Raft.
- **Consul** uses Raft.
- **CockroachDB**, **TiKV** use Raft per range.
- **MongoDB** (recent versions) uses a Raft variant.

If a system says "Raft-based" you can assume: linearizable writes through the leader, strong reads from the leader (or sequence-checked reads from followers), tolerates ⌊N/2⌋ failures.

## ZAB — ZooKeeper's flavour

ZooKeeper Atomic Broadcast (ZAB) predates Raft and is similar in spirit. Used by Apache ZooKeeper and older Kafka. Newer Kafka (KRaft, since 3.0) replaces ZooKeeper with Raft.

## Leader election in practice

Leader election shows up in many guises:

| System | What's elected |
|---|---|
| Raft cluster | The replication leader |
| Kafka | Controller broker (manages topic-partition leaders) |
| Postgres / MySQL HA | Primary; via Patroni, Stolon, or cloud-managed |
| Kubernetes controllers | Leading replica via Lease object (under-the-hood Raft via etcd) |
| Distributed cron | Which worker runs the job |
| Sharded data | Per-shard primary |

The common pattern: use a **coordination service** (etcd, ZooKeeper, Chubby) to hold a "lock" or "lease" representing leadership. Whoever holds the lease is the leader. Lease has a TTL; if the leader dies, the lease expires and someone else takes over.

## Coordination services: Chubby, ZooKeeper, etcd

These are tiny services (5 nodes is typical) that solve the consensus / coordination problem **once**, so the rest of your system doesn't have to.

What they provide:

- **Atomic compare-and-swap** on small keys (configurations, leader identity).
- **Leases** (TTL-bound holds).
- **Watches** (notify on change).
- **Hierarchical namespace** (like a filesystem).

What real systems use them for:

- **Service discovery** — services register, clients watch.
- **Leader election** — atomic create-if-not-exists on a lease key.
- **Configuration** — distributed config that all nodes watch.
- **Distributed locks** — for cross-process coordination.
- **Metadata storage** — small, infrequently-changing state.

Default picks:

| Need | Default |
|---|---|
| Kubernetes-native | etcd (built-in) |
| Java ecosystem | ZooKeeper |
| HashiCorp stack | Consul |
| Google internal | Chubby |

These are all *very* similar from a system-design perspective. Each implements consensus internally; each gives you a small set of primitives.

## What you should *never* do

- **Use a distributed lock for performance.** Coordination services are slow per-op (1-10 ms). Don't use a Chubby lock on every request. Use them for *control plane* operations: leader election, schema migrations, deployment coordination.
- **Use a coordination service as a database.** Chubby docs are explicit: small files, infrequent updates. A few MB of data, not GB.
- **Replicate critical data via a 3-node Raft cluster.** Use a real database (Spanner, CockroachDB, Postgres + replication) for data; use Raft-via-coordination-service for *metadata*.

## Distributed locks — the right way

If you really do need a lock:

```
1. Acquire lock with a lease (TTL = 30 s).
2. Get a fencing token (monotonically increasing).
3. Do your work.
4. Any DB write includes the fencing token; rejected if a higher token has already written.
5. Release lock (or let the lease expire).
```

**Fencing tokens** prevent the classic distributed-lock bug: process A holds the lock, GC-pauses for 60 s, lease expires, process B takes the lock and does work, then process A wakes up and finishes its work (now with no lock!). Without fencing, A's late write corrupts B's work. With fencing, A's write has token N but the DB has already seen token N+1; A's write is rejected.

Read Martin Kleppmann's "How to do distributed locking" for the depth.

## Failure detector primitives

Consensus protocols depend on **failure detectors** — knowing when a node is dead. Real systems use:

- **Heartbeats**: nodes send "I'm alive" every X seconds; missing K consecutive = dead.
- **Gossip-based** ([3.4](./04-gossip-and-failure-detection.md)): nodes exchange views; consensus emerges.
- **Phi-accrual failure detector**: probabilistic; gives a suspicion score that adapts to network conditions.

In an interview, you don't need to choose a specific failure detector. Just acknowledge: detection is imperfect (slow nodes look dead; dead nodes can appear alive briefly), which is why protocols use leases with bounded TTLs.

## CAP and consensus

Consensus protocols are **CP**: under a network partition, the minority side blocks (can't form a quorum), so the system loses **availability** to preserve **consistency**.

```
5-node Raft cluster.
Network partitions into {A, B} and {C, D, E}.

{A, B}: 2 nodes — no quorum. Block all writes (CP behavior).
{C, D, E}: 3 nodes — quorum. Elects a new leader; continues accepting writes.

Once the partition heals, A and B catch up.
```

For a 3-node cluster, a single-node partition means 2 nodes form a quorum and continue. A 2-node partition (network split clean down the middle) means *neither side has a quorum*; both block. This is why you use **odd numbers** of nodes.

## Common pitfalls

- **2 nodes for "high availability."** Two nodes can't form a quorum; you have *worse* availability than one (any failure leaves you stuck without a quorum). Use 3 or 5.
- **5 nodes spread across 2 DCs (3+2).** If you lose the 3-node DC, the 2-node side can't form a quorum. Always: an odd split across an odd number of DCs (3 DCs with 1 or 2 each).
- **Using a distributed lock without fencing.** Sleeping process scenario corrupts data.
- **Trying to implement Raft yourself.** Don't. Use a library / service.
- **Raft cluster running on slow disks.** Each log append requires fsync; slow disk = slow consensus.
- **Confusing consensus latency with replication latency.** Consensus *adds* latency over local commit; in many systems this is 1-10 ms per write. Tolerable for most things, not for high-frequency trading.
- **Stale reads from followers.** Reading from a follower without checking the term/index can return data older than the latest committed.

## Real-system snapshots

- **Spanner**: Paxos per replica group (typically 5 replicas across zones). Strong consistency globally via TrueTime + Paxos.
- **etcd**: 3 or 5-node Raft. Stores K8s state, leader leases.
- **Kafka KRaft**: ~5-node Raft cluster (controllers). Replaces ZooKeeper.
- **CockroachDB / TiKV**: Raft per range (a range is a contiguous slice of the keyspace). Hundreds of Raft groups per cluster.
- **Chubby**: 5-node Multi-Paxos (the Google original).
- **ZooKeeper**: 5-node ZAB.

## Summary

| Concept | What it gives you |
|---|---|
| Quorum (R + W > N) | Strong reads in leaderless replicated stores |
| Paxos / Raft | Linearizable log replication |
| Leader election via lease | One node "in charge" with safe failover |
| Coordination service | Outsource consensus to a small dedicated cluster |
| Fencing tokens | Safe distributed locks |
| Cluster size | Odd; 3 for small, 5 for production HA |

You don't implement consensus. You **understand what it costs** — latency overhead on every operation, the need for quorums, the unavailability of minority partitions — and you **pick a service that gives it to you** (etcd, ZooKeeper, Spanner, etc.).

Next: time, clocks, and how to reason about ordering across machines that disagree on what time it is.
