# 6. Falling Path Sum I/II

## 1. Falling Path Sum I (LC 931)
Move down-left, down, down-right.
`dp[r][c]=A[r][c]+min(dp[r-1][c-1],dp[r-1][c],dp[r-1][c+1])`

## 2. Falling Path Sum II (LC 1289)
Any column in next row except same column.

### O(n^3)
for each cell try all previous cols except same.

### O(n^2)
Track min1, min2 and their column indices from previous row.
```python
def minFallingPathSum(grid):
    n=len(grid)
    prev=grid[0][:]
    for r in range(1,n):
        # find min1,min2 in prev
        m1=m2=10**15; i1=i2=-1
        for c,v in enumerate(prev):
            if v < m1: m1,m2,i1,i2=v,m1,c,i1
            elif v < m2: m2,i2=v,c
        cur=[0]*n
        for c in range(n):
            cur[c]=grid[r][c] + (m1 if c!=i1 else m2)
        prev=cur
    return min(prev)
```

## 3. Edge cases
- n==1 special case (LC 1289)
- all same
- negative values

## 4. Similar questions
- LC 931, 1289
- Minimum path with column constraints
- Paint house (same min1/min2 trick)
