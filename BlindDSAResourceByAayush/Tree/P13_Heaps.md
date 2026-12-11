# P13 — Heaps and Priority Queue (Tree-Based)

---

## 1) Build Min Heap / Heapify

### Question
Build min-heap and extract min.

### Input
`[3,1,6,5,2,4]`

### Output
`1`

```python
import heapq

arr=[3,1,6,5,2,4]
heapq.heapify(arr)
print(heapq.heappop(arr))  # 1
```

---

## 2) Kth Largest Element

### Question
Find kth largest.

### Input
`[3,2,1,5,6,4], k=2`

### Output
`5`

```python
import heapq

def kth_largest(nums,k):
    h=nums[:k]; heapq.heapify(h)
    for x in nums[k:]:
        if x>h[0]: heapq.heapreplace(h,x)
    return h[0]

print(kth_largest([3,2,1,5,6,4],2))  # 5
```

---

## 3) Merge K Sorted Lists

### Question
Merge k sorted linked lists.

### Input
`[[1,4,5],[1,3,4],[2,6]]`

### Output
`[1,1,2,3,4,4,5,6]`

```python
import heapq

def merge_k_lists(lists):
    h=[]; res=[]
    for i,lst in enumerate(lists):
        if lst: heapq.heappush(h,(lst[0],i,0))
    while h:
        val,i,j=heapq.heappop(h); res.append(val)
        if j+1 < len(lists[i]): heapq.heappush(h,(lists[i][j+1],i,j+1))
    return res

print(merge_k_lists([[1,4,5],[1,3,4],[2,6]]))
```

---

## 4) Median from Data Stream

### Question
Support addNum and findMedian.

### Input
`[1,2,3]`

### Output
`1,1.5,2`

```python
import heapq
class MedianFinder:
    def __init__(self): self.lo=[]; self.hi=[]
    def addNum(self,num):
        heapq.heappush(self.lo,-num)
        heapq.heappush(self.hi,-heapq.heappop(self.lo))
        if len(self.hi)>len(self.lo): heapq.heappush(self.lo,-heapq.heappop(self.hi))
    def findMedian(self):
        if len(self.lo)>len(self.hi): return -self.lo[0]
        return (-self.lo[0]+self.hi[0])/2

mf=MedianFinder(); out=[]
for x in [1,2,3]: mf.addNum(x); out.append(mf.findMedian())
print(out)
```
