# Session 25 — Distributed Email Service (Gmail style) · ✅ 7.5/10

> A brand-new prompt, scored **7.5/10 numerically** and **"Borderline Hire"** in the platform's own words (▲0.5 over [session 22](../22-session/README.md), the last platform-scored session). The structure was strong: an agenda on the canvas first, a full send path and a full receive path across two providers, CDC-fed search, pre-signed attachment uploads, user and provider reputation scores, and named monitoring. The weak spots are the same ones that recur across the log: **scaling answers arrived on prompts** (the Kafka hot partition needed a hint), the **estimate was off by 10× for sending** (10K/s written, about 100K/s real) and never sized receive, and the **data layer contradicted itself** (writer and reader replicas with promotion, then Cassandra or AWS DynamoDB). Bounce handling, real-time push and multi-region were never raised.

| | |
|---|---|
| **Problem** | Design an email service like Gmail that handles billions of emails, with fast search, high availability and security |
| **Focus** | Send path, receive path, search, and the scale and failure answers behind them |
| **Overall** | **7.5 / 10** — ✅ Pass *(platform verdict: Borderline Hire)* |
| **Weakest areas** | Scale & Trade-offs 6.5 · Problem-Solving 7.0 |
| **Full transcript** | [`script.md`](./script.md) |

## The problem

> Design an email service like Gmail that can handle billions of emails, provide fast search capabilities, and ensure high availability and security.

The crux is not the mail protocol. Email has a hard promise: when a server replies `250 OK`, the email is **accepted**, and the system must not lose it. The design must write the email to durable storage **before** it replies, and every later step must be safe to retry. The second crux is the access pattern. A user reads "my inbox, newest first, page by page", while the system writes about 500K mailbox rows/s across 1 billion mailboxes. The mailbox must partition by user.

## Terminology

| Term | Meaning |
|---|---|
| **SMTP** | Simple Mail Transfer Protocol. Servers use it to send mail to other servers, and clients use it to submit mail. |
| **MTA** | Mail Transfer Agent. A server that sends and receives mail over SMTP. |
| **MX record** | A DNS record that names the mail server for a domain. The sender looks it up to find where to deliver. |
| **IMAP** | Internet Message Access Protocol. A mail client uses it to read a mailbox. IMAP keeps the mail on the server, so many devices see the same mailbox. |
| **POP3** | Post Office Protocol, version 3. A mail client uses it to read a mailbox. POP3 downloads the mail to the device, and usually removes it from the server. |
| **SPF, DKIM, DMARC** | Checks that prove a sender is real. SPF lists the allowed sending servers. DKIM signs the message. DMARC sets the policy when SPF or DKIM fails. |
| **Message-ID** | A header with a unique id that the sender's server writes. The system uses it to find duplicates. |
| **Label** | A tag on a message, such as `INBOX`, `SENT` or `Work`. A message can have many labels. A folder allows only one. |
| **Thread** | A group of messages in one conversation. |
| **Bounce (DSN)** | A delivery status message that tells the sender that delivery failed. |
| **Greylisting** | A receiver rejects a first-time sender with a temporary error. A real server retries. Most spam bots do not. |

## Requirements & estimation

![Canvas with the agenda, functional and non-functional requirements, out of scope items, the estimation and the API definitions for list folders, list messages in a folder, get a message, send a message and delete a message.](./diagrams/requirements.png)

**What I produced.** The agenda went on the canvas first (requirements, estimation, API, architecture, DB schema, trade-offs, monitoring). I asked one clarifying question (corporate or general-purpose mail) and scoped out user registration and address generation.

| Part | What I wrote |
|---|---|
| Functional | Send, receive and delete an email. Search by text in from, body and subject. Classify into inbox, spam, sent and trash. List the emails in a category |
| Non-functional | Durable and reliable, resilient, highly available, scalable and performant, extensible. No numbers: no latency target, no availability figure |
| Estimation | 1B users, 10 sent and 40 received per user per day. Send throughput `10^9 × 10 / (60 × 60 × 24) = 10K/s`. 50 KB for each email. `10^9 × 40 × 365 × 50 KB = 730 PB/year`. 20% have a 500 KB attachment: `1460 PB/year` |
| API | Five endpoints with a common `x-user_id` header: list folders, list messages in a folder, get a message, send (`POST /v1/messages`), delete. Response and request fields only |

**Gaps in this part:**

- **No peak, no read QPS, no bandwidth.** The two storage numbers (730 PB and 1460 PB a year) are right for the inputs, but nothing decided on them: no tiering, no dedupe, no object-store choice came from them. The 50 KB figure is labeled "metadata", yet it is a whole email.
- **No limits or latency targets.** Message size, attachment size, search freshness and delivery time were not asked. The platform marked this down too.
- **Scope was not closed.** Labels, drafts, read receipts and notifications were neither included nor scoped out. Attachments are not in the functional list, though the design handles them.
- **API without a contract.** There is no pagination, no `Idempotency-Key` on send, no error codes, and no attachment-upload endpoint, although the architecture uses a pre-signed URL.

## The design I produced

![Sender side canvas. The sender client calls the API Gateway, which routes to the search service, the get emails service and the mail validation service. Mail validation writes to the Kafka outbound queue. Email send workers read it, call malware and spam checks, the user score service and a destination URL service, write to the metadata DB, and send to the destination SMTP server. A Debezium reader on the metadata DB feeds Kafka and the search index writers, which fill the AWS Elasticsearch search DB behind a search cache. The attachment goes to AWS S3 by pre-signed URL.](./diagrams/sender_architecture.png)

![Receiver side canvas. The sending server reaches the API Gateway, then the mail validation service that acts as the SMTP server, with a receive policy check. It publishes to the Kafka inbound queue. Email receive workers call the malware check, the spam check and the email provider score service, and write to the metadata DB writer. The writer replicates to a reader instance. A get emails service reads through the metadata cache, which falls back to the reader on a miss.](./diagrams/architecture.png)

**Send path.** The client uploads attachments straight to AWS S3 by pre-signed URL. The call goes through the API Gateway (authentication, authorization, rate limit) to a mail validation service. It writes the email to the Kafka outbound queue. For a large body, the metadata DB gets the body first, and Kafka carries only an id. Send workers read the queue and run a malware scan and a spam check. A destination URL service resolves the receiver's SMTP server from the domain. The worker sends, writes the metadata and retries with backoff. A bad scan drops the email and lowers a user score.

**Receive path.** The sending server reaches the receiver's gateway, and the mail validation service acts as the SMTP server and runs a receive policy check. It publishes to a Kafka inbound queue. Receive workers run malware and spam checks, score the sending provider, and write the metadata. The writer replicates asynchronously to readers. A "get emails" service reads through a Redis cache that falls back to the reader. A new email invalidates the cached list.

**Search.** Debezium reads the metadata DB log, publishes change events to Kafka, and index writers fill an AWS Elasticsearch index behind a search cache. The freshness target I gave was about 30 seconds. The index shards by `user_id`.

**What the diagram gets wrong or leaves out:**

- **Inbound mail goes through the user-facing API Gateway.** An outside mail server finds us through the MX record and connects over SMTP on port 25. It has no user token, so "AuthN + AuthZ" cannot apply. The right checks are SPF, DKIM, DMARC and a per-sender rate limit, at a separate inbound SMTP gateway.
- **No answer to "when is the email safe?"** The receive path has a Kafka queue, which is the right idea, but the diagram never says that `250 OK` goes back only after the ack. That is the central promise of the system.
- **The Sent copy is written by the send worker.** The order of "send over SMTP" and "write to the metadata DB" is not clear on the canvas. A crash between the two gives a sent email with no Sent copy, or a second send. An outbox row in the same write as the Sent copy closes this.
- **The data layer contradicts itself.** The canvas shows a writer instance, replicas and "the reader is promoted". That is relational language. At the end I named Cassandra or AWS DynamoDB, which have no promotion step. Debezium on a write-ahead log also assumes a relational source. There is no schema and no partition key for 730 PB a year.
- **The failure paths are missing.** There is no bounce, no dead-letter queue and no terminal state after the retries end. There is no push path, so a user learns of new mail only by polling.
- **Two diagrams, one design.** Splitting sender and receiver was clear and showed cross-provider thinking. But the receiver box repeats the whole stack, and the stores are drawn twice. A single diagram with one mailbox store, labeled by flow, shows that a local recipient skips SMTP.

## Scorecard

Scored by the mock platform. The change is against [session 22](../22-session/README.md), the last platform-scored session ([S23](../23-session/README.md) and [S24](../24-session/README.md) were self-practiced).

| Axis | Score | Δ | Note |
|---|:-:|:-:|---|
| Requirements Gathering | 8.0 | ▲1.0 | A clarifying question, clear scope-outs and a full agenda. Size limits, search SLA and edge features were not asked |
| Design Skills | 7.5 | ▲0.5 | Complete send and receive paths with good separation. No bounce handling, no real-time notification, and the attachment-to-metadata link was not shown |
| Problem-Solving | 7.0 | ▲0.5 | Idempotency, failover and the storage cap were good. The Kafka hot partition and the list-cache invalidation needed prompts |
| Scalability & Trade-offs | 6.5 | ▼0.5 | Sound estimates, but bottlenecks came from the interviewer. No multi-region, retention or tiered storage |
| Communication | 8.0 | — | A clear roadmap, systematic flows and detailed diagrams |
| **Overall** | **7.5** | ▲0.5 | **✅ Pass** — the platform's verdict is "Borderline Hire" |

## What lost points — and the fix

Rows 1–7 and the last row follow the platform's list and its follow-up advice. Rows 8–10 are my own review of the canvas and the numbers.

| What I missed | What a senior answer looks like | Study |
|---|---|---|
| **Scaling came on prompts.** The search index, the hot Kafka partition and the list-cache invalidation each came after a question. I said "add more consumers to the partition", which Kafka does not allow, and needed a hint to drop `user_id` as the key | Raise the bottleneck as you draw the component. A partition has one consumer in a group, so a hot key needs a different key or more partitions. Say the limit with the choice | [Apache Kafka](../../concepts/07-messaging-and-events/apache-kafka.md) · [Sharding & Partitioning](../../concepts/05-databases-and-storage/sharding-and-partitioning.md) |
| **No failure path on send.** No bounce, no dead-letter queue, no end to the retries | Retry with backoff for days, then write a bounce into the sender's inbox. Park poison messages in a dead-letter queue and alert on its depth | [Resilience Patterns](../../concepts/09-reliability-and-operations/resilience-patterns.md) · [Message Queue](../../concepts/07-messaging-and-events/message-queue.md) |
| **No real-time notification** | A WebSocket gateway fed by a mailbox event. An offline user sees the mail on the next open | [WebSockets](../../concepts/04-apis/websockets.md) · [Real-Time Communication](../../concepts/04-apis/realtime-communication.md) |
| **No multi-region, retention or tiering** at 730 PB a year | Replicate the log, the mailbox and the object store across zones. Tier objects by age (hot, warm, cold). Set a retention rule for spam and trash | [Object & Blob Storage](../../concepts/05-databases-and-storage/object-blob-storage.md) · [Databases — Scaling](../../concepts/05-databases-and-storage/databases-scaling.md) |
| **Consistent hashing for a heavy user.** It spreads users across shards, not one user's data. The 15 GB cap answers the size, not the hot partition | Partition by `(user_id, month)`, so one heavy user spans many partitions over time. Keep the cap as a quota, not as the sharding plan | [Sharding & Partitioning](../../concepts/05-databases-and-storage/sharding-and-partitioning.md) |
| **Requirements without limits.** No message size, attachment size, search latency or delivery time | Ask: maximum message size, search freshness, delivery time. Write them as non-functional numbers | [Non-Functional Requirements](../../concepts/02-foundations/non-functional-requirements.md) |
| **The attachment link to the metadata** was not shown | Store the body and attachments in an object store by content hash. The mailbox row keeps a reference | [Object & Blob Storage](../../concepts/05-databases-and-storage/object-blob-storage.md) |
| **A data layer that contradicts itself, and no schema.** Writer, readers and promotion, then Cassandra or AWS DynamoDB. Debezium on a WAL. No partition key | Pick one engine for the mailbox (wide-column, partitioned by user and month) and use its vocabulary. Feed search from mailbox events, not from a WAL. Draw the schema and the crux table | [NoSQL Databases](../../concepts/05-databases-and-storage/nosql-databases.md) · [Distributed Transactions](../../concepts/08-distributed-systems/distributed-transactions.md) |
| **Inbound mail through the API Gateway; no durable `250 OK`.** Outside servers use the MX record and SMTP, not a user token. The reply point was not named | A separate inbound SMTP gateway that checks SPF, DKIM and DMARC. Publish to a replicated log, wait for the ack, then reply `250 OK` | [Write-Ahead Log & Durable Ingestion](../../concepts/08-distributed-systems/write-ahead-log-and-durable-ingestion.md) · [API Gateway & Reverse Proxy](../../concepts/03-networking-and-delivery/api-gateway-and-reverse-proxy.md) |
| **Breadth over depth.** Every agenda item got coverage, but the scaling and trade-off depth came at the end or on a prompt. In a follow-up, the platform said depth beats breadth in 60 minutes | Say the scaling point as you draw the box. At the outbound Kafka queue: "ordering is not needed for send, so round robin avoids a hot partition". At the cache: "lists need invalidation on a new email, bodies are immutable". Keep the API and monitoring to a few lines, and give the time to depth | [Answer Framework](../answer-framework.md) · [Interview Framework](../../concepts/00-framework/system-design-interview-framework.md) |

## What went well

- **A clear agenda on the canvas first**, followed in order: requirements, estimation, API, architecture, schema, trade-offs, monitoring. The platform called this out.
- **A good clarifying question** (corporate or general mail) and clean scope-outs.
- **Both provider sides drawn end to end.** The sender (Gmail) and the receiver (Outlook) each had a full path, with a real SMTP hand-off.
- **Pre-signed URL uploads** for attachments, so the API hosts carry no file bytes.
- **Kafka between validation and workers** on both paths, with an at-least-once read and an **idempotency key** (the email id) to drop duplicates.
- **CDC with Debezium into an Elasticsearch index**, sharded by `user_id`, with a stated freshness target of about 30 seconds.
- **User and provider reputation scores.** A rare, real-world addition that protects delivery.
- **Cache invalidation fixed on the spot:** immutable bodies need none, and the list cache is cleared on a new email.
- **Observability with named signals:** Kafka consumer lag, bytes in and out, cache hit ratio, CPU and disk for each store, and business metrics such as the spam count.

---

## The ideal design

**The crux:** An accepted email must never be lost, and each mailbox must stay fast to read. The design writes every email to a replicated log before it replies `250 OK`. Then idempotent workers filter spam, store the body and attachments in an object store, and write small mailbox rows that partition by user. Search and push read the mailbox events, so they never slow the write path.

### Functional & non-functional requirements (the ideal cut)

- **Functional** — A user sends an email to many recipients, with attachments up to 25 MB. A user receives email from other users and from outside servers. A user lists a mailbox by label, newest first, and opens a message and its thread. A user marks mail as read or starred, adds and removes labels, and moves mail to the trash. A user searches mail by text, sender and date. The client gets a push when new mail arrives. The system also supports IMAP clients. Out of scope: calendar, contacts, the spam model internals, and the compose editor.
- **Non-functional** — **Durability first:** no accepted email is lost (a write to a mailbox survives a data-center loss). **Availability** of 99.99% for read and receive. **Consistency per path:** CP for the user's own mailbox actions (after "mark as read" succeeds, the next read shows it), and AP for search and the unread counters (a few seconds late is fine). Delivery between local users in under 5 seconds at p99 (an assumption). Inbox first page in under 300 ms at p99 (an assumption). The system accepts duplicates from retries and removes them. Trade away: global search freshness and exact counters.

### Ideal estimation

Assumptions: 1B users. Each user sends 10 emails/day and receives 40 emails/day. A message has about 1 KB of metadata, about 10 KB of body text, and a 10% chance of an attachment of about 500 KB.

| Number | Value | Decision it forces |
|---|---|---|
| Send | 1B × 10 = 10B/day ÷ 10^5 = **100K/s average, 200K/s peak** | A queue between the API and the SMTP workers. Send is not synchronous |
| Receive | 1B × 40 = 40B/day ÷ 10^5 = **400K/s average, 800K/s peak** | A durable log in front of the mailbox. The mailbox database never faces the raw peak |
| Mailbox row writes | 40B received + 10B sent copies = 50B/day = **500K/s average, ~1M/s peak** | A wide-column store, partitioned by user. One relational primary cannot take this |
| Mailbox reads | 20 reads per user per day (a list or an open) = 20B/day = **200K/s average, 400K/s peak** | A cache for the first page of the inbox. Reads are about half of the writes |
| Search | 1 search per user per day = 1B/day ≈ **10K/s** | Small. The size of the index, not the query rate, is the cost |
| Metadata storage | 50B rows × 1 KB = **50 TB/day** = ~18 PB/year. ×3 replicas = **~55 PB/year** | Wide-column store with replicas. Keep rows small: no body, no attachment |
| Body storage | 40B unique messages × 10 KB = 400 TB/day. Compress 2× → **~200 TB/day** | Body goes to the object store. It is large and read only when a user opens the message |
| Attachment storage | 40B × 10% × 500 KB = 2 PB/day. Deduplicate by hash (about half repeats) → **~1 PB/day** | **Attachments dominate storage.** Object store, deduplicated, with erasure coding (1.5×) and tiering to cold storage |
| Total object storage | ~1.2 PB/day ≈ 440 PB/year. With 1.5× erasure coding → **~660 PB/year** | Tier by age: hot, warm and cold. Most mail is never opened after one week |
| Search index | ~2 KB per message × 40B = **80 TB/day**. Keep ~90 days hot ≈ 7 PB | Index recent mail on fast disks. Search older mail on a slower tier |
| Inbound bandwidth | 40B × (10 KB + 50 KB average attachment) = 2.4 PB/day = **~24 GB/s ≈ 190 Gbps average, ~400 Gbps peak** (1 Gbps = 125 MB/s) | Many stateless SMTP gateways. A 10 Gbps host carries about 8 Gbps, so about **50 hosts** at peak. TLS raises the count |
| Push connections | 10% of users online = **100M WebSocket connections**. At 100K per host → **~1,000 gateway hosts**. 100M × ~10 KB = ~1 TB memory | A separate, stateful gateway tier. It scales apart from the API |
| Largest mailbox | A heavy user with 10M messages × 1 KB = **10 GB** in one partition | Bucket the partition by month. Do not let one user fill a partition |
| Account data | 1B users × ~200 B = **~200 GB** | Fits one relational primary with replicas. No sharding needed for this table |

### Database schema and key API

The tables run from the crux (mailbox data) to supporting data. All mailbox tables use `user_id` in the partition key, so one user's read touches one partition.

| Table | Fields | Note |
|---|---|---|
| `messages` | `(user_id, month)` partition key. `message_id` and `received_at` clustering key, newest first. `thread_id`, `rfc_message_id`, `from`, `to_preview`, `subject`, `snippet`, `size`, `flags` (read, starred), `label_ids`, `body_ref`, `attachment_refs` | **Crux table #1.** One row for each message in each mailbox. `message_id` is a hash of `(rfc_message_id, recipient)`, so a retry writes the same row |
| `messages_by_label` | `(user_id, label_id, month)` partition key. `received_at` and `message_id` clustering key, newest first. `from`, `subject`, `snippet`, `flags` | **Crux table #2.** A denormalized copy of the list-row fields. "Inbox, newest first" reads one partition and needs no join |
| `threads` | `user_id` partition key. `thread_id` clustering key. `subject`, `last_message_at`, `message_ids` | Groups a conversation |
| `labels` | `user_id` partition key. `label_id`. `name`, `type` (system or user) | Small. A user has tens of labels |
| `attachments` | `content_hash` key. `object_key`, `size`, `refcount` | Deduplication. Many messages share one object |
| `outbox` | `(user_id)` partition key. `send_id` clustering key. `payload_ref`, `status` | Written in the same batch as the Sent copy. The relay reads it |
| `user` | `user_id`, `email_address` (unique), `display_name`, `quota_bytes` | Account data. A relational store |
| Unread counters (Redis) | `unread:{user_id}:{label_id}` → count | A hint. Rebuilt from `messages_by_label` |
| Search document | Routing key `user_id`. `subject`, `from`, `to`, `body_text`, `label_ids`, `date` | One index, routed by user. Fed from `mail.delivered` events |

**Key API — Send a message:** `POST /v1/messages/send {to[], cc[], bcc[], subject, body, attachment_ids[]}` with an `Idempotency-Key` → `202 {message_id}`, `400` for a bad address, `413` for a message above 25 MB, or `429` when the rate limit applies. The `202` means "accepted and durable". Delivery is asynchronous.

**All endpoints**

| API name | Endpoint | What it does |
|---|---|---|
| Upload attachment | `POST /v1/attachments {name, size}` → `{upload_url, attachment_id}` | Returns a pre-signed URL. The client uploads straight to the object store |
| **Send** | `POST /v1/messages/send` (`Idempotency-Key`) → `202` / `400` / `413` / `429` | Writes the Sent copy and the outbox row, then queues the send |
| List | `GET /v1/labels/{label}/messages?cursor&limit` → `{messages[], next_cursor}` | Lists one label, newest first, with a cursor |
| Read | `GET /v1/messages/{id}` → `{headers, body_url, attachments[]}` | Returns a message. The body and attachments come by pre-signed URL |
| Modify | `POST /v1/messages/{id}/modify {add_labels[], remove_labels[], read}` | Changes labels and flags. Trash is a label |
| Search | `GET /v1/search?q&cursor` | Searches one user's mail |
| Push | `WebSocket /v1/stream` | Sends `new_mail` and `label_changed` events to the client |

External servers use SMTP on the inbound gateway (port 25). Mail clients submit with SMTP (port 587) and read with IMAP (port 993) through a proxy that calls the same Mail API service.

### Ideal architecture

**Send flow (S0–S9)**

![Send flow diagram for the ideal distributed email service. The client uploads an attachment straight to the object store by pre-signed URL in step S0. The client posts a send request through the API Gateway to the Mail API service in steps S1 and S2. The Mail API service writes the Sent copy and an outbox row in one batch to the Mailbox DB in step S3. An outbox relay reads the outbox row in step S4 and publishes it to a Kafka outgoing topic in step S5. Outgoing SMTP workers consume it in step S6, sign it with DKIM, look up the MX record and send over SMTP to external mail servers in step S7, or publish to the Kafka incoming topic for a local recipient in step S8. After the last retry, the worker writes a bounce message into the sender inbox in step S9.](./diagrams/ideal-design-send.png)

**Receive flow (R1–R10)**

![Receive flow diagram for the ideal distributed email service. An external mail server connects over SMTP with TLS to the inbound SMTP gateway in step R1. The gateway checks SPF, DKIM and DMARC, publishes the raw message to the Kafka incoming topic with acks from all replicas, and only then replies 250 OK in step R2. Mail for a local recipient from the send flow joins the same topic in step S8. A spam and virus filter consumes the message in steps R3 and R4. Delivery workers put the body and attachments in the object store in step R5, write the mailbox rows in one batch in step R6, and publish a mail delivered event to the Kafka mailbox events topic in step R7. A search indexer consumes the event and updates the per-user search index in steps R8 and R8b. A notification service consumes the event and sends it to the WebSocket gateway, which pushes it to the client in steps R9 to R9c. After repeated failures, a poison message goes to a Kafka dead-letter topic in step R10, and an alert fires on its depth.](./diagrams/ideal-design-receive.png)

**Read flow (Q1–Q6)**

![Read flow diagram for the ideal distributed email service. The client requests an inbox page through the API Gateway and the Mail API service in steps Q1 and Q2. The service reads the first page and the unread counter from Redis in step Q3. On a miss, it reads one partition of the Mailbox DB in step Q4. When the user opens a message, the service issues a pre-signed URL in step Q5, and the client downloads the body and attachments straight from the object store in step Q5b. The service sends search queries to the per-user search index in step Q6.](./diagrams/ideal-design-read.png)

The blue edges are the send path (S0–S9). The green edges are the receive path (R1–R10). The orange edges are the read path (Q1–Q6). Each number matches a step in the walkthrough.

| Layer | Component | Store |
|---|---|---|
| Edge | API Gateway (auth, rate limit, IMAP proxy) · Inbound SMTP gateway · WebSocket gateway | None. Stateless, except the open connections |
| Send | Mail API service · Outbox relay · Outgoing SMTP workers | Outbox rows in the Mailbox DB · Kafka `outgoing` |
| Receive | Spam and virus filter · Delivery workers | Kafka `incoming` |
| Mailbox | Mailbox DB · Redis · Object store | Wide-column store · in-memory KV · object store (for example AWS S3) |
| Events | Search indexer · Notification service | Kafka `mailbox events` · per-user search index |

### Walkthrough — receive, read and send

**Receive (R1–R10)**

| Step | Where | What happens |
|:-:|---|---|
| R1 | External server → inbound SMTP gateway | The sender's server looks up our MX record and opens an SMTP session over TLS. It sends `MAIL FROM`, `RCPT TO` and the message. |
| R2 | Inbound SMTP gateway | It checks SPF, DKIM and DMARC and applies a per-sender rate limit. It then **publishes the raw message to Kafka `incoming` with acks from all replicas**. Only after the ack does it reply `250 OK`. If the publish fails, it replies with a temporary error (`451`), and the sender retries. |
| R3–R4 | Spam and virus filter | A worker scores the message with rules and a model, and scans the attachments. A spam message gets the `SPAM` label. A virus message is dropped and logged. |
| R5 | Delivery worker → object store | It stores the body and each attachment. The attachment key is its content hash, so the same file is stored once. |
| R6 | Delivery worker → Mailbox DB | For each local recipient, it writes the `messages` row, the `messages_by_label` row and the thread update in **one batch to one partition**. The row key comes from `(rfc_message_id, recipient)`, so a retry writes the same row. |
| R7 | Delivery worker → Kafka `mailbox events` | It publishes `mail.delivered`. The worker commits its Kafka offset only after R6 and R7 succeed. |
| R8, R8b | Search indexer | It consumes the event and indexes the subject, sender and body text into the user's search index. |
| R9–R9c | Notification service → WebSocket gateway → client | It looks up which gateway host holds the user's connection and pushes a `new_mail` event. A user who is offline sees the mail on the next open. |
| R10 | Delivery worker → Kafka dead-letter | A message that fails after N tries goes to the dead-letter topic. The worker commits the offset, so one poison message does not block the partition. An alert fires on the topic depth. |

**Read (Q1–Q6)**

| Step | Where | What happens |
|:-:|---|---|
| Q1–Q2 | Client → gateway → Mail API service | The client asks for `GET /v1/labels/INBOX/messages`. The gateway checks the token and forwards the call. |
| Q3 | Redis | The service reads the cached first page and the unread counter. |
| Q4 | Mailbox DB | On a miss, it reads one partition of `messages_by_label` for the current month, newest first, with a cursor. It reads the next month only if the page is not full. |
| Q5 | Object store | When the user opens a message, the service returns a **pre-signed URL**. The client downloads the body and attachments straight from the object store, so the API hosts never carry the bytes. |
| Q6 | Search index | The service sends the query to the user's search index and returns message ids and snippets. |

**Send (S0–S9)**

| Step | Where | What happens |
|:-:|---|---|
| S0 | Client → object store | For an attachment, the client asks for a pre-signed URL and uploads the file directly. The send call then carries only the `attachment_id`. |
| S1–S2 | Client → gateway → Mail API service | The client posts `POST /v1/messages/send` with an `Idempotency-Key`. The service validates the addresses and the size. |
| S3 | Mail API service → Mailbox DB | It writes the **Sent copy and the outbox row in one batch** to the sender's partition. It then replies `202`. |
| S4–S5 | Outbox relay → Kafka `outgoing` | The relay reads new outbox rows and publishes them. The outbox row means the Sent copy and the queued send commit together. |
| S6–S7 | Outgoing SMTP worker → external server | The worker signs the message with DKIM, looks up the MX record for each recipient domain and sends over SMTP with TLS. On a temporary failure, it retries with backoff for up to several days. |
| S8 | Outgoing SMTP worker → Kafka `incoming` | For a local recipient, it does not use SMTP. It publishes the message to `incoming`, and the receive path (R3 onward) runs. |
| S9 | Outgoing SMTP worker → Mailbox DB | After the final failure, it writes a delivery-status message (a bounce) into the sender's `INBOX`. |

**What if it fails at this step?**

| Failure point | Result |
|---|---|
| The gateway dies before R2 acks | The sender gets no `250`, so it retries. Nothing is lost, and nothing is stored. |
| The gateway dies after the ack, before `250` | The message is in Kafka. The sender retries, and the delivery step removes the duplicate by key. |
| A delivery worker dies after R5, before R6 | Kafka redelivers the message. The object store write repeats and has the same key. The mailbox write is idempotent. |
| A delivery worker dies after R6, before R7 | Kafka redelivers. The mailbox rows already exist, and the worker publishes the event again. Consumers handle a repeated event. |
| The Mailbox DB is slow or down | Kafka `incoming` holds the backlog. The gateway keeps accepting mail. Consumer lag grows, and the alert fires. |
| The search index is down | Search fails or lags. Receive and read are unaffected. The indexer catches up from Kafka. |
| The WebSocket gateway is down | Clients reconnect to another host and poll once. No mail is lost. |
| A recipient server is down | The outgoing worker retries with backoff. After the retry limit, it sends a bounce. |
| The spam filter is down | Mail waits in `incoming`. Do not skip the filter. Fail closed for a short time, then alert. |
| A data center is lost | Kafka, the Mailbox DB and the object store each keep replicas in another zone. Accepted mail survives. |

### Worked example — one email to a local and an external recipient

`alice@ours.example` sends one message to `bob@ours.example` and `carol@other.example`. It has a 5 MB attachment.

**Step A — upload (S0).** The client uploads the file. The object store key is the content hash `h9f2`. The `attachments` row is `{h9f2, refcount 1}`.

**Step B — send (S1–S3).** The client posts the send call with `Idempotency-Key: k1`. One batch writes to Alice's partition `(alice, 2026-12)`:

| Table | Row |
|---|---|
| `messages` | `message_id m1`, labels `{SENT}`, subject, snippet, `attachment_refs [h9f2]` |
| `messages_by_label` | label `SENT`, `m1`, snippet |
| `outbox` | `send_id s1`, status `PENDING` |

The service replies `202 {message_id: m1}`. Alice sees the message in `SENT` now.

**Step C — queue and split (S4–S8).** The relay publishes `s1` to `outgoing`. The outgoing worker sees two recipients:

| Recipient | Route |
|---|---|
| `bob@ours.example` (local) | Publish to `incoming` (S8). No SMTP |
| `carol@other.example` (external) | DKIM sign, MX lookup, SMTP over TLS (S7) |

**Step D — Bob's delivery (R3–R9).** The filter passes the message. The delivery worker sets the key `m_bob = hash(rfc_message_id, bob)`. One batch writes to Bob's partition `(bob, 2026-12)`:

| Table | Row |
|---|---|
| `messages` | `m_bob`, labels `{INBOX}`, flags unread, `attachment_refs [h9f2]` |
| `messages_by_label` | label `INBOX`, `m_bob`, snippet |

The worker adds one to `refcount` for `h9f2` (it becomes 2) and publishes `mail.delivered`. The indexer indexes the message. Bob's WebSocket gets `new_mail`. The inbox counter goes up by one.

**Step E — a retry.** The delivery worker crashes after the batch and before the Kafka commit. Kafka redelivers the message. The worker computes `m_bob` again and writes the same rows. Nothing doubles. The `refcount` update uses the `m_bob` key as its guard, so it also does not double.

**Step F — a bounce.** The `other.example` server is down. The outgoing worker retries at 1 minute, 5 minutes, 30 minutes and then every few hours. After 3 days, it writes a bounce message into Alice's `INBOX`.

**How the design keeps the promises**

| Danger | Guard |
|---|---|
| An accepted email is lost | The gateway replies `250` only after Kafka acks from all replicas |
| A retry creates a duplicate | The row key comes from `(rfc_message_id, recipient)`, so a repeated write is a no-op |
| The Sent copy exists but the send never queues | The Sent copy and the outbox row commit in one batch to one partition |
| An attachment fills the mailbox table | The mailbox row holds a reference. The bytes are in the object store, deduplicated by hash |
| A heavy mailbox fills one partition | The partition key includes the month |
| A slow database blocks the gateway | `incoming` is a log. The gateway needs only the log, not the database |

### Storage choices — which engine for which store

| Store | Category | Why this category, not another |
|---|---|---|
| Mailbox (`messages`, `messages_by_label`, `threads`, `outbox`) | **Wide-column NoSQL** (Cassandra style) | High-volume writes (~1M/s peak) with one partition key per user. Reads are "one partition, newest first". A relational database needs sharding by hand for 55 PB/year, and its secondary indexes do not fit this pattern |
| Bodies and attachments | **Object storage** (for example AWS S3) | Large, immutable blobs that need cheap, durable, tiered storage. A database is too costly for ~1 PB/day. Content-hash keys give deduplication |
| Inbox first page and unread counters | **In-memory KV** (Redis) | Hot reads, small values and a short TTL. A stale value is fine, because the mailbox DB is the truth |
| Search | **Search index** (Elasticsearch style) | Full-text, sender and date queries need an inverted index. `LIKE` on a mailbox does not scale. The index is a derived copy, rebuilt from the mailbox |
| `incoming`, `outgoing`, `mailbox events` | **Log-based broker** (Kafka) | A durable, replayable log gives the accept-then-store promise and absorbs the 800K/s peak. A consumer can replay after a bug |
| `user` (accounts) | **Relational** with replicas | ~200 GB of structured rows with unique constraints and key lookups. One primary is enough |
| Push routing (`user_id` → gateway host) | **In-memory KV** (Redis) with a short TTL | An ephemeral map, updated on connect and disconnect |

### Design trade-offs

- **Log before the database, not a direct write.** Kafka `incoming` takes the spike, and the gateway replies `250` after a replicated append. Cost: one more hop (tens of milliseconds) and a log to run. A direct write would couple the gateway to the database speed.
- **Wide-column store partitioned by `(user_id, month)`, not a relational database.** One read touches one partition, and the store scales out for writes. Cost: no joins and no cross-user queries. You design each query as a table.
- **A denormalized `messages_by_label` copy, not a label join.** "Inbox, newest first" is one partition read. Cost: each label change writes two rows, and the two rows must change together. Write them in one batch to one partition.
- **Attachments in an object store with a reference, not in the mailbox row.** The mailbox stays small and fast, and storage is cheap and tiered. Cost: a second call to open an attachment, and reference counts to keep correct.
- **Pre-signed URLs, not proxying bytes through the API.** The API hosts carry only metadata, and the object store serves the bytes. Cost: a URL that expires, and a client that must handle it.
- **Deduplicate attachments by content hash, not store each copy.** About half of the attachment bytes repeat (forwards and group mail). Cost: a hash step, a `refcount`, and a safe delete when the count reaches zero.
- **An outbox row in the mailbox batch, not a database write followed by a publish.** The Sent copy and the queued send commit together or not at all. Cost: a relay process and a short delay.
- **Idempotent delivery by a deterministic row key, not a distributed lock.** A retry writes the same row. Cost: the key must come only from stable inputs (`rfc_message_id` and the recipient).
- **Labels, not folders.** One message can have many labels, and "archive" is just removing `INBOX`. Cost: the list tables hold one copy for each label.
- **CP for the mailbox, AP for search and counters.** After "mark as read" succeeds, the next read shows it (quorum read and write on the partition). Search and counters can lag by seconds. Cost: slightly slower mailbox writes.
- **A separate WebSocket gateway tier, not push from the API hosts.** 100M long-lived connections need different scaling and deploys than short requests. Cost: a routing table and a reconnect path.
- **A per-user search index, not one global index.** A query touches one shard, and the user's data stays together. Cost: a very large mailbox makes a large shard. Split it by time.
- **Retries with backoff for days, then a bounce, not retry forever.** It follows the SMTP norm. Cost: a sender waits days to learn of a failure.

### Logging, Monitoring & Alerts

| Signal | Alert threshold | Why it matters |
|---|---|---|
| **`incoming` consumer lag** (messages and seconds) | Lag above ~1 minute, or still rising | Mail is accepted but not yet in a mailbox. The most important health signal |
| **Delivery latency**, p99 from `250 OK` to mailbox row | > ~5 s for local mail | Users see a late inbox |
| **Gateway publish failure rate** (the `451` rate) | Any sustained rise | The log is unhealthy. Senders will retry, and the queue at their side grows |
| **Mailbox DB write p99 and read p99** | Write > ~50 ms, or read > ~100 ms | Partition pressure. Check for a hot partition |
| **Hot partition size** (rows in the largest `(user, month)`) | Above ~1 GB | One user can slow a node |
| **Inbox cache hit ratio** | A drop of more than a few points | The mailbox DB takes the read load |
| **Outgoing queue depth and oldest message age** | Age above the first retry interval for many messages | Recipient servers are down, or our IP is blocked |
| **Bounce rate and deferral rate**, by recipient domain | A sharp rise for one domain | A remote outage, or a reputation problem |
| **Spam score distribution and false-positive reports** | A shift from the baseline | The filter model drifted. Good mail goes to spam |
| **Sender reputation signals** (complaint rate, blocklist hits) | Any blocklist hit | Outbound mail will be rejected |
| **SPF, DKIM and DMARC failure rate** on inbound | A rise | A config change, or an attack |
| **Search indexer lag** | > ~1 minute | New mail is not searchable |
| **Push connections** (count for each gateway host) and **push delivery latency** | Host near the connection limit, or p99 > ~2 s | The push tier needs more hosts |
| **Object store error rate and tier fill** | Any rise in errors | Bodies and attachments cannot open |
| **Attachment `refcount` drift** (a periodic audit) | Any mismatch | Storage leaks, or an early delete |
| **Invariant check:** accepted messages not found in the mailbox after N minutes | **Any** | A lost email. This must always be zero |
| **Replication lag** for the Mailbox DB and Kafka (under-replicated partitions) | Any under-replicated partition | Durability is reduced |

## Takeaways to drill

1. **Reply `250 OK` only after a replicated, durable write.** Accepting is a promise. Use a log in front of the database.
2. **Partition the mailbox by user and month.** One read touches one partition, and a heavy user cannot fill it.
3. **Design the table for the query.** "Inbox, newest first" needs `messages_by_label`, a denormalized copy written in the same batch.
4. **Keep bytes out of the mailbox.** Bodies and attachments go to an object store. The row keeps a reference. Attachments dominate the storage, so size them first.
5. **Make every step safe to retry.** Derive the row key from `(Message-ID, recipient)`, so a repeated write changes nothing.
6. **Use an outbox for send.** The Sent copy and the queued send commit together.
7. **Search and push are consumers of mailbox events.** They never sit on the write path, and their lag does not lose mail.
8. **Split CP and AP by path.** The user's own mailbox actions are consistent. Search and counters can lag.
9. **Handle the outside world.** SPF, DKIM, DMARC, retries with backoff, bounces and sender reputation are part of the design, not extras.
10. **Send bytes by pre-signed URL.** The API hosts carry only metadata.
11. **Size push separately.** 100M connections need about 1,000 hosts and their own tier.
12. **Name the invariant alert.** "Accepted but not in the mailbox" must always be zero.
13. **Do the arithmetic twice and say the unit.** `10^10 / 10^5 = 100K/s`, not 10K. Then size receive, peak, reads and bandwidth, and attach a decision to each.
14. **Pick one store engine and keep its vocabulary.** A wide-column mailbox has partition keys and quorums, not writer promotion. Feed search from events, not from a database log.
15. **Draw the failure path for every send.** Retry with backoff, a bounce after the last retry, and a dead-letter queue for poison messages.
16. **Raise the bottleneck when you draw the box.** A Kafka partition has one consumer in a group, so fix a hot key with a different key, not with more consumers.
17. **Depth over breadth.** Weave trade-offs into the architecture as you draw. Do not save them for a separate section at the end.

> → Consolidated feedback across all sessions lives in the [practice tracker](../README.md). Rehearse with the [Opening Ritual](../opening-ritual.md) + [Answer Framework](../answer-framework.md) before the next mock.
