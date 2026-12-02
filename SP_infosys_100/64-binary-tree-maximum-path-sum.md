# 64. Binary Tree Maximum Path Sum

**Difficulty:** Hard | **Pattern:** Tree DFS + Postorder (bottom-up) | **One-line idea:** At every node, check the best path passing through it, but only return one side to the parent.

## 1. Problem (simple words)

You are given a binary tree (each node has at most 2 children). A path can start at any node and end at any node, as long as you move along connected edges and do not repeat a node. The path does not need to pass through the root.

Find the largest possible sum of node values on any such path.

**Real-life example:** Imagine roads connecting villages in a tree shape. Each village gives profit or loss. You want the best road trip path with maximum total profit. You can start and stop anywhere, but you cannot visit a village twice.

**What we need to return:** One number - the maximum path sum.

**Input/constraints in plain words:**
- `root` is the top node of the tree.
- Tree can have 1 to 30,000 nodes.
- Node values can be negative, like -1000.

## 2. Sample Input / Output

### Example 1
```
Input:  root = [1,2,3]
Output: 6
```
**Explanation:** Best path is 2 -> 1 -> 3, sum = 2+1+3 = 6.

### Example 2
```
Input:  root = [-10,9,20,null,null,15,7]
Output: 42
```
**Explanation:** Best path is 15 -> 20 -> 7, sum = 42. It skips root -10 because -10 makes sum worse.

## 3. Brute Force Idea

Try every possible path in the tree and compute its sum. But paths can start and end anywhere, and can go up then down through a node. Listing all such paths is complicated and slow.

## 4. Optimal Approach (step by step)

### The simple idea

Use DFS (a way to visit nodes by going deep first). We process children before parent. For each node, the best path that passes through it is `left gain + node value + right gain`. But when we report to the parent, we can give only one side, because a path cannot split into two branches above.

### Real-life analogy

Think of a tree-shaped river system. At a junction, water can come from left and right and flow through the junction - that gives a full path through junction. But if you send water up to the parent junction, you can choose only one incoming branch, not both.

### Step-by-step procedure

1. **Start DFS from root.** Visit left child, right child, then current node (postorder/bottom-up).
2. **Get child gains.** `leftGain = max(0, dfs(left))`. We take 0 if child gives negative sum, because adding negative makes path worse.
3. **Get right gain.** Same as left: `rightGain = max(0, dfs(right))`.
4. **Update global answer.** Best path passing through this node is `node.val + leftGain + rightGain`. Update `best` if this is larger.
5. **Return one side to parent.** Parent can connect through this node on only one branch, so return `node.val + max(leftGain, rightGain)`.

### Small example: see data change

Example 2: `[-10,9,20,null,null,15,7]`

| Step | Node | Left gain | Right gain | Path through node | Return to parent | Best so far |
|------|------|-----------|------------|-------------------|------------------|-------------|
| 1 | 15 | 0 | 0 | 15 | 15 | 15 |
| 2 | 7 | 0 | 0 | 7 | 7 | 15 |
| 3 | 20 | 15 | 7 | 15+20+7=42 | 20+15=35 | 42 |
| 4 | 9 | 0 | 0 | 9 | 9 | 42 |
| 5 | -10 | 9 | 35 | 9+(-10)+35=34 | -10+35=25 | 42 |

Answer is `42`.

### Pseudo-code

```text
best = very small number

function dfs(node):
    if node is empty: return 0

    leftGain = max(0, dfs(node.left))
    rightGain = max(0, dfs(node.right))

    best = max(best, node.val + leftGain + rightGain)

    return node.val + max(leftGain, rightGain)

dfs(root)
return best
```

### Why this is easy to remember

- **Bottom-up:** children first, because parent needs their gains.
- **Through node uses both sides:** left + node + right.
- **Return to parent uses one side:** path cannot fork upward.
- **Negative gain becomes 0:** ignore bad branches.
- **Path can start anywhere:** do not force root.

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

| Type | Value | Simple reason |
|------|-------|---------------|
| Time | O(n) | We visit every node once. |
| Space | O(h) | DFS uses call stack. h is tree height; worst case skewed tree is O(n). |

## 7. Edge Cases & Common Mistakes

- **All negative values:** answer is the least negative single node, not 0.
- **Returning both sides to parent:** wrong. Parent path can take only one branch.
- **Forgetting `max(0, gain)`:** negative child branch should be ignored.
- **Single node tree:** path can be just that node.
- **Not updating global best at every node:** best path may be anywhere.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Diameter of Binary Tree** - longest path by number of edges; same split idea.
- **Path Sum III** - count paths with a target sum; uses prefix sums.
- **Longest Univalue Path** - path where nodes have same value.
- **House Robber III** - choose nodes with no adjacent picks; tree DP states.
- **Maximum Sum BST in Binary Tree** - combine BST check with sum.
- **Binary Tree Cameras** - bottom-up decisions on tree.
- **Sum of Distances in Tree** - two DFS passes over tree.
- **Leaf-to-Leaf Maximum Path Sum** - path must start and end at leaves.

## 9. Quick Revision Notes

- Postorder DFS is common for tree path problems.
- Global answer uses both children. Return value uses one child.
- Clamp bad child gain to 0.
- Best path does not have to include root.
- This is the "path sum" version of diameter.

## 10. Interview Tips

- Draw a node with left and right gains and explain the split.
- Say early: "Path can start and end anywhere."
- Mention negative values and why `max(0, gain)` helps.
- Test a case where best path does not pass through root.