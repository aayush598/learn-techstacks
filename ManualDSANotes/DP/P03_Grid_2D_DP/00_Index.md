# Part 3 — Grid and 2D Dynamic Programming

## Core idea
State usually depends on position in grid: `dp[r][c]`.

## Common state forms
- `dp[r][c]` = best/count/path answer to reach cell `(r,c)`
- `dp[r][c]` = answer starting from `(r,c)` to end
- `dp[r][c][k]` = with extra constraint (moves, obstacles removed, direction)
- `dp[i][j1][j2]` = two agents at same row/time

## Edge cases
- 1x1 grid
- 1 row / 1 column
- Obstacles block start/end
- Negative values
- Out of bounds transitions
- Need path reconstruction
- Large grid => memory optimize to rows

## Files
1. `01_Unique_Paths.md`
2. `02_Unique_Paths_With_Obstacles.md`
3. `03_Minimum_Path_Sum.md`
4. `04_Maximum_Path_Sum.md`
5. `05_Triangle_Min_Path_Sum.md`
6. `06_Falling_Path_Sum.md`
7. `07_Cherry_Pickup.md`
8. `08_Cherry_Pickup_II.md`
9. `09_Grid_With_Extra_Constraints.md`
10. `10_Grid_DP_With_Bitmask_State_Compression.md`
