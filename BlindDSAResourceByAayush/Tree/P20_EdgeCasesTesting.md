# P20 — Tree Edge Cases and Testing

## Must test
- empty tree `None`
- single node
- skewed left / skewed right
- complete/perfect tree
- duplicates
- negative values
- target not found
- LCA where one node is ancestor
- deep tree (recursion limit)

## Snippets

```python
# recursion limit
import sys
sys.setrecursionlimit(10**7)
```

```python
# empty
root=None
# single
class Node:
    def __init__(self,v): self.val=v; self.left=self.right=None
root=Node(1)
```

```python
# skewed
root=Node(1); root.left=Node(2); root.left.left=Node(3)
```

## Checklist
- null before property access
- leaf condition `not node.left and not node.right`
- BST uses range, not just child compare
- path problems backtrack properly
- global ans initialized correctly for negatives
