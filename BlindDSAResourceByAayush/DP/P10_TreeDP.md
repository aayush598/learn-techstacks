# P10 — Tree DP

## Pattern
Tree has no cycle. Root it and compute DP from children to parent.
Common states:
- `dp[u]` = answer for subtree of u
- `dp[u][0/1]` = not-take / take

---

## 1) Maximum Sum of Non-Adjacent Nodes (House Robber III)

### Question
Pick nodes with maximum sum such that no two adjacent (parent-child) nodes are picked.

### Input
Tree:
```
    1
   / \
  2   3
   \   \
    4   5
```

### Output
`11` (pick 4+5+2? wait: 4 + 5 + 1? can't pick 1 and 2/3. Best: 1+4+5=10 or 3+4+2? no 3 adjacent to 5. Best is 4+5+2? 2 adjacent to 4 no. Valid: {1,4,5}=10, {2,3}=5, {3,4}=7, {2,5}=7. So 10.)

### Procedure
For each node return `(skip, take)`.
- node 4: (0,4)
- node 5: (0,5)
- node 2: skip=max(0,4)=4, take=2+0=2 => (4,2)
- node 3: skip=max(0,5)=5, take=3+0=3 => (5,3)
- node 1: skip=max(4,2)+max(5,3)=4+5=9, take=1+4+5=10 => answer 10

```python
class Node:
    def __init__(self, val, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right


def max_sum_non_adjacent_nodes(root):
    # returns (best_if_skip_node, best_if_take_node)
    def dfs(node):
        if not node:
            return (0, 0)

        left_skip, left_take = dfs(node.left)
        right_skip, right_take = dfs(node.right)

        # if we take this node, children cannot be taken
        take_this = node.val + left_skip + right_skip

        # if we skip this node, children may be taken or skipped
        skip_this = max(left_skip, left_take) + max(right_skip, right_take)

        return (skip_this, take_this)

    skip_root, take_root = dfs(root)
    return max(skip_root, take_root)


# Example
root = Node(1, Node(2, None, Node(4)), Node(3, None, Node(5)))
print(max_sum_non_adjacent_nodes(root))  # 10
```

---

## 2) Diameter of Binary Tree

### Question
Longest path (number of edges) between any two nodes.

### Input
```
    1
   / \
  2   3
 / \
4   5
```

### Output
`3` (path 4-2-1-3)

### Procedure
For each node, height = 1 + max(left height, right height). Diameter candidate = left_h + right_h.

| node | left_h | right_h | candidate |
|---|---:|---:|---:|
|4|0|0|0|
|5|0|0|0|
|2|1|1|2|
|3|0|0|0|
|1|2|1|3|

```python
class Node:
    def __init__(self, val, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right


def tree_diameter(root):
    best_diameter = 0

    def height(node):
        nonlocal best_diameter
        if not node:
            return 0

        left_height = height(node.left)
        right_height = height(node.right)

        # path passing through this node
        best_diameter = max(best_diameter, left_height + right_height)

        return 1 + max(left_height, right_height)

    height(root)
    return best_diameter


# Example
root = Node(1, Node(2, Node(4), Node(5)), Node(3))
print(tree_diameter(root))  # 3
```

---

## 3) Binary Tree Maximum Path Sum

### Question
Maximum path sum where path can start/end at any node.

### Input
```
   -10
   / \
  9  20
    /  \
   15   7
```

### Output
`42` (15 + 20 + 7)

### Procedure
For node, best gain upward = node.val + max(0,left_gain,right_gain).
Path through node = node.val + max(0,left) + max(0,right).

| node | through-node path |
|---|---:|
|9|9|
|15|15|
|7|7|
|20|15+20+7=42|
|-10|-10+9+42? no, up gain from 20 side is 35, so through root 9 + (-10) + 35 = 34|

Answer 42.

```python
class Node:
    def __init__(self, val, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right


def max_path_sum(root):
    ans = float('-inf')

    def gain(node):
        nonlocal ans
        if not node:
            return 0
        left = max(0, gain(node.left))
        right = max(0, gain(node.right))
        ans = max(ans, node.val + left + right)
        return node.val + max(left, right)

    gain(root)
    return ans


root = Node(-10, Node(9), Node(20, Node(15), Node(7)))
print(max_path_sum(root))  # 42
```

---

## 4) DP on Tree (subtree size)

### Question
For each node in a rooted tree, find subtree size.

### Input
`n=5, edges=[(1,2),(1,3),(2,4),(2,5)], root=1`

### Output
`size[1]=5, size[2]=3, size[3]=1, size[4]=1, size[5]=1`

### Procedure
DFS from root. `size[u] = 1 + sum(size[v])`.

```python
import sys
sys.setrecursionlimit(10**7)

def subtree_sizes(n, edges, root):
    g = [[] for _ in range(n + 1)]
    for u, v in edges:
        g[u].append(v)
        g[v].append(u)
    size = [0] * (n + 1)

    def dfs(u, p):
        size[u] = 1
        for v in g[u]:
            if v == p:
                continue
            dfs(v, u)
            size[u] += size[v]

    dfs(root, 0)
    return size[1:]


print(subtree_sizes(5, [(1,2),(1,3),(2,4),(2,5)], 1))
# [5, 3, 1, 1, 1]
```

---

## 5) Rerooting DP (Sum of distances in tree)

### Question
For every node, compute sum of distances to all other nodes.

### Input
`n=6, edges=[[0,1],[0,2],[2,3],[2,4],[2,5]]`

### Output
`[8,12,6,10,10,10]`

### Procedure
1. Root at 0: compute `count` (subtree size) and `dist_sum[0]`.
2. Reroot: when moving root from u to v, nodes in v subtree get closer by 1, others farther by 1.
`dist_sum[v] = dist_sum[u] - count[v] + (n - count[v])`

```python
import sys
sys.setrecursionlimit(10**7)

def sum_of_distances(n, edges):
    g = [[] for _ in range(n)]
    for u, v in edges:
        g[u].append(v)
        g[v].append(u)
    count = [1] * n
    ans = [0] * n

    def dfs(u, p):
        for v in g[u]:
            if v == p:
                continue
            dfs(v, u)
            count[u] += count[v]
            ans[u] += ans[v] + count[v]

    def dfs2(u, p):
        for v in g[u]:
            if v == p:
                continue
            ans[v] = ans[u] - count[v] + (n - count[v])
            dfs2(v, u)

    dfs(0, -1)
    dfs2(0, -1)
    return ans


print(sum_of_distances(6, [[0,1],[0,2],[2,3],[2,4],[2,5]]))
# [8, 12, 6, 10, 10, 10]
```

---

## 6) Maximum Independent Set on Tree

### Question
Pick nodes with max total weight, no two adjacent.

### Input
weights by node: 1-based `[0,1,2,3,4,5]`, edges `1-2,1-3,2-4,2-5`

### Output
`13` (pick 1,4,5,3 => 1+4+5+3)

### Procedure
`take[u]=w[u]+sum(skip[v])`, `skip[u]=sum(max(take[v],skip[v]))`.

```python
import sys
sys.setrecursionlimit(10**7)

def max_independent_set(n, weights, edges, root=1):
    g=[[] for _ in range(n+1)]
    for u,v in edges: g[u].append(v); g[v].append(u)
    def dfs(u,p):
        take=weights[u]; skip=0
        for v in g[u]:
            if v==p: continue
            t,s=dfs(v,u)
            take+=s
            skip+=max(t,s)
        return take,skip
    return max(dfs(root,0))

print(max_independent_set(5,[0,1,2,3,4,5],[(1,2),(1,3),(2,4),(2,5)]))  # 13
```

---

## 7) Tree DP with K Constraint (select K nodes)

### Question
Pick k nodes in line tree to maximize sum, no adjacent (small example).

### Input
`nums=[5,2,1,7,3], k=2`

### Output
`12`

### Procedure
Tree/line DP with dimension k.

```python
def max_non_adjacent_k(nums,k):
    n=len(nums)
    NEG=-10**9
    dp=[[[NEG,NEG] for _ in range(k+1)] for __ in range(n)]
    # dp[i][j][0/1]=max using 0..i pick j, last not picked/picked
    dp[0][0][0]=0; dp[0][1][1]=nums[0]
    for i in range(1,n):
        for j in range(k+1):
            dp[i][j][0]=max(dp[i-1][j][0],dp[i-1][j][1])
            if j>0 and dp[i-1][j-1][0]!=NEG:
                dp[i][j][1]=dp[i-1][j-1][0]+nums[i]
    return max(dp[n-1][k][0],dp[n-1][k][1])

print(max_non_adjacent_k([5,2,1,7,3],2))  # 12
```
