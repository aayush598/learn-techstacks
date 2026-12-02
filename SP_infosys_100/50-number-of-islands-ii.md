# 50. Number of Islands II (DSU)

**Difficulty:** Hard | **Pattern:** Disjoint Set Union (Union-Find) | **One-line idea:** Add land one cell at a time and use DSU to merge with already-land neighbors, updating the island count.

## 1. Problem (simple words)

You have an `m x n` grid that starts as all water. You are given positions `(r, c)` that turn
into land one by one. After each new land cell, report how many separate islands exist.

Two land cells belong to the same island if they share an edge (up/down/left/right).

Input: `m`, `n`, and `positions`, a list of `[r, c]`.
Output: a list with the number of islands after each addition.
Constraints: up to about 10^4 positions; grid can be large, so do not allocate huge arrays
when not needed. Duplicates in `positions` are possible.

## 2. Sample Input / Output

Example 1
```
Input: m=3, n=3, positions=[[0,0],[0,1],[1,2],[2,1]]
Output: [1,1,2,3]
Explanation: Each step: (0,0)=1; (0,1) joins it=1; (1,2) new=2; (2,1) new=3.
```

Example 2
```
Input: m=3, n=3, positions=[[0,0],[0,1],[1,1],[2,2]]
Output: [1,1,1,2]
Explanation: (1,1) joins (0,0) and (0,1) into one island; (2,2) is separate => 2.
```

Example 3
```
Input: m=2, n=2, positions=[[0,0],[0,0]]
Output: [1,1]
Explanation: The second addition is a duplicate; the island count does not change.
```

## 3. Brute Force Idea

After each addition, run BFS/DFS over the whole grid to count islands. That is
O(P * m * n) where P is the number of additions, far too slow for big grids.

## 4. Optimal Approach (step by step)

Pattern: **Union-Find (Disjoint Set Union).** Each land cell is a set; merging neighbors
combines islands.

Why it works: adding one land cell can only:
- create a new island (+1), then
- merge with up to 4 land neighbors (-1 for each successful union).
So `count = count + 1 - (number of successful merges)`.

Dry run on sample 1 (3x3):
- Add (0,0): count 1. Output 1.
- Add (0,1): new +1=2; neighbor (0,0) is land, union succeeds => 1. Output 1.
- Add (1,2): +1=2; no land neighbors => 2. Output 2.
- Add (2,1): +1=3; neighbors (1,1) water, (2,2) water, (2,0) water => 3. Output 3.

Steps:
1. Map each cell to an index `r*n + c`; keep a parent array sized `m*n` (or a dict).
2. Keep a `land` boolean set/array to know which cells are land.
3. For each position:
   - if already land, just append current count.
   - else mark land, `count += 1`.
   - for each of 4 neighbors: if in grid and land, union. Each successful union does
     `count -= 1`.
   - append count.
4. Union returns True only if the two roots were different.

Pseudo-code:
```
for (r,c) in positions:
    if land[r][c]: ans.append(count); continue
    land[r][c] = True; count += 1
    for neighbor land: if union(id, nid): count -= 1
    ans.append(count)
```

## 5. C++ Code

```cpp
#include <iostream>
#include <vector>
#include <numeric>

using namespace std;

struct DSU {
    vector<int> parent, rnk;
    DSU(int n) : parent(n), rnk(n, 0) {
        iota(parent.begin(), parent.end(), 0);
    }
    int find(int x) {
        while (parent[x] != x) {
            parent[x] = parent[parent[x]]; // path compression
            x = parent[x];
        }
        return x;
    }
    bool unite(int a, int b) {
        int ra = find(a), rb = find(b);
        if (ra == rb) return false;
        if (rnk[ra] < rnk[rb]) swap(ra, rb);
        parent[rb] = ra;
        if (rnk[ra] == rnk[rb]) rnk[ra]++;
        return true;
    }
};

vector<int> numIslands2(int m, int n, const vector<vector<int>>& positions) {
    DSU dsu(m * n);
    vector<char> land(m * n, 0);
    vector<int> ans;
    ans.reserve(positions.size());
    int count = 0;
    int dirs[4][2] = {{1,0},{-1,0},{0,1},{0,-1}};

    for (const auto& p : positions) {
        int r = p[0], c = p[1];
        int idx = r * n + c;
        if (land[idx]) {
            ans.push_back(count);
            continue;
        }
        land[idx] = 1;
        count++;
        for (auto& d : dirs) {
            int nr = r + d[0], nc = c + d[1];
            if (nr >= 0 && nr < m && nc >= 0 && nc < n && land[nr * n + nc]) {
                if (dsu.unite(idx, nr * n + nc)) count--;
            }
        }
        ans.push_back(count);
    }
    return ans;
}

void printVec(const vector<int>& v) {
    cout << "[";
    for (size_t i = 0; i < v.size(); ++i) {
        cout << v[i];
        if (i + 1 < v.size()) cout << ",";
    }
    cout << "]\n";
}

int main() {
    printVec(numIslands2(3, 3, {{0,0},{0,1},{1,2},{2,1}}));
    printVec(numIslands2(3, 3, {{0,0},{0,1},{1,1},{2,2}}));
    printVec(numIslands2(2, 2, {{0,0},{0,0}}));
    return 0;
}
```

Output:
```
[1,1,2,3]
[1,1,1,2]
[1,1]
```

## 6. Complexity

| Time | Space | Reason |
|------|-------|--------|
| O(P * alpha(mn)) | O(mn) | Nearly O(1) per union/find with path compression and rank; one pass over positions. |

## 7. Edge Cases & Common Mistakes

- Duplicate positions: check `land[idx]` first and do not increase the count again.
- Bounds check before using a neighbor.
- Only merge with neighbors that are already land.
- Remember to `count -= 1` only on a **successful** union, not on same-set finds.
- 0-indexed vs 1-indexed rows/cols: be consistent.
- Large `m*n` may need a hash-map-based parent if memory is tight.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Number of Islands I (static grid)** - count once - BFS/DFS or DSU over all land.
- **Number of Provinces** - undirected friend groups - DSU after union all edges.
- **Redundant Connection** - find the edge that creates a cycle - union until one edge fails.
- **Accounts Merge** - merge by shared email - DSU on emails, then group.
- **Making A Large Island** - flip one 0 to 1 to maximize island - DSU on existing land, then test each 0.
- **Reverse the problem: remove land one by one** - hard forward, easy reversed - process additions in reverse and add land.
- **Kruskal MST** - sort edges and union - DSU is the core.
- **Detect cycle in undirected graph** - union edges, cycle if union fails.
- **Dynamic connectivity queries** - only add edges - exactly DSU's strength.

## 9. Quick Revision Notes

- Adding land: `count += 1`, then `count -= 1` per successful neighbor union.
- `union` returns True only when roots differ.
- Duplicate cell: skip and reuse current count.
- Path compression: point nodes to grandparent while walking up.
- DSU is for merging sets, not for shortest paths.

## 10. Interview Tips

- Write a clean DSU class first; reuse it for many problems.
- Explain the +1 for new land and -1 per merge; that is the whole insight.
- Mention rank/size to keep trees shallow.
- Time budget: about 20-25 minutes; DSU is short once memorized.
