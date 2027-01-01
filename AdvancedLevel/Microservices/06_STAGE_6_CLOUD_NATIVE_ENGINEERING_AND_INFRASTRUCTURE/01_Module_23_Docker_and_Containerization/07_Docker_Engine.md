# Docker Engine

> **Docker Engine** · Module 23 — Docker and Containerization

## The idea in plain words
Docker Engine is the core server-side runtime on a host — the daemon (`dockerd`) plus containerd/runc — that builds images and runs/manages containers through the Docker API.

## Why you care
It's the piece that actually executes your Dockerfile and containers. Knowing its responsibilities (and that Kubernetes now uses containerd directly) avoids confusion in operations and debugging.

## Responsibilities
1. **Image building & caching** via BuildKit (layers, cache, multi-stage).
2. **Container lifecycle:** create, start, stop, exec, logs, stats.
3. **Networking:** bridges, port publishing, networks, DNS between containers.
4. **Storage:** volumes, bind mounts, overlay2 filesystem.
5. **API/CLI:** REST API over Unix socket (`/var/run/docker.sock`) or TCP (TLS!).

## Picture the flow
```text
Docker CLI / SDK -> Docker Engine API -> dockerd -> BuildKit (build) | containerd -> runc (run)
```

## A concrete example
A CI runner calls `docker buildx build --push --platform linux/amd64,linux/arm64 .`, and Docker Engine (BuildKit) builds multi-arch layers and pushes a manifest list to the registry.

## Common mistakes
- Enabling TCP Docker API without TLS/auth (remote root takeover).
- Mounting `docker.sock` into containers for "Docker-in-Docker" without realizing it grants host root.
- Assuming `docker inspect`/`docker logs` work on a containerd-only K8s node (use `crictl`).

## What to watch (metrics)
- Engine/daemon uptime, build cache hit rate, image/container disk usage, socket permissions.

## 30-second interview answer
"Docker Engine is the host daemon + containerd/runc stack that builds images (via BuildKit) and manages container lifecycle, networking, and storage over a Docker API; because the socket is root-equivalent, it must never be exposed insecurely."
