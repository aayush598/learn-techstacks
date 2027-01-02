# Readiness probes

> **Readiness probes** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
A readiness probe determines whether a pod is ready to serve traffic; if the probe fails, the pod is removed from the Service endpoints (but not restarted), allowing traffic to be routed to healthy pods.

## Why you care
Readiness gates traffic routing without restarting the pod: it keeps traffic off pods that are still initializing, draining, or temporarily unable to serve, and re‑adds them once they pass the probe.

## How it works
1. The orchestrator periodically executes a check (HTTP GET, TCP socket, or `exec` command) defined in the pod spec's `readinessProbe`.
2. On `failureThreshold` consecutive failures, the pod's IP is removed from the Service `EndpointSlice`.
3. On `successThreshold` consecutive successes (after having been removed), the pod IP is added back to rotation.
4. **preStop** hook can include a short delay so in‑flight requests drain before the pod terminates.
5. The probe should reflect the pod's actual ability to serve traffic; heavy dependency checks should be avoided to prevent false failures.

## Picture the flow
```text
Pod starting → /ready checks → first success → added to Service endpoints
   → /ready fails N times → removed from endpoints
   → /ready succeeds M times → added back → traffic can route to it
```

## A concrete example
A web service pod has a readiness probe `httpGet /api/health, period 5s, failureThreshold 3`; during a deployment, the new pod runs its init scripts; until the health endpoint returns 200, it stays out of the Service load‑balancer, so no user traffic is sent to it.

## Common mistakes
- Using readiness to check every downstream dependency (one DB blip removes all pods → total outage).
- No `preStop` drain delay, so traffic arrives during termination (causing 502s during rollouts).
- Readiness passing before the app is actually ready to serve (e.g., caching layers not warm).

## What to watch (metrics)
- Ready/not‑ready pod count, 502/503 during deploys, time to join/leave endpoints, preStop drain effectiveness.

## 30-second interview answer
"Readiness gates traffic routing without restarting: failing pods are removed from endpoints until they can serve again. I gate on real local readiness, add a preStop drain delay to avoid deploy 502s, and avoid coupling readiness to all dependencies."
