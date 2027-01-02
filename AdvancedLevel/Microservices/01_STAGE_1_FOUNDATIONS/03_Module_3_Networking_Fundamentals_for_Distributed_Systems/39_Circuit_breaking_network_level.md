# Circuit breaking (network level)

> **Circuit breaking (network level)** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Circuit breaking stops sending traffic to a failing upstream after a threshold, failing fast instead of waiting for repeated timeouts. After a cooldown, it probes recovery.

## Why you care (senior lens)
In distributed systems, repeated calls to a bad dependency waste resources and amplify outages. Circuit breakers protect callers and give dependencies room to recover.

## How it works, step by step
1. Closed state: requests flow normally; track failures/timeouts.
2. If failure threshold exceeded in window, open circuit.
3. Open: fail fast immediately (no call) for cooldown period.
4. Half-open: allow limited probe requests.
5. If probes succeed, close; if fail, reopen.

## Picture the flow
```mermaid
flowchart TD
  N03f4a47830["Closed"]
  Na80f5b2f3c["50% failures over 10s"]
  Nc61f7bffa4["Open (fail fast 30s)"]
  Nc3bf447eab["Open"]
  N05de28e150["after 30s"]
  N1445a80778["Half-open (5 probe requests)"]
  N4020f0d736["Probes ok"]
  Nb82b15b964["Probes fail"]
  N03f4a47830 --> Na80f5b2f3c
  Na80f5b2f3c --> Nc61f7bffa4
  Nc61f7bffa4 --> Nc3bf447eab
  Nc3bf447eab --> N05de28e150
  N05de28e150 --> N1445a80778
  N1445a80778 --> N4020f0d736
  N4020f0d736 --> N03f4a47830
  N03f4a47830 --> Nb82b15b964
  Nb82b15b964 --> Nc3bf447eab
```

## A concrete example
Payments service went down. Without breaker, checkout threads waited on 2s timeouts, exhausting thread pool and taking down checkout. With breaker, checkout failed fast and used fallback 'pay later' for non-critical flow, preserving core browsing/cart.

## Design decisions and trade-offs
- Set thresholds based on baseline error/latency.
- Use per-dependency breakers, not one global.
- Combine with timeouts, retries, and fallbacks.
- Tune half-open probes to avoid thundering herd.

## Common mistakes (and how to avoid them)
- No timeout before breaker (slow failures still pile up).
- Breaker too sensitive causing flapping.
- No fallback/user-facing degradation plan.
- Same breaker for all endpoints with different SLAs.

## Production checklist
- Define SLOs/alerts for circuit breaking (network level) signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- Breaker state (open/half-open/closed).
- Rejected/fail-fast count.
- Downstream error/timeout rates.
- Recovery time after open.

## Senior-level interview answer
"A network-level circuit breaker fails fast when a dependency is unhealthy. I pair it with strict timeouts and bounded retries, and define fallbacks. Senior engineers tune thresholds to dependency SLOs and monitor breaker state as an early outage signal."

## Quick self-check
- Can I draw the circuit breaking (network level) path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
