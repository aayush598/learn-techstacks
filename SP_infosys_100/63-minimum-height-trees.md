# 63. Minimum Height Trees

**Difficulty:** Medium | **Pattern:** Tree Centroid / Leaf Trimming | **One-line idea:** Keep removing outer leaf nodes layer by layer; the last 1 or 2 nodes are the best roots.

## 1. Problem (simple words)

You are given a tree with `n` nodes labeled `0` to `n-1`. A tree is connected and has no cycle (no loop).

If you pick one node as the root, the tree gets a height. Height means the longest path from that root down to a leaf (a node with only one connection in that rooted view). You need to find which root choices give the smallest height.

**Real-life example:** Imagine a group of cities connected like a tree. You want to place an emergency center so the farthest city is as close as possible. The best place is near the middle, not at an edge.

**What we need to return:** A list of all node labels that can be roots of minimum height trees.

**Input/constraints in plain words:**
- `n` is the number of nodes.
- `edges` has `n-1` connections.
- The graph is always a valid tree.
- `n` can be up to 20,000.

## 2. Sample Input / Output

### Example 1
```
Input:  n = 4, edges = [[1,0],[1,2],[1,3]]
Output: [1]
```
**Explanation:** If root is 1, height is 1. If root is 0,2, or 3, height becomes 2.

### Example 2
```
Input:  n = 6, edges = [[3,0],[3,1],[3,2],[3,4],[5,4]]
Output: [3,4]
```
**Explanation:** Roots 3 and 4 give minimum height. Other roots make the tree taller.

## 3. Brute Force Idea

Try every node as root. For each root, run BFS/DFS (ways to walk through a graph) to compute height. If we do this for all nodes, it takes around O(n^2). It works for small trees but is slower than needed.

## 4. Optimal Approach (step by step)

### The simple idea

Leaves are on the outside. The best root is in the center of the tree. So we remove leaves layer by layer, like peeling an onion. The last 1 or 2 nodes left are the centers.

### Real-life analogy

Think of trimming the outer dry leaves of a cabbage. You remove one outer layer at a time. What remains at the end is the core. That core is the best place to keep the tree balanced.

### Step-by-step procedure

1. **Handle tiny tree.** If `n <= 1`, answer is `[0]`.
2. **Build neighbor map and degree.** Degree means how many connections a node has. Make a list of neighbors for every node.
3. **Collect first leaves.** Any node with degree 1 is a leaf. Put all leaves in a queue (a line where first in comes out first).
4. **Trim layer by layer.** While remaining nodes are more than 2, remove the current leaf layer. For each removed leaf, reduce its neighbor's degree. If a neighbor becomes degree 1, it becomes a new leaf.
5. **Stop at center.** When 2 or fewer nodes remain, they cannot be trimmed further as outer layers.
6. **Return remaining nodes.** These 1 or 2 nodes are the minimum height tree roots.

### Small example: see data change

Example 2: `n=6, edges=[[3,0],[3,1],[3,2],[3,4],[5,4]]`

| Step | Current leaf layer | Action | Remaining nodes count | New leaves |
|------|---------------------|--------|-----------------------|------------|
| 0 | [0,1,2,5] | Initial leaves (degree 1) | 6 | - |
| 1 | [0,1,2,5] | Remove all 4 leaves | 2 | [3,4] become centers |
| 2 | - | Remaining <= 2, stop | 2 | Answer: [3,4] |

We removed outer nodes first. The middle nodes `[3,4]` stayed.

### Pseudo-code

```text
if n <= 1: return [0]

build graph and degree for each node
put all nodes with degree == 1 into queue
remaining = n

while remaining > 2:
    leafCount = size of queue
    remaining = remaining - leafCount
    repeat leafCount times:
        leaf = queue.pop()
        for neighbor in graph[leaf]:
            degree[neighbor] -= 1
            if degree[neighbor] == 1:
                queue.push(neighbor)

return all nodes still in queue
```

### Why this is easy to remember

- **Leaves are farthest out** -> remove them first.
- **Peel layer by layer** -> like onion peeling.
- **Tree center is answer** -> 1 or 2 nodes only.
- **Degree 1 means leaf** -> easy to detect.
- **Stop when remaining <= 2** -> center found.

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

| Type | Value | Simple reason |
|------|-------|---------------|
| Time | O(n) | Every node and edge is handled only a few times during trimming. |
| Space | O(n) | We store graph, degree array, and queue. |

## 7. Edge Cases & Common Mistakes

- **`n == 1`:** answer should be `[0]`.
- **Removing leaves without layer size:** you must remove one full layer at a time.
- **Expecting only one answer:** a tree can have 1 or 2 centers.
- **Forgetting to reduce remaining count:** the loop condition depends on it.
- **Treating as directed graph:** edges go both ways.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Tree Diameter** - longest path in a tree; centers lie in the middle of it.
- **Course Schedule / Topological Sort** - remove nodes with no incoming edges layer by layer.
- **Find Center of Star Graph** - center has most connections; simple special case.
- **Collect Coins in a Tree** - trim useless leaves before solving.
- **Minimum Fuel Cost to Report to Capital** - aggregate values from leaves upward.
- **Delete Leaves With a Given Value** - remove target leaves repeatedly.
- **Leaf-Similar Trees** - compare leaf sequences of two trees.
- **Count Subtrees With Conditions** - postorder checks from bottom to top.

## 9. Quick Revision Notes

- Minimum height roots are tree centers.
- Peel leaf layers until 1 or 2 nodes remain.
- Degree 1 means a leaf.
- A tree has at most two centers.
- This runs in O(n), better than trying every root.

## 10. Interview Tips

- Mention brute force O(n^2) first, then give O(n) trimming.
- Use the "peel the onion" analogy; it is easy to remember.
- Say clearly: "A tree can have 1 or 2 centroids."
- Explain why you process leaves in layers, not one by one.