# P05 — Heap-Based Greedy

---

## 1) Minimum Cost to Connect Ropes

### Question
Connect all ropes with minimum cost (cost = sum of two ropes).

### Input
`[4,3,2,6]`

### Output
`29`

```python
import heapq

def connect_ropes(arr):
    heapq.heapify(arr)
    cost=0
    while len(arr)>1:
        a=heapq.heappop(arr); b=heapq.heappop(arr)
        s=a+b; cost+=s
        heapq.heappush(arr,s)
    return cost

print(connect_ropes([4,3,2,6]))  # 29
```

---

## 2) Task Scheduler

### Question
Least intervals to execute tasks with cooldown n.

### Input
`tasks=['A','A','A','B','B','B'], n=2`

### Output
`8`

```python
from collections import Counter

def least_interval(tasks,n):
    freq=Counter(tasks)
    maxf=max(freq.values())
    max_count=sum(1 for v in freq.values() if v==maxf)
    return max(len(tasks), (maxf-1)*(n+1)+max_count)

print(least_interval(['A','A','A','B','B','B'],2))  # 8
```

---

## 3) Reorganize String

### Question
Rearrange so no same adjacent chars.

### Input
`"aab"`

### Output
`"aba"`

```python
import heapq
from collections import Counter

def reorganize_string(s):
    heap=[(-c,ch) for ch,c in Counter(s).items()]
    heapq.heapify(heap)
    prev=(0,'')
    res=[]
    while heap:
        c,ch=heapq.heappop(heap)
        res.append(ch)
        if prev[0]<0:
            heapq.heappush(heap,prev)
        prev=(c+1,ch)
    ans=''.join(res)
    return ans if len(ans)==len(s) else ''

print(reorganize_string('aab'))  # aba
```

---

## 4) Kth Largest (heap)

### Question
Find kth largest.

### Input
`nums=[3,2,1,5,6,4], k=2`

### Output
`5`

```python
import heapq

def kth_largest(nums,k):
    heap=nums[:k]
    heapq.heapify(heap)
    for x in nums[k:]:
        if x>heap[0]: heapq.heapreplace(heap,x)
    return heap[0]

print(kth_largest([3,2,1,5,6,4],2))  # 5
```

---

## 5) Course Schedule III (drop longest)

### Question
Max courses you can take given [duration,lastDay].

### Input
`[[100,200],[200,1300],[1000,1250],[2000,3200]]`

### Output
`3`

```python
import heapq

def schedule_course(courses):
    courses.sort(key=lambda x:x[1])
    heap=[] # max heap by duration
    time=0
    for dur,last in courses:
        time+=dur
        heapq.heappush(heap,-dur)
        if time>last:
            time += heapq.heappop(heap)  # remove longest
    return len(heap)

print(schedule_course([[100,200],[200,1300],[1000,1250],[2000,3200]]))  # 3
```

---

## 6) IPO (maximize capital)

### Question
Pick up to k projects with initial capital w.

### Input
`k=2,w=0,profits=[1,2,3], capital=[0,1,1]`

### Output
`4`

```python
import heapq

def find_maximized_capital(k,w,profits,capital):
    projects=sorted(zip(capital,profits))
    heap=[]; i=0
    for _ in range(k):
        while i < len(projects) and projects[i][0] <= w:
            heapq.heappush(heap, -projects[i][1]); i+=1
        if not heap: break
        w += -heapq.heappop(heap)
    return w

print(find_maximized_capital(2,0,[1,2,3],[0,1,1]))  # 4
```
