# Network segmentation

> **Network segmentation** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Network segmentation divides a network into smaller zones to limit access and blast radius. Only required traffic is allowed between segments.

## Why you care (senior lens)
In microservices, segmentation reduces lateral movement, contains breaches, and enforces compliance. It can be implemented with subnets, SGs, NACLs, firewalls, and service mesh policies.

## How it works, step by step
1. Identify zones by trust/sensitivity (public, app, data, admin).
2. Place workloads in appropriate segments.
3. Define allowed flows between segments (least privilege).
4. Enforce with firewall/SG/NACL/policies.
5. Monitor denied/allowed flows and audit regularly.

## Picture the flow
```mermaid
flowchart TD
  N2164fc37e3["Public zone (ALB)"]
  Na55dd868c7["App zone (services)"]
  Na1c5852aab["Data zone (DB)"]
  Nc63156d3c1["Admin zone"]
  Ncb8db1f493["bastion"]
  N7a136e37b6["App/Data (restricted)"]
  N736254cc5a["Data zone cannot initiate to internet; only app zone can reach DB port"]
  N2164fc37e3 --> Na55dd868c7
  Na55dd868c7 --> Na1c5852aab
  Na1c5852aab --> Nc63156d3c1
  Nc63156d3c1 --> Ncb8db1f493
  Ncb8db1f493 --> N7a136e37b6
  N7a136e37b6 --> N736254cc5a
```

## A concrete example
A compromised web pod attempted to scan DB ports across network. Segmentation allowed only app-tier SG to DB port 5432; scans were denied and logged. This contained lateral movement.

## Design decisions and trade-offs
- Segment by function and sensitivity.
- Default deny between segments.
- Use identity-aware segmentation where possible.
- Automate policy as code.

## Common mistakes (and how to avoid them)
- Flat network ('everything can talk to everything').
- Overly broad allow rules.
- No visibility into blocked attempts.
- Stale rules after architecture changes.

## Production checklist
- Define SLOs/alerts for network segmentation signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- Denied flow counts between segments.
- Unexpected cross-segment access attempts.
- Policy drift/compliance violations.
- Incident blast radius indicators.

## Senior-level interview answer
"Network segmentation limits who can talk to whom. I segment by trust zone, enforce default-deny least privilege, and monitor denied flows. Senior engineers combine L3/L4 segmentation with identity-based service authz for defense in depth."

## Quick self-check
- Can I draw the network segmentation path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
