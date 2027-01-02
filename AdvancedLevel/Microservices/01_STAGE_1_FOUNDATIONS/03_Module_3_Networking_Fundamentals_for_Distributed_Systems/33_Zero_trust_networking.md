# Zero trust networking

> **Zero trust networking** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Zero trust networking means never trust by network location alone; always authenticate and authorize every request based on identity, context, and policy. 'Inside the VPC' is not a safe zone.

## Why you care (senior lens)
Perimeter-only security fails in cloud/microservices where attackers can move laterally after one breach. Zero trust limits blast radius by requiring strong identity and least privilege for every hop.

## How it works, step by step
1. Identify workload/user/device with strong identity (certs, JWT, SPIFFE).
2. Authenticate every request (mTLS/OIDC).
3. Authorize based on least privilege policy (who can call what).
4. Encrypt traffic in transit everywhere.
5. Continuously evaluate posture/signals; log all access.
6. Segment micro-perimeters around services/resources.

## Picture the flow
```text
Old model: inside network = trusted
Zero trust:
service A (id=orders) --mTLS+authz--> service B (id=payments)
policy: orders can POST /charge, others denied
even same subnet, no implicit trust
```

## A concrete example
An attacker compromised a low-risk worker in the same VPC. In flat network, they scanned internal APIs. With zero trust, mTLS blocked unknown identities and authz policies denied calls to payments/admin APIs; logs showed attempted lateral movement.

## Design decisions and trade-offs
- Use workload identity (mTLS/SPIFFE) not IP allowlists alone.
- Apply least-privilege authz per service/action.
- Encrypt east-west and north-south traffic.
- Central policy with auditable changes.

## Common mistakes (and how to avoid them)
- Equating VPN/private subnet with trust.
- Long-lived shared secrets instead of workload identity.
- No policy for east-west traffic.
- Missing logs making lateral movement invisible.
- Overly broad policies 'to make it work'.

## Production checklist
- Define SLOs/alerts for zero trust networking signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- Authn/authz deny rates by source identity.
- mTLS cert rotation/validation failures.
- Policy change events and drift.
- Anomalous service-to-service access patterns.

## Senior-level interview answer
"Zero trust means authenticate and authorize every request by identity and policy, regardless of network location. I implement workload identity, mTLS, least-privilege authz, and full telemetry. Senior engineers focus on reducing lateral movement blast radius and making policy auditable."

## Quick self-check
- Can I draw the zero trust networking path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
