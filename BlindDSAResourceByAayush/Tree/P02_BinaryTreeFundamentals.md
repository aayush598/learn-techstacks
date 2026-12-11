# P02 — Binary Tree Fundamentals

---

## 1) Insert/Search in binary tree (level order insert)

### Question
Insert nodes and search a value.

### Input
insert `1,2,3,4,5,6`, search `5`

### Output
`True`

```python
from collections import deque
class Node:
    def __init__(self,val,left=None,right=None):
        self.val=val; self.left=left; self.right=right

def insert_level_order(root,val):
    if not root: return Node(val)
    q=deque([root])
    while q:
        n=q.popleft()
        if not n.left: n.left=Node(val); return root
        else: q.append(n.left)
        if not n.right: n.right=Node(val); return root
        else: q.append(n.right)

def search(root,target):
    if not root: return False
    if root.val==target: return True
    return search(root.left,target) or search(root.right,target)

root=None
for x in [1,2,3,4,5,6]: root=insert_level_order(root,x)
print(search(root,5))  # True
```

---

## 2) Check identical trees

### Question
Are two trees same in structure and values?

### Input
`[1,2,3]` and `[1,2,3]`

### Output
`True`

```python
class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right

def is_same(a,b):
    if not a and not b: return True
    if not a or not b: return False
    return a.val==b.val and is_same(a.left,b.left) and is_same(a.right,b.right)

a=Node(1,Node(2),Node(3)); b=Node(1,Node(2),Node(3))
print(is_same(a,b))  # True
```

---

## 3) Symmetric Tree

### Question
Is tree mirror of itself?

### Input
`[1,2,2,3,4,4,3]`

### Output
`True`

```python
class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right

def is_mirror(a,b):
    if not a and not b: return True
    if not a or not b: return False
    return a.val==b.val and is_mirror(a.left,b.right) and is_mirror(a.right,b.left)

root=Node(1,Node(2,Node(3),Node(4)),Node(2,Node(4),Node(3)))
print(is_mirror(root.left,root.right))  # True
```

---

## 4) Diameter of Binary Tree

### Question
Longest path (edges) between any two nodes.

### Input
`1-2-4, 1-2-5, 1-3`

### Output
`3`

```python
class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right

def diameter(root):
    ans=0
    def h(n):
        nonlocal ans
        if not n: return 0
        l=h(n.left); r=h(n.right)
        ans=max(ans,l+r)
        return 1+max(l,r)
    h(root); return ans

root=Node(1,Node(2,Node(4),Node(5)),Node(3))
print(diameter(root))  # 3
```

---

## 5) Balanced Binary Tree

### Question
Check if height-balanced.

### Input
`[3,9,20,null,null,15,7]`

### Output
`True`

```python
class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right

def is_balanced(root):
    def dfs(n):
        if not n: return 0
        l=dfs(n.left); r=dfs(n.right)
        if l==-1 or r==-1 or abs(l-r)>1: return -1
        return 1+max(l,r)
    return dfs(root)!=-1

root=Node(3,Node(9),Node(20,Node(15),Node(7)))
print(is_balanced(root))  # True
```
