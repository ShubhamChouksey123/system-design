# Session 24 — Distributed LRU Cache · self-practiced

> This is a **self-practiced** design. I worked alone, with no AI interviewer and no platform score. For this reason, this page has no numeric scorecard. The transcript is not available (`script.md` is empty), so I judge the session from the two canvases only, and I checked the ideal design against an outside reference answer. I do not claim what I said in the room. The problem is a distributed in-memory cache that evicts the least recently used key. What went well: I wrote the agenda first. I stated **availability over consistency**, and I named **thread safety** as a requirement. I chose **consistent hashing** for key placement. I designed the **O(1) core**: a hash map from key to node, plus a doubly linked list with a head and a tail dummy node. I also thought about **key collisions between services** and about an **atomic compare-and-set**. What to fix: the **estimation contradicts itself** (5 million requests/s in one line, 50 requests/s in the next, and 10 requests/s for each node). The 5 nodes come from the small number, not from the large one. There is **no architecture diagram**, **no replication** (so the stated "availability" has no mechanism), **no answer for a node that joins or leaves**, **no hot key**, **no TTL**, and **no schema, trade-offs or monitoring** on the canvas.

| | |
|---|---|
| **Problem** | Design a distributed LRU cache: set a key, get a key, and evict the least recently used key when the cache is full |
| **Focus** | O(1) get, put and evict inside one node, safe under concurrent threads, and key placement across nodes that survives a node change |
| **Format** | Self-practiced — no mock-platform score. [`script.md`](./script.md) is empty. The two canvases below show everything that was captured |
| **Weakest areas** | The estimate (contradictory, and far too small), replication and failover, node join and leave, and the missing architecture, trade-offs and monitoring |

## The problem

> Design a **distributed LRU cache**.

The problem has two separate halves. **Inside one node:** `get`, `put` and `evict` must each take O(1) time, and many threads use the node at the same time. **Across nodes:** each key must go to one node, every client must agree on which node, and the cluster must survive a node that dies or joins. A candidate who solves only the first half has written a class. A candidate who solves only the second half has not shown how the LRU order works.

## Terminology

| Term | Meaning |
|---|---|
| **LRU** | Least Recently Used. When the cache is full, the cache removes the entry that nobody has read or written for the longest time. |
| **Hash map + doubly linked list** | The classic O(1) LRU. The map finds an entry by key. The list keeps the order of use, so moving an entry or removing the oldest entry costs O(1). |
| **Dummy head and tail** | Two empty nodes at the two ends of the list. They remove the "list is empty" and "node is first or last" special cases. |
| **Consistent hashing** | A way to place keys on nodes so that adding or removing one node moves only about `1/N` of the keys. |
| **Virtual node** | One physical node placed at many points on the hash ring. It spreads the load evenly. |
| **Hot key** | One key that gets far more traffic than the others. It can overload one node. |
| **TTL** | Time to live. The entry expires after a set time, even if the cache is not full. |
| **Compare-and-set (CAS)** | An update that succeeds only if the current value is the one the caller expects. It is atomic. |
| **Cache stampede** | Many clients miss the same key at the same time and all call the backend. |

## Requirements & estimation

- **Functional** — Set a key-value pair. Get the value for a key. When the cache is full, remove the key that was used least recently.
  - Good: the three operations are the right core.
  - Missing: **delete** is in the API but not in the requirements. **TTL** is missing. The meaning of `metadata` is not defined. **Namespaces per service** are only implied by the `100A / 100B / 100C` example.
- **Non-functional** — Low latency. Distributed. **Highly available over consistent.** Thread safety during writes.
  - Good: the AP choice is stated, and it is the right choice for a cache. Thread safety is named, and many answers forget it.
  - Missing: a latency number (for example p99 under 5 ms). A durability stance (a cache may lose data, so say it). Hit-ratio target. **Thread safety also applies to reads**: in an LRU, a `get` moves the entry in the list, so a `get` is a write.
- **Estimation** — The canvas lists these lines:

  | Line on the canvas | Value |
  |---|---|
  | Keys to store | 2K |
  | Services | 100 |
  | Throughput on cache | 5 million / second |
  | Throughput | 50 requests / second |
  | Throughput per node | 10 requests / second |
  | Nodes needed | 5 |
  | Size of one entry | 100 bytes |
  | Cache size per node | `2K × 100 B / 5 = 40 KB` |
  | Max keys per node | 400 |

  The arithmetic is clean, but the numbers do not agree with each other. There are five gaps:
  - **Two throughput lines that differ by 10^5.** 5 million/s and 50/s cannot both be true. The 5 nodes come from `50 ÷ 10`. If 5 million/s is true, the same rule gives 500,000 nodes. The canvas never says which line to design for. This is the same "reconcile the prompt with the estimate" miss as S22.
  - **10 requests/s for each node is not a real limit.** One in-memory node serves about 100K simple requests/s. A throughput figure for a node must come from what the node can do, not from a round number.
  - **2K keys is too small for a distributed cache.** The whole data set is 200 KB. It fits in one process, so nothing forces a cluster. A cache needs enough data or enough traffic to justify more than one node. State which one forces it.
  - **The sizing misses the real cost.** The entry is 100 B, but each entry also has a map slot and two list pointers. Plan for about 2× the payload.
  - **No consequence is attached to the numbers.** Nothing says "memory sets the node count" or "throughput sets the node count", and nothing sizes the load on the backend when a node dies.
- **API** — `PUT /v1/entry {key, value, [metadata]}`, `GET /v1/entry/{id}`, `DELETE /v1/entry/{id}`.
  - Good: the three operations map to the three requirements.
  - Missing: `ttl`, the status codes (`404` on a miss), and the service namespace. A `PUT` of the same key should be idempotent, and the canvas does not say so.
- **Algorithm** — 5 nodes. Consistent hashing. A `Map<key, Node>`. A `Node` holds `key`, `left_key` and `right_key`. On `GET` or `PUT`, the entry goes to the front of the linked list. When the cache is full, the node removes one entry from the tail.
  - Good: this is the correct O(1) core, and the second canvas draws it with dummy nodes.
  - Missing: the `value` in the `Node`, the capacity check, and the **lock** that makes the list safe.
- **Two extras on the canvas** — I read these as follows:
  - `3 services · 100 · service A 100 → 100A · service B 100 → 100B · service C 100 → 100C` is a **key collision** example. Three services use the same key `100` and must not overwrite each other. The fix is a **service prefix on the key** (`svcA:100`).
  - `Lua script · update only when key.value = 100, else exit` is a **compare-and-set**: an atomic check-then-update on the node. Good instinct. The canvas does not say where the script runs or what the caller sees on a failure.

![Requirements canvas for a distributed LRU cache. The agenda lists functional requirements, non functional requirements, estimations, API design, architecture, schema, tradeoffs, and logging monitoring and alerts. Functional requirements: set a key value pair in the cache, get the value from the key, and when the cache is full remove the key that has been least recently used. Non functional requirements: low latency, distributed, highly available over consistent, and thread safety during writes. Estimations: 2 thousand keys, 100 services, 5 million per second throughput on the cache, 50 requests per second, 10 requests per second per node, 5 nodes needed, 100 bytes per entry, 40 kilobytes of cache per node, and 400 keys per node. API design: PUT v1 entry with key, value and optional metadata in the body, GET v1 entry by id, and DELETE v1 entry by id. Algorithm: 5 nodes, consistent hashing, a map from key to node, and a node with a key, a left key and a right key. On GET or PUT the entry moves to the front of the linked list, and when the cache is full one node is removed from the trailing end. A note shows three services that each use the key 100, as 100A, 100B and 100C, and a Lua script that updates only when the value equals 100 and otherwise exits.](./diagrams/requirement.png)

## The design I produced

![Linked list canvas from the practice session. On the left, a tail dummy node and a node with key 100 point to each other. On the right, node 102 and a node with key 101 point to each other, and the node with key 101 stores left key 102 and right key head dummy. The head dummy node on the far right points to and from node 101.](./diagrams/linked-list.png)

- **One node: map + list** — A hash map finds the entry by key in O(1). A doubly linked list keeps the order of use. The most recent entry is next to the head dummy. The least recent entry is next to the tail dummy. Each node stores the keys of its two neighbors. This is correct, and the dummy nodes remove the edge cases.
- **Many nodes: consistent hashing** — The `key` maps to one of the nodes through a ring. A node that leaves moves only its own keys.
- **Weak spots on the canvas:**
  - There is **no architecture diagram**. The canvas shows one list and no cluster: no client, no ring, no router, no replica, no config store.
  - **No replication.** The requirement says "highly available", but a dead node loses its keys and nothing takes over.
  - **No answer for a node that joins or leaves.** The ring is named, but the key movement, the virtual nodes and the way clients learn about the change are not shown.
  - **No lock.** "Thread safety" is a requirement, but no mechanism is drawn. A `get` also changes the list, so a read-write lock does not help.
  - **No hot key, no TTL, no stampede handling.**
  - **No schema section, no trade-offs and no monitoring.** Three of the eight agenda items were not reached on the canvas.
  - **The `Node` stores neighbor *keys*, not pointers.** Each hop is a map lookup. Pointers to neighbors are faster. Keys are fine in a distributed or persisted form, but say which one you mean.

## What lost points — and the fix

| What the design missed | What a senior answer looks like | Study |
|---|---|---|
| **The estimate contradicts itself.** 5 million/s and 50/s sit on the same canvas, and 5 nodes follow from the small number. | Pick one load and say so. Then divide by a real node limit: `5M ops/s ÷ ~50K ops/s per node (half of ~100K) = 100 nodes`. Say which resource sets the node count. Here it is throughput, not memory. | [Estimation](../../concepts/01-envelope-estimation/back-of-the-envelope-estimation.md) · [Estimation worked examples](../../concepts/01-envelope-estimation/back-of-the-envelope-examples.md) |
| **Data set too small to need a cluster.** 2K keys is 200 KB. | Size the keys for the real use: `100 services × 1M keys = 100M keys × ~200 B = ~20 GB`. Then say that 20 GB would fit on a few hosts, and that the throughput, not the capacity, forces the cluster. | [Estimation](../../concepts/01-envelope-estimation/back-of-the-envelope-estimation.md) |
| **"Highly available" has no mechanism.** There is no replica, no failover and no stated loss of keys. | Give each shard a **primary and one replica** with async replication. A health checker promotes the replica. State the cost: the replica can miss the last few writes, which a cache accepts. | [Single Point of Failure](../../concepts/08-distributed-systems/single-point-of-failure.md) · [Consistency Models](../../concepts/08-distributed-systems/consistency-models.md) |
| **Consistent hashing is named, not designed.** There is no virtual node, no join or leave plan, and no way for clients to learn the ring. | Place each node at 100–200 points on the ring. A joining node takes about `1/N` of the keys and a leaving node gives them away. Clients get the ring from a config store and refresh it on a version change. | [Load Balancing & Consistent Hashing](../../concepts/03-networking-and-delivery/load-balancing-and-consistent-hashing.md) |
| **Thread safety is a requirement with no mechanism.** | A `get` moves the entry in the list, so a `get` is a write. Split the shard into **16–64 segments**, each with its own map, list and lock. If the lock still shows, sample for approximate LRU. Do not use one global lock. | [Concurrency Control](../../concepts/08-distributed-systems/concurrency-control.md) |
| **No hot key.** One key can use a whole node. | At 5M ops/s, a key with 1% of the traffic is 50K ops/s, which is one node's whole budget. Add a small **client-side local cache** for hot keys, or read from the replica. | [Sharding & Partitioning](../../concepts/05-databases-and-storage/sharding-and-partitioning.md) · [Caching](../../concepts/06-caching/caching.md) |
| **Eviction only by size.** There is no TTL, so a stale entry stays until the cache fills. | Add `ttl` to `PUT`. Expire an entry lazily on a read, and run a small background sweep. | [Caching](../../concepts/06-caching/caching.md) |
| **The Lua note is a good instinct with no home.** | A conditional update needs one atomic step on the node: `PUT` with `If-Match` (a version or the expected value) returns `412` on a mismatch. In Redis, a Lua script runs atomically for the same reason. | [Concurrency Control](../../concepts/08-distributed-systems/concurrency-control.md) · [Redis & Memcached](../../concepts/06-caching/redis-and-memcached.md) |
| **No cold-cache or stampede plan.** A dead node means many misses at once. | Use single flight for each key on the client, and rate-limit the backend fallback. Promote the replica so that a node loss is not a miss storm. | [Caching](../../concepts/06-caching/caching.md) · [Resilience Patterns](../../concepts/09-reliability-and-operations/resilience-patterns.md) |
| **Capacity counted in entries.** The canvas has "max keys per node: 400". | Count **bytes**. Values vary from 100 B to 1 MB, so 400 entries can be 40 KB or 400 MB. Track `size_bytes` for each node and evict until the segment is under budget. | [Caching](../../concepts/06-caching/caching.md) |
| **Per-node LRU never called approximate.** The canvas has one list for each node and consistent hashing, but never says the cluster order is approximate. | Say it first: "I will not build a global LRU." A global order costs about 5M coordination messages/s. Per-node LRU with even hashing is close enough. Name when it hurts (different node sizes, hot keys) and fix it with weighted virtual nodes and a client cache. | [Load Balancing & Consistent Hashing](../../concepts/03-networking-and-delivery/load-balancing-and-consistent-hashing.md) |
| **No scan resistance.** Pure LRU is flushed by one batch job. | Raise it without a prompt. Use a probationary segment (segmented LRU) or frequency admission (TinyLFU), so a one-time read does not displace the working set. | [Caching](../../concepts/06-caching/caching.md) |
| **Three agenda items had no content.** Schema, trade-offs and monitoring were not reached. | Budget the time so that the last three get five minutes. A short list of named signals is enough. | [Answer Framework](../answer-framework.md) · [Observability](../../concepts/09-reliability-and-operations/observability.md) |
| **Small API gaps.** `{id}` in the path hides that the key can contain odd characters. `PUT` has no namespace. No status codes. | `PUT /v1/entries/{namespace}/{key}` with `ttl`. `GET` returns `200` or `404`. Put the key in the path as an encoded string. | [API Design](../../concepts/04-apis/api-design.md) |

## What went well

- **Agenda on the canvas first** — functional → non-functional → estimation → API → architecture → schema → trade-offs → monitoring. The structure is right, even though the last three items were not reached.
- **AP over CP, said out loud** — "highly available >> consistency" is the right choice for a cache, and the stance was on the canvas.
- **Thread safety named** — a requirement that many answers leave out.
- **The correct O(1) core** — a map plus a doubly linked list, with a head and a tail dummy node, and "move to front on use, remove from the tail on full".
- **Consistent hashing, not `hash % N`** — the right tool for key placement.
- **Key collisions across services** — the `100A / 100B / 100C` example shows that the cache is shared by many services.
- **An atomic conditional update** — the Lua idea shows the right worry about a race on one key.
- **Clean arithmetic** — `2K × 100 B ÷ 5 = 40 KB` is correct. The inputs are the problem, not the math.

---

## The ideal design

**The crux:** An LRU `get` is a write, because it moves the entry in the list. The node must therefore do `get`, `put` and `evict` in O(1) and stay safe for many threads, and the cluster must send each key to one node, even when a node joins or dies. A hash map with a doubly linked list, split into segments that each have their own lock, and a consistent-hash ring with a replica for each shard solve all three.

**The thesis to say in the first minute:** "I build this in two layers. The single-node structure is a hash map and a doubly linked list, which gives O(1) for both operations. The catch is that LRU turns every read into a write, so concurrency is the real problem. When I distribute it, I do not build a globally correct LRU. Each node runs its own LRU over the keys routed to it. The cluster is then approximate, and I argue that the approximation is worth what it saves."

### Functional & non-functional requirements (the ideal cut)

- **Functional** — A client sets a key with a value and an optional TTL. A client gets a key. A client deletes a key. When a shard is full, it evicts the least recently used entry. Each service has its own **namespace**, so two services can use the same key. An optional **compare-and-set** updates a key only if the version matches. Out of scope: persistence, transactions across keys, range scans.
  - **Capacity is in bytes, not entries.** Values range from 100 bytes to 1 MB, so "10,000 entries" can mean 1 MB or 10 GB. One large insert can evict many small entries.
- **Non-functional** — **AP**: the cache returns a miss or a slightly old value, and does not block. Latency p99 under 5 ms (an assumption), with one network hop. Availability 99.99%. The **hit ratio is the main quality metric**. Cache loss slows the system down but never makes it wrong. The cache can lose data, and the backend is the source of truth. A single key is atomic. The cluster grows and shrinks without a full flush. **The LRU order is exact inside a segment and approximate across the cluster. I state this on purpose.**

### Ideal estimation

| Number | Value | Decision it forces |
|---|---|---|
| Load | 100 services × 50K ops/s = **5M ops/s at peak** (about 2.5M average). Read to write = 10:1, so ~4.5M reads/s and ~0.5M writes/s | One node cannot serve this. The cache must be a cluster |
| Node capacity | A single-threaded in-memory server does about 100K simple ops/s. Run at 50% → **~50K ops/s for each node** | Headroom for spikes and for a failed neighbor |
| **Node count** | `5M ÷ 50K = ` **100 shards**. With one replica for each shard: **200 hosts** | **Throughput sets the node count, not memory.** Replication ×2 is enough, because the cache can lose data. The default ×3 is for durable stores |
| Keys | 100 services × 1M keys = **100M keys** | Sets the memory below |
| Memory | 100M × (100 B payload + ~100 B for the map slot, two list pointers and the TTL) = **~20 GB**. Per shard: 20 GB ÷ 100 = **~200 MB, about 1M entries** | Memory is small here. Set the limit in **bytes** (`capacity_bytes ≈ 200 MB`), because value sizes vary by 10,000×. An entry count alone does not bound memory |
| Memory check for a large data set | If the data set were **10 TB** across 100 shards, each shard would hold **~100 GB** | Then memory and throughput both size the cluster. Take the larger of the two node counts |
| Bandwidth | 5M × ~100 B = 500 MB/s = **~4 Gbps** in total. For each shard: **~40 Mbps** | The network card is not a limit |
| Hit ratio and backend | At a 90% hit ratio, the backend serves **10% × 5M = 500K ops/s**. Each 1% of hit ratio is **50K backend ops/s** | The hit ratio is the key metric. A lower ratio overloads the backend first |
| Node failure | One shard of 100 holds 1% of the keys. Without a replica, the hit ratio drops by up to 1% → **+~50K backend ops/s** | Keep a replica, so that a node loss does not move load to the backend |
| Hot key | A key with 1% of the traffic = **50K ops/s** = one node's whole budget | A local cache on the client for hot keys, or reads from the replica |
| Ring size | 100 shards × 200 virtual nodes = **20K points** × ~16 B ≈ **320 KB** on each client | Every client keeps the full ring. A lookup needs no network hop |
| Rebalance | A new shard takes `1 ÷ 101 ≈ 1%` of the keys | A join does not flush the cache |

### Database schema and key API

A cache has no database. The tables below are the in-memory structures. The crux structure is the shard's map and list.

| Structure | Fields | Note |
|---|---|---|
| `segment` | `lock`, `entries`, `list`, `current_bytes`, `capacity_bytes` | **Crux structure #0.** A shard has 16–64 segments. `segment = hash(key) % N`. Each segment has its own map, list and lock |
| `entries` (hash map, one for each segment) | `namespaced_key` → pointer to a `Node` | **Crux structure #1.** O(1) lookup. The map stores a **pointer to the list node**, not only the value. Without the pointer, a move or a remove needs a list scan, which is O(n). `namespaced_key` is `{namespace}:{key}`, so two services never collide |
| `Node` | `key`, `value`, `size_bytes`, `version`, `expires_at`, `prev`, `next` | **Crux structure #2.** A **doubly** linked list node. A singly linked list cannot reach the previous node, so an unlink needs a scan. `prev` and `next` are pointers, so a move costs no lookup |
| `head`, `tail` (dummy nodes) | `head.next` = most recent. `tail.prev` = least recent | They remove the edge cases for an empty list, the first node and the last node |
| `ring` (client copy) | `version`, a sorted list of `(hash_point, shard_id)`, `shard_id → primary address, replica address` | Loaded from the config store. Refreshed when the version changes |
| `namespace_config` | `namespace`, `max_entries_share`, `default_ttl` | Optional. Limits one noisy service |
| Config store key `/cache/ring` | The ring, with a version number | A small, strongly consistent store (etcd or ZooKeeper). Clients watch it |

**Key API — Set a key:** `PUT /v1/entries/{namespace}/{key} {value, ttl_s}` with an optional `If-Match: <version>` → `204`, `412` if the version does not match, or `507` if the shard cannot accept the entry (the value is too large).

**All endpoints**

| API name | Endpoint | What it does |
|---|---|---|
| Get | `GET /v1/entries/{namespace}/{key}` → `200 {value, version}` / `404` | Returns a value and moves the entry to the front of the list |
| **Set** | `PUT /v1/entries/{namespace}/{key} {value, ttl_s}` (`If-Match` optional) → `204` / `412` | Sets or replaces a value. The same call twice gives the same result |
| Delete | `DELETE /v1/entries/{namespace}/{key}` → `204` | Removes a key. A missing key also returns `204` |
| Ring | `GET /v1/ring` → `{version, nodes}` | Returns the ring to a client that starts or detects a stale ring |
| Stats | `GET /v1/stats` | Returns hit ratio, size and evictions for the shard |

In practice a client library calls the shard directly over TCP (a binary protocol). The HTTP form above shows the contract.

### Ideal architecture

![Architecture diagram for the ideal distributed LRU cache with numbered steps. In service A, the application code calls the cache client library in step 1. The library builds the namespaced key and finds the shard on its ring copy in step 2. It sends a GET to the primary of the shard in step 3. The primary looks up the key, checks the TTL, moves the entry to the head of the list and evicts from the tail if the segment is full in steps 4 to 6. The primary returns the value, or a miss, to the library in step 7. On a miss, the application code reads the backend data store in step 8a, and the library sends a PUT with a TTL to the primary in step 8b. The primary sends an asynchronous replication log to its replica in step 9. Services B and C have the same structure. A config store pushes the ring version to every client in step a. A health checker pings every primary in step b and promotes a replica in the config store in step c. The cluster sends metrics to a metrics and alerts system. A client can read a hot key from a replica.](./diagrams/ideal-design.png)

The numbers 1 to 9 follow the steps in the walkthrough table below. Step 8 is the miss path: 8a reads the backend, and 8b sets the key. The letters a to c show the control path (ring updates and failover), which runs apart from the data path.

| Layer | Component | Store |
|---|---|---|
| Client | Cache client library: ring copy, local hot-key cache, single flight | Ring (memory, 320 KB) |
| Shard | Primary: a Redis node (or a custom in-memory server) with 16–64 segments, each with a hash map, a doubly linked list and a lock. Replica: async copy | In-memory (about 200 MB for each shard) |
| Control | Config store (ring membership). Health checker (failure detection, promotion) | etcd or ZooKeeper (small, strongly consistent) |
| Observability | Metrics and alerts | Time-series store |

### Walkthrough — get, put and evict

| Step | Where | What happens |
|:-:|---|---|
| 1 | Client library | Service A calls `get("100")`. The library builds the key `svcA:100`. |
| 2 | Client library | It hashes the key, finds the next point on the ring, and picks the shard. No network call is needed. |
| 3 | Client → primary | It sends `GET svcA:100` to the primary of that shard. |
| 4 | Segment | It looks up the key in the hash map. A **miss** returns `404`. The client then calls the backend and sets the key. |
| 5 | Segment | A **hit** checks `expires_at`. An expired entry is removed and counts as a miss. |
| 6 | Segment (under its lock) | A valid entry is **moved to the front**: unlink it (`prev.next = next; next.prev = prev`), then link it after `head`. This takes O(1). |
| 7 | Shard → client | It returns `200 {value}`. |
| 8 | Put | `PUT` does steps 1 to 3. Then the segment updates or inserts the entry, adds the entry size to `current_bytes` and moves the entry to the front. **While `current_bytes` is above `capacity_bytes`, the segment removes `tail.prev`** from the list and from the map, and subtracts its size. One large insert can evict many small entries. |
| 9 | Replication | The primary appends the change to a replication log. The replica applies it asynchronously. |

**Why segments:** a `get` changes the list, so every operation writes. A read-heavy workload then sends almost all operations to one lock, and the cache runs one operation at a time. A read-write lock gives no gain, because the "read" is a write. Split the shard into **16–64 segments**. Each segment has its own map, list and lock. Contention drops about N times. Eviction is then per segment, which is already approximate LRU at the node level. This is the same approximation that the cluster makes.

**Go further, if the lock still shows in the profile:**

| Option | How it works | Cost |
|---|---|---|
| **Approximate LRU in a segment** | A `get` stamps `last_access` on the entry and does not touch the list. Eviction samples K random entries and drops the oldest | The order is not exact. A timestamp store needs no write lock, so the read path takes no lock |
| **Buffered reads** | Each thread records hits in a small ring buffer. One thread applies them to the list in a batch under one lock | A short delay before the order updates |
| **One writer thread for each segment** | An event loop owns the segment, so there is no lock | One slow command blocks that segment. Keep each command O(1) and set a value size limit |

**What if it fails at this step?**

| Failure point | Result |
|---|---|
| A primary dies | The health checker sees missed pings, promotes the replica and updates the ring version. Clients refresh the ring. The replica can miss the last few writes. These become misses. |
| A client has a stale ring | It sends the key to the old node. The old node answers with the new ring version, or does not answer. The client refreshes the ring and retries once. |
| A new shard joins | The ring version changes. The new shard takes about 1% of the keys. Keys not yet moved are misses, and the backend fills them. No flush is needed. |
| The config store is down | Clients keep their last ring. The cache serves traffic. Only joins, leaves and failovers wait. |
| Many clients miss the same key | The client library uses **single flight**: one backend call for each key, and the other callers wait for it. |
| The backend is slow | The client rate-limits the fallback and returns an error to the caller. It does not retry in a tight loop. |

### Worked example — one shard, capacity 3

The list runs from the **tail** (least recent) to the **head** (most recent). The shard holds at most 3 entries. This matches the list on the second canvas, `tail ↔ 100 ↔ 102 ↔ 101 ↔ head`.

**State 0 — empty**

| List, tail to head | Map keys |
|---|---|
| `tail ↔ head` | — |

**Step A — `PUT 100`, `PUT 102`, `PUT 101` in this order.** Each put inserts at the head.

| List, tail to head | Map keys | Note |
|---|---|---|
| `tail ↔ 100 ↔ 102 ↔ 101 ↔ head` | 100, 102, 101 | `101` is the most recent. `100` is the least recent |

**Step B — `GET 100`.** The map finds `100`. The shard unlinks it and links it after the head. Four pointer writes, no scan.

| List, tail to head | Map keys | Note |
|---|---|---|
| `tail ↔ 102 ↔ 101 ↔ 100 ↔ head` | 100, 102, 101 | `100` moved to the front. `102` is now the least recent |

**Step C — `PUT 103`.** The shard has 3 entries, which is the limit. It inserts `103` at the head, then removes `tail.next`, which is `102`. It deletes `102` from the map too.

| List, tail to head | Map keys | Note |
|---|---|---|
| `tail ↔ 101 ↔ 100 ↔ 103 ↔ head` | 101, 100, 103 | `102` was evicted. It was the least recently used |

**Step D — `GET 102`.** The map has no `102`. The shard returns `404`. The client calls the backend and then puts `102`, which evicts `101`.

**How the design keeps the order correct**

| Danger | Guard |
|---|---|
| Two threads move entries at once and break the list | One lock for each segment. Only the lock holder changes that segment's list |
| The map and the list disagree after an evict | The evict removes the entry from the list and from the map in the same step, on the same thread |
| Service A overwrites service B's key `100` | The key is `{namespace}:{key}`. `svcA:100` and `svcB:100` are different keys |
| Two clients update one key from a stale read | `PUT` with `If-Match: <version>`. The shard compares and sets in one step and returns `412` on a mismatch |
| A node dies and its keys vanish | The replica takes over. The remaining loss is a miss, not an error |

### What "LRU" means across nodes, and a better policy

**Global LRU is not worth its cost.** Each node runs its own LRU over the keys routed to it. The cluster order is then approximate. Example: node A is hot, and its tail entry was used 2 minutes ago. Node B is cold, and its tail entry was used 2 hours ago. Node A evicts the 2-minute entry while node B keeps the 2-hour entry. Globally, the wrong key goes. A global order needs a shared update on **every** read: at 5M ops/s, that is about **5M coordination messages/s** to choose which key to drop. The cost is far larger than the hit-rate gain. Consistent hashing gives each node a similar slice of the keys and a similar access pattern, so per-node LRU is close to global LRU in total.

| When the approximation hurts | Fix |
|---|---|
| **Different node sizes.** A 200 GB node and a 50 GB node get the same share of keys, so the small node evicts all the time | **Weighted virtual nodes**, in proportion to capacity. Balance the placement, not the eviction |
| **Skewed value sizes.** One node gets the large values, holds fewer entries and evicts more | It corrects itself with enough virtual nodes, because size does not correlate with the hash |
| **A hot key.** One key with 40% of the traffic lives on one node. Hashing cannot help, because one key is one node | A small **client-side cache** for hot keys, or copy the detected hot keys to a few nodes |

**Node join and leave.**

- **A node joins.** It takes about `1/N` of the key space from its ring neighbors. Those keys miss on the new, empty node and refill from the backend. The hit ratio dips for a short time. To avoid the dip, the neighbors can **hand over their entries** for that range before the node takes traffic.
- **A node leaves.** Its keys move to the next nodes on the ring. With virtual nodes, many nodes share the load. One neighbor does not take double load.
- **Clients disagree for a moment.** A client with an old ring asks the wrong node. That is a miss, not an error, which is the right failure for a cache.

**Pure LRU has a known weakness: a scan.** A batch job reads 10M keys once each. Each key enters the cache and pushes out a popular entry. After the scan, the cache holds keys that nobody reads again, and the hit ratio collapses. Scans come from analytics jobs, crawlers and bad batch code.

| Policy | How it works | Cost |
|---|---|---|
| **Segmented LRU** | A new entry goes to a small **probationary** segment. A **second access** moves it to the protected segment. A one-time scan never reaches the protected segment | Two lists. A small tuning choice for the split |
| **Frequency admission (TinyLFU)** | Track approximate frequency. Admit a new entry only if it is more frequent than the victim it would replace | A small frequency sketch in memory |
| **ARC** | Balance recency and frequency by feedback | More complex |

If the question asks for LRU, build LRU. In a design review, raise the scan problem. At a 90–95% hit ratio, a gain of a few points removes a large part of the backend load (50K ops/s for each 1%).

**TTL next to LRU.** An entry can expire without eviction pressure. Check the expiry **lazily on access**, which is cheap. Also **sample keys at random in the background** and remove the expired ones. With lazy expiry alone, an expired entry that nobody reads stays in memory forever.

### Storage choices — which engine for which store

| Store | Category | Why this category, not another |
|---|---|---|
| Shard data (map + list) | **In-memory key-value** (a custom server, or Redis with `allkeys-lru`) | The access pattern is a point lookup at p99 under 5 ms. A disk store is too slow, and a relational database does not give O(1) eviction order. Redis is the off-the-shelf choice. Its LRU is **approximate**: it samples a few keys and evicts the oldest of them. A custom server gives an exact order. |
| Ring and membership | **Strongly consistent config store** (etcd or ZooKeeper) | The data is tiny (320 KB) and changes rarely. Every client must agree on a version. An AP store could give two clients two rings |
| Replication log | **In-memory log** in the primary, sent over TCP | A short log is enough, because the replica can lose a few writes |
| Metrics | **Time-series store** | Counters and ratios over time. Not on the data path |

### Design trade-offs

- **A smart client with a ring copy, not a proxy tier.** The client reaches the shard in one hop, and there is no proxy to scale. Cost: every client language needs the library, and a stale ring needs a refresh. Switch to a proxy when you cannot control the clients.
- **Consistent hashing with virtual nodes, not `hash % N`.** A join or a leave moves about `1/N` of the keys. Cost: a ring to store and to refresh. `hash % N` moves almost every key and would flush the cache on each change. A fixed slot table (as Redis Cluster uses, 16,384 slots) gives the same effect with an explicit map.
- **Segments with a lock each, not one global lock.** A `get` writes to the list, so one lock sends every operation through one queue. Contention drops about N times with N segments. Cost: eviction is per segment, so the order is approximate inside a node. That is the same approximation as at the cluster level, so it adds no new kind of error.
- **Per-node LRU, not global LRU.** A global order needs a shared update on every read, about 5M coordination messages/s. Cost: a hot node can evict a key that is newer than the key a cold node keeps. Fix the cause with weighted virtual nodes, not with coordination.
- **Capacity in bytes, not entries.** Values vary by 10,000×, so an entry count does not bound memory. Cost: one large insert can evict many small entries. A stream of large values can flush useful small ones, which is a reason for an admission policy.
- **Segmented LRU or frequency admission, not pure LRU.** A single scan cannot flush the working set. Cost: a second list or a frequency sketch.
- **Lazy plus sampled TTL expiry, not lazy only.** Lazy expiry alone leaves expired entries in memory when nobody reads them. Cost: a small background sampler.
- **Exact LRU, not approximate LRU.** The map and the list give an exact order at O(1). Cost: two pointers for each entry, and the list is touched on every read. Approximate LRU (sample and evict the oldest) saves the pointers and the write on read. Switch to it when memory per entry or contention matters more than eviction quality.
- **Async replication, not sync.** A write returns after the primary applies it, so latency stays low. Cost: a promoted replica can miss the last few writes. A cache accepts this: a lost write is a miss.
- **One replica for each shard, not three.** The data can be rebuilt from the backend. Cost: a double failure loses a shard. The backend load for that case is the number in the estimation, so check it.
- **AP, not CP.** Under a partition, the cache serves a miss or an old value. Cost: two clients can briefly see different values after a failover. Use `If-Match` where a caller needs a strict check.
- **TTL plus LRU, not LRU alone.** TTL bounds how stale a value can be. Cost: expiry work. Do it lazily on read, plus a small sweep.
- **A local hot-key cache on the client, not more shards.** More shards do not help, because one key always lives on one shard. Cost: a short window of stale reads on the client. Use a TTL of a few seconds.
- **A config store for the ring, not gossip.** One source of truth, easy to reason about. Cost: another system to run, and a stall on joins when it is down. Gossip has no central point but converges slowly.

### Logging, Monitoring & Alerts

| Signal | Alert threshold | Why it matters |
|---|---|---|
| **Hit ratio** (global and for each namespace) | A drop of more than a few points from the baseline | The backend load rises 50K ops/s for each 1% of hit ratio |
| **Backend fallback rate** | Above the backend's safe limit | A miss storm is starting |
| **Eviction rate** (evictions per second, for each shard) | A sharp rise | The shard is too small, or a service is writing many keys |
| **Segment lock wait time** | Rising | Contention. Add segments or sample for approximate LRU |
| **Promotion rate from the probationary segment** | A sudden drop with a rising eviction rate | A scan is flushing new entries. Check for a batch job |
| **Latency** p50 and p99 for each shard | p99 > ~5 ms | A slow command, a hot key or a busy shard |
| **Load per shard** (ops/s) | One shard above ~1.5× the median | A hot key or a poor ring spread. Check virtual nodes |
| **Top keys** by traffic | One key above ~1% of traffic | A hot key. Add the local cache |
| **Replication lag** (log position gap) | > ~1 s | The replica is stale. A failover now would lose data |
| **Failover count and time to promote** | Any failover, or promotion > ~10 s | A node died. Check the cause |
| **Memory use and entry count** for each shard | > ~90% of `max_entries` for a long time | The cache runs at the limit |
| **Ring version skew** (clients on an old version) | Clients behind for > ~1 minute | A client sends keys to the wrong shard |
| **Config store health** | Any loss of quorum | Joins and failovers are blocked |
| **Single-flight wait time and backend error rate** | A rise | A stampede is not contained |
| **Connection count and command errors** | A rise | A client bug or a network issue |

## Takeaways to drill

1. **Reconcile your numbers before you use them.** 5M/s and 50/s on one canvas gave 5 nodes. Pick one load, divide by a real node limit (~50K ops/s), and say what sets the node count.
2. **A `get` is a write in an LRU.** The entry moves in the list, so a read-heavy cache sends all operations to one lock. Use 16–64 segments, and sample for approximate LRU if needed.
3. **The O(1) core is a map plus a doubly linked list with dummy ends.** Move to the front on use. Evict `tail.prev` on full. Remove it from the list and from the map together.
4. **Name consistent hashing, then design it.** Virtual nodes, a join moves `1/N` of the keys, and clients get the ring from a config store with a version.
5. **"Highly available" needs a replica and a failover.** Say what the replica can lose, and size the backend load for a node loss.
6. **Namespace the keys.** `{service}:{key}` stops one service from overwriting another.
7. **A hot key needs its own answer.** One key lives on one shard. Use a local cache on the client or reads from the replica.
8. **Add TTL, and plan for a cold cache.** Use single flight and a rate limit on the fallback.
9. **Give a conditional update a home.** `If-Match` on `PUT`, or a Lua script in Redis, for an atomic compare-and-set.
10. **Say that cluster LRU is approximate, and why that is fine.** Global LRU costs about 5M coordination messages/s. Per-node LRU with consistent hashing is close enough. Fix imbalance with weighted virtual nodes.
11. **Count capacity in bytes.** Value sizes vary 10,000×, so an entry count is meaningless.
12. **Raise the scan problem without a prompt.** Segmented LRU or frequency admission stops one batch job from flushing the cache.
13. **Reach the last three agenda items.** Schema, trade-offs and monitoring each get five minutes, even if the earlier ones run long.

> → Consolidated feedback across all sessions lives in the [practice tracker](../README.md). Rehearse with the [Opening Ritual](../opening-ritual.md) + [Answer Framework](../answer-framework.md) before the next mock.
