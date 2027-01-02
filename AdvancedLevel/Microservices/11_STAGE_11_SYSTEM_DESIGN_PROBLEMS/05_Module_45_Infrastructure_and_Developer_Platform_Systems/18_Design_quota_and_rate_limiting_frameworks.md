# Design quota and rate limiting frameworks

> **Design quota and rate limiting frameworks** · Module 45 — Infrastructure and Developer Platform Systems

## The idea in plain words
Quota and rate limiting frameworks control the amount of traffic or resources a consumer can use within a time window, protecting downstream services from overload and ensuring fair share across tenants; they are enforced at edge, service‑mesh, and API‑gateway layers.

## Why you care
Without quotas and rate limits, a single noisy tenant or a bursty workload can saturate downstream services, cause cascading failures, and degrade SLOs for all users; explicit frameworks provide predictability and SLA compliance.

## Framework components
1. **Quota:** a cap on total requests, bandwidth, or resource consumption per tenant, time period (second/minute/day), and reset mechanism; often tracked in a distributed store (Redis, etcd).
2. **Rate limiting:** per‑second or per‑minute request throttling based on token bucket, leaky bucket, or sliding window algorithms; often enforced at the API gateway or service mesh.
3. **Tiered limits:** different limits per service tier (free, pro, enterprise) or per‑application key; limits can be adjusted dynamically via admin UI.
4. **Graceful degradation:** when the limit is hit, return `429 Too Many Requests` with `Retry‑After` header; optionally serve a cached fallback or degraded functionality.
5. **Metrics & alerts:** quota usage %, rate‑limit hit rate, limit‑adjuster events; feed into observability dashboards.

## Picture the flow
```text
Client request → API gateway rate‑limit check (token bucket) → if under quota → forward to service → else → 429 with Retry‑After → quota store increments → metrics emitted
```

## A concrete example
An API gateway enforces 1000 requests/minute per API key; a burst of 2000 requests in the first minute triggers the token bucket; the 1001st request receives `429 Retry‑After: 60`. The quota store records 1000/1000 for the minute; a dashboard shows the team’s usage at 85 % of daily quota.

## Common mistakes
- Setting quotas too low, causing legitimate traffic to be throttled and user frustration.
- Forgetting to reset quotas, leading to accumulated usage that never resets.
- Providing no `Retry‑After` header, leaving clients unsure when to retry.

## What to watch (metrics)
- Quota utilization %, rate‑limit hit rate, 429 response count, average latency under load, quota reset adherence.

## 30-second interview answer
"Quota and rate limiting frameworks cap per‑tenant traffic using token/leaky bucket algorithms; I enforce 429 with Retry‑After, monitor quota utilization, and provide graceful degradation so noisy tenants don’t impact others."
