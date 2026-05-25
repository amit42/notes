# 2.8 — Data Link and Ethernet

> The data link layer connects directly-attached devices. Its job: take IP packets and move them across one physical hop — wired, wireless, fiber, whatever. **Ethernet** dominates wired networking, **Wi-Fi** dominates wireless. Both wrap data in **frames** with MAC addresses and a checksum, and use **MAC** (Medium Access Control) protocols to share the shared medium.

## What the data link layer does

Three jobs:

1. **Framing** — package IP packets into frames with headers and trailers.
2. **Error detection** — checksum each frame; drop corrupt frames.
3. **Medium access control** — decide who gets to transmit when the medium is shared.

The data link layer operates between **directly attached devices** — a single physical hop. It has no concept of the broader network; it just gets a frame from one device to the next on the same wire / radio.

## Framing — what's a frame?

A frame is the data-link layer's packet. Its general structure:

```
┌──────────────┬───────────────┬─────────┐
│ Frame Header │  Payload      │ Trailer │
│ (MAC addrs)  │  (IP packet)  │ (CRC)   │
└──────────────┴───────────────┴─────────┘
```

The header carries the source and destination **MAC** addresses (link-local addressing). The trailer has a **CRC** (Cyclic Redundancy Check) for error detection.

## MAC addresses

Every Ethernet/Wi-Fi-capable device has a unique 48-bit **MAC address** — burned into the network card at manufacture.

```
aa:bb:cc:dd:ee:ff
└──┬──┘ └──┬──┘
  OUI    NIC-specific
   (Organisationally Unique Identifier)
```

- Globally unique (mostly — collisions happen but rarely).
- Static — same MAC forever for a given NIC (you can spoof though).

MAC addresses are how devices on the same network identify each other. IP-to-MAC mapping happens via ARP (chapter 2.7).

## Error detection

Frames carry a **CRC** in the trailer. The sender computes it from the frame contents; the receiver re-computes and compares.

- **CRC matches** → good frame → process it.
- **CRC mismatch** → corrupted → silently drop it.

Note: **the data link layer doesn't retransmit**. It detects errors but doesn't recover. Recovery is left to the transport layer (TCP) or the application.

Wi-Fi is somewhat different — it does have link-layer ACKs and retransmission because the wireless medium is much lossier than wired.

## Medium Access Control — sharing the wire

When many devices share a single medium (a cable, a radio band), someone has to decide whose turn it is. That's MAC's job.

### Static allocation

Carve up the medium into fixed slots — by time (TDMA), frequency (FDMA), or code (CDMA). Each device gets a guaranteed slice.

| ✓ | ✗ |
|---|---|
| Predictable | Wasteful when devices have nothing to say |

Used in cellular networks. Not common in LANs.

### Stochastic methods — "try and see"

Devices transmit when they want. If there's a collision (two devices transmitting at once), back off and retry.

#### ALOHA (and slotted ALOHA)

The original. Send whenever you want. If you don't get an ACK, assume collision; back off random time; try again.

Inefficient at high load (~18% max channel utilization). Slotted ALOHA aligns transmissions to time slots and doubles to ~37%. Still not great.

#### CSMA (Carrier Sense Multiple Access)

"Listen before transmitting." Wait until the channel is idle, then transmit.

Reduces collisions but doesn't eliminate them — two devices might both detect "idle" simultaneously.

#### CSMA/CD (Collision Detection)

The classic Ethernet approach. Listen before transmitting, **and** listen during transmission. If you detect another sender at the same time, abort and back off.

Worked great on shared-medium Ethernet (old "thicknet" coax, hubs). Largely obsolete now because modern Ethernet uses **switches** with dedicated full-duplex links — no shared medium, no collisions.

#### CSMA/CA (Collision Avoidance)

Used by Wi-Fi (wireless can't detect collisions while transmitting). Wait until channel idle, then wait a random extra backoff time, then transmit. Plus link-layer ACKs.

## Ethernet — the dominant wired LAN

Ethernet started in 1973 as a Xerox PARC research project. Today:

- Speeds from 10 Mbps to 400+ Gbps.
- Runs over twisted-pair copper, fiber-optic, and (less commonly) coax.
- Switched, full-duplex — virtually no collisions in modern networks.
- The default LAN technology everywhere.

### Ethernet frame format

```
+----+----+----+----+--------+--------+------+-----------+-----+
| Preamble | SFD| Dest MAC| Src MAC|Type  | Payload   | CRC |
| (7B)     |(1B)| (6B)    | (6B)   |(2B)  | (46-1500B)| (4B)|
+----+----+----+----+--------+--------+------+-----------+-----+
```

| Field | Purpose |
|---|---|
| **Preamble + SFD** | Sync the receiver's clock; mark frame start |
| **Dest MAC** | Recipient's MAC address |
| **Src MAC** | Sender's MAC address |
| **Type** | What's inside the payload (0x0800 = IPv4, 0x86DD = IPv6, 0x0806 = ARP) |
| **Payload** | The actual data — typically an IP packet |
| **CRC** | Error-detection checksum |

The minimum payload is 46 bytes (frames smaller than that get padded). The maximum is 1500 bytes (the **MTU**). "Jumbo frames" go up to ~9000 bytes for data-center networks.

### Physical layers for Ethernet

Different physical media + speeds get different names:

| Name | Speed | Medium |
|---|---|---|
| 10BASE-T | 10 Mbps | Cat-3 twisted pair |
| 100BASE-TX (Fast Ethernet) | 100 Mbps | Cat-5 twisted pair |
| 1000BASE-T (Gigabit) | 1 Gbps | Cat-5e/6 twisted pair |
| 10GBASE-T | 10 Gbps | Cat-6a twisted pair |
| 10GBASE-SR, LR, etc. | 10 Gbps | Multimode/single-mode fiber |
| 40G, 100G, 400G | as named | Fiber |

For most home/office networks, you're on 1Gbps or 2.5/10Gbps copper. Data centers use 10G/25G/40G/100G+ fiber.

## Ethernet switches

A **switch** is a layer-2 device that forwards frames between ports. It maintains a **MAC address table** (which MAC is reachable via which port) and forwards each incoming frame only to the port where its destination lives.

```
   ┌──────────┐    ┌──────────┐
   │ Device A │────┤  Switch  ├────┐
   │ MAC: aa  │    │          │    │
   └──────────┘    │          │    │
                   │   Port 1 ◄────┤
                   │   Port 2 ◄────┤
                   │   Port 3 ◄────┤
                   │   Port 4 ◄────┤
                   └──────────┘    │
                                  ┌──────────┐
                                  │ Device B │
                                  │ MAC: bb  │
                                  └──────────┘
```

Switches **learn** the table from observed traffic:
- See frame with source MAC `aa` arrive on port 1 → remember "MAC aa is on port 1".
- See frame addressed to MAC `bb` → forward only to whichever port `bb` is on.

If the destination MAC is unknown, the switch **floods** — forwards to all ports except the source. This is how it discovers where unknown devices are.

Switches turn an Ethernet from "all devices share a medium" to "each device has a dedicated link to the switch." This is why modern LANs don't have collisions.

### VLANs — virtual LANs

A switch can be logically partitioned into VLANs — separate broadcast domains on the same physical hardware. Useful for:
- Isolating departments (HR, engineering) on the same physical network.
- Multi-tenant data centers.
- Reducing broadcast traffic.

Frames carry an 802.1Q VLAN tag identifying which VLAN they belong to.

### Spanning Tree Protocol

When you connect multiple switches in a loop (for redundancy), broadcasts would loop forever. **STP** (Spanning Tree Protocol) builds a logical tree of the switches, disabling redundant links until needed. If a link goes down, STP re-converges and brings up a backup link.

Modern alternatives (RSTP, MSTP, TRILL, SPB) are faster. Cloud / SDN replaces STP with software control.

## Wi-Fi (802.11) — the wireless cousin

Wi-Fi is the dominant wireless data-link technology. Speeds and standards have evolved:

| Generation | Standard | Max throughput |
|---|---|---|
| Wi-Fi 4 | 802.11n | 600 Mbps |
| Wi-Fi 5 | 802.11ac | 3.5 Gbps |
| Wi-Fi 6 | 802.11ax | 9.6 Gbps |
| Wi-Fi 7 | 802.11be | 40+ Gbps |

Key Wi-Fi properties:

- **CSMA/CA** for medium access.
- **Frames are larger** than Ethernet (because of management/ACK overhead).
- **Link-layer reliability** — ACKs and retries (unlike Ethernet).
- **Encryption** (WPA2, WPA3) handled at the link layer.

From the application's perspective, Wi-Fi and Ethernet look identical — same IP layer above, same TCP above that. The Wi-Fi link is just lossier and more variable than wired.

## MAC vs IP — the layered story

Why do we need both MAC addresses and IP addresses?

| | MAC | IP |
|---|---|---|
| Layer | Data link | Network |
| Scope | Local (single network segment) | Global (entire internet) |
| Format | 48 bits hexadecimal | 32 bits (v4) / 128 bits (v6) |
| Assigned by | Manufacturer | DHCP / static config |
| Lifetime | Permanent | Can change |
| Use | Forward frame on a LAN | Route packet across networks |

Both addresses appear in **every packet** on a LAN — MAC in the Ethernet header, IP in the IP header inside. When the packet leaves the LAN and crosses a router, **the IP stays the same; the MAC changes** to that of the next-hop router.

That's a useful debugging insight: capture a packet on either side of a router and the IP source/dest match, but the MAC source/dest are different.

## When you actually touch the data link layer

Most backend engineers don't. But:

- **Switch / VLAN config** — when setting up data center networks.
- **MTU debugging** — when VPNs cause inexplicable connection failures.
- **WAN optimization** — link-layer compression on slow links.
- **Wi-Fi capacity planning** — when the office Wi-Fi can't keep up.

For 99% of backend work, the data link layer just works. But knowing the layer exists, what frames are, and how MACs vs IPs differ — that's part of being literate about the stack you build on.

## End of networking

This is the full network stack — from "what is the internet" (2.1) down to "frames on the wire" (2.8). You can confidently say what each layer does, what the major protocols are, and where you'd intervene if something broke.

Next: architecture and scalability — applying this networking foundation to system-design questions.
