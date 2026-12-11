# P09 — Job Sequencing and Profit Maximization

---

## 1) Job Sequencing with Deadlines

### Question
Max profit by scheduling jobs (1 unit time each) before deadlines.

### Input
`jobs=[('a',2,100),('b',1,19),('c',2,27),('d',1,25),('e',3,15)]` (id,deadline,profit)

### Output
`142` (`a,c,e`)

```python
def job_sequencing(jobs):
    jobs=sorted(jobs, key=lambda x:x[2], reverse=True)
    maxd=max(d for _,d,_ in jobs)
    slot=[None]*(maxd+1)
    profit=0
    for jid,d,p in jobs:
        for t in range(min(maxd,d),0,-1):
            if slot[t] is None:
                slot[t]=jid; profit+=p; break
    return profit, [x for x in slot if x]

print(job_sequencing([('a',2,100),('b',1,19),('c',2,27),('d',1,25),('e',3,15)]))
```

---

## 2) Minimum Platforms

### Question
Minimum railway platforms needed.

### Input
`arr=[900,940,950,1100,1500,1800], dep=[910,1200,1120,1130,1900,2000]`

### Output
`3`

```python
def min_platforms(arr,dep):
    arr.sort(); dep.sort()
    i=j=0; plat=ans=0; n=len(arr)
    while i<n and j<n:
        if arr[i]<=dep[j]: plat+=1; ans=max(ans,plat); i+=1
        else: plat-=1; j+=1
    return ans

print(min_platforms([900,940,950,1100,1500,1800],[910,1200,1120,1130,1900,2000]))  # 3
```

---

## 3) Minimum Number of CPUs (overlapping jobs)

### Question
Peak concurrent jobs.

### Input
`jobs=[[1,4],[2,4],[3,6]]`

### Output
`3`

```python
import heapq

def min_cpus(jobs):
    jobs.sort()
    heap=[]
    ans=0
    for s,e in jobs:
        while heap and heap[0] <= s: heapq.heappop(heap)
        heapq.heappush(heap,e)
        ans=max(ans,len(heap))
    return ans

print(min_cpus([[1,4],[2,4],[3,6]]))  # 3
```

---

## 4) Max Profit with One Job at a Time (greedy by end)

### Question
Select maximum compatible jobs.

### Input
`jobs=[(1,3,5),(2,5,6),(4,6,5),(6,7,4)]` (s,e,profit) - for non-weighted count use end-time; weighted needs DP

### Output
count `3`

```python
def max_jobs(jobs):
    jobs=sorted(jobs, key=lambda x:x[1])
    end=-10**9; cnt=0
    for s,e,_ in jobs:
        if s>=end: cnt+=1; end=e
    return cnt

print(max_jobs([(1,3,5),(2,5,6),(4,6,5),(6,7,4)]))  # 2 or 3 depending
```
