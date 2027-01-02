# VPC peering

> **VPC peering** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
VPC peering connects two VPCs privately so instances can communicate using private IPs as if on the same network (routing-wise), without traversing public internet.

## Why you care (senior lens)
Peering is simple for a few VPCs but doesn't scale to many (mesh complexity). It requires non-overlapping CIDRs and explicit route/security updates.

## How it works, step by step
1. Create peering connection between VPC A and B.
2. Accept peering request.
3. Add routes in A to B CIDR via peering; and B to A.
4. Update SGs/NACLs to allow traffic.
5. DNS resolution options can be enabled if needed.
6. Non-transitive: A-B and B-C doesn't mean A-C.

## Picture the flow
```mermaid
flowchart TD
  Ne82c96052a["VPC A 10.0.0.0/16 &lt;"]
  N1d98cc078a["peering &lt;"]
  N28b7fd2399["VPC B 10.1.0.0/16"]
  Nddda6c6506["Route A: 10.1.0.0/16"]
  N13132321de["pcx-123"]
  N3a64a1d0e0["Route B: 10.0.0.0/16"]
  Nfe8e82aa5c["App in A calls DB in B privately"]
  Ne82c96052a --> N1d98cc078a
  N1d98cc078a --> N28b7fd2399
  N28b7fd2399 --> Nddda6c6506
  Nddda6c6506 --> N13132321de
  N13132321de --> N3a64a1d0e0
  N3a64a1d0e0 --> N13132321de
  N13132321de --> Nfe8e82aa5c
```

## A concrete example
Services VPC peered with shared-tools VPC for logging and auth. They added least-privilege SG rules and specific routes only for required subnets. As VPC count grew, they moved to Transit Gateway to avoid peering mesh.

## Design decisions and trade-offs
- Use for small number of VPC connections.
- Ensure no CIDR overlap.
- Remember non-transitive routing.
- Prefer TGW for hub-and-spoke at scale.

## Common mistakes (and how to avoid them)
- CIDR overlap.
- Assuming transitive peering.
- Missing route/SG updates causing one-way confusion.
- Peering mesh sprawl.

## Production checklist
- Define SLOs/alerts for vpc peering signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- Peering state, route table drift.
- Flow log denies across peered CIDRs.
- Latency/throughput across peering.
- Number of peering connections (complexity).

## Senior-level interview answer
"VPC peering privately connects two VPCs with non-overlapping CIDRs. I use it for simple point-to-point connectivity, with explicit routes and least-privilege SGs. Senior engineers switch to Transit Gateway when peering count becomes operationally messy."

## Quick self-check
- Can I draw the vpc peering path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
