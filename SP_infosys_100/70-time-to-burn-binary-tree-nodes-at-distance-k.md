# 70. Time to Burn Binary Tree / Nodes at Distance K

**Difficulty:** Medium | **Pattern:** Tree to graph + BFS | **One-line idea:** Convert parent links into an undirected graph, start BFS from the target node, and spread fire/distance level by level.

## 1. Problem (simple words)

This problem has two common forms with the same core trick.

- **Nodes at Distance K:** given a binary tree, a target node, and `k`, return all node values that are exactly `k` edges away from the target.
- **Time to Burn Binary Tree:** if a target node starts burning, fire spreads to left child, right child, and parent in 1 minute. Return the minimum time to burn the whole tree.

Input: `root`, `target` value (or node), and for distance form `k`.
Output: list of values at distance `k`, or total burn time.
Constraints: up to `10^4` or `10^5` nodes. Tree node values are often unique.

## 2. Sample Input / Output

Example 1 (Nodes at Distance K)
```
Input: root = [3,5,1,6,2,0,8,null,null,7,4], target = 5, k = 2
Output: [7,4,1]
Explanation: Nodes with value 7,4 are below 5; node 1 is up through parent path.
```

Example 2 (Burn Tree)
```
Input: root = [1,2,3,4,5,null,6,null,null,7,8], target = 5
Output: 3
Explanation: Fire spreads from 5 to 2,7,8, then to 1,4, then to 3,6. Total 3 minutes.
```

Example 3 (Distance K edge case)
```
Input: root = [1], target = 1, k = 3
Output: []
Explanation: No node is 3 edges away from the only node.
```

## 3. Brute Force Idea

For each node, compute distance from target by searching the tree path. That repeats work and parent movement is hard in a plain binary tree. Another brute force is to rebuild distances by repeated tree scans, which can become $O(n^2)$.

## 4. Optimal Approach (step by step)

Pattern: **build parent map + BFS from target**.

Intuition: in a tree you can go left and right easily, but not up. If we store each node's parent, movement becomes like an undirected graph with degree at most 3.

Steps:
1. BFS/DFS from root to build `parent` map and find the target node.
2. Start BFS from target. Keep a `visited` set.
3. For each level, expand to `left`, `right`, `parent`.
4. For distance K: when level == k, collect current queue values.
5. For burn time: count levels until queue becomes empty; answer is `levels - 1`.

Dry run on Example 2 (burn from 5):
- Minute 0: {5}
- Minute 1: {2,7,8}
- Minute 2: {1,4}
- Minute 3: {3,6}
- All visited, answer 3.

Pseudo-code:
```text
build parent map
q = [target], visited = {target}, dist = 0
while q:
  if dist == k: return values in q
  for node in q: push unvisited left,right,parent
  dist++
```

## 5. C++ Code

```cpp
#include <bits/stdc++.h>
using namespace std;

struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};

// Build binary tree from level-order list where -1 means missing node.
TreeNode* buildTree(const vector<int>& values) {
    if (values.empty() || values[0] == -1) return nullptr;
    TreeNode* root = new TreeNode(values[0]);
    queue<TreeNode*> q;
    q.push(root);
    size_t i = 1;
    while (!q.empty() && i < values.size()) {
        TreeNode* node = q.front();
        q.pop();
        if (i < values.size() && values[i] != -1) {
            node->left = new TreeNode(values[i]);
            q.push(node->left);
        }
        ++i;
        if (i < values.size() && values[i] != -1) {
            node->right = new TreeNode(values[i]);
            q.push(node->right);
        }
        ++i;
    }
    return root;
}

class Solution {
public:
    vector<int> distanceK(TreeNode* root, int targetVal, int k) {
        if (!root) return {};
        auto [parent, targetNode] = mapParentsAndFind(root, targetVal);
        if (!targetNode) return {};

        queue<TreeNode*> q;
        unordered_set<TreeNode*> visited;
        q.push(targetNode);
        visited.insert(targetNode);
        int dist = 0;

        while (!q.empty()) {
            int sz = (int)q.size();
            if (dist == k) {
                vector<int> ans;
                for (int i = 0; i < sz; ++i) {
                    ans.push_back(q.front()->val);
                    q.pop();
                }
                return ans;
            }
            for (int i = 0; i < sz; ++i) {
                TreeNode* node = q.front();
                q.pop();
                for (TreeNode* nei : {node->left, node->right, parent[node]}) {
                    if (nei && !visited.count(nei)) {
                        visited.insert(nei);
                        q.push(nei);
                    }
                }
            }
            ++dist;
        }
        return {};
    }

    int burnTime(TreeNode* root, int targetVal) {
        if (!root) return 0;
        auto [parent, targetNode] = mapParentsAndFind(root, targetVal);
        if (!targetNode) return 0;

        queue<TreeNode*> q;
        unordered_set<TreeNode*> visited;
        q.push(targetNode);
        visited.insert(targetNode);
        int minutes = -1;

        while (!q.empty()) {
            int sz = (int)q.size();
            ++minutes;
            for (int i = 0; i < sz; ++i) {
                TreeNode* node = q.front();
                q.pop();
                for (TreeNode* nei : {node->left, node->right, parent[node]}) {
                    if (nei && !visited.count(nei)) {
                        visited.insert(nei);
                        q.push(nei);
                    }
                }
            }
        }
        return minutes;
    }

private:
    pair<unordered_map<TreeNode*, TreeNode*>, TreeNode*>
    mapParentsAndFind(TreeNode* root, int targetVal) {
        unordered_map<TreeNode*, TreeNode*> parent;
        parent[root] = nullptr;
        TreeNode* targetNode = nullptr;
        queue<TreeNode*> q;
        q.push(root);
        while (!q.empty()) {
            TreeNode* node = q.front();
            q.pop();
            if (node->val == targetVal) targetNode = node;
            if (node->left) { parent[node->left] = node; q.push(node->left); }
            if (node->right) { parent[node->right] = node; q.push(node->right); }
        }
        return {parent, targetNode};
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

    TreeNode* root1 = buildTree({3, 5, 1, 6, 2, 0, 8, -1, -1, 7, 4});
    printVec(sol.distanceK(root1, 5, 2)); // [7,4,1] (order may vary)

    TreeNode* root2 = buildTree({1, 2, 3, 4, 5, -1, 6, -1, -1, 7, 8});
    cout << sol.burnTime(root2, 5) << "\n"; // 3

    TreeNode* root3 = buildTree({1});
    printVec(sol.distanceK(root3, 1, 3)); // []

    return 0;
}
```

## 6. Complexity

| Measure | Value | Reason |
|---|---:|---|
| Time | $O(n)$ | Build parent map once and BFS visits each node at most once. |
| Space | $O(n)$ | Parent map, visited set, and BFS queue. |

## 7. Edge Cases & Common Mistakes

- Target not found: return empty list or 0 depending on problem.
- `k == 0`: answer is `[target]`.
- Do not revisit nodes; without `visited`, BFS loops through parent.
- Tree may be skewed; recursion for parent map can be deep, BFS is safer.
- Burn time counts edges/minutes, not number of nodes.
- If node values are not unique, use node references, not values, in visited/parent maps.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **All Nodes Distance K in Binary Tree** - exactly this distance form - parent map + BFS.
- **Amount of Time for Binary Tree to Be Infected** - same as burn time - BFS levels from start.
- **Closest Leaf in a Binary Tree** - nearest leaf from target - parent map + BFS until leaf.
- **Shortest path in undirected graph** - same BFS idea - tree is a special graph.
- **Binary Tree Level Order Traversal** - BFS levels - same queue-by-level pattern.
- **Reverse the problem: nodes within distance k** - collect all levels <= k - stop BFS after k.
- **Graph with cycles** - same traversal but visited is mandatory - generalization.
- **Find distance between two nodes in tree** - BFS from one node to another - parent links help.
- **Rotting Oranges** - multi-source BFS spread over time - similar time-level spreading.
- **Escape fire in grid** - BFS with obstacles/time - related spread simulation.

## 9. Quick Revision Notes

- Tree has no parent pointer; build one with a map.
- Treat as undirected graph: left, right, parent.
- BFS level by level gives distance/time.
- Use `visited` to avoid cycles.
- Distance K: answer is queue at level k.
- Burn time: answer is number of BFS levels minus 1.

## 10. Interview Tips

- Say the key insight first: "I need parent pointers, so I'll convert to an undirected graph view."
- Clarify whether target is value or node reference.
- Mention visited set; missing it is a common bug.
- Explain burn time as BFS levels/minutes clearly.
