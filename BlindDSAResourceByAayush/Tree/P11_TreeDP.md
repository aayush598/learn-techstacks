# P11 — Tree DP

---

## 1) House Robber III

### Question
Max sum of nodes with no adjacent parent-child.

### Input
`[3,4,5,1,3,null,1]`

### Output
`9`

```python
class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right

def rob(root):
    def dfs(n):
        if not n: return (0,0)
        l,r=dfs(n.left),dfs(n.right)
        return (max(l)+max(r), n.val+l[0]+r[0])
    return max(dfs(root))

root=Node(3,Node(4,Node(1),Node(3)),Node(5,None,Node(1)))
print(rob(root))  # 9
```

---

## 2) Binary Tree Cameras

### Question
Minimum cameras.

### Input
`[0,0,null,0,null,0,null,null,0]`

### Output
`2`

```python
class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right

def min_camera_cover(root):
    ans=0
    def dfs(n):
        nonlocal ans
        if not n: return 2
        l,r=dfs(n.left),dfs(n.right)
        if l==0 or r==0: ans+=1; return 1
        if l==1 or r==1: return 2
        return 0
    if dfs(root)==0: ans+=1
    return ans

root=Node(0,Node(0,None,Node(0,Node(0,None,Node(0)))))
print(min_camera_cover(root))  # 2
```

---

## 3) Longest Univalue Path

### Question
Longest path where every node has same value.

### Input
`[5,4,5,1,1,5]`

### Output
`2`

```python
class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right

def longest_univalue_path(root):
    ans=0
    def dfs(n):
        nonlocal ans
        if not n: return 0
        l=dfs(n.left); r=dfs(n.right)
        l=l+1 if n.left and n.left.val==n.val else 0
        r=r+1 if n.right and n.right.val==n.val else 0
        ans=max(ans,l+r)
        return max(l,r)
    dfs(root); return ans

root=Node(5,Node(4,Node(1),Node(1)),Node(5,None,Node(5)))
print(longest_univalue_path(root))  # 2
```

---

## 4) Max Path Sum

### Question
Any-to-any max path sum.

### Input
`[1,2,3]`

### Output
`6`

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

print(max_path_sum(Node(1,Node(2),Node(3))))  # 6
```

---

## 5) Rerooting / Sum of Distances

### Question
Distance sum from each node.

### Input
`n=6, edges=[[0,1],[0,2],[2,3],[2,4],[2,5]]`

### Output
`[8,12,6,10,10,10]`

```python
from collections import defaultdict

def sum_of_distances(n,edges):
    g=defaultdict(list)
    for u,v in edges: g[u].append(v); g[v].append(u)
    cnt=[1]*n; ans=[0]*n
    def dfs(u,p):
        for v in g[u]:
            if v==p: continue
            dfs(v,u); cnt[u]+=cnt[v]; ans[u]+=ans[v]+cnt[v]
    def reroot(u,p):
        for v in g[u]:
            if v==p: continue
            ans[v]=ans[u]-cnt[v]+(n-cnt[v]); reroot(v,u)
    dfs(0,-1); reroot(0,-1); return ans

print(sum_of_distances(6,[[0,1],[0,2],[2,3],[2,4],[2,5]]))
```
