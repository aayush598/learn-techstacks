# 3. Print LIS and Count LIS

## 1. Print LIS
Use `dp[i]` and `prev[i]`.

## 2. Count LIS (LC 673)
```python
def findNumberOfLIS(nums):
    n=len(nums)
    dp=[1]*n
    cnt=[1]*n
    for i in range(n):
        for j in range(i):
            if nums[j] < nums[i]:
                if dp[j]+1 > dp[i]:
                    dp[i]=dp[j]+1
                    cnt[i]=cnt[j]
                elif dp[j]+1 == dp[i]:
                    cnt[i]+=cnt[j]
    best=max(dp)
    return sum(c for l,c in zip(dp,cnt) if l==best)
```

## 3. Edge cases
- duplicates: [2,2,2,2] answer 4 (each single element)
- [1,3,5,4,7] two LIS of length 4
- negative
- overflow count

## 4. Question bank
- LC 673 Number of Longest Increasing Subsequence
- GFG Printing LIS
- GFG Number of LIS
- Count increasing subsequences
- Print all LIS
- LC 300 LIS
- LC 368 largest divisible subset (print)

## 5. Pattern
When asked "number of optimal answers", add count array parallel to dp.
