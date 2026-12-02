# 61. Reconstruct Itinerary

**Difficulty:** Hard | **Pattern:** Hierarchical Holzer's Algorithm / Eulerian Path in Directed Graph | **One-line idea:** Always take the smallest lexical destination first, and build the route by postorder DFS.

## 1. Problem (simple words)
You are given airline tickets, where each ticket is `[from, to]`. You start from `"JFK"`. You must use all tickets exactly once and return the itinerary (list of airport codes in travel order).

If there are multiple valid itineraries, return the one with the smallest lexical order when read as a single string.

**Input:** `tickets`, a list of `[from, to]` pairs.  
**Output:** list of airport codes representing the full route.  
**Constraints:** `1 <= tickets.length <= 300`, tickets form a valid route, airports are 3-letter codes.

## 2. Sample Input / Output

### Example 1
```
Input:  tickets = [["MUC","LHR"],["JFK","MUC"],["SFO","SJC"],["LHR","SFO"]]
Output: ["JFK","MUC","LHR","SFO","SJC"]
```
**Explanation:** Start at JFK and use every ticket once: JFK->MUC->LHR->SFO->SJC.

### Example 2
```
Input:  tickets = [["JFK","SFO"],["JFK","ATL"],["SFO","ATL"],["ATL","JFK"],["ATL","SFO"]]
Output: ["JFK","ATL","JFK","SFO","ATL","SFO"]
```
**Explanation:** There are multiple valid routes. The lexical smallest route is chosen.

## 3. Brute Force Idea
Try all possible ticket orders using backtracking. At each airport, try every unused outgoing ticket. This can explore many permutations and is exponential. With lexical requirement, you still need careful pruning.

## 4. Optimal Approach (step by step)
**Pattern:** Hierholzer's algorithm (Eulerian path).

**Intuition:** This is an Eulerian path problem: use every edge exactly once. To get lexical smallest answer, when at an airport, pick the smallest lexical destination available.

**Why it works:** Build a graph where each node has a sorted list of destinations. DFS goes as deep as possible. When stuck, add airport to route. Reversing this postorder gives a valid Eulerian itinerary. Using smallest destination first ensures lexical order.

**Dry run (Example 2):**
| Current | Graph choices (sorted) | Action | Route build (reverse later) |
|---------|-------------------------|--------|-----------------------------|
| JFK | ATL,SFO | go ATL |  |
| ATL | JFK,SFO | go JFK |  |
| JFK | SFO | go SFO |  |
| SFO | ATL | go ATL |  |
| ATL | SFO | go SFO |  |
| SFO | none | add SFO | [SFO] ... |

Final reversed route: `["JFK","ATL","JFK","SFO","ATL","SFO"]`.

**Steps:**
- Build adjacency: `from -> sorted list of to`.
- DFS from `JFK`: while node has destinations, pop smallest and DFS.
- After exploring all edges from node, append node to result.
- Reverse result.

## 5. C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    vector<string> findItinerary(vector<vector<string>>& tickets) {
        unordered_map<string, vector<string>> graph;
        for (const auto& t : tickets) {
            graph[t[0]].push_back(t[1]);
        }

        // Sort in reverse so pop_back() gives smallest lexical destination.
        for (auto& [src, dests] : graph) {
            sort(dests.begin(), dests.end(), greater<string>());
        }

        vector<string> route;
        dfs("JFK", graph, route);
        reverse(route.begin(), route.end());
        return route;
    }

private:
    void dfs(const string& airport, unordered_map<string, vector<string>>& graph,
             vector<string>& route) {
        auto& dests = graph[airport];
        while (!dests.empty()) {
            string next = dests.back();
            dests.pop_back();
            dfs(next, graph, route);
        }
        route.push_back(airport); // postorder append
    }
};

void printRoute(const vector<string>& route) {
    cout << "[";
    for (size_t i = 0; i < route.size(); ++i) {
        cout << "\"" << route[i] << "\"";
        if (i + 1 < route.size()) cout << ",";
    }
    cout << "]\n";
}

int main() {
    Solution sol;

    vector<vector<string>> tickets1 = {
        {"MUC", "LHR"}, {"JFK", "MUC"}, {"SFO", "SJC"}, {"LHR", "SFO"}
    };
    printRoute(sol.findItinerary(tickets1));
    // ["JFK","MUC","LHR","SFO","SJC"]

    vector<vector<string>> tickets2 = {
        {"JFK", "SFO"}, {"JFK", "ATL"}, {"SFO", "ATL"}, {"ATL", "JFK"}, {"ATL", "SFO"}
    };
    printRoute(sol.findItinerary(tickets2));
    // ["JFK","ATL","JFK","SFO","ATL","SFO"]

    return 0;
}
```

## 6. Complexity

| Type | Value | Reason |
|------|-------|--------|
| Time | O(E log E) | Sorting adjacency lists dominates; DFS visits each ticket once. |
| Space | O(E + V) | Graph stores tickets; recursion/route store airports. |

## 7. Edge Cases & Common Mistakes
- Must use all tickets exactly once, not just visit all airports.
- Choosing lexical destination greedily without postorder can get stuck.
- Removing from middle of list is slow; sort reverse and pop from end.
- Graph can have repeated tickets in other variants; handle counts if needed.
- Start is always `"JFK"` in this problem.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Valid Arrangement of Pairs** - Eulerian path in directed graph - same Hierholzer's algorithm.
- **Cracking the Safe** - de Bruijn sequence - Eulerian path/circuit on state graph.
- **Eulerian Circuit in Undirected Graph** - use every edge once and return to start - Hierholzer with degree checks.
- **Clone Graph** - traverse and copy graph - DFS/BFS, different goal.
- **Course Schedule II** - order nodes by prerequisites - topological sort, not edge-once path.
- **All Paths From Source to Target** - list all paths in DAG - backtracking DFS.
- **Minimum Path Cost to Visit All Nodes** - visit nodes, can reuse edges - bitmask DP/BFS, different constraint.
- **Reconstruct Itinerary with Fixed Start/End** - endpoint constraints - Eulerian path conditions.
- **Word Ladder II** - shortest transformation sequences - BFS levels + backtracking.

## 9. Quick Revision Notes
- "Use every ticket/edge exactly once" points to Eulerian path.
- Sort destinations lexically; pop smallest first.
- Hierholzer: DFS, consume edges, append node after dead end, reverse.
- Postorder append is the key trick.
- Time is mainly sorting edges.

## 10. Interview Tips
- Say "Eulerian path" and explain why postorder reversal works.
- Mention the lexical requirement and how sorting handles it.
- Be clear that you consume tickets, not just visit nodes.
- Time budget: 6 min idea, 10 min code, 2 min dry run.
