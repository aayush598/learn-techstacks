# 9. Knuth Optimization

## When
Interval DP `dp[i][j] = min_{i<k<j}(dp[i][k]+dp[k][j]+C(i,j))` and
`opt[i][j-1] <= opt[i][j] <= opt[i+1][j]`.

## Effect
O(n^3) -> O(n^2).

## Examples
- optimal BST
- stone merge (certain forms)

## Edge cases
- verify quadrangle inequality/monotonicity assumptions.
