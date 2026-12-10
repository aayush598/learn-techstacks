# 2. TSP / Hamiltonian Path DP

## 1. TSP
Visit all cities once, return to start, minimum cost.

## 2. State
`dp[mask][i]` = min cost to visit cities in mask ending at i.

## 3. Transition
```python
def tsp(cost):
    n=len(cost)
    N=1<<n
    INF=10**18
    dp=[[INF]*n for _ in range(N)]
    dp[1][0]=0
    for mask in range(N):
        for i in range(n):
            if dp[mask][i]==INF: continue
            if not (mask>>i)&1: continue
            for j in range(n):
                if (mask>>j)&1: continue
                nm = mask | (1<<j)
                dp[nm][j]=min(dp[nm][j], dp[mask][i]+cost[i][j])
    ans=INF
    full=N-1
    for i in range(n):
        ans=min(ans, dp[full][i]+cost[i][0])
    return ans
```

## 4. Edge cases
- n==1 => 0
- no route => INF
- directed/undirected
- asymmetric costs
- start not fixed
- need path reconstruction
- n>20 too large

## 5. Question bank

### A) GFG Travelling Salesman Problem
### B) Shortest Hamiltonian path
No return to start.
### C) Hamiltonian path count
count instead of min.
### D) LC 847 Shortest Path Visiting All Nodes
graph may be general; BFS on (mask,node).
```python
from collections import deque
def shortestPathLength(graph):
    n=len(graph)
    target=(1<<n)-1
    q=deque((i,1<<i,0) for i in range(n))
    seen={(i,1<<i) for i in range(n)}
    while q:
        u,mask,d=q.popleft()
        if mask==target: return d
        for v in graph[u]:
            nm=mask|(1<<v)
            if (v,nm) not in seen:
                seen.add((v,nm)); q.append((v,nm,d+1))
```
### E) LC 943 Find the Shortest Superstring
TSP-like on overlap.
### F) Minimum path to visit all points
### G) Courier/bitonic TSP variants
### H) Permutation with min cost

## 6. Complexity
`O(n^2 * 2^n)` time, `O(n*2^n)` space.
