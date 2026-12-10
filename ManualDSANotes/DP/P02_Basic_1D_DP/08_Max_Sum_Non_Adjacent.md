# 8. Maximum Sum of Non-Adjacent Elements (Pattern family)

## 1. Base
`dp[i]=max(dp[i-1], dp[i-2]+arr[i])`.

## 2. Edge cases
- all negative: return 0 if empty subset allowed; else max(arr)
- mixed
- one element
- [ -1, -2, -3 ] answer depends on problem statement

## 3. Variations

### A) Must pick at least one
handle all-negative separately.

### B) Return chosen indices
backtrack from dp table.
```python
def pick(arr):
    n=len(arr)
    dp=[0]*(n)
    # build dp array
    dp[0]=max(0,arr[0])
    if n>1: dp[1]=max(dp[0],arr[1])
    for i in range(2,n):
        dp[i]=max(dp[i-1], dp[i-2]+arr[i])
    i=n-1; res=[]
    while i>=0:
        take = arr[i] + (dp[i-2] if i>=2 else 0)
        skip = dp[i-1] if i>=1 else 0
        if take>=skip:
            if arr[i]>0 or (i==0 and not res): # policy
                res.append(i)
            i-=2
        else:
            i-=1
    return res[::-1]
```

### C) Gap at least g
No two picked within g distance.
`dp[i]=max(dp[i-1], arr[i] + dp[i-g-1])`.

### D) Exactly k non-adjacent picks
`dp[i][k]=max(dp[i-1][k], arr[i]+dp[i-2][k-1])`.

### E) 2-row/array equivalent
Choose values with position constraint.

### F) Max weight independent set in path
Graph view of same problem.

### G) Minimum sum non-adjacent to cover condition
sometimes appears as complement.

### H) Non-adjacent with negative allowed but skip bad
`take = arr[i] + max(0, dp[i-2])`.

### I) House robber with value function
value can be `f(arr[i])`.

## 4. Greedy trap
Example: [5,5,10,100,10,5,5]
Greedy picking local max may fail in other forms; DP is safe.

## 5. Practice
- GFG Stickler Thief
- LC 198
- LC 740
- LC 1388
- CSES/AtCoder non-adjacent variants
