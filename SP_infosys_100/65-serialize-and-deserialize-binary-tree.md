# 65. Serialize and Deserialize Binary Tree

**Difficulty:** Hard | **Pattern:** BFS Level Order Encoding / Tree Reconstruction | **One-line idea:** Convert tree to a string with null markers, then rebuild it level by level.

## 1. Problem (simple words)
You need to design an algorithm to serialize and deserialize a binary tree.

- **Serialize:** convert a tree into a string.
- **Deserialize:** convert that string back to the same tree structure.

There is no single required format. Your deserialize must correctly rebuild the tree produced by your serialize.

**Input:** operations on a binary tree / encoded string.  
**Output:** encoded string or reconstructed tree root.  
**Constraints:** number of nodes in `[0, 10^4]`, node values in `[-1000, 1000]`.

## 2. Sample Input / Output

### Example 1
```
Input:  root = [1,2,3,null,null,4,5]
Output: [1,2,3,null,null,4,5]
```
**Explanation:** Serialize turns the tree into a string. Deserialize reads that string and rebuilds the same tree.

### Example 2
```
Input:  root = []
Output: []
```
**Explanation:** An empty tree serializes to an empty representation and deserializes back to null.

## 3. Brute Force Idea
Store preorder values only. But without null markers, you cannot uniquely rebuild a general binary tree. Another brute force is to store full structure with indexes, but that can be verbose. The key is to include nulls so structure is unambiguous.

## 4. Optimal Approach (step by step)
**Pattern:** Level-order BFS with null markers.

**Intuition:** BFS visits nodes level by level. If we also record `null` for missing children, the string captures both values and structure.

**Why it works:** During deserialization, the first value is root. Then for each node in queue, next two tokens are its left and right children. This exactly reconstructs the original tree.

**Dry run (Example 1):**
| Token stream | Queue front | Assign |
|--------------|-------------|--------|
| [1,2,3,null,null,4,5] | 1 | left=2,right=3 |
| remaining | 2 | left=null,right=null |
| remaining | 3 | left=4,right=5 |
| remaining | 4,5 | no children |

**Steps:**
- Serialize: BFS, append value or `#` for null, join by commas.
- Deserialize: split tokens; if first is `#`, return None.
- Create root, queue it. For each node, read two tokens for left/right.
- Append created children to queue.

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

vector<int> treeToLevelOrder(TreeNode* root) {
    if (!root) return {};
    queue<TreeNode*> q;
    q.push(root);
    vector<int> result;
    while (!q.empty()) {
        TreeNode* node = q.front();
        q.pop();
        if (node) {
            result.push_back(node->val);
            q.push(node->left);
            q.push(node->right);
        } else {
            result.push_back(-1); // null marker for display
        }
    }
    while (!result.empty() && result.back() == -1) result.pop_back();
    return result;
}

class Codec {
public:
    string serialize(TreeNode* root) {
        if (!root) return "#";
        queue<TreeNode*> q;
        q.push(root);
        vector<string> tokens;
        while (!q.empty()) {
            TreeNode* node = q.front();
            q.pop();
            if (!node) {
                tokens.push_back("#");
            } else {
                tokens.push_back(to_string(node->val));
                q.push(node->left);
                q.push(node->right);
            }
        }
        while (!tokens.empty() && tokens.back() == "#") tokens.pop_back();
        string out;
        for (size_t i = 0; i < tokens.size(); ++i) {
            if (i) out += ",";
            out += tokens[i];
        }
        return out;
    }

    TreeNode* deserialize(const string& data) {
        if (data.empty() || data == "#") return nullptr;
        vector<string> tokens = split(data, ',');
        TreeNode* root = new TreeNode(stoi(tokens[0]));
        queue<TreeNode*> q;
        q.push(root);
        size_t i = 1;
        while (!q.empty() && i < tokens.size()) {
            TreeNode* node = q.front();
            q.pop();
            if (i < tokens.size()) {
                if (tokens[i] != "#") {
                    node->left = new TreeNode(stoi(tokens[i]));
                    q.push(node->left);
                }
                ++i;
            }
            if (i < tokens.size()) {
                if (tokens[i] != "#") {
                    node->right = new TreeNode(stoi(tokens[i]));
                    q.push(node->right);
                }
                ++i;
            }
        }
        return root;
    }

private:
    static vector<string> split(const string& s, char delim) {
        vector<string> parts;
        string cur;
        for (char c : s) {
            if (c == delim) {
                parts.push_back(cur);
                cur.clear();
            } else {
                cur.push_back(c);
            }
        }
        parts.push_back(cur);
        return parts;
    }
};

void printLevelOrder(const vector<int>& v) {
    cout << "[";
    for (size_t i = 0; i < v.size(); ++i) {
        if (v[i] == -1) cout << "null";
        else cout << v[i];
        if (i + 1 < v.size()) cout << ",";
    }
    cout << "]\n";
}

int main() {
    Codec codec;

    TreeNode* root1 = buildTree({1, 2, 3, -1, -1, 4, 5});
    string data1 = codec.serialize(root1);
    TreeNode* rebuilt1 = codec.deserialize(data1);
    printLevelOrder(treeToLevelOrder(rebuilt1)); // [1,2,3,null,null,4,5]

    TreeNode* root2 = buildTree({});
    string data2 = codec.serialize(root2);
    TreeNode* rebuilt2 = codec.deserialize(data2);
    printLevelOrder(treeToLevelOrder(rebuilt2)); // []

    return 0;
}
```

## 6. Complexity

| Type | Value | Reason |
|------|-------|--------|
| Time | O(n) | Serialize and deserialize each visit every node once. |
| Space | O(n) | Encoded tokens, queue, and reconstructed tree nodes. |

## 7. Edge Cases & Common Mistakes
- Empty tree must serialize and deserialize correctly.
- Node values can be negative; splitting by comma is safer than fixed-width parsing.
- Forgetting null markers makes structure ambiguous.
- During deserialize, consume tokens in order for left then right child.
- Be careful not to append children for null nodes.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Serialize and Deserialize BST** - BST property allows preorder without null markers - rebuild using bounds.
- **Encode and Decode N-ary Tree** - nodes have many children - include child count or delimiter format.
- **Construct Binary Tree from Preorder and Inorder** - rebuild from two traversals - recursion + hashmap index.
- **Construct Binary Tree from Inorder and Postorder** - another two-traversal rebuild - recursion from back.
- **Flatten Binary Tree to Linked List** - change structure in-place - preorder pointer rewiring.
- **Verify Preorder Serialization of a Binary Tree** - check if string is valid - slot counting.
- **Subtree of Another Tree** - compare structures - serialization or tree matching.
- **Find Duplicate Subtrees** - same subtree appears multiple times - serialize subtree + hashmap.
- **Deserialize to compact array / reverse format** - change encoding format - same structure principle, different parser.

## 9. Quick Revision Notes
- Serialization needs both values and structure (nulls or equivalent).
- BFS level-order is easy to implement and explain.
- Deserialize uses queue: pop node, assign next two tokens.
- BST can be optimized because ordering gives structure.
- Same serialization idea helps detect duplicate subtrees.

## 10. Interview Tips
- State your format clearly before coding (example: comma-separated, `#` for null).
- Mention that format choice is flexible if encode/decode are consistent.
- Walk through one serialize and one deserialize example.
- Time budget: 5 min format design, 10 min code, 3 min edge cases.
