---
title: "Kafka Part 1: What Kafka Is and How It Stores Data"
date: 2026-12-12T23:30:00Z
lastmod: 2026-12-12T23:30:00Z
draft: false
categories: ["kafka", "distributed-systems"]
tags: ["kafka", "event-streaming", "event-driven", "topics", "partitions", "retention", "replication"]
series: ["kafka"]
author: "xmoooz"
description: "Kafka fundamentals: what it is, why it is a distributed log and not a queue, retention and replay, record anatomy, topics, partitions, and replication."
url: 2026/12/12/kafka-part1
---

> Part 1 of 2 — the storage model. Part 2 covers the producer, the consumer, and delivery guarantees: [Kafka Part 2: Producing, Consuming, and Delivery Guarantees]({{< relref "Kafka-part2.md" >}}).

## 1. What Kafka is

Kafka is a **distributed event streaming platform**.

The simple idea:

- Applications **produce** events/messages
- Kafka **stores and distributes** them
- Other applications **consume** them

It works like a high-speed **central nervous system** between systems. Instead of services calling each other directly, they exchange events through Kafka.

**Problems it solves:**

- Too many direct service-to-service connections
- Slow integrations
- Lost messages
- Difficult scaling
- Real-time processing requirements

Kafka is not just a queue, not just a message broker, not just event storage. It is a **distributed, immutable event log**.

**One-sentence definition:** a distributed, append-only, persistent event log with stream-processing capabilities.

---

## 2. Core building blocks

| Block | What it is | Why it matters |
| :--- | :--- | :--- |
| **Broker** | A Kafka server instance. Stores messages, replicates data, serves producers and consumers | Storage, retention, and the unit of a cluster |
| **Cluster** | Multiple brokers working together | Capacity and fault tolerance |
| **Producer** | Application that sends messages to a broker | The write side |
| **Consumer** | Application that reads messages from a broker | The read side |
| **Topic** | A logical stream/category of messages, e.g. `orders`, `payments`, `logs`, `notifications` | Think of it as a database table for events |
| **Partition** | A topic is split into partitions | Scalability, parallelism, ordering within a partition |
| **Consumer group** | Multiple consumers cooperating on the same logical app | Kafka distributes partitions among them for load balancing |
| **Offset** | Position of a record inside a partition | Lets a consumer know where it is and where to continue |
| **Replication** | Kafka copies partitions between brokers | Fault tolerance and high availability |
| **Retention** | Kafka keeps messages by time and/or size | Consumers can replay old events — one of Kafka's biggest powers |

Producers and consumers both speak the **Kafka Wire Protocol** (also called the Kafka Binary Protocol). It is one protocol for both directions: sending data to and receiving data from the broker. 

---

## 3. Kafka vs Kafka Streams

| | Kafka | Kafka Streams |
| :--- | :--- | :--- |
| Use it for | Raw message publishing and consuming | Real-time stream processing and analytics |
| You get | Topics, partitions, offsets, full control over how data is consumed and processed | Transformations, aggregations, joins, windowing |
| What it is | The platform (brokers) | A client library built on top of Kafka |
| Analogy | **Postal service** delivering letters between senders and receivers | **Sorting and processing center** that reads letters, processes them, and produces new letters before delivery |

With Kafka Streams you can do stream-related work on records on the fly: transformations, aggregations, joins, windowing.

---

## 4. Queue vs distributed log

Kafka is not a message queue. Traditional queue thinking leads to designs like:

```text
producer → queue → consumer
```

- The message disappears after it is consumed
- One consumer owns the message

Kafka's architecture is fundamentally different. Kafka treats data as:

- **Immutable**
- **Ordered**
- **Append-only**
- **Replayable**

That changes everything.

For example: you cannot delete offset 50 alone. You can only truncate/delete everything before an offset using `DeleteRecords`, or let retention delete whole old segments. Deletion happens by segment, not by single record.

### 4.1 Comparison

| | Traditional queue | Kafka |
| :--- | :--- | :--- |
| Flow | produce, consume, delete | produce, persist, many consumers read independently, replay anytime |
| Message lifecycle | short-lived | long-lived |
| Main goal | task distribution | event history + streaming backbone |
| Typical use | email sending, background jobs, retry tasks | `OrderCreated`, `PaymentCompleted`, `UserRegistered` |
| Good tools | RabbitMQ, ActiveMQ | Kafka |

Kafka stores **facts/events**. They become part of system history.

### 4.2 Who tracks the position?

In Kafka:

- The **broker stores the data**
- The **consumer stores its reading position** (offset)

This is a huge architectural difference. Because of it:

- Consumers become independent
- Replay becomes possible
- Recovery becomes easier
- Debugging becomes easier

### 4.3 Think "data backbone", not "message queue"

In many large systems Kafka becomes the central nervous system, event backbone, integration layer, and real-time data bus. Everything connects through it:

- Microservices
- Analytics
- Monitoring
- AI pipelines
- CDC (change data capture)
- Stream processing

### 4.4 Mindset

- When you think **"queue"**, you design **task processing**.
- When you think **"distributed log"**, you design **event-driven systems**.

Kafka is closer to a **database log, commit log, event journal**. That is why Kafka scales differently from traditional MQ systems.

---

## 5. Retention

Retention answers two separate questions:

1. **WHEN to clean up?** → retention by age and size
2. **WHAT to do when cleaning up?** → `cleanup.policy`

### 5.1 When: retention by age and size

Kafka has **two levels** of retention config:

1. **Broker default:** set in the broker config, applies to ALL topics unless overridden.
2. **Topic override:** per-topic config, overrides the broker default.

| Level | Time setting | Size setting |
| :--- | :--- | :--- |
| Broker default | `log.retention.hours` (default 168 = 7 days) | `log.retention.bytes` |
| Topic override | `retention.ms` | `retention.bytes` |

- Size limits apply **per partition**, not per topic.
- `-1` means unlimited ("forever").
- Kafka is not a traditional database. Design your retention strategy deliberately.

### 5.2 What: `cleanup.policy`

`cleanup.policy` is a normal **per-topic** setting. It answers: **WHAT** to do when retention triggers.

| Value | What it does |
| :--- | :--- |
| `delete` | Default. Deletes old data by time / size. |
| `compact` | Keeps only the latest value per key. Does **not** delete by age. |
| `compact,delete` | Does both. Keeps the latest value per key, **and** deletes old data by time / size. |

In one line each:

```text
delete         = keep all versions for 7 days, then delete all
compact        = keep only the latest version forever
compact,delete = keep only the latest version for 7 days, then delete it too
```

How to select:

- Topic is events/history → `delete`
- Topic is latest state forever → `compact`
- Topic is latest state for a limited time → `compact,delete`

---

## 6. Replay

**Replay** = reading old events again from Kafka storage.

Kafka can do this because messages are persisted and retained for some time, and consumers track their own position using offsets.

Kafka does **NOT** delete a message after consumption. Messages stay inside partitions; consumers only move their offsets forward. So replay is simply: **move the consumer offset backward and read again.**

### 6.1 What makes replay possible

1. **Persistent log:** messages remain stored, not removed after reading.
2. **Offset tracking:** consumer position is external to the data. Kafka knows the data location and the consumer read position separately.
3. **Retention policy:** Kafka keeps data for a time and/or size (for example 7 days, 30 days, forever). **Replay only works while the data still exists.**

### 6.2 Replay enables

- Rebuilding caches
- Retraining AI systems
- Recomputing analytics
- Fixing bugs
- Recovering projections
- Event sourcing

Without replay, many modern architectures become difficult.

---

## 7. Minimum local setup

The very minimum `docker-compose` file for running Kafka:

```yaml
services:
  kafka:
    image: apache/kafka:3.8.0 # Kafka image with KRaft mode, no ZooKeeper needed
    container_name: kafka # Name of the container
    ports:
      - "9092:9092" # Expose Kafka to your laptop on localhost:9092
    environment:
      KAFKA_NODE_ID: 1 # Unique ID of this broker in the cluster
      KAFKA_PROCESS_ROLES: controller,broker # This node is both controller and broker
      KAFKA_LISTENERS: PLAINTEXT://:29092,CONTROLLER://:9093,PLAINTEXT_HOST://:9092 # Listeners inside container, for controller, and for host
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka:29092,PLAINTEXT_HOST://localhost:9092 # Address clients use to connect, inside Docker and from host
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT,PLAINTEXT_HOST:PLAINTEXT # No auth, plain text for all listeners
      KAFKA_CONTROLLER_QUORUM_VOTERS: 1@kafka:9093 # Controller quorum, only this node votes
      KAFKA_CONTROLLER_LISTENER_NAMES: CONTROLLER # Listener used for controller communication
      CLUSTER_ID: kafka-cluster-1 # Cluster ID, required for KRaft mode
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1 # Replication factor for __consumer_offsets, 1 because we have 1 broker
      KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR: 1 # Replication factor for transaction log, 1 because we have 1 broker
      KAFKA_TRANSACTION_STATE_LOG_MIN_ISR: 1 # Minimum in-sync replicas for transactions, 1 because we have 1 broker
      KAFKA_LOG_DIRS: /var/lib/kafka/data # Where Kafka stores data inside container
      KAFKA_AUTO_CREATE_TOPICS_ENABLE: "true" # Auto-create topic when producer/consumer uses a new topic name
    volumes:
      - kafka-data:/var/lib/kafka/data # Persist Kafka data, so topics survive restart

volumes:
  kafka-data: # Named volume for Kafka data
```

### 7.1 Decide these before you start

Some decisions are hard to change later:

| Decision | Why it is hard to change later |
| :--- | :--- |
| **Broker count** | Changing from 1 to 3 later is possible, but replication, ISR, and topics need rework |
| **Listeners** | Changing advertised listeners later breaks all producers/consumers |
| **Topic naming + key design** | Changing the key later breaks ordering and compaction |
| **Partitions per topic** | Increasing partitions breaks ordering for the same key across old/new partitions |
| **Replication factor** | Changing it for existing topics needs manual reassignment |
| **Serialization format** | Changing the format later breaks all consumers |

### 7.2 Broker count vs replication factor

- **Broker count** = how many Kafka servers you have. Example: 3 brokers.
- **Replication factor** = how many copies of each partition. Example: RF=3 means 3 copies.

You need at least as many brokers as the replication factor.

- 3 brokers + RF=3 → every partition has a copy on every broker.
- 3 brokers + RF=1 → every partition has only 1 copy; if that broker dies, data is lost.

---

## 8. Anatomy of a record and the wire protocol

After the basics, it is time to look at the message itself.

### 8.1 Record structure

```text
┌─────────────┐
│   Headers   │  optional key-value metadata (tracing, content-type)
├─────────────┤
│     Key     │  optional bytes, used to determine partition routing
├─────────────┤
│    Value    │  the actual payload (JSON, Avro, Protobuf)
├─────────────┤
│  Timestamp  │  when the record was created or appended
├─────────────┤
│   Offset    │  assigned by broker, position in the partition log
└─────────────┘
```

| Field | Who sets it | Purpose |
| :--- | :--- | :--- |
| Headers | Producer | Optional metadata; not used by Kafka itself |
| Key | Producer | Controls which partition the record goes to |
| Value | Producer | The actual message content |
| Timestamp | Producer or Broker | Time of creation (`CreateTime`) or ingestion (`LogAppendTime`) |
| Offset | Broker | Unique sequential ID within a partition |

- `CreateTime` = when the event happened (producer time)
- `LogAppendTime` = when Kafka got it (broker time)

```properties
log.message.timestamp.type=CreateTime
log.message.timestamp.type=LogAppendTime
```

### 8.2 Points to remember

- Key and value are just **raw bytes**. Kafka doesn't care about the format; that is up to you.
- The key is important: **same key → same partition → ordering guaranteed**.
- The offset is how consumers track what they have already read: "give me records from offset 42 onwards".
- Records can be grouped into **batches** when sent, for efficiency.
- The **producer owns** key/value/headers/timestamp; the **broker owns** the offset.

### 8.3 Value / payload format comparison

| Format | Size | Schema? | Easy to read? | Schema evolution? | Use when |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **String** | Big | No | Yes | No | Logs, quick tests |
| **JSON** | Big | No | Yes, human readable | Hard, breaks easily | Learning, simple apps |
| **Avro** | Small | Yes | No, binary | **Yes, best** | Kafka + Schema Registry, production |
| **Protobuf** | Small | Yes | No, binary | Yes, good | Microservices, gRPC + Kafka |
| **JSON Schema** | Big | Yes | Yes | Yes | You want JSON + validation |

In one line each:

- **String:** simplest, but no structure.
- **JSON:** easiest to debug, but big and no safety.
- **Avro:** Kafka standard, small, safe evolution with Schema Registry.
- **Protobuf:** like Avro, but better if you also use gRPC.
- **JSON Schema:** JSON + schema check, but still big.

Recommendation:

- **Now, for learning:** `JSON`
- **Later, for production:** `Avro` + Schema Registry

> JSON = easy to start, easy to break.
> Avro = harder to start, hard to break.

### 8.4 Two different "offsets"

- **Record offset:** set by the broker and saved on broker disk.
- **Consumer position:** tracked by the consumer and committed back to the broker in `__consumer_offsets`.

---

## 9. Topics

- A topic is a **logical abstraction**; real storage is in partitions.
- Configuration controls retention, size, compression.
- A naming convention helps maintainability.
- **Auto-create should be OFF** in production.
- Auto-created topics get the default `retention.ms=7 days` and `cleanup.policy=delete`.

### 9.1 Naming

No official standard, but a common pattern:

```text
<domain>.<entity>.<event>

orders.payment.created
user.profile.updated
```

---

## 10. Partitions

### 10.1 What is a partition?

A topic is split into partitions. Each partition is an **ordered, immutable log**:

```text
Topic: "orders"
├── Partition 0:  [offset 0] [offset 1] [offset 2] ...
├── Partition 1:  [offset 0] [offset 1] [offset 2] ...
└── Partition 2:  [offset 0] [offset 1] [offset 2] ...
```

- Records are **appended only**, never modified.
- Each partition is independent.
- A partition is always ordered internally. The key guarantees related records land in the same partition, so you can rely on their order.
- A partition never updates in the middle; it just appends bytes to the end.
- It is split into **segments** (default 1 GB each) so it doesn't become one huge file.
- Each partition has its own leader (see section 11).

### 10.2 Ordering

- Order is guaranteed **within a partition only**.
- Same key → same partition → ordered.
- Different partitions → no order guarantee.

### 10.3 How a key chooses a partition

After serialization, the partitioner decides which partition a record goes to. It has logic you can override, but by default it is based on the key.

So the same key goes to the same partition:

```java
kafkaTemplate.send("orders", "order-123", orderEvent1); // Created
kafkaTemplate.send("orders", "order-123", orderEvent2); // Paid
kafkaTemplate.send("orders", "order-123", orderEvent3); // Shipped
```

**Warning:** if you **increase the partition count**, the key → partition mapping changes. New events for an existing key may land in a different partition, which breaks ordering relative to already-sent events.

Part 2 covers the producer-side partitioning rules and custom partitioners.

### 10.4 The trade-off

- Everything in **one partition**: global order, but zero scalability.
- Everything spread **randomly** across partitions (no key): max scalability, but you lose order.

### 10.5 How many partitions?

- More partitions = more parallelism.
- But more partitions = more overhead.
- Common starting points: 3, 6, 12. Always think ahead; **it is hard to reduce later**.

The rule of thumb is not just `target throughput / throughput per partition`. Use:

```text
partitions = max( target / producer-throughput-per-partition,
                  target / consumer-throughput-per-partition )
```

Rules of thumb:

1. **Throughput:** `partitions = target_throughput / throughput_per_partition`
   > e.g. Want 100 MB/s, one partition does 10 MB/s → need 10 partitions. Limited by disk, network, consumer speed.
2. **Parallelism:** `partitions = max consumers in a group`
   - One partition → one consumer per group at a time. Order guarantees break otherwise.
   - 3 partitions = max 3 active consumers, the 4th sits idle.
   - **Take the higher of throughput and consumer scaling needs.**

> **Important:**
>
> - More partitions → higher parallelism, but more overhead (open file handles, rebalances).
> - Partitions can be **increased** later, but **not decreased** (it breaks the key mapping).
> - Start with 3, 6, or 12 if unsure.

### 10.6 Partition count is per topic

Partition count is **per topic**. Topics are completely independent. Decide partitions per topic based on that topic's traffic, not globally.

```text
Topic: orders        → 3 partitions   (3 brokers, low traffic)
Topic: payments      → 10 partitions  (high traffic)
Topic: email-events  → 1 partition    (strict global order needed)
```

- One partition has 1 leader + replicas, each replica on a different broker.
- One broker can hold many partitions from many topics.
- A topic's partitions are spread across brokers for load balancing.

### 10.7 Bad partition design causes

- Hotspots
- Imbalance
- Scaling problems

---

## 11. Replication, leader, and ISR

Each partition is replicated across brokers:

```text
Partition 0 → Leader (Broker 1) + Replica (Broker 2) + Replica (Broker 3)
```

- **Leader:** the active broker for that partition.
- **ISR (In-Sync Replicas):** replicas that are caught up with the leader.
- Only the **leader** handles reads/writes; followers replicate the leader's log and are just for failover.
- If the leader dies, Kafka elects a new leader **from the ISR**.
- `replication.factor=3` is standard for production.
- `replication.factor = N` → you can tolerate `N-1` failures if the ISR is healthy.
- Production: `replication.factor=3`, `min.insync.replicas=2`. Development: 1.

Replication is the main durability mechanism. It is **not** a scalability mechanism.

> "Only the leader serves reads" is the default.
