# 6. Maximum Sum Increasing Subsequence (MSIS)

## 1. State
`dp[i] = max sum of increasing subsequence ending at i`.

## 2. Code
```python
def maxSumIS(arr):
    n=len(arr)
    dp=arr[:]
    for i in range(n):
        for j in range(i):
            if arr[j] < arr[i]:
                dp[i]=max(dp[i], dp[j]+arr[i])
    return max(dp) if dp else 0
```

## 3. Edge cases
- all negative: answer is max element (if must pick one)
- mixed: [-1,1,-2,2]
- duplicates strict/non-strict
- single

## 4. Question bank
- GFG Maximum Sum Increasing Subsequence
- LC 300 (length version)
- Maximum sum increasing subsequence with difference 1
- LC 1218 arithmetic difference
- Weighted LIS
- Max sum bitonic subsequence

## 5. Pattern
Same as LIS but weight = arr[i] not 1.
