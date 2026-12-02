# 51. Making A Large Island

## 1. Problem (simple words)

You are given a square grid. Each cell is either water (`0`) or land (`1`). Land cells that touch up, down, left, or right form an island.

You are allowed to change **at most one** water cell into land. After that one change, what is the biggest island you can get?

**Real-life example:** Imagine small islands in a sea. You can build one bridge-tile in water to connect nearby islands into one bigger island.

**What we need to return:** The size (number of land cells) of the largest island possible.

**Input/constraints in plain words:**
- `grid` is an `n x n` grid.
- Each cell is `0` (water) or `1` (land).
- You can flip at most one `0` to `1`.
- `n` can be up to 500, so we need a fast solution.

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

Try every water cell one by one. For each one, pretend it became land, then count the island size by searching the grid. After checking, undo it. This works, but it repeats the same counting again and again, so it becomes very slow for big grids.

## 4. Optimal Approach (step by step)

### The simple idea
First, give every island a name (an ID) and remember its size. Then check each water cell: if we flip it, which different islands around it would join? Add their sizes plus 1 for the flipped cell. This way we do the hard work once.

### Real-life analogy
Think of separate friend groups in a school. Each group already has a known size. An empty chair is between groups. If one new student sits there, they can connect all nearby different groups into one bigger group.

### Step-by-step procedure
1. **Give each land cell a group ID.** We use a helper structure called Union-Find (also called DSU, Disjoint Set Union). It quickly merges cells that belong to the same island.
2. **Merge neighboring land cells.** For every land cell, look up, down, left, right. If neighbor is land, merge them into the same group.
3. **Count size of every group.** For each land cell, find its root ID (the group's leader) and increase that group's size.
4. **Remember the best existing island.** This handles the case where there is no water to flip.
5. **Try flipping every water cell.** For a water cell, look at its 4 neighbors. If a neighbor is land, get its group root ID. Use a set (a collection that keeps only unique items) so the same island is not counted twice.
6. **Compute candidate size.** Candidate = `1 + sum of sizes of unique neighboring islands`. Update the best answer.
7. **Return the best answer.**

### Small example: see data change

Example 1: `[[1,0],[0,1]]`

| Step | Current cell | Neighbor island IDs (unique) | Sizes added | Candidate / Best |
|------|---------------|------------------------------|-------------|------------------|
| Build islands | (0,0) is land | ID A | size 1 | best existing = 1 |
| Build islands | (1,1) is land | ID B | size 1 | best existing = 1 |
| Try flip (0,1) | water | A, B | 1 + 1 + 1 | candidate 3, best 3 |
| Try flip (1,0) | water | B, A | 1 + 1 + 1 | candidate 3, best 3 |

Final answer is `3`.

### Pseudo-code
```text
make DSU for all cells
for each land cell:
    merge with land neighbors

count size of each island group
best = largest existing island size
if best == 0: return 1

for each water cell:
    roots = empty set
    for each neighbor:
        if neighbor is land: add its root to roots
    candidate = 1
    for each root in roots: candidate += size[root]
    best = max(best, candidate)

return best
```

### Why this is easy to remember
- **Label first, test later.** First know island sizes, then test flips.
- **Flip gives +1.** The flipped water cell itself becomes land.
- **Unique neighbors only.** A set prevents counting the same island twice.
- **Don't forget all-land grid.** The answer may already be the whole grid.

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

| Time | Space | Why |
|------|-------|-----|
| `O(n^2 * alpha(n^2))` | `O(n^2)` | We visit every cell and its neighbors a few times. DSU operations are almost constant. We store parent/size information for cells. |

`alpha` is a very slowly growing function from DSU; in plain words, DSU operations are almost instant.

## 7. Edge Cases & Common Mistakes

- **All water:** flipping one cell gives answer `1`.
- **All land:** there is no `0` to flip, answer is `n*n`.
- **Same island on two sides:** do not add the same island size twice. Use unique roots.
- **Forgot +1:** the flipped cell itself counts.
- **Out of grid:** always check neighbor is inside the grid before using it.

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

- Build island IDs and sizes first.
- For each `0`, answer candidate = `1 + sum(unique neighbor island sizes)`.
- Use a set for unique roots.
- Keep the maximum existing island size too.
- DSU is great for "merge groups" problems.

## 10. Interview Tips

- Say clearly: "I precompute island sizes so I don't recount."
- Mention the duplicate-neighbor bug; it is a common interview trap.
- Test with all-0, all-1, and the sample grid.
- Keep explanation simple: label groups, then try one flip.
