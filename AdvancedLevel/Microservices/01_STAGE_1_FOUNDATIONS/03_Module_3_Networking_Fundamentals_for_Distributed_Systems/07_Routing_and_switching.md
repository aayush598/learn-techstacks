# Routing and switching

> **Routing and switching** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Switching forwards frames within one local network using MAC addresses; routing forwards packets between different networks using IP addresses and a route table. Switches connect devices in a building or VPC subnet; routers connect subnets and the internet.

## Why you care
Most "network down" bugs are a wrong route or a missing route entry. Knowing the difference between a switch (Layer 2) and a router (Layer 3) lets you narrow the fault fast.

## How it works, step by step
1. **Switching:** the switch learns `MAC -> port` from incoming frames and forwards only to the known destination port; unknown destinations are flooded.
2. **Routing:** a router checks the destination IP against its route table (longest-prefix match) and sends the packet out the chosen interface/next hop.
3. Route entries come from directly connected networks, static routes, or dynamic protocols (OSPF, BGP).
4. Each router decrements TTL; when TTL hits 0 the packet is dropped.
5. Return traffic follows the reverse path (or NAT state).

## Picture the flow
```text
Host A -> Switch (MAC learning, same subnet) -> Router (IP longest-prefix match)
       -> Next Router ... -> Switch -> Host B
```

## A concrete example
In a VPC, `10.0.1.10 -> 10.0.2.20`: the first switch delivers to the subnet's router, whose route `10.0.2.0/24 -> local` sends it into the app subnet, where a switch delivers by MAC.

## Common mistakes
- Misreading longest-prefix match: `/24` beats `/16` even if listed later.
- Asymmetric routing where return traffic takes a different firewall and gets dropped.
- Loops from missing loop prevention (STP at L2, TTL/routing loops at L3).

## What to watch (metrics)
- Route table changes and convergence time.
- Flooding rate on switches, dropped packets, TTL expiry (traceroute hops).

## 30-second interview answer
"Switching operates at Layer 2, using learned MAC-to-port tables to forward frames inside a subnet; routing operates at Layer 3, using longest-prefix match on IP destination to move packets between subnets. Asymmetric routes and bad prefix priorities are classic outage causes."
