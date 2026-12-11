# P15 — Graph DP and State-Space Problems (Easy)

## When to use Graph DP?
Use DP when a graph problem asks for:
- shortest/longest path in DAG
- number of paths
- best answer with state (node + mask + cost etc.)

State-space graph means:
- each "state" is a node
- valid moves are edges

---

## 1) Shortest path in DAG

### Question
Find shortest distance from source in a DAG.

### Easy explanation
DAG has no cycles, so process nodes in topological order.
When we visit a node, relax its outgoing edges.

### Input
`n=6, edges=[(0,1,2),(0,4,1),(1,2,3),(4,2,2),(4,5,4),(2,3,6),(5,3,1)], source=0`

### Output
`[0,2,3,6,1,5]`

```python
from collections import deque


def shortest_path_dag(n, edges, source):
    graph = {i: [] for i in range(n)}
    indegree = [0] * n

    for u, v, w in edges:
        graph[u].append((v, w))
        indegree[v] += 1

    # topological order
    queue = deque([i for i in range(n) if indegree[i] == 0])
    topo = []
    while queue:
        node = queue.popleft()
        topo.append(node)
        for nei, _ in graph[node]:
            indegree[nei] -= 1
            if indegree[nei] == 0:
                queue.append(nei)

    INF = 10**15
    dist = [INF] * n
    dist[source] = 0

    for node in topo:
        if dist[node] == INF:
            continue
        for nei, weight in graph[node]:
            if dist[node] + weight < dist[nei]:
                dist[nei] = dist[node] + weight

    return dist


# Example
edges = [(0, 1, 2), (0, 4, 1), (1, 2, 3), (4, 2, 2), (4, 5, 4), (2, 3, 6), (5, 3, 1)]
print(shortest_path_dag(6, edges, 0))  # [0, 2, 3, 6, 1, 5]
```

---

## 2) Longest path in DAG

### Question
Find longest path distance from source in DAG.

### Easy explanation
Same as shortest path in DAG, but maximize.

### Input
same graph

### Output
longest distances

```python
from collections import deque


def longest_path_dag(n, edges, source):
    graph = {i: [] for i in range(n)}
    indegree = [0] * n
    for u, v, w in edges:
        graph[u].append((v, w))
        indegree[v] += 1

    queue = deque([i for i in range(n) if indegree[i] == 0])
    topo = []
    while queue:
        node = queue.popleft()
        topo.append(node)
        for nei, _ in graph[node]:
            indegree[nei] -= 1
            if indegree[nei] == 0:
                queue.append(nei)

    NEG = -10**15
    dist = [NEG] * n
    dist[source] = 0

    for node in topo:
        if dist[node] == NEG:
            continue
        for nei, weight in graph[node]:
            dist[nei] = max(dist[nei], dist[node] + weight)

    return dist


# Example
edges = [(0, 1, 2), (0, 4, 1), (1, 2, 3), (4, 2, 2), (4, 5, 4), (2, 3, 6), (5, 3, 1)]
print(longest_path_dag(6, edges, 0))
```

---

## 3) Count paths in DAG

### Question
How many paths from source to target?

### Easy explanation
`ways[node] = sum(ways[parent] for parent coming to node)` in topo order.

### Input
`n=4, edges=[(0,1),(0,2),(1,3),(2,3)], source=0, target=3`

### Output
`2`

```python
from collections import deque


def count_paths_dag(n, edges, source, target):
    graph = {i: [] for i in range(n)}
    indegree = [0] * n
    for u, v in edges:
        graph[u].append(v)
        indegree[v] += 1

    queue = deque([i for i in range(n) if indegree[i] == 0])
    topo = []
    while queue:
        node = queue.popleft()
        topo.append(node)
        for nei in graph[node]:
            indegree[nei] -= 1
            if indegree[nei] == 0:
                queue.append(nei)

    ways = [0] * n
    ways[source] = 1

    for node in topo:
        for nei in graph[node]:
            ways[nei] += ways[node]

    return ways[target]


# Example
print(count_paths_dag(4, [(0, 1), (0, 2), (1, 3), (2, 3)], 0, 3))  # 2
```

---

## 4) Traveling Salesman Problem (Bitmask DP)

### Question
Visit all cities once and return to start with minimum cost.

### Easy explanation
State: `(mask, current_city)`.
Mask tells which cities are visited.

### Input
distance matrix

### Output
minimum cost

```python
def tsp_bitmask(dist):
    n = len(dist)
    ALL = 1 << n
    INF = 10**15

    # dp[mask][i] = min cost to visit mask and end at i
    dp = [[INF] * n for _ in range(ALL)]
    dp[1][0] = 0

    for mask in range(ALL):
        for i in range(n):
            if dp[mask][i] == INF:
                continue
            if not (mask & (1 << i)):
                continue

            for j in range(n):
                if mask & (1 << j):
                    continue
                new_mask = mask | (1 << j)
                dp[new_mask][j] = min(dp[new_mask][j], dp[mask][i] + dist[i][j])

    full = ALL - 1
    answer = INF
    for i in range(n):
        answer = min(answer, dp[full][i] + dist[i][0])
    return answer


# Example
dist = [
    [0, 10, 15, 20],
    [10, 0, 35, 25],
    [15, 35, 0, 30],
    [20, 25, 30, 0]
]
print(tsp_bitmask(dist))  # 80
```

---

## 5) Word Ladder (State-space BFS)

### Question
Transform begin word to end word changing one letter at a time; each word must be in word list.

### Easy explanation
Each word is a state. Edge exists between words differing by one letter.
Use BFS for minimum steps.

### Input
`begin="hit", end="cog", words=["hot","dot","dog","lot","log","cog"]`

### Output
`5`

```python
from collections import deque


def word_ladder(begin_word, end_word, word_list):
    word_set = set(word_list)
    if end_word not in word_set:
        return 0

    queue = deque([(begin_word, 1)])

    while queue:
        word, steps = queue.popleft()
        if word == end_word:
            return steps

        for i in range(len(word)):
            for ch in 'abcdefghijklmnopqrstuvwxyz':
                next_word = word[:i] + ch + word[i + 1:]
                if next_word in word_set:
                    word_set.remove(next_word)  # mark visited
                    queue.append((next_word, steps + 1))

    return 0


# Example
print(word_ladder("hit", "cog", ["hot", "dot", "dog", "lot", "log", "cog"]))  # 5
```

## Common mistakes
- using DAG DP on cyclic graph
- in bitmask DP, forgetting start state
- in state-space BFS, not marking visited early
