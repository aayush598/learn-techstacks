# Circuit Breaker — Principal-Level Engineering Notes

> **Module:** Microservices Design Patterns Complete Catalog | **Domain:** Pattern trade-off matrix, composition, failure/isolation/deployment/observability patterns
> **Audience:** Senior → Staff → Principal Engineer (principal-interview depth)

---

## 1. Executive framing (the 60-second answer)
**Mechanics (beyond the 3 states):** Production breakers track outcomes in a sliding window that is either *count-based* (last N calls) or *time-based* (last T seconds) and trip on failure *ratio*, not raw count — a low-volume service must not trip on a single 500. Two thresholds matter: `failureRateThreshold` and `minimumNumberOfCalls` (warm-up guard). Half-open must allow only a bounded number of trial requests to avoid a recovery-time stampede; some implementations (Resilience4j) distribute half-open probes atomically across instances.

**Principal-level design concerns:**
- **Global vs local state:** Local per-instance breakers react fast but can create partitioned shedding; a shared Redis-backed breaker gives global accuracy but adds a dependency to your resilience mechanism (a classic recursive failure). Netflix Hystrix deliberately kept breakers local.
- **What counts as a failure:** HTTP 500/503, timeouts, connection refused, and exceeded latency budget should be configurable; business errors (422 validation) must never trip the breaker.
- **Fallback correctness:** A fallback must be idempotent, bounded, and never mask a data-integrity bug. Returning stale cached data requires an explicit freshness contract and a UI indicator.
- **Interaction with retries:** Retries inside the caller amplify load before the breaker sees the aggregate. Measure the *compound* amplification factor: `(1 + retries) × callers × breaker half-open probes`.
- **Observability:** Emit state-transition events, `state` gauge, `failure_rate`, `not_permitted_calls`, and `slow_calls`; page on state→OPEN sustained, not on a single transition.

**Real production data:** Netflix reported Hystrix protecting tens of billions of dependency calls/day; teams commonly set `waitDurationInOpenState=5–30s`, `slidingWindowSize=20–100`, `minimumNumberOfCalls=10–20`, `failureRateThreshold=50%`. Misconfigured breakers (too-sensitive thresholds, no warm-up) cause flapping — the dominant real-world incident mode.

**One-line principle:** Pattern selection is trade-off driven: each pattern solves a specific failure/scale problem and introduces a specific cost.

## 2. Architecture & data/control flow
```plaintext
Request -> Gateway -> [Resilience: Breaker/Bulkhead/Retry] -> [Data: Outbox/Saga/CQRS] -> [Ops: Metrics/Traces]
```
```mermaid
flowchart LR
  N0["Request"]
  N1["Gateway"]
  N0 --> N1
  N2["(Resilience: Breaker/Bulkhead/Retry)"]
  N1 --> N2
  N3["(Data: Outbox/Saga/CQRS)"]
  N2 --> N3
  N4["(Ops: Metrics/Traces)"]
  N3 --> N4
```

**Where `Circuit Breaker` sits:** it is a decision point inside *Microservices Design Patterns Complete Catalog*. Identify the trust boundaries, the state it owns or mutates, the synchronous vs asynchronous edges, and the failure domain it can affect. A principal draw always labels timeouts, retries, idempotency boundaries, and observability hooks.

## 3. Deep mechanics, invariants & trade-off matrix
Grouped catalog: decomposition, integration, data, resilience, deployment, observability; combine deliberately (outbox+CDC+saga)

Pattern coverage vs operational overhead; incident rate by pattern misuse

| Dimension | Senior-level check | Staff-level check | Principal-level check |
|---|---|---|---|
| Correctness | Does it enforce the stated invariant? | Are compensations/idempotency/reconciliation defined? | Which invariant is non-negotiable globally, and how is it proven under partition? |
| Performance | p95/p99 and throughput measured? | Capacity model + headroom for AZ loss? | Tail-latency/fan-out math, cost curve, and degradation policy? |
| Failure | Timeouts & retries bounded? | Blast radius contained (bulkhead/shedding)? | Metastable-failure & recovery-path analysis practiced in drills? |
| Change | Config externalized? | Backward compatibility + rollout/rollback? | Reversibility, guardrails, and org ownership that sustain it? |

**Alternatives considered:** When to apply vs avoid each pattern. Evaluate each against the stated SLO, failure modes, team maturity, and operational toil rather than popularity.

## 4. Quantitative engineering targets & production data
- Every pattern has a documented failure mode and rollback; combine outbox+CDC+saga rather than 2PC across services.
- Industry references: Chris Richardson 'Microservices Patterns' catalog; Fowler Patterns of Enterprise Application Architecture.
- Benchmarks (representative production ranges, not universal constants):
  - Cross-AZ RTT ~1–3ms vs cross-region ~30–200ms — placement and replication topology dominate achievable latency.
  - Error budget: 99.9% ≈ 43 min/28d, 99.95% ≈ 21 min/28d, 99.99% ≈ 4.3 min/28d; alert on multi-window burn rate rather than raw thresholds.
  - Retry amplification across a 5-hop chain with 3 retries/hop can reach 3⁵ ≈ 243× — enforce an end-to-end retry budget (≤10% of requests).
  - Observability cost is driven by cardinality: one unnormalized label (e.g., `user_id`, raw URI) can multiply time series by 10⁶–10⁷.

## 5. Failure-mode & cascade analysis
- **Dependency degradation cascade:** a slow/failing downstream exhausts caller threads/connections; break the chain with timeouts, concurrency caps, circuit breakers, and fallbacks.
- **Config/schema drift & mixed versions:** deployments and rolling upgrades create incompatible states; enforce backward compatibility, contract tests, and automated drift detection.
- **Silent correctness failure:** HTTP 200 with wrong/stale data (common in async/derived systems); track freshness/staleness SLIs and reconcile against source of truth.

**Incident walkthrough (apply to `Circuit Breaker`):** a downstream degradation raises p99 → retries amplify load → thread/connection pools saturate → queues grow → callers time out → health checks flap → traffic concentrates on remaining healthy nodes → metastable failure. The mitigation stack: propagate deadlines, cap concurrency (adaptive limits/bulkheads), break the circuit, shed lowest-priority work, fail fast with a safe fallback, and roll back/flag off while preserving data consistency.

## 6. Observability, SLOs & alerting
- **Golden signals / RED:** traffic (rate), errors (rate/fraction), duration (p50/p95/p99/p99.9), saturation (CPU, memory, connections, queue depth, consumer lag).
- **SLIs tied to user journeys**, measured at the edge/user vantage point; SLO over a rolling 28-day window; error-budget policy governs release pace.
- **Multi-window, multi-burn-rate alerts:** page on fast burn (14.4× over 1h AND 5m), ticket on slow burn (6×/6h, 1×/3d); every page has a runbook and owner.
- **Correlation:** W3C `traceparent` across HTTP/gRPC/brokers; structured JSON logs with `trace_id`, `service`, `version`, `tenant_tier`; exemplars link metric spikes to traces; tail-based sampling keeps 100% of errors/latency outliers.
- Signals specific to `Circuit Breaker`:
  - `patterns` error rate / success ratio and SLO burn rate
  - `patterns` tail latency (p95/p99) and saturation/queue depth
  - `patterns` reconciliation lag, stale-read age, and retry/shedding counters

## 7. Security, compliance & threat model (STRIDE)
- **Trust boundaries** for `Circuit Breaker`: client→gateway, gateway→service, service→DB/broker, service→3rd party, CI/CD & admin plane. Verify authN, authZ, and encryption at *each*.
- **Spoofing / elevation:** mTLS + SPIFFE workload identity, OIDC/JWT with issuer+audience checks, RBAC/ABAC + permission boundaries/SCPs, deny by default.
- **Tampering / repudiation:** TLS integrity, signed artifacts (cosign/Sigstore), immutable audit logs with actor identity and timestamps.
- **Information disclosure:** encryption in transit/at rest, KMS rotation, least-privilege secrets (Vault/dynamic creds), PII redaction in logs/traces, prompt/data isolation for AI paths.
- **DoS:** authN/quota/rate limiting, concurrency caps, load shedding; supply-chain controls (SBOM, pinned digests, OPA/Kyverno admission).

## 8. Real-world case studies & reference systems
1. **Microservices Design Patterns Complete Catalog at scale:** Chris Richardson 'Microservices Patterns' catalog; Fowler Patterns of Enterprise Application Architecture describe how large organizations operationalize these ideas. Production systems pair a *low-latency path* with an *authoritative reconciliation path* (e.g., real-time fraud alert + nightly ledger reconciliation), so a fast approximation never corrupts money.
2. **Applied to `Circuit Breaker`:** teams that succeed begin with a reversible, observable implementation behind a feature flag, validate with shadow traffic or a 1% canary against SLO guardrails, and only then ramp — while tracking unit economics and operational toil.
3. **Failure lesson:** the most expensive outages come from *interaction effects* (retry storms, shared DBs, mass expiry, bad config rollout, missing fencing), not from any single component — which is why principal design focuses on coupling and failure domains.

## 9. Principal-level interview questions & model answers

### Q1. Principal-level: How would you design Circuit Breaker for a system handling 100k RPS across 3 regions with a 99.95% SLO, and what would you *not* do?
**Model answer:** Start from requirements, not technology. Decompose the SLO into an error budget and a latency budget; identify the user-visible invariants that must never be violated. For Circuit Breaker, apply Pattern trade-off matrix, composition, failure/isolation/deployment/observability patterns. Choose the simplest mechanism that meets the SLO (avoid When to apply vs avoid each pattern complexity until measured need), define failure behavior explicitly (timeouts, bounded retries, idempotency, fallback), and design reversibility (feature flags, expand/contract schema, canary). Quantify capacity with Little's Law, plan for one AZ/region failure, and specify the SLIs/alerts/runbooks before shipping. Explicitly call out alternatives and *why* you rejected them — principal interviews test judgment and trade-off articulation, not feature lists.

### Q2. An incident occurs where Circuit Breaker is suspected after a dependency slowdown. Walk me through your diagnosis and mitigation order.
**Model answer:** Mitigate user impact first, diagnose second: check SLO burn and user-facing SLIs, then rollback/flag-off/shed/failover to stop the bleeding. Only then reconstruct the timeline with correlated logs, metrics, and traces (trace_id across hops), checking queueing/saturation, retry amplification, and config/deploy changes. Distinguish symptom from cause; verify recovery against the SLI, reconcile any data (sagas/backlogs), and drive a blameless postmortem with owned action items. Emphasize what telemetry you needed *before* the incident so it's a 5-minute diagnosis, not a 2-hour hunt.

### Q3. What are the most costly anti-patterns around Circuit Breaker you've seen in production, and how do you prevent them at an organizational level?
**Model answer:** Common failure classes: (1) treating Circuit Breaker as a silver bullet and applying it without measuring the bottleneck, (2) missing timeouts/observability/idempotency, (3) unbounded queues or retries creating metastable overload, (4) config/schema drift breaking compatibility, (5) no rollback/reversibility. Prevention is structural: automated policy-as-code guardrails in CI/admission, golden paths via the platform, ADRs recording context/consequences, error-budget policy, and load/chaos tests in pre-prod. A principal engineer fixes the *system that produces the mistake*, not just the individual bug.

### Q4. How do you decide between the main alternatives in Microservices Design Patterns Complete Catalog — e.g. When to apply vs avoid each pattern — for a greenfield vs a mature system?
**Model answer:** State the decision criteria explicitly: consistency/availability requirements, latency budget, scale trajectory, team size and cognitive load, operational maturity, and cost. For greenfield, bias to the simplest reversible choice (often a modular monolith + outbox before full distribution); for mature scale, introduce complexity incrementally where metrics prove the need. Quantify trade-offs (p99 latency, error budget impact, operational toil, $/transaction), define reversal criteria, and record the decision in an ADR. There is no universally correct answer — defend the assumptions.

## 10. Anti-patterns & "when NOT to use"
- Applying `Circuit Breaker` to satisfy a resume/buzzword rather than a measured requirement; complexity without an SLO/scale justification.
- Confusing availability with correctness; choosing AP where strong invariants are required (or CP where user availability dominates).
- Treating documentation, dashboards, or a one-time design review as a substitute for automated guardrails and practiced rollback.
- Centralizing everything (bottleneck, slow delivery) or decentralizing everything (unowned duplication, incoherent data) — the right boundary follows domain + team ownership.

## 11. Decision checklist (staff/principal sign-off)
- [ ] User-visible invariant and SLO/SLI defined *before* choosing `Circuit Breaker`.
- [ ] Alternatives (When to apply vs avoid each pattern) explicitly compared with quantified trade-offs.
- [ ] Failure behavior: timeouts, bounded retries + jitter, idempotency, bulkhead/shading, fallback, rollback.
- [ ] Consistency/freshness contract and reconciliation path defined.
- [ ] Capacity model (Little's Law, fan-out, headroom for AZ/region loss) and load/chaos tests planned.
- [ ] Observability (RED/USE, SLO burn alerts, traces+logs correlation, cardinality caps) and runbook ready.
- [ ] Threat model (STRIDE), least-privilege identities, secrets rotation, supply-chain checks done.
- [ ] Reversible rollout (flags, expand/contract schema, canary/shadow) and error-budget policy agreed.
- [ ] Ownership (single team) and ADR recorded with context, consequences, and reversal criteria.

---
*Principal takeaway: interviews at staff/principal level test whether you can frame `Circuit Breaker` as a set of explicit trade-offs under constraints (SLO, scale, failure, security, cost, team), defend what you deliberately *didn't* build, and describe how you'd operate and evolve it in production.*
