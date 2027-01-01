# Container optimization

> **Container optimization** · Module 23 — Docker and Containerization

## The idea in plain words
Container optimization reduces image size, build time, pull time, startup time, and resource usage — making deploys faster, denser, and cheaper without sacrificing security or debuggability.

## Optimization levers
1. **Minimal base:** distroless/scratch/alpine; pin by digest.
2. **Multi-stage builds:** leave build tools behind; copy only artifacts.
3. **Layer/cache order:** stable → volatile (deps before code), `.dockerignore`, combine install+cleanup in one `RUN`.
4. **Slim deps:** `--omit=dev`/production-only packages, prune caches, avoid unnecessary packages.
5. **Fast startup:** lazy init, avoid heavy boot work, precompile/JIT warm-up, readiness after warm.
6. **Right-sized limits:** CPU/memory tuned to real usage, non-root, read-only rootfs.
7. **Distribution:** registry replication/pull-through caches, deduplicated layers.

## Picture the flow
```text
.dockerignore + pinned minimal base + multi-stage + cache order + slim deps
   -> small image (MBs) -> fast build/pull/start -> lower cost & attack surface
```

## A concrete example
Adding `.dockerignore` (excluding `node_modules`, `.git`, tests), switching to multi-stage `node:20-alpine` → `distroless/nodejs:nonroot`, and ordering deps first cuts a 1.2 GB image to 120 MB and build time from 6 min to 40 s.

## Common mistakes
- Missing `.dockerignore` (copying host `node_modules`/secrets into build context → cache misses and bloat).
- Over-optimizing size at the cost of debuggability or missing runtime libs/certs.
- Ignoring startup time and resource limits while only shrinking the image.

## What to watch (metrics)
- Image size, build time/cache hit rate, pull & startup time, CPU/memory utilization vs limits, CVE count.

## 30-second interview answer
"I optimize end to end: `.dockerignore`, pinned minimal base + multi-stage, cache-friendly layer order, production-only deps, fast startup, and right-sized limits — tracking image size, build/pull/start time, and CVEs rather than size alone."
