# 3.1 — Consistent Hashing

> Consistent hashing is the technique that lets you add or remove a node in a sharded cluster without remapping (almost) everything. It's behind Cassandra, DynamoDB, Riak, every modern CDN, and almost every distributed cache. If you understand it, you understand why "we just add a node" is true in good systems and a fire drill in bad ones.

## The problem it solves

Naive sharding uses `shard = hash(key) % N`. When N changes (e.g., add a 5th node to a 4-node cluster):

```
N=4:  hash("user:42") % 4 = 2  →  shard 2
N=5:  hash("user:42") % 5 = 1  →  shard 1
```

**About 80% of keys land on a different shard.** That means moving 80% of your data — an outage-class operation.

Consistent hashing solves this: adding or removing a node moves only ~1/N of the keys.

## The hash ring

Imagine the hash output space (e.g., 0 to 2^32 - 1) arranged in a circle:

```
                 0
               .....
            .         .
         .               .
       .                   .
      .                     .
       .                   .
         .               .
            .         .
               .....
              2^32 - 1
```

Both **nodes** and **keys** are hashed onto this ring.

- Hash each node's identifier (IP, name) → a position on the ring.
- Hash each key → a position on the ring.
- To find the node responsible for a key: walk clockwise from the key's position until you hit a node. That's the owner.

```
        key1 → walk clockwise → Node A
        key2 → walk clockwise → Node B
        key3 → walk clockwise → Node C
```

### Adding a node

Hash the new node D onto the ring. It sits between two existing nodes. **Only the keys between D and its clockwise neighbour** move from that neighbour to D. Everyone else's mapping is unchanged.

```
Before: A → B → C
        keys between A and B → owned by B
        keys between B and C → owned by C
        keys between C and A → owned by A

Add D between B and C:
        keys between A and B → still owned by B (no change)
        keys between B and D → moved from C to D
        keys between D and C → still owned by C (no change)
        keys between C and A → still owned by A (no change)
```

Roughly 1/N of the keyspace moved. Done.

### Removing a node

Same logic in reverse: the keys owned by the removed node are taken over by its clockwise neighbour. Only 1/N of keys move.

## The load-balance problem

With M nodes randomly placed on a ring, the load per node varies. Some nodes own 5% of the ring; others own 25%. **The variance grows with how few nodes there are.**

Three node mappings might look like:

```
A owns 20% of the ring  (slightly under-loaded)
B owns 50% of the ring  (very over-loaded)
C owns 30% of the ring  (slightly over-loaded)
```

Real production data shows this is normal with raw consistent hashing. We need to fix it.

## Virtual nodes (vnodes)

Instead of mapping each physical node to **one** position, map it to **many**. Hash `nodeA-0`, `nodeA-1`, ..., `nodeA-100` → 100 ring positions.

With 100 vnodes per physical node, the ring has 3 × 100 = 300 positions for 3 nodes. The variance falls dramatically; each node owns ~33% of the ring with small noise.

Cassandra uses 256 vnodes per node by default. DynamoDB uses similar internally.

Vnodes also help with **heterogeneous nodes**: give a 2× larger node 2× the vnodes, and it naturally gets 2× the data.

## Real-system implementations

- **Cassandra**: 256 vnodes per physical node; partition key hashed via Murmur3.
- **DynamoDB**: managed; AWS hides the ring but uses a similar scheme.
- **Riak**: 64 vnodes per physical node; ring is a fixed power of 2.
- **Memcached client libraries** (ketama, mc-router): each client hashes the same way; data lives on each Memcached node based on the hash; no central coordination.
- **HAProxy / Envoy** consistent-hash LB algorithm — load balance to the same backend for the same key (sticky-by-key without state).
- **CDNs**: route the same URL to the same cache node so cache hit rate is high.

## Use cases beyond databases

Consistent hashing isn't just for storage. Wherever you have "many clients, many backends, want each key on a predictable backend without coordination":

- **Distributed caches** (Memcached, Redis Cluster).
- **CDN object routing** (URL → edge cache server).
- **Load balancers** with affinity (user_id → backend, so per-user state is local).
- **Sharded queues** (Kafka uses partitions, not consistent hashing per se, but the spirit is the same).
- **Session affinity** without sticky-by-cookie.

## Picking a hash function

The hash function must:
- Spread input uniformly.
- Be fast.
- Be deterministic across clients (everyone agrees on the same node for the same key).

Don't need cryptographic strength (adversarial input isn't typically the concern). Use:

- **MurmurHash3** — the gold standard for non-cryptographic uniformity and speed.
- **xxHash** — even faster, similar uniformity.
- **CityHash / FarmHash** — Google's offerings.

Avoid:
- `hashCode()` from Java's `Object` (or equivalent) — not uniform.
- MD5 / SHA — slow; cryptographic strength wasted.

## Bounded-load consistent hashing

Even with vnodes, a sudden surge of requests for one key can overload the responsible node. **Bounded-load consistent hashing** (Mirrokni et al, 2017) caps each node's load at a configurable factor; excess load spills over to the next node clockwise.

Used by Google's gRPC load balancer, Envoy's consistent-hash with bounded load. Effective for caches where you'd rather double-cache than crash a node.

## Failures and re-balancing

When a node fails:

- Its keys' next clockwise neighbour takes over.
- The neighbour briefly handles 2× its normal load.
- Background process re-replicates the failed node's data to its replicas (in storage systems with replication factor > 1).

When a node is added:

- Hashed onto the ring.
- Pulls "its" keys from neighbours (stream the data).
- Once caught up, joins the production rotation.

Cassandra streams data over hours during a node-join; reads/writes continue normally throughout.

## Common pitfalls

- **Not using vnodes.** Variance kills you.
- **Inconsistent hash function across clients.** One client uses MurmurHash, another uses xxHash; they each pick different backends. Pick one and stick to it.
- **Tiny ring (uint32 vs uint64).** Collisions when ring is small relative to number of vnodes.
- **Hashing user-controlled data without sanitization.** Trillion unique keys for IPv6 addresses can saturate metadata.
- **Adding a node without bandwidth headroom.** Re-streaming data costs network; if production is at 95% utilisation, the rebalance kills latency.
- **Forgetting replication topology.** Consistent hashing picks the *primary*; replicas sit at the next k positions clockwise. Replica placement must respect fault domains (don't put all 3 replicas in the same AZ).

## Worked example: Cassandra placement

Cassandra uses consistent hashing + virtual nodes + replica selection:

1. Each row's partition key is hashed (Murmur3 → 64-bit token).
2. The token falls in some range owned by some vnode.
3. The vnode's owning physical node is the **primary replica**.
4. The next RF-1 vnodes clockwise hold the other replicas (skipping vnodes on the same physical node to spread across machines, and optionally across racks/DCs).

So with RF=3 and 6 physical nodes (each owning many vnodes), each row has 3 distinct physical replicas, spread by topology rules.

## A toy implementation

For interview purposes, you might draw:

```python
class ConsistentHashRing:
    def __init__(self, nodes, vnodes_per_node=256):
        self.ring = {}                  # token -> node
        self.sorted_tokens = []         # sorted list for bisect
        for node in nodes:
            for i in range(vnodes_per_node):
                token = hash(f"{node}-{i}")
                self.ring[token] = node
                self.sorted_tokens.append(token)
        self.sorted_tokens.sort()

    def get_node(self, key):
        token = hash(key)
        # bisect to find first ring token >= token
        idx = bisect_left(self.sorted_tokens, token)
        if idx == len(self.sorted_tokens):
            idx = 0
        return self.ring[self.sorted_tokens[idx]]

    def add_node(self, node, vnodes_per_node=256):
        for i in range(vnodes_per_node):
            token = hash(f"{node}-{i}")
            self.ring[token] = node
            insort(self.sorted_tokens, token)
        # …trigger data migration for affected ranges

    def remove_node(self, node):
        # remove all of node's tokens; affected ranges' data moves to clockwise neighbour
        ...
```

## Summary

| Concept | Default |
|---|---|
| Mapping | Hash both keys and nodes to a ring |
| Lookup | Walk clockwise from key to first node |
| Add node | Moves ~1/N of keys; no global remap |
| Variance | Fix with virtual nodes (~100-256 per physical) |
| Hash function | MurmurHash3 or xxHash |
| Replicas | Next k vnodes clockwise, respecting fault domains |
| Bounded load | Cap per-node; spill to next clockwise |

Consistent hashing is one of the highest-leverage ideas in distributed systems. **Always design as if you'll need to add or remove nodes.** The few lines of extra code, and the choice of a partitioning library that supports it, pays back the first time you need to rebalance.

Next: consensus and leader election.
