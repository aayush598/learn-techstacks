# ConfigMaps

> **ConfigMaps** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
A ConfigMap stores non-sensitive configuration as key-value data or files and injects it into pods via environment variables, command args, or mounted volumes.

## Why you care
It decouples configuration from images so the same container runs across environments, and provides a Kubernetes-native way to deliver config files and env vars.

## Ways to consume
1. **Env vars:** `envFrom: configMapRef` or `valueFrom.configMapKeyRef` (read at container start).
2. **Volume mount:** keys become files in a directory; **updates propagate** to mounted files (eventually, via kubelet sync).
3. **SubPath mount:** single file — **does not auto-update**.
4. **Immutable:** `immutable: true` prevents edits (faster kubelet cache, safer).

## Picture the flow
```text
ConfigMap (app.properties) -> Pod: env vars (at startup) OR volume mount (live-updated files)
   app reads config -> reload or restart as needed
```

## A concrete example
A ConfigMap holds `LOG_LEVEL=info` and `nginx.conf`; the app gets `LOG_LEVEL` as an env var and mounts `nginx.conf` as a volume, reloading Nginx when the file changes.

## Common mistakes
- Putting passwords/keys in ConfigMaps (they're plaintext in etcd/API — use Secrets + encryption at rest).
- Expecting env vars to update live (they don't; only volume mounts refresh, and apps must reload).
- Large ConfigMaps (>1 MiB etcd limit) or missing `immutable` on static config.

## What to watch (metrics)
- ConfigMap size, volume sync latency, config-driven reload errors, drift between declared and live config.

## 30-second interview answer
"ConfigMaps deliver non-sensitive config as env vars or mounted files; env vars are fixed at start while volume mounts refresh (except subPath), so apps must reload to pick up changes. Never store secrets in them, and mark static config immutable."
