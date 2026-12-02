# 72. Count Complete Tree Nodes

## 1. Problem (simple words)

You are given a **complete binary tree**. In a complete binary tree, every level is fully filled, except maybe the last level. The last level is filled from left to right, with no gaps in the middle.

Your job is to count how many nodes (items) are in the tree.

**Real-life example:** Imagine seats in a theater being filled row by row, left to right. Every row is full except maybe the last row. You want to count total people seated.

**What we need to return:** The total number of nodes in the tree.

**Input/constraints in plain words:**
- Input is the root (top node) of a complete binary tree.
- The tree can be empty.
- Number of nodes can be up to `50,000`.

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

Visit every node and add 1 to a counter. This is simple and correct.
But it takes $O(n)$ time because it checks every node. We can do better by using the "complete tree" shape.

## 4. Optimal Approach (step by step)

### The simple idea
In a perfect tree (every level completely full), we can count nodes with a formula: $2^h - 1$, where $h$ is height. A complete tree is made of perfect parts. So we check: if leftmost height equals rightmost height, the whole subtree is perfect - count it instantly. Otherwise, count 1 (current node) + left subtree + right subtree.

### Real-life analogy
Imagine counting books in a perfectly filled shelf stack: if every row has the same full length, you can calculate total by formula instead of counting one by one. If the last row is partly filled, you split the stack into sections and check each section.

### Step-by-step procedure
1. **If tree is empty, return 0.** No nodes to count.
2. **Find left height:** Start at the node and keep going left until you cannot. Count how many steps.
3. **Find right height:** Start at the same node and keep going right until you cannot. Count how many steps.
4. **If both heights are equal:** This subtree is perfectly full. Return $2^h - 1$ immediately.
5. **If heights are different:** The last level is not full here. Return `1 + countNodes(left child) + countNodes(right child)`.
6. **Repeat for subtrees:** The same check is applied to smaller parts.

### Small example: see data change

Example: `root = [1,2,3,4,5,6]`

| Step | Current node | Left height | Right height | Equal? | What happened | Count returned |
|---:|---:|---:|---:|---:|---|---:|
| 1 | 1 | 3 | 2 | No | Not perfect. Count `1 + count(left) + count(right)`. | waiting |
| 2 | 2 (left of 1) | 2 | 2 | Yes | Perfect subtree. Use formula $2^2 - 1 = 3$. | 3 |
| 3 | 3 (right of 1) | 2 | 1 | No | Not perfect. Count `1 + count(left) + count(right)`. | waiting |
| 4 | 6 (left of 3) | 1 | 1 | Yes | Perfect single node. $2^1 - 1 = 1$. | 1 |
| 5 | null (right of 3) | 0 | 0 | Yes | Empty. Formula gives $0$. | 0 |

Final: node 3 gives `1 + 1 + 0 = 2`, node 1 gives `1 + 3 + 2 = 6`.

### Pseudo-code

```text
function countNodes(node):
    if node is null: return 0

    lh = height going only left
    rh = height going only right

    if lh == rh:
        return (2^lh) - 1    # perfect subtree

    return 1 + countNodes(node.left) + countNodes(node.right)
```

### Why this is easy to remember
- **Same left and right height = perfect.** You can use the formula, no need to count one by one.
- **Different heights = split.** Count root + left + right.
- **Only complete trees get this shortcut.** The shape guarantee makes the height check useful.
- **Big time saver.** You skip whole perfect chunks.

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

| Measure | Value | Simple reason |
|---|---:|---|
| Time | $O((\log n)^2)$ | Checking height takes about $\log n$ steps, and we do it for only about $\log n$ nodes. |
| Space | $O(\log n)$ | Recursion (function calling itself) goes down the tree height. |

## 7. Edge Cases & Common Mistakes
- **Empty tree.** Return 0.
- **Confusing "complete" with "perfect".** Perfect means every level full. Complete allows last level partly filled from left.
- **Height counting mismatch.** Count left height and right height the same way.
- **Using formula when heights differ.** Only use $2^h - 1$ when left and right heights are equal.

## 8. Pattern Family / Variations
- Check if Binary Tree is Complete
- Count nodes in perfect binary tree
- Find last node in complete binary tree
- Binary Search on Answer in Tree/Array
- Maximum Depth of Binary Tree

## 9. Quick Revision Notes
- Complete tree: last level filled left to right.
- Left height == right height means perfect subtree.
- Perfect subtree count = $2^h - 1$.
- Otherwise: `1 + count(left) + count(right)`.

## 10. Interview Tips
- Start by saying the simple $O(n)$ count, then improve it using the complete-tree property.
- Explain clearly why equal heights mean a perfect subtree.
- Say the formula out loud: $2^h - 1$.
- Mention time is $O((\log n)^2)$, much better than $O(n)$ for large trees.
