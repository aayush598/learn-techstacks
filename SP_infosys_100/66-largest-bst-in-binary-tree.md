# 66. Largest BST in Binary Tree

**Difficulty:** Hard | **Pattern:** Postorder Tree DP (bottom-up check) | **One-line idea:** Check every subtree from bottom to top and see if it follows BST rules.

## 1. Problem (simple words)

You are given a binary tree. This tree may or may not be a BST.

A BST (Binary Search Tree) means: for every node, all values in the left side are smaller, and all values in the right side are bigger. Both left and right sides must also be BSTs.

Your job is to find the size of the largest subtree that is a valid BST. Size means number of nodes in that subtree.

**Real-life example:** Imagine a company org chart where some teams are perfectly organized by ID rule (left smaller, right bigger), but the whole company is not. You want the biggest perfectly organized team.

**What we need to return:** One number - the node count of the largest BST subtree.

**Input/constraints in plain words:**
- `root` is the binary tree root.
- Tree can be empty or have up to 10,000 nodes.
- Values are integers.
- The whole tree may not be a BST.

## 2. Sample Input / Output

### Example 1
```
Input:  root = [10,5,15,1,8,null,7]
Output: 3
```
**Explanation:** Subtree rooted at 5 is `[5,1,8]`, which is a valid BST with 3 nodes. Whole tree is not a BST because 7 is on right side of 10 but 7 < 10.

### Example 2
```
Input:  root = [4,2,7,2,3,5,null,2,null,null,null,null,null,1]
Output: 2
```
**Explanation:** The largest BST subtree in this tree has size 2.

## 3. Brute Force Idea

For every node, check if its whole subtree is a valid BST. If yes, count its nodes. Checking one subtree can take O(k), and doing it for all nodes can become O(n^2). This works but is not the best.

## 4. Optimal Approach (step by step)

### The simple idea

Check from bottom to top. Each node asks its left and right child: "Are you a BST? What is your smallest value, biggest value, and size?" If both children are BSTs and current node fits in the middle, current subtree is a BST.

### Real-life analogy

Think of checking boxes packed inside bigger boxes. You first check the smallest boxes. If small boxes are okay and labels fit the rule, the bigger box is okay too.

### Step-by-step procedure

1. **Use postorder DFS.** Visit left, right, then node. Children info is needed first.
2. **Return info for each node.** Return 4 things: `isBST`, `size`, `minVal`, `maxVal`.
3. **Empty node base case.** An empty node is a BST of size 0. Use `minVal = +infinity`, `maxVal = -infinity` so any parent value can fit.
4. **Check BST rule.** Current node forms BST if `left.isBST` and `right.isBST` and `left.maxVal < node.val < right.minVal`.
5. **If valid, combine.** Size = left.size + right.size + 1. Update global answer. New min is min(left.min, node.val), new max is max(right.max, node.val).
6. **If invalid, mark bad.** Return `isBST = false`. Its size/min/max won't form a BST above it.

### Small example: see data change

Example 1: `[10,5,15,1,8,null,7]`

| Step | Node | Left info | Right info | Is BST? | Size / Reason |
|------|------|-----------|------------|---------|---------------|
| 1 | 1 | empty | empty | Yes | size 1 |
| 2 | 8 | empty | empty | Yes | size 1 |
| 3 | 5 | BST, max 1 | BST, min 8 | Yes | 1+1+1=3 |
| 4 | 7 | empty | empty | Yes | size 1 |
| 5 | 15 | empty | BST, min 7 | No | 7 < 15 breaks rule |
| 6 | 10 | BST size 3, max 8 | not BST | No | right side invalid |

Largest BST size is `3`.

### Pseudo-code

```text
ans = 0

function dfs(node):
    if node is null:
        return (true, 0, +INF, -INF)

    left = dfs(node.left)
    right = dfs(node.right)

    if left.isBST and right.isBST and left.max < node.val < right.min:
        size = left.size + right.size + 1
        ans = max(ans, size)
        return (true, size, min(left.min, node.val), max(right.max, node.val))

    return (false, 0, 0, 0)
```

### Why this is easy to remember

- **Bottom-up checking:** small subtrees first.
- **Need 4 facts:** isBST, size, min, max.
- **Middle value rule:** left max < node < right min.
- **Empty node is safe BST:** helps parent checks.
- **Track global max size:** answer can be anywhere.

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

| Type | Value | Simple reason |
|------|-------|---------------|
| Time | O(n) | Each node is checked once. |
| Space | O(h) | DFS call stack; h is tree height. |

## 7. Edge Cases & Common Mistakes

- **Empty tree:** answer is 0.
- **Single node:** answer is 1.
- **Only checking children, not ranges:** a deep value can break BST rule.
- **Wrong empty min/max:** empty node must not block valid parent.
- **Duplicate values:** classic BST uses strict `<`; confirm problem rule.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Validate Binary Search Tree** - check if whole tree is BST.
- **Maximum Sum BST in Binary Tree** - same info, track sum instead of size.
- **Recover Binary Search Tree** - fix two swapped nodes in BST.
- **Kth Smallest Element in a BST** - inorder gives sorted values.
- **Convert BST to Greater Tree** - reverse inorder accumulation.
- **Binary Tree Maximum Path Sum** - another postorder DFS with different info.
- **Trim a BST** - remove nodes outside range in a valid BST.
- **Check Completeness / Balance of Tree** - different tree property, similar DFS checks.

## 9. Quick Revision Notes

- Use postorder because parent needs child info.
- Each node returns: isBST, size, min, max.
- BST rule: `left.max < node.val < right.min`.
- Empty node: BST of size 0, min INF, max -INF.
- Same pattern solves Maximum Sum BST.

## 10. Interview Tips

- Start with brute force O(n^2), then optimize to O(n).
- Write the 4-value return structure before coding.
- Explain why min/max are needed, not just isBST.
- Test with a case where a deep node breaks BST.