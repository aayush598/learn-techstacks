# Graceful Degradation — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Intentionally reduce non-essential functionality under stress or partial failure so core user journeys remain available within the SLO.

## Plain-English explanation (read this first)
Under stress or partial outage, deliberately turn off optional features so the critical journey keeps working. On a shopping site, browsing and checkout stay alive while recommendations, reviews, and analytics are disabled or delayed. This is a product decision made before the incident, not an improvised panic switch.

## How it works — step by step
1. Classify features with product owners as Critical / Important / Optional.
2. Define each optional feature's degraded mode: off, cached, or async.
3. Wire feature flags and priority queues for fast, reversible toggling.
4. Set trigger conditions (SLO burn, saturation, dependency failure).
5. Communicate degradation honestly and track user-facing SLIs.

## Picture
```plaintext
Normal:     Browse + Search + Checkout + Recommendations + Reviews + Personalization
Degraded 1: disable Recommendations, Reviews (optional features off)
Degraded 2: static catalog pages, no personalization; Checkout fully functional
Underlying: feature flags + priority queues + circuit breakers + load shedding
```
```mermaid
flowchart LR
  M[Capacity / SLO Signals] --> D[Degradation Controller
or Runbook/Flags]
  D -->|level 1| OFF1[Disable Optional Features]
  D -->|level 2| OFF2[Serve Static / Simplified Paths]
  D -->|protect| CORE[Critical Journey:
Browse + Checkout]
  CORE --> U[User
with clear status]
```

## Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Graceful degradation | Reducing nonessential function to protect core function. |
| Critical / Important / Optional | Priority tiers agreed with the business. |
| Feature flag | A runtime switch to turn behavior on/off. |
| Priority queue | Processing critical work ahead of optional work. |
| Degraded mode | The explicitly reduced behavior. |
| Load shedding distinction | Shedding rejects work; degradation reduces features. |
| Fail open vs fail closed | Whether failure permits or blocks the action. |
| User-facing SLI | Measures what customers actually experience. |
| Reversibility | Ability to restore full function quickly. |
| Product decision | Which features matter most is a business call. |

## Quick comparison

| Mode | Tier 0 (Critical) | Tier 1 (Deferrable) | Tier 2 (Optional) | Principal call |
|---|---|---|---|---|
| Normal | Full | Full | Full | Baseline |
| Reduced | Full | Cached / slower | Off |  shed optional first |
| Minimal | Full (simplified) | Queued / off | Off | Protect revenue + trust |
| Recovery | Full | Replay backlog | Gradual ramp | Hysteresis + canary |

## Rules you must not break
- Tier 0 user journeys remain within SLO at every degradation level.
- Degradation is triggered by explicit, measurable signals and is reversible.
- Users/operators are informed; degraded output is labeled, never disguised as normal.

## Numbers and limits to remember
- Trigger example: enter 'reduced' when p99 > 1.5× SLO for 5min OR fast error-budget burn; enter 'minimal' when saturation >85% or Tier 0 p99 breaches SLO; exit only after 15min stability.
- Capacity reclaim example: disabling recommendations + reviews can cut fan-out by 40-60% and free DB/broker capacity for checkout during a traffic spike.
- Recovery backlog: deferrable work queued during degradation must be replayed within a defined window (e.g. <1h) with idempotent handlers.

## What breaks in production (and the fix)
- **Ad-hoc degradation during incidents:** Engineers disable random features manually under pressure with no runbook, breaking a hidden dependency of checkout. *Fix:* Pre-defined tiers, tested flags, and game-day drills with product sign-off.
- **Degradation flapping:** Auto-toggling on a noisy metric oscillates between modes, making behavior worse than staying in one mode. *Fix:* Hysteresis, minimum dwell time, smoothed signals, and manual override.
- **Hidden coupling to 'optional' features:** Checkout actually depends on the recommendation service for a promo code; turning it off breaks checkout. *Fix:* Map real dependencies via tracing and contract tests before classifying a feature optional.

## What to measure
- current_degradation_level and degradation_transition_total with trigger reason.
- tier0_slo_compliance and tier0_p99 during degraded modes (the core proof).
- shed_feature_rate and deferred_work_queue_depth / replay_lag.
- recovery_time_to_normal and flag_propagation_latency.

## Security and privacy in plain words
- Degradation must never disable security controls (authN/authZ, fraud checks, audit logging) to save capacity — protect or fail closed on those paths instead.
- Feature-flag systems that control degradation are privileged infrastructure: authenticated, audited, and protected from accidental global changes.

## Real-world examples
1. Netflix's 'degrade gracefully' practices disable non-critical features (e.g. personalized rows) while protecting playback, validated through Chaos Monkey/Fit tests.
2. Major retailers during peak sales intentionally disable reviews, recommendations, and non-essential personalization to keep browse and checkout within latency budgets.

## Fast interview answers

### Q1. How do you decide which features to turn off first under load?

**Answer:** I classify features into tiers with product/business owners based on user and revenue criticality, then verify actual dependencies with tracing so a 'optional' feature is not secretly required by checkout. Tier 2 enhancements (recommendations, analytics, reviews) shed first; Tier 0 journeys (auth, browse, checkout) get protected capacity and bulkheads.

### Q2. What is the difference between graceful degradation and load shedding?

**Answer:** Load shedding is the mechanism of rejecting excess requests (usually lowest-priority first) when overloaded. Graceful degradation is the broader product/system response: reducing functionality, serving simplified/static paths, and communicating status so the remaining traffic still gets a usable experience. Degradation uses shedding plus fallbacks, flags, and prioritized capacity.

### Q3. How do you prevent degradation from flapping during recovery?

**Answer:** Use smoothed signals, hysteresis thresholds (different enter/exit thresholds), a minimum dwell time per mode, and gradual ramping of restored features behind canaries. Always provide a manual override with clear ownership during incidents.

## Mistakes to avoid
- Unplanned, undocumented feature disabling during incidents.
- Turning off security/fraud/audit controls as a 'performance optimization'.
- No hysteresis, causing oscillation between normal and degraded modes.

## 1-minute sign-off checklist
- [ ] Features assigned tiers with product/business sign-off and dependency verification.
- [ ] Discrete degradation levels with measurable triggers and hysteresis.
- [ ] Tier 0 journeys protected by bulkheads/priority and tested under load.
- [ ] Honest user/operator status and deferred-work replay plan.
- [ ] Degradation modes exercised in game days; manual override available.
