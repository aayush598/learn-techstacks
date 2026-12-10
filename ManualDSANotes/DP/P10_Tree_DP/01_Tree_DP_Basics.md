# 1. Tree DP Basics

## 1. Pattern
Tree has no cycles. Root it (or use arbitrary root). DP value of node comes from children.

## 2. DFS template
```python
import sys
sys.setrecursionlimit(10**7)

def dfs(u, p):
    dp[u] = base
    for v in g[u]:
        if v == p: continue
        dfs(v,u)
        dp[u] = combine(dp[u], dp[v])
```

## 3. Common states
- `dp[u]` = answer for subtree rooted at u
- `dp[u][0/1]` = not taken/taken
- `dp[u][k]` = using k nodes in subtree

## 4. Question bank

### A) Maximum sum of non-adjacent nodes (GFG/House Robber III LC 337)
```python
def rob(root):
    def dfs(node):
        if not node: return (0,0) # (skip,take)
        ls,lt = dfs(node.left)
        rs,rt = dfs(node.right)
        take = node.val + ls + rs
        skip = max(ls,lt) + max(rs,rt)
        return (skip,take)
    return max(dfs(root))
```

### B) Diameter of Binary Tree (LC 543)
height DP.

### C) Binary Tree Maximum Path Sum (LC 124)
gain = max(0,left,right)+val.

### D) Longest path in tree (tree diameter)

### E) Subtree sum / size
`size[u]=1+sum(size[v])`.

### F) Count nodes in subtree satisfying property

### G) DP on trees with values
max/min path from node down.

### H) LC 834 Sum of Distances in Tree (rerooting)

### I) LC 968 Binary Tree Cameras

### J) LC 979 Distribute Coins in Binary Tree

## 5. Edge cases
- empty tree
- single node
- skewed tree
- negative values
- Python recursion limit
- n can be 10^5 => iterative DFS in Python

## 6. Identify
"subtree", "parent-child", "no adjacent in tree", "rooted tree", "path in tree".
