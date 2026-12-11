# Part 2 — Basic 1D Dynamic Programming

## Goal
Master linear-state DP where answer for index/state `i` depends on previous states (`i-1`, `i-2`, ..., `i-k`, or any valid previous index).

Scope boundary: Basic 1D DP only. No Grid DP, Knapsack, String DP, LIS, Interval DP, Stock DP, Tree DP modules here (except small 1D crossover mentions).

## What is 1D DP?
Primary state uses one index/position: `dp[i] = answer for position i`.
A state may depend on many previous positions:
`dp[i] = min_{0 <= j < i} (dp[j] + cost(j,i))` (still 1D).

## How to solve any 1D DP fast
1. **Objective**: max/min/count/reachable?
2. **State**: what does `dp[i]` mean?
3. **Choices**: take/skip/jump/pick operation.
4. **Dependencies**: which previous states/decisions matter?
5. **Recurrence** before code.
6. **Base cases** and impossible states.
7. **Order**: left->right / by length / by value.
8. **Complexity** and space optimization.
9. **Edge cases**: negatives, zeros, small n, unreachable, circular, exact-k.

## Common 1D state meanings
- `dp[i]` = answer for prefix `arr[0..i]`
- `dp[i]` = answer ending exactly at `i`
- `dp[i]` = min cost/steps to reach `i`
- `dp[i]` = number of ways to form/reach `i`
- `dp[i][k]` = answer at `i` with k operations/selections
- `dp[i][state]` = answer at `i` with previous decision/history

## Pattern map (complete)
| # | Pattern | File |
|---|---|---|
| 1 | Fibonacci-style DP | `01_Fibonacci_DP.md` |
| 2 | Climbing Stairs | `02_Climbing_Stairs.md` |
| 3 | Min cost / min energy | `03_Min_Cost_Climbing_Stairs.md`, `04_Frog_Jump.md`, `05_Frog_Jump_K_Distance.md`, `14_Min_Cost_To_Reach_End.md` |
| 4 | Take / Not Take | `21_Take_Not_Take_DP.md`, `06_House_Robber.md`, `08_Max_Sum_Non_Adjacent.md`, `18_Weighted_Selection.md` |
| 5 | House Robber / non-adjacent + circular | `06_House_Robber.md`, `07_House_Robber_II.md`, `26_Circular_1D_DP.md` |
| 6 | Max subarray / ending-at-index | `09_Maximum_Subarray_Kadane.md` |
| 7 | Max product subarray | `10_Maximum_Product_Subarray.md` |
| 8 | Jump game / jump constraints | `16_Jump_Game_Variations.md`, `17_Min_Jumps_With_Constraints.md` |
| 9 | Min operations / number reduction | `13_Perfect_Squares.md`, `17_Min_Jumps_With_Constraints.md` |
| 10 | Integer break / decomposition | `12_Integer_Break.md` |
| 11 | Previous decision / previous choice | `20_DP_With_Previous_Choice.md` |
| 12 | Restricted transitions | `22_Restricted_Transitions_DP.md` |
| 13 | Penalties, bonuses, rewards | `23_Penalties_Bonuses_Rewards_DP.md` |
| 14 | Mandatory / forbidden choices | `24_Mandatory_Forbidden_Choices_DP.md` |
| 15 | Exactly/At most/At least K | `25_Exactly_AtMost_AtLeast_K_Operations_DP.md` |
| 16 | Circular 1D DP | `26_Circular_1D_DP.md` |
| 17 | Multiple starts/ends | `27_Multiple_Start_End_Bounded_History_Alternating_PositionRules.md` |
| 18 | Bounded history / limited memory | `27_Multiple_Start_End_Bounded_History_Alternating_PositionRules.md` |
| 19 | Alternating choices/signs | `27_Multiple_Start_End_Bounded_History_Alternating_PositionRules.md` |
| 20 | Position-dependent rules | `27_Multiple_Start_End_Bounded_History_Alternating_PositionRules.md` |
| 21 | Multi-objective/tie-breaking | `28_MultiObjective_Reconstruction_Space_LargeN.md` |
| 22 | Reconstruction | `28_MultiObjective_Reconstruction_Space_LargeN.md` |
| 23 | Space-optimized 1D DP | `28_MultiObjective_Reconstruction_Space_LargeN.md` |
| 24 | Large N / recurrence optimization | `28_MultiObjective_Reconstruction_Space_LargeN.md` |
| 25 | Combined cross-pattern challenges | `29_Combined_1D_DP_Challenges.md` |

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
21. `21_Take_Not_Take_DP.md`
22. `22_Restricted_Transitions_DP.md`
23. `23_Penalties_Bonuses_Rewards_DP.md`
24. `24_Mandatory_Forbidden_Choices_DP.md`
25. `25_Exactly_AtMost_AtLeast_K_Operations_DP.md`
26. `26_Circular_1D_DP.md`
27. `27_Multiple_Start_End_Bounded_History_Alternating_PositionRules.md`
28. `28_MultiObjective_Reconstruction_Space_LargeN.md`
29. `29_Combined_1D_DP_Challenges.md`

## Quick recognition table
| If question says... | First pattern |
|---|---|
| ways to reach N | Fibonacci / Climbing Stairs |
| min cost to reach end | Min Cost DP |
| jump positions | Jump DP |
| maximize selected sum | Take/Not Take |
| cannot select adjacent | House Robber |
| contiguous max sum | Max Subarray |
| contiguous max product | Max Product |
| reduce N using operations | Min Operations |
| divide N into parts | Integer Break |
| previous action affects current | Previous Decision DP |
| some transitions prohibited | Restricted Transition DP |
| penalty/bonus/reward per move | Penalty/Reward DP |
| exactly/at most K | K-Operation DP |
| first and last adjacent | Circular DP |
| start anywhere / end anywhere | Multiple Start/End DP |
| last few choices matter | Bounded History DP |
| must alternate | Alternating DP |
| return actual choices | Reconstruction |
| N extremely large | Recurrence/Matrix DP |

## Common mistakes
- wrong state meaning / off-by-one index
- bad base cases / unreachable states marked as 0
- empty selection allowed when must pick one
- circular treated as linear
- max-product tracking only max (need min too)
- exactly-k confused with at-most-k
- wrong update order
- no tie-breaking/reconstruction plan

## Universal edge cases
- empty array / `n==0`, single element
- all negative / all zero / all equal
- `k==0`, `k==1`, `k>n`
- forbidden/mandatory conflicts => impossible
- circular n==1/n==2
- large n (Python recursion limit)
- big answers/modulo/overflow in other languages

## Practice target (this module)
- 180–220 questions total: 35 beginner, 50 easy-medium, 55 medium, 45 hard, 25 very hard.
- Per pattern: 3 basic + 5 medium + 3 hard + 2 unseen variations (solve by deriving recurrence).

## Completion checklist
- [ ] Can identify pattern from unseen problem
- [ ] Can define state + recurrence independently
- [ ] Can handle base/negative/impossible/circular/exact-k cases
- [ ] Can reconstruct answer path
- [ ] Can optimize space/time
- [ ] Can solve combined 1D DP variations
