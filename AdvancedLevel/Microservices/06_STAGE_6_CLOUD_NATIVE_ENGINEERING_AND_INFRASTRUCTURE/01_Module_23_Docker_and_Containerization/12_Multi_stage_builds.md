# Multi-stage builds

> **Multi-stage builds** · Module 23 — Docker and Containerization

## The idea in plain words
A multi-stage Dockerfile uses multiple `FROM` stages: a heavy build stage compiles the app, and a minimal final stage copies only the built artifact — no compilers, SDKs, or build secrets in the runtime image.

## Why you care
It dramatically shrinks image size and attack surface (often 10× smaller), speeds pulls/deploys, and keeps build-time tools/secrets out of production images.

## How it works, step by step
1. **Builder stage:** `FROM golang:1.22 AS build` — install deps, compile static binary.
2. **Final stage:** `FROM scratch` or `distroless/static` — `COPY --from=build /out/app /app`.
3. Only the final stage is tagged/shipped; builder layers are discarded.
4. Optionally add a `USER nonroot` and `ENTRYPOINT` in the final stage.

## Picture the flow
```text
[Stage build: golang:1.22 + source + toolchain] --COPY --from=build--> [Stage final: scratch + /app]
   (compiler, source, build secrets left behind; final image ~10 MB)
```

## A concrete example
A Go service builds in `golang:1.22` (≈800 MB) and ships a static binary in `gcr.io/distroless/static` (≈2 MB base), giving a ~15 MB final image with no shell.

## Common mistakes
- Copying the entire builder filesystem instead of just the artifact (defeats the point).
- Forgetting static linking/correct libc when copying to `scratch`/distroless (runtime "no such file" errors).
- Needing a runtime shell for debugging in distroless (use `docker debug`/ephemeral debug container instead).

## What to watch (metrics)
- Final vs builder image size, vulnerability count, pull time, runtime errors from missing libs.

## 30-second interview answer
"Multi-stage builds compile in a heavy builder stage and copy only the artifact into a minimal final stage, cutting size and attack surface while leaving build tools/secrets out; I match the final base (scratch/distroless/alpine) to the binary's libc needs."
