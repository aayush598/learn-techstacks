# Overlay networks

> **Overlay networks** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
An overlay network builds a virtual network on top of an underlay physical/IP network. Packets are encapsulated (e.g., VXLAN) so workloads get virtual connectivity across hosts.

## Why you care (senior lens)
Overlays power Kubernetes pod networks, multi-tenant isolation, and SDN. They simplify workload addressing but add MTU overhead, debugging complexity, and encapsulation cost.

## How it works, step by step
1. Workload sends packet to virtual destination.
2. Overlay agent encapsulates packet with outer headers (VXLAN/GRE/Geneve).
3. Underlay routes outer packet between hosts.
4. Destination host decapsulates and delivers inner packet to workload.
5. Control plane distributes mapping of virtual IPs to host locations.

## Picture the flow
```text
Pod A 10.244.1.5 on Node1 -> Pod B 10.244.2.7 on Node2
Inner packet: 10.244.1.5 -> 10.244.2.7
Encap: Node1 IP -> Node2 IP + VXLAN ID
Node2 decaps -> delivers to Pod B
```

## A concrete example
Kubernetes with VXLAN gives each pod an IP even across nodes. When MTU wasn't reduced, large packets failed. After setting pod MTU to 1450 and allowing UDP 4789, cross-node service calls stabilized.

## Design decisions and trade-offs
- Account for encapsulation overhead in MTU.
- Monitor encap/decap errors and node agents.
- Understand underlay still needs capacity/reachability.
- Use network policies for isolation; overlay alone is not security.

## Common mistakes (and how to avoid them)
- MTU misconfiguration causing blackholes.
- No observability into overlay agent (CNI) health.
- Assuming overlay hides underlay problems.
- Unbounded broadcast/multicast behavior in some designs.

## Production checklist
- Define SLOs/alerts for overlay networks signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- Overlay drops, encapsulation errors.
- Node agent health, route convergence.
- MTU-related drops/retransmits.
- Cross-node latency and throughput.

## Senior-level interview answer
"An overlay creates virtual networks by encapsulating packets over an underlay. I use overlays for flexible workload networking but always handle MTU, control-plane health, and observability. Senior engineers debug both layers: inner packet and outer transport."

## Quick self-check
- Can I draw the overlay networks path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
