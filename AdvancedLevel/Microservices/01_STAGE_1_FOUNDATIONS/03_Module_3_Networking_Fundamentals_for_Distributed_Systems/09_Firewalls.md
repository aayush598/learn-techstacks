# Firewalls

> **Firewalls** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
A firewall filters network traffic based on rules (IP, port, protocol, state, sometimes L7 attributes). It allows intended traffic and blocks the rest, reducing attack surface and limiting blast radius.

## Why you care (senior lens)
In microservices, firewalls exist as security groups, NACLs, host firewalls, WAFs, and service-mesh policies. Misconfigured rules cause outages; overly open rules cause breaches. Senior engineers treat firewall rules as versioned, tested code with least privilege.

## How it works, step by step
1. Define trust zones (public, app, data, admin).
2. Write rules: source, destination, port/protocol, action (allow/deny), direction.
3. Stateful firewalls track connections: allow return traffic automatically for allowed outbound/inbound flows.
4. Stateless filters evaluate each packet independently (need both directions).
5. Evaluate rule order/priority; default deny is safest.
6. Log denied/allowed events and review regularly.

## Picture the flow
```text
Client -> [FW: allow 443 from internet to ALB] -> ALB
ALB -> [SG: allow 8080 from ALB SG to app SG] -> App
App -> [SG: allow 5432 from app SG to db SG] -> DB
Any other path: denied and logged
```

## A concrete example
A payments service could reach Redis but not Postgres after a deploy. Security group allowed 6379 from app SG but DB SG was missing 5432 rule for the new app subnet/SG. Connection timed out (dropped). Fix: add least-privilege rule, add CI check for required ports, and alert on denied flows.

## Design decisions and trade-offs
- Prefer least privilege and default deny.
- Use identity-based sources (SGs) over wide CIDRs where possible.
- Stateful for simplicity; stateless for edge scale with explicit return rules.
- Version-control rules (IaC) and require review.

## Common mistakes (and how to avoid them)
- Opening 0.0.0.0/0 to sensitive ports.
- Forgetting egress rules in stateless NACLs/locked-down envs.
- No logging, making drops look like random timeouts.
- Rule sprawl with no ownership/expiry.
- Using firewall as only security control (still need authn/authz).

## Production checklist
- Define SLOs/alerts for firewalls signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- Denied packet/connection counts by rule.
- Connection timeout rate between tiers.
- Rule change events and drift.
- Unexpected open-port findings from scans.

## Senior-level interview answer
"A firewall enforces network allow/deny rules by tuple and state. I design default-deny, least-privilege paths per tier, use SG-to-SG rules, and manage rules as code. For incidents, I correlate connection timeouts with deny logs and recent rule changes. Senior engineers balance security and operability: tight rules, clear ownership, automated validation."

## Quick self-check
- Can I draw the firewalls path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
