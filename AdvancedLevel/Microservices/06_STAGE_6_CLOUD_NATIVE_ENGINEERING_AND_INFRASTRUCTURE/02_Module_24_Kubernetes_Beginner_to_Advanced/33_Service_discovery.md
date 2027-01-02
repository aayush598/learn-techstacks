# Service discovery

> **Cluster networking** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
Kubernetes provides built-in service discovery so pods can find and connect to each other by name without hard-coding IPs, using CoreDNS, Services, and environment variables.

## Why you care
In a dynamic cluster where pods scale up/down and IPs change, service discovery decouples callers from pod addresses — callers use a stable DNS name or Service, and the system resolves it to current healthy endpoints.

## How it works
1. **DNS:** Every Service gets a DNS record `<service>.<namespace>.svc.cluster.local` → ClusterIP (or headless → all pod IPs).
2. **Environment variables:** When a Service is created, Kubelet injects env vars for `SERVICE_HOST`/`SERVICE_PORT` (legacy, static snapshot at pod start).
3. **Sidecar resolvers:** Apps can use their own DNS client libraries (e.g. c-ares, getaddrinfo) querying the cluster DNS.
4. **Service types:** ClusterIP (internal), NodePort, LoadBalancer, ExternalName (CNAME to external DNS).

## Picture the flow
```text
Pod -> DNS query "orders" -> CoreDNS -> orders.default.svc.cluster.local -> Service ClusterIP -> EndpointSlice -> ready Pod IPs
```

## A concrete example
A Go microservice calls `http://payment-service:443`; CoreDNS resolves to the `payment-service` ClusterIP, kube-proxy load-balances to ready pods, TLS terminates at the ingress or service mesh.

## Common mistakes
- Relying on env vars for dynamic discovery (they're a snapshot at pod creation; new pods/service changes won't be seen without restart).
- Mixing Service DNS with external DNS without `externalName` handling.
- Assuming all pods can reach all Service VIPs across namespaces without NetworkPolicies.

## What to watch (metrics)
- DNS resolution latency, NXDOMAIN errors, CoreDNS query rate, env var staleness, cross-namespace Service access.

## 30-second interview answer
"Kubernetes gives every Service a DNS record `<name>.<ns>.svc.cluster.local` resolved by CoreDNS; callers use the Service name and kube-proxy/eBPF routes to ready pods; env vars are a static snapshot at pod start, so I use DNS for runtime discovery and only env vars for simple, fixed configs."
