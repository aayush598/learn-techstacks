# P01 — Graph Fundamentals (Easy)

## What is a graph?
A graph is a set of nodes (vertices) connected by edges.

- Nodes = things (cities, people, courses)
- Edges = connections (roads, friendship, prerequisites)

---

## 1) Build a simple undirected graph

### Question
Create a graph with 4 nodes and edges: (0,1), (1,2), (2,3).

### Easy explanation
Undirected edge means both sides are connected.
If 0-1 exists, then 0 can go to 1 and 1 can go to 0.

### Input
`n = 4`, `edges = [(0,1),(1,2),(2,3)]`

### Output
`{0:[1], 1:[0,2], 2:[1,3], 3:[2]}`

```python
def build_undirected_graph(n, edges):
    graph = {i: [] for i in range(n)}

    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    return graph


# Example
print(build_undirected_graph(4, [(0, 1), (1, 2), (2, 3)]))
```

---

## 2) Degree of vertices

### Question
Find degree of each node in an undirected graph.

### Easy explanation
Degree = number of neighbors connected to a node.

### Input
`edges = [(0,1),(1,2),(2,3),(2,0)]`, `n=4`

### Output
`[2,2,3,1]` (degree of node 0..3)

```python
def vertex_degrees(n, edges):
    degree = [0] * n

    for u, v in edges:
        degree[u] += 1
        degree[v] += 1

    return degree


# Example
print(vertex_degrees(4, [(0, 1), (1, 2), (2, 3), (2, 0)]))  # [2, 2, 3, 1]
```

---

## 3) Directed graph in-degree and out-degree

### Question
For directed edges, compute in-degree and out-degree.

### Easy explanation
- out-degree: how many edges go out from node
- in-degree: how many edges come into node

### Input
`n=4, edges=[(0,1),(0,2),(2,3)]`

### Output
`out=[2,0,1,0], in=[0,1,1,1]`

```python
def in_out_degree(n, edges):
    in_degree = [0] * n
    out_degree = [0] * n

    for from_node, to_node in edges:
        out_degree[from_node] += 1
        in_degree[to_node] += 1

    return in_degree, out_degree


# Example
in_degree, out_degree = in_out_degree(4, [(0, 1), (0, 2), (2, 3)])
print(in_degree)   # [0, 1, 1, 1]
print(out_degree)  # [2, 0, 1, 0]
```

---

## 4) Check if path exists (walk/path basics)

### Question
Is there any path from source to target?

### Easy explanation
Start from source and visit neighbors. If we reach target, path exists.

### Input
`n=5, edges=[(0,1),(1,2),(3,4)], source=0, target=2`

### Output
`True`

```python
from collections import deque


def has_path(n, edges, source, target):
    graph = {i: [] for i in range(n)}
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    visited = set([source])
    queue = deque([source])

    while queue:
        node = queue.popleft()
        if node == target:
            return True

        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)

    return False


# Example
print(has_path(5, [(0, 1), (1, 2), (3, 4)], 0, 2))  # True
print(has_path(5, [(0, 1), (1, 2), (3, 4)], 0, 4))  # False
```

---

## 5) Connected components count

### Question
Count how many separate groups (components) are in an undirected graph.

### Easy explanation
A component is a group where every node can reach every other node in that group.

### Input
`n=5, edges=[(0,1),(1,2),(3,4)]`

### Output
`2` (components: {0,1,2} and {3,4})

```python
def count_components(n, edges):
    graph = {i: [] for i in range(n)}
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    visited = set()
    components = 0

    def dfs(node):
        visited.add(node)
        for neighbor in graph[node]:
            if neighbor not in visited:
                dfs(neighbor)

    for node in range(n):
        if node not in visited:
            components += 1
            dfs(node)

    return components


# Example
print(count_components(5, [(0, 1), (1, 2), (3, 4)]))  # 2
```
