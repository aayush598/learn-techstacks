# 20. DP with Previous Choice (Pattern: extra state for last action)

## 1. When needed
Transition depends on previous decision, not just index.
State: `dp[i][state]`.

## 2. Examples

### A) Paint House (LC 256)
`dp[i][c] = min cost to paint house i with color c`.
`dp[i][0]=cost[i][0]+min(dp[i-1][1],dp[i-1][2])`

### B) Paint House II (LC 265)
k colors, optimize with min1/min2.

### C) Stock buy/sell
state: holding/not holding/cooldown.

### D) Best Time to Buy and Sell with Cooldown (LC 309)

### E) Alternating subsequence
state: last was up/down.

### F) No three consecutive same
state count of trailing same.

### G) Maximum alternating subarray sum

## 3. Edge cases
- initial previous state "none"
- too many states => compress
- invalid transitions set to inf

## 4. Template
```python
# dp[i][prev]
for i in range(n):
    for prev in states:
        for choice in allowed(prev):
            dp[i][choice]=best(dp[i][choice], dp[i-1][prev]+val(i,choice))
```

## 5. Practice
- LC 256/265 Paint House
- LC 309 Stock Cooldown
- LC 714 Stock Fee
- LC 376 Wiggle Subsequence
- GFG Painting the Fence
