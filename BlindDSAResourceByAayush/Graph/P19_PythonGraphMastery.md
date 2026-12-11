# P19 — Python-Specific Graph Mastery (Easy)

## 1) Best default data structures

```python
from collections import defaultdict, deque
import heapq

# adjacency list
graph = defaultdict(list)
graph[1].append(2)

# visited set (fast O(1) average)
visited = set()
visited.add(1)

# BFS queue
queue = deque([1])

# min-heap for Dijkstra/Prim
heap = []
heapq.heappush(heap, (0, 1))  # (distance, node)
print(graph[1], 1 in visited, queue[0], heap[0])
```

---

## 2) Build graph safely

### Question
Build directed/undirected graph from edge list.

```python
def build_graph(n, edges, directed=False):
    graph = [[] for _ in range(n)]  # faster than dict for 0..n-1

    for edge in edges:
        u, v = edge[0], edge[1]
        graph[u].append(v)
        if not directed:
            graph[v].append(u)

    return graph


# Example
print(build_graph(3, [(0, 1), (1, 2)]))
```

---

## 3) BFS template

```python
from collections import deque


def bfs(graph, start):
    visited = [False] * len(graph)
    queue = deque([start])
    visited[start] = True
    order = []

    while queue:
        node = queue.popleft()
        order.append(node)

        for nei in graph[node]:
            if not visited[nei]:
                visited[nei] = True
                queue.append(nei)

    return order


print(bfs([[1, 2], [0], [0]], 0))
```

---

## 4) DFS template (recursive + safe limit)

```python
import sys
sys.setrecursionlimit(10**6)


def dfs(graph, start):
    visited = [False] * len(graph)
    order = []

    def dfs_node(node):
        visited[node] = True
        order.append(node)
        for nei in graph[node]:
            if not visited[nei]:
                dfs_node(nei)

    dfs_node(start)
    return order


print(dfs([[1, 2], [0], [0]], 0))
```

---

## 5) Dijkstra template

```python
import heapq


def dijkstra(graph, source):
    # graph[u] = [(v, weight), ...]
    INF = 10**15
    dist = [INF] * len(graph)
    dist[source] = 0

    heap = [(0, source)]
    while heap:
        cur_dist, node = heapq.heappop(heap)
        if cur_dist > dist[node]:
            continue  # stale heap entry

        for nei, weight in graph[node]:
            new_dist = cur_dist + weight
            if new_dist < dist[nei]:
                dist[nei] = new_dist
                heapq.heappush(heap, (new_dist, nei))

    return dist


graph = [[(1, 2), (2, 5)], [(2, 1)], []]
print(dijkstra(graph, 0))  # [0, 2, 3]
```

---

## 6) DSU template

```python
class DSU:
    def __init__(self, n):
        self.parent = list(range(n))
        self.size = [1] * n

    def find(self, x):
        while self.parent[x] != x:
            self.parent[x] = self.parent[self.parent[x]]  # path halving
            x = self.parent[x]
        return x

    def union(self, a, b):
        ra, rb = self.find(a), self.find(b)
        if ra == rb:
            return False
        if self.size[ra] < self.size[rb]:
            ra, rb = rb, ra
        self.parent[rb] = ra
        self.size[ra] += self.size[rb]
        return True


dsu = DSU(3)
print(dsu.union(0, 1))  # True
print(dsu.union(1, 0))  # False
```

---

## 7) Grid BFS template

```python
from collections import deque


def grid_bfs(grid, sr, sc):
    rows, cols = len(grid), len(grid[0])
    q = deque([(sr, sc)])
    visited = [[False] * cols for _ in range(rows)]
    visited[sr][sc] = True

    directions = [(1, 0), (-1, 0), (0, 1), (0, -1)]
    while q:
        r, c = q.popleft()
        for dr, dc in directions:
            nr, nc = r + dr, c + dc
            if 0 <= nr < rows and 0 <= nc < cols and not visited[nr][nc]:
                if grid[nr][nc] == 0:
                    visited[nr][nc] = True
                    q.append((nr, nc))

    return visited


print(grid_bfs([[0, 0], [1, 0]], 0, 0))
```

## Common Python mistakes
- using list as queue with `pop(0)` (slow)
- forgetting `if cur_dist > dist[node]: continue` in Dijkstra
- recursion depth error in DFS on large graphs
- using mutable default args like `def f(x, g=[]):`
- not converting 1-based input to 0-based consistently
