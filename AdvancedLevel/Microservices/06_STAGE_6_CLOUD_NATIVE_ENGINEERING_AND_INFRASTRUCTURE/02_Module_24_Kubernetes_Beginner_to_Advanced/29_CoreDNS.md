# CoreDNS

> **Ingress** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
CoreDNS is the cluster's DNS server, resolving Service and Pod names to IPs and serving as the discovery backbone for workloads inside Kubernetes.

## Why you care
Every service-to-service call starts with a DNS lookup. CoreDNS availability, caching, and Ndots behavior directly affect latency and reliability.

## How it works
1. Runs as a Deployment in `kube-system`, exposed by a kube-dns Service (ClusterIP, e.g. `10.96.0.10`), configured via the `Corefile` ConfigMap.
2. Pods get `nameserver`, `search` domains (`<ns>.svc.cluster.local`, `svc.cluster.local`, `cluster.local`), and `ndots:5` in `/etc/resolv.conf`.
3. **ClusterIP Service** → single VIP; **headless Service** → all ready pod IPs; **StatefulSet pod** → stable per-pod record.
4. Caches answers (TTL-based), forwards external names to upstream DNS, supports negative caching and `autopath`.

## Picture the flow
```text
Pod -> "orders" -> CoreDNS -> search domains -> orders.default.svc.cluster.local -> 10.96.1.20
   headless: "db" -> [10.244.1.5, 10.244.2.6, ...]   |   external: forward to upstream DNS
```

## A concrete example
`curl http://orders:8080` from namespace `default` triggers `orders.default.svc.cluster.local` lookup via CoreDNS, returning the `orders` Service ClusterIP.

## Common mistakes
- `ndots:5` causing external names with ≤4 dots (e.g. `api.example.com`) to search cluster domains first → extra DNS queries/latency (use FQDN with trailing dot or `autopath`).
- Running too few CoreDNS replicas / no autoscaling → DNS bottleneck at scale.
- Search-domain NXDOMAIN amplification overwhelming CoreDNS (use `ndots:2` or NodeLocal DNSCache).

## What to watch (metrics)
- DNS query latency p99, NXDOMAIN rate, cache hit ratio, CoreDNS CPU/memory and query rate, resolution failures.

## 30-second interview answer
"CoreDNS resolves Service (VIP or headless pod IPs) and pod names via search domains, caching responses and forwarding external queries; I watch `ndots:5` search amplification and scale CoreDNS (with NodeLocal DNSCache in large clusters)."
