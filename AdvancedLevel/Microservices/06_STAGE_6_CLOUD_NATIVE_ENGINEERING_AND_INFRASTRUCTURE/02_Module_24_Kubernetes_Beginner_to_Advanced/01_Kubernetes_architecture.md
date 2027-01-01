# Kubernetes architecture

> **Kubernetes architecture** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
Kubernetes is a declarative orchestration platform: you state the desired state (e.g. "run 3 replicas of app v2"), and the control plane continuously reconciles the cluster to match it across worker nodes.

## Why you care
It automates scheduling, scaling, self-healing, rollouts, and service discovery for containers — letting teams ship and scale services without manually managing servers or processes.

## The two halves
1. **Control plane:** API server, etcd, scheduler, controller manager, cloud controller — the brain that stores state and makes decisions.
2. **Worker nodes:** kubelet, container runtime (containerd/CRI-O), kube-proxy — the muscles that run pods and wire networking.

## Picture the flow
```text
kubectl/apply -> API Server -> etcd (desired state)
   Controllers observe & reconcile -> Scheduler assigns Pod -> kubelet runs via CRI
   kube-proxy/CNI wire networking -> probes report status back to API Server
```

## A concrete example
You apply a Deployment with `replicas: 3`; the controller ensures 3 Pods exist, the scheduler places them on nodes, kubelets start them, and if one node dies a replacement Pod is scheduled elsewhere automatically.

## Common mistakes
- Configuring workloads imperatively (`kubectl run`/`edit`) instead of declarative Git-managed manifests (drift).
- Treating the control plane as on the data path (pods keep running if the control plane is briefly down; only new scheduling/reconciliation pauses).
- Ignoring etcd backups and control-plane HA (cluster-wide SPOF).

## What to watch (metrics)
- API server availability/latency, etcd health, pending pods, controller reconciliation lag, node readiness.

## 30-second interview answer
"Kubernetes has a control plane (API server, etcd, scheduler, controllers) that stores desired state and reconciles it, and worker nodes (kubelet, CRI runtime, kube-proxy/CNI) that run pods. You declare desired state; controllers continuously drive actual state to match with self-healing and rollouts."
