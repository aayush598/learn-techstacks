# P06 — Binary Search Tree (BST)

## BST Property
Left subtree values < node < right subtree values (or <= depending on definition).

---

## 1) Search in BST

### Question
Find if target exists.

### Input
root=[4,2,7,1,3], target=2

### Output
subtree rooted at 2

```python
class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right

def search_bst(root,val):
    if not root or root.val==val: return root
    return search_bst(root.left,val) if val<root.val else search_bst(root.right,val)

root=Node(4,Node(2,Node(1),Node(3)),Node(7))
print(search_bst(root,2).val)  # 2
```

---

## 2) Insert into BST

### Question
Insert value and return root.

### Input
root=[4,2,7,1,3], val=5

### Output
`[4,2,7,1,3,5]`

```python
class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right

def insert(root,val):
    if not root: return Node(val)
    if val<root.val: root.left=insert(root.left,val)
    elif val>root.val: root.right=insert(root.right,val)
    return root

root=Node(4,Node(2,Node(1),Node(3)),Node(7))
root=insert(root,5)
print(root.right.left.val)  # 5
```

---

## 3) Delete in BST

### Question
Delete a key from BST.

### Input
root=[5,3,6,2,4,null,7], key=3

### Output
`[5,4,6,2,null,null,7]` (one valid)

```python
class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right

def min_node(n):
    while n.left: n=n.left
    return n

def delete_node(root,key):
    if not root: return None
    if key<root.val: root.left=delete_node(root.left,key)
    elif key>root.val: root.right=delete_node(root.right,key)
    else:
        if not root.left: return root.right
        if not root.right: return root.left
        succ=min_node(root.right)
        root.val=succ.val
        root.right=delete_node(root.right,succ.val)
    return root

root=Node(5,Node(3,Node(2),Node(4)),Node(6,None,Node(7)))
root=delete_node(root,3)
print(root.left.val)  # 4
```

---

## 4) Validate BST

### Question
Check if valid BST.

### Input
`[2,1,3]`

### Output
`True`

```python
class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right

def is_valid_bst(root,lo=float('-inf'),hi=float('inf')):
    if not root: return True
    if not (lo < root.val < hi): return False
    return is_valid_bst(root.left,lo,root.val) and is_valid_bst(root.right,root.val,hi)

root=Node(2,Node(1),Node(3))
print(is_valid_bst(root))  # True
```

---

## 5) Kth Smallest in BST

### Question
Find kth smallest element.

### Input
root=[3,1,4,null,2], k=1

### Output
`1`

```python
class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right

def kth_smallest(root,k):
    st=[]; cur=root
    while cur or st:
        while cur: st.append(cur); cur=cur.left
        cur=st.pop(); k-=1
        if k==0: return cur.val
        cur=cur.right

root=Node(3,Node(1,None,Node(2)),Node(4))
print(kth_smallest(root,1))  # 1
```

---

## 6) LCA in BST

### Question
Find LCA of two nodes in BST.

### Input
root=[6,2,8,0,4,7,9,null,null,3,5], p=2,q=8

### Output
`6`

```python
class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right

def lca_bst(root,p,q):
    cur=root
    while cur:
        if p<cur.val and q<cur.val: cur=cur.left
        elif p>cur.val and q>cur.val: cur=cur.right
        else: return cur

root=Node(6,Node(2,Node(0),Node(4,Node(3),Node(5))),Node(8,Node(7),Node(9)))
print(lca_bst(root,2,8).val)  # 6
```

---

## 7) Floor and Ceil in BST

### Question
Find floor and ceil of key.

### Input
root=[8,4,12,2,6,10,14], key=5

### Output
floor `4`, ceil `6`

```python
class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right

def floor_ceil(root,key):
    floor=ceil=None; cur=root
    while cur:
        if cur.val==key: return key,key
        if key<cur.val: ceil=cur.val; cur=cur.left
        else: floor=cur.val; cur=cur.right
    return floor,ceil

root=Node(8,Node(4,Node(2),Node(6)),Node(12,Node(10),Node(14)))
print(floor_ceil(root,5))  # (4,6)
```

---

## 8) Two Sum in BST

### Question
Find if two nodes sum to target.

### Input
root=[5,3,6,2,4,null,7], k=9

### Output
`True`

```python
class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right

def find_target(root,k):
    seen=set()
    def dfs(n):
        if not n: return False
        if k-n.val in seen: return True
        seen.add(n.val)
        return dfs(n.left) or dfs(n.right)
    return dfs(root)

root=Node(5,Node(3,Node(2),Node(4)),Node(6,None,Node(7)))
print(find_target(root,9))  # True
```
