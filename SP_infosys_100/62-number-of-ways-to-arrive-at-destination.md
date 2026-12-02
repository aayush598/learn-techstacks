# 62. Number of Ways to Arrive at Destination

**Difficulty:** Medium | **Pattern:** Dijkstra + Path Counting DP | **One-line idea:** Find shortest travel time with Dijkstra, and count how many shortest paths reach each node.

## 1. Problem (simple words)
You are given `n` intersections (nodes) numbered `0` to `n-1`, and roads as `[u, v, time]`. Roads are bidirectional. You start at node `0` and want to reach node `n-1`.

Return the number of ways to arrive at destination in the shortest possible time. Since the answer can be large, return it modulo `10^9 + 7`.

**Input:** `n`, `roads` list.  
**Output:** number of shortest-time ways modulo `10^9 + 7`.  
**Constraints:** `1 <= n <= 200`, `0 <= roads.length <= n*(n-1)/2`, travel times are positive integers.

## 2. Sample Input / Output

### Example 1
```
Input:  n = 7
        roads = [[0,6,7],[0,1,2],[1,2,3],[1,3,3],[6,3,3],[3,5,1],[6,5,1],[2,5,1],[0,4,5],[4,6,2]]
Output: 4
```
**Explanation:** The shortest time from 0 to 6 is 7. There are 4 different routes with total time 7.

### Example 2
```
Input:  n = 2
        roads = [[1,0,10]]
Output: 1
```
**Explanation:** There is only one road from 0 to 1, so there is exactly 1 way.

## 3. Brute Force Idea
Enumerate all paths from 0 to n-1, compute their times, find minimum time, and count how many paths have that minimum. This is exponential because path count can explode in graphs.

## 4. Optimal Approach (step by step)
**Pattern:** Dijkstra shortest path + DP counting.

**Intuition:** Dijkstra gives shortest distance (time) to every node. While relaxing edges, if we find a shorter path to neighbor, reset its way count. If we find another path with equal shortest time, add ways.

**Why it works:** When Dijkstra pops a node with final shortest distance, that distance is correct. Counting ways using only shortest predecessors gives the number of shortest paths.

**Dry run (Example 2):**
| Node | dist | ways |
|------|------|------|
| 0 | 0 | 1 |
| 1 | 10 | 1 |

From 0, relax 1: dist[1]=10, ways[1]=ways[0]=1.

**Steps:**
- Build adjacency list `u -> (v, time)`.
- `dist[i]=inf`, `ways[i]=0`; `dist[0]=0, ways[0]=1`.
- Min-heap `(d, node)`.
- Pop node; if stale, continue. For each neighbor, `nd=d+w`.
- If `nd < dist[v]`: update dist, ways[v]=ways[u], push.
- Else if `nd == dist[v]`: `ways[v]=(ways[v]+ways[u])%MOD`.
- Return `ways[n-1]`.

## 5. C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    int countPaths(int n, const vector<vector<int>>& roads) {
        const int MOD = 1'000'000'007;
        vector<vector<pair<int, int>>> graph(n);
        for (const auto& r : roads) {
            int u = r[0], v = r[1], t = r[2];
            graph[u].push_back({v, t});
            graph[v].push_back({u, t});
        }

        const long long INF = LLONG_MAX / 4;
        vector<long long> dist(n, INF);
        vector<long long> ways(n, 0);
        dist[0] = 0;
        ways[0] = 1;

        using P = pair<long long, int>; // (time, node)
        priority_queue<P, vector<P>, greater<P>> pq;
        pq.push({0, 0});

        while (!pq.empty()) {
            auto [d, u] = pq.top();
            pq.pop();
            if (d > dist[u]) continue; // stale entry

            for (auto [v, w] : graph[u]) {
                long long nd = d + w;
                if (nd < dist[v]) {
                    dist[v] = nd;
                    ways[v] = ways[u];
                    pq.push({nd, v});
                } else if (nd == dist[v]) {
                    ways[v] = (ways[v] + ways[u]) % MOD;
                }
            }
        }

        return static_cast<int>(ways[n - 1] % MOD);
    }
};

int main() {
    Solution sol;

    int n1 = 7;
    vector<vector<int>> roads1 = {
        {0, 6, 7}, {0, 1, 2}, {1, 2, 3}, {1, 3, 3}, {6, 3, 3},
        {3, 5, 1}, {6, 5, 1}, {2, 5, 1}, {0, 4, 5}, {4, 6, 2}
    };
    cout << sol.countPaths(n1, roads1) << "\n"; // 4

    int n2 = 2;
    vector<vector<int>> roads2 = {{1, 0, 10}};
    cout << sol.countPaths(n2, roads2) << "\n"; // 1

    return 0;
}
```

## 6. Complexity

| Type | Value | Reason |
|------|-------|--------|
| Time | O((V + E) log V) | Dijkstra with min-heap over nodes and edges. |
| Space | O(V + E) | Adjacency list, distance array, ways array, heap. |

## 7. Edge Cases & Common Mistakes
- Take modulo only where needed; distances themselves must not be modded.
- Forgetting `if (d > dist[u]) continue;` causes extra work.
- When equal shortest distance found, add ways, do not replace.
- Graph is undirected; add both directions.
- If destination unreachable, ways should be 0 (not in usual constraints).

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Network Delay Time** - shortest time from source - Dijkstra, no path counting.
- **Shortest Path in Binary Matrix** - unweighted grid - BFS gives shortest steps.
- **Number of Shortest Paths in Unweighted Graph** - each edge weight 1 - BFS + ways array.
- **Cheapest Flights Within K Stops** - shortest with stop constraint - modified Dijkstra/Bellman-Ford.
- **Path With Minimum Effort** - minimax path - Dijkstra with max edge cost.
- **Second Minimum Time to Reach Destination** - find second shortest time - BFS with two distances per node.
- **Reachable Nodes In Subdivided Graph** - count nodes reachable within max moves - Dijkstra.
- **Minimum Cost to Reach City With Discounts** - state includes discounts used - Dijkstra on expanded state.
- **Count Paths in DAG** - number of paths from source to target - DP/topological order, not shortest by weight.

## 9. Quick Revision Notes
- Dijkstra + `ways` array is standard for shortest path counting.
- Shorter path: `ways[v]=ways[u]`. Equal shortest: `ways[v]+=ways[u]`.
- Modulo applies to count, not to distances.
- Skip stale heap entries.
- For unweighted graph, BFS replaces Dijkstra.

## 10. Interview Tips
- Explain the two cases on relaxation: better distance vs equal distance.
- State clearly that Dijkstra works because weights are non-negative.
- Mention modulo `10^9+7` early.
- Time budget: 4 min approach, 8 min code, 2 min checks.
