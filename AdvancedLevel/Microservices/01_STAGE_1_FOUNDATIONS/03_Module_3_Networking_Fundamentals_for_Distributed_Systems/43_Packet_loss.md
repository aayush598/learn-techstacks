# Packet loss

> **Packet loss** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Packet loss is when packets sent across a network never arrive at their destination. It is caused by congestion (full queues), errors on a bad link, or misconfigured drops.

## Why you care
Even 1% loss can wreck tail latency on TCP because retransmissions and congestion-window cuts stall streams (and trigger HOL blocking on HTTP/2). Knowing the cause tells you whether to fix capacity, cabling, or app retry behavior.

## How it works, step by step
1. A sender transmits packets; each passes through queues at NICs and routers.
2. When a queue overflows, tail-drop (or active queue management) discards packets.
3. Corrupted frames fail CRC and are discarded.
4. TCP detects loss via timeout or duplicate ACKs and retransmits, reducing `cwnd`.
5. UDP apps either tolerate loss (voice/video) or implement their own recovery (QUIC).

## Picture the flow
```text
Sender -> [router queue full -> drop] -> Receiver missing seq -> dup ACK / RTO
   -> retransmit + cwnd cut -> higher p99 latency
```

## A concrete example
A saturated NAT gateway starts dropping SYN packets; clients see sporadic connection timeouts and TCP retransmits even though backend CPU is low.

## Common mistakes
- Assuming zero loss on a LAN or VPC — congestion and microbursts happen everywhere.
- Adding aggressive app-level retries on top of TCP retransmits, amplifying loss into a storm.
- Ignoring that loss on the first hop (Wi-Fi, NIC errors) looks identical to distant congestion.

## What to watch (metrics)
- Packet loss %, retransmission rate, queue drops/discards, NIC errors, red/black marker (ECN).

## 30-second interview answer
"Packet loss comes mainly from queue overflow under congestion or physical errors. TCP recovers via retransmission and window reduction, which raises tail latency; I isolate where loss occurs with per-hop counters and avoid compounding it with blind retries."
