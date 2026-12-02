# 39. Dungeon Game

**Difficulty:** Hard | **Pattern:** DP from the end (suffix DP) | **One-line idea:** Work backwards to find the minimum health needed at each cell.

## 1. Problem (simple words)

A knight is in a dungeon given as an `m x n` grid. Each cell has a number:
- negative: demons, this much health is lost,
- positive: magic, this much health is gained,
- zero: nothing.

The knight starts at `(0,0)` and must reach the princess at `(m-1,n-1)` moving only
right or down. Health must stay at least `1` at every moment. Find the minimum starting
health needed.

Input: `m x n` grid. Output: minimum initial health.
Constraints: `m, n <= 200`, cell values between `-1000` and `1000`.

## 2. Sample Input / Output

Example 1
```
Input: dungeon = [[-2,-3,3],[-5,-10,1],[10,30,-5]]
Output: 7
Explanation: With 7 health the knight survives the whole route.
```

Example 2
```
Input: dungeon = [[0]]
Output: 1
Explanation: No damage, but health must always be at least 1.
```

Example 3
```
Input: dungeon = [[100]]
Output: 1
Explanation: A big heal still needs only 1 starting health.
```

## 3. Brute Force Idea

Try every right/down path, simulate health, and keep the smallest safe starting health.
There are exponentially many paths, so this is too slow for large grids.

## 4. Optimal Approach (step by step)

Pattern: **reverse DP**. Instead of asking "how much health now", ask
"what is the minimum health needed at cell `(i,j)` to finish from here".

Let `dp[i][j]` = minimum health needed when entering cell `(i,j)`.

Moving forward, after this cell the knight has `health + dungeon[i][j]`. For the next
cell he needs `dp[next]`. So:
```
need = min(dp[i+1][j], dp[i][j+1]) - dungeon[i][j]
dp[i][j] = max(1, need)
```
The `max(1, ...)` is because health can never drop below 1.

Base: add a sentinel border with a very large value. Set the cells just after the
bottom-right (that is `dp[m][n-1]` and `dp[m-1][n]`) to `1`, so the end needs 1 health.

Table:

| State | Meaning |
|-------|---------|
| `dp[i][j]` | min health entering `(i,j)` to survive to the end |
| `dungeon[i][j]` | change in health at this cell |

Dry run on sample 1, bottom-right `-5`:
- End needs `max(1, 1 - (-5)) = 6`.
- Cell to its left `1` needs `max(1, 6 - 1) = 5`.
- Continue backward; the start cell needs `7`.

Pseudo-code:
```
dp[m][n-1] = dp[m-1][n] = 1
for i from m-1 down to 0:
  for j from n-1 down to 0:
    dp[i][j] = max(1, min(dp[i+1][j], dp[i][j+1]) - dungeon[i][j])
return dp[0][0]
```

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

int calculateMinimumHP(const vector<vector<int>>& dungeon) {
    int m = (int)dungeon.size(), n = (int)dungeon[0].size();
    const int INF = 1e9;

    vector<vector<int>> dp(m + 1, vector<int>(n + 1, INF));
    dp[m][n - 1] = 1;
    dp[m - 1][n] = 1;

    for (int i = m - 1; i >= 0; --i) {
        for (int j = n - 1; j >= 0; --j) {
            int need = min(dp[i + 1][j], dp[i][j + 1]) - dungeon[i][j];
            dp[i][j] = max(1, need);
        }
    }

    return dp[0][0];
}

int main() {
    cout << calculateMinimumHP({{-2,-3,3},{-5,-10,1},{10,30,-5}}) << "\n";
    cout << calculateMinimumHP({{0}}) << "\n";
    cout << calculateMinimumHP({{100}}) << "\n";
    return 0;
}
```

Output:
```
7
1
1
```

## 6. Complexity

| Time | Space | Reason |
|------|-------|--------|
| O(m * n) | O(m * n) | Each cell computed once; can be reduced to O(n) space with one row. |

## 7. Edge Cases & Common Mistakes

- Single cell: answer is `max(1, 1 - value)`.
- Big positive cell: still need at least 1 health.
- Never let `dp` go below 1; use `max(1, need)`.
- Do not do a forward DP; future damage is unknown at that point.
- Use `INF` sentinel so the min picks the real neighbor.
- Both dimensions can be 1; loops must handle that.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Minimum Path Sum** - minimize total cost, no health floor - forward 2D DP.
- **Cherry Pickup** - maximize collection with two walkers - forward DP.
- **Dungeon Game on a rectangle** - same code, `m` and `n` may differ.
- **Reverse problem: maximum health collected** - forward DP where heals add and damage subtracts.
- **Grid with obstacles** - treat blocked cells as impossible with `INF`.
- **Minimum initial energy for a robot** - same suffix DP with an energy floor.
- **Maximum minimum path** - binary search the answer and check with BFS/DFS.
- **Triangle minimum path** - 1D bottom-up DP.
- **Dungeon with 4-direction moves** - no simple grid DP; use Dijkstra on states.
- **Print a valid path** - store the chosen neighbor during the reverse DP.

## 9. Quick Revision Notes

- Work from the end, not the start.
- `dp[i][j] = max(1, min(down, right) - grid[i][j])`.
- End sentinel is 1.
- Health floor 1 is mandatory.
- Answer is `dp[0][0]`.

## 10. Interview Tips

- Explain why forward DP fails: you do not know future damage.
- Say the reverse meaning of `dp[i][j]` in one clear sentence.
- Point out the `max(1, ...)` guard; it is a common bug.
- Time budget: 4 minutes for reverse idea, 9 minutes for code, 3 minutes for edges.
