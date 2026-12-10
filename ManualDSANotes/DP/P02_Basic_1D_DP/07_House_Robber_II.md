# 7. House Robber II (Pattern: circular linear DP)

## 1. Problem
Houses in circle. First and last adjacent. Max non-adjacent sum.

## 2. Key trick
If you rob first, you cannot rob last. If you rob last, cannot rob first.
So split into two linear cases:
- case 1: nums[0..n-2]
- case 2: nums[1..n-1]
Answer = max(case1, case2).

## 3. Code
```python
def rob(nums):
    if len(nums)==1: return nums[0]
    def linear(arr):
        p2,p1=0,0
        for x in arr:
            p2,p1=p1,max(p1,p2+x)
        return p1
    return max(linear(nums[:-1]), linear(nums[1:]))
```

## 4. Edge cases
- n==0 -> 0
- n==1 -> nums[0] (important!)
- n==2 -> max(nums)
- all same
- best includes middle elements only

## 5. Similar circular DP questions

### A) Max sum in circular array (no adjacency)
Same as this.

### B) Maximum Sum Circular Subarray (LC 918)
Different problem (contiguous subarray).
Answer = max(normal Kadane, total - minSubarrayKadane).
Edge case: all negative -> normal Kadane.

### C) Paint house in circle
Try fixing color of first house.

### D) Circular jump / gas station style
sometimes greedy, sometimes DP.

### E) Delete and earn circular version
custom: convert to values then circular robber.

### F) Arrange with first-last constraint
General method: remove one constraint by splitting cases.

### G) Fence painting with circular constraints
count valid colorings.

## 6. Pattern
When ends conflict in circular structure:
- exclude first
- exclude last
- take best

Also works for "can't take both i and j" by case split.

## 7. Practice
- LC 213 House Robber II
- LC 918 Maximum Sum Circular Subarray
- GFG House Robber II
