# 1. DP on DAG

## 1. Why DAG
DAG has no cycles, so topological order gives valid computation order.

## 2. Template
```python
from collections import deque
# topo sort
indeg=[0]*n
for u in range(n):
  for v in g[u]: indeg[v]+=1
q=deque([i for i in range(n) if indeg[i]==0])
order=[]
while q:
  u=q.popleft(); order.append(u)
  for v in g[u]:
    indeg[v]-=1
    if indeg[v]==0: q.append(v)

# dp in topo order
dp=[init]*n
for u in order:
  for v in g[u]:
    dp[v]=combine(dp[v], dp[u], w(u,v))
```

## 3. Question bank
- Longest path in DAG
- Shortest path in DAG
- Count paths in DAG
- LC 797 All Paths From Source to Target (DAG)
- LC 1203 Sort Items by Groups Respecting Dependencies (topo, not DP)
- LC 1857 Largest Color Value in a Directed Graph (DP on DAG + cycle detect)
- Parallel courses / minimum semesters
- Number of ways to arrive at destination (Dijkstra+DP)

## 4. Edge cases
- disconnected graph
- multiple sources
- multiple sinks
- unreachable
- if cycle exists, topological order impossible
- long long for path counts

## 5. Identify
directed graph + no cycles + optimize/count paths.
