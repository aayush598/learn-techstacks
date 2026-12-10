# 7. Largest Divisible Subset

## 1. Problem
Largest subset where for every pair (a,b), a%b==0 or b%a==0.
Return subset.

## 2. Trick
Sort array. If largest divides current, chain is valid.
`dp[i] = size of divisible subset ending at i`.

```python
def largestDivisibleSubset(nums):
    nums.sort(); n=len(nums)
    dp=[1]*n; prev=[-1]*n; best=0
    for i in range(n):
        for j in range(i):
            if nums[i]%nums[j]==0 and dp[j]+1>dp[i]:
                dp[i]=dp[j]+1; prev[i]=j
        if dp[i]>dp[best]: best=i
    res=[]; cur=best
    while cur!=-1:
        res.append(nums[cur]); cur=prev[cur]
    return res[::-1]
```

## 3. Edge cases
- [1]
- [1,2,3] => [1,2] or [1,3]
- powers of two
- primes
- duplicates [1,2,2]

## 4. Question bank
- LC 368 Largest Divisible Subset
- GFG Largest Divisible Pairs Subset
- Similar to LIS
- Longest chain of pairs
