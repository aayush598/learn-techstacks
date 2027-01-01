# Blue/Green Deployment — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Run two complete production environments (blue = current, green = new) and switch traffic atomically, enabling instant rollback.

## Plain-English explanation (read this first)
Keep two complete environments: Blue serves live traffic, Green runs the new version. After validating Green, flip the router or load balancer to it in one step. Rollback is flipping back to Blue — fast and low-risk — but you pay for double infrastructure during the switch and must handle in-flight calls and shared DB changes carefully.

## How it works — step by step
1. Deploy the new version to Green with matching config and secrets.
2. Run smoke tests, contract tests, and shadow traffic against Green.
3. Drain or proxy in-flight Blue requests before the flip.
4. Switch 100% of traffic to Green at the router/load balancer.
5. Keep Blue warm for a bake period, then retire it; use expand/contract for DB changes.

## Picture
```plaintext
Before:   Router -> [BLUE v1]  (100% traffic)
Prepare:  [GREEN v2] deployed + smoke/shadow tested against shared DB
Cutover:  Router -> [GREEN v2] (100% traffic); BLUE v1 kept warm
Rollback: Router -> [BLUE v1]  (instant, if DB changes are compatible)
```
```mermaid
flowchart LR
  R[Router / Load Balancer] -->|active| B[BLUE
v1]
  R -.->|standby| G[GREEN
v2]
  B --> DB[(Shared DB
compatible schema)]
  G --> DB
  SW[Cutover / Rollback Switch] -.-> R
```

## Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Blue environment | The currently live version. |
| Green environment | The fully provisioned new version. |
| Routing flip | Single switch sending all traffic to the other environment. |
| Instant rollback | Flipping back to the still-running old version. |
| Double capacity cost | Paying for two full fleets during the cutover. |
| Bake period | Time kept before retiring the old version. |
| In-flight drain | Letting active requests finish before shutdown. |
| DNS TTL | Caching delay that makes DNS-based flips slower. |
| Shared database migration | Schema must work for both versions during cutover. |
| Expand/contract | Add schema, switch version, then drop old schema. |

## Quick comparison

| Strategy | Blue/Green | Canary | Rolling | Principal call |
|---|---|---|---|---|
| Rollback | Instant routing flip | Fast (shift weight back) | Slower (roll back pods) | Blue/Green for highest-risk changes |
| Mixed versions | None at cutover (clean switch) | Yes (concurrent versions) | Yes | Blue/Green simplifies compatibility |
| Cost | ~2x during overlap | Small extra capacity | Minimal extra | Canary/Rolling for routine releases |
| DB constraint | Bidirectional compatible schema | Forward/backward compatible | Backward compatible | Expand/contract always required |

## Rules you must not break
- Both versions can read/write the shared datastore during cutover and rollback (expand/contract).
- Traffic switch is fast and reversible (seconds-minutes), not a DNS-cache-bound delay.
- Green is validated against production-equivalent traffic before receiving real users.

## Numbers and limits to remember
- Overlap cost: ~2x compute during the validation + rollback window; reduce by scaling blue down (but keeping it warm/startable) once green passes initial checks.
- Cutover target: <10s via load-balancer/service-mesh weight change; DNS TTL >=60s introduces unpredictable client caching during rollback.
- Observation window: keep blue warm for 30min-24h depending on release risk and error-budget policy before decommissioning.

## What breaks in production (and the fix)
- **Irreversible schema migration:** Green runs a destructive column drop; rollback to blue fails because blue's code expects the dropped column. *Fix:* Expand/contract migrations with a delayed contract phase after the rollback window.
- **Warm blue scaled to zero:** Blue was terminated to save cost; rollback now requires a full cold start under incident pressure. *Fix:* Keep blue warm (minimum instances) until the observation window expires.
- **Stateful background workers:** Blue and green both consume from the same queue, splitting work or processing messages with incompatible logic. *Fix:* Coordinate consumer groups/feature flags, drain blue before cutover, and version event handlers.

## What to measure
- traffic_weight_blue_vs_green and cutover/rollback_duration_seconds.
- green_vs_blue_slo_comparison (error rate, p99, business KPIs) during observation.
- blue_warm_instance_count and rollback_readiness (last successful rollback drill).
- schema_compatibility_violations in migration CI.

## Security and privacy in plain words
- Both environments need identical security posture (IAM, network policies, secrets, WAF) — a misconfigured green that skips auth/rate limits is a breach on cutover.
- Keep credentials/secrets environment-scoped yet consistent in policy; never hardcode production secrets in green config.

## Real-world examples
1. Blue/Green is a classic continuous-delivery pattern documented by Martin Fowler and widely implemented by AWS Elastic Beanstalk, Cloud Foundry, and Kubernetes tooling (Argo Rollouts/Flagger).
2. High-risk platform or database-adjacent upgrades commonly use Blue/Green specifically because a single routing flip restores the known-good version without a redeploy.

## Fast interview answers

### Q1. What is the main hidden requirement of Blue/Green deployment?

**Answer:** Bidirectional compatibility of the shared database (and any shared queues/storage) during cutover and rollback. Both blue and green run against the same data, so schema changes must follow expand/contract — add first, migrate data, switch traffic, and only drop old structures after the rollback window. Without that, rollback is impossible.

### Q2. How is Blue/Green different from Canary release?

**Answer:** Blue/Green switches 100% of traffic from one complete environment to another in a single atomic cutover, so there is no mixed-version traffic and rollback is an instant flip. Canary gradually shifts a small percentage of users to the new version while most stay on the old, limiting blast radius and allowing SLO-based ramping, but it runs mixed versions concurrently and requires compatibility too.

### Q3. How do you handle background workers and queues during Blue/Green?

**Answer:** Queues are shared, so both versions may consume concurrently unless fenced. Options: drain blue consumers before cutover, use versioned consumer groups/topics, or gate message handlers by feature flag so only green processes new messages while blue finishes in-flight work — with idempotent handlers for any overlap.

## Mistakes to avoid
- Destructive schema changes that break rollback to blue.
- Scaling blue to zero before the observation window, making rollback slow.
- Neglecting to validate green with production-like traffic before cutover.

## 1-minute sign-off checklist
- [ ] Two isolated environments with identical security/config posture.
- [ ] Fast L7/mesh traffic switch (not slow DNS-only cutover).
- [ ] Expand/contract schema compatibility verified in CI.
- [ ] Green validated via smoke/shadow tests before real traffic.
- [ ] Blue kept warm through observation window; rollback drill passed.
