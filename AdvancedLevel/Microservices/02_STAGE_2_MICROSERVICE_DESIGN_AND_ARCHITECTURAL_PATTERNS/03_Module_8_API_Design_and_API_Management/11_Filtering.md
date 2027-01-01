# Filtering

> **Filtering** · Module 8 — API Design and API Management

## The idea in plain words
Filtering lets a client request only the subset of resources it wants by specifying predicates in the query string, e.g. `GET /orders?status=paid&customer_id=42&created_after=2027-01-01`.

## Why you care
Filtering avoids shipping entire datasets to the client and lets one endpoint serve many use cases. But unconstrained filtering can turn into an ad-hoc query language that DoSes your database with full scans.

## How it works, step by step
1. Define a small allow-list of filterable fields with clear types and operators (`eq`, `gt`, `lt`, `in`).
2. Express filters as query parameters with consistent naming (`status=paid`, `min_total=100`).
3. Validate types and reject unknown fields (400) rather than silently ignoring them.
4. Map allowed fields to indexed DB columns; force a bounding filter or pagination for expensive queries.
5. Document all supported filters in OpenAPI.

## Picture the flow
```text
GET /orders?status=paid&created_after=2027-01-01&limit=50
   -> validate against allow-list -> indexed WHERE clause -> bounded result
```

## A concrete example
A dashboard lists paid orders from the last week: `GET /orders?status=paid&created_after=2026-12-25&limit=50`, hitting an index on `(status, created_at)`.

## Common mistakes
- Allowing arbitrary client-supplied field names/SQL-like expressions (injection and full-table scans).
- Silently ignoring unknown filter params, so clients think a filter worked.
- Filtering on unindexed columns without forcing pagination, causing slow queries.

## What to watch (metrics)
- Slow-query count from filtered endpoints, 400 rate on invalid filters, index hit rate.

## 30-second interview answer
"Filtering is an allow-listed set of query predicates mapped to indexed columns, validated and bounded with pagination. I avoid generic client-controlled query languages that cause full scans or injection, and reject unknown parameters explicitly."
