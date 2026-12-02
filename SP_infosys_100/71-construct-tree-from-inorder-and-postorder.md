# 71. Construct Tree from Inorder and Postorder

## 1. Problem (simple words)

You are given two lists that describe the same binary tree (a tree where each node can have a left child and a right child).
- `inorder` means: visit left, then node, then right.
- `postorder` means: visit left, then right, then node.

All values in the tree are different. Your job is to rebuild the original tree.

**Real-life example:** Imagine you wrote down the order people left a building in two different ways. From those two lists, you want to rebuild the exact family-tree-like structure of teams.

**What we need to return:** The root (top node) of the rebuilt tree.

**Input/constraints in plain words:**
- Two arrays: `inorder` and `postorder`.
- Both arrays have the same length `n`.
- All values are unique (no duplicates).
- `n` is at least 1.

## 2. Sample Input / Output

Example 1
```
Input: inorder = [9,3,15,20,7], postorder = [9,15,7,20,3]
Output: [3,9,20,null,null,15,7]
```
Explanation: root is 3, left child is 9, right child is 20 with children 15 and 7.

Example 2
```
Input: inorder = [2,1], postorder = [2,1]
Output: [1,2]
```

Example 3
```
Input: inorder = [1,2,3], postorder = [3,2,1]
Output: [1,null,2,null,3]
```

## 3. Brute Force Idea

Take the last value in `postorder` as the root. Then search for that value inside `inorder` by checking each element one by one. Everything left of it is the left subtree, everything right is the right subtree. Do the same again for each part.
This works, but searching again and again makes it slow: about $O(n^2)$ in the worst case.

## 4. Optimal Approach (step by step)

### The simple idea
The last item in `postorder` is always the root of the current tree. In `inorder`, everything left of that root belongs to the left side, and everything right belongs to the right side. We use a dictionary (a quick lookup table) to find the root's position in `inorder` instantly.

### Real-life analogy
Think of cutting a cake. `postorder` tells you which piece was placed on top last (the root). `inorder` tells you where the cut is: left side of the cut goes to left plate, right side goes to right plate. The lookup table is like a label on each piece so you find it immediately.

### Step-by-step procedure
1. **Build a lookup table:** For each value in `inorder`, store its index. This lets us find "where is this value in inorder?" in one step.
2. **Start from the end of `postorder`:** Keep a pointer `postIdx` at the last element. That element is the root of the whole tree.
3. **Create the root node:** Take `postorder[postIdx]`, make a node, and move `postIdx` one step left.
4. **Split using `inorder`:** Find the root's index in `inorder`. Values before it form the left subtree range; values after it form the right subtree range.
5. **Build right subtree first, then left:** Because we are moving backward through `postorder` (left, right, root order reversed gives root, right, left), the next root we pick belongs to the right subtree.
6. **Repeat until range is empty:** If `left > right`, there is no node to build, so return empty (`nullptr`).

### Small example: see data change

Example: `inorder = [9,3,15,20,7]`, `postorder = [9,15,7,20,3]`

| Step | `postIdx` value used | Root created | Inorder split (left range, root, right range) | What happened |
|---:|---:|---:|---|---|
| 1 | 3 | 3 | `[9] , 3 , [15,20,7]` | 3 is whole-tree root. Build right side next. |
| 2 | 20 | 20 | `[15] , 20 , [7]` | 20 becomes right child of 3. Build its right side next. |
| 3 | 7 | 7 | `[] , 7 , []` | 7 becomes right child of 20. No children. |
| 4 | 15 | 15 | `[] , 15 , []` | 15 becomes left child of 20. No children. |
| 5 | 9 | 9 | `[] , 9 , []` | 9 becomes left child of 3. No children. |

Final tree: `3 -> left:9, right:20 -> left:15, right:7`.

### Pseudo-code

```text
build a map: value -> index in inorder
postIdx = last index of postorder

function build(left, right):
    if left > right: return null
    rootVal = postorder[postIdx]
    postIdx = postIdx - 1
    root = new node(rootVal)
    mid = map[rootVal]
    root.right = build(mid + 1, right)   # build right first
    root.left  = build(left, mid - 1)
    return root

return build(0, n-1)
```

### Why this is easy to remember
- **Postorder end = root.** The last visited in postorder is always the current root.
- **Inorder = split point.** Find root in inorder to know left and right parts.
- **Go backward, build right first.** Backward postorder visits root, then right, then left.
- **Map makes it fast.** Lookup table avoids searching every time.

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

vector<int> levelOrder(TreeNode* root) {
    if (!root) return {};
    queue<TreeNode*> q;
    q.push(root);
    vector<int> res;
    while (!q.empty()) {
        TreeNode* node = q.front();
        q.pop();
        if (node) {
            res.push_back(node->val);
            q.push(node->left);
            q.push(node->right);
        } else {
            res.push_back(-1);
        }
    }
    while (!res.empty() && res.back() == -1) res.pop_back();
    return res;
}

class Solution {
public:
    TreeNode* buildTree(vector<int>& inorder, vector<int>& postorder) {
        unordered_map<int, int> index;
        for (int i = 0; i < (int)inorder.size(); ++i) index[inorder[i]] = i;
        int postIdx = (int)postorder.size() - 1;
        return build(inorder, postorder, 0, (int)inorder.size() - 1, postIdx, index);
    }

private:
    TreeNode* build(const vector<int>& inorder, const vector<int>& postorder,
                    int left, int right, int& postIdx, unordered_map<int, int>& index) {
        if (left > right) return nullptr;
        int rootVal = postorder[postIdx--];
        TreeNode* root = new TreeNode(rootVal);
        int mid = index[rootVal];
        root->right = build(inorder, postorder, mid + 1, right, postIdx, index);
        root->left = build(inorder, postorder, left, mid - 1, postIdx, index);
        return root;
    }
};

void printVec(const vector<int>& v) {
    cout << "[";
    for (size_t i = 0; i < v.size(); ++i) {
        if (v[i] == -1) cout << "null";
        else cout << v[i];
        if (i + 1 < v.size()) cout << ",";
    }
    cout << "]\n";
}

int main() {
    Solution sol;
    vector<int> in1 = {9, 3, 15, 20, 7};
    vector<int> post1 = {9, 15, 7, 20, 3};
    printVec(levelOrder(sol.buildTree(in1, post1)));

    vector<int> in2 = {2, 1};
    vector<int> post2 = {2, 1};
    printVec(levelOrder(sol.buildTree(in2, post2)));

    return 0;
}
```

## 6. Complexity

| Measure | Value | Simple reason |
|---|---:|---|
| Time | $O(n)$ | Each node is created once, and map lookup is instant. |
| Space | $O(n)$ | The map stores `n` values, and recursion (function calling itself) can go `n` deep in worst case. |

## 7. Edge Cases & Common Mistakes
- **Build right before left.** When reading postorder backward, the right subtree root comes before the left subtree root.
- **Forgetting the map.** Without it, searching in inorder makes the solution slow.
- **Duplicate values.** This method assumes all values are unique.
- **Wrong range boundaries.** Use `mid+1` to `right` for right side and `left` to `mid-1` for left side.

## 8. Pattern Family / Variations
- Construct Binary Tree from Preorder and Inorder (build left then right)
- Construct Binary Tree from Preorder and Postorder
- Serialize/Deserialize Binary Tree
- Convert Sorted Array to BST
- Build BST from preorder using bounds

## 9. Quick Revision Notes
- Last in postorder = current root.
- Find root in inorder to split left and right.
- Move backward in postorder: build right, then left.
- Use a value-to-index map for speed.

## 10. Interview Tips
- Say clearly: "Postorder gives root at the end; inorder gives the split."
- Mention you will build the right subtree first because of backward postorder order.
- Mention the map gives $O(1)$ lookup.
- Confirm values are unique before using this method.
