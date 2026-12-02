# 49. Network Delay Time (Dijkstra)

**Difficulty:** Medium | **Pattern:** Dijkstra (single source shortest path) | **One-line idea:** Run Dijkstra from node k; the answer is the largest shortest distance, or -1 if some node is unreachable.

## 1. Problem (simple words)

You have `n` nodes numbered `1..n` and directed edges `(u, v, w)`: a signal takes `w` time to
travel from `u` to `v`. A signal starts at node `k`. Find the time when **all** nodes have
received it. If some node can never receive it, return `-1`.

Input: `times` (list of `[u, v, w]`), `n`, `k`.
Output: the maximum shortest travel time from `k`, or `-1`.
Constraints: `n` up to about 100 (or more), edges up to about 6000, weights positive.

## 2. Sample Input / Output

Example 1
```
Input: times = [[2,1,1],[2,3,1],[3,4,1]], n = 4, k = 2
Output: 2
Explanation: Node 1 and 3 take 1, node 4 takes 2. The largest is 2.
```

Example 2
```
Input: times = [[1,2,1]], n = 2, k = 1
Output: 1
Explanation: Node 2 receives the signal in 1 time unit.
```

Example 3
```
Input: times = [[1,2,1]], n = 2, k = 2
Output: -1
Explanation: Starting at node 2, node 1 never receives the signal.
```

## 3. Brute Force Idea

Run a DFS over all paths from `k` and keep the smallest time to each node. This is
exponential and also fails on graphs with many routes. Dijkstra does it in one clean pass.

## 4. Optimal Approach (step by step)

Pattern: **Dijkstra's algorithm with a min-heap.** Weights are non-negative, so the closest
unsettled node is always safe to finalize.

Why it works: the heap always gives the node with the smallest known distance. Because all
edge weights are positive, no later path can be cheaper than that distance. So we finalize
each node once.

Dry run on sample 1 (`k=2`):
- `dist[2]=0`. Heap: `(0,2)`.
- Pop 2: relax 1 (0+1=1), 3 (0+1=1). Heap: `(1,1),(1,3)`.
- Pop 1: no outgoing useful edges.
- Pop 3: relax 4 (1+1=2). Heap: `(2,4)`.
- Pop 4: done. `dist = [-,1,0,1,2]`. Max is 2.

Steps:
1. Build adjacency list `graph[u] = [(v, w), ...]`.
2. `dist` array with infinity; `dist[k]=0`; heap `[(0, k)]`.
3. Pop smallest `(d, u)`; if `d > dist[u]` skip (stale entry).
4. For each neighbor `(v, w)`: if `d + w < dist[v]`, update and push.
5. After the loop, if any node still has infinity return -1; else return `max(dist[1:])`.

Pseudo-code:
```
dist[k]=0; heap=[(0,k)]
while heap:
    d,u = heappop
    if d > dist[u]: continue
    for v,w in graph[u]:
        if d+w < dist[v]: dist[v]=d+w; heappush(v)
return -1 if inf in dist[1:] else max(dist[1:])
```

## 5. C++ Code

```cpp
#include <iostream>
#include <vector>
#include <queue>
#include <utility>
#include <algorithm>

using namespace std;

int networkDelayTime(const vector<vector<int>>& times, int n, int k) {
    vector<vector<pair<int, int>>> graph(n + 1);
    for (const auto& t : times) {
        graph[t[0]].push_back({t[1], t[2]});
    }

    const int INF = 1e9;
    vector<int> dist(n + 1, INF);
    dist[k] = 0;

    priority_queue<pair<int, int>, vector<pair<int, int>>, greater<pair<int, int>>> heap;
    heap.push({0, k});

    while (!heap.empty()) {
        auto [d, u] = heap.top();
        heap.pop();
        if (d > dist[u]) continue; // stale entry
        for (auto [v, w] : graph[u]) {
            int nd = d + w;
            if (nd < dist[v]) {
                dist[v] = nd;
                heap.push({nd, v});
            }
        }
    }

    int ans = 0;
    for (int i = 1; i <= n; ++i) {
        if (dist[i] == INF) return -1;
        ans = max(ans, dist[i]);
    }
    return ans;
}

int main() {
    cout << networkDelayTime({{2,1,1},{2,3,1},{3,4,1}}, 4, 2) << "\n";
    cout << networkDelayTime({{1,2,1}}, 2, 1) << "\n";
    cout << networkDelayTime({{1,2,1}}, 2, 2) << "\n";
    return 0;
}
```

Output:
```
2
1
-1
```

## 6. Complexity

| Time | Space | Reason |
|------|-------|--------|
| O((V + E) log V) | O(V + E) | Each edge relaxation may push to the heap of size O(E). |

## 7. Edge Cases & Common Mistakes

- Nodes are 1-indexed; size the arrays `n+1`.
- If any node stays at infinity, return -1 (some node unreachable).
- Stale heap entries must be skipped with `if (d > dist[u]) continue`.
- Dijkstra needs non-negative weights; negative edges break it (use Bellman-Ford).
- `n = 1`: the answer is 0 (the start already has the signal).
- Parallel edges are fine; only the cheaper one matters.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Cheapest flights within K stops** - add a stop limit - layered Bellman-Ford or state Dijkstra.
- **Path with minimum effort** - minimize the maximum edge on the path - Dijkstra where the cost is the max edge.
- **Swim in rising water** - minimize the max height along the path - same "minimize max" Dijkstra.
- **Shortest path with negative weights** - Bellman-Ford instead - Dijkstra is invalid.
- **Reverse the problem: which source reaches all fastest?** - run Dijkstra from each node or use a virtual start - pick the best source.
- **Undirected version** - add both directions to the graph - same algorithm.
- **Count shortest paths** - keep a count array updated on equal distances - extra array in Dijkstra.
- **Minimum spanning tree** - all nodes connected with min total cost - use Prim instead of shortest path.
- **All-pairs shortest paths** - need every pair - Floyd-Warshall for small n.

## 9. Quick Revision Notes

- Dijkstra template: `dist`, heap of `(d, node)`, skip stale entries.
- Relax: `if (d + w < dist[v])`.
- Answer to "time for all" = maximum shortest distance.
- Any infinity => return -1.
- Positive weights only.

## 10. Interview Tips

- State the invariant: the popped node's distance is final.
- Mention why negative weights would break it.
- Explain stale-entry skipping; it shows you understand the heap.
- Time budget: about 15-20 minutes; this is a must-know template.
