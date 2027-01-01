# Dockerfile

> **Dockerfile** · Module 23 — Docker and Containerization

## The idea in plain words
A Dockerfile is a declarative recipe of instructions that builds an image layer by layer — specifying the base image, dependencies, code, config, and how the container starts.

## Why you care
It's the reproducible source of truth for your runtime environment. A well-written Dockerfile is small, fast to build, secure, and deterministic.

## Common instructions
| Instruction | Purpose |
|-------------|---------|
| `FROM` | Base image (use pinned version/digest) |
| `WORKDIR` | Working directory |
| `COPY` / `ADD` | Copy files (`COPY` preferred; `ADD` has URL/tar magic) |
| `RUN` | Execute build command, creates a layer |
| `ENV` | Environment variables |
| `ARG` | Build-time variables (not persisted in image) |
| `EXPOSE` | Document port (doesn't publish it) |
| `USER` | Switch to non-root user |
| `CMD` | Default command/args (overridable) |
| `ENTRYPOINT` | Main executable (`CMD` supplies default args) |
| `HEALTHCHECK` | Container health probe |

## Picture the flow
```text
FROM pinned base -> install deps -> COPY source -> build -> USER nonroot -> ENTRYPOINT
   docker build -> layered image -> docker run
```

## A concrete example
```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY . .
USER node
EXPOSE 8080
CMD ["node", "server.js"]
```
Dependencies are copied first for cache reuse, and it runs as non-root `node`.

## Common mistakes
- Using `FROM latest` or unpinned tags (non-reproducible builds).
- Running as root (no `USER`), leaking `ARG`/secrets into `ENV` or layers.
- Using shell-form `CMD`/`ENTRYPOINT` (no clean signal handling as PID 1 → use exec form + `tini`/`--init`).
- Putting `COPY . .` before dependency install (kills build cache).

## What to watch (metrics)
- Build time, image size, cache hit rate, non-root user enforced, vulnerability scan results.

## 30-second interview answer
"A Dockerfile defines layered image build steps — pinned `FROM`, cache-friendly dependency copy/install, `COPY` code, non-root `USER`, exec-form `ENTRYPOINT`/`CMD`. I optimize instruction order for cache, avoid baking secrets, and ensure PID 1 handles signals."
