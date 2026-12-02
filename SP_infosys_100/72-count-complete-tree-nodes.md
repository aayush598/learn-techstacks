# 72. Count Complete Tree Nodes

**Difficulty:** Easy/Medium | **Pattern:** Binary search on tree height | **One-line idea:** Use complete-tree height properties to skip full subtrees that are perfect.

## 1. Problem (simple words)

You are given the root of a **complete binary tree**. Every level is fully filled except possibly the last, filled left to right. Count how many nodes are in the tree.

Input: `root`. Output: integer node count.
Constraints: up to `5 * 10^4` nodes.

## 2. Sample Input / Output

Example 1
```
Input: root = [1,2,3,4,5,6]
Output: 6
```

Example 2
```
Input: root = []
Output: 0
```

Example 3
```
Input: root = [1,2,3,4,5,6,7,8]
Output: 8
```

## 3. Brute Force Idea

Traverse all nodes with DFS/BFS and count. $O(n)$ time, but ignores complete-tree property.

## 4. Optimal Approach (step by step)

Pattern: **height check / divide and conquer**.

- Compute `lh` by going leftmost, `rh` by going rightmost.
- If `lh == rh`, subtree is perfect: count = `2^lh - 1`.
- Else `1 + count(left) + count(right)`.

Why: perfect subtrees can be counted by formula; only boundary explored.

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
    int countNodes(TreeNode* root) {
        if (!root) return 0;
        int lh = leftHeight(root);
        int rh = rightHeight(root);
        if (lh == rh) return (1 << lh) - 1; // 2^lh - 1
        return 1 + countNodes(root->left) + countNodes(root->right);
    }

private:
    int leftHeight(TreeNode* node) {
        int h = 0;
        while (node) { h++; node = node->left; }
        return h;
    }
    int rightHeight(TreeNode* node) {
        int h = 0;
        while (node) { h++; node = node->right; }
        return h;
    }
};

int main() {
    Solution sol;
    cout << sol.countNodes(buildTree({1,2,3,4,5,6})) << "\n"; // 6
    cout << sol.countNodes(buildTree({})) << "\n"; // 0
    cout << sol.countNodes(buildTree({1,2,3,4,5,6,7,8})) << "\n"; // 8
    return 0;
}
```

## 6. Complexity

| Measure | Value | Reason |
|---|---:|---|
| Time | $O((\log n)^2)$ | Height checks are $O(\log n)$, done on $O(\log n)$ nodes. |
| Space | $O(\log n)$ | Recursion depth is height. |

## 7. Edge Cases & Common Mistakes
- Empty tree returns 0.
- Perfect complete tree returns formula immediately.
- Height counting must be consistent on both sides.
- Do not confuse complete with perfect/full.
- Off-by-one in `2^h - 1`.

## 8. Pattern Family / Variations
- Check if Binary Tree is Complete
- Count nodes in perfect binary tree
- Find last node in complete binary tree
- Binary Search on Answer in Tree/Array
- Maximum Depth of Binary Tree

## 9. Quick Revision Notes
- Complete tree: last level filled left to right.
- `lh == rh` => perfect subtree: `2^h - 1`.
- Else `1 + left + right`.
- Time $O((\log n)^2)$.

## 10. Interview Tips
- Mention $O(n)$ DFS first, then optimize by complete-tree property.
- Clarify complete vs perfect.
- Explain formula applies only when heights match.
