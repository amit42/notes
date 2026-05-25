# 2.2 — OSI and TCP/IP Layer Models

> Networking is organised into **layers**, each responsible for one set of concerns and exposing a clean interface to the layer above. Two standard models: the **OSI** (7 layers, conceptual) and the **TCP/IP** (5 layers, what the real internet actually does). In practice the TCP/IP model is the one that matches reality; OSI is useful as a teaching aid.

## Why layers?

A layer is an isolation boundary. Each layer:

- Does one job well.
- Provides services to the layer above.
- Uses services from the layer below.
- Doesn't care how the other layers are implemented.

This separation lets the internet evolve in pieces. Twisted-pair Ethernet gave way to Wi-Fi → 5G → satellite without changing IP. IPv4 is gradually giving way to IPv6 without changing TCP. HTTP/1.1 → HTTP/2 → HTTP/3 happened without changing TCP and UDP.

That's only possible because layers are **independent**.

## The OSI Model (7 layers)

The Open Systems Interconnection model, defined in the late 1970s by the ISO. Conceptual reference; rarely matches one-to-one with real implementations.

```
┌─────────────────────────────────────────────┐
│ 7. Application   — user-facing protocols    │  HTTP, FTP, SMTP, DNS
├─────────────────────────────────────────────┤
│ 6. Presentation  — encoding, encryption     │  TLS (kind of), MIME, JPEG
├─────────────────────────────────────────────┤
│ 5. Session       — sessions, state          │  ~ (mostly handled elsewhere)
├─────────────────────────────────────────────┤
│ 4. Transport     — end-to-end delivery      │  TCP, UDP
├─────────────────────────────────────────────┤
│ 3. Network       — global routing           │  IP, ICMP
├─────────────────────────────────────────────┤
│ 2. Data Link     — frame-by-frame transfer  │  Ethernet, Wi-Fi
├─────────────────────────────────────────────┤
│ 1. Physical      — bits on a wire           │  Cables, radio
└─────────────────────────────────────────────┘
```

A common mnemonic for layer 1 → 7: **"Please Do Not Throw Sausage Pizza Away"**.

Or 7 → 1: **"All People Seem To Need Data Processing"**.

### What each OSI layer does

| Layer | Job |
|---|---|
| **7. Application** | The protocol the application speaks — HTTP, SMTP, FTP, DNS |
| **6. Presentation** | Data representation: encoding, encryption, compression |
| **5. Session** | Manages sessions / dialogues between two devices |
| **4. Transport** | End-to-end reliable (TCP) or unreliable (UDP) delivery |
| **3. Network** | Routes packets between any two devices on the internet |
| **2. Data Link** | Transmits frames between two adjacent nodes |
| **1. Physical** | Encodes bits as signals on wires/radio |

## The TCP/IP Model (5 layers)

What the actual internet uses, formalised in RFC 1122 (1989). This is the one to internalize.

```
┌─────────────────────────────────────────────┐
│ 5. Application   — HTTP, DNS, FTP, SMTP     │
├─────────────────────────────────────────────┤
│ 4. Transport     — TCP, UDP                 │
├─────────────────────────────────────────────┤
│ 3. Network       — IP (v4, v6), ICMP        │
├─────────────────────────────────────────────┤
│ 2. Data Link     — Ethernet, Wi-Fi          │
├─────────────────────────────────────────────┤
│ 1. Physical      — wires, radio, fiber      │
└─────────────────────────────────────────────┘
```

Differences from OSI:

- **Presentation** and **Session** are folded into the **Application** layer (each application handles its own encoding/state).
- Network is called the **Internet** layer (because the protocol is *Internet* Protocol — IP).
- More tightly aligned with actual deployed protocols, less aspirational.

For day-to-day work, this is the model that matters.

## Layers as services — vertical view

Each layer takes services from the layer below and offers services upward. Imagine sending mail:

```
You write a letter        ← Application layer (you, the writer)
     │
     ▼
Put it in an envelope     ← Transport layer (addressed, sealed)
     │
     ▼
Hand to postal service    ← Network layer (will be routed)
     │
     ▼
Driven via local routes   ← Data Link layer (truck-to-truck hops)
     │
     ▼
On roads / planes         ← Physical layer (the actual movement)
```

You don't care about the truck route. The truck driver doesn't care about the letter's contents. Each layer has its own concerns.

## Encapsulation — the wire format

When a message travels down the stack, each layer **adds its own header** (and sometimes a trailer). When it arrives, each layer's header is stripped on the way back up.

```
Sender                                                      Receiver
─────                                                       ────────
Application: "Hi"                                           "Hi" (delivered to app)
            ↓                                                  ↑
Transport: [TCP hdr | "Hi"]                                 [TCP hdr | "Hi"]
            ↓                                                  ↑
Network:   [IP hdr | TCP hdr | "Hi"]                        [IP hdr | TCP hdr | "Hi"]
            ↓                                                  ↑
Data link: [Eth hdr | IP hdr | TCP hdr | "Hi" | Eth tail]   [Eth hdr | ... | Eth tail]
            ↓                                                  ↑
Physical:  bits on the wire ─────────────────────────────▶   bits arriving
```

Each header carries the info that layer needs:

- **Ethernet header**: destination MAC address.
- **IP header**: destination IP address, TTL, fragmentation info.
- **TCP header**: source/destination ports, sequence/ack numbers, flags.
- **HTTP**: method, URL, headers, body.

When you `tcpdump` or look at a packet in Wireshark, you're seeing this nesting peeled apart.

## Same-layer horizontal communication

The layered model also has a **horizontal** view: each layer on the sender conceptually talks to the matching layer on the receiver.

```
Sender App  ←──── conceptual ────→  Receiver App   (layer 5)
Sender TCP  ←──── conceptual ────→  Receiver TCP   (layer 4)
Sender IP   ←──── conceptual ────→  Receiver IP    (layer 3)
   ↕                                       ↕
[actual data flow goes down through layers, through the network, back up]
```

The TCP code on your laptop and the TCP code on the server effectively "talk" to each other — exchanging SYN/ACK, sequence numbers, window sizes. But the actual bits flow down through the lower layers and back up.

## Why this model is so successful

Three properties make the layered model durable:

1. **Independent evolution**. IPv4 → IPv6 happened without rewriting TCP. HTTP/1 → 2 → 3 happened without changing IP. Wi-Fi 7 happened without changing HTTP.
2. **Composability**. The same TCP works over Ethernet, Wi-Fi, satellite, or quantum optical fibre. Same HTTP works over TCP or QUIC.
3. **Implementation diversity**. Linux, BSD, Windows, macOS all implement the same stack internally. Devices interoperate even when their internals differ.

The cost: occasional layer-violation hacks (TLS sitting "between" 6 and 7 in OSI, NATs in routers messing with layer-3 addresses, etc.). But by and large, the model holds.

## The end-to-end argument

A principle that shaped how the internet was designed:

> **Reliability and correctness should be enforced at the endpoints, not inside the network.**

In practice this means:

- The **core** of the internet just forwards packets — it makes no promise about delivery, ordering, or integrity.
- **Endpoints** (your laptop, the server) handle reliability via TCP, retransmissions, ordering.

Why this matters:

- The network can be **dumb and fast**. Routers don't keep per-connection state.
- New transport protocols can be added without changing routers. (QUIC is a recent example.)
- Failures are tolerated at the edge; the core just keeps forwarding.

This is the **packet-switched core** philosophy. Compare to old phone networks, which were "smart core, dumb edge" (the network knew about every call). The internet's "dumb core, smart edge" model is what enabled the explosion of new application protocols.

## Quick reference

A cheat-sheet you'll come back to:

| Layer | Real-world examples | Addresses | Data units |
|---|---|---|---|
| Application | HTTP, DNS, SMTP, FTP | URLs, domain names | Messages |
| Transport | TCP, UDP | Port numbers | Segments (TCP), Datagrams (UDP) |
| Network | IP, ICMP | IP addresses | Packets |
| Data Link | Ethernet, Wi-Fi | MAC addresses | Frames |
| Physical | wires, fiber, radio | n/a | Bits |

Memorise the layer ↔ protocol ↔ unit-name mapping. It's the table you'll reference forever.

Next: HTTP and HTTPS — the application protocol you'll use 99% of the time.
