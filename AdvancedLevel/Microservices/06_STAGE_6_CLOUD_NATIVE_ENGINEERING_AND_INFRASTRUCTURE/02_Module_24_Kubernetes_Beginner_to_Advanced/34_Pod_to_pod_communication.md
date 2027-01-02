# Pod to pod communication

> **Cluster networking** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
Pod-to-pod communication is the mechanism by which one pod sends network traffic to another pod, leveraging Kubernetes' flat pod network (every pod gets a routable IP) and CNI plugin connectivity.

## Why you care
Most microservice architectures depend on one pod calling another; understanding the path — from DNS resolution to kube-proxy/eBPF DNAT — helps debug latency, failures, and security policies.

## Communication paths
1. **Same node:** packets travel via veth pair on the local bridge, no kube-proxy DNAT needed.
2. **Different node, same cluster:** CNI overlay/routable underlay routes packets across nodes; kube-proxy/eBPF DNAT at destination to pod IP.
3. **Different cluster / external:** Service VIP → Ingress/Gateway → cross-cluster mechanisms (Federation, Multi-cluster, Service sync).
4. **Pod ↔ Service:** use Service DNS; kube-proxy programs DNAT to a backend pod IP.

## Picture the flow
```text
Pod A (10.244.1.5) -> Pod B (10.244.2.8)  [same cluster, different node]
   CNI routed / veth -> Node A -> Node B -> kube-proxy/eBPF DNAT -> Pod B IP
```

## A concrete example
Service `orders` ClusterIP `10.96.1.20` is called from Pod `search-v2` in another namespace; CoreDNS resolves, kube-proxy IPVS DNAT sends traffic to a ready `orders` pod (maybe on a different node).

## Common mistakes
- Assuming pod IPs are stable (they change on pod recreation).
- Forgetting that cross-node traffic traverses the cluster network (check CNI plugin limits, MTU, jumbo frames).
- Missing NetworkPolicy allow rules, causing default-deny to block legitimate pod-to-pod traffic.

## What to watch (metrics)
- Cross-node packet loss/drops, CNI overhead/latency, NetworkPolicy hit/miss counts, kube-proxy rule sync latency.

## 30-second interview answer
"Pod-to-pod communication relies on the flat pod network given by the CNI plugin; packets cross nodes via routed or overlay paths, and kube-proxy/eBPF DNAT delivers to the destination pod IP. I ensure NetworkPolicies allow the necessary paths and watch cross-node latency."
