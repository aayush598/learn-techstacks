# P22 — Difficulty Ladder (Graph Practice Roadmap)

## Goal
Practice in order. Do not jump to advanced flow/matching before BFS/DFS/shortest paths/DSU are strong.

---

## Beginner (build base)

### Focus
- graph representation
- BFS / DFS
- connected components
- basic cycle detection
- grid traversal

### Problems
1. Build adjacency list from edges
2. BFS traversal
3. DFS traversal
4. Number of connected components
5. Path exists in graph
6. Number of islands
7. Flood fill
8. Max area of island
9. Shortest path in unweighted graph
10. Rotten oranges

```python
# Beginner template: BFS
from collections import deque

def bfs(graph, start):
    q = deque([start])
    seen = {start}
    while q:
        node = q.popleft()
        for nei in graph.get(node, []):
            if nei not in seen:
                seen.add(nei)
                q.append(nei)
    return seen

print(bfs({0:[1],1:[0,2],2:[1]}, 0))
```

---

## Intermediate (core interview level)

### Focus
- topological sort
- bipartite check
- Dijkstra
- DSU
- MST basics
- grid shortest path

### Problems
1. Course schedule I/II
2. Topological sort (Kahn/DFS)
3. Is graph bipartite?
4. Number of provinces
5. Redundant connection
6. Dijkstra shortest path
7. Network delay time
8. Cheapest flights within K stops (BFS/DP style)
9. Min cost to connect all points
10. Shortest path in binary matrix

```python
# Intermediate template: topological sort
from collections import deque

def topo(n, edges):
    g = {i: [] for i in range(n)}
    indeg = [0] * n
    for u, v in edges:
        g[u].append(v)
        indeg[v] += 1
    q = deque([i for i in range(n) if indeg[i] == 0])
    order = []
    while q:
        node = q.popleft()
        order.append(node)
        for nei in g[node]:
            indeg[nei] -= 1
            if indeg[nei] == 0:
                q.append(nei)
    return order if len(order) == n else []

print(topo(3, [(0,1),(1,2)]))
```

---

## Advanced

### Focus
- Bellman-Ford
- Floyd-Warshall
- SCC / bridges / articulation points
- 0-1 BFS
- graph DP on DAG

### Problems
1. Bellman-Ford negative cycle detection
2. Floyd-Warshall all-pairs shortest path
3. Bridges in graph
4. Articulation points
5. Kosaraju SCC
6. 0-1 BFS
7. Shortest path in DAG
8. Longest path in DAG
9. Word ladder
10. Minimum effort path

```python
# Advanced template: Bellman-Ford
def bellman_ford(n, edges, src):
    INF = 10**15
    dist = [INF] * n
    dist[src] = 0
    for _ in range(n - 1):
        for u, v, w in edges:
            if dist[u] != INF and dist[u] + w < dist[v]:
                dist[v] = dist[u] + w
    for u, v, w in edges:
        if dist[u] != INF and dist[u] + w < dist[v]:
            return None
    return dist

print(bellman_ford(3, [(0,1,4),(1,2,3)], 0))
```

---

## Expert (after core is strong)

### Focus
- Eulerian path/circuit
- bitmask DP (TSP/Hamiltonian)
- A*
- max flow / matching
- Johnson's algorithm

### Problems
1. Reconstruct itinerary (Eulerian path)
2. Hamiltonian path backtracking
3. TSP bitmask DP
4. A* pathfinding
5. Minimum cost maximum flow (concept/practice)

```python
# Expert template: bitmask DP state shape
# dp[mask][i] = best answer visiting nodes in mask ending at i
mask = 0b1011
i = 0
print(bin(mask), i)
```

## Practice target
- 60 beginner
- 70 intermediate
- 50 advanced
- 20 expert
= 200 problems
