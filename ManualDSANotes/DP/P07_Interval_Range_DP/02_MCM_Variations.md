# 2. MCM Variations (Partition DP family)

## 1. Pattern
Try every possible split point k in [i,j). Combine left and right.

## 2. Variations / question bank

### A) MCM min cost
base.

### B) MCM max cost
use max.

### C) Expression add operators / evaluate expression to true
Boolean Parenthesization.

### D) Min/max value of expression
`(min,max)` states.

### E) Balloon burst
last balloon.

### F) Stick cutting
last cut.

### G) Polygon triangulation

### H) Merge stones

### I) Remove boxes
`dp(l,r,k)`.

### J) Count ways to build BST (Catalan related)

## 3. Code template (min partition)
```python
from functools import lru_cache
@lru_cache(None)
def solve(i,j):
    if i==j: return 0
    ans=10**18
    for k in range(i,j):
        ans=min(ans, solve(i,k)+solve(k+1,j)+cost(i,k,j))
    return ans
```

## 4. Edge cases
- single element
- empty interval
- modulo in counting
- overflow
- order of length loops in tabulation

## 5. Practice
- GFG MCM
- LC 312 Burst Balloons
- LC 1547
- LC 1039
- LC 1000
- GFG Boolean Parenthesization
