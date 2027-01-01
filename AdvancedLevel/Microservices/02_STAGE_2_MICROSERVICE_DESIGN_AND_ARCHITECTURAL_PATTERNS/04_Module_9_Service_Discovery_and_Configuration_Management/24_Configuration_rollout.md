# Configuration rollout

> **Configuration rollout** · Module 9 — Service Discovery and Configuration Management

## The idea in plain words
Configuration rollout is the controlled, staged delivery of a config change across instances — canary first, then progressively to the whole fleet — while watching for bad effects.

## Why you care
A bad config can break every instance instantly. Staged rollout with health gates catches problems on a small slice so you can stop or roll back before the entire fleet is affected.

## Rollout strategy
1. **Validate & version** the change first.
2. **Canary/targeted cohort:** apply to a small percentage or specific instances/region.
3. **Monitor SLIs:** error rate, latency, saturation, business metrics vs baseline.
4. **Progressive steps:** 1% → 10% → 50% → 100%, gated on health checks (auto-halt on regression).
5. **Complete & clean up:** record active version, retire superseded config.

## Picture the flow
```text
Validate -> 1% canary -> SLI check -> 10% -> 50% -> 100%
   (any regression: auto-halt + rollback to previous version)
```

## A concrete example
AWS AppConfig rolls a new `rate_limit` to 5% of instances, watches 5xx and latency for 2 minutes, then proceeds to 100% — automatically halting if 5xx rises.

## Common mistakes
- Big-bang config push to all instances with no canary or monitoring gate.
- No rollback automation or version tracking during rollout.
- Refresh storms from synchronized polling (add jitter).

## What to watch (metrics)
- Rollout progress %, SLI delta per cohort, auto-halt/rollback events, version skew during rollout.

## 30-second interview answer
"I roll out config progressively — canary cohort first, then gated steps to 100% — with automated SLI checks that halt and roll back on regression, plus jitter to avoid refresh storms."
