# 38. Cherry Pickup

**Difficulty:** Hard | **Pattern:** DP with two walkers on a grid | **One-line idea:** Going there and back equals two people walking from top-left to bottom-right at the same time.

## 1. Problem (simple words)

You get an `n x n` grid. Each cell is:
- `0` empty,
- `1` has one cherry,
- `-1` is a thorn (cannot enter).

Start at `(0,0)`, walk to `(n-1,n-1)` moving only right or down. Then walk back to
`(0,0)` moving only left or up. Pick cherries on the way; a picked cell becomes empty.
Find the maximum cherries you can collect. If the path is impossible, return 0.

Input: `n x n` grid. Output: max cherries. Constraints: `n <= 50`.

## 2. Sample Input / Output

Example 1
```
Input: grid = [[0,1,-1],[1,0,-1],[1,1,1]]
Output: 5
Explanation: One best route collects all 5 cherries.
```

Example 2
```
Input: grid = [[1,1,-1],[1,-1,1],[-1,1,1]]
Output: 0
Explanation: Thorns block every route from start to end.
```

Example 3
```
Input: grid = [[1]]
Output: 1
Explanation: Start cell has one cherry.
```

## 3. Brute Force Idea

Try all forward paths and, for each, all backward paths, then take the maximum.
The number of paths is exponential, about `O(4^n)`. Too slow even for `n = 20`.

## 4. Optimal Approach (step by step)

Key trick: a forward trip plus a backward trip is the same as **two people** walking
from `(0,0)` to `(n-1,n-1)` at the same time. A cherry is counted once, even if both
people stand on it.

Both people take the same number of steps, so `r1 + c1 = r2 + c2`. That means we do
not need all four coordinates.

State: `dp(r1, c1, r2)` where `c2 = r1 + c1 - r2`.
It returns the best cherries from these two positions to the end.

| State part | Meaning |
|------------|---------|
| `r1, c1` | position of person 1 |
| `r2` | row of person 2 (column computed) |
| value | best future cherries |

Transitions: each person moves right or down, so four combinations. If both are on the
same cell, add its cherry only once. If either is on a thorn, this state is invalid.

Dry run on sample 1: two walkers start together, split to cover different cherries,
and meet at the end. Because shared cells are counted once, the result is 5.

Pseudo-code:
```
dp(r1,c1,r2):
    c2 = r1 + c1 - r2
    if out of grid or thorn: return -inf
    if both at end: return grid[end]
    gain = grid[r1][c1]
    if positions differ: gain += grid[r2][c2]
    return gain + max(4 next moves)
```

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

int cherryPickup(const vector<vector<int>>& grid) {
    int n = (int)grid.size();
    const int NEG = -1000000000;
    vector<vector<vector<int>>> memo(n, vector<vector<int>>(n, vector<int>(n, INT_MIN)));

    function<int(int,int,int)> dp = [&](int r1, int c1, int r2) -> int {
        int c2 = r1 + c1 - r2;
        if (r1 >= n || c1 >= n || r2 >= n || c2 < 0 || c2 >= n) return NEG;
        if (grid[r1][c1] == -1 || grid[r2][c2] == -1) return NEG;
        if (r1 == n - 1 && c1 == n - 1) return grid[r1][c1];
        if (memo[r1][c1][r2] != INT_MIN) return memo[r1][c1][r2];

        int gain = grid[r1][c1];
        if (!(r1 == r2 && c1 == c2)) gain += grid[r2][c2];

        int best = max({
            dp(r1 + 1, c1, r2 + 1),
            dp(r1 + 1, c1, r2),
            dp(r1, c1 + 1, r2 + 1),
            dp(r1, c1 + 1, r2)
        });

        return memo[r1][c1][r2] = gain + best;
    };

    return max(0, dp(0, 0, 0));
}

int main() {
    cout << cherryPickup({{0,1,-1},{1,0,-1},{1,1,1}}) << "\n";
    cout << cherryPickup({{1,1,-1},{1,-1,1},{-1,1,1}}) << "\n";
    cout << cherryPickup({{1}}) << "\n";
    return 0;
}
```

Output:
```
5
0
1
```

## 6. Complexity

| Time | Space | Reason |
|------|-------|--------|
| O(n^3) | O(n^3) | States `(r1, c1, r2)`; each state checks 4 moves. |

## 7. Edge Cases & Common Mistakes

- Start or end cell is a thorn: return 0.
- `n = 1`: answer is the single cell value (`0` or `1`).
- Both walkers on the same cell: count the cherry only once.
- Check `c2 = r1 + c1 - r2` is inside the grid; it can go out of range.
- Use a large negative sentinel for invalid states, not 0.
- `max(0, ...)` converts an impossible path into 0.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Cherry Pickup II** - two robots start at top-left and top-right - 3D DP over rows and both columns.
- **Minimum Path Sum** - one walker, add cell costs - simple 2D DP.
- **Unique Paths II** - count paths with obstacles - 2D counting DP.
- **Maximum Path Sum in a Grid** - one walker, maximize sum - 2D DP.
- **Collect Cherries with k trips** - harder - min-cost max-flow or repeated two-walker DP.
- **Dungeon Game** - work backwards for minimum health - suffix DP.
- **Reverse problem: minimize cherries collected** - same DP with `min` instead of `max`.
- **Triangle** - one walker on a triangle - bottom-up 1D DP.
- **Different start and end cells** - adjust base and transitions; idea is same.
- **Two walkers with different cell values** - add each cell's own value when they differ.

## 9. Quick Revision Notes

- Back-and-forth = two simultaneous forward walkers.
- Same step count means `c2 = r1 + c1 - r2`; only 3 coordinates.
- Count a shared cell once.
- Thorns make the state invalid (`-inf`).
- Answer is `max(0, dp(0,0,0))`.

## 10. Interview Tips

- Explain the two-walker transformation first; it is the main insight.
- Show why the step count lets you drop one column variable.
- Mention that revisiting is allowed but cherries are collected once.
- Time budget: 5 minutes for the trick, 10 minutes for memoized code, 3 minutes for edges.
