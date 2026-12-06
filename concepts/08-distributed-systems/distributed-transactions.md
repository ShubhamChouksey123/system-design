# Distributed Transactions — 2PC, Saga, Outbox & CDC

---

One business action often touches **two systems**: a database and a message broker, or two services with two databases. A single `COMMIT` cannot cover both. If one step succeeds and the next fails, the systems **disagree** (a booking with no event, a charge with no order). This doc lists the four ways to handle that, and when to use each. Interviewers ask it as "how do you update the DB and publish an event reliably?" or "how do you book a flight and a hotel together?"

## 1. The dual-write problem

| Order | Failure | Result |
|---|---|---|
| Commit to DB, then publish | Crash between the two | Data saved, **event lost**. Consumers never learn about it |
| Publish, then commit to DB | Commit fails | **Event for data that does not exist** |
| Retry the publish until it works | Retry after a timeout that actually succeeded | **Duplicate event** |

No ordering of two separate writes is safe. You need either **one atomic write** (outbox) or a **protocol across both** (2PC, Saga).

## 2. The four options

| Option | Idea | Consistency | Use when |
|---|---|---|---|
| **Local transaction** | Keep both writes in **one database**, one `COMMIT` | Strong | Everything fits in one DB. Always try this first |
| **Outbox + relay** (or CDC) | Write the event to an `outbox` table **in the same transaction**. A relay publishes it later | Eventual, at-least-once | DB write + broker publish |
| **Saga** | A chain of local transactions. On failure, run **compensating** actions | Eventual | Several services, each with its own DB |
| **2PC** (two-phase commit) | A coordinator asks all parties to prepare, then commit | Strong, **blocking** | Rare. Inside one database engine or XA-capable systems |

## 3. Outbox pattern + relay

1. In the business transaction, write the data **and** an `outbox` row. Both commit together or not at all.
2. A separate **relay** reads unpublished rows, publishes them to the broker, and marks them published.

```sql
BEGIN;
UPDATE show_seat SET status = 'BOOKED' WHERE hold_booking_id = :b;
INSERT INTO outbox (event, key, payload) VALUES ('booking.confirmed', :b, :json);
COMMIT;

-- relay loop (polling)
SELECT id, event, key, payload FROM outbox
 WHERE published_at IS NULL ORDER BY id LIMIT 100
 FOR UPDATE SKIP LOCKED;          -- several relays can run without reading the same row
-- publish each row to Kafka (key = business id), wait for the ack
UPDATE outbox SET published_at = now() WHERE id IN (...);
```

| Relay type | How | Pros | Cons |
|---|---|---|---|
| **Polling** | A loop runs the `SELECT` above every 100 ms–1 s | Simple. No extra infra | Extra DB load. Delay equals the poll interval |
| **CDC** (change data capture) | A tool such as **Debezium** reads the DB log (Postgres WAL, MySQL binlog) and publishes new outbox rows | Low delay. No polling load. Keeps commit order | More infra to run. Needs log access |

- **Delivery is at-least-once.** If the relay publishes and crashes before it marks the row, it publishes again. Consumers **must be idempotent** (see §6).
- **Ordering:** key each message by the business id (for example `booking_id`). One key lands in one partition, so its events stay in order.
- **Relay down:** the business writes still work. Events queue up and flow again when the relay returns. Delete or archive published rows on a schedule, or the table grows without limit.

## 4. Saga — a chain of local transactions

Each step is a local transaction in one service. If step *N* fails, the saga runs a **compensating action** for each earlier step (a refund, a release, a cancel). A compensation is a **new business action**, not a rollback.

| Style | How | Pros | Cons |
|---|---|---|---|
| **Choreography** | Each service reacts to the previous service's event | No central point. Loose coupling | Hard to see the whole flow. Cyclic dependencies |
| **Orchestration** | One orchestrator calls each step and decides the next | Clear flow. Easy to monitor and test | The orchestrator is a new component to run |

Example: *book trip* = reserve flight → reserve hotel → charge card. If the charge fails, cancel the hotel, then cancel the flight.

- **Steps must be idempotent** and **compensations must be idempotent**. A step can run twice.
- **A saga is not isolated.** Other users can see the half-finished state (a held seat, a pending order). Design for it: use an expiring **hold** or a `PENDING` status.
- **A compensation can fail.** Retry it until it works, and alert a human if it keeps failing.

## 5. Two-phase commit (2PC)

| Phase | What happens |
|---|---|
| **Prepare** | The coordinator asks every participant "can you commit?". Each locks its rows and votes yes or no |
| **Commit** | If all vote yes, the coordinator tells all to commit. If any votes no, all roll back |

- **Blocking:** if the coordinator dies after "prepare", participants **hold locks** until it returns.
- **Latency and availability:** every participant must be up, and each commit waits for the slowest. Most brokers and NoSQL stores do not support it. Prefer outbox or Saga.

## 6. Make consumers safe: idempotency

At-least-once delivery means duplicates. Choose one:

| Technique | How |
|---|---|
| **Natural idempotency** | The operation gives the same result when repeated (set a bit, `status = 'BOOKED'`) |
| **Inbox / dedupe table** | Store the event id in a table with a unique index, in the same transaction as the effect. A duplicate fails the insert and is skipped |
| **Conditional write** | `UPDATE ... WHERE status = 'HELD'`. The second run matches 0 rows |

See [Concurrency Control](./concurrency-control.md) for idempotency keys, and [Message Queue](../07-messaging-and-events/message-queue.md) and [Apache Kafka](../07-messaging-and-events/apache-kafka.md) for delivery guarantees.

## 7. Choosing

| Situation | Choice |
|---|---|
| One database | A local transaction |
| DB write + publish an event | **Outbox + relay**. Choose CDC at high volume |
| Several services must succeed together | **Saga**. Use orchestration if the flow has more than 3 steps |
| Need strong cross-system consistency, and the systems support it | 2PC, and accept the blocking |
| An external system (payment provider) | Saga with idempotency keys and a reconciliation job. 2PC is not possible |

## 8. Real-world tools

| Tool | Role |
|---|---|
| **Debezium** | CDC for Postgres, MySQL, MongoDB. Publishes to Kafka |
| **Apache Kafka** | The log that receives outbox events |
| **Temporal**, **Netflix Conductor**, **AWS Step Functions** | Saga orchestration with durable state and retries |

## 9. Signals to monitor

| Signal | Alert |
|---|---|
| **Outbox lag** — age of the oldest row where `published_at IS NULL`, and table size | Lag above ~30 s: the relay is stuck. A growing table: cleanup is not running |
| **Saga stuck in a step** longer than its timeout | Any: a compensation or a step is failing |
| **Compensation failures** | Any: a human must act |

## One-Paragraph Summary

A database commit and a broker publish are two writes, and no ordering of them is safe, so a crash loses an event or invents one. Keep everything in one local transaction when you can. To publish an event, write it to an **outbox** table in the same transaction as the data, and let a **relay** (a polling loop or **CDC** such as Debezium) publish it to Kafka. Delivery is **at-least-once**, so consumers must be **idempotent**, using natural idempotency, an inbox dedupe table, or a conditional write. Key events by business id to keep order. For several services, use a **Saga**: local transactions with idempotent **compensating** actions, either choreographed or orchestrated, and design for the visible half-finished state with holds and pending statuses. Use **2PC** rarely, because it blocks and needs every party available. Monitor **outbox lag**, table size, stuck sagas and compensation failures.
