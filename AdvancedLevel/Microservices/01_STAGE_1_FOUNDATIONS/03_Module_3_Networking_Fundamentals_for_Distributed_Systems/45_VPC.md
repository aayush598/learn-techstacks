# VPC

> **VPC** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
A VPC (Virtual Private Cloud) is an isolated virtual network in a cloud where you control IP ranges, subnets, route tables, gateways, and security controls.

## Why you care (senior lens)
VPC design is foundational for microservices security, connectivity, and scaling. Bad CIDR/routing choices are hard to fix later and can block peering, hybrid connectivity, and growth.

## How it works, step by step
1. Create VPC with CIDR (e.g., 10.0.0.0/16).
2. Split into subnets (public/private) across AZs.
3. Attach IGW for public internet, NAT for private egress.
4. Configure route tables per subnet.
5. Apply security groups/NACLs.
6. Connect to other networks via peering/TGW/VPN/Direct Connect.

## Picture the flow
```mermaid
flowchart TD
  Nb07e3b6752["VPC 10.0.0.0/16"]
  N773da8fe9a["public subnet"]
  N22726eba94["IGW (ALB)"]
  Nad890b52b1["private subnet"]
  Nbaf92d3d87["NATGW (app egress)"]
  N3d50d8980c["isolated subnet"]
  N6306df1e2a["no internet (DB)"]
  N725b704835["route tables control paths; SGs control ports"]
  Nb07e3b6752 --> N773da8fe9a
  N773da8fe9a --> N22726eba94
  N22726eba94 --> Nad890b52b1
  Nad890b52b1 --> Nbaf92d3d87
  Nbaf92d3d87 --> N3d50d8980c
  N3d50d8980c --> N6306df1e2a
  N6306df1e2a --> N725b704835
```

## A concrete example
A payments platform used separate VPC subnets for ALB, app, and DB. DB had no internet route. App reached S3 via VPC endpoint, avoiding NAT. Non-overlapping CIDR allowed future peering with analytics VPC.

## Design decisions and trade-offs
- Plan CIDR for growth and no overlap.
- Multi-AZ subnets for HA.
- Least-privilege routing and security controls.
- Use VPC endpoints for private access to cloud services.

## Common mistakes (and how to avoid them)
- Overlapping CIDRs blocking peering.
- Single-AZ design.
- Public DB subnets.
- No egress control from private subnets.

## Production checklist
- Define SLOs/alerts for vpc signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- Free IPs per subnet, NAT errors.
- Flow logs rejects/accepts patterns.
- Route table changes, blackhole routes.
- VPC endpoint usage/errors.

## Senior-level interview answer
"A VPC is your isolated cloud network. I design non-overlapping CIDRs, multi-AZ public/private subnets, strict routes/SGs, and private endpoints. Senior engineers plan VPCs as long-lived foundations because renumbering is expensive."

## Quick self-check
- Can I draw the vpc path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
