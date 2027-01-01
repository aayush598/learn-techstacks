# Gateway routing

> **Gateway routing** · Module 8 — API Design and API Management

## The idea in plain words
Gateway routing is the rule set that decides which upstream service receives each incoming request, based on host, path, method, headers, or version.

## Why you care
Routing is the core job of a gateway: it maps a stable public API surface to a shifting internal topology, enabling canaries, blue/green deploys, version routing, and service decompositions without client changes.

## Routing keys and patterns
1. **Path prefix:** `/orders/*` → orders service, `/users/*` → users service.
2. **Host/SNI:** `api.shop.com` vs `admin.shop.com`.
3. **Header / version:** `X-Canary: true` or `/v2/*` → new upstream pool.
4. **Method:** route `GET` to a read replica pool, writes to primary.
5. **Weighted / traffic splitting:** send 5% to canary, 95% to stable.

## Picture the flow
```text
Request /v2/orders + X-Canary:true
   -> match host + path + header -> weighted pool (5% canary / 95% stable)
   -> rewrite path if needed -> forward to chosen upstream
```

## A concrete example
An ingress routes `/api/v1/orders` to `orders-v1:8080`, while requests with a `X-Beta: true` header go to `orders-v2:8080` for internal testers.

## Common mistakes
- Overlapping rules with ambiguous precedence (document and test order).
- Path rewrite mistakes (stripping `/api` when the upstream expects it).
- Routing to unhealth-checked upstreams, sending traffic to dead pods.

## What to watch (metrics)
- Route match distribution, 404/405 from no-match, upstream health, canary traffic split accuracy.

## 30-second interview answer
"Gateway routing matches host, path, method, or headers to forward requests to the right upstream, and supports weighted splits for canaries and version routing. I make rule precedence explicit, test rewrites, and tie routing to health checks."
