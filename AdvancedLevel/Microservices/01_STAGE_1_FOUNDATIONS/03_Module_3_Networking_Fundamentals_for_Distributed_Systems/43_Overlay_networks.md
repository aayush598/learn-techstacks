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
```mermaid
flowchart TD
  N66ed9d97a0["Pod A 10.244.1.5 on Node1"]
  N15861f8450["Pod B 10.244.2.7 on Node2"]
  N4eadd59890["Inner packet: 10.244.1.5"]
  N0fb30d79b2["10.244.2.7"]
  Ncb06602acd["Encap: Node1 IP"]
  N1bef1f47c8["Node2 IP + VXLAN ID"]
  N3c375687dd["Node2 decaps"]
  Na25e71269a["delivers to Pod B"]
  N66ed9d97a0 --> N15861f8450
  N15861f8450 --> N4eadd59890
  N4eadd59890 --> N0fb30d79b2
  N0fb30d79b2 --> Ncb06602acd
  Ncb06602acd --> N1bef1f47c8
  N1bef1f47c8 --> N3c375687dd
  N3c375687dd --> Na25e71269a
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
