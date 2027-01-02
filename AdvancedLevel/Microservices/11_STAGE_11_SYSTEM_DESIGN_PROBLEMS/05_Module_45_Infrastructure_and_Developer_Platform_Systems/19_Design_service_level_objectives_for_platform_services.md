# Design service level objectives for platform services

> **Design service level objectives for platform services** · Module 45 — Infrastructure and Developer Platform Systems

## The idea in plain words
Service Level Objectives (SLOs) define measurable, testable goals for platform service reliability and performance; they provide a quantitative basis for decision‑making, alerting, and post‑incident retrospectives.

## Why you care
Without explicit SLOs, reliability is subjective; teams either over‑engineer (wasting resources) or under‑engineer (user‑visible outages). SLOs give a shared language between product, engineering, and ops to balance feature speed with stability.

## SLO construction
1. **Identify user‑visible services:** which services directly affect the user experience?
2. **Select SLO metrics:** latency (p99, p95), error rate (5xx rate), availability (percentage of successful requests), freshness (data freshness SLO).
3. **Set target values:** e.g., "99.9% of requests have p99 latency < 500 ms over a 30‑day rolling window".
4. **Error budget:** `100% – SLO percentage` gives the allowable error budget; teams can spend this budget on feature velocity or conserve it for reliability.
5. **Alerting:** alert when the error budget is depleted below a threshold (e.g., 20% remaining) to give proactive warning before SLO breach.
6. **Post‑incident:** retrospectives tie incident root causes to SLO breaches and action items.

## Picture the flow
```text
Service → Metrics (Prometheus) → SLO calculation (rolling window) → Error budget gauge → Alert when budget < 20% → Incident → Retrospective → SLO adjustment
```

## A concrete example
A checkout service SLO: "99.9% of checkout requests complete within 500 ms over a 30‑day window"; the error budget is 0.1%; when the budget drops to 80% (i.e., 20% of the allowance spent), an alert fires; the team decides to pause feature flags and focus on reliability until the budget replenishes.

## Common mistakes
- Setting SLOs that are too aggressive (impossible to maintain) or too lax (no reliability guardrails).
- Ignoring the error budget when making feature‑release decisions.
- Using vanity metrics (e.g., "99.9% of pings successful") that don't reflect user‑visible reliability.

## What to watch (metrics)
- Error budget remaining %, SLO compliance rate, alert firing rate, incident count correlated to SLO breaches, feature deployment frequency vs error budget spend.

## 30-second interview answer
"SLOs define measurable reliability goals (latency, error rate, availability) with an associated error budget; I set target values based on user impact, monitor error budget consumption, and use alerts to balance feature velocity with reliability."
