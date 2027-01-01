# VPC and VNet

> **VPC and VNet** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
A VPC (AWS) or VNet (Azure) is your own isolated virtual network in the cloud — a private IP space you control, subdivided into subnets with route tables, gateways, and firewall rules. GCP calls the same concept a VPC network.

## Why you care
The VPC/VNet is the fundamental network boundary for cloud security and architecture. It decides which resources can talk, how they reach the internet, and how they connect to on-prem or other clouds.

## How it works, step by step
1. Create a VPC/VNet with a private CIDR block (e.g. `10.0.0.0/16`).
2. Carve subnets per AZ/zone and tier (public, private, isolated).
3. Attach route tables: local, internet gateway, NAT, peering, or virtual gateway.
4. Apply security groups / NSGs and NACLs to control allowed flows.
5. Connect to other VPCs or on-prem via peering, transit gateway, VPN, or Direct Connect/ExpressRoute.

## Picture the flow
```text
VPC 10.0.0.0/16
  public subnet -> Internet Gateway
  private subnet -> NAT Gateway (outbound only)
  isolated subnet -> no internet route (databases)
  + DNS, peering/transit to other VPCs and on-prem
```

## A concrete example
An AWS VPC spans three Availability Zones, each with a public subnet (ALB + NAT) and a private subnet (app), plus an isolated subnet for RDS with no route to the internet.

## Common mistakes
- Using one giant flat subnet with no tier isolation.
- Overlapping CIDRs across environments that later need peering.
- Assuming VPCs span regions — a VPC is regional; subnets are zonal.

## What to watch (metrics)
- Subnet IP utilization, route table changes, peering bandwidth, security-rule audit violations.

## 30-second interview answer
"A VPC (AWS) or VNet (Azure) is an isolated regional virtual network with subnets, route tables, and security rules. I segment it into public/private/isolated tiers, avoid CIDR overlaps, and connect to other networks with peering or transit gateways."
