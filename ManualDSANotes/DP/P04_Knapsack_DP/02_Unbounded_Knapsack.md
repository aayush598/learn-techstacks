# 2. Unbounded Knapsack (Pattern: reuse item unlimited times)

## 1. Problem
Items with weight/value, infinite copies. Max value for capacity W.

## 2. Transition
`dp[w] = max(dp[w], dp[w-wt[i]] + val[i])`.

## 3. Loop order (critical)
Unbounded 1D: iterate weight **left to right** so same item can be reused.

```python
def unbounded(W, wt, val):
    dp=[0]*(W+1)
    for i in range(len(wt)):
        for w in range(wt[i], W+1):
            dp[w]=max(dp[w], dp[w-wt[i]]+val[i])
    return dp[W]
```

Or outer by capacity, inner by items (also gives permutations-like reuse): equivalent for max value.

## 4. 0/1 vs Unbounded
|  | 0/1 | Unbounded |
|---|---|---|
| 1D weight loop | descending | ascending |
| item use | once | many |

## 5. Edge cases
- weight 0 with positive value => infinite answer (special case)
- weight 0 value 0 useless
- W=0
- exact fill: `dp[0]=0, others=-inf`

## 6. Similar questions

### A) Rod Cutting (GFG)
lengths 1..n with prices.
```python
def cutRod(price,n):
    dp=[0]*(n+1)
    for length in range(1,n+1):
        for total in range(length,n+1):
            dp[total]=max(dp[total], price[length-1]+dp[total-length])
    return dp[n]
```

### B) Coin Change I (LC 322) min coins
```python
dp=[10**9]*(amount+1); dp[0]=0
for c in coins:
    for a in range(c,amount+1):
        dp[a]=min(dp[a],dp[a-c]+1)
```

### C) Coin Change II (LC 518) count combinations
outer coin, inner amount ascending.

### D) Perfect Squares (LC 279)
coins are 1,4,9,...

### E) Integer Break (LC 343)

### F) Combination Sum IV (LC 377)
permutation count: amount outer, nums inner.

### G) Minimum Cost For Tickets (LC 983)
choose pass.

### H) Form largest number with digits/cost
maximize length/value.

### I) Ribbon cut / maximize pieces
`dp[len]=max pieces`.

### J) Knuth-like? no.

## 7. Quick check
"Unlimited supply" => unbounded.

## 8. Practice
- GFG Unbounded Knapsack
- GFG Rod Cutting
- LC 322, 518, 279, 377
