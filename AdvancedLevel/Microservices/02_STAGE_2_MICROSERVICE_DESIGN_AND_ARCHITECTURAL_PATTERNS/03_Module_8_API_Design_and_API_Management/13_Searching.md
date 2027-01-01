# Searching

> **Searching** · Module 8 — API Design and API Management

## The idea in plain words
Searching finds resources matching a fuzzy or full-text query (keywords, typos, relevance ranking), unlike filtering which applies exact predicates. It usually relies on a search index (Elasticsearch/OpenSearch) rather than a plain database `LIKE`.

## Why you care
`LIKE '%term%'` cannot use a B-tree index and gets slow, offers no relevance ranking, and poor typo tolerance. A dedicated search index gives fast, ranked, typo-tolerant results at scale.

## How it works, step by step
1. Define the search endpoint (`GET /products?q=wireless+headphones`) and allowed fields.
2. Ingest documents into a search index with analyzed text (tokenization, stemming, lowercase).
3. At query time, match terms and score relevance (BM25, field boosts, popularity).
4. Paginate with cursor or `from/size`, and combine with structured filters.
5. Keep the index fresh via events/CDC from the source of truth.

## Picture the flow
```text
Source DB --events/CDC--> Search Index (inverted index + analyzer)
   GET /products?q=... -> analyze -> rank (BM25) -> filter -> paginate -> results
```

## A concrete example
A catalog search for "blutooth hedphones" still returns Bluetooth headphones via fuzzy matching and relevance boosting on the title field.

## Common mistakes
- Using `LIKE '%...%'` on large tables as a "good enough" search.
- Letting the search index become the source of truth (it should be derived/rebuildable).
- Ignoring index freshness lag and scoring/boosting, returning irrelevant results.

## What to watch (metrics)
- Search latency p99, index lag from source DB, zero-result rate, click-through/relevance metrics.

## 30-second interview answer
"Search differs from filtering: it uses an inverted index with tokenization and relevance scoring (BM25) for fuzzy, ranked full-text results. I keep the index derived from the DB via CDC, combine it with structured filters, and never use `LIKE '%...%'` at scale."
