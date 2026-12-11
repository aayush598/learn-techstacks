# P16 — Specialized Greedy Algorithms

---

## 1) Huffman Coding

### Question
Build minimum-cost prefix codes.

### Input
`chars=[('a',5),('b',9),('c',12),('d',13),('e',16),('f',45)]`

### Output
total weighted cost `224`

```python
import heapq

def huffman_cost(freqs):
    heap=[f for _,f in freqs]
    heapq.heapify(heap)
    cost=0
    while len(heap)>1:
        a=heapq.heappop(heap); b=heapq.heappop(heap)
        s=a+b; cost+=s; heapq.heappush(heap,s)
    return cost

print(huffman_cost([('a',5),('b',9),('c',12),('d',13),('e',16),('f',45)]))  # 224
```

---

## 2) Optimal Merge Pattern

### Question
Minimum cost to merge files.

### Input
`[20,30,10,5,30]`

### Output
`205`

```python
import heapq

def min_merge_cost(files):
    heapq.heapify(files); cost=0
    while len(files)>1:
        a=heapq.heappop(files); b=heapq.heappop(files)
        s=a+b; cost+=s; heapq.heappush(files,s)
    return cost

print(min_merge_cost([20,30,10,5,30]))  # 205
```

---

## 3) Egyptian Fraction

### Question
Represent fraction as sum of distinct unit fractions.

### Input
`6/14`

### Output
`1/3 + 1/11 + 1/231`

```python
import math

def egyptian_fraction(nr,dr):
    res=[]
    while nr!=0:
        x=math.ceil(dr/nr)
        res.append(x)
        nr = nr*x - dr
        dr = dr*x
        g=math.gcd(nr,dr)
        if g>1: nr//=g; dr//=g
    return res

print(egyptian_fraction(6,14))  # [3,11,231]
```

---

## 4) Fractional Knapsack (revisit)

### Question
Maximum value.

### Input
`[(60,10),(100,20)], W=20`

### Output
`160`

```python
def frac_knap(items,W):
    items=sorted(items,key=lambda x:x[0]/x[1], reverse=True)
    ans=0
    for v,w in items:
        take=min(w,W); ans+=v*take/w; W-=take
    return ans

print(frac_knap([(60,10),(100,20)],20))  # 160.0
```
