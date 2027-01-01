# Image layers

> **Image layers** · Module 23 — Docker and Containerization

## The idea in plain words
An image is built from stacked read-only filesystem layers, each produced by a Dockerfile instruction; layers are cached, shared between images, and overlaid with copy-on-write at container runtime.

## Why you care
Layer ordering determines build cache effectiveness, image size, and pull speed. Understanding copy-on-write explains why deleting a file in a later layer doesn't shrink the image and why writes have overhead.

## How layers work
1. Each instruction (`FROM`, `RUN`, `COPY`, `ADD`) produces a new layer = diff from the previous one.
2. Layers have unique content hashes and are **shared/deduplicated** across images.
3. At runtime, a union filesystem stacks layers; a container gets a writable top layer.
4. **Copy-on-write:** modifying a file from a lower layer copies it up into the writable layer first.
5. Deleting a file adds a whiteout marker in a new layer — the original data still exists in the lower layer.

## Picture the flow
```text
Layer 0: base OS       (shared)
Layer 1: apt packages  (shared)
Layer 2: COPY app.jar  (cacheable if deps unchanged)
Layer 3: writable container layer (copy-on-write)
```

## A concrete example
Putting `COPY package.json && npm ci` before `COPY .` keeps dependency layers cached across code edits, turning a 3-minute build into 10 seconds when only source changed.

## Common mistakes
- `RUN apt-get update` in one layer and `apt-get install` in another (cache invalidation + stale index).
- Installing then deleting secrets/temp files in separate layers (still present in lower layer).
- Putting frequently-changing files early (invalidates all downstream cache layers).

## What to watch (metrics)
- Layer count, cache hit rate, image size, pull time, whiteout/deleted-file bloat.

## 30-second interview answer
"Image layers are immutable, content-addressed diffs stacked via a union filesystem with copy-on-write; I order Dockerfiles from least- to most-frequently-changing to maximize cache hits, combine install+cleanup in one layer, and know that deleting in a later layer doesn't remove lower-layer data."
