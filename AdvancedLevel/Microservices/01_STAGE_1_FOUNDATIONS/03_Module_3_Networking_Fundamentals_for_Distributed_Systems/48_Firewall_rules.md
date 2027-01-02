# Firewall rules

> **Firewall rules** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Firewall rules are ordered/priority-based policies that permit or deny traffic by attributes like source, destination, port, protocol, and direction. They are the concrete implementation of network policy.

## Why you care (senior lens)
Rules are easy to create but hard to maintain. Stale or broad rules create outages or vulnerabilities. Senior engineers manage rules as code, reviewed, tested, and audited.

## How it works, step by step
1. Define source (IP/CIDR/SG/identity).
2. Define destination and port/protocol.
3. Set action allow/deny and direction.
4. Order/priority matters in some systems.
5. Apply default deny at end/implicit.
6. Log matches and review unused rules.

## Picture the flow
```mermaid
flowchart TD
  N836058debf["Rule 1 allow TCP 443 from 0.0.0.0/0 to ALB"]
  N9e12adbb67["Rule 2 allow TCP 8080 from sg-alb to sg-app"]
  N0c5c9ccab7["Rule 3 allow TCP 5432 from sg-app to sg-db"]
  N61e0603e75["Default deny all else"]
  N836058debf --> N9e12adbb67
  N9e12adbb67 --> N0c5c9ccab7
  N0c5c9ccab7 --> N61e0603e75
```

## A concrete example
An incident occurred when a broad temporary rule `0.0.0.0/0 -> 22` was forgotten. Audit found it via rule review. They moved to IaC-managed rules, expiry tags for temporary rules, and weekly unused-rule reports.

## Design decisions and trade-offs
- Least privilege, specific ports/sources.
- Name/tag rules with owner and purpose.
- Use IaC and PR review.
- Expire temporary rules.

## Common mistakes (and how to avoid them)
- Any-any rules.
- No ownership/description.
- Manual console changes causing drift.
- Shadowed rules never evaluated.
- No logging.

## Production checklist
- Define SLOs/alerts for firewall rules signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- Rule hit counts (used/unused).
- Denied flows by rule.
- Change history and drift.
- Open sensitive ports detected by scans.

## Senior-level interview answer
"Firewall rules encode network access policy. I keep them least-privilege, owned, versioned in IaC, and observable. Senior engineers regularly prune unused rules and treat emergency rules as time-bound with automatic expiry."

## Quick self-check
- Can I draw the firewall rules path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
