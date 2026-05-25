# 3.3 — Vector Clocks, Time, and Conflicts

> In a distributed system, no two machines agree on what time it is. NTP sync gives you milliseconds of agreement at best; clocks drift, jump backwards, and lie. This chapter covers what real systems use instead — Lamport timestamps, vector clocks, hybrid logical clocks — and how they handle write conflicts.

## The problem

You have replica A and replica B. Both accept a write to the same key:

- 10:00:00.500 — A writes `value = "Alice"`
- 10:00:00.501 — B writes `value = "Bob"`

Which wins? "The later one." But A and B have different clocks. Even with NTP, they could disagree by tens of milliseconds. Even worse, A might *think* its write came later when in fact it came first.

Worse still: clocks can go *backwards*. NTP can step a clock backwards by seconds to correct drift. Two writes from the same machine in sequence might have timestamps `10:00:00.500`, `10:00:00.498`.

You can't rely on wall-clock time. You need a logical notion of "happened before."

## Lamport timestamps

Leslie Lamport, 1978. The simplest logical clock.

```
Each process maintains a counter L.

On any local event:      L = L + 1
On send message:         L = L + 1; send (msg, L)
On receive message:      L = max(local L, received L) + 1
```

Properties:
- If event A causally precedes event B (A → B), then L(A) < L(B).
- The converse is **not** true: L(A) < L(B) doesn't imply A → B.

So Lamport timestamps give a total order consistent with causality, but the order across unrelated events is arbitrary.

Used in: many distributed protocols where you just need *some* total order.

## Vector clocks

Lamport timestamps lose information. Vector clocks preserve it: instead of one counter, each process has a vector with one counter per process.

```
Process P_i maintains V_i = [c_1, c_2, ..., c_N].

On local event:           V_i[i] += 1
On send message:          V_i[i] += 1; send (msg, V_i)
On receive message m:     V_i = elementwise max(V_i, m.V); V_i[i] += 1
```

Two events A and B with vectors V_A and V_B:
- **A → B** (A causally precedes B) iff V_A[i] ≤ V_B[i] for all i, and V_A < V_B somewhere.
- **A || B** (concurrent) iff neither A → B nor B → A.

That last case — **concurrent events** — is the interesting one. With Lamport timestamps, you can't detect concurrency; with vector clocks, you can.

### Vector clocks in Dynamo

Dynamo (and Riak, early Cassandra in some modes) uses vector clocks for **conflict detection**:

```
Client writes "X" with vector V1 = [A:1, B:0, C:0].
Replica A stores ("X", V1).

Network partition.

Client (talking to B) writes "Y" with vector V2 = [A:0, B:1, C:0].
Replica B stores ("Y", V2).

Partition heals. Replicas exchange data.

Now there are two values, with concurrent vectors V1 and V2.
A read returns both — the client (application) must merge them.
```

This is **siblings** in Riak / Dynamo terminology. The application gets a non-trivial responsibility: pick a winner, or merge.

### The shopping-cart example

The classic Dynamo example: a user adds item X to cart on phone (write to replica A); adds item Y on laptop (write to replica B). Both writes are concurrent.

Naive LWW would drop one item. Vector clocks let Dynamo return both writes and the application **merges**: cart = {X, Y}.

For shopping carts, idempotent operations (set-union), this is fine. For other data types you need stronger conflict resolution.

## Last-write-wins (LWW)

Simplest conflict resolution: timestamp every write, latest wins.

- ✓ Trivial to implement.
- ✗ Requires synchronized clocks (NTP helps; doesn't guarantee).
- ✗ Lost updates: two concurrent writes silently lose one.

Used in: Cassandra (per-cell LWW with timestamp), Redis (sort of), DynamoDB (with `ConditionExpression`).

LWW is fine when conflicts are rare and acceptable. It's wrong when every write matters (financial state).

## CRDTs — Conflict-free Replicated Data Types

A family of data types designed so concurrent updates **mathematically converge** without explicit conflict resolution.

Examples:
- **G-Counter** (grow-only counter): each replica increments its own slot; total = sum of slots. Concurrent increments commute.
- **PN-Counter** (positive-negative): two G-counters, one for +1s, one for -1s.
- **OR-Set** (observed-removed set): adds and removes with unique tags; concurrent add/remove always converges.
- **LWW-Register**: LWW for single value (with explicit timestamp).
- **JSON CRDT**: full JSON document; merges arbitrary edits (Automerge, Y.js).

Used in: collaborative editors (Figma, Notion's earlier versions, Google Docs uses operational transforms which are related), some distributed databases (Riak, Antidote).

The catch: CRDTs work for **specific operation types**. You can't trivially make any data type a CRDT; you design it.

## Hybrid Logical Clocks (HLC)

Vector clocks are O(N) per timestamp — too expensive for systems with thousands of nodes. HLC bounds the size by combining physical and logical time:

```
HLC = (physical_time, logical_counter)

On local event:     pt = max(local clock, last HLC.pt + epsilon); ct = 0; emit (pt, ct)
On receive m:       new_pt = max(local, m.pt, last_pt)
                    if new_pt == m.pt == last_pt: ct = max(last_ct, m.ct) + 1
                    elif new_pt == m.pt: ct = m.ct + 1
                    elif new_pt == last_pt: ct = last_ct + 1
                    else: ct = 0
                    emit (new_pt, ct)
```

HLC keeps physical-clock semantics (you can sort by it) while preserving causality (concurrent events resolved by logical counter). Used by CockroachDB, MongoDB, YugabyteDB.

## TrueTime — Spanner's trick

Google Spanner uses **GPS receivers and atomic clocks** in every datacenter to give a **bounded-uncertainty timestamp**:

```
TT.now() → [earliest, latest]
```

The "earliest" and "latest" bound the actual time. Typically the interval is a few milliseconds.

For Spanner's commit protocol:
- A transaction commits at a timestamp T.
- Wait until TT.now().earliest > T before returning to client.
- This guarantees: any later transaction (anywhere in the world) sees this one's commit timestamp as earlier.

Spanner gets linearizable, globally consistent transactions at the cost of waiting out the uncertainty interval. The investment in clock hardware is what makes it work.

You're not going to build TrueTime. But you should know it exists; it's how a CP global database is possible at all.

## NTP and the limits of wall-clock time

NTP synchronises clocks across machines via the network. Real properties:

- Drift correction; bounded skew.
- **Steps** can be backwards (correcting drift). A program that assumes `time.now()` only moves forward is broken.
- Typical accuracy in a well-set-up DC: 1-10 ms across machines.
- Bad networks or misconfigured pools: hundreds of ms of skew.

**Use a monotonic clock** for measuring elapsed time (`clock_gettime(CLOCK_MONOTONIC)` on Linux). The wall clock (`clock_gettime(CLOCK_REALTIME)`) can jump.

```python
# Wrong: time.time() can jump backwards
start = time.time()
do_work()
elapsed = time.time() - start  # may be negative!

# Right: monotonic clock for elapsed time
start = time.monotonic()
do_work()
elapsed = time.monotonic() - start  # never decreases
```

## Practical conflict-resolution choices

For real systems, your options:

| Choice | When to use |
|---|---|
| **LWW with timestamps** | Conflicts rare; loss tolerable (likes, view counts, presence) |
| **CRDT** | Concurrent writes common; specific data type fits a CRDT |
| **Vector clocks + app merge** | Application can intelligently merge (shopping carts) |
| **Single-writer (leader)** | Conflicts impossible by construction (transactional data) |
| **Reject conflicts** | Strict version checks; client retries (optimistic concurrency) |

Modern default in a typical product:
- **Strongly-consistent data** (accounts, orders) → single leader, no conflicts.
- **Eventually-consistent data** (likes, social graphs) → LWW.
- **Collaborative data** (docs, designs) → CRDTs.

## Common pitfalls

- **Trusting `Date.now()` across machines.** They disagree by tens of ms even with NTP.
- **Assuming monotonic wall clocks.** They aren't.
- **Storing wall clocks as IDs.** Two events in the same ms = collisions.
- **LWW silently dropping data.** "Where did my edit go?" is a hard bug.
- **Cassandra's column-level LWW for collections.** Adding to a set has tricky timestamp semantics.
- **Treating concurrent vector-clock versions as a bug.** They're a feature — the app should merge.
- **HLC tied to specific physical clock skew.** If skew exceeds the bound (rare but possible), ordering breaks.

## A useful interview framing

When the interviewer asks "how do you handle concurrent writes?":

1. State the consistency model required (strong, causal, eventual).
2. If eventual: name your conflict resolution (LWW, vector clocks, CRDT).
3. State what you give up (lost updates, ambiguous merges, application complexity).
4. Mention NTP as the floor of timestamp accuracy.

That progression earns the points.

## Summary

| Concept | One-liner |
|---|---|
| Lamport timestamps | Total order consistent with causality |
| Vector clocks | Detect concurrency; per-node counters |
| LWW | Latest timestamp wins; data loss possible |
| CRDT | Mathematically convergent without explicit merge |
| HLC | Physical + logical; bounded-size; modern default |
| TrueTime | Hardware-clock-bounded uncertainty; Spanner's secret |
| Monotonic clock | Use for elapsed time, not wall clock |

Time is a lie that distributed systems negotiate around. **Pick the cheapest mechanism that gives you the ordering guarantee you need** — usually LWW with NTP for likes-and-view-counts, or single-leader for anything that must be exact.

Next: gossip and failure detection.
