# TCP vs UDP

> **TCP vs UDP** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
TCP is a connection-oriented, reliable, ordered byte stream with flow and congestion control. UDP is connectionless, message-oriented, and best-effort with minimal overhead. The choice depends on what the application needs.

## Why you care (senior lens)
Choosing TCP vs UDP affects latency, reliability, load behavior, and debugging. HTTP/2/gRPC use TCP; DNS uses UDP (and TCP fallback); QUIC uses UDP to build reliable streams with better handshake/mobility properties.

## How it works, step by step
1. TCP: 3-way handshake (SYN, SYN-ACK, ACK), then data with seq/ack; retransmits lost segments; closes with FIN/RST.
2. TCP flow control uses window; congestion control adapts send rate.
3. UDP: send datagram to IP:port with no handshake/guarantee of delivery/order.
4. App over UDP must handle loss/order/duplication if needed (e.g., QUIC).
5. Use TCP when correctness/order matters; UDP when low latency/loss tolerance matters.

## Picture the flow
```mermaid
flowchart TD
  Nee7effb92a["TCP: client SYN"]
  Nd58c8c45b8["server SYN-ACK"]
  N73ced7b7cb["client ACK =&gt; connected"]
  N2a28c7bb22["TCP data: seq 1..1000, ack confirms receipt; lost segment retransmitted"]
  N487cba2275["UDP: client sends datagram"]
  N1a6bd9e6f1["maybe arrives, maybe not, no retransmit unless app does it"]
  Nee7effb92a --> Nd58c8c45b8
  Nd58c8c45b8 --> N73ced7b7cb
  N73ced7b7cb --> N2a28c7bb22
  N2a28c7bb22 --> N487cba2275
  N487cba2275 --> N1a6bd9e6f1
```

## A concrete example
DNS query uses UDP for speed; large responses fall back to TCP. Video/real-time games may use UDP to avoid head-of-line blocking. Payment APIs use TCP/TLS because lost/duplicated bytes must be handled reliably and in order.

## Design decisions and trade-offs
- TCP for reliable APIs; UDP for real-time or custom transport (QUIC).
- Consider head-of-line blocking in TCP for multiplexed workloads.
- Set connection limits/timeouts for TCP; rate-limit UDP to avoid amplification/abuse.
- Measure before optimizing transport.

## Common mistakes (and how to avoid them)
- Using UDP and forgetting loss/reorder handling.
- Using TCP everywhere and ignoring HOL blocking/handshake costs.
- No timeouts on TCP connections causing resource leaks.
- Assuming UDP is always faster end-to-end.

## Production checklist
- Define SLOs/alerts for tcp vs udp signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- TCP retransmits, RTT, cwnd-related drops, SYN backlog.
- UDP drops, receive buffer errors.
- App-level loss/latency/jitter for UDP services.
- Connection setup latency and failure rates.

## Senior-level interview answer
"TCP gives reliable ordered streams with congestion control; UDP gives lightweight datagrams. I pick based on semantics: payments/control planes need TCP-level reliability; real-time media can prefer UDP. Senior engineers also consider QUIC (UDP-based) for modern HTTP, and always design timeout/retry/backpressure regardless of transport."

## Quick self-check
- Can I draw the tcp vs udp path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
