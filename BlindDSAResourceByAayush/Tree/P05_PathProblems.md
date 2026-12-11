# P05 — Binary Tree Path Problems

---

## 1) Path Sum

### Question
Has root-to-leaf path with target sum?

### Input
root=[5,4,8,11,null,13,4,7,2,null,null,null,1], target=22

### Output
`True`

```python
class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right

def has_path_sum(root,target):
    if not root: return False
    if not root.left and not root.right: return root.val==target
    rem=target-root.val
    return has_path_sum(root.left,rem) or has_path_sum(root.right,rem)

root=Node(5,Node(4,Node(11,Node(7),Node(2))),Node(8,Node(13),Node(4,None,Node(1))))
print(has_path_sum(root,22))  # True
```

---

## 2) Path Sum II (all paths)

### Question
Return all root-to-leaf paths with target sum.

### Input
same tree, target=22

### Output
`[[5,4,11,2]]`

```python
class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right

def path_sum(root,target):
    ans=[]
    def dfs(n,rem,path):
        if not n: return
        path.append(n.val)
        if not n.left and not n.right and rem==n.val: ans.append(path[:])
        dfs(n.left,rem-n.val,path); dfs(n.right,rem-n.val,path)
        path.pop()
    dfs(root,target,[]); return ans

root=Node(5,Node(4,Node(11,Node(7),Node(2))),Node(8,Node(13),Node(4,None,Node(1))))
print(path_sum(root,22))
```

---

## 3) Maximum Path Sum

### Question
Maximum path sum of any non-empty path.

### Input
`[-10,9,20,null,null,15,7]`

### Output
`42`

```python
class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right

def max_path_sum(root):
    ans=float('-inf')
    def gain(n):
        nonlocal ans
        if not n: return 0
        l=max(0,gain(n.left)); r=max(0,gain(n.right))
        ans=max(ans,n.val+l+r)
        return n.val+max(l,r)
    gain(root); return ans

root=Node(-10,Node(9),Node(20,Node(15),Node(7)))
print(max_path_sum(root))  # 42
```

---

## 4) Path Sum III (any node to any downwards)

### Question
Count paths where sum = target.

### Input
`[10,5,-3,3,2,null,11,3,-2,null,1], target=8`

### Output
`3`

```python
from collections import defaultdict
class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right

def path_sum_iii(root,target):
    cnt=defaultdict(int); cnt[0]=1; ans=0
    def dfs(n,cur):
        nonlocal ans
        if not n: return
        cur+=n.val
        ans+=cnt[cur-target]
        cnt[cur]+=1
        dfs(n.left,cur); dfs(n.right,cur)
        cnt[cur]-=1
    dfs(root,0); return ans

root=Node(10,Node(5,Node(3,Node(3),Node(-2)),Node(2,None,Node(1))),Node(-3,None,Node(11)))
print(path_sum_iii(root,8))  # 3
```

---

## 5) Lowest Common Ancestor of Binary Tree

### Question
Find LCA of two nodes.

### Input
root=[3,5,1,6,2,0,8,null,null,7,4], p=5,q=1

### Output
`3`

```python
class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right

def lca(root,p,q):
    if not root or root.val==p or root.val==q: return root
    l=lca(root.left,p,q); r=lca(root.right,p,q)
    if l and r: return root
    return l or r

root=Node(3,Node(5,Node(6),Node(2,Node(7),Node(4))),Node(1,Node(0),Node(8)))
print(lca(root,5,1).val)  # 3
```

---

## 6) Max Width of Binary Tree

### Question
Max width including null gaps.

### Input
`[1,3,2,5,3,null,9]`

### Output
`4`

```python
from collections import deque
class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right

def width_of_binary_tree(root):
    q=deque([(root,0)]); ans=0
    while q:
        _,start=q[0]
        for _ in range(len(q)):
            n,idx=q.popleft(); idx-=start
            if n.left: q.append((n.left,2*idx))
            if n.right: q.append((n.right,2*idx+1))
        ans=max(ans, idx-start+1 if len(q)==0 else q[-1][1]-q[0][1]+1)
    # simpler recompute
    q=deque([(root,0)]); ans=0
    while q:
        ans=max(ans,q[-1][1]-q[0][1]+1)
        for _ in range(len(q)):
            n,idx=q.popleft(); idx-=q[0][1] if q else 0
            if n.left: q.append((n.left,2*idx))
            if n.right: q.append((n.right,2*idx+1))
    return ans

root=Node(1,Node(3,Node(5),Node(3)),Node(2,None,Node(9)))
print(width_of_binary_tree(root))  # 4
```
