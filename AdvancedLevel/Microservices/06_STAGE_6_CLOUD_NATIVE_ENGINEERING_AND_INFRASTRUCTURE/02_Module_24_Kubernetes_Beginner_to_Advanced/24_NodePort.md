# NodePort

> **Services** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
NodePort exposes a Service on a static port (30000–32767) on every node's IP, routing that traffic through the Service to backend pods.

## Why you care
It's a simple way to reach a service from outside the cluster (or for a cloud LoadBalancer to target), useful for dev/testing — but rarely the best production edge.

## How it works
1. Set `type: NodePort`; Kubernetes allocates a port in `30000–32767` (or you specify `nodePort`).
2. kube-proxy programs rules so `<any-node-ip>:<nodePort>` → Service ClusterIP → ready pods.
3. Reachable at any node's IP, even if that node runs no matching pod (kube-proxy routes across nodes).
4. `externalTrafficPolicy`: `Cluster` (default, spreads across all pods but SNATs source IP) vs `Local` (preserves client IP, only nodes with local pods serve, may drop traffic on pod-less nodes).

## Picture the flow
```text
External client -> NodeIP:31000 --kube-proxy--> ClusterIP --> ready Pod (on any node)
```

## A concrete example
`kubectl expose deployment web --type=NodePort --port=80` allocates `31000`; you reach `http://<node-ip>:31000` from outside the cluster.

## Common mistakes
- Using NodePort as the production public edge (fixed high port, node IP changes, no TLS/L7 routing — prefer Ingress/Gateway/LoadBalancer).
- `externalTrafficPolicy: Local` with a load balancer hitting nodes that have no local pods (dropped traffic / needs health checks).
- Port collisions when statically assigning `nodePort` across Services.

## What to watch (metrics)
- NodePort reachability, source IP preservation, unequal load with `Local` policy, port conflicts.

## 30-second interview answer
"NodePort exposes a Service on a static 30000–32767 port on every node, forwarding to backend pods via kube-proxy; I use it for dev or as an LB target, prefer Ingress/Gateway for production edge, and watch `externalTrafficPolicy` trade-offs."
