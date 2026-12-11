# P09 — Minimum Spanning Tree (MST) (Easy)

## What is MST?
A spanning tree connects all vertices with no cycle.
MST = spanning tree with minimum total edge weight.

Works for connected, undirected, weighted graphs.
If graph is disconnected, we get a minimum spanning forest.

---

## 1) Kruskal's Algorithm

### Question
Find MST total cost.

### Easy explanation
Sort edges by smallest weight first.
Add edge if it connects two different components (use DSU).

### Input
`n=4, edges=[(0,1,10),(0,2,6),(0,3,5),(1,3,15),(2,3,4)]` as `(u,v,w)`

### Output
`19` (edges 2-3(4), 0-3(5), 0-1(10))

```python
class DSU:
    def __init__(self, n):
        self.parent = list(range(n))
        self.rank = [0] * n

    def find(self, x):
        # find leader/parent
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])  # path compression
        return self.parent[x]

    def union(self, a, b):
        root_a = self.find(a)
        root_b = self.find(b)

        if root_a == root_b:
            return False  # already connected

        # union by rank
        if self.rank[root_a] < self.rank[root_b]:
            self.parent[root_a] = root_b
        elif self.rank[root_a] > self.rank[root_b]:
            self.parent[root_b] = root_a
        else:
            self.parent[root_b] = root_a
            self.rank[root_a] += 1

        return True


def kruskal_mst(n, edges):
    # sort by weight
    edges_sorted = sorted(edges, key=lambda x: x[2])
    dsu = DSU(n)

    mst_cost = 0
    mst_edges = []

    for u, v, weight in edges_sorted:
        if dsu.union(u, v):
            mst_cost += weight
            mst_edges.append((u, v, weight))

        if len(mst_edges) == n - 1:
            break

    return mst_cost, mst_edges


# Example
edges = [(0, 1, 10), (0, 2, 6), (0, 3, 5), (1, 3, 15), (2, 3, 4)]
print(kruskal_mst(4, edges))
# (19, [(2, 3, 4), (0, 3, 5), (0, 1, 10)])
```

---

## 2) Prim's Algorithm

### Question
Find MST cost using Prim's algorithm.

### Easy explanation
Grow MST from one node.
Always pick minimum weight edge that connects MST to a new node.
Use min-heap.

### Input
same graph

### Output
`19`

```python
import heapq


def prim_mst(n, edges):
    graph = {i: [] for i in range(n)}
    for u, v, w in edges:
        graph[u].append((v, w))
        graph[v].append((u, w))

    visited = set()
    min_heap = [(0, 0)]  # (weight, node)
    mst_cost = 0

    while min_heap and len(visited) < n:
        weight, node = heapq.heappop(min_heap)

        if node in visited:
            continue

        visited.add(node)
        mst_cost += weight

        for neighbor, edge_weight in graph[node]:
            if neighbor not in visited:
                heapq.heappush(min_heap, (edge_weight, neighbor))

    if len(visited) != n:
        return None  # disconnected graph
    return mst_cost


# Example
edges = [(0, 1, 10), (0, 2, 6), (0, 3, 5), (1, 3, 15), (2, 3, 4)]
print(prim_mst(4, edges))  # 19
```

---

## 3) Min Cost to Connect All Points

### Question
Points on plane. Cost to connect two points = Manhattan distance.
Find minimum cost to connect all points.

### Input
`points=[[0,0],[2,2],[3,10],[5,2],[7,0]]`

### Output
`20`

```python
import heapq


def min_cost_connect_points(points):
    n = len(points)
    visited = set()
    min_heap = [(0, 0)]  # (cost, point_index)
    total_cost = 0

    while len(visited) < n:
        cost, i = heapq.heappop(min_heap)
        if i in visited:
            continue

        visited.add(i)
        total_cost += cost

        x1, y1 = points[i]
        for j in range(n):
            if j not in visited:
                x2, y2 = points[j]
                distance = abs(x1 - x2) + abs(y1 - y2)
                heapq.heappush(min_heap, (distance, j))

    return total_cost


# Example
print(min_cost_connect_points([[0, 0], [2, 2], [3, 10], [5, 2], [7, 0]]))  # 20
```

---

## 4) Kruskal vs Prim

| Kruskal | Prim |
|---|---|
| Sort all edges | Grow from one node |
| Good for sparse graphs | Good with heap/adjacency list |
| Uses DSU | Uses min-heap |
| Easy for edge list input | Easy for graph/list input |

## Common mistakes
- forgetting graph may be disconnected
- using Kruskal without DSU
- not skipping visited nodes in Prim heap
