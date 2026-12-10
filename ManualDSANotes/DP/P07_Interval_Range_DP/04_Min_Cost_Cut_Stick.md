# 4. Minimum Cost to Cut a Stick (LC 1547)

## 1. Problem
Stick length n. Cuts at positions cuts[]. Cutting a stick segment costs its length. Min total cost.

## 2. State
Add 0 and n, sort cuts.
`dp[i][j] = min cost to perform cuts between i and j`.

## 3. Transition
`dp[i][j] = min(dp[i][k] + dp[k][j] + cuts[j]-cuts[i])`.

## 4. Code
```python
def minCost(n,cuts):
    cuts=sorted([0]+cuts+[n])
    m=len(cuts)
    dp=[[0]*m for _ in range(m)]
    for L in range(2,m):
        for i in range(0,m-L):
            j=i+L
            dp[i][j]=10**18
            for k in range(i+1,j):
                dp[i][j]=min(dp[i][j], dp[i][k]+dp[k][j] + cuts[j]-cuts[i])
    return dp[0][m-1]
```

## 5. Edge cases
- no cuts => 0
- one cut
- cuts unsorted
- duplicate cuts (usually none)
- n small/large

## 6. Similar questions
- LC 1547
- LC 312 Burst Balloons
- wooden stick/rod cutting (interval)
- matrix chain
- merge stones
