# 57. Swim in Rising Water

**Difficulty:** Hard | **Pattern:** Dijkstra / Min-Heap on Grid | **One-line idea:** Always move to the neighbor with the smallest possible maximum water level.

## 1. Problem (simple words)
You are given an `n x n` grid. `grid[i][j]` is the elevation (height) of that cell. Water level rises over time. At time `t`, you can enter any cell whose elevation is `<= t`.

You start at top-left `(0,0)` at time `t = grid[0][0]`. You want to reach bottom-right `(n-1,n-1)`. You can move up, down, left, or right to adjacent cells.

**Input:** `grid`, an `n x n` matrix of integers.  
**Output:** the minimum time `t` needed to reach the destination.  
**Constraints:** `n == grid.length == grid[i].length`, `1 <= n <= 50`, `0 <= grid[i][j] < n*n`, all values are unique.

## 2. Sample Input / Output

### Example 1
```
Input:  grid = [[0,2],[1,3]]
Output: 3
```
**Explanation:** Wait until time 3, then go (0,0)->(0,1)->(1,1). The path's required time is max(0,2,3)=3.

### Example 2
```
Input:  grid = [[0,1,2,3,4],
               [24,23,22,21,5],
               [12,13,14,15,16],
               [11,17,18,19,20],
               [10,9,8,7,6]]
Output: 16
```
**Explanation:** The best route snakes around and reaches the end when the maximum elevation on the path is 16.

## 3. Brute Force Idea
Try all possible paths from start to end and take the path whose maximum cell value is smallest. There are too many paths in a grid, so this is exponential and not practical. Even DFS with backtracking can explode for larger grids.

## 4. Optimal Approach (step by step)
**Pattern:** Dijkstra's algorithm (shortest path where "cost" is the path maximum).

**Intuition:** To enter a cell, time must be at least its elevation. The time of a path is the maximum elevation along it. So we want a path minimizing this maximum. This is like a minimax path, and Dijkstra works if we always expand the cell reachable with smallest current time.

**Why it works:** A min-heap always gives the next cell with the least possible required time. The first time we pop the destination, that time is optimal because any other route still in heap has equal or larger time.

**Dry run (Example 1):**
| Step | Pop (time, r,c) | Push neighbors with time=max(cur, grid[nr][nc]) | Heap (concept) |
|------|------------------|--------------------------------------------------|----------------|
| 1 | (0,0,0) | (1,0)->1, (0,1)->2 | [1,2] |
| 2 | (1,0,1) | (1,1)->3 | [2,3] |
| 3 | (2,0,1) | already visited | [3] |
| 4 | (3,1,1) | destination reached | answer 3 |

**Steps:**
- Push `(grid[0][0], 0, 0)` into a min-heap.
- Keep a visited matrix.
- While heap not empty: pop smallest time cell. If destination, return time.
- For each unvisited neighbor, compute `nt = max(time, grid[nr][nc])`, mark visited, push.

## 5. C++ Code
```cpp
#include <iostream>
#include <vector>
#include <queue>
#include <tuple>
#include <algorithm>

using namespace std;

int swimInWater(const vector<vector<int>>& grid) {
    int n = (int)grid.size();
    vector<vector<char>> visited(n, vector<char>(n, 0));
    // min-heap: (time, r, c)
    priority_queue<tuple<int,int,int>, vector<tuple<int,int,int>>, greater<tuple<int,int,int>>> heap;
    heap.push({grid[0][0], 0, 0});
    visited[0][0] = 1;
    int dirs[4][2] = {{1,0},{-1,0},{0,1},{0,-1}};

    while (!heap.empty()) {
        auto [time, r, c] = heap.top();
        heap.pop();
        if (r == n - 1 && c == n - 1) return time;
        for (auto& d : dirs) {
            int nr = r + d[0], nc = c + d[1];
            if (nr >= 0 && nr < n && nc >= 0 && nc < n && !visited[nr][nc]) {
                visited[nr][nc] = 1;
                int nextTime = max(time, grid[nr][nc]);
                heap.push({nextTime, nr, nc});
            }
        }
    }
    return -1;
}

int main() {
    vector<vector<int>> grid1 = {{0,2},{1,3}};
    cout << swimInWater(grid1) << "\n"; // 3

    vector<vector<int>> grid2 = {
        {0,1,2,3,4},
        {24,23,22,21,5},
        {12,13,14,15,16},
        {11,17,18,19,20},
        {10,9,8,7,6}
    };
    cout << swimInWater(grid2) << "\n"; // 16
    return 0;
}
```

## 6. Complexity

| Type | Value | Reason |
|------|-------|--------|
| Time | O(n^2 log n) | Each cell pushed/popped at most once from heap; heap ops cost log(n^2). |
| Space | O(n^2) | Visited matrix and heap can hold grid cells. |

## 7. Edge Cases & Common Mistakes
- `n == 1`: answer is `grid[0][0]`.
- Mark a neighbor visited when pushing into heap, not when popping, to avoid duplicate heap entries.
- Do not use plain BFS; waiting time depends on max elevation, not number of steps.
- Forgetting that you can move in 4 directions only.
- Using `time + grid[nr][nc]` is wrong; the cost is `max`, not sum.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Path With Minimum Effort** - cost is max absolute difference between adjacent cells - same Dijkstra/minimax on grid, use difference as edge weight.
- **Path With Maximum Minimum Value** - maximize the smallest value on path - reverse idea: max-heap, track minimum along path.
- **Minimum Cost to Reach Destination in Time** - edges have time and cost - Dijkstra with state `(node, time)` or modified cost.
- **Shortest Path in Binary Matrix** - move in 8 directions, cost is steps - plain BFS because each move costs 1.
- **Network Delay Time** - graph shortest time from source - classic Dijkstra on adjacency list.
- **Cheapest Flights Within K Stops** - shortest path with stop limit - Bellman-Ford style or BFS/Dijkstra with state.
- **Swim in Rising Water with Teleport** - can jump to any cell with same value - model as graph with extra edges; Dijkstra still applies.
- **Find the Safest Path in a Grid** - maximize minimum distance to thieves - multi-source BFS to get safeness, then max-heap path.
- **Minimum Obstacle Removal to Reach Corner** - can remove obstacles with cost 1 - 0-1 BFS (deque) because weights are 0 or 1.

## 9. Quick Revision Notes
- Minimax path in grid: think Dijkstra where path cost = `max(current, cell)`.
- Push `(cost, r, c)` into min-heap; pop smallest cost first.
- Mark visited on push to prevent duplicates.
- First time destination is popped is the answer.
- If edge weights were only 0/1, use 0-1 BFS instead.

## 10. Interview Tips
- Start by saying: "Path cost is maximum elevation, so I will use Dijkstra with minimax cost."
- Explain why BFS by steps is wrong.
- Mention the visited-on-push optimization.
- Time budget: 5 min explain, 10 min code, 3 min edge cases.
