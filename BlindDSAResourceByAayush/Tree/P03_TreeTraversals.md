# P03 — Tree Traversals

---

## 1) BFS Level Order

### Question
Return level order traversal.

### Input
`[3,9,20,null,null,15,7]`

### Output
`[[3],[9,20],[15,7]]`

```python
from collections import deque
class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right

def level_order(root):
    if not root: return []
    q=deque([root]); ans=[]
    while q:
        level=[]
        for _ in range(len(q)):
            n=q.popleft(); level.append(n.val)
            if n.left: q.append(n.left)
            if n.right: q.append(n.right)
        ans.append(level)
    return ans

root=Node(3,Node(9),Node(20,Node(15),Node(7)))
print(level_order(root))
```

---

## 2) Iterative Inorder

### Question
Inorder without recursion.

### Input
`[1,null,2,3]`

### Output
`[1,3,2]`

```python
class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right

def inorder_iter(root):
    st=[]; cur=root; res=[]
    while cur or st:
        while cur: st.append(cur); cur=cur.left
        cur=st.pop(); res.append(cur.val); cur=cur.right
    return res

root=Node(1,None,Node(2,Node(3)))
print(inorder_iter(root))  # [1,3,2]
```

---

## 3) Iterative Preorder

### Question
Preorder without recursion.

### Input
`[1,2,3]`

### Output
`[1,2,3]`

```python
class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right

def preorder_iter(root):
    if not root: return []
    st=[root]; res=[]
    while st:
        n=st.pop(); res.append(n.val)
        if n.right: st.append(n.right)
        if n.left: st.append(n.left)
    return res

root=Node(1,Node(2),Node(3))
print(preorder_iter(root))  # [1,2,3]
```

---

## 4) Zigzag Level Order

### Question
Alternate left-to-right and right-to-left.

### Input
`[3,9,20,null,null,15,7]`

### Output
`[[3],[20,9],[15,7]]`

```python
from collections import deque
class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right

def zigzag(root):
    if not root: return []
    q=deque([root]); ans=[]; left=True
    while q:
        level=deque()
        for _ in range(len(q)):
            n=q.popleft()
            if left: level.append(n.val)
            else: level.appendleft(n.val)
            if n.left: q.append(n.left)
            if n.right: q.append(n.right)
        ans.append(list(level)); left=not left
    return ans

root=Node(3,Node(9),Node(20,Node(15),Node(7)))
print(zigzag(root))
```

---

## 5) Vertical Order Traversal

### Question
Group nodes by column.

### Input
`[3,9,20,null,null,15,7]`

### Output
`[[9],[3,15],[20],[7]]`

```python
from collections import deque, defaultdict
class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right

def vertical_order(root):
    if not root: return []
    q=deque([(root,0)]); cols=defaultdict(list)
    mn=mx=0
    while q:
        n,c=q.popleft(); cols[c].append(n.val)
        mn=min(mn,c); mx=max(mx,c)
        if n.left: q.append((n.left,c-1))
        if n.right: q.append((n.right,c+1))
    return [cols[c] for c in range(mn,mx+1)]

root=Node(3,Node(9),Node(20,Node(15),Node(7)))
print(vertical_order(root))
```
