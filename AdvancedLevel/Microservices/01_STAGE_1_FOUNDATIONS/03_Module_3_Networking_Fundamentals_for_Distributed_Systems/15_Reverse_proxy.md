# Reverse proxy

> **Reverse proxy** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
A reverse proxy sits in front of backend services and forwards client requests to them. Clients see the proxy as the server; the proxy can route, terminate TLS, cache, authenticate, rate-limit, and protect backends.

## Why you care (senior lens)
Reverse proxies are core to microservice edges and internal routing (Nginx, Envoy, HAProxy, API gateways). They centralize cross-cutting controls but become a critical dependency and potential bottleneck.

## How it works, step by step
1. Client connects to proxy endpoint.
2. Proxy terminates TLS (optionally) and parses request.
3. Proxy applies policies: auth, rate limit, routing, headers.
4. Proxy selects upstream and forwards request.
5. Upstream responds; proxy returns response, logs metrics, may cache.
6. Health checks remove bad upstreams.

## Picture the flow
```mermaid
flowchart TD
  N39708aadd8["Internet client"]
  N8fd9b7b2a9["Nginx/Envoy (TLS, rate limit, /api"]
  N4f6fd7fd55["svc-a, /img"]
  N6c10a54c8f["svc-b)"]
  N75b008838d["svc-a &lt;- proxy &lt;- svc-b"]
  Nadab1f764c["Client never directly reaches svc-a/svc-b"]
  N39708aadd8 --> N8fd9b7b2a9
  N8fd9b7b2a9 --> N4f6fd7fd55
  N4f6fd7fd55 --> N6c10a54c8f
  N6c10a54c8f --> N75b008838d
  N75b008838d --> Nadab1f764c
```

## A concrete example
An Nginx reverse proxy terminates TLS, routes `/api/*` to checkout and `/auth/*` to identity, adds request IDs, and enforces rate limits. During a spike, proxy rate limits abusive IPs before they overload backends.

## Design decisions and trade-offs
- Keep proxy config declarative and versioned.
- Set tight timeouts and body/header limits.
- Use health checks and circuit breakers where supported.
- Avoid putting business logic in proxy; keep it policy/routing-focused.

## Common mistakes (and how to avoid them)
- Proxy becomes SPOF (no HA).
- No timeouts; slow upstreams exhaust proxy workers.
- Trusting forwarded headers from untrusted clients.
- Overly complex routing logic in proxy layer.
- Missing request size limits.

## Production checklist
- Define SLOs/alerts for reverse proxy signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- Proxy 4xx/5xx, upstream 5xx, timeout rate.
- Active connections, queue length, worker saturation.
- Upstream health and latency.
- TLS errors, rate-limited requests.

## Senior-level interview answer
"A reverse proxy fronts services and centralizes TLS, routing, and controls. I use it to simplify backends and enforce edge policy, but I design it as HA, observable, and bounded (timeouts/limits). Senior engineers keep proxy behavior simple and test config changes like code."

## Quick self-check
- Can I draw the reverse proxy path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
