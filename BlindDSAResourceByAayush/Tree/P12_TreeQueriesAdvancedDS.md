# P12 — Tree Queries and Advanced DS (Practical)

---

## 1) Euler Tour (flatten subtree)

### Question
Subtree of node becomes contiguous range.

### Input
tree 1-2,1-3,2-4,2-5

### Output
in-time/out-time arrays

```python
from collections import defaultdict
import sys
sys.setrecursionlimit(10**7)

def euler_tour(n,edges,root=1):
    g=defaultdict(list)
    for u,v in edges: g[u].append(v); g[v].append(u)
    tin=[0]*(n+1); tout=[0]*(n+1); flat=[]; timer=1
    def dfs(u,p):
        nonlocal timer
        tin[u]=timer; flat.append(u); timer+=1
        for v in g[u]:
            if v!=p: dfs(v,u)
        tout[u]=timer-1
    dfs(root,0)
    return tin,tout,flat

print(euler_tour(5,[(1,2),(1,3),(2,4),(2,5)],1))
```

---

## 2) Subtree Sum Query (Euler + BIT)

### Question
Query subtree sum and point update.

### Input
values on nodes

### Output
subtree sum

```python
from collections import defaultdict
class BIT:
    def __init__(self,n): self.n=n; self.b=[0]*(n+2)
    def add(self,i,v):
        while i<=self.n: self.b[i]+=v; i+=i&-i
    def sum(self,i):
        s=0
        while i>0: s+=self.b[i]; i-=i&-i
        return s
    def rs(self,l,r): return self.sum(r)-self.sum(l-1)

def subtree_sum(n,edges,values,root=1):
    g=defaultdict(list)
    for u,v in edges: g[u].append(v); g[v].append(u)
    tin=[0]*(n+1); tout=[0]*(n+1); timer=1
    def dfs(u,p):
        nonlocal timer
        tin[u]=timer; timer+=1
        for v in g[u]:
            if v!=p: dfs(v,u)
        tout[u]=timer-1
    dfs(root,0)
    bit=BIT(n)
    for u in range(1,n+1): bit.add(tin[u], values[u-1])
    return tin,tout,bit

n=5; edges=[(1,2),(1,3),(2,4),(2,5)]; values=[1,2,3,4,5]
tin,tout,bit=subtree_sum(n,edges,values,1)
print(bit.rs(tin[2],tout[2]))  # subtree of 2: 2+4+5=11
```

---

## 3) Binary Lifting Kth Ancestor

### Question
Find kth ancestor.

### Input
see P07

### Output
ancestor

```python
# see BlindDSAResourceByAayush/Tree/P07_LCA_AncestorQueries.md
print('use up[v][j] table')
```
