# Server side discovery

> **Server side discovery** · Module 9 — Service Discovery and Configuration Management

## The idea in plain words
In server-side discovery, the client sends a request to a load balancer or router, which queries the service registry and forwards the request to a healthy instance. Clients stay simple and registry-agnostic.

## Why you care
Itcentralizes discovery and load-balancing logic in infrastructure (Kubernetes Service, AWS ALB + ECS, Envoy), so any language or client can call a service by name without special libraries.

## How it works, step by step
1. Service instances register with (or are tracked by) the platform/registry.
2. Client sends one request to a stable virtual IP/DNS name (the LB).
3. The LB resolves healthy backends from the registry/endpoint list.
4. It picks an instance by its balancing algorithm and forwards the request.
5. Health checks keep dead instances out of rotation.

## Picture the flow
```text
Client -> stable LB / Service VIP -> (queries healthy endpoints) -> Instance B
   (client knows nothing about registry or instance IPs)
```

## A concrete example
A Kubernetes `Service` gives `orders` a stable ClusterIP; kube-proxy/Envoy routes to healthy pods based on labels and readiness probes, and the calling pod just uses DNS `orders`.

## Common mistakes
- Assuming the LB removes the need for client timeouts/retries (it adds a hop and can still fail).
- Poor health checks that route to not-ready instances during startup.
- Letting the LB become a bottleneck or SPOF without horizontal scaling.

## What to watch (metrics)
- LB p99 added latency, healthy-backend count, 502/503 rate, endpoint churn.

## 30-second interview answer
"In server-side discovery the client calls a stable load balancer/VIP, which consults the registry and forwards to a healthy instance. It keeps clients simple and language-agnostic (e.g. Kubernetes Services, ALB), at the cost of an extra hop and LB availability to manage."
