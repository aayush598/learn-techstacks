# Kubelet

> **Kubelet** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
The kubelet is the node agent that receives PodSpecs from the API server (or local manifests) and ensures the containers described in them are running and healthy.

## Why you care
It's the final executor of every Pod on a node — starting containers, running probes, enforcing resource limits, reporting status, and handling graceful termination.

## Responsibilities
1. **Pod sync:** watches its assigned PodSpecs via API server, reconciles containers through CRI (containerd/CRI-O).
2. **Probes:** runs startup, liveness, readiness (exec/HTTP/TCP) and reacts (restart or remove endpoints).
3. **Volume/CNI setup:** mounts volumes (CSI), calls CNI to configure pod networking.
4. **Status reporting:** publishes Pod/Node conditions, resource usage, and events.
5. **Eviction:** kills pods under node memory/disk/PID pressure, respecting QoS.
6. **Graceful termination:** sends SIGTERM, runs `preStop`, waits `terminationGracePeriodSeconds`, then SIGKILL.

## Picture the flow
```text
API Server --PodSpec--> kubelet --CRI--> containerd -> containers
   probes/volumes/CNI managed by kubelet; status/events reported back to API Server
```

## A concrete example
A pod's liveness probe fails 3 times; kubelet kills and restarts that container, writes an event, and reports `Liveness probe failed` in `kubectl describe pod`.

## Common mistakes
- Misconfigured probes (external dependency checks → cascading restarts) or too-short grace periods (dropped requests).
- Running kubelet with `anonymous-auth` enabled (security risk).
- Ignoring node pressure/eviction thresholds → unexpected pod evictions.

## What to watch (metrics)
- kubelet sync time, probe failures/restarts, eviction count, node conditions, CRI errors.

## 30-second interview answer
"Kubelet is the node agent that turns PodSpecs into running containers via CRI, managing probes, volumes/CNI, status reporting, eviction, and graceful termination; I tune probes and grace periods carefully and watch for pressure-driven evictions."
