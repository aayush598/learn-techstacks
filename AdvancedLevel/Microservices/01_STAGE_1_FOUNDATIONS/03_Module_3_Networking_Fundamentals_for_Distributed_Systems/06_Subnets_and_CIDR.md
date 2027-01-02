# Subnets and CIDR

> **Subnets and CIDR** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
CIDR (Classless Inter-Domain Routing) represents IP ranges as `prefix/length` (e.g., 10.0.1.0/24). Subnetting splits a larger network into smaller networks to control routing, security boundaries, and IP allocation.

## Why you care (senior lens)
Bad subnet design causes IP exhaustion, overlapping routes, broken peering, and blast-radius issues. In microservices/K8s, subnet sizing affects pod/node scale, load balancers, and cross-VPC connectivity. Senior engineers plan CIDR early; changing it later is painful.

## How it works, step by step
1. CIDR /24 means 24 network bits, 8 host bits => 256 addresses (usable depends on platform).
2. Subnet mask 255.255.255.0 corresponds to /24.
3. Network address: all host bits 0; broadcast (IPv4): all host bits 1.
4. To split 10.0.0.0/16: can create 256 /24s or mixed sizes (VLSM).
5. Routing uses longest-prefix match: more specific route wins.
6. Plan non-overlapping ranges across VPCs/regions/on-prem for peering.

## Picture the flow
```mermaid
flowchart TD
  Nb07e3b6752["VPC 10.0.0.0/16"]
  N9930ea8c0b["├─ public-subnet-a 10.0.1.0/24 (ALB/NAT)"]
  Ndf89ffbbaf["├─ private-app-a 10.0.2.0/24 (services)"]
  Ne3551ba1d3["├─ private-data-a 10.0.3.0/24 (DB)"]
  N3654a749dc["└─ pod-subnet 10.0.16.0/20 (EKS pods)"]
  N30932804c6["Route table: 10.0.0.0/16 local, 0.0.0.0/0"]
  N34d80a09ef["IGW/NAT"]
  Nb07e3b6752 --> N9930ea8c0b
  N9930ea8c0b --> Ndf89ffbbaf
  Ndf89ffbbaf --> Ne3551ba1d3
  Ne3551ba1d3 --> N3654a749dc
  N3654a749dc --> N30932804c6
  N30932804c6 --> N34d80a09ef
```

## A concrete example
An EKS cluster runs out of pod IPs because pod subnet was /24 (254 usable). Scaling adds nodes but pods stay Pending with IP allocation errors. Fix: use larger secondary CIDR/pod subnets (e.g., /20), plan per-AZ, and monitor free IPs. The lesson: size for peak + growth + churn.

## Design decisions and trade-offs
- Reserve space for future subnets/AZs; don't allocate the whole /16 immediately.
- Use non-overlapping ranges for peering/VPN.
- Separate public/private/data subnets for security and routing.
- Account for platform-reserved IPs per subnet.

## Common mistakes (and how to avoid them)
- Overlapping CIDRs blocking VPC peering/Transit Gateway routing.
- Under-sizing subnets for K8s pods/ENIs/autoscaling.
- No IPAM process causing random collisions.
- Using overly large flat subnets (big blast domain).
- Forgetting IPv6 subnet planning (/64 patterns).

## Production checklist
- Define SLOs/alerts for subnets and cidr signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- Free IP count per subnet.
- IP allocation failures (pods/ENIs/LBs).
- Route table conflicts/blackholes.
- Growth rate vs remaining CIDR capacity.

## Senior-level interview answer
"CIDR defines IP ranges with prefix length; subnetting partitions them for routing and isolation. I design with non-overlapping ranges, per-AZ subnets, and enough headroom for peak pods/nodes/LBs. The senior move is IPAM discipline and capacity alerts on free IPs—most subnet outages are slow-motion planning failures."

## Quick self-check
- Can I draw the subnets and cidr path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
