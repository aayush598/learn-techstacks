# P18 — Greedy with Multiple Constraints

---

## 1) Candy (two constraints left and right)

### Question
Satisfy both neighbor constraints.

### Input
`[1,2,2]`

### Output
`4`

```python
def candy(r):
    n=len(r); c=[1]*n
    for i in range(1,n):
        if r[i]>r[i-1]: c[i]=c[i-1]+1
    for i in range(n-2,-1,-1):
        if r[i]>r[i+1]: c[i]=max(c[i],c[i+1]+1)
    return sum(c)

print(candy([1,2,2]))  # 4
```

---

## 2) Task Scheduler with cooldown

### Question
Schedule with frequency and cooldown constraints.

### Input
`['A','A','A','B','B','B'], n=2`

### Output
`8`

```python
from collections import Counter

def least_interval(tasks,n):
    f=Counter(tasks); mx=max(f.values()); c=list(f.values()).count(mx)
    return max(len(tasks),(mx-1)*(n+1)+c)

print(least_interval(['A','A','A','B','B','B'],2))  # 8
```

---

## 3) Queue Reconstruction by Height

### Question
Reconstruct queue by (h,k) where k people in front have height >=h.

### Input
`[[7,0],[4,4],[7,1],[5,0],[6,1],[5,2]]`

### Output
`[[5,0],[7,0],[5,2],[6,1],[4,4],[7,1]]`

```python
def reconstruct_queue(people):
    people.sort(key=lambda x:(-x[0],x[1]))
    res=[]
    for p in people:
        res.insert(p[1],p)
    return res

print(reconstruct_queue([[7,0],[4,4],[7,1],[5,0],[6,1],[5,2]]))
```

---

## 4) Maximize Distance to Closest Person

### Question
Seat to maximize min distance.

### Input
`[1,0,0,0,1,0,1]`

### Output
`2`

```python
def max_dist_to_closest(seats):
    prev=-1; ans=0; n=len(seats)
    for i,v in enumerate(seats):
        if v==1:
            ans = max(ans, i if prev==-1 else (i-prev)//2)
            prev=i
    ans=max(ans, n-1-prev)
    return ans

print(max_dist_to_closest([1,0,0,0,1,0,1]))  # 2
```
