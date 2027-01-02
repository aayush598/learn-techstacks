# Persistent Volumes

> **Storage** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
A PersistentVolume (PV) is a piece of storage in the cluster provisioned by an admin or dynamically via a StorageClass, with a lifecycle independent of any individual pod.

## Why you care
Stateful workloads need durable storage that outlives the pod that uses it — PV provides a cluster-wide inventory of available storage (NFS, cloud disks, iSCSI, cloud APIs) that pods can bind to via PersistentVolumeClaims.

## Key properties
1. **Volume modes:** `Filesystem` (mount as directory) or `Block` (raw block device).
2. **Access modes:** `ReadWriteOnce` (one node), `ReadOnlyMany`, `ReadWriteMany` (many nodes, shared storage).
3. **ReclaimPolicy:** `Retain` (keep volume), `Recycle` (rare, deprecated), `Delete` (delete cloud resource).
4. **Binding:** `static` (admin creates PVs) or `dynamic` (PVC requests StorageClass, provisioner auto-creates PV).
5. **PersistentVolumeClaim (PVC):** user requests storage; bound to a PV matching access mode and capacity.

## Picture the flow
```text
PVC request (StorageClass: gp3) -> provisioner creates PV (AWS EBS volume) -> PVC binds PV
   Pod mounts PVC -> volume appears at mount path with data from EBS
```

## A concrete example
A MySQL StatefulSet requests 10 GiB with `accessModes: ReadWriteOnce`, StorageClass `gp3`, and a PV bound to an AWS EBS volume; data persists if the MySQL pod restarts or moves to another node.

## Common mistakes
- Using `ReadWriteMany` with a volume type that doesn't support multi-node concurrent writes (corruption).
- Forgetting `reclaimPolicy: Retain` when deleting a PVC — data may be lost if the admin didn't set it.
- Mixing `Filesystem` and `Block` modes without understanding the app expects a filesystem.

## What to watch (metrics)
- PV provisioning latency, bound/unbound PVC count, storage consumption, reclaim operation success, I/O latency vs baseline.

## 30-second interview answer
"A PersistentVolume is cluster-admin provisioned storage with a lifecycle independent of pods; a PersistentVolumeClaim is the user's request that binds to a PV matching access mode and capacity, and I use dynamic provisioning via StorageClass for fastest on-demand volumes."
