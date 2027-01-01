# Transaction Log Tailing (CDC) — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Capture committed changes directly from a database's write-ahead log (WAL/binlog) and stream them to downstream consumers.

## Plain-English explanation (read this first)
Instead of adding outbox rows or polling tables, CDC reads the database's own write-ahead log (WAL/binlog) — the same log used for replication — and streams committed row changes to a broker. It is low-overhead and near real-time, but it captures row changes rather than rich business events, so consumers see lower-level data and schema changes need care.

## How it works — step by step
1. Enable logical replication and create a replication slot.
2. Run a CDC connector (e.g. Debezium) that parses inserts, updates, and deletes.
3. Stream change records into Kafka keyed by primary key to preserve per-row order.
4. Consumers build read models or trigger workflows idempotently.
5. Monitor slot lag and disk usage — a stalled consumer can fill the primary's disk.

## Picture
```plaintext
Domain Tx --> [DB WAL / binlog] --> [CDC Connector: Debezium]
                                        |-- converts row change -> event
                                        v
                             [Kafka / Kinesis / Stream]
                                        v
                          [Projectors / Consumers (idempotent)]
```
```mermaid
flowchart LR
  DB[(Primary DB
+ WAL/binlog)] -->|logical replication| CDC[CDC Connector
Debezium]
  CDC -->|change events| B[(Stream / Broker)]
  B --> P[Projector]
  B --> A[Search Indexer]
  CDC -.->|offset / LSN checkpoint| CK[(Offset Store)]
```

## Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| WAL | Write-Ahead Log: the DB's durable record of changes. |
| Binlog | MySQL's binary log of row changes. |
| Logical replication | Streaming decoded row changes, not physical pages. |
| Replication slot | A tracked position that keeps WAL for a consumer. |
| CDC | Change Data Capture. |
| Debezium | A common open-source CDC platform. |
| Change record | An insert/update/delete event with before/after images. |
| Slot lag | How much WAL is retained for a lagging consumer. |
| Row change vs domain event | Raw table diff vs business-meaningful fact. |
| Schema evolution | Handling column additions/renames in the stream. |

## Quick comparison

| Approach | CDC / Log Tailing | Polling Publisher | Principal call |
|---|---|---|---|
| DB impact | Log read, minimal queries | Repeated indexed SELECT | CDC for high write volume |
| Latency | Sub-second typical | Poll-interval bound | CDC for tight freshness SLIs |
| Schema coupling | Raw tables leak schema; outbox avoids it | Outbox decouples | Tail outbox table for public events |
| Operational risk | Replication slots/WAL growth | Simpler failure modes | Monitor slot lag aggressively |

## Rules you must not break
- Changes are emitted in commit order from the log; the connector checkpoints its LSN/offset durably.
- Delivery is at-least-once; consumers deduplicate and are idempotent.
- Replication slot lag is bounded so the primary database cannot run out of disk.

## Numbers and limits to remember
- CDC lag SLI: p99 commit→broker latency typically <100-500ms; alert on sustained lag >SLO or replication slot size > a few GB.
- Snapshot sizing: initial snapshot of 100M rows can take hours and add read load — throttle snapshot and consider starting from a known LSN with pre-built projections.
- WAL growth guard: configure `max_slot_wal_keep_size` (Postgres) or binlog expiry so an abandoned connector cannot fill primary disk.

## What breaks in production (and the fix)
- **Replication slot fills disk:** A failed connector stops consuming the WAL; retained WAL grows until the primary DB rejects writes. *Fix:* Alert on slot lag/bytes, set WAL retention caps, and automate connector restart/failover.
- **Schema change breaks connector:** A column is dropped or type-changed; the connector fails or emits ambiguous events. *Fix:* Expand/contract schema migrations, schema registry compatibility checks, and connector restart/re-snapshot drills.
- **Duplicate events after restart:** Connector crashes after publishing but before checkpointing the offset; events are re-emitted. *Fix:* Idempotent consumers keyed on event ID/LSN; transactional sink writes where supported.

## What to measure
- cdc_replication_lag_seconds and replication_slot_size_bytes (critical DB-safety alerts).
- cdc_events_emitted_rate, snapshot_progress_percent, and connector_restart_count.
- cdc_deserialization_error_total on schema changes.
- end_to_end_freshness (commit → consumer applied).

## Security and privacy in plain words
- CDC connectors require replication privileges — grant minimal logical-replication rights and restrict which tables/columns are exposed (column include/exclude filters).
- Change streams can contain PII from every captured column; encrypt in transit/at rest, filter sensitive columns at the connector, and apply retention policies.

## Real-world examples
1. Debezium capturing PostgreSQL WAL / MySQL binlog into Kafka is the most common open-source CDC stack, often paired with an outbox table for clean domain events.
2. Managed variants (AWS DMS, DynamoDB Streams, Azure Change Feed) provide similar tailing without operating the connector, trading control for lower operational toil.

## Fast interview answers

### Q1. What is the main operational danger of CDC that people underestimate?

**Answer:** Replication lag and WAL retention. A stalled connector keeps the primary database's replication slot open, so WAL accumulates and can fill the disk, causing write outages. CDC must be monitored like critical production infrastructure with lag/slot-size alerts and WAL caps.

### Q2. Should you tail domain tables directly or an outbox table?

**Answer:** Tail an outbox table when you want clean, versioned domain events decoupled from internal database columns. Tailing raw domain tables directly is simpler for replication/search sync but tightly couples every consumer to your schema — a column rename breaks downstream services. I default to outbox for cross-service events and use raw CDC for database-to-database replication.

### Q3. How does CDC interact with schema migrations?

**Answer:** Use expand/contract: add columns first (backward compatible), deploy connector/consumer updates, then remove old columns only after no consumer needs them. Register schema compatibility in CI and test connector behavior against representative change events before production rollout.

## Mistakes to avoid
- Running CDC without monitoring replication slot size or setting WAL retention limits.
- Publishing raw internal table changes as a public event contract.
- Ignoring delete/tombstone semantics in downstream stores.

## 1-minute sign-off checklist
- [ ] Connector configured with snapshot + durable LSN/offset checkpointing.
- [ ] Replication slot/WAL caps and lag alerts active.
- [ ] Tail outbox table for public events; filter sensitive columns.
- [ ] Expand/contract migration discipline for captured schemas.
- [ ] Consumers idempotent on event ID/LSN.
