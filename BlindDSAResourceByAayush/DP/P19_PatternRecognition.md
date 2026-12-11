# P19 — Pattern Recognition

## How to identify DP quickly

### Checklist
1. Ask for min/max/count/possible?
2. Same subproblem appears again?
3. Current choice affects future?
4. Can define state + transition?

---

## 1) "Can we form sum?" -> Knapsack/Subset DP

### Question
Can pick numbers to make sum 9?

### Input
`arr=[2,3,7,8], target=9`

### Output
`True` (2+7)

```python
def can_sum(arr, target):
    dp = [False] * (target + 1)
    dp[0] = True
    for x in arr:
        for s in range(target, x - 1, -1):
            dp[s] = dp[s] or dp[s - x]
    return dp[target]

print(can_sum([2,3,7,8], 9))  # True
```

---

## 2) "Two strings compare" -> String DP

### Question
Minimum deletions to make strings equal.

### Input
`s1="sea", s2="eat"`

### Output
`2` (LCS "ea", deletions 1+1)

```python
def min_deletions_make_equal(s1, s2):
    n,m=len(s1),len(s2)
    dp=[[0]*(m+1) for _ in range(n+1)]
    for i in range(1,n+1):
        for j in range(1,m+1):
            if s1[i-1]==s2[j-1]: dp[i][j]=dp[i-1][j-1]+1
            else: dp[i][j]=max(dp[i-1][j],dp[i][j-1])
    lcs = dp[n][m]
    return (n-lcs) + (m-lcs)

print(min_deletions_make_equal("sea","eat"))  # 2
```

---

## 3) "Take/skip with adjacent constraint" -> 1D DP

### Question
Max money without robbing adjacent houses.

### Input
`nums=[2,7,9,3,1]`

### Output
`12`

```python
def rob(nums):
    prev2=0; prev1=0
    for x in nums:
        prev2, prev1 = prev1, max(prev1, prev2 + x)
    return prev1

print(rob([2,7,9,3,1]))  # 12
```

---

## 4) "Interval choose/split" -> Interval DP

### Question
Minimum score triangulation (example interval DP form).

### Input
`values=[1,2,3]`

### Output
`6`

```python
def min_score_triangulation(values):
    n=len(values)
    dp=[[0]*n for _ in range(n)]
    for L in range(3,n+1):
        for i in range(n-L+1):
            j=i+L-1
            dp[i][j]=10**9
            for k in range(i+1,j):
                dp[i][j]=min(dp[i][j], dp[i][k]+dp[k][j]+values[i]*values[k]*values[j])
    return dp[0][n-1]

print(min_score_triangulation([1,2,3]))  # 6
```

---

## 5) "Small n <= 20, visit/select all" -> Bitmask DP

### Question
Minimum assignment cost.

### Input
`cost=[[9,2,7],[6,4,3],[5,8,1]]`

### Output
`8`

```python
def assign(cost):
    n=len(cost); N=1<<n
    dp=[10**9]*N; dp[0]=0
    for mask in range(N):
        i=bin(mask).count('1')
        if i>=n: continue
        for j in range(n):
            if not (mask&(1<<j)):
                nm=mask|(1<<j); dp[nm]=min(dp[nm],dp[mask]+cost[i][j])
    return dp[N-1]

print(assign([[9,2,7],[6,4,3],[5,8,1]]))  # 8
```

---

## 6) "Split interval optimally" -> Interval DP

### Question
MCM.

### Input
`[10,30,5,60]`

### Output
`4500`

```python
def mcm(p):
    n=len(p)-1
    dp=[[0]*(n+1) for _ in range(n+1)]
    for L in range(2,n+1):
        for i in range(1,n-L+2):
            j=i+L-1; dp[i][j]=10**9
            for k in range(i,j): dp[i][j]=min(dp[i][j],dp[i][k]+dp[k+1][j]+p[i-1]*p[k]*p[j])
    return dp[1][n]

print(mcm([10,30,5,60]))  # 4500
```

---

## 7) "Tree + include/exclude parent-child" -> Tree DP

### Question
House robber on tree.

### Input
`[3,2,3,null,3,null,1]` (level order concept)

### Output
`7`

```python
class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right

def rob_tree(root):
    def dfs(node):
        if not node: return (0,0)
        l=dfs(node.left); r=dfs(node.right)
        return (max(l)+max(r), node.val+l[0]+r[0]) # (skip,take)
    return max(dfs(root))

root=Node(3,Node(2,None,Node(3)),Node(3,None,Node(1)))
print(rob_tree(root))  # 7
```

---

## 8) "Count numbers in range with digit property" -> Digit DP

### Question
Count numbers <= N with digit sum 5.

### Input
`N=20`

### Output
`2` (5,14)

```python
from functools import lru_cache

def count_sum_upto(N,target):
    s=list(map(int,str(N)))
    @lru_cache(None)
    def dp(pos,rem,tight):
        if rem<0: return 0
        if pos==len(s): return 1 if rem==0 else 0
        limit=s[pos] if tight else 9
        return sum(dp(pos+1,rem-d,tight and d==limit) for d in range(limit+1))
    return dp(0,target,True)

print(count_sum_upto(20,5))  # 2
```

---

## 9) "Expected/probability of state transitions" -> Probability DP

### Question
Probability of reaching >= target in dice throws.

### Input
`n=1, k=6, target=3`

### Output
`0.666667`

```python
def prob_target(n,k,target):
    # dp[i]=prob to get sum i
    dp=[0.0]*(target+1)
    dp[0]=1.0
    for _ in range(n):
        new=[0.0]*(target+1)
        for s in range(target):
            if dp[s]==0: continue
            for face in range(1,k+1):
                ns=min(target,s+face)
                new[ns]+=dp[s]/k
        dp=new
    return round(dp[target],6)

print(prob_target(1,6,3))  # 0.666667
```

---

## 10) "Best move against optimal opponent" -> Game DP

### Question
Can first player win Nim?

### Input
`[1,2,3]`

### Output
`False`

```python
def nim_win(piles):
    x=0
    for p in piles: x^=p
    return x!=0

print(nim_win([1,2,3]))  # False
```
