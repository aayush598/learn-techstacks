# Network security groups

> **Network security groups** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Network security groups (NSGs/SGs) are stateful virtual firewalls attached to instances/interfaces/subnets (cloud-specific). They control inbound/outbound traffic by rules.

## Why you care (senior lens)
SGs are primary microsegmentation controls in cloud. They are simple but can become messy without naming, ownership, and IaC.

## How it works, step by step
1. Define SG for a tier (alb-sg, app-sg, db-sg).
2. Add inbound rules: allow from specific SG/CIDR on required port.
3. Stateful return traffic is automatic.
4. Attach SG to ENI/instance/resource.
5. Audit and remove unused rules.

## Picture the flow
```mermaid
flowchart TD
  N893eafe39e["alb-sg: inbound 443 from internet"]
  N82d1d8b3b8["app-sg: inbound 8080 from alb-sg"]
  Ne0ab00b43f["db-sg: inbound 5432 from app-sg"]
  N6156ab46a0["No direct internet"]
  N5524a64ce6["db-sg"]
  N893eafe39e --> N82d1d8b3b8
  N82d1d8b3b8 --> Ne0ab00b43f
  Ne0ab00b43f --> N6156ab46a0
  N6156ab46a0 --> N5524a64ce6
```

## A concrete example
A migration created new app-sg but DB still allowed old app-sg only. New instances couldn't connect. Fix was IaC rule referencing correct SG and deployment test. SG-to-SG references avoided brittle IP lists.

## Design decisions and trade-offs
- Use SG-to-SG references for dynamic instances.
- Least privilege and descriptive names/tags.
- Manage via IaC; avoid console drift.
- Separate SGs by role, not one giant SG.

## Common mistakes (and how to avoid them)
- Wide CIDR rules when SG reference possible.
- One shared SG for many roles.
- Orphaned SGs/rules.
- No egress restrictions where needed.

## Production checklist
- Define SLOs/alerts for network security groups signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- SG rule count/unused rules.
- Denied flow logs related to SGs.
- Config drift and change events.
- Open sensitive ports audit.

## Senior-level interview answer
"Security groups are stateful cloud firewalls for workloads. I model them by tier, reference SG identities, and manage as code. Senior engineers keep SG topology understandable and audited to prevent both outages and exposure."

## Quick self-check
- Can I draw the network security groups path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
