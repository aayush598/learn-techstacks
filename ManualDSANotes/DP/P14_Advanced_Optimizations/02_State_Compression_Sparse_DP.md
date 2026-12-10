# 2. State Compression / Sparse DP

## State compression
Remove useless dimensions.
Example: knapsack with `dp[i][w]` -> `dp[w]`.

## Sparse DP
Only store reachable states in dict/set.

```python
# reachable sums
dp={0}
for x in nums:
    dp |= {s+x for s in dp}
```

## Edge cases
- state count explodes; sparse helps when many states impossible.
- dict has overhead in Python.
- need canonical key (tuple).

## Similar questions
- Subset sum with huge range but few reachable sums.
- Jump game reachable positions.
- DP on large coordinates.
