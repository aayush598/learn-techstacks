# Chaos engineering

> **Chaos engineering** · Module 20 — Fault Tolerance Patterns

## The idea in plain words
Chaos engineering deliberately injects controlled failures in production (or staging) to verify the system survives them and to uncover hidden weaknesses before real incidents do.

## Why you care
Resilience is a hypothesis, not a claim — you only know failover, timeouts, and fallbacks work if you've tested them under real failure. Chaos finds unknown SPOFs and stale assumptions safely.

## The disciplined process
1. **Define steady state** via measurable SLIs (error rate, p99, throughput).
2. **Form a hypothesis:** "killing one pod won't break checkout SLIs."
3. **Inject a controlled fault** in a bounded blast radius (canary/one AZ, small % of traffic).
4. **Verify** steady state holds (or rollback automatically if it doesn't).
5. **Learn & fix**, then expand scope over time; add **automated game days** and continuous chaos.

## Common experiments
- Kill instances/pods, fail an AZ, add latency/drop packets, fill disk, exhaust CPU/memory, kill a DB replica, break a dependency.

## Picture the flow
```text
Steady-state SLI -> hypothesis -> bounded fault injection -> observe -> pass: widen / fail: fix & rollback
   (abort guard + blast-radius cap always on)
```

## A concrete example
Netflix's Chaos Monkey randomly terminates instances in production; teams must design stateless, auto-healing services so no single instance loss affects SLIs.

## Common mistakes
- Running chaos without steady-state metrics, abort conditions, or blast-radius limits.
- Starting with catastrophic full-region failures instead of small controlled experiments.
- Treating it as a one-off event instead of continuous practice.

## What to watch (metrics)
- Experiments run, hypothesis pass/fail rate, MTTD/MTTR improvement, blast-radius guard triggers, recurring findings.

## 30-second interview answer
"Chaos engineering injects bounded, controlled failures to test the hypothesis that SLIs stay steady, with abort guards and small blast radius, then fixes what breaks. It turns resilience from assumption into verified behavior."
