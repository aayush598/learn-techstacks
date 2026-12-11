# P07 — Topological Sorting (Easy)

## What is topological sort?
Topological order is a linear order of nodes in a **Directed Acyclic Graph (DAG)** such that for every edge `u -> v`, `u` comes before `v`.

Used for:
- course prerequisites
- task scheduling
- dependency resolution
- build systems

If graph has a cycle, topological order is not possible.

---

## 1) Kahn's Algorithm (BFS / indegree)

### Question
Return a topological order of courses.

### Easy explanation
A node with indegree 0 has no prerequisite now.
Take it first, remove its edges, and reduce indegree of neighbors.

### Input
`n=6, edges=[(5,2),(5,0),(4,0),(4,1),(2,3),(3,1)]` (u -> v)

### Output
One valid order: `[4, 5, 2, 0, 3, 1]`

```python
from collections import deque


def topo_sort_kahn(n, edges):
    graph = {i: [] for i in range(n)}
    indegree = [0] * n

    for u, v in edges:
        graph[u].append(v)
        indegree[v] += 1

    queue = deque()
    for node in range(n):
        if indegree[node] == 0:
            queue.append(node)

    order = []

    while queue:
        node = queue.popleft()
        order.append(node)

        for neighbor in graph[node]:
            indegree[neighbor] -= 1
            if indegree[neighbor] == 0:
                queue.append(neighbor)

    if len(order) != n:
        return []  # cycle exists
    return order


# Example
print(topo_sort_kahn(6, [(5, 2), (5, 0), (4, 0), (4, 1), (2, 3), (3, 1)]))
```

---

## 2) DFS-based Topological Sort

### Question
Same problem using DFS.

### Easy explanation
After visiting all children of a node, add node to result.
Reverse result at end.

### Input
same

### Output
one valid topological order

```python
def topo_sort_dfs(n, edges):
    graph = {i: [] for i in range(n)}
    for u, v in edges:
        graph[u].append(v)

    visited = set()
    order = []

    def dfs(node):
        visited.add(node)

        for neighbor in graph[node]:
            if neighbor not in visited:
                dfs(neighbor)

        # all dependencies done, add node
        order.append(node)

    for node in range(n):
        if node not in visited:
            dfs(node)

    order.reverse()
    return order


# Example
print(topo_sort_dfs(6, [(5, 2), (5, 0), (4, 0), (4, 1), (2, 3), (3, 1)]))
```

---

## 3) Course Schedule (can finish?)

### Question
You have `numCourses` and prerequisites `[a,b]` meaning take `b` before `a`.
Can you finish all courses?

### Input
`numCourses=2, prerequisites=[[1,0]]`

### Output
`True`

### Input 2
`numCourses=2, prerequisites=[[1,0],[0,1]]`

### Output 2
`False`

```python
from collections import deque


def can_finish(num_courses, prerequisites):
    graph = {i: [] for i in range(num_courses)}
    indegree = [0] * num_courses

    for course, prereq in prerequisites:
        graph[prereq].append(course)
        indegree[course] += 1

    queue = deque([i for i in range(num_courses) if indegree[i] == 0])
    completed = 0

    while queue:
        node = queue.popleft()
        completed += 1

        for next_course in graph[node]:
            indegree[next_course] -= 1
            if indegree[next_course] == 0:
                queue.append(next_course)

    return completed == num_courses


# Example
print(can_finish(2, [[1, 0]]))         # True
print(can_finish(2, [[1, 0], [0, 1]])) # False
```

---

## 4) Course Schedule II (return order)

### Question
Return one valid course order. If impossible, return empty list.

### Input
`numCourses=4, prerequisites=[[1,0],[2,0],[3,1],[3,2]]`

### Output
`[0,2,1,3]` or `[0,1,2,3]`

```python
from collections import deque


def find_order(num_courses, prerequisites):
    graph = {i: [] for i in range(num_courses)}
    indegree = [0] * num_courses

    for course, prereq in prerequisites:
        graph[prereq].append(course)
        indegree[course] += 1

    queue = deque([i for i in range(num_courses) if indegree[i] == 0])
    order = []

    while queue:
        course = queue.popleft()
        order.append(course)

        for next_course in graph[course]:
            indegree[next_course] -= 1
            if indegree[next_course] == 0:
                queue.append(next_course)

    if len(order) == num_courses:
        return order
    return []


# Example
print(find_order(4, [[1, 0], [2, 0], [3, 1], [3, 2]]))
```

## Common mistakes
- reversing edge direction in prerequisites
- forgetting cycle check
- not including nodes with no edges
