# Docker architecture

> **Docker architecture** · Module 23 — Docker and Containerization

## The idea in plain words
Docker uses a client-server design: the Docker CLI talks to the Docker daemon (`dockerd`), which builds images, manages containers/networks/volumes, and delegates low-level execution to containerd and runc.

## Why you care
Knowing the components clarifies where things live (client vs daemon vs registry), why the daemon needs root/privileges, and how builds, pulls, and runs actually flow.

## Components
1. **Docker client (`docker`):** CLI/API sending requests to the daemon.
2. **Docker daemon (`dockerd`):** builds images, manages containers, networks, volumes, images; exposes the Docker API.
3. **containerd + runc:** image/lifecycle management and OCI container creation.
4. **Docker registry:** stores/distributes images (Docker Hub, ECR, private registries).
5. **Objects:** images, containers, networks, volumes.

## Picture the flow
```text
docker CLI -> Docker API -> dockerd -> containerd -> runc -> container
   docker build -> image (from layers) -> docker push -> Registry -> docker pull on other hosts
```

## A concrete example
`docker build -t myapp:1.0 .` sends the build context to `dockerd`, which executes the Dockerfile into a layered image; `docker push` uploads it to ECR; another host `docker pull`s and `docker run`s it.

## Common mistakes
- Assuming the CLI runs containers itself (it's just a client; daemon does the work).
- Exposing the Docker daemon socket (`/var/run/docker.sock`) to untrusted code = host root.
- Confusing image (immutable template) with container (running instance with writable layer).

## What to watch (metrics)
- Daemon health, image-pull/build time, socket access controls, disk usage of images/layers.

## 30-second interview answer
"Docker is client-server: the CLI calls the daemon (`dockerd`) over an API, which builds/manages images, containers, networks, and volumes via containerd and runc, pulling/pushing images to a registry. The daemon socket is root-equivalent, so access must be tightly controlled."
