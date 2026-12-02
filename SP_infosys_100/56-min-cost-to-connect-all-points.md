# 56. Min Cost to Connect All Points (MST)

## 1. Problem (simple words)

You are given points on a 2D map. You can connect any two points. The cost to connect point `i` and point `j` is the Manhattan distance: `|xi-xj| + |yi-yj|`.

You want all points connected (directly or indirectly) with minimum total cost.

**Real-life example:** You want to connect houses with cables. You can choose which houses to connect, but every house must be reachable. You want the cheapest total cable length.

**What we need to return:** The minimum total cost to connect all points.

**Input/constraints in plain words:**
- `points[i] = [xi, yi]`.
- Cost between two points is Manhattan distance.
- All points must become connected.
- `n` can be up to around 1000, so `O(n^2)` is fine.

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

Try all possible ways to pick connections that connect all points, and choose the cheapest total. The number of possible connection sets is huge, so brute force is not practical.

## 4. Optimal Approach (step by step)

### The simple idea
This is a Minimum Spanning Tree (MST) problem. MST means "connect all nodes with minimum total edge cost and no cycles." We use **Prim's algorithm**: grow one connected group by always adding the cheapest connection to a new point.

### Real-life analogy
Imagine lighting up houses in a dark area. Start from one house. Each time, run the cheapest cable from any already-lit house to a not-yet-lit house. Repeat until all houses are lit.

### Step-by-step procedure
1. **Start at point 0.** Mark it as in the MST. Total cost is 0.
2. **Track best cost to each outside point.** `best[v]` is the cheapest distance from any point already in MST to point `v`.
3. **Repeat `n-1` times.** Pick the outside point `u` with smallest `best[u]`.
4. **Add it to MST.** Add `best[u]` to total cost and mark `u` as included.
5. **Update neighbors.** For every point not in MST, check distance from `u`. If smaller, update `best[v]`.
6. **Return total cost.**

### Small example: see data change

Example 2: `[[3,12],[-2,5],[-4,1]]` (points P0,P1,P2)

| Step | In MST | best[P0,P1,P2] | Pick | Edge cost added | Total |
|------|--------|-----------------|------|-----------------|-------|
| Start | {P0} | [0,12,18] | - | 0 | 0 |
| 1 | {P0,P1} | [0,12,18] | P1 | 12 | 12 |
| Update from P1 | {P0,P1} | [0,12,6] | - | - | 12 |
| 2 | {P0,P1,P2} | [0,12,6] | P2 | 6 | 18 |

Answer is `18`.

### Pseudo-code
```text
n = number of points
inMST = false for all
best = INF for all
best[0] = 0
total = 0

repeat n times:
    u = not-in-MST point with smallest best[u]
    inMST[u] = true
    total += best[u]
    for v not in MST:
        cost = manhattan(points[u], points[v])
        if cost < best[v]: best[v] = cost

return total
```

### Why this is easy to remember
- **Grow one tree.** Always connect the closest outside point.
- **best[v] keeps cheapest connection.** No need to store all edges.
- **`n-1` connections.** Connecting `n` points needs `n-1` edges.
- **MST = no cycles, minimum total.**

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

| Time | Space | Why |
|------|-------|-----|
| `O(n^2)` | `O(n)` | For each of `n` picks, we scan all points to find minimum and update best distances. We only keep arrays of length `n`. |

## 7. Edge Cases & Common Mistakes

- **Single point:** answer is 0.
- **Using Euclidean distance by mistake:** problem states Manhattan distance.
- **Not updating best distances:** you must update after adding a new point to MST.
- **Marking visited too late:** mark when picked/added to MST.
- **Integer abs:** use absolute difference carefully in C++.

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

- MST connects all nodes with minimum total weight.
- Prim grows from one node; Kruskal sorts edges.
- For dense complete graph, `O(n^2)` Prim is simple.
- Manhattan distance: `|dx| + |dy|`.
- MST has exactly `n-1` edges.

## 10. Interview Tips

- Say "complete graph" and why Prim `O(n^2)` is good here.
- Confirm distance formula with interviewer.
- Mention Kruskal + DSU as alternative.
- Dry run a 3-point example to be confident.
