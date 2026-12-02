# 65. Serialize and Deserialize Binary Tree

**Difficulty:** Hard | **Pattern:** BFS Level Order Encoding | **One-line idea:** Turn the tree into a string with empty spots marked, then rebuild it level by level.

## 1. Problem (simple words)

You need two jobs:

- **Serialize:** convert a binary tree into a string.
- **Deserialize:** convert that string back into the same tree.

The format of the string is up to you. The important thing is that deserialize rebuilds the exact same tree structure.

**Real-life example:** Imagine packing a Lego model into a box with an instruction sheet. Serialize is writing the instruction sheet. Deserialize is rebuilding the same model from that sheet.

**What we need to return:** Serialize returns a string. Deserialize returns the tree root.

**Input/constraints in plain words:**
- Tree can be empty.
- Tree can have up to 10,000 nodes.
- Node values can be from -1000 to 1000.
- Missing children must be remembered, otherwise structure is lost.

## 2. Sample Input / Output

### Example 1
```
Input:  root = [1,2,3,null,null,4,5]
Output: [1,2,3,null,null,4,5]
```
**Explanation:** The tree becomes a string. Reading that string builds the same tree back.

### Example 2
```
Input:  root = []
Output: []
```
**Explanation:** An empty tree gives empty output, and deserializing gives null.

## 3. Brute Force Idea

You might store only node values in preorder. But without marking missing children, many different trees can look the same. That means you cannot rebuild the exact tree. So we must include null/empty markers.

## 4. Optimal Approach (step by step)

### The simple idea

Walk through the tree level by level (BFS - Breadth First Search, visiting level by level). Write each value into a string. If a child is missing, write a marker like `#`. To rebuild, read tokens in order and attach children to nodes in the same queue order.

### Real-life analogy

Think of saving a family tree chart row by row. If a spot is empty, you still write "empty" so nobody guesses wrong later. When rebuilding, you read row by row and connect children in the same order.

### Step-by-step procedure

1. **Serialize - handle empty.** If root is null, return `"#"`.
2. **Serialize - BFS.** Put root in a queue. Pop nodes one by one. If node exists, record its value and push left and right children (even if null). If node is null, record `#`.
3. **Serialize - clean and join.** Remove extra trailing `#` markers for compactness. Join tokens with commas.
4. **Deserialize - handle empty.** If data is `#` or empty, return null.
5. **Deserialize - rebuild.** Split string by commas. First token is root. Put root in queue. For each node in queue, read next token as left child and next as right child. If token is not `#`, create node, attach it, and push into queue.

### Small example: see data change

Example 1: tree `[1,2,3,null,null,4,5]`

| Step | Queue front | Token(s) read | Action | Tree built so far |
|------|-------------|---------------|--------|-------------------|
| 1 | - | "1" | Create root 1 | 1 |
| 2 | 1 | "2","3" | 1.left=2, 1.right=3 | 1 -> 2,3 |
| 3 | 2 | "#","#" | 2 has no children | 1 -> 2,3 |
| 4 | 3 | "4","5" | 3.left=4, 3.right=5 | 1 -> 2,3; 3 -> 4,5 |
| 5 | 4,5 | - | no more tokens needed | complete |

### Pseudo-code

```text
serialize(root):
    if root is null: return "#"
    queue = [root]
    tokens = []
    while queue not empty:
        node = queue.pop_front()
        if node is null:
            tokens.add("#")
        else:
            tokens.add(node.val)
            queue.push(node.left)
            queue.push(node.right)
    remove trailing "#"
    return join tokens by comma

deserialize(data):
    if data is "#": return null
    tokens = split data by comma
    root = new Node(tokens[0])
    queue = [root]
    i = 1
    while queue not empty:
        node = queue.pop_front()
        if tokens[i] != "#": node.left = new Node(tokens[i]); queue.push(node.left)
        i++
        if tokens[i] != "#": node.right = new Node(tokens[i]); queue.push(node.right)
        i++
    return root
```

### Why this is easy to remember

- **Write nulls too** -> structure is saved.
- **BFS = level by level** -> easy order.
- **Queue rebuilds in same order** -> left then right.
- **Comma split is safe** -> works for negative numbers.
- **Same format in, same format out** -> serialize and deserialize match.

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

| Type | Value | Simple reason |
|------|-------|---------------|
| Time | O(n) | We visit every node once while saving and once while rebuilding. |
| Space | O(n) | String/tokens, queue, and rebuilt tree all can take space proportional to nodes. |

## 7. Edge Cases & Common Mistakes

- **Empty tree:** must handle null correctly.
- **Negative values:** use comma splitting, not fixed character positions.
- **Missing null markers:** structure becomes ambiguous.
- **Wrong child order:** always read/attach left, then right.
- **Pushing children of null nodes:** do not create real children for null markers.

## 8. Pattern Family / Variations (important - cover many similar questions)

- **Serialize and Deserialize BST** - BST order lets you skip some null markers.
- **Encode and Decode N-ary Tree** - each node can have many children.
- **Construct Binary Tree from Preorder and Inorder** - rebuild using two traversals.
- **Verify Preorder Serialization of a Binary Tree** - check if encoded string is valid.
- **Find Duplicate Subtrees** - serialize subtrees and compare strings.
- **Subtree of Another Tree** - compare structure and values.
- **Flatten Binary Tree to Linked List** - reshape tree structure.
- **Serialize with DFS preorder** - another valid format; include nulls.

## 9. Quick Revision Notes

- Saving structure needs null markers or equivalent info.
- Level-order BFS is simple to explain.
- Deserialize uses a queue: pop node, assign left, assign right.
- Same format must be used on both sides.
- Duplicate subtree problems often reuse serialization idea.

## 10. Interview Tips

- Clearly state your format before coding, for example: "comma separated, `#` for null".
- Walk through a small tree including nulls.
- Mention that many formats are correct if encode/decode agree.
- Handle empty tree as your first test.