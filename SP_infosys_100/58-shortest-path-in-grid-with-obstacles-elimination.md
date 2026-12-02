# 58. Shortest Path in Grid with Obstacles Elimination

**Difficulty:** Hard | **Pattern:** BFS with State (row, col, remaining eliminations) | **One-line idea:** Use BFS on grid states because each move costs 1 and state includes how many obstacles you can still remove.

## 1. Problem (simple words)
You are given an `m x n` grid. `0` means empty cell, `1` means obstacle. You start at top-left `(0,0)` and want to reach bottom-right `(m-1,n-1)`. You can move up, down, left, right.

You may eliminate at most `k` obstacles. Eliminating means you can walk into an obstacle cell as if it were empty, but it uses 1 elimination.

**Input:** `grid`, integers `m, n, k`.  
**Output:** minimum number of steps to reach destination, or `-1` if impossible.  
**Constraints:** `1 <= m,n <= 40`, `1 <= k <= m*n`, `grid[0][0] == grid[m-1][n-1] == 0`.

## 2. Sample Input / Output

### Example 1
```
Input:  grid = [[0,0,0],
                [1,1,0],
                [0,0,0],
                [0,1,1],
                [0,0,0]], k = 1
Output: 6
```
**Explanation:** The shortest path takes 6 steps by removing one obstacle on the way.

### Example 2
```
Input:  grid = [[0,1,1],
                [1,1,1],
                [1,0,0]], k = 1
Output: -1
```
**Explanation:** You can remove only 1 obstacle, but you need more to reach the bottom-right.

## 3. Brute Force Idea
Try all paths and all choices of which obstacles to remove, keeping track of removals used. This is exponential because each step branches and obstacle choices multiply. It will time out quickly.

## 4. Optimal Approach (step by step)
**Pattern:** BFS on states `(r, c, remaining_k)`.

**Intuition:** Every move has cost 1, so shortest path in steps means BFS. But normal BFS visited by cell is not enough, because reaching a cell with more eliminations left is better. The state must include remaining eliminations.

**Why it works:** BFS explores in increasing step count. For a state `(r,c,rem)`, if we already visited this cell with `rem' >= rem`, current state is useless. The first time we reach destination, steps are minimum.

**Dry run (Example 1, key idea):**
| Steps | State (r,c,rem) | Note |
|-------|------------------|------|
| 0 | (0,0,1) | start |
| 1 | (0,1,1),(1,0,0) | right empty, down uses elimination |
| ... | ... | BFS expands level by level |
| 6 | (4,2,*) | destination reached, return 6 |

**Steps:**
- If `k >= m+n-3`, answer is `m+n-2` (can go direct Manhattan path).
- BFS queue stores `(r, c, rem, steps)`.
- `visited[r][c] = best remaining eliminations seen`.
- For neighbor: `new_rem = rem - grid[nr][nc]`; if valid and better than seen, push.

## 5. C++ Code
```cpp
#include <iostream>
#include <vector>
#include <queue>
#include <tuple>
#include <algorithm>

using namespace std;

int shortestPath(vector<vector<int>> grid, int k) {
    int m = (int)grid.size();
    int n = (int)grid[0].size();
    if (k >= m + n - 3) return m + n - 2;

    // visited[r][c] = maximum remaining eliminations seen at (r,c)
    vector<vector<int>> visited(m, vector<int>(n, -1));
    queue<tuple<int,int,int,int>> q; // r,c,rem,steps
    q.push({0, 0, k, 0});
    visited[0][0] = k;
    int dirs[4][2] = {{1,0},{-1,0},{0,1},{0,-1}};

    while (!q.empty()) {
        auto [r, c, rem, steps] = q.front();
        q.pop();
        if (r == m - 1 && c == n - 1) return steps;
        for (auto& d : dirs) {
            int nr = r + d[0], nc = c + d[1];
            if (nr >= 0 && nr < m && nc >= 0 && nc < n) {
                int newRem = rem - grid[nr][nc];
                if (newRem >= 0 && newRem > visited[nr][nc]) {
                    visited[nr][nc] = newRem;
                    q.push({nr, nc, newRem, steps + 1});
                }
            }
        }
    }
    return -1;
}

int main() {
    vector<vector<int>> grid1 = {
        {0,0,0},
        {1,1,0},
        {0,0,0},
        {0,1,1},
        {0,0,0}
    };
    cout << shortestPath(grid1, 1) << "\n"; // 6

    vector<vector<int>> grid2 = {
        {0,1,1},
        {1,1,1},
        {1,0,0}
    };
    cout << shortestPath(grid2, 1) << "\n"; // -1
    return 0;
}
```

## 6. Complexity

| Type | Value | Reason |
|------|-------|--------|
| Time | O(m * n * k) | Each cell can be queued with different remaining eliminations; total states bounded by m*n*k. |
| Space | O(m * n * k) worst case | Queue and visited states; visited matrix stores best rem per cell. |

## 7. Edge Cases & Common Mistakes
- Start or end is always empty per constraints, but still good to know.
- If `k` is large, you can walk the Manhattan path directly.
- Normal `visited[r][c]` boolean is wrong; you may revisit with more eliminations left.
- Do not count steps when popping destination late; check on generation or on pop consistently.
- Using DFS can find a path but not guaranteed shortest in steps.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Shortest Path in Binary Matrix** - no eliminations, 8 directions - plain BFS by cells.
- **01 Matrix** - distance to nearest zero - multi-source BFS from all zeros.
- **Rotting Oranges** - spread over time from multiple sources - multi-source BFS by minutes.
- **Minimum Obstacle Removal to Reach Corner** - cost 1 to remove obstacle - 0-1 BFS with deque; often faster than state BFS.
- **Walls and Gates** - fill distances from gates - multi-source BFS.
- **Shortest Path with Alternating Colors** - state includes color - BFS with `(node, color)`.
- **Minimum Moves to Reach Target with Rotations** - snake can rotate - BFS with `(r,c,orientation)`.
- **Cut Off Trees for Golf Event** - visit trees in height order - multiple BFS/A* from current position to next tree.
- **Shortest Bridge** - find shortest bridge between two islands - DFS to mark island, then multi-source BFS.

## 9. Quick Revision Notes
- When moves cost 1, shortest path usually means BFS.
- If extra resource matters (k eliminations), include it in state.
- Revisit a cell only when you arrive with a better resource value.
- Optimization: if `k >= m+n-3`, return Manhattan distance.
- 0-1 BFS is a cousin pattern when edge weights are 0 or 1.

## 10. Interview Tips
- Clearly define the state: `(row, col, remaining_eliminations)`.
- Explain why visited by cell alone fails.
- Mention the Manhattan shortcut for large k.
- Time budget: 5 min state design, 10 min code, 3 min complexity.
