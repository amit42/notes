# 1.1 — What Is the Web?

> The web is a global network of devices exchanging data over standardized protocols. Built on five abstract layers (physical → data link → network → transport → application), with end-systems talking to each other through switches and routers, with packets carrying data along the way. Every "load a page" hides this entire stack.

## The web in one sentence

A planet-scale network that allows **clients** (your laptop, phone) and **servers** (the machines hosting websites) to exchange messages reliably.

Every interaction you have with a website is a structured exchange:

```
  Client                              Server
    │                                    │
    │  ── HTTP request ─────────────▶    │
    │                                    │
    │  ◀─────────── HTTP response ──     │
    │                                    │
```

Everything else — packets, routing, encryption, caching, sessions — is machinery that makes that exchange reliable, fast, secure, and meaningful.

## The five layers

The standard model splits the network into five layers, each with one job. Higher layers build on lower ones:

```
┌─────────────────────────────────────┐
│  5. Application — HTTP, DNS, SMTP   │  ← what your browser speaks
├─────────────────────────────────────┤
│  4. Transport   — TCP, UDP          │  ← end-to-end delivery
├─────────────────────────────────────┤
│  3. Network     — IP, ICMP          │  ← global addressing & routing
├─────────────────────────────────────┤
│  2. Data Link   — Ethernet, Wi-Fi   │  ← link to next hop
├─────────────────────────────────────┤
│  1. Physical    — wires, radio      │  ← actual bits on the wire
└─────────────────────────────────────┘
```

### What each layer does

| Layer | Purpose | Day-to-day examples |
|---|---|---|
| **Physical** | Get bits across a single link (electrical, optical, radio). | Ethernet cable, Wi-Fi radio, fiber-optic strand |
| **Data Link** | Transmit data to a device exactly one hop away. | Frames, MAC addresses, Wi-Fi/Ethernet protocols |
| **Network** | Address devices globally and route packets across the internet. | IP addresses, routing tables, ICMP |
| **Transport** | Provide process-to-process communication between applications, with optional reliability and ordering. | TCP (reliable), UDP (best-effort), ports, sockets |
| **Application** | Define the meaning and structure of the messages applications exchange. | HTTP, HTTPS, DNS, SMTP, FTP, WebSockets |

Each layer **knows nothing about the layers above it**. TCP doesn't care what's inside its segment payload; HTTP doesn't care which TCP connection carries it. This separation is what makes the web scalable.

## End-systems, switches, routers

The internet is made of three kinds of devices:

| Device | Role |
|---|---|
| **End-system** | Your laptop, phone, the web server. Where conversations originate or terminate. |
| **Switch** | Forwards packets between devices on the same local network. Pre-determined paths. |
| **Router** | A smarter switch — connects networks together, picks shortest/least-busy paths between source and destination. |

A request from your laptop to a web server hops through a sequence of routers (and possibly switches at the endpoints) on its way across the internet.

## Packets — data divided

Network messages are never sent as one giant blob. They're split into **packets** — small chunks (usually under 1500 bytes) — and each travels independently across the network.

Why packets?

1. **Reliability.** A small packet has lower odds of corruption than a huge one. If a single bit flips during transmission, you only re-send a tiny piece.
2. **Routing.** Multiple packets from the same conversation can take different paths. If one route is congested, the next packet can go via another.
3. **Fair sharing.** Many conversations multiplex onto the same network without one user monopolising the link.

The receiving end-system **reassembles** the packets into the original message. If any arrive out of order, the transport layer (TCP) re-orders them. If any are missing, the transport layer requests retransmission.

## TCP — the reliable transport

The Transmission Control Protocol is the **reliable** transport protocol. It guarantees:

- Every byte you sent arrives at the other side.
- They arrive in order.
- They aren't duplicated.

To deliver these guarantees, TCP uses a **three-way handshake** to set up a connection before data flows:

```
   Client                                Server
     │                                       │
     │ ── SYN ──────────────────────────▶    │   "I want to talk"
     │                                       │
     │ ◀───────────────────── SYN-ACK ──     │   "OK, I'm listening"
     │                                       │
     │ ── ACK ──────────────────────────▶    │   "Great, here we go"
     │                                       │
     │ ────── data flows in both directions ─│
     │                                       │
```

After the handshake, both sides exchange data while sending acknowledgments to confirm receipt. Lost packets are retransmitted. Out-of-order packets are buffered.

Chapter 2 covers TCP in much more depth. For now: **HTTP rides on top of TCP**. When you visit a website, your browser opens a TCP connection to the server, then sends an HTTP request through it.

## HTTP and HTTPS

The Hypertext Transfer Protocol (HTTP) is the application-layer language that browsers and servers speak. An HTTP message has a structure — a method, URL, headers, optional body — that both sides understand.

```http
GET /index.html HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0
Accept: text/html
```

The server responds with a status code, headers, and body:

```
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 4287

<!doctype html>
<html>...
```

**HTTPS** is HTTP carried over an encrypted TLS connection. The application protocol is the same; the bytes on the wire are encrypted so intermediaries (your ISP, public Wi-Fi snoopers, anyone running a router along the path) can't read them.

For modern web work: **always use HTTPS**. There's no reason to serve a real website over plain HTTP in 2026.

## Ports — where messages arrive

A single machine runs many programs that talk to the network — your browser, an email client, a video call app, the OS itself. To know which program a given message is for, each message carries a **port number** in addition to the destination IP address.

```
IP address  =  "which machine on the internet"
Port number =  "which program on that machine"
```

Some port numbers are conventional:

| Port | Protocol |
|---|---|
| 80 | HTTP |
| 443 | HTTPS |
| 22 | SSH |
| 25 | SMTP (email) |
| 53 | DNS |
| 3306 | MySQL |
| 27017 | MongoDB |

Ports 0–1023 are "well-known" and reserved for standard services. Ports 1024+ are available for application use — for example, a Node.js server might listen on port 3000.

## DNS — finding the address

When you type `example.com`, your browser needs an IP address (like `185.27.134.5`) to actually send packets there. The **Domain Name System** translates names to IP addresses.

```
   Browser                       DNS Server
     │                                │
     │  "What IP for example.com?"   │
     │ ──────────────────────────▶    │
     │                                │
     │  "185.27.134.5"                │
     │ ◀──────────────────────────    │
     │                                │
   Browser opens TCP connection to 185.27.134.5:443
```

DNS resolution happens behind the scenes on every page load. It's cached at multiple layers (your OS, your ISP, the recursive resolver) to avoid round-tripping for every request.

Chapter 2.4 walks through DNS in detail.

## What happens when you visit a website

Putting it all together: when you type `https://example.com` and press Enter:

1. **DNS lookup** — your computer asks a DNS server for the IP of `example.com`.
2. **TCP handshake** — your browser opens a TCP connection to that IP on port 443.
3. **TLS handshake** — encryption is negotiated.
4. **HTTP request** — your browser sends `GET / HTTP/1.1` over the encrypted connection.
5. **Server processing** — the server runs application code, perhaps queries databases.
6. **HTTP response** — server sends `200 OK` with HTML body.
7. **Render** — your browser parses HTML, fetches additional resources (CSS, JS, images), and paints the page.

Every step involves multiple layers of the network stack. This entire dance happens in under a second for a fast site — and *all* of it is just the foundation. The interesting engineering happens on top.

Next: clients, servers, and the architectural tiers that organize web applications.
