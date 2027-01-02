# Storage replication

> **Storage** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
Storage replication creates and maintains copies of data across multiple physical devices or nodes, ensuring durability, availability, and sometimes read scalability for stateful workloads.

## Why you care
A single replica is a point of failure; replication protects against node/device failure and can serve read traffic from nearby copies, improving read latency and throughput.

## Replication models
1. **Sync vs async:** sync waits for all replicas before acknowledging writes (stronger durability, RPO≈0, higher write latency); async acknowledges early (lower latency, small RPO window).
2. **Primary‑follower (leader‑replica):** writes go to the leader; replicas replicate asynchronously; reads can be served from followers (but may be stale).
3. **Multi‑leader / leaderless (quorum):** writes to multiple nodes with `R + W > N` and conflict‑resolution (vector clocks, LWW, CRDTs).
4. **Consensus replication (Raft/Paxos):** majority quorum orders writes, provides strong consistency and safe leader election.

## Picture the flow
```text
Write -> Leader -> Replicate to Follower A, Follower B
   Leader fails -> Raft election -> new Leader (no committed data lost if sync quorum)
```

## A concrete example
A 3‑node etcd cluster uses Raft: a write is committed once 2 of 3 nodes have it; if one node fails, the remaining 2 form a majority and continue.

## Common mistakes
- Assuming async replication is lossless (committed writes can be lost on failover before they replicate).
- Reading from lagging replicas for read‑your‑writes flows without acknowledging staleness.
- Confusing replication (copies for availability) with backup (point‑in‑time recovery).

## What to watch (metrics)
- Replication lag, quorum health, leader elections, divergence/conflict rate, RPO on failover.

## 30-second interview answer
"Replication keeps multiple data copies for durability and availability via sync/async, leader‑follower, or quorum/consensus models; the key trade‑off is latency vs consistency vs data loss (RPO), and I watch replication lag and quorum health."
