# Headless Services

> **Services** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
A headless Service (`clusterIP: None`) has no virtual IP and no load balancing — CoreDNS instead returns the individual IPs of all ready pods, letting clients discover and connect to each pod directly.

## Why you care
Stateful workloads (databases, Kafka, ZooKeeper) need to address specific replicas by stable name and discover peers, which a load-balanced VIP would hide.

## How it works
1. Set `clusterIP: None`.
2. CoreDNS publishes A/AAAA records for each ready pod: `<pod>.<service>.<namespace>.svc.cluster.local`.
3. A DNS query for the service name returns **all** ready pod IPs (clients or DNS LB pick one).
4. Often paired with a StatefulSet for stable pod names + DNS (`db-0.db.default.svc`).
5. `publishNotReadyAddresses: true` exposes DNS even for not-ready pods (needed for cluster bootstrap/quorum).

## Picture the flow
```text
Client -> nslookup db.default.svc -> [10.244.1.5, 10.244.2.6, 10.244.3.7] (all pods)
   StatefulSet pod db-0.db.default.svc -> always same pod's IP
   (no kube-proxy VIP / no load balancing)
```

## A concrete example
A Cassandra StatefulSet with a headless Service lets each node find peers via `cassandra-0.cassandra.default.svc` and build its ring using `publishNotReadyAddresses` for bootstrap.

## Common mistakes
- Using a headless Service for a stateless service expecting load balancing (you get all IPs; client must balance and handle failures).
- Not setting `publishNotReadyAddresses` for stateful clusters that need to discover peers before they're "ready".
- Assuming headless = no DNS (it has *more* DNS — per-pod records).

## What to watch (metrics)
- DNS record count vs desired replicas, stale pod IPs in DNS, stateful peer-discovery failures.

## 30-second interview answer
"A headless Service (`clusterIP: None`) skips the VIP/kube-proxy and returns individual pod IPs via CoreDNS, giving stable per-pod DNS for StatefulSets and peer discovery; I add `publishNotReadyAddresses` when nodes must find each other before becoming ready."
