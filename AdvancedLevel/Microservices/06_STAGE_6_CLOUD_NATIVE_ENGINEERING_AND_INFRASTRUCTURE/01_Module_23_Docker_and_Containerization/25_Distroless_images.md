# Distroless images

> **Distroless images** · Module 23 — Docker and Containerization

## The idea in plain words
Distroless images is a containerization concept that explains how application packages run consistently across environments. At senior level, you treat it as an isolation, supply-chain, and operations primitive—not just a developer convenience.

## Why you care (senior lens)
In production, container issues show up as image bloat, slow startup, secret leaks, noisy-neighbor resource fights, and insecure runtime defaults. Understanding distroless images helps you ship smaller, safer, faster, debuggable workloads.

## How it works, step by step
1. Define the workload contract for distroless images: image, process, env vars, ports, volumes, health checks.
2. Build/package artifacts for distroless images reproducibly (pinned base image, deterministic layers, minimal runtime).
3. Runtime uses Linux primitives for distroless images (namespaces/cgroups/filesystems/capabilities) to isolate and limit process.
4. Networking/storage for distroless images are attached explicitly; secrets/config injected at runtime, not baked into images.
5. Observe distroless images startup, health, resource usage, and logs; enforce policies (non-root, read-only FS, limits).
6. For distroless images incidents, debug by layer: build -> image -> runtime -> kernel resource -> network/storage.

## Picture the flow
```mermaid
flowchart TD
  Nb5cb7ccb00["Dockerfile / image spec"]
  N8cfac4a269["build layers (distroless images concern)"]
  N1c2f7f5e11["push to registry (scan/sign)"]
  N681e0151e4["runtime pulls image"]
  Nbdaf9d5a23["create container: namespaces + cgroups + mount + network"]
  Na96315552a["process runs with limits/healthchecks"]
  Nafc5359049["logs/metrics/events for debugging"]
  Nb5cb7ccb00 --> N8cfac4a269
  N8cfac4a269 --> N1c2f7f5e11
  N1c2f7f5e11 --> N681e0151e4
  N681e0151e4 --> Nbdaf9d5a23
  Nbdaf9d5a23 --> Na96315552a
  Na96315552a --> Nafc5359049
```

## A concrete example
A service image was 2GB and started in 90s. By applying distroless images best practices (smaller base, layer ordering, no build tools in runtime, explicit healthcheck, resource limits), image dropped to 200MB and startup to 8s. A later incident was debugged by checking container limits and OOM events instead of guessing app code.

## Design decisions and trade-offs
- Convenience vs security for distroless images: fast defaults often run too privileged.
- Image size vs debuggability: minimal images are safer but need good observability/tools strategy (distroless images context).
- Immutability vs runtime flexibility: immutable images are reproducible; runtime config must be injected cleanly (distroless images context).
- Density vs isolation: higher container density saves cost but increases noisy-neighbor risk (distroless images context).

## Common mistakes (and how to avoid them)
- Running distroless images as root and giving excessive capabilities.
- Baking secrets into images or ENV for distroless images.
- No healthcheck/readiness signal for distroless images; broken containers receive traffic.
- No CPU/memory limits for distroless images; one container starves or OOMs node.
- Using `latest` tags for distroless images; deployments become non-reproducible.
- Ignoring image scanning/signing and supply-chain provenance for distroless images.

## Production checklist
- Non-root user, minimal capabilities, read-only filesystem where possible.
- Pinned base image, SBOM/scan, and signed/provenance-tracked image.
- Resource requests/limits and health/readiness probes defined.
- Logs/metrics/traces emitted to stdout/collector.
- Runbook for image pull failures, OOMKilled, crash loops, and registry outages.

## What to watch (metrics)
- Container restart count, OOMKilled events, crash-loop rate.
- CPU throttling, memory RSS/working set, disk I/O.
- Image pull time/failures, startup latency, readiness time.
- Vulnerability/severity counts in image scans.

## Senior-level interview answer
"Distroless images is part of the container execution model. I explain it from build to runtime: what the artifact contains, how the kernel isolates/limits it, and what can fail in production. Senior engineers care about secure defaults, reproducible images, resource limits, and fast debugging when containers fail."

## Quick self-check
- Can I explain distroless images from image build to runtime process?
- Do I know the secure default settings (user, caps, FS, secrets)?
- What are the top 3 failure modes and how do I detect them?
- Can I reduce image size/startup time without breaking debuggability?
