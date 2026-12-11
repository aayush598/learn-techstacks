# P01 — Tree Fundamentals

---

## 1) Build and traverse a basic binary tree

### Question
Create a binary tree and print preorder/inorder/postorder.

### Input
`      1
     / \
    2   3
   / \
  4   5`

### Output
Preorder `[1,2,4,5,3]`, Inorder `[4,2,5,1,3]`, Postorder `[4,5,2,3,1]`

### Procedure
Visit root/left/right in different orders.

```python
class Node:
    def __init__(self,val,left=None,right=None):
        self.val=val; self.left=left; self.right=right

root=Node(1,Node(2,Node(4),Node(5)),Node(3))

def preorder(n):
    return [] if not n else [n.val]+preorder(n.left)+preorder(n.right)

def inorder(n):
    return [] if not n else inorder(n.left)+[n.val]+inorder(n.right)

def postorder(n):
    return [] if not n else postorder(n.left)+postorder(n.right)+[n.val]

print(preorder(root))   # [1,2,4,5,3]
print(inorder(root))    # [4,2,5,1,3]
print(postorder(root))  # [4,5,2,3,1]
```

---

## 2) Height and Depth

### Question
Find height of tree and depth of a node.

### Input
same tree

### Output
height `3` (nodes count) or `2` edges

```python
class Node:
    def __init__(self,val,left=None,right=None):
        self.val=val; self.left=left; self.right=right

def height(node):
    if not node: return 0
    return 1+max(height(node.left), height(node.right))

def depth(root,target,d=0):
    if not root: return -1
    if root.val==target: return d
    left=depth(root.left,target,d+1)
    if left!=-1: return left
    return depth(root.right,target,d+1)

root=Node(1,Node(2,Node(4),Node(5)),Node(3))
print(height(root))      # 3
print(depth(root,5))     # 2
```

---

## 3) Count nodes / leaves / internal nodes

### Question
Count total, leaf, internal nodes.

### Input
tree above

### Output
total `5`, leaves `3`, internal `2`

```python
class Node:
    def __init__(self,val,left=None,right=None):
        self.val=val; self.left=left; self.right=right

def count_nodes(n): return 0 if not n else 1+count_nodes(n.left)+count_nodes(n.right)

def count_leaves(n):
    if not n: return 0
    if not n.left and not n.right: return 1
    return count_leaves(n.left)+count_leaves(n.right)

root=Node(1,Node(2,Node(4),Node(5)),Node(3))
print(count_nodes(root))  # 5
print(count_leaves(root)) # 3
print(count_nodes(root)-count_leaves(root)) # 2
```

---

## 4) Min/Max in binary tree

### Question
Find min and max value.

### Input
`[1,2,3,4,5]`

### Output
`(1,5)`

```python
class Node:
    def __init__(self,val,left=None,right=None):
        self.val=val; self.left=left; self.right=right

def min_max(root):
    if not root: return (float('inf'), float('-inf'))
    lmin,lmax=min_max(root.left)
    rmin,rmax=min_max(root.right)
    return (min(root.val,lmin,rmin), max(root.val,lmax,rmax))

root=Node(1,Node(2,Node(4),Node(5)),Node(3))
print(min_max(root))  # (1,5)
```
