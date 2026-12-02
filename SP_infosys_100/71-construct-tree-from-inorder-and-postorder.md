# 71. Construct Tree from Inorder and Postorder

**Difficulty:** Medium | **Pattern:** Recursion + hashmap index | **One-line idea:** Postorder gives root from the end; inorder splits left and right subtrees.

## 1. Problem (simple words)

You are given two arrays: `inorder` and `postorder` traversal of the same binary tree. All values are unique. Build and return the original binary tree.

Input: `inorder`, `postorder` arrays.
Output: root of the reconstructed tree.
Constraints: `1 <= n <= 3000` typical, values unique.

## 2. Sample Input / Output

Example 1
```
Input: inorder = [9,3,15,20,7], postorder = [9,15,7,20,3]
Output: [3,9,20,null,null,15,7]
```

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

Take last postorder value as root. Find it in inorder by linear scan. Split arrays and recurse. Linear scan and slicing make it $O(n^2)$.

## 4. Optimal Approach (step by step)

Pattern: **recursion with inorder index map**.

- Postorder is `left,right,root` so last element is root.
- Inorder is `left,root,right` so root index splits subtrees.
- Consume postorder from the end: set root, build right subtree first, then left subtree.
- Use hashmap `value -> index` for $O(1)$ lookup.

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

| Measure | Value | Reason |
|---|---:|---|
| Time | $O(n)$ | Each node once; hashmap gives index in $O(1)$. |
| Space | $O(n)$ | Hashmap and recursion stack. |

## 7. Edge Cases & Common Mistakes
- Build right subtree before left when consuming postorder from end.
- Missing hashmap gives $O(n^2)$.
- Duplicate values break this method (problem states unique).
- Off-by-one in ranges causes wrong split.

## 8. Pattern Family / Variations
- Construct Binary Tree from Preorder and Inorder (build left then right)
- Construct Binary Tree from Preorder and Postorder
- Serialize/Deserialize Binary Tree
- Convert Sorted Array to BST
- Build BST from preorder using bounds

## 9. Quick Revision Notes
- Postorder last is root.
- Inorder splits left/right; hashmap for index.
- Consume from end: root, right, left.
- Time $O(n)$.

## 10. Interview Tips
- Draw inorder split; say "build right first" explicitly.
- Mention hashmap optimization.
- Confirm unique values.
