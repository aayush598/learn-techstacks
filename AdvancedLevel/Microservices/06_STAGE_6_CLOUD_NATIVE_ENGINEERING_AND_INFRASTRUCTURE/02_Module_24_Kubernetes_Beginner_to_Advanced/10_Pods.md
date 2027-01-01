# Pods

> **Pods** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
A Pod is the smallest deployable unit in Kubernetes — one or more tightly coupled containers that share a network namespace (IP, ports), volumes, and a lifecycle, scheduled together on one node.

## Why you care
Pods are the atomic unit of scheduling and scaling. Understanding their shared context explains sidecars, networking, and why you usually manage them via Deployments rather than directly.

## Key properties
1. **Shared network:** one IP and port space; containers talk via `localhost`; distinct containers must not bind the same port.
2. **Shared storage:** Pod-level volumes mounted into containers; ephemeral `emptyDir` lives as long as the Pod.
3. **Shared lifecycle:** scheduled on a single node; if a container dies, restart policy applies; a Pod's IP changes on recreation.
4. **Multi-container pattern:** a main app container + helper sidecars (proxy, logger, config reload); init containers run before app containers.
5. **Ephemeral:** Pods are disposable — use controllers (Deployment/StatefulSet) for self-healing.

## Picture the flow
```text
[Pod on Node X: shared IP 10.244.1.5 + shared volumes]
   [init container] -> [app container :8080] + [envoy sidecar :9901]
```

## A concrete example
A Pod has an `app` container on port 8080 and an Envoy sidecar; they share the Pod IP so inbound traffic hits Envoy on 15006 which forwards to `localhost:8080`.

## Common mistakes
- Running multiple instances of the same app in one Pod (scale with replicas, not containers in a Pod).
- Relying on a Pod's IP (use a Service/Stable identity; IPs change on restart).
- Creating bare Pods without a controller (no self-healing on node failure).

## What to watch (metrics)
- Pod phase/conditions, restarts, pending time, init-container duration, OOMKilled events.

## 30-second interview answer
"A Pod is the smallest deployable unit: co-located containers sharing an IP, port space, volumes, and lifecycle on one node, designed for an app plus sidecars. Pods are ephemeral, so I always manage them via controllers and reach them through Services."
