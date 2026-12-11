# P03 — Graph Traversal: BFS (Easy)

## BFS idea
BFS (Breadth-First Search) visits nodes level by level.
Use a **queue** (FIFO).

Best for:
- shortest path in unweighted graph
- minimum steps
- level order traversal

---

## 1) BFS traversal from source

### Question
Traverse graph in BFS order starting from node 0.

### Input
`n=5, edges=[(0,1),(0,2),(1,3),(2,4)]`

### Output
`[0, 1, 2, 3, 4]`

```python
from collections import deque


def bfs_traversal(n, edges, start):
    graph = {i: [] for i in range(n)}
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    visited = set([start])
    queue = deque([start])
    order = []

    while queue:
        node = queue.popleft()
        order.append(node)

        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)

    return order


# Example
print(bfs_traversal(5, [(0, 1), (0, 2), (1, 3), (2, 4)], 0))
```

---

## 2) Shortest path in unweighted graph

### Question
Find minimum number of edges from source to target.

### Easy explanation
In unweighted graph, BFS gives shortest path because it explores nearest nodes first.

### Input
`n=6, edges=[(0,1),(0,2),(1,3),(2,3),(3,4),(4,5)], source=0, target=5`

### Output
`4`

```python
from collections import deque


def shortest_distance_unweighted(n, edges, source, target):
    graph = {i: [] for i in range(n)}
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    distance = {source: 0}
    queue = deque([source])

    while queue:
        node = queue.popleft()

        if node == target:
            return distance[node]

        for neighbor in graph[node]:
            if neighbor not in distance:
                distance[neighbor] = distance[node] + 1
                queue.append(neighbor)

    return -1


# Example
print(shortest_distance_unweighted(6, [(0, 1), (0, 2), (1, 3), (2, 3), (3, 4), (4, 5)], 0, 5))  # 4
```

---

## 3) Path reconstruction using BFS

### Question
Return actual shortest path, not just distance.

### Input
same graph, source=0, target=5

### Output
`[0, 1, 3, 4, 5]` (one possible)

```python
from collections import deque


def shortest_path(n, edges, source, target):
    graph = {i: [] for i in range(n)}
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    parent = {source: None}
    queue = deque([source])

    while queue:
        node = queue.popleft()
        if node == target:
            break

        for neighbor in graph[node]:
            if neighbor not in parent:
                parent[neighbor] = node
                queue.append(neighbor)

    if target not in parent:
        return []

    # rebuild path from target to source
    path = []
    current = target
    while current is not None:
        path.append(current)
        current = parent[current]

    path.reverse()
    return path


# Example
print(shortest_path(6, [(0, 1), (0, 2), (1, 3), (2, 3), (3, 4), (4, 5)], 0, 5))
```

---

## 4) Multi-source BFS (Rotten Oranges)

### Question
Grid has 0=empty, 1=fresh orange, 2=rotten orange.
Every minute rotten orange makes adjacent fresh orange rotten.
Return minimum minutes to rot all, or -1.

### Easy explanation
Start BFS from all rotten oranges at same time (multi-source).

### Input
`[[2,1,1],[1,1,0],[0,1,1]]`

### Output
`4`

```python
from collections import deque


def oranges_rotting(grid):
    rows = len(grid)
    cols = len(grid[0])
    queue = deque()
    fresh_count = 0

    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == 2:
                queue.append((r, c, 0))  # row, col, minutes
            elif grid[r][c] == 1:
                fresh_count += 1

    minutes = 0
    directions = [(1, 0), (-1, 0), (0, 1), (0, -1)]

    while queue:
        r, c, minutes = queue.popleft()

        for dr, dc in directions:
            nr, nc = r + dr, c + dc
            if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == 1:
                grid[nr][nc] = 2
                fresh_count -= 1
                queue.append((nr, nc, minutes + 1))

    if fresh_count == 0:
        return minutes
    return -1


# Example
print(oranges_rotting([[2, 1, 1], [1, 1, 0], [0, 1, 1]]))  # 4
```

---

## 5) BFS on grid (shortest path in binary matrix)

### Question
In grid, 0 = can pass, 1 = blocked. Move in 4 directions.
Find shortest path length from top-left to bottom-right.

### Input
`grid=[[0,0,0],[1,1,0],[1,1,0]]`

### Output
`5` (path length in cells)

```python
from collections import deque


def shortest_path_binary_matrix(grid):
    rows = len(grid)
    cols = len(grid[0])

    if grid[0][0] == 1 or grid[rows - 1][cols - 1] == 1:
        return -1

    queue = deque([(0, 0, 1)])  # row, col, path_length
    visited = set([(0, 0)])
    directions = [(1, 0), (-1, 0), (0, 1), (0, -1)]

    while queue:
        r, c, dist = queue.popleft()

        if r == rows - 1 and c == cols - 1:
            return dist

        for dr, dc in directions:
            nr, nc = r + dr, c + dc
            if 0 <= nr < rows and 0 <= nc < cols:
                if grid[nr][nc] == 0 and (nr, nc) not in visited:
                    visited.add((nr, nc))
                    queue.append((nr, nc, dist + 1))

    return -1


# Example
print(shortest_path_binary_matrix([[0, 0, 0], [1, 1, 0], [1, 1, 0]]))  # 5
```

## Common mistakes
- forgetting `visited` when pushing to queue (causes repeats)
- using BFS for weighted graphs (use Dijkstra instead)
- not handling disconnected graph when traversal from all nodes is needed
