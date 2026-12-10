# 8. Multi-Constraint Knapsack

## 1. Two constraints
State: `dp[c1][c2]`.

### Ones and Zeroes (LC 474)
```python
def findMaxForm(strs,m,n):
    dp=[[0]*(n+1) for _ in range(m+1)]
    for s in strs:
        z=s.count('0'); o=len(s)-z
        for i in range(m,z-1,-1):
            for j in range(n,o-1,-1):
                dp[i][j]=max(dp[i][j],1+dp[i-z][j-o])
    return dp[m][n]
```

## 2. Weight + volume
3 loops: item, weight desc, volume desc.

## 3. With item count
`dp[w][k]`.

## 4. Similar questions
- LC 474 Ones and Zeroes
- LC 879 Profitable Schemes
- LC 3187 (varies)
- GFG 2D knapsack
- NASA/job assignment with 2 limits

## 5. Edge cases
- too many dimensions (3+ small only)
- 0 limits
