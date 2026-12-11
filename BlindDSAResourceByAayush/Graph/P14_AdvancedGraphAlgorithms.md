# P14 — Advanced Graph Algorithms (Easy Intro)

This part gives interview-friendly basics of advanced graph topics.

---

## 1) Eulerian Path/Circuit

### Question
When can we traverse every edge exactly once?

### Easy explanation
For undirected connected graph (ignoring isolated nodes):
- **Eulerian circuit**: all degrees even.
- **Eulerian path**: exactly 0 or 2 nodes have odd degree.

### Input
degrees `[2,2,2,2]`

### Output
`Circuit possible`

```python
def eulerian_type_undirected(degrees):
    odd = sum(1 for d in degrees if d % 2 == 1)
    if odd == 0:
        return "Eulerian circuit"
    if odd == 2:
        return "Eulerian path"
    return "None"


# Example
print(eulerian_type_undirected([2, 2, 2, 2]))  # Eulerian circuit
print(eulerian_type_undirected([1, 2, 2, 1]))  # Eulerian path
```

---

## 2) Hierholzer's Algorithm (Eulerian circuit)

### Question
Find Euler circuit in directed graph where in-degree == out-degree.

### Input
edges `[(0,1),(1,2),(2,0)]`

### Output
`[0,1,2,0]`

```python
def euler_circuit_directed(n, edges):
    graph = {i: [] for i in range(n)}
    for u, v in edges:
        graph[u].append(v)

    stack = [0]
    path = []

    # use edges once
    while stack:
        node = stack[-1]
        if graph[node]:
            next_node = graph[node].pop()
            stack.append(next_node)
        else:
            path.append(stack.pop())

    path.reverse()
    return path


# Example
print(euler_circuit_directed(3, [(0, 1), (1, 2), (2, 0)]))  # [0, 1, 2, 0]
```

---

## 3) Hamiltonian Path (backtracking)

### Question
Visit every node exactly once.

### Easy explanation
Try paths using DFS/backtracking. If stuck, backtrack.

### Input
`n=4, edges=[(0,1),(1,2),(2,3),(3,0)]`

### Output
One path: `[0,1,2,3]`

```python
def hamiltonian_path(n, edges):
    graph = {i: [] for i in range(n)}
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    path = [0]
    visited = set([0])

    def dfs(node):
        if len(path) == n:
            return True

        for nei in graph[node]:
            if nei not in visited:
                visited.add(nei)
                path.append(nei)

                if dfs(nei):
                    return True

                # backtrack
                path.pop()
                visited.remove(nei)

        return False

    if dfs(0):
        return path
    return []


# Example
print(hamiltonian_path(4, [(0, 1), (1, 2), (2, 3), (3, 0)]))
```

---

## 4) A* Search (idea + simple grid code)

### Question
Find shortest path faster than Dijkstra by using heuristic.

### Easy explanation
A* score: `f = g + h`
- `g` = actual cost from start
- `h` = estimated cost to goal (heuristic)

For grid, Manhattan distance is common heuristic.

```python
import heapq


def astar_grid(grid):
    rows = len(grid)
    cols = len(grid[0])
    start = (0, 0)
    goal = (rows - 1, cols - 1)

    def heuristic(r, c):
        # Manhattan distance
        return abs(goal[0] - r) + abs(goal[1] - c)

    heap = [(heuristic(0, 0), 0, 0, 0)]  # f, g, r, c
    visited = set()

    while heap:
        f, g, r, c = heapq.heappop(heap)
        if (r, c) in visited:
            continue
        visited.add((r, c))

        if (r, c) == goal:
            return g

        for dr, dc in [(1, 0), (-1, 0), (0, 1), (0, -1)]:
            nr, nc = r + dr, c + dc
            if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == 0:
                new_g = g + 1
                new_f = new_g + heuristic(nr, nc)
                heapq.heappush(heap, (new_f, new_g, nr, nc))

    return -1


# Example
print(astar_grid([[0, 0, 0], [1, 1, 0], [0, 0, 0]]))  # 4
```

---

## 5) Max Flow (concept)

### Easy explanation
Max flow = maximum amount that can be sent from source to sink.
- Ford-Fulkerson: augmenting paths.
- Edmonds-Karp: BFS to find shortest augmenting path.
- Bipartite matching can be modeled as max flow.

For interviews, usually know:
- what max flow means
- when to model as flow
- Edmonds-Karp complexity `O(VE^2)`

```python
# Concept-only placeholder (full Edmonds-Karp is longer)
# Model: source -> left nodes -> right nodes -> sink, capacity 1
print("Use max flow when capacity/connections limit choices")
```
