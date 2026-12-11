# P18 — Graph Problem-Solving Patterns (Easy)

## How to recognize the pattern

| If problem says... | Think... |
|---|---|
| minimum steps in unweighted graph/grid | BFS |
| can we reach / count groups | DFS/BFS/DSU |
| prerequisites / ordering | Topological sort |
| shortest path with positive weights | Dijkstra |
| negative weights | Bellman-Ford |
| connect all with minimum cost | MST (Kruskal/Prim) |
| two groups / no conflicts | Bipartite check |
| cycle in dependencies | Directed cycle detection |
| dynamic connectivity | DSU |

---

## 1) Reachability pattern

### Question
Can node `target` be reached from `source`?

### Code
```python
from collections import deque


def reachable(graph, source, target):
    visited = set([source])
    queue = deque([source])

    while queue:
        node = queue.popleft()
        if node == target:
            return True
        for nei in graph.get(node, []):
            if nei not in visited:
                visited.add(nei)
                queue.append(nei)

    return False


# Example
graph = {0: [1], 1: [2], 2: [], 3: [4], 4: []}
print(reachable(graph, 0, 2))  # True
print(reachable(graph, 0, 4))  # False
```

---

## 2) Multi-source BFS pattern

### Question
Nearest distance from any source cell.

### Input
grid where `0` is source, `-1` blocked, `INF` empty

```python
from collections import deque


def multi_source_bfs(grid):
    rows, cols = len(grid), len(grid[0])
    INF = 10**9
    dist = [[INF] * cols for _ in range(rows)]
    queue = deque()

    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == 0:
                dist[r][c] = 0
                queue.append((r, c))

    directions = [(1, 0), (-1, 0), (0, 1), (0, -1)]
    while queue:
        r, c = queue.popleft()
        for dr, dc in directions:
            nr, nc = r + dr, c + dc
            if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] != -1:
                if dist[nr][nc] > dist[r][c] + 1:
                    dist[nr][nc] = dist[r][c] + 1
                    queue.append((nr, nc))

    return dist


# Example
grid = [[0, -1, 10**9], [10**9, 10**9, 10**9], [10**9, -1, 0]]
print(multi_source_bfs(grid))
```

---

## 3) Topological sort + DP pattern

### Question
Count paths / longest path in DAG.

```python
from collections import deque


def longest_path_dag(n, edges, source):
    graph = {i: [] for i in range(n)}
    indegree = [0] * n
    for u, v, w in edges:
        graph[u].append((v, w))
        indegree[v] += 1

    q = deque([i for i in range(n) if indegree[i] == 0])
    topo = []
    while q:
        node = q.popleft()
        topo.append(node)
        for nei, _ in graph[node]:
            indegree[nei] -= 1
            if indegree[nei] == 0:
                q.append(nei)

    NEG = -10**15
    dp = [NEG] * n
    dp[source] = 0
    for node in topo:
        if dp[node] == NEG:
            continue
        for nei, w in graph[node]:
            dp[nei] = max(dp[nei], dp[node] + w)
    return dp


print(longest_path_dag(4, [(0, 1, 1), (1, 2, 2), (0, 2, 5), (2, 3, 1)], 0))
```

---

## 4) DSU pattern

### Question
Add edges and answer connectivity / count components.

```python
class DSU:
    def __init__(self, n):
        self.parent = list(range(n))
        self.components = n

    def find(self, x):
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]

    def union(self, a, b):
        ra, rb = self.find(a), self.find(b)
        if ra == rb:
            return False
        self.parent[rb] = ra
        self.components -= 1
        return True


dsu = DSU(4)
dsu.union(0, 1)
dsu.union(2, 3)
print(dsu.components)  # 2
```

---

## 5) Graph + Binary Search pattern

### Question
Minimize maximum edge weight/cost on path.

### Easy explanation
Binary search answer `x`; check if path exists using only edges with weight <= `x`.

```python
from collections import deque


def can_reach_with_limit(n, edges, source, target, limit):
    graph = {i: [] for i in range(n)}
    for u, v, w in edges:
        if w <= limit:
            graph[u].append(v)
            graph[v].append(u)

    q = deque([source])
    seen = {source}
    while q:
        node = q.popleft()
        if node == target:
            return True
        for nei in graph[node]:
            if nei not in seen:
                seen.add(nei)
                q.append(nei)
    return False


def minimize_max_edge(n, edges, source, target):
    lo, hi = 0, max(w for _, _, w in edges)
    ans = hi
    while lo <= hi:
        mid = (lo + hi) // 2
        if can_reach_with_limit(n, edges, source, target, mid):
            ans = mid
            hi = mid - 1
        else:
            lo = mid + 1
    return ans


# Example
edges = [(0, 1, 1), (1, 2, 3), (0, 2, 5)]
print(minimize_max_edge(3, edges, 0, 2))  # 3
```

## Common combinations
- Graph + heap: Dijkstra, Prim
- Graph + DP: DAG DP, bitmask DP
- Graph + DSU: Kruskal, components
- Graph + binary search: minimum feasible maximum
- Graph + BFS states: shortest path with extra condition
