# 4. Subset Sum / Count Subsets / Partition

## 1. Subset Sum (exists?)
```python
def isSubsetSum(arr,target):
    dp=[False]*(target+1); dp[0]=True
    for x in arr:
        for s in range(target,x-1,-1):
            dp[s]=dp[s] or dp[s-x]
    return dp[target]
```

## 2. Count subsets with sum = k
```python
def perfectSum(arr,target):
    dp=[0]*(target+1); dp[0]=1
    for x in arr:
        for s in range(target,x-1,-1):
            dp[s]+=dp[s-x]
    return dp[target]
```

### Zero edge case
If array has zeros, zeros can be included/excluded freely.
Better: count zeros separately.
```python
zeros=arr.count(0)
nums=[x for x in arr if x!=0]
# run DP on nums
ans = dp[target] * (2**zeros)
```
If using direct DP including zeros, loop order matters.

## 3. Partition Equal Subset Sum (LC 416)
```python
total=sum(nums)
if total%2: return False
```

## 4. Minimum subset sum difference (GFG)
Find possible sums up to total//2.
```python
s=sum(arr); half=s//2
dp=[False]*(half+1); dp[0]=True
for x in arr:
    for t in range(half,x-1,-1): dp[t]=dp[t] or dp[t-x]
for t in range(half,-1,-1):
    if dp[t]: return s-2*t
```

## 5. Similar questions
- LC 416 Partition Equal Subset Sum
- LC 494 Target Sum
- LC 1049 Last Stone Weight II
- LC 2035 Minimum Difference (meet in middle)
- GFG Perfect Sum Problem
- GFG Partition array into two arrays to minimize sum difference
- Count partitions with given difference
- Equal sum partition into k subsets (backtracking)

## 6. Edge cases
- target 0
- negative numbers (need offset or meet in middle)
- empty array
- total odd
- duplicates
- zeros
