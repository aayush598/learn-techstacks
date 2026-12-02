# 67. Binary Tree Cameras

**Difficulty:** Hard | **Pattern:** Tree Greedy + Postorder DFS | **One-line idea:** Place cameras from bottom to top, putting a camera where a child is not covered.

## 1. Problem (simple words)

You have a binary tree. You can put a camera on any node. One camera can watch:

- the node itself,
- its parent,
- its left child,
- its right child.

You want every node to be watched. Find the smallest number of cameras needed.

**Real-life example:** Think of placing CCTV cameras in a building shaped like a tree. A camera in one room can see that room, the room above, and rooms directly below. You want full coverage with fewest cameras.

**What we need to return:** The minimum number of cameras.

**Input/constraints in plain words:**
- `root` is the tree root.
- Tree can have up to 100,000 nodes.
- Each camera covers distance 1 only.

## 2. Sample Input / Output

### Example 1
```
Input: root = [0,0,null,0,0]
Output: 1
```
**Explanation:** Put one camera on the middle node. It covers itself, root above, and two children below.

### Example 2
```
Input: root = [0]
Output: 1
```
**Explanation:** A single node needs one camera.

### Example 3
```
Input: root = [0,0,null,0,null,0,null,null,0]
Output: 2
```
**Explanation:** Two cameras are enough to cover the whole chain.

## 3. Brute Force Idea

Try every possible set of camera positions and check if all nodes are covered. There are `2^n` possible sets, which is way too many for large trees.

## 4. Optimal Approach (step by step)

### The simple idea

Go from bottom to top. A leaf (end node) should not get a camera if its parent can cover it. So when any child is not covered, put a camera on the current node. We use 3 states for each node: not covered, covered, or has camera.

### Real-life analogy

If a child room has no camera view, you place a camera in the parent's room. That camera covers the child room, the parent room, and may also help the grandparent room. This saves cameras.

### Step-by-step procedure

1. **Use postorder DFS.** Check children first, then decide for current node.
2. **Define 3 states.** Return `0` = not covered, `1` = covered but no camera, `2` = has camera.
3. **Null child is covered.** If node is null, return `1`. This prevents placing cameras on missing children.
4. **If any child is not covered, place camera.** If `left == 0` or `right == 0`, add 1 camera here and return `2`.
5. **If any child has camera, current is covered.** Return `1`.
6. **Otherwise current is not covered.** Return `0`, meaning parent should handle it.
7. **Check root at end.** If DFS returns `0` for root, root still needs cover, so add one camera.

### Small example: see data change

Example 1: `[0,0,null,0,0]`

| Step | Node | Left state | Right state | Decision | Cameras |
|------|------|------------|-------------|----------|---------|
| 1 | left leaf | 1 (null) | 1 (null) | not covered -> return 0 | 0 |
| 2 | right leaf | 1 (null) | 1 (null) | not covered -> return 0 | 0 |
| 3 | middle node | 0 | 0 | child not covered -> place camera, return 2 | 1 |
| 4 | root | 2 | 1 (null) | child has camera -> covered, return 1 | 1 |

Root is covered, so answer is `1`.

### Pseudo-code

```text
cameras = 0

function dfs(node):
    if node is null: return 1  # covered

    left = dfs(node.left)
    right = dfs(node.right)

    if left == 0 or right == 0:
        cameras += 1
        return 2  # place camera here

    if left == 2 or right == 2:
        return 1  # covered by child camera

    return 0  # not covered, parent should place camera

if dfs(root) == 0:
    cameras += 1
return cameras
```

### Why this is easy to remember

- **Bottom-up:** children decide parent needs.
- **Three states only:** 0 not covered, 1 covered, 2 camera.
- **Child needs help -> parent gets camera.**
- **Null is covered:** avoids useless cameras.
- **Root special case:** if root is still 0, add camera.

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

| Type | Value | Simple reason |
|------|-------|---------------|
| Time | O(n) | Each node is visited once. |
| Space | O(h) | DFS call stack. h is tree height. |

## 7. Edge Cases & Common Mistakes

- **Single node:** needs 1 camera.
- **Null treated as not covered:** wrong; treat null as covered.
- **Forgetting root check:** if root returns 0, add a camera.
- **Placing camera on leaf:** usually wasteful; parent is better.
- **Top-down greedy:** does not work well; use bottom-up.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **House Robber III** - tree DP with choose/skip states.
- **Minimum Vertex Cover in a Tree** - cover edges with fewest nodes.
- **Distribute Coins in Binary Tree** - postorder balance moves.
- **Delete Nodes and Return Forest** - bottom-up decisions on nodes.
- **Binary Tree Maximum Path Sum** - postorder DFS with state return.
- **Longest Univalue Path** - postorder path calculation.
- **Domination in General Graph** - much harder; tree makes greedy possible.
- **Monitor/guard placement problems** - same "cover with minimum picks" idea.

## 9. Quick Revision Notes

- Postorder DFS: decide after seeing children.
- States: 0 need cover, 1 covered, 2 camera.
- Child not covered => place camera at current.
- Child has camera => current covered.
- Root not covered => add one camera.

## 10. Interview Tips

- Explain why camera goes on parent of leaf, not leaf.
- Define the 3 states clearly before coding.
- Walk through a small example showing state returns.
- Mention the final root check; many people forget it.