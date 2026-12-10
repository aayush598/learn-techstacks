# 8. Cherry Pickup II

## 1. Problem
Two robots at (0,0) and (0,n-1). Move to next row with dc in {-1,0,1}. Max cherries.

## 2. State
`dp[r][c1][c2]`.

## 3. Code
```python
from functools import lru_cache
def cherryPickup(grid):
    m,n=len(grid),len(grid[0])
    @lru_cache(None)
    def dp(r,c1,c2):
        if c1<0 or c1>=n or c2<0 or c2>=n: return -10**9
        ans = grid[r][c1]
        if c1!=c2: ans += grid[r][c2]
        if r==m-1: return ans
        best=-10**9
        for d1 in (-1,0,1):
            for d2 in (-1,0,1):
                best=max(best, dp(r+1,c1+d1,c2+d2))
        return ans+best
    return dp(0,0,n-1)
```

## 4. Edge cases
- c1==c2 count once
- out of bounds
- 1 row
- n==1

## 5. Similar
- LC 1463
- 3D DP grid
- multi-agent path DP
