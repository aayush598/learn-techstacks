# Service registry

> **Service registry** · Module 9 — Service Discovery and Configuration Management

## The idea in plain words
A service registry is the authoritative database of currently available service instances — their addresses, ports, health, and metadata. It is the heart of service discovery.

## Why you care
The registry is the single source of truth that lets clients and load balancers find healthy instances. Because it is on the critical path of discovery, its availability and freshness are crucial.

## What it stores and does
1. **Entries:** `(service_name, host, port, health, tags/metadata, zone, version)`.
2. **Registration/deregistration:** instances add themselves on start and remove themselves on graceful shutdown.
3. **Health detection:** heartbeats/TTL leases or active health checks evict dead instances.
4. **Query/watch API:** clients/LBs fetch or subscribe to changes for a service.
5. **Consistency:** usually eventually consistent and replicated (e.g. Consul Raft, Eureka peer replication, etcd in K8s).

## Picture the flow
```text
Instances -> register + heartbeat -> Registry (replicated, health-aware)
   -> query/watch -> Clients & Load Balancers
```

## A concrete example
Consul stores `orders@10.0.1.7:8080 (tag=v2, zone=a, status=passing)`; if heartbeats stop, the TTL expires and the instance is removed from all queries.

## Common mistakes
- Treating the registry as a durable datastore for config/secrets rather than ephemeral endpoint state.
- No replication or failure mode for registry outages (clients should cache last-known-good).
- Slow deregistration/TTL causing traffic to dead instances.

## What to watch (metrics)
- Registry availability, registration/deregistration latency, heartbeat failure rate, stale-entry count.

## 30-second interview answer
"A service registry is the live, health-aware database of service instances — addresses, ports, metadata, and status — queried or watched by clients and LBs. I treat it as ephemeral, replicate it for HA, and have consumers cache last-known-good endpoints during outages."
