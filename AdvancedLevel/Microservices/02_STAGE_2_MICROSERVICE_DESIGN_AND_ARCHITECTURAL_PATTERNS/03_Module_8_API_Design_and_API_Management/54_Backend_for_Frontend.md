# Backend for Frontend

> **Backend for Frontend** · Module 8 — API Design and API Management

## The idea in plain words
A Backend for Frontend (BFF) is a dedicated server-side layer tailored to one client experience (web, iOS, Android) that aggregates and shapes backend calls into exactly what that UI needs.

## Why you care
A single generic API forces every client to over-fetch, under-fetch, or do complex client-side stitching. A BFF gives each UI a lean, purpose-built contract and absorbs backend complexity on the server side.

## How it works, step by step
1. Create one BFF per distinct client type (web-BFF, mobile-BFF).
2. Each BFF calls internal services (often via gRPC) and composes/shapes responses for its UI.
3. Handle auth/session translation, aggregation, caching, and error degradation per client.
4. Deploy and own each BFF with the client team that consumes it.
5. Keep business rules in domain services; the BFF is an adapter, not a second monolith.

## Picture the flow
```text
Web app -> Web BFF  ---\
                        -> [Orders][Catalog][Users] (gRPC)
Mobile  -> Mobile BFF --/
   (each BFF returns a client-shaped payload)
```

## A concrete example
A mobile BFF returns a compact home screen payload (product thumbnails + price + stock badge) in one call, while the web BFF returns a richer desktop payload with reviews and recommendations.

## Common mistakes
- One BFF shared by all clients (becomes a bloated generic gateway).
- Putting domain business logic in the BFF, duplicating it across client teams.
- No caching/fallbacks, so one optional backend stalls the whole screen.

## What to watch (metrics)
- Client calls per screen, BFF p99 latency, payload size, fallback rate, logic duplication.

## 30-second interview answer
"A BFF is a thin, client-specific aggregation layer owned by the UI team, shaping backend services into exactly one screen's needs and reducing client round-trips. I keep domain logic in services and build one BFF per distinct client experience."
