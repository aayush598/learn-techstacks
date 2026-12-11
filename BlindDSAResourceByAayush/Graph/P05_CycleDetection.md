# P05 — Cycle Detection (Easy)

## What is a cycle?
A cycle is a path that starts and ends at the same node.

---

## 1) Cycle in undirected graph (DFS)

### Question
Check if undirected graph has a cycle.

### Easy explanation
While doing DFS, if we see a visited neighbor that is not our parent, there is a cycle.

### Input
`n=4, edges=[(0,1),(1,2),(2,3),(3,1)]`

### Output
`True`

```python
def has_cycle_undirected(n, edges):
    graph = {i: [] for i in range(n)}
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    visited = set()

    def dfs(node, parent):
        visited.add(node)

        for neighbor in graph[node]:
            if neighbor not in visited:
                if dfs(neighbor, node):
                    return True
            elif neighbor != parent:
                # visited neighbor that is not parent => cycle
                return True

        return False

    for node in range(n):
        if node not in visited:
            if dfs(node, -1):
                return True

    return False


# Example
print(has_cycle_undirected(4, [(0, 1), (1, 2), (2, 3), (3, 1)]))  # True
print(has_cycle_undirected(4, [(0, 1), (1, 2), (2, 3)]))          # False
```

---

## 2) Cycle in directed graph (DFS colors/states)

### Question
Check if directed graph has a cycle.

### Easy explanation
Use 3 states:
- 0 = unvisited
- 1 = visiting (in current DFS path)
- 2 = done

If we reach a node in state 1, we found a back edge => cycle.

### Input
`n=4, edges=[(0,1),(1,2),(2,0),(2,3)]`

### Output
`True`

```python
def has_cycle_directed(n, edges):
    graph = {i: [] for i in range(n)}
    for u, v in edges:
        graph[u].append(v)

    state = [0] * n  # 0=unvisited, 1=visiting, 2=done

    def dfs(node):
        state[node] = 1

        for neighbor in graph[node]:
            if state[neighbor] == 1:
                return True
            if state[neighbor] == 0 and dfs(neighbor):
                return True

        state[node] = 2
        return False

    for node in range(n):
        if state[node] == 0:
            if dfs(node):
                return True

    return False


# Example
print(has_cycle_directed(4, [(0, 1), (1, 2), (2, 0), (2, 3)]))  # True
print(has_cycle_directed(4, [(0, 1), (1, 2), (2, 3)]))          # False
```

---

## 3) Cycle detection using Kahn's algorithm (directed)

### Question
Can topological sort process all nodes?

### Easy explanation
If graph has a cycle, Kahn's algorithm cannot remove all nodes.

### Input
`n=4, edges=[(0,1),(1,2),(2,0),(2,3)]`

### Output
`True` (cycle exists)

```python
from collections import deque


def has_cycle_kahn(n, edges):
    graph = {i: [] for i in range(n)}
    indegree = [0] * n

    for u, v in edges:
        graph[u].append(v)
        indegree[v] += 1

    queue = deque([i for i in range(n) if indegree[i] == 0])
    processed = 0

    while queue:
        node = queue.popleft()
        processed += 1

        for neighbor in graph[node]:
            indegree[neighbor] -= 1
            if indegree[neighbor] == 0:
                queue.append(neighbor)

    return processed != n


# Example
print(has_cycle_kahn(4, [(0, 1), (1, 2), (2, 0), (2, 3)]))  # True
```

---

## 4) Find a cycle (return one cycle)

### Question
Return nodes of one cycle if it exists.

### Input
directed edges `[(0,1),(1,2),(2,1),(2,3)]`

### Output
`[1,2,1]` (one cycle)

```python
def find_cycle_directed(n, edges):
    graph = {i: [] for i in range(n)}
    for u, v in edges:
        graph[u].append(v)

    state = [0] * n
    parent = [-1] * n

    def dfs(node):
        state[node] = 1

        for neighbor in graph[node]:
            if state[neighbor] == 0:
                parent[neighbor] = node
                result = dfs(neighbor)
                if result:
                    return result
            elif state[neighbor] == 1:
                # build cycle
                cycle = [neighbor, node]
                cur = node
                while cur != neighbor:
                    cur = parent[cur]
                    cycle.append(cur)
                cycle.reverse()
                return cycle

        state[node] = 2
        return None

    for node in range(n):
        if state[node] == 0:
            result = dfs(node)
            if result:
                return result

    return []


# Example
print(find_cycle_directed(4, [(0, 1), (1, 2), (2, 1), (2, 3)]))
```

## Common mistakes
- In undirected graph, do not treat parent as cycle.
- In directed graph, visited alone is not enough; use 3 states.
- Check all components, not only node 0.
