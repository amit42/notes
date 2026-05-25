# 3.10 — Architecture Styles Beyond Client-Server

> A tour of architectural styles that show up in the wild: **hexagonal** (a layered structure that makes business logic testable), **shared-nothing** (the foundation of horizontally scalable systems), **peer-to-peer** (no central server), **federated** (loosely-coupled servers cooperating), and the **decentralized social networks** that build on them. Each is a tool — knowing when to pick which is the skill.

## Hexagonal architecture (ports and adapters)

> **Goal**: keep business logic at the centre, isolated from databases, frameworks, HTTP, and message queues. Swap any of those without touching the domain.

Proposed by Alistair Cockburn in 2005 as the **Ports and Adapters pattern**. The hexagon shape is incidental — six sides was the diagram he drew, not a property of the design.

```
                  ┌─────────────────────────────┐
                  │       HTTP Adapter          │
                  └──────────┬──────────────────┘
                             │
                             ▼ (port)
              ┌───────────────────────────────┐
              │                               │
   CLI ───▶  │       Domain / Business        │  ◀─── Tests
              │            Logic              │
              │                               │
              └───────────────────────────────┘
                             ▲ (port)
                             │
                  ┌──────────┴──────────────────┐
                  │     PostgreSQL Adapter      │
                  └─────────────────────────────┘
```

Three components:

- **Domain (core)** — pure business logic. No HTTP types, no SQL, no Kafka. Just types and operations describing the problem.
- **Ports** — interfaces the domain defines, describing what it needs from the outside world (e.g., `UserRepository`, `EmailSender`).
- **Adapters** — concrete implementations of ports. The HTTP handler is an adapter; so is the Postgres repository; so is a test stub.

### Why it matters

In a traditional layered architecture, business logic leaks into the framework. Your controllers know about HTTP, your services know about database transactions, your tests need a full DB to run.

Hexagonal flips this: **dependencies point inward**. The domain defines `interface UserRepo { Save(u User) error }`. The Postgres adapter implements it. The domain knows nothing about Postgres — but the inverse is required.

Result: you can run the domain against an in-memory adapter for tests. Or switch from REST to gRPC by writing a new inbound adapter — zero domain changes.

### Modern incarnations

- **Onion architecture** (Jeffrey Palermo, 2008) — same idea, drawn as concentric circles.
- **Clean architecture** (Bob Martin, 2012) — same idea, expanded with use case / entity vocabulary.
- **Spring Boot** — services + repositories + controllers maps cleanly to domain + ports + adapters.
- **NestJS** — modules, providers, and the `@Injectable` pattern explicitly encourage this.
- **Go** — interfaces in the domain package, implementations in `internal/adapter/...`.

The three patterns differ in vocabulary, not substance. They all say: **put business logic where infrastructure can't touch it**.

### When NOT to use it

Small services with no real domain logic — a CRUD wrapper over a single DB table. Hexagonal there is ceremony without payoff. The structure earns its complexity when:

- The domain has rules of its own (pricing, eligibility, state machines).
- You expect to swap infrastructure (DB migration, queue swap).
- You want a stable test suite that doesn't need Docker.

## Shared-nothing architecture

> Each node owns its own CPU, memory, and disk. **No shared resources across nodes**. The unit of failure and the unit of scaling become the same: one node.

```
    ┌─────────┐     ┌─────────┐     ┌─────────┐
    │ Node 1  │     │ Node 2  │     │ Node 3  │
    ├─────────┤     ├─────────┤     ├─────────┤
    │ CPU/RAM │     │ CPU/RAM │     │ CPU/RAM │
    │ Disk    │     │ Disk    │     │ Disk    │
    └─────────┘     └─────────┘     └─────────┘
        │               │               │
        └───────────────┼───────────────┘
                        ▼
                   network
```

Contrast with:

| Style | Shared |
|---|---|
| Shared-memory (single machine, multi-core) | RAM, disk |
| Shared-disk (SAN, distributed FS) | Disk only |
| **Shared-nothing** | nothing |

### Why it scales

Adding a node adds capacity. There's no central bottleneck that all nodes contend for. Failures are isolated — losing one node means losing 1/N of capacity, not the whole system.

This is the foundation of horizontal scaling — see [`./02-scalability-fundamentals.md`](./02-scalability-fundamentals.md). A stateless web tier is shared-nothing by default. The hard part is the database.

### Real examples

- **Cassandra, DynamoDB, ScyllaDB** — every node owns a partition of the data; no shared storage. New node = more capacity, no manual rebalancing of disks.
- **Kafka** — partitions are owned by brokers; no shared log.
- **Elasticsearch / OpenSearch** — shards distributed across nodes.
- **Modern data warehouses** (BigQuery, Snowflake) — compute and storage are independently shared-nothing.

### Trade-offs

| Pro | Con |
|---|---|
| Linear scaling — add nodes, get capacity | Coordinating writes across nodes is hard (distributed transactions, consensus) |
| Failures contained | More moving parts; rebalancing on node loss |
| No single point of contention | Hot keys can still skew load if partitioning is poor |

When you read about "scale-out" databases, you're reading about shared-nothing. The relevant trade-offs sit in [`./09-cap-and-consistency.md`](./09-cap-and-consistency.md).

## Peer-to-peer (P2P) architecture

> **No central server.** Every node is both client and server. The network exists because nodes cooperate; remove the network owners and the network still works.

```
        Node ──── Node
         │  ╲   ╱  │
         │   ╳     │      every node talks to every other
         │  ╱   ╲  │      (or to a routable subset)
        Node ──── Node
```

Contrast with client-server:

```
   Client ─┐
   Client ─┼──▶ Server ──▶ Database
   Client ─┘
```

In a client-server world, the server is a single point of failure (and control). In P2P, nodes are equals — each can serve and consume.

### Characteristics

- **No single point of failure** — kill any node, others continue.
- **Discovery is hard** — without a server, how do you find peers? Bootstrapping problem.
- **Trust is hard** — no central authority means content authenticity must come from the protocol (hashes, signatures).
- **Naturally censorship-resistant** — there's no plug to pull.

### Examples

| System | What it does | Notes |
|---|---|---|
| **BitTorrent** | File distribution | Trackers help discovery; DHT (Mainline) does it tracker-less |
| **Gnutella, Kazaa** | File sharing | Historical; flooded the network with queries |
| **Bitcoin, Ethereum** | Distributed ledger | Gossip protocol + consensus (PoW / PoS) |
| **IPFS** | Content-addressed storage | Files identified by hash |
| **WebRTC** | Browser-to-browser media | Needs signaling server for connection setup; then P2P |
| **Tor** | Anonymous routing | Onion routing over a P2P relay network |

### Trade-offs

| Pro | Con |
|---|---|
| Resilient — no central failure | Discovery / bootstrapping requires some seed infrastructure |
| Censorship-resistant | Free-riders (consumers who don't serve) |
| Scales with users (more users = more capacity) | Hard to update protocols (no central rollout) |
| No infrastructure cost concentrated on one party | Reputation, moderation, abuse mitigation are open problems |

Modern relevance: blockchain economies, content-addressed storage (IPFS), and the **Fediverse** (next sections).

## Federated architecture

> Many independent servers (call them **pods**, **nodes**, or **instances**) speak a common protocol. Each pod is locally centralised — users have an account on a specific pod — but pods interoperate. Email is the canonical example.

```
   Pod A ◀──────▶ Pod B
     ▲             ▲
     │             │
   users        users         each pod hosted by a different operator
                              users on any pod can talk to users on any other
   Pod C ◀──────▶ Pod D
```

Federated sits between fully centralised (one server controls all) and fully P2P (no servers at all):

| Style | Servers | Trust |
|---|---|---|
| Centralised | one | trust the central operator |
| Federated | many independent | trust your pod's operator |
| P2P | none | trust the protocol |

### Examples

- **Email (SMTP)** — the original federated system. `gmail.com` and `outlook.com` are independent operators that exchange messages over SMTP.
- **XMPP** — federated chat. Powers WhatsApp internally (now closed), Cisco Jabber, others.
- **Matrix** — modern federated chat. Federated rooms across `matrix.org`, custom servers.
- **ActivityPub** — the W3C standard powering Mastodon, Pleroma, PeerTube, Pixelfed, Lemmy.
- **Git (over HTTP/SSH)** — every repo is a node; pull/push between them is federation.

### When federation is the right call

- **No party should own the whole network** — political/governance reason (social media, communication).
- **Users want choice of operator** but interoperability (email — you don't want a Gmail user unable to email an Outlook user).
- **Regulatory / locality reasons** require data to live in specific jurisdictions.

### Trade-offs

| Pro | Con |
|---|---|
| No single point of control or failure | Spam and abuse are harder (no central trust authority) |
| Users can pick their operator | Protocol evolution is slow (must coordinate many operators) |
| Local data sovereignty | UX is worse than centralised (which `mastodon.social` do I sign up on?) |
| Open standards encourage diversity | Smaller pods may shut down, taking user identity with them |

The hardest part of federation in practice is **moderation**. Spam (in email), defederation politics (Mastodon), and resource imbalance (one giant pod vs hundreds of tiny ones) recur.

## Decentralized social networks

> Federated architecture's most visible 2020s incarnation. Mastodon, Bluesky, and Nostr are the three main protocols vying for the post-Twitter space.

### Mastodon — ActivityPub federation

- **Protocol**: [ActivityPub](https://www.w3.org/TR/activitypub/) (W3C, 2018).
- **Model**: federated. You pick a server (instance). That server is your home; it talks to other instances.
- **Identity**: tied to your instance — `@alice@mastodon.social`. Moving instances loses followers (mitigated by import/export tools).
- **Discovery**: by following users on other instances; local timeline + federated timeline.

```
   mastodon.social ◀──ActivityPub──▶ fosstodon.org
         ▲                                ▲
    @alice@mastodon                   @bob@fosstodon
```

Strength: established protocol, many instances, runs without any single org. Weakness: instance-tied identity, fragmented experience, operator burnout common.

### Bluesky — AT Protocol

- **Protocol**: [AT Protocol](https://atproto.com) — designed by Jack Dorsey's team.
- **Model**: **account portability**. Identity is a DID (decentralized identifier), not tied to a server.
- **Data**: your repo of posts is signed and portable; you can move providers.
- **Discovery**: app views aggregate from many sources — a separate, scalable layer from data hosting.

Bluesky's design split responsibilities into PDS (personal data server), Relay (firehose), and AppView (the feed you see). Federated but architected to avoid Mastodon's instance lock-in.

### Nostr

- **Protocol**: [Nostr](https://nostr.com) — Notes and Other Stuff Transmitted by Relays.
- **Model**: closer to P2P. Identity is a public key. Clients publish notes to **relays** (servers anyone can run). Clients read from multiple relays.
- **Censorship resistance**: if one relay drops you, publish to another. Your key, your identity.

```
  Client ──┬──▶ Relay 1
           ├──▶ Relay 2     each note signed by user's key;
           └──▶ Relay 3     relays just store & forward
```

Strength: minimal protocol, censorship-resistant, popular in Bitcoin / crypto circles. Weakness: spam mitigation, account recovery (lose your key, lose your identity), discovery.

### Choosing among the three (2026 lens)

| Property | Mastodon | Bluesky | Nostr |
|---|---|---|---|
| Identity | server-tied | portable (DID) | cryptographic key |
| Moderation | per-instance | shared labelers + per-app-view | client-side filters |
| Spam resistance | medium | medium | weak |
| Account recovery | server can help | DID-recovery process | none — lose key, lose account |
| Mainstream-friendly UX | low | high | low |
| Censorship resistance | medium | medium | high |

## Decision matrix

| If you need... | Pick |
|---|---|
| Testable business logic isolated from frameworks | **Hexagonal / Clean** |
| Horizontal scale to thousands of nodes | **Shared-nothing** + appropriate consistency model |
| No central operator, fully resilient to org failure | **P2P** (or federated with multiple operators) |
| Open-protocol communication with multiple providers | **Federated** (email, ActivityPub) |
| User-portable identity across providers | **Bluesky AT** or **Nostr** style |
| Censorship resistance for content / payments | **P2P** / blockchain / Nostr |

These styles compose. A modern microservices system is shared-nothing at the infrastructure layer, hexagonal inside each service, and may expose federated APIs at the edge. Architecture is a stack of choices, not a single label.

---

Cross-references:

- Hexagonal sits naturally beside [`../04_Microservices/02-ddd-and-bounded-contexts.md`](../04_Microservices/02-ddd-and-bounded-contexts.md) — both push business logic to the centre.
- Shared-nothing is the assumption behind [`./02-scalability-fundamentals.md`](./02-scalability-fundamentals.md).
- P2P / federated consistency lives in the wider [`./09-cap-and-consistency.md`](./09-cap-and-consistency.md) discussion.
