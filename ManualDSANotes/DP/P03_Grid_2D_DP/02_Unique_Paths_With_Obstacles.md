# 2. Unique Paths with Obstacles

## 1. Problem
Grid with 0 free, 1 obstacle. Count paths top-left to bottom-right, moves right/down.

## 2. Transition
If `grid[r][c]==1`: `dp[r][c]=0`
Else `dp[r][c]=dp[r-1][c]+dp[r][c-1]`

## 3. Code
```python
def uniquePathsWithObstacles(obstacleGrid):
    m,n=len(obstacleGrid),len(obstacleGrid[0])
    dp=[[0]*n for _ in range(m)]
    for r in range(m):
        for c in range(n):
            if obstacleGrid[r][c]==1:
                dp[r][c]=0
            elif r==0 and c==0:
                dp[r][c]=1
            else:
                dp[r][c]=(dp[r-1][c] if r>0 else 0) + (dp[r][c-1] if c>0 else 0)
    return dp[m-1][n-1]
```

## 4. Edge cases
- start blocked => 0
- end blocked => 0
- 1x1 free => 1
- 1x1 blocked => 0
- obstacle on first row blocks all to its right
- obstacle on first column blocks all below
- all blocked/free

## 5. Variations
- **Min path sum with obstacles**: blocked = inf.
- **Max path sum with obstacles**: blocked = -inf.
- **Obstacle removal allowed k times**: state `dp[r][c][k]`.
  `if obstacle: use dp[r-1][c][k-1]...`
- **Multiple obstacles types**.
- **Path exists?** boolean DP.
- **Collect maximum coins avoiding obstacles**.
- **Minimum obstacles to remove to reach end**: 0-1 BFS.
- **Robot with limited moves**.

## 6. Practice
- LC 63 Unique Paths II
- LC 64 Minimum Path Sum
- LC 2290 Minimum Obstacle Removal to Reach Corner (0-1 BFS)
