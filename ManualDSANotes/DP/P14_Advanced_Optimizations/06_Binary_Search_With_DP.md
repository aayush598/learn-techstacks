# 6. Binary Search + DP

## Two forms
1. **Binary search on answer, DP to check feasibility.**
   - "minimum maximum", "maximum minimum".
2. **Binary search inside DP transition.**
   - LIS O(n log n), weighted job scheduling p(i).

## Feasibility pattern
```python
def can(x):
    # dp/check if possible with limit x
    return True/False
# binary search x
```

## Edge cases
- monotonicity required.
- integer vs float answer.
- inclusive/exclusive bounds.

## Similar questions
- Split array largest sum.
- Koko eating bananas (check function).
- Russian doll envelopes.
- Aggressive cows (search+greedy).
