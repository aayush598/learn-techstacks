# 52. Critical Connections in a Network (Bridges)

## 1. Problem (simple words)

You have servers connected by cables. The connections are two-way. A cable is **critical** if removing it splits the network into separate parts.

Your job is to find all critical cables.

**Real-life example:** Think of roads between cities. A bridge road is critical if, when it breaks, some cities cannot reach others.

**What we need to return:** A list of connections `[a, b]` that are critical.

**Input/constraints in plain words:**
- `n` servers numbered from `0` to `n-1`.
- `connections` gives pairs `[a, b]`.
- The graph can be large (`n` and edges can be around 100000).
- We need an efficient way, not checking every edge by removing it.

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

Remove one edge, check if the whole graph is still connected, then put it back. Repeat for every edge. Checking connection takes time for the whole graph, and doing it for every edge is too slow.

## 4. Optimal Approach (step by step)

### The simple idea
Walk through the graph using DFS (Depth-First Search, meaning go as deep as possible before coming back). While walking, give each node a visit time. Also track the earliest visit time reachable from that node. If a child's subtree cannot reach back to the parent or above, the edge to that child is critical.

### Real-life analogy
Imagine exploring caves with ropes. Each room gets a timestamp when you enter. If a side cave has no back rope to any room you visited before its entrance, then the tunnel to that side cave is the only way in. Breaking it isolates that side cave.

### Step-by-step procedure
1. **Build the graph.** For every connection, add both directions because cables are two-way.
2. **Prepare two numbers for each node.** `disc[u]` is discovery time (when first visited). `low[u]` is the lowest discovery time reachable from `u`'s DFS area.
3. **Start DFS.** When you visit `u`, set `disc[u] = low[u] = timer` and increase timer.
4. **Check neighbors.** If neighbor is the parent, skip it. If not visited, DFS into it. After coming back, update `low[u] = min(low[u], low[v])`.
5. **Bridge test.** After visiting child `v`, if `low[v] > disc[u]`, then edge `u-v` is critical. Why? Because `v`'s side cannot reach `u` or any earlier node without this edge.
6. **Back edge case.** If neighbor `v` is already visited (and not parent), it is a back edge. Update `low[u] = min(low[u], disc[v])`.
7. **Collect all bridges.** Return them.

### Small example: see data change

Example 1: edges `0-1, 1-2, 2-0, 1-3`

| Step | DFS action | disc | low | Bridge found? | Why |
|------|------------|------|-----|---------------|-----|
| 1 | Visit 0 | disc[0]=1 | low[0]=1 | No | Start node |
| 2 | Visit 1 from 0 | disc[1]=2 | low[1]=2 | No | Tree edge |
| 3 | Visit 2 from 1 | disc[2]=3 | low[2]=3 | No | Tree edge |
| 4 | 2 sees 0 (visited) | disc[2]=3 | low[2]=1 | No | Back edge to 0 |
| 5 | Return to 1 | disc[1]=2 | low[1]=1 | No | low[2]=1 is not > disc[1]=2 |
| 6 | Visit 3 from 1 | disc[3]=4 | low[3]=4 | No | Tree edge |
| 7 | Return to 1 from 3 | disc[1]=2 | low[1]=1 | **Yes: 1-3** | low[3]=4 > disc[1]=2 |

Answer: `[[1,3]]`.

### Pseudo-code
```text
build graph
disc = 0 for all, low = 0 for all, timer = 0

function dfs(u, parent):
    timer++
    disc[u] = low[u] = timer
    for v in neighbors of u:
        if v == parent: continue
        if disc[v] == 0:
            dfs(v, u)
            low[u] = min(low[u], low[v])
            if low[v] > disc[u]:
                record edge u-v as bridge
        else:
            low[u] = min(low[u], disc[v])

run dfs from unvisited nodes
return bridges
```

### Why this is easy to remember
- **disc = when I arrived.** low = earliest arrival I can reach.
- **Bridge rule:** `low[child] > disc[parent]` means no back route.
- **Back edge updates low.** It gives an alternate route.
- **One DFS pass.** We get all bridges in one walk.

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

| Time | Space | Why |
|------|-------|-----|
| `O(V + E)` | `O(V + E)` | We visit every node and edge once in DFS. We store the graph and disc/low arrays. |

## 7. Edge Cases & Common Mistakes

- **Parent edge confusion:** skip only the parent node/edge, not all visited nodes.
- **Parallel edges:** two edges between same nodes need special handling (edge ID). Simple parent check can be wrong.
- **Strict comparison:** bridge uses `>` , not `>=`.
- **Disconnected graph:** run DFS from every unvisited node.
- **Deep recursion:** very large graphs may need recursion limit/iterative DFS in some environments.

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

- `disc` = discovery time, `low` = earliest reachable discovery time.
- Bridge condition: `low[child] > disc[node]`.
- Back edge: `low[node] = min(low[node], disc[visitedNeighbor])`.
- DFS tree edge + low-link check finds all bridges.
- One pass gives `O(V+E)`.

## 10. Interview Tips

- Draw a small graph with a cycle and a tail; show why tail edge is a bridge.
- Say the rule clearly before coding.
- Mention parallel-edge pitfall if asked.
- Test with a single edge and a full cycle.
