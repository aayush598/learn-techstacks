# P19 — Online and Streaming Greedy

---

## 1) LRU Cache

### Question
Get/put in O(1) with eviction of least recently used.

### Input
`cap=2, ops: put(1,1),put(2,2),get(1),put(3,3),get(2)`

### Output
`get(1)=1, get(2)=-1`

```python
from collections import OrderedDict

class LRUCache:
    def __init__(self,cap): self.cap=cap; self.od=OrderedDict()
    def get(self,key):
        if key not in self.od: return -1
        self.od.move_to_end(key); return self.od[key]
    def put(self,key,val):
        if key in self.od: self.od.move_to_end(key)
        self.od[key]=val
        if len(self.od)>self.cap: self.od.popitem(last=False)

c=LRUCache(2)
c.put(1,1); c.put(2,2)
print(c.get(1))  # 1
c.put(3,3)
print(c.get(2))  # -1
```

---

## 2) Running Median (two heaps)

### Question
Maintain median in stream.

### Input
`[1,2,3]`

### Output
`[1,1.5,2]`

```python
import heapq

class MedianFinder:
    def __init__(self):
        self.small=[] # max heap
        self.large=[] # min heap
    def addNum(self,num):
        heapq.heappush(self.small,-num)
        heapq.heappush(self.large, -heapq.heappop(self.small))
        if len(self.large)>len(self.small): heapq.heappush(self.small,-heapq.heappop(self.large))
    def findMedian(self):
        if len(self.small)>len(self.large): return -self.small[0]
        return (-self.small[0]+self.large[0])/2

mf=MedianFinder(); out=[]
for x in [1,2,3]: mf.addNum(x); out.append(mf.findMedian())
print(out)
```

---

## 3) Stock Buy Sell II (online greedy)

### Question
Max profit with multiple transactions.

### Input
`[7,1,5,3,6,4]`

### Output
`7`

```python
def max_profit(prices):
    return sum(max(0,prices[i]-prices[i-1]) for i in range(1,len(prices)))

print(max_profit([7,1,5,3,6,4]))  # 7
```
