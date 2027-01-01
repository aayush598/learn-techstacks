# Ingress

> **Ingress** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
Ingress is a Kubernetes API object defining L7 (HTTP/HTTPS) routing rules — host/path → Service — implemented by an Ingress Controller that terminates TLS and forwards traffic.

## Why you care
It lets many services share one external IP/LB with host- and path-based routing, TLS termination, and often auth/rewrites — far more efficient than one LoadBalancer per service.

## Components
1. **Ingress resource:** declarative rules (`host`, `paths` → `service`/`port`), TLS secret, annotations for controller-specific features.
2. **Ingress Controller:** the actual proxy (NGINX, Traefik, HAProxy, ALB controller, GKE Ingress) watching Ingress objects and configuring itself.
3. **Underlying LB/NodePort:** exposes the controller to the internet.
4. **IngressClass:** selects which controller handles an Ingress (supports multiple controllers).

## Picture the flow
```text
Internet -> LB -> Ingress Controller (TLS termination, host/path match)
   shop.example.com/api -> service orders
   shop.example.com/blog -> service blog
```

## A concrete example
An NGINX Ingress terminates TLS for `shop.example.com` with a cert Secret and routes `/api` → `orders:80` and `/` → `frontend:80`, sharing one external IP.

## Common mistakes
- Creating an Ingress resource with no Ingress Controller installed (rules do nothing).
- Relying on controller-specific annotations that aren't portable across controllers/classes.
- Putting L7 routing/TLS on the Ingress but forgetting `externalTrafficPolicy: Local` if client IPs matter.

## What to watch (metrics)
- Ingress controller 4xx/5xx, TLS cert expiry, rule-reload latency, upstream connection errors, per-host traffic.

## 30-second interview answer
"Ingress is an L7 routing API (host/path → Service, TLS termination) enforced by an Ingress Controller (NGINX/Traefik/ALB) behind a LB, letting many services share one external IP; for new greenfield setups I often prefer the Gateway API."
