# 3.4 — Gossip, Failure Detection, Merkle Trees

> A 100-node cluster can't have every node ping every other — that's O(N²) messages. Instead, distributed systems use **gossip protocols** for cluster state and **Merkle trees** for anti-entropy repair. Both let large clusters maintain consistent membership and data without central coordination.

## The membership problem

A cluster has nodes coming and going (joins, departures, failures, recoveries). Every node needs an approximately-current view: who's in the cluster, who's alive, what's their state.

Two extremes:
- **Centralised** — a coordination service (ZK, etcd) tracks all nodes; every node watches it. Simple but the coordination service must handle every membership change.
- **Decentralised** — nodes share state with each other directly. Scales beyond what a central service can handle.

Gossip is the decentralised approach.

## How gossip works

Each node periodically picks one (or a few) random peer(s) and exchanges state:

```
Every T seconds, node A:
  pick random peer B
  send A's current view of cluster state to B
  B replies with its view
  both nodes merge their views
```

A piece of information **spreads exponentially** — round 1: known to 2 nodes. Round 2: 4. Round N: 2^N (up to cluster size). For a 1000-node cluster, full propagation in ~10 rounds.

If gossip happens once per second, the whole cluster knows about a new node or a failure within ~10 seconds.

### What gets gossiped

- **Membership**: who's a member, who's not.
- **State**: each node's reported status (alive, suspect, dead, joining, leaving).
- **Heartbeats**: implicit through gossip exchanges; nodes that don't gossip back are suspect.
- **Light metadata**: schema versions, leader hints, tokens (in Cassandra).

Don't gossip large state. Gossip is for small, frequently-changing metadata. Use a separate channel (replication, anti-entropy) for actual data.

## Failure detection

Two mechanisms in real gossip systems:

### Direct heartbeat

If A hasn't heard from B in K seconds, mark B as **suspect**. After more time, mark **dead**.

Simple but binary — and slow nodes (GC pauses, network blips) get classified as dead.

### Phi-accrual failure detector

Instead of "dead / alive," produce a continuous **suspicion level** that adapts to network conditions:

```
phi = -log10(P(heartbeat hasn't arrived))
```

Tunable threshold: phi=8 means "very confident this node is down." Different services can pick their own thresholds.

Used in Cassandra, Akka. Avoids false-positive failure decisions on transient network blips.

### Gossip-based detection

Gossip natively detects failure: if N rounds pass without hearing from B (directly or indirectly through gossip from C who heard from B), assume B is dead.

In Cassandra's Gossiper, each node maintains for each peer: heartbeat counter, generation number, application state. Lagging counters → suspect.

## Anti-entropy and Merkle trees

Replicated systems drift apart: a write goes to 3 replicas, but one replica missed it (network blip). Read-time quorum catches some of this, but **background repair** (anti-entropy) heals slow drift.

The brute force: compare every key on every replica. For a billion keys, infeasible.

**Merkle trees** make it logarithmic:

```
1. Hash every key-value pair → leaves of a binary tree.
2. Each internal node = hash of its two children.
3. The root is a single hash of the whole dataset.

To compare two replicas:
  compare root hashes.
  if equal → done; replicas match.
  if different → recurse into children.
  at each level, you find the diverging subtree.

For 1 billion keys, only ~30 hash comparisons to find divergent ranges.
```

Anti-entropy then **streams only the diverging ranges** between replicas to repair.

Used in:
- **Dynamo / Cassandra**: Merkle trees for repair.
- **Riak**: same.
- **Bittorrent**: file-sync uses Merkle trees.
- **Git**: every commit is a Merkle tree hash.
- **Blockchains**: trivially.

## Read repair

A complementary cheap repair: when a reader queries multiple replicas and they disagree, fix on the spot. The reader sees that replica A returned value v1 and replica B returned v2; pick the latest (LWW / vector clock); write the winner back to the lagging replica.

Read repair handles divergence in the **read path** at zero extra cost. Merkle-tree repair handles divergence in **rarely-read** keys at periodic intervals.

## Gossip in real systems

### Cassandra's Gossiper

- Runs once per second.
- Each node picks 1-3 random peers per round.
- Exchanges `EndpointState` for each known node:
  - `HeartBeatState` (generation, version)
  - `ApplicationState` (status, schema version, load, etc.)
- Phi-accrual failure detection on top.

Result: 100-node Cassandra cluster knows about a join/leave within ~10 s.

### Dynamo

Same idea, slightly different details. Dynamo uses gossip for membership and for sharing the partition-to-node mapping.

### Consul

Uses SWIM gossip protocol — more efficient failure detection than naive heartbeats. Each node pings a random peer; if no reply, asks K *other* random peers to ping it indirectly. Robust to transient network issues.

### Serf, Hashicorp's framework

Pure-gossip cluster membership library used by Consul, Nomad. SWIM-based.

### Bitcoin and crypto

Block and transaction announcements propagate via gossip across the peer network.

## When to use centralised vs gossip

| Scale | Default |
|---|---|
| ≤ 10 nodes | Centralised (etcd / ZK). Operationally simpler. |
| 10-100 nodes | Either works. Centralised easier; gossip more decoupled. |
| 100-1000 nodes | Gossip starts to win. Centralised becomes a bottleneck. |
| 1000+ nodes | Gossip is the only option that scales. |

If you're using K8s, you implicitly use etcd (centralised). If you're running Cassandra at scale, you implicitly use gossip. Most modern stacks have both layered — K8s manages pods (centralised), Cassandra inside manages its own membership (gossip).

## Designing your own gossip — usually don't

Pre-built libraries (Hashicorp's memberlist / Serf, Akka Cluster) save months. **Use one** unless you have a specific reason to roll your own.

## Common pitfalls

- **Gossiping too much.** Each round is bandwidth; with 1000 nodes and large state, you saturate links.
- **Gossiping too slow.** Failures detected too late; clients hammer dead nodes.
- **No failure-detection threshold tuning.** Cluster oscillates between "alive" and "dead" during normal load spikes.
- **Conflating gossip with data replication.** Gossip is for *metadata*. Use a real replication path for data.
- **Asymmetric peer connections.** A can see B but not vice versa (firewall asymmetry); gossip can mark A or B suspect depending on direction.
- **No anti-entropy.** Reads see divergence; quorum hides it sometimes; eventually drift gets bad enough that even quorum doesn't agree. Schedule repair.
- **Merkle tree built for every read.** Build it incrementally / periodically; rebuilding is expensive.

## A worked timeline

100-node Cassandra cluster. Node 73 dies at T=0.

- T=0 to T=1: node 73 still appears alive (last heartbeat fresh).
- T=1: phi rises as missed gossip rounds accumulate.
- T=~3-5: phi crosses threshold; node marked **down** on some nodes.
- T=~10: cluster-wide consensus on 73-is-down via gossip propagation.
- T=10+: queries that would have gone to 73 now skip it; hinted handoff stores intended writes for 73.
- T=∞: when 73 comes back, hinted handoff replays buffered writes; Merkle tree repair fills in anything else missed.

Total convergence: ~10 s. Total impact on availability: a few queries to 73 in the first 3 s might time out; clients retry to the next replica.

## Summary

| Concept | One-liner |
|---|---|
| Gossip | Decentralised propagation; O(log N) rounds to full spread |
| Heartbeats | Per-node alive signal |
| Phi-accrual | Adaptive failure detector; produces continuous suspicion score |
| Anti-entropy | Background repair |
| Merkle tree | Logarithmic diff detection for large keyspaces |
| Read repair | Fix divergence on reads; near-free |
| Use centralised | Up to ~100 nodes |
| Use gossip | Beyond ~100 nodes; or when you want full decentralisation |

Gossip is the wallpaper that holds large clusters together. Read repair + Merkle trees are how Dynamo-style systems achieve eventual consistency without dropping data. You won't implement these; you should recognise them in your design and call them out — particularly when explaining why a Cassandra-style cluster scales to thousands of nodes without a central bottleneck.

Next: Bloom filters and probabilistic data structures.
