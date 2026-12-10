# 4. Monotonic Queue / Deque Optimization

## When
`dp[i] = min/max(dp[j] + cost)` for j in sliding window `[i-k, i-1]`.

## Method
Maintain deque of candidate indices with monotone dp values.

```python
from collections import deque
dq=deque()
for i in range(n):
    while dq and dq[0] < i-k: dq.popleft()
    dp[i] = arr[i] + (dp[dq[0]] if dq else 0)
    while dq and dp[dq[-1]] >= dp[i]: dq.pop()  # for min
    dq.append(i)
```

## Edge cases
- window empty.
- equal values: keep leftmost/rightmost based on need.
- 0-index boundaries.

## Similar questions
- Jump Game VI.
- Max/min sliding window.
- Constrained subsequence sum.
- Bounded knapsack optimization.
