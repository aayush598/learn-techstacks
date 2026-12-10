# 9. Maximum Subarray / Kadane (Pattern: best ending here)

## 1. Problem
Find contiguous subarray with largest sum.

## 2. State
`dp[i] = max sum of subarray ending exactly at i`.

## 3. Transition
`dp[i] = max(nums[i], nums[i] + dp[i-1])`

## 4. Code
```python
def maxSubArray(nums):
    best = cur = nums[0]
    start=end=s=0
    for i in range(1,len(nums)):
        if nums[i] > cur + nums[i]:
            cur = nums[i]
            s=i
        else:
            cur = cur + nums[i]
        if cur > best:
            best=cur; start=s; end=i
    return best, start, end
```

## 5. Edge cases
- all negative: [-3,-2,-5] => -2
- if empty subarray allowed => max(0,ans)
- single element
- overflow in C++
- mix with zeros

## 6. Similar questions

### A) Minimum subarray sum
`cur=min(x,cur+x)`.

### B) Maximum product subarray (LC 152)
track min and max.

### C) Maximum circular subarray (LC 918)
`ans=max(maxKadane, total-minKadane)`; if all negative return maxKadane.

### D) Max sum subarray of size k
fixed-size sliding window.

### E) Longest/shortest subarray with sum k
prefix sum + hashmap.

### F) Max subarray with one deletion (LC 1186)
`noDel = max(x, noDel+x)`
`oneDel = max(oneDel+x, noDelPrev)`
where oneDel uses previous noDel (deletes current).

### G) K concatenation max sum (LC 1191)
Kadane on 1 or 2 copies + total sum.

### H) Maximum absolute sum (LC 1749)
max(max subarray, -min subarray).

### I) 2D max sum rectangle
fix top/bottom rows, run Kadane on column sums. O(r^2*c).

### J) Best time to buy/sell stock
difference array + Kadane.

### K) Max sum with no adjacent is different (not contiguous)
don't confuse.

## 7. When to use ending-at-i
Contiguous constraint usually means `dp[i]` ends at i.

## 8. Practice
- LC 53 Maximum Subarray
- LC 918
- LC 1186
- LC 152
- LC 1749
- GFG Kadane's Algorithm
