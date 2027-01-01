# Command-side Replica — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Maintain a local replica of data owned by another service so the command side can validate and enforce invariants without a synchronous remote call.

## Plain-English explanation (read this first)
A write-side service sometimes needs another service's data to validate a rule — e.g. 'does this customer have enough credit?'. Calling the owner on every command is slow and fragile. Instead keep a local read-only copy of only the fields you need, updated from events or CDC. The owner still owns the data; your copy is for fast checks and may be slightly stale.

## How it works — step by step
1. List the exact fields the command side needs for validation.
2. Subscribe to the owner's events/CDC and maintain a small local read table.
3. Track a freshness watermark on the replica.
4. If the replica is too stale for the risk level, fail closed or query the owner.
5. Never allow the command side to write to the replicated data.

## Picture
```plaintext
Owner Service [Customer Credit] --events/CDC--> [Command-side Replica in Order Service]
Order Command -> local check against replica (fast) -> reserve/apply
For high-stakes invariants: authoritative remote validation / reservation with TTL
```
```mermaid
flowchart LR
  OWN[Owner Service
authoritative data] -->|events / CDC| REP[(Local Read-Only Replica)]
  CMD[Command Handler] -->|local validation| REP
  CMD -->|authoritative check when required| OWN
  CMD -->|commit + outbox| OWNDB[(Own DB)]
```

## Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Command-side replica | A local read-only copy used during write validation. |
| Validation data | The minimal fields needed to enforce a rule. |
| Freshness watermark | The event/LSN position the replica has applied. |
| Stale-read risk | Acting on outdated validation data. |
| Owner service | The only service allowed to mutate the source data. |
| Fail closed | Reject the command when the copy cannot be trusted. |
| Eventual consistency | Replica lags the source briefly. |
| Read-only copy | No second authoritative writer. |
| Data duplication | Intentional copy with a clear sync path. |
| Saga alternative | Use a Saga when cross-service invariants must be strict. |

## Quick comparison

| Validation strategy | Command-side Replica | Synchronous remote check | Principal call |
|---|---|---|---|
| Latency | Local read (~ms) | Network hop + owner tail | Replica for low-latency decisions |
| Availability | Command survives owner outage (for soft checks) | Coupled to owner availability | Replica improves resilience |
| Correctness | Eventually consistent; stale risk | Current at check time | Remote/reservation for hard invariants |
| Complexity | Replication + freshness + reconciliation | Timeouts/ retries / circuit breaker | Choose by invariant criticality |

## Rules you must not break
- The replica is strictly read-only in the consuming service.
- Every replica entry carries a freshness watermark; stale data fails closed for hard invariants.
- High-stakes invariants are ultimately enforced by the authoritative owner, not the replica alone.

## Numbers and limits to remember
- Freshness watermark SLI: p99 replica age (owner commit → applied locally), e.g. <500ms for operational checks, <10s for soft checks.
- Staleness TTL: set below the business tolerance for wrong decisions — e.g. inventory hold TTL 10 min implies replica freshness budget well under that.
- Drift reconciliation: target zero unexplained differences on periodic comparison; any drift triggers replica rebuild.

## What breaks in production (and the fix)
- **Stale approval on hard invariant:** Credit limit was reduced, but the order service's replica still shows the old limit and approves an over-limit order. *Fix:* For hard invariants, perform authoritative reservation/check with the owner (optimistic version or TTL hold) and reconcile; use replicas for pre-checks only.
- **Silent replication halt:** The event subscription died; the replica quietly freezes at last-known state and keeps passing stale checks. *Fix:* Monitor replication lag and watermark age; fail closed when age > TTL; alert on consumer group failure.
- **Replica becomes writable:** A developer updates the replica to 'fix' a discrepancy, creating a second authoritative source. *Fix:* Enforce read-only DB credentials for the replica and forbid writes in code review/CI policy.

## What to measure
- replica_freshness_age_p99 and replica_staleness_ttl_breach_count.
- replication_consumer_lag and replica_vs_owner_drift_count.
- command_rejected_due_to_stale_replica_total (fail-closed rate).
- authoritative_revalidation_rate for hard invariants.

## Security and privacy in plain words
- Replicating foreign data expands the blast radius of a breach — replicate only the minimal fields needed for the decision and apply tenant scoping and encryption.
- Replica read credentials must be strictly read-only, with network policy preventing any write path back to the owner's store.

## Real-world examples
1. Order services often keep a local read-only replica of product catalog/pricing metadata from Catalog events so checkout can validate items without a synchronous call to Catalog for every line.
2. CQRS command-side validation commonly uses locally materialized copies of reference data (e.g. customer tier, credit status) with authoritative re-checks for high-value transactions.

## Fast interview answers

### Q1. How is a Command-side Replica different from a Materialized View?

**Answer:** Both are read-only derived copies, but their role differs: a Materialized View serves *query* reads (CQRS read side), while a Command-side Replica serves *validation* inside a command handler to decide whether a write is allowed. Because it influences decisions, its freshness requirements and fail-closed semantics are stricter than a display-oriented view.

### Q2. What happens if the replica is stale when a command arrives?

**Answer:** It depends on the invariant's criticality. For soft checks I proceed with a bounded staleness TTL and log the watermark; for hard invariants I fail closed or perform an authoritative check/reservation against the owning service before committing, then compensate if needed. The key is to decide this explicitly per rule, not discover it in an incident.

### Q3. Does a Command-side Replica violate Database per Service?

**Answer:** No, as long as the replica is a read-only, event/CDC-derived copy owned by the command service — not a direct connection to another service's database. Violations occur when a service connects directly to a neighbor's tables for validation; that couples schemas and availability.

## Mistakes to avoid
- Making command decisions on unbounded-staleness replicas without TTL or authoritative re-check.
- Connecting directly to another service's database instead of replicating via events/CDC.
- Allowing writes to a replica to 'fix' drift.

## 1-minute sign-off checklist
- [ ] Replica derived only via events/CDC; credentials strictly read-only.
- [ ] Invariants classified soft vs hard with validation strategy per class.
- [ ] Freshness watermark SLI, TTL, and fail-closed behavior defined.
- [ ] Drift reconciliation and rebuild procedure in place.
- [ ] Minimal fields replicated with tenant scoping and PII review.
