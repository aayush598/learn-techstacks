# Gateway API

> **Ingress** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
Gateway API is the modern, role-oriented successor to Ingress for L4/L7 traffic routing in Kubernetes, with expressive, portable resources (Gateway, HTTPRoute, GRPCRoute) and delegation across teams.

## Why you care
Ingress relies on non-portable annotations and mixes infra-owner and app-owner concerns. Gateway API separates roles, supports richer routing (weights, header matching, TLS, gRPC), and is vendor-neutral.

## Core resources & roles
1. **GatewayClass** (infra provider): defines a controller implementation.
2. **Gateway** (infra owner): declares listeners (ports, protocols, TLS, hostname) and where it's exposed.
3. **HTTPRoute / GRPCRoute / TLSRoute / TCPRoute** (app owner): attach to a Gateway and define host/path/header rules, filters, and backend weights (canary splits).
4. **ReferenceGrant:** allows cross-namespace references safely.
5. **BackendTLSPolicy / ReferencePolicy:** mTLS and attachment policy.

## Picture the flow
```text
Infra team: GatewayClass + Gateway (listener *.example.com:443, TLS)
   App team: HTTPRoute /api -> orders:80 (90%) + orders-canary:80 (10%)
   App team: HTTPRoute /blog -> blog:80
```

## A concrete example
A `HTTPRoute` splits traffic 90/10 between `orders-v2` and `orders-v3` using `backendRefs` weights, and matches a `X-Canary: true` header to force internal testers onto v3 — without controller-specific annotations.

## Common mistakes
- Treating Gateway API as a drop-in Ingress replacement without checking controller support/feature conformance.
- Allowing unrestricted cross-namespace Route attachment (use `allowedRoutes` namespaces + ReferenceGrant).
- Mixing legacy Ingress and Gateway API on the same host/port unintentionally (conflicts).

## What to watch (metrics)
- Gateway/route accepted & resolved conditions, cert status, route config propagation, canary split accuracy.

## 30-second interview answer
"Gateway API is the role-oriented, portable successor to Ingress: infra owns GatewayClass/Gateway listeners and TLS, app teams own HTTPRoute/GRPCRoute rules with weighted backends and header matching; I prefer it for new setups and delegate attachment safely with allowedRoutes/ReferenceGrant."
