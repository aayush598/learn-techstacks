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

---

## 7) `defaultdict` for sparse DP

### Question
Count subarrays with sum k.

### Input
`nums=[1,2,3], k=3`

### Output
`2`

```python
from collections import defaultdict

def subarray_sum(nums,k):
    seen=defaultdict(int); seen[0]=1
    s=ans=0
    for x in nums:
        s+=x; ans+=seen[s-k]; seen[s]+=1
    return ans

print(subarray_sum([1,2,3],3))  # 2
```

---

## 8) `deque` for monotonic DP

### Question
Sliding window minimum.

### Input
`nums=[3,1,2,4], k=2`

### Output
`[1,1,2]`

```python
from collections import deque

def window_min(nums,k):
    dq=deque(); ans=[]
    for i,x in enumerate(nums):
        while dq and dq[0]<=i-k: dq.popleft()
        while dq and nums[dq[-1]]>=x: dq.pop()
        dq.append(i)
        if i>=k-1: ans.append(nums[dq[0]])
    return ans

print(window_min([3,1,2,4],2))  # [1,1,2]
```

---

## 9) `bisect` in DP

### Question
LIS length.

### Input
`[3,1,2,2,3]`

### Output
`3`

```python
import bisect

def lis(nums):
    tails=[]
    for x in nums:
        i=bisect.bisect_left(tails,x)
        if i==len(tails): tails.append(x)
        else: tails[i]=x
    return len(tails)

print(lis([3,1,2,2,3]))  # 3
```

---

## 10) `heapq` for Dijkstra/state transition

### Question
Min path cost in graph.

### Input
`n=3, edges=[(0,1,1),(1,2,1),(0,2,5)]`

### Output
`2`

```python
import heapq

def dijkstra(n,edges,src=0):
    g=[[] for _ in range(n)]
    for u,v,w in edges: g[u].append((v,w)); g[v].append((u,w))
    INF=10**18
    dist=[INF]*n; dist[src]=0
    pq=[(0,src)]
    while pq:
        d,u=heapq.heappop(pq)
        if d!=dist[u]: continue
        for v,w in g[u]:
            nd=d+w
            if nd<dist[v]: dist[v]=nd; heapq.heappush(pq,(nd,v))
    return dist

print(dijkstra(3,[(0,1,1),(1,2,1),(0,2,5)]))  # [0,1,2]
```

---

## 11) Bitmask operations

### Question
Iterate subsets.

### Input
`n=3`

### Output
masks 0..7

```python
n=3
masks=list(range(1<<n))
print(masks)  # [0,1,2,3,4,5,6,7]
print(bin(5), (5>>0)&1, (5>>2)&1)
```

---

## 12) Fast I/O / recursion tradeoff

### Question
Use iterative DP to avoid recursion depth.

### Input
`n=10^5`

### Output
iterative result

```python
# iterative avoids RecursionError
import sys
sys.set_int_max_str_digits(0)

def fib_iter(n):
    a,b=0,1
    for _ in range(n): a,b=b,a+b
    return a

print(fib_iter(10))  # 55
```
