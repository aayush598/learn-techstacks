# 2. Longest/Shortest Path in DAG

## 1. Shortest path in DAG
Relax edges in topo order. Works with negative weights.

## 2. Longest path in DAG
Initialize -inf, dp[src]=0, take max.

```python
dp=[-10**18]*n; dp[src]=0
for u in topo:
  if dp[u]==-10**18: continue
  for v,w in g[u]:
    dp[v]=max(dp[v], dp[u]+w)
```

## 3. Question bank
- GFG Longest path in DAG
- GFG Shortest path in DAG
- LC 2050 Parallel Courses III
- LC 1857 Largest Color Value in a Directed Graph
- Longest increasing path in matrix (DAG by values)
- Project scheduling (critical path)

## 4. Edge cases
- unreachable nodes
- negative weights ok
- all zero weights
- cycle => invalid for DP

## 5. General graph note
Longest simple path in general graph is NP-hard; DAG makes it easy.
