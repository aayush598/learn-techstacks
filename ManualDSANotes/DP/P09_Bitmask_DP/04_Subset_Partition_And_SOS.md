# 4. Subset DP / Submask Enumeration / SOS DP

## 1. Submask enumeration
```python
sub = mask
while sub > 0:
    # process sub
    sub = (sub-1) & mask
# process 0 separately if needed
```
Total over all masks: O(3^(n/2)).

## 2. SOS DP (Sum Over Subsets)
```python
# F[mask] = sum A[sub] over sub subset of mask
for i in range(n):
    for mask in range(1<<n):
        if mask & (1<<i):
            F[mask] += F[mask ^ (1<<i)]
```

## 3. Question bank

### A) LC 698 Partition to K Equal Sum Subsets
### B) LC 473 Matchsticks to Square
### C) LC 1655 Distribute Repeating Integers
`dp[mask]` can satisfy some customers.
### D) LC 1723 Minimum Time to Finish All Jobs
### E) SOS DP problems (CF)
count pairs with (a&b)=0 etc.
### F) LC 1494 Parallel Courses II
subset of courses in semester.
### G) Minimum incompatibility (LC 1681)
precompute valid subsets.
### H) Sum of subset differences
### I) OR/AND subset counting

## 4. Edge cases
- empty subset
- double counting
- mod
- n up to 20 for 3^n/2, up to 23 for SOS
