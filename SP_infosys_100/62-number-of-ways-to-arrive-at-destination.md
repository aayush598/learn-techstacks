# 62. Number of Ways to Arrive at Destination

**Difficulty:** Medium | **Pattern:** Dijkstra + Path Counting | **One-line idea:** Find the shortest travel time to every place, and also count how many shortest routes reach it.

## 1. Problem (simple words)

You have `n` places, numbered from `0` to `n-1`. Roads connect places, and each road has a travel time. You start at place `0` and want to reach place `n-1`.

You should count how many different ways you can reach the destination in the **shortest possible time**. Because the count can be big, return it modulo `10^9 + 7` (the remainder after dividing by 1,000,000,007).

**Real-life example:** You want to reach office as fast as possible. There may be 4 different routes that all take 30 minutes. The answer is 4.

**What we need to return:** The number of shortest-time ways to reach `n-1`, modulo `10^9 + 7`.

**Input/constraints in plain words:**
- `n` is the number of places.
- `roads` contains `[u, v, time]`, meaning a two-way road between `u` and `v`.
- Road times are positive numbers.
- The graph can be small or medium (`n <= 200`).

## 2. Sample Input / Output

### Example 1
```
Input:  n = 7
        roads = [[0,6,7],[0,1,2],[1,2,3],[1,3,3],[6,3,3],[3,5,1],[6,5,1],[2,5,1],[0,4,5],[4,6,2]]
Output: 4
```
**Explanation:** The fastest time from 0 to 6 is 7. There are 4 different routes with total time 7.

### Example 2
```
Input:  n = 2
        roads = [[1,0,10]]
Output: 1
```
**Explanation:** There is only one road, so only 1 way.

## 3. Brute Force Idea

Try every possible path from 0 to n-1. For each path, calculate total time. Find the smallest time, then count how many paths have that time. This is bad because the number of paths can become very large.

## 4. Optimal Approach (step by step)

### The simple idea

We use Dijkstra's algorithm (a method that always expands the place with the smallest known travel time first). While finding shortest times, we also keep a `ways` count. If we find a faster route to a place, we replace its ways. If we find another route with the same fastest time, we add ways.

### Real-life analogy

Think of Google Maps showing fastest routes. First you find the minimum travel time to every crossing. Then you count how many different fastest routes can reach each crossing.

### Step-by-step procedure

1. **Make a road map.** For each place, store its neighbors and road time.
2. **Set starting values.** `dist[i]` = shortest time known to reach place `i`. Set all to very large. Set `dist[0]=0`. `ways[i]` = number of shortest ways. Set `ways[0]=1`.
3. **Use a min-heap.** A min-heap (a structure that quickly gives the smallest item) always gives the place with smallest current time.
4. **Pick the closest place.** Take `(d, u)` from heap. If `d` is bigger than `dist[u]`, skip it because it is old.
5. **Check neighbors.** For each road `u -> v` with time `w`, compute `nd = d + w`.
6. **Update counts.** If `nd < dist[v]`, we found a faster route: set `dist[v]=nd`, `ways[v]=ways[u]`, push into heap. If `nd == dist[v]`, we found another fastest route: `ways[v] = (ways[v] + ways[u]) % MOD`.
7. **Return answer.** After heap is empty, `ways[n-1]` is the answer.

### Small example: see data change

Example 2: `n=2, roads=[[1,0,10]]`

| Step | Picked from heap | Neighbor check | dist[0], dist[1] | ways[0], ways[1] | What happened |
|------|-------------------|----------------|------------------|------------------|---------------|
| 0 | - | - | 0, INF | 1, 0 | Start at node 0 |
| 1 | (0,0) | 0->1 costs 10 | 0, 10 | 1, 1 | Found shortest path to 1 |
| 2 | (10,1) | no better road | 0, 10 | 1, 1 | Done |

Answer is `ways[1] = 1`.

### Pseudo-code

```text
build graph from roads
dist = [infinity] * n
ways = [0] * n
dist[0] = 0
ways[0] = 1
heap = [(0, 0)]

while heap not empty:
    (d, u) = pop smallest time
    if d > dist[u]: continue

    for (v, w) in neighbors of u:
        nd = d + w
        if nd < dist[v]:
            dist[v] = nd
            ways[v] = ways[u]
            push (nd, v)
        else if nd == dist[v]:
            ways[v] = (ways[v] + ways[u]) mod MOD

return ways[n-1]
```

### Why this is easy to remember

- **Shortest time first** -> Dijkstra with min-heap.
- **Better path found** -> replace ways.
- **Same shortest path found** -> add ways.
- **Mod only count** -> do not mod distances.
- **Skip old heap entries** -> avoids extra work.

## 5. C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    int countPaths(int n, const vector<vector<int>>& roads) {
        const int MOD = 1'000'000'007;
        vector<vector<pair<int, int>>> graph(n);
        for (const auto& r : roads) {
            int u = r[0], v = r[1], t = r[2];
            graph[u].push_back({v, t});
            graph[v].push_back({u, t});
        }

        const long long INF = LLONG_MAX / 4;
        vector<long long> dist(n, INF);
        vector<long long> ways(n, 0);
        dist[0] = 0;
        ways[0] = 1;

        using P = pair<long long, int>; // (time, node)
        priority_queue<P, vector<P>, greater<P>> pq;
        pq.push({0, 0});

        while (!pq.empty()) {
            auto [d, u] = pq.top();
            pq.pop();
            if (d > dist[u]) continue; // stale entry

            for (auto [v, w] : graph[u]) {
                long long nd = d + w;
                if (nd < dist[v]) {
                    dist[v] = nd;
                    ways[v] = ways[u];
                    pq.push({nd, v});
                } else if (nd == dist[v]) {
                    ways[v] = (ways[v] + ways[u]) % MOD;
                }
            }
        }

        return static_cast<int>(ways[n - 1] % MOD);
    }
};

int main() {
    Solution sol;

    int n1 = 7;
    vector<vector<int>> roads1 = {
        {0, 6, 7}, {0, 1, 2}, {1, 2, 3}, {1, 3, 3}, {6, 3, 3},
        {3, 5, 1}, {6, 5, 1}, {2, 5, 1}, {0, 4, 5}, {4, 6, 2}
    };
    cout << sol.countPaths(n1, roads1) << "\n"; // 4

    int n2 = 2;
    vector<vector<int>> roads2 = {{1, 0, 10}};
    cout << sol.countPaths(n2, roads2) << "\n"; // 1

    return 0;
}
```

## 6. Complexity

| Type | Value | Simple reason |
|------|-------|---------------|
| Time | O((V + E) log V) | Dijkstra checks places and roads, and heap operations take log V. |
| Space | O(V + E) | We store the graph, distance array, ways array, and heap. |

## 7. Edge Cases & Common Mistakes

- **Modding distances:** do not do it. Mod only the number of ways.
- **Forgetting stale heap check:** old entries can waste time.
- **Equal shortest path rule:** when equal, add ways; do not replace.
- **Undirected roads:** add both directions.
- **Unreachable destination:** return 0 if no path exists.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Network Delay Time** - shortest time from one source to all nodes.
- **Shortest Path in Binary Matrix** - shortest path in grid where each move costs same.
- **Number of Shortest Paths in Unweighted Graph** - same counting idea, but BFS is enough.
- **Cheapest Flights Within K Stops** - shortest path with a stop limit.
- **Path With Minimum Effort** - minimize the hardest step on the path.
- **Second Minimum Time to Reach Destination** - track first and second best times.
- **Reachable Nodes In Subdivided Graph** - Dijkstra with extra counting on edges.
- **Minimum Cost to Reach Destination With Discounts** - shortest path with extra state.

## 9. Quick Revision Notes

- Dijkstra finds shortest time when road times are not negative.
- Keep two arrays: `dist` and `ways`.
- Faster path -> replace ways. Same fastest path -> add ways.
- Use modulo only on way counts.
- Min-heap always gives the current closest place.

## 10. Interview Tips

- Start with: "This is Dijkstra plus path counting."
- Clearly explain the two update cases.
- Mention why Dijkstra works: all edge times are positive.
- Say the modulo rule early to avoid common bugs.