# 1. 0/1 Knapsack (Pattern: pick/not pick with capacity)

## 1. Core problem
`n` items, each has `wt[i]`, `val[i]`. Capacity `W`.
Pick each item at most once. Maximize total value.

## 2. State
`dp[i][w] = max value using first i items with capacity w`.

## 3. Transition
For item i (0-based in arrays):
- skip: `dp[i-1][w]`
- take if `wt[i] <= w`: `val[i] + dp[i-1][w-wt[i]]`

`dp[i][w] = max(skip, take)`.

## 4. Base
`dp[0][w]=0` or handle i==0.
If using 1-based items: `dp[0][any]=0`.

## 5. Code

### 2D DP
```python
def knapsack(W, wt, val, n):
    dp = [[0]*(W+1) for _ in range(n+1)]
    for i in range(1, n+1):
        for w in range(W+1):
            dp[i][w] = dp[i-1][w]
            if wt[i-1] <= w:
                dp[i][w] = max(dp[i][w], val[i-1] + dp[i-1][w-wt[i-1]])
    return dp[n][W]
```

### 1D space optimized (IMPORTANT)
Iterate capacity from right to left.
```python
def knapsack(W, wt, val):
    dp = [0]*(W+1)
    for i in range(len(wt)):
        for w in range(W, wt[i]-1, -1):
            dp[w] = max(dp[w], dp[w-wt[i]] + val[i])
    return dp[W]
```
Why reverse? ensures `dp[w-wt[i]]` is from previous item (i-1), not current.

## 6. Edge cases
- `W==0` => 0
- all weights > W => 0
- zero value items
- zero weight item? if value positive and 0/1, can take once; if unbounded would be infinite
- exact capacity needed: initialize `dp[0]=0`, others `-inf`
- negative values: usually ignore item
- W large (10^9) can't use array; use meet-in-middle or value-based DP
- n small (40) meet-in-middle

## 7. Similar questions / variations

### A) Subset Sum (LC 416 related)
Value = weight. Can we make sum S?
```python
dp=[False]*(S+1); dp[0]=True
for x in nums:
    for s in range(S,x-1,-1):
        dp[s] = dp[s] or dp[s-x]
```

### B) Partition Equal Subset Sum (LC 416)
Total sum must be even. target = total/2.

### C) Count subsets with given sum (GFG Perfect Sum Problem)
```python
dp=[0]*(target+1); dp[0]=1
for x in arr:
    for s in range(target,x-1,-1):
        dp[s] += dp[s-x]
```
Edge case zeros: `[0,0]`, target 0 => 4 subsets. Handle zeros separately: `dp[0]=2^(zero_count)`.

### D) Minimum subset sum difference (LC 2035 hard / GFG)
Find all possible sums s1 <= total/2.
ans = total - 2*s1.

### E) Target Sum (LC 494)
assign +/- => subset sum P=(total+target)/2.

### F) Partitions with given difference (GFG)
P-N=diff, P+N=total.

### G) 0/1 Knapsack with reconstruction
Keep chosen table.
```python
take=[[False]*(W+1) for _ in range(n+1)]
# when take item: take[i][w]=True
# backtrack from n,W
```

### H) Exactly capacity (not at most)
init: `dp=[-inf]*(W+1); dp[0]=0`

### I) Exactly K items
State: `dp[w][k]`.
```python
# 3D -> 2D
for item in items:
  for w in range(W,wt-1,-1):
    for k in range(K,0,-1):
      dp[w][k]=max(dp[w][k], dp[w-wt][k-1]+val)
```

### J) At most K items
max over k<=K.

### K) Minimum number of items to reach sum
`dp[s]=min(dp[s], dp[s-x]+1)`.

### L) Knapsack with large W but small values
State by value: `dp[v] = minimum weight to get value v`.
Answer max v with dp[v] <= W.

### M) Ones and Zeroes (LC 474)
2D capacity (zeros, ones). 0/1 per string.

### N) Last Stone Weight II (LC 1049)
minimize difference => subset closest to total/2.

### O) Profitable Schemes (LC 879)
3D DP: index, people, profit(min cap).

### P) Tallest Billboard (LC 956)
DP by difference: `dp[diff]=max taller height`.

## 8. How to recognize
- choose/skip items
- limited capacity
- each item once
- max value/count/possible

## 9. Practice
- GFG 0-1 Knapsack
- LC 416 Partition Equal Subset Sum
- LC 494 Target Sum
- LC 1049 Last Stone Weight II
- LC 474 Ones and Zeroes
- LC 698 Partition to K Equal Sum Subsets (backtracking+bitmask)
