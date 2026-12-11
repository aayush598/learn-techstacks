# P08 — Tree Views and Construction

---

## 1) Left View

### Question
Nodes visible from left side.

### Input
`[1,2,3,4,5,null,6]`

### Output
`[1,2,4]`

```python
from collections import deque
class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right

def left_view(root):
    if not root: return []
    q=deque([root]); ans=[]
    while q:
        for i in range(len(q)):
            n=q.popleft()
            if i==0: ans.append(n.val)
            if n.left: q.append(n.left)
            if n.right: q.append(n.right)
    return ans

root=Node(1,Node(2,Node(4),Node(5)),Node(3,None,Node(6)))
print(left_view(root))  # [1,2,4]
```

---

## 2) Right View

### Question
Nodes visible from right side.

### Input
same

### Output
`[1,3,6]`

```python
from collections import deque
class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right

def right_view(root):
    if not root: return []
    q=deque([root]); ans=[]
    while q:
        ans.append(q[-1].val)
        for _ in range(len(q)):
            n=q.popleft()
            if n.left: q.append(n.left)
            if n.right: q.append(n.right)
    return ans

root=Node(1,Node(2,Node(4),Node(5)),Node(3,None,Node(6)))
print(right_view(root))  # [1,3,6]
```

---

## 3) Top View

### Question
Topmost node in each vertical column.

### Input
`[1,2,3,4,5,6,7]`

### Output
`[4,2,1,3,7]`

```python
from collections import deque
class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right

def top_view(root):
    q=deque([(root,0)]); cols={}
    mn=mx=0
    while q:
        n,c=q.popleft()
        if c not in cols: cols[c]=n.val
        mn=min(mn,c); mx=max(mx,c)
        if n.left: q.append((n.left,c-1))
        if n.right: q.append((n.right,c+1))
    return [cols[c] for c in range(mn,mx+1)]

root=Node(1,Node(2,Node(4),Node(5)),Node(3,Node(6),Node(7)))
print(top_view(root))  # [4,2,1,3,7]
```

---

## 4) Bottom View

### Question
Bottommost node in each vertical column.

### Input
same

### Output
`[4,2,6,3,7]`

```python
from collections import deque
class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right

def bottom_view(root):
    q=deque([(root,0)]); cols={}
    mn=mx=0
    while q:
        n,c=q.popleft(); cols[c]=n.val
        mn=min(mn,c); mx=max(mx,c)
        if n.left: q.append((n.left,c-1))
        if n.right: q.append((n.right,c+1))
    return [cols[c] for c in range(mn,mx+1)]

root=Node(1,Node(2,Node(4),Node(5)),Node(3,Node(6),Node(7)))
print(bottom_view(root))  # [4,2,6,3,7]
```

---

## 5) Build Tree from Preorder and Inorder

### Question
Construct binary tree.

### Input
`preorder=[3,9,20,15,7], inorder=[9,3,15,20,7]`

### Output
root 3

```python
class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right

def build_tree(preorder,inorder):
    idx={v:i for i,v in enumerate(inorder)}
    it=iter(preorder)
    def helper(l,r):
        if l>r: return None
        val=next(it)
        root=Node(val)
        mid=idx[val]
        root.left=helper(l,mid-1)
        root.right=helper(mid+1,r)
        return root
    return helper(0,len(inorder)-1)

root=build_tree([3,9,20,15,7],[9,3,15,20,7])
print(root.val, root.right.left.val)  # 3 15
```

---

## 6) Serialize and Deserialize Binary Tree

### Question
Encode and decode tree.

### Input
`[1,2,3,null,null,4,5]`

### Output
same structure

```python
class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right

def serialize(root):
    res=[]
    def dfs(n):
        if not n: res.append('N'); return
        res.append(str(n.val)); dfs(n.left); dfs(n.right)
    dfs(root); return ','.join(res)

def deserialize(data):
    vals=iter(data.split(','))
    def dfs():
        v=next(vals)
        if v=='N': return None
        n=Node(int(v)); n.left=dfs(); n.right=dfs(); return n
    return dfs()

root=Node(1,Node(2),Node(3,Node(4),Node(5)))
s=serialize(root)
r2=deserialize(s)
print(serialize(r2))
```
