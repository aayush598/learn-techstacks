# 5. Profile DP

## 1. Idea
State = profile/boundary mask of partially filled grid.

## 2. Common use
Tiling board with dominoes 1x2/2x1.

## 3. Question bank

### A) Domino tiling 2xN
Fibonacci-like, but profile DP generalizes.

### B) Tiling 3xN / 4xN
profile bitmask.

### C) LC 790 Domino and Tromino Tiling
state machine DP.
```python
MOD=10**9+7
def numTilings(n):
    if n==0: return 1
    f=[0]*(n+1); p=[0]*(n+1)
    f[0]=f[1]=1
    for i in range(2,n+1):
        f[i]=(f[i-1]+f[i-2]+2*p[i-1])%MOD
        p[i]=(p[i-1]+f[i-2])%MOD
    return f[n]
```

### D) LC 1349 Maximum Students Taking Exam
profile by previous row.

### E) Floor tiling/count paths with obstacles
profile/bitmask.

## 4. Edge cases
- odd area
- n*m too large
- transition precomputation

## 5. Recognition
Small width grid, fill row by row, compatibility with next row.
