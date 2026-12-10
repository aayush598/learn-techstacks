# 12. Integer Break (Pattern: split number / unbounded partition)

## 1. Problem
Break `n` into at least two positive integers. Maximize product.

## 2. State
`dp[i] = maximum product obtainable from integer i` (i may be broken).

## 3. Transition
Try first cut `j` (1 <= j < i):
- keep `i-j` whole: `j * (i-j)`
- break `i-j` further: `j * dp[i-j]`

`dp[i] = max(dp[i], j*(i-j), j*dp[i-j])`

## 4. Code
```python
def integerBreak(n):
    dp=[0]*(n+1)
    dp[0]=0; dp[1]=1
    for i in range(2,n+1):
        for j in range(1,i):
            dp[i]=max(dp[i], j*(i-j), j*dp[i-j])
    return dp[n]
```

## 5. Edge cases
- n=2 -> 1
- n=3 -> 2
- n=4 -> 4
- n=1 not usual
- large n (DP O(n^2) fine for 58/1000)

## 6. Math insight (for understanding)
Prefer 3s: `3*3 > 2*2*2`. If remainder 1, use 2*2 instead of 3*1.

## 7. Similar questions

### A) Rod cutting (LC 1547 different, GFG rod cutting)
Cut rod into pieces to max profit.
```python
def cutRod(price,n):
    dp=[0]*(n+1)
    for i in range(1,n+1):
        for cut in range(1,i+1):
            dp[i]=max(dp[i], price[cut-1] + dp[i-cut])
    return dp[n]
```
This is unbounded knapsack.

### B) Perfect squares
Break number into squares count.

### C) Coin change
Break amount into coin values.

### D) Partition into k parts with max product
Use DP with dimension k.

### E) Minimum cost to cut rope/stick
different (interval DP).

### F) Split array into consecutive subsequences
not same.

### G) Max product after k cuts
add dimension.

### H) Integer partition count
count ways to write n as sum.

### I) Combination sum
count/choose numbers summing to target.

## 8. Pattern
"Break into parts for max/min/count" => try first/last split.
- linear break: 1D DP
- interval split: interval DP

## 9. Practice
- LC 343 Integer Break
- GFG Rod Cutting
- LC 279 Perfect Squares
- LC 322 Coin Change
