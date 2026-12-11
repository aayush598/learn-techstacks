# P11 — Connected Components and Connectivity (Easy)

## Main ideas
- **Connected components** (undirected): groups reachable from each other.
- **SCC (Strongly Connected Components)** (directed): every node in component can reach every other node following direction.
- **Bridge**: edge whose removal increases components.
- **Articulation point**: node whose removal increases components.

---

## 1) Connected components (undirected)

### Question
Return all connected components.

### Input
`n=5, edges=[(0,1),(1,2),(3,4)]`

### Output
`[[0,1,2],[3,4]]`

```python
def connected_components(n, edges):
    graph = {i: [] for i in range(n)}
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    visited = set()
    components = []

    def dfs(node, group):
        visited.add(node)
        group.append(node)
        for neighbor in graph[node]:
            if neighbor not in visited:
                dfs(neighbor, group)

    for node in range(n):
        if node not in visited:
            group = []
            dfs(node, group)
            components.append(group)

    return components


# Example
print(connected_components(5, [(0, 1), (1, 2), (3, 4)]))
```

---

## 2) Kosaraju's Algorithm for SCC

### Question
Find SCCs in directed graph.

### Easy explanation
1. DFS to get finish order.
2. Reverse graph.
3. Process nodes in reverse finish order and collect SCC.

### Input
`n=5, edges=[(1,0),(0,2),(2,1),(0,3),(3,4)]`

### Output
`[[4],[3],[0,2,1]]` (order may vary)

```python
def kosaraju_scc(n, edges):
    graph = {i: [] for i in range(n)}
    reverse_graph = {i: [] for i in range(n)}

    for u, v in edges:
        graph[u].append(v)
        reverse_graph[v].append(u)

    visited = set()
    finish_order = []

    def dfs1(node):
        visited.add(node)
        for nei in graph[node]:
            if nei not in visited:
                dfs1(nei)
        finish_order.append(node)

    for node in range(n):
        if node not in visited:
            dfs1(node)

    visited.clear()
    sccs = []

    def dfs2(node, component):
        visited.add(node)
        component.append(node)
        for nei in reverse_graph[node]:
            if nei not in visited:
                dfs2(nei, component)

    for node in reversed(finish_order):
        if node not in visited:
            component = []
            dfs2(node, component)
            sccs.append(component)

    return sccs


# Example
print(kosaraju_scc(5, [(1, 0), (0, 2), (2, 1), (0, 3), (3, 4)]))
```

---

## 3) Bridges in graph (Tarjan idea)

### Question
Find critical connections (bridges).

### Easy explanation
Track discovery time and low-link value.
Edge (u,v) is bridge if `low[v] > disc[u]`.

### Input
`n=4, connections=[[0,1],[1,2],[2,0],[1,3]]`

### Output
`[[1,3]]`

```python
def critical_connections(n, connections):
    graph = {i: [] for i in range(n)}
    for u, v in connections:
        graph[u].append(v)
        graph[v].append(u)

    disc = [-1] * n
    low = [-1] * n
    time = 0
    bridges = []

    def dfs(node, parent):
        nonlocal time
        disc[node] = low[node] = time
        time += 1

        for nei in graph[node]:
            if nei == parent:
                continue
            if disc[nei] == -1:
                dfs(nei, node)
                low[node] = min(low[node], low[nei])

                if low[nei] > disc[node]:
                    bridges.append([node, nei])
            else:
                # back edge
                low[node] = min(low[node], disc[nei])

    for node in range(n):
        if disc[node] == -1:
            dfs(node, -1)

    return bridges


# Example
print(critical_connections(4, [[0, 1], [1, 2], [2, 0], [1, 3]]))  # [[1, 3]]
```

---

## 4) Articulation points

### Question
Find nodes whose removal disconnects graph.

### Easy explanation
Node is articulation point if:
- root of DFS tree has 2+ children, or
- non-root node has child with `low[child] >= disc[node]`.

### Input
`n=5, edges=[(0,1),(1,2),(2,0),(1,3),(3,4)]`

### Output
`{1,3}`

```python
def articulation_points(n, edges):
    graph = {i: [] for i in range(n)}
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    disc = [-1] * n
    low = [-1] * n
    time = 0
    points = set()

    def dfs(node, parent):
        nonlocal time
        disc[node] = low[node] = time
        time += 1
        children = 0

        for nei in graph[node]:
            if nei == parent:
                continue
            if disc[nei] == -1:
                children += 1
                dfs(nei, node)
                low[node] = min(low[node], low[nei])

                if parent == -1 and children > 1:
                    points.add(node)
                if parent != -1 and low[nei] >= disc[node]:
                    points.add(node)
            else:
                low[node] = min(low[node], disc[nei])

    for node in range(n):
        if disc[node] == -1:
            dfs(node, -1)

    return points


# Example
print(articulation_points(5, [(0, 1), (1, 2), (2, 0), (1, 3), (3, 4)]))
```

## Common mistakes
- forgetting parent check in undirected graph
- mixing bridge and articulation point conditions
- not handling disconnected graph
