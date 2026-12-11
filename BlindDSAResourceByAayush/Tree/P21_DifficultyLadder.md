# P21 — Difficulty Ladder

## Easy
1. Max depth
2. Inorder/preorder/postorder
3. Symmetric tree
4. Invert tree
5. Path sum

## Medium
1. Level order / zigzag
2. Validate BST
3. LCA binary tree
4. Build tree from traversals
5. Kth smallest BST

## Hard
1. Binary tree max path sum
2. Serialize/deserialize
3. Binary tree cameras
4. Recover BST
5. Vertical order with sorting

## Expert
1. Rerooting DP
2. Binary lifting LCA
3. HLD + segment tree
4. Morris traversal
5. Tree DP + knapsack/bitmask

## Solved sample

### Question
Validate BST.

### Input
`[5,1,4,null,null,3,6]`

### Output
`False`

```python
class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right

def is_valid(root,lo=float('-inf'),hi=float('inf')):
    if not root: return True
    if not (lo<root.val<hi): return False
    return is_valid(root.left,lo,root.val) and is_valid(root.right,root.val,hi)

root=Node(5,Node(1),Node(4,Node(3),Node(6)))
print(is_valid(root))  # False
```
