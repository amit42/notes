# 2.6 — UDP (User Datagram Protocol)

> UDP is the **simple** transport. No connection, no reliability, no ordering, no congestion control. Just fire packets at a destination and hope they arrive. The trade — and it's a deliberate one — is **lower latency** and **less overhead** than TCP. The right choice for real-time work where retransmission would hurt more than missing data would.

## What UDP gives you

A UDP message is a **datagram** — a single, independent packet. UDP gives you:

| Property | Meaning |
|---|---|
| **Connectionless** | No handshake. Just send. |
| **Best-effort** | Packets *might* arrive. They might not. |
| **Unordered** | Packets *might* arrive in order. They might not. |
| **No flow control** | You can flood the receiver. |
| **No congestion control** | You can flood the network. |
| **Boundary preserving** | One write = one packet (unlike TCP's byte stream) |

That last property matters: if you send a 100-byte datagram, the receiver gets exactly one 100-byte datagram. With TCP, you get a stream — multiple writes might be merged or split.

## The UDP header — almost nothing

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+--------------------------------+--------------------------------+
|          Source Port           |       Destination Port         |
+--------------------------------+--------------------------------+
|            Length              |           Checksum             |
+--------------------------------+--------------------------------+
|                          Data                                   |
+-----------------------------------------------------------------+
```

**8 bytes**. That's the whole header.

| Field | Purpose |
|---|---|
| **Source Port** | Sender's port |
| **Dest Port** | Receiver's port |
| **Length** | Header + data, in bytes |
| **Checksum** | Detects corruption (optional in IPv4, mandatory in IPv6) |

Compare TCP's 20+ byte header. UDP is roughly 1/3 the per-packet overhead.

## UDP vs TCP — the trade table

| Property | TCP | UDP |
|---|---|---|
| Reliability | Guaranteed delivery | Best effort |
| Ordering | In order | No order |
| Connection | Yes (handshake) | No |
| Congestion control | Yes | No (you handle it) |
| Flow control | Yes | No |
| Header size | 20+ bytes | 8 bytes |
| Speed setup | 1.5 RTT to start | 0 RTT |
| Boundary preservation | No (stream) | Yes (datagram) |
| Use cases | HTTP, SSH, file transfer | DNS, video, games, VoIP |

## When to use UDP

Three categories of UDP-appropriate use:

### 1. Tiny, fast exchanges where the handshake would dominate

**DNS** is the canonical example. A DNS query is a few hundred bytes; the response is a few hundred bytes. Setting up TCP for this would triple the latency. UDP fires and forgets — if the response doesn't come back in a few hundred ms, retry.

### 2. Real-time data where retransmission hurts more than loss

**Video calls, online games, VoIP**. If a video frame is lost, displaying the *next* frame is more useful than waiting for the dropped one to be retransmitted. By the time the retransmit arrives, that moment of the call is gone.

WebRTC (browser video calls) uses UDP. Multiplayer games use UDP.

### 3. Broadcast / multicast

UDP supports sending one packet to many receivers (multicast). TCP can't do this — it's strictly point-to-point.

Used in: streaming media to a LAN, mDNS/Bonjour for local service discovery, some IoT.

## When NOT to use UDP

- **File transfers** — losing bytes in a download is a problem. Use TCP (or QUIC, which adds reliability on top of UDP at a higher layer).
- **APIs** — for the same reason. HTTP runs on TCP (and QUIC for HTTP/3).
- **Anywhere "I sent it, did it arrive?" matters** — use TCP unless you've thought hard about it.

## UDP socket programming

The classic Berkeley-sockets shape — just simpler than TCP:

### A UDP server (Python)

```python
import socket

server = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
server.bind(('0.0.0.0', 5000))

while True:
    data, addr = server.recvfrom(1024)   # blocks until a datagram arrives
    print(f"Got {data!r} from {addr}")
    server.sendto(b'Hello back', addr)
```

No `accept()`, no per-client thread, no state. Each `recvfrom()` returns the next arriving datagram from any sender.

### A UDP client

```python
import socket

client = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
client.sendto(b'Hello', ('localhost', 5000))

reply, addr = client.recvfrom(1024)
print(f"Got reply: {reply!r}")
```

No connection. Just send. Hope it arrives.

## "How is anything reliable on UDP?"

The answer: **the application builds reliability if it needs it**.

Many protocols ride on UDP with their own retransmission/ordering logic tuned to their use case:

- **QUIC** (used by HTTP/3) — TCP-like reliability + ordering, but no head-of-line blocking, plus 0-RTT setup, plus encryption built in.
- **DNS** — single request/response. Client retries on timeout.
- **NTP** (time sync) — small messages. The protocol tolerates drops.
- **WebRTC** — its own congestion control and partial reliability for media streams.

This is exactly the "end-to-end argument" in action — push reliability up to the application where the policy can be tuned to the use case.

## UDP checksum

UDP has an optional checksum that detects corruption. If the checksum doesn't match, the receiver discards the packet silently.

In IPv4, checksum is optional (you can send 0 for "no checksum"). In IPv6, it's mandatory.

It only catches corruption — not delivery problems. If a packet is lost in transit (router buffer overflow, link failure), no checksum catches that — the packet just doesn't arrive.

## Tools to inspect UDP

```bash
# Send a UDP packet from CLI
echo "hello" | nc -u host 5000

# Listen for UDP packets
nc -u -l 5000

# Capture UDP traffic on port 53 (DNS)
sudo tcpdump -i any udp port 53

# Test latency / packet loss to a UDP host
mtr --udp host
```

Wireshark shows UDP datagrams cleanly. Useful when debugging real-time protocols.

## A simple UDP chat — feels like TCP but isn't

Building a CLI chat over UDP:

1. Both sides listen for incoming datagrams.
2. To send a message, they `sendto()` the other's IP + port.
3. The receiver `recvfrom()` and prints it.

That's it. No handshake. No reliability. Works fine on a local network. On the open internet, packets occasionally drop and messages get lost — which is *fine* for chat, debatable for serious work.

## QUIC — the modern UDP-based transport

QUIC is a transport protocol that runs over UDP but provides:

- **TCP-style reliability and ordering**
- **No head-of-line blocking between streams** (a major TCP weakness)
- **0-RTT or 1-RTT connection setup** (vs TCP's 1.5 RTT)
- **Built-in TLS 1.3**
- **Connection migration** (survives Wi-Fi → cellular handoff)

QUIC is what HTTP/3 rides on. Implemented in major browsers and CDNs. The TCP era is gradually ending for new web protocols.

## Quick reference

| Question | Answer |
|---|---|
| Does UDP guarantee delivery? | No |
| Does UDP preserve ordering? | No |
| Header size? | 8 bytes |
| Connection setup cost? | 0 RTT |
| When to use? | DNS, real-time media, games, multicast |
| When to avoid? | Anywhere TCP's guarantees are needed |
| What replaces it for the web? | QUIC (which runs on top of UDP) |

UDP is one of those tools you reach for rarely as a backend engineer — but when you need it, only it will do. Knowing the trade-off lets you make the call confidently.

Next: IP routing — how packets actually find their way across the internet.
