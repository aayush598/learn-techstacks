# Part 4 — Knapsack DP

## Core question
Given items with cost/weight/value and limits, choose subset optimally.

## Main types
- 0/1: each item once
- Unbounded: unlimited
- Bounded: limited count
- Multi-dimensional: weight+volume
- Group/multiple-choice: choose one per group
- Counting: number of ways

## State templates
- `dp[i][w]` = best using first i items with capacity w
- `dp[w]` = 1D optimized
- `dp[w][k]` = capacity and count

## Edge cases
- capacity 0
- zero-weight items (can cause infinite loops in unbounded)
- negative values (if allowed)
- exact vs at most
- reconstruction

## Files
1. `01_01_Knapsack.md`
2. `02_Unbounded_Knapsack.md`
3. `03_Bounded_Knapsack.md`
4. `04_Subset_Sum_Count_Partition.md`
5. `05_Coin_Change_Family.md`
6. `06_Rod_Cutting.md`
7. `07_Target_Sum_And_Difference.md`
8. `08_Multi_Constraint_Knapsack.md`
9. `09_Group_Dependency_Choice_Knapsack.md`
10. `10_Advanced_Knapsack_Variations.md`
