# 6. House Robber (Pattern: pick / not pick with adjacency)

## 1. Problem
`nums[i]` money in house i. Adjacent houses cannot both be robbed. Max money.

## 2. State
`dp[i] = max money from houses 0..i`.

## 3. Choices
- Not rob i: `dp[i-1]`
- Rob i: `nums[i] + dp[i-2]`

`dp[i] = max(dp[i-1], dp[i-2] + nums[i])`

## 4. Code
```python
def rob(nums):
    prev2, prev1 = 0, 0  # dp[i-2], dp[i-1]
    for x in nums:
        cur = max(prev1, prev2 + x)
        prev2, prev1 = prev1, cur
    return prev1
```

## 5. Edge cases
- [] -> 0
- [5] -> 5
- [2,1,1,2] -> 4
- all zeros -> 0
- negatives present: if allowed to skip all, treat negative as 0; if must rob some, different
- two houses -> max

## 6. Similar questions / variations

### A) Max Sum Non-Adjacent Elements (same)
GFG/CN version.

### B) House Robber II (circle)
First and last adjacent.
Answer = `max(rob(nums[:-1]), rob(nums[1:]))`.
Edge case: n==1.

### C) House Robber III (tree)
State per node: rob node or not.
`robNode = node.val + skipLeft + skipRight`
`skipNode = max(robLeft,skipLeft) + max(robRight,skipRight)`

### D) Delete and Earn (LC 740)
Pick number x, earn x points, delete x-1 and x+1.
Transform to frequency array: `gain[v] = v * count[v]`, then house robber on values.
```python
from collections import Counter
def deleteAndEarn(nums):
    c=Counter(nums)
    mx=max(nums)
    prev2,prev1=0,0
    for v in range(mx+1):
        cur=max(prev1, prev2 + v*c.get(v,0))
        prev2,prev1=prev1,cur
    return prev1
```

### E) Pizza With 3n Slices (LC 1388)
Circular + choose n non-adjacent from 3n.
Reduce to linear: `solve(arr[:-1], n)` and `solve(arr[1:], n)`.
State: `dp[i][k]` max sum using first i items picking k.

```python
def maxSizeSlices(slices):
    def solve(arr):
        m=len(arr)
        k=(len(slices))//3
        dp=[[0]*(k+1) for _ in range(m+1)]
        for i in range(1,m+1):
            for j in range(1,k+1):
                take = arr[i-1] + (dp[i-2][j-1] if i>=2 else (0 if j==1 else -10**15))
                dp[i][j]=max(dp[i-1][j], take)
        return dp[m][k]
    return max(solve(slices[:-1]), solve(slices[1:]))
```

### F) Max sum with no 3 consecutive
State can be:
- `dp[i]` best till i
- or track skip one of last 3.
Alternative:
`dp[i] = max(dp[i-1], dp[i-2]+a[i], dp[i-3]+a[i-1]+a[i])`.

### G) Non-adjacent with exactly k picks
`dp[i][k]=max(dp[i-1][k], dp[i-2][k-1]+nums[i])`.

### H) Min cost to make no two adjacent selected
Complement / inverse.

### I) Paint House (adjacency on colors)
Adjacent houses different colors: previous-choice DP.

### J) Maximum alternating subsequence sum
Pick/not pick with alternating sign.

### K) Stickler thief / max loot
Same names.

## 7. How to identify
- "cannot pick adjacent"
- "if pick this, cannot pick next"
- "delete neighbors"
This is **include/exclude DP**.

## 8. Practice
- LC 198 House Robber
- LC 213 House Robber II
- LC 337 House Robber III
- LC 740 Delete and Earn
- LC 1388 Pizza With 3n Slices
- GFG Stickler Thief
- GFG Max Sum without Adjacents
