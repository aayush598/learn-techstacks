# 8. Divide and Conquer DP Optimization

## When
`dp[k][i] = min_{j<i}(dp[k-1][j] + C(j,i))` and optimal split point is monotone:
`opt(k,i) <= opt(k,i+1)`.

## Complexity
Reduces O(k*n^2) to O(k*n log n).

## Use cases
- partition array into k segments.
- minimum cost to split.

## Edge cases
- cost function must satisfy monotonicity/quadrangle conditions.
- boundary intervals.
