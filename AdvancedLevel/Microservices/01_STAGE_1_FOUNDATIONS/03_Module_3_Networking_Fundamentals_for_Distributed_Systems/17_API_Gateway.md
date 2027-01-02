# API Gateway

> **API Gateway** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
An API gateway is a managed reverse-proxy layer for APIs. It handles cross-cutting concerns like routing, auth, rate limiting, quotas, request transformation, and observability at the edge of backend services.

## Why you care (senior lens)
Gateways reduce duplicated logic across services and provide a single control point for external/internal API traffic. They can also become a bottleneck or monolith if overloaded with business logic.

## How it works, step by step
1. Client calls gateway endpoint (often public).
2. Gateway authenticates (JWT/API key/OAuth/mTLS) and authorizes.
3. Gateway applies rate limits/quotas/WAF rules.
4. Gateway routes to backend service/version.
5. Gateway may transform request/response, add headers, cache, or aggregate (carefully).
6. Gateway emits logs/metrics/traces with request ID.

## Picture the flow
```mermaid
flowchart TD
  Nd10ba93682["Mobile/Web"]
  N2ef9dd8292["API Gateway"]
  Ncb775f6c25["auth + rate limit + route"]
  N06bdcf95aa["/users"]
  N0ba26a0d40["users-svc"]
  N6702f81544["/orders"]
  N3638ea3073["orders-svc"]
  Nadcbad104c["/payments"]
  N2fbb7d802f["payments-svc"]
  Ndde941184e["Gateway returns unified errors/metrics"]
  Nd10ba93682 --> N2ef9dd8292
  N2ef9dd8292 --> Ncb775f6c25
  Ncb775f6c25 --> N06bdcf95aa
  N06bdcf95aa --> N0ba26a0d40
  N0ba26a0d40 --> N6702f81544
  N6702f81544 --> N3638ea3073
  N3638ea3073 --> Nadcbad104c
  Nadcbad104c --> N2fbb7d802f
  N2fbb7d802f --> Ndde941184e
```

## A concrete example
A public API gateway validates JWTs, enforces 100 rps per customer, routes `/v1/orders` to order service, and adds correlation IDs. A bad client spike is throttled at gateway, protecting downstream services.

## Design decisions and trade-offs
- Keep gateway policy-focused; avoid business logic.
- Use clear versioning and routing rules.
- Set timeouts, payload limits, and idempotency expectations.
- Have fallback plan for gateway outage (multi-AZ, config rollback).

## Common mistakes (and how to avoid them)
- Putting business workflows in gateway.
- No rate limits/quotas leading to backend overload.
- Gateway single point of failure.
- Large request/response transforms hiding latency.
- Inconsistent auth between gateway and services (zero-trust gap).

## Production checklist
- Define SLOs/alerts for api gateway signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- Gateway p95/p99 latency, 4xx/5xx, throttles.
- Upstream errors/timeouts by route.
- Auth failures, rate-limit hits.
- Config deploy success/rollback count.

## Senior-level interview answer
"An API gateway centralizes edge concerns: auth, routing, throttling, and observability. I keep it thin and policy-driven, enforce limits, and treat it as critical infra with HA and rollbackable config. Senior engineers avoid turning the gateway into a distributed monolith."

## Quick self-check
- Can I draw the api gateway path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
