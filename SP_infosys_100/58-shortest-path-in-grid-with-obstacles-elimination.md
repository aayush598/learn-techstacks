# 58. Shortest Path in Grid with Obstacles Elimination

## 1. Problem (simple words)

You have a grid with empty cells (`0`) and obstacles (`1`). You start at top-left and want to reach bottom-right. You can move up, down, left, or right.

You can remove at most `k` obstacles on your way. Removing an obstacle means you can step on it, but it uses 1 removal.

**Real-life example:** Imagine walking through a maze where you have `k` "break wall" powers. Each time you break a wall, you use one power. You want the shortest path in steps.

**What we need to return:** Minimum number of steps to reach destination, or `-1` if impossible.

**Input/constraints in plain words:**
- `m x n` grid.
- `grid[i][j]` is `0` or `1`.
- You can eliminate at most `k` obstacles.
- Each move to an adjacent cell costs 1 step.

## 2. Sample Input / Output

Example 1
```
Input:  grid = [[0,0,0],
                [1,1,0],
                [0,0,0],
                [0,1,1],
                [0,0,0]], k = 1
Output: 6
```
Explanation: The shortest path takes 6 steps by removing one obstacle on the way.

Example 2
```
Input:  grid = [[0,1,1],
                [1,1,1],
                [1,0,0]], k = 1
Output: -1
```
Explanation: You can remove only 1 obstacle, but you need more to reach the bottom-right.

## 3. Brute Force Idea

Try all paths and all choices of which obstacles to remove. Track how many removals used. This creates too many choices and becomes exponential, so it is too slow.

## 4. Optimal Approach (step by step)

### The simple idea
Use BFS (Breadth-First Search), because every move costs 1 step. But normal BFS remembers only cells. Here, reaching the same cell with more removals left is better. So state is `(row, col, remainingK)`.

### Real-life analogy
Imagine reaching the same room in a game. If you arrive with more "break wall" power left, you are in a better situation. So you should remember both where you are and how much power remains.

### Step-by-step procedure
1. **Quick shortcut.** If `k >= m+n-3`, you can go through the shortest Manhattan path by removing obstacles if needed. Answer is `m+n-2` (if start is not same as end case handled).
2. **Create BFS queue.** Store `(r, c, rem, steps)`.
3. **Create visited state.** `visited[r][c]` stores the best remaining eliminations seen at this cell. Start with -1.
4. **Push start.** `(0,0,k,0)`, mark visited.
5. **BFS loop.** Pop front. If destination, return steps.
6. **Try neighbors.** For each neighbor, `newRem = rem - grid[nr][nc]` (obstacle costs 1). If `newRem >= 0` and better than visited, update and push.
7. **If queue empty, return -1.**

### Small example: see data change

Example 1, key states:

| Step count | State (r,c,rem) | Action | Why |
|------------|------------------|--------|-----|
| 0 | (0,0,1) | start | at top-left with 1 removal |
| 1 | (1,0,0) | moved down into obstacle | used 1 removal |
| 1 | (0,1,1) | moved right on empty | no removal used |
| ... | ... | BFS expands by steps | shortest steps first |
| 6 | (4,2,0 or 1) | reached destination | first reach in BFS = minimum steps |

Answer is `6`.

### Pseudo-code
```text
if k >= m+n-3: return m+n-2
queue with (0,0,k,0)
visited[r][c] = -1, visited[0][0]=k

while queue not empty:
    (r,c,rem,steps) = pop
    if destination: return steps
    for neighbor (nr,nc):
        newRem = rem - grid[nr][nc]
        if valid and newRem >= 0 and newRem > visited[nr][nc]:
            visited[nr][nc] = newRem
            push (nr,nc,newRem,steps+1)
return -1
```

### Why this is easy to remember
- **BFS for minimum steps.** Each move costs 1.
- **State needs remaining k.** Same cell, different power left = different state.
- **Better means more rem left.** Keep the best.
- **Shortcut saves time.** Big `k` means direct path.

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

| Time | Space | Why |
|------|-------|-----|
| `O(m * n * k)` | `O(m * n)` or `O(m*n*k)` depending on state storage | In worst case, each cell can be visited with different remaining removals. We store visited best-rem and queue states. |

The code uses `visited[m][n]` storing best remaining `k`, which is efficient.

## 7. Edge Cases & Common Mistakes

- **Using normal visited[r][c] only:** wrong, you may need to revisit with more removals.
- **Forgetting obstacle cost:** moving into `1` uses one removal.
- **Not checking `newRem >= 0`:** cannot enter obstacle without power.
- **Large k shortcut:** can simplify and speed up.
- **Checking destination late:** can return when popped or when generated; be consistent.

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

- Minimum steps in unweighted grid = BFS.
- Extra resource means extra state dimension.
- Keep best remaining `k` per cell.
- Obstacle cell: `rem-1`; empty cell: `rem`.
- Large `k` shortcut: Manhattan distance.

## 10. Interview Tips

- Say the state clearly: `(row, col, remainingEliminations)`.
- Explain why plain visited fails.
- Mention 0-1 BFS as related pattern for obstacle removal variant.
- Test with `k=0` and with enough `k`.
