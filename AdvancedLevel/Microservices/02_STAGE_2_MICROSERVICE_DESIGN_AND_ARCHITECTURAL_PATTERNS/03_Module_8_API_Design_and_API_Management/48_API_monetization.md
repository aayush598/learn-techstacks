# API monetization

> **API monetization** · Module 8 — API Design and API Management

## The idea in plain words
API monetization turns an API into a billable product by defining pricing plans, metering usage, enforcing quotas, and billing consumers accurately.

## Why you care
When an API is a business (external platform or internal chargeback), usage must be measured, tiered, and enforced reliably — otherwise you cannot price, forecast, or prevent abuse.

## Building blocks
1. **Metering:** count billable events (requests, calls per tier, data transferred) per tenant with an atomic, auditable ledger.
2. **Plans & quotas:** free/tiered/enterprise with rate limits and monthly allowances.
3. **Enforcement:** gateway checks quota balance and returns `429` or `402` when exceeded.
4. **Billing integration:** aggregate metered usage into invoices (Stripe, internal chargeback).
5. **Visibility:** usage dashboards and alerts for customers approaching limits.

## Picture the flow
```text
Gateway metering (tenant, billable units) -> usage ledger -> quota enforcement
   -> aggregation -> invoice / chargeback + customer usage dashboard
```

## A concrete example
A maps API sells tiers: Free = 1,000 calls/day, Pro = $0.002/call with a 10k rps cap. The gateway meters each call and blocks over-quota free keys with `429`.

## Common mistakes
- Counting raw HTTP requests instead of defined billable units (retries, cache hits, 4xx).
- Non-idempotent/inexact metering losing or double-counting events.
- No grace period or alerting before customers hit hard limits.

## What to watch (metrics)
- Metered vs actual usage reconciliation errors, quota-exceeded rate, revenue per tenant, billing disputes.

## 30-second interview answer
"Monetization needs an atomic per-tenant usage ledger defining exactly what's billable, gateway quota enforcement, and aggregation into invoices. I make metering idempotent and reconcilable, and give customers visibility before they hit limits."
