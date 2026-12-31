# Replication protocols — Principal-Level Engineering Notes

> **Module:** Advanced Distributed Systems Concepts | **Domain:** Consensus internals, leases, vector clocks, CRDTs, TrueTime, causal consistency
> **Audience:** Senior → Staff → Principal Engineer (principal-interview depth)

---

## 1. Executive framing (the 60-second answer)
**Topologies & trade-offs:**
- **Single leader (primary→replicas):** simplest consistency; writes bottleneck on primary; read scale via replicas (with replication lag); failover needs leader election + fencing.
- **Multi-leader / active-active:** write availability in multiple regions; conflict resolution required (last-write-wins, CRDTs, app-specific merge); best when writes are naturally partitioned by user/region (e.g., per-region user ownership).
- **Leaderless (Dynamo-style):** quorum W/R, sloppy quorums, hinted handoff, read repair, vector clocks; high availability under partition, conflict resolution pushed to app.

**Principal-level concerns:**
- **Replication lag is a first-class design constraint:** read-your-writes (route to primary or wait for LSN), monotonic reads (sticky replica), and bounded staleness SLIs. A user updating their profile then seeing old data is a classic lag bug.
- **Sync vs async vs semi-sync:** sync (strong, high latency, blocks on replica failure), async (fast, possible data loss on failover), semi-sync (1 replica ack — common default, e.g., MySQL semi-sync / Postgres `synchronous_commit=remote_write`).
- **Failover correctness:** must *fence* the old primary (STONITH/revocation) before promoting a replica, else split-brain dual writes; verify replica caught up (`GTID`/LSN) before promotion.
- **Logical vs physical replication:** logical (row-level, selective, version-flexible, Debezium/CDC) vs physical WAL block-level (fast, exact, same major version).

**Real data:** Cross-region async replication adds ~50–200ms depending on geography — which is why multi-region *synchronous* consensus (Spanner/Cockroach) is chosen only when correctness justifies the latency budget.

**One-line principle:** Formal distributed-systems primitives: consensus (Raft/Paxos), leases+fencing, vector clocks, CRDTs, TrueTime, causal+ consistency.

## 2. Architecture & data/control flow
```plaintext
Leader(lease N) -> Raft log -> Quorum commit ; Fencing token F(n) ; CRDT/vector-clock merge for AP paths
```
```mermaid
flowchart LR
  N0["Leader(lease N)"]
  N1["Raft log"]
  N0 --> N1
  N2["Quorum commit ; Fencing token F(n) ; CRDT/vector-clock merge for AP paths"]
  N1 --> N2
```

**Where `Replication protocols` sits:** it is a decision point inside *Advanced Distributed Systems Concepts*. Identify the trust boundaries, the state it owns or mutates, the synchronous vs asynchronous edges, and the failure domain it can affect. A principal draw always labels timeouts, retries, idempotency boundaries, and observability hooks.

## 3. Deep mechanics, invariants & trade-off matrix
Split-brain prevention, linearizability vs serializability, conflict-free replication, leader election correctness

Clock uncertainty, lease safety margin, conflict rate, consensus commit latency

| Dimension | Senior-level check | Staff-level check | Principal-level check |
|---|---|---|---|
| Correctness | Does it enforce the stated invariant? | Are compensations/idempotency/reconciliation defined? | Which invariant is non-negotiable globally, and how is it proven under partition? |
| Performance | p95/p99 and throughput measured? | Capacity model + headroom for AZ loss? | Tail-latency/fan-out math, cost curve, and degradation policy? |
| Failure | Timeouts & retries bounded? | Blast radius contained (bulkhead/shedding)? | Metastable-failure & recovery-path analysis practiced in drills? |
| Change | Config externalized? | Backward compatibility + rollout/rollback? | Reversibility, guardrails, and org ownership that sustain it? |

**Alternatives considered:** CP consensus vs AP CRDTs, pessimistic vs optimistic replication. Evaluate each against the stated SLO, failure modes, team maturity, and operational toil rather than popularity.

## 4. Quantitative engineering targets & production data
- Lease safety margin > max clock drift + message delay; fencing tokens monotonic; quorum majority prevents dual leaders.
- Industry references: Ongaro & Ousterhout 'In Search of an Understandable Consensus Algorithm' (Raft, USENIX ATC 2014); Shapiro CRDTs; Google TrueTime.
- Benchmarks (representative production ranges, not universal constants):
  - Cross-AZ RTT ~1–3ms vs cross-region ~30–200ms — placement and replication topology dominate achievable latency.
  - Error budget: 99.9% ≈ 43 min/28d, 99.95% ≈ 21 min/28d, 99.99% ≈ 4.3 min/28d; alert on multi-window burn rate rather than raw thresholds.
  - Retry amplification across a 5-hop chain with 3 retries/hop can reach 3⁵ ≈ 243× — enforce an end-to-end retry budget (≤10% of requests).
  - Observability cost is driven by cardinality: one unnormalized label (e.g., `user_id`, raw URI) can multiply time series by 10⁶–10⁷.

## 5. Failure-mode & cascade analysis
- **Split-brain / dual write / lost event:** leader failover without fencing, or a non-atomic DB+broker write, creates inconsistent state. Use quorum + fencing tokens + outbox/CDC + idempotent consumers.

**Incident walkthrough (apply to `Replication protocols`):** a downstream degradation raises p99 → retries amplify load → thread/connection pools saturate → queues grow → callers time out → health checks flap → traffic concentrates on remaining healthy nodes → metastable failure. The mitigation stack: propagate deadlines, cap concurrency (adaptive limits/bulkheads), break the circuit, shed lowest-priority work, fail fast with a safe fallback, and roll back/flag off while preserving data consistency.

## 6. Observability, SLOs & alerting
- **Golden signals / RED:** traffic (rate), errors (rate/fraction), duration (p50/p95/p99/p99.9), saturation (CPU, memory, connections, queue depth, consumer lag).
- **SLIs tied to user journeys**, measured at the edge/user vantage point; SLO over a rolling 28-day window; error-budget policy governs release pace.
- **Multi-window, multi-burn-rate alerts:** page on fast burn (14.4× over 1h AND 5m), ticket on slow burn (6×/6h, 1×/3d); every page has a runbook and owner.
- **Correlation:** W3C `traceparent` across HTTP/gRPC/brokers; structured JSON logs with `trace_id`, `service`, `version`, `tenant_tier`; exemplars link metric spikes to traces; tail-based sampling keeps 100% of errors/latency outliers.
- Signals specific to `Replication protocols`:
  - `advanced` error rate / success ratio and SLO burn rate
  - `advanced` tail latency (p95/p99) and saturation/queue depth
  - `advanced` reconciliation lag, stale-read age, and retry/shedding counters

## 7. Security, compliance & threat model (STRIDE)
- **Trust boundaries** for `Replication protocols`: client→gateway, gateway→service, service→DB/broker, service→3rd party, CI/CD & admin plane. Verify authN, authZ, and encryption at *each*.
- **Spoofing / elevation:** mTLS + SPIFFE workload identity, OIDC/JWT with issuer+audience checks, RBAC/ABAC + permission boundaries/SCPs, deny by default.
- **Tampering / repudiation:** TLS integrity, signed artifacts (cosign/Sigstore), immutable audit logs with actor identity and timestamps.
- **Information disclosure:** encryption in transit/at rest, KMS rotation, least-privilege secrets (Vault/dynamic creds), PII redaction in logs/traces, prompt/data isolation for AI paths.
- **DoS:** authN/quota/rate limiting, concurrency caps, load shedding; supply-chain controls (SBOM, pinned digests, OPA/Kyverno admission).

## 8. Real-world case studies & reference systems
1. **Advanced Distributed Systems Concepts at scale:** Ongaro & Ousterhout 'In Search of an Understandable Consensus Algorithm' (Raft, USENIX ATC 2014); Shapiro CRDTs; Google TrueTime describe how large organizations operationalize these ideas. Production systems pair a *low-latency path* with an *authoritative reconciliation path* (e.g., real-time fraud alert + nightly ledger reconciliation), so a fast approximation never corrupts money.
2. **Applied to `Replication protocols`:** teams that succeed begin with a reversible, observable implementation behind a feature flag, validate with shadow traffic or a 1% canary against SLO guardrails, and only then ramp — while tracking unit economics and operational toil.
3. **Failure lesson:** the most expensive outages come from *interaction effects* (retry storms, shared DBs, mass expiry, bad config rollout, missing fencing), not from any single component — which is why principal design focuses on coupling and failure domains.

## 9. Principal-level interview questions & model answers

### Q1. Principal-level: How would you design Replication protocols for a system handling 100k RPS across 3 regions with a 99.95% SLO, and what would you *not* do?
**Model answer:** Start from requirements, not technology. Decompose the SLO into an error budget and a latency budget; identify the user-visible invariants that must never be violated. For Replication protocols, apply Consensus internals, leases, vector clocks, CRDTs, TrueTime, causal consistency. Choose the simplest mechanism that meets the SLO (avoid CP consensus vs AP CRDTs, pessimistic vs optimistic replication complexity until measured need), define failure behavior explicitly (timeouts, bounded retries, idempotency, fallback), and design reversibility (feature flags, expand/contract schema, canary). Quantify capacity with Little's Law, plan for one AZ/region failure, and specify the SLIs/alerts/runbooks before shipping. Explicitly call out alternatives and *why* you rejected them — principal interviews test judgment and trade-off articulation, not feature lists.

### Q2. An incident occurs where Replication protocols is suspected after a dependency slowdown. Walk me through your diagnosis and mitigation order.
**Model answer:** Mitigate user impact first, diagnose second: check SLO burn and user-facing SLIs, then rollback/flag-off/shed/failover to stop the bleeding. Only then reconstruct the timeline with correlated logs, metrics, and traces (trace_id across hops), checking queueing/saturation, retry amplification, and config/deploy changes. Distinguish symptom from cause; verify recovery against the SLI, reconcile any data (sagas/backlogs), and drive a blameless postmortem with owned action items. Emphasize what telemetry you needed *before* the incident so it's a 5-minute diagnosis, not a 2-hour hunt.

### Q3. What are the most costly anti-patterns around Replication protocols you've seen in production, and how do you prevent them at an organizational level?
**Model answer:** Common failure classes: (1) treating Replication protocols as a silver bullet and applying it without measuring the bottleneck, (2) missing timeouts/observability/idempotency, (3) unbounded queues or retries creating metastable overload, (4) config/schema drift breaking compatibility, (5) no rollback/reversibility. Prevention is structural: automated policy-as-code guardrails in CI/admission, golden paths via the platform, ADRs recording context/consequences, error-budget policy, and load/chaos tests in pre-prod. A principal engineer fixes the *system that produces the mistake*, not just the individual bug.

### Q4. How do you decide between the main alternatives in Advanced Distributed Systems Concepts — e.g. CP consensus vs AP CRDTs, pessimistic vs optimistic replication — for a greenfield vs a mature system?
**Model answer:** State the decision criteria explicitly: consistency/availability requirements, latency budget, scale trajectory, team size and cognitive load, operational maturity, and cost. For greenfield, bias to the simplest reversible choice (often a modular monolith + outbox before full distribution); for mature scale, introduce complexity incrementally where metrics prove the need. Quantify trade-offs (p99 latency, error budget impact, operational toil, $/transaction), define reversal criteria, and record the decision in an ADR. There is no universally correct answer — defend the assumptions.

## 10. Anti-patterns & "when NOT to use"
- Applying `Replication protocols` to satisfy a resume/buzzword rather than a measured requirement; complexity without an SLO/scale justification.
- Confusing availability with correctness; choosing AP where strong invariants are required (or CP where user availability dominates).
- Treating documentation, dashboards, or a one-time design review as a substitute for automated guardrails and practiced rollback.
- Centralizing everything (bottleneck, slow delivery) or decentralizing everything (unowned duplication, incoherent data) — the right boundary follows domain + team ownership.

## 11. Decision checklist (staff/principal sign-off)
- [ ] User-visible invariant and SLO/SLI defined *before* choosing `Replication protocols`.
- [ ] Alternatives (CP consensus vs AP CRDTs, pessimistic vs optimistic replication) explicitly compared with quantified trade-offs.
- [ ] Failure behavior: timeouts, bounded retries + jitter, idempotency, bulkhead/shading, fallback, rollback.
- [ ] Consistency/freshness contract and reconciliation path defined.
- [ ] Capacity model (Little's Law, fan-out, headroom for AZ/region loss) and load/chaos tests planned.
- [ ] Observability (RED/USE, SLO burn alerts, traces+logs correlation, cardinality caps) and runbook ready.
- [ ] Threat model (STRIDE), least-privilege identities, secrets rotation, supply-chain checks done.
- [ ] Reversible rollout (flags, expand/contract schema, canary/shadow) and error-budget policy agreed.
- [ ] Ownership (single team) and ADR recorded with context, consequences, and reversal criteria.

---
*Principal takeaway: interviews at staff/principal level test whether you can frame `Replication protocols` as a set of explicit trade-offs under constraints (SLO, scale, failure, security, cost, team), defend what you deliberately *didn't* build, and describe how you'd operate and evolve it in production.*
