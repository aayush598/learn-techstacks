# 11. Li Chao Tree DP

## When
Need min/max over lines at arbitrary x queries (dynamic).
`add line`, `query x`.

## Use
Segment tree over x-domain storing best line.

## Edge cases
- coordinate compression for x.
- integer domain assumptions.
- line persistence for rollback variants.
