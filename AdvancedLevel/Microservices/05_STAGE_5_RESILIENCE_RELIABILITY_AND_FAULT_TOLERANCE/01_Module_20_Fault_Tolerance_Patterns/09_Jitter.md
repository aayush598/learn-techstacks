# Jitter

> **Jitter** · Module 20 — Fault Tolerance Patterns

## The idea in plain words
Jitter adds randomness to retry and refresh delays so many clients don't act at the exact same instant — preventing synchronized bursts ("thundering herds").

## Why you care
When hundreds of clients all fail at once and all back off 100 ms, they all retry at once, re-overloading the recovering dependency. Jitter decorrelates them so recovery actually sticks.

## Common jitter strategies
1. **Full jitter:** `sleep = random(0, base × 2^attempt)` — most spread, least load.
2. **Equal jitter:** `sleep = base/2 + random(0, base/2)` — keeps some delay while spreading.
3. **Decorrelated jitter:** `sleep = random(base, prev_sleep × 3)` — smooth under high contention.
4. Apply also to TTLs, cache refreshes, health-check intervals, and cron schedules.

## Picture the flow
```text
No jitter:   100 clients fail --> all retry at t=100ms --> spike (fail again)
Full jitter: 100 clients fail --> retries spread across t=0..100ms --> smooth load
```

## A concrete example
After a brief Redis outage, 500 instances reconnect with `random(0, 2^attempt × 100ms)` instead of all at 100 ms, letting Redis recover without a reconnect storm.

## Common mistakes
- Exponential backoff without any jitter (classic synchronized herd).
- Using a shared/predictable random seed so clients still align.
- Forgetting jitter on periodic tasks (cache TTL expiry, metrics scrapes).

## What to watch (metrics)
- Retry/request arrival variance, thundering-herd spikes, recovery time after dependency restart.

## 30-second interview answer
"Jitter randomizes retry and refresh delays so clients don't synchronize into thundering herds; full jitter `random(0, base×2^attempt)` spreads load most and is my default for retries and TTLs."
