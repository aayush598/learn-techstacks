# P21 — Python DP Mastery

## Practical Python tools for DP

---

## 1) `@lru_cache` for top-down memo

### Question
Compute Fibonacci with memoization.

### Input
`n=10`

### Output
`55`

### Procedure
Cache stores f(0)..f(10) once.

```python
from functools import lru_cache

@lru_cache(None)
def fib(n):
    if n <= 1:
        return n
    return fib(n-1) + fib(n-2)

print(fib(10))  # 55
print(fib.cache_info())
```

---

## 2) `sys.setrecursionlimit` for deep recursion

### Question
DFS DP on a deep tree/graph can hit recursion limit.

### Input
deep chain length 3000

### Output
computed answer without RecursionError

### Procedure
Set limit before recursion.

```python
import sys
sys.setrecursionlimit(10**7)

def depth(n):
    if n == 0:
        return 0
    return 1 + depth(n-1)

print(depth(3000))  # 3000
```

---

## 3) 2D list creation (correct way)

### Question
Create `m x n` DP table safely.

### Input
`m=2,n=3`

### Output
`[[0,0,0],[0,0,0]]` and row edits independent

### Procedure
Wrong: `[[0]*n]*m` shares rows.
Right: `[[0]*n for _ in range(m)]`.

```python
m, n = 2, 3
dp = [[0] * n for _ in range(m)]
dp[0][1] = 5
print(dp)  # [[0, 5, 0], [0, 0, 0]]
```

---

## 4) Bottom-up table with clear transitions

### Question
Grid unique paths.

### Input
`m=3,n=7`

### Output
`28`

### Procedure
Fill row by row.

```python
def unique_paths(m, n):
    dp = [[1]*n for _ in range(m)]
    for i in range(1,m):
        for j in range(1,n):
            dp[i][j] = dp[i-1][j] + dp[i][j-1]
    return dp[m-1][n-1]

print(unique_paths(3,7))  # 28
```

---

## 5) Space-optimized 1D DP

### Question
Knapsack with 1D dp.

### Input
`wt=[1,3,4], val=[15,20,30], W=4`

### Output
`35`

### Procedure
Iterate capacity backwards for 0/1 knapsack.

```python
def knap(wt, val, W):
    dp = [0]*(W+1)
    for i in range(len(wt)):
        for w in range(W, wt[i]-1, -1):
            dp[w] = max(dp[w], dp[w-wt[i]] + val[i])
    return dp[W]

print(knap([1,3,4],[15,20,30],4))  # 35
```

---

## 6) Profiling/debugging DP

### Question
Check state table for small input.

### Input
`coins=[1,2,5], amount=5`

### Output
`dp = [0,1,1,2,2,1]`

### Procedure
Print dp table for small case.

```python
def coin_dp(coins, amount):
    INF=10**9
    dp=[INF]*(amount+1)
    dp[0]=0
    for a in range(1,amount+1):
        for c in coins:
            if a-c>=0:
                dp[a]=min(dp[a],dp[a-c]+1)
    return dp

print(coin_dp([1,2,5],5))  # [0, 1, 1, 2, 2, 1]
```
