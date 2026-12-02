# 69. Vertical Order Traversal of a Binary Tree

**Difficulty:** Hard | **Pattern:** BFS/DFS + Coordinate Sorting | **One-line idea:** Give every node a column and row number, then sort and group by column.

## 1. Problem (simple words)

Imagine placing the binary tree on a grid. The root is at column 0, row 0. If you go left child, column becomes `col - 1` and row becomes `row + 1`. If you go right child, column becomes `col + 1` and row becomes `row + 1`.

You need to report nodes column by column, from leftmost column to rightmost. If two nodes are in the same column and same row, the smaller value comes first.

**Real-life example:** Imagine dropping balls from a tree into vertical pipes below. Each pipe is a column. Balls in the same pipe are listed from top to bottom. If two balls fall into same pipe at same level, the smaller-number ball is reported first.

**What we need to return:** A list of columns. Each column is a list of node values.

**Input/constraints in plain words:**
- `root` is the tree root.
- Tree can have up to around 1000 nodes.
- Same row and same column needs value ordering.

## 2. Sample Input / Output

### Example 1
```
Input: root = [3,9,20,null,null,15,7]
Output: [[9],[3,15],[20],[7]]
```
**Explanation:** Column -1 has 9. Column 0 has 3 and 15. Column 1 has 20. Column 2 has 7.

### Example 2
```
Input: root = [1,2,3,4,5,6,7]
Output: [[4],[2],[1,5,6],[3],[7]]
```
**Explanation:** Nodes 5 and 6 land in same column and same row, so 5 comes before 6.

### Example 3
```
Input: root = [1,2,3,4,6,5,7]
Output: [[4],[2],[1,5,6],[3],[7]]
```
**Explanation:** Even though 6 and 5 appear in different positions, they share same row and column, so smaller value 5 comes first.

## 3. Brute Force Idea

Visit every node and record its `(column, row, value)`. Then for each column from minimum to maximum, scan all records and pick matching nodes in required order. This repeated scanning works for small trees but does extra work.

## 4. Optimal Approach (step by step)

### The simple idea

Give every node an address: column and row. Collect all addresses. Sort them by column, then row, then value. Finally group values by column. Sorting makes the required order automatic.

### Real-life analogy

Think of taking a photo of people standing on stairs at different left-right positions. For each person, write: (left-right position, stair level, name number). Then sort the list by position, then level, then number. Group by position to get vertical lines.

### Step-by-step procedure

1. **Traverse the tree.** Use BFS (level by level) or DFS. Keep `(node, col, row)`.
2. **Record each node.** Save `(col, row, val)` in a list.
3. **Sort the list.** Sort by `col` first, then `row`, then `val`. This matches the problem exactly.
4. **Group by column.** Walk through sorted list. When column changes, start a new group.
5. **Return groups.** Each group is one vertical column in the answer.

### Small example: see data change

Example 2: `[1,2,3,4,5,6,7]`

| Node value | col | row | Recorded tuple |
|------------|-----|-----|----------------|
| 1 | 0 | 0 | (0,0,1) |
| 2 | -1 | 1 | (-1,1,2) |
| 3 | 1 | 1 | (1,1,3) |
| 4 | -2 | 2 | (-2,2,4) |
| 5 | 0 | 2 | (0,2,5) |
| 6 | 0 | 2 | (0,2,6) |
| 7 | 2 | 2 | (2,2,7) |

After sorting by (col,row,val): `(-2,2,4), (-1,1,2), (0,0,1), (0,2,5), (0,2,6), (1,1,3), (2,2,7)`

Grouped answer: `[[4],[2],[1,5,6],[3],[7]]`

### Pseudo-code

```text
nodes = empty list
queue = [(root, col=0, row=0)]

while queue not empty:
    (node, col, row) = queue.pop_front()
    nodes.add((col, row, node.val))
    if node.left: queue.push(node.left, col-1, row+1)
    if node.right: queue.push(node.right, col+1, row+1)

sort nodes by (col, row, val)
group by col and return
```

### Why this is easy to remember

- **Give each node an address:** (col, row).
- **Sort by the rule:** col, then row, then value.
- **Group by column:** make final lists.
- **Same spot tie-breaker:** smaller value first.
- **BFS gives rows naturally, but sorting still needed** for value tie-breaker.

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

| Type | Value | Simple reason |
|------|-------|---------------|
| Time | O(n log n) | We visit all nodes, but sorting all nodes takes n log n. |
| Space | O(n) | We store tuples for all nodes and the answer. |

## 7. Edge Cases & Common Mistakes

- **Same row and same column:** must sort by value.
- **Negative columns:** do not use array indexes directly; group by sorted column keys.
- **Confusing with LeetCode 314:** 314 does not sort by value in same row/column.
- **Only BFS order is not enough:** value tie-breaker still needs sorting.
- **Single node:** return `[[val]]`.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Binary Tree Vertical Order Traversal (no value tie-breaker)** - simpler BFS grouping.
- **Top View of Binary Tree** - first node seen in each column.
- **Bottom View of Binary Tree** - last node seen in each column.
- **Diagonal Traversal of Binary Tree** - group by diagonal index.
- **Vertical Sum in Binary Tree** - sum values per column.
- **Minimum Width of Binary Tree** - track column indexes in BFS.
- **N-ary Tree Vertical Order** - same coordinate idea, more children.
- **Sort Points by Coordinates** - same comparator pattern outside trees.

## 9. Quick Revision Notes

- Assign (col, row) to every node.
- Left child: col-1. Right child: col+1. Row increases down.
- Sort by col, row, value.
- Group by column.
- Value tie-breaker is important.

## 10. Interview Tips

- Ask/confirm the tie-breaker rule: same row and same column -> smaller value first.
- Mention the difference from the simpler vertical order problem.
- Explain why sorting is the cleanest way.
- Use tuple `(col, row, val)` to keep ordering clear.