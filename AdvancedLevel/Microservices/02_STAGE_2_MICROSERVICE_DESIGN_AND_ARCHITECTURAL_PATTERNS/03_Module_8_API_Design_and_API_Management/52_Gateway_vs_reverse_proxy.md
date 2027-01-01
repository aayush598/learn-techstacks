# Gateway vs reverse proxy

> **Gateway vs reverse proxy** · Module 8 — API Design and API Management

## The idea in plain words
A reverse proxy forwards and optimizes HTTP traffic to backend servers (TLS, caching, load balancing); an API gateway is an API-aware reverse proxy that adds consumer-focused management — auth, quotas, versioning, analytics, and monetization.

## Why you care
The terms overlap and are often used interchangeably, but the distinction matters when choosing tooling: Nginx/HAProxy as a reverse proxy vs Kong/Envoy/Tyk/Apigee as a full API gateway.

## Comparison
| Aspect | Reverse proxy | API gateway |
| --- | --- | --- |
| Core job | Forward, balance, cache, offload TLS | Manage APIs as products |
| Identity | Mostly IP/TLS, optional basic auth | JWT/OAuth/API keys, consumer identity |
| Rate limits / quotas | Basic | Per-consumer, tiered, billable |
| API lifecycle | Little | Versioning, docs portal, deprecation |
| Analytics | Access logs | Consumer/route usage, monetization |
| Examples | Nginx, HAProxy, Caddy | Kong, Envoy, Tyk, Apigee, AWS API GW |

## Picture the flow
```text
Reverse proxy:  Client -> [TLS + balance + cache] -> Servers
API gateway:    Client -> [TLS + auth + quota + version + transform + analytics] -> Services
```

## A concrete example
Nginx fronts a website as a reverse proxy (TLS + static cache + upstream balancing); a Kong gateway fronts partner APIs with API keys, per-tenant rate limits, and a developer portal.

## Common mistakes
- Adding full API-management features to a simple web proxy where they aren't needed.
- Assuming a reverse proxy gives per-consumer auth/quotas without extra config/plugins.
- Using both unnecessarily with duplicated auth/TLS logic.

## What to watch (metrics)
- Which edge layer enforces auth/quota, duplicated policy count, added latency per hop.

## 30-second interview answer
"A reverse proxy is primarily HTTP forwarding, TLS termination, caching, and load balancing; an API gateway builds on that with consumer identity, per-tenant quotas, versioning, analytics, and lifecycle management. I use a proxy for web traffic and a gateway when APIs are managed products."
