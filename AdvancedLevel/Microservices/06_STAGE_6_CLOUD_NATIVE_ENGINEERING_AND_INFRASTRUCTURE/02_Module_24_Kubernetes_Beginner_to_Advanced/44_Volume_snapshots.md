# Volume snapshots

> **Storage** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
A VolumeSnapshot captures the state of a PersistentVolume at a point in time, producing a new volume (or PV) from that snapshot — useful for backups, cloning, or rollback.

## Why you care
You can clone a database volume instantly, roll back to a pre‑mistake state, or create a backup without quiescing the application (snapshot is usually crash‑consistent at the storage level).

## How it works
1. **Snapshot API:** `SnapshotClass` defines the driver and parameters; a `VolumeSnapshot` resource is created targeting a PVC.
2. **Driver support:** the CSI driver must support snapshots; the snapshot is stored in the same backend (cloud snapshot, EBS snapshot, etc.).
3. **Cloning:** from a snapshot you can create a new PVC/volume (exact copy of the data at snapshot time).
4. **Retention:** snapshots can be expired or kept; the underlying storage may have its own retention policy.

## Picture the flow
```text
VolumeSnapshot (from PVC mysql-pvc) -> CSI driver snapshot -> new PVC (mysql-pvc-clone) with same data
```

## A concrete example
Taking a snapshot of a 50 GiB MySQL PVC before applying a schema migration; if the migration fails, restore the PVC from the snapshot in seconds.

## Common mistakes
- Assuming snapshots are application‑consistent (they're usually crash‑consistent; apps with write‑ahead logs may need a brief freeze).
- Not testing restore before relying on snapshots for disaster recovery.
- Snapshot storage cost accumulating; snapshots share underlying data, so many snapshots can grow backend storage.

## What to watch (metrics)
- Snapshot creation latency, restore time, snapshot storage growth, CSI driver snapshot support, PVC bind after restore.

## 30-second interview answer
"A VolumeSnapshot captures a PV's state at a point in time, producing a new volume from that snapshot; I use it for pre‑change backups and cloning, confirm the CSI driver supports snapshots, and account for backend storage growth."
