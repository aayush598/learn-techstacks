# 57. Swim in Rising Water

## 1. Problem (simple words)

You have an `n x n` grid. Each cell has a height number. Water rises over time. At time `t`, you can stand on cells with height `<= t`.

You start at top-left `(0,0)` and want to reach bottom-right `(n-1,n-1)`. You can move up, down, left, or right.

You want the smallest time `t` when this is possible.

**Real-life example:** Imagine a flooded area with platforms of different heights. As water rises slowly, more platforms become safe. You want the earliest time you can walk from start to end.

**What we need to return:** The minimum time `t`.

**Input/constraints in plain words:**
- Grid is `n x n`.
- Heights are unique in many versions, but the method works generally.
- Move in 4 directions.
- You can wait for water to rise; waiting means time increases.

## 2. Sample Input / Output

Example 1
```
Input:  grid = [[0,2],[1,3]]
Output: 3
```
Explanation: Wait until time 3, then go (0,0)->(0,1)->(1,1). The path's required time is max(0,2,3)=3.

Example 2
```
Input:  grid = [[0,1,2,3,4],
               [24,23,22,21,5],
               [12,13,14,15,16],
               [11,17,18,19,20],
               [10,9,8,7,6]]
Output: 16
```
Explanation: The best route snakes around and reaches the end when the maximum elevation on the path is 16.

## 3. Brute Force Idea

Try every possible path from start to end. For each path, the time needed is the highest cell on that path. Take the minimum among all paths. There are too many paths in a grid, so this is too slow.

## 4. Optimal Approach (step by step)

### The simple idea
Use Dijkstra's algorithm, but with a special cost. Dijkstra is a method that always expands the cheapest option first using a min-heap (a structure that quickly gives the smallest value). Here, the cost to enter a cell is `max(current time, cell height)`.

### Real-life analogy
You are choosing a hiking route through hills. The route is as hard as its highest hill. You prefer routes where that highest hill is as low as possible.

### Step-by-step procedure
1. **Start at (0,0).** Starting time is `grid[0][0]`. Put it into a min-heap.
2. **Keep a visited grid.** So we do not process the same cell again.
3. **Pop the smallest time cell.** The heap gives the cell you can reach with least current time.
4. **If it is destination, return time.** First time we pop destination is the answer.
5. **Check 4 neighbors.** For each valid unvisited neighbor, compute `nextTime = max(time, grid[nr][nc])`.
6. **Push neighbor.** Mark visited and push `(nextTime, nr, nc)` into heap.
7. **Repeat until destination found.**

### Small example: see data change

Example 1: `[[0,2],[1,3]]`

| Step | Pop from heap (time,row,col) | Neighbors checked | New pushes (time,row,col) | Visited cells |
|------|-------------------------------|-------------------|---------------------------|---------------|
| 1 | (0,0,0) | (1,0)=1, (0,1)=2 | (1,1,0), (2,0,1) | (0,0),(1,0),(0,1) |
| 2 | (1,1,0) | (1,1)=3 | (3,1,1) because max(1,3)=3 | adds (1,1) |
| 3 | (2,0,1) | (1,1) already visited | none | same |
| 4 | (3,1,1) | destination | return 3 | - |

Answer is `3`.

### Pseudo-code
```text
heap = min-heap
push (grid[0][0], 0, 0)
visited[0][0] = true

while heap not empty:
    (time, r, c) = pop smallest time
    if r,c is destination: return time
    for each neighbor (nr,nc):
        if inside grid and not visited:
            visited[nr][nc] = true
            nextTime = max(time, grid[nr][nc])
            push (nextTime, nr, nc)
```

### Why this is easy to remember
- **Path cost is the highest cell on it.** Not the sum.
- **Always expand lowest time first.** Min-heap does this.
- **First pop of destination is final.** Like Dijkstra.
- **Mark visited on push.** Avoids duplicate work.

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

| Time | Space | Why |
|------|-------|-----|
| `O(n^2 log n)` | `O(n^2)` | Each cell can be pushed/popped from heap once. Heap operations cost `log(n^2)`. We store visited grid and heap. |

## 7. Edge Cases & Common Mistakes

- **Using sum instead of max:** path time is `max`, not total.
- **Marking visited on pop:** can cause many duplicate heap entries; mark on push.
- **Forgetting 4-direction moves:** no diagonal movement.
- **1x1 grid:** answer is `grid[0][0]`.
- **Thinking plain BFS works:** BFS works when each move cost is same; here time depends on height.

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

- Minimax path: minimize the maximum cell on the path.
- Use min-heap by current required time.
- `nextTime = max(currentTime, grid[nr][nc])`.
- First destination pop is answer.
- Mark visited when pushing.

## 10. Interview Tips

- Say "minimax path" or "Dijkstra with max edge cost" clearly.
- Explain why you take `max`, not `+`.
- Mention visited-on-push optimization.
- Test with the 2x2 sample.
