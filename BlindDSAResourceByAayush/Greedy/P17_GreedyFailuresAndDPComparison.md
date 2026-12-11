# P17 — Greedy Failure Cases and DP Comparison

## Rule
If local best blocks future better combination, greedy may fail.

---

## 1) 0/1 Knapsack Greedy Fails

### Question
0/1 knapsack: cannot break items.

### Input
`items=[(60,10),(100,20),(120,30)], W=50`

### Output
Greedy by ratio gives 160, optimal is 220

```python
# optimal DP
def knapsack_01(items,W):
    n=len(items)
    dp=[[0]*(W+1) for _ in range(n+1)]
    for i in range(1,n+1):
        v,w=items[i-1]
        for cap in range(W+1):
            dp[i][cap]=dp[i-1][cap]
            if w<=cap: dp[i][cap]=max(dp[i][cap],dp[i-1][cap-w]+v)
    return dp[n][W]

print(knapsack_01([(60,10),(100,20),(120,30)],50))  # 220
```

---

## 2) Coin Change Greedy Fails

### Input
`coins=[1,3,4], amount=6`

### Output
Greedy [4,1,1], optimal [3,3]

```python
def min_coins(coins,amount):
    INF=10**9
    dp=[INF]*(amount+1); dp[0]=0
    for a in range(1,amount+1):
        for c in coins:
            if a-c>=0: dp[a]=min(dp[a],dp[a-c]+1)
    return dp[amount]

print(min_coins([1,3,4],6))  # 2
```

---

## 3) Weighted Interval Scheduling Greedy Fails

### Question
Max profit non-overlapping intervals (weighted).

### Input
`jobs=[(1,3,5),(2,5,6),(4,6,5),(6,7,4),(5,8,11),(7,9,2)]` (s,e,p)

### Output
Optimal `17` (5+6+4+2) or (6+11)? use DP

```python
import bisect

def weighted_interval(jobs):
    jobs=sorted(jobs,key=lambda x:x[1])
    ends=[e for _,e,_ in jobs]
    n=len(jobs)
    dp=[0]*n
    for i,(s,e,p) in enumerate(jobs):
        incl=p
        j=bisect.bisect_right(ends,s)-1
        if j>=0: incl+=dp[j]
        dp[i]=max(incl, dp[i-1] if i else 0)
    return dp[-1]

print(weighted_interval([(1,3,5),(2,5,6),(4,6,5),(6,7,4),(5,8,11),(7,9,2)]))  # 17
```

---

## 4) Min Path Sum Greedy Fails

### Question
Grid min path sum moving right/down.

### Input
`[[1,3,1],[1,5,1],[4,2,1]]`

### Output
`7`

```python
def min_path_sum(grid):
    m,n=len(grid),len(grid[0])
    dp=[[0]*n for _ in range(m)]
    dp[0][0]=grid[0][0]
    for i in range(m):
        for j in range(n):
            if i==0 and j==0: continue
            up=dp[i-1][j] if i>0 else 10**9
            left=dp[i][j-1] if j>0 else 10**9
            dp[i][j]=grid[i][j]+min(up,left)
    return dp[m-1][n-1]

print(min_path_sum([[1,3,1],[1,5,1],[4,2,1]]))  # 7
```

---

## 5) When greedy is safe

| Problem | Why safe |
|---|---|
| Activity selection by earliest finish | exchange argument |
| Fractional knapsack by ratio | can take fraction |
| Dijkstra non-negative | settled node has shortest dist |
| MST Kruskal/Prim | cut/cycle property |
