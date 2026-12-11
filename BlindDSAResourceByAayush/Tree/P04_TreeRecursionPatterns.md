# P04 — Tree Recursion Patterns

---

## 1) Top-Down (pass max-so-far)

### Question
Count good nodes (node >= max on path from root).

### Input
`[3,1,4,3,null,1,5]`

### Output
`4`

```python
class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right

def good_nodes(root, mx=float('-inf')):
    if not root: return 0
    ans = 1 if root.val>=mx else 0
    mx=max(mx,root.val)
    return ans + good_nodes(root.left,mx) + good_nodes(root.right,mx)

root=Node(3,Node(1,Node(3)),Node(4,Node(1),Node(5)))
print(good_nodes(root))  # 4
```

---

## 2) Bottom-Up (return height)

### Question
Compute height and diameter.

### Input
`[1,2,3,4,5]`

### Output
height `3`, diameter `3`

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
    return h(root), ans

root=Node(1,Node(2,Node(4),Node(5)),Node(3))
print(diameter(root))  # (3,3)
```

---

## 3) Return multiple values (is BST + min/max/sum)

### Question
Largest BST subtree sum.

### Input
`[1,4,3,2,4,2,5,null,null,null,null,null,null,4,6]`

### Output
`20`

```python
class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right

def max_sum_bst(root):
    ans=0
    def dfs(n):
        nonlocal ans
        if not n: return (True, float('inf'), float('-inf'), 0)
        l_ok,lmin,lmax,ls = dfs(n.left)
        r_ok,rmin,rmax,rs = dfs(n.right)
        if l_ok and r_ok and lmax < n.val < rmin:
            s=ls+rs+n.val
            ans=max(ans,s)
            return (True, min(lmin,n.val), max(rmax,n.val), s)
        return (False,0,0,0)
    dfs(root); return ans

root=Node(1,Node(4,Node(2),Node(4)),Node(3,Node(2),Node(5,Node(4),Node(6))))
print(max_sum_bst(root))  # 20
```

---

## 4) Backtracking on paths

### Question
Root-to-leaf paths.

### Input
`[1,2,3,null,5]`

### Output
`["1->2->5","1->3"]`

```python
class Node:
    def __init__(self,val,left=None,right=None): self.val=val; self.left=left; self.right=right

def binary_tree_paths(root):
    res=[]
    def dfs(n,path):
        if not n: return
        path.append(str(n.val))
        if not n.left and not n.right:
            res.append('->'.join(path))
        else:
            dfs(n.left,path); dfs(n.right,path)
        path.pop()
    dfs(root,[])
    return res

root=Node(1,Node(2,None,Node(5)),Node(3))
print(binary_tree_paths(root))
```
