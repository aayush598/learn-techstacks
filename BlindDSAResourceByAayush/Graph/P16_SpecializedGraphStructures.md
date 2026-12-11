# P16 — Specialized Graph Structures (Easy)

## 1) DAG (Directed Acyclic Graph)

### Question
Check if directed graph is a DAG.

### Easy explanation
DAG = directed graph with no cycle.
So just run cycle detection.

### Input
`n=4, edges=[(0,1),(1,2),(2,3)]`

### Output
`True`

```python
def is_dag(n, edges):
    graph = {i: [] for i in range(n)}
    for u, v in edges:
        graph[u].append(v)

    state = [0] * n  # 0 unvisited, 1 visiting, 2 done

    def dfs(node):
        state[node] = 1
        for nei in graph[node]:
            if state[nei] == 1:
                return False
            if state[nei] == 0 and not dfs(nei):
                return False
        state[node] = 2
        return True

    for node in range(n):
        if state[node] == 0:
            if not dfs(node):
                return False
    return True


# Example
print(is_dag(4, [(0, 1), (1, 2), (2, 3)]))  # True
print(is_dag(3, [(0, 1), (1, 2), (2, 0)]))  # False
```

---

## 2) Tree as special graph

### Question
Check if undirected graph is a tree.

### Easy explanation
Tree conditions:
- connected
- exactly `n-1` edges
- no cycle

### Input
`n=5, edges=[(0,1),(0,2),(1,3),(1,4)]`

### Output
`True`

```python
def is_tree(n, edges):
    if len(edges) != n - 1:
        return False

    graph = {i: [] for i in range(n)}
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    visited = set()

    def dfs(node, parent):
        visited.add(node)
        for nei in graph[node]:
            if nei == parent:
                continue
            if nei in visited:
                return False
            if not dfs(nei, node):
                return False
        return True

    if not dfs(0, -1):
        return False
    return len(visited) == n


# Example
print(is_tree(5, [(0, 1), (0, 2), (1, 3), (1, 4)]))  # True
```

---

## 3) Bipartite graph

### Easy explanation
Nodes can be split into 2 colors with no same-color edge.

```python
from collections import deque


def is_bipartite(n, edges):
    graph = {i: [] for i in range(n)}
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    color = {}
    for start in range(n):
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


print(is_bipartite(4, [(0, 1), (1, 2), (2, 3), (3, 0)]))  # True
```

---

## 4) Functional graph (each node has one outgoing edge)

### Question
Follow next pointers until cycle.

### Input
`next_node=[1,2,0,4,5,3]`

### Output
`cycle starting at 3 has length 3`

```python
def functional_graph_cycle(next_node):
    n = len(next_node)
    visited = [0] * n  # 0 new, 1 visiting, 2 done
    cycle_length = 0

    def dfs(node):
        nonlocal cycle_length
        if visited[node] == 1:
            # found cycle, count length
            cur = node
            count = 1
            cur = next_node[cur]
            while cur != node:
                count += 1
                cur = next_node[cur]
            cycle_length = count
            return
        if visited[node] == 2:
            return

        visited[node] = 1
        dfs(next_node[node])
        visited[node] = 2

    for i in range(n):
        if visited[i] == 0:
            dfs(i)
        if cycle_length:
            break

    return cycle_length


# Example
print(functional_graph_cycle([1, 2, 0, 4, 5, 3]))  # 3
```

---

## 5) Implicit graph / state-transition graph

### Question
Minimum steps from number `x` to `y` using operations `+1` and `*2`.

### Easy explanation
We don't build full graph. We generate neighbors on the fly.

### Input
`x=2, y=10`

### Output
`3` (2->4->5->10)

```python
from collections import deque


def min_steps_number(x, y):
    queue = deque([(x, 0)])
    visited = set([x])

    while queue:
        value, steps = queue.popleft()
        if value == y:
            return steps

        for next_value in (value + 1, value * 2):
            if 0 < next_value <= 2 * y and next_value not in visited:
                visited.add(next_value)
                queue.append((next_value, steps + 1))

    return -1


# Example
print(min_steps_number(2, 10))  # 3
```

## Quick reference
| Structure | Key property |
|---|---|
| DAG | directed, no cycle |
| Tree | connected, no cycle, n-1 edges |
| Bipartite | 2-colorable, no odd cycle |
| Functional graph | outdegree 1 per node |
| Implicit graph | neighbors generated on demand |
