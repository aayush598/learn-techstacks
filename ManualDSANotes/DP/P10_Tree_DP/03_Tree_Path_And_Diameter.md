# 3. Tree Diameter / Path DP

## 1. Diameter
longest path between any two nodes.
For each node take top two child heights.

```python
ans=0
def h(u,p):
    nonlocal ans
    a=b=0
    for v in g[u]:
        if v==p: continue
        x=h(v,u)+1
        if x>a: a,b=x,a
        elif x>b: b=x
    ans=max(ans,a+b)
    return a
```

## 2. Max path sum (LC 124)
Can start/end anywhere.
`gain = node.val + max(0,left,right)`
answer = max(answer, node.val + max(0,left)+max(0,right)).

## 3. Question bank
- LC 543 Diameter of Binary Tree
- LC 124 Binary Tree Maximum Path Sum
- LC 687 Longest Univalue Path
- GFG Diameter of a Binary Tree
- GFG Maximum path sum from any node
- LC 2246 Longest Path With Different Adjacent Characters
- Longest path in undirected tree

## 4. Edge cases
- all negative
- single node
- skewed
- values vs edges count
