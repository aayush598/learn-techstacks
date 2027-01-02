# Design a global API gateway

> **Design a global API gateway** · Module 45 — Infrastructure and Developer Platform Systems

## The idea in plain words
A global API gateway serves as the single entry point for north‑south traffic across multiple regions, handling TLS termination, request routing, authentication, rate limiting, and observability while directing users to the nearest or highest‑performance healthy backend.

## Why you care
In globally distributed systems, clients need consistent, low‑latency access without exposing regional deployment details. A global gateway abstracts regional topology, enables active‑active or active‑passive failover, and centralizes security and compliance policies.

## Core capabilities
1. **Anycast / DNS‑based routing:** advertise the same anycast IP from multiple regions; DNS resolvers route to the nearest endpoint.
2. **Health‑aware routing:** monitor regional health (via heartbeats, circuit breakers, or external monitors) and traffic‑shift away from unhealthy regions.
3. **Policy‑based routing:** route based on client source IP, geolocation, header values, or weighted percentages (canary/ A‑B testing).
4. **Global TLS management:** provision and renew certificates across regions; support SNI and mTLS if required.
5. **Centralized telemetry:** collect request metrics, latency, and error rates from all regions into a single observability backend.

## Picture the flow
```text
Client DNS → Anycast IP → Nearest regional gateway → TLS terminate → Route to healthy regional service → egress to backend
```

## A concrete example
Caddy or Envoy deployed in 3 cloud regions, each with a anycast IP `api.example.com`. A user in Europe hits the European gateway, which forwards to the `eu‑west‑1` service; if that region reports unhealthy, traffic automatically shifts to `eu‑central‑1`.

## Common mistakes
- Relying on a single regional gateway as a SPOF.
- Mis‑configuring health checks so traffic is sent to failing regions.
- Ignoring DNS propagation delay when switching regions after a failover.

## What to watch (metrics)
- Cross‑region request latency, regional error rates, health‑check failure rate, DNS TTL adherence, failover time.

## 30-second interview answer
"A global API gateway uses anycast DNS or centralized L7 routing to direct clients to the nearest healthy regional endpoint, with policy‑based fallbacks and centralized telemetry. I keep health checks aggressive, DNS TTLs short for fast failover, and centralize Observability so every region's metrics feed a single dashboard."
