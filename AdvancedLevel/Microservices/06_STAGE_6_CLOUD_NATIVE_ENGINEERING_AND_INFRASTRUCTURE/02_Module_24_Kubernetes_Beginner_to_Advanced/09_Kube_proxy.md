# Kube-proxy

> **Kubelet** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
kube-proxy runs on every node and programs local networking rules (iptables, IPVS, or eBPF) so traffic to a Service's virtual IP is load-balanced to the right backend Pods.

## Why you care
It's what makes Services work: a stable VIP/DNS name transparently routes to changing, healthy pod IPs across nodes.

## How it works
1. Watches API server for **Services** and **EndpointSlices**.
2. Programs kernel rules on the node:
   - **iptables mode:** DNAT to a random ready endpoint (default, scales poorly with thousands of Services).
   - **IPVS mode:** kernel L4 LB with hash/least-conn scheduling, better scale.
   - **eBPF mode (e.g. Cilium):** replaces kube-proxy entirely with eBPF datapath.
3. Traffic to `ServiceIP:port` is redirected to a healthy `PodIP:port`; sessionAffinity can stick to one backend.
4. Only handles **ClusterIP/NodePort/LoadBalancer** virtual IPs, not external ingress.

## Picture the flow
```text
Pod -> Service VIP (10.96.0.10:80) --kube-proxy iptables/IPVS DNAT--> PodIP 10.244.1.5:8080
   (EndpointSlice updates keep the backend list current)
```

## A concrete example
`curl http://orders.default.svc:8080` hits the ClusterIP, and kube-proxy's IPVS rules load-balance to one of 5 ready `orders` pods.

## Common mistakes
- Using `sessionAffinity: ClientIP` without understanding uneven load / source NAT side effects.
- Assuming kube-proxy does health checks (it just uses EndpointSlice readiness; probes decide readiness).
- Staying on iptables mode in very large clusters (rule-update latency; switch to IPVS/eBPF).

## What to watch (metrics)
- Rule-sync latency, dropped/conntrack-full errors, IPVS backend count, Service 502/timeout rate.

## 30-second interview answer
"kube-proxy watches Services and EndpointSlices and programs iptables/IPVS (or Cilium eBPF replaces it) to DNAT Service VIP traffic to healthy pod IPs — the data-plane half of Kubernetes service discovery and load balancing."
