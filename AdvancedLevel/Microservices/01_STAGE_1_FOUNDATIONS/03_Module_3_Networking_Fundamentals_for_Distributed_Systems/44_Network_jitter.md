# Network jitter

> **Network jitter** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Jitter is the variation in packet arrival time or latency. A steady 20 ms RTT is predictable; a link swinging between 5 ms and 200 ms has high jitter even if the average looks fine.

## Why you care
Jitter hurts real-time apps (voice, video, gaming), causes TCP RTO miscalculations, makes timeouts either too aggressive or too loose, and produces unpredictable p99 latency in microservices.

## How it works, step by step
1. Packets experience varying queueing delays as traffic bursts hit routers and switches.
2. Arrival intervals become uneven; some packets bunch up, others arrive late.
3. Jitter is typically measured as the mean absolute difference between consecutive RTTs (RFC 3550) or RTT variance.
4. Real-time receivers use a **jitter buffer** to smooth playback at the cost of added latency.
5. TCP estimates RTT variance (RTTVAR) to compute a safe retransmission timeout.

## Picture the flow
```text
Packet RTTs: 20, 22, 19, 180, 25, 21 ms -> one spike = high jitter
   -> jitter buffer absorbs variation; TCP RTO widens to avoid spurious retransmits
```

## A concrete example
A video call over Wi-Fi with 50 ms jitter needs a ~100 ms jitter buffer to avoid glitches, which adds visible conversational delay.

## Common mistakes
- Looking only at average latency and missing jitter-driven p99 pain.
- Setting tight timeouts based on average RTT so normal jitter causes false failures.
- Assuming jitter only matters for media — RPC fan-out amplifies it too.

## What to watch (metrics)
- RTT variance/inter-arrival jitter, p95–p50 gap, jitter buffer underruns, spurious retransmits.

## 30-second interview answer
"Jitter is variation in latency/arrival time, caused mostly by variable queueing delays. It forces real-time apps to use jitter buffers and makes TCP timeouts less precise, so I monitor variance and p99, not just averages."
