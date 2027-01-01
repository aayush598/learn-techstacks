# TCP retransmission

> **TCP retransmission** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
TCP retransmits a segment when it believes the segment was lost — triggered by a timeout (RTO) or by duplicate ACKs (fast retransmit/fast recovery). Retransmission keeps the byte stream reliable despite packet loss.

## Why you care
Retransmissions raise tail latency and signal congestion or a bad link. A high retransmission rate is one of the earliest indicators of network trouble in production.

## How it works, step by step
1. Sender tracks outstanding segments with sequence numbers and a retransmission timeout (RTO) computed from smoothed RTT + variance.
2. If RTO expires without an ACK, the segment is resent and the congestion window shrinks.
3. If three duplicate ACKs arrive, fast retransmit resends the missing segment without waiting for RTO.
4. Selective ACK (SACK) tells the sender exactly which blocks arrived so it resends only what is missing.
5. Modern stacks use Tail Loss Probe (TLP) to recover losses at the tail faster.

## Picture the flow
```text
Send seq=1000 -> packet lost -> 3 dup ACKs (ack=1000) -> fast retransmit seq=1000
   ... or RTO fires -> retransmit + cwnd reduction
```

## A concrete example
On a noisy cross-region link with 1% loss, a 10 MB response triggers repeated retransmits and fast recovery, stretching p99 latency far beyond the nominal RTT.

## Common mistakes
- Treating any retransmission as an application bug instead of a network symptom.
- Setting application retry timeouts shorter than TCP RTO, causing duplicate requests.
- Ignoring that retransmissions compound during congestion (retry storms).

## What to watch (metrics)
- Retransmission rate (segments or %), RTO events, SACK blocks, p99 latency.

## 30-second interview answer
"TCP recovers lost segments through RTO-based retransmission and fast retransmit on three duplicate ACKs, with SACK avoiding unnecessary resends. Retransmits are reliable but add tail latency and signal congestion, so I monitor the rate closely."
