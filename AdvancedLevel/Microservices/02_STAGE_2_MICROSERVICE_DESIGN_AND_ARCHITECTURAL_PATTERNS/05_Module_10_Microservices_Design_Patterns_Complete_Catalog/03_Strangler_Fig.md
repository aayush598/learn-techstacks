# Strangler Fig — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Incrementally replace a legacy monolith by routing one capability at a time through an intercepting proxy to new services until the monolith is fully strangled.

## Plain-English explanation (read this first)
Imagine a huge old application that everyone depends on. You cannot switch it off for a year to rewrite it. So you put a smart switch (a router/proxy) in front. At first every request goes to the old app. Then you rebuild one small slice, say 'orders', as a new service and point only `/orders` traffic to it. You repeat slice by slice until nothing goes to the old app and you delete it. The hard part is data: while both systems run, only one of them may change a given record, or the two copies silently drift apart.

## How it works — step by step
1. Put an interception router in front of the legacy system (no behavior change yet).
2. Pick one capability slice and replicate its legacy data to the new service via CDC/events.
3. Shadow or compare reads to prove the new path returns the same answers.
4. Fence legacy writes for that slice, make the new service the single writer, and switch traffic.
5. Reconcile both stores for a defined window, then delete the legacy code and tables.

## Picture
```plaintext
Before:  Client -> [Legacy Monolith + Legacy DB]

During:  Client -> [Routing / Interception Layer]
                       |-- /orders/*  -> [New Order Service + own DB]
                       |-- /*         -> [Legacy Monolith + Legacy DB]
                     Sync: legacy -> new via events / CDC / reconciliation

After:   Client -> [New Services ...]   (Legacy + proxy removed)
```
```mermaid
flowchart LR
  C[Client] --> R[Interception Router]
  R -->|migrated routes| N[New Service + Own DB]
  R -->|remaining routes| L[Legacy Monolith + Legacy DB]
  L -->|CDC / events| N
  N -->|reconciliation| L
```

## Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Interception router | The proxy that decides old path vs new path per request. |
| Slice | One capability migrated at a time. |
| Shadow traffic | Copy real requests to the new path but ignore its reply. |
| Fencing token | A number that lets the store reject stale writers. |
| CDC | Change Data Capture: streaming database row changes. |
| Reconciliation | Comparing source and target data until drift is zero. |
| Expand/contract | Add new schema first, switch, then remove old schema. |
| Decommission | Actually deleting the legacy path on the slice's deadline. |
| Dual writer | Two systems accepting writes — dangerous without fencing. |

## Quick comparison

| Strategy | Strangler Fig | Big-bang rewrite | Principal call |
|---|---|---|---|
| Risk | Incremental, reversible per slice | All-or-nothing cutover | Strangler for live systems with real data |
| Duration | Months, parallel running cost | Long freeze then cliff | Budget dual-run cost explicitly |
| Data integrity | Cutover + reconciliation per slice | One massive migration | Slice-by-slice is far easier to reconcile |
| When rewrite wins | Too many coupled legacy invariants | Small, greenfield, no users | Use rewrite only when the monolith is beyond incremental repair |

## Rules you must not break
- At every instant, each entity has exactly one authoritative writer.
- Any slice can be rolled back to the legacy path without data loss for the affected cohort.
- Routing rules and legacy dependencies are removed as each slice completes, not deferred indefinitely.

## Numbers and limits to remember
- Typical slice cadence for a 20-person platform team: 1 production capability every 2-6 weeks, including parity testing and decommission.
- Gate criteria for ramping traffic: parity mismatch rate = 0 on shadow traffic over >=24h, new-path p99 within 10% of legacy, error budget burn <1x.
- Router overhead target: <1-2ms p99 added latency (Envoy/NGINX/L7 proxy), with connection pooling so the proxy does not become a bottleneck.
- Rollback objective: <5 minutes by flipping a routing rule/feature flag — requires the legacy path to remain warmed and deployed until decommission.

## What breaks in production (and the fix)
- **Dual writers diverging:** Both legacy and new service accept writes during a long transition; without fencing, out-of-order updates overwrite each other and create silent data corruption. *Fix:* Designate one writer per entity at all times; use CDC to replicate to readers, and fencing tokens to reject stale writers.
- **Infinite parallel run:** Every migrated slice leaves the legacy endpoint alive 'just in case'; operational cost doubles and no migration benefit is realized. *Fix:* Set a hard decommission date per slice and make removal part of the slice's definition of done.
- **Router becomes a monolith:** Business rules accumulate in the interception layer to translate between legacy and new contracts, turning the proxy into a coupled orchestrator. *Fix:* Keep the router limited to routing, auth passthrough, and observability; put semantic translation in an Anti-Corruption Layer.

## What to measure
- route_split_by_slice and per-route p99/error-rate comparison between legacy and new paths.
- shadow_parity_mismatch_count (field-level diff of responses between old and new implementations).
- reconciliation_lag and drift_count between legacy and migrated data stores.
- legacy_dependency_count and traffic_percentage_remaining on the monolith — the migration progress SLI.

## Security and privacy in plain words
- The interception layer enforces the same authN/authZ on both paths; a gap here lets migrated routes bypass legacy authorization checks.
- During dual-running, data exists in two stores — both need encryption, access controls, and consistent PII handling, and the old store must be decommissioned per retention policy.

## Real-world examples
1. The pattern was formalized by Martin Fowler (Thoughtworks) from real monolith migrations; early well-known adopters included ANZ and Sky, who used an interception layer to incrementally carve out capabilities.
2. A typical e-commerce migration extracts 'catalog browsing' first (read-heavy, easy to shadow-verify), then 'checkout' (write-heavy, needs careful cutover), leaving 'legacy orders reporting' as the final slice to strangle.

## Fast interview answers

### Q1. How do you handle writes during a Strangler migration of a write-heavy domain?

**Answer:** I avoid dual authoritative writers. First replicate legacy writes to the new store via CDC and run the new service read-only to prove parity. At cutover, I fence the legacy writer for that entity (a flag or routing rule checked in the transaction), switch the authoritative write path to the new service, and keep a reconciliation job comparing both stores for a defined window before deleting legacy columns. Idempotency keys and fencing tokens protect in-flight requests during the flip.

### Q2. What is the difference between traffic mirroring/shadowing and canary release in this migration?

**Answer:** Shadowing copies requests to the new path but discards its response; it tests read correctness and latency with zero user risk, but cannot validate write semantics. A canary sends real user traffic to the new path and measures user-facing SLIs. In a Strangler migration I shadow first for parity, then canary by cohort for real writes, with a one-click rollback route.

### Q3. When would you abandon Strangler Fig and do a rewrite?

**Answer:** When the monolith's data model is so entangled that no capability can be fenced without rewriting most tables, when the platform is end-of-life with no team able to operate it, or when the business needs a fundamentally different model that cannot be reached incrementally. Even then I keep a strangler-style interception layer so the cutover is staged and reversible rather than a single flag day.

## Mistakes to avoid
- Starting the migration by writing new services without an interception/routing strategy — nothing gets decommissioned.
- Long-term dual writes with no fencing or reconciliation, producing irreversible data drift.
- Putting business translation logic in the proxy, which becomes an untested, unowned coupling point.

## 1-minute sign-off checklist
- [ ] Interception layer supports per-slice routing by capability/cohort with <2ms p99 overhead.
- [ ] Per-slice data cutover plan with a single authoritative writer and fencing tokens.
- [ ] Shadow parity and reconciliation checks defined before the first cutover.
- [ ] Rollback (<5 min) tested for each slice before ramp.
- [ ] Decommission owner and date recorded so legacy paths actually disappear.
