# P10 — Resource Allocation Greedy

---

## 1) Minimize Lateness (Earliest Deadline First)

### Question
Schedule jobs with (duration,deadline) to minimize max lateness.

### Input
`jobs=[(3,6),(2,8),(1,9),(4,9),(3,14),(2,15)]` (time,deadline)

### Output
schedule by deadline, max lateness `1`

```python
def minimize_lateness(jobs):
    jobs=sorted(jobs, key=lambda x:x[1])
    t=0; max_late=0; order=[]
    for dur,ddl in jobs:
        t+=dur
        max_late=max(max_late, t-ddl)
        order.append((dur,ddl,t))
    return max_late, order

print(minimize_lateness([(3,6),(2,8),(1,9),(4,9),(3,14),(2,15)])[0])
```

---

## 2) Police and Thieves

### Question
Max thieves caught (each police catches within distance k).

### Input
`arr=['P','T','T','P','T'], k=1`

### Output
`2`

```python
def catch_thieves(arr,k):
    p=[i for i,x in enumerate(arr) if x=='P']
    t=[i for i,x in enumerate(arr) if x=='T']
    i=j=ans=0
    while i<len(p) and j<len(t):
        if abs(p[i]-t[j])<=k: ans+=1; i+=1; j+=1
        elif p[i]<t[j]: i+=1
        else: j+=1
    return ans

print(catch_thieves(['P','T','T','P','T'],1))  # 2
```

---

## 3) Minimum Candies (shop)

### Question
Buy candies at min cost; for every candy bought get k free (take most expensive free).

### Input
`prices=[3,2,1,4], k=2`

### Output
`min cost 3, max cost 7`

```python
def candy_store(prices,k):
    prices.sort(); n=len(prices)
    i=0; j=n-1; mn=0
    while i<=j:
        mn+=prices[i]; i+=1; j-=k
    prices.sort(); i=0; j=n-1; mx=0
    while i<=j:
        mx+=prices[j]; j-=1; i+=k
    return mn,mx

print(candy_store([3,2,1,4],2))  # (3,7)
```

---

## 4) Page Faults in LRU

### Question
Count page faults using LRU cache capacity.

### Input
`pages=[1,2,3,4,1,2,5,1,2,3,4,5], cap=4`

### Output
`8`

```python
from collections import OrderedDict

def page_faults_lru(pages,cap):
    cache=OrderedDict(); faults=0
    for p in pages:
        if p not in cache:
            faults+=1
            if len(cache)==cap: cache.popitem(last=False)
            cache[p]=True
        else:
            cache.move_to_end(p)
    return faults

print(page_faults_lru([1,2,3,4,1,2,5,1,2,3,4,5],4))  # 8
```
