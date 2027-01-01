# Event-Driven Architecture (EDA) — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Services publish immutable facts (events) and react to them asynchronously, decoupling producers from consumers in time and topology.

## Plain-English explanation (read this first)
Instead of calling each other directly, services publish facts: 'OrderCreated', 'PaymentReceived'. Interested services react on their own schedule. The publisher does not wait and does not know who is listening. This makes the system loose and easy to extend, but consumers must tolerate duplicate, late, and out-of-order events, and the system becomes eventually consistent.

## How it works — step by step
1. Name facts in past tense as immutable domain events.
2. Publish them atomically with the state change (Transactional Outbox).
3. Let consumers subscribe independently and keep their own read models.
4. Make every consumer idempotent (dedupe by event ID) and order-tolerant where needed.
5. Monitor consumer lag and dead-letter queues as first-class SLIs.

## Picture
```plaintext
Order Service --publish--> [Event Broker / Log] --subscribe--> Inventory Service
        |                      |  partitions by orderId          --> Notification Service
        +-- outbox table ------+                                 --> Analytics / Read Model
                                     retries -> DLQ -> replay
```
```mermaid
flowchart LR
  O[Order Service
+ Outbox] -->|OrderPlaced| B[(Event Broker
partitioned by orderId)]
  B --> I[Inventory Service]
  B --> N[Notification Service]
  B --> V[Read Model Projector]
  I -->|StockReserved| B
  B --> DLQ[Dead Letter Queue]
  DLQ -->|replay| I
```

## Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Event | A recorded fact that happened; cannot be changed. |
| Domain event | A business-significant fact inside one bounded context. |
| Integration event | A versioned fact published across service boundaries. |
| Notification event | A lightweight 'something happened' signal. |
| Event-carried state transfer | Event includes enough data so consumers need no callback. |
| Choreography | Services reacting to events without a central controller. |
| Eventual consistency | Reads converge to the latest state after a short delay. |
| Idempotent consumer | Processing the same event twice has the same effect as once. |
| Out-of-order delivery | A later event arriving before an earlier one. |

## Quick comparison

| Dimension | Event-driven | Request/Response (sync) | Principal call |
|---|---|---|---|
| Coupling | Temporal + topological decoupling | Caller needs consumer up | EDA for cross-service propagation |
| Consistency | Eventually consistent; lag measurable | Immediate response | Use sync when user needs immediate truth |
| Failure | Retries, DLQ, replay; no backpressure to publisher | Failure propagates to caller | EDA isolates downstream outages |
| Complexity | Schema evolution, idempotency, observability | Deadlines and chains | Adopt EDA with platform support |

## Rules you must not break
- Events are immutable facts; they are never updated or deleted to 'fix' state (corrections are new events).
- Consumers are idempotent on event_id and tolerant of duplicates and partition-local ordering only.
- Publishing is atomic with state change (Transactional Outbox / CDC), never a bare dual write.

## Numbers and limits to remember
- At-least-once means duplicate rate is non-zero by design; target consumer idempotency hit rate tracked as duplicate_event_total, never assumed zero.
- Consumer lag SLI: end-to-end event-age p99 (publish_timestamp → processed), e.g. target <5s for operational views, minutes for analytics.
- Partition key cardinality: enough keys to spread load (e.g. >=10x consumer parallelism) while preserving per-aggregate order.
- Retention: 7-30 days for operational replay/debugging, longer for audit/compliance; size storage and reprocessing cost accordingly.

## What breaks in production (and the fix)
- **Dual-write inconsistency:** Service commits DB then publishes to broker; a crash between them loses the event or publishes a phantom event. *Fix:* Transactional Outbox + CDC/Polling Publisher so the event is committed in the same DB transaction as the state.
- **Poison event blocks a partition:** One malformed event fails repeatedly, halting all later events on that partition. *Fix:* Retry with bounded backoff, then route to DLQ with context; alert and provide replay tooling after fixing the consumer.
- **Unbounded consumer lag:** A slow consumer falls hours behind; read models show stale data and replay takes too long. *Fix:* Autoscale consumers by lag, partition for parallelism, monitor freshness SLIs, and optimize/idempotently batch processing.

## What to measure
- consumer_lag and end_to_end_event_age_p99 per consumer group (freshness SLI).
- publish_rate, consume_rate, duplicate_event_total, dlq_event_total.
- event_schema_violation_total (registry compatibility failures).
- replay_duration and events_replayed_total (operational maturity metric).

## Security and privacy in plain words
- Events often carry PII; either publish minimal references (notification pattern), encrypt at rest with scoped keys, and enforce topic-level ACLs so consumers only read topics they are authorized for.
- Events are immutable audit evidence — protect the log with tamper-evident storage/retention policies and include actor/tenant provenance in event headers.

## Real-world examples
1. Kafka-based event backbones at LinkedIn, Uber, and Netflix propagate domain events to dozens of downstream consumers, using partitioned logs by entity ID and consumer groups for independent scaling.
2. Transactional Outbox + Debezium CDC is the standard production pairing to make DB commit and event publication atomic without 2PC.

## Fast interview answers

### Q1. Is 'exactly-once delivery' achievable with Kafka?

**Answer:** No — brokers offer at-least-once (or at-most-once) delivery. Exactly-once *effects* are achieved end-to-end by combining at-least-once delivery with idempotent consumers that deduplicate on event_id and atomically commit state and offsets. Kafka transactions help within Kafka, but external databases and side effects (emails, payments) still require idempotency keys and reconciliation.

### Q2. How do you handle ordering when events for one entity arrive out of order across partitions?

**Answer:** Partition by the aggregate ID so all events for one entity land in the same partition and are consumed in order. Where global cross-entity ordering matters, include entity version numbers and reject/applied-in-order buffering with watermarks, or accept eventual consistency with reconciliation against the source of truth. Avoid assuming global ordering from a distributed log.

### Q3. How do you evolve an event schema without breaking existing consumers?

**Answer:** Use a schema registry with backward/forward compatibility rules: only additive optional fields, no renaming or type changes, and versioned topics or event types for breaking changes. Keep old versions consumable during a deprecation window, and test consumers against historical fixtures before retiring a version.

## Mistakes to avoid
- Publishing events with a bare DB-write-then-publish (dual write) and no outbox.
- Treating events as commands (telling a specific service what to do) and creating hidden orchestration coupling.
- Assuming global ordering or exactly-once delivery from the broker.

## 1-minute sign-off checklist
- [ ] Events modeled as immutable facts with id, type, version, occurred_at, provenance.
- [ ] Atomic publish via Transactional Outbox + CDC/poller.
- [ ] Consumers idempotent on event_id with DLQ and replay tooling.
- [ ] Partition key chosen for per-aggregate ordering and parallelism.
- [ ] Schema registry compatibility rules and consumer lag/freshness alerts active.
