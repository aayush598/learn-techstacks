# API analytics

> **API analytics** · Module 8 — API Design and API Management

## The idea in plain words
API analytics collects and analyzes traffic data — who is calling what, how often, with what latency and errors — to drive capacity planning, debugging, security, and monetization.

## Why you care
You cannot manage, secure, or bill an API you cannot see. Analytics reveals hot routes, misbehaving consumers, slow endpoints, deprecation stragglers, and abuse patterns.

## What to collect
1. **Request metadata:** method, path/route (normalized, not raw IDs), status, version, consumer/tenant ID.
2. **Performance:** latency (p50/p95/p99), upstream time, request/response size.
3. **Errors:** status codes, error codes, timeout/retry counts.
4. **Business:** quota usage, top consumers, feature adoption.
5. **Correlation:** request ID / trace ID to join with logs and traces.

## Picture the flow
```text
Gateway emits access logs/metrics -> pipeline (Kafka/OTel) -> metrics store + dashboard
   -> alerts, quota reports, deprecation tracking, capacity forecasts
```

## A concrete example
A dashboard shows `/v1/orders` still gets 12% of traffic from 3 tenants two weeks before sunset, so the team reaches out specifically to those consumers.

## Common mistakes
- Logging raw high-cardinality values (full URLs with user IDs, tokens, PII) into metrics.
- Normalizing paths poorly so every `/orders/123` becomes a new time series (cardinality explosion).
- Collecting data without acting on it (no alerts or review cadence).

## What to watch (metrics)
- RPS and p99 per normalized route, error budget burn, top consumers, deprecated-version traffic, cardinality of metrics.

## 30-second interview answer
"API analytics tracks normalized route, consumer, status, latency, and quota usage from gateway logs/metrics. I normalize paths to control cardinality, never log secrets/PII, and use the data for SLOs, deprecation tracking, and capacity planning."
