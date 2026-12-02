# 51. Making A Large Island

**Difficulty:** Hard | **Pattern:** DSU + neighbor component sizes | **One-line idea:** Label every island with DSU and its size, then try flipping each 0 and sum the unique neighbor island sizes.

## 1. Problem (simple words)

You have an `n x n` grid of `0`s (water) and `1`s (land). You may change **at most one** `0`
into a `1`. Return the size of the largest island you can get.

An island is a group of `1`s connected up/down/left/right.

Input: `grid`, an `n x n` matrix.
Output: the maximum island size after flipping at most one `0`.
Constraints: `n` up to about 500, so `n^2` up to 250,000. Aim for near O(n^2).

## 2. Sample Input / Output

Example 1
```
Input: grid = [[1,0],[0,1]]
Output: 3
Explanation: Flip either 0; it connects the two 1s into one island of size 3.
```

Example 2
```
Input: grid = [[1,1],[1,0]]
Output: 4
Explanation: Flip the single 0 to join the island of size 3, giving 4.
```

Example 3
```
Input: grid = [[1,1],[1,1]]
Output: 4
Explanation: No 0 to flip; the whole grid is already one island.
```

## 3. Brute Force Idea

For every `0`, flip it, run BFS to measure the resulting largest island, then undo. Each BFS
is O(n^2), and there are O(n^2) zeros, so O(n^4) — far too slow.

## 4. Optimal Approach (step by step)

Pattern: **Union-Find to precompute island sizes, then a single scan over zeros.**

Why it works: flipping a `0` joins all distinct islands touching it. If we know each
neighbor's island size, the new size is `1 + sum of unique neighbor island sizes`. We do the
expensive connectivity work once.

Dry run on sample 1 (`[[1,0],[0,1]]`):
- Islands: cell (0,0) size 1, cell (1,1) size 1.
- Flip (0,1): neighbors (0,0) and (1,1), two distinct roots -> 1 + 1 + 1 = 3.
- Flip (1,0): same result 3. Answer 3.

Steps:
1. Build DSU over all cells; union each `1` with `1` neighbors.
2. Compute `size[root]` = number of cells in that island.
3. Track `best` = largest existing island size (covers grids with no zeros).
4. For each `0`:
   - collect roots of `1` neighbors into a set (dedupe!).
   - candidate = 1 + sum of `size[root]` for those roots.
   - update `best`.
5. Return `best`.

Pseudo-code:
```
union all adjacent 1s
size = count per root
best = max size (0 if none)
for each 0:
    roots = set(find(neighbor) for land neighbors)
    best = max(best, 1 + sum(size[r] for r in roots))
return best
```

## 5. C++ Code

```cpp
#include <iostream>
#include <vector>
#include <unordered_map>
#include <unordered_set>
#include <numeric>
#include <algorithm>

using namespace std;

struct DSU {
    vector<int> parent, rnk;
    DSU(int n) : parent(n), rnk(n, 0) { iota(parent.begin(), parent.end(), 0); }
    int find(int x) {
        while (parent[x] != x) {
            parent[x] = parent[parent[x]];
            x = parent[x];
        }
        return x;
    }
    void unite(int a, int b) {
        int ra = find(a), rb = find(b);
        if (ra == rb) return;
        if (rnk[ra] < rnk[rb]) swap(ra, rb);
        parent[rb] = ra;
        if (rnk[ra] == rnk[rb]) rnk[ra]++;
    }
};

int largestIsland(vector<vector<int>> grid) {
    int n = (int)grid.size();
    if (n == 0) return 0;
    DSU dsu(n * n);
    int dirs[4][2] = {{1,0},{-1,0},{0,1},{0,-1}};

    for (int r = 0; r < n; ++r) {
        for (int c = 0; c < n; ++c) {
            if (grid[r][c] == 1) {
                int idx = r * n + c;
                for (auto& d : dirs) {
                    int nr = r + d[0], nc = c + d[1];
                    if (nr >= 0 && nr < n && nc >= 0 && nc < n && grid[nr][nc] == 1) {
                        dsu.unite(idx, nr * n + nc);
                    }
                }
            }
        }
    }

    unordered_map<int, int> sz;
    for (int r = 0; r < n; ++r) {
        for (int c = 0; c < n; ++c) {
            if (grid[r][c] == 1) {
                int root = dsu.find(r * n + c);
                sz[root]++;
            }
        }
    }

    int best = 0;
    for (auto& kv : sz) best = max(best, kv.second);
    if (best == 0) return 1; // all water

    for (int r = 0; r < n; ++r) {
        for (int c = 0; c < n; ++c) {
            if (grid[r][c] == 0) {
                unordered_set<int> roots;
                for (auto& d : dirs) {
                    int nr = r + d[0], nc = c + d[1];
                    if (nr >= 0 && nr < n && nc >= 0 && nc < n && grid[nr][nc] == 1) {
                        roots.insert(dsu.find(nr * n + nc));
                    }
                }
                int candidate = 1;
                for (int root : roots) candidate += sz[root];
                best = max(best, candidate);
            }
        }
    }

    return best;
}

int main() {
    cout << largestIsland({{1,0},{0,1}}) << "\n";
    cout << largestIsland({{1,1},{1,0}}) << "\n";
    cout << largestIsland({{1,1},{1,1}}) << "\n";
    return 0;
}
```

Output:
```
3
4
4
```

## 6. Complexity

| Time | Space | Reason |
|------|-------|--------|
| O(n^2 * alpha) | O(n^2) | Each cell and neighbor edge processed a constant number of times. |

## 7. Edge Cases & Common Mistakes

- All water: flipping one cell gives size 1.
- All land: no zero to flip; answer is `n*n`.
- A zero touching the **same** island on two sides must count that island only once — use a set of roots.
- Do not forget `+1` for the flipped cell itself.
- Large grids: avoid recursion; DSU is iterative here.
- Bounds-check neighbors before indexing.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Number of Islands II** - add land over time - DSU updates a running count.
- **Max area of island** - no flip allowed - BFS/DFS or DSU max size.
- **Making a large island with K flips** - flip up to K zeros - harder; use multi-source or DP/graph tricks.
- **Reverse the problem: remove one land cell** - find the cell whose removal hurts most - count critical cells, related to articulation points.
- **Count islands after each query** - dynamic land additions - DSU per query.
- **Largest plus sign** - different shape connectivity - grid DP instead of DSU.
- **Surrounded regions** - flood fill from border - DFS/BFS.
- **Number of enclaves** - count land not connected to border - flood fill then count.
- **Union of rectangles** - component sizes with DSU - same merging idea.

## 9. Quick Revision Notes

- Precompute island sizes with DSU, then test zeros.
- Candidate size = 1 + sum of **unique** neighbor roots.
- Keep `best` from existing islands for the all-land case.
- Deduplicate roots with a set.
- `n^2` index = `r*n + c`.

## 10. Interview Tips

- Explain why we union first and scan zeros second — one expensive pass.
- Emphasize the duplicate-root trap; interviewers watch for it.
- Mention the all-1 and all-0 edge cases explicitly.
- Time budget: about 25 minutes.
