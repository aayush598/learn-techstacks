# Ethernet and IP addressing

> **Ethernet and IP addressing** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Ethernet is the Layer-2 technology that delivers frames inside a local network using MAC addresses. IP addressing is the Layer-3 scheme that identifies hosts across networks so packets can be routed between them. Ethernet gets a frame to the next hop on the same segment; IP gets the packet to the right destination network/end host.

## Why you care (senior lens)
Distributed systems run on IP, but every IP hop rides on Ethernet (or Wi-Fi). When pods/nodes can't reach each other, the root cause may be ARP/MAC issues (L2) or wrong IP/subnet/route (L3). Senior engineers separate L2 local delivery from L3 end-to-end routing.

## How it works, step by step
1. Host has source IP, destination IP, and payload to send.
2. If destination is in same subnet, host needs destination MAC: it uses ARP (IPv4) or Neighbor Discovery (IPv6).
3. Ethernet frame is built: dst MAC, src MAC, EtherType (0x0800 IPv4), payload, FCS.
4. Switch forwards frame based on MAC table (learns src MAC to port).
5. If destination is in different subnet, host sends frame to default gateway MAC; router strips L2, checks IP, decrements TTL, builds new L2 frame for next hop.
6. Process repeats hop-by-hop until destination network; final L2 delivery uses destination host MAC.

## Picture the flow
```mermaid
flowchart TD
  N0758801876["Same subnet:"]
  Na21f638eab["Host A (10.0.1.10)"]
  Ne4e35c8067["ARP who has 10.0.1.20?"]
  Nf6cd986025["Host B replies MAC bb:bb"]
  N3496abdcc9["Frame (dst bb:bb src aa:aa / IP 10.0.1.10"]
  Na4a20d0499["10.0.1.20)"]
  Nbbc155fb2b["Switch"]
  N4332cabe7d["Host B"]
  N375da51705["Different subnet:"]
  N2af4a1315a["Host A"]
  Nea9dc52a41["frame to Gateway MAC"]
  N9cd72ef099["Router"]
  Nb8c33a7120["new frame"]
  N2f43b42fd8["..."]
  N17384bf9e6["Dest host"]
  N0758801876 --> Na21f638eab
  Na21f638eab --> Ne4e35c8067
  Ne4e35c8067 --> Nf6cd986025
  Nf6cd986025 --> N3496abdcc9
  N3496abdcc9 --> Na4a20d0499
  Na4a20d0499 --> Nbbc155fb2b
  Nbbc155fb2b --> N4332cabe7d
  N375da51705 --> N2af4a1315a
  N2af4a1315a --> Nea9dc52a41
  Nea9dc52a41 --> N9cd72ef099
  N9cd72ef099 --> Nb8c33a7120
  Nb8c33a7120 --> N2f43b42fd8
  N2f43b42fd8 --> N17384bf9e6
```

## A concrete example
A Kubernetes node sends traffic to a pod on another node. Nodes are in same VPC subnet: ARP resolves node MAC, Ethernet frame carries VXLAN/IP packet. If ARP cache is stale or switch MAC table floods, you see intermittent packet loss. If pod IP is wrong route, packets never reach node even though L2 is healthy.

## Design decisions and trade-offs
- Ethernet is L2 local delivery; IP is L3 end-to-end routing—do not conflate.
- MTU matters: Ethernet payload typically 1500 bytes; overlays reduce effective MTU.
- IP is logical and can move; MAC is hardware-linked (but can be virtualized).
- Broadcast domains vs routing domains: switches extend L2; routers separate L3.

## Common mistakes (and how to avoid them)
- Debugging cross-subnet issues as if MAC mattered beyond next hop.
- Ignoring ARP/ND failures (duplicate IP, stale cache) causing intermittent loss.
- MTU mismatch with encapsulation (VXLAN/GRE) causing fragmentation/blackhole.
- Assuming /24 means same L2 in every cloud design; VPCs abstract this.

## Production checklist
- Define SLOs/alerts for ethernet and ip addressing signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- ARP/ND cache misses/failures, duplicate IP alerts.
- Frame errors, drops, MAC flaps on switch/NIC.
- MTU drops/fragmentation counters.
- p99 latency spikes correlated with ARP resolution.

## Senior-level interview answer
"Ethernet delivers frames by MAC on the local segment; IP delivers packets by IP across routed networks. Each router hop rewrites L2 while preserving L3 destination. In incidents I separate them: if same-subnet ping fails check ARP/MAC/switch; if cross-subnet fails check routes, TTL, firewall, MTU. Senior engineers also watch MTU with overlays and avoid L2 blast-radius growth."

## Quick self-check
- Can I draw the ethernet and ip addressing path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
