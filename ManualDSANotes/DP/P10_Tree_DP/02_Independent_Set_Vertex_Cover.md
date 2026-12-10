# 2. Independent Set / Vertex Cover / Camera / Coloring

## 1. Maximum Weight Independent Set in Tree
No two adjacent nodes selected.
`take[u]=w[u]+sum(skip[v])`
`skip[u]=sum(max(take[v],skip[v]))`

## 2. Minimum Vertex Cover in Tree
Pick minimum nodes so every edge covered.
`cover[u]=1+sum(min(cover[v],notCover[v]))`
`notCover[u]=sum(cover[v])`

## 3. Binary Tree Cameras (LC 968)
States: covered+camera, covered+no camera, not covered.
Greedy/DP.

## 4. Question bank
- House Robber III (LC 337)
- GFG Maximum sum of Non-adjacent nodes
- GFG Vertex Cover of Binary Tree
- LC 968 Binary Tree Cameras
- LC 2566? no, not.
- Tree coloring with constraints
- Minimum path to cover all nodes

## 5. Edge cases
- leaf nodes
- node value negative
- empty
- chain tree

## 6. Pattern
Two states per node: selected/not selected.
