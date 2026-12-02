# 54. Strongly Connected Components (Kosaraju/Tarjan)

## 1. Problem (simple words)

You have a **directed** graph. In a directed graph, edges have a direction, like one-way roads.

A Strongly Connected Component (SCC) is a group of nodes where every node in the group can reach every other node in that group by following directions.

**Real-life example:** Imagine one-way streets in a city. An SCC is a neighborhood where you can drive from any place to any other place and come back, even with one-way streets.

**What we need to return:** All SCC groups.

**Input/constraints in plain words:**
- `n` nodes.
- `edges` as `[u, v]` meaning `u -> v`.
- Graph can be large.
- Each node belongs to exactly one SCC.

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

For every pair of nodes, check if A can reach B and B can reach A. Group nodes that mutually reach each other. This needs many graph searches and becomes slow for large graphs.

## 4. Optimal Approach (step by step)

### The simple idea
Use **Kosaraju's algorithm**. Do DFS once to record finish order. Reverse all edges. Then do DFS again in reverse finish order. Each DFS tree in the second pass gives one SCC.

### Real-life analogy
Think of one-way roads. First pass: note which areas you finish exploring last. Second pass: reverse all one-way signs. Now, starting from a late-finished place, you can only move inside its tightly connected neighborhood.

### Step-by-step procedure
1. **Build two graphs.** `graph` has original edges. `rev` has reversed edges.
2. **First DFS on original graph.** Visit nodes deeply. When a node finishes (all its outgoing paths explored), push it into an order list/stack.
3. **Why finish order matters.** A node finished later is likely a good starting point for an SCC in reversed graph.
4. **Second DFS on reversed graph.** Take nodes from order list from last to first. If not visited in second pass, run DFS on reversed graph and collect all reached nodes as one SCC.
5. **Repeat until all nodes assigned.** Each new DFS gives another SCC.

### Small example: see data change

Example 1: edges `1->0,0->2,2->1,0->3,3->4`

| Phase | Action | Order / Component | Result |
|-------|--------|-------------------|--------|
| Pass 1 DFS | Visit 0,2,1 cycle, finish 2,1,0 | order gets 2,1,0 | nodes in cycle finish together |
| Pass 1 DFS | Visit 3,4, finish 4,3 | order becomes 2,1,0,4,3 | 3 finished after 4 |
| Pass 2 pop 3 | DFS on reversed graph from 3 | can visit only 3 | SCC `{3}` |
| Pass 2 pop 4 | DFS on reversed graph from 4 | can visit only 4 | SCC `{4}` |
| Pass 2 pop 0 | DFS on reversed graph from 0 | visits 0,1,2 | SCC `{0,1,2}` |

Answer: `[[0,1,2],[3],[4]]`.

### Pseudo-code
```text
build graph and reversed graph
visited = false for all
order = empty list

function dfs1(u):
    visited[u] = true
    for v in graph[u]:
        if not visited[v]: dfs1(v)
    order.push(u)   // finish time

for each node u:
    if not visited[u]: dfs1(u)

compId = -1 for all
for u in reverse(order):
    if compId[u] == -1:
        dfs on reversed graph from u
        collect all reachable unassigned nodes as one SCC
```

### Why this is easy to remember
- **Two passes.** First for finish order, second for SCC groups.
- **Reverse edges in pass 2.** This traps DFS inside one SCC.
- **Process reverse finish order.** Start from strongest finishing nodes.
- **Each second-pass DFS = one SCC.**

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

| Time | Space | Why |
|------|-------|-----|
| `O(V + E)` | `O(V + E)` | Two DFS passes, each visits nodes and edges once. We store original and reversed graphs. |

## 7. Edge Cases & Common Mistakes

- **Forgot to reverse edges.** Second pass will not isolate SCCs correctly.
- **Wrong order in pass 2.** Must use reverse finish order.
- **Disconnected graph.** Run pass 1 from every unvisited node.
- **Self-loop node.** It can be an SCC by itself.
- **Deep recursion.** Large graphs may need iterative DFS in some environments.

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

- SCC means mutual reachability in a directed graph.
- Kosaraju: finish order, reverse graph, DFS in reverse order.
- Second DFS components are SCCs.
- Reversing edges prevents escaping an SCC.
- Time is linear: `O(V+E)`.

## 10. Interview Tips

- Explain SCC in plain words before algorithm.
- Mention Tarjan as an alternative if interviewer asks.
- Walk through a tiny cycle + tail example.
- Be clear that SCC is for directed graphs.
