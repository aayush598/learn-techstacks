# TCP congestion control

> **TCP congestion control** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
TCP congestion control limits how fast a sender transmits so it does not overwhelm the network. It grows a congestion window (`cwnd`) while paths are healthy and backs off when loss or delay signals congestion.

## Why you care
It governs throughput between services and across regions. Algorithms like CUBIC and BBR behave very differently on high-bandwidth, high-latency or lossy links, affecting tail latency and fairness.

## How it works, step by step
1. **Slow start:** `cwnd` doubles each RTT until it reaches `ssthresh` or loss.
2. **Congestion avoidance:** `cwnd` grows linearly (additive increase).
3. On loss (Reno/CUBIC): `ssthresh` drops and `cwnd` is cut (multiplicative decrease).
4. **Fast recovery** avoids returning to slow start for triple-duplicate-ACK loss.
5. **BBR** models bottleneck bandwidth and RTT instead of using loss as the main signal.

## Picture the flow
```text
cwnd: slow start (exponential) -> avoidance (linear) -> loss: cut -> recover
effective send rate = min(cwnd, rwnd) / RTT
```

## A concrete example
A fresh connection to a distant region starts with a small `cwnd`, so a large response is slow at first (slow start) until the window ramps up. Persistent connections avoid paying slow start repeatedly.

## Common mistakes
- Assuming more parallel connections always beat one tuned connection (they can create congestion collapse).
- Ignoring bufferbloat, where queues inflate RTT and make loss-based algorithms oscillate.
- Letting application retries multiply load during congestion events.

## What to watch (metrics)
- Throughput per connection, `cwnd`, RTT inflation (bufferbloat), loss events, retransmits.

## 30-second interview answer
"TCP congestion control adapts the send rate via a congestion window: exponential slow start, linear growth, and multiplicative backoff on loss (Reno/CUBIC) or bandwidth/RTT modeling (BBR). It protects the network but can add latency on lossy or bloated paths."
