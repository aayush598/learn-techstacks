# 59. Find the City with Smallest Number of Neighbors (Floyd-Warshall)

**Difficulty:** Medium | **Pattern:** Floyd-Warshall All-Pairs Shortest Path | **One-line idea:** Compute shortest distances between all city pairs, then count how many cities are reachable within the distance threshold.

## 1. Problem (simple words)
There are `n` cities numbered from `0` to `n-1`. You are given weighted undirected edges `[from, to, weight]`. You are also given `distanceThreshold`.

For each city, count how many other cities are reachable with shortest path distance `<= distanceThreshold`. Return the city with the smallest reachable count. If there is a tie, return the city with the greatest number.

**Input:** `n`, `edges`, `distanceThreshold`.  
**Output:** the chosen city number.  
**Constraints:** `2 <= n <= 100`, `1 <= edges.length <= n*(n-1)/2`, weights are positive, graph may be connected or not.

## 2. Sample Input / Output

### Example 1
```
Input:  n = 4,
        edges = [[0,1,3],[1,2,1],[1,3,4],[2,3,1]],
        distanceThreshold = 4
Output: 3
```
**Explanation:** Reachable within 4: city 0->{1,2}, city 1->{0,2,3}, city 2->{0,1,3}, city 3->{1,2}. Cities 0 and 3 have count 2, return larger number 3.

### Example 2
```
Input:  n = 5,
        edges = [[0,1,2],[0,4,8],[1,2,3],[1,4,2],[2,3,1],[3,4,1]],
        distanceThreshold = 2
Output: 0
```
**Explanation:** City 0 can reach only city 1 within distance 2, which is the smallest count.

## 3. Brute Force Idea
From every city, run Dijkstra to get shortest distances to all others, then count reachable cities. With `n <= 100`, this is acceptable. Another brute force is to try all paths, which is bad. Floyd-Warshall is also easy and clean for all-pairs distances.

## 4. Optimal Approach (step by step)
**Pattern:** Floyd-Warshall.

**Intuition:** We need shortest paths between every pair of cities. Floyd-Warshall computes all-pairs shortest paths by trying every node as an intermediate point.

**Why it works:** `dist[i][j]` starts as direct edge weight or infinity. For each intermediate `k`, we check if going `i -> k -> j` is shorter. After all `k`, `dist[i][j]` is the shortest path distance.

**Dry run (Example 1, final counts):**
| City | Reachable cities within 4 | Count |
|------|----------------------------|-------|
| 0 | 1,2 | 2 |
| 1 | 0,2,3 | 3 |
| 2 | 0,1,3 | 3 |
| 3 | 1,2 | 2 |

Smallest count is 2; tie between 0 and 3, answer is 3.

**Steps:**
- Build `n x n` distance matrix, `INF` for no edge, `0` on diagonal.
- Fill direct edges (undirected).
- Run Floyd-Warshall: for `k,i,j`, relax `dist[i][j]`.
- For each city, count `dist[i][j] <= threshold`.
- Return city with minimum count, breaking ties by larger city index.

## 5. C++ Code
```cpp
#include <iostream>
#include <vector>
#include <algorithm>

using namespace std;

int findTheCity(int n, const vector<vector<int>>& edges, int distanceThreshold) {
    const int INF = 1e9;
    vector<vector<int>> dist(n, vector<int>(n, INF));
    for (int i = 0; i < n; ++i) dist[i][i] = 0;

    for (const auto& e : edges) {
        int u = e[0], v = e[1], w = e[2];
        if (w < dist[u][v]) {
            dist[u][v] = w;
            dist[v][u] = w;
        }
    }

    for (int k = 0; k < n; ++k) {
        for (int i = 0; i < n; ++i) {
            if (dist[i][k] == INF) continue;
            for (int j = 0; j < n; ++j) {
                if (dist[k][j] == INF) continue;
                int nd = dist[i][k] + dist[k][j];
                if (nd < dist[i][j]) dist[i][j] = nd;
            }
        }
    }

    int ansCity = -1;
    int minCount = n + 1;
    for (int i = 0; i < n; ++i) {
        int count = 0;
        for (int j = 0; j < n; ++j) {
            if (i != j && dist[i][j] <= distanceThreshold) count++;
        }
        if (count < minCount || (count == minCount && i > ansCity)) {
            minCount = count;
            ansCity = i;
        }
    }
    return ansCity;
}

int main() {
    cout << findTheCity(4, {{0,1,3},{1,2,1},{1,3,4},{2,3,1}}, 4) << "\n"; // 3
    cout << findTheCity(5, {{0,1,2},{0,4,8},{1,2,3},{1,4,2},{2,3,1},{3,4,1}}, 2) << "\n"; // 0
    return 0;
}
```

## 6. Complexity

| Type | Value | Reason |
|------|-------|--------|
| Time | O(n^3) | Three nested loops in Floyd-Warshall; counting is O(n^2). |
| Space | O(n^2) | Distance matrix stores all-pairs distances. |

## 7. Edge Cases & Common Mistakes
- Graph can be disconnected; unreachable cities stay at infinity.
- There may be duplicate edges; keep the smallest weight.
- Tie rule is important: return the city with greater number.
- Forgetting `dist[i][i] = 0`.
- In Floyd-Warshall, loop order must be `k, i, j`.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Network Delay Time** - shortest time from one source to all - Dijkstra from single source.
- **Floyd-Warshall basic** - all-pairs shortest path output - same triple loop, return matrix.
- **Shortest Path with Alternating Edges** - edge constraints - BFS/Dijkstra on state graph.
- **Minimum Cost to Convert String** - transform costs between chars - Floyd-Warshall on 26 letters.
- **Evaluate Division** - ratios as graph paths - Floyd-Warshall or BFS with multiplication.
- **Reachable Nodes in Subdivided Graph** - count reachable nodes within moves - Dijkstra from source.
- **Path with Maximum Probability** - maximize product probability - modified Dijkstra/Bellman-Ford.
- **Cheapest Flights Within K Stops** - limit intermediate edges - Bellman-Ford or Dijkstra with stops state.
- **Transitive Closure of a Graph** - can reach or not - Floyd-Warshall on boolean reachability.

## 9. Quick Revision Notes
- Floyd-Warshall is great when `n` is small (around <= 400).
- Order: intermediate `k`, then `i`, then `j`.
- Use `INF` for unreachable; skip relaxations through `INF`.
- For this problem, after matrix, count neighbors within threshold.
- Tie-breaker: if same count, choose larger city index.

## 10. Interview Tips
- Mention Dijkstra from every node as alternative; justify Floyd-Warshall for small n.
- State the tie-breaking rule clearly before coding.
- Walk through the triple loop once.
- Time budget: 4 min approach, 8 min code, 2 min edge cases.
