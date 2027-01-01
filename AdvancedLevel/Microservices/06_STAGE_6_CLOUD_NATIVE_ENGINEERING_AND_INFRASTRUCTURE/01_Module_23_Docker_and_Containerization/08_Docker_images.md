# Docker images

> **Docker images** · Module 23 — Docker and Containerization

## The idea in plain words
A Docker image is an immutable, layered template containing the filesystem, runtime, libraries, and metadata (entrypoint, env, user, ports) used to create containers.

## Why you care
Images are the unit of packaging and distribution. Their size, layering, tags, and reproducibility directly affect deploy speed, security surface, and "works on my machine" reliability.

## Key properties
1. **Layered & immutable:** each Dockerfile instruction creates a read-only layer; containers add a thin writable layer.
2. **Content-addressed:** identified by digest (`sha256:...`, immutable); tags (`app:1.2`, `latest`) are mutable pointers.
3. **Manifest & config:** OCI manifest lists layers + config (cmd, env, architecture, OS).
4. **Base image:** starting point (`scratch`, `alpine`, `distroless`, `ubuntu`).
5. **Distribution:** push/pull via registries with deduplicated layer transfer.

## Picture the flow
```text
FROM base (layer 1) -> RUN/CCOPY (layers 2..n) -> image (digest) -> tag -> registry
   docker run image:tag -> container (image layers + writable layer)
```

## A concrete example
`myapp@sha256:ab12...` pins an exact immutable image; Kubernetes deployments should use digests (or immutable tags) so a re-pushed tag can't silently change what runs.

## Common mistakes
- Using mutable `:latest` in production (non-reproducible deploys, surprise changes).
- Large base images with shells/package managers (bigger attack surface, slower pulls).
- Baking secrets or env-specific config into image layers (visible in image history/layers).

## What to watch (metrics)
- Image size, pull time, layer count, digest pinning %, vulnerability count per image.

## 30-second interview answer
"An OCI/Docker image is an immutable stack of content-addressed layers plus config (entrypoint, env, user), distributed via registries and used to instantiate containers. I pin by digest, minimize base layers, and never bake secrets into them."
