# Network partitions

> **Network partitions** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
A network partition is a break in connectivity that splits a distributed system into groups that cannot talk to each other — even though each group itself is still running. It is the "P" in the CAP theorem.

## Why you care
Partitions are unavoidable in real networks (fiber cut, switch failure, misconfigured firewall, AZ isolation). How your system behaves during one determines whether you lose availability or consistency — and whether you end up with split-brain.

## How it works, step by step
1. A link or device failure cuts routes between two sets of nodes.
2. Each side can still talk locally but cannot reach the other; messages are delayed or dropped.
3. Nodes cannot tell "remote is dead" from "network is partitioned" — timeouts are the only signal.
4. Systems must choose: reject writes to preserve consistency (CP) or accept local writes and reconcile later (AP).
5. Quorum/leader election prevents both sides from independently electing a leader (split-brain).

## Picture the flow
```text
[A1, A2] <--X-- [B1, B2]   (link down)
   -> each side sees the other as timed-out
   -> quorum rules decide which side can still serve writes
```

## A concrete example
Two datacenters lose their interconnect. A quorum-based database lets only the side holding the majority keep accepting writes; the minority rejects them to avoid divergent data.

## Common mistakes
- Assuming a timeout proves the remote node crashed (it may just be unreachable).
- Designing active-active writes without conflict resolution across partitions.
- Ignoring split-brain in leader election or failover automation.

## What to watch (metrics)
- Inter-AZ/inter-region reachability, quorum availability, partition-induced write rejections, divergence/reconciliation lag.

## 30-second interview answer
"A partition splits nodes so they cannot communicate, though each side keeps running. Since you cannot distinguish a crash from a partition, distributed systems use timeouts, quorums, and leader leases to choose consistency over availability (CP) or accept and reconcile writes (AP) without split-brain."
