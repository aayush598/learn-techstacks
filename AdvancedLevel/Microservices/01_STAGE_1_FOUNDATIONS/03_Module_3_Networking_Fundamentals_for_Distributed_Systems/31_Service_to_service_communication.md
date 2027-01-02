# Service to service communication

> **Service to service communication** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Service-to-service communication is how microservices call each other over the network (HTTP/gRPC/messaging). It requires clear contracts, discovery, timeouts, retries, auth, and observability.

## Why you care (senior lens)
This is the backbone of microservices. Most failures are partial: slow downstreams, bad deploys, network blips. Senior engineers design calls to be resilient, secure, and debuggable.

## How it works, step by step
1. Caller resolves callee (DNS/service discovery/LB).
2. Caller sets deadline/timeout, auth, correlation ID.
3. Request travels through network/proxy/mesh with mTLS/policy.
4. Callee validates request, processes, returns response/status.
5. Caller handles errors with bounded retries/fallback/circuit breaker.
6. Both sides emit metrics/logs/traces.

## Picture the flow
```mermaid
flowchart TD
  N3638ea3073["orders-svc"]
  N62cc7557ca["(timeout 200ms, retry 1 idempotent)"]
  N2fbb7d802f["payments-svc"]
  N32b95988e3["&lt;- 200 OK / 503 / timeout"]
  Nf4d4206ac3["if timeout: stop after deadline budget; emit trace with cause"]
  N3638ea3073 --> N62cc7557ca
  N62cc7557ca --> N2fbb7d802f
  N2fbb7d802f --> N32b95988e3
  N32b95988e3 --> Nf4d4206ac3
```

## A concrete example
Checkout calls inventory, pricing, and payments. Pricing was slow (2s) causing checkout timeouts. Fix: per-dependency timeout budgets, circuit breaker for pricing fallback, parallel calls for independent deps, and tracing to show bottleneck.

## Design decisions and trade-offs
- Prefer sync for user-facing queries needing immediate answer; async for workflows.
- Always set deadlines/timeouts and idempotency keys.
- Use mTLS/service identity internally.
- Standardize telemetry (trace IDs, metrics, structured logs).

## Common mistakes (and how to avoid them)
- No timeouts (thread exhaustion).
- Unlimited retries causing storms.
- Chatty synchronous chains (distributed monolith).
- No contract/versioning discipline.
- Missing auth between internal services.

## Production checklist
- Define SLOs/alerts for service to service communication signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- Per-dependency latency/error/timeout rates.
- Retry count, circuit breaker state.
- Saturation: pools/threads/queues.
- End-to-end trace latency by hop.

## Senior-level interview answer
"Service-to-service calls must assume partial failure. I use explicit timeouts, bounded retries for idempotent ops, circuit breakers, and strong observability. Senior engineers budget end-to-end latency across hops and avoid deep synchronous chains."

## Quick self-check
- Can I draw the service to service communication path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
