# Retry budgets

> **Retry budgets** · Module 20 — Fault Tolerance Patterns

## The idea in plain words
A retry budget caps retries as a share of total traffic (e.g. retries may be at most 10% of original requests), so even if many calls fail, retry load can't grow without bound.

## Why you care
Per-request retry limits still allow a fleet to multiply load during a partial outage (each client retries independently). A global/per-service budget bounds total retry amplification, protecting the dependency from collapse.

## How it works, step by step
1. Count successful original requests as "tokens" earned into a budget (e.g. 10% of recent success volume).
2. Each retry consumes a token; when the budget is empty, fail fast without retrying.
3. Replenish continuously as new successes arrive (token bucket style).
4. Optionally prioritize retries for high-value requests or shorter elapsed time.
5. Combine with per-call max attempts, backoff/jitter, and deadlines.

## Picture the flow
```text
1000 original reqs -> budget = 100 retries
   failures -> retry while tokens > 0; tokens exhausted -> fail fast (no more load)
```

## A concrete example
Google's SRE guidance: keep retry budget at ~10% of requests; if a dependency degrades and 400 of 1000 calls fail, only 100 get retried, so load stays near normal (1.1×) instead of 1.4×+.

## Common mistakes
- Only per-request retry caps (no global bound on aggregate amplification).
- Budget too high (25–50% retries), which can keep a dying service down.
- Forgetting that retries consume the deadline of the original caller.

## What to watch (metrics)
- Retry budget utilization, retry traffic as % of total, load-amplification ratio, fail-fast rate when budget empty.

## 30-second interview answer
"A retry budget caps retries as a fraction of successful traffic (typically ~10%), so aggregate retry load stays bounded fleet-wide during an outage; combined with per-call max attempts, backoff+jitter, and deadlines, it prevents retry storms."
