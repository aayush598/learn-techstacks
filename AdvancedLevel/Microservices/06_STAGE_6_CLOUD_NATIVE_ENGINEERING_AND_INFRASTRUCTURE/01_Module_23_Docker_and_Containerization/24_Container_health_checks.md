# Container health checks

> **Resource limits** · Module 23 — Docker and Containerization

## The idea in plain words
A container health check (`HEALTHCHECK` or orchestrator probe) periodically tests whether the container's main process is functioning, so unhealthy instances can be reported, restarted, or removed from rotation.

## Why you care
A process can be "running" while deadlocked or unable to serve. Health checks tie container status to actual readiness, enabling self-healing and safe rollouts.

## How to configure
1. **Dockerfile:** `HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 CMD curl -f http://localhost/health || exit 1`.
2. States: `starting` → `healthy` / `unhealthy` (after consecutive failures).
3. **Docker** reports health status; **Kubernetes** uses startup/liveness/readiness probes instead (and ignores Dockerfile HEALTHCHECK).
4. Prefer application-aware HTTP/TCP checks that reflect ability to serve; keep them lightweight and dependency-decoupled.

## Picture the flow
```text
start-period -> probe every interval -> consecutive fails -> unhealthy -> restart/remove
   -> passes -> healthy
```

## A concrete example
`HEALTHCHECK --interval=15s --timeout=2s --retries=3 CMD wget -qO- http://localhost:8080/ready || exit 1` marks the container unhealthy after 45 s of failures so an orchestrator can replace it.

## Common mistakes
- Checking external dependencies in the health check (one DB blip marks all containers unhealthy).
- `start-period` too short for slow boot → premature unhealthy state.
- Heavy health checks that consume significant CPU or hammer dependencies.

## What to watch (metrics)
- Healthy vs unhealthy container count, health-check latency/failure rate, false restarts/removals.

## 30-second interview answer
"Container health checks periodically probe the app's ability to serve, moving starting→healthy/unhealthy after consecutive failures to drive self-healing — kept lightweight and local, with a startup grace period; in Kubernetes, native probes replace Dockerfile HEALTHCHECK."
