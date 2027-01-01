# Command Query Responsibility Segregation (CQRS) — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Separate the write model (optimized for invariants and transactions) from the read model (optimized for query shape), synchronizing them via events.

## Plain-English explanation (read this first)
Normally one data model handles both writes and reads. CQRS splits them: the write model enforces business rules and stores data in the shape that makes changes safe; the read model stores query-shaped copies that make screens fast. Events update the read side, so reads lag slightly behind writes (eventual consistency). CQRS does not require Event Sourcing.

## How it works — step by step
1. Separate commands (change state) from queries (read state).
2. Let the write model enforce invariants with a local transaction.
3. Publish events atomically with the write (Outbox).
4. Project those events into read models shaped for each screen.
5. Show freshness lag; for critical read-after-write, read from the write side or wait for the projection.

## Picture
```plaintext
Command -> [Write Model / Aggregate + Outbox] --events--> [Broker] --> [Projector]
                     |                                                    |
                     v                                                    v
              [Write DB]                                       [Read Model(s): search, summary]
Query --------------------------------------------------------------> [fast local read]
```
```mermaid
flowchart LR
  CMD[Command API] --> W[(Write DB
normalized + Outbox)]
  W -->|CDC / Outbox| B[(Broker)]
  B --> P[Projector / Event Handler]
  P --> R[(Read DB
denormalized)]
  Q[Query API] --> R
```

## Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Command | A request to change state (PlaceOrder). |
| Query | A request to read state (GetOrders). |
| Write model | The normalized model that protects business rules. |
| Read model | A denormalized model shaped for fast queries. |
| Projection | The process that turns events into a read model. |
| Eventual consistency | Reads catch up to writes after a short delay. |
| Read-your-writes | A user sees their own just-committed change. |
| Projection lag | How far behind the read model is. |
| Rebuild | Recreating a read model from the full event history. |
| Command-side replica | A local read-only copy used for write validation. |

## Quick comparison

| Dimension | CQRS + separate read store | Single shared model | Principal call |
|---|---|---|---|
| Read performance | Denormalized, indexed for query; scales independently | Compromised by write normalization | CQRS when read/write patterns diverge |
| Consistency | Eventual, lag must be surfaced | Immediate | Keep single model if strong read-after-write required |
| Complexity | Projectors, lag, rebuild, reconciliation | One schema, simpler | Apply only where benefit is measured |
| Scaling | Scale read replicas independently of writes | Scale whole store together | CQRS for asymmetric QPS |

## Rules you must not break
- The write model is the single authority for invariants; read models never accept writes.
- Commands commit state and outbox events atomically.
- Projections are eventually consistent with a measurable freshness watermark and are rebuildable.

## Numbers and limits to remember
- Typical projector lag target: p99 <100ms-2s for operational views; alert when freshness watermark exceeds the SLO.
- Read/write ratio justification: CQRS pays off when reads outnumber writes by 10:1+ and query complexity or read QPS is a measured bottleneck.
- Rebuild time estimate: event count × projection throughput; test full rebuild in staging so recovery from a broken projector is bounded (e.g. <1 hour).

## What breaks in production (and the fix)
- **Stale read after write:** User updates profile, immediately reloads and sees old value, losing trust. *Fix:* Return canonical result from the command, use a freshness token/version to gate reads, or briefly pin user reads to the primary.
- **Projector bug corrupts read model:** A handler miscomputes a field; every subsequent event compounds the error. *Fix:* Idempotent replayable projectors, checksum/reconciliation jobs against the write side, and canary projection versions with parity checks.
- **Event ordering across aggregates:** Two events for related entities arrive out of order and the projection shows an impossible state. *Fix:* Key events by aggregate, include versions/watermarks, and design projections to tolerate out-of-order updates or use periodic reconciliation.

## What to measure
- projection_lag / freshness_watermark_p99 per read model (user-visible consistency SLI).
- projector_error_rate, replay_duration, and events_replayed_total.
- projection_vs_source_drift_count from reconciliation jobs.
- command_p99 vs query_p99 and independent scaling/capacity utilization.

## Security and privacy in plain words
- Read models often replicate data broadly for fast access — apply field-level minimization, encryption, and tenant isolation on projections just as strictly as on the primary store.
- Commands require strict authorization and validation; read APIs must enforce tenant scoping so a denormalized table cannot leak cross-tenant records.

## Real-world examples
1. CQRS was formalized by Greg Young and popularized alongside Event Sourcing in high-throughput domains; many teams adopt CQRS *without* Event Sourcing by projecting from a normalized write DB via CDC.
2. E-commerce product listings and order-history views are classic CQRS use cases: writes are low-rate transactions while reads are high-QPS, complex filtered searches served from denormalized indexes.

## Fast interview answers

### Q1. Does CQRS require Event Sourcing?

**Answer:** No. Event Sourcing is one way to store the write side, but CQRS works perfectly with a conventional relational write DB plus CDC/outbox events feeding read models. Choose Event Sourcing only when the audit trail and temporal reconstruction are genuine requirements; CQRS alone solves divergent read/write scaling and query complexity.

### Q2. How do you handle read-your-own-writes consistency?

**Answer:** I combine techniques: return the authoritative updated state in the command response so the UI does not need an immediate read; attach a version/watermark and have the query side wait (bounded) until its watermark catches up; or route that user's reads to the primary for a short consistency window. I avoid pretending the read model is strongly consistent.

### Q3. When is CQRS the wrong choice?

**Answer:** When read and write models are nearly identical, when the domain is small/low-traffic, or when the business cannot tolerate any staleness between write and read. The extra projectors, lag monitoring, rebuild tooling, and reconciliation add real operational cost without benefit in those cases.

## Mistakes to avoid
- Applying CQRS uniformly to every service instead of one measured bottleneck.
- Treating read models as authoritative or allowing writes into projections.
- Shipping read-your-writes bugs with no freshness watermark, replay, or reconciliation.

## 1-minute sign-off checklist
- [ ] Divergent read/write scaling or query complexity measured and documented.
- [ ] Write model owns invariants; read models strictly derived and rebuildable.
- [ ] Freshness watermark SLI and read-your-writes strategy defined.
- [ ] Idempotent projectors with replay and source-vs-projection reconciliation.
- [ ] Tenant isolation and PII minimization on all projections.
