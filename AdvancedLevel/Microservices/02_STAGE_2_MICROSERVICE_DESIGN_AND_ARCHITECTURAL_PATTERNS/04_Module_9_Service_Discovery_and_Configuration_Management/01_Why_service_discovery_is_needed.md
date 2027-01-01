# Why service discovery is needed

> **Why service discovery is needed** · Module 9 — Service Discovery and Configuration Management

## The idea in plain words
Service discovery solves "where do I send this request right now?" when instances are constantly created, destroyed, and moved. Hard-coded IPs break the moment a container restarts or autoscaling changes the fleet.

## Why you care
In dynamic cloud and Kubernetes environments, instance IPs are ephemeral and there are many replicas behind each service. Discovery gives clients a stable name and a live list of healthy endpoints, decoupling deployment from configuration.

## The problem it solves
1. **Ephemeral IPs:** containers/VMs come and go; a fixed IP is stale within minutes.
2. **Elastic scale:** replicas grow from 3 to 30 under load — callers must find the new ones.
3. **Failures:** unhealthy or terminated instances must be removed quickly from routing.
4. **Location transparency:** callers use a logical service name, not a machine address.
5. **Decoupling:** deploys don't require updating config in every consumer.

## Picture the flow
```text
Without discovery: Client -> hard-coded 10.0.1.7 (breaks on restart/scale)
With discovery:    Client -> "orders" -> Registry -> [10.0.1.7, 10.0.1.9, ...] healthy
```

## A concrete example
A checkout service is deployed across 12 pods with IPs assigned at startup; using discovery it resolves `orders.prod` to the current healthy pod IPs instead of any static address.

## Common mistakes
- Hard-coding IPs or hostnames in config and re-deploying consumers on every infrastructure change.
- Assuming DNS alone (with a long TTL) gives instant health awareness.
- Not handling the discovery service itself being unavailable (cache last-known-good endpoints).

## What to watch (metrics)
- Stale-endpoint error rate, discovery lookup latency, time from instance termination to traffic removal.

## 30-second interview answer
"Service discovery is needed because instance IPs are ephemeral and replica counts change constantly. It maps a stable service name to the current healthy endpoints so callers don't hard-code addresses and deploys stay decoupled from consumers."
