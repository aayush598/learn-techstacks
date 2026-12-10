# 4. LDS / Non-Decreasing / Monotonic Variants

## 1. Longest Decreasing Subsequence
Reverse condition or reverse array.
`if nums[j] > nums[i]: dp[i]=max(dp[i],dp[j]+1)`

## 2. Non-Decreasing
`nums[j] <= nums[i]`.

## 3. Strictly increasing
`nums[j] < nums[i]`.

## 4. Edge cases
- equal values are main bug.
- [1,2,2,3]: non-decreasing 4, strictly increasing 3.

## 5. Question bank
- LC 300 (strict)
- LC 2111 (non-decreasing in groups)
- Minimum deletions for sorted array
- LC 1671 Mountain
- Longest bitonic
- GFG LDS
- Sort array by removing elements (n-LNDS)

## 6. Decision
Ask: "strictly increasing?" or "non-decreasing?"
