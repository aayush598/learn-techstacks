# Design latency‑based traffic routing across regions

> **Design latency‑based traffic routing across regions** · Module 45 — Infrastructure and Developer Platform Systems

## The idea in plain words
Latency‑based traffic routing directs clients to the region that offers the lowest network latency, measured either through probe‑based measurements, anycast routing, or client‑reported latency telemetry, ensuring optimal performance for globally distributed users.

## Why you care
Network latency varies significantly across regions; serving a user from a geographically close region reduces round‑trip time, improves perceived performance, and can lower bandwidth costs. Automated latency‑based routing removes the need for manual geo‑DNS management.

## How it works
1. **Latency probes:** deploy lightweight probes (e.g., `tcpping`, `httping`) from each region to a set of candidate backends; record round‑trip time (RTT).
2. **Probe aggregation:** a central controller collects probe results, computes the median/percentile latency per region‑backend pair, and stores the data in a distributed store (etcd/Redis).
3. **Routing decision:** when a new client request arrives, the gateway or DNS resolver queries the latency store and routes the client to the region with the lowest measured latency, respecting any capacity or policy constraints.
4. **Automatic re‑probing:** periodically re‑run probes (e.g., every 60 s) to detect changes (network congestion, outages) and update routing accordingly.

## Picture the flow
```text
Probes (from each region) → Latency store (etcd/Redis) → Routing gateway → Client request → Lowest‑latency region → Backend service
```

## A concrete example
A global API gateway uses Azure Front Door with latency‑based routing; probes from each Azure region measure RTT to the backend pool; a user in Southeast Asia is routed to the Singapore region because its measured latency is 45 ms vs 120 ms from the US East region.

## Common mistakes
- Using static geo‑IP mapping without live latency data (fails when network conditions change).
- Over‑probing, adding unnecessary overhead to the network and probes.
- Not accounting for client‑side factors (e.g., ISP routing, CDN edge locations) that affect perceived latency.

## What to watch (metrics)
- Probe RTT distribution, median latency per region‑backend, probe success rate, routing update frequency, client‑reported latency vs measured latency.

## 30-second interview answer
"Latency‑based traffic routing uses periodic probes to measure round‑trip time from each region to backends, stores the results, and routes incoming clients to the region with the lowest measured latency; I keep probe intervals balanced, store results in a distributed store, and re‑probe regularly to adapt to network changes."
