# Network bottleneck analysis

> **Network bottleneck analysis** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Bottleneck analysis finds the single limiting resource in a network path — bandwidth, RTT/latency, packet loss, queueing, connection limits, or an intermediary's throughput — so you fix the actual constraint instead of guessing.

## Why you care
Adding servers or bandwidth does nothing if the real cap is a 100 ms RTT, a saturated NAT gateway, or a 1 Gbps NIC. Systematic measurement shortens outage MTTR and prevents wasteful scaling.

## How it works, step by step
1. Define the symptom: high latency, low throughput, or connection errors.
2. Measure at each hop: RTT (ping/traceroute), loss, and bandwidth (`iperf3`).
3. Separate **latency-bound** (`throughput ≈ window/RTT`) from **bandwidth-bound** (link saturated) workloads.
4. Check stateful limits: NAT connections, LB connections/sec, firewall sessions, NIC PPS.
5. Confirm the bottleneck by relieving it (increase window, add capacity, move closer) and re-measuring.

## Picture the flow
```text
Symptom -> per-hop RTT/loss -> throughput vs BDP -> stateful limits (NAT/LB/NIC)
   -> identify limiting factor -> relieve one thing -> verify improvement
```

## A concrete example
A cross-region batch copy runs at 50 Mbps on a 10 Gbps link. RTT is 120 ms and TCP window is 64 KB → `64KB / 0.12s ≈ 4.3 Mbps`; enabling window scaling + parallel streams raises throughput to line rate.

## Common mistakes
- Assuming the link bandwidth is the bottleneck when TCP window or RTT is the real cap.
- Ignoring intermediary limits (NAT gateway 55k connections, LB connection caps).
- Measuring only averages and missing loss/jitter spikes.

## What to watch (metrics)
- Per-hop RTT/loss, link and NIC utilization, TCP window vs BDP, NAT/LB connection counts, PPS.

## 30-second interview answer
"I isolate the limiting factor by measuring RTT, loss, and throughput per hop and comparing the TCP window to the bandwidth-delay product, then checking stateful limits like NAT and LB connections. I relieve one constraint and re-measure to confirm."
