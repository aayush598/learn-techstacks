# Event Sourcing — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Persist the sequence of immutable domain events as the source of truth, and derive current state by replaying them.

## Plain-English explanation (read this first)
Instead of saving only the latest state ('balance = 1300'), store the whole sequence of facts that produced it ('Opened 1000', 'Withdrew 200', 'Deposited 500'). Current state is rebuilt by replaying those facts. You get a complete audit trail and the ability to see any past state, but events live forever — so old schemas must remain readable and privacy deletion needs special handling.

## How it works — step by step
1. Append each domain event with an expected version (optimistic concurrency).
2. Rebuild an aggregate by loading its events and folding them in order.
3. Snapshot long event streams so replay stays fast.
4. Version event schemas and write upcasters for historical events.
5. Rebuild projections from the log; keep PII out of events or use crypto-shredding.

## Picture
```plaintext
Append-only Event Store (by aggregateId + version):
  Order#42 v1 OrderCreated
  Order#42 v2 ItemAdded
  Order#42 v3 PaymentAuthorized
  Order#42 v4 Shipped
State = fold(events) + periodic snapshot; Projectors -> read models
```
```mermaid
flowchart LR
  CMD[Command] --> A[Aggregate
rehydrate from events]
  A -->|append expected_version| ES[(Append-only Event Store)]
  ES -->|stream| P[Projectors]
  P --> R[(Read Models / Snapshots)]
  ES -->|replay| A
```

## Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Event store | An append-only database of immutable domain events. |
| Append-only | Events are inserted, never edited or deleted. |
| Aggregate stream | All events belonging to one aggregate ID. |
| Expected version | Optimistic lock: append only if version still matches. |
| Upcaster | Code that transforms old event versions into current ones. |
| Snapshot | A saved state at event N to avoid replaying from zero. |
| Rehydration | Rebuilding an aggregate from snapshot + tail events. |
| Projection rebuild | Recomputing read models from the event log. |
| Crypto-shredding | Deleting a per-subject key to make PII unrecoverable. |
| Temporal query | Asking 'what was the state on date X?' |

## Quick comparison

| Dimension | Event Sourcing | CRUD / State-based | Principal call |
|---|---|---|---|
| Audit / history | Complete, queryable temporal history | Requires separate audit tables | Event Sourcing wins for ledger/compliance |
| Correctness | Append-only + optimistic version checks | Row updates + locks | Both viable; ES adds replayable invariants |
| Complexity | Upcasters, snapshots, projections, replay | Familiar ORM/SQL | Use ES only when history is a product requirement |
| Debugging | Replay exact sequence to reproduce bugs | Current state only | ES excels at root-cause reconstruction |

## Rules you must not break
- The event log is append-only and immutable; corrections are new events.
- Append uses expected_version optimistic concurrency to prevent lost updates.
- Current state is a pure fold of events (or snapshot + tail); no hidden mutable state.

## Numbers and limits to remember
- Snapshot cadence heuristic: every 50-200 events per aggregate keeps rehydration under a few milliseconds while bounding snapshot storage.
- Event volume sizing: append-only storage grows monotonically; plan retention/archival and cold storage (e.g. TB/year at high volume) with compression.
- Rebuild performance: test full projection rebuild from the entire log; target bounded recovery (e.g. <30-60 min) with partitioned/parallel projectors.

## What breaks in production (and the fix)
- **Breaking old event schema:** A field is renamed in the current code; replaying two-year-old events fails or produces wrong state. *Fix:* Immutable event versions + tested upcasters + compatibility gate in CI against historical fixtures.
- **Ever-growing rehydration cost:** A long-lived aggregate accumulates 100k events; every command times out replaying them. *Fix:* Versioned snapshots plus tail replay; monitor aggregate event-count distribution as an SLI.
- **Event = public contract leakage:** Internal event payloads are published directly to consumers, so future upcasts or corrections break downstream systems. *Fix:* Distinguish private domain events from public integration events (Published Language) with explicit translation.

## What to measure
- append_conflict_rate and aggregate_event_count_p99 (snapshot trigger).
- rehydration_latency_p99 and snapshot_age.
- projection_rebuild_duration and upcaster_error_total.
- event_store_append_p99 and storage_growth_rate.

## Security and privacy in plain words
- Immutability makes the event store sensitive audit evidence: enforce append-only permissions (no UPDATE/DELETE roles), tamper-evident hashing/WORM storage where regulated, and strict retention policies.
- PII in immutable events cannot simply be deleted to satisfy 'right to erasure' — use crypto-shredding (per-subject encryption keys) or store PII outside the event log by reference.

## Real-world examples
1. Double-entry ledger and banking systems are the canonical fit: every balance is the fold of immutable postings, and reversible corrections preserve a complete audit trail.
2. Event Sourcing was popularized by Greg Young and used in domains such as trading, insurance claims, and version-control-like systems where temporal reconstruction is essential.

## Fast interview answers

### Q1. What is the biggest hidden cost of Event Sourcing?

**Answer:** Permanent schema compatibility. Because events live forever, every past version must remain interpretable via upcasters, and a bug in an upcaster or projector can corrupt derived state until caught. Add snapshotting, replay tooling, reconciliation, and crypto-shredding for PII — these are non-negotiable operational investments.

### Q2. How do you delete user data for GDPR in an append-only event log?

**Answer:** Avoid storing raw PII in event payloads (store references instead), or encrypt PII fields with a per-subject key so deleting that key makes the fields unrecoverable ('crypto-shredding'). Combine with documented retention policies and legal review — you cannot simply UPDATE the log.

### Q3. When would you explicitly avoid Event Sourcing?

**Answer:** When the business does not need temporal history or audit replay, when the team lacks the operational maturity for upcasters/projections/rebuilds, or when storage/regulatory constraints make immutable history problematic. A normal relational write model with an outbox and a separate audit log often delivers 90% of the benefit at a fraction of the cost.

## Mistakes to avoid
- Treating Event Sourcing as a default persistence style for all services.
- Mutating or deleting stored events to fix a bug.
- Publishing raw internal event streams as public contracts without versioning.

## 1-minute sign-off checklist
- [ ] Business need for temporal history/audit explicitly justified.
- [ ] Append-only store with expected_version optimistic concurrency.
- [ ] Upcasters with historical fixture tests; no destructive event edits.
- [ ] Snapshot policy, rebuild/replay procedure, and projection reconciliation.
- [ ] PII strategy (references or crypto-shredding) and append-only audit controls.
