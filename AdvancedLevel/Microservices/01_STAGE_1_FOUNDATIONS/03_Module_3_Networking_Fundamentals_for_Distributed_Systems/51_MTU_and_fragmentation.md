# MTU and fragmentation

> **MTU and fragmentation** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
MTU (Maximum Transmission Unit) is the largest packet a network link can carry — usually 1500 bytes on Ethernet. When a packet is bigger than a hop's MTU, IPv4 can split it into fragments (or drop it if DF is set), while IPv6 never fragments in transit.

## Why you care
Tunnels, VPNs, and overlay networks (VXLAN, WireGuard) add headers and shrink the effective MTU. Mismatched MTU causes black-holed packets, stalled large responses, and the classic "small pings work, big requests hang" symptom.

## How it works, step by step
1. Each link has an MTU; the path MTU is the smallest MTU along the route.
2. IP sets the Don't Fragment (DF) flag for most TCP traffic; TCP uses Path MTU Discovery (PMTUD) to find the largest safe packet size.
3. If a router's MTU is smaller and DF is set, it drops the packet and sends ICMP "Fragmentation Needed" (Packet Too Big for IPv6).
4. Sender lowers its MSS/PMTU accordingly; if ICMP is blocked, black-hole detection eventually shrinks it.
5. IPv6 relies on ICMPv6 Packet Too Big — blocking ICMPv6 breaks PMTUD.

## Picture the flow
```text
1500B packet -> tunnel adds 50B -> hop MTU 1400 -> DF set -> DROP + ICMP Too Big
   -> sender lowers PMTU/MSS -> retransmits smaller packets
```

## A concrete example
VXLAN adds ~50 bytes of overhead; without lowering pod MTU from 1500 to 1450, large service-to-service responses stall while small health checks succeed.

## Common mistakes
- Blocking ICMP (especially ICMPv6), breaking PMTUD and causing silent black holes.
- Forgetting overlay/tunnel overhead when designing cluster MTU.
- Confusing fragmentation (IP layer) with TCP segmentation (transport layer).

## What to watch (metrics)
- ICMP fragmentation-needed / packet-too-big counts, PMTU black-hole events, retransmits on large payloads.

## 30-second interview answer
"MTU is the max packet size per link; path MTU is the smallest along the route. TCP uses PMTUD with ICMP feedback to avoid fragmentation, and IPv6 never fragments in transit. Overlay overhead and blocked ICMP are the classic causes of MTU black holes."
