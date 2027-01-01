# Bind mounts

> **Bind mounts** · Module 23 — Docker and Containerization

## The idea in plain words
A bind mount maps a specific host file or directory directly into a container path, so both host and container see the same live files.

## Why you care
Bind mounts are great for local development (live code reload, injecting config/secrets) but couple the container to host filesystem layout and permissions — risky in production.

## How it works
1. `-v /host/path:/container/path` or `--mount type=bind,source=/host/path,target=/container/path`.
2. Changes on host appear immediately in container (and vice versa) — no copy-on-write layer.
3. Host UID/GID permissions apply inside the container (common source of permission errors).
4. Supports read-only (`:ro`) for config/secrets; can mount single files.

## Picture the flow
```text
Host /home/dev/app --bind mount--> /app in container
   edit on host -> instantly visible in container (live reload)
```

## A concrete example
`docker run -v "$PWD:/app" -w /app -p 3000:3000 node:20 npm run dev` live-reloads as you edit files on the host.

## Common mistakes
- Using host-specific paths in production images (breaks portability; prefer volumes).
- UID/GID mismatch causing "permission denied" (align user IDs or use volumes).
- Mounting sensitive host directories (`/`, `/var/run/docker.sock`) — major security risk if writable.

## What to watch (metrics)
- Permission errors, host path availability, accidental writes outside intended dir, security audit of mount sources.

## 30-second interview answer
"Bind mounts map a host path straight into a container for live sync — ideal in dev and for read-only config — but they couple to host layout/UIDs, so I prefer volumes for persistent data in production and keep any bind mount read-only where possible."
