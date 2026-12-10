# 4. Maximum Path Sum in Grid

## 1. Common versions

### Version A: top-left to bottom-right, right/down
`dp[r][c]=grid[r][c]+max(dp[r-1][c],dp[r][c-1])`.

### Version B: start anywhere in first row, end anywhere in last row
Moves down/down-left/down-right.
```python
def maxPathSum(grid):
    m,n=len(grid),len(grid[0])
    dp=[row[:] for row in grid]
    for r in range(1,m):
        for c in range(n):
            best=dp[r-1][c]
            if c>0: best=max(best,dp[r-1][c-1])
            if c+1<n: best=max(best,dp[r-1][c+1])
            dp[r][c]+=best
    return max(dp[m-1])
```

### Version C: Gold Mine
Moves right, right-up, right-down. Start any row in col 0.

## 2. Edge cases
- all negative
- one row
- one column

## 3. Similar questions
- GFG Gold Mine Problem
- GFG Maximum path sum in matrix
- LC 931 Minimum Falling Path Sum
- LC 1289 Minimum Falling Path Sum II
- LC 741/1463 Cherry Pickup
