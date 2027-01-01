# Build cache

> **Build cache** · Module 23 — Docker and Containerization

## The idea in plain words
Docker/BuildKit caches each layer's result keyed by the instruction and its inputs; if a step's inputs haven't changed, the cached layer is reused instead of re-running it.

## Why you care
A good cache turns 10-minute builds into seconds, speeding CI and developer loops. A poor layer order invalidates the whole cache on every code edit.

## How caching works
1. Each instruction is compared against the cache using its command + the files it depends on (BuildKit tracks exact file contents).
2. A cache miss invalidates **that layer and every layer after it**.
3. Once a layer misses, subsequent identical instructions still miss.
4. BuildKit supports `--mount=type=cache` (e.g. npm/pip/Maven caches) and remote/registries cache export (`--cache-from`/`--cache-to`).
5. `ARG`/`ENV` values participate in the cache key.

## Picture the flow
```text
COPY package*.json -> RUN npm ci     (cached while deps unchanged)
COPY .             -> RUN npm build  (only these re-run on source edit)
   BuildKit cache mount keeps ~/.npm across builds without baking into layers
```

## A concrete example
Ordering `COPY package-lock.json` + `npm ci` before `COPY .` means editing `server.js` reuses the `npm ci` layer; with BuildKit `--mount=type=cache,target=/root/.npm`, package downloads are cached too.

## Common mistakes
- `COPY . .` before dependency install (every code edit invalidates dependency install).
- `RUN apt-get update` in a separate earlier layer from `apt-get install` (stale/always-miss).
- Expecting cache to persist in CI with no `--cache-from` remote cache or BuildKit cache mount.

## What to watch (metrics)
- Cache hit rate, build duration trend, remote cache export/import success, layer invalidation causes.

## 30-second interview answer
"Layer cache reuses a step when its inputs are unchanged, but a miss invalidates all later layers — so I order Dockerfiles from stable to volatile (deps before code), use BuildKit cache mounts for package managers, and export remote cache in CI."
