# 48. Cheapest Flights Within K Stops

**Difficulty:** Medium | **Pattern:** Bellman-Ford (layered relaxation) | **One-line idea:** Relax all edges at most K+1 times, using last round's distances so one round means one extra flight.

## 1. Problem (simple words)

There are `n` cities numbered `0` to `n-1`. You get a list of flights `[from, to, price]`.
Find the cheapest price to go from `src` to `dst` using **at most K stops**. A stop is an
intermediate city, so at most `K+1` flights.

Input: `n`, `flights`, `src`, `dst`, `k`.
Output: the minimum cost, or `-1` if no such route exists.
Constraints: `n` up to about 100, flights up to about 10^4, prices positive.

## 2. Sample Input / Output

Example 1
```
Input: n=4, flights=[[0,1,100],[1,2,100],[2,0,100],[1,3,600],[2,3,200]],
       src=0, dst=3, k=1
Output: 700
Explanation: 0->1->3 costs 100+600=700 with 1 stop. The cheaper 0->1->2->3 needs 2 stops.
```

Example 2
```
Input: n=3, flights=[[0,1,100],[1,2,100],[0,2,500]], src=0, dst=2, k=1
Output: 200
Explanation: 0->1->2 costs 200 with 1 stop, which beats the direct 500.
```

Example 3
```
Input: n=3, flights=[[0,1,100],[1,2,100],[0,2,500]], src=0, dst=2, k=0
Output: 500
Explanation: With 0 stops only the direct flight is allowed.
```

## 3. Brute Force Idea

Try every path from `src` to `dst` with DFS and keep the cheapest within K stops. Paths can
explode exponentially, so this is too slow for large graphs.

## 4. Optimal Approach (step by step)

Pattern: **Bellman-Ford with a stop limit.** Each relaxation round allows one more flight.

Why it works: after round `r`, `dist[v]` is the cheapest cost from `src` to `v` using at
most `r` flights. We need at most `K+1` flights, so we do `K+1` rounds.

Crucial detail: update from a **copy** of the previous round. If we update in place, one
round could chain many flights and break the "one extra flight per round" meaning.

Dry run on sample 1 (`K=1`, so 2 rounds):
- Start: `dist = [0, inf, inf, inf]`.
- Round 1 (copy old): relax all edges from `0`: `dist[1]=100`, `dist[2]`? no edge from 0 to 2, stays inf.
- Round 2: relax from `1` and `2`: `dist[2]=200`, `dist[3]=700` (via 1, since 600+100).
- Result `dist[3]=700`. The path 0->1->2->3 would need a third round, so it is not allowed.

Steps:
1. Set `dist[src]=0`, others infinity.
2. Repeat `K+1` times:
   - copy `dist` into `new_dist`.
   - for each `[u,v,w]`, if `dist[u]` is finite, `new_dist[v] = min(new_dist[v], dist[u]+w)`.
   - set `dist = new_dist`.
3. Return `dist[dst]` if finite else `-1`.

Pseudo-code:
```
dist[src]=0
repeat K+1 times:
    nd = dist.copy()
    for (u,v,w) in flights:
        if dist[u] != inf: nd[v] = min(nd[v], dist[u]+w)
    dist = nd
return dist[dst] or -1
```

## 5. C++ Code

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <climits>

using namespace std;

int findCheapestPrice(int n, const vector<vector<int>>& flights, int src, int dst, int k) {
    const int INF = 1e9;
    vector<int> dist(n, INF);
    dist[src] = 0;

    for (int round = 0; round <= k; ++round) { // K stops => K+1 flights
        vector<int> nxt = dist; // use previous round only
        for (const auto& f : flights) {
            int u = f[0], v = f[1], w = f[2];
            if (dist[u] != INF && dist[u] + w < nxt[v]) {
                nxt[v] = dist[u] + w;
            }
        }
        dist.swap(nxt);
    }

    return dist[dst] == INF ? -1 : dist[dst];
}

int main() {
    cout << findCheapestPrice(4, {{0,1,100},{1,2,100},{2,0,100},{1,3,600},{2,3,200}}, 0, 3, 1) << "\n";
    cout << findCheapestPrice(3, {{0,1,100},{1,2,100},{0,2,500}}, 0, 2, 1) << "\n";
    cout << findCheapestPrice(3, {{0,1,100},{1,2,100},{0,2,500}}, 0, 2, 0) << "\n";
    return 0;
}
```

Output:
```
700
200
500
```

## 6. Complexity

| Time | Space | Reason |
|------|-------|--------|
| O((K+1) * E) | O(n) | K+1 rounds, each scans all E flights; distance array of size n. |

## 7. Edge Cases & Common Mistakes

- `src == dst`: cost 0.
- `k = 0`: only direct flights allowed (one round).
- In-place relaxation without a copy is the most common bug; it allows too many flights.
- `dst` unreachable: return `-1`.
- Prices are positive here; Bellman-Ford also handles negatives but paths are limited.
- `K` can be larger than needed; extra rounds are harmless.
- Do not confuse stops with flights: `K` stops means `K+1` flights.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Cheapest flights unlimited stops** - drop the stop limit - normal Dijkstra.
- **Cheapest flights exactly K stops** - require exact count - track per-layer and answer only layer K+1.
- **Cheapest with at most K edges in any graph** - same layered relaxation - works for general shortest path with edge limit.
- **Network Delay Time** - Dijkstra without a stop limit - single source shortest paths.
- **Shortest path with negative edges (no limit)** - plain Bellman-Ford, run n-1 rounds.
- **Detect negative cycle** - run one extra round; if a distance still drops, a negative cycle exists.
- **Reverse the problem: given budget, max cities** - binary search or DP over budget - different constraint, layered DP.
- **Flight with time windows** - edges valid only at certain times - time-expanded graph plus shortest path.
- **K stops using Dijkstra on (cost, stops)** - alternative implementation - state is city plus stops used.

## 9. Quick Revision Notes

- K stops = K+1 flights = K+1 relaxation rounds.
- Always relax from a copy of the old distance array.
- `dist[v]` after round r = cheapest with at most r flights.
- Return -1 when the destination is still infinity.
- This is the cleanest way to add an edge-count limit to shortest paths.

## 10. Interview Tips

- Explain the "one round = one more flight" idea; that is the key insight.
- Mention why in-place updates break correctness.
- Compare with Dijkstra and say why the stop limit makes layered relaxation simpler.
- Time budget: about 20 minutes; this pattern is short once understood.
