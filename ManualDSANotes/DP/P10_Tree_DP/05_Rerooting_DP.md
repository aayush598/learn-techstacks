# 5. Rerooting DP

## 1. Problem
Need answer for every node as root.

## 2. Two DFS
1. DFS1 root at 0: compute dpDown[u], size.
2. DFS2 move root from u to child v: adjust contribution.

## 3. Question bank
- LC 834 Sum of Distances in Tree
- LC 2581 Count Number of Possible Root Nodes
- GFG Maximum sum of nodes with no two adjacent (all roots not same)
- Tree distances I/II (CSES)
- count paths/nodes in each direction

## 4. Template
```python
def dfs1(u,p):
  for v in g[u]:
    if v==p: continue
    dfs1(v,u)
    # add v subtree to u

def dfs2(u,p):
  ans[u]=dp[u]
  for v in g[u]:
    if v==p: continue
    # reroot u->v
    remove(v); add(u)
    dfs2(v,u)
    remove(u); add(v)
```

## 5. Edge cases
- n==1
- non-invertible merge
- use add/remove carefully
