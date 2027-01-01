# StatefulSets

> **StatefulSets** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
A StatefulSet manages pods with stable, ordered identities — predictable names, network hostnames, and per-pod persistent storage — for stateful applications like databases and caches.

## Why you care
Stateless Deployments treat all pods as interchangeable; stateful workloads need stable identity and storage so a restarted replica reattaches to its own data and peers can find it.

## What it guarantees
1. **Stable identity:** `name-0`, `name-1`, ... with corresponding stable DNS (`name-0.svc.namespace.svc`).
2. **Stable storage:** each pod gets its own PersistentVolumeClaim from `volumeClaimTemplates`, retained across restarts.
3. **Ordered deployment/termination:** pods created 0→N-1 and terminated N-1→0 (or `podManagementPolicy: Parallel`).
4. **Headless Service** (`clusterIP: None`) gives per-pod DNS records for peer discovery.
5. `persistentVolumeClaimRetentionPolicy` controls PVC deletion on scale-down/delete.

## Picture the flow
```text
Headless Service "db" -> DNS db-0.db, db-1.db, db-2.db
StatefulSet "db" -> Pod db-0 + PVC data-db-0 | db-1 + PVC data-db-1 | ...
   db-0 restarts -> same name, same DNS, same PVC reattached
```

## A concrete example
A 3-node Kafka or PostgreSQL cluster uses a StatefulSet + headless Service so `kafka-1.kafka` always resolves to the same replica with its own disk, enabling quorum and stable config.

## Common mistakes
- Using a Deployment for a DB (pods lose identity/storage on reschedule).
- Deleting a StatefulSet expecting data deletion (PVCs persist by default; clean up explicitly).
- Ordered startup slowing scale-out when `Parallel` is appropriate.

## What to watch (metrics)
- Ready replicas/ordinals, PVC binding status, pod restart identity stability, scale/termination duration.

## 30-second interview answer
"StatefulSets give pods stable names, stable DNS via a headless Service, ordered startup/teardown, and per-pod PVCs from volumeClaimTemplates — so stateful replicas reattach to their own storage and peers keep addressing them."
