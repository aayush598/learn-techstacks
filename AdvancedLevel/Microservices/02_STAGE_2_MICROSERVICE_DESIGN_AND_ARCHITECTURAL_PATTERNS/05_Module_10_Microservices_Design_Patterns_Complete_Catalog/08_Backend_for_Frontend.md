# Backend for Frontend (BFF) — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** A dedicated server-side aggregation layer tailored to one client experience (web, iOS, Android), shielding it from internal service complexity.

## Plain-English explanation (read this first)
A phone app and a desktop web page need different data. Instead of teaching every client to call ten services and stitch the answers, build one small server tailored to each client. The mobile BFF returns a compact payload for a small screen; the web BFF returns richer data. Clients stay simple and internal services stay general-purpose.

## How it works — step by step
1. Create one BFF per distinct client experience (mobile, web, partner API).
2. Have the BFF call internal services in parallel with one shared deadline.
3. Shape the response exactly for that client's screen and network constraints.
4. Apply client-specific caching, compression, and partial-response fallbacks.
5. Keep business rules in domain services, not duplicated in every BFF.

## Picture
```plaintext
iOS App   -> [iOS BFF]   --parallel--> [Catalog][Pricing][Orders]
Web App   -> [Web BFF]   --parallel--> [Catalog][Pricing][Orders]
                    ^ owned by respective client teams
           no shared domain rules; only composition + shaping
```
```mermaid
flowchart LR
  M[iOS App] --> B1[iOS BFF]
  W[Web App] --> B2[Web BFF]
  B1 --> C[Catalog]
  B1 --> P[Pricing]
  B1 --> O[Orders]
  B2 --> C
  B2 --> P
  B2 --> O
```

## Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| BFF | Backend for Frontend — a server built for one client type. |
| Over-fetching | Downloading fields the client does not need. |
| Chattiness | A client making too many small round trips. |
| Tailored payload | A response shaped for one specific UI. |
| Fan-out | Calling many downstream services for one request. |
| Shared deadline | One time budget handed to all parallel calls. |
| Client-specific caching | Caching tuned to one client's update pattern. |
| Aggregation | Combining multiple service answers into one. |

## Quick comparison

| Dimension | BFF per client | Single shared aggregator | Principal call |
|---|---|---|---|
| Release coupling | UI team deploys independently | All clients share aggregator releases | BFF wins when clients diverge |
| Payload fit | Optimized per device/network | Lowest-common-denominator DTO | Critical for mobile bandwidth |
| Code duplication | Some composition duplicated | Single composition code | Accept duplication of shaping, never domain rules |
| Operational cost | N extra deployables | 1 deployable | Cap BFF count (web/iOS/Android, not per feature) |

## Rules you must not break
- BFF contains zero domain business rules — it composes, filters, and formats only.
- A failure or deploy of one client's BFF does not affect other clients.
- Every downstream call has a deadline bounded by the client's end-to-end latency budget.

## Numbers and limits to remember
- Typical win: reduce mobile round trips from 8-15 to 1-2 and payload from >1MB to 50-150KB, cutting p95 time-to-interactive substantially on high-latency networks.
- Fan-out latency math: with K parallel calls, BFF p99 ≈ max(p99_i) + join overhead, but tail risk grows with K — cap fan-out (e.g. <=5-8 calls) and shed optional panels under load.
- Deadline budget example: 300ms mobile budget → 20ms BFF overhead, 180ms for parallel downstream calls, 100ms network/client headroom.

## What breaks in production (and the fix)
- **BFF becomes a monolith of business logic:** Pricing calculations, discount rules, and eligibility checks are copied into each BFF; clients disagree and fixes must be applied N times. *Fix:* Keep domain rules in domain services; BFFs call them and shape responses. Enforce via architecture tests/review.
- **BFF explosion:** A BFF is created per page or per release, producing dozens of near-identical deployables. *Fix:* Limit BFFs to distinct client platforms/channels (web, iOS, Android, public API), owned by client teams.
- **Sequential fan-out:** BFF calls services one after another, turning 5 x 80ms calls into 400ms instead of 80ms. *Fix:* Issue independent calls in parallel with a shared deadline; only chain calls where the second depends on the first's result.

## What to measure
- bff_request_p95/p99 and downstream_fanout_count per endpoint.
- degraded_response_rate (partial payloads when optional dependencies fail).
- downstream_call_p99 by dependency, plus deadline_timeout_rate.
- payload_bytes per client platform — verifies mobile payload discipline.

## Security and privacy in plain words
- BFF-mediated auth keeps refresh tokens in HttpOnly, Secure, SameSite cookies instead of browser JS, reducing XSS token-theft risk; CSRF protection and origin checks are mandatory.
- The BFF must enforce tenant/user scoping on every downstream call — a client must never be able to request another user's data by manipulating composed parameters.

## Real-world examples
1. SoundCloud is often cited as an early BFF adopter: a dedicated API layer per client replaced a general-purpose API that had accumulated client-specific hacks.
2. Netflix and many mobile-first companies use per-platform BFFs so iOS/Android teams can ship UI changes without coordinating with dozens of backend teams.

## Fast interview answers

### Q1. How is a BFF different from API Composition?

**Answer:** API Composition is a general query-side pattern for joining data from multiple services in an aggregator service. A BFF is an *ownership and client-adaptation* layer: it may use composition, but its reason to exist is a specific client's needs and a specific team's independence. You can have composition in a BFF without every composed query needing its own BFF.

### Q2. Where do you draw the line between presentation shaping and business logic?

**Answer:** If the rule affects what is *true* (price, eligibility, permissions, inventory availability), it belongs in the owning domain service. If it affects how truth is *displayed* (field selection, units, localization, collapsing panels, pagination cursors for a screen), it belongs in the BFF. A useful test: would a second client (or a batch job) need the same rule? If yes, it is domain logic.

### Q3. What happens when a downstream service is down — does the BFF fail the whole page?

**Answer:** It depends on criticality. I classify each composed dependency as required or optional. Required (price, auth, cart) fails the request with a clear error and no misleading partial data; optional (recommendations, reviews, promotions) is dropped with a degradation marker and a short timeout/circuit breaker so one slow panel cannot stall the page.

## Mistakes to avoid
- Duplicating domain rules across web/iOS/Android BFFs.
- Creating a BFF per screen or per sprint without a long-lived owning team.
- Calling downstream services sequentially or without a shared deadline.

## 1-minute sign-off checklist
- [ ] BFF owned by the client team, limited to distinct client platforms.
- [ ] Zero domain business rules; shaping/composition only.
- [ ] Parallel fan-out with shared deadline and bounded call count.
- [ ] Required vs optional dependencies classified with degradation behavior.
- [ ] Auth/token handling and tenant scoping enforced per request.
