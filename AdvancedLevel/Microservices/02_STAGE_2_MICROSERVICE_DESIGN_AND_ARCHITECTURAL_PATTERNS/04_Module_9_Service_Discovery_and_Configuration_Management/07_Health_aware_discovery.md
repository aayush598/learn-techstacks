# Health aware discovery

> **Health aware discovery** · Module 9 — Service Discovery and Configuration Management

## The idea in plain words
Health-aware discovery only returns instances that are actually healthy and ready to serve, not merely registered — filtering out crashed, warming-up, or degraded endpoints.

## Why you care
Registration alone proves an instance *existed*, not that it can serve requests now. Health gating is what prevents traffic from hitting cold-start pods, deadlocks, or failed instances during rollouts and outages.

## Health signals
1. **Heartbeat / TTL lease:** instance periodically renews; silence = unhealthy (push model).
2. **Active health checks:** registry/LB probes `/health` over HTTP/TCP (pull model).
3. **Readiness vs liveness:** readiness controls traffic routing (can be temporarily removed); liveness triggers restart.
4. **Application-level signals:** saturation, error rate, circuit-breaker state, or graceful-drain flag.

## Picture the flow
```text
Probe / heartbeat -> health status -> Registry endpoint pool
   passing: routable | failing: removed -> clients retry other instances
```

## A concrete example
A Kubernetes readiness probe on `/ready` fails while a pod warms its cache, so the Service withholds traffic until warm; a liveness probe restarts it only if truly stuck.

## Common mistakes
- Using one `/health` endpoint for both readiness and liveness (restarting warming pods or routing to deadlocked ones).
- Health checks that return 200 even when critical dependencies are down (or check every dependency, causing cascading removal).
- Too-slow detection windows leaving dead endpoints in rotation.

## What to watch (metrics)
- Healthy vs total instance count, health-check failure rate, traffic to unhealthy instances, failover time.

## 30-second interview answer
"Health-aware discovery filters endpoints by live health/readiness signals — heartbeats, active probes, and drain state — rather than registration alone. I separate readiness (traffic gating) from liveness (restart) and tune detection speed against false positives."
