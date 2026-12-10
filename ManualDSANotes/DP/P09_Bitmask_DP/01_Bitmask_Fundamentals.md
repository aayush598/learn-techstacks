# 1. Bitmask DP Fundamentals

## 1. When to use
- `n <= 20` (sometimes 25 with optimizations)
- need to track which items/people/cities are used
- subset/permutation/assignment problems

## 2. Bit operations
```python
mask = 0
mask |= 1<<i        # set
mask & (1<<i)       # check
mask ^= 1<<i        # toggle
mask &= ~(1<<i)     # unset
bin(mask).count('1')
mask.bit_count()    # Python 3.8+
```

## 3. Common states
- `dp[mask]` = best answer for subset mask
- `dp[mask][i]` = best answer for subset mask ending/current at i
- `dp[mask][pos]` = assignment of first k items to mask

## 4. Template
```python
N=1<<n
dp=[10**18]*N
dp[0]=0
for mask in range(N):
    for i in range(n):
        if not (mask>>i)&1:
            nmask = mask | (1<<i)
            dp[nmask] = min(dp[nmask], dp[mask] + cost(mask,i))
```

## 5. Edge cases
- n=0 => answer 0
- 0-based vs 1-based bits
- integer overflow in other languages
- TLE: O(n * 2^n) ok for n<=20, O(n^2*2^n) borderline
- invalid mask transitions

## 6. Question bank

### A) Assignment problem
Assign n jobs to n workers minimum cost.
`dp[mask] = min cost when mask jobs assigned to first popcount(mask) workers`.

### B) Minimum XOR sum of two arrays (LC 1879)
`dp[mask] = min xor sum assigning nums2 items in mask to nums1 prefix`.

### C) Beautiful Arrangement (LC 526)
count permutations where i % p == 0 or p % i == 0.

### D) Partition to K Equal Sum Subsets (LC 698)
bitmask + memo, or mask of used.

### E) Smallest Sufficient Team (LC 1125)
cover skills; mask of skills covered.

### F) Fair Distribution of Cookies (LC 2305)
assign bags to k children.

### G) Find minimum time to finish all jobs (LC 1723)
assign jobs to workers, minimize max load.

### H) Shortest Path Visiting All Nodes (LC 847)
BFS with `state=(node,mask)`.

### I) TSP / Hamiltonian path
`dp[mask][i]`.

### J) Minimum cost to connect two groups (LC 1595)

### K) Maximize score after n operations (LC 1799)

### L) Distribute repeating integers (LC 1655)

### M) Stickers to spell word (LC 691)
mask over target chars.

### N) Special permutations (LC 2741)

## 7. How to recognize
"assign", "visit all", "small n <= 20", "pair/match", "subset with constraints".
