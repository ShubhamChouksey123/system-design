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

![Sequence diagram of the dual write problem. The booking service commits the seat as booked in the database and the database confirms. The service then crashes before it publishes the booking confirmed event to Kafka. The database says booked but no event exists, so the seat map and the ticket email never update.](./diagrams/dual-write-crash.png)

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

![Sequence diagram of the outbox pattern. The booking service starts a transaction, updates the seat, inserts an outbox row and commits, so both writes commit together. A relay loop selects unpublished rows with skip locked, publishes each to Kafka keyed by booking id, waits for the ack and then marks the row published. If the relay crashes after the publish and before the update it publishes the same row again. The consumer inserts the event id into an inbox table with a unique index, so a duplicate is skipped.](./diagrams/outbox-relay.png)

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

![Sequence diagram of the outbox pattern with change data capture. The service writes the data row and the outbox row in one transaction. The commit goes to the database transaction log, which is the Postgres WAL or the MySQL binlog. Debezium tails the log without a polling query and reads the committed outbox row in commit order. It publishes the row to Kafka keyed by business id. Kafka delivers it to the consumers at least once, and each consumer dedupes with an inbox table.](./diagrams/outbox-cdc.png)

- **Delivery is at-least-once.** If the relay publishes and crashes before it marks the row, it publishes again. Consumers **must be idempotent** (see §6).
- **Ordering:** key each message by the business id (for example `booking_id`). One key lands in one partition, so its events stay in order.
- **Relay down:** the business writes still work. Events queue up and flow again when the relay returns. Delete or archive published rows on a schedule, or the table grows without limit.

## 4. Saga — a chain of local transactions

Each step is a local transaction in one service. If step *N* fails, the saga runs a **compensating action** for each earlier step (a refund, a release, a cancel). A compensation is a **new business action**, not a rollback.

| Style | How | Pros | Cons |
|---|---|---|---|
| **Choreography** | Each service reacts to the previous service's event | No central point. Loose coupling | Hard to see the whole flow. Cyclic dependencies |
| **Orchestration** | One orchestrator calls each step and decides the next | Clear flow. Easy to monitor and test | The orchestrator is a new component to run |

![Sequence diagram of an orchestrated saga that fails. The orchestrator reserves the flight, reserves the hotel and then asks the payment service to charge the card, which fails. The orchestrator then runs compensations in reverse order: it cancels the hotel and then cancels the flight. The saga ends as failed. The orchestrator stored its state after every step so it can resume after a crash.](./diagrams/saga-orchestration-failure.png)

![Sequence diagram of a choreographed saga. In the forward events the order service emits order created to the flight service, which emits flight reserved to the hotel service, which emits hotel reserved to the payment service. There is no orchestrator. In the failure events the payment service emits payment failed to the hotel service, which compensates and emits hotel cancelled to the flight service, which compensates and emits flight cancelled to the order service.](./diagrams/saga-choreography-failure.png)

Example: *book trip* = reserve flight → reserve hotel → charge card. If the charge fails, cancel the hotel, then cancel the flight.

- **Steps must be idempotent** and **compensations must be idempotent**. A step can run twice.
- **A saga is not isolated.** Other users can see the half-finished state (a held seat, a pending order). Design for it: use an expiring **hold** or a `PENDING` status.
- **A compensation can fail.** Retry it until it works, and alert a human if it keeps failing.

## 5. Two-phase commit (2PC)

| Phase | What happens |
|---|---|
| **Prepare** | The coordinator asks every participant "can you commit?". Each locks its rows and votes yes or no |
| **Commit** | If all vote yes, the coordinator tells all to commit. If any votes no, all roll back |

![Sequence diagram of two phase commit. In phase one the coordinator sends prepare to participants A and B. Each locks its rows, writes a prepared record to its log and votes yes. In phase two the coordinator writes the commit decision to its log, sends commit to both, and both acknowledge and release their locks. If any vote were no, the coordinator would send rollback to all.](./diagrams/two-phase-commit.png)

![Sequence diagram of a two phase commit coordinator crash. Both participants vote yes and lock their rows. The coordinator crashes before it sends commit. Both participants hold their locks and wait, because they cannot commit when the decision may be rollback and cannot roll back when the decision may be commit. Every other transaction that needs those rows waits. The coordinator restarts, reads its log, sends commit, and the participants release their locks.](./diagrams/two-phase-commit-coordinator-crash.png)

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

![Decision flow chart. If all writes fit in one database, use a local transaction. If not and the second write is a broker publish, use the outbox with a relay, or CDC at high volume. If several services are involved and the parties are external or lack XA support, use a saga. Otherwise, if strong consistency across systems is needed, use two phase commit and accept the blocking, and if not, use a saga. Orchestrate the saga if it has more than 3 steps.](./diagrams/choosing-approach.png)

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
