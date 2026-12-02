# 49. Network Delay Time

## 1. Problem (simple words)

You have `n` network nodes. A signal starts at node `k`. Each directed edge `(u, v, w)` means a signal takes `w` time to travel from `u` to `v`. Find how long it takes for all nodes to receive the signal. If some node cannot receive it, return `-1`.

**Real-life example:** Imagine sending a message in a group of computers. The message starts at one computer and travels through cables. Each cable takes some time. You want to know when the last computer gets the message.

**What we need to return:** The minimum time when all nodes have received the signal, or `-1`.

**Input/constraints in plain words:**
- `times`: list of `[u, v, w]` meaning signal goes from `u` to `v` in `w` time.
- `n`: number of nodes, labeled `1` to `n`.
- `k`: starting node.
- Edges are directed (one-way).
- Times are positive.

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

Try all possible paths from `k` to every node and keep the smallest time for each node. This can check too many paths in big graphs. Since all times are positive, we can use a smarter shortest-path method.

## 4. Optimal Approach (step by step)

### The simple idea

Use Dijkstra's algorithm. Dijkstra is a method for finding shortest time from one start node when all edge times are non-negative. It always picks the node with the smallest known time next. After finding shortest time to all nodes, the answer is the maximum of those times.

### Real-life analogy

Imagine water flowing through pipes from one source. Water reaches closer places first. If all pipes take positive time, the first time you reach a place through the fastest known route is final.

### Step-by-step procedure

1. **Build a graph.** For each edge `[u,v,w]`, store `v,w` in `graph[u]`.
2. **Create distance array.** `dist[i]` = shortest time to reach node `i`. Set all to infinity (very big), and `dist[k]=0`.
3. **Use a min-heap.** A min-heap (priority queue) always gives the smallest distance first. Push `(0, k)`.
4. **Pop smallest node.** If this distance is old/stale (bigger than `dist[u]`), skip it.
5. **Relax neighbors.** For each neighbor `v` with time `w`, if `dist[u] + w` is smaller, update `dist[v]` and push it into heap.
6. **Check all nodes.** If any node is still infinity, return `-1`. Otherwise return the maximum distance.

### Small example: see data change

Example 1: `times = [[2,1,1],[2,3,1],[3,4,1]], n=4, k=2`

| Step | Pop from heap | Current shortest times `[1,2,3,4]` | What happened |
|------|---------------|-----------------------------------|----------------|
| 1 | `(0,2)` | `[INF,0,INF,INF]` | start at node 2 |
| 2 | relax 2's edges | `[1,0,1,INF]` | reach node 1 in 1, node 3 in 1 |
| 3 | `(1,1)` | `[1,0,1,INF]` | node 1 has no useful outgoing edge |
| 4 | `(1,3)` | `[1,0,1,2]` | reach node 4 through node 3 in 2 |
| 5 | `(2,4)` | `[1,0,1,2]` | done |

Max time is 2, so answer is 2.

### Pseudo-code

```text
dist[1..n] = INF
dist[k] = 0
heap = min-heap with (0, k)

while heap not empty:
    (d, u) = pop smallest
    if d > dist[u]: continue
    for each edge (u -> v, w):
        nd = d + w
        if nd < dist[v]:
            dist[v] = nd
            push (nd, v) into heap

if any dist[i] is INF: return -1
return max(dist[1..n])
```

### Why this is easy to remember

- **Dijkstra = always expand closest node first.**
- **Positive times mean first finalized distance is safe.**
- **Skip stale heap entries.**
- **Answer is max shortest distance, not sum.**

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

| Time | Space | Why in simple words |
|------|-------|---------------------|
| O((V + E) log V) | O(V + E) | The heap manages nodes by smallest time. Each edge may cause a heap push. Graph and distance arrays take V+E space. |

## 7. Edge Cases & Common Mistakes

- **1-indexed nodes:** arrays should be size `n+1`.
- **Unreachable node:** if any distance is INF, return `-1`.
- **Stale heap entry:** always skip when popped distance is bigger than current `dist[u]`.
- **Negative weights:** Dijkstra does not work with negative edges; Bellman-Ford is needed.
- **Single node:** `n=1` means answer is 0.
- **Multiple edges:** keep graph as adjacency list; relaxation handles it.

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

- Dijkstra works when edge weights are non-negative.
- Heap stores `(distance, node)`.
- Skip stale entries.
- Relax: if new distance is smaller, update and push.
- Answer is max distance, or `-1` if unreachable.

## 10. Interview Tips

- State clearly: "all weights are positive, so Dijkstra is valid."
- Explain stale-entry check; it shows heap understanding.
- Mention the answer is the maximum shortest path time.
- Test with unreachable node and single node.
