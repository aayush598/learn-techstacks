# P19 — Python Tree Mastery

## Node
```python
class Node:
    def __init__(self,val,left=None,right=None):
        self.val=val; self.left=left; self.right=right
```

## BFS
```python
from collections import deque
q=deque([root])
```

## DFS iterative
```python
st=[root]
while st: node=st.pop()
```

## Recursion limit
```python
import sys
sys.setrecursionlimit(10**7)
```

## defaultdict graph
```python
from collections import defaultdict
g=defaultdict(list)
```

## Return multiple values
```python
def dfs(node):
    return (height, is_balanced)
```

## heapq
```python
import heapq
heapq.heappush(h,(priority,val))
```
