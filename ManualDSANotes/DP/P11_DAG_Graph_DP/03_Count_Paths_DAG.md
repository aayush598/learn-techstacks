# 3. Count Paths in DAG

## 1. Count ways
`ways[src]=1`
`ways[v]+=ways[u]` in topo order.

## 2. Question bank
- GFG Count paths from source to destination
- LC 1976 Number of Ways to Arrive at Destination
- LC 797 All Paths From Source to Target
- Count paths with exactly k edges (matrix power)
- Number of paths in grid (DAG)
- Count paths in DAG with length constraint

## 3. Edge cases
- mod 10^9+7
- very large count
- multiple destinations
- source==dest
- unreachable

## 4. If graph can have cycles
need SCC compression or problem states finite length.
