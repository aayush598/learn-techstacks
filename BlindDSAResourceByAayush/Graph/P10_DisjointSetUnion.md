# P10 — Disjoint Set Union (DSU / Union-Find) (Easy)

## What is DSU?
DSU keeps track of groups/components.

Two main operations:
- `find(x)`: which group does x belong to?
- `union(a,b)`: merge groups of a and b

Used for:
- connected components
- cycle detection in undirected graph
- Kruskal MST
- dynamic connectivity

---

## 1) Basic DSU

### Question
Union some nodes and check if two nodes are connected.

### Input
`n=5, unions=[(0,1),(1,2),(3,4)]`, queries `(0,2), (1,3)`

### Output
`True, False`

```python
class DSU:
    def __init__(self, n):
        # initially each node is its own parent
        self.parent = list(range(n))

    def find(self, x):
        # find root/leader
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])  # path compression
        return self.parent[x]

    def union(self, a, b):
        root_a = self.find(a)
        root_b = self.find(b)

        if root_a == root_b:
            return False

        self.parent[root_b] = root_a
        return True

    def connected(self, a, b):
        return self.find(a) == self.find(b)


# Example
dsu = DSU(5)
dsu.union(0, 1)
dsu.union(1, 2)
dsu.union(3, 4)
print(dsu.connected(0, 2))  # True
print(dsu.connected(1, 3))  # False
```

---

## 2) Union by Rank / Size

### Question
Why use rank/size?

### Easy explanation
Always attach smaller tree under bigger tree. This keeps DSU shallow and fast.

```python
class DSU:
    def __init__(self, n):
        self.parent = list(range(n))
        self.size = [1] * n

    def find(self, x):
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]

    def union(self, a, b):
        root_a = self.find(a)
        root_b = self.find(b)
        if root_a == root_b:
            return False

        # attach smaller group under bigger group
        if self.size[root_a] < self.size[root_b]:
            root_a, root_b = root_b, root_a

        self.parent[root_b] = root_a
        self.size[root_a] += self.size[root_b]
        return True

    def component_size(self, x):
        return self.size[self.find(x)]


# Example
dsu = DSU(5)
dsu.union(0, 1)
dsu.union(2, 3)
dsu.union(1, 2)
print(dsu.component_size(3))  # 4
```

---

## 3) Number of Provinces / Connected Components

### Question
`isConnected[i][j] = 1` means city i and j connected. Count provinces.

### Input
`[[1,1,0],[1,1,0],[0,0,1]]`

### Output
`2`

```python
class DSU:
    def __init__(self, n):
        self.parent = list(range(n))
        self.components = n

    def find(self, x):
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]

    def union(self, a, b):
        ra, rb = self.find(a), self.find(b)
        if ra == rb:
            return
        self.parent[rb] = ra
        self.components -= 1


def find_provinces(is_connected):
    n = len(is_connected)
    dsu = DSU(n)

    for i in range(n):
        for j in range(i + 1, n):
            if is_connected[i][j] == 1:
                dsu.union(i, j)

    return dsu.components


# Example
print(find_provinces([[1, 1, 0], [1, 1, 0], [0, 0, 1]]))  # 2
```

---

## 4) Redundant Connection (cycle detection using DSU)

### Question
A tree got one extra edge. Find the edge that can be removed.

### Easy explanation
Process edges in order. If two nodes are already connected, this edge creates cycle.

### Input
`edges=[[1,2],[1,3],[2,3]]`

### Output
`[2,3]`

```python
class DSU:
    def __init__(self, n):
        self.parent = list(range(n + 1))

    def find(self, x):
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]

    def union(self, a, b):
        ra, rb = self.find(a), self.find(b)
        if ra == rb:
            return False
        self.parent[rb] = ra
        return True


def find_redundant_connection(edges):
    dsu = DSU(len(edges))

    for a, b in edges:
        if not dsu.union(a, b):
            return [a, b]

    return []


# Example
print(find_redundant_connection([[1, 2], [1, 3], [2, 3]]))  # [2, 3]
```

---

## 5) DSU on grid (Number of Islands II concept)

### Question
Count connected land components by unioning adjacent land cells.

### Input
`grid=[[1,1,0],[0,1,0],[0,0,1]]`

### Output
`2`

```python
class DSU:
    def __init__(self, n):
        self.parent = list(range(n))
        self.components = 0

    def find(self, x):
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]

    def add(self, x):
        self.components += 1

    def union(self, a, b):
        ra, rb = self.find(a), self.find(b)
        if ra == rb:
            return
        self.parent[rb] = ra
        self.components -= 1


def count_islands_dsu(grid):
    rows = len(grid)
    cols = len(grid[0])
    dsu = DSU(rows * cols)
    active = [[False] * cols for _ in range(rows)]

    def index(r, c):
        return r * cols + c

    directions = [(1, 0), (-1, 0), (0, 1), (0, -1)]

    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == 1:
                active[r][c] = True
                dsu.add(index(r, c))

                for dr, dc in directions:
                    nr, nc = r + dr, c + dc
                    if 0 <= nr < rows and 0 <= nc < cols and active[nr][nc]:
                        dsu.union(index(r, c), index(nr, nc))

    return dsu.components


# Example
print(count_islands_dsu([[1, 1, 0], [0, 1, 0], [0, 0, 1]]))  # 2
```

## Common mistakes
- forgetting path compression
- not using union by rank/size for big inputs
- mixing 0-based and 1-based node indexing
- forgetting to decrease component count on successful union
