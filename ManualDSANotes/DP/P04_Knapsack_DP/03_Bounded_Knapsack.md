# 3. Bounded Knapsack (Pattern: limited count per item)

## 1. Problem
Item i has weight wt[i], value val[i], count c[i]. Max value in capacity W.

## 2. Methods

### A) Naive split
Repeat item c[i] times => 0/1 knapsack. Slow if counts large.

### B) Binary splitting
Split count c into chunks: 1,2,4,...,rem. Each chunk treated as 0/1 item.
Example 13 => 1,2,4,6.

```python
def bounded(W, wt, val, cnt):
    dp=[0]*(W+1)
    for i in range(len(wt)):
        k=1
        while cnt[i] > 0:
            take=min(k,cnt[i])
            w=wt[i]*take; v=val[i]*take
            for cap in range(W,w-1,-1):
                dp[cap]=max(dp[cap], dp[cap-w]+v)
            cnt[i]-=take
            k*=2
    return dp[W]
```

### C) O(W*n) monotonic queue per weight mod group
For same remainder `r = w % wt[i]`, transition is window max.

## 3. Edge cases
- cnt 0
- count very large (larger than W/wt) can cap to W/wt
- wt 0
- overflow

## 4. Similar questions
- bounded coin change
- multi-knapsack
- LC 1449 Form Largest Integer With Digits That Add up to Target (unbounded by cost)
- cut into limited pieces
- resource allocation with limited units
