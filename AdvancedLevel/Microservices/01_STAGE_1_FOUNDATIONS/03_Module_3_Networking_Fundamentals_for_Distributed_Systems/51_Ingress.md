# Ingress

> **Ingress** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Ingress is the Kubernetes (or general) entry point that exposes HTTP/HTTPS services from outside the cluster to internal services using routing rules.

## Why you care (senior lens)
Ingress centralizes external HTTP routing, TLS, and host/path rules. Misconfigurations cause 404s, TLS errors, or exposed internal services.

## How it works, step by step
1. Ingress resource defines host/path rules and backend services.
2. Ingress controller (Nginx, Envoy, ALB) watches resources and configures data plane.
3. External LB/DNS points to ingress controller.
4. Request matches host/path -> routed to service.
5. TLS certs terminate at ingress (often).

## Picture the flow
```mermaid
flowchart TD
  Nb6dd5036d6["api.example.com/orders"]
  N17f1d7a644["ingress"]
  N3638ea3073["orders-svc"]
  N368b11d057["api.example.com/users"]
  N0ba26a0d40["users-svc"]
  N969a0b2355["TLS cert for api.example.com terminated at ingress controller"]
  Nb6dd5036d6 --> N17f1d7a644
  N17f1d7a644 --> N3638ea3073
  N3638ea3073 --> N368b11d057
  N368b11d057 --> N17f1d7a644
  N17f1d7a644 --> N0ba26a0d40
  N0ba26a0d40 --> N969a0b2355
```

## A concrete example
A team added new path `/v2/` but forgot ingress rule update; requests got 404 from default backend. After adding Ingress path and canary annotation, traffic split safely between v1 and v2 services.

## Design decisions and trade-offs
- Version-control ingress manifests.
- Use TLS, rate limits, and auth at ingress.
- Set clear default backend and timeouts.
- Separate public/internal ingresses.

## Common mistakes (and how to avoid them)
- Catch-all routes exposing unintended services.
- No TLS/cert automation.
- Controller-specific annotations without docs.
- Single ingress controller as unmanaged SPOF.

## Production checklist
- Define SLOs/alerts for ingress signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- Ingress 4xx/5xx, latency by host/path.
- Config reload errors.
- Cert expiry and TLS handshake failures.
- Controller CPU/memory/connections.

## Senior-level interview answer
"Ingress routes external HTTP(S) traffic into cluster services by host/path rules. I manage it as code, enforce TLS and limits, and monitor per-route errors. Senior engineers separate ingress classes for trust zones and validate config rollouts."

## Quick self-check
- Can I draw the ingress path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
