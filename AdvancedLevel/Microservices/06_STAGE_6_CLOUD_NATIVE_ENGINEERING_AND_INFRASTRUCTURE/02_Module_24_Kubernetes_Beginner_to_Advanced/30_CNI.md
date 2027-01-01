# CNI

> **Cluster networking** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
CNI (Container Network Interface) is the plugin standard Kubernetes uses to assign pod IP addresses and wire pod connectivity when a pod is created or removed.

## Why you care
The CNI plugin determines pod IP allocation, cross-node routing, NetworkPolicy enforcement, and whether kube-proxy is even needed — a foundational choice for scale, security, and performance.

## What a CNI plugin does
1. **IPAM:** allocate a unique IP per pod from the Pod CIDR (host-local, DHCP, cloud VPC IPAM).
2. **Connectivity:** create veth pairs/routes/overlay tunnels so pods reach each other across nodes.
3. **Policy:** enforce NetworkPolicies (L3/L4, sometimes L7) — or delegate to a policy controller.
4. **Kube-proxy replacement (some):** Cilium eBPF can handle Service load balancing too.

## Common plugins
- **Calico:** BGP routed or overlay; strong NetworkPolicy; widely used.
- **Cilium:** eBPF datapath, high performance, L3–L7 policy, Hubble observability, kube-proxy replacement.
- **Flannel:** simple overlay (VXLAN/host-gw), no native policy (pair with Calico).
- **Cloud CNIs:** AWS VPC CNI, GCP Datapath V2, Azure CNI — pod IPs from VPC (native routing, IP exhaustion risk).

## Picture the flow
```text
kubelet --CNI ADD (pod sandbox)--> CNI plugin --IPAM + veth/route/eBPF--> pod gets IP & connectivity
   NetworkPolicy rules programmed in iptables/IPVS/eBPF by policy controller
```

## A concrete example
Cilium with eBPF and kube-proxy replacement assigns pod IPs, enforces default-deny NetworkPolicies at the socket level, and load-balances Service VIPs in eBPF for lower latency at high scale.

## Common mistakes
- Choosing a CNI that doesn't support required NetworkPolicies (e.g. plain Flannel).
- Pod CIDR/IPAM too small for pod density or overlapping with VPC CIDR (AWS VPC CNI IP exhaustion).
- Changing CNI on a live cluster (usually requires rebuild/migration).

## What to watch (metrics)
- IP allocation failures/exhaustion, pod-start CNI errors, cross-node latency, policy enforcement drops, eBPF/conntrack table usage.

## 30-second interview answer
"CNI is the plugin interface kubelet calls to assign pod IPs and wire connectivity; plugin choice (Calico, Cilium, cloud VPC CNI) sets routing, NetworkPolicy support, and performance. I plan IPAM capacity/CIDRs and require a CNI with proper policy enforcement."
