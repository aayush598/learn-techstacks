# 63. Minimum Height Trees

**Difficulty:** Medium | **Pattern:** Tree Centroid / Topological Leaf Trimming | **One-line idea:** Repeatedly remove leaf nodes; the last 1 or 2 nodes left are the roots of minimum height trees.

## 1. Problem (simple words)
You are given a tree with `n` nodes labeled `0` to `n-1` and `n-1` undirected edges. A tree has no cycle and is connected.

If you choose any node as root, the tree gets some height (longest path from root down to a leaf). Return all root labels that give minimum height.

**Input:** `n`, `edges`.  
**Output:** list of root labels with minimum height trees.  
**Constraints:** `1 <= n <= 2 * 10^4`, edges form a valid tree.

## 2. Sample Input / Output

### Example 1
```
Input:  n = 4, edges = [[1,0],[1,2],[1,3]]
Output: [1]
```
**Explanation:** If root is 1, height is 1. If root is 0,2, or 3, height becomes 2. So answer is [1].

### Example 2
```
Input:  n = 6, edges = [[3,0],[3,1],[3,2],[3,4],[5,4]]
Output: [3,4]
```
**Explanation:** Trees rooted at 3 or 4 have minimum height 2. Other roots give larger height.

## 3. Brute Force Idea
Try every node as root. For each root, run BFS/DFS to compute tree height. Each BFS is O(n), and doing it for all nodes is O(n^2), which may pass for small n but is not ideal. Better is to find tree centers directly.

## 4. Optimal Approach (step by step)
**Pattern:** Trim leaves layer by layer (topological-like BFS).

**Intuition:** Leaves are farthest from the center. Removing outer leaves moves us toward the middle. The center of a tree gives minimum height. A tree has either 1 center or 2 centers.

**Why it works:** Minimum height root lies at the middle of the longest path in the tree. Removing all current leaves repeatedly shrinks the tree from outside. The remaining 1 or 2 nodes are the centroids.

**Dry run (Example 2):**
| Round | Current leaves | Remaining nodes |
|-------|----------------|-----------------|
| 0 | [0,1,2,5] | [3,4] |
| 1 | stop, size <= 2 | answer [3,4] |

**Steps:**
- Handle `n <= 1`.
- Build adjacency list and degree array.
- Push all nodes with degree 1 (leaves) into queue.
- While remaining nodes > 2: remove current leaf layer, reduce neighbors' degrees, add new leaves.
- Remaining nodes are answer.

## 5. C++ Code
```cpp
#include <bits/stdc++.h>
using namespace std;

class Solution {
public:
    vector<int> findMinHeightTrees(int n, const vector<vector<int>>& edges) {
        if (n <= 1) return {0};

        vector<vector<int>> graph(n);
        vector<int> degree(n, 0);
        for (const auto& e : edges) {
            int a = e[0], b = e[1];
            graph[a].push_back(b);
            graph[b].push_back(a);
            degree[a]++;
            degree[b]++;
        }

        queue<int> leaves;
        for (int i = 0; i < n; ++i) {
            if (degree[i] == 1) leaves.push(i);
        }

        int remaining = n;
        while (remaining > 2) {
            int leafCount = (int)leaves.size();
            remaining -= leafCount;
            for (int i = 0; i < leafCount; ++i) {
                int leaf = leaves.front();
                leaves.pop();
                for (int neighbor : graph[leaf]) {
                    degree[neighbor]--;
                    if (degree[neighbor] == 1) {
                        leaves.push(neighbor);
                    }
                }
            }
        }

        vector<int> result;
        while (!leaves.empty()) {
            result.push_back(leaves.front());
            leaves.pop();
        }
        return result;
    }
};

void printVec(const vector<int>& v) {
    cout << "[";
    for (size_t i = 0; i < v.size(); ++i) {
        cout << v[i];
        if (i + 1 < v.size()) cout << ",";
    }
    cout << "]\n";
}

int main() {
    Solution sol;

    printVec(sol.findMinHeightTrees(4, {{1, 0}, {1, 2}, {1, 3}})); // [1]
    printVec(sol.findMinHeightTrees(6, {{3, 0}, {3, 1}, {3, 2}, {3, 4}, {5, 4}})); // [3,4] or [4,3]

    return 0;
}
```

## 6. Complexity

| Type | Value | Reason |
|------|-------|--------|
| Time | O(n) | Each node and edge is processed a constant number of times during leaf trimming. |
| Space | O(n) | Adjacency list, degree array, and queue store tree nodes. |

## 7. Edge Cases & Common Mistakes
- `n == 1`, `edges == []` should return `[0]`.
- Do not remove leaves one by one without layer count; you must trim by layers.
- A tree can have 2 centers, not just 1.
- Forgetting to decrease `remaining` by current leaf layer size.
- Building directed tree is unnecessary; input is undirected.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Tree Diameter** - longest path in tree - two BFS/DFS or tree DP.
- **Course Schedule** - remove nodes with indegree 0 - topological sort by trimming.
- **Longest Path in DAG** - longest path with directions - topo sort + DP.
- **Find Center of Star Graph** - center connected to all - simple degree/count check.
- **Collect Coins in a Tree** - collect all coins with minimum edges - trim leaves without coins, then trim distance-2.
- **Minimum Fuel Cost to Report to Capital** - tree traversal with capacity - DFS aggregation.
- **Count Subtrees With Max Distance Between Cities** - distance constraints in subtree - tree bitmask/DFS.
- **Leaf-Similar Trees** - compare leaf value sequence - DFS collecting leaves.
- **Delete Leaves With a Given Value** - repeatedly remove target leaves - postorder DFS, bottom-up cleanup.

## 9. Quick Revision Notes
- Minimum height tree roots are tree centroids.
- Trim leaf layers until 1 or 2 nodes remain.
- Tree has at most two centroids.
- This is similar to topological trimming, but on undirected tree using degrees.
- Layer trimming gives O(n).

## 10. Interview Tips
- Mention brute force O(n^2) first, then optimize to O(n).
- Explain the "peel onion" intuition clearly.
- State the 1-or-2-centers fact.
- Time budget: 3 min intuition, 8 min code, 2 min edge cases.
