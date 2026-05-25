# 5.5 — Facebook Messenger

> Real-time text messaging. The core challenge: holding **persistent connections to millions of users** so messages can be pushed instantly, plus durable storage of every message ever sent. The pattern recurs in WhatsApp, Slack, Discord, gaming chats.

## Requirements

**Functional**:
- 1-on-1 conversations.
- Online/offline status.
- Persistent chat history.
- (Extended) group chats, push notifications, media attachments.

**Non-functional**:
- Real-time delivery (low latency end-to-end).
- High consistency (history same on all devices).
- High availability (with consistency preferred — chat is a state).

## Estimation

- 500 M DAU.
- 40 messages/user/day → 20 B/day.
- Avg message: 100 bytes → 2 TB/day.
- 5 years storage: 3.6 PB.
- ~25 MB/s ingress; same egress.
- 500 M concurrent connections at peak — most users have the app open.

## Architecture overview

```
            (mobile push for offline users)
                       ▲
                       │
[Client]──WebSocket──► [Chat Servers] ◄──Routing──► [Chat Servers]
                       │                              │
                       │ (Connection registry:        │
                       │  user_id → server)           │
                       │                              │
                       ▼                              ▼
                  [Message Bus (Kafka)]
                       │
                       ▼
                  [Storage Service]
                       │
                       ▼
                  [HBase / Cassandra]
```

## API

```
Client establishes persistent connection: WebSocket /chat
Inside the connection:
  send_message(to_user, text)
  receive_message: pushed from server
  send_typing(to_user)
  receive_typing
  ack_message(message_id, status: delivered/read)
```

## Connection management

Each user maintains one persistent connection (mobile + web = potentially two). A **chat server** holds N concurrent connections (50K-100K per server with good runtimes).

For 500 M concurrent connections at 50K each: 10K chat servers.

**Connection registry** — a key piece — maps user_id → chat server ID. Implemented as a Redis hash or a custom service. When B sends to A, the system looks up "where is A?" in the registry, routes the message to A's chat server, which pushes it over A's WebSocket.

```
connection_registry["user:42"] = "chat-server-7"
```

When a user connects: write to registry.
When disconnects: delete from registry.

## Send-message flow

```
1. User A → chat-server-3 (their connection): send "Hi" to user B.
2. chat-server-3 writes message to message bus (Kafka topic "messages").
3. chat-server-3 acks user A immediately.
4. Storage service consumes the topic; persists to HBase.
5. Router lookup: "where is user B?" → chat-server-9.
6. chat-server-3 sends message to chat-server-9 (via Kafka or direct RPC).
7. chat-server-9 pushes via B's WebSocket.
8. B's client acks delivery → ack message back through the chain.
9. When B reads, ack read status.
```

Two acks: **delivered** (server got it) and **read** (user saw it). Both updated in storage.

## Storage choice

3.6 PB of small messages, append-heavy. **HBase** (or Cassandra) wins:

- Wide-column store: fast small inserts, range scans.
- LSM tree: writes are sequential; high throughput.
- Range queries by key: "give me last 50 messages of conversation X" is fast.

Schema:

```
ChatHistory:
  row key: conversation_id
  columns by timestamp: message_id → message data

So all messages for a conversation are in one wide row, sorted by time.
```

Reading "last 50 messages of conversation X" is one wide-row scan, descending.

## Sharding messages

By **conversation_id**, not user_id:

- All messages for a conversation on one shard.
- Both participants' reads hit the same shard.
- Pagination/scanning is sequential.

For group chats, conversation_id is the group_id.

## Message ordering

Within a conversation, you want strict ordering. The chat server timestamps each message; HBase row keys are time-sorted.

**Across conversations**, ordering doesn't matter — each conversation is independent.

But: if user A is in two conversations, the server may deliver messages from each in different orders to A vs B. Solution: include a **per-conversation sequence number**.

## Online / offline status

```
on_connect(user): set status:user:42 = online; broadcast to friends
on_disconnect(user): set status:user:42 = offline; broadcast to friends
```

Broadcasting status to **every friend on every connect/disconnect** is expensive. Optimisations:

- **Lazy fetch**: friends pull status on app open; cache for 30 s.
- **Reduce broadcast scope**: only push to friends currently in chat with this user.
- **Delay disconnect signal**: wait 30 s; if reconnects (network blip), suppress the "went offline" message.

## Mobile push for offline users

When A sends to B and B is offline:

1. Message stored in HBase.
2. Notification service (separate from chat servers) sends push via APNs (iOS) or FCM (Android).
3. B's phone shows notification.
4. When B opens the app, client connects to chat server and fetches missed messages.

## Group chats

Group has its own ID; members tracked separately. When a group message is sent:

1. Chat server fans out to each member.
2. For each member: look up in registry; if online, push; if offline, queue notification.

For huge groups (thousands of members), fanout is expensive — use Kafka topic per group; consumers (per member) pull asynchronously.

## Read receipts

When B's client signals "read X," chat server updates HBase + tells A's chat server (which pushes to A). Cheap operation.

For privacy, read receipts can be disabled per-user.

## Failure modes

- **Chat server crashes**: all its connections drop. Clients reconnect to a different server (via LB); registry updated. Messages in flight may need replay.
- **Network partition**: messages queue in Kafka; deliver when reconnected.
- **Kafka down**: chat servers can't acknowledge; users see "sending..." for some time. With Kafka HA, rare.
- **HBase down**: messages still flow live (Kafka acts as buffer), but history queries fail. Recover async.
- **Hot conversation**: a celebrity group of 10K members; one shard takes the writes. Replicate or split.

## End-to-end encryption (E2EE)

WhatsApp / Signal use Signal Protocol: keys exchanged between clients; messages encrypted on sender's device, decrypted on recipient's. Server never sees plaintext.

Implications:
- Server stores ciphertext only.
- Can't search server-side.
- Multi-device key management is hard (each device has its own keys).
- "Forward secrecy" via per-message key rotation.

Implementing E2EE in an interview is its own topic — call it out as future work unless explicitly asked.

## What to deep-dive

Pick one:

- **Connection management** at 500 M scale: chat-server architecture, registry, sticky LB.
- **Sharding** by conversation_id; hot conversations; group chats.
- **Storage** — HBase wide-row pattern; why not MySQL.
- **Push for offline** — APNs/FCM integration.
- **Mobile reconnect** — message replay; ordering preserved.
- **Multi-device sync** — same user on phone + laptop simultaneously.

## Pitfalls

- **HTTP polling instead of WebSocket** — wastes bandwidth and battery.
- **Single LB.** No HA at the edge.
- **No registry** — broadcast to all chat servers to find user. N² lookup.
- **No message bus** — chat servers talk to storage directly, can't decouple.
- **No graceful chat-server drain** — restart drops all connections; clients see disconnect storm.
- **Forgetting to ack messages.** Devices reconnect; replay; user sees duplicates.

## A small-team variant

If you're not Facebook — say, a 1M-user chat:

- Single PostgreSQL handles all messages (~1 TB easily).
- Redis pub/sub for fanout (a few thousand subscribers).
- Node.js / Go server holds WebSocket connections (50K-100K per box).
- Total: 2-3 servers.

You don't need HBase / Kafka / 10K chat servers until you grow. Don't over-engineer.

## Summary

| Decision | Choice |
|---|---|
| Connection | WebSocket; persistent |
| Connection registry | Redis hash (user_id → server) |
| Storage | HBase (wide-row by conversation_id) |
| Sharding | By conversation_id |
| Message bus | Kafka |
| Push for offline | APNs / FCM |
| Online/offline | Lazy fetch + delayed disconnect signal |
| Group chats | Fanout via Kafka topic per group |
| E2EE | Signal Protocol; ciphertext on server only |

Messenger / WhatsApp / Slack share the same skeleton: persistent connections + registry + bus + log-structured store. **The interview gold is in the connection-registry routing**, which is non-obvious to candidates who haven't seen it.

Next: Twitter — feeds at the scale of public broadcast.
