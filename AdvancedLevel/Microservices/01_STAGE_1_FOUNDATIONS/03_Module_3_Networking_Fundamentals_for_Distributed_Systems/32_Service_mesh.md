# Service mesh

> **Service mesh** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
A service mesh is infrastructure that manages service-to-service traffic via sidecar or node proxies and a control plane. It provides mTLS, routing, retries, telemetry, and policy without changing app code much.

## Why you care (senior lens)
Meshes standardize reliability and security across many services. They reduce per-app boilerplate but add operational complexity and latency overhead. Senior engineers adopt them when scale/consistency justifies cost.

## How it works, step by step
1. Sidecar proxy (Envoy) is injected next to each service pod.
2. App talks to localhost; sidecar intercepts outbound/inbound traffic.
3. Control plane (Istio/Linkerd) distributes config/certs/routes/policies.
4. Proxies enforce mTLS, retries, timeouts, canary routing, authz.
5. Proxies emit metrics/traces/logs for all traffic.

## Picture the flow
```mermaid
flowchart TD
  N3cae11962a["Service A"]
  Ne73804704a["sidecar A"]
  N56c0813690["mTLS"]
  N16b45d5b17["sidecar B"]
  Na1ce4d8499["Service B"]
  N1d6fe407cd["Control plane pushes certs/routes/policies to sidecars"]
  Nc121c38c29["Telemetry: latency, retries, mTLS identity, status codes"]
  N3cae11962a --> Ne73804704a
  Ne73804704a --> N56c0813690
  N56c0813690 --> N16b45d5b17
  N16b45d5b17 --> Na1ce4d8499
  Na1ce4d8499 --> N1d6fe407cd
  N1d6fe407cd --> Nc121c38c29
```

## A concrete example
A platform needed mTLS and uniform retries across 200 services. Instead of changing every app, they deployed a mesh. They got identity-based authz and golden metrics, but had to manage sidecar resource overhead and upgrade control plane carefully.

## Design decisions and trade-offs
- Adopt mesh when many services need consistent traffic/security controls.
- Start with mTLS + telemetry, then traffic policies.
- Monitor sidecar overhead (CPU/memory/latency).
- Have escape hatch/debug path (bypass, logs, config rollback).

## Common mistakes (and how to avoid them)
- Turning on all features at once.
- Ignoring proxy resource/latency overhead.
- Mesh policy conflicts with app retries/timeouts.
- No expertise/runbooks for mesh incidents.
- Using mesh when a simple library/gateway would do.

## Production checklist
- Define SLOs/alerts for service mesh signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- Sidecar CPU/memory, proxy latency added.
- mTLS cert issuance/expiry/errors.
- Config convergence time.
- Request success/latency by service identity.

## Senior-level interview answer
"A service mesh moves cross-cutting traffic concerns to proxies plus control plane. I use it for consistent mTLS, telemetry, and controlled rollouts at scale. Senior engineers adopt incrementally, measure overhead, and keep debugging paths clear because mesh misconfig can break the whole fleet."

## Quick self-check
- Can I draw the service mesh path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
