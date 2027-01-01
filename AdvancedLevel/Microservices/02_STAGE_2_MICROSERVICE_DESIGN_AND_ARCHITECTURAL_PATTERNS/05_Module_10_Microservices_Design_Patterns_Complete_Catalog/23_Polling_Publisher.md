# Polling Publisher — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** A worker periodically queries an outbox table for unpublished rows and publishes them to the broker, marking them sent.

## Plain-English explanation (read this first)
The simplest outbox relay: every few hundred milliseconds a worker queries `outbox WHERE published = false LIMIT N`, publishes those rows to the broker, and marks them sent. Easy to build and debug, but polling adds database reads and a small delay; at high volume you need batching, the right index, and multiple safe workers.

## How it works — step by step
1. Index the outbox on (published, created_at) for cheap batch reads.
2. Fetch batches using FOR UPDATE SKIP LOCKED so parallel workers do not double-publish.
3. Publish with the row's stable event ID; mark published only after broker ack.
4. Rely on consumer idempotency if a crash occurs between publish and mark.
5. Tune poll interval against DB load; alert on oldest unpublished row.

## Picture
```plaintext
every 200ms:
  rows = SELECT * FROM outbox WHERE published_at IS NULL ORDER BY id LIMIT 500
  for row in rows: broker.publish(key=row.aggregate_id, event=row.payload)
                   UPDATE outbox SET published_at=now() WHERE id=row.id
  DELETE FROM outbox WHERE published_at < now() - retention
```
```mermaid
flowchart LR
  DB[(Outbox Table
indexed on published_at,id)] -->|SELECT batch| PP[Polling Publisher Worker]
  PP -->|publish at-least-once| B[(Broker)]
  PP -->|mark published_at| DB
  DB -->|cleanup old rows| CL[Cleanup Job]
```

## Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Polling interval | How often the relay queries the outbox. |
| Batch size | Rows fetched and published per poll. |
| SKIP LOCKED | Postgres/MySQL feature letting workers skip locked rows. |
| Published flag | Marker showing a row was relayed. |
| Relay lag | Delay between commit and broker publish. |
| Outbox index | Index that keeps polling cheap as the table grows. |
| At-least-once | Duplicate publishes are possible. |
| Pull vs push | Polling pulls rows; CDC pushes log changes. |
| Cleanup policy | When sent rows are deleted or archived. |
| Idempotent consumer | Required to tolerate relay duplicates. |

## Quick comparison

| Dimension | Polling Publisher | CDC / Log Tailing | Principal call |
|---|---|---|---|
| Setup complexity | Low — worker + SQL | Higher — connector, replication | Polling for simpler stacks |
| DB load | Poll queries (tunable) | Minimal (WAL read) | CDC at high write throughput |
| Latency | Poll interval (100ms-5s) | Sub-second | CDC for tight freshness SLIs |
| Scaling | Vertical/batched; SKIP LOCKED | Log-based, high throughput | Migrate to CDC when polling hits DB budget |

## Rules you must not break
- Outbox row is marked published only after broker acknowledgement.
- Query is index-backed and bounded by batch size; cleanup prevents unbounded table growth.
- At-least-once delivery is safe because consumers deduplicate on event_id.

## Numbers and limits to remember
- Example tuning: 200ms interval × 500-row batch = 2,500 rows/s per poller with ~10 SELECT/s; at 50k events/s, move to CDC rather than scaling pollers.
- Publish lag SLI: p99 commit→broker ≈ poll_interval + batch processing time; set alert threshold from the consumer freshness SLO.
- Retention: delete published rows after 1-7 days (or archive for audit) and monitor unpublished-row age as the primary reliability metric.

## What breaks in production (and the fix)
- **Full table scan:** Unindexed `WHERE published_at IS NULL` degrades as the table grows, slowing the primary DB. *Fix:* Composite index on `(published_at, id)` and partition/drop old published rows.
- **Lost event from mark-before-publish:** Worker marks rows published then broker publish fails; events are silently lost. *Fix:* Publish first, mark only after broker ack; reconcile periodically by checking old unpublished rows.
- **Duplicate concurrent publishes:** Two poller instances publish the same row during a scale-up or failover. *Fix:* `FOR UPDATE SKIP LOCKED`, broker idempotent producer keyed by event_id, and idempotent consumers.

## What to measure
- outbox_unpublished_count and outbox_oldest_unpublished_age (primary alerts).
- poller_publish_lag_p99 and rows_published_per_second.
- poller_db_query_p99 and DB CPU attributable to polling.
- published_row_cleanup_lag and duplicate_publish_count.

## Security and privacy in plain words
- The poller needs SELECT/UPDATE on the outbox and broker publish rights — scope credentials to those exact operations and use TLS/mTLS.
- Outbox payloads can contain PII; never log full payloads on publish errors and enforce retention/deletion policies.

## Real-world examples
1. Small-to-medium services running PostgreSQL + RabbitMQ/SQS commonly use a 200-500ms Polling Publisher before investing in Debezium.
2. Chris Richardson's Microservices Patterns presents Polling Publisher as the simplest outbox message-relay mechanism and Transaction Log Tailing as the higher-performance alternative.

## Fast interview answers

### Q1. When do you switch from a Polling Publisher to CDC?

**Answer:** When polling consumes a meaningful share of primary DB CPU/IOPS, when publish lag cannot meet the freshness SLO at reasonable poll frequency, or when event volume exceeds what batched SELECTs can comfortably handle (tens of thousands/sec). The polling approach is often the right first implementation because it is easy to reason about and operate.

### Q2. Why can't you mark the outbox row published before calling the broker?

**Answer:** If the broker publish then fails (network, outage, ack lost), the row is already marked sent and the event is permanently lost — breaking the atomic guarantee that state changes always emit their events. Publishing first and marking after means a crash creates a duplicate, which idempotent consumers handle.

### Q3. How do you run multiple poller instances safely?

**Answer:** Use `SELECT ... FOR UPDATE SKIP LOCKED` so each instance claims disjoint rows, or assign each poller a disjoint shard/key range. Combine that with idempotent broker publishing (key = event_id) and idempotent consumers so any transient overlap is harmless.

## Mistakes to avoid
- Unindexed polling queries that scan a growing outbox table.
- Marking rows sent before broker acknowledgement.
- Unbounded outbox retention with no cleanup job.

## 1-minute sign-off checklist
- [ ] Index on (published_at, id); bounded batch size and tuned poll interval.
- [ ] Publish first, mark published only after broker ack.
- [ ] Concurrency control (SKIP LOCKED/leases) for multiple pollers.
- [ ] Retention/cleanup job and alert on unpublished-row age.
- [ ] Least-privilege DB/broker credentials and PII-safe logging.
