# 70. Time to Burn Binary Tree / Nodes at Distance K

**Difficulty:** Medium | **Pattern:** Tree to Graph + BFS | **One-line idea:** Add parent links so you can move up, then spread level by level from the target node.

## 1. Problem (simple words)

This problem has two common forms with the same core trick.

- **Nodes at Distance K:** start at a target node and find all nodes that are exactly `k` steps away.
- **Time to Burn Binary Tree:** fire starts at a target node. Every minute, fire spreads to left child, right child, and parent. Find total minutes to burn the whole tree.

In a normal binary tree, you can go left and right easily, but not up. The trick is to remember each node's parent.

**Real-life example:** Imagine fire in one room of a building. Fire can spread through connected doors to nearby rooms: left room, right room, and the room above. It spreads one step at a time.

**What we need to return:** Distance-K form returns a list of values. Burn-time form returns total minutes.

**Input/constraints in plain words:**
- `root` is the tree root.
- `target` is the start node value.
- `k` is used in distance-K form.
- Tree can have up to 10,000 or more nodes.

## 2. Sample Input / Output

### Example 1 (Nodes at Distance K)
```
Input: root = [3,5,1,6,2,0,8,null,null,7,4], target = 5, k = 2
Output: [7,4,1]
```
**Explanation:** From node 5, nodes at 2 steps away are 7,4 (downward) and 1 (upward through parent).

### Example 2 (Burn Tree)
```
Input: root = [1,2,3,4,5,null,6,null,null,7,8], target = 5
Output: 3
```
**Explanation:** Minute 0: {5}. Minute 1: {2,7,8}. Minute 2: {1,4}. Minute 3: {3,6}. Total 3 minutes.

### Example 3 (Distance K edge case)
```
Input: root = [1], target = 1, k = 3
Output: []
```
**Explanation:** There is no node 3 steps away.

## 3. Brute Force Idea

For each node, try to find distance from target by searching paths in the tree. But moving upward is hard without parent links. Repeated searches can become slow, around O(n^2).

## 4. Optimal Approach (step by step)

### The simple idea

First, walk the tree and store each node's parent. Now from any node, you can move in 3 directions: left, right, parent. Then do BFS (level by level search) from target. Each BFS level is one step/minute.

### Real-life analogy

In a normal map you can go down corridors, but you forgot where the stairs up are. So first you mark "stairs up" for every room. After that, finding all rooms at distance k is easy.

### Step-by-step procedure

1. **Build parent map.** Traverse tree from root. For every child, set `parent[child] = node`. Also find the target node.
2. **Start BFS from target.** Put target in queue and mark it visited.
3. **Move in 3 directions.** For current node, check left, right, and parent. If neighbor exists and not visited, add to queue.
4. **Track levels.** Each loop level is one distance step or one minute.
5. **Distance K answer.** When current level is `k`, values in queue are the answer.
6. **Burn time answer.** Keep counting levels until queue is empty. Answer is `levels - 1`.

### Small example: see data change

Example 2 (Burn Tree), target = 5

| Minute / Level | Nodes burning/spreading now | Newly reached nodes | Visited count grows |
|----------------|-----------------------------|---------------------|---------------------|
| 0 | [5] | start | {5} |
| 1 | [2,7,8] | parent 2, left 7, right 8 | {5,2,7,8} |
| 2 | [1,4] | from 2: parent 1, left 4 | {5,2,7,8,1,4} |
| 3 | [3,6] | from 1: right 3, from 4? no, 4 has no new; from 1 gives 3, from ? 6 comes from 3? check: 1->right is 3, 3->right is 6 | all nodes visited |

Total burn time = 3 minutes.

### Pseudo-code

```text
build parent map and find target node

queue = [target]
visited = {target}
level = 0

while queue not empty:
    if distance-k problem and level == k:
        return values in queue

    for each node in current level:
        for nei in [node.left, node.right, parent[node]]:
            if nei exists and nei not visited:
                visited.add(nei)
                queue.push(nei)
    level++

return level - 1   # for burn time
```

### Why this is easy to remember

- **Tree problem but need up movement** -> add parent map.
- **Now it is like graph BFS** -> left, right, parent.
- **Visited is required** -> avoid going back and forth.
- **Level by level** -> distance or minutes.
- **Distance K = stop at k. Burn time = count levels.**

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

| Type | Value | Simple reason |
|------|-------|---------------|
| Time | O(n) | We build parent map once and BFS visits each node at most once. |
| Space | O(n) | Parent map, visited set, and queue store nodes. |

## 7. Edge Cases & Common Mistakes

- **No visited set:** BFS will go back and forth forever.
- **Target not found:** return empty list or 0 based on problem.
- **`k == 0`:** answer should be `[target]`.
- **Counting burn time wrong:** burn time is levels/minutes, not node count.
- **Non-unique values:** use node pointers in maps/sets, not values.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **All Nodes Distance K in Binary Tree** - same distance-k form.
- **Amount of Time for Binary Tree to Be Infected** - same as burn time.
- **Closest Leaf in a Binary Tree** - BFS from target until a leaf is found.
- **Shortest Path in Undirected Graph** - same BFS idea.
- **Rotting Oranges** - multi-source BFS spread by minutes.
- **Walls and Gates** - BFS distance spread in grid.
- **Find Distance Between Two Nodes in Tree** - use parent links or LCA+BFS.
- **Nodes Within Distance K** - collect all levels from 0 to k.

## 9. Quick Revision Notes

- Binary tree has no parent pointer; create one.
- Move in 3 directions: left, right, parent.
- BFS level = 1 step or 1 minute.
- Always use visited.
- Distance K stops at level k; burn time counts levels.

## 10. Interview Tips

- Say the key idea first: "I need to move up, so I'll build a parent map."
- Clarify if target is a value or node reference.
- Mention the visited set; it's the most common bug.
- Explain burn time as BFS levels minus 1.