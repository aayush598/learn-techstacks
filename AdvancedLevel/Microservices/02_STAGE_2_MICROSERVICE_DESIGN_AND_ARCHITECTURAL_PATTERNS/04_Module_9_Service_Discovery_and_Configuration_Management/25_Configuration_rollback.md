# Configuration rollback

> **Configuration rollback** · Module 9 — Service Discovery and Configuration Management

## The idea in plain words
Configuration rollback restores the previous known-good settings when a new config change causes errors — ideally fast, automated, and without redeploying code.

## Why you care
Dynamic config can hit the whole fleet in seconds, so a bad change can cause an outage just as fast. A fast, reliable rollback is your primary safety net for config-driven incidents.

## How it works, step by step
1. Keep prior config versions readily available (versioned store/Git) with the active version recorded.
2. Detect regression via SLIs or automated rollout gates (error rate, latency, business KPIs).
3. Trigger rollback by reactivating the previous version (or auto-halt stops the rollout).
4. Push/refresh the reverted config to affected instances; verify health recovers.
5. Audit the incident and fix validation/gates so it can't recur.

## Picture the flow
```text
New config v42 -> SLI regression -> reactivate v41 -> fleet refreshes -> recover
   (automated gate can halt mid-rollout before 100%)
```

## A concrete example
A new timeout causes a spike in 504s; AppConfig's automated rollback alarm reverts to the prior version within a minute, and error rates return to baseline.

## Common mistakes
- No saved previous version or slow manual undo while the outage worsens.
- Rolling back config when the real cause was a code deploy or dependency failure (misdiagnosis).
- Rollback that itself isn't validated, reintroducing an old bug.

## What to watch (metrics)
- Time-to-rollback (MTTR for config), rollback frequency, error recovery after revert.

## 30-second interview answer
"I keep versioned known-good configs and use automated SLI gates to halt or revert a bad change quickly, then verify recovery and audit. Fast rollback is the essential safety net because dynamic changes propagate to the whole fleet in seconds."
