# Graceful degradation

> **Graceful degradation** · Module 20 — Fault Tolerance Patterns

## The idea in plain words
Graceful degradation keeps core functionality working when a non-essential dependency fails, trading richness for availability instead of returning a full outage.

## Why you care
Users would rather see a slightly reduced experience than an error page. Degradation protects revenue and trust during partial failures (e.g. recommendations down, checkout still works).

## How it works, step by step
1. Rank features by business criticality (core vs nice-to-have).
2. Define a fallback for each optional dependency (cached data, static list, default value, skip section).
3. Pair with timeouts and circuit breakers so degradation triggers fast.
4. Emit a clear degraded signal (metric/log/flag) — never silently hide the failure.
5. Restore full functionality automatically when the dependency recovers.

## Picture the flow
```text
Request -> core path always required
   optional dependency fails/times out -> fallback (cache/default/skip) -> degraded response
   (degraded metric + alert; auto-recover on dependency health)
```

## A concrete example
An e-commerce product page skips live personalized recommendations and shows cached popular items when the recommendation service is down, while product details, price, and Add-to-Cart work normally.

## Common mistakes
- Degrading core paths (e.g. accepting orders without validating payment).
- Serving stale cached data with no staleness bound or indicator.
- No alert on degraded mode, so the outage goes unnoticed for days.

## What to watch (metrics)
- Degraded-request rate, fallback rate, cache staleness, core-path error rate, recovery time.

## 30-second interview answer
"Graceful degradation ranks features by criticality and substitutes bounded fallbacks (cache, defaults, skip) for failed optional dependencies, protecting core flows while emitting degraded metrics — never silently hiding the failure."
