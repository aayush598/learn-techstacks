# 10. Grid Bitmask / Profile / Compression

## A) State compression
If row depends only on previous row keep 2 rows.

## B) Visit all cells (Hamiltonian path on grid)
bitmask over cells (only small grids).

## C) Profile DP (tiling)
State is boundary profile mask.
Used for domino tiling.

## D) LC 980 Unique Paths III
backtrack + bitmask for visited required cells.

## E) Shortest path visiting all nodes (LC 847)
`dp[mask][node]` BFS.

## Edge cases
- n*m small
- precompute transitions
- memory/time exponential
