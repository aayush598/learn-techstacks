# NAT

> **NAT** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
NAT (Network Address Translation) rewrites IP addresses (and often ports) as traffic crosses a boundary. It lets private-addressed systems access the internet and conserves IPv4 space, but it breaks end-to-end addressing and adds state.

## Why you care (senior lens)
NAT is everywhere: home routers, cloud NAT gateways, Kubernetes egress, SNAT in load balancers. It causes hard bugs: ephemeral port exhaustion, broken inbound connections, lost client IP, and state timeouts. Senior engineers plan NAT capacity and observability.

## How it works, step by step
1. Private host 10.0.1.5 sends packet to 203.0.113.10:443.
2. NAT device replaces src IP with public IP (and src port with allocated port), stores mapping in state table.
3. Response arrives at public IP:port; NAT looks up mapping and rewrites back to 10.0.1.5:original port.
4. SNAT/Masquerade: outbound many-to-one. DNAT: inbound port/address mapped to internal host.
5. Port exhaustion happens when too many concurrent flows use same public IP.
6. Hairpin NAT, static NAT, NAT64 are special cases.

## Picture the flow
```mermaid
flowchart TD
  N8f3ee8212b["Pod 10.1.2.3:45678"]
  N96963de2b3["NATGW public 54.1.2.3:62000"]
  N5506f385bb["Internet API 203.0.113.10:443"]
  N82223d19fc["Reply 203.0.113.10:443"]
  N2d4a95ad8b["54.1.2.3:62000"]
  N64e2ebc0ac["NATGW table"]
  N9a970df94b["10.1.2.3:45678"]
  N3582947204["If 55,000 flows share one public IP, ports exhaust"]
  N2d1cae5139["new connections fail"]
  N8f3ee8212b --> N96963de2b3
  N96963de2b3 --> N5506f385bb
  N5506f385bb --> N82223d19fc
  N82223d19fc --> N2d4a95ad8b
  N2d4a95ad8b --> N64e2ebc0ac
  N64e2ebc0ac --> N9a970df94b
  N9a970df94b --> N3582947204
  N3582947204 --> N2d1cae5139
```

## A concrete example
Microservices behind one NAT gateway call a third-party API. During peak, connections start timing out. Metrics show NATGW ErrorPortAllocation. Fix: add more NAT gateways/public IPs, reduce connection churn with keep-alive/connection pools, and spread egress across subnets/AZs.

## Design decisions and trade-offs
- Use connection pooling/keep-alive to reduce port churn.
- Scale NAT by public IPs/subnets; monitor port allocation.
- Preserve client IP with X-Forwarded-For/proxy protocol when needed.
- Prefer VPC endpoints/private connectivity to avoid NAT where possible.

## Common mistakes (and how to avoid them)
- Treating NAT as infinite; ignoring port exhaustion.
- Losing source IP and breaking auth/rate-limit/audit.
- State timeout dropping long-idle connections (need keepalives).
- Assuming NAT provides security; it's not a firewall.
- DNAT hairpin/loopback surprises in self-calls.

## Production checklist
- Define SLOs/alerts for nat signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- NAT port allocation errors, active connections, bytes processed.
- Connection timeout/failure rate to external endpoints.
- Idle timeout drops, SNAT port usage %.
- Per-destination connection counts (hot endpoint risk).

## Senior-level interview answer
"NAT rewrites source/destination addresses, usually SNAT for egress. It's stateful and capacity-limited by ports and flow table. At senior level I avoid unnecessary NAT with private endpoints, pool connections, monitor port allocation, and design for client-IP preservation. NAT is an operational constraint, not a security boundary."

## Quick self-check
- Can I draw the nat path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
