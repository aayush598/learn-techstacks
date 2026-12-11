# P07 — LCA and Ancestor Queries

---

## 1) LCA in Binary Tree

### Question
LCA of nodes p and q.

### Input
p=5,q=4 in standard tree

### Output
`5`

```python
class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right

def lca(root,p,q):
    if not root or root.val in (p,q): return root
    l=lca(root.left,p,q); r=lca(root.right,p,q)
    if l and r: return root
    return l or r

root=Node(3,Node(5,Node(6),Node(2,Node(7),Node(4))),Node(1,Node(0),Node(8)))
print(lca(root,5,4).val)  # 5
```

---

## 2) Distance Between Two Nodes

### Question
Find distance between two nodes.

### Input
nodes 4 and 6

### Output
`3`

```python
class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right

def lca(root,p,q):
    if not root or root.val in (p,q): return root
    l=lca(root.left,p,q); r=lca(root.right,p,q)
    return root if l and r else (l or r)

def dist(root,target,d=0):
    if not root: return -1
    if root.val==target: return d
    left=dist(root.left,target,d+1)
    return left if left!=-1 else dist(root.right,target,d+1)

def distance_between(root,p,q):
    a=lca(root,p,q)
    return dist(a,p)+dist(a,q)

root=Node(3,Node(5,Node(6),Node(2,Node(7),Node(4))),Node(1,Node(0),Node(8)))
print(distance_between(root,4,6))  # 3
```

---

## 3) Kth Ancestor (binary lifting concept/simple)

### Question
Find kth ancestor of node.

### Input
node=5, k=2 in tree 1-2-4-5 chain

### Output
`1`

```python
def kth_ancestor(root,target,k):
    ans=[None]
    def dfs(node):
        if not node: return False
        if node.val==target or dfs(node.left) or dfs(node.right):
            if k[0]==0: ans[0]=node
            k[0]-=1
            return True
        return False
    k=[k]; dfs(root); return ans[0].val if ans[0] else -1

class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right
root=Node(1,Node(2,Node(4,Node(5))))
print(kth_ancestor(root,5,2))  # 2 (5->4 is 1st, 4->2 is 2nd)
```

---

## 4) Binary Lifting (LCA fast)

### Question
Answer LCA queries using binary lifting.

### Input
tree n=7

### Output
LCA(4,5)=2

```python
import math

def build_lifting(n,edges,root=1):
    LOG=math.ceil(math.log2(n+1))+1
    g=[[] for _ in range(n+1)]
    for u,v in edges: g[u].append(v); g[v].append(u)
    up=[[0]*LOG for _ in range(n+1)]
    depth=[0]*(n+1)
    st=[(root,0)]; order=[]
    parent=[0]*(n+1)
    # BFS/DFS iterative to set parent/depth
    from collections import deque
    q=deque([root]); parent[root]=0; depth[root]=0
    while q:
        u=q.popleft()
        for v in g[u]:
            if v==parent[u]: continue
            parent[v]=u; depth[v]=depth[u]+1; q.append(v)
    for v in range(1,n+1): up[v][0]=parent[v]
    for j in range(1,LOG):
        for v in range(1,n+1): up[v][j]=up[up[v][j-1]][j-1]
    def lift(v,k):
        j=0
        while k:
            if k&1: v=up[v][j]
            k>>=1; j+=1
        return v
    def lca(a,b):
        if depth[a]<depth[b]: a,b=b,a
        a=lift(a,depth[a]-depth[b])
        if a==b: return a
        for j in range(LOG-1,-1,-1):
            if up[a][j]!=up[b][j]: a=up[a][j]; b=up[b][j]
        return up[a][0]
    return lca, lift

edges=[(1,2),(1,3),(2,4),(2,5),(3,6),(3,7)]
lca,lift=build_lifting(7,edges,1)
print(lca(4,5))  # 2
```

---

## 5) All Nodes Distance K

### Question
Find all nodes distance k from target.

### Input
target=5, k=2

### Output
`[7,4,1]`

```python
from collections import defaultdict, deque
class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right

def distance_k(root,target,k):
    g=defaultdict(list)
    def build(n,p):
        if not n: return
        if p: g[n.val].append(p.val); g[p.val].append(n.val)
        build(n.left,n); build(n.right,n)
    build(root,None)
    q=deque([(target,0)]); seen={target}; ans=[]
    while q:
        node,d=q.popleft()
        if d==k: ans.append(node); continue
        for nei in g[node]:
            if nei not in seen: seen.add(nei); q.append((nei,d+1))
    return ans

root=Node(3,Node(5,Node(6),Node(2,Node(7),Node(4))),Node(1,Node(0),Node(8)))
print(distance_k(root,5,2))
```
