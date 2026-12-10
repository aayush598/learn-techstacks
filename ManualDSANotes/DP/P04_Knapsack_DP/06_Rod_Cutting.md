# 6. Rod Cutting

## 1. Problem
Rod of length n. `price[i]` for length i+1. Max revenue. Unlimited cuts.

## 2. DP
```python
def cutRod(price,n):
    dp=[0]*(n+1)
    for len_ in range(1,n+1):
        best=0
        for cut in range(1,len_+1):
            best=max(best, price[cut-1]+dp[len_-cut])
        dp[len_]=best
    return dp[n]
```

## 3. Edge cases
- all prices 0
- no cut better
- n=0

## 4. Similar questions
- GFG Rod Cutting
- LC 1547 Minimum Cost to Cut a Stick (interval DP, different)
- LC 343 Integer Break
- unbounded knapsack
- maximize/minimize pieces
- cut into segments of given lengths (GFG maximize the cut segments)
```python
# dp[l] = max segments to make length l
dp=[-10**9]*(n+1); dp[0]=0
for l in range(1,n+1):
    for x in (a,b,c):
        if l-x>=0: dp[l]=max(dp[l],1+dp[l-x])
```
