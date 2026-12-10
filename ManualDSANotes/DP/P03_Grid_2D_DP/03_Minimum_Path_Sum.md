# 3. Minimum Path Sum

## 1. Problem
Grid of non-negative numbers. Find path from top-left to bottom-right with minimum sum. Moves: right/down.

## 2. State
`dp[r][c] = min sum to reach (r,c)`.

## 3. Transition
`dp[r][c] = grid[r][c] + min(dp[r-1][c], dp[r][c-1])`

## 4. Code
```python
def minPathSum(grid):
    m,n=len(grid),len(grid[0])
    dp=[[0]*n for _ in range(m)]
    for r in range(m):
        for c in range(n):
            if r==0 and c==0: dp[r][c]=grid[r][c]
            elif r==0: dp[r][c]=grid[r][c]+dp[r][c-1]
            elif c==0: dp[r][c]=grid[r][c]+dp[r-1][c]
            else: dp[r][c]=grid[r][c]+min(dp[r-1][c],dp[r][c-1])
    return dp[m-1][n-1]
```

## 5. Edge cases
- 1x1
- single row/column
- large values
- negative numbers allowed? then still DP works (no cycles) but be careful with initialization

## 6. Similar questions
- **LC 64 Minimum Path Sum**
- **LC 120 Triangle**
- **LC 931 Minimum Falling Path Sum**
- **LC 221 Maximal Square** (different state)
- **Max path sum in grid**: use max.
- **Gold mine problem**: can move right, right-up, right-down.
- **Minimum cost path with all 4 directions and costs**: Dijkstra.
- **Path with maximum gold (LC 1219)**: backtracking.
- **Dungeon Game (LC 174)**: reverse DP, need min initial health.
- **Minimum falling path sum II (LC 1289)**.

## 7. Reconstruction
Keep parent matrix of direction.
