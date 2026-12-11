# P10 — N-ary and Structural Tree Problems

---

## 1) N-ary Tree Level Order

### Question
Level order traversal of N-ary tree.

### Input
`[1,null,3,2,4,null,5,6]`

### Output
`[[1],[3,2,4],[5,6]]`

```python
from collections import deque
class Node:
    def __init__(self,val,children=None):
        self.val=val; self.children=children or []

def level_order(root):
    if not root: return []
    q=deque([root]); ans=[]
    while q:
        level=[]
        for _ in range(len(q)):
            n=q.popleft(); level.append(n.val)
            for c in n.children: q.append(c)
        ans.append(level)
    return ans

root=Node(1,[Node(3,[Node(5),Node(6)]),Node(2),Node(4)])
print(level_order(root))
```

---

## 2) Max Depth of N-ary Tree

### Question
Find maximum depth.

### Input
same

### Output
`3`

```python
class Node:
    def __init__(self,val,children=None): self.val=val; self.children=children or []

def max_depth(root):
    if not root: return 0
    if not root.children: return 1
    return 1+max(max_depth(c) for c in root.children)

root=Node(1,[Node(3,[Node(5),Node(6)]),Node(2),Node(4)])
print(max_depth(root))  # 3
```

---

## 3) Diameter of N-ary Tree

### Question
Longest path between any two nodes.

### Input
tree

### Output
diameter

```python
class Node:
    def __init__(self,val,children=None): self.val=val; self.children=children or []

def diameter_nary(root):
    ans=0
    def h(n):
        nonlocal ans
        if not n: return 0
        depths=[]
        for c in n.children: depths.append(h(c))
        depths.sort(reverse=True)
        a=depths[0] if len(depths)>0 else 0
        b=depths[1] if len(depths)>1 else 0
        ans=max(ans,a+b)
        return 1+a
    h(root); return ans

root=Node(1,[Node(3,[Node(5),Node(6)]),Node(2),Node(4)])
print(diameter_nary(root))  # 3
```

---

## 4) Tree Center

### Question
Find center(s) of tree (minimize max distance).

### Input
`n=4, edges=[[1,0],[1,2],[1,3]]`

### Output
`[1]`

```python
from collections import defaultdict, deque

def find_min_height_trees(n,edges):
    if n==1: return [0]
    g=defaultdict(set)
    for u,v in edges: g[u].add(v); g[v].add(u)
    leaves=[i for i in range(n) if len(g[i])==1]
    remaining=n
    while remaining>2:
        remaining-=len(leaves)
        new=[]
        for leaf in leaves:
            nei=g[leaf].pop()
            g[nei].remove(leaf)
            if len(g[nei])==1: new.append(nei)
        leaves=new
    return leaves

print(find_min_height_trees(4,[[1,0],[1,2],[1,3]]))  # [1]
```

---

## 5) Sum of Distances in Tree (Rerooting)

### Question
For each node, sum of distances to all other nodes.

### Input
`n=6, edges=[[0,1],[0,2],[2,3],[2,4],[2,5]]`

### Output
`[8,12,6,10,10,10]`

```python
from collections import defaultdict

def sum_of_distances(n,edges):
    g=defaultdict(list)
    for u,v in edges: g[u].append(v); g[v].append(u)
    count=[1]*n; ans=[0]*n
    def dfs(u,p):
        for v in g[u]:
            if v==p: continue
            dfs(v,u); count[u]+=count[v]; ans[u]+=ans[v]+count[v]
    def dfs2(u,p):
        for v in g[u]:
            if v==p: continue
            ans[v]=ans[u]-count[v]+(n-count[v]); dfs2(v,u)
    dfs(0,-1); dfs2(0,-1); return ans

print(sum_of_distances(6,[[0,1],[0,2],[2,3],[2,4],[2,5]]))
```
