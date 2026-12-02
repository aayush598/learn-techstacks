# 67. Binary Tree Cameras

**Difficulty:** Hard | **Pattern:** Tree greedy (post-order DFS) | **One-line idea:** Place a camera at the parent of every uncovered leaf, working from the bottom up.

## 1. Problem (simple words)

You have a binary tree. You may put a camera on any node. A camera watches three places: the node itself, its parent, and its two children. Find the **minimum** number of cameras so that every node is watched.

Input: `root`, the root of a binary tree.
Output: an integer, the smallest number of cameras needed.
Constraints: up to `10^5` nodes. A camera covers only distance 1.

## 2. Sample Input / Output

Example 1
```
Input: root = [0,0,null,0,0]
Output: 1
Explanation: Put one camera on the left child of the root; it covers itself, the root, and both leaves.
```

Example 2
```
Input: root = [0]
Output: 1
Explanation: A single node must have a camera on itself.
```

Example 3
```
Input: root = [0,0,null,0,null,0,null,null,0]
Output: 2
Explanation: Cameras placed at selected internal nodes cover the whole chain.
```

## 3. Brute Force Idea

Try every subset of nodes as camera locations and check if all nodes are covered. There are `2^n` subsets, so this is exponential and impossible for large trees.

## 4. Optimal Approach (step by step)

Pattern: **greedy post-order DFS with three states**.

Intuition: covering a leaf from its parent is better than covering it from itself, because the parent may also cover other nodes. So process children first and push cameras upward.

Node states after DFS:
- `0` = not covered (needs camera).
- `1` = covered, no camera.
- `2` = has camera.

Rules:
1. If node is `None`, return `1` (treat missing child as covered).
2. `left = dfs(left)`, `right = dfs(right)`.
3. If `left == 0 or right == 0`: place camera here, `cameras += 1`, return `2`.
4. If `left == 2 or right == 2`: this node is covered, return `1`.
5. Otherwise return `0` (needs cover from parent).

After DFS, if root returns `0`, add one camera.

Dry run on Example 1 `[0,0,null,0,0]`:
- Left leaf and right leaf return `0`.
- Their parent sees `0`, places camera, returns `2`.
- Root sees child `2`, returns `1`.
- Root is covered, answer is `1`.

Pseudo-code:
```text
dfs(node):
  if node is None: return 1
  l, r = dfs(node.left), dfs(node.right)
  if l==0 or r==0: cameras++; return 2
  if l==2 or r==2: return 1
  return 0
res = dfs(root); if res == 0: res++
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
    int minCameraCover(TreeNode* root) {
        cameras = 0;
        if (dfs(root) == 0) cameras++; // root still needs cover
        return cameras;
    }

private:
    int cameras;

    // 0 = not covered, 1 = covered no camera, 2 = has camera
    int dfs(TreeNode* node) {
        if (!node) return 1; // null is treated as covered
        int left = dfs(node->left);
        int right = dfs(node->right);

        if (left == 0 || right == 0) {
            cameras++;
            return 2;
        }
        if (left == 2 || right == 2) {
            return 1;
        }
        return 0;
    }
};

int main() {
    Solution sol;

    cout << sol.minCameraCover(buildTree({0, 0, -1, 0, 0})) << "\n"; // 1
    cout << sol.minCameraCover(buildTree({0})) << "\n"; // 1
    cout << sol.minCameraCover(buildTree({0, 0, -1, 0, -1, 0, -1, -1, 0})) << "\n"; // 2

    return 0;
}
```

## 6. Complexity

| Measure | Value | Reason |
|---|---:|---|
| Time | $O(n)$ | Each node is visited once in post-order DFS. |
| Space | $O(h)$ | Recursion stack, where $h$ is tree height ($O(n)$ worst case). |

## 7. Edge Cases & Common Mistakes

- Single node: needs 1 camera.
- Missing children should be treated as covered, not as needing camera.
- Forgetting the root check: if root returns `0`, add one camera.
- Using pre-order instead of post-order breaks the greedy choice.
- Skewed tree (linked list shape) still works; recursion depth can be large.
- Do not place camera on leaf when parent can cover it.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **House Robber III** - cannot rob adjacent tree nodes - tree DP with take/skip states.
- **Minimum Vertex Cover in a Tree** - cover every edge with fewest nodes - similar bottom-up greedy/DP.
- **Distribute Coins in Binary Tree** - move coins along edges - post-order balance counting.
- **Binary Tree Cameras II / generalized coverage** - change coverage distance - needs different DP states.
- **Longest Univalue Path** - path length through nodes - post-order DFS with local/global answer.
- **Reverse the problem: maximum nodes covered by k cameras** - fixed budget - becomes harder selection/DP.
- **Dominating Set in general graph** - NP-hard - shows why tree structure matters here.
- **Minimum Path to Cover All Nodes (path version)** - linear structure - simpler greedy.
- **Delete Nodes and Return Forest** - post-order decisions at nodes - similar DFS pattern.
- **Binary Tree Postorder Traversal** - base traversal used by this solution - process children before node.

## 9. Quick Revision Notes

- Post-order DFS: children first, then decide for current node.
- Three states: `0` needs cover, `1` covered, `2` has camera.
- Child needs cover -> put camera here.
- Child has camera -> current is covered.
- If root still needs cover, add camera.
- Time $O(n)$, space $O(h)$.

## 10. Interview Tips

- Start by explaining why cameras should go on parents of leaves, not leaves.
- Clearly define the three states; most bugs come from unclear states.
- Walk through the small chain example to show the post-order decision.
- Mention recursion depth and that iterative DFS is possible if needed.
