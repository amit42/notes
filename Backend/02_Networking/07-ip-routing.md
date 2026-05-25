# 2.7 — IP and Routing

> The Internet Protocol (IP) is the network-layer protocol that gives every device an address and gets packets between any two of them. **Routing** is how packets decide which next-hop to take at each router. Three layers of detail: addressing (IPv4/IPv6), packet structure, and routing algorithms (intra-domain like OSPF, inter-domain like BGP).

## Network layer's job

The network layer's responsibility: **move packets from any source IP to any destination IP across the internet, possibly through many routers**.

It's:

- **Connectionless** — each packet is routed independently. No prior setup.
- **Best-effort** — packets may be lost, duplicated, reordered. Reliability is the transport layer's job.
- **Global** — IP addresses are unique across the entire internet (mostly — see NAT below).

The network layer has two planes:

| Plane | Job |
|---|---|
| **Data plane** | Forwards packets — fast path, runs on every packet |
| **Control plane** | Decides routing — computes paths, runs sometimes |

The data plane is implemented in hardware (or fast software) on routers. The control plane runs routing protocols (OSPF, BGP) to populate the data plane's forwarding tables.

## IPv4 — the basics

An IPv4 address is **32 bits**, written as four octets (0-255 each), dotted:

```
192.168.1.1
```

### Address allocation

Originally IPv4 was divided into "classes" (A/B/C). That's mostly abandoned. Today we use **CIDR** (Classless Inter-Domain Routing):

```
192.168.1.0/24
└────┬─────┘└┬┘
   address  prefix length
```

The "/24" means the first 24 bits are the network part; the remaining 8 bits are the host part. So `192.168.1.0/24` covers `192.168.1.0` through `192.168.1.255` — 256 addresses, 254 usable (one for network, one for broadcast).

| CIDR | Number of addresses |
|---|---|
| /8 | ~16.7 million |
| /16 | ~65k |
| /24 | 256 |
| /28 | 16 |
| /30 | 4 (point-to-point links) |

### Private vs public IPs

Some IP ranges are reserved for **private** networks (not routable on the public internet):

| Range | Use |
|---|---|
| 10.0.0.0/8 | Large private networks |
| 172.16.0.0/12 | Medium private networks |
| 192.168.0.0/16 | Home / small office networks |
| 127.0.0.0/8 | Loopback (`127.0.0.1` = "this machine") |
| 169.254.0.0/16 | Link-local auto-assignment |

Your laptop on a home Wi-Fi likely has a 192.168.x.x address. Your router translates between this and a public IP via **NAT** (Network Address Translation, below).

### IPv4 exhaustion

There are only ~4.3 billion possible IPv4 addresses. The world ran out in the 2010s. The two band-aids:

1. **NAT** — many devices share a single public IP.
2. **IPv6** — a new, much larger address space.

Both are widely deployed.

## IPv4 packet structure

The IPv4 header is 20 bytes (sometimes more with options):

| Field | Purpose |
|---|---|
| **Version** | 4 |
| **IHL** (Internet Header Length) | Header size in 32-bit words |
| **Type of Service / DSCP** | QoS hints |
| **Total Length** | Total packet size |
| **Identification, Flags, Fragment Offset** | For packet fragmentation |
| **TTL** (Time To Live) | Decremented at each router; 0 = drop |
| **Protocol** | What's in the payload (TCP=6, UDP=17, ICMP=1) |
| **Header Checksum** | Detects header corruption |
| **Source Address** | 32-bit sender IP |
| **Destination Address** | 32-bit receiver IP |
| **Options** | Rare; mostly empty |

### TTL — the loop preventer

Every packet starts with a TTL (often 64 or 128). Each router decrements it. If it hits 0, the router drops the packet and sends an **ICMP Time Exceeded** back to the sender.

`traceroute` exploits this: it sends packets with TTL=1, then 2, then 3, ..., and reads the ICMP messages to discover each hop on the path.

### Fragmentation

If a packet is larger than the link's MTU, the router fragments it into smaller pieces. The receiver reassembles. Fragmentation is generally **bad** — slow, more loss-prone. Modern stacks use **Path MTU Discovery** to find the largest packet size that won't be fragmented and stay within it.

## IPv6 — the next-generation

128-bit addresses. Written as 8 groups of 4 hex digits separated by colons:

```
2001:0db8:85a3:0000:0000:8a2e:0370:7334
```

Shortened: drop leading zeros and replace longest run of zeros with `::`:

```
2001:db8:85a3::8a2e:370:7334
```

Address space is **astronomically huge** — enough for every grain of sand on Earth to have many. We'll never run out.

### What IPv6 changes besides size

- **No NAT typically needed** — every device gets a public address.
- **Built-in IPsec support** for encryption (though usage is optional).
- **Simpler header** — fewer fields, easier to process at speed.
- **No fragmentation by intermediate routers** — only by the source.
- **SLAAC** (Stateless Address Autoconfiguration) — devices generate their own addresses.

### Why IPv6 adoption took 30 years

It's not backward compatible with IPv4. Every router, server, OS, and application had to support both. Today most of the internet runs both ("dual stack"). For your application code, the OS abstracts the difference — but you might see IPv6 addresses in logs and need to know what they are.

## ICMP — the diagnostic protocol

ICMP (Internet Control Message Protocol) runs alongside IP for control and error messages. Examples:

| Message | Purpose |
|---|---|
| **Echo Request / Reply** | Ping — is host reachable? |
| **Destination Unreachable** | Tells sender the destination can't be reached |
| **Time Exceeded** | TTL hit zero — used by traceroute |
| **Fragmentation Needed** | Used for path MTU discovery |
| **Redirect** | "Use this gateway instead" |

```bash
ping example.com       # ICMP echo request/reply
traceroute example.com # uses TTL trickery via ICMP
```

When backend folks say "network's working" they usually mean "ICMP echo replies come back". Useful sanity check.

## ARP — finding MAC addresses on the local network

ARP (Address Resolution Protocol) sits between layer 3 and layer 2. It maps an IP address (`192.168.1.5`) to a MAC address (`aa:bb:cc:dd:ee:ff`) on the local network.

When your laptop needs to send a packet to `192.168.1.5`, it broadcasts on the LAN: "who has 192.168.1.5?" The owner replies with its MAC. Your laptop caches that mapping for a while.

You see this in `arp -a` on most systems.

## DHCP — getting an IP

When you join a network, you don't have an IP yet. **DHCP** (Dynamic Host Configuration Protocol) hands one out:

```
1. Client: "DHCP DISCOVER — I need an IP"   (broadcast)
2. Server: "DHCP OFFER — try 192.168.1.5"
3. Client: "DHCP REQUEST — yes, I'll take it"
4. Server: "DHCP ACK — it's yours for 24 hours"
```

The lease lasts a set duration (often 24 hours). The client renews before expiry. DHCP also typically supplies the default gateway, DNS server, and netmask.

## NAT — many devices behind one IP

Your home router has one public IP. Multiple devices behind it (laptop, phone, smart TV) all share that one IP via NAT.

When your laptop sends a packet out:
1. Router rewrites the source address to the public IP.
2. Records a mapping: "internal 192.168.1.5:54321 → public IP:50000".
3. When the reply comes back to public IP:50000, router rewrites destination back to 192.168.1.5:54321.

NAT is the **reason IPv4 lasted this long despite address exhaustion**. It also breaks some assumptions:

- The same public IP serves many devices.
- Inbound connections to a device behind NAT require port forwarding.
- End-to-end connectivity is partially broken.

IPv6 makes NAT mostly unnecessary.

## Routing — how packets find their way

A router has a **forwarding table**:

```
Destination CIDR     Next-hop Interface
0.0.0.0/0            10.0.0.1      eth0     # default route
10.0.0.0/8           10.0.0.1      eth0
192.168.1.0/24       direct        eth1
```

For each incoming packet, the router looks up the destination IP, finds the most specific matching prefix (**longest-prefix match**), forwards to the corresponding next-hop.

How the forwarding table gets populated — that's the **routing protocol** (control plane).

### Static vs dynamic routing

| Type | What it is |
|---|---|
| **Static** | Manually configured routes. Reliable, no protocol overhead, doesn't adapt. |
| **Dynamic** | Routes learned via routing protocols. Adapts to topology changes. |

Big networks use dynamic. Small static networks (home routers) use a mix.

## Intra-domain routing — inside one organization

Within an AS (Autonomous System — one organization's network), routers run protocols to learn each other's routes.

### Distance-vector protocols (RIP)

Each router shares its **distance** to every destination with its neighbors. They iterate until convergence.

| ✓ | ✗ |
|---|---|
| Simple | Slow convergence |
|   | Vulnerable to "count to infinity" |

Mostly historical now.

### Link-state protocols (OSPF, IS-IS)

Each router floods its **link state** (which neighbors it sees) to the whole network. Every router builds the full graph and runs **Dijkstra's algorithm** locally to find shortest paths.

| ✓ | ✗ |
|---|---|
| Fast convergence | More memory / CPU per router |
| Loop-free by design | More complex |

**OSPF** is the standard intra-AS protocol in enterprise networks.

## Inter-domain routing — between organizations

Once you cross AS boundaries (e.g., from your company to your ISP, to a transit provider, to Google's network), the protocol used is **BGP** (Border Gateway Protocol).

BGP isn't about shortest paths in the topology sense — it's about **policy**:

- Some routes are preferred for business reasons (cheaper transit).
- Some routes are filtered (don't accept routes from a misbehaving neighbor).
- Some announcements are made (don't advertise to certain peers).

BGP "speaks" between ASes via **path-vector** updates — "I can reach 10.0.0.0/8 via AS 1234, AS 5678, AS 7890". Each AS adds itself to the path. Routers prefer shorter paths but may apply local policy first.

BGP is **the** protocol that keeps the internet running. When BGP misconfiguration happens (Facebook 2021, Cloudflare 2019), large chunks of the internet vanish briefly.

## Putting it together — the life of a packet

You type `https://example.com`. Here's what happens at the IP level:

1. **DNS** resolves `example.com` → `185.27.134.5`.
2. Your laptop knows its **default gateway** (your router) via DHCP.
3. **ARP** maps the gateway's IP to its MAC. Your laptop sends the IP packet to that MAC.
4. The packet enters your **router**. Source IP rewritten via NAT.
5. Router forwards to its upstream — typically your ISP.
6. ISP looks up `185.27.134.5` in its forwarding table — picks a route learned via OSPF (internal) or BGP (external).
7. Packet hops through 5–15 routers on its way across the internet.
8. Each router decrements TTL, looks up the destination, forwards.
9. Eventually reaches `example.com`'s data center, then their internal network to the actual server.
10. The server replies. Same dance in reverse.

This entire trip typically takes 20–200 ms for a domestic connection, 100–300 ms for a global one. Most of that is **propagation delay** (speed of light through fiber), not router processing.

## Tools

```bash
# Show your machine's IP config
ip addr           # Linux
ifconfig          # older / macOS

# Show routing table
ip route          # Linux
route -n          # also Linux
netstat -rn       # macOS / BSD

# Trace the path to a host
traceroute example.com
mtr example.com       # nicer continuous version

# Check connectivity
ping example.com
```

When investigating "why can't I reach this server?" the order is usually: DNS → ping → traceroute → check firewall.

## What to take away

For backend engineers, the day-to-day networking knowledge that matters:

1. **CIDR notation** — read and write it confidently.
2. **Public vs private IPs** — know which is which.
3. **NAT exists** — most home/office networks are behind it.
4. **TTL and traceroute** — for tracing path issues.
5. **DNS depends on IP** — DNS lookups themselves travel over IP. Loops can happen.
6. **BGP is what carries the internet** — outages "from the network" are usually BGP misconfigs.
7. **MTU and fragmentation** — usually transparent but can bite (VPNs, tunnels often need MTU tweaks).

The detailed routing algorithms are infrastructure knowledge. Knowing the names and rough behavior is enough.

Next: data link layer and Ethernet — the layer below IP.
