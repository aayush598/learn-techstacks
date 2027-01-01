# API Gateway — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** A single entry point that fronts all services, handling routing, authentication, rate limiting, TLS, and cross-cutting edge policy.

## Plain-English explanation (read this first)
Put one front door in front of all your services. Clients talk to the gateway; it checks tokens, enforces rate limits, terminates TLS, and routes each path to the right backend. It handles traffic plumbing, not business decisions — business logic belongs in services or a BFF.

## How it works — step by step
1. Map external URLs and versions to internal services (path/host/header routing).
2. Validate JWT/OAuth tokens and tenant scope at the edge; forward verified identity.
3. Apply per-client rate limits, concurrency caps, and 429 + Retry-After responses.
4. Keep the data plane stateless and multi-AZ; cache config locally so control-plane loss is survivable.
5. Canary config changes per AZ and keep fast config rollback.

## Picture
```plaintext
Web / Mobile / Partners -> [CDN/WAF] -> [API Gateway: TLS, AuthN, Quota, Route]
                                          |--> /orders     -> Order Service
                                          |--> /catalog    -> Catalog Service
                                          |--> /payments   -> Payment Service
                                          +--> rate-limit / auth policy store
```
```mermaid
flowchart LR
  C[Clients] --> W[WAF/CDN]
  W --> G[API Gateway
TLS / AuthN / Quota / Routing]
  G --> O[Order Service]
  G --> P[Catalog Service]
  G --> Y[Payment Service]
  G -.-> A[(Policy / Key Store)]
```

## Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Edge | The boundary where external clients enter. |
| Routing | Choosing the upstream service from URL, host, or header. |
| AuthN | Verifying who the caller is. |
| AuthZ | Deciding what that caller may access. |
| TLS termination | Decrypting HTTPS at the gateway. |
| Control plane | Where config is authored and distributed. |
| Data plane | The running proxies that serve requests. |
| Coarse-grained check | Broad check at the edge (valid token, quota). |
| Fine-grained check | Resource-level permission enforced inside the service. |

## Quick comparison

| Concern | At the Gateway | Inside the Service | Principal call |
|---|---|---|---|
| TLS / AuthN | Terminate, validate token | Resource-level authZ | Edge for coarse, service for fine |
| Rate limiting | Per-client/API-key quota | Per-tenant/adaptive capacity | Both layers, different purposes |
| Aggregation | Simple header/response rewrite | BFF or API Composition | Keep gateway out of domain stitching |
| Deployment | Shared infra, high availability | Independent per team | Gateway changes are high-blast-radius |

## Rules you must not break
- No domain business rules live in the gateway; it only enforces identity, traffic policy, and routing.
- Gateway data plane continues serving cached policy if the control plane or policy store is down.
- Every upstream call has a timeout strictly less than the client's deadline.

## Numbers and limits to remember
- Data-plane overhead budget: <2-5ms p99 added latency (Envoy/NGINX at 50-200k RPS per node depending on TLS and policy complexity).
- Gateway capacity: size for peak + N+1 AZ loss, keep CPU <60% at peak so bursts and TLS handshakes do not queue.
- Policy propagation: control-plane config should reach all data-plane instances in <5-10s with stale-safe local cache.
- Upstream timeouts: gateway timeout < client deadline; total retry budget <=10% of requests to avoid amplifying backend load.

## What breaks in production (and the fix)
- **Gateway as SPOF:** A bad config push or overloaded gateway instance takes down every API simultaneously. *Fix:* Canary config rollout per AZ, circuit-broken control plane with local cache, multi-AZ stateless data plane, and fast config rollback.
- **Business logic creep:** Conditional transformations and orchestration accumulate in gateway config; it becomes a deployment bottleneck owned by a central team. *Fix:* Enforce a policy review gate: business rules go to a BFF or service, never the gateway.
- **Retry storm amplification:** Gateway retries 3x on 503 while each service also retries 3x, multiplying load during a partial outage. *Fix:* Propagate a single end-to-end retry budget, use full jitter, and disable gateway retries for non-idempotent methods.

## What to measure
- gateway_request_rate, p99 latency, 4xx/5xx split by route and upstream service.
- rate_limit_rejections and quota_exhaustion by API key/tenant.
- upstream_connect_timeouts, upstream_5xx, and circuit_breaker_open_duration.
- control_plane_to_data_plane_config_lag and config_rollback_count.

## Security and privacy in plain words
- Gateway is the primaryDoS/abuse shield: WAF rules, bot detection, per-client quotas, and mTLS to internal services (zero-trust service-to-service).
- Never log raw tokens or PII in gateway access logs; redact authorization headers and sanitize path/query parameters before indexing.

## Real-world examples
1. Netflix's Zuul (later Spring Cloud Gateway/Envoy-based edge) handled routing, authentication, and resilience at the edge for hundreds of backend services.
2. Kong, Envoy Gateway, AWS API Gateway, and Traefik are widely used implementations; managed offerings trade some policy flexibility for reduced operational burden.

## Fast interview answers

### Q1. What belongs in an API Gateway versus a Backend-for-Frontend?

**Answer:** The gateway is client-agnostic: TLS, global authN, quotas, WAF, and routing shared by all clients. A BFF is client-specific: tailoring payloads, aggregating calls, and adapting to a mobile or web UI's needs. Putting mobile-specific aggregation in the shared gateway couples web and mobile release cycles and bloats the highest-blast-radius component.

### Q2. How do you prevent the gateway from becoming a single point of failure?

**Answer:** Make the data plane stateless and horizontally scaled across AZs/regions, cache policy locally so control-plane loss does not stop traffic, canary every config change to one AZ before global rollout, and maintain an independent emergency bypass/rollback path. Treat gateway config as production code with reviews and automated validation.

### Q3. Should internal service-to-service traffic go through the gateway?

**Answer:** Usually no. Internal traffic should use direct service discovery with mTLS (or a service mesh) to avoid doubling hop latency and concentrating all internal traffic on the edge tier. The gateway's job is the external boundary; internal authorization is enforced per service.

## Mistakes to avoid
- Implementing domain validation, pricing, or workflow orchestration in gateway scripts/plugins.
- Routing all internal east-west traffic through the external gateway.
- Deploying gateway config globally without canary or rollback, or letting the policy store be a hard runtime dependency.

## 1-minute sign-off checklist
- [ ] Gateway responsibilities limited to TLS, AuthN, traffic policy, routing.
- [ ] Stateless multi-AZ data plane with cached policy and <5-10s config propagation.
- [ ] Per-client rate limits and end-to-end retry budget defined.
- [ ] Upstream timeouts < client deadline; non-idempotent retries disabled.
- [ ] Config canary/rollback tested; no raw tokens or PII in access logs.
