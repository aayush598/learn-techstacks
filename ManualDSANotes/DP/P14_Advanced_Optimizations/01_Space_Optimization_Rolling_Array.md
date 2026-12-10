# 1. Space Optimization / Rolling Array

## When
`dp[i]` depends only on `dp[i-1]` (or few previous rows/states).

## Examples
- Fibonacci: keep two vars.
- 0/1 knapsack: 1D array.
- Grid paths: previous row only.
- LCS: two rows.

## Method
- identify dependency window.
- replace full table with rolling buffer.

## Edge cases
- need old row values while updating => iterate in correct direction.
- reconstruction becomes harder (Hirschberg for LCS).
- when full table needed for backtracking, don't over-optimize.

## Similar questions
- Min path sum space optimized.
- Unique paths O(n).
- Edit distance 2 rows.
