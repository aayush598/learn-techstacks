# Multi tenancy

> **Cluster management** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
Multi‑tenancy allows multiple independent users or teams (tenants) to share the same Kubernetes cluster while keeping their workloads, data, and access control isolated from each other.

## Why you care
Running separate clusters per tenant is expensive; multi‑tenancy maximizes resource utilization while providing security and policy isolation — each tenant should only see and manage their own objects.

## Tenant isolation dimensions
1. **Namespace isolation:** each tenant gets its own namespace(s); RBAC scoped to that namespace.
2. **Resource quotas & LimitRanges:** per‑tenant caps on CPU, memory, pods, services to prevent one tenant from starving others.
3. **Network policies:** per‑tenant NetworkPolicies that allow only intra‑tenant traffic or whitelisted others.
4. **Security context constraints (SCC) / pod security standards:** restrict what containers can do (runAsUser, supplementalGroups, capabilities).
5. **Terminology:** "hard" vs "soft" multi‑tenancy — soft shares the same control plane; hard uses separate clusters or full isolation (federation, vcluster).

## Picture the flow
```text
Cluster -> Tenant A namespace [RBAC, Quota, NP, SCC] | Tenant B namespace [RBAC, Quota, NP, SCC]
   (each tenant only sees/manages its own objects via RBAC)
```

## A concrete example
A platform team sets up namespaces `team‑alpha` and `team‑beta` with separate ResourceQuotas (20 CPU/40 GiB each), default‑deny NetworkPolicies, and restricted PodSecurityPolicies; each team can create Deployments and Services without seeing the other's resources.

## Common mistakes
- Assuming namespace isolation is sufficient for security (shared kernel/network; need NP/SCC for stronger isolation).
- No quotas → one tenant can exhaust node capacity.
- Overly permissive SCC that lets any pod run privileged.

## What to watch (metrics)
- Quota utilization per namespace, NetworkPolicy hit/miss counts, SCC audit events, tenant‑level API server errors, cross‑tenant resource leaks.

## 30-second interview answer
"Multi‑tenancy uses namespaces + RBAC + quotas + NetworkPolicies + PodSecurityPolicies to isolate tenants sharing a cluster; I combine soft multi‑tenancy (namespaces + policies) with hard isolation (separate clusters or vCluster) for strict boundaries, and watch quota/utilization metrics to prevent noisy‑neighbor issues."
