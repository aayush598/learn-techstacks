# API aggregation

> **API aggregation** · Module 8 — API Design and API Management

## The idea in plain words
API aggregation is the narrow act of combining multiple backend responses into one client response — often inside an Aggregator or BFF — to reduce client round-trips and tailor the payload.

## Why you care
Mobile clients on high-latency networks suffer if they must make 10 sequential calls to render one screen. One aggregated call over a fast datacenter link is far quicker and simpler for the client.

## How it works, step by step
1. Client sends a single request describing the screen/data it needs.
2. Aggregator fans out to backend services in parallel.
3. It trims, renames, and merges fields into a client-shaped response.
4. It bounds each downstream call with timeouts and applies fallbacks for optional parts.
5. It may cache common aggregates to reduce repeated fan-out.

## Picture the flow
```text
Mobile -> Aggregator -> parallel [Order, Shipping, Reviews]
   -> shape + trim -> one lean JSON response (1 RTT to client)
```

## A concrete example
A product detail screen aggregates product info, inventory, price, and reviews into one `GET /mobile/products/9` call instead of four separate client requests.

## Common mistakes
- Making the aggregator a monolith with business logic that belongs in domain services.
- Letting aggregated payloads grow huge (over-fetching).
- No timeouts/fallbacks so a slow reviews service stalls the core product info.

## What to watch (metrics)
- Client calls per screen, aggregate response size, fan-out latency, fallback rate.

## 30-second interview answer
"Aggregation combines several backend calls into one client-shaped response, usually in a BFF/aggregator, cutting mobile round-trips. I keep it thin, call backends in parallel with bounded timeouts, and degrade optional sections rather than failing the whole response."
