# Session 23 — Movie Ticket Booking (BookMyShow / District style) · self-practiced

> This is a **self-practiced** design. I worked alone, with no AI interviewer and no platform score. For this reason, this page has no numeric scorecard. It checks the requirements, the design and the schema against the recurring lessons of this repo. The problem is a ticketing system: search movies and shows, pick seats, pay, and cancel. What went well: I wrote the agenda first. I wrote the **core entities before the API**. I stated the **CAP split for each path** (reservation consistent, reads available). I used a **`BookingSeat` row for each person**, so a partial cancel is one row. I used a **two-step reserve → pay flow with an expiry and a remover cron**. This is the hold-with-expiry lesson from S19, and I applied it without a prompt. What to fix: the estimate stops at an average of 20 bookings/s, but the crux of ticketing is a **flash sale on one show**. The seat status is a boolean, so there is **no `HELD` state and no atomic all-or-nothing claim**. There is **no cancel endpoint** and **no idempotency key**. The payment call takes **raw payment details**. "Search nearby" lost its geo index and its text index. The transcript is incomplete. The free transcription stopped in the middle of a sentence at the reserve API. For this reason, the architecture walkthrough, the trade-offs and the monitoring are not in the transcript. I judge them from the canvas only.

| | |
|---|---|
| **Problem** | Design a system like BookMyShow or District: search nearby movies and shows at a venue, book seats, and cancel a booking |
| **Focus** | One seat for one buyer under a flash sale, with a hold that expires, and a catalog that stays fast and available |
| **Format** | Self-practiced — no mock-platform score. [`script.md`](./script.md) holds the first ~30 minutes of the transcript (it stops at the reserve API). The three canvases below show the rest |
| **Weakest areas** | The hot-show estimate, the seat claim (no `HELD` state, no atomic claim), and the payment and cancel paths (no idempotency, raw payment details, no cancel endpoint) |

## The problem

> Create a system like **BookMyShow or District**: a user searches **nearby movies and shows** at a venue, **books a reservation** (selects seats), and can **cancel** it.

The crux is not search or payment. Many buyers want the same seats at the same time, and each seat can sell only once. A ticket sale has two loads. The average load is slow: about 23 bookings/s for the whole country. The spike load is sharp: it hits **one show**, for example an opening night. The design must stay correct during the spike. It must also hold a seat for a short time while the buyer pays.

## Terminology

| Term | Meaning |
|---|---|
| **Show** | One screening: a movie on a screen at a venue, at a start time. A venue has many shows each day. |
| **Show seat** | One seat of one show. It holds the sale state: available, held, or booked. |
| **Hold** | A seat reserved for one buyer for a short time (for example 10 minutes) while they pay. It expires if the buyer does not pay. |
| **Reaper** | A job that releases expired holds. |
| **Seat map** | The seat chart that the user sees. It is a hint, not the truth. The database decides. |
| **Hot show** | A show with far more buyers than seats, for example an opening night. |
| **Waiting room** | A queue that lets only some users into seat selection, so a hot show does not overload the database. |
| **Idempotency key** | A token from the client. A repeated request with the same token returns the first result and does not book twice. |
| **Outbox** | A row that is written in the same transaction as the booking. A relay then publishes it to Kafka, so the booking and its event cannot disagree. See [Distributed Transactions](../../concepts/08-distributed-systems/distributed-transactions.md). |

## Requirements & estimation

- **Functional** — There are two actors.
  - **User:** search for a movie by city and name, read the details of a movie and a show, book a reservation, and cancel a reservation.
  - **Admin:** create, update and delete a show, a venue and a movie.
  - Good: I named the actors first.
  - Missing: **search nearby** (the intro said it, but the requirements dropped it), **seat selection rules** (how many seats, the seat category and the price), the **cancel cut-off and the refund**, and **notifications** (the ticket).
- **Non-functional** — The system is scalable. It is **highly consistent for reservation** (consistency over availability). It is **highly available for reads** (search, shows and venues: availability over consistency). It is durable. S12 and S13 did not state this split. This session states it. There was no latency target.
- **Estimation** — DAU is 10M, with 0.2 bookings for each user each day. So `10M × 0.2 / 86,400 ≈ 20 bookings/s`, and **peak is 40/s** (2×). The read to write ratio is 100:1, so there are **2,000 reads/s, and the peak is 4,000**. There are 10K venues × 10 shows = **100K shows each day**. So about 2M bookings across 100K shows is about **20 bookings for each show**. The arithmetic is clean, and it ties to the read-heavy split. There are four gaps:
  - **The average hides the real peak.** 20 bookings/s over all shows is not the load that breaks a ticket system. One opening-night show can get hundreds of reserve attempts each second on a few hundred seat rows. This is the hot-key miss from S04 and S07 again.
  - **Peak = 2× is too low for ticketing.** Sales concentrate in the evening and on weekends. A release can also open for sale at one moment.
  - **Top-down only.** The estimate starts from users (DAU × 0.2). Build up from supply as a check: 10K venues × 10 shows × 100 seats × 70% occupied ÷ 3 seats per booking ≈ 2.3M bookings/day ≈ **23/s, peak ~50/s**. Both methods agree. The supply method also gives seat rows and storage, so use it first.
  - **No seat count, no storage and no hold count.** 100K shows × ~100 seats is 10M seat rows each day.
  - **"Nearby" disappeared.** The estimate and the API never mention a location.
- **Core entities** — `Venue`, `VenueSeat`, `Show`, `ShowSeat` (`bookingStatus` true or false), `Movie`, `User`, `Booking` (`expiry`, and a status of pending, completed or cancelled), and `BookingSeat` (the seat and the name of the person). Good: the entity list came first, and `BookingSeat` allows a partial cancel. Gap: `ShowSeat.bookingStatus` is a boolean.
- **API** — Admin: CRUD for venue, show and movie. User: `GET /v1/search?city&description`, `GET /v1/movie/{id}`, `GET /v1/shows/movie/{id}` (grouped by venue), `GET /v1/shows/{id}` (details and seat chart), `POST /booking/reserve {show_id, seats}`, and `POST /booking/payment {booking_id, payment details}`. The `user_id` is in a header.

![Requirements canvas for a movie ticket booking system like BookMyShow or District. The agenda lists functional requirements, non functional requirements, estimations, API design, architecture, DB schema, trade offs, and logging monitoring and alerts. The actors are user and admin. The user can search for a movie by city and name, read the details of a movie and a show, book a reservation, and cancel a reservation. The admin can create, update and delete a show and a venue. Non functional requirements: scalable, high consistency for reservation, high availability for reads such as search, show and venue, and durable. Estimations: 10 million daily active users, 0.2 bookings for each user each day, 20 bookings per second on average and 40 at peak, write to read ratio 1 to 100, 2000 reads per second on average and 4000 at peak, 10 thousand venues, 10 shows for each venue each day, and 100 thousand shows each day. Core entities: Venue, VenueSeat, Show, ShowSeat with a booking status, Movie, User, Booking with an expiry and a status of pending, completed or cancelled, and BookingSeat with the name of the person.](./diagrams/requirements.png)

![API design canvas. Admin APIs: POST, PUT, GET by id and DELETE for venue, show and movie. User APIs: GET v1 search with city and description returns a list of results. GET v1 movie by id returns information about a movie. GET v1 shows for a movie by id returns a list of shows for that movie, grouped by venue. GET v1 shows by id returns the show details and the seat chart. POST booking reserve takes a show id and a list of seats, with the user id in the headers. POST booking payment takes a booking id and payment details, with the user id in the headers.](./diagrams/api-design.png)

## The design I produced

![Architecture canvas from the practice session. A client and an admin client go through an API Gateway with authentication, authorization and rate limiting. A Payment Service calls an external payment provider, writes a Payments DB and tells the Bookings Service about the payment. A Bookings Service writes a Bookings DB that contains bookings, booking seats and show seats. The Bookings DB replicates to a second Bookings DB. A Bookings Cache reads from the second Bookings DB on a cache miss. A Remover CRON works on the Bookings DB. A Movie Read Service reads a Movies Cache, which reads a Movies Read DB on a cache miss. A Movie Write Service writes a Movies DB that contains venue, shows and movie, and that replicates to the Movies Read DB. A Kafka box is drawn without connections.](./diagrams/architecture.png)

- **Booking path** — The **Bookings Service** writes the **Bookings DB**. This database holds `bookings`, `booking_seat` and `show_seat` together. Good: seat state and bookings are in one database, so a claim and a booking can commit as one transaction (the S19 lesson).
- **Two-step flow and expiry** — Reserve creates a pending booking with an expiry. The **Payment Service** talks to the external provider, writes the **Payments DB** and tells the Bookings Service. A **Remover CRON** clears expired bookings. This is the hold-with-expiry pattern, and I applied it without a prompt.
- **Catalog path** — A **Movie Read Service** uses a **Movies Cache** and a read DB. A **Movie Write Service** writes the **Movies DB** (venue, shows, movie). This split is right: reads are available, and writes are consistent.
- **Weak spots on the canvas:**
  - The **Kafka box has no edges**. Nothing publishes to it and nothing consumes from it.
  - A **Bookings Cache and a reader replica** have no stated role. A reserve check must read the writer, never a cache.
  - There is **no search service or index**. The API takes `city` and `description`, which needs a text index. "Nearby" needs a geo index.
  - There is **no waiting room and no seat-map path** for a hot show.
  - There is **no refund or cancel path**.
  - The captured material does not show how the chosen seats are claimed atomically. It also does not show what the user sees while a seat is held.

## What lost points — and the fix

| What the design missed | What a senior answer looks like | Study |
|---|---|---|
| **The hot show had no size.** The estimate ends at 20 bookings/s average and 40 peak. | Size **one show**. About 300 seats and ~30K users in the first minute give ~500 reserve attempts/s on one set of rows. This is 12× the peak of the whole system. Say what it decides: a **waiting room** that admits about 2× the seats, a cached seat map for the chart reads, and a conditional update on the database. | [Estimation](../../concepts/01-envelope-estimation/back-of-the-envelope-estimation.md) · [Concurrency Control](../../concepts/08-distributed-systems/concurrency-control.md) |
| **The seat status is a boolean.** `bookingStatus` true or false has no `HELD` state and no hold expiry on the seat. The all-or-nothing claim on five seats is not on the canvas. | `show_seat.status` is `AVAILABLE`, `HELD` or `BOOKED`, with `hold_expires_at`. One transaction runs `UPDATE show_seat SET status='HELD' ... WHERE seat_id IN (...) AND (status='AVAILABLE' OR hold expired)`. It then checks that the row count equals the seat count. If not, it rolls back and returns `409`. Lock the seats in `seat_id` order to avoid deadlocks. | [Concurrency Control](../../concepts/08-distributed-systems/concurrency-control.md) · [S19 — Hotel booking](../19-session/README.md) |
| **No cancel endpoint.** Cancel is a functional requirement, but the API has no cancel route. | `POST /v1/bookings/{id}/cancel {seat_ids?}` before a cut-off (for example 2 hours before the show). It marks the `booking_seat` rows as cancelled and releases the `show_seat` rows. It then starts an idempotent refund. `BookingSeat` already makes a partial cancel one row. | [API Design](../../concepts/04-apis/api-design.md) |
| **No idempotency key** on reserve or payment. A retried request can create two bookings or two charges. | Use an `Idempotency-Key` on `POST /bookings` and on pay. Store it with a unique index on the booking. Dedupe a webhook by the provider's event id. | [API Security](../../concepts/04-apis/api-security.md) · [Webhooks](../../concepts/04-apis/webhooks.md) |
| **`POST /booking/payment` takes raw payment details.** The card data enters your servers, so the whole system is in PCI scope. | The client sends the card to the **provider's hosted form** and receives a **token**. Your API takes only the token. The provider's webhook confirms the payment. | [API Security](../../concepts/04-apis/api-security.md) |
| **Search lost its meaning.** The intro said "nearby", but the API is `city` + `description`, and no search store is drawn. | Put a **search index** (Elasticsearch) behind the Search Service. Feed it with CDC from the catalog DB. Index by city, movie name and location, and support a nearby query. The catalog is small (about 10K venues), so one index is enough. | [Full-Text Search](../../concepts/05-databases-and-storage/full-text-search.md) · [Databases — Fundamentals](../../concepts/05-databases-and-storage/databases-fundamentals.md) |
| **The seat chart has no cache design.** `GET /shows/{id}` returns the chart, but a hot show gets thousands of polls each second. | Keep one **bitmap for each show** in Redis (a few hundred bytes). Update it from booking events. Clients poll every few seconds. Say that the chart is a hint and the database decides at reserve time. | [Caching](../../concepts/06-caching/caching.md) · [Real-Time Communication](../../concepts/04-apis/realtime-communication.md) |
| **Unused and unclear boxes.** The Kafka box has no edges. A Bookings Cache and a replica have no role. There is no event for tickets or seat-map updates. | Wire Kafka through an **outbox** (booking events go to notification, seat map and analytics), or delete it. A reserve reads the seat state from the primary. | [Event-Driven Architecture](../../concepts/07-messaging-and-events/event-driven-architecture.md) · [Distributed Transactions](../../concepts/08-distributed-systems/distributed-transactions.md) |
| **The failure modes and the late-payment case** are not in the transcript. | If a payment succeeds after the hold expired, confirm only if the hold is still valid. If not, refund. If a webhook is lost, reconcile by polling the provider. If the reaper is down, a reserve still treats an expired hold as free, so correctness does not depend on the reaper. | [Resilience Patterns](../../concepts/09-reliability-and-operations/resilience-patterns.md) |
| **The transcript has no monitoring.** | See Logging, Monitoring & Alerts in the ideal design: seat-conflict rate, hold age, unreconciled payments, seat-map lag. | [Observability](../../concepts/09-reliability-and-operations/observability.md) |
| **Small API gaps.** `PUT /venue` has no id. `GET /venue/{id}` is under the admin list. `user_id` in a header is not authentication. | Use `PUT /v1/admin/venues/{id}`. Take the user from the **authenticated token**, never from a client header. | [API Design](../../concepts/04-apis/api-design.md) |

## What went well

- **Agenda on the canvas first** — functional → non-functional → estimation → API → architecture → schema → trade-offs → monitoring. It kept the session in order.
- **Entities before the API** — a core-entity list first made the API and the schema consistent.
- **The CAP split for each path** — reservation is consistent over available. Reads are available over consistent.
- **`BookingSeat` for each person** — a partial cancel (four of five people still go) is one row.
- **Hold with an expiry** — a pending booking with `expiry`, a `pending / completed / cancelled` status and a remover cron. I applied it without a prompt (S19).
- **One database for seats and bookings** — a claim and a booking can commit together.
- **Read and write services split** — with caches on the catalog.
- **Clean arithmetic** — 10M × 0.2 / 86,400 ≈ 20/s, and 100:1 gives 2,000 reads/s.

---

## The ideal design

**The crux:** One seat must sell to one buyer, even when thousands of buyers want the same show at once. The seat table decides it. Each seat has three states (`AVAILABLE`, `HELD`, `BOOKED`) and a hold expiry. One transaction claims all chosen seats or none. A waiting room limits how many buyers reach that table for a hot show.

### Functional & non-functional requirements (the ideal cut)

- **Functional** — A user searches by city, name and **nearby**. A user reads a movie, its shows grouped by venue, and the seat chart of a show. A user **reserves** chosen seats (a hold of about 10 minutes), **pays**, and gets a ticket. A user **cancels** a booking or some seats before a cut-off and gets a refund. An admin manages venues, movies and shows. Out of scope: reviews, food orders, dynamic pricing.
- **Non-functional** — Reservation is **CP**: no seat is sold twice, and a confirmed booking is never lost. Reads are **AP**: a seat chart can be a few seconds old. Reserve p99 under ~500 ms (an assumption). A hold expires after about 10 minutes. A hot show does not slow the other shows.

### Ideal estimation

| Number | Value | Decision it forces |
|---|---|---|
| Bookings (build up from supply) | 10K venues × 10 shows × 100 seats × 70% occupied ÷ 3 seats per booking = 7M seats ÷ 3 ≈ **2.3M bookings/day** → `÷ 10^5` ≈ **23/s average, ~50/s peak**. A sale peak is higher: evening and weekends could reach 5× | The system average is small. One primary database is enough |
| Reads | 100:1 → **~2.5K/s average, ~5K/s peak** | Cache the catalog and the seat map. Reads never touch the booking primary |
| **Hot show** | ~300 seats (a large screen), ~30K buyers in the first minute (assumption) ≈ **500 reserve attempts/s on one show**. This is 10× the whole system's peak of ~50/s | **This sets the design.** Use a waiting room, a conditional update on the seat rows, and a cached seat map |
| Seat-chart polls | 30K users polling every 3 s = **10K reads/s** on one show | Serve a ~100 B bitmap from Redis. Never read `show_seat` from the database for the chart |
| Holds | Reserve attempts ~2× bookings ≈ 50/s. × 600 s hold ≈ **30K concurrent holds** (~90K held seats) | Small. The reaper scans an index on `hold_expires_at` |
| Seat rows | 100K shows × 100 seats = **10M rows/day** × ~60 B ≈ 0.6 GB/day. Keep ~3 weeks hot ≈ 13 GB | Partition `show_seat` and `booking` by show date. Archive old partitions |
| Bookings storage | 2.3M × ~300 B + 7M seat rows × ~80 B ≈ **1.3 GB/day ≈ 470 GB/yr** (~1.4 TB with 3 copies) | One primary with replicas. No sharding |
| Payments | 23–50/s. Provider time ~2 s (assumption) → ~50–100 in flight | The payment call is asynchronous. A webhook confirms it |
| Catalog and search | ~10K venues, ~100K shows/day; index under 1 GB | One Elasticsearch index. Search is not a scale problem |

### Database schema and key API

The tables run from data that changes rarely (the catalog) to data that changes on every sale (seats, bookings, payments).

| Table / key | Fields | Note |
|---|---|---|
| `venue` | `id`, `name`, `address`, `description` | Catalog data. Changes rarely |
| `venue_seat` | `id`, `venue_id`, `name` (for example `P12`) | The seat layout of a venue. Changes rarely. It is copied into `show_seat` when a show is created |
| `movie` | `id`, `name`, `description`, `director_name`, `actors`, `rating`, `duration` | Catalog data. Changes rarely |
| `show` | `id`, `name`, `venue_id`, `movie_id`, `start_time`, `end_time`, `status` | Catalog data. Changes when an admin schedules a show |
| `show_seat` | `show_id`, `seat_id` (PK together), `seat_name` (for example `P12`), `status` (`AVAILABLE`, `HELD`, `BOOKED`), `hold_booking_id`, `hold_expires_at`, `price` | **Crux table #1.** The conditional update is the claim. Index `(status, hold_expires_at)` for the reaper. Partition by show date |
| `user` | `id`, `name`, `email`, `phone_number` | Account data |
| `booking` | `id`, `user_id`, `show_id`, `status` (`PENDING`, `CONFIRMED`, `CANCELLED`, `EXPIRED`), `amount`, `expires_at`, `idempotency_key` (unique), `payment_id`, `created_at` | **Crux table #2.** Written in the same transaction as the claim |
| `booking_seat` | `booking_id`, `seat_id` (PK together), `show_id`, `attendee_name`, `status` | Allows a partial cancel |
| `payment` | `id`, `booking_id` (unique), `provider_ref`, `status`, `amount`, `provider_event_ids` | The webhook dedupe key |
| `outbox` | `id`, `event`, `payload`, `published_at` | Same transaction as the booking |
| `seatmap:{show_id}` (Redis) | A bitmap of 2 bits for each seat | A hint for the seat chart. Rebuilt from `show_seat` |
| `waitroom:{show_id}` (Redis sorted set) | member = `user_id`, score = arrival time | Admission queue for hot shows |

**Key API — Reserve seats:** `POST /v1/bookings {show_id, seat_ids}` with an `Idempotency-Key` → `201` or `409 {unavailable_seat_ids}`. It claims the seats and starts the hold.

**All endpoints**

| API name | Endpoint | What it does |
|---|---|---|
| Search | `GET /v1/search?city&q&lat&lng&date` | Finds movies and shows by city, name and location |
| Movie details | `GET /v1/movies/{id}` | Returns one movie |
| Shows of a movie | `GET /v1/movies/{id}/shows?city&date` | Lists the shows, grouped by venue |
| Seat chart | `GET /v1/shows/{id}/seats` → `{seats, version}` | Returns the seat map of a show |
| **Reserve seats** | `POST /v1/bookings` (`Idempotency-Key`) → `201` / `409 {unavailable_seat_ids}` | Claims the seats and starts the hold |
| Pay | `POST /v1/bookings/{id}/pay {payment_token}` → `202` | Charges the card token |
| Booking status | `GET /v1/bookings/{id}` | Returns the state of a booking |
| Cancel | `POST /v1/bookings/{id}/cancel {seat_ids?}` → `200 {refund}` | Cancels all seats or some seats, and starts a refund |
| Admin venues | `POST /v1/admin/venues`, `PUT` and `DELETE /v1/admin/venues/{id}` | Creates, changes and removes a venue. Shows and movies use the same pattern |

### Ideal architecture

![Architecture diagram for the ideal movie ticket booking system. Customers and admins go through an API Gateway. The catalog side has a Search Service on Elasticsearch, a Catalog Read Service with a Redis cache and a catalog database replica, and a Catalog Write Service that writes the catalog database, which feeds Elasticsearch and the cache by change data capture. The seat chart comes from a Redis seat map cache with one bitmap per show. The booking side sends a hot show through a Waiting Room that admits about twice the number of seats, then to a Booking Service. The Booking Service claims seats, creates the booking and writes an outbox row in one transaction on the Booking DB primary, which has a synchronous replica in another availability zone. A Hold Reaper releases expired holds. The Booking Service creates a payment through a Payment Service and a payment provider with a hosted card form, and the provider webhook confirms the payment. An Outbox Relay publishes booking events to Kafka. A Seat Map Updater sets the seat bits in Redis, and a Notification Service sends the ticket.](./diagrams/ideal-design.png)

| Layer | Component | Store |
|---|---|---|
| Edge | API Gateway (auth, rate limit) · Waiting Room (hot shows) | Waiting-room queue (Redis sorted set) |
| Catalog | Search Service · Catalog Read and Write Services | Elasticsearch · catalog cache (Redis) · catalog DB (primary + replica) |
| Booking | Booking Service · Payment Service · Hold Reaper | Booking DB primary with a synchronous replica |
| Seat chart | Seat Map Updater | Seat map cache (Redis, a bitmap per show) |
| Events | Kafka `booking.events` · Outbox Relay · Notification Service | Replayable log |

### Walkthrough — reserve, pay and confirm

| Step | Where | What happens |
|:-:|---|---|
| 1 | Client → API Gateway | The user selects seats and sends `POST /v1/bookings {show_id, seat_ids}` with an `Idempotency-Key`. The gateway reads the user from the token. |
| 2 | Waiting Room | For a hot show, the gateway sends the user to the waiting room. The room admits about 2× the seats at a time. It gives each admitted user a short token. Other users see their queue position. A normal show skips this step. |
| 3 | Booking Service | It checks the idempotency key. A repeat returns the first answer. |
| 4 | Booking DB (one transaction) | **Claim, booking and outbox together.** Lock the seats in `seat_id` order. Run `UPDATE show_seat SET status='HELD', hold_booking_id=:b, hold_expires_at=now()+10 min WHERE show_id=:s AND seat_id IN (...) AND (status='AVAILABLE' OR hold_expires_at < now())`. If the row count is not equal to the number of seats, roll back. Return `409` with the taken seats. If the row count is correct, insert `booking` (`PENDING`, `expires_at`), the `booking_seat` rows and an `outbox` row. Then commit. |
| 5 | Booking Service → client | `201 {booking_id, expires_at, amount}`. The seats are held for 10 minutes. |
| 6 | Client → payment provider | The client sends the card to the provider's **hosted form** and gets a **token**. Then it calls `POST /v1/bookings/{id}/pay {payment_token}` with an `Idempotency-Key`. |
| 7 | Payment Service | It creates a payment for `booking_id` (unique), charges the token and returns `202`. |
| 8 | Provider → Payment Service | A signed **webhook** reports the result. The service dedupes it by the provider's event id. |
| 9 | Booking Service (one transaction) | On success, run `UPDATE show_seat SET status='BOOKED' WHERE hold_booking_id=:b AND status='HELD' AND hold_expires_at >= now()`. Set `booking` to `CONFIRMED`. If the hold expired and the seats are gone, **refund** the user and tell them. |
| 10 | Outbox → Kafka | The relay publishes `booking.confirmed`. The Seat Map Updater sets the seat bits. The Notification Service sends the ticket. |
| 11 | Hold Reaper | Every 30 s it sets expired holds back to `AVAILABLE` and sets the booking to `EXPIRED`. A reserve already treats an expired hold as free. The reaper keeps the data clean. It does not decide correctness. |

**Cancel** — `POST /v1/bookings/{id}/cancel {seat_ids?}`. In one transaction, check the cut-off, set the `booking_seat` rows to `CANCELLED`, set the `show_seat` rows to `AVAILABLE`, and write an outbox row. The Payment Service then runs an idempotent refund. The seat map updates from the event.

**What if it fails at this step?**

| Failure point | Result |
|---|---|
| The Booking Service dies before step 4 commits | Nothing is written. The client retries with the same key. |
| It dies after step 4, before the response | The hold exists. The retry returns the same booking by idempotency key. |
| The payment succeeds after the hold expired | Step 9 finds no valid hold. The service refunds. |
| The webhook is lost | A reconciliation job polls the provider for `PENDING` bookings and confirms or releases them. |
| The reaper is down | Holds linger, but a new reserve treats an expired hold as free. No double sale. |
| The waiting room (Redis) is down | Fail open with the gateway rate limit. The database claim is still the guard. |
| The primary dies | The synchronous replica is promoted. No confirmed booking is lost. |

### Worked example — one booking, then two users for one seat

Show `S1` has seats `A5`, `A6` and `A7`. All three start as `AVAILABLE`. Alice wants `A5` and `A6`. Bob wants `A6` and `A7`. Both press "Reserve" at the same moment.

**State 0 — before anyone acts**

| show_id | seat_id | status | hold_booking_id | hold_expires_at |
|---|---|---|---|---|
| S1 | A5 | AVAILABLE | — | — |
| S1 | A6 | AVAILABLE | — | — |
| S1 | A7 | AVAILABLE | — | — |

**Step A — Alice's transaction starts first (T1).** It locks `A5`, then `A6`, in `seat_id` order. It runs the claim:

```sql
BEGIN;
UPDATE show_seat
   SET status = 'HELD', hold_booking_id = 'B100', hold_expires_at = now() + interval '10 min'
 WHERE show_id = 'S1' AND seat_id IN ('A5','A6')
   AND (status = 'AVAILABLE' OR hold_expires_at < now());
-- row count = 2, equal to the 2 seats requested -> continue
INSERT INTO booking (id, user_id, show_id, status, expires_at, idempotency_key)
VALUES ('B100', 'alice', 'S1', 'PENDING', now() + interval '10 min', 'k-alice-1');
INSERT INTO booking_seat (booking_id, seat_id, show_id, attendee_name, status)
VALUES ('B100','A5','S1','Alice','HELD'), ('B100','A6','S1','Alice','HELD');
INSERT INTO outbox (event, payload) VALUES ('booking.held', '{"booking":"B100"}');
COMMIT;
```

**Step B — Bob's transaction (T2) arrives while T1 is still open.** It sends the same kind of `UPDATE` for `A6` and `A7`. `A6` is locked by T1, so T2 **waits**. It does not read a stale value, and it does not fail.

**Step C — T1 commits. T2 wakes up and checks its `WHERE` clause again on the new row.** `A6` is now `HELD` with an expiry in the future. The row does not match. T2 updates only `A7`, so the row count is 1. Bob asked for 2 seats. The service rolls back T2, so `A7` is **not** held for Bob. It returns `409 {unavailable_seat_ids: ["A6"]}`.

**State 1 — after both transactions**

| show_id | seat_id | status | hold_booking_id | hold_expires_at |
|---|---|---|---|---|
| S1 | A5 | HELD | B100 | 10:10:00 |
| S1 | A6 | HELD | B100 | 10:10:00 |
| S1 | A7 | AVAILABLE | — | — |

**Step D — Alice pays.** The webhook arrives at 10:03. Step 9 runs:

```sql
UPDATE show_seat SET status = 'BOOKED'
 WHERE hold_booking_id = 'B100' AND status = 'HELD' AND hold_expires_at >= now();
-- row count = 2 -> set booking B100 to CONFIRMED
```

| show_id | seat_id | status | hold_booking_id |
|---|---|---|---|
| S1 | A5 | BOOKED | B100 |
| S1 | A6 | BOOKED | B100 |
| S1 | A7 | AVAILABLE | — |

**Step E — Bob retries with `A7` only.** The claim matches one row and the row count is 1. Bob gets `A7`.

**How the design stops a double sale**

| Danger | Guard |
|---|---|
| Two users claim the same seat | The `UPDATE` takes a row lock. The second user waits, then re-checks the `WHERE` clause. Only one `UPDATE` can change an `AVAILABLE` row to `HELD`. |
| Bob gets one seat of two | The row count must equal the number of seats. If not, roll back. The claim is all or none. |
| Two users each wait for a seat the other holds (deadlock) | Every transaction locks seats in `seat_id` order. A circular wait cannot form. |
| The first user does not pay | At 10:10 the hold expires. The next reserve treats the seat as free, because `hold_expires_at < now()`. |
| Alice pays at 10:11, after her hold expired and Bob took `A5` | Step 9 matches 0 rows, because `hold_booking_id` is now Bob's. The service refunds Alice. |
| Alice presses "Reserve" twice | The `Idempotency-Key` is unique on `booking`. The second call returns `B100`. |
| Two Booking Service instances run at once | The guard is in the database row, not in the service memory. Any number of instances is safe. |

**Isolation level:** `READ COMMITTED` is enough here. The `WHERE` clause is the check. The row lock makes the check and the write one step. The code does not read first and write later, so there is no "check-then-act" gap. The code does not need `SERIALIZABLE`.

### Storage choices — which engine for which store

| Store | Category | Why this category, not another |
|---|---|---|
| `show_seat`, `booking`, `booking_seat`, `payment`, `outbox` | **Relational** (PostgreSQL), one database | The claim, the booking and the outbox row must commit together. A conditional multi-row update needs row locks. ~1 GB/day fits one primary |
| Catalog (`venue`, `show`, `movie`, …) | **Relational** with a read replica | Small structured data. Admin writes are rare. CDC feeds search |
| Search | **Search index** (Elasticsearch) | Text, city and nearby queries. A relational `LIKE` does not rank or filter by location well |
| Catalog cache | **In-memory KV** (Redis) | Hot reads at ~2K–4K/s. Stale data is acceptable |
| Seat map | **In-memory bitmap** (Redis) | A few hundred bytes per show. It takes the chart load off the database. It is a hint and can be rebuilt |
| Waiting room | **In-memory sorted set** (Redis) | A queue ordered by arrival time, for hot shows only |
| Events | **Log-based broker** (Kafka) | A replayable fan-out to the seat map and to notifications. Consumer lag is a monitored signal |

### Design trade-offs

- **One database for seats and bookings, not separate services.** The claim and the booking commit as one transaction. No saga is needed. Cost: seats and bookings scale together. At ~1.3 GB/day this is not a limit.
- **A conditional update on the seat rows, not a distributed lock.** The database itself prevents a double sale, and there is no lock to leak. Cost: row contention on the best seats of a hot show. Mitigation: the waiting room, and locking in `seat_id` order.
- **A hold with an expiry (`HELD`), not a direct sale.** The buyer has time to pay, and an abandoned cart frees the seats. Cost: seats are unavailable for up to 10 minutes. Set the hold time from the payment time.
- **A waiting room for hot shows, not unlimited admission.** It protects the booking primary and keeps the sale fair. Cost: a more complex flow and a queue to run. Use it only for flagged or measured hot shows.
- **A cached seat map, not seat reads from the database.** 10K reads/s on one show would load the primary. Cost: the chart can be a few seconds old. The claim at reserve time is the truth, so a stale chart causes a `409`, not a double sale.
- **The provider's hosted form with a token, not raw card data on our API.** It keeps our system out of PCI scope. Cost: we depend on the provider's page and webhook.
- **A webhook plus a reconciliation job, not a webhook alone.** A lost webhook cannot leave a seat held forever. Cost: a polling job.
- **A synchronous replica for the booking primary, not asynchronous only.** At ~50 writes/s the extra wait is small. A confirmed booking is never lost. Cost: slightly slower commits and a stall if the replica is down.
- **Outbox plus Kafka, not a database write followed by a publish.** The booking and its event commit together or not at all. Cost: a relay.
- **CP booking, AP catalog.** A reserve reads the primary. Search and the seat chart read caches and replicas.

### Logging, Monitoring & Alerts

| Signal | Alert threshold | Why it matters |
|---|---|---|
| **Seat conflict rate** (`409` per reserve), per show | A sharp rise on one show | A hot show. Turn on the waiting room |
| **Reserve latency**, p99 | > ~500 ms | Lock waits on a hot show |
| **Database lock wait time** and primary CPU | Rising | The claim is the hot spot |
| **Held seats and the age of the oldest hold** | The oldest hold older than hold time + a few minutes | The reaper is not running |
| **Pending-booking age** | A `PENDING` booking older than the hold time | A lost webhook or a stuck payment |
| **Unreconciled payments** (paid but not confirmed, or confirmed but not paid) | Any | Money and seats disagree. This must be zero |
| **Payment webhook failures and lag** | Any sustained rise | Confirmations are late |
| **Refund failures** | Any | Customers are owed money |
| **Seat-map lag** (event to bitmap) | > ~5 s | The chart is far behind the truth |
| **Kafka consumer lag** (seat map, notifications) | > ~30 s | Stale charts, late tickets |
| **Waiting-room length and admit rate** | Growing queue | Capacity or fairness problem |
| **Invariant check:** seats `BOOKED` for more than one booking | **Any** | A double sale. This must always be zero |
| **Search latency and cache hit ratio** | p99 above target, or hit ratio below baseline | Catalog reads are slow |
| **Replica lag** of the booking DB and catalog DB | > ~1 s | Failover risk, stale reads |

## Takeaways to drill

1. **Size the hot show, not the average.** 23 bookings/s is small. ~500 reserve attempts/s on one show's seat rows is the load that breaks the system.
2. **A seat has three states and an expiry.** `AVAILABLE`, `HELD`, `BOOKED`, and `hold_expires_at`. A boolean cannot hold a seat while the buyer pays.
3. **Claim all seats or none in one transaction.** A conditional multi-row update with a row-count check, in `seat_id` order, together with the booking and the outbox row.
4. **The seat chart is a hint.** Cache it as a bitmap. The database decides at reserve time.
5. **Protect the database from a hot show with a waiting room.** Admit about 2× the seats. Fail open if the waiting room is down, because the claim still guards correctness.
6. **Idempotency on reserve, pay and refund.** The client sends the key. A webhook is deduped by the provider's event id.
7. **Never take raw card data.** Use the provider's hosted form and a token.
8. **A late payment gets a refund.** Confirm only if the hold is still valid.
9. **Do not lose "nearby".** If the intro asks for nearby search, the API and the index must carry it.
10. **Wire every box.** A Kafka box with no edges, or a cache with no role, looks like "named but not understood".

> → Consolidated feedback across all sessions lives in the [practice tracker](../README.md). Rehearse with the [Opening Ritual](../opening-ritual.md) + [Answer Framework](../answer-framework.md) before the next mock.
