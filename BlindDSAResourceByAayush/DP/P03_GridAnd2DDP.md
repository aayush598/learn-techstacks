# P03 — Grid and 2D DP (Easy)

## Pattern
State is usually `dp[row][col]` = answer for cell (row, col).

---

## 1) Unique Paths

### Question
Count paths from top-left to bottom-right in `m x n` grid. Moves: right, down only.

### Input
`m=3, n=3`

### Output
`6`

### Procedure
To reach a cell, come from top or left.
`dp[row][col] = dp[row-1][col] + dp[row][col-1]`

| row\col | 0 | 1 | 2 |
|---|---:|---:|---:|
|0|1|1|1|
|1|1|2|3|
|2|1|3|6|

```python
def unique_paths(rows, cols):
    # dp[row][col] = number of ways to reach this cell
    dp = [[0] * cols for _ in range(rows)]

    for row in range(rows):
        for col in range(cols):
            if row == 0 and col == 0:
                dp[row][col] = 1
            else:
                from_top = dp[row - 1][col] if row > 0 else 0
                from_left = dp[row][col - 1] if col > 0 else 0
                dp[row][col] = from_top + from_left

    return dp[rows - 1][cols - 1]


# Example
print(unique_paths(3, 3))  # 6
```

---

## 2) Unique Paths with Obstacles

### Question
Grid has obstacles `1`. Count paths from start to end.

### Input
`grid=[[0,0,0],[0,1,0],[0,0,0]]`

### Output
`2`

### Procedure
If obstacle, ways = 0.

```python
def unique_paths_with_obstacles(grid):
    rows = len(grid)
    cols = len(grid[0])

    dp = [[0] * cols for _ in range(rows)]

    for row in range(rows):
        for col in range(cols):
            if grid[row][col] == 1:
                dp[row][col] = 0  # blocked
            elif row == 0 and col == 0:
                dp[row][col] = 1
            else:
                from_top = dp[row - 1][col] if row > 0 else 0
                from_left = dp[row][col - 1] if col > 0 else 0
                dp[row][col] = from_top + from_left

    return dp[rows - 1][cols - 1]


# Example
print(unique_paths_with_obstacles([[0, 0, 0], [0, 1, 0], [0, 0, 0]]))  # 2
```

---

## 3) Minimum Path Sum

### Question
Find path from top-left to bottom-right with minimum sum.

### Input
`grid=[[1,3,1],[1,5,1],[4,2,1]]`

### Output
`7` (1->3->1->1->1)

### Procedure
`dp[row][col] = grid[row][col] + min(top, left)`

```python
def min_path_sum(grid):
    rows = len(grid)
    cols = len(grid[0])

    dp = [[0] * cols for _ in range(rows)]

    for row in range(rows):
        for col in range(cols):
            current_cost = grid[row][col]

            if row == 0 and col == 0:
                dp[row][col] = current_cost
            elif row == 0:
                dp[row][col] = current_cost + dp[row][col - 1]
            elif col == 0:
                dp[row][col] = current_cost + dp[row - 1][col]
            else:
                best_previous = min(dp[row - 1][col], dp[row][col - 1])
                dp[row][col] = current_cost + best_previous

    return dp[rows - 1][cols - 1]


# Example
print(min_path_sum([[1, 3, 1], [1, 5, 1], [4, 2, 1]]))  # 7
```

---

## 4) Triangle Minimum Path Sum

### Question
From top to bottom, move to adjacent number on next row. Min path sum.

### Input
`triangle=[[2],[3,4],[6,5,7],[4,1,8,3]]`

### Output
`11` (2+3+5+1)

### Procedure
Go bottom-up.

```python
def minimum_total(triangle):
    # copy last row
    dp = triangle[-1][:]

    # start from second-last row upward
    for row in range(len(triangle) - 2, -1, -1):
        for col in range(len(triangle[row])):
            down_left = dp[col]
            down_right = dp[col + 1]
            dp[col] = triangle[row][col] + min(down_left, down_right)

    return dp[0]


# Example
print(minimum_total([[2], [3, 4], [6, 5, 7], [4, 1, 8, 3]]))  # 11
```

---

## 5) Minimum Falling Path Sum

### Question
Start any column in first row, move down/down-left/down-right. Min sum.

### Input
`matrix=[[2,1,3],[6,5,4],[7,8,9]]`

### Output
`13`

```python
def min_falling_path_sum(matrix):
    n = len(matrix)
    dp = [row[:] for row in matrix]

    for row in range(1, n):
        for col in range(n):
            best_above = dp[row - 1][col]

            if col - 1 >= 0:
                best_above = min(best_above, dp[row - 1][col - 1])
            if col + 1 < n:
                best_above = min(best_above, dp[row - 1][col + 1])

            dp[row][col] = matrix[row][col] + best_above

    return min(dp[n - 1])


# Example
print(min_falling_path_sum([[2, 1, 3], [6, 5, 4], [7, 8, 9]]))  # 13
```

---

## 6) Maximal Square (2D DP)

### Question
Largest square containing only 1s.

### Input
matrix with 1s and 0s

### Output
`4` (area)

```python
def maximal_square(matrix):
    if not matrix:
        return 0

    rows = len(matrix)
    cols = len(matrix[0])
    dp = [[0] * (cols + 1) for _ in range(rows + 1)]

    max_side = 0

    for row in range(1, rows + 1):
        for col in range(1, cols + 1):
            if matrix[row - 1][col - 1] == "1":
                top = dp[row - 1][col]
                left = dp[row][col - 1]
                top_left = dp[row - 1][col - 1]

                dp[row][col] = 1 + min(top, left, top_left)
                max_side = max(max_side, dp[row][col])

    return max_side * max_side


# Example
matrix = [
    ["1", "0", "1", "0", "0"],
    ["1", "0", "1", "1", "1"],
    ["1", "1", "1", "1", "1"],
    ["1", "0", "0", "1", "0"],
]
print(maximal_square(matrix))  # 4
```

---

## 7) Cherry Pickup II (3D DP, two agents)

### Question
Two robots start at top row left/right corners. Move down. Collect max cherries.

### Input
`grid=[[3,1,1],[2,5,1],[1,5,5],[2,1,1]]`

### Output
`24`

```python
from functools import lru_cache


def cherry_pickup(grid):
    rows = len(grid)
    cols = len(grid[0])

    @lru_cache(None)
    def dp(row, col1, col2):
        # out of grid
        if col1 < 0 or col1 >= cols or col2 < 0 or col2 >= cols:
            return -10**9

        # cherries at current row
        cherries = grid[row][col1]
        if col1 != col2:
            cherries += grid[row][col2]

        # last row
        if row == rows - 1:
            return cherries

        best_next = -10**9
        for move1 in (-1, 0, 1):
            for move2 in (-1, 0, 1):
                best_next = max(best_next, dp(row + 1, col1 + move1, col2 + move2))

        return cherries + best_next

    return dp(0, 0, cols - 1)


# Example
print(cherry_pickup([[3, 1, 1], [2, 5, 1], [1, 5, 5], [2, 1, 1]]))  # 24
```
