# Stateful workloads

> **Storage** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
Stateful workloads are applications that maintain state (data, identity, ordering) across pod restarts and reschedules, requiring stable network identity and persistent storage — typically managed by StatefulSets.

## Why you care
Stateless Deployments scale horizontally without regard to which pod handles which request; stateful workloads need ordered deployment, per-pod storage, and consistent peer addressing (databases, caches, message queues).

## How StatefulSets differ from Deployments
1. **Stable pod names:** `name-0`, `name-1`, ... with DNS `name-N.namespace.svc.cluster.local`.
2. **Stable storage:** `volumeClaimTemplates` give each pod its own PVC, retained across restarts.
3. **Ordered creation/termination:** `podManagementPolicy: OrderedReady` creates 0→N-1 and terminates N-1→0; `Parallel` creates/terminates simultaneously.
4. **Headless Service** (`clusterIP: None`) gives per-pod DNS records for peer discovery.
5. `persistentVolumeClaimRetentionPolicy` controls PVC deletion on StatefulSet scale-down or deletion.

## Picture the flow
```text
StatefulSet db with 3 replicas -> Pod db-0 + PVC data-db-0 | db-1 + PVC data-db-1 | db-2 + PVC data-db-2
   Headless Service db -> DNS db-0.db, db-1.db, db-2.db -> each pod's IP
```

## A concrete example
A 3-node PostgreSQL cluster uses a StatefulSet + headless Service so each replica has its own disk, stable hostname, and can form a replication quorum using per-pod DNS addresses.

## Common mistakes
- Using a Deployment for a DB (pods lose identity/storage on reschedule).
- Deleting a StatefulSet expecting data deletion (PVCs persist; clean up explicitly).
- Not setting `podManagementPolicy` and getting simultaneous creation (can cause split-brain in DB clusters).

## What to watch (metrics)
- Replica readiness ordinals, PVC binding status per ordinal, pod restart identity stability, scale/termination duration, quorum health for DB clusters.

## 30-second interview answer
"StatefulSets give pods stable names, stable DNS via a headless Service, ordered startup/teardown, and per-pod PVCs from volumeClaimTemplates — so stateful replicas reattach to their own storage and peers keep addressing them via stable names."
