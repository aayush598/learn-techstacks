# Union filesystems

> **Union filesystems** · Module 23 — Docker and Containerization

## The idea in plain words
A union (unionfs/overlay) filesystem stacks multiple read-only image layers plus a writable container layer into one coherent directory view, using copy-on-write so layers are shared and containers stay isolated.

## Why you care
OverlayFS is why containers start instantly and share base layers across hundreds of containers without duplicating gigabytes — and why writes behave the way they do.

## How OverlayFS works
1. **lowerdir:** one or more read-only image layers.
2. **upperdir:** the container's writable layer.
3. **merged:** the unified view the container sees.
4. **Copy-up (copy-on-write):** writing to a lower-layer file copies it into upperdir first, then modifies it.
5. **Whiteout:** deleting a lower-layer file creates a special marker in upperdir hiding it.

## Storage drivers
- **overlay2:** default on modern Docker/Kubernetes (fast, efficient).
- Older: `aufs`, `devicemapper`, `btrfs`, `zfs` (zfs/btrfs offer snapshots/compression).

## Picture the flow
```text
merged view = upperdir (writable) + lowerdir2 + lowerdir1 (read-only)
   write to file in lowerdir1 -> copy-up to upperdir -> modify there
   delete -> whiteout in upperdir (lower data still exists)
```

## A concrete example
500 containers from the same `node:20` image share one base layer on disk; each writes logs only to its own upperdir, so total disk ≈ one base image + small deltas.

## Common mistakes
- Writing lots of data inside a container's upperdir (grows the writable layer; use volumes for persistent/large data).
- Assuming deleting a secret file in a later layer purges it from the image.
- Using an unsupported storage driver on a host filesystem.

## What to watch (metrics)
- Writable-layer disk growth, container disk usage, copy-up overhead on write-heavy workloads, storage-driver health.

## 30-second interview answer
"OverlayFS unions read-only image lowerdirs with a writable upperdir via copy-on-write and whiteouts, letting containers share base layers and start fast; I keep heavy/persistent writes on volumes to avoid bloating the container layer."
