# 69. Vertical Order Traversal of a Binary Tree

**Difficulty:** Hard | **Pattern:** BFS/DFS + coordinate sorting | **One-line idea:** Assign each node a column and row, then group by column and sort by row and value.

## 1. Problem (simple words)

You are given a binary tree. Imagine placing it on a grid. The root is at column 0, row 0. A left child goes to `col - 1, row + 1`. A right child goes to `col + 1, row + 1`.

Return the vertical order traversal: nodes grouped by column from leftmost to rightmost. Inside the same column, if nodes are in different rows, smaller row comes first. If they are in the same row and same column, smaller value comes first.

Input: `root` of a binary tree.
Output: list of columns, each column is a list of node values.
Constraints: up to `1000` nodes (typical), values can repeat; use value as tie-breaker.

## 2. Sample Input / Output

Example 1
```
Input: root = [3,9,20,null,null,15,7]
Output: [[9],[3,15],[20],[7]]
Explanation: Columns from left to right give 9, then 3 and 15, then 20, then 7.
```

Example 2
```
Input: root = [1,2,3,4,5,6,7]
Output: [[4],[2],[1,5,6],[3],[7]]
Explanation: Nodes 5 and 6 land on same column and same row, so smaller value 5 comes before 6.
```

Example 3
```
Input: root = [1,2,3,4,6,5,7]
Output: [[4],[2],[1,5,6],[3],[7]]
Explanation: Even with different structure, same-row same-column nodes are ordered by value.
```

## 3. Brute Force Idea

Traverse the tree and record `(col, row, val)` for every node. Then for every possible column from minimum to maximum, scan all recorded nodes and pick matching ones in the required order. Scanning repeatedly is wasteful but easy to understand.

## 4. Optimal Approach (step by step)

Pattern: **coordinate collection + sorting/grouping**.

Steps:
1. Traverse the tree (BFS or DFS) and collect tuples `(col, row, val)`.
2. Sort tuples by `col`, then `row`, then `val`.
3. Group values by `col` into the answer list.

Why sorting works: it directly matches the problem's ordering rules.

BFS detail: use a queue with `(node, col, row)`. BFS naturally visits by rows, but we still sort because same row/column needs value ordering.

Dry run on Example 2:
- Collect: `(0,0,1), (-1,1,2), (1,1,3), (-2,2,4), (0,2,5), (0,2,6), (2,2,7)`.
- Sort: `(-2,2,4), (-1,1,2), (0,0,1), (0,2,5), (0,2,6), (1,1,3), (2,2,7)`.
- Group by col: `[[4],[2],[1,5,6],[3],[7]]`.

Pseudo-code:
```text
nodes = []
BFS(root): push (node,col,row), record (col,row,val)
nodes.sort(key=(col,row,val))
group consecutive same col into lists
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
    vector<vector<int>> verticalTraversal(TreeNode* root) {
        if (!root) return {};
        vector<tuple<int, int, int>> nodes; // (col, row, val)
        queue<tuple<TreeNode*, int, int>> q; // (node, col, row)
        q.push({root, 0, 0});

        while (!q.empty()) {
            auto [node, col, row] = q.front();
            q.pop();
            nodes.push_back({col, row, node->val});
            if (node->left) q.push({node->left, col - 1, row + 1});
            if (node->right) q.push({node->right, col + 1, row + 1});
        }

        sort(nodes.begin(), nodes.end());

        vector<vector<int>> result;
        int currentCol = INT_MIN;
        for (const auto& [col, row, val] : nodes) {
            if (result.empty() || col != currentCol) {
                result.push_back({});
                currentCol = col;
            }
            result.back().push_back(val);
        }
        return result;
    }
};

void printResult(const vector<vector<int>>& res) {
    cout << "[";
    for (size_t i = 0; i < res.size(); ++i) {
        cout << "[";
        for (size_t j = 0; j < res[i].size(); ++j) {
            cout << res[i][j];
            if (j + 1 < res[i].size()) cout << ",";
        }
        cout << "]";
        if (i + 1 < res.size()) cout << ",";
    }
    cout << "]\n";
}

int main() {
    Solution sol;

    printResult(sol.verticalTraversal(buildTree({3, 9, 20, -1, -1, 15, 7})));
    // [[9],[3,15],[20],[7]]

    printResult(sol.verticalTraversal(buildTree({1, 2, 3, 4, 5, 6, 7})));
    // [[4],[2],[1,5,6],[3],[7]]

    printResult(sol.verticalTraversal(buildTree({1, 2, 3, 4, 6, 5, 7})));
    // [[4],[2],[1,5,6],[3],[7]]

    return 0;
}
```

## 6. Complexity

| Measure | Value | Reason |
|---|---:|---|
| Time | $O(n \log n)$ | Collecting is $O(n)$, sorting all nodes dominates. |
| Space | $O(n)$ | Stores all `(col,row,val)` tuples and output. |

## 7. Edge Cases & Common Mistakes

- Same row and same column: must sort by value, not insertion order.
- Negative columns: use grouping by sorted keys, not fixed array indexes.
- Single node: return `[[val]]`.
- Skewed tree: columns can go very negative/positive.
- Do not confuse with "Binary Tree Vertical Order Traversal" (LeetCode 314), which does not sort by value in same row/col.
- BFS row order alone is not enough because of the value tie-breaker.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Binary Tree Vertical Order Traversal (no value tie-breaker)** - same column order but keep BFS order - simpler grouping.
- **Top View of Binary Tree** - first node seen in each column - BFS by column.
- **Bottom View of Binary Tree** - last node seen in each column - BFS overwrite per column.
- **Diagonal Traversal of Binary Tree** - group by `row-col` or diagonal index - similar coordinate grouping.
- **Vertical Sum in Binary Tree** - sum values per column - hashmap by column.
- **Reverse the problem: reconstruct possible tree from vertical order** - ambiguous in general - needs extra constraints.
- **N-ary Tree Vertical Order** - same coordinates, more children - traversal generalizes.
- **Minimum Width of Binary Tree** - track column indexes - related coordinate idea.
- **Matrix column grouping** - group by column index - same grouping concept outside trees.
- **Sort points by x, then y, then value** - same comparator logic.

## 9. Quick Revision Notes

- Assign coordinates: left `col-1`, right `col+1`, row increases down.
- Collect `(col, row, val)` for all nodes.
- Sort by col, row, val.
- Group by col for final answer.
- Same row+col means smaller value first.
- Time $O(n \log n)$.

## 10. Interview Tips

- Clarify the tie-breaker: same row and same column sorts by node value.
- Mention difference from LeetCode 314 vertical order.
- Explain why sorting is the simplest correct way.
- Keep the tuple key explicit: `(col, row, val)`.
