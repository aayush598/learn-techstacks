# NAT

> **NAT** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Network Address Translation rewrites source or destination IP addresses (and often ports) as packets pass through a router or gateway. Its main job is letting many private hosts share one public IP to reach the internet.

## Why you care
NAT gateways let private instances download packages and call external APIs without exposing them. But NAT also breaks end-to-end reachability and adds connection tracking limits that can silently saturate under high fan-out.

## How it works, step by step
1. A private host `10.0.2.11:51000` sends a packet to `8.8.8.8:443`.
2. The NAT gateway rewrites the source to its public IP `54.1.2.3:40001`.
3. It records the mapping in a **connection tracking table**.
4. The reply to `54.1.2.3:40001` is translated back to `10.0.2.11:51000`.
5. Inbound unsolicited traffic has no matching entry and is dropped.

## Picture the flow
```text
Private host -> NAT gateway (rewrite src IP:port, track mapping) -> Internet
Internet reply -> NAT (reverse lookup) -> Private host
```

## A concrete example
Hundreds of pods in a private subnet all appear to an external payment API as the single NAT IP `54.1.2.3`; the API must rate-limit or allow-list that shared IP carefully.

## Common mistakes
- Hitting NAT gateway connection or bandwidth limits during bursts.
- Assuming external services can identify individual private clients behind one NAT IP.
- Using NAT where a private link/peering would be cheaper and faster.

## What to watch (metrics)
- Active NAT connections and port allocation errors.
- NAT gateway bandwidth, packet drops, and data-processing cost.

## 30-second interview answer
"NAT maps private addresses to a public one, usually with port translation, and tracks the mapping so replies return correctly. It gives outbound internet access without inbound exposure, but adds state, limits, and breaks direct inbound reachability."
