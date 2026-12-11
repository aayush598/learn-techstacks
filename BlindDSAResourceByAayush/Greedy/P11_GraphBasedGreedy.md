# P11 — Graph-Based Greedy

---

## 1) Dijkstra (min distance greedy)

### Question
Shortest path distances from source.

### Input
`n=5, edges=[(0,1,2),(0,2,4),(1,2,1),(1,3,7),(2,4,3),(3,4,1)], src=0`

### Output
`[0,2,3,9,6]`

```python
import heapq

def dijkstra(n,edges,src):
    g=[[] for _ in range(n)]
    for u,v,w in edges:
        g[u].append((v,w)); g[v].append((u,w))
    INF=10**18
    dist=[INF]*n; dist[src]=0
    pq=[(0,src)]
    while pq:
        d,u=heapq.heappop(pq)
        if d!=dist[u]: continue
        for v,w in g[u]:
            nd=d+w
            if nd<dist[v]: dist[v]=nd; heapq.heappush(pq,(nd,v))
    return dist

print(dijkstra(5,[(0,1,2),(0,2,4),(1,2,1),(1,3,7),(2,4,3),(3,4,1)],0))
```

---

## 2) Prim's MST

### Question
Minimum cost to connect all nodes.

### Input
`n=3, edges weighted graph`

### Output
MST weight

```python
import heapq

def prim(n,edges):
    g=[[] for _ in range(n)]
    for u,v,w in edges: g[u].append((v,w)); g[v].append((u,w))
    seen=[False]*n
    pq=[(0,0)] # weight,node
    cost=0
    while pq and sum(seen)<n:
        w,u=heapq.heappop(pq)
        if seen[u]: continue
        seen[u]=True; cost+=w
        for v,wt in g[u]:
            if not seen[v]: heapq.heappush(pq,(wt,v))
    return cost

print(prim(3,[(0,1,5),(1,2,3),(0,2,1)]))  # 4
```

---

## 3) Kruskal's MST

### Question
MST by picking smallest edges with DSU.

### Input
`n=4, edges=[(0,1,10),(0,2,6),(0,3,5),(1,3,15),(2,3,4)]`

### Output
`19`

```python
class DSU:
    def __init__(self,n):
        self.p=list(range(n)); self.r=[0]*n
    def find(self,x):
        while self.p[x]!=x:
            self.p[x]=self.p[self.p[x]]; x=self.p[x]
        return x
    def union(self,a,b):
        a,b=self.find(a),self.find(b)
        if a==b: return False
        if self.r[a]<self.r[b]: a,b=b,a
        self.p[b]=a
        if self.r[a]==self.r[b]: self.r[a]+=1
        return True

def kruskal(n,edges):
    edges=sorted(edges, key=lambda x:x[2])
    dsu=DSU(n); cost=0
    for u,v,w in edges:
        if dsu.union(u,v): cost+=w
    return cost

print(kruskal(4,[(0,1,10),(0,2,6),(0,3,5),(1,3,15),(2,3,4)]))  # 19
```
