# Design service discovery for multi‑region clusters

> **Design service discovery for multi‑region clusters** · Module 45 — Infrastructure and Developer Platform Systems

## The idea in plain words
Service discovery in a multi‑region environment enables workloads in any region to find and communicate with services deployed in other regions, using a combination of local DNS, global name spaces, and health‑aware routing so that clients can transparently interact with services regardless of where they run.

## Why you care
In a globally distributed Kubernetes cluster, services often have replicas in multiple regions. Clients need a stable endpoint that resolves to the nearest healthy replica, and operators need the ability to shift traffic across regions during failures or load‑balancing scenarios.

## Design approaches
1. **Global DNS with regional records:** run a global DNS service (e.g., AWS Route 53, Azure DNS, CoreDNS with external‑name plugins) that publishes A/AAAA records per region, each pointing to the regional Service VIP.
2. **Service mesh cross‑cluster discovery:** configure service mesh (Istio/Linkerd) with multi‑cluster connectivity (e.g., Istio Multi‑Cluster or Linkerd Multi‑Cluster) so that each cluster’s service registry knows about services in other clusters.
3. **Sidecar‑based resolver:** deploy a sidecar resolver (Conduit, Envoy) that queries a central Consul or etcd cluster replicated across regions; the resolver returns a list of healthy endpoints with weights.
4. **Client‑side discovery with region preference:** client libraries (Go, Java, Node) use a preferred region flag, fall back to other regions on failure, and cache results with TTL aware of regional health.

## Picture the flow
```text
Client → DNS or mesh resolver → regional Service VIP (nearby) → if unhealthy → query secondary regional VIP → successful backend selected
```

## A concrete example
A Go microservice uses the `civo` DNS resolver plugin that first queries `svc.global.example.com`; CoreDNS returns `us‑east‑1.svc.example.com` with TTL 30 s. The service makes its request; if it receives 5xx for 3 consecutive checks, it retries with the `eu‑central‑1.svc.example.com` record.

## Common mistakes
- Hard‑coding regional Service IPs in client code (breaks when IPs change).
- Using a single global DNS record without regional health checks (sends traffic to unhealthy region).
- Caching DNS results for too long, delaying failover.

## What to watch (metrics)
- DNS resolution latency, regional record TTL adherence, failover time, cache miss rate, cross‑region request success rate.

## 30-second interview answer
"Service discovery across regions combines global DNS with regional health checks, mesh‑based cross‑cluster registries, and client‑side fallback logic; I keep TTLs short, use health‑aware resolvers, and cache with TTL awareness so failover is fast and reliable."
