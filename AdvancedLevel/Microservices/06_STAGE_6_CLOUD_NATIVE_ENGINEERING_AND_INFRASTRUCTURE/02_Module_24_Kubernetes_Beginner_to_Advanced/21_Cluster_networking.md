# Cluster networking

> **Cluster networking** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
Kubernetes cluster networking gives every Pod a unique IP and lets pods, services, and external clients communicate, built on a CNI plugin plus kube-proxy and DNS.

## The four communication types
1. **Pod ↔ Pod:** same node via local bridge; across nodes via CNI overlay or routed underlay (BGP/VPC routes).
2. **Pod ↔ Service:** Service VIP → kube-proxy/eBPF DNAT → backend Pod IP.
3. **Pod ↔ External:** SNAT via node/cloud NAT for egress; Ingress/Gateway/LoadBalancer for ingress.
4. **External ↔ Service:** NodePort, LoadBalancer, Ingress, Gateway API.

## The Kubernetes networking model (requirements)
- All pods can communicate without NAT (on the pod network).
- All nodes can communicate with all pods without NAT.
- A pod sees its own IP as others see it.
- CNI implements pod IPAM + connectivity; NetworkPolicies enforce L3/L4 isolation.

## Picture the flow
```text
Pod A (10.244.1.5) --CNI overlay/route--> Pod B (10.244.2.8)
   Pod A -> Service VIP 10.96.0.10 --kube-proxy--> Pod B
   External -> Ingress/LB -> Service -> Pod
```

## A concrete example
Cilium (eBPF + BGP or overlay) assigns each pod a routable IP, enforces NetworkPolicies in eBPF, and replaces kube-proxy for Service load balancing with lower latency.

## Common mistakes
- Overlapping Pod/Service CIDRs with VPC ranges (routing conflicts; plan CIDRs up front).
- Choosing a simple overlay without considering NetworkPolicy support or scale.
- Assuming default networking isolates tenants (default-allow; add default-deny policies).

## What to watch (metrics)
- Pod IP allocation failures, cross-node latency/drops, CNI errors, NetworkPolicy enforcement, egress NAT capacity.

## 30-second interview answer
"Kubernetes requires flat pod-to-pod connectivity without NAT implemented by a CNI plugin (Calico/Cilium), with kube-proxy/eBPF for Services and CoreDNS for discovery; I plan non-overlapping CIDRs and enforce default-deny NetworkPolicies."
