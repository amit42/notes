# 2.9 — Real-Time Push: Long-Polling, WebSockets, SSE

> HTTP request-response is great for "client asks; server answers." It's terrible for "server has something new; tell the client now." This chapter covers the four mechanisms — polling, long-polling, Server-Sent Events, WebSockets — and how to pick. The Backend tome's [1.4 Push vs Pull](../../Backend/01_Web_Fundamentals/04-push-vs-pull.md) is a parallel treatment; this one focuses on system-design implications.

## Why this matters

Many real systems need server-to-client push: chat apps, dashboards, multiplayer games, collaborative editors, live trading, location tracking. Each technique has different scaling characteristics, mobile behaviour, and load-balancer interaction.

## The four mechanisms

### 1. Polling (short polling)

The client asks every N seconds: "anything new?"

```
Client: GET /messages?since=t1   (every 5 s)
Server: 200 OK [...maybe empty...]
```

- Simple.
- Wasteful: most requests return nothing.
- Updates delayed up to the polling interval.

Use only when nothing else is available (no infrastructure for anything more).

### 2. Long-polling

The client makes a request; the server **holds it open** until something happens (or a timeout). Client immediately re-requests on response.

```
Client: GET /messages?since=t1
Server: ...waits up to 30 s...
Server: 200 OK [new message]   (or empty body if timeout)
Client: GET /messages?since=t2  (immediately)
```

- Better than polling: server pushes when ready, not on a fixed schedule.
- Each connection is still a request; LBs and proxies handle it naturally.
- Slightly inefficient (a request per push).
- Works through restrictive networks.

Used historically by chat (Comet style). Still a reasonable default in restrictive environments. Most modern stacks moved on, but it's the most compatible.

### 3. Server-Sent Events (SSE)

The client opens an HTTP connection; the server keeps it open and writes events as they happen. Connection is **one-way**: server → client.

```
Client: GET /stream  (Accept: text/event-stream)
Server: 200 OK
        Content-Type: text/event-stream
        ...
        data: {"id": 1, "msg": "..."}\n\n
        data: {"id": 2, "msg": "..."}\n\n
        ...
```

- Built into browsers (`EventSource` API).
- Plain HTTP — works through proxies, easy to terminate at the LB.
- Auto-reconnect on disconnect.
- One-way only. If client needs to send, use a separate XHR/fetch.

Use for: dashboards, notifications, server-driven feeds. Twitter and Stripe use it for streams.

### 4. WebSockets

Full-duplex persistent connection, upgraded from HTTP at handshake. Either side can send at any time.

```
Client: GET /ws  Upgrade: websocket
Server: 101 Switching Protocols
... both sides exchange frames in either direction ...
```

- True bi-directional.
- Low overhead per message after the handshake.
- Doesn't fit cleanly through some L7 proxies (sticky-session needed).
- The standard for chat, multiplayer, collaborative editing.

## Decision tree

```
Do you need server → client only?
  ├─ Yes → SSE (or long-polling for restrictive networks)
  └─ No (need bidirectional)
     ├─ Latency-critical, frequent (chat, gaming) → WebSocket
     └─ Occasional → long-poll or just normal HTTP requests
```

## How they scale

Each persistent connection (long-poll, SSE, WebSocket) holds resources on the server. Estimate:

- Each connection: ~10-50 KB of memory in a tuned server (buffers, TLS state, frame state).
- A modern server: ~50 K - 1 M concurrent connections per process (Node.js, Go) with epoll/kqueue.
- Java/JVM tuned: ~100 K connections per server.

For 1 M concurrent connections, you need ~10 servers + a load balancer that holds the same connection count.

Two scaling moves:

- **Connection-bound** — use connection-efficient runtimes (Go, Rust, Node.js). Avoid thread-per-connection (Java pre-NIO).
- **Sharded connection state** — route connections by user_id so any given user lands on a known server; messages for that user go to that server.

## Load-balancer interactions

Long-poll: behaves like a normal HTTP request that just takes a while. LB has to allow long-running idle connections (raise idle timeout to 60s).

SSE: same — long-running response stream. LB needs to *not* buffer the response (nginx: `proxy_buffering off`).

WebSocket: the LB has to support the WebSocket protocol upgrade. ALBs, nginx, HAProxy, Envoy all do. **Sticky sessions** by connection are required: once upgraded, the connection lives on one server.

The "stickiness" of WebSockets means you can't drain a server in zero time. Build clients to reconnect quickly, and you can do rolling deployments with brief blips.

## Reconnection and resume

Networks drop. Clients must reconnect. Two questions:

1. **Reconnect quickly**: SSE auto-reconnects; WebSocket clients need explicit logic with backoff.
2. **Resume the stream where you left off**: each message has an ID; on reconnect, client tells server "give me everything since id=N." Server reads its log/queue from N forward.

For chat apps, this means: store the latest acked message ID per device; on reconnect, replay from there.

## Mobile considerations

Mobile networks behave differently:

- Connections **drop frequently** as users switch wifi/cellular or pocket the phone.
- Persistent connections **drain battery** when the radio can't sleep.
- iOS aggressively kills background app processes.
- Carrier proxies sometimes break long-lived connections.

Mobile push is usually best done via **APNs (iOS) and FCM (Android)**: the OS holds a single persistent connection to Apple/Google, and your server sends through them. The client doesn't keep its own socket.

When the app is in the foreground, you can use WebSocket; when in the background, use APNs/FCM.

## Architecture: a chat-system pattern

```
Mobile/Web client
       │
       ▼
[Edge LB]
       │
       ▼
[WebSocket gateway servers]   ── maintain N million connections, route by user_id ──
       │                                                                       
       ▼                                                                       
[Connection registry]   (user_id → gateway server) — Redis or similar
       │
       ▼
[Message bus]   (Kafka topic: chat-messages)
       │
       ▼
[Persistence service]   →   [HBase / Cassandra for chat history]
       │
       └─► Notification service → APNs / FCM for offline users
```

Flow:
- User A sends "Hi" to user B.
- Gateway holds A's connection; receives "Hi"; publishes to Kafka.
- Persistence service writes to HBase (append to the chat log).
- Routing service looks up B in the connection registry → finds B is on gateway G2 → publishes via the bus to G2.
- G2 has B's WebSocket; sends "Hi" to B.
- If B is offline, notification service sends a push via APNs/FCM.

This is roughly the WhatsApp / Messenger architecture (see [5.5 Messenger](../05_Case_Studies/05-messenger.md)).

## When *not* to use real-time push

- **Read-mostly content.** A blog doesn't need push; HTTP caching is fine.
- **Periodic updates that can wait.** Email-style notifications fine with a 5-min poll.
- **Very low scale.** A 10-user internal app: HTTP polling is fine.
- **Behind a strict corporate firewall.** Some block WebSockets; long-polling survives.

## Common pitfalls

- **No reconnect logic.** A network blip ends the user's session; they don't see new messages until they refresh.
- **Message loss on disconnect.** Server pushed; client wasn't listening. Use IDs + acks + replay.
- **Treating WebSocket as a chat protocol.** It's a transport; you still need to define message format, ordering, acks.
- **One-server stickiness.** WebSocket connections pinned to one server: when it restarts, all connections drop. Use graceful drain + fast reconnect.
- **Forgetting back-pressure.** Slow client; server keeps queueing; OOM. Apply rate limits per connection.
- **Pinging too aggressively.** Mobile keep-alive every 5s = bad battery. Tune to 30-60 s.
- **No authentication beyond the handshake.** Once upgraded, the connection is trusted. Re-validate tokens periodically.

## Real tooling in 2026

| Need | Tool |
|---|---|
| WebSocket server | Node.js (ws, Socket.IO), Go (gorilla/websocket), Rust (tokio-tungstenite) |
| WebSocket scaling | Socket.IO with Redis adapter, Centrifugo, MQTT brokers (Mosquitto, EMQX) |
| SSE | Any HTTP server; Server-Sent Events natively supported |
| Mobile push | APNs (iOS), FCM (Android), OneSignal (aggregator) |
| Edge real-time | Cloudflare Durable Objects, Ably, Pusher, PubNub |
| Self-hosted broker for clients | NATS, MQTT, Kafka with WebSocket gateway |

## Summary

| Question | Default |
|---|---|
| Server-only → client? | SSE |
| Bi-directional? | WebSocket |
| Restrictive network? | Long-polling |
| Mobile background? | APNs / FCM |
| Connection store? | Redis with user_id → server mapping |
| LB? | L7 with WebSocket upgrade + sticky |
| Backpressure? | Per-connection rate limit; drop or buffer |

Real-time push systems are deceptively hard. The protocol choice is easy; the **reconnect, replay, and connection-routing** parts are where the work is. Build for "the user just walked through a tunnel."

That ends Chapter 2. Next: distributed-systems theory — consistent hashing, consensus, time and clocks.
