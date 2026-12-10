# Part 7 — Interval and Range DP

## Core state
`dp[i][j]` = answer for interval i..j.

## Transition
Try split point k: `dp[i][j] = best(dp[i][k] + dp[k+1][j] + cost(i,j,k))`
Or shrink ends.

## Edge cases
- empty interval
- length 1
- circular array
- order of evaluation (by interval length)

## Files
1. `01_Matrix_Chain_Multiplication.md`
2. `02_MCM_Variations.md`
3. `03_Burst_Balloons.md`
4. `04_Min_Cost_Cut_Stick.md`
5. `05_Palindrome_Partitioning_Interval.md`
6. `06_Boolean_Parenthesization.md`
7. `07_Optimal_BST_And_Triangulation.md`
8. `08_Stone_Games_Interval.md`
9. `09_Merge_Stones_Partition.md`
10. `10_Advanced_Interval_DP.md`
