# 17. Minimum Jumps with Constraints

## 1. Pattern
State is not just index; extra info needed.
`state = (position, previous_action/used/parity/...)`

## 2. Leetcode 1654 Minimum Jumps to Reach Home
Allowed: +a, -b. cannot jump back twice consecutively. forbidden positions.
```python
from collections import deque
def minimumJumps(forbidden,a,b,x):
    bad=set(forbidden)
    limit=max(x,max(bad,default=0))+a+b
    q=deque([(0,0,False)]) # pos,steps,used_back
    seen={(0,False)}
    while q:
        pos,steps,back=q.popleft()
        if pos==x: return steps
        for np,nb in ((pos+a,False),(pos-b,True)):
            if 0<=np<=limit and np not in bad and (np,nb) not in seen:
                if nb and back: continue
                seen.add((np,nb)); q.append((np,steps+1,nb))
    return -1
```

## 3. Edge cases
- x in forbidden
- x==0
- backward forbidden twice
- need upper bound beyond x

## 4. Similar questions
- LC 1654
- LC 2059 Minimum Operations to Convert Number
- Elevator button puzzles
- BFS with state (node, used_coupon)
- Shortest path with constraints
