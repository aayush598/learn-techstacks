# P06 — Bipartite Graphs and Graph Coloring (Easy)

## Bipartite graph
A graph is bipartite if we can split nodes into 2 groups such that every edge goes between groups (no edge inside same group).

Easy test: try 2-coloring. If conflict happens, not bipartite.
A graph is bipartite iff it has no odd-length cycle.

---

## 1) Bipartite check using BFS

### Question
Is the graph bipartite?

### Input
`n=4, edges=[(0,1),(1,2),(2,3),(3,0)]`

### Output
`True` (square, even cycle)

```python
from collections import deque


def is_bipartite_bfs(n, edges):
    graph = {i: [] for i in range(n)}
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    color = {}  # node -> 0 or 1

    for start in range(n):
        if start in color:
            continue

        queue = deque([start])
        color[start] = 0

        while queue:
            node = queue.popleft()

            for neighbor in graph[node]:
                if neighbor not in color:
                    color[neighbor] = 1 - color[node]
                    queue.append(neighbor)
                elif color[neighbor] == color[node]:
                    return False

    return True


# Example
print(is_bipartite_bfs(4, [(0, 1), (1, 2), (2, 3), (3, 0)]))  # True
print(is_bipartite_bfs(3, [(0, 1), (1, 2), (2, 0)]))          # False (odd cycle)
```

---

## 2) Bipartite check using DFS

### Question
Same problem using DFS.

### Input
`n=3, edges=[(0,1),(1,2),(2,0)]`

### Output
`False`

```python
def is_bipartite_dfs(n, edges):
    graph = {i: [] for i in range(n)}
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    color = {}

    def dfs(node, node_color):
        color[node] = node_color

        for neighbor in graph[node]:
            if neighbor not in color:
                if not dfs(neighbor, 1 - node_color):
                    return False
            elif color[neighbor] == node_color:
                return False

        return True

    for node in range(n):
        if node not in color:
            if not dfs(node, 0):
                return False

    return True


# Example
print(is_bipartite_dfs(4, [(0, 1), (1, 2), (2, 3), (3, 0)]))  # True
```

---

## 3) Possible bipartition (grouping with dislikes)

### Question
People must be split into 2 groups. Some pairs dislike each other and cannot be in same group.

### Easy explanation
This is exactly graph bipartite check: edge = dislike.

### Input
`n=4, dislikes=[[1,2],[1,3],[2,4]]`

### Output
`True`

```python
from collections import deque


def possible_bipartition(n, dislikes):
    graph = {i: [] for i in range(1, n + 1)}
    for a, b in dislikes:
        graph[a].append(b)
        graph[b].append(a)

    color = {}

    for start in range(1, n + 1):
        if start in color:
            continue

        queue = deque([start])
        color[start] = 0

        while queue:
            node = queue.popleft()
            for nei in graph[node]:
                if nei not in color:
                    color[nei] = 1 - color[node]
                    queue.append(nei)
                elif color[nei] == color[node]:
                    return False

    return True


# Example
print(possible_bipartition(4, [[1, 2], [1, 3], [2, 4]]))  # True
```

---

## 4) M-Coloring (backtracking)

### Question
Can we color graph nodes using at most `m` colors so adjacent nodes have different colors?

### Input
`n=4, edges=[(0,1),(1,2),(2,3),(3,0),(0,2)], m=3`

### Output
`True`

```python
def can_color_graph(n, edges, m):
    graph = {i: [] for i in range(n)}
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    color = [0] * n  # 0 means no color

    def is_safe(node, c):
        for neighbor in graph[node]:
            if color[neighbor] == c:
                return False
        return True

    def solve(node_index):
        if node_index == n:
            return True

        for c in range(1, m + 1):
            if is_safe(node_index, c):
                color[node_index] = c
                if solve(node_index + 1):
                    return True
                color[node_index] = 0  # backtrack

        return False

    return solve(0)


# Example
print(can_color_graph(4, [(0, 1), (1, 2), (2, 3), (3, 0), (0, 2)], 3))  # True
```

## Common mistakes
- forgetting disconnected components
- using only 2 colors when problem asks for m colors
- not resetting color during backtracking
