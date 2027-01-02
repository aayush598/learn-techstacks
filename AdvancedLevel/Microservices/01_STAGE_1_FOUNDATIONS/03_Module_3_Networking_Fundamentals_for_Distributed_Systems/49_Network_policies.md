# Network policies

> **Network policies** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Network policies define allowed communication between workloads at the platform level (e.g., Kubernetes NetworkPolicy, service mesh authz). They are identity/label-aware segmentation rules near the workload.

## Why you care (senior lens)
In Kubernetes, pods are reachable by default unless restricted. Network policies enforce least privilege between services and reduce blast radius.

## How it works, step by step
1. Select pods by labels (policy target).
2. Define ingress/egress rules.
3. Specify allowed peers (pod/namespace selectors, IP blocks) and ports.
4. Default behavior depends on presence of policies (isolation kicks in).
5. CNI enforces policy (Calico/Cilium/etc.).

## Picture the flow
```mermaid
flowchart TD
  N0650ff70fd["Policy: allow ingress to pods app=payments"]
  N52beb1f54e["from pods app=checkout on TCP 8080 only"]
  N40ad8512aa["All other ingress denied by policy selection"]
  N0650ff70fd --> N52beb1f54e
  N52beb1f54e --> N40ad8512aa
```

## A concrete example
After enabling default-deny in namespace, only checkout could call payments. A forgotten metrics scraper was blocked; they added explicit egress/ingress rule for Prometheus. Policy prevented lateral movement but required careful rollout.

## Design decisions and trade-offs
- Start with allow rules, then default deny per namespace gradually.
- Use labels consistently.
- Test in staging; monitor denied flows.
- Version policies in Git.

## Common mistakes (and how to avoid them)
- Assuming K8s denies by default (it allows until policies apply).
- Missing DNS egress rule (pods can't resolve names).
- Label mismatch making policy ineffective.
- No policy enforcement CNI installed.

## Production checklist
- Define SLOs/alerts for network policies signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- Denied/allowed flows by policy.
- Policy count/coverage by namespace.
- DNS failures after policy rollout.
- Unexpected dropped connections.

## Senior-level interview answer
"Network policies are workload-level allow rules. I use them for zero-trust microsegmentation in K8s, starting with explicit allows and moving to default deny. Senior engineers roll out gradually with flow logs to avoid breaking hidden dependencies."

## Quick self-check
- Can I draw the network policies path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
