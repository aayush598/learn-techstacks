# 1. Knapsack + Bitmask / Tree / Group

## A) Knapsack + Bitmask
Use when items small and subset feasibility matters.
- LC 698 Partition to K Equal Sum Subsets
- LC 473 Matchsticks to Square
- LC 805 Split Array With Same Average

State: `dp[mask]` sum/capacity achievable.

## B) Knapsack + Tree
Tree backpack: pick nodes with dependency.
- LC 2581 Count Number of Possible Root Nodes (tree reroot)
- course selection with prerequisites
- GFG node selection with parent-child constraint

State: `dp[node][k]` best with k picks in subtree.

## C) Knapsack + Group
choose one per group.
- group knapsack
- LC 1155 dice rolls (group per dice)
- LC 1981 minimize difference in target

## Edge cases
- must pick root
- group empty
- subset sum 0
- capacity negative

## Similar questions
- LC 698, 473, 416, 494
- tree DP + knapsack merge
- dependent knapsack
