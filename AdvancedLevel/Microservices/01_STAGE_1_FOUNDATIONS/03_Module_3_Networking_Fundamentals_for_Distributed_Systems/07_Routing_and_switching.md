# Routing and switching

> **Routing and switching** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Switching moves frames within a local network (Layer 2) using MAC tables. Routing moves packets between networks (Layer 3) using routing tables and longest-prefix match. Together they deliver traffic from source host to destination across many hops.

## Why you care (senior lens)
Most 'networking' bugs are either switching/L2 (same segment) or routing/L3 (across segments). In cloud and K8s, you still debug route tables, NAT gateways, BGP/overlay routes, and service paths. Senior engineers reason hop-by-hop.

## How it works, step by step
1. Switch learns: sees src MAC on port, records in MAC table; forwards dst MAC to known port or floods if unknown.
2. VLANs logically split L2 domains on same switch fabric.
3. Router receives packet, checks dst IP, finds best route (longest prefix), decrements TTL, forwards to next hop.
4. Default route 0.0.0.0/0 catches unknown destinations (often to internet gateway).
5. Dynamic routing (BGP/OSPF) exchanges routes; static routes are manual.
6. In cloud: route tables, IGW/NATGW/TGW/VPC peering act as routing constructs.

## Picture the flow
```mermaid
flowchart TD
  N62894ee2f6["Host A (10.0.1.10/24)"]
  Ne8cd604b08["wants 10.0.2.20"]
  N38947fee9f["1. Not in /24, send to default gateway 10.0.1.1 (L2 to GW MAC)"]
  Na210687256["2. Router sees dst 10.0.2.20, matches 10.0.2.0/24"]
  N8708290818["next hop"]
  N946a48bdb3["3. Delivers on 10.0.2.0/24 via L2 to Host B MAC"]
  N74b9723955["Return path follows routes back (must be symmetric where required)"]
  N62894ee2f6 --> Ne8cd604b08
  Ne8cd604b08 --> N38947fee9f
  N38947fee9f --> Na210687256
  Na210687256 --> N8708290818
  N8708290818 --> N946a48bdb3
  N946a48bdb3 --> N74b9723955
```

## A concrete example
A service in private subnet can't reach an external API. Same-subnet traffic works (switching fine). Route table for private subnet had no 0.0.0.0/0 to NAT gateway. Adding route fixed it. Another case: asymmetric routing through stateful firewall dropped return traffic.

## Design decisions and trade-offs
- Switching = MAC, same L2; Routing = IP, between networks.
- Longest-prefix match determines route choice.
- Symmetry matters for stateful firewalls/NAT.
- Cloud 'routing' includes security groups/NACLs—check full path.

## Common mistakes (and how to avoid them)
- Confusing L2 and L3 boundaries during debugging.
- Missing return routes causing asymmetric drops.
- Over-broad routes hiding misconfigurations.
- MAC flooding/loop without STP protection in L2 domains.
- Stale BGP/route propagation during failover.

## Production checklist
- Define SLOs/alerts for routing and switching signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- Route changes/flaps, BGP session state.
- Packet drops by hop, TTL exceeded.
- Switch MAC table size/flaps, interface errors.
- Blackhole route detection and latency by path.

## Senior-level interview answer
"Switching forwards frames by MAC within an L2 domain; routing forwards packets by IP using longest-prefix match across networks. I debug by tracing hop-by-hop: source route table, next hop, firewall, return path. Senior engineers design for route symmetry, clear CIDR ownership, and fast route convergence with observable failure signals."

## Quick self-check
- Can I draw the routing and switching path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
