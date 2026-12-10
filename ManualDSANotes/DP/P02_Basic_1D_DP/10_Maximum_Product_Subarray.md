# 10. Maximum Product Subarray (Pattern: track min and max)

## 1. Problem
Contiguous subarray with maximum product.

## 2. Why track min
Negative number flips signs:
small negative min can become largest positive after multiply by negative.

## 3. Transition
For x:
`maxEnd = max(x, maxEnd*x, minEnd*x)`
`minEnd = min(x, maxEnd_old*x, minEnd*x)`

## 4. Code
```python
def maxProduct(nums):
    ans = curMax = curMin = nums[0]
    for x in nums[1:]:
        if x < 0:
            curMax, curMin = curMin, curMax
        curMax = max(x, curMax*x)
        curMin = min(x, curMin*x)
        ans = max(ans, curMax)
    return ans
```

## 5. Edge cases
- [0,2] => 2
- [-2,0,-1] => 0
- [-2,3,-4] => 24
- [-3,-1,-1] => 3
- single negative [-5]
- zeros split array
- odd/even negatives

## 6. Similar questions

### A) Max product of three numbers (LC 628)
not subarray DP, sorting/math.

### B) Subarray product less than k (LC 713)
sliding window (positive numbers).

### C) Maximum product subarray with at most k negatives
extension.

### D) Maximum sum subarray
Kadane.

### E) Max absolute value product
track min/max.

### F) Product except self
prefix/suffix.

### G) Split array into subarrays with max product sum
harder.

## 7. Practice
- LC 152 Maximum Product Subarray
- LC 1567 Maximum Length of Subarray With Positive Product
- GFG Maximum Product Subarray
