# 59. Find the City with Smallest Number of Neighbors (Floyd-Warshall)

## 1. Problem (simple words)

There are `n` cities connected by weighted two-way roads. You are given a `distanceThreshold`.

For each city, count how many other cities it can reach with shortest path distance `<= distanceThreshold`.

Return the city with the smallest reachable count. If there is a tie, return the city with the greatest number.

**Real-life example:** You want to live in a city that is not too connected to many nearby cities within a travel limit. Among cities with few reachable neighbors, pick the one with larger city number as the rule says.

**What we need to return:** The city number.

**Input/constraints in plain words:**
- `n` cities, edges `[from, to, weight]`.
- Roads are bidirectional.
- `distanceThreshold` is the max allowed shortest distance.
- `n` is small (usually <= 100), so all-pairs shortest path is possible.

## 2. Sample Input / Output

Example 1
```
Input:  n = 4,
        edges = [[0,1,3],[1,2,1],[1,3,4],[2,3,1]],
        distanceThreshold = 4
Output: 3
```
Explanation: Reachable within 4: city 0->{1,2}, city 1->{0,2,3}, city 2->{0,1,3}, city 3->{1,2}. Cities 0 and 3 have count 2, return larger number 3.

Example 2
```
Input:  n = 5,
        edges = [[0,1,2],[0,4,8],[1,2,3],[1,4,2],[2,3,1],[3,4,1]],
        distanceThreshold = 2
Output: 0
```
Explanation: City 0 can reach only city 1 within distance 2, which is the smallest count.

## 3. Brute Force Idea

From each city, run Dijkstra or BFS-like shortest path for weighted graph to all other cities, count reachable ones. Since `n` is small, this can work. Another brute force is trying all paths, which is bad. Floyd-Warshall is clean because it gives all-pairs distances in one go.

## 4. Optimal Approach (step by step)

### The simple idea
Use **Floyd-Warshall** algorithm. It finds shortest distance between every pair of cities by trying every city as a middle point. After that, count neighbors within threshold for each city.

### Real-life analogy
Imagine checking travel time between all city pairs. You ask: "Is it faster to go from A to B directly, or go A -> K -> B through city K?" You try all possible middle cities K.

### Step-by-step procedure
1. **Create distance matrix.** `dist[i][j] = INF` (very big number) if no direct road, `0` if same city.
2. **Fill direct roads.** For each edge, set both directions.
3. **Run Floyd-Warshall.** For each middle city `k`, and each pair `(i,j)`, if `i->k` and `k->j` are possible, try `dist[i][k] + dist[k][j]`.
4. **Count reachable cities.** For each city `i`, count how many `j != i` have `dist[i][j] <= distanceThreshold`.
5. **Pick answer.** Choose city with smallest count. If tie, choose larger city number.

### Small example: see data change

Example 1, after Floyd-Warshall:

| City | Reachable within 4 | Count |
|------|--------------------|-------|
| 0 | 1,2 | 2 |
| 1 | 0,2,3 | 3 |
| 2 | 0,1,3 | 3 |
| 3 | 1,2 | 2 |

Counts: city 0 has 2, city 3 has 2. Tie -> pick larger number = `3`.

### Pseudo-code
```text
dist = INF matrix, dist[i][i]=0
fill dist with edge weights

for k from 0 to n-1:
    for i from 0 to n-1:
        for j from 0 to n-1:
            if dist[i][k] + dist[k][j] < dist[i][j]:
                dist[i][j] = dist[i][k] + dist[k][j]

ansCity = -1, minCount = very large
for i from 0 to n-1:
    count reachable cities within threshold
    if count < minCount or (count == minCount and i > ansCity):
        update answer

return ansCity
```

### Why this is easy to remember
- **All-pairs means every city to every city.** Floyd-Warshall fits perfectly.
- **Try middle city k.** That's the core triple loop.
- **Then just count.** The second part is simple.
- **Tie rule matters.** Pick greater city index.

## 5. C++ Code
```cpp
#include <iostream>
#include <vector>
#include <algorithm>

using namespace std;

int findTheCity(int n, const vector<vector<int>>& edges, int distanceThreshold) {
    const int INF = 1e9;
    vector<vector<int>> dist(n, vector<int>(n, INF));
    for (int i = 0; i < n; ++i) dist[i][i] = 0;

    for (const auto& e : edges) {
        int u = e[0], v = e[1], w = e[2];
        if (w < dist[u][v]) {
            dist[u][v] = w;
            dist[v][u] = w;
        }
    }

    for (int k = 0; k < n; ++k) {
        for (int i = 0; i < n; ++i) {
            if (dist[i][k] == INF) continue;
            for (int j = 0; j < n; ++j) {
                if (dist[k][j] == INF) continue;
                int nd = dist[i][k] + dist[k][j];
                if (nd < dist[i][j]) dist[i][j] = nd;
            }
        }
    }

    int ansCity = -1;
    int minCount = n + 1;
    for (int i = 0; i < n; ++i) {
        int count = 0;
        for (int j = 0; j < n; ++j) {
            if (i != j && dist[i][j] <= distanceThreshold) count++;
        }
        if (count < minCount || (count == minCount && i > ansCity)) {
            minCount = count;
            ansCity = i;
        }
    }
    return ansCity;
}

int main() {
    cout << findTheCity(4, {{0,1,3},{1,2,1},{1,3,4},{2,3,1}}, 4) << "\n"; // 3
    cout << findTheCity(5, {{0,1,2},{0,4,8},{1,2,3},{1,4,2},{2,3,1},{3,4,1}}, 2) << "\n"; // 0
    return 0;
}
```

## 6. Complexity

| Time | Space | Why |
|------|-------|-----|
| `O(n^3)` | `O(n^2)` | Three nested loops over cities for Floyd-Warshall. Distance matrix stores all pairs. |

For `n <= 100`, `n^3` is one million, which is fast enough.

## 7. Edge Cases & Common Mistakes

- **INF overflow:** use large value but avoid `INF+INF` overflow in some languages; check before adding.
- **Wrong loop order:** Floyd-Warshall must be `k, i, j`.
- **Tie rule:** if same count, return greater city number.
- **Duplicate edges:** keep the smallest weight.
- **Disconnected cities:** distance stays INF, so not counted.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Network Delay Time** - shortest time from one source to all - Dijkstra from single source.
- **Floyd-Warshall basic** - all-pairs shortest path output - same triple loop, return matrix.
- **Shortest Path with Alternating Edges** - edge constraints - BFS/Dijkstra on state graph.
- **Minimum Cost to Convert String** - transform costs between chars - Floyd-Warshall on 26 letters.
- **Evaluate Division** - ratios as graph paths - Floyd-Warshall or BFS with multiplication.
- **Reachable Nodes in Subdivided Graph** - count reachable nodes within moves - Dijkstra from source.
- **Path with Maximum Probability** - maximize product probability - modified Dijkstra/Bellman-Ford.
- **Cheapest Flights Within K Stops** - limit intermediate edges - Bellman-Ford or Dijkstra with stops state.
- **Transitive Closure of a Graph** - can reach or not - Floyd-Warshall on boolean reachability.

## 9. Quick Revision Notes

- Floyd-Warshall: `k` middle, then `i`, then `j`.
- Use for all-pairs shortest paths when `n` is small.
- After distances, count cities within threshold.
- Tie-break: smaller count, then larger city index.
- Check for INF before adding distances.

## 10. Interview Tips

- Mention why Floyd-Warshall is okay: small `n`.
- Say the loop order out loud; it's a common mistake.
- Repeat the tie rule before final return.
- You can also mention Dijkstra from each node as alternative.
