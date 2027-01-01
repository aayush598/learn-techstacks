# API gateway architecture

> **API gateway architecture** · Module 8 — API Design and API Management

## The idea in plain words
An API gateway is a single entry point for all external clients that routes requests to backend services while handling cross-cutting concerns: TLS, authentication, rate limiting, caching, logging, and transformation.

## Why you care
Without a gateway, every service duplicates auth, TLS, quotas, and CORS, and every client must know dozens of endpoints. The gateway centralizes edge policy and shields internal topology.

## What a gateway does
1. **Routing:** path/host-based forwarding to the right upstream service.
2. **TLS termination & HTTP/2–HTTP/1.1 translation** to backends.
3. **AuthN/AuthZ:** validate JWT/OAuth/API keys, enforce scopes before forwarding.
4. **Traffic control:** rate limiting, throttling, circuit breaking, load shedding.
5. **Observability:** centralized access logs, metrics, distributed tracing headers, correlation IDs.
6. **Transformation:** header/body rewrite, aggregation (light), caching.

## Picture the flow
```text
Clients -> CDN/WAF -> API Gateway (TLS, auth, quota, route, transform, log)
   -> private services [Orders][Users][Payments]
```

## A concrete example
Kong/Envoy terminates TLS for `api.shop.com`, verifies a JWT, applies a 1000-rpm tenant quota, routes `/orders/*` to the orders service, and injects `X-Request-ID` for tracing.

## Common mistakes
- Putting heavy business logic in the gateway (turns it into a monolith and bottleneck).
- Running a single gateway instance (SPOF) without horizontal scaling and health checks.
- Skipping timeouts/retries discipline at the gateway, amplifying downstream outages.

## What to watch (metrics)
- Gateway RPS, p99 added latency, auth/quota rejection rate, upstream 5xx, instance health.

## 30-second interview answer
"An API gateway is the single edge entry point that centralizes TLS, auth, rate limits, routing, transformation, and observability so services stay focused on domain logic. I keep it thin, scale it horizontally, and enforce strict timeouts."
