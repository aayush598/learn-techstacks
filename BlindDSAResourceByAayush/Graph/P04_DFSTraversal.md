# P04 — Graph Traversal: DFS (Easy)

## DFS idea
DFS (Depth-First Search) goes as deep as possible first, then backtracks.

Use:
- recursion (easy)
- stack (iterative, safer for deep graphs)

Good for:
- connected components
- cycle detection
- path existence
- backtracking on graphs/grids

---

## 1) Recursive DFS traversal

### Question
Traverse graph using DFS from node 0.

### Input
`n=5, edges=[(0,1),(0,2),(1,3),(1,4)]`

### Output
One DFS order: `[0, 1, 3, 4, 2]` (order can vary by neighbor order)

```python
def dfs_traversal(n, edges, start):
    graph = {i: [] for i in range(n)}
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    visited = set()
    order = []

    def dfs(node):
        visited.add(node)
        order.append(node)

        for neighbor in graph[node]:
            if neighbor not in visited:
                dfs(neighbor)

    dfs(start)
    return order


# Example
print(dfs_traversal(5, [(0, 1), (0, 2), (1, 3), (1, 4)], 0))
```

---

## 2) Iterative DFS

### Question
Do DFS without recursion.

### Easy explanation
Use stack. Last pushed node is processed first.

### Input
same graph

### Output
DFS order (may differ): `[0,2,1,4,3]`

```python
def dfs_iterative(n, edges, start):
    graph = {i: [] for i in range(n)}
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    visited = set()
    stack = [start]
    order = []

    while stack:
        node = stack.pop()
        if node in visited:
            continue

        visited.add(node)
        order.append(node)

        # reverse so left neighbor is processed first (optional)
        for neighbor in reversed(graph[node]):
            if neighbor not in visited:
                stack.append(neighbor)

    return order


# Example
print(dfs_iterative(5, [(0, 1), (0, 2), (1, 3), (1, 4)], 0))
```

---

## 3) DFS for connected components

### Question
Count components in disconnected graph.

### Input
`n=7, edges=[(0,1),(1,2),(3,4),(5,6)]`

### Output
`3`

```python
def count_components_dfs(n, edges):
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
print(count_components_dfs(7, [(0, 1), (1, 2), (3, 4), (5, 6)]))  # 3
```

---

## 4) Path existence using DFS

### Question
Can we reach target from source?

### Input
`n=4, edges=[(0,1),(1,2)], source=0, target=3`

### Output
`False`

```python
def path_exists_dfs(n, edges, source, target):
    graph = {i: [] for i in range(n)}
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    visited = set()

    def dfs(node):
        if node == target:
            return True
        visited.add(node)

        for neighbor in graph[node]:
            if neighbor not in visited:
                if dfs(neighbor):
                    return True
        return False

    return dfs(source)


# Example
print(path_exists_dfs(4, [(0, 1), (1, 2)], 0, 2))  # True
print(path_exists_dfs(4, [(0, 1), (1, 2)], 0, 3))  # False
```

---

## 5) Flood fill using DFS (grid)

### Question
Change color of starting pixel and all connected same-color pixels.

### Input
`image=[[1,1,1],[1,1,0],[1,0,1]], sr=1, sc=1, new_color=2`

### Output
`[[2,2,2],[2,2,0],[2,0,1]]`

```python
def flood_fill(image, sr, sc, new_color):
    rows = len(image)
    cols = len(image[0])
    start_color = image[sr][sc]

    if start_color == new_color:
        return image

    def dfs(r, c):
        if r < 0 or r >= rows or c < 0 or c >= cols:
            return
        if image[r][c] != start_color:
            return

        image[r][c] = new_color

        dfs(r + 1, c)
        dfs(r - 1, c)
        dfs(r, c + 1)
        dfs(r, c - 1)

    dfs(sr, sc)
    return image


# Example
print(flood_fill([[1, 1, 1], [1, 1, 0], [1, 0, 1]], 1, 1, 2))
```

## DFS notes
- Time: `O(V + E)` with adjacency list.
- Space: visited + recursion/stack.
- For deep graphs in Python, recursion may hit limit; use iterative DFS or `sys.setrecursionlimit`.
