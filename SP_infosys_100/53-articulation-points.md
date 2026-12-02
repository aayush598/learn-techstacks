# 53. Articulation Points

## 1. Problem (simple words)

You have an undirected graph (connections go both ways). An **articulation point** is a node that, if removed, breaks the graph into more pieces.

Your job is to find all such nodes.

**Real-life example:** Think of a city road network. An articulation point is like a single important junction. If it closes, some areas cannot reach others.

**What we need to return:** The list of articulation points.

**Input/constraints in plain words:**
- `n` vertices and a list of edges `[u, v]`.
- Graph is undirected.
- `n` and edges can be large (around 100000).
- A node can be an articulation point even if it is not a bridge endpoint.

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

Remove one node at a time, then check how many connected parts remain. If parts increase, that node is an articulation point. Doing a full graph check for every node is too slow.

## 4. Optimal Approach (step by step)

### The simple idea
Use the same DFS time idea as bridges. For a node, look at its DFS children. If a child cannot reach back to an ancestor of the current node, then removing the current node disconnects that child side. The root node has a special rule.

### Real-life analogy
Imagine a tour guide leading groups through rooms. If a group can only return to the main hall by passing through the guide's current room, that room is critical. Remove it, and that group gets stuck.

### Step-by-step procedure
1. **Build the graph** as an adjacency list (for each node, list its neighbors).
2. **Track `disc` and `low`.** `disc[u]` is visit time, `low[u]` is earliest visit time reachable from `u`'s DFS subtree.
3. **DFS visit.** Set `disc[u]=low[u]=timer++`, and count DFS children.
4. **For an unvisited neighbor `v`:** DFS into it, then set `low[u]=min(low[u], low[v])`.
5. **Articulation rule for non-root:** if `parent != -1` and `low[v] >= disc[u]`, mark `u`. `>=` means child cannot reach above `u`.
6. **Root rule:** if `parent == -1` and `children > 1`, mark root. Two DFS children mean removing root separates them.
7. **Back edge:** if `v` is visited and not parent, `low[u]=min(low[u], disc[v])`.

### Small example: see data change

Example 1: `0-1-2-0` and `1-3-4`

| Step | Node / event | disc | low | Children/Check | Marked? | Why |
|------|---------------|------|-----|----------------|---------|-----|
| 1 | Visit 0 (root) | 1 | 1 | children=0 | No | Root rule checked later |
| 2 | Visit 1 | 2 | 2 | child of 0 | - | DFS deeper |
| 3 | Visit 2 | 3 | 1 after back edge to 0 | back edge | No | Cycle gives back route |
| 4 | Back to 1 | 2 | 1 | `low[2]>=disc[1]? 1>=2` No | No | 2 can reach 0 |
| 5 | Visit 3 | 4 | 4 | child of 1 | - | DFS deeper |
| 6 | Visit 4 | 5 | 5 | child of 3 | - | leaf side |
| 7 | Back to 3 | 4 | 4 | `low[4]>=disc[3]? 5>=4` Yes | **3** | 4 cannot reach above 3 |
| 8 | Back to 1 | 2 | 1 | `low[3]>=disc[1]? 4>=2` Yes | **1** | 3-side cannot reach above 1 |
| 9 | Back to 0 | 1 | 1 | root children=1 | No | Root has only one DFS child |

Answer: `[1,3]`.

### Pseudo-code
```text
disc=0, low=0, timer=0, mark all not articulation

function dfs(u, parent):
    disc[u]=low[u]=++timer
    children = 0
    for v in neighbors[u]:
        if v == parent: continue
        if disc[v] == 0:
            children++
            dfs(v, u)
            low[u] = min(low[u], low[v])
            if parent != -1 and low[v] >= disc[u]: mark u
        else:
            low[u] = min(low[u], disc[v])
    if parent == -1 and children > 1: mark u

run dfs for all unvisited nodes
return marked nodes
```

### Why this is easy to remember
- **Same as bridges, but node removal.** Use `>=` instead of `>`.
- **Root is special.** Root is critical only with more than one DFS child.
- **low means back reach.** If child cannot reach above you, you are important.
- **Mark once.** A node may satisfy condition multiple times; marking once is enough.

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

| Time | Space | Why |
|------|-------|-----|
| `O(V + E)` | `O(V + E)` | One DFS pass over nodes and edges. We store graph, disc, low, and mark arrays. |

## 7. Edge Cases & Common Mistakes

- **Root rule missed:** root with one child is not articulation point.
- **Used `>` instead of `>=`:** for articulation points, equality matters.
- **Disconnected graph:** start DFS from every unvisited node.
- **Marking duplicates:** same node can be detected again; keep a boolean mark.
- **Parallel edges:** may need edge IDs in some implementations.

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

- Articulation point = removing node splits graph.
- Non-root: `low[child] >= disc[node]`.
- Root: more than 1 DFS child.
- Bridges use `>`, articulation points use `>=`.
- One DFS gives answer.

## 10. Interview Tips

- Compare with bridges clearly; interviewers often ask both.
- Explain the root special case with a small example.
- Say "cannot reach above me" to explain `low[v] >= disc[u]`.
- Mention time complexity `O(V+E)`.
