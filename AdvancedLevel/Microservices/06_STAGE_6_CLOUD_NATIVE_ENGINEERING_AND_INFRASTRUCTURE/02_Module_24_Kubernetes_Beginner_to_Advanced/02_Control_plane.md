# Control plane

> **Control plane** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
The control plane is the cluster's brain — a set of components (API server, etcd, scheduler, controller manager, cloud controller) that store cluster state and continuously reconcile workloads to the desired state.

## Why you care
Control-plane availability and health determine whether you can deploy, scale, and self-heal. Understanding its components lets you operate and troubleshoot the cluster reliably.

## Components
1. **kube-apiserver:** front door for all API reads/writes; validates, authenticates, persists to etcd.
2. **etcd:** strongly consistent key-value store of all cluster state (the single source of truth).
3. **kube-scheduler:** assigns unscheduled Pods to nodes using filters/scoring.
4. **kube-controller-manager:** runs reconciliation loops (Deployment, ReplicaSet, Node, Endpoint, etc.).
5. **cloud-controller-manager:** integrates cloud APIs (LB, nodes, routes, volumes).
6. **CoreDNS / metrics-server:** cluster DNS and resource metrics (add-ons).

## Picture the flow
```text
Client -> API Server (authN/Z, validate) -> etcd
   Controllers & Scheduler <--watch--> API Server --act--> Nodes
```

## A concrete example
Managed services (EKS/GKE/AKS) run the control plane across 3 AZs with automated etcd backups; self-managed clusters use stacked or external etcd with kubeadm and HA API servers behind a load balancer.

## Common mistakes
- Running a single API server / single etcd node (SPOF).
- Putting control plane on the pod data path (running apps on control-plane nodes, exhausting resources).
- No etcd backups or disaster-recovery plan.

## What to watch (metrics)
- API server request latency/5xx, etcd leader changes & db size/FSync latency, scheduler pending-pod time, controller queue depth.

## 30-second interview answer
"The control plane is kube-apiserver (front door), etcd (consistent state store), scheduler (pod placement), and controller manager (reconciliation loops), plus cloud controller. Everything watches the API server and reconciles desired state; I run it HA across AZs with etcd backups."
