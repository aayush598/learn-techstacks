# Public vs private IP

> **Public vs private IP** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
A public IP is routable on the internet; a private IP is only valid inside your own network (home, VPC, data center). Private ranges are reused everywhere because they never reach the public internet directly.

## Why you care
Putting databases and internal services on private IPs shrinks your attack surface. Only edge load balancers, NAT gateways, and bastions need public IPs. Confusing the two causes "why can't the outside world reach my service?" and "why is my database exposed?"

## How it works, step by step
1. Private ranges (RFC 1918): `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`.
2. Routers on the public internet drop packets addressed to private ranges.
3. Private instances reach the internet through a NAT gateway with a public IP.
4. Inbound traffic hits a public load balancer, which forwards to private backends.
5. DNS often returns public IPs to clients and private IPs to internal services (split-horizon DNS).

## Picture the flow
```text
Internet -> Public LB/NAT -> Private Subnet -> App/DB (no public IP)
```

## A concrete example
Your API load balancer has public IP `54.20.1.5`; it forwards to app instances at `10.0.2.11` and `10.0.2.12`; the database at `10.0.3.9` has no route to the internet at all.

## Common mistakes
- Assigning public IPs to databases "for convenience".
- Using overlapping private ranges across VPCs that later need peering.
- Assuming a private IP is reachable from a branch office without VPN/direct connect.

## What to watch (metrics)
- Count of publicly reachable instances and open ports.
- NAT gateway bandwidth and connection limits.

## 30-second interview answer
"Public IPs are globally routable; private IPs come from RFC 1918 ranges and stay inside a VPC or LAN. Edge load balancers and NAT gateways bridge the boundary, while databases and internal services stay private to reduce exposure."
