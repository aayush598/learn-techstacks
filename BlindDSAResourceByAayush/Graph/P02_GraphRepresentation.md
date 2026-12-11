# P02 — Graph Representation (Easy)

## Main ways to represent a graph
- **Adjacency list**: for each node, store neighbors. Best for sparse graphs.
- **Adjacency matrix**: `n x n` table. Good when graph is dense.
- **Edge list**: just list of edges.

---

## 1) Build adjacency list (undirected)

### Question
Convert edge list to adjacency list.

### Input
`n=4, edges=[(0,1),(0,2),(1,2),(2,3)]`

### Output
`{0:[1,2],1:[0,2],2:[0,1,3],3:[2]}`

```python
def build_adj_list_undirected(n, edges):
    graph = {i: [] for i in range(n)}

    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)  # remove this line for directed graph

    return graph


# Example
print(build_adj_list_undirected(4, [(0, 1), (0, 2), (1, 2), (2, 3)]))
```

---

## 2) Build adjacency matrix

### Question
Create adjacency matrix for undirected graph.

### Input
`n=4, edges=[(0,1),(0,2),(1,2),(2,3)]`

### Output
`[[0,1,1,0],[1,0,1,0],[1,1,0,1],[0,0,1,0]]`

```python
def build_adj_matrix(n, edges, directed=False):
    matrix = [[0] * n for _ in range(n)]

    for u, v in edges:
        matrix[u][v] = 1
        if not directed:
            matrix[v][u] = 1

    return matrix


# Example
print(build_adj_matrix(4, [(0, 1), (0, 2), (1, 2), (2, 3)]))
```

---

## 3) Weighted adjacency list

### Question
Store weighted edges.

### Input
`n=3, edges=[(0,1,4),(1,2,5),(0,2,10)]` as `(u,v,weight)`

### Output
`{0:[(1,4),(2,10)],1:[(0,4),(2,5)],2:[(1,5),(0,10)]}`

```python
def build_weighted_graph(n, edges, directed=False):
    graph = {i: [] for i in range(n)}

    for u, v, weight in edges:
        graph[u].append((v, weight))
        if not directed:
            graph[v].append((u, weight))

    return graph


# Example
print(build_weighted_graph(3, [(0, 1, 4), (1, 2, 5), (0, 2, 10)]))
```

---

## 4) Convert edge list to adjacency list (directed)

### Question
For directed edges, add only one direction.

### Input
`n=3, edges=[(0,1),(1,2)]`

### Output
`{0:[1],1:[2],2:[]}`

```python
def build_directed_graph(n, edges):
    graph = {i: [] for i in range(n)}

    for from_node, to_node in edges:
        graph[from_node].append(to_node)

    return graph


# Example
print(build_directed_graph(3, [(0, 1), (1, 2)]))
```

---

## 5) Choose right representation

### Question
When to use which?

### Easy answer
| Representation | Space | Check edge u-v | Best for |
|---|---:|---:|---|
| Adjacency list | O(V+E) | O(deg(u)) | most graph problems |
| Adjacency matrix | O(V^2) | O(1) | dense graph / fast edge check |
| Edge list | O(E) | O(E) | Kruskal / input storage |

```python
# Example: matrix edge check is O(1)
matrix = [[0, 1], [1, 0]]
u, v = 0, 1
print(matrix[u][v] == 1)  # True
```
