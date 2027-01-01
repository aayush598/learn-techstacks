# NAT gateways

> **NAT gateways** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
A NAT gateway is a managed cloud component that lets many instances in private subnets reach the internet (or external services) through one public IP, while blocking unsolicited inbound connections.

## Why you care
It is the standard outbound path for private workloads — package downloads, third-party APIs, license checks — without giving every instance a public IP. Its connection and bandwidth limits, however, are a common scaling ceiling and cost item.

## How it works, step by step
1. Private-subnet route table sends `0.0.0.0/0` to the NAT gateway.
2. Outbound packets get source-NAT'd to the NAT's elastic/public IP and tracked in a connection table.
3. Replies are reverse-translated back to the originating private IP:port.
4. Inbound unsolicited traffic has no table entry and is dropped.
5. NAT gateways are zonal; multi-AZ designs place one per AZ to avoid cross-AZ hops and single-AZ failure.

## Picture the flow
```text
Private App (10.0.2.11) -> NAT Gateway (54.x.x.x, conn tracking) -> Internet API
   <- reply translated back to 10.0.2.11
```

## A concrete example
A high-fan-out webhook service opens 60k concurrent outbound connections and hits NAT gateway port/connection limits, causing intermittent outbound failures until traffic is sharded across NATs or moved to private endpoints.

## Common mistakes
- A single NAT gateway for a multi-AZ production VPC (AZ failure + cross-AZ data charges).
- Ignoring NAT connection/bandwidth limits and data-processing cost.
- Sending traffic to cloud services that have private endpoints through NAT, adding cost and exposure.

## What to watch (metrics)
- Active connections, packets/bytes per second, port allocation errors, dropped packets, NAT cost.

## 30-second interview answer
"A NAT gateway gives private subnets controlled outbound internet via one public IP with connection tracking, blocking inbound traffic. I deploy one per AZ, watch connection/bandwidth limits and cost, and prefer private endpoints for in-cloud services."
