# Part 2 — Basic 1D Dynamic Programming

## Goal
Master linear-state DP where answer for index/state `i` depends on a few previous states (`i-1`, `i-2`, ..., `i-k`).

## How to solve any 1D DP fast
1. **Define state**: `dp[i]` = best/count/possible answer using first `i` items or ending at `i`.
2. **Ask 2 questions**: "What choices at `i`?" and "Which previous states are needed?"
3. **Write recurrence** before code.
4. **Set base cases** (smallest valid states).
5. **Decide order**: usually left -> right.
6. **Optimize space** if only last few states are used.

## Common 1D state meanings
- `dp[i]` = answer for prefix `arr[0..i]`
- `dp[i]` = answer ending exactly at `i` (needed for subarray/selection constraints)
- `dp[i]` = minimum cost/steps to reach `i`
- `dp[i]` = number of ways to form/reach `i`
- `dp[i][j]` (small 2D in 1D chapter) = answer at `i` with extra status `j` (prev choice/hold/cooldown)

## Universal edge cases
- Empty array / `n == 0`
- Single element / `n == 1`
- All negative / all zero / all equal values
- `k == 0`, `k == 1`, `k > n`
- Large `n` (Python recursion depth; prefer tabulation)
- Negative numbers (breaks some greedy/max-product assumptions)
- Circular arrays (first and last adjacent)
- Answer may not fit 32-bit in other languages (use Python int / long in Java)

## Files
1. `01_Fibonacci_DP.md`
2. `02_Climbing_Stairs.md`
3. `03_Min_Cost_Climbing_Stairs.md`
4. `04_Frog_Jump.md`
5. `05_Frog_Jump_K_Distance.md`
6. `06_House_Robber.md`
7. `07_House_Robber_II.md`
8. `08_Max_Sum_Non_Adjacent.md`
9. `09_Maximum_Subarray_Kadane.md`
10. `10_Maximum_Product_Subarray.md`
11. `11_Decode_Ways.md`
12. `12_Integer_Break.md`
13. `13_Perfect_Squares.md`
14. `14_Min_Cost_To_Reach_End.md`
15. `15_Number_Of_Ways_To_Reach_Target.md`
16. `16_Jump_Game_Variations.md`
17. `17_Min_Jumps_With_Constraints.md`
18. `18_Weighted_Selection.md`
19. `19_Linear_Partition_DP.md`
20. `20_DP_With_Previous_Choice.md`
