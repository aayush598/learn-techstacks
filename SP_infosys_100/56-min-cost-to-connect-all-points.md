# 56. Min Cost to Connect All Points (MST)

**Difficulty:** Medium | **Pattern:** Minimum Spanning Tree (Prim) | **One-line idea:** Grow one tree from point 0, always adding the cheapest edge that connects a new point.

## 1. Problem (simple words)

You have `n` points on a 2D plane, given as `points[i] = [xi, yi]`. The cost of connecting two
points is their **Manhattan distance** `|xi - xj| + |yi - yj|`. Connect all points so that
every point can reach every other point, using the minimum total cost.

Input: `points`, a list of `[x, y]`.
Output: the minimum total cost to connect all points.
Constraints: `n` up to about 1000. The graph is complete (every pair is connected), so there
are O(n^2) possible edges.

## 2. Sample Input / Output

Example 1
```
Input: points = [[0,0],[2,2],[3,10],[5,2],[7,0]]
Output: 20
Explanation: Connect with costs 4+4+3+7+2 = 20 using the cheapest spanning edges.
```

Example 2
```
Input: points = [[3,12],[-2,5],[-4,1]]
Output: 18
Explanation: The two cheapest links total 18 and connect all three points.
```

Example 3
```
Input: points = [[0,0]]
Output: 0
Explanation: One point is already connected; no edges needed.
```

## 3. Brute Force Idea

Generate all O(n^2) edges, then try every subset of n-1 edges and check connectivity, keeping
the cheapest. That is exponential. Sorting edges and using DSU (Kruskal) or Prim fixes it.

## 4. Optimal Approach (step by step)

Pattern: **Prim's algorithm on a complete graph.** Because every pair is an edge, an O(n^2)
Prim without a heap is fast and simple.

Why it works: a minimum spanning tree can be grown greedily. At each step, the cheapest edge
leaving the current tree is always safe to add (cut property). Starting from any point still
gives an optimal tree.

Dry run on sample 1 (`[[0,0],[2,2],[3,10],[5,2],[7,0]]`):
- Start at p0=(0,0). `best` to others: p1=4, p2=13, p3=7, p4=7.
- Pick p1 (cost 4). Total = 4. From (2,2): p2 = 1+8 = 9, p3 = 3, p4 = 7.
- Pick p3 (cost 3). Total = 7. From (5,2): p2 = 2+8 = 10 (stays 9), p4 = 2+2 = 4.
- Pick p4 (cost 4). Total = 11. From (7,0): p2 = 4+10 = 14 (stays 9).
- Pick p2 (cost 9). Total = 20.
- Answer 20.

Steps:
1. `n = len(points)`; if `n <= 1` return 0.
2. `in_mst = [False]*n`; `best_dist = [inf]*n`; `best_dist[0] = 0`.
3. Repeat n times:
   - pick unused point `u` with the smallest `best_dist[u]`.
   - mark it used; add `best_dist[u]` to total.
   - for every unused `v`, update `best_dist[v] = min(best_dist[v], manhattan(u, v))`.
4. Return total.

Pseudo-code:
```
best[0]=0
repeat n times:
    u = unused with min best
    used[u]=True; total += best[u]
    for v unused: best[v]=min(best[v], dist(u,v))
return total
```

## 5. C++ Code

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <climits>
#include <cstdlib>

using namespace std;

int minCostConnectPoints(const vector<vector<int>>& points) {
    int n = (int)points.size();
    if (n <= 1) return 0;

    const int INF = 1e9;
    vector<char> inMst(n, 0);
    vector<int> best(n, INF);
    best[0] = 0;
    int total = 0;

    for (int step = 0; step < n; ++step) {
        int u = -1;
        for (int i = 0; i < n; ++i) {
            if (!inMst[i] && (u == -1 || best[i] < best[u])) u = i;
        }

        inMst[u] = 1;
        total += best[u];

        int ux = points[u][0], uy = points[u][1];
        for (int v = 0; v < n; ++v) {
            if (!inMst[v]) {
                int cost = abs(ux - points[v][0]) + abs(uy - points[v][1]);
                if (cost < best[v]) best[v] = cost;
            }
        }
    }

    return total;
}

int main() {
    cout << minCostConnectPoints({{0,0},{2,2},{3,10},{5,2},{7,0}}) << "\n";
    cout << minCostConnectPoints({{3,12},{-2,5},{-4,1}}) << "\n";
    cout << minCostConnectPoints({{0,0}}) << "\n";
    return 0;
}
```

Output:
```
20
18
0
```

## 6. Complexity

| Time | Space | Reason |
|------|-------|--------|
| O(n^2) | O(n) | n rounds, each scans n points; no edge list needed. |

## 7. Edge Cases & Common Mistakes

- `n = 1`: answer 0 (no edges).
- `n = 0`: treat as 0 too, depending on input guarantees.
- Duplicate points: distance 0, valid and cheap.
- Use Manhattan distance, not Euclidean, unless the problem says otherwise.
- `best_dist` must start at infinity except the start point.
- O(n^2) is fine for n up to ~1000; for much larger n, consider Kruskal with a heap.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Kruskal's MST** - sort all edges, union with DSU - good when edges are sparse or given directly.
- **Connecting cities with given cost** - explicit edge costs - Kruskal or Prim on that graph.
- **Optimize water distribution** - add a virtual node for wells - MST with a super-source.
- **Minimum cost to repair edges** - edges have repair costs - MST, skip impossible edges.
- **Reverse the problem: maximum spanning tree** - maximize total - negate weights or flip the comparison.
- **Euclidean MST** - squared distance - same algorithm, different cost function.
- **Bottleneck spanning tree** - minimize the largest edge - MST property, answer is the max edge used.
- **Cluster points into k groups** - run MST, remove k-1 costliest edges - single-link clustering.
- **Steiner tree** - may add extra points - NP-hard in general, MST only for given points.

## 9. Quick Revision Notes

- MST connects all points with minimum total edge cost.
- Prim: grow a tree, always add the cheapest crossing edge.
- O(n^2) Prim fits a complete graph without building edges.
- Kruskal: sort edges, DSU, take if it does not form a cycle.
- MST has exactly `n-1` edges.

## 10. Interview Tips

- Say why greedy works via the cut property in one sentence.
- Choose O(n^2) Prim for dense graphs and Kruskal for sparse edge lists.
- Double-check the distance formula; a wrong metric gives a wrong total.
- Time budget: about 20 minutes; Prim is a short template.
