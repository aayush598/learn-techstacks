# Health checks

> **Health checks** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Health checks are probes used to determine whether an instance can receive traffic or should be restarted. Common types: liveness, readiness, and startup probes (and deep/shallow dependency checks).

## Why you care (senior lens)
Health checks drive load balancing, rolling deploys, and self-healing. Bad checks cause false failovers or send traffic to broken instances.

## How it works, step by step
1. Load balancer/orchestrator periodically calls health endpoint/probe.
2. Instance returns healthy/unhealthy based on criteria.
3. If unhealthy for threshold, remove from traffic (readiness) or restart (liveness).
4. Startup probes give slow apps time to boot.
5. Health should reflect ability to serve traffic safely.

## Picture the flow
```mermaid
flowchart TD
  Nc951270e42["LB"]
  N5d2382e060["GET /health/ready"]
  Nc704160c3a["200 OK (in pool)"]
  N8cac5eff0c["App loses DB connection"]
  N875f4fa409["/health/ready 503"]
  N06e3307215["LB removes instance"]
  Nd1a6a3116e["App deadlocked"]
  Nc670fe1e43["liveness fails"]
  Na98ca2435b["orchestrator restarts container"]
  Nc951270e42 --> N5d2382e060
  N5d2382e060 --> Nc704160c3a
  Nc704160c3a --> N8cac5eff0c
  N8cac5eff0c --> N875f4fa409
  N875f4fa409 --> N06e3307215
  N06e3307215 --> Nd1a6a3116e
  Nd1a6a3116e --> Nc670fe1e43
  Nc670fe1e43 --> Na98ca2435b
```

## A concrete example
A pod started but hadn't warmed caches and DB pool; readiness returned 503 until ready, preventing bad traffic. Liveness remained simple (process responsive). Deep health check that called every dependency caused cascading failures when one dependency was slow—so they split shallow and deep checks.

## Design decisions and trade-offs
- Readiness: can serve traffic now. Liveness: should be restarted. Startup: still booting.
- Keep liveness shallow; avoid killing app due to external dependency blip.
- Include critical local readiness checks (migrations done, port open).
- Use thresholds to avoid flapping.

## Common mistakes (and how to avoid them)
- Liveness checks that depend on remote services (cascade restarts).
- Shallow readiness sending traffic to unready app.
- No startup probe for slow-starting JVM apps.
- Health endpoint too expensive/heavy.

## Production checklist
- Define SLOs/alerts for health checks signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- Health pass/fail counts, flap rate.
- Time in not-ready state during deploy.
- Restart count due to liveness failures.
- Traffic errors correlated with health transitions.

## Senior-level interview answer
"Health checks tell the platform whether to route traffic or restart. I separate readiness (traffic), liveness (process stuck), and startup (boot). Senior engineers avoid dependency-coupled liveness checks and tune thresholds to prevent flapping during deploys/incidents."

## Quick self-check
- Can I draw the health checks path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
