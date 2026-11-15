# Session 21 — Online Multiplayer Gaming Platform (chess-style 1v1) · ✅ 7.0/10

> A brand-new real-time problem — matchmaking, live gameplay, a weekly leaderboard, millions of players — scored **7.0/10** and called **Lean Hire** by the platform (numerically a Pass, qualitatively a lean). What landed: the agenda on the canvas first, good scoping questions (what kind of multiplayer, how the leaderboard resets), a tiered matchmaking policy (same level, then ±1 after 30 s), consistent hashing on `game_id` to keep both players on one game server, WebSocket gateways with a **presence registry** (`user_id → gateway_id`) for pushing to the opponent, Kafka for the game-completed event, a **Redis sorted set** for the weekly top 10 and rank, and a monitoring list that covered every layer plus business metrics. What cost points: the **concurrent-player arithmetic was wrong by about 10×** (30K written, ~350K real) and the interviewer accepted it; a **crashed game server was answered by conceding lost moves** instead of "ack only after the write, client resends by sequence number"; matchmaking had **no atomic claim**; the **leaderboard consumer was not idempotent** on a replayed Kafka event; the Game Result DB, the API and the schema all arrived late or not at all (the API and schema were on the agenda again and again went unwritten); and the failure modes (disconnect, abandon, duplicate events, races) came **only when asked**, which is the platform's own top note. Scale & Trade-offs (7.0) and Communication (8.0) both rose 1.0 from S20; Design and Problem-Solving each fell 0.5.

| | |
|---|---|
| **Problem** | Design a multiplayer online gaming platform that supports real-time gameplay, matchmaking, leaderboards, and millions of concurrent players |
| **Focus** | A tiny hot state machine per game pinned to one owner, a stateful socket tier in front of it, and a leaderboard fed by an event that can arrive twice |
| **Overall** | **7.0 / 10** — ✅ numerically *(platform's verdict: **Lean Hire**)* — flat against S20's 7.0 on another brand-new problem |
| **Weakest areas** | Problem-Solving (6.5) — failure modes only when prompted, the data-loss question needed several nudges; then Requirements (7.0) and Scale & Trade-offs (7.0) — an uncaught estimation error and no sharding or multi-region depth |
| **Full transcript** | [`script.md`](./script.md) (raw interview log) |

## The problem

> Design a **multiplayer online gaming platform** that can support **real-time gameplay, matchmaking, leaderboards, and handle millions of concurrent players**.

What it really tests: a **stateful, latency-critical game session** (two players, one authoritative state, moves in tens of milliseconds), a **matchmaking step that must pair each waiting player exactly once**, a **connection tier** that holds hundreds of thousands of sockets, and a **leaderboard** that is fed by events and therefore has to survive duplicates. The candidate scoped it to a 1v1 game like chess, with a global weekly leaderboard.

## Terminology

| Term | Meaning |
|---|---|
| **Matchmaking** | Pairing waiting players of similar skill; a queue plus a rule for widening the search the longer someone waits. |
| **Rating vs level** | A **rating** (for example Elo) measures skill and moves after each game; the candidate's **level** counted games played, which measures time on the platform, not skill. |
| **Game owner** | The one server that holds a game's live state and applies its moves in order; chosen by hashing `game_id`. |
| **Presence registry** | A map `user_id → gateway_id` (with a TTL refreshed by heartbeat) so the game server can push to the right WebSocket gateway. |
| **Move sequence number** | A per-game counter on every move; lets the server drop duplicates and the client resend anything unacknowledged. |
| **Forfeit** | The game ends because a player left or ran out of time; needs a timeout and a rule, not a crash. |
| **Outbox** | A row written in the same transaction as the state change, then published to Kafka, so the event and the result cannot disagree. |

## Requirements & estimation

- **Functional** — start a game; match a player near the user's level; every win adds 1 to the user's score; weekly leaderboard with the top 10 and the user's own rank; a user level that grows with games played. Good scoping came from two clarifying questions: the **type of multiplayer** (settled on a 1v1 game like chess) and **how the leaderboard resets** (global and persistent, with a weekly view). Missing: **disconnect and reconnect**, **abandon or forfeit**, resign and draw, a **game clock**, cheating and move validation, spectators, and game history (the Game Result DB appeared only late in the session).
- **Non-functional** — gameplay, matching and leaderboard "real time", scalable, highly available, reliable, fault tolerant. The candidate then **differentiated the latency** when asked (gameplay lowest, matching "instantaneous but slower", leaderboard a small delay) — a good move, but there was no number, and no CP-versus-AP split was stated.
- **Estimation** — 10M users, 5M DAU, 10 games per user per day, 500 moves per game. Write throughput `5M × 10 × 500 / 86,400 ≈ 250K/s`, **peak 500K/s**; score updates `5M × 10 / 86,400 ≈ 500/s`, peak 1K/s. Concurrent players were first written as **500**, then corrected after the interviewer said "your concurrent player estimate seems low," to **30K average and 60K peak**. Three problems remain:
  - **The corrected number is still wrong.** `5M × 10 × 600 s / 86,400 ≈ 347K` players in a game at once (about 700K at peak), not 30K — an error of **about 10×** that the interviewer called "more reasonable" and let stand, and that was then used to size the Game Service ("30 to 60 instances").
  - **Players and games were mixed up.** 5M × 10 counts **player-games**; a 1v1 game has two players, so there are 25M games per day, and one score update per game (not per player). If "500 moves" means both players together, the move rate is also counted twice.
  - **Nothing decided anything**: no socket count (→ gateways), no Redis ops-per-shard (→ shard count), no storage figure.
- **API and schema, promised but not produced** — "API spec and DB schema" sat on the opening agenda and was never reached; only `POST /user` and `GET /user` appeared on the canvas. This is the same miss as S18 and S20.

![Requirements canvas for an online gaming platform. The agenda lists functional requirements, non functional requirements, estimations, architecture, walkthrough, API spec and DB schema, trade offs, and logging monitoring and alerts. Functional requirements: a user can start a game, match a player near his level, every game won increases the user score by one, a weekly leaderboard with the top 10 performers and the user rank, and a level that depends on games played. Non functional requirements: real time gameplay, player matching and leaderboard, scalable, highly available, reliable and fault tolerant. Estimations: 10 million total users, 5 million daily active users, 10 games per user per day, 500 moves per game, write throughput to the game service about 250 thousand requests per second and 500 thousand at peak, about 500 score writes per second and 1000 at peak, and concurrent players 30 thousand with 60 thousand at peak.](./diagrams/requirements.png)

## The design I produced

![Architecture canvas produced in the interview. Client A holds a WebSocket to Websocket A and uses an API Gateway to fetch the top 10 weekly performers and the rank of a user from a Leaderboard service backed by a Redis sorted set. Client B holds a WebSocket to Websocket B and uses a second API Gateway for POST and GET user to a User Service and to find a player through a Player Matching service backed by Redis sets per level. Both WebSocket gateways send player moves to a Game Service that keeps player state in Redis, writes it to append only logs after every 30 seconds, keeps a presence registry in Redis, calls the User Service to update the total score, and adds an event to Kafka when a game completes. Kafka feeds the Leaderboard service and a Game Result DB. The User Service reads a Redis cache and falls back to a User DB secondary reader instance, and writes to a User DB primary.](./diagrams/architecture.png)

- **Accounts and total score** — a **User service** with a Redis cache for reads, writes to a **User DB primary** and cache-miss reads from a reader replica; invalidates the cache on write. Sensible, and the part of the design that needed no new thinking.
- **Matchmaking** — a **Player Matching service** keeps waiting players in **Redis sets per level**; two players at the same level are a match and get a `game_id`. If nobody matches within about 30 s, a **second policy widens to level ±1** — a good, volunteered answer to "what if nobody is at your level?"
- **Gameplay** — moves go over **WebSockets** to a **Game Service** that holds the board state in **Redis** and writes it to an **append-only log** every 30 s. **Consistent hashing on `game_id`** keeps both players on one game server. The opponent is reached through a **presence registry** (`user_id → websocket gateway id`), populated when the protocol switches from HTTP to WebSocket at match time.
- **Completion and score** — the Game Service publishes a **game-completed event to Kafka**; the **Leaderboard service** consumes it, adds 1 to the winner in a **Redis sorted set** (top 10 by `ZREVRANGE`, own rank by `ZREVRANK`), and the Game Service **also calls the User service directly** to bump the total score. A **Game Result DB** was added from the Kafka events when the interviewer asked how the weekly board could be rebuilt.
- **Weak spots on the canvas** — the **User Service's cache is labeled "contains Players in lobby"** (copied from the matching cache); the **push path from the Game Service back to Websocket B is not drawn** (only the inbound arrows are); **no gateway writes the presence registry** (its only edge comes from the Game Service); there are **two API Gateway boxes** and **two WebSocket boxes labeled per user** instead of a tier; the **Kafka topic is unlabeled**; and the **"append only logs" drum** has no consumer and no recovery path. The Game Service → User Service arrow and the Game Service → Kafka arrow are two writes of the same fact.

## Scorecard

Scored by the mock platform. Compared against the previous session (S20).

| Axis | S20 | **S21** | Δ | Note |
|---|:--:|:--:|:--:|---|
| Requirements | 7.0 | **7.0** | — | Good clarifying questions (game type, leaderboard cadence) and a clear agenda; no edge cases (disconnects, abandonment, cheating, concurrent matchmaking conflicts) |
| Design | 8.0 | **7.5** | ▼ 0.5 | Clean service separation; WebSockets, Kafka and a Redis sorted set were the right pieces; the Game Result DB came late and the HTTP-to-WebSocket relationship was unclear until pushed |
| Problem-Solving | 7.0 | **6.5** | ▼ 0.5 | Tiered matching fallback was good; failure scenarios were handled when asked but never raised, and the data-loss question needed several prompts |
| Scale & Trade-offs | 6.0 | **7.0** | ▲ 1.0 | Estimates, horizontal scaling and consistent hashing on `game_id` landed; durability-versus-latency was well argued; Redis sharding, partitioning and multi-region stayed shallow |
| Communication | 7.0 | **8.0** | ▲ 1.0 | A structured start, clear verbal explanations, labeled components and flows on the canvas |
| **Overall** | **7.0** | **7.0** | — | ✅ numerically; platform verdict **Lean Hire** |

> **Two axes up, two down, the same total — and the pattern is the platform's own sentence: "shift from reactive to proactive."** Scale recovered after S20's dip because the numbers were at least attempted and fed a decision (hash on `game_id`), but the one number that mattered most was off by 10× and nobody caught it. Problem-Solving slipped for the S20 reason: every failure mode arrived because the interviewer asked.

## What lost points — and the fix

| What I missed in the room | What a senior would say | Study |
|---|---|---|
| **Concurrent players off by ~10×, and the error survived** — `5M × 10 × 600 s / 86,400` was written as 30K (60K peak); the real figure is ~350K (~700K peak). The Game Service was then sized at "30 to 60 instances" from it | Use Little's law and **re-check the arithmetic before moving on**: 25M games/day ≈ 250/s × 600 s ≈ **150K games ≈ 300K players** (≈ 600K at peak), which at ~50K sockets per gateway is **~12 gateways**, not a handful. Say the unit out loud: players, not games. **Sanity-check against intuition** — 500 (or 30K) concurrent players out of 5M DAU should feel too low immediately (the platform called the first figure "a red flag"). | [Estimation](../../concepts/01-envelope-estimation/back-of-the-envelope-estimation.md) · [WebSockets](../../concepts/04-apis/websockets.md) |
| **Players and games conflated** — 5M × 10 counted per player; score writes (one per game) and moves (shared by two players) were double-counted. No storage figure, no Redis shard count | 25M games/day ≈ 250 games/s (500 peak); **one score write per game ≈ 250/s**; moves ≈ 125K/s avg, **250K/s peak**. At ~100K ops/s per Redis node that is **3+ shards, 6 with headroom** — ops/s, not RAM (~750 MB of live state), decides the shard count. | [Estimation](../../concepts/01-envelope-estimation/back-of-the-envelope-estimation.md) · [Redis & Memcached](../../concepts/06-caching/redis-and-memcached.md) |
| **A crashed Game Service was answered with "that would be lost"** — and the Redis answer was "a replica is promoted, so no data loss" with state synced to an "append-only log every 30 s" | **Ack a move only after it is written** to the replicated Redis state; the client attaches a **sequence number** and resends anything unacknowledged, and the server drops duplicates by sequence. A stateless Game Service that dies mid-move loses nothing the client was told succeeded. Redis replication is **asynchronous**, so say the last few writes can be lost on failover; AOF is `fsync everysec` (about 1 s), not 30 s. | [Redis & Memcached](../../concepts/06-caching/redis-and-memcached.md) · [Write-Ahead Log & Durable Ingestion](../../concepts/08-distributed-systems/write-ahead-log-and-durable-ingestion.md) |
| **Matchmaking had no atomic claim** — two matchers (or two retries) can both take the same waiting player from a Redis set | One **Lua script** (or `ZPOPMIN`) that finds a waiting player in the rating window and **removes** them in one step; the second matcher gets nothing. Keep a **rating** (Elo), not games played, and widen the window with wait time. | [Concurrency Control](../../concepts/08-distributed-systems/concurrency-control.md) · [Redis Sorted Sets](../../concepts/06-caching/redis-sorted-sets.md) |
| **WebSocket opened "at match time"** — then how does a waiting player learn a match was found? Presence was only registered after the match | **Open the WebSocket when the player enters the lobby**; the gateway registers `user_id → gateway_id` (TTL by heartbeat) at connect. The platform also noted the presence registry's details (purpose, data structure, when it is populated) needed prompting: state all three **as soon as you draw it** — here a Redis string per user, written at connect, refreshed by heartbeat, deleted on disconnect. The "match found" event is then a push, and reconnects have a place to resume. | [WebSockets](../../concepts/04-apis/websockets.md) · [Real-Time Communication](../../concepts/04-apis/realtime-communication.md) |
| **Leaderboard not idempotent** — Kafka delivers at least once, and `ZINCRBY` twice gives a win twice; the Game Service also **called the User Service and published to Kafka** (two writes of one fact) | **Dedupe on `game_id`** (`SET done:{game_id} NX`, or a Lua script that checks and `ZINCRBY`s together). Publish **one** `game.completed` event (via an outbox) and let the Leaderboard, User and Game Result consumers each read it. Weekly key `lb:{week}` with a TTL; rebuild from the Game Result DB. | [Event-Driven Architecture](../../concepts/07-messaging-and-events/event-driven-architecture.md) · [Redis Sorted Sets](../../concepts/06-caching/redis-sorted-sets.md) |
| **Failure modes only when asked** (the platform's top note) — disconnect and reconnect, abandoned games, move timeouts, a gateway dying mid-game, duplicate Kafka events, matchmaking races | The habit (the platform's #1 prep item): **the moment you draw a component, state "what if this fails?" and the mitigation** — Redis, Game Service, Kafka, gateway. Raise them yourself in one sentence each: heartbeat lost → mark the player disconnected, **hold the seat for N seconds**, then **forfeit**; client reconnects and resumes from the last sequence number; every wait (matching, move clock) has a timeout and a terminal case. **Both players claim they won?** Clients never report the result — the **server owns the rules and decides the outcome** (checkmate, resign, clock), so there is nothing to dispute. | [Resilience Patterns](../../concepts/09-reliability-and-operations/resilience-patterns.md) |
| **Data model and API arrived late or not at all** — the Game Result DB was added after the interviewer asked about rebuilding; "API spec and DB schema" sat on the agenda and was never reached (S18, S20, now S21) | Before drawing, spend **30 seconds listing every data store and service** and ask "where does each event permanently live?" (the answer for `game.completed` is the Game Result DB, which should have been in the first diagram) (the platform: the first diagram should hold ~90% of the components, later additions only optimizations). Put **the games table and the weekly score source** in the first pass: `games(game_id, players, winner, ended_at)` is the rebuild source for every derived view. Then two minutes of API: `WS join`, `WS move {game_id, seq, move}`, `GET /leaderboard/top`, `GET /leaderboard/rank/{user}`. | [API Design](../../concepts/04-apis/api-design.md) · [Databases Fundamentals](../../concepts/05-databases-and-storage/databases-fundamentals.md) |
| **Scale depth stopped at "more instances"** — a writer plus two reader instances for game state (replicas do not scale writes), no shard key for Redis, multi-region raised only after the interviewer wrapped up | **Shard the game state by `game_id`** (Redis Cluster hash slots); replicas are for failover, not write capacity. Match **within a region** for latency; keep one global leaderboard fed by cross-region events (only ~250 writes/s). Have the platform's checklist ready **unprompted**: shard key per store (`game_id` for state, `user_id` for users), **hot partitions** (a viral tournament channel; spread by `game_id`), **multi-region consistency** (CP within a game's home region, AP for the global board), **WebSocket connection limits** (~50K per node, least-connections, drain on deploy, reconnect jitter) and **rate limiting and backpressure** (per-connection move rate cap, bounded send queues, shed load at the gateway). | [Sharding & Partitioning](../../concepts/05-databases-and-storage/sharding-and-partitioning.md) · [Redis & Memcached](../../concepts/06-caching/redis-and-memcached.md) |
| **Monitoring covered the infrastructure, not the game** — throughput, latency, CPU, Kafka lag, Redis memory, DB size, a 75% CPU alert and business metrics were named; no matchmaking or move-latency signals | Add: **matchmaking wait time p95**, **move latency p99**, WebSocket connections per gateway and reconnect rate, forfeit rate, **leaderboard consumer lag**, Redis failover count. | [Observability](../../concepts/09-reliability-and-operations/observability.md) |
| **Diagram hygiene** — a mislabeled cache ("contains Players in lobby" under the User Service), no push edge from the Game Service back to the opponent's gateway, a presence registry no gateway writes, duplicate gateway boxes, an unlabeled Kafka topic | Wire every box and **draw the edge the walkthrough describes**; label the topic (`game.completed`); one gateway tier, not one box per user. Delivery is a scored axis. | [Answer Framework](../answer-framework.md) |

## What went well

- **Agenda on the canvas first** — functional → non-functional → architecture → walkthrough → API/schema → trade-offs → monitoring → testing; it kept the session structured (Communication 8.0).
- **Clarifying questions that shaped the scope** — what kind of multiplayer (settled on a 1v1 game like chess) and whether the leaderboard resets weekly or never.
- **Differentiated latency** — gameplay lowest, matching "instantaneous but slower", leaderboard a small delay; different features, different budgets.
- **Tiered matchmaking** — same level first, then a ±1-level policy after about 30 s, volunteered when asked what happens with nobody at your level.
- **Consistent hashing on `game_id`** — both players land on one game server; the right primitive, reached quickly.
- **WebSocket gateways plus a presence registry** (`user_id → gateway_id`) — the reused S08/S13/S20 pattern, applied correctly to push the opponent's move.
- **Redis sorted set for the leaderboard** with `ZREVRANGE` for the top 10 and `ZREVRANK` for a user's rank (see [Redis Sorted Sets](../../concepts/06-caching/redis-sorted-sets.md)).
- **Honest durability-versus-latency trade-off** — accepted a small loss window to keep a single write per move, and said so plainly.
- **Strengths the platform repeated in its second breakdown** — structured agenda, well-reasoned technology choices, a logical end-to-end flow, a systematic per-service estimate, honest trade-offs, and operational awareness raised unprompted.
- **Clear end-to-end walkthrough** — matchmaking → gameplay → completion event → score update told in a logical order that connected every component (the platform's strength #3).
- **Estimation approach was right even where a number was wrong** — DAU → per-user activity → throughput per service, each derived independently; the fix is the arithmetic check, not the method.
- **Technology choices came with reasons** — Redis sorted sets, Kafka, WebSockets, a log for persistence, each justified rather than named.
- **Monitoring named per layer** — services, Kafka bytes in and out and consumer lag, Redis health and memory, database and index size, a 75% CPU alert, dashboards for on-call, and business metrics (concurrent users, activity by hour) with multi-region deployment at the end.

---

## The ideal design

**The crux:** A 1v1 game is a small, hot state machine. It must have exactly one owner. Hash `game_id` to choose one game server. The server acknowledges a move only after it writes the move. The client sends a move again, by sequence number, if it gets no ack. Two parts are shared by all games: the **matchmaking claim** (pair each player once) and the **leaderboard** (count each game once, even if its event arrives twice).

### Ideal estimation

| Number | Value | Decision it forces |
|---|---|---|
| Games | 5M DAU × 10 player-games = 50M. A game has 2 players. So there are **25M games/day ≈ 250/s average, ~500/s peak** | The unit is the **game**, not the player. All other numbers use it |
| Concurrent games and players | 250/s × ~600 s (Little's law) ≈ **150K games ≈ 300K players**. Peak: **~600K players** | Sets the size of the connection tier |
| WebSocket gateways | 600K ÷ ~50K sockets per node ≈ **12 gateways** (add headroom) | The tier is stateful. It needs a presence registry. Use least-connections balancing. Drain a node before a deploy |
| Moves | 500 moves per game × 250 games/s ≈ **125K/s average, ~250K/s peak**. One game sees fewer than 1 move/s | The load is many small games, not one hot key. Sharding by `game_id` spreads the load evenly |
| Game-state Redis | ~150K live games × (~2 KB board state + ~3 KB move list) ≈ **~750 MB** (~1.5 GB at peak). 250K writes/s ÷ ~100K per node | RAM is small. **Operations per second set the size**: 3+ shards, 6 with headroom. Use Redis Cluster by `game_id`. Each shard has one primary and one replica in another AZ, so 12 nodes in total |
| Matchmaking | 2 joins per game ≈ **500 joins/s** (1K peak) | The volume is low. The hard part is the **atomic claim** |
| Score updates | One per completed game ≈ **250/s** (500 peak) | One Redis sorted-set node is enough. The risk is duplicates, not load |
| Bandwidth | 250K moves/s × ~100 B per message on the wire (JSON, `game_id`, `seq`, headers) ≈ **25 MB/s** (~200 Mbps) to opponents | This is small. Bandwidth is not a problem |
| Storage | Result row ~200 B × 25M ≈ **5 GB/day ≈ 1.8 TB/yr**. Moves: store only the move, not the message: ~6 B in chess notation × 500 ≈ **~3 KB per game** ≈ **75 GB/day** (~27 TB/yr). If you stored the full 100 B message per move: 50 KB per game ≈ 1.25 TB/day (~450 TB/yr) | Keep results in a database. Keep the move list in a cold archive in AWS S3, in compact form, with a retention rule. Do not use it on the hot path. The 100 B and 6 B figures are assumptions: say which one you use |

### Functional & non-functional requirements (the ideal cut)

- **Functional** — A user signs up and joins the matchmaking queue. The system matches players by **rating**. The server validates each move and runs a **game clock**. A player can resign, offer a draw, or **reconnect and resume**. A disconnect timeout causes a **forfeit**. When a game ends, the system updates the rating and total score. It also adds 1 to the weekly score. A user can see the weekly leaderboard (top 10 and own rank) and the game history.
- **Non-functional** — Game state is **CP with a single writer per game** (one owner, no split brain). The leaderboard and history are **AP** (a lag of a few seconds is acceptable). A move round trip is **p99 under ~100 ms** inside a region. Matching takes about 30 s or less. The system does not lose an accepted move, even when a Redis primary fails (the replica confirms the write before the ack). Every wait has a timeout.

### Ideal architecture

![Architecture diagram for the ideal online gaming platform. Clients send HTTPS requests through an API Gateway to a Leaderboard Service for the top 10 and rank, to a User Service for accounts, and to a History Service that queries the Games DB by user and time. Clients also hold WebSocket connections, opened at lobby entry, to a tier of WebSocket Gateways that register each user in a Redis presence registry and send join and leave requests to a Matchmaking Service. The Matchmaking Service claims players atomically from a Redis match queue sorted by rating and creates a game on a Game Service. The Game Service owns each game by hashing the game id, keeps state and the move list in a Redis Cluster sharded by game id, where each shard has a primary and a replica in another availability zone, acknowledges a move only after the write reaches the replica, looks up the opponent gateway in the presence registry, and pushes events through the WebSocket Gateways. On completion the Game Service publishes a game completed event to Kafka keyed by game id. A Result Consumer inserts one row in the Games DB and writes one compressed move list per game to a move archive in AWS S3. The Leaderboard Service dedupes by game id and increments a Redis sorted set for the week, and can rebuild the weekly board from the Games DB after a loss. The User Service updates total score and rating in the User DB.](./diagrams/ideal-design.png)

| Layer | Component | Store |
|---|---|---|
| Edge | API Gateway (HTTP), WebSocket Gateways (stateful, ~12 at peak) | Presence registry (Redis, TTL) |
| Matching | Matchmaking Service | Match queue (Redis sorted set for each region, by rating) |
| Gameplay | Game Service (owner = hash of `game_id`) | Game state and move list (Redis Cluster, by `game_id`; each shard has a primary and a replica in another AZ) |
| Events | Kafka `game.completed`, key `game_id` | Replayable log |
| Derived views | Leaderboard Service · User Service · Result Consumer · History Service | Redis sorted set · User DB · Games DB · move archive in AWS S3 |

### Worked example — one game, from queue to leaderboard

```
1  open WSS at lobby entry        gateway: SET presence:A gw-3 EX 60      (refreshed by heartbeat)
2  join queue                     ZADD queue:eu 1520 A
3  match (one Lua script)         find in [1500,1540] and ZREM both -> B claimed, game_id = G1
                                  no match in 5 s -> widen the window (the candidate's "±1 level" idea)
4  create game on its owner       HSET game:G1 white A black B status ACTIVE turn 0     (owner = hash(G1))
5  move                           client sends {G1, seq 7, e2e4}; server validates turn, legality, clock
                                  HSET game:G1 board ...; RPUSH moves:G1 e2e4; WAIT 1 5  -> ACK seq 7
                                  GET presence:B -> gw-9 -> push {seq 7, e2e4} to B
                                  no ACK within a timeout -> client resends seq 7; server drops the duplicate
6  game ends (mate / resign / timeout / forfeit)
                                  status FINISHED, winner A; outbox -> Kafka game.completed {G1, A, B, ended_at}
7  leaderboard consumer           SET done:G1 1 NX EX 7d  -> if set: ZINCRBY lb:2026-W46 1 A     (one Lua script)
8  read                           ZREVRANGE lb:2026-W46 0 9 WITHSCORES     (top 10)
                                  ZREVRANK  lb:2026-W46 A                  (0-based; show rank + 1)
```

- **Atomic claim (step 3)** — The matcher removes a player when it claims that player. Two matchers cannot take the same player. See [Redis Sorted Sets](../../concepts/06-caching/redis-sorted-sets.md).
- **Ack after the write (step 5)** — The primary writes the move. Then `WAIT 1 5` waits up to 5 ms for the replica to confirm it. Only then does the server send the ack. If the game server crashes before the ack, the client sends the move again. If the primary fails after the ack, the replica already has the move, so the system does not lose a move that the client knows succeeded. `WAIT` adds about 1–2 ms across AZs (an assumption).
- **Redis game state fails** — *One node fails:* Redis Cluster promotes the replica in a few seconds. Only the games on that shard are affected (about 25K of 150K games with 6 shards). The Game Service sends no acks during the failover, the clients show "reconnecting" and send their unacked moves again, and the server pauses the game clock. *A primary and its replica fail together:* the live games on that shard lose their state. Both players hold the full move list, so they send it again when they reconnect, and the new owner validates it and rebuilds the game. If that is not possible, mark the game `ABANDONED` and make no rating change. A checkpoint every N moves to a durable store is an optional backstop.
- **Disconnect** — When the presence TTL ends, the system marks the player as disconnected. The game holds the seat for 30–60 s. Then the player forfeits. A client that reconnects sends its last `seq`. The server sends the moves that the client missed.
- **Routing the push** — Look up the opponent in the presence registry. Or use one pub/sub channel for each gateway. See [WebSockets](../../concepts/04-apis/websockets.md) and [Redis Pub/Sub](../../concepts/06-caching/redis-pub-sub.md).
- **Plain-language picture** — Think of a chess club with a referee at each table. The referee (game owner) writes each move on the scoresheet. Then the referee says "got it". A player who does not hear "got it" says the move again. The front desk (matchmaker) crosses a player off the waiting list when it seats that player.

### Walkthrough — one move through the Game Service and Redis

Player A sends move `seq 7` (`e2e4`) in game `G1`. Redis holds the game state on a **primary** with a **replica** in another AZ.

![Sequence diagram of one chess move. Client A sends the move through WebSocket Gateway A to the Game Service that owns game G1. The Game Service reads the game state from the Redis primary if it is not in memory, validates the move, and writes it with one Lua script. The primary applies the write in memory and copies it to the Redis replica asynchronously. The Game Service then sends WAIT 1 5, the primary asks the replica for its replication offset, and the replica confirms. After one replica confirms, the Game Service acknowledges the move to Client A and looks up the gateway of Client B in the presence registry. Then the Game Service pushes the move to WebSocket Gateway B, which sends it to Client B.](./diagrams/move-walkthrough.png)

| Step | Where | What happens |
|:-:|---|---|
| 1 | Client A → Gateway A | Client A sends `{G1, seq 7, e2e4}` over WSS. The gateway checks that the connection belongs to a player in `G1`. |
| 2 | Gateway A → Game Service | The gateway hashes `G1` on the ring and forwards the move to the **owner** of `G1`. |
| 3 | Game Service | The owner uses its copy of the game in memory. If it has no copy (a new owner, or a restart), it reads `game:G1` from the Redis primary: `last_seq`, `turn`, `board`, clocks. |
| 4 | Game Service | The owner validates the move. Is `seq` equal to `last_seq + 1`? Is it A's turn? Is the move legal? Is A's clock still running? **Duplicate** (`seq ≤ last_seq`): skip to step 7 and send the ack again. **Gap** (`seq > last_seq + 1`): ask the client to send the moves after `last_seq`. |
| 5 | Game Service → primary | The owner writes the move with **one Lua script**. The script checks `last_seq` again, so a second owner cannot write the same move. See the script below. |
| 6 | Primary → replica | The primary applies the write in memory and returns `OK`. It copies the write to the replica **asynchronously**. The copy is not part of the reply. |
| 7 | Game Service → primary | The owner sends `WAIT 1 5`. The primary asks the replica for its replication offset. The replica confirms that it applied the write. The primary returns `1`. If the replica does not answer in 5 ms, it returns `0`. |
| 8 | Game Service → Gateway A → Client A | Result `1`: the owner sends **ack `seq 7`**. Result `0`: the owner sends no ack, and Client A sends the move again (see the table below). |
| 9 | Game Service → presence registry | The owner reads `presence:B` and gets `gw-9`. It does this only **after** the replica confirmed the move. |
| 10 | Game Service → Gateway B → Client B | The owner pushes `{seq 7, e2e4}` to gateway `gw-9`. The gateway sends it to Client B. Client B drops a duplicate by `seq`. |
| 11 | Game Service | The owner stores the deadline for B's turn in the game hash and arms its timer. A new owner can arm the timer again from Redis. |

```
-- step 5: one atomic script on the primary
if tonumber(redis.call('HGET', KEYS[1], 'last_seq')) == tonumber(ARGV[1]) - 1 then
  redis.call('HSET', KEYS[1], 'board', ARGV[2], 'turn', ARGV[3], 'last_seq', ARGV[1], 'deadline', ARGV[4])
  redis.call('RPUSH', KEYS[2], ARGV[5])        -- moves:G1
  return 1
end
return 0                                        -- another owner or a duplicate wrote first
```

**Why the order matters**
- **Ack after the replica confirms.** Then a promoted replica always has every acked move.
- **Push to B after the replica confirms.** Then B never sees a move that a failover can remove.
- **`WAIT` blocks only the Game Service call.** The Redis server keeps serving other games. Each game makes less than 1 move per second, so a pool of connections is enough.

**What if it fails at this step?**

| Failure point | What the client sees | Result |
|---|---|---|
| The Game Service dies before step 5 | No ack | Nothing is written. Client A sends `seq 7` again to the new owner. The new owner applies it |
| The primary dies after step 5, before the replica has the write | No ack | The replica is promoted without `seq 7`. Client A sends it again. The new primary applies it |
| The primary dies after step 7 | No ack, or an ack that was already sent | The replica has `seq 7`. A resend is a duplicate: the owner replies with the ack |
| `WAIT` returns `0` (the replica is slow) | No ack | The client sends `seq 7` again. The primary already has it, so this is a duplicate. **The owner must run `WAIT` again before it acks.** Do not ack from the primary alone |
| The Game Service dies after step 7, before the ack | No ack | Client A sends `seq 7` again. It is a duplicate, `WAIT` returns `1` at once, and the owner sends the ack |
| Gateway B dies before step 10 | Client B sees nothing | Client B reconnects and sends its last `seq`. The owner sends the moves after it |
| Primary and replica both die | No ack, or a lost move that was acked | See "How much data is lost" below. The clients rebuild the game from their move lists |

### Database schema

| Table / key | Fields | Note |
|---|---|---|
| `games` | `game_id` (PK, ULID), `white_id`, `black_id`, `status` (`FINISHED`, `ABANDONED`), `winner_id`, `result`, `region`, `started_at`, `ended_at` | **Crux table.** The Result Consumer inserts one row when the game ends. The live `ACTIVE` state stays in Redis. The History Service reads it, and the Leaderboard Service rebuilds the weekly board from it. `ended_at` gives the week |
| `users` | `user_id` (PK), `name`, `rating`, `level`, `total_score`, `games_played`, `created_at` | The User consumer updates it from `game.completed`. **Rating** drives matching |
| `game_moves` (archive) | `game_id`, `seq`, `move`, `ts` | Cold data. One compressed object for each game in AWS S3. The hot copy is the Redis list |
| `game:{id}` (Redis hash) + `moves:{id}` (list) | board, turn, clocks, status · ordered moves | Live state. Set a TTL after the game ends |
| `queue:{region}` (Redis ZSET) | member = `user_id`, score = rating | Match queue |
| `presence:{user}` (Redis string, TTL) | `gateway_id` | The heartbeat refreshes the TTL |
| `lb:{week}` (Redis ZSET) | member = `user_id`, score = wins | Weekly key with a TTL. `done:{game_id}` is the dedupe marker |

**Key API**: WebSocket `join`, `leave`, `move {game_id, seq, move}`, `resign`. Server → client: `match.found`, `move`, `game.over`. HTTP: `GET /leaderboard/top?week=` · `GET /leaderboard/rank/{user_id}` · `GET /users/{id}` · `GET /games?user_id=` (history).

### Storage choices — which engine for which store

| Store | Category | Why this category, not another |
|---|---|---|
| `users` | **Relational** (PostgreSQL / MySQL) | The rows are small and structured. The system looks them up by key and updates them atomically (rating, total score). There are 10M rows |
| Live game state and move list | **In-memory KV** (Redis Cluster, by `game_id`, primary + replica in another AZ) | The write rate is ~250K writes/s with sub-millisecond latency. The state is small (~5 KB with the move list). The system discards it after the game. A database on the move path breaks the latency budget |
| Match queue | **In-memory sorted set** (Redis) | It gives a range lookup by rating and an atomic remove. The data is short-lived. Players rejoin the queue after a loss |
| Presence registry | **In-memory KV with TTL** (Redis) | An entry must end when the connection ends |
| Weekly leaderboard | **In-memory sorted set** (Redis ZSET) | It gives top-N and rank in `O(log n)`. The data is derived. Rebuild it from `games` after a loss |
| `games` (results, history) | **Wide-column NoSQL** (AWS DynamoDB / Cassandra) or relational with partitioning | There are 25M rows/day (~1.8 TB/yr). The system writes each row once. It reads by `game_id` or by user and time ("my past games") |
| Move archive | **Object storage** (AWS S3) | The data is cold and large. The system reads it rarely (replay, anti-cheat, disputes) |
| `game.completed` events | **Log-based broker** (Kafka, key `game_id`) | Three consumers can replay the events. Consumer lag is a monitored signal |

### Design trade-offs

- **Single owner for each game (hash of `game_id`), not any server with a shared lock.** The server applies the moves of one game in order, with no lock across nodes. Cost: when the owner fails, the system must assign a new owner. The new owner loads the state from Redis. Clients resume by `seq`.
- **Ack after the Redis write, not write-behind every 30 s.** The system does not lose a move that the client knows succeeded. Cost: one in-memory write on the hot path (microseconds). This is much cheaper than the candidate feared. Redis replication is asynchronous, so a failover can lose the last writes. We accept this. The client resend covers the moves without an ack.
- **State in Redis, sharded by `game_id`, not one writer with read replicas.** Game state has many writes. Replicas add failover, not write capacity. Shard for throughput (ops/s). Replicate for availability.
- **A replica in another AZ plus `WAIT 1`, not asynchronous replication alone.** Plain asynchronous replication can lose a move that the primary already acked. `WAIT 1` closes that gap for one extra millisecond or two. Cost: 12 nodes, not 6, and a failed `WAIT` means the move is not acked. It does not protect against a primary and a replica that fail together. For that case the clients' move lists are the backstop.
- **Events, not a synchronous call to the User Service.** One `game.completed` event goes to three independent consumers. The log can replay. Cost: the total score lags by a few seconds. This is acceptable because it is not on the move path.
- **Idempotent consumer (dedupe on `game_id`), not exactly-once delivery.** At-least-once Kafka plus a cheap marker gives the same result. Cost: one extra key for each game, kept for a week.
- **Rebuild the board from `games`, not treat Redis as the source of truth.** The system can lose the sorted set and replay it. Cost: a rebuild job. Weekly keys make the reset a key rotation, not a delete.
- **Match inside a region, with one global leaderboard.** Play has low latency. The global board needs only ~250 writes/s, so each region sends `game.completed` to one place. Cross-region matches are a later feature.
- **Rating, not level (games played).** Rating pairs players by skill, not by time spent. Cost: one Elo update for each game (a User-consumer job).
- **CP game state, AP leaderboard.** A game never has two writers. A top 10 that is a few seconds old does no harm.

### Logging, Monitoring & Alerts

| Signal | Alert threshold | Why it matters |
|---|---|---|
| **Move latency** (client send to opponent receive), p99 | > ~100 ms | The feel of the game is the product |
| **Matchmaking wait time**, p95 | > ~30 s | The queue is empty, or the window does not widen |
| **Unacked-move resends** each minute | Spike above baseline | Game owners fail, or the network is bad |
| **WebSocket connections for each gateway** and reconnect rate | Near ~50K for each node. Reconnect storm | Capacity problem, or a gateway fails over |
| **Game-state Redis ops/s and memory** for each shard | Near ~100K ops/s for each node | Add a shard before moves queue up |
| **Redis failover count** | Any in production | Confirms that the resend path works. Check for lost writes |
| **Redis replica lag and `WAIT` timeouts** | Lag > ~1 s, or timeouts rising | A failover now would lose moves, or the move path is slowing down |
| **Forfeit and abandon rate** | Sharp rise | Disconnect handling is wrong, or a release is bad |
| **`game.completed` consumer lag** (leaderboard, user, result) | > ~30 s | Leaderboard and total scores are old |
| **Duplicate-event rate** (`done:{game_id}` hits) | Unusual spike | Replays, or a producer retry loop |
| **Error rate and CPU for each service** | CPU > ~75% for a long time → scale out | Capacity (the candidate's rule, kept) |
| **Concurrent players by region and hour** | Capacity plan | Business signal from the candidate's list |

### Questions from the room — with ideal answers

The interviewer asked these in [`script.md`](./script.md). The answers use the ideal design above.

| # | Question asked | Ideal answer |
|:-:|---|---|
| 1 | How fresh must the leaderboard be? | A few seconds. The `game.completed` consumer lag is the freshness. Alert when lag is above ~30 s. Gameplay needs under ~100 ms. |
| 2 | What if no player is at the same level? | Wait up to a timeout. Widen the rating window as the wait grows. The claim is one atomic Lua script, so two matchers cannot take the same player. After the timeout, tell the player and let them keep waiting or leave. |
| 3 | The Game Service or Redis crashes before the 30 s sync. What happens? | Do not rely on a 30 s sync. The Game Service writes each move to the Redis primary and waits for the replica (`WAIT 1`) before the ack. A primary failure promotes the replica. See the data-loss table below. |
| 4 | The Game Service dies before it writes a move. Is the move lost? | The client never got an ack, so it sends the same `seq` again. The server applies it once and drops duplicates by `seq`. The system loses nothing that the client knows succeeded. |
| 5 | Can you reduce the data-loss window, or do you accept it? | Reduce it. The ack waits for the replica, which costs about 1–2 ms (an assumption). Do not write to a log on the move path. AOF `everysec` runs in the background. |
| 6 | 500K writes/s at peak. How does the architecture cope? | Moves are ~250K/s at peak, spread over many small games. Shard the game state by `game_id`: 6 shards at ~42K ops/s each, each with a replica. Add ~12–15 Game Service instances (about 20K moves/s each, an assumption). |
| 7 | How does game duration change the concurrent-player number? | Little's law: 250 games/s × ~600 s ≈ 150K games ≈ **300K players** (~600K at peak). This sets ~12 gateways. |
| 8 | How do both players reach the same Game Service instance? | Hash `game_id` on the hop from the WebSocket gateways to the Game Service. Both gateways send the same `game_id` to the same owner. The API gateway is not involved. |
| 9 | What if that Game Service instance dies mid-game? | The ring drops the node. The new owner loads `game:{id}` and `moves:{id}` from Redis on the next move. Each write checks `seq == last_seq + 1`, so a second owner cannot write. The turn deadline is in Redis, so the new owner arms the timer again. |
| 10 | Which protocol holds the persistent connections? | WSS at a separate WebSocket gateway tier (an L4 balancer, or L7 with Upgrade support). About 50K sockets per node. Use least-connections balancing, a heartbeat every 20–30 s, and drain a node before a deploy. HTTP stays on the API gateway. |
| 11 | How does the Game Service notify Player B? | Look up `presence:{B}` to get the gateway. Push the move to that gateway, which sends it on B's socket. If B is offline, B asks for the moves after its last `seq` when it reconnects. |
| 12 | When is the presence registry filled, and with what? | At WebSocket connect, which is lobby entry. The key is `presence:{user_id}` and the value is `gateway_id`. A heartbeat refreshes the TTL. A disconnect deletes the key. |
| 13 | How do you rebuild the weekly board if Redis is down? | Read the `games` table for the week (`ended_at`), count wins for each user, and write `lb:{week}` (or replay `game.completed` from Kafka). The dedupe marker `done:{game_id}` stops double counting. Run it as a batch job. Keep a replica so this is rare. |
| 14 | What worries you at 3 AM? | The move path: a Redis shard failover, a gateway reconnect storm, a Game Service ring change. Not the User DB, because total score is derived from `games` and can be recomputed. |
| 15 | What do you monitor? | See the monitoring table above: move latency, matchmaking wait, resends, connections per gateway, Redis ops/s and replica lag, failover count, consumer lag. |

### How much data is lost when a service or cache dies

The numbers assume the ideal design: 150K live games, 6 shards, ~0.8 moves/s per game, ~42K moves/s per shard at peak (~21K on average), and a replication lag of ~10 ms (an assumption).

| What dies | Moves the client knew succeeded | Other data lost | What recovers it |
|---|---|---|---|
| **Game Service instance** | **0** | A move in flight (no ack): the client sends it again. Timers in memory, if you keep them only there | The new owner loads state from Redis. Keep the turn deadline in Redis |
| **Game-state Redis primary**, with replica and `WAIT 1` | **0** | Unacked moves, about 1 per game on that shard (~25K games) | The replica is promoted. Clients send unacked moves again |
| **Same, without `WAIT`** (plain async replication) | Up to ~200–400 moves on that shard (the replication lag) | The same unacked moves | Both players hold the full move list. They resend it, and the server validates it |
| **Primary and replica together** | The whole live state of the shard (~25K games) unless rebuilt | The deadlines and clocks | Clients resend their move lists. Else mark the game `ABANDONED`, no rating change. A checkpoint every N moves is an optional backstop |
| **The design as drawn in the room** (state in Redis, log every 30 s, whole cache lost) | Up to **30 s of moves: ~25 per game**, ~600K moves per shard on average (~1.25M at peak) | Everything since the last log write | Only the log. This is why a 30 s window is too long |
| **Presence registry** | 0 | All entries (~600K users) | Gateways write them again at the next heartbeat (≤ ~30 s). Pushes fail until then, so clients resync by `seq` |
| **Match queue** | 0 | Players waiting: about 500 joins/s × ≤30 s ≈ up to ~15K | Clients time out and join again |
| **Leaderboard Redis** | 0 | The weekly board (it is derived) | Rebuild from `games` or Kafka. A replica makes this rare |
| **WebSocket gateway** | 0 | None. ~50K sockets drop | Clients reconnect with jitter and resume by `seq`. Presence entries expire by TTL |
| **Kafka broker** (replication 3, `acks=all`, `min.insync.replicas=2`) | 0 | None | The outbox republishes. Consumers dedupe on `game_id` |
| **User DB primary** | 0 | Under ~1 s of `total_score` updates if replication is asynchronous | Promote a replica. Recompute the total from `games` |
| **Games DB** (replicated) | 0 | A `games` row not yet written | Replay `game.completed`. The insert is idempotent on `game_id` |

The rule in one line: **the ack is the line between lost and not lost.** The system loses nothing it has acked, and the client resends anything it has not.

## Takeaways to drill

1. **Re-check the arithmetic before you move on, and say the unit.** `5M × 10 × 600 / 86,400` is ~350K players, not 30K; a 10× slip resized the whole connection tier. Players and games are different units.
2. **A game is a tiny hot state machine with one owner** — hash `game_id`, keep state in memory, and let one server apply moves in order.
3. **Ack only after the write; the client resends by sequence number.** That answers "what if the game server crashes?" without writing twice or conceding lost moves.
4. **Matchmaking is a claim, not a search** — find and remove in one atomic step; pair by rating, and widen the window with wait time.
5. **Open the socket at the lobby, not at the match** — the "match found" push needs a connection already registered in the presence registry.
6. **Events arrive twice** — the leaderboard consumer dedupes on `game_id`; publish one event and let each consumer read it, instead of a direct call plus an event.
7. **Raise failure modes yourself, per component, the moment you draw it** — Redis, Game Service, Kafka, gateway: "what if this fails, and what do I do?" Disconnect (hold the seat, then forfeit), crashed owner, duplicate events, matchmaking races, both players claiming a win (the server decides).
8. **Shard game state by `game_id`; replicate for availability only.** Ops/s per Redis node decides the shard count, not RAM.
9. **Take 30 seconds to list every store and service before drawing, put the `games` table in the first pass, and produce the API and schema** — on the agenda in S18, S20 and S21, and skipped each time.
10. **Draw the edge the walkthrough describes** — the push back to the opponent's gateway, the gateway writing presence, the labeled topic.
11. **Have the scaling checklist ready unprompted** — shard key per store, hot partitions, multi-region consistency, WebSocket connection limits, rate limiting and backpressure.

> → Consolidated feedback across all sessions lives in the [practice tracker](../README.md). Rehearse with the [Opening Ritual](../opening-ritual.md) + [Answer Framework](../answer-framework.md) before the next mock.
