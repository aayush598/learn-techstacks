# Circuit breaker states — Principal-Level Engineering Notes

> **Module:** Fault Tolerance Patterns | **Domain:** Timeouts, retries, circuit breakers, bulkheads, load shedding, adaptive concurrency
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

**One-line principle:** Fault tolerance limits blast radius; every dependency call needs timeout, bounded retry, concurrency cap, and fallback.

## 2. Architecture & data/control flow
```plaintext
Request -> Admission/Concurrency Limit -> Circuit Breaker -> Bulkhead Pool -> Dependency ; fallback on open
```
```mermaid
flowchart LR
  N0["Request"]
  N1["Admission/Concurrency Limit"]
  N0 --> N1
  N2["Circuit Breaker"]
  N1 --> N2
  N3["Bulkhead Pool"]
  N2 --> N3
  N4["Dependency ; fallback on open"]
  N3 --> N4
```

**Where `Circuit breaker states` sits:** it is a decision point inside *Fault Tolerance Patterns*. Identify the trust boundaries, the state it owns or mutates, the synchronous vs asynchronous edges, and the failure domain it can affect. A principal draw always labels timeouts, retries, idempotency boundaries, and observability hooks.

## 3. Deep mechanics, invariants & trade-off matrix
Circuit breaker (local vs global), bulkhead/adaptive concurrency, load shedding, hedged requests, graceful degradation

Breaker open duration, shed rate, fallback rate, timeout rate, retry amplification factor

| Dimension | Senior-level check | Staff-level check | Principal-level check |
|---|---|---|---|
| Correctness | Does it enforce the stated invariant? | Are compensations/idempotency/reconciliation defined? | Which invariant is non-negotiable globally, and how is it proven under partition? |
| Performance | p95/p99 and throughput measured? | Capacity model + headroom for AZ loss? | Tail-latency/fan-out math, cost curve, and degradation policy? |
| Failure | Timeouts & retries bounded? | Blast radius contained (bulkhead/shedding)? | Metastable-failure & recovery-path analysis practiced in drills? |
| Change | Config externalized? | Backward compatibility + rollout/rollback? | Reversibility, guardrails, and org ownership that sustain it? |

**Alternatives considered:** Fail-fast vs fallback, local vs shared breaker state. Evaluate each against the stated SLO, failure modes, team maturity, and operational toil rather than popularity.

## 4. Quantitative engineering targets & production data
- timeout < caller deadline; retry ≤2 with full jitter, retries ≤10% of traffic budget; bulkhead pool = λ×p99×headroom.
- Industry references: Netflix Hystrix / concurrency-limits; Resilience4j docs; Release It! (Michael Nygard); Google SRE Workbook (overload).
- Benchmarks (representative production ranges, not universal constants):
  - Cross-AZ RTT ~1–3ms vs cross-region ~30–200ms — placement and replication topology dominate achievable latency.
  - Error budget: 99.9% ≈ 43 min/28d, 99.95% ≈ 21 min/28d, 99.99% ≈ 4.3 min/28d; alert on multi-window burn rate rather than raw thresholds.
  - Retry amplification across a 5-hop chain with 3 retries/hop can reach 3⁵ ≈ 243× — enforce an end-to-end retry budget (≤10% of requests).
  - Observability cost is driven by cardinality: one unnormalized label (e.g., `user_id`, raw URI) can multiply time series by 10⁶–10⁷.

## 5. Failure-mode & cascade analysis
- **Overload / queueing cliff:** utilization approaching 100% drives hyperbolic queue delay; unbounded queues or retries convert a slowdown into an outage. Cap concurrency, bound queues, shed low-priority load.

**Incident walkthrough (apply to `Circuit breaker states`):** a downstream degradation raises p99 → retries amplify load → thread/connection pools saturate → queues grow → callers time out → health checks flap → traffic concentrates on remaining healthy nodes → metastable failure. The mitigation stack: propagate deadlines, cap concurrency (adaptive limits/bulkheads), break the circuit, shed lowest-priority work, fail fast with a safe fallback, and roll back/flag off while preserving data consistency.

## 6. Observability, SLOs & alerting
- **Golden signals / RED:** traffic (rate), errors (rate/fraction), duration (p50/p95/p99/p99.9), saturation (CPU, memory, connections, queue depth, consumer lag).
- **SLIs tied to user journeys**, measured at the edge/user vantage point; SLO over a rolling 28-day window; error-budget policy governs release pace.
- **Multi-window, multi-burn-rate alerts:** page on fast burn (14.4× over 1h AND 5m), ticket on slow burn (6×/6h, 1×/3d); every page has a runbook and owner.
- **Correlation:** W3C `traceparent` across HTTP/gRPC/brokers; structured JSON logs with `trace_id`, `service`, `version`, `tenant_tier`; exemplars link metric spikes to traces; tail-based sampling keeps 100% of errors/latency outliers.
- Signals specific to `Circuit breaker states`:
  - `resilience` error rate / success ratio and SLO burn rate
  - `resilience` tail latency (p95/p99) and saturation/queue depth
  - `resilience` reconciliation lag, stale-read age, and retry/shedding counters

## 7. Security, compliance & threat model (STRIDE)
- **Trust boundaries** for `Circuit breaker states`: client→gateway, gateway→service, service→DB/broker, service→3rd party, CI/CD & admin plane. Verify authN, authZ, and encryption at *each*.
- **Spoofing / elevation:** mTLS + SPIFFE workload identity, OIDC/JWT with issuer+audience checks, RBAC/ABAC + permission boundaries/SCPs, deny by default.
- **Tampering / repudiation:** TLS integrity, signed artifacts (cosign/Sigstore), immutable audit logs with actor identity and timestamps.
- **Information disclosure:** encryption in transit/at rest, KMS rotation, least-privilege secrets (Vault/dynamic creds), PII redaction in logs/traces, prompt/data isolation for AI paths.
- **DoS:** authN/quota/rate limiting, concurrency caps, load shedding; supply-chain controls (SBOM, pinned digests, OPA/Kyverno admission).

## 8. Real-world case studies & reference systems
1. **Fault Tolerance Patterns at scale:** Netflix Hystrix / concurrency-limits; Resilience4j docs; Release It! (Michael Nygard); Google SRE Workbook (overload) describe how large organizations operationalize these ideas. Production systems pair a *low-latency path* with an *authoritative reconciliation path* (e.g., real-time fraud alert + nightly ledger reconciliation), so a fast approximation never corrupts money.
2. **Applied to `Circuit breaker states`:** teams that succeed begin with a reversible, observable implementation behind a feature flag, validate with shadow traffic or a 1% canary against SLO guardrails, and only then ramp — while tracking unit economics and operational toil.
3. **Failure lesson:** the most expensive outages come from *interaction effects* (retry storms, shared DBs, mass expiry, bad config rollout, missing fencing), not from any single component — which is why principal design focuses on coupling and failure domains.

## 9. Principal-level interview questions & model answers

### Q1. Principal-level: How would you design Circuit breaker states for a system handling 100k RPS across 3 regions with a 99.95% SLO, and what would you *not* do?
**Model answer:** Start from requirements, not technology. Decompose the SLO into an error budget and a latency budget; identify the user-visible invariants that must never be violated. For Circuit breaker states, apply Timeouts, retries, circuit breakers, bulkheads, load shedding, adaptive concurrency. Choose the simplest mechanism that meets the SLO (avoid Fail-fast vs fallback, local vs shared breaker state complexity until measured need), define failure behavior explicitly (timeouts, bounded retries, idempotency, fallback), and design reversibility (feature flags, expand/contract schema, canary). Quantify capacity with Little's Law, plan for one AZ/region failure, and specify the SLIs/alerts/runbooks before shipping. Explicitly call out alternatives and *why* you rejected them — principal interviews test judgment and trade-off articulation, not feature lists.

### Q2. An incident occurs where Circuit breaker states is suspected after a dependency slowdown. Walk me through your diagnosis and mitigation order.
**Model answer:** Mitigate user impact first, diagnose second: check SLO burn and user-facing SLIs, then rollback/flag-off/shed/failover to stop the bleeding. Only then reconstruct the timeline with correlated logs, metrics, and traces (trace_id across hops), checking queueing/saturation, retry amplification, and config/deploy changes. Distinguish symptom from cause; verify recovery against the SLI, reconcile any data (sagas/backlogs), and drive a blameless postmortem with owned action items. Emphasize what telemetry you needed *before* the incident so it's a 5-minute diagnosis, not a 2-hour hunt.

### Q3. What are the most costly anti-patterns around Circuit breaker states you've seen in production, and how do you prevent them at an organizational level?
**Model answer:** Common failure classes: (1) treating Circuit breaker states as a silver bullet and applying it without measuring the bottleneck, (2) missing timeouts/observability/idempotency, (3) unbounded queues or retries creating metastable overload, (4) config/schema drift breaking compatibility, (5) no rollback/reversibility. Prevention is structural: automated policy-as-code guardrails in CI/admission, golden paths via the platform, ADRs recording context/consequences, error-budget policy, and load/chaos tests in pre-prod. A principal engineer fixes the *system that produces the mistake*, not just the individual bug.

### Q4. How do you decide between the main alternatives in Fault Tolerance Patterns — e.g. Fail-fast vs fallback, local vs shared breaker state — for a greenfield vs a mature system?
**Model answer:** State the decision criteria explicitly: consistency/availability requirements, latency budget, scale trajectory, team size and cognitive load, operational maturity, and cost. For greenfield, bias to the simplest reversible choice (often a modular monolith + outbox before full distribution); for mature scale, introduce complexity incrementally where metrics prove the need. Quantify trade-offs (p99 latency, error budget impact, operational toil, $/transaction), define reversal criteria, and record the decision in an ADR. There is no universally correct answer — defend the assumptions.

## 10. Anti-patterns & "when NOT to use"
- Applying `Circuit breaker states` to satisfy a resume/buzzword rather than a measured requirement; complexity without an SLO/scale justification.
- Confusing availability with correctness; choosing AP where strong invariants are required (or CP where user availability dominates).
- Treating documentation, dashboards, or a one-time design review as a substitute for automated guardrails and practiced rollback.
- Centralizing everything (bottleneck, slow delivery) or decentralizing everything (unowned duplication, incoherent data) — the right boundary follows domain + team ownership.

## 11. Decision checklist (staff/principal sign-off)
- [ ] User-visible invariant and SLO/SLI defined *before* choosing `Circuit breaker states`.
- [ ] Alternatives (Fail-fast vs fallback, local vs shared breaker state) explicitly compared with quantified trade-offs.
- [ ] Failure behavior: timeouts, bounded retries + jitter, idempotency, bulkhead/shading, fallback, rollback.
- [ ] Consistency/freshness contract and reconciliation path defined.
- [ ] Capacity model (Little's Law, fan-out, headroom for AZ/region loss) and load/chaos tests planned.
- [ ] Observability (RED/USE, SLO burn alerts, traces+logs correlation, cardinality caps) and runbook ready.
- [ ] Threat model (STRIDE), least-privilege identities, secrets rotation, supply-chain checks done.
- [ ] Reversible rollout (flags, expand/contract schema, canary/shadow) and error-budget policy agreed.
- [ ] Ownership (single team) and ADR recorded with context, consequences, and reversal criteria.

---
*Principal takeaway: interviews at staff/principal level test whether you can frame `Circuit breaker states` as a set of explicit trade-offs under constraints (SLO, scale, failure, security, cost, team), defend what you deliberately *didn't* build, and describe how you'd operate and evolve it in production.*

---

## 12. Detailed master reference (preserved deep notes)

# **Circuit Breaker Pattern — Complete State Machine Notes**

These notes focus specifically on **circuit breaker states, state transitions, transition conditions, runtime behavior, edge cases, and production design considerations**. They are intended for senior, staff, and principal-level system design and microservices interviews.

No implementation code is included.

# **1. What is a circuit breaker state?**

A circuit breaker is a runtime control mechanism that monitors calls to a dependency and changes its behavior according to the dependency's observed health.

Its state determines whether an application:

- Allows requests to reach the dependency.
- Rejects requests without calling the dependency.
- Allows a limited number of test requests to determine whether the dependency has recovered.

The state machine controls the admission of requests. It does not independently repair the downstream service.

A circuit breaker commonly has three primary states:

1. **CLOSED**
2. **OPEN**
3. **HALF_OPEN**

Some implementations also expose additional states, such as:

- DISABLED
- FORCED_OPEN
- METRICS_ONLY

These additional states are generally administrative or operational modes rather than the three fundamental health states.

[Designing for Failure: Mastering Timeouts, Retries, and Circuit Breakers](https://images.openai.com/static-rsc-4/4JKxNG1nRJ3-6-VtME-4yTyXF5C0fDEdYXnLY40P8ZRsFri0NcqKxLvmz8akOruGivVYu6H9tT8mqSWA6xpPx0-FHNX0MnBwiYaF-bkfeoRA4W7gCmcdNEWBd7TVVY3VWg_2mOf1XvB1veb1Ov79-9odGrdWwb6njkO5ni0Hauc?purpose=inline)

[systemdr.systemdrd.com](https://systemdr.systemdrd.com/p/designing-for-failure-mastering-timeouts?utm_source=chatgpt.com)

# **2. CLOSED state**

Normal operating state

## **2.1 Definition**

CLOSED is the normal operating state of a circuit breaker.

In this state:

- Incoming requests are permitted.
- Requests are forwarded to the downstream dependency.
- The circuit breaker monitors the outcomes.
- Failure and slow-call statistics are collected.
- The breaker evaluates whether configured thresholds have been exceeded.

The word CLOSED can initially be confusing.

In electrical engineering, a closed circuit allows current to flow. Similarly, a CLOSED software circuit allows requests to flow.

## **2.2 Request lifecycle in CLOSED**

Consider:

`Order Service → Payment Service`

The order service has a circuit breaker protecting the payment service.

When the breaker is CLOSED:

1. The order service receives a payment request.
2. The circuit breaker permits the request.
3. The request reaches the payment service.
4. The payment service processes the request.
5. The result returns to the order service.
6. The circuit breaker records the outcome.
7. The breaker evaluates its failure and slow-call thresholds.

The breaker continues operating in CLOSED until its configured opening condition is met.

## **2.3 What does the breaker monitor?**

Typical measurements include:

| Measurement      | Meaning                                 |
| ---------------- | --------------------------------------- |
| Successful calls | Calls completed successfully            |
| Failed calls     | Calls classified as failures            |
| Slow calls       | Calls exceeding a configured duration   |
| Total calls      | Calls included in the evaluation window |
| Failure rate     | Percentage of failed calls              |
| Slow-call rate   | Percentage of slow calls                |

For example:

- Minimum number of calls: 20
- Failure-rate threshold: 50%
- Evaluation window: 20 calls

Suppose the observed results are:

| Result     | Number |
| ---------- | ------ |
| Successful | 9      |
| Failed     | 11     |
| Total      | 20     |

Failure rate:

\\[ \frac{11}{20}\times100=55\\% \\]

The observed failure rate exceeds the configured 50% threshold.

The breaker can transition from CLOSED to OPEN.

## **2.4 Does one failure open the circuit?**

Usually, no.

A single failure generally does not open a circuit breaker unless the configuration or implementation explicitly makes it sufficiently sensitive.

Circuit breakers typically use:

- Minimum call counts.
- Failure-rate thresholds.
- Slow-call thresholds.
- A measurement window.

This avoids opening the circuit because of an isolated, transient failure.

However, minimum-call requirements and thresholds are implementation-specific.

## **2.5 Does a successful request reset the failure count?**

Not necessarily.

This is an important interview distinction.

Many circuit breakers use a sliding window rather than a simple consecutive-failure counter.

For example:

| Call | Result  |
| ---- | ------- |
| 1    | Failure |
| 2    | Success |
| 3    | Failure |
| 4    | Success |
| 5    | Failure |
| 6    | Success |

A successful call does not necessarily erase previous failures.

The breaker evaluates the observations according to its configured window and aggregation rules.

A consecutive-failure breaker behaves differently from a sliding-window breaker.

## **2.6 Can the breaker remain CLOSED even when some calls fail?**

Yes.

Suppose:

- Failure threshold: 60%
- Total evaluated calls: 100
- Failed calls: 20

Failure rate:

\\[ \frac{20}{100}\times100=20\\% \\]

The circuit remains CLOSED because the failure rate is below the configured threshold.

This does not mean every request succeeds. It means the observed failure rate has not triggered the breaker.

## **2.7 Can the breaker remain CLOSED when the downstream service is slow?**

Yes, depending on its configuration.

If slow-call detection is enabled, the breaker can consider calls exceeding a specified duration as slow.

For example:

- Slow-call duration threshold: 2 seconds
- Slow-call-rate threshold: 50%
- Evaluated calls: 20
- Slow calls: 13

\\[ \frac{13}{20}\times100=65\\% \\]

The slow-call threshold is exceeded.

The circuit may transition to OPEN even if most calls eventually succeed.

This is important because a dependency can be technically available but operationally unhealthy.

## **2.8 What happens to requests already in flight when CLOSED transitions to OPEN?**

The transition does not automatically cancel requests that have already been admitted.

For example:

- Request A reaches the payment service.
- Request B reaches the payment service.
- Request C reaches the payment service.
- The breaker detects enough failures and transitions to OPEN.

Requests A, B, and C may still be executing.

The circuit breaker generally rejects subsequent requests, but in-flight requests require separate timeout, cancellation, or resource-management mechanisms.

**Interview point:** Opening a circuit does not mean all existing network requests are immediately terminated.

# **3. OPEN state**

Request rejection state

## **3.1 Definition**

OPEN means the circuit breaker has detected that the downstream dependency is unhealthy according to its configured criteria.

In this state:

- Normal requests are not forwarded to the dependency.
- Calls are rejected immediately by the circuit breaker.
- The application may execute a fallback.
- The breaker waits for its configured recovery interval before permitting test requests.

The primary objective is to prevent continued traffic from worsening an existing failure.

## **3.2 Why is OPEN necessary?**

Consider this scenario:

An e-commerce application calls an inventory service.

The inventory service becomes overloaded and starts responding very slowly.

Without a circuit breaker:

1. The order service continues sending requests.
2. Requests take longer to complete.
3. Threads remain occupied.
4. Connection pools become exhausted.
5. More requests accumulate.
6. The order service may also become unhealthy.

This creates cascading failure.

With a circuit breaker:

1. The breaker detects excessive failures or slow calls.
2. It transitions to OPEN.
3. New calls are rejected locally.
4. The order service avoids sending additional traffic to the unhealthy inventory service.
5. The downstream service gets an opportunity to recover.

## **3.3 What happens when a request arrives in OPEN?**

Suppose an order request needs inventory information.

The request reaches the circuit breaker.

The breaker checks its state.

Because the state is OPEN:

- The request is not sent to the inventory service.
- The breaker immediately returns a rejection outcome.
- The application can invoke a fallback if one is configured.

The exact exception or result depends on the implementation.

In Resilience4j, for example, a rejected call commonly results in a `CallNotPermittedException`.

## **3.4 Does OPEN mean the downstream service is definitely down?**

No.

OPEN means the breaker has classified the dependency as unhealthy based on observed signals.

The downstream service might:

- Be completely unavailable.
- Be overloaded.
- Be experiencing elevated latency.
- Have intermittent network failures.
- Be recovering but not yet considered healthy.
- Be operational while a particular endpoint is failing.

The circuit breaker does not have definitive knowledge of the downstream service's actual internal health.

It makes decisions using observed call outcomes and configured policies.

## **3.5 Does OPEN continuously check the downstream service?**

Not necessarily.

A typical circuit breaker does not continuously send health-check requests while OPEN.

Instead, it waits for a configured recovery interval and then permits a transition to HALF_OPEN.

This avoids repeatedly sending traffic to a potentially unhealthy dependency.

Some architectures have separate health-check mechanisms, but those should not be confused with ordinary circuit-breaker recovery behavior.

## **3.6 What happens to requests during OPEN?**

There are three broad possibilities.

**A. Immediate rejection**

The application receives a rejection immediately.

**B. Fallback execution**

The application returns a cached or degraded result.

**C. Request failure**

If no suitable fallback exists, the application returns an error to its caller.

For example:

| Business operation      | Possible behavior during OPEN        |
| ----------------------- | ------------------------------------ |
| Product recommendations | Return cached recommendations        |
| Product search          | Return limited results               |
| Inventory check         | Return unavailable or unknown        |
| Payment authorization   | Fail safely or return pending status |
| User profile            | Return cached profile                |
| Shipping estimate       | Return a degraded estimate           |

Fallback behavior must reflect business correctness, not just technical availability.

## **3.7 Does OPEN mean requests are queued?**

No, not by default.

A circuit breaker normally rejects calls rather than queueing them.

Queueing is a separate design decision.

If requests need to be deferred, the architecture might use:

- A durable message broker.
- An asynchronous command queue.
- A retry topic.
- A scheduled job.
- A workflow engine.

An OPEN circuit breaker is not a message queue.

## **3.8 Does OPEN prevent all traffic to the downstream service?**

Not necessarily.

The breaker only controls calls that pass through that particular breaker instance.

Other traffic may still reach the dependency through:

- Other application instances.
- Other services.
- Another API endpoint.
- A different circuit breaker.
- A direct network client that bypasses the breaker.
- A health-check mechanism.

This distinction becomes important in distributed architectures.

# **4. HALF_OPEN state**

Recovery evaluation state

## **4.1 Definition**

HALF_OPEN is the recovery-evaluation state.

After remaining OPEN for a configured period, the circuit breaker allows a limited number of requests to reach the downstream dependency.

The purpose is to determine whether the dependency has recovered.

HALF_OPEN is neither fully closed nor fully open.

It cautiously permits test traffic.

## **4.2 Why is HALF_OPEN necessary?**

Imagine the payment service was overloaded and the breaker transitioned to OPEN.

After some time, the payment service recovers.

How should the order service determine whether it is safe to resume normal traffic?

One possibility would be to immediately transition back to CLOSED.

However, that would be risky.

The dependency might still be recovering.

If the order service suddenly sends thousands of requests, the payment service could become overloaded again.

HALF_OPEN provides a controlled recovery evaluation.

## **4.3 What happens in HALF_OPEN?**

Suppose the circuit breaker permits five test calls.

When the breaker enters HALF_OPEN:

1. A limited number of calls are admitted.
2. Those calls are forwarded to the dependency.
3. Their outcomes are recorded.
4. The breaker evaluates the test results.
5. It either returns to CLOSED or transitions back to OPEN.

The precise evaluation criteria depend on the implementation and configuration.

## **4.4 Why limit the number of test calls?**

The dependency may be recovering from:

- High CPU usage.
- Memory pressure.
- Database connection exhaustion.
- Thread-pool exhaustion.
- Network congestion.
- A temporary infrastructure failure.

Sending full production traffic immediately could cause another outage.

Limited test traffic reduces the risk of overwhelming the dependency during recovery.

## **4.5 What is a permitted test call?**

A permitted test call is an ordinary application request admitted by the circuit breaker while it is HALF_OPEN.

It is not necessarily a special health-check request.

For example:

- The order service receives a payment request.
- The breaker is HALF_OPEN.
- The breaker permits a test call.
- The request reaches the payment service.
- The outcome contributes to the recovery evaluation.

Some systems use a separate health-check endpoint, but that is a different mechanism.

## **4.6 What happens when test calls succeed?**

If the recovery criteria are satisfied, the circuit transitions:

\\[ HALF\\\_OPEN \rightarrow CLOSED \\]

The breaker resumes normal request admission.

This means the dependency has passed the configured recovery evaluation.

It does not guarantee that the dependency will remain healthy indefinitely.

## **4.7 What happens when test calls fail?**

If the recovery criteria are not satisfied, the circuit transitions:

\\[ HALF\\\_OPEN \rightarrow OPEN \\]

Normal traffic remains blocked.

The breaker waits for another recovery interval before attempting another evaluation, subject to its implementation's rules.

## **4.8 Can HALF_OPEN calls be slow but successful?**

Yes.

This is one reason slow-call monitoring is important.

A downstream service might return successful responses but take an unusually long time.

If slow-call thresholds are included in the HALF_OPEN evaluation, the breaker may decide that the dependency has not recovered.

A successful HTTP response is not necessarily sufficient evidence of recovery.

## **4.9 Can ordinary traffic continue during HALF_OPEN?**

Only to the extent allowed by the breaker.

A typical implementation permits a limited number of calls and rejects additional calls once the permitted test capacity is exhausted.

The exact admission behavior varies by implementation.

For example:

- Five calls are permitted.
- Five calls are currently evaluating recovery.
- An additional request arrives.

That additional request may be rejected until the recovery evaluation completes.

This prevents an unrestricted traffic surge.

# **5. Complete state-transition model**

The three states form a state machine.

[The System Design Principles Behind Netflix’s Architecture | by Noah Byteforge | Medium](https://images.openai.com/static-rsc-4/SbolGJibqQMElEsuo_eEuJ7wYIfbJyL3zxmrKGnTYKO8ejUgc1Skc2xsAsjHBEOGRKl_6SEgGds3V_hmlFNGV1Vvx8DLrZNTNGxL9W9wFwqCPIPN4C9VhYe5e1XMay7q31OX3LgrFqVOeSW1bip9nF3lnAfLcbf59-zinm2UKHA?purpose=inline)

[medium.com](https://medium.com/%40noahblogwriter2025/the-system-design-principles-behind-netflixs-architecture-c2a308322658?utm_source=chatgpt.com)

## **5.1 Primary transitions**

| Current state | Condition                                          | Next state |
| ------------- | -------------------------------------------------- | ---------- |
| CLOSED        | Configured failure or slow-call threshold exceeded | OPEN       |
| OPEN          | Configured wait interval expires                   | HALF_OPEN  |
| HALF_OPEN     | Recovery criteria satisfied                        | CLOSED     |
| HALF_OPEN     | Recovery criteria not satisfied                    | OPEN       |

The normal lifecycle is:

\\[ CLOSED \rightarrow OPEN \rightarrow HALF\\\_OPEN \rightarrow CLOSED \\]

The circuit may repeat this cycle if the dependency repeatedly fails.

## **5.2 Transition 1: CLOSED → OPEN**

This transition occurs when the configured failure-detection criteria are met.

Possible triggers include:

- Failure rate exceeds the configured threshold.
- Slow-call rate exceeds the configured threshold.
- A configured consecutive-failure condition is reached.
- An implementation-specific health condition is met.

Example:

- Evaluation window: 20 calls.
- Failure threshold: 50%.
- Failed calls: 14.

Failure rate:

\\[ \frac{14}{20}\times100=70\\% \\]

The breaker transitions to OPEN.

Important: the breaker must have enough observations to evaluate the configured threshold if a minimum-call requirement is enabled.

## **5.3 Transition 2: OPEN → HALF_OPEN**

This transition generally occurs after the configured OPEN wait duration.

Example:

- OPEN duration: 30 seconds.
- The breaker enters OPEN at 10:00:00.
- The configured wait duration expires at 10:00:30.

The breaker becomes eligible to enter HALF_OPEN.

A request or internal scheduling mechanism may trigger the actual transition, depending on the implementation.

Do not assume every library performs the transition through a continuously running timer.

## **5.4 Transition 3: HALF_OPEN → CLOSED**

This transition occurs when the permitted recovery calls meet the configured success criteria.

Example:

- Permitted test calls: 5.
- Required successful calls: 4.
- Actual successful calls: 5.

The recovery evaluation succeeds.

The breaker transitions to CLOSED.

The specific success criteria may use failure rate, slow-call rate, or another implementation-defined rule.

## **5.5 Transition 4: HALF_OPEN → OPEN**

This transition occurs when recovery evaluation fails.

Example:

- Permitted test calls: 5.
- Four calls fail.
- The configured failure threshold is exceeded.

The breaker transitions back to OPEN.

It does not resume unrestricted traffic.

# **6. State-specific behavior comparison**

| Behavior                      | CLOSED                                                    | OPEN                                  | HALF_OPEN                                               |
| ----------------------------- | --------------------------------------------------------- | ------------------------------------- | ------------------------------------------------------- |
| Normal requests forwarded     | Yes                                                       | No                                    | Limited                                                 |
| Dependency receives new calls | Yes                                                       | No, through this breaker              | Yes, for permitted calls                                |
| Failure monitoring            | Yes                                                       | No ordinary calls to evaluate         | Yes, for test calls                                     |
| Slow-call monitoring          | Yes                                                       | No ordinary calls to evaluate         | Can be evaluated                                        |
| Fallback may execute          | Yes, if an admitted call fails and fallback is configured | Yes, for rejected calls if configured | Yes, if permitted calls fail and fallback is configured |
| Main objective                | Serve traffic and monitor                                 | Protect system from continued failure | Verify recovery                                         |
| Normal traffic load           | Unrestricted by breaker                                   | Blocked                               | Restricted                                              |
| Next possible state           | OPEN                                                      | HALF_OPEN                             | CLOSED or OPEN                                          |

A useful interview summary:

- CLOSED: allow traffic and observe.
- OPEN: reject traffic and protect the system.
- HALF_OPEN: cautiously test recovery.

# **7. Additional circuit breaker states**

The three primary states describe dependency health and recovery. Some libraries provide additional states for operational control.

## **7.1 DISABLED state**

DISABLED means circuit-breaker protection is disabled.

Depending on the implementation:

- Calls are allowed through.
- The breaker does not enforce normal rejection behavior.
- Metrics may or may not be collected.

This state can be useful for controlled testing or troubleshooting.

However, disabling a breaker in production removes an important protection mechanism.

**Interview distinction:** DISABLED does not mean the dependency is healthy. It means the breaker is not enforcing its normal protection behavior.

## **7.2 FORCED_OPEN state**

FORCED_OPEN means the circuit is administratively kept open.

Calls are rejected regardless of whether the dependency would otherwise be healthy.

Potential uses:

- Emergency traffic blocking.
- Maintenance.
- Dependency isolation.
- Controlled operational intervention.

For example, suppose a payment provider has a serious operational incident.

An operator might force the breaker OPEN to prevent further calls while the incident is investigated.

This is different from an automatically opened circuit.

## **7.3 METRICS_ONLY state**

METRICS_ONLY means the breaker observes and records health statistics but does not enforce the normal OPEN rejection behavior.

The system can measure:

- Failure rate.
- Slow-call rate.
- Request volume.
- Potential threshold violations.

But the breaker does not block calls merely because those thresholds are exceeded.

This is useful when introducing circuit breakers into an existing production system.

A team can observe how a breaker would behave before enabling enforcement.

## **7.4 Are these additional states universal?**

No.

State names and semantics depend on the circuit-breaker library.

For example, Resilience4j exposes the three normal states and additional administrative states such as DISABLED, FORCED_OPEN, and METRICS_ONLY.

Other libraries may expose different state models.

# **8. OPEN duration and recovery timing**

The OPEN wait duration is an important configuration decision.

It determines how long the breaker waits before attempting recovery evaluation.

## **8.1 Why not transition immediately to HALF_OPEN?**

Because the dependency might still be overloaded.

An immediate recovery attempt could add more traffic to an unhealthy service.

The wait duration provides time for the dependency to recover.

## **8.2 Why not keep the circuit OPEN indefinitely?**

Because the dependency might have recovered.

Keeping the circuit OPEN indefinitely would unnecessarily block traffic.

The breaker therefore needs a recovery-evaluation mechanism.

## **8.3 What happens if the wait duration is too short?**

Potential consequences:

- Repeated recovery attempts.
- Frequent state transitions.
- Additional load on an unhealthy dependency.
- Repeated failures.
- Instability in the application.

This behavior is sometimes described as circuit flapping.

## **8.4 What happens if the wait duration is too long?**

Potential consequences:

- A healthy dependency remains inaccessible.
- Application functionality remains degraded unnecessarily.
- Cached or fallback data continues to be used.
- Recovery takes longer from the caller's perspective.

## **8.5 Is a fixed wait duration always ideal?**

Not necessarily.

A fixed duration is simple and predictable.

However, some architectures may benefit from controlled backoff or other recovery scheduling mechanisms.

These must be designed carefully because longer delays can increase user-facing degradation.

# **9. HALF_OPEN concurrency and permitted calls**

This is an important senior-level topic.

## **9.1 What is the permitted-call limit?**

The permitted-call limit determines how many calls may be admitted during HALF_OPEN.

For example:

- HALF_OPEN permitted calls: 3.
- Three requests are allowed to reach the dependency.
- Additional requests are rejected until the evaluation progresses.

The objective is to avoid overwhelming the recovering service.

## **9.2 What if all permitted calls arrive simultaneously?**

The calls may execute concurrently.

The breaker must coordinate admission so that the configured limit is respected.

Concurrency and synchronization behavior depend on the implementation.

## **9.3 What if one permitted call takes a very long time?**

The recovery evaluation may remain incomplete while the call is executing.

This can delay the decision to transition to CLOSED or OPEN.

Timeouts are therefore important.

A circuit breaker should generally be paired with appropriate downstream timeouts so that recovery evaluation cannot remain blocked indefinitely.

## **9.4 What if a test call never completes?**

This is a serious edge case.

Without appropriate timeout and cancellation behavior:

- A permitted-call slot may remain occupied.
- Recovery evaluation may be delayed.
- Additional requests may be rejected.
- The circuit may remain effectively stuck in HALF_OPEN.

The exact behavior depends on the implementation.

**Important:** Circuit breakers do not inherently guarantee termination of in-flight requests.

## **9.5 Can multiple HALF_OPEN calls return different outcomes?**

Yes.

For example:

| Test call | Outcome |
| --------- | ------- |
| 1         | Success |
| 2         | Success |
| 3         | Failure |
| 4         | Success |
| 5         | Timeout |

The breaker evaluates the combined observations according to its configured recovery policy.

A single successful request does not necessarily establish that the dependency is healthy.

# **10. Circuit breaker state and sliding windows**

State transitions depend on observations.

The observation mechanism has a major impact on how the breaker behaves.

## **10.1 Count-based sliding window**

A count-based sliding window evaluates a fixed number of recent calls.

Example:

- Window size: 10 calls.
- Minimum calls: 10.
- Failure threshold: 50%.

The breaker evaluates the most recent 10 eligible calls.

Older calls are removed as new calls enter the window.

## **10.2 Time-based sliding window**

A time-based sliding window evaluates calls within a configured time interval.

Example:

- Window duration: 60 seconds.
- Minimum calls: 20.
- Failure threshold: 50%.

The breaker evaluates calls observed within the last 60 seconds.

Calls outside that period no longer contribute.

## **10.3 Why does window selection affect state transitions?**

Consider a service receiving 10,000 calls per minute.

A count-based window of 100 calls can fill very quickly.

Now consider a service receiving only 10 calls per minute.

The same count-based window may take much longer to fill.

A time-based window provides a different evaluation model.

Window choice influences:

- Detection speed.
- Sensitivity to bursts.
- Stability.
- Response to intermittent failures.
- Suitability for low-traffic dependencies.

## **10.4 What is minimum number of calls?**

A minimum-call requirement prevents the breaker from making a decision based on too few observations.

Example:

- Minimum calls: 20.
- Failure threshold: 50%.

If only four calls have occurred and all four failed, the breaker might still remain CLOSED because the minimum number of observations has not been reached.

Once sufficient calls are available, the breaker can evaluate the failure rate.

This helps avoid unstable decisions during low traffic.

## **10.5 Can a low-traffic service remain CLOSED even when every request fails?**

Yes.

Suppose:

- Minimum calls: 20.
- Only five requests have occurred.
- All five failed.

The failure rate is 100%, but the minimum-call requirement has not been satisfied.

The breaker may remain CLOSED.

This is an important limitation of statistical failure detection.

For low-traffic services, consider whether a consecutive-failure policy or a separate health signal is more appropriate.

# **11. Circuit breaker state transitions and concurrency**

This topic matters in high-throughput distributed systems.

## **11.1 Can multiple threads try to open the circuit simultaneously?**

Yes.

Suppose multiple requests fail at approximately the same time.

Several threads may independently observe that the failure threshold has been exceeded.

The breaker must coordinate the state transition safely.

A correct implementation should avoid inconsistent state updates.

## **11.2 Can two requests simultaneously trigger OPEN → HALF_OPEN?**

They may attempt to do so.

The implementation must ensure that the transition and permitted-call accounting remain consistent.

For example, if only three recovery calls are allowed, concurrent requests must not accidentally admit more than the configured limit.

## **11.3 Is the circuit breaker state shared across threads?**

Usually, within a single circuit-breaker instance, the state and metrics are managed using thread-safe mechanisms.

However, the exact concurrency guarantees are implementation-specific.

## **11.4 Does the breaker state automatically synchronize across service instances?**

No.

This is a critical distributed-systems distinction.

Suppose an application has five instances:

- Instance A
- Instance B
- Instance C
- Instance D
- Instance E

Each instance may have its own circuit-breaker instance.

If the payment dependency fails:

- Instance A may transition to OPEN.
- Instance B may remain CLOSED.
- Instance C may transition to OPEN.
- Instance D may have insufficient observations.
- Instance E may remain CLOSED.

This can happen because each instance observes a different set of requests and maintains its own local statistics.

A local circuit breaker is not automatically a distributed state machine.

# **12. Local circuit breaker versus distributed circuit breaker state**

## **12.1 Local state**

A local circuit breaker maintains state within an application instance.

Advantages:

- Low latency.
- No coordination network call.
- Simple architecture.
- No shared-state dependency.
- Independent decisions.

Disadvantages:

- Different instances may make different decisions.
- Each instance sees only its own traffic.
- Some instances may send traffic while others reject it.
- Low-volume instances may take longer to detect failures.

## **12.2 Shared or distributed state**

A distributed circuit-breaker design attempts to coordinate health information across multiple instances.

For example, a shared state could be maintained using a central coordination service.

Potential advantages:

- More consistent decisions across instances.
- Aggregated observations.
- Faster detection when traffic is distributed.

Potential disadvantages:

- Coordination overhead.
- Additional network dependency.
- Increased operational complexity.
- Potential consistency problems.
- A centralized component can become a bottleneck or failure point.

## **12.3 Which approach is generally preferable?**

For many microservice architectures, local circuit breakers are preferable because they are fast and independent.

A centralized mechanism can be useful when coordinated admission decisions are necessary, but it introduces additional complexity.

A principal engineer should justify distributed coordination rather than assume that all breaker states must be globally synchronized.

# **13. Circuit breaker states in Kubernetes deployments**

Kubernetes introduces another layer of operational behavior.

Suppose a service runs with 10 pods.

Each pod has its own application process and circuit-breaker instances.

## **13.1 What happens when one pod opens its breaker?**

Only the relevant breaker instance is affected.

Other pods may continue sending requests to the dependency.

## **13.2 What happens when a pod restarts?**

An in-memory circuit-breaker state is typically lost.

The restarted instance may begin with a fresh CLOSED state and no accumulated observations.

This means it can send traffic to a dependency that is still unhealthy.

## **13.3 Can Kubernetes readiness probes replace circuit breakers?**

No.

Readiness probes and circuit breakers solve different problems.

| Mechanism       | Responsibility                                          |
| --------------- | ------------------------------------------------------- |
| Readiness probe | Determines whether a pod should receive traffic         |
| Liveness probe  | Determines whether a container should be restarted      |
| Circuit breaker | Controls calls to a downstream dependency               |
| Startup probe   | Determines whether an application has completed startup |

A failing downstream dependency does not automatically mean the application pod itself should become unready.

Making readiness depend indiscriminately on downstream health can cause unnecessary pod removal and cascading availability problems.

## **13.4 Should an OPEN circuit make the application pod unhealthy?**

Usually, not automatically.

The application may still serve requests that do not depend on the unhealthy downstream service.

For example:

- Product catalog operations work.
- User profile operations work.
- Payment operations are degraded.

Marking the entire pod unhealthy because the payment circuit is OPEN may reduce overall application availability.

The correct decision depends on service responsibilities and failure semantics.

# **14. Circuit breaker state and retries**

Retries and circuit breakers are related but distinct mechanisms.

## **14.1 Retry while CLOSED**

Suppose a downstream call fails.

The retry policy may retry the operation.

Those attempts can contribute to circuit-breaker metrics depending on how the policies are composed and how the breaker observes calls.

This distinction matters because the breaker might observe:

- Each individual attempt.
- The overall retried operation.
- An outcome produced by an outer or inner decorator.

The actual result depends on policy composition.

## **14.2 Retry while OPEN**

A normal call through an OPEN circuit breaker is rejected immediately.

Repeated retries will not make the downstream service recover.

They may simply generate repeated local rejections.

Therefore, retry policies should be designed to respect circuit-breaker rejection.

## **14.3 Retry during HALF_OPEN**

Recovery probes should be carefully controlled.

If a single permitted call triggers multiple retries, the dependency may receive more traffic than expected.

For example:

- HALF_OPEN permits three calls.
- Each permitted call retries three times.

Potentially, the dependency receives nine attempts rather than three.

This is why retry and breaker composition must be understood.

## **14.4 Which should come first: retry or circuit breaker?**

There is no universally correct ordering independent of the desired semantics.

The ordering changes what the breaker measures.

**Breaker outside retry:**

- The breaker sees the overall retried operation.
- One logical request may contribute one final outcome.

**Retry outside breaker:**

- Each attempt may pass through the breaker.
- Individual failures can be recorded.
- OPEN rejections may interact with retry behavior.

The appropriate choice depends on whether the goal is to measure logical-operation failures or individual downstream attempts.

# **15. Circuit breaker state and timeouts**

Timeouts are essential to correct circuit-breaker behavior.

## **15.1 Why is a timeout needed?**

A downstream call may never return.

Without a timeout:

- A request can remain in flight.
- Threads can remain occupied.
- Connection resources can remain unavailable.
- HALF_OPEN recovery evaluation can be delayed.

## **15.2 Does OPEN cancel requests already in flight?**

No, not inherently.

The breaker blocks future admitted calls.

Existing calls need separate timeout or cancellation handling.

## **15.3 What happens when a request times out?**

A timeout may be classified as a failure by the breaker.

This depends on the configured exception classification and timeout mechanism.

It is important to ensure that the timeout is observed at the correct layer.

## **15.4 Can a timeout occur after the downstream operation has succeeded?**

Yes.

Consider a payment request.

1. The payment service processes the payment.
2. It commits the transaction.
3. The response is delayed or lost.
4. The caller times out.

The caller sees a failure, but the payment may have succeeded.

This is an ambiguous outcome.

The circuit breaker may record the timeout as a failure, but it cannot determine whether the business operation was committed.

This requires idempotency, transaction-status lookup, or reconciliation mechanisms.

# **16. Circuit breaker state and fallback**

The circuit breaker state influences fallback behavior.

## **16.1 Fallback in CLOSED**

The breaker is CLOSED, but an individual admitted call fails.

The application may invoke fallback.

Example:

A recommendation service fails for one request, so the application returns cached recommendations.

## **16.2 Fallback in OPEN**

The breaker rejects the request before it reaches the dependency.

The application may invoke fallback immediately.

Example:

A product recommendation request is rejected because the recommendation dependency is unhealthy, so the application returns cached results.

## **16.3 Fallback in HALF_OPEN**

A permitted recovery call fails.

The application may invoke fallback for that request while the breaker continues evaluating recovery.

## **16.4 Can fallback hide a circuit-breaker failure?**

Yes.

If the application always returns successful fallback responses, the API's external success rate may remain high even when the dependency is unhealthy.

This can obscure dependency failures unless the system exposes separate metrics for:

- Primary dependency success.
- Primary dependency failure.
- Fallback invocation.
- Fallback success.
- Fallback failure.

## **16.5 Can fallback itself cause overload?**

Yes.

Suppose a dependency is unavailable and 10,000 requests are redirected to a fallback.

If the fallback queries a database or cache that is already under pressure, it can create a second failure.

Fallback paths need their own resource and capacity considerations.

# **17. Circuit breaker state and failure classification**

Not every unsuccessful HTTP response should necessarily cause a state transition.

The breaker needs a clear failure-classification policy.

## **17.1 Technical failures**

Examples:

- Connection refused.
- Connection reset.
- DNS resolution failure.
- Socket timeout.
- Dependency server error.
- Unexpected transport exception.

These are often candidates for breaker failure accounting.

## **17.2 Business failures**

Examples:

- Insufficient account balance.
- Invalid coupon.
- Product unavailable.
- User not eligible.
- Payment declined by business rules.

These generally should not count as dependency-health failures.

A payment declined because the user lacks sufficient funds does not mean the payment service is unhealthy.

## **17.3 HTTP status classification**

Classification depends on the dependency contract.

| HTTP result | Possible classification                    |
| ----------- | ------------------------------------------ |
| 2xx         | Success                                    |
| 400         | Usually business/client failure            |
| 401         | Usually authentication/configuration issue |
| 403         | Usually authorization issue                |
| 404         | Often a legitimate result                  |
| 409         | Often a business conflict                  |
| 429         | Depends on rate-limiting semantics         |
| 500         | Often technical failure                    |
| 502         | Often technical failure                    |
| 503         | Often technical failure                    |
| 504         | Often technical failure                    |

Do not blindly classify every 4xx response as a breaker failure or every 5xx response as identical.

For example, a 429 might indicate the caller is exceeding the dependency's rate limit, which is operationally important, but the right response may be throttling or backpressure rather than simply opening a circuit.

# **18. Circuit breaker flapping**

## **18.1 What is flapping?**

Flapping occurs when a circuit repeatedly changes between OPEN, HALF_OPEN, and CLOSED because the dependency is unstable or the thresholds are poorly configured.

Example:

1. Dependency becomes unhealthy.
2. Breaker opens.
3. Dependency briefly recovers.
4. HALF_OPEN test calls succeed.
5. Breaker closes.
6. Full traffic resumes.
7. Dependency becomes unhealthy again.
8. Breaker opens again.

This cycle can repeat.

## **18.2 Why does flapping happen?**

Common reasons include:

- Recovery interval too short.
- Too many HALF_OPEN test calls.
- Failure threshold too sensitive.
- Dependency has unstable capacity.
- Traffic resumes too aggressively.
- Slow-call threshold is poorly calibrated.
- Retry amplification increases load.

## **18.3 How can flapping be reduced?**

Possible strategies:

- Increase the OPEN wait duration.
- Reduce permitted HALF_OPEN calls.
- Use appropriate timeouts.
- Calibrate failure thresholds.
- Use sensible minimum-call requirements.
- Apply rate limiting and backpressure.
- Gradually increase traffic after recovery where supported.
- Fix the underlying dependency capacity problem.

Do not solve every flapping problem by simply increasing the OPEN duration. That can hide the underlying issue and increase recovery latency.

# **19. Circuit breaker state and cascading failures**

This is one of the most important system-design applications.

Consider:

**API Gateway**

**Order Service**

**Inventory Service**

OPEN

**Checkout Service**

**Payment Service**

CLOSED

Suppose the inventory service becomes overloaded.

Without a circuit breaker:

- Order requests keep waiting.
- Threads are occupied.
- Connection pools become exhausted.
- The order service becomes slow.
- The API gateway experiences increased latency.
- Other operations can also become affected.

With a circuit breaker:

- The order service detects inventory failures.
- The inventory breaker opens.
- New inventory calls are rejected locally.
- Other independent operations can continue.
- The failure is contained to the affected dependency path, provided resources are properly isolated.

This is an important principal-level concept: circuit breakers support failure containment, but do not guarantee it. Resource isolation, timeouts, bounded queues, and bulkheads are also necessary.

# **20. Advanced state-machine edge cases**

These are useful for senior and principal-level interviews.

## **20.1 What if the dependency recovers before the OPEN wait duration expires?**

The breaker generally remains OPEN until its recovery policy allows a test.

It does not necessarily know that the dependency has recovered.

A separate health signal or administrative override may be used in some architectures.

## **20.2 What if the dependency remains unhealthy after HALF_OPEN?**

The breaker transitions back to OPEN if the recovery evaluation fails.

It waits before attempting recovery again.

## **20.3 What if the dependency recovers immediately after the breaker reopens?**

The breaker may not discover the recovery until the next evaluation opportunity.

This is an inherent trade-off between protecting the dependency and detecting recovery quickly.

## **20.4 What if no requests arrive after OPEN wait duration expires?**

The circuit may remain logically OPEN until a request triggers the transition to HALF_OPEN, depending on implementation.

Some implementations use scheduled transitions or automatic state changes.

Do not assume every implementation behaves identically.

## **20.5 What if a request arrives exactly when OPEN becomes eligible for HALF_OPEN?**

The breaker needs to handle concurrent state evaluation and request admission safely.

The request may trigger the transition and be admitted as a test call, or it may be rejected depending on timing and implementation semantics.

Correctness requires that permitted-call limits are respected.

## **20.6 What if a request succeeds while the breaker is CLOSED but another request fails?**

The successful and failed observations are both incorporated into the measurement policy.

The breaker evaluates the aggregate observations rather than treating one success as proof of health.

## **20.7 What if HALF_OPEN calls return mixed results?**

The configured evaluation criteria decide the outcome.

For example:

- Five permitted calls.
- Three successes.
- Two failures.

If the failure rate is 40% and the permitted failure threshold is 20%, the circuit may return to OPEN.

If the threshold is 50%, it may close, assuming other criteria are satisfied.

## **20.8 What if a HALF_OPEN request is cancelled by the caller?**

The result depends on how cancellation is represented and classified.

It might be:

- Recorded as a failure.
- Ignored as a caller-side cancellation.
- Treated according to an explicit exception policy.

This is an important reason to distinguish dependency failures from failures caused by the caller.

## **20.9 What if the application restarts during HALF_OPEN?**

For an in-memory breaker, the state and statistics are generally lost.

The restarted application may begin with a fresh breaker.

A durable or distributed state mechanism would behave differently, but adds complexity.

## **20.10 Can the circuit be OPEN even when the downstream dependency is healthy?**

Yes.

Examples:

- The dependency recovered but the breaker has not yet reached its next recovery evaluation.
- The breaker accumulated failures during an earlier incident.
- The caller has a network problem while the dependency itself is healthy.
- A forced-open administrative state is active.
- A stale or incorrect failure-classification policy is triggering the breaker.

Circuit state represents the breaker’s assessment, not absolute downstream health.

# **21. State observability and monitoring**

State transitions should be observable.

A production system should expose the current state and its changes.

## **21.1 Important metrics**

| Metric                    | Purpose                                                    |
| ------------------------- | ---------------------------------------------------------- |
| Current breaker state     | Shows CLOSED, OPEN, or HALF_OPEN                           |
| State transition count    | Measures how frequently state changes occur                |
| Failure rate              | Shows the proportion of failed calls                       |
| Slow-call rate            | Shows the proportion of slow calls                         |
| Successful calls          | Tracks successful dependency operations                    |
| Failed calls              | Tracks dependency failures                                 |
| Not-permitted calls       | Tracks calls rejected while OPEN or otherwise not admitted |
| HALF_OPEN permitted calls | Helps understand recovery evaluations                      |
| Fallback invocation count | Shows fallback usage                                       |
| Recovery time             | Measures how long recovery takes                           |

## **21.2 Why monitor not-permitted calls?**

An OPEN breaker can protect the dependency while rejecting a large number of application requests.

If not-permitted calls increase rapidly, it indicates that the dependency is unavailable from the application's perspective.

It also helps quantify the impact of the incident.

## **21.3 Why monitor state-transition frequency?**

Frequent transitions can indicate:

- Dependency instability.
- Incorrect thresholds.
- Aggressive recovery behavior.
- Retry amplification.
- Capacity problems.

A circuit that frequently opens and closes may need configuration changes or a dependency-level fix.

## **21.4 Logging state transitions**

A useful state-transition event should include:

- Dependency name.
- Circuit-breaker instance name.
- Previous state.
- New state.
- Transition timestamp.
- Failure rate.
- Slow-call rate.
- Evaluation window.
- Relevant configuration.
- Application instance or pod identity.

Avoid logging sensitive request data.

## **21.5 Distributed tracing**

A trace should help distinguish:

- A request rejected by an OPEN breaker.
- A request admitted by a CLOSED breaker.
- A recovery test call admitted during HALF_OPEN.
- A request that reached the dependency and timed out.
- A request that failed because of the downstream dependency.

This helps avoid confusing local circuit-breaker rejection with a real downstream network failure.

# **22. State behavior in service-mesh architectures**

Service meshes can implement resilience policies outside application code.

Examples include:

- Envoy-based service meshes.
- Istio.
- Linkerd, depending on its supported policies and architecture.

A service mesh may provide outlier detection or other mechanisms that remove unhealthy endpoints from load balancing.

However, **outlier detection is not identical to an application-level circuit breaker**.

| Application circuit breaker                      | Service-mesh outlier detection                      |
| ------------------------------------------------ | --------------------------------------------------- |
| Often protects a logical dependency operation    | Often evaluates individual upstream hosts/endpoints |
| Can use application-level failure classification | Often uses transport or HTTP-level signals          |
| Can integrate business-aware fallback            | Generally does not understand business fallback     |
| Can be scoped to a particular client operation   | Often operates at proxy/load-balancing level        |
| Can expose application-specific state            | Exposes proxy or mesh health decisions              |

A system may use both, but the policies must not conflict.

For example, if the mesh removes every endpoint and the application breaker also opens, recovery may require careful coordination.

# **23. State-machine design mistakes**

| Mistake                                             | Why it is problematic                         |
| --------------------------------------------------- | --------------------------------------------- |
| Treating OPEN as proof the dependency is down       | The breaker only has observed evidence        |
| Treating HALF_OPEN as fully recovered               | Recovery is still being evaluated             |
| Allowing unlimited HALF_OPEN calls                  | Can overload a recovering dependency          |
| Using no downstream timeout                         | Recovery probes can remain in flight too long |
| Treating every business error as dependency failure | Can open a healthy service's breaker          |
| Treating every success as a reset                   | Ignores sliding-window semantics              |
| Using too short an OPEN wait duration               | Can cause repeated recovery failures          |
| Using too long an OPEN wait duration                | Can prolong unnecessary degradation           |
| Assuming all pods share one state                   | Local breaker instances often differ          |
| Assuming restart preserves breaker state            | In-memory state is usually lost               |
| Using retries without understanding composition     | Can amplify downstream traffic                |
| Using fallback without monitoring                   | Can hide dependency outages                   |
| Making pod readiness depend on every dependency     | Can cause unnecessary service-wide removal    |

# **24. Principal-level design considerations**

At principal level, the discussion should move beyond naming states and explain the trade-offs in their design.

## **24.1 How should HALF_OPEN permitted calls be selected?**

The decision depends on:

- Dependency capacity.
- Normal traffic volume.
- Cost of an individual request.
- Business impact of failed calls.
- Whether requests have side effects.
- Whether the dependency has a safe health-check operation.

A recovery probe should not accidentally trigger duplicate payments, irreversible operations, or expensive business workflows.

Where possible, use safe, representative operations or read-only checks.

## **24.2 Should HALF_OPEN use real production traffic?**

There are two broad approaches.

**Approach A: Real application requests**

Advantages:

- Tests the actual business operation.
- Reflects real request paths.
- Avoids maintaining a separate health-check contract.

Disadvantages:

- A failed probe may affect a user.
- The operation may have side effects.
- The sample may not represent all operations.

**Approach B: Dedicated health checks**

Advantages:

- Can be read-only.
- Can avoid user-facing side effects.
- Can test a specific infrastructure dependency.

Disadvantages:

- A health endpoint can succeed while real business operations fail.
- It may not represent the full application path.
- It requires separate health-check semantics.

A dedicated health endpoint is not automatically a better recovery signal.

## **24.3 Should each endpoint have a separate breaker?**

Consider a payment service exposing:

- Authorize payment.
- Capture payment.
- Refund payment.
- Query transaction status.

If all operations share one breaker, failures in one operation can block the others.

For example, a refund endpoint may be failing while transaction-status queries continue working.

A separate breaker per operation can isolate failures more accurately.

However, too many breakers increase configuration and operational complexity.

The correct granularity depends on failure independence.

## **24.4 Should breaker state be shared across regions?**

Usually, regional isolation is valuable.

Suppose a service operates in three regions.

A failure in one region should not necessarily open breakers in every region.

A shared global breaker might create unnecessary cross-region impact.

Regional breakers can preserve independent behavior.

The decision depends on whether the dependency itself is regional or global.

## **24.5 How should breaker recovery interact with autoscaling?**

Autoscaling can change the traffic distribution and the volume observed by each breaker instance.

For example:

1. A dependency fails.
2. Existing instances open their breakers.
3. Autoscaling creates new instances.
4. New instances start with fresh breaker state.
5. Those instances begin sending traffic to the unhealthy dependency.

This can reintroduce load during an incident.

Potential solutions include:

- Conservative initial traffic.
- Appropriate startup behavior.
- Shared or external health signals where justified.
- Rate limiting at a broader boundary.
- Service-level traffic controls.

Do not assume autoscaling automatically improves resilience.

## **24.6 How should a breaker interact with an SLO?**

An SLO defines the expected reliability or latency of a service.

A breaker protects the application and its dependencies, but opening the breaker can itself create user-visible errors or degraded results.

Therefore, evaluate both:

- Dependency health.
- User-facing service health.

For example, a recommendation service might be unavailable while the e-commerce platform continues to meet its overall availability SLO because recommendations are optional.

A payment authorization dependency is different because payment processing is essential to checkout.

Circuit-breaker state alone is not a complete SLO indicator.

# **25. Interview scenarios and answers**

## **Scenario 1: The dependency has recovered, but the breaker remains OPEN. Why?**

Because the breaker does not necessarily know that the dependency recovered.

It may need to wait for the configured OPEN duration before entering HALF_OPEN and testing the dependency.

## **Scenario 2: The breaker is HALF_OPEN, but users still receive errors. Why?**

Because HALF_OPEN permits only limited test traffic.

Some requests may still be rejected, and permitted requests can still fail while recovery is evaluated.

## **Scenario 3: The breaker is CLOSED, but the dependency is unavailable. How is that possible?**

Possible explanations include:

- Insufficient observations.
- Minimum-call requirements not satisfied.
- Failures not classified correctly.
- A new failure that has not yet crossed the threshold.
- A different dependency instance or endpoint being unhealthy.

## **Scenario 4: One pod has OPEN state, while another has CLOSED state. Is that a bug?**

Not necessarily.

Local circuit breakers typically maintain independent state and metrics.

Different pods may observe different traffic and outcomes.

## **Scenario 5: Can a circuit breaker open even if all HTTP responses are successful?**

Yes.

If slow-call detection is enabled, successful but excessively slow calls can trigger OPEN.

## **Scenario 6: Why should HALF_OPEN calls be limited?**

To avoid overwhelming a dependency that may still be recovering.

## **Scenario 7: What happens if all HALF_OPEN probes succeed but the dependency fails again immediately afterward?**

The breaker can transition to CLOSED and later reopen when new observations satisfy its failure criteria.

Passing recovery evaluation does not guarantee future health.

## **Scenario 8: Should a 404 response open the circuit?**

Usually not if 404 is an expected business or resource-not-found result.

However, the correct classification depends on the dependency contract.

## **Scenario 9: Can a breaker be OPEN while the service itself is healthy?**

Yes.

The breaker may have stale failure observations, be waiting for its recovery interval, or be administratively forced open.

## **Scenario 10: Does a circuit breaker prevent cascading failures by itself?**

No.

It helps stop new calls to an unhealthy dependency, but does not automatically:

- Cancel in-flight calls.
- Release blocked threads.
- Bound request queues.
- Isolate connection pools.
- Prevent retry amplification.
- Guarantee fallback capacity.

It should be combined with timeouts, bulkheads, backpressure, rate limiting, and appropriate fallback behavior.

# **26. State-machine knowledge checklist**

Use this checklist to evaluate your understanding.

**Learning progress**

### **0/34**

**1. Core states**

Explain CLOSED state and its request lifecycle

Explain OPEN state and immediate rejection

Explain HALF_OPEN state and recovery evaluation

Explain the purpose of each primary state

Distinguish additional administrative states

**2. Transitions**

Explain CLOSED → OPEN conditions

Explain OPEN → HALF_OPEN timing

Explain HALF_OPEN → CLOSED conditions

Explain HALF_OPEN → OPEN conditions

Explain state transitions under mixed outcomes

**3. Metrics and configuration**

Explain failure-rate calculation

Explain slow-call-rate calculation

Explain minimum-call requirements

Compare count-based and time-based windows

Explain OPEN wait duration

Explain HALF_OPEN permitted-call limits

**4. Concurrency and distributed systems**

Explain concurrent state transitions

Explain in-flight calls during OPEN

Explain concurrent HALF_OPEN admission

Compare local and distributed breaker state

Explain breaker behavior across Kubernetes pods

Explain state loss after application restart

**5. Production behavior**

Explain retry and breaker composition

Explain timeout interaction

Explain fallback behavior in each state

Explain business versus technical failure classification

Explain circuit flapping

Explain observability and state-transition metrics

**6. Principal-level design**

Choose appropriate breaker granularity

Choose a recovery-probe strategy

Explain regional isolation

Explain autoscaling interactions

Relate breaker behavior to SLOs

Explain limitations and complementary resilience patterns

Reset progress

# **27. Final mental model**

Remember the state machine as a controlled traffic-admission mechanism:

CLOSED

**Normal operation**

Allow requests, monitor failures and latency, evaluate health.

Failure or slow-call threshold exceeded

OPEN

**Protect the system**

Reject new calls, invoke suitable fallback, wait for recovery interval.

Recovery evaluation becomes eligible

HALF_OPEN

**Test recovery**

Admit limited calls, evaluate success, failure, and latency.

CLOSED

Recovery criteria met

OPEN

Recovery criteria not met

**The principal-engineer perspective:** The most important question is not simply which state the breaker is in. It is whether the state machine admits the right amount of traffic, detects failures at the right speed, allows safe recovery, and protects the wider system without unnecessarily sacrificing availability.