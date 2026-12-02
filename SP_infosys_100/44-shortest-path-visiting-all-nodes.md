# 44. Shortest Path Visiting All Nodes

## 1. Problem (simple words)

You are given a graph (a network of points connected by lines). You can start at any point. You must visit every point at least once. You may visit points and lines again if needed. Find the smallest number of steps to visit all points.

**Real-life example:** You are delivering parcels in a small neighborhood. You can start at any house. You must visit every house at least once. You can walk the same road again. What is the fewest roads you need to walk?

**What we need to return:** The minimum number of steps (edge walks) to visit all nodes.

**Input/constraints in plain words:**
- `graph[i]` lists neighbors of node `i`.
- The graph is undirected (if A connects to B, B connects to A).
- `1 <= n <= 12` nodes. This small number is a big hint.
- You can start anywhere and revisit nodes.

## 2. Sample Input / Output

Example 1
```
Input: graph = [[1,2,3],[0],[0],[0]]
Output: 4
Explanation: Path 1 -> 0 -> 2 -> 0 -> 3 visits all nodes in 4 steps.
```

Example 2
```
Input: graph = [[1],[0,2,4],[1,3,4],[2],[1,2]]
Output: 4
Explanation: Start at 0 and walk 0 -> 1 -> 2 -> 3 then to 4, total 4 steps.
```

Example 3
```
Input: graph = [[0]]
Output: 0
Explanation: A single node is already visited; no steps needed.
```

## 3. Brute Force Idea

Try every possible order to visit nodes. For each order, calculate the walking distance. There are many orders (`n!`), so this grows very fast. We need a way to track visited nodes smartly.

## 4. Optimal Approach (step by step)

### The simple idea

Use a bitmask (a number whose bits act like on/off checkboxes) to remember which nodes are visited. Bit `i` is 1 if node `i` is visited. Then use DP (save best answer for each state) where state is `(visitedMask, currentNode)`. Since revisiting is allowed, moving from one node to another costs their shortest path distance.

### Real-life analogy

Think of a checklist with one box per house. A bitmask is that checklist packed into one number. You also remember which house you are standing at now. From there, you try going to an unchecked house by the shortest road.

### Step-by-step procedure

1. **Find shortest distance between every pair of nodes.** Because each edge has cost 1, run BFS (breadth-first search, exploring nearby nodes level by level) from each node.
2. **Create DP table `dp[mask][i]`.** It means: minimum steps to visit nodes in `mask` and end at node `i`. Fill with a very big value.
3. **Set start states.** For each node `i`, `dp[1<<i][i] = 0`. This means "start at `i`, only `i` visited, 0 steps".
4. **Try moving to unvisited nodes.** For state `(mask, i)`, try every node `j` not in mask. New mask is `mask | (1<<j)`. New cost is `dp[mask][i] + dist[i][j]`.
5. **Keep the better cost.** If new cost is smaller, save it in `dp[newMask][j]`.
6. **Answer is min over `dp[fullMask][i]`.** `fullMask` means all nodes visited.

### Small example: see data change

Example 1: star graph, center `0`, leaves `1,2,3`. Distance between leaves is 2, center-leaf is 1.

| Step | Visited mask (nodes) | End node | Cost | What happened |
|------|----------------------|----------|------|---------------|
| 1 | only node 1 | 1 | 0 | start at node 1 |
| 2 | nodes 0,1 | 0 | 1 | move 1 -> 0 |
| 3 | nodes 0,1,2 | 2 | 2 | move 0 -> 2 |
| 4 | nodes 0,1,2 | 0 | 3 | another path ends at 0 |
| 5 | all 0,1,2,3 | 3 | 4 | from end 2 go to 3 (cost 2+2), or end 0 go to 3 (cost 3+1) |

Best answer for all visited is 4.

### Pseudo-code

```text
dist = shortest distance between every pair (BFS from each node)

dp[mask][i] = infinity
for each node i:
    dp[1<<i][i] = 0

for mask from 0 to full:
    for i in nodes:
        if dp[mask][i] is infinity: continue
        for j in nodes:
            if j already visited in mask: continue
            newMask = mask | (1<<j)
            newCost = dp[mask][i] + dist[i][j]
            dp[newMask][j] = min(dp[newMask][j], newCost)

answer = min(dp[full][i] for all i)
```

### Why this is easy to remember

- **Bitmask = visited checklist in one number.**
- **State = (visited set, where I am now).**
- **BFS gives shortest road between any two nodes.**
- **`n <= 12` is the hint** that bitmask DP is fast enough.

## 5. C++ Code

```cpp
#include <iostream>
#include <vector>
#include <queue>
#include <algorithm>

using namespace std;

int shortestPathLength(const vector<vector<int>>& graph) {
    int n = (int)graph.size();
    if (n <= 1) return 0;

    const int INF = 1e9;
    vector<vector<int>> dist(n, vector<int>(n, INF));

    for (int start = 0; start < n; ++start) {
        dist[start][start] = 0;
        queue<int> q;
        q.push(start);
        while (!q.empty()) {
            int u = q.front();
            q.pop();
            for (int v : graph[u]) {
                if (dist[start][v] == INF) {
                    dist[start][v] = dist[start][u] + 1;
                    q.push(v);
                }
            }
        }
    }

    int full = 1 << n;
    vector<vector<int>> dp(full, vector<int>(n, INF));
    for (int i = 0; i < n; ++i) dp[1 << i][i] = 0;

    for (int mask = 0; mask < full; ++mask) {
        for (int i = 0; i < n; ++i) {
            if (dp[mask][i] == INF) continue;
            for (int j = 0; j < n; ++j) {
                if (mask & (1 << j)) continue;
                int newMask = mask | (1 << j);
                int newCost = dp[mask][i] + dist[i][j];
                if (newCost < dp[newMask][j]) dp[newMask][j] = newCost;
            }
        }
    }

    int ans = INF;
    for (int i = 0; i < n; ++i) ans = min(ans, dp[full - 1][i]);
    return ans;
}

int main() {
    cout << shortestPathLength({{1, 2, 3}, {0}, {0}, {0}}) << "\n";
    cout << shortestPathLength({{1}, {0, 2, 4}, {1, 3, 4}, {2}, {1, 2}}) << "\n";
    cout << shortestPathLength({{0}}) << "\n";
    return 0;
}
```

Output:
```
4
4
0
```

## 6. Complexity

| Time | Space | Why in simple words |
|------|-------|---------------------|
| O(n * 2^n * n + n*(n+E)) | O(n * 2^n) | BFS finds pair distances. Then we try all masks and all node pairs. With `n<=12`, this is small enough. |

## 7. Edge Cases & Common Mistakes

- **Single node:** answer is 0.
- **Not starting at every node:** you can start anywhere, so initialize all `dp[1<<i][i]=0`.
- **Forgetting revisits are allowed:** use shortest path distances, not only direct edges.
- **Bit operations wrong:** `mask & (1<<j)` checks visited; `mask | (1<<j)` adds node `j`.
- **Big infinity value:** use a safe large number to avoid overflow when adding.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **TSP with weighted complete graph** - use given weights instead of BFS distances.
- **Hamiltonian Path** - does a path visit each node once - mask DP with a boolean table.
- **Count Hamiltonian Paths** - add counts instead of taking a minimum.
- **Assignment Problem** - assign n jobs to n people - mask DP over used jobs.
- **Partition to K Equal Sum Subsets** - mask DP over chosen elements and current sum.
- **Traveling Salesman with a fixed start** - force the start bit to 0 and require it first.
- **Shortest path visiting all nodes in a grid** - BFS over `(cell, mask)` states.
- **Minimum Cost to Connect All Points** - that is MST, not TSP; use Prim/Kruskal.
- **Reverse problem: longest route visiting all** - same DP with `max` instead of `min`.
- **Visit all nodes within k steps** - check whether any `dp[mask][i] <= k` for the full mask.

## 9. Quick Revision Notes

- Bitmask tracks visited nodes; `n<=12` is the hint.
- State: `(mask, currentNode)`.
- Start anywhere: `dp[1<<i][i]=0`.
- Move to unvisited `j` using shortest distance.
- Answer: min of full mask over all end nodes.

## 10. Interview Tips

- Say early: "n is small, so bitmask DP fits."
- Explain bitmask as a checklist in one integer.
- Mention BFS for pair distances because revisiting is allowed.
- Walk through one mask transition to show understanding.
