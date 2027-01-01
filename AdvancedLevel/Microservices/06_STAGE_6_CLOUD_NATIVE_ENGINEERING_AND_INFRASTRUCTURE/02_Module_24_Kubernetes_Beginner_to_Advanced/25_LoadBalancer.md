# LoadBalancer

> **Services** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
A LoadBalancer Service provisions an external cloud load balancer that routes internet traffic into the cluster's Service and backend pods.

## Why you care
It's the simplest way to expose a service publicly with a real external IP and cloud-managed health checks — though each one costs a LB, so Ingress/Gateway is used to consolidate.

## How it works
1. `type: LoadBalancer` triggers the cloud-controller-manager to create an external LB (e.g. AWS NLB/ALB, GCP LB).
2. LB listens on `port` and forwards to NodePorts or directly to pod IPs (with cloud-native CNI / `LoadBalancerIP` / `externalTrafficPolicy: Local`).
3. LB health checks target nodes/pods; unhealthy nodes are removed.
4. `status.loadBalancer.ingress` reports the external IP/hostname.
5. `externalTrafficPolicy: Local` preserves client source IP and avoids an extra hop (needs LB node health checks).

## Picture the flow
```text
Internet -> Cloud LB (external IP) -> NodePort/direct pod IP -> Service -> ready Pod
```

## A concrete example
An AWS NLB created by a LoadBalancer Service with `externalTrafficPolicy: Local` routes to only nodes hosting healthy `api` pods, preserving real client IPs for rate limiting and audit.

## Common mistakes
- Creating one LoadBalancer per microservice (cost and quota explosion; use Ingress/Gateway sharing one LB).
- `externalTrafficPolicy: Local` without proper LB health checks (blackholing traffic to pod-less nodes).
- Forgetting L7 needs (path/host routing, TLS termination) — an L4 NLB alone doesn't provide them.

## What to watch (metrics)
- LB health-check pass rate, external IP provisioning time, client source IP preservation, LB cost/count, 4xx/5xx.

## 30-second interview answer
"LoadBalancer Services provision a cloud L4 LB with an external IP forwarding into NodePorts or pod IPs; I use `externalTrafficPolicy: Local` to preserve client IP and avoid hops, and consolidate many services behind Ingress/Gateway to control cost."
