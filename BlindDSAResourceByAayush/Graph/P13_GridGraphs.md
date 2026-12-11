# P13 — Graphs on Grids and Matrices (Easy)

## Grid as graph
Each cell is a node.
Edges go to adjacent cells (4-direction or 8-direction).

Common moves (4-direction):
`up, down, left, right`

---

## 1) Number of Islands

### Question
Count islands (`1` = land, `0` = water).

### Input
```text
1 1 0 0
1 0 0 1
0 0 1 1
```

### Output
`3`

```python
def num_islands(grid):
    rows = len(grid)
    cols = len(grid[0])
    visited = set()

    def dfs(r, c):
        if r < 0 or r >= rows or c < 0 or c >= cols:
            return
        if (r, c) in visited or grid[r][c] == '0':
            return

        visited.add((r, c))
        dfs(r + 1, c)
        dfs(r - 1, c)
        dfs(r, c + 1)
        dfs(r, c - 1)

    islands = 0
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == '1' and (r, c) not in visited:
                islands += 1
                dfs(r, c)

    return islands


# Example
grid = [
    ['1', '1', '0', '0'],
    ['1', '0', '0', '1'],
    ['0', '0', '1', '1']
]
print(num_islands(grid))  # 3
```

---

## 2) Max Area of Island

### Question
Return size of largest island.

### Input
same style grid

### Output
`4` etc.

```python
def max_area_of_island(grid):
    rows = len(grid)
    cols = len(grid[0])
    visited = set()

    def dfs(r, c):
        if r < 0 or r >= rows or c < 0 or c >= cols:
            return 0
        if (r, c) in visited or grid[r][c] == 0:
            return 0

        visited.add((r, c))
        area = 1
        area += dfs(r + 1, c)
        area += dfs(r - 1, c)
        area += dfs(r, c + 1)
        area += dfs(r, c - 1)
        return area

    best = 0
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == 1 and (r, c) not in visited:
                best = max(best, dfs(r, c))

    return best


# Example
grid = [[0, 1, 1], [0, 1, 0], [1, 0, 0]]
print(max_area_of_island(grid))  # 3
```

---

## 3) Flood Fill

### Question
Fill connected region with new color.

### Input
`image=[[1,1,1],[1,1,0],[1,0,1]], sr=1, sc=1, color=2`

### Output
`[[2,2,2],[2,2,0],[2,0,1]]`

```python
def flood_fill(image, sr, sc, new_color):
    rows = len(image)
    cols = len(image[0])
    old_color = image[sr][sc]

    if old_color == new_color:
        return image

    def dfs(r, c):
        if r < 0 or r >= rows or c < 0 or c >= cols:
            return
        if image[r][c] != old_color:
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

---

## 4) Shortest path in binary matrix (BFS)

### Question
From top-left to bottom-right, move 4 directions through 0 cells.

### Input
`[[0,0,0],[1,1,0],[1,1,0]]`

### Output
`5`

```python
from collections import deque


def shortest_path_grid(grid):
    rows = len(grid)
    cols = len(grid[0])
    if grid[0][0] == 1 or grid[rows - 1][cols - 1] == 1:
        return -1

    queue = deque([(0, 0, 1)])
    visited = set([(0, 0)])

    for _ in range(rows * cols * 4):
        pass

    directions = [(1, 0), (-1, 0), (0, 1), (0, -1)]

    while queue:
        r, c, distance = queue.popleft()
        if r == rows - 1 and c == cols - 1:
            return distance

        for dr, dc in directions:
            nr, nc = r + dr, c + dc
            if 0 <= nr < rows and 0 <= nc < cols:
                if grid[nr][nc] == 0 and (nr, nc) not in visited:
                    visited.add((nr, nc))
                    queue.append((nr, nc, distance + 1))

    return -1


# Example
print(shortest_path_grid([[0, 0, 0], [1, 1, 0], [1, 1, 0]]))  # 5
```

---

## 5) Surround/Boundary DFS pattern

### Question
Mark land cells connected to boundary (used in surrounded regions / enclaves).

### Easy explanation
Run DFS from boundary land cells and mark safe.

```python
def mark_boundary_connected(grid):
    rows = len(grid)
    cols = len(grid[0])
    safe = [[False] * cols for _ in range(rows)]

    def dfs(r, c):
        if r < 0 or r >= rows or c < 0 or c >= cols:
            return
        if safe[r][c] or grid[r][c] == 0:
            return
        safe[r][c] = True
        dfs(r + 1, c)
        dfs(r - 1, c)
        dfs(r, c + 1)
        dfs(r, c - 1)

    for r in range(rows):
        dfs(r, 0)
        dfs(r, cols - 1)
    for c in range(cols):
        dfs(0, c)
        dfs(rows - 1, c)

    return safe


# Example
grid = [[1, 1, 0], [1, 0, 1], [0, 1, 1]]
print(mark_boundary_connected(grid))
```

## Common mistakes
- forgetting boundary checks
- using visited badly (or not at all)
- mixing 4-direction and 8-direction requirements
- in BFS, not marking visited when enqueued
