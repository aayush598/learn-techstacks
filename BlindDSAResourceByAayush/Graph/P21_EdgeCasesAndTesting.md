# P21 — Edge Cases and Testing (Easy)

## Why edge cases matter
Many graph solutions fail not on normal cases, but on small/special cases.

---

## 1) Edge case checklist

- empty graph
- single node
- no edges
- disconnected graph
- self-loop
- parallel/duplicate edges
- directed vs undirected input
- negative edge weights
- zero-weight edges
- negative cycle
- multiple shortest paths
- isolated nodes
- invalid source/target
- deep DFS recursion
- disconnected components for MST (should return impossible/forest)

---

## 2) Test disconnected graph

### Question
Graph has 2 components. Traversal from 0 should not visit all.

```python
from collections import deque


def bfs(graph, start):
    visited = set([start])
    q = deque([start])
    order = []
    while q:
        node = q.popleft()
        order.append(node)
        for nei in graph.get(node, []):
            if nei not in visited:
                visited.add(nei)
                q.append(nei)
    return order


graph = {0: [1], 1: [0], 2: [3], 3: [2]}
print(bfs(graph, 0))  # [0, 1]
```

---

## 3) Test cycle edge cases

```python
def has_cycle_directed(n, edges):
    graph = {i: [] for i in range(n)}
    for u, v in edges:
        graph[u].append(v)
    state = [0] * n

    def dfs(node):
        state[node] = 1
        for nei in graph[node]:
            if state[nei] == 1:
                return True
            if state[nei] == 0 and dfs(nei):
                return True
        state[node] = 2
        return False

    return any(state[i] == 0 and dfs(i) for i in range(n))


# self-loop
print(has_cycle_directed(1, [(0, 0)]))  # True
# two nodes no cycle
print(has_cycle_directed(2, [(0, 1)]))  # False
```

---

## 4) Test invalid source / unreachable target

```python
import heapq


def dijkstra(n, edges, source):
    graph = {i: [] for i in range(n)}
    for u, v, w in edges:
        graph[u].append((v, w))
        graph[v].append((u, w))

    INF = 10**15
    dist = [INF] * n
    if source < 0 or source >= n:
        return dist

    dist[source] = 0
    heap = [(0, source)]
    while heap:
        d, node = heapq.heappop(heap)
        if d > dist[node]:
            continue
        for nei, w in graph[node]:
            nd = d + w
            if nd < dist[nei]:
                dist[nei] = nd
                heapq.heappush(heap, (nd, nei))
    return dist


# unreachable node stays INF
print(dijkstra(3, [(0, 1, 5)], 0))  # [0, 5, 1000000000000000]
```

---

## 5) Test negative cycle (Bellman-Ford)

```python
def bellman_ford(n, edges, source):
    INF = 10**15
    dist = [INF] * n
    dist[source] = 0

    for _ in range(n - 1):
        for u, v, w in edges:
            if dist[u] != INF and dist[u] + w < dist[v]:
                dist[v] = dist[u] + w

    for u, v, w in edges:
        if dist[u] != INF and dist[u] + w < dist[v]:
            return None
    return dist


# negative cycle 0->1->2->0
print(bellman_ford(3, [(0, 1, 1), (1, 2, -1), (2, 0, -1)], 0))  # None
```

---

## 6) Small test harness

```python
def run_tests():
    assert has_cycle_directed(2, [(0, 1), (1, 0)]) is True
    assert has_cycle_directed(2, [(0, 1)]) is False
    assert bellman_ford(2, [(0, 1, 5)], 0) == [0, 5]
    print("all tests passed")


run_tests()
```

## Testing habit
Always test:
- sample
- smallest input
- disconnected case
- one tricky case (cycle/negative/duplicate)
- large-shape case (line graph / deep graph)
