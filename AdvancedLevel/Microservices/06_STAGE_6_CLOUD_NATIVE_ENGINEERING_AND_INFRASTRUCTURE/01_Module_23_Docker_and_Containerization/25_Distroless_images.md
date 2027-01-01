# Distroless images

> **Distroless images** · Module 23 — Docker and Containerization

## The idea in plain words
A distroless image contains only your application, its runtime, and minimal required libraries — no shell, package manager, or OS utilities — minimizing size and attack surface.

## Why you care
Removing the shell and package manager sharply reduces CVEs and makes container escape harder; smaller images pull faster and have a simpler software supply chain.

## What's inside / out
- **In:** app binary/JAR, runtime (glibc/musl, ca-certificates, tzdata if needed), non-root user.
- **Out:** `/bin/sh`, `bash`, `apt`/`apk`, `curl`, `wget`, `vim`, package lists.
- **Variants:** `gcr.io/distroless/static` (Go/Rust static), `distroless/java`, `distroless/nodejs`, `distroless/python3`, `:nonroot`, `:debug` (adds busybox shell for troubleshooting).
- **Alternatives:** `scratch` (completely empty), `alpine` (small but has apk/shell).

## Picture the flow
```text
Builder stage (full toolchain) --COPY artifact--> distroless/static:nonroot (app + libs only)
   ~2 MB base, no shell, no package manager -> fewer CVEs, faster pulls
```

## A concrete example
A Go service ships in `gcr.io/distroless/static:nonroot` (~2 MB) with a static binary; debugging uses an ephemeral `kubectl debug` container rather than a shell inside the image.

## Common mistakes
- Needing `curl`/shell for init scripts or debugging inside the container (use multi-stage + debug variants/ephemeral containers).
- Missing CA certificates or timezone data → TLS/time errors at runtime.
- Dynamic-linked binary copied into `static` base (fails with missing shared libs; match base to linking).

## What to watch (metrics)
- Image size, CVE count, startup/pull time, runtime errors from missing libs/certs.

## 30-second interview answer
"Distroless images ship only the app, runtime, and essential libraries — no shell or package manager — cutting CVEs and pull time; I match the distroless variant to the runtime/linking, include CA certs, and debug with ephemeral containers or a `:debug` variant."
