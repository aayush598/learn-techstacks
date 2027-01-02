# CSI

> **Storage** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
CSI (Container Storage Interface) is the standard that lets Kubernetes storage vendors plug in their drivers so the cluster can provision, attach, mount, and manage external storage systems (cloud disks, NAS, S3, etc.) using a uniform API.

## Why you care
Before CSI, storage was tightly coupled to kubelet; now any vendor can implement the CSI spec, and Kubernetes can manage storage from any cloud or on-prem provider without recompiling.

## CSI operations (lifecycle)
1. **NodePublish/UnpublishVolume:** attach (connect storage to node) and mount (make visible at path) for a pod.
2. **NodeExpandVolume:** resize the volume online (if supported).
3. **Create/DeleteVolume:** provision/deprovision the storage asset.
4. **ValidateVolume:** pre-flight checks before attachment.

## CSI drivers
- **Cloud native:** AWS EBS CSI, GCP PD CSI, Azure Disk CSI.
- **On-prem / enterprise:** NetApp Trident, Portworx, Rook Ceph, OpenEBS.
- **Object storage:** Rook Ceph RGW, Embowl for S3.

## Picture the flow
```text
PVC (storageClassName: csi-driver) -> kubelet sends NodeExpand/NodePublish to CSI driver
   -> driver attaches volume to node, mounts at pod path -> data accessible inside container
```

## A concrete example
The AWS EBS CSI driver creates an EBS volume on demand, attaches it to the node running the pod, and mounts it at the specified path; `kubectl resize pvc data-claim --size=20Gi` triggers NodeExpandVolume and the volume expands online.

## Common mistakes
- CSI driver not supporting the desired `volumeBindingMode` or `reclaimPolicy`.
- Forgetting `fsType` in StorageClass parameters; mount fails if the filesystem isn't created.
- Using a CSI driver without testing online resizing; some clouds need a reboot or manual steps.

## What to watch (metrics)
- CSI driver health/status, volume attach latency, NodeExpand success/failure, provisioning errors, I/O performance vs claimed throughput.

## 30-second interview answer
"CSI is the standard API that lets Kubernetes provision storage from any vendor driver; I choose a CSI driver matching the cloud (AWS EBS, GCP PD, Azure Disk) or on-prem (NetApp Trident, Ceph), and use `NodeExpandVolume` for online resizing."
