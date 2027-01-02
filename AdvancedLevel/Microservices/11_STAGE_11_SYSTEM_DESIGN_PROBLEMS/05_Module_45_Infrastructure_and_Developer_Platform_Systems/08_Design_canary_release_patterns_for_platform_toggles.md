# Design canary release patterns for platform toggles

> **Design canary release patterns for platform toggles** · Module 45 — Infrastructure and Developer Platform Systems

## The idea in plain words
A canary release gradually exposes a new version of a platform service to a small subset of users or traffic before a full rollout, enabling observation of real‑world impact before committing to a wide release.

## Why you care
Releasing new code or configuration to all users at once risks widespread outages; canary releases limit risk, provide early feedback on metrics (error rate, latency, business KPIs), and allow a quick rollback if anomalies appear.

## Key patterns
1. **Percentage‑based canary:** route 1 %–5 % of traffic to the new version; monitor for a defined window (e.g., 15 min); if metrics are healthy, increase to 10 %, 25 %, … up to 100 %.
2. **Canary with feature flags:** wrap the new functionality behind a flag; the canary releases the code but the flag keeps it off for most users until explicitly turned on.
3. **Canary with automated rollback:** set thresholds (e.g., error rate > 2 % or latency p99 > 2 s) that trigger an automatic traffic shift back to the stable version.
4. **Regional canary:** run the canary in one region first, then roll out to other regions once stability is confirmed.

## Picture the flow
```text
Stable v1 → Canary v2 (5% traffic) → Monitor 5 min → Healthy → Increase to 25% → … → 100% → Unhealthy → Auto‑rollback to v1
```

## A concrete example
A platform deploys a new version of the recommendation service via Istio's `VirtualService` with a 5 % traffic split; after 10 min, error rate remains < 0.5 %, so the split is increased to 20 %; if 5xx jumps to 5 %, Istio automatically routes 100 % back to v1.

## Common mistakes
- Setting the canary percentage too high too quickly, exposing too many users to potential bugs.
- Not defining clear success criteria (what error rate, latency, or business metric triggers promotion or rollback).
- Forgetting to clean up feature flags after the canary is fully promoted.

## What to watch (metrics)
- Error rate, latency p99/p95, business KPI delta, canary promotion/rejection counts, rollback frequency.

## 30-second interview answer
"A canary release gradually shifts traffic from the stable version to a new version, monitoring key metrics; I use percentage‑based splits, automated rollback thresholds, and feature flags, watching error rate and latency to decide when to promote or roll back."
