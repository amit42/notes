# 2.5 — TCP Deep Dive

> TCP is the **reliable** transport protocol. It hides the unreliable, out-of-order, lossy nature of IP packet delivery and presents applications with a clean abstraction: a bi-directional byte stream that arrives intact and in order. The cost is complexity — handshakes, sequence numbers, retransmissions, flow control, congestion control. The payoff: a foundation reliable enough to build HTTP, SSH, and most of the internet on.

## What TCP gives you

A TCP connection is a **bidirectional, ordered, reliable byte stream** between two endpoints.

Concretely:

| Property | Meaning |
|---|---|
| **Connection-oriented** | Establish, exchange, terminate — explicit lifecycle |
| **Reliable** | Lost bytes get retransmitted automatically |
| **Ordered** | Bytes arrive in the order sent, even if packets arrive out of order |
| **Bi-directional** | Both sides send and receive on the same connection |
| **Flow controlled** | Sender doesn't overrun receiver's buffer |
| **Congestion controlled** | Senders back off when the network is congested |

## The TCP segment — what's on the wire

Each TCP message is a **segment**. The header is at least 20 bytes:

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|          Source Port          |       Destination Port        |
+-------------------------------+-------------------------------+
|                        Sequence Number                        |
+---------------------------------------------------------------+
|                    Acknowledgment Number                      |
+-------+-----+-+-+-+-+-+-+-+-+-+-+-------------------------+---+
|  Data |Resv |C|E|U|A|P|R|S|F|     Window Size               |
| Offset|     |W|C|R|C|S|S|Y|I|                               |
|       |     |R|E|G|K|H|T|N|N|                               |
+-------+-----+-+-+-+-+-+-+-+-+-+-------------------------+---+
|           Checksum            |         Urgent Pointer        |
+-------------------------------+-------------------------------+
|                    Options + Padding (variable)               |
+---------------------------------------------------------------+
|                          Application Data                     |
+---------------------------------------------------------------+
```

The fields that matter day-to-day:

| Field | Purpose |
|---|---|
| **Source / Dest Port** | Which application on each side |
| **Sequence Number** | Position of the first byte in this segment's stream |
| **Acknowledgment Number** | Next expected byte from the other side |
| **Flags** (SYN, ACK, FIN, RST, PSH, URG) | Connection control |
| **Window Size** | How many more bytes the receiver can buffer (flow control) |
| **Checksum** | Detects corruption |

## Flags — the connection control

The most important flags:

| Flag | Meaning |
|---|---|
| **SYN** | "I want to start a connection" |
| **ACK** | "I'm acknowledging your data through byte N" |
| **FIN** | "I'm done sending; closing my half of the connection" |
| **RST** | "Something's wrong; abort the connection" |
| **PSH** | "Push this to the application now, don't buffer" |
| **URG** | "Urgent data, look at the urgent pointer" (rarely used) |

## Three-way handshake — establishing the connection

```
   Client                                                    Server
     │                                                          │
     │ ── SYN, seq=X ─────────────────────────────────────────▶ │
     │                                                          │
     │ ◀──── SYN-ACK, seq=Y, ack=X+1 ─────────────────────────  │
     │                                                          │
     │ ── ACK, ack=Y+1 ───────────────────────────────────────▶ │
     │                                                          │
     │ ════════ connection established, data flows ══════════ │
     │                                                          │
```

Three messages to set up. The cost is the handshake **RTT** (round-trip time). On a high-latency link (~100ms), that's ~150ms of handshake before you can send any data.

This is why **persistent connections** matter: reuse the same TCP connection for many HTTP requests to amortize the handshake cost.

## Connection release — four-way handshake

```
   Client                                                    Server
     │ ── FIN ──────────────────────────────────────────────▶  │
     │ ◀─── ACK ──────────────────────────────────────────     │
     │                                                          │
     │           [server may still send remaining data]         │
     │                                                          │
     │ ◀─── FIN ──────────────────────────────────────────     │
     │ ── ACK ──────────────────────────────────────────────▶  │
     │                                                          │
     │ ═════════════ connection closed ═════════════════════   │
```

Each side closes its half independently — so a connection can be "half-closed" while data still flows in the other direction. Four messages in total.

In practice, an **RST** (reset) can also tear down a connection abruptly when something goes wrong.

## SYN floods — and what they exploit

A classic DoS attack abuses the handshake. The attacker sends many SYNs without ever sending the final ACK. The server allocates a per-connection state for each, exhausting memory.

Defenses:
- **SYN cookies** — the server encodes initial state in the SYN-ACK sequence number, so it doesn't keep state until the final ACK arrives.
- Rate limiting at firewalls / load balancers.
- Reverse-proxy DDoS protection (Cloudflare, etc.).

## Reliable data transfer — how TCP doesn't lose bytes

The core mechanic: each segment carries a **sequence number** indicating which bytes it contains. The receiver sends **ACKs** with the next expected byte. If an ACK doesn't arrive within a timeout, the sender retransmits.

### Sliding window

Senders don't wait for ACK after each byte (too slow). They send a **window** of bytes ahead of the latest ACK:

```
Sent and ACK'd:    [........]
In flight (sent):           [          ] window
Not yet sent:                          [.....]
```

As ACKs roll in, the window slides forward. Window size is dynamic — the receiver advertises how much it can buffer.

### Go-back-N vs selective repeat

Two flavours of retransmission on packet loss:

| Strategy | What happens on loss |
|---|---|
| **Go-back-N** | Sender retransmits the lost segment + everything after it |
| **Selective repeat** | Sender retransmits only the lost segment |

Real TCP uses a mix — selective repeat with **selective acknowledgments** (SACK) to identify holes precisely. Earlier TCPs were closer to go-back-N.

## Window scaling — for fast connections

The original window-size field was 16 bits → max 64KB of outstanding data. On a fast/high-latency link (think transcontinental), 64KB is too small to keep the pipe full.

**Window scaling** (RFC 1323) lets the window grow much larger using a multiplier negotiated at handshake. Modern OSes enable it by default. You should never need to think about this — except when an old appliance breaks because it doesn't support it.

## Flow control — don't drown the receiver

Flow control keeps the sender from sending more than the receiver can handle. The receiver advertises its window size in every ACK. The sender never sends more in-flight bytes than the receiver's advertised window.

```
Receiver: "I have 50KB of buffer free"
Sender:   sends at most 50KB before waiting for next ACK
```

This is per-connection, between the two endpoints. It's *not* the same as congestion control (next section).

## Congestion control — don't drown the network

Congestion control is about the **network in the middle**, not the receiver. Routers have finite buffers; when they overflow, packets get dropped.

TCP infers congestion from **packet loss** (and increasingly, also from delay). It then **slows down**, ensuring that many TCP flows can share a link fairly.

### Slow start

Each new connection starts with a tiny window (1–10 segments). Every successful round-trip **doubles** the window. This phase exits when packet loss occurs or a threshold is reached.

```
RTT 1: window = 2
RTT 2: window = 4
RTT 3: window = 8
RTT 4: window = 16
...
```

Despite the name, this is *exponential growth*. "Slow start" refers to *starting* slowly, not staying slow.

### AIMD — Additive Increase, Multiplicative Decrease

After slow start, TCP enters **congestion avoidance**:

- On success: window grows linearly (+1 segment per RTT).
- On packet loss: window halves immediately.

This sawtooth gives TCP its characteristic "probe up, back off on loss, repeat" behaviour. It's what lets many TCP flows share a link without coordinating.

### Modern congestion control

The classical algorithm (TCP Reno / NewReno) is being supplanted by newer ones like **BBR** (Google) which use bandwidth and RTT estimates instead of just loss. You can switch algorithms via `sysctl net.ipv4.tcp_congestion_control`. Most production systems benefit from BBR.

## Efficient data transmission

A few details that affect real-world TCP throughput:

- **Nagle's algorithm**: buffers small writes to reduce header overhead. Can hurt interactive apps; disable with `TCP_NODELAY` when you need low latency (e.g., for SSH, gaming).
- **Delayed ACKs**: receiver buffers ACKs briefly to combine with outgoing data. Saves packets but adds latency.
- **MSS** (Maximum Segment Size): typically ~1460 bytes on Ethernet. Bigger is more efficient (less header overhead) but limited by the path MTU.

## RTT — round-trip time

The time for a packet to go and an ACK to come back. Crucial because:

- Handshakes cost 1.5 RTTs.
- Slow start exits in ~log2(target window) RTTs.
- Retransmission timeouts are based on smoothed RTT estimates.

You can measure RTT with `ping`:

```bash
ping example.com
# 64 bytes from 185.27.134.5: icmp_seq=1 ttl=53 time=42.3 ms
```

`tcpdump` shows TCP RTTs more accurately. APMs (DataDog, etc.) measure them at the application level.

Reducing RTT (CDN, edge servers, same-region hosting) is the single biggest perf win for many apps.

## When TCP isn't the answer

TCP guarantees come at a cost: handshake latency, head-of-line blocking when packets are lost, ordering overhead.

For:
- **Real-time games** — packet loss is OK; latency isn't. Use UDP.
- **Video streaming over UDP** (older WebRTC) — same reasoning.
- **DNS queries** — tiny single-packet exchanges; UDP avoids handshake overhead.

That's why UDP exists. Next section.

## Quick reference

| Concept | What to remember |
|---|---|
| **3-way handshake** | SYN → SYN-ACK → ACK. Cost: 1.5 RTT. Reuse connections. |
| **4-way close** | Each side FIN's its own half. RST aborts. |
| **Reliability** | Sequence numbers + ACKs + retransmission timeouts |
| **Flow control** | Receiver advertises window. Sender obeys. |
| **Congestion control** | Slow start (exponential), then AIMD. Loss → halve. |
| **Persistent connections** | Reuse to avoid handshake. HTTP/1.1 keep-alive, HTTP/2 multiplexing. |
| **SYN flood defense** | SYN cookies, rate limiting. |
| **Tuning** | TCP_NODELAY for interactive. Window scaling on. BBR for modern. |

Next: UDP — the no-frills transport.
