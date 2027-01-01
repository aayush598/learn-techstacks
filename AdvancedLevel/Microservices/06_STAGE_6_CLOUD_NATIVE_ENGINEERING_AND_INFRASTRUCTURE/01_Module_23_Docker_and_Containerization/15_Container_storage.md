# Container storage

> **Container storage** · Module 23 — Docker and Containerization

## The idea in plain words
Container storage combines the immutable layered image plus a writable container layer, with volumes or bind mounts for data that must persist beyond the container or be shared with the host.

## Why you care
The container's writable layer is ephemeral and slower — losing it when the container is removed loses data. Choosing the right storage (volume vs bind mount vs tmpfs) is critical for databases, uploads, and caches.

## Storage options
1. **Writable layer:** default; tied to container lifetime; copy-on-write overhead; deleted with container.
2. **Volumes:** managed by Docker (`/var/lib/docker/volumes`), decoupled from container lifecycle, best for persistent app data.
3. **Bind mounts:** host path mounted into container; couples to host layout (useful for dev/config).
4. **tmpfs:** in-memory, host-only, no persistence (secrets, scratch).

## Picture the flow
```text
Container = [read-only image layers] + [writable layer (ephemeral)]
   + optional [volume / bind mount / tmpfs] -> persists beyond container
```

## A concrete example
A Postgres container mounts `-v pgdata:/var/lib/postgresql/data`; removing and recreating the container keeps the database intact in the named volume.

## Common mistakes
- Storing DB data or uploads in the container's writable layer (lost on recreate, bloated image layer).
- Bind-mounting host paths in production (portability/permission issues).
- Assuming volumes are backed up or encrypted automatically (they're not; handle explicitly).

## What to watch (metrics)
- Volume usage/growth, I/O throughput vs overlay, backup success, orphaned volume count.

## 30-second interview answer
"Containers layer a writable copy-on-write layer over immutable image layers; for persistent data I use named volumes (or bind mounts in dev, tmpfs for scratch), never the container's ephemeral layer, and manage backup/encryption explicitly."
