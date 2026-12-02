# 38. Cherry Pickup

**Difficulty:** Hard | **Pattern:** DP with two walkers on a grid | **One-line idea:** Going there and back is like two people walking from top-left to bottom-right at the same time.

## 1. Problem (simple words)

You have an `n x n` grid. Each cell is:
- `0` empty,
- `1` has one cherry,
- `-1` is a thorn (blocked, cannot enter).

You start at top-left, go to bottom-right by moving only right or down. Then you return to top-left by moving only left or up. When you pick a cherry, that cell becomes empty. Find the maximum cherries you can collect. If no path exists, return 0.

**Real-life example:** Imagine two collectors walking through a garden from the same start to the same end. They can collect fruit, but if both step on the same fruit spot, it can be counted only once.

**What we need to return:** Maximum cherries collected.

**Input/constraints in plain words:**
- Grid is `n x n`.
- `-1` means blocked.
- Moves forward: right/down. Backward trip is same as another right/down trip.
- `n <= 50`, so `O(n^3)` DP is acceptable.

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

Try all paths going forward and all paths coming back. Count cherries, making sure not to count same cell twice. There are too many paths, so this is far too slow.

## 4. Optimal Approach (step by step)

### The simple idea

A forward trip and a backward trip can be seen as two people walking from start to end at the same time. Both take the same number of steps. Because of that, we can describe the state with `(r1, c1, r2)` and compute `c2 = r1 + c1 - r2`.

### Real-life analogy

Instead of one person going there and returning, imagine two friends walking together from start to finish. They try to cover as many cherries as possible, but they cannot pick the same cherry twice.

### Step-by-step procedure

1. **Use two walkers.** Both start at `(0,0)` and move right or down.
   - Why: this avoids handling backward moves separately.
2. **Use step relation.** `r1+c1 == r2+c2`, so `c2 = r1+c1-r2`.
   - Why: reduces state from 4 values to 3.
3. **Define DP state.** `dp(r1,c1,r2)` = max cherries from these positions to end.
4. **Handle invalid states.** If out of grid or on thorn, return very negative value.
5. **Collect cherries.** Add `grid[r1][c1]`; if second walker is on different cell, add `grid[r2][c2]`.
   - Why: same cell should be counted once.
6. **Try 4 move combinations.** (down,down), (down,right), (right,down), (right,right). Take best.
7. **Memoize and return.** Save results so same state is not recomputed. Final answer is `max(0, dp(0,0,0))`.

### Small example: see data change

Example 1 grid:
`[[0,1,-1],[1,0,-1],[1,1,1]]`

| Step | Walker 1 (r1,c1) | Walker 2 (r2,c2) | Cherry gain this step | Why |
|------|-------------------|-------------------|-----------------------|-----|
| 1 | (0,0) | (0,0) | 0 | Same cell, grid has 0. |
| 2 | (1,0) | (0,1) | 2 | Different cells: 1 + 1. |
| 3 | (2,0) | (0,1) move blocked? better (2,0),(1,1?) one valid best gives (2,0),(1,1) impossible by moves; optimal path gives total 5 | - | DP checks all 4 move pairs and keeps best valid. |
| Best result | reaches (2,2),(2,2) | (2,2),(2,2) | total 5 | All reachable cherries collected once. |

The DP explores all valid move pairs; the best total is 5.

### Pseudo-code

```text
dp(r1,c1,r2):
    c2 = r1+c1-r2
    if out of grid or thorn: return -INF
    if at end: return grid[end]
    if memo has state: return it

    gain = grid[r1][c1]
    if (r1,c1) != (r2,c2): gain += grid[r2][c2]

    bestNext = max of 4 move combinations
    memo[state] = gain + bestNext
    return memo[state]

return max(0, dp(0,0,0))
```

### Why this is easy to remember

- **Round trip = two forward walkers.**
- **Same steps => `c2` is computed.**
- **Same cell counted once.**
- **Thorn means invalid state.**
- **Memoize (remember) states.**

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

| Time | Space | Reason in plain words |
|------|-------|------------------------|
| O(n^3) | O(n^3) | States are `(r1,c1,r2)`. Each state tries 4 move pairs. Memo table stores states. |

## 7. Edge Cases & Common Mistakes

- Start or end is blocked: return `0`.
- If both walkers land on same cell, count cherry once.
- `c2` can go outside grid; check it.
- Use a very negative value for invalid paths, not 0.
- Return `max(0, dp(0,0,0))` so impossible paths become 0.
- Forgetting memoization will make it too slow.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Cherry Pickup II** - two robots start at top-left and top-right - 3D DP over rows and both columns.
- **Minimum Path Sum** - one walker, add cell costs - simple 2D DP.
- **Unique Paths II** - count paths with obstacles - 2D counting DP.
- **Maximum Path Sum in a Grid** - one walker, maximize sum - 2D DP.
- **Collect Cherries with k trips** - harder - min-cost max-flow or repeated DP.
- **Dungeon Game** - work backwards for minimum health - suffix DP.
- **Reverse problem: minimize cherries collected** - same DP with `min` instead of `max`.
- **Triangle** - one walker on a triangle - bottom-up 1D DP.
- **Different start and end cells** - adjust base and transitions.
- **Two walkers with different cell values** - add each cell's own value when they differ.

## 9. Quick Revision Notes

- Back-and-forth = two simultaneous forward walkers.
- `c2 = r1 + c1 - r2`.
- Count shared cell once.
- Blocked cell = invalid (`-INF`).
- Answer is `max(0, dp(0,0,0))`.

## 10. Interview Tips

- Explain the two-walker trick first; it is the key insight.
- Show why `c2` can be computed from step count.
- Mention memoization to avoid repeated work.
- Test blocked path and single-cell grid.
