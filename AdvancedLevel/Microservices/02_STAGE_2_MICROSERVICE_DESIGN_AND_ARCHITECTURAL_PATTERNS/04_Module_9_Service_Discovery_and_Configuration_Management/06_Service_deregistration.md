# Service deregistration

> **Service deregistration** · Module 9 — Service Discovery and Configuration Management

## The idea in plain words
Service deregistration removes an instance from the registry so it stops receiving traffic — either gracefully on shutdown or automatically when health checks/TTLs detect it is gone.

## Why you care
Bad deregistration is a top cause of errors during deploys: traffic keeps hitting terminated instances until retries drain. Graceful deregistration (drain, then exit) plus fast health-based removal prevents 502/503 spikes.

## How it works, step by step
1. **Graceful shutdown:** instance marks itself unhealthy / deregisters *before* stopping listeners.
2. **Drain:** load balancer/discovery stops sending new requests; in-flight requests finish (with a bounded grace period).
3. **Hard failure:** if the instance crashes, heartbeats stop or checks fail → registry evicts after a TTL/detection window.
4. Consumers refresh/drop the endpoint and retry elsewhere.
5. Kubernetes does this via endpoint removal on Pod termination with `preStop` + `terminationGracePeriodSeconds`.

## Picture the flow
```text
SIGTERM -> deregister / fail readiness -> drain in-flight -> exit
   crash -> no heartbeat -> TTL expiry -> registry evicts -> clients refresh
```

## A concrete example
A pod receives SIGTERM, a `preStop` hook sleeps briefly to let endpoint propagation finish, readiness fails so kube-proxy removes it, and only then the app shuts down — zero 502s during rollout.

## Common mistakes
- Killing the process immediately without deregistering or draining (in-flight requests reset).
- Too-long TTL/health-check intervals keeping dead instances in rotation for minutes.
- Deregistering before endpoint changes propagate to all clients (race with in-flight traffic).

## What to watch (metrics)
- 502/503 spikes during deploys, time from termination to endpoint removal, in-flight error count.

## 30-second interview answer
"Deregistration removes instances from discovery on shutdown (graceful drain before exit) or automatically via health/TTL on crash. I pair explicit deregistration/readiness failure with a drain period and short detection windows to avoid deploy-time 502s."
