# P08 — Shortest Path Algorithms (Easy)

## Which algorithm to use?
| Situation | Use |
|---|---|
| Unweighted graph | BFS |
| Weighted graph, no negative weights | Dijkstra |
| Negative weights possible | Bellman-Ford |
| All-pairs shortest paths | Floyd-Warshall |
| DAG | Topological order + relaxation |
| 0/1 weights | 0-1 BFS |

---

## 1) Dijkstra (shortest path from source)

### Question
Find shortest distance from source node to all nodes (non-negative weights).

### Easy explanation
Always expand the node with currently smallest known distance.
Use min-heap.

### Input
`n=5, edges=[(0,1,2),(0,2,4),(1,2,1),(1,3,7),(2,4,3),(3,4,1)], source=0`

### Output
distances `{0:0,1:2,2:3,3:9,4:6}`

```python
import heapq


def dijkstra(n, edges, source):
    graph = {i: [] for i in range(n)}
    for u, v, w in edges:
        graph[u].append((v, w))
        graph[v].append((u, w))  # remove for directed

    INF = 10**15
    dist = [INF] * n
    dist[source] = 0

    min_heap = [(0, source)]  # (distance, node)

    while min_heap:
        current_dist, node = heapq.heappop(min_heap)

        # old entry in heap
        if current_dist > dist[node]:
            continue

        for neighbor, weight in graph[node]:
            new_dist = current_dist + weight
            if new_dist < dist[neighbor]:
                dist[neighbor] = new_dist
                heapq.heappush(min_heap, (new_dist, neighbor))

    return dist


# Example
edges = [(0, 1, 2), (0, 2, 4), (1, 2, 1), (1, 3, 7), (2, 4, 3), (3, 4, 1)]
print(dijkstra(5, edges, 0))  # [0, 2, 3, 9, 6]
```

---

## 2) Path reconstruction (Dijkstra)

### Question
Return shortest path from source to target.

### Input
same graph, source=0, target=4

### Output
`[0, 1, 2, 4]`

```python
import heapq


def shortest_path_dijkstra(n, edges, source, target):
    graph = {i: [] for i in range(n)}
    for u, v, w in edges:
        graph[u].append((v, w))
        graph[v].append((u, w))

    INF = 10**15
    dist = [INF] * n
    parent = [-1] * n
    dist[source] = 0

    heap = [(0, source)]

    while heap:
        current_dist, node = heapq.heappop(heap)
        if current_dist > dist[node]:
            continue
        if node == target:
            break

        for nei, w in graph[node]:
            new_dist = current_dist + w
            if new_dist < dist[nei]:
                dist[nei] = new_dist
                parent[nei] = node
                heapq.heappush(heap, (new_dist, nei))

    if dist[target] == INF:
        return []

    path = []
    cur = target
    while cur != -1:
        path.append(cur)
        cur = parent[cur]
    path.reverse()
    return path


# Example
edges = [(0, 1, 2), (0, 2, 4), (1, 2, 1), (1, 3, 7), (2, 4, 3), (3, 4, 1)]
print(shortest_path_dijkstra(5, edges, 0, 4))  # [0, 1, 2, 4]
```

---

## 3) Bellman-Ford (handles negative weights)

### Question
Find shortest distances from source. Also detect negative cycle.

### Easy explanation
Relax all edges `V-1` times.
If we can still relax on Vth time, negative cycle exists.

### Input
`n=5, edges=[(0,1,-1),(0,2,4),(1,2,3),(1,3,2),(1,4,2),(3,2,5),(3,1,1),(4,3,-3)]`

### Output
distances from 0: `[0,-1,2,-2,1]`

```python
def bellman_ford(n, edges, source):
    INF = 10**15
    dist = [INF] * n
    dist[source] = 0

    # relax edges V-1 times
    for _ in range(n - 1):
        updated = False
        for u, v, w in edges:
            if dist[u] != INF and dist[u] + w < dist[v]:
                dist[v] = dist[u] + w
                updated = True
        if not updated:
            break

    # check negative cycle
    for u, v, w in edges:
        if dist[u] != INF and dist[u] + w < dist[v]:
            return None  # negative cycle

    return dist


# Example
edges = [(0, 1, -1), (0, 2, 4), (1, 2, 3), (1, 3, 2), (1, 4, 2), (3, 2, 5), (3, 1, 1), (4, 3, -3)]
print(bellman_ford(5, edges, 0))  # [0, -1, 2, -2, 1]
```

---

## 4) Floyd-Warshall (all-pairs shortest path)

### Question
Find shortest distance between every pair of nodes.

### Easy explanation
Try each node `k` as middle point:
`dist[i][j] = min(dist[i][j], dist[i][k] + dist[k][j])`

### Input
`graph matrix` (INF means no edge)

### Output
all-pairs distance matrix

```python
def floyd_warshall(matrix):
    n = len(matrix)
    INF = 10**15

    dist = [row[:] for row in matrix]
    for i in range(n):
        for j in range(n):
            if i != j and dist[i][j] == 0:
                # if using 0 as "no edge", convert to INF (except diagonal)
                pass

    for k in range(n):
        for i in range(n):
            for j in range(n):
                if dist[i][k] != INF and dist[k][j] != INF:
                    dist[i][j] = min(dist[i][j], dist[i][k] + dist[k][j])

    return dist


# Example
INF = 10**15
matrix = [
    [0, 3, INF, 7],
    [8, 0, 2, INF],
    [5, INF, 0, 1],
    [2, INF, INF, 0]
]
print(floyd_warshall(matrix))
```

---

## 5) 0-1 BFS

### Question
Shortest path when edge weights are only 0 or 1.

### Easy explanation
Use deque:
- weight 0 edge -> push left
- weight 1 edge -> push right

### Input
`n=4, edges=[(0,1,0),(0,2,1),(1,2,1),(2,3,0)], source=0`

### Output
`[0,0,1,1]`

```python
from collections import deque


def zero_one_bfs(n, edges, source):
    graph = {i: [] for i in range(n)}
    for u, v, w in edges:
        graph[u].append((v, w))
        graph[v].append((u, w))

    INF = 10**15
    dist = [INF] * n
    dist[source] = 0
    dq = deque([source])

    while dq:
        node = dq.popleft()

        for neighbor, weight in graph[node]:
            new_dist = dist[node] + weight
            if new_dist < dist[neighbor]:
                dist[neighbor] = new_dist
                if weight == 0:
                    dq.appendleft(neighbor)
                else:
                    dq.append(neighbor)

    return dist


# Example
print(zero_one_bfs(4, [(0, 1, 0), (0, 2, 1), (1, 2, 1), (2, 3, 0)], 0))  # [0, 0, 1, 1]
```

## Common mistakes
- using Dijkstra with negative edges
- not skipping stale heap entries
- forgetting disconnected nodes (distance stays INF)
