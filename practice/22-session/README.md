# Session 22 — Proximity Server (Yelp / Foursquare style) · ✅ 7.0/10

> A brand-new read-heavy geospatial problem — find nearby places by category, location and radius, with real-time updates — scored **7.0/10** and called **Lean Hire** by the platform (numerically a Pass, qualitatively a lean). What landed: the agenda on the canvas first, good scoping questions (admin side, categories, radius, how fresh updates must be), an estimate that decided something (5K searches/s average against 40 writes/s, and 40 GB that fits in memory), **geohash precision picked by radius and the 8 neighbour cells** once prompted, an event-driven cache update path (Kafka → cache update worker), **two caches** (search and business), an honest comparison of geohash, quadtree, S2 and even grids, and a monitoring list with Kafka lag and cache hit ratio. What cost points: the **neighbour-cell and cell-density limits came only when prompted**; a **cold or fully lost cache was dismissed as "very rare"**; the prompt's **"millions of queries per second" was never reconciled with the 10K peak** the estimate produced; the cache load was never sized (each search reads 9 cells); nothing **filters by exact distance** after the 9-cell read; the **API had no pagination, ranking or error contract**; the **DB-to-Kafka step is a dual write** and the worker never updates the business cache; and failure modes came **only when asked**, the platform's own top note again. Design (7.0) and Communication (7.5) each fell 0.5 from S21; the other axes held.

| | |
|---|---|
| **Problem** | Design a proximity server like Yelp or Foursquare that finds nearby places of interest from the user's location, handles millions of queries per second and supports real-time updates |
| **Focus** | A read-heavy lookup keyed by grid cell — geohash plus category — and a cache that the database cannot replace on a cold start |
| **Overall** | **7.0 / 10** — ✅ numerically *(platform's verdict: **Lean Hire**)* — flat against S21's 7.0 on another brand-new problem |
| **Weakest areas** | Problem-Solving (6.5) — geohash edge cases and the density limit needed prompts, cache loss was waved away; then Requirements, Design and Scale & Trade-offs (7.0 each) — an unreconciled "millions of QPS", an undersized cache story, and thin API and sharding answers |
| **Full transcript** | [`script.md`](./script.md) (raw interview log) |

## The problem

> Design a **proximity server (like Yelp or Foursquare)** that can efficiently **find nearby places of interest based on user location**. The system should handle **millions of queries per second** and support **real-time updates**.

What it really tests: a **spatial index** (how to turn "within 1 km of me" into a key lookup), the **edge cases of that index** (a user near a cell border, a dense city cell, a radius larger than a cell), a **cache-first read path** that must survive a cold start, and an **update path** that keeps the cache fresh without a dual write. The platform's own scope: a global business set of about 200 million, 50+ categories, a custom radius with a default, and new or moved businesses visible within minutes.

## Terminology

| Term | Meaning |
|---|---|
| **Geohash** | A short string that names a grid cell on the map; a longer string is a smaller cell, and two places with the same prefix are near each other. |
| **Precision** | The length of the geohash. About 4 characters ≈ 20–40 km, 5 ≈ 5 km, 6 ≈ 1.2 × 0.6 km, 7 ≈ 150 m. |
| **Neighbour cells** | The 8 cells around the user's cell. Query the user's cell plus these 8, because a place just across a border has a different prefix. |
| **Exact-distance filter** | After the 9-cell read, compute the real distance (haversine) and drop places outside the radius. Cells are a coarse first cut. |
| **Quadtree / S2 / H3** | Other spatial indexes. A quadtree splits a cell again when it holds too many places, so dense areas get small cells. S2 and H3 are fixed hierarchical grids. |
| **Search cache** | Redis keys `cell:{geohash}:{category}` that hold the places in a cell. |
| **Business cache** | Redis keys `business:{id}` that hold the details of one place. |
| **Cold start** | The cache is empty (new deploy, restart, total loss). Every request misses and hits the database. |
| **Single flight** | Many requests for the same missing key share one database query. |
| **Outbox** | A row written in the same transaction as the business change, then published to Kafka, so the change and its event cannot disagree. |
| **Cursor pagination** | The client sends the position of the last item it saw, not a page number, so pages stay stable while data changes. |

## Requirements & estimation

- **Functional** — a user searches nearby businesses by **category, location and radius**; **50+ categories**; a user reads all details of one business by id; a **business owner** creates, updates and deletes a business. Good scoping came from four clarifying questions that changed the design: should the **admin side** be included, **one category or many**, **fixed or custom radius**, and **how fresh** must updates be (answer: new or moved businesses within minutes, rating changes can lag). Missing: **result ranking and sorting**, **pagination**, search by name or keyword, an "open now" filter, and what the radius maximum is.
- **Non-functional** — fast search (low latency), real-time updates, highly available, reliable, scalable. Right words, no numbers: no latency target, and no CP-versus-AP split was stated.
- **Estimation** — 200M businesses, 50 categories, 100M DAU, 5 searches per user per day. Searches `100M × 5 / 86,400 ≈ 5K/s`, **peak 10K/s**; writes `200M × 2% / 86,400 ≈ 40/s`, **peak 80/s**; storage `200M × 200 B = 40 GB`. This is clean and decision-capable: **125:1 read to write** means a cache, and **40 GB fits in memory**. Three problems remain:
  - **"Millions of queries per second" was never reconciled.** The prompt says millions; the estimate says 10K, about 100× lower. A senior either challenges it ("5 searches per user gives 10K peak — should I assume heavier use, such as map pans?") or sizes for it. The interviewer did not push, but the gap sat on the canvas.
  - **The cache load was never sized.** One search reads 9 cells plus a business fetch, so the real peak is about **100K cache commands/s**, which sets the shard count. No cache size was given either.
  - **Nothing was said about a cold cache.** An empty cache sends `10K × 9 = 90K` queries/s to a database that cannot take them.
- **API and schema** — the schema was written (business table with id, longitude, latitude, address, rating, **category added after a prompt**, geohash, created and updated times; indexes on id and geohash; the search cache key `geohash_category → [business_ids]`). The API was only paths on the diagram arrows: `GET /search`, `POST`, `PUT`, `DELETE` and `GET /business/{id}`. No request or response shape, no pagination, no error codes.

![Requirements canvas for a proximity server. The agenda lists functional requirements, non functional requirements, estimations, architecture, walkthrough, API design and DB schema, trade offs, and logging monitoring and alerts. Actor user: search nearby businesses by category, location and radius, support 50 plus categories like restaurants and clinics, and get all information of a given business. Actor business owner: create, update and delete a business and its details. Non functional: fast search with low latency, real time update after business update, highly available, reliable and scalable. Estimations: 200 million businesses, 50 categories, 100 million daily active users, 5 searches per user per day, about 5 thousand searches per second and 10 thousand at peak, business updates 2 percent of businesses per day about 40 writes per second and 80 at peak, 200 bytes per business and 40 GB of storage. DB schema: a business table with id, longitude, latitude, address, rating, category, geohash, created at and updated at, with an index on id and an index on geohash in a SQL database like PostgreSQL. Search cache: geohash and category to a list of business ids. Notes list geohash, Google S2, even grids and quadtree.](./diagrams/requirements.png)

## The design I produced

![Architecture canvas produced in the interview. Users and business owners go through an API Gateway with authentication, authorization and rate limiting. A Search Service that calculates the user geohash gets a list of business ids from a search cache keyed by geohash and category, then bulk fetches business details from a business cache. A Business Read Service reads the business cache. A Business Write Service handles POST, PUT, DELETE and GET on business and writes to a Business DB primary writer instance that replicates to a secondary reader instance, which serves business cache misses. The Business Write Service also writes an update event to a Kafka queue, and a cache update worker reads it and updates the search cache.](./diagrams/architecture.png)

- **Write path** — the owner calls the **Business Write Service**, which writes the **Business DB primary** (PostgreSQL); the secondary replicates it. After a successful write, an **update event goes to Kafka** and a **cache update worker** updates the search cache (for example, deleting a removed business). Event-driven, and it keeps the write path off the read path.
- **Search path** — the gateway authenticates and rate limits; the **Search Service** computes the user's geohash from longitude and latitude, **picks the precision from the radius**, reads the **search cache** (`geohash_category → business ids`), then **bulk fetches details from the business cache**. On a miss it queries the Business DB by geohash. When prompted, it also queries the **8 neighbour cells**.
- **Two caches** — a **search cache** (cell → ids) and a **business cache** (id → details). The split is right: the first answers "who is nearby", the second answers "what is it".
- **Availability** — cache and DB each have a primary and a secondary; services are stateless pods behind a load balancer.
- **Weak spots on the canvas** — the **walkthrough describes a DB fallback on a cache miss, but the Search Service has no arrow to the Business DB**; the **cache update worker has an arrow only to the search cache**, so the business cache is never updated or invalidated; **`GET /business/{id}` is listed on both the Read and the Write service**; the **Kafka queue is unlabeled**; the search cache value is a **list**, which needs a read-modify-write to update; the "RedsiGeo" note on the requirements canvas names a real alternative and then never uses or rejects it; and there is **no cache warmer or cold-start path**.

## Scorecard

Scored by the mock platform. Compared against the previous session (S21).

| Axis | S21 | **S22** | Δ | Note |
|---|:--:|:--:|:--:|---|
| Requirements | 7.0 | **7.0** | — | Both actors named early; sharp questions on categories, radius and freshness; no edge cases (coverage, pagination, ranking) |
| Design | 7.5 | **7.0** | ▼ 0.5 | Clean services, Kafka-fed cache updates, two caches, primary and secondary; thin on the API contract and the cache warming strategy |
| Problem-Solving | 6.5 | **6.5** | — | Good on the radius-to-precision mapping; needed prompts on neighbour cells and cell density; did not raise its own design's limits |
| Scale & Trade-offs | 7.0 | **7.0** | — | Read-heavy shape, stateless scaling and cache replication; a solid comparison of spatial indexes; no sharding, CDN or multi-region depth |
| Communication | 8.0 | **7.5** | ▼ 0.5 | Agenda up front and followed; clear canvas with labeled flows; some answers drifted before reaching the point |
| **Overall** | **7.0** | **7.0** | — | ✅ numerically; platform verdict **Lean Hire** |

> **Same total, same note.** The platform repeated its S21 sentence in other words: "proactively identifying limitations of your own design choices would strengthen this area." The candidate had the knowledge (neighbour cells, quadtree adaptivity, cache replication) and said each of them after a prompt. Moving that sentence from "after the interviewer asks" to "right after you propose the choice" is the whole gap.

## What lost points — and the fix

The platform's own list also had **search result ranking** as a point that was cut off at the end of the transcript.

| What I missed in the room | What a senior would say | Study |
|---|---|---|
| **Geohash limits came only when prompted** — the 8 neighbour cells, then the density problem (dense Manhattan cell versus an empty rural cell) | State the limit **as you propose the choice**: "Choice → Why → Limitation → Mitigation." Pick the **smallest precision whose cell is at least as big as the radius**, then read the user's cell plus the 8 neighbours. For dense cells, **split a cell that holds too many places** into the next precision (a cap of a few hundred ids), or use a quadtree or S2. | [Databases — Fundamentals](../../concepts/05-databases-and-storage/databases-fundamentals.md) · [Redis & Memcached](../../concepts/06-caching/redis-and-memcached.md) |
| **No exact-distance filter** — nine cells are a superset; places in the corners can be farther than the radius | After the 9-cell read, compute the real distance, **drop places beyond the radius**, sort by distance (then rating), and cut the page. Say that the cells are a coarse first cut. | [Databases — Fundamentals](../../concepts/05-databases-and-storage/databases-fundamentals.md) |
| **Cold start and total cache loss** — "pre-populated offline", then "falls back to the DB", then "all cache nodes dead is very rare" | Pick one story: **warm the cache before traffic** (a batch warmer scans the replica), keep **cache-aside with single flight** as a safety net, and **rate limit the DB fallback**. An empty cache sends `10K × 9 = 90K` queries/s to one PostgreSQL, which cannot serve that (an assumption of about 10K queries/s). Plan the recovery; do not call it rare. | [Caching](../../concepts/06-caching/caching.md) · [Resilience Patterns](../../concepts/09-reliability-and-operations/resilience-patterns.md) |
| **"Millions of QPS" never reconciled** — the estimate stopped at 10K peak | Raise it: "Five searches per user per day gives 10K peak. If the real load is 1M QPS, one search reads 9 cells, so that is ~10M cache commands/s, about 100 shards. I would add an in-process cache of hot cells first." Either way, say which number you design for. | [Estimation](../../concepts/01-envelope-estimation/back-of-the-envelope-estimation.md) |
| **Cache load and size never computed** — nothing decided the Redis shard count | Each search is **9 cell reads (one pipeline) + 1 `MGET`** ≈ **100K commands/s at peak**, which is one Redis node's limit, so **3+ shards, with replicas serving reads**. Size: ~200M entries × ~30 B ≈ 6 GB plus ~100M cell keys ≈ 16 GB — RAM is not the limit, ops/s is. | [Redis & Memcached](../../concepts/06-caching/redis-and-memcached.md) · [Estimation](../../concepts/01-envelope-estimation/back-of-the-envelope-estimation.md) |
| **API had no contract** — no request fields, response shape, pagination, ranking or errors (the platform's own note) | `GET /v1/search?lat&lng&radius&category&sort&limit&cursor` → `200 {results:[{id,name,category,lat,lng,distance_m,rating}], next_cursor}`; `400` bad parameters, `429` rate limited. **Cursor pagination**, default sort by distance, `sort=rating` on request. Write endpoints with an `Idempotency-Key` and `If-Match` version (`409` on a conflict). | [API Design](../../concepts/04-apis/api-design.md) |
| **Scaling stopped at "stateless pods" and cache replicas** — no data-size number, no sharding answer (the platform asked for sharding) | Say what the numbers decide: **40 GB and 80 writes/s need no database sharding** — one primary plus two replicas. Name when it changes (reviews, photos, history make the data 100× larger) and the key then: a geohash prefix or region. **Shard the search cache** instead, because its load is ~100K commands/s. Use a **CDN for static content** such as photos, not for search. | [Sharding & Partitioning](../../concepts/05-databases-and-storage/sharding-and-partitioning.md) |
| **The cache update path had gaps** — DB write then a Kafka event is a **dual write**; the worker only updates the search cache; the value is a list | Write the business row and an **outbox row in one transaction**; a relay publishes to Kafka, keyed by `business_id` for per-business order. The worker updates **both caches**. Use a **Set** (`SADD` / `SREM`), which is idempotent; a move or category change is `SREM` from the old key and `SADD` to the new key; a `version` ignores stale events. | [Event-Driven Architecture](../../concepts/07-messaging-and-events/event-driven-architecture.md) · [Apache Kafka](../../concepts/07-messaging-and-events/apache-kafka.md) |
| **Schema and index detail came late** — `category` forgotten, then a separate index per field | Store the geohash at one high precision (8 characters), index `(category, geohash)` and query a shorter precision with a **prefix match**. Say why: one column serves every radius, and the composite index serves the search query. | [Databases — Fundamentals](../../concepts/05-databases-and-storage/databases-fundamentals.md) |
| **Failure modes only when asked** (the platform's top note again) — cache loss, Kafka lag, a hot cell, a worker crash | One sentence per component as you draw it: Redis primary dies → replica is promoted, cache data is derived so nothing durable is lost; worker down → Kafka keeps the events, freshness lags; Search pod dies → another pod serves it. | [Resilience Patterns](../../concepts/09-reliability-and-operations/resilience-patterns.md) |
| **Monitoring covered the infrastructure** — throughput, latency, error rate, Kafka lag, hit ratio, CPU and cache memory were named, with a 70% CPU page | Add the signals of this design: **cell miss rate and DB fallback QPS**, **empty-result rate**, **largest cell size**, **consumer lag as freshness**, search p99 against its target. | [Observability](../../concepts/09-reliability-and-operations/observability.md) |
| **Diagram hygiene** — no arrow from the Search Service to the DB, no worker arrow to the business cache, a duplicate `GET /business/{id}`, an unlabeled Kafka queue, an unexplained "RedsiGeo" note | Draw every edge the walkthrough describes and label the topic (`business.changed`). Either choose Redis GEO or write one line on why not. | [Answer Framework](../answer-framework.md) |

## What went well

- **Agenda on the canvas first** — requirements → estimation → architecture → walkthrough → API and schema → trade-offs → monitoring → testing; it kept the session on rails.
- **Clarifying questions that changed the design** — admin side, one category or many, fixed or custom radius, how fresh updates must be.
- **A decision-capable estimate** — 5K/s against 40 writes/s (read-heavy) and 40 GB (fits in memory), the same insight the platform singled out.
- **Event-driven cache updates** — Kafka and a worker decouple the write path from the cache.
- **Two caches with different jobs** — cell → ids, and id → details.
- **Geohash precision tied to the radius** — a small radius needs a long geohash, a large radius a short one.
- **Neighbour cells, once prompted** — "the user's cell plus the 8 around it" was the right fix.
- **Spatial index alternatives with reasons** — geohash, quadtree, S2, even grids and PostGIS or Redis GEO; geohash chosen for simple updates and lower space; the density weakness was understood in one step ("quadtree adapts").
- **Operational awareness** — service metrics, Kafka lag, bytes in and out, disk, DB index size, cache hit ratio, CPU and cache memory, a 70% CPU page and dashboards.

---

## The ideal design

**The crux:** A nearby search is a read-heavy lookup by grid cell. The cell key (geohash plus category) turns "within 1 km of me" into a few cache reads. Three things follow from it. The 9-cell read returns too many places, so the server must filter by exact distance. The database cannot serve the full load, so the cache needs a warm-up plan. A business change must update two caches without losing an event.

### Ideal estimation

| Number | Value | Decision it forces |
|---|---|---|
| Searches | 100M DAU × 5 / 10^5 = **5K/s average, 10K/s peak** | Read-heavy: 125:1 against writes. A cache is required |
| Check against the prompt | The prompt says "millions of queries per second". 10K is about 100× lower | State the assumption. If 1M QPS is real, plan about 100 cache shards and add a local cache of hot cells |
| Cache commands | Each search reads 9 cells (one pipeline) and one `MGET`. ≈ 10 commands × 10K = **~100K commands/s at peak** | This is one Redis node's limit. Use **3+ shards**, with replicas that serve reads |
| Search cache size | ~200M entries × ~30 B ≈ 6 GB, plus ~100M cell keys × ~100 B ≈ 10 GB, so **~16 GB** | RAM is not the limit. Operations per second set the shard count |
| Business cache | Hot 20% × 40 GB ≈ **8 GB** (an assumption) | Cache-aside, plus updates from the worker |
| Writes | 200M × 2% / 10^5 = **40/s, 80/s peak**. A move is two cache writes | One primary and one Kafka topic are enough |
| Business DB | 200M × 200 B = **40 GB**. Indexes add about 50%, so ~60 GB. ×3 copies ≈ 180 GB | **No sharding.** One primary and two replicas |
| Cold start | Empty cache: 10K × 9 = **90K DB queries/s** | One PostgreSQL cannot serve this (an assumption of ~10K queries/s). Warm the cache before traffic |
| Response size | 20 items × ~200 B = 4 KB × 10K/s = **40 MB/s ≈ 320 Mbps** | Small. Bandwidth is not a problem |
| Freshness | Kafka lag + worker time. Target **p99 under 1 min** | The prompt says minutes. Alert on consumer lag |

### Functional & non-functional requirements (the ideal cut)

- **Functional** — A user searches by **category, location and radius** (default 1 km, a maximum such as 20 km). The result is sorted by distance by default, or by rating, and has **cursor pagination**. A user reads one business by id. A business owner creates, updates and deletes a business. Out of scope: writing reviews, photos, and keyword search.
- **Non-functional** — Search p99 under ~100 ms (an assumption). Search is **AP**: results can be minutes old. Owner writes are **CP**: they go to one primary. A new or moved business is visible within minutes. A rating can lag longer. Availability is high: no single node in the search path.

### Ideal architecture

![Architecture diagram for the ideal proximity server. Users and business owners send requests through an API Gateway. The Search Service reads nine geohash cells in one pipeline from a Redis search cache, filters by exact distance, ranks and pages the result, and fetches one page of details from a Redis business cache. A cell miss goes to the Business DB replica with a single flight rule. The Business Read Service reads the business cache. The Business Write Service writes the business row and an outbox row in one transaction to the PostgreSQL primary, which replicates to a replica in another availability zone. An Outbox Relay publishes the change to Kafka keyed by business id, and a Cache Update Worker updates both Redis caches. A Cache Warmer scans the replica and fills the search cache before traffic. Each Redis shard has a primary and a replica.](./diagrams/ideal-design.png)

| Layer | Component | Store |
|---|---|---|
| Edge | API Gateway (auth, rate limit) | — |
| Read | Search Service · Business Read Service (stateless pods) | Search cache and business cache (Redis, primary + replica per shard) |
| Write | Business Write Service · Outbox Relay | Business DB primary (PostgreSQL) with the `outbox` table |
| Events | Kafka `business.changed`, key `business_id` | Replayable log |
| Update | Cache Update Worker | Search cache and business cache |
| Recovery | Cache Warmer (batch) | Reads the DB replica, fills the search cache |

### Worked example — one search, and one update

**Search** — user at `(40.7580, -73.9855)`, category `restaurant`, radius 1 km.

| Step | Where | What happens |
|:-:|---|---|
| 1 | API Gateway | It authenticates the user, rate limits, and forwards the request. |
| 2 | Search Service | It checks the parameters (radius within the maximum, a valid category). It picks the **smallest precision whose cell is at least as big as the radius**: 5 characters (~5 km) for 1 km. It computes the user's cell, `dr5ru`, and the 8 neighbour cells. |
| 3 | Search Service → search cache | It reads 9 keys in one pipeline: `cell:dr5ru:restaurant` and the 8 neighbours. Each key is a Redis **set** of `id:lat:lng`. |
| 4 | On a cell miss | A missing key is not an empty cell. An empty cell stores a marker. For a real miss, the service runs one query on the DB replica (`category = ? AND geohash LIKE 'dr5ru%'`). **Single flight** makes all requests share that query. The result fills the cache. A rate limit protects the DB. |
| 5 | Search Service | It merges the 9 sets, computes the **exact distance** of each place, drops places beyond 1 km, and sorts by distance. For `sort=rating`, it first fetches details for up to 200 candidates. It cuts the page (20 items). |
| 6 | Search Service → business cache | One `MGET` fetches the details of the page. A miss reads the DB replica and fills the cache. |
| 7 | Response | `200` with `results` and `next_cursor` (the distance and id of the last item). |

**Update** — an owner moves a restaurant to a new address.

| Step | Where | What happens |
|:-:|---|---|
| 1 | Business Write Service | It checks that the caller owns the business and that `If-Match` equals the current `version`. A mismatch returns `409`. |
| 2 | Business DB primary | **One transaction**: update the `business` row (new `lat`, `lng`, `geohash`, `version + 1`) and insert an `outbox` row with the old cell, the new cell, the category and the version. |
| 3 | Outbox Relay | It reads new `outbox` rows and publishes them to Kafka with key `business_id`. Events for one business stay in order. |
| 4 | Cache Update Worker | It reads the event. If the cell changed, it runs `SREM` on the old cell key and `SADD` on the new cell key. It then deletes or sets `business:{id}`. It ignores an event with an older `version`. |
| 5 | Result | Both caches are correct within the freshness target. A replay of the same event does the same work again, so it does no harm. |

**Geohash precision and the 9-cell rule**

| Precision | Cell size (about) | Use for radius up to |
|:-:|---|---|
| 4 | 39 km × 20 km | ~20 km |
| 5 | 5 km × 5 km | ~5 km |
| 6 | 1.2 km × 0.6 km | ~0.6 km |
| 7 | 150 m × 150 m | ~150 m |

The user can stand at the edge of the middle cell. The cells next to it then cover at least one cell width on that side. So the cell must be **at least as big as the radius**. That is why one geohash precision does not fit every radius.

### Database schema

| Table / key | Fields | Note |
|---|---|---|
| `business` | `id` (PK), `owner_id`, `name`, `category`, `lat`, `lng`, `geohash` (8 chars), `address` (JSON), `rating`, `rating_count`, `status`, `version`, `created_at`, `updated_at` | **Crux table.** Index `(category, geohash)`: a shorter precision uses a prefix match. `version` stops stale events |
| `outbox` | `id`, `business_id`, `op`, `old_cell`, `new_cell`, `category`, `version`, `published_at` | Written in the same transaction as `business`. The relay publishes it |
| `cell:{geohash}:{category}` (Redis set) | members = `id:lat:lng` | Search cache. An empty cell stores a marker. Shard tag = the first 4 characters |
| `business:{id}` (Redis hash, TTL) | name, address, rating, … | Business cache |
| `business.changed` (Kafka) | key `business_id`; value = the outbox row | Replayable change log |

**Key API**: `GET /v1/search?lat&lng&radius&category&sort&limit&cursor` → `200 {results:[{id,name,category,lat,lng,distance_m,rating}], next_cursor}` · `400` bad parameters · `429` rate limited. `GET /v1/businesses/{id}` → `200` / `404`. `POST /v1/businesses` (`Idempotency-Key`) → `201`. `PUT /v1/businesses/{id}` (`If-Match`) → `200` / `409`. `DELETE /v1/businesses/{id}` → `204`. `401` and `403` for a user who is not the owner.

### Storage choices — which engine for which store

| Store | Category | Why this category, not another |
|---|---|---|
| `business`, `outbox` | **Relational** (PostgreSQL, optionally with PostGIS) | Structured rows, ACID for the row and the outbox together, and an index on `(category, geohash)`. 40 GB fits one primary |
| Search cache | **In-memory set per cell** (Redis Cluster) | A set of ids for each cell, with `SADD` and `SREM` that are idempotent. The load is ~100K commands/s, so a database cannot serve it. The data is derived, so the warmer can rebuild it |
| Business cache | **In-memory KV with TTL** (Redis) | Hot lookups by id. A miss falls back to the DB replica |
| Change events | **Log-based broker** (Kafka) | Ordered by `business_id`, replayable, and the lag is a monitored signal |
| Photos (out of scope) | **Object storage** (AWS S3) + CDN | Large static files. This is where a CDN helps; it does not help search |
| Alternative for search | **Redis GEO** (a sorted set per category and region) | `GEOSEARCH` returns the exact radius, sorted by distance, with no cell math. Cost: no density control, and more memory per place. See the trade-offs |

### Design trade-offs

- **Geohash cells in Redis sets, not a spatial query on every request.** One search becomes nine key reads. The load leaves the database. Cost: the cell is a coarse cut, so the server must filter by exact distance.
- **Cell size at least the radius, with 9 cells, not one cell.** The user at a cell edge still sees the places across the border. Cost: more places to filter, and a bigger cell for a bigger radius.
- **Geohash, not a quadtree.** An update changes one key in the cache and one row in the database. A quadtree needs a leaf update and rebalancing. Cost: the cells have a fixed size. A dense cell holds too many places. Mitigation: split a cell that passes a cap (a few hundred ids) into the next precision, or switch to S2 or a quadtree.
- **Redis GEO is the alternative.** `GEOSEARCH BYRADIUS` gives an exact radius sorted by distance, with no neighbour math. Switch to it when you want less client code. Cost: one big sorted set per category and region, no control of density, and it needs manual sharding.
- **Warm the cache first, with cache-aside as a backstop, not pure cache-aside.** A cold cache sends ~90K queries/s to the database. The warmer fills the cache before traffic. Single flight and a rate limit protect the database after that. Cost: a batch job and a warm-up step in every deploy.
- **Outbox plus Kafka, not a database write followed by a Kafka publish.** The row and the event commit together or not at all. Cost: a relay and a short delay.
- **A Set with `SADD` and `SREM`, not a list.** Set operations are idempotent, so a replay is safe, and no read-modify-write is needed. Cost: a few more bytes for each entry.
- **Shard the search cache by the first 4 characters of the geohash, not by the hash of the full cell.** Neighbour cells land on the same shard, so one search touches 1–2 shards. Cost: a big city makes a hot shard. Mitigation: replicas that serve reads.
- **No sharding for the Business DB, not sharding by region.** 40 GB and 80 writes/s fit one primary with replicas. Switch when the data grows about 100× (reviews, photos). The key then is a geohash prefix or region.
- **Eventual freshness (minutes), not strong consistency.** The prompt allows it. Cost: a new business is not visible for up to a minute.
- **AP search, CP owner writes.** A search can show old data. An owner edit goes to one primary and is never lost.

### Logging, Monitoring & Alerts

| Signal | Alert threshold | Why it matters |
|---|---|---|
| **Search latency**, p99 | > ~100 ms | The product is a fast answer |
| **Cache hit ratio** (search cache and business cache) | Below the baseline, for example under ~95% (an assumption) | A fall means a cold or wiped cache |
| **Cell miss rate and DB fallback queries/s** | Any sustained rise | The database is taking load that the cache should take |
| **Empty-result rate** | A sharp rise | The cache is wiped, or the cell calculation is wrong |
| **Largest cell size** (ids in one cell) | Above the cap | A dense cell makes slow searches. Split it |
| **`business.changed` consumer lag** | > ~1 min | Freshness: new or moved businesses are not visible |
| **Outbox backlog age** | Growing | The relay is down. Events are waiting in the database |
| **Redis ops/s, memory, evictions per shard** | Near ~100K ops/s per node | Add a shard before searches slow down |
| **Redis replica lag and failover count** | Lag > ~1 s, or any failover | A failover now could lose the latest cache writes |
| **Replica lag of the Business DB** | > ~1–2 s | Stale fallback reads |
| **Error rate and CPU per service** | CPU > ~70% for a long time → scale out | Capacity (the candidate's rule, kept) |

### Questions from the room — with ideal answers

The interviewer asked these in [`script.md`](./script.md). The answers use the ideal design above.

| # | Question asked | Ideal answer |
|:-:|---|---|
| 1 | How fresh must real-time updates be? | New or moved businesses: within minutes, p99 under 1 min. Rating changes can lag more. Alert on consumer lag. |
| 2 | What happens when the radius covers more than one cell? | Pick the smallest precision whose cell is at least as big as the radius. Read the user's cell and the 8 neighbours. |
| 3 | What if the user is near a cell edge? | The 8 neighbours cover it. State this when you propose the geohash, not after a prompt. Then filter by exact distance. |
| 4 | What does the schema look like, and how do you index it? | One `business` table with a geohash at 8 characters and a `category` column. Index `(category, geohash)`. A shorter precision uses a prefix match. |
| 5 | How do you handle 10K searches/s on 40 GB? | The database cannot. The search cache serves it: ~100K cache commands/s, 3+ shards with replicas. The 40 GB table needs no sharding. |
| 6 | How do you keep the cache fresh? | Outbox, Kafka, and a worker that updates both caches. The operations are idempotent. |
| 7 | What if the cache goes down? | One node: the replica is promoted. All nodes: the cache data is derived, so nothing durable is lost. The warmer rebuilds it from the DB replica. Single flight and a rate limit protect the DB. |
| 8 | What if the Search Service is a bottleneck? | The pods are stateless. Add pods behind the load balancer. Add an in-process cache of hot cells with a short TTL. |
| 9 | Why geohash and not another index? | Updates are simple (one key), the keys are small, and the cache lookup is exact. The cost is a fixed cell size. |
| 10 | When does geohash do worse? | In dense areas, where one cell holds too many places. Split a dense cell into the next precision, or use a quadtree or S2. |
| 11 | What do you monitor? | See the table above: search p99, hit ratio, cell miss rate, consumer lag, largest cell size, Redis ops/s and replica lag. |

### How much data is lost when a service or cache dies

The caches hold **derived data**. The Business DB is the source of truth, so a cache failure loses no durable data.

| What dies | Data lost | What recovers it |
|---|---|---|
| **Search cache primary** (a replica exists) | The last few writes in the replication lag (milliseconds). They are derived data | The replica is promoted. The next event or the warmer fixes the cell |
| **The whole search cache** (all nodes) | Nothing durable. The cache is empty | The warmer scans the DB replica and fills it. Until then, single flight and a rate limit protect the DB, and the service can return a smaller result. Warm-up time depends on the scan speed (an assumption of a few minutes with parallel workers) |
| **Business cache** | Nothing durable | Cache-aside refills it. The worker keeps it fresh |
| **Search Service pod** | None. Pods are stateless | Another pod serves the request |
| **Cache Update Worker** | None. Kafka keeps the events | The worker restarts and reads from its offset. Freshness lags in the meantime |
| **Outbox Relay** | None. The `outbox` rows stay in the database | The relay restarts and publishes the unpublished rows |
| **Kafka broker** (replication 3, `min.insync.replicas=2`) | None | A new leader is elected from the in-sync replicas |
| **Business DB primary** (asynchronous replica) | Up to about 1 s of owner edits | Promote the replica. The owner retries the edit with the same `Idempotency-Key`. At 80 writes/s, a synchronous replica is affordable and loses nothing |
| **Business DB replica** | None | Another replica or the primary serves the fallback reads |

## Takeaways to drill

1. **State the limit when you propose the choice.** "Geohash, and its limit is cell borders and dense cells." Use: Choice → Why → Limitation → Mitigation.
2. **A cell is a coarse cut.** Read the user's cell plus 8 neighbours, with a cell at least as big as the radius, then filter by exact distance, sort and page.
3. **Reconcile the prompt with your estimate.** "Millions of QPS" against 10K peak is a 100× gap. Say which one you design for.
4. **Size the cache by commands, not by data.** 9 cell reads and one `MGET` per search make ~100K commands/s. That sets the shard count. The data is only ~16 GB.
5. **A cold cache is a plan, not a rare event.** Warm before traffic, share one query per missing cell, and rate limit the fallback.
6. **Never write to the database and Kafka separately.** Use an outbox. Use idempotent set operations. Update both caches.
7. **Say what the numbers decide.** 40 GB and 80 writes/s mean no database sharding. Name when that changes.
8. **Give the API a contract.** Cursor pagination, ranking, error codes, idempotency and version checks.
9. **Raise failure modes yourself, per component, as you draw it.** Redis, worker, relay, Kafka, DB.
10. **Wire every edge the walkthrough describes.** The search fallback to the DB, the worker to the business cache, a labeled topic.

> → Consolidated feedback across all sessions lives in the [practice tracker](../README.md). Rehearse with the [Opening Ritual](../opening-ritual.md) + [Answer Framework](../answer-framework.md) before the next mock.
