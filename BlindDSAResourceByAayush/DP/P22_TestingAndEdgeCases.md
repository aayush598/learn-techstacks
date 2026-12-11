# P22 — Testing and Edge Cases

## Goal
Before trusting a DP solution, test small, edge, and worst cases.

---

## 1) Empty / zero input

### Question
Coin change with amount 0.

### Input
`coins=[1,2,5], amount=0`

### Output
`0`

### Procedure
No coins needed.

```python
def coin_change(coins, amount):
    INF=10**9
    dp=[INF]*(amount+1)
    dp[0]=0
    for a in range(1,amount+1):
        for c in coins:
            if a-c>=0:
                dp[a]=min(dp[a], dp[a-c]+1)
    return -1 if dp[amount]==INF else dp[amount]

print(coin_change([1,2,5],0))  # 0
```

---

## 2) Impossible case

### Question
Amount cannot be formed.

### Input
`coins=[2], amount=3`

### Output
`-1`

### Procedure
dp[1]=inf, dp[2]=1, dp[3]=inf => -1.

```python
def coin_change(coins, amount):
    INF=10**9
    dp=[INF]*(amount+1)
    dp[0]=0
    for a in range(1,amount+1):
        for c in coins:
            if a-c>=0:
                dp[a]=min(dp[a], dp[a-c]+1)
    return -1 if dp[amount]==INF else dp[amount]

print(coin_change([2],3))  # -1
```

---

## 3) Single element

### Question
House robber with one house.

### Input
`nums=[5]`

### Output
`5`

### Procedure
Only choice is take it.

```python
def rob(nums):
    prev2, prev1 = 0, 0
    for x in nums:
        prev2, prev1 = prev1, max(prev1, prev2 + x)
    return prev1

print(rob([5]))  # 5
```

---

## 4) All same / all increasing

### Question
LIS when already increasing.

### Input
`nums=[1,2,3,4]`

### Output
`4`

### Procedure
Each element extends previous.

```python
def lis(nums):
    dp=[1]*len(nums)
    for i in range(len(nums)):
        for j in range(i):
            if nums[j] < nums[i]:
                dp[i]=max(dp[i], dp[j]+1)
    return max(dp) if dp else 0

print(lis([1,2,3,4]))  # 4
```

---

## 5) Negative/zero values (where valid)

### Question
Max path sum can include negatives.

### Input
`nums tree = [-3]`

### Output
`-3`

### Procedure
Do not force 0 when all negative.

```python
class Node:
    def __init__(self,val,left=None,right=None):
        self.val=val; self.left=left; self.right=right

def max_path_sum(root):
    ans=float('-inf')
    def gain(node):
        nonlocal ans
        if not node: return 0
        left=max(0,gain(node.left))
        right=max(0,gain(node.right))
        ans=max(ans,node.val+left+right)
        return node.val+max(left,right)
    gain(root)
    return ans

print(max_path_sum(Node(-3)))  # -3
```

---

## 6) Overflow / modulo check

### Question
Count ways can be large.

### Input
`n=3 for a counting DP, MOD=10**9+7`

### Output
use modulo at each addition

### Procedure
For large counts: `(ans + val) % MOD`.

```python
MOD = 10**9 + 7

def ways_example(n):
    dp = [0] * (n+1)
    dp[0] = 1
    for i in range(1, n+1):
        dp[i] = (dp[i-1] + (dp[i-2] if i>=2 else 0)) % MOD
    return dp[n]

print(ways_example(3))  # 3
```

---

## Quick DP test checklist
- smallest input (`n=0`, `n=1`, empty string)
- impossible answer
- all equal values
- strictly increasing/decreasing
- duplicates
- large answer/modulo
- compare brute force vs DP on small random cases

---

## 7) Duplicates

### Question
LIS with duplicates should be non-decreasing if problem states.

### Input
`nums=[2,2,2]`

### Output
`LIS strict=1`, `non-decreasing=3`

```python
import bisect

def lis_strict(nums):
    tails=[]
    for x in nums:
        i=bisect.bisect_left(tails,x)
        if i==len(tails): tails.append(x)
        else: tails[i]=x
    return len(tails)

def lis_nondecreasing(nums):
    tails=[]
    for x in nums:
        i=bisect.bisect_right(tails,x)
        if i==len(tails): tails.append(x)
        else: tails[i]=x
    return len(tails)

print(lis_strict([2,2,2]), lis_nondecreasing([2,2,2]))  # 1 3
```

---

## 8) Strictly increasing / decreasing

### Question
House robber with decreasing values.

### Input
`[5,4,3,2,1]`

### Output
`9` (5+3+1)

```python
def rob(nums):
    p2,p1=0,0
    for x in nums:
        p2,p1=p1,max(p1,p2+x)
    return p1

print(rob([5,4,3,2,1]))  # 9
```

---

## 9) Off-by-one / boundaries

### Question
Unique paths small grid.

### Input
`m=1,n=5`

### Output
`1`

```python
def unique_paths(m,n):
    dp=[[1]*n for _ in range(m)]
    for i in range(1,m):
        for j in range(1,n):
            dp[i][j]=dp[i-1][j]+dp[i][j-1]
    return dp[m-1][n-1]

print(unique_paths(1,5))  # 1
```

---

## 10) Reconstruction correctness

### Question
Return actual LIS.

### Input
`[10,9,2,5,3,7,101,18]`

### Output
`[2,3,7,18]` (one valid)

```python
def lis_path(nums):
    n=len(nums)
    dp=[1]*n; parent=[-1]*n; best=0
    for i in range(n):
        for j in range(i):
            if nums[j]<nums[i] and dp[j]+1>dp[i]:
                dp[i]=dp[j]+1; parent[i]=j
        if dp[i]>dp[best]: best=i
    res=[]
    while best!=-1:
        res.append(nums[best]); best=parent[best]
    return res[::-1]

print(lis_path([10,9,2,5,3,7,101,18]))  # [2,3,7,18]
```

---

## 11) Recursion depth

### Question
Deep recursion for tree/DFS.

### Input
deep chain

### Output
works after limit set

```python
import sys
sys.setrecursionlimit(10**7)

def f(n):
    if n==0: return 0
    return 1+f(n-1)

print(f(2000))  # 2000
```

---

## 12) Modulo edge cases

### Question
Count ways mod 10^9+7.

### Input
`n=5`

### Output
`8`

```python
MOD=10**9+7

def climb_mod(n):
    if n<=1: return 1
    a,b=1,1
    for _ in range(2,n+1):
        a,b=b,(a+b)%MOD
    return b

print(climb_mod(5))  # 8
```
