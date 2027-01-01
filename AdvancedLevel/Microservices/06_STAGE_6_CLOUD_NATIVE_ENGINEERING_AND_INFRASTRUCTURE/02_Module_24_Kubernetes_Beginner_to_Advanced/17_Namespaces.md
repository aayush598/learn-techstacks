# Namespaces

> **Namespaces** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
A Namespace is a virtual cluster boundary that scopes resource names and provides a unit for RBAC, resource quotas, and network policies within one physical cluster.

## Why you care
Namespaces organize teams/environments (dev/staging/prod), prevent name collisions, and let you delegate permissions and enforce quotas without separate clusters.

## What they provide
1. **Name scoping:** `orders` can exist in both `dev` and `prod`; DNS `<svc>.<namespace>.svc.cluster.local`.
2. **RBAC binding scope:** Roles are namespaced; ClusterRoles + RoleBindings grant access per namespace.
3. **Quotas & limits:** ResourceQuota and LimitRange constrain totals/defaults per namespace.
4. **NetworkPolicy scope:** policies select pods within a namespace.
5. **Default namespaces:** `default`, `kube-system`, `kube-public`, `kube-node-lease`.

## Note
Namespaces are **not** a strong security/isolation boundary — all pods share nodes and the cluster network unless you add NetworkPolicies, RBAC, admission, and (for hard isolation) separate clusters.

## Picture the flow
```text
Cluster -> Namespace dev [RBAC, Quota, NetworkPolicy, Services/Deployments]
        -> Namespace prod [stricter RBAC, higher Quota, isolated policies]
```

## A concrete example
Team A gets namespace `payments` with a Role allowing pod read/write, a ResourceQuota of 20 CPU/40 GiB, and a default-deny NetworkPolicy; Team B cannot touch `payments`.

## Common mistakes
- Treating namespaces as strong tenant isolation (shared kernel/network; use policies or separate clusters).
- Putting everything in `default` (no RBAC/quota/policy separation).
- Forgetting LimitRange → pods without requests/limits get scheduled unpredictably.

## What to watch (metrics)
- ResourceQuota utilization, namespace count/orphans, RBAC bindings per namespace, policy coverage.

## 30-second interview answer
"Namespaces scope names and serve as the unit for RBAC, ResourceQuota, LimitRange, and NetworkPolicy to organize teams/environments — but they're a soft boundary, so hard multi-tenancy needs policies or separate clusters."
