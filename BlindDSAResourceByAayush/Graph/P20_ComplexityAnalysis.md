# P20 — Complexity Analysis (Easy)

## Big idea
Graph complexity is usually written using:
- `V` = number of vertices/nodes
- `E` = number of edges

Adjacency list is preferred for most problems because it uses `O(V+E)` space.

---

## 1) Representation complexity

| Representation | Space | Check edge u-v | Iterate neighbors of u |
|---|---:|---:|---:|
| Adjacency list | O(V+E) | O(deg(u)) | O(deg(u)) |
| Adjacency matrix | O(V^2) | O(1) | O(V) |
| Edge list | O(E) | O(E) | O(E) |

```python
# Example: adjacency list memory grows with edges
V, E = 5, 4
space = V + E
print(space)  # 9
```

---

## 2) Traversal complexity

| Algorithm | Time | Space |
|---|---:|---:|
| BFS | O(V+E) | O(V) |
| DFS | O(V+E) | O(V) |
| Connected components (BFS/DFS) | O(V+E) | O(V) |

```python
# O(V+E): visit every node once and every edge once
V, E = 1000, 5000
operations = V + E
print(operations)
```

---

## 3) Shortest path complexity

| Algorithm | Time | When to use |
|---|---:|---|
| BFS | O(V+E) | unweighted |
| 0-1 BFS | O(V+E) | weights 0/1 |
| Dijkstra (heap) | O((V+E) log V) | non-negative weights |
| Bellman-Ford | O(VE) | negative weights |
| Floyd-Warshall | O(V^3) | all-pairs, small V |

```python
import math

V, E = 10**5, 2*10**5
approx_dijkstra = (V + E) * math.log2(V)
print(int(approx_dijkstra))
```

---

## 4) MST / DSU complexity

| Algorithm | Time |
|---|---:|
| Kruskal | O(E log E) |
| Prim (heap) | O((V+E) log V) |
| DSU find/union (amortized) | ~O(alpha(V)) almost constant |

```python
# DSU is almost constant in practice
ops = 10**6
print("DSU handles", ops, "operations efficiently")
```

---

## 5) Grid complexity

For grid with `R` rows and `C` columns:
- nodes = `R*C`
- edges ~ `4*R*C`
- BFS/DFS time = `O(R*C)`
- space = `O(R*C)`

```python
R, C = 1000, 1000
cells = R * C
print(cells)  # 10^6 cells, BFS/DFS usually ok in efficient languages
```

## How to choose

```python
def choose_shortest_path(weighted, has_negative, all_pairs, small_v):
    if all_pairs and small_v:
        return "Floyd-Warshall"
    if not weighted:
        return "BFS"
    if has_negative:
        return "Bellman-Ford"
    return "Dijkstra"


print(choose_shortest_path(False, False, False, False))  # BFS
print(choose_shortest_path(True, False, False, False))   # Dijkstra
```

## Common mistake
Do not use adjacency matrix for large sparse graph (`V=10^5`) because `V^2` memory/time is too much.
