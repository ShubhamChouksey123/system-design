# Back-of-the-Envelope Estimation — Worked Examples

> Companion to [back-of-the-envelope-estimation.md](./back-of-the-envelope-estimation.md).
> Each example follows the framework: **state assumptions → apply formula → conclude with an architectural takeaway.**

**Reminders you'll use throughout:**
- `1 day ≈ 86,400 s ≈ 10^5 s`
- `Peak ≈ 2 × Average`
- `1 byte = 8 bits` → network in bits/s, storage in bytes. `1 Gbps = 125 MB/s`.
- **Bitrate** = data consumed per second of playback (in bits/s, e.g. `5 Mbps` for 1080p video). `data = bitrate × duration` — multiply by seconds watched to get bytes, then divide by 8. Higher bitrate = sharper video + more bandwidth/storage.
- Storage powers: KB → MB → GB → TB → PB → **EB** (each ×1000).
- Replication factor **×3** is a common default.

> ⚠️ **Assumptions are illustrative.** Real companies' numbers differ; interviewers care that you *state* your assumptions and reason cleanly, not that you memorize the "true" figure.

---

## 1. Storage — Photo-Sharing App (1 million users)

### Assumptions

| Assumption | Value |
|---|---|
| Total users | 1,000,000 |
| Daily active (DAU) | 50% → 500,000 |
| Photos uploaded per DAU/day | 2 |
| Avg photo size (original + thumbnails) | 2 MB |
| Replication factor | ×3 |

### Math
```
Photos/day     = 500,000 DAU × 2            = 1,000,000 photos/day
Raw storage/day= 1,000,000 × 2 MB           = 2,000,000 MB = 2 TB/day
With ×3 replic = 2 TB × 3                    = 6 TB/day

Per year (raw) = 2 TB × 365                  ≈ 730 TB ≈ 0.73 PB/year
Per year (×3)  = 0.73 PB × 3                  ≈ 2.2 PB/year
```

### Takeaway
Even a "small" 1M-user app produces **~0.7 PB/year** of photos (~2 PB replicated). This immediately rules out a single disk/DB — you need **object/blob storage** (S3-style) plus a **CDN** for delivery. Metadata (who/when/caption) is tiny by comparison and lives in a regular DB.

---

## 2. Bandwidth — Video Streaming App (1 million DAU)

### Assumptions

| Assumption | Value |
|---|---|
| DAU | 1,000,000 |
| Avg watch time / user / day | 1 hour |
| Video bitrate (1080p) | 5 Mbps |

### Math (via total data, then average rate)
```
Data per user/day = 5 Mbps × 3,600 s = 18,000 Mb = 18,000 / 8 = 2,250 MB ≈ 2.25 GB
Total egress/day  = 1,000,000 × 2.25 GB ≈ 2.25 PB/day (outbound)

Average bandwidth = 2.25 PB / 86,400 s
                  = 2.25 × 10^15 B / 86,400
                  ≈ 2.6 × 10^10 B/s = 26 GB/s ≈ 208 Gbps
Peak (~2×)        ≈ 400+ Gbps
```
Cross-check via concurrency: `1M watch-hours/day ÷ 24 h ≈ 41,700 concurrent streams × 5 Mbps ≈ 208 Gbps`. ✅ Same answer.

### Takeaway
**~200 Gbps average, ~400+ Gbps peak** egress. No single origin server can serve this. You need a **CDN** to cache/serve video near users, **adaptive bitrate** (drop to 1–2 Mbps on poor networks to cut bandwidth), and egress cost becomes a top budget line.

---

## 3. Compute — Number of Servers (social media, 10 million DAU)

### Assumptions

| Assumption | Value |
|---|---|
| DAU | 10,000,000 |
| Requests / user / day (feed loads, likes, posts) | 50 |
| QPS one app server handles | 1,000 |
| Redundancy | ×2 headroom (peak + failover) |

### Math
```
Requests/day = 10,000,000 × 50            = 500,000,000 req/day
Average QPS  = 500M / 86,400              ≈ 5,800 QPS
Peak QPS     = 2 × 5,800                  ≈ 11,600 QPS

Servers (peak) = 11,600 / 1,000           ≈ 12 servers
With ×2 headroom for failover + spikes     ≈ 24 servers
```

### Takeaway
You need on the order of **~12 servers to handle peak, ~24 with redundancy** — a modest fleet behind a **load balancer**, not one giant box. The estimate also shows the sensitivity: if per-server QPS is really 500 (heavier requests), you double the fleet. Always state the per-server QPS assumption — it's the biggest lever.

---

## 4. Storage — All Tweets for 1 Year

### Assumptions (Twitter-scale, from the concept doc)

| Assumption | Value |
|---|---|
| DAU | 150,000,000 |
| Tweets / user / day | 2 |
| Text row size (id 8 B + text ~150 B + metadata ~100 B + row and index overhead ≈ 300–500 B, rounded up) | ~1 KB |
| Tweets with media | 10% |
| Avg media size | 1 MB |
| Replication factor | ×3 |

### Math
```
Tweets/day       = 150M × 2 = 300M tweets/day

Text storage/day = 300M × 1 KB = 300 GB/day
Text/year        = 300 GB × 365 ≈ 110 TB/year

Media/day        = 300M × 10% × 1 MB = 30 TB/day
Media/year       = 30 TB × 365 ≈ 11 PB/year

Total/year (raw) ≈ 110 TB + 11 PB ≈ 11 PB/year   (media dominates)
Total/year (×3)  ≈ 33 PB/year
```

### Takeaway
**Media dwarfs text by ~100×** (11 PB vs 110 TB). Store text/metadata in a sharded DB (cheap, ~110 TB is manageable; ×3 replication ≈ 330 TB); push media to **blob storage + CDN**. When one component dominates an estimate, that's the one that drives the architecture — here, media storage.

---

## 5. Bandwidth — YouTube Video Streaming (global)

### Assumptions

| Assumption | Value |
|---|---|
| Watch time (YouTube's own public stat) | ~1 billion hours/day |
| Avg bitrate | 5 Mbps |

### Math — Method 1: total data per day, then divide by seconds
```
Data per watch-hour = 5 Mbps × 3,600 s = 18,000 Mb = 2,250 MB ≈ 2.25 GB
Total egress/day    = 1 × 10^9 hours × 2.25 GB ≈ 2.25 × 10^9 GB = 2.25 EB/day

Average bandwidth   = 2.25 EB / 86,400 s
                    = 2.25 × 10^18 B / 86,400
                    ≈ 2.6 × 10^13 B/s = 26 TB/s ≈ 208 Tbps
Peak (~2×)          ≈ 400+ Tbps
```

### Math — Method 2: concurrent streams × bitrate
Watch-hours per day ÷ 24 hours gives the **average number of people watching at the same moment**. Multiply by the bitrate of one stream.
```
Concurrent streams = 1 × 10^9 watch-hours/day ÷ 24 h ≈ 41,700,000 (~42M)
Average bandwidth  = 41.7M streams × 5 Mbps
                   ≈ 208 × 10^6 Mbps = 208 Tbps
```
Both methods give **~208 Tbps**, so the answer cross-checks. Method 2 is faster to say aloud and also gives a second number to use: **~42M concurrent streams**, which sizes the edge and CDN fleet.

### Takeaway
**~200 Tbps average** — a *thousand times* Example 2's single-app scale. Impossible from centralized datacenters. This is why YouTube runs **Google Global Cache** nodes inside ISPs, aggressive **multi-resolution transcoding + adaptive bitrate**, and pre-positions popular content at the edge. At this scale, bandwidth *is* the architecture.

---

## 6. Storage — All Photos Uploaded to Facebook in 1 Year

### Assumptions

| Assumption | Value |
|---|---|
| DAU | 2,000,000,000 (2B) |
| Photos uploaded / DAU / day | 0.2 (1 in 5 users posts a photo) |
| Avg stored size (multiple resolutions per photo) | 2 MB |
| Replication factor | ×3 |

### Math
```
Photos/day      = 2B × 0.2 = 400,000,000 photos/day  (≈ matches FB's ~350M+/day)

Storage/day     = 400M × 2 MB = 800,000,000 MB = 800 TB/day ≈ 0.8 PB/day
Storage/year    = 0.8 PB × 365 ≈ 290 PB/year (raw)
Storage/year ×3 ≈ 870 PB/year ≈ ~0.9 EB/year
```

### Takeaway
**~290 PB/year raw, ~0.9 EB/year replicated** — exabyte scale. Requires a purpose-built **distributed blob store** (Facebook built *Haystack* exactly for this), tiered storage (hot vs. cold/"warm" storage like their *f4* system for rarely accessed photos), and heavy dedup/compression. The lever here is *photos-per-user-per-day* × *avg size* — halving either roughly halves the bill.

---

## 7. Compute — Number of WebSocket Servers (online game, 5 million DAU)

### Assumptions

| Assumption | Value |
|---|---|
| DAU | 5,000,000 |
| Time with an open socket / user / day | 100 min (10 games × 10 min) = 6,000 s |
| Messages per connection (sent + received) | ~1 msg/s while playing |
| Heartbeat | 1 ping per 25 s (negligible) |
| Memory per connection | ~20 KB |
| One gateway node | 16 GB RAM, ~50% usable for sockets; file-descriptor limit raised to 1M |
| Message capacity of one node (TLS + JSON) | ~50K msg/s |
| Target utilization | ≤ 70% of the limit (room for a failed node and a reconnect storm) |

### Math
```
Concurrent connections (Little's law)
  = DAU × connected seconds / seconds per day
  = 5,000,000 × 6,000 / 10^5            = 300,000 average
Peak (~2×)                              = 600,000

Three limits per node — the smallest one decides:
  Memory   : 8 GB / 20 KB               = 400,000 connections
  File desc: 1,000,000 limit            = 1,000,000 connections
  Messages : 50,000 msg/s / 1 msg/s     =    50,000 connections   ← the limit

Nodes at the limit   = 600,000 / 50,000          = 12
Nodes at 70% target  = 600,000 / (50,000 × 0.7)  ≈ 17 → 18

Presence registry (user → gateway)
  Entries  = 600,000 × ~100 B            ≈ 60 MB
  Writes   = 600,000 refreshes / 25 s    ≈ 24,000 writes/s
```

### Takeaway
You need **about 12 gateways at the limit, 18 with headroom** — and the limit is the **message rate, not the socket count**: memory and file descriptors would allow 400K+ sockets per node, but TLS and JSON handling run out at ~50K. The **messages per connection per second** is the biggest lever: a busy group chat at 5 msg/s would cut a node to ~10K connections and the fleet grows to **~60+ nodes**. Two side effects: losing 1 of 18 nodes drops ~33K sockets that reconnect together, so clients need **backoff with jitter**; and heartbeat refreshes make the **presence registry a ~24K writes/s** store (one Redis node, but not a database). See [WebSockets](../04-apis/websockets.md) and [Session 21](../../practice/21-session/README.md).

---

## Cross-Example Patterns (what interviewers want you to notice)

1. **One term usually dominates.** Media > text (Ex. 4); egress > everything for streaming (Ex. 2, 5). Find the dominant term and design around it. For WebSockets (Ex. 7) the limit is message rate, not socket count.
2. **Scale changes the answer qualitatively.** 200 Gbps (Ex. 2) → load balancer + CDN. 200 Tbps (Ex. 5) → edge caches inside ISPs. Same formula, different architecture.
3. **Every estimate hinges on 1–2 assumptions.** Per-server QPS (Ex. 3), bitrate (Ex. 2/5), photos-per-user (Ex. 6), messages per connection per second (Ex. 7). Call these out — they're where the interviewer probes.
4. **Always end with the decision.** The number is only useful because it forces a choice: shard vs. single DB, CDN vs. origin, blob store vs. filesystem.
