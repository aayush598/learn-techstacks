# Network policies

> **Cluster networking** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
NetworkPolicies are the Kubernetes equivalent of firewall rules: they use label selectors to allow/deny traffic at L3/L4 (IP/protocol/port) between pods, namespaces, and external IPs.

## Why you care
Without NetworkPolicies, every pod can talk to every other pod (default-allow). Policies let you enforce least-privilege communication patterns, segment workloads, and protect against lateral movement.

## How they work
1. **Policy resource:** spec with `podSelector` (who) and `ingress/egress` rules with `from`/`to` (what).
2. **Rule components:** `ports` (ports/protocols), `ipBlock` (CIDR exclusions), `namespaceSelector`.
3. **Order of evaluation:** first matching rule wins; if no rule matches, traffic is denied (default deny).
4. **Applied per namespace:** only policies in a namespace's Namespace scope affect pods in that namespace; ClusterPolicy (via reference) can affect cross-namespace.
5. **Kube-proxy/CNI plugin:** actually programs iptables/eBPF/pF based on the policy.

## Picture the flow
```text
Pod A (labels: app=web, tier=frontend) -> NetworkPolicy allow from app=db tier=backend
   traffic allowed; else default deny
```

## A concrete example
A `NetworkPolicy` in `prod` namespace allowing ingress from `tier=frontend` pods on port 443/tcp only; all other traffic from any other source is dropped.

## Common mistakes
- Forgetting a `podSelector` on a rule (applies to all pods in namespace, which is usually not intended).
- Writing policies that lock down everything except the explicit allow, then wondering why DNS/pods can't reach each other.
- Assuming NetworkPolicies are transitive across namespaces without ClusterPolicy or reference grants.

## What to watch (metrics)
- Policy admission rate, default-deny triggers, cross-namespace traffic blocked/allowed, policy compilation latency.

## 30-second interview answer
"A NetworkPolicy uses label selectors to allow/deny L3/L4 traffic between pods/namespaces, with a default-deny fallthrough; I always include a `podSelector` on every rule, keep a baseline allow for DNS and health checks, and test with `allow all` then prune."
