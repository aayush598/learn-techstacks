# TCP vs UDP

> **TCP vs UDP** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
TCP and UDP are the two main transport protocols. TCP guarantees reliable, ordered delivery with flow and congestion control; UDP sends datagrams with minimal overhead and no delivery guarantees.

## Why you care
Most microservices use TCP (via HTTP/gRPC) because lost data is unacceptable. Real-time voice, video, gaming, and DNS queries often prefer UDP because a late packet is worse than a dropped one, and QUIC builds reliability on top of UDP.

## How it works, step by step
1. **TCP:** three-way handshake to connect, sequence numbers, acknowledgements, retransmissions, ordered byte stream, congestion and flow control, graceful teardown.
2. **UDP:** no handshake, no ack, no retransmit, no ordering; just a header with source/dest port, length, checksum.
3. Applications choose: reliability and ordering (TCP) vs low latency and control (UDP).
4. Protocols like QUIC implement selective reliability and congestion control over UDP.

## Picture the flow
```text
TCP: SYN -> SYN-ACK -> ACK -> ordered byte stream + ACKs -> FIN
UDP: datagram -> datagram -> datagram (no setup, no retries)
```

## A concrete example
An HTTP API call uses TCP so a lost segment is retransmitted and the response arrives intact. A VoIP call uses UDP so a dropped 20 ms audio frame is skipped rather than delaying the conversation.

## Common mistakes
- Assuming UDP means "no checksum" or "no application reliability" — apps can add both.
- Using UDP for RPC without handling loss, ordering, and duplication.
- Forgetting that TCP head-of-line blocking can hurt latency-sensitive streams.

## What to watch (metrics)
- TCP retransmits, RTT, connection setup time; UDP loss, jitter, and RTP/QUIC recovery rates.

## 30-second interview answer
"TCP gives a reliable, ordered byte stream with handshake, retransmission, flow and congestion control; UDP is connectionless and best-effort with lower latency and overhead. I pick TCP for correctness-critical RPC and UDP (often via QUIC) when latency and custom reliability matter."
