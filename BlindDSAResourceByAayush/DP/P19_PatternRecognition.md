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
