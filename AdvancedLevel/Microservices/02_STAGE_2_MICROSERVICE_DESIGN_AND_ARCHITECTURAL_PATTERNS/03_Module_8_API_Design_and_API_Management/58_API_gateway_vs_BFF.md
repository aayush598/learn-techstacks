# API gateway vs BFF

> **API gateway vs BFF** · Module 8 — API Design and API Management

## The idea in plain words
Both a gateway and a BFF sit between clients and services, but a gateway centralizes cross-cutting edge policy for *all* clients (auth, quotas, routing), while a BFF tailors data composition for *one specific client experience*.

## Why you care
Conflating them leads to bloated gateways full of UI-specific aggregation or, conversely, duplicating auth/quota logic in every BFF. The clean pattern is gateway at the edge, BFFs behind it.

## Comparison
| Aspect | API gateway | BFF |
| --- | --- | --- |
| Scope | All external traffic | One client type (web, mobile) |
| Focus | Cross-cutting: TLS, auth, quotas, routing | Client-specific aggregation & shaping |
| Ownership | Platform/infra team | Client/UI team |
| Logic | Policy, no business/UI shaping | Screen-oriented composition, thin |
| Typical stack | Kong, Envoy, Apigee | Node/Go/Java service owned by UI team |

## Picture the flow
```text
Clients -> [API Gateway: TLS, authN, quotas, routing] -> [Web BFF | Mobile BFF]
   -> composition for that UI -> domain services
```

## A concrete example
Kong authenticates all callers and enforces quotas; web requests then go to the Web BFF for a rich SSR payload, while app requests go to the Mobile BFF for a compact one.

## Common mistakes
- Putting per-screen aggregation inside the gateway (couples infra to UI releases).
- Re-implementing auth and rate limiting in every BFF.
- Treating a BFF as a general-purpose public API.

## What to watch (metrics)
- Duplicated auth/quota logic count, gateway latency vs BFF latency, UI release coupling to infra deploys.

## 30-second interview answer
"The gateway owns uniform edge policy for all clients; a BFF owns client-specific composition for one UI, owned by that client's team. I put them in series — gateway first, then per-client BFFs — so neither absorbs the other's responsibilities."
