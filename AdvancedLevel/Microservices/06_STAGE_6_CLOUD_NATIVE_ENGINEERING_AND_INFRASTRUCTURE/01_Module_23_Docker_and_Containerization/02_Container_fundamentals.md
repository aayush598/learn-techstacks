# Container fundamentals

> **Container fundamentals** · Module 23 — Docker and Containerization

## The idea in plain words
A container is an isolated process (or group of processes) packaged with everything it needs to run — code, runtime, libraries, config — sharing the host kernel but with its own view of the system.

## Why you care
Containers solve "works on my machine" by making the app plus its dependencies a single portable, immutable unit that behaves the same in dev, CI, and production.

## What a container provides
1. **Isolation:** namespaces give a private PID, network, mount, UTS, IPC, and user view.
2. **Resource control:** cgroups cap CPU, memory, I/O, and PIDs.
3. **Packaging:** an OCI image bundles root filesystem + metadata + entrypoint.
4. **Layers:** immutable stacked filesystem layers with a writable container layer on top.
5. **Lifecycle:** create → start → run → stop → remove; one primary process (PID 1).

## Picture the flow
```text
Dockerfile -> build -> OCI image (layers) -> run -> container (isolated process + cgroups)
   (same image runs identically in dev, CI, prod)
```

## A concrete example
`docker run -p 8080:8080 --memory=512m myapp:1.2` starts a container with its own filesystem, network port mapping, and a 512 MB memory cap.

## Common mistakes
- Running multiple unrelated services in one container (defeats isolation/scaling; use pods/orchestration).
- Treating the container's writable layer as durable storage (use volumes).
- Running as root with no resource limits.

## What to watch (metrics)
- Startup time, image size, memory/CPU utilization vs limits, container restart rate.

## 30-second interview answer
"A container is an isolated process packaged with its dependencies as an OCI image, using namespaces for isolation and cgroups for limits; it gives a portable, immutable unit that runs identically everywhere without a guest OS."
