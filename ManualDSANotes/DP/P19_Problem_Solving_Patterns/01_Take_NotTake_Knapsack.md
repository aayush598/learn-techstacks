# Pattern: Take / Not Take (Knapsack Family)

## Recognition signals
- "pick subset"
- "include/exclude"
- "capacity/target sum"
- "max profit / min cost / count ways / is possible"
- each item used once/limited/unlimited

## State
`dp[i][cap]` or `dp[cap]`

## Questions that use this
- 0/1 Knapsack
- Subset Sum
- Equal Partition
- Count subsets with sum K
- Minimum subset difference
- Target Sum
- Last Stone Weight II
- Ones and Zeroes
- Coin Change (unbounded)
- Rod Cutting
- Unbounded Knapsack
- Perfect Squares

## Edge cases checklist
- cap 0
- empty items
- exact vs <=
- zeros
- negative numbers
- large cap
- reconstruction

## Template
```python
for item in items:
  for cap in range(W,item.wt-1,-1): # 0/1
    dp[cap]=best(dp[cap], dp[cap-item.wt]+item.val)
```
