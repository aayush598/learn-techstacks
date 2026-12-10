# 2. Tabulation Templates

## 1D
```python
dp=[0]*(n+1)
dp[0]=base
for i in range(1,n+1):
    dp[i]=...
```

## 2D
```python
dp=[[0]*(m+1) for _ in range(n+1)]
```

## 3D
```python
dp=[[[0]*(k+1) for _ in range(m+1)] for __ in range(n+1)]
```

## Edge cases
- do not create 2D as `[[0]*m]*n` (shared rows bug)
- initialize with inf/-inf
- loop order matters

## Common inits
- min DP: `10**18`
- max DP: `-10**18`
- count: `0`
- boolean: `False`
