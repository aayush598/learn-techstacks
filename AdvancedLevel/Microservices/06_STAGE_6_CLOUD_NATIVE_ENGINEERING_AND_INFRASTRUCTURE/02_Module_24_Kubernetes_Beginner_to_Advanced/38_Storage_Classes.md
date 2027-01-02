# Storage Classes

> **Storage** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
A StorageClass defines the "type" of storage available in the cluster — provisioner, parameters, reclaim policy, and default settings — so that PersistentVolumeClaims can dynamically request a specific class of storage without needing to know underlying details.

## Why you care
Different workloads have different storage needs: a database needs fast low-latency SSD with replication, a cache needs large throughput, and temporary workloads need short-lived ephemeral storage. StorageClass lets you tag and select the right class.

## Key properties
1. **Provisioner:** who creates PVs (e.g. `kubernetes.io/aws-ebs`, `pd.csi.storage.gke.io`, `hostPath` for dev).
2. **Parameters:** cloud-specific (volume type, zone, encryption, iops/throughput), or `fsType` (ext4, xfs).
3. **ReclaimPolicy:** inherited unless overridden on a PV.
4. **VolumeBindingMode:** `Immediate` (default) or `WaitForFirstConsumer` (delays binding until a pod schedules, enabling per-pod placement).
5. **Allowed topologies:** node labels for zone/region-aware provisioning.

## Picture the flow
```text
PVC (storageClassName: gp3) -> StorageClass finds provisioner -> creates PV -> binds PVC
   PVC (volumeBindingMode: WaitForFirstConsumer) -> delays binding until pod scheduled in zone A
```

## A concrete example
Default StorageClass `gp3` (AWS EBS, 500 IOPS, 125 MB/s) for most workloads; a special class `fast-ssd` with `volumeBindingMode: WaitForFirstConsumer` and parameters `zone: us-east-1a` for a latency-sensitive database that must land in that AZ.

## Common mistakes
- Using `Immediate` binding without considering cluster-wide latency; `WaitForFirstConsumer` can cause pods to Pending if no matching node/storage exists.
- Forgetting `reclaimPolicy` on the StorageClass, leading to unexpected `Delete` on PVC removal.
- No `volumeBindingMode` awareness when multi-zone deploying; pods may end up in wrong zone.

## What to watch (metrics)
- Provisioning latency, PV creation rate, StorageClass default usage, volumeBindingMode choices, cross-zone provisioning errors.

## 30-second interview answer
"A StorageClass defines the provisioner, parameters, and defaults for dynamic PV creation; I use `WaitForFirstConsumer` for stateful workloads that need zone-specific placement, and `Immediate` for general-purpose workloads, always setting an explicit `reclaimPolicy`."
