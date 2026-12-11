# P09 — Advanced Binary Tree Problems

---

## 1) Invert Binary Tree

### Question
Mirror a binary tree.

### Input
`[4,2,7,1,3,6,9]`

### Output
`[4,7,2,9,6,3,1]`

```python
class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right

def invert(root):
    if not root: return None
    root.left,root.right = invert(root.right), invert(root.left)
    return root

r=Node(4,Node(2,Node(1),Node(3)),Node(7,Node(6),Node(9)))
r=invert(r)
print(r.left.val, r.right.val)  # 7 2
```

---

## 2) Flatten Binary Tree to Linked List

### Question
Flatten to preorder right-skewed list in-place.

### Input
`[1,2,5,3,4,null,6]`

### Output
`1->2->3->4->5->6`

```python
class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right

def flatten(root):
    cur=root
    while cur:
        if cur.left:
            pred=cur.left
            while pred.right: pred=pred.right
            pred.right=cur.right
            cur.right=cur.left
            cur.left=None
        cur=cur.right

root=Node(1,Node(2,Node(3),Node(4)),Node(5,None,Node(6)))
flatten(root)
res=[]; c=root
while c: res.append(c.val); c=c.right
print(res)  # [1,2,3,4,5,6]
```

---

## 3) Binary Tree Cameras

### Question
Minimum cameras to monitor all nodes.

### Input
`[0,0,null,0,0]`

### Output
`1`

```python
class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right

def min_camera_cover(root):
    ans=0
    # 0=not covered,1=camera,2=covered
    def dfs(n):
        nonlocal ans
        if not n: return 2
        l,r=dfs(n.left),dfs(n.right)
        if l==0 or r==0:
            ans+=1; return 1
        if l==1 or r==1: return 2
        return 0
    if dfs(root)==0: ans+=1
    return ans

root=Node(0,Node(0,Node(0),Node(0)))
print(min_camera_cover(root))  # 1
```

---

## 4) House Robber III

### Question
Max sum of non-adjacent nodes.

### Input
`[3,2,3,null,3,null,1]`

### Output
`7`

```python
class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right

def rob(root):
    def dfs(n):
        if not n: return (0,0) # skip,take
        l=dfs(n.left); r=dfs(n.right)
        take=n.val+l[0]+r[0]
        skip=max(l)+max(r)
        return (skip,take)
    return max(dfs(root))

root=Node(3,Node(2,None,Node(3)),Node(3,None,Node(1)))
print(rob(root))  # 7
```

---

## 5) Count Complete Tree Nodes

### Question
Count nodes in complete binary tree faster than O(n).

### Input
`[1,2,3,4,5,6]`

### Output
`6`

```python
class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right

def count_nodes(root):
    if not root: return 0
    def height(n):
        h=0
        while n: h+=1; n=n.left
        return h
    hl,hr=height(root.left), height(root.right)
    if hl==hr: return (1<<hl) + count_nodes(root.right)
    return (1<<hr) + count_nodes(root.left)

root=Node(1,Node(2,Node(4),Node(5)),Node(3,Node(6)))
print(count_nodes(root))  # 6
```

---

## 6) Burn Binary Tree / Min Time to Infect

### Question
Minimum time to burn whole tree from target node.

### Input
root=[1,5,3,null,4,10,6,9,2], target=8? use sample

### Output
time

```python
from collections import defaultdict, deque
class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right

def min_time_to_burn(root,target):
    g=defaultdict(list)
    def build(n,p):
        if not n: return
        if p: g[n.val].append(p.val); g[p.val].append(n.val)
        build(n.left,n); build(n.right,n)
    build(root,None)
    q=deque([(target,0)]); seen={target}; ans=0
    while q:
        node,t=q.popleft(); ans=max(ans,t)
        for nei in g[node]:
            if nei not in seen: seen.add(nei); q.append((nei,t+1))
    return ans

root=Node(1,Node(5,None,Node(4,Node(9),Node(2))),Node(3,Node(10),Node(6)))
print(min_time_to_burn(root,3))  # 4
```

---

## 7) Duplicate Subtrees

### Question
Find roots of duplicate subtrees.

### Input
`[1,2,3,4,null,2,4,null,null,4]`

### Output
nodes with values 2 and 4

```python
from collections import defaultdict
class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right

def find_duplicate_subtrees(root):
    count=defaultdict(int); ans=[]
    def ser(n):
        if not n: return 'N'
        s=f"{n.val},{ser(n.left)},{ser(n.right)}"
        count[s]+=1
        if count[s]==2: ans.append(n.val)
        return s
    ser(root); return ans

root=Node(1,Node(2,Node(4)),Node(3,Node(2,Node(4)),Node(4)))
print(find_duplicate_subtrees(root))  # [4,2]
```
