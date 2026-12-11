# P12 — Advanced DFS Concepts (Easy)

## Why advanced DFS?
Normal DFS tells us reachability. Advanced DFS stores extra info:
- discovery/finish time
- low-link values
- entry/exit times (Euler tour)
- subtree intervals

These help with bridges, articulation points, SCC, and tree queries.

---

## 1) DFS timestamps (discovery and finish time)

### Question
Record when DFS enters and leaves each node.

### Input
`n=4, edges=[(0,1),(1,2),(0,3)]`

### Output
discovery/finish times (one possible):
`disc={0:0,1:1,2:2,3:4}, finish={2:3,1:4,3:5,0:6}`

```python
def dfs_timestamps(n, edges, start=0):
    graph = {i: [] for i in range(n)}
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    visited = set()
    disc = {}
    finish = {}
    time = 0

    def dfs(node):
        nonlocal time
        visited.add(node)
        disc[node] = time
        time += 1

        for nei in graph[node]:
            if nei not in visited:
                dfs(nei)

        finish[node] = time
        time += 1

    dfs(start)
    return disc, finish


# Example
print(dfs_timestamps(4, [(0, 1), (1, 2), (0, 3)], 0))
```

---

## 2) Euler tour (entry/exit array)

### Question
Flatten a tree DFS order for subtree queries.

### Easy explanation
When entering node, record it. This gives an order where each subtree is a continuous range.

### Input
Tree edges `[(1,2),(1,3),(2,4),(2,5)]` (1-based)

### Output
Euler order `[1,2,4,5,3]`

```python
def euler_tour(tree, root):
    visited = set()
    order = []

    def dfs(node):
        visited.add(node)
        order.append(node)

        for nei in tree.get(node, []):
            if nei not in visited:
                dfs(nei)

    dfs(root)
    return order


# Example
tree = {1: [2, 3], 2: [1, 4, 5], 3: [1], 4: [2], 5: [2]}
print(euler_tour(tree, 1))  # [1, 2, 4, 5, 3]
```

---

## 3) Subtree size using DFS

### Question
For each node in rooted tree, find subtree size.

### Input
root=1, edges `[(1,2),(1,3),(2,4),(2,5)]`

### Output
`{4:1,5:1,2:3,3:1,1:5}`

```python
def subtree_sizes(n, edges, root=1):
    graph = {i: [] for i in range(1, n + 1)}
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    size = {}

    def dfs(node, parent):
        size[node] = 1
        for nei in graph[node]:
            if nei == parent:
                continue
            dfs(nei, node)
            size[node] += size[nei]

    dfs(root, -1)
    return size


# Example
print(subtree_sizes(5, [(1, 2), (1, 3), (2, 4), (2, 5)], 1))
```

---

## 4) Iterative DFS to avoid recursion limit

### Question
DFS on deep graph safely in Python.

### Easy explanation
Use explicit stack.

```python
def iterative_dfs(graph, start):
    visited = set()
    stack = [start]
    order = []

    while stack:
        node = stack.pop()
        if node in visited:
            continue

        visited.add(node)
        order.append(node)

        for nei in reversed(graph.get(node, [])):
            if nei not in visited:
                stack.append(nei)

    return order


# Example
graph = {1: [2, 3], 2: [4], 3: [], 4: []}
print(iterative_dfs(graph, 1))
```

## Key note
In Python, deep recursion can fail with `RecursionError`. For large/deep graphs, prefer iterative DFS or increase recursion limit carefully.
