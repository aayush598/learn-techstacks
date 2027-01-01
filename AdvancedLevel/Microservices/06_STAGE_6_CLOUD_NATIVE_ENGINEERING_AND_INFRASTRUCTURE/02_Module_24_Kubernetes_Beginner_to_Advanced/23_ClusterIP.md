# ClusterIP

> **Services** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
ClusterIP is the default Service type, giving a service an internal-only virtual IP reachable from within the cluster but not from outside.

## Why you care
It's the backbone of internal service-to-service communication — stable addressing and load balancing for east-west traffic without exposing anything publicly.

## How it works
1. API server allocates a virtual IP from the `--service-cluster-ip-range` (e.g. `10.96.0.0/12`).
2. It's a **virtual** IP: no interface owns it; kube-proxy programs iptables/IPVS (or Cilium eBPF) on every node.
3. CoreDNS maps `<service>.<namespace>.svc.cluster.local` → ClusterIP.
4. Requests to `ClusterIP:port` are DNAT'd to a ready pod from the EndpointSlice.
5. `externalTrafficPolicy` doesn't apply (internal only).

## Picture the flow
```text
Pod in ns A -> orders:80 -> DNS -> ClusterIP 10.96.1.20 -> kube-proxy DNAT -> ready pod 10.244.2.7:8080
   (never reachable from outside the cluster)
```

## A concrete example
`apiVersion: v1, kind: Service, type: ClusterIP` with `selector: app=orders` and `port: 80, targetPort: 8080`; internal callers use `http://orders` and traffic spreads across ready pods.

## Common mistakes
- Trying to curl a ClusterIP from a laptop outside the cluster (use `kubectl port-forward`, NodePort, or Ingress).
- Exposing internal services via NodePort/LoadBalancer unnecessarily (security risk).
- Assuming ClusterIP performs health checks (readiness probes drive EndpointSlice membership).

## What to watch (metrics)
- EndpointSlice ready endpoints, Service DNS resolution success, internal connection errors/timeouts, ClusterIP range exhaustion.

## 30-second interview answer
"ClusterIP is the default internal-only Service: a virtual IP from the service CIDR, resolved by CoreDNS and implemented by kube-proxy/eBPF rules that DNAT to ready endpoint pods. I keep internal services ClusterIP and expose only edge services externally."
