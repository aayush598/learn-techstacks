# TCP and IP model

> **TCP and IP model** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
The TCP/IP model is the real 4-layer model used by the internet: Link, Internet, Transport, Application. IP moves packets between hosts best-effort; TCP (or UDP/QUIC) sits above to provide the transport semantics applications need.

## Why you care (senior lens)
Most production incidents map to this stack: DNS/app bugs (Application), port exhaustion/retransmits (Transport), routing/MTU/packet loss (Internet), ARP/NIC/VLAN issues (Link). It is the fastest mental model for debugging distributed systems.

## How it works, step by step
1. Application: create message (HTTP, gRPC, DNS, TLS).
2. Transport: TCP adds src/dst ports, seq/ack, window, checksum; UDP adds minimal ports/checksum.
3. Internet: IP adds src/dst IP, TTL, fragmentation fields; routers forward hop by hop.
4. Link: Ethernet/Wi-Fi wraps into frames with MAC addresses for local delivery.
5. Receiver unwraps headers upward; TCP reassembles ordered bytes before app sees them.

## Picture the flow
```mermaid
flowchart TD
  N97e958df86["App data"]
  Nf02d5fd943["TCP segment (ports, seq=1001, ack)"]
  Nba0298e594["IP packet (src=10.0.1.5 dst=10.0.2.8 TTL=64)"]
  Nfc5b9bd86d["Ethernet frame (MAC src/dst)"]
  Nb891b62ab9["wire"]
  N2de0c5bccb["Reverse on receiver; TCP ACKs confirm delivery"]
  N97e958df86 --> Nf02d5fd943
  Nf02d5fd943 --> Nba0298e594
  Nba0298e594 --> Nfc5b9bd86d
  Nfc5b9bd86d --> Nb891b62ab9
  Nb891b62ab9 --> N2de0c5bccb
```

## A concrete example
Checkout calls payments on `10.0.2.8:8443`. DNS resolves name, TCP 3-way handshake completes, TLS negotiates, HTTP/2 streams requests. If packets drop, IP still routes but TCP retransmits; if retransmits spike, latency inflates even though app code is fine.

## Design decisions and trade-offs
- TCP reliability adds latency/head-of-line blocking vs UDP speed.
- Connection reuse saves handshakes but risks fate-sharing; pool limits protect but can queue.
- IPv4 simplicity vs IPv6 scale/operational maturity tradeoffs.
- Operability: can on-call diagnose this in 5 minutes with existing dashboards?

## Common mistakes (and how to avoid them)
- Assuming IP is reliable—it is best-effort; loss/reorder/duplication are normal.
- Assuming TCP reliability means no app-level idempotency needed.
- Ignoring MTU/PMTUD issues causing black-hole drops.
- Debugging with app logs only; missing TCP retransmit/SYN metrics.
- Forgetting ephemeral port exhaustion on high-connection workloads.

## Production checklist
- Define SLOs/alerts for tcp and ip model-related signals.
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- TCP retransmits, SYN retries, accept queue drops, TIME_WAIT count.
- RTT, packet loss, path MTU blackholes.
- Connection setup time (TCP+TLS handshake).
- App p99 latency correlated with retransmit rate.

## Senior-level interview answer
"TCP and IP model matters because it sits on a real production path. I'd explain the mechanism, then the failure modes: how it behaves under loss/latency/misconfig, what signals expose it, and what safe fallback we use. At senior level I care about blast radius, observability, and rollbackable config changes."

## Quick self-check
- Can I draw the tcp and ip model path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
