# Retry strategies

> **Retry strategies** · Module 20 — Fault Tolerance Patterns

## The idea in plain words
Retrying a failed transient request can recover from brief glitches — but only if retries are bounded, delayed, and applied only to safe/transient failures.

## Why you care
Naive retries are a leading cause of cascading outages: they multiply load on an already struggling dependency (retry storms). Well-designed retries improve reliability; poorly designed ones amplify incidents.

## Rules for good retries
1. **Retry only transient errors:** timeouts, 429, 502/503/504, connection resets — never 4xx permanent errors.
2. **Only idempotent operations** (or use an idempotency key for POST) to avoid duplicate side effects.
3. **Bound attempts:** a small max (e.g. 2–3 retries) plus a **retry budget** (≤10% of traffic).
4. **Backoff + jitter:** wait with exponential growth and randomization to avoid synchronization.
5. **Respect `Retry-After`** on 429/503 and honor the caller's deadline.
6. **Pair with circuit breaker & timeout** so you don't retry a dead dependency.

## Picture the flow
```text
Request -> fails with transient error + time left in budget?
   -> wait backoff+jitter -> retry (<= max attempts) -> success or fail fast
```

## A concrete example
A client retries 503s up to 2 times with 100–400 ms exponential backoff + full jitter, only for idempotent GETs, and stops if the retry budget or overall 800 ms deadline is exhausted.

## Common mistakes
- Retrying non-idempotent writes without an idempotency key (double charges/orders).
- Immediate retries with no backoff/jitter → thundering herd.
- Unbounded retries that keep load high long after the dependency is dead.

## What to watch (metrics)
- Retry rate (% of requests retried), retry-budget usage, retry-amplified load, success-after-retry rate.

## 30-second interview answer
"I retry only transient errors on idempotent operations, bounded by a small attempt count and a retry budget, with exponential backoff + jitter and deadline awareness, paired with a circuit breaker — so retries help without amplifying an outage."
