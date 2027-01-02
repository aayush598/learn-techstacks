# OSI model

> **OSI model** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
The OSI model is a 7-layer mental map for how data moves from an application on one machine to an application on another. Each layer has a narrow job, exposes a service to the layer above, and consumes a service from the layer below. It is not a wire protocol; it is a diagnostic and design vocabulary.

## Why you care (senior lens)
Senior engineers use OSI to localize failures fast: is this a physical/link issue, an IP routing issue, a TCP handshake/port issue, a TLS issue, or an application semantics issue? It also prevents bad abstractions—e.g., trying to fix packet loss with HTTP retries alone.

## How it works, step by step
1. Layer 7 Application: HTTP/gRPC/DNS/SMTP semantics. Your business request lives here.
2. Layer 6 Presentation: serialization, compression, encryption representation (JSON, Protobuf, TLS record formatting concerns).
3. Layer 5 Session: conversation lifecycle; in practice often absorbed by app/TLS/TCP.
4. Layer 4 Transport: TCP/UDP/QUIC ports, segmentation, reliability, flow/congestion control.
5. Layer 3 Network: IP addressing and routing across networks; routers decide next hop.
6. Layer 2 Data Link: Ethernet/Wi-Fi frames, MAC addresses, VLANs, ARP neighbor delivery.
7. Layer 1 Physical: bits as electrical/optical/radio signals; cables, NICs, fiber, radio.

## Picture the flow
```mermaid
flowchart TD
  N52362301fb["App payload"]
  Ne0146f9d85["L7 HTTP request"]
  N617b88c999["L6/L5 encode/encrypt/session context"]
  Nc1c5c101f4["L4 TCP segment (src/dst port, seq/ack)"]
  Ne590e56e31["L3 IP packet (src/dst IP, TTL)"]
  Neaf1f45bc8["L2 Ethernet frame (src/dst MAC)"]
  Nc9b35fadb9["L1 bits on wire/air"]
  N409aaa87ae["Receiver reverses: L1"]
  N7e6aa2d53f["L2"]
  N842ce6eb51["L3"]
  N4aa0f8a9fd["L4"]
  N2babbdbf66["L7"]
  N52362301fb --> Ne0146f9d85
  Ne0146f9d85 --> N617b88c999
  N617b88c999 --> Nc1c5c101f4
  Nc1c5c101f4 --> Ne590e56e31
  Ne590e56e31 --> Neaf1f45bc8
  Neaf1f45bc8 --> Nc9b35fadb9
  Nc9b35fadb9 --> N409aaa87ae
  N409aaa87ae --> N7e6aa2d53f
  N7e6aa2d53f --> N842ce6eb51
  N842ce6eb51 --> N4aa0f8a9fd
  N4aa0f8a9fd --> N2babbdbf66
```

## A concrete example
A service calls `POST /v1/payments` to `10.2.3.4:443`. L7 builds HTTP. TLS secures it. L4 uses TCP port 443 and sequence numbers so bytes arrive ordered. L3 routes packets across VPC subnets. L2 delivers frames to the next hop MAC. If users see 503s, check L7; if SYN retries spike, check L4/L3; if CRC errors rise, check L1/L2.

## Design decisions and trade-offs
- Strict layering gives clarity but real systems cross layers (QUIC, TLS, load balancers).
- More encapsulation means more observability points but also more overhead/MTU risk.
- Operability: can on-call diagnose this in 5 minutes with existing dashboards?

## Common mistakes (and how to avoid them)
- Memorizing layer names without mapping real protocols (DNS/HTTP=L7, TCP=L4, IP=L3, Ethernet=L2).
- Assuming OSI equals implementation; real internet stack is TCP/IP (4/5 layers).
- Debugging only at L7 when the issue is MTU/fragmentation (L3) or retransmits (L4).
- Confusing TLS layer placement; it sits between app and transport in practice but conceptually spans 5-7 concerns.
- Ignoring encapsulation overhead: headers reduce effective payload (MTU matters).

## Production checklist
- Define SLOs/alerts for osi model-related signals.
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- L1/L2: CRC/frame errors, link drops, NIC errors.
- L3: packet loss, TTL exceeded, route changes, ICMP unreachable.
- L4: TCP retransmits, SYN backlog drops, RTT, connection failures.
- L7: HTTP 5xx/4xx, TLS handshake failures, DNS errors, request latency p95/p99.

## Senior-level interview answer
"OSI model matters because it sits on a real production path. I'd explain the mechanism, then the failure modes: how it behaves under loss/latency/misconfig, what signals expose it, and what safe fallback we use. At senior level I care about blast radius, observability, and rollbackable config changes."

## Quick self-check
- Can I draw the osi model path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
