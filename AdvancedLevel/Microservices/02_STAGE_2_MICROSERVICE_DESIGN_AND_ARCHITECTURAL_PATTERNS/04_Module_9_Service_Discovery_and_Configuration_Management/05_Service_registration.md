# Service registration

> **Service registration** · Module 9 — Service Discovery and Configuration Management

## The idea in plain words
Service registration is how a new instance announces itself to the registry — its name, address, port, health endpoint, and metadata — so it can start receiving traffic.

## Why you care
Registration is the entry point to discoverability: if registration is slow, fails, or uses the wrong address (e.g. localhost instead of pod IP), the instance is invisible or unreachable to callers.

## Two models
1. **Self-registration:** the service itself calls the registry on startup (Eureka/Consul client). Simple but couples app code to the registry.
2. **Third-party / platform registration:** an orchestrator or registrar watches the infrastructure and registers instances (Kubernetes + etcd, AWS ECS + Route 53). Apps stay unaware.

## How it works, step by step
1. Instance starts and determines its routable address/port (e.g. `POD_IP:8080`, never `127.0.0.1`).
2. It sends registration with name, tags (version, zone), and health-check config.
3. Registry acknowledges and begins health tracking (heartbeat or active probe).
4. Once healthy, the instance enters the discoverable pool.
5. Registration is idempotent/retried if the registry is briefly unavailable.

## Picture the flow
```text
Instance boot -> resolve routable IP:port -> register(name, meta, health)
   -> Registry health check passes -> added to endpoint pool
```

## A concrete example
A Kubernetes pod starts; the control plane records its IP and labels in etcd, and the Service endpoints controller adds it once the readiness probe passes.

## Common mistakes
- Registering `127.0.0.1` or an unreachable container-internal address.
- Registering before the app is actually ready to serve (no readiness gate).
- Not retrying registration when the registry has a transient outage.

## What to watch (metrics)
- Registration success rate/latency, time-to-ready after start, mis-registered address count.

## 30-second interview answer
"Registration announces an instance's routable address and metadata to the registry, either by the app itself or by the orchestrator (Kubernetes). I gate registration on real readiness, advertise the routable IP, and retry transient failures."
