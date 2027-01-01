# Cross region networking

> **Cross region networking** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Cross-region networking connects services and data across geographically separate cloud regions. It is governed by the speed-of-light latency floor, higher cost, and WAN unreliability — so design assumes the link is slow and can fail.

## Why you care
Multi-region architectures need cross-region replication, failover, and global routing. Naive synchronous calls across regions destroy latency and couple regional failures together.

## How it works, step by step
1. Connect regions via private backbone/transit/direct links or encrypted VPN over the internet.
2. Route users to the nearest healthy region with geo-DNS / Anycast / global traffic manager.
3. Keep hot-path reads/writes **within** a region; replicate data asynchronously across regions.
4. Use cross-region messaging or CDC for eventual consistency and disaster recovery.
5. Health-check regions and automate failover with explicit RPO/RTO targets.

## Picture the flow
```text
Users -> Global Traffic Manager -> Region A (active) <-async replica-> Region B (standby)
   cross-region private link: replication + control traffic, not sync hot-path RPC
```

## A concrete example
A payment service in `us-east` replicates its orders DB asynchronously to `eu-west` (RPO seconds). If `us-east` fails, DNS/Anycast shifts traffic to `eu-west`, which promotes the replica.

## Common mistakes
- Synchronous DB commits or RPC chains spanning regions on every user request.
- Ignoring egress/data-transfer costs and NAT limits on cross-region links.
- Failing over traffic without verifying replication lag and data residency rules.

## What to watch (metrics)
- Inter-region RTT and loss, replication lag, failover time (RTO), data loss window (RPO), cross-region egress cost.

## 30-second interview answer
"Cross-region links have a physical latency floor and can fail, so I keep request paths regional, replicate asynchronously with defined RPO/RTO, and route users with geo-DNS/Anycast. Synchronous cross-region calls on the hot path are a design smell."
