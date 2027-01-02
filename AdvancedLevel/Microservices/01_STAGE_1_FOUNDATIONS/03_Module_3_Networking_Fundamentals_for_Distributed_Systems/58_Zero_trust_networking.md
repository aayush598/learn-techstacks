# Zero trust networking

> **Zero trust networking** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Zero trust networking means no implicit trust based on network location. Every request is authenticated, authorized, encrypted, and logged, whether it comes from inside or outside the network.

## Why you care (senior lens)
For modern microservices, flat internal networks are risky. Zero trust reduces lateral movement and enforces least privilege with workload identity and policy.

## How it works, step by step
1. Establish strong identities for users/workloads/devices.
2. Require authentication for every connection (mTLS/JWT/OIDC).
3. Authorize by policy (least privilege, contextual).
4. Encrypt all traffic and protect secrets/keys.
5. Continuously monitor and evaluate trust signals.

## Picture the flow
```mermaid
flowchart TD
  N378da8f1b7["Request from service A to B:"]
  Nd02b8785a4["identity = spiffe://prod/orders"]
  N48a3364226["mTLS verified"]
  N0fb4bf7433["policy allows POST /v1/charge"]
  N36acda8e6d["request allowed + logged"]
  N218b1763b5["Unknown identity or disallowed action"]
  N865726b288["denied"]
  N378da8f1b7 --> Nd02b8785a4
  Nd02b8785a4 --> N48a3364226
  N48a3364226 --> N0fb4bf7433
  N0fb4bf7433 --> N36acda8e6d
  N36acda8e6d --> N218b1763b5
  N218b1763b5 --> N865726b288
```

## A concrete example
After a foothold in a non-critical pod, attacker tried calling internal admin API. Zero trust policies denied call because pod identity lacked permission; mTLS prevented spoofing. Security team got alert with source identity and target action.

## Design decisions and trade-offs
- Use workload identity (SPIFFE) and mTLS.
- Policy-as-code for authz rules.
- Encrypt east-west traffic.
- Comprehensive audit logs and anomaly detection.

## Common mistakes (and how to avoid them)
- VPN == trusted fallacy.
- Static shared secrets everywhere.
- No east-west authz.
- Overly broad allow policies.

## Production checklist
- Define SLOs/alerts for zero trust networking signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- Authn/authz deny rates.
- Certificate issuance/rotation failures.
- Unauthorized access attempts by identity.
- Policy coverage across services.

## Senior-level interview answer
"Zero trust removes network-location trust. I require identity, mTLS, least-privilege authz, and audit for every service call. Senior engineers measure blast-radius reduction: a compromised workload should have minimal reachable actions."

## Quick self-check
- Can I draw the zero trust networking path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
