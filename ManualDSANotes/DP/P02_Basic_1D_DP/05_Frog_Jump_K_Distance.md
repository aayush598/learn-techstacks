# 5. Frog Jump with K Distance (Pattern: window of previous states)

## 1. Problem
From index i, frog can jump to i+1 ... i+k.
Min energy to reach n-1.

## 2. Transition
`dp[i] = min(dp[i-j] + abs(h[i]-h[i-j]))` for j=1..k.

## 3. Code
```python
def minimizeCost(h,k):
    n=len(h)
    dp=[10**15]*n
    dp[0]=0
    for i in range(1,n):
        for j in range(1,k+1):
            p=i-j
            if p<0: break
            dp[i]=min(dp[i], dp[p]+abs(h[i]-h[p]))
    return dp[n-1]
```

## 4. Complexity
Time O(n*k), space O(n).

## 5. Edge cases
- k<=0
- k==1 only one path
- k>=n-1 direct jump
- n==1

## 6. Similar questions

### A) K stairs climb count
`dp[i]=sum(dp[i-j])`.

### B) Max/min reward with k jumps
same but max.

### C) Jump with variable cost matrix
`dp[i]=min(dp[j]+cost[j][i])`.

### D) LC 1696 Jump Game VI
`nums` array, jump at most k steps, maximize score.
Use DP + monotonic deque.
```python
from collections import deque
def maxResult(nums,k):
    n=len(nums)
    dp=[0]*n
    dp[0]=nums[0]
    dq=deque([0])
    for i in range(1,n):
        while dq and dq[0] < i-k:
            dq.popleft()
        dp[i]=nums[i]+dp[dq[0]]
        while dq and dp[dq[-1]] <= dp[i]:
            dq.pop()
        dq.append(i)
    return dp[n-1]
```
This is a major pattern: **1D DP + sliding window max/min**.

### E) LC 1425 Constrained Subsequence Sum
Same as 1696 but can start/end anywhere.

### F) Minimum jumps to reach home (LC 1654)
has forward/backward/forbidden constraints.

### G) Bounded window transitions
Whenever `dp[i]` depends on max/min in previous k, use deque.

## 7. When deque optimization applies
`dp[i] = val[i] + best(dp[i-1]...dp[i-k])`.
If just sum, use sliding window sum.

## 8. Practice
- GFG Minimal Cost / Frog Jump K
- LC 1696 Jump Game VI
- LC 1425 Constrained Subsequence Sum
- LC 239 Sliding Window Maximum
