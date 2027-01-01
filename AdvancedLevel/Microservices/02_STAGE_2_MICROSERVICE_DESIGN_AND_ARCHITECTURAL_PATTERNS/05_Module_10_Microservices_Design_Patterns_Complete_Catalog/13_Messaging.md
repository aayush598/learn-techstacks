# Messaging (Message Queue / Broker) — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Asynchronous message exchange through a broker that buffers, routes, and retries messages between producers and consumers.

## Plain-English explanation (read this first)
A message broker is a post office for services. A producer drops a message into a queue or topic; the broker stores it safely until a consumer collects it. If the consumer is slow or offline, messages accumulate instead of crashing the producer. You must choose delivery semantics and make consumers idempotent, because most real systems are at-least-once.

## How it works — step by step
1. Choose queue (one consumer group processes each message) vs topic (many subscribers).
2. Set a partitioning key so related messages stay in order (e.g. order_id).
3. Producer publishes with acks=all and an idempotent producer where supported.
4. Consumer processes, then commits the offset only after durable side effects succeed.
5. Route poison messages to a dead-letter queue and alert on consumer lag.

## Picture
```plaintext
Producer --send--> [Exchange/Topic] --> [Queue per consumer group] --pull--> Consumer
                            |                    |                       |
                            |                    +-- retry queue --------+-> DLQ
                     durable storage + ack/nack + visibility timeout
```
```mermaid
flowchart LR
  P[Producer] -->|publish| E[Exchange / Topic]
  E --> Q1[Queue: Group A]
  E --> Q2[Queue: Group B]
  Q1 --> C1[Consumer A]
  Q2 --> C2[Consumer B]
  Q1 -->|max retries| DLQ[Dead Letter Queue]
  DLQ -->|inspect/replay| OPS[Operator Tooling]
```

## Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Broker | The server that stores and forwards messages. |
| Queue | A buffer where competing workers share the work. |
| Topic | A named stream that multiple consumer groups can read. |
| Partition | An ordered sub-log within a topic. |
| Offset | A consumer's position in a partition. |
| Consumer group | Workers that split partitions among themselves. |
| Acknowledgment | Confirmation that a message was processed. |
| Dead-letter queue | Where messages that keep failing go for inspection. |
| At-most-once | May drop messages, never redelivers. |
| At-least-once | Redelivers until acknowledged, so duplicates happen. |
| Consumer lag | How far behind the consumer is from the latest message. |
| Backpressure | Slowing the producer when the consumer/broker is full. |

## Quick comparison

| Pattern | Work Queue | Pub/Sub Topic Log | Principal call |
|---|---|---|---|
| Delivery | One message → one worker | One message → every subscription | Work sharing vs event fan-out |
| Ordering | Per-queue FIFO only if single consumer | Per-partition key order | Key by entity for order |
| Replay | Limited (messages consumed/removed) | Full log replay by offset | Log wins for rebuilding projections |
| Backpressure | Queue depth grows; throttle producer | Lag per consumer group | Bound depth by latency budget |

## Rules you must not break
- Messages are acked only after all side effects are durably committed (or committed atomically with ack).
- Consumers are idempotent; redelivery is normal, not an error condition.
- Every queue has a bounded depth policy, a retry limit, and a monitored DLQ.

## Numbers and limits to remember
- Queue depth sizing: at 5,000 msg/s with a 30s max tolerable wait, bound depth around 150,000 messages; deeper queues violate the latency SLO even if nothing is lost.
- Visibility timeout should exceed 3-5x p99 consumer processing time to reduce speculative duplicate processing while keeping recovery fast.
- Retry policy example: 3-5 retries with exponential backoff + jitter (e.g. 1s, 5s, 30s, 2m), then DLQ with alert on any new DLQ entry for business-critical messages.

## What breaks in production (and the fix)
- **Poison message:** One malformed message crashes consumers in a loop or blocks a FIFO queue. *Fix:* Validate schema at ingress, bound retries, route to DLQ with diagnostic context, and replay after fixing.
- **Unbounded queue growth:** Consumers are slower than producers for hours; memory/disk fills or messages expire, turning a slowdown into data loss. *Fix:* Autoscale consumers on queue depth/lag, enforce depth-based producer throttling, and set message TTL with expiry alerts.
- **Ack before commit:** Consumer acks on receipt then crashes before writing the DB; the message is lost forever. *Fix:* Commit state first (or outbox-style atomic commit), then ack; make handling idempotent for the inevitable redelivery.

## What to measure
- queue_depth and queue_age_oldest_message (the real latency/risk SLI).
- message_rate in/out, redelivery_count, dlq_count, and expired_message_total.
- consumer_processing_p99 and consumer_instance_count vs lag.
- end_to_end_message_age_p99 from enqueue timestamp to side-effect completion.

## Security and privacy in plain words
- Broker topics/queues require per-service ACLs (produce/consume only on authorized destinations) and TLS/mTLS in transit; encryption at rest for message payloads.
- Avoid putting secrets or unredacted PII in message bodies; use references where possible and apply field-level redaction for dead-letter inspection.

## Real-world examples
1. RabbitMQ exchanges/queues are widely used for work distribution and complex routing; Apache Kafka and AWS SQS/SNS are common for high-throughput logs and managed queues respectively.
2. Order-fulfillment systems typically use a queue for 'process payment' work sharing and a topic for 'OrderPlaced' fan-out to inventory, notifications, analytics, and fraud.

## Fast interview answers

### Q1. When do you choose a message queue over a log/event stream?

**Answer:** Choose a work queue (SQS/RabbitMQ) when you need competing consumers to share a unit of work and messages can be removed after processing, with simple per-message retries/DLQ. Choose a partitioned log (Kafka) when you need fan-out to many independent consumer groups, high throughput, ordered-per-key events, and replay/rebuilding of state. Queues are simpler for command/task distribution; logs win for event propagation and auditability.

### Q2. How do you prevent duplicate processing when the broker guarantees at-least-once?

**Answer:** Make the consumer idempotent: persist a unique message/event ID with the resulting state in the same transaction, so redelivery is a no-op. Use visibility timeouts longer than p99 processing to reduce in-flight duplicates, but never rely on timing for correctness.

### Q3. What happens when the queue backs up during an outage?

**Answer:** That is the intended buffer — up to the queue's depth budget. Monitor oldest-message age against the SLO, autoscale consumers, shed or throttle lower-priority producers, and if the backlog exceeds recovery capacity, switch to explicit degradation rather than silently accumulating hours of stale work.

## Mistakes to avoid
- Treating messaging as exactly-once without idempotent consumers.
- Using an unbounded queue as a substitute for capacity planning.
- Leaving DLQs unmonitored or acking before committing side effects.

## 1-minute sign-off checklist
- [ ] Queue vs topic/log semantics match work-sharing vs fan-out requirement.
- [ ] Consumer idempotency keyed on message/event ID.
- [ ] Visibility timeout > p99 processing; bounded retries + monitored DLQ.
- [ ] Queue depth bounded by Little's Law latency budget with producer throttling.
- [ ] Per-destination ACLs, TLS, and payload PII review done.
