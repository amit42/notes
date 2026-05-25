# 2.1 — Internet Fundamentals

> The Internet is a network of networks. Standardised by **RFCs** at the IETF. Conceptually built of **end-systems** (your devices) at the edge, **access networks** (DSL, fiber, cable, cellular) connecting them, and a **core** of routers linking everything together. The whole thing rides on a layered architecture so the parts can evolve independently.

## A working definition

The internet is the global system of interconnected computer networks that uses the TCP/IP protocol suite to communicate.

Three useful framings:

1. **By components**: end-systems + access networks + core routers + protocols.
2. **By layers**: physical → data link → network → transport → application (chapter 2.2).
3. **By organization**: ISPs (tiers 1, 2, 3) interconnecting at exchange points.

## End-systems and the network edge

An **end-system** (also called a host) is any device where applications run — your laptop, phone, web server, smart fridge, an IoT sensor.

End-systems generate traffic and consume traffic. Everything between them is **infrastructure** designed to move bits.

```
   ┌──────────┐       ┌──────────┐
   │   You    │       │  Server  │
   │ (laptop) │       │ (Google) │
   └────┬─────┘       └─────┬────┘
        │                   │
   ┌────▼──────────────────▼────┐
   │     The Internet Core      │
   │ (routers, links, protocols)│
   └────────────────────────────┘
```

## Access networks — getting end-systems online

The link between your end-system and the internet's core. Six common types:

| Type | Medium | Typical use |
|---|---|---|
| **DSL** | Twisted-pair phone lines | Older home internet |
| **Cable** | Coaxial TV cable | Common home broadband |
| **FTTH** | Fiber-to-the-home | Modern fast broadband |
| **Dial-up** | Phone line, audio modem | Largely obsolete |
| **Satellite** | Radio (geostationary) | Rural/remote areas |
| **Cellular** (4G/5G) | Radio (cellular towers) | Mobile devices, growing for home internet |

Each access type has different bandwidth, latency, and reliability characteristics. From the application layer's view, you usually don't care — but the access network shapes user experience more than backend folks realize. A 5G phone on a strong signal feels nothing like the same phone on edge-of-coverage 4G.

## Physical media

Inside access networks, two broad categories of physical transmission:

### Guided media (wired)

| Medium | Speed | Use |
|---|---|---|
| **Twisted pair** (Cat5e, Cat6) | Up to 10 Gbps over short distances | Ethernet LAN, DSL |
| **Coaxial cable** | Up to a few Gbps | Cable TV + internet |
| **Fiber optic** | 100+ Gbps, long distances | Internet backbone, FTTH |

### Unguided media (wireless)

| Medium | Speed | Use |
|---|---|---|
| **Terrestrial radio** | Variable | Wi-Fi, Bluetooth |
| **Cellular radio** | Hundreds of Mbps (5G) | Mobile internet |
| **Satellite** | 10s of Mbps to Gbps | Coverage where wired isn't feasible |

The physical layer (chapter 2.8) deals with making bits cross these media reliably.

## Topology — how nodes connect

Networks are organized into topologies — physical or logical patterns of node-to-node connection.

| Topology | Description | Used in |
|---|---|---|
| **Bus** | All nodes share one cable | Old Ethernet, deprecated |
| **Star** | All nodes connect to one central hub | Most modern LANs |
| **Ring** | Nodes connect in a circle | Token Ring (legacy) |
| **Mesh** | Many nodes interconnect | Internet core, Wi-Fi mesh systems |
| **Tree / Hierarchical** | Layered/nested star | Larger enterprise networks |

For your day-to-day work, you mostly don't care about the physical topology. But understanding *that* the internet is a mesh — with multiple paths between any two endpoints — helps explain why it's resilient (one broken cable doesn't break the internet) and why routes change over time (BGP, chapter 2.7).

## Geographical classification

A different axis — by scope:

| Type | Acronym | Scope |
|---|---|---|
| **Personal Area Network** | PAN | One user's devices (Bluetooth piconet) |
| **Local Area Network** | LAN | Office, home, building |
| **Metropolitan Area Network** | MAN | A city |
| **Wide Area Network** | WAN | Multi-city, country, global |

The internet is the ultimate WAN — itself a network of smaller networks.

## How the internet actually came to be

Brief history that explains why things are the way they are:

| Era | Event |
|---|---|
| **1960s** | ARPANET — packet-switching research, DoD-funded |
| **1969** | First message sent between two nodes (UCLA and Stanford) |
| **1970s** | TCP and IP protocols designed (Vint Cerf, Bob Kahn) |
| **1983** | ARPANET officially adopts TCP/IP |
| **1989** | Tim Berners-Lee invents the World Wide Web (HTML, HTTP, browsers) at CERN |
| **1990s** | Public internet explodes; commercial ISPs emerge |
| **2000s+** | Mobile internet, cloud, video streaming, IoT |

The internet's design dates back to a Cold-War-era project optimised for **survivability** (no central point of failure). The packet-switching, mesh-routing, end-to-end design we still use is *because* the original goal was "this network must keep working even if pieces of it are destroyed."

## Standards — the RFC system

Internet standards are documented as **RFCs** (Requests for Comments), maintained by the **IETF** (Internet Engineering Task Force).

A few key RFCs to know:

| RFC | What it defines |
|---|---|
| RFC 791 | IPv4 |
| RFC 793 | TCP |
| RFC 768 | UDP |
| RFC 7230–7235 | HTTP/1.1 |
| RFC 1034, 1035 | DNS |
| RFC 8200 | IPv6 |
| RFC 8446 | TLS 1.3 |

The numbers don't matter day-to-day — but knowing "the protocol is an RFC" means there's an authoritative spec you can read when something's ambiguous.

Each RFC follows a similar structure: terminology, problem statement, protocol details, security considerations. Most are short (tens of pages), highly readable, and the canonical source of truth.

## Communication over the internet — packet switching

Two competing approaches to connecting two endpoints across a network:

| Approach | What it does | Used by |
|---|---|---|
| **Circuit switching** | Reserves a dedicated path for the duration of the conversation | Old phone networks |
| **Packet switching** | Breaks data into packets, each routed independently | Internet |

Packet switching is more efficient because:

1. **No reserved capacity is wasted**. Resources are used only when packets are flowing.
2. **Bursts share the link**. Many conversations multiplex onto the same cable.
3. **No setup delay per call**. You can fire off packets immediately.

The trade-off: **packet switching introduces variable latency and possible packet loss**. The transport layer (TCP) compensates by adding ordering and retransmission.

## What's next in this chapter

Now that you have the geography of the internet, the rest of chapter 2 dives into how it actually works:

- **2.2** — OSI vs TCP/IP layer models (the conceptual stack).
- **2.3** — HTTP / HTTPS (the application protocol most web work uses).
- **2.4** — DNS (turning names into addresses).
- **2.5** — TCP deep dive (reliability, congestion control).
- **2.6** — UDP (the fast lane).
- **2.7** — IP and routing (how packets actually get there).
- **2.8** — Data link and Ethernet (the layer closest to the wire).

Each layer hides the one below it from the one above. You can be a great backend engineer without ever debugging a routing table — but knowing *what* you're abstracting over makes the rare debugging incident manageable instead of mystical.
