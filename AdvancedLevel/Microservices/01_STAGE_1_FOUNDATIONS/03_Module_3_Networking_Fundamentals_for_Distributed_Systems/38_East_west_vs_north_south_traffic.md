# East west vs north south traffic

> **East west vs north south traffic** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
North-south traffic enters or leaves your system (client ↔ edge). East-west traffic moves between services inside your system (service ↔ service). On a typical map, north is the internet/up and east-west is sideways across internal services.

## Why you care
The two directions have different security, scale, and protocol needs: north-south is exposed to the internet and terminates TLS/HTTP at the edge; east-west is high-volume, internal, and often uses gRPC + mTLS with a service mesh.

## How it works, step by step
1. **North (inbound):** external client → DNS/CDN → edge load balancer/WAF → API gateway.
2. **East-west:** gateway → service A → service B/C via internal DNS, gRPC, and mesh sidecars.
3. **South (outbound):** internal service → NAT/egress gateway → external APIs.
4. Apply different controls: WAF/rate limits at the edge, mTLS and policy inside.
5. Size internal networking for the much higher east-west fan-out of microservices.

## Picture the flow
```text
          NORTH (internet clients)
                    |
            CDN / Edge LB / WAF
                    |
   WEST  <--  [svc A] <-> [svc B] <-> [svc C]  --> EAST   (internal mesh)
                    |
              NAT / Egress
                    |
          SOUTH (external APIs)
```

## A concrete example
One user checkout (north-south) fans out to 12 internal calls (east-west) across inventory, pricing, payments, and fraud — so east-west volume dominates capacity planning.

## Common mistakes
- Applying only edge security and assuming internal traffic is trustworthy (violates zero trust).
- Underestimating east-west bandwidth and connection counts.
- Routing internal calls out to the public internet unnecessarily.

## What to watch (metrics)
- North-south RPS and edge 4xx/5xx; east-west RPS, mTLS coverage, inter-service latency and retries.

## 30-second interview answer
"North-south is client-to-edge traffic; east-west is service-to-service traffic inside the cluster. North-south needs WAF, DDoS, and TLS termination, while east-west dominates volume and needs mTLS, discovery, and mesh-level control."
