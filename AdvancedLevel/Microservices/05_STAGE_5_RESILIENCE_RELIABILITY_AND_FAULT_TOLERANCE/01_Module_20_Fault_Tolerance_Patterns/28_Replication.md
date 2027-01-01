# Replication

> **Replication** · Module 20 — Fault Tolerance Patterns

## The idea in plain words
Replication maintains multiple copies of data (or state) on different nodes so a node failure doesn't lose data and reads can be served from healthy replicas.

## Why you care
Redundant compute without replicated data can't failover statefully — and a single data copy is a SPOF. Replication is how durability, availability, and read scaling are achieved, with consistency trade-offs.

## Core models
1. **Sync vs async:** sync waits for replicas (stronger durability, RPO≈0, higher latency); async acknowledges early (faster, small data-loss window).
2. **Leader/follower (primary-replica):** writes go to leader, replicate to followers; reads can scale on followers (replication lag → stale reads).
3. **Multi-leader / leaderless (Dynamo-style):** writes to multiple nodes with quorum (`R + W > N`) and conflict resolution (vector clocks, LWW, CRDTs).
4. **Consensus replication (Raft/Paxos):** majority quorum orders writes, gives strong consistency and safe leader election.

## Picture the flow
```text
Write -> Leader -> (sync/async) -> Follower A, Follower B
   Leader dies -> quorum elects new leader (no committed data lost with sync quorum)
```

## A concrete example
A 3-node Raft cluster commits a write once 2 nodes have it; losing one node leaves a majority, so writes continue with zero committed-data loss.

## Common mistakes
- Async replication assumed lossless (acknowledged writes can vanish on failover).
- Reading from lagging replicas for read-your-writes flows.
- Confusing replication (copies for availability) with backup (point-in-time recovery).

## What to watch (metrics)
- Replication lag, quorum health, leader elections, divergence/conflict rate, RPO on failover.

## 30-second interview answer
"Replication keeps multiple data copies for durability and availability via sync/async, leader-follower, or quorum/consensus models; the key trade-off is latency vs consistency vs data loss (RPO), and I watch replication lag and quorum health."
