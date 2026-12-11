# P21 — Greedy Pattern Recognition

| If problem asks... | Greedy signal | Typical choice |
|---|---|---|
| max non-overlapping intervals | interval scheduling | sort by end time |
| min rooms/platforms | overlap count | sort starts/ends or min-heap |
| min cost merge repeatedly | combine smallest | min-heap |
| assign smallest resource to smallest demand | matching | sort both + two pointers |
| can reach end / min jumps | farthest reach | greedy range expansion |
| smallest lexicographic after removals | monotonic | stack |
| check feasible at value x | monotonic feasibility | binary search + greedy |
| build MST | cut/cycle safe | Kruskal/Prim |
| largest number/string arrangement | local order | comparator a+b |

## 1) Recognize activity selection

```python
def count_non_overlapping(intervals):
    intervals.sort(key=lambda x:x[1])
    end=-10**9; ans=0
    for s,e in intervals:
        if s>=end: ans+=1; end=e
    return ans
print(count_non_overlapping([(1,2),(2,3),(3,4),(1,3)]))  # 3
```

## 2) Recognize heap greedy

```python
import heapq

def min_cost(nums):
    heapq.heapify(nums); cost=0
    while len(nums)>1:
        a=heapq.heappop(nums); b=heapq.heappop(nums); s=a+b; cost+=s; heapq.heappush(nums,s)
    return cost
print(min_cost([1,2,3,4]))  # 19
```

## 3) Recognize binary search + greedy

```python
def can(piles,h,k): return sum((p+k-1)//k for p in piles)<=h
print(can([3,6,7,11],8,4))  # True
```
