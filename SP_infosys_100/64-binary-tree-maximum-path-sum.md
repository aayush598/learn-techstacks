# 64. Binary Tree Maximum Path Sum

**Difficulty:** Hard | **Pattern:** Tree DFS + Postorder DP | **One-line idea:** For each node, compute best path through it, but return to parent only the best single-side gain.

## 1. Problem (simple words)
You are given the root of a binary tree. A path is any sequence of nodes where each pair is connected by an edge. A node can appear in the path only once. The path does not need to pass through the root.

Return the maximum possible sum of node values along any path.

**Input:** root of binary tree.  
**Output:** maximum path sum integer.  
**Constraints:** number of nodes in `[1, 3*10^4]`, node values in `[-1000, 1000]`.

## 2. Sample Input / Output

### Example 1
```
Input:  root = [1,2,3]
Output: 6
```
**Explanation:** The best path is 2 -> 1 -> 3, sum = 6.

### Example 2
```
Input:  root = [-10,9,20,null,null,15,7]
Output: 42
```
**Explanation:** The best path is 15 -> 20 -> 7, sum = 42. It does not go through root -10.

## 3. Brute Force Idea
Consider every possible path in the tree and compute its sum. But paths can start/end anywhere and go up through parents. Enumerating all paths is complicated and expensive. A clean brute force is hard to implement correctly.

## 4. Optimal Approach (step by step)
**Pattern:** Postorder DFS (bottom-up).

**Intuition:** For each node, the best path passing through it can include left gain + node + right gain. But when returning to parent, path cannot split both ways, so return only node + max(left gain, right gain).

**Why it works:** Postorder gives best gains from children first. Negative gains should be ignored (take 0). Global answer tracks best "through node" path.

**Dry run (Example 2):**
| Node | left gain | right gain | through node | return to parent |
|------|-----------|------------|--------------|------------------|
| 15 | 0 | 0 | 15 | 15 |
| 7 | 0 | 0 | 7 | 7 |
| 20 | 15 | 7 | 42 | 35 |
| 9 | 0 | 0 | 9 | 9 |
| -10 | 9 | 35 | 34 | 25 |

Global maximum is 42.

**Steps:**
- DFS returns max gain starting at node going down one side.
- `left = max(0, dfs(node.left))`, `right = max(0, dfs(node.right))`.
- Update global `ans = max(ans, node.val + left + right)`.
- Return `node.val + max(left, right)`.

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
    int maxPathSum(TreeNode* root) {
        best = INT_MIN;
        dfs(root);
        return best;
    }

private:
    int best;

    int dfs(TreeNode* node) {
        if (!node) return 0;
        int leftGain = max(0, dfs(node->left));
        int rightGain = max(0, dfs(node->right));
        best = max(best, node->val + leftGain + rightGain);
        return node->val + max(leftGain, rightGain);
    }
};

int main() {
    Solution sol;

    TreeNode* root1 = buildTree({1, 2, 3});
    cout << sol.maxPathSum(root1) << "\n"; // 6

    TreeNode* root2 = buildTree({-10, 9, 20, -1, -1, 15, 7});
    cout << sol.maxPathSum(root2) << "\n"; // 42

    return 0;
}
```

## 6. Complexity

| Type | Value | Reason |
|------|-------|--------|
| Time | O(n) | Each node is visited once in DFS. |
| Space | O(h) | Recursion stack, where h is tree height (O(n) worst case skewed). |

## 7. Edge Cases & Common Mistakes
- All values can be negative; answer should be the least negative single node, not 0.
- Do not return `left + right + node.val` to parent; that makes an invalid path shape.
- Ignore negative child gains by taking `max(0, gain)`.
- Path can be a single node.
- Missing null checks in DFS causes errors.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Diameter of Binary Tree** - longest path by edges - DFS returns height, global uses left+right.
- **Path Sum III** - count paths with target sum - prefix sums + DFS.
- **Binary Tree Maximum Path Sum II (leaf-to-leaf)** - path must start/end at leaves - similar DFS but handle leaf cases carefully.
- **Longest Univalue Path** - same value along path - DFS returns length for same-value chain.
- **House Robber III** - cannot rob adjacent nodes - tree DP with rob/skip states.
- **Sum of Distances in Tree** - sum distances from each node - two DFS passes.
- **Maximum Sum BST in Binary Tree** - BST constraint inside binary tree - postorder validation + sum.
- **Binary Tree Cameras** - minimum cameras to monitor - greedy tree DP states.
- **Invert/Reverse perspective** - find minimum path sum - same DFS, track minimum and do not clamp to 0 if all negative logic changes.

## 9. Quick Revision Notes
- Tree path problems often use postorder DFS.
- Global answer can use both children; return value can use only one side.
- Clamp negative gains to 0 for maximum path sum (unless all-negative special handling needed; here node.val handles it).
- "Path can start anywhere" means do not force root.
- Diameter is the length version of this pattern.

## 10. Interview Tips
- Draw the split: through-node uses both sides, return uses one side.
- Mention negative values early.
- Explain why postorder is needed.
- Time budget: 5 min reasoning, 8 min code, 2 min edge cases.
