# Canary Release — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Roll out a new version to a small, representative slice of traffic first, analyze SLOs against the old version, and ramp gradually or abort.

## Plain-English explanation (read this first)
Instead of switching everyone at once, send a small slice of real traffic (say 1%) to the new version and compare its SLOs against the old version. If 5xx, latency, and business metrics stay clean, ramp 1% → 5% → 25% → 100%. A bad deploy affects only the canary group and can be aborted automatically.

## How it works — step by step
1. Route a deterministic cohort (internal users, then 1% of tenants) to the new version.
2. Compare canary vs baseline on 5xx, p99, error-budget burn, and business metrics.
3. Define automatic abort thresholds before starting.
4. Ramp in stages with an observation window at each step.
5. Control feature flags separately and audit every flag change.

## Picture
```plaintext
Stable v1 (99%) + Canary v2 (1%)
  -> compare SLI(v2) vs SLI(v1) over 10-30min (error rate, p99, conversion)
  -> if guardrails pass: 5% -> 25% -> 50% -> 100%; if fail: 0% (auto rollback)
  sticky cohort routing: same user stays on same version
```
```mermaid
flowchart LR
  R[Router / Mesh
weighted routing] -->|99%| V1[Stable v1]
  R -->|1% → ramp| V2[Canary v2]
  V1 --> M[Metrics / SLO Analysis]
  V2 --> M
  M -->|guardrail pass| RAMP[Increase Weight]
  M -->|guardrail fail| ABORT[Rollback to 0%]
```

## Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Canary cohort | The small group receiving the new version first. |
| Baseline | The old version's metrics used for comparison. |
| Ramp schedule | Planned traffic percentages and wait times. |
| Automatic abort | Guardrail that halts/rolls back on breach. |
| SLO guardrail | Abort rule tied to user-facing error/latency budget. |
| Feature flag | Runtime switch decoupled from deployment. |
| Deterministic routing | Same user stays on the same version. |
| Blast radius | Percentage of users exposed to a bad release. |
| Shadow traffic distinction | Shadow discards replies; canary serves real users. |
| Progressive delivery | Incremental exposure with measured gates. |

## Quick comparison

| Strategy | Canary | Blue/Green | Principal call |
|---|---|---|---|
| Exposure | Gradual % of users | All users at one cutover | Canary limits blast radius during ramp |
| Analysis | Statistical v2-vs-v1 comparison | Pass/fail before cutover | Canary catches issues under real mixed load |
| Rollback | Set weight to 0% | Flip router to blue | Both fast; canary needs weighted routing |
| Traffic need | Needs enough volume for significance | Works at any volume | Low-traffic services may prefer Blue/Green |

## Rules you must not break
- Canary traffic is sticky per user/tenant to avoid version flapping mid-session.
- Promotion/rollback decisions are driven by compared SLOs with adequate sample size.
- Concurrent versions have compatible data/API contracts and automated rollback.

## Numbers and limits to remember
- Typical ramp: 1% (or internal users) → 5% → 25% → 50% → 100% with 10-30min dwell per step; adjust by risk and release frequency.
- Sample-size guard: at 1% of 100 RPS (~1 RPS), a 1% error-rate regression needs hours to detect — start at a percentage that yields statistically meaningful traffic or use shadow traffic first.
- Guardrail example: abort if canary 5xx > baseline + 0.5pp over 5min (with >=1,000 requests) or p99 > baseline × 1.2, or error-budget burn >2x.

## What breaks in production (and the fix)
- **Small-sample false confidence:** 1% traffic is too low to detect a rare regression; canary passes and full rollout breaks. *Fix:* Compute minimum sample size from baseline error rate and effect size; ramp faster for low-traffic services or supplement with shadow testing.
- **Non-sticky routing:** A user hits v2 on one request and v1 on the next; incompatible session state causes spurious errors. *Fix:* Hash on stable user/tenant ID and align sticky routing with load balancers/mesh.
- **No automated abort:** Canary metrics degrade but nobody is watching; the ramp continues on a schedule. *Fix:* Automated analysis with hard guardrails and weight-to-zero rollback integrated into the pipeline.

## What to measure
- traffic_weight_by_version and cohort_stickiness_violation_rate.
- canary_vs_baseline_delta for error rate, p99 latency, and business KPIs.
- canary_analysis_decisions (promote/abort) and rollout_duration.
- rollback_count and error_budget_consumed_per_release.

## Security and privacy in plain words
- Canary routes real user data to the new version — apply identical authN/authZ, encryption, PII handling, and audit controls to canary instances; a canary must not be a security-exempt environment.
- Feature flags used in canaries are privileged controls; gate changes with approvals and audit logs.

## Real-world examples
1. Netflix and Google pioneered automated canary analysis; Kubernetes ecosystems use Argo Rollouts, Flagger, and Istio weighted routing to implement progressive delivery.
2. A common sequence is shadow traffic for read parity, internal-user canary, then 1%→100% ramp with automated SLO comparison before decommissioning the old version.

## Fast interview answers

### Q1. How do you decide canary percentage and dwell time?

**Answer:** From traffic volume and the detectable effect size: ensure enough requests at the canary weight to statistically distinguish a meaningful regression from noise (e.g. >=1,000 requests and several minutes of multi-window metrics), then choose dwell time to cover representative traffic patterns and delayed failures (background jobs, cache expiry). Low-traffic services may need larger initial weights or Blue/Green.

### Q2. Why is sticky routing important in a canary?

**Answer:** If requests from one user bounce between v1 and v2, incompatible session/schema expectations produce false errors and distort comparison metrics. Hashing on a stable user/tenant ID keeps a user's journey on one version so the canary measures a coherent experience.

### Q3. What metrics should gate canary promotion?

**Answer:** User-facing SLOs compared against a concurrent baseline cohort: error rate/5xx, p95/p99 latency, saturation, and key business KPIs (conversion, checkout success), with minimum sample size and statistical guardrails. Include an overall error-budget burn check and automatic rollback to 0% weight on breach.

## Mistakes to avoid
- Time-based ramping with no metric comparison or automatic abort.
- Per-request random routing causing version flapping within a user session.
- Running canaries at traffic levels too low to detect regressions.

## 1-minute sign-off checklist
- [ ] Sticky cohort routing by stable user/tenant key.
- [ ] Automated canary-vs-baseline SLO/KPI analysis with minimum sample size.
- [ ] Defined ramp steps, dwell times, and automatic rollback to 0%.
- [ ] Backward-compatible schema/API/event contracts for concurrent versions.
- [ ] Identical security posture and audited routing/flag controls.
