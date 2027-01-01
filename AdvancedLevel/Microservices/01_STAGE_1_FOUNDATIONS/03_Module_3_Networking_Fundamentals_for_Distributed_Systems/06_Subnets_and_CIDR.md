# Subnets and CIDR

> **Subnets and CIDR** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
A subnet divides a network into smaller address blocks; CIDR is the notation (`10.0.1.0/24`) that says how many bits are fixed for the network and how many are free for hosts. `/24` means 256 addresses, `/28` means 16.

## Why you care
Subnets map directly to security and availability boundaries in the cloud: public subnets hold load balancers, private subnets hold apps, and isolated subnets hold databases. Getting CIDR sizes wrong leads to IP exhaustion or wasted space.

## How it works, step by step
1. An IP has a **network prefix** (fixed bits) and a **host part** (free bits).
2. `/N` fixes the first N bits; usable hosts = `2^(32-N) - 2` for IPv4 (minus network and broadcast).
3. Subnets partition a VPC CIDR into non-overlapping blocks.
4. A route table ties each subnet to a gateway (internet, NAT, or peering).
5. Security groups/NACLs attach at the subnet or instance boundary.

## Picture the flow
```text
VPC 10.0.0.0/16
  -> public  10.0.1.0/24   (ALB, NAT)
  -> private 10.0.2.0/24   (app)
  -> isolated 10.0.3.0/24  (DB, no internet route)
```

## A concrete example
Splitting `10.0.0.0/16` into `/24` blocks gives 256 subnets of 254 usable IPs each. A `/28` (14 hosts) fits a small bastion or a single replica set cleanly.

## Common mistakes
- Overlapping CIDRs between VPCs (breaks peering and transit gateways).
- Sizing subnets too small so autoscaling runs out of IPs.
- Forgetting reserved IPs in cloud subnets (AWS reserves 5 per subnet).

## What to watch (metrics)
- Free IP count per subnet.
- Subnet utilization growth vs autoscaling headroom.

## 30-second interview answer
"CIDR writes an IP plus prefix length, e.g. `10.0.1.0/24`, defining the network vs host bits. Subnets carve a VPC into non-overlapping blocks with their own routes and security boundaries, so I keep public, app, and data tiers separated and plan IP headroom."
