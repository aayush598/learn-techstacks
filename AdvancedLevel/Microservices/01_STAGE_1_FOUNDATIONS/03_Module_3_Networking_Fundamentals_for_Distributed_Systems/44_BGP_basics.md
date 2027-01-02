# BGP basics

> **BGP basics** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
BGP (Border Gateway Protocol) is the routing protocol that exchanges reachability information between autonomous systems (AS) on the internet and also inside large networks (iBGP/eBGP).

## Why you care (senior lens)
BGP controls how traffic enters/leaves networks, powers anycast, multi-homing, and cloud routing. Misconfigurations can cause route leaks or outages at massive scale.

## How it works, step by step
1. Routers establish BGP session (TCP 179) with peers.
2. They advertise prefixes (CIDRs) they can reach.
3. Peers apply policies (filters, local preference, AS path).
4. Best path selected based on BGP attributes.
5. Route withdrawal/update propagates changes.
6. Convergence and policy determine traffic flow.

## Picture the flow
```mermaid
flowchart TD
  Ndf984fd786["AS64500 advertises 203.0.113.0/24 to ISP A and ISP B"]
  N36ec2364ac["Internet chooses path by BGP policy/AS path"]
  N45f86c1c3e["If ISP A link fails, withdrawal shifts traffic to ISP B"]
  Ndf984fd786 --> N36ec2364ac
  N36ec2364ac --> N45f86c1c3e
```

## A concrete example
A company multi-homed with two ISPs using BGP. One ISP path degraded; they adjusted local preference/MED and health checks to prefer better path. Anycast DNS used BGP announcements per PoP for global routing.

## Design decisions and trade-offs
- Filter prefixes strictly; prevent route leaks.
- Use redundant peers/sessions.
- Automate config validation and rollback.
- Understand BGP convergence is not instant.

## Common mistakes (and how to avoid them)
- No prefix filtering (leak risk).
- Single BGP peer/session.
- Manual risky changes without validation.
- Assuming BGP is only ISP concern; cloud uses BGP too (Direct Connect, VPN, some LB modes).

## Production checklist
- Define SLOs/alerts for bgp basics signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- BGP session state/flaps.
- Prefix count advertised/received.
- Route change rate, convergence time.
- Traffic shift by peer/path.

## Senior-level interview answer
"BGP exchanges routes between networks and selects paths by policy. I treat BGP as critical control plane: strict prefix filters, redundant sessions, monitored flaps, and safe rollout. Senior engineers know BGP mistakes have internet-scale blast radius."

## Quick self-check
- Can I draw the bgp basics path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
