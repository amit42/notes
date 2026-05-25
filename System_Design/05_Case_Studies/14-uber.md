# 5.14 — Uber Backend

> Like Yelp, but the points move. Drivers report their location every few seconds; passengers see nearby drivers in real-time. The QuadTree from [5.13](./13-yelp.md) needs **fast updates without re-balancing for every report**, plus **real-time push to subscribed clients**.

## Requirements

**Functional**:
- Drivers periodically report (lat, long, available?).
- Passengers see nearby available drivers.
- When passenger requests a ride: notify nearest drivers; first accepter wins.
- During the ride: both see each other's live location.
- On completion: driver becomes available.

**Non-functional**:
- Real-time updates (~3-second resolution).
- Low-latency notifications.

## Estimation

- 300M passengers; 1M drivers; 500K daily active drivers.
- Each active driver reports every 3 s → 500K / 3 ≈ **167K updates/s**.
- 1M rides/day → ~12/s avg, much higher at peaks.
- Average subscribers per driver: 5 passengers (those near them, looking at the map).
- Notification bandwidth: 5 × 500K × 19 bytes/s ≈ **48 MB/s** broadcasting locations.

## The problem with QuadTree updates

The Yelp QuadTree assumes mostly-static points. Here, every 3 s, every driver moves → potentially a re-balance.

For 167K updates/s × O(log N) tree operations:
- Each update: find old leaf, remove driver, find new leaf, insert. Potentially split.
- That's a lot of tree churn.

## Solution: decouple location from QuadTree

Two data structures:

1. **DriverLocationHT** — a hash table: `driver_id → (lat, lng, last_update_ts)`. Updates in O(1). Stores **current** position.
2. **QuadTree** — updated **lazily**, every 10-15 seconds. Reflects approximate driver locations for proximity queries.

When a driver reports:
- Update DriverLocationHT immediately.
- Mark driver as "moved" for next QuadTree update batch.
- Notify subscribed passengers (push).

When QuadTree updates:
- For each "moved" driver: remove from old leaf; insert to new leaf.
- Batched across many drivers; cheap.

The 10-15s QuadTree lag is acceptable — passenger map shows current driver positions from DriverLocationHT (real-time); QuadTree only used for the initial "find nearby drivers" lookup.

### Memory

For 1M drivers:
- DriverLocationHT: 1M × 35 bytes (id + lat + lng + ts) = **35 MB**. Tiny.
- QuadTree: same as Yelp scale, ~10 MB internal + ~24 MB driver entries.

## Notification flow — push model

When passenger opens the app:
1. Query QuadTree for nearby drivers.
2. Subscribe to updates for those driver IDs.
3. When each driver updates: server pushes new location.

### Subscription map

```
subscriptions[driver_id] = set of passenger connections subscribing
```

Memory: 500K drivers × 5 subscribers × ~16 bytes per (driver_id, passenger_id) = ~40 MB.

When driver_42 sends update:
1. Update DriverLocationHT.
2. Look up `subscriptions[42]`.
3. Push to each subscriber.

### Bandwidth: 5 × 500K × 19 B/s = 47.5 MB/s

Spread across many notification servers; each handles a fraction.

## Notification flow — pull model

Alternative: passengers poll every 5 s for nearby driver locations.

Pros:
- Simpler (no subscription state).
- Handles "new driver entering my area" naturally.

Cons:
- Higher latency.
- More queries.

In practice: **hybrid**. Passengers subscribe to nearby drivers (push); also poll a "what's around me now?" query periodically.

## Sharding

Same trade-offs as Yelp:

- By region: queries efficient; hot regions (downtown) hot shards. Mitigate by replicating.
- By driver_id: random; scatter-gather.

For Uber: by region, with hot regions replicated.

## Ride request workflow

```
1. Passenger taps "request ride."
2. Aggregator looks up nearby available drivers in QuadTree.
3. Aggregator selects top 3 (by proximity + rating).
4. Notify those 3 drivers simultaneously.
5. First to accept wins; others get "cancelled" notification.
6. If none accept in 10 s: notify next 3.
7. Notify passenger of match + driver location.
8. Open a real-time channel for live location updates.
9. On ride complete: driver re-enters available pool.
```

### Why notify multiple drivers

Single-driver notification works in 80% of cases, but if the driver doesn't see/respond, the passenger waits. Multi-driver notification with first-accept-wins improves match latency.

## Repartitioning the QuadTree

Drivers move; once-balanced grids may become unbalanced. Yelp re-partitions infrequently; Uber must do it more often.

Strategy: **threshold + tolerance**. Don't split a grid until 10% past max; don't merge until 10% below min. Reduces oscillation.

## Data persistence

Driver location is **ephemeral** — we don't need to durably store every report. Keep in memory (Redis or in-process). Persist only:
- Driver registration / availability state.
- Ride records.
- Trip routes (post-hoc).

If a Driver Location server dies: drivers re-register; passengers re-subscribe. ~30s blip.

For ride routes (the audit trail): persist to durable storage continuously.

## Fault tolerance

- **Driver Location server dies**: drivers reconnect; brief blip.
- **Notification server dies**: clients reconnect; brief blip.
- **QuadTree server dies**: replicas serve; rebuild from DriverLocationHT.
- **Subscription state lost**: clients re-subscribe.

The key insight: location is **ephemeral**; clients can always re-establish. Don't try to make ephemeral state strongly durable; you'll add latency for no benefit.

## Real-time map during a ride

After match:
- Both driver and passenger open a WebSocket / long-poll connection.
- Driver streams location every 3 s.
- Server forwards to passenger.
- Same in reverse (passenger location optional).
- On any 30-second disconnect: re-establish.

## Surge pricing (briefly)

Compute supply / demand per region in real-time; raise prices in high-demand areas. Streaming computation (Flink) on the location-update stream.

## What to deep-dive

- **DriverLocationHT + lazy QuadTree** — the central trick.
- **Subscription / notification model** — push vs poll vs hybrid.
- **Sharding** by region with hot-region replicas.
- **Ride matching** — top-K nearest, multi-driver notification.
- **Failure handling** — ephemeral state is OK.

## Common pitfalls

- **Updating QuadTree on every driver report** — too expensive.
- **Persisting every location update** — wasted I/O.
- **Hot region not replicated** — downtown SF tips over Friday night.
- **Single-driver notification** — high abandon rate.
- **No reconnect logic** — clients see stale driver positions.
- **Synchronous notification** — driver report blocks until all subscribers acked.

## Summary

| Decision | Choice |
|---|---|
| Location store | In-memory hash table (DriverLocationHT) |
| Spatial index | QuadTree, updated lazily (10-15 s) |
| Notification | Push (subscribe to nearby drivers) + periodic poll |
| Sharding | By region; hot regions replicated |
| Persistence | Ephemeral location not persisted; rides are |
| Matching | Top-3 nearest, first-accept-wins |
| Failure | Clients reconnect; ephemeral state OK to lose briefly |

Uber is Yelp's "moving points" cousin. The key innovation: **decouple real-time location updates (cheap O(1) hash table)** from **spatial index (expensive QuadTree updated lazily)**. The pub/sub model from Messenger reappears for client notifications. Both are signature moves in the design.

Next: Ticketmaster — concurrency control under contention.
