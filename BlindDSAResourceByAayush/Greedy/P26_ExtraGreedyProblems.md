# P26 — Extra Greedy Problems (More Coverage)

---

## 1) Minimum Swaps to Make String Balanced

### Question
Min swaps to balance brackets.

### Input
`"][]["`

### Output
`1`

```python
def min_swaps(s):
    bal=ans=0
    for ch in s:
        if ch=='[': bal+=1
        else:
            if bal>0: bal-=1
            else: ans+=1; bal+=1
    return ans

print(min_swaps("][]["))  # 1
```

---

## 2) Bag of Tokens

### Question
Max score by playing tokens with power.

### Input
`tokens=[100,200,300,400], power=200`

### Output
`2`

```python
def bag_of_tokens_score(tokens,power):
    tokens.sort(); i,j=0,len(tokens)-1; score=ans=0
    while i<=j:
        if power>=tokens[i]: power-=tokens[i]; i+=1; score+=1; ans=max(ans,score)
        elif score>0: power+=tokens[j]; j-=1; score-=1
        else: break
    return ans

print(bag_of_tokens_score([100,200,300,400],200))  # 2
```

---

## 3) Advantage Shuffle

### Question
Rearrange A to maximize number of indices where A[i]>B[i].

### Input
`A=[2,7,11,15], B=[1,10,4,11]`

### Output
`[2,11,7,15]`

```python
from collections import defaultdict

def advantage_count(A,B):
    A=sorted(A)
    from sortedcontainers import SortedList if False else None
    # simple
    A=sorted(A); res=[None]*len(B)
    import bisect
    for i in sorted(range(len(B)), key=lambda i:-B[i]):
        if A[-1] > B[i]: res[i]=A.pop()
    for i in range(len(B)):
        if res[i] is None: res[i]=A.pop()
    return res

print(advantage_count([2,7,11,15],[1,10,4,11]))
```

---

## 4) Minimum Deletions to Make Character Frequencies Unique

### Question
See P08; extra case.

### Input
`"bbcebab"`

### Output
`2`

```python
from collections import Counter

def min_deletions(s):
    used=set(); ans=0
    for f in Counter(s).values():
        while f>0 and f in used: f-=1; ans+=1
        if f: used.add(f)
    return ans

print(min_deletions('bbcebab'))  # 2
```

---

## 5) Reduce Array Size to The Half

### Question
Minimum set size so removing them removes at least half.

### Input
`[3,3,3,3,5,5,5,2,2,7]`

### Output
`2`

```python
from collections import Counter

def min_set_size(arr):
    freqs=sorted(Counter(arr).values(), reverse=True)
    removed=ans=0
    for f in freqs:
        removed+=f; ans+=1
        if removed>=len(arr)//2: return ans

print(min_set_size([3,3,3,3,5,5,5,2,2,7]))  # 2
```

---

## 6) Car Pooling

### Question
Can pick up and drop off all passengers with capacity.

### Input
`trips=[[2,1,5],[3,3,7]], capacity=4`

### Output
`False`

```python
def car_pooling(trips,capacity):
    d=[0]*1001
    for n,s,e in trips:
        d[s]+=n; d[e]-=n
    cur=0
    for x in d:
        cur+=x
        if cur>capacity: return False
    return True

print(car_pooling([[2,1,5],[3,3,7]],4))  # False
```

---

## 7) Max Equal Sum of Three Stacks

### Question
Find max possible equal sum.

### Input
`[3,2,1,1,1],[4,3,2],[1,1,4,1]`

### Output
`5`

```python
def max_equal_sum(s1,s2,s3):
    a,b,c=sum(s1),sum(s2),sum(s3)
    i=j=k=0
    while True:
        if i==len(s1) or j==len(s2) or k==len(s3): return 0
        if a==b==c: return a
        if a>=b and a>=c: a-=s1[i]; i+=1
        elif b>=a and b>=c: b-=s2[j]; j+=1
        else: c-=s3[k]; k+=1

print(max_equal_sum([3,2,1,1,1],[4,3,2],[1,1,4,1]))  # 5
```

---

## 8) Minimum Cost of Ropes / Files

### Question
Already covered; variation with files.

### Input
`[2,4,7]`

### Output
`20`

```python
import heapq

def min_cost(arr):
    heapq.heapify(arr); ans=0
    while len(arr)>1:
        a=heapq.heappop(arr); b=heapq.heappop(arr); s=a+b; ans+=s; heapq.heappush(arr,s)
    return ans

print(min_cost([2,4,7]))  # 20
```

---

## 9) Smallest Subset with Sum Greater Than All Others

### Question
Min count of elements whose sum > sum of rest.

### Input
`[3,1,7,1]`

### Output
`1`

```python
def min_subset(arr):
    arr.sort(reverse=True)
    total=sum(arr); cur=0
    for i,x in enumerate(arr,1):
        cur+=x
        if cur>total-cur: return i

print(min_subset([3,1,7,1]))  # 1
```

---

## 10) Shop in Candy Store

### Question
Min and max cost to buy all candies with k free.

### Input
`[3,2,1,4], k=2`

### Output
`(3,7)`

```python
def candy_store(prices,k):
    prices.sort(); n=len(prices)
    i=0;j=n-1; mn=0
    while i<=j: mn+=prices[i]; i+=1; j-=k
    i=0;j=n-1; mx=0
    while i<=j: mx+=prices[j]; j-=1; i+=k
    return mn,mx

print(candy_store([3,2,1,4],2))  # (3,7)
```
