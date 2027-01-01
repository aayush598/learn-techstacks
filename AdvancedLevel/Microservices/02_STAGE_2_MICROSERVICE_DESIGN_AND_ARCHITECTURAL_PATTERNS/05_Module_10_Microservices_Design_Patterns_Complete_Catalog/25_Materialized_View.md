# Materialized View — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Precompute and store a query-optimized, denormalized view from events or CDC so complex cross-service reads become a single local lookup.

## Plain-English explanation (read this first)
Complex cross-service queries are slow if you join data at read time. A Materialized View pre-computes the answer ahead of time and stores it as a ready-to-read table or document, updated from events or CDC. Reads become one fast local lookup; the cost is extra storage, projection code, and a small freshness delay.

## How it works — step by step
1. Design the view around the exact query/UI shape needed.
2. Subscribe to source events or CDC and update the view incrementally.
3. Store a version and freshness timestamp with each view record.
4. Rebuild the whole view from the source log when projection logic changes.
5. Monitor freshness lag and reconcile periodically against the source of truth.

## Picture
```plaintext
Events/CDC --> [Projector: join + denormalize] --> [Materialized View: order_history(customer_id, created_at, status, product_name)]
Query API --> single indexed SELECT (no fan-out, no cross-service join)
```
```mermaid
flowchart LR
  O[Order Events] --> B[(Broker)]
  C[Catalog Events] --> B
  P[View Projector
join + denormalize] --> V[(Materialized View
indexed for query)]
  B --> P
  Q[Query API] --> V
```

## Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Materialized view | A precomputed, stored query result. |
| Projection | The event handler that builds/updates the view. |
| Denormalization | Storing joined fields together to avoid runtime joins. |
| Incremental update | Applying only new changes, not full recomputation. |
| Freshness lag | How old the view data is relative to the source. |
| Rebuild | Recreating the view from the complete event/log history. |
| Reconciliation | Comparing view vs source to catch silent drift. |
| Read model | A query-optimized representation. |
| Query-optimized store | ES, Redis, or a read-tuned SQL table. |
| Staleness SLI | A measurable freshness guarantee shown to users. |

## Quick comparison

| Dimension | Materialized View | API Composition | Principal call |
|---|---|---|---|
| Query cost | Single local read; rich sorting/search | N parallel calls + in-memory join | View for high-QPS/complex queries |
| Freshness | Eventually consistent (projector lag) | Current per service at read time | Composition when freshness dominates |
| Storage | Duplicated, denormalized data | None extra | Pay storage to buy query performance |
| Failure isolation | Reads survive downstream outages (stale) | Reads fail if any required service is down | View improves read availability |

## Rules you must not break
- The view is derived data, never authoritative; the owning services remain the source of truth.
- Projector updates are idempotent and ordered per entity key.
- Freshness lag is measured and surfaced; rebuild from source is possible.

## Numbers and limits to remember
- Projector lag SLI: p99 freshness target (e.g. <1s operational, <1m analytics) driven by the query's business tolerance.
- Fan-out reduction: replace e.g. 5 downstream calls per query with 1 local read; measure p99 latency drop and downstream load reduction to justify the view.
- Rebuild capacity: size event replay throughput so a full view rebuild completes within the recovery-time objective (e.g. 100k events/s → 100M events in ~17 min).

## What breaks in production (and the fix)
- **Projector misses an event:** A handler bug or dropped subscription leaves view rows permanently inconsistent. *Fix:* Idempotent replayable projectors, periodic source-vs-view reconciliation, and blue/green rebuild with parity checks.
- **Out-of-order enrichment:** Catalog update arrives after the Order event that needed the new product name; view shows stale product name. *Fix:* Version/timestamp-aware upserts, watermark gating, or eventual correction on the later event plus reconciliation.
- **View schema change breaks readers:** Adding a field requires a lock or breaks old clients during rollout. *Fix:* Expand/contract view versions with dual-running projectors and atomic read alias swap.

## What to measure
- view_freshness_lag_p99 (commit → visible in view) and watermark_age.
- projector_error_rate, events_processed_rate, and rebuild_duration.
- view_vs_source_drift_count from reconciliation jobs.
- query_p99_latency and query_rate vs source load.

## Security and privacy in plain words
- Denormalization copies fields across domains — minimize PII and sensitive columns in the view, enforce tenant isolation in the query API, and encrypt the view store.
- Replication into the view must not broaden access: consumers only receive events/topics they are authorized for.

## Real-world examples
1. CQRS read models in e-commerce ('orders by customer with product snippets') and social feeds ('precomputed timeline') are classic Materialized Views backed by event projectors.
2. Search indexes (Elasticsearch/OpenSearch) populated from domain events are a specialized Materialized View optimized for full-text and faceted queries.

## Fast interview answers

### Q1. When should you build a Materialized View instead of using API Composition?

**Answer:** When the query is high-QPS, requires joins/sorting/filtering/pagination across multiple services, or its fan-out tail latency and downstream load threaten the SLO. Composition is simpler for low-volume, fresh reads; a view wins when the read path becomes a first-class performance or availability requirement. I also favor a view when reads must survive downstream outages.

### Q2. How do you rebuild a Materialized View after a projector bug without downtime?

**Answer:** Run a new version of the projector into a separate view/index from the beginning of the event log (blue/green), compare parity against the live view and source of truth, then atomically switch the query alias/traffic to the rebuilt view and retire the old one. Idempotent handlers make replay safe.

### Q3. How do you handle the consistency gap between write and view?

**Answer:** Make freshness an explicit contract: measure and publish a watermark/lag SLI, expose it to clients where needed, implement read-your-writes strategies for critical flows (command response or primary pinning), and alert on lag breaches. Never claim strong consistency for a derived view.

## Mistakes to avoid
- Making the view authoritative or allowing direct writes to it.
- Building a materialized view for every low-QPS query 'just in case'.
- No rebuild/replay path or reconciliation, so a projector bug permanently corrupts reads.

## 1-minute sign-off checklist
- [ ] Query justifies denormalization with measured QPS/latency/complexity.
- [ ] View derived via outbox/CDC; strictly read-only at runtime.
- [ ] Idempotent, replayable projector with blue/green rebuild procedure.
- [ ] Freshness watermark SLI and source-vs-view reconciliation.
- [ ] Tenant isolation, PII minimization, and encryption on the view store.
