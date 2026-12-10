# 3. Assignment / Pairing with Bitmask

## 1. Pattern
Assign items to slots with minimum cost / max score / count.

## 2. Question bank

### A) Assignment Problem (n people n jobs)
`dp[mask]` min cost for first k people.

### B) LC 1879 Minimum XOR Sum of Two Arrays
```python
from functools import lru_cache
def minimumXORSum(nums1,nums2):
    n=len(nums1)
    @lru_cache(None)
    def f(mask):
        i=bin(mask).count('1')
        if i==n: return 0
        ans=10**18
        for j in range(n):
            if not (mask>>j)&1:
                ans=min(ans,(nums1[i]^nums2[j])+f(mask|1<<j))
        return ans
    return f(0)
```

### C) LC 2172 Maximum AND Sum of Array
slots have 2 capacity.

### D) LC 526 Beautiful Arrangement

### E) LC 1681 Minimum Incompatibility
partition into groups.

### F) LC 1799 Maximize Score After N Operations
pair elements, gcd score.

### G) LC 1947 Maximum Compatibility Score Sum

### H) LC 2403 Minimum Time to Kill All Monsters

### I) LC 1066 Campus Bikes II

## 3. Edge cases
- unequal sizes
- compatibility constraints
- count ways
- mod
- reconstruct assignment

## 4. Identify
n <= 14/20 and pair/match all items optimally.
