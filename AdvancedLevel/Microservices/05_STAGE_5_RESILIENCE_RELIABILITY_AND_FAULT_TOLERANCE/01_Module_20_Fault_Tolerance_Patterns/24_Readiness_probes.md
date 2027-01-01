# Readiness probes

> **Readiness probes** · Module 20 — Fault Tolerance Patterns

## The idea in plain words
A readiness probe answers "should this instance receive traffic right now?" — if it fails, the instance is removed from the load balancer/Service endpoints without being restarted.

## Why you care
Readiness enables zero-downtime rollouts and graceful degradation: it keeps traffic off cold-starting pods, draining pods, or instances that can't currently serve — and lets them rejoin when ready.

## How it works, step by step
1. Orchestrator periodically checks `/ready` (HTTP/TCP/exec).
2. On `failureThreshold` failures, remove the pod IP from Service endpoints (no restart).
3. On `successThreshold` successes, add it back to rotation.
4. Use a **preStop hook** (with a short delay) on termination to let endpoint removal propagate before shutdown.
5. Check genuine ability to serve (warmed cache, migrations done, critical local state ready), avoiding heavy dependency coupling.

## Picture the flow
```text
Pod starting / draining / degraded -> /ready fails -> removed from endpoints
   -> ready again -> rejoin rotation (no restart)
```

## A concrete example
A pod warms a 30 s in-memory cache; readiness fails until warm so no user hits an empty cache. On SIGTERM, preStop fails readiness and sleeps 5 s so in-flight requests drain before exit.

## Common mistakes
- Using readiness to check every downstream dependency (one DB blip removes all pods → total outage).
- No preStop drain delay, so traffic arrives during termination (502s during rollouts).
- Readiness passing before the app is actually ready to serve.

## What to watch (metrics)
- Ready/not-ready pod count, 502/503 during deploys, time to join/leave endpoints, preStop drain effectiveness.

## 30-second interview answer
"Readiness gates traffic routing without restarting: failing pods are removed from endpoints until they can serve again. I gate on real local readiness, add a preStop drain delay to avoid deploy 502s, and avoid coupling readiness to all dependencies."
