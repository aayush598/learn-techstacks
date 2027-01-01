# Adaptive concurrency

> **Adaptive concurrency** · Module 20 — Fault Tolerance Patterns

## The idea in plain words
Adaptive concurrency automatically adjusts the number of in-flight requests allowed to a dependency based on observed latency, finding the saturation point dynamically instead of using a fixed guess.

## Why you care
A hard-coded concurrency limit is either too low (wasting throughput) or too high (causing queues and timeouts), and becomes wrong as capacity or downstream health changes. Adaptive limits track the true sweet spot in real time.

## How it works (e.g. TCP Vegas / gradient / AIMD)
1. Track **minimum smoothed RTT** (unloaded latency) and current RTT.
2. Estimate concurrency limit ≈ `minRTT × successful throughput` (Little's Law at the knee).
3. If current latency rises above `minRTT × factor` (queue building), reduce the limit; if healthy, probe upward slowly.
4. Additive-increase / multiplicative-decrease (AIMD) keeps it stable and fair.
5. Reject/fail fast requests beyond the current limit; use jitter to avoid oscillation.

## Picture the flow
```text
Measure minRTT & current RTT -> queueing detected? -> decrease limit (AIMD)
   healthy -> slowly increase limit -> always stay near the latency knee
```

## A concrete example
Netflix's concurrency-limiter raises the allowed in-flight calls to a DB while latency stays near 5 ms, and quickly cuts it when latency creeps toward 20 ms, preventing a queue buildup.

## Common mistakes
- Only using concurrency caps (static) with no feedback from latency.
- Reacting to average latency instead of smoothed min/current comparison (too noisy).
- Oscillating limits with no smoothing or AIMD damping.

## What to watch (metrics)
- Estimated concurrency limit over time, latency vs minRTT, throughput, rejections, oscillation frequency.

## 30-second interview answer
"Adaptive concurrency continuously estimates the dependency's knee from minRTT and observed latency (Little's Law + AIMD), shrinking the in-flight limit when queues build and probing up when healthy — avoiding static, stale concurrency caps."
