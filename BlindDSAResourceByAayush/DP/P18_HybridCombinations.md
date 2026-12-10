# P18 — Hybrid Combinations

## Pattern
Real problems often combine DP with another technique.

---

## 1) DP + Binary Search (LIS O(n log n))

### Question
LIS length fast.

### Input
`nums=[10,9,2,5,3,7,101,18]`

### Output
`4`

### Procedure
Binary search finds replacement position in `tails`.

```python
import bisect

def lis(nums):
    tails = []
    for x in nums:
        i = bisect.bisect_left(tails, x)
        if i == len(tails): tails.append(x)
        else: tails[i] = x
    return len(tails)

print(lis([10,9,2,5,3,7,101,18]))  # 4
```

---

## 2) DP + Bitmask (TSP)

### Question
Minimum route visiting all cities.

### Input
`dist=[[0,10,15,20],[10,0,35,25],[15,35,0,30],[20,25,30,0]]`

### Output
`80`

### Procedure
mask tracks visited cities, dp[mask][i] best ending at i.

```python
def tsp(dist):
    n = len(dist)
    N = 1 << n
    INF = 10**9
    dp = [[INF]*n for _ in range(N)]
    dp[1][0] = 0
    for mask in range(N):
        for i in range(n):
            if not (mask & (1<<i)) or dp[mask][i]==INF: continue
            for j in range(n):
                if mask & (1<<j): continue
                nm = mask | (1<<j)
                dp[nm][j] = min(dp[nm][j], dp[mask][i] + dist[i][j])
    full = N-1
    return min(dp[full][i] + dist[i][0] for i in range(n))

print(tsp([[0,10,15,20],[10,0,35,25],[15,35,0,30],[20,25,30,0]]))  # 80
```

---

## 3) DP + Graph (DAG longest path)

### Question
Longest path in DAG.

### Input
`n=4, edges=[(0,1,3),(0,2,2),(1,2,1),(1,3,4),(2,3,2)], src=0`

### Output
`7` (0->1->3)

### Procedure
Topo order then relax edges.

```python
from collections import deque

def longest_dag(n, edges, src):
    g=[[] for _ in range(n)]
    indeg=[0]*n
    for u,v,w in edges:
        g[u].append((v,w)); indeg[v]+=1
    q=deque([i for i in range(n) if indeg[i]==0])
    topo=[]
    while q:
        u=q.popleft(); topo.append(u)
        for v,_ in g[u]:
            indeg[v]-=1
            if indeg[v]==0: q.append(v)
    dp=[-10**9]*n; dp[src]=0
    for u in topo:
        if dp[u]==-10**9: continue
        for v,w in g[u]: dp[v]=max(dp[v],dp[u]+w)
    return max(dp)

print(longest_dag(4,[(0,1,3),(0,2,2),(1,2,1),(1,3,4),(2,3,2)],0)) # 7
```
