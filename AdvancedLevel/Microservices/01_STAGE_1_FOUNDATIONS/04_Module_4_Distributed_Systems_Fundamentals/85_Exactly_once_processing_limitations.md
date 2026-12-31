# Exactly once processing limitations — Principal-Level Engineering Notes

> **Module:** Distributed Systems Fundamentals | **Domain:** Partial failure, time/ordering, CAP/PACELC, consistency models, quorum math
> **Audience:** Senior → Staff → Principal Engineer (principal-interview depth)

---

## 1. Executive framing (the 60-second answer)
**Principal-level reality check:** "Exactly-once" is a *bounded claim*, not a universal property. Flink achieves exactly-once *state* via aligned checkpoints + two-phase-commit sinks (Kafka transactions, JDBC idempotent upserts) — but only for the Flink-managed pipeline. External non-transactional side effects (sending an email, calling a payment API) cannot be exactly-once; they require idempotency keys and dedup at the receiver. End-to-end exactly-once across an entire heterogeneous architecture is generally a myth.

**Mechanisms compared:**
- **At-least-once + idempotent consumer:** most pragmatic. Persist `(source, offset/message_id)` with a unique constraint in the same DB transaction as the business effect; skip duplicates. Cheap, debuggable, works with any sink.
- **Kafka transactions:** `initTransactions / beginTransaction / sendOffsetsToTransaction / commitTransaction` gives atomic consume-transform-produce and consumer offset commit; adds coordinator overhead and transaction timeouts (`transaction.timeout.ms`).
- **Chandy-Lamport / aligned checkpoints:** barriers align across inputs to capture a consistent global state snapshot; *unaligned checkpoints* avoid backpressure-induced checkpoint timeouts by in-flight buffering under load.

**Cost/latency trade-off:** Exactly-once adds coordination, checkpoint storage I/O (often 10–30% throughput overhead plus object-store writes), and recovery complexity. Many teams deliberately choose at-least-once + idempotency for high-volume telemetry where a rare duplicate is acceptable, reserving exactly-once for financial ledgers.

**One-line principle:** Partial failure + no global clock + messages can be lost/reordered/duplicated; FLP impossibility means consensus cannot be both safe and live under async + crash.

## 2. Architecture & data/control flow
```plaintext
Replica A <--Raft/WAL--> Replica B <--Raft/WAL--> Replica C ; Quorum W+R>N ; Fencing token guards leader
```
```mermaid
flowchart LR
  N0["Replica A <--Raft/WAL-"]
  N1["Replica B <--Raft/WAL-"]
  N0 --> N1
  N2["Replica C ; Quorum W+R>N ; Fencing token guards leader"]
  N1 --> N2
```

**Where `Exactly once processing limitations` sits:** it is a decision point inside *Distributed Systems Fundamentals*. Identify the trust boundaries, the state it owns or mutates, the synchronous vs asynchronous edges, and the failure domain it can affect. A principal draw always labels timeouts, retries, idempotency boundaries, and observability hooks.

## 3. Deep mechanics, invariants & trade-off matrix
CAP/PACELC, linearizability vs sequential/causal/eventual, quorum (W+R>N), Lamport/vector clocks, TrueTime, leader leases + fencing

Consistency violation rate, stale-read age, quorum latency, partition detection

| Dimension | Senior-level check | Staff-level check | Principal-level check |
|---|---|---|---|
| Correctness | Does it enforce the stated invariant? | Are compensations/idempotency/reconciliation defined? | Which invariant is non-negotiable globally, and how is it proven under partition? |
| Performance | p95/p99 and throughput measured? | Capacity model + headroom for AZ loss? | Tail-latency/fan-out math, cost curve, and degradation policy? |
| Failure | Timeouts & retries bounded? | Blast radius contained (bulkhead/shedding)? | Metastable-failure & recovery-path analysis practiced in drills? |
| Change | Config externalized? | Backward compatibility + rollout/rollback? | Reversibility, guardrails, and org ownership that sustain it? |

**Alternatives considered:** CP vs AP, sync vs async replication, pessimistic vs optimistic concurrency. Evaluate each against the stated SLO, failure modes, team maturity, and operational toil rather than popularity.

## 4. Quantitative engineering targets & production data
- Quorum W+R>N; majority = floor(N/2)+1 (3→2, 5→3); clock uncertainty bounds commit-wait in TrueTime systems.
- Industry references: Gilbert-Lynch (CAP); Herlihy & Wing (linearizability); Brewer's CAP/PACELC; Kleppmann 'Designing Data-Intensive Applications' (Ch. 5-9).
- Benchmarks (representative production ranges, not universal constants):
  - Cross-AZ RTT ~1–3ms vs cross-region ~30–200ms — placement and replication topology dominate achievable latency.
  - Error budget: 99.9% ≈ 43 min/28d, 99.95% ≈ 21 min/28d, 99.99% ≈ 4.3 min/28d; alert on multi-window burn rate rather than raw thresholds.
  - Retry amplification across a 5-hop chain with 3 retries/hop can reach 3⁵ ≈ 243× — enforce an end-to-end retry budget (≤10% of requests).
  - Observability cost is driven by cardinality: one unnormalized label (e.g., `user_id`, raw URI) can multiply time series by 10⁶–10⁷.

## 5. Failure-mode & cascade analysis
- **Dependency degradation cascade:** a slow/failing downstream exhausts caller threads/connections; break the chain with timeouts, concurrency caps, circuit breakers, and fallbacks.
- **Config/schema drift & mixed versions:** deployments and rolling upgrades create incompatible states; enforce backward compatibility, contract tests, and automated drift detection.
- **Silent correctness failure:** HTTP 200 with wrong/stale data (common in async/derived systems); track freshness/staleness SLIs and reconcile against source of truth.

**Incident walkthrough (apply to `Exactly once processing limitations`):** a downstream degradation raises p99 → retries amplify load → thread/connection pools saturate → queues grow → callers time out → health checks flap → traffic concentrates on remaining healthy nodes → metastable failure. The mitigation stack: propagate deadlines, cap concurrency (adaptive limits/bulkheads), break the circuit, shed lowest-priority work, fail fast with a safe fallback, and roll back/flag off while preserving data consistency.

## 6. Observability, SLOs & alerting
- **Golden signals / RED:** traffic (rate), errors (rate/fraction), duration (p50/p95/p99/p99.9), saturation (CPU, memory, connections, queue depth, consumer lag).
- **SLIs tied to user journeys**, measured at the edge/user vantage point; SLO over a rolling 28-day window; error-budget policy governs release pace.
- **Multi-window, multi-burn-rate alerts:** page on fast burn (14.4× over 1h AND 5m), ticket on slow burn (6×/6h, 1×/3d); every page has a runbook and owner.
- **Correlation:** W3C `traceparent` across HTTP/gRPC/brokers; structured JSON logs with `trace_id`, `service`, `version`, `tenant_tier`; exemplars link metric spikes to traces; tail-based sampling keeps 100% of errors/latency outliers.
- Signals specific to `Exactly once processing limitations`:
  - `distributed` error rate / success ratio and SLO burn rate
  - `distributed` tail latency (p95/p99) and saturation/queue depth
  - `distributed` reconciliation lag, stale-read age, and retry/shedding counters

## 7. Security, compliance & threat model (STRIDE)
- **Trust boundaries** for `Exactly once processing limitations`: client→gateway, gateway→service, service→DB/broker, service→3rd party, CI/CD & admin plane. Verify authN, authZ, and encryption at *each*.
- **Spoofing / elevation:** mTLS + SPIFFE workload identity, OIDC/JWT with issuer+audience checks, RBAC/ABAC + permission boundaries/SCPs, deny by default.
- **Tampering / repudiation:** TLS integrity, signed artifacts (cosign/Sigstore), immutable audit logs with actor identity and timestamps.
- **Information disclosure:** encryption in transit/at rest, KMS rotation, least-privilege secrets (Vault/dynamic creds), PII redaction in logs/traces, prompt/data isolation for AI paths.
- **DoS:** authN/quota/rate limiting, concurrency caps, load shedding; supply-chain controls (SBOM, pinned digests, OPA/Kyverno admission).

## 8. Real-world case studies & reference systems
1. **Distributed Systems Fundamentals at scale:** Gilbert-Lynch (CAP); Herlihy & Wing (linearizability); Brewer's CAP/PACELC; Kleppmann 'Designing Data-Intensive Applications' (Ch. 5-9) describe how large organizations operationalize these ideas. Production systems pair a *low-latency path* with an *authoritative reconciliation path* (e.g., real-time fraud alert + nightly ledger reconciliation), so a fast approximation never corrupts money.
2. **Applied to `Exactly once processing limitations`:** teams that succeed begin with a reversible, observable implementation behind a feature flag, validate with shadow traffic or a 1% canary against SLO guardrails, and only then ramp — while tracking unit economics and operational toil.
3. **Failure lesson:** the most expensive outages come from *interaction effects* (retry storms, shared DBs, mass expiry, bad config rollout, missing fencing), not from any single component — which is why principal design focuses on coupling and failure domains.

## 9. Principal-level interview questions & model answers

### Q1. Principal-level: How would you design Exactly once processing limitations for a system handling 100k RPS across 3 regions with a 99.95% SLO, and what would you *not* do?
**Model answer:** Start from requirements, not technology. Decompose the SLO into an error budget and a latency budget; identify the user-visible invariants that must never be violated. For Exactly once processing limitations, apply Partial failure, time/ordering, CAP/PACELC, consistency models, quorum math. Choose the simplest mechanism that meets the SLO (avoid CP vs AP, sync vs async replication, pessimistic vs optimistic concurrency complexity until measured need), define failure behavior explicitly (timeouts, bounded retries, idempotency, fallback), and design reversibility (feature flags, expand/contract schema, canary). Quantify capacity with Little's Law, plan for one AZ/region failure, and specify the SLIs/alerts/runbooks before shipping. Explicitly call out alternatives and *why* you rejected them — principal interviews test judgment and trade-off articulation, not feature lists.

### Q2. An incident occurs where Exactly once processing limitations is suspected after a dependency slowdown. Walk me through your diagnosis and mitigation order.
**Model answer:** Mitigate user impact first, diagnose second: check SLO burn and user-facing SLIs, then rollback/flag-off/shed/failover to stop the bleeding. Only then reconstruct the timeline with correlated logs, metrics, and traces (trace_id across hops), checking queueing/saturation, retry amplification, and config/deploy changes. Distinguish symptom from cause; verify recovery against the SLI, reconcile any data (sagas/backlogs), and drive a blameless postmortem with owned action items. Emphasize what telemetry you needed *before* the incident so it's a 5-minute diagnosis, not a 2-hour hunt.

### Q3. What are the most costly anti-patterns around Exactly once processing limitations you've seen in production, and how do you prevent them at an organizational level?
**Model answer:** Common failure classes: (1) treating Exactly once processing limitations as a silver bullet and applying it without measuring the bottleneck, (2) missing timeouts/observability/idempotency, (3) unbounded queues or retries creating metastable overload, (4) config/schema drift breaking compatibility, (5) no rollback/reversibility. Prevention is structural: automated policy-as-code guardrails in CI/admission, golden paths via the platform, ADRs recording context/consequences, error-budget policy, and load/chaos tests in pre-prod. A principal engineer fixes the *system that produces the mistake*, not just the individual bug.

### Q4. How do you decide between the main alternatives in Distributed Systems Fundamentals — e.g. CP vs AP, sync vs async replication, pessimistic vs optimistic concurrency — for a greenfield vs a mature system?
**Model answer:** State the decision criteria explicitly: consistency/availability requirements, latency budget, scale trajectory, team size and cognitive load, operational maturity, and cost. For greenfield, bias to the simplest reversible choice (often a modular monolith + outbox before full distribution); for mature scale, introduce complexity incrementally where metrics prove the need. Quantify trade-offs (p99 latency, error budget impact, operational toil, $/transaction), define reversal criteria, and record the decision in an ADR. There is no universally correct answer — defend the assumptions.

## 10. Anti-patterns & "when NOT to use"
- Applying `Exactly once processing limitations` to satisfy a resume/buzzword rather than a measured requirement; complexity without an SLO/scale justification.
- Confusing availability with correctness; choosing AP where strong invariants are required (or CP where user availability dominates).
- Treating documentation, dashboards, or a one-time design review as a substitute for automated guardrails and practiced rollback.
- Centralizing everything (bottleneck, slow delivery) or decentralizing everything (unowned duplication, incoherent data) — the right boundary follows domain + team ownership.

## 11. Decision checklist (staff/principal sign-off)
- [ ] User-visible invariant and SLO/SLI defined *before* choosing `Exactly once processing limitations`.
- [ ] Alternatives (CP vs AP, sync vs async replication, pessimistic vs optimistic concurrency) explicitly compared with quantified trade-offs.
- [ ] Failure behavior: timeouts, bounded retries + jitter, idempotency, bulkhead/shading, fallback, rollback.
- [ ] Consistency/freshness contract and reconciliation path defined.
- [ ] Capacity model (Little's Law, fan-out, headroom for AZ/region loss) and load/chaos tests planned.
- [ ] Observability (RED/USE, SLO burn alerts, traces+logs correlation, cardinality caps) and runbook ready.
- [ ] Threat model (STRIDE), least-privilege identities, secrets rotation, supply-chain checks done.
- [ ] Reversible rollout (flags, expand/contract schema, canary/shadow) and error-budget policy agreed.
- [ ] Ownership (single team) and ADR recorded with context, consequences, and reversal criteria.

---
*Principal takeaway: interviews at staff/principal level test whether you can frame `Exactly once processing limitations` as a set of explicit trade-offs under constraints (SLO, scale, failure, security, cost, team), defend what you deliberately *didn't* build, and describe how you'd operate and evolve it in production.*
