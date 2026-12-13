---
title: "Kafka Part 2: Producing, Consuming, and Delivery Guarantees"
date: 2026-12-12T23:30:00Z
lastmod: 2026-12-12T23:30:00Z
draft: false
categories: ["kafka", "distributed-systems"]
tags: ["kafka", "producers", "consumers", "consumer-groups", "delivery-semantics", "exactly-once", "dlq"]
series: ["kafka"]
author: "xmoooz"
description: "Kafka in practice: the producer path, acks and idempotency, consumer groups and rebalancing, offset commits, delivery semantics, retries and DLQ, and consumer lag."
url: 2026/12/12/kafka-part2
---

## 1. The producer path

After creating a record and sending it over the Kafka protocol to the broker, keep these concerns in mind: **serialization, partitioning, acks, batching and compression, retries and idempotency, ordering guarantees.**

```text
Record created
   → Serialized (key + value → bytes)
   → Partitioner decides target partition
   → Batched + optionally compressed
   → Sent via Produce API (TCP)
   → Broker acks based on your acks config
   → Offset assigned by broker
```

### 1.1 Serialization

Key and value are raw bytes, so you must serialize before sending:

```text
Object → Serializer → bytes → Kafka
```

Common serializers: `StringSerializer`, `JsonSerializer`, `AvroSerializer`. The format choice is covered in Part 1.

### 1.2 Partitioning

The producer decides the partition:

| Situation | Result |
| :--- | :--- |
| Key provided | Hash of key → always the same partition |
| No key | Spread across partitions (round-robin in older clients, sticky batching in newer ones) |
| Custom | You write your own partitioner |

**Key rule: same key = same partition = ordered delivery.** The partitioner does the hashing.

The warning from Part 1 applies here too: increasing the partition count changes the key → partition mapping.

### 1.3 Acks

Acks control how many brokers must confirm receipt:

| `acks` | Meaning | Risk |
| :--- | :--- | :--- |
| `0` | Fire and forget | Data loss possible |
| `1` | Leader confirms | Loss if the leader crashes before replicating |
| `all` / `-1` | All in-sync replicas confirm | Safest, slowest |

The default is `acks=all` since Kafka 3.0 clients (it was `1` before), with idempotence enabled by default.

`acks=all` is only as strong as `min.insync.replicas`. A common production setup is replication factor 3 + `min.insync.replicas=2`.

- `acks=all` does **not** mean "all 3 replicas"; it means "all in-sync replicas".
- `min.insync.replicas` decides how many in-sync replicas are enough.

`min.insync.replicas` has two levels:

| Level | Config |
| :--- | :--- |
| Broker default | `min.insync.replicas=1` (Kafka default) |
| Topic override | `min.insync.replicas=2` for this topic only |

Who sets what:

| Config | Where is it set? | Who sets it? | Scope |
| :--- | :--- | :--- | :--- |
| **Broker count** | Infrastructure / Docker Compose | DevOps | Whole cluster |
| **Replication factor** | When you create the topic | Topic creator | Per topic |
| **`acks`** | In producer code / config | Producer app | Per producer, per send |
| **`min.insync.replicas`** | Broker default **+** per-topic override | Admin / Topic creator | Per topic |

Example:

```text
Cluster:          3 brokers
Topic: orders
  partitions:     3
  replication-factor: 3
  min.insync.replicas: 2  <- per topic
Producer:
  acks=all  <- per producer
```

Meaning:

- Each partition has 3 copies, on 3 brokers.
- The producer waits for in-sync replicas.
- The broker accepts a write only if at least 2 replicas are in sync.

### 1.4 Batching and compression

The producer does not send one record at a time; it batches them:

- `batch.size`: max bytes per batch
- `linger.ms`: how long to wait to fill the batch before sending

Batching is on by default but "lazy":

```properties
linger.ms   = 0      # don't wait, send immediately
batch.size  = 16KB   # max batch size
```

Because `linger.ms=0`, the producer sends almost immediately, so in practice batches are very small (often just 1 record).

To actually get batching benefits:

```properties
linger.ms=5          # wait 5ms to collect more records
batch.size=65536     # increase batch size to 64KB
compression.type=zstd
```

Compression is **off by default** (`compression.type=none`). You have to set it explicitly.

```text
High throughput needed   →  lz4
Best compression ratio   →  gzip
Best all-around modern   →  zstd   (recommended today)
Already using Kafka old  →  snappy (safe, widely supported)
```

Key things to know:

- Compression happens at the **batch level** on the producer.
- The broker stores it compressed, which saves disk.
- The consumer decompresses automatically.
- No code change is needed, just config: `compression.type=zstd`.
- More records per batch = better compression ratio.
- So a higher `linger.ms` = bigger batches = better compression.

### 1.5 Retries, idempotency, and ordering

- The network can fail, so the producer retries automatically.
- Retries can cause **duplicate records**.
- Solution: enable the **idempotent producer** (`enable.idempotence=true`).
- The broker detects and deduplicates retried records.

Ordering guarantee:

- Within a partition: order is guaranteed.
- Across partitions: no order guarantee.
- If order matters, use the same key, or use a single partition.

### 1.6 Producer config reference

| Config | Default | One-line comment |
| :--- | :--- | :--- |
| `acks` | `all` in Kafka 3.0+ clients (`1` before) | How much confirmation the producer waits for: `0` = no wait, `1` = leader only, `all` = all in-sync replicas |
| `retries` | `2147483647` (max int, basically infinite) | How many times to retry a failed send before giving up |
| `retry.backoff.ms` | `100` | Wait time between retries, in ms |
| `delivery.timeout.ms` | `120000` (2 min) | Max total time for send + retries; after that the send fails |
| `enable.idempotence` | `true` when `acks=all`, else `false` | Prevents duplicates on the broker side on retry, using sequence numbers |
| `max.in.flight.requests.per.connection` | `5` | Max unacked requests at once; must be `<= 5` to keep idempotence + ordering |
| `request.timeout.ms` | `30000` (30 sec) | Max time to wait for a broker response for one request |

### 1.7 Producer code

```java
// Async, with callback
kafkaTemplate.send("orders", key, value)
  .whenComplete((result, ex) -> {
    if (ex != null) {
      // log, save to DB, send to fallback, alert
    }
  });

// Sync, wait for result
try {
  kafkaTemplate.send(...).get();
} catch (Exception e) {
  // handle failure yourself
}
```

If Kafka is down, another option is the **Outbox pattern**: save the event to a DB outbox table and retry later with a scheduler. Used for critical events like payments.

---

## 2. Consumers and consumer groups

### 2.1 How a consumer reads (and tracks position)

A consumer application reads messages from the broker.

- A consumer reads from **partitions**, not from the topic directly.
- It tracks its reading position using offsets.
- The broker stores the committed reading position in the internal `__consumer_offsets` topic; the consumer client tracks its current position locally and commits it to the broker. Think of it as "where the team saves its progress".
- One group can subscribe to many topics.
- Offsets are tracked per **topic + partition + group**, not per group only (key = group + topic + partition, value = last committed offset).
- The committed offset is the **next** offset to read (`N+1`), not the one just processed.

```text
Topic: __consumer_offsets  (50 partitions, compacted)
Key:   group.id + topic + partition
Value: committed offset + metadata

Example:
Key = [order-service, orders, 0]  → Value = 1057 (next offset)
Key = [order-service, orders, 1]  → Value = 892
```
- Reading does **not** change the offset. It changes only when you commit/ack.
- The consumer tells the broker what to send.

A consumer keeps its own position in memory: "I last committed 10, now I want 11+". It puts `fetch_offset = 11` in every Fetch request.

If a consumer crashes before committing:

1. Its memory is lost.
2. On restart it asks the coordinator again and gets 10.
3. It asks for 11 again and gets duplicates.

The broker does not track "sent but not acked"; it only knows the last committed offset. The consumer is responsible for asking from the right offset and committing when done.

That is why manual commit after processing matters:

- Commit too early → you can lose data.
- Commit too late or never → you get duplicates.

Commit frequency: if you read 1000 records per second, you do not write 1000 times to `__consumer_offsets`. You write **once per batch**.

### 2.2 The consumer is a TCP long-poll

Long-poll = "ask once, wait for the answer."

Normal poll (short poll):

```text
Consumer: "Any new messages?"
Broker:   "No."
Consumer: "Any new messages?"
Broker:   "No."
Consumer: "Any new messages?" // keeps asking, wastes CPU/network
```

Long-poll:

```text
Consumer: "Any new messages? I will wait up to 500ms"
Broker:   ... waits ...
Broker:   "Yes, here are 10 messages" // or after 500ms: "Still nothing"
```

One request; the broker holds it until data arrives or the timeout expires.

In Kafka, the consumer sends one `Fetch` request over TCP:

- If data is ready → the broker replies immediately.
- If there is no data → the broker holds the request up to `fetch.max.wait.ms`, waiting for data.
- After the timeout → the broker replies with empty data or whatever it has.

> Short poll = ask again and again.
> Long poll = ask once, the server waits and replies when ready.
> The Kafka consumer is long-polling, which is why it is efficient.

### 2.3 Consumer config reference

| Config | Default | One-line comment |
| :--- | :--- | :--- |
| `enable.auto.commit` | `true` | Auto-commit the offset every `auto.commit.interval.ms` |
| `auto.commit.interval.ms` | `5000` (5 sec) | How often to auto-commit, only if `enable.auto.commit=true` |
| `fetch.min.bytes` | `1` | Minimum data the broker must return before replying; small = low latency |
| `fetch.max.wait.ms` | `500` | Max time the broker waits to collect `fetch.min.bytes` before replying |
| `max.poll.records` | `500` | Max records returned in one `poll()` |
| `max.poll.interval.ms` | `300000` (5 min) | Max time between polls; if exceeded, the consumer is kicked out |
| `session.timeout.ms` | `45000` (45 sec) | If no heartbeat in this time, the consumer is considered dead |
| `heartbeat.interval.ms` | `3000` (3 sec) | How often the consumer sends a heartbeat |
| `isolation.level` | `read_uncommitted` | `read_committed` hides aborted transactions, for exactly-once |

In one sentence each:

- `fetch.min.bytes=1` + `fetch.max.wait.ms=500` = "Broker, return immediately even with 1 byte, but don't wait more than 500ms."
- `max.poll.interval.ms=300000` = "If my processing takes more than 5 min, I'm considered dead."
- `max.poll.records=500` = "Give me at most 500 records per poll."

If you want **higher throughput**, increase `fetch.min.bytes`, `fetch.max.wait.ms`, and `max.poll.records`.
If you want **lower latency**, keep them low.

### 2.4 Consumer groups

A consumer group is one **logical app** made of many instances working together. Kafka distributes partitions among them.

Example: topic `orders`, 6 partitions, 3 instances in the same group `order-service`:

- Instance 1 → Partitions 0, 1
- Instance 2 → Partitions 2, 3
- Instance 3 → Partitions 4, 5

Benefits:

1. **Load balancing** — partitions split automatically between instances.
2. **Fault tolerance** — if Instance 2 dies, its partitions move to Instances 1 and 3 automatically.
3. **Offset management** — Kafka saves offsets per group in `__consumer_offsets`, so after a restart it continues where it left off.
4. **Independent consumption** — different groups read the same topic independently, e.g. `order-service` and `analytics-service` both get all messages.

Without a group, you would have to do all of this manually.

How many consumers can be active?

- Max active consumers in a group = number of partitions.
- 3 partitions, 5 consumers in the group → 3 consume, 2 stay idle.
- 6 partitions, 3 consumers → each gets 2 partitions.

> If you want more parallelism, add partitions first, then add consumers.

### 2.5 Rebalancing

When a consumer joins or leaves the group, Kafka reassigns partitions. This is called **rebalance**.

- Consumer joins → rebalance, partitions are redistributed.
- Consumer dies / is slow → rebalance, its partitions move to others.
- During a rebalance, consumption pauses briefly.

Two rebalance protocols:

- **Eager (old default):** all consumers give up all partitions, then get a new assignment. More pause.
- **Cooperative:** only the moving partitions are revoked; the others keep consuming. Less pause.

Config: `partition.assignment.strategy`, e.g. `Range`, `RoundRobin`, `Sticky`, `CooperativeSticky`.

### 2.6 Heartbeats and session timeout

A consumer must prove it is alive, otherwise the group coordinator removes it.

- `heartbeat.interval.ms` — default 3000 (3 sec). How often the consumer sends a heartbeat.
- `session.timeout.ms` — default 45000 (45 sec). If no heartbeat in this time, the consumer is considered dead and a rebalance starts.
- `max.poll.interval.ms` — default 300000 (5 min). If the consumer does not call `poll()` in this time, it is considered dead even if its heartbeat is alive. This happens when processing is too slow.

Rule: `session.timeout.ms` > `heartbeat.interval.ms`, and `max.poll.interval.ms` > processing time.

### 2.7 Committing offsets

A consumer commits an offset to say "I have processed up to here."

**Auto-commit** (`enable.auto.commit=true`, default interval 5000 ms) commits whatever offset you are at every 5 seconds, in the background — not per record.

**Manual commit** (`enable.auto.commit=false` + manual ack, for explicit control) commits only when you call `ack.acknowledge()`.

Auto-commit actually happens inside `poll()` and only commits offsets of records returned by *previous* polls. So with single-threaded, synchronous processing it is still **at-least-once**. Loss happens when you hand work to another thread or fail after an async step.

**Spring Kafka sets `enable.auto.commit=false` by default** and uses `AckMode.BATCH`. The 5-second auto-commit is the plain Java client default.

Ack modes in Spring Kafka:

| Ack mode | Behavior |
| :--- | :--- |
| `MANUAL` | You call `ack.acknowledge()`, but the commit happens on the next poll |
| `MANUAL_IMMEDIATE` | You call `ack.acknowledge()`, and the commit happens instantly (**use this** for explicit control) |
| `BATCH` | Commits after the whole batch is processed (Spring default) |
| `RECORD` | Commits after each record automatically; you don't need the `Acknowledgment` parameter |

> Auto-commit = easy, but at-least-once is not guaranteed cleanly.
> Manual commit = more code, but you decide when it is safe.

### 2.8 Static membership

By default, if a consumer restarts, it gets a new member ID and triggers a rebalance.

With `group.instance.id` (static membership):

- The consumer keeps the same ID after a restart.
- Kafka knows it is the same instance, keeps its partitions, and avoids a rebalance.
- Good for rolling restarts.

```properties
group.instance.id=order-service-1
```

### 2.9 Can you use a consumer without a consumer group?

**Yes, but you lose all the benefits above.**

### 2.10 Summary

- **Consumer** = reads via long-poll, tracks offset, commits offset.
- **Consumer group** = team of consumers, partitions split, auto-rebalance, fault tolerance.
- **Different groups** = each group gets all messages independently.
- **Same group** = messages split between instances; each message goes to only one instance in the group.

---

## 3. Where scalability comes from

It is not magic. It is just **load distribution**.

### 3.1 Producer side: one app already scales

`KafkaTemplate` is thread-safe and async:

```java
kafkaTemplate.send("orders", "order-1", ...); // → P0 → Broker-1
kafkaTemplate.send("orders", "order-2", ...); // → P1 → Broker-2
kafkaTemplate.send("orders", "order-3", ...); // → P2 → Broker-3
```

It does not wait. It batches and sends to Broker-1, Broker-2, and Broker-3 at the same time on different network connections. So even with 1 app, you already use 3 disks / 3 brokers. You get **3x write throughput** vs 1 partition.

### 3.2 Consumer side: one app can scale, but needs help

By default, Spring does this:

```java
@KafkaListener(topics = "orders", groupId = "order-service") // concurrency = 1 by default
public void listen(Order order) {}
```

This creates **1 consumer** inside your app. That 1 consumer is assigned P0, P1, P2 and reads them one by one, not in parallel. You lose read scalability.

To fix it with still 1 app instance:

```java
@KafkaListener(topics = "orders", groupId = "order-service", concurrency = "3")
public void listen(Order order) {}
```

Now Spring starts 3 consumers inside your 1 app (3 threads):

- Thread-1 (Consumer-1) reads P0 from Broker-1
- Thread-2 (Consumer-2) reads P1 from Broker-2
- Thread-3 (Consumer-3) reads P2 from Broker-3

All inside the same JVM. You get 3x read scalability with 1 app instance.

### 3.3 What's the difference from 3 app instances?

| 1 app with `concurrency=3` | 3 apps with `concurrency=1` each |
| :--- | :--- |
| 3 threads, same CPU, same memory | 3 JVMs, 3x CPU, 3x memory |
| If the app crashes, all 3 consumers die | If 1 app crashes, the other 2 keep working |
| Good for dev / small scale | Good for production / fault tolerance |

In production you do both: for example, 3 app instances, each with `concurrency=2` = 6 consumers total. Then you need **at least 6 partitions** to use them all.

### 3.4 Simple rules

- **Producer:** 1 app already scales across partitions/brokers automatically.
- **Consumer:** 1 app scales ONLY if you set `concurrency = N`. Otherwise you need N app instances.
- Best practice: **total consumers == number of partitions** for that topic. Consumers beyond the partition count sit idle.

### 3.5 What is distributed

- **Disk I/O:** 3 disks writing instead of 1.
- **Network:** 3 network cards receiving instead of 1.
- **CPU:** 3 brokers compressing/validating instead of 1.

**Partition = unit of parallelism.**

**Replicas are only for fault tolerance, not scalability.**

---

## 4. Delivery semantics

Delivery semantics answers: **"If something crashes, will my message be lost, duplicated, or delivered exactly once?"**

There are 3 guarantees. They are **not** set by one config. They are the result of **producer configs + consumer configs + your code** together.

### 4.1 At-most-once

You can lose data, but never duplicate.

```text
read -> COMMIT FIRST -> then process
```

What happens if it crashes:

```text
1. Consumer reads offset 1056
2. Consumer commits 1056 to __consumer_offsets
3. Consumer crashes BEFORE processing 1056
4. Restart -> starts from 1057
5. Offset 1056 is LOST forever
```

**Producer side:**

- `acks=0` — fire and forget, do not wait for the broker. Fast, can lose data.
- `retries=0` — do not retry if the send fails.
- `enable.idempotence=false` — default when `acks=0`; no duplicate protection needed because you accept loss.

**Consumer side:**

- Commit **before** processing.
- `enable.auto.commit=true` is the easy way, but it can commit even before you processed. That is at-most-once behavior.
- Or manual commit before `process()`.

**Use when:** metrics, logs, click tracking, where losing 1 is OK.

### 4.2 At-least-once (default)

You never lose data, but you can get duplicates.

```text
read -> PROCESS FIRST -> then commit
```

This is `MANUAL_IMMEDIATE` in Spring Kafka. Now you MUST make `process()` **idempotent**: processing the same offset 1056 twice should give the same result.

What happens if it crashes:

```text
1. Consumer reads offset 1056
2. Consumer processes 1056, e.g. saves to DB
3. Consumer crashes BEFORE commit
4. __consumer_offsets still says 1055
5. Restart -> reads 1056 AGAIN
6. If process() is not idempotent -> duplicate DB row / duplicate charge
7. If process() is idempotent -> same result, safe
```

**Producer side:**

- `acks=all` — wait for all in-sync replicas.
- `retries > 0` — retry if the send fails, e.g. `retries=3` or the default `Integer.MAX_VALUE` in modern Kafka.
- `enable.idempotence=true` — default when `acks=all` in modern Kafka. The producer will not duplicate on retry because each batch gets a sequence number. This prevents **producer-side** duplicates, but not **consumer-side** duplicates from reprocessing after a crash.

**Consumer side:**

- Process **first**, then commit.
- `enable.auto.commit=false` + manual commit after processing.
- In Spring: `AckMode.MANUAL_IMMEDIATE` — commit right after `process()` finishes.

**Idempotency examples:**

- DB upsert by key: `INSERT ... ON CONFLICT (order_id) DO NOTHING` — safe to run twice.
- Dedup table: store `processed_offset` / `message_id`, skip if already seen.
- `order_id` as key + unique constraint — the second insert fails safely.

**Use when:** orders, payments, emails, anything where loss is worse than duplication, and you can make processing idempotent.

**Default is: at least once.**

### 4.3 Exactly-once

The holy grail, but hard. Uses `transactional.id` and `isolation.level=read_committed`.

**Important:** exactly-once holds for **read-process-write inside Kafka**. External side effects (DB writes, emails, HTTP calls) still need idempotency.

What it means:

- The producer's write to the output topic + the consumer offset commit happen in **one atomic transaction**.
- Either both happen, or neither happens.
- A consumer with `read_committed` only sees committed transactions, never aborted ones.

What happens if it crashes:

```text
1. Consumer reads offset 1056 from input-topic
2. Consumer processes, produces result to output-topic
3. Consumer tries to commit transaction: output + offset 1056
4. Crash BEFORE commit -> transaction aborted, output is invisible, offset not committed
5. Restart -> reads 1056 again, reprocesses, retries transaction
6. No duplicate output, no lost input - inside Kafka
```

**Producer side:**

- `acks=all` — required for transactions.
- `enable.idempotence=true` — required; enabled automatically when transactional.
- `transactional.id` — unique ID per producer instance, e.g. `order-service-1`. Kafka uses it to fence old zombie producers after a restart.
- `transactional.id` + `initTransactions()` + `beginTransaction()` + `commitTransaction()` — in Spring Kafka, `KafkaTemplate.executeInTransaction()` does this for you.

**Consumer side:**

- `isolation.level=read_committed` — the default is `read_uncommitted`, which sees even aborted transactions. Set `read_committed` to hide aborted ones.
- Transactional offset commit — the consumer offset is committed as part of the producer transaction, not separately to `__consumer_offsets`.

**Limitations — read this carefully:**

- Exactly-once is **only inside Kafka**: consume from Kafka → produce to Kafka.
- If you also write to Postgres / send email / call HTTP inside the transaction, Kafka cannot roll that back.
- For DB + Kafka together, you need the Outbox pattern or an idempotent consumer + idempotent producer, not pure Kafka transactions.

**Use when:** stream processing, Kafka Streams, read-process-write pipelines where duplicate output would corrupt downstream topics.

### 4.4 Summary

| Guarantee | Producer configs | Consumer configs | Your code |
| :--- | :--- | :--- | :--- |
| At most once | `acks=0`, `retries=0` | Commit before process, `enable.auto.commit=true` | Accept loss |
| At least once | `acks=all`, `retries>0`, `enable.idempotence=true` | Process then commit, `AckMode.MANUAL_IMMEDIATE` | Make `process()` idempotent |
| Exactly once | `acks=all`, `enable.idempotence=true`, `transactional.id` set | `isolation.level=read_committed`, transactional offset commit | No external side effects in the transaction, or make them idempotent too |

One sentence to remember:

- **At-most-once** = commit first, may lose.
- **At-least-once** = process first, may duplicate, make it idempotent.
- **Exactly-once** = Kafka transaction, only inside Kafka; external systems still need idempotency.

### 4.5 Why duplicates happen

1. **Producer retries:** no ack → retry → the broker may store the record twice.
2. **Consumer retries:** processes but fails before committing the offset → reprocesses on restart.
3. **Broker issues:** leader failover / replication glitches → re-sends.

Kafka's default is **at-least-once**, so duplicates can happen. Make consumers idempotent.

---

## 5. Retries, DLQ, and error handling

In production, retries and DLQ are used together: retry first, send to DLQ after retries fail.

### 5.1 What to do when processing fails

| Pattern | How it works | Good for |
| :--- | :--- | :--- |
| **Blocking retry** | Fail → wait (backoff) → retry the same record → give up | Temporary errors: DB down for 2 sec, network glitch. Simple, but blocks the partition. Good when order matters |
| **Non-blocking retry** | Fail → `orders-retry-0` (delay 1s) → `orders-retry-1` (delay 5s) → DLQ; the consumer moves on | Poison messages, when one record must not block everyone |
| **Seek / pause** | On error, `seek()` back to the same offset and `pause()` the partition | You want full manual control over re-reading |
| **Skip / log and continue** | Fail → log → commit → next record | Non-critical data, a bad log line. The message is lost |
| **DLQ** | Fail after retries → send to a DLQ topic | Inspect later, fix the bug, replay manually |

DLQ = Dead Letter Queue, a separate topic for messages that keep failing.

Example:

- Main topic: `orders`
- DLQ topic: `orders-dlq`, or `orders.DLT` in Spring

After 3 retries, the message goes to the DLQ and the main consumer moves on to the next message.

> Retry = "try again, maybe it was temporary."
> DLQ = "give up for now, don't block others, save it for later."

### 5.2 Spring Kafka error handling

| Concept | Default / Spring | One-line comment |
| :--- | :--- | :--- |
| `DefaultErrorHandler` | Spring default | Handles exceptions after the listener fails; decides retry / recover |
| Blocking retry | `DefaultErrorHandler` with `FixedBackOff` / `ExponentialBackOff` | Retry the same record in place, blocking the partition until success or until it gives up |
| Non-blocking retry | `@RetryableTopic` | Fail → move to a retry topic; the consumer moves on, no blocking |
| DLQ / DLT | `@RetryableTopic` + `@DltHandler` | After retries are exhausted, the message goes to a DLQ topic, e.g. `orders.DLT` |
| Skip / log | Custom recoverer | Fail → log error → commit offset → move on; the message is lost |

### 5.3 Which to use when?

| Situation | Use |
| :--- | :--- |
| Producer, temporary error | Built-in `retries` + `idempotence` |
| Producer, Kafka down | Outbox + scheduler |
| Consumer, temporary error + order matters | Blocking retry |
| Consumer, temporary error + don't block | Retry topics |
| Consumer, bad data, retry won't help | Skip or straight to DLQ |

One sentence to remember:

- **Producer:** `acks=all` + `retries` + `idempotence` = safe send.
- **Consumer:** process first, then commit. Retry first, DLQ after retries fail.

---

## 6. Consumer lag monitoring

**Lag** = how far behind is the consumer?

```text
Lag = Latest offset in partition - Committed offset of group
```

Example:

- Partition has up to offset `1000`.
- Group committed up to `900`.
- Lag = `100`.

Meaning: 100 messages are waiting and not yet processed.

- Lag `0` = caught up, healthy.
- Lag growing = the consumer is slower than the producer, or the consumer is stuck / dead.
- Lag huge + not decreasing = the consumer crashed, processing is too slow, or you need more partitions / consumers.

How to monitor:

- `kafka-consumer-groups.sh --describe` → shows `LAG` per partition.
- In prod: Prometheus + Grafana, alert if lag > X for Y minutes.
- In Spring: `KafkaAdmin` / Micrometer metrics expose lag.

> Lag is the #1 health metric for a consumer. If lag grows, you have a problem, even if no error is logged.
