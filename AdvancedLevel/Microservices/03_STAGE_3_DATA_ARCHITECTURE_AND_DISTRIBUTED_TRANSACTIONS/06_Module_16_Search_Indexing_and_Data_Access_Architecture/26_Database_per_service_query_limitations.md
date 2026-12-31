# Database per service query limitations — Principal-Level Engineering Notes

> **Module:** Search Indexing and Data Access Architecture | **Domain:** Inverted indexes, analyzers, near-real-time indexing, reindexing, consistency
> **Audience:** Senior → Staff → Principal Engineer (principal-interview depth)

---

## 1. Executive framing (the 60-second answer)
**Mechanics:** Each microservice exclusively owns its schema and storage; other services access it only through its API or published events — no shared tables, no cross-service joins, no direct DB credentials for other teams.

**Why principals insist on it:** Shared databases are the strongest form of *temporal coupling* — a schema change by team A breaks team B at deploy time, forcing lock-step releases and destroying independent deployability. Database ownership is the real boundary of a microservice, not the code repo.

**Principal-level challenges & answers:**
- **Cross-service queries:** abandon joins; use API composition (small, low-latency), CQRS materialized read models updated by events, or a reporting/analytics replica via CDC for complex queries. Never join operational DBs across services.
- **Distributed transactions:** saga + outbox + compensation instead of cross-DB 2PC.
- **Data duplication & consistency:** replicate read-only projections via events; accept staleness with explicit freshness SLIs.
- **Cost/test inflation:** more DB instances → use multi-tenant schemas or shared DB *clusters* with **strictly isolated schemas/credentials/namespaces** as a pragmatic middle ground (ownership of schema, not necessarily separate physical servers).
- **Migration:** start with a shared DB but enforce schema ownership and access controls from day one; split physically only when scale/ownership justifies it.

**Anti-pattern:** "distributed monolith with a shared database" — all the operational cost of microservices with none of the autonomy.

**One-line principle:** Search indexing decouples query flexibility from transactional storage; consistency is eventual with explicit freshness.

## 2. Architecture & data/control flow
```plaintext
Source DB -> CDC/Outbox -> Indexer(analyzers) -> Inverted Index(shards) -> Query(BM25) -> Results
```
```mermaid
flowchart LR
  N0["Source DB"]
  N1["CDC/Outbox"]
  N0 --> N1
  N2["Indexer(analyzers)"]
  N1 --> N2
  N3["Inverted Index(shards)"]
  N2 --> N3
  N4["Query(BM25)"]
  N3 --> N4
  N5["Results"]
  N4 --> N5
```

**Where `Database per service query limitations` sits:** it is a decision point inside *Search Indexing and Data Access Architecture*. Identify the trust boundaries, the state it owns or mutates, the synchronous vs asynchronous edges, and the failure domain it can affect. A principal draw always labels timeouts, retries, idempotency boundaries, and observability hooks.

## 3. Deep mechanics, invariants & trade-off matrix
Inverted index/BM25, analyzers, NRT refresh/segments, shard/alias/reindex, version-guarded CDC updates, search_after pagination

Index lag p99, query p99, shard balance, segment count, relevance metrics (NDCG/CTR)

| Dimension | Senior-level check | Staff-level check | Principal-level check |
|---|---|---|---|
| Correctness | Does it enforce the stated invariant? | Are compensations/idempotency/reconciliation defined? | Which invariant is non-negotiable globally, and how is it proven under partition? |
| Performance | p95/p99 and throughput measured? | Capacity model + headroom for AZ loss? | Tail-latency/fan-out math, cost curve, and degradation policy? |
| Failure | Timeouts & retries bounded? | Blast radius contained (bulkhead/shedding)? | Metastable-failure & recovery-path analysis practiced in drills? |
| Change | Config externalized? | Backward compatibility + rollout/rollback? | Reversibility, guardrails, and org ownership that sustain it? |

**Alternatives considered:** Elasticsearch/OpenSearch vs Postgres FTS, push vs pull indexing. Evaluate each against the stated SLO, failure modes, team maturity, and operational toil rather than popularity.

## 4. Quantitative engineering targets & production data
- NRT refresh ~1s; index lag SLI; search_after over deep pagination; shard count sized to data growth with ILM rollover.
- Industry references: Apache Lucene/Elasticsearch docs (BM25, near-real-time search, index lifecycle).
- Benchmarks (representative production ranges, not universal constants):
  - Cross-AZ RTT ~1–3ms vs cross-region ~30–200ms — placement and replication topology dominate achievable latency.
  - Error budget: 99.9% ≈ 43 min/28d, 99.95% ≈ 21 min/28d, 99.99% ≈ 4.3 min/28d; alert on multi-window burn rate rather than raw thresholds.
  - Retry amplification across a 5-hop chain with 3 retries/hop can reach 3⁵ ≈ 243× — enforce an end-to-end retry budget (≤10% of requests).
  - Observability cost is driven by cardinality: one unnormalized label (e.g., `user_id`, raw URI) can multiply time series by 10⁶–10⁷.

## 5. Failure-mode & cascade analysis
- **Dependency degradation cascade:** a slow/failing downstream exhausts caller threads/connections; break the chain with timeouts, concurrency caps, circuit breakers, and fallbacks.
- **Config/schema drift & mixed versions:** deployments and rolling upgrades create incompatible states; enforce backward compatibility, contract tests, and automated drift detection.
- **Silent correctness failure:** HTTP 200 with wrong/stale data (common in async/derived systems); track freshness/staleness SLIs and reconcile against source of truth.

**Incident walkthrough (apply to `Database per service query limitations`):** a downstream degradation raises p99 → retries amplify load → thread/connection pools saturate → queues grow → callers time out → health checks flap → traffic concentrates on remaining healthy nodes → metastable failure. The mitigation stack: propagate deadlines, cap concurrency (adaptive limits/bulkheads), break the circuit, shed lowest-priority work, fail fast with a safe fallback, and roll back/flag off while preserving data consistency.

## 6. Observability, SLOs & alerting
- **Golden signals / RED:** traffic (rate), errors (rate/fraction), duration (p50/p95/p99/p99.9), saturation (CPU, memory, connections, queue depth, consumer lag).
- **SLIs tied to user journeys**, measured at the edge/user vantage point; SLO over a rolling 28-day window; error-budget policy governs release pace.
- **Multi-window, multi-burn-rate alerts:** page on fast burn (14.4× over 1h AND 5m), ticket on slow burn (6×/6h, 1×/3d); every page has a runbook and owner.
- **Correlation:** W3C `traceparent` across HTTP/gRPC/brokers; structured JSON logs with `trace_id`, `service`, `version`, `tenant_tier`; exemplars link metric spikes to traces; tail-based sampling keeps 100% of errors/latency outliers.
- Signals specific to `Database per service query limitations`:
  - `search` error rate / success ratio and SLO burn rate
  - `search` tail latency (p95/p99) and saturation/queue depth
  - `search` reconciliation lag, stale-read age, and retry/shedding counters

## 7. Security, compliance & threat model (STRIDE)
- **Trust boundaries** for `Database per service query limitations`: client→gateway, gateway→service, service→DB/broker, service→3rd party, CI/CD & admin plane. Verify authN, authZ, and encryption at *each*.
- **Spoofing / elevation:** mTLS + SPIFFE workload identity, OIDC/JWT with issuer+audience checks, RBAC/ABAC + permission boundaries/SCPs, deny by default.
- **Tampering / repudiation:** TLS integrity, signed artifacts (cosign/Sigstore), immutable audit logs with actor identity and timestamps.
- **Information disclosure:** encryption in transit/at rest, KMS rotation, least-privilege secrets (Vault/dynamic creds), PII redaction in logs/traces, prompt/data isolation for AI paths.
- **DoS:** authN/quota/rate limiting, concurrency caps, load shedding; supply-chain controls (SBOM, pinned digests, OPA/Kyverno admission).

## 8. Real-world case studies & reference systems
1. **Search Indexing and Data Access Architecture at scale:** Apache Lucene/Elasticsearch docs (BM25, near-real-time search, index lifecycle) describe how large organizations operationalize these ideas. Production systems pair a *low-latency path* with an *authoritative reconciliation path* (e.g., real-time fraud alert + nightly ledger reconciliation), so a fast approximation never corrupts money.
2. **Applied to `Database per service query limitations`:** teams that succeed begin with a reversible, observable implementation behind a feature flag, validate with shadow traffic or a 1% canary against SLO guardrails, and only then ramp — while tracking unit economics and operational toil.
3. **Failure lesson:** the most expensive outages come from *interaction effects* (retry storms, shared DBs, mass expiry, bad config rollout, missing fencing), not from any single component — which is why principal design focuses on coupling and failure domains.

## 9. Principal-level interview questions & model answers

### Q1. Principal-level: How would you design Database per service query limitations for a system handling 100k RPS across 3 regions with a 99.95% SLO, and what would you *not* do?
**Model answer:** Start from requirements, not technology. Decompose the SLO into an error budget and a latency budget; identify the user-visible invariants that must never be violated. For Database per service query limitations, apply Inverted indexes, analyzers, near-real-time indexing, reindexing, consistency. Choose the simplest mechanism that meets the SLO (avoid Elasticsearch/OpenSearch vs Postgres FTS, push vs pull indexing complexity until measured need), define failure behavior explicitly (timeouts, bounded retries, idempotency, fallback), and design reversibility (feature flags, expand/contract schema, canary). Quantify capacity with Little's Law, plan for one AZ/region failure, and specify the SLIs/alerts/runbooks before shipping. Explicitly call out alternatives and *why* you rejected them — principal interviews test judgment and trade-off articulation, not feature lists.

### Q2. An incident occurs where Database per service query limitations is suspected after a dependency slowdown. Walk me through your diagnosis and mitigation order.
**Model answer:** Mitigate user impact first, diagnose second: check SLO burn and user-facing SLIs, then rollback/flag-off/shed/failover to stop the bleeding. Only then reconstruct the timeline with correlated logs, metrics, and traces (trace_id across hops), checking queueing/saturation, retry amplification, and config/deploy changes. Distinguish symptom from cause; verify recovery against the SLI, reconcile any data (sagas/backlogs), and drive a blameless postmortem with owned action items. Emphasize what telemetry you needed *before* the incident so it's a 5-minute diagnosis, not a 2-hour hunt.

### Q3. What are the most costly anti-patterns around Database per service query limitations you've seen in production, and how do you prevent them at an organizational level?
**Model answer:** Common failure classes: (1) treating Database per service query limitations as a silver bullet and applying it without measuring the bottleneck, (2) missing timeouts/observability/idempotency, (3) unbounded queues or retries creating metastable overload, (4) config/schema drift breaking compatibility, (5) no rollback/reversibility. Prevention is structural: automated policy-as-code guardrails in CI/admission, golden paths via the platform, ADRs recording context/consequences, error-budget policy, and load/chaos tests in pre-prod. A principal engineer fixes the *system that produces the mistake*, not just the individual bug.

### Q4. How do you decide between the main alternatives in Search Indexing and Data Access Architecture — e.g. Elasticsearch/OpenSearch vs Postgres FTS, push vs pull indexing — for a greenfield vs a mature system?
**Model answer:** State the decision criteria explicitly: consistency/availability requirements, latency budget, scale trajectory, team size and cognitive load, operational maturity, and cost. For greenfield, bias to the simplest reversible choice (often a modular monolith + outbox before full distribution); for mature scale, introduce complexity incrementally where metrics prove the need. Quantify trade-offs (p99 latency, error budget impact, operational toil, $/transaction), define reversal criteria, and record the decision in an ADR. There is no universally correct answer — defend the assumptions.

## 10. Anti-patterns & "when NOT to use"
- Applying `Database per service query limitations` to satisfy a resume/buzzword rather than a measured requirement; complexity without an SLO/scale justification.
- Confusing availability with correctness; choosing AP where strong invariants are required (or CP where user availability dominates).
- Treating documentation, dashboards, or a one-time design review as a substitute for automated guardrails and practiced rollback.
- Centralizing everything (bottleneck, slow delivery) or decentralizing everything (unowned duplication, incoherent data) — the right boundary follows domain + team ownership.

## 11. Decision checklist (staff/principal sign-off)
- [ ] User-visible invariant and SLO/SLI defined *before* choosing `Database per service query limitations`.
- [ ] Alternatives (Elasticsearch/OpenSearch vs Postgres FTS, push vs pull indexing) explicitly compared with quantified trade-offs.
- [ ] Failure behavior: timeouts, bounded retries + jitter, idempotency, bulkhead/shading, fallback, rollback.
- [ ] Consistency/freshness contract and reconciliation path defined.
- [ ] Capacity model (Little's Law, fan-out, headroom for AZ/region loss) and load/chaos tests planned.
- [ ] Observability (RED/USE, SLO burn alerts, traces+logs correlation, cardinality caps) and runbook ready.
- [ ] Threat model (STRIDE), least-privilege identities, secrets rotation, supply-chain checks done.
- [ ] Reversible rollout (flags, expand/contract schema, canary/shadow) and error-budget policy agreed.
- [ ] Ownership (single team) and ADR recorded with context, consequences, and reversal criteria.

---
*Principal takeaway: interviews at staff/principal level test whether you can frame `Database per service query limitations` as a set of explicit trade-offs under constraints (SLO, scale, failure, security, cost, team), defend what you deliberately *didn't* build, and describe how you'd operate and evolve it in production.*
