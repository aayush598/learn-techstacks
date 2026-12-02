# 68. Recover Binary Search Tree

**Difficulty:** Medium | **Pattern:** Inorder traversal (BST property) | **One-line idea:** Inorder of a BST should be sorted; find the two misplaced nodes and swap their values.

## 1. Problem (simple words)

You are given the root of a Binary Search Tree (BST). Exactly two nodes were swapped by mistake. Fix the tree by swapping their values back. Do not change the tree structure.

Input: `root` of a BST.
Output: the same tree, corrected.
Constraints: up to `10^4` nodes. Values can be any integers. Try to use little extra space.

## 2. Sample Input / Output

Example 1
```
Input: root = [1,3,null,null,2]
Output: [3,1,null,null,2]
Explanation: Nodes with values 1 and 3 were swapped. Swapping them back restores BST order.
```

Example 2
```
Input: root = [3,1,4,null,null,2]
Output: [2,1,4,null,null,3]
Explanation: Inorder should be [1,2,3,4], but we got [3,1,2,4]. Swapped nodes are 3 and 2.
```

Example 3
```
Input: root = [2,3,1]
Output: [2,1,3]
Explanation: Values 1 and 3 are swapped in the BST.
```

## 3. Brute Force Idea

Do an inorder traversal, collect all node values, sort them, then do inorder again and replace values in sorted order. This fixes the tree but uses `O(n)` extra space for the list.

## 4. Optimal Approach (step by step)

Pattern: **inorder traversal with violation detection**.

Intuition: inorder traversal of a valid BST gives values in increasing order. If two nodes are swapped, there will be one or two places where `previous.val > current.val`.

Steps:
1. Keep `prev`, `first`, `second` pointers.
2. Traverse inorder (left, node, right).
3. When `prev` exists and `prev.val > node.val`, this is a violation.
   - If `first` is not set, set `first = prev`.
   - Always set `second = node` (handles adjacent swap case).
4. After traversal, swap `first.val` and `second.val`.

Why two cases?
- Non-adjacent swapped nodes create two violations: first gives `first`, second gives `second`.
- Adjacent swapped nodes create one violation: `first` and `second` are set in same step.

Dry run on Example 2, inorder values seen: `3,1,2,4`.
- `3 > 1`: violation, `first=3`, `second=1`.
- `3 > 2`: second violation, `second=2`.
- Swap `3` and `2` -> `[1,2,3,4]`.

Pseudo-code:
```text
prev=first=second=None
inorder(node):
  inorder(node.left)
  if prev and prev.val > node.val:
    if not first: first=prev
    second=node
  prev=node
  inorder(node.right)
swap(first.val, second.val)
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

vector<int> inorderValues(TreeNode* root) {
    vector<int> result;
    function<void(TreeNode*)> dfs = [&](TreeNode* node) {
        if (!node) return;
        dfs(node->left);
        result.push_back(node->val);
        dfs(node->right);
    };
    dfs(root);
    return result;
}

class Solution {
public:
    void recoverTree(TreeNode* root) {
        prev = first = second = nullptr;
        inorder(root);
        if (first && second) swap(first->val, second->val);
    }

private:
    TreeNode* prev;
    TreeNode* first;
    TreeNode* second;

    void inorder(TreeNode* node) {
        if (!node) return;
        inorder(node->left);
        if (prev && prev->val > node->val) {
            if (!first) first = prev;
            second = node;
        }
        prev = node;
        inorder(node->right);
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

    TreeNode* root1 = buildTree({1, 3, -1, -1, 2});
    sol.recoverTree(root1);
    printVec(inorderValues(root1)); // [1,2,3]

    TreeNode* root2 = buildTree({3, 1, 4, -1, -1, 2});
    sol.recoverTree(root2);
    printVec(inorderValues(root2)); // [1,2,3,4]

    TreeNode* root3 = buildTree({2, 3, 1});
    sol.recoverTree(root3);
    printVec(inorderValues(root3)); // [1,2,3]

    return 0;
}
```

## 6. Complexity

| Measure | Value | Reason |
|---|---:|---|
| Time | $O(n)$ | Inorder traversal visits every node once. |
| Space | $O(h)$ | Recursion stack; $O(n)$ worst case for skewed tree. Morris traversal can make it $O(1)$ extra. |

## 7. Edge Cases & Common Mistakes

- Adjacent swapped nodes: only one violation; set `second` in the same `if`.
- Non-adjacent swapped nodes: two violations; first violation gives `first`, second gives `second`.
- Always update `prev = node` after checking.
- Do not swap node pointers; swap `val` as problem states.
- Duplicate values are uncommon in classic BST, but handle comparisons carefully if present.
- Skewed BST gives deep recursion.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Validate Binary Search Tree** - check inorder is strictly increasing - same inorder neighbor comparison.
- **Kth Smallest Element in BST** - inorder gives sorted order - stop at k-th node.
- **Two Sum IV - Input is a BST** - find two nodes summing to target - inorder + two pointers or hash set.
- **Convert BST to Greater Tree** - reverse inorder accumulation - right, node, left traversal.
- **Inorder Successor in BST** - find next larger node - inorder logic or BST search.
- **Reverse the problem: swap two values to break BST minimally** - detect violations - related but different goal.
- **Recover BST with Morris Traversal** - O(1) extra space - threaded inorder traversal.
- **Find Mode in BST** - count equal adjacent inorder values - same inorder neighbor pattern.
- **Balance a BST** - inorder to sorted array, rebuild - uses sorted inorder property.
- **Correct BST with two nodes swapped in structure** - harder if pointers swapped, not values.

## 9. Quick Revision Notes

- BST inorder is sorted.
- Two swapped nodes create 1 or 2 inorder violations.
- First violation: `first = prev`, `second = node`.
- Second violation: update `second = node`.
- Swap `first.val` and `second.val`.
- Time $O(n)$, recursion space $O(h)$.

## 10. Interview Tips

- Explain the adjacent vs non-adjacent swap case; interviewers often check this.
- Start with the $O(n)$ space inorder-array solution, then optimize to pointers.
- Mention Morris traversal if asked for $O(1)$ extra space.
- Verify by showing recovered inorder becomes sorted.
