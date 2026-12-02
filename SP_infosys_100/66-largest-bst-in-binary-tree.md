# 66. Largest BST in Binary Tree

**Difficulty:** Hard | **Pattern:** Postorder Tree DP with Validation Info | **One-line idea:** For every node, get subtree info from children and check if current subtree forms a BST.

## 1. Problem (simple words)
You are given the root of a binary tree. This tree may or may not be a BST.

Find the size (number of nodes) of the largest subtree that is also a Binary Search Tree (BST).

A BST means: all values in left subtree are smaller than node, all values in right subtree are larger than node, and both subtrees are BSTs.

**Input:** root of binary tree.  
**Output:** size of largest BST subtree.  
**Constraints:** number of nodes in `[0, 10^4]`, node values can be integers (handle duplicates carefully; common variant assumes strict BST).

## 2. Sample Input / Output

### Example 1
```
Input:  root = [10,5,15,1,8,null,7]
Output: 3
```
**Explanation:** The subtree rooted at 5 is a BST: [5,1,8], size 3. The whole tree is not a BST because 7 is in right subtree of 10 but less than 10.

### Example 2
```
Input:  root = [4,2,7,2,3,5,null,2,null,null,null,null,null,1]
Output: 2
```
**Explanation:** A largest BST subtree in this tree has size 2.

## 3. Brute Force Idea
For every node, check whether its subtree is a valid BST. If yes, count nodes. Validating one subtree can take O(k), and doing for all nodes can be O(n^2). This is simple but slow for larger trees.

## 4. Optimal Approach (step by step)
**Pattern:** Postorder DFS returning subtree info.

**Intuition:** To know if current node forms BST, we need from left and right: whether they are BST, their min/max values, and their sizes. Postorder gives this bottom-up.

**Why it works:** Current subtree is BST if left and right are BST and `left.max < node.val < right.min`. Then size is `left.size + right.size + 1`. If not BST, return info that cannot be merged as BST, but keep global max.

**Dry run (Example 1):**
| Node | Left info | Right info | BST? | Size |
|------|-----------|------------|------|------|
| 1 | empty | empty | yes | 1 |
| 8 | empty | empty | yes | 1 |
| 5 | BST size1, max1 | BST size1, min8 | yes | 3 |
| 7 | empty | empty | yes | 1 |
| 15 | empty | BST size1, min7 | no (7 < 15) | - |
| 10 | BST size3 max8 | invalid | no | - |

Answer is 3.

**Steps:**
- DFS returns `(is_bst, size, min_val, max_val)`.
- Empty node: `(True, 0, +inf, -inf)`.
- Get left/right info. Check BST condition.
- If BST: update answer with total size, return merged min/max.
- If not: return `(False, 0, 0, 0)`.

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

struct Info {
    bool isBst;
    int size;
    int minVal;
    int maxVal;
};

class Solution {
public:
    int largestBstSubtree(TreeNode* root) {
        ans = 0;
        dfs(root);
        return ans;
    }

private:
    int ans;

    Info dfs(TreeNode* node) {
        if (!node) {
            return {true, 0, INT_MAX, INT_MIN};
        }

        Info left = dfs(node->left);
        Info right = dfs(node->right);

        if (left.isBst && right.isBst && left.maxVal < node->val && node->val < right.minVal) {
            int size = left.size + right.size + 1;
            ans = max(ans, size);
            int minVal = min(left.minVal, node->val);
            int maxVal = max(right.maxVal, node->val);
            return {true, size, minVal, maxVal};
        }

        return {false, 0, 0, 0};
    }
};

int main() {
    Solution sol;

    TreeNode* root1 = buildTree({10, 5, 15, 1, 8, -1, 7});
    cout << sol.largestBstSubtree(root1) << "\n"; // 3

    TreeNode* root2 = buildTree({4, 2, 7, 2, 3, 5, -1, 2, -1, -1, -1, -1, -1, 1});
    cout << sol.largestBstSubtree(root2) << "\n"; // 2

    return 0;
}
```

## 6. Complexity

| Type | Value | Reason |
|------|-------|--------|
| Time | O(n) | Each node is processed once in postorder DFS. |
| Space | O(h) | Recursion stack depends on tree height. |

## 7. Edge Cases & Common Mistakes
- Empty tree should return 0.
- Single node tree is a BST of size 1.
- Must check both BST validity and value range condition.
- Use strict `<` for classic BST; duplicates need problem-specific rule.
- Returning wrong min/max for empty subtrees breaks parent checks.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Validate Binary Search Tree** - check whole tree is BST - inorder or min/max DFS.
- **Maximum Sum BST in Binary Tree** - maximize sum instead of size - same postorder info, track sum.
- **Binary Tree Maximum Path Sum** - path sum, no BST constraint - postorder DFS with gains.
- **Recover Binary Search Tree** - two nodes swapped in BST - inorder traversal finds violations.
- **Kth Smallest Element in a BST** - order statistic in BST - inorder traversal.
- **Convert BST to Greater Tree** - transform values using greater sum - reverse inorder.
- **Largest BST in N-ary Tree** - more children - adapt min/max/size check per node.
- **Trim a BST** - remove nodes outside range - DFS pruning (requires BST property).
- **Check if subtree / invert perspective** - find smallest subtree that is not BST - same validation info, track minimum invalid size.

## 9. Quick Revision Notes
- Postorder DFS is key: children info needed before parent decision.
- Return `(is_bst, size, min, max)` from each node.
- BST condition: `left_max < node.val < right_min`.
- Empty node is BST with size 0, min +inf, max -inf.
- Same template solves Maximum Sum BST.

## 10. Interview Tips
- Start with brute force O(n^2), then give postorder O(n).
- Write the returned tuple clearly before coding.
- Mention duplicate handling assumption.
- Time budget: 5 min design, 10 min code, 3 min test.
