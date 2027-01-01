# Worker nodes

> **Worker nodes** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
Worker nodes are the machines that actually run your Pods — each runs kubelet (talks to the control plane), a container runtime (containerd/CRI-O), and kube-proxy/CNI for networking.

## Why you care
Node capacity, health, and configuration determine where pods land, how they communicate, and whether workloads survive node failures.

## Node components
1. **kubelet:** agent that receives PodSpecs, starts containers via CRI, runs probes, and reports status/resources.
2. **Container runtime:** containerd or CRI-O pulling images and running containers.
3. **kube-proxy:** maintains iptables/IPVS/eBPF rules for Service VIP → pod endpoints.
4. **CNI plugin:** sets up pod networking/interfaces/IPs (Calico, Cilium, flannel).
5. **OS + kernel:** namespaces, cgroups, storage, firewall.

## Node status and lifecycle
- Conditions: `Ready`, `MemoryPressure`, `DiskPressure`, `PIDPressure`, `NetworkUnavailable`.
- Taints (e.g. `node.kubernetes.io/not-ready`) and cordon/drain control scheduling.
- Unschedulable pods get `Pending` when no node fits requests/taints/affinity.

## Picture the flow
```text
Control plane --PodSpec--> kubelet --CRI--> containerd --OCI--> container
   CNI assigns pod IP; kube-proxy programs Service rules; kubelet reports status back
```

## A concrete example
`kubectl get nodes` shows Ready; a node hits DiskPressure, kubelet evicts pods, the control plane adds a taint, and Deployments reschedule replacements on healthy nodes.

## Common mistakes
- Installing a shell-form PID 1 in containers (kubelet can't manage graceful shutdown).
- Ignoring node capacity/headroom → pods Pending during spikes or node loss.
- Running pods directly on nodes (static pods) bypassing controllers/self-healing.

## What to watch (metrics)
- Node Ready condition, allocatable vs allocated CPU/memory, disk/PID pressure, kubelet errors, pod evictions.

## 30-second interview answer
"Worker nodes run kubelet (PodSpec execution + probes), a CRI runtime (containerd/CRI-O), kube-proxy (Service rules), and a CNI plugin (pod networking). Node conditions and capacity drive scheduling and eviction; I keep headroom and watch pressure signals."
