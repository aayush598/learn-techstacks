# Feature flags

> **Feature flags** · Module 9 — Service Discovery and Configuration Management

## The idea in plain words
A feature flag is a runtime toggle that turns a capability on or off for specific users, tenants, regions, or percentages without deploying new code.

## Why you care
Flags decouple deploy from release: you can ship dark code, run canaries/A-B tests, target beta customers, and kill-switch a broken feature in seconds — dramatically reducing release risk.

## Types of flags
1. **Release flags:** hide unfinished features until ready; remove after launch.
2. **Experiment flags:** split traffic for A/B tests.
3. **Ops / kill-switch flags:** disable an expensive or failing path during incidents.
4. **Permission / entitlement flags:** gate features by plan or tenant (often longer-lived).

## How it works, step by step
1. Wrap the feature path in a flag check with a safe default.
2. Evaluate the flag using local SDK cache + targeting rules (user/tenant/percentage), with a consistent hash for sticky bucketing.
3. Change flags via a controlled UI/API with audit and staged rollout (1% → 10% → 100%).
4. Monitor error/latency/business metrics per cohort; roll back instantly if bad.
5. Retire stale flags to avoid technical debt.

## Picture the flow
```text
Request + user/tenant -> Flag SDK (local cache, sticky bucket) -> on/off
   -> staged rollout + per-cohort metrics -> instant kill-switch
```

## A concrete example
A new checkout flow is enabled for 5% of users, error and conversion metrics are compared against the control cohort, and a kill-switch disables it immediately if errors spike.

## Common mistakes
- Letting flags live forever (combinatorial testing nightmare; clean up after rollout).
- Remote evaluation on every request (latency + a flag-service SPOF — use local cache).
- No consistent bucketing, so a user flips between old and new experiences.

## What to watch (metrics)
- Flag evaluation latency, rollout cohort error/latency/business deltas, stale-flag count, kill-switch usage.

## 30-second interview answer
"Feature flags decouple deploy from release, enabling canaries, A/B tests, and instant kill-switches with targeting and staged rollout. I evaluate via a local-cached SDK with sticky bucketing, monitor per-cohort metrics, and retire flags aggressively."
