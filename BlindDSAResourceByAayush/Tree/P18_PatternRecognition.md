# P18 — Tree Pattern Recognition

| If problem asks... | Pattern |
|---|---|
| visit all nodes | DFS/BFS traversal |
| level wise | BFS queue |
| root-to-leaf | DFS path/backtracking |
| max depth/diameter | bottom-up height |
| sorted tree operations | BST property |
| common ancestor | LCA |
| distance k from node | parent pointers + BFS |
| path sum anywhere | prefix sums on tree / DFS |
| select non-adjacent nodes | tree DP (take/skip) |
| answer for every root | rerooting DP |
| Kth ancestor | binary lifting |
| subtree range query | Euler tour + BIT/segment tree |
| prefix strings | Trie |

## Example: recognize "bottom-up"
- "height", "diameter", "balanced", "max path sum" => return info from children.

## Example: recognize "top-down"
- "good nodes", "path constraints from root" => pass state down.

## Quick template

```python
# bottom-up
def dfs(node):
    if not node: return base
    left=dfs(node.left); right=dfs(node.right)
    ans.update(combine(node,left,right))
    return return_to_parent(node,left,right)
```
