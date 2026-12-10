# 5. Bitonic Subsequence

## 1. Problem
Subsequence increases then decreases. (Mountain)

## 2. Method
- `inc[i]` = LIS ending at i
- `dec[i]` = LDS starting at i
- ans = max(inc[i]+dec[i]-1)

```python
def LongestBitonicSequence(nums):
    n=len(nums)
    inc=[1]*n; dec=[1]*n
    for i in range(n):
        for j in range(i):
            if nums[j] < nums[i]: inc[i]=max(inc[i],inc[j]+1)
    for i in range(n-1,-1,-1):
        for j in range(n-1,i,-1):
            if nums[j] < nums[i]: dec[i]=max(dec[i],dec[j]+1)
    ans=0
    for i in range(n):
        if inc[i]>1 and dec[i]>1:
            ans=max(ans,inc[i]+dec[i]-1)
    return ans
```

## 3. Edge cases
- pure increasing not bitonic unless problem states otherwise
- pure decreasing
- [1,2,3,4] => 0 for strict mountain, 4 for bitonic depending definition
- duplicates

## 4. Question bank
- GFG Longest Bitonic Subsequence
- LC 1671 Minimum Number of Removals to Make Mountain Array
- LC 941 Valid Mountain Array
- LC 845 Longest Mountain in Array (contiguous)
- Maximum mountain sum

## 5. Contiguous vs subsequence
Mountain subarray contiguous: LC 845.
Mountain subsequence: bitonic DP.
