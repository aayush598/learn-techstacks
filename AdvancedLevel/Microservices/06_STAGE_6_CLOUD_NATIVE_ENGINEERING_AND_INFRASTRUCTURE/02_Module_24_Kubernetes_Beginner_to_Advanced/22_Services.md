# Services

> **Services** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
A Kubernetes Service provides a stable virtual IP and DNS name for a set of pods selected by labels, load-balancing traffic to healthy endpoints as pods come and go.

## Why you care
Pod IPs are ephemeral. Services decouple callers from pod churn, giving discovery, load balancing, and failover for dynamic workloads.

## How it works
1. Define `selector` (e.g. `app=orders`) and `ports` (port → targetPort).
2. Endpoints/EndpointSlice controller keeps the list of ready pod IPs synced.
3. kube-proxy (or eBPF) programs VIP → backend rules on every node.
4. CoreDNS resolves `<service>.<namespace>.svc.cluster.local` to the Service VIP.
5. Traffic is balanced across ready endpoints (with optional `sessionAffinity: ClientIP`).

## Service types
- **ClusterIP:** internal-only virtual IP (default).
- **NodePort:** exposes on each node's IP at a fixed port (30000–32767).
- **LoadBalancer:** provisions an external cloud LB.
- **ExternalName:** CNAME alias to an external DNS name.
- **Headless (`clusterIP: None`):** no VIP, returns individual pod IPs (for StatefulSets/direct discovery).

## Picture the flow
```text
Client -> orders.default.svc.cluster.local:80 (ClusterIP 10.96.1.20)
   --kube-proxy/eBPF--> PodIP 10.244.1.5:8080 (ready endpoint)
```

## A concrete example
`Service orders` with `selector app=orders`, `port: 80 → targetPort: 8080`; callers always use `orders:80` while pods scale from 3 to 20 with zero client config changes.

## Common mistakes
- Wrong `selector` (no endpoints → 502/connection refused).
- `port` vs `targetPort` vs `nodePort` confusion.
- Using `sessionAffinity` for sticky state instead of externalizing sessions (uneven load, poor failover).

## What to watch (metrics)
- Endpoint count ready vs expected, Service connection errors/502, VIP DNS resolution, session-affinity skew.

## 30-second interview answer
"A Service gives a stable VIP and DNS name to a label-selected set of pods, with EndpointSlices tracking ready backends and kube-proxy/eBPF load-balancing to them; I pick ClusterIP/NodePort/LoadBalancer/Headless by exposure need and watch endpoint health."
