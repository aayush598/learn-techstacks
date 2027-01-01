# TCP flow control

> **TCP flow control** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
TCP flow control stops a fast sender from overwhelming a slow receiver. The receiver advertises its available buffer space (`rwnd`, the receive window), and the sender never has more unacknowledged data in flight than that window.

## Why you care
When a service is CPU-bound or its application reads slowly, its receive buffer fills, `rwnd` shrinks, and the sender throttles. Zero-window ads and silly-window syndrome show up as mysterious stalls.

## How it works, step by step
1. Each TCP segment carries a **window size** field = receiver's free buffer bytes.
2. Sender limits in-flight bytes to `min(cwnd, rwnd)`.
3. As the app reads data, the receiver opens the window with ACKs advertising more space.
4. If `rwnd = 0`, the sender stops and sends window probes to detect reopening.
5. Window scaling (RFC 7323) raises the max advertised window beyond 64 KB for high-BDP links.

## Picture the flow
```text
Receiver buffer: [full | app reads | free space]
   -> ACK with rwnd=free -> Sender sends up to rwnd bytes
   -> rwnd=0 -> Sender pauses + zero-window probes
```

## A concrete example
A logging service whose disk is saturated drains its socket slowly. Its advertised window collapses to near zero, and upstream producers stall — flow control propagates backpressure automatically.

## Common mistakes
- Confusing flow control (receiver's capacity, `rwnd`) with congestion control (network capacity, `cwnd`).
- Ignoring zero-window stalls caused by an application not reading its socket.
- Disabling window scaling on high-bandwidth, high-latency links, capping throughput.

## What to watch (metrics)
- Advertised receive window, zero-window events, receive-buffer occupancy, throughput stalls.

## 30-second interview answer
"Flow control is receiver-driven backpressure: the receiver advertises its free buffer (`rwnd`) in every ACK and the sender keeps at most that much data unacknowledged. It prevents a fast producer from overrunning a slow consumer; congestion control is the separate network-side limit."
