# 12. Advanced Subsequence Variations

## Question bank

### A) Longest Arithmetic Subsequence (LC 1027)
`dp[i][diff] = dp[j][diff] + 1`.

### B) Longest Arithmetic Subsequence of Given Difference (LC 1218)
`dp[x] = dp[x-diff] + 1`.

### C) Arithmetic Slices II Subsequence (LC 446)
count, include weakly increasing diffs.

### D) Wiggle Subsequence (LC 376)
state up/down.

### E) Longest Alternating Subsequence (GFG)

### F) Make Array Strictly Increasing (LC 1187)
hard DP + binary search.

### G) Number of LIS (LC 673)

### H) Count increasing subsequences
bitmask or DP.

### I) Longest Ideal Subsequence (LC 2370)
`dp[v] = 1 + max(dp[v-k]...dp[v+k])`.

### J) K increasing/decreasing subsequence constraints

### K) LIS with at most K exceptions

### L) Longest Fibonacci-like subsequence (LC 873)
`dp[j][i] = dp[k][j]+1`.

### M) Minimum operations to make subsequence

## Edge cases
- diff 0
- negative numbers
- large diff range (use hashmap)
- duplicates
- integer overflow

## Pattern cheat sheet
- LIS: end at i
- arithmetic: state by diff
- Fibonacci-like: state by last pair
- wiggle: up/down state
- with k changes: add dimension k
