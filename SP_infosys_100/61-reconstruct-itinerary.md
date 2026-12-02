# 61. Reconstruct Itinerary

**Difficulty:** Hard | **Pattern:** Hierholzer's Algorithm / Eulerian Path | **One-line idea:** Use every ticket once, always picking the smallest airport name next, and build the route backward.

## 1. Problem (simple words)

You have flight tickets. Each ticket tells you: fly from airport A to airport B. You always start at `"JFK"`. You must use every ticket exactly once.

If there is more than one correct route, choose the one that is smallest in alphabet order.

**Real-life example:** Imagine you have fixed train tickets in your pocket. You must use every ticket once. Whenever you have choices, you pick the destination whose name comes first in dictionary order.

**What we need to return:** The full route as a list of airport names, in travel order.

**Input/constraints in plain words:**
- `tickets` is a list of `[from, to]` pairs.
- There are 1 to 300 tickets.
- Every ticket must be used exactly once.
- Airport names are 3-letter codes.
- The input always has at least one valid route.

## 2. Sample Input / Output

### Example 1
```
Input:  tickets = [["MUC","LHR"],["JFK","MUC"],["SFO","SJC"],["LHR","SFO"]]
Output: ["JFK","MUC","LHR","SFO","SJC"]
```
**Explanation:** Start at JFK. Use tickets in this order: JFK->MUC, MUC->LHR, LHR->SFO, SFO->SJC.

### Example 2
```
Input:  tickets = [["JFK","SFO"],["JFK","ATL"],["SFO","ATL"],["ATL","JFK"],["ATL","SFO"]]
Output: ["JFK","ATL","JFK","SFO","ATL","SFO"]
```
**Explanation:** More than one route is possible. This one is the smallest in alphabet order.

## 3. Brute Force Idea

Try every possible way to arrange tickets, like trying all paths in a maze. Check which paths use all tickets and start at JFK. Among valid ones, pick the alphabetically smallest. This is slow because the number of possible ticket orders can grow very fast.

## 4. Optimal Approach (step by step)

### The simple idea

Think of airports as places and tickets as one-way roads you must walk exactly once. This is called an Eulerian path (a path that uses every edge/road exactly once). At every airport, we choose the smallest-name next airport first. We go forward until stuck, then add airports to the answer while coming back.

### Real-life analogy

Imagine walking through rooms using one-time passes. If you reach a room where no pass is left, you write that room on your return list. When you finish, you reverse the return list to get the real travel order.

### Step-by-step procedure

1. **Build a travel map.** For each airport, keep a list of airports you can fly to using tickets from it.
2. **Sort choices by name.** For each airport, sort destinations so the smallest name can be picked first. In code we sort in reverse and pop from the end, which is easy and fast.
3. **Start at JFK.** Call DFS (a function that explores by going deeper before coming back) from `"JFK"`.
4. **Use tickets while available.** While current airport has unused tickets, pick the smallest destination, remove that ticket, and DFS into that destination.
5. **Add airport after finishing.** When an airport has no unused ticket left, add it to the route list. This means "I am done with this airport."
6. **Reverse at the end.** The list was built in reverse finishing order. Reverse it to get the actual route.

### Small example: see data change

Example 2: tickets = `[["JFK","SFO"],["JFK","ATL"],["SFO","ATL"],["ATL","JFK"],["ATL","SFO"]]`

| Step | Current airport | Ticket used / action | Route list (backwards) |
|------|------------------|----------------------|------------------------|
| 1 | JFK | Choices ATL,SFO -> pick ATL | [] |
| 2 | ATL | Choices JFK,SFO -> pick JFK | [] |
| 3 | JFK | Choice SFO -> pick SFO | [] |
| 4 | SFO | Choice ATL -> pick ATL | [] |
| 5 | ATL | Choice SFO -> pick SFO | [] |
| 6 | SFO | No tickets left, add SFO | [SFO] |
| 7 | ATL | No tickets left, add ATL | [SFO,ATL] |
| 8 | SFO | No tickets left, add SFO | [SFO,ATL,SFO] |
| 9 | JFK | No tickets left, add JFK | [SFO,ATL,SFO,JFK] |
| 10 | ATL | No tickets left, add ATL | [SFO,ATL,SFO,JFK,ATL] |
| 11 | JFK | No tickets left, add JFK | [SFO,ATL,SFO,JFK,ATL,JFK] |

Reverse it: `["JFK","ATL","JFK","SFO","ATL","SFO"]`.

### Pseudo-code

```text
build graph: airport -> list of destinations
sort each destination list so smallest can be picked first

route = empty list

function dfs(airport):
    while airport has destinations:
        next = remove smallest destination
        dfs(next)
    add airport to route

dfs("JFK")
reverse route
return route
```

### Why this is easy to remember

- **Use every ticket once** = Eulerian path (use every road once).
- **Smallest name first** = sort choices.
- **Stuck? write it down** = add airport after exploring.
- **Reverse at end** = turns finishing order into travel order.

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

| Type | Value | Simple reason |
|------|-------|---------------|
| Time | O(E log E) | We sort ticket destinations, and each ticket is used once. E is number of tickets. |
| Space | O(E + V) | We store the ticket map and the route. V is number of airports. |

## 7. Edge Cases & Common Mistakes

- **Using a ticket twice:** once you pick a ticket, remove it.
- **Picking bigger name first:** always choose smallest airport name among available choices.
- **Forgetting to reverse:** the route is built backward while returning from DFS.
- **Only visiting airports is not enough:** you must use every ticket.
- **Start is fixed:** always begin at `"JFK"`.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Valid Arrangement of Pairs** - same "use every edge once" idea on directed pairs.
- **Cracking the Safe** - build a sequence that covers every pattern once, similar Eulerian thinking.
- **Eulerian Circuit in Undirected Graph** - use every road once and return to start.
- **All Paths From Source to Target** - list all paths; different because you do not need to use every edge once.
- **Course Schedule II** - order tasks by prerequisites; this is ordering nodes, not using every edge once.
- **Clone Graph** - copy a graph by traversal; no ticket-use constraint.
- **Minimum Path Cost to Visit All Nodes** - visit nodes with minimum cost; edges can be reused.
- **Word Ladder II** - find shortest transformation sequences; uses BFS levels, not Eulerian path.

## 9. Quick Revision Notes

- "Use every ticket once" -> think Eulerian path.
- Always pick smallest airport name next.
- DFS forward, add airport when stuck, reverse final list.
- Removing from the end of a sorted list is easy.
- Sorting tickets is the main time cost.

## 10. Interview Tips

- Say clearly: "I need to use every edge exactly once, so I will use Hierholzer's algorithm."
- Explain why you reverse the postorder list.
- Mention how you handle the alphabetically smallest rule.
- Dry run one example where a wrong greedy choice would get stuck.