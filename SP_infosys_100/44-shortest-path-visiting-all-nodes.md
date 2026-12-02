# 44. Shortest Path Visiting All Nodes / TSP (Bitmask DP)

**Difficulty:** Hard | **Pattern:** Bitmask DP (state compression) | **One-line idea:** Use a bitmask to remember which nodes are visited, and DP over (mask, last node).

## 1. Problem (simple words)

You get an undirected graph as an adjacency list with `n` nodes. You may start at any
node. You may revisit nodes and edges. Find the minimum number of edges (steps) needed
to visit every node at least once.

Input: `graph[i]` = list of neighbors of node `i`. Output: minimum steps.
Constraints: `1 <= n <= 12`, so `2^n` masks are small enough.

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

Try every order of visiting nodes (all permutations) and compute the path length using
shortest paths. That is `O(n! * n)`, which is too slow even for `n = 12`.

## 4. Optimal Approach (step by step)

Two ideas combine here:

**Idea 1 - bitmask:** In a number, bit `i` is 1 if node `i` is visited. A mask of `n`
bits represents the set of visited nodes. There are `2^n` masks.

**Idea 2 - shortest distances:** Revisiting is allowed, so the cost to go from node `i`
to node `j` is the shortest path distance between them. Compute all-pairs distances with
BFS from every node (all edges have weight 1).

Then this becomes the **Traveling Salesman Problem (TSP)** on the distance matrix:
`dp[mask][i]` = minimum steps to visit exactly the set `mask` and end at node `i`.

Base: `dp[1 << i][i] = 0` for every start node `i`.
Transition: from `(mask, i)`, go to an unvisited node `j`:
```
dp[mask | (1 << j)][j] = min(
    dp[mask | (1 << j)][j],
    dp[mask][i] + dist[i][j]
)
```
Answer: `min over i of dp[(1 << n) - 1][i]`.

Why it works: any walk visiting all nodes can be shortened to an order of first visits,
and between those visits we use the shortest path. TSP tries all orders.

Dry run on example 1 (star with center 0 and leaves 1,2,3):
- Distances: leaf to leaf is 2 (through 0), center to leaf is 1.
- Order 1, 0, 2, 3 costs `1 + 1 + 2 = 4`.
- TSP DP finds this minimum.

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

| Time | Space | Reason |
|------|-------|--------|
| O(n * 2^n * n + n*(n+E)) | O(n * 2^n) | BFS for distances, then TSP over all masks and last nodes. |

For `n = 12`, `n * 2^n * n` is about 590k transitions, which is fast.

## 7. Edge Cases & Common Mistakes

- `n = 1`: answer 0.
- Disconnected graph: some nodes are unreachable. The classic problem guarantees a connected graph.
- Start can be any node; initialize every single-bit mask to 0.
- Use a large `INF` for unreachable distances.
- Do not forget `dist[i][i] = 0`.
- Mask bit `i` means node `i` is already visited.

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

- Bitmask stores the visited set; `1 << i` is node `i`.
- `dp[mask][i]` = min steps to reach set `mask` ending at `i`.
- Initialize `dp[1<<i][i] = 0` for all starts.
- Add `dist[i][j]` when moving to unvisited `j`.
- Answer is the minimum over `dp[full][i]`.

## 10. Interview Tips

- Explain the bitmask idea first, then the TSP transitions.
- Say why all-pairs shortest distances handle revisits correctly.
- Mention that `n <= 12` is the signal for `O(2^n * n^2)` DP.
- Time budget: 5 minutes for modeling, 10 minutes for BFS and DP, 3 minutes for edges.
