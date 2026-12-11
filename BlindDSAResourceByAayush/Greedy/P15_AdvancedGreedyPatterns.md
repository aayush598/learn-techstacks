# P15 — Advanced Greedy Patterns

---

## 1) Greedy with Replacement (maintain best K)

### Question
Max performance of team: choose k engineers (speed sum) * min efficiency.

### Input
`n=6,k=2,speed=[2,10,3,1,5,8], efficiency=[5,4,3,9,7,2]`

### Output
`60`

```python
import heapq

def max_performance(n,speed,efficiency,k):
    eng=sorted(zip(efficiency,speed), reverse=True)
    heap=[]; speed_sum=0; ans=0
    for eff,sp in eng:
        heapq.heappush(heap,sp); speed_sum+=sp
        if len(heap)>k: speed_sum-=heapq.heappop(heap)
        ans=max(ans,speed_sum*eff)
    return ans

print(max_performance(6,[2,10,3,1,5,8],[5,4,3,9,7,2],2))  # 60
```

---

## 2) Greedy + DSU (earliest available slot)

### Question
Job sequencing using DSU for next free slot.

### Input
`[(1,2,100),(2,1,19),(3,2,27),(4,1,25),(5,3,15)]`

### Output
`142`

```python
class DSU:
    def __init__(self,n): self.parent=list(range(n+1))
    def find(self,x):
        if self.parent[x]!=x: self.parent[x]=self.find(self.parent[x])
        return self.parent[x]

def job_seq_dsu(jobs):
    jobs=sorted(jobs,key=lambda x:x[2], reverse=True)
    maxd=max(j[1] for j in jobs)
    dsu=DSU(maxd)
    profit=0
    for _,d,p in jobs:
        slot=dsu.find(d)
        if slot>0:
            profit+=p
            dsu.parent[slot]=dsu.find(slot-1)
    return profit

print(job_seq_dsu([(1,2,100),(2,1,19),(3,2,27),(4,1,25),(5,3,15)]))  # 142
```

---

## 3) Minimum Refueling Stops

### Question
Min stops to reach target.

### Input
`target=100, startFuel=10, stations=[[10,60],[20,30],[30,30],[60,40]]`

### Output
`2`

```python
import heapq

def min_refuel_stops(target,startFuel,stations):
    heap=[]; fuel=startFuel; i=0; ans=0; n=len(stations)
    while fuel < target:
        while i<n and stations[i][0]<=fuel:
            heapq.heappush(heap, -stations[i][1]); i+=1
        if not heap: return -1
        fuel += -heapq.heappop(heap); ans+=1
    return ans

print(min_refuel_stops(100,10,[[10,60],[20,30],[30,30],[60,40]]))  # 2
```

---

## 4) Greedy with Prefix/Suffix

### Question
Trapping rain water (two pointers greedy).

### Input
`[0,1,0,2,1,0,1,3,2,1,2,1]`

### Output
`6`

```python
def trap(height):
    l,r=0,len(height)-1
    lm=rm=ans=0
    while l<r:
        if height[l]<height[r]:
            lm=max(lm,height[l]); ans+=lm-height[l]; l+=1
        else:
            rm=max(rm,height[r]); ans+=rm-height[r]; r-=1
    return ans

print(trap([0,1,0,2,1,0,1,3,2,1,2,1]))  # 6
```
