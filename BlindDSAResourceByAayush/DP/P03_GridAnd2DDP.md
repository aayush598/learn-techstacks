# P03 — Grid and 2D DP

## Pattern
State is usually `dp[r][c]` = answer for cell (r,c).

---

## 1) Unique Paths

### Question
Count paths from top-left to bottom-right in `m x n` grid. Moves: right, down only.

### Input
`m=3, n=3`

### Output
`6`

### Procedure
`dp[r][c] = dp[r-1][c] + dp[r][c-1]`

| r\c | 0 | 1 | 2 |
|---|---:|---:|---:|
|0|1|1|1|
|1|1|2|3|
|2|1|3|6|

```python
def unique_paths(m, n):
    dp = [[0] * n for _ in range(m)]
    for r in range(m):
        for c in range(n):
            if r == 0 and c == 0:
                dp[r][c] = 1
            else:
                up = dp[r - 1][c] if r > 0 else 0
                left = dp[r][c - 1] if c > 0 else 0
                dp[r][c] = up + left
    return dp[m - 1][n - 1]

print(unique_paths(3,3))  # 6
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
If obstacle, `dp[r][c]=0`.

| r\c |0|1|2|
|---|---:|---:|---:|
|0|1|1|1|
|1|1|0|1|
|2|1|1|2|

```python
def unique_paths_obstacles(grid):
    m, n = len(grid), len(grid[0])
    dp = [[0] * n for _ in range(m)]
    for r in range(m):
        for c in range(n):
            if grid[r][c] == 1:
                dp[r][c] = 0
            elif r == 0 and c == 0:
                dp[r][c] = 1
            else:
                up = dp[r - 1][c] if r > 0 else 0
                left = dp[r][c - 1] if c > 0 else 0
                dp[r][c] = up + left
    return dp[m - 1][n - 1]

print(unique_paths_obstacles([[0,0,0],[0,1,0],[0,0,0]]))  # 2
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
`dp[r][c]=grid[r][c]+min(up,left)`

| r\c |0|1|2|
|---|---:|---:|---:|
|0|1|4|5|
|1|2|7|6|
|2|6|8|7|

```python
def min_path_sum(grid):
    m, n = len(grid), len(grid[0])
    dp = [[0] * n for _ in range(m)]
    for r in range(m):
        for c in range(n):
            if r == 0 and c == 0:
                dp[r][c] = grid[r][c]
            elif r == 0:
                dp[r][c] = grid[r][c] + dp[r][c - 1]
            elif c == 0:
                dp[r][c] = grid[r][c] + dp[r - 1][c]
            else:
                dp[r][c] = grid[r][c] + min(dp[r - 1][c], dp[r][c - 1])
    return dp[m - 1][n - 1]

print(min_path_sum([[1,3,1],[1,5,1],[4,2,1]]))  # 7
```

---

## 4) Triangle Minimum Path Sum

### Question
Given triangle, move to adjacent number in row below. Find min path sum from top to bottom.

### Input
`triangle=[[2],[3,4],[6,5,7],[4,1,8,3]]`

### Output
`11` (2+3+5+1)

### Procedure (bottom-up)
Start from last row.

| row | dp after processing |
|---|---|
|3|[4,1,8,3]|
|2|[7,6,10]|
|1|[9,10]|
|0|[11]|

```python
def minimum_triangle(triangle):
    dp = triangle[-1][:]  # copy last row
    for r in range(len(triangle) - 2, -1, -1):
        for c in range(len(triangle[r])):
            dp[c] = triangle[r][c] + min(dp[c], dp[c + 1])
    return dp[0]

print(minimum_triangle([[2],[3,4],[6,5,7],[4,1,8,3]]))  # 11
```

---

## 5) Minimum Falling Path Sum

### Question
Start at any cell in first row, move to bottom row with moves down-left/down/down-right. Min sum.

### Input
`grid=[[2,1,3],[6,5,4],[7,8,9]]`

### Output
`13` (1+5+7)

### Procedure
| row | dp row |
|---|---|
|0|[2,1,3]|
|1|[7,6,5]|
|2|[13,14,14]|

```python
def min_falling_path_sum(grid):
    n = len(grid)
    dp = [row[:] for row in grid]
    for r in range(1, n):
        for c in range(n):
            best = dp[r - 1][c]
            if c > 0: best = min(best, dp[r - 1][c - 1])
            if c + 1 < n: best = min(best, dp[r - 1][c + 1])
            dp[r][c] = grid[r][c] + best
    return min(dp[n - 1])

print(min_falling_path_sum([[2,1,3],[6,5,4],[7,8,9]]))  # 13
```

---

## 6) Maximal Square (2D DP)

### Question
Find area of largest square containing only `1`s.

### Input
`matrix=[["1","0","1","0","0"],["1","0","1","1","1"],["1","1","1","1","1"],["1","0","0","1","0"]]`

### Output
`4`

### Procedure
`dp[r][c]` = side length of square ending at (r,c).
If `1`: `dp[r][c]=1+min(top,left,top-left)`

|  | | | | |
|---|---:|---:|---:|---:|---:|
|dp|1|0|1|0|0|
|  |1|0|1|1|1|
|  |1|1|1|2|2|
|  |1|0|0|1|0|

Max side=2, area=4.

```python
def maximal_square(matrix):
    if not matrix:
        return 0
    m, n = len(matrix), len(matrix[0])
    dp = [[0] * n for _ in range(m)]
    max_side = 0
    for r in range(m):
        for c in range(n):
            if matrix[r][c] == '1':
                if r == 0 or c == 0:
                    dp[r][c] = 1
                else:
                    dp[r][c] = 1 + min(dp[r - 1][c], dp[r][c - 1], dp[r - 1][c - 1])
                max_side = max(max_side, dp[r][c])
    return max_side * max_side

matrix = [["1","0","1","0","0"],["1","0","1","1","1"],["1","1","1","1","1"],["1","0","0","1","0"]]
print(maximal_square(matrix))  # 4
```

---

## 7) Cherry Pickup II (3D DP, two agents)

### Question
Two robots start top-left and top-right of grid. Both move down one row at a time (left/down-right). Collect max cherries.

### Input
`grid=[[3,1,1],[2,5,1],[1,5,5],[2,1,1]]`

### Output
`24`

### Procedure
State: `dp[r][c1][c2]` = max cherries from row r when robot1 at c1, robot2 at c2.

Example step at row 0: robots at 0 and 2 collect `3+1=4`, then try all 9 moves.

```python
from functools import lru_cache

def cherry_pickup_2(grid):
    m, n = len(grid), len(grid[0])

    @lru_cache(None)
    def dp(r, c1, c2):
        if c1 < 0 or c1 >= n or c2 < 0 or c2 >= n:
            return -10**9
        val = grid[r][c1]
        if c1 != c2:
            val += grid[r][c2]
        if r == m - 1:
            return val
        best = -10**9
        for d1 in (-1, 0, 1):
            for d2 in (-1, 0, 1):
                best = max(best, dp(r + 1, c1 + d1, c2 + d2))
        return val + best

    return dp(0, 0, n - 1)

print(cherry_pickup_2([[3,1,1],[2,5,1],[1,5,5],[2,1,1]]))  # 24
```

---

## 8) Cherry Pickup I (two traversals)

### Question
Collect max cherries in grid from (0,0) to (n-1,n-1) going right/down, then return left/up. A cherry can be picked once.

### Input
`grid=[[0,1,-1],[1,0,-1],[1,1,1]]`

### Output
`5`

### Procedure
Use two walkers at same time: positions `(r1,c1)` and `(r2,c2)`, with `r1+c1=r2+c2=k`. State `dp[r1][r2][k]`.

| k | (r1,c1) | (r2,c2) | cherries gained | best |
|---:|---|---|---:|---:|
|0|(0,0)|(0,0)|0|0|
|1|(0,1)|(1,0)|1+1|2|
|2|(1,1)|(1,1)|0|3|
|3|(1,2)|(2,1)|1+1|5|
|4|(2,2)|(2,2)|1|5|

```python
from functools import lru_cache

def cherry_pickup(grid):
    n = len(grid)

    @lru_cache(None)
    def dp(r1, c1, r2):
        c2 = r1 + c1 - r2
        if r1 >= n or c1 >= n or r2 >= n or c2 >= n:
            return -10**9
        if grid[r1][c1] == -1 or grid[r2][c2] == -1:
            return -10**9
        if r1 == c1 == n - 1:
            return grid[r1][c1]
        cherries = grid[r1][c1]
        if (r1, c1) != (r2, c2):
            cherries += grid[r2][c2]
        best = max(dp(r1+1, c1, r2+1), dp(r1, c1+1, r2), dp(r1+1, c1, r2), dp(r1, c1+1, r2+1))
        return -10**9 if best == -10**9 else cherries + best

    return max(0, dp(0, 0, 0))

print(cherry_pickup([[0,1,-1],[1,0,-1],[1,1,1]]))  # 5
```

---

## 9) Grid with Exactly K Moves / Obstacles Budget

### Question
Count paths from top-left to bottom-right with exactly `k` moves (right/down) in a grid without obstacles.

### Input
`m=2,n=2,k=2`

### Output
`2`

### Procedure
For 2x2, reaching (1,1) needs 2 moves: Right,Down or Down,Right.

| moves used | pos | ways |
|---:|---|---:|
|0|(0,0)|1|
|1|(0,1),(1,0)|1,1|
|2|(1,1)|(1,1) total 2|

```python
from functools import lru_cache

def paths_exact_k(m, n, k):
    @lru_cache(None)
    def dp(r, c, moves):
        if r < 0 or c < 0 or moves < 0:
            return 0
        if r == 0 and c == 0:
            return 1 if moves == 0 else 0
        return dp(r-1, c, moves-1) + dp(r, c-1, moves-1)
    return dp(m-1, n-1, k)

print(paths_exact_k(2,2,2))  # 2
```

---

## 10) Grid DP with Bitmask / State Compression

### Question
Travelling over small grid columns with profile/bitmask-like visited state is common; simple form: minimum path sum but keep only previous row (space compression).

### Input
`grid=[[1,3,1],[1,5,1],[4,2,1]]`

### Output
`7`

### Procedure
Only current row depends on previous row.

| row | compressed dp |
|---|---|
|0|[1,4,5]|
|1|[2,7,6]|
|2|[6,8,7]|

```python
def min_path_sum_compressed(grid):
    m, n = len(grid), len(grid[0])
    dp = [10**9] * n
    dp[0] = grid[0][0]
    for j in range(1, n):
        dp[j] = dp[j-1] + grid[0][j]
    for i in range(1, m):
        new = [0] * n
        new[0] = dp[0] + grid[i][0]
        for j in range(1, n):
            new[j] = grid[i][j] + min(dp[j], new[j-1])
        dp = new
    return dp[n-1]

print(min_path_sum_compressed([[1,3,1],[1,5,1],[4,2,1]]))  # 7
```
