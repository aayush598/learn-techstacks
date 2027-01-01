# Private networking

> **Private networking** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Private networking keeps service-to-service traffic inside a cloud provider's non-public address space, reachable only from within your VPCs or connected networks — not from the public internet.

## Why you care
It reduces attack surface, removes public-IP dependence, often lowers latency and cost (no NAT hairpin), and lets you enforce least-privilege access between tiers with security groups and private DNS.

## How it works, step by step
1. Place workloads in private subnets (no internet route, no public IP).
2. Use private DNS (e.g. Route 53 private zones / Cloud DNS) to resolve internal service names.
3. Connect VPCs with peering, transit gateway, or private service endpoints.
4. Reach external managed services over private link endpoints instead of public endpoints.
5. Provide outbound internet only through a controlled NAT/egress gateway.

## Picture the flow
```text
Private subnet [App] --private DNS + security groups--> [DB / internal service]
   outbound internet: App -> NAT/Egress gateway -> Internet
   AWS/GCP APIs: App -> PrivateLink/Private Service Connect (no public IP)
```

## A concrete example
An app in a private subnet reads an S3 bucket through a gateway VPC endpoint, so the traffic never leaves the cloud backbone or touches the public internet.

## Common mistakes
- Leaving private services reachable via public endpoints "just for debugging".
- Overlapping RFC 1918 CIDRs across VPCs that must be connected.
- Routing internal service calls through NAT/egress, adding cost and exposing metadata.

## What to watch (metrics)
- Public IP count, private endpoint usage, NAT data processed, peering/transit bandwidth.

## 30-second interview answer
"Private networking keeps internal traffic on non-routable addresses inside VPCs, using private DNS, peering/transit, and private service endpoints. It cuts exposure and often cost/latency, with NAT reserved for controlled outbound internet."
