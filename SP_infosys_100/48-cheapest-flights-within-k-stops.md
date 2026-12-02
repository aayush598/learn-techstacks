# 48. Cheapest Flights Within K Stops

## 1. Problem (simple words)

You have `n` cities and some flights. Each flight has a price. You want to go from city `src` to city `dst` using at most `k` stops. A stop means an intermediate city where you change flights. Find the cheapest total price.

**Real-life example:** You want to fly from city A to city D. You can take a direct flight, or stop at B or C. But you may have a rule: "at most 1 stop". You want the cheapest ticket plan that follows this rule.

**What we need to return:** The minimum price to reach `dst` within `k` stops, or `-1` if impossible.

**Input/constraints in plain words:**
- `n`: number of cities, numbered `0` to `n-1`.
- `flights`: each item is `[from, to, price]`.
- `src`: starting city.
- `dst`: destination city.
- `k`: maximum allowed stops. `k` stops means at most `k+1` flights.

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

Try every possible route from `src` to `dst` and keep the cheapest one that uses at most `k` stops. The number of routes can grow very fast, so this is too slow.

## 4. Optimal Approach (step by step)

### The simple idea

Use Bellman-Ford style rounds. In each round, we allow one more flight. Do `k+1` rounds because `k` stops means `k+1` flights. Important: in each round, use prices from the previous round only, so we don't accidentally take too many flights in one round.

### Real-life analogy

Think of travel passes. Round 1 means "can take 1 flight". Round 2 means "can take 2 flights total". You only upgrade your ticket using last round's options, so you don't cheat by taking extra flights in the same round.

### Step-by-step procedure

1. **Set distance array.** `dist[i]` = cheapest known price to reach city `i`. Set `dist[src]=0`, others to a very big value.
2. **Repeat `k+1` rounds.** Each round allows one more flight.
3. **Copy old distances.** Make `nextDist = dist.copy()`. We read from `dist` (previous round) and write to `nextDist`.
4. **Relax every flight.** For flight `u -> v` with price `w`, if `dist[u] + w < nextDist[v]`, update `nextDist[v]`.
5. **Replace distances.** Set `dist = nextDist` after the round.
6. **Return answer.** If `dist[dst]` is still very big, return `-1`; else return it.

### Small example: see data change

Example 1: `src=0, dst=3, k=1` (so 2 rounds)

| Round | Flights allowed | dist before round | Important updates | dist after round |
|-------|-----------------|-------------------|-------------------|------------------|
| start | 0 | `[0, INF, INF, INF]` | - | `[0, INF, INF, INF]` |
| 1 | 1 flight | `[0, INF, INF, INF]` | `0->1` gives 100 | `[0, 100, INF, INF]` |
| 2 | 2 flights | `[0, 100, INF, INF]` | `1->2` gives 200, `1->3` gives 700 | `[0, 100, 200, 700]` |

Answer is 700. The path `0->1->2->3` would need a 3rd flight, which is not allowed.

### Pseudo-code

```text
dist = [INF, INF, ..., INF]
dist[src] = 0

repeat k+1 times:
    nextDist = copy of dist
    for each flight (u, v, price):
        if dist[u] is not INF:
            nextDist[v] = min(nextDist[v], dist[u] + price)
    dist = nextDist

if dist[dst] is INF: return -1
return dist[dst]
```

### Why this is easy to remember

- **`k` stops = `k+1` flights = `k+1` rounds.**
- **Use a copy each round.** This enforces the flight limit.
- **Relax all flights in every round.** Simple and safe.
- **INF means unreachable so far.**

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

| Time | Space | Why in simple words |
|------|-------|---------------------|
| O((k+1) * E) | O(n) | We do `k+1` rounds, and each round checks all `E` flights. We keep one distance array of size `n`. |

## 7. Edge Cases & Common Mistakes

- **`src == dst`:** cost is 0.
- **`k == 0`:** only direct flights are allowed.
- **Forgetting copy array:** updating in place can use too many flights in one round.
- **Unreachable destination:** return `-1`.
- **Stops vs flights confusion:** `k` stops means `k+1` flights.
- **INF overflow:** use a large safe value like `1e9`, not integer max plus addition.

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

- `k` stops = `k+1` flights = `k+1` rounds.
- Copy distance array each round.
- Relax every flight using previous round distances.
- Return `-1` if destination still INF.
- This is Bellman-Ford with a flight limit.

## 10. Interview Tips

- Explain why the copy array is needed; this is the most common bug.
- Clearly say "stops vs flights".
- Mention Dijkstra is great for no stop limit, but this layered method handles the limit cleanly.
- Test with `k=0`, reachable, and unreachable cases.
