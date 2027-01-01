# Network policies

> **Network policies** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Network policies are declarative rules that specify which workloads are allowed to communicate with which others and on which ports. In Kubernetes they are namespace-scoped firewalls applied to Pods; in the cloud they map to security groups/NACLs.

## Why you care
By default, many clusters allow all pod-to-pod traffic — one compromised pod can scan everything. Network policies enforce least privilege and micro-segmentation so only approved flows exist.

## How it works, step by step
1. Start with a default-deny ingress (and egress) policy for a namespace.
2. Select pods with labels (`podSelector`, `namespaceSelector`).
3. Define allow rules: from/to peers, ports, and protocols.
4. The CNI plugin (Calico, Cilium, etc.) programs the rules into the kernel (iptables/eBPF).
5. Non-matching traffic is dropped; policy evaluation is additive across policies.

## Picture the flow
```text
Pod A -> Pod B : packet -> CNI policy check (ingress on B + egress on A)
   -> match allow rule: deliver | no match: drop
```

## A concrete example
A `default-deny` policy in the `payments` namespace plus an allow rule permitting only `checkout` pods on port `8443` and egress to the payments DB on `5432`.

## Common mistakes
- Assuming policies are enforced when the CNI does not support them (some basic CNIs ignore them).
- Forgetting DNS egress (UDP/TCP 53) in egress policies, breaking name resolution.
- Writing only ingress rules while leaving egress wide open.

## What to watch (metrics)
- Denied packet counts/logs, policy coverage (% namespaces with default-deny), unexpected-connection alerts.

## 30-second interview answer
"Network policies are label-based allow-lists enforced by the CNI that segment workload traffic. I start with default-deny per namespace, add explicit ingress/egress rules including DNS, and verify the CNI actually enforces them."
