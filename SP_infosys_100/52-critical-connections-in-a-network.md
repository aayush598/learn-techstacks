# 52. Critical Connections in a Network (Bridges)

**Difficulty:** Hard | **Pattern:** DFS low-link (Tarjan) | **One-line idea:** An edge is a bridge if the deeper node cannot reach any ancestor of its parent without using that edge.

## 1. Problem (simple words)

There are `n` servers numbered `0..n-1` connected by undirected cables. A **critical
connection** (bridge) is a cable whose removal disconnects part of the network. Return all
critical connections.

Input: `n`, and `connections`, a list of `[a, b]` edges. The graph is connected.
Output: a list of edges that are bridges.
Constraints: `n` up to about 10^5, edges up to about 10^5.

## 2. Sample Input / Output

Example 1
```
Input: n = 4, connections = [[0,1],[1,2],[2,0],[1,3]]
Output: [[1,3]]
Explanation: 0-1-2 form a cycle, so none of those edges is critical. Only 1-3 is a bridge.
```

Example 2
```
Input: n = 2, connections = [[0,1]]
Output: [[0,1]]
Explanation: The only cable is critical; removing it splits the network.
```

Example 3
```
Input: n = 5, connections = [[0,1],[1,2],[2,0],[1,3],[3,4]]
Output: [[3,4],[1,3]]   (order may vary)
Explanation: The triangle 0-1-2 is safe, but 1-3 and 3-4 are bridges.
```

## 3. Brute Force Idea

For each edge: remove it, run DFS/BFS to check if the graph is still connected, then restore.
Cost is O(E * (V + E)), too slow for 10^5 edges.

## 4. Optimal Approach (step by step)

Pattern: **Tarjan's low-link DFS.** Track `disc[u]` (time first seen) and `low[u]` (smallest
discovery time reachable from u's DFS subtree using at most one back edge).

Why it works: for a tree edge `u -> v` (where u is v's parent in DFS), if `low[v] > disc[u]`,
then v's subtree cannot reach u or any ancestor of u without this edge. So the edge is a
bridge. If `low[v] <= disc[u]`, there is a back edge giving another route.

Dry run on sample 1 (`0-1-2-0`, plus `1-3`):
- DFS from 0: disc[0]=1, then 1: disc[1]=2, then 2: disc[2]=3.
- 2 sees back edge to 0, so low[2]=1. Return to 1: low[1]=min(2,1)=1.
- 1 explores 3: disc[3]=4, 3 has no back edge, low[3]=4.
- Back at 1: `low[3]=4 > disc[1]=2` => edge 1-3 is a bridge.
- Back at 0: `low[1]=1` is not > `disc[0]=1`, so 0-1 is not a bridge.
- Answer: `[[1,3]]`.

Steps:
1. Build adjacency list. Track a global `timer`.
2. DFS(u, parent):
   - set `disc[u] = low[u] = timer`.
   - for each neighbor v (skip the parent edge):
     - if not visited: recurse; then `low[u] = min(low[u], low[v])`; if `low[v] > disc[u]`
       record `(u, v)` as a bridge.
     - else (already visited): `low[u] = min(low[u], disc[v])`.
3. Use edge ids or skip only the exact parent edge to survive parallel edges.

Pseudo-code:
```
dfs(u, parent):
    disc[u]=low[u]=timer++
    for v in adj[u]:
        if v == parent: continue
        if not disc[v]:
            dfs(v, u)
            low[u]=min(low[u], low[v])
            if low[v] > disc[u]: bridge(u,v)
        else:
            low[u]=min(low[u], disc[v])
```

## 5. C++ Code

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <functional>

using namespace std;

vector<vector<int>> criticalConnections(int n, const vector<vector<int>>& connections) {
    vector<vector<int>> graph(n);
    for (const auto& e : connections) {
        graph[e[0]].push_back(e[1]);
        graph[e[1]].push_back(e[0]);
    }

    vector<int> disc(n, 0), low(n, 0);
    int timer = 0;
    vector<vector<int>> bridges;

    function<void(int, int)> dfs = [&](int u, int parent) {
        disc[u] = low[u] = ++timer;
        for (int v : graph[u]) {
            if (v == parent) continue;
            if (disc[v] == 0) {
                dfs(v, u);
                low[u] = min(low[u], low[v]);
                if (low[v] > disc[u]) {
                    bridges.push_back({u, v});
                }
            } else {
                low[u] = min(low[u], disc[v]);
            }
        }
    };

    for (int i = 0; i < n; ++i) {
        if (disc[i] == 0) dfs(i, -1);
    }
    return bridges;
}

void printEdges(vector<vector<int>> edges) {
    for (auto& e : edges) sort(e.begin(), e.end());
    sort(edges.begin(), edges.end());
    cout << "[";
    for (size_t i = 0; i < edges.size(); ++i) {
        cout << "[" << edges[i][0] << "," << edges[i][1] << "]";
        if (i + 1 < edges.size()) cout << ", ";
    }
    cout << "]\n";
}

int main() {
    printEdges(criticalConnections(4, {{0,1},{1,2},{2,0},{1,3}}));
    printEdges(criticalConnections(2, {{0,1}}));
    printEdges(criticalConnections(5, {{0,1},{1,2},{2,0},{1,3},{3,4}}));
    return 0;
}
```

Output:
```
[[1,3]]
[[0,1]]
[[1,3], [3,4]]
```

## 6. Complexity

| Time | Space | Reason |
|------|-------|--------|
| O(V + E) | O(V + E) | Each vertex and edge is visited once; adjacency list storage. |

## 7. Edge Cases & Common Mistakes

- Parallel edges: skipping by `v == parent` fails if there are two edges between u and v;
  use edge ids or track the parent edge index instead.
- Disconnected graph: loop over all nodes and start DFS from unvisited ones.
- Deep recursion on large graphs: on some environments increase stack or use iterative DFS.
- Self-loops are not bridges.
- Compare `low[v] > disc[u]` (strict); equality means another route exists.
- Use timestamps starting at 1 so 0 can mean "unvisited".

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Articulation Points** - remove a vertex instead of an edge - `low[v] >= disc[u]` plus root rules.
- **Biconnected components** - split graph at bridges - remove bridges then find components.
- **Strongly Connected Components** - directed version using low-link - Tarjan or Kosaraju.
- **Redundant Connection** - find the edge closing a cycle - DSU detects it.
- **Reverse the problem: add one edge to remove most bridges** - count how many bridges a new edge covers - tree of 2-edge-connected components plus LCA.
- **Bridge tree / 2-edge-connected components** - contract non-bridge components into a tree - bridges become tree edges.
- **Network reliability** - how many single points of failure - count bridges and articulation points.
- **Critical edges in a flow network** - min-cut edges that matter - max-flow based, different technique.
- **Cheapest edge to reconnect** - remove a bridge, cheapest reconnection - compare alternative edges.

## 9. Quick Revision Notes

- `disc[u]` = discovery time, `low[u]` = earliest reachable time.
- Bridge when `low[child] > disc[parent]`.
- Back edge updates `low[u]` with `disc[v]`.
- Skip only the parent edge, not all visited nodes.
- Loop over all components; graph may be disconnected.

## 10. Interview Tips

- Define `disc` and `low` clearly before coding; interviewers want the invariant.
- Mention the parallel-edge pitfall and how to handle it with edge ids.
- Explain why a back edge makes an edge non-critical.
- Time budget: about 30 minutes; this is a top-tier graph problem.
