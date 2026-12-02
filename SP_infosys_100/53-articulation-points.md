# 53. Articulation Points

**Difficulty:** Hard | **Pattern:** DFS low-link (Tarjan) | **One-line idea:** A vertex is an articulation point if removing it increases the number of connected components.

## 1. Problem (simple words)

You have an undirected graph with `n` vertices and `e` edges. An **articulation point**
(cut vertex) is a vertex whose removal (together with its edges) splits the graph into more
connected pieces.

Input: `n`, and `edges`, a list of `[u, v]` pairs.
Output: all articulation points (any order).
Constraints: `n` up to about 10^5, edges up to about 10^5.

## 2. Sample Input / Output

Example 1
```
Input: n = 5, edges = [[0,1],[1,2],[2,0],[1,3],[3,4]]
Output: [1,3]
Explanation: Removing 1 splits off 3-4; removing 3 splits off 4.
```

Example 2
```
Input: n = 4, edges = [[0,1],[1,2],[2,3]]
Output: [1,2]
Explanation: This is a path; every inner vertex disconnects the graph.
```

Example 3
```
Input: n = 3, edges = [[0,1],[1,2],[2,0]]
Output: []
Explanation: A triangle stays connected after removing any single vertex.
```

## 3. Brute Force Idea

For each vertex, remove it, count connected components with DFS, and compare to the original
count. Cost O(V * (V + E)), too slow for large graphs.

## 4. Optimal Approach (step by step)

Pattern: **Tarjan's low-link DFS for cut vertices.** Same `disc` and `low` arrays as bridges,
but the test changes slightly.

Why it works: during DFS, take a tree edge `u -> v`. If `low[v] >= disc[u]`, then v's subtree
cannot reach any ancestor of u, so removing u disconnects v's subtree. The strictness changed
from `>` to `>=` because u itself is removed here.

Special rule for the DFS root: the root has no ancestor, so the rule does not apply. The root
is an articulation point only if it has **two or more** DFS children.

Dry run on sample 1 (`0-1-2-0`, plus `1-3-4`):
- DFS from 0: disc[0]=1, 1: disc=2, 2: disc=3, back edge 2->0 => low[2]=1.
- Back at 1: low[1]=1, `low[2]=1 >= disc[1]=2`? No. So 2 is not articulating from 1.
- 1 explores 3: disc[3]=4, 4: disc=5, low[4]=5 => `5 >= 4`, so 3 is articulation.
- Back at 1: `low[3]=4 >= disc[1]=2`, so 1 is articulation.
- Back at 0 (root): children count = 1, so 0 is not articulation.
- Answer: `[1, 3]`.

Steps:
1. Build the adjacency list. Use `timer`.
2. DFS(u, parent):
   - set `disc[u] = low[u] = timer`, children = 0.
   - for each neighbor v:
     - if v == parent: skip.
     - if unvisited: recurse, children += 1, `low[u] = min(low[u], low[v])`.
       - if parent != -1 and `low[v] >= disc[u]`: mark u.
       - else if parent == -1 and children > 1: mark u.
     - else: `low[u] = min(low[u], disc[v])`.
3. Collect marked vertices.

Pseudo-code:
```
dfs(u,parent):
    disc[u]=low[u]=timer++
    children=0
    for v in adj[u]:
        if v==parent: continue
        if not disc[v]:
            children+=1; dfs(v,u)
            low[u]=min(low[u],low[v])
            if parent!=-1 and low[v]>=disc[u]: mark u
        else:
            low[u]=min(low[u],disc[v])
    if parent==-1 and children>1: mark u
```

## 5. C++ Code

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <functional>

using namespace std;

vector<int> articulationPoints(int n, const vector<vector<int>>& edges) {
    vector<vector<int>> graph(n);
    for (const auto& e : edges) {
        graph[e[0]].push_back(e[1]);
        graph[e[1]].push_back(e[0]);
    }

    vector<int> disc(n, 0), low(n, 0);
    vector<char> isAP(n, 0);
    int timer = 0;

    function<void(int, int)> dfs = [&](int u, int parent) {
        disc[u] = low[u] = ++timer;
        int children = 0;
        for (int v : graph[u]) {
            if (v == parent) continue;
            if (disc[v] == 0) {
                children++;
                dfs(v, u);
                low[u] = min(low[u], low[v]);
                if (parent != -1 && low[v] >= disc[u]) isAP[u] = 1;
            } else {
                low[u] = min(low[u], disc[v]);
            }
        }
        if (parent == -1 && children > 1) isAP[u] = 1;
    };

    for (int i = 0; i < n; ++i) {
        if (disc[i] == 0) dfs(i, -1);
    }

    vector<int> result;
    for (int i = 0; i < n; ++i) if (isAP[i]) result.push_back(i);
    return result;
}

void printVec(vector<int> v) {
    sort(v.begin(), v.end());
    cout << "[";
    for (size_t i = 0; i < v.size(); ++i) {
        cout << v[i];
        if (i + 1 < v.size()) cout << ", ";
    }
    cout << "]\n";
}

int main() {
    printVec(articulationPoints(5, {{0,1},{1,2},{2,0},{1,3},{3,4}}));
    printVec(articulationPoints(4, {{0,1},{1,2},{2,3}}));
    printVec(articulationPoints(3, {{0,1},{1,2},{2,0}}));
    return 0;
}
```

Output:
```
[1, 3]
[1, 2]
[]
```

## 6. Complexity

| Time | Space | Reason |
|------|-------|--------|
| O(V + E) | O(V + E) | Single DFS over all vertices and edges; adjacency list storage. |

## 7. Edge Cases & Common Mistakes

- Root with only one DFS child is NOT an articulation point.
- Disconnected graph: run DFS from every unvisited node.
- `low[v] >= disc[u]` uses `>=` for vertices, but `>` for bridges.
- Parallel edges: skipping `v == parent` may drop a valid second edge; use edge ids.
- Deep recursion on long paths: increase stack or write iterative DFS if needed.
- Isolated vertices are not articulation points.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Critical Connections (bridges)** - remove an edge - use `low[v] > disc[u]`.
- **Biconnected components** - split graph at articulation points - stack-based Tarjan.
- **Block-cut tree** - contract biconnected parts, connect through cut vertices - useful for path queries.
- **Strongly connected components** - directed graphs - low-link or Kosaraju.
- **Reverse the problem: add one vertex to fix connectivity** - choose the best cut vertex - analyze articulation points and components.
- **Network single points of failure** - count vertices whose removal disconnects - exactly articulation points.
- **SPOF with cost to harden** - weighted vertices - min-cut style, flow based.
- **Trees** - in a tree, every non-leaf internal vertex is an articulation point.
- **2-vertex-connected check** - graph has no articulation point - one DFS.

## 9. Quick Revision Notes

- Vertex rule: `low[child] >= disc[u]`.
- Bridge rule: `low[child] > disc[u]`.
- Root rule: articulation if `children > 1`.
- Back edge: `low[u] = min(low[u], disc[v])`.
- Run DFS on all components.

## 10. Interview Tips

- Contrast the bridge and articulation tests; interviewers love that question.
- State the root special case early so you do not forget it.
- Mention parallel edges and recursion depth.
- Time budget: about 30 minutes.
