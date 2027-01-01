# Health checks

> **Health checks** · Module 20 — Fault Tolerance Patterns

## The idea in plain words
Health checks let the platform and load balancers determine whether an instance is alive and able to serve traffic, so dead or unhealthy instances are restarted or removed from rotation.

## Why you care
Fast, accurate health detection is how failover, auto-healing, and safe rollouts work. Bad health checks either route traffic to broken instances or restart healthy ones, causing outages.

## Check styles
1. **Push / heartbeat:** instance periodically reports liveness; missed heartbeats = unhealthy (TTL lease).
2. **Pull / active probe:** orchestrator or LB calls an endpoint (`/health`, `/ready`) or opens TCP.
3. **Shallow vs deep:** shallow checks process liveness; deep checks verify critical dependencies (use sparingly to avoid cascading removal).

## Design rules
- Separate **liveness** (restart me), **readiness** (route to me), and **startup** (still initializing) checks.
- Make probes lightweight, fast, and not dependent on unrelated services.
- Tune interval, timeout, failure threshold, and success threshold to avoid flapping.
- Protect health endpoints from unauthenticated info leakage.

## Picture the flow
```text
Probe/heartbeat -> pass: stay in rotation | fail N times: remove from LB / restart
   -> recover M times: rejoin rotation
```

## A concrete example
Kubernetes probes `/ready` every 5 s (3 failures → remove from Service endpoints) and `/live` every 10 s (3 failures → restart the container), with a startup probe for slow boot.

## Common mistakes
- One combined health endpoint causing healthy pods to be killed when a dependency blips.
- Too-aggressive thresholds → flapping and cascading restarts.
- Deep health checks that mark every instance unhealthy when one shared DB hiccups.

## What to watch (metrics)
- Health-check pass rate, restart rate, endpoint add/remove churn, false-positive/false-negative detections.

## 30-second interview answer
"Health checks detect dead/unready instances via heartbeats or active probes. I separate liveness (restart), readiness (routing), and startup probes, keep checks lightweight and dependency-decoupled, and tune thresholds to avoid flapping."
