# Volume provisioning

> **Storage** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
Volume provisioning is the automatic creation of a PersistentVolume in response to a PersistentVolumeClaim, using a StorageClass and its provisioner — so the user just requests storage and gets it without manual PV creation.

## Why you care
It eliminates the admin step of pre-creating PVs and lets developers ask for storage by size/access mode/StorageClass name, accelerating development and self-service.

## How it works
1. Admin creates a StorageClass with a `provisioner` and optional `parameters`.
2. When a PVC is created requesting that `storageClassName`, the volume controller watches and either:
   - Finds an existing pre-provisioned PV that matches (static provisioning), or
   - Calls the provisioner's `CreateVolume` API (dynamic provisioning).
3. The new PV is bound to the PVC; the PVC is now bound and ready.
4. If no matching static PV exists and no default StorageClass is configured, the PVC remains `Pending`.

## Picture the flow
```text
PVC request (storageClassName: gp3) -> volume controller watches -> provisioner.CreateVolume -> new PV bound to PVC
```

## A concrete example
A developer creates a PVC with `storageClassName: standard` and `resources.requests.storage: 10Gi`; the default StorageClass provisions a 10 GiB cloud disk (AWS EBS, GCP Persistent Disk, Azure Disk) and binds it automatically.

## Common mistakes
- No default StorageClass configured, so PVCs without an explicit `storageClassName` stay `Pending`.
- Choosing a StorageClass without matching `reclaimPolicy` or `volumeBindingMode` for the workload's zone/ HA needs.
- Assuming all StorageClasses support `Resize` online; some require manual steps or specific cloud features.

## What to watch (metrics)
- PVC bind success/failure rate, provisioning latency, StorageClass default usage, resize success/failure, PVC Pending count.

## 30-second interview answer
"Volume provisioning automatically creates a PV when a PVC requests storage via a StorageClass and provisioner; I configure a default StorageClass so devs can just declare size and access mode, and I verify that the chosen class supports the needed `reclaimPolicy` and `volumeBindingMode`."
