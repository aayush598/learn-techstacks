# 50. Number of Islands II

## 1. Problem (simple words)

You start with a grid full of water. One by one, some cells become land. After each new land cell, you need to tell how many islands exist right now.

An island is a group of land cells connected up, down, left, or right. Diagonal does not count.

**Real-life example:** Imagine an empty sea map. You place small land tiles one at a time. Sometimes a new tile forms a new island, and sometimes it connects two islands into one. After each tile, you report the island count.

**What we need to return:** A list of island counts after each operation.

**Input/constraints in plain words:**
- `m, n`: grid size.
- `positions`: list of `[r, c]` cells that become land in order.
- A position can repeat; repeated position should not change the count.
- Grid can be large, and there can be many operations.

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

After every new land cell, scan the whole grid and count islands using BFS/DFS (graph search). This repeats a lot of work. If there are many positions, it becomes too slow.

## 4. Optimal Approach (step by step)

### The simple idea

Use DSU (Disjoint Set Union), also called Union-Find. It is a structure that keeps groups and can quickly merge two groups. Each land cell starts as its own island. When we add a land cell, we check its 4 neighbors. If a neighbor is already land, we union (merge) them. Each successful merge reduces island count by 1.

### Real-life analogy

Think of separate friend circles. A new person arrives and may know people from different circles. When circles connect through this person, they become one bigger circle. The number of circles goes down.

### Step-by-step procedure

1. **Make DSU for all cells.** Map cell `(r,c)` to id `r*n + c`.
2. **Keep a land marker.** A boolean/array tells whether a cell is already land.
3. **For each position, check duplicate.** If already land, append current count and continue.
4. **Mark new land.** Set land true and do `count += 1` because it starts as a new island.
5. **Check 4 neighbors.** For up/down/left/right, if neighbor is inside grid and is land, try to union.
6. **On successful union, decrease count.** `union` returns true only when two different islands merged, so do `count -= 1`.
7. **Append count.** Save the island count after this operation.

### Small example: see data change

Example 2: `m=3,n=3, positions=[[0,0],[0,1],[1,1],[2,2]]`

| Step | Add cell | Neighbor lands | Union result | Count change | Count after |
|------|----------|----------------|--------------|--------------|-------------|
| 1 | `(0,0)` | none | - | +1 | 1 |
| 2 | `(0,1)` | none adjacent land yet | no merge | +1 | 2? wait, check neighbors: (0,0) is left neighbor |
| 2b | `(0,1)` | `(0,0)` | merged | +1 then -1 | 1 |
| 3 | `(1,1)` | `(0,1),(0,0)` area | merges into same island | +1 then -1 | 1 |
| 4 | `(2,2)` | none | no merge | +1 | 2 |

Final output: `[1,1,1,2]`.

### Pseudo-code

```text
dsu = UnionFind(m*n)
land = false for all cells
count = 0
answer = []

for each (r, c) in positions:
    id = r*n + c
    if land[id]:
        answer.add(count)
        continue

    land[id] = true
    count += 1

    for each neighbor (nr, nc):
        if inside grid and land[nr*nc]:
            if dsu.union(id, neighborId):
                count -= 1

    answer.add(count)

return answer
```

### Why this is easy to remember

- **New land = +1 island.**
- **Merge with existing neighbor island = -1.**
- **DSU quickly knows if two cells are already in same island.**
- **Duplicate land changes nothing.**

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

| Time | Space | Why in simple words |
|------|-------|---------------------|
| O(P * alpha(mn)) | O(mn) | `P` is number of positions. DSU operations are almost constant time on average (`alpha` is very small). We store parent/rank/land arrays. |

## 7. Edge Cases & Common Mistakes

- **Duplicate position:** do not add land again; just report same count.
- **Out of grid neighbor:** always check bounds.
- **Merging same island:** `union` should return false and count must not change.
- **Forgetting to mark land before neighbor checks:** neighbors won't see it as land.
- **Using diagonal neighbors:** problem states 4 directions only.
- **Large grid memory:** if `m*n` is huge, a hash map based DSU may be needed.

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

- New land: `count++`.
- Successful merge with neighbor: `count--`.
- DSU `union` returns true only when roots differ.
- Check duplicate positions.
- Only 4 directions.

## 10. Interview Tips

- Explain DSU in simple words: "a system to merge groups quickly."
- Walk through a case where two islands merge into one.
- Mention duplicate position handling.
- Say why rescanning the whole grid after each add is too slow.
