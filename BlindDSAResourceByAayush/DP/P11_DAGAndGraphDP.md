# P11 — DAG and Graph-Structured DP

## Pattern
DP on DAG works because topo order gives dependency order.
State: `dp[u]` = best/count ways ending at node u.

---

## 1) Longest Path in DAG

### Question
Find longest path length from source in a DAG.

### Input
`n=6, edges=[(0,1,2),(0,2,3),(1,3,4),(2,3,1),(3,4,2),(4,5,1)], src=0`

### Output
`9` (0->1->3->4->5)

### Procedure
Topological order: 0,1,2,3,4,5

| node | dp distance |
|---:|---:|
|0|0|
|1|2|
|2|3|
|3|max(2+4,3+1)=6|
|4|8|
|5|9|

```python
from collections import deque

def longest_path_dag(n, edges, src):
    g = [[] for _ in range(n)]
    indeg = [0] * n
    for u, v, w in edges:
        g[u].append((v, w))
        indeg[v] += 1
    q = deque([i for i in range(n) if indeg[i] == 0])
    topo = []
    while q:
        u = q.popleft()
        topo.append(u)
        for v, _ in g[u]:
            indeg[v] -= 1
            if indeg[v] == 0:
                q.append(v)

    dp = [-10**9] * n
    dp[src] = 0
    for u in topo:
        if dp[u] == -10**9:
            continue
        for v, w in g[u]:
            dp[v] = max(dp[v], dp[u] + w)
    return max(dp)


# Example
edges = [(0,1,2),(0,2,3),(1,3,4),(2,3,1),(3,4,2),(4,5,1)]
print(longest_path_dag(6, edges, 0))  # 9
```

---

## 2) Count Paths in DAG

### Question
Count paths from source to destination.

### Input
`n=5, edges=[(0,1),(0,2),(1,3),(2,3),(3,4)], src=0, dst=4`

### Output
`2`

### Procedure
| node | ways |
|---:|---:|
|0|1|
|1|1|
|2|1|
|3|2|
|4|2|

```python
from collections import deque

def count_paths_dag(n, edges, src, dst):
    g = [[] for _ in range(n)]
    indeg = [0] * n
    for u, v in edges:
        g[u].append(v)
        indeg[v] += 1
    q = deque([i for i in range(n) if indeg[i] == 0])
    topo = []
    while q:
        u = q.popleft(); topo.append(u)
        for v in g[u]:
            indeg[v] -= 1
            if indeg[v] == 0:
                q.append(v)

    dp = [0] * n
    dp[src] = 1
    for u in topo:
        for v in g[u]:
            dp[v] += dp[u]
    return dp[dst]

print(count_paths_dag(5, [(0,1),(0,2),(1,3),(2,3),(3,4)], 0, 4))  # 2
```

---

## 3) Shortest Path in DAG

### Question
Shortest distances from source in DAG (weights can be negative).

### Input
`n=4, edges=[(0,1,1),(0,2,4),(1,2,-2),(2,3,2)], src=0`

### Output
`[0,1,-1,1]`

### Procedure
| node | dist |
|---:|---:|
|0|0|
|1|1|
|2|min(4,1-2)=-1|
|3|-1+2=1|

```python
from collections import deque

def shortest_path_dag(n, edges, src):
    g = [[] for _ in range(n)]
    indeg = [0] * n
    for u, v, w in edges:
        g[u].append((v, w)); indeg[v] += 1
    q = deque([i for i in range(n) if indeg[i] == 0])
    topo = []
    while q:
        u = q.popleft(); topo.append(u)
        for v, _ in g[u]:
            indeg[v] -= 1
            if indeg[v] == 0: q.append(v)
    INF = 10**9
    dp = [INF] * n
    dp[src] = 0
    for u in topo:
        if dp[u] == INF: continue
        for v, w in g[u]:
            dp[v] = min(dp[v], dp[u] + w)
    return dp

print(shortest_path_dag(4, [(0,1,1),(0,2,4),(1,2,-2),(2,3,2)], 0))  # [0,1,-1,1]
```

---

## 4) Hamiltonian Path in Graph (bitmask DP)

### Question
Is there path visiting every node once?

### Input
`adj=[[0,1,1,0],[1,0,1,1],[1,1,0,1],[0,1,1,0]]`

### Output
`True`

### Procedure
`dp[mask][i]` possible to end at i with visited mask.

```python
def has_hamiltonian_path(adj):
    n=len(adj)
    N=1<<n
    dp=[[False]*n for _ in range(N)]
    for i in range(n): dp[1<<i][i]=True
    for mask in range(N):
        for i in range(n):
            if not dp[mask][i]: continue
            for j in range(n):
                if mask&(1<<j)==0 and adj[i][j]:
                    dp[mask|(1<<j)][j]=True
    full=N-1
    return any(dp[full][i] for i in range(n))

print(has_hamiltonian_path([[0,1,1,0],[1,0,1,1],[1,1,0,1],[0,1,1,0]]))  # True
```

---

## 5) DP on State Graph (shortest supersequence style)

### Question
Minimum string containing both "ab" and "ba" as subsequence (state graph idea).

### Input
`a="ab", b="ba"`

### Output
`3` ("aba")

### Procedure
BFS/DP over states (i matched in a, j matched in b).

```python
from collections import deque

def shortest_common_supersequence_len(a,b):
    n,m=len(a),len(b)
    q=deque([(0,0,0)]) # i,j,len
    seen={(0,0)}
    while q:
        i,j,l=q.popleft()
        if i==n and j==m: return l
        for ch in set([a[i] if i<n else None, b[j] if j<m else None]):
            if ch is None: continue
            ni=i+1 if i<n and a[i]==ch else i
            nj=j+1 if j<m and b[j]==ch else j
            if (ni,nj) not in seen:
                seen.add((ni,nj)); q.append((ni,nj,l+1))

print(shortest_common_supersequence_len("ab","ba"))  # 3
```
