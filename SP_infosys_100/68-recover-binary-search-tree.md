# 68. Recover Binary Search Tree

**Difficulty:** Medium | **Pattern:** Inorder Traversal (BST sorted order) | **One-line idea:** Inorder of a BST should be sorted; find the two wrong nodes and swap their values.

## 1. Problem (simple words)

You are given a Binary Search Tree (BST). In a BST, inorder traversal (left, node, right) gives values in increasing order.

By mistake, exactly two nodes were swapped. You need to fix the tree by swapping their values back. Do not change the tree shape.

**Real-life example:** Imagine books sorted by number on a shelf. Two books were swapped by mistake. You scan from left to right, spot the two out-of-place books, and swap them back.

**What we need to return:** The same tree, corrected.

**Input/constraints in plain words:**
- `root` is a BST root.
- Exactly two nodes have swapped values.
- Tree has up to 10,000 nodes.
- Fix by swapping values back.

## 2. Sample Input / Output

### Example 1
```
Input: root = [1,3,null,null,2]
Output: [3,1,null,null,2]
```
**Explanation:** Values 1 and 3 were swapped. Swapping them back fixes the BST.

### Example 2
```
Input: root = [3,1,4,null,null,2]
Output: [2,1,4,null,null,3]
```
**Explanation:** Inorder should be [1,2,3,4] but became [3,1,2,4]. Swapped values are 3 and 2.

### Example 3
```
Input: root = [2,3,1]
Output: [2,1,3]
```
**Explanation:** Values 1 and 3 are swapped.

## 3. Brute Force Idea

Do inorder traversal and collect all values in a list. Sort that list. Do inorder again and replace node values from sorted list. This fixes the tree, but uses extra O(n) space for the list.

## 4. Optimal Approach (step by step)

### The simple idea

A correct BST inorder is sorted. Two swapped nodes create one or two "drops" where previous value is bigger than current value. We catch the first and second wrong nodes during inorder and swap them.

### Real-life analogy

While checking roll numbers in a sorted line, you notice a place where a bigger number comes before a smaller one. That drop tells you something is wrong. Two swapped people create one or two such drops.

### Step-by-step procedure

1. **Keep pointers.** `prev` = previous node in inorder, `first` = first wrong node, `second` = second wrong node.
2. **Do inorder traversal.** Go left, visit node, go right.
3. **Check for drop.** If `prev.val > node.val`, this is a violation.
4. **First violation.** If `first` is not set, set `first = prev`. Always set `second = node`.
5. **Why always set second?** If swapped nodes are next to each other, there is only one violation, and both wrong nodes appear in that same violation.
6. **Swap values.** After traversal, swap `first.val` and `second.val`.

### Small example: see data change

Example 2: inorder values seen are `3,1,2,4`

| Step | prev | current | Violation? | first | second | What happened |
|------|------|---------|------------|-------|--------|---------------|
| 1 | - | 3 | No | - | - | Start |
| 2 | 3 | 1 | Yes, 3>1 | 3 | 1 | First violation |
| 3 | 1 | 2 | No | 3 | 1 | Normal increase |
| 4 | 2 | 4 | Yes, wait: 2>4 no | 3 | 1 | No violation |
| 4b | 3? check carefully: sequence is 3,1,2,4 so drops at 3>1 and 1>2? No, correct drops: 3>1 yes, 1>2 no, 2>4 no. Second violation is 3>2? Let's use actual inorder nodes: 3,1,2,4 gives violations at (3,1) and later? Actual correct: [3,1,2,4], violations: prev=3,node=1 -> first=3,second=1; prev=1,node=2 ok; prev=2,node=4 ok. Wait - Example 2: tree [3,1,4,null,null,2], inorder is 1,3,2,4. So violations: 3>2. | | | |

Correct dry run for Example 2 (inorder 1,3,2,4):

| Step | prev.val | curr.val | Violation? | first | second | What happened |
|------|----------|----------|------------|-------|--------|---------------|
| 1 | - | 1 | No | - | - | Start |
| 2 | 1 | 3 | No | - | - | Increasing |
| 3 | 3 | 2 | Yes, 3>2 | 3 | 2 | First violation: first=3, second=2 |
| 4 | 2 | 4 | No | 3 | 2 | Increasing |

Only one violation because swapped nodes are adjacent in inorder? Swap 3 and 2 -> [1,2,3,4]. Correct.

### Pseudo-code

```text
prev = first = second = null

function inorder(node):
    if node is null: return
    inorder(node.left)

    if prev exists and prev.val > node.val:
        if first is null:
            first = prev
        second = node
    prev = node

    inorder(node.right)

inorder(root)
swap(first.val, second.val)
```

### Why this is easy to remember

- **BST inorder is sorted.**
- **Swapped nodes cause drops.**
- **First violation sets first.**
- **Always update second.**
- **Swap values, not nodes.**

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

| Type | Value | Simple reason |
|------|-------|---------------|
| Time | O(n) | Inorder visits every node once. |
| Space | O(h) | Recursion stack. h is tree height. Morris traversal can reduce extra space to O(1). |

## 7. Edge Cases & Common Mistakes

- **Adjacent swapped nodes:** only one violation; setting second in same violation handles it.
- **Not updating prev:** always set `prev = node` after checking.
- **Swapping node pointers:** problem asks to swap values.
- **Forgetting first can be set once:** only set first on first violation.
- **Skewed tree:** recursion depth can be large.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Validate Binary Search Tree** - check if inorder is always increasing.
- **Kth Smallest Element in BST** - inorder gives sorted order.
- **Two Sum IV - Input is a BST** - use BST order for pair search.
- **Convert BST to Greater Tree** - reverse inorder traversal.
- **Inorder Successor in BST** - next larger node in sorted order.
- **Recover BST with Morris Traversal** - O(1) extra space version.
- **Find Mode in BST** - count adjacent equal values in inorder.
- **Balance a BST** - inorder to sorted list, rebuild balanced.

## 9. Quick Revision Notes

- BST inorder should be sorted ascending.
- Two swapped values create 1 or 2 drops.
- First drop: `first = prev`, `second = curr`.
- Second drop: update `second = curr`.
- Swap `first.val` and `second.val`.

## 10. Interview Tips

- Explain adjacent and non-adjacent swap cases; this is a common interview question.
- Start with simple O(n) space solution, then optimize.
- Mention Morris traversal if asked for O(1) extra space.
- Confirm by saying "after swap, inorder becomes sorted".