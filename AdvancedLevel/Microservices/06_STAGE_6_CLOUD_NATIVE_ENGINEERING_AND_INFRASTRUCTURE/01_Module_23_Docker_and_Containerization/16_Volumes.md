# Volumes

> **Volumes** · Module 23 — Docker and Containerization

## The idea in plain words
A Docker volume is Docker-managed persistent storage outside the container's writable layer, mounted into a container so data survives container removal and can be shared/reused.

## Why you care
Volumes are the correct place for stateful data (databases, generated files) and are portable across hosts/platforms, unlike bind mounts tied to a specific host path.

## Key properties
1. **Lifecycle independent of container:** `docker rm` doesn't delete the volume (clean up explicitly with `docker volume prune`).
2. **Named or anonymous:** `-v mydata:/data` or `--mount type=volume,source=mydata,target=/data`.
3. **Drivers:** `local` (host dir) or plugins for network/cloud storage (EBS, NFS, Ceph).
4. **Sharing:** multiple containers can mount the same volume (with concurrency caveats).
5. **Pre-population:** mounting a fresh volume into a path copies existing image contents there.

## Picture the flow
```text
Image layers (read-only) -> Container --mount--> Volume (host/cloud, persists after container removed)
```

## A concrete example
`docker run -d --name db -v pgdata:/var/lib/postgresql/data postgres:16` persists DB files in `pgdata` even when the container is recreated for an upgrade.

## Common mistakes
- Forgetting volumes aren't automatically backed up or encrypted at rest.
- Multiple writers to one volume without application-level locking (corruption).
- Leaving orphaned volumes consuming disk after `docker compose down` (use `-v` consciously).

## What to watch (metrics)
- Volume disk usage, I/O latency, backup/restore success, orphaned volumes.

## 30-second interview answer
"Volumes are Docker-managed storage decoupled from container lifecycle, ideal for persistent state and portable across environments; I use named volumes with explicit backup/encryption and avoid multi-writer sharing without locking."
