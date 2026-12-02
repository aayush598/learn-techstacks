# 54. Strongly Connected Components (Kosaraju/Tarjan)

**Difficulty:** Hard | **Pattern:** Kosaraju (two-pass DFS) | **One-line idea:** Finish-order on the original graph, then DFS on the reversed graph to peel off one SCC at a time.

## 1. Problem (simple words)

A directed graph has `n` vertices and `e` directed edges. A **strongly connected component**
(SCC) is a maximal group where every vertex can reach every other vertex in the group, using
only directed edges.

Input: `n`, and `edges`, a list of `[u, v]` directed edges.
Output: the list of SCCs (each SCC is a list of vertices).
Constraints: `n` up to about 10^5, edges up to about 10^5.

## 2. Sample Input / Output

Example 1
```
Input: n = 5, edges = [[1,0],[0,2],[2,1],[0,3],[3,4]]
Output: [[0,1,2],[3],[4]]
Explanation: 0,1,2 reach each other. 3 reaches 4 but 4 cannot return, so they are separate.
```

Example 2
```
Input: n = 3, edges = [[0,1],[1,2],[2,0]]
Output: [[0,1,2]]
Explanation: The whole cycle is one SCC.
```

Example 3
```
Input: n = 3, edges = [[0,1],[1,2]]
Output: [[0],[1],[2]]
Explanation: A one-way path has no cycle; every vertex is its own SCC.
```

## 3. Brute Force Idea

Run a reachability search (BFS/DFS) from every vertex and group vertices that reach each
other. That is O(V * (V + E)), too slow for large graphs.

## 4. Optimal Approach (step by step)

Pattern: **Kosaraju's algorithm**, two DFS passes.

Why it works: if we finish a DFS and record the exit order, the vertex finished last belongs
to a "source" SCC in the reversed graph. Running DFS on the reversed graph in decreasing
finish time visits exactly one SCC before any outside vertex can be reached, because the
reversed edges point the opposite way.

Dry run on sample 1 (`0<->1<->2`, plus `0->3->4`):
- DFS from 0: explore 2, back to 1, then back to 0. Finish order pushes 2,1,0.
- Continue from 3: finish 4 then 3. Stack (finish order): [2,1,0,4,3] with 3 on top.
- Reverse all edges. Pop 3: on reversed graph 3 has no outgoing (original had 0->3), so
  SCC {3}. Pop 4: SCC {4}. Pop 0: reaches 1,2 which reach back => SCC {0,1,2}.
- Result: `[[0,1,2],[3],[4]]` (order may vary).

Steps:
1. Build `graph` and `rev` (each edge reversed).
2. First DFS on `graph`: when a vertex finishes, push it on a stack.
3. Second DFS on `rev`, popping from the stack: each DFS tree is one SCC.
4. Return all collected SCCs.

Pseudo-code:
```
pass1: for u unvisited: dfs(u) -> append u to order on exit
pass2: for u in reversed(order): if unvisited: dfs_rev(u) -> collect component
```

## 5. C++ Code

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <functional>

using namespace std;

vector<vector<int>> stronglyConnectedComponents(int n, const vector<vector<int>>& edges) {
    vector<vector<int>> graph(n), rev(n);
    for (const auto& e : edges) {
        graph[e[0]].push_back(e[1]);
        rev[e[1]].push_back(e[0]);
    }

    vector<char> visited(n, 0);
    vector<int> order;
    order.reserve(n);

    function<void(int)> dfs1 = [&](int u) {
        visited[u] = 1;
        for (int v : graph[u]) {
            if (!visited[v]) dfs1(v);
        }
        order.push_back(u); // exit time
    };

    for (int u = 0; u < n; ++u) {
        if (!visited[u]) dfs1(u);
    }

    vector<int> compId(n, -1);
    vector<vector<int>> comps;

    function<void(int, int)> dfs2 = [&](int u, int cid) {
        compId[u] = cid;
        comps[cid].push_back(u);
        for (int v : rev[u]) {
            if (compId[v] == -1) dfs2(v, cid);
        }
    };

    for (int i = n - 1; i >= 0; --i) {
        int u = order[i];
        if (compId[u] == -1) {
            comps.push_back({});
            dfs2(u, (int)comps.size() - 1);
        }
    }

    // normalize for stable output
    for (auto& c : comps) sort(c.begin(), c.end());
    sort(comps.begin(), comps.end());
    return comps;
}

void printComps(vector<vector<int>> comps) {
    cout << "[";
    for (size_t i = 0; i < comps.size(); ++i) {
        cout << "[";
        for (size_t j = 0; j < comps[i].size(); ++j) {
            cout << comps[i][j];
            if (j + 1 < comps[i].size()) cout << ",";
        }
        cout << "]";
        if (i + 1 < comps.size()) cout << ",";
    }
    cout << "]\n";
}

int main() {
    printComps(stronglyConnectedComponents(5, {{1,0},{0,2},{2,1},{0,3},{3,4}}));
    printComps(stronglyConnectedComponents(3, {{0,1},{1,2},{2,0}}));
    printComps(stronglyConnectedComponents(3, {{0,1},{1,2}}));
    return 0;
}
```

Output:
```
[[0,1,2],[3],[4]]
[[0,1,2]]
[[0],[1],[2]]
```

## 6. Complexity

| Time | Space | Reason |
|------|-------|--------|
| O(V + E) | O(V + E) | Two DFS passes, each edge visited once per pass; graph and reversed graph stored. |

## 7. Edge Cases & Common Mistakes

- Disconnected graph: loop over all vertices in both passes.
- Self-loops are SCCs of size one (as is any lone vertex).
- The second pass must use the **reversed** graph and the **reverse finish order**.
- Deep recursion on long chains: increase stack or use iterative DFS if needed.
- Order of vertices inside an SCC and order of SCCs are not unique; any valid output is fine.
- Do not confuse SCCs (directed) with connected components (undirected).

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Tarjan SCC** - one pass with low-link and a stack - O(V+E) with less graph copying.
- **Condensation graph** - contract each SCC to one node - produces a DAG for DP.
- **2-SAT** - satisfiability of clauses with two literals - build implication graph, check SCCs.
- **Course Schedule II** - topological order on a DAG - no SCC needed, but SCCs detect cycles.
- **Reverse the problem: build graph with given SCCs** - construct edges to match partition - check reachability across components.
- **Number of SCCs of size > 1** - count cycles/groups - run Kosaraju and filter.
- **Longest path in a DAG of SCCs** - DP on the condensation graph.
- **Mother vertex** - a vertex reaching all others - last finish vertex candidate, then verify.
- **Critical edges in directed graph** - more complex than bridges - use dominator trees.

## 9. Quick Revision Notes

- Kosaraju: DFS order on original, then DFS on reversed in reverse order.
- Each second-pass DFS tree = one SCC.
- Pass 1 records **exit** order (append after children).
- Pass 2 iterates `reversed(order)`.
- SCC is directed; connected component is undirected.

## 10. Interview Tips

- Explain the intuition of the finish order and why reversing edges separates SCCs.
- Mention Tarjan as an O(V+E) single-pass alternative.
- Warn about recursion depth on 10^5 vertices.
- Time budget: about 25-30 minutes.
