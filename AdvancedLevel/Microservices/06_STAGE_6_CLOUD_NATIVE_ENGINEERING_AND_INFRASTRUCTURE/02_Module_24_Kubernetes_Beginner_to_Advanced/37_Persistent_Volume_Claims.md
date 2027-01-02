# Persistent Volume Claims

> **Storage** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
A PersistentVolumeClaim (PVC) is a user's request for storage: it specifies desired capacity, access mode, and storage class, and Kubernetes binds it to a matching PersistentVolume.

## Why you care
Developers don't need to know which cloud provider or static PV exists — they just ask for "2 GiB, ReadWriteOnce" and Kubernetes finds (or creates) the right volume.

## How it works
1. PVC declares `resources.requests.storage`, `accessModes`, and optionally `storageClassName`.
2. The cluster's volume controller watches for new PVCs and finds a matching PV (static) or invokes the provisioner (dynamic).
3. On bind, the volume is ready to mount into pods in the same namespace.
4. If no matching PV exists and a default StorageClass is configured, the provisioner auto-creates one.
5. Reclaiming: when the PVC is deleted, the ReclaimPolicy (Retain/Delete) decides what happens to the underlying volume.

## Picture the flow
```text
PVC (2 GiB, RWX, gp3) -> StorageClass gp3 provisioner -> auto PV created -> PVC bound -> Pod mounts PVC
```

## A concrete example
A developer writes `apiVersion: v1, kind: PersistentVolumeClaim, spec: { resources: { requests: { storage: "5Gi" } }, accessModes: [ "ReadWriteOnce" ], storageClassName: "standard" }`; Kubernetes provisions a 5 GiB EBS volume (or equivalent in another cloud) and binds it.

## Common mistakes
- Requesting a larger size than the underlying storage can provide (provisioner error).
- No `reclaimPolicy` set, defaulting to `Delete` and losing data if the PVC is deleted inadvertently.
- Forgetting that PVCs are namespace-scoped and can only bind PVs in the same namespace (unless using `volumeNamespace`).

## What to watch (metrics)
- PVC bind success/failure rate, provisioning latency, storage growth, reclaimPolicy behavior, PVC delete vs data retention.

## 30-second interview answer
"A PVC is a user's storage request (size + access mode + StorageClass) that binds to a matching PV; I use dynamic provisioning with a default StorageClass so devs just declare size and access mode, and I set `reclaimPolicy` consciously to avoid accidental data loss."
