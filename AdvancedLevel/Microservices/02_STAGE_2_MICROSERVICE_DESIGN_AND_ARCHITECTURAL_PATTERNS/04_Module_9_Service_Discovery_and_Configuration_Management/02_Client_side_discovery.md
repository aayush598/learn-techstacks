# Client side discovery

> **Client side discovery** · Module 9 — Service Discovery and Configuration Management

## The idea in plain words
In client-side discovery, the client asks a service registry for the list of healthy instances of a service and picks one itself (using a load-balancing algorithm) before sending the request directly.

## Why you care
It removes a central load-balancer hop and lets clients make smart, per-request choices (zone-aware, least-latency, custom routing). The cost is that every client language needs registry-aware logic and caching.

## How it works, step by step
1. On startup, a service instance registers itself with the registry (e.g. Consul, Eureka, Nacos).
2. A client queries the registry (or watches for updates) to get healthy endpoints for `orders`.
3. The client caches the endpoint list locally.
4. For each request, it picks an instance using round-robin, least-latency, or zone-aware logic.
5. It handles failures by retrying a different instance and refreshing the list.

## Picture the flow
```text
Service -> register/heartbeat -> Registry
Client -> query/watch Registry -> cache [A,B,C] -> client-side LB -> direct call to B
```

## A concrete example
Netflix Ribbon/Eureka: the client resolves `orders` to a list of instances and picks the least-loaded one in the same zone, avoiding a centralized LB.

## Common mistakes
- Implementing registry polling/watch logic independently in every language/team (library sprawl).
- Caching endpoints too long, so traffic keeps going to dead instances.
- No circuit breaking on the registry itself (a registry outage breaks all discovery).

## What to watch (metrics)
- Endpoint-list freshness, stale-endpoint error rate, client-side LB distribution, registry query rate.

## 30-second interview answer
"In client-side discovery the client queries the registry for healthy instances and load-balances the call itself, removing a central hop and enabling smart routing. It costs client-side library complexity and requires caching plus registry-outage resilience."
