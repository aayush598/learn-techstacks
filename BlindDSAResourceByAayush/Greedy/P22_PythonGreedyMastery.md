# P22 — Python Greedy Mastery

---

## 1) Sorting with key / tuple

```python
intervals=[(2,3),(1,2),(2,2)]
print(sorted(intervals, key=lambda x:(x[1],x[0])))
```

## 2) heapq min-heap / max-heap

```python
import heapq
h=[]; heapq.heappush(h,3); heapq.heappush(h,1)
print(heapq.heappop(h))  # 1
# max heap
heapq.heappush(h,-5); print(-heapq.heappop(h))
```

## 3) bisect

```python
import bisect
a=[1,3,4,7]
print(bisect.bisect_left(a,4))  # 2
```

## 4) Counter / defaultdict / deque

```python
from collections import Counter, defaultdict, deque
print(Counter('aab'))
g=defaultdict(list); g[1].append(2)
dq=deque([1,2]); dq.appendleft(0); print(list(dq))
```

## 5) DSU

```python
class DSU:
    def __init__(self,n): self.p=list(range(n))
    def find(self,x):
        while self.p[x]!=x: self.p[x]=self.p[self.p[x]]; x=self.p[x]
        return x
    def union(self,a,b):
        a,b=self.find(a),self.find(b)
        if a==b: return False
        self.p[b]=a; return True
```

## 6) Greedy feasibility template

```python
def solve(lo,hi,can):
    ans=hi
    while lo<=hi:
        mid=(lo+hi)//2
        if can(mid): ans=mid; hi=mid-1
        else: lo=mid+1
    return ans
print(solve(1,10,lambda x:x>=6))  # 6
```
