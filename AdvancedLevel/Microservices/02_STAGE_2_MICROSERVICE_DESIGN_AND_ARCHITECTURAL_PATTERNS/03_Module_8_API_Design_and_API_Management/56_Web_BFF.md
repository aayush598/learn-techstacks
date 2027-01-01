# Web BFF

> **Web BFF** · Module 8 — API Design and API Management

## The idea in plain words
A Web BFF is a Backend for Frontend tailored to browser-based UIs, optimizing for rich, flexible data shapes, server-side rendering needs, and fast broadband connections rather than mobile's constraints.

## Why you care
Web apps often need richer, more detailed payloads (tables, dashboards, SSR data) and different auth/session handling than mobile apps. A dedicated Web BFF lets the web team evolve its contract without being constrained by mobile clients or vice versa.

## Web-specific concerns
1. **Richer payloads:** more fields, nested data for desktop views and SSR hydration.
2. **Session/auth:** cookie-based sessions, CSRF protection, CORS handling.
3. **Caching/CDN:** cacheable fragments and HTTP caching for static-ish views.
4. **SSR/streaming:** feed initial HTML or stream chunks for fast first paint.
5. **Rapid iteration:** web deploys frequently, so fewer legacy versions to support than mobile.

## Picture the flow
```text
Browser -> Web BFF (session auth, aggregate, shape for SSR/desktop)
   -> internal services -> rich page/hydration payload (+ CDN cache for public parts)
```

## A concrete example
A product page Web BFF fetches catalog, price, inventory, and reviews, then returns both SSR HTML and hydration JSON so the browser paints immediately.

## Common mistakes
- Sharing one BFF between web and mobile and compromising both contracts.
- Exposing internal services to the browser directly (CORS/security/complexity).
- Duplicating domain logic in the BFF instead of calling services.

## What to watch (metrics)
- First contentful paint contribution, payload size, cache hit ratio, CSRF/session errors.

## 30-second interview answer
"A Web BFF shapes backend data for browser and SSR needs — richer payloads, cookie/CSRF auth, CDN caching — and evolves with the web team's fast release cycle, separate from a mobile BFF's compact, compatibility-heavy contract."
