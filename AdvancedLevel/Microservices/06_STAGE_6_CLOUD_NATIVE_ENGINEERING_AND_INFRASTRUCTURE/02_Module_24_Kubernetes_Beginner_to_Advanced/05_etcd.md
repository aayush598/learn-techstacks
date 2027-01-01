# etcd

> **etcd** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
etcd is the strongly consistent, distributed key-value database that stores all Kubernetes cluster state — the single source of truth that the API server reads and writes.

## Why you care
If etcd is unavailable or corrupted, the cluster can't change state (no new pods, no scheduling) and can lose cluster config. Its performance and backups are critical to cluster reliability.

## Key properties
1. **Raft consensus:** leader + majority quorum; tolerates `(N-1)/2` node failures (3 nodes tolerate 1, 5 tolerate 2).
2. **Strong consistency (linearizable reads/writes)** via quorum; MVCC with revisions enabling watch and history.
3. **Leases & transactions:** TTL leases for ephemeral data (events, heartbeats), compare-and-swap transactions.
4. **Storage:** BoltDB/bbolt, WAL for durability; compaction of old revisions to bound size.
5. **Security:** mTLS between peers and clients, encryption at rest for Secrets.

## Picture the flow
```text
API Server --write--> etcd leader --Raft replicate--> followers (quorum ack -> commit)
   watch streams use MVCC revisions; lost quorum -> API writes fail
```

## A concrete example
A 3-node etcd cluster in 3 AZs loses one node; Raft keeps a 2-node majority, so API writes continue. Losing 2 nodes means no quorum → cluster becomes read-only/unavailable until restored from snapshot.

## Common mistakes
- Even node count (4 nodes still tolerate only 1 failure, worse than 3) or all nodes in one AZ.
- Letting etcd DB grow unbounded (no compaction/defrag → slow fsync, outages).
- No tested snapshot/restore procedure.

## What to watch (metrics)
- Raft term/leader changes, proposal/apply latency, fsync duration, DB size & compaction, quorum health, disk IOPS.

## 30-second interview answer
"etcd is Kubernetes' Raft-based, strongly consistent KV store using majority quorum and MVCC watches; I run an odd number (3 or 5) across AZs on fast disks, compact/defrag regularly, encrypt secrets, and drill snapshot restores."
