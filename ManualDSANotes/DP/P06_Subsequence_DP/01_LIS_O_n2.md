# 1. Longest Increasing Subsequence (LIS) O(n^2)

## 1. Problem
Given array nums, find length of longest strictly increasing subsequence (not contiguous).

## 2. State
`dp[i] = length of LIS ending at index i`.

## 3. Transition
For each i, look back at all j < i:
- if `nums[j] < nums[i]`: `dp[i] = max(dp[i], dp[j] + 1)`

Base: `dp[i]=1`.

## 4. Code
```python
def lengthOfLIS(nums):
    n=len(nums)
    if n==0: return 0
    dp=[1]*n
    prev=[-1]*n
    best_i=0
    for i in range(n):
        for j in range(i):
            if nums[j] < nums[i] and dp[j]+1 > dp[i]:
                dp[i]=dp[j]+1
                prev[i]=j
        if dp[i] > dp[best_i]: best_i=i
    # reconstruct
    seq=[]
    cur=best_i
    while cur!=-1:
        seq.append(nums[cur]); cur=prev[cur]
    seq.reverse()
    return len(seq), seq
```

## 5. Edge cases
- [] => 0
- [1] => 1
- [5,4,3,2,1] => 1
- [1,1,1,1] => 1 (strict)
- [1,2,2,3] => 3
- negatives: [-5,-2,-1,0]
- large n: O(n^2) ok for n<=2500

## 6. Question bank (similar patterns)

### A) LC 300 LIS
base.

### B) Print LIS (GFG)
prev array.

### C) Number of LIS (LC 673)
maintain `count[i]`.

### D) Longest Decreasing Subsequence
`nums[j] > nums[i]`.

### E) Longest Non-Decreasing Subsequence
`nums[j] <= nums[i]`.

### F) Maximum Sum Increasing Subsequence (GFG)
`dp[i]=nums[i]+max(dp[j])`.

### G) Building Bridges (GFG)
sort by one end, LIS by other.

### H) Box Stacking (GFG hard)
generate rotations, sort, LIS-like DP.

### I) Russian Doll Envelopes (LC 354)
sort + LIS O(n log n).

### J) Longest Bitonic Subsequence (GFG)
LIS left + LDS right.

### K) Minimum deletions to make array sorted
`n - LIS` (non-decreasing as needed).

### L) Minimum removals to make mountain array (LC 1671)
`n - max(lis[i]+lds[i]-1)` with both sides > 1.

### M) Largest Divisible Subset (LC 368)
sort and divisibility condition.

### N) Longest String Chain (LC 1048)
sort by length.

### O) Longest Arithmetic Subsequence (LC 1027)
`dp[i][diff]`.

### P) Longest Arithmetic Subsequence of given difference (LC 1218)
hashmap dp.

### Q) Wiggle Subsequence (LC 376)
up/down states.

### R) Find longest chain (LC 646)
interval chain.

### S) Maximum length pair chain (LC 646)

### T) Increasing Triplet Subsequence (LC 334)
O(n) greedy.

## 7. How to identify
- "subsequence" (order kept)
- "increasing/decreasing/chain"
- pair (i,j) with condition
- can end-at-i state
