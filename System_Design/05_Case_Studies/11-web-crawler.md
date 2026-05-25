# 5.11 — Web Crawler

> Systematically fetch billions of pages on the web. The classic distributed-systems problem: a **URL frontier** with politeness constraints, **dedup at scale** (Bloom filters in production), and **crawler traps** that try to break you.

## Requirements

**Functional**:
- Take a seed URL set; recursively fetch reachable pages.
- Respect robots.txt.
- Build a searchable index of the web.
- Modular: extensible to new content types.

**Non-functional**:
- Scale: 15 billion pages in 4 weeks.
- Avoid overloading any single website (politeness).
- Resilient to crashes (resume after failure).

## Estimation

- 15 B pages in 4 weeks → 15B / (4 × 7 × 86400) ≈ **6200 pages/s**.
- Avg page: 100 KB + 500 B metadata.
- Storage: 15 B × ~100 KB = **1.5 PB raw**; ~2 PB with 70% headroom.
- URL dedup state: 15 B URLs × 4-byte checksum = 60 GB.
- Document dedup state: 15 B docs × 8-byte checksum = 120 GB.

The bandwidth and dedup are the constraints, not CPU.

## Architecture overview

```
[Seed URLs]
     │
     ▼
┌─────────────────────────────────────────────┐
│ URL frontier (distributed, prioritized)     │
└─────────────────────────────────────────────┘
     │
     ▼
[Fetcher pool] ─► [Document Input Stream (DIS)]
     │                       │
  (DNS)                      ▼
                  [Dedup test (Bloom filter)]
                             │
                  ┌──────────┼──────────┐
                  ▼          ▼          ▼
            [HTML proc.] [Img proc.] [Other]
                  │          │
                  ▼          ▼
            [URL Extractor]   [Storage]
                  │
                  ▼
           [URL filter / dedup]
                  │
                  ▼
            [back into frontier]
```

## Components

### 1. URL Frontier

A queue (FIFO + priority) of URLs to fetch. **Two competing requirements**:

- **Breadth-first ordering** (BFS) for general coverage.
- **Politeness**: don't slam any single domain.

Production solution: **two-tier queue per crawler**.

```
For each crawler thread:
  - Per-host sub-queues (FIFO).
  - A scheduling layer that respects per-host rate limits.

When a URL is dequeued:
  - Pick the next sub-queue that's past its rate-limit cooldown.
  - Fetch.
```

This ensures one host is hit by at most one crawler thread at a time.

### 2. DNS resolver

DNS is a major bottleneck. 15 B URLs → 15 B DNS lookups would saturate DNS infrastructure. Solutions:

- **Per-crawler local DNS cache** with TTL respect.
- **Dedicated internal DNS resolver** (BIND, Unbound) with massive cache.
- Some crawlers run their own recursive resolver.

### 3. Fetcher

HTTP client that:
- Respects robots.txt (cache the file per-host).
- Sets a custom User-Agent (e.g., `MyBot/1.0; +http://example.com/bot`).
- Reasonable timeouts (5-30 s).
- Follows redirects (with cycle detection).
- Limits per-fetch size (don't download a 5 GB file because some site is misconfigured).

### 4. Document Input Stream (DIS)

A buffered abstraction wrapping the fetched bytes. Multiple processors (HTML, image, video) consume the same data without re-fetching.

```
Worker:
  url = frontier.dequeue()
  bytes = fetcher.get(url) into DIS
  if dedup.is_duplicate_document(DIS):
      skip
  for proc in processors_for_mime(DIS.mime):
      proc.process(DIS)  # extract links, save to storage, etc.
```

DIS caches small docs in memory; larger ones spill to a temp file. Multiple processors can re-read.

### 5. Dedup tests

Two distinct dedup needs:

- **URL dedup**: have we *seen* this URL before? Test against the frontier and visited set.
- **Document dedup**: is this content identical to something we've already saved?

#### URL dedup

- Compute checksum of canonicalised URL (e.g., 4-byte hash).
- Compare against the URL-seen set.

The set is huge — 15 B URLs × 4 bytes = 60 GB. Options:

- **Exact set**: 60 GB across the cluster.
- **Bloom filter**: ~18 GB at 1% false-positive rate. Trades 1% missed-URLs for memory savings. Acceptable.

Bloom filter wins in practice. See [3.5](../03_Distributed_Systems_Theory/05-bloom-filters.md).

#### Document dedup

- Compute 64-bit checksum of document body.
- Compare against doc-seen set.
- 15 B × 8 B = 120 GB. Bloom filter again at ~24 GB with 1% FP.

### 6. URL Filter

After extracting links:
- Normalise (canonicalise URL: strip session params, lowercase host).
- Filter by URL filter rules (drop forbidden domains, drop non-HTTP schemes).
- Check robots.txt allowance.
- Check URL-dedup.
- If new, push to frontier.

### 7. Storage

- Documents stored compressed.
- Indexed for search (separate pipeline).
- Object storage (HDFS, S3) for bulk; metadata DB for URL → location mapping.

## Distribution

The crawler is distributed across many machines. Each machine handles a subset of hosts (sharded by domain hash).

```
URL → hash(canonical_host) → owner machine
```

This way:
- A single machine handles all URLs of "example.com" — easy politeness enforcement.
- Adding/removing machines uses consistent hashing.

## Politeness and robots.txt

Critical for not getting your IP banned.

- Cache robots.txt per host (TTL e.g. 1 day).
- Rate-limit: 1 request per host per N seconds (configurable; respect `Crawl-Delay` directive).
- Identify clearly: User-Agent with a contact URL.
- Honor `Disallow` rules.

## Checkpointing

A 4-week crawl can fail mid-way. **Snapshot state**:

- Per worker: current sub-queue, in-flight URLs, last completed.
- Frontier state: which URLs are pending.
- Dedup state: bloom filter snapshots.

Periodic snapshots (every hour). On crash, resume from the latest.

Implementation: each worker writes its snapshot to a remote durable store (S3, HDFS).

## Crawler traps

Some sites maliciously trap crawlers:

- **Symlink cycles** in filesystems / URL paths.
- **Calendar generators**: `/calendar/2026/05/25` → `/calendar/2026/05/26` → … forever.
- **Spam mirror sites** designed to flood crawlers.

Defences:

- **Depth limit** per host.
- **URL pattern detectors** — if a host generates >1M URLs with a similar pattern, suspect.
- **Anomaly detection** — host suddenly grows 100×.
- **Manual blocklist** of known traps.

## What to deep-dive

- **URL frontier** with per-host sub-queues and politeness.
- **Dedup at scale** — Bloom filters; the math.
- **DNS** as a bottleneck.
- **Crawler traps** — detection.
- **Politeness** — robots.txt, rate limits, User-Agent.
- **Distribution** — hash by host; consistent hashing.

## Failure modes

- **Crawler instance dies**: checkpoints + replay; consistent hashing redistributes URLs.
- **Frontier shard dies**: replicated frontier; another shard catches up.
- **Single host overloaded**: politeness limits prevent us from doing that, but if we're DOSing them, back off further.
- **Crawler trap blowup**: 100× URLs from one host; suspend the host; alert operators.

## Why use Bloom filters here

For 15B URLs, exact dedup memory is 60 GB. Bloom filter at 1% FP is ~18 GB. **1% false-positive means ~1% of new URLs are mistakenly skipped** (the filter says "we've seen it" when we haven't).

For a crawler, this is acceptable — those URLs would have been found anyway (since the web is densely linked). We lose 1% coverage; we save 70% memory.

False *negatives* are impossible in Bloom filters, which is the right safety: a URL we *have* seen is never re-crawled. The duality is exactly what crawler dedup needs.

## Summary

| Decision | Choice |
|---|---|
| Frontier | Per-host sub-queues + scheduling layer for politeness |
| Distribution | Hash-by-host across machines; consistent hashing |
| Dedup | Bloom filters (URL + document) |
| DNS | Local cache + dedicated resolver |
| Fetch | Respect robots; sane timeouts; rate-limit per-host |
| DIS | Buffered, multi-reader, mime-dispatched |
| Storage | Object storage + metadata DB |
| Checkpoint | Periodic snapshots |
| Traps | Depth limits + pattern detection |

The web crawler is the textbook problem for Bloom filters, queue-based scheduling, and politeness. **Mention the Bloom filter explicitly**; it's the signature insight.

Next: Facebook Newsfeed — fanout-on-write vs on-load.
