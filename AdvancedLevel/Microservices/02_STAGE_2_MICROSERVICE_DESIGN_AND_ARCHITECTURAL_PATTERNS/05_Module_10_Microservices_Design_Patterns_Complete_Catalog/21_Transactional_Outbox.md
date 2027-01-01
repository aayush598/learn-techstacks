# Transactional Outbox — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Write the state change and the outgoing message into the same database transaction in an outbox table, then relay the outbox to the broker reliably.

## Plain-English explanation (read this first)
If you save an order in your database and then separately publish an 'OrderCreated' event, the publish can fail — the DB changed but nobody else knows. The Outbox fixes this by writing the event row in the same database transaction as the business change. A separate relay reads those rows and publishes them at least once, so consumers must deduplicate.

## How it works — step by step
1. In one DB transaction: write the business row AND insert the event into an outbox table.
2. A relay polls the outbox or tails the WAL for unpublished rows.
3. Publish each row to the broker with a stable event ID, then mark it sent.
4. If a crash happens after publish but before mark-sent, accept the duplicate via consumer idempotency.
5. Alert on the oldest unpublished row age and clean up sent rows.

## Picture
```plaintext
BEGIN Tx
  UPDATE orders SET status='PLACED' WHERE id=42
  INSERT INTO outbox(aggregate_id,event_type,payload) VALUES (42,'OrderPlaced',...)
COMMIT
                     |
        [Relay: CDC tailing OR polling publisher]
                     v
              [Broker] --at-least-once--> consumers (idempotent)
```
```mermaid
flowchart LR
  S[Service] -->|single local transaction| DB[(Domain Table + Outbox Table)]
  DB -->|CDC tail / poll| R[Outbox Relay / Debezium]
  R -->|publish at-least-once| B[(Broker)]
  B --> C[Consumers
idempotent on event_id]
```

## Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Outbox table | A table of events to publish, in the producer's own DB. |
| Atomic commit | Business change and event insert succeed or fail together. |
| Relay | The worker that moves outbox rows to the broker. |
| Polling publisher | A relay that periodically SELECTs unpublished rows. |
| CDC relay | A relay driven by database log tailing. |
| At-least-once | May publish duplicates; never silently lose committed events. |
| Event ID | Stable identity used by consumers to dedupe. |
| Outbox lag | Age of the oldest unpublished row. |
| Dual-write problem | Two separate writes that can partially fail. |
| Cleanup | Deleting or archiving sent outbox rows. |

## Quick comparison

| Relay approach | CDC / Log Tailing | Polling Publisher | Principal call |
|---|---|---|---|
| Latency | Sub-100ms typical | Poll interval (100ms-5s) | CDC for latency-sensitive events |
| DB load | Reads WAL/binlog, minimal SQL | Repeated SELECTs, index needed | Polling fine at low volume |
| Operational cost | CDC connector + schema evolution | Just a worker + SQL | Start polling, move to CDC at scale |
| Ordering | Commit order per table/partition | Ordered by outbox sequence | Both preserve per-aggregate order |

## Rules you must not break
- State change and outbox insertion occur in one ACID transaction.
- Publishing is at-least-once; consumers deduplicate by event_id.
- Events for the same aggregate are published in commit order (partition key = aggregate_id).

## Numbers and limits to remember
- Outbox relay lag SLI: p99 time from DB commit to broker publish — target <100-500ms for CDC, <1-5s for polling.
- Polling interval trade-off: 200ms gives low lag but ~5 queries/sec per publisher; batch size 100-1000 rows balances latency and DB load.
- Outbox table size: keep unpubished rows near zero; retain published rows only as long as needed (hours-days) with an indexed cleanup job.

## What breaks in production (and the fix)
- **Relay dies after publish before marking sent:** Broker has the event; relay restarts and republishes it — duplicate delivery. *Fix:* Consumers idempotent on event_id; broker dedupe where available (Kafka transactions/Idempotent Producer).
- **Outbox grows unbounded:** Cleanup job falls behind or is missing; table bloat slows writes and polls. *Fix:* Indexed `published_at`, automated retention/partition drop, and alert on unpublished-row age.
- **Large payload bloats DB WAL:** Huge JSON blobs in the outbox increase replication lag and storage cost. *Fix:* Store compact payloads or references/URIs for large objects; compress where appropriate.

## What to measure
- outbox_unpublished_count and outbox_oldest_unpublished_age (primary relay health SLI).
- relay_publish_lag_p99 (commit → broker) and publish_retry_count.
- outbox_table_size and cleanup_job_success_rate.
- duplicate_event_delivery_rate at consumers.

## Security and privacy in plain words
- Outbox rows may contain sensitive payloads — apply the same encryption, access controls, and PII minimization as domain tables, and redact outbox contents in logs.
- The relay needs credentials to read the DB replication log or outbox table and publish to the broker; scope these with least privilege and mTLS.

## Real-world examples
1. Debezium + Kafka Connect is the widely adopted CDC-based outbox implementation, capturing outbox inserts from Postgres/MySQL WAL and streaming them to Kafka.
2. The pattern is documented in Chris Richardson's Microservices Patterns as the standard alternative to 2PC for atomic state + event publication across services.

## Fast interview answers

### Q1. Why is a plain 'DB write then publish to broker' not reliable?

**Answer:** Because the two resources have no shared transaction. A crash after the DB commit loses the event (inconsistent readers); a crash after publish creates an event for state that never committed (phantom event). The outbox makes both writes part of one local transaction so commit implies the event exists.

### Q2. How do you choose between CDC tailing and a polling publisher?

**Answer:** Polling is simpler with fewer moving parts and fine for moderate throughput and relaxed latency; CDC (Debezium/WAL tailing) gives lower latency and less DB query load at high volume and is the better long-term choice when you already run a CDC platform. Both still require idempotent consumers because delivery is at-least-once.

### Q3. Does the outbox guarantee exactly-once delivery to consumers?

**Answer:** No. It guarantees *atomic commit of state + event* and at-least-once publication. The relay can fail after publishing and retry, so consumers must deduplicate on event_id and commit state/offset atomically to achieve exactly-once effects.

## Mistakes to avoid
- Dual-writing to DB and broker without an outbox or CDC.
- Publishing from a background thread after the transaction commits with no durable record.
- Leaving outbox rows forever or publishing large binary payloads inside the table.

## 1-minute sign-off checklist
- [ ] State write and outbox insert in one local ACID transaction.
- [ ] Relay (CDC or polling) chosen with lag SLI and retry/backoff.
- [ ] Event key = aggregate_id; consumers idempotent on event_id.
- [ ] Indexed retention/cleanup for published outbox rows.
- [ ] Least-privilege relay identity and PII review of event payloads.
